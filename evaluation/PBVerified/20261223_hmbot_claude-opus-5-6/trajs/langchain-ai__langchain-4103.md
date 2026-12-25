# langchain-ai__langchain-4103

Local evaluation result: resolved.

Submitted patch SHA-256: `b0f70ced75b2a6ed18f5eb57998406d86df2ac6992f704962dd9998d04153bef`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat langchain/document_loaders/csv_loader.py; grep -rln -i "csv" tests langchain --include=*.py; grep -rn "csv\.Dialect\|DictReader\|csv\.reader\|csv_args" --include=*.py --include=*.md --include=*.ipynb . | cut -c1-250; ls tests/unit_tests/document_loader* tests/integration_tests/document_loaders
~~~

**Result 1**

~~~
exit code 0, 0.4s
624554a4 DeepLake: Pass in rest of args to self._search_helper (#4080)
6d84541f fix base url (#4095)
a9c24503 Harrison/toml loader (#4090)
 D .dockerignore
 M Dockerfile
import csv
from typing import Dict, List, Optional

from langchain.docstore.document import Document
from langchain.document_loaders.base import BaseLoader


class CSVLoader(BaseLoader):
    """Loads a CSV file into a list of documents.

    Each document represents one row of the CSV file. Every row is converted into a
    key/value pair and outputted to a new line in the document's page_content.

    The source for each document loaded from csv is set to the value of the
    `file_path` argument for all doucments by default.
    You can override this by setting the `source_column` argument to the
    name of a column in the CSV file.
    The source of each document will then be set to the value of the column
    with the name specified in `source_column`.

    Output Example:
        .. code-block:: txt

            column1: value1
            column2: value2
            column3: value3
    """

    def __init__(
        self,
        file_path: str,
        source_column: Optional[str] = None,
        csv_args: Optional[Dict] = None,
        encoding: Optional[str] = None,
    ):
        self.file_path = file_path
        self.source_column = source_column
        self.encoding = encoding
        if csv_args is None:
            self.csv_args = {
                "delimiter": csv.Dialect.delimiter,
                "quotechar": csv.Dialect.quotechar,
            }
        else:
            self.csv_args = csv_args

    def load(self) -> List[Document]:
        """Load data into document objects."""

        docs = []
        with open(self.file_path, newline="", encoding=self.encoding) as csvfile:
            csv_reader = csv.DictReader(csvfile, **self.csv_args)  # type: ignore
            for i, row in enumerate(csv_reader):
                content = "\n".join(f"{k.strip()}: {v.strip()}" for k, v in row.items())
                try:
                    source = (
                        row[self.source_column]
                        if self.source_column is not None
                        else self.file_path
                    )
                except KeyError:
                    raise ValueError(
                        f"Source column '{self.source_column}' not found in CSV file."
                    )
                metadata = {"source": source, "row": i}
                doc = Document(page_content=content, metadata=metadata)
                docs.append(doc)

        return docs
tests/unit_tests/agents/test_public_api.py
tests/unit_tests/document_loader/test_csv_loader.py
langchain/agents/__init__.py
langchain/agents/agent_toolkits/__init__.py
langchain/agents/agent_toolkits/csv/__init__.py
langchain/agents/agent_toolkits/csv/base.py
langchain/document_loaders/csv_loader.py
langchain/document_loaders/__init__.py
langchain/document_loaders/conllu.py
langchain/callbacks/comet_ml_callback.py
./docs/modules/indexes/document_loaders/examples/csv.ipynb:84:    "loader = CSVLoader(file_path='./example_data/mlb_teams_2012.csv', csv_args={\n",
./tests/unit_tests/document_loader/test_csv_loader.py:23:        mock_csv_reader = mocker.patch("csv.DictReader")
./tests/unit_tests/document_loader/test_csv_loader.py:42:        mock_csv_reader = mocker.patch("csv.DictReader")
./tests/unit_tests/document_loader/test_csv_loader.py:63:        mock_csv_reader = mocker.patch("csv.DictReader")
./tests/unit_tests/document_loader/test_csv_loader.py:94:        mock_csv_reader = mocker.patch("csv.DictReader")
./langchain/document_loaders/csv_loader.py:33:        csv_args: Optional[Dict] = None,
./langchain/document_loaders/csv_loader.py:39:        if csv_args is None:
./langchain/document_loaders/csv_loader.py:40:            self.csv_args = {
./langchain/document_loaders/csv_loader.py:41:                "delimiter": csv.Dialect.delimiter,
./langchain/document_loaders/csv_loader.py:42:                "quotechar": csv.Dialect.quotechar,
./langchain/document_loaders/csv_loader.py:45:            self.csv_args = csv_args
./langchain/document_loaders/csv_loader.py:52:            csv_reader = csv.DictReader(csvfile, **self.csv_args)  # type: ignore
./langchain/document_loaders/conllu.py:19:            tsv = list(csv.reader(f, delimiter="\t"))
tests/integration_tests/document_loaders:
__init__.py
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
test_modern_treasury.py
test_pdf.py
test_python.py
test_sitemap.py
test_slack.py
test_spreedly.py
test_stripe.py
test_telegram.py
test_url.py
test_url_playwright.py

tests/unit_tests/document_loader:
__init__.py
blob_loaders
test_csv_loader.py
test_youtube.py

~~~

#### 2. bash

~~~
cd /testbed; python -c 'import langchain,sys; print(langchain.__file__, sys.version)'; git log --oneline -- langchain/document_loaders/csv_loader.py; find tests -iname "*csv*"; for f in $(find tests -iname "*csv*.py"); do echo "== $f"; cat $f; done
~~~

**Result 2**

~~~
exit code 0, 2.4s
/testbed/langchain/__init__.py 3.9.23 (main, Aug 12 2025, 22:44:52)
[GCC 14.2.0]
bd7e0a53 Harrison/csv loader (#3771)
c592b120 Allow passing in encoding to csv_loader (#1836)
7de2ada3 Harrison/add source column (#1784)
45f05fc9 Harrison/blackboard loader (#1737)
tests/unit_tests/document_loader/test_csv_loader.py
== tests/unit_tests/document_loader/test_csv_loader.py
from pytest_mock import MockerFixture

from langchain.docstore.document import Document
from langchain.document_loaders.csv_loader import CSVLoader


class TestCSVLoader:
    # Tests that a CSV file with valid data is loaded successfully.
    def test_csv_loader_load_valid_data(self, mocker: MockerFixture) -> None:
        # Setup
        file_path = "test.csv"
        expected_docs = [
            Document(
                page_content="column1: value1\ncolumn2: value2\ncolumn3: value3",
                metadata={"source": file_path, "row": 0},
            ),
            Document(
                page_content="column1: value4\ncolumn2: value5\ncolumn3: value6",
                metadata={"source": file_path, "row": 1},
            ),
        ]
        mocker.patch("builtins.open", mocker.mock_open())
        mock_csv_reader = mocker.patch("csv.DictReader")
        mock_csv_reader.return_value = [
            {"column1": "value1", "column2": "value2", "column3": "value3"},
            {"column1": "value4", "column2": "value5", "column3": "value6"},
        ]

        # Exercise
        loader = CSVLoader(file_path=file_path)
        result = loader.load()

        # Assert
        assert result == expected_docs

    # Tests that an empty CSV file is handled correctly.
    def test_csv_loader_load_empty_file(self, mocker: MockerFixture) -> None:
        # Setup
        file_path = "test.csv"
        expected_docs: list = []
        mocker.patch("builtins.open", mocker.mock_open())
        mock_csv_reader = mocker.patch("csv.DictReader")
        mock_csv_reader.return_value = []

        # Exercise
        loader = CSVLoader(file_path=file_path)
        result = loader.load()

        # Assert
        assert result == expected_docs

    # Tests that a CSV file with only one row is handled correctly.
    def test_csv_loader_load_single_row_file(self, mocker: MockerFixture) -> None:
        # Setup
        file_path = "test.csv"
        expected_docs = [
            Document(
                page_content="column1: value1\ncolumn2: value2\ncolumn3: value3",
                metadata={"source": file_path, "row": 0},
            )
        ]
        mocker.patch("builtins.open", mocker.mock_open())
        mock_csv_reader = mocker.patch("csv.DictReader")
        mock_csv_reader.return_value = [
            {"column1": "value1", "column2": "value2", "column3": "value3"}
        ]

        # Exercise
        loader = CSVLoader(file_path=file_path)
        result = loader.load()

        # Assert
        assert result == expected_docs

    # Tests that a CSV file with only one column is handled correctly.
    def test_csv_loader_load_single_column_file(self, mocker: MockerFixture) -> None:
        # Setup
        file_path = "test.csv"
        expected_docs = [
            Document(
                page_content="column1: value1",
                metadata={"source": file_path, "row": 0},
            ),
            Document(
                page_content="column1: value2",
                metadata={"source": file_path, "row": 1},
            ),
            Document(
                page_content="column1: value3",
                metadata={"source": file_path, "row": 2},
            ),
        ]
        mocker.patch("builtins.open", mocker.mock_open())
        mock_csv_reader = mocker.patch("csv.DictReader")
        mock_csv_reader.return_value = [
            {"column1": "value1"},
            {"column1": "value2"},
            {"column1": "value3"},
        ]

        # Exercise
        loader = CSVLoader(file_path=file_path)
        result = loader.load()

        # Assert
        assert result == expected_docs

~~~

**Assistant**

~~~
The defaults come from the abstract `csv.Dialect`, whose attributes are all `None`. The existing tests mock `DictReader`, so they never hit this. I'll add tests that read real files first.
~~~

#### 3. edit

~~~
{
 "path": "tests/unit_tests/document_loader/test_csv_loader.py",
 "old": "from pytest_mock import MockerFixture\n\nfrom langchain.docstore.document import Document\nfrom langchain.document_loaders.csv_loader import CSVLoader\n\n\nclass TestCSVLoader:\n",
 "new": "from pathlib import Path\nfrom typing import Dict, List, Optional\n\nimport pytest\nfrom pytest_mock import MockerFixture\n\nfrom langchain.docstore.document import Document\nfrom langchain.document_loaders.csv_loader import CSVLoader\n\n\nclass TestCSVLoaderRealFiles:\n    \"\"\"Load real files, so that the arguments passed to the csv module are checked.\"\"\"\n\n    @pytest.mark.parametrize(\n        \"text, expected\",\n        [\n            (\"\", []),\n            (\"column1,column2\\n\", []),\n            (\"column1\\nvalue1\\nvalue2\\n\", [\"column1: value1\", \"column1: value2\"]),\n            (\n                \"column1,column2\\nvalue1,value2\\nvalue3,value4\\n\",\n                [\"column1: value1\\ncolumn2: value2\", \"column1: value3\\ncolumn2: value4\"],\n            ),\n            (\n                'column1,column2\\n\"a, \"\"b\"\"\",value2\\n',\n                ['column1: a, \"b\"\\ncolumn2: value2'],\n            ),\n        ],\n    )\n    def test_default_csv_args(\n        self, tmp_path: Path, text: str, expected: List[str]\n    ) -> None:\n        file_path = tmp_path / \"test.csv\"\n        file_path.write_text(text)\n\n        docs = CSVLoader(str(file_path)).load()\n\n        assert docs == [\n            Document(page_content=content, metadata={\"source\": str(file_path), \"row\": i})\n            for i, content in enumerate(expected)\n        ]\n\n    @pytest.mark.parametrize(\n        \"text, csv_args\",\n        [\n            (\"column1,column2\\n'a','b'\\n\", {\"quotechar\": \"'\"}),\n            (\"column1;column2\\na;b\\n\", {\"delimiter\": \";\"}),\n            (\"column1;column2\\n'a';'b'\\n\", {\"delimiter\": \";\", \"quotechar\": \"'\"}),\n            (\"a,b\\n\", {\"fieldnames\": [\"column1\", \"column2\"]}),\n            (\"column1\\tcolumn2\\na\\tb\\n\", {\"dialect\": \"excel-tab\"}),\n            (\"column1,column2\\na,b\\n\", {}),\n            (\"column1,column2\\na,b\\n\", None),\n        ],\n    )\n    def test_csv_args(\n        self, tmp_path: Path, text: str, csv_args: Optional[Dict]\n    ) -> None:\n        file_path = tmp_path / \"test.csv\"\n        file_path.write_text(text)\n\n        docs = CSVLoader(str(file_path), csv_args=csv_args).load()\n\n        assert [doc.page_content for doc in docs] == [\"column1: a\\ncolumn2: b\"]\n\n    def test_source_column_with_default_csv_args(self, tmp_path: Path) -> None:\n        file_path = tmp_path / \"test.csv\"\n        file_path.write_text(\"column1,column2\\na,b\\n\")\n\n        docs = CSVLoader(str(file_path), source_column=\"column2\").load()\n\n        assert [doc.metadata for doc in docs] == [{\"source\": \"b\", \"row\": 0}]\n\n        with pytest.raises(ValueError, match=\"Source column 'missing' not found\"):\n            CSVLoader(str(file_path), source_column=\"missing\").load()\n\n\nclass TestCSVLoader:\n"
}
~~~

**Result 3**

~~~
Edited tests/unit_tests/document_loader/test_csv_loader.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/document_loader/test_csv_loader.py 2>&1 | tail -30; cat langchain/agents/agent_toolkits/csv/base.py
~~~

**Result 4**

~~~
exit code 0, 1.0s

==================================== ERRORS ====================================
_____ ERROR collecting tests/unit_tests/document_loader/test_csv_loader.py _____
ImportError while importing test module '/testbed/tests/unit_tests/document_loader/test_csv_loader.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
tests/unit_tests/document_loader/test_csv_loader.py:5: in <module>
    from pytest_mock import MockerFixture
E   ModuleNotFoundError: No module named 'pytest_mock'
=========================== short test summary info ============================
ERROR tests/unit_tests/document_loader/test_csv_loader.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 error in 0.15s
"""Agent for working with csvs."""
from typing import Any, Optional

from langchain.agents.agent import AgentExecutor
from langchain.agents.agent_toolkits.pandas.base import create_pandas_dataframe_agent
from langchain.base_language import BaseLanguageModel


def create_csv_agent(
    llm: BaseLanguageModel,
    path: str,
    pandas_kwargs: Optional[dict] = None,
    **kwargs: Any
) -> AgentExecutor:
    """Create csv agent by loading to a dataframe and using pandas agent."""
    import pandas as pd

    _kwargs = pandas_kwargs or {}
    df = pd.read_csv(path, **_kwargs)
    return create_pandas_dataframe_agent(llm, df, **kwargs)

~~~

**Assistant**

~~~
`pytest_mock` isn't installed here, so this test file can't even be collected. I'll put a small stand-in outside the repo so both the new and existing tests can run.
~~~

#### 5. create

~~~
{
 "path": "/tmp/shim/pytest_mock.py",
 "content": "\"\"\"Minimal local stand-in for pytest-mock (not installed in this container).\"\"\"\nfrom unittest import mock\n\nimport pytest\n\n\nclass MockerFixture:\n    mock_open = staticmethod(mock.mock_open)\n\n    def __init__(self):\n        self._patches = []\n\n    def patch(self, *args, **kwargs):\n        p = mock.patch(*args, **kwargs)\n        started = p.start()\n        self._patches.append(p)\n        return started\n\n\n@pytest.fixture\ndef mocker():\n    m = MockerFixture()\n    yield m\n    for p in reversed(m._patches):\n        p.stop()\n"
}
~~~

**Result 5**

~~~
Created /tmp/shim/pytest_mock.py.
~~~

#### 6. bash

~~~
cd /testbed; PYTHONPATH=/tmp/shim python -m pytest -p pytest_mock -q tests/unit_tests/document_loader/test_csv_loader.py 2>&1 | tail -30
~~~

**Result 6**

~~~
exit code 0, 2.3s

tests/unit_tests/document_loader/test_csv_loader.py:69:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
langchain/document_loaders/csv_loader.py:52: in load
    csv_reader = csv.DictReader(csvfile, **self.csv_args)  # type: ignore
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <csv.DictReader object at 0x7ffffcb49730>
f = <_io.TextIOWrapper name='/tmp/pytest-of-root/pytest-0/test_source_column_with_defaul0/test.csv' mode='r' encoding='UTF-8'>
fieldnames = None, restkey = None, restval = None, dialect = 'excel', args = ()
kwds = {'delimiter': None, 'quotechar': None}

    def __init__(self, f, fieldnames=None, restkey=None, restval=None,
                 dialect="excel", *args, **kwds):
        self._fieldnames = fieldnames   # list of keys for the dict
        self.restkey = restkey          # key to catch long rows
        self.restval = restval          # default value for short rows
>       self.reader = reader(f, dialect, *args, **kwds)
E       TypeError: "delimiter" must be string, not NoneType

/usr/local/lib/python3.9/csv.py:86: TypeError
=========================== short test summary info ============================
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_default_csv_args[-expected0]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_default_csv_args[column1,column2\n-expected1]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_default_csv_args[column1\nvalue1\nvalue2\n-expected2]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_default_csv_args[column1,column2\nvalue1,value2\nvalue3,value4\n-expected3]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_default_csv_args[column1,column2\n"a, ""b""",value2\n-expected4]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_csv_args[column1,column2\na,b\n-None]
FAILED tests/unit_tests/document_loader/test_csv_loader.py::TestCSVLoaderRealFiles::test_source_column_with_default_csv_args
7 failed, 10 passed in 1.50s

~~~

**Assistant**

~~~
The seven cases that use the default arguments fail with the issue's exact error. Now for the fix, using the same `or {}` pattern as `create_csv_agent`.
~~~

#### 7. edit

~~~
{
 "path": "langchain/document_loaders/csv_loader.py",
 "old": "        if csv_args is None:\n            self.csv_args = {\n                \"delimiter\": csv.Dialect.delimiter,\n                \"quotechar\": csv.Dialect.quotechar,\n            }\n        else:\n            self.csv_args = csv_args\n",
 "new": "        self.csv_args = csv_args or {}\n"
}
~~~

**Result 7**

~~~
Edited langchain/document_loaders/csv_loader.py (1 replacement(s)).
~~~

#### 8. bash

~~~
cd /testbed; PYTHONPATH=/tmp/shim python -m pytest -p pytest_mock -q tests/unit_tests/document_loader 2>&1 | tail -8; python -m mypy langchain/document_loaders/csv_loader.py 2>&1 | tail -3; python -m black --check langchain/document_loaders/csv_loader.py tests/unit_tests/document_loader/test_csv_loader.py; git diff langchain; git status --short
~~~

**Result 8**

~~~
exit code 0, 2.6s
......................................                                   [100%]
38 passed in 1.33s
/usr/local/bin/python: No module named mypy
/usr/local/bin/python: No module named black
diff --git a/langchain/document_loaders/csv_loader.py b/langchain/document_loaders/csv_loader.py
index 54c0d8f5..a844f94b 100644
--- a/langchain/document_loaders/csv_loader.py
+++ b/langchain/document_loaders/csv_loader.py
@@ -36,13 +36,7 @@ class CSVLoader(BaseLoader):
         self.file_path = file_path
         self.source_column = source_column
         self.encoding = encoding
-        if csv_args is None:
-            self.csv_args = {
-                "delimiter": csv.Dialect.delimiter,
-                "quotechar": csv.Dialect.quotechar,
-            }
-        else:
-            self.csv_args = csv_args
+        self.csv_args = csv_args or {}

     def load(self) -> List[Document]:
         """Load data into document objects."""
 D .dockerignore
 M Dockerfile
 M langchain/document_loaders/csv_loader.py
 M tests/unit_tests/document_loader/test_csv_loader.py

~~~

**Assistant**

~~~
`CSVLoader(csv_path).load()` now works without `csv_args`; the `"delimiter" must be string, not NoneType` error is gone.

**Cause:** the `csv_args is None` check in the issue was fine; the default values were the problem. They were read from `csv.Dialect`, an abstract base class whose `delimiter` and `quotechar` are both `None`, so every load using the defaults failed.

**Fix:** in `langchain/document_loaders/csv_loader.py`, the default is now `self.csv_args = csv_args or {}`. Python's `csv` module then uses its own standard settings (comma and `"`). Any `csv_args` you pass in work as before.

**Tests:** the existing tests replace `csv.DictReader` with a mock, so they couldn't catch this. I added tests to `tests/unit_tests/document_loader/test_csv_loader.py` that load real files:
- **Default arguments:** empty, header-only, single-column, multi-row and quoted files.
- **Other options:** custom `csv_args` and `source_column`.

The seven cases using the defaults failed with the issue's error before the fix. All 38 tests in the `document_loader` unit test folder now pass.

`pytest-mock` isn't installed in this container, so I ran the tests with a small temporary stand-in kept outside the repo. `mypy` and `black` aren't installed either, so type checks and formatting haven't been run.
~~~

Session completed.
