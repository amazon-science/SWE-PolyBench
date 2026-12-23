# langchain-ai__langchain-4579

Local evaluation result: resolved.

Submitted patch SHA-256: `84c2b18cd58670a52fb5772dd417c27bd3f2fd397adafd01f5755c9436db5330`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat langchain/document_loaders/web_base.py; grep -rn "header_template\|WebBaseLoader" --include=*.py . | grep -v "^./langchain/document_loaders/web_base.py"; ls tests/unit_tests/document_loader* tests/integration_tests/document_loaders; python -c 'import langchain;print(langchain.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -- langchain/document_loaders/web_base.py | head -20; grep -rln "header_template\|default_header" . --include=*.ipynb --include=*.md --include=*.rst; grep -rn "headers" langchain/document_loaders | head -60; pip list 2>/dev/null | grep -i "fake\|beautifulsoup\|bs4\|requests\|lxml\|responses"
~~~

**Result 1**

~~~
exit code 0, 4.9s
372a5113 Update gallery.rst with chatpdf opensource (#4342)
66828ad2 add the existing OpenWeatherMap tool to the public api (#4292)
6f47ab17 Harrison/param notion db (#4689)
 D .dockerignore
 M Dockerfile
"""Web base loader class."""
import asyncio
import logging
import warnings
from typing import Any, List, Optional, Union

import aiohttp
import requests

from langchain.docstore.document import Document
from langchain.document_loaders.base import BaseLoader

logger = logging.getLogger(__name__)

default_header_template = {
    "User-Agent": "",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*"
    ";q=0.8",
    "Accept-Language": "en-US,en;q=0.5",
    "Referer": "https://www.google.com/",
    "DNT": "1",
    "Connection": "keep-alive",
    "Upgrade-Insecure-Requests": "1",
}


def _build_metadata(soup: Any, url: str) -> dict:
    """Build metadata from BeautifulSoup output."""
    metadata = {"source": url}
    if title := soup.find("title"):
        metadata["title"] = title.get_text()
    if description := soup.find("meta", attrs={"name": "description"}):
        metadata["description"] = description.get("content", None)
    if html := soup.find("html"):
        metadata["language"] = html.get("lang", None)
    return metadata


class WebBaseLoader(BaseLoader):
    """Loader that uses urllib and beautiful soup to load webpages."""

    web_paths: List[str]

    requests_per_second: int = 2
    """Max number of concurrent requests to make."""

    default_parser: str = "html.parser"
    """Default parser to use for BeautifulSoup."""

    def __init__(
        self, web_path: Union[str, List[str]], header_template: Optional[dict] = None
    ):
        """Initialize with webpage path."""

        # TODO: Deprecate web_path in favor of web_paths, and remove this
        # left like this because there are a number of loaders that expect single
        # urls
        if isinstance(web_path, str):
            self.web_paths = [web_path]
        elif isinstance(web_path, List):
            self.web_paths = web_path

        self.session = requests.Session()
        try:
            import bs4  # noqa:F401
        except ImportError:
            raise ValueError(
                "bs4 package not found, please install it with " "`pip install bs4`"
            )

        try:
            from fake_useragent import UserAgent

            headers = header_template or default_header_template
            headers["User-Agent"] = UserAgent().random
            self.session.headers = dict(headers)
        except ImportError:
            logger.info(
                "fake_useragent not found, using default user agent. "
                "To get a realistic header for requests, `pip install fake_useragent`."
            )

    @property
    def web_path(self) -> str:
        if len(self.web_paths) > 1:
            raise ValueError("Multiple webpaths found.")
        return self.web_paths[0]

    async def _fetch(
        self, url: str, retries: int = 3, cooldown: int = 2, backoff: float = 1.5
    ) -> str:
        async with aiohttp.ClientSession() as session:
            for i in range(retries):
                try:
                    async with session.get(
                        url, headers=self.session.headers
                    ) as response:
                        return await response.text()
                except aiohttp.ClientConnectionError as e:
                    if i == retries - 1:
                        raise
                    else:
                        logger.warning(
                            f"Error fetching {url} with attempt "
                            f"{i + 1}/{retries}: {e}. Retrying..."
                        )
                        await asyncio.sleep(cooldown * backoff**i)
        raise ValueError("retry count exceeded")

    async def _fetch_with_rate_limit(
        self, url: str, semaphore: asyncio.Semaphore
    ) -> str:
        async with semaphore:
            return await self._fetch(url)

    async def fetch_all(self, urls: List[str]) -> Any:
        """Fetch all urls concurrently with rate limiting."""
        semaphore = asyncio.Semaphore(self.requests_per_second)
        tasks = []
        for url in urls:
            task = asyncio.ensure_future(self._fetch_with_rate_limit(url, semaphore))
            tasks.append(task)
        try:
            from tqdm.asyncio import tqdm_asyncio

            return await tqdm_asyncio.gather(
                *tasks, desc="Fetching pages", ascii=True, mininterval=1
            )
        except ImportError:
            warnings.warn("For better logging of progress, `pip install tqdm`")
            return await asyncio.gather(*tasks)

    @staticmethod
    def _check_parser(parser: str) -> None:
        """Check that parser is valid for bs4."""
        valid_parsers = ["html.parser", "lxml", "xml", "lxml-xml", "html5lib"]
        if parser not in valid_parsers:
            raise ValueError(
                "`parser` must be one of " + ", ".join(valid_parsers) + "."
            )

    def scrape_all(self, urls: List[str], parser: Union[str, None] = None) -> List[Any]:
        """Fetch all urls, then return soups for all results."""
        from bs4 import BeautifulSoup

        results = asyncio.run(self.fetch_all(urls))
        final_results = []
        for i, result in enumerate(results):
            url = urls[i]
            if parser is None:
                if url.endswith(".xml"):
                    parser = "xml"
                else:
                    parser = self.default_parser
                self._check_parser(parser)
            final_results.append(BeautifulSoup(result, parser))

        return final_results

    def _scrape(self, url: str, parser: Union[str, None] = None) -> Any:
        from bs4 import BeautifulSoup

        if parser is None:
            if url.endswith(".xml"):
                parser = "xml"
            else:
                parser = self.default_parser

        self._check_parser(parser)

        html_doc = self.session.get(url)
        html_doc.encoding = html_doc.apparent_encoding
        return BeautifulSoup(html_doc.text, parser)

    def scrape(self, parser: Union[str, None] = None) -> Any:
        """Scrape data from webpage and return it in BeautifulSoup format."""

        if parser is None:
            parser = self.default_parser

        return self._scrape(self.web_path, parser)

    def load(self) -> List[Document]:
        """Load text from the url(s) in web_path."""
        docs = []
        for path in self.web_paths:
            soup = self._scrape(path)
            text = soup.get_text()
            metadata = _build_metadata(soup, path)
            docs.append(Document(page_content=text, metadata=metadata))

        return docs

    def aload(self) -> List[Document]:
        """Load text from the urls in web_path async into Documents."""

        results = self.scrape_all(self.web_paths)
        docs = []
        for i in range(len(results)):
            soup = results[i]
            text = soup.get_text()
            metadata = _build_metadata(soup, self.web_paths[i])
            docs.append(Document(page_content=text, metadata=metadata))

        return docs
./langchain/document_loaders/gitbook.py:6:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/gitbook.py:9:class GitbookLoader(WebBaseLoader):
./langchain/document_loaders/college_confidential.py:5:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/college_confidential.py:8:class CollegeConfidentialLoader(WebBaseLoader):
./langchain/document_loaders/ifixit.py:8:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/ifixit.py:92:        loader = WebBaseLoader(self.web_path if url_override is None else url_override)
./langchain/document_loaders/blackboard.py:11:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/blackboard.py:14:class BlackboardLoader(WebBaseLoader):
./langchain/document_loaders/__init__.py:95:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/__init__.py:200:    "WebBaseLoader",
./langchain/document_loaders/imsdb.py:5:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/imsdb.py:8:class IMSDbLoader(WebBaseLoader):
./langchain/document_loaders/azlyrics.py:5:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/azlyrics.py:8:class AZLyricsLoader(WebBaseLoader):
./langchain/document_loaders/sitemap.py:6:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/sitemap.py:24:class SitemapLoader(WebBaseLoader):
./langchain/document_loaders/hn.py:5:from langchain.document_loaders.web_base import WebBaseLoader
./langchain/document_loaders/hn.py:8:class HNLoader(WebBaseLoader):
tests/integration_tests/document_loaders:
__init__.py
parsers
test_arxiv.py
test_bigquery.py
test_bilibili.py
test_blockchain.py
test_bshtml.py
test_confluence.py
test_dataframe.py
test_duckdb.py
test_email.py
test_facebook_chat.py
test_figma.py
test_gitbook.py
test_ifixit.py
test_json_loader.py
test_modern_treasury.py
test_odt.py
test_pdf.py
test_python.py
test_sitemap.py
test_slack.py
test_spreedly.py
test_stripe.py
test_telegram.py
test_url.py
test_url_playwright.py
test_whatsapp_chat.py

tests/unit_tests/document_loader:
__init__.py
blob_loaders
parsers
test_base.py
test_csv_loader.py
test_docs
test_json_loader.py
test_youtube.py
/testbed/langchain/__init__.py

~~~

**Result 2**

~~~
exit code 0, 1.9s
1e5d25b9 Improve error messages formatting in doc loaders (#4586)
fa4c35e9 Fix encoding issue in WebBaseLoader (#3602)
f19b3890 Harrison/site map tqdm (#3184)
69698be3 consistently use getLogger(__name__), no root logger (#2989)
fea5619c Add title, lang, description to Web loader document metadata (#2955)
3e879b47 Harrison/gitbook (#2044)
a0cd6672 Harrison/site map (#2061)
aad4bff0 Harrison/headers (#1696)
d90a287d Harrison/updating docs (#1196)
23243ae6 add gitbook document loader (#1180)
d5f3dfa1 Harrison/hn loader (#1130)
8e126bc9 adding webpage loading logic (#942)
/usr/bin/grep: langchain/document_loaders/__pycache__/notiondb.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/url.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/spreedly.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/stripe.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/modern_treasury.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/pdf.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/document_loaders/__pycache__/web_base.cpython-39.pyc: binary file matches
langchain/document_loaders/figma.py:29:        headers = {"X-Figma-Token": self.access_token}
langchain/document_loaders/figma.py:31:            self._construct_figma_api_url(), headers=headers
langchain/document_loaders/web_base.py:74:            headers = header_template or default_header_template
langchain/document_loaders/web_base.py:75:            headers["User-Agent"] = UserAgent().random
langchain/document_loaders/web_base.py:76:            self.session.headers = dict(headers)
langchain/document_loaders/web_base.py:96:                        url, headers=self.session.headers
langchain/document_loaders/stripe.py:26:        self.headers = {"Authorization": f"Bearer {access_token}"}
langchain/document_loaders/stripe.py:29:        request = urllib.request.Request(url, headers=self.headers)
langchain/document_loaders/notiondb.py:39:        self.headers = {
langchain/document_loaders/notiondb.py:156:            headers=self.headers,
langchain/document_loaders/modern_treasury.py:43:        self.headers = {"Authorization": f"Basic {basic_auth_token}"}
langchain/document_loaders/modern_treasury.py:46:        request = urllib.request.Request(url, headers=self.headers)
langchain/document_loaders/spreedly.py:26:        self.headers = {
langchain/document_loaders/spreedly.py:32:        request = urllib.request.Request(url, headers=self.headers)
langchain/document_loaders/pdf.py:296:    def headers(self) -> dict:
langchain/document_loaders/pdf.py:312:                self.url, headers=self.headers, files=files, data=self.data
langchain/document_loaders/pdf.py:324:            response = requests.get(url, headers=self.headers)
langchain/document_loaders/pdf.py:340:        response = requests.get(url, headers=self.headers)
langchain/document_loaders/url.py:36:        headers = unstructured_kwargs.pop("headers", {})
langchain/document_loaders/url.py:37:        if len(headers.keys()) != 0:
langchain/document_loaders/url.py:38:            warn_about_headers = False
langchain/document_loaders/url.py:40:                warn_about_headers = not self.__is_headers_available_for_non_html()
langchain/document_loaders/url.py:42:                warn_about_headers = not self.__is_headers_available_for_html()
langchain/document_loaders/url.py:44:            if warn_about_headers:
langchain/document_loaders/url.py:47:                    "The headers parameter is ignored"
langchain/document_loaders/url.py:52:        self.headers = headers
langchain/document_loaders/url.py:62:    def __is_headers_available_for_html(self) -> bool:
langchain/document_loaders/url.py:68:    def __is_headers_available_for_non_html(self) -> bool:
langchain/document_loaders/url.py:89:                    if self.__is_headers_available_for_non_html():
langchain/document_loaders/url.py:91:                            url=url, headers=self.headers, **self.unstructured_kwargs
langchain/document_loaders/url.py:96:                    if self.__is_headers_available_for_html():
langchain/document_loaders/url.py:98:                            url=url, headers=self.headers, **self.unstructured_kwargs
beautifulsoup4          4.13.5
requests                2.32.5

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1,75p langchain/document_loaders/sitemap.py; echo -----; sed -n 1,50p langchain/document_loaders/gitbook.py; echo ----; sed -n 1,60p langchain/document_loaders/blackboard.py; grep -n "__init__" -A12 langchain/document_loaders/{hn,imsdb,azlyrics,college_confidential}.py; cat tests/unit_tests/document_loader/test_youtube.py | head -20; cat tests/unit_tests/conftest.py; git log --stat -3 --format=%s -S"header_template" ; pip list 2>/dev/null | grep -i "mock\|aiohttp\|pytest"
~~~

**Result 3**

~~~
exit code 0, 0.9s
"""Loader that fetches a sitemap and loads those URLs."""
import itertools
import re
from typing import Any, Callable, Generator, Iterable, List, Optional

from langchain.document_loaders.web_base import WebBaseLoader
from langchain.schema import Document


def _default_parsing_function(content: Any) -> str:
    return str(content.get_text())


def _default_meta_function(meta: dict, _content: Any) -> dict:
    return {"source": meta["loc"], **meta}


def _batch_block(iterable: Iterable, size: int) -> Generator[List[dict], None, None]:
    it = iter(iterable)
    while item := list(itertools.islice(it, size)):
        yield item


class SitemapLoader(WebBaseLoader):
    """Loader that fetches a sitemap and loads those URLs."""

    def __init__(
        self,
        web_path: str,
        filter_urls: Optional[List[str]] = None,
        parsing_function: Optional[Callable] = None,
        blocksize: Optional[int] = None,
        blocknum: int = 0,
        meta_function: Optional[Callable] = None,
    ):
        """Initialize with webpage path and optional filter URLs.

        Args:
            web_path: url of the sitemap
            filter_urls: list of strings or regexes that will be applied to filter the
                urls that are parsed and loaded
            parsing_function: Function to parse bs4.Soup output
            blocksize: number of sitemap locations per block
            blocknum: the number of the block that should be loaded - zero indexed
            meta_function: Function to parse bs4.Soup output for metadata
                remember when setting this method to also copy metadata["loc"]
                to metadata["source"] if you are using this field
        """

        if blocksize is not None and blocksize < 1:
            raise ValueError("Sitemap blocksize should be at least 1")

        if blocknum < 0:
            raise ValueError("Sitemap blocknum can not be lower then 0")

        try:
            import lxml  # noqa:F401
        except ImportError:
            raise ValueError(
                "lxml package not found, please install it with " "`pip install lxml`"
            )

        super().__init__(web_path)

        self.filter_urls = filter_urls
        self.parsing_function = parsing_function or _default_parsing_function
        self.meta_function = meta_function or _default_meta_function
        self.blocksize = blocksize
        self.blocknum = blocknum

    def parse_sitemap(self, soup: Any) -> List[dict]:
        """Parse sitemap xml and load into a list of dicts."""
        els = []
        for url in soup.find_all("url"):
            loc = url.find("loc")
-----
"""Loader that loads GitBook."""
from typing import Any, List, Optional
from urllib.parse import urljoin, urlparse

from langchain.docstore.document import Document
from langchain.document_loaders.web_base import WebBaseLoader


class GitbookLoader(WebBaseLoader):
    """Load GitBook data.

    1. load from either a single page, or
    2. load all (relative) paths in the navbar.
    """

    def __init__(
        self,
        web_page: str,
        load_all_paths: bool = False,
        base_url: Optional[str] = None,
        content_selector: str = "main",
    ):
        """Initialize with web page and whether to load all paths.

        Args:
            web_page: The web page to load or the starting point from where
                relative paths are discovered.
            load_all_paths: If set to True, all relative paths in the navbar
                are loaded instead of only `web_page`.
            base_url: If `load_all_paths` is True, the relative paths are
                appended to this base url. Defaults to `web_page` if not set.
        """
        self.base_url = base_url or web_page
        if self.base_url.endswith("/"):
            self.base_url = self.base_url[:-1]
        if load_all_paths:
            # set web_path to the sitemap if we want to crawl all paths
            web_paths = f"{self.base_url}/sitemap.xml"
        else:
            web_paths = web_page
        super().__init__(web_paths)
        self.load_all_paths = load_all_paths
        self.content_selector = content_selector

    def load(self) -> List[Document]:
        """Fetch text from one single GitBook page."""
        if self.load_all_paths:
            soup_info = self.scrape()
            relative_paths = self._get_paths(soup_info)
            documents = []
----
"""Loader that loads all documents from a blackboard course."""
import contextlib
import re
from pathlib import Path
from typing import Any, List, Optional, Tuple
from urllib.parse import unquote

from langchain.docstore.document import Document
from langchain.document_loaders.directory import DirectoryLoader
from langchain.document_loaders.pdf import PyPDFLoader
from langchain.document_loaders.web_base import WebBaseLoader


class BlackboardLoader(WebBaseLoader):
    """Loader that loads all documents from a Blackboard course.

    This loader is not compatible with all Blackboard courses. It is only
    compatible with courses that use the new Blackboard interface.
    To use this loader, you must have the BbRouter cookie. You can get this
    cookie by logging into the course and then copying the value of the
    BbRouter cookie from the browser's developer tools.

    Example:
        .. code-block:: python

            from langchain.document_loaders import BlackboardLoader

            loader = BlackboardLoader(
                blackboard_course_url="https://blackboard.example.com/webapps/blackboard/execute/announcement?method=search&context=course_entry&course_id=_123456_1",
                bbrouter="expires:12345...",
            )
            documents = loader.load()

    """

    base_url: str
    folder_path: str
    load_all_recursively: bool

    def __init__(
        self,
        blackboard_course_url: str,
        bbrouter: str,
        load_all_recursively: bool = True,
        basic_auth: Optional[Tuple[str, str]] = None,
        cookies: Optional[dict] = None,
    ):
        """Initialize with blackboard course url.

        The BbRouter cookie is required for most blackboard courses.

        Args:
            blackboard_course_url: Blackboard course url.
            bbrouter: BbRouter cookie.
            load_all_recursively: If True, load all documents recursively.
            basic_auth: Basic auth credentials.
            cookies: Cookies.

        Raises:
            ValueError: If blackboard course url is invalid.
"""Configuration for unit tests."""
from importlib import util
from typing import Dict, Sequence

import pytest
from pytest import Config, Function, Parser


def pytest_addoption(parser: Parser) -> None:
    """Add custom command line options to pytest."""
    parser.addoption(
        "--only-extended",
        action="store_true",
        help="Only run extended tests. Does not allow skipping any extended tests.",
    )
    parser.addoption(
        "--only-core",
        action="store_true",
        help="Only run core tests. Never runs any extended tests.",
    )


def pytest_collection_modifyitems(config: Config, items: Sequence[Function]) -> None:
    """Add implementations for handling custom markers.

    At the moment, this adds support for a custom `requires` marker.

    The `requires` marker is used to denote tests that require one or more packages
    to be installed to run. If the package is not installed, the test is skipped.

    The `requires` marker syntax is:

    .. code-block:: python

        @pytest.mark.requires("package1", "package2")
        def test_something():
            ...
    """
    # Mapping from the name of a package to whether it is installed or not.
    # Used to avoid repeated calls to `util.find_spec`
    required_pkgs_info: Dict[str, bool] = {}

    only_extended = config.getoption("--only-extended") or False
    only_core = config.getoption("--only-core") or False

    if only_extended and only_core:
        raise ValueError("Cannot specify both `--only-extended` and `--only-core`.")

    for item in items:
        requires_marker = item.get_closest_marker("requires")
        if requires_marker is not None:
            if only_core:
                item.add_marker(pytest.mark.skip(reason="Skipping not a core test."))
                continue

            # Iterate through the list of required packages
            required_pkgs = requires_marker.args
            for pkg in required_pkgs:
                # If we haven't yet checked whether the pkg is installed
                # let's check it and store the result.
                if pkg not in required_pkgs_info:
                    required_pkgs_info[pkg] = util.find_spec(pkg) is not None

                if not required_pkgs_info[pkg]:
                    if only_extended:
                        pytest.fail(
                            f"Package `{pkg}` is not installed but is required for "
                            f"extended tests. Please install the given package and "
                            f"try again.",
                        )

                    else:
                        # If the package is not installed, we immediately break
                        # and mark the test as skipped.
                        item.add_marker(
                            pytest.mark.skip(reason=f"Requires pkg: `{pkg}`")
                        )
                        break
        else:
            if only_extended:
                item.add_marker(
                    pytest.mark.skip(reason="Skipping not an extended test.")
                )
Harrison/headers (#1696)

 langchain/document_loaders/web_base.py | 36 +++++++++++++++++++++++++++++-----
 1 file changed, 31 insertions(+), 5 deletions(-)
aiohttp                 3.12.15
pytest                  8.4.1
pytest-json-report      1.5.0
pytest-metadata         3.1.1
pytest-vcr              1.0.2

~~~

#### 4. create

~~~
{
 "path": "/testbed/tests/unit_tests/document_loader/test_web_base.py",
 "content": "\"\"\"Test the headers used by WebBaseLoader.\"\"\"\nimport asyncio\nimport sys\nfrom types import ModuleType\nfrom typing import Any, Optional\n\nimport pytest\nimport requests\nfrom aiohttp import web\n\nfrom langchain.document_loaders import web_base\nfrom langchain.document_loaders.web_base import WebBaseLoader\n\nURL = \"https://www.example.com\"\nUSER_AGENT = (\n    \"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 \"\n    \"(KHTML, like Gecko) Chrome/102.0.0.0 Safari/537.36\"\n)\nRANDOM_USER_AGENT = \"random user agent\"\n\n\ndef _set_fake_useragent(monkeypatch: pytest.MonkeyPatch, installed: bool) -> None:\n    module: Optional[Any] = None\n    if installed:\n        module = ModuleType(\"fake_useragent\")\n\n        class UserAgent:\n            random = RANDOM_USER_AGENT\n\n        module.UserAgent = UserAgent\n    # A `None` entry makes the import raise an ImportError.\n    monkeypatch.setitem(sys.modules, \"fake_useragent\", module)\n\n\n@pytest.fixture(params=[True, False], ids=[\"fake_useragent\", \"no_fake_useragent\"])\ndef generated_user_agent(\n    request: pytest.FixtureRequest, monkeypatch: pytest.MonkeyPatch\n) -> str:\n    \"\"\"User agent expected when the user does not specify one.\"\"\"\n    _set_fake_useragent(monkeypatch, request.param)\n    return RANDOM_USER_AGENT if request.param else requests.utils.default_user_agent()\n\n\n@pytest.mark.requires(\"bs4\")\n@pytest.mark.usefixtures(\"generated_user_agent\")\nclass TestUserSpecifiedUserAgent:\n    @pytest.mark.parametrize(\"key\", [\"User-Agent\", \"user-agent\"])\n    def test_respected(self, key: str) -> None:\n        loader = WebBaseLoader(URL, header_template={key: USER_AGENT})\n        assert dict(loader.session.headers) == {key: USER_AGENT}\n        assert loader.session.headers[\"User-Agent\"] == USER_AGENT\n\n    def test_sent_by_load(self, monkeypatch: pytest.MonkeyPatch) -> None:\n        sent = []\n\n        def send(\n            self: Any, request: requests.PreparedRequest, **kwargs: Any\n        ) -> requests.Response:\n            sent.append(request.headers[\"User-Agent\"])\n            response = requests.Response()\n            response.status_code = 200\n            response._content = b\"<html>foo</html>\"\n            return response\n\n        monkeypatch.setattr(requests.Session, \"send\", send)\n        docs = WebBaseLoader(URL, header_template={\"User-Agent\": USER_AGENT}).load()\n        assert docs[0].page_content == \"foo\"\n        assert sent == [USER_AGENT]\n\n    def test_sent_by_async_fetch(self) -> None:\n        async def handler(request: web.Request) -> web.Response:\n            return web.Response(text=request.headers[\"User-Agent\"])\n\n        async def fetch() -> str:\n            app = web.Application()\n            app.router.add_get(\"/\", handler)\n            runner = web.AppRunner(app)\n            await runner.setup()\n            try:\n                await web.TCPSite(runner, \"127.0.0.1\", 0).start()\n                url = f\"http://127.0.0.1:{runner.addresses[0][1]}/\"\n                loader = WebBaseLoader(url, header_template={\"User-Agent\": USER_AGENT})\n                return await loader._fetch(url)\n            finally:\n                await runner.cleanup()\n\n        assert asyncio.run(fetch()) == USER_AGENT\n\n\n@pytest.mark.requires(\"bs4\")\n@pytest.mark.parametrize(\"extra\", [{}, {\"User-Agent\": \"\"}, {\"User-Agent\": None}])\ndef test_template_without_user_agent(generated_user_agent: str, extra: dict) -> None:\n    template = {\"Accept\": \"text/html\", **extra}\n    original = dict(template)\n    loader = WebBaseLoader(URL, header_template=template)\n    assert dict(loader.session.headers) == {\n        \"Accept\": \"text/html\",\n        \"User-Agent\": generated_user_agent,\n    }\n    assert template == original\n\n\n@pytest.mark.requires(\"bs4\")\n@pytest.mark.parametrize(\"header_template\", [None, {}])\ndef test_default_user_agent(\n    generated_user_agent: str, header_template: Optional[dict]\n) -> None:\n    loader = WebBaseLoader(URL, header_template=header_template)\n    assert loader.session.headers[\"User-Agent\"] == generated_user_agent\n    # The shared default must not be modified by creating a loader.\n    assert web_base.default_header_template[\"User-Agent\"] == \"\"\n"
}
~~~

#### 5. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/document_loader/test_web_base.py 2>&1 | tail -40
~~~

**Result 4**

~~~
Created /testbed/tests/unit_tests/document_loader/test_web_base.py. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 5**

~~~
exit code 0, 5.0s
    @pytest.mark.requires("bs4")
    @pytest.mark.parametrize("header_template", [None, {}])
    def test_default_user_agent(
        generated_user_agent: str, header_template: Optional[dict]
    ) -> None:
        loader = WebBaseLoader(URL, header_template=header_template)
        assert loader.session.headers["User-Agent"] == generated_user_agent
        # The shared default must not be modified by creating a loader.
>       assert web_base.default_header_template["User-Agent"] == ""
E       AssertionError: assert 'random user agent' == ''
E
E         + random user agent

tests/unit_tests/document_loader/test_web_base.py:111: AssertionError
============================= slowest 5 durations ==============================
0.17s call     tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_respected[fake_useragent-User-Agent]
0.02s call     tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_async_fetch[fake_useragent]
0.01s call     tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_load[fake_useragent]

(2 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_respected[fake_useragent-User-Agent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_respected[fake_useragent-user-agent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_respected[no_fake_useragent-User-Agent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_respected[no_fake_useragent-user-agent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_load[fake_useragent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_load[no_fake_useragent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_async_fetch[fake_useragent]
FAILED tests/unit_tests/document_loader/test_web_base.py::TestUserSpecifiedUserAgent::test_sent_by_async_fetch[no_fake_useragent]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[fake_useragent-extra0]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[fake_useragent-extra1]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[fake_useragent-extra2]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[no_fake_useragent-extra0]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[no_fake_useragent-extra1]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_template_without_user_agent[no_fake_useragent-extra2]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_default_user_agent[fake_useragent-None]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_default_user_agent[fake_useragent-header_template1]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_default_user_agent[no_fake_useragent-None]
FAILED tests/unit_tests/document_loader/test_web_base.py::test_default_user_agent[no_fake_useragent-header_template1]
18 failed in 3.22s

~~~

#### 6. edit

~~~
{
 "path": "/testbed/langchain/document_loaders/web_base.py",
 "old": "        try:\n            from fake_useragent import UserAgent\n\n            headers = header_template or default_header_template\n            headers[\"User-Agent\"] = UserAgent().random\n            self.session.headers = dict(headers)\n        except ImportError:\n            logger.info(\n                \"fake_useragent not found, using default user agent. \"\n                \"To get a realistic header for requests, `pip install fake_useragent`.\"\n            )\n",
 "new": "        # Copy, so that neither the user's template nor the shared default is modified.\n        headers = requests.structures.CaseInsensitiveDict(\n            header_template or default_header_template\n        )\n        if not headers.get(\"User-Agent\"):\n            try:\n                from fake_useragent import UserAgent\n\n                headers[\"User-Agent\"] = UserAgent().random\n            except ImportError:\n                logger.info(\n                    \"fake_useragent not found, using default user agent. \"\n                    \"To get a realistic header for requests, \"\n                    \"`pip install fake_useragent`.\"\n                )\n                headers[\"User-Agent\"] = requests.utils.default_user_agent()\n        self.session.headers = headers\n"
}
~~~

**Result 6**

~~~
Edited /testbed/langchain/document_loaders/web_base.py (1 replacement(s)).
~~~

#### 7. edit

~~~
{
 "path": "/testbed/langchain/document_loaders/web_base.py",
 "old": "        \"\"\"Initialize with webpage path.\"\"\"\n\n        # TODO",
 "new": "        \"\"\"Initialize with webpage path.\n\n        Args:\n            web_path: url, or list of urls, to load.\n            header_template: headers to send with each request, instead of the default\n                ones. If it has no \"User-Agent\", one is generated with\n                `fake_useragent` if installed, else the default one of `requests`\n                is used.\n        \"\"\"\n\n        # TODO"
}
~~~

**Result 7**

~~~
Edited /testbed/langchain/document_loaders/web_base.py (1 replacement(s)).
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/document_loader 2>&1 | tail -12; python -m mypy langchain/document_loaders/web_base.py tests/unit_tests/document_loader/test_web_base.py 2>&1 | tail -5; python -m ruff check langchain/document_loaders/web_base.py; python -m black --check langchain/document_loaders/web_base.py; git diff langchain; grep -rn "session\.\|headers" langchain/document_loaders/{blackboard,ifixit,gitbook,hn,sitemap}.py
~~~

**Result 8**

~~~
exit code 0, 2.5s
ImportError while importing test module '/testbed/tests/unit_tests/document_loader/test_json_loader.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
tests/unit_tests/document_loader/test_json_loader.py:3: in <module>
    from pytest_mock import MockerFixture
E   ModuleNotFoundError: No module named 'pytest_mock'
=========================== short test summary info ============================
ERROR tests/unit_tests/document_loader/test_json_loader.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 error in 1.36s
/usr/local/bin/python: No module named mypy
/usr/local/bin/python: No module named ruff
/usr/local/bin/python: No module named black
diff --git a/langchain/document_loaders/web_base.py b/langchain/document_loaders/web_base.py
index f39f361f..9e03af62 100644
--- a/langchain/document_loaders/web_base.py
+++ b/langchain/document_loaders/web_base.py
@@ -50,7 +50,15 @@ class WebBaseLoader(BaseLoader):
     def __init__(
         self, web_path: Union[str, List[str]], header_template: Optional[dict] = None
     ):
-        """Initialize with webpage path."""
+        """Initialize with webpage path.
+
+        Args:
+            web_path: url, or list of urls, to load.
+            header_template: headers to send with each request, instead of the default
+                ones. If it has no "User-Agent", one is generated with
+                `fake_useragent` if installed, else the default one of `requests`
+                is used.
+        """

         # TODO: Deprecate web_path in favor of web_paths, and remove this
         # left like this because there are a number of loaders that expect single
@@ -68,17 +76,23 @@ class WebBaseLoader(BaseLoader):
                 "bs4 package not found, please install it with " "`pip install bs4`"
             )

-        try:
-            from fake_useragent import UserAgent
-
-            headers = header_template or default_header_template
-            headers["User-Agent"] = UserAgent().random
-            self.session.headers = dict(headers)
-        except ImportError:
-            logger.info(
-                "fake_useragent not found, using default user agent. "
-                "To get a realistic header for requests, `pip install fake_useragent`."
-            )
+        # Copy, so that neither the user's template nor the shared default is modified.
+        headers = requests.structures.CaseInsensitiveDict(
+            header_template or default_header_template
+        )
+        if not headers.get("User-Agent"):
+            try:
+                from fake_useragent import UserAgent
+
+                headers["User-Agent"] = UserAgent().random
+            except ImportError:
+                logger.info(
+                    "fake_useragent not found, using default user agent. "
+                    "To get a realistic header for requests, "
+                    "`pip install fake_useragent`."
+                )
+                headers["User-Agent"] = requests.utils.default_user_agent()
+        self.session.headers = headers

     @property
     def web_path(self) -> str:
langchain/document_loaders/blackboard.py:73:            self.session.auth = basic_auth
langchain/document_loaders/blackboard.py:78:        self.session.cookies.update(cookies)
langchain/document_loaders/blackboard.py:238:        response = self.session.get(self.base_url + path, allow_redirects=True)

~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests --ignore tests/unit_tests/document_loader/test_json_loader.py 2>&1 | tail -12; python -m pytest -q tests/unit_tests/document_loader/test_web_base.py | tail -3; git status --short
~~~

**Result 9**

~~~
exit code 0, 4.9s
ERROR tests/unit_tests/callbacks/test_callback_manager.py - Failed: 'asyncio'...
ERROR tests/unit_tests/callbacks/tracers/test_base_tracer.py
ERROR tests/unit_tests/callbacks/tracers/test_langchain_v1.py
ERROR tests/unit_tests/callbacks/tracers/test_tracer.py
ERROR tests/unit_tests/chains/query_constructor/test_parser.py
ERROR tests/unit_tests/client/test_langchain.py - Failed: 'asyncio' not found...
ERROR tests/unit_tests/test_depedencies.py
ERROR tests/unit_tests/tools/shell/test_shell.py - Failed: 'asyncio' not foun...
ERROR tests/unit_tests/tools/test_base.py - Failed: 'asyncio' not found in `m...
ERROR tests/unit_tests/utilities/test_loading.py
!!!!!!!!!!!!!!!!!!! Interrupted: 10 errors during collection !!!!!!!!!!!!!!!!!!!
10 errors in 1.82s

(2 durations < 0.005s hidden.  Use -vv to show these durations.)
18 passed in 1.46s
 D .dockerignore
 M Dockerfile
 M langchain/document_loaders/web_base.py
?? tests/unit_tests/document_loader/test_web_base.py

~~~

#### 10. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests --continue-on-collection-errors 2>&1 | grep -E "^(FAILED|ERROR)|passed|failed"; python -m pytest -q tests/unit_tests/document_loader --continue-on-collection-errors | tail -3
~~~

**Result 10**

~~~
exit code 0, 6.4s
FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_from_jinja2_template
FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_missing_input_variables
FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_extra_input_variables
FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_wrong_input_variables
FAILED tests/unit_tests/test_bash.py::test_create_bash_persistent - ImportErr...
FAILED tests/unit_tests/test_sql_database_schema.py::test_table_info - sqlalc...
FAILED tests/unit_tests/test_sql_database_schema.py::test_sql_database_run - ...
ERROR tests/unit_tests/callbacks/test_callback_manager.py - Failed: 'asyncio'...
ERROR tests/unit_tests/callbacks/tracers/test_base_tracer.py
ERROR tests/unit_tests/callbacks/tracers/test_langchain_v1.py
ERROR tests/unit_tests/callbacks/tracers/test_tracer.py
ERROR tests/unit_tests/chains/query_constructor/test_parser.py
ERROR tests/unit_tests/client/test_langchain.py - Failed: 'asyncio' not found...
ERROR tests/unit_tests/document_loader/test_json_loader.py
ERROR tests/unit_tests/test_depedencies.py
ERROR tests/unit_tests/tools/shell/test_shell.py - Failed: 'asyncio' not foun...
ERROR tests/unit_tests/tools/test_base.py - Failed: 'asyncio' not found in `m...
ERROR tests/unit_tests/utilities/test_loading.py
ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_functionality
ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_missing_input_variables
ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_extra_input_variables
7 failed, 463 passed, 12 skipped, 6 warnings, 14 errors in 3.28s
=========================== short test summary info ============================
ERROR tests/unit_tests/document_loader/test_json_loader.py
47 passed, 3 skipped, 1 error in 1.51s

~~~

**Assistant**

~~~
`WebBaseLoader` now sends the headers you pass in `header_template`, including the `User-Agent`, for `load()` and for the async fetching. The fix is in `langchain/document_loaders/web_base.py`.

**Cause:** the session headers were only set if the optional `fake_useragent` package was installed. Without it, the template was ignored and the Python default was sent. With it, your `User-Agent` was overwritten by a random one.

**Behaviour now:**
- **Your `User-Agent` is kept**, whatever the letter case of the header name and whether or not `fake_useragent` is installed.
- **If the template has no `User-Agent`** (or it is empty), a random one is generated with `fake_useragent`. If that isn't installed, the usual `requests` one is used, and your other headers are still sent.
- **Your template is no longer modified**, and neither is the shared `default_header_template`; the loader works on a copy.

**One side effect:** without a template and without `fake_useragent`, loaders now also send the other default headers (`Accept`, `Referer: https://www.google.com/` and so on). Before, this only happened with `fake_useragent` installed. The `User-Agent` in that case is still the `requests` one. This also applies to loaders built on `WebBaseLoader`, such as the sitemap and GitBook ones.

**Tests:** I added `tests/unit_tests/document_loader/test_web_base.py`, covering all of this with and without `fake_useragent`. All 18 cases failed before the fix and pass now. The full unit run gave 463 passed, 7 failed and 14 errors. None of those are in tests of this loader, and the messages I saw point to packages missing here, such as `pytest_mock` and pytest's `asyncio` marker. I didn't run the suite without my change to compare. `mypy`, `ruff` and `black` aren't installed here, so linting and type checks haven't been run.
~~~

Session completed.
