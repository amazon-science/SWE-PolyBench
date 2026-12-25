# keras-team__keras-19641

Local evaluation result: resolved.

Submitted patch SHA-256: `b8063b1eeca506b2c259d25ed35e6b0a61399a600747aff5a333f7ac879ce8d1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; python -c 'import keras; print(keras.__file__, keras.backend.backend())'; cat ~/.keras/keras.json; sed -n 1,420p keras/src/backend/tensorflow/nn.py; grep -rn "channels_first" --include=*.py keras/src -l
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- keras/src/backend/tensorflow/nn.py; cat keras/src/layers/convolutional/base_conv.py | sed -n 80,420p; cat keras/src/layers/convolutional/conv_test.py
~~~

**Result 1**

~~~
exit code 0, 9.5s
9f4da5159 Return a tuple from `ops.shape` with the Torch backend. (#19640)
61d85f33c Fix `istft` and add class `TestMathErrors` in `ops/math_test.py` (#19594)
4cb5671e9 Ensure the same rule applies for np arrays in autocasting (#19636)
2026-12-23 11:54:15.999725: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:54:17.281634: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow
{
    "floatx": "float32",
    "epsilon": 1e-07,
    "backend": "tensorflow",
    "image_data_format": "channels_last"
}import math
import warnings

import tensorflow as tf

from keras.src import backend
from keras.src.backend.common.backend_utils import (
    compute_conv_transpose_output_shape,
)
from keras.src.backend.tensorflow.core import cast
from keras.src.backend.tensorflow.core import convert_to_tensor


def relu(x):
    return tf.nn.relu(x)


def relu6(x):
    return tf.nn.relu6(x)


def sigmoid(x):
    logits = x
    output = tf.nn.sigmoid(x)
    output._keras_logits = logits
    return output


def tanh(x):
    return tf.nn.tanh(x)


def softplus(x):
    return tf.math.softplus(x)


def softsign(x):
    return tf.nn.softsign(x)


def silu(x):
    return tf.nn.silu(x)


def log_sigmoid(x):
    return tf.math.log_sigmoid(x)


def leaky_relu(x, negative_slope=0.2):
    return tf.nn.leaky_relu(x, alpha=negative_slope)


def hard_sigmoid(x):
    x = convert_to_tensor(x)
    return relu6(x + tf.constant(3.0, x.dtype)) / tf.constant(6.0, x.dtype)


def hard_silu(x):
    return x * hard_sigmoid(x)


def elu(x, alpha=1.0):
    res = tf.nn.elu(x)
    if alpha == 1:
        return res
    else:
        return tf.where(x > 0, res, alpha * res)


def selu(x):
    return tf.nn.selu(x)


def gelu(x, approximate=True):
    x = convert_to_tensor(x)
    return tf.nn.gelu(x, approximate=approximate)


def softmax(x, axis=-1):
    logits = x
    if axis is None:
        # Unlike numpy, tf will handle axis=None as axis=-1.
        # We need this workaround for the reduction on every dim.
        output = tf.reshape(x, [-1])
        output = tf.nn.softmax(output, axis=-1)
        output = tf.reshape(output, tf.shape(x))
    else:
        output = tf.nn.softmax(x, axis=axis)
    output._keras_logits = logits
    return output


def log_softmax(x, axis=-1):
    if axis is None:
        # Unlike numpy, tf will handle axis=None as axis=-1.
        # We need this workaround for the reduction on every dim.
        output = tf.reshape(x, [-1])
        output = tf.nn.log_softmax(output, axis=-1)
        return tf.reshape(output, tf.shape(x))
    return tf.nn.log_softmax(x, axis=axis)


def _transpose_spatial_inputs(inputs):
    num_spatial_dims = len(inputs.shape) - 2
    # Tensorflow pooling does not support `channels_first` format, so
    # we need to transpose to `channels_last` format.
    if num_spatial_dims == 1:
        inputs = tf.transpose(inputs, (0, 2, 1))
    elif num_spatial_dims == 2:
        inputs = tf.transpose(inputs, (0, 2, 3, 1))
    elif num_spatial_dims == 3:
        inputs = tf.transpose(inputs, (0, 2, 3, 4, 1))
    else:
        raise ValueError(
            "Pooling inputs's shape must be 3, 4 or 5, corresponding to 1D, 2D "
            f"and 3D inputs. But received shape: {inputs.shape}."
        )
    return inputs


def _transpose_spatial_outputs(outputs):
    # Undo the transpose in `_transpose_spatial_inputs`.
    num_spatial_dims = len(outputs.shape) - 2
    if num_spatial_dims == 1:
        outputs = tf.transpose(outputs, (0, 2, 1))
    elif num_spatial_dims == 2:
        outputs = tf.transpose(outputs, (0, 3, 1, 2))
    elif num_spatial_dims == 3:
        outputs = tf.transpose(outputs, (0, 4, 1, 2, 3))
    return outputs


def max_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    data_format = backend.standardize_data_format(data_format)
    strides = pool_size if strides is None else strides
    padding = padding.upper()
    tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
    if data_format == "channels_first":
        # Tensorflow pooling does not support `channels_first` format, so
        # we need to transpose to `channels_last` format.
        inputs = _transpose_spatial_inputs(inputs)

    outputs = tf.nn.max_pool(
        inputs,
        pool_size,
        strides,
        padding,
        tf_data_format,
    )
    if data_format == "channels_first":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def average_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    data_format = backend.standardize_data_format(data_format)
    strides = pool_size if strides is None else strides
    padding = padding.upper()
    tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
    if data_format == "channels_first":
        # Tensorflow pooling does not support `channels_first` format, so
        # we need to transpose to `channels_last` format.
        inputs = _transpose_spatial_inputs(inputs)

    outputs = tf.nn.avg_pool(
        inputs,
        pool_size,
        strides,
        padding,
        tf_data_format,
    )
    if data_format == "channels_first":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def _convert_data_format(data_format, ndim):
    if data_format == "channels_last":
        if ndim == 3:
            return "NWC"
        elif ndim == 4:
            return "NHWC"
        elif ndim == 5:
            return "NDHWC"
        else:
            raise ValueError(
                f"Input rank not supported: {ndim}. "
                "Expected values
...[896 characters omitted]...
data_format=tf_data_format,
            dilations=dilation_rate,
        )

    # Reason for making this function is in Tensorflow, `groups > 1` does not
    # work on CPU for `tf.nn.convolution`, but wrapping it by XLA works.
    @tf.function(jit_compile=True)
    def _conv_xla():
        return _conv()

    data_format = backend.standardize_data_format(data_format)
    if data_format == "channels_last":
        channels = inputs.shape[-1]
    else:
        channels = inputs.shape[1]
    if channels != kernel.shape[-2]:
        # If kernel's in_channel does not match input's channels,  it indicates
        # convolution is broken down into groups.
        return _conv_xla()
    return _conv()


def depthwise_conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = backend.standardize_data_format(data_format)
    num_spatial_dims = len(inputs.shape) - 2
    if num_spatial_dims > 2:
        raise ValueError(
            "`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: "
            "{inputs.ndim}."
        )
    # Because we use `tf.nn.depthwise_conv2d` for both 1D and 2D convs, we set
    # `tf_data_format` using 2D conv format.
    tf_data_format = _convert_data_format(data_format, 4)
    padding = padding.upper()
    if isinstance(strides, int):
        strides = (strides,) * num_spatial_dims
    if isinstance(dilation_rate, int):
        dilation_rate = (dilation_rate,) * num_spatial_dims
    if num_spatial_dims == 1:
        # 1D depthwise conv.
        if data_format == "channels_last":
            strides = (1,) + strides * 2 + (1,)
            spatial_start_dim = 1
        else:
            strides = (1, 1) + strides * 2
            spatial_start_dim = 2
        inputs = tf.expand_dims(inputs, spatial_start_dim)
        kernel = tf.expand_dims(kernel, axis=0)

        dilation_rate = None if dilation_rate is None else (1,) + dilation_rate

        outputs = tf.nn.depthwise_conv2d(
            inputs,
            kernel,
            strides,
            padding,
            data_format=tf_data_format,
            dilations=dilation_rate,
        )
        return tf.squeeze(outputs, [spatial_start_dim])

    if data_format == "channels_last":
        strides = (1,) + strides + (1,)
        spatial_start_dim = 1
    else:
        strides = (1, 1) + strides
        spatial_start_dim = 2
    return tf.nn.depthwise_conv2d(
        inputs,
        kernel,
        strides,
        padding,
        data_format=tf_data_format,
        dilations=dilation_rate,
    )


def separable_conv(
    inputs,
    depthwise_kernel,
    pointwise_kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = backend.standardize_data_format(data_format)
    num_spatial_dims = len(inputs.shape) - 2
    if num_spatial_dims > 2:
        raise ValueError(
            "`num_spatial_dims` must be 1 or 2. Received: "
            f"num_spatial_dims={num_spatial_dims}."
        )
    # Because we use `tf.nn.separable_conv2d` for both 1D and 2D convs, we set
    # `tf_data_format` using 2D conv format.
    tf_data_format = _convert_data_format(data_format, 4)
    padding = padding.upper()
    if isinstance(strides, int):
        strides = (strides,) * num_spatial_dims
    if isinstance(dilation_rate, int):
        dilation_rate = (dilation_rate,) * num_spatial_dims
    if num_spatial_dims == 1:
        # 1D depthwise conv.
        if data_format == "channels_last":
            strides = (1,) + strides * 2 + (1,)
            spatial_start_dim = 1
        else:
            strides = (1, 1) + strides * 2
            spatial_start_dim = 2
        inputs = tf.expand_dims(inputs, spatial_start_dim)
        depthwise_kernel = tf.expand_dims(depthwise_kernel, axis=0)
        pointwise_kernel = tf.expand_dims(pointwise_kernel, axis=0)
        dilation_rate = None if dilation_rate is None else (1,) + dilation_rate

        outputs = tf.nn.separable_conv2d(
            inputs,
            depthwise_kernel,
            pointwise_kernel,
            strides,
            padding,
            data_format=tf_data_format,
            dilations=dilation_rate,
        )
        return tf.squeeze(outputs, [spatial_start_dim])

    if data_format == "channels_last":
        strides = (1,) + strides + (1,)
    else:
        strides = (1, 1) + strides
    return tf.nn.separable_conv2d(
        inputs,
        depthwise_kernel,
        pointwise_kernel,
        strides,
        padding,
        data_format=tf_data_format,
        dilations=dilation_rate,
    )


def conv_transpose(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    output_padding=None,
    data_format=None,
    dilation_rate=1,
):
    data_format = backend.standardize_data_format(data_format)
    tf_data_format = _convert_data_format(data_format, len(inputs.shape))
    kernel_size = kernel.shape[:-2]
    filters = kernel.shape[-2]
    input_shape = list(inputs.shape)
    symbolic_shape = tf.shape(inputs)
    for i, e in enumerate(input_shape):
        if e is None:
            input_shape[i] = symbolic_shape[i]
    output_shape = compute_conv_transpose_output_shape(
        input_shape,
        kernel_size,
        filters,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    )

    return tf.nn.conv_transpose(
        inputs,
        kernel,
        output_shape,
        strides,
        padding=padding.upper(),
        data_format=tf_data_format,
        dilations=dilation_rate,
    )
keras/src/utils/image_utils.py
keras/src/utils/image_dataset_utils.py
keras/src/utils/image_dataset_utils_test.py
keras/src/ops/operation_utils.py
keras/src/ops/image_test.py
keras/src/ops/image.py
keras/src/ops/nn.py
keras/src/layers/regularization/spatial_dropout.py
keras/src/layers/regularization/spatial_dropout_test.py
keras/src/layers/normalization/batch_normalization.py
keras/src/layers/normalization/group_normalization_test.py
keras/src/layers/rnn/conv_lstm3d.py
keras/src/layers/rnn/conv_lstm2d.py
keras/src/layers/rnn/conv_lstm2d_test.py
keras/src/layers/rnn/conv_lstm3d_test.py
keras/src/layers/rnn/conv_lstm1d_test.py
keras/src/layers/rnn/conv_lstm_test.py
keras/src/layers/rnn/conv_lstm1d.py
keras/src/layers/rnn/conv_lstm.py
keras/src/layers/pooling/global_average_pooling3d.py
keras/src/layers/pooling/global_average_pooling_test.py
keras/src/layers/pooling/max_pooling3d.py
keras/src/layers/pooling/max_pooling1d.py
keras/src/layers/pooling/global_max_pooling3d.py
keras/src/layers/pooling/average_pooling1d.py
keras/src/layers/pooling/global_max_pooling_test.py
keras/src/layers/pooling/global_max_pooling1d.py
keras/src/layers/pooling/max_pooling_test.py
keras/src/layers/pooling/average_pooling_test.py
keras/src/layers/pooling/global_max_pooling2d.py
keras/src/layers/pooling/max_pooling2d.py
keras/src/layers/pooling/global_average_pooling2d.py
keras/src/layers/pooling/average_pooling3d.py
keras/src/layers/pooling/average_pooling2d.py
keras/src/layers/pooling/global_average_pooling1d.py
keras/src/layers/convolutional/conv_test.py
keras/src/layers/convolutional/base_conv.py
keras/src/layers/convolutional/separable_conv2d.py
keras/src/layers/convolutional/depthwise_conv1d.py
keras/src/layers/convolutional/conv2d.py
keras/src/layers/convolutional/conv3d_transpose.py
keras/src/layers/convolutional/base_separable_conv.py
keras/src/layers/convolutional/depthwise_conv_test.py
keras/src/layers/convolutional/conv1d.py
keras/src/layers/convolutional/base_depthwise_conv.py
keras/src/layers/convolutional/depthwise_conv2d.py
keras/src/layers/convolutional/base_conv_transpose.py
keras/src/layers/convolutional/conv2d_transpose.py
keras/src/layers/convolutional/conv3d.py
keras/src/layers/convolutional/separable_conv1d.py
keras/src/layers/convolutional/conv_transpose_test.py
keras/src/layers/convolutional/conv1d_transpose.py
keras/src/layers/preprocessing/random_translation.py
keras/src/layers/preprocessing/center_crop_test.py
keras/src/layers/preprocessing/center_crop.py
keras/src/layers/preprocessing/resizing.py
keras/src/layers/preprocessing/resizing_test.py
keras/src/layers/preprocessing/random_zoom.py
keras/src/layers/preprocessing/random_translation_test.py
keras/src/layers/preprocessing/random_crop.py
keras/src/layers/preprocessing/rescaling_test.py
keras/src/layers/preprocessing/rescaling.py
keras/src/layers/reshaping/up_sampling3d_test.py
keras/src/layers/reshaping/cropping2d.py
keras/src/layers/reshaping/zero_padding3d.py
keras/src/layers/reshaping/zero_padding2d_test.py
keras/src/layers/reshaping/zero_padding2d.py
keras/src/layers/reshaping/flatten_test.py
keras/src/layers/reshaping/cropping3d.py
keras/src/layers/reshaping/up_sampling2d.py
keras/src/layers/reshaping/flatten.py
keras/src/layers/reshaping/cropping2d_test.py
keras/src/layers/reshaping/up_sampling3d.py
keras/src/layers/reshaping/cropping3d_test.py
keras/src/layers/reshaping/up_sampling2d_test.py
keras/src/layers/reshaping/zero_padding3d_test.py
keras/src/callbacks/tensorboard.py
keras/src/applications/mobilenet_v2.py
keras/src/applications/inception_resnet_v2.py
keras/src/applications/mobilenet_v3.py
keras/src/applications/vgg19.py
keras/src/applications/xception.py
keras/src/applications/imagenet_utils.py
keras/src/applications/vgg16.py
keras/src/applications/densenet.py
keras/src/applications/resnet.py
keras/src/applications/resnet_v2.py
keras/src/applications/imagenet_utils_test.py
keras/src/applications/mobilenet.py
keras/src/applications/nasnet.py
keras/src/applications/applications_test.py
keras/src/applications/inception_v3.py
keras/src/applications/convnext.py
keras/src/legacy/backend.py
keras/src/legacy/preprocessing/image.py
keras/src/backend/config.py
keras/src/backend/jax/image.py
keras/src/backend/numpy/image.py
keras/src/backend/tensorflow/image.py
keras/src/backend/tensorflow/nn.py
keras/src/backend/torch/image.py
keras/src/backend/torch/nn.py

~~~

**Result 2**

~~~
exit code 0, 0.4s
880f0cdd6 Fix `ops.ctc_decode` (#19633)
74df92625 Add `PSNR` API (#19616)
63586fa69 Refactor CTC APIs (#19611)
6f45089e9 Docstring edits
2e31633d4 CTC Decoding for JAX and Tensorflow (#19366)
86b08c813 Make TF one_hot input dtype less strict.
1937d487b Generate API (#19530)
            computation cost of fine-tuning large dense layers.
            You can also enable LoRA on an existing layer by calling
            `layer.enable_lora(rank)`.
    """

    def __init__(
        self,
        rank,
        filters,
        kernel_size,
        strides=1,
        padding="valid",
        data_format=None,
        dilation_rate=1,
        groups=1,
        activation=None,
        use_bias=True,
        kernel_initializer="glorot_uniform",
        bias_initializer="zeros",
        kernel_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        bias_constraint=None,
        lora_rank=None,
        **kwargs,
    ):
        super().__init__(activity_regularizer=activity_regularizer, **kwargs)
        self.rank = rank
        self.filters = filters
        self.groups = groups
        self.kernel_size = standardize_tuple(kernel_size, rank, "kernel_size")
        self.strides = standardize_tuple(strides, rank, "strides")
        self.dilation_rate = standardize_tuple(
            dilation_rate, rank, "dilation_rate"
        )
        self.padding = standardize_padding(padding, allow_causal=rank == 1)
        self.data_format = standardize_data_format(data_format)
        self.activation = activations.get(activation)
        self.use_bias = use_bias
        self.kernel_initializer = initializers.get(kernel_initializer)
        self.bias_initializer = initializers.get(bias_initializer)
        self.kernel_regularizer = regularizers.get(kernel_regularizer)
        self.bias_regularizer = regularizers.get(bias_regularizer)
        self.kernel_constraint = constraints.get(kernel_constraint)
        self.bias_constraint = constraints.get(bias_constraint)
        self.lora_rank = lora_rank
        self.lora_enabled = False
        self.input_spec = InputSpec(min_ndim=self.rank + 2)
        self.data_format = self.data_format

        if self.filters is not None and self.filters <= 0:
            raise ValueError(
                "Invalid value for argument `filters`. Expected a strictly "
                f"positive value. Received filters={self.filters}."
            )

        if self.groups <= 0:
            raise ValueError(
                "The number of groups must be a positive integer. "
                f"Received: groups={self.groups}."
            )

        if self.filters is not None and self.filters % self.groups != 0:
            raise ValueError(
                "The number of filters must be evenly divisible by the "
                f"number of groups. Received: groups={self.groups}, "
                f"filters={self.filters}."
            )

        if not all(self.kernel_size):
            raise ValueError(
                "The argument `kernel_size` cannot contain 0. Received "
                f"kernel_size={self.kernel_size}."
            )

        if not all(self.strides):
            raise ValueError(
                "The argument `strides` cannot contains 0. Received "
                f"strides={self.strides}"
            )

        if max(self.strides) > 1 and max(self.dilation_rate) > 1:
            raise ValueError(
                "`strides > 1` not supported in conjunction with "
                f"`dilation_rate > 1`. Received: strides={self.strides} and "
                f"dilation_rate={self.dilation_rate}"
            )

    def build(self, input_shape):
        if self.data_format == "channels_last":
            channel_axis = -1
            input_channel = input_shape[-1]
        else:
            channel_axis = 1
            input_channel = input_shape[1]
        self.input_spec = InputSpec(
            min_ndim=self.rank + 2, axes={channel_axis: input_channel}
        )
        if input_channel % self.groups != 0:
            raise ValueError(
                "The number of input channels must be evenly divisible by "
                f"the number of groups. Received groups={self.groups}, but the "
                f"input has {input_channel} channels (full input shape is "
                f"{input_shape})."
            )
        kernel_shape = self.kernel_size + (
            input_channel // self.groups,
            self.filters,
        )

        # compute_output_shape contains some validation logic for the input
        # shape, and make sure the output shape has all positive dimensions.
        self.compute_output_shape(input_shape)

        self._kernel = self.add_weight(
            name="kernel",
            shape=kernel_shape,
            initializer=self.kernel_initializer,
            regularizer=self.kernel_regularizer,
            constraint=self.kernel_constraint,
            trainable=True,
            dtype=self.dtype,
        )
        if self.use_bias:
            self.bias = self.add_weight(
                name="bias",
                shape=(self.filters,),
                initializer=self.bias_initializer,
                regularizer=self.bias_regularizer,
                constraint=self.bias_constraint,
                trainable=True,
                dtype=self.dtype,
            )
        else:
            self.bias = None
        self.built = True
        if self.lora_rank:
            self.enable_lora(self.lora_rank)

    @property
    def kernel(self):
        if not self.built:
            raise AttributeError(
                "You must build the layer before accessing `kernel`."
            )
        if self.lora_enabled:
            return self._kernel + ops.matmul(
                self.lora_kernel_a, self.lora_kernel_b
            )
        return self._kernel

    def convolution_op(self, inputs, kernel):
        return ops.conv(
            inputs,
            kernel,

...[29157 characters omitted]...
padding=padding,
                    data_format=data_format,
                    dilation_rate=dilation_rate,
                    groups=groups,
                )
            ]
        )
        new_model.build(input_shape)
        new_model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(x), new_model.predict(x))

        # Try loading a normal checkpoint into a lora model
        new_model.save_weights(temp_filepath)
        model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(x), new_model.predict(x))

    @pytest.mark.requires_trainable_backend
    def test_lora_weight_name(self):

        class MyModel(models.Model):
            def __init__(self):
                super().__init__(name="mymodel")
                self.conv2d = layers.Conv2D(4, 3, name="conv2d")

            def build(self, input_shape):
                self.conv2d.build(input_shape)

            def call(self, x):
                return self.conv2d(x)

        model = MyModel()
        model.build((None, 5, 5, 4))
        model.conv2d.enable_lora(2)
        self.assertEqual(
            model.conv2d.lora_kernel_a.path, "mymodel/conv2d/lora_kernel_a"
        )

    @pytest.mark.requires_trainable_backend
    def test_lora_rank_argument(self):
        self.run_layer_test(
            layers.Conv2D,
            init_kwargs={
                "filters": 5,
                "kernel_size": 3,
                "activation": "sigmoid",
                "data_format": "channels_last",
                "kernel_regularizer": "l2",
                "lora_rank": 2,
            },
            input_shape=(2, 5, 5, 4),
            expected_output_shape=(2, 3, 3, 5),
            expected_num_trainable_weights=3,
            expected_num_non_trainable_weights=1,
            expected_num_seed_generators=0,
            expected_num_losses=2,  # we have 2 regularizers.
            supports_masking=False,
        )


class ConvCorrectnessTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "groups": 1,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2,),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "causal",
            "data_format": "channels_last",
            "dilation_rate": (2,),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (2,),
            "strides": (2,),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (2,),
            "strides": (2,),
            "padding": "valid",
            "data_format": "channels_first",
            "dilation_rate": 1,
            "groups": 2,
        },
    )
    def test_conv1d(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
        groups,
    ):
        layer = layers.Conv1D(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )

        inputs = np.random.normal(size=[2, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv1d(
            inputs,
            kernel_weights,
            bias_weights,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "groups": 1,
        },
        {
            "filters": 4,
            "kernel_size": 3,
            "strides": 2,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "groups": 1,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 2),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 3),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (4, 3),
            "strides": (2, 1),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (4, 3),
            "strides": (2, 1),
            "padding": "valid",
            "data_format": "channels_first",
            "dilation_rate": (1, 1),
            "groups": 2,
        },
    )
    def test_conv2d(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
        groups,
    ):
        layer = layers.Conv2D(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )

        inputs = np.random.normal(size=[2, 8, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv2d(
            inputs,
            kernel_weights,
            bias_weights,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )
        self.assertAllClose(outputs, expected, rtol=5e-4)

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "groups": 1,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 2, 2),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 3, 4),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (2, 2, 3),
            "strides": (2, 1, 2),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": (1, 1, 1),
            "groups": 2,
        },
        {
            "filters": 6,
            "kernel_size": (2, 2, 3),
            "strides": (2, 1, 2),
            "padding": "valid",
            "data_format": "channels_first",
            "dilation_rate": (1, 1, 1),
            "groups": 2,
        },
    )
    def test_conv3d(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
        groups,
    ):
        layer = layers.Conv3D(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )

        inputs = np.random.normal(size=[2, 8, 8, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv3d(
            inputs,
            kernel_weights,
            bias_weights,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
            groups=groups,
        )
        self.assertAllClose(outputs, expected, rtol=1e-3)

    def test_conv_constraints(self):
        layer = layers.Conv2D(
            filters=4,
            kernel_size=3,
            kernel_constraint="non_neg",
        )
        layer.build((None, 5, 5, 3))
        self.assertIsInstance(layer.kernel.constraint, constraints.NonNeg)
        layer = layers.Conv2D(
            filters=4,
            kernel_size=3,
            bias_constraint="non_neg",
        )
        layer.build((None, 5, 5, 3))
        self.assertIsInstance(layer.bias.constraint, constraints.NonNeg)

~~~

#### 3. bash

~~~
cd /testbed; grep -n "^def _convert_data_format" -A75 keras/src/backend/tensorflow/nn.py; sed -n 1,215p keras/src/layers/convolutional/conv_test.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
189:def _convert_data_format(data_format, ndim):
190-    if data_format == "channels_last":
191-        if ndim == 3:
192-            return "NWC"
193-        elif ndim == 4:
194-            return "NHWC"
195-        elif ndim == 5:
196-            return "NDHWC"
197-        else:
198-            raise ValueError(
199-                f"Input rank not supported: {ndim}. "
200-                "Expected values are [3, 4, 5]"
201-            )
202-    elif data_format == "channels_first":
203-        if ndim == 3:
204-            return "NCW"
205-        elif ndim == 4:
206-            return "NCHW"
207-        elif ndim == 5:
208-            return "NCDHW"
209-        else:
210-            raise ValueError(
211-                f"Input rank not supported: {ndim}. "
212-                "Expected values are [3, 4, 5]"
213-            )
214-    else:
215-        raise ValueError(
216-            f"Invalid data_format: {data_format}. "
217-            'Expected values are ["channels_first", "channels_last"]'
218-        )
219-
220-
221-def conv(
222-    inputs,
223-    kernel,
224-    strides=1,
225-    padding="valid",
226-    data_format=None,
227-    dilation_rate=1,
228-):
229-    def _conv():
230-        tf_data_format = _convert_data_format(data_format, len(inputs.shape))
231-        return tf.nn.convolution(
232-            inputs,
233-            kernel,
234-            strides,
235-            padding.upper(),
236-            data_format=tf_data_format,
237-            dilations=dilation_rate,
238-        )
239-
240-    # Reason for making this function is in Tensorflow, `groups > 1` does not
241-    # work on CPU for `tf.nn.convolution`, but wrapping it by XLA works.
242-    @tf.function(jit_compile=True)
243-    def _conv_xla():
244-        return _conv()
245-
246-    data_format = backend.standardize_data_format(data_format)
247-    if data_format == "channels_last":
248-        channels = inputs.shape[-1]
249-    else:
250-        channels = inputs.shape[1]
251-    if channels != kernel.shape[-2]:
252-        # If kernel's in_channel does not match input's channels,  it indicates
253-        # convolution is broken down into groups.
254-        return _conv_xla()
255-    return _conv()
256-
257-
258-def depthwise_conv(
259-    inputs,
260-    kernel,
261-    strides=1,
262-    padding="valid",
263-    data_format=None,
264-    dilation_rate=1,
import os

import numpy as np
import pytest
from absl.testing import parameterized
from numpy.lib.stride_tricks import as_strided

from keras.src import backend
from keras.src import constraints
from keras.src import layers
from keras.src import models
from keras.src import saving
from keras.src import testing


def _same_padding(input_size, kernel_size, stride):
    if input_size % stride == 0:
        padding = max(kernel_size - stride, 0)
    else:
        padding = max(kernel_size - (input_size % stride), 0)
    return padding // 2, padding - padding // 2


def np_conv1d(
    x,
    kernel_weights,
    bias_weights,
    strides,
    padding,
    data_format,
    dilation_rate,
    groups,
):
    if data_format == "channels_first":
        x = x.swapaxes(1, 2)
    if isinstance(strides, (tuple, list)):
        h_stride = strides[0]
    else:
        h_stride = strides
    if isinstance(dilation_rate, (tuple, list)):
        dilation_rate = dilation_rate[0]
    kernel_size, ch_in, ch_out = kernel_weights.shape

    if dilation_rate > 1:
        new_kernel_size = kernel_size + (dilation_rate - 1) * (kernel_size - 1)
        new_kernel_weights = np.zeros(
            (new_kernel_size, ch_in, ch_out), dtype=kernel_weights.dtype
        )
        new_kernel_weights[::dilation_rate] = kernel_weights
        kernel_weights = new_kernel_weights
        kernel_size = kernel_weights.shape[0]

    if padding != "valid":
        n_batch, h_x, _ = x.shape
        h_pad = _same_padding(h_x, kernel_size, h_stride)
        npad = [(0, 0)] * x.ndim
        if padding == "causal":
            npad[1] = (h_pad[0] + h_pad[1], 0)
        else:
            npad[1] = h_pad
        x = np.pad(x, pad_width=npad, mode="constant", constant_values=0)

    n_batch, h_x, _ = x.shape
    h_out = int((h_x - kernel_size) / h_stride) + 1

    kernel_weights = kernel_weights.reshape(-1, ch_out)
    bias_weights = bias_weights.reshape(1, ch_out)

    out_grps = []
    for grp in range(1, groups + 1):
        x_in = x[..., (grp - 1) * ch_in : grp * ch_in]
        stride_shape = (n_batch, h_out, kernel_size, ch_in)
        strides = (
            x_in.strides[0],
            h_stride * x_in.strides[1],
            x_in.strides[1],
            x_in.strides[2],
        )
        inner_dim = kernel_size * ch_in
        x_strided = as_strided(
            x_in, shape=stride_shape, strides=strides
        ).reshape(n_batch, h_out, inner_dim)
        ch_out_groups = ch_out // groups
        kernel_weights_grp = kernel_weights[
            ..., (grp - 1) * ch_out_groups : grp * ch_out_groups
        ]
        bias_weights_grp = bias_weights[
            ..., (grp - 1) * ch_out_groups : grp * ch_out_groups
        ]
        out_grps.append(x_strided @ kernel_weights_grp + bias_weights_grp)
    out = np.concatenate(out_grps, axis=-1)
    if data_format == "channels_first":
        out = out.swapaxes(1, 2)
    return out


def np_conv2d(
    x,
    kernel_weights,
    bias_weights,
    strides,
    padding,
    data_format,
    dilation_rate,
    groups,
):
    if data_format == "channels_first":
        x = x.transpose((0, 2, 3, 1))
    if isinstance(strides, (tuple, list)):
        h_stride, w_stride = strides
    else:
        h_stride = strides
        w_stride = strides
    if isinstance(dilation_rate, (tuple, list)):
        h_dilation, w_dilation = dilation_rate
    else:
        h_dilation = dilation_rate
        w_dilation = dilation_rate
    h_kernel, w_kernel, ch_in, ch_out = kernel_weights.shape

    if h_dilation > 1 or w_dilation > 1:
        new_h_kernel = h_kernel + (h_dilation - 1) * (h_kernel - 1)
        new_w_kernel = w_kernel + (w_dilation - 1) * (w_kernel - 1)
        new_kenel_size_tuple = (new_h_kernel, new_w_kernel)
        new_kernel_weights = np.zeros(
            (*new_kenel_size_tuple, ch_in, ch_out),
            dtype=kernel_weights.dtype,
        )
        new_kernel_weights[::h_dilation, ::w_dilation] = kernel_weights
        kernel_weights = new_kernel_weights
        h_kernel, w_kernel = kernel_weights.shape[:2]

    if padding == "same":
        n_batch, h_x, w_x, _ = x.shape
        h_pad = _same_padding(h_x, h_kernel, h_stride)
        w_pad = _same_padding(w_x, w_kernel, w_stride)
        npad = [(0, 0)] * x.ndim
        npad[1] = h_pad
        npad[2] = w_pad
        x = np.pad(x, pad_width=npad, mode="constant", constant_values=0)

    n_batch, h_x, w_x, _ = x.shape
    h_out = int((h_x - h_kernel) / h_stride) + 1
    w_out = int((w_x - w_kernel) / w_stride) + 1

    out_grps = []
    for grp in range(1, groups + 1):
        x_in = x[..., (grp - 1) * ch_in : grp * ch_in]
        stride_shape = (n_batch, h_out, w_out, h_kernel, w_kernel, ch_in)
        strides = (
            x_in.strides[0],
            h_stride * x_in.strides[1],
            w_stride * x_in.strides[2],
            x_in.strides[1],
            x_in.strides[2],
            x_in.strides[3],
        )
        inner_dim = h_kernel * w_kernel * ch_in
        x_strided = as_strided(
            x_in, shape=stride_shape, strides=strides
        ).reshape(-1, inner_dim)
        ch_out_groups = ch_out // groups
        kernel_weights_grp = kernel_weights[
            ..., (grp - 1) * ch_out_groups : grp * ch_out_groups
        ].reshape(-1, ch_out_groups)
        bias_weights_grp = bias_weights[
            ..., (grp - 1) * ch_out_groups : grp * ch_out_groups
        ]
        out_grps.append(x_strided @ kernel_weights_grp + bias_weights_grp)
    out = np.concatenate(out_grps, axis=-1).reshape(
        n_batch, h_out, w_out, ch_out
    )
    if data_format == "channels_first":
        out = out.transpose((0, 3, 1, 2))
    return out


def np_conv3d(
    x,
    kernel_weights,
    bias_weights,
    strides,
    padding,
    data_format,
    dilation_rate,
    groups,
):
    if data_format == "channels_first":
        x = x.transpose((0, 2, 3, 4, 1))
    if isinstance(strides, (tuple, list)):
        h_stride, w_stride, d_stride = strides
    else:
        h_stride = strides
        w_stride = strides
        d_stride = strides
    if isinstance(dilation_rate, (tuple, list)):
        h_dilation, w_dilation, d_dilation = dilation_rate
    else:
        h_dilation = dilation_rate
        w_dilation = dilation_rate
        d_dilation = dilation_rate

    h_kernel, w_kernel, d_kernel, ch_in, ch_out = kernel_weights.shape

    if h_dilation > 1 or w_dilation > 1 or d_dilation > 1:
        new_h_kernel = h_kernel + (h_dilation - 1) * (h_kernel - 1)
        new_w_kernel = w_kernel + (w_dilation - 1) * (w_kernel - 1)
        new_d_kernel = d_kernel + (d_dilation - 1) * (d_kernel - 1)
        new_kenel_size_tuple = (new_h_kernel, new_w_kernel, new_d_kernel)
        new_kernel_weights = np.zeros(
            (*new_kenel_size_tuple, ch_in, ch_out),
            dtype=kernel_weights.dtype,
        )
        new_kernel_weights[::h_dilation, ::w_dilation, ::d_dilation] = (
            kernel_weights

~~~

#### 4. bash

~~~
cd /testbed; sed -n 205,290p keras/src/layers/convolutional/base_conv.py; sed -n 150,240p keras/src/layers/convolutional/base_conv_transpose.py; cat keras/src/layers/convolutional/conv_transpose_test.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
            self.bias = self.add_weight(
                name="bias",
                shape=(self.filters,),
                initializer=self.bias_initializer,
                regularizer=self.bias_regularizer,
                constraint=self.bias_constraint,
                trainable=True,
                dtype=self.dtype,
            )
        else:
            self.bias = None
        self.built = True
        if self.lora_rank:
            self.enable_lora(self.lora_rank)

    @property
    def kernel(self):
        if not self.built:
            raise AttributeError(
                "You must build the layer before accessing `kernel`."
            )
        if self.lora_enabled:
            return self._kernel + ops.matmul(
                self.lora_kernel_a, self.lora_kernel_b
            )
        return self._kernel

    def convolution_op(self, inputs, kernel):
        return ops.conv(
            inputs,
            kernel,
            strides=list(self.strides),
            padding=self.padding,
            dilation_rate=self.dilation_rate,
            data_format=self.data_format,
        )

    def call(self, inputs):
        outputs = self.convolution_op(
            inputs,
            self.kernel,
        )
        if self.use_bias:
            if self.data_format == "channels_last":
                bias_shape = (1,) * (self.rank + 1) + (self.filters,)
            else:
                bias_shape = (1, self.filters) + (1,) * self.rank
            bias = ops.reshape(self.bias, bias_shape)
            outputs += bias

        if self.activation is not None:
            return self.activation(outputs)
        return outputs

    def compute_output_shape(self, input_shape):
        return compute_conv_output_shape(
            input_shape,
            self.filters,
            self.kernel_size,
            strides=self.strides,
            padding=self.padding,
            data_format=self.data_format,
            dilation_rate=self.dilation_rate,
        )

    def enable_lora(
        self, rank, a_initializer="he_uniform", b_initializer="zeros"
    ):
        if self.kernel_constraint:
            raise ValueError(
                "Lora is incompatible with kernel constraints. "
                "In order to enable lora on this layer, remove the "
                "`kernel_constraint` argument."
            )
        if not self.built:
            raise ValueError(
                "Cannot enable lora on a layer that isn't yet built."
            )
        if self.lora_enabled:
            raise ValueError(
                "lora is already enabled. "
                "This can only be done once per layer."
            )
        self._tracker.unlock()
        self.lora_kernel_a = self.add_weight(
            name="lora_kernel_a",
                f"dilation_rate={self.dilation_rate}"
            )

    def build(self, input_shape):
        if self.data_format == "channels_last":
            channel_axis = -1
            input_channel = input_shape[-1]
        else:
            channel_axis = 1
            input_channel = input_shape[1]
        self.input_spec = InputSpec(
            min_ndim=self.rank + 2, axes={channel_axis: input_channel}
        )
        kernel_shape = self.kernel_size + (
            self.filters,
            input_channel,
        )

        self.kernel = self.add_weight(
            name="kernel",
            shape=kernel_shape,
            initializer=self.kernel_initializer,
            regularizer=self.kernel_regularizer,
            constraint=self.kernel_constraint,
            trainable=True,
            dtype=self.dtype,
        )
        if self.use_bias:
            self.bias = self.add_weight(
                name="bias",
                shape=(self.filters,),
                initializer=self.bias_initializer,
                regularizer=self.bias_regularizer,
                constraint=self.bias_constraint,
                trainable=True,
                dtype=self.dtype,
            )
        else:
            self.bias = None
        self.built = True

    def call(self, inputs):
        outputs = ops.conv_transpose(
            inputs,
            self.kernel,
            strides=list(self.strides),
            padding=self.padding,
            output_padding=self.output_padding,
            dilation_rate=self.dilation_rate,
            data_format=self.data_format,
        )

        if self.use_bias:
            if self.data_format == "channels_last":
                bias_shape = (1,) * (self.rank + 1) + (self.filters,)
            else:
                bias_shape = (1, self.filters) + (1,) * self.rank
            bias = ops.reshape(self.bias, bias_shape)
            outputs += bias

        if self.activation is not None:
            return self.activation(outputs)
        return outputs

    def compute_output_shape(self, input_shape):
        return compute_conv_transpose_output_shape(
            input_shape,
            self.kernel_size,
            self.filters,
            strides=self.strides,
            padding=self.padding,
            output_padding=self.output_padding,
            data_format=self.data_format,
            dilation_rate=self.dilation_rate,
        )

    def get_config(self):
        config = super().get_config()
        config.update(
            {
                "filters": self.filters,
                "kernel_size": self.kernel_size,
                "strides": self.strides,
                "padding": self.padding,
                "data_format": self.data_format,
                "dilation_rate": self.dilation_rate,
                "activation": activations.serialize(self.activation),
                "use_bias": self.use_bias,
                "kernel_initializer": initializers.serialize(
                    self.kernel_initializer
                ),
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import layers
from keras.src import testing
...[17414 characters omitted]...
dding": "same",
            "output_padding": 2,
            "data_format": "channels_last",
            "dilation_rate": (1,),
        },
        {
            "filters": 6,
            "kernel_size": (2,),
            "strides": (2,),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
    )
    def test_conv1d_transpose(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.Conv1DTranspose(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv1d_transpose(
            inputs,
            kernel_weights,
            bias_weights,
            strides,
            padding,
            output_padding,
            data_format,
            dilation_rate,
        )
        self.assertAllClose(outputs, expected, atol=1e-5)

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 2,
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "filters": 6,
            "kernel_size": 7,
            "strides": 16,
            "padding": "same",
            "output_padding": 2,
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
        },
        {
            "filters": 6,
            "kernel_size": (2, 3),
            "strides": (2, 1),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
        },
        {
            "filters": 2,
            "kernel_size": (7, 7),
            "strides": (16, 16),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
        },
    )
    def test_conv2d_transpose(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.Conv2DTranspose(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 14, 14, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv2d_transpose(
            inputs,
            kernel_weights,
            bias_weights,
            strides,
            padding,
            output_padding,
            data_format,
            dilation_rate,
        )
        self.assertAllClose(outputs, expected, atol=1e-5)

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 2,
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 3,
            "padding": "same",
            "output_padding": 2,
            "data_format": "channels_last",
            "dilation_rate": (1, 1, 1),
        },
        {
            "filters": 6,
            "kernel_size": (2, 2, 3),
            "strides": (2, 1, 2),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": (1, 1, 1),
        },
    )
    def test_conv3d_transpose(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.Conv3DTranspose(
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 8, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(filters,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_conv3d_transpose(
            inputs,
            kernel_weights,
            bias_weights,
            strides,
            padding,
            output_padding,
            data_format,
            dilation_rate,
        )
        self.assertAllClose(outputs, expected, atol=1e-5)

    @parameterized.product(
        kernel_size=list(range(1, 5)),
        strides=list(range(1, 5)),
        padding=["same", "valid"],
        output_padding=[None] + list(range(1, 5)),
    )
    def test_conv1d_transpose_consistency(
        self, kernel_size, strides, padding, output_padding
    ):
        """Test conv transpose, on an 1D array of size 3, against several
        convolution parameters. In particular, tests if Torch inconsistencies
        are raised.
        """

        # output_padding cannot be greater than strides
        if isinstance(output_padding, int) and output_padding >= strides:
            pytest.skip(
                "`output_padding` greater than `strides` is not supported"
            )

        if backend.config.image_data_format() == "channels_last":
            input_shape = (1, 3, 1)
        else:
            input_shape = (1, 1, 3)

        input = np.ones(shape=input_shape)
        kernel_weights = np.arange(1, kernel_size + 1).reshape(
            (kernel_size, 1, 1)
        )

        # Expected result
        expected_res = np_conv1d_transpose(
            x=input,
            kernel_weights=kernel_weights,
            bias_weights=np.zeros(shape=(1,)),
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=1,
        )

        # keras layer
        kc_layer = layers.Conv1DTranspose(
            filters=1,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            dilation_rate=1,
        )
        kc_layer.build(input_shape=input_shape)
        kc_layer.kernel.assign(kernel_weights)

        # Special cases for Torch
        if backend.backend() == "torch":
            # The following set of arguments lead to Torch output padding to be
            # greater than strides, which is not supported by Torch.
            # An error is raised.
            if (kernel_size, strides, padding, output_padding) in [
                (2, 1, "same", None),
                (4, 1, "same", None),
            ]:
                with pytest.raises(ValueError):
                    kc_res = kc_layer(input)
                return

            # When both torch_padding and torch_output_padding are greater
            # than 0, Torch outputs are inconsistent with the ones from
            # Tensorflow. A warning is raised, and we expect the results to be
            # different.
            (
                torch_padding,
                torch_output_padding,
            ) = _convert_conv_tranpose_padding_args_from_keras_to_torch(
                kernel_size=kernel_size,
                stride=strides,
                dilation_rate=1,
                padding=padding,
                output_padding=output_padding,
            )
            if torch_padding > 0 and torch_output_padding > 0:
                with pytest.raises(AssertionError):
                    kc_res = kc_layer(input)
                    self.assertAllClose(expected_res, kc_res, atol=1e-5)
                return

        # Compare results
        kc_res = kc_layer(input)
        self.assertAllClose(expected_res, kc_res, atol=1e-5)

    @parameterized.product(
        kernel_size=list(range(1, 5)),
        strides=list(range(1, 5)),
        padding=["same", "valid"],
        output_padding=[None] + list(range(1, 5)),
    )
    def test_shape_inference_static_unknown_shape(
        self, kernel_size, strides, padding, output_padding
    ):
        if backend.config.image_data_format() == "channels_last":
            input_shape = (None, None, 3)
            output_tensor_shape = (None, None, None, 2)
        else:
            input_shape = (3, None, None)
            output_tensor_shape = (None, 2, None, None)
        x = layers.Input(shape=input_shape)
        x = layers.Conv2DTranspose(
            filters=2,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            output_padding=output_padding,
            dilation_rate=1,
        )(x)
        self.assertEqual(x.shape, output_tensor_shape)

~~~

#### 5. bash

~~~
cd /testbed; grep -n "channels_first\|def test_.*conv\|image_data_format\|data_format" keras/src/ops/nn_test.py | head -150; grep -rn "_transpose_spatial\|channels_first\|_convert_data_format" keras/src/backend/tensorflow keras/src/backend/common | head -40; grep -rn "channels_first" keras/src/layers/rnn/*test.py keras/src/layers/convolutional/*test.py; git log --oneline -S_transpose_spatial_inputs
~~~

**Result 5**

~~~
exit code 0, 2.6s
118:        data_format = backend.config.image_data_format()
119:        if data_format == "channels_last":
126:            (None, 7, 3) if data_format == "channels_last" else (None, 3, 7),
130:            (None, 4, 3) if data_format == "channels_last" else (None, 3, 4),
133:        if data_format == "channels_last":
140:            if data_format == "channels_last"
147:                if data_format == "channels_last"
155:                if data_format == "channels_last"
161:        data_format = backend.config.image_data_format()
162:        if data_format == "channels_last":
169:            (None, 7, 3) if data_format == "channels_last" else (None, 3, 7),
173:            (None, 4, 3) if data_format == "channels_last" else (None, 3, 4),
176:        if data_format == "channels_last":
185:                if data_format == "channels_last"
193:                if data_format == "channels_last"
201:                if data_format == "channels_last"
220:    def test_conv(self):
221:        data_format = backend.config.image_data_format()
223:        if data_format == "channels_last":
234:                    if data_format == "channels_last"
243:                    if data_format == "channels_last"
249:            (None, 7, 2) if data_format == "channels_last" else (None, 2, 7),
253:        if data_format == "channels_last":
264:                    if data_format == "channels_last"
273:                    if data_format == "channels_last"
281:                if data_format == "channels_last"
287:        if data_format == "channels_last":
298:                    if data_format == "channels_last"
307:                    if data_format == "channels_last"
315:                if data_format == "channels_last"
321:        if data_format == "channels_last":
332:                    if data_format == "channels_last"
341:                    if data_format == "channels_last"
351:                if data_format == "channels_last"
356:    def test_depthwise_conv(self):
357:        data_format = backend.config.image_data_format()
359:        if data_format == "channels_last":
370:                    if data_format == "channels_last"
381:                    if data_format == "channels_last"
387:            (None, 7, 3) if data_format == "channels_last" else (None, 3, 7),
391:        if data_format == "channels_last":
402:                    if data_format == "channels_last"
413:                    if data_format == "channels_last"
421:                if data_format == "channels_last"
431:                if data_format == "channels_last"
436:    def test_separable_conv(self):
437:        data_format = backend.config.image_data_format()
439:        if data_format == "channels_last":
450:            (None, 17, 5) if data_format == "channels_last" else (None, 5, 17),
456:            (None, 20, 5) if data_format == "channels_last" else (None, 5, 20),
462:            (None, 7, 5) if data_format == "channels_last" else (None, 5, 7),
466:        if data_format == "channels_last":
479:                if data_format == "channels_last"
489:                if data_format == "channels_last"
499:                if data_format == "channels_last"
504:    def test_conv_transpose(self):
505:        data_format = backend.config.image_data_format()
506:        if data_format == "channels_last":
514:            (None, 8, 5) if data_format == "channels_last" else (None, 5, 8),
518:            (None, 8, 5) if data_format == "channels_last" else (None, 5, 8),
524:            (None, 21, 5) if data_format == "channels_last" else (None, 5, 21),
527:        if data_format == "channels_last":
537:                if data_format == "channels_last"
545:                if data_format == "channels_last"
555:                if data_format == "channels_last"
730:        data_format = backend.config.image_data_format()
731:        if data_format == "channels_last":
738:            (1, 7, 3) if data_format == "channels_last" else (1, 3, 7),
742:            (1, 4, 3) if data_format == "channels_last" else (1, 3, 4),
745:        if data_format == "channels_last":
752:            (1, 7, 7, 3) if data_format == "channels_last" else (1, 3, 7, 7),
756:            (1, 4, 4, 3) if data_format == "channels_last" else (1, 3, 4, 4),
760:            (1, 4, 4, 3) if data_format == "channels_last" else (1, 3, 4, 4),
764:        data_format = backend.config.image_data_format()
765:        if data_format == "channels_last":
772:            (1, 7, 3) if data_format == "channels_last" else (1, 3, 7),
776:            (1, 4, 3) if data_format == "channels_last" else (1, 3, 4),
779:        if data_format == "channels_last":
786:            (1, 7, 7, 3) if data_format == "channels_last" else (1, 3, 7, 7),
790:            (1, 4, 4, 3) if data_format == "channels_last" else (1, 3, 4, 4),
794:            (1, 4, 4, 3) if data_format == "channels_last" else (1, 3, 4, 4),
797:    def test_conv(self):
798:        data_format = backend.config.image_data_format()
800:        if data_format == "channels_last":
808:            (2, 17, 2) if data_format == "channels_last" else (2, 2, 17),
812:            (2, 20, 2) if data_format == "channels_last" else (2, 2, 20),
816:            (2, 7, 2) if data_format == "channels_last" else (2, 2, 7),
820:        if data_format == "channels_last":
828:            (2, 9, 9, 2) if data_format == "channels_last" else (2, 2, 9, 9),
834:                if data_format == "channels_last"
840:            (2, 4, 9, 2) if data_format == "channels_last" else (2, 2, 4, 9),
844:        if data_format == "channels_last":
854:                if data_format == "channels_last"
862:                if data_format == "channels_last"
872:                if data_format == "channels_last"
877:    def test_depthwise_conv(self):
878:        data_format = backend.config.image_data_format()
880:        if data_format == "channels_last":
888:            (2, 17, 3) if data_format == "channels_last" else (2, 3, 17),
892:            (2, 20, 3) if data_format == "channels_last" else (2, 3, 20),
896:            (2, 7, 3) if data_format == "channels_last" else (2, 3, 7),
900:        if data_format == "channels_last":
908:            (2, 9, 9, 3) if data_format == "channels_last" else (2, 3, 9, 9),
912:            (2, 10, 5, 3) if data_format == "channels_last" else (2, 3, 10, 5),
916:            (2, 4, 4, 3) if data_format == "channels_last" else (2, 3, 4, 4),
922:            (2, 4, 5, 3) if data_format == "channels_last" else (2, 3, 4, 5),
925:    def test_separable_conv(self):
926:        data_format = backend.config.image_data_format()
928:        if data_format == "channels_last":
939:            (2, 17, 5) if data_format == "channels_last" else (2, 5, 17),
945:            (2, 20, 5) if data_format == "channels_last" else (2, 5, 20),
951:            (2, 7, 5) if data_format == "channels_last" else (2, 5, 7),
955:        if data_format == "channels_last":
966:            (2, 9, 9, 5) if data_format == "channels_last" else (2, 5, 9, 9),
972:            (2, 10, 5, 5) if data_format == "channels_last" else (2, 5, 10, 5),
978:            (2, 4, 5, 5) if data_format == "channels_last" else (2, 5, 4, 5),
981:    def test_conv_transpose(self):
982:        data_format = backend.config.image_data_format()
983:        if data_format == "channels_last":
991:            (2, 8, 5) if data_format == "channels_last" else (2, 5, 8),
995:            (2, 8, 5) if data_format == "channels_last" else (2, 5, 8),
1001:            (2, 21, 5) if data_format == "channels_last" else (2, 5, 21),
1004:        if data_format == "channels_last":
1012:            (2, 8, 8, 5) if data_format == "channels_last" else (2, 5, 8, 8),
1016:            (2, 8, 8, 5) if data_format == "channels_last" else (2, 5, 8, 8),
1024:                if data_format == "channels_last"
1273:        data_format = backend.config.image_data_format()
1275:        if data_format == "channels_last":
1282:            np_maxpool1d(x, 2, 1, padding="valid", data_format=data_format),
1286:            np_maxpool1d(x, 2, 2, padding="same", data_format=data_format),
1290:        if data_format == "channels_last":
1297:            np_maxpool2d(x, 2, 1, padding="valid", data_format=data_format),
1301:            np_maxpool2d(x, 2, (2, 1), padding="same", data_format=data_format),
1305:        data_format = backend.config.image_data_format()
1307:        if data_format == "channels_last":
1314:            np_avgpool1d(x, 2, 1, padding="valid", data_format=data_format),
1318:        if data_format == "channels_last":
1325:            np_avgpool2d(x, 2, 1, padding="valid", data_format=data_format),
1333:        data_format = backend.config.image_data_format()
1335:        if data_format == "channels_last":
1343:            np_avgpool1d(x, 2, 2, padding="same", data_format=data_format),
1347:        if data_format == "channels_last":
1354:            np_avgpool2d(x, 2, (2, 1), padding="same", data_format=data_format),
1362:    def test_conv_1d(self, strides, padding, dilation_rate):
1366:        if backend.config.image_data_format() == "channels_last":
1386:            data_format=backend.config.image_data_format(),
1393:    def test_conv_2d(self, strides, padding):
1394:        if backend.config.image_data_format() == "channels_last":
1408:            data_format=backend.config.image_data_format(),
1415:    def test_conv_2d_group_2(self, strides, dilation_rate):
/usr/bin/grep: keras/src/backend/tensorflow/__pycache__/nn.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/backend/tensorflow/__pycache__/image.cpython-39.pyc: binary file matches
keras/src/backend/tensorflow/image.py:19:    if data_format == "channels_first":
keras/src/backend/tensorflow/image.py:31:    if data_format == "channels_first":
keras/src/backend/tensorflow/image.py:71:    if data_format == "channels_first":
keras/src/backend/tensorflow/image.py:231:    if data_format == "channels_first":
keras/src/backend/tensorflow/image.py:291:    if data_format == "channels_first":
keras/src/backend/tensorflow/image.py:304:    if data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:103:def _transpose_spatial_inputs(inputs):
keras/src/backend/tensorflow/nn.py:105:    # Tensorflow pooling does not support `channels_first` format, so
keras/src/backend/tensorflow/nn.py:121:def _transpose_spatial_outputs(outputs):
keras/src/backend/tensorflow/nn.py:122:    # Undo the transpose in `_transpose_spatial_inputs`.
keras/src/backend/tensorflow/nn.py:143:    tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
keras/src/backend/tensorflow/nn.py:144:    if data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:145:        # Tensorflow pooling does not support `channels_first` format, so
keras/src/backend/tensorflow/nn.py:147:        inputs = _transpose_spatial_inputs(inputs)
keras/src/backend/tensorflow/nn.py:156:    if data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:157:        outputs = _transpose_spatial_outputs(outputs)
keras/src/backend/tensorflow/nn.py:171:    tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
keras/src/backend/tensorflow/nn.py:172:    if data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:173:        # Tensorflow pooling does not support `channels_first` format, so
keras/src/backend/tensorflow/nn.py:175:        inputs = _transpose_spatial_inputs(inputs)
keras/src/backend/tensorflow/nn.py:184:    if data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:185:        outputs = _transpose_spatial_outputs(outputs)
keras/src/backend/tensorflow/nn.py:189:def _convert_data_format(data_format, ndim):
keras/src/backend/tensorflow/nn.py:202:    elif data_format == "channels_first":
keras/src/backend/tensorflow/nn.py:217:            'Expected values are ["channels_first", "channels_last"]'
keras/src/backend/tensorflow/nn.py:230:        tf_data_format = _convert_data_format(data_format, len(inputs.shape))
keras/src/backend/tensorflow/nn.py:275:    tf_data_format = _convert_data_format(data_format, 4)
keras/src/backend/tensorflow/nn.py:338:    tf_data_format = _convert_data_format(data_format, 4)
keras/src/backend/tensorflow/nn.py:393:    tf_data_format = _convert_data_format(data_format, len(inputs.shape))
keras/src/backend/tensorflow/nn.py:510:            `channels_first`.
keras/src/backend/tensorflow/nn.py:593:            `channels_first`.
keras/src/layers/rnn/conv_lstm1d_test.py:63:        if backend.config.image_data_format() == "channels_first":
keras/src/layers/rnn/conv_lstm2d_test.py:75:        if backend.config.image_data_format() == "channels_first":
keras/src/layers/rnn/conv_lstm3d_test.py:93:        if backend.config.image_data_format() == "channels_first":
keras/src/layers/rnn/conv_lstm_test.py:16:        if backend.config.image_data_format() == "channels_first":
keras/src/layers/rnn/conv_lstm_test.py:43:        if backend.config.image_data_format() == "channels_first":
keras/src/layers/convolutional/conv_test.py:34:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:92:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:107:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:173:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:188:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:274:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_test.py:804:            "data_format": "channels_first",
keras/src/layers/convolutional/conv_test.py:902:            "data_format": "channels_first",
keras/src/layers/convolutional/conv_test.py:991:            "data_format": "channels_first",
keras/src/layers/convolutional/conv_transpose_test.py:29:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:87:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:102:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:176:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:191:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:284:    if data_format == "channels_first":
keras/src/layers/convolutional/conv_transpose_test.py:386:            "data_format": "channels_first",
keras/src/layers/convolutional/conv_transpose_test.py:417:            data_format == "channels_first"
keras/src/layers/convolutional/conv_transpose_test.py:420:            pytest.skip("channels_first unsupported on CPU with TF")
keras/src/layers/convolutional/depthwise_conv_test.py:27:    if data_format == "channels_first":
keras/src/layers/convolutional/depthwise_conv_test.py:84:    if data_format == "channels_first":
keras/src/layers/convolutional/depthwise_conv_test.py:98:    if data_format == "channels_first":
keras/src/layers/convolutional/depthwise_conv_test.py:164:    if data_format == "channels_first":
7b38c2389 Add conv ops to torch backend (#206)
0a5e81e2c Add pooling ops to torch backend (#204)
841b8d702 Add max and average pooling layer (#66)

~~~

#### 6. bash

~~~
cd /testbed; cat > /tmp/t.py <<'E'
import numpy as np, itertools
import tensorflow as tf
from keras import ops, layers
import keras
def t(name,f):
    try: r=f(); print("OK",name,r.shape)
    except Exception as e: print("FAIL",name,type(e).__name__,str(e)[:200].replace("\n"," "))
for n in (1,2,3):
    x=np.random.rand(2,4,*(6,)*n).astype("float32")
    C=[getattr(layers,f"Conv{n}D"),getattr(layers,f"Conv{n}DTranspose")]
    if n<3: C+=[getattr(layers,f"DepthwiseConv{n}D"),getattr(layers,f"SeparableConv{n}D")]
    for c in C:
      for g in ((1,2) if c is C[0] else (1,)):
        kw={} if "Depthwise" in c.__name__ else {"filters":4}
        if c is C[0]: kw["groups"]=g
        for jit in ("eager","graph","xla"):
            l=c(kernel_size=3,data_format="channels_first",**kw); l.build(x.shape)
            f=l if jit=="eager" else tf.function(l,jit_compile=jit=="xla")
            t(f"{c.__name__} g={g} {jit}",lambda:f(x))
E
python /tmp/t.py 2>/dev/null
~~~

**Result 6**

~~~
exit code 0, 7.5s
FAIL Conv1D g=1 eager UnimplementedError Exception encountered when calling Conv1D.call().  {{function_node __wrapped__Conv2D_device_/job:localhost/replica:0/task:0/device:CPU:0}} The Conv2D op currently only supports the NHWC tensor for
FAIL Conv1D g=1 graph UnimplementedError Graph execution error:  Detected at node conv1d_1_1/convolution defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tmp/t.py", line
OK Conv1D g=1 xla (2, 4, 4)
OK Conv1D g=2 eager (2, 4, 4)
OK Conv1D g=2 graph (2, 4, 4)
OK Conv1D g=2 xla (2, 4, 4)
FAIL Conv1DTranspose g=1 eager InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  {{function_node __wrapped__Conv2DBackpropInput_device_/job:localhost/replica:0/task:0/device:CPU:0}} Conv2DCustomBackpropInputOp only su
FAIL Conv1DTranspose g=1 graph InvalidArgumentError Graph execution error:  Detected at node conv1d_transpose_1_1/conv_transpose defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tm
OK Conv1DTranspose g=1 xla (2, 4, 8)
FAIL DepthwiseConv1D g=1 eager UnimplementedError Exception encountered when calling DepthwiseConv1D.call().  {{function_node __wrapped__DepthwiseConv2dNative_device_/job:localhost/replica:0/task:0/device:CPU:0}} Depthwise convolution on CPU is o
FAIL DepthwiseConv1D g=1 graph UnimplementedError Graph execution error:  Detected at node depthwise_conv1d_1_1/depthwise defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tmp/t.p
OK DepthwiseConv1D g=1 xla (2, 4, 4)
FAIL SeparableConv1D g=1 eager UnimplementedError Exception encountered when calling SeparableConv1D.call().  {{function_node __wrapped__DepthwiseConv2dNative_device_/job:localhost/replica:0/task:0/device:CPU:0}} Depthwise convolution on CPU is o
FAIL SeparableConv1D g=1 graph UnimplementedError Graph execution error:  Detected at node separable_conv1d_1_1/separable_conv2d/depthwise defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t
OK SeparableConv1D g=1 xla (2, 4, 4)
FAIL Conv2D g=1 eager UnimplementedError Exception encountered when calling Conv2D.call().  {{function_node __wrapped__Conv2D_device_/job:localhost/replica:0/task:0/device:CPU:0}} The Conv2D op currently only supports the NHWC tensor for
FAIL Conv2D g=1 graph UnimplementedError Graph execution error:  Detected at node conv2d_1_1/convolution defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tmp/t.py", line
OK Conv2D g=1 xla (2, 4, 4, 4)
OK Conv2D g=2 eager (2, 4, 4, 4)
OK Conv2D g=2 graph (2, 4, 4, 4)
OK Conv2D g=2 xla (2, 4, 4, 4)
FAIL Conv2DTranspose g=1 eager InvalidArgumentError Exception encountered when calling Conv2DTranspose.call().  {{function_node __wrapped__Conv2DBackpropInput_device_/job:localhost/replica:0/task:0/device:CPU:0}} Conv2DCustomBackpropInputOp only su
FAIL Conv2DTranspose g=1 graph InvalidArgumentError Graph execution error:  Detected at node conv2d_transpose_1_1/conv_transpose defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tm
OK Conv2DTranspose g=1 xla (2, 4, 8, 8)
FAIL DepthwiseConv2D g=1 eager UnimplementedError Exception encountered when calling DepthwiseConv2D.call().  {{function_node __wrapped__DepthwiseConv2dNative_device_/job:localhost/replica:0/task:0/device:CPU:0}} Depthwise convolution on CPU is o
FAIL DepthwiseConv2D g=1 graph UnimplementedError Graph execution error:  Detected at node depthwise_conv2d_1_1/depthwise defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tmp/t.p
OK DepthwiseConv2D g=1 xla (2, 4, 4, 4)
FAIL SeparableConv2D g=1 eager UnimplementedError Exception encountered when calling SeparableConv2D.call().  {{function_node __wrapped__DepthwiseConv2dNative_device_/job:localhost/replica:0/task:0/device:CPU:0}} Depthwise convolution on CPU is o
FAIL SeparableConv2D g=1 graph UnimplementedError Graph execution error:  Detected at node separable_conv2d_1_1/separable_conv2d/depthwise defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t
OK SeparableConv2D g=1 xla (2, 4, 4, 4)
FAIL Conv3D g=1 eager InvalidArgumentError Exception encountered when calling Conv3D.call().  {{function_node __wrapped__Conv3D_device_/job:localhost/replica:0/task:0/device:CPU:0}} CPU implementation of Conv3D currently only supports the
FAIL Conv3D g=1 graph InvalidArgumentError Graph execution error:  Detected at node conv3d_1_1/convolution defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tmp/t.py", line
OK Conv3D g=1 xla (2, 4, 4, 4, 4)
OK Conv3D g=2 eager (2, 4, 4, 4, 4)
OK Conv3D g=2 graph (2, 4, 4, 4, 4)
OK Conv3D g=2 xla (2, 4, 4, 4, 4)
FAIL Conv3DTranspose g=1 eager InvalidArgumentError Exception encountered when calling Conv3DTranspose.call().  {{function_node __wrapped__Conv3DBackpropInputV2_device_/job:localhost/replica:0/task:0/device:CPU:0}} Conv3DBackpropInputOpV2 only supp
FAIL Conv3DTranspose g=1 graph InvalidArgumentError Graph execution error:  Detected at node conv3d_transpose_1_1/conv_transpose defined at (most recent call last):   File "/tmp/t.py", line 19, in <module>    File "/tmp/t.py", line 6, in t    File "/tm
OK Conv3DTranspose g=1 xla (2, 4, 8, 8, 8)

~~~

**Solver note**

~~~
The Conv3D failure affects every CPU convolution op with `channels_first` unless it goes through XLA, while pooling avoids it by transposing. I'm looking at the sibling tests next so I can write the cases first.


~~~

#### 7. bash

~~~
cd /testbed; sed -n 335,450p keras/src/layers/convolutional/conv_transpose_test.py; sed -n 450,478p keras/src/layers/convolutional/conv_transpose_test.py; grep -n "Conv1DTranspose(\|def test_\|class " keras/src/layers/convolutional/conv_transpose_test.py
~~~

**Result 7**

~~~
exit code 0, 0.2s
        input_shape,
        output_shape,
    ):
        self.run_layer_test(
            layers.Conv1DTranspose,
            init_kwargs={
                "filters": filters,
                "kernel_size": kernel_size,
                "strides": strides,
                "padding": padding,
                "output_padding": output_padding,
                "data_format": data_format,
                "dilation_rate": dilation_rate,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=2,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 2,
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": 1,
            "input_shape": (2, 8, 8, 4),
            "output_shape": (2, 16, 16, 5),
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 3,
            "padding": "same",
            "output_padding": 2,
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
            "input_shape": (2, 8, 8, 4),
            "output_shape": (2, 23, 23, 6),
        },
        {
            "filters": 6,
            "kernel_size": (2, 3),
            "strides": (2, 1),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_first",
            "dilation_rate": (1, 1),
            "input_shape": (2, 4, 8, 8),
            "output_shape": (2, 6, 16, 10),
        },
        {
            "filters": 2,
            "kernel_size": (7, 7),
            "strides": (16, 16),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
            "input_shape": (1, 14, 14, 2),
            "output_shape": (1, 224, 224, 2),
        },
    )
    @pytest.mark.requires_trainable_backend
    def test_conv2d_transpose_basic(
        self,
        filters,
        kernel_size,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
        input_shape,
        output_shape,
    ):
        if (
            data_format == "channels_first"
            and backend.backend() == "tensorflow"
        ):
            pytest.skip("channels_first unsupported on CPU with TF")

        self.run_layer_test(
            layers.Conv2DTranspose,
            init_kwargs={
                "filters": filters,
                "kernel_size": kernel_size,
                "strides": strides,
                "padding": padding,
                "output_padding": output_padding,
                "data_format": data_format,
                "dilation_rate": dilation_rate,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=2,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    @parameterized.parameters(
        {
            "filters": 5,
            "kernel_size": 2,
            "strides": 2,
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": 1,
            "input_shape": (2, 8, 8, 8, 4),
            "input_shape": (2, 8, 8, 8, 4),
            "output_shape": (2, 16, 16, 16, 5),
        },
        {
            "filters": 6,
            "kernel_size": 2,
            "strides": 3,
            "padding": "same",
            "output_padding": 2,
            "data_format": "channels_last",
            "dilation_rate": (1, 1, 1),
            "input_shape": (2, 8, 8, 8, 4),
            "output_shape": (2, 23, 23, 23, 6),
        },
        {
            "filters": 6,
            "kernel_size": (2, 2, 3),
            "strides": (2, 1, 2),
            "padding": "valid",
            "output_padding": None,
            "data_format": "channels_last",
            "dilation_rate": (1, 1, 1),
            "input_shape": (2, 8, 8, 8, 4),
            "output_shape": (2, 16, 9, 17, 6),
        },
    )
    @pytest.mark.requires_trainable_backend
    def test_conv3d_transpose_basic(
        self,
289:class ConvTransposeBasicTest(testing.TestCase, parameterized.TestCase):
326:    def test_conv1d_transpose_basic(
404:    def test_conv2d_transpose_basic(
477:    def test_conv3d_transpose_basic(
508:    def test_bad_init_args(self):
515:            layers.Conv1DTranspose(filters=0, kernel_size=1)
549:class ConvTransposeCorrectnessTest(testing.TestCase, parameterized.TestCase):
579:    def test_conv1d_transpose(
589:        layer = layers.Conv1DTranspose(
659:    def test_conv2d_transpose(
730:    def test_conv3d_transpose(
778:    def test_conv1d_transpose_consistency(
815:        kc_layer = layers.Conv1DTranspose(
869:    def test_shape_inference_static_unknown_shape(

~~~

#### 8. bash

~~~
cd /testbed; sed -n 215,460p keras/src/layers/convolutional/depthwise_conv_test.py
~~~

**Result 8**

~~~
exit code 0, 0.1s
            layers.DepthwiseConv1D,
            init_kwargs={
                "depth_multiplier": depth_multiplier,
                "kernel_size": kernel_size,
                "strides": strides,
                "padding": padding,
                "data_format": data_format,
                "dilation_rate": dilation_rate,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=2,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "input_shape": (3, 5, 5, 4),
            "output_shape": (3, 4, 4, 20),
        },
        {
            "depth_multiplier": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 2),
            "input_shape": (3, 4, 4, 4),
            "output_shape": (3, 4, 4, 24),
        },
        {
            "depth_multiplier": 6,
            "kernel_size": (2, 2),
            "strides": (2, 2),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
            "input_shape": (3, 5, 5, 4),
            "output_shape": (3, 2, 2, 24),
        },
    )
    @pytest.mark.requires_trainable_backend
    def test_depthwise_conv2d_basic(
        self,
        depth_multiplier,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
        input_shape,
        output_shape,
    ):
        self.run_layer_test(
            layers.DepthwiseConv2D,
            init_kwargs={
                "depth_multiplier": depth_multiplier,
                "kernel_size": kernel_size,
                "strides": strides,
                "padding": padding,
                "data_format": data_format,
                "dilation_rate": dilation_rate,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=2,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    def test_bad_init_args(self):
        # `depth_multiplier` is not positive.
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value for argument `depth_multiplier`. "
            "Expected a strictly positive value. Received "
            "depth_multiplier=0.",
        ):
            layers.DepthwiseConv1D(depth_multiplier=0, kernel_size=1)

        # `kernel_size` has 0.
        with self.assertRaisesRegex(
            ValueError,
            r"The `kernel_size` argument must be a tuple of 2 "
            r"integers. Received kernel_size=\(1, 0\), including values "
            r"\{0\} that do not satisfy `value > 0`",
        ):
            layers.DepthwiseConv2D(depth_multiplier=2, kernel_size=(1, 0))

        # `strides` has 0.
        with self.assertRaisesRegex(
            ValueError,
            r"The `strides` argument must be a tuple of \d+ "
            r"integers. Received strides=\(1, 0\), including values \{0\} "
            r"that do not satisfy `value > 0`",
        ):
            layers.DepthwiseConv2D(
                depth_multiplier=2, kernel_size=(2, 2), strides=(1, 0)
            )

        # `dilation_rate > 1` while `strides > 1`.
        with self.assertRaisesRegex(
            ValueError,
            r"`strides > 1` not supported in conjunction with "
            r"`dilation_rate > 1`. Received: strides=\(2, 2\) and "
            r"dilation_rate=\(2, 1\)",
        ):
            layers.DepthwiseConv2D(
                depth_multiplier=2,
                kernel_size=(2, 2),
                strides=2,
                dilation_rate=(2, 1),
            )


class DepthwiseConvCorrectnessTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "depth_multiplier": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2,),
        },
        {
            "depth_multiplier": 6,
            "kernel_size": (2,),
            "strides": (2,),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
    )
    def test_depthwise_conv1d(
        self,
        depth_multiplier,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.DepthwiseConv1D(
            depth_multiplier=depth_multiplier,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(depth_multiplier * 4,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_depthwise_conv1d(
            inputs,
            kernel_weights,
            bias_weights,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "depth_multiplier": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 2),
        },
        {
            "depth_multiplier": 6,
            "kernel_size": (2, 2),
            "strides": (2, 2),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
        },
    )
    def test_depthwise_conv2d(
        self,
        depth_multiplier,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.DepthwiseConv2D(
            depth_multiplier=depth_multiplier,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 8, 4])
        layer.build(input_shape=inputs.shape)

        kernel_shape = layer.kernel.shape
        kernel_weights = np.random.normal(size=kernel_shape)
        bias_weights = np.random.normal(size=(depth_multiplier * 4,))
        layer.kernel.assign(kernel_weights)
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected = np_depthwise_conv2d(
            inputs,

~~~

#### 9. bash

~~~
cd /testbed; sed -n 1,30p keras/src/layers/convolutional/separable_conv_test.py; sed -n 150,400p keras/src/layers/convolutional/separable_conv_test.py
~~~

**Result 9**

~~~
exit code 0, 0.2s
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import layers
from keras.src import testing
from keras.src.layers.convolutional.conv_test import np_conv1d
from keras.src.layers.convolutional.conv_test import np_conv2d
from keras.src.layers.convolutional.depthwise_conv_test import (
    np_depthwise_conv1d,
)
from keras.src.layers.convolutional.depthwise_conv_test import (
    np_depthwise_conv2d,
)


class SeparableConvBasicTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
            "input_shape": (3, 5, 4),
            "output_shape": (3, 4, 5),
        },
        {
        )

    def test_bad_init_args(self):
        # `depth_multiplier` is not positive.
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value for argument `depth_multiplier`. "
            "Expected a strictly positive value. Received "
            "depth_multiplier=0.",
        ):
            layers.SeparableConv1D(depth_multiplier=0, filters=1, kernel_size=1)

        # `filters` is not positive.
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value for argument `filters`. Expected a "
            "strictly positive value. Received filters=0.",
        ):
            layers.SeparableConv1D(depth_multiplier=1, filters=0, kernel_size=1)

        # `kernel_size` has 0.
        with self.assertRaisesRegex(
            ValueError,
            r"The `kernel_size` argument must be a tuple of "
            r"\d+ integers. Received kernel_size=\(1, 0\), including values"
            r" \{0\} that do not satisfy `value > 0`",
        ):
            layers.SeparableConv2D(
                depth_multiplier=2, filters=2, kernel_size=(1, 0)
            )

        # `strides` has 0.
        with self.assertRaisesRegex(
            ValueError,
            r"The `strides` argument must be a tuple of \d+ "
            r"integers. Received strides=\(1, 0\), including values \{0\} "
            r"that do not satisfy `value > 0`",
        ):
            layers.SeparableConv2D(
                depth_multiplier=2,
                filters=2,
                kernel_size=(2, 2),
                strides=(1, 0),
            )

        # `dilation_rate > 1` while `strides > 1`.
        with self.assertRaisesRegex(
            ValueError,
            r"`strides > 1` not supported in conjunction with "
            r"`dilation_rate > 1`. Received: strides=\(2, 2\) and "
            r"dilation_rate=\(2, 1\)",
        ):
            layers.SeparableConv2D(
                depth_multiplier=2,
                filters=2,
                kernel_size=(2, 2),
                strides=2,
                dilation_rate=(2, 1),
            )


class SeparableConvCorrectnessTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "depth_multiplier": 6,
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2,),
        },
        {
            "depth_multiplier": 6,
            "filters": 6,
            "kernel_size": (2,),
            "strides": (2,),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
    )
    def test_separable_conv1d(
        self,
        depth_multiplier,
        filters,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.SeparableConv1D(
            depth_multiplier=depth_multiplier,
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 4])
        layer.build(input_shape=inputs.shape)

        depthwise_kernel_shape = layer.depthwise_kernel.shape
        depthwise_kernel_weights = np.random.normal(size=depthwise_kernel_shape)
        layer.depthwise_kernel.assign(depthwise_kernel_weights)

        pointwise_kernel_shape = layer.pointwise_kernel.shape
        pointwise_kernel_weights = np.random.normal(size=pointwise_kernel_shape)
        layer.pointwise_kernel.assign(pointwise_kernel_weights)

        bias_weights = np.random.normal(size=(filters,))
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected_depthwise = np_depthwise_conv1d(
            inputs,
            depthwise_kernel_weights,
            np.zeros(4 * depth_multiplier),
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )
        expected = np_conv1d(
            expected_depthwise,
            pointwise_kernel_weights,
            bias_weights,
            strides=1,
            padding=padding,
            data_format=data_format,
            dilation_rate=1,
            groups=1,
        )

        self.assertAllClose(outputs.shape, expected.shape)
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

    @parameterized.parameters(
        {
            "depth_multiplier": 5,
            "filters": 5,
            "kernel_size": 2,
            "strides": 1,
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": 1,
        },
        {
            "depth_multiplier": 6,
            "filters": 6,
            "kernel_size": 2,
            "strides": 1,
            "padding": "same",
            "data_format": "channels_last",
            "dilation_rate": (2, 2),
        },
        {
            "depth_multiplier": 6,
            "filters": 6,
            "kernel_size": (2, 2),
            "strides": (2, 2),
            "padding": "valid",
            "data_format": "channels_last",
            "dilation_rate": (1, 1),
        },
    )
    def test_separable_conv2d(
        self,
        depth_multiplier,
        filters,
        kernel_size,
        strides,
        padding,
        data_format,
        dilation_rate,
    ):
        layer = layers.SeparableConv2D(
            depth_multiplier=depth_multiplier,
            filters=filters,
            kernel_size=kernel_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )

        inputs = np.random.normal(size=[2, 8, 8, 4])
        layer.build(input_shape=inputs.shape)

        depthwise_kernel_shape = layer.depthwise_kernel.shape
        depthwise_kernel_weights = np.random.normal(size=depthwise_kernel_shape)
        layer.depthwise_kernel.assign(depthwise_kernel_weights)

        pointwise_kernel_shape = layer.pointwise_kernel.shape
        pointwise_kernel_weights = np.random.normal(size=pointwise_kernel_shape)
        layer.pointwise_kernel.assign(pointwise_kernel_weights)

        bias_weights = np.random.normal(size=(filters,))
        layer.bias.assign(bias_weights)

        outputs = layer(inputs)
        expected_depthwise = np_depthwise_conv2d(
            inputs,
            depthwise_kernel_weights,
            np.zeros(4 * depth_multiplier),
            strides=strides,
            padding=padding,
            data_format=data_format,
            dilation_rate=dilation_rate,
        )
        expected = np_conv2d(
            expected_depthwise,
            pointwise_kernel_weights,
            bias_weights,
            strides=1,
            padding=padding,
            data_format=data_format,
            dilation_rate=1,
            groups=1,
        )

        self.assertAllClose(outputs.shape, expected.shape)
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

~~~

#### 10. bash

~~~
cd /testbed; sed -n 1356,1640p keras/src/ops/nn_test.py; grep -rn "channels_first\|image_data_format\|on CPU" conftest.py keras/src/testing/*.py; grep -rn "unsupported on CPU\|on CPU with TF\|rank must be\|rank not supported\|inputs's shape" keras/src --include=*.py
~~~

**Result 10**

~~~
exit code 0, 0.2s

    @parameterized.product(
        strides=(1, 2, 3),
        padding=("valid", "same"),
        dilation_rate=(1, 2),
    )
    def test_conv_1d(self, strides, padding, dilation_rate):
        if strides > 1 and dilation_rate > 1:
            pytest.skip("Unsupported configuration")

        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 20, 3)
        else:
            input_shape = (2, 3, 20)
        inputs_1d = np.arange(120, dtype=float).reshape(input_shape)
        kernel = np.arange(24, dtype=float).reshape([4, 3, 2])

        outputs = knn.conv(
            inputs_1d,
            kernel,
            strides=strides,
            padding=padding,
            dilation_rate=dilation_rate,
        )
        expected = np_conv1d(
            inputs_1d,
            kernel,
            bias_weights=np.zeros((2,)),
            strides=strides,
            padding=padding.lower(),
            data_format=backend.config.image_data_format(),
            dilation_rate=dilation_rate,
            groups=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(strides=(1, 2, (1, 2)), padding=("valid", "same"))
    def test_conv_2d(self, strides, padding):
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 10, 10, 3)
        else:
            input_shape = (2, 3, 10, 10)
        inputs_2d = np.arange(600, dtype=float).reshape(input_shape)
        kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])

        outputs = knn.conv(inputs_2d, kernel, strides, padding=padding)
        expected = np_conv2d(
            inputs_2d,
            kernel,
            bias_weights=np.zeros((2,)),
            strides=strides,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=1,
            groups=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(strides=(1, 2), dilation_rate=(1, (2, 1)))
    def test_conv_2d_group_2(self, strides, dilation_rate):
        if (
            backend.backend() == "tensorflow"
            and strides == 2
            and dilation_rate == (2, 1)
        ):
            # This case is not supported by the TF backend.
            return
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 10, 10, 4)
        else:
            input_shape = (2, 4, 10, 10)
        inputs_2d = np.ones(input_shape)
        kernel = np.ones([2, 2, 2, 6])
        outputs = knn.conv(
            inputs_2d,
            kernel,
            strides,
            padding="same",
            dilation_rate=dilation_rate,
        )
        expected = np_conv2d(
            inputs_2d,
            kernel,
            bias_weights=np.zeros((6,)),
            strides=strides,
            padding="same",
            data_format=backend.config.image_data_format(),
            dilation_rate=dilation_rate,
            groups=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(strides=(1, (1, 1, 1), 2), padding=("valid", "same"))
    def test_conv_3d(self, strides, padding):
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 8, 8, 8, 3)
        else:
            input_shape = (2, 3, 8, 8, 8)
        inputs_3d = np.arange(3072, dtype=float).reshape(input_shape)
        kernel = np.arange(162, dtype=float).reshape([3, 3, 3, 3, 2])

        outputs = knn.conv(inputs_3d, kernel, strides, padding=padding)
        expected = np_conv3d(
            inputs_3d,
            kernel,
            bias_weights=np.zeros((2,)),
            strides=strides,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=1,
            groups=1,
        )
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

    @parameterized.product(
        strides=(1, (1, 1), (2, 2)),
        padding=("valid", "same"),
        dilation_rate=(1, (2, 2)),
    )
    def test_depthwise_conv_2d(self, strides, padding, dilation_rate):
        if (
            backend.backend() == "tensorflow"
            and strides == (2, 2)
            and dilation_rate == (2, 2)
        ):
            # This case is not supported by the TF backend.
            return
        print(strides, padding, dilation_rate)
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 10, 10, 3)
        else:
            input_shape = (2, 3, 10, 10)
        inputs_2d = np.arange(600, dtype=float).reshape(input_shape)
        kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])

        outputs = knn.depthwise_conv(
            inputs_2d,
            kernel,
            strides,
            padding=padding,
            dilation_rate=dilation_rate,
        )
        expected = np_depthwise_conv2d(
            inputs_2d,
            kernel,
            bias_weights=np.zeros((6,)),
            strides=strides,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=dilation_rate,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(
        strides=(1, 2),
        padding=("valid", "same"),
        dilation_rate=(1, (2, 2)),
    )
    def test_separable_conv_2d(self, strides, padding, dilation_rate):
        if (
            backend.backend() == "tensorflow"
            and strides == 2
            and dilation_rate == (2, 2)
        ):
            # This case is not supported by the TF backend.
            return
        # Test 2D conv.
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 10, 10, 3)
        else:
            input_shape = (2, 3, 10, 10)
        inputs_2d = np.arange(600, dtype=float).reshape(input_shape)
        depthwise_kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])
        pointwise_kernel = np.arange(72, dtype=float).reshape([1, 1, 6, 12])

        outputs = knn.separable_conv(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            strides,
            padding=padding,
            dilation_rate=dilation_rate,
        )
        # Depthwise followed by pointwise conv
        expected_depthwise = np_depthwise_conv2d(
            inputs_2d,
            depthwise_kernel,
            np.zeros(6),
            strides=strides,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=dilation_rate,
        )
        expected = np_conv2d(
            expected_depthwise,
            pointwise_kernel,
            np.zeros(6 * 12),
            strides=1,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=dilation_rate,
            groups=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(padding=("valid", "same"))
    def test_conv_transpose_1d(self, padding):
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 4, 3)
        else:
            input_shape = (2, 3, 4)
        inputs_1d = np.arange(24, dtype=float).reshape(input_shape)
        kernel = np.arange(30, dtype=float).reshape([2, 5, 3])
        outputs = knn.conv_transpose(inputs_1d, kernel, 2, padding=padding)
        expected = np_conv1d_transpose(
            inputs_1d,
            kernel,
            bias_weights=np.zeros(5),
            strides=2,
            output_padding=None,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.product(strides=(2, (2, 2)), padding=("valid", "same"))
    def test_conv_transpose_2d(self, strides, padding):
        if backend.config.image_data_format() == "channels_last":
            input_shape = (2, 4, 4, 3)
        else:
            input_shape = (2, 3, 4, 4)
        inputs_2d = np.arange(96, dtype=float).reshape(input_shape)
        kernel = np.arange(60, dtype=float).reshape([2, 2, 5, 3])

        outputs = knn.conv_transpose(
            inputs_2d, kernel, strides, padding=padding
        )
        expected = np_conv2d_transpose(
            inputs_2d,
            kernel,
            bias_weights=np.zeros(5),
            strides=strides,
            output_padding=None,
            padding=padding,
            data_format=backend.config.image_data_format(),
            dilation_rate=1,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.named_parameters(
        [
            {"testcase_name": "dense", "sparse": False},
            {"testcase_name": "sparse", "sparse": True},
        ]
    )
    def test_one_hot(self, sparse):
        if sparse and not backend.SUPPORTS_SPARSE_TENSORS:
            pytest.skip("Backend does not support sparse tensors")
        # Test 1D one-hot.
        indices_1d = np.array([0, 1, 2, 3])
        output_1d = knn.one_hot(indices_1d, 4, sparse=sparse)
        self.assertAllClose(output_1d, np.eye(4)[indices_1d])
        self.assertSparse(output_1d, sparse)
        output_1d = knn.one_hot(indices_1d, 4, axis=0, sparse=sparse)
        self.assertAllClose(output_1d, np.eye(4)[indices_1d])
        self.assertSparse(output_1d, sparse)

        # Test 1D list one-hot.
        indices_1d = [0, 1, 2, 3]
        output_1d = knn.one_hot(indices_1d, 4, sparse=sparse)
        self.assertAllClose(output_1d, np.eye(4)[indices_1d])
        self.assertSparse(output_1d, sparse)
        output_1d = knn.one_hot(indices_1d, 4, axis=0, sparse=sparse)
        self.assertAllClose(output_1d, np.eye(4)[indices_1d])
        self.assertSparse(output_1d, sparse)

        # Test 2D one-hot.
        indices_2d = np.array([[0, 1], [2, 3]])
        output_2d = knn.one_hot(indices_2d, 4, sparse=sparse)
        self.assertAllClose(output_2d, np.eye(4)[indices_2d])
        self.assertSparse(output_2d, sparse)
        output_2d = knn.one_hot(indices_2d, 4, axis=2, sparse=sparse)
        self.assertAllClose(output_2d, np.eye(4)[indices_2d])
        self.assertSparse(output_2d, sparse)
keras/src/utils/numerical_utils.py:123:                "the rank must be 2 or less. "
keras/src/ops/image_test.py:519:            pytest.skip("channels_first unsupported on CPU with TF")
keras/src/layers/convolutional/conv_transpose_test.py:420:            pytest.skip("channels_first unsupported on CPU with TF")
keras/src/layers/preprocessing/text_vectorization.py:544:                        "the input rank must be 1 or the last shape dimension "
keras/src/backend/tensorflow/nn.py:115:            "Pooling inputs's shape must be 3, 4 or 5, corresponding to 1D, 2D "
keras/src/backend/tensorflow/nn.py:199:                f"Input rank not supported: {ndim}. "
keras/src/backend/tensorflow/nn.py:211:                f"Input rank not supported: {ndim}. "
keras/src/backend/tensorflow/nn.py:270:            "`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: "

~~~

**Assistant**

~~~
Now the tests, added before I touch the source.
~~~

#### 11. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_test.py",
 "old": "            \"groups\": 2,\n        },\n    )\n    def test_conv1d(",
 "new": "            \"groups\": 2,\n        },\n        {\n            \"filters\": 5,\n            \"kernel_size\": 2,\n            \"strides\": 1,\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n            \"groups\": 1,\n        },\n        {\n            \"filters\": 5,\n            \"kernel_size\": 2,\n            \"strides\": 1,\n            \"padding\": \"causal\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (2,),\n            \"groups\": 1,\n        },\n    )\n    def test_conv1d("
}
~~~

**Result 11**

~~~
Edited keras/src/layers/convolutional/conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_test.py",
 "old": "            \"groups\": 2,\n        },\n    )\n    def test_conv2d(",
 "new": "            \"groups\": 2,\n        },\n        {\n            \"filters\": 5,\n            \"kernel_size\": (4, 3),\n            \"strides\": (2, 1),\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n            \"groups\": 1,\n        },\n        {\n            \"filters\": 5,\n            \"kernel_size\": 2,\n            \"strides\": 1,\n            \"padding\": \"same\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (2, 3),\n            \"groups\": 1,\n        },\n    )\n    def test_conv2d("
}
~~~

**Result 12**

~~~
Edited keras/src/layers/convolutional/conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_test.py",
 "old": "            \"groups\": 2,\n        },\n    )\n    def test_conv3d(",
 "new": "            \"groups\": 2,\n        },\n        {\n            \"filters\": 5,\n            \"kernel_size\": 2,\n            \"strides\": 1,\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n            \"groups\": 1,\n        },\n        {\n            \"filters\": 6,\n            \"kernel_size\": (2, 2, 3),\n            \"strides\": (2, 1, 2),\n            \"padding\": \"same\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (1, 1, 1),\n            \"groups\": 1,\n        },\n    )\n    def test_conv3d("
}
~~~

**Result 13**

~~~
Edited keras/src/layers/convolutional/conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_transpose_test.py",
 "old": "        if (\n            data_format == \"channels_first\"\n            and backend.backend() == \"tensorflow\"\n        ):\n            pytest.skip(\"channels_first unsupported on CPU with TF\")\n\n",
 "new": ""
}
~~~

**Result 14**

~~~
Edited keras/src/layers/convolutional/conv_transpose_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_transpose_test.py",
 "old": "        },\n    )\n    def test_conv1d_transpose(",
 "new": "        },\n        {\n            \"filters\": 6,\n            \"kernel_size\": (2,),\n            \"strides\": (2,),\n            \"padding\": \"valid\",\n            \"output_padding\": None,\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n        },\n    )\n    def test_conv1d_transpose("
}
~~~

**Result 15**

~~~
Edited keras/src/layers/convolutional/conv_transpose_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_transpose_test.py",
 "old": "        },\n    )\n    def test_conv2d_transpose(",
 "new": "        },\n        {\n            \"filters\": 6,\n            \"kernel_size\": (2, 3),\n            \"strides\": (2, 1),\n            \"padding\": \"valid\",\n            \"output_padding\": None,\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (1, 1),\n        },\n    )\n    def test_conv2d_transpose("
}
~~~

**Result 16**

~~~
Edited keras/src/layers/convolutional/conv_transpose_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_transpose_test.py",
 "old": "        },\n    )\n    def test_conv3d_transpose(",
 "new": "        },\n        {\n            \"filters\": 6,\n            \"kernel_size\": (2, 2, 3),\n            \"strides\": (2, 1, 2),\n            \"padding\": \"valid\",\n            \"output_padding\": None,\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (1, 1, 1),\n        },\n    )\n    def test_conv3d_transpose("
}
~~~

**Result 17**

~~~
Edited keras/src/layers/convolutional/conv_transpose_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "keras/src/layers/convolutional/depthwise_conv_test.py",
 "old": "        },\n    )\n    def test_depthwise_conv1d(",
 "new": "        },\n        {\n            \"depth_multiplier\": 6,\n            \"kernel_size\": (2,),\n            \"strides\": (2,),\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n        },\n    )\n    def test_depthwise_conv1d("
}
~~~

**Result 18**

~~~
Edited keras/src/layers/convolutional/depthwise_conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "keras/src/layers/convolutional/depthwise_conv_test.py",
 "old": "        },\n    )\n    def test_depthwise_conv2d(",
 "new": "        },\n        {\n            \"depth_multiplier\": 6,\n            \"kernel_size\": (2, 2),\n            \"strides\": (2, 2),\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (1, 1),\n        },\n    )\n    def test_depthwise_conv2d("
}
~~~

**Result 19**

~~~
Edited keras/src/layers/convolutional/depthwise_conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "keras/src/layers/convolutional/depthwise_conv_test.py",
 "old": "        bias_weights = np.random.normal(size=(depth_multiplier * 4,))",
 "new": "        bias_weights = np.random.normal(size=layer.bias.shape)",
 "replace_all": true
}
~~~

**Result 20**

~~~
Edited keras/src/layers/convolutional/depthwise_conv_test.py (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "keras/src/layers/convolutional/separable_conv_test.py",
 "old": "        },\n    )\n    def test_separable_conv1d(",
 "new": "        },\n        {\n            \"depth_multiplier\": 6,\n            \"filters\": 6,\n            \"kernel_size\": (2,),\n            \"strides\": (2,),\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": 1,\n        },\n    )\n    def test_separable_conv1d("
}
~~~

**Result 21**

~~~
Edited keras/src/layers/convolutional/separable_conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "keras/src/layers/convolutional/separable_conv_test.py",
 "old": "        },\n    )\n    def test_separable_conv2d(",
 "new": "        },\n        {\n            \"depth_multiplier\": 6,\n            \"filters\": 6,\n            \"kernel_size\": (2, 2),\n            \"strides\": (2, 2),\n            \"padding\": \"valid\",\n            \"data_format\": \"channels_first\",\n            \"dilation_rate\": (1, 1),\n        },\n    )\n    def test_separable_conv2d("
}
~~~

**Result 22**

~~~
Edited keras/src/layers/convolutional/separable_conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "keras/src/layers/convolutional/separable_conv_test.py",
 "old": "            np.zeros(4 * depth_multiplier),",
 "new": "            np.zeros(pointwise_kernel_shape[-2]),",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited keras/src/layers/convolutional/separable_conv_test.py (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; sed -n 495,575p keras/src/ops/image_test.py; python -m pytest -q keras/src/layers/convolutional 2>&1 | tail -30; git stash list; KERAS_BACKEND=jax python -m pytest -q keras/src/layers/convolutional 2>&1 | tail -8",
 "timeout_s": 900
}
~~~

**Result 24**

~~~
exit code 0, 50.1s
        self.assertAllClose(ref_out, out, atol=1e-3, rtol=1e-3)

    @parameterized.parameters(
        [
            ((5, 5), None, 1, "valid", "channels_last"),
            ((3, 3), (2, 2), 1, "valid", "channels_last"),
            ((5, 5), None, 1, "valid", "channels_first"),
            ((3, 3), (2, 2), 1, "valid", "channels_first"),
            ((5, 5), None, 1, "same", "channels_last"),
            ((3, 3), (2, 2), 1, "same", "channels_last"),
            ((5, 5), None, 1, "same", "channels_first"),
            ((3, 3), (2, 2), 1, "same", "channels_first"),
            ((5, 5), (1, 1), 3, "same", "channels_first"),
            ((5, 5), (2, 2), 3, "same", "channels_first"),
            ((5, 5), (2, 2), 3, "same", "channels_last"),
        ]
    )
    def test_extract_patches(
        self, size, strides, dilation_rate, padding, data_format
    ):
        if (
            data_format == "channels_first"
            and backend.backend() == "tensorflow"
        ):
            pytest.skip("channels_first unsupported on CPU with TF")

        if (
            isinstance(strides, tuple)
            and backend.backend() == "tensorflow"
            and dilation_rate > 1
        ):
            pytest.skip("dilation_rate>1 with strides>1 not supported with TF")
        if data_format == "channels_first":
            image = np.random.uniform(size=(1, 3, 20, 20))
        else:
            image = np.random.uniform(size=(1, 20, 20, 3))
        patch_h, patch_w = size[0], size[1]
        if strides is None:
            strides_h, strides_w = patch_h, patch_w
        else:
            strides_h, strides_w = strides[0], strides[1]

        patches_out = kimage.extract_patches(
            backend.convert_to_tensor(image, dtype="float32"),
            size=size,
            strides=strides,
            dilation_rate=dilation_rate,
            padding=padding,
            data_format=data_format,
        )
        if data_format == "channels_first":
            patches_out = backend.numpy.transpose(
                patches_out, axes=[0, 2, 3, 1]
            )
        if data_format == "channels_first":
            image = np.transpose(image, [0, 2, 3, 1])
        patches_ref = tf.image.extract_patches(
            image,
            sizes=(1, patch_h, patch_w, 1),
            strides=(1, strides_h, strides_w, 1),
            rates=(1, dilation_rate, dilation_rate, 1),
            padding=padding.upper(),
        )
        self.assertEqual(tuple(patches_out.shape), tuple(patches_ref.shape))
        self.assertAllClose(
            patches_ref.numpy(), backend.convert_to_numpy(patches_out), atol=0.3
        )

    @parameterized.product(
        # (input_shape, coordinates_shape)
        shape=[((5,), (7,)), ((3, 4, 5), (2, 3, 4))],
        # TODO: scipy.ndimage.map_coordinates does not support float16
        # TODO: torch cpu does not support round & floor for float16
        dtype=["uint8", "int32", "float32"],
        order=[0, 1],
        fill_mode=["constant", "nearest", "wrap", "mirror", "reflect"],
    )
    def test_map_coordinates(self, shape, dtype, order, fill_mode):
        input_shape, coordinates_shape = shape
        input = np.arange(math.prod(input_shape), dtype=dtype).reshape(
            input_shape
keras/src/backend/tensorflow/nn.py:372: in separable_conv
    return tf.nn.separable_conv2d(
/usr/local/lib/python3.9/site-packages/tensorflow/python/util/traceback_utils.py:153: in error_handler
    raise e.with_traceback(filtered_tb) from None
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

e = _NotOkStatusException(), name = 'depthwise'

    def raise_from_not_ok_status(e, name) -> NoReturn:
      e.message += (" name: " + str(name if name is not None else ""))
>     raise core._status_to_exception(e) from None  # pylint: disable=protected-access
E     tensorflow.python.framework.errors_impl.UnimplementedError: {{function_node __wrapped__DepthwiseConv2dNative_device_/job:localhost/replica:0/task:0/device:CPU:0}} Depthwise convolution on CPU is only supported for NHWC format [Op:DepthwiseConv2dNative] name: depthwise

/usr/local/lib/python3.9/site-packages/tensorflow/python/framework/ops.py:6027: UnimplementedError
=========================== short test summary info ============================
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv1d5
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv1d6
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv2d6
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv2d7
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d5
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d6
FAILED keras/src/layers/convolutional/conv_transpose_test.py::ConvTransposeBasicTest::test_conv2d_transpose_basic2
FAILED keras/src/layers/convolutional/conv_transpose_test.py::ConvTransposeCorrectnessTest::test_conv1d_transpose3
FAILED keras/src/layers/convolutional/conv_transpose_test.py::ConvTransposeCorrectnessTest::test_conv2d_transpose4
FAILED keras/src/layers/convolutional/conv_transpose_test.py::ConvTransposeCorrectnessTest::test_conv3d_transpose3
FAILED keras/src/layers/convolutional/depthwise_conv_test.py::DepthwiseConvCorrectnessTest::test_depthwise_conv1d3
FAILED keras/src/layers/convolutional/depthwise_conv_test.py::DepthwiseConvCorrectnessTest::test_depthwise_conv2d3
FAILED keras/src/layers/convolutional/separable_conv_test.py::SeparableConvCorrectnessTest::test_separable_conv1d3
FAILED keras/src/layers/convolutional/separable_conv_test.py::SeparableConvCorrectnessTest::test_separable_conv2d3
================= 14 failed, 322 passed, 80 skipped in 16.64s ==================
                            axis=-1,
                        )
E                       ValueError: operands could not be broadcast together with shapes (2,2,2,6) (2,2,3,6) (2,2,2,6)

keras/src/layers/convolutional/conv_transpose_test.py:264: ValueError
=========================== short test summary info ============================
FAILED keras/src/layers/convolutional/conv_transpose_test.py::ConvTransposeCorrectnessTest::test_conv3d_transpose3
================== 1 failed, 335 passed, 80 skipped in 25.22s ==================

~~~

**Assistant**

~~~
The 14 new cases fail on TensorFlow with the issue's error. On JAX all but one pass; that one breaks inside the NumPy reference helper, which I'll look at. Now the fix.
~~~

#### 25. bash

~~~
cd /testbed; sed -n 178,287p keras/src/layers/convolutional/conv_transpose_test.py; grep -n "def compute_conv_transpose_output_shape" -A60 keras/src/backend/common/backend_utils.py; grep -n "def extract_patches" -A5 keras/src/ops/image.py; grep -n "def _extract_patches" -A55 keras/src/ops/image.py
~~~

**Result 25**

~~~
exit code 0, 0.2s
    return output


def np_conv3d_transpose(
    x,
    kernel_weights,
    bias_weights,
    strides,
    padding,
    output_padding,
    data_format,
    dilation_rate,
):
    if data_format == "channels_first":
        x = x.transpose((0, 2, 3, 4, 1))
    if isinstance(strides, (tuple, list)):
        h_stride, w_stride, d_stride = strides
    else:
        h_stride = strides
        w_stride = strides
        d_stride = strides
    if isinstance(dilation_rate, (tuple, list)):
        h_dilation, w_dilation, d_dilation = dilation_rate
    else:
        h_dilation = dilation_rate
        w_dilation = dilation_rate
        d_dilation = dilation_rate

    h_kernel, w_kernel, d_kernel, ch_out, ch_in = kernel_weights.shape
    n_batch, h_x, w_x, d_x, _ = x.shape
    # Get output shape and padding
    _, h_out, w_out, d_out, _ = compute_conv_transpose_output_shape(
        x.shape,
        kernel_weights.shape,
        ch_out,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    )
    jax_padding = compute_conv_transpose_padding_args_for_jax(
        input_shape=x.shape,
        kernel_shape=kernel_weights.shape,
        strides=strides,
        padding=padding,
        output_padding=output_padding,
        dilation_rate=dilation_rate,
    )
    h_pad_side1 = h_kernel - 1 - jax_padding[0][0]
    w_pad_side1 = w_kernel - 1 - jax_padding[1][0]
    d_pad_side1 = d_kernel - 1 - jax_padding[2][0]

    if h_dilation > 1 or w_dilation > 1 or d_dilation > 1:
        # Increase kernel size
        new_h_kernel = h_kernel + (h_dilation - 1) * (h_kernel - 1)
        new_w_kernel = w_kernel + (w_dilation - 1) * (w_kernel - 1)
        new_d_kernel = d_kernel + (d_dilation - 1) * (d_kernel - 1)
        new_kenel_size_tuple = (new_h_kernel, new_w_kernel, new_d_kernel)
        new_kernel_weights = np.zeros(
            (*new_kenel_size_tuple, ch_out, ch_in),
            dtype=kernel_weights.dtype,
        )
        new_kernel_weights[::h_dilation, ::w_dilation, ::d_dilation] = (
            kernel_weights
        )
        kernel_weights = new_kernel_weights
        h_kernel, w_kernel, d_kernel = kernel_weights.shape[:3]

    # Compute output
    output = np.zeros(
        [
            n_batch,
            h_out + h_kernel,
            w_out + w_kernel,
            d_out + d_kernel,
            ch_out,
        ]
    )
    for nb in range(n_batch):
        for h_x_idx in range(h_x):
            h_out_idx = h_x_idx * h_stride  # Index in output
            for w_x_idx in range(w_x):
                w_out_idx = w_x_idx * w_stride
                for d_x_idx in range(d_x):
                    d_out_idx = d_x_idx * d_stride
                    output[
                        nb,
                        h_out_idx : h_out_idx + h_kernel,
                        w_out_idx : w_out_idx + w_kernel,
                        d_out_idx : d_out_idx + d_kernel,
                        :,
                    ] += np.sum(
                        kernel_weights[:, :, :, :, :]
                        * x[nb, h_x_idx, w_x_idx, d_x_idx, :],
                        axis=-1,
                    )
    output = output + bias_weights

    # Cut padding results from output
    output = output[
        :,
        h_pad_side1 : h_out + h_pad_side1,
        w_pad_side1 : w_out + w_pad_side1,
        d_pad_side1 : d_out + d_pad_side1,
    ]
    if data_format == "channels_first":
        output = output.transpose((0, 4, 1, 2, 3))
    return output

215:def compute_conv_transpose_output_shape(
216-    input_shape,
217-    kernel_size,
218-    filters,
219-    strides,
220-    padding,
221-    output_padding=None,
222-    data_format="channels_last",
223-    dilation_rate=1,
224-):
225-    num_spatial_dims = len(input_shape) - 2
226-    kernel_spatial_shape = kernel_size
227-
228-    if isinstance(output_padding, int):
229-        output_padding = (output_padding,) * len(kernel_spatial_shape)
230-    if isinstance(strides, int):
231-        strides = (strides,) * num_spatial_dims
232-    if isinstance(dilation_rate, int):
233-        dilation_rate = (dilation_rate,) * num_spatial_dims
234-
235-    if data_format == "channels_last":
236-        input_spatial_shape = input_shape[1:-1]
237-    else:
238-        input_spatial_shape = input_shape[2:]
239-
240-    output_shape = []
241-    for i in range(num_spatial_dims):
242-        current_output_padding = (
243-            None if output_padding is None else output_padding[i]
244-        )
245-
246-        shape_i = _get_output_shape_given_tf_padding(
247-            input_size=input_spatial_shape[i],
248-            kernel_size=kernel_spatial_shape[i],
249-            strides=strides[i],
250-            padding=padding,
251-            output_padding=current_output_padding,
252-            dilation_rate=dilation_rate[i],
253-        )
254-        output_shape.append(shape_i)
255-
256-    if data_format == "channels_last":
257-        output_shape = [input_shape[0]] + output_shape + [filters]
258-    else:
259-        output_shape = [input_shape[0], filters] + output_shape
260-    return output_shape
261-
262-
263-def canonicalize_axis(axis, num_dims):
264-    """Canonicalize an axis in [-num_dims, num_dims) to [0, num_dims)."""
265-    axis = operator.index(axis)
266-    if not -num_dims <= axis < num_dims:
267-        raise ValueError(
268-            f"axis {axis} is out of bounds for an array with dimension "
269-            f"{num_dims}."
270-        )
271-    if axis < 0:
272-        axis = axis + num_dims
273-    return axis
274-
275-
468:def extract_patches(
469-    image,
470-    size,
471-    strides=None,
472-    dilation_rate=1,
473-    padding="valid",
527:def _extract_patches(
528-    image,
529-    size,
530-    strides=None,
531-    dilation_rate=1,
532-    padding="valid",
533-    data_format="channels_last",
534-):
535-    if isinstance(size, int):
536-        patch_h = patch_w = size
537-    elif len(size) == 2:
538-        patch_h, patch_w = size[0], size[1]
539-    else:
540-        raise TypeError(
541-            "Invalid `size` argument. Expected an "
542-            f"int or a tuple of length 2. Received: size={size}"
543-        )
544-    if data_format == "channels_last":
545-        channels_in = image.shape[-1]
546-    elif data_format == "channels_first":
547-        channels_in = image.shape[-3]
548-    if not strides:
549-        strides = size
550-    out_dim = patch_h * patch_w * channels_in
551-    kernel = backend.numpy.eye(out_dim, dtype=image.dtype)
552-    kernel = backend.numpy.reshape(
553-        kernel, (patch_h, patch_w, channels_in, out_dim)
554-    )
555-    _unbatched = False
556-    if len(image.shape) == 3:
557-        _unbatched = True
558-        image = backend.numpy.expand_dims(image, axis=0)
559-    patches = backend.nn.conv(
560-        inputs=image,
561-        kernel=kernel,
562-        strides=strides,
563-        padding=padding,
564-        data_format=data_format,
565-        dilation_rate=dilation_rate,
566-    )
567-    if _unbatched:
568-        patches = backend.numpy.squeeze(patches, axis=0)
569-    return patches
570-
571-
572-class MapCoordinates(Operation):
573-    def __init__(self, order=1, fill_mode="constant", fill_value=0):
574-        super().__init__()
575-        self.order = order
576-        self.fill_mode = fill_mode
577-        self.fill_value = fill_value
578-
579-    def call(self, image, coordinates):
580-        return backend.image.map_coordinates(
581-            image,
582-            coordinates,

~~~

#### 26. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    num_spatial_dims = len(inputs.shape) - 2\n    # Tensorflow pooling does not support `channels_first` format, so\n    # we need to transpose to `channels_last` format.\n    if",
 "new": "    num_spatial_dims = len(inputs.shape) - 2\n    # Tensorflow pooling and convolutions do not support `channels_first`\n    # format on all devices (CPU in particular), so we need to transpose to\n    # `channels_last` format.\n    if"
}
~~~

**Result 26**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "            \"Pooling inputs's shape must be 3, 4 or 5, corresponding to 1D, 2D \"\n            f\"and 3D inputs. But received shape: {inputs.shape}.\"",
 "new": "            \"The rank of the inputs must be 3, 4 or 5, corresponding to 1D, 2D \"\n            f\"and 3D inputs. But received shape: {inputs.shape}.\""
}
~~~

**Result 27**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    def _conv():\n        tf_data_format = _convert_data_format(data_format, len(inputs.shape))\n        return tf.nn.convolution(",
 "new": "    data_format = backend.standardize_data_format(data_format)\n    if data_format == \"channels_first\":\n        # Tensorflow convolutions do not support `channels_first` format on\n        # CPU, so we need to transpose to `channels_last` format.\n        outputs = conv(\n            _transpose_spatial_inputs(inputs),\n            kernel,\n            strides=strides,\n            padding=padding,\n            data_format=\"channels_last\",\n            dilation_rate=dilation_rate,\n        )\n        return _transpose_spatial_outputs(outputs)\n\n    tf_data_format = _convert_data_format(data_format, len(inputs.shape))\n\n    def _conv():\n        return tf.nn.convolution("
}
~~~

**Result 28**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    data_format = backend.standardize_data_format(data_format)\n    if data_format == \"channels_last\":\n        channels = inputs.shape[-1]\n    else:\n        channels = inputs.shape[1]\n    if channels != kernel.shape[-2]:",
 "new": "    if inputs.shape[-1] != kernel.shape[-2]:"
}
~~~

**Result 29**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "            \"`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: \"\n            \"{inputs.ndim}.\"\n        )\n    # Because",
 "new": "            \"`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: \"\n            f\"{len(inputs.shape)}.\"\n        )\n    if data_format == \"channels_first\":\n        # Tensorflow convolutions do not support `channels_first` format on\n        # CPU, so we need to transpose to `channels_last` format.\n        outputs = depthwise_conv(\n            _transpose_spatial_inputs(inputs),\n            kernel,\n            strides=strides,\n            padding=padding,\n            data_format=\"channels_last\",\n            dilation_rate=dilation_rate,\n        )\n        return _transpose_spatial_outputs(outputs)\n\n    # Because"
}
~~~

**Result 30**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "            f\"num_spatial_dims={num_spatial_dims}.\"\n        )\n    # Because",
 "new": "            f\"num_spatial_dims={num_spatial_dims}.\"\n        )\n    if data_format == \"channels_first\":\n        # Tensorflow convolutions do not support `channels_first` format on\n        # CPU, so we need to transpose to `channels_last` format.\n        outputs = separable_conv(\n            _transpose_spatial_inputs(inputs),\n            depthwise_kernel,\n            pointwise_kernel,\n            strides=strides,\n            padding=padding,\n            data_format=\"channels_last\",\n            dilation_rate=dilation_rate,\n        )\n        return _transpose_spatial_outputs(outputs)\n\n    # Because"
}
~~~

**Result 31**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "        if data_format == \"channels_last\":\n            strides = (1,) + strides * 2 + (1,)\n            spatial_start_dim = 1\n        else:\n            strides = (1, 1) + strides * 2\n            spatial_start_dim = 2\n        inputs = tf.expand_dims(inputs, spatial_start_dim)",
 "new": "        strides = (1,) + strides * 2 + (1,)\n        spatial_start_dim = 1\n        inputs = tf.expand_dims(inputs, spatial_start_dim)",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited keras/src/backend/tensorflow/nn.py (2 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    if data_format == \"channels_last\":\n        strides = (1,) + strides + (1,)\n        spatial_start_dim = 1\n    else:\n        strides = (1, 1) + strides\n        spatial_start_dim = 2\n    return",
 "new": "    strides = (1,) + strides + (1,)\n    return"
}
~~~

**Result 33**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    if data_format == \"channels_last\":\n        strides = (1,) + strides + (1,)\n    else:\n        strides = (1, 1) + strides\n    return",
 "new": "    strides = (1,) + strides + (1,)\n    return"
}
~~~

**Result 34**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "    data_format = backend.standardize_data_format(data_format)\n    tf_data_format = _convert_data_format(data_format, len(inputs.shape))\n    kernel_size = kernel.shape[:-2]",
 "new": "    data_format = backend.standardize_data_format(data_format)\n    if data_format == \"channels_first\":\n        # Tensorflow convolutions do not support `channels_first` format on\n        # CPU, so we need to transpose to `channels_last` format.\n        outputs = conv_transpose(\n            _transpose_spatial_inputs(inputs),\n            kernel,\n            strides=strides,\n            padding=padding,\n            output_padding=output_padding,\n            data_format=\"channels_last\",\n            dilation_rate=dilation_rate,\n        )\n        return _transpose_spatial_outputs(outputs)\n\n    tf_data_format = _convert_data_format(data_format, len(inputs.shape))\n    kernel_size = kernel.shape[:-2]"
}
~~~

**Result 35**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "keras/src/ops/image_test.py",
 "old": "        if (\n            data_format == \"channels_first\"\n            and backend.backend() == \"tensorflow\"\n        ):\n            pytest.skip(\"channels_first unsupported on CPU with TF\")\n\n        if (\n            isinstance(strides, tuple)",
 "new": "        if (\n            isinstance(strides, tuple)"
}
~~~

**Result 36**

~~~
Edited keras/src/ops/image_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Solver note**

~~~
The JAX failure comes from a bug in the test helper `np_conv3d_transpose`, which transposes `x` and still passes `channels_first` to the shape computation. I'm fixing the helper, then running the suites with `channels_first` as the global default.


~~~

#### 37. bash

~~~
cd /testbed; grep -n "compute_conv_transpose_output_shape(" -B2 -A10 keras/src/layers/convolutional/conv_transpose_test.py; git diff keras/src/backend
~~~

**Result 37**

~~~
exit code 0, 0.2s
41-    n_batch, h_x, _ = x.shape
42-    # Get output shape and padding
43:    _, h_out, _ = compute_conv_transpose_output_shape(
44-        x.shape,
45-        kernel_weights.shape,
46-        ch_out,
47-        strides,
48-        padding,
49-        output_padding,
50-        "channels_last",
51-        dilation_rate,
52-    )
53-    jax_padding = compute_conv_transpose_padding_args_for_jax(
--
116-    n_batch, h_x, w_x, _ = x.shape
117-    # Get output shape and padding
118:    _, h_out, w_out, _ = compute_conv_transpose_output_shape(
119-        x.shape,
120-        kernel_weights.shape,
121-        ch_out,
122-        strides,
123-        padding,
124-        output_padding,
125-        "channels_last",
126-        dilation_rate,
127-    )
128-    jax_padding = compute_conv_transpose_padding_args_for_jax(
--
207-    n_batch, h_x, w_x, d_x, _ = x.shape
208-    # Get output shape and padding
209:    _, h_out, w_out, d_out, _ = compute_conv_transpose_output_shape(
210-        x.shape,
211-        kernel_weights.shape,
212-        ch_out,
213-        strides,
214-        padding,
215-        output_padding,
216-        data_format,
217-        dilation_rate,
218-    )
219-    jax_padding = compute_conv_transpose_padding_args_for_jax(
diff --git a/keras/src/backend/tensorflow/nn.py b/keras/src/backend/tensorflow/nn.py
index cb6bff3b4..ebe2c63ac 100644
--- a/keras/src/backend/tensorflow/nn.py
+++ b/keras/src/backend/tensorflow/nn.py
@@ -102,8 +102,9 @@ def log_softmax(x, axis=-1):

 def _transpose_spatial_inputs(inputs):
     num_spatial_dims = len(inputs.shape) - 2
-    # Tensorflow pooling does not support `channels_first` format, so
-    # we need to transpose to `channels_last` format.
+    # Tensorflow pooling and convolutions do not support `channels_first`
+    # format on all devices (CPU in particular), so we need to transpose to
+    # `channels_last` format.
     if num_spatial_dims == 1:
         inputs = tf.transpose(inputs, (0, 2, 1))
     elif num_spatial_dims == 2:
@@ -112,7 +113,7 @@ def _transpose_spatial_inputs(inputs):
         inputs = tf.transpose(inputs, (0, 2, 3, 4, 1))
     else:
         raise ValueError(
-            "Pooling inputs's shape must be 3, 4 or 5, corresponding to 1D, 2D "
+            "The rank of the inputs must be 3, 4 or 5, corresponding to 1D, 2D "
             f"and 3D inputs. But received shape: {inputs.shape}."
         )
     return inputs
@@ -226,8 +227,23 @@ def conv(
     data_format=None,
     dilation_rate=1,
 ):
+    data_format = backend.standardize_data_format(data_format)
+    if data_format == "channels_first":
+        # Tensorflow convolutions do not support `channels_first` format on
+        # CPU, so we need to transpose to `channels_last` format.
+        outputs = conv(
+            _transpose_spatial_inputs(inputs),
+            kernel,
+            strides=strides,
+            padding=padding,
+            data_format="channels_last",
+            dilation_rate=dilation_rate,
+        )
+        return _transpose_spatial_outputs(outputs)
+
+    tf_data_format = _convert_data_format(data_format, len(inputs.shape))
+
     def _conv():
-        tf_data_format = _convert_data_format(data_format, len(inputs.shape))
         return tf.nn.convolution(
             inputs,
             kernel,
@@ -243,12 +259,7 @@ def conv(
     def _conv_xla():
         return _conv()

-    data_format = backend.standardize_data_format(data_format)
-    if data_format == "channels_last":
-        channels = inputs.shape[-1]
-    else:
-        channels = inputs.shape[1]
-    if channels != kernel.shape[-2]:
+    if inputs.shape[-1] != kernel.shape[-2]:
         # If kernel's in_channel does not match input's channels,  it indicates
         # convolution is broken down into groups.
         return _conv_xla()
@@ -268,8 +279,21 @@ def depthwise_conv(
     if num_spatial_dims > 2:
         raise ValueError(
             "`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: "
-            "{inputs.ndim}."
+            f"{len(inputs.shape)}."
+        )
+    if data_format == "channels_first":
+        # Tensorflow convolutions do not support `channels_first` format on
+        # CPU, so we need to transpose to `channels_last` format.
+        outputs = depthwise_conv(
+            _transpose_spatial_inputs(inputs),
+            kernel,
+            strides=strides,
+            padding=padding,
+            data_format="channels_last",
+            dilation_rate=dilation_rate,
         )
+        return _transpose_spatial_outputs(outputs)
+
     # Because we use `tf.nn.depthwise_conv2d` for both 1D and 2D convs, we set
     # `tf_data_format` using 2D conv format.
     tf_data_format = _convert_data_format(data_format, 4)
@@ -280,12 +304,8 @@ def depthwise_conv(
         dilation_rate = (dilation_rate,) * num_spatial_dims
     if num_spatial_dims == 1:
         # 1D depthwise conv.
-        if data_format == "channels_last":
-            strides = (1,) + strides * 2 + (1,)
-            spatial_start_dim = 1
-        else:
-            strides = (1, 1) + strides * 2
-            spatial_start_dim = 2
+        strides = (1,) + strides * 2 + (1,)
+        spatial_start_dim = 1
         inputs = tf.expand_dims(inputs, spatial_start_dim)
         kernel = tf.expand_dims(kernel, axis=0)

@@ -301,12 +321,7 @@ def depthwise_conv(
         )
         return tf.squeeze(outputs, [spatial_start_dim])

-    if data_format == "channels_last":
-        strides = (1,) + strides + (1,)
-        spatial_start_dim = 1
-    else:
-        strides = (1, 1) + strides
-        spatial_start_dim = 2
+    strides = (1,) + strides + (1,)
     return tf.nn.depthwise_conv2d(
         inputs,
         kernel,
@@ -333,6 +348,20 @@ def separable_conv(
             "`num_spatial_dims` must be 1 or 2. Received: "
             f"num_spatial_dims={num_spatial_dims}."
         )
+    if data_format == "channels_first":
+        # Tensorflow convolutions do not support `channels_first` format on
+        # CPU, so we need to transpose to `channels_last` format.
+        outputs = separable_conv(
+            _transpose_spatial_inputs(inputs),
+            depthwise_kernel,
+            pointwise_kernel,
+            strides=strides,
+            padding=padding,
+            data_format="channels_last",
+            dilation_rate=dilation_rate,
+        )
+        return _transpose_spatial_outputs(outputs)
+
     # Because we use `tf.nn.separable_conv2d` for both 1D and 2D convs, we set
     # `tf_data_format` using 2D conv format.
     tf_data_format = _convert_data_format(data_format, 4)
@@ -343,12 +372,8 @@ def separable_conv(
         dilation_rate = (dilation_rate,) * num_spatial_dims
     if num_spatial_dims == 1:
         # 1D depthwise conv.
-        if data_format == "channels_last":
-            strides = (1,) + strides * 2 + (1,)
-            spatial_start_dim = 1
-        else:
-            strides = (1, 1) + strides * 2
-            spatial_start_dim = 2
+        strides = (1,) + strides * 2 + (1,)
+        spatial_start_dim = 1
         inputs = tf.expand_dims(inputs, spatial_start_dim)
         depthwise_kernel = tf.expand_dims(depthwise_kernel, axis=0)
         pointwise_kernel = tf.expand_dims(pointwise_kernel, axis=0)
@@ -365,10 +390,7 @@ def separable_conv(
         )
         return tf.squeeze(outputs, [spatial_start_dim])

-    if data_format == "channels_last":
-        strides = (1,) + strides + (1,)
-    else:
-        strides = (1, 1) + strides
+    strides = (1,) + strides + (1,)
     return tf.nn.separable_conv2d(
         inputs,
         depthwise_kernel,
@@ -390,6 +412,20 @@ def conv_transpose(
     dilation_rate=1,
 ):
     data_format = backend.standardize_data_format(data_format)
+    if data_format == "channels_first":
+        # Tensorflow convolutions do not support `channels_first` format on
+        # CPU, so we need to transpose to `channels_last` format.
+        outputs = conv_transpose(
+            _transpose_spatial_inputs(inputs),
+            kernel,
+            strides=strides,
+            padding=padding,
+            output_padding=output_padding,
+            data_format="channels_last",
+            dilation_rate=dilation_rate,
+        )
+        return _transpose_spatial_outputs(outputs)
+
     tf_data_format = _convert_data_format(data_format, len(inputs.shape))
     kernel_size = kernel.shape[:-2]
     filters = kernel.shape[-2]

~~~

#### 38. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_transpose_test.py",
 "old": "    _, h_out, w_out, d_out, _ = compute_conv_transpose_output_shape(\n        x.shape,\n        kernel_weights.shape,\n        ch_out,\n        strides,\n        padding,\n        output_padding,\n        data_format,",
 "new": "    _, h_out, w_out, d_out, _ = compute_conv_transpose_output_shape(\n        x.shape,\n        kernel_weights.shape,\n        ch_out,\n        strides,\n        padding,\n        output_padding,\n        \"channels_last\","
}
~~~

**Result 38**

~~~
Edited keras/src/layers/convolutional/conv_transpose_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 39. bash

~~~
{
 "command": "cd /testbed; python /tmp/t.py 2>/dev/null | grep -c OK;  python /tmp/t.py 2>/dev/null | grep FAIL\ncat > /tmp/d.py <<'E'\nimport numpy as np, tensorflow as tf, keras\nfrom keras import layers\n# dynamic batch+spatial shapes, training, and equivalence with channels_last\nfor n in (1,2,3):\n    names=[f\"Conv{n}D\",f\"Conv{n}DTranspose\"]+([f\"DepthwiseConv{n}D\",f\"SeparableConv{n}D\"] if n<3 else [])\n    for name in names:\n        c=getattr(layers,name); kw={} if \"Depth\" in name else {\"filters\":5}\n        i=keras.Input((4,)+(None,)*n); l=c(kernel_size=3,strides=2,padding=\"same\",data_format=\"channels_first\",**kw)\n        m=keras.Model(i,l(i))\n        x=np.random.rand(2,4,*range(6,6+n)).astype(\"float32\")\n        l2=c(kernel_size=3,strides=2,padding=\"same\",data_format=\"channels_last\",**kw); l2.build((None,)+(None,)*n+(4,)); l2.set_weights(l.get_weights())\n        ref=np.moveaxis(np.array(l2(np.moveaxis(x,1,-1))),-1,1)\n        for jit in (False,True):\n            m.compile(\"sgd\",\"mse\",jit_compile=jit); p=m.predict(x,verbose=0)\n            np.testing.assert_allclose(p,ref,atol=1e-5); m.fit(x,ref,verbose=0)\n            l.set_weights(l2.get_weights())\n        print(\"ok\",name,m.output_shape,p.shape)\nE\npython /tmp/d.py 2>&1 | grep -v \"^20\\|cpu_feat\\|^To enable\" | tail -30\npython -m pytest -q keras/src/layers/convolutional keras/src/ops/nn_test.py keras/src/ops/image_test.py keras/src/layers/rnn keras/src/layers/pooling keras/src/applications/imagenet_utils_test.py 2>&1 | tail -8\nKERAS_BACKEND=jax python -m pytest -q keras/src/layers/convolutional 2>&1 | tail -4\nmkdir -p /tmp/kh; sed 's/channels_last/channels_first/' ~/.keras/keras.json > /tmp/kh/keras.json\nKERAS_HOME=/tmp/kh python -m pytest -q keras/src/layers/convolutional keras/src/ops/nn_test.py keras/src/layers/rnn 2>&1 | tail -30\nblack --check keras/src/backend/tensorflow/nn.py; flake8 keras/src/backend/tensorflow/nn.py; git status --short",
 "timeout_s": 1800
}
~~~

**Result 39**

~~~
exit code 0, 198.9s
39
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1798027044.868470    2560 device_compiler.h:196] Compiled cluster using XLA!  This line is logged at most once for the lifetime of the process.
WARNING:tensorflow:5 out of the last 5 calls to <function TensorFlowTrainer.make_predict_function.<locals>.one_step_on_data_distributed at 0x7fff5c27c280> triggered tf.function retracing. Tracing is expensive and the excessive number of tracings could be due to (1) creating @tf.function repeatedly in a loop, (2) passing tensors with different shapes, (3) passing Python objects instead of tensors. For (1), please define your @tf.function outside of the loop. For (2), @tf.function has reduce_retracing=True option that can avoid unnecessary retracing. For (3), please refer to https://www.tensorflow.org/guide/function#controlling_retracing and https://www.tensorflow.org/api_docs/python/tf/function for  more details.
WARNING:tensorflow:5 out of the last 5 calls to <function TensorFlowTrainer.make_train_function.<locals>.one_step_on_iterator at 0x7fff5c27cca0> triggered tf.function retracing. Tracing is expensive and the excessive number of tracings could be due to (1) creating @tf.function repeatedly in a loop, (2) passing tensors with different shapes, (3) passing Python objects instead of tensors. For (1), please define your @tf.function outside of the loop. For (2), @tf.function has reduce_retracing=True option that can avoid unnecessary retracing. For (3), please refer to https://www.tensorflow.org/guide/function#controlling_retracing and https://www.tensorflow.org/api_docs/python/tf/function for  more details.
WARNING:tensorflow:6 out of the last 6 calls to <function TensorFlowTrainer.make_predict_function.<locals>.one_step_on_data_distributed at 0x7fff5c1fac10> triggered tf.function retracing. Tracing is expensive and the excessive number of tracings could be due to (1) creating @tf.function repeatedly in a loop, (2) passing tensors with different shapes, (3) passing Python objects instead of tensors. For (1), please define your @tf.function outside of the loop. For (2), @tf.function has reduce_retracing=True option that can avoid unnecessary retracing. For (3), please refer to https://www.tensorflow.org/guide/function#controlling_retracing and https://www.tensorflow.org/api_docs/python/tf/function for  more details.
WARNING:tensorflow:6 out of the last 6 calls to <function TensorFlowTrainer.make_train_function.<locals>.one_step_on_iterator at 0x7fff5c1faa60> triggered tf.function retracing. Tracing is expensive and the excessive number of tracings could be due to (1) creating @tf.function repeatedly in a loop, (2) passing tensors with different shapes, (3) passing Python objects instead of tensors. For (1), please define your @tf.function outside of the loop. For (2), @tf.function has reduce_retracing=True option that can avoid unnecessary retracing. For (3), please refer to https://www.tensorflow.org/guide/function#controlling_retracing and https://www.tensorflow.org/api_docs/python/tf/function for  more details.
ok Conv1D (None, 5, None) (2, 5, 3)
ok Conv1DTranspose (None, 5, None) (2, 5, 12)
ok DepthwiseConv1D (None, 4, None) (2, 4, 3)
ok SeparableConv1D (None, 5, None) (2, 5, 3)
ok Conv2D (None, 5, None, None) (2, 5, 3, 4)
ok Conv2DTranspose (None, 5, None, None) (2, 5, 12, 14)
ok DepthwiseConv2D (None, 4, None, None) (2, 4, 3, 4)
ok SeparableConv2D (None, 5, None, None) (2, 5, 3, 4)
ok Conv3D (None, 5, None, None, None) (2, 5, 3, 4, 4)
ok Conv3DTranspose (None, 5, None, None, None) (2, 5, 12, 14, 16)
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mixed_precision_mode_caffe PASSED [ 99%]
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mixed_precision_mode_tf PASSED [ 99%]
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mixed_precision_mode_torch PASSED [ 99%]
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mode_caffe PASSED [ 99%]
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mode_tf PASSED [ 99%]
keras/src/applications/imagenet_utils_test.py::TestImageNetUtils::test_preprocess_input_symbolic_mode_torch PASSED [100%]

================== 858 passed, 91 skipped in 62.99s (0:01:02) ==================
keras/src/layers/convolutional/separable_conv_test.py::SeparableConvCorrectnessTest::test_separable_conv2d2 PASSED [ 99%]
keras/src/layers/convolutional/separable_conv_test.py::SeparableConvCorrectnessTest::test_separable_conv2d3 PASSED [100%]

======================= 336 passed, 80 skipped in 32.60s =======================
keras/src/layers/rnn/lstm_test.py::LSTMTest::test_statefulness PASSED    [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_basics PASSED            [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_compute_output_shape_single_state PASSED [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_compute_output_shape_two_states PASSED [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_dynamic_shapes PASSED    [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_forward_pass_single_state PASSED [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_forward_pass_two_states PASSED [ 96%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_go_backwards PASSED      [ 97%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_passing_initial_state_single_state PASSED [ 97%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_passing_initial_state_two_states PASSED [ 97%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_serialization PASSED     [ 97%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_statefulness_single_state PASSED [ 97%]
keras/src/layers/rnn/rnn_test.py::RNNTest::test_statefulness_two_states PASSED [ 97%]
keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_basics PASSED [ 97%]
keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_correctness PASSED [ 98%]
keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_masking PASSED [ 98%]
keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_pass_initial_state PASSED [ 98%]
keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_statefulness PASSED [ 98%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_basics PASSED [ 98%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_single_state_stack PASSED [ 98%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_two_states_stack PASSED [ 98%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_return_state_stacked_lstm_cell PASSED [ 99%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_single_state_stack PASSED [ 99%]
keras/src/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_two_states_stack PASSED [ 99%]
keras/src/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_basics PASSED [ 99%]
keras/src/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_build PASSED [ 99%]
keras/src/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_correctness PASSED [ 99%]
keras/src/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_masking PASSED [100%]

======================= 614 passed, 84 skipped in 57.36s =======================
/usr/bin/bash: line 26: black: command not found
/usr/bin/bash: line 26: flake8: command not found
 M keras/src/backend/tensorflow/nn.py
 M keras/src/layers/convolutional/conv_test.py
 M keras/src/layers/convolutional/conv_transpose_test.py
 M keras/src/layers/convolutional/depthwise_conv_test.py
 M keras/src/layers/convolutional/separable_conv_test.py
 M keras/src/ops/image_test.py

~~~

**Assistant**

~~~
`Conv3D(data_format="channels_first")` now works on the TensorFlow backend on CPU.

**Cause:** TensorFlow's CPU convolution kernels only accept `channels_last`, and Keras passed `channels_first` straight through to them. The bug was wider than the issue reports. All ten convolution layers I tried crashed in the same way: `Conv1D/2D/3D`, their `Transpose` versions, and `DepthwiseConv1D/2D` and `SeparableConv1D/2D`. Only XLA-compiled calls worked, which includes grouped convolutions because Keras always compiles those with XLA.

**Fix** (`keras/src/backend/tensorflow/nn.py`): `conv`, `depthwise_conv`, `separable_conv` and `conv_transpose` now follow the rule the pooling ops already use. They transpose `channels_first` inputs to `channels_last`, compute, and transpose the result back. I also corrected two error messages: one printed a literal `{inputs.ndim}`, and the other mentioned only pooling.

**Tests**
- I added `channels_first` cases for every layer above. They failed with the issue's error before the fix and pass now.
- Two existing tests skipped `channels_first` on TensorFlow (`Conv2DTranspose` and `extract_patches`). I removed those skips and both pass.
- I fixed a bug in the test helper `np_conv3d_transpose`, which computed the wrong output shape for `channels_first`.
- The convolution, pooling, RNN, `ops/nn` and `ops/image` tests pass on TensorFlow. The convolution, RNN and `ops/nn` tests also pass with `channels_first` as the global default, and the convolution tests pass on JAX.
- With unknown batch and spatial sizes, `channels_first` predictions match `channels_last` and training runs, with and without XLA.

**GPU cost:** the transposes also happen on GPU, where TensorFlow can run `channels_first` directly. I chose this so behaviour doesn't depend on the device, as with pooling. It may add a small cost for GPU code that isn't compiled with XLA; I had no GPU here to measure it.

`black` and `flake8` aren't installed in the container, so I haven't run formatting checks.
~~~

Session completed.
