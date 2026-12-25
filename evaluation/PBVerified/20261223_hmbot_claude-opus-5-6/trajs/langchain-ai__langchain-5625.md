# langchain-ai__langchain-5625

Local evaluation result: unresolved.

Submitted patch SHA-256: `2cd1feabc7093d69d7bd0ee440f744fc125efc1170d6e98e55c93f8e08b510fb`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat langchain/text_splitter.py; grep -rn "text_splitter import\|_split_text\|separators\?=" --include=*.py . | grep -v "^./langchain/text_splitter.py" | head -60
~~~

**Result 1**

~~~
exit code 0, 0.4s
d0d89d39 bump version to 190 (#5704)
b64c39df top_k and top_p transposed in vertexai (#5673)
3fb0e487 sqlalchemy MovedIn20Warning declarative_base DEPRICATION fix  (#5676)
 D .dockerignore
 M Dockerfile
"""Functionality for splitting text."""
from __future__ import annotations

import copy
import logging
import re
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum
from typing import (
    AbstractSet,
    Any,
    Callable,
    Collection,
    Iterable,
    List,
    Literal,
    Optional,
    Sequence,
    Type,
    TypeVar,
    Union,
)

from langchain.docstore.document import Document
from langchain.schema import BaseDocumentTransformer

logger = logging.getLogger(__name__)

TS = TypeVar("TS", bound="TextSplitter")


def _split_text(text: str, separator: str, keep_separator: bool) -> List[str]:
    # Now that we have the separator, split the text
    if separator:
        if keep_separator:
            # The parentheses in the pattern keep the delimiters in the result.
            _splits = re.split(f"({separator})", text)
            splits = [_splits[i] + _splits[i + 1] for i in range(1, len(_splits), 2)]
            if len(_splits) % 2 == 0:
                splits += _splits[-1:]
            splits = [_splits[0]] + splits
        else:
            splits = text.split(separator)
    else:
        splits = list(text)
    return [s for s in splits if s != ""]


class TextSplitter(BaseDocumentTransformer, ABC):
    """Interface for splitting text into chunks."""

    def __init__(
        self,
        chunk_size: int = 4000,
        chunk_overlap: int = 200,
        length_function: Callable[[str], int] = len,
        keep_separator: bool = False,
    ):
        """Create a new TextSplitter.

        Args:
            chunk_size: Maximum size of chunks to return
            chunk_overlap: Overlap in characters between chunks
            length_function: Function that measures the length of given chunks
            keep_separator: Whether or not to keep the separator in the chunks
        """
        if chunk_overlap > chunk_size:
            raise ValueError(
                f"Got a larger chunk overlap ({chunk_overlap}) than chunk size "
                f"({chunk_size}), should be smaller."
            )
        self._chunk_size = chunk_size
        self._chunk_overlap = chunk_overlap
        self._length_function = length_function
        self._keep_separator = keep_separator

    @abstractmethod
    def split_text(self, text: str) -> List[str]:
        """Split text into multiple components."""

    def create_documents(
        self, texts: List[str], metadatas: Optional[List[dict]] = None
    ) -> List[Document]:
        """Create documents from a list of texts."""
        _metadatas = metadatas or [{}] * len(texts)
        documents = []
        for i, text in enumerate(texts):
            for chunk in self.split_text(text):
                new_doc = Document(
                    page_content=chunk, metadata=copy.deepcopy(_metadatas[i])
                )
                documents.append(new_doc)
        return documents

    def split_documents(self, documents: Iterable[Document]) -> List[Document]:
        """Split documents."""
        texts, metadatas = [], []
        for doc in documents:
            texts.append(doc.page_content)
            metadatas.append(doc.metadata)
        return self.create_documents(texts, metadatas=metadatas)

    def _join_docs(self, docs: List[str], separator: str) -> Optional[str]:
        text = separator.join(docs)
        text = text.strip()
        if text == "":
            return None
        else:
            return text

    def _merge_splits(self, splits: Iterable[str], separator: str) -> List[str]:
        # We now want to combine these smaller pieces into medium size
        # chunks to send to the LLM.
        separator_len = self._length_function(separator)

        docs = []
        current_doc: List[str] = []
        total = 0
        for d in splits:
            _len = self._length_function(d)
            if (
                total + _len + (separator_len if len(current_doc) > 0 else 0)
                > self._chunk_size
            ):
                if total > self._chunk_size:
                    logger.warning(
                        f"Created a chunk of size {total}, "
                        f"which is longer than the specified {self._chunk_size}"
                    )
                if len(current_doc) > 0:
                    doc = self._join_docs(current_doc, separator)
                    if doc is not None:
                        docs.append(doc)
                    # Keep on popping if:
                    # - we have a larger chunk than in the chunk overlap
                    # - or if we still have any chunks and the length is long
                    while total > self._chunk_overlap or (
                        total + _len + (separator_len if len(current_doc) > 0 else 0)
                        > self._chunk_size
                        and total > 0
                    ):
                        total -= self._length_function(current_doc[0]) + (
                            separator_len if len(current_doc) > 1 else 0
                        )
                        current_doc = current_doc[1:]
            current_doc.append(d)
            total += _len + (separator_len if len(current_doc) > 1 else 0)
        doc = self._join_docs(current_doc, separator)
        if doc is not None:
            docs.append(doc)
        return docs

    @classmethod
    def from_huggingface_tokenizer(cls, tokenizer: Any, **kwargs: Any) -> TextSplitter:
        """Text splitter that uses HuggingFace tokenizer to count length."""
        try:
            from transformers import PreTrainedTokenizerBase

            if not isinstance(tokenizer, PreTrainedTokenizerBase):
                raise ValueError(
                    "Tokenizer received was not an instance of PreTrainedTokenizerBas
...[17899 characters omitted]...
   "\n###### ",
                # Note the alternative syntax for headings (below) is not handled here
                # Heading level 2
                # ---------------
                # End of code block
                "```\n\n",
                # Horizontal lines
                "\n\n***\n\n",
                "\n\n---\n\n",
                "\n\n___\n\n",
                # Note that this splitter doesn't handle horizontal lines defined
                # by *three or more* of ***, ---, or ___, but this is not handled
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.LATEX:
            return [
                # First, try to split along Latex sections
                "\n\\chapter{",
                "\n\\section{",
                "\n\\subsection{",
                "\n\\subsubsection{",
                # Now split by environments
                "\n\\begin{enumerate}",
                "\n\\begin{itemize}",
                "\n\\begin{description}",
                "\n\\begin{list}",
                "\n\\begin{quote}",
                "\n\\begin{quotation}",
                "\n\\begin{verse}",
                "\n\\begin{verbatim}",
                ## Now split by math environments
                "\n\\begin{align}",
                "$$",
                "$",
                # Now split by the normal type of lines
                " ",
                "",
            ]
        elif language == Language.HTML:
            return [
                # First, try to split along HTML tags
                "<body>",
                "<div>",
                "<p>",
                "<br>",
                "<li>",
                "<h1>",
                "<h2>",
                "<h3>",
                "<h4>",
                "<h5>",
                "<h6>",
                "<span>",
                "<table>",
                "<tr>",
                "<td>",
                "<th>",
                "<ul>",
                "<ol>",
                "<header>",
                "<footer>",
                "<nav>",
                # Head
                "<head>",
                "<style>",
                "<script>",
                "<meta>",
                "<title>",
                "",
            ]
        else:
            raise ValueError(
                f"Language {language} is not supported! "
                f"Please choose from {list(Language)}"
            )


class NLTKTextSplitter(TextSplitter):
    """Implementation of splitting text that looks at sentences using NLTK."""

    def __init__(self, separator: str = "\n\n", **kwargs: Any):
        """Initialize the NLTK splitter."""
        super().__init__(**kwargs)
        try:
            from nltk.tokenize import sent_tokenize

            self._tokenizer = sent_tokenize
        except ImportError:
            raise ImportError(
                "NLTK is not installed, please install it with `pip install nltk`."
            )
        self._separator = separator

    def split_text(self, text: str) -> List[str]:
        """Split incoming text and return chunks."""
        # First we naively split the large input into a bunch of smaller ones.
        splits = self._tokenizer(text)
        return self._merge_splits(splits, self._separator)


class SpacyTextSplitter(TextSplitter):
    """Implementation of splitting text that looks at sentences using Spacy."""

    def __init__(
        self, separator: str = "\n\n", pipeline: str = "en_core_web_sm", **kwargs: Any
    ):
        """Initialize the spacy text splitter."""
        super().__init__(**kwargs)
        try:
            import spacy
        except ImportError:
            raise ImportError(
                "Spacy is not installed, please install it with `pip install spacy`."
            )
        self._tokenizer = spacy.load(pipeline)
        self._separator = separator

    def split_text(self, text: str) -> List[str]:
        """Split incoming text and return chunks."""
        splits = (str(s) for s in self._tokenizer(text).sents)
        return self._merge_splits(splits, self._separator)


# For backwards compatibility
class PythonCodeTextSplitter(RecursiveCharacterTextSplitter):
    """Attempts to split the text along Python syntax."""

    def __init__(self, **kwargs: Any):
        """Initialize a PythonCodeTextSplitter."""
        separators = self.get_separators_for_language(Language.PYTHON)
        super().__init__(separators=separators, **kwargs)


class MarkdownTextSplitter(RecursiveCharacterTextSplitter):
    """Attempts to split the text along Markdown-formatted headings."""

    def __init__(self, **kwargs: Any):
        """Initialize a MarkdownTextSplitter."""
        separators = self.get_separators_for_language(Language.MARKDOWN)
        super().__init__(separators=separators, **kwargs)


class LatexTextSplitter(RecursiveCharacterTextSplitter):
    """Attempts to split the text along Latex-formatted layout elements."""

    def __init__(self, **kwargs: Any):
        """Initialize a LatexTextSplitter."""
        separators = self.get_separators_for_language(Language.LATEX)
        super().__init__(separators=separators, **kwargs)
./tests/integration_tests/test_nlp_text_splitters.py:4:from langchain.text_splitter import NLTKTextSplitter, SpacyTextSplitter
./tests/integration_tests/test_nlp_text_splitters.py:23:    splitter = NLTKTextSplitter(separator=separator)
./tests/integration_tests/test_nlp_text_splitters.py:33:    splitter = SpacyTextSplitter(separator=separator)
./tests/integration_tests/vectorstores/conftest.py:10:from langchain.text_splitter import CharacterTextSplitter
./tests/integration_tests/test_text_splitter.py:5:from langchain.text_splitter import (
./tests/integration_tests/test_text_splitter.py:24:        tokenizer, separator=" ", chunk_size=1, chunk_overlap=0
./tests/integration_tests/test_text_splitter.py:68:def test_sentence_transformers_split_text() -> None:
./tests/integration_tests/retrievers/document_compressors/test_base.py:9:from langchain.text_splitter import CharacterTextSplitter
./tests/integration_tests/retrievers/document_compressors/test_base.py:14:    splitter = CharacterTextSplitter(chunk_size=20, chunk_overlap=0, separator=". ")
./tests/unit_tests/document_loaders/test_bshtml.py:16:    loader = BSHTMLLoader(str(file_path), get_text_separator="|")
./tests/unit_tests/document_loaders/parsers/test_html_parsers.py:18:    parser = BS4HTMLParser(get_text_separator="|")
./tests/unit_tests/test_text_splitter.py:5:from langchain.text_splitter import (
./tests/unit_tests/test_text_splitter.py:29:    splitter = CharacterTextSplitter(separator=" ", chunk_size=7, chunk_overlap=3)
./tests/unit_tests/test_text_splitter.py:38:    splitter = CharacterTextSplitter(separator=" ", chunk_size=2, chunk_overlap=0)
./tests/unit_tests/test_text_splitter.py:47:    splitter = CharacterTextSplitter(separator=" ", chunk_size=2, chunk_overlap=0)
./tests/unit_tests/test_text_splitter.py:56:    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=1)
./tests/unit_tests/test_text_splitter.py:65:    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=1)
./tests/unit_tests/test_text_splitter.py:74:    splitter = CharacterTextSplitter(separator=" ", chunk_size=1, chunk_overlap=1)
./tests/unit_tests/test_text_splitter.py:88:    splitter = CharacterTextSplitter(separator=" ", chunk_size=9, chunk_overlap=2)
./tests/unit_tests/test_text_splitter.py:91:    output = splitter._merge_splits(splits, separator=" ")
./tests/unit_tests/test_text_splitter.py:98:    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
./tests/unit_tests/test_text_splitter.py:111:    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
./tests/unit_tests/test_text_splitter.py:124:    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
./tests/unit_tests/test_text_splitter.py:169:    splitter = CharacterTextSplitter(separator="", chunk_size=1, chunk_overlap=0)
./tests/unit_tests/prompts/test_few_shot_with_templates.py:31:        example_separator="\n",
./tests/unit_tests/prompts/test_few_shot.py:99:        example_separator="\n",
./tests/unit_tests/prompts/test_few_shot.py:126:        example_separator="\n",
./tests/unit_tests/prompts/test_few_shot.py:153:        example_separator="\n",
./tests/unit_tests/prompts/test_few_shot.py:179:        example_separator="\n",
./tests/unit_tests/prompts/test_prompt.py:85:        example_separator=example_separator,
./langchain/indexes/vectorstore.py:13:from langchain.text_splitter import RecursiveCharacterTextSplitter, TextSplitter
./langchain/llms/human.py:77:            separator=self.separator, stop=stop, **self.input_kwargs
./langchain/document_loaders/gitbook.py:69:        content = page_content_raw.get_text(separator="\n").strip()
./langchain/document_loaders/telegram.py:11:from langchain.text_splitter import RecursiveCharacterTextSplitter
./langchain/document_loaders/telegram.py:67:            separators=["\n\n", "\n", ".", "!", "?", ",", " ", ""],
./langchain/document_loaders/generic.py:10:from langchain.text_splitter import TextSplitter
./langchain/document_loaders/mediawikidump.py:21:            from langchain.text_splitter import RecursiveCharacterTextSplitter
./langchain/document_loaders/base.py:7:from langchain.text_splitter import RecursiveCharacterTextSplitter, TextSplitter
./langchain/chains/qa_generation/base.py:14:from langchain.text_splitter import RecursiveCharacterTextSplitter, TextSplitter
./langchain/chains/mapreduce.py:21:from langchain.text_splitter import TextSplitter
./langchain/chains/constitutional_ai/prompts.py:70:    example_separator="\n === \n",
./langchain/chains/constitutional_ai/prompts.py:93:    example_separator="\n === \n",
./langchain/chains/combine_documents/base.py:15:from langchain.text_splitter import RecursiveCharacterTextSplitter, TextSplitter

~~~

#### 2. bash

~~~
cd /testbed; cat tests/unit_tests/test_text_splitter.py; git log --oneline -15 -- langchain/text_splitter.py; grep -rn "separator" docs --include=*.ipynb --include=*.md --include=*.rst | grep -i "split\|regex" | cut -c1-250 | head -40
~~~

**Result 2**

~~~
exit code 0, 0.2s
"""Test text splitting functionality."""
import pytest

from langchain.docstore.document import Document
from langchain.text_splitter import (
    CharacterTextSplitter,
    Language,
    PythonCodeTextSplitter,
    RecursiveCharacterTextSplitter,
)

FAKE_PYTHON_TEXT = """
class Foo:

    def bar():


def foo():

def testing_func():

def bar():
"""


def test_character_text_splitter() -> None:
    """Test splitting by character count."""
    text = "foo bar baz 123"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=7, chunk_overlap=3)
    output = splitter.split_text(text)
    expected_output = ["foo bar", "bar baz", "baz 123"]
    assert output == expected_output


def test_character_text_splitter_empty_doc() -> None:
    """Test splitting by character count doesn't create empty documents."""
    text = "foo  bar"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=2, chunk_overlap=0)
    output = splitter.split_text(text)
    expected_output = ["foo", "bar"]
    assert output == expected_output


def test_character_text_splitter_separtor_empty_doc() -> None:
    """Test edge cases are separators."""
    text = "f b"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=2, chunk_overlap=0)
    output = splitter.split_text(text)
    expected_output = ["f", "b"]
    assert output == expected_output


def test_character_text_splitter_long() -> None:
    """Test splitting by character count on long words."""
    text = "foo bar baz a a"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=1)
    output = splitter.split_text(text)
    expected_output = ["foo", "bar", "baz", "a a"]
    assert output == expected_output


def test_character_text_splitter_short_words_first() -> None:
    """Test splitting by character count when shorter words are first."""
    text = "a a foo bar baz"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=1)
    output = splitter.split_text(text)
    expected_output = ["a a", "foo", "bar", "baz"]
    assert output == expected_output


def test_character_text_splitter_longer_words() -> None:
    """Test splitting by characters when splits not found easily."""
    text = "foo bar baz 123"
    splitter = CharacterTextSplitter(separator=" ", chunk_size=1, chunk_overlap=1)
    output = splitter.split_text(text)
    expected_output = ["foo", "bar", "baz", "123"]
    assert output == expected_output


def test_character_text_splitting_args() -> None:
    """Test invalid arguments."""
    with pytest.raises(ValueError):
        CharacterTextSplitter(chunk_size=2, chunk_overlap=4)


def test_merge_splits() -> None:
    """Test merging splits with a given separator."""
    splitter = CharacterTextSplitter(separator=" ", chunk_size=9, chunk_overlap=2)
    splits = ["foo", "bar", "baz"]
    expected_output = ["foo bar", "baz"]
    output = splitter._merge_splits(splits, separator=" ")
    assert output == expected_output


def test_create_documents() -> None:
    """Test create documents method."""
    texts = ["foo bar", "baz"]
    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
    docs = splitter.create_documents(texts)
    expected_docs = [
        Document(page_content="foo"),
        Document(page_content="bar"),
        Document(page_content="baz"),
    ]
    assert docs == expected_docs


def test_create_documents_with_metadata() -> None:
    """Test create documents with metadata method."""
    texts = ["foo bar", "baz"]
    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
    docs = splitter.create_documents(texts, [{"source": "1"}, {"source": "2"}])
    expected_docs = [
        Document(page_content="foo", metadata={"source": "1"}),
        Document(page_content="bar", metadata={"source": "1"}),
        Document(page_content="baz", metadata={"source": "2"}),
    ]
    assert docs == expected_docs


def test_metadata_not_shallow() -> None:
    """Test that metadatas are not shallow."""
    texts = ["foo bar"]
    splitter = CharacterTextSplitter(separator=" ", chunk_size=3, chunk_overlap=0)
    docs = splitter.create_documents(texts, [{"source": "1"}])
    expected_docs = [
        Document(page_content="foo", metadata={"source": "1"}),
        Document(page_content="bar", metadata={"source": "1"}),
    ]
    assert docs == expected_docs
    docs[0].metadata["foo"] = 1
    assert docs[0].metadata == {"source": "1", "foo": 1}
    assert docs[1].metadata == {"source": "1"}


def test_iterative_text_splitter() -> None:
    """Test iterative text splitter."""
    text = """Hi.\n\nI'm Harrison.\n\nHow? Are? You?\nOkay then f f f f.
This is a weird text to write, but gotta test the splittingggg some how.

Bye!\n\n-H."""
    splitter = RecursiveCharacterTextSplitter(chunk_size=10, chunk_overlap=1)
    output = splitter.split_text(text)
    expected_output = [
        "Hi.",
        "I'm",
        "Harrison.",
        "How? Are?",
        "You?",
        "Okay then",
        "f f f f.",
        "This is a",
        "weird",
        "text to",
        "write,",
        "but gotta",
        "test the",
        "splitting",
        "gggg",
        "some how.",
        "Bye!",
        "-H.",
    ]
    assert output == expected_output


def test_split_documents() -> None:
    """Test split_documents."""
    splitter = CharacterTextSplitter(separator="", chunk_size=1, chunk_overlap=0)
    docs = [
        Document(page_content="foo", metadata={"source": "1"}),
        Document(page_content="bar", metadata={"source": "2"}),
        Document(page_content="baz", metadata={"source": "1"}),
    ]
    expected_output = [
        Document(page_content="f", metadata={"source": "1"}),
        Document(page_content="o", metadata={"source": "1"}),
        Document(page_content="o", metadata={"source": "1"}),
        Document(page_content="b", metadata={"source": "2"}),
        Document(page_content="a", metadata={"source": "2"}),
        Document(page_content="r", metadata={"source": "2"}),
        Document(page_content="b", metadata={"source": "1"}),
        Document(page_content="a", metadata={"source": "1"}),
        Document(page_content="z", metadata={"source": "1"}),
    ]
    assert splitter.split_documents(docs) == expected_output


def test_python_text_splitter() -> None:
    splitter = PythonCodeTextSplitter(chunk_size=30, chunk_overlap=0)
    splits = splitter.split_text(FAKE_PYTHON_TEXT)
    split_0 = """class Foo:\n\n    def bar():"""
    split_1 = """def foo():"""
    split_2 = """def testing_func():"""
    split_3 = """def bar():"""
    expected_splits = [split_0, split_1, split_2, split_3]
    assert splits == expected_splits


CHUNK_SIZE = 16


def test_python_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.PYTHON, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
def hello_world():
    print("Hello, World!")

# Call the function
hello_world()
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "def",
        "hello_world():",
        'print("Hello,',
        'World!")',
        "# Call the",
        "function",
        "hello_world()",
    ]


def test_golang_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.GO, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
package main

import "fmt"

func helloWorld() {
    fmt.Println("Hello, World!")
}

func main() {
    helloWorld()
}
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "package main",
        'import "fmt"',
        "func",
        "helloWorld() {",
        'fmt.Println("He',
        "llo,",
        'World!")',
        "}",
        "func main() {",
        "helloWorld()",
        "}",
    ]


def test_rst_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.RST, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
Sample Document
===============

Section
-------

This is the content of the section.

Lists
-----

- Item 1
- Item 2
- Item 3
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "Sample Document",
        "===============",
        "Section",
        "-------",
        "This is the",
        "content of the",
        "section.",
        "Lists\n-----",
        "- Item 1",
        "- Item 2",
        "- Item 3",
    ]


def test_proto_file_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.PROTO, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
syntax = "proto3";

package example;

message Person {
    string name = 1;
    int32 age = 2;
    repeated string hobbies = 3;
}
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "syntax =",
        '"proto3";',
        "package",
        "example;",
        "message Person",
        "{",
        "string name",
        "= 1;",
        "int32 age =",
        "2;",
        "repeated",
        "string hobbies",
        "= 3;",
        "}",
    ]


def test_javascript_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.JS, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
function helloWorld() {
  console.log("Hello, World!");
}

// Call the function
helloWorld();
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "function",
        "helloWorld() {",
        'console.log("He',
        "llo,",
        'World!");',
        "}",
        "// Call the",
        "function",
        "helloWorld();",
    ]


def test_java_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.JAVA, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "public class",
        "HelloWorld {",
        "public",
        "static void",
        "main(String[]",
        "args) {",
        "System.out.prin",
        'tln("Hello,',
        'World!");',
        "}\n}",
    ]


def test_cpp_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.CPP, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "#include",
        "<iostream>",
        "int main() {",
        "std::cout",
        '<< "Hello,',
        'World!" <<',
        "std::endl;",
        "return 0;\n}",
    ]


def test_scala_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.SCALA, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
object HelloWorld {
  def main(args: Array[String]): Unit = {
    println("Hello, World!")
  }
}
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "object",
        "HelloWorld {",
        "def",
        "main(args:",
        "Array[String]):",
        "Unit = {",
        'println("Hello,',
        'World!")',
        "}\n}",
    ]


def test_ruby_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.RUBY, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
def hello_world
  puts "Hello, World!"
end

hello_world
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "def hello_world",
        'puts "Hello,',
        'World!"',
        "end",
        "hello_world",
    ]


def test_php_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.PHP, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
<?php
function hello_world() {
    echo "Hello, World!";
}

hello_world();
?>
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "<?php",
        "function",
        "hello_world() {",
        "echo",
        '"Hello,',
        'World!";',
        "}",
        "hello_world();",
        "?>",
    ]


def test_swift_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.SWIFT, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
func helloWorld() {
    print("Hello, World!")
}

helloWorld()
    """
    chunks = splitter.split_text(code)
    assert chunks == [
        "func",
        "helloWorld() {",
        'print("Hello,',
        'World!")',
        "}",
        "helloWorld()",
    ]


def test_rust_code_splitter() -> None:
    splitter = RecursiveCharacterTextSplitter.from_language(
        Language.RUST, chunk_size=CHUNK_SIZE, chunk_overlap=0
    )
    code = """
fn main() {
    println!("Hello, World!");
}
    """
    chunks = splitter.split_text(code)
    assert chunks == ["fn main() {", 'println!("Hello', ",", 'World!");', "}"]
8d9e9e01 refactor: extract token text splitter function (#5179)
47c2ec2d Corrects inconsistently misspelled variable name. (#5559)
f0ea77b2 add more vars to text splitter (#5503)
5ce74b59 code splitter docs (#5480)
f72bb966 Harrison/html splitter (#5468)
9d658aaa Add more code splitters (go, rst, js, java, cpp, scala, ruby, php, swift, rust) (#5171)
72f99ff9 Harrison/text splitter (#5417)
d56313ac Improve effeciency of TextSplitter.split_documents, iterate once (#5111)
c28cc0f1 changed ValueError to ImportError (#5103)
02ebb15c Fix TextSplitter.from_tiktoken(#4361)
a1001b29 Incorrect docstring for PythonCodeTextSplitter (#4296)
46542dc7 Contextual compression retriever (#2915)
10e4b32e Add document transformer abstraction (#3182)
69698be3 consistently use getLogger(__name__), no root logger (#2989)
51894ddd allow tokentextsplitters to use model name to select encoder (#2963)
docs/integrations/vectara/vectara_text_generation.ipynb:77:    "splitter = CharacterTextSplitter(separator=\" \", chunk_size=1024, chunk_overlap=0)\n",
docs/modules/indexes/text_splitters/examples/code_splitter.ipynb:76:    "# You can also see the separators used for a given language\n",
docs/modules/indexes/text_splitters/examples/code_splitter.ipynb:77:    "RecursiveCharacterTextSplitter.get_separators_for_language(Language.PYTHON)"
docs/modules/indexes/text_splitters/examples/character_text_splitter.ipynb:41:    "    separator = \"\\n\\n\",\n",
docs/modules/indexes/vectorstores/examples/atlas.ipynb:91:    "text_splitter = SpacyTextSplitter(separator='|')\n",
docs/modules/indexes/retrievers/examples/contextual-compression.ipynb:298:    "splitter = CharacterTextSplitter(chunk_size=300, chunk_overlap=0, separator=\". \")\n",
docs/modules/chains/index_examples/summarize.ipynb:380:    "    text_splitter=CharacterTextSplitter(separator=\"\\n##\\n\", chunk_size=100, chunk_overlap=0),\n",
docs/modules/chains/index_examples/vector_db_text_generation.ipynb:78:    "splitter = CharacterTextSplitter(separator=\" \", chunk_size=1024, chunk_overlap=0)\n",

~~~

#### 3. bash

~~~
cd /testbed; grep -n "class CharacterTextSplitter\|class RecursiveChar\|_split_text(\|re\.\|_separator" langchain/text_splitter.py; sed -n 255,300p langchain/text_splitter.py; echo =======; sed -n '/^class CharacterTextSplitter/,/^class /p' langchain/text_splitter.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
25:from langchain.docstore.document import Document
33:def _split_text(text: str, separator: str, keep_separator: bool) -> List[str]:
36:        if keep_separator:
38:            _splits = re.split(f"({separator})", text)
58:        keep_separator: bool = False,
66:            keep_separator: Whether or not to keep the separator in the chunks
76:        self._keep_separator = keep_separator
232:class CharacterTextSplitter(TextSplitter):
238:        self._separator = separator
243:        splits = _split_text(text, self._separator, self._keep_separator)
244:        _separator = "" if self._keep_separator else self._separator
245:        return self._merge_splits(splits, _separator)
402:class RecursiveCharacterTextSplitter(TextSplitter):
412:        keep_separator: bool = True,
416:        super().__init__(keep_separator=keep_separator, **kwargs)
417:        self._separators = separators or ["\n\n", "\n", " ", ""]
419:    def _split_text(self, text: str, separators: List[str]) -> List[str]:
424:        new_separators = None
431:                new_separators = separators[i + 1 :]
434:        splits = _split_text(text, separator, self._keep_separator)
437:        _separator = "" if self._keep_separator else separator
443:                    merged_text = self._merge_splits(_good_splits, _separator)
446:                if new_separators is None:
449:                    other_info = self._split_text(s, new_separators)
452:            merged_text = self._merge_splits(_good_splits, _separator)
457:        return self._split_text(text, self._separators)
463:        separators = cls.get_separators_for_language(language)
467:    def get_separators_for_language(language: Language) -> List[str]:
795:        self._separator = separator
801:        return self._merge_splits(splits, self._separator)
819:        self._separator = separator
824:        return self._merge_splits(splits, self._separator)
833:        separators = self.get_separators_for_language(Language.PYTHON)
842:        separators = self.get_separators_for_language(Language.MARKDOWN)
851:        separators = self.get_separators_for_language(Language.LATEX)
    encode: Callable[[str], List[int]]


def split_text_on_tokens(*, text: str, tokenizer: Tokenizer) -> List[str]:
    """Split incoming text and return chunks."""
    splits = []
    input_ids = tokenizer.encode(text)
    start_idx = 0
    cur_idx = min(start_idx + tokenizer.tokens_per_chunk, len(input_ids))
    chunk_ids = input_ids[start_idx:cur_idx]
    while start_idx < len(input_ids):
        splits.append(tokenizer.decode(chunk_ids))
        start_idx += tokenizer.tokens_per_chunk - tokenizer.chunk_overlap
        cur_idx = min(start_idx + tokenizer.tokens_per_chunk, len(input_ids))
        chunk_ids = input_ids[start_idx:cur_idx]
    return splits


class TokenTextSplitter(TextSplitter):
    """Implementation of splitting text that looks at tokens."""

    def __init__(
        self,
        encoding_name: str = "gpt2",
        model_name: Optional[str] = None,
        allowed_special: Union[Literal["all"], AbstractSet[str]] = set(),
        disallowed_special: Union[Literal["all"], Collection[str]] = "all",
        **kwargs: Any,
    ):
        """Create a new TextSplitter."""
        super().__init__(**kwargs)
        try:
            import tiktoken
        except ImportError:
            raise ImportError(
                "Could not import tiktoken python package. "
                "This is needed in order to for TokenTextSplitter. "
                "Please install it with `pip install tiktoken`."
            )

        if model_name is not None:
            enc = tiktoken.encoding_for_model(model_name)
        else:
            enc = tiktoken.get_encoding(encoding_name)
        self._tokenizer = enc
        self._allowed_special = allowed_special
 =======
class CharacterTextSplitter(TextSplitter):
    """Implementation of splitting text that looks at characters."""

    def __init__(self, separator: str = "\n\n", **kwargs: Any):
        """Create a new TextSplitter."""
        super().__init__(**kwargs)
        self._separator = separator

    def split_text(self, text: str) -> List[str]:
        """Split incoming text and return chunks."""
        # First we naively split the large input into a bunch of smaller ones.
        splits = _split_text(text, self._separator, self._keep_separator)
        _separator = "" if self._keep_separator else self._separator
        return self._merge_splits(splits, _separator)


# should be in newer Python versions (3.10+)
# @dataclass(frozen=True, kw_only=True, slots=True)
@dataclass(frozen=True)
class Tokenizer:

~~~

#### 4. bash

~~~
cd /testbed; sed -n '/^class RecursiveCharacterTextSplitter/,/Horizontal lines$/p' langchain/text_splitter.py; git show 72f99ff9 f72bb966 9d658aaa --stat | cat; git show 72f99ff9 -- langchain/text_splitter.py | cat
~~~

**Result 4**

~~~
exit code 0, 0.2s
class RecursiveCharacterTextSplitter(TextSplitter):
    """Implementation of splitting text that looks at characters.

    Recursively tries to split by different characters to find one
    that works.
    """

    def __init__(
        self,
        separators: Optional[List[str]] = None,
        keep_separator: bool = True,
        **kwargs: Any,
    ):
        """Create a new TextSplitter."""
        super().__init__(keep_separator=keep_separator, **kwargs)
        self._separators = separators or ["\n\n", "\n", " ", ""]

    def _split_text(self, text: str, separators: List[str]) -> List[str]:
        """Split incoming text and return chunks."""
        final_chunks = []
        # Get appropriate separator to use
        separator = separators[-1]
        new_separators = None
        for i, _s in enumerate(separators):
            if _s == "":
                separator = _s
                break
            if _s in text:
                separator = _s
                new_separators = separators[i + 1 :]
                break

        splits = _split_text(text, separator, self._keep_separator)
        # Now go merging things, recursively splitting longer texts.
        _good_splits = []
        _separator = "" if self._keep_separator else separator
        for s in splits:
            if self._length_function(s) < self._chunk_size:
                _good_splits.append(s)
            else:
                if _good_splits:
                    merged_text = self._merge_splits(_good_splits, _separator)
                    final_chunks.extend(merged_text)
                    _good_splits = []
                if new_separators is None:
                    final_chunks.append(s)
                else:
                    other_info = self._split_text(s, new_separators)
                    final_chunks.extend(other_info)
        if _good_splits:
            merged_text = self._merge_splits(_good_splits, _separator)
            final_chunks.extend(merged_text)
        return final_chunks

    def split_text(self, text: str) -> List[str]:
        return self._split_text(text, self._separators)

    @classmethod
    def from_language(
        cls, language: Language, **kwargs: Any
    ) -> RecursiveCharacterTextSplitter:
        separators = cls.get_separators_for_language(language)
        return cls(separators=separators, **kwargs)

    @staticmethod
    def get_separators_for_language(language: Language) -> List[str]:
        if language == Language.CPP:
            return [
                # Split along class definitions
                "\nclass ",
                # Split along function definitions
                "\nvoid ",
                "\nint ",
                "\nfloat ",
                "\ndouble ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nwhile ",
                "\nswitch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.GO:
            return [
                # Split along function definitions
                "\nfunc ",
                "\nvar ",
                "\nconst ",
                "\ntype ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nswitch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.JAVA:
            return [
                # Split along class definitions
                "\nclass ",
                # Split along method definitions
                "\npublic ",
                "\nprotected ",
                "\nprivate ",
                "\nstatic ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nwhile ",
                "\nswitch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.JS:
            return [
                # Split along function definitions
                "\nfunction ",
                "\nconst ",
                "\nlet ",
                "\nvar ",
                "\nclass ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nwhile ",
                "\nswitch ",
                "\ncase ",
                "\ndefault ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.PHP:
            return [
                # Split along function definitions
                "\nfunction ",
                # Split along class definitions
                "\nclass ",
                # Split along control flow statements
                "\nif ",
                "\nforeach ",
                "\nwhile ",
                "\ndo ",
                "\nswitch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.PROTO:
            return [
                # Split along message definitions
                "\nmessage ",
                # Split along service definitions
                "\nservice ",
                # Split along enum definitions
                "\nenum ",
                # Split along option definitions
                "\noption ",
                # Split along import statements
                "\nimport ",
                # Split along syntax declarations

...[2003 characters omitted]...
"\n",
                " ",
                "",
            ]
        elif language == Language.SCALA:
            return [
                # Split along class definitions
                "\nclass ",
                "\nobject ",
                # Split along method definitions
                "\ndef ",
                "\nval ",
                "\nvar ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nwhile ",
                "\nmatch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.SWIFT:
            return [
                # Split along function definitions
                "\nfunc ",
                # Split along class definitions
                "\nclass ",
                "\nstruct ",
                "\nenum ",
                # Split along control flow statements
                "\nif ",
                "\nfor ",
                "\nwhile ",
                "\ndo ",
                "\nswitch ",
                "\ncase ",
                # Split by the normal type of lines
                "\n\n",
                "\n",
                " ",
                "",
            ]
        elif language == Language.MARKDOWN:
            return [
                # First, try to split along Markdown headings (starting with level 2)
                "\n## ",
                "\n### ",
                "\n#### ",
                "\n##### ",
                "\n###### ",
                # Note the alternative syntax for headings (below) is not handled here
                # Heading level 2
                # ---------------
                # End of code block
                "```\n\n",
                # Horizontal lines
commit 72f99ff953d826a4a06d002c7c7acef8e37e0baf
Author: [author removed]
Date:   Mon May 29 16:56:31 2023 -0700

    Harrison/text splitter (#5417)

    adds support for keeping separators around when using recursive text
    splitter

 .../indexes/text_splitters/examples/python.ipynb   | 42 +++---------
 langchain/text_splitter.py                         | 76 ++++++++++++++++------
 tests/unit_tests/test_text_splitter.py             | 40 ++++++++++--
 3 files changed, 99 insertions(+), 59 deletions(-)

commit f72bb966f894f99c9ffc2c730be392c71d020ac8
Author: [author removed]
Date:   Tue May 30 21:06:07 2023 -0700

    Harrison/html splitter (#5468)

    Co-authored-by: David Revillas <[email removed]>

 .../indexes/text_splitters/examples/html.ipynb     | 172 +++++++++++++++++++++
 langchain/text_splitter.py                         |  39 +++++
 2 files changed, 211 insertions(+)

commit 9d658aaa5a48957abf13aed3078548718afa8888
Author: [author removed]
Date:   Tue May 30 08:04:05 2023 -0700

    Add more code splitters (go, rst, js, java, cpp, scala, ruby, php, swift, rust) (#5171)

    As the title says, I added more code splitters.
    The implementation is trivial, so i don't add separate tests for each
    splitter.
    Let me know if any concerns.

    Fixes # (issue)
    https://github.com/hwchase17/langchain/issues/5170

    ## Who can review?

    Community members can review the PR once tests pass. Tag
    maintainers/contributors who might be interested:
    @eyurtsev @hwchase17

    ---------

    Signed-off-by: byhsu <[email removed]>
    Co-authored-by: byhsu <[email removed]>

 .../text_splitters/examples/code_splitter.ipynb    | 158 +++++++++++
 langchain/text_splitter.py                         | 312 ++++++++++++++++++++
 tests/unit_tests/test_text_splitter.py             | 316 +++++++++++++++++++++
 3 files changed, 786 insertions(+)
commit 72f99ff953d826a4a06d002c7c7acef8e37e0baf
Author: [author removed]
Date:   Mon May 29 16:56:31 2023 -0700

    Harrison/text splitter (#5417)

    adds support for keeping separators around when using recursive text
    splitter

diff --git a/langchain/text_splitter.py b/langchain/text_splitter.py
index 5a6a69ab..38429f6c 100644
--- a/langchain/text_splitter.py
+++ b/langchain/text_splitter.py
@@ -3,6 +3,7 @@ from __future__ import annotations

 import copy
 import logging
+import re
 from abc import ABC, abstractmethod
 from typing import (
     AbstractSet,
@@ -27,6 +28,23 @@ logger = logging.getLogger(__name__)
 TS = TypeVar("TS", bound="TextSplitter")


+def _split_text(text: str, separator: str, keep_separator: bool) -> List[str]:
+    # Now that we have the separator, split the text
+    if separator:
+        if keep_separator:
+            # The parentheses in the pattern keep the delimiters in the result.
+            _splits = re.split(f"({separator})", text)
+            splits = [_splits[i] + _splits[i + 1] for i in range(1, len(_splits), 2)]
+            if len(_splits) % 2 == 0:
+                splits += _splits[-1:]
+            splits = [_splits[0]] + splits
+        else:
+            splits = text.split(separator)
+    else:
+        splits = list(text)
+    return [s for s in splits if s != ""]
+
+
 class TextSplitter(BaseDocumentTransformer, ABC):
     """Interface for splitting text into chunks."""

@@ -35,8 +53,16 @@ class TextSplitter(BaseDocumentTransformer, ABC):
         chunk_size: int = 4000,
         chunk_overlap: int = 200,
         length_function: Callable[[str], int] = len,
+        keep_separator: bool = False,
     ):
-        """Create a new TextSplitter."""
+        """Create a new TextSplitter.
+
+        Args:
+            chunk_size: Maximum size of chunks to return
+            chunk_overlap: Overlap in characters between chunks
+            length_function: Function that measures the length of given chunks
+            keep_separator: Whether or not to keep the separator in the chunks
+        """
         if chunk_overlap > chunk_size:
             raise ValueError(
                 f"Got a larger chunk overlap ({chunk_overlap}) than chunk size "
@@ -45,6 +71,7 @@ class TextSplitter(BaseDocumentTransformer, ABC):
         self._chunk_size = chunk_size
         self._chunk_overlap = chunk_overlap
         self._length_function = length_function
+        self._keep_separator = keep_separator

     @abstractmethod
     def split_text(self, text: str) -> List[str]:
@@ -211,11 +238,9 @@ class CharacterTextSplitter(TextSplitter):
     def split_text(self, text: str) -> List[str]:
         """Split incoming text and return chunks."""
         # First we naively split the large input into a bunch of smaller ones.
-        if self._separator:
-            splits = text.split(self._separator)
-        else:
-            splits = list(text)
-        return self._merge_splits(splits, self._separator)
+        splits = _split_text(text, self._separator, self._keep_separator)
+        _separator = "" if self._keep_separator else self._separator
+        return self._merge_splits(splits, _separator)


 class TokenTextSplitter(TextSplitter):
@@ -274,45 +299,56 @@ class RecursiveCharacterTextSplitter(TextSplitter):
     that works.
     """

-    def __init__(self, separators: Optional[List[str]] = None, **kwargs: Any):
+    def __init__(
+        self,
+        separators: Optional[List[str]] = None,
+        keep_separator: bool = True,
+        **kwargs: Any,
+    ):
         """Create a new TextSplitter."""
-        super().__init__(**kwargs)
+        super().__init__(keep_separator=keep_separator, **kwargs)
         self._separators = separators or ["\n\n", "\n", " ", ""]

-    def split_text(self, text: str) -> List[str]:
+    def _split_text(self, text: str, separators: List[str]) -> List[str]:
         """Split incoming text and return chunks."""
         final_chunks = []
         # Get appropriate separator to use
-        separator = self._separators[-1]
-        for _s in self._separators:
+        separator = separators[-1]
+        new_separators = None
+        for i, _s in enumerate(separators):
             if _s == "":
                 separator = _s
                 break
             if _s in text:
                 separator = _s
+                new_separators = separators[i + 1 :]
                 break
-        # Now that we have the separator, split the text
-        if separator:
-            splits = text.split(separator)
-        else:
-            splits = list(text)
+
+        splits = _split_text(text, separator, self._keep_separator)
         # Now go merging things, recursively splitting longer texts.
         _good_splits = []
+        _separator = "" if self._keep_separator else separator
         for s in splits:
             if self._length_function(s) < self._chunk_size:
                 _good_splits.append(s)
             else:
                 if _good_splits:
-                    merged_text = self._merge_splits(_good_splits, separator)
+                    merged_text = self._merge_splits(_good_splits, _separator)
                     final_chunks.extend(merged_text)
                     _good_splits = []
-                other_info = self.split_text(s)
-                final_chunks.extend(other_info)
+                if new_separators is None:
+                    final_chunks.append(s)
+                else:
+                    other_info = self._split_text(s, new_separators)
+                    final_chunks.extend(other_info)
         if _good_splits:
-            merged_text = self._merge_splits(_good_splits, separator)
+            merged_text = self._merge_splits(_good_splits, _separator)
             final_chunks.extend(merged_text)
         return final_chunks

+    def split_text(self, text: str) -> List[str]:
+        return self._split_text(text, self._separators)
+

 class NLTKTextSplitter(TextSplitter):
     """Implementation of splitting text that looks at sentences using NLTK."""

~~~

#### 5. bash

~~~
cd /testbed; python -c 'import langchain;print(langchain.__file__)'; python -m pytest -q tests/unit_tests/test_text_splitter.py 2>&1 | tail -5; python - <<'E'
import re
from langchain.text_splitter import *
for l in Language:
    for s in RecursiveCharacterTextSplitter.get_separators_for_language(l):
        if not s: continue
        try: ok = re.fullmatch(s,s) is not None
        except re.error as e: ok=e
        if ok is not True or re.search(r"[.^$*+?{}\[\]\\|()]", s): print(l.value,repr(s),ok)
E
~~~

**Result 5**

~~~
exit code 0, 6.1s
/testbed/langchain/__init__.py
..........................                                               [100%]
============================= slowest 5 durations ==============================

(5 durations < 0.005s hidden.  Use -vv to show these durations.)
26 passed in 1.20s
rst '\n***\n' multiple repeat at position 2 (line 2, column 2)
rst '\n.. ' True
markdown '\n\n***\n\n' multiple repeat at position 3 (line 3, column 2)
latex '\n\\chapter{' bad escape \c at position 1 (line 2, column 1)
latex '\n\\section{' False
latex '\n\\subsection{' False
latex '\n\\subsubsection{' False
latex '\n\\begin{enumerate}' False
latex '\n\\begin{itemize}' False
latex '\n\\begin{description}' False
latex '\n\\begin{list}' False
latex '\n\\begin{quote}' False
latex '\n\\begin{quotation}' False
latex '\n\\begin{verse}' False
latex '\n\\begin{verbatim}' False
latex '\n\\begin{align}' False
latex '$$' False
latex '$' False

~~~

**Solver note**

~~~
The separators are matched literally except in the keep_separator branch, which wrongly treats them as regex, crashing RST and LaTeX cases; I'm writing tests first.


~~~

#### 6. edit

~~~
{
 "path": "tests/unit_tests/test_text_splitter.py",
 "old": "def test_character_text_splitting_args() -> None:",
 "new": "@pytest.mark.parametrize(\n    \"separator\", [\".\", \"*\", \"***\", \"+\", \"?\", \"|\", \"$\", \"^\", \"(\", \"[\", \"{\", \"\\\\\", \"\\\\d\"]\n)\ndef test_character_text_splitter_special_character_separator(separator: str) -> None:\n    \"\"\"Test separators are literal, whether or not they are kept.\"\"\"\n    text = f\"foo{separator}bar{separator}123\"\n    splitter = CharacterTextSplitter(\n        separator=separator, chunk_size=1, chunk_overlap=0, keep_separator=False\n    )\n    assert splitter.split_text(text) == [\"foo\", \"bar\", \"123\"]\n    splitter = CharacterTextSplitter(\n        separator=separator, chunk_size=1, chunk_overlap=0, keep_separator=True\n    )\n    assert splitter.split_text(text) == [\"foo\", f\"{separator}bar\", f\"{separator}123\"]\n\n\ndef test_character_text_splitting_args() -> None:"
}
~~~

**Result 6**

~~~
Edited tests/unit_tests/test_text_splitter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/unit_tests/test_text_splitter.py",
 "old": "    chunks = splitter.split_text(code)\n    assert chunks == [\"fn main() {\", 'println!(\"Hello', \",\", 'World!\");', \"}\"]\n",
 "new": "    chunks = splitter.split_text(code)\n    assert chunks == [\"fn main() {\", 'println!(\"Hello', \",\", 'World!\");', \"}\"]\n\n\n@pytest.mark.parametrize(\"language\", list(Language))\ndef test_language_separators_are_literal(language: Language) -> None:\n    \"\"\"Test every separator of every language splits on its own text.\"\"\"\n    for separator in RecursiveCharacterTextSplitter.get_separators_for_language(\n        language\n    ):\n        if separator == \"\":\n            continue\n        splitter = RecursiveCharacterTextSplitter(\n            separators=[separator], chunk_size=1, chunk_overlap=0\n        )\n        chunks = splitter.split_text(f\"foo{separator}bar\")\n        assert chunks == [\"foo\", f\"{separator}bar\"]\n\n\ndef test_markdown_splitter_only_horizontal_line() -> None:\n    doc = Document(page_content=\"\\n\\n***\\n\\n\")\n    splitter = MarkdownTextSplitter(chunk_size=1000, chunk_overlap=0)\n    assert splitter.split_documents([doc]) == [Document(page_content=\"***\")]\n\n\n@pytest.mark.parametrize(\"line\", [\"***\", \"---\", \"___\"])\ndef test_markdown_splitter_horizontal_lines(line: str) -> None:\n    splitter = MarkdownTextSplitter(chunk_size=CHUNK_SIZE, chunk_overlap=0)\n    chunks = splitter.split_text(f\"Some text\\n\\n{line}\\n\\nMore\")\n    assert chunks == [\"Some text\", f\"{line}\\n\\nMore\"]\n\n\ndef test_markdown_code_splitter() -> None:\n    splitter = RecursiveCharacterTextSplitter.from_language(\n        Language.MARKDOWN, chunk_size=CHUNK_SIZE, chunk_overlap=0\n    )\n    code = \"\"\"\n# Sample Document\n\n## Section\n\nThis is the content of the section.\n\n## Lists\n\n- Item 1\n- Item 2\n\n### Horizontal lines\n\n***********\n____________\n-------------------\n    \"\"\"\n    chunks = splitter.split_text(code)\n    assert chunks == [\n        \"# Sample\",\n        \"Document\",\n        \"## Section\",\n        \"This is the\",\n        \"content of the\",\n        \"section.\",\n        \"## Lists\",\n        \"- Item 1\",\n        \"- Item 2\",\n        \"### Horizontal\",\n        \"lines\",\n        \"***********\",\n        \"____________\",\n        \"---------------\",\n        \"----\",\n    ]\n\n\ndef test_rst_splitter_transition() -> None:\n    splitter = RecursiveCharacterTextSplitter.from_language(\n        Language.RST, chunk_size=9, chunk_overlap=0\n    )\n    assert splitter.split_text(\"foo\\n***\\nbar\") == [\"foo\", \"***\\nbar\"]\n\n\ndef test_latex_splitter() -> None:\n    splitter = LatexTextSplitter(chunk_size=20, chunk_overlap=0)\n    text = \"Intro\\n\\\\section{One}\\nfoo\\n\\\\section{Two}\\nbar\"\n    assert splitter.split_text(text) == [\n        \"Intro\",\n        \"\\\\section{One}\\nfoo\",\n        \"\\\\section{Two}\\nbar\",\n    ]\n    text = \"Intro\\n\\\\chapter{One}\\nfoo\\n\\\\chapter{Two}\\nbar\"\n    assert splitter.split_text(text) == [\n        \"Intro\",\n        \"\\\\chapter{One}\\nfoo\",\n        \"\\\\chapter{Two}\\nbar\",\n    ]\n"
}
~~~

**Result 7**

~~~
Edited tests/unit_tests/test_text_splitter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/unit_tests/test_text_splitter.py",
 "old": "    Language,\n    PythonCodeTextSplitter,",
 "new": "    Language,\n    LatexTextSplitter,\n    MarkdownTextSplitter,\n    PythonCodeTextSplitter,"
}
~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/test_text_splitter.py 2>&1 | grep -E "^(FAILED|E  )|passed|failed" | cut -c1-200
~~~

**Result 8**

~~~
Edited tests/unit_tests/test_text_splitter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 0, 3.2s
E       AssertionError: assert ['f', 'o', 'o...'b', 'a', ...] == ['foo', '.bar', '.123']
E         At index 0 diff: 'f' != 'foo'
E         Left contains 8 more items, first extra item: '.'
E         Use -v to get more diff
E                   re.error: nothing to repeat at position 1
E                   re.error: nothing to repeat at position 1
E                   re.error: nothing to repeat at position 1
E                       re.error: unknown extension ?) at position 1
E       AssertionError: assert ['f', 'o', 'o...'b', 'a', ...] == ['foo', '|bar', '|123']
E         At index 0 diff: 'f' != 'foo'
E         Left contains 8 more items, first extra item: '|'
E         Use -v to get more diff
E       AssertionError: assert ['foo$bar$123'] == ['foo', '$bar', '$123']
E         At index 0 diff: 'foo$bar$123' != 'foo'
E         Right contains 2 more items, first extra item: '$bar'
E         Use -v to get more diff
E       AssertionError: assert ['foo^bar^123'] == ['foo', '^bar', '^123']
E         At index 0 diff: 'foo^bar^123' != 'foo'
E         Right contains 2 more items, first extra item: '^bar'
E         Use -v to get more diff
E                   re.error: missing ), unterminated subpattern at position 0
E                       re.error: unterminated character set at position 1
E                   re.error: missing ), unterminated subpattern at position 0
E       AssertionError: assert ['foo\\dbar\\...'1', '2', '3'] == ['foo', '\\dbar', '\\d123']
E         At index 0 diff: 'foo\\dbar\\d' != 'foo'
E         Left contains one more item: '3'
E         Use -v to get more diff
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E       IndexError: list index out of range
E                   re.error: bad escape \c at position 2 (line 2, column 1)
E       IndexError: list index out of range
E                   re.error: multiple repeat at position 4 (line 3, column 2)
E                   re.error: multiple repeat at position 4 (line 3, column 2)
E                   re.error: multiple repeat at position 3 (line 2, column 2)
E       AssertionError: assert ['Intro\n\\se...wo}\nba', 'r'] == ['Intro', '\\...on{Two}\nbar']
E         At index 0 diff: 'Intro\n\\section{One}' != 'Intro'
E         Use -v to get more diff
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[.]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[*]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[***]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[+]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[?]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[|]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[$]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[^]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[(]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[[]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[\\]
FAILED tests/unit_tests/test_text_splitter.py::test_character_text_splitter_special_character_separator[\\d]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[cpp]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[go]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[java]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[js]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[php]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[proto]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[python]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[rst]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[ruby]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[rust]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[scala]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[swift]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[markdown]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[latex]
FAILED tests/unit_tests/test_text_splitter.py::test_language_separators_are_literal[html]
FAILED tests/unit_tests/test_text_splitter.py::test_markdown_splitter_only_horizontal_line
FAILED tests/unit_tests/test_text_splitter.py::test_markdown_splitter_horizontal_lines[***]
FAILED tests/unit_tests/test_text_splitter.py::test_rst_splitter_transition
FAILED tests/unit_tests/test_text_splitter.py::test_latex_splitter - Assertio...
31 failed, 30 passed in 2.43s

~~~

**Solver note**

~~~
The 30-odd failures come from two bugs: the regex and split errors in this issue, and a separate recursive-splitter bug behind the IndexErrors in my per-language test. I'm switching that test to CharacterTextSplitter and then fixing the source.


~~~

#### 10. edit

~~~
{
 "path": "tests/unit_tests/test_text_splitter.py",
 "old": "        splitter = RecursiveCharacterTextSplitter(\n            separators=[separator], chunk_size=1, chunk_overlap=0\n        )\n        chunks = splitter.split_text(f\"foo{separator}bar\")\n        assert chunks == [\"foo\", f\"{separator}bar\"]",
 "new": "        splitter = CharacterTextSplitter(\n            separator=separator, chunk_size=1, chunk_overlap=0, keep_separator=True\n        )\n        chunks = splitter.split_text(f\"foo{separator}bar\")\n        assert chunks == [\"foo\", f\"{separator}bar\".strip()]"
}
~~~

**Result 10**

~~~
Edited tests/unit_tests/test_text_splitter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "langchain/text_splitter.py",
 "old": "            # The parentheses in the pattern keep the delimiters in the result.\n            _splits = re.split(f\"({separator})\", text)",
 "new": "            # The parentheses in the pattern keep the delimiters in the result.\n            # Separators are literal strings, so escape any regex special characters.\n            _splits = re.split(f\"({re.escape(separator)})\", text)"
}
~~~

**Result 11**

~~~
Edited langchain/text_splitter.py (1 replacement(s)).
~~~

#### 12. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/test_text_splitter.py 2>&1 | grep -E "^(FAILED|E  )|passed|failed" | cut -c1-200; python -m pytest -q tests/unit_tests 2>&1 | tail -4; python -m black --check langchain/text_splitter.py tests/unit_tests/test_text_splitter.py; python -m ruff langchain/text_splitter.py tests/unit_tests/test_text_splitter.py; git diff langchain
python -c "
from langchain.text_splitter import *
print([l for l in Language if RecursiveCharacterTextSplitter.get_separators_for_language(l)[-1]!=''])"
~~~

**Result 12**

~~~
exit code 0, 10.2s
61 passed in 1.06s
0.09s call     tests/unit_tests/test_bash.py::test_create_directory_and_files
=========================== short test summary info ============================
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 735 passed, 70 skipped, 20 warnings in 5.76s
All done! ✨ 🍰 ✨
2 files would be left unchanged.
diff --git a/langchain/text_splitter.py b/langchain/text_splitter.py
index 77f34d06..194b047d 100644
--- a/langchain/text_splitter.py
+++ b/langchain/text_splitter.py
@@ -35,7 +35,8 @@ def _split_text(text: str, separator: str, keep_separator: bool) -> List[str]:
     if separator:
         if keep_separator:
             # The parentheses in the pattern keep the delimiters in the result.
-            _splits = re.split(f"({separator})", text)
+            # Separators are literal strings, so escape any regex special characters.
+            _splits = re.split(f"({re.escape(separator)})", text)
             splits = [_splits[i] + _splits[i + 1] for i in range(1, len(_splits), 2)]
             if len(_splits) % 2 == 0:
                 splits += _splits[-1:]
[]

~~~

#### 13. bash

~~~
cd /testbed; grep -n "disable-socket" Makefile; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests 2>&1 | tail -2
~~~

**Result 13**

~~~
exit code 0, 5.3s
38:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
41:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
44:	poetry run pytest --disable-socket --allow-unix-socket --only-extended tests/unit_tests
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 735 passed, 70 skipped, 20 warnings in 4.41s

~~~

#### 14. bash

~~~
cd /testbed; cat tests/unit_tests/test_pytest_config.py; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py 2>&1 | grep "^E" | tail -3; env | grep -i proxy
~~~

**Result 14**

~~~
exit code 1, 0.8s
import pytest
import pytest_socket
import requests


def test_socket_disabled() -> None:
    """This test should fail."""
    with pytest.raises(pytest_socket.SocketBlockedError):
        requests.get("https://www.example.com")
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7ffffcae0d00>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffcae0d00>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffcae0d00>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))

~~~

**Assistant**

~~~
The issue's example now works: `MarkdownTextSplitter` returns a single `***` document for `"\n\n***\n\n"` instead of raising an error.

**Cause:** separators are meant to be plain text, but when a splitter keeps the separator in its output (the default for the recursive, Markdown and LaTeX splitters), `_split_text` used it as a regular expression. `***` isn't a valid one, so it crashed.

**Fix:** one line in `langchain/text_splitter.py` now escapes the separator with `re.escape`. It also fixes other cases of the same bug:
- **RST:** `***` lines crashed in the same way.
- **LaTeX:** `\chapter{` crashed, and `\section{`, `\begin{...}`, `$$` and `$` never split where they should.
- **Custom separators:** characters such as `.`, `|`, `?` or `(` split in the wrong places or crashed when the separator was kept.

**Behaviour change:** anyone who was passing a regular expression as the separator with `keep_separator=True` will now have it treated as plain text. That was never documented, and it already didn't work with `keep_separator=False`.

**Tests:** I added tests for the issue's example, Markdown, RST and LaTeX, special-character separators, and every built-in language's separators. All 61 tests in `test_text_splitter.py` pass. In the full unit suite, only `test_socket_disabled` fails: it needs to look up `www.example.com`, and there is no network here.

**Separate bug, not fixed:** `RecursiveCharacterTextSplitter` raises an `IndexError` if a custom separator list doesn't end in `""` and a piece is still too long after splitting on the last separator. The built-in language lists all end in `""`, so they aren't affected.
~~~

Session completed.
