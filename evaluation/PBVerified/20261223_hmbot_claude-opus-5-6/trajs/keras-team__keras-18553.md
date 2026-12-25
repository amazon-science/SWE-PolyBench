# keras-team__keras-18553

Local evaluation result: resolved.

Submitted patch SHA-256: `b7921b1ca2325792814315e22f1502df38e97bb71335deec406c248b5d4b3465`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls; cat keras*/backend/torch/nn.py; python -c 'import keras_core; print(keras_core.__file__)'; cat ~/.keras/keras.json
~~~

**Result 1**

~~~
exit code 1, 0.3s
c8a5a8969 Update writing_a_custom_training_loop_in_jax.py (#18546)
9284cb998 Apply `backend.result_type` to `absolute`, `argmax`, `argmin`, `argsort`, `ceil`, `clip` and `dot` (#18548)
1427f1472 Fix issues with tensordot on torch backend (#18547)
LICENSE
README.md
benchmarks
codecov.yml
conftest.py
examples
guides
integration_tests
keras
keras.egg-info
pip_build.py
pyproject.toml
requirements-common.txt
requirements-cuda.txt
requirements.txt
setup.cfg
setup.py
shell
import numpy as np
import torch
import torch.nn.functional as tnn

from keras.backend import standardize_data_format
from keras.backend import standardize_dtype
from keras.backend.common.backend_utils import (
    compute_conv_transpose_padding_args_for_torch,
)
from keras.backend.config import epsilon
from keras.backend.torch.core import cast
from keras.backend.torch.core import convert_to_tensor
from keras.backend.torch.core import get_device
from keras.backend.torch.numpy import expand_dims
from keras.backend.torch.numpy import maximum
from keras.backend.torch.numpy import where
from keras.utils.argument_validation import standardize_tuple


def relu(x):
    x = convert_to_tensor(x)
    return tnn.relu(x)


def relu6(x):
    x = convert_to_tensor(x)
    return tnn.relu6(x)


def sigmoid(x):
    x = convert_to_tensor(x)
    return tnn.sigmoid(x)


def tanh(x):
    x = convert_to_tensor(x)
    return tnn.tanh(x)


def softplus(x):
    x = convert_to_tensor(x)
    return tnn.softplus(x)


def softsign(x):
    x = convert_to_tensor(x)
    return tnn.softsign(x)


def silu(x, beta=1.0):
    x = convert_to_tensor(x)
    return x * sigmoid(beta * x)


def log_sigmoid(x):
    x = convert_to_tensor(x)
    return tnn.logsigmoid(x)


def leaky_relu(x, negative_slope=0.2):
    x = convert_to_tensor(x)
    return tnn.leaky_relu(x, negative_slope=negative_slope)


def hard_sigmoid(x):
    x = convert_to_tensor(x)
    return tnn.hardsigmoid(x)


def elu(x, alpha=1.0):
    x = convert_to_tensor(x)
    return tnn.elu(x, alpha)


def selu(x):
    x = convert_to_tensor(x)
    return tnn.selu(x)


def gelu(x, approximate=True):
    # TODO: torch.nn.gelu expects string approximate of `"none"` or `"tanh"`
    x = convert_to_tensor(x)
    if approximate:
        return tnn.gelu(x, approximate="tanh")
    return tnn.gelu(x)


def softmax(x, axis=-1):
    x = convert_to_tensor(x)
    if axis is None:
        # Unlike numpy, PyTorch will handle axis=None as axis=-1.
        # We need this workaround for the reduction on every dim.
        output = torch.reshape(x, [-1])
        output = tnn.softmax(output, dim=-1)
        return torch.reshape(output, x.shape)
    return tnn.softmax(x, dim=axis)


def log_softmax(x, axis=-1):
    x = convert_to_tensor(x)
    if axis is None:
        # Unlike numpy, PyTorch will handle axis=None as axis=-1.
        # We need this workaround for the reduction on every dim.
        output = torch.reshape(x, [-1])
        output = tnn.log_softmax(output, dim=-1)
        return torch.reshape(output, x.shape)
    return tnn.log_softmax(x, dim=axis)


def _compute_padding_length(
    input_length, kernel_length, stride, dilation_rate=1
):
    """Compute padding length along one dimension."""
    if (input_length - 1) % stride == 0:
        total_padding_length = dilation_rate * (kernel_length - 1)
    else:
        total_padding_length = (
            dilation_rate * (kernel_length - 1) - (input_length - 1) % stride
        )
    left_padding = int(np.floor(total_padding_length / 2))
    right_padding = int(np.ceil(total_padding_length / 2))
    return (left_padding, right_padding)


def _apply_same_padding(
    inputs, kernel_size, strides, operation_type, dilation_rate=1
):
    spatial_shape = inputs.shape[2:]
    num_spatial_dims = len(spatial_shape)
    padding = ()

    for i in range(num_spatial_dims):
        if operation_type == "pooling":
            padding_size = _compute_padding_length(
                spatial_shape[i], kernel_size[i], strides[i]
            )
            mode = "replicate"
        else:
            dilation_rate = standardize_tuple(
                dilation_rate, num_spatial_dims, "dilation_rate"
            )
            padding_size = _compute_padding_length(
                spatial_shape[i], kernel_size[i], strides[i], dilation_rate[i]
            )
            mode = "constant"
        padding = padding_size + padding

    return tnn.pad(inputs, padding, mode=mode)


def _transpose_spatial_inputs(inputs):
    num_spatial_dims = inputs.ndim - 2
    # Torch pooling does not support `channels_last` format, so
    # we need to transpose to `channels_first` format.
    if num_spatial_dims == 1:
        inputs = torch.permute(inputs, (0, 2, 1))
    elif num_spatial_dims == 2:
        inputs = torch.permute(inputs, (0, 3, 1, 2))
    elif num_spatial_dims == 3:
        inputs = torch.permute(inputs, (0, 4, 1, 2, 3))
    else:
        raise ValueError(
            "Inputs must have ndim=3, 4 or 5, "
            "corresponding to 1D, 2D and 3D inputs. "
            f"Received input shape: {inputs.shape}."
        )
    return inputs


def _transpose_spatial_outputs(outputs):
    # Undo the tranpose in `_transpose_spatial_inputs`.
    num_spatial_dims = len(outputs.shape) - 2
    if num_spatial_dims == 1:
        outputs = torch.permute(outputs, (0, 2, 1))
    elif num_spatial_dims == 2:
        outputs = torch.permute(outputs, (0, 2, 3, 1))
    elif num_spatial_dims == 3:
        outputs = torch.permute(outputs, (0, 2, 3, 4, 1))
    return outputs


def _transpose_conv_kernel(kernel):
    # Torch requires conv kernel of format
    # `(out_channels, in_channels, spatial_dims)`, we need to transpose.
    num_spatial_dims = len(kernel.shape) - 2
    if num_spatial_dims == 1:
        kernel = torch.permute(kernel, (2, 1, 0))
    elif num_spatial_dims == 2:
        kernel = torch.permute(kernel, (3, 2, 0, 1))
    elif num_spatial_dims == 3:
        kernel = torch.permute(kernel, (4, 3, 0, 1, 2))
    retu
...[5159 characters omitted]...
eError(
            "The number of input channels must be evenly divisible by "
            f"kernel.shape[1]. Received: inputs.shape={inputs.shape}, "
            f"kernel.shape={kernel.shape}"
        )
    groups = channels // kernel_in_channels
    if num_spatial_dims == 1:
        outputs = tnn.conv1d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    elif num_spatial_dims == 2:
        outputs = tnn.conv2d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    elif num_spatial_dims == 3:
        outputs = tnn.conv3d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    else:
        raise ValueError(
            "Inputs to conv operation should have ndim=3, 4, or 5,"
            "corresponding to 1D, 2D and 3D inputs. Received input "
            f"shape: {inputs.shape}."
        )

    if data_format == "channels_last":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def depthwise_conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    kernel = convert_to_tensor(kernel)
    kernel = torch.reshape(
        kernel, kernel.shape[:-2] + (1, kernel.shape[-2] * kernel.shape[-1])
    )
    return conv(inputs, kernel, strides, padding, data_format, dilation_rate)


def separable_conv(
    inputs,
    depthwise_kernel,
    pointwise_kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    depthwise_conv_output = depthwise_conv(
        inputs,
        depthwise_kernel,
        strides,
        padding,
        data_format,
        dilation_rate,
    )
    return conv(
        depthwise_conv_output,
        pointwise_kernel,
        strides=1,
        padding="valid",
        data_format=data_format,
        dilation_rate=dilation_rate,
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
    inputs = convert_to_tensor(inputs)
    kernel = convert_to_tensor(kernel)
    num_spatial_dims = inputs.ndim - 2
    strides = standardize_tuple(strides, num_spatial_dims, "strides")

    data_format = standardize_data_format(data_format)
    (
        torch_padding,
        torch_output_padding,
    ) = compute_conv_transpose_padding_args_for_torch(
        input_shape=inputs.shape,
        kernel_shape=kernel.shape,
        strides=strides,
        padding=padding,
        output_padding=output_padding,
        dilation_rate=dilation_rate,
    )
    if data_format == "channels_last":
        inputs = _transpose_spatial_inputs(inputs)
    # Transpose kernel from keras format to torch format.
    kernel = _transpose_conv_kernel(kernel)
    kernel_spatial_shape = kernel.shape[2:]
    if isinstance(dilation_rate, int):
        dilation_rate = [dilation_rate] * len(kernel_spatial_shape)

    if num_spatial_dims == 1:
        outputs = tnn.conv_transpose1d(
            inputs,
            kernel,
            stride=strides,
            padding=torch_padding,
            output_padding=torch_output_padding,
            dilation=dilation_rate,
        )
    elif num_spatial_dims == 2:
        outputs = tnn.conv_transpose2d(
            inputs,
            kernel,
            stride=strides,
            padding=torch_padding,
            output_padding=torch_output_padding,
            dilation=dilation_rate,
        )
    elif num_spatial_dims == 3:
        outputs = tnn.conv_transpose3d(
            inputs,
            kernel,
            stride=strides,
            padding=torch_padding,
            output_padding=torch_output_padding,
            dilation=dilation_rate,
        )
    else:
        raise ValueError(
            "Inputs to conv transpose operation should have ndim=3, 4, or 5,"
            "corresponding to 1D, 2D and 3D inputs. Received input "
            f"shape: {inputs.shape}."
        )
    if data_format == "channels_last":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def one_hot(x, num_classes, axis=-1, dtype="float32"):
    # Axis is the output axis. By default, PyTorch, outputs to last axis.
    # If axis is not last, change output to axis and shift remaining elements.
    x = convert_to_tensor(x, dtype=torch.long)

    # Torch one_hot does not natively handle negative values, so we add some
    # manual handling for negatives in the input to one_hot by using max(x, 0).
    # The output will have some invalid results, so we set them back to 0 using
    # `where` afterwards.
    output = tnn.one_hot(maximum(x, 0), num_classes)
    output = where(expand_dims(x, axis=-1) >= 0, output, 0)
    output = convert_to_tensor(output, dtype=dtype)
    dims = output.dim()
    if axis != -1 and axis != dims:
        new_axes_order = list(range(dims))
        new_axes_order[axis] = -1  # Shifts output to axis positon
        # Shift remaining axes with offset by 1 since output moved to `axis`.
        for ax in range(axis + 1, dims):
            new_axes_order[ax] -= 1
        output = output.permute(new_axes_order)
    return output


def multi_hot(x, num_classes, axis=-1, dtype="float32"):
    reduction_axis = 1 if len(x.shape) > 1 else 0
    outputs = torch.amax(
        one_hot(cast(x, "int32"), num_classes, axis=axis, dtype=dtype),
        dim=reduction_axis,
    )
    return outputs


def categorical_crossentropy(target, output, from_logits=False, axis=-1):
    target = convert_to_tensor(target)
    output = convert_to_tensor(output)

    if target.shape != output.shape:
        raise ValueError(
            "Arguments `target` and `output` must have the same shape. "
            "Received: "
            f"target.shape={target.shape}, output.shape={output.shape}"
        )
    if len(target.shape) < 1:
        raise ValueError(
            "Arguments `target` and `output` must be at least rank 1. "
            "Received: "
            f"target.shape={target.shape}, output.shape={output.shape}"
        )

    if from_logits:
        log_prob = tnn.log_softmax(output, dim=axis)
    else:
        output = output / torch.sum(output, dim=axis, keepdim=True)
        output = torch.clip(output, epsilon(), 1.0 - epsilon())
        log_prob = torch.log(output)
    return -torch.sum(target * log_prob, dim=axis)


def sparse_categorical_crossentropy(target, output, from_logits=False, axis=-1):
    target = convert_to_tensor(target, dtype=torch.long)
    output = convert_to_tensor(output)

    if len(target.shape) == len(output.shape) and target.shape[-1] == 1:
        target = torch.squeeze(target, dim=-1)

    if len(output.shape) < 1:
        raise ValueError(
            "Argument `output` must be at least rank 1. "
            "Received: "
            f"output.shape={output.shape}"
        )
    if target.shape != output.shape[:-1]:
        raise ValueError(
            "Arguments `target` and `output` must have the same shape "
            "up until the last dimension: "
            f"target.shape={target.shape}, output.shape={output.shape}"
        )
    if from_logits:
        log_prob = tnn.log_softmax(output, dim=axis)
    else:
        output = output / torch.sum(output, dim=axis, keepdim=True)
        output = torch.clip(output, epsilon(), 1.0 - epsilon())
        log_prob = torch.log(output)
    target = one_hot(target, output.shape[axis], axis=axis)
    return -torch.sum(target * log_prob, dim=axis)


def binary_crossentropy(target, output, from_logits=False):
    target = convert_to_tensor(target)
    output = convert_to_tensor(output)

    if target.shape != output.shape:
        raise ValueError(
            "Arguments `target` and `output` must have the same shape. "
            "Received: "
            f"target.shape={target.shape}, output.shape={output.shape}"
        )
    # By default, PyTorch, does reduction of `sum` over all rows,
    # change reduction to `none` to keep dim
    if from_logits:
        return tnn.binary_cross_entropy_with_logits(
            output, target, reduction="none"
        )
    else:
        output = torch.clip(output, epsilon(), 1.0 - epsilon())
        return tnn.binary_cross_entropy(output, target, reduction="none")


def moments(x, axes, keepdims=False):
    x = convert_to_tensor(x)
    # The dynamic range of float16 is too limited for statistics. As a
    # workaround, we simply perform the operations on float32 and convert back
    # to float16
    need_cast = False
    ori_dtype = standardize_dtype(x.dtype)
    if ori_dtype == "float16":
        need_cast = True
        x = cast(x, "float32")

    mean = torch.mean(x, dim=axes, keepdim=True)

    # The variance is computed using $Var = E[|x|^2] - |E[x]|^2$, It is faster
    # but less numerically stable.
    # Note: stop_gradient does not change the gradient to the mean, because that
    # gradient is zero.
    variance = torch.mean(
        torch.square(x), dim=axes, keepdim=True
    ) - torch.square(mean.detach())

    if not keepdims:
        mean = torch.squeeze(mean, axes)
        variance = torch.squeeze(variance, axes)
    if need_cast:
        # avoid overflow and underflow when casting from float16 to float32
        mean = torch.clip(
            mean,
            torch.finfo(torch.float16).min,
            torch.finfo(torch.float16).max,
        )
        variance = torch.clip(
            variance,
            torch.finfo(torch.float16).min,
            torch.finfo(torch.float16).max,
        )
        mean = cast(mean, ori_dtype)
        variance = cast(variance, ori_dtype)
    return mean, variance
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'keras_core'
cat: /root/.keras/keras.json: No such file or directory

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "depthwise_conv\|separable_conv" --include=*.py . | grep -v "^./keras_core/applications"; grep -n "def test.*\(conv\|pool\)" -r keras_core --include=*_test.py
~~~

**Result 2**

~~~
exit code 2, 0.2s
./benchmarks/layer_benchmark/conv_benchmark.py:108:def benchmark_depthwise_conv1D(
./benchmarks/layer_benchmark/conv_benchmark.py:136:def benchmark_depthwise_conv2D(
./benchmarks/layer_benchmark/conv_benchmark.py:164:def benchmark_separable_conv1D(
./benchmarks/layer_benchmark/conv_benchmark.py:193:def benchmark_separable_conv2D(
./benchmarks/layer_benchmark/conv_benchmark.py:310:    "benchmark_depthwise_conv1D": benchmark_depthwise_conv1D,
./benchmarks/layer_benchmark/conv_benchmark.py:311:    "benchmark_depthwise_conv2D": benchmark_depthwise_conv2D,
./benchmarks/layer_benchmark/conv_benchmark.py:312:    "benchmark_separable_conv1D": benchmark_separable_conv1D,
./benchmarks/layer_benchmark/conv_benchmark.py:313:    "benchmark_separable_conv2D": benchmark_separable_conv2D,
./keras/ops/nn_test.py:169:    def test_depthwise_conv(self):
./keras/ops/nn_test.py:174:            knn.depthwise_conv(inputs_1d, kernel, 1, padding="valid").shape,
./keras/ops/nn_test.py:178:            knn.depthwise_conv(inputs_1d, kernel, (1,), padding="same").shape,
./keras/ops/nn_test.py:182:            knn.depthwise_conv(inputs_1d, kernel, 2, dilation_rate=2).shape,
./keras/ops/nn_test.py:190:            knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid").shape,
./keras/ops/nn_test.py:194:            knn.depthwise_conv(inputs_2d, kernel, (1, 2), padding="same").shape,
./keras/ops/nn_test.py:198:            knn.depthwise_conv(inputs_2d, kernel, 2, dilation_rate=2).shape,
./keras/ops/nn_test.py:202:            knn.depthwise_conv(
./keras/ops/nn_test.py:208:    def test_separable_conv(self):
./keras/ops/nn_test.py:214:            knn.separable_conv(
./keras/ops/nn_test.py:220:            knn.separable_conv(
./keras/ops/nn_test.py:226:            knn.separable_conv(
./keras/ops/nn_test.py:237:            knn.separable_conv(
./keras/ops/nn_test.py:243:            knn.separable_conv(
./keras/ops/nn_test.py:249:            knn.separable_conv(
./keras/ops/nn_test.py:454:    def test_depthwise_conv(self):
./keras/ops/nn_test.py:459:            knn.depthwise_conv(inputs_1d, kernel, 1, padding="valid").shape,
./keras/ops/nn_test.py:463:            knn.depthwise_conv(inputs_1d, kernel, (1,), padding="same").shape,
./keras/ops/nn_test.py:467:            knn.depthwise_conv(inputs_1d, kernel, 2, dilation_rate=2).shape,
./keras/ops/nn_test.py:475:            knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid").shape,
./keras/ops/nn_test.py:479:            knn.depthwise_conv(inputs_2d, kernel, (1, 2), padding="same").shape,
./keras/ops/nn_test.py:483:            knn.depthwise_conv(inputs_2d, kernel, 2, dilation_rate=2).shape,
./keras/ops/nn_test.py:487:            knn.depthwise_conv(
./keras/ops/nn_test.py:493:    def test_separable_conv(self):
./keras/ops/nn_test.py:499:            knn.separable_conv(
./keras/ops/nn_test.py:505:            knn.separable_conv(
./keras/ops/nn_test.py:511:            knn.separable_conv(
./keras/ops/nn_test.py:522:            knn.separable_conv(
./keras/ops/nn_test.py:528:            knn.separable_conv(
./keras/ops/nn_test.py:534:            knn.separable_conv(
./keras/ops/nn_test.py:922:    def test_depthwise_conv_2d(self):
./keras/ops/nn_test.py:926:        outputs = knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid")
./keras/ops/nn_test.py:927:        expected = tf.nn.depthwise_conv2d(
./keras/ops/nn_test.py:932:        outputs = knn.depthwise_conv(inputs_2d, kernel, (1, 1), padding="valid")
./keras/ops/nn_test.py:933:        expected = tf.nn.depthwise_conv2d(
./keras/ops/nn_test.py:938:        outputs = knn.depthwise_conv(inputs_2d, kernel, (2, 2), padding="same")
./keras/ops/nn_test.py:939:        expected = tf.nn.depthwise_conv2d(
./keras/ops/nn_test.py:944:        outputs = knn.depthwise_conv(
./keras/ops/nn_test.py:947:        expected = tf.nn.depthwise_conv2d(
./keras/ops/nn_test.py:952:    def test_separable_conv_2d(self):
./keras/ops/nn_test.py:958:        outputs = knn.separable_conv(
./keras/ops/nn_test.py:961:        expected = tf.nn.separable_conv2d(
./keras/ops/nn_test.py:970:        outputs = knn.separable_conv(
./keras/ops/nn_test.py:977:        expected = tf.nn.separable_conv2d(
./keras/ops/nn_test.py:986:        outputs = knn.separable_conv(
./keras/ops/nn_test.py:989:        expected = tf.nn.separable_conv2d(
./keras/ops/nn_test.py:998:        outputs = knn.separable_conv(
./keras/ops/nn_test.py:1006:        expected = tf.nn.separable_conv2d(
./keras/ops/nn.py:868:        return backend.nn.depthwise_conv(
./keras/ops/nn.py:892:        "keras.ops.depthwise_conv",
./keras/ops/nn.py:893:        "keras.ops.nn.depthwise_conv",
./keras/ops/nn.py:896:def depthwise_conv(
./keras/ops/nn.py:945:    return backend.nn.depthwise_conv(
./keras/ops/nn.py:970:        return backend.nn.separable_conv(
./keras/ops/nn.py:982:            depthwise_conv(
./keras/ops/nn.py:1000:        "keras.ops.separable_conv",
./keras/ops/nn.py:1001:        "keras.ops.nn.separable_conv",
./keras/ops/nn.py:1004:def separable_conv(
./keras/ops/nn.py:1015:    This ops supports 1D and 2D separable convolution. `separable_conv` is
./keras/ops/nn.py:1061:    return backend.nn.separable_conv(
./keras/layers/__init__.py:17:from keras.layers.convolutional.depthwise_conv1d import DepthwiseConv1D
./keras/layers/__init__.py:18:from keras.layers.convolutional.depthwise_conv2d import DepthwiseConv2D
./keras/layers/__init__.py:19:from keras.layers.convolutional.separable_conv1d import SeparableConv1D
./keras/layers/__init__.py:20:from keras.layers.convolutional.separable_conv2d import SeparableConv2D
./keras/layers/convolutional/separable_conv2d.py:2:from keras.layers.convolutional.base_separable_conv import BaseSeparableConv
./keras/layers/convolutional/separable_conv2d.py:86:        `activation(separable_conv2d(inputs, kernel) + bias)`.
./keras/layers/convolutional/depthwise_conv1d.py:2:from keras.layers.convolutional.base_depthwise_conv import BaseDepthwiseConv
./keras/layers/convolutional/depthwise_conv1d.py:85:        `activation(depthwise_conv1d(inputs, kernel) + bias)`.
./keras/layers/convolutional/base_separable_conv.py:220:        outputs = ops.separable_conv(
./keras/layers/convolutional/depthwise_conv_test.py:18:def np_depthwise_conv1d(
./keras/layers/convolutional/depthwise_conv_test.py:89:def np_depthwise_conv2d(
./keras/layers/convolutional/depthwise_conv_test.py:203:    def test_depthwise_conv1d_basic(
./keras/layers/convolutional/depthwise_conv_test.py:265:    def test_depthwise_conv2d_basic(
./keras/layers/convolutional/depthwise_conv_test.py:346:    def test_depthwise_conv1d(
./keras/layers/convolutional/depthwise_conv_test.py:374:        expected = np_depthwise_conv1d(
./keras/layers/convolutional/depthwise_conv_test.py:411:    def test_depthwise_conv2d(
./keras/layers/convolutional/depthwise_conv_test.py:439:        expected = np_depthwise_conv2d(
./keras/layers/convolutional/base_depthwise_conv.py:204:        outputs = ops.depthwise_conv(
./keras/layers/convolutional/depthwise_conv2d.py:2:from keras.layers.convolutional.base_depthwise_conv import BaseDepthwiseConv
./keras/layers/convolutional/depthwise_conv2d.py:85:        `activation(depthwise_conv2d(inputs, kernel) + bias)`.
./keras/layers/convolutional/separable_conv_test.py:9:from keras.layers.convolutional.depthwise_conv_test import np_depthwise_conv1d
./keras/layers/convolutional/separable_conv_test.py:10:from keras.layers.convolutional.depthwise_conv_test import np_depthwise_conv2d
./keras/layers/convolutional/separable_conv_test.py:50:    def test_separable_conv1d_basic(
./keras/layers/convolutional/separable_conv_test.py:117:    def test_separable_conv2d_basic(
./keras/layers/convolutional/separable_conv_test.py:213:    def test_separable_conv1d(
./keras/layers/convolutional/separable_conv_test.py:248:        expected_depthwise = np_depthwise_conv1d(
./keras/layers/convolutional/separable_conv_test.py:300:    def test_separable_conv2d(
./keras/layers/convolutional/separable_conv_test.py:335:        expected_depthwise = np_depthwise_conv2d(
./keras/layers/convolutional/separable_conv1d.py:2:from keras.layers.convolutional.base_separable_conv import BaseSeparableConv
./keras/layers/convolutional/separable_conv1d.py:86:        `activation(separable_conv1d(inputs, kernel) + bias)`.
./keras/applications/mobilenet.py:191:    x = _depthwise_conv_block(x, 64, alpha, depth_multiplier, block_id=1)
./keras/applications/mobilenet.py:193:    x = _depthwise_conv_block(
./keras/applications/mobilenet.py:196:    x = _depthwise_conv_block(x, 128, alpha, depth_multiplier, block_id=3)
./keras/applications/mobilenet.py:198:    x = _depthwise_conv_block(
./keras/applications/mobilenet.py:201:    x = _depthwise_conv_block(x, 256, alpha, depth_multiplier, block_id=5)
./keras/applications/mobilenet.py:203:    x = _depthwise_conv_block(
./keras/applications/mobilenet.py:206:    x = _depthwise_conv_block(x, 512, alpha, depth_multiplier, block_id=7)
./keras/applications/mobilenet.py:207:    x = _depthwise_conv_block(x, 512, alpha, depth_multiplier, block_id=8)
./keras/applications/mobilenet.py:208:    x = _depthwise_conv_block(x, 512, alpha, depth_multiplier, block_id=9)
./keras/applications/mobilenet.py:209:    x = _depthwise_conv_block(x, 512, alpha, depth_multiplier, block_id=10)
./keras/applications/mobilenet.py:210:    x = _depthwise_conv_block(x, 512, alpha, depth_multiplier, block_id=11)
./keras/applications/mobilenet.py:212:    x = _depthwise_conv_block(
./keras/applications/mobilenet.py:215:    x = _depthwise_conv_block(x, 1024, alpha, depth_multiplier, block_id=13)
./keras/applications/mobilenet.py:326:def _depthwise_conv_block(
./keras/applications/nasnet.py:489:def _separable_conv_block(
./keras/applications/nasnet.py:506:    with backend.name_scope(f"separable_conv_block_{block_id}"):
./keras/applications/nasnet.py:511:                name=f"separable_conv_1_pad_{block_id}",
./keras/applications/nasnet.py:520:            name=f"separable_conv_1_{block_id}",
./keras/applications/nasnet.py:528:            name=f"separable_conv_1_bn_{block_id}",
./keras/applications/nasnet.py:534:            name=f"separable_conv_2_{block_id}",
./keras/applications/nasnet.py:542:            name=f"separable_conv_2_bn_{block_id}",
./keras/applications/nasnet.py:669:            x1_1 = _separable_conv_block(
./keras/applications/nasnet.py:675:            x1_2 = _separable_conv_block(
./keras/applications/nasnet.py:681:            x2_1 = _separable_conv_block(
./keras/applications/nasnet.py:684:            x2_2 = _separable_conv_block(
./keras/applications/nasnet.py:714:            x5 = _separable_conv_block(
./keras/applications/nasnet.py:766:            x1_1 = _separable_conv_block(
./keras/applications/nasnet.py:773:            x1_2 = _separable_conv_block(
./keras/applications/nasnet.py:789:            x2_2 = _separable_conv_block(
./keras/applications/nasnet.py:805:            x3_2 = _separable_conv_block(
./keras/applications/nasnet.py:824:            x5_1 = _separable_conv_block(
./keras/applications/efficientnet_v2.py:732:    """Fuses the proj conv1x1 and depthwise_conv into a conv2d."""
./keras/applications/convnext.py:256:            name=name + "_depthwise_conv",
./keras/legacy/backend.py:754:@keras_export("keras._legacy.backend.depthwise_conv2d")
./keras/legacy/backend.py:755:def depthwise_conv2d(
./keras/legacy/backend.py:776:    x = tf.nn.depthwise_conv2d(
./keras/legacy/backend.py:1837:@keras_export("keras._legacy.backend.separable_conv2d")
./keras/legacy/backend.py:1838:def separable_conv2d(
./keras/legacy/backend.py:1864:    x = tf.nn.separable_conv2d(
./keras/backend/jax/nn.py:281:def depthwise_conv(
./keras/backend/jax/nn.py:326:def separable_conv(
./keras/backend/jax/nn.py:336:    depthwise_conv_output = depthwise_conv(
./keras/backend/jax/nn.py:345:        depthwise_conv_output,
./keras/backend/numpy/nn.py:290:def depthwise_conv(
./keras/backend/numpy/nn.py:337:def separable_conv(
./keras/backend/numpy/nn.py:347:    depthwise_conv_output = depthwise_conv(
./keras/backend/numpy/nn.py:356:        depthwise_conv_output,
./keras/backend/tensorflow/nn.py:253:def depthwise_conv(
./keras/backend/tensorflow/nn.py:268:    # Because we use `tf.nn.depthwise_conv2d` for both 1D and 2D convs, we set
./keras/backend/tensorflow/nn.py:289:        outputs = tf.nn.depthwise_conv2d(
./keras/backend/tensorflow/nn.py:305:    return tf.nn.depthwise_conv2d(
./keras/backend/tensorflow/nn.py:315:def separable_conv(
./keras/backend/tensorflow/nn.py:331:    # Because we use `tf.nn.separable_conv2d` for both 1D and 2D convs, we set
./keras/backend/tensorflow/nn.py:352:        outputs = tf.nn.separable_conv2d(
./keras/backend/tensorflow/nn.py:367:    return tf.nn.separable_conv2d(
./keras/backend/torch/nn.py:393:def depthwise_conv(
./keras/backend/torch/nn.py:408:def separable_conv(
./keras/backend/torch/nn.py:417:    depthwise_conv_output = depthwise_conv(
./keras/backend/torch/nn.py:426:        depthwise_conv_output,
/usr/bin/grep: keras_core: No such file or directory

~~~

#### 3. bash

~~~
cd /testbed; sed -n 185,392p keras/backend/torch/nn.py; grep -n "padding" keras/backend/common/backend_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
    num_spatial_dims = len(kernel.shape) - 2
    if num_spatial_dims == 1:
        kernel = torch.permute(kernel, (2, 1, 0))
    elif num_spatial_dims == 2:
        kernel = torch.permute(kernel, (3, 2, 0, 1))
    elif num_spatial_dims == 3:
        kernel = torch.permute(kernel, (4, 3, 0, 1, 2))
    return kernel


def max_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    inputs = convert_to_tensor(inputs)
    num_spatial_dims = inputs.ndim - 2
    pool_size = standardize_tuple(pool_size, num_spatial_dims, "pool_size")
    if strides is None:
        strides = pool_size
    else:
        strides = standardize_tuple(strides, num_spatial_dims, "strides")

    data_format = standardize_data_format(data_format)
    if data_format == "channels_last":
        inputs = _transpose_spatial_inputs(inputs)

    if padding == "same":
        # Torch does not natively support `"same"` padding, we need to manually
        # apply the right amount of padding to `inputs`.
        inputs = _apply_same_padding(
            inputs, pool_size, strides, operation_type="pooling"
        )

    device = get_device()
    # Torch max pooling ops do not support symbolic tensors.
    # Create a real tensor to execute the ops.
    if device == "meta":
        inputs = torch.empty(
            size=inputs.shape, dtype=inputs.dtype, device="cpu"
        )

    if num_spatial_dims == 1:
        outputs = tnn.max_pool1d(inputs, kernel_size=pool_size, stride=strides)
    elif num_spatial_dims == 2:
        outputs = tnn.max_pool2d(inputs, kernel_size=pool_size, stride=strides)
    elif num_spatial_dims == 3:
        outputs = tnn.max_pool3d(inputs, kernel_size=pool_size, stride=strides)
    else:
        raise ValueError(
            "Inputs to pooling op must have ndim=3, 4 or 5, "
            "corresponding to 1D, 2D and 3D inputs. "
            f"Received input shape: {inputs.shape}."
        )

    outputs = outputs.to(device)
    if data_format == "channels_last":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def average_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    inputs = convert_to_tensor(inputs)
    num_spatial_dims = inputs.ndim - 2
    pool_size = standardize_tuple(pool_size, num_spatial_dims, "pool_size")
    if strides is None:
        strides = pool_size
    else:
        strides = standardize_tuple(strides, num_spatial_dims, "strides")

    data_format = standardize_data_format(data_format)
    if data_format == "channels_last":
        inputs = _transpose_spatial_inputs(inputs)
    padding_value = 0
    if padding == "same":
        spatial_shape = inputs.shape[2:]
        num_spatial_dims = len(spatial_shape)
        padding_value = []
        uneven_padding = []

        for i in range(num_spatial_dims):
            padding_size = _compute_padding_length(
                spatial_shape[i], pool_size[i], strides[i]
            )
            # Torch only supports even padding on each dim, to replicate the
            # behavior of "same" padding of `tf.keras` as much as possible,
            # we need to pad evenly using the shorter padding.
            padding_value.append(padding_size[0])
            if padding_size[0] != padding_size[1]:
                # Handle unequal padding.
                # `torch.nn.pad` sets padding value in the reverse order.
                uneven_padding = [0, 1] + uneven_padding
        inputs = tnn.pad(inputs, uneven_padding)

    if num_spatial_dims == 1:
        outputs = tnn.avg_pool1d(
            inputs,
            kernel_size=pool_size,
            stride=strides,
            padding=padding_value,
            count_include_pad=False,
        )
    elif num_spatial_dims == 2:
        outputs = tnn.avg_pool2d(
            inputs,
            kernel_size=pool_size,
            stride=strides,
            padding=padding_value,
            count_include_pad=False,
        )
    elif num_spatial_dims == 3:
        outputs = tnn.avg_pool3d(
            inputs,
            kernel_size=pool_size,
            stride=strides,
            padding=padding_value,
            count_include_pad=False,
        )
    else:
        raise ValueError(
            "Inputs to pooling op must have ndim=3, 4 or 5, "
            "corresponding to 1D, 2D and 3D inputs. "
            f"Received input shape: {inputs.shape}."
        )
    if data_format == "channels_last":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


def conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    inputs = convert_to_tensor(inputs)
    kernel = convert_to_tensor(kernel)
    num_spatial_dims = inputs.ndim - 2
    strides = standardize_tuple(strides, num_spatial_dims, "strides")

    data_format = standardize_data_format(data_format)
    if data_format == "channels_last":
        inputs = _transpose_spatial_inputs(inputs)
    # Transpose kernel from keras format to torch format.
    kernel = _transpose_conv_kernel(kernel)
    if padding == "same":
        inputs = _apply_same_padding(
            inputs,
            kernel.shape[2:],
            strides,
            operation_type="conv",
            dilation_rate=dilation_rate,
        )
    channels = inputs.shape[1]
    kernel_in_channels = kernel.shape[1]
    if channels % kernel_in_channels > 0:
        raise ValueError(
            "The number of input channels must be evenly divisible by "
            f"kernel.shape[1]. Received: inputs.shape={inputs.shape}, "
            f"kernel.shape={kernel.shape}"
        )
    groups = channels // kernel_in_channels
    if num_spatial_dims == 1:
        outputs = tnn.conv1d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    elif num_spatial_dims == 2:
        outputs = tnn.conv2d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    elif num_spatial_dims == 3:
        outputs = tnn.conv3d(
            inputs,
            kernel,
            stride=strides,
            dilation=dilation_rate,
            groups=groups,
        )
    else:
        raise ValueError(
            "Inputs to conv operation should have ndim=3, 4, or 5,"
            "corresponding to 1D, 2D and 3D inputs. Received input "
            f"shape: {inputs.shape}."
        )

    if data_format == "channels_last":
        outputs = _transpose_spatial_outputs(outputs)
    return outputs


4:def _convert_conv_tranpose_padding_args_from_keras_to_jax(
5:    kernel_size, stride, dilation_rate, padding, output_padding
7:    """Convert the padding arguments from Keras to the ones used by JAX.
10:    In Keras, the `padding` argument determines a base shape, to which
11:    `output_padding` is added on the right. If `output_padding` is None, it will
15:    assert padding.lower() in {"valid", "same"}
18:    if padding.lower() == "valid":
19:        # If output_padding is None, we fill it so that the shape of the ouput
21:        output_padding = (
23:            if output_padding is None
24:            else output_padding
27:        right_pad = kernel_size - 1 + output_padding
30:        if output_padding is None:
31:            # When output_padding is None, we want the shape of the ouput to
32:            # be `input * s`, therefore a total padding of
36:            # When output_padding is filled, we want the shape of the ouput to
37:            # be `(input-1)*stride + kernel_size%2 + output_padding`
38:            pad_len = kernel_size + kernel_size % 2 - 2 + output_padding
45:def _convert_conv_tranpose_padding_args_from_keras_to_torch(
46:    kernel_size, stride, dilation_rate, padding, output_padding
48:    """Convert the padding arguments from Keras to the ones used by Torch.
50:    then removes `torch_padding` from both sides, and adds
51:    `torch_output_padding` on the right.
52:    Because in Torch the output_padding can only be added to the right,
54:    the case when both the Torch padding and output_padding values are stricly
57:    assert padding.lower() in {"valid", "same"}
61:    if padding.lower() == "valid":
62:        # If output_padding is None, we fill it so that the shape of the ouput
64:        output_padding = (
66:            if output_padding is None
67:            else output_padding
69:        torch_padding = 0
70:        torch_output_padding = output_padding
73:        # When output_padding is None, we want the shape of the ouput to be
75:        output_padding = (
77:            if output_padding is None
78:            else output_padding
80:        torch_padding = max(
81:            -((kernel_size % 2 - kernel_size + output_padding) // 2), 0
83:        torch_output_padding = (
84:            2 * torch_padding + kernel_size % 2 - kernel_size + output_padding
87:    if torch_padding > 0 and torch_output_padding > 0:
92:            f"padding={padding}, output_padding={output_padding}."
95:    if torch_output_padding >= stride:
97:            f"The padding arguments (padding={padding}) and "
98:            f"output_padding={output_padding}) lead to a Torch "
99:            f"output_padding ({torch_output_padding}) that is greater than "
101:            f"padding arguments, kernel or stride, or run on another backend. "
104:    return torch_padding, torch_output_padding
107:def compute_conv_transpose_padding_args_for_jax(
111:    padding,
112:    output_padding,
118:    jax_padding = []
120:        output_padding_i = (
121:            output_padding
122:            if output_padding is None or isinstance(output_padding, int)
123:            else output_padding[i]
134:        ) = _convert_conv_tranpose_padding_args_from_keras_to_jax(
138:            padding=padding,
139:            output_padding=output_padding_i,
141:        jax_padding.append((pad_left, pad_right))
143:    return jax_padding
146:def compute_conv_transpose_padding_args_for_torch(
150:    padding,
151:    output_padding,
157:    torch_paddings = []
158:    torch_output_paddings = []
160:        output_padding_i = (
161:            output_padding
162:            if output_padding is None or isinstance(output_padding, int)
163:            else output_padding[i]
172:            torch_padding,
173:            torch_output_padding,
174:        ) = _convert_conv_tranpose_padding_args_from_keras_to_torch(
178:            padding=padding,
179:            output_padding=output_padding_i,
181:        torch_paddings.append(torch_padding)
182:        torch_output_paddings.append(torch_output_padding)
184:    return torch_paddings, torch_output_paddings
187:def _get_output_shape_given_tf_padding(
188:    input_size, kernel_size, strides, padding, output_padding, dilation_rate
193:    assert padding.lower() in {"valid", "same"}
197:    if padding.lower() == "valid":
198:        output_padding = (
200:            if output_padding is None
201:            else output_padding
203:        return (input_size - 1) * strides + kernel_size + output_padding
206:        if output_padding is None:
209:            return (input_size - 1) * strides + kernel_size % 2 + output_padding
217:    padding,
218:    output_padding=None,
225:    if isinstance(output_padding, int):
226:        output_padding = (output_padding,) * len(kernel_spatial_shape)
239:        current_output_padding = (
240:            None if output_padding is None else output_padding[i]
243:        shape_i = _get_output_shape_given_tf_padding(
247:            padding=padding,
248:            output_padding=current_output_padding,

~~~

#### 4. bash

~~~
cd /testbed; sed -n 95,430p keras/backend/tensorflow/nn.py
~~~

**Result 4**

~~~
exit code 0, 0.1s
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
    # Undo the tranpose in `_transpose_spatial_inputs`.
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
    data_format = standardize_data_format(data_format)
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
    data_format = standardize_data_format(data_format)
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

    data_format = standardize_data_format(data_format)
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
    data_format = standardize_data_format(data_format)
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
    data_format = standardize_data_format(data_format)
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
    data_format = standardize_data_format(data_format)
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


def one_hot(x, num_classes, axis=-1, dtype="float32"):
    return tf.one_hot(x, num_classes, axis=axis, dtype=dtype)


def multi_hot(x, num_classes, axis=-1, dtype="float32"):
    reduction_axis = 1 if len(x.shape) > 1 else 0
    outputs = tf.reduce_max(
        one_hot(cast(x, "int32"), num_classes, axis=axis, dtype=dtype),
        axis=reduction_axis,
    )
    return outputs



~~~

#### 5. bash

~~~
cd /testbed; sed -n 90,430p keras/backend/numpy/nn.py
~~~

**Result 5**

~~~
exit code 0, 0.1s

def log_softmax(x, axis=None):
    max_x = np.max(x, axis=axis, keepdims=True)
    logsumexp = np.log(np.exp(x - max_x).sum(axis=axis, keepdims=True))
    return x - max_x - logsumexp


def _convert_to_spatial_operand(
    x,
    num_spatial_dims,
    data_format="channels_last",
    include_batch_and_channels=True,
):
    # Helper function that converts an operand to a spatial operand.
    x = (x,) * num_spatial_dims if isinstance(x, int) else x
    if not include_batch_and_channels:
        return x
    if data_format == "channels_last":
        x = (1,) + x + (1,)
    else:
        x = (1,) + (1,) + x
    return x


def _pool(
    inputs,
    initial_value,
    reduce_fn,
    pool_size,
    strides=None,
    padding="valid",
):
    """Helper function to define pooling functions.

    Args:
        inputs: input data of shape `N+2`.
        initial_value: the initial value for the reduction.
        reduce_fn: a reduce function of the form `(T, T) -> T`.
        pool_size: a sequence of `N` integers, representing the window size to
            reduce over.
        strides: a sequence of `N` integers, representing the inter-window
            strides (default: `(1, ..., 1)`).
        padding: either the string `same` or `valid`.

    Returns:
        The output of the reduction for each window slice.
    """
    if padding not in ("same", "valid"):
        raise ValueError(
            f"Invalid padding '{padding}', must be 'same' or 'valid'."
        )
    padding = padding.upper()
    return np.array(
        lax.reduce_window(
            inputs,
            initial_value,
            reduce_fn,
            pool_size,
            strides,
            padding,
        )
    )


def max_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    pool_size = _convert_to_spatial_operand(
        pool_size, num_spatial_dims, data_format
    )
    strides = pool_size if strides is None else strides
    strides = _convert_to_spatial_operand(
        strides, num_spatial_dims, data_format
    )
    return _pool(inputs, -jnp.inf, lax.max, pool_size, strides, padding)


def average_pool(
    inputs,
    pool_size,
    strides,
    padding,
    data_format=None,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    pool_size = _convert_to_spatial_operand(
        pool_size, num_spatial_dims, data_format
    )
    strides = pool_size if strides is None else strides
    strides = _convert_to_spatial_operand(
        strides, num_spatial_dims, data_format
    )

    pooled = _pool(inputs, 0.0, lax.add, pool_size, strides, padding)
    if padding == "valid":
        # Avoid the extra reduce_window.
        return pooled / np.prod(pool_size)
    else:
        # Count the number of valid entries at each input point, then use that
        # for computing average. Assumes that any two arrays of same shape will
        # be padded the same. Avoid broadcasting on axis where pooling is
        # skipped.
        shape = [
            (a if b != 1 else 1) for (a, b) in zip(inputs.shape, pool_size)
        ]
        window_counts = _pool(
            jnp.ones(shape, inputs.dtype),
            0.0,
            lax.add,
            pool_size,
            strides,
            padding,
        )
        return pooled / window_counts


def _convert_to_lax_conv_dimension_numbers(
    num_spatial_dims,
    data_format="channels_last",
    transpose=False,
):
    """Create a `lax.ConvDimensionNumbers` for the given inputs."""
    num_dims = num_spatial_dims + 2

    if data_format == "channels_last":
        spatial_dims = tuple(range(1, num_dims - 1))
        inputs_dn = (0, num_dims - 1) + spatial_dims
    else:
        spatial_dims = tuple(range(2, num_dims))
        inputs_dn = (0, 1) + spatial_dims

    if transpose:
        kernel_dn = (num_dims - 2, num_dims - 1) + tuple(range(num_dims - 2))
    else:
        kernel_dn = (num_dims - 1, num_dims - 2) + tuple(range(num_dims - 2))

    return lax.ConvDimensionNumbers(
        lhs_spec=inputs_dn, rhs_spec=kernel_dn, out_spec=inputs_dn
    )


def conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    if data_format == "channels_last":
        channels = inputs.shape[-1]
    else:
        channels = inputs.shape[1]
    kernel_in_channels = kernel.shape[-2]
    if channels % kernel_in_channels > 0:
        raise ValueError(
            "The number of input channels must be evenly divisible by "
            f"kernel's in_channels. Received input channels {channels} and "
            f"kernel in_channels {kernel_in_channels}. "
        )
    feature_group_count = channels // kernel_in_channels
    return np.array(
        jax.lax.conv_general_dilated(
            inputs,
            kernel if is_tensor(kernel) else kernel.numpy(),
            strides,
            padding,
            rhs_dilation=dilation_rate,
            dimension_numbers=dimension_numbers,
            feature_group_count=feature_group_count,
        )
    )


def depthwise_conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    feature_group_count = (
        inputs.shape[-1] if data_format == "channels_last" else inputs.shape[1]
    )
    kernel = jnp.reshape(
        kernel if is_tensor(kernel) else kernel.numpy(),
        kernel.shape[:-2] + (1, feature_group_count * kernel.shape[-1]),
    )
    return np.array(
        jax.lax.conv_general_dilated(
            inputs,
            kernel,
            strides,
            padding,
            rhs_dilation=dilation_rate,
            dimension_numbers=dimension_numbers,
            feature_group_count=feature_group_count,
        )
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
    data_format = standardize_data_format(data_format)
    depthwise_conv_output = depthwise_conv(
        inputs,
        depthwise_kernel,
        strides,
        padding,
        data_format,
        dilation_rate,
    )
    return conv(
        depthwise_conv_output,
        pointwise_kernel,
        strides=1,
        padding="valid",
        data_format=data_format,
        dilation_rate=dilation_rate,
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
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    padding_values = compute_conv_transpose_padding_args_for_jax(
        input_shape=inputs.shape,
        kernel_shape=kernel.shape,
        strides=strides,
        padding=padding,
        output_padding=output_padding,
        dilation_rate=dilation_rate,
    )
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )

    return np.array(
        jax.lax.conv_transpose(
            inputs,
            kernel if is_tensor(kernel) else kernel.numpy(),
            strides,
            padding=padding_values,
            rhs_dilation=dilation_rate,
            dimension_numbers=dimension_numbers,
            transpose_kernel=True,
        )
    )


def one_hot(x, num_classes, axis=-1, dtype="float32"):
    input_shape = x.shape

    # Shrink the last dimension if the shape is (..., 1).
    if input_shape and input_shape[-1] == 1 and len(input_shape) > 1:
        input_shape = tuple(input_shape[:-1])

    x = x.reshape(-1)
    if not num_classes:
        num_classes = np.max(x) + 1

    batch_size = x.shape[0]
    categorical = np.zeros((batch_size, num_classes), dtype=dtype)
    valid_indices = x >= 0
    categorical[np.arange(batch_size)[valid_indices], x[valid_indices]] = 1


~~~

#### 6. bash

~~~
cd /testbed; sed -n 95,420p keras/backend/jax/nn.py
~~~

**Result 6**

~~~
exit code 0, 0.1s
    data_format="channels_last",
    include_batch_and_channels=True,
):
    # Helper function that converts an operand to a spatial operand.
    x = (x,) * num_spatial_dims if isinstance(x, int) else x
    if not include_batch_and_channels:
        return x
    if data_format == "channels_last":
        x = (1,) + x + (1,)
    else:
        x = (1,) + (1,) + x
    return x


def _pool(
    inputs,
    initial_value,
    reduce_fn,
    pool_size,
    strides=None,
    padding="valid",
):
    """Helper function to define pooling functions.

    Args:
        inputs: input data of shape `N+2`.
        initial_value: the initial value for the reduction.
        reduce_fn: a reduce function of the form `(T, T) -> T`.
        pool_size: a sequence of `N` integers, representing the window size to
            reduce over.
        strides: a sequence of `N` integers, representing the inter-window
            strides (default: `(1, ..., 1)`).
        padding: either the string `same` or `valid`.

    Returns:
        The output of the reduction for each window slice.
    """
    if padding not in ("same", "valid"):
        raise ValueError(
            f"Invalid padding '{padding}', must be 'same' or 'valid'."
        )
    padding = padding.upper()
    return lax.reduce_window(
        inputs,
        initial_value,
        reduce_fn,
        pool_size,
        strides,
        padding,
    )


def max_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    pool_size = _convert_to_spatial_operand(
        pool_size, num_spatial_dims, data_format
    )
    strides = pool_size if strides is None else strides
    strides = _convert_to_spatial_operand(
        strides, num_spatial_dims, data_format
    )
    return _pool(inputs, -jnp.inf, lax.max, pool_size, strides, padding)


def average_pool(
    inputs,
    pool_size,
    strides,
    padding,
    data_format=None,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    pool_size = _convert_to_spatial_operand(
        pool_size, num_spatial_dims, data_format
    )
    strides = pool_size if strides is None else strides
    strides = _convert_to_spatial_operand(
        strides, num_spatial_dims, data_format
    )

    pooled = _pool(inputs, 0.0, lax.add, pool_size, strides, padding)
    if padding == "valid":
        # Avoid the extra reduce_window.
        return pooled / np.prod(pool_size)
    else:
        # Count the number of valid entries at each input point, then use that
        # for computing average. Assumes that any two arrays of same shape will
        # be padded the same. Avoid broadcasting on axis where pooling is
        # skipped.
        shape = [
            (a if b != 1 else 1) for (a, b) in zip(inputs.shape, pool_size)
        ]
        window_counts = _pool(
            jnp.ones(shape, inputs.dtype),
            0.0,
            lax.add,
            pool_size,
            strides,
            padding,
        )
        return pooled / window_counts


def _convert_to_lax_conv_dimension_numbers(
    num_spatial_dims,
    data_format="channels_last",
    transpose=False,
):
    """Create a `lax.ConvDimensionNumbers` for the given inputs."""
    num_dims = num_spatial_dims + 2

    if data_format == "channels_last":
        spatial_dims = tuple(range(1, num_dims - 1))
        inputs_dn = (0, num_dims - 1) + spatial_dims
    else:
        spatial_dims = tuple(range(2, num_dims))
        inputs_dn = (0, 1) + spatial_dims

    if transpose:
        kernel_dn = (num_dims - 2, num_dims - 1) + tuple(range(num_dims - 2))
    else:
        kernel_dn = (num_dims - 1, num_dims - 2) + tuple(range(num_dims - 2))

    return lax.ConvDimensionNumbers(
        lhs_spec=inputs_dn, rhs_spec=kernel_dn, out_spec=inputs_dn
    )


def conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    if data_format == "channels_last":
        channels = inputs.shape[-1]
    else:
        channels = inputs.shape[1]
    kernel_in_channels = kernel.shape[-2]
    if channels % kernel_in_channels > 0:
        raise ValueError(
            "The number of input channels must be evenly divisible by "
            f"kernel's in_channels. Received input channels {channels} and "
            f"kernel in_channels {kernel_in_channels}. "
        )
    feature_group_count = channels // kernel_in_channels
    return jax.lax.conv_general_dilated(
        convert_to_tensor(inputs),
        convert_to_tensor(kernel),
        strides,
        padding,
        rhs_dilation=dilation_rate,
        dimension_numbers=dimension_numbers,
        feature_group_count=feature_group_count,
    )


def depthwise_conv(
    inputs,
    kernel,
    strides=1,
    padding="valid",
    data_format=None,
    dilation_rate=1,
):
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    feature_group_count = (
        inputs.shape[-1] if data_format == "channels_last" else inputs.shape[1]
    )
    kernel = jnp.reshape(
        kernel,
        kernel.shape[:-2] + (1, feature_group_count * kernel.shape[-1]),
    )
    return jax.lax.conv_general_dilated(
        inputs,
        kernel,
        strides,
        padding,
        rhs_dilation=dilation_rate,
        dimension_numbers=dimension_numbers,
        feature_group_count=feature_group_count,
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
    data_format = standardize_data_format(data_format)
    depthwise_conv_output = depthwise_conv(
        inputs,
        depthwise_kernel,
        strides,
        padding,
        data_format,
        dilation_rate,
    )
    return conv(
        depthwise_conv_output,
        pointwise_kernel,
        strides=1,
        padding="valid",
        data_format=data_format,
        dilation_rate=dilation_rate,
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
    data_format = standardize_data_format(data_format)
    num_spatial_dims = inputs.ndim - 2
    padding_values = compute_conv_transpose_padding_args_for_jax(
        input_shape=inputs.shape,
        kernel_shape=kernel.shape,
        strides=strides,
        padding=padding,
        output_padding=output_padding,
        dilation_rate=dilation_rate,
    )
    dimension_numbers = _convert_to_lax_conv_dimension_numbers(
        num_spatial_dims,
        data_format,
        transpose=False,
    )
    strides = _convert_to_spatial_operand(
        strides,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )
    dilation_rate = _convert_to_spatial_operand(
        dilation_rate,
        num_spatial_dims,
        data_format,
        include_batch_and_channels=False,
    )

    return jax.lax.conv_transpose(
        inputs,
        kernel,
        strides,
        padding=padding_values,
        rhs_dilation=dilation_rate,
        dimension_numbers=dimension_numbers,
        transpose_kernel=True,
    )


def one_hot(x, num_classes, axis=-1, dtype="float32"):
    x = convert_to_tensor(x)
    return jnn.one_hot(x, num_classes, axis=axis, dtype=dtype)


def multi_hot(x, num_classes, axis=-1, dtype="float32"):
    reduction_axis = 1 if len(x.shape) > 1 else 0
    outputs = jnp.max(
        one_hot(cast(x, "int32"), num_classes, axis=axis, dtype=dtype),
        axis=reduction_axis,
    )
    return outputs


def categorical_crossentropy(target, output, from_logits=False, axis=-1):
    target = jnp.array(target)
    output = jnp.array(output)

    if target.shape != output.shape:

~~~

#### 7. bash

~~~
cd /testbed; sed -n 530,1200p keras/ops/nn.py | grep -v '^$'
~~~

**Result 7**

~~~
exit code 0, 0.2s
@keras_export(
    [
        "keras.ops.log_softmax",
        "keras.ops.nn.log_softmax",
    ]
)
def log_softmax(x, axis=-1):
    """Log-softmax activation function.
    It is defined as:
    `f(x) = x - max(x) - log(sum(exp(x - max(x))))`
    Args:
        x: Input tensor.
        axis: Integer, axis along which the log-softmax is applied.
            Defaults to `-1`.
    Returns:
        A tensor with the same shape as `x`.
    Example:
    >>> x = np.array([-1., 0., 1.])
    >>> x_log_softmax = keras.ops.log_softmax(x)
    >>> print(x_log_softmax)
    array([-2.40760596, -1.40760596, -0.40760596], shape=(3,), dtype=float64)
    """
    if any_symbolic_tensors((x,)):
        return LogSoftmax(axis).symbolic_call(x)
    if isinstance(axis, tuple):
        original_shape = x.shape
        new_shape = []
        skip_dims = set(axis)
        i = 0
        while i < len(original_shape):
            if i in skip_dims:
                size = 1
                while i in skip_dims:
                    size *= original_shape[i]
                    i += 1
                new_shape.append(size)
            else:
                new_shape.append(original_shape[i])
                i += 1
        x = x.reshape(new_shape)
        x = backend.nn.log_softmax(x, axis=-1)
        x = x.reshape(original_shape)
        return x
    else:
        return backend.nn.log_softmax(x, axis=axis)
class MaxPool(Operation):
    def __init__(
        self,
        pool_size,
        strides=None,
        padding="valid",
        data_format=None,
    ):
        super().__init__()
        self.pool_size = pool_size
        self.strides = strides
        self.padding = padding
        self.data_format = data_format
    def call(self, inputs):
        return backend.nn.max_pool(
            inputs,
            self.pool_size,
            self.strides,
            self.padding,
            self.data_format,
        )
    def compute_output_spec(self, inputs):
        output_shape = operation_utils.compute_pooling_output_shape(
            inputs.shape,
            self.pool_size,
            self.strides,
            self.padding,
            self.data_format,
        )
        return KerasTensor(output_shape, dtype=inputs.dtype)
@keras_export(["keras.ops.max_pool", "keras.ops.nn.max_pool"])
def max_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    """Max pooling operation.
    Args:
        inputs: Tensor of rank N+2. `inputs` has shape
            `(batch_size,) + inputs_spatial_shape + (num_channels,)` if
            `data_format="channels_last"`, or
            `(batch_size, num_channels) + inputs_spatial_shape` if
            `data_format="channels_first"`. Pooling happens over the spatial
            dimensions only.
        pool_size: int or tuple/list of integers of size
            `len(inputs_spatial_shape)`, specifying the size of the pooling
            window for each spatial dimension of the input tensor. If
            `pool_size` is int, then every spatial dimension shares the same
            `pool_size`.
        strides: int or tuple/list of integers of size
            `len(inputs_spatial_shape)`. The stride of the sliding window for
            each spatial dimension of the input tensor. If `strides` is int,
            then every spatial dimension shares the same `strides`.
        padding: string, either `"valid"` or `"same"`. `"valid"` means no
            padding is applied, and `"same"` results in padding evenly to the
            left/right or up/down of the input such that output has the
            same height/width dimension as the input when `strides=1`.
        data_format: A string, either `"channels_last"` or `"channels_first"`.
            `data_format` determines the ordering of the dimensions in the
            inputs. If `data_format="channels_last"`, `inputs` is of shape
            `(batch_size, ..., channels)` while if
            `data_format="channels_first"`, `inputs` is of shape
            `(batch_size, channels, ...)`.
    Returns:
        A tensor of rank N+2, the result of the max pooling operation.
    """
    data_format = standardize_data_format(data_format)
    if any_symbolic_tensors((inputs,)):
        return MaxPool(
            pool_size,
            strides,
            padding,
            data_format,
        ).symbolic_call(inputs)
    return backend.nn.max_pool(inputs, pool_size, strides, padding, data_format)
class AveragePool(Operation):
    def __init__(
        self,
        pool_size,
        strides=None,
        padding="valid",
        data_format=None,
    ):
        super().__init__()
        self.pool_size = pool_size
        self.strides = strides
        self.padding = padding
        self.data_format = data_format
    def call(self, inputs):
        return backend.nn.average_pool(
            inputs,
            self.pool_size,
            self.strides,
            self.padding,
            self.data_format,
        )
    def compute_output_spec(self, inputs):
        output_shape = operation_utils.compute_pooling_output_shape(
            inputs.shape,
            self.pool_size,
            self.strides,
            self.padding,
            self.data_format,
        )
        return KerasTensor(output_shape, dtype=inputs.dtype)
@keras_export(
    [
        "keras.ops.average_pool",
        "keras.ops.nn.average_pool",
    ]
)
def average_pool(
    inputs,
    pool_size,
    strides=None,
    padding="valid",
    data_format=None,
):
    """Average pooling operation.
    Args:
        inputs: Tensor of rank N+2. `inputs` has shape
            `(batch_size,)` + inputs_spatial_shape + (num_channels,)` if
            `data_format="channels_last"`, or
            `(batch_size, num_channels) + inputs_spatial_shape` if
            `data_format="channels_first"`. Pooling happens over the spatial
            dimensions only.
        pool_size: int or tuple/list of integers of size
            `len(in
...[7213 characters omitted]...
esults in padding evenly to the
            left/right or up/down of the input such that output has the
            same height/width dimension as the input when `strides=1`.
        data_format: A string, either `"channels_last"` or `"channels_first"`.
            `data_format` determines the ordering of the dimensions in the
            inputs. If `data_format="channels_last"`, `inputs` is of shape
            `(batch_size, ..., channels)` while if
            `data_format="channels_first"`, `inputs` is of shape
            `(batch_size, channels, ...)`.
        dilation_rate: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the dilation rate to use for dilated convolution. If
            `dilation_rate` is int, then every spatial dimension shares
            the same `dilation_rate`.
    Returns:
        A tensor of rank N+2, the result of the depthwise conv operation.
    """
    data_format = standardize_data_format(data_format)
    if any_symbolic_tensors((inputs,)):
        return DepthwiseConv(
            strides, padding, data_format, dilation_rate
        ).symbolic_call(inputs, kernel)
    return backend.nn.depthwise_conv(
        inputs,
        kernel,
        strides,
        padding,
        data_format,
        dilation_rate,
    )
class SeparableConv(Operation):
    def __init__(
        self,
        strides=1,
        padding="valid",
        data_format=None,
        dilation_rate=1,
    ):
        super().__init__()
        self.strides = strides
        self.padding = padding
        self.data_format = data_format
        self.dilation_rate = dilation_rate
    def call(self, inputs, depthwise_kernel, pointwise_kernel):
        return backend.nn.separable_conv(
            inputs,
            depthwise_kernel,
            pointwise_kernel,
            self.strides,
            self.padding,
            self.data_format,
            self.dilation_rate,
        )
    def compute_output_spec(self, inputs, depthwise_kernel, pointwise_kernel):
        output_shape = list(
            depthwise_conv(
                inputs,
                depthwise_kernel,
                self.strides,
                self.padding,
                self.data_format,
                self.dilation_rate,
            ).shape
        )
        if self.data_format == "channels_last":
            output_shape[-1] = pointwise_kernel.shape[-1]
        else:
            output_shape[1] = pointwise_kernel.shape[-1]
        return KerasTensor(output_shape, dtype=inputs.dtype)
@keras_export(
    [
        "keras.ops.separable_conv",
        "keras.ops.nn.separable_conv",
    ]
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
    """General N-D separable convolution.
    This ops supports 1D and 2D separable convolution. `separable_conv` is
    a depthwise conv followed by a pointwise conv.
    Args:
        inputs: Tensor of rank N+2. `inputs` has shape
            `(batch_size,)` + inputs_spatial_shape + (num_channels,)` if
            `data_format="channels_last"`, or
            `(batch_size, num_channels) + inputs_spatial_shape` if
            `data_format="channels_first"`.
        depthwise_kernel: Tensor of rank N+2. `depthwise_kernel` has shape
            [kernel_spatial_shape, num_input_channels, num_channels_multiplier],
            `num_input_channels` should match the number of channels in
            `inputs`.
        pointwise_kernel: Tensor of rank N+2. `pointwise_kernel` has shape
            `(*ones_like(kernel_spatial_shape),
            num_input_channels * num_channels_multiplier, num_output_channels)`.
        strides: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the strides of the convolution along each spatial
            dimension. If `strides` is int, then every spatial dimension shares
            the same `strides`.
        padding: string, either `"valid"` or `"same"`. `"valid"` means no
            padding is applied, and `"same"` results in padding evenly to the
            left/right or up/down of the input such that output has the
            same height/width dimension as the input when `strides=1`.
        data_format: A string, either `"channels_last"` or `"channels_first"`.
            `data_format` determines the ordering of the dimensions in the
            inputs. If `data_format="channels_last"`, `inputs` is of shape
            `(batch_size, ..., channels)` while if
            `data_format="channels_first"`, `inputs` is of shape
            `(batch_size, channels, ...)`.
        dilation_rate: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the dilation rate to use for dilated convolution. If
            `dilation_rate` is int, then every spatial dimension shares
            the same `dilation_rate`.
    Returns:
        A tensor of rank N+2, the result of the depthwise conv operation.
    """
    data_format = standardize_data_format(data_format)
    if any_symbolic_tensors((inputs,)):
        return SeparableConv(
            strides,
            padding,
            data_format,
            dilation_rate,
        ).symbolic_call(inputs, depthwise_kernel, pointwise_kernel)
    return backend.nn.separable_conv(
        inputs,
        depthwise_kernel,
        pointwise_kernel,
        strides,
        padding,
        data_format,
        dilation_rate,
    )
class ConvTranspose(Operation):
    def __init__(
        self,
        strides,
        padding="valid",
        output_padding=None,
        data_format=None,
        dilation_rate=1,
    ):
        super().__init__()
        self.strides = strides
        self.output_padding = output_padding
        self.padding = padding
        self.data_format = data_format
        self.dilation_rate = dilation_rate
    def call(
        self,
        inputs,
        kernel,
    ):
        return backend.nn.conv_transpose(
            inputs,
            kernel,
            self.strides,
            self.output_padding,
            self.padding,
            self.data_format,
            self.dilation_rate,
        )
    def compute_output_spec(self, inputs, kernel):
        kernel_size = kernel.shape[:-2]
        filters = kernel.shape[-2]
        output_shape = compute_conv_transpose_output_shape(
            inputs.shape,
            kernel_size,
            filters,
            self.strides,
            self.padding,
            self.output_padding,
            self.data_format,
            self.dilation_rate,
        )
        return KerasTensor(output_shape, dtype=inputs.dtype)
@keras_export(
    [
        "keras.ops.conv_transpose",
        "keras.ops.nn.conv_transpose",
    ]
)
def conv_transpose(
    inputs,
    kernel,
    strides,
    padding="valid",
    output_padding=None,
    data_format=None,
    dilation_rate=1,
):
    """General N-D convolution transpose.
    Also known as de-convolution. This ops supports 1D, 2D and 3D convolution.
    Args:
        inputs: Tensor of rank N+2. `inputs` has shape
            `(batch_size,)` + inputs_spatial_shape + (num_channels,)` if
            `data_format="channels_last"`, or
            `(batch_size, num_channels) + inputs_spatial_shape` if
            `data_format="channels_first"`.
        kernel: Tensor of rank N+2. `kernel` has shape
            [kernel_spatial_shape, num_output_channels, num_input_channels],
            `num_input_channels` should match the number of channels in
            `inputs`.
        strides: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the strides of the convolution along each spatial
            dimension. If `strides` is int, then every spatial dimension shares
            the same `strides`.
        padding: string, either `"valid"` or `"same"`. `"valid"` means no
            padding is applied, and `"same"` results in padding evenly to the
            left/right or up/down of the input such that output has the
            same height/width dimension as the input when `strides=1`.
        output_padding: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the amount of padding along the height and width of
            the output tensor. Can be a single integer to specify the same
            value for all spatial dimensions. The amount of output padding
            along a given dimension must be lower than the stride along that
            same dimension. If set to `None` (default), the output shape is
            inferred.
        data_format: A string, either `"channels_last"` or `"channels_first"`.
            `data_format` determines the ordering of the dimensions in the
            inputs. If `data_format="channels_last"`, `inputs` is of shape
            `(batch_size, ..., channels)` while if
            `data_format="channels_first"`, `inputs` is of shape
            `(batch_size, channels, ...)`.
        dilation_rate: int or int tuple/list of `len(inputs_spatial_shape)`,
            specifying the dilation rate to use for dilated convolution. If
            `dilation_rate` is int, then every spatial dimension shares
            the same `dilation_rate`.
    Returns:
        A tensor of rank N+2, the result of the conv operation.
    """
    data_format = standardize_data_format(data_format)
    if any_symbolic_tensors((inputs,)):
        return ConvTranspose(
            strides, padding, output_padding, data_format, dilation_rate
        ).symbolic_call(inputs, kernel)
    return backend.nn.conv_transpose(
        inputs,
        kernel,
        strides,
        padding,
        output_padding,
        data_format,
        dilation_rate,
    )
class OneHot(Operation):
    def __init__(self, num_classes, axis=-1, dtype=None):
        super().__init__()
        self.num_classes = num_classes
        self.axis = axis
        self.dtype = dtype or backend.floatx()
    def call(self, x):

~~~

#### 8. bash

~~~
cd /testbed; cat keras/ops/operation_utils.py | sed -n 1,170p; grep -rnE "padding *(==|!=|in|not in)|padding\.(lower|upper)|standardize_padding" --include=*.py keras | grep -v legacy
~~~

**Result 8**

~~~
exit code 0, 0.2s
import math

import numpy as np
import tree

from keras.api_export import keras_export


def compute_pooling_output_shape(
    input_shape,
    pool_size,
    strides,
    padding="valid",
    data_format="channels_last",
):
    """Computes the output shape of pooling operations.

    Args:
        input_shape: Input shape. Must be a tuple of integers.
        pool_size: Size of the pooling operation. Must be a tuple of integers.
        strides: Stride of the pooling operation. Must be a tuple of integers.
            Defaults to `pool_size`.
        padding: Padding method. Available methods are `"valid"` or `"same"`.
            Defaults to `"valid"`.
        data_format: String, either `"channels_last"` or `"channels_first"`.
            The ordering of the dimensions in the inputs. `"channels_last"`
            corresponds to inputs with shape `(batch, height, width, channels)`
            while `"channels_first"` corresponds to inputs with shape
            `(batch, channels, height, weight)`. Defaults to `"channels_last"`.

    Returns:
        Tuple of ints: The output shape of the pooling operation.

    Examples:

    # Basic usage with square pooling on a single image
    >>> compute_pooling_output_shape((1, 4, 4, 1), (2, 2))
    (1, 2, 2, 1)

    # Strided pooling on a single image with strides different from pool_size
    >>> compute_pooling_output_shape((1, 4, 4, 1), (2, 2), strides=(1, 1))
    (1, 3, 3, 1)

    # Pooling on a batch of images
    >>> compute_pooling_output_shape((32, 4, 4, 3), (2, 2))
    (32, 2, 2, 3)
    """
    strides = pool_size if strides is None else strides
    input_shape_origin = list(input_shape)
    input_shape = np.array(input_shape)
    if data_format == "channels_last":
        spatial_shape = input_shape[1:-1]
    else:
        spatial_shape = input_shape[2:]
    none_dims = []
    for i in range(len(spatial_shape)):
        if spatial_shape[i] is None:
            # Set `None` shape to a manual value so that we can run numpy
            # computation on `spatial_shape`.
            spatial_shape[i] = -1
            none_dims.append(i)
    pool_size = np.array(pool_size)
    if padding == "valid":
        output_spatial_shape = (
            np.floor((spatial_shape - pool_size) / strides) + 1
        )
        for i in range(len(output_spatial_shape)):
            if i not in none_dims and output_spatial_shape[i] < 0:
                raise ValueError(
                    "Computed output size would be negative. Received: "
                    f"`inputs.shape={input_shape}` and `pool_size={pool_size}`."
                )
    elif padding == "same":
        output_spatial_shape = np.floor((spatial_shape - 1) / strides) + 1
    else:
        raise ValueError(
            "`padding` must be either `'valid'` or `'same'`. Received "
            f"{padding}."
        )
    output_spatial_shape = [int(i) for i in output_spatial_shape]
    for i in none_dims:
        output_spatial_shape[i] = None
    output_spatial_shape = tuple(output_spatial_shape)
    if data_format == "channels_last":
        output_shape = (
            (input_shape_origin[0],)
            + output_spatial_shape
            + (input_shape_origin[-1],)
        )
    else:
        output_shape = (
            input_shape_origin[0],
            input_shape_origin[1],
        ) + output_spatial_shape
    return output_shape


def compute_conv_output_shape(
    input_shape,
    filters,
    kernel_size,
    strides=1,
    padding="valid",
    data_format="channels_last",
    dilation_rate=1,
):
    """Compute the output shape of conv ops."""
    if data_format == "channels_last":
        spatial_shape = input_shape[1:-1]
        kernel_shape = kernel_size + (input_shape[-1], filters)
    else:
        spatial_shape = input_shape[2:]
        kernel_shape = kernel_size + (input_shape[1], filters)
    if len(kernel_shape) != len(input_shape):
        raise ValueError(
            "Kernel shape must have the same length as input, but received "
            f"kernel of shape {kernel_shape} and "
            f"input of shape {input_shape}."
        )
    if isinstance(dilation_rate, int):
        dilation_rate = (dilation_rate,) * len(spatial_shape)
    if isinstance(strides, int):
        strides = (strides,) * len(spatial_shape)
    if len(dilation_rate) != len(spatial_shape):
        raise ValueError(
            "Dilation must be None, scalar or tuple/list of length of "
            "inputs' spatial shape, but received "
            f"`dilation_rate={dilation_rate}` and "
            f"input of shape {input_shape}."
        )
    none_dims = []
    spatial_shape = np.array(spatial_shape)
    for i in range(len(spatial_shape)):
        if spatial_shape[i] is None:
            # Set `None` shape to a manual value so that we can run numpy
            # computation on `spatial_shape`.
            spatial_shape[i] = -1
            none_dims.append(i)

    kernel_spatial_shape = np.array(kernel_shape[:-2])
    dilation_rate = np.array(dilation_rate)
    if padding == "valid":
        output_spatial_shape = (
            np.floor(
                (spatial_shape - dilation_rate * (kernel_spatial_shape - 1) - 1)
                / strides
            )
            + 1
        )
        for i in range(len(output_spatial_shape)):
            if i not in none_dims and output_spatial_shape[i] < 0:
                raise ValueError(
                    "Computed output size would be negative. Received "
                    f"`inputs shape={input_shape}`, "
                    f"`kernel shape={kernel_shape}`, "
                    f"`dilation_rate={dilation_rate}`."
                )
    elif padding == "same" or padding == "causal":
        output_spatial_shape = np.floor((spatial_shape - 1) / strides) + 1
    output_spatial_shape = [int(i) for i in output_spatial_shape]
    for i in none_dims:
        output_spatial_shape[i] = None
    output_spatial_shape = tuple(output_spatial_shape)
    if data_format == "channels_last":
        output_shape = (
            (input_shape[0],) + output_spatial_shape + (kernel_shape[-1],)
        )
    else:
        output_shape = (input_shape[0], kernel_shape[-1]) + output_spatial_shape
    return output_shape
keras/utils/argument_validation.py:56:def standardize_padding(value, allow_causal=False):
keras/utils/argument_validation.py:64:    if padding not in allowed_values:
keras/utils/sequence_utils.py:133:        if padding == "post":
keras/utils/sequence_utils.py:135:        elif padding == "pre":
keras/ops/operation_utils.py:63:    if padding == "valid":
keras/ops/operation_utils.py:73:    elif padding == "same":
keras/ops/operation_utils.py:142:    if padding == "valid":
keras/ops/operation_utils.py:158:    elif padding == "same" or padding == "causal":
keras/ops/image_test.py:383:            padding=padding.upper(),
keras/ops/nn_test.py:832:            padding=padding.upper(),
keras/layers/rnn/conv_lstm.py:129:        self.padding = argument_validation.standardize_padding(padding)
keras/layers/pooling/max_pooling_test.py:129:        if padding == "same":
keras/layers/pooling/max_pooling_test.py:164:        if padding == "same":
keras/layers/pooling/max_pooling_test.py:206:        if padding == "same":
keras/layers/pooling/average_pooling_test.py:130:        if padding == "same":
keras/layers/pooling/average_pooling_test.py:163:        if padding == "same":
keras/layers/pooling/average_pooling_test.py:203:        if padding == "same":
keras/layers/pooling/average_pooling_test.py:265:        reason="Same padding in Torch backend produces different results.",
keras/layers/pooling/average_pooling_test.py:310:        reason="Same padding in Torch backend produces different results.",
keras/layers/pooling/average_pooling_test.py:357:        reason="Same padding in Torch backend produces different results.",
keras/layers/convolutional/conv_test.py:47:    if padding != "valid":
keras/layers/convolutional/conv_test.py:51:        if padding == "causal":
keras/layers/convolutional/conv_test.py:127:    if padding == "same":
keras/layers/convolutional/conv_test.py:214:    if padding == "same":
keras/layers/convolutional/base_conv.py:12:from keras.utils.argument_validation import standardize_padding
keras/layers/convolutional/base_conv.py:113:        self.padding = standardize_padding(padding, allow_causal=rank == 1)
keras/layers/convolutional/base_separable_conv.py:13:from keras.utils.argument_validation import standardize_padding
keras/layers/convolutional/base_separable_conv.py:119:        self.padding = standardize_padding(padding)
keras/layers/convolutional/depthwise_conv_test.py:49:    if padding == "same":
keras/layers/convolutional/depthwise_conv_test.py:124:    if padding == "same":
keras/layers/convolutional/conv1d.py:144:        if self.padding == "causal":
keras/layers/convolutional/base_depthwise_conv.py:12:from keras.utils.argument_validation import standardize_padding
keras/layers/convolutional/base_depthwise_conv.py:119:        self.padding = standardize_padding(padding)
keras/layers/convolutional/base_conv_transpose.py:14:from keras.utils.argument_validation import standardize_padding
keras/layers/convolutional/base_conv_transpose.py:107:        self.padding = standardize_padding(padding)
keras/backend/jax/nn.py:132:    if padding not in ("same", "valid"):
keras/backend/jax/nn.py:136:    padding = padding.upper()
keras/backend/jax/nn.py:184:    if padding == "valid":
keras/backend/numpy/nn.py:137:    if padding not in ("same", "valid"):
keras/backend/numpy/nn.py:141:    padding = padding.upper()
keras/backend/numpy/nn.py:191:    if padding == "valid":
keras/backend/common/backend_utils.py:15:    assert padding.lower() in {"valid", "same"}
keras/backend/common/backend_utils.py:18:    if padding.lower() == "valid":
keras/backend/common/backend_utils.py:57:    assert padding.lower() in {"valid", "same"}
keras/backend/common/backend_utils.py:61:    if padding.lower() == "valid":
keras/backend/common/backend_utils.py:193:    assert padding.lower() in {"valid", "same"}
keras/backend/common/backend_utils.py:197:    if padding.lower() == "valid":
keras/backend/tensorflow/nn.py:137:    padding = padding.upper()
keras/backend/tensorflow/nn.py:165:    padding = padding.upper()
keras/backend/tensorflow/nn.py:230:            padding.upper(),
keras/backend/tensorflow/nn.py:271:    padding = padding.upper()
keras/backend/tensorflow/nn.py:334:    padding = padding.upper()
keras/backend/tensorflow/nn.py:412:        padding=padding.upper(),
keras/backend/torch/numpy.py:751:        if pad_width_sum == 0:  # early break when no padding in higher order
keras/backend/torch/nn.py:214:    if padding == "same":
keras/backend/torch/nn.py:267:    if padding == "same":
keras/backend/torch/nn.py:340:    if padding == "same":

~~~

#### 9. bash

~~~
cd /testbed; sed -n 1,30p keras/ops/nn_test.py; sed -n 395,600p keras/ops/nn_test.py; sed -n 690,1110p keras/ops/nn_test.py
~~~

**Result 9**

~~~
exit code 0, 0.2s
import numpy as np
import pytest
import tensorflow as tf
from absl.testing import parameterized

from keras import backend
from keras import testing
from keras.backend.common.keras_tensor import KerasTensor
from keras.ops import nn as knn


class NNOpsDynamicShapeTest(testing.TestCase, parameterized.TestCase):
    def test_relu(self):
        x = KerasTensor([None, 2, 3])
        self.assertEqual(knn.relu(x).shape, (None, 2, 3))

    def test_relu6(self):
        x = KerasTensor([None, 2, 3])
        self.assertEqual(knn.relu6(x).shape, (None, 2, 3))

    def test_sigmoid(self):
        x = KerasTensor([None, 2, 3])
        self.assertEqual(knn.sigmoid(x).shape, (None, 2, 3))

    def test_softplus(self):
        x = KerasTensor([None, 2, 3])
        self.assertEqual(knn.softplus(x).shape, (None, 2, 3))

    def test_softsign(self):
        x = KerasTensor([None, 2, 3])
            knn.average_pool(x, 2, 2, padding="same").shape, (1, 4, 3)
        )

        x = KerasTensor([1, 8, 8, 3])
        self.assertEqual(knn.average_pool(x, 2, 1).shape, (1, 7, 7, 3))
        self.assertEqual(
            knn.average_pool(x, 2, 2, padding="same").shape, (1, 4, 4, 3)
        )
        self.assertEqual(
            knn.average_pool(x, (2, 2), (2, 2), padding="same").shape,
            (1, 4, 4, 3),
        )

    def test_conv(self):
        # Test 1D conv.
        inputs_1d = KerasTensor([2, 20, 3])
        kernel = KerasTensor([4, 3, 2])
        self.assertEqual(
            knn.conv(inputs_1d, kernel, 1, padding="valid").shape, (2, 17, 2)
        )
        self.assertEqual(
            knn.conv(inputs_1d, kernel, 1, padding="same").shape, (2, 20, 2)
        )
        self.assertEqual(
            knn.conv(inputs_1d, kernel, (2,), dilation_rate=2).shape, (2, 7, 2)
        )

        # Test 2D conv.
        inputs_2d = KerasTensor([2, 10, 10, 3])
        kernel = KerasTensor([2, 2, 3, 2])
        self.assertEqual(
            knn.conv(inputs_2d, kernel, 1, padding="valid").shape, (2, 9, 9, 2)
        )
        self.assertEqual(
            knn.conv(inputs_2d, kernel, 1, padding="same").shape, (2, 10, 10, 2)
        )
        self.assertEqual(
            knn.conv(inputs_2d, kernel, (2, 1), dilation_rate=(2, 1)).shape,
            (2, 4, 9, 2),
        )

        # Test 3D conv.
        inputs_3d = KerasTensor([2, 8, 8, 8, 3])
        kernel = KerasTensor([3, 3, 3, 3, 2])
        self.assertEqual(
            knn.conv(inputs_3d, kernel, 1, padding="valid").shape,
            (2, 6, 6, 6, 2),
        )
        self.assertEqual(
            knn.conv(inputs_3d, kernel, (2, 1, 2), padding="same").shape,
            (2, 4, 8, 4, 2),
        )
        self.assertEqual(
            knn.conv(
                inputs_3d, kernel, 1, padding="valid", dilation_rate=(1, 2, 2)
            ).shape,
            (2, 6, 4, 4, 2),
        )

    def test_depthwise_conv(self):
        # Test 1D depthwise conv.
        inputs_1d = KerasTensor([2, 20, 3])
        kernel = KerasTensor([4, 3, 1])
        self.assertEqual(
            knn.depthwise_conv(inputs_1d, kernel, 1, padding="valid").shape,
            (2, 17, 3),
        )
        self.assertEqual(
            knn.depthwise_conv(inputs_1d, kernel, (1,), padding="same").shape,
            (2, 20, 3),
        )
        self.assertEqual(
            knn.depthwise_conv(inputs_1d, kernel, 2, dilation_rate=2).shape,
            (2, 7, 3),
        )

        # Test 2D depthwise conv.
        inputs_2d = KerasTensor([2, 10, 10, 3])
        kernel = KerasTensor([2, 2, 3, 1])
        self.assertEqual(
            knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid").shape,
            (2, 9, 9, 3),
        )
        self.assertEqual(
            knn.depthwise_conv(inputs_2d, kernel, (1, 2), padding="same").shape,
            (2, 10, 5, 3),
        )
        self.assertEqual(
            knn.depthwise_conv(inputs_2d, kernel, 2, dilation_rate=2).shape,
            (2, 4, 4, 3),
        )
        self.assertEqual(
            knn.depthwise_conv(
                inputs_2d, kernel, 2, dilation_rate=(2, 1)
            ).shape,
            (2, 4, 5, 3),
        )

    def test_separable_conv(self):
        # Test 1D separable conv.
        inputs_1d = KerasTensor([2, 20, 3])
        kernel = KerasTensor([4, 3, 2])
        pointwise_kernel = KerasTensor([1, 6, 5])
        self.assertEqual(
            knn.separable_conv(
                inputs_1d, kernel, pointwise_kernel, 1, padding="valid"
            ).shape,
            (2, 17, 5),
        )
        self.assertEqual(
            knn.separable_conv(
                inputs_1d, kernel, pointwise_kernel, 1, padding="same"
            ).shape,
            (2, 20, 5),
        )
        self.assertEqual(
            knn.separable_conv(
                inputs_1d, kernel, pointwise_kernel, 2, dilation_rate=2
            ).shape,
            (2, 7, 5),
        )

        # Test 2D separable conv.
        inputs_2d = KerasTensor([2, 10, 10, 3])
        kernel = KerasTensor([2, 2, 3, 2])
        pointwise_kernel = KerasTensor([1, 1, 6, 5])
        self.assertEqual(
            knn.separable_conv(
                inputs_2d, kernel, pointwise_kernel, 1, padding="valid"
            ).shape,
            (2, 9, 9, 5),
        )
        self.assertEqual(
            knn.separable_conv(
                inputs_2d, kernel, pointwise_kernel, (1, 2), padding="same"
            ).shape,
            (2, 10, 5, 5),
        )
        self.assertEqual(
            knn.separable_conv(
                inputs_2d, kernel, pointwise_kernel, 2, dilation_rate=(2, 1)
            ).shape,
            (2, 4, 5, 5),
        )

    def test_conv_transpose(self):
        inputs_1d = KerasTensor([2, 4, 3])
        kernel = KerasTensor([2, 5, 3])
        self.assertEqual(
            knn.conv_transpose(inputs_1d, kernel, 2).shape, (2, 8, 5)
        )
        self.assertEqual(
            knn.conv_transpose(inputs_1d, kernel, 2, padding="same").shape,
            (2, 8
...[6407 characters omitted]...
,
            padding=padding,
            dilation_rate=dilation_rate,
        )
        expected = tf.nn.conv1d(
            inputs_1d,
            kernel,
            strides,
            padding=padding.upper(),
            dilations=dilation_rate,
        )
        self.assertAllClose(outputs, expected)

    def test_conv_2d(self):
        inputs_2d = np.arange(600, dtype=float).reshape([2, 10, 10, 3])
        kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])

        outputs = knn.conv(inputs_2d, kernel, 1, padding="valid")
        expected = tf.nn.conv2d(inputs_2d, kernel, 1, padding="VALID")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, (1, 2), padding="valid")
        expected = tf.nn.conv2d(inputs_2d, kernel, (1, 2), padding="VALID")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, (1, 2), padding="same")
        expected = tf.nn.conv2d(inputs_2d, kernel, (1, 2), padding="SAME")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, 2, padding="same")
        expected = tf.nn.conv2d(inputs_2d, kernel, 2, padding="SAME")
        self.assertAllClose(outputs, expected)

        # Test group > 1.
        inputs_2d = np.ones([2, 10, 10, 4])
        kernel = np.ones([2, 2, 2, 6])
        outputs = knn.conv(
            inputs_2d, kernel, 2, padding="same", dilation_rate=1
        )
        expected = tf.nn.conv2d(
            inputs_2d, kernel, 2, padding="SAME", dilations=1
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(
            inputs_2d,
            kernel,
            1,
            padding="same",
            dilation_rate=(2, 1),
        )
        expected = tf.nn.conv2d(
            inputs_2d,
            kernel,
            1,
            padding="SAME",
            dilations=(2, 1),
        )
        self.assertAllClose(outputs, expected)

    def test_conv_3d(self):
        inputs_3d = np.arange(3072, dtype=float).reshape([2, 8, 8, 8, 3])
        kernel = np.arange(162, dtype=float).reshape([3, 3, 3, 3, 2])

        outputs = knn.conv(inputs_3d, kernel, 1, padding="valid")
        expected = tf.nn.conv3d(
            inputs_3d, kernel, (1, 1, 1, 1, 1), padding="VALID"
        )
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

        outputs = knn.conv(
            inputs_3d,
            kernel,
            (1, 1, 1),
            padding="valid",
            dilation_rate=(1, 1, 1),
        )
        expected = tf.nn.conv3d(
            inputs_3d,
            kernel,
            (1, 1, 1, 1, 1),
            padding="VALID",
            dilations=(1, 1, 1, 1, 1),
        )
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

        outputs = knn.conv(inputs_3d, kernel, 2, padding="valid")
        expected = tf.nn.conv3d(
            inputs_3d, kernel, (1, 2, 2, 2, 1), padding="VALID"
        )
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

        outputs = knn.conv(inputs_3d, kernel, 2, padding="same")
        expected = tf.nn.conv3d(
            inputs_3d, kernel, (1, 2, 2, 2, 1), padding="SAME"
        )
        self.assertAllClose(outputs, expected, rtol=1e-5, atol=1e-5)

    def test_depthwise_conv_2d(self):
        inputs_2d = np.arange(600, dtype=float).reshape([2, 10, 10, 3])
        kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])

        outputs = knn.depthwise_conv(inputs_2d, kernel, 1, padding="valid")
        expected = tf.nn.depthwise_conv2d(
            inputs_2d, kernel, (1, 1, 1, 1), padding="VALID"
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.depthwise_conv(inputs_2d, kernel, (1, 1), padding="valid")
        expected = tf.nn.depthwise_conv2d(
            inputs_2d, kernel, (1, 1, 1, 1), padding="VALID"
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.depthwise_conv(inputs_2d, kernel, (2, 2), padding="same")
        expected = tf.nn.depthwise_conv2d(
            inputs_2d, kernel, (1, 2, 2, 1), padding="SAME"
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.depthwise_conv(
            inputs_2d, kernel, 1, padding="same", dilation_rate=(2, 2)
        )
        expected = tf.nn.depthwise_conv2d(
            inputs_2d, kernel, (1, 1, 1, 1), padding="SAME", dilations=(2, 2)
        )
        self.assertAllClose(outputs, expected)

    def test_separable_conv_2d(self):
        # Test 2D conv.
        inputs_2d = np.arange(600, dtype=float).reshape([2, 10, 10, 3])
        depthwise_kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])
        pointwise_kernel = np.arange(72, dtype=float).reshape([1, 1, 6, 12])

        outputs = knn.separable_conv(
            inputs_2d, depthwise_kernel, pointwise_kernel, 1, padding="valid"
        )
        expected = tf.nn.separable_conv2d(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            (1, 1, 1, 1),
            padding="VALID",
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.separable_conv(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            (1, 1),
            padding="valid",
        )
        expected = tf.nn.separable_conv2d(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            (1, 1, 1, 1),
            padding="VALID",
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.separable_conv(
            inputs_2d, depthwise_kernel, pointwise_kernel, 2, padding="same"
        )
        expected = tf.nn.separable_conv2d(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            (1, 2, 2, 1),
            padding="SAME",
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.separable_conv(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            1,
            padding="same",
            dilation_rate=(2, 2),
        )
        expected = tf.nn.separable_conv2d(
            inputs_2d,
            depthwise_kernel,
            pointwise_kernel,
            (1, 1, 1, 1),
            padding="SAME",
            dilations=(2, 2),
        )
        self.assertAllClose(outputs, expected)

    def test_conv_transpose_1d(self):
        inputs_1d = np.arange(24, dtype=float).reshape([2, 4, 3])
        kernel = np.arange(30, dtype=float).reshape([2, 5, 3])
        outputs = knn.conv_transpose(inputs_1d, kernel, 2, padding="valid")
        expected = tf.nn.conv_transpose(
            inputs_1d, kernel, [2, 8, 5], 2, padding="VALID"
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.conv_transpose(inputs_1d, kernel, 2, padding="same")
        expected = tf.nn.conv_transpose(
            inputs_1d, kernel, [2, 8, 5], 2, padding="SAME"
        )
        self.assertAllClose(outputs, expected)

    def test_conv_transpose_2d(self):
        inputs_2d = np.arange(96, dtype=float).reshape([2, 4, 4, 3])
        kernel = np.arange(60, dtype=float).reshape([2, 2, 5, 3])

        outputs = knn.conv_transpose(inputs_2d, kernel, (2, 2), padding="valid")
        expected = tf.nn.conv_transpose(
            inputs_2d, kernel, [2, 8, 8, 5], (2, 2), padding="VALID"
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.conv_transpose(inputs_2d, kernel, 2, padding="same")
        expected = tf.nn.conv_transpose(
            inputs_2d, kernel, [2, 8, 8, 5], 2, padding="SAME"
        )
        self.assertAllClose(outputs, expected)

    def test_one_hot(self):
        # Test 1D one-hot.
        indices_1d = np.array([0, 1, 2, 3])
        self.assertAllClose(
            knn.one_hot(indices_1d, 4), tf.one_hot(indices_1d, 4)
        )
        self.assertAllClose(
            knn.one_hot(indices_1d, 4, axis=0),
            tf.one_hot(indices_1d, 4, axis=0),
        )

        # Test 2D one-hot.
        indices_2d = np.array([[0, 1], [2, 3]])
        self.assertAllClose(
            knn.one_hot(indices_2d, 4), tf.one_hot(indices_2d, 4)
        )
        self.assertAllClose(
            knn.one_hot(indices_2d, 4, axis=2),
            tf.one_hot(indices_2d, 4, axis=2),
        )
        self.assertAllClose(
            knn.one_hot(indices_2d, 4, axis=1),
            tf.one_hot(indices_2d, 4, axis=1),
        )

        # Test 1D one-hot with negative inputs
        indices_1d = np.array([0, -1, -1, 3])
        self.assertAllClose(
            knn.one_hot(indices_1d, 4), tf.one_hot(indices_1d, 4)
        )

    def test_binary_crossentropy(self):
        # Test with from_logits=False
        target = np.array([[0.1], [0.9], [0.2], [1.0]])
        output = np.array([[0.1], [0.2], [0.3], [0.4]])
        result = knn.binary_crossentropy(target, output, from_logits=False)
        self.assertAllClose(
            result,
            np.array([[0.32508277], [1.47080801], [0.52613434], [0.91629048]]),
        )

        # Test with from_logits=True
        target = np.array([[0.1], [0.9], [0.2], [1.0]])
        output = np.array([[0.1], [0.2], [0.3], [0.4]])
        result = knn.binary_crossentropy(target, output, from_logits=True)
        self.assertAllClose(
            result,
            np.array([[0.73439666], [0.61813887], [0.79435524], [0.51301525]]),
        )

        # Test with output clipping
        target = np.array([[0.1], [0.9], [0.2], [1.0]])
        output = np.array([[0.99], [-0.2], [0.9], [-0.4]])
        result = knn.binary_crossentropy(target, output, from_logits=True)
        self.assertAllClose(
            result,
            np.array([[1.206961], [0.778139], [1.061154], [0.913015]]),
        )

    def test_categorical_crossentropy(self):
        target = np.array(
            [
                [0.33008796, 0.0391289, 0.9503603],
                [0.80376694, 0.92363342, 0.19147756],

~~~

#### 10. bash

~~~
cd /testbed; cat keras/backend/common/backend_utils.py; git log --oneline -8 -- keras/backend/torch/nn.py; git log --oneline -5 -- keras/ops/nn_test.py; pip list 2>/dev/null | grep -iE "torch|jax|tensorflow|numpy|pytest|black"
~~~

**Result 10**

~~~
exit code 0, 0.7s
import warnings


def _convert_conv_tranpose_padding_args_from_keras_to_jax(
    kernel_size, stride, dilation_rate, padding, output_padding
):
    """Convert the padding arguments from Keras to the ones used by JAX.
    JAX starts with an shape of size `(input-1) * stride - kernel_size + 2`,
    then adds `left_pad` on the left, and `right_pad` on the right.
    In Keras, the `padding` argument determines a base shape, to which
    `output_padding` is added on the right. If `output_padding` is None, it will
    be given a default value.
    """

    assert padding.lower() in {"valid", "same"}
    kernel_size = (kernel_size - 1) * dilation_rate + 1

    if padding.lower() == "valid":
        # If output_padding is None, we fill it so that the shape of the ouput
        # is `(input-1)*s + max(kernel_size, stride)`
        output_padding = (
            max(kernel_size, stride) - kernel_size
            if output_padding is None
            else output_padding
        )
        left_pad = kernel_size - 1
        right_pad = kernel_size - 1 + output_padding

    else:
        if output_padding is None:
            # When output_padding is None, we want the shape of the ouput to
            # be `input * s`, therefore a total padding of
            # `stride + kernel_size - 2`
            pad_len = stride + kernel_size - 2
        else:
            # When output_padding is filled, we want the shape of the ouput to
            # be `(input-1)*stride + kernel_size%2 + output_padding`
            pad_len = kernel_size + kernel_size % 2 - 2 + output_padding
        left_pad = min(pad_len // 2 + pad_len % 2, kernel_size - 1)
        right_pad = pad_len - left_pad

    return left_pad, right_pad


def _convert_conv_tranpose_padding_args_from_keras_to_torch(
    kernel_size, stride, dilation_rate, padding, output_padding
):
    """Convert the padding arguments from Keras to the ones used by Torch.
    Torch starts with an output shape of `(input-1) * stride + kernel_size`,
    then removes `torch_padding` from both sides, and adds
    `torch_output_padding` on the right.
    Because in Torch the output_padding can only be added to the right,
    consistency with Tensorflow is not always possible. In particular this is
    the case when both the Torch padding and output_padding values are stricly
    positive.
    """
    assert padding.lower() in {"valid", "same"}
    original_kernel_size = kernel_size
    kernel_size = (kernel_size - 1) * dilation_rate + 1

    if padding.lower() == "valid":
        # If output_padding is None, we fill it so that the shape of the ouput
        # is `(i-1)*s + max(k, s)`
        output_padding = (
            max(kernel_size, stride) - kernel_size
            if output_padding is None
            else output_padding
        )
        torch_padding = 0
        torch_output_padding = output_padding

    else:
        # When output_padding is None, we want the shape of the ouput to be
        # `input * s`, otherwise we use the value provided.
        output_padding = (
            stride - kernel_size % 2
            if output_padding is None
            else output_padding
        )
        torch_padding = max(
            -((kernel_size % 2 - kernel_size + output_padding) // 2), 0
        )
        torch_output_padding = (
            2 * torch_padding + kernel_size % 2 - kernel_size + output_padding
        )

    if torch_padding > 0 and torch_output_padding > 0:
        warnings.warn(
            f"You might experience inconsistencies accross backends when "
            f"calling conv transpose with kernel_size={original_kernel_size}, "
            f"stride={stride}, dilation_rate={dilation_rate}, "
            f"padding={padding}, output_padding={output_padding}."
        )

    if torch_output_padding >= stride:
        raise ValueError(
            f"The padding arguments (padding={padding}) and "
            f"output_padding={output_padding}) lead to a Torch "
            f"output_padding ({torch_output_padding}) that is greater than "
            f"strides ({stride}). This is not supported. You can change the "
            f"padding arguments, kernel or stride, or run on another backend. "
        )

    return torch_padding, torch_output_padding


def compute_conv_transpose_padding_args_for_jax(
    input_shape,
    kernel_shape,
    strides,
    padding,
    output_padding,
    dilation_rate,
):
    num_spatial_dims = len(input_shape) - 2
    kernel_spatial_shape = kernel_shape[:-2]

    jax_padding = []
    for i in range(num_spatial_dims):
        output_padding_i = (
            output_padding
            if output_padding is None or isinstance(output_padding, int)
            else output_padding[i]
        )
        strides_i = strides if isinstance(strides, int) else strides[i]
        dilation_rate_i = (
            dilation_rate
            if isinstance(dilation_rate, int)
            else dilation_rate[i]
        )
        (
            pad_left,
            pad_right,
        ) = _convert_conv_tranpose_padding_args_from_keras_to_jax(
            kernel_size=kernel_spatial_shape[i],
            stride=strides_i,
            dilation_rate=dilation_rate_i,
            padding=padding,
            output_padding=output_padding_i,
        )
        jax_padding.append((pad_left, pad_right))

    return jax_padding


def compute_conv_transpose_padding_args_for_torch(
    input_shape,
    kernel_shape,
    strides,
    padding,
    output_padding,
    dilation_rate,
):
    num_spatial_dims = len(input_shape) - 2
    kernel_spatial_shape = kernel_shape[:-2]

    torch_paddings = []
    torch_output_paddings = []
    for i in range(num_spatial_dims):
        output_padding_i = (
            output_padding
            if output_padding is None or isinstance(output_padding, int)
            else output_padding[i]
        )
        strides_i = strides if isinstance(strides, int) else strides[i]
        dilation_rate_i = (
            dilation_rate
            if isinstance(dilation_rate, int)
            else dilation_rate[i]
        )
        (
            torch_padding,
            torch_output_padding,
        ) = _convert_conv_tranpose_padding_args_from_keras_to_torch(
            kernel_size=kernel_spatial_shape[i],
            stride=strides_i,
            dilation_rate=dilation_rate_i,
            padding=padding,
            output_padding=output_padding_i,
        )
        torch_paddings.append(torch_padding)
        torch_output_paddings.append(torch_output_padding)

    return torch_paddings, torch_output_paddings


def _get_output_shape_given_tf_padding(
    input_size, kernel_size, strides, padding, output_padding, dilation_rate
):
    if input_size is None:
        return None

    assert padding.lower() in {"valid", "same"}

    kernel_size = (kernel_size - 1) * dilation_rate + 1

    if padding.lower() == "valid":
        output_padding = (
            max(kernel_size, strides) - kernel_size
            if output_padding is None
            else output_padding
        )
        return (input_size - 1) * strides + kernel_size + output_padding

    else:
        if output_padding is None:
            return input_size * strides
        else:
            return (input_size - 1) * strides + kernel_size % 2 + output_padding


def compute_conv_transpose_output_shape(
    input_shape,
    kernel_size,
    filters,
    strides,
    padding,
    output_padding=None,
    data_format="channels_last",
    dilation_rate=1,
):
    num_spatial_dims = len(input_shape) - 2
    kernel_spatial_shape = kernel_size

    if isinstance(output_padding, int):
        output_padding = (output_padding,) * len(kernel_spatial_shape)
    if isinstance(strides, int):
        strides = (strides,) * num_spatial_dims
    if isinstance(dilation_rate, int):
        dilation_rate = (dilation_rate,) * num_spatial_dims

    if data_format == "channels_last":
        input_spatial_shape = input_shape[1:-1]
    else:
        input_spatial_shape = input_shape[2:]

    output_shape = []
    for i in range(num_spatial_dims):
        current_output_padding = (
            None if output_padding is None else output_padding[i]
        )

        shape_i = _get_output_shape_given_tf_padding(
            input_size=input_spatial_shape[i],
            kernel_size=kernel_spatial_shape[i],
            strides=strides[i],
            padding=padding,
            output_padding=current_output_padding,
            dilation_rate=dilation_rate[i],
        )
        output_shape.append(shape_i)

    if data_format == "channels_last":
        output_shape = [input_shape[0]] + output_shape + [filters]
    else:
        output_shape = [input_shape[0], filters] + output_shape
    return output_shape
b9be76a13 Convert Keras Core to Keras 3.
b9be76a13 Convert Keras Core to Keras 3.
jax                     0.4.30
jaxlib                  0.4.30
numpy                   2.0.2
pytest                  8.4.1
pytest-xdist            3.8.0
tensorflow              2.20.0

~~~

#### 11. bash

~~~
cd /testbed; python -c 'import torch; print(torch.__version__)'; which -a python python3; ls /opt /venv ~/ 2>/dev/null; find / -type d -name torch -not -path "*/testbed/*" 2>/dev/null | head; env | grep -i keras; grep -n "padding" -r keras/ops keras/backend --include=*.py | grep -v "_test.py\|/nn.py\|backend_utils\|operation_utils"
~~~

**Result 11**

~~~
exit code 0, 0.5s
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'torch'
/usr/local/bin/python
/usr/local/bin/python
/usr/local/bin/python3
/usr/local/bin/python3
/usr/bin/python3
/bin/python3
/opt:

/root/:
/usr/local/lib/python3.9/site-packages/scipy/_lib/array_api_compat/torch
keras/ops/math.py:863:            If not specified, no padding or clipping take place. Defaults to
keras/ops/image.py:266:        padding="valid",
keras/ops/image.py:275:        self.padding = padding
keras/ops/image.py:284:            padding=self.padding,
keras/ops/image.py:305:            padding=self.padding,
keras/ops/image.py:320:    padding="valid",
keras/ops/image.py:334:        padding: The type of padding algorithm to use: `"same"` or `"valid"`.
keras/ops/image.py:365:            padding=padding,
keras/ops/image.py:370:        image, size, strides, dilation_rate, padding, data_format=data_format
keras/ops/image.py:379:    padding="valid",
keras/ops/image.py:410:        padding=padding,
keras/backend/numpy/image.py:203:    padding = [
keras/backend/numpy/image.py:210:    shifted_coords = [c + p[0] for p, c in zip(padding, coordinates)]
keras/backend/numpy/image.py:218:            input, padding, mode=pad_mode, constant_values=fill_value
keras/backend/numpy/image.py:221:        padded = np.pad(input, padding, mode=pad_mode)
keras/backend/tensorflow/rnn.py:556:    timestep. If the data is left padded, or not a strict right padding (has
keras/backend/torch/numpy.py:751:        if pad_width_sum == 0:  # early break when no padding in higher order
keras/backend/torch/numpy.py:758:    # TODO: reflect and symmetric padding are implemented for padding the
keras/backend/torch/numpy.py:771:        # TODO: reflect and symmetric padding are only supported with float32/64
keras/backend/torch/math.py:167:    # with a shrinked axis.  With appropriate truncation/ padding, this

~~~

#### 12. bash

~~~
cd /testbed; cat keras/layers/pooling/base_pooling.py; sed -n 25,80p keras/utils/argument_validation.py; sed -n 685,870p keras/ops/nn_test.py; grep -n "padding" keras/ops/nn.py; grep -rnE "(backend\.nn|compute_conv_output_shape|compute_pooling_output_shape|compute_conv_transpose_output_shape)" keras --include=*.py | grep -E "conv|pool" | grep -v "import"; ls keras/ops/*util*; grep -rn "Invalid padding\|padding.*must be" keras --include=*_test.py
~~~

**Result 12**

~~~
exit code 1, 0.2s
from keras import backend
from keras import ops
from keras.layers.input_spec import InputSpec
from keras.layers.layer import Layer
from keras.ops.operation_utils import compute_pooling_output_shape
from keras.utils import argument_validation


class BasePooling(Layer):
    """Base pooling layer."""

    def __init__(
        self,
        pool_size,
        strides,
        pool_dimensions,
        pool_mode="max",
        padding="valid",
        data_format=None,
        name=None,
        **kwargs,
    ):
        super().__init__(name=name, **kwargs)

        self.pool_size = argument_validation.standardize_tuple(
            pool_size, pool_dimensions, "pool_size"
        )
        strides = pool_size if strides is None else strides
        self.strides = argument_validation.standardize_tuple(
            strides, pool_dimensions, "strides", allow_zero=True
        )
        self.pool_mode = pool_mode
        self.padding = padding
        self.data_format = backend.standardize_data_format(data_format)

        self.input_spec = InputSpec(ndim=pool_dimensions + 2)

    def call(self, inputs):
        if self.pool_mode == "max":
            return ops.max_pool(
                inputs,
                pool_size=self.pool_size,
                strides=self.strides,
                padding=self.padding,
                data_format=self.data_format,
            )
        elif self.pool_mode == "average":
            return ops.average_pool(
                inputs,
                pool_size=self.pool_size,
                strides=self.strides,
                padding=self.padding,
                data_format=self.data_format,
            )
        else:
            raise ValueError(
                "`pool_mode` must be either 'max' or 'average'. Received: "
                f"{self.pool_mode}."
            )

    def compute_output_shape(self, input_shape):
        return compute_pooling_output_shape(
            input_shape,
            self.pool_size,
            self.strides,
            self.padding,
            self.data_format,
        )

    def get_config(self):
        config = super().get_config()
        config.update(
            {
                "pool_size": self.pool_size,
                "padding": self.padding,
                "strides": self.strides,
                "data_format": self.data_format,
            }
        )
        return config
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
            knn.selu(x),
            [-1.1113307, 0.0, 1.050701, 2.101402, 3.152103],
        )

    def test_gelu(self):
        x = np.array([-1, 0, 1, 2, 3], dtype=np.float32)
        self.assertAllClose(
            knn.gelu(x),
            [-0.15880796, 0.0, 0.841192, 1.9545977, 2.9963627],
        )

    def test_softmax(self):
        x = np.array([[1, 2, 3], [1, 2, 3]], dtype=np.float32)
        self.assertAllClose(
            knn.softmax(x, axis=None),  # Reduce on all axes.
            [[0.045015, 0.122364, 0.33262], [0.045015, 0.122364, 0.33262]],
        )
        self.assertAllClose(
            knn.softmax(x, axis=0),
            [[0.5, 0.5, 0.5], [0.5, 0.5, 0.5]],
        )
        self.assertAllClose(
            knn.softmax(x, axis=-1),
            [
                [0.09003057, 0.24472848, 0.66524094],
                [0.09003057, 0.24472848, 0.66524094],
            ],
        )
        self.assertAllClose(
            knn.softmax(x),  # Default axis should be -1.
            [
                [0.09003057, 0.24472848, 0.66524094],
                [0.09003057, 0.24472848, 0.66524094],
            ],
        )

    def test_log_softmax(self):
        x = np.array([[1, 2, 3], [1, 2, 3]], dtype=np.float32)
        self.assertAllClose(
            knn.log_softmax(x, axis=None),  # Reduce on all axes.
            [
                [-3.100753, -2.100753, -1.100753],
                [-3.100753, -2.100753, -1.100753],
            ],
        )
        self.assertAllClose(
            knn.log_softmax(x, axis=0),
            [
                [-0.693147, -0.693147, -0.693147],
                [-0.693147, -0.693147, -0.693147],
            ],
        )
        self.assertAllClose(
            knn.log_softmax(x, axis=-1),
            [
                [-2.407606, -1.407606, -0.407606],
                [-2.407606, -1.407606, -0.407606],
            ],
        )
        self.assertAllClose(
            knn.log_softmax(x),  # Default axis should be -1.
            [
                [-2.407606, -1.4076
...[2452 characters omitted]...
ype=float).reshape([2, 20, 3])
        kernel = np.arange(24, dtype=float).reshape([4, 3, 2])

        outputs = knn.conv(
            inputs_1d,
            kernel,
            strides=strides,
            padding=padding,
            dilation_rate=dilation_rate,
        )
        expected = tf.nn.conv1d(
            inputs_1d,
            kernel,
            strides,
            padding=padding.upper(),
            dilations=dilation_rate,
        )
        self.assertAllClose(outputs, expected)

    def test_conv_2d(self):
        inputs_2d = np.arange(600, dtype=float).reshape([2, 10, 10, 3])
        kernel = np.arange(24, dtype=float).reshape([2, 2, 3, 2])

        outputs = knn.conv(inputs_2d, kernel, 1, padding="valid")
        expected = tf.nn.conv2d(inputs_2d, kernel, 1, padding="VALID")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, (1, 2), padding="valid")
        expected = tf.nn.conv2d(inputs_2d, kernel, (1, 2), padding="VALID")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, (1, 2), padding="same")
        expected = tf.nn.conv2d(inputs_2d, kernel, (1, 2), padding="SAME")
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(inputs_2d, kernel, 2, padding="same")
        expected = tf.nn.conv2d(inputs_2d, kernel, 2, padding="SAME")
        self.assertAllClose(outputs, expected)

        # Test group > 1.
        inputs_2d = np.ones([2, 10, 10, 4])
        kernel = np.ones([2, 2, 2, 6])
        outputs = knn.conv(
            inputs_2d, kernel, 2, padding="same", dilation_rate=1
        )
        expected = tf.nn.conv2d(
            inputs_2d, kernel, 2, padding="SAME", dilations=1
        )
        self.assertAllClose(outputs, expected)

        outputs = knn.conv(
            inputs_2d,
            kernel,
589:        padding="valid",
595:        self.padding = padding
603:            self.padding,
612:            self.padding,
623:    padding="valid",
644:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
645:            padding is applied, and `"same"` results in padding evenly to the
663:            padding,
666:    return backend.nn.max_pool(inputs, pool_size, strides, padding, data_format)
674:        padding="valid",
680:        self.padding = padding
688:            self.padding,
697:            self.padding,
713:    padding="valid",
734:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
735:            padding is applied, and `"same"` results in padding evenly to the
753:            padding,
757:        inputs, pool_size, strides, padding, data_format
765:        padding="valid",
771:        self.padding = padding
780:            padding=self.padding,
791:            self.padding,
803:    padding="valid",
825:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
826:            padding is applied, and `"same"` results in padding evenly to the
845:        return Conv(strides, padding, data_format, dilation_rate).symbolic_call(
849:        inputs, kernel, strides, padding, data_format, dilation_rate
857:        padding="valid",
863:        self.padding = padding
872:            self.padding,
883:            self.padding,
900:    padding="valid",
922:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
923:            padding is applied, and `"same"` results in padding evenly to the
943:            strides, padding, data_format, dilation_rate
949:        padding,
959:        padding="valid",
965:        self.padding = padding
975:            self.padding,
986:                self.padding,
1009:    padding="valid",
1035:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
1036:            padding is applied, and `"same"` results in padding evenly to the
1057:            padding,
1066:        padding,
1076:        padding="valid",
1077:        output_padding=None,
1083:        self.output_padding = output_padding
1084:        self.padding = padding
1097:            self.output_padding,
1098:            self.padding,
1111:            self.padding,
1112:            self.output_padding,
1129:    padding="valid",
1130:    output_padding=None,
1152:        padding: string, either `"valid"` or `"same"`. `"valid"` means no
1153:            padding is applied, and `"same"` results in padding evenly to the
1156:        output_padding: int or int tuple/list of `len(inputs_spatial_shape)`,
1157:            specifying the amount of padding along the height and width of
1159:            value for all spatial dimensions. The amount of output padding
1180:            strides, padding, output_padding, data_format, dilation_rate
1186:        padding,
1187:        output_padding,
keras/ops/operation_utils.py:9:def compute_pooling_output_shape(
keras/ops/operation_utils.py:37:    >>> compute_pooling_output_shape((1, 4, 4, 1), (2, 2))
keras/ops/operation_utils.py:41:    >>> compute_pooling_output_shape((1, 4, 4, 1), (2, 2), strides=(1, 1))
keras/ops/operation_utils.py:45:    >>> compute_pooling_output_shape((32, 4, 4, 3), (2, 2))
keras/ops/operation_utils.py:98:def compute_conv_output_shape(
keras/ops/image.py:300:        out_shape = compute_conv_output_shape(
keras/ops/image.py:406:    patches = backend.nn.conv(
keras/ops/operation_utils_test.py:21:    def test_compute_pooling_output_shape(self):
keras/ops/operation_utils_test.py:25:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/operation_utils_test.py:31:    def test_compute_pooling_output_shape_with_none(self):
keras/ops/operation_utils_test.py:35:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/operation_utils_test.py:41:    def test_compute_pooling_output_shape_valid_padding(self):
keras/ops/operation_utils_test.py:45:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/operation_utils_test.py:50:    def test_compute_pooling_output_shape_channels_last(self):
keras/ops/operation_utils_test.py:54:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/operation_utils_test.py:63:    def test_compute_pooling_output_shape_same_padding_stride1(self):
keras/ops/operation_utils_test.py:67:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/operation_utils_test.py:76:    def test_compute_conv_output_shape(self):
keras/ops/operation_utils_test.py:81:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/operation_utils_test.py:87:    def test_compute_conv_output_shape_with_none(self):
keras/ops/operation_utils_test.py:92:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/operation_utils_test.py:98:    def test_compute_conv_output_shape_valid_padding(self):
keras/ops/operation_utils_test.py:103:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/operation_utils_test.py:108:    def test_compute_conv_output_shape_channels_last(self):
keras/ops/operation_utils_test.py:113:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/operation_utils_test.py:123:    def test_compute_conv_output_shape_same_padding_stride1(self):
keras/ops/operation_utils_test.py:128:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/nn.py:9:    compute_conv_transpose_output_shape,
keras/ops/nn.py:599:        return backend.nn.max_pool(
keras/ops/nn.py:608:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/nn.py:666:    return backend.nn.max_pool(inputs, pool_size, strides, padding, data_format)
keras/ops/nn.py:684:        return backend.nn.average_pool(
keras/ops/nn.py:693:        output_shape = operation_utils.compute_pooling_output_shape(
keras/ops/nn.py:756:    return backend.nn.average_pool(
keras/ops/nn.py:776:        return backend.nn.conv(
keras/ops/nn.py:786:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/nn.py:848:    return backend.nn.conv(
keras/ops/nn.py:868:        return backend.nn.depthwise_conv(
keras/ops/nn.py:878:        output_shape = operation_utils.compute_conv_output_shape(
keras/ops/nn.py:945:    return backend.nn.depthwise_conv(
keras/ops/nn.py:970:        return backend.nn.separable_conv(
keras/ops/nn.py:1061:    return backend.nn.separable_conv(
keras/ops/nn.py:1093:        return backend.nn.conv_transpose(
keras/ops/nn.py:1106:        output_shape = compute_conv_transpose_output_shape(
keras/ops/nn.py:1182:    return backend.nn.conv_transpose(
keras/layers/rnn/conv_lstm.py:288:        conv_output_shape = operation_utils.compute_conv_output_shape(
keras/layers/pooling/base_pooling.py:62:        return compute_pooling_output_shape(
keras/layers/convolutional/base_conv.py:235:        return compute_conv_output_shape(
keras/layers/convolutional/base_separable_conv.py:243:        return compute_conv_output_shape(
keras/layers/convolutional/base_depthwise_conv.py:231:        return compute_conv_output_shape(
keras/layers/convolutional/base_conv_transpose.py:10:    compute_conv_transpose_output_shape,
keras/layers/convolutional/base_conv_transpose.py:215:        return compute_conv_transpose_output_shape(
keras/layers/convolutional/conv_transpose_test.py:12:    compute_conv_transpose_output_shape,
keras/layers/convolutional/conv_transpose_test.py:286:        _, h_out, _ = compute_conv_transpose_output_shape(
keras/layers/convolutional/conv_transpose_test.py:361:        _, h_out, w_out, _ = compute_conv_transpose_output_shape(
keras/layers/convolutional/conv_transpose_test.py:452:        _, h_out, w_out, d_out, _ = compute_conv_transpose_output_shape(
keras/backend/common/backend_utils.py:212:def compute_conv_transpose_output_shape(
keras/backend/tensorflow/nn.py:8:    compute_conv_transpose_output_shape,
keras/backend/tensorflow/nn.py:396:    output_shape = compute_conv_transpose_output_shape(
keras/ops/operation_utils.py
keras/ops/operation_utils_test.py

~~~

#### 13. bash

~~~
cd /testbed; sed -n 255,425p keras/ops/image.py; grep -n "extract_patches" -A45 keras/ops/image_test.py; sed -n 135,160p keras/layers/convolutional/conv1d.py; sed -n 1,30p keras/ops/nn.py; sed -n 1,20p keras/ops/image.py; sed -n 1,10p keras/utils/argument_validation.py; sed -n 1110,1120p keras/ops/nn.py
~~~

**Result 13**

~~~
exit code 0, 0.2s
        fill_value=fill_value,
        data_format=data_format,
    )


class ExtractPatches(Operation):
    def __init__(
        self,
        size,
        strides=None,
        dilation_rate=1,
        padding="valid",
        data_format="channels_last",
    ):
        super().__init__()
        if isinstance(size, int):
            size = (size, size)
        self.size = size
        self.strides = strides
        self.dilation_rate = dilation_rate
        self.padding = padding
        self.data_format = data_format

    def call(self, image):
        return _extract_patches(
            image=image,
            size=self.size,
            strides=self.strides,
            dilation_rate=self.dilation_rate,
            padding=self.padding,
            data_format=self.data_format,
        )

    def compute_output_spec(self, image):
        image_shape = image.shape
        if not self.strides:
            strides = (self.size[0], self.size[1])
        if self.data_format == "channels_last":
            channels_in = image.shape[-1]
        else:
            channels_in = image.shape[-3]
        if len(image.shape) == 3:
            image_shape = (1,) + image_shape
        filters = self.size[0] * self.size[1] * channels_in
        kernel_size = (self.size[0], self.size[1])
        out_shape = compute_conv_output_shape(
            image_shape,
            filters,
            kernel_size,
            strides=strides,
            padding=self.padding,
            data_format=self.data_format,
            dilation_rate=self.dilation_rate,
        )
        if len(image.shape) == 3:
            out_shape = out_shape[1:]
        return KerasTensor(shape=out_shape, dtype=image.dtype)


@keras_export("keras.ops.image.extract_patches")
def extract_patches(
    image,
    size,
    strides=None,
    dilation_rate=1,
    padding="valid",
    data_format="channels_last",
):
    """Extracts patches from the image(s).

    Args:
        image: Input image or batch of images. Must be 3D or 4D.
        size: Patch size int or tuple (patch_height, patch_widht)
        strides: strides along height and width. If not specified, or
            if `None`, it defaults to the same value as `size`.
        dilation_rate: This is the input stride, specifying how far two
            consecutive patch samples are in the input. For value other than 1,
            strides must be 1. NOTE: `strides > 1` is not supported in
            conjunction with `dilation_rate > 1`
        padding: The type of padding algorithm to use: `"same"` or `"valid"`.
        data_format: string, either `"channels_last"` or `"channels_first"`.
            The ordering of the dimensions in the inputs. `"channels_last"`
            corresponds to inputs with shape `(batch, height, width, channels)`
            while `"channels_first"` corresponds to inputs with shape
            `(batch, channels, height, weight)`. It defaults to the
            `image_data_format` value found in your Keras config file at
            `~/.keras/keras.json`. If you never set it, then it will be
            `"channels_last"`.

    Returns:
        Extracted patches 3D (if not batched) or 4D (if batched)

    Examples:

    >>> image = np.random.random(
    ...     (2, 20, 20, 3)
    ... ).astype("float32") # batch of 2 RGB images
    >>> patches = keras.ops.image.extract_patches(image, (5, 5))
    >>> patches.shape
    (2, 4, 4, 75)
    >>> image = np.random.random((20, 20, 3)).astype("float32") # 1 RGB image
    >>> patches = keras.ops.image.extract_patches(image, (3, 3), (1, 1))
    >>> patches.shape
    (18, 18, 27)
    """
    if any_symbolic_tensors((image,)):
        return ExtractPatches(
            size=size,
            strides=strides,
            dilation_rate=dilation_rate,
            padding=padding,
            data_format=data_format,
        ).symbolic_call(image)

    return _extract_patches(
        image, size, strides, dilation_rate, padding, data_format=data_format
    )


def _extract_patches(
    image,
    size,
    strides=None,
    dilation_rate=1,
    padding="valid",
    data_format="channels_last",
):
    if isinstance(size, int):
        patch_h = patch_w = size
    elif len(size) == 2:
        patch_h, patch_w = size[0], size[1]
    else:
        raise TypeError(
            "Invalid `size` argument. Expected an "
            f"int or a tuple of length 2. Received: size={size}"
        )
    if data_format == "channels_last":
        channels_in = image.shape[-1]
    elif data_format == "channels_first":
        channels_in = image.shape[-3]
    if not strides:
        strides = size
    out_dim = patch_h * patch_w * channels_in
    kernel = backend.numpy.eye(out_dim)
    kernel = backend.numpy.reshape(
        kernel, (patch_h, patch_w, channels_in, out_dim)
    )
    _unbatched = False
    if len(image.shape) == 3:
        _unbatched = True
        image = backend.numpy.expand_dims(image, axis=0)
    patches = backend.nn.conv(
        inputs=image,
        kernel=kernel,
        strides=strides,
        padding=padding,
        data_format=data_format,
        dilation_rate=dilation_rate,
    )
    if _unbatched:
        patches = backend.numpy.squeeze(patches, axis=0)
    return patches


class MapCoordinates(Operation):
    def __init__(self, order, fill_mode="constant", fill_value=0):
        super().__init__()
        self.order = order
        self.fill_mode = fill_mode
        self.fill_value = fill_value

31:    def test_extract_patches(self):
32-        x = KerasTensor([None, 20, 20, 3])
33-        p_h, p_w = 5, 5
34:        out = kimage.extract_patches(x, (p_h, p_w))
35-        self.assertEqual(out.shape, (None, 4, 4, 75))
36:        out = kimage.extract_patches(x, 5)
37-        self.assertEqual(out.shape, (None, 4, 4, 75))
38-
39-    def test_map_coordinates(self):
40-        input = KerasTensor([20, 20, None])
41-        coordinates = KerasTensor([3, 15, 15, None])
42-        out = kimage.map_coordinates(input, coordinates, 0)
43-        self.assertEqual(out.shape, coordinates.shape[1:])
44-
45-
46-class ImageOpsStaticShapeTest(testing.TestCase):
47-    def test_resize(self):
48-        x = KerasTensor([20, 20, 3])
49-        out = kimage.resize(x, size=(15, 15))
50-        self.assertEqual(out.shape, (15, 15, 3))
51-
52-    def test_affine_transform(self):
53-        x = KerasTensor([20, 20, 3])
54-        transform = KerasTensor([8])
55-        out = kimage.affine_transform(x, transform)
56-        self.assertEqual(out.shape, (20, 20, 3))
57-
58:    def test_extract_patches(self):
59-        x = KerasTensor([20, 20, 3])
60-        p_h, p_w = 5, 5
61:        out = kimage.extract_patches(x, (p_h, p_w))
62-        self.assertEqual(out.shape, (4, 4, 75))
63:        out = kimage.extract_patches(x, 5)
64-        self.assertEqual(out.shape, (4, 4, 75))
65-
66-    def test_map_coordinates(self):
67-        input = KerasTensor([20, 20, 3])
68-        coordinates = KerasTensor([3, 15, 15, 3])
69-        out = kimage.map_coordinates(input, coordinates, 0)
70-        self.assertEqual(out.shape, coordinates.shape[1:])
71-
72-
73-AFFINE_TRANSFORM_INTERPOLATIONS = {  # map to order
74-    "nearest": 0,
75-    "bilinear": 1,
76-}
77-
78-
79-def _compute_affine_transform_coordinates(image, transform):
80-    need_squeeze = False
81-    if len(image.shape) == 3:  # unbatched
82-        need_squeeze = True
83-        image = np.expand_dims(image, axis=0)
84-        transform = np.expand_dims(transform, axis=0)
85-    batch_size = image.shape[0]
86-    # get indices
87-    meshgrid = np.meshgrid(
88-        *[np.arange(size) for size in image.shape[1:]], indexing="ij"
89-    )
90-    indices = np.concatenate(
91-        [np.expand_dims(x, axis=-1) for x in meshgrid], axis=-1
92-    )
93-    indices = np.tile(indices, (batch_size, 1, 1, 1, 1))
94-    # swap the values
95-    transform[:, 4], transform[:, 0] = (
96-        transform[:, 0].copy(),
97-        transform[:, 4].copy(),
98-    )
99-    transform[:, 5], transform[:, 2] = (
100-        transform[:, 2].copy(),
101-        transform[:, 5].copy(),
102-    )
103-    # deal with transform
104-    transform = np.pad(transform, pad_width=[[0, 0], [0, 1]], constant_values=1)
105-    transform = np.reshape(transform, (batch_size, 3, 3))
106-    offset = np.pad(transform[:, 0:2, 2], pad_width=[[0, 0], [0, 1]])
107-    transform[:, 0:2, 2] = 0
108-    # transform the indices
--
339:    def test_extract_patches(
340-        self, size, strides, dilation_rate, padding, data_format
341-    ):
342-        if (
343-            data_format == "channels_first"
344-            and backend.backend() == "tensorflow"
345-        ):
346-            pytest.skip("channels_first unsupported on CPU with TF")
347-
348-        if (
349-            isinstance(strides, tuple)
350-            and backend.backend() == "tensorflow"
351-            and dilation_rate > 1
352-        ):
353-            pytest.skip("dilation_rate>1 with strides>1 not supported with TF")
354-        if data_format == "channels_first":
355-            image = np.random.uniform(size=(1, 3, 20, 20))
356-        else:
357-            image = np.random.uniform(size=(1, 20, 20, 3))
358-        patch_h, patch_w = size[0], size[1]
359-        if strides is None:
360-            strides_h, strides_w = patch_h, patch_w
361-        else:
362-            strides_h, strides_w = strides[0], strides[1]
363-
364:        patches_out = kimage.extract_patches(
365-            backend.convert_to_tensor(image, dtype="float32"),
366-            size=size,
367-            strides=strides,
368-            dilation_rate=dilation_rate,
369-            padding=padding,
370-            data_format=data_format,
371-        )
372-        if data_format == "channels_first":
373-            patches_out = backend.numpy.transpose(
374-                patches_out, axes=[0, 2, 3, 1]
375-            )
376-        if data_format == "channels_first":
377-            image = np.transpose(image, [0, 2, 3, 1])
378:        patches_ref = tf.image.extract_patches(
379-            image,
380-            sizes=(1, patch_h, patch_w, 1),
381-            strides=(1, strides_h, strides_w, 1),
382-            rates=(1, dilation_rate, dilation_rate, 1),
383-            padding=padding.upper(),
384-        )
385-        self.assertEqual(tuple(patches_out.shape), tuple(patches_ref.shape))
386-        self.assertAllClose(
387-            patches_ref.numpy(), backend.convert_to_numpy(patches_out), atol=0.3
388-        )
389-
390-    @parameterized.product(
391-        # (input_shape, coordinates_shape)
392-        shape=[((5,), (7,)), ((3, 4, 5), (2, 3, 4))],
393-        # TODO: scipy.ndimage.map_coordinates does not support float16
394-        # TODO: torch cpu does not support round & floor for float16
395-        dtype=["uint8", "int32", "float32"],
396-        order=[0, 1],
397-        fill_mode=["constant", "nearest", "wrap", "mirror", "reflect"],
398-    )
399-    def test_map_coordinates(self, shape, dtype, order, fill_mode):
400-        input_shape, coordinates_shape = shape
401-        input = np.arange(math.prod(input_shape), dtype=dtype).reshape(
402-            input_shape
403-        )
404-        coordinates_dtype = "float32" if "int" in dtype else dtype
405-        coordinates = [
406-            (size - 1)
407-            * np.random.uniform(size=coordinates_shape).astype(
408-                coordinates_dtype
409-            )
410-            for size in input_shape
411-        ]
412-        output = kimage.map_coordinates(input, coordinates, order, fill_mode)
413-        expected = _fixed_map_coordinates(input, coordinates, order, fill_mode)
414-
415-        self.assertAllClose(output, expected)
        left_pad = self.dilation_rate[0] * (self.kernel_size[0] - 1)
        if self.data_format == "channels_last":
            causal_padding = [[0, 0], [left_pad, 0], [0, 0]]
        else:
            causal_padding = [[0, 0], [0, 0], [left_pad, 0]]
        return causal_padding

    def call(self, inputs):
        padding = self.padding
        if self.padding == "causal":
            # Apply causal padding to inputs.
            inputs = ops.pad(inputs, self._compute_causal_padding())
            padding = "valid"

        outputs = ops.conv(
            inputs,
            self.kernel,
            strides=list(self.strides),
            padding=padding,
            dilation_rate=self.dilation_rate,
            data_format=self.data_format,
        )

        if self.use_bias:
            if self.data_format == "channels_last":
                bias_shape = (1,) * (self.rank + 1) + (self.filters,)
"""Commonly-used neural network operations not included in NumPy."""

from keras import backend
from keras.api_export import keras_export
from keras.backend import KerasTensor
from keras.backend import any_symbolic_tensors
from keras.backend import standardize_data_format
from keras.backend.common.backend_utils import (
    compute_conv_transpose_output_shape,
)
from keras.ops import operation_utils
from keras.ops.operation import Operation
from keras.ops.operation_utils import reduce_shape


class Relu(Operation):
    def call(self, x):
        return backend.nn.relu(x)

    def compute_output_spec(self, x):
        return KerasTensor(x.shape, dtype=x.dtype)


@keras_export(["keras.ops.relu", "keras.ops.nn.relu"])
def relu(x):
    """Rectified linear unit activation function.

    It is defined as `f(x) = max(0, x)`.

    Args:
from keras import backend
from keras.api_export import keras_export
from keras.backend import KerasTensor
from keras.backend import any_symbolic_tensors
from keras.ops.operation import Operation
from keras.ops.operation_utils import compute_conv_output_shape


class Resize(Operation):
    def __init__(
        self,
        size,
        interpolation="bilinear",
        antialias=False,
        data_format="channels_last",
    ):
        super().__init__()
        self.size = tuple(size)
        self.interpolation = interpolation
        self.antialias = antialias
def standardize_tuple(value, n, name, allow_zero=False):
    """Transforms non-negative/positive integer/integers into an integer tuple.

    Args:
        value: int or iterable of ints. The value to validate and convert.
        n: int. The size of the tuple to be returned.
        name: string. The name of the argument being validated, e.g. "strides"
            or "kernel_size". This is only used to format error messages.
        allow_zero: bool, defaults to False. A ValueError will raised if zero is
            received and this param is False.
            self.strides,
            self.padding,
            self.output_padding,
            self.data_format,
            self.dilation_rate,
        )
        return KerasTensor(output_shape, dtype=inputs.dtype)


@keras_export(
    [

~~~

#### 14. bash

~~~
cd /testbed; sed -n 575,635p keras/ops/nn_test.py; sed -n 755,815p keras/ops/nn_test.py; sed -n 1,130p keras/layers/pooling/max_pooling_test.py; sed -n 1085,1105p keras/ops/nn.py; ls keras/utils/argument_validation*
~~~

**Result 14**

~~~
exit code 0, 0.2s
        unbatched_input = KerasTensor(
            [
                5,
            ]
        )
        self.assertEqual(knn.multi_hot(unbatched_input, 5, -1).shape, (5,))
        self.assertEqual(knn.multi_hot(x, 5).shape, (2, 1, 5))
        self.assertEqual(knn.multi_hot(x, 5, 1).shape, (2, 3, 1))
        self.assertEqual(knn.multi_hot(x, 5, 2).shape, (2, 5, 1))

    def test_one_hot(self):
        x = KerasTensor([2, 3, 1])
        self.assertEqual(knn.one_hot(x, 5).shape, (2, 3, 1, 5))
        self.assertEqual(knn.one_hot(x, 5, 1).shape, (2, 5, 3, 1))
        self.assertEqual(knn.one_hot(x, 5, 2).shape, (2, 3, 5, 1))

    def test_binary_crossentropy(self):
        x1 = KerasTensor([2, 3, 1])
        x2 = KerasTensor([2, 3, 1])
        self.assertEqual(knn.binary_crossentropy(x1, x2).shape, (2, 3, 1))

    def test_categorical_crossentropy(self):
        x1 = KerasTensor([2, 3, 4])
        x2 = KerasTensor([2, 3, 4])
        self.assertEqual(knn.categorical_crossentropy(x1, x2).shape, (2, 3))

    def test_sparse_categorical_crossentropy(self):
        x1 = KerasTensor([2, 3], dtype="int32")
        x2 = KerasTensor([2, 3, 4])
        self.assertEqual(
            knn.sparse_categorical_crossentropy(x1, x2).shape, (2, 3)
        )

    def test_moments(self):
        x = KerasTensor([2, 3, 4])
        self.assertEqual(knn.moments(x, axes=[0])[0].shape, (3, 4))
        self.assertEqual(knn.moments(x, axes=[0, 1])[0].shape, (4,))
        self.assertEqual(
            knn.moments(x, axes=[0, 1], keepdims=True)[0].shape, (1, 1, 4)
        )


class NNOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):
    def test_relu(self):
        x = np.array([-1, 0, 1, 2, 3], dtype=np.float32)
        self.assertAllClose(knn.relu(x), [0, 0, 1, 2, 3])

    def test_relu6(self):
        x = np.array([-1, 0, 1, 2, 3, 4, 5, 6, 7], dtype=np.float32)
        self.assertAllClose(knn.relu6(x), [0, 0, 1, 2, 3, 4, 5, 6, 6])

    def test_sigmoid(self):
        x = np.array([-1, 0, 1, 2, 3], dtype=np.float32)
        self.assertAllClose(
            knn.sigmoid(x), [0.26894143, 0.5, 0.7310586, 0.880797, 0.95257413]
        )

    def test_softplus(self):
        x = np.array([-1, 0, 1, 2, 3], dtype=np.float32)
        self.assertAllClose(
            knn.softplus(x),
        self.assertAllClose(
            knn.max_pool(x, 2, 1, padding="valid"),
            tf.nn.max_pool1d(x, 2, 1, padding="VALID"),
        )
        self.assertAllClose(
            knn.max_pool(x, 2, 2, padding="same"),
            tf.nn.max_pool1d(x, 2, 2, padding="SAME"),
        )

        # Test 2D max pooling.
        x = np.arange(540, dtype=float).reshape([2, 10, 9, 3])
        self.assertAllClose(
            knn.max_pool(x, 2, 1, padding="valid"),
            tf.nn.max_pool2d(x, 2, 1, padding="VALID"),
        )
        self.assertAllClose(
            knn.max_pool(x, 2, (2, 1), padding="same"),
            tf.nn.max_pool2d(x, 2, (2, 1), padding="SAME"),
        )

    def test_average_pool_valid_padding(self):
        # Test 1D max pooling.
        x = np.arange(120, dtype=float).reshape([2, 20, 3])
        self.assertAllClose(
            knn.average_pool(x, 2, 1, padding="valid"),
            tf.nn.avg_pool1d(x, 2, 1, padding="VALID"),
        )

        # Test 2D max pooling.
        x = np.arange(540, dtype=float).reshape([2, 10, 9, 3])
        self.assertAllClose(
            knn.average_pool(x, 2, 1, padding="valid"),
            tf.nn.avg_pool2d(x, 2, 1, padding="VALID"),
        )

    @pytest.mark.skipif(
        backend.backend() == "torch",
        reason="Torch outputs differently from TF when using `same` padding.",
    )
    def test_average_pool_same_padding(self):
        # Test 1D max pooling.
        x = np.arange(120, dtype=float).reshape([2, 20, 3])
        self.assertAllClose(
            knn.average_pool(x, 2, 2, padding="same"),
            tf.nn.avg_pool1d(x, 2, 2, padding="SAME"),
        )

        # Test 2D max pooling.
        x = np.arange(540, dtype=float).reshape([2, 10, 9, 3])
        self.assertAllClose(
            knn.average_pool(x, 2, (2, 1), padding="same"),
            tf.nn.avg_pool2d(x, 2, (2, 1), padding="SAME"),
        )

    @parameterized.product(
        strides=(1, 2, 3),
        padding=("valid", "same"),
        dilation_rate=(1, 2),
    )
    def test_conv_1d(self, strides, padding, dilation_rate):
        if strides > 1 and dilation_rate > 1:
import numpy as np
import pytest
from absl.testing import parameterized
from numpy.lib.stride_tricks import as_strided

from keras import layers
from keras import testing


@pytest.mark.requires_trainable_backend
class MaxPoolingBasicTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters(
        (2, 1, "valid", "channels_last", (3, 5, 4), (3, 4, 4)),
        (2, 1, "same", "channels_first", (3, 5, 4), (3, 5, 4)),
        ((2,), (2,), "valid", "channels_last", (3, 5, 4), (3, 2, 4)),
    )
    def test_max_pooling1d(
        self,
        pool_size,
        strides,
        padding,
        data_format,
        input_shape,
        output_shape,
    ):
        self.run_layer_test(
            layers.MaxPooling1D,
            init_kwargs={
                "pool_size": pool_size,
                "strides": strides,
                "padding": padding,
                "data_format": data_format,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    @parameterized.parameters(
        (2, 1, "valid", "channels_last", (3, 5, 5, 4), (3, 4, 4, 4)),
        (2, 1, "same", "channels_first", (3, 5, 5, 4), (3, 5, 5, 4)),
        ((2, 3), (2, 2), "valid", "channels_last", (3, 5, 5, 4), (3, 2, 2, 4)),
    )
    def test_max_pooling2d(
        self,
        pool_size,
        strides,
        padding,
        data_format,
        input_shape,
        output_shape,
    ):
        self.run_layer_test(
            layers.MaxPooling2D,
            init_kwargs={
                "pool_size": pool_size,
                "strides": strides,
                "padding": padding,
                "data_format": data_format,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
        )

    @parameterized.parameters(
        (2, 1, "valid", "channels_last", (3, 5, 5, 5, 4), (3, 4, 4, 4, 4)),
        (2, 1, "same", "channels_first", (3, 5, 5, 5, 4), (3, 5, 5, 5, 4)),
        (
            (2, 3, 2),
            (2, 2, 1),
            "valid",
            "channels_last",
            (3, 5, 5, 5, 4),
            (3, 2, 2, 4, 4),
        ),
    )
    def test_max_pooling3d(
        self,
        pool_size,
        strides,
        padding,
        data_format,
        input_shape,
        output_shape,
    ):
        self.run_layer_test(
            layers.MaxPooling3D,
            init_kwargs={
                "pool_size": pool_size,
                "strides": strides,
                "padding": padding,
                "data_format": data_format,
            },
            input_shape=input_shape,
            expected_output_shape=output_shape,
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_losses=0,
            supports_masking=False,
            # Incomplete op support on tensorflow.
            run_mixed_precision_check=False,
        )


class MaxPoolingCorrectnessTest(testing.TestCase, parameterized.TestCase):
    def _same_padding(self, input_size, pool_size, stride):
        if input_size % stride == 0:
            return max(pool_size - stride, 0)
        else:
            return max(pool_size - (input_size % stride), 0)

    def _np_maxpool1d(self, x, pool_size, strides, padding, data_format):
        if data_format == "channels_first":
            x = x.swapaxes(1, 2)
        if isinstance(pool_size, (tuple, list)):
            pool_size = pool_size[0]
        if isinstance(strides, (tuple, list)):
            h_stride = strides[0]
        else:
            h_stride = strides

        if padding == "same":
            n_batch, h_x, ch_x = x.shape
        self.data_format = data_format
        self.dilation_rate = dilation_rate

    def call(
        self,
        inputs,
        kernel,
    ):
        return backend.nn.conv_transpose(
            inputs,
            kernel,
            self.strides,
            self.output_padding,
            self.padding,
            self.data_format,
            self.dilation_rate,
        )

    def compute_output_spec(self, inputs, kernel):
        kernel_size = kernel.shape[:-2]
        filters = kernel.shape[-2]
keras/utils/argument_validation.py

~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax numpy; do echo == $b; KERAS_BACKEND=$b python -m pytest -q -n 4 keras/ops keras/layers/pooling keras/layers/convolutional keras/layers/rnn 2>&1 | tail -25; done",
 "timeout_s": 1800
}
~~~

**Result 15**

~~~
exit code 0, 207.6s
== tensorflow
kwds = {'equal_nan': True, 'err_msg': '', 'header': 'Not equal to tolerance rtol=1e-06, atol=1e-06', 'strict': False, ...}

    @wraps(func)
    def inner(*args, **kwds):
        with self._recreate_cm():
>           return func(*args, **kwds)
E           AssertionError:
E           Not equal to tolerance rtol=1e-06, atol=1e-06
E
E           Mismatched elements: 96 / 120 (80%)
E           Max absolute difference among violations: 0.8
E           Max relative difference among violations: inf
E            ACTUAL: array([[[[0. , 0. , 0. , 0. ],
E                    [0. , 0. , 0. , 0. ],
E                    [0. , 0. , 0. , 0. ]],...
E            DESIRED: array([[[[0, 0, 0, 0],
E                    [0, 0, 0, 0],
E                    [0, 0, 0, 0]],...

/usr/local/lib/python3.9/contextlib.py:79: AssertionError
=========================== short test summary info ============================
FAILED keras/ops/math_test.py::MathOpsCorrectnessTest::test_istft1 - Assertio...
FAILED keras/ops/math_test.py::MathOpsCorrectnessTest::test_istft2 - Assertio...
FAILED keras/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace
================= 3 failed, 2326 passed, 104 skipped in 58.44s =================
== jax
[gw1] [ 99%] PASSED keras/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_correctness
keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_single_state_stack
[gw0] [ 99%] PASSED keras/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_pass_initial_state
keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_single_state_stack
[gw1] [ 99%] PASSED keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_single_state_stack
keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_two_states_stack
[gw0] [ 99%] PASSED keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_single_state_stack
keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_basics
[gw1] [ 99%] PASSED keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_statefullness_two_states_stack
keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_build
[gw1] [ 99%] PASSED keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_build
keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_masking
[gw0] [ 99%] PASSED keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_basics
keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_correctness
[gw0] [ 99%] PASSED keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_correctness
[gw1] [ 99%] PASSED keras/layers/rnn/time_distributed_test.py::TimeDistributedTest::test_masking
[gw3] [ 99%] PASSED keras/layers/rnn/conv_lstm3d_test.py::ConvLSTM1DTest::test_basics
keras/layers/rnn/conv_lstm3d_test.py::ConvLSTM1DTest::test_correctness
[gw3] [ 99%] PASSED keras/layers/rnn/conv_lstm3d_test.py::ConvLSTM1DTest::test_correctness
[gw2] [ 99%] PASSED keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_basics
keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_two_states_stack
[gw2] [100%] PASSED keras/layers/rnn/stacked_rnn_cells_test.py::StackedRNNTest::test_correctness_two_states_stack Using JAX backend.


================ 2248 passed, 185 skipped in 102.37s (0:01:42) =================
== numpy
    return _wrapfunc(a, 'clip', a_min, a_max, out=out, **kwargs)
/usr/local/lib/python3.9/site-packages/numpy/_core/fromnumeric.py:57: in _wrapfunc
    return bound(*args, **kwds)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

a = array([1], dtype=uint8), min = -2, max = 2, out = None, kwargs = {}

    def _clip(a, min=None, max=None, out=None, **kwargs):
        if min is None and max is None:
            raise ValueError("One of max or min must be given")

        if min is None:
            return um.minimum(a, max, out=out, **kwargs)
        elif max is None:
            return um.maximum(a, min, out=out, **kwargs)
        else:
>           return um.clip(a, min, max, out=out, **kwargs)
E           OverflowError: Python integer -2 out of bounds for uint8

/usr/local/lib/python3.9/site-packages/numpy/_core/_methods.py:108: OverflowError
=========================== short test summary info ============================
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip10 - OverflowError: ...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip7 - OverflowError: P...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip9 - OverflowError: P...
================= 3 failed, 2177 passed, 253 skipped in 30.53s =================

~~~

**Assistant**

~~~
Torch isn't installed here, so I'll pin the contract at the shared op layer, which every backend goes through. I'm writing the tests first.
~~~

#### 16. bash

~~~
cd /testbed; tail -30 keras/ops/nn_test.py; sed -n 130,300p keras/layers/pooling/max_pooling_test.py; sed -n 255,320p keras/layers/pooling/average_pooling_test.py; grep -n "^class\|ValueError" keras/layers/pooling/*_test.py; sed -n 325,340p keras/ops/image_test.py
~~~

**Result 16**

~~~
exit code 0, 0.3s
        self.assertAllClose(variance, np.var(x, axis=0), atol=1e-5, rtol=1e-5)

        # Test global statistics for 4D moments (batch, height, width, channels)
        x = np.random.uniform(size=(2, 28, 28, 3)).astype(np.float32)
        mean, variance = knn.moments(x, axes=[0, 1, 2])
        expected_mean = np.mean(x, axis=(0, 1, 2))
        expected_variance = np.var(x, axis=(0, 1, 2))
        self.assertAllClose(mean, expected_mean, atol=1e-5, rtol=1e-5)
        self.assertAllClose(variance, expected_variance, atol=1e-5, rtol=1e-5)

        # Test keepdims
        x = np.random.uniform(size=(2, 28, 28, 3)).astype(np.float32)
        mean, variance = knn.moments(x, axes=[0, 1, 2], keepdims=True)
        expected_mean = np.mean(x, axis=(0, 1, 2), keepdims=True)
        expected_variance = np.var(x, axis=(0, 1, 2), keepdims=True)
        self.assertAllClose(mean, expected_mean, atol=1e-5, rtol=1e-5)
        self.assertAllClose(variance, expected_variance, atol=1e-5, rtol=1e-5)

        # Test float16 which causes overflow
        x = np.array(
            [-741.0, 353.2, 1099.0, -1807.0, 502.8, -83.4, 333.5, -130.9],
            dtype=np.float16,
        )
        mean, variance = knn.moments(x, axes=[0])
        expected_mean = np.mean(x.astype(np.float32)).astype(np.float16)
        # the output variance is clipped to the max value of np.float16 because
        # it is overflowed
        expected_variance = np.finfo(np.float16).max
        self.assertAllClose(mean, expected_mean, atol=1e-5, rtol=1e-5)
        self.assertAllClose(variance, expected_variance, atol=1e-5, rtol=1e-5)
            n_batch, h_x, ch_x = x.shape
            pad_value = self._same_padding(h_x, pool_size, h_stride)
            npad = [(0, 0)] * x.ndim
            npad[1] = (0, pad_value)
            x = np.pad(
                x, pad_width=npad, mode="constant", constant_values=-np.inf
            )

        n_batch, h_x, ch_x = x.shape
        out_h = int((h_x - pool_size) / h_stride) + 1

        stride_shape = (n_batch, out_h, ch_x, pool_size)
        strides = (
            x.strides[0],
            h_stride * x.strides[1],
            x.strides[2],
            x.strides[1],
        )
        windows = as_strided(x, shape=stride_shape, strides=strides)
        out = np.max(windows, axis=(3,))
        if data_format == "channels_first":
            out = out.swapaxes(1, 2)
        return out

    def _np_maxpool2d(self, x, pool_size, strides, padding, data_format):
        if data_format == "channels_first":
            x = x.transpose((0, 2, 3, 1))
        if isinstance(pool_size, int):
            pool_size = (pool_size, pool_size)
        if isinstance(strides, int):
            strides = (strides, strides)

        h_pool_size, w_pool_size = pool_size
        h_stride, w_stride = strides
        if padding == "same":
            n_batch, h_x, w_x, ch_x = x.shape
            h_padding = self._same_padding(h_x, h_pool_size, h_stride)
            w_padding = self._same_padding(w_x, w_pool_size, w_stride)
            npad = [(0, 0)] * x.ndim
            npad[1] = (0, h_padding)
            npad[2] = (0, w_padding)
            x = np.pad(
                x, pad_width=npad, mode="constant", constant_values=-np.inf
            )

        n_batch, h_x, w_x, ch_x = x.shape
        out_h = int((h_x - h_pool_size) / h_stride) + 1
        out_w = int((w_x - w_pool_size) / w_stride) + 1

        stride_shape = (n_batch, out_h, out_w, ch_x, *pool_size)
        strides = (
            x.strides[0],
            h_stride * x.strides[1],
            w_stride * x.strides[2],
            x.strides[3],
            x.strides[1],
            x.strides[2],
        )
        windows = as_strided(x, shape=stride_shape, strides=strides)
        out = np.max(windows, axis=(4, 5))
        if data_format == "channels_first":
            out = out.transpose((0, 3, 1, 2))
        return out

    def _np_maxpool3d(self, x, pool_size, strides, padding, data_format):
        if data_format == "channels_first":
            x = x.transpose((0, 2, 3, 4, 1))

        if isinstance(pool_size, int):
            pool_size = (pool_size, pool_size, pool_size)
        if isinstance(strides, int):
            strides = (strides, strides, strides)

        h_pool_size, w_pool_size, d_pool_size = pool_size
        h_stride, w_stride, d_stride = strides

        if padding == "same":
            n_batch, h_x, w_x, d_x, ch_x = x.shape
            h_padding = self._same_padding(h_x, h_pool_size, h_stride)
            w_padding = self._same_padding(w_x, w_pool_size, w_stride)
            d_padding = self._same_padding(d_x, d_pool_size, d_stride)
            npad = [(0, 0)] * x.ndim
            npad[1] = (0, h_padding)
            npad[2] = (0, w_padding)
            npad[3] = (0, d_padding)
            x = np.pad(
                x, pad_width=npad, mode="constant", constant_values=-np.inf
            )

        n_batch, h_x, w_x, d_x, ch_x = x.shape
        out_h = int((h_x - h_pool_size) / h_stride) + 1
        out_w = int((w_x - w_pool_size) / w_stride) + 1
        out_d = int((d_x - d_pool_size) / d_stride) + 1

        stride_shape = (n_batch, out_h, out_w, out_d, ch_x, *pool_size)
        strides = (
            x.strides[0],
            h_stride * x.strides[1],
            w_stride * x.strides[2],
            d_stride * x.strides[3],
            x.strides[4],
            x.strides[1],
            x.strides[2],
            x.strides[3],
        )
        windows = as_strided(x, shape=stride_shape, strides=strides)
        out = np.max(windows, axis=(5, 6, 7))
        if data_format == "channels_first":
            out = out.transpose((0, 4, 1, 2, 3))
        return out

    @parameterized.parameters(
        (2, 1, "valid", "channels_last"),
        (2, 1, "valid", "channels_first"),
        (2, 1, "same", "channels_last"),
        (2, 1, "same", "channels_first"),
        ((2,), (2,), "valid", "channels_last"),
        ((2,), (2,), "valid", "channels_first"),
    )
    def test_max_pooling1d(self, pool_size, strides, padding, data_format):
        inputs = np.arange(24, dtype="float32").reshape((2, 3, 4))

        layer = layers.MaxPooling1D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
        )
        outputs = layer(inputs)
        expected = self._np_maxpool1d(
            inputs, pool_size, strides, padding, data_format
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        (2, 1, "valid", "channels_last"),
        (2, 1, "valid", "channels_first"),
        ((2, 2), (2, 2), "same", "channels_last"),
        ((2, 2), (2, 2), "same", "channels_first"),
        ((2, 3), (3, 3), "same", "channels_last"),
    )
    def test_max_pooling2d(self, pool_size, strides, padding, data_format):
        inputs = np.arange(100, dtype="float32").reshape((1, 5, 5, 4))

        layer = layers.MaxPooling2D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
        )
        outputs = layer(inputs)
        expected = self._np_maxpool2d(
            inputs, pool_size, strides, padding, data_format
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        (2, 1, "valid", "channels_last"),
        (2, 1, "same", "channels_first"),
        ((2, 3, 2), (2, 2, 1), "valid", "channels_last"),
        ((2, 3, 2), (2, 2, 1), "valid", "channels_first"),
    )
    def test_max_pooling3d(self, pool_size, strides, padding, data_format):
        inputs = np.arange(240, dtype="float32").reshape((2, 3, 4, 5, 2))

        layer = layers.MaxPooling3D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        (2, 1, "same", "channels_last"),
        (2, 1, "same", "channels_first"),
        ((2,), (2,), "same", "channels_last"),
        ((2,), (2,), "same", "channels_first"),
    )
    @pytest.mark.skipif(
        backend.backend() == "torch",
        reason="Same padding in Torch backend produces different results.",
    )
    def test_average_pooling1d_same_padding(
        self, pool_size, strides, padding, data_format
    ):
        inputs = np.arange(24, dtype="float32").reshape((2, 3, 4))

        layer = layers.AveragePooling1D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
        )
        outputs = layer(inputs)
        expected = self._np_avgpool1d(
            inputs, pool_size, strides, padding, data_format
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        (2, 1, "valid", "channels_last"),
        ((2, 3), (2, 2), "valid", "channels_last"),
    )
    def test_average_pooling2d(self, pool_size, strides, padding, data_format):
        inputs = np.arange(16, dtype="float32").reshape((1, 4, 4, 1))
        layer = layers.AveragePooling2D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
        )
        outputs = layer(inputs)
        expected = self._np_avgpool2d(
            inputs, pool_size, strides, padding, data_format
        )
        self.assertAllClose(outputs, expected)

    @parameterized.parameters(
        (2, (2, 1), "same", "channels_last"),
        (2, (2, 1), "same", "channels_first"),
        ((2, 2), (2, 2), "same", "channels_last"),
        ((2, 2), (2, 2), "same", "channels_first"),
    )
    @pytest.mark.skipif(
        backend.backend() == "torch",
        reason="Same padding in Torch backend produces different results.",
    )
    def test_average_pooling2d_same_padding(
        self, pool_size, strides, padding, data_format
    ):
        inputs = np.arange(16, dtype="float32").reshape((1, 4, 4, 1))
        layer = layers.AveragePooling2D(
            pool_size=pool_size,
            strides=strides,
            padding=padding,
            data_format=data_format,
keras/layers/pooling/average_pooling_test.py:12:class AveragePoolingBasicTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/average_pooling_test.py:113:class AveragePoolingCorrectnessTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/global_average_pooling_test.py:10:class GlobalAveragePoolingBasicTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/global_average_pooling_test.py:90:class GlobalAveragePoolingCorrectnessTest(
keras/layers/pooling/global_max_pooling_test.py:10:class GlobalMaxPoolingBasicTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/global_max_pooling_test.py:90:class GlobalMaxPoolingCorrectnessTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/max_pooling_test.py:11:class MaxPoolingBasicTest(testing.TestCase, parameterized.TestCase):
keras/layers/pooling/max_pooling_test.py:112:class MaxPoolingCorrectnessTest(testing.TestCase, parameterized.TestCase):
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

~~~

#### 17. edit

~~~
{
 "path": "/testbed/keras/ops/nn_test.py",
 "old": "class NNOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):\n",
 "new": "def _padding_op_cases():\n    \"\"\"`(name, op function, op class, input shape, other shapes, op kwargs)`.\"\"\"\n    x1, x2, x3 = (2, 9, 3), (2, 9, 8, 3), (2, 7, 6, 5, 3)\n    pool = {\"pool_size\": 3, \"strides\": 2}\n    conv = {\"strides\": 2}\n    return [\n        (\"max_pool_1d\", knn.max_pool, knn.MaxPool, x1, [], pool),\n        (\"max_pool_2d\", knn.max_pool, knn.MaxPool, x2, [], pool),\n        (\"average_pool_1d\", knn.average_pool, knn.AveragePool, x1, [], pool),\n        (\"average_pool_2d\", knn.average_pool, knn.AveragePool, x2, [], pool),\n        (\"conv_1d\", knn.conv, knn.Conv, x1, [(4, 3, 2)], conv),\n        (\"conv_2d\", knn.conv, knn.Conv, x2, [(3, 4, 3, 2)], conv),\n        (\"conv_3d\", knn.conv, knn.Conv, x3, [(3, 2, 3, 3, 2)], conv),\n        (\n            \"depthwise_conv_1d\",\n            knn.depthwise_conv,\n            knn.DepthwiseConv,\n            x1,\n            [(4, 3, 2)],\n            conv,\n        ),\n        (\n            \"depthwise_conv_2d\",\n            knn.depthwise_conv,\n            knn.DepthwiseConv,\n            x2,\n            [(3, 4, 3, 2)],\n            conv,\n        ),\n        (\n            \"separable_conv_1d\",\n            knn.separable_conv,\n            knn.SeparableConv,\n            x1,\n            [(4, 3, 2), (1, 6, 5)],\n            conv,\n        ),\n        (\n            \"separable_conv_2d\",\n            knn.separable_conv,\n            knn.SeparableConv,\n            x2,\n            [(3, 4, 3, 2), (1, 1, 6, 5)],\n            conv,\n        ),\n        (\n            \"conv_transpose_1d\",\n            knn.conv_transpose,\n            knn.ConvTranspose,\n            x1,\n            [(3, 5, 3)],\n            conv,\n        ),\n        (\n            \"conv_transpose_2d\",\n            knn.conv_transpose,\n            knn.ConvTranspose,\n            x2,\n            [(3, 3, 5, 3)],\n            conv,\n        ),\n    ]\n\n\nclass NNOpsPaddingArgumentTest(testing.TestCase, parameterized.TestCase):\n    def _arrays(self, shapes):\n        return [\n            np.arange(np.prod(shape), dtype=\"float32\").reshape(shape) / 10.0\n            for shape in shapes\n        ]\n\n    def test_depthwise_conv_uppercase_same_padding(self):\n        inputs = np.ones((1, 613, 696, 3))\n        kernel = np.ones((1, 5, 3, 1))\n        out = knn.depthwise_conv(inputs, kernel, strides=1, padding=\"SAME\")\n        self.assertEqual(tuple(out.shape), (1, 613, 696, 3))\n        out = knn.depthwise_conv(\n            KerasTensor(inputs.shape),\n            KerasTensor(kernel.shape),\n            strides=1,\n            padding=\"SAME\",\n        )\n        self.assertEqual(out.shape, (1, 613, 696, 3))\n\n    @parameterized.named_parameters(_padding_op_cases())\n    def test_padding_is_case_insensitive(\n        self, op, op_class, input_shape, other_shapes, kwargs\n    ):\n        shapes = [input_shape] + other_shapes\n        args = self._arrays(shapes)\n        symbolic_args = [KerasTensor(shape) for shape in shapes]\n        for padding in (\"valid\", \"same\"):\n            expected = op(*args, padding=padding, **kwargs)\n            expected_shape = tuple(expected.shape)\n            for value in (padding, padding.upper(), padding.capitalize()):\n                # Eager.\n                self.assertAllClose(\n                    op(*args, padding=value, **kwargs), expected\n                )\n                # Symbolic.\n                self.assertEqual(\n                    tuple(op(*symbolic_args, padding=value, **kwargs).shape),\n                    expected_shape,\n                )\n                # Operation instance, as used in functional models.\n                self.assertAllClose(\n                    op_class(\n                        padding=value, data_format=\"channels_last\", **kwargs\n                    )(*args),\n                    expected,\n                )\n\n    @parameterized.named_parameters(_padding_op_cases())\n    def test_invalid_padding(\n        self, op, op_class, input_shape, other_shapes, kwargs\n    ):\n        shapes = [input_shape] + other_shapes\n        with self.assertRaisesRegex(ValueError, \"padding\"):\n            op(*self._arrays(shapes), padding=\"invalid\", **kwargs)\n        with self.assertRaisesRegex(ValueError, \"padding\"):\n            op(\n                *[KerasTensor(shape) for shape in shapes],\n                padding=\"invalid\",\n                **kwargs,\n            )\n\n\nclass NNOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):\n"
}
~~~

**Result 17**

~~~
Edited /testbed/keras/ops/nn_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/keras/ops/image_test.py",
 "old": "            patches_ref.numpy(), backend.convert_to_numpy(patches_out), atol=0.3\n        )\n",
 "new": "            patches_ref.numpy(), backend.convert_to_numpy(patches_out), atol=0.3\n        )\n\n    @parameterized.parameters(\"valid\", \"same\")\n    def test_extract_patches_padding_is_case_insensitive(self, padding):\n        image = np.random.uniform(size=(1, 20, 20, 3)).astype(\"float32\")\n        expected = kimage.extract_patches(image, (3, 3), padding=padding)\n        out = kimage.extract_patches(image, (3, 3), padding=padding.upper())\n        self.assertAllClose(out, expected)\n        out = kimage.extract_patches(\n            KerasTensor(image.shape), (3, 3), padding=padding.upper()\n        )\n        self.assertEqual(tuple(out.shape), tuple(expected.shape))\n"
}
~~~

**Result 18**

~~~
Edited /testbed/keras/ops/image_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Next come the pooling layer cases, then a run to confirm the tests fail before the fix.
~~~

#### 19. edit

~~~
{
 "path": "/testbed/keras/layers/pooling/max_pooling_test.py",
 "old": "        ((2, 3, 2), (2, 2, 1), \"valid\", \"channels_first\"),\n    )\n",
 "new": "        ((2, 3, 2), (2, 2, 1), \"valid\", \"channels_first\"),\n    )\n    # (see `test_uppercase_padding` for the case-insensitivity of `padding`)\n"
}
~~~

**Result 19**

~~~
Edited /testbed/keras/layers/pooling/max_pooling_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/keras/layers/pooling/max_pooling_test.py",
 "old": "    @parameterized.parameters(\n        (2, 1, \"valid\", \"channels_last\"),\n        (2, 1, \"valid\", \"channels_first\"),\n        (2, 1, \"same\", \"channels_last\"),\n",
 "new": "    @parameterized.product(\n        layer_class=(layers.MaxPooling2D, layers.AveragePooling2D),\n        padding=(\"valid\", \"same\"),\n    )\n    def test_uppercase_padding(self, layer_class, padding):\n        inputs = np.arange(100, dtype=\"float32\").reshape((1, 5, 5, 4))\n        expected = layer_class(2, padding=padding)(inputs)\n        layer = layer_class(2, padding=padding.upper())\n        self.assertAllClose(layer(inputs), expected)\n        self.assertEqual(\n            layer.compute_output_shape(inputs.shape), tuple(expected.shape)\n        )\n        self.assertEqual(\n            layer(layers.Input(batch_shape=inputs.shape)).shape,\n            tuple(expected.shape),\n        )\n\n    @parameterized.parameters(\n        (2, 1, \"valid\", \"channels_last\"),\n        (2, 1, \"valid\", \"channels_first\"),\n        (2, 1, \"same\", \"channels_last\"),\n"
}
~~~

**Result 20**

~~~
Edited /testbed/keras/layers/pooling/max_pooling_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/keras/layers/pooling/max_pooling_test.py",
 "old": "    # (see `test_uppercase_padding` for the case-insensitivity of `padding`)\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited /testbed/keras/layers/pooling/max_pooling_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax numpy; do echo == $b; KERAS_BACKEND=$b python -m pytest -q keras/ops/nn_test.py keras/ops/image_test.py keras/layers/pooling/max_pooling_test.py -k \"adding\" 2>&1 | grep -E \"^(FAILED|E  +[A-Z]|=.*(passed|failed))\" | cut -c1-200|sort | uniq -c; done",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 24.3s
== tensorflow
      1 ================= 33 failed, 2 passed, 217 deselected in 2.86s =================
      2 E           ValueError: `padding` must be either `'valid'` or `'same'`. Received SAME.
      6 E           ValueError: `padding` must be either `'valid'` or `'same'`. Received VALID.
      2 E       AssertionError
      2 E       AttributeError: 'NoneType' object has no attribute 'lower'
     10 E       UnboundLocalError: local variable 'output_spatial_shape' referenced before assignment
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding0
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding1
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding2
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding3
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive0
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive1
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_depthwise_conv_uppercase_same_padding
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_average_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_average_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_max_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_max_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_2d
== jax
      1 ================= 29 failed, 6 passed, 217 deselected in 6.97s =================
      2 E           ValueError: Invalid padding 'SAME', must be 'same' or 'valid'.
      6 E           ValueError: Invalid padding 'VALID', must be 'same' or 'valid'.
      7 E         KeyError: 'INVALID'
      7 E         RuntimeError: Unrecognized padding type: expected 'VALID' or 'SAME', got invalid.
      2 E       AssertionError
      2 E       AttributeError: 'NoneType' object has no attribute 'lower'
     10 E       UnboundLocalError: local variable 'output_spatial_shape' referenced before assignment
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding0
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding1
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding2
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding3
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive0
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive1
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_depthwise_conv_uppercase_same_padding
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_2d
== numpy
      1 ================= 29 failed, 6 passed, 217 deselected in 6.54s =================
      2 E           ValueError: Invalid padding 'SAME', must be 'same' or 'valid'.
      6 E           ValueError: Invalid padding 'VALID', must be 'same' or 'valid'.
      7 E         KeyError: 'INVALID'
      7 E         RuntimeError: Unrecognized padding type: expected 'VALID' or 'SAME', got invalid.
      2 E       AssertionError
      2 E       AttributeError: 'NoneType' object has no attribute 'lower'
     10 E       UnboundLocalError: local variable 'output_spatial_shape' referenced before assignment
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding0
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding1
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding2
      1 FAILED keras/layers/pooling/max_pooling_test.py::MaxPoolingCorrectnessTest::test_uppercase_padding3
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive0
      1 FAILED keras/ops/image_test.py::ImageOpsCorrectnessTest::test_extract_patches_padding_is_case_insensitive1
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_depthwise_conv_uppercase_same_padding
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_invalid_padding_separable_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_average_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_3d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_conv_transpose_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_depthwise_conv_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_max_pool_2d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_1d
      1 FAILED keras/ops/nn_test.py::NNOpsPaddingArgumentTest::test_padding_is_case_insensitive_separable_conv_2d

~~~

**Solver note**

~~~
The failures confirm the issue: `SAME` isn't being read as `same`, and `ConvTranspose.call` passes `padding` and `output_padding` in the wrong order. I'll fix it with `standardize_padding`, the helper the conv layers already use.


~~~

#### 23. edit

~~~
{
 "path": "/testbed/keras/ops/nn.py",
 "old": "        self.padding = padding\n",
 "new": "        self.padding = standardize_padding(padding)\n",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited /testbed/keras/ops/nn.py (6 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/keras/ops/nn.py",
 "old": "    data_format = standardize_data_format(data_format)\n    if any_symbolic_tensors((inputs,)):\n",
 "new": "    data_format = standardize_data_format(data_format)\n    padding = standardize_padding(padding)\n    if any_symbolic_tensors((inputs,)):\n",
 "replace_all": true
}
~~~

**Result 24**

~~~
Edited /testbed/keras/ops/nn.py (6 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/keras/ops/nn.py",
 "old": "            self.strides,\n            self.output_padding,\n            self.padding,\n",
 "new": "            self.strides,\n            self.padding,\n            self.output_padding,\n"
}
~~~

**Result 25**

~~~
Edited /testbed/keras/ops/nn.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/keras/ops/nn.py",
 "old": "from keras.ops.operation_utils import reduce_shape\n",
 "new": "from keras.ops.operation_utils import reduce_shape\nfrom keras.utils.argument_validation import standardize_padding\n"
}
~~~

**Result 26**

~~~
Edited /testbed/keras/ops/nn.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/keras/ops/image.py",
 "old": "from keras.ops.operation_utils import compute_conv_output_shape\n",
 "new": "from keras.ops.operation_utils import compute_conv_output_shape\nfrom keras.utils.argument_validation import standardize_padding\n"
}
~~~

**Result 27**

~~~
Edited /testbed/keras/ops/image.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/keras/ops/image.py",
 "old": "        self.padding = padding\n",
 "new": "        self.padding = standardize_padding(padding)\n"
}
~~~

**Result 28**

~~~
Edited /testbed/keras/ops/image.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/keras/ops/image.py",
 "old": "    \"\"\"\n    if any_symbolic_tensors((image,)):\n        return ExtractPatches(",
 "new": "    \"\"\"\n    padding = standardize_padding(padding)\n    if any_symbolic_tensors((image,)):\n        return ExtractPatches("
}
~~~

**Result 29**

~~~
Edited /testbed/keras/ops/image.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/keras/layers/pooling/base_pooling.py",
 "old": "        self.padding = padding\n",
 "new": "        self.padding = argument_validation.standardize_padding(padding)\n"
}
~~~

**Result 30**

~~~
Edited /testbed/keras/layers/pooling/base_pooling.py (1 replacement(s)).
~~~

#### 31. bash

~~~
{
 "command": "cd /testbed; git diff -- keras/ops/nn.py keras/ops/image.py keras/layers/pooling/base_pooling.py; for b in tensorflow jax numpy; do echo == $b; KERAS_BACKEND=$b python -m pytest -q -n 4 keras/ops keras/layers/pooling keras/layers/convolutional keras/layers/rnn 2>&1 | grep -E \"^(FAILED|ERROR|=.*(passed|failed))\" | cut -c1-200; done",
 "timeout_s": 1800
}
~~~

**Result 31**

~~~
exit code 0, 228.5s
diff --git a/keras/layers/pooling/base_pooling.py b/keras/layers/pooling/base_pooling.py
index 85751086c..6f44d3446 100644
--- a/keras/layers/pooling/base_pooling.py
+++ b/keras/layers/pooling/base_pooling.py
@@ -30,7 +30,7 @@ class BasePooling(Layer):
             strides, pool_dimensions, "strides", allow_zero=True
         )
         self.pool_mode = pool_mode
-        self.padding = padding
+        self.padding = argument_validation.standardize_padding(padding)
         self.data_format = backend.standardize_data_format(data_format)

         self.input_spec = InputSpec(ndim=pool_dimensions + 2)
diff --git a/keras/ops/image.py b/keras/ops/image.py
index 27d79a5e3..5a89edd88 100644
--- a/keras/ops/image.py
+++ b/keras/ops/image.py
@@ -4,6 +4,7 @@ from keras.backend import KerasTensor
 from keras.backend import any_symbolic_tensors
 from keras.ops.operation import Operation
 from keras.ops.operation_utils import compute_conv_output_shape
+from keras.utils.argument_validation import standardize_padding


 class Resize(Operation):
@@ -272,7 +273,7 @@ class ExtractPatches(Operation):
         self.size = size
         self.strides = strides
         self.dilation_rate = dilation_rate
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format

     def call(self, image):
@@ -357,6 +358,7 @@ def extract_patches(
     >>> patches.shape
     (18, 18, 27)
     """
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((image,)):
         return ExtractPatches(
             size=size,
diff --git a/keras/ops/nn.py b/keras/ops/nn.py
index 7d3e3a13a..852402239 100644
--- a/keras/ops/nn.py
+++ b/keras/ops/nn.py
@@ -11,6 +11,7 @@ from keras.backend.common.backend_utils import (
 from keras.ops import operation_utils
 from keras.ops.operation import Operation
 from keras.ops.operation_utils import reduce_shape
+from keras.utils.argument_validation import standardize_padding


 class Relu(Operation):
@@ -592,7 +593,7 @@ class MaxPool(Operation):
         super().__init__()
         self.pool_size = pool_size
         self.strides = strides
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format

     def call(self, inputs):
@@ -656,6 +657,7 @@ def max_pool(
         A tensor of rank N+2, the result of the max pooling operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return MaxPool(
             pool_size,
@@ -677,7 +679,7 @@ class AveragePool(Operation):
         super().__init__()
         self.pool_size = pool_size
         self.strides = strides
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format

     def call(self, inputs):
@@ -746,6 +748,7 @@ def average_pool(
         A tensor of rank N+2, the result of the average pooling operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return AveragePool(
             pool_size,
@@ -768,7 +771,7 @@ class Conv(Operation):
     ):
         super().__init__()
         self.strides = strides
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format
         self.dilation_rate = dilation_rate

@@ -841,6 +844,7 @@ def conv(
         A tensor of rank N+2, the result of the conv operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return Conv(strides, padding, data_format, dilation_rate).symbolic_call(
             inputs, kernel
@@ -860,7 +864,7 @@ class DepthwiseConv(Operation):
     ):
         super().__init__()
         self.strides = strides
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format
         self.dilation_rate = dilation_rate

@@ -938,6 +942,7 @@ def depthwise_conv(
         A tensor of rank N+2, the result of the depthwise conv operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return DepthwiseConv(
             strides, padding, data_format, dilation_rate
@@ -962,7 +967,7 @@ class SeparableConv(Operation):
     ):
         super().__init__()
         self.strides = strides
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format
         self.dilation_rate = dilation_rate

@@ -1051,6 +1056,7 @@ def separable_conv(
         A tensor of rank N+2, the result of the depthwise conv operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return SeparableConv(
             strides,
@@ -1081,7 +1087,7 @@ class ConvTranspose(Operation):
         super().__init__()
         self.strides = strides
         self.output_padding = output_padding
-        self.padding = padding
+        self.padding = standardize_padding(padding)
         self.data_format = data_format
         self.dilation_rate = dilation_rate

@@ -1094,8 +1100,8 @@ class ConvTranspose(Operation):
             inputs,
             kernel,
             self.strides,
-            self.output_padding,
             self.padding,
+            self.output_padding,
             self.data_format,
             self.dilation_rate,
         )
@@ -1175,6 +1181,7 @@ def conv_transpose(
         A tensor of rank N+2, the result of the conv operation.
     """
     data_format = standardize_data_format(data_format)
+    padding = standardize_padding(padding)
     if any_symbolic_tensors((inputs,)):
         return ConvTranspose(
             strides, padding, output_padding, data_format, dilation_rate
== tensorflow
FAILED keras/ops/math_test.py::MathOpsCorrectnessTest::test_istft1 - Assertio...
FAILED keras/ops/math_test.py::MathOpsCorrectnessTest::test_istft2 - Assertio...
FAILED keras/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace
============ 3 failed, 2357 passed, 106 skipped in 77.08s (0:01:17) ============
== jax
================ 2282 passed, 184 skipped in 108.39s (0:01:48) =================
== numpy
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip10 - OverflowError: ...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip2 - OverflowError: P...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip3 - OverflowError: P...
================= 3 failed, 2209 passed, 254 skipped in 28.65s =================

~~~

**Assistant**

~~~
`padding="SAME"` now means the same as `padding="same"` on every backend, so the issue's example should give `(1, 613, 696, 3)` on torch too. I couldn't check that directly because torch isn't installed in this container. I tested on TensorFlow, JAX and NumPy, and the fix sits in the shared code that every backend goes through.

**Cause:** the torch backend only checks for lowercase `"same"`. `"SAME"` was silently treated as no padding, which is why the output width was 692. The same case problem broke other calls: symbolic inputs failed with uppercase padding on every backend, and pooling with uppercase padding raised an error on JAX and NumPy.

**Fix:**
- **Ops (`keras/ops/nn.py`, `keras/ops/image.py`):** `max_pool`, `average_pool`, `conv`, `depthwise_conv`, `separable_conv`, `conv_transpose` and `image.extract_patches` now clean up `padding` with `standardize_padding`, the helper the conv layers already use.
- **Pooling layers (`base_pooling.py`):** these now do the same, matching the conv layers.
- **A separate bug in `ConvTranspose.call`:** it passed `padding` and `output_padding` in the wrong order, so calling the operation object failed. I fixed it because the new tests ran into it.

**Behaviour change:** an unknown padding string now raises a clear `ValueError` in all of these ops. Before, torch ignored it and other backends gave unrelated errors.

**Tests:** I added tests for the issue's example, upper/lower/mixed case for each op (direct, symbolic and as an operation object), invalid values, patch extraction and the pooling layers. They failed before the fix and pass now.

In the ops, pooling, convolution and RNN tests, JAX passes fully, while TensorFlow and NumPy have three failures each. These are the `istft`, `linspace` and `clip` tests, which don't involve padding. They also failed before my change, though which `clip` cases fail varies from run to run.
~~~

Session completed.
