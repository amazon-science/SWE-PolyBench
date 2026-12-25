# keras-team__keras-20008

Local evaluation result: resolved.

Submitted patch SHA-256: `f4309ceecd07f2c6d84bd86a8a67231cf383c5bf1fd144f82a88682271899f46`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n "device" -r keras/src/backend/tensorflow/*.py; sed -n 1,420p keras/src/backend/tensorflow/nn.py; python -c 'import keras,tensorflow as tf;print(keras.__file__,tf.__version__,keras.backend.backend())' 2>&1 | tail -1
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- keras/src/backend/tensorflow/nn.py; git log -S'inputs.device' --oneline --stat | head -40; grep -rn "channels_first" keras/src/layers/convolutional/*_test.py keras/src/ops/nn_test.py keras/src/layers/pooling/*_test.py| head -80; grep -n "def test\|^class\|skip" keras/src/layers/convolutional/conv_test.py; ls keras/src/backend/tensorflow
~~~

**Result 1**

~~~
exit code 0, 9.5s
0ed820f56 Fix gradient accumulation (#19998)
d7a8c20d1 Correct test case for ImdbLoadDataTest (#20009)
808b78618 Use Numpy arrays in data adapters for JAX backend. (#20007)
keras/src/backend/tensorflow/__init__.py:17:from keras.src.backend.tensorflow.core import device_scope
keras/src/backend/tensorflow/core.py:641:def device_scope(device_name):
keras/src/backend/tensorflow/core.py:642:    return tf.device(device_name)
keras/src/backend/tensorflow/distribute_test.py:22:        # Need at least 2 devices for distribution related tests.
keras/src/backend/tensorflow/distribute_test.py:23:        cpus = tf.config.list_physical_devices("CPU")
keras/src/backend/tensorflow/distribute_test.py:25:        tf.config.set_logical_device_configuration(
keras/src/backend/tensorflow/distribution_lib.py:13:def list_devices(device_type=None):
keras/src/backend/tensorflow/distribution_lib.py:14:    """Return all the available devices based on the device type.
keras/src/backend/tensorflow/distribution_lib.py:16:    Note that this should return the global devices in a distributed setting.
keras/src/backend/tensorflow/distribution_lib.py:19:        device_type: string of `"cpu"`, `"gpu"` or `"tpu"`. Default to `gpu` or
keras/src/backend/tensorflow/distribution_lib.py:20:        `tpu` if available when device_type is not provided. Otherwise will
keras/src/backend/tensorflow/distribution_lib.py:21:        return the `cpu` devices.
keras/src/backend/tensorflow/distribution_lib.py:24:        List of devices that are available for distribute computation.
keras/src/backend/tensorflow/distribution_lib.py:26:    device_type = device_type.upper() if device_type else None
keras/src/backend/tensorflow/distribution_lib.py:28:    # DTensor doesn't support getting global devices, even when knowing the
keras/src/backend/tensorflow/distribution_lib.py:29:    # Mesh. Use TF API instead to get global devices. Coordinator service is
keras/src/backend/tensorflow/distribution_lib.py:30:    # enabled by default with DTensor, so that list_logical_devices() returns
keras/src/backend/tensorflow/distribution_lib.py:31:    # a list of global devices. More context can be found in b/254911601.
keras/src/backend/tensorflow/distribution_lib.py:32:    tf_devices = tf.config.list_logical_devices(device_type=device_type)
keras/src/backend/tensorflow/distribution_lib.py:33:    cpu_devices = []
keras/src/backend/tensorflow/distribution_lib.py:34:    other_devices = []
keras/src/backend/tensorflow/distribution_lib.py:35:    for device in tf_devices:
keras/src/backend/tensorflow/distribution_lib.py:36:        if device.device_type.lower() == "cpu":
keras/src/backend/tensorflow/distribution_lib.py:37:            cpu_devices.append(device)
keras/src/backend/tensorflow/distribution_lib.py:39:            other_devices.append(device)
keras/src/backend/tensorflow/distribution_lib.py:40:    if device_type is None:
keras/src/backend/tensorflow/distribution_lib.py:41:        tf_devices = other_devices if len(other_devices) > 0 else cpu_devices
keras/src/backend/tensorflow/distribution_lib.py:43:        f"{device.device_type.lower()}:{device.name.split(':')[-1]}"
keras/src/backend/tensorflow/distribution_lib.py:44:        for device in tf_devices
keras/src/backend/tensorflow/distribution_lib.py:53:def _to_dtensor_mesh(device_mesh):
keras/src/backend/tensorflow/distribution_lib.py:57:        device_mesh: DeviceMesh instance to convert.
keras/src/backend/tensorflow/distribution_lib.py:62:    mesh_dims = list(zip(device_mesh.axis_names, device_mesh.shape))
keras/src/backend/tensorflow/distribution_lib.py:64:        mesh_dims=mesh_dims, local_devices=device_mesh.devices.flatten()
keras/src/backend/tensorflow/distribution_lib.py:77:    if tensor_layout.device_mesh is None:
keras/src/backend/tensorflow/distribution_lib.py:79:            "Cannot create sharding when device mesh is not set for "
keras/src/backend/tensorflow/distribution_lib.py:86:    dtensor_mesh = _to_dtensor_mesh(tensor_layout.device_mesh)
keras/src/backend/tensorflow/nn.py:257:        if inputs.device.split(":")[-2] == "CPU":
keras/src/backend/tensorflow/optimizer.py:182:        This function overwrites variables on each device.
keras/src/backend/tensorflow/optimizer.py:191:        # Override model variable by the stored average value on all devices.
keras/src/backend/tensorflow/optimizer_distribute_test.py:21:        # Need at least 2 devices for distribution related tests.
keras/src/backend/tensorflow/optimizer_distribute_test.py:22:        cpus = tf.config.list_physical_devices("CPU")
keras/src/backend/tensorflow/optimizer_distribute_test.py:24:        tf.config.set_logical_device_configuration(
keras/src/backend/tensorflow/random.py:11:    # TensorFlow has a device placement issue that `Variable` must be int64
keras/src/backend/tensorflow/rnn.py:499:        # alternative error: device not found for op
keras/src/backend/tensorflow/rnn.py:666:    return bool(tf.config.list_logical_devices("GPU"))
keras/src/backend/tensorflow/rnn.py:857:        # alternative error: device not found for op
keras/src/backend/tensorflow/trainer.py:840:    num_replicas_per_worker = len(strategy.extended.worker_devices)
import math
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
    return tf.nn.leaky_relu(x, alpha=negativ
...[1059 characters omitted]...
und for the reduction on every dim.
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
                "Expected values are [3, 4, 5]"
            )
    elif data_format == "channels_first":
        if ndim == 3:
            return "NCW"
        elif ndim == 4:
            return "NCHW"
        elif ndim == 5:
            return "NCDHW"
        else:
            raise ValueError(
                f"Input rank not supported: {ndim}. "
                "Expected values are [3, 4, 5]"
            )
    else:
        raise ValueError(
            f"Invalid data_format: {data_format}. "
            'Expected values are ["channels_first", "channels_last"]'
        )


def conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    def _conv():
        tf_data_format = _convert_data_format(data_format, len(inputs.shape))
        return tf.nn.convolution(
            inputs,
            kernel,
            strides,
            padding.upper(),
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
    if data_format == "channels_first" and len(inputs.shape) == 5:
        inputs = convert_to_tensor(inputs)
        if inputs.device.split(":")[-2] == "CPU":
            inputs = tf.transpose(inputs, perm=(0, 2, 3, 4, 1))
            data_format = "channels_last"
            return tf.transpose(_conv(), perm=(0, 4, 1, 2, 3))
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
/testbed/keras/__init__.py 2.20.0 tensorflow

~~~

**Result 2**

~~~
exit code 0, 3.0s
10a008fac Add `bool` support to `ops.nn.one_hot` and `ops.nn.multi_hot` for the Tensorflow backend. (#19972)
789c3c440 Consolidate implementations of category encoding and remove rank limit. (#19742)
f01e99a6b support conv3d on cpu for TF (#19641)
880f0cdd6 Fix `ops.ctc_decode` (#19633)
74df92625 Add `PSNR` API (#19616)
63586fa69 Refactor CTC APIs (#19611)
6f45089e9 Docstring edits
2e31633d4 CTC Decoding for JAX and Tensorflow (#19366)
f01e99a6b support conv3d on cpu for TF (#19641)
 keras/src/backend/tensorflow/nn.py | 6 ++++++
 1 file changed, 6 insertions(+)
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
keras/src/ops/nn_test.py:1457:        data_format=("channels_first", "channels_last"),
keras/src/layers/pooling/average_pooling_test.py:19:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:47:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:53:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:86:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:92:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:132:    if data_format == "channels_first":
keras/src/layers/pooling/average_pooling_test.py:141:        (2, 1, "same", "channels_first", (3, 5, 4), (3, 5, 4)),
keras/src/layers/pooling/average_pooling_test.py:172:        (2, 1, "valid", "channels_first", (3, 5, 5, 4), (3, 5, 4, 3)),
keras/src/layers/pooling/average_pooling_test.py:173:        (2, 1, "same", "channels_first", (3, 5, 5, 4), (3, 5, 5, 4)),
keras/src/layers/pooling/average_pooling_test.py:204:        (2, 1, "same", "channels_first", (3, 5, 5, 5, 4), (3, 5, 5, 5, 4)),
keras/src/layers/pooling/average_pooling_test.py:245:        (2, 1, "valid", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:247:        ((2,), (2,), "valid", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:266:        (2, 1, "same", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:268:        ((2,), (2,), "same", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:311:        (2, (2, 1), "same", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:313:        ((2, 2), (2, 2), "same", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:337:        (2, 1, "valid", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:339:        ((2, 3, 2), (2, 2, 1), "valid", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:358:        (2, 1, "same", "channels_first"),
keras/src/layers/pooling/average_pooling_test.py:360:        ((2, 2, 2), (2, 2, 1), "same", "channels_first"),
keras/src/layers/pooling/global_average_pooling_test.py:14:        ("channels_first", False, (3, 5, 4), (3, 5)),
keras/src/layers/pooling/global_average_pooling_test.py:40:        ("channels_first", False, (3, 5, 6, 4), (3, 5)),
keras/src/layers/pooling/global_average_pooling_test.py:66:        ("channels_first", False, (3, 5, 6, 5, 4), (3, 5)),
keras/src/layers/pooling/global_average_pooling_test.py:96:        ("channels_first", False),
keras/src/layers/pooling/global_average_pooling_test.py:97:        ("channels_first", True),
keras/src/layers/pooling/global_average_pooling_test.py:134:        ("channels_first", False),
keras/src/layers/pooling/global_average_pooling_test.py:135:        ("channels_first", True),
keras/src/layers/pooling/global_average_pooling_test.py:157:        ("channels_first", False),
keras/src/layers/pooling/global_average_pooling_test.py:158:        ("channels_first", True),
keras/src/layers/pooling/global_max_pooling_test.py:14:        ("channels_first", False, (3, 5, 4), (3, 5)),
keras/src/layers/pooling/global_max_pooling_test.py:40:        ("channels_first", False, (3, 5, 6, 4), (3, 5)),
keras/src/layers/pooling/global_max_pooling_test.py:66:        ("channels_first", False, (3, 5, 6, 5, 4), (3, 5)),
keras/src/layers/pooling/global_max_pooling_test.py:94:        ("channels_first", False),
keras/src/layers/pooling/global_max_pooling_test.py:95:        ("channels_first", True),
keras/src/layers/pooling/global_max_pooling_test.py:117:        ("channels_first", False),
keras/src/layers/pooling/global_max_pooling_test.py:118:        ("channels_first", True),
keras/src/layers/pooling/global_max_pooling_test.py:140:        ("channels_first", False),
keras/src/layers/pooling/global_max_pooling_test.py:141:        ("channels_first", True),
keras/src/layers/pooling/max_pooling_test.py:18:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:46:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:52:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:85:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:91:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:131:    if data_format == "channels_first":
keras/src/layers/pooling/max_pooling_test.py:140:        (2, 1, "same", "channels_first", (3, 5, 4), (3, 5, 4)),
keras/src/layers/pooling/max_pooling_test.py:170:        (2, 1, "same", "channels_first", (3, 5, 5, 4), (3, 5, 5, 4)),
keras/src/layers/pooling/max_pooling_test.py:200:        (2, 1, "same", "channels_first", (3, 5, 5, 5, 4), (3, 5, 5, 5, 4)),
keras/src/layers/pooling/max_pooling_test.py:241:        (2, 1, "valid", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:243:        (2, 1, "same", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:245:        ((2,), (2,), "valid", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:264:        (2, 1, "valid", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:266:        ((2, 2), (2, 2), "same", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:286:        (2, 1, "same", "channels_first"),
keras/src/layers/pooling/max_pooling_test.py:288:        ((2, 3, 2), (2, 2, 1), "valid", "channels_first"),
279:class ConvBasicTest(testing.TestCase, parameterized.TestCase):
327:    def test_conv1d_basic(
394:    def test_conv2d_basic(
461:    def test_conv3d_basic(
492:    def test_bad_init_args(self):
627:    def test_enable_lora(
719:    def test_lora_weight_name(self):
740:    def test_lora_rank_argument(self):
761:class ConvCorrectnessTest(testing.TestCase, parameterized.TestCase):
809:    def test_conv1d(
907:    def test_conv2d(
996:    def test_conv3d(
1038:    def test_conv_constraints(self):
__init__.py
__pycache__
core.py
distribute_test.py
distribution_lib.py
image.py
layer.py
linalg.py
math.py
name_scope_test.py
nn.py
numpy.py
optimizer.py
optimizer_distribute_test.py
random.py
rnn.py
saved_model_test.py
sparse.py
tensorboard.py
trackable.py
trainer.py

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1,30p keras/src/layers/convolutional/conv_test.py; sed -n 960,1075p keras/src/layers/convolutional/conv_test.py; git show f01e99a6b | head -120; sed -n 380,425p keras/src/layers/convolutional/conv_transpose_test.py; sed -n 1395,1530p keras/src/ops/nn_test.py; grep -n "conv\|^class\|^import\|^from" keras/src/ops/nn_test.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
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
commit f01e99a6b6b728187373ef0b57a485a0059fcd05
Author: [author removed]
Date:   Tue Apr 30 03:23:34 2024 +0000

    support conv3d on cpu for TF (#19641)

diff --git a/keras/src/backend/tensorflow/nn.py b/keras/src/backend/tensorflow/nn.py
index cb6bff3b4..e590d10e2 100644
--- a/keras/src/backend/tensorflow/nn.py
+++ b/keras/src/backend/tensorflow/nn.py
@@ -252,6 +252,12 @@ def conv(
         # If kernel's in_channel does not match input's channels,  it indicates
         # convolution is broken down into groups.
         return _conv_xla()
+    if data_format == "channels_first" and len(inputs.shape) == 5:
+        inputs = convert_to_tensor(inputs)
+        if inputs.device.split(":")[-2] == "CPU":
+            inputs = tf.transpose(inputs, perm=(0, 2, 3, 4, 1))
+            data_format = "channels_last"
+            return tf.transpose(_conv(), perm=(0, 4, 1, 2, 3))
     return _conv()


diff --git a/keras/src/ops/nn_test.py b/keras/src/ops/nn_test.py
index 2c825c4f4..4f85e96cd 100644
--- a/keras/src/ops/nn_test.py
+++ b/keras/src/ops/nn_test.py
@@ -1445,23 +1445,29 @@ class NNOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):
         )
         self.assertAllClose(outputs, expected)

-    @parameterized.product(strides=(1, (1, 1, 1), 2), padding=("valid", "same"))
-    def test_conv_3d(self, strides, padding):
-        if backend.config.image_data_format() == "channels_last":
+    @parameterized.product(
+        strides=(1, (1, 1, 1), 2),
+        padding=("valid", "same"),
+        data_format=("channels_first", "channels_last"),
+    )
+    def test_conv_3d(self, strides, padding, data_format):
+        if data_format == "channels_last":
             input_shape = (2, 8, 8, 8, 3)
         else:
             input_shape = (2, 3, 8, 8, 8)
         inputs_3d = np.arange(3072, dtype=float).reshape(input_shape)
         kernel = np.arange(162, dtype=float).reshape([3, 3, 3, 3, 2])

-        outputs = knn.conv(inputs_3d, kernel, strides, padding=padding)
+        outputs = knn.conv(
+            inputs_3d, kernel, strides, padding=padding, data_format=data_format
+        )
         expected = np_conv3d(
             inputs_3d,
             kernel,
             bias_weights=np.zeros((2,)),
             strides=strides,
             padding=padding,
-            data_format=backend.config.image_data_format(),
+            data_format=data_format,
             dilation_rate=1,
             groups=1,
         )
        {
            "filters": 6,
            "kernel_size": (2, 3),
            "strides": (2, 1),
            "padding": "valid"
...[3214 characters omitted]...
   strides=(1, (1, 1, 1), 2),
        padding=("valid", "same"),
        data_format=("channels_first", "channels_last"),
    )
    def test_conv_3d(self, strides, padding, data_format):
        if data_format == "channels_last":
            input_shape = (2, 8, 8, 8, 3)
        else:
            input_shape = (2, 3, 8, 8, 8)
        inputs_3d = np.arange(3072, dtype=float).reshape(input_shape)
        kernel = np.arange(162, dtype=float).reshape([3, 3, 3, 3, 2])

        outputs = knn.conv(
            inputs_3d, kernel, strides, padding=padding, data_format=data_format
        )
        expected = np_conv3d(
            inputs_3d,
            kernel,
            bias_weights=np.zeros((2,)),
            strides=strides,
            padding=padding,
            data_format=data_format,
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
1:import numpy as np
2:import pytest
3:from absl.testing import parameterized
5:import keras
6:from keras.src import backend
7:from keras.src import layers
8:from keras.src import losses
9:from keras.src import models
10:from keras.src import ops
11:from keras.src import testing
12:from keras.src.backend.common import dtypes
13:from keras.src.backend.common import standardize_dtype
14:from keras.src.backend.common.keras_tensor import KerasTensor
15:from keras.src.layers.convolutional.conv_test import np_conv1d
16:from keras.src.layers.convolutional.conv_test import np_conv2d
17:from keras.src.layers.convolutional.conv_test import np_conv3d
18:from keras.src.layers.convolutional.conv_transpose_test import (
19:    np_conv1d_transpose,
21:from keras.src.layers.convolutional.conv_transpose_test import (
22:    np_conv2d_transpose,
24:from keras.src.layers.convolutional.depthwise_conv_test import (
25:    np_depthwise_conv2d,
27:from keras.src.layers.pooling.average_pooling_test import np_avgpool1d
28:from keras.src.layers.pooling.average_pooling_test import np_avgpool2d
29:from keras.src.layers.pooling.max_pooling_test import np_maxpool1d
30:from keras.src.layers.pooling.max_pooling_test import np_maxpool2d
31:from keras.src.ops import nn as knn
32:from keras.src.ops import numpy as knp
33:from keras.src.testing.test_utils import named_product
36:class NNOpsDynamicShapeTest(testing.TestCase, parameterized.TestCase):
225:    def test_conv(self):
227:        # Test 1D conv.
236:                knn.conv(inputs_1d, kernel, 1, padding=padding).shape,
245:                knn.conv(inputs_1d, kernel, 1, padding=padding).shape,
253:            knn.conv(inputs_1d, kernel, (2,), dilation_rate=2).shape,
257:        # Test 2D conv.
266:                knn.conv(inputs_2d, kernel, 1, padding=padding).shape,
275:                knn.conv(inputs_2d, kernel, 1, padding=padding).shape,
283:            knn.conv(inputs_2d, kernel, (2, 1), dilation_rate=(2, 1)).shape,
291:        # Test 2D conv - H, W specified
300:                knn.conv(inputs_2d, kernel, 1, padding=padding).shape,
309:                knn.conv(inputs_2d, kernel, 1, padding=padding).shape,
317:            knn.conv(inputs_2d, kernel, (2, 1), dilation_rate=(2, 1)).shape,
325:        # Test 3D conv.
334:                knn.conv(inputs_3d, kernel, 1, padding=padding).shape,
343:                knn.conv(inputs_3d, kernel, (2, 1, 2), padding=padding).shape,
351:            knn.conv(
361:    def test_depthwise_conv(self):
363:        # Test 1D depthwise conv.
372:                knn.depthwise_conv(inputs_1d, kernel, 1, padding=padding).shape,
381:                knn.depthwise_conv(
391:            knn.depthwise_conv(inputs_1d, kernel, 2, dilation_rate=2).shape,
395:        # Test 2D depthwise conv.
404:                knn.depthwise_conv(inputs_2d, kernel, 1, padding=padding).shape,
413:                knn.depthwise_conv(
423:            knn.depthwise_conv(inputs_2d, kernel, 2, dilation_rate=2).shape,
431:            knn.depthwise_conv(
441:    def test_separable_conv(self):
443:        # Test 1D separable conv.
452:            knn.separable_conv(
458:            knn.separable_conv(
464:            knn.separable_conv(
470:        # Test 2D separable conv.
479:            knn.separable_conv(
489:            knn.separable_conv(
499:            knn.separable_conv(
509:    def test_conv_transpose(self):
518:            knn.conv_transpose(inputs_1d, kernel, 2).shape,
522:            knn.conv_transpose(inputs_1d, kernel, 2, padding="same").shape,
526:            knn.conv_transpose(
539:            knn.conv_transpose(inputs_2d, kernel, 2).shape,
547:            knn.conv_transpose(inputs_2d, kernel, (2, 2), padding="same").shape,
555:            knn.conv_transpose(
674:class NNOpsStaticShapeTest(testing.TestCase):
807:    def test_conv(self):
809:        # Test 1D conv.
817:            knn.conv(inputs_1d, kernel, 1, padding="valid").shape,
821:            knn.conv(inputs_1d, kernel, 1, padding="same").shape,
825:            knn.conv(inputs_1d, kernel, (2,), dilation_rate=2).shape,
829:        # Test 2D conv.
837:            knn.conv(inputs_2d, kernel, 1, padding="valid").shape,
841:            knn.conv(inputs_2d, kernel, 1, padding="same").shape,
849:            knn.conv(inputs_2d, kernel, (2, 1), dilation_rate=(2, 1)).shape,
853:        # Test 3D conv.
861:            knn.conv(inputs_3d, kernel, 1, padding="valid").shape,
869:            knn.conv(inputs_3d, kernel, (2, 1, 2), padding="same").shape,
877:            knn.conv(
887:    def test_depthwise_conv(self):
889:        # Test 1D depthwise conv.
897:            knn.depthwise_conv(inputs_1d, kernel, 1, padding="valid").shape,
901:            knn.depthwise_conv(inputs_1d, kernel, (1,), padding="same").shape,
905:            knn.depthwise_conv(inputs_1d, kernel, 2, dilation_rate=2).shape,
909:        # Test 2D depthwise conv.
917:            knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid").shape,
921:            knn.depthwise_conv(inputs_2d, kernel, (1, 2), padding="same").shape,
925:            knn.depthwise_conv(inputs_2d, kernel, 2, dilation_rate=2).shape,
929:            knn.depthwise_conv(
935:    def test_separable_conv(self):
946:            knn.separable_conv(
952:            knn.separable_conv(
958:            knn.separable_conv(
964:        # Test 2D separable conv.
973:            knn.separable_conv(
979:            knn.separable_conv(
985:            knn.separable_conv(
991:    def test_conv_transpose(self):
1000:            knn.conv_transpose(inputs_1d, kernel, 2).shape,
1004:            knn.conv_transpose(inputs_1d, kernel, 2, padding="same").shape,
1008:            knn.conv_transpose(
1021:            knn.conv_transpose(inputs_2d, kernel, 2).shape,
1025:            knn.conv_transpose(inputs_2d, kernel, (2, 2), padding="same").shape,
1029:            knn.conv_transpose(
1140:class NNOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):
1368:    def test_conv_1d(self, strides, padding, dilation_rate):
1379:        outputs = knn.conv(
1386:        expected = np_conv1d(
1399:    def test_conv_2d(self, strides, padding):
1407:        outputs = knn.conv(inputs_2d, kernel, strides, padding=padding)
1408:        expected = np_conv2d(
1421:    def test_conv_2d_group_2(self, strides, dilation_rate):
1435:        outputs = knn.conv(
1442:        expected = np_conv2d(
1459:    def test_conv_3d(self, strides, padding, data_format):
1467:        outputs = knn.conv(
1470:        expected = np_conv3d(
1487:    def test_depthwise_conv_2d(self, strides, padding, dilation_rate):
1503:        outputs = knn.depthwise_conv(
1510:        expected = np_depthwise_conv2d(
1526:    def test_separable_conv_2d(self, strides, padding, dilation_rate):
1534:        # Test 2D conv.
1543:        outputs = knn.separable_conv(
1551:        # Depthwise followed by pointwise conv
1552:        expected_depthwise = np_depthwise_conv2d(
1561:        expected = np_conv2d(
1574:    def test_conv_transpose_1d(self, padding):
1581:        outputs = knn.conv_transpose(inputs_1d, kernel, 2, padding=padding)
1582:        expected = np_conv1d_transpose(
1595:    def test_conv_transpose_2d(self, strides, padding):
1603:        outputs = knn.conv_transpose(
1606:        expected = np_conv2d_transpose(
2098:class NNOpsDtypeTest(testing.TestCase, parameterized.TestCase):
2460:class NNOpsBehaviorTest(testing.TestCase, parameterized.TestCase):

~~~

#### 4. bash

~~~
cd /testbed; cat > /tmp/p.py <<'E'
import tensorflow as tf
from keras.src import ops
x=tf.ones([2,2,5,5,5]); k=tf.ones([3,3,3,2,3])
for d in [None,"/device:CPU:0","/CPU:0","/job:localhost","/device:GPU:0"]:
    @tf.function
    def f(x):
        with tf.device(d):
            x=tf.identity(x); print(d, repr(x.device), tf.DeviceSpec.from_string(x.device).device_type)
        return x
    f.get_concrete_function(x)
print(repr(x.device), tf.DeviceSpec.from_string(x.device).device_type)
for name,fn in {"conv":lambda x:ops.conv(x,k,data_format="channels_first"),"convT":lambda x:ops.conv_transpose(x,tf.ones([3,3,3,3,2]),data_format="channels_first")}.items():
  for mode,w in {"eager":lambda f:f,"graph":tf.function,"jit":lambda f:tf.function(f,jit_compile=True)}.items():
    try: print(name,mode,w(fn)(x).shape)
    except Exception as e: print(name,mode,type(e).__name__,str(e)[:300])
E
python /tmp/p.py 2>&1 | grep -v "^20\|^I0\|^WARN\|^E0\|^W0"; cd /testbed; git status --short
~~~

**Result 4**

~~~
exit code 0, 6.0s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
Cause: could not parse the source code of <function <lambda> at 0x7fff8124c8b0>: found multiple definitions with identical signatures at the location. This error may be avoided by defining each lambda on a single line and with unique argument names. The matching definitions were:
Match 0:
lambda x: ops.conv(x, k, data_format='channels_first')

Match 1:
lambda x: ops.conv_transpose(x, tf.ones([3, 3, 3, 3, 2]), data_format='channels_first')

To silence this warning, decorate the function with @tf.autograph.experimental.do_not_convert
Cause: could not parse the source code of <function <lambda> at 0x7fff7c2e0160>: found multiple definitions with identical signatures at the location. This error may be avoided by defining each lambda on a single line and with unique argument names. The matching definitions were:
Match 0:
lambda x: ops.conv(x, k, data_format='channels_first')

Match 1:
lambda x: ops.conv_transpose(x, tf.ones([3, 3, 3, 3, 2]), data_format='channels_first')

To silence this warning, decorate the function with @tf.autograph.experimental.do_not_convert
None '' None
/device:CPU:0 '/device:CPU:0' CPU
/CPU:0 '/device:CPU:0' CPU
/job:localhost '/job:localhost' None
/device:GPU:0 '/device:GPU:0' GPU
'/job:localhost/replica:0/task:0/device:CPU:0' CPU
conv eager (2, 3, 3, 3, 3)
conv graph IndexError list index out of range
conv jit IndexError list index out of range
convT eager TypeError conv_transpose() missing 1 required positional argument: 'strides'
convT graph TypeError conv_transpose() missing 1 required positional argument: 'strides'
convT jit TypeError conv_transpose() missing 1 required positional argument: 'strides'

~~~

#### 5. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_test.py",
 "old": "    def test_conv_constraints(self):",
 "new": "    @parameterized.product(\n        (\n            {\"strides\": 1, \"padding\": \"same\", \"dilation_rate\": 1, \"groups\": 1},\n            {\"strides\": 1, \"padding\": \"valid\", \"dilation_rate\": 1, \"groups\": 1},\n            {\n                \"strides\": (2, 1, 2),\n                \"padding\": \"same\",\n                \"dilation_rate\": 1,\n                \"groups\": 1,\n            },\n            {\"strides\": 1, \"padding\": \"same\", \"dilation_rate\": 2, \"groups\": 1},\n            {\"strides\": 1, \"padding\": \"same\", \"dilation_rate\": 1, \"groups\": 2},\n        ),\n        data_format=(\"channels_first\", \"channels_last\", None),\n        spatial_dim=(8, None),\n        run_eagerly=(False, True),\n    )\n    def test_conv3d_in_model(\n        self,\n        strides,\n        padding,\n        dilation_rate,\n        groups,\n        data_format,\n        spatial_dim,\n        run_eagerly,\n    ):\n        spatial_shape = (spatial_dim,) * 3\n        original_data_format = backend.image_data_format()\n        if data_format is None:\n            # The layer picks up the global setting.\n            backend.set_image_data_format(\"channels_first\")\n        try:\n            layer = layers.Conv3D(\n                filters=6,\n                kernel_size=3,\n                strides=strides,\n                padding=padding,\n                data_format=data_format,\n                dilation_rate=dilation_rate,\n                groups=groups,\n            )\n        finally:\n            backend.set_image_data_format(original_data_format)\n\n        if data_format == \"channels_last\":\n            input_shape = spatial_shape + (4,)\n            inputs = np.random.normal(size=[2, 8, 8, 8, 4])\n        else:\n            input_shape = (4,) + spatial_shape\n            inputs = np.random.normal(size=[2, 4, 8, 8, 8])\n        model = models.Sequential([layers.Input(input_shape), layer])\n        model.compile(run_eagerly=run_eagerly)\n\n        kernel_weights = np.random.normal(size=layer.kernel.shape)\n        bias_weights = np.random.normal(size=(6,))\n        layer.kernel.assign(kernel_weights)\n        layer.bias.assign(bias_weights)\n\n        expected = np_conv3d(\n            inputs,\n            kernel_weights,\n            bias_weights,\n            strides=strides,\n            padding=padding,\n            data_format=data_format or \"channels_first\",\n            dilation_rate=dilation_rate,\n            groups=groups,\n        )\n        self.assertAllClose(\n            model.predict(inputs, verbose=0), expected, rtol=1e-3, atol=1e-4\n        )\n\n    @parameterized.product(\n        run_eagerly=(False, True), jit_compile=(\"auto\", False, True)\n    )\n    def test_conv3d_channels_first_train_on_batch(\n        self, run_eagerly, jit_compile\n    ):\n        if run_eagerly and jit_compile is True:\n            self.skipTest(\"`jit_compile=True` requires `run_eagerly=False`.\")\n        if backend.backend() == \"torch\" and jit_compile is True:\n            self.skipTest(\"`jit_compile=True` relies on `torch.compile`.\")\n        model_input = layers.Input(shape=(1, 10, 10, 10))\n        out1 = layers.Conv3D(\n            filters=3,\n            kernel_size=3,\n            padding=\"same\",\n            data_format=\"channels_first\",\n        )(model_input)\n        out2 = layers.GlobalAvgPool3D(data_format=\"channels_first\")(out1)\n        out3 = layers.Dense(1)(out2)\n        model = models.Model(inputs=model_input, outputs=out3)\n        model.compile(\n            optimizer=\"sgd\",\n            loss=\"mse\",\n            run_eagerly=run_eagerly,\n            jit_compile=jit_compile,\n        )\n        kernel_before = backend.convert_to_numpy(model.layers[1].kernel)\n\n        batch_x = np.ones([8, 1, 10, 10, 10])\n        batch_y = np.ones([8, 1])\n        loss = model.train_on_batch(batch_x, batch_y)\n\n        self.assertTrue(np.isfinite(loss))\n        kernel_after = backend.convert_to_numpy(model.layers[1].kernel)\n        self.assertNotAllClose(kernel_before, kernel_after)\n\n    @pytest.mark.skipif(\n        backend.backend() != \"tensorflow\",\n        reason=\"Device placement of graph tensors is specific to TensorFlow.\",\n    )\n    def test_conv3d_channels_first_tf_graph_devices(self):\n        import tensorflow as tf\n\n        layer = layers.Conv3D(2, 3, data_format=\"channels_first\")\n        inputs = np.random.normal(size=[2, 3, 6, 6, 6]).astype(\"float32\")\n        expected = layer(inputs)\n\n        def graph_fn(device):\n            @tf.function\n            def fn(x):\n                with tf.device(device):\n                    return layer(tf.identity(x))\n\n            return fn.get_concrete_function(tf.constant(inputs))\n\n        # Unknown, partially specified and fully specified devices.\n        for device in (None, \"/job:localhost\", \"/CPU:0\", \"/device:CPU:0\"):\n            outputs = graph_fn(device)(tf.constant(inputs))\n            self.assertAllClose(outputs, expected, rtol=1e-3, atol=1e-4)\n\n        # Tensors known to be on a GPU keep using the native data format.\n        # The graph is only traced, so no GPU is needed.\n        graph = graph_fn(\"/GPU:0\").graph\n        conv_ops = [op for op in graph.get_operations() if \"Conv3D\" == op.type]\n        self.assertLen(conv_ops, 1)\n        self.assertEqual(conv_ops[0].get_attr(\"data_format\"), b\"NCDHW\")\n\n    def test_conv_constraints(self):"
}
~~~

**Result 5**

~~~
Edited keras/src/layers/convolutional/conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q keras/src/layers/convolutional/conv_test.py -k "in_model or channels_first_t" 2>&1 | tail -60; pip list 2>/dev/null | grep -i "^torch\|^jax"
~~~

**Result 6**

~~~
exit code 0, 17.7s
        padding="valid",
        data_format=None,
        dilation_rate=1,
    ):
        def _conv():
            tf_data_format = _convert_data_format(data_format, len(inputs.shape))
            return tf.nn.convolution(
                inputs,
                kernel,
                strides,
                padding.upper(),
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
        if data_format == "channels_first" and len(inputs.shape) == 5:
            inputs = convert_to_tensor(inputs)
>           if inputs.device.split(":")[-2] == "CPU":
E           IndexError: list index out of range

keras/src/backend/tensorflow/nn.py:257: IndexError
=========================== short test summary info ============================
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_tf_graph_devices
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch0
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch1
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch2
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch3
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch4
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model0
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model10
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model12
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model14
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model2
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model20
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model22
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model24
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model26
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model32
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model34
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model36
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model38
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model44
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model46
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model8
=========== 22 failed, 44 passed, 1 skipped, 36 deselected in 12.65s ===========
jax                     0.4.30
jaxlib                  0.4.30

~~~

#### 7. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "        inputs = convert_to_tensor(inputs)\n        if inputs.device.split(\":\")[-2] == \"CPU\":\n            inputs",
 "new": "        # Tensorflow does not support `channels_first` 3D convolutions on CPU, so\n        # we need to transpose to `channels_last` format. In graph mode, the\n        # device is usually not assigned yet (`inputs.device` is empty), in\n        # which case we also transpose since that works on all devices.\n        inputs = convert_to_tensor(inputs)\n        device_type = tf.DeviceSpec.from_string(inputs.device).device_type\n        if device_type in (None, \"CPU\"):\n            inputs"
}
~~~

**Result 7**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/layers/convolutional keras/src/ops/nn_test.py keras/src/backend/tensorflow keras/src/export 2>&1 | tail -30; KERAS_BACKEND=jax python -m pytest -q keras/src/layers/convolutional/conv_test.py 2>&1 | tail -8; black --check keras/src/backend/tensorflow/nn.py keras/src/layers/convolutional/conv_test.py; git status --short; git diff keras/src/backend",
 "timeout_s": 1200
}
~~~

#### 9. bash

~~~
cd /testbed; cat > /tmp/issue.py <<'E'
import keras
import numpy as np
model_input = keras.Input(shape=(1, 10, 10, 10))
out1 = keras.layers.Conv3D(filters=3, kernel_size=3, padding='same', data_format='channels_first')(model_input)
out2 = keras.layers.GlobalAvgPool3D(data_format='channels_first')(out1)
out3 = keras.layers.Dense(1)(out2)
test_model = keras.Model(inputs=model_input, outputs=out3)
test_model.compile(optimizer='sgd', loss='mse', run_eagerly=False)
print("LOSS", test_model.train_on_batch(np.ones([8, 1, 10, 10, 10]), np.ones([8, 1])))
E
PYTHONPATH=/testbed python /tmp/issue.py 2>&1 | tail -3
~~~

**Result 8**

~~~
exit code 0, 74.5s
run_eagerly = True, jit_compile = False

    @parameterized.product(
        run_eagerly=(False, True), jit_compile=("auto", False, True)
    )
    def test_conv3d_channels_first_train_on_batch(
        self, run_eagerly, jit_compile
    ):
        if run_eagerly and jit_compile is True:
            self.skipTest("`jit_compile=True` requires `run_eagerly=False`.")
        if backend.backend() == "torch" and jit_compile is True:
            self.skipTest("`jit_compile=True` relies on `torch.compile`.")
        model_input = layers.Input(shape=(1, 10, 10, 10))
        out1 = layers.Conv3D(
            filters=3,
            kernel_size=3,
            padding="same",
            data_format="channels_first",
        )(model_input)
>       out2 = layers.GlobalAvgPool3D(data_format="channels_first")(out1)
E       AttributeError: module 'keras.src.layers' has no attribute 'GlobalAvgPool3D'

keras/src/layers/convolutional/conv_test.py:1128: AttributeError
=========================== short test summary info ============================
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch0
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch1
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch2
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch3
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch4
================== 5 failed, 690 passed, 91 skipped in 48.50s ==================
keras/src/layers/convolutional/conv_test.py:1128: AttributeError
=========================== short test summary info ============================
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch0
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch1
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch2
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch3
FAILED keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_channels_first_train_on_batch4
=================== 5 failed, 96 passed, 2 skipped in 16.88s ===================
/usr/bin/bash: line 1: black: command not found
 M keras/src/backend/tensorflow/nn.py
 M keras/src/layers/convolutional/conv_test.py
diff --git a/keras/src/backend/tensorflow/nn.py b/keras/src/backend/tensorflow/nn.py
index 3eef471f7..4430f2b46 100644
--- a/keras/src/backend/tensorflow/nn.py
+++ b/keras/src/backend/tensorflow/nn.py
@@ -253,8 +253,13 @@ def conv(
         # convolution is broken down into groups.
         return _conv_xla()
     if data_format == "channels_first" and len(inputs.shape) == 5:
+        # Tensorflow does not support `channels_first` 3D convolutions on CPU, so
+        # we need to transpose to `channels_last` format. In graph mode, the
+        # device is usually not assigned yet (`inputs.device` is empty), in
+        # which case we also transpose since that works on all devices.
         inputs = convert_to_tensor(inputs)
-        if inputs.device.split(":")[-2] == "CPU":
+        device_type = tf.DeviceSpec.from_string(inputs.device).device_type
+        if device_type in (None, "CPU"):
             inputs = tf.transpose(inputs, perm=(0, 2, 3, 4, 1))
             data_format = "channels_last"
             return tf.transpose(_conv(), perm=(0, 4, 1, 2, 3))

~~~

**Result 9**

~~~
exit code 0, 5.2s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 12:32:30.157968: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
LOSS 3.6562853

~~~

**Assistant**

~~~
The issue script now runs. The five remaining failures come from my test: `keras.src.layers` only exposes the full name `GlobalAveragePooling3D`.
~~~

#### 10. edit

~~~
{
 "path": "keras/src/layers/convolutional/conv_test.py",
 "old": "        out2 = layers.GlobalAvgPool3D(data_format=\"channels_first\")(out1)",
 "new": "        out2 = layers.GlobalAveragePooling3D(data_format=\"channels_first\")(out1)"
}
~~~

**Result 10**

~~~
Edited keras/src/layers/convolutional/conv_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b python -m pytest -q keras/src/layers/convolutional/conv_test.py 2>&1 | tail -15; done; git stash list; awk 'length>80' keras/src/backend/tensorflow/nn.py keras/src/layers/convolutional/conv_test.py; git status --short",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 47.9s
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model52 PASSED [ 88%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model53 PASSED [ 89%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model54 PASSED [ 90%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model55 PASSED [ 91%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model56 PASSED [ 92%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model57 PASSED [ 93%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model58 PASSED [ 94%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model59 PASSED [ 95%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model6 PASSED [ 96%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model7 PASSED [ 97%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model8 PASSED [ 98%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model9 PASSED [ 99%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv_constraints PASSED [100%]

======================= 102 passed, 1 skipped in 18.78s ========================
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model52 PASSED [ 88%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model53 PASSED [ 89%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model54 PASSED [ 90%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model55 PASSED [ 91%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model56 PASSED [ 92%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model57 PASSED [ 93%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model58 PASSED [ 94%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model59 PASSED [ 95%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model6 PASSED [ 96%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model7 PASSED [ 97%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model8 PASSED [ 98%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv3d_in_model9 PASSED [ 99%]
keras/src/layers/convolutional/conv_test.py::ConvCorrectnessTest::test_conv_constraints PASSED [100%]

======================= 101 passed, 2 skipped in 18.73s ========================
        # Tensorflow does not support `channels_first` 3D convolutions on CPU, so
 M keras/src/backend/tensorflow/nn.py
 M keras/src/layers/convolutional/conv_test.py

~~~

#### 12. edit

~~~
{
 "path": "keras/src/backend/tensorflow/nn.py",
 "old": "        # Tensorflow does not support `channels_first` 3D convolutions on CPU, so\n        # we need to transpose to `channels_last` format. In graph mode, the\n        # device is usually not assigned yet (`inputs.device` is empty), in\n        # which case we also transpose since that works on all devices.",
 "new": "        # Tensorflow does not support `channels_first` 3D convolutions on CPU,\n        # so we need to transpose to `channels_last` format. In graph mode, the\n        # device is usually not assigned yet (`inputs.device` is empty), in\n        # which case we also transpose since that works on all devices."
}
~~~

**Result 12**

~~~
Edited keras/src/backend/tensorflow/nn.py (1 replacement(s)).
~~~

#### 13. bash

~~~
cd /testbed; awk 'length>80' keras/src/backend/tensorflow/nn.py; python -m pytest -q keras/src/layers/convolutional/conv_test.py keras/src/ops/nn_test.py 2>&1 | tail -1
~~~

**Result 13**

~~~
exit code 0, 28.5s
======================= 338 passed, 5 skipped in 21.54s ========================

~~~

**Assistant**

~~~
The crash is fixed: the issue's script now trains with `run_eagerly=False`. I could only test on CPU, because this container has no GPU. The bug wasn't specific to GPUs, though, and I reproduced the same `IndexError` on CPU before the fix.

**Cause:** TensorFlow can't run `channels_first` 3D convolutions on CPU, so `conv()` checks the input's device and transposes when it is a CPU. In graph mode the device usually isn't assigned yet, so `inputs.device` is an empty string and splitting it failed.

**Fix (`keras/src/backend/tensorflow/nn.py`):** the device is now read with `tf.DeviceSpec.from_string(...)`, which copes with empty or partial names.
- **CPU or unknown device:** the input is transposed to `channels_last` and the result is transposed back. This works on any device, so graph mode is always safe.
- **Known non-CPU device:** the convolution still runs directly in `channels_first`, as before.

On a GPU in graph mode, the device is normally unknown, so the convolution now goes through the two extra transposes. I couldn't measure what that costs.

**Tests (`conv_test.py`):** these cover:
- the issue's model across eager and `jit_compile` settings
- `Conv3D` output against the NumPy reference, for different strides, padding, dilation, groups, data formats and unknown spatial sizes
- unknown, partial, CPU and GPU device names (the GPU case only checks the traced graph)

The convolution and `ops/nn` tests pass on TensorFlow, and `conv_test.py` also passes on JAX. The TensorFlow backend and export tests showed no failures with the fix either.

I left `Conv3DTranspose` alone: its existing tests already skip `channels_first` on CPU with TensorFlow as unsupported, and it doesn't use this device check.
~~~

Session completed.
