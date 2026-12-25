# langchain-ai__langchain-20064

Local evaluation result: resolved.

Submitted patch SHA-256: `d672f06316d46af278a7fccbe7451ffd663590c2e05866c203901dd8fb01f728`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "BooleanOutputParser\|output_parsers.boolean" --include=* . | head -40; cat libs/langchain/langchain/output_parsers/boolean.py; cat libs/langchain/tests/unit_tests/output_parsers/test_boolean_parser.py; git log --oneline -- libs/langchain/langchain/output_parsers/boolean.py libs/langchain/tests/unit_tests/output_parsers/test_boolean_parser.py
~~~

#### 2. bash

~~~
cd /testbed/libs/langchain; cat langchain/retrievers/document_compressors/chain_filter*.py; cat langchain/output_parsers/enum.py langchain/output_parsers/regex.py; ls tests/unit_tests/output_parsers; grep -rniE "YES or NO|\"yes\"|'yes'|true_val" langchain --include=*.py | head -40; python -c 'import langchain; print(langchain.__file__)'
~~~

**Result 1**

~~~
exit code 0, 1.5s
ebd24bb5d docs: fix title cap (#20048)
1ee8cf7b2 Docs: Update custom chat model (#19967)
5fc7bb01e docs: weaviate docs (#20042)
./.git/index
./docs/docs/modules/model_io/output_parsers/custom.ipynb
./libs/core/langchain_core/output_parsers/base.py
./libs/langchain/tests/unit_tests/output_parsers/test_imports.py
./libs/langchain/tests/unit_tests/output_parsers/test_boolean_parser.py
./libs/langchain/langchain/output_parsers/__init__.py
./libs/langchain/langchain/output_parsers/boolean.py
./libs/langchain/langchain/retrievers/document_compressors/chain_filter.py
from langchain_core.output_parsers import BaseOutputParser


class BooleanOutputParser(BaseOutputParser[bool]):
    """Parse the output of an LLM call to a boolean."""

    true_val: str = "YES"
    """The string value that should be parsed as True."""
    false_val: str = "NO"
    """The string value that should be parsed as False."""

    def parse(self, text: str) -> bool:
        """Parse the output of an LLM call to a boolean.

        Args:
            text: output of a language model

        Returns:
            boolean

        """
        cleaned_upper_text = text.strip().upper()
        if (
            self.true_val.upper() in cleaned_upper_text
            and self.false_val.upper() in cleaned_upper_text
        ):
            raise ValueError(
                f"Ambiguous response. Both {self.true_val} and {self.false_val} in "
                f"received: {text}."
            )
        elif self.true_val.upper() in cleaned_upper_text:
            return True
        elif self.false_val.upper() in cleaned_upper_text:
            return False
        else:
            raise ValueError(
                f"BooleanOutputParser expected output value to include either "
                f"{self.true_val} or {self.false_val}. Received {text}."
            )

    @property
    def _type(self) -> str:
        """Snake-case string identifier for an output parser type."""
        return "boolean_output_parser"
from langchain.output_parsers.boolean import BooleanOutputParser


def test_boolean_output_parser_parse() -> None:
    parser = BooleanOutputParser()

    # Test valid input
    result = parser.parse("YES")
    assert result is True

    # Test valid input
    result = parser.parse("NO")
    assert result is False

    # Test valid input
    result = parser.parse("yes")
    assert result is True

    # Test valid input
    result = parser.parse("no")
    assert result is False

    # Test valid input
    result = parser.parse("Not relevant (NO)")
    assert result is False

    # Test ambiguous input
    try:
        parser.parse("yes and no")
        assert False, "Should have raised ValueError"
    except ValueError:
        pass

    # Test invalid input
    try:
        parser.parse("INVALID")
        assert False, "Should have raised ValueError"
    except ValueError:
        pass
5afb24216 langchain[patch]: Make BooleanOutputParser more robust to non-binary responses (#17810)
d32e51182 REFACTOR: Refactor langchain_core (#13627)
d82cbf5e7 Separate out langchain_core package (#13577)
f35db9f43 (WIP) set up experimental (#7959)

~~~

**Result 2**

~~~
exit code 127, 0.1s
"""Filter that uses an LLM to drop documents that aren't relevant to the query."""
from typing import Any, Callable, Dict, Optional, Sequence

from langchain_core.documents import Document
from langchain_core.language_models import BaseLanguageModel
from langchain_core.prompts import BasePromptTemplate, PromptTemplate

from langchain.callbacks.manager import Callbacks
from langchain.chains import LLMChain
from langchain.output_parsers.boolean import BooleanOutputParser
from langchain.retrievers.document_compressors.base import BaseDocumentCompressor
from langchain.retrievers.document_compressors.chain_filter_prompt import (
    prompt_template,
)


def _get_default_chain_prompt() -> PromptTemplate:
    return PromptTemplate(
        template=prompt_template,
        input_variables=["question", "context"],
        output_parser=BooleanOutputParser(),
    )


def default_get_input(query: str, doc: Document) -> Dict[str, Any]:
    """Return the compression chain input."""
    return {"question": query, "context": doc.page_content}


class LLMChainFilter(BaseDocumentCompressor):
    """Filter that drops documents that aren't relevant to the query."""

    llm_chain: LLMChain
    """LLM wrapper to use for filtering documents.
    The chain prompt is expected to have a BooleanOutputParser."""

    get_input: Callable[[str, Document], dict] = default_get_input
    """Callable for constructing the chain input from the query and a Document."""

    def compress_documents(
        self,
        documents: Sequence[Document],
        query: str,
        callbacks: Optional[Callbacks] = None,
    ) -> Sequence[Document]:
        """Filter down documents based on their relevance to the query."""
        filtered_docs = []
        for doc in documents:
            _input = self.get_input(query, doc)
            include_doc = self.llm_chain.predict_and_parse(
                **_input, callbacks=callbacks
            )
            if include_doc:
                filtered_docs.append(doc)
        return filtered_docs

    @classmethod
    def from_llm(
        cls,
        llm: BaseLanguageModel,
        prompt: Optional[BasePromptTemplate] = None,
        **kwargs: Any,
    ) -> "LLMChainFilter":
        """Create a LLMChainFilter from a language model.

        Args:
            llm: The language model to use for filtering.
            prompt: The prompt to use for the filter.
            **kwargs: Additional arguments to pass to the constructor.

        Returns:
            A LLMChainFilter that uses the given language model.
        """
        _prompt = prompt if prompt is not None else _get_default_chain_prompt()
        llm_chain = LLMChain(llm=llm, prompt=_prompt)
        return cls(llm_chain=llm_chain, **kwargs)
# flake8: noqa
prompt_template = """Given the following question and context, return YES if the context is relevant to the question and NO if it isn't.

> Question: {question}
> Context:
>>>
{context}
>>>
> Relevant (YES / NO):"""
from enum import Enum
from typing import Any, Dict, List, Type

from langchain_core.exceptions import OutputParserException
from langchain_core.output_parsers import BaseOutputParser
from langchain_core.pydantic_v1 import root_validator


class EnumOutputParser(BaseOutputParser):
    """Parse an output that is one of a set of values."""

    enum: Type[Enum]
    """The enum to parse. Its values must be strings."""

    @root_validator()
    def raise_deprecation(cls, values: Dict) -> Dict:
        enum = values["enum"]
        if not all(isinstance(e.value, str) for e in enum):
            raise ValueError("Enum values must be strings")
        return values

    @property
    def _valid_values(self) -> List[str]:
        return [e.value for e in self.enum]

    def parse(self, response: str) -> Any:
        try:
            return self.enum(response.strip())
        except ValueError:
            raise OutputParserException(
                f"Response '{response}' is not one of the "
                f"expected values: {self._valid_values}"
            )

    def get_format_instructions(self) -> str:
        return f"Select one of the following options: {', '.join(self._valid_values)}"
from __future__ import annotations

import re
from typing import Dict, List, Optional

from langchain_core.output_parsers import BaseOutputParser


class RegexParser(BaseOutputParser):
    """Parse the output of an LLM call using a regex."""

    @classmethod
    def is_lc_serializable(cls) -> bool:
        return True

    regex: str
    """The regex to use to parse the output."""
    output_keys: List[str]
    """The keys to use for the output."""
    default_output_key: Optional[str] = None
    """The default key to use for the output."""

    @property
    def _type(self) -> str:
        """Return the type key."""
        return "regex_parser"

    def parse(self, text: str) -> Dict[str, str]:
        """Parse the output of an LLM call."""
        match = re.search(self.regex, text)
        if match:
            return {key: match.group(i + 1) for i, key in enumerate(self.output_keys)}
        else:
            if self.default_output_key is None:
                raise ValueError(f"Could not parse output: {text}")
            else:
                return {
                    key: text if key == self.default_output_key else ""
                    for key in self.output_keys
                }
__init__.py
test_boolean_parser.py
test_combining_parser.py
test_datetime_parser.py
test_enum_parser.py
test_imports.py
test_json.py
test_pandas_dataframe_parser.py
test_pydantic_parser.py
test_regex_dict.py
test_structured_parser.py
test_yaml_parser.py
langchain/output_parsers/boolean.py:7:    true_val: str = "YES"
langchain/output_parsers/boolean.py:24:            self.true_val.upper() in cleaned_upper_text
langchain/output_parsers/boolean.py:28:                f"Ambiguous response. Both {self.true_val} and {self.false_val} in "
langchain/output_parsers/boolean.py:31:        elif self.true_val.upper() in cleaned_upper_text:
langchain/output_parsers/boolean.py:38:                f"{self.true_val} or {self.false_val}. Received {text}."
/usr/bin/bash: line 1: python: command not found

~~~

**Solver note**

~~~
The existing parser matches substrings, so it wrongly reads "Yes … not" as NO. I'll check the issue's exact text along with the failing cases, tests first, and then find the interpreter.


~~~

#### 3. bash

~~~
cd /testbed/libs/langchain; ls -a . /testbed | head -60; which -a python3 poetry uv conda; ls -d /opt/* /venv* /root/.venv* /root/.cache/pypoetry/virtualenvs/* /opt/*conda*/envs/* 2>/dev/null; find / -name "python*" -path "*bin*" -not -path "/proc/*" 2>/dev/null | head -20; ls tests/unit_tests/retrievers tests/unit_tests/retrievers/document_compressors; git show 5afb24216 --stat | cat; grep -rn "pytest.raises" tests/unit_tests/output_parsers | head -5
~~~

**Result 3**

~~~
exit code 0, 0.5s
.:
.
..
.dockerignore
.flake8
Dockerfile
LICENSE
Makefile
README.md
dev.Dockerfile
langchain
poetry.lock
poetry.toml
pyproject.toml
scripts
tests

/testbed:
.
..
.devcontainer
.git
.gitattributes
.github
.gitignore
.readthedocs.yaml
CITATION.cff
LICENSE
MIGRATE.md
Makefile
README.md
SECURITY.md
cookbook
docker
docs
libs
poetry.lock
poetry.toml
pyproject.toml
templates
/usr/bin/python3
/bin/python3
/root/.local/bin/poetry
/root/.local/share/pypoetry/venv/bin/python3
/root/.local/share/pypoetry/venv/bin/python
/root/.local/share/pypoetry/venv/bin/python3.10
/usr/bin/python3
/usr/bin/python3.10
/usr/bin/python3.10-config
/usr/bin/python3-config
/usr/share/binfmts/python3.10
/usr/lib/binfmt.d/python3.10.conf
tests/unit_tests/retrievers:
__init__.py
document_compressors
parrot_retriever.py
self_query
sequential_retriever.py
test_ensemble.py
test_imports.py
test_multi_query.py
test_multi_vector.py
test_parent_document.py
test_time_weighted_retriever.py
test_web_research.py

tests/unit_tests/retrievers/document_compressors:
__init__.py
test_cohere_rerank.py
test_cross_encoder_reranker.py
commit 5afb242161488f16dcd7e35916ed582f9c4b5b56
Author: [author removed]
Date:   Mon Feb 26 02:48:33 2024 +0000

    langchain[patch]: Make BooleanOutputParser more robust to non-binary responses (#17810)

    - **Description:** I encountered this error when I tried to use
    LLMChainFilter. Even if the message slightly differs, like `Not relevant
    (NO)` this results in an error. It has been reported already here:
    https://github.com/langchain-ai/langchain/issues/. This change hopefully
    makes it more robust.
    - **Issue:**  #11408
    - **Dependencies:** No
    - **Twitter handle:** dokatox

 libs/langchain/langchain/output_parsers/boolean.py  | 21 ++++++++++++++++-----
 .../output_parsers/test_boolean_parser.py           | 11 +++++++++++
 2 files changed, 27 insertions(+), 5 deletions(-)

~~~

#### 4. bash

~~~
cd /testbed; grep -n "BooleanOutputParser" -B3 -A12 libs/core/langchain_core/output_parsers/base.py | head -60; sed -n 1,60p libs/langchain/tests/unit_tests/llms/fake_llm.py
~~~

**Result 4**

~~~
exit code 0, 0.1s
127-    Example:
128-        .. code-block:: python
129-
130:            class BooleanOutputParser(BaseOutputParser[bool]):
131-                true_val: str = "YES"
132-                false_val: str = "NO"
133-
134-                def parse(self, text: str) -> bool:
135-                    cleaned_text = text.strip().upper()
136-                    if cleaned_text not in (self.true_val.upper(), self.false_val.upper()):
137-                        raise OutputParserException(
138:                            f"BooleanOutputParser expected output value to either be "
139-                            f"{self.true_val} or {self.false_val} (case-insensitive). "
140-                            f"Received {cleaned_text}."
141-                        )
142-                    return cleaned_text == self.true_val.upper()
143-
144-                @property
145-                def _type(self) -> str:
146-                    return "boolean_output_parser"
147-    """  # noqa: E501
148-
149-    @property
150-    def InputType(self) -> Any:
"""Fake LLM wrapper for testing purposes."""
from typing import Any, Dict, List, Mapping, Optional, cast

from langchain_core.language_models.llms import LLM
from langchain_core.pydantic_v1 import validator

from langchain.callbacks.manager import CallbackManagerForLLMRun


class FakeLLM(LLM):
    """Fake LLM wrapper for testing purposes."""

    queries: Optional[Mapping] = None
    sequential_responses: Optional[bool] = False
    response_index: int = 0

    @validator("queries", always=True)
    def check_queries_required(
        cls, queries: Optional[Mapping], values: Mapping[str, Any]
    ) -> Optional[Mapping]:
        if values.get("sequential_response") and not queries:
            raise ValueError(
                "queries is required when sequential_response is set to True"
            )
        return queries

    def get_num_tokens(self, text: str) -> int:
        """Return number of tokens."""
        return len(text.split())

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "fake"

    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> str:
        if self.sequential_responses:
            return self._get_next_response_in_sequence
        if self.queries is not None:
            return self.queries[prompt]
        if stop is None:
            return "foo"
        else:
            return "bar"

    @property
    def _identifying_params(self) -> Dict[str, Any]:
        return {}

    @property
    def _get_next_response_in_sequence(self) -> str:
        queries = cast(Mapping, self.queries)
        response = queries[list(queries.keys())[self.response_index]]
        self.response_index = self.response_index + 1

~~~

#### 5. edit

~~~
{
 "path": "/testbed/libs/langchain/tests/unit_tests/output_parsers/test_boolean_parser.py",
 "old": "from langchain.output_parsers.boolean import BooleanOutputParser\n\n",
 "new": "import pytest\n\nfrom langchain.output_parsers.boolean import BooleanOutputParser\n\n\n@pytest.mark.parametrize(\n    \"text,expected\",\n    [\n        # The response reported in the issue\n        (\n            \"Yes, the context is relevant to the question as it provides \"\n            \"information about the problem in the.\",\n            True,\n        ),\n        # Words that merely contain one of the values\n        (\"NOW this is relevant (YES)\", True),\n        (\"Yes, it is a known fact and does not need another source.\", True),\n        (\"No, yesterday's weather is unrelated.\", False),\n        # Surrounding punctuation, markup and whitespace\n        (\"\\n YES.\\n\", True),\n        (\"**No**\", False),\n        (\"__yes__\", True),\n        (\"Relevant:\\nno\\nThe context is about eyes.\", False),\n        # Repeating the same answer is not ambiguous\n        (\"Yes. YES!\", True),\n    ],\n)\ndef test_boolean_output_parser_whole_words(text: str, expected: bool) -> None:\n    assert BooleanOutputParser().parse(text) is expected\n\n\n@pytest.mark.parametrize(\"text\", [\"YES NO\", \"yes and no\", \"Yes/No\"])\ndef test_boolean_output_parser_ambiguous(text: str) -> None:\n    with pytest.raises(ValueError, match=\"Ambiguous response. Both YES and NO in\"):\n        BooleanOutputParser().parse(text)\n\n\n@pytest.mark.parametrize(\"text\", [\"\", \"BOOM\", \"I do not know\", \"yesterday\"])\ndef test_boolean_output_parser_neither(text: str) -> None:\n    with pytest.raises(ValueError, match=\"to include either YES or NO\"):\n        BooleanOutputParser().parse(text)\n\n\n@pytest.mark.parametrize(\n    \"true_val,false_val,text,expected\",\n    [\n        (\"true\", \"false\", \"TRUE, it is\", True),\n        (\"1\", \"0\", \"0\", False),\n        (\"1\", \"0\", \"1 (score 10)\", True),\n        # Values are literal text, not regular expressions\n        (\"(+)\", \"(-)\", \"Answer: (+)\", True),\n        (\"Y.\", \"N.\", \"NO Y.\", True),\n        # One value contained in the other\n        (\"RELEVANT\", \"NOT RELEVANT\", \"Not relevant.\", False),\n        (\"RELEVANT\", \"NOT RELEVANT\", \"Relevant.\", True),\n    ],\n)\ndef test_boolean_output_parser_custom_values(\n    true_val: str, false_val: str, text: str, expected: bool\n) -> None:\n    parser = BooleanOutputParser(true_val=true_val, false_val=false_val)\n    assert parser.parse(text) is expected\n\n\ndef test_boolean_output_parser_output_type() -> None:\n    assert BooleanOutputParser().OutputType is bool\n\n"
}
~~~

**Result 5**

~~~
Edited /testbed/libs/langchain/tests/unit_tests/output_parsers/test_boolean_parser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/libs/langchain/tests/unit_tests/retrievers/document_compressors/test_chain_filter.py",
 "content": "from langchain_core.documents import Document\n\nfrom langchain.retrievers.document_compressors import LLMChainFilter\nfrom tests.unit_tests.llms.fake_llm import FakeLLM\n\n\ndef test_llm_chain_filter_verbose_responses() -> None:\n    llm = FakeLLM(\n        queries={\n            \"first\": \"Yes, the context is relevant and needs no further... \"\n            \"nothing else is known.\".replace(\"no further... \", \"\"),\n            \"second\": \"No, the context is about yesterday's weather.\",\n        },\n        sequential_responses=True,\n    )\n    docs = [Document(page_content=\"relevant\"), Document(page_content=\"unrelated\")]\n    result = LLMChainFilter.from_llm(llm).compress_documents(docs, \"question\")\n    assert result == docs[:1]\n"
}
~~~

**Result 6**

~~~
Created /testbed/libs/langchain/tests/unit_tests/retrievers/document_compressors/test_chain_filter.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed/libs/langchain; python3 -c 'import langchain; print(langchain.__file__)'; python3 -m pytest -q tests/unit_tests/output_parsers/test_boolean_parser.py tests/unit_tests/retrievers/document_compressors/test_chain_filter.py 2>&1 | tail -40
~~~

**Result 7**

~~~
exit code 0, 0.8s
/testbed/libs/langchain/langchain/__init__.py
ERROR: usage: __main__.py [options] [file_or_dir] [file_or_dir] [...]
__main__.py: error: unrecognized arguments: --snapshot-warn-unused
  inifile: /testbed/libs/langchain/pyproject.toml
  rootdir: /testbed/libs/langchain


~~~

**Assistant**

~~~
I'll tidy an awkward fixture string in my test, then run without the missing snapshot plugin's options.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/libs/langchain/tests/unit_tests/retrievers/document_compressors/test_chain_filter.py",
 "old": "            \"first\": \"Yes, the context is relevant and needs no further... \"\n            \"nothing else is known.\".replace(\"no further... \", \"\"),",
 "new": "            \"first\": \"Yes, the context is relevant and states a known fact.\","
}
~~~

**Result 8**

~~~
Edited /testbed/libs/langchain/tests/unit_tests/retrievers/document_compressors/test_chain_filter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed/libs/langchain; python3 -m pytest -q -o addopts="" tests/unit_tests/output_parsers/test_boolean_parser.py tests/unit_tests/retrievers/document_compressors/test_chain_filter.py 2>&1 | grep -v Warning | tail -40
~~~

**Result 9**

~~~
exit code 0, 2.5s
self = BooleanOutputParser()
text = 'Yes, the context is relevant and states a known fact.'

    def parse(self, text: str) -> bool:
        """Parse the output of an LLM call to a boolean.

        Args:
            text: output of a language model

        Returns:
            boolean

        """
        cleaned_upper_text = text.strip().upper()
        if (
            self.true_val.upper() in cleaned_upper_text
            and self.false_val.upper() in cleaned_upper_text
        ):
>           raise ValueError(
                f"Ambiguous response. Both {self.true_val} and {self.false_val} in "
                f"received: {text}."
E               ValueError: Ambiguous response. Both YES and NO in received: Yes, the context is relevant and states a known fact..

langchain/output_parsers/boolean.py:27: ValueError
=============================== warnings summary ===============================
tests/unit_tests/retrievers/document_compressors/test_chain_filter.py::test_llm_chain_filter_verbose_responses
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_whole_words[NOW this is relevant (YES)-True]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_whole_words[Yes, it is a known fact and does not need another source.-True]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_whole_words[No, yesterday's weather is unrelated.-False]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_whole_words[Relevant:\nno\nThe context is about eyes.-False]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_neither[I do not know]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_neither[yesterday]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_custom_values[1-0-1 (score 10)-True]
FAILED tests/unit_tests/output_parsers/test_boolean_parser.py::test_boolean_output_parser_custom_values[RELEVANT-NOT RELEVANT-Not relevant.-False]
FAILED tests/unit_tests/retrievers/document_compressors/test_chain_filter.py::test_llm_chain_filter_verbose_responses
9 failed, 17 passed, 1 warning in 2.05s

~~~

**Assistant**

~~~
The failures are the expected ones: words such as "known", "NOW" and "yesterday" are being read as answers. The issue's exact string already parses. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/libs/langchain/langchain/output_parsers/boolean.py",
 "old": "        cleaned_upper_text = text.strip().upper()\n        if (\n            self.true_val.upper() in cleaned_upper_text\n            and self.false_val.upper() in cleaned_upper_text\n        ):\n            raise ValueError(\n                f\"Ambiguous response. Both {self.true_val} and {self.false_val} in \"\n                f\"received: {text}.\"\n            )\n        elif self.true_val.upper() in cleaned_upper_text:\n            return True\n        elif self.false_val.upper() in cleaned_upper_text:\n            return False",
 "new": "        true_val, false_val = self.true_val.upper(), self.false_val.upper()\n        # Only match the values as whole words, so that e.g. \"know\" is not read as\n        # \"NO\". Underscores count as boundaries to allow for markdown (\"__YES__\").\n        # The longest value goes first in case it contains the other one.\n        values = \"|\".join(\n            re.escape(val) for val in sorted((true_val, false_val), key=len)[::-1]\n        )\n        found = set(re.findall(rf\"(?<![^\\W_])(?:{values})(?![^\\W_])\", text.upper()))\n        if true_val in found and false_val in found:\n            raise ValueError(\n                f\"Ambiguous response. Both {self.true_val} and {self.false_val} in \"\n                f\"received: {text}.\"\n            )\n        elif true_val in found:\n            return True\n        elif false_val in found:\n            return False"
}
~~~

**Result 10**

~~~
Edited /testbed/libs/langchain/langchain/output_parsers/boolean.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/libs/langchain/langchain/output_parsers/boolean.py",
 "old": "from langchain_core.output_parsers import BaseOutputParser\n",
 "new": "import re\n\nfrom langchain_core.output_parsers import BaseOutputParser\n"
}
~~~

**Result 11**

~~~
Edited /testbed/libs/langchain/langchain/output_parsers/boolean.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/libs/langchain/langchain/output_parsers/boolean.py",
 "old": "        \"\"\"Parse the output of an LLM call to a boolean.\n\n        Args:\n            text: output of a language model\n\n        Returns:\n            boolean\n\n        \"\"\"",
 "new": "        \"\"\"Parse the output of an LLM call to a boolean.\n\n        The text may contain more than the value itself, as long as exactly one of\n        `true_val` and `false_val` occurs in it as a whole word (case-insensitive).\n\n        Args:\n            text: output of a language model\n\n        Returns:\n            boolean\n\n        Raises:\n            ValueError: If the text contains both values or neither of them.\n        \"\"\""
}
~~~

**Result 12**

~~~
Edited /testbed/libs/langchain/langchain/output_parsers/boolean.py (1 replacement(s)).
~~~

#### 13. bash

~~~
cd /testbed/libs/langchain; python3 -m pytest -q -o addopts="" tests/unit_tests/output_parsers tests/unit_tests/retrievers 2>&1 | tail -15; python3 -m ruff check langchain/output_parsers/boolean.py; python3 -m ruff format --diff langchain/output_parsers/boolean.py; git status --short; git diff langchain
~~~

**Result 13**

~~~
exit code 0, 2.2s

langchain/retrievers/__init__.py:46
  /testbed/libs/langchain/langchain/retrievers/__init__.py:46: LangChainDeprecationWarning: Importing this retriever from langchain is deprecated. Importing it from langchain will no longer be supported as of langchain==0.2.0. Please import from langchain-community instead:

  `from langchain_community.retrievers import __bases__`.

  To install langchain-community run `pip install -U langchain-community`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/unit_tests/output_parsers/test_pandas_dataframe_parser.py
ERROR tests/unit_tests/retrievers/document_compressors/test_cohere_rerank.py
!!!!!!!!!!!!!!!!!!! Interrupted: 2 errors during collection !!!!!!!!!!!!!!!!!!!!
7 warnings, 2 errors in 1.11s
1 file already formatted
 M langchain/output_parsers/boolean.py
 M tests/unit_tests/output_parsers/test_boolean_parser.py
?? tests/unit_tests/retrievers/document_compressors/test_chain_filter.py
diff --git a/libs/langchain/langchain/output_parsers/boolean.py b/libs/langchain/langchain/output_parsers/boolean.py
index c9e6dc615..99f743e84 100644
--- a/libs/langchain/langchain/output_parsers/boolean.py
+++ b/libs/langchain/langchain/output_parsers/boolean.py
@@ -1,3 +1,5 @@
+import re
+
 from langchain_core.output_parsers import BaseOutputParser


@@ -12,25 +14,34 @@ class BooleanOutputParser(BaseOutputParser[bool]):
     def parse(self, text: str) -> bool:
         """Parse the output of an LLM call to a boolean.

+        The text may contain more than the value itself, as long as exactly one of
+        `true_val` and `false_val` occurs in it as a whole word (case-insensitive).
+
         Args:
             text: output of a language model

         Returns:
             boolean

+        Raises:
+            ValueError: If the text contains both values or neither of them.
         """
-        cleaned_upper_text = text.strip().upper()
-        if (
-            self.true_val.upper() in cleaned_upper_text
-            and self.false_val.upper() in cleaned_upper_text
-        ):
+        true_val, false_val = self.true_val.upper(), self.false_val.upper()
+        # Only match the values as whole words, so that e.g. "know" is not read as
+        # "NO". Underscores count as boundaries to allow for markdown ("__YES__").
+        # The longest value goes first in case it contains the other one.
+        values = "|".join(
+            re.escape(val) for val in sorted((true_val, false_val), key=len)[::-1]
+        )
+        found = set(re.findall(rf"(?<![^\W_])(?:{values})(?![^\W_])", text.upper()))
+        if true_val in found and false_val in found:
             raise ValueError(
                 f"Ambiguous response. Both {self.true_val} and {self.false_val} in "
                 f"received: {text}."
             )
-        elif self.true_val.upper() in cleaned_upper_text:
+        elif true_val in found:
             return True
-        elif self.false_val.upper() in cleaned_upper_text:
+        elif false_val in found:
             return False
         else:
             raise ValueError(

~~~

#### 14. edit

~~~
{
 "path": "/testbed/libs/langchain/langchain/output_parsers/boolean.py",
 "old": "            re.escape(val) for val in sorted((true_val, false_val), key=len)[::-1]\n        )",
 "new": "            re.escape(val)\n            for val in sorted((true_val, false_val), key=len, reverse=True)\n        )"
}
~~~

**Result 14**

~~~
Edited /testbed/libs/langchain/langchain/output_parsers/boolean.py (1 replacement(s)).
~~~

#### 15. bash

~~~
cd /testbed/libs/langchain; python3 -m pytest -q -o addopts="" --continue-on-collection-errors tests/unit_tests/output_parsers tests/unit_tests/retrievers 2>&1 | grep -E "^E  |^(FAILED|ERROR)|passed"; python3 -m ruff check langchain/output_parsers tests/unit_tests/output_parsers tests/unit_tests/retrievers; python3 -m ruff format --diff langchain/output_parsers tests/unit_tests/output_parsers tests/unit_tests/retrievers
~~~

**Result 15**

~~~
exit code 0, 2.5s
E   ModuleNotFoundError: No module named 'pandas'
E   ModuleNotFoundError: No module named 'pytest_mock'
E           ImportError: Cannot import lark, please install it with 'pip install lark'.
E           ImportError: Cannot import lark, please install it with 'pip install lark'.
ERROR tests/unit_tests/output_parsers/test_pandas_dataframe_parser.py
ERROR tests/unit_tests/retrievers/document_compressors/test_cohere_rerank.py
ERROR tests/unit_tests/retrievers/self_query/test_base.py::test__get_relevant_documents
ERROR tests/unit_tests/retrievers/self_query/test_base.py::test__aget_relevant_documents
167 passed, 7 skipped, 42 warnings, 4 errors in 1.21s
68 files already formatted

~~~

**Assistant**

~~~
I fixed `BooleanOutputParser` so that verbose answers from the model no longer break `LLMChainFilter`. All the new and existing output-parser and retriever tests that can run here pass. Four tests or test files couldn't run because `pandas`, `pytest_mock` and `lark` aren't installed in this environment.

**Cause:** The strict check from 0.0.308 had already been loosened, so the exact response in the issue parses in the current code. But the looser version looked for `YES` and `NO` anywhere in the text, even inside other words. An answer like "Yes, … a k**no**wn fact" or "**NO**W this is relevant (YES)" therefore still raised an "Ambiguous response" error.

**Fix (`libs/langchain/langchain/output_parsers/boolean.py`):**
- **Whole words only:** `true_val` and `false_val` now match only as whole words, ignoring case. Surrounding punctuation or markdown such as `**No**` or `__yes__` is fine.
- **Custom values:** these are treated as plain text, and one value may contain the other, such as `RELEVANT` and `NOT RELEVANT`.
- **Errors:** responses with both values or neither still raise the same `ValueError` messages.

**Behaviour change:** a reply like "Not relevant", with no actual "no" in it, used to count as `False` only because "Not" starts with "No". It now raises the "expected output value to include either YES or NO" error.

I extended `test_boolean_parser.py` with the issue's response, words that contain yes/no, ambiguous and missing answers, and custom values. I also added `test_chain_filter.py`, which runs `LLMChainFilter.from_llm` on verbose answers. As you noted, these test changes won't be in the patch.
~~~

Session completed.
