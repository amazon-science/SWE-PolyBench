# keras-team__keras-19190

Local evaluation result: resolved.

Submitted patch SHA-256: `ffbae1daa02fa99389f66ab52e841de01d78131c2783c9952243d386ceb1b277`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; f=$(git ls-files | grep text_vectorization); echo "$f"; python -c 'import keras; print(keras.__file__, keras.__version__)'; cat $(echo "$f" | grep -v test | grep -v integ | head -1)
~~~

#### 2. bash

~~~
cd /testbed && cat $(git ls-files | grep 'text_vectorization_test.py' | head -1) | head -150; grep -rn "ngrams\|isinstance([a-z_.]*, tuple)" --include=*.py . | grep -v "text_vectorization" | head -80; grep -rn "tuple" --include=*.py $(git ls-files | grep 'layers/preprocessing/' | grep -v test) | head -60
~~~

**Result 1**

~~~
exit code 0, 5.7s
436937dea Add `convert_to_tensor` in certain ops in JAX (#19186)
56124f0ee Fix Functional model slicing (#19185)
da06a0c92 Add weights param to category_encoding (#19184)
keras/layers/preprocessing/text_vectorization.py
keras/layers/preprocessing/text_vectorization_test.py
2026-12-23 11:19:53.830226: W tensorflow/stream_executor/platform/default/dso_loader.cc:64] Could not load dynamic library 'libcudart.so.11.0'; dlerror: libcudart.so.11.0: cannot open shared object file: No such file or directory
2026-12-23 11:19:53.830958: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
/testbed/keras/__init__.py 3.1.0
import numpy as np

from keras import backend
from keras.api_export import keras_export
from keras.layers.layer import Layer
from keras.layers.preprocessing.index_lookup import listify_tensors
from keras.layers.preprocessing.string_lookup import StringLookup
from keras.saving import serialization_lib
from keras.utils import argument_validation
from keras.utils import backend_utils
from keras.utils import tf_utils
from keras.utils.module_utils import tensorflow as tf


@keras_export("keras.layers.TextVectorization")
class TextVectorization(Layer):
    """A preprocessing layer which maps text features to integer sequences.

    This layer has basic options for managing text in a Keras model. It
    transforms a batch of strings (one example = one string) into either a list
    of token indices (one example = 1D tensor of integer token indices) or a
    dense representation (one example = 1D tensor of float values representing
    data about the example's tokens). This layer is meant to handle natural
    language inputs. To handle simple string inputs (categorical strings or
    pre-tokenized strings) see `kers_core.layers.StringLookup`.

    The vocabulary for the layer must be either supplied on construction or
    learned via `adapt()`. When this layer is adapted, it will analyze the
    dataset, determine the frequency of individual string values, and create a
    vocabulary from them. This vocabulary can have unlimited size or be capped,
    depending on the configuration options for this layer; if there are more
    unique values in the input than the maximum vocabulary size, the most
    frequent terms will be used to create the vocabulary.

    The processing of each example contains the following steps:

    1. Standardize each example (usually lowercasing + punctuation stripping)
    2. Split each example into substrings (usually words)
    3. Recombine substrings into tokens (usually ngrams)
    4. Index tokens (associate a unique int value with each token)
    5. Transform each example using this index, either into a vector of ints or
       a dense float vector.

    Some notes on passing callables to customize splitting and normalization for
    this layer:

    1. Any callable can be passed to this Layer, but if you want to serialize
       this object you should only pass functions that are registered Keras
       serializables (see `keras.saving.register_keras_serializable`
       for more details).
    2. When using a custom callable for `standardize`, the data received
       by the callable will be exactly as passed to this layer. The callable
       should return a tensor of the same shape as the input.
    3. When using a custom callable for `split`, the data received by the
       callable will have the 1st dimension squeezed out - instead of
       `[["string to split"], ["another string to split"]]`, the Callable will
       see `["string to split", "another string to split"]`.
       The callable should return a `tf.Tensor` of dtype `string`
       with the first dimension containing the split tokens -
       in this example, we should see something like `[["string", "to",
       "split"], ["another", "string", "to", "split"]]`.

    **Note:** This layer uses TensorFlow internally. It cannot
    be used as part of the compiled computation graph of a model with
    any backend other than TensorFlow.
    It can however be used with any backend when running eagerly.
    It can also always be used as part of an input preprocessing pipeline
    with any backend (outside the model itself), which is how we recommend
    to use this layer.

    **Note:** This layer is safe to use inside a `tf.data` pipeline
    (independently of which backend you're using).

    Args:
        max_tokens: Maximum size of the vocabulary for this layer. This should
            only be specified when adapting a vocabulary or when setting
            `pad_to_max_tokens=True`. Note that this vocabulary
            contains 1 OOV token, so the effective number of tokens is
            `(max_tokens - 1 - (1 if output_mode == "int" else 0))`.
        standardize: Optional specification for standardization to apply to the
            input text. Values can be:
            - `None`: No standardization.
            - `"lower_and_strip_punctuation"`: Text will be lowercased and all
                punctuation removed.
            - `"lower"`: Text will be lowercased.
            - `"strip_punctuation"`: All punctuation will be removed.
            - Callable: Inputs will passed to the callable function,
                which should be standardized and returned.
        split: Optional specification for splitting the input text.
            Values can be:
            - `None`: No splitting.
            - `"whitespace"`: Split on whitespace.
            - `"character"`: Split on each unicode character.
            - Callable: Standardized inputs will passed to the callable
                function, which should be split and returned.
        ngrams: Optional specification for ngrams to create from the
            possibly-split input text. Values can be `None`, an integer
            or tuple of integers; passing an integer will create ngrams
            up to that integer, and passing a tuple of integers will

...[12406 characters omitted]...
ted
        over a dataset or supplied with a vocabulary.

        During `adapt()`, the layer will build a vocabulary of all string tokens
        seen in the dataset, sorted by occurrence count, with ties broken by
        sort order of the tokens (high to low). At the end of `adapt()`, if
        `max_tokens` is set, the vocabulary wil be truncated to `max_tokens`
        size. For example, adapting a layer with `max_tokens=1000` will compute
        the 1000 most frequent tokens occurring in the input dataset. If
        `output_mode='tf-idf'`, `adapt()` will also learn the document
        frequencies of each token in the input dataset.

        Arguments:
            data: The data to train on. It can be passed either as a
                batched `tf.data.Dataset`, as a list of strings,
                or as a NumPy array.
            steps: Integer or `None`.
                Total number of steps (batches of samples) to process.
                If `data` is a `tf.data.Dataset`, and `steps` is `None`,
                `adapt()` will run until the input dataset is exhausted.
                When passing an infinitely
                repeating dataset, you must specify the `steps` argument. This
                argument is not supported with array inputs or list inputs.
        """
        self.reset_state()
        if isinstance(data, tf.data.Dataset):
            if steps is not None:
                data = data.take(steps)
            for batch in data:
                self.update_state(batch)
        else:
            data = tf_utils.ensure_tensor(data, dtype="string")
            if data.shape.rank == 1:
                # A plain list of strings
                # is treated as as many documents
                data = tf.expand_dims(data, -1)
            self.update_state(data)
        self.finalize_state()

    def update_state(self, data):
        self._lookup_layer.update_state(self._preprocess(data))

    def finalize_state(self):
        self._lookup_layer.finalize_state()

    def reset_state(self):
        self._lookup_layer.reset_state()

    def get_vocabulary(self, include_special_tokens=True):
        """Returns the current vocabulary of the layer.

        Args:
            include_special_tokens: If `True`, the returned vocabulary
                will include the padding and OOV tokens,
                and a term's index in the vocabulary will equal
                the term's index when calling the layer. If `False`, the
                returned vocabulary will not include any padding
                or OOV tokens.
        """
        return self._lookup_layer.get_vocabulary(include_special_tokens)

    def vocabulary_size(self):
        """Gets the current size of the layer's vocabulary.

        Returns:
            The integer size of the vocabulary, including optional
            mask and OOV indices.
        """
        return self._lookup_layer.vocabulary_size()

    def get_config(self):
        config = {
            "max_tokens": self._lookup_layer.max_tokens,
            "standardize": self._standardize,
            "split": self._split,
            "ngrams": self._ngrams_arg,
            "output_mode": self._output_mode,
            "output_sequence_length": self._output_sequence_length,
            "pad_to_max_tokens": self._lookup_layer.pad_to_max_tokens,
            "sparse": self._lookup_layer.sparse,
            "ragged": self._ragged,
            "vocabulary": listify_tensors(self._lookup_layer.input_vocabulary),
            "idf_weights": listify_tensors(
                self._lookup_layer.input_idf_weights
            ),
            "encoding": self._encoding,
            "vocabulary_size": self.vocabulary_size(),
        }
        base_config = super().get_config()
        return {**base_config, **config}

    @classmethod
    def from_config(cls, config):
        if not isinstance(config["standardize"], str):
            config["standardize"] = serialization_lib.deserialize_keras_object(
                config["standardize"]
            )
        if not isinstance(config["split"], str):
            config["split"] = serialization_lib.deserialize_keras_object(
                config["split"]
            )
        return cls(**config)

    def set_vocabulary(self, vocabulary, idf_weights=None):
        """Sets vocabulary (and optionally document frequency) for this layer.

        This method sets the vocabulary and IDF weights for this layer directly,
        instead of analyzing a dataset through `adapt()`. It should be used
        whenever the vocab (and optionally document frequency) information is
        already known. If vocabulary data is already present in the layer, this
        method will replace it.

        Args:
            vocabulary: Either an array or a string path to a text file.
                If passing an array, can pass a tuple, list, 1D NumPy array,
                or 1D tensor containing the vocbulary terms.
                If passing a file path, the file should contain one line
                per term in the vocabulary.
            idf_weights: A tuple, list, 1D NumPy array, or 1D tensor of inverse
                document frequency weights with equal length to vocabulary.
                Must be set if `output_mode` is `"tf_idf"`.
                Should not be set otherwise.
        """
        self._lookup_layer.set_vocabulary(vocabulary, idf_weights=idf_weights)

    def _preprocess(self, inputs):
        inputs = tf_utils.ensure_tensor(inputs, dtype=tf.string)
        if self._standardize in ("lower", "lower_and_strip_punctuation"):
            inputs = tf.strings.lower(inputs)
        if self._standardize in (
            "strip_punctuation",
            "lower_and_strip_punctuation",
        ):
            inputs = tf.strings.regex_replace(
                inputs, r'[!"#$%&()\*\+,-\./:;<=>?@\[\\\]^_`{|}~\']', ""
            )
        if callable(self._standardize):
            inputs = self._standardize(inputs)

        if self._split is not None:
            # If we are splitting, we validate that the 1st axis is of dimension
            # 1 and so can be squeezed out. We do this here instead of after
            # splitting for performance reasons - it's more expensive to squeeze
            # a ragged tensor.
            if inputs.shape.rank > 1:
                if inputs.shape[-1] != 1:
                    raise ValueError(
                        "When using `TextVectorization` to tokenize strings, "
                        "the input rank must be 1 or the last shape dimension "
                        f"must be 1. Received: inputs.shape={inputs.shape} "
                        f"with rank={inputs.shape.rank}"
                    )
                else:
                    inputs = tf.squeeze(inputs, axis=-1)
            if self._split == "whitespace":
                # This treats multiple whitespaces as one whitespace, and strips
                # leading and trailing whitespace.
                inputs = tf.strings.split(inputs)
            elif self._split == "character":
                inputs = tf.strings.unicode_split(inputs, "UTF-8")
            elif callable(self._split):
                inputs = self._split(inputs)

        # Note that 'inputs' here can be either ragged or dense depending on the
        # configuration choices for this Layer. The strings.ngrams op, however,
        # does support both ragged and dense inputs.
        if self._ngrams is not None:
            inputs = tf.strings.ngrams(
                inputs, ngram_width=self._ngrams, separator=" "
            )
        return inputs

    def call(self, inputs):
        if not isinstance(
            inputs, (tf.Tensor, tf.RaggedTensor, np.ndarray, list, tuple)
        ):
            inputs = tf.convert_to_tensor(backend.convert_to_numpy(inputs))

        inputs = self._preprocess(inputs)

        # If we're not doing any output processing, return right away.
        if self._output_mode is None:
            outputs = inputs

        lookup_data = self._lookup_layer.call(inputs)

        # For non-int output, we can return directly from the underlying layer.
        if self._output_mode != "int":
            return backend_utils.convert_tf_tensor(lookup_data)

        # If we have a ragged tensor, we can pad during the conversion to dense.
        if isinstance(lookup_data, tf.RaggedTensor) and not self._ragged:
            shape = lookup_data.shape.as_list()
            # If output sequence length is None, to_tensor will pad the last
            # dimension to the bounding shape of the ragged dimension.
            shape[-1] = self._output_sequence_length
            outputs = lookup_data.to_tensor(default_value=0, shape=shape)
        else:
            outputs = lookup_data

        # If we have a dense tensor, we need to pad/trim directly.
        if self._output_sequence_length is not None:
            # Maybe trim the output.
            outputs = outputs[..., : self._output_sequence_length]

            # Maybe pad the output. We need to be careful to use dynamic shape
            # here as required_space_to_batch_paddings requires a fully known
            # shape.
            if not self._ragged:
                shape = tf.shape(outputs)
                padded_shape = tf.concat(
                    (shape[:-1], [self._output_sequence_length]), 0
                )
                padding, _ = tf.required_space_to_batch_paddings(
                    shape, padded_shape
                )
                outputs = tf.pad(outputs, padding)

        return backend_utils.convert_tf_tensor(outputs)

    def save_own_variables(self, store):
        self._lookup_layer.save_own_variables(store)

    def load_own_variables(self, store):
        self._lookup_layer.load_own_variables(store)

    def save_assets(self, dir_path):
        self._lookup_layer.save_assets(dir_path)

    def load_assets(self, dir_path):
        self._lookup_layer.load_assets(dir_path)

~~~

**Result 2**

~~~
exit code 0, 0.4s
import numpy as np
import pytest
import tensorflow as tf
from tensorflow import data as tf_data

from keras import backend
from keras import layers
from keras import models
from keras import testing


class TextVectorizationTest(testing.TestCase):
    # TODO: increase coverage. Most features aren't being tested.

    def test_config(self):
        layer = layers.TextVectorization(
            output_mode="int",
            vocabulary=["one", "two"],
            output_sequence_length=5,
        )
        self.run_class_serialization_test(layer)

    def test_adapt_flow(self):
        max_tokens = 5000
        max_len = 4
        layer = layers.TextVectorization(
            max_tokens=max_tokens,
            output_mode="int",
            output_sequence_length=max_len,
        )
        layer.adapt(["foo bar", "bar baz", "baz bada boom"])
        input_data = [["foo qux bar"], ["qux baz"]]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))

    def test_fixed_vocabulary(self):
        max_tokens = 5000
        max_len = 4
        layer = layers.TextVectorization(
            max_tokens=max_tokens,
            output_mode="int",
            output_sequence_length=max_len,
            vocabulary=["baz", "bar", "foo"],
        )
        input_data = [["foo qux bar"], ["qux baz"]]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))

    def test_set_vocabulary(self):
        max_tokens = 5000
        max_len = 4
        layer = layers.TextVectorization(
            max_tokens=max_tokens,
            output_mode="int",
            output_sequence_length=max_len,
        )
        layer.set_vocabulary(["baz", "bar", "foo"])
        input_data = [["foo qux bar"], ["qux baz"]]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))

    def test_tf_data_compatibility(self):
        max_tokens = 5000
        max_len = 4
        layer = layers.TextVectorization(
            max_tokens=max_tokens,
            output_mode="int",
            output_sequence_length=max_len,
            vocabulary=["baz", "bar", "foo"],
        )
        input_data = [["foo qux bar"], ["qux baz"]]
        ds = tf_data.Dataset.from_tensor_slices(input_data).batch(2).map(layer)
        for output in ds.take(1):
            output = output.numpy()
        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))

        # Test adapt flow
        layer = layers.TextVectorization(
            max_tokens=max_tokens,
            output_mode="int",
            output_sequence_length=max_len,
        )
        layer.adapt(input_data)
        ds = tf_data.Dataset.from_tensor_slices(input_data).batch(2).map(layer)
        for output in ds.take(1):
            output.numpy()

    @pytest.mark.skipif(
        backend.backend() != "tensorflow", reason="Requires string tensors."
    )
    def test_tf_as_first_sequential_layer(self):
        layer = layers.TextVectorization(
            max_tokens=10,
            output_mode="int",
            output_sequence_length=3,
        )
        layer.set_vocabulary(["baz", "bar", "foo"])
        model = models.Sequential(
            [
                layer,
                layers.Embedding(5, 4),
            ]
        )
        model(backend.convert_to_tensor([["foo qux bar"], ["qux baz"]]))

    @pytest.mark.skipif(
        backend.backend() != "tensorflow", reason="Requires ragged tensors."
    )
    def test_ragged_tensor(self):
        layer = layers.TextVectorization(
            output_mode="int",
            vocabulary=["baz", "bar", "foo"],
            ragged=True,
        )
        input_data = [["foo qux bar"], ["qux baz"], ["foo"]]
        output = layer(input_data)
        self.assertIsInstance(output, tf.RaggedTensor)
        self.assertEqual(output.shape, (3, None))
        self.assertEqual(output.to_list(), [[4, 1, 3], [1, 2], [4]])

    @pytest.mark.skipif(
        backend.backend() != "tensorflow", reason="Requires ragged tensors."
    )
    def test_ragged_tensor_output_length(self):
        layer = layers.TextVectorization(
            output_mode="int",
            vocabulary=["baz", "bar", "foo"],
            ragged=True,
            output_sequence_length=2,
        )
        input_data = [["foo qux bar"], ["qux baz"], ["foo"]]
        output = layer(input_data)
        self.assertIsInstance(output, tf.RaggedTensor)
        self.assertEqual(output.shape, (3, None))
        self.assertEqual(output.to_list(), [[4, 1], [1, 2], [4]])

    @pytest.mark.skipif(
        backend.backend() == "tensorflow",
        reason="Verify raises exception for non-TF backends",
    )
    def test_raises_exception_ragged_tensor(self):
        with self.assertRaises(ValueError):
            _ = layers.TextVectorization(
                output_mode="int",
                vocabulary=["baz", "bar", "foo"],
                ragged=True,
            )
./keras/utils/shape_utils.py:14:    if isinstance(struct, tuple):
./keras/utils/dataset_utils.py:480:    if isinstance(dataset, tuple):
./keras/utils/tracking.py:77:        if isinstance(attr, tuple):
./keras/ops/numpy.py:2688:        elif isinstance(key, tuple):
./keras/ops/image_test.py:369:            isinstance(strides, tuple)
./keras/ops/core.py:576:        elif isinstance(true_fn_spec, tuple):
./keras/ops/core.py:577:            if not isinstance(false_fn_spec, tuple):
./keras/ops/nn.py:541:    if isinstance(axis, tuple):
./keras/ops/nn.py:606:    if isinstance(axis, tuple):
./keras/trainers/data_adapters/data_adapter_utils.py:56:    if not isinstance(data, tuple):
./keras/trainers/data_adapters/data_adapter_utils.py:86:    >>> isinstance(data, tuple)
./keras/trainers/data_adapters/py_dataset_adapter.py:220:        if not isinstance(batch, tuple) or len(batch) not in {1, 2, 3}:
./keras/trainers/data_adapters/generator_data_adapter.py:19:        if not isinstance(first_batch, tuple):
./keras/layers/layer.py:1004:                isinstance(output_shape, tuple)
./keras/distribution/distribution_lib.py:767:        if isinstance(layout, tuple):
./keras/applications/nasnet.py:133:        isinstance(input_shape, tuple)
./keras/saving/serialization_lib.py:146:        return tuple(config_arr) if isinstance(obj, tuple) else config_arr
./keras/testing/test_case.py:247:                if isinstance(expected_output_shape, tuple):
./keras/legacy/backend.py:960:        if not isinstance(shape, tuple):
./keras/legacy/backend.py:1859:    if not isinstance(strides, tuple):
./keras/legacy/preprocessing/image.py:544:        if isinstance(x, tuple) or isinstance(x, list):
./keras/legacy/saving/json_utils.py:33:    if isinstance(x, tuple):
./keras/backend/common/variables.py:402:    if not isinstance(shape, tuple):
./guides/custom_train_step_in_tensorflow.py:378:        if isinstance(real_images, tuple):
./guides/custom_train_step_in_torch.py:399:        if isinstance(real_images, tuple):
keras/layers/preprocessing/category_encoding.py:150:                return tuple(input_shape + (self.num_tokens,))
keras/layers/preprocessing/category_encoding.py:152:                return tuple(input_shape[:-1] + (self.num_tokens,))
keras/layers/preprocessing/category_encoding.py:153:        return tuple(input_shape[:-1] + (self.num_tokens,))
keras/layers/preprocessing/center_crop.py:128:        return tuple(input_shape)
keras/layers/preprocessing/feature_space.py:22:        self.feature_names = tuple(feature_names)
keras/layers/preprocessing/feature_space.py:695:            if not isinstance(x, (list, tuple, int, float)):
keras/layers/preprocessing/hashed_crossing.py:113:            or not isinstance(input_shape[0], tuple)
keras/layers/preprocessing/hashed_crossing.py:114:            or not isinstance(input_shape[1], tuple)
keras/layers/preprocessing/hashed_crossing.py:117:                "Expected as input a list/tuple of 2 tensors. "
keras/layers/preprocessing/hashed_crossing.py:134:            return tuple(input_shape[0]) + (self.num_bins,)
keras/layers/preprocessing/hashed_crossing.py:136:        return tuple(input_shape[0])[:-1] + (self.num_bins,)
keras/layers/preprocessing/hashed_crossing.py:185:        if not isinstance(inputs, (list, tuple)):
keras/layers/preprocessing/hashed_crossing.py:187:                "`HashedCrossing` should be called on a list or tuple of "
keras/layers/preprocessing/hashed_crossing.py:197:        first_shape = tuple(inputs[0].shape)
keras/layers/preprocessing/hashed_crossing.py:205:        if not all(tuple(x.shape) == first_shape for x in inputs[1:]):
keras/layers/preprocessing/hashing.py:95:            function. It also supports tuple/list of 2 unsigned
keras/layers/preprocessing/hashing.py:195:            if isinstance(salt, (tuple, list)) and len(salt) == 2:
keras/layers/preprocessing/hashing.py:201:                    "The `salt` argument for `Hashing` can only be a tuple of "
keras/layers/preprocessing/hashing.py:263:            base_shape = tuple(inputs.shape)[:-1]
keras/layers/preprocessing/index_lookup.py:37:            If passing an array, can pass a tuple, list, 1D numpy array,
keras/layers/preprocessing/index_lookup.py:45:            A tuple, list, 1D numpy array, or 1D tensor or the same length
keras/layers/preprocessing/index_lookup.py:362:                If passing an array, can pass a tuple, list,
keras/layers/preprocessing/index_lookup.py:366:            idf_weights: A tuple, list, 1D numpy array, or 1D tensor
keras/layers/preprocessing/index_lookup.py:412:        elif isinstance(vocabulary, (list, tuple)):
keras/layers/preprocessing/index_lookup.py:416:        elif isinstance(idf_weights, (list, tuple)):
keras/layers/preprocessing/index_lookup.py:870:        return np.array(x) if isinstance(x, (list, tuple)) else x
keras/layers/preprocessing/integer_lookup.py:74:            text file. If passing an array, can pass a tuple, list,
keras/layers/preprocessing/integer_lookup.py:82:            A tuple, list, 1D NumPy array, or 1D tensor or the same length
keras/layers/preprocessing/integer_lookup.py:402:            inputs, (tf.Tensor, tf.RaggedTensor, np.ndarray, list, tuple)
keras/layers/preprocessing/normalization.py:27:        axis: Integer, tuple of integers, or None. The axis or axes that should
keras/layers/preprocessing/normalization.py:100:        # Standardize `axis` to a tuple.
keras/layers/preprocessing/normalization.py:106:            axis = tuple(axis)
keras/layers/preprocessing/normalization.py:136:        self._keep_axis = tuple(
keras/layers/preprocessing/normalization.py:149:        self._reduce_axis = tuple(
keras/layers/preprocessing/normalization.py:160:        mean_and_var_shape = tuple(input_shape[d] for d in self._keep_axis)
keras/layers/preprocessing/normalization.py:221:            input_shape = tuple(data.element_spec.shape)
keras/layers/preprocessing/normalization.py:225:            input_shape = tuple(data.element_spec.shape)
keras/layers/preprocessing/random_brightness.py:18:        factor: Float or a list/tuple of 2 floats between -1.0 and 1.0. The
keras/layers/preprocessing/random_brightness.py:26:        value_range: Optional list/tuple of 2 floats
keras/layers/preprocessing/random_brightness.py:81:        if not isinstance(value_range, (tuple, list)):
keras/layers/preprocessing/random_brightness.py:94:        if isinstance(factor, (tuple, list)):
keras/layers/preprocessing/random_contrast.py:34:        factor: a positive float represented as fraction of value, or a tuple of
keras/layers/preprocessing/random_contrast.py:47:        if isinstance(factor, (tuple, list)):
keras/layers/preprocessing/random_crop.py:159:        return tuple(input_shape)
keras/layers/preprocessing/random_rotation.py:36:        factor: a float represented as fraction of 2 Pi, or a tuple of size 2
keras/layers/preprocessing/random_rotation.py:116:        if not isinstance(value_range, (tuple, list)):
keras/layers/preprocessing/random_rotation.py:129:        if isinstance(factor, (tuple, list)):
keras/layers/preprocessing/random_translation.py:33:        height_factor: a float represented as fraction of value, or a tuple of
keras/layers/preprocessing/random_translation.py:42:        width_factor: a float represented as fraction of value, or a tuple of
keras/layers/preprocessing/random_translation.py:132:        if isinstance(factor, (tuple, list)):
keras/layers/preprocessing/random_zoom.py:33:        height_factor: a float represented as fraction of value, or a tuple of
keras/layers/preprocessing/random_zoom.py:42:        width_factor: a float represented as fraction of value, or a tuple of
keras/layers/preprocessing/random_zoom.py:139:        if isinstance(factor, (tuple, list)):
keras/layers/preprocessing/resizing.py:105:        return tuple(input_shape)
keras/layers/preprocessing/string_lookup.py:73:            text file. If passing an array, can pass a tuple, list,
keras/layers/preprocessing/string_lookup.py:81:            A tuple, list, 1D NumPy array, or 1D tensor or the same length
keras/layers/preprocessing/string_lookup.py:390:            if not isinstance(inputs, (np.ndarray, list, tuple)):
keras/layers/preprocessing/text_vectorization.py:98:            or tuple of integers; passing an integer will create ngrams
keras/layers/preprocessing/text_vectorization.py:99:            up to that integer, and passing a tuple of integers will
keras/layers/preprocessing/text_vectorization.py:100:            create ngrams for the specified values in the tuple.

~~~

#### 3. view

~~~
{
 "path": "/testbed/keras/layers/preprocessing/text_vectorization.py",
 "start": 90,
 "end": 345
}
~~~

**Result 3**

~~~
/testbed/keras/layers/preprocessing/text_vectorization.py, lines 90-345 of 624
90	            Values can be:
91	            - `None`: No splitting.
92	            - `"whitespace"`: Split on whitespace.
93	            - `"character"`: Split on each unicode character.
94	            - Callable: Standardized inputs will passed to the callable
95	                function, which should be split and returned.
96	        ngrams: Optional specification for ngrams to create from the
97	            possibly-split input text. Values can be `None`, an integer
98	            or tuple of integers; passing an integer will create ngrams
99	            up to that integer, and passing a tuple of integers will
100	            create ngrams for the specified values in the tuple.
101	            Passing `None` means that no ngrams will be created.
102	        output_mode: Optional specification for the output of the layer.
103	            Values can be `"int"`, `"multi_hot"`, `"count"` or `"tf_idf"`,
104	            configuring the layer as follows:
105	            - `"int"`: Outputs integer indices, one integer index per split
106	                string token. When `output_mode == "int"`,
107	                0 is reserved for masked locations;
108	                this reduces the vocab size to `max_tokens - 2`
109	                instead of `max_tokens - 1`.
110	            - `"multi_hot"`: Outputs a single int array per batch, of either
111	                vocab_size or max_tokens size, containing 1s in all elements
112	                where the token mapped to that index exists at least
113	                once in the batch item.
114	            - `"count"`: Like `"multi_hot"`, but the int array contains
115	                a count of the number of times the token at that index
116	                appeared in the batch item.
117	            - `"tf_idf"`: Like `"multi_hot"`, but the TF-IDF algorithm
118	                is applied to find the value in each token slot.
119	            For `"int"` output, any shape of input and output is supported.
120	            For all other output modes, currently only rank 1 inputs
121	            (and rank 2 outputs after splitting) are supported.
122	        output_sequence_length: Only valid in INT mode. If set, the output will
123	            have its time dimension padded or truncated to exactly
124	            `output_sequence_length` values, resulting in a tensor of shape
125	            `(batch_size, output_sequence_length)` regardless of how many tokens
126	            resulted from the splitting step. Defaults to `None`. If `ragged`
127	            is `True` then `output_sequence_length` may still truncate the
128	            output.
129	        pad_to_max_tokens: Only valid in  `"multi_hot"`, `"count"`,
130	            and `"tf_idf"` modes. If `True`, the output will have
131	            its feature axis padded to `max_tokens` even if the number
132	            of unique tokens in the vocabulary is less than `max_tokens`,
133	            resulting in a tensor of shape `(batch_size, max_tokens)`
134	            regardless of vocabulary size. Defaults to `False`.
135	        vocabulary: Optional. Either an array of strings or a string path to a
136	            text file. If passing an array, can pass a tuple, list,
137	            1D NumPy array, or 1D tensor containing the string vocabulary terms.
138	            If passing a file path, the file should contain one line per term
139	            in the vocabulary. If this argument is set,
140	            there is no need to `adapt()` the layer.
141	        idf_weights: Only valid when `output_mode` is `"tf_idf"`. A tuple, list,
142	            1D NumPy array, or 1D tensor of the same length as the vocabulary,
143	            containing the floating point inverse document frequency weights,
144	            which will be multiplied by per sample term counts for
145	            the final `tf_idf` weight. If the `vocabulary` argument is set,
146	            and `output_mode` is `"tf_idf"`, this argument must be supplied.
147	        ragged: Boolean. Only applicable to `"int"` output mode.
148	            Only supported with TensorFlow backend.
149	            If `True`, returns a `RaggedTensor` instead of a dense `Tensor`,
150	            where each sequence may have a different length
151	            after string splitting. Defaults to `False`.
152	        sparse: Boolean. Only applicable to `"multi_hot"`, `"count"`, and
153	            `"tf_idf"` output modes. Only supported with TensorFlow
154	            backend. If `True`, returns a `SparseTensor`
155	            instead of a dense `Tensor`. Defaults to `False`.
156	        encoding: Optional. The text encoding to use to interpret the input
157	            strings. Defaults to `"utf-8"`.
158
159	    Examples:
160
161	    This example instantiates a `TextVectorization` layer that lowercases text,
162	    splits on whitespace, strips punctuation, and outputs integer vocab indices.
163
164	    >>> max_tokens = 5000  # Maximum vocab size.
165	    >>> max_len = 4  # Sequence length to pad the outputs to.
166	    >>> # Create the layer.
167	    >>> vectorize_layer = TextVectorization(
168	    ...     max_tokens=max_tokens,
169	    ...     output_mode='int',
170	    ...     output_sequence_length=max_len)
171
172	    >>> # Now that the vocab layer has been created, call `adapt` on the
173	    >>> # list of strings to create the vocabulary.
174	    >>> vectorize_layer.adapt(["foo bar", "bar baz", "baz bada boom"])
175
176	    >>> # Now, the layer can map strings to integers -- you can use an
177	    >>> # embedding layer to map these integers to learned embeddings.
178	    >>> input_data = [["foo qux bar"], ["qux baz"]]
179	    >>> vectorize_layer(input_data)
180	    array([[4, 1, 3, 0],
181	           [1, 2, 0, 0]])
182
183	    This example instantiates a `TextVectorization` layer by passing a list
184	    of vocabulary terms to the layer's `__init__()` method.
185
186	    >>> vocab_data = ["earth", "wind", "and", "fire"]
187	    >>> max_len = 4  # Sequence length to pad the outputs to.
188	    >>> # Create the layer, passing the vocab directly. You can also pass the
189	    >>> # vocabulary arg a path to a file containing one vocabulary word per
190	    >>> # line.
191	    >>> vectorize_layer = keras.layers.TextVectorization(
192	    ...     max_tokens=max_tokens,
193	    ...     output_mode='int',
194	    ...     output_sequence_length=max_len,
195	    ...     vocabulary=vocab_data)
196
197	    >>> # Because we've passed the vocabulary directly, we don't need to adapt
198	    >>> # the layer - the vocabulary is already set. The vocabulary contains the
199	    >>> # padding token ('') and OOV token ('[UNK]')
200	    >>> # as well as the passed tokens.
201	    >>> vectorize_layer.get_vocabulary()
202	    ['', '[UNK]', 'earth', 'wind', 'and', 'fire']
203	    """
204
205	    def __init__(
206	        self,
207	        max_tokens=None,
208	        standardize="lower_and_strip_punctuation",
209	        split="whitespace",
210	        ngrams=None,
211	        output_mode="int",
212	        output_sequence_length=None,
213	        pad_to_max_tokens=False,
214	        vocabulary=None,
215	        idf_weights=None,
216	        sparse=False,
217	        ragged=False,
218	        encoding="utf-8",
219	        name=None,
220	        **kwargs,
221	    ):
222	        if not tf.available:
223	            raise ImportError(
224	                "Layer TextVectorization requires TensorFlow. "
225	                "Install it via `pip install tensorflow`."
226	            )
227	        if sparse and backend.backend() != "tensorflow":
228	            raise ValueError(
229	                "`sparse` can only be set to True with the "
230	                "TensorFlow backend."
231	            )
232	        if ragged and backend.backend() != "tensorflow":
233	            raise ValueError(
234	                "`ragged` can only be set to True with the "
235	                "TensorFlow backend."
236	            )
237
238	        # 'standardize' must be one of
239	        # (None, "lower_and_strip_punctuation", "lower", "strip_punctuation",
240	        # callable)
241	        argument_validation.validate_string_arg(
242	            standardize,
243	            allowable_strings=(
244	                "lower_and_strip_punctuation",
245	                "lower",
246	                "strip_punctuation",
247	            ),
248	            caller_name=self.__class__.__name__,
249	            arg_name="standardize",
250	            allow_none=True,
251	            allow_callables=True,
252	        )
253
254	        # 'split' must be one of (None, "whitespace", "character", callable)
255	        argument_validation.validate_string_arg(
256	            split,
257	            allowable_strings=("whitespace", "character"),
258	            caller_name=self.__class__.__name__,
259	            arg_name="split",
260	            allow_none=True,
261	            allow_callables=True,
262	        )
263
264	        # Support deprecated names for output_modes.
265	        if output_mode == "binary":
266	            output_mode = "multi_hot"
267	        if output_mode == "tf-idf":
268	            output_mode = "tf_idf"
269	        argument_validation.validate_string_arg(
270	            output_mode,
271	            allowable_strings=(
272	                "int",
273	                "one_hot",
274	                "multi_hot",
275	                "count",
276	                "tf_idf",
277	            ),
278	            caller_name=self.__class__.__name__,
279	            arg_name="output_mode",
280	        )
281
282	        # 'ngrams' must be one of (None, int, tuple(int))
283	        if not (
284	            ngrams is None
285	            or isinstance(ngrams, int)
286	            or isinstance(ngrams, tuple)
287	            and all(isinstance(item, int) for item in ngrams)
288	        ):
289	            raise ValueError(
290	                "`ngrams` must be None, an integer, or a tuple of "
291	                f"integers. Received: ngrams={ngrams}"
292	            )
293
294	        # 'output_sequence_length' must be one of (None, int) and is only
295	        # set if output_mode is "int"".
296	        if output_mode == "int" and not (
297	            isinstance(output_sequence_length, int)
298	            or (output_sequence_length is None)
299	        ):
300	            raise ValueError(
301	                "`output_sequence_length` must be either None or an "
302	                "integer when `output_mode` is 'int'. Received: "
303	                f"output_sequence_length={output_sequence_length}"
304	            )
305
306	        if output_mode != "int" and output_sequence_length is not None:
307	            raise ValueError(
308	                "`output_sequence_length` must not be set if `output_mode` is "
309	                "not 'int'. "
310	                f"Received output_sequence_length={output_sequence_length}."
311	            )
312
313	        if ragged and output_mode != "int":
314	            raise ValueError(
315	                "`ragged` must not be true if `output_mode` is "
316	                f"`'int'`. Received: ragged={ragged} and "
317	                f"output_mode={output_mode}"
318	            )
319
320	        self._max_tokens = max_tokens
321	        self._standardize = standardize
322	        self._split = split
323	        self._ngrams_arg = ngrams
324	        if isinstance(ngrams, int):
325	            self._ngrams = tuple(range(1, ngrams + 1))
326	        else:
327	            self._ngrams = ngrams
328	        self._ragged = ragged
329
330	        self._output_mode = output_mode
331	        self._output_sequence_length = output_sequence_length
332	        self._encoding = encoding
333
334	        # We save this hidden option to persist the fact
335	        # that we have have a non-adaptable layer with a
336	        # manually set vocab.
337	        self._has_input_vocabulary = kwargs.pop(
338	            "has_input_vocabulary", (vocabulary is not None)
339	        )
340	        vocabulary_size = kwargs.pop("vocabulary_size", None)
341
342	        super().__init__(name=name, **kwargs)
343
344	        self._lookup_layer = StringLookup(
345	            max_tokens=max_tokens,
~~~

#### 4. bash

~~~
cd /testbed && sed -n 120,290p keras/saving/serialization_lib.py; grep -n "tuple" keras/saving/serialization_lib.py; cat keras/utils/argument_validation.py; grep -n "load_model\|\.save(" -r keras/layers/preprocessing/*_test.py; sed -n 60,175p keras/testing/test_case.py; git log --oneline -8 -- keras/layers/preprocessing/text_vectorization.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
        "keras.utils.serialize_keras_object",
    ]
)
def serialize_keras_object(obj):
    """Retrieve the config dict by serializing the Keras object.

    `serialize_keras_object()` serializes a Keras object to a python dictionary
    that represents the object, and is a reciprocal function of
    `deserialize_keras_object()`. See `deserialize_keras_object()` for more
    information about the config format.

    Args:
        obj: the Keras object to serialize.

    Returns:
        A python dict that represents the object. The python dict can be
        deserialized via `deserialize_keras_object()`.
    """
    if obj is None:
        return obj

    if isinstance(obj, PLAIN_TYPES):
        return obj

    if isinstance(obj, (list, tuple)):
        config_arr = [serialize_keras_object(x) for x in obj]
        return tuple(config_arr) if isinstance(obj, tuple) else config_arr
    if isinstance(obj, dict):
        return serialize_dict(obj)

    # Special cases:
    if isinstance(obj, bytes):
        return {
            "class_name": "__bytes__",
            "config": {"value": obj.decode("utf-8")},
        }
    if isinstance(obj, slice):
        return {
            "class_name": "__slice__",
            "config": {
                "start": serialize_keras_object(obj.start),
                "stop": serialize_keras_object(obj.stop),
                "step": serialize_keras_object(obj.step),
            },
        }
    if isinstance(obj, backend.KerasTensor):
        history = getattr(obj, "_keras_history", None)
        if history:
            history = list(history)
            history[0] = history[0].name
        return {
            "class_name": "__keras_tensor__",
            "config": {
                "shape": obj.shape,
                "dtype": obj.dtype,
                "keras_history": history,
            },
        }
    if tf.available and isinstance(obj, tf.TensorShape):
        return obj.as_list() if obj._dims is not None else None
    if backend.is_tensor(obj):
        return {
            "class_name": "__tensor__",
            "config": {
                "value": backend.convert_to_numpy(obj).tolist(),
                "dtype": backend.standardize_dtype(obj.dtype),
            },
        }
    if type(obj).__module__ == np.__name__:
        if isinstance(obj, np.ndarray) and obj.ndim > 0:
            return {
                "class_name": "__numpy__",
                "config": {
                    "value": obj.tolist(),
                    "dtype": backend.standardize_dtype(obj.dtype),
                },
            }
        else:
            # Treat numpy floats / etc as plain types.
            return obj.item()
    if tf.available and isinstance(obj, tf.DType):
        return obj.name
    if isinstance(obj, types.FunctionType) and obj.__name__ == "<lambda>":
        warnings.warn(
            "The object being serialized includes a `lambda`. This is unsafe. "
            "In order to reload the object, you will have to pass "
            "`safe_mode=False` to the loading function. "
            "Please avoid using `lambda` in the "
            "future, and use named Python functions instead. "
            f"This is the `lambda` being serialized: {inspect.getsource(obj)}",
            stacklevel=2,
        )
        return {
            "class_name": "__lambda__",
            "config": {
                "value": python_utils.func_dump(obj),
            },
        }
    if tf.available and isinstance(obj, tf.TypeSpec):
        ts_config = obj._serialize()
        # TensorShape and tf.DType conversion
        ts_config = list(
            map(
                lambda x: (
                    x.as_list()
                    if isinstance(x, tf.TensorShape)
                    else (x.name if isinstance(x, tf.DType) else x)
                ),
                ts_config,
            )
        )
        return {
            "class_name": "__typespec__",
            "spec_name": obj.__class__.__name__,
            "module": obj.__class__.__module__,
            "config": ts_config,
            "registered_name": None,
        }

    inner_config = _get_class_or_fn_config(obj)
    config_with_public_class = serialize_with_public_class(
        obj.__class__, inner_config
    )

    if config_with_public_class is not None:
        get_build_and_compile_config(obj, config_with_public_class)
        record_object_after_serialization(obj, config_with_public_class)
        return config_with_public_class

    # Any custom object or otherwise non-exported object
    if isinstance(obj, types.FunctionType):
        module = obj.__module__
    else:
        module = obj.__class__.__module__
    class_name = obj.__class__.__name__

    if module == "builtins":
        registered_name = None
    else:
        if isinstance(obj, types.FunctionType):
            registered_name = object_registration.get_registered_name(obj)
        else:
            registered_name = object_registration.get_registered_name(
                obj.__class__
            )

    config = {
        "module": module,
        "class_name": class_name,
        "config": inner_config,
        "registered_name": registered_name,
    }
    get_build_and_compile_config(obj, config)
    record_object_after_serialization(obj, config)
    return config


def get_build_and_compile_config(obj, config):
    if hasattr(obj, "get_build_config"):
        build_config = obj.get_build_config()
        if build_config is not None:
            config["build_config"] = serialize_dict(build_config)
    if hasattr(obj, "get_compile_config"):
        compile_config = obj.get_compile_config()
        if compile_config is not None:
            config["compile_config"] = serialize_dict(compile_config)
    return


def serialize_with_public_class(cls, inner_config=None):
    """Serializes classes from public Keras API or object registration.
144:    if isinstance(obj, (list, tuple)):
146:        return tuple(config_arr) if isinstance(obj, tuple) else config_arr
513:    if isinstance(config, (list, tuple)):
663:        return obj._deserialize(tuple(inner_config))
def standardize_tuple(value, n, name, allow_zero=False):
    """Transforms non-negative/positive integer/integers into an integer tuple.

    Args:
        value: int or iterable of ints. The value to validate and convert.
        n: int. The size of the tuple to be returned.
        name: string. The name of the argument being validated, e.g. "strides"
            or "kernel_size". This is only used to format error messages.
        allow_zero: bool, defaults to False. A ValueError will raised if zero is
            received and this param is False.

    Returns:
        A tuple of n integers.
    """
    error_msg = (
        f"The `{name}` argument must be a tuple of {n} integers. "
        f"Received {name}={value}"
    )

    if isinstance(value, int):
        value_tuple = (value,) * n
    else:
        try:
            value_tuple = tuple(value)
        except TypeError:
            raise ValueError(error_msg)
        if len(value_tuple) != n:
            raise ValueError(error_msg)
        for single_value in value_tuple:
            try:
                int(single_value)
            except (ValueError, TypeError):
                error_msg += (
                    f"including element {single_value} of "
                    f"type {type(single_value)}"
                )
                raise ValueError(error_msg)

    if allow_zero:
        unqualified_values = {v for v in value_tuple if v < 0}
        req_msg = ">= 0"
    else:
        unqualified_values = {v for v in value_tuple if v <= 0}
        req_msg = "> 0"

    if unqualified_values:
        error_msg += (
            f", including values {unqualified_values}"
            f" that do not satisfy `value {req_msg}`"
        )
        raise ValueError(error_msg)

    return value_tuple


def standardize_padding(value, allow_causal=False):
    if isinstance(value, (list, tuple)):
        return value
    padding = value.lower()
    if allow_causal:
        allowed_values = {"valid", "same", "causal"}
    else:
        allowed_values = {"valid", "same"}
    if padding not in allowed_values:
        raise ValueError(
            "The `padding` argument must be a list/tuple or one of "
            f"{allowed_values}. "
            f"Received: {padding}"
        )
    return padding


def validate_string_arg(
    value,
    allowable_strings,
    caller_name,
    arg_name,
    allow_none=False,
    allow_callables=False,
):
    """Validates the correctness of a string-based arg."""
    if allow_none and value is None:
        return
    elif allow_callables and callable(value):
        return
    elif isinstance(value, str) and value in allowable_strings:
        return
    raise ValueError(
        f"Unkown value for `{arg_name}` argument of {caller_name}. "
        f"Allowed values are: {allowable_strings}. Received: "
        f"{arg_name}={value}"
    )
keras/layers/preprocessing/discretization_test.py:106:        model.save(fpath)
keras/layers/preprocessing/discretization_test.py:107:        model = saving_api.load_model(fpath)
keras/layers/preprocessing/discretization_test.py:125:        model.save(fpath)
keras/layers/preprocessing/discretization_test.py:126:        model = saving_api.load_model(fpath)
keras/layers/preprocessing/feature_space_test.py:508:        fs.save(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:509:        fs = saving_api.load_model(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:513:        fs.save(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:527:        fs = saving_api.load_model(temp_filepath)
keras/layers/preprocessing/hashing_test.py:12:from keras.saving import load_model
keras/layers/preprocessing/hashing_test.py:357:        model.save(output_path)
keras/layers/preprocessing/hashing_test.py:358:        loaded_model = load_model(output_path)
keras/layers/preprocessing/index_lookup_test.py:383:        model.save(path)
keras/layers/preprocessing/index_lookup_test.py:384:        model = saving_api.load_model(path)
keras/layers/preprocessing/index_lookup_test.py:399:        model.save(path)
keras/layers/preprocessing/index_lookup_test.py:400:        model = saving_api.load_model(path)
        if not isinstance(x1, np.ndarray):
            x1 = backend.convert_to_numpy(x1)
        if not isinstance(x2, np.ndarray):
            x2 = backend.convert_to_numpy(x2)
        np.testing.assert_almost_equal(x1, x2, decimal=decimal)

    def assertAllEqual(self, x1, x2, msg=None):
        self.assertEqual(len(x1), len(x2), msg=msg)
        for e1, e2 in zip(x1, x2):
            if isinstance(e1, (list, tuple)) or isinstance(e2, (list, tuple)):
                self.assertAllEqual(e1, e2, msg=msg)
            else:
                e1 = backend.convert_to_numpy(e1)
                e2 = backend.convert_to_numpy(e2)
                self.assertEqual(e1, e2, msg=msg)

    def assertLen(self, iterable, expected_len, msg=None):
        self.assertEqual(len(iterable), expected_len, msg=msg)

    def run_class_serialization_test(self, instance, custom_objects=None):
        from keras.saving import custom_object_scope
        from keras.saving import deserialize_keras_object
        from keras.saving import serialize_keras_object

        # get_config roundtrip
        cls = instance.__class__
        config = instance.get_config()
        config_json = json.dumps(config, sort_keys=True, indent=4)
        ref_dir = dir(instance)[:]
        with custom_object_scope(custom_objects):
            revived_instance = cls.from_config(config)
        revived_config = revived_instance.get_config()
        revived_config_json = json.dumps(
            revived_config, sort_keys=True, indent=4
        )
        self.assertEqual(config_json, revived_config_json)
        self.assertEqual(set(ref_dir), set(dir(revived_instance)))

        # serialization roundtrip
        serialized = serialize_keras_object(instance)
        serialized_json = json.dumps(serialized, sort_keys=True, indent=4)
        with custom_object_scope(custom_objects):
            revived_instance = deserialize_keras_object(
                json.loads(serialized_json)
            )
        revived_config = revived_instance.get_config()
        revived_config_json = json.dumps(
            revived_config, sort_keys=True, indent=4
        )
        self.assertEqual(config_json, revived_config_json)
        new_dir = dir(revived_instance)[:]
        for lst in [ref_dir, new_dir]:
            if "__annotations__" in lst:
                lst.remove("__annotations__")
        self.assertEqual(set(ref_dir), set(new_dir))
        return revived_instance

    def run_layer_test(
        self,
        layer_cls,
        init_kwargs,
        input_shape=None,
        input_dtype="float32",
        input_sparse=False,
        input_data=None,
        call_kwargs=None,
        expected_output_shape=None,
        expected_output_dtype=None,
        expected_output_sparse=False,
        expected_output=None,
        expected_num_trainable_weights=None,
        expected_num_non_trainable_weights=None,
        expected_num_non_trainable_variables=None,
        expected_num_seed_generators=None,
        expected_num_losses=None,
        supports_masking=None,
        expected_mask_shape=None,
        custom_objects=None,
        run_training_check=True,
        run_mixed_precision_check=True,
    ):
        """Run basic checks on a layer.

        Args:
            layer_cls: The class of the layer to test.
            init_kwargs: Dict of arguments to be used to
                instantiate the layer.
            input_shape: Shape tuple (or list/dict of shape tuples)
                to call the layer on.
            input_dtype: Corresponding input dtype.
            input_sparse: Whether the input is a sparse tensor (this requires
                the backend to support sparse tensors).
            input_data: Tensor (or list/dict of tensors)
                to call the layer on.
            call_kwargs: Dict of arguments to use when calling the
                layer (does not include the first input tensor argument)
            expected_output_shape: Shape tuple
                (or list/dict of shape tuples)
                expected as output.
            expected_output_dtype: dtype expected as output.
            expected_output_sparse: Whether the output is expected to be sparse
                (this requires the backend to support sparse tensors).
            expected_output: Expected output tensor -- only
                to be specified if input_data is provided.
            expected_num_trainable_weights: Expected number
                of trainable weights of the layer once built.
            expected_num_non_trainable_weights: Expected number
                of non-trainable weights of the layer once built.
            expected_num_seed_generators: Expected number of
                SeedGenerators objects of the layer once built.
            expected_num_losses: Expected number of loss tensors
                produced when calling the layer.
            supports_masking: If True, will check that the layer
                supports masking.
            expected_mask_shape: Expected mask shape tuple
                returned by compute_mask() (only supports 1 shape).
c71ae2fef Text Vectorization Preprocessing Layer - Fixes (#19028)
36195fb3a Remove spurious print statement. (#18750)
b6df54957 Fix code format.
60b2d33b1 Minor fixes
b9be76a13 Convert Keras Core to Keras 3.
ac9aadc47 Clearing existing files
d896685b5 Merge pull request #17595 from egurnick:egurnick/doc-fixes
a63bef2ac Move new saving APIs (for subclass implementers) to public.

~~~

#### 5. bash

~~~
cd /testbed && cat ~/.keras/keras.json; echo $KERAS_BACKEND; cat > /tmp/r.py <<'E'
import numpy as np, tensorflow as tf, keras
texts=np.array(['foo bar','bar baz','baz bada boom'])
m=keras.Sequential([keras.layers.Input(dtype=tf.string,shape=(1,)),keras.layers.TextVectorization(ngrams=(1,2))])
m.layers[0].adapt(texts)
x=tf.constant(texts)[:,None]
print(m(x))
m.save('/tmp/model.keras')
print(keras.saving.load_model('/tmp/model.keras')(x))
E
PYTHONPATH=. python /tmp/r.py 2>&1 | tail -30; python -m pytest -q keras/layers/preprocessing/text_vectorization_test.py 2>&1 | tail -5
~~~

**Result 5**

~~~
exit code 0, 7.6s
{
    "floatx": "float32",
    "epsilon": 1e-07,
    "backend": "tensorflow",
    "image_data_format": "channels_last"
}
2026-12-23 11:20:05.787793: W tensorflow/stream_executor/platform/default/dso_loader.cc:64] Could not load dynamic library 'libcudart.so.11.0'; dlerror: libcudart.so.11.0: cannot open shared object file: No such file or directory
2026-12-23 11:20:05.788572: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
2026-12-23 11:20:07.995229: W tensorflow/stream_executor/platform/default/dso_loader.cc:64] Could not load dynamic library 'libcuda.so.1'; dlerror: libcuda.so.1: cannot open shared object file: No such file or directory
2026-12-23 11:20:07.995473: W tensorflow/stream_executor/cuda/cuda_driver.cc:269] failed call to cuInit: UNKNOWN ERROR (303)
2026-12-23 11:20:07.995637: I tensorflow/stream_executor/cuda/cuda_diagnostics.cc:156] kernel driver does not appear to be running on this host (c5337b0f7ea0): /proc/driver/nvidia/version does not exist
2026-12-23 11:20:08.003674: I tensorflow/core/platform/cpu_feature_guard.cc:193] This TensorFlow binary is optimized with oneAPI Deep Neural Network Library (oneDNN) to use the following CPU instructions in performance-critical operations:  AVX2 FMA
To enable them in other operations, rebuild TensorFlow with the appropriate compiler flags.
tf.Tensor(
[[ 5  3  4  0  0]
 [ 3  2  8  0  0]
 [ 2 10  6  7  9]], shape=(3, 5), dtype=int64)
Traceback (most recent call last):
  File "/tmp/r.py", line 8, in <module>
    print(keras.saving.load_model('/tmp/model.keras')(x))
  File "/testbed/keras/saving/saving_api.py", line 176, in load_model
    return saving_lib.load_model(
  File "/testbed/keras/saving/saving_lib.py", line 155, in load_model
    model = deserialize_keras_object(
  File "/testbed/keras/saving/serialization_lib.py", line 711, in deserialize_keras_object
    instance = cls.from_config(inner_config)
  File "/testbed/keras/models/sequential.py", line 332, in from_config
    layer = serialization_lib.deserialize_keras_object(
  File "/testbed/keras/saving/serialization_lib.py", line 711, in deserialize_keras_object
    instance = cls.from_config(inner_config)
  File "/testbed/keras/layers/preprocessing/text_vectorization.py", line 495, in from_config
    return cls(**config)
  File "/testbed/keras/layers/preprocessing/text_vectorization.py", line 289, in __init__
    raise ValueError(
ValueError: `ngrams` must be None, an integer, or a tuple of integers. Received: ngrams=[1, 2]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_set_vocabulary PASSED [ 77%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tf_as_first_sequential_layer PASSED [ 88%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tf_data_compatibility PASSED [100%]

========================= 8 passed, 1 skipped in 0.64s =========================

~~~

**Assistant**

~~~
The bug reproduces: `.keras` files store config as JSON, so the tuple comes back as a list. I'll write the tests first.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/keras/layers/preprocessing/text_vectorization_test.py",
 "old": "import numpy as np\nimport pytest\nimport tensorflow as tf\nfrom tensorflow import data as tf_data\n\nfrom keras import backend\nfrom keras import layers\nfrom keras import models\nfrom keras import testing\n",
 "new": "import os\n\nimport numpy as np\nimport pytest\nimport tensorflow as tf\nfrom tensorflow import data as tf_data\n\nfrom keras import backend\nfrom keras import layers\nfrom keras import models\nfrom keras import saving\nfrom keras import testing\n"
}
~~~

**Result 6**

~~~
Edited /testbed/keras/layers/preprocessing/text_vectorization_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/keras/layers/preprocessing/text_vectorization_test.py",
 "old": "        self.run_class_serialization_test(layer)\n\n    def test_adapt_flow(self):",
 "new": "        self.run_class_serialization_test(layer)\n\n    def test_config_with_ngrams(self):\n        for ngrams in (None, 2, (2,), (1, 2), (1, 3)):\n            layer = layers.TextVectorization(\n                ngrams=ngrams, vocabulary=[\"foo\", \"bar\", \"foo bar\"]\n            )\n            revived = self.run_class_serialization_test(layer)\n            self.assertEqual(revived.get_config()[\"ngrams\"], ngrams)\n\n    def test_ngrams_list_matches_tuple(self):\n        kwargs = {\"vocabulary\": [\"foo\", \"bar\", \"foo bar\"]}\n        from_tuple = layers.TextVectorization(ngrams=(1, 2), **kwargs)\n        from_list = layers.TextVectorization(ngrams=[1, 2], **kwargs)\n        input_data = [[\"foo bar\"], [\"bar\"]]\n        expected = np.array([[2, 3, 4], [3, 0, 0]])\n        self.assertAllClose(from_tuple(input_data), expected)\n        self.assertAllClose(from_list(input_data), expected)\n\n    def test_invalid_ngrams(self):\n        for ngrams in (\"2\", 1.5, (1, \"2\"), [1, \"2\"], [1, None], {1: 2}):\n            with self.assertRaisesRegex(ValueError, \"`ngrams` must be None\"):\n                layers.TextVectorization(ngrams=ngrams)\n\n    @pytest.mark.skipif(\n        backend.backend() != \"tensorflow\", reason=\"Requires string tensors.\"\n    )\n    def test_save_load_with_ngrams_flow(self):\n        input_data = np.array([\"foo bar\", \"bar baz\", \"baz bada boom\"])\n        for ngrams in (None, 2, (1, 2), (2,)):\n            model = models.Sequential(\n                [\n                    layers.Input(dtype=tf.string, shape=(1,)),\n                    layers.TextVectorization(ngrams=ngrams),\n                ]\n            )\n            model.layers[0].adapt(input_data)\n            output = model(input_data)\n            if ngrams == (1, 2):\n                self.assertAllClose(\n                    output,\n                    [[5, 3, 4, 0, 0], [3, 2, 8, 0, 0], [2, 10, 6, 7, 9]],\n                )\n            path = os.path.join(self.get_temp_dir(), \"model.keras\")\n            model.save(path)\n            revived = saving.load_model(path)\n            self.assertAllClose(revived(input_data), output)\n\n    def test_adapt_flow(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/keras/layers/preprocessing/text_vectorization_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed && python -m pytest -q keras/layers/preprocessing/text_vectorization_test.py 2>&1 | grep -E "^E  |PASS|FAIL|passed|failed"
~~~

**Result 8**

~~~
exit code 0, 3.7s
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_adapt_flow PASSED [  7%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_config PASSED [ 15%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_config_with_ngrams FAILED [ 23%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_fixed_vocabulary PASSED [ 30%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_invalid_ngrams PASSED [ 38%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_ngrams_list_matches_tuple FAILED [ 46%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_ragged_tensor PASSED [ 53%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_ragged_tensor_output_length PASSED [ 61%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_save_load_with_ngrams_flow FAILED [ 76%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_set_vocabulary PASSED [ 84%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tf_as_first_sequential_layer PASSED [ 92%]
keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tf_data_compatibility PASSED [100%]
=================================== FAILURES ===================================
E           ValueError: `ngrams` must be None, an integer, or a tuple of integers. Received: ngrams=[2]
E           ValueError: `ngrams` must be None, an integer, or a tuple of integers. Received: ngrams=[1, 2]
E           ValueError: `ngrams` must be None, an integer, or a tuple of integers. Received: ngrams=[1, 2]
FAILED keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_config_with_ngrams
FAILED keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_ngrams_list_matches_tuple
FAILED keras/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_save_load_with_ngrams_flow
==================== 3 failed, 9 passed, 1 skipped in 0.77s ====================

~~~

**Assistant**

~~~
All three fail for the issue's reason. Next is the fix in `__init__`, as the issue suggests.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/keras/layers/preprocessing/text_vectorization.py",
 "old": "        # 'ngrams' must be one of (None, int, tuple(int))\n        if not (",
 "new": "        # 'ngrams' must be one of (None, int, tuple(int)). Tuples become lists\n        # when the config is saved as JSON, so lists are converted back.\n        if isinstance(ngrams, list):\n            ngrams = tuple(ngrams)\n        if not ("
}
~~~

**Result 9**

~~~
Edited /testbed/keras/layers/preprocessing/text_vectorization.py (1 replacement(s)).
~~~

#### 10. bash

~~~
cd /testbed && python -m pytest -q keras/layers/preprocessing keras/saving 2>&1 | grep -E "^E  |FAIL|passed|failed"; PYTHONPATH=. python /tmp/r.py 2>&1 | tail -8; KERAS_BACKEND=jax python -m pytest -q keras/layers/preprocessing/text_vectorization_test.py 2>&1 | tail -4; git stash list; git diff keras/layers/preprocessing/text_vectorization.py; black --check --line-length 80 keras/layers/preprocessing/text_vectorization*.py
~~~

**Result 10**

~~~
exit code 127, 16.7s
keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_functional_api_sync_processing FAILED [ 12%]
keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_tf_data_async_processing FAILED [ 15%]
keras/layers/preprocessing/random_zoom_test.py::RandomZoomTest::test_connect_with_flatten FAILED [ 56%]
keras/saving/saving_api_test.py::LoadModelTests::test_basic_load_bfloat16 FAILED [ 75%]
keras/saving/saving_api_test.py::LoadWeightsTests::test_load_keras_weights_bfloat16_bfloat16 FAILED [ 79%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_arg FAILED     [ 85%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_functional FAILED [ 86%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_sequential FAILED [ 86%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_functional FAILED [ 87%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_sequential FAILED [ 87%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed FAILED [ 87%]
keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed_functional FAILED [ 88%]
keras/saving/saving_lib_test.py::SavingTest::test_saved_module_paths_and_class_names FAILED [ 92%]
keras/saving/saving_lib_test.py::SavingTest::test_saving_custom_assets_and_variables FAILED [ 92%]
=================================== FAILURES ===================================
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           ValueError: A total of 1 objects could not be loaded. Example error message for object <Dense name=dense, built=True>:
E
E           Cannot cast array data from dtype(bfloat16) to dtype(bfloat16) according to the rule 'unsafe'
E
E           List of objects that could not be loaded:
E           [<Dense name=dense, built=True>]
E           ValueError: A total of 1 objects could not be loaded. Example error message for object <Dense name=dense_1, built=True>:
E
E           Cannot cast array data from dtype(bfloat16) to dtype(bfloat16) according to the rule 'unsafe'
E
E           List of objects that could not be loaded:
E           [<Dense name=dense_1, built=True>]
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
E           AttributeError: 'str' object has no attribute 'base_dtype'
FAILED keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_functional_api_sync_processing
FAILED keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_tf_data_async_processing
FAILED keras/layers/preprocessing/random_zoom_test.py::RandomZoomTest::test_connect_with_flatten
FAILED keras/saving/saving_api_test.py::LoadModelTests::test_basic_load_bfloat16
FAILED keras/saving/saving_api_test.py::LoadWeightsTests::test_load_keras_weights_bfloat16_bfloat16
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_arg - Attrib...
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_sequential
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_sequential
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_saved_module_paths_and_class_names
FAILED keras/saving/saving_lib_test.py::SavingTest::test_saving_custom_assets_and_variables
============ 14 failed, 266 passed, 2 skipped, 1 xpassed in 10.19s =============
tf.Tensor(
[[ 5  3  4  0  0]
 [ 3  2  8  0  0]
 [ 2 10  6  7  9]], shape=(3, 5), dtype=int64)
tf.Tensor(
[[ 5  3  4  0  0]
 [ 3  2  8  0  0]
 [ 2 10  6  7  9]], shape=(3, 5), dtype=int64)
    from keras.backend.jax import core
keras/backend/jax/core.py:3: in <module>
    import jax
E   ModuleNotFoundError: No module named 'jax'
diff --git a/keras/layers/preprocessing/text_vectorization.py b/keras/layers/preprocessing/text_vectorization.py
index 2e1fa4633..ecbca59e6 100644
--- a/keras/layers/preprocessing/text_vectorization.py
+++ b/keras/layers/preprocessing/text_vectorization.py
@@ -279,7 +279,10 @@ class TextVectorization(Layer):
             arg_name="output_mode",
         )

-        # 'ngrams' must be one of (None, int, tuple(int))
+        # 'ngrams' must be one of (None, int, tuple(int)). Tuples become lists
+        # when the config is saved as JSON, so lists are converted back.
+        if isinstance(ngrams, list):
+            ngrams = tuple(ngrams)
         if not (
             ngrams is None
             or isinstance(ngrams, int)
/bin/bash: line 1: black: command not found

~~~

**Assistant**

~~~
The issue's scenario now works. The 14 failures look like environment problems (old TF, bfloat16), so I'll check them against an unmodified copy of HEAD.
~~~

#### 11. bash

~~~
cd /testbed && mkdir /tmp/base && git archive HEAD | tar -x -C /tmp/base && cd /tmp/base && PYTHONPATH=/tmp/base python -c 'import keras; print(keras.__file__)' 2>/dev/null; PYTHONPATH=/tmp/base python -m pytest -q keras/layers/preprocessing keras/saving 2>&1 | grep -E "^FAILED|passed|failed" | cut -c1-140; cd /testbed; git status --short; awk 'length>80' keras/layers/preprocessing/text_vectorization*.py
~~~

**Result 11**

~~~
exit code 0, 13.5s
/tmp/base/keras/__init__.py
FAILED keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_functional_api_sync_processing
FAILED keras/layers/preprocessing/feature_space_test.py::FeatureSpaceTest::test_tf_data_async_processing
FAILED keras/layers/preprocessing/random_zoom_test.py::RandomZoomTest::test_connect_with_flatten
FAILED keras/saving/saving_api_test.py::LoadModelTests::test_basic_load_bfloat16
FAILED keras/saving/saving_api_test.py::LoadWeightsTests::test_load_keras_weights_bfloat16_bfloat16
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_arg - Attrib...
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_basic_sequential
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_custom_sequential
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed
FAILED keras/saving/saving_lib_test.py::SavingTest::test_compile_preserved_subclassed_functional
FAILED keras/saving/saving_lib_test.py::SavingTest::test_saved_module_paths_and_class_names
FAILED keras/saving/saving_lib_test.py::SavingTest::test_saving_custom_assets_and_variables
============= 14 failed, 262 passed, 2 skipped, 1 xpassed in 8.24s =============
 M keras/layers/preprocessing/text_vectorization.py
 M keras/layers/preprocessing/text_vectorization_test.py
?? normal_model.weights.h5

~~~

#### 12. bash

~~~
cd /testbed && grep -rn "normal_model.weights" keras | head -3; ls -l normal_model.weights.h5 /tmp/base/normal_model.weights.h5; rm -r normal_model.weights.h5 /tmp/base /tmp/r.py /tmp/model.keras; git status --short
~~~

**Result 12**

~~~
exit code 0, 0.2s
/bin/grep: keras/saving/__pycache__/saving_lib_test.cpython-39-pytest-8.4.1.pyc: binary file matches
keras/saving/saving_lib_test.py:812:        temp_filepath = "normal_model.weights.h5"
-rw-r--r-- 1 root root 6488 Dec 23 11:21 /tmp/base/normal_model.weights.h5
-rw-r--r-- 1 root root 6488 Dec 23 11:20 normal_model.weights.h5
 M keras/layers/preprocessing/text_vectorization.py
 M keras/layers/preprocessing/text_vectorization_test.py

~~~

**Assistant**

~~~
Models containing a `TextVectorization` layer with tuple `ngrams` now save and load without the `ValueError`. With the issue's example, the reloaded model gives the same output as the original, and it matches the values in the issue.

**Cause:** `.keras` files store the layer config as JSON, which turns the tuple `(1, 2)` into the list `[1, 2]`. The layer's `__init__` accepted only tuples, so it rejected its own saved config.

**Fix:** in `keras/layers/preprocessing/text_vectorization.py`, `__init__` now converts a list of `ngrams` to a tuple before checking it, as the issue suggested. This covers `load_model`, `from_config` and passing a list directly. Invalid values such as `[1, "2"]`, `1.5` or `"2"` still raise the same error. I searched for the same tuple-only check in other layers and found none on their constructor arguments.

**Tests added in `text_vectorization_test.py`:**
- the issue's save and load example, also run with `None`, an integer and a one-element tuple
- config round trips for the same kinds of values
- a list giving the same output as a tuple
- invalid values still being rejected

The first three failed before the fix, and all of them pass now.

**Test results:** in the full preprocessing and saving test folders, 14 tests fail, and the same 14 fail on an unmodified copy of the repository. I ran everything on the TensorFlow backend only, because JAX isn't installed here. `black` isn't installed either, so I only checked line lengths.
~~~

Session completed.
