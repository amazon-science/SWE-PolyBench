# keras-team__keras-19466

Local evaluation result: unresolved.

Submitted patch SHA-256: `11ae4cc0977411c20302d93b1bc6be8db00e66c7593ae1f3ab07ef29dab4b4f6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; grep -rn -i "nonzero" --include=*.py . | head -80; python -c 'import keras; print(keras.__file__, keras.backend.backend())'
~~~

#### 2. bash

~~~
cd /testbed && python - <<'E'
import ast,re
s=open('keras/src/ops/numpy.py').read() if __import__('os').path.exists('keras/src/ops/numpy.py') else open('keras/ops/numpy.py').read()
t=ast.parse(s)
for n in t.body:
    if isinstance(n,ast.FunctionDef) and 'any_symbolic' not in ast.get_source_segment(s,n): print(n.name,n.lineno)
E
~~~

**Result 1**

~~~
exit code 0, 6.3s
504716cb7 Fix type annotation (#19464)
f7bc67e6c Update links to Flax documentation in `FlaxLayer`. (#19463)
8f05c11b2 Fix plot model for models with splits and merges
./keras/metrics/confusion_metrics.py:668:            ops.nonzero(predicate(constrained, self.value))
./keras/ops/numpy.py:35:count_nonzero
./keras/ops/numpy.py:93:nonzero
./keras/ops/numpy.py:1605:class CountNonzero(Operation):
./keras/ops/numpy.py:1614:        return backend.numpy.count_nonzero(x, axis=self.axis)
./keras/ops/numpy.py:1625:        "keras.ops.count_nonzero",
./keras/ops/numpy.py:1626:        "keras.ops.numpy.count_nonzero",
./keras/ops/numpy.py:1629:def count_nonzero(x, axis=None):
./keras/ops/numpy.py:1644:    >>> keras.ops.count_nonzero(x)
./keras/ops/numpy.py:1646:    >>> keras.ops.count_nonzero(x, axis=0)
./keras/ops/numpy.py:1648:    >>> keras.ops.count_nonzero(x, axis=1)
./keras/ops/numpy.py:1652:        return CountNonzero(axis=axis).symbolic_call(x)
./keras/ops/numpy.py:1653:    return backend.numpy.count_nonzero(x, axis=axis)
./keras/ops/numpy.py:3991:class Nonzero(Operation):
./keras/ops/numpy.py:3993:        return backend.numpy.nonzero(x)
./keras/ops/numpy.py:3996:@keras_export(["keras.ops.nonzero", "keras.ops.numpy.nonzero"])
./keras/ops/numpy.py:3997:def nonzero(x):
./keras/ops/numpy.py:4006:    return backend.numpy.nonzero(x)
./keras/ops/numpy_test.py:1120:    def test_count_nonzero(self):
./keras/ops/numpy_test.py:1122:        self.assertEqual(knp.count_nonzero(x).shape, ())
./keras/ops/numpy_test.py:1125:        self.assertEqual(knp.count_nonzero(x, axis=1).shape, (None, 3))
./keras/ops/numpy_test.py:1629:    def test_count_nonzero(self):
./keras/ops/numpy_test.py:1631:        self.assertEqual(knp.count_nonzero(x).shape, ())
./keras/ops/numpy_test.py:3305:    def test_count_nonzero(self):
./keras/ops/numpy_test.py:3307:        self.assertAllClose(knp.count_nonzero(x), np.count_nonzero(x))
./keras/ops/numpy_test.py:3309:            knp.count_nonzero(x, axis=()), np.count_nonzero(x, axis=())
./keras/ops/numpy_test.py:3312:            knp.count_nonzero(x, axis=1),
./keras/ops/numpy_test.py:3313:            np.count_nonzero(x, axis=1),
./keras/ops/numpy_test.py:3316:            knp.count_nonzero(x, axis=(1,)),
./keras/ops/numpy_test.py:3317:            np.count_nonzero(x, axis=(1,)),
./keras/ops/numpy_test.py:3321:            knp.CountNonzero()(x),
./keras/ops/numpy_test.py:3322:            np.count_nonzero(x),
./keras/ops/numpy_test.py:3325:            knp.CountNonzero(axis=1)(x),
./keras/ops/numpy_test.py:3326:            np.count_nonzero(x, axis=1),
./keras/ops/numpy_test.py:3682:    def test_nonzero(self):
./keras/ops/numpy_test.py:3684:        self.assertAllClose(knp.nonzero(x), np.nonzero(x))
./keras/ops/numpy_test.py:3685:        self.assertAllClose(knp.Nonzero()(x), np.nonzero(x))
./keras/ops/numpy_test.py:5571:    def test_count_nonzero(self, dtype):
./keras/ops/numpy_test.py:5576:            standardize_dtype(knp.count_nonzero(x).dtype), expected_dtype
./keras/ops/numpy_test.py:5579:            standardize_dtype(knp.CountNonzero().symbolic_call(x).dtype),
./keras/ops/numpy_test.py:6810:    def test_nonzero(self, dtype):
./keras/ops/numpy_test.py:6815:        expected_dtype = standardize_dtype(jnp.nonzero(x_jax)[0].dtype)
./keras/ops/numpy_test.py:6818:            standardize_dtype(knp.nonzero(x)[0].dtype), expected_dtype
./keras/ops/numpy_test.py:6820:        # TODO: verify Nonzero
./keras/backend/jax/numpy.py:441:def count_nonzero(x, axis=None):
./keras/backend/jax/numpy.py:442:    return cast(jnp.count_nonzero(x, axis=axis), "int32")
./keras/backend/jax/numpy.py:772:def nonzero(x):
./keras/backend/jax/numpy.py:773:    return jnp.nonzero(x)
./keras/backend/numpy/numpy.py:359:def count_nonzero(x, axis=None):
./keras/backend/numpy/numpy.py:361:    # np.count_nonzero will return python int when axis=None, so we need
./keras/backend/numpy/numpy.py:363:    return convert_to_tensor(np.count_nonzero(x, axis=axis)).astype("int32")
./keras/backend/numpy/numpy.py:699:def nonzero(x):
./keras/backend/numpy/numpy.py:700:    return tuple(indices.astype("int32") for indices in np.nonzero(x))
./keras/backend/tensorflow/numpy.py:885:def count_nonzero(x, axis=None):
./keras/backend/tensorflow/numpy.py:886:    return tf.math.count_nonzero(x, axis=axis, dtype="int32")
./keras/backend/tensorflow/numpy.py:1402:def nonzero(x):
./keras/backend/tensorflow/numpy.py:1901:        return nonzero(condition)
./keras/backend/torch/numpy.py:480:def count_nonzero(x, axis=None):
./keras/backend/torch/numpy.py:485:    return cast(torch.count_nonzero(x, dim=axis).T, "int32")
./keras/backend/torch/numpy.py:996:def nonzero(x):
./keras/backend/torch/numpy.py:998:    return tuple(cast(indices, "int32") for indices in torch.nonzero(x).T)
2026-12-23 11:22:54.439408: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:22:55.420334: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow

~~~

**Result 2**

~~~
exit code 0, 5.2s
shape_equal 163
abs 258
arange 653
conj 1520
cumprod 1778
cumsum 1817
diff 2030
empty 2448
full 2658
identity 2893
nan_to_num 3954
nonzero 3997
pad 4193
tri 5261
zeros 5968
ones 5991
eye 6016

~~~

#### 3. bash

~~~
cd /testbed && for r in 235,275 1495,1530 1600,1655 1745,1825 1985,2035 3925,4010 4085,4200 ; do echo "=== $r"; sed -n ${r}p keras/ops/numpy.py; done; grep -n "class .*Where" -A45 keras/ops/numpy.py; sed -n 1385,1425p keras/backend/tensorflow/numpy.py; sed -n 1890,1905p keras/backend/tensorflow/numpy.py; sed -n 765,775p keras/backend/jax/numpy.py; sed -n 990,1000p keras/backend/torch/numpy.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
=== 235,275

    Args:
        x: Input tensor.

    Returns:
        An array containing the absolute value of each element in `x`.

    Example:

    >>> x = keras.ops.convert_to_tensor([-1.2, 1.2])
    >>> keras.ops.absolute(x)
    array([1.2, 1.2], dtype=float32)
    """
    if any_symbolic_tensors((x,)):
        return Absolute().symbolic_call(x)
    return backend.numpy.absolute(x)


class Abs(Absolute):
    pass


@keras_export(["keras.ops.abs", "keras.ops.numpy.abs"])
def abs(x):
    """Shorthand for `keras.ops.absolute`."""
    return absolute(x)


class Add(Operation):
    def call(self, x1, x2):
        return backend.numpy.add(x1, x2)

    def compute_output_spec(self, x1, x2):
        x1_shape = getattr(x1, "shape", [])
        x2_shape = getattr(x2, "shape", [])
        output_shape = broadcast_shapes(x1_shape, x2_shape)
        output_dtype = dtypes.result_type(
            getattr(x1, "dtype", type(x1)),
            getattr(x2, "dtype", type(x2)),
        )
        x1_sparse = getattr(x1, "sparse", False)
=== 1495,1530
@keras_export(["keras.ops.conjugate", "keras.ops.numpy.conjugate"])
def conjugate(x):
    """Returns the complex conjugate, element-wise.

    The complex conjugate of a complex number is obtained by changing the sign
    of its imaginary part.

    `keras.ops.conj` is a shorthand for this function.

    Args:
        x: Input tensor.

    Returns:
        The complex conjugate of each element in `x`.
    """
    if any_symbolic_tensors((x,)):
        return Conjugate().symbolic_call(x)
    return backend.numpy.conjugate(x)


class Conj(Conjugate):
    pass


@keras_export(["keras.ops.conj", "keras.ops.numpy.conj"])
def conj(x):
    """Shorthand for `keras.ops.conjugate`."""
    return conjugate(x)


class Copy(Operation):
    def call(self, x):
        return backend.numpy.copy(x)

    def compute_output_spec(self, x):
        sparse = getattr(x, "sparse", False)
=== 1600,1655
    if any_symbolic_tensors((x,)):
        return Cosh().symbolic_call(x)
    return backend.numpy.cosh(x)


class CountNonzero(Operation):
    def __init__(self, axis=None):
        super().__init__()
        if isinstance(axis, int):
            self.axis = (axis,)
        else:
            self.axis = axis

    def call(self, x):
        return backend.numpy.count_nonzero(x, axis=self.axis)

    def compute_output_spec(self, x):
        return KerasTensor(
            reduce_shape(x.shape, axis=self.axis),
            dtype="int32",
        )


@keras_export(
    [
        "keras.ops.count_nonzero",
        "keras.ops.numpy.count_nonzero",
    ]
)
def count_nonzero(x, axis=None):
    """Counts the number of non-zero values in `x` along the given `axis`.

    If no axis is specified then all non-zeros in the tensor are counted.

    Args:
        x: Input tensor.
        axis: Axis or tuple of axes along which to count the number of
            non-zeros. Defaults to `None`.

    Returns:
        int or tensor of ints.

    Examples:
    >>> x = keras.ops.array([[0, 1, 7, 0], [3, 0, 2, 19]])
    >>> keras.ops.count_nonzero(x)
    5
    >>> keras.ops.count_nonzero(x, axis=0)
    array([1, 1, 2, 1], dtype=int64)
    >>> keras.ops.count_nonzero(x, axis=1)
    array([2, 3], dtype=int64)
    """
    if any_symbolic_tensors((x,)):
        return CountNonzero(axis=axis).symbolic_call(x)
    return backend.numpy.count_nonzero(x, axis=axis)


=== 1745,1825
        x1,
        x2,
        axisa=axisa,
        axisb=axisb,
        axisc=axisc,
        axis=axis,
    )


class Cumprod(Operation):
    def __init__(self, axis=None, dtype=None):
        super().__init__()
        self.axis = axis
        self.dtype = dtype

    def call(self, x):
        return backend.numpy.cumprod(x, axis=self.axis, dtype=self.dtype)

    def compute_output_spec(self, x):
        if self.axis is None:
            if None in x.shape:
                output_shape = (None,)
            else:
                output_shape = (int(np.prod(x.shape)),)
        else:
            output_shape = x.shape
        output_dtype = backend.standardize_dtype(self.dtype or x.dtype)
        if output_dtype == "bool":
            output_dtype = "int32"
        return KerasTensor(output_shape, output_dtype)


@keras_export(["keras.ops.cumprod", "keras.ops.numpy.cumprod"])
def cumprod(x, axis=None, dtype=None):
    """Return the cumulative product of elements along a given axis.

    Args:
        x: Input tensor.
        axis: Axis along which the cumulative product is computed.
            By default the input is flattened.
        dtype: dtype of returned tensor. Defaults to x.dtype.

    Returns:
        Output tensor.
    """
    return Cumprod(axis=axis, dtype=dtype)(x)


class Cumsum(Operation):
    def __init__(self, axis=None, dtype=None):
        super().__init__()
        self.axis = axis
        self.dtype = dtype

    def call(self, x):
        return backend.numpy.cumsum(x, axis=self.axis, dtype=self.dtype)

    def compute_output_spec(self, x):
        if self.axis is None:
            if None in x.shape:
                output_shape = (None,)
            else:
                output_shape = (int(np.prod(x.shape)),)
        else:
            output_shape = x.shape
        output_dtype = backend.standardize_dtype(self.dtype or x.dtype)
        if output_dtype == "bool":
            output_dtype = "int32"
        return KerasTensor(output_shape, output_dtype)


@keras_export(["keras.ops.cumsum", "keras.ops.numpy.cumsum"])
def cumsum(x, axis=None, dtype=None):
    """Returns the cumulative sum of elements along a given axis.

    Args:
        x: Input tensor.
        axis: Axis along which the cumulative sum is computed.
            By default the input is flattened.
        dtype: dtype of returned tensor. Defaults to x.dtype.

=== 1985,2035
    >>> x.diagonal(1)
    array([1])

    >>> x = ops.arange(8).reshape((2, 2, 2))
    >>> x
    array([[[0, 1],
            [2, 3]],
           [[4, 5],
            [6, 7]]])
    >>
...[854 characters omitted]...
ops.numpy.diff"])
def diff(a, n=1, axis=-1):
    """Calculate the n-th discrete difference along the given axis.

    The first difference is given by `out[i] = a[i+1] - a[i]` along
    the given axis, higher differences are calculated by using `diff`
    recursively.
=== 3925,4010
    """Move axes of a tensor to new positions.

    Other axes remain in their original order.

    Args:
        x: Tensor whose axes should be reordered.
        source: Original positions of the axes to move. These must be unique.
        destination: Destinations positions for each of the original axes.
            These must also be unique.

    Returns:
        Tensor with moved axes.
    """
    if any_symbolic_tensors((x,)):
        return Moveaxis(source, destination).symbolic_call(x)
    return backend.numpy.moveaxis(x, source=source, destination=destination)


class NanToNum(Operation):
    def call(self, x):
        return backend.numpy.nan_to_num(x)


@keras_export(
    [
        "keras.ops.nan_to_num",
        "keras.ops.numpy.nan_to_num",
    ]
)
def nan_to_num(x):
    """Replace NaN with zero and infinity with large finite numbers.

    Args:
        x: Input data.

    Returns:
        `x`, with non-finite values replaced.
    """
    return backend.numpy.nan_to_num(x)


class Ndim(Operation):
    def call(self, x):
        return backend.numpy.ndim(
            x,
        )

    def compute_output_spec(self, x):
        return KerasTensor([len(x.shape)])


@keras_export(["keras.ops.ndim", "keras.ops.numpy.ndim"])
def ndim(x):
    """Return the number of dimensions of a tensor.

    Args:
        x: Input tensor.

    Returns:
        The number of dimensions in `x`.
    """
    if any_symbolic_tensors((x,)):
        return Ndim().symbolic_call(x)
    return backend.numpy.ndim(x)


class Nonzero(Operation):
    def call(self, x):
        return backend.numpy.nonzero(x)


@keras_export(["keras.ops.nonzero", "keras.ops.numpy.nonzero"])
def nonzero(x):
    """Return the indices of the elements that are non-zero.

    Args:
        x: Input tensor.

    Returns:
        Indices of elements that are non-zero.
    """
    return backend.numpy.nonzero(x)


class NotEqual(Operation):
    def call(self, x1, x2):
=== 4085,4200
    Returns:
        A tensor of zeros with the same shape and type as `x`.
    """
    if any_symbolic_tensors((x,)):
        return ZerosLike().symbolic_call(x, dtype=dtype)
    return backend.numpy.zeros_like(x, dtype=dtype)


class Outer(Operation):
    def call(self, x1, x2):
        return backend.numpy.outer(x1, x2)

    def compute_output_spec(self, x1, x2):
        x1_shape = getattr(x1, "shape", [1])
        x2_shape = getattr(x2, "shape", [1])
        if None in x1_shape:
            x1_flatten_shape = None
        else:
            x1_flatten_shape = int(np.prod(x1_shape))
        if None in x2_shape:
            x2_flatten_shape = None
        else:
            x2_flatten_shape = int(np.prod(x2_shape))
        output_shape = [x1_flatten_shape, x2_flatten_shape]
        output_dtype = backend.result_type(
            getattr(x1, "dtype", type(x1)),
            getattr(x2, "dtype", type(x2)),
        )
        return KerasTensor(output_shape, dtype=output_dtype)


@keras_export(["keras.ops.outer", "keras.ops.numpy.outer"])
def outer(x1, x2):
    """Compute the outer product of two vectors.

    Given two vectors `x1` and `x2`, the outer product is:

    ```
    out[i, j] = x1[i] * x2[j]
    ```

    Args:
        x1: First input tensor.
        x2: Second input tensor.

    Returns:
        Outer product of `x1` and `x2`.
    """
    if any_symbolic_tensors((x1, x2)):
        return Outer().symbolic_call(x1, x2)
    return backend.numpy.outer(x1, x2)


class Pad(Operation):
    def __init__(self, pad_width, mode="constant"):
        super().__init__()
        self.pad_width = self._process_pad_width(pad_width)
        self.mode = mode

    def _process_pad_width(self, pad_width):
        if isinstance(pad_width, int):
            return ((pad_width, pad_width),)
        if isinstance(pad_width, (tuple, list)) and isinstance(
            pad_width[0], int
        ):
            return (pad_width,)
        first_len = len(pad_width[0])
        for i, pw in enumerate(pad_width):
            if len(pw) != first_len:
                raise ValueError(
                    "`pad_width` should be a list of tuples of length "
                    f"1 or 2. Received: pad_width={pad_width}"
                )
            if len(pw) == 1:
                pad_width[i] = (pw[0], pw[0])
        return pad_width

    def call(self, x, constant_values=None):
        return backend.numpy.pad(
            x,
            pad_width=self.pad_width,
            mode=self.mode,
            constant_values=constant_values,
        )

    def compute_output_spec(self, x, constant_values=None):
        output_shape = list(x.shape)
        if len(self.pad_width) == 1:
            pad_width = [self.pad_width[0] for _ in range(len(output_shape))]
        elif len(self.pad_width) == len(output_shape):
            pad_width = self.pad_width
        else:
            raise ValueError(
                "`pad_width` must have the same length as `x.shape`. "
                f"Received: pad_width={self.pad_width} "
                f"(of length {len(self.pad_width)}) and x.shape={x.shape} "
                f"(of length {len(x.shape)})"
            )

        for i in range(len(output_shape)):
            if output_shape[i] is None:
                output_shape[i] = None
            else:
                output_shape[i] += pad_width[i][0] + pad_width[i][1]
        return KerasTensor(output_shape, dtype=x.dtype)


@keras_export(["keras.ops.pad", "keras.ops.numpy.pad"])
def pad(x, pad_width, mode="constant", constant_values=None):
    """Pad a tensor.

    Args:
        x: Tensor to pad.
        pad_width: Number of values padded to the edges of each axis.
            `((before_1, after_1), ...(before_N, after_N))` unique pad
            widths for each axis.
5419:class Where(Operation):
5420-    def call(self, condition, x1=None, x2=None):
5421-        return backend.numpy.where(condition, x1, x2)
5422-
5423-    def compute_output_spec(self, condition, x1, x2):
5424-        condition_shape = getattr(condition, "shape", [])
5425-        x1_shape = getattr(x1, "shape", [])
5426-        x2_shape = getattr(x2, "shape", [])
5427-        output_shape = broadcast_shapes(condition_shape, x1_shape)
5428-        output_shape = broadcast_shapes(output_shape, x2_shape)
5429-        output_dtype = dtypes.result_type(
5430-            getattr(x1, "dtype", type(x1) if x1 is not None else "int"),
5431-            getattr(x2, "dtype", type(x2) if x2 is not None else "int"),
5432-        )
5433-        return KerasTensor(output_shape, dtype=output_dtype)
5434-
5435-
5436-@keras_export(["keras.ops.where", "keras.ops.numpy.where"])
5437-def where(condition, x1=None, x2=None):
5438-    """Return elements chosen from `x1` or `x2` depending on `condition`.
5439-
5440-    Args:
5441-        condition: Where `True`, yield `x1`, otherwise yield `x2`.
5442-        x1: Values from which to choose when `condition` is `True`.
5443-        x2: Values from which to choose when `condition` is `False`.
5444-
5445-    Returns:
5446-        A tensor with elements from `x1` where `condition` is `True`, and
5447-        elements from `x2` where `condition` is `False`.
5448-    """
5449-    if (x1 is None and x2 is not None) or (x1 is not None and x2 is None):
5450-        raise ValueError(
5451-            "`x1` and `x2` either both should be `None`"
5452-            " or both should have non-None value."
5453-        )
5454-    if any_symbolic_tensors((condition, x1, x2)):
5455-        return Where().symbolic_call(condition, x1, x2)
5456-    return backend.numpy.where(condition, x1, x2)
5457-
5458-
5459-class Subtract(Operation):
5460-    def call(self, x1, x2):
5461-        return backend.numpy.subtract(x1, x2)
5462-
5463-    def compute_output_spec(self, x1, x2):
5464-        x1_shape = getattr(x1, "shape", [])
    # Replace NaN with 0
    x = tf.where(tf.math.is_nan(x), tf.constant(0, dtype), x)

    # Replace positive infinity with dtype.max
    x = tf.where(tf.math.is_inf(x) & (x > 0), tf.constant(dtype.max, dtype), x)

    # Replace negative infinity with dtype.min
    x = tf.where(tf.math.is_inf(x) & (x < 0), tf.constant(dtype.min, dtype), x)

    return x


def ndim(x):
    x = convert_to_tensor(x)
    return x.ndim


def nonzero(x):
    x = convert_to_tensor(x)
    result = tf.unstack(tf.where(tf.cast(x, "bool")), x.shape.rank, axis=1)
    return tree.map_structure(lambda indices: tf.cast(indices, "int32"), result)


def not_equal(x1, x2):
    x1 = convert_to_tensor(x1)
    x2 = convert_to_tensor(x2)
    dtype = dtypes.result_type(x1.dtype, x2.dtype)
    x1 = tf.cast(x1, dtype)
    x2 = tf.cast(x2, dtype)
    return tf.not_equal(x1, x2)


def ones_like(x, dtype=None):
    return tf.ones_like(x, dtype=dtype)


def zeros_like(x, dtype=None):
    return tf.zeros_like(x, dtype=dtype)


def outer(x1, x2):
            x1 = convert_to_tensor(x1)
        if not isinstance(x2, (int, float)):
            x2 = convert_to_tensor(x2)
        dtype = dtypes.result_type(
            getattr(x1, "dtype", type(x1)),
            getattr(x2, "dtype", type(x2)),
        )
        x1 = convert_to_tensor(x1, dtype)
        x2 = convert_to_tensor(x2, dtype)
        return tf.where(condition, x1, x2)
    if x1 is None and x2 is None:
        return nonzero(condition)
    raise ValueError(
        "`x1` and `x2` either both should be `None`"
        " or both should have non-None value."
    )
    return jnp.nan_to_num(x)


def ndim(x):
    return jnp.ndim(x)


def nonzero(x):
    return jnp.nonzero(x)



def ndim(x):
    x = convert_to_tensor(x)
    return x.ndim


def nonzero(x):
    x = convert_to_tensor(x)
    return tuple(cast(indices, "int32") for indices in torch.nonzero(x).T)



~~~

#### 4. bash

~~~
cd /testbed && sed -n 1105,1135p keras/ops/numpy_test.py; sed -n 1615,1640p keras/ops/numpy_test.py; sed -n 3640,3690p keras/ops/numpy_test.py; sed -n 6770,6840p keras/ops/numpy_test.py; grep -n "^class\|def test_nan_to\|def test_where\|def test_conj\|def test_cumsum\|def test_cumprod\|def test_diff\|def test_pad" keras/ops/numpy_test.py; git log --oneline -8 -- keras/ops/numpy_test.py; cat keras/backend/common/keras_tensor.py | sed -n 1,60p; grep -n "def any_symbolic" -A15 keras/backend/common/keras_tensor.py; cat keras/ops/operation.py | sed -n 1,110p; sed -n 640,690p keras/metrics/confusion_metrics.py
~~~

**Result 4**

~~~
exit code 0, 0.3s
        x = KerasTensor((None, 3))
        self.assertEqual(knp.conj(x).shape, (None, 3))

    def test_copy(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.copy(x).shape, (None, 3))

    def test_cos(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.cos(x).shape, (None, 3))

    def test_cosh(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.cosh(x).shape, (None, 3))

    def test_count_nonzero(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.count_nonzero(x).shape, ())

        x = KerasTensor((None, 3, 3))
        self.assertEqual(knp.count_nonzero(x, axis=1).shape, (None, 3))

    def test_cumprod(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.cumprod(x).shape, (None,))

        x = KerasTensor((None, 3, 3))
        self.assertEqual(knp.cumprod(x, axis=1).shape, (None, 3, 3))

    def test_cumsum(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.conj(x).shape, (2, 3))

    def test_copy(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.copy(x).shape, (2, 3))

    def test_cos(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.cos(x).shape, (2, 3))

    def test_cosh(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.cosh(x).shape, (2, 3))

    def test_count_nonzero(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.count_nonzero(x).shape, ())

    def test_cumprod(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.cumprod(x).shape, (6,))

    def test_cumsum(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.cumsum(x).shape, (6,))

            z = np.ones([7, 8])
            self.assertAllClose(knp.meshgrid(x, y), np.meshgrid(x, y))
            self.assertAllClose(knp.meshgrid(x, z), np.meshgrid(x, z))
            self.assertAllClose(
                knp.meshgrid(x, y, z, indexing="ij"),
                np.meshgrid(x, y, z, indexing="ij"),
            )
            self.assertAllClose(knp.Meshgrid()(x, y), np.meshgrid(x, y))
            self.assertAllClose(knp.Meshgrid()(x, z), np.meshgrid(x, z))
            self.assertAllClose(
                knp.Meshgrid(indexing="ij")(x, y, z),
                np.meshgrid(x, y, z, indexing="ij"),
            )

    def test_moveaxis(self):
        x = np.array([[[0, 1], [2, 3]], [[4, 5], [6, 7]]])
        self.assertAllClose(knp.moveaxis(x, 0, -1), np.moveaxis(x, 0, -1))
        self.assertAllClose(knp.moveaxis(x, -1, 0), np.moveaxis(x, -1, 0))
        self.assertAllClose(
            knp.moveaxis(x, (0, 1), (1, 0)),
            np.moveaxis(x, (0, 1), (1, 0)),
        )
        self.assertAllClose(
            knp.moveaxis(x, [0, 1, 2], [2, 0, 1]),
            np.moveaxis(x, [0, 1, 2], [2, 0, 1]),
        )
        self.assertAllClose(knp.Moveaxis(-1, 0)(x), np.moveaxis(x, -1, 0))
        self.assertAllClose(
            knp.Moveaxis((0, 1), (1, 0))(x),
            np.moveaxis(x, (0, 1), (1, 0)),
        )

        self.assertAllClose(
            knp.Moveaxis([0, 1, 2], [2, 0, 1])(x),
            np.moveaxis(x, [0, 1, 2], [2, 0, 1]),
        )

    def test_ndim(self):
        x = np.array([1, 2, 3])
        self.assertEqual(knp.ndim(x), np.ndim(x))
        self.assertEqual(knp.Ndim()(x), np.ndim(x))

    def test_nonzero(self):
        x = np.array([[1, 2, 3], [3, 2, 1]])
        self.assertAllClose(knp.nonzero(x), np.nonzero(x))
        self.assertAllClose(knp.Nonzero()(x), np.nonzero(x))

    def test_ones_like(self):
        x = np.array([[1, 2, 3], [3, 2, 1]])
        self.assertAllClose(knp.ones_like(x), np.ones_like(x))
        self.assertAllClose(knp.OnesLike()(x), np.ones_like(x))
        self.assertEqual(
            standardize_dtype(knp.mod(x1, x2).dtype), expected_dtype
        )
        self.assertEqual(
            standardize_dtype(knp.Mod().symbolic_call(x1, x2).dtype),
            expected_dtype,
        )

    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
    def test_moveaxis(self, dtype):
        import jax.numpy as jnp

        x = knp.ones((1, 1, 1), dtype=dtype)
        x_jax = jnp.ones((1, 1, 1), dtype=dtype)
        expected_dtype = standardize_dtype(jnp.moveaxis(x_jax, -2, -1).dtype)

        self.assertEqual(
            standardize_dtype(knp.moveaxis(x, -2, -1).dtype), expected_dtype
        )
        self.assertEqual(
            knp.Moveaxis(-2, -1).symbolic_call(x).dtype, expected_dtype
        )

    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
    def test_nan_to_num(self, dtype):
        import jax.numpy as jnp

        x = knp.ones((), dtype=dtype)
        x_jax = jnp.ones((), dtype=dtype)
        expected_dtype = standardize_dtype(jnp.nan_to_num(x_jax).dtype)

        self.assertEqual(
            standardize_dtype(knp.nan_to_num(x).dtype), expected_dtype
        )
        self.assertEqual(
            standardize_dtype(knp.NanToNum().symbolic_call(x).dtype),
            expected_dtype,
        )

    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
    def test_nonzero(self, dtype):
        import jax.numpy as jnp

        x = knp.ones((1,), dtype=dtype)
        x_jax = jnp.ones((1,), dtype=dtype)
        expected_dtype = standardize_dtype(jnp.nonzero(x_jax)[0].dtype)

        self.assertEqual(
            standardize_dtype(knp.nonzero(x)[0].dtype), expected_dtype
        )
        # TODO: verify Nonzero

    @parameterized.named_parameters(
        named_product(dtypes=itertools.combinations(ALL_DTYPES, 2))
    )
    def test_not_equal(self, dtypes):
        import jax.numpy as jnp

        dtype1, dtype2 = dtypes
        x1 = knp.ones((), dtype=dtype1)
        x2 = knp.ones((), dtype=dtype2)
        x1_jax = jnp.ones((), dtype=dtype1)
        x2_jax = jnp.ones((), dtype=dtype2)
        expected_dtype = standardize_dtype(jnp.not_equal(x1_jax, x2_jax).dtype)

        self.assertEqual(
            standardize_dtype(knp.not_
...[1140 characters omitted]...
test_cumprod(self, axis, dtype):
3348:    def test_cumsum(self, axis, dtype):
3406:    def test_diff(self):
3707:    def test_pad(self, dtype, mode, constant_values):
4140:class NumpyArrayCreateOpsCorrectnessTest(testing.TestCase):
4323:class SparseTest(testing.TestCase, parameterized.TestCase):
4682:class NumpyDtypeTest(testing.TestCase, parameterized.TestCase):
5604:    def test_cumprod(self, dtype):
5620:    def test_cumsum(self, dtype):
5664:    def test_diff(self, dtype):
6794:    def test_nan_to_num(self, dtype):
6881:    def test_pad(self, dtype):
7594:    def test_where(self, dtypes):
7617:    def test_where_python_types(self, dtype):
5dd801a15 Fix CI
c2733bfa9 Refactor testing logic
a48c46182 skip test on tf
afeec7279 Skip test
121055f73 Adjust tests
6f185286a Disable certain tests on GPU
ab2611985 feat(ops): support `np.correlate` (#19421)
97b082dfe Refactor dtypes and add float8_* dtypes (#19401)
from keras.api_export import keras_export
from keras.utils import tree
from keras.utils.naming import auto_name


@keras_export("keras.KerasTensor")
class KerasTensor:
    """Symbolic tensor -- encapsulates a shape and a dtype.

    You can use `KerasTensor` instances to build computation
    graphs of Keras operations, such as `keras.Function`
    objects or Functional `keras.models.Model` objects.

    Example:

    >>> x = keras.KerasTensor(shape=(3, 4), dtype="float32")
    >>> x.shape
    (3, 4)
    >>> x.dtype
    float32

    Calling a Keras operation (including a layer or a model)
    on a `KerasTensor` instance will return another `KerasTensor`
    instance with the appropriate shape and dtype. This is
    called a "symbolic call" (since there is no actual data
    involved). The computation of the correct output shape and
    dtype is called "static shape inference".
    """

    def __init__(
        self,
        shape,
        dtype="float32",
        sparse=False,
        record_history=True,
        name=None,
    ):
        from keras import backend

        self.shape = backend.standardize_shape(shape)
        self.dtype = backend.standardize_dtype(dtype)
        self.sparse = sparse
        self.name = name or auto_name(self.__class__.__name__)
        self.record_history = record_history

    @property
    def ndim(self):
        return len(self.shape)

    def reshape(self, newshape):
        from keras import ops

        return ops.Reshape(newshape)(self)

    def squeeze(self, axis=None):
        from keras import ops

        return ops.Squeeze(axis)(self)

    def __array__(self):
293:def any_symbolic_tensors(args=None, kwargs=None):
294-    args = args or ()
295-    kwargs = kwargs or {}
296-    for x in tree.flatten((args, kwargs)):
297-        if isinstance(x, KerasTensor):
298-            return True
299-    return False
300-
301-
302-@keras_export(["keras.utils.is_keras_tensor", "keras.backend.is_keras_tensor"])
303-def is_keras_tensor(x):
304-    """Returns whether `x` is a Keras tensor.
305-
306-    A "Keras tensor" is a *symbolic tensor*, such as a tensor
307-    that was created via `Input()`. A "symbolic tensor"
308-    can be understood as a placeholder -- it does not
import inspect
import textwrap

from keras import backend
from keras import dtype_policies
from keras.api_export import keras_export
from keras.backend.common.keras_tensor import any_symbolic_tensors
from keras.ops.node import Node
from keras.utils import python_utils
from keras.utils import traceback_utils
from keras.utils import tree
from keras.utils.naming import auto_name


@keras_export("keras.Operation")
class Operation:
    def __init__(self, dtype=None, name=None):
        if name is None:
            name = auto_name(self.__class__.__name__)
        if not isinstance(name, str) or "/" in name:
            raise ValueError(
                "Argument `name` must be a string and "
                "cannot contain character `/`. "
                f"Received: name={name} (of type {type(name)})"
            )
        self.dtype_policy = dtype_policies.get(dtype)
        self.name = name
        self._inbound_nodes = []
        self._outbound_nodes = []

    @traceback_utils.filter_traceback
    def __call__(self, *args, **kwargs):
        if traceback_utils.is_traceback_filtering_enabled():
            # Wrap self.call to provide helpful info in case of exception
            if any_symbolic_tensors(args, kwargs):
                call_fn = self.symbolic_call
            else:
                if isinstance(
                    self.dtype_policy, dtype_policies.QuantizedDTypePolicy
                ):
                    call_fn = self.quantized_call
                else:
                    call_fn = self.call
            call_fn = traceback_utils.inject_argument_info_in_traceback(
                call_fn,
                object_name=(f"{self.__class__.__name__}.call()"),
            )
            return call_fn(*args, **kwargs)

        # Plain flow.
        if any_symbolic_tensors(args, kwargs):
            return self.symbolic_call(*args, **kwargs)
        if isinstance(self.dtype_policy, dtype_policies.QuantizedDTypePolicy):
            return self.quantized_call(*args, **kwargs)
        else:
            return self.call(*args, **kwargs)

    def symbolic_call(self, *args, **kwargs):
        # Perform shape/dtype inference.
        outputs = self.compute_output_spec(*args, **kwargs)
        # Record a new node in the operations graph.
        # The Node wires itself to inbound and outbound ops.  The
        # Node constructor updates this op's self._inbound_nodes,
        # sets _keras_history on the outputs, and adds itself to the
        # `_outbound_nodes` of the ops that produced the inputs to this
        # call.
        Node(
            operation=self, call_args=args, call_kwargs=kwargs, outputs=outputs
        )
        return outputs

    def call(self, *args, **kwargs):
        raise NotImplementedError

    def quantized_call(self, *args, **kwargs):
        raise NotImplementedError

    def compute_output_spec(self, *args, **kwargs):
        try:
            return backend.compute_output_spec(self.call, *args, **kwargs)
        except Exception as e:
            if isinstance(e, TypeError):
                raise e
            else:
                new_e = RuntimeError(
                    "Could not automatically infer the output shape / dtype of "
                    f"'{self.name}' (of type {self.__class__.__name__}). "
                    f"Either the `{self.__class__.__name__}.call()` method "
                    f"is incorrect, or you need to implement the "
                    f"`{self.__class__.__name__}.compute_output_spec() / "
                    "compute_output_shape()` method. "
                    f"Error encountered:\n\n{e}"
                )
                raise new_e.with_traceback(e.__traceback__) from None

    def __new__(cls, *args, **kwargs):
        """We override __new__ to saving serializable constructor arguments.

        These arguments are used to auto-generate an object serialization
        config, which enables user-created subclasses to be serializable
        out of the box in most cases without forcing the user
        to manually implement `get_config()`.
        """
        # Generate a config to be returned by default by `get_config()`.
        arg_names = inspect.getfullargspec(cls.__init__).args
        kwargs.update(dict(zip(arg_names[1 : len(args) + 1], args)))
        instance = super(Operation, cls).__new__(cls)
        # For safety, we only rely on auto-configs for a small set of
        # serializable types.
        supported_types = (str, int, float, bool, type(None))
        self.true_positives.assign(ops.zeros((num_thresholds,)))
        self.false_positives.assign(ops.zeros((num_thresholds,)))
        self.true_negatives.assign(ops.zeros((num_thresholds,)))
        self.false_negatives.assign(ops.zeros((num_thresholds,)))

    def get_config(self):
        config = {"class_id": self.class_id}
        base_config = super().get_config()
        return {**base_config, **config}

    def _find_max_under_constraint(self, constrained, dependent, predicate):
        """Returns the maximum of dependent_statistic that satisfies the
        constraint.

        Args:
            constrained: Over these values the constraint is specified. A rank-1
                tensor.
            dependent: From these values the maximum that satiesfies the
                constraint is selected. Values in this tensor and in
                `constrained` are linked by having the same threshold at each
                position, hence this tensor must have the same shape.
            predicate: A binary boolean functor to be applied to arguments
                `constrained` and `self.value`, e.g. `ops.greater`.

        Returns:
            maximal dependent value, if no value satisfies the constraint 0.0.
        """
        feasible = backend.convert_to_numpy(
            ops.nonzero(predicate(constrained, self.value))
        )

        feasible_exists = ops.greater(ops.size(feasible), 0)
        max_dependent = ops.max(ops.take(dependent, feasible), initial=0)

        return ops.where(feasible_exists, max_dependent, 0.0)


@keras_export("keras.metrics.SensitivityAtSpecificity")
class SensitivityAtSpecificity(SensitivitySpecificityBase):
    """Computes best sensitivity where specificity is >= specified value.

    `Sensitivity` measures the proportion of actual positives that are correctly
    identified as such `(tp / (tp + fn))`.
    `Specificity` measures the proportion of actual negatives that are correctly
    identified as such `(tn / (tn + fp))`.

    This metric creates four local variables, `true_positives`,
    `true_negatives`, `false_positives` and `false_negatives` that are used to
    compute the sensitivity at the given specificity. The threshold for the
    given specificity value is computed and used to evaluate the corresponding
    sensitivity.

~~~

#### 5. bash

~~~
cd /testbed && ls keras/ops; python - <<'E'
import ast,glob
for f in sorted(glob.glob('keras/ops/*.py')):
    if f.endswith('_test.py'): continue
    s=open(f).read(); t=ast.parse(s)
    for n in t.body:
        g=ast.get_source_segment(s,n)
        if isinstance(n,ast.FunctionDef) and n.decorator_list and 'any_symbolic' not in g:
            print(f,n.name,n.lineno,'|',g.splitlines()[-1].strip())
E
sed -n 2005,2070p keras/ops/numpy.py; sed -n 4225,4245p keras/ops/numpy.py
grep -n "isnan\|def test_ndim\|def test_moveaxis\|nan_to_num\|NanToNum\|def test_ones_like\|knp.where\|knp.Where\|^class\|def test_trapezoid\|def test_divmod\|def test_meshgrid\|def test_split" keras/ops/numpy_test.py
~~~

#### 6. bash

~~~
cd /testbed && for b in tensorflow jax torch; do echo "== $b"; KERAS_BACKEND=$b python - 2>&1 <<'E' | tail -12
import keras
from keras import KerasTensor
from keras.ops import numpy as knp
def t(f):
    try: print(f())
    except Exception as e: print(type(e).__name__, str(e)[:250])
x=KerasTensor((None,5,6))
t(lambda: knp.nonzero(x)); t(lambda: knp.Nonzero()(x)); t(lambda: knp.nan_to_num(x)); t(lambda: knp.NanToNum()(x))
t(lambda: knp.pad(x,1)); t(lambda: knp.diff(x)); t(lambda: knp.where(x))
E
done; sed -n 765,805p keras/backend/tensorflow/numpy.py; sed -n 1360,1386p keras/backend/tensorflow/numpy.py
~~~

**Result 5**

~~~
exit code 0, 12.3s
__init__.py
__pycache__
core.py
core_test.py
function.py
function_test.py
image.py
image_test.py
linalg.py
linalg_test.py
math.py
math_test.py
nn.py
nn_test.py
node.py
node_test.py
numpy.py
numpy_test.py
operation.py
operation_test.py
operation_utils.py
operation_utils_test.py
symbolic_arguments.py
symbolic_arguments_test.py
keras/ops/core.py while_loop 230 | )
keras/ops/core.py stop_gradient 291 | return backend.core.stop_gradient(variable)
keras/ops/core.py convert_to_tensor 477 | return backend.convert_to_tensor(x, dtype=dtype, sparse=sparse)
keras/ops/core.py cond 565 | return Cond()(pred, true_fn, false_fn)
keras/ops/core.py vectorized_map 581 | return backend.core.vectorized_map(function, elements)
keras/ops/core.py is_tensor 614 | return backend.core.is_tensor(x)
keras/ops/core.py custom_gradient 630 | return backend.core.custom_gradient(f)
keras/ops/numpy.py abs 258 | return absolute(x)
keras/ops/numpy.py arange 653 | return backend.numpy.arange(start, stop, step=step, dtype=dtype)
keras/ops/numpy.py conj 1520 | return conjugate(x)
keras/ops/numpy.py cumprod 1778 | return Cumprod(axis=axis, dtype=dtype)(x)
keras/ops/numpy.py cumsum 1817 | return Cumsum(axis=axis, dtype=dtype)(x)
keras/ops/numpy.py diff 2030 | return Diff(n=n, axis=axis)(a)
keras/ops/numpy.py empty 2448 | return backend.numpy.empty(shape, dtype=dtype)
keras/ops/numpy.py full 2658 | return backend.numpy.full(shape, fill_value, dtype=dtype)
keras/ops/numpy.py identity 2893 | return backend.numpy.identity(n, dtype=dtype)
keras/ops/numpy.py nan_to_num 3954 | return backend.numpy.nan_to_num(x)
keras/ops/numpy.py nonzero 3997 | return backend.numpy.nonzero(x)
keras/ops/numpy.py pad 4193 | return Pad(pad_width, mode=mode)(x, constant_values=constant_values)
keras/ops/numpy.py tri 5261 | return backend.numpy.tri(N, M=M, k=k, dtype=dtype)
keras/ops/numpy.py zeros 5968 | return backend.numpy.zeros(shape, dtype=dtype)
keras/ops/numpy.py ones 5991 | return backend.numpy.ones(shape, dtype=dtype)
keras/ops/numpy.py eye 6016 | return backend.numpy.eye(N, M=M, k=k, dtype=dtype)
keras/ops/operation_utils.py get_source_inputs 371 | return source_tensors
        x,
        offset=offset,
        axis1=axis1,
        axis2=axis2,
    )


class Diff(Operation):
    def __init__(self, n=1, axis=-1):
        super().__init__()
        self.n = n
        self.axis = axis

    def call(self, a):
        return backend.numpy.diff(a, n=self.n, axis=self.axis)

    def compute_output_spec(self, a):
        shape = list(a.shape)
        size = shape[self.axis]
        if size is not None:
            shape[self.axis] = builtins.max(size - self.n, 0)
        return KerasTensor(shape, dtype=a.dtype)


@keras_export(["keras.ops.diff", "keras.ops.numpy.diff"])
def diff(a, n=1, axis=-1):
    """Calculate the n-th discrete difference along the given axis.

    The first difference is given by `out[i] = a[i+1] - a[i]` along
    the given axis, higher differences are calculated by using `diff`
    recursively.

    Args:
        a: Input tensor.
        n: The number of times values are differenced. Defaults to `1`.
        axis: Axis to compute discrete difference(s) along.
            Defaults to `-1`.(last axis).

    Returns:
        Tensor of diagonals.

    Examples:
    >>> from keras import ops
    >>> x = ops.convert_to_tensor([1, 2, 4, 7, 0])
    >>> ops.diff(x)
    array([ 1,  2,  3, -7])
    >>> ops.diff(x, n=2)
    array([  1,   1, -10])

    >>> x = ops.convert_to_tensor([[1, 3, 6, 10], [0, 5, 6, 8]])
    >>> ops.diff(x)
    array([[2, 3, 4],
           [5, 1, 2]])
    >>> ops.diff(x, axis=0)
    array([[-1,  2,  0, -2]])
    """
    return Diff(n=n, axis=axis)(a)


class Digitize(Operation):
    def call(self, x, bins):
        return backend.numpy.digitize(x, bins)

    def compute_output_spec(self, x, bins):
        bins_shape = bins.shape
        if len(bins_shape) > 1:
    return Pad(pad_width, mode=mode)(x, constant_values=constant_values)


class Prod(Operation):
    def __init__(self, axis=None, keepdims=False, dtype=None):
        super().__init__()
        if isinstance(axis, int):
            self.axis = [axis]
        else:
            self.axis = axis
        self.keepdims = keepdims
        self.dtype = dtype

    def call(self, x):
        return backend.numpy.prod(
            x,
            axis=self.axis,
            keepdims=self.keepdims,
            dtype=self.dtype,
        )

21:class NumpyTwoInputOpsDynamicShapeTest(testing.TestCase):
276:        self.assertEqual(knp.where(condition, x, y).shape, (2, None, 3))
277:        self.assertEqual(knp.where(condition).shape, (2, None, 1))
389:class NumpyTwoInputOpsStaticShapeTest(testing.TestCase):
816:        self.assertEqual(knp.where(condition, x, y).shape, (2, 3))
817:        self.assertAllEqual(knp.where(condition).shape, (2, 3))
884:class NumpyOneInputOpsDynamicShapeTest(testing.TestCase):
1247:    def test_isnan(self):
1249:        self.assertEqual(knp.isnan(x).shape, (None, 3))
1289:    def test_meshgrid(self):
1298:    def test_moveaxis(self):
1310:    def test_ndim(self):
1314:    def test_ones_like(self):
1399:    def test_split(self):
1471:class NumpyOneInputOpsStaticShapeTest(testing.TestCase):
1754:    def test_isnan(self):
1756:        self.assertEqual(knp.isnan(x).shape, (2, 3))
1794:    def test_meshgrid(self):
1807:    def test_moveaxis(self):
1815:    def test_ndim(self):
1819:    def test_ones_like(self):
1902:    def test_split(self):
1975:class NumpyTwoInputOpsCorretnessTest(testing.TestCase, parameterized.TestCase):
2769:        self.assertAllClose(knp.where(x > 1, x, y), np.where(x > 1, x, y))
2770:        self.assertAllClose(knp.Where()(x > 1, x, y), np.where(x > 1, x, y))
2771:        self.assertAllClose(knp.where(x > 1), np.where(x > 1))
2772:        self.assertAllClose(knp.Where()(x > 1), np.where(x > 1))
2777:            knp.where(x > 1, x, None)
2814:class NumpyOneInputOpsCorrectnessTest(testing.TestCase, parameterized.TestCase):
3513:    def test_isnan(self):
3515:        self.assertAllClose(knp.isnan(x), np.isnan(x))
3516:        self.assertAllClose(knp.Isnan()(x), np.isnan(x))
3619:    def test_meshgrid(self):
3654:    def test_moveaxis(self):
3677:    def test_ndim(self):
3687:    def test_ones_like(self):
3862:    def test_split(self):
3898:    def test_split_with_jit_in_tf(self):
4140:class NumpyArrayCreateOpsCorrectnessTest(testing.TestCase):
4323:class SparseTest(testing.TestCase, parameterized.TestCase):
4682:class NumpyDtypeTest(testing.TestCase, parameterized.TestCase):
6283:    def test_isnan(self, dtype):
6288:        expected_dtype = standardize_dtype(jnp.isnan(x_jax).dtype)
6290:        self.assertEqual(standardize_dtype(knp.isnan(x).dtype), expected_dtype)
6664:    def test_meshgrid(self, dtype):
6779:    def test_moveaxis(self, dtype):
6794:    def test_nan_to_num(self, dtype):
6799:        expected_dtype = standardize_dtype(jnp.nan_to_num(x_jax).dtype)
6802:            standardize_dtype(knp.nan_to_num(x).dtype), expected_dtype
6805:            standardize_dtype(knp.NanToNum().symbolic_call(x).dtype),
6844:    def test_ones_like(self, dtype):
7162:    def test_split(self, dtype):
7609:            standardize_dtype(knp.where(condition, x1, x2).dtype),
7613:            knp.Where().symbolic_call(condition, x1, x2).dtype, expected_dtype
7642:                standardize_dtype(knp.where(condition, x, 1).dtype),
7646:                knp.Where().symbolic_call(condition, x, 1).dtype, expected_dtype
7659:                standardize_dtype(knp.where(condition, x, 1.0).dtype),
7663:                knp.Where().symbolic_call(condition, x, 1.0).dtype,

~~~

**Result 6**

~~~
exit code 0, 5.0s
== tensorflow
2026-12-23 11:23:40.318442: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:23:40.614014: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
ValueError A KerasTensor cannot be used as input to a TensorFlow function. A KerasTensor is a symbolic placeholder for a shape and dtype, used when constructing Keras Functional models or Keras Functions. You can only use it as input to a Keras layer or a Keras
[<KerasTensor shape=(None,), dtype=int32, sparse=False, name=keras_tensor_1>, <KerasTensor shape=(None,), dtype=int32, sparse=False, name=keras_tensor_2>, <KerasTensor shape=(None,), dtype=int32, sparse=False, name=keras_tensor_3>]
ValueError A KerasTensor cannot be used as input to a TensorFlow function. A KerasTensor is a symbolic placeholder for a shape and dtype, used when constructing Keras Functional models or Keras Functions. You can only use it as input to a Keras layer or a Keras
<KerasTensor shape=(None, 5, 6), dtype=float32, sparse=False, name=keras_tensor_4>
<KerasTensor shape=(None, 7, 8), dtype=float32, sparse=False, name=keras_tensor_5>
<KerasTensor shape=(None, 5, 5), dtype=float32, sparse=False, name=keras_tensor_6>
<KerasTensor shape=(None, 5, 6), dtype=int64, sparse=False, name=keras_tensor_7>
== jax
ValueError A KerasTensor cannot be used as input to a JAX function. A KerasTensor is a symbolic placeholder for a shape and dtype, used when constructing Keras Functional models or Keras Functions. You can only use it as input to a Keras layer or a Keras operat
TypeError Exception encountered when calling Nonzero.call().

Shapes must be 1D sequences of concrete values of integer type, got (None, 5, 6).

Arguments received by Nonzero.call():
  • args=('<KerasTensor shape=(None, 5, 6), dtype=float32, sparse=Fal
ValueError A KerasTensor cannot be used as input to a JAX function. A KerasTensor is a symbolic placeholder for a shape and dtype, used when constructing Keras Functional models or Keras Functions. You can only use it as input to a Keras layer or a Keras operat
<KerasTensor shape=(None, 5, 6), dtype=float32, sparse=False, name=keras_tensor_1>
<KerasTensor shape=(None, 7, 8), dtype=float32, sparse=False, name=keras_tensor_2>
<KerasTensor shape=(None, 5, 5), dtype=float32, sparse=False, name=keras_tensor_3>
<KerasTensor shape=(None, 5, 6), dtype=int32, sparse=False, name=keras_tensor_4>
== torch
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/testbed/keras/__init__.py", line 1, in <module>
    from keras import activations
  File "/testbed/keras/activations/__init__.py", line 3, in <module>
    from keras.activations.activations import elu
  File "/testbed/keras/activations/activations.py", line 1, in <module>
    from keras import backend
  File "/testbed/keras/backend/__init__.py", line 7, in <module>
    import torch
ModuleNotFoundError: No module named 'torch'
    x_shape = x.shape
    if x_shape.rank == 0:
        return tf.cast([0], "int32")

    if axis is None:
        x = tf.reshape(x, [-1])
        axis = 0
    return tf.argsort(x, axis=axis)


def array(x, dtype=None):
    return convert_to_tensor(x, dtype=dtype)


def average(x, axis=None, weights=None):
    x = convert_to_tensor(x)
    axis = to_tuple_or_list(axis)
    dtypes_to_resolve = [x.dtype, float]
    if weights is not None:
        weights = convert_to_tensor(weights)
        dtypes_to_resolve.append(weights.dtype)
    result_dtype = dtypes.result_type(*dtypes_to_resolve)
    compute_dtype = result_dtype
    # TODO: since tfnp.average incorrectly promote bfloat16 to float64, we
    # need to cast to float32 first and then cast back to bfloat16
    if compute_dtype == "bfloat16":
        compute_dtype = "float32"
    x = tf.cast(x, compute_dtype)
    if weights is not None:
        weights = tf.cast(weights, compute_dtype)
    if axis is None:
        x = tfnp.average(x, weights=weights, axis=None)
        return tf.cast(x, result_dtype)
    for a in axis:
        # `tfnp.average` does not handle multiple axes.
        x = tfnp.average(x, weights=weights, axis=a)
    return tf.cast(x, result_dtype)


def broadcast_to(x, shape):
    return tf.broadcast_to(x, shape)


def mod(x1, x2):
    x1 = convert_to_tensor(x1)
    x2 = convert_to_tensor(x2)
    dtype = dtypes.result_type(x1.dtype, x2.dtype)
    if dtype == "bool":
        dtype = "int32"
    x1 = tf.cast(x1, dtype)
    x2 = tf.cast(x2, dtype)
    return tf.math.mod(x1, x2)


def moveaxis(x, source, destination):
    return tfnp.moveaxis(x, source=source, destination=destination)


def nan_to_num(x):
    x = convert_to_tensor(x)

    dtype = x.dtype
    dtype_as_dtype = tf.as_dtype(dtype)
    if dtype_as_dtype.is_integer or not dtype_as_dtype.is_numeric:
        return x

    # Replace NaN with 0
    x = tf.where(tf.math.is_nan(x), tf.constant(0, dtype), x)

~~~

#### 7. bash

~~~
cd /testbed && sed -n 1296,1320p keras/ops/numpy_test.py; echo ----; sed -n 1805,1825p keras/ops/numpy_test.py; echo; sed -n 1,20p keras/ops/numpy_test.py; sed -n 3895,3920p keras/ops/numpy_test.py
~~~

**Result 7**

~~~
exit code 0, 0.2s
            knp.meshgrid(x, y, indexing="kk")

    def test_moveaxis(self):
        x = KerasTensor((None, 3, 4, 5))
        self.assertEqual(knp.moveaxis(x, 0, -1).shape, (3, 4, 5, None))
        self.assertEqual(knp.moveaxis(x, -1, 0).shape, (5, None, 3, 4))
        self.assertEqual(
            knp.moveaxis(x, [0, 1], [-1, -2]).shape, (4, 5, 3, None)
        )
        self.assertEqual(knp.moveaxis(x, [0, 1], [1, 0]).shape, (3, None, 4, 5))
        self.assertEqual(
            knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, None, 3)
        )

    def test_ndim(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.ndim(x).shape, (2,))

    def test_ones_like(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.ones_like(x).shape, (None, 3))
        self.assertEqual(knp.ones_like(x).dtype, x.dtype)

    def test_zeros_like(self):
        x = KerasTensor((None, 3))
----
            knp.meshgrid(x, y, indexing="kk")

    def test_moveaxis(self):
        x = KerasTensor((2, 3, 4, 5))
        self.assertEqual(knp.moveaxis(x, 0, -1).shape, (3, 4, 5, 2))
        self.assertEqual(knp.moveaxis(x, -1, 0).shape, (5, 2, 3, 4))
        self.assertEqual(knp.moveaxis(x, [0, 1], [-1, -2]).shape, (4, 5, 3, 2))
        self.assertEqual(knp.moveaxis(x, [0, 1], [1, 0]).shape, (3, 2, 4, 5))
        self.assertEqual(knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, 2, 3))

    def test_ndim(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.ndim(x).shape, (2,))

    def test_ones_like(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.ones_like(x).shape, (2, 3))
        self.assertEqual(knp.ones_like(x).dtype, x.dtype)

    def test_zeros_like(self):
        x = KerasTensor((2, 3))

import contextlib
import functools
import itertools
import math
import warnings

import numpy as np
import pytest
from absl.testing import parameterized

import keras
from keras import backend
from keras import testing
from keras.backend.common import dtypes
from keras.backend.common import standardize_dtype
from keras.backend.common.keras_tensor import KerasTensor
from keras.ops import numpy as knp
from keras.testing.test_utils import named_product


        backend.backend() != "tensorflow",
        reason="Only test tensorflow backend",
    )
    def test_split_with_jit_in_tf(self):
        import tensorflow as tf

        x = knp.array([[1, 2, 3], [3, 2, 1]])
        indices = knp.array([1, 2])
        x_np = np.array([[1, 2, 3], [3, 2, 1]])
        indices_np = np.array([1, 2])

        @tf.function(jit_compile=True)
        def fn(x, indices, axis):
            return knp.split(x, indices, axis=axis)

        self.assertAllClose(
            fn(x, indices, axis=1),
            np.split(x_np, indices_np, axis=1),
        )

    def test_sqrt(self):
        x = np.array([[1, 4, 9], [16, 25, 36]], dtype="float32")
        ref_y = np.sqrt(x)
        y = knp.sqrt(x)
        self.assertEqual(standardize_dtype(y.dtype), "float32")
        self.assertAllClose(y, ref_y)

~~~

**Assistant**

~~~
Writing the tests first. `nan_to_num` has the same missing check, so it gets cases too.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "            knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, None, 3)\n        )\n\n    def test_ndim(self):\n        x = KerasTensor((None, 3))\n        self.assertEqual(knp.ndim(x).shape, (2,))\n",
 "new": "            knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, None, 3)\n        )\n\n    def test_nan_to_num(self):\n        x = KerasTensor((None, 3))\n        self.assertEqual(knp.nan_to_num(x).shape, (None, 3))\n\n    def test_ndim(self):\n        x = KerasTensor((None, 3))\n        self.assertEqual(knp.ndim(x).shape, (2,))\n\n    def test_nonzero(self):\n        # One vector of indices per dimension of `x`.\n        for shape in ((None,), (None, 5, 6)):\n            x = KerasTensor(shape)\n            for result in (knp.nonzero(x), knp.Nonzero()(x)):\n                self.assertLen(result, len(shape))\n                for indices in result:\n                    self.assertIsInstance(indices, KerasTensor)\n                    self.assertEqual(indices.shape, (None,))\n                    self.assertEqual(indices.dtype, \"int32\")\n"
}
~~~

**Result 8**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "        self.assertEqual(knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, 2, 3))\n\n    def test_ndim(self):\n        x = KerasTensor((2, 3))\n        self.assertEqual(knp.ndim(x).shape, (2,))\n",
 "new": "        self.assertEqual(knp.moveaxis(x, [0, 1], [-2, -1]).shape, (4, 5, 2, 3))\n\n    def test_nan_to_num(self):\n        x = KerasTensor((2, 3))\n        self.assertEqual(knp.nan_to_num(x).shape, (2, 3))\n\n    def test_ndim(self):\n        x = KerasTensor((2, 3))\n        self.assertEqual(knp.ndim(x).shape, (2,))\n\n    def test_nonzero(self):\n        # The number of non-zero elements is unknown even for static shapes.\n        x = KerasTensor((2, 3))\n        result = knp.nonzero(x)\n        self.assertLen(result, 2)\n        self.assertEqual(result[0].shape, (None,))\n        self.assertEqual(result[1].shape, (None,))\n"
}
~~~

**Result 9**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "        self.assertAllClose(knp.Nonzero()(x), np.nonzero(x))\n",
 "new": "        self.assertAllClose(knp.Nonzero()(x), np.nonzero(x))\n\n    def test_nonzero_in_function(self):\n        inputs = KerasTensor((None, 3))\n        fn = keras.Function(inputs, knp.nonzero(inputs))\n        x = np.array([[1, 0, 3], [0, 2, 0]], dtype=\"float32\")\n        for out, ref in zip(fn(x), np.nonzero(x)):\n            self.assertAllClose(out, ref)\n\n    def test_nan_to_num_in_function(self):\n        inputs = KerasTensor((None, 3))\n        fn = keras.Function(inputs, knp.nan_to_num(inputs))\n        x = np.array([[1, np.nan, np.inf]], dtype=\"float32\")\n        self.assertAllClose(fn(x), np.nan_to_num(x))\n"
}
~~~

**Result 10**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "        # TODO: verify Nonzero\n",
 "new": "        self.assertEqual(\n            standardize_dtype(knp.Nonzero().symbolic_call(x)[0].dtype),\n            expected_dtype,\n        )\n"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q keras/ops/numpy_test.py -k \"nonzero or nan_to_num\" 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\" | cut -c1-200; done",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 28.4s
== tensorflow
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nan_to_num_in_function
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nonzero_in_function
================ 6 failed, 43 passed, 5426 deselected in 4.62s =================
== jax
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nan_to_num_in_function
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nonzero_in_function
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_bfloat16 - jax.e...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_bool - jax.error...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_float16 - jax.er...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_float32 - jax.er...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_float64 - jax.er...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_int16 - jax.erro...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_int32 - jax.erro...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_int64 - jax.erro...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_int8 - jax.error...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_none - jax.error...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_uint16 - jax.err...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_uint32 - jax.err...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_nonzero_uint8 - jax.erro...
=============== 19 failed, 30 passed, 5426 deselected in 11.21s ================
== numpy
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nan_to_num
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_nonzero
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nan_to_num_in_function
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nonzero_in_function
================ 6 failed, 43 passed, 5426 deselected in 3.78s =================

~~~

**Assistant**

~~~
They fail for the reason given in the issue. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/ops/numpy.py",
 "old": "class Nonzero(Operation):\n    def call(self, x):\n        return backend.numpy.nonzero(x)\n",
 "new": "class Nonzero(Operation):\n    def call(self, x):\n        return backend.numpy.nonzero(x)\n\n    def compute_output_spec(self, x):\n        # One vector of indices per dimension of `x`. Their common length is the\n        # number of non-zero elements, which is not known statically.\n        return tuple(\n            KerasTensor((None,), dtype=\"int32\") for _ in range(len(x.shape))\n        )\n"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/ops/numpy.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/ops/numpy.py",
 "old": "        Indices of elements that are non-zero.\n    \"\"\"\n    return",
 "new": "        Indices of elements that are non-zero.\n    \"\"\"\n    if any_symbolic_tensors((x,)):\n        return Nonzero().symbolic_call(x)\n    return"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/ops/numpy.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/ops/numpy.py",
 "old": "class NanToNum(Operation):\n    def call(self, x):\n        return backend.numpy.nan_to_num(x)\n",
 "new": "class NanToNum(Operation):\n    def call(self, x):\n        return backend.numpy.nan_to_num(x)\n\n    def compute_output_spec(self, x):\n        return KerasTensor(x.shape, dtype=x.dtype)\n"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/ops/numpy.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/keras/ops/numpy.py",
 "old": "        `x`, with non-finite values replaced.\n    \"\"\"\n    return",
 "new": "        `x`, with non-finite values replaced.\n    \"\"\"\n    if any_symbolic_tensors((x,)):\n        return NanToNum().symbolic_call(x)\n    return"
}
~~~

**Result 16**

~~~
Edited /testbed/keras/ops/numpy.py (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q keras/ops/numpy_test.py keras/metrics/confusion_metrics_test.py keras/ops/function_test.py 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed|failed\" | cut -c1-200|tail -25; done; black --check --line-length 80 keras/ops/numpy.py keras/ops/numpy_test.py; git diff keras/ops/numpy.py",
 "timeout_s": 1800
}
~~~

**Result 17**

~~~
exit code 0, 377.8s
== tensorflow
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[0.5, 10.5]_5_none
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_0_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_0_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_0_float32
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_0_none
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_1_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_1_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_1_float32
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_1_none
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_5_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_5_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_5_float32
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0, 1], dtype=int32), array([10, 20], dtype=int32)]_5_none
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_0_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_0_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_0_float64
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_1_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_1_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_1_float64
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_5_bfloat16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_5_float16
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_linspace_[array([0., 1.], dtype=float32), array([10., 20.], dtype=float32)]_5_float64
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint16 - Assertion...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint8 - AssertionE...
=========== 50 failed, 5509 passed, 49 skipped in 123.64s (0:02:03) ============
== jax
E       AttributeError: module 'keras' has no attribute 'Function'
E       AttributeError: module 'keras' has no attribute 'Function'
E           AssertionError:
E           - int32
E           + uint32
E           ? +
E           AssertionError:
E           - int32
E           + uint32
E           ? +
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nan_to_num_in_function
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nonzero_in_function
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint16 - Assertion...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint8 - AssertionE...
============ 4 failed, 5519 passed, 85 skipped in 141.28s (0:02:21) ============
== numpy
E       AttributeError: module 'keras' has no attribute 'Function'
E       AttributeError: module 'keras' has no attribute 'Function'
E           OverflowError: Python integer -2 out of bounds for uint16
E           OverflowError: Python integer -2 out of bounds for uint32
E           OverflowError: Python integer -2 out of bounds for uint8
E           AssertionError:
E           - int32
E           + uint32
E           ? +
E           AssertionError:
E           - int32
E           + uint32
E           ? +
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nan_to_num_in_function
FAILED keras/ops/numpy_test.py::NumpyOneInputOpsCorrectnessTest::test_nonzero_in_function
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint16 - OverflowEr...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint32 - OverflowEr...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint8 - OverflowErr...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint16 - Assertion...
FAILED keras/ops/numpy_test.py::NumpyDtypeTest::test_trace_uint8 - AssertionE...
============ 7 failed, 4916 passed, 685 skipped in 84.56s (0:01:24) ============
/usr/bin/bash: line 1: black: command not found
diff --git a/keras/ops/numpy.py b/keras/ops/numpy.py
index 25f1809d6..b56e7d0ba 100644
--- a/keras/ops/numpy.py
+++ b/keras/ops/numpy.py
@@ -3944,6 +3944,9 @@ class NanToNum(Operation):
     def call(self, x):
         return backend.numpy.nan_to_num(x)

+    def compute_output_spec(self, x):
+        return KerasTensor(x.shape, dtype=x.dtype)
+

 @keras_export(
     [
@@ -3960,6 +3963,8 @@ def nan_to_num(x):
     Returns:
         `x`, with non-finite values replaced.
     """
+    if any_symbolic_tensors((x,)):
+        return NanToNum().symbolic_call(x)
     return backend.numpy.nan_to_num(x)


@@ -3992,6 +3997,13 @@ class Nonzero(Operation):
     def call(self, x):
         return backend.numpy.nonzero(x)

+    def compute_output_spec(self, x):
+        # One vector of indices per dimension of `x`. Their common length is the
+        # number of non-zero elements, which is not known statically.
+        return tuple(
+            KerasTensor((None,), dtype="int32") for _ in range(len(x.shape))
+        )
+

 @keras_export(["keras.ops.nonzero", "keras.ops.numpy.nonzero"])
 def nonzero(x):
@@ -4003,6 +4015,8 @@ def nonzero(x):
     Returns:
         Indices of elements that are non-zero.
     """
+    if any_symbolic_tensors((x,)):
+        return Nonzero().symbolic_call(x)
     return backend.numpy.nonzero(x)



~~~

**Assistant**

~~~
Remaining failures are either my tests' `keras.Function` lookup (not exported at this path) or ops I didn't touch. I'll fix the former and check the latter against a clean checkout.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "        fn = keras.Function(inputs, knp.nonzero(inputs))",
 "new": "        fn = Function(inputs, knp.nonzero(inputs))"
}
~~~

**Result 18**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "        fn = keras.Function(inputs, knp.nan_to_num(inputs))",
 "new": "        fn = Function(inputs, knp.nan_to_num(inputs))"
}
~~~

**Result 19**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/keras/ops/numpy_test.py",
 "old": "from keras.ops import numpy as knp\n",
 "new": "from keras.ops import numpy as knp\nfrom keras.ops.function import Function\n"
}
~~~

**Result 20**

~~~
Edited /testbed/keras/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed && run(){ python -m pytest -q keras/ops/numpy_test.py 2>&1 | grep -E \"^FAILED|passed\" | sed 's/ - .*//' | sort; }\nrm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base\nfor b in tensorflow jax numpy; do export KERAS_BACKEND=$b; run > /tmp/new_$b; (cd /tmp/base && run > /tmp/old_$b; python -c 'import keras;print(keras.__file__)' 2>/dev/null); echo \"== $b\"; diff /tmp/old_$b /tmp/new_$b; done\nrm -rf /tmp/base\nKERAS_BACKEND=tensorflow python - 2>&1 <<'E' | tail -4\nimport numpy as np\nfrom keras import layers, models, ops\ni=layers.Input((3,)); r=ops.nonzero(i)\nm=models.Model(i, ops.stack(r,axis=1)); print(m(np.array([[1,0,3.],[0,2,0]])))\nE\ngit status --short",
 "timeout_s": 1800
}
~~~

**Result 21**

~~~
exit code 0, 1355.5s
/tmp/base/keras/__init__.py
== tensorflow
1c1
< =========== 48 failed, 5372 passed, 49 skipped in 331.82s (0:05:31) ============
---
> =========== 48 failed, 5378 passed, 49 skipped in 206.31s (0:03:26) ============
/tmp/base/keras/__init__.py
== jax
1c1
< ============ 2 failed, 5382 passed, 85 skipped in 199.39s (0:03:19) ============
---
> ============ 2 failed, 5388 passed, 85 skipped in 183.31s (0:03:03) ============
/tmp/base/keras/__init__.py
== numpy
1c1
< =========== 5 failed, 4781 passed, 683 skipped in 111.71s (0:01:51) ============
---
> =========== 5 failed, 4787 passed, 683 skipped in 161.34s (0:02:41) ============
tf.Tensor(
[[0 0]
 [0 2]
 [1 1]], shape=(3, 2), dtype=int32)
 M keras/ops/numpy.py
 M keras/ops/numpy_test.py

~~~

**Assistant**

~~~
`keras.ops.nonzero(x)` now works with symbolic tensors, so you can use it when building Functional models. A small TensorFlow model using it returned the correct indices.

**Changes in `keras/ops/numpy.py`:**
- **`nonzero`**: it now has the missing `any_symbolic_tensors` check. A symbolic call returns a tuple with one `int32` tensor of shape `(None,)` per input dimension. This matches the real output, since the number of non-zero elements isn't known in advance. Defining that shape explicitly was also needed on JAX, where `Nonzero()(x)` itself failed.
- **`nan_to_num`**: it had the same missing check and failed the same way, so I fixed it too. Its output keeps the input's shape and dtype. I checked the other exported ops and found no others with this bug.

**Tests:** I added symbolic shape, dtype and end-to-end cases for these ops to `keras/ops/numpy_test.py`, and they pass on TensorFlow, JAX and NumPy. That file also has failures on each backend (48, 2 and 5), and the same tests fail without my change. PyTorch isn't installed here, so that backend is untested.

**Still open:**
- **`ops.where(condition)` without `x1` and `x2`**: it behaves like `nonzero` on real data, but symbolically it reports a single tensor shaped like `condition`. Existing tests expect that, so I left it alone.
- **JAX with `jit`**: `nonzero` still can't run inside jitted code there, because its output size depends on the data.
~~~

Session completed.
