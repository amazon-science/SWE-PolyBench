# langchain-ai__langchain-5450

Local evaluation result: resolved.

Submitted patch SHA-256: `fcad6ab206d55d3c7a30ba1ba0dd2e917ae870538a16edec95677e3cddfb00e1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat langchain/embeddings/huggingface.py langchain/vectorstores/faiss.py; ls tests/integration_tests/embeddings tests/integration_tests/vectorstores tests/unit_tests tests/unit_tests/vectorstores; cat tests/integration_tests/embeddings/test_huggingface.py tests/integration_tests/vectorstores/test_faiss.py
~~~

**Result 1**

~~~
exit code 0, 0.4s
64b4165c bump 185 (#5442)
9d658aaa Add more code splitters (go, rst, js, java, cpp, scala, ruby, php, swift, rust) (#5171)
a61b7f7e adding MongoDBAtlasVectorSearch (#5338)
 D .dockerignore
 M Dockerfile
"""Wrapper around HuggingFace embedding models."""
from typing import Any, Dict, List, Optional

from pydantic import BaseModel, Extra, Field

from langchain.embeddings.base import Embeddings

DEFAULT_MODEL_NAME = "sentence-transformers/all-mpnet-base-v2"
DEFAULT_INSTRUCT_MODEL = "hkunlp/instructor-large"
DEFAULT_EMBED_INSTRUCTION = "Represent the document for retrieval: "
DEFAULT_QUERY_INSTRUCTION = (
    "Represent the question for retrieving supporting documents: "
)


class HuggingFaceEmbeddings(BaseModel, Embeddings):
    """Wrapper around sentence_transformers embedding models.

    To use, you should have the ``sentence_transformers`` python package installed.

    Example:
        .. code-block:: python

            from langchain.embeddings import HuggingFaceEmbeddings

            model_name = "sentence-transformers/all-mpnet-base-v2"
            model_kwargs = {'device': 'cpu'}
            hf = HuggingFaceEmbeddings(model_name=model_name, model_kwargs=model_kwargs)
    """

    client: Any  #: :meta private:
    model_name: str = DEFAULT_MODEL_NAME
    """Model name to use."""
    cache_folder: Optional[str] = None
    """Path to store models.
    Can be also set by SENTENCE_TRANSFORMERS_HOME environment variable."""
    model_kwargs: Dict[str, Any] = Field(default_factory=dict)
    """Key word arguments to pass to the model."""
    encode_kwargs: Dict[str, Any] = Field(default_factory=dict)
    """Key word arguments to pass when calling the `encode` method of the model."""

    def __init__(self, **kwargs: Any):
        """Initialize the sentence_transformer."""
        super().__init__(**kwargs)
        try:
            import sentence_transformers

        except ImportError as exc:
            raise ImportError(
                "Could not import sentence_transformers python package. "
                "Please install it with `pip install sentence_transformers`."
            ) from exc

        self.client = sentence_transformers.SentenceTransformer(
            self.model_name, cache_folder=self.cache_folder, **self.model_kwargs
        )

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.forbid

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Compute doc embeddings using a HuggingFace transformer model.

        Args:
            texts: The list of texts to embed.

        Returns:
            List of embeddings, one for each text.
        """
        texts = list(map(lambda x: x.replace("\n", " "), texts))
        embeddings = self.client.encode(texts, **self.encode_kwargs)
        return embeddings.tolist()

    def embed_query(self, text: str) -> List[float]:
        """Compute query embeddings using a HuggingFace transformer model.

        Args:
            text: The text to embed.

        Returns:
            Embeddings for the text.
        """
        text = text.replace("\n", " ")
        embedding = self.client.encode(text, **self.encode_kwargs)
        return embedding.tolist()


class HuggingFaceInstructEmbeddings(BaseModel, Embeddings):
    """Wrapper around sentence_transformers embedding models.

    To use, you should have the ``sentence_transformers``
    and ``InstructorEmbedding`` python packages installed.

    Example:
        .. code-block:: python

            from langchain.embeddings import HuggingFaceInstructEmbeddings

            model_name = "hkunlp/instructor-large"
            model_kwargs = {'device': 'cpu'}
            hf = HuggingFaceInstructEmbeddings(
                model_name=model_name, model_kwargs=model_kwargs
            )
    """

    client: Any  #: :meta private:
    model_name: str = DEFAULT_INSTRUCT_MODEL
    """Model name to use."""
    cache_folder: Optional[str] = None
    """Path to store models.
    Can be also set by SENTENCE_TRANSFORMERS_HOME environment variable."""
    model_kwargs: Dict[str, Any] = Field(default_factory=dict)
    """Key word arguments to pass to the model."""
    embed_instruction: str = DEFAULT_EMBED_INSTRUCTION
    """Instruction to use for embedding documents."""
    query_instruction: str = DEFAULT_QUERY_INSTRUCTION
    """Instruction to use for embedding query."""

    def __init__(self, **kwargs: Any):
        """Initialize the sentence_transformer."""
        super().__init__(**kwargs)
        try:
            from InstructorEmbedding import INSTRUCTOR

            self.client = INSTRUCTOR(
                self.model_name, cache_folder=self.cache_folder, **self.model_kwargs
            )
        except ImportError as e:
            raise ValueError("Dependencies for InstructorEmbedding not found.") from e

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.forbid

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Compute doc embeddings using a HuggingFace instruct model.

        Args:
            texts: The list of texts to embed.

        Returns:
            List of embeddings, one for each text.
        """
        instruction_pairs = [[self.embed_instruction, text] for text in texts]
        embeddings = self.client.encode(instruction_pairs)
        return embeddings.tolist()

    def embed_query(self, text: str) -> List[float]:
        """Compute query embeddings using a HuggingFace instruct model.

        Args:
            text: The text to embed.

        Returns:
            Embeddings for the text.
        """
        instruction_pair = [self.query_instruction, text]
        embedding = self.client.encode([instruction_pair])[0]
        return embedding.tolist()
"""Wrapper around FAISS vector database."""
from __future__ import annotations

import math
import os
import pickle
import uuid
from pathlib import Path
from typing import
...[17494 characters omitted]...
ependable_faiss_import()
        faiss.write_index(
            self.index, str(path / "{index_name}.faiss".format(index_name=index_name))
        )

        # save docstore and index_to_docstore_id
        with open(path / "{index_name}.pkl".format(index_name=index_name), "wb") as f:
            pickle.dump((self.docstore, self.index_to_docstore_id), f)

    @classmethod
    def load_local(
        cls, folder_path: str, embeddings: Embeddings, index_name: str = "index"
    ) -> FAISS:
        """Load FAISS index, docstore, and index_to_docstore_id to disk.

        Args:
            folder_path: folder path to load index, docstore,
                and index_to_docstore_id from.
            embeddings: Embeddings to use when generating queries
            index_name: for saving with a specific index file name
        """
        path = Path(folder_path)
        # load index separately since it is not picklable
        faiss = dependable_faiss_import()
        index = faiss.read_index(
            str(path / "{index_name}.faiss".format(index_name=index_name))
        )

        # load docstore and index_to_docstore_id
        with open(path / "{index_name}.pkl".format(index_name=index_name), "rb") as f:
            docstore, index_to_docstore_id = pickle.load(f)
        return cls(embeddings.embed_query, index, docstore, index_to_docstore_id)

    def _similarity_search_with_relevance_scores(
        self,
        query: str,
        k: int = 4,
        **kwargs: Any,
    ) -> List[Tuple[Document, float]]:
        """Return docs and their similarity scores on a scale from 0 to 1."""
        if self.relevance_score_fn is None:
            raise ValueError(
                "normalize_score_fn must be provided to"
                " FAISS constructor to normalize scores"
            )
        docs_and_scores = self.similarity_search_with_score(query, k=k)
        return [(doc, self.relevance_score_fn(score)) for doc, score in docs_and_scores]
tests/integration_tests/embeddings:
__init__.py
test_cohere.py
test_elasticsearch.py
test_google_palm.py
test_huggingface.py
test_huggingface_hub.py
test_jina.py
test_llamacpp.py
test_modelscope_hub.py
test_mosaicml.py
test_openai.py
test_self_hosted.py
test_sentence_transformer.py
test_tensorflow_hub.py
test_vertexai.py

tests/integration_tests/vectorstores:
__init__.py
cassettes
conftest.py
docarray
docker-compose
fake_embeddings.py
fixtures
test_analyticdb.py
test_annoy.py
test_atlas.py
test_chroma.py
test_deeplake.py
test_elasticsearch.py
test_faiss.py
test_lancedb.py
test_milvus.py
test_mongodb_atlas.py
test_myscale.py
test_opensearch.py
test_pgvector.py
test_pinecone.py
test_qdrant.py
test_redis.py
test_tair.py
test_vectara.py
test_weaviate.py
test_zilliz.py

tests/unit_tests:
__init__.py
agents
callbacks
chains
chat_models
client
conftest.py
data
docstore
document_loaders
evaluation
examples
llms
memory
output_parsers
prompts
retrievers
test_bash.py
test_depedencies.py
test_document_transformers.py
test_formatting.py
test_math_utils.py
test_pytest_config.py
test_python.py
test_schema.py
test_sql_database.py
test_sql_database_schema.py
test_text_splitter.py
tools
utilities
vectorstores

tests/unit_tests/vectorstores:
__init__.py
test_sklearn.py
test_utils.py
"""Test huggingface embeddings."""

from langchain.embeddings.huggingface import (
    HuggingFaceEmbeddings,
    HuggingFaceInstructEmbeddings,
)


def test_huggingface_embedding_documents() -> None:
    """Test huggingface embeddings."""
    documents = ["foo bar"]
    embedding = HuggingFaceEmbeddings()
    output = embedding.embed_documents(documents)
    assert len(output) == 1
    assert len(output[0]) == 768


def test_huggingface_embedding_query() -> None:
    """Test huggingface embeddings."""
    document = "foo bar"
    embedding = HuggingFaceEmbeddings(encode_kwargs={"batch_size": 16})
    output = embedding.embed_query(document)
    assert len(output) == 768


def test_huggingface_instructor_embedding_documents() -> None:
    """Test huggingface embeddings."""
    documents = ["foo bar"]
    embedding = HuggingFaceInstructEmbeddings()
    output = embedding.embed_documents(documents)
    assert len(output) == 1
    assert len(output[0]) == 768


def test_huggingface_instructor_embedding_query() -> None:
    """Test huggingface embeddings."""
    query = "foo bar"
    embedding = HuggingFaceInstructEmbeddings()
    output = embedding.embed_query(query)
    assert len(output) == 768
"""Test FAISS functionality."""
import math
import tempfile

import pytest

from langchain.docstore.document import Document
from langchain.docstore.in_memory import InMemoryDocstore
from langchain.docstore.wikipedia import Wikipedia
from langchain.vectorstores.faiss import FAISS
from tests.integration_tests.vectorstores.fake_embeddings import FakeEmbeddings


def test_faiss() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings())
    index_to_id = docsearch.index_to_docstore_id
    expected_docstore = InMemoryDocstore(
        {
            index_to_id[0]: Document(page_content="foo"),
            index_to_id[1]: Document(page_content="bar"),
            index_to_id[2]: Document(page_content="baz"),
        }
    )
    assert docsearch.docstore.__dict__ == expected_docstore.__dict__
    output = docsearch.similarity_search("foo", k=1)
    assert output == [Document(page_content="foo")]


def test_faiss_vector_sim() -> None:
    """Test vector similarity."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings())
    index_to_id = docsearch.index_to_docstore_id
    expected_docstore = InMemoryDocstore(
        {
            index_to_id[0]: Document(page_content="foo"),
            index_to_id[1]: Document(page_content="bar"),
            index_to_id[2]: Document(page_content="baz"),
        }
    )
    assert docsearch.docstore.__dict__ == expected_docstore.__dict__
    query_vec = FakeEmbeddings().embed_query(text="foo")
    output = docsearch.similarity_search_by_vector(query_vec, k=1)
    assert output == [Document(page_content="foo")]

    # make sure we can have k > docstore size
    output = docsearch.max_marginal_relevance_search_by_vector(query_vec, k=10)
    assert len(output) == len(texts)


def test_faiss_with_metadatas() -> None:
    """Test end to end construction and search."""
    texts = ["foo", "bar", "baz"]
    metadatas = [{"page": i} for i in range(len(texts))]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings(), metadatas=metadatas)
    expected_docstore = InMemoryDocstore(
        {
            docsearch.index_to_docstore_id[0]: Document(
                page_content="foo", metadata={"page": 0}
            ),
            docsearch.index_to_docstore_id[1]: Document(
                page_content="bar", metadata={"page": 1}
            ),
            docsearch.index_to_docstore_id[2]: Document(
                page_content="baz", metadata={"page": 2}
            ),
        }
    )
    assert docsearch.docstore.__dict__ == expected_docstore.__dict__
    output = docsearch.similarity_search("foo", k=1)
    assert output == [Document(page_content="foo", metadata={"page": 0})]


def test_faiss_search_not_found() -> None:
    """Test what happens when document is not found."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings())
    # Get rid of the docstore to purposefully induce errors.
    docsearch.docstore = InMemoryDocstore({})
    with pytest.raises(ValueError):
        docsearch.similarity_search("foo")


def test_faiss_add_texts() -> None:
    """Test end to end adding of texts."""
    # Create initial doc store.
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings())
    # Test adding a similar document as before.
    docsearch.add_texts(["foo"])
    output = docsearch.similarity_search("foo", k=2)
    assert output == [Document(page_content="foo"), Document(page_content="foo")]


def test_faiss_add_texts_not_supported() -> None:
    """Test adding of texts to a docstore that doesn't support it."""
    docsearch = FAISS(FakeEmbeddings().embed_query, None, Wikipedia(), {})
    with pytest.raises(ValueError):
        docsearch.add_texts(["foo"])


def test_faiss_local_save_load() -> None:
    """Test end to end serialization."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(texts, FakeEmbeddings())

    with tempfile.NamedTemporaryFile() as temp_file:
        docsearch.save_local(temp_file.name)
        new_docsearch = FAISS.load_local(temp_file.name, FakeEmbeddings())
    assert new_docsearch.index is not None


def test_faiss_similarity_search_with_relevance_scores() -> None:
    """Test the similarity search with normalized similarities."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(
        texts,
        FakeEmbeddings(),
        normalize_score_fn=lambda score: 1.0 - score / math.sqrt(2),
    )
    outputs = docsearch.similarity_search_with_relevance_scores("foo", k=1)
    output, score = outputs[0]
    assert output == Document(page_content="foo")
    assert score == 1.0


def test_faiss_invalid_normalize_fn() -> None:
    """Test the similarity search with normalized similarities."""
    texts = ["foo", "bar", "baz"]
    docsearch = FAISS.from_texts(
        texts, FakeEmbeddings(), normalize_score_fn=lambda _: 2.0
    )
    with pytest.raises(
        ValueError, match="Normalized similarity scores must be between 0 and 1"
    ):
        docsearch.similarity_search_with_relevance_scores("foo", k=1)


def test_missing_normalize_score_fn() -> None:
    """Test doesn't perform similarity search without a normalize score function."""
    with pytest.raises(ValueError):
        texts = ["foo", "bar", "baz"]
        faiss_instance = FAISS.from_texts(texts, FakeEmbeddings())
        faiss_instance.similarity_search_with_relevance_scores("foo", k=2)

~~~

#### 2. bash

~~~
cd /testbed; ls langchain/vectorstores langchain/embeddings; grep -rniE "distance|metric|cosine|normalize" langchain/vectorstores langchain/embeddings | grep -v "faiss.py" | head -150; grep -rn "encode(" langchain/embeddings; pip list 2>/dev/null | grep -iE "faiss|sentence|chroma|qdrant|annoy|torch|hnsw|lance|elastic|redis|pgvector|numpy|deeplake"
~~~

**Result 2**

~~~
exit code 0, 1.3s
langchain/embeddings:
__init__.py
aleph_alpha.py
base.py
cohere.py
elasticsearch.py
fake.py
google_palm.py
huggingface.py
huggingface_hub.py
jina.py
llamacpp.py
minimax.py
modelscope_hub.py
mosaicml.py
openai.py
sagemaker_endpoint.py
self_hosted.py
self_hosted_hugging_face.py
sentence_transformer.py
tensorflow_hub.py
vertexai.py

langchain/vectorstores:
__init__.py
analyticdb.py
annoy.py
atlas.py
base.py
chroma.py
deeplake.py
docarray
elastic_vector_search.py
faiss.py
lancedb.py
milvus.py
mongodb_atlas.py
myscale.py
opensearch_vector_search.py
pgvector.py
pinecone.py
qdrant.py
redis.py
sklearn.py
supabase.py
tair.py
typesense.py
utils.py
vectara.py
weaviate.py
zilliz.py
langchain/vectorstores/zilliz.py:22:                        "metric_type": "L2",
langchain/vectorstores/zilliz.py:38:                        "metric_type": "L2",
langchain/vectorstores/analyticdb.py:96:            "distancemeasure": "L2",
langchain/vectorstores/analyticdb.py:107:    distance: float
langchain/vectorstores/analyticdb.py:234:        """Run similarity search with AnalyticDB with distance.
langchain/vectorstores/analyticdb.py:297:                func.l2_distance(EmbeddingStore.embedding, embedding).label("distance"),
langchain/vectorstores/analyticdb.py:314:                result.distance if self.embedding_function is not None else None,
langchain/vectorstores/utils.py:7:from langchain.math_utils import cosine_similarity
langchain/vectorstores/utils.py:21:    similarity_to_query = cosine_similarity(query_embedding, embedding_list)[0]
langchain/vectorstores/utils.py:28:        similarity_to_selected = cosine_similarity(embedding_list, selected)
langchain/vectorstores/weaviate.py:62:def _default_score_normalizer(val: float) -> float:
langchain/vectorstores/weaviate.py:96:        ] = _default_score_normalizer,
langchain/vectorstores/weaviate.py:193:        if kwargs.get("search_distance"):
langchain/vectorstores/weaviate.py:194:            content["certainty"] = kwargs.get("search_distance")
langchain/vectorstores/weaviate.py:322:        if kwargs.get("search_distance"):
langchain/vectorstores/weaviate.py:323:            content["certainty"] = kwargs.get("search_distance")
langchain/vectorstores/weaviate.py:361:        """Return docs and relevance scores, normalized on a scale from 0 to 1.
langchain/vectorstores/weaviate.py:368:                " Weaviate constructor to normalize scores"
langchain/vectorstores/annoy.py:20:INDEX_METRICS = frozenset(["angular", "euclidean", "manhattan", "hamming", "dot"])
langchain/vectorstores/annoy.py:21:DEFAULT_METRIC = "angular"
langchain/vectorstores/annoy.py:53:        metric: str,
langchain/vectorstores/annoy.py:60:        self.metric = metric
langchain/vectorstores/annoy.py:81:            dists: List of distances of the documents in the index.
langchain/vectorstores/annoy.py:108:            embedding, k, search_k=search_k, include_distances=True
langchain/vectorstores/annoy.py:126:            docstore_index, k, search_k=search_k, include_distances=True
langchain/vectorstores/annoy.py:229:            embedding, fetch_k, search_k=-1, include_distances=False
langchain/vectorstores/annoy.py:287:        metric: str = DEFAULT_METRIC,
langchain/vectorstores/annoy.py:292:        if metric not in INDEX_METRICS:
langchain/vectorstores/annoy.py:295:                    f"Unsupported distance metric: {metric}. "
langchain/vectorstores/annoy.py:296:                    f"Expected one of {list(INDEX_METRICS)}"
langchain/vectorstores/annoy.py:303:        index = annoy.AnnoyIndex(f, metric=metric)
langchain/vectorstores/annoy.py:316:        return cls(embedding.embed_query, index, metric, docstore, index_to_id)
langchain/vectorstores/annoy.py:324:        metric: str = DEFAULT_METRIC,
langchain/vectorstores/annoy.py:335:            metric: Metric to use for indexing. Defaults to "angular".
langchain/vectorstores/annoy.py:356:            texts, embeddings, embedding, metadatas, metric, trees, n_jobs, **kwargs
langchain/vectorstores/annoy.py:365:        metric: str = DEFAULT_METRIC,
langchain/vectorstores/annoy.py:376:            metric: Metric to use for indexing. Defaults to "angular".
langchain/vectorstores/annoy.py:400:            texts, embeddings, embedding, metadatas, metric, trees, n_jobs, **kwargs
langchain/vectorstores/annoy.py:417:            "metric": self.metric,
langchain/vectorstores/annoy.py:444:        metric = config_object["ANNOY"]["metric"]
langchain/vectorstores/annoy.py:446:        index = annoy.AnnoyIndex(f, metric=metric)
langchain/vectorstores/annoy.py:450:            embeddings.embed_query, index, metric, docstore, index_to_docstore_id
langchain/vectorstores/deeplake.py:18:distance_metric_map = {
langchain/vectorstores/deeplake.py:31:    distance_metric: str = "L2",
langchain/vectorstores/deeplake.py:40:        distance_metric: distance function 'L2' for Euclidean, 'L1' for Nuclear, 'Max'
langchain/vectorstores/deeplake.py:41:            l-infinity distnace, 'cos' for cosine similarity, 'dot' for dot product
langchain/vectorstores/deeplake.py:49:    # Calculate the distance between the query_vector and all data_vectors
langchain/vectorstores/deeplake.py:50:    distances = distance_metric_map[distance_metric](query_embedding, data_vectors)
langchain/vectorstores/deeplake.py:51:    nearest_indices = np.argsort(distances)
langchain/vectorstores/deeplake.py:54:        nearest_indices[::-1][:k] if distance_metric in ["cos"] else nearest_indices[:k]
langchain/vectorstores/deeplake.py:57:    return nearest_indices.tolist(), distances[nearest_indices].tolist()
langchain/vectorstores/deeplake.py:266:        distance_metric: str = "L2",
langchain/vectorstores/deeplake.py:279:            distance_metric: `L2` for Euclidean, `L1` for Nuclear,
langchain/vectorstores/deeplake.py:280:                `max` L-infinity distance, `cos` for cosine similarity,
langchain/vectorstores/deeplake.py:293:            List of Documents selected by the specified distance metric,
langchain/vectorstor
...[584 characters omitted]...
dean, `L1` for Nuclear, `max` L-infinity
langchain/vectorstores/deeplake.py:411:                distance, `cos` for cosine similarity, 'dot' for dot product.
langchain/vectorstores/deeplake.py:417:                text with distance in float.
langchain/vectorstores/deeplake.py:424:            distance_metric=distance_metric,
langchain/vectorstores/docarray/hnsw.py:26:        dist_metric: Literal["cosine", "ip", "l2"] = "cosine",
langchain/vectorstores/docarray/hnsw.py:42:            dist_metric (str): Distance metric for DocArrayHnswSearch can be one of:
langchain/vectorstores/docarray/hnsw.py:43:                "cosine", "ip", and "l2". Defaults to "cosine".
langchain/vectorstores/docarray/hnsw.py:64:            space=dist_metric,
langchain/vectorstores/docarray/in_memory.py:24:        metric: Literal[
langchain/vectorstores/docarray/in_memory.py:25:            "cosine_sim", "euclidian_dist", "sgeuclidean_dist"
langchain/vectorstores/docarray/in_memory.py:26:        ] = "cosine_sim",
langchain/vectorstores/docarray/in_memory.py:33:            metric (str): metric for exact nearest-neighbor search.
langchain/vectorstores/docarray/in_memory.py:34:                Can be one of: "cosine_sim", "euclidean_dist" and "sqeuclidean_dist".
langchain/vectorstores/docarray/in_memory.py:35:                Defaults to "cosine_sim".
langchain/vectorstores/docarray/in_memory.py:41:        doc_cls = cls._get_doc_cls(space=metric, **kwargs)
langchain/vectorstores/docarray/in_memory.py:60:            metric (str): metric for exact nearest-neighbor search.
langchain/vectorstores/docarray/in_memory.py:61:                Can be one of: "cosine_sim", "euclidean_dist" and "sqeuclidean_dist".
langchain/vectorstores/docarray/in_memory.py:62:                Defaults to "cosine_sim".
langchain/vectorstores/docarray/base.py:132:        """Return docs and relevance scores, normalized on a scale from 0 to 1.
langchain/vectorstores/qdrant.py:309:        distance_func: str = "Cosine",
langchain/vectorstores/qdrant.py:352:            distance_func:
langchain/vectorstores/qdrant.py:353:                Distance function. One of: "Cosine" / "Euclid" / "Dot".
langchain/vectorstores/qdrant.py:354:                Default: "Cosine"
langchain/vectorstores/qdrant.py:395:        distance_func = distance_func.upper()
langchain/vectorstores/qdrant.py:416:                distance=rest.Distance[distance_func],
langchain/vectorstores/tair.py:55:        distance_type: str,
langchain/vectorstores/tair.py:67:            distance_type,
langchain/vectorstores/tair.py:161:        distance_type = tairvector.DistanceMetric.InnerProduct
langchain/vectorstores/tair.py:162:        if "distance_type" in kwargs:
langchain/vectorstores/tair.py:163:            distance_type = kwargs.pop("distance_typ")
langchain/vectorstores/tair.py:198:            distance_type,
langchain/vectorstores/elastic_vector_search.py:33:                "source": "cosineSimilarity(params.query_vector, 'vector') + 1.0",
langchain/vectorstores/opensearch_vector_search.py:239:    if space_type == "cosineSimilarity":
langchain/vectorstores/opensearch_vector_search.py:394:            space_type: "l2", "l1", "linf", "cosinesimil", "innerproduct",
langchain/vectorstores/opensearch_vector_search.py:403:            space_type: "l2Squared", "l1Norm", "cosineSimilarity"; default: "l2Squared"
langchain/vectorstores/opensearch_vector_search.py:528:            space_type: "l2", "l1", "cosinesimil", "linf", "innerproduct"; default: "l2"
langchain/vectorstores/myscale.py:40:        metric (str) : Metric to compute distance,
langchain/vectorstores/myscale.py:41:                       supported are ('l2', 'cosine', 'ip'). Defaults to 'cosine'.
langchain/vectorstores/myscale.py:74:    metric: str = "cosine"
langchain/vectorstores/myscale.py:137:            and self.config.metric
langchain/vectorstores/myscale.py:141:        assert self.config.metric in ["ip", "cosine", "l2"]
langchain/vectorstores/myscale.py:161:                        'metric_type={self.config.metric}'{index_params})
langchain/vectorstores/myscale.py:168:        self.dist_order = "ASC" if self.config.metric in ["cosine", "l2"] else "DESC"
langchain/vectorstores/myscale.py:323:            ORDER BY distance({self.config.column_map['vector']}, [{q_emb_str}])
langchain/vectorstores/pgvector.py:92:    distance: float
langchain/vectorstores/pgvector.py:95:class DistanceStrategy(str, enum.Enum):
langchain/vectorstores/pgvector.py:96:    EUCLIDEAN = EmbeddingStore.embedding.l2_distance
langchain/vectorstores/pgvector.py:97:    COSINE = EmbeddingStore.embedding.cosine_distance
langchain/vectorstores/pgvector.py:101:DEFAULT_DISTANCE_STRATEGY = DistanceStrategy.EUCLIDEAN
langchain/vectorstores/pgvector.py:114:    - `distance_strategy` is the distance strategy to use. (default: EUCLIDEAN)
langchain/vectorstores/pgvector.py:115:        - `EUCLIDEAN` is the euclidean distance.
langchain/vectorstores/pgvector.py:116:        - `COSINE` is the cosine distance.
langchain/vectorstores/pgvector.py:128:        distance_strategy: DistanceStrategy = DEFAULT_DISTANCE_STRATEGY,
langchain/vectorstores/pgvector.py:136:        self.distance_strategy = distance_strategy
langchain/vectorstores/pgvector.py:244:        """Run similarity search with PGVector with distance.
langchain/vectorstores/pgvector.py:319:                    self.distance_strategy(embedding).label("distance"),  # type: ignore
langchain/vectorstores/pgvector.py:322:                .order_by(sqlalchemy.asc("distance"))
langchain/vectorstores/pgvector.py:337:                result.distance if self.embedding_function is not None else None,
langchain/vectorstores/pgvector.py:372:        distance_strategy: DistanceStrategy = DistanceStrategy.COSINE,
langchain/vectorstores/pgvector.py:390:            distance_strategy=distance_strategy,
langchain/vectorstores/pgvector.py:420:        distance_strategy: DistanceStrategy = DEFAULT_DISTANCE_STRATEGY,
langchain/vectorstores/pgvector.py:442:            distance_strategy=distance_strategy,
langchain/vectorstores/typesense.py:169:            score = hit["vector_distance"]
langchain/vectorstores/milvus.py:50:        IF USING L2/IP metric IT IS HIGHLY SUGGESTED TO NORMALIZE YOUR DATA.
langchain/vectorstores/milvus.py:104:            "IVF_FLAT": {"metric_type": "L2", "params": {"nprobe": 10}},
langchain/vectorstores/milvus.py:105:            "IVF_SQ8": {"metric_type": "L2", "params": {"nprobe": 10}},
langchain/vectorstores/milvus.py:106:            "IVF_PQ": {"metric_type": "L2", "params": {"nprobe": 10}},
langchain/vectorstores/milvus.py:107:            "HNSW": {"metric_type": "L2", "params": {"ef": 10}},
langchain/vectorstores/milvus.py:108:            "RHNSW_FLAT": {"metric_type": "L2", "params": {"ef": 10}},
langchain/vectorstores/milvus.py:109:            "RHNSW_SQ": {"metric_type": "L2", "params": {"ef": 10}},
langchain/vectorstores/milvus.py:110:            "RHNSW_PQ": {"metric_type": "L2", "params": {"ef": 10}},
langchain/vectorstores/milvus.py:111:            "IVF_HNSW": {"metric_type": "L2", "params": {"nprobe": 10, "ef": 10}},
langchain/vectorstores/milvus.py:112:            "ANNOY": {"metric_type": "L2", "params": {"search_k": 10}},
langchain/vectorstores/milvus.py:113:            "AUTOINDEX": {"metric_type": "L2", "params": {}},
langchain/vectorstores/milvus.py:307:                        "metric_type": "L2",
langchain/vectorstores/milvus.py:323:                        "metric_type": "L2",
langchain/vectorstores/milvus.py:351:                metric_type: str = index["index_param"]["metric_type"]
langchain/vectorstores/milvus.py:353:                self.search_params["metric_type"] = metric_type
langchain/vectorstores/chroma.py:36:            results["distances"][0],
langchain/vectorstores/chroma.py:212:        """Run similarity search with Chroma with distance.
langchain/vectorstores/chroma.py:221:                text with distance in float.
langchain/vectorstores/chroma.py:264:            include=["metadatas", "documents", "distances", "embeddings"],
langchain/vectorstores/sklearn.py:146:        metric: str = "cosine",
langchain/vectorstores/sklearn.py:154:        self._neighbors = sklearn_neighbors.NearestNeighbors(metric=metric, **kwargs)
langchain/vectorstores/redis.py:42:# distance mmetrics
langchain/vectorstores/redis.py:43:REDIS_DISTANCE_METRICS = Literal["COSINE", "IP", "L2"]
langchain/vectorstores/redis.py:150:        self, dim: int = 1536, distance_metric: REDIS_DISTANCE_METRICS = "COSINE"
langchain/vectorstores/redis.py:173:                        "DISTANCE_METRIC": distance_metric,
langchain/vectorstores/redis.py:265:            Because the similarity calculation algorithm is based on cosine similarity,
langchain/vectorstores/redis.py:348:        """Return docs and relevance scores, normalized on a scale from 0 to 1.
langchain/embeddings/huggingface.py:73:        embeddings = self.client.encode(texts, **self.encode_kwargs)
langchain/embeddings/huggingface.py:86:        embedding = self.client.encode(text, **self.encode_kwargs)
langchain/embeddings/huggingface.py:148:        embeddings = self.client.encode(instruction_pairs)
langchain/embeddings/huggingface.py:161:        embedding = self.client.encode([instruction_pair])[0]
langchain/embeddings/sagemaker_endpoint.py:87:                    return input_str.encode('utf-8')
langchain/embeddings/openai.py:221:            token = encoding.encode(
langchain/embeddings/self_hosted_hugging_face.py:24:    return client.encode(*args, **kwargs)
chromadb                      0.3.23
deeplake                      3.5.0
elastic-transport             8.4.0
elasticsearch                 8.7.0
hnswlib                       0.7.0
numpy                         1.24.3
pgvector                      0.1.7
redis                         4.5.5
sentence-transformers         2.2.2
sentencepiece                 0.1.99
torch                         1.13.1
torchvision                   0.14.1
types-redis                   4.5.5.2

~~~

**Solver note**

~~~
HuggingFaceEmbeddings already accepts encode_kwargs, but HuggingFaceInstructEmbeddings doesn't. Next I'll check that change's history, the other embedding classes, and whether the packages and models are available for tests.


~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -S"encode_kwargs" -- langchain tests docs; git show --stat --format=%B $(git log --format=%h -S"encode_kwargs" -- langchain | tail -1); cat langchain/embeddings/self_hosted_hugging_face.py langchain/embeddings/self_hosted.py langchain/embeddings/sentence_transformer.py langchain/embeddings/modelscope_hub.py
~~~

**Result 3**

~~~
exit code 0, 1.6s
5db6b796 Dev2049/hf emb encode kwargs (#3925)
Dev2049/hf emb encode kwargs (#3925)

Thanks @amogkam for the addition! Refactored slightly

---------

Co-authored-by: [author removed]

 langchain/embeddings/huggingface.py                    | 10 ++++++----
 tests/integration_tests/embeddings/test_huggingface.py |  5 +----
 2 files changed, 7 insertions(+), 8 deletions(-)
"""Wrapper around HuggingFace embedding models for self-hosted remote hardware."""
import importlib
import logging
from typing import Any, Callable, List, Optional

from langchain.embeddings.self_hosted import SelfHostedEmbeddings

DEFAULT_MODEL_NAME = "sentence-transformers/all-mpnet-base-v2"
DEFAULT_INSTRUCT_MODEL = "hkunlp/instructor-large"
DEFAULT_EMBED_INSTRUCTION = "Represent the document for retrieval: "
DEFAULT_QUERY_INSTRUCTION = (
    "Represent the question for retrieving supporting documents: "
)

logger = logging.getLogger(__name__)


def _embed_documents(client: Any, *args: Any, **kwargs: Any) -> List[List[float]]:
    """Inference function to send to the remote hardware.

    Accepts a sentence_transformer model_id and
    returns a list of embeddings for each document in the batch.
    """
    return client.encode(*args, **kwargs)


def load_embedding_model(model_id: str, instruct: bool = False, device: int = 0) -> Any:
    """Load the embedding model."""
    if not instruct:
        import sentence_transformers

        client = sentence_transformers.SentenceTransformer(model_id)
    else:
        from InstructorEmbedding import INSTRUCTOR

        client = INSTRUCTOR(model_id)

    if importlib.util.find_spec("torch") is not None:
        import torch

        cuda_device_count = torch.cuda.device_count()
        if device < -1 or (device >= cuda_device_count):
            raise ValueError(
                f"Got device=={device}, "
                f"device is required to be within [-1, {cuda_device_count})"
            )
        if device < 0 and cuda_device_count > 0:
            logger.warning(
                "Device has %d GPUs available. "
                "Provide device={deviceId} to `from_model_id` to use available"
                "GPUs for execution. deviceId is -1 for CPU and "
                "can be a positive integer associated with CUDA device id.",
                cuda_device_count,
            )

        client = client.to(device)
    return client


class SelfHostedHuggingFaceEmbeddings(SelfHostedEmbeddings):
    """Runs sentence_transformers embedding models on self-hosted remote hardware.

    Supported hardware includes auto-launched instances on AWS, GCP, Azure,
    and Lambda, as well as servers specified
    by IP address and SSH credentials (such as on-prem, or another cloud
    like Paperspace, Coreweave, etc.).

    To use, you should have the ``runhouse`` python package installed.

    Example:
        .. code-block:: python

            from langchain.embeddings import SelfHostedHuggingFaceEmbeddings
            import runhouse as rh
            model_name = "sentence-transformers/all-mpnet-base-v2"
            gpu = rh.cluster(name="rh-a10x", instance_type="A100:1")
            hf = SelfHostedHuggingFaceEmbeddings(model_name=model_name, hardware=gpu)
    """

    client: Any  #: :meta private:
    model_id: str = DEFAULT_MODEL_NAME
    """Model name to use."""
    model_reqs: List[str] = ["./", "sentence_transformers", "torch"]
    """Requirements to install on hardware to inference the model."""
    hardware: Any
    """Remote hardware to send the inference function to."""
    model_load_fn: Callable = load_embedding_model
    """Function to load the model remotely on the server."""
    load_fn_kwargs: Optional[dict] = None
    """Key word arguments to pass to the model load function."""
    inference_fn: Callable = _embed_documents
    """Inference function to extract the embeddings."""

    def __init__(self, **kwargs: Any):
        """Initialize the remote inference function."""
        load_fn_kwargs = kwargs.pop("load_fn_kwargs", {})
        load_fn_kwargs["model_id"] = load_fn_kwargs.get("model_id", DEFAULT_MODEL_NAME)
        load_fn_kwargs["instruct"] = load_fn_kwargs.get("instruct", False)
        load_fn_kwargs["device"] = load_fn_kwargs.get("device", 0)
        super().__init__(load_fn_kwargs=load_fn_kwargs, **kwargs)


class SelfHostedHuggingFaceInstructEmbeddings(SelfHostedHuggingFaceEmbeddings):
    """Runs InstructorEmbedding embedding models on self-hosted remote hardware.

    Supported hardware includes auto-launched instances on AWS, GCP, Azure,
    and Lambda, as well as servers specified
    by IP address and SSH credentials (such as on-prem, or another
    cloud like Paperspace, Coreweave, etc.).

    To use, you should have the ``runhouse`` python package installed.

    Example:
        .. code-block:: python

            from langchain.embeddings import SelfHostedHuggingFaceInstructEmbeddings
            import runhouse as rh
            model_name = "hkunlp/instructor-large"
            gpu = rh.cluster(name='rh-a10x', instance_type='A100:1')
            hf = SelfHostedHuggingFaceInstructEmbeddings(
                model_name=model_name, hardware=gpu)
    """

    model_id: str = DEFAULT_INSTRUCT_MODEL
    """Model name to use."""
    embed_instruction: str = DEFAULT_EMBED_INSTRUCTION
    """Instruction to use for embedding documents."""
    query_instruction: str = DEFAULT_QUERY_INSTRUCTION
    """Instruction to use for embedding query."""
    model_reqs: List[str] = ["./", "InstructorEmbedding", "torch"]
    """Requirements to install on hardware to inference the model."""

    def __init__(self, **kwargs: Any):
        """Initialize the remote inference function."""
        load_fn_kwargs = kwargs.pop("load_fn_kwargs", {})
        load_fn_kwargs["model_id"] = load_fn_kwargs.get(
            "model_id", DEFAULT_INSTRUCT_MODEL
        )
        load_fn_kwargs["instruct"] = load_fn_kwargs.get("instruct", True)
        load_fn_kwargs["device"] = load_fn_kwargs.get("device", 0)
        super().__init__(load_fn_kwargs=load_fn_kwargs, **kwargs)

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Compute doc embeddings using a HuggingFace instruct model.

        Args:
            texts: The list of texts to embed.

        Returns:
            List of embeddings, one for each text.
        """
        instruction_pairs = []
        for text in texts:
            instruction_pairs.append([self.embed_instruction, text])
        embeddings = self.client(self.pipeline_ref, instruction_pairs)
        return embeddings.tolist()

    def embed_query(self, text: str) -> List[float]:
        """Compute query embeddings using a HuggingFace instruct model.

        Args:
            text: The text to embed.

        Returns:
            Embeddings for the text.
        """
        instruction_pair = [self.query_instruction, text]
        embedding = self.client(self.pipeline_ref, [instruction_pair])[0]
        return embedding.tolist()
"""Running custom embedding models on self-hosted remote hardware."""
from typing import Any, Callable, List

from pydantic import Extra

from langchain.embeddings.base import Embeddings
from langchain.llms import SelfHostedPipeline


def _embed_documents(pipeline: Any, *args: Any, **kwargs: Any) -> List[List[float]]:
    """Inference function to send to the remote hardware.

    Accepts a sentence_transformer model_id and
    returns a list of embeddings for each document in the batch.
    """
    return pipeline(*args, **kwargs)


class SelfHostedEmbeddings(SelfHostedPipeline, Embeddings):
    """Runs custom embedding models on self-hosted remote hardware.

    Supported hardware includes auto-launched instances on AWS, GCP, Azure,
    and Lambda, as well as servers specified
    by IP address and SSH credentials (such as on-prem, or another
    cloud like Paperspace, Coreweave, etc.).

    To use, you should have the ``runhouse`` python package installed.

    Example using a model load function:
        .. code-block:: python

            from langchain.embeddings import SelfHostedEmbeddings
            from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
            import runhouse as rh

            gpu = rh.cluster(name="rh-a10x", instance_type="A100:1")
            def get_pipeline():
                model_id = "facebook/bart-large"
                tokenizer = AutoTokenizer.from_pretrained(model_id)
                model = AutoModelForCausalLM.from_pretrained(model_id)
                return pipeline("feature-extraction", model=model, tokenizer=tokenizer)
            embeddings = SelfHostedEmbeddings(
                model_load_fn=get_pipeline,
                hardware=gpu
                model_reqs=["./", "torch", "transformers"],
            )
    Example passing in a pipeline path:
        .. code-block:: python

            from langchain.embeddings import SelfHostedHFEmbeddings
            import runhouse as rh
            from transformers import pipeline

            gpu = rh.cluster(name="rh-a10x", instance_type="A100:1")
            pipeline = pipeline(model="bert-base-uncased", task="feature-extraction")
            rh.blob(pickle.dumps(pipeline),
                path="models/pipeline.pkl").save().to(gpu, path="models")
            embeddings = SelfHostedHFEmbeddings.from_pipeline(
                pipeline="models/pipeline.pkl",
                hardware=gpu,
                model_reqs=["./", "torch", "transformers"],
            )
    """

    inference_fn: Callable = _embed_documents
    """Inference function to extract the embeddings on the remote hardware."""
    inference_kwargs: Any = None
    """Any kwargs to pass to the model's inference function."""

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.forbid

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Compute doc embeddings using a HuggingFace transformer model.

        Args:
            texts: The list of texts to embed.s

        Returns:
            List of embeddings, one for each text.
        """
        texts = list(map(lambda x: x.replace("\n", " "), texts))
        embeddings = self.client(self.pipeline_ref, texts)
        if not isinstance(embeddings, list):
            return embeddings.tolist()
        return embeddings

    def embed_query(self, text: str) -> List[float]:
        """Compute query embeddings using a HuggingFace transformer model.

        Args:
            text: The text to embed.

        Returns:
            Embeddings for the text.
        """
        text = text.replace("\n", " ")
        embeddings = self.client(self.pipeline_ref, text)
        if not isinstance(embeddings, list):
            return embeddings.tolist()
        return embeddings
"""Wrapper around sentence transformer embedding models."""
from langchain.embeddings.huggingface import HuggingFaceEmbeddings

SentenceTransformerEmbeddings = HuggingFaceEmbeddings
"""Wrapper around ModelScopeHub embedding models."""
from typing import Any, List

from pydantic import BaseModel, Extra

from langchain.embeddings.base import Embeddings


class ModelScopeEmbeddings(BaseModel, Embeddings):
    """Wrapper around modelscope_hub embedding models.

    To use, you should have the ``modelscope`` python package installed.

    Example:
        .. code-block:: python

            from langchain.embeddings import ModelScopeEmbeddings
            model_id = "damo/nlp_corom_sentence-embedding_english-base"
            embed = ModelScopeEmbeddings(model_id=model_id)
    """

    embed: Any
    model_id: str = "damo/nlp_corom_sentence-embedding_english-base"
    """Model name to use."""

    def __init__(self, **kwargs: Any):
        """Initialize the modelscope"""
        super().__init__(**kwargs)
        try:
            from modelscope.pipelines import pipeline
            from modelscope.utils.constant import Tasks

            self.embed = pipeline(Tasks.sentence_embedding, model=self.model_id)

        except ImportError as e:
            raise ImportError(
                "Could not import some python packages."
                "Please install it with `pip install modelscope`."
            ) from e

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.forbid

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Compute doc embeddings using a modelscope embedding model.

        Args:
            texts: The list of texts to embed.

        Returns:
            List of embeddings, one for each text.
        """
        texts = list(map(lambda x: x.replace("\n", " "), texts))
        inputs = {"source_sentence": texts}
        embeddings = self.embed(input=inputs)["text_embedding"]
        return embeddings.tolist()

    def embed_query(self, text: str) -> List[float]:
        """Compute query embeddings using a modelscope embedding model.

        Args:
            text: The text to embed.

        Returns:
            Embeddings for the text.
        """
        text = text.replace("\n", " ")
        inputs = {"source_sentence": [text]}
        embedding = self.embed(input=inputs)["text_embedding"][0]
        return embedding.tolist()

~~~

#### 4. bash

~~~
cd /testbed; grep -n "Index\|def \|kwargs" langchain/vectorstores/faiss.py; sed -n 60,130p langchain/vectorstores/chroma.py; grep -rln "InstructEmbeddings\|encode_kwargs" docs langchain tests; python -c "import langchain;print(langchain.__file__)"; python -c "import InstructorEmbedding"; python -c "import faiss"; ls ~/.cache/torch ~/.cache/huggingface 2>&1; python -c "
import inspect,sentence_transformers as s;print(inspect.signature(s.SentenceTransformer.encode))"
~~~

#### 5. bash

~~~
cd /testbed; cat tests/integration_tests/embeddings/test_self_hosted.py; ls tests/unit_tests/*/ | grep -i embed; cat docs/modules/models/text_embedding/examples/instruct_embeddings.ipynb
~~~

**Result 4**

~~~
exit code 0, 28.9s
21:def dependable_faiss_import(no_avx2: Optional[bool] = None) -> Any:
48:def _default_relevance_score_fn(score: float) -> float:
75:    def __init__(
94:    def __add(
100:        **kwargs: Any,
128:    def add_texts(
133:        **kwargs: Any,
152:        return self.__add(texts, embeddings, metadatas=metadatas, ids=ids, **kwargs)
154:    def add_embeddings(
159:        **kwargs: Any,
180:        return self.__add(texts, embeddings, metadatas=metadatas, ids=ids, **kwargs)
182:    def similarity_search_with_score_by_vector(
211:    def similarity_search_with_score(
227:    def similarity_search_by_vector(
228:        self, embedding: List[float], k: int = 4, **kwargs: Any
242:    def similarity_search(
243:        self, query: str, k: int = 4, **kwargs: Any
257:    def max_marginal_relevance_search_by_vector(
263:        **kwargs: Any,
303:    def max_marginal_relevance_search(
309:        **kwargs: Any,
333:    def merge_from(self, target: FAISS) -> None:
349:        # Merge two IndexFlatL2
366:    def __from(
374:        **kwargs: Any,
377:        index = faiss.IndexFlatL2(len(embeddings[0]))
396:            **kwargs,
400:    def from_texts(
406:        **kwargs: Any,
432:            **kwargs,
436:    def from_embeddings(
442:        **kwargs: Any,
471:            **kwargs,
474:    def save_local(self, folder_path: str, index_name: str = "index") -> None:
496:    def load_local(
519:    def _similarity_search_with_relevance_scores(
523:        **kwargs: Any,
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
docs/use_cases/code/code-analysis-deeplake.ipynb
docs/modules/models/text_embedding/examples/instruct_embeddings.ipynb
docs/modules/models/text_embedding/examples/self-hosted.ipynb
docs/modules/indexes/document_loaders/examples/sitemap.ipynb
langchain/embeddings/huggingface.py
langchain/embeddings/__init__.py
langchain/embeddings/self_hosted_hugging_face.py
tests/integration_tests/embeddings/test_huggingface.py
tests/integration_tests/embeddings/test_self_hosted.py
/testbed/langchain/__init__.py
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'faiss'
/usr/bin/ls: cannot access '/root/.cache/torch': No such file or directory
/root/.cache/huggingface:
hub
(self, sentences: Union[str, List[str]], batch_size: int = 32, show_progress_bar: bool = None, output_value: str = 'sentence_embedding', convert_to_numpy: bool = True, convert_to_tensor: bool = False, device: str = None, normalize_embeddings: bool = False) -> Union[List[torch.Tensor], numpy.ndarray, torch.Tensor]

~~~

**Result 5**

~~~
exit code 0, 0.2s
"""Test self-hosted embeddings."""
from typing import Any

from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline

from langchain.embeddings import (
    SelfHostedEmbeddings,
    SelfHostedHuggingFaceEmbeddings,
    SelfHostedHuggingFaceInstructEmbeddings,
)


def get_remote_instance() -> Any:
    """Get remote instance for testing."""
    import runhouse as rh

    gpu = rh.cluster(name="rh-a10x", instance_type="A100:1", use_spot=False)
    gpu.install_packages(["pip:./"])
    return gpu


def test_self_hosted_huggingface_embedding_documents() -> None:
    """Test self-hosted huggingface embeddings."""
    documents = ["foo bar"]
    gpu = get_remote_instance()
    embedding = SelfHostedHuggingFaceEmbeddings(hardware=gpu)
    output = embedding.embed_documents(documents)
    assert len(output) == 1
    assert len(output[0]) == 768


def test_self_hosted_huggingface_embedding_query() -> None:
    """Test self-hosted huggingface embeddings."""
    document = "foo bar"
    gpu = get_remote_instance()
    embedding = SelfHostedHuggingFaceEmbeddings(hardware=gpu)
    output = embedding.embed_query(document)
    assert len(output) == 768


def test_self_hosted_huggingface_instructor_embedding_documents() -> None:
    """Test self-hosted huggingface instruct embeddings."""
    documents = ["foo bar"]
    gpu = get_remote_instance()
    embedding = SelfHostedHuggingFaceInstructEmbeddings(hardware=gpu)
    output = embedding.embed_documents(documents)
    assert len(output) == 1
    assert len(output[0]) == 768


def test_self_hosted_huggingface_instructor_embedding_query() -> None:
    """Test self-hosted huggingface instruct embeddings."""
    query = "foo bar"
    gpu = get_remote_instance()
    embedding = SelfHostedHuggingFaceInstructEmbeddings(hardware=gpu)
    output = embedding.embed_query(query)
    assert len(output) == 768


def get_pipeline() -> Any:
    """Get pipeline for testing."""
    model_id = "facebook/bart-base"
    tokenizer = AutoTokenizer.from_pretrained(model_id)
    model = AutoModelForCausalLM.from_pretrained(model_id)
    return pipeline("feature-extraction", model=model, tokenizer=tokenizer)


def inference_fn(pipeline: Any, prompt: str) -> Any:
    """Inference function for testing."""
    # Return last hidden state of the model
    if isinstance(prompt, list):
        return [emb[0][-1] for emb in pipeline(prompt)]
    return pipeline(prompt)[0][-1]


def test_self_hosted_embedding_documents() -> None:
    """Test self-hosted huggingface instruct embeddings."""
    documents = ["foo bar"] * 2
    gpu = get_remote_instance()
    embedding = SelfHostedEmbeddings(
        model_load_fn=get_pipeline, hardware=gpu, inference_fn=inference_fn
    )
    output = embedding.embed_documents(documents)
    assert len(output) == 2
    assert len(output[0]) == 50265


def test_self_hosted_embedding_query() -> None:
    """Test self-hosted custom embeddings."""
    query = "foo bar"
    gpu = get_remote_instance()
    embedding = SelfHostedEmbeddings(
        model_load_fn=get_pipeline, hardware=gpu, inference_fn=inference_fn
    )
    output = embedding.embed_query(query)
    assert len(output) == 50265
{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "59428e05",
   "metadata": {},
   "source": [
    "# InstructEmbeddings\n",
    "Let's load the HuggingFace instruct Embeddings class."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 8,
   "id": "92c5b61e",
   "metadata": {},
   "outputs": [],
   "source": [
    "from langchain.embeddings import HuggingFaceInstructEmbeddings"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 9,
   "id": "062547b9",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "load INSTRUCTOR_Transformer\n",
      "max_seq_length  512\n"
     ]
    }
   ],
   "source": [
    "embeddings = HuggingFaceInstructEmbeddings(\n",
    "    query_instruction=\"Represent the query for retrieval: \"\n",
    ")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 10,
   "id": "e1dcc4bd",
   "metadata": {},
   "outputs": [],
   "source": [
    "text = \"This is a test document.\""
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 11,
   "id": "90f0db94",
   "metadata": {},
   "outputs": [],
   "source": [
    "query_result = embeddings.embed_query(text)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "aaad49f8",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.9.1"
  },
  "vscode": {
   "interpreter": {
    "hash": "7377c2ccc78bc62c2683122d48c8cd1fb85a53850a1b1fc29736ed39852c9885"
   }
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}

~~~

#### 6. bash

~~~
cd /testbed; find ~/.cache/huggingface -maxdepth 4; env | grep -iE "^HF|TRANSFORMERS"; python -c "
import InstructorEmbedding,inspect;print(InstructorEmbedding.__file__);print(inspect.signature(InstructorEmbedding.INSTRUCTOR.encode));print(inspect.getsource(InstructorEmbedding.INSTRUCTOR.encode))"; grep -rn "inference_kwargs" langchain tests docs; sed -n 60,230p langchain/llms/self_hosted.py; pip list 2>/dev/null | grep -i runhouse; timeout 100 python -m pytest -q tests/integration_tests/embeddings/test_huggingface.py 2>&1 | tail -15
~~~

**Result 6**

~~~
exit code 0, 14.5s
/root/.cache/huggingface
/root/.cache/huggingface/hub
/root/.cache/huggingface/hub/version.txt
/usr/local/lib/python3.8/site-packages/InstructorEmbedding/__init__.py
(self, sentences, batch_size: int = 32, show_progress_bar: bool = None, output_value: str = 'sentence_embedding', convert_to_numpy: bool = True, convert_to_tensor: bool = False, device: str = None, normalize_embeddings: bool = False)
    def encode(self, sentences,
               batch_size: int = 32,
               show_progress_bar: bool = None,
               output_value: str = 'sentence_embedding',
               convert_to_numpy: bool = True,
               convert_to_tensor: bool = False,
               device: str = None,
               normalize_embeddings: bool = False):
        """
        Computes sentence embeddings

        :param sentences: the sentences to embed
        :param batch_size: the batch size used for the computation
        :param show_progress_bar: Output a progress bar when encode sentences
        :param output_value:  Default sentence_embedding, to get sentence embeddings. Can be set to token_embeddings to get wordpiece token embeddings. Set to None, to get all output values
        :param convert_to_numpy: If true, the output is a list of numpy vectors. Else, it is a list of pytorch tensors.
        :param convert_to_tensor: If true, you get one large tensor as return. Overwrites any setting from convert_to_numpy
        :param device: Which torch.device to use for the computation
        :param normalize_embeddings: If set to true, returned vectors will have length 1. In that case, the faster dot-product (util.dot_score) instead of cosine similarity can be used.

        :return:
           By default, a list of tensors is returned. If convert_to_tensor, a stacked tensor is returned. If convert_to_numpy, a numpy matrix is returned.
        """
        self.eval()
        if show_progress_bar is None:
            show_progress_bar = False

        if convert_to_tensor:
            convert_to_numpy = False

        if output_value != 'sentence_embedding':
            convert_to_tensor = False
            convert_to_numpy = False

        input_was_string = False
        if isinstance(sentences, str) or not hasattr(sentences, '__len__'): #Cast an individual sentence to a list with length 1
            sentences = [sentences]
            input_was_string = True

        if device is None:
            device = self._target_device

        self.to(device)

        all_embeddings = []
        if isinstance(sentences[0],list):
            lengths = []
            for sen in sentences:
                lengths.append(-self._text_length(sen[1]))
            length_sorted_idx = np.argsort(lengths)
        else:
            length_sorted_idx = np.argsort([-self._text_length(sen) for sen in sentences])
        sentences_sorted = [sentences[idx] for idx in length_sorted_idx]

        for start_index in trange(0, len(sentences), batch_size, desc="Batches", disable=not show_progress_bar):
            sentences_batch = sentences_sorted[start_index:start_index+batch_size]
            features = self.tokenize(sentences_batch)
            features = batch_to_device(features, device)

            with torch.no_grad():
                out_features = self.forward(features)

                if output_value == 'token_embeddings':
                    embeddings = []
                    for token_emb, attention in zip(out_features[output_value], out_features['attention_mask']):
                        last_mask_id = len(attention)-1
                        while last_mask_id > 0 and attention[last_mask_id].item() == 0:
                            last_mask_id -= 1

                        embeddings.append(token_emb[0:last_mask_id+1])
                elif output_value is None:  #Return all outputs
                    embeddings = []
                    for sent_idx in range(len(out_features['sentence_embedding'])):
                        row =  {name: out_features[name][sent_idx] for name in out_features}
                        embeddings.append(row)
                else:   #Sentence embeddings
                    embeddings = out_features[output_value]
                    embeddings = embeddings.detach()
                    if normalize_embeddings:
                        embeddings = torch.nn.functional.normalize(embeddings, p=2, dim=1)

                    # fixes for #522 and #487 to avoid oom problems on gpu with large datasets
                    if convert_to_numpy:
                        embeddings = embeddings.cpu()

                all_embeddings.extend(embeddings)

        all_embeddings = [all_embeddings[idx] for idx in np.argsort(length_sorted_idx)]

        if convert_to_tensor:
            all_embeddings = torch.stack(all_embeddings)
        elif convert_to_numpy:
            all_embeddings = np.asarray([emb.numpy() for emb in all_embeddings])

        if input_was_string:
            all_embeddings = all_embeddings[0]

        return all_embeddings

langchain/embeddings/self_hosted.py:67:    inference_kwargs: Any = None
/usr/bin/grep: langchain/embeddings/__pycache__/self_hosted.cpython-38.pyc: binary file matches
        pipeline.device = torch.device(device)
        pipeline.model = pipeline.model.to(pipeline.device)
    return pipeline


class SelfHostedPipeline(LLM):
    """Run model inference on self-hosted remote hardware.

    Supported hardware includes auto-launched instances on AWS, GCP, Azure,
    and Lambda, as well as servers specified
    by IP address and SSH credentials (such as on-prem, or another
    cloud like Paperspace, Coreweave, etc.).

    To use, you should have the ``runhouse`` python package installed.

    Example for custom pipeline and inference functions:
        .. code-block:: python

            from langchain.llms import SelfHostedPipeline
            from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
            import runhouse as rh

            def load_pipeline():
                tokenizer = AutoTokenizer.from_pretrained("gpt2")
                model = AutoModelForCausalLM.from_pretrained("gpt2")
                return pipeline(
                    "text-generation", model=model, tokenizer=tokenizer,
                    max_new_tokens=10
                )
            def inference_fn(pipeline, prompt, stop = None):
                return pipeline(prompt)[0]["generated_text"]

            gpu = rh.cluster(name="rh-a10x", instance_type="A100:1")
            llm = SelfHostedPipeline(
                model_load_fn=load_pipeline,
                hardware=gpu,
                model_reqs=model_reqs, inference_fn=inference_fn
            )
    Example for <2GB model (can be serialized and sent directly to the server):
        .. code-block:: python

            from langchain.llms import SelfHostedPipeline
            import runhouse as rh
            gpu = rh.cluster(name="rh-a10x", instance_type="A100:1")
            my_model = ...
            llm = SelfHostedPipeline.from_pipeline(
                pipeline=my_model,
                hardware=gpu,
                model_reqs=["./", "torch", "transformers"],
            )
    Example passing model path for larger models:
        .. code-block:: python

            from langchain.llms import SelfHostedPipeline
            import runhouse as rh
            import pickle
            from transformers import pipeline

            generator = pipeline(model="gpt2")
            rh.blob(pickle.dumps(generator), path="models/pipeline.pkl"
                ).save().to(gpu, path="models")
            llm = SelfHostedPipeline.from_pipeline(
                pipeline="models/pipeline.pkl",
                hardware=gpu,
                model_reqs=["./", "torch", "transformers"],
            )
    """

    pipeline_ref: Any  #: :meta private:
    client: Any  #: :meta private:
    inference_fn: Callable = _generate_text  #: :meta private:
    """Inference function to send to the remote hardware."""
    hardware: Any
    """Remote hardware to send the inference function to."""
    model_load_fn: Callable
    """Function to load the model remotely on the server."""
    load_fn_kwargs: Optional[dict] = None
    """Key word arguments to pass to the model load function."""
    model_reqs: List[str] = ["./", "torch"]
    """Requirements to install on hardware to inference the model."""

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.forbid

    def __init__(self, **kwargs: Any):
        """Init the pipeline with an auxiliary function.

        The load function must be in global scope to be imported
        and run on the server, i.e. in a module and not a REPL or closure.
        Then, initialize the remote inference function.
        """
        super().__init__(**kwargs)
        try:
            import runhouse as rh

        except ImportError:
            raise ImportError(
                "Could not import runhouse python package. "
                "Please install it with `pip install runhouse`."
            )

        remote_load_fn = rh.function(fn=self.model_load_fn).to(
            self.hardware, reqs=self.model_reqs
        )
        _load_fn_kwargs = self.load_fn_kwargs or {}
        self.pipeline_ref = remote_load_fn.remote(**_load_fn_kwargs)

        self.client = rh.function(fn=self.inference_fn).to(
            self.hardware, reqs=self.model_reqs
        )

    @classmethod
    def from_pipeline(
        cls,
        pipeline: Any,
        hardware: Any,
        model_reqs: Optional[List[str]] = None,
        device: int = 0,
        **kwargs: Any,
    ) -> LLM:
        """Init the SelfHostedPipeline from a pipeline object or string."""
        if not isinstance(pipeline, str):
            logger.warning(
                "Serializing pipeline to send to remote hardware. "
                "Note, it can be quite slow"
                "to serialize and send large models with each execution. "
                "Consider sending the pipeline"
                "to the cluster and passing the path to the pipeline instead."
            )

        load_fn_kwargs = {"pipeline": pipeline, "device": device}
        return cls(
            load_fn_kwargs=load_fn_kwargs,
            model_load_fn=_send_pipeline_to_device,
            hardware=hardware,
            model_reqs=["transformers", "torch"] + (model_reqs or []),
            **kwargs,
        )

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        """Get the identifying parameters."""
        return {
            **{"hardware": self.hardware},
        }

    @property
    def _llm_type(self) -> str:
        return "self_hosted_llm"

    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
    ) -> str:
        return self.client(pipeline=self.pipeline_ref, prompt=prompt, stop=stop)
langchain/vectorstores/analyticdb.py:20
  /testbed/langchain/vectorstores/analyticdb.py:20: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()  # type: Any

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 5 durations ==============================
3.77s call     tests/integration_tests/embeddings/test_huggingface.py::test_huggingface_embedding_documents

(4 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/integration_tests/embeddings/test_huggingface.py::test_huggingface_embedding_documents
FAILED tests/integration_tests/embeddings/test_huggingface.py::test_huggingface_embedding_query
FAILED tests/integration_tests/embeddings/test_huggingface.py::test_huggingface_instructor_embedding_documents
FAILED tests/integration_tests/embeddings/test_huggingface.py::test_huggingface_instructor_embedding_query
4 failed, 1 warning in 6.51s

~~~

**Solver note**

~~~
HuggingFaceInstructEmbeddings can't pass kwargs to encode, and the self-hosted classes declare inference_kwargs but never use it. Since no models can be downloaded here, I'm adding integration tests in the project's style plus unit tests with stubbed clients.


~~~

#### 7. edit

~~~
{
 "path": "tests/integration_tests/embeddings/test_huggingface.py",
 "old": "    query = \"foo bar\"\n    embedding = HuggingFaceInstructEmbeddings()\n    output = embedding.embed_query(query)\n    assert len(output) == 768\n",
 "new": "    query = \"foo bar\"\n    embedding = HuggingFaceInstructEmbeddings()\n    output = embedding.embed_query(query)\n    assert len(output) == 768\n\n\ndef test_huggingface_embedding_normalize() -> None:\n    \"\"\"Test huggingface embeddings with normalized output.\"\"\"\n    embedding = HuggingFaceEmbeddings(encode_kwargs={\"normalize_embeddings\": True})\n    output = embedding.embed_query(\"foo bar\")\n    assert len(output) == 768\n    assert np.isclose(np.linalg.norm(output), 1.0, atol=1e-5)\n\n\ndef test_huggingface_instructor_embedding_normalize() -> None:\n    \"\"\"Test huggingface instruct embeddings with normalized output.\"\"\"\n    embedding = HuggingFaceInstructEmbeddings(\n        encode_kwargs={\"normalize_embeddings\": True}\n    )\n    output = embedding.embed_query(\"foo bar\")\n    assert len(output) == 768\n    assert np.isclose(np.linalg.norm(output), 1.0, atol=1e-5)\n"
}
~~~

**Result 7**

~~~
Edited tests/integration_tests/embeddings/test_huggingface.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/integration_tests/embeddings/test_huggingface.py",
 "old": "\"\"\"Test huggingface embeddings.\"\"\"\n\nfrom langchain",
 "new": "\"\"\"Test huggingface embeddings.\"\"\"\nimport numpy as np\n\nfrom langchain"
}
~~~

#### 9. create

~~~
{
 "path": "tests/unit_tests/embeddings/__init__.py",
 "content": ""
}
~~~

**Result 8**

~~~
Edited tests/integration_tests/embeddings/test_huggingface.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
Created tests/unit_tests/embeddings/__init__.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "tests/unit_tests/embeddings/test_huggingface.py",
 "content": "\"\"\"Test passing encode arguments to huggingface embeddings, with stubbed models.\"\"\"\nimport sys\nfrom types import ModuleType\nfrom typing import Any, Callable, Dict, List, Type\n\nimport numpy as np\nimport pytest\n\nfrom langchain.embeddings import (\n    HuggingFaceEmbeddings,\n    HuggingFaceInstructEmbeddings,\n    SelfHostedEmbeddings,\n    SelfHostedHuggingFaceEmbeddings,\n    SelfHostedHuggingFaceInstructEmbeddings,\n)\n\nCALLS: List[Dict[str, Any]] = []\n\n\nclass FakeModel:\n    \"\"\"Stand-in for SentenceTransformer and INSTRUCTOR.\"\"\"\n\n    def __init__(self, *args: Any, **kwargs: Any) -> None:\n        pass\n\n    def encode(self, sentences: Any, **kwargs: Any) -> np.ndarray:\n        CALLS.append(kwargs)\n        vector = np.array([3.0, 4.0])\n        if kwargs.get(\"normalize_embeddings\"):\n            vector = vector / np.linalg.norm(vector)\n        return vector if isinstance(sentences, str) else np.array([vector] * len(sentences))\n\n\nclass FakeRemoteFunction:\n    \"\"\"Stand-in for a runhouse function which runs locally.\"\"\"\n\n    def __init__(self, fn: Callable) -> None:\n        self.fn = fn\n\n    def to(self, *args: Any, **kwargs: Any) -> \"FakeRemoteFunction\":\n        return self\n\n    def remote(self, *args: Any, **kwargs: Any) -> Any:\n        return self.fn(*args, **kwargs)\n\n    def __call__(self, *args: Any, **kwargs: Any) -> Any:\n        return self.fn(*args, **kwargs)\n\n\ndef _load_fake_model(**kwargs: Any) -> FakeModel:\n    return FakeModel()\n\n\ndef _encode(model: Any, *args: Any, **kwargs: Any) -> Any:\n    return model.encode(*args, **kwargs)\n\n\n@pytest.fixture(autouse=True)\ndef fake_modules(monkeypatch: pytest.MonkeyPatch) -> None:\n    \"\"\"Replace the optional dependencies by stubs.\"\"\"\n    CALLS.clear()\n    for module_name, attribute, value in [\n        (\"sentence_transformers\", \"SentenceTransformer\", FakeModel),\n        (\"InstructorEmbedding\", \"INSTRUCTOR\", FakeModel),\n        (\"runhouse\", \"function\", FakeRemoteFunction),\n    ]:\n        module = ModuleType(module_name)\n        setattr(module, attribute, value)\n        monkeypatch.setitem(sys.modules, module_name, module)\n\n\nLOCAL = [HuggingFaceEmbeddings, HuggingFaceInstructEmbeddings]\nSELF_HOSTED = [\n    SelfHostedEmbeddings,\n    SelfHostedHuggingFaceEmbeddings,\n    SelfHostedHuggingFaceInstructEmbeddings,\n]\n\n\ndef _self_hosted(cls: Type, **kwargs: Any) -> Any:\n    return cls(\n        hardware=None, model_load_fn=_load_fake_model, inference_fn=_encode, **kwargs\n    )\n\n\n@pytest.mark.parametrize(\"cls\", LOCAL)\ndef test_encode_kwargs(cls: Type) -> None:\n    \"\"\"Test encode_kwargs reach the model for documents and queries.\"\"\"\n    encode_kwargs = {\"normalize_embeddings\": True, \"batch_size\": 16}\n    embedding = cls(encode_kwargs=encode_kwargs)\n    np.testing.assert_allclose(\n        embedding.embed_documents([\"foo\", \"bar\"]), [[0.6, 0.8]] * 2\n    )\n    np.testing.assert_allclose(embedding.embed_query(\"foo\"), [0.6, 0.8])\n    assert CALLS == [encode_kwargs] * 2\n\n\n@pytest.mark.parametrize(\"cls\", LOCAL)\n@pytest.mark.parametrize(\"kwargs\", [{}, {\"encode_kwargs\": {}}])\ndef test_encode_kwargs_default(cls: Type, kwargs: Dict[str, Any]) -> None:\n    \"\"\"Test nothing extra is passed to the model by default.\"\"\"\n    embedding = cls(**kwargs)\n    assert embedding.embed_documents([\"foo\"]) == [[3.0, 4.0]]\n    assert embedding.embed_query(\"foo\") == [3.0, 4.0]\n    assert CALLS == [{}] * 2\n\n\n@pytest.mark.parametrize(\"cls\", SELF_HOSTED)\ndef test_self_hosted_inference_kwargs(cls: Type) -> None:\n    \"\"\"Test inference_kwargs reach the inference function.\"\"\"\n    inference_kwargs = {\"normalize_embeddings\": True}\n    embedding = _self_hosted(cls, inference_kwargs=inference_kwargs)\n    np.testing.assert_allclose(embedding.embed_documents([\"foo\"]), [[0.6, 0.8]])\n    np.testing.assert_allclose(embedding.embed_query(\"foo\"), [0.6, 0.8])\n    assert CALLS == [inference_kwargs] * 2\n\n\n@pytest.mark.parametrize(\"cls\", SELF_HOSTED)\n@pytest.mark.parametrize(\n    \"kwargs\", [{}, {\"inference_kwargs\": None}, {\"inference_kwargs\": {}}]\n)\ndef test_self_hosted_inference_kwargs_default(\n    cls: Type, kwargs: Dict[str, Any]\n) -> None:\n    \"\"\"Test nothing extra is passed to the inference function by default.\"\"\"\n    embedding = _self_hosted(cls, **kwargs)\n    assert embedding.embed_documents([\"foo\"]) == [[3.0, 4.0]]\n    assert embedding.embed_query(\"foo\") == [3.0, 4.0]\n    assert CALLS == [{}] * 2\n"
}
~~~

#### 11. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/embeddings 2>&1 | grep -E "^(FAILED|ERROR|E  )|passed|failed"
~~~

**Result 10**

~~~
Created tests/unit_tests/embeddings/test_huggingface.py. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
exit code 0, 4.7s
E   pydantic.error_wrappers.ValidationError: 1 validation error for HuggingFaceInstructEmbeddings
E   encode_kwargs
E     extra fields not permitted (type=value_error.extra)
        """Test nothing extra is passed to the model by default."""
E   pydantic.error_wrappers.ValidationError: 1 validation error for HuggingFaceInstructEmbeddings
E   encode_kwargs
E     extra fields not permitted (type=value_error.extra)
E           AssertionError:
E           Not equal to tolerance rtol=1e-07, atol=0
E
E           Mismatched elements: 2 / 2 (100%)
E           Max absolute difference: 3.2
E           Max relative difference: 4.
E            x: array([[3., 4.]])
E            y: array([[0.6, 0.8]])
E           AssertionError:
E           Not equal to tolerance rtol=1e-07, atol=0
E
E           Mismatched elements: 2 / 2 (100%)
E           Max absolute difference: 3.2
E           Max relative difference: 4.
E            x: array([[3., 4.]])
E            y: array([[0.6, 0.8]])
E           AssertionError:
E           Not equal to tolerance rtol=1e-07, atol=0
E
E           Mismatched elements: 2 / 2 (100%)
E           Max absolute difference: 3.2
E           Max relative difference: 4.
E            x: array([[3., 4.]])
E            y: array([[0.6, 0.8]])
FAILED tests/unit_tests/embeddings/test_huggingface.py::test_encode_kwargs[HuggingFaceInstructEmbeddings]
FAILED tests/unit_tests/embeddings/test_huggingface.py::test_encode_kwargs_default[kwargs1-HuggingFaceInstructEmbeddings]
FAILED tests/unit_tests/embeddings/test_huggingface.py::test_self_hosted_inference_kwargs[SelfHostedEmbeddings]
FAILED tests/unit_tests/embeddings/test_huggingface.py::test_self_hosted_inference_kwargs[SelfHostedHuggingFaceEmbeddings]
FAILED tests/unit_tests/embeddings/test_huggingface.py::test_self_hosted_inference_kwargs[SelfHostedHuggingFaceInstructEmbeddings]
5 failed, 13 passed, 1 warning in 2.76s

~~~

**Assistant**

~~~
The failures are the ones the issue describes, and the defaults already pass. Now the source and docs.
~~~

#### 12. edit

~~~
{
 "path": "langchain/embeddings/huggingface.py",
 "old": "    \"\"\"Key word arguments to pass to the model.\"\"\"\n    embed_instruction: str",
 "new": "    \"\"\"Key word arguments to pass to the model.\"\"\"\n    encode_kwargs: Dict[str, Any] = Field(default_factory=dict)\n    \"\"\"Key word arguments to pass when calling the `encode` method of the model.\"\"\"\n    embed_instruction: str"
}
~~~

#### 13. edit

~~~
{
 "path": "langchain/embeddings/huggingface.py",
 "old": "self.client.encode(instruction_pairs)",
 "new": "self.client.encode(instruction_pairs, **self.encode_kwargs)"
}
~~~

**Result 12**

~~~
Edited langchain/embeddings/huggingface.py (1 replacement(s)).
~~~

**Result 13**

~~~
Edited langchain/embeddings/huggingface.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "langchain/embeddings/huggingface.py",
 "old": "self.client.encode([instruction_pair])[0]",
 "new": "self.client.encode([instruction_pair], **self.encode_kwargs)[0]"
}
~~~

**Result 14**

~~~
Edited langchain/embeddings/huggingface.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "langchain/embeddings/huggingface.py",
 "old": "            hf = HuggingFaceEmbeddings(model_name=model_name, model_kwargs=model_kwargs)\n",
 "new": "            encode_kwargs = {'normalize_embeddings': True}\n            hf = HuggingFaceEmbeddings(\n                model_name=model_name,\n                model_kwargs=model_kwargs,\n                encode_kwargs=encode_kwargs\n            )\n"
}
~~~

**Result 15**

~~~
Edited langchain/embeddings/huggingface.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "langchain/embeddings/huggingface.py",
 "old": "            hf = HuggingFaceInstructEmbeddings(\n                model_name=model_name, model_kwargs=model_kwargs\n            )",
 "new": "            encode_kwargs = {'normalize_embeddings': True}\n            hf = HuggingFaceInstructEmbeddings(\n                model_name=model_name,\n                model_kwargs=model_kwargs,\n                encode_kwargs=encode_kwargs\n            )"
}
~~~

**Result 16**

~~~
Edited langchain/embeddings/huggingface.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "langchain/embeddings/self_hosted.py",
 "old": "self.client(self.pipeline_ref, texts)",
 "new": "self.client(\n            self.pipeline_ref, texts, **(self.inference_kwargs or {})\n        )"
}
~~~

#### 18. edit

~~~
{
 "path": "langchain/embeddings/self_hosted.py",
 "old": "self.client(self.pipeline_ref, text)",
 "new": "self.client(\n            self.pipeline_ref, text, **(self.inference_kwargs or {})\n        )"
}
~~~

**Result 17**

~~~
Edited langchain/embeddings/self_hosted.py (1 replacement(s)).
~~~

**Result 18**

~~~
Edited langchain/embeddings/self_hosted.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "langchain/embeddings/self_hosted_hugging_face.py",
 "old": "self.client(self.pipeline_ref, instruction_pairs)",
 "new": "self.client(\n            self.pipeline_ref, instruction_pairs, **(self.inference_kwargs or {})\n        )"
}
~~~

**Result 19**

~~~
Edited langchain/embeddings/self_hosted_hugging_face.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "langchain/embeddings/self_hosted_hugging_face.py",
 "old": "self.client(self.pipeline_ref, [instruction_pair])[0]",
 "new": "self.client(\n            self.pipeline_ref, [instruction_pair], **(self.inference_kwargs or {})\n        )[0]"
}
~~~

**Result 20**

~~~
Edited langchain/embeddings/self_hosted_hugging_face.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "tests/unit_tests/embeddings/test_huggingface.py",
 "old": "        return vector if isinstance(sentences, str) else np.array([vector] * len(sentences))",
 "new": "        if isinstance(sentences, str):\n            return vector\n        return np.array([vector] * len(sentences))"
}
~~~

**Result 21**

~~~
Edited tests/unit_tests/embeddings/test_huggingface.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; F=\"langchain/embeddings tests/unit_tests/embeddings tests/integration_tests/embeddings/test_huggingface.py\"; python -m pytest -q tests/unit_tests 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\"; black --check $F; ruff $F; mypy langchain/embeddings tests/unit_tests/embeddings 2>&1 | tail -5; git diff langchain\n# end-to-end: real INSTRUCTOR on a tiny random T5, built offline\npython - <<'E' 2>&1 | tail -8\nimport inspect, InstructorEmbedding.instructor as i\nprint([n for n in dir(i) if n[0].isupper()])\nE",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 154.3s
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 704 passed, 70 skipped, 27 warnings in 14.09s
All done! ✨ 🍰 ✨
24 files would be left unchanged.
Success: no issues found in 23 source files
diff --git a/langchain/embeddings/huggingface.py b/langchain/embeddings/huggingface.py
index 04e0c76e..d4946342 100644
--- a/langchain/embeddings/huggingface.py
+++ b/langchain/embeddings/huggingface.py
@@ -25,7 +25,12 @@ class HuggingFaceEmbeddings(BaseModel, Embeddings):

             model_name = "sentence-transformers/all-mpnet-base-v2"
             model_kwargs = {'device': 'cpu'}
-            hf = HuggingFaceEmbeddings(model_name=model_name, model_kwargs=model_kwargs)
+            encode_kwargs = {'normalize_embeddings': True}
+            hf = HuggingFaceEmbeddings(
+                model_name=model_name,
+                model_kwargs=model_kwargs,
+                encode_kwargs=encode_kwargs
+            )
     """

     client: Any  #: :meta private:
@@ -100,8 +105,11 @@ class HuggingFaceInstructEmbeddings(BaseModel, Embeddings):

             model_name = "hkunlp/instructor-large"
             model_kwargs = {'device': 'cpu'}
+            encode_kwargs = {'normalize_embeddings': True}
             hf = HuggingFaceInstructEmbeddings(
-                model_name=model_name, model_kwargs=model_kwargs
+                model_name=model_name,
+                model_kwargs=model_kwargs,
+                encode_kwargs=encode_kwargs
             )
     """

@@ -113,6 +121,8 @@ class HuggingFaceInstructEmbeddings(BaseModel, Embeddings):
     Can be also set by SENTENCE_TRANSFORMERS_HOME environment variable."""
     model_kwargs: Dict[str, Any] = Field(default_factory=dict)
     """Key word arguments to pass to the model."""
+    encode_kwargs: Dict[str, Any] = Field(default_factory=dict)
+    """Key word arguments to pass when calling the `encode` method of the model."""
     embed_instruction: str = DEFAULT_EMBED_INSTRUCTION
     """Instruction to use for embedding documents."""
     query_instruction: str = DEFAULT_QUERY_INSTRUCTION
@@ -145,7 +155,7 @@ class HuggingFaceInstructEmbeddings(BaseModel, Embeddings):
             List of embeddings, one for each text.
         """
         instruction_pairs = [[self.embed_instruction, text] for text in texts]
-        embeddings = self.client.encode(instruction_pairs)
+        embeddings = self.client.encode(instruction_pairs, **self.encode_kwargs)
         return embeddings.tolist()

     def embed_query(self, text: str) -> List[float]:
@@ -158,5 +168,5 @@ class HuggingFaceInstructEmbeddings(BaseModel, Embeddings):
             Embeddings for the text.
         """
         instruction_pair = [self.query_instruction, text]
-        embedding = self.client.encode([instruction_pair])[0]
+        embedding = self.client.encode([instruction_pair], **self.encode_kwargs)[0]
         return embedding.tolist()
diff --git a/langchain/embeddings/self_hosted.py b/langchain/embeddings/self_hosted.py
index c010d5d5..ad78d819 100644
--- a/langchain/embeddings/self_hosted.py
+++ b/langchain/embeddings/self_hosted.py
@@ -82,7 +82,9 @@ class SelfHostedEmbeddings(SelfHostedPipeline, Embeddings):
             List of embeddings, one for each text.
         """
         texts = list(map(lambda x: x.replace("\n", " "), texts))
-        embeddings = self.client(self.pipeline_ref, texts)
+        embeddings = self.client(
+            self.pipeline_ref, texts, **(self.inference_kwargs or {})
+        )
         if not isinstance(embeddings, list):
             return embeddings.tolist()
         return embeddings
@@ -97,7 +99,9 @@ class SelfHostedEmbeddings(SelfHostedPipeline, Embeddings):
             Embeddings for the text.
         """
         text = text.replace("\n", " ")
-        embeddings = self.client(self.pipeline_ref, text)
+        embeddings = self.client(
+            self.pipeline_ref, text, **(self.inference_kwargs or {})
+        )
         if not isinstance(embeddings, list):
             return embeddings.tolist()
         return embeddings
diff --git a/langchain/embeddings/self_hosted_hugging_face.py b/langchain/embeddings/self_hosted_hugging_face.py
index 346f0791..b93baf0b 100644
--- a/langchain/embeddings/self_hosted_hugging_face.py
+++ b/langchain/embeddings/self_hosted_hugging_face.py
@@ -152,7 +152,9 @@ class SelfHostedHuggingFaceInstructEmbeddings(SelfHostedHuggingFaceEmbeddings):
         instruction_pairs = []
         for text in texts:
             instruction_pairs.append([self.embed_instruction, text])
-        embeddings = self.client(self.pipeline_ref, instruction_pairs)
+        embeddings = self.client(
+            self.pipeline_ref, instruction_pairs, **(self.inference_kwargs or {})
+        )
         return embeddings.tolist()

     def embed_query(self, text: str) -> List[float]:
@@ -165,5 +167,7 @@ class SelfHostedHuggingFaceInstructEmbeddings(SelfHostedHuggingFaceEmbeddings):
             Embeddings for the text.
         """
         instruction_pair = [self.query_instruction, text]
-        embedding = self.client(self.pipeline_ref, [instruction_pair])[0]
+        embedding = self.client(
+            self.pipeline_ref, [instruction_pair], **(self.inference_kwargs or {})
+        )[0]
         return embedding.tolist()
['AutoConfig', 'AutoTokenizer', 'INSTRUCTOR', 'INSTRUCTOR_Pooling', 'INSTRUCTOR_Transformer', 'OrderedDict', 'SentenceTransformer', 'Tensor', 'Transformer']

~~~

**Assistant**

~~~
One failure is outside this change: `test_socket_disabled`. I'll check whether it only needs the project's own test flags.
~~~

#### 23. bash

~~~
cd /testbed; grep -n "socket" Makefile; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py tests/unit_tests/embeddings 2>&1 | grep -E "^FAILED|passed|failed"
~~~

**Result 23**

~~~
exit code 0, 4.4s
38:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
41:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
44:	poetry run pytest --disable-socket --allow-unix-socket --only-extended tests/unit_tests
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 18 passed, 1 warning in 2.68s

~~~

#### 24. bash

~~~
cd /testbed; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py 2>&1 | grep -E "^E|passed|failed"; cat tests/unit_tests/test_pytest_config.py; pip list 2>/dev/null | grep -i socket; env | grep -i proxy; git stash list
~~~

**Result 24**

~~~
exit code 0, 3.7s
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7ffffcae1df0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffcae1df0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffcae1df0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
1 failed in 0.28s
import pytest
import pytest_socket
import requests


def test_socket_disabled() -> None:
    """This test should fail."""
    with pytest.raises(pytest_socket.SocketBlockedError):
        requests.get("https://www.example.com")
pytest-socket                 0.6.0
websockets                    11.0.3

~~~

**Assistant**

~~~
You can now get normalized embeddings from all the HuggingFace embedding classes, including the instructor and self-hosted ones. I didn't add a distance-metric option to any vector store.

**What was wrong**
- `HuggingFaceEmbeddings` already accepted `encode_kwargs`, but `HuggingFaceInstructEmbeddings` rejected it, so you couldn't set `normalize_embeddings=True` there.
- The self-hosted embedding classes had a documented `inference_kwargs` setting that was silently ignored.

**What changed**
- **`huggingface.py`:** `HuggingFaceInstructEmbeddings` now accepts `encode_kwargs` and uses it for both documents and queries. The docstring examples for both classes show `normalize_embeddings`.
- **`self_hosted.py` and `self_hosted_hugging_face.py`:** `inference_kwargs` now reaches the inference function. If you don't set it, nothing extra is passed.

```python
HuggingFaceInstructEmbeddings(encode_kwargs={"normalize_embeddings": True})
```

**Distance metric**
- With normalized embeddings, L2 distance ranks results in the same order as cosine similarity. This covers stores that only use L2, such as FAISS.
- Several stores already let you choose a metric: Qdrant (`distance_func`), Annoy (`metric`), PGVector (`distance_strategy`) and DeepLake (`distance_metric`).
- FAISS still has no metric option, and that would be a separate feature.

**Testing**
- I added unit tests with stand-in models covering set, default and empty values for all five classes. They fail without the fix and pass with it.
- The unit suite had 704 passes and one failure, `test_socket_disabled`. That test tries to reach example.com and fails here on name lookup because the container has no network.
- I also added integration tests that check for unit-length output. I couldn't run them because they need to download the real models, so nothing has been checked against a real model yet.
~~~

Session completed.
