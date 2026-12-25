# langchain-ai__langchain-5584

Local evaluation result: resolved.

Submitted patch SHA-256: `afc4f34d470bbcc4d788cf58a8eb330d69303b9547ce0245018bc6b53cbb3066`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat langchain/vectorstores/chroma.py; python -c 'import langchain,sys; print(langchain.__file__)'; python -c 'import chromadb; print(chromadb.__version__)'
~~~

#### 2. bash

~~~
cd /testbed; cat tests/integration_tests/vectorstores/test_chroma.py tests/integration_tests/vectorstores/fake_embeddings.py; grep -rn "update_document\|embed_documents(list(" langchain tests docs | cut -c1-200; git log --oneline -- langchain/vectorstores/chroma.py | head
~~~

**Result 1**

~~~
exit code 0, 3.8s
4c572ffe nit (#5578)
001b1474 Documentation fixes (linting and broken links) (#5563)
8441cff1 Fix bedrock auth validation (#5574)
 D .dockerignore
 M Dockerfile
"""Wrapper around ChromaDB embeddings platform."""
from __future__ import annotations

import logging
import uuid
from typing import TYPE_CHECKING, Any, Dict, Iterable, List, Optional, Tuple, Type

import numpy as np

from langchain.docstore.document import Document
from langchain.embeddings.base import Embeddings
from langchain.utils import xor_args
from langchain.vectorstores.base import VectorStore
from langchain.vectorstores.utils import maximal_marginal_relevance

if TYPE_CHECKING:
    import chromadb
    import chromadb.config

logger = logging.getLogger()
DEFAULT_K = 4  # Number of Documents to return.


def _results_to_docs(results: Any) -> List[Document]:
    return [doc for doc, _ in _results_to_docs_and_scores(results)]


def _results_to_docs_and_scores(results: Any) -> List[Tuple[Document, float]]:
    return [
        # TODO: Chroma can do batch querying,
        # we shouldn't hard code to the 1st result
        (Document(page_content=result[0], metadata=result[1] or {}), result[2])
        for result in zip(
            results["documents"][0],
            results["metadatas"][0],
            results["distances"][0],
        )
    ]


class Chroma(VectorStore):
    """Wrapper around ChromaDB embeddings platform.

    To use, you should have the ``chromadb`` python package installed.

    Example:
        .. code-block:: python

                from langchain.vectorstores import Chroma
                from langchain.embeddings.openai import OpenAIEmbeddings

                embeddings = OpenAIEmbeddings()
                vectorstore = Chroma("langchain_store", embeddings.embed_query)
    """

    _LANGCHAIN_DEFAULT_COLLECTION_NAME = "langchain"

    def __init__(
        self,
        collection_name: str = _LANGCHAIN_DEFAULT_COLLECTION_NAME,
        embedding_function: Optional[Embeddings] = None,
        persist_directory: Optional[str] = None,
        client_settings: Optional[chromadb.config.Settings] = None,
        collection_metadata: Optional[Dict] = None,
        client: Optional[chromadb.Client] = None,
    ) -> None:
        """Initialize with Chroma client."""
        try:
            import chromadb
            import chromadb.config
        except ImportError:
            raise ValueError(
                "Could not import chromadb python package. "
                "Please install it with `pip install chromadb`."
            )

        if client is not None:
            self._client = client
        else:
            if client_settings:
                self._client_settings = client_settings
            else:
                self._client_settings = chromadb.config.Settings()
                if persist_directory is not None:
                    self._client_settings = chromadb.config.Settings(
                        chroma_db_impl="duckdb+parquet",
                        persist_directory=persist_directory,
                    )
            self._client = chromadb.Client(self._client_settings)

        self._embedding_function = embedding_function
        self._persist_directory = persist_directory
        self._collection = self._client.get_or_create_collection(
            name=collection_name,
            embedding_function=self._embedding_function.embed_documents
            if self._embedding_function is not None
            else None,
            metadata=collection_metadata,
        )

    @xor_args(("query_texts", "query_embeddings"))
    def __query_collection(
        self,
        query_texts: Optional[List[str]] = None,
        query_embeddings: Optional[List[List[float]]] = None,
        n_results: int = 4,
        where: Optional[Dict[str, str]] = None,
        **kwargs: Any,
    ) -> List[Document]:
        """Query the chroma collection."""
        try:
            import chromadb
        except ImportError:
            raise ValueError(
                "Could not import chromadb python package. "
                "Please install it with `pip install chromadb`."
            )

        for i in range(n_results, 0, -1):
            try:
                return self._collection.query(
                    query_texts=query_texts,
                    query_embeddings=query_embeddings,
                    n_results=i,
                    where=where,
                    **kwargs,
                )
            except chromadb.errors.NotEnoughElementsException:
                logger.error(
                    f"Chroma collection {self._collection.name} "
                    f"contains fewer than {i} elements."
                )
        raise chromadb.errors.NotEnoughElementsException(
            f"No documents found for Chroma collection {self._collection.name}"
        )

    def add_texts(
        self,
        texts: Iterable[str],
        metadatas: Optional[List[dict]] = None,
        ids: Optional[List[str]] = None,
        **kwargs: Any,
    ) -> List[str]:
        """Run more texts through the embeddings and add to the vectorstore.

        Args:
            texts (Iterable[str]): Texts to add to the vectorstore.
            metadatas (Optional[List[dict]], optional): Optional list of metadatas.
            ids (Optional[List[str]], optional): Optional list of IDs.

        Returns:
            List[str]: List of IDs of the added texts.
        """
        # TODO: Handle the case where the user doesn't provide ids on the Collection
        if ids is None:
            ids = [str(uuid.uuid1()) for _ in texts]
        embeddings = None
        if self._embedding_function is not None:
            embeddings = self._embedding_function.embed_documents(list(texts))
        self._collection.add(
            metadatas=metadatas, embeddings=embeddings, documents=texts, ids=ids
        )
        return ids

    def similarity_search(
        self,
        query: str,
        k: int = DEFAULT_K,

...[899 characters omitted]...
ding (str): Embedding to look up documents similar to.
            k (int): Number of Documents to return. Defaults to 4.
            filter (Optional[Dict[str, str]]): Filter by metadata. Defaults to None.
        Returns:
            List of Documents most similar to the query vector.
        """
        results = self.__query_collection(
            query_embeddings=embedding, n_results=k, where=filter
        )
        return _results_to_docs(results)

    def similarity_search_with_score(
        self,
        query: str,
        k: int = DEFAULT_K,
        filter: Optional[Dict[str, str]] = None,
        **kwargs: Any,
    ) -> List[Tuple[Document, float]]:
        """Run similarity search with Chroma with distance.

        Args:
            query (str): Query text to search for.
            k (int): Number of results to return. Defaults to 4.
            filter (Optional[Dict[str, str]]): Filter by metadata. Defaults to None.

        Returns:
            List[Tuple[Document, float]]: List of documents most similar to the query
                text with distance in float.
        """
        if self._embedding_function is None:
            results = self.__query_collection(
                query_texts=[query], n_results=k, where=filter
            )
        else:
            query_embedding = self._embedding_function.embed_query(query)
            results = self.__query_collection(
                query_embeddings=[query_embedding], n_results=k, where=filter
            )

        return _results_to_docs_and_scores(results)

    def max_marginal_relevance_search_by_vector(
        self,
        embedding: List[float],
        k: int = DEFAULT_K,
        fetch_k: int = 20,
        lambda_mult: float = 0.5,
        filter: Optional[Dict[str, str]] = None,
        **kwargs: Any,
    ) -> List[Document]:
        """Return docs selected using the maximal marginal relevance.
        Maximal marginal relevance optimizes for similarity to query AND diversity
        among selected documents.

        Args:
            embedding: Embedding to look up documents similar to.
            k: Number of Documents to return. Defaults to 4.
            fetch_k: Number of Documents to fetch to pass to MMR algorithm.
            lambda_mult: Number between 0 and 1 that determines the degree
                        of diversity among the results with 0 corresponding
                        to maximum diversity and 1 to minimum diversity.
                        Defaults to 0.5.
            filter (Optional[Dict[str, str]]): Filter by metadata. Defaults to None.

        Returns:
            List of Documents selected by maximal marginal relevance.
        """

        results = self.__query_collection(
            query_embeddings=embedding,
            n_results=fetch_k,
            where=filter,
            include=["metadatas", "documents", "distances", "embeddings"],
        )
        mmr_selected = maximal_marginal_relevance(
            np.array(embedding, dtype=np.float32),
            results["embeddings"][0],
            k=k,
            lambda_mult=lambda_mult,
        )

        candidates = _results_to_docs(results)

        selected_results = [r for i, r in enumerate(candidates) if i in mmr_selected]
        return selected_results

    def max_marginal_relevance_search(
        self,
        query: str,
        k: int = DEFAULT_K,
        fetch_k: int = 20,
        lambda_mult: float = 0.5,
        filter: Optional[Dict[str, str]] = None,
        **kwargs: Any,
    ) -> List[Document]:
        """Return docs selected using the maximal marginal relevance.
        Maximal marginal relevance optimizes for similarity to query AND diversity
        among selected documents.

        Args:
            query: Text to look up documents similar to.
            k: Number of Documents to return. Defaults to 4.
            fetch_k: Number of Documents to fetch to pass to MMR algorithm.
            lambda_mult: Number between 0 and 1 that determines the degree
                        of diversity among the results with 0 corresponding
                        to maximum diversity and 1 to minimum diversity.
                        Defaults to 0.5.
            filter (Optional[Dict[str, str]]): Filter by metadata. Defaults to None.

        Returns:
            List of Documents selected by maximal marginal relevance.
        """
        if self._embedding_function is None:
            raise ValueError(
                "For MMR search, you must specify an embedding function on" "creation."
            )

        embedding = self._embedding_function.embed_query(query)
        docs = self.max_marginal_relevance_search_by_vector(
            embedding, k, fetch_k, lambda_mul=lambda_mult, filter=filter
        )
        return docs

    def delete_collection(self) -> None:
        """Delete the collection."""
        self._client.delete_collection(self._collection.name)

    def get(self, include: Optional[List[str]] = None) -> Dict[str, Any]:
        """Gets the collection.

        Args:
            include (Optional[List[str]]): List of fields to include from db.
                Defaults to None.
        """
        if include is not None:
            return self._collection.get(include=include)
        else:
            return self._collection.get()

    def persist(self) -> None:
        """Persist the collection.

        This can be used to explicitly persist the data to disk.
        It will also be called automatically when the object is destroyed.
        """
        if self._persist_directory is None:
            raise ValueError(
                "You must specify a persist_directory on"
                "creation to persist the collection."
            )
        self._client.persist()

    def update_document(self, document_id: str, document: Document) -> None:
        """Update a document in the collection.

        Args:
            document_id (str): ID of the document to update.
            document (Document): Document to update.
        """
        text = document.page_content
        metadata = document.metadata
        if self._embedding_function is None:
            raise ValueError(
                "For update, you must specify an embedding function on creation."
            )
        embeddings = self._embedding_function.embed_documents(list(text))

        self._collection.update(
            ids=[document_id],
            embeddings=[embeddings[0]],
            documents=[text],
            metadatas=[metadata],
        )

    @classmethod
    def from_texts(
        cls: Type[Chroma],
        texts: List[str],
        embedding: Optional[Embeddings] = None,
        metadatas: Optional[List[dict]] = None,
        ids: Optional[List[str]] = None,
        collection_name: str = _LANGCHAIN_DEFAULT_COLLECTION_NAME,
        persist_directory: Optional[str] = None,
        client_settings: Optional[chromadb.config.Settings] = None,
        client: Optional[chromadb.Client] = None,
        **kwargs: Any,
    ) -> Chroma:
        """Create a Chroma vectorstore from a raw documents.

        If a persist_directory is specified, the collection will be persisted there.
        Otherwise, the data will be ephemeral in-memory.

        Args:
            texts (List[str]): List of texts to add to the collection.
            collection_name (str): Name of the collection to create.
            persist_directory (Optional[str]): Directory to persist the collection.
            embedding (Optional[Embeddings]): Embedding function. Defaults to None.
            metadatas (Optional[List[dict]]): List of metadatas. Defaults to None.
            ids (Optional[List[str]]): List of document IDs. Defaults to None.
            client_settings (Optional[chromadb.config.Settings]): Chroma client settings

        Returns:
            Chroma: Chroma vectorstore.
        """
        chroma_collection = cls(
            collection_name=collection_name,
            embedding_function=embedding,
            persist_directory=persist_directory,
            client_settings=client_settings,
            client=client,
        )
        chroma_collection.add_texts(texts=texts, metadatas=metadatas, ids=ids)
        return chroma_collection

    @classmethod
    def from_documents(
        cls: Type[Chroma],
        documents: List[Document],
        embedding: Optional[Embeddings] = None,
        ids: Optional[List[str]] = None,
        collection_name: str = _LANGCHAIN_DEFAULT_COLLECTION_NAME,
        persist_directory: Optional[str] = None,
        client_settings: Optional[chromadb.config.Settings] = None,
        client: Optional[chromadb.Client] = None,  # Add this line
        **kwargs: Any,
    ) -> Chroma:
        """Create a Chroma vectorstore from a list of documents.

        If a persist_directory is specified, the collection will be persisted there.
        Otherwise, the data will be ephemeral in-memory.

        Args:
            collection_name (str): Name of the collection to create.
            persist_directory (Optional[str]): Directory to persist the collection.
            ids (Optional[List[str]]): List of document IDs. Defaults to None.
            documents (List[Document]): List of documents to add to the vectorstore.
            embedding (Optional[Embeddings]): Embedding function. Defaults to None.
            client_settings (Optional[chromadb.config.Settings]): Chroma client settings
        Returns:
            Chroma: Chroma vectorstore.
        """
        texts = [doc.page_content for doc in documents]
        metadatas = [doc.metadata for doc in documents]
        return cls.from_texts(
            texts=texts,
            embedding=embedding,
            metadatas=metadatas,
            ids=ids,
            collection_name=collection_name,
            persist_directory=persist_directory,
            client_settings=client_settings,
            client=client,
        )
/testbed/langchain/__init__.py
0.3.23

~~~

**Result 2**

~~~
exit code 0, 0.2s
"""Test Chroma functionality."""
import pytest

from langchain.docstore.document import Document
from langchain.vectorstores import Chroma
from tests.integration_tests.vectorstores.fake_embeddings import FakeEmbeddings


def test_chroma() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    docsearch = Chroma.from_texts(
        collection_name="test_collection", texts=texts, embedding=FakeEmbeddings()
    )
    output = docsearch.similarity_search("foo", k=1)
    assert output == [Document(page_content="foo")]


@pytest.mark.asyncio
async def test_chroma_async() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    docsearch = Chroma.from_texts(
        collection_name="test_collection", texts=texts, embedding=FakeEmbeddings()
    )
    output = await docsearch.asimilarity_search("foo", k=1)
    assert output == [Document(page_content="foo")]


def test_chroma_with_metadatas() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    metadatas = [{"page": str(i)} for i in range(len(texts))]
    docsearch = Chroma.from_texts(
        collection_name="test_collection",
        texts=texts,
        embedding=FakeEmbeddings(),
        metadatas=metadatas,
    )
    output = docsearch.similarity_search("foo", k=1)
    assert output == [Document(page_content="foo", metadata={"page": "0"})]


def test_chroma_with_metadatas_with_scores() -> None:
    """Test end to end construction and scored search."""
    texts = ["foo", "bar", "baz"]
    metadatas = [{"page": str(i)} for i in range(len(texts))]
    docsearch = Chroma.from_texts(
        collection_name="test_collection",
        texts=texts,
        embedding=FakeEmbeddings(),
        metadatas=metadatas,
    )
    output = docsearch.similarity_search_with_score("foo", k=1)
    assert output == [(Document(page_content="foo", metadata={"page": "0"}), 0.0)]


def test_chroma_search_filter() -> None:
    """Test end to end construction and search with metadata filtering."""
    texts = ["far", "bar", "baz"]
    metadatas = [{"first_letter": "{}".format(text[0])} for text in texts]
    docsearch = Chroma.from_texts(
        collection_name="test_collection",
        texts=texts,
        embedding=FakeEmbeddings(),
        metadatas=metadatas,
    )
    output = docsearch.similarity_search("far", k=1, filter={"first_letter": "f"})
    assert output == [Document(page_content="far", metadata={"first_letter": "f"})]
    output = docsearch.similarity_search("far", k=1, filter={"first_letter": "b"})
    assert output == [Document(page_content="bar", metadata={"first_letter": "b"})]


def test_chroma_search_filter_with_scores() -> None:
    """Test end to end construction and scored search with metadata filtering."""
    texts = ["far", "bar", "baz"]
    metadatas = [{"first_letter": "{}".format(text[0])} for text in texts]
    docsearch = Chroma.from_texts(
        collection_name="test_collection",
        texts=texts,
        embedding=FakeEmbeddings(),
        metadatas=metadatas,
    )
    output = docsearch.similarity_search_with_score(
        "far", k=1, filter={"first_letter": "f"}
    )
    assert output == [
        (Document(page_content="far", metadata={"first_letter": "f"}), 0.0)
    ]
    output = docsearch.similarity_search_with_score(
        "far", k=1, filter={"first_letter": "b"}
    )
    assert output == [
        (Document(page_content="bar", metadata={"first_letter": "b"}), 1.0)
    ]


def test_chroma_with_persistence() -> None:
    """Test end to end construction and search, with persistence."""
    chroma_persist_dir = "./tests/persist_dir"
    collection_name = "test_collection"
    texts = ["foo", "bar", "baz"]
    docsearch = Chroma.from_texts(
        collection_name=collection_name,
        texts=texts,
        embedding=FakeEmbeddings(),
        persist_directory=chroma_persist_dir,
    )

    output = docsearch.similarity_search("foo", k=1)
    assert output == [Document(page_content="foo")]

    docsearch.persist()

    # Get a new VectorStore from the persisted directory
    docsearch = Chroma(
        collection_name=collection_name,
        embedding_function=FakeEmbeddings(),
        persist_directory=chroma_persist_dir,
    )
    output = docsearch.similarity_search("foo", k=1)

    # Clean up
    docsearch.delete_collection()

    # Persist doesn't need to be called again
    # Data will be automatically persisted on object deletion
    # Or on program exit


def test_chroma_mmr() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    docsearch = Chroma.from_texts(
        collection_name="test_collection", texts=texts, embedding=FakeEmbeddings()
    )
    output = docsearch.max_marginal_relevance_search("foo", k=1)
    assert output == [Document(page_content="foo")]


def test_chroma_mmr_by_vector() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    embeddings = FakeEmbeddings()
    docsearch = Chroma.from_texts(
        collection_name="test_collection", texts=texts, embedding=embeddings
    )
    embedded_query = embeddings.embed_query("foo")
    output = docsearch.max_marginal_relevance_search_by_vector(embedded_query, k=1)
    assert output == [Document(page_content="foo")]


def test_chroma_with_include_parameter() -> None:
    """Test end to end construction and include parameter."""
    texts = ["foo", "bar", "baz"]
    docsearch = Chroma.from_texts(
        collection_name="test_collection", texts=texts, embedding=FakeEmbeddings()
    )
    output = docsearch.get(include=["embeddings"])
    assert output["embeddings"] is not None
    output = docsearch.get()
    assert output["embeddings"] is None


def test_chroma_update_document() -> None:
    """Test the update_document function in the Chroma class."""

    # Initial document content and id
    initial_content = "foo"
    document_id = "doc1"

    # Create an instance of Document with initial content and metadata
    original_doc = Document(page_content=initial_content, metadata={"page": "0"})

    # Initialize a Chroma instance with the original document
    docsearch = Chroma.from_documents(
        collection_name="test_collection",
        documents=[original_doc],
        embedding=FakeEmbeddings(),
        ids=[document_id],
    )

    # Define updated content for the document
    updated_content = "updated foo"

    # Create a new Document instance with the updated content and the same id
    updated_doc = Document(page_content=updated_content, metadata={"page": "0"})

    # Update the document in the Chroma instance
    docsearch.update_document(document_id=document_id, document=updated_doc)

    # Perform a similarity search with the updated content
    output = docsearch.similarity_search(updated_content, k=1)

    # Assert that the updated document is returned by the search
    assert output == [Document(page_content=updated_content, metadata={"page": "0"})]
"""Fake Embedding class for testing purposes."""
from typing import List

from langchain.embeddings.base import Embeddings

fake_texts = ["foo", "bar", "baz"]


class FakeEmbeddings(Embeddings):
    """Fake embeddings functionality for testing."""

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Return simple embeddings.
        Embeddings encode each text as its index."""
        return [[float(1.0)] * 9 + [float(i)] for i in range(len(texts))]

    def embed_query(self, text: str) -> List[float]:
        """Return constant query embeddings.
        Embeddings are identical to embed_documents(texts)[0].
        Distance to each text will be that text's index,
        as it was passed to embed_documents."""
        return [float(1.0)] * 9 + [float(0.0)]


class ConsistentFakeEmbeddings(FakeEmbeddings):
    """Fake embeddings which remember all the texts seen so far to return consistent
    vectors for the same texts."""

    def __init__(self) -> None:
        self.known_texts: List[str] = []

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Return consistent embeddings for each text seen so far."""
        out_vectors = []
        for text in texts:
            if text not in self.known_texts:
                self.known_texts.append(text)
            vector = [float(1.0)] * 9 + [float(self.known_texts.index(text))]
            out_vectors.append(vector)
        return out_vectors

    def embed_query(self, text: str) -> List[float]:
        """Return consistent embeddings for the text, if seen before, or a constant
        one if the text is unknown."""
        if text not in self.known_texts:
            return [float(1.0)] * 9 + [float(0.0)]
        return [float(1.0)] * 9 + [float(self.known_texts.index(text))]
/usr/bin/grep: langchain/vectorstores/__pycache__/chroma.cpython-38.pyc: binary file matches
langchain/vectorstores/analyticdb.py:206:        embeddings = self.embedding_function.embed_documents(list(texts))
langchain/vectorstores/lancedb.py:74:        embeddings = self._embedding.embed_documents(list(texts))
langchain/vectorstores/docarray/base.py:80:        embeddings = self.embedding.embed_documents(list(texts))
langchain/vectorstores/supabase.py:77:        vectors = self._embedding.embed_documents(list(texts))
langchain/vectorstores/qdrant.py:144:            embeddings = self.embeddings.embed_documents(list(texts))
langchain/vectorstores/tair.py:85:        embeddings = self.embedding_function.embed_documents(list(texts))
langchain/vectorstores/elastic_vector_search.py:170:        embeddings = self.embedding.embed_documents(list(texts))
langchain/vectorstores/matching_engine.py:116:        embeddings = self.embedding.embed_documents(list(texts))
langchain/vectorstores/opensearch_vector_search.py:327:        embeddings = self.embedding_function.embed_documents(list(texts))
langchain/vectorstores/pgvector.py:281:        embeddings = self.embedding_function.embed_documents(list(texts))
langchain/vectorstores/pgvector.py:449:        embeddings = embedding.embed_documents(list(texts))
langchain/vectorstores/typesense.py:93:        embedded_texts = self._embedding.embed_documents(list(texts))
langchain/vectorstores/chroma.py:159:            embeddings = self._embedding_function.embed_documents(list(texts))
langchain/vectorstores/chroma.py:346:    def update_document(self, document_id: str, document: Document) -> None:
langchain/vectorstores/chroma.py:359:        embeddings = self._embedding_function.embed_documents(list(text))
tests/integration_tests/vectorstores/test_chroma.py:165:def test_chroma_update_document() -> None:
tests/integration_tests/vectorstores/test_chroma.py:166:    """Test the update_document function in the Chroma class."""
tests/integration_tests/vectorstores/test_chroma.py:190:    docsearch.update_document(document_id=document_id, document=updated_doc)
docs/modules/indexes/vectorstores/examples/chroma.ipynb:352:    "The `update_document` function allows you to modify the content of a document in the Chroma instance after it has been added. Let's see
docs/modules/indexes/vectorstores/examples/chroma.ipynb:412:    "new_db.update_document(document_id=document_id, document=updated_doc)\n",
001b1474 Documentation fixes (linting and broken links) (#5563)
44b48d95 Fix update_document function, add test and documentation. (#5359)
e027a38f NIT: Instead of hardcoding k in each definition, define it as a param above. (#2675)
d1262766 Specify which data to return from chromadb (#4393)
d383c0cb fixed the filtering error in chromadb (#1621)
2cecc572 Harrison/chroma get (#3938)
24513109 Chroma fix mmr (#3897)
0a7a2b99 Fix Chroma integration failing when there are less than 4 items in the collection (#3674)
d3ce4741 Harrison/chroma update (#3489)
b89c258b Add retry logic for ChromaDB (#3372)

~~~

**Assistant**

~~~
The bug is in `update_document`, where `list(text)` splits a single string into characters. I'll write the tests first and check the other vector stores for the same mistake.
~~~

#### 3. edit

~~~
{
 "path": "/testbed/tests/integration_tests/vectorstores/test_chroma.py",
 "old": "    # Assert that the updated document is returned by the search\n    assert output == [Document(page_content=updated_content, metadata={\"page\": \"0\"})]\n",
 "new": "    # Assert that the updated document is returned by the search\n    assert output == [Document(page_content=updated_content, metadata={\"page\": \"0\"})]\n\n\n@pytest.mark.parametrize(\"updated_content\", [\"updated foo\", \"u\", \"\"])\ndef test_chroma_update_document_embedding(updated_content: str) -> None:\n    \"\"\"Test that update_document embeds the whole text, for that document only.\"\"\"\n    embedding = ConsistentFakeEmbeddings()\n    docsearch = Chroma.from_documents(\n        collection_name=\"test_collection\",\n        documents=[\n            Document(page_content=\"foo\", metadata={\"page\": \"0\"}),\n            Document(page_content=\"bar\", metadata={\"page\": \"1\"}),\n        ],\n        embedding=embedding,\n        ids=[\"doc1\", \"doc2\"],\n    )\n\n    docsearch.update_document(\n        document_id=\"doc1\",\n        document=Document(page_content=updated_content, metadata={\"page\": \"2\"}),\n    )\n\n    # Only the full text was embedded, not its individual characters\n    assert embedding.known_texts == [\"foo\", \"bar\", updated_content]\n\n    peek = docsearch._collection.peek()\n    updated = peek[\"ids\"].index(\"doc1\")\n    other = peek[\"ids\"].index(\"doc2\")\n    assert peek[\"embeddings\"][updated] == embedding.embed_documents([updated_content])[0]\n    assert peek[\"documents\"][updated] == updated_content\n    assert peek[\"metadatas\"][updated] == {\"page\": \"2\"}\n    assert peek[\"embeddings\"][other] == embedding.embed_documents([\"bar\"])[0]\n    assert peek[\"documents\"][other] == \"bar\"\n\n\ndef test_chroma_update_document_without_embedding_function() -> None:\n    \"\"\"Test that update_document still requires an embedding function.\"\"\"\n    docsearch = Chroma(collection_name=\"test_collection\")\n    with pytest.raises(ValueError, match=\"embedding function\"):\n        docsearch.update_document(\"doc1\", Document(page_content=\"updated foo\"))\n"
}
~~~

**Result 3**

~~~
Edited /testbed/tests/integration_tests/vectorstores/test_chroma.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "/testbed/tests/integration_tests/vectorstores/test_chroma.py",
 "old": "from tests.integration_tests.vectorstores.fake_embeddings import FakeEmbeddings\n",
 "new": "from tests.integration_tests.vectorstores.fake_embeddings import (\n    ConsistentFakeEmbeddings,\n    FakeEmbeddings,\n)\n"
}
~~~

**Result 4**

~~~
Edited /testbed/tests/integration_tests/vectorstores/test_chroma.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; python -m pytest tests/integration_tests/vectorstores/test_chroma.py -q 2>&1 | tail -40; grep -rnE "list\((text|content|query|document|page_content|doc)\)|embed_documents\((text|query|content)\)" langchain --include=*.py; git status --short
~~~

**Result 5**

~~~
exit code 0, 2.3s
  File "<frozen importlib._bootstrap>", line 975 in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 991 in _find_and_load
  File "/usr/local/lib/python3.8/site-packages/chromadb/__init__.py", line 57 in get_db
  File "/usr/local/lib/python3.8/site-packages/chromadb/__init__.py", line 94 in Client
  File "/testbed/langchain/vectorstores/chroma.py", line 89 in __init__
  File "/testbed/langchain/vectorstores/chroma.py", line 398 in from_texts
  File "/testbed/tests/integration_tests/vectorstores/test_chroma.py", line 15 in test_chroma
  File "/usr/local/lib/python3.8/site-packages/_pytest/python.py", line 194 in pytest_pyfunc_call
  File "/usr/local/lib/python3.8/site-packages/pluggy/_callers.py", line 39 in _multicall
  File "/usr/local/lib/python3.8/site-packages/pluggy/_manager.py", line 80 in _hookexec
  File "/usr/local/lib/python3.8/site-packages/pluggy/_hooks.py", line 265 in __call__
  File "/usr/local/lib/python3.8/site-packages/_pytest/python.py", line 1799 in runtest
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 169 in pytest_runtest_call
  File "/usr/local/lib/python3.8/site-packages/pluggy/_callers.py", line 39 in _multicall
  File "/usr/local/lib/python3.8/site-packages/pluggy/_manager.py", line 80 in _hookexec
  File "/usr/local/lib/python3.8/site-packages/pluggy/_hooks.py", line 265 in __call__
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 262 in <lambda>
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 341 in from_call
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 261 in call_runtest_hook
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 222 in call_and_report
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 133 in runtestprotocol
  File "/usr/local/lib/python3.8/site-packages/_pytest/runner.py", line 114 in pytest_runtest_protocol
  File "/usr/local/lib/python3.8/site-packages/pluggy/_callers.py", line 39 in _multicall
  File "/usr/local/lib/python3.8/site-packages/pluggy/_manager.py", line 80 in _hookexec
  File "/usr/local/lib/python3.8/site-packages/pluggy/_hooks.py", line 265 in __call__
  File "/usr/local/lib/python3.8/site-packages/_pytest/main.py", line 348 in pytest_runtestloop
  File "/usr/local/lib/python3.8/site-packages/pluggy/_callers.py", line 39 in _multicall
  File "/usr/local/lib/python3.8/site-packages/pluggy/_manager.py", line 80 in _hookexec
  File "/usr/local/lib/python3.8/site-packages/pluggy/_hooks.py", line 265 in __call__
  File "/usr/local/lib/python3.8/site-packages/_pytest/main.py", line 323 in _main
  File "/usr/local/lib/python3.8/site-packages/_pytest/main.py", line 269 in wrap_session
  File "/usr/local/lib/python3.8/site-packages/_pytest/main.py", line 316 in pytest_cmdline_main
  File "/usr/local/lib/python3.8/site-packages/pluggy/_callers.py", line 39 in _multicall
  File "/usr/local/lib/python3.8/site-packages/pluggy/_manager.py", line 80 in _hookexec
  File "/usr/local/lib/python3.8/site-packages/pluggy/_hooks.py", line 265 in __call__
  File "/usr/local/lib/python3.8/site-packages/_pytest/config/__init__.py", line 166 in main
  File "/usr/local/lib/python3.8/site-packages/_pytest/config/__init__.py", line 189 in console_main
  File "/usr/local/lib/python3.8/site-packages/pytest/__main__.py", line 5 in <module>
  File "/usr/local/lib/python3.8/runpy.py", line 87 in _run_code
  File "/usr/local/lib/python3.8/runpy.py", line 194 in _run_module_as_main
langchain/vectorstores/chroma.py:359:        embeddings = self._embedding_function.embed_documents(list(text))
langchain/text_splitter.py:45:        splits = list(text)
 D .dockerignore
 M Dockerfile
 M tests/integration_tests/vectorstores/test_chroma.py
?? core

~~~

**Assistant**

~~~
The test process crashed natively while importing chromadb's DB backend, before reaching any of my code. It also left a `core` file that wasn't there before. I'll find the cause.
~~~

#### 6. bash

~~~
cd /testbed; ls -la core; ulimit -c 0; python -m pytest tests/integration_tests/vectorstores/test_chroma.py -q 2>&1 | head -20; for m in duckdb clickhouse_connect hnswlib chromadb.db.duckdb; do echo "== $m"; python -c "import $m; print('ok')" 2>&1 | tail -3; echo "rc ${PIPESTATUS[0]}"; done; pip list 2>/dev/null | grep -iE "duckdb|hnsw|chroma|numpy|pandas"; uname -m; grep -m1 flags /proc/cpuinfo | grep -oE "avx[^ ]*" | sort -u | tr '\n' ' '
~~~

**Result 6**

~~~
exit code 0, 4.8s
-rw------- 1 root root 893071360 Dec 23 10:44 core
Fatal Python error: Illegal instruction

Thread 0x00007fffdfa246c0 (most recent call first):
  File "/usr/local/lib/python3.8/threading.py", line 306 in wait
  File "/usr/local/lib/python3.8/queue.py", line 179 in get
  File "/usr/local/lib/python3.8/site-packages/posthog/consumer.py", line 104 in next
  File "/usr/local/lib/python3.8/site-packages/posthog/consumer.py", line 73 in upload
  File "/usr/local/lib/python3.8/site-packages/posthog/consumer.py", line 62 in run
  File "/usr/local/lib/python3.8/threading.py", line 932 in _bootstrap_inner
  File "/usr/local/lib/python3.8/threading.py", line 890 in _bootstrap

Current thread 0x00007fffff1e6740 (most recent call first):
  File "<frozen importlib._bootstrap>", line 219 in _call_with_frames_removed
  File "<frozen importlib._bootstrap_external>", line 1166 in create_module
  File "<frozen importlib._bootstrap>", line 556 in module_from_spec
  File "<frozen importlib._bootstrap>", line 657 in _load_unlocked
  File "<frozen importlib._bootstrap>", line 975 in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 991 in _find_and_load
  File "/usr/local/lib/python3.8/site-packages/chromadb/db/index/hnswlib.py", line 7 in <module>
  File "<frozen importlib._bootstrap>", line 219 in _call_with_frames_removed
== duckdb
ok
rc 0
== clickhouse_connect
ok
rc 0
== hnswlib
rc 132
== chromadb.db.duckdb
rc 132
chromadb                      0.3.23
duckdb                        0.8.0
duckdb-engine                 0.7.2
hnswlib                       0.7.0
numpy                         1.24.3
pandas                        2.0.1
x86_64
avx avx2
~~~

**Solver note**

~~~
The hnswlib binary crashes with SIGILL on this machine, so I'm swapping in a brute-force stand-in outside the repo to run the Chroma tests; I'm checking which parts of its API chromadb uses first.


~~~

#### 7. bash

~~~
cd /testbed; rm core; git status --short; cat /usr/local/lib/python3.8/site-packages/chromadb/db/index/hnswlib.py
~~~

**Result 7**

~~~
exit code 0, 0.3s
 D .dockerignore
 M Dockerfile
 M tests/integration_tests/vectorstores/test_chroma.py
import os
import pickle
import time
from typing import Dict, List, Optional, Set, Tuple, Union, cast

from chromadb.api.types import Embeddings, IndexMetadata
import hnswlib
from chromadb.config import Settings
from chromadb.db.index import Index
from chromadb.errors import (
    NoIndexException,
    InvalidDimensionException,
    NotEnoughElementsException,
)
import logging
import re
from uuid import UUID
import multiprocessing

logger = logging.getLogger(__name__)


valid_params = {
    "hnsw:space": r"^(l2|cosine|ip)$",
    "hnsw:construction_ef": r"^\d+$",
    "hnsw:search_ef": r"^\d+$",
    "hnsw:M": r"^\d+$",
    "hnsw:num_threads": r"^\d+$",
    "hnsw:resize_factor": r"^\d+(\.\d+)?$",
}


class HnswParams:
    space: str
    construction_ef: int
    search_ef: int
    M: int
    num_threads: int
    resize_factor: float

    def __init__(self, metadata: Dict[str, str]):
        metadata = metadata or {}

        # Convert all values to strings for future compatibility.
        metadata = {k: str(v) for k, v in metadata.items()}

        for param, value in metadata.items():
            if param.startswith("hnsw:"):
                if param not in valid_params:
                    raise ValueError(f"Unknown HNSW parameter: {param}")
                if not re.match(valid_params[param], value):
                    raise ValueError(
                        f"Invalid value for HNSW parameter: {param} = {value}"
                    )

        self.space = metadata.get("hnsw:space", "l2")
        self.construction_ef = int(metadata.get("hnsw:construction_ef", 100))
        self.search_ef = int(metadata.get("hnsw:search_ef", 10))
        self.M = int(metadata.get("hnsw:M", 16))
        self.num_threads = int(
            metadata.get("hnsw:num_threads", multiprocessing.cpu_count())
        )
        self.resize_factor = float(metadata.get("hnsw:resize_factor", 1.2))


def hexid(id: Union[str, UUID]) -> str:
    """Backwards compatibility for old indexes which called uuid.hex on UUID ids"""
    return id.hex if isinstance(id, UUID) else id


def delete_all_indexes(settings: Settings) -> None:
    if os.path.exists(f"{settings.persist_directory}/index"):
        for file in os.listdir(f"{settings.persist_directory}/index"):
            os.remove(f"{settings.persist_directory}/index/{file}")


class Hnswlib(Index):
    _id: str
    _index: hnswlib.Index
    _index_metadata: IndexMetadata
    _params: HnswParams
    _id_to_label: Dict[str, int]
    _label_to_id: Dict[int, UUID]

    def __init__(self, id: str, settings: Settings, metadata: Dict[str, str]):
        self._save_folder = settings.persist_directory + "/index"
        self._params = HnswParams(metadata)
        self._id = id
        self._index = None
        # Mapping of IDs to HNSW integer labels
        self._id_to_label = {}
        self._label_to_id = {}

        self._load()

    def _init_index(self, dimensionality: int) -> None:
        # more comments available at the source: https://github.com/nmslib/hnswlib

        index = hnswlib.Index(
            space=self._params.space, dim=dimensionality
        )  # possible options are l2, cosine or ip
        index.init_index(
            max_elements=1000,
            ef_construction=self._params.construction_ef,
            M=self._params.M,
        )
        index.set_ef(self._params.search_ef)
        index.set_num_threads(self._params.num_threads)

        self._index = index
        self._index_metadata = {
            "dimensionality": dimensionality,
            "elements": 0,
            "time_created": time.time(),
        }
        self._save()

    def _check_dimensionality(self, data: Embeddings) -> None:
        """Assert that the given data matches the index dimensionality"""
        dim = len(data[0])
        idx_dim = self._index.dim
        if dim != idx_dim:
            raise InvalidDimensionException(
                f"Dimensionality of ({dim}) does not match index dimensionality ({idx_dim})"
            )

    def add(
        self, ids: List[UUID], embeddings: Embeddings, update: bool = False
    ) -> None:
        """Add or update embeddings to the index"""

        dim = len(embeddings[0])

        if self._index is None:
            self._init_index(dim)
        # Calling init_index will ensure the index is not none, so we can safely cast
        self._index = cast(hnswlib.Index, self._index)

        # Check dimensionality
        self._check_dimensionality(embeddings)

        labels = []
        for id in ids:
            if hexid(id) in self._id_to_label:
                if update:
                    labels.append(self._id_to_label[hexid(id)])
                else:
                    raise ValueError(f"ID {id} already exists in index")
            else:
                self._index_metadata["elements"] += 1
                next_label = self._index_metadata["elements"]
                self._id_to_label[hexid(id)] = next_label
                self._label_to_id[next_label] = id
                labels.append(next_label)

        if self._index_metadata["elements"] > self._index.get_max_elements():
            new_size = max(
                self._index_metadata["elements"] * self._params.resize_factor, 1000
            )
            self._index.resize_index(int(new_size))

        self._index.add_items(embeddings, labels)
        self._save()

    def delete(self) -> None:
        # delete files, dont throw error if they dont exist
        try:
            os.remove(f"{self._save_folder}/id_to_uuid_{self._id}.pkl")
            os.remove(f"{self._save_folder}/uuid_to_id_{self._id}.pkl")
            os.remove(f"{self._save_folder}/index_{self._id}.bin")
            os.remove(f"{self._save_folder}/index_metadata_{self._id}.pkl")
        except Exception:
            pass

        self._index = None
        self._collection_uuid = None
        self._id_to_label = {}
        self._label_to_id = {}

    def delete_from_index(self, ids: List[UUID]) -> None:
        if self._index is not None:
            for id in ids:
                label = self._id_to_label[hexid(id)]
                self._index.mark_deleted(label)
                del self._label_to_id[label]
                del self._id_to_label[hexid(id)]

        self._save()

    def _save(self) -> None:
        # create the directory if it doesn't exist
        if not os.path.exists(f"{self._save_folder}"):
            os.makedirs(f"{self._save_folder}")

        if self._index is None:
            return
        self._index.save_index(f"{self._save_folder}/index_{self._id}.bin")

        # pickle the mappers
        # Use old filenames for backwards compatibility
        with open(f"{self._save_folder}/id_to_uuid_{self._id}.pkl", "wb") as f:
            pickle.dump(self._label_to_id, f, pickle.HIGHEST_PROTOCOL)
        with open(f"{self._save_folder}/uuid_to_id_{self._id}.pkl", "wb") as f:
            pickle.dump(self._id_to_label, f, pickle.HIGHEST_PROTOCOL)
        with open(f"{self._save_folder}/index_metadata_{self._id}.pkl", "wb") as f:
            pickle.dump(self._index_metadata, f, pickle.HIGHEST_PROTOCOL)

        logger.debug(f"Index saved to {self._save_folder}/index.bin")

    def _exists(self) -> None:
        return

    def _load(self) -> None:
        if not os.path.exists(f"{self._save_folder}/index_{self._id}.bin"):
            return

        # unpickle the mappers
        with open(f"{self._save_folder}/id_to_uuid_{self._id}.pkl", "rb") as f:
            self._label_to_id = pickle.load(f)
        with open(f"{self._save_folder}/uuid_to_id_{self._id}.pkl", "rb") as f:
            self._id_to_label = pickle.load(f)
        with open(f"{self._save_folder}/index_metadata_{self._id}.pkl", "rb") as f:
            self._index_metadata = pickle.load(f)

        p = hnswlib.Index(
            space=self._params.space, dim=self._index_metadata["dimensionality"]
        )
        self._index = p
        self._index.load_index(
            f"{self._save_folder}/index_{self._id}.bin",
            max_elements=self._index_metadata["elements"],
        )
        self._index.set_ef(self._params.search_ef)
        self._index.set_num_threads(self._params.num_threads)

    def get_nearest_neighbors(
        self, query: Embeddings, k: int, ids: Optional[List[UUID]] = None
    ) -> Tuple[List[List[UUID]], List[List[float]]]:
        if self._index is None:
            raise NoIndexException(
                "Index not found, please create an instance before querying"
            )

        # Check dimensionality
        self._check_dimensionality(query)

        if k > self._index_metadata["elements"]:
            raise NotEnoughElementsException(
                f"Number of requested results {k} cannot be greater than number of elements in index {self._index_metadata['elements']}"
            )

        s2 = time.time()
        # get ids from uuids as a set, if they are available
        labels: Set[int] = set()
        if ids is not None:
            labels = {self._id_to_label[hexid(id)] for id in ids}
            if len(labels) < k:
                k = len(labels)

        filter_function = None
        if len(labels) != 0:
            filter_function = lambda label: label in labels  # NOQA: E731

        logger.debug(f"time to pre process our knn query: {time.time() - s2}")

        s3 = time.time()
        database_labels, distances = self._index.knn_query(
            query, k=k, filter=filter_function
        )
        distances = cast(List[List[float]], distances)
        logger.debug(f"time to run knn query: {time.time() - s3}")

        return_ids = [
            [self._label_to_id[label] for label in labels] for labels in database_labels
        ]
        return return_ids, distances

~~~

#### 8. create

~~~
{
 "path": "/tmp/stubs/hnswlib.py",
 "content": "\"\"\"Exact brute-force stand-in for the hnswlib.Index API that chromadb 0.3.23 uses.\"\"\"\nimport pickle\n\nimport numpy as np\n\n\nclass Index:\n    def __init__(self, space, dim):\n        self.space, self.dim = space, dim\n        self.items, self.deleted, self.max_elements = {}, set(), 0\n\n    def init_index(self, max_elements, ef_construction=200, M=16):\n        self.max_elements = max_elements\n\n    def set_ef(self, ef):\n        pass\n\n    def set_num_threads(self, n):\n        pass\n\n    def get_max_elements(self):\n        return self.max_elements\n\n    def resize_index(self, n):\n        self.max_elements = n\n\n    def add_items(self, data, ids):\n        for label, vec in zip(ids, np.asarray(data, dtype=np.float32)):\n            self.items[int(label)] = vec\n\n    def mark_deleted(self, label):\n        self.deleted.add(label)\n\n    def save_index(self, path):\n        with open(path, \"wb\") as f:\n            pickle.dump((self.items, self.deleted, self.max_elements), f)\n\n    def load_index(self, path, max_elements=0):\n        with open(path, \"rb\") as f:\n            self.items, self.deleted, self.max_elements = pickle.load(f)\n\n    def _distance(self, a, b):\n        if self.space == \"l2\":\n            return float(((a - b) ** 2).sum())\n        if self.space == \"cosine\":\n            a, b = a / np.linalg.norm(a), b / np.linalg.norm(b)\n        return float(1 - a @ b)\n\n    def knn_query(self, data, k=1, filter=None):\n        labels, distances = [], []\n        for query in np.atleast_2d(np.asarray(data, dtype=np.float32)):\n            found = sorted(\n                (self._distance(query, vec), label)\n                for label, vec in self.items.items()\n                if label not in self.deleted and (filter is None or filter(label))\n            )[:k]\n            if len(found) < k:\n                raise RuntimeError(\"Cannot return the results in a contiguous 2D array\")\n            distances.append([d for d, _ in found])\n            labels.append([label for _, label in found])\n        return np.array(labels), np.array(distances)\n"
}
~~~

**Result 8**

~~~
Created /tmp/stubs/hnswlib.py.
~~~

#### 9. bash

~~~
ulimit -c 0; mkdir -p /tmp/run && cp -r /testbed/tests /tmp/run/ && cd /tmp/run && PYTHONPATH=/tmp/stubs:/testbed python -m pytest tests/integration_tests/vectorstores/test_chroma.py -q -p no:cacheprovider 2>&1 | grep -vE "^  (File|/)" | tail -60; cd /testbed; git status --short
~~~

**Result 9**

~~~
exit code 0, 7.8s
                        connection=low_conn,
                        preload_content=False,
                        decode_content=False,
                    )
                except Exception:
                    # If we hit any problems here, clean up the connection.
                    # Then, raise so that we can handle the actual exception.
                    low_conn.close()
                    raise

        except (ProtocolError, OSError) as err:
            raise ConnectionError(err, request=request)

        except MaxRetryError as e:
            if isinstance(e.reason, ConnectTimeoutError):
                # TODO: Remove this in 3.0.0: see #2811
                if not isinstance(e.reason, NewConnectionError):
                    raise ConnectTimeout(e, request=request)

            if isinstance(e.reason, ResponseError):
                raise RetryError(e, request=request)

            if isinstance(e.reason, _ProxyError):
                raise ProxyError(e, request=request)

            if isinstance(e.reason, _SSLError):
                # This branch is for urllib3 v1.22 and later.
                raise SSLError(e, request=request)

>           raise ConnectionError(e, request=request)
E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/sentence-transformers/all-MiniLM-L6-v2 (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7fff19f4f100>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))

/usr/local/lib/python3.8/site-packages/requests/adapters.py:565: ConnectionError
------------------------------ Captured log call -------------------------------
WARNING  chromadb:__init__.py:54 Using embedded DuckDB without persistence: data will be transient
WARNING  chromadb.api.models.Collection:Collection.py:55 No embedding_function provided, using default embedding function: SentenceTransformerEmbeddingFunction
=============================== warnings summary ===============================
../../testbed/langchain/vectorstores/analyticdb.py:20
    Base = declarative_base()  # type: Any

tests/integration_tests/vectorstores/test_chroma.py::test_chroma
    warnings.warn("pkg_resources is deprecated as an API", DeprecationWarning)

tests/integration_tests/vectorstores/test_chroma.py::test_chroma
  Implementing implicit namespace packages (as specified in PEP 420) is preferred to `pkg_resources.declare_namespace`. See https://setuptools.pypa.io/en/latest/references/keywords.html#keyword-namespace-packages
    declare_namespace(pkg)

tests/integration_tests/vectorstores/test_chroma.py::test_chroma
tests/integration_tests/vectorstores/test_chroma.py::test_chroma
tests/integration_tests/vectorstores/test_chroma.py::test_chroma
tests/integration_tests/vectorstores/test_chroma.py::test_chroma
  Implementing implicit namespace packages (as specified in PEP 420) is preferred to `pkg_resources.declare_namespace`. See https://setuptools.pypa.io/en/latest/references/keywords.html#keyword-namespace-packages
    declare_namespace(pkg)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/integration_tests/vectorstores/test_chroma.py::test_chroma_update_document_embedding[updated foo]
FAILED tests/integration_tests/vectorstores/test_chroma.py::test_chroma_update_document_embedding[]
FAILED tests/integration_tests/vectorstores/test_chroma.py::test_chroma_update_document_without_embedding_function
3 failed, 12 passed, 7 warnings in 4.66s
 D .dockerignore
 M Dockerfile
 M tests/integration_tests/vectorstores/test_chroma.py

~~~

**Solver note**

~~~
The existing tests pass and the two failing cases fail for the issue's reason. I'm replacing the test that needs an embedding model download with the issue's own assertion, then applying the fix.


~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/integration_tests/vectorstores/test_chroma.py",
 "old": "    assert peek[\"documents\"][other] == \"bar\"\n\n\ndef test_chroma_update_document_without_embedding_function() -> None:\n    \"\"\"Test that update_document still requires an embedding function.\"\"\"\n    docsearch = Chroma(collection_name=\"test_collection\")\n    with pytest.raises(ValueError, match=\"embedding function\"):\n        docsearch.update_document(\"doc1\", Document(page_content=\"updated foo\"))\n",
 "new": "    assert peek[\"documents\"][other] == \"bar\"\n"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/integration_tests/vectorstores/test_chroma.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/integration_tests/vectorstores/test_chroma.py",
 "old": "    assert output == [Document(page_content=updated_content, metadata={\"page\": \"0\"})]\n\n\n@pytest.mark.parametrize(\"updated_content\"",
 "new": "    assert output == [Document(page_content=updated_content, metadata={\"page\": \"0\"})]\n\n    # Assert that the stored embedding is the embedding of the updated content\n    peek = docsearch._collection.peek()\n    new_embedding = peek[\"embeddings\"][peek[\"ids\"].index(document_id)]\n    assert new_embedding == FakeEmbeddings().embed_documents([updated_content])[0]\n\n\n@pytest.mark.parametrize(\"updated_content\""
}
~~~

**Result 11**

~~~
Edited /testbed/tests/integration_tests/vectorstores/test_chroma.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/langchain/vectorstores/chroma.py",
 "old": "embed_documents(list(text))",
 "new": "embed_documents([text])"
}
~~~

**Result 12**

~~~
Edited /testbed/langchain/vectorstores/chroma.py (1 replacement(s)).
~~~

#### 13. bash

~~~
ulimit -c 0; rm -rf /tmp/run; mkdir -p /tmp/run && cp -r /testbed/tests /tmp/run/ && cd /tmp/run && PYTHONPATH=/tmp/stubs:/testbed python -m pytest tests/integration_tests/vectorstores/test_chroma.py -q -p no:cacheprovider 2>&1 | tail -8; cd /testbed; black --check langchain/vectorstores/chroma.py tests/integration_tests/vectorstores/test_chroma.py; git status --short; git diff langchain
~~~

**Result 13**

~~~
exit code 0, 3.0s
tests/integration_tests/vectorstores/test_chroma.py::test_chroma
tests/integration_tests/vectorstores/test_chroma.py::test_chroma
  /usr/local/lib/python3.8/site-packages/pkg_resources/__init__.py:2870: DeprecationWarning: Deprecated call to `pkg_resources.declare_namespace('sphinxcontrib')`.
  Implementing implicit namespace packages (as specified in PEP 420) is preferred to `pkg_resources.declare_namespace`. See https://setuptools.pypa.io/en/latest/references/keywords.html#keyword-namespace-packages
    declare_namespace(pkg)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
14 passed, 7 warnings in 0.54s
would reformat tests/integration_tests/vectorstores/test_chroma.py

Oh no! 💥 💔 💥
1 file would be reformatted, 1 file would be left unchanged.
 D .dockerignore
 M Dockerfile
 M langchain/vectorstores/chroma.py
 M tests/integration_tests/vectorstores/test_chroma.py
diff --git a/langchain/vectorstores/chroma.py b/langchain/vectorstores/chroma.py
index 39577b0c..9c6307d0 100644
--- a/langchain/vectorstores/chroma.py
+++ b/langchain/vectorstores/chroma.py
@@ -356,7 +356,7 @@ class Chroma(VectorStore):
             raise ValueError(
                 "For update, you must specify an embedding function on creation."
             )
-        embeddings = self._embedding_function.embed_documents(list(text))
+        embeddings = self._embedding_function.embed_documents([text])

         self._collection.update(
             ids=[document_id],

~~~

**Assistant**

~~~
Black wants one line in my test wrapped, so I'll do that.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/integration_tests/vectorstores/test_chroma.py",
 "old": "    assert peek[\"embeddings\"][updated] == embedding.embed_documents([updated_content])[0]\n",
 "new": "    expected = embedding.embed_documents([updated_content])[0]\n    assert peek[\"embeddings\"][updated] == expected\n"
}
~~~

**Result 14**

~~~
Edited /testbed/tests/integration_tests/vectorstores/test_chroma.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
ulimit -c 0; rm -rf /tmp/run; mkdir -p /tmp/run && cp -r /testbed/tests /tmp/run/ && cd /tmp/run && PYTHONPATH=/tmp/stubs:/testbed python -m pytest tests/integration_tests/vectorstores/test_chroma.py -q -p no:cacheprovider 2>&1 | tail -1; cd /testbed; black --check langchain/vectorstores/chroma.py tests/integration_tests/vectorstores/test_chroma.py; rm -rf /tmp/run /tmp/stubs; git status --short
~~~

**Result 15**

~~~
exit code 0, 3.0s
14 passed, 7 warnings in 0.54s
All done! ✨ 🍰 ✨
2 files would be left unchanged.
 D .dockerignore
 M Dockerfile
 M langchain/vectorstores/chroma.py
 M tests/integration_tests/vectorstores/test_chroma.py

~~~

**Assistant**

~~~
I fixed the bug: `Chroma.update_document` now embeds the whole updated document, so the issue's last assertion holds. All 14 tests in `test_chroma.py` pass, but only with a stand-in for one of Chroma's dependencies (see below).

**Cause:** in `langchain/vectorstores/chroma.py`, `list(text)` split the content into single characters, and only the first character's embedding was stored. It now calls `embed_documents([text])`. Updating a document to empty text also works now; before, it failed. I searched the rest of `langchain` for the same mistake and found no other case.

**Tests** (in `tests/integration_tests/vectorstores/test_chroma.py`):
- The existing update test now also checks the issue's last assertion. `FakeEmbeddings` gives every single text the same vector, so that check passes even with the bug.
- A new test uses `ConsistentFakeEmbeddings`, which can tell texts apart. It covers normal, one-character and empty content, and checks that other documents are left alone. The normal and empty cases failed before the fix.

**How I ran them:** the installed `hnswlib` crashes on this machine with an illegal CPU instruction, so Chroma can't run here as it is. I used a temporary brute-force replacement for `hnswlib`, kept outside the repo and since deleted. It's worth running the test file once on a machine where `hnswlib` works.

I didn't add a test for updating without an embedding function, because Chroma tries to download a model just to set that up. The fix doesn't touch that path.
~~~

Session completed.
