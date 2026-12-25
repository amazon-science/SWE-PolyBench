# keras-team__keras-19826

Local evaluation result: unresolved.

Submitted patch SHA-256: `98202d9d28629cb502c8000159d566b8250d515d59597dc264b22109697bf21d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n "class Repeat" -A75 keras/src/ops/numpy.py; grep -rn "repeat" keras/src/ops/numpy_test.py; for b in tensorflow torch jax numpy; do grep -n "def repeat" -A32 keras/src/backend/$b/numpy.py; done; cat ~/.keras/keras.json; python -c 'import keras;print(keras.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; grep -n "if self.axis is None" -B12 -A12 keras/src/ops/numpy.py | head -400; git log --oneline -S"Repeat" -- keras/src/ops/numpy.py | head
~~~

**Result 1**

~~~
exit code 0, 9.0s
2305fada8 Merge branch 'master' of github.com:keras-team/keras
230777a2c Fix activity regularizer serialization
314fa3b9e Faster in_top_k implementation for Jax backend (#19814)
4337:class Repeat(Operation):
4338-    def __init__(self, repeats, axis=None):
4339-        super().__init__()
4340-        self.axis = axis
4341-        self.repeats = repeats
4342-
4343-    def call(self, x):
4344-        return backend.numpy.repeat(x, self.repeats, axis=self.axis)
4345-
4346-    def compute_output_spec(self, x):
4347-        x_shape = list(x.shape)
4348-        if self.axis is None:
4349-            if None in x_shape:
4350-                return KerasTensor([None], dtype=x.dtype)
4351-
4352-            x_flatten_size = int(np.prod(x_shape))
4353-            if isinstance(self.repeats, int):
4354-                output_shape = [x_flatten_size * self.repeats]
4355-            else:
4356-                output_shape = [int(np.sum(self.repeats))]
4357-            return KerasTensor(output_shape, dtype=x.dtype)
4358-
4359-        size_on_ax = x_shape[self.axis]
4360-        output_shape = x_shape
4361-        if isinstance(self.repeats, int):
4362-            if size_on_ax is None:
4363-                output_shape[self.axis] = None
4364-            else:
4365-                output_shape[self.axis] = size_on_ax * self.repeats
4366-        else:
4367-            output_shape[self.axis] = int(np.sum(self.repeats))
4368-        return KerasTensor(output_shape, dtype=x.dtype)
4369-
4370-
4371-@keras_export(["keras.ops.repeat", "keras.ops.numpy.repeat"])
4372-def repeat(x, repeats, axis=None):
4373-    """Repeat each element of a tensor after themselves.
4374-
4375-    Args:
4376-        x: Input tensor.
4377-        repeats: The number of repetitions for each element.
4378-        axis: The axis along which to repeat values. By default, use
4379-            the flattened input array, and return a flat output array.
4380-
4381-    Returns:
4382-        Output tensor.
4383-    """
4384-    if any_symbolic_tensors((x,)):
4385-        return Repeat(repeats, axis=axis).symbolic_call(x)
4386-    return backend.numpy.repeat(x, repeats, axis=axis)
4387-
4388-
4389-class Reshape(Operation):
4390-    def __init__(self, newshape):
4391-        super().__init__()
4392-        self.newshape = newshape
4393-
4394-    def call(self, x):
4395-        return backend.numpy.reshape(x, self.newshape)
4396-
4397-    def compute_output_spec(self, x):
4398-        output_shape = operation_utils.compute_reshape_output_shape(
4399-            x.shape, self.newshape, "newshape"
4400-        )
4401-        sparse = getattr(x, "sparse", False)
4402-        return KerasTensor(output_shape, dtype=x.dtype, sparse=sparse)
4403-
4404-
4405-@keras_export(["keras.ops.reshape", "keras.ops.numpy.reshape"])
4406-def reshape(x, newshape):
4407-    """Gives a new shape to a tensor without changing its data.
4408-
4409-    Args:
4410-        x: Input tensor.
4411-        newshape: The new shape should be compatible with the original shape.
4412-            One shape dimension can be -1 in which case the value is
1363:    def test_repeat(self):
1365:        self.assertEqual(knp.repeat(x, 2).shape, (None,))
1366:        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (None, 9))
1367:        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))
1368:        self.assertEqual(knp.repeat(x, 2, axis=0).shape, (None, 3))
1875:    def test_repeat(self):
1877:        self.assertEqual(knp.repeat(x, 2).shape, (12,))
1878:        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (2, 9))
1879:        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))
3902:    def test_repeat(self):
3904:        self.assertAllClose(knp.repeat(x, 2), np.repeat(x, 2))
3905:        self.assertAllClose(knp.repeat(x, 3, axis=1), np.repeat(x, 3, axis=1))
3907:            knp.repeat(x, np.array([1, 2]), axis=-1),
3908:            np.repeat(x, np.array([1, 2]), axis=-1),
3910:        self.assertAllClose(knp.Repeat(2)(x), np.repeat(x, 2))
3911:        self.assertAllClose(knp.Repeat(3, axis=1)(x), np.repeat(x, 3, axis=1))
3914:            np.repeat(x, np.array([1, 2]), axis=0),
4115:        # If repeats.ndim > x.ndim
4119:        # If repeats.ndim < x.ndim
7323:    def test_repeat(self, dtype):
7328:        expected_dtype = standardize_dtype(jnp.repeat(x_jax, 2).dtype)
7331:            standardize_dtype(knp.repeat(x, 2).dtype),
1769:def repeat(x, repeats, axis=None):
1770-    x = convert_to_tensor(x)
1771-    # TODO: tf.repeat doesn't support uint16
1772-    if standardize_dtype(x.dtype) == "uint16":
1773-        x = tf.cast(x, "uint32")
1774-        return tf.cast(tf.repeat(x, repeats, axis=axis), "uint16")
1775-    return tf.repeat(x, repeats, axis=axis)
1776-
1777-
1778-def reshape(x, newshape):
1779-    x = convert_to_tensor(x)
1780-    if isinstance(x, tf.SparseTensor):
1781-        from keras.src.ops.operation_utils import compute_reshape_output_shape
1782-
1783-        output_shape = compute_reshape_output_shape(
1784-            x.shape, newshape, "newshape"
1785-        )
1786-        output = tf.sparse.reshape(x, newshape)
1787-        output.set_shape(output_shape)
1788-        return output
1789-    return tf.reshape(x, newshape)
1790-
1791-
1792-def roll(x, shift, axis=None):
1793-    x = convert_to_tensor(x)
1794-    if axis is not None:
1795-        return tf.roll(x, shift=shift, axis=axis)
1796-
1797-    # If axis is None, the roll happens as a 1-d tensor.
1798-    original_shape = tf.shape(x)
1799-    x = tf.roll(tf.reshape(x, [-1]), shift, 0)
1800-    return tf.reshape(x, original_shape)
1801-
1167:def repeat(x, repeats, axis=None):
1168-    x = convert_to_tensor(x)
1169-
1170-    if get_device() == "meta":
1171-        x = KerasTensor(x.shape, standardize_dtype(x.dtype))
1172-        outputs = repeat(x, repeats, axis=axis)
1173-
1174-        return torch.empty(
1175-            size=outputs.shape,
1176-            dtype=to_torch_dtype(outputs.dtype),
1177-            device=get_device(),
1178-        )
1179-
1180-    repeats = convert_to_tensor(repeats, dtype=int)
1181-
1182-    return torch.repeat_interleave(x, repeats, dim=axis)
1183-
1184-
1185-def reshape(x, newshape):
1186-    if not isinstance(newshape, (list, tuple)):
1187-        newshape = (newshape,)
1188-    x = convert_to_tensor(x)
1189-    return torch.reshape(x, newshape)
1190-
1191-
1192-def roll(x, shift, axis=None):
1193-    x = convert_to_tensor(x)
1194-    return torch.roll(x, shift, dims=axis)
1195-
1196-
1197-def sign(x):
1198-    x = convert_to_tensor(x)
1199-    return torch.sign(x)
854:def repeat(x, repeats, axis=None):
855-    x = convert_to_tensor(x)
856-    return jnp.repeat(x, repeats, axis=axis)
857-
858-
859-def reshape(x, newshape):
860-    if isinstance(x, jax_sparse.BCOO):
861-        from keras.src.ops import operation_utils
862-
863-        # Resolve the -1 in `new_shape` if applicable and possible
864-        output_shape = operation_utils.compute_reshape_output_shape(
865-            x.shape, newshape, "new_shape"
866-        )
867-        if None not in output_shape:
868-            newshape = output_shape
869-        return jax_sparse.bcoo_reshape(x, new_sizes=newshape)
870-    return jnp.reshape(x, newshape)
871-
872-
873-def roll(x, shift, axis=None):
874-    return jnp.roll(x, shift, axis=axis)
875-
876-
877-@sparse.elementwise_unary(linear=False)
878-def sign(x):
879-    x = convert_to_tensor(x)
880-    return jnp.sign(x)
881-
882-
883-@sparse.elementwise_unary(linear=False)
884-def sin(x):
885-    x = convert_to_tensor(x)
886-    if standardize_dtype(x.dtype) == "int64":
778:def repeat(x, repeats, axis=None):
779-    return np.repeat(x, repeats, axis=axis)
780-
781-
782-def reshape(x, newshape):
783-    return np.reshape(x, newshape)
784-
785-
786-def roll(x, shift, axis=None):
787-    return np.roll(x, shift, axis=axis)
788-
789-
790-def sign(x):
791-    return np.sign(x)
792-
793-
794-def sin(x):
795-    x = convert_to_tensor(x)
796-    if standardize_dtype(x.dtype) == "int64":
797-        dtype = config.floatx()
798-    else:
799-        dtype = dtypes.result_type(x.dtype, float)
800-    x = x.astype(dtype)
801-    return np.sin(x)
802-
803-
804-def sinh(x):
805-    x = convert_to_tensor(x)
806-    if standardize_dtype(x.dtype) == "int64":
807-        dtype = config.floatx()
808-    else:
809-        dtype = dtypes.result_type(x.dtype, float)
810-    x = x.astype(dtype)
cat: /root/.keras/keras.json: No such file or directory
2026-12-23 12:03:19.920060: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:03:20.960623: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.4s
416-        self.axis = axis
417-
418-    def call(self, x1, x2):
419-        return backend.numpy.append(x1, x2, axis=self.axis)
420-
421-    def compute_output_spec(self, x1, x2):
422-        x1_shape = x1.shape
423-        x2_shape = x2.shape
424-        dtype = dtypes.result_type(
425-            getattr(x1, "dtype", type(x1)),
426-            getattr(x2, "dtype", type(x2)),
427-        )
428:        if self.axis is None:
429-            if None in x1_shape or None in x2_shape:
430-                output_shape = [None]
431-            else:
432-                output_shape = [int(np.prod(x1_shape) + np.prod(x2_shape))]
433-            return KerasTensor(output_shape, dtype=dtype)
434-
435-        if not shape_equal(x1_shape, x2_shape, [self.axis]):
436-            raise ValueError(
437-                "`append` requires inputs to have the same shape except the "
438-                f"`axis={self.axis}`, but received shape {x1_shape} and "
439-                f"{x2_shape}."
440-            )
--
821-class Argmax(Operation):
822-    def __init__(self, axis=None, keepdims=False):
823-        super().__init__()
824-        self.axis = axis
825-        self.keepdims = keepdims
826-
827-    def call(self, x):
828-        return backend.numpy.argmax(x, axis=self.axis, keepdims=self.keepdims)
829-
830-    def compute_output_spec(self, x):
831-        if self.keepdims:
832-            return KerasTensor(x.shape, dtype="int32")
833:        if self.axis is None:
834-            return KerasTensor([], dtype="int32")
835-        return KerasTensor(
836-            reduce_shape(x.shape, axis=[self.axis]), dtype="int32"
837-        )
838-
839-
840-@keras_export(["keras.ops.argmax", "keras.ops.numpy.argmax"])
841-def argmax(x, axis=None, keepdims=False):
842-    """Returns the indices of the maximum values along an axis.
843-
844-    Args:
845-        x: Input tensor.
--
872-class Argmin(Operation):
873-    def __init__(self, axis=None, keepdims=False):
874-        super().__init__()
875-        self.axis = axis
876-        self.keepdims = keepdims
877-
878-    def call(self, x):
879-        return backend.numpy.argmin(x, axis=self.axis, keepdims=self.keepdims)
880-
881-    def compute_output_spec(self, x):
882-        if self.keepdims:
883-            return KerasTensor(x.shape, dtype="int32")
884:        if self.axis is None:
885-            return KerasTensor([], dtype="int32")
886-        return KerasTensor(
887-            reduce_shape(x.shape, axis=[self.axis]), dtype="int32"
888-        )
889-
890-
891-@keras_export(["keras.ops.argmin", "keras.ops.numpy.argmin"])
892-def argmin(x, axis=None, keepdims=False):
893-    """Returns the indices of the minium values along an axis.
894-
895-    Args:
896-        x: Input tensor.
--
920-    return backend.numpy.argmin(x, axis=axis, keepdims=keepdims)
921-
922-
923-class Argsort(Operation):
924-    def __init__(self, axis=-1):
925-        super().__init__()
926-        self.axis = axis
927-
928-    def call(self, x):
929-        return backend.numpy.argsort(x, axis=self.axis)
930-
931-    def compute_output_spec(self, x):
932:        if self.axis is None:
933-            return KerasTensor([int(np.prod(x.shape))], dtype="int32")
934-        return KerasTensor(x.shape, dtype="int32")
935-
936-
937-@keras_export(["keras.ops.argsort", "keras.ops.numpy.argsort"])
938-def argsort(x, axis=-1):
939-    """Returns the indices that would sort a tensor.
940-
941-    Args:
942-        x: Input tensor.
943-        axis: Axis along which to sort. Defaults to`-1` (the last axis). If
944-            `None`, the flattened tensor is used.
--
1014-        return backend.numpy.average(x, weights=weights, axis=self.axis)
1015-
1016-    def compute_output_spec(self, x, weights=None):
1017-        dtypes_to_resolve = [getattr(x, "dtype", type(x)), float]
1018-        if weights is not None:
1019-            shape_match = shape_equal(x.shape, weights.shape, allow_none=True)
1020-            if self.axis is not None:
1021-                shape_match_on_axis = shape_equal(
1022-                    [x.shape[self.axis]], weights.shape, allow_none=True
1023-                )
1024-            dtypes_to_resolve.append(getattr(weights, "dtype", type(weights)))
1025-        dtype = dtypes.result_type(*dtypes_to_resolve)
1026:        if self.axis is None:
1027-            if weights is None or shape_match:
1028-                return KerasTensor([], dtype=dtype)
1029-            else:
1030-                raise ValueError(
1031-                    "`weights` must have the same shape as `x` when "
1032-                    f"`axis=None`, but received `weights.shape={weights.shape}`"
1033-                    f" and `x.shape={x.shape}`."
1034-                )
1035-
1036-        if weights is None or shape_match_on_axis or shape_match:
1037-            return KerasTensor(
1038-                reduce_shape(x.shape, axis=[self.axis]), dtype=dtype
--
1621-
1622-
1623-class Cumprod(Operation):
1624-    def __init__(self, axis=None, dtype=None):
1625-        super().__init__()
1626-        self.axis = axis
1627-        self.dtype = dtype
1628-
1629-    def call(self, x):
1630-        return backend.numpy.cumprod(x, axis=self.axis, dtype=self.dtype)
1631-
1632-    def compute_output_spec(self, x):
1633:        if self.axis is None:
1634-            if None in x.shape:
1635-                output_shape = (None,)
1636-            else:
1637-                output_shape = (int(np.prod(x.shape)),)
1638-        else:
1639-            output_shape = x.shape
1640-        output_dtype = backend.standardize_dtype(self.dtype or x.dtype)
1641-        if output_dtype == "bool":
1642-            output_dtype = "int32"
1643-        return KerasTensor(output_shape, output_dtype)
1644-
1645-
--
1660-
1661-
1662-class Cumsum(Operation):
1663-    def __init__(self, axis=None, dtype=None):
1664-        super().__init__()
1665-        self.axis = axis
1666-        self.dtype = dtype
1667-
1668-    def call(self, x):
1669-        return backend.numpy.cumsum(x, axis=self.axis, dtype=self.dtype)
1670-
1671-    def compute_output_spec(self, x):
1672:        if self.axis is None:
1673-            if None in x.shape:
1674-                output_shape = (None,)
1675-            else:
1676-                output_shape = (int(np.prod(x.shape)),)
1677-        else:
1678-            output_shape = x.shape
1679-        output_dtype = backend.standardize_dtype(self.dtype or x.dtype)
1680-        if output_dtype == "bool":
1681-            output_dtype = "int32"
1682-        return KerasTensor(output_shape, output_dtype)
1683-
1684-
--
4336-
4337-class Repeat(Operation):
4338-    def __init__(self, repeats, axis=None):
4339-        super().__init__()
4340-        self.axis = axis
4341-        self.repeats = repeats
4342-
4343-    def call(self, x):
4344-        return backend.numpy.repeat(x, self.repeats, axis=self.axis)
4345-
4346-    def compute_output_spec(self, x):
4347-        x_shape = list(x.shape)
4348:        if self.axis is None:
4349-            if None in x_shape:
4350-                return KerasTensor([None], dtype=x.dtype)
4351-
4352-            x_flatten_size = int(np.prod(x_shape))
4353-            if isinstance(self.repeats, int):
4354-                output_shape = [x_flatten_size * self.repeats]
4355-            else:
4356-                output_shape = [int(np.sum(self.repeats))]
4357-            return KerasTensor(output_shape, dtype=x.dtype)
4358-
4359-        size_on_ax = x_shape[self.axis]
4360-        output_shape = x_shape
--
4819-        super().__init__()
4820-        self.axis = axis
4821-
4822-    def call(self, x, indices):
4823-        return backend.numpy.take(x, indices, axis=self.axis)
4824-
4825-    def compute_output_spec(self, x, indices):
4826-        x_shape = list(x.shape)
4827-        if isinstance(indices, KerasTensor):
4828-            indices_shape = list(indices.shape)
4829-        else:
4830-            indices_shape = list(getattr(np.array(indices), "shape", []))
4831:        if self.axis is None:
4832-            return KerasTensor(indices_shape, dtype=x.dtype)
4833-
4834-        # make sure axis is non-negative
4835-        axis = len(x_shape) + self.axis if self.axis < 0 else self.axis
4836-        output_shape = x_shape[:axis] + indices_shape + x_shape[axis + 1 :]
4837-        return KerasTensor(output_shape, dtype=x.dtype)
4838-
4839-
4840-@keras_export(["keras.ops.take", "keras.ops.numpy.take"])
4841-def take(x, indices, axis=None):
4842-    """Take elements from a tensor along an axis.
4843-
1937d487b Generate API (#19530)

~~~

**Solver note**

~~~
The bug is in `Repeat.compute_output_spec`, which sums non-int `repeats` even when there is one element. I'm confirming the eager behaviour for each form and writing tests first.


~~~

#### 3. bash

~~~
{
 "command": "cd /testbed; sed -n 1360,1370p keras/src/ops/numpy_test.py; sed -n 1873,1881p keras/src/ops/numpy_test.py; sed -n 3900,3918p keras/src/ops/numpy_test.py\ncat > /tmp/e.py <<'E'\nimport numpy as np, keras\nfrom keras import ops\nx=ops.ones((2,3)); a=ops.ones((64,10,1,1))\nprint(keras.backend.backend(), ops.repeat(a,[784]).shape, ops.repeat(a,[784],axis=0).shape)\nfor r in (2,[2],(2,),np.array([2]),np.array(2),np.int64(2),[0],[1,2]):\n  for ax in (None,0,1,-1):\n    try: e=tuple(ops.repeat(x,r,axis=ax).shape)\n    except Exception as ex: e=type(ex).__name__\n    print(repr(r),ax,e,ops.repeat(keras.KerasTensor((2,3)),r,axis=ax).shape)\nE\nfor b in tensorflow jax torch numpy; do KERAS_BACKEND=$b PYTHONPATH=/testbed python /tmp/e.py 2>&1 | grep -v \"tensorflow/\\|xla\\|^To enable\"; done",
 "timeout_s": 300
}
~~~

**Result 3**

~~~
exit code 0, 10.0s
        x = KerasTensor((None, 3))
        self.assertEqual(knp.reciprocal(x).shape, (None, 3))

    def test_repeat(self):
        x = KerasTensor((None, 3))
        self.assertEqual(knp.repeat(x, 2).shape, (None,))
        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (None, 9))
        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))
        self.assertEqual(knp.repeat(x, 2, axis=0).shape, (None, 3))

    def test_reshape(self):
        self.assertEqual(knp.reciprocal(x).shape, (2, 3))

    def test_repeat(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.repeat(x, 2).shape, (12,))
        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (2, 9))
        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))

    def test_reshape(self):
        self.assertAllClose(knp.Reciprocal()(x), np.reciprocal(x))

    def test_repeat(self):
        x = np.array([[1, 2], [3, 4]])
        self.assertAllClose(knp.repeat(x, 2), np.repeat(x, 2))
        self.assertAllClose(knp.repeat(x, 3, axis=1), np.repeat(x, 3, axis=1))
        self.assertAllClose(
            knp.repeat(x, np.array([1, 2]), axis=-1),
            np.repeat(x, np.array([1, 2]), axis=-1),
        )
        self.assertAllClose(knp.Repeat(2)(x), np.repeat(x, 2))
        self.assertAllClose(knp.Repeat(3, axis=1)(x), np.repeat(x, 3, axis=1))
        self.assertAllClose(
            knp.Repeat(np.array([1, 2]), axis=0)(x),
            np.repeat(x, np.array([1, 2]), axis=0),
        )

    def test_reshape(self):
        x = np.array([[1, 2, 3], [3, 2, 1]])
tensorflow (501760,) (50176, 10, 1, 1)
2 None (12,) (12,)
2 0 (4, 3) (4, 3)
2 1 (2, 6) (2, 6)
2 -1 (2, 6) (2, 6)
[2] None (12,) (2,)
[2] 0 (4, 3) (2, 3)
[2] 1 (2, 6) (2, 2)
[2] -1 (2, 6) (2, 2)
(2,) None (12,) (2,)
(2,) 0 (4, 3) (2, 3)
(2,) 1 (2, 6) (2, 2)
(2,) -1 (2, 6) (2, 2)
array([2]) None (12,) (2,)
array([2]) 0 (4, 3) (2, 3)
array([2]) 1 (2, 6) (2, 2)
array([2]) -1 (2, 6) (2, 2)
array(2) None (12,) (2,)
array(2) 0 (4, 3) (2, 3)
array(2) 1 (2, 6) (2, 2)
array(2) -1 (2, 6) (2, 2)
np.int64(2) None (12,) (2,)
np.int64(2) 0 (4, 3) (2, 3)
np.int64(2) 1 (2, 6) (2, 2)
np.int64(2) -1 (2, 6) (2, 2)
[0] None (0,) (0,)
[0] 0 (0, 3) (0, 3)
[0] 1 (2, 0) (2, 0)
[0] -1 (2, 0) (2, 0)
[1, 2] None ValueError (3,)
[1, 2] 0 (3, 3) (3, 3)
[1, 2] 1 ValueError (2, 3)
[1, 2] -1 ValueError (2, 3)
Traceback (most recent call last):
  File "/tmp/e.py", line 4, in <module>
    print(keras.backend.backend(), ops.repeat(a,[784]).shape, ops.repeat(a,[784],axis=0).shape)
  File "/testbed/keras/src/ops/numpy.py", line 4386, in repeat
    return backend.numpy.repeat(x, repeats, axis=axis)
  File "/testbed/keras/src/backend/jax/numpy.py", line 856, in repeat
    return jnp.repeat(x, repeats, axis=axis)
  File "/usr/local/lib/python3.9/site-packages/jax/_src/numpy/lax_numpy.py", line 3887, in repeat
    core.is_dim(repeats) or util.check_arraylike("repeat", repeats)
  File "/usr/local/lib/python3.9/site-packages/jax/_src/numpy/util.py", line 335, in check_arraylike
    raise TypeError(msg.format(fun_name, type(arg), pos))
TypeError: repeat requires ndarray or scalar arguments, got <class 'list'> at position 0.
Traceback (most recent call last):
  File "/tmp/e.py", line 1, in <module>
    import numpy as np, keras
  File "/testbed/keras/__init__.py", line 10, in <module>
    from keras.api import *  # noqa: F403
  File "/testbed/keras/api/__init__.py", line 7, in <module>
    from keras.api import _tf_keras
  File "/testbed/keras/api/_tf_keras/__init__.py", line 1, in <module>
    from keras.api._tf_keras import keras
  File "/testbed/keras/api/_tf_keras/keras/__init__.py", line 7, in <module>
    from keras.api import activations
  File "/testbed/keras/api/activations/__init__.py", line 7, in <module>
    from keras.src.activations import deserialize
  File "/testbed/keras/src/__init__.py", line 1, in <module>
    from keras.src import activations
  File "/testbed/keras/src/activations/__init__.py", line 3, in <module>
    from keras.src.activations.activations import elu
  File "/testbed/keras/src/activations/activations.py", line 1, in <module>
    from keras.src import backend
  File "/testbed/keras/src/backend/__init__.py", line 7, in <module>
    import torch
ModuleNotFoundError: No module named 'torch'
numpy (501760,) (50176, 10, 1, 1)
2 None (12,) (12,)
2 0 (4, 3) (4, 3)
2 1 (2, 6) (2, 6)
2 -1 (2, 6) (2, 6)
[2] None (12,) (2,)
[2] 0 (4, 3) (2, 3)
[2] 1 (2, 6) (2, 2)
[2] -1 (2, 6) (2, 2)
(2,) None (12,) (2,)
(2,) 0 (4, 3) (2, 3)
(2,) 1 (2, 6) (2, 2)
(2,) -1 (2, 6) (2, 2)
array([2]) None (12,) (2,)
array([2]) 0 (4, 3) (2, 3)
array([2]) 1 (2, 6) (2, 2)
array([2]) -1 (2, 6) (2, 2)
array(2) None (12,) (2,)
array(2) 0 (4, 3) (2, 3)
array(2) 1 (2, 6) (2, 2)
array(2) -1 (2, 6) (2, 2)
np.int64(2) None (12,) (2,)
np.int64(2) 0 (4, 3) (2, 3)
np.int64(2) 1 (2, 6) (2, 2)
np.int64(2) -1 (2, 6) (2, 2)
[0] None (0,) (0,)
[0] 0 (0, 3) (0, 3)
[0] 1 (2, 0) (2, 0)
[0] -1 (2, 0) (2, 0)
[1, 2] None ValueError (3,)
[1, 2] 0 (3, 3) (3, 3)
[1, 2] 1 ValueError (2, 3)
[1, 2] -1 ValueError (2, 3)

~~~

**Solver note**

~~~
Eager mode confirms the bug: a size-1 `repeats` broadcasts along the axis even when `axis` is given, so the issue's `(784, 10, 1, 1)` is wrong too, since eager gives `(50176, 10, 1, 1)`. I'm writing tests next.


~~~

#### 4. edit

~~~
{
 "path": "keras/src/ops/numpy_test.py",
 "old": "        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))\n        self.assertEqual(knp.repeat(x, 2, axis=0).shape, (None, 3))\n",
 "new": "        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))\n        self.assertEqual(knp.repeat(x, 2, axis=0).shape, (None, 3))\n        # `repeats` of size 1 is broadcasted\n        for repeats in ([2], (2,), np.array([2]), np.array(2), np.int64(2)):\n            self.assertEqual(knp.repeat(x, repeats).shape, (None,))\n            self.assertEqual(knp.repeat(x, repeats, axis=0).shape, (None, 3))\n            self.assertEqual(knp.repeat(x, repeats, axis=1).shape, (None, 6))\n"
}
~~~

**Result 4**

~~~
Edited keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "keras/src/ops/numpy_test.py",
 "old": "        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (2, 9))\n        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))\n",
 "new": "        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (2, 9))\n        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))\n        self.assertEqual(knp.repeat(x, np.array([1, 2]), axis=0).shape, (3, 3))\n        self.assertEqual(knp.repeat(x, [1, 2, 3, 4, 5, 6]).shape, (21,))\n        # `repeats` of size 1 is broadcasted\n        for repeats in ([2], (2,), np.array([2]), np.array(2), np.int64(2)):\n            self.assertEqual(knp.repeat(x, repeats).shape, (12,))\n            self.assertEqual(knp.repeat(x, repeats, axis=0).shape, (4, 3))\n            self.assertEqual(knp.repeat(x, repeats, axis=1).shape, (2, 6))\n            self.assertEqual(knp.repeat(x, repeats, axis=-1).shape, (2, 6))\n        self.assertEqual(knp.repeat(x, [0]).shape, (0,))\n\n        x = KerasTensor((64, 10))[:, :, None, None]\n        self.assertEqual(knp.repeat(x, repeats=[28 * 28]).shape, (501760,))\n        self.assertEqual(\n            knp.repeat(x, repeats=[28 * 28], axis=0).shape, (50176, 10, 1, 1)\n        )\n"
}
~~~

**Result 5**

~~~
Edited keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "keras/src/ops/numpy_test.py",
 "old": "        self.assertAllClose(knp.repeat(x, 3, axis=1), np.repeat(x, 3, axis=1))\n        self.assertAllClose(\n            knp.repeat(x, np.array([1, 2]), axis=-1),",
 "new": "        self.assertAllClose(knp.repeat(x, 3, axis=1), np.repeat(x, 3, axis=1))\n        self.assertAllClose(knp.repeat(x, np.array([3])), np.repeat(x, [3]))\n        self.assertAllClose(\n            knp.repeat(x, np.array([3]), axis=1), np.repeat(x, [3], axis=1)\n        )\n        self.assertAllClose(\n            knp.repeat(x, np.array([1, 2]), axis=-1),"
}
~~~

**Result 6**

~~~
Edited keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/ops/numpy_test.py -k \"test_repeat\" 2>&1 | tail -30",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 9.7s
keras/src/ops/numpy_test.py:1372: AssertionError
_________________ NumpyOneInputOpsStaticShapeTest.test_repeat __________________

self = <keras.src.ops.numpy_test.NumpyOneInputOpsStaticShapeTest testMethod=test_repeat>

    def test_repeat(self):
        x = KerasTensor((2, 3))
        self.assertEqual(knp.repeat(x, 2).shape, (12,))
        self.assertEqual(knp.repeat(x, 3, axis=1).shape, (2, 9))
        self.assertEqual(knp.repeat(x, [1, 2], axis=0).shape, (3, 3))
        self.assertEqual(knp.repeat(x, np.array([1, 2]), axis=0).shape, (3, 3))
        self.assertEqual(knp.repeat(x, [1, 2, 3, 4, 5, 6]).shape, (21,))
        # `repeats` of size 1 is broadcasted
        for repeats in ([2], (2,), np.array([2]), np.array(2), np.int64(2)):
>           self.assertEqual(knp.repeat(x, repeats).shape, (12,))
E           AssertionError: Tuples differ: (2,) != (12,)
E
E           First differing element 0:
E           2
E           12
E
E           - (2,)
E           + (12,)
E           ?  +

keras/src/ops/numpy_test.py:1889: AssertionError
=========================== short test summary info ============================
FAILED keras/src/ops/numpy_test.py::NumpyOneInputOpsDynamicShapeTest::test_repeat
FAILED keras/src/ops/numpy_test.py::NumpyOneInputOpsStaticShapeTest::test_repeat
================ 2 failed, 14 passed, 5479 deselected in 3.79s =================

~~~

**Assistant**

~~~
They fail for the issue's reason. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "keras/src/ops/numpy.py",
 "old": "        x_shape = list(x.shape)\n        if self.axis is None:\n            if None in x_shape:\n                return KerasTensor([None], dtype=x.dtype)\n\n            x_flatten_size = int(np.prod(x_shape))\n            if isinstance(self.repeats, int):\n                output_shape = [x_flatten_size * self.repeats]\n            else:\n                output_shape = [int(np.sum(self.repeats))]\n            return KerasTensor(output_shape, dtype=x.dtype)\n\n        size_on_ax = x_shape[self.axis]\n        output_shape = x_shape\n        if isinstance(self.repeats, int):\n            if size_on_ax is None:\n                output_shape[self.axis] = None\n            else:\n                output_shape[self.axis] = size_on_ax * self.repeats\n        else:\n            output_shape[self.axis] = int(np.sum(self.repeats))\n        return KerasTensor(output_shape, dtype=x.dtype)",
 "new": "        output_shape = list(x.shape)\n        axis = self.axis\n        if axis is None:\n            # `x` is flattened first.\n            if None in output_shape:\n                return KerasTensor([None], dtype=x.dtype)\n            output_shape = [int(np.prod(output_shape))]\n            axis = 0\n\n        total_repeats = int(np.sum(self.repeats))\n        if np.size(self.repeats) != 1:\n            # One number of repetitions per element.\n            output_shape[axis] = total_repeats\n        elif output_shape[axis] is not None:\n            # A single number of repetitions (a scalar or a sequence of size 1)\n            # is broadcasted to all the elements.\n            output_shape[axis] *= total_repeats\n        return KerasTensor(output_shape, dtype=x.dtype)"
}
~~~

**Result 8**

~~~
Edited keras/src/ops/numpy.py (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax numpy; do KERAS_BACKEND=$b python -m pytest -q keras/src/ops/numpy_test.py 2>&1 | tail -5; done; KERAS_BACKEND=tensorflow PYTHONPATH=/testbed python /tmp/e.py 2>&1 | grep -v \"tensorflow/\\|xla\\|^To enable\"; awk 'length>80' keras/src/ops/numpy.py; git diff --stat",
 "timeout_s": 1500
}
~~~

**Result 9**

~~~
exit code 0, 388.7s
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint16 PASSED    [ 99%]
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint32 PASSED    [ 99%]
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint8 PASSED     [100%]

================= 5485 passed, 10 skipped in 135.39s (0:02:15) =================
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint16 PASSED    [ 99%]
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint32 PASSED    [ 99%]
keras/src/ops/numpy_test.py::NumpyDtypeTest::test_zeros_uint8 PASSED     [100%]

================= 5409 passed, 86 skipped in 146.04s (0:02:26) =================
=========================== short test summary info ============================
FAILED keras/src/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint16 - Overfl...
FAILED keras/src/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint32 - Overfl...
FAILED keras/src/ops/numpy_test.py::NumpyDtypeTest::test_clip_uint8 - Overflo...
============ 3 failed, 4803 passed, 689 skipped in 73.47s (0:01:13) ============
tensorflow (501760,) (50176, 10, 1, 1)
2 None (12,) (12,)
2 0 (4, 3) (4, 3)
2 1 (2, 6) (2, 6)
2 -1 (2, 6) (2, 6)
[2] None (12,) (12,)
[2] 0 (4, 3) (4, 3)
[2] 1 (2, 6) (2, 6)
[2] -1 (2, 6) (2, 6)
(2,) None (12,) (12,)
(2,) 0 (4, 3) (4, 3)
(2,) 1 (2, 6) (2, 6)
(2,) -1 (2, 6) (2, 6)
array([2]) None (12,) (12,)
array([2]) 0 (4, 3) (4, 3)
array([2]) 1 (2, 6) (2, 6)
array([2]) -1 (2, 6) (2, 6)
array(2) None (12,) (12,)
array(2) 0 (4, 3) (4, 3)
array(2) 1 (2, 6) (2, 6)
array(2) -1 (2, 6) (2, 6)
np.int64(2) None (12,) (12,)
np.int64(2) 0 (4, 3) (4, 3)
np.int64(2) 1 (2, 6) (2, 6)
np.int64(2) -1 (2, 6) (2, 6)
[0] None (0,) (0,)
[0] 0 (0, 3) (0, 3)
[0] 1 (2, 0) (2, 0)
[0] -1 (2, 0) (2, 0)
[1, 2] None ValueError (3,)
[1, 2] 0 (3, 3) (3, 3)
[1, 2] 1 ValueError (2, 3)
[1, 2] -1 ValueError (2, 3)
 keras/src/ops/numpy.py      | 36 ++++++++++++++++--------------------
 keras/src/ops/numpy_test.py | 24 ++++++++++++++++++++++++
 2 files changed, 40 insertions(+), 20 deletions(-)

~~~

**Assistant**

~~~
`keras.ops.repeat` now gives the right shape for a `KerasTensor` when `repeats` has a single element: the issue's example returns `(501760,)`.

**Cause:** `Repeat.compute_output_spec` in `keras/src/ops/numpy.py` only multiplied the size when `repeats` was a Python `int`. Anything else was summed, so `[784]` gave 784, although eager execution repeats every element 784 times.

**Fix:** any `repeats` with one element (`2`, `[2]`, `(2,)`, `np.array([2])`, `np.int64(2)`) now multiplies the size, with or without `axis`. Longer `repeats` are still summed, and unknown dimensions stay `None`.

**The issue's `axis=0` example also changes.** The issue lists `(784, 10, 1, 1)` as correct, but that was the same bug. Running it on real tensors gives `(50176, 10, 1, 1)` (64 × 784), and the symbolic version now matches.

**Tests:** I added tests for these cases to `numpy_test.py`; the symbolic-shape ones failed before the fix. The full file passes on TensorFlow and JAX. On NumPy, three `test_clip_uint*` tests fail with overflow errors; they exercise `clip`, which this change doesn't touch, though I didn't run them on the original code. PyTorch isn't installed here, so that backend is untested.

I left two existing behaviours alone:
- **JAX with lists:** on JAX, `repeat` on real tensors rejects a Python list such as `[784]` with a `TypeError`, so pass an int or an array there.
- **Mismatched lengths:** if `repeats` has several elements but doesn't match the axis size, the symbolic version still returns a shape, whereas TensorFlow and NumPy raise an error on real tensors.
~~~

Session completed.
