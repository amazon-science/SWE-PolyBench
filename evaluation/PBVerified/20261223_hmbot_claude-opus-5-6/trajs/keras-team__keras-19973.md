# keras-team__keras-19973

Local evaluation result: resolved.

Submitted patch SHA-256: `039d6db7ab0df479aaa446ced2dce691a6e8938959bc2c095511fac36e6eeb3b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; cat keras/src/layers/attention/multi_head_attention.py; git log --oneline -- keras/src/layers/attention | head; grep -rn "query_shape\b.*value_shape\|must be equal" keras/src --include=*.py | head -40
~~~

**Result 1**

~~~
exit code 0, 0.4s
10a008fac Add `bool` support to `ops.nn.one_hot` and `ops.nn.multi_hot` for the Tensorflow backend. (#19972)
5c8363b4d fixing segment_max edge cases and add more exception handling (#19963)
297df87c1 Cast random.categorical seed to int32 in TF backend (#19966)
import collections
import math
import string

import numpy as np

from keras.src import backend
from keras.src import constraints
from keras.src import initializers
from keras.src import ops
from keras.src import regularizers
from keras.src.api_export import keras_export
from keras.src.layers.activations.softmax import Softmax
from keras.src.layers.core.einsum_dense import EinsumDense
from keras.src.layers.layer import Layer
from keras.src.layers.regularization.dropout import Dropout


@keras_export("keras.layers.MultiHeadAttention")
class MultiHeadAttention(Layer):
    """MultiHeadAttention layer.

    This is an implementation of multi-headed attention as described in the
    paper "Attention is all you Need"
    [Vaswani et al., 2017](https://arxiv.org/abs/1706.03762).
    If `query`, `key,` `value` are the same, then
    this is self-attention. Each timestep in `query` attends to the
    corresponding sequence in `key`, and returns a fixed-width vector.

    This layer first projects `query`, `key` and `value`. These are
    (effectively) a list of tensors of length `num_attention_heads`, where the
    corresponding shapes are `(batch_size, <query dimensions>, key_dim)`,
    `(batch_size, <key/value dimensions>, key_dim)`,
    `(batch_size, <key/value dimensions>, value_dim)`.

    Then, the query and key tensors are dot-producted and scaled. These are
    softmaxed to obtain attention probabilities. The value tensors are then
    interpolated by these probabilities, then concatenated back to a single
    tensor.

    Finally, the result tensor with the last dimension as `value_dim` can take
    a linear projection and return.

    Args:
        num_heads: Number of attention heads.
        key_dim: Size of each attention head for query and key.
        value_dim: Size of each attention head for value.
        dropout: Dropout probability.
        use_bias: Boolean, whether the dense layers use bias vectors/matrices.
        output_shape: The expected shape of an output tensor, besides the batch
            and sequence dims. If not specified, projects back to the query
            feature dim (the query input's last dimension).
        attention_axes: axes over which the attention is applied. `None` means
            attention over all axes, but batch, heads, and features.
        kernel_initializer: Initializer for dense layer kernels.
        bias_initializer: Initializer for dense layer biases.
        kernel_regularizer: Regularizer for dense layer kernels.
        bias_regularizer: Regularizer for dense layer biases.
        activity_regularizer: Regularizer for dense layer activity.
        kernel_constraint: Constraint for dense layer kernels.
        bias_constraint: Constraint for dense layer kernels.
        seed: Optional integer to seed the dropout layer.

    Call arguments:
        query: Query tensor of shape `(B, T, dim)`, where `B` is the batch size,
            `T` is the target sequence length, and dim is the feature dimension.
        value: Value tensor of shape `(B, S, dim)`, where `B` is the batch size,
            `S` is the source sequence length, and dim is the feature dimension.
        key: Optional key tensor of shape `(B, S, dim)`. If not given, will
            use `value` for both `key` and `value`, which is the most common
            case.
        attention_mask: a boolean mask of shape `(B, T, S)`, that prevents
            attention to certain positions. The boolean mask specifies which
            query elements can attend to which key elements, 1 indicates
            attention and 0 indicates no attention. Broadcasting can happen for
            the missing batch dimensions and the head dimension.
        return_attention_scores: A boolean to indicate whether the output should
            be `(attention_output, attention_scores)` if `True`, or
            `attention_output` if `False`. Defaults to `False`.
        training: Python boolean indicating whether the layer should behave in
            training mode (adding dropout) or in inference mode (no dropout).
            Will go with either using the training mode of the parent
            layer/model, or `False` (inference) if there is no parent layer.
        use_causal_mask: A boolean to indicate whether to apply a causal mask to
            prevent tokens from attending to future tokens (e.g., used in a
            decoder Transformer).

    Returns:
        attention_output: The result of the computation, of shape `(B, T, E)`,
            where `T` is for target sequence shapes and `E` is the query input
            last dimension if `output_shape` is `None`. Otherwise, the
            multi-head outputs are projected to the shape specified by
            `output_shape`.
        attention_scores: (Optional) multi-head attention coefficients over
            attention axes.
    """

    def __init__(
        self,
        num_heads,
        key_dim,
        value_dim=None,
        dropout=0.0,
        use_bias=True,
        output_shape=None,
        attention_axes=None,
        kernel_initializer="glorot_uniform",
        bias_initializer="zeros",
        kernel_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        bias_constraint=None,
        seed=None,
        **kwargs,
    ):
        super().__init__(**kwargs)
        self.supports_masking = True
        self._num_heads = num_heads
        self._key_dim = key_dim
        # Cache 1.0 / math.sqrt(self._key_dim).
        self._inverse_sqrt_key_dim = None
        self._value_dim = value_dim if value_dim else key_dim
        self._dropout = dropout
        self._use_bias = use_bias
        self._output_shape = outp
...[16854 characters omitted]...
 True,  True,  True]]]
        ```

        Args:
            query: query tensor of shape `(B, T, ...)`.
            value: value tensor of shape `(B, S, ...)` (optional, defaults to
                query).

        Returns:
            mask: a boolean tensor of shape `(1, T, S)` containing a lower
                triangular matrix of shape `(T, S)`.
        """
        q_seq_length = ops.shape(query)[1]
        v_seq_length = q_seq_length if value is None else ops.shape(value)[1]
        ones_mask = ops.ones((1, q_seq_length, v_seq_length), dtype="int32")
        row_index = ops.cumsum(ones_mask, axis=-2)
        col_index = ops.cumsum(ones_mask, axis=-1)
        return ops.greater_equal(row_index, col_index)

    def compute_output_shape(
        self,
        query_shape,
        value_shape,
        key_shape=None,
    ):
        if key_shape is None:
            key_shape = value_shape

        if query_shape[-1] != value_shape[-1]:
            raise ValueError(
                "The last dimension of `query_shape` and `value_shape` "
                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
                "Received: query_shape={query_shape}, value_shape={value_shape}"
            )

        if value_shape[1:-1] != key_shape[1:-1]:
            raise ValueError(
                "All dimensions of `value` and `key`, except the last one, "
                f"must be equal. Received: value_shape={value_shape} and "
                f"key_shape={key_shape}"
            )

        if self._output_shape:
            return query_shape[:-1] + self._output_shape

        return query_shape

    def compute_output_spec(
        self,
        query,
        value,
        key=None,
        query_mask=None,
        value_mask=None,
        key_mask=None,
        attention_mask=None,
        return_attention_scores=False,
        training=None,
        use_causal_mask=False,
    ):
        if key is not None:
            key_shape = key.shape
        else:
            key_shape = None
        output_shape = self.compute_output_shape(
            query.shape, value.shape, key_shape
        )
        output_spec = backend.KerasTensor(
            output_shape, dtype=self.compute_dtype
        )
        if return_attention_scores:
            length = query.shape[1]
            attention_shape = (query.shape[0], self.num_heads, length, length)
            return output_spec, backend.KerasTensor(
                attention_shape, dtype=self.compute_dtype
            )
        return output_spec


def _index_to_einsum_variable(i):
    """Coverts an index to a einsum variable name.

    We simply map indices to lowercase characters, e.g. 0 -> 'a', 1 -> 'b'.
    """
    return string.ascii_lowercase[i]


def _build_attention_equation(rank, attn_axes):
    """Builds einsum equations for the attention computation.

    Query, key, value inputs after projection are expected to have the shape as:
    `(bs, <non-attention dims>, <attention dims>, num_heads, channels)`.
    `bs` and `<non-attention dims>` are treated as `<batch dims>`.

    The attention operations can be generalized:
    1. Query-key dot product:
        (<batch dims>, <query attention dims>, num_heads, channels),
        (<batch dims>, <key attention dims>, num_heads, channels) ->
        (<batch dims>, num_heads, <query attention dims>, <key attention dims>)
    2. Combination:
        (<batch dims>, num_heads, <query attention dims>, <key attention dims>),
        (<batch dims>, <value attention dims>, num_heads, channels) -> (<batch
        dims>, <query attention dims>, num_heads, channels)

    Args:
        rank: Rank of query, key, value tensors.
        attn_axes: List/tuple of axes, `[-1, rank)`,
            that attention will be applied to.

    Returns:
        Einsum equations.
    """
    target_notation = ""
    for i in range(rank):
        target_notation += _index_to_einsum_variable(i)
    # `batch_dims` includes the head dim.
    batch_dims = tuple(np.delete(range(rank), attn_axes + (rank - 1,)))
    letter_offset = rank
    source_notation = ""
    for i in range(rank):
        if i in batch_dims or i == rank - 1:
            source_notation += target_notation[i]
        else:
            source_notation += _index_to_einsum_variable(letter_offset)
            letter_offset += 1

    product_notation = "".join(
        [target_notation[i] for i in batch_dims]
        + [target_notation[i] for i in attn_axes]
        + [source_notation[i] for i in attn_axes]
    )
    dot_product_equation = "%s,%s->%s" % (
        source_notation,
        target_notation,
        product_notation,
    )
    attn_scores_rank = len(product_notation)
    combine_equation = "%s,%s->%s" % (
        product_notation,
        source_notation,
        target_notation,
    )
    return dot_product_equation, combine_equation, attn_scores_rank


def _build_proj_equation(free_dims, bound_dims, output_dims):
    """Builds an einsum equation for projections inside multi-head attention."""
    input_str = ""
    kernel_str = ""
    output_str = ""
    bias_axes = ""
    letter_offset = 0
    for i in range(free_dims):
        char = _index_to_einsum_variable(i + letter_offset)
        input_str += char
        output_str += char

    letter_offset += free_dims
    for i in range(bound_dims):
        char = _index_to_einsum_variable(i + letter_offset)
        input_str += char
        kernel_str += char

    letter_offset += bound_dims
    for i in range(output_dims):
        char = _index_to_einsum_variable(i + letter_offset)
        kernel_str += char
        output_str += char
        bias_axes += char
    equation = f"{input_str},{kernel_str}->{output_str}"

    return equation, bias_axes, len(output_str)


def _get_output_shape(output_rank, known_last_dims):
    return [None] * (output_rank - len(known_last_dims)) + list(known_last_dims)
453350220 Introduce `DTypePolicyMap` (#19858)
da83683f5 Add seed arg to MHA layer.
1937d487b Generate API (#19530)
keras/src/ops/math_test.py:1427:            ValueError, "The shape of `window` must be equal to"
keras/src/layers/attention/multi_head_attention.py:592:        if query_shape[-1] != value_shape[-1]:
keras/src/layers/attention/multi_head_attention.py:594:                "The last dimension of `query_shape` and `value_shape` "
keras/src/layers/attention/multi_head_attention.py:595:                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
keras/src/layers/attention/multi_head_attention.py:596:                "Received: query_shape={query_shape}, value_shape={value_shape}"
keras/src/layers/attention/multi_head_attention.py:602:                f"must be equal. Received: value_shape={value_shape} and "
keras/src/layers/attention/grouped_query_attention.py:395:        if query_shape[-1] != value_shape[-1]:
keras/src/layers/attention/grouped_query_attention.py:397:                "The last dimension of `query_shape` and `value_shape` "
keras/src/layers/attention/grouped_query_attention.py:398:                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
keras/src/layers/attention/grouped_query_attention.py:399:                "Received: query_shape={query_shape}, value_shape={value_shape}"
keras/src/layers/attention/grouped_query_attention.py:405:                f"must be equal. Received: value_shape={value_shape} and "
keras/src/layers/attention/grouped_query_attention_test.py:20:            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
keras/src/layers/attention/grouped_query_attention_test.py:39:            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
keras/src/layers/attention/grouped_query_attention_test.py:81:            query_shape, value_shape, key_shape
keras/src/layers/attention/grouped_query_attention_test.py:89:    def test_shape_mismatch_error(self, query_shape, value_shape, key_shape):
keras/src/layers/attention/grouped_query_attention_test.py:96:        with self.assertRaisesRegex(ValueError, r"must be equal"):
keras/src/layers/attention/grouped_query_attention_test.py:97:            layer.compute_output_shape(query_shape, value_shape, key_shape)
keras/src/layers/attention/multi_head_attention_test.py:25:            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
keras/src/layers/attention/multi_head_attention_test.py:44:            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
keras/src/layers/attention/multi_head_attention_test.py:128:            query_shape, value_shape, key_shape
keras/src/layers/attention/multi_head_attention_test.py:142:    def test_shape_mismatch_error(self, query_shape, value_shape, key_shape):
keras/src/layers/attention/multi_head_attention_test.py:149:        with self.assertRaisesRegex(ValueError, r"must be equal"):
keras/src/layers/attention/multi_head_attention_test.py:150:            layer.compute_output_shape(query_shape, value_shape, key_shape)
keras/src/applications/imagenet_utils.py:313:        If weights='imagenet' input channels must be equal to 3.
keras/src/backend/jax/math.py:171:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/jax/math.py:226:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/numpy/math.py:213:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/numpy/math.py:262:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/tensorflow/math.py:174:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/tensorflow/math.py:227:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/torch/math.py:259:                "The shape of `window` must be equal to [sequence_length]."
keras/src/backend/torch/math.py:321:                "The shape of `window` must be equal to [sequence_length]."

~~~

#### 2. bash

~~~
cd /testbed && cat keras/src/layers/attention/multi_head_attention_test.py; ls keras/src/layers/attention; cat ~/.keras/keras.json; pip list 2>/dev/null | grep -i "torch\|tensorflow\|jax"
~~~

**Result 2**

~~~
exit code 0, 0.7s
import os

import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import constraints
from keras.src import dtype_policies
from keras.src import initializers
from keras.src import layers
from keras.src import models
from keras.src import saving
from keras.src import testing


class MultiHeadAttentionTest(testing.TestCase, parameterized.TestCase):
    def test_basics(self):
        self.run_layer_test(
            layers.MultiHeadAttention,
            init_kwargs={
                "num_heads": 2,
                "key_dim": 2,
            },
            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
            expected_output_shape=(2, 8, 16),
            expected_num_trainable_weights=8,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=0,
            expected_num_losses=0,
            supports_masking=True,
            run_training_check=False,
        )

        self.run_layer_test(
            layers.MultiHeadAttention,
            init_kwargs={
                "num_heads": 2,
                "key_dim": 2,
                "value_dim": 4,
                "use_bias": False,
                "dropout": 0.5,
            },
            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
            expected_output_shape=(2, 8, 16),
            expected_num_trainable_weights=4,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
            run_training_check=False,
        )

    @parameterized.named_parameters(
        ("4d_inputs_1freebatch_mask2", (3, 4), (3, 2), (4, 2), (2,)),
        ("4d_inputs_1freebatch_mask3", (3, 4), (3, 2), (3, 4, 2), (2,)),
        ("4d_inputs_1freebatch_mask4", (3, 4), (3, 2), (3, 2, 4, 2), (2,)),
        ("4d_inputs_2d_attention", (3, 4), (3, 2), (3, 4, 3, 2), (1, 2)),
        ("5d_inputs_2d_attention", (5, 3, 4), (5, 3, 2), (3, 4, 3, 2), (2, 3)),
        (
            "5d_inputs_2d_attention_fullmask",
            (5, 3, 4),
            (5, 3, 2),
            (5, 3, 4, 3, 2),
            (2, 3),
        ),
    )
    def test_high_dim_attention(
        self, q_dims, v_dims, mask_dims, attention_axes
    ):
        batch_size, hidden_size = 3, 8
        query_shape = (batch_size,) + q_dims + (hidden_size,)
        value_shape = (batch_size,) + v_dims + (hidden_size,)
        self.run_layer_test(
            layers.MultiHeadAttention,
            init_kwargs={
                "num_heads": 2,
                "key_dim": 2,
                "attention_axes": attention_axes,
            },
            input_shape={
                "query_shape": query_shape,
                "value_shape": value_shape,
            },
            expected_output_shape=query_shape,
            expected_num_trainable_weights=8,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=0,
            expected_num_losses=0,
            supports_masking=True,
            run_training_check=False,
        )

    @parameterized.named_parameters(
        ("without_key_same_proj", (4, 8), (2, 8), None, None),
        ("with_key_same_proj", (4, 8), (2, 8), (2, 3), None),
        ("wihtout_key_different_proj", (4, 8), (2, 8), None, (3, 4)),
        ("with_key_different_proj", (4, 8), (2, 8), (2, 3), (1, 5)),
        ("high_dim_same_proj", (4, 2, 3, 8), (1, 1, 5, 8), (1, 1, 5, 2), None),
        (
            "high_dim_different_proj",
            (4, 2, 3, 8),
            (1, 1, 5, 8),
            (1, 1, 5, 2),
            (3, 2),
        ),
    )
    def test_compute_output_shape(
        self, query_dims, value_dims, key_dims, output_shape
    ):
        """Test computed shape is equal to the layer output's shape."""
        layer = layers.MultiHeadAttention(
            num_heads=2,
            key_dim=2,
            value_dim=2,
            output_shape=output_shape,
        )
        batch_size = 7
        query_shape = (batch_size,) + query_dims
        value_shape = (batch_size,) + value_dims
        key_shape = (batch_size,) + key_dims if key_dims else None

        query = np.ones(query_shape)
        value = np.ones(value_shape)
        key = np.ones(key_shape) if key_shape else None
        output = layer(query=query, value=value, key=key)
        comp_output_shape = layer.compute_output_shape(
            query_shape, value_shape, key_shape
        )
        self.assertEqual(output.shape, comp_output_shape)

    @parameterized.named_parameters(
        ("query_value_dim_mismatch", (2, 4, 8), (2, 2, 7), 2),
        ("key_value_dim_mismatch", (2, 4, 8), (2, 2, 8), (2, 1, 7)),
        (
            "key_value_dim_mismatch_high_dim",
            (2, 4, 2, 3, 8),
            (2, 1, 1, 5, 8),
            (2, 1, 15, 5, 2),
        ),
    )
    def test_shape_mismatch_error(self, query_shape, value_shape, key_shape):
        """Test dimension mismatches"""
        layer = layers.MultiHeadAttention(
            num_heads=4,
            key_dim=2,
            value_dim=2,
        )
        with self.assertRaisesRegex(ValueError, r"must be equal"):
            layer.compute_output_shape(query_shape, value_shape, key_shape)

    def test_initializer(self):
        # Test with a specified initializer.
        layer = layers.MultiHeadAttention(
            num_heads=12,
            key_dim=64,
            kernel_initializer=initializers.TruncatedNormal(stddev=0.02),
        )
        layer.build((2, 4, 8), (2, 4, 8))

        # Make sure the sub layers have different kernel init value.
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._key_dense.kernel,
        )
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._value_dense.kernel,
        )
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._output_dense.kernel,
        )

    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_query_mask_propagation(self):
        """Test automatic propagation of the query's mask."""
        layer = layers.MultiHeadAttention(num_heads=2, key_dim=2)
        self.assertTrue(layer.supports_masking)
        query = np.array([[1, 2, 3, 0, 0], [3, 3, 1, 1, 2], [1, 0, 0, 0, 0]])
        masked_query = layers.Embedding(4, 8, mask_zero=True)(query)
        value = np.random.normal(size=(3, 3, 8))
        output = layer(query=masked_query, value=value)
        self.assertAllClose(masked_query._keras_mask, output._keras_mask)

    @parameterized.named_parameters(("causal", True), ("not_causal", 0))
    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_masking(self, use_causal_mask):
        """Test that the value and causal masks are taken into account."""
        layer = layers.MultiHeadAttention(num_heads=2, key_dim=2)
        query = np.array([[1, 2, 3, 0, 0], [3, 3, 1, 1, 2], [1, 0, 0, 0, 0]])
        masked_query = layers.Embedding(4, 8, mask_zero=True)(query)
        value = np.array([[5, 4, 0], [3, 0, 0], [2, 1, 1]])
        masked_value = layers.Embedding(6, 8, mask_zero=True)(value)
        output = layer(
            query=masked_query,
            value=masked_value,
            use_causal_mask=use_causal_mask,
        )
        mask = np.array(
            [[[1, 1, 0]] * 3 + [[0, 0, 0]] * 2]
            + [[[1, 0, 0]] * 5]
            + [[[1, 1, 1]] + [[0, 0, 0]] * 4]
        ).astype(bool)
        if use_causal_mask:
            mask = mask & np.array(
                [[[1, 0, 0], [1, 1, 0]] + [[1, 1, 1]] * 3]
            ).astype(bool)
        del masked_query._keras_mask
        del masked_value._keras_mask
        output_with_manual_mask = layer(
            query=masked_query, value=masked_value, attention_mask=mask
        )
        self.assertAllClose(output, output_with_manual_mask)

    def test_correctness(self):
        query = np.array([[[1.0, 0.0], [0.0, 1.0]]])
        key = np.array([[[0.0, 1.0], [1.0, 0.0]]])
        value = np.array([[[1.0, 2.0], [3.0, 4.0]]])

        # Setup layer.
        num_heads = 2
        key_dim = 2
        layer = layers.MultiHeadAttention(
            num_heads=num_heads,
            key_dim=key_dim,
        )
        layer.build(query.shape, key.shape, value.shape)

        # Set layer weights.
        kernel = np.identity(key_dim)
        # To get an identity kernel we need to add a head dim and repeat on it.
        kernel = np.repeat(kernel[:, np.newaxis, :], num_heads, axis=1)
        # Zeros for all biases.
        bias = np.zeros((2, 2))
        output_bias = np.zeros((2,))
        layer.set_weights([kernel, bias] * 3 + [kernel, output_bias])

        # Call layer and assert output.
        output, scores = layer(
            query=query,
            value=value,
            key=key,
            return_attention_scores=True,
        )
        self.assertAllClose(output, [[[5.679, 5.679], [4.32, 4.32]]], atol=1e-3)
        self.assertAllClose(
            scores,
            [[[[0.33, 0.67], [0.67, 0.33]], [[0.33, 0.67], [0.67, 0.33]]]],
            atol=1e-3,
        )

    def test_mha_constraints(self):
        query = np.array([[[1.0, 0.0], [0.0, 1.0]]])
        key = np.array([[[0.0, 1.0], [1.0, 0.0]]])
        value = np.array([[[1.0, 2.0], [3.0, 4.0]]])
        num_heads = 2
        key_dim = 2
        layer = layers.MultiHeadAttention(
            num_heads=num_heads,
            key_dim=key_dim,
            kernel_constraint="non_neg",
        )
        layer.build(query.shape, key.shape, value.shape)
        self.assertIsInstance(
            layer._query_dense.kernel.constraint, constraints.NonNeg
        )
        self.assertIsInstance(
            layer._value_dense.kernel.constraint, constraints.NonNeg
        )
        self.assertIsInstance(
            layer._key_dense.kernel.constraint, constraints.NonNeg
        )
        layer = layers.MultiHeadAttention(
            num_heads=num_heads,
            key_dim=key_dim,
            bias_constraint="non_neg",
        )
        layer.build(query.shape, key.shape, value.shape)
        self.assertIsInstance(
            layer._query_dense.bias.constraint, constraints.NonNeg
        )
        self.assertIsInstance(
            layer._value_dense.bias.constraint, constraints.NonNeg
        )
        self.assertIsInstance(
            layer._key_dense.bias.constraint, constraints.NonNeg
        )

    @pytest.mark.requires_trainable_backend
    def test_lora(self):
        query = np.array([[[1.0, 0.0], [0.0, 1.0]]])
        key = np.array([[[0.0, 1.0], [1.0, 0.0]]])
        value = np.array([[[1.0, 2.0], [3.0, 4.0]]])
        layer = layers.MultiHeadAttention(
            num_heads=3,
            key_dim=8,
            use_bias=False,
        )
        layer.build(query.shape, key.shape, value.shape)
        layer.query_dense.enable_lora(2)
        layer.key_dense.enable_lora(2)
        layer.value_dense.enable_lora(2)

        self.assertLen(layer.trainable_variables, 7)
        self.assertLen(layer.non_trainable_variables, 3)

        # Try eager call
        x = {
            "query": query,
            "key": key,
            "value": value,
        }
        y = np.random.random((1, 2, 2))
        _ = layer(**x)

        # Try calling fit()
        inputs = {
            "query": layers.Input((2, 2)),
            "key": layers.Input((2, 2)),
            "value": layers.Input((2, 2)),
        }
        outputs = layer(inputs["query"], inputs["key"], inputs["value"])
        model = models.Model(inputs, outputs)
        model.compile(optimizer="sgd", loss="mse")
        model.fit(x, y)

        # Try saving and reloading the model
        temp_filepath = os.path.join(self.get_temp_dir(), "lora_model.keras")
        model.save(temp_filepath)

        new_model = saving.load_model(temp_filepath)
        self.assertAllClose(model.predict(x), new_model.predict(x))

        # Try saving and reloading the model's weights only
        temp_filepath = os.path.join(
            self.get_temp_dir(), "lora_model.weights.h5"
        )
        model.save_weights(temp_filepath)

        # Load the file into a fresh, non-lora model
        inputs = {
            "query": layers.Input((2, 2)),
            "key": layers.Input((2, 2)),
            "value": layers.Input((2, 2)),
        }
        outputs = layers.MultiHeadAttention(
            num_heads=3,
            key_dim=8,
            use_bias=False,
        )(inputs["query"], inputs["key"], inputs["value"])
        new_model = models.Model(inputs, outputs)

        new_model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(x), new_model.predict(x))

        # Try loading a normal checkpoint into a lora model
        new_model.save_weights(temp_filepath)
        model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(x), new_model.predict(x))

    @parameterized.parameters([((1, 2, 3),), ((2, 3, 5),)])
    def test_symbolic_return_attention_scores(self, shape):
        mha = layers.MultiHeadAttention(num_heads=4, key_dim=2)
        x = layers.Input(batch_shape=shape)
        y = layers.Input(batch_shape=shape)
        symbolic_out = mha(x, y, return_attention_scores=True)
        self.assertLen(symbolic_out, 2)

        x = np.random.random(shape)
        y = np.random.random(shape)
        out = mha(x, y, return_attention_scores=True)
        self.assertLen(out, 2)
        self.assertEqual(symbolic_out[0].shape, out[0].shape)
        self.assertEqual(symbolic_out[1].shape, out[1].shape)

    def test_dtype_policy_map(self):
        quantized_policy = dtype_policies.QuantizedDTypePolicy(
            "int8", "float32"
        )
        policy_map = dtype_policies.DTypePolicyMap()

        # Preset the quantized policy
        policy_map["mha/query"] = quantized_policy
        policy_map["mha/key"] = quantized_policy
        policy_map["mha/value"] = quantized_policy
        query = np.array([[[1.0, 0.0], [0.0, 1.0]]])
        key = np.array([[[0.0, 1.0], [1.0, 0.0]]])
        value = np.array([[[1.0, 2.0], [3.0, 4.0]]])
        layer = layers.MultiHeadAttention(
            num_heads=3, key_dim=8, use_bias=False, dtype=policy_map, name="mha"
        )
        layer.build(query.shape, key.shape, value.shape)

        # Sublayers should be quantized
        self.assertDType(layer._query_dense._kernel, "int8")
        self.assertDType(layer._key_dense._kernel, "int8")
        self.assertDType(layer._value_dense._kernel, "int8")
__init__.py
additive_attention.py
additive_attention_test.py
attention.py
attention_test.py
grouped_query_attention.py
grouped_query_attention_test.py
multi_head_attention.py
multi_head_attention_test.py
cat: /root/.keras/keras.json: No such file or directory
jax                     0.4.30
jaxlib                  0.4.30
tensorflow              2.20.0

~~~

#### 3. bash

~~~
cd /testbed && sed -n 110,330p keras/src/layers/attention/multi_head_attention.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        bias_constraint=None,
        seed=None,
        **kwargs,
    ):
        super().__init__(**kwargs)
        self.supports_masking = True
        self._num_heads = num_heads
        self._key_dim = key_dim
        # Cache 1.0 / math.sqrt(self._key_dim).
        self._inverse_sqrt_key_dim = None
        self._value_dim = value_dim if value_dim else key_dim
        self._dropout = dropout
        self._use_bias = use_bias
        self._output_shape = output_shape
        self._kernel_initializer = initializers.get(kernel_initializer)
        self._bias_initializer = initializers.get(bias_initializer)
        self._kernel_regularizer = regularizers.get(kernel_regularizer)
        self._bias_regularizer = regularizers.get(bias_regularizer)
        self._activity_regularizer = regularizers.get(activity_regularizer)
        self._kernel_constraint = constraints.get(kernel_constraint)
        self._bias_constraint = constraints.get(bias_constraint)
        if isinstance(attention_axes, int):
            attention_axes = (attention_axes,)
        elif attention_axes and not isinstance(attention_axes, (list, tuple)):
            raise ValueError(
                "`attention_axes` must be an int, list, or tuple."
                f"Received: attention_axes={attention_axes}"
            )
        self._attention_axes = attention_axes
        self.seed = seed

    @property
    def num_heads(self):
        return self._num_heads

    @property
    def key_dim(self):
        return self._key_dim

    @property
    def value_dim(self):
        return self._value_dim

    @property
    def dropout(self):
        return self._dropout

    @property
    def use_bias(self):
        return self._use_bias

    @property
    def output_shape(self):
        return self._output_shape

    @property
    def attention_axes(self):
        return self._attention_axes

    def get_config(self):
        base_config = super().get_config()
        config = {
            "num_heads": self._num_heads,
            "key_dim": self._key_dim,
            "value_dim": self._value_dim,
            "dropout": self._dropout,
            "use_bias": self._use_bias,
            "output_shape": self._output_shape,
            "attention_axes": self._attention_axes,
            "kernel_initializer": initializers.serialize(
                self._kernel_initializer
            ),
            "bias_initializer": initializers.serialize(self._bias_initializer),
            "kernel_regularizer": regularizers.serialize(
                self._kernel_regularizer
            ),
            "bias_regularizer": regularizers.serialize(self._bias_regularizer),
            "activity_regularizer": regularizers.serialize(
                self._activity_regularizer
            ),
            "kernel_constraint": constraints.serialize(self._kernel_constraint),
            "bias_constraint": constraints.serialize(self._bias_constraint),
            "seed": self.seed,
        }
        return {**base_config, **config}

    def build(
        self,
        query_shape,
        value_shape,
        key_shape=None,
    ):
        """Builds layers and variables.

        Args:
            query_shape: Shape of the `query` tensor.
            value_shape: Shape of the `value` tensor.
            key: Optional shape of the `key` tensor.
        """
        key_shape = value_shape if key_shape is None else key_shape
        query_rank = len(query_shape)
        value_rank = len(value_shape)
        key_rank = len(key_shape)
        einsum_equation, bias_axes, output_rank = _build_proj_equation(
            query_rank - 1, bound_dims=1, output_dims=2
        )
        self._query_dense = EinsumDense(
            einsum_equation,
            output_shape=_get_output_shape(
                output_rank - 1, [self._num_heads, self._key_dim]
            ),
            bias_axes=bias_axes if self._use_bias else None,
            name="query",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._query_dense.build(query_shape)
        einsum_equation, bias_axes, output_rank = _build_proj_equation(
            key_rank - 1, bound_dims=1, output_dims=2
        )
        self._key_dense = EinsumDense(
            einsum_equation,
            output_shape=_get_output_shape(
                output_rank - 1, [self._num_heads, self._key_dim]
            ),
            bias_axes=bias_axes if self._use_bias else None,
            name="key",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._key_dense.build(key_shape)
        einsum_equation, bias_axes, output_rank = _build_proj_equation(
            value_rank - 1, bound_dims=1, output_dims=2
        )
        self._value_dense = EinsumDense(
            einsum_equation,
            output_shape=_get_output_shape(
                output_rank - 1, [self._num_heads, self._value_dim]
            ),
            bias_axes=bias_axes if self._use_bias else None,
            name="value",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._value_dense.build(value_shape)

        # Builds the attention computations for multi-head dot product
        # attention.  These computations could be wrapped into the keras
        # attention layer once it supports multi-head einsum computations.
        self._build_attention(output_rank)
        self._output_dense = self._make_output_dense(
            query_shape,
            self._get_common_kwargs_for_sublayer(),
            "attention_output",
        )
        output_dense_input_shape = list(
            self._query_dense.compute_output_shape(query_shape)
        )
        output_dense_input_shape[-1] = self._value_dim
        self._output_dense.build(tuple(output_dense_input_shape))
        self.built = True

    @property
    def query_dense(self):
        return self._query_dense

    @property
    def key_dense(self):
        return self._key_dense

    @property
    def value_dense(self):
        return self._value_dense

    @property
    def output_dense(self):
        return self._output_dense

    def _get_common_kwargs_for_sublayer(self):
        common_kwargs = dict(
            kernel_regularizer=self._kernel_regularizer,
            bias_regularizer=self._bias_regularizer,
            activity_regularizer=self._activity_regularizer,
            kernel_constraint=self._kernel_constraint,
            bias_constraint=self._bias_constraint,
            dtype=self.dtype_policy,
        )
        # Create new clone of kernel/bias initializer, so that we don't reuse
        # the initializer instance, which could lead to same init value since
        # initializer is stateless.
        kernel_initializer = self._kernel_initializer.__class__.from_config(
            self._kernel_initializer.get_config()
        )
        bias_initializer = self._bias_initializer.__class__.from_config(
            self._bias_initializer.get_config()
        )
        common_kwargs["kernel_initializer"] = kernel_initializer
        common_kwargs["bias_initializer"] = bias_initializer
        return common_kwargs

    def _make_output_dense(self, query_shape, common_kwargs, name=None):
        """Builds the output projection matrix.

        Args:
            free_dims: Number of free dimensions for einsum equation building.
            common_kwargs: Common keyword arguments for einsum layer.
            name: Name for the projection layer.

        Returns:
            Projection layer.
        """
        query_rank = len(query_shape)
        if self._output_shape:
            if not isinstance(self._output_shape, collections.abc.Sized):
                output_shape = [self._output_shape]
            else:
                output_shape = self._output_shape
        else:
            output_shape = [query_shape[-1]]
        einsum_equation, bias_axes, output_rank = _build_proj_equation(
            query_rank - 1, bound_dims=2, output_dims=len(output_shape)

~~~

#### 4. bash

~~~
cd /testbed && sed -n 12,240p keras/src/layers/attention/grouped_query_attention.py; echo -------; sed -n 375,450p keras/src/layers/attention/grouped_query_attention.py
~~~

**Result 4**

~~~
exit code 0, 0.1s
@keras_export("keras.layers.GroupQueryAttention")
class GroupedQueryAttention(Layer):
    """Grouped Query Attention layer.

    This is an implementation of grouped-query attention introduced by
    [Ainslie et al., 2023](https://arxiv.org/abs/2305.13245). Here
    `num_key_value_heads` denotes number of groups, setting
    `num_key_value_heads` to 1 is equivalent to multi-query attention, and
    when `num_key_value_heads` is equal to `num_query_heads` it is equivalent
    to multi-head attention.

    This layer first projects `query`, `key`, and `value` tensors. Then, `key`
    and `value` are repeated to match the number of heads of `query`.

    Then, the `query` is scaled and dot-producted with `key` tensors. These are
    softmaxed to obtain attention probabilities. The value tensors are then
    interpolated by these probabilities and concatenated back to a single
    tensor.

    Args:
        head_dim: Size of each attention head.
        num_query_heads: Number of query attention heads.
        num_key_value_heads: Number of key and value attention heads.
        dropout: Dropout probability.
        use_bias: Boolean, whether the dense layers use bias vectors/matrices.
        kernel_initializer: Initializer for dense layer kernels.
        bias_initializer: Initializer for dense layer biases.
        kernel_regularizer: Regularizer for dense layer kernels.
        bias_regularizer: Regularizer for dense layer biases.
        activity_regularizer: Regularizer for dense layer activity.
        kernel_constraint: Constraint for dense layer kernels.
        bias_constraint: Constraint for dense layer kernels.

    Call arguments:
        query: Query tensor of shape `(batch_dim, target_seq_len, feature_dim)`,
            where `batch_dim` is batch size, `target_seq_len` is the length of
            target sequence, and `feature_dim` is dimension of feature.
        value: Value tensor of shape `(batch_dim, source_seq_len, feature_dim)`,
            where `batch_dim` is batch size, `source_seq_len` is the length of
            source sequence, and `feature_dim` is dimension of feature.
        key: Optional key tensor of shape
            `(batch_dim, source_seq_len, feature_dim)`. If not given, will use
            `value` for both `key` and `value`, which is most common case.
        attention_mask: A boolean mask of shape
            `(batch_dim, target_seq_len, source_seq_len)`, that prevents
            attention to certain positions. The boolean mask specifies which
            query elements can attend to which key elements, where 1 indicates
            attention and 0 indicates no attention. Broadcasting can happen for
            the missing batch dimensions and the head dimension.
        return_attention_scores: A boolean to indicate whether the output
            should be `(attention_output, attention_scores)` if `True`, or
            `attention_output` if `False`. Defaults to `False`.
        training: Python boolean indicating whether the layer should behave in
            training mode (adding dropout) or in inference mode (no dropout).
            Will go with either using the training mode of the parent
            layer/model or `False` (inference) if there is no parent layer.
        use_causal_mask: A boolean to indicate whether to apply a causal mask to
            prevent tokens from attending to future tokens (e.g., used in a
            decoder Transformer).

    Returns:
        attention_output: Result of the computation, of shape
            `(batch_dim, target_seq_len, feature_dim)`, where `target_seq_len`
            is for target sequence length and `feature_dim` is the query input
            last dim.
        attention_scores: (Optional) attention coefficients of shape
            `(batch_dim, num_query_heads, target_seq_len, source_seq_len)`.
    """

    def __init__(
        self,
        head_dim,
        num_query_heads,
        num_key_value_heads,
        dropout=0.0,
        use_bias=True,
        kernel_initializer="glorot_uniform",
        bias_initializer="zeros",
        kernel_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        bias_constraint=None,
        **kwargs,
    ):
        super().__init__(**kwargs)
        self.supports_masking = True
        self.head_dim = head_dim
        self.num_query_heads = num_query_heads
        self.num_key_value_heads = num_key_value_heads
        if num_query_heads % num_key_value_heads != 0:
            raise ValueError(
                "`num_query_heads` must be divisible"
                " by `num_key_value_heads`."
            )
        self.num_repeats = num_query_heads // num_key_value_heads
        self.dropout = dropout
        self.use_bias = use_bias
        self.kernel_initializer = initializers.get(kernel_initializer)
        self.bias_initializer = initializers.get(bias_initializer)
        self.kernel_regularizer = regularizers.get(kernel_regularizer)
        self.bias_regularizer = regularizers.get(bias_regularizer)
        self.activity_regularizer = regularizers.get(activity_regularizer)
        self.kernel_constraint = constraints.get(kernel_constraint)
        self.bias_constraint = constraints.get(bias_constraint)

    def build(
        self,
        query_shape,
        value_shape,
        key_shape=None,
    ):
        # Einsum variables:
        # b = batch size
        # q = query length
        # k = key/value length
        # m = model dim
        # u = num query heads
        # v = num key/value heads
        # h = head dim
        key_shape = value_shape if key_shape is None else key_shape
        self.feature_dim = query_shape[-1]
        self._query_dense = EinsumDense(
            "bqm,muh->bquh",
            output_shape=(None, self.num_query_heads, self.head_dim),
            bias_axes="uh" if self.use_bias else None,
            name="query",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._query_dense.build(query_shape)

        self._key_dense = EinsumDense(
            "bkm,mvh->bkvh",
            output_shape=(None, self.num_key_value_heads, self.head_dim),
            bias_axes="vh" if self.use_bias else None,
            name="key",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._key_dense.build(key_shape)

        self._value_dense = EinsumDense(
            "bkm,mvh->bkvh",
            output_shape=(None, self.num_key_value_heads, self.head_dim),
            bias_axes="vh" if self.use_bias else None,
            name="value",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._value_dense.build(value_shape)

        self._softmax = Softmax(axis=-1, dtype=self.dtype_policy)
        self._dropout_layer = Dropout(
            rate=self.dropout, dtype=self.dtype_policy
        )

        self._dot_product_equation = "bquh,bkuh->buqk"
        self._combine_equation = "buqk,bkuh->bquh"

        self._output_dense = EinsumDense(
            "bquh,uhm->bqm",
            output_shape=(None, self.feature_dim),
            bias_axes="m" if self.use_bias else None,
            name="attention_output",
            **self._get_common_kwargs_for_sublayer(),
        )
        self._output_dense.build(
            (None, None, self.num_query_heads, self.head_dim)
        )
        self.built = True

    def _get_common_kwargs_for_sublayer(self):
        common_kwargs = dict(
            kernel_regularizer=self.kernel_regularizer,
            bias_regularizer=self.bias_regularizer,
            activity_regularizer=self.activity_regularizer,
            kernel_constraint=self.kernel_constraint,
            bias_constraint=self.bias_constraint,
            dtype=self.dtype_policy,
        )
        # Create new clone of kernel/bias initializer, so that we don't reuse
        # the initializer instance, which could lead to same init value since
        # initializer is stateless.
        kernel_initializer = self.kernel_initializer.__class__.from_config(
            self.kernel_initializer.get_config()
        )
        bias_initializer = self.bias_initializer.__class__.from_config(
            self.bias_initializer.get_config()
        )
        common_kwargs["kernel_initializer"] = kernel_initializer
        common_kwargs["bias_initializer"] = bias_initializer
        return common_kwargs

    def call(
        self,
        query,
        value,
        key=None,
        query_mask=None,
        value_mask=None,
        key_mask=None,
        attention_mask=None,
        return_attention_scores=False,
        training=None,
        use_causal_mask=False,
    ):
        if key is None:
            key = value

        attention_mask = self._compute_attention_mask(
            query,
            value,
            query_mask=query_mask,
            value_mask=value_mask,
            key_mask=key_mask,
            attention_mask=attention_mask,
            use_causal_mask=use_causal_mask,
        )

        query = self._query_dense(query)
        key = self._key_dense(key)
        value = self._value_dense(value)

        key = ops.repeat(
            key, self.num_repeats, axis=2
        )  # (batch_dim, source_seq_len, query_heads, head_dim)
        value = ops.repeat(
            value, self.num_repeats, axis=2
        )  # (batch_dim, source_seq_len, query_heads, head_dim)

        output, scores = self._compute_attention(
-------
        if attention_mask is not None:
            # The expand dim happens starting from the `num_heads` dimension,
            # (<batch_dims>, num_heads, <query_attention_dims,
            # key_attention_dims>)
            mask_expansion_axis = -1 * 2 - 1
            for _ in range(len(scores.shape) - len(attention_mask.shape)):
                attention_mask = ops.expand_dims(
                    attention_mask, axis=mask_expansion_axis
                )
        return self._softmax(scores, mask=attention_mask)

    def compute_output_shape(
        self,
        query_shape,
        value_shape,
        key_shape=None,
    ):
        if key_shape is None:
            key_shape = value_shape

        if query_shape[-1] != value_shape[-1]:
            raise ValueError(
                "The last dimension of `query_shape` and `value_shape` "
                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
                "Received: query_shape={query_shape}, value_shape={value_shape}"
            )

        if value_shape[1:-1] != key_shape[1:-1]:
            raise ValueError(
                "All dimensions of `value` and `key`, except the last one, "
                f"must be equal. Received: value_shape={value_shape} and "
                f"key_shape={key_shape}"
            )

        return query_shape

    def get_config(self):
        config = {
            "head_dim": self.head_dim,
            "num_query_heads": self.num_query_heads,
            "num_key_value_heads": self.num_key_value_heads,
            "use_bias": self.use_bias,
            "dropout": self.dropout,
            "kernel_initializer": initializers.serialize(
                self.kernel_initializer
            ),
            "bias_initializer": initializers.serialize(self.bias_initializer),
            "kernel_regularizer": regularizers.serialize(
                self.kernel_regularizer
            ),
            "bias_regularizer": regularizers.serialize(self.bias_regularizer),
            "activity_regularizer": regularizers.serialize(
                self.activity_regularizer
            ),
            "kernel_constraint": constraints.serialize(self.kernel_constraint),
            "bias_constraint": constraints.serialize(self.bias_constraint),
        }
        base_config = super().get_config()
        return {**base_config, **config}

~~~

#### 5. bash

~~~
cd /testbed && cat keras/src/layers/attention/grouped_query_attention_test.py; grep -n "def \|raise\|shape" keras/src/layers/attention/attention.py keras/src/layers/attention/additive_attention.py; grep -rln "MultiHeadAttention\|GroupedQueryAttention\|GroupQueryAttention" --include=*.py . | head -40
~~~

**Result 5**

~~~
exit code 0, 0.2s
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import initializers
from keras.src import layers
from keras.src import testing


class GroupedQueryAttentionTest(testing.TestCase, parameterized.TestCase):
    def test_basics(self):
        self.run_layer_test(
            layers.GroupedQueryAttention,
            init_kwargs={
                "num_query_heads": 2,
                "num_key_value_heads": 2,
                "head_dim": 2,
            },
            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
            expected_output_shape=(2, 8, 16),
            expected_num_trainable_weights=8,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=0,
            expected_num_losses=0,
            supports_masking=True,
            run_training_check=False,
        )

        self.run_layer_test(
            layers.GroupedQueryAttention,
            init_kwargs={
                "num_query_heads": 2,
                "num_key_value_heads": 2,
                "head_dim": 2,
                "use_bias": False,
                "dropout": 0.5,
            },
            input_shape={"query_shape": (2, 8, 16), "value_shape": (2, 4, 16)},
            expected_output_shape=(2, 8, 16),
            expected_num_trainable_weights=4,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
            run_training_check=False,
        )

    @parameterized.named_parameters(
        ("without_key_proj_mha", (4, 8), (2, 8), None, 2, 2),
        ("with_key_proj_mha", (4, 8), (2, 8), (2, 3), 2, 2),
        ("without_key_proj_gqa", (4, 8), (2, 8), None, 4, 2),
        ("with_key_proj_gqa", (4, 8), (2, 8), (2, 3), 4, 2),
        ("without_key_value_proj_mqa", (4, 8), (2, 8), None, 4, 1),
        ("with_key_value_proj_mqa", (4, 8), (2, 8), (2, 3), 4, 1),
    )
    def test_compute_output_shape(
        self,
        query_dims,
        value_dims,
        key_dims,
        num_query_heads,
        num_key_value_heads,
    ):
        """Test computed shape is equal to the layer output's shape."""
        layer = layers.GroupedQueryAttention(
            num_query_heads=num_query_heads,
            num_key_value_heads=num_key_value_heads,
            head_dim=2,
        )
        batch_size = 7
        query_shape = (batch_size,) + query_dims
        value_shape = (batch_size,) + value_dims
        key_shape = (batch_size,) + key_dims if key_dims else None

        query = np.ones(query_shape)
        value = np.ones(value_shape)
        key = np.ones(key_shape) if key_shape else None
        output = layer(query=query, value=value, key=key)
        comp_output_shape = layer.compute_output_shape(
            query_shape, value_shape, key_shape
        )
        self.assertEqual(output.shape, comp_output_shape)

    @parameterized.named_parameters(
        ("query_value_dim_mismatch", (2, 4, 8), (2, 2, 7), 2),
        ("key_value_dim_mismatch", (2, 4, 8), (2, 2, 8), (2, 1, 7)),
    )
    def test_shape_mismatch_error(self, query_shape, value_shape, key_shape):
        """Test dimension mismatches"""
        layer = layers.GroupedQueryAttention(
            num_query_heads=4,
            num_key_value_heads=4,
            head_dim=2,
        )
        with self.assertRaisesRegex(ValueError, r"must be equal"):
            layer.compute_output_shape(query_shape, value_shape, key_shape)

    def test_initializer(self):
        # Test with a specified initializer.
        layer = layers.GroupedQueryAttention(
            num_query_heads=16,
            num_key_value_heads=16,
            head_dim=64,
            kernel_initializer=initializers.TruncatedNormal(stddev=0.02),
        )
        layer.build((2, 4, 8), (2, 4, 8))

        # Make sure the sub layers have different kernel init value.
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._key_dense.kernel,
        )
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._value_dense.kernel,
        )
        self.assertNotAllClose(
            layer._query_dense.kernel,
            layer._output_dense.kernel,
        )

    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_query_mask_progagation(self):
        """Test automatic propagation of the query's mask."""
        layer = layers.GroupedQueryAttention(
            num_query_heads=2, num_key_value_heads=2, head_dim=2
        )
        self.assertTrue(layer.supports_masking)
        query = np.array([[1, 2, 3, 0, 0], [3, 3, 1, 1, 2], [1, 0, 0, 0, 0]])
        masked_query = layers.Embedding(4, 8, mask_zero=True)(query)
        value = np.random.normal(size=(3, 3, 8))
        output = layer(query=masked_query, value=value)
        self.assertAllClose(masked_query._keras_mask, output._keras_mask)

    @parameterized.named_parameters(("causal", True), ("not_causal", 0))
    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_masking(self, use_causal_mask):
        """Test that the value and causal masks are taken into account."""
        layer = layers.GroupedQueryAttention(
            num_query_heads=2, num_key_value_heads=2, head_dim=2
        )
        query = np.array([[1, 2, 3, 0, 0], [3, 3, 1, 1, 2], [1, 0, 0, 0, 0]])
        masked_query = layers.Embedding(4, 8, mask_zero=True)(query)
        value = np.array([[5, 4, 0], [3, 0, 0], [2, 1, 1]])
        masked_value = layers.Embedding(6, 8, mask_zero=True)(value)
        output = layer(
            query=masked_query,
            value=masked_value,
            use_causal_mask=use_causal_mask,
        )
        mask = np.array(
            [[[1, 1, 0]] * 3 + [[0, 0, 0]] * 2]

...[893 characters omitted]...
uery.shape, key.shape, value.shape)

        # Set layer weights.
        kernel = np.identity(key_dim)
        # To get an identity kernel we need to add a head dim and repeat on it.
        kernel = np.repeat(kernel[:, np.newaxis, :], num_heads, axis=1)
        # Zeros for all biases.
        bias = np.zeros((2, 2))
        output_bias = np.zeros((2,))
        layer.set_weights([kernel, bias] * 3 + [kernel, output_bias])

        # Call layer and assert output.
        output, scores = layer(
            query=query,
            value=value,
            key=key,
            return_attention_scores=True,
        )
        self.assertAllClose(output, [[[5.679, 5.679], [4.32, 4.32]]], atol=1e-3)
        self.assertAllClose(
            scores,
            [[[[0.33, 0.67], [0.67, 0.33]], [[0.33, 0.67], [0.67, 0.33]]]],
            atol=1e-3,
        )
keras/src/layers/attention/attention.py:12:    1. A `query` tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:13:    2. A `value` tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/attention.py:14:    3. A optional `key` tensor of shape `(batch_size, Tv, dim)`. If none
keras/src/layers/attention/attention.py:18:    1. Calculate attention scores using `query` and `key` with shape
keras/src/layers/attention/attention.py:20:    2. Use scores to calculate a softmax distribution with shape
keras/src/layers/attention/attention.py:23:        with shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:38:            - `query`: Query tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:39:            - `value`: Value tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/attention.py:40:            - `key`: Optional key tensor of shape `(batch_size, Tv, dim)`. If
keras/src/layers/attention/attention.py:44:            - `query_mask`: A boolean mask tensor of shape `(batch_size, Tq)`.
keras/src/layers/attention/attention.py:47:            - `value_mask`: A boolean mask tensor of shape `(batch_size, Tv)`.
keras/src/layers/attention/attention.py:60:        Attention outputs of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:61:        (Optional) Attention scores after masking and softmax with shape
keras/src/layers/attention/attention.py:65:    def __init__(
keras/src/layers/attention/attention.py:81:            raise ValueError(
keras/src/layers/attention/attention.py:87:    def build(self, input_shape):
keras/src/layers/attention/attention.py:88:        self._validate_inputs(input_shape)
keras/src/layers/attention/attention.py:94:                shape=(),
keras/src/layers/attention/attention.py:102:                shape=(),
keras/src/layers/attention/attention.py:109:    def _calculate_scores(self, query, key):
keras/src/layers/attention/attention.py:113:            query: Query tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:114:            key: Key tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/attention.py:117:            Tensor of shape `(batch_size, Tq, Tv)`.
keras/src/layers/attention/attention.py:124:            # Reshape tensors to enable broadcasting.
keras/src/layers/attention/attention.py:125:            # Reshape into [batch_size, Tq, 1, dim].
keras/src/layers/attention/attention.py:126:            q_reshaped = ops.expand_dims(query, axis=-2)
keras/src/layers/attention/attention.py:127:            # Reshape into [batch_size, 1, Tv, dim].
keras/src/layers/attention/attention.py:128:            k_reshaped = ops.expand_dims(key, axis=-3)
keras/src/layers/attention/attention.py:131:                    ops.tanh(self.scale * (q_reshaped + k_reshaped)), axis=-1
keras/src/layers/attention/attention.py:135:                    ops.tanh(q_reshaped + k_reshaped), axis=-1
keras/src/layers/attention/attention.py:140:    def _apply_scores(self, scores, value, scores_mask=None, training=False):
keras/src/layers/attention/attention.py:145:        * Use `query` tensor of shape `(batch_size, Tq)` and `key` tensor of
keras/src/layers/attention/attention.py:146:            shape `(batch_size, Tv)` to calculate the attention `scores`.
keras/src/layers/attention/attention.py:154:            scores: Scores float tensor of shape `(batch_size, Tq, Tv)`.
keras/src/layers/attention/attention.py:155:            value: Value tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/attention.py:156:            scores_mask: A boolean mask tensor of shape `(batch_size, 1, Tv)`
keras/src/layers/attention/attention.py:166:            Tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/attention.py:167:            Attention scores after masking and softmax with shape
keras/src/layers/attention/attention.py:186:    def _calculate_score_mask(self, scores, v_mask, use_causal_mask):
keras/src/layers/attention/attention.py:191:            score_shape = ops.shape(scores)
keras/src/layers/attention/attention.py:192:            # causal_mask_shape = [1, Tq, Tv].
keras/src/layers/attention/attention.py:193:            mask_shape = (1, score_shape[-2], score_shape[-1])
keras/src/layers/attention/attention.py:194:            ones_mask = ops.ones(shape=mask_shape, dtype="int32")
keras/src/layers/attention/attention.py:200:                # Mask of shape [batch_size, 1, Tv].
keras/src/layers/attention/attention.py:209:    def call(
keras/src/layers/attention/attention.py:231:            # Mask of shape [batch_size, Tq, 1].
keras/src/layers/attention/attention.py:238:    def compute_mask(self, inputs, mask=None):
keras/src/layers/attention/attention.py:244:    def compute_output_shape(self, input_shape):
keras/src/layers/attention/attention.py:245:        """Returns shape of value tensor dim, but for query tensor length"""
keras/src/layers/attention/attention.py:246:        return (*input_shape[0][:-1], input_shape[1][-1])
keras/src/layers/attention/attention.py:248:    def _validate_inputs(self, inputs, mask=None):
keras/src/layers/attention/attention.py:252:            raise ValueError(
keras/src/layers/attention/attention.py:258:            raise ValueError(
keras/src/layers/attention/attention.py:265:                raise ValueError(
keras/src/layers/attention/attention.py:270:                raise ValueError(
keras/src/layers/attention/attention.py:275:    def get_config(self):
keras/src/layers/attention/additive_attention.py:11:    1. A `query` tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/additive_attention.py:12:    2. A `value` tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/additive_attention.py:13:    3. A optional `key` tensor of shape `(batch_size, Tv, dim)`. If none
keras/src/layers/attention/additive_attention.py:17:    1. Calculate attention scores using `query` and `key` with shape
keras/src/layers/attention/additive_attention.py:20:    2. Use scores to calculate a softmax distribution with shape
keras/src/layers/attention/additive_attention.py:23:        with shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/additive_attention.py:33:            - `query`: Query tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/additive_attention.py:34:            - `value`: Value tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/additive_attention.py:35:            - `key`: Optional key tensor of shape `(batch_size, Tv, dim)`. If
keras/src/layers/attention/additive_attention.py:39:            - `query_mask`: A boolean mask tensor of shape `(batch_size, Tq)`.
keras/src/layers/attention/additive_attention.py:42:            - `value_mask`: A boolean mask tensor of shape `(batch_size, Tv)`.
keras/src/layers/attention/additive_attention.py:55:        Attention outputs of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/additive_attention.py:56:        (Optional) Attention scores after masking and softmax with shape
keras/src/layers/attention/additive_attention.py:60:    def __init__(
keras/src/layers/attention/additive_attention.py:68:    def build(self, input_shape):
keras/src/layers/attention/additive_attention.py:69:        self._validate_inputs(input_shape)
keras/src/layers/attention/additive_attention.py:70:        dim = input_shape[0][-1]
keras/src/layers/attention/additive_attention.py:75:                shape=[dim],
keras/src/layers/attention/additive_attention.py:82:    def _calculate_scores(self, query, key):
keras/src/layers/attention/additive_attention.py:86:            query: Query tensor of shape `(batch_size, Tq, dim)`.
keras/src/layers/attention/additive_attention.py:87:            key: Key tensor of shape `(batch_size, Tv, dim)`.
keras/src/layers/attention/additive_attention.py:90:            Tensor of shape `(batch_size, Tq, Tv)`.
keras/src/layers/attention/additive_attention.py:92:        # Reshape tensors to enable broadcasting.
keras/src/layers/attention/additive_attention.py:93:        # Reshape into [batch_size, Tq, 1, dim].
keras/src/layers/attention/additive_attention.py:94:        q_reshaped = ops.expand_dims(query, axis=-2)
keras/src/layers/attention/additive_attention.py:95:        # Reshape into [batch_size, 1, Tv, dim].
keras/src/layers/attention/additive_attention.py:96:        k_reshaped = ops.expand_dims(key, axis=-3)
keras/src/layers/attention/additive_attention.py:98:        return ops.sum(scale * ops.tanh(q_reshaped + k_reshaped), axis=-1)
keras/src/layers/attention/additive_attention.py:100:    def get_config(self):
./benchmarks/layer_benchmark/attention_benchmark.py
./keras/api/_tf_keras/keras/layers/__init__.py
./keras/api/layers/__init__.py
./keras/src/dtype_policies/dtype_policy_map.py
./keras/src/layers/__init__.py
./keras/src/layers/attention/multi_head_attention.py
./keras/src/layers/attention/grouped_query_attention.py
./keras/src/layers/attention/grouped_query_attention_test.py
./keras/src/layers/attention/multi_head_attention_test.py
./keras/src/export/export_lib_test.py

~~~

**Solver note**

~~~
The existing tests require `compute_output_shape` to raise on a query/value mismatch, so the eager path should too, and `GroupedQueryAttention` has the same gap. I'm writing the tests first.


~~~

#### 6. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/multi_head_attention_test.py",
 "old": "            layer.compute_output_shape(query_shape, value_shape, key_shape)\n\n    def test_initializer(self):",
 "new": "            layer.compute_output_shape(query_shape, value_shape, key_shape)\n        with self.assertRaisesRegex(ValueError, r\"must be equal\"):\n            layer.build(query_shape, value_shape, key_shape)\n        with self.assertRaisesRegex(ValueError, r\"must be equal\"):\n            layer(\n                np.ones(query_shape), np.ones(value_shape), np.ones(key_shape)\n            )\n\n    @parameterized.named_parameters((\"with_key\", True), (\"without_key\", False))\n    def test_query_value_mismatch_eager_and_symbolic(self, use_key):\n        \"\"\"Eager and symbolic calls must raise the same error.\"\"\"\n        shapes = {\"query\": (32, 256, 16), \"value\": (32, 256, 8)}\n        if use_key:\n            shapes[\"key\"] = (32, 256, 16)\n        msg = (\n            r\"must be equal, but are 16, 8. \"\n            r\"Received: query_shape=\\(.*, 256, 16\\), \"\n            r\"value_shape=\\(.*, 256, 8\\)\"\n        )\n        layer = layers.MultiHeadAttention(num_heads=8, key_dim=2)\n        with self.assertRaisesRegex(ValueError, msg):\n            layer(**{k: np.ones(s, \"float32\") for k, s in shapes.items()})\n        layer = layers.MultiHeadAttention(num_heads=8, key_dim=2)\n        with self.assertRaisesRegex(ValueError, msg):\n            layer(**{k: layers.Input(s[1:]) for k, s in shapes.items()})\n\n    def test_build_with_mixed_shape_types(self):\n        layer = layers.MultiHeadAttention(num_heads=2, key_dim=2)\n        layer.build((2, 4, 8), [2, 3, 8], (2, 3, 5))\n        self.assertTrue(layer.built)\n\n    def test_initializer(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/keras/src/layers/attention/multi_head_attention_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/grouped_query_attention_test.py",
 "old": "            layer.compute_output_shape(query_shape, value_shape, key_shape)\n\n    def test_initializer(self):",
 "new": "            layer.compute_output_shape(query_shape, value_shape, key_shape)\n        with self.assertRaisesRegex(ValueError, r\"must be equal\"):\n            layer.build(query_shape, value_shape, key_shape)\n        with self.assertRaisesRegex(ValueError, r\"must be equal\"):\n            layer(\n                np.ones(query_shape), np.ones(value_shape), np.ones(key_shape)\n            )\n\n    @parameterized.named_parameters((\"with_key\", True), (\"without_key\", False))\n    def test_query_value_mismatch_eager_and_symbolic(self, use_key):\n        \"\"\"Eager and symbolic calls must raise the same error.\"\"\"\n        shapes = {\"query\": (32, 256, 16), \"value\": (32, 256, 8)}\n        if use_key:\n            shapes[\"key\"] = (32, 256, 16)\n        msg = (\n            r\"must be equal, but are 16, 8. \"\n            r\"Received: query_shape=\\(.*, 256, 16\\), \"\n            r\"value_shape=\\(.*, 256, 8\\)\"\n        )\n        kwargs = dict(num_query_heads=8, num_key_value_heads=4, head_dim=2)\n        layer = layers.GroupedQueryAttention(**kwargs)\n        with self.assertRaisesRegex(ValueError, msg):\n            layer(**{k: np.ones(s, \"float32\") for k, s in shapes.items()})\n        layer = layers.GroupedQueryAttention(**kwargs)\n        with self.assertRaisesRegex(ValueError, msg):\n            layer(**{k: layers.Input(s[1:]) for k, s in shapes.items()})\n\n    def test_initializer(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/keras/src/layers/attention/grouped_query_attention_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q keras/src/layers/attention 2>&1 | tail -30; grep -n \"Attention\" -B3 -A12 keras/src/export/export_lib_test.py | head -60; sed -n 1,12p keras/src/layers/attention/grouped_query_attention.py",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 9.9s
        self,
        query_shape,
        value_shape,
        key_shape=None,
    ):
        """Builds layers and variables.

        Args:
            query_shape: Shape of the `query` tensor.
            value_shape: Shape of the `value` tensor.
            key: Optional shape of the `key` tensor.
        """
        key_shape = value_shape if key_shape is None else key_shape
        query_rank = len(query_shape)
        value_rank = len(value_shape)
>       key_rank = len(key_shape)
E       TypeError: object of type 'int' has no len()

keras/src/layers/attention/multi_head_attention.py:215: TypeError
=========================== short test summary info ============================
FAILED keras/src/layers/attention/grouped_query_attention_test.py::GroupedQueryAttentionTest::test_query_value_mismatch_eager_and_symbolic_with_key
FAILED keras/src/layers/attention/grouped_query_attention_test.py::GroupedQueryAttentionTest::test_query_value_mismatch_eager_and_symbolic_without_key
FAILED keras/src/layers/attention/grouped_query_attention_test.py::GroupedQueryAttentionTest::test_shape_mismatch_error_key_value_dim_mismatch
FAILED keras/src/layers/attention/grouped_query_attention_test.py::GroupedQueryAttentionTest::test_shape_mismatch_error_query_value_dim_mismatch
FAILED keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_query_value_mismatch_eager_and_symbolic_with_key
FAILED keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_query_value_mismatch_eager_and_symbolic_without_key
FAILED keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_shape_mismatch_error_key_value_dim_mismatch
FAILED keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_shape_mismatch_error_key_value_dim_mismatch_high_dim
FAILED keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_shape_mismatch_error_query_value_dim_mismatch
========================= 9 failed, 64 passed in 3.14s =========================
719-    def test_non_standard_layer_signature(self):
720-        temp_filepath = os.path.join(self.get_temp_dir(), "exported_layer")
721-
722:        layer = layers.MultiHeadAttention(2, 2)
723-        x1 = tf.random.normal((3, 2, 2))
724-        x2 = tf.random.normal((3, 2, 2))
725-        ref_output = layer(x1, x2)  # Build layer (important)
726-        export_archive = export_lib.ExportArchive()
727-        export_archive.track(layer)
728-        export_archive.add_endpoint(
729-            "call",
730-            layer.call,
731-            input_signature=[
732-                tf.TensorSpec(shape=(None, 2, 2), dtype=tf.float32),
733-                tf.TensorSpec(shape=(None, 2, 2), dtype=tf.float32),
734-            ],
--
740-    def test_non_standard_layer_signature_with_kwargs(self):
741-        temp_filepath = os.path.join(self.get_temp_dir(), "exported_layer")
742-
743:        layer = layers.MultiHeadAttention(2, 2)
744-        x1 = tf.random.normal((3, 2, 2))
745-        x2 = tf.random.normal((3, 2, 2))
746-        ref_output = layer(x1, x2)  # Build layer (important)
747-        export_archive = export_lib.ExportArchive()
748-        export_archive.track(layer)
749-        export_archive.add_endpoint(
750-            "call",
751-            layer.call,
752-            input_signature=[
753-                tf.TensorSpec(shape=(None, 2, 2), dtype=tf.float32),
754-                tf.TensorSpec(shape=(None, 2, 2), dtype=tf.float32),
755-            ],
from keras.src import constraints
from keras.src import initializers
from keras.src import ops
from keras.src import regularizers
from keras.src.api_export import keras_export
from keras.src.layers.activations.softmax import Softmax
from keras.src.layers.core.einsum_dense import EinsumDense
from keras.src.layers.layer import Layer
from keras.src.layers.regularization.dropout import Dropout


@keras_export("keras.layers.GroupQueryAttention")

~~~

**Assistant**

~~~
The failures are the issue's. Now one shared check, used in both `build()` (which every call path goes through) and `compute_output_shape()`.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/multi_head_attention.py",
 "old": "        key_shape = value_shape if key_shape is None else key_shape\n        query_rank = len(query_shape)",
 "new": "        key_shape = value_shape if key_shape is None else key_shape\n        _validate_attention_shapes(query_shape, value_shape, key_shape)\n\n        query_rank = len(query_shape)"
}
~~~

**Result 9**

~~~
Edited /testbed/keras/src/layers/attention/multi_head_attention.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/multi_head_attention.py",
 "old": "        if query_shape[-1] != value_shape[-1]:\n            raise ValueError(\n                \"The last dimension of `query_shape` and `value_shape` \"\n                f\"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. \"\n                \"Received: query_shape={query_shape}, value_shape={value_shape}\"\n            )\n\n        if value_shape[1:-1] != key_shape[1:-1]:\n            raise ValueError(\n                \"All dimensions of `value` and `key`, except the last one, \"\n                f\"must be equal. Received: value_shape={value_shape} and \"\n                f\"key_shape={key_shape}\"\n            )\n",
 "new": "        _validate_attention_shapes(query_shape, value_shape, key_shape)\n"
}
~~~

**Result 10**

~~~
Edited /testbed/keras/src/layers/attention/multi_head_attention.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/multi_head_attention.py",
 "old": "def _index_to_einsum_variable(i):",
 "new": "def _validate_attention_shapes(query_shape, value_shape, key_shape):\n    \"\"\"Checks that the query, value and key shapes are compatible.\n\n    This is called both when building the layer and when computing its output\n    shape, so that eager and symbolic calls enforce the same constraints.\n    \"\"\"\n    if query_shape[-1] != value_shape[-1]:\n        raise ValueError(\n            \"The last dimension of `query_shape` and `value_shape` \"\n            f\"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. \"\n            f\"Received: query_shape={query_shape}, value_shape={value_shape}\"\n        )\n\n    # Shapes may be given as lists or tuples.\n    if tuple(value_shape[1:-1]) != tuple(key_shape[1:-1]):\n        raise ValueError(\n            \"All dimensions of `value` and `key`, except the last one, \"\n            f\"must be equal. Received: value_shape={value_shape} and \"\n            f\"key_shape={key_shape}\"\n        )\n\n\ndef _index_to_einsum_variable(i):"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/layers/attention/multi_head_attention.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/grouped_query_attention.py",
 "old": "        key_shape = value_shape if key_shape is None else key_shape\n        self.feature_dim",
 "new": "        key_shape = value_shape if key_shape is None else key_shape\n        _validate_attention_shapes(query_shape, value_shape, key_shape)\n\n        self.feature_dim"
}
~~~

**Result 12**

~~~
Edited /testbed/keras/src/layers/attention/grouped_query_attention.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/grouped_query_attention.py",
 "old": "        if query_shape[-1] != value_shape[-1]:\n            raise ValueError(\n                \"The last dimension of `query_shape` and `value_shape` \"\n                f\"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. \"\n                \"Received: query_shape={query_shape}, value_shape={value_shape}\"\n            )\n\n        if value_shape[1:-1] != key_shape[1:-1]:\n            raise ValueError(\n                \"All dimensions of `value` and `key`, except the last one, \"\n                f\"must be equal. Received: value_shape={value_shape} and \"\n                f\"key_shape={key_shape}\"\n            )\n",
 "new": "        _validate_attention_shapes(query_shape, value_shape, key_shape)\n"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/layers/attention/grouped_query_attention.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/layers/attention/grouped_query_attention.py",
 "old": "from keras.src.layers.activations.softmax import Softmax\n",
 "new": "from keras.src.layers.activations.softmax import Softmax\nfrom keras.src.layers.attention.multi_head_attention import (\n    _validate_attention_shapes,\n)\n"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/layers/attention/grouped_query_attention.py (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed && git diff -- keras/src/layers/attention/multi_head_attention.py keras/src/layers/attention/grouped_query_attention.py; python -m pytest -q keras/src/layers/attention keras/src/export keras/src/dtype_policies 2>&1 | tail -8; for b in jax numpy; do KERAS_BACKEND=$b python -m pytest -q keras/src/layers/attention 2>&1 | tail -5; done; black --check keras/src/layers/attention; ruff check keras/src/layers/attention 2>&1 | tail -3; isort --check keras/src/layers/attention; git status --short",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 34.2s
diff --git a/keras/src/layers/attention/grouped_query_attention.py b/keras/src/layers/attention/grouped_query_attention.py
index fe09f0633..3a3ee8187 100644
--- a/keras/src/layers/attention/grouped_query_attention.py
+++ b/keras/src/layers/attention/grouped_query_attention.py
@@ -4,6 +4,9 @@ from keras.src import ops
 from keras.src import regularizers
 from keras.src.api_export import keras_export
 from keras.src.layers.activations.softmax import Softmax
+from keras.src.layers.attention.multi_head_attention import (
+    _validate_attention_shapes,
+)
 from keras.src.layers.core.einsum_dense import EinsumDense
 from keras.src.layers.layer import Layer
 from keras.src.layers.regularization.dropout import Dropout
@@ -130,6 +133,8 @@ class GroupedQueryAttention(Layer):
         # v = num key/value heads
         # h = head dim
         key_shape = value_shape if key_shape is None else key_shape
+        _validate_attention_shapes(query_shape, value_shape, key_shape)
+
         self.feature_dim = query_shape[-1]
         self._query_dense = EinsumDense(
             "bqm,muh->bquh",
@@ -392,19 +397,7 @@ class GroupedQueryAttention(Layer):
         if key_shape is None:
             key_shape = value_shape

-        if query_shape[-1] != value_shape[-1]:
-            raise ValueError(
-                "The last dimension of `query_shape` and `value_shape` "
-                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
-                "Received: query_shape={query_shape}, value_shape={value_shape}"
-            )
-
-        if value_shape[1:-1] != key_shape[1:-1]:
-            raise ValueError(
-                "All dimensions of `value` and `key`, except the last one, "
-                f"must be equal. Received: value_shape={value_shape} and "
-                f"key_shape={key_shape}"
-            )
+        _validate_attention_shapes(query_shape, value_shape, key_shape)

         return query_shape

diff --git a/keras/src/layers/attention/multi_head_attention.py b/keras/src/layers/attention/multi_head_attention.py
index 5fae13023..428c2c746 100644
--- a/keras/src/layers/attention/multi_head_attention.py
+++ b/keras/src/layers/attention/multi_head_attention.py
@@ -210,6 +210,8 @@ class MultiHeadAttention(Layer):
             key: Optional shape of the `key` tensor.
         """
         key_shape = value_shape if key_shape is None else key_shape
+        _validate_attention_shapes(query_shape, value_shape, key_shape)
+
         query_rank = len(query_shape)
         value_rank = len(value_shape)
         key_rank = len(key_shape)
@@ -589,19 +591,7 @@ class MultiHeadAttention(Layer):
         if key_shape is None:
             key_shape = value_shape

-        if query_shape[-1] != value_shape[-1]:
-            raise ValueError(
-                "The last dimension of `query_shape` and `value_shape` "
-                f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
-                "Received: query_shape={query_shape}, value_shape={value_shape}"
-            )
-
-        if value_shape[1:-1] != key_shape[1:-1]:
-            raise ValueError(
-                "All dimensions of `value` and `key`, except the last one, "
-                f"must be equal. Received: value_shape={value_shape} and "
-                f"key_shape={key_shape}"
-            )
+        _validate_attention_shapes(query_shape, value_shape, key_shape)

         if self._output_shape:
             return query_shape[:-1] + self._output_shape
@@ -640,6 +630,28 @@ class MultiHeadAttention(Layer):
         return output_spec


+def _validate_attention_shapes(query_shape, value_shape, key_shape):
+    """Checks that the query, value and key shapes are compatible.
+
+    This is called both when building the layer and when computing its output
+    shape, so that eager and symbolic calls enforce the same constraints.
+    """
+    if query_shape[-1] != value_shape[-1]:
+        raise ValueError(
+            "The last dimension of `query_shape` and `value_shape` "
+            f"must be equal, but are {query_shape[-1]}, {value_shape[-1]}. "
+            f"Received: query_shape={query_shape}, value_shape={value_shape}"
+        )
+
+    # Shapes may be given as lists or tuples.
+    if tuple(value_shape[1:-1]) != tuple(key_shape[1:-1]):
+        raise ValueError(
+            "All dimensions of `value` and `key`, except the last one, "
+            f"must be equal. Received: value_shape={value_shape} and "
+            f"key_shape={key_shape}"
+        )
+
+
 def _index_to_einsum_variable(i):
     """Coverts an index to a einsum variable name.

keras/src/dtype_policies/dtype_policy_test.py::QuantizedDTypePolicyEdgeCasesTest::test_almost_valid_name PASSED [ 97%]
keras/src/dtype_policies/dtype_policy_test.py::QuantizedDTypePolicyEdgeCasesTest::test_empty_name PASSED [ 98%]
keras/src/dtype_policies/dtype_policy_test.py::QuantizedDTypePolicyEdgeCasesTest::test_special_character_name PASSED [ 98%]
keras/src/dtype_policies/dtype_policy_test.py::QuantizedDTypePolicyEdgeCasesTest::test_very_long_name PASSED [ 99%]
keras/src/dtype_policies/dtype_policy_test.py::DTypePolicyGlobalFunctionsEdgeCasesTest::test_set_policy_multiple_times PASSED [ 99%]
keras/src/dtype_policies/dtype_policy_test.py::DTypePolicyGlobalFunctionsEdgeCasesTest::test_set_policy_none PASSED [100%]

======================== 197 passed, 4 skipped in 7.52s ========================
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_shape_mismatch_error_query_value_dim_mismatch PASSED [ 97%]
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_symbolic_return_attention_scores0 PASSED [ 98%]
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_symbolic_return_attention_scores1 PASSED [100%]

============================= 73 passed in 14.84s ==============================
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_shape_mismatch_error_query_value_dim_mismatch PASSED [ 97%]
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_symbolic_return_attention_scores0 PASSED [ 98%]
keras/src/layers/attention/multi_head_attention_test.py::MultiHeadAttentionTest::test_symbolic_return_attention_scores1 PASSED [100%]

======================== 66 passed, 7 skipped in 2.78s =========================
/usr/bin/bash: line 1: black: command not found
/usr/bin/bash: line 1: ruff: command not found
/usr/bin/bash: line 1: isort: command not found
 M keras/src/layers/attention/grouped_query_attention.py
 M keras/src/layers/attention/grouped_query_attention_test.py
 M keras/src/layers/attention/multi_head_attention.py
 M keras/src/layers/attention/multi_head_attention_test.py

~~~

**Assistant**

~~~
`MultiHeadAttention` now rejects a query/value last-dimension mismatch whether you pass real tensors or `keras.Input`. The issue's first example, which used to run silently, now raises the same `ValueError` as the second.

**Cause:** it had nothing to do with static or dynamic batch size, or with PyTorch's own attention layer. The check was only in `compute_output_shape()`, which runs for symbolic inputs but not for eager calls.

**Fix:**
- The shape checks are now in one shared helper, `_validate_attention_shapes`. Both `build()` and `compute_output_shape()` call it, so eager and symbolic inputs follow the same rules.
- `GroupedQueryAttention` had the same gap, so it uses the same helper.
- The error message now shows the real shapes. It was printing the literal text `{query_shape}`, as seen in the issue.
- The check that value and key match in every dimension except the first and last also runs at build time now, and it accepts a mix of lists and tuples.

**Why raise instead of dropping the check:** the docs give query and value the same `dim`, and existing tests require the error from `compute_output_shape()`.

**Tests:** I added cases for the issue's example, with and without `key`, for both layers, plus direct `build()` calls. The attention tests pass on TensorFlow, JAX and NumPy, and the export and dtype-policy tests pass on TensorFlow. PyTorch isn't installed here, so I couldn't run the issue's exact backend, but the changed code doesn't depend on the backend. The formatters (`black`, `isort`, `ruff`) weren't available either.

**Behaviour change:** code that passed mismatched query and value sizes eagerly will now get an error the first time the layer is called. The value would need projecting to the query's feature size first.
~~~

Session completed.
