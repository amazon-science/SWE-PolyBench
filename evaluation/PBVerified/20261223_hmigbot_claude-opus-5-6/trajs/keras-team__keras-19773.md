# keras-team__keras-19773

Local evaluation result: resolved.

Submitted patch SHA-256: `d0aaa48f1676d6590e36ec2edc426212542f464529983a983abb99b1218172a0`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; sed -n 180,420p keras/src/layers/preprocessing/string_lookup.py; cat keras/src/layers/preprocessing/string_lookup_test.py; ls keras/src/layers/preprocessing
~~~

**Result 1**

~~~
exit code 0, 0.4s
a243d91e4 StringLookup layer can now take tf.SparseTensors as input. (#19764)
510d406be Fix `dtype` serialization (#19752)
490b1f013 Give an error message with a description of the fix if a generator yields a tensor of unexpected shape. (#19758)
    value.

    **One-hot output**

    Configure the layer with `output_mode='one_hot'`. Note that the first
    `num_oov_indices` dimensions in the ont_hot encoding represent OOV values.

    >>> vocab = ["a", "b", "c", "d"]
    >>> data = ["a", "b", "c", "d", "z"]
    >>> layer = StringLookup(vocabulary=vocab, output_mode='one_hot')
    >>> layer(data)
    array([[0., 1., 0., 0., 0.],
           [0., 0., 1., 0., 0.],
           [0., 0., 0., 1., 0.],
           [0., 0., 0., 0., 1.],
           [1., 0., 0., 0., 0.]], dtype=int64)

    **Multi-hot output**

    Configure the layer with `output_mode='multi_hot'`. Note that the first
    `num_oov_indices` dimensions in the multi_hot encoding represent OOV values.

    >>> vocab = ["a", "b", "c", "d"]
    >>> data = [["a", "c", "d", "d"], ["d", "z", "b", "z"]]
    >>> layer = StringLookup(vocabulary=vocab, output_mode='multi_hot')
    >>> layer(data)
    array([[0., 1., 0., 1., 1.],
           [1., 0., 1., 0., 1.]], dtype=int64)

    **Token count output**

    Configure the layer with `output_mode='count'`. As with multi_hot output,
    the first `num_oov_indices` dimensions in the output represent OOV values.

    >>> vocab = ["a", "b", "c", "d"]
    >>> data = [["a", "c", "d", "d"], ["d", "z", "b", "z"]]
    >>> layer = StringLookup(vocabulary=vocab, output_mode='count')
    >>> layer(data)
    array([[0., 1., 0., 1., 2.],
           [2., 0., 1., 0., 1.]], dtype=int64)

    **TF-IDF output**

    Configure the layer with `output_mode="tf_idf"`. As with multi_hot output,
    the first `num_oov_indices` dimensions in the output represent OOV values.

    Each token bin will output `token_count * idf_weight`, where the idf weights
    are the inverse document frequency weights per token. These should be
    provided along with the vocabulary. Note that the `idf_weight` for OOV
    values will default to the average of all idf weights passed in.

    >>> vocab = ["a", "b", "c", "d"]
    >>> idf_weights = [0.25, 0.75, 0.6, 0.4]
    >>> data = [["a", "c", "d", "d"], ["d", "z", "b", "z"]]
    >>> layer = StringLookup(output_mode="tf_idf")
    >>> layer.set_vocabulary(vocab, idf_weights=idf_weights)
    >>> layer(data)
    array([[0.  , 0.25, 0.  , 0.6 , 0.8 ],
           [1.0 , 0.  , 0.75, 0.  , 0.4 ]], dtype=float32)

    To specify the idf weights for oov values, you will need to pass the entire
    vocabulary including the leading oov token.

    >>> vocab = ["[UNK]", "a", "b", "c", "d"]
    >>> idf_weights = [0.9, 0.25, 0.75, 0.6, 0.4]
    >>> data = [["a", "c", "d", "d"], ["d", "z", "b", "z"]]
    >>> layer = StringLookup(output_mode="tf_idf")
    >>> layer.set_vocabulary(vocab, idf_weights=idf_weights)
    >>> layer(data)
    array([[0.  , 0.25, 0.  , 0.6 , 0.8 ],
           [1.8 , 0.  , 0.75, 0.  , 0.4 ]], dtype=float32)

    When adapting the layer in `"tf_idf"` mode, each input sample will be
    considered a document, and IDF weight per token will be calculated as
    `log(1 + num_documents / (1 + token_document_count))`.

    **Inverse lookup**

    This example demonstrates how to map indices to strings using this layer.
    (You can also use `adapt()` with `inverse=True`, but for simplicity we'll
    pass the vocab in this example.)

    >>> vocab = ["a", "b", "c", "d"]
    >>> data = [[1, 3, 4], [4, 0, 2]]
    >>> layer = StringLookup(vocabulary=vocab, invert=True)
    >>> layer(data)
    array([[b'a', b'c', b'd'],
           [b'd', b'[UNK]', b'b']], dtype=object)

    Note that the first index correspond to the oov token by default.


    **Forward and inverse lookup pairs**

    This example demonstrates how to use the vocabulary of a standard lookup
    layer to create an inverse lookup layer.

    >>> vocab = ["a", "b", "c", "d"]
    >>> data = [["a", "c", "d"], ["d", "z", "b"]]
    >>> layer = StringLookup(vocabulary=vocab)
    >>> i_layer = StringLookup(vocabulary=vocab, invert=True)
    >>> int_data = layer(data)
    >>> i_layer(int_data)
    array([[b'a', b'c', b'd'],
           [b'd', b'[UNK]', b'b']], dtype=object)

    In this example, the input value `"z"` resulted in an output of `"[UNK]"`,
    since 1000 was not in the vocabulary - it got represented as an OOV, and all
    OOV values are returned as `"[UNK]"` in the inverse layer. Also, note that
    for the inverse to work, you must have already set the forward layer
    vocabulary either directly or via `adapt()` before calling
    `get_vocabulary()`.
    """

    def __init__(
        self,
        max_tokens=None,
        num_oov_indices=1,
        mask_token=None,
        oov_token="[UNK]",
        vocabulary=None,
        idf_weights=None,
        invert=False,
        output_mode="int",
        pad_to_max_tokens=False,
        sparse=False,
        encoding="utf-8",
        name=None,
        **kwargs,
    ):
        if not tf.available:
            raise ImportError(
                "Layer StringLookup requires TensorFlow. "
                "Install it via `pip install tensorflow`."
            )
        if sparse and backend.backend() != "tensorflow":
            raise ValueError(
                "`sparse=True` can only be used with the " "TensorFlow backend."
            )
        super().__init__(
            max_tokens=max_tokens,
            num_oov_indices=num_oov_indices,
            mask_token=mask_token,
            oov_token=oov_token,
            vocabulary=vocabulary,
            idf_weights=idf_weights,
            invert=invert,
            output_mode=output_mode,
            pad_to_max_tokens=pad_to_max_tokens,
            sparse=sparse,
            name=name,
            vocabulary_dtype="string",
            **kwargs,
        )
        self.encoding = encoding
        self._convert_input_args = False
        self._allow_non_tensor_positional_args = True
        self.supports_jit = False

    def adapt(self, data, steps=None):
        """Computes a vocabulary of integer terms from tokens in a dataset.

        Calling `adapt()` on a `StringLookup` layer is an alternative to passing
        in a precomputed vocabulary on construction via the `vocabulary`
        argument. A `StringLookup` layer should always be either adapted over a
        dataset or supplied with a vocabulary.

        During `adapt()`, the layer will build a vocabulary of all string tokens
        seen in the dataset, sorted by occurrence count, with ties broken by
        sort order of the tokens (high to low). At the end of `adapt()`, if
        `max_tokens` is set, the vocabulary will be truncated to `max_tokens`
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
        super().adapt(data, steps=steps)

    # Overridden methods from IndexLookup.
    def _tensor_vocab_to_numpy(self, vocabulary):
        vocabulary = vocabulary.numpy()
        return np.array(
            [tf.compat.as_text(x, self.encoding) for x in vocabulary]
        )

    def get_config(self):
        config = {"encoding": self.encoding}
        base_config = super().get_config()
        # There is only one valid dtype for strings, so we don't expose this.
        del base_config["vocabulary_dtype"]
        return {**base_config, **config}

    def call(self, inputs):
        if isinstance(inputs, (tf.Tensor, tf.RaggedTensor, tf.SparseTensor)):
            tf_inputs = True
        else:
            tf_inputs = False
            if not isinstance(inputs, (np.ndarray, list, tuple)):
                inputs = tf.convert_to_tensor(backend.convert_to_numpy(inputs))
        outputs = super().call(inputs)
        if not tf_inputs:
            outputs = backend_utils.convert_tf_tensor(outputs)
        return outputs
import numpy as np
import pytest
from tensorflow import data as tf_data

from keras.src import backend
from keras.src import layers
from keras.src import testing


class StringLookupTest(testing.TestCase):
    # TODO: increase coverage. Most features aren't being tested.

    def test_config(self):
        layer = layers.StringLookup(
            output_mode="int",
            vocabulary=["a", "b", "c"],
            oov_token="[OOV]",
            mask_token="[MASK]",
        )
        self.run_class_serialization_test(layer)

    def test_adapt_flow(self):
        layer = layers.StringLookup(
            output_mode="int",
        )
        layer.adapt(["a", "a", "a", "b", "b", "c"])
        input_data = ["b", "c", "d"]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([2, 3, 0]))

    def test_fixed_vocabulary(self):
        layer = layers.StringLookup(
            output_mode="int",
            vocabulary=["a", "b", "c"],
        )
        input_data = ["b", "c", "d"]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([2, 3, 0]))

    @pytest.mark.skipif(
        not backend.backend() == "tensorflow", reason="Requires tf.SparseTensor"
    )
    def test_sparse_inputs(self):
        import tensorflow as tf

        layer = layers.StringLookup(
            output_mode="int",
            vocabulary=["a", "b", "c"],
        )
        input_data = tf.SparseTensor(
            indices=[[0, 0], [1, 1], [2, 2]],
            values=["b", "c", "d"],
            dense_shape=(3, 3),
        )
        output = layer(input_data)
        self.assertIsInstance(output, tf.SparseTensor)
        self.assertAllClose(output, np.array([[2, 0, 0], [0, 3, 0], [0, 0, 0]]))
        self.assertAllClose(output.values, np.array([2, 3, 0]))

    def test_set_vocabulary(self):
        layer = layers.StringLookup(
            output_mode="int",
        )
        layer.set_vocabulary(["a", "b", "c"])
        input_data = ["b", "c", "d"]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([2, 3, 0]))

    def test_tf_data_compatibility(self):
        layer = layers.StringLookup(
            output_mode="int",
            vocabulary=["a", "b", "c"],
        )
        input_data = ["b", "c", "d"]
        ds = tf_data.Dataset.from_tensor_slices(input_data).batch(3).map(layer)
        for output in ds.take(1):
            output = output.numpy()
        self.assertAllClose(output, np.array([2, 3, 0]))
__init__.py
audio_preprocessing.py
audio_preprocessing_test.py
category_encoding.py
category_encoding_test.py
center_crop.py
center_crop_test.py
discretization.py
discretization_test.py
feature_space.py
feature_space_test.py
hashed_crossing.py
hashed_crossing_test.py
hashing.py
hashing_test.py
index_lookup.py
index_lookup_test.py
integer_lookup.py
integer_lookup_test.py
normalization.py
normalization_test.py
random_brightness.py
random_brightness_test.py
random_contrast.py
random_contrast_test.py
random_crop.py
random_crop_test.py
random_flip.py
random_flip_test.py
random_rotation.py
random_rotation_test.py
random_translation.py
random_translation_test.py
random_zoom.py
random_zoom_test.py
rescaling.py
rescaling_test.py
resizing.py
resizing_test.py
string_lookup.py
string_lookup_test.py
text_vectorization.py
text_vectorization_test.py
tf_data_layer.py

~~~

#### 2. bash

~~~
cd /testbed; sed -n 60,560p keras/src/layers/preprocessing/index_lookup.py; grep -n "tensor_vocab_to_numpy\|encoding" -r keras/src/layers/preprocessing/*.py
~~~

**Result 2**

~~~
exit code 0, 0.2s
            - `"one_hot"`: Encodes each individual element in the input into an
                array the same size as the vocabulary, containing a 1
                at the element index. If the last dimension is size 1,
                will encode on that dimension.
                If the last dimension is not size 1,
                will append a new dimension for the encoded output.
            - `"multi_hot"`: Encodes each sample in the input into
                a single array the same size as the vocabulary,
                containing a 1 for each vocabulary term present in the sample.
                Treats the last dimension as the sample dimension,
                if input shape is `(..., sample_length)`, output shape will
                be `(..., num_tokens)`.
            - `"count"`: As `"multi_hot"`, but the int array contains a count
                of the number of times the token at that index appeared
                in the sample.
            - `"tf_idf"`: As `"multi_hot"`, but the TF-IDF algorithm
                is applied to find the value in each token slot.
            Defaults to `"int"`.
        pad_to_max_tokens: Only valid when `output_mode` is `"multi_hot"`,
            `"count"`, or `"tf_idf"`. If `True`, the output will have its
            feature axis padded to `max_tokens` even if the number
            of unique tokens in the vocabulary is less than max_tokens,
            resulting in a tensor of shape `(batch_size, max_tokens)`
            regardless of vocabulary size. Defaults to `False`.
        sparse: Boolean. Only applicable to `"one_hot"`, `"multi_hot"`,
            `"count"` and `"tf-idf"` output modes.
            If `True`, returns a `SparseTensor` instead of a dense `Tensor`.
            Defaults to `False`.
    """

    def __init__(
        self,
        max_tokens,
        num_oov_indices,
        mask_token,
        oov_token,
        vocabulary_dtype,
        vocabulary=None,
        idf_weights=None,
        invert=False,
        output_mode="int",
        sparse=False,
        pad_to_max_tokens=False,
        name=None,
        **kwargs,
    ):
        # If max_tokens is set, the value must be greater than 1 - otherwise we
        # are creating a 0-element vocab, which doesn't make sense.
        if max_tokens is not None and max_tokens <= 1:
            raise ValueError(
                "If set, `max_tokens` must be greater than 1. "
                f"Received: max_tokens={max_tokens}"
            )

        if pad_to_max_tokens and max_tokens is None:
            raise ValueError(
                "If pad_to_max_tokens is True, must set `max_tokens`. "
                f"Received: max_tokens={max_tokens}"
            )

        if num_oov_indices < 0:
            raise ValueError(
                "`num_oov_indices` must be greater than or equal to 0. "
                f"Received: num_oov_indices={num_oov_indices}"
            )

        # Support deprecated names for output_modes.
        if output_mode == "binary":
            output_mode = "multi_hot"
        if output_mode == "tf-idf":
            output_mode = "tf_idf"
        argument_validation.validate_string_arg(
            output_mode,
            allowable_strings=(
                "int",
                "one_hot",
                "multi_hot",
                "count",
                "tf_idf",
            ),
            caller_name=self.__class__.__name__,
            arg_name="output_mode",
        )

        if invert and output_mode != "int":
            raise ValueError(
                "`output_mode` must be `'int'` when `invert` is true. "
                f"Received: output_mode={output_mode}"
            )

        if sparse and output_mode == "int":
            raise ValueError(
                "`sparse` may only be true if `output_mode` is "
                "`'one_hot'`, `'multi_hot'`, `'count'` or `'tf_idf'`. "
                f"Received: sparse={sparse} and "
                f"output_mode={output_mode}"
            )

        if idf_weights is not None and output_mode != "tf_idf":
            raise ValueError(
                "`idf_weights` should only be set if `output_mode` is "
                f"`'tf_idf'`. Received: idf_weights={idf_weights} and "
                f"output_mode={output_mode}"
            )

        super().__init__(name=name)
        self._convert_input_args = False
        self._allow_non_tensor_positional_args = True
        self.supports_jit = False

        self.invert = invert
        self.max_tokens = max_tokens
        self.num_oov_indices = num_oov_indices
        self.mask_token = mask_token
        self.oov_token = oov_token
        self.output_mode = output_mode
        self.sparse = sparse
        self.pad_to_max_tokens = pad_to_max_tokens
        self.vocabulary_dtype = tf.as_dtype(vocabulary_dtype).name
        self._frozen_vocab_size = kwargs.pop("vocabulary_size", None)

        self.input_vocabulary = vocabulary
        self.input_idf_weights = idf_weights

        # We set this hidden attr to
        # persist the fact that we have have a non-adaptable layer with a
        # manually set vocab.
        self._has_input_vocabulary = kwargs.pop(
            "has_input_vocabulary", (vocabulary is not None)
        )
        kwargs.pop("trainable", None)
        kwargs.pop("dtype", None)
        if kwargs:
            raise ValueError(f"Unrecognized keyword argument(s): {kwargs}")

        if invert:
            self._key_dtype = "int64"
            self._value_dtype = self.vocabulary_dtype
            mask_key = 0
            mask_value = mask_token
            self._default_value = self.oov_token
        else:
            self._key_dtype = self.vocabulary_dtype
            self._value_dtype = "int64"
            mask_key = mask_token
            # Masks should map to 0 for int output and be dropped otherwise. Max
            # ints will be dropped from the bincount op.
            mask_value = (
                0

...[7786 characters omitted]...
       f"Vocabulary file {vocabulary} does not exist."
                )
            if self.output_mode == "tf_idf":
                raise ValueError(
                    "output_mode `'tf_idf'` does not support loading a "
                    "vocabulary from file."
                )
            self.lookup_table = self._lookup_table_from_file(vocabulary)
            self._record_vocabulary_size()
            return

        if not tf.executing_eagerly() and (
            tf.is_tensor(vocabulary) or tf.is_tensor(idf_weights)
        ):
            raise RuntimeError(
                f"Cannot set a tensor vocabulary on layer {self.name} "
                "when not executing eagerly. "
                "Create this layer or call `set_vocabulary()` "
                "outside of any traced function."
            )

        # TODO(mattdangerw): for better performance we should rewrite this
        # entire function to operate on tensors and convert vocabulary to a
        # tensor here.
        if tf.is_tensor(vocabulary):
            vocabulary = self._tensor_vocab_to_numpy(vocabulary)
        elif isinstance(vocabulary, (list, tuple)):
            vocabulary = np.array(vocabulary)
        if tf.is_tensor(idf_weights):
            idf_weights = idf_weights.numpy()
        elif isinstance(idf_weights, (list, tuple)):
            idf_weights = np.array(idf_weights)

        if vocabulary.size == 0:
            raise ValueError(
                "Cannot set an empty vocabulary. "
                f"Received: vocabulary={vocabulary}"
            )

        oov_start = self._oov_start_index()
        token_start = self._token_start_index()
        special_tokens = [self.mask_token] * oov_start + [
            self.oov_token
        ] * self.num_oov_indices
        found_special_tokens = np.array_equal(
            special_tokens, vocabulary[:token_start]
        )
        if found_special_tokens:
            tokens = vocabulary[token_start:]
        else:
            tokens = vocabulary

        repeated_tokens = self._find_repeated_tokens(tokens)
        if repeated_tokens:
            raise ValueError(
                "The passed vocabulary has at least one repeated "
                "term. Please uniquify your dataset. The repeated terms "
                f"are: {repeated_tokens}"
            )

        if self.mask_token is not None and self.mask_token in tokens:
            mask_index = np.argwhere(vocabulary == self.mask_token)[-1]
            raise ValueError(
                "Found reserved mask token at unexpected location in "
                "`vocabulary`. Note that passed `vocabulary` does not need to "
                "include the OOV and mask tokens. Either remove all mask and "
                "OOV tokens, or include them only at the start of the "
                f"vocabulary in precisely this order: {special_tokens}. "
                f"Received: mask_token={self.mask_token} at "
                f"vocabulary index {mask_index}"
            )
        # Only error out for oov_token when invert=True. When invert=False,
        # oov_token is unused during lookup.
        if (
            self.oov_token is not None
            and self.invert
            and self.oov_token in tokens
        ):
            oov_index = np.argwhere(vocabulary == self.oov_token)[-1]
            raise ValueError(
                "Found reserved OOV token at unexpected location in "
                "`vocabulary`. Note that passed `vocabulary` does not need to "
                "include the OOV and mask tokens. Either remove all mask and "
                "OOV tokens, or include them only at the start of the "
                f"vocabulary in precisely this order: {special_tokens}. "
                f"Received: oov_token={self.oov_token} at "
                f"vocabulary index {oov_index}"
            )

        new_vocab_size = token_start + len(tokens)
        if self.max_tokens is not None and (new_vocab_size > self.max_tokens):
            raise ValueError(
                "Attempted to set a vocabulary larger than the maximum vocab "
                f"size. Received vocabulary size is {new_vocab_size}; "
                f"`max_tokens` is {self.max_tokens}."
            )
        self.lookup_table = self._lookup_table_from_tokens(tokens)
        self._record_vocabulary_size()

        if self.output_mode == "tf_idf" and idf_weights is not None:
            if len(vocabulary) != len(idf_weights):
                raise ValueError(
                    "`idf_weights` must be the same length as vocabulary. "
                    f"len(idf_weights) is {len(idf_weights)}; "
                    f"len(vocabulary) is {len(vocabulary)}"
                )
            idf_weights = self._convert_to_ndarray(idf_weights)
            if idf_weights.ndim != 1:
                raise ValueError(
                    "TF-IDF data must be a 1-index array. "
                    f"Received: type(idf_weights)={type(idf_weights)}"
                )

            # If the passed vocabulary has no special tokens, we need to pad the
            # front of idf_weights. We don't have real document frequencies for
            # these tokens so we will use an average of all idf_weights passed
            # in as a reasonable default.
            if found_special_tokens:
                front_padding = 0
                front_padding_value = 0
            else:
                front_padding = token_start
                front_padding_value = np.average(idf_weights)
            # If pad_to_max_tokens is true, and max_tokens is greater than our
            # total vocab size, we need to pad the back of idf_weights with
            # zeros as well.
            back_padding_value = 0
            if self.pad_to_max_tokens and self.max_tokens is not None:
                back_padding = (
                    self.max_tokens - front_padding - len(idf_weights)
                )
            else:
                back_padding = 0
            weights = np.pad(
                idf_weights,
                (front_padding, back_padding),
                "constant",
                constant_values=(front_padding_value, back_padding_value),
            )
            weights = tf.convert_to_tensor(weights, dtype=backend.floatx())
            self.idf_weights = tf.Variable(
                weights,
                trainable=False,
            )
            self.idf_weights_const = self.idf_weights.value()

    def build(self):
        self.built = True

    def get_build_config(self):
        return {}

    def build_from_config(self, config):
        self.build()

    @property
    def compute_dtype(self):
        return self.vocabulary_dtype

    @property
    def variable_dtype(self):
        return self.vocabulary_dtype

    def compute_output_shape(self, input_shape):
        if self.output_mode == "int":
            return input_shape
        depth = (
            self.max_tokens
            if self.pad_to_max_tokens
            else self._frozen_vocab_size
        )
        return (input_shape[0], depth)

    def compute_output_spec(self, inputs):
keras/src/layers/preprocessing/category_encoding.py:12:    This layer provides options for condensing data into a categorical encoding
keras/src/layers/preprocessing/category_encoding.py:23:    **One-hot encoding data**
keras/src/layers/preprocessing/category_encoding.py:33:    **Multi-hot encoding data**
keras/src/layers/preprocessing/category_encoding_test.py:264:    def test_category_encoding_without_num_tokens(self):
keras/src/layers/preprocessing/category_encoding_test.py:270:    def test_category_encoding_with_invalid_num_tokens(self):
keras/src/layers/preprocessing/category_encoding_test.py:277:    def test_category_encoding_with_unnecessary_count_weights(self):
keras/src/layers/preprocessing/feature_space.py:73:    """One-stop utility for preprocessing and encoding structured data.
keras/src/layers/preprocessing/index_lookup.py:296:                self._tensor_vocab_to_numpy(vocab),
keras/src/layers/preprocessing/index_lookup.py:412:            vocabulary = self._tensor_vocab_to_numpy(vocabulary)
keras/src/layers/preprocessing/index_lookup.py:970:    def _tensor_vocab_to_numpy(self, vocabulary):
keras/src/layers/preprocessing/integer_lookup.py:18:    for encoding the output via `output_mode`, and has optional support for
keras/src/layers/preprocessing/integer_lookup.py:184:    `num_oov_indices` dimensions in the ont_hot encoding represent OOV values.
keras/src/layers/preprocessing/integer_lookup.py:199:    `num_oov_indices` dimensions in the multi_hot encoding represent OOV tokens
keras/src/layers/preprocessing/string_lookup.py:125:        encoding: Optional. The text encoding to use to interpret the input
keras/src/layers/preprocessing/string_lookup.py:185:    `num_oov_indices` dimensions in the ont_hot encoding represent OOV values.
keras/src/layers/preprocessing/string_lookup.py:200:    `num_oov_indices` dimensions in the multi_hot encoding represent OOV values.
keras/src/layers/preprocessing/string_lookup.py:306:        encoding="utf-8",
keras/src/layers/preprocessing/string_lookup.py:334:        self.encoding = encoding
keras/src/layers/preprocessing/string_lookup.py:371:    def _tensor_vocab_to_numpy(self, vocabulary):
keras/src/layers/preprocessing/string_lookup.py:374:            [tf.compat.as_text(x, self.encoding) for x in vocabulary]
keras/src/layers/preprocessing/string_lookup.py:378:        config = {"encoding": self.encoding}
keras/src/layers/preprocessing/text_vectorization.py:156:        encoding: Optional. The text encoding to use to interpret the input
keras/src/layers/preprocessing/text_vectorization.py:218:        encoding="utf-8",
keras/src/layers/preprocessing/text_vectorization.py:330:        self._encoding = encoding
keras/src/layers/preprocessing/text_vectorization.py:351:            encoding=encoding,
keras/src/layers/preprocessing/text_vectorization.py:477:            "encoding": self._encoding,

~~~

#### 3. bash

~~~
cd /testbed; cat keras/src/layers/preprocessing/integer_lookup_test.py; sed -n 180,420p keras/src/layers/preprocessing/integer_lookup.py; sed -n 200,480p keras/src/layers/preprocessing/text_vectorization.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
import numpy as np
from tensorflow import data as tf_data

from keras.src import backend
from keras.src import layers
from keras.src import testing


class IntegerLookupTest(testing.TestCase):
    # TODO: increase coverage. Most features aren't being tested.

    def test_config(self):
        layer = layers.IntegerLookup(
            output_mode="int",
            vocabulary=[1, 2, 3],
            oov_token=1,
            mask_token=0,
        )
        self.run_class_serialization_test(layer)

    def test_adapt_flow(self):
        adapt_data = [1, 1, 1, 2, 2, 3]
        single_sample_input_data = [1, 2, 4]
        batch_input_data = [[1, 2, 4], [2, 3, 5]]

        # int mode
        layer = layers.IntegerLookup(
            output_mode="int",
        )
        layer.adapt(adapt_data)
        output = layer(single_sample_input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([1, 2, 0]))
        output = layer(batch_input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([[1, 2, 0], [2, 3, 0]]))

        # one_hot mode
        layer = layers.IntegerLookup(
            output_mode="one_hot",
        )
        layer.adapt(adapt_data)
        output = layer(single_sample_input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(
            output, np.array([[0, 1, 0, 0], [0, 0, 1, 0], [1, 0, 0, 0]])
        )

        # multi_hot mode
        layer = layers.IntegerLookup(
            output_mode="multi_hot",
        )
        layer.adapt(adapt_data)
        output = layer(single_sample_input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([1, 1, 1, 0]))

        # tf_idf mode
        layer = layers.IntegerLookup(
            output_mode="tf_idf",
        )
        layer.adapt(adapt_data)
        output = layer(single_sample_input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(
            output, np.array([1.133732, 0.916291, 1.098612, 0.0])
        )

        # count mode
        layer = layers.IntegerLookup(
            output_mode="count",
        )
        layer.adapt(adapt_data)
        output = layer([1, 2, 3, 4, 1, 2, 1])
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([1, 3, 2, 1]))

    def test_fixed_vocabulary(self):
        layer = layers.IntegerLookup(
            output_mode="int",
            vocabulary=[1, 2, 3, 4],
        )
        input_data = [2, 3, 4, 5]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([2, 3, 4, 0]))

    def test_set_vocabulary(self):
        layer = layers.IntegerLookup(
            output_mode="int",
        )
        layer.set_vocabulary([1, 2, 3, 4])
        input_data = [2, 3, 4, 5]
        output = layer(input_data)
        self.assertTrue(backend.is_tensor(output))
        self.assertAllClose(output, np.array([2, 3, 4, 0]))

    def test_tf_data_compatibility(self):
        layer = layers.IntegerLookup(
            output_mode="int",
            vocabulary=[1, 2, 3, 4],
        )
        input_data = [2, 3, 4, 5]
        ds = tf_data.Dataset.from_tensor_slices(input_data).batch(4).map(layer)
        for output in ds.take(1):
            output = output.numpy()
        self.assertAllClose(output, np.array([2, 3, 4, 0]))

    **One-hot output**

    Configure the layer with `output_mode='one_hot'`. Note that the first
    `num_oov_indices` dimensions in the ont_hot encoding represent OOV values.

    >>> vocab = [12, 36, 1138, 42]
    >>> data = np.array([12, 36, 1138, 42, 7])  # Note OOV tokens
    >>> layer = IntegerLookup(vocabulary=vocab, output_mode='one_hot')
    >>> layer(data)
    array([[0., 1., 0., 0., 0.],
            [0., 0., 1., 0., 0.],
            [0., 0., 0., 1., 0.],
            [0., 0., 0., 0., 1.],
            [1., 0., 0., 0., 0.]], dtype=float32)

    **Multi-hot output**

    Configure the layer with `output_mode='multi_hot'`. Note that the first
    `num_oov_indices` dimensions in the multi_hot encoding represent OOV tokens

    >>> vocab = [12, 36, 1138, 42]
    >>> data = np.array([[12, 1138, 42, 42],
    ...                  [42,    7, 36,  7]])  # Note OOV tokens
    >>> layer = IntegerLookup(vocabulary=vocab, output_mode='multi_hot')
    >>> layer(data)
    array([[0., 1., 0., 1., 1.],
           [1., 0., 1., 0., 1.]], dtype=float32)

    **Token count output**

    Configure the layer with `output_mode='count'`. As with multi_hot output,
    the first `num_oov_indices` dimensions in the output represent OOV tokens.

    >>> vocab = [12, 36, 1138, 42]
    >>> data = np.array([[12, 1138, 42, 42],
    ...                  [42,    7, 36,  7]])  # Note OOV tokens
    >>> layer = IntegerLookup(vocabulary=vocab, output_mode='count')
    >>> layer(data)
    array([[0., 1., 0., 1., 2.],
           [2., 0., 1., 0., 1.]], dtype=float32)

    **TF-IDF output**

    Configure the layer with `output_mode='tf_idf'`. As with multi_hot output,
    the first `num_oov_indices` dimensions in the output represent OOV tokens.

    Each token bin will output `token_count * idf_weight`, where the idf weights
    are the inverse document frequency weights per token. These should be
    provided along with the vocabulary. Note that the `idf_weight` for OOV
    tokens will default to the average of all idf weights passed in.

    >>> vocab = [12, 36, 1138, 42]
    >>> idf_weights = [0.25, 0.75, 0.6, 0.4]
    >>> data = np.array([[12, 1138, 42, 42],
    ...                  [42,    7, 36,  7]])  # Note OOV tokens
    >>> layer = IntegerLookup(
    ...     output_mode='tf_idf', vocabulary=vocab, idf_weights=idf_weights)
    >>> layer(data)
    array([[0.  , 0.25, 0.  , 0.6 , 0.8 ],
            [1.0 , 0.  , 0.75, 0.  , 0.4 ]], dtype=float32)

    To specify the idf weights for oov tokens, you w
...[7154 characters omitted]...
    encoding="utf-8",
        name=None,
        **kwargs,
    ):
        if not tf.available:
            raise ImportError(
                "Layer TextVectorization requires TensorFlow. "
                "Install it via `pip install tensorflow`."
            )
        if sparse and backend.backend() != "tensorflow":
            raise ValueError(
                "`sparse=True` can only be used with the " "TensorFlow backend."
            )
        if ragged and backend.backend() != "tensorflow":
            raise ValueError(
                "`ragged=True` can only be used with the " "TensorFlow backend."
            )

        # 'standardize' must be one of
        # (None, "lower_and_strip_punctuation", "lower", "strip_punctuation",
        # callable)
        argument_validation.validate_string_arg(
            standardize,
            allowable_strings=(
                "lower_and_strip_punctuation",
                "lower",
                "strip_punctuation",
            ),
            caller_name=self.__class__.__name__,
            arg_name="standardize",
            allow_none=True,
            allow_callables=True,
        )

        # 'split' must be one of (None, "whitespace", "character", callable)
        argument_validation.validate_string_arg(
            split,
            allowable_strings=("whitespace", "character"),
            caller_name=self.__class__.__name__,
            arg_name="split",
            allow_none=True,
            allow_callables=True,
        )

        # Support deprecated names for output_modes.
        if output_mode == "binary":
            output_mode = "multi_hot"
        if output_mode == "tf-idf":
            output_mode = "tf_idf"
        argument_validation.validate_string_arg(
            output_mode,
            allowable_strings=(
                "int",
                "one_hot",
                "multi_hot",
                "count",
                "tf_idf",
            ),
            caller_name=self.__class__.__name__,
            arg_name="output_mode",
        )

        # 'ngrams' must be one of (None, int, tuple(int))
        if not (
            ngrams is None
            or isinstance(ngrams, int)
            or isinstance(ngrams, tuple)
            and all(isinstance(item, int) for item in ngrams)
        ):
            raise ValueError(
                "`ngrams` must be None, an integer, or a tuple of "
                f"integers. Received: ngrams={ngrams}"
            )

        # 'output_sequence_length' must be one of (None, int) and is only
        # set if output_mode is "int"".
        if output_mode == "int" and not (
            isinstance(output_sequence_length, int)
            or (output_sequence_length is None)
        ):
            raise ValueError(
                "`output_sequence_length` must be either None or an "
                "integer when `output_mode` is 'int'. Received: "
                f"output_sequence_length={output_sequence_length}"
            )

        if output_mode != "int" and output_sequence_length is not None:
            raise ValueError(
                "`output_sequence_length` must not be set if `output_mode` is "
                "not 'int'. "
                f"Received output_sequence_length={output_sequence_length}."
            )

        if ragged and output_mode != "int":
            raise ValueError(
                "`ragged` must not be true if `output_mode` is "
                f"`'int'`. Received: ragged={ragged} and "
                f"output_mode={output_mode}"
            )

        self._max_tokens = max_tokens
        self._standardize = standardize
        self._split = split
        self._ngrams_arg = ngrams
        if isinstance(ngrams, int):
            self._ngrams = tuple(range(1, ngrams + 1))
        else:
            self._ngrams = ngrams
        self._ragged = ragged

        self._output_mode = output_mode
        self._output_sequence_length = output_sequence_length
        self._encoding = encoding

        # We save this hidden option to persist the fact
        # that we have have a non-adaptable layer with a
        # manually set vocab.
        self._has_input_vocabulary = kwargs.pop(
            "has_input_vocabulary", (vocabulary is not None)
        )
        vocabulary_size = kwargs.pop("vocabulary_size", None)

        super().__init__(name=name, **kwargs)

        self._lookup_layer = StringLookup(
            max_tokens=max_tokens,
            vocabulary=vocabulary,
            idf_weights=idf_weights,
            pad_to_max_tokens=pad_to_max_tokens,
            mask_token="",
            output_mode=output_mode,
            sparse=sparse,
            has_input_vocabulary=self._has_input_vocabulary,
            encoding=encoding,
            vocabulary_size=vocabulary_size,
        )
        self._convert_input_args = False
        self._allow_non_tensor_positional_args = True
        self.supports_jit = False

    @property
    def compute_dtype(self):
        return "string"

    @property
    def variable_dtype(self):
        return "string"

    def build(self, input_shape=None):
        pass

    def compute_output_shape(self, input_shape):
        if self._output_mode == "int":
            return (input_shape[0], self._output_sequence_length)
        if self._split is None:
            if len(input_shape) <= 1:
                input_shape = tuple(input_shape) + (1,)
        else:
            input_shape = tuple(input_shape) + (None,)
        return self._lookup_layer.compute_output_shape(input_shape)

    def compute_output_spec(self, inputs):
        output_shape = self.compute_output_shape(inputs.shape)
        if self._output_mode == "int":
            output_dtype = "int64"
        else:
            output_dtype = backend.floatx()
        return backend.KerasTensor(output_shape, dtype=output_dtype)

    def adapt(self, data, batch_size=None, steps=None):
        """Computes a vocabulary of string terms from tokens in a dataset.

        Calling `adapt()` on a `TextVectorization` layer is an alternative to
        passing in a precomputed vocabulary on construction via the `vocabulary`
        argument. A `TextVectorization` layer should always be either adapted
        over a dataset or supplied with a vocabulary.

        During `adapt()`, the layer will build a vocabulary of all string tokens
        seen in the dataset, sorted by occurrence count, with ties broken by
        sort order of the tokens (high to low). At the end of `adapt()`, if
        `max_tokens` is set, the vocabulary will be truncated to `max_tokens`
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

~~~

**Assistant**

~~~
I've found the cause, and `TextVectorization` goes through the same path. I'll check the remaining helpers and the sibling tests, then write the tests first.
~~~

#### 4. bash

~~~
cd /testbed; sed -n 270,385p keras/src/layers/preprocessing/index_lookup.py; sed -n 780,1010p keras/src/layers/preprocessing/index_lookup.py; grep -n "def listify_tensors" -A12 -r keras/src
~~~

**Result 4**

~~~
exit code 0, 0.2s
                    )
                )
                self.num_documents = tf.Variable(
                    0, dtype="int64", trainable=False
                )

    def get_vocabulary(self, include_special_tokens=True):
        """Returns the current vocabulary of the layer.

        Args:
            include_special_tokens: If `True`, the returned vocabulary
                will include mask and OOV tokens,
                and a term's index in the vocabulary
                will equal the term's index when calling the layer.
                If `False`, the returned vocabulary will not include
                any mask or OOV tokens.
        """
        # The lookup table data will not be sorted, so we will create a inverted
        # lookup here, and use that to lookup a range of indices
        # [0, vocab_size).
        if self.lookup_table.size() == 0:
            vocab, indices = [], []
        else:
            keys, values = self.lookup_table.export()
            vocab, indices = (values, keys) if self.invert else (keys, values)
            vocab, indices = (
                self._tensor_vocab_to_numpy(vocab),
                indices.numpy(),
            )
        lookup = collections.defaultdict(
            lambda: self.oov_token, zip(indices, vocab)
        )
        vocab = [lookup[x] for x in range(self.vocabulary_size())]
        if self.mask_token is not None and self.output_mode == "int":
            vocab[0] = self.mask_token
        if not include_special_tokens:
            vocab = vocab[self._token_start_index() :]
        if self.vocabulary_dtype == "string":
            return [
                i.decode("utf-8") if isinstance(i, bytes) else i for i in vocab
            ]
        else:
            return vocab

    def vocabulary_size(self):
        """Gets the current size of the layer's vocabulary.

        Returns:
          The integer size of the vocabulary, including optional mask and oov
          indices.
        """
        if tf.executing_eagerly():
            return (
                int(self.lookup_table.size().numpy())
                + self._token_start_index()
            )
        else:
            return self.lookup_table.size() + self._token_start_index()

    def get_config(self):
        config = {
            "invert": self.invert,
            "max_tokens": self.max_tokens,
            "num_oov_indices": self.num_oov_indices,
            "oov_token": self.oov_token,
            "mask_token": self.mask_token,
            "output_mode": self.output_mode,
            "sparse": self.sparse,
            "pad_to_max_tokens": self.pad_to_max_tokens,
            "vocabulary_dtype": self.vocabulary_dtype,
            "idf_weights": listify_tensors(self.input_idf_weights),
            "vocabulary": listify_tensors(self.input_vocabulary),
            "vocabulary_size": self._frozen_vocab_size,
        }
        base_config = super().get_config()
        return dict(list(base_config.items()) + list(config.items()))

    def _record_vocabulary_size(self):
        self._ensure_vocab_size_unchanged()
        with tf.init_scope():
            self._frozen_vocab_size = self.vocabulary_size()

    def set_vocabulary(self, vocabulary, idf_weights=None):
        """Sets vocabulary (and optionally document frequency) for this layer.

        This method sets the vocabulary and idf weights for this layer directly,
        instead of analyzing a dataset through `adapt`. It should be used
        whenever the vocab (and optionally document frequency) information is
        already known.  If vocabulary data is already present in the layer, this
        method will replace it.

        Args:
            vocabulary: Either an array or a string path to a text file.
                If passing an array, can pass a tuple, list,
                1D numpy array, or 1D tensor containing the vocbulary terms.
                If passing a file path, the file should contain one line
                per term in the vocabulary.
            idf_weights: A tuple, list, 1D numpy array, or 1D tensor
                of inverse document frequency weights with equal
                length to vocabulary. Must be set if `output_mode`
                is `"tf_idf"`. Should not be set otherwise.
        """
        if self.output_mode == "tf_idf":
            if idf_weights is None:
                raise ValueError(
                    "`idf_weights` must be set if output_mode is 'tf_idf'."
                )
        elif idf_weights is not None:
            raise ValueError(
                "`idf_weights` should only be set if output_mode is "
                f"`'tf_idf'`. Received: output_mode={self.output_mode} "
                f"and idf_weights={idf_weights}"
            )

        if isinstance(vocabulary, str):
            if not tf.io.gfile.exists(vocabulary):
        if self.num_oov_indices == 0:
            # If we have zero oov indices, we need to check for oov inputs.
            oov_indices = tf.where(tf.equal(lookups, -1))
            oov_inputs = tf.gather_nd(inputs, oov_indices)
            msg = tf.strings.format(
                "When `num_oov_indices=0` all inputs should be in vocabulary, "
                "found OOV values {}, consider setting `num_oov_indices=1`.",
                (oov_inputs,),
            )
            assertion = tf.Assert(tf.equal(tf.size(oov_indices), 0), [msg])
            lookup_checks.append(assertion)
        elif self.num_oov_indices > 1:
            # If we have multiple oov indices, we need a further hashing step.
            if tf.as_dtype(self._key_dtype).is_integer:
                oov_indices = tf.math.floormod(inputs, self.num_oov_indices)
            else:
                oov_indices = tf.strings.to_hash_bucket_fast(
                    inputs, num_buckets=self.num_oov_indices
                )
            oov_indices = oov_indices + self._oov_start_index()
            oov_locations = tf.equal(lookups, self._default_value)
            lookups = tf.where(oov_locations, oov_indices, lookups)

        with tf.control_dependencies(lookup_checks):
            return tf.identity(lookups)

    def save_own_variables(self, store):
        if self.output_mode == "tf_idf":
            store["idf_weights"] = self.idf_weights_const.numpy()

    def load_own_variables(self, store):
        if self.output_mode == "tf_idf":
            self.idf_weights.assign(store["idf_weights"])
            self.idf_weights_const = self.idf_weights.value()

    def save_assets(self, dir_path):
        if self.input_vocabulary is not None:
            # Vocab saved in config.
            # TODO: consider unifying both paths.
            return
        vocabulary = self.get_vocabulary(include_special_tokens=True)
        vocabulary_filepath = tf.io.gfile.join(dir_path, "vocabulary.txt")
        with open(vocabulary_filepath, "w") as f:
            f.write("\n".join([str(w) for w in vocabulary]))

    def load_assets(self, dir_path):
        if self.input_vocabulary is not None:
            # Vocab saved in config.
            # TODO: consider unifying both paths.
            return
        vocabulary_filepath = tf.io.gfile.join(dir_path, "vocabulary.txt")
        # TODO: fix bug with include_special_tokens and set reload from file.
        with open(vocabulary_filepath, "r") as f:
            lines = f.read().split("\n")
            if tf.as_dtype(self.vocabulary_dtype) == tf.string:
                values = [str(line) for line in lines]
            else:
                values = [int(line) for line in lines]
            if self.output_mode == "tf_idf":
                self.set_vocabulary(values, idf_weights=False)
            else:
                self.set_vocabulary(values)

    def _uninitialized_lookup_table(self):
        with tf.init_scope():
            initializer = get_null_initializer(
                self._key_dtype, self._value_dtype
            )
            return tf.lookup.StaticHashTable(initializer, self._default_value)

    def _lookup_table_from_tokens(self, tokens):
        with tf.init_scope():
            token_start = self._token_start_index()
            token_end = token_start + tf.size(tokens)
            indices_dtype = (
                self._key_dtype if self.invert else self._value_dtype
            )
            indices = tf.range(token_start, token_end, dtype=indices_dtype)
            keys, values = (
                (indices, tokens) if self.invert else (tokens, indices)
            )
            initializer = tf.lookup.KeyValueTensorInitializer(
                keys, values, self._key_dtype, self._value_dtype
            )
            return tf.lookup.StaticHashTable(initializer, self._default_value)

    def _lookup_table_from_file(self, filename):
        if self.invert:
            key_index = tf.lookup.TextFileIndex.LINE_NUMBER
            value_index = tf.lookup.TextFileIndex.WHOLE_LINE
        else:
            key_index = tf.lookup.TextFileIndex.WHOLE_LINE
            value_index = tf.lookup.TextFileIndex.LINE_NUMBER
        with tf.init_scope():
            initializer = tf.lookup.TextFileInitializer(
                filename=filename,
                key_dtype=self._key_dtype,
                key_index=key_index,
                value_dtype=self._value_dtype,
                value_index=value_index,
                value_index_offset=self._token_start_index(),
            )
            return tf.lookup.StaticHashTable(initializer, self._default_value)

    def _convert_to_ndarray(self, x):
        return np.array(x) if isinstance(x, (list, tuple)) else x

    def _expand_dims(self, inputs, axis):
        if isinstance(inputs, tf.SparseTensor):
            return tf.sparse.expand_dims(inputs, axis)
        else:
            return tf.expand_dims(inputs, axis)

    def _oov_start_index(self):
        return (
            1
            if self.mask_token is not None and self.output_mode == "int"
            else 0
        )

    def _token_start_index(self):
        return self._oov_start_index() + self.num_oov_indices

    def _ensure_known_vocab_size(self):
        if self.output_mode == "int" or self.pad_to_max_tokens:
            return
        if self._frozen_vocab_size is None:
            raise RuntimeError(
                f"When using `output_mode={self.output_mode}` "
                "and `pad_to_max_tokens=False`, "
                "you must set the layer's vocabulary before calling it. Either "
                "pass a `vocabulary` argument to the layer, or call `adapt` "
                "with some sample data."
            )

    def _ensure_vocab_size_unchanged(self):
        if self.output_mode == "int" or self.pad_to_max_tokens:
            return

        with tf.init_scope():
            new_vocab_size = self.vocabulary_size()

        if (
            self._frozen_vocab_size is not None
            and new_vocab_size != self._frozen_vocab_size
        ):
            raise RuntimeError(
                f"When using `output_mode={self.output_mode}` "
                "and `pad_to_max_tokens=False`, "
                "the vocabulary size cannot be changed after the layer is "
                f"called. Old vocab size is {self._frozen_vocab_size}, "
                f"new vocab size is {new_vocab_size}"
            )

    def _find_repeated_tokens(self, vocabulary):
        """Return all repeated tokens in a vocabulary."""
        vocabulary_set = set(vocabulary)
        if len(vocabulary) != len(vocabulary_set):
            return [
                item
                for item, count in collections.Counter(vocabulary).items()
                if count > 1
            ]
        else:
            return []

    def _num_tokens(self, data):
        """Count the number of tokens in a ragged, sparse or dense tensor."""
        if isinstance(data, tf.SparseTensor):
            flat_values = data.values
        elif isinstance(data, tf.RaggedTensor):
            flat_values = data.flat_values
        else:
            flat_values = tf.reshape(data, [-1])
        tokens, _, counts = tf.unique_with_counts(flat_values, out_idx="int64")
        return tokens, counts

    def _inverse_document_frequency(self, token_document_counts, num_documents):
        """Computes the inverse-document-frequency (IDF) component of "tf_idf".
        Args:
            token_document_counts: An array of the # of documents each token
                appears in.
            num_documents: An int representing the total number of documents

        Returns:
            An array of "inverse document frequency" weights.
        """
        return tf.math.log(1 + num_documents / (1 + token_document_counts))

    # Override points for IntegerLookup and StringLookup.
    def _tensor_vocab_to_numpy(self, vocabulary):
        """Converts a tensor vocabulary to a numpy vocabulary."""
        return vocabulary.numpy()


def get_null_initializer(key_dtype, value_dtype):
    class NullInitializer(tf.lookup.KeyValueTensorInitializer):
        """A placeholder initializer for restoring from a SavedModel."""

        def __init__(self, key_dtype, value_dtype):
            """Construct a table initializer object.

            Args:
            key_dtype: Type of the table keys.
            value_dtype: Type of the table values.
            """
            self._key_dtype = key_dtype
            self._value_dtype = value_dtype

        @property
        def key_dtype(self):
            """The expected table key dtype."""
            return self._key_dtype

        @property
        def value_dtype(self):
            """The expected table value dtype."""
            return self._value_dtype

        def initialize(self, table):
            """Returns the table initialization op."""
            pass

    return NullInitializer(key_dtype, value_dtype)


def listify_tensors(x):
    """Convert any tensors or numpy arrays to lists for config serialization."""
    if tf.is_tensor(x):
        x = x.numpy()
    if isinstance(x, np.ndarray):
keras/src/layers/preprocessing/index_lookup.py:1006:def listify_tensors(x):
keras/src/layers/preprocessing/index_lookup.py-1007-    """Convert any tensors or numpy arrays to lists for config serialization."""
keras/src/layers/preprocessing/index_lookup.py-1008-    if tf.is_tensor(x):
keras/src/layers/preprocessing/index_lookup.py-1009-        x = x.numpy()
keras/src/layers/preprocessing/index_lookup.py-1010-    if isinstance(x, np.ndarray):
keras/src/layers/preprocessing/index_lookup.py-1011-        x = x.tolist()
keras/src/layers/preprocessing/index_lookup.py-1012-    return x

~~~

#### 5. bash

~~~
cd /testbed; grep -n "def test\|convert_to_tensor\|tf\." keras/src/layers/preprocessing/index_lookup_test.py; sed -n 1,110p keras/src/layers/preprocessing/text_vectorization_test.py; grep -n "def __setattr__" -A14 keras/src/layers/layer.py; git log --oneline -8 -- keras/src/layers/preprocessing/string_lookup_test.py keras/src/layers/preprocessing/string_lookup.py; python -c 'import keras;print(keras.__file__, keras.backend.backend())' 2>&1 | tail -1; pip list 2>/dev/null | grep -i "^torch \|^jax \|^tensorflow"
~~~

**Result 5**

~~~
exit code 0, 9.2s
19:    def test_basics_string_vocab(self):
110:    def test_basics_integer_vocab(self):
191:    def test_max_tokens_adapt(self):
213:    def test_pad_to_max_tokens(self):
232:    def test_output_modes(self):
284:    def test_sparse_outputs(self):
288:    def test_adapt_tf_idf(self):
332:    def test_invert(self):
360:    def test_saving(self):
404:    def test_adapt_with_tf_data(self):
431:    def test_max_tokens_less_than_two(self):
444:    def test_max_tokens_none_with_pad_to_max_tokens(self):
458:    def test_negative_num_oov_indices(self):
471:    def test_invert_with_non_int_output_mode(self):
485:    def test_sparse_true_with_int_output_mode(self):
500:    def test_idf_weights_set_with_non_tfidf_output_mode(self):
519:    def test_unrecognized_kwargs(self):
534:    def test_non_tf_idf_with_idf_weights(self):
553:    def test_vocabulary_file_does_not_exist(self):
569:    def test_repeated_tokens_in_vocabulary(self):
582:    def test_mask_token_in_wrong_position(self):
600:    def test_ensure_known_vocab_size_without_vocabulary(self):
import os

import numpy as np
import pytest
import tensorflow as tf
from tensorflow import data as tf_data

from keras.src import Sequential
from keras.src import backend
from keras.src import layers
from keras.src import models
from keras.src import saving
from keras.src import testing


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

    @pytest.mark.skipif(
        backend.backend() != "tensorflow", reason="Requires string input dtype"
    )
    def test_save_load_with_ngrams_flow(self):
        input_data = np.array(["foo bar", "bar baz", "baz bada boom"])
        model = Sequential(
            [
                layers.Input(dtype="string", shape=(1,)),
                layers.TextVectorization(ngrams=(1, 2)),
            ]
        )
        model.layers[0].adapt(input_data)
        output = model(input_data)
        temp_filepath = os.path.join(self.get_temp_dir(), "model.keras")
        model.save(temp_filepath)
        model = saving.load_model(temp_filepath)
        self.assertAllClose(output, model(input_data))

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
1354:    def __setattr__(self, name, value):
1355-        # Track Variables, Layers, Metrics, SeedGenerators.
1356-        name, value = self._setattr_hook(name, value)
1357-        if name != "_tracker":
1358-            if not hasattr(self, "_tracker"):
1359-                self._initialize_tracker()
1360-            value = self._tracker.track(value)
1361-        return super().__setattr__(name, value)
1362-
1363-    def _check_super_called(self):
1364-        if getattr(self, "_lock", True):
1365-            raise RuntimeError(
1366-                f"In layer '{self.__class__.__name__}', you forgot to call "
1367-                "`super().__init__()` as the first statement "
1368-                "in the `__init__()` method. Go add it!"
a243d91e4 StringLookup layer can now take tf.SparseTensors as input. (#19764)
2198cfc1d Update python example dtype in string_lookup.py (#19672)
1937d487b Generate API (#19530)
/testbed/keras/__init__.py tensorflow
jax                     0.4.30
tensorflow              2.20.0

~~~

**Assistant**

~~~
Now the tests, added next to the existing ones: the issue's example, then each other way a tensor vocabulary can reach the constructor.
~~~

#### 6. edit

~~~
{
 "path": "keras/src/layers/preprocessing/string_lookup_test.py",
 "old": "    def test_tf_data_compatibility(self):",
 "new": "    def test_tensor_as_vocab(self):\n        # Example from the issue.\n        vocab = [\"a\", \"b\", \"c\", \"d\"]\n        data = [[\"a\", \"c\", \"d\"], [\"d\", \"z\", \"b\"]]\n        layer = layers.StringLookup(\n            vocabulary=tf.convert_to_tensor(vocab), mask_token=\"[MASK]\"\n        )\n        output = layer(data)\n        self.assertTrue(backend.is_tensor(output))\n        self.assertAllClose(output, np.array([[2, 4, 5], [5, 1, 3]]))\n        self.assertEqual(\n            layer.get_vocabulary(), [\"[MASK]\", \"[UNK]\", \"a\", \"b\", \"c\", \"d\"]\n        )\n\n    def test_tensor_as_vocab_without_mask(self):\n        layer = layers.StringLookup(\n            vocabulary=tf.convert_to_tensor([\"a\", \"b\", \"c\"])\n        )\n        self.assertAllClose(layer([\"b\", \"c\", \"d\"]), np.array([2, 3, 0]))\n\n    def test_tensor_as_vocab_with_special_tokens(self):\n        vocab = [\"[MASK]\", \"[UNK]\", \"a\", \"b\"]\n        layer = layers.StringLookup(\n            vocabulary=tf.convert_to_tensor(vocab), mask_token=\"[MASK]\"\n        )\n        self.assertEqual(layer.get_vocabulary(), vocab)\n        self.assertAllClose(layer([\"a\", \"b\", \"z\"]), np.array([2, 3, 1]))\n\n    def test_tensor_as_vocab_invert(self):\n        layer = layers.StringLookup(\n            vocabulary=tf.convert_to_tensor([\"a\", \"b\", \"c\"]), invert=True\n        )\n        self.assertEqual(layer.get_vocabulary(), [\"[UNK]\", \"a\", \"b\", \"c\"])\n        output = layer(tf.constant([1, 3, 0], dtype=\"int64\"))\n        self.assertEqual(output.numpy().tolist(), [b\"a\", b\"c\", b\"[UNK]\"])\n\n    def test_tensor_as_vocab_tf_idf(self):\n        layer = layers.StringLookup(\n            output_mode=\"tf_idf\",\n            vocabulary=tf.convert_to_tensor([\"a\", \"b\", \"c\", \"d\"]),\n            idf_weights=tf.convert_to_tensor([0.25, 0.75, 0.6, 0.4]),\n        )\n        output = layer([[\"a\", \"c\", \"d\", \"d\"], [\"d\", \"z\", \"b\", \"z\"]])\n        self.assertAllClose(\n            output,\n            np.array([[0.0, 0.25, 0.0, 0.6, 0.8], [1.0, 0.0, 0.75, 0.0, 0.4]]),\n        )\n\n    def test_tensor_as_vocab_uses_encoding(self):\n        vocab = tf.constant([\"é\".encode(\"latin-1\"), b\"b\"])\n        layer = layers.StringLookup(vocabulary=vocab, encoding=\"latin-1\")\n        self.assertEqual(layer.get_config()[\"encoding\"], \"latin-1\")\n        self.assertAllClose(layer([\"é\", \"b\", \"z\"]), np.array([1, 2, 0]))\n\n    def test_tensor_as_vocab_config(self):\n        layer = layers.StringLookup(\n            vocabulary=tf.convert_to_tensor([\"a\", \"b\", \"c\"])\n        )\n        revived = layers.StringLookup.from_config(layer.get_config())\n        self.assertEqual(revived.get_vocabulary(), layer.get_vocabulary())\n        self.assertAllClose(revived([\"b\", \"c\", \"d\"]), np.array([2, 3, 0]))\n        self.run_class_serialization_test(layer)\n\n    def test_empty_tensor_as_vocab(self):\n        with self.assertRaisesRegex(ValueError, \"Cannot set an empty\"):\n            layers.StringLookup(vocabulary=tf.constant([], dtype=\"string\"))\n\n    def test_repeated_tokens_in_tensor_vocab(self):\n        with self.assertRaisesRegex(ValueError, \"at least one repeated\"):\n            layers.StringLookup(vocabulary=tf.constant([\"a\", \"b\", \"a\"]))\n\n    def test_set_tensor_vocabulary(self):\n        layer = layers.StringLookup()\n        layer.set_vocabulary(tf.convert_to_tensor([\"a\", \"b\", \"c\"]))\n        self.assertAllClose(layer([\"b\", \"c\", \"d\"]), np.array([2, 3, 0]))\n\n    def test_tf_data_compatibility(self):"
}
~~~

**Result 6**

~~~
Edited keras/src/layers/preprocessing/string_lookup_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "keras/src/layers/preprocessing/string_lookup_test.py",
 "old": "import pytest\nfrom tensorflow",
 "new": "import pytest\nimport tensorflow as tf\nfrom tensorflow"
}
~~~

**Result 7**

~~~
Edited keras/src/layers/preprocessing/string_lookup_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "keras/src/layers/preprocessing/string_lookup_test.py",
 "old": "        import tensorflow as tf\n\n",
 "new": ""
}
~~~

**Result 8**

~~~
Edited keras/src/layers/preprocessing/string_lookup_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "keras/src/layers/preprocessing/text_vectorization_test.py",
 "old": "    def test_set_vocabulary(self):",
 "new": "    def test_tensor_as_vocab(self):\n        layer = layers.TextVectorization(\n            max_tokens=5000,\n            output_mode=\"int\",\n            output_sequence_length=4,\n            vocabulary=tf.convert_to_tensor([\"baz\", \"bar\", \"foo\"]),\n        )\n        output = layer([[\"foo qux bar\"], [\"qux baz\"]])\n        self.assertTrue(backend.is_tensor(output))\n        self.assertAllClose(output, np.array([[4, 1, 3, 0], [2, 1, 0, 0]]))\n        self.assertEqual(\n            layer.get_vocabulary(), [\"\", \"[UNK]\", \"baz\", \"bar\", \"foo\"]\n        )\n        self.run_class_serialization_test(layer)\n\n    def test_set_vocabulary(self):"
}
~~~

**Result 9**

~~~
Edited keras/src/layers/preprocessing/text_vectorization_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "keras/src/layers/preprocessing/integer_lookup_test.py",
 "old": "    def test_set_vocabulary(self):",
 "new": "    def test_tensor_as_vocab(self):\n        layer = layers.IntegerLookup(\n            output_mode=\"int\",\n            vocabulary=tf.constant([1, 2, 3, 4], dtype=\"int64\"),\n        )\n        output = layer([2, 3, 4, 5])\n        self.assertTrue(backend.is_tensor(output))\n        self.assertAllClose(output, np.array([2, 3, 4, 0]))\n        self.run_class_serialization_test(layer)\n\n    def test_set_vocabulary(self):"
}
~~~

**Result 10**

~~~
Edited keras/src/layers/preprocessing/integer_lookup_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "keras/src/layers/preprocessing/integer_lookup_test.py",
 "old": "import numpy as np\n",
 "new": "import numpy as np\nimport tensorflow as tf\n"
}
~~~

**Result 11**

~~~
Edited keras/src/layers/preprocessing/integer_lookup_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
The second row I wrote for `TextVectorization` is wrong: "qux baz" is OOV then baz, so it should be `[1, 2, 0, 0]`, as in `test_fixed_vocabulary`. I'll correct that before running.
~~~

#### 12. edit

~~~
{
 "path": "keras/src/layers/preprocessing/text_vectorization_test.py",
 "old": "[2, 1, 0, 0]",
 "new": "[1, 2, 0, 0]"
}
~~~

**Result 12**

~~~
Edited keras/src/layers/preprocessing/text_vectorization_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; grep -n \"\\[1, 2, 0, 0\\]\" keras/src/layers/preprocessing/text_vectorization_test.py; python -m pytest -q keras/src/layers/preprocessing/{string,integer,index}_lookup_test.py keras/src/layers/preprocessing/text_vectorization_test.py 2>&1 | grep -E \"^(E  |FAILED|[0-9]+ )\" | tail -50",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 7.7s
39:        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))
53:        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))
64:        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))
82:        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))
115:        self.assertAllClose(output, np.array([[4, 1, 3, 0], [1, 2, 0, 0]]))
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
E   AttributeError: 'StringLookup' object has no attribute 'encoding'
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_repeated_tokens_in_tensor_vocab
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_config
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_invert
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_tf_idf
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_uses_encoding
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_with_special_tokens
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_without_mask
FAILED keras/src/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tensor_as_vocab

~~~

**Assistant**

~~~
Nine tests fail, all with the issue's error. `IntegerLookup`, `set_vocabulary` and the empty-tensor case already pass. Next, the fix.
~~~

#### 14. edit

~~~
{
 "path": "keras/src/layers/preprocessing/string_lookup.py",
 "old": "            )\n        super().__init__(\n            max_tokens=max_tokens,",
 "new": "            )\n        # Must be set before calling `super().__init__()`, which decodes tensor\n        # vocabularies using `self.encoding`.\n        self.encoding = encoding\n        super().__init__(\n            max_tokens=max_tokens,"
}
~~~

**Result 14**

~~~
Edited keras/src/layers/preprocessing/string_lookup.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "keras/src/layers/preprocessing/string_lookup.py",
 "old": "            **kwargs,\n        )\n        self.encoding = encoding\n",
 "new": "            **kwargs,\n        )\n"
}
~~~

**Result 15**

~~~
Edited keras/src/layers/preprocessing/string_lookup.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; T=\"keras/src/layers/preprocessing/string_lookup_test.py keras/src/layers/preprocessing/integer_lookup_test.py keras/src/layers/preprocessing/index_lookup_test.py keras/src/layers/preprocessing/text_vectorization_test.py keras/src/layers/preprocessing/feature_space_test.py\"\nfor b in tensorflow jax; do echo == $b; KERAS_BACKEND=$b python -m pytest -q $T 2>&1 | grep -E \"^(E  |FAILED|[0-9]+ |=+ .*(passed|failed))|passed|failed\" | tail -30; done; git diff keras/src/layers/preprocessing/string_lookup.py",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 22.8s
== tensorflow
E       TypeError: Object of type bytes is not JSON serializable
E       TypeError: Object of type bytes is not JSON serializable
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_config
FAILED keras/src/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tensor_as_vocab
=================== 2 failed, 65 passed, 1 skipped in 7.08s ====================
== jax
E       TypeError: Object of type bytes is not JSON serializable
E       TypeError: Object of type bytes is not JSON serializable
FAILED keras/src/layers/preprocessing/string_lookup_test.py::StringLookupTest::test_tensor_as_vocab_config
FAILED keras/src/layers/preprocessing/text_vectorization_test.py::TextVectorizationTest::test_tensor_as_vocab
=================== 2 failed, 58 passed, 8 skipped in 7.42s ====================
diff --git a/keras/src/layers/preprocessing/string_lookup.py b/keras/src/layers/preprocessing/string_lookup.py
index 848ac99b1..c5510455f 100644
--- a/keras/src/layers/preprocessing/string_lookup.py
+++ b/keras/src/layers/preprocessing/string_lookup.py
@@ -316,6 +316,9 @@ class StringLookup(IndexLookup):
             raise ValueError(
                 "`sparse=True` can only be used with the " "TensorFlow backend."
             )
+        # Must be set before calling `super().__init__()`, which decodes tensor
+        # vocabularies using `self.encoding`.
+        self.encoding = encoding
         super().__init__(
             max_tokens=max_tokens,
             num_oov_indices=num_oov_indices,
@@ -331,7 +334,6 @@ class StringLookup(IndexLookup):
             vocabulary_dtype="string",
             **kwargs,
         )
-        self.encoding = encoding
         self._convert_input_args = False
         self._allow_non_tensor_positional_args = True
         self.supports_jit = False

~~~

**Solver note**

~~~
The error from the issue is resolved, and two more failures follow from string-tensor layers storing raw bytes in their config. I'm decoding the vocabulary inside get_config, matching set_vocabulary, so both layers can be saved as JSON.


~~~

#### 17. edit

~~~
{
 "path": "keras/src/layers/preprocessing/index_lookup.py",
 "old": "            \"vocabulary\": listify_tensors(self.input_vocabulary),\n            \"vocabulary_size\": self._frozen_vocab_size,\n        }\n        base_config = super().get_config()\n        return dict(list(base_config.items()) + list(config.items()))\n",
 "new": "            \"vocabulary\": self._serializable_input_vocabulary(),\n            \"vocabulary_size\": self._frozen_vocab_size,\n        }\n        base_config = super().get_config()\n        return dict(list(base_config.items()) + list(config.items()))\n\n    def _serializable_input_vocabulary(self):\n        \"\"\"Returns the `vocabulary` argument in a config-friendly format.\"\"\"\n        vocabulary = self.input_vocabulary\n        if tf.is_tensor(vocabulary):\n            # String tensors hold bytes, which need to be decoded.\n            vocabulary = self._tensor_vocab_to_numpy(vocabulary)\n        return listify_tensors(vocabulary)\n"
}
~~~

**Result 17**

~~~
Edited keras/src/layers/preprocessing/index_lookup.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "keras/src/layers/preprocessing/text_vectorization.py",
 "old": "            \"vocabulary\": listify_tensors(self._lookup_layer.input_vocabulary),",
 "new": "            \"vocabulary\": self._lookup_layer._serializable_input_vocabulary(),"
}
~~~

**Result 18**

~~~
Edited keras/src/layers/preprocessing/text_vectorization.py (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; T=\"keras/src/layers/preprocessing/string_lookup_test.py keras/src/layers/preprocessing/integer_lookup_test.py keras/src/layers/preprocessing/index_lookup_test.py keras/src/layers/preprocessing/text_vectorization_test.py keras/src/layers/preprocessing/feature_space_test.py\"\nfor b in tensorflow jax; do echo == $b; KERAS_BACKEND=$b python -m pytest -q $T 2>&1 | grep -E \"^(E  |FAILED)|passed|failed\" | tail -30; done\npython - 2>&1 <<'E' | tail -4\nimport tensorflow as tf\nfor enc in [\"utf-8\",\"latin-1\"]:\n    l=tf.keras.layers.StringLookup(vocabulary=tf.constant([\"é\".encode(enc),b\"b\"]),encoding=enc)\n    c=l.get_config(); r=type(l).from_config(c)\n    print(c[\"vocabulary\"], l([\"é\",\"b\",\"z\"]).numpy(), r([\"é\",\"b\",\"z\"]).numpy())\nE\ngrep -n listify_tensors keras/src/layers/preprocessing/text_vectorization.py; git status --short; black --check keras/src/layers/preprocessing 2>&1 | tail -3",
 "timeout_s": 900
}
~~~

**Result 19**

~~~
exit code 0, 27.3s
== tensorflow
======================== 67 passed, 1 skipped in 6.20s =========================
== jax
======================== 60 passed, 8 skipped in 7.96s =========================
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 12:03:00.625020: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
['é', 'b'] [1 2 0] [1 2 0]
['é', 'b'] [1 2 0] [1 2 0]
6:from keras.src.layers.preprocessing.index_lookup import listify_tensors
474:            "idf_weights": listify_tensors(
 M keras/src/layers/preprocessing/index_lookup.py
 M keras/src/layers/preprocessing/integer_lookup_test.py
 M keras/src/layers/preprocessing/string_lookup.py
 M keras/src/layers/preprocessing/string_lookup_test.py
 M keras/src/layers/preprocessing/text_vectorization.py
 M keras/src/layers/preprocessing/text_vectorization_test.py
/usr/bin/bash: line 10: black: command not found

~~~

**Assistant**

~~~
`StringLookup` now accepts a tensor as its `vocabulary`, and the issue's example runs and gives the right lookups. The lookup, `TextVectorization` and `FeatureSpace` tests pass on both the TensorFlow and JAX backends; I didn't run the rest of the Keras test suite.

**Fix:** your diagnosis was right. In `string_lookup.py`, `self.encoding` is now set before the parent constructor runs, because that constructor needs it to decode a tensor vocabulary. `TextVectorization` creates a `StringLookup` internally and failed with the same error, so this fixes it too.

**Second problem, also fixed:** once the constructor worked, saving a layer built this way failed with `Object of type bytes is not JSON serializable`. The layer's config held the tensor's raw bytes instead of text. The config now decodes them using the layer's `encoding`, for both `StringLookup` and `TextVectorization` (changes in `index_lookup.py` and `text_vectorization.py`).

**Tests:** I added tests to the existing files for `StringLookup`, covering:
- the issue's example, and vocabularies with and without mask/OOV tokens
- inverse lookup and TF-IDF with tensor weights
- a non-UTF-8 encoding
- saving and restoring the config
- empty and repeated vocabularies
- `set_vocabulary` with a tensor

`TextVectorization` and `IntegerLookup` each have a tensor vocabulary test too. `IntegerLookup` already worked, so its test only guards against regressions.
~~~

Session completed.
