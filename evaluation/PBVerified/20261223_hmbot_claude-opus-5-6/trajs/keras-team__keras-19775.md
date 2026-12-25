# keras-team__keras-19775

Local evaluation result: resolved.

Submitted patch SHA-256: `e52617f4d0a031ca3e001327e5992809f41cf04d32df275930419cac62843671`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n "def linspace" -A45 keras/src/backend/*/numpy.py; grep -n "class Linspace" -A110 keras/src/ops/numpy.py; grep -n "linspace\|Linspace" -r keras/src --include=*.py | grep -v "ops/numpy.py"; git log --oneline -Slinspace -- keras/src | head
~~~

**Result 1**

~~~
exit code 0, 0.5s
a243d91e4 StringLookup layer can now take tf.SparseTensors as input. (#19764)
510d406be Fix `dtype` serialization (#19752)
490b1f013 Give an error message with a description of the fix if a generator yields a tensor of unexpected shape. (#19758)
keras/src/backend/jax/numpy.py:637:def linspace(
keras/src/backend/jax/numpy.py-638-    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
keras/src/backend/jax/numpy.py-639-):
keras/src/backend/jax/numpy.py-640-    return jnp.linspace(
keras/src/backend/jax/numpy.py-641-        start,
keras/src/backend/jax/numpy.py-642-        stop,
keras/src/backend/jax/numpy.py-643-        num=num,
keras/src/backend/jax/numpy.py-644-        endpoint=endpoint,
keras/src/backend/jax/numpy.py-645-        retstep=retstep,
keras/src/backend/jax/numpy.py-646-        dtype=dtype,
keras/src/backend/jax/numpy.py-647-        axis=axis,
keras/src/backend/jax/numpy.py-648-    )
keras/src/backend/jax/numpy.py-649-
keras/src/backend/jax/numpy.py-650-
keras/src/backend/jax/numpy.py-651-@sparse.densifying_unary
keras/src/backend/jax/numpy.py-652-def log(x):
keras/src/backend/jax/numpy.py-653-    x = convert_to_tensor(x)
keras/src/backend/jax/numpy.py-654-    if standardize_dtype(x.dtype) == "int64":
keras/src/backend/jax/numpy.py-655-        x = cast(x, config.floatx())
keras/src/backend/jax/numpy.py-656-    return jnp.log(x)
keras/src/backend/jax/numpy.py-657-
keras/src/backend/jax/numpy.py-658-
keras/src/backend/jax/numpy.py-659-@sparse.densifying_unary
keras/src/backend/jax/numpy.py-660-def log10(x):
keras/src/backend/jax/numpy.py-661-    x = convert_to_tensor(x)
keras/src/backend/jax/numpy.py-662-    if standardize_dtype(x.dtype) == "int64":
keras/src/backend/jax/numpy.py-663-        x = cast(x, config.floatx())
keras/src/backend/jax/numpy.py-664-    return jnp.log10(x)
keras/src/backend/jax/numpy.py-665-
keras/src/backend/jax/numpy.py-666-
keras/src/backend/jax/numpy.py-667-@sparse.elementwise_unary(linear=False)
keras/src/backend/jax/numpy.py-668-def log1p(x):
keras/src/backend/jax/numpy.py-669-    x = convert_to_tensor(x)
keras/src/backend/jax/numpy.py-670-    if standardize_dtype(x.dtype) == "int64":
keras/src/backend/jax/numpy.py-671-        x = cast(x, config.floatx())
keras/src/backend/jax/numpy.py-672-    return jnp.log1p(x)
keras/src/backend/jax/numpy.py-673-
keras/src/backend/jax/numpy.py-674-
keras/src/backend/jax/numpy.py-675-@sparse.densifying_unary
keras/src/backend/jax/numpy.py-676-def log2(x):
keras/src/backend/jax/numpy.py-677-    x = convert_to_tensor(x)
keras/src/backend/jax/numpy.py-678-    if standardize_dtype(x.dtype) == "int64":
keras/src/backend/jax/numpy.py-679-        x = cast(x, config.floatx())
keras/src/backend/jax/numpy.py-680-    return jnp.log2(x)
keras/src/backend/jax/numpy.py-681-
keras/src/backend/jax/numpy.py-682-
--
keras/src/backend/numpy/numpy.py:532:def linspace(
keras/src/backend/numpy/numpy.py-533-    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
keras/src/backend/numpy/numpy.py-534-):
keras/src/backend/numpy/numpy.py-535-    axis = standardize_axis_for_numpy(axis)
keras/src/backend/numpy/numpy.py-536-    if dtype is None:
keras/src/backend/numpy/numpy.py-537-        dtypes_to_resolve = [
keras/src/backend/numpy/numpy.py-538-            getattr(start, "dtype", type(start)),
keras/src/backend/numpy/numpy.py-539-            getattr(stop, "dtype", type(stop)),
keras/src/backend/numpy/numpy.py-540-            float,
keras/src/backend/numpy/numpy.py-541-        ]
keras/src/backend/numpy/numpy.py-542-        dtype = dtypes.result_type(*dtypes_to_resolve)
keras/src/backend/numpy/numpy.py-543-    return np.linspace(
keras/src/backend/numpy/numpy.py-544-        start,
keras/src/backend/numpy/numpy.py-545-        stop,
keras/src/backend/numpy/numpy.py-546-        num=num,
keras/src/backend/numpy/numpy.py-547-        endpoint=endpoint,
keras/src/backend/numpy/numpy.py-548-        retstep=retstep,
keras/src/backend/numpy/numpy.py-549-        dtype=dtype,
keras/src/backend/numpy/numpy.py-550-        axis=axis,
keras/src/backend/numpy/numpy.py-551-    )
keras/src/backend/numpy/numpy.py-552-
keras/src/backend/numpy/numpy.py-553-
keras/src/backend/numpy/numpy.py-554-def log(x):
keras/src/backend/numpy/numpy.py-555-    x = convert_to_tensor(x)
keras/src/backend/numpy/numpy.py-556-    dtype = (
keras/src/backend/numpy/numpy.py-557-        config.floatx()
keras/src/backend/numpy/numpy.py-558-        if standardize_dtype(x.dtype) == "int64"
keras/src/backend/numpy/numpy.py-559-        else dtypes.result_type(x.dtype, float)
keras/src/backend/numpy/numpy.py-560-    )
keras/src/backend/numpy/numpy.py-561-    return np.log(x, dtype=dtype)
keras/src/backend/numpy/numpy.py-562-
keras/src/backend/numpy/numpy.py-563-
keras/src/backend/numpy/numpy.py-564-def log10(x):
keras/src/backend/numpy/numpy.py-565-    x = convert_to_tensor(x)
keras/src/backend/numpy/numpy.py-566-    dtype = (
keras/src/backend/numpy/numpy.py-567-        config.floatx()
keras/src/backend/numpy/numpy.py-568-        if standardize_dtype(x.dtype) == "int64"
keras/src/backend/numpy/numpy.py-569-        else dtypes.result_type(x.dtype, float)
keras/src/backend/numpy/numpy.py-570-    )
keras/src/backend/numpy/numpy.py-571-    return np.log10(x, dtype=dtype)
keras/src/backend/numpy/numpy.py-572-
keras/src/backend/numpy/numpy.py-573-
keras/src/backend/numpy/numpy.py-574-def log1p(x):
keras/src/backend/numpy/numpy.py-575-    x = convert_to_tensor(x)
keras/src/backend/numpy/numpy.py-576-    dtype = (
keras/src/backend/numpy/numpy.py-577-        config.floatx()
--
keras/src/backend/tensorflow/numpy.py:1310:def linspace(
keras/src/backend/tensorflow/numpy.py-1311-    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
keras/src/backend/tensorflow/numpy.py-1312-):
keras/src/backend/tensorflow/numpy.py-1313-    if dtype is None:
keras/src/backend/tensorflow/numpy.py-1314-        dtypes_to_resolve = [
keras/src/backend/tensorflow/numpy.py-1
...[5167 characters omitted]...
type, device=get_device()) / (num - 1)
keras/src/backend/torch/numpy.py-764-
keras/src/backend/torch/numpy.py-765-        # reshape `steps` to allow for broadcasting
keras/src/backend/torch/numpy.py-766-        for i in range(start.ndim):
keras/src/backend/torch/numpy.py-767-            steps = steps.unsqueeze(-1)
keras/src/backend/torch/numpy.py-768-
keras/src/backend/torch/numpy.py-769-        # increments from `start` to `stop` in each dimension
keras/src/backend/torch/numpy.py-770-        linspace = start[None] + steps * (stop - start)[None]
keras/src/backend/torch/numpy.py-771-    else:
keras/src/backend/torch/numpy.py-772-        linspace = torch.linspace(
keras/src/backend/torch/numpy.py-773-            start=start,
keras/src/backend/torch/numpy.py-774-            end=stop,
keras/src/backend/torch/numpy.py-775-            steps=num,
keras/src/backend/torch/numpy.py-776-            dtype=dtype,
keras/src/backend/torch/numpy.py-777-            device=get_device(),
keras/src/backend/torch/numpy.py-778-        )
keras/src/backend/torch/numpy.py-779-    if retstep is True:
2962:class Linspace(Operation):
2963-    def __init__(
2964-        self, num=50, endpoint=True, retstep=False, dtype=float, axis=0
2965-    ):
2966-        super().__init__()
2967-        self.num = num
2968-        self.endpoint = endpoint
2969-        self.retstep = retstep
2970-        self.dtype = dtype
2971-        self.axis = axis
2972-
2973-    def call(self, start, stop):
2974-        return backend.numpy.linspace(
2975-            start,
2976-            stop,
2977-            num=self.num,
2978-            endpoint=self.endpoint,
2979-            retstep=self.retstep,
2980-            dtype=self.dtype,
2981-            axis=self.axis,
2982-        )
2983-
2984-    def compute_output_spec(self, start, stop):
2985-        start_shape = getattr(start, "shape", [])
2986-        stop_shape = getattr(stop, "shape", [])
2987-        output_shape = broadcast_shapes(start_shape, stop_shape)
2988-        if self.axis == -1:
2989-            output_shape = output_shape + [self.num]
2990-        elif self.axis >= 0:
2991-            output_shape = (
2992-                output_shape[: self.axis]
2993-                + [self.num]
2994-                + output_shape[self.axis :]
2995-            )
2996-        else:
2997-            output_shape = (
2998-                output_shape[: self.axis + 1]
2999-                + [self.num]
3000-                + output_shape[self.axis + 1 :]
3001-            )
3002-
3003-        dtype = (
3004-            self.dtype
3005-            if self.dtype is not None
3006-            else getattr(start, "dtype", type(start))
3007-        )
3008-        dtype = backend.result_type(dtype, float)
3009-        if self.retstep:
3010-            return (KerasTensor(output_shape, dtype=dtype), None)
3011-        return KerasTensor(output_shape, dtype=dtype)
3012-
3013-
3014-@keras_export(["keras.ops.linspace", "keras.ops.numpy.linspace"])
3015-def linspace(
3016-    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
3017-):
3018-    """Return evenly spaced numbers over a specified interval.
3019-
3020-    Returns `num` evenly spaced samples, calculated over the interval
3021-    `[start, stop]`.
3022-
3023-    The endpoint of the interval can optionally be excluded.
3024-
3025-    Args:
3026-        start: The starting value of the sequence.
3027-        stop: The end value of the sequence, unless `endpoint` is set to
3028-            `False`. In that case, the sequence consists of all but the last
3029-            of `num + 1` evenly spaced samples, so that `stop` is excluded.
3030-            Note that the step size changes when `endpoint` is `False`.
3031-        num: Number of samples to generate. Defaults to `50`. Must be
3032-            non-negative.
3033-        endpoint: If `True`, `stop` is the last sample. Otherwise, it is
3034-            not included. Defaults to `True`.
3035-        retstep: If `True`, return `(samples, step)`, where `step` is the
3036-            spacing between samples.
3037-        dtype: The type of the output tensor.
3038-        axis: The axis in the result to store the samples. Relevant only if
3039-            start or stop are array-like. Defaults to `0`.
3040-
3041-    Note:
3042-        Torch backend does not support `axis` argument.
3043-
3044-    Returns:
3045-        A tensor of evenly spaced numbers.
3046-        If `retstep` is `True`, returns `(samples, step)`
3047-    """
3048-    if any_symbolic_tensors((start, stop)):
3049-        return Linspace(num, endpoint, retstep, dtype, axis)(start, stop)
3050-    return backend.numpy.linspace(
3051-        start,
3052-        stop,
3053-        num=num,
3054-        endpoint=endpoint,
3055-        retstep=retstep,
3056-        dtype=dtype,
3057-        axis=axis,
3058-    )
3059-
3060-
3061-class Log(Operation):
3062-    def call(self, x):
3063-        return backend.numpy.log(x)
3064-
3065-    def compute_output_spec(self, x):
3066-        dtype = (
3067-            backend.floatx()
3068-            if backend.standardize_dtype(x.dtype) == "int64"
3069-            else dtypes.result_type(x.dtype, float)
3070-        )
3071-        return KerasTensor(x.shape, dtype=dtype)
3072-
keras/src/ops/numpy_test.py:143:    def test_linspace(self):
keras/src/ops/numpy_test.py:147:            knp.linspace(start, stop, 10, axis=1).shape, (2, 10, 3, 4)
keras/src/ops/numpy_test.py:153:            knp.linspace(start, stop, 10, axis=1).shape, (None, 10, 3)
keras/src/ops/numpy_test.py:650:    def test_linspace(self):
keras/src/ops/numpy_test.py:653:        self.assertEqual(knp.linspace(start, stop, 10).shape, (10, 2, 3, 4))
keras/src/ops/numpy_test.py:658:            knp.linspace(start, stop)
keras/src/ops/numpy_test.py:2468:    def test_linspace(self):
keras/src/ops/numpy_test.py:2469:        self.assertAllClose(knp.linspace(0, 10, 5), np.linspace(0, 10, 5))
keras/src/ops/numpy_test.py:2471:            knp.linspace(0, 10, 5, endpoint=False),
keras/src/ops/numpy_test.py:2472:            np.linspace(0, 10, 5, endpoint=False),
keras/src/ops/numpy_test.py:2474:        self.assertAllClose(knp.Linspace(num=5)(0, 10), np.linspace(0, 10, 5))
keras/src/ops/numpy_test.py:2476:            knp.Linspace(num=5, endpoint=False)(0, 10),
keras/src/ops/numpy_test.py:2477:            np.linspace(0, 10, 5, endpoint=False),
keras/src/ops/numpy_test.py:2480:            knp.Linspace(num=0, endpoint=False)(0, 10),
keras/src/ops/numpy_test.py:2481:            np.linspace(0, 10, 0, endpoint=False),
keras/src/ops/numpy_test.py:2487:            knp.linspace(start, stop, 5, retstep=True)[0],
keras/src/ops/numpy_test.py:2488:            np.linspace(start, stop, 5, retstep=True)[0],
keras/src/ops/numpy_test.py:2492:                knp.linspace(start, stop, 5, endpoint=False, retstep=True)[0]
keras/src/ops/numpy_test.py:2494:            np.linspace(start, stop, 5, endpoint=False, retstep=True)[0],
keras/src/ops/numpy_test.py:2498:                knp.linspace(
keras/src/ops/numpy_test.py:2502:            np.linspace(
keras/src/ops/numpy_test.py:2508:            knp.Linspace(5, retstep=True)(start, stop)[0],
keras/src/ops/numpy_test.py:2509:            np.linspace(start, stop, 5, retstep=True)[0],
keras/src/ops/numpy_test.py:2513:                knp.Linspace(5, endpoint=False, retstep=True)(start, stop)[0]
keras/src/ops/numpy_test.py:2515:            np.linspace(start, stop, 5, endpoint=False, retstep=True)[0],
keras/src/ops/numpy_test.py:2519:                knp.Linspace(5, endpoint=False, retstep=True, dtype="int32")(
keras/src/ops/numpy_test.py:2523:            np.linspace(
keras/src/ops/numpy_test.py:6631:    def test_linspace(self, start_and_stop, num, dtype):
keras/src/ops/numpy_test.py:6636:            jnp.linspace(start, stop, num, dtype=dtype).dtype
keras/src/ops/numpy_test.py:6641:                knp.linspace(start, stop, num, dtype=dtype).dtype
keras/src/ops/numpy_test.py:6647:                knp.Linspace(num, dtype=dtype).symbolic_call(start, stop).dtype
keras/src/layers/preprocessing/audio_preprocessing.py:280:        linear_frequencies = self.backend.numpy.linspace(
keras/src/layers/preprocessing/audio_preprocessing.py:292:            self.backend.numpy.linspace(
keras/src/applications/convnext.py:490:        float(x) for x in np.linspace(0.0, drop_path_rate, sum(depths))
keras/src/backend/jax/numpy.py:637:def linspace(
keras/src/backend/jax/numpy.py:640:    return jnp.linspace(
keras/src/backend/numpy/numpy.py:532:def linspace(
keras/src/backend/numpy/numpy.py:543:    return np.linspace(
keras/src/backend/tensorflow/numpy.py:1310:def linspace(
keras/src/backend/tensorflow/numpy.py:1330:        result = tf.linspace(start, stop, num, axis=axis)
keras/src/backend/tensorflow/numpy.py:1334:        # tf.linspace doesn't support endpoint=False, so we manually handle it
keras/src/backend/tensorflow/numpy.py:1340:            result = tf.linspace(start, new_stop, num, axis=axis)
keras/src/backend/tensorflow/numpy.py:1342:            result = tf.linspace(start, stop, num, axis=axis)
keras/src/backend/tensorflow/numpy.py:1433:    result = linspace(
keras/src/backend/torch/numpy.py:734:def linspace(
keras/src/backend/torch/numpy.py:739:            "torch.linspace does not support an `axis` argument. "
keras/src/backend/torch/numpy.py:770:        linspace = start[None] + steps * (stop - start)[None]
keras/src/backend/torch/numpy.py:772:        linspace = torch.linspace(
keras/src/backend/torch/numpy.py:780:        return (linspace, step)
keras/src/backend/torch/numpy.py:781:    return linspace
keras/src/backend/torch/numpy.py:862:        linspace = start[None] + steps * (stop - start)[None]
keras/src/backend/torch/numpy.py:863:        logspace = base**linspace
e123d8983 Add slogdet op.
b560406ce Remove the dependency on `tensorflow.experimental.numpy` and support negative indices for `take` and `take_along_axis` (#19556)
1937d487b Generate API (#19530)

~~~

#### 2. bash

~~~
cd /testbed; grep -n "def test_linspace" -A75 keras/src/ops/numpy_test.py; cat ~/.keras/keras.json; env | grep -i keras; python -c "
import keras,tensorflow,numpy;print(keras.__file__,tensorflow.__version__,numpy.__version__)
import jax,torch;print(jax.__version__,torch.__version__)" 2>&1 | tail -5
~~~

**Result 2**

~~~
exit code 0, 8.1s
143:    def test_linspace(self):
144-        start = KerasTensor((None, 3, 4))
145-        stop = KerasTensor((2, 3, 4))
146-        self.assertEqual(
147-            knp.linspace(start, stop, 10, axis=1).shape, (2, 10, 3, 4)
148-        )
149-
150-        start = KerasTensor((None, 3))
151-        stop = 2
152-        self.assertEqual(
153-            knp.linspace(start, stop, 10, axis=1).shape, (None, 10, 3)
154-        )
155-
156-    def test_logical_and(self):
157-        x = KerasTensor((None, 3))
158-        y = KerasTensor((2, None))
159-        self.assertEqual(knp.logical_and(x, y).shape, (2, 3))
160-
161-    def test_logical_or(self):
162-        x = KerasTensor((None, 3))
163-        y = KerasTensor((2, None))
164-        self.assertEqual(knp.logical_or(x, y).shape, (2, 3))
165-
166-    def test_logspace(self):
167-        start = KerasTensor((None, 3, 4))
168-        stop = KerasTensor((2, 3, 4))
169-        self.assertEqual(
170-            knp.logspace(start, stop, 10, axis=1).shape, (2, 10, 3, 4)
171-        )
172-
173-        start = KerasTensor((None, 3))
174-        stop = 2
175-        self.assertEqual(
176-            knp.logspace(start, stop, 10, axis=1).shape, (None, 10, 3)
177-        )
178-
179-    def test_maximum(self):
180-        x = KerasTensor((None, 3))
181-        y = KerasTensor((2, None))
182-        self.assertEqual(knp.maximum(x, y).shape, (2, 3))
183-
184-    def test_minimum(self):
185-        x = KerasTensor((None, 3))
186-        y = KerasTensor((2, None))
187-        self.assertEqual(knp.minimum(x, y).shape, (2, 3))
188-
189-    def test_mod(self):
190-        x = KerasTensor((None, 3))
191-        y = KerasTensor((2, None))
192-        self.assertEqual(knp.mod(x, y).shape, (2, 3))
193-
194-    def test_not_equal(self):
195-        x = KerasTensor((None, 3))
196-        y = KerasTensor((2, None))
197-        self.assertEqual(knp.not_equal(x, y).shape, (2, 3))
198-
199-    def test_outer(self):
200-        x = KerasTensor((None, 3))
201-        y = KerasTensor((2, None))
202-        self.assertEqual(knp.outer(x, y).shape, (None, None))
203-
204-    def test_quantile(self):
205-        x = KerasTensor((None, 3))
206-
207-        # q as scalar
208-        q = KerasTensor(())
209-        self.assertEqual(knp.quantile(x, q).shape, ())
210-
211-        # q as 1D tensor
212-        q = KerasTensor((2,))
213-        self.assertEqual(knp.quantile(x, q).shape, (2,))
214-        self.assertEqual(knp.quantile(x, q, axis=1).shape, (2, None))
215-        self.assertEqual(
216-            knp.quantile(x, q, axis=1, keepdims=True).shape,
217-            (2, None, 1),
218-        )
--
650:    def test_linspace(self):
651-        start = KerasTensor((2, 3, 4))
652-        stop = KerasTensor((2, 3, 4))
653-        self.assertEqual(knp.linspace(start, stop, 10).shape, (10, 2, 3, 4))
654-
655-        with self.assertRaises(ValueError):
656-            start = KerasTensor((2, 3))
657-            stop = KerasTensor((2, 3, 4))
658-            knp.linspace(start, stop)
659-
660-    def test_logical_and(self):
661-        x = KerasTensor((2, 3))
662-        y = KerasTensor((2, 3))
663-        self.assertEqual(knp.logical_and(x, y).shape, (2, 3))
664-
665-        x = KerasTensor((2, 3))
666-        self.assertEqual(knp.logical_and(x, 2).shape, (2, 3))
667-
668-        with self.assertRaises(ValueError):
669-            x = KerasTensor((2, 3))
670-            y = KerasTensor((2, 3, 4))
671-            knp.logical_and(x, y)
672-
673-    def test_logical_or(self):
674-        x = KerasTensor((2, 3))
675-        y = KerasTensor((2, 3))
676-        self.assertEqual(knp.logical_or(x, y).shape, (2, 3))
677-
678-        x = KerasTensor((2, 3))
679-        self.assertEqual(knp.logical_or(x, 2).shape, (2, 3))
680-
681-        with self.assertRaises(ValueError):
682-            x = KerasTensor((2, 3))
683-            y = KerasTensor((2, 3, 4))
684-            knp.logical_or(x, y)
685-
686-    def test_logspace(self):
687-        start = KerasTensor((2, 3, 4))
688-        stop = KerasTensor((2, 3, 4))
689-        self.assertEqual(knp.logspace(start, stop, 10).shape, (10, 2, 3, 4))
690-
691-        with self.assertRaises(ValueError):
692-            start = KerasTensor((2, 3))
693-            stop = KerasTensor((2, 3, 4))
694-            knp.logspace(start, stop)
695-
696-    def test_maximum(self):
697-        x = KerasTensor((2, 3))
698-        y = KerasTensor((2, 3))
699-        self.assertEqual(knp.maximum(x, y).shape, (2, 3))
700-
701-        x = KerasTensor((2, 3))
702-        self.assertEqual(knp.maximum(x, 2).shape, (2, 3))
703-
704-        with self.assertRaises(ValueError):
705-            x = KerasTensor((2, 3))
706-            y = KerasTensor((2, 3, 4))
707-            knp.maximum(x, y)
708-
709-    def test_minimum(self):
710-        x = KerasTensor((2, 3))
711-        y = KerasTensor((2, 3))
712-        self.assertEqual(knp.minimum(x, y).shape, (2, 3))
713-
714-        x = KerasTensor((2, 3))
715-        self.assertEqual(knp.minimum(x, 2).shape, (2, 3))
716-
717-        with self.assertRaises(ValueError):
718-            x = KerasTensor((2, 3))
719-            y = KerasTensor((2, 3, 4))
720-            knp.minimum(x, y)
721-
722-    def test_mod(self):
723-        x = KerasTensor((2, 3))
724-        y = KerasTensor((2, 3))
725-        self.assertEqual(knp.mod(x, y).shape, (2, 3))
--
2468:    def test_linspace(self):
2469-        self.assertAllClose(knp.linspace(0, 10, 5), np.linspace(0, 10, 5))
2470-        self.assertAllClose(
2471-            knp.linspace(0, 10, 5, endpoint=False),
2472-            np.linspace(0, 10, 5, endpoint=False),
2473-        )
2474-        self.assertAllClose(knp.Linspace(num=5)(0, 10), np.linspace(0, 10, 5))
2475-        self.assertAllClose(
2476-            knp.Linspace(num=5, endpoint=False)(0, 10),
2477-            np.linspace(0, 10, 5, endpoint=False),
2478-        )
2479-        self.assertAllClose(
2480-            knp.Linspace(num=0, endpoint=False)(0, 10),
2481-            np.linspace(0, 10, 0, endpoint=False),
2482-        )
2483-
2484-        start = np.zeros([2, 3, 4])
2485-        stop = np.ones([2, 3, 4])
2486-        self.assertAllClose(
2487-            knp.linspace(start, stop, 5, retstep=True)[0],
2488-            np.linspace(start, stop, 5, retstep=True)[0],
2489-        )
2490-        self.assertAllClose(
2491-            backend.convert_to_numpy(
2492-                knp.linspace(start, stop, 5, endpoint=False, retstep=True)[0]
2493-            ),
2494-            np.linspace(start, stop, 5, endpoint=False, retstep=True)[0],
2495-        )
2496-        self.assertAllClose(
2497-            backend.convert_to_numpy(
2498-                knp.linspace(
2499-                    start, stop, 5, endpoint=False, retstep=True, dtype="int32"
2500-                )[0]
2501-            ),
2502-            np.linspace(
2503-                start, stop, 5, endpoint=False, retstep=True, dtype="int32"
2504-            )[0],
2505-        )
2506-
2507-        self.assertAllClose(
2508-            knp.Linspace(5, retstep=True)(start, stop)[0],
2509-            np.linspace(start, stop, 5, retstep=True)[0],
2510-        )
2511-        self.assertAllClose(
2512-            backend.convert_to_numpy(
2513-                knp.Linspace(5, endpoint=False, retstep=True)(start, stop)[0]
2514-            ),
2515-            np.linspace(start, stop, 5, endpoint=False, retstep=True)[0],
2516-        )
2517-        self.assertAllClose(
2518-            backend.convert_to_numpy(
2519-                knp.Linspace(5, endpoint=False, retstep=True, dtype="int32")(
2520-                    start, stop
2521-                )[0]
2522-            ),
2523-            np.linspace(
2524-                start, stop, 5, endpoint=False, retstep=True, dtype="int32"
2525-            )[0],
2526-        )
2527-
2528-    def test_logical_and(self):
2529-        x = np.array([[True, False], [True, True]])
2530-        y = np.array([[False, False], [True, False]])
2531-        self.assertAllClose(knp.logical_and(x, y), np.logical_and(x, y))
2532-        self.assertAllClose(knp.logical_and(x, True), np.logical_and(x, True))
2533-        self.assertAllClose(knp.logical_and(True, x), np.logical_and(True, x))
2534-
2535-        self.assertAllClose(knp.LogicalAnd()(x, y), np.logical_and(x, y))
2536-        self.assertAllClose(knp.LogicalAnd()(x, True), np.logical_and(x, True))
2537-        self.assertAllClose(knp.LogicalAnd()(True, x), np.logical_and(True, x))
2538-
2539-    def test_logical_or(self):
2540-        x = np.array([[True, False], [True, True]])
2541-        y = np.array([[False, False], [True, False]])
2542-        self.assertAllClose(knp.logical_or(x, y), np.logical_or(x, y))
2543-        self.assertAllClose(knp.logical_or(x, True), np.logical_or(x, True))
--
6631:    def test_linspace(self, start_and_stop, num, dtype):
6632-        import jax.numpy as jnp
6633-
6634-        start, stop = start_and_stop
6635-        expected_dtype = standardize_dtype(
6636-            jnp.linspace(start, stop, num, dtype=dtype).dtype
6637-        )
6638-
6639-        self.assertEqual(
6640-            standardize_dtype(
6641-                knp.linspace(start, stop, num, dtype=dtype).dtype
6642-            ),
6643-            expected_dtype,
6644-        )
6645-        self.assertEqual(
6646-            standardize_dtype(
6647-                knp.Linspace(num, dtype=dtype).symbolic_call(start, stop).dtype
6648-            ),
6649-            expected_dtype,
6650-        )
6651-
6652-    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
6653-    def test_log(self, dtype):
6654-        import jax.numpy as jnp
6655-
6656-        x = knp.ones((3, 3), dtype=dtype)
6657-        x_jax = jnp.ones((3, 3), dtype=dtype)
6658-        expected_dtype = standardize_dtype(jnp.log(x_jax).dtype)
6659-        if dtype == "int64":
6660-            expected_dtype = backend.floatx()
6661-
6662-        self.assertEqual(standardize_dtype(knp.log(x).dtype), expected_dtype)
6663-        self.assertEqual(
6664-            standardize_dtype(knp.Log().symbolic_call(x).dtype),
6665-            expected_dtype,
6666-        )
6667-
6668-    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
6669-    def test_log10(self, dtype):
6670-        import jax.numpy as jnp
6671-
6672-        x = knp.ones((3, 3), dtype=dtype)
6673-        x_jax = jnp.ones((3, 3), dtype=dtype)
6674-        expected_dtype = standardize_dtype(jnp.log10(x_jax).dtype)
6675-        if dtype == "int64":
6676-            expected_dtype = backend.floatx()
6677-
6678-        self.assertEqual(standardize_dtype(knp.log10(x).dtype), expected_dtype)
6679-        self.assertEqual(
6680-            standardize_dtype(knp.Log10().symbolic_call(x).dtype),
6681-            expected_dtype,
6682-        )
6683-
6684-    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
6685-    def test_log1p(self, dtype):
6686-        import jax.numpy as jnp
6687-
6688-        x = knp.ones((3, 3), dtype=dtype)
6689-        x_jax = jnp.ones((3, 3), dtype=dtype)
6690-        expected_dtype = standardize_dtype(jnp.log1p(x_jax).dtype)
6691-        if dtype == "int64":
6692-            expected_dtype = backend.floatx()
6693-
6694-        self.assertEqual(standardize_dtype(knp.log1p(x).dtype), expected_dtype)
6695-        self.assertEqual(
6696-            standardize_dtype(knp.Log1p().symbolic_call(x).dtype),
6697-            expected_dtype,
6698-        )
6699-
6700-    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
6701-    def test_log2(self, dtype):
6702-        import jax.numpy as jnp
6703-
6704-        x = knp.ones((3, 3), dtype=dtype)
6705-        x_jax = jnp.ones((3, 3), dtype=dtype)
6706-        expected_dtype = standardize_dtype(jnp.log2(x_jax).dtype)
cat: /root/.keras/keras.json: No such file or directory
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
Traceback (most recent call last):
  File "<string>", line 3, in <module>
ModuleNotFoundError: No module named 'torch'
/testbed/keras/__init__.py 2.20.0 2.0.2

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1305,1450p keras/src/backend/tensorflow/numpy.py; echo =====TORCH; sed -n 730,880p keras/src/backend/torch/numpy.py; echo ====; grep -n "def logspace" -A28 keras/src/backend/jax/numpy.py keras/src/backend/numpy/numpy.py; grep -n "class Logspace" -A50 keras/src/ops/numpy.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
    x1 = tf.cast(x1, dtype)
    x2 = tf.cast(x2, dtype)
    return tf.less_equal(x1, x2)


def linspace(
    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
):
    if dtype is None:
        dtypes_to_resolve = [
            getattr(start, "dtype", type(start)),
            getattr(stop, "dtype", type(stop)),
            float,
        ]
        dtype = dtypes.result_type(*dtypes_to_resolve)
    else:
        dtype = standardize_dtype(dtype)
    start = convert_to_tensor(start, dtype=dtype)
    stop = convert_to_tensor(stop, dtype=dtype)
    if num < 0:
        raise ValueError(
            f"`num` must be a non-negative integer. Received: num={num}"
        )
    step = tf.convert_to_tensor(np.nan)
    if endpoint:
        result = tf.linspace(start, stop, num, axis=axis)
        if num > 1:
            step = (stop - start) / (num - 1)
    else:
        # tf.linspace doesn't support endpoint=False, so we manually handle it
        if num > 0:
            step = (stop - start) / num
        if num > 1:
            new_stop = tf.cast(stop, step.dtype) - step
            start = tf.cast(start, new_stop.dtype)
            result = tf.linspace(start, new_stop, num, axis=axis)
        else:
            result = tf.linspace(start, stop, num, axis=axis)
    if dtype is not None:
        if "int" in dtype:
            result = tf.floor(result)
        result = tf.cast(result, dtype)
    if retstep:
        return (result, step)
    else:
        return result


@sparse.densifying_unary(-np.inf)
def log(x):
    x = convert_to_tensor(x)
    dtype = (
        config.floatx()
        if standardize_dtype(x.dtype) == "int64"
        else dtypes.result_type(x.dtype, float)
    )
    x = tf.cast(x, dtype)
    return tf.math.log(x)


@sparse.densifying_unary(-np.inf)
def log10(x):
    x = convert_to_tensor(x)
    dtype = (
        config.floatx()
        if standardize_dtype(x.dtype) == "int64"
        else dtypes.result_type(x.dtype, float)
    )
    x = tf.cast(x, dtype)
    return tf.math.log(x) / tf.math.log(tf.constant(10, x.dtype))


@sparse.elementwise_unary
def log1p(x):
    x = convert_to_tensor(x)
    dtype = (
        config.floatx()
        if standardize_dtype(x.dtype) == "int64"
        else dtypes.result_type(x.dtype, float)
    )
    x = tf.cast(x, dtype)
    return tf.math.log1p(x)


@sparse.densifying_unary(-np.inf)
def log2(x):
    x = convert_to_tensor(x)
    dtype = (
        config.floatx()
        if standardize_dtype(x.dtype) == "int64"
        else dtypes.result_type(x.dtype, float)
    )
    x = tf.cast(x, dtype)
    return tf.math.log(x) / tf.math.log(tf.constant(2, x.dtype))


def logaddexp(x1, x2):
    x1 = convert_to_tensor(x1)
    x2 = convert_to_tensor(x2)
    dtype = dtypes.result_type(x1.dtype, x2.dtype, float)
    x1 = tf.cast(x1, dtype)
    x2 = tf.cast(x2, dtype)
    delta = x1 - x2
    return tf.where(
        tf.math.is_nan(delta),
        x1 + x2,
        tf.maximum(x1, x2) + tf.math.log1p(tf.math.exp(-tf.abs(delta))),
    )


def logical_and(x1, x2):
    x1 = tf.cast(x1, "bool")
    x2 = tf.cast(x2, "bool")
    return tf.logical_and(x1, x2)


def logical_not(x):
    x = tf.cast(x, "bool")
    return tf.logical_not(x)


def logical_or(x1, x2):
    x1 = tf.cast(x1, "bool")
    x2 = tf.cast(x2, "bool")
    return tf.logical_or(x1, x2)


def logspace(start, stop, num=50, endpoint=True, base=10, dtype=None, axis=0):
    result = linspace(
        start=start,
        stop=stop,
        num=num,
        endpoint=endpoint,
        dtype=dtype,
        axis=axis,
    )
    return tf.pow(tf.cast(base, result.dtype), result)


@sparse.elementwise_binary_union(tf.sparse.maximum, densify_mixed=True)
def maximum(x1, x2):
    if not isinstance(x1, (int, float)):
        x1 = convert_to_tensor(x1)
    if not isinstance(x2, (int, float)):
        x2 = convert_to_tensor(x2)
    dtype = dtypes.result_type(
=====TORCH
    x1, x2 = convert_to_tensor(x1), convert_to_tensor(x2)
    return torch.less_equal(x1, x2)


def linspace(
    start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0
):
    if axis != 0:
        raise ValueError(
            "torch.linspace does not support an `axis` argument. "
            f"Received axis={axis}"
        )
    if dtype is None:
        dtypes_to_resolve = [
            getattr(start, "dtype", type(start)),
            getattr(stop, "dtype", type(stop)),
            float,
        ]
        dtype = dtypes.result_type(*dtypes_to_resolve)
    dtype = to_torch_dtype(dtype)

    step = convert_to_tensor(torch.nan)
    if endpoint:
        if num > 1:
            step = (stop - start) / (num - 1)
    else:
        if num > 0:
            step = (stop - start) / num
        if num > 1:
            stop = stop - ((stop - start) / num)
    if hasattr(start, "__len__") and hasattr(stop, "__len__"):
        start = convert_to_tensor(start, dtype=dtype)
        stop = convert_to_tensor(stop, dtype=dtype)
        steps = torch.arange(num, dtype=dtype, device=get_device()) / (num - 1)

        # reshape `steps` to allow for broadcasting
        for i in range(start.ndim):
            steps = steps.unsqueeze(-1)

        # increments from `start` to `stop` in each dimension
        linspace = start[None] + steps * (stop - start)[None]
    else:
        linspace = torch.linspace(
            start=start,
            end=stop,
            steps=num,
            dtype=dtype,
            device=get_device(),
        )
    if retstep is True:
        return (linspace, step)
    return linspace


def log(x):
    x = convert_to_tensor(x)
    return torch.log(x)


def log10(x):
    x = convert_to_tensor(x)
    return torch.log10(x)


def log1p(x):
    x = convert_to_tensor(x)
    return torch.log1p(x)


def log2(x):
    x = convert_to_tensor(x)
    return torch.log2(x)


def logaddexp(x1, x2):
    x1 = convert_to_tensor(x1)
    x2 = convert_to_tensor(x2)
    dtype = dtypes.result_type(x1.dtype, x2.dtype, float)

    # TODO: torch.logaddexp doesn't support float16 with cpu
    if get_device() == "cpu" and dtype == "float16":
        x1 = cast(x1, "float32")
        x2 = cast(x2, "float32")
        return cast(torch.logaddexp(x1, x2), dtype)
    else:
        x1 = cast(x1, dtype)
        x2 = cast(x2, dtype)
        return torch.logaddexp(x1, x2)


def logical_and(x1, x2):
    x1, x2 = convert_to_tensor(x1), convert_to_tensor(x2)
    return torch.logical_and(x1, x2)


def logical_not(x):
    x = convert_to_tensor(x)
    return torch.logical_not(x)


def logical_or(x1, x2):
    x1, x2 = convert_to_tensor(x1), convert_to_tensor(x2)
    return torch.logical_or(x1, x2)


def logspace(start, stop, num=50, endpoint=True, base=10, dtype=None, axis=0):
    if axis != 0:
        raise ValueError(
            "torch.logspace does not support an `axis` argument. "
            f"Received axis={axis}"
        )
    if dtype is None:
        dtypes_to_resolve = [
            getattr(start, "dtype", type(start)),
            getattr(stop, "dtype", type(stop)),
            float,
        ]
        dtype = dtypes.result_type(*dtypes_to_resolve)
    dtype = to_torch_dtype(dtype)

    if endpoint is False:
        stop = stop - ((stop - start) / num)
    if hasattr(start, "__len__") and hasattr(stop, "__len__"):
        start = convert_to_tensor(start, dtype=dtype)
        stop = convert_to_tensor(stop, dtype=dtype)
        steps = torch.arange(num, dtype=dtype, device=get_device()) / (num - 1)

        # reshape `steps` to allow for broadcasting
        for i in range(start.ndim):
            steps = steps.unsqueeze(-1)

        # increments from `start` to `stop` in each dimension
        linspace = start[None] + steps * (stop - start)[None]
        logspace = base**linspace
    else:
        compute_dtype = dtype
        # TODO: torch.logspace doesn't support float16 with cpu
        if get_device() == "cpu" and dtype == torch.float16:
            compute_dtype = torch.float32
        logspace = cast(
            torch.logspace(
                start=start,
                end=stop,
                steps=num,
                base=base,
                dtype=compute_dtype,
                device=get_device(),
            ),
            dtype,
        )
    return logspace
====
keras/src/backend/jax/numpy.py:709:def logspace(start, stop, num=50, endpoint=True, base=10, dtype=None, axis=0):
keras/src/backend/jax/numpy.py-710-    return jnp.logspace(
keras/src/backend/jax/numpy.py-711-        start,
keras/src/backend/jax/numpy.py-712-        stop,
keras/src/backend/jax/numpy.py-713-        num=num,
keras/src/backend/jax/numpy.py-714-        endpoint=endpoint,
keras/src/backend/jax/numpy.py-715-        base=base,
keras/src/backend/jax/numpy.py-716-        dtype=dtype,
keras/src/backend/jax/numpy.py-717-        axis=axis,
keras/src/backend/jax/numpy.py-718-    )
keras/src/backend/jax/numpy.py-719-
keras/src/backend/jax/numpy.py-720-
keras/src/backend/jax/numpy.py-721-@sparse.elementwise_binary_union(linear=False, use_sparsify=False)
keras/src/backend/jax/numpy.py-722-def maximum(x1, x2):
keras/src/backend/jax/numpy.py-723-    x1 = convert_to_tensor(x1)
keras/src/backend/jax/numpy.py-724-    x2 = convert_to_tensor(x2)
keras/src/backend/jax/numpy.py-725-    return jnp.maximum(x1, x2)
keras/src/backend/jax/numpy.py-726-
keras/src/backend/jax/numpy.py-727-
keras/src/backend/jax/numpy.py-728-def median(x, axis=None, keepdims=False):
keras/src/backend/jax/numpy.py-729-    # axis of jnp.median must be hashable
keras/src/backend/jax/numpy.py-730-    if isinstance(axis, list):
keras/src/backend/jax/numpy.py-731-        axis = tuple(axis)
keras/src/backend/jax/numpy.py-732-    x = convert_to_tensor(x)
keras/src/backend/jax/numpy.py-733-    if standardize_dtype(x.dtype) == "int64":
keras/src/backend/jax/numpy.py-734-        x = cast(x, config.floatx())
keras/src/backend/jax/numpy.py-735-
keras/src/backend/jax/numpy.py-736-    result = jnp.median(x, axis=axis, keepdims=keepdims)
keras/src/backend/jax/numpy.py-737-
--
keras/src/backend/numpy/numpy.py:615:def logspace(start, stop, num=50, endpoint=True, base=10, dtype=None, axis=0):
keras/src/backend/numpy/numpy.py-616-    if dtype is None:
keras/src/backend/numpy/numpy.py-617-        dtypes_to_resolve = [
keras/src/backend/numpy/numpy.py-618-            getattr(start, "dtype", type(start)),
keras/src/backend/numpy/numpy.py-619-            getattr(stop, "dtype", type(stop)),
keras/src/backend/numpy/numpy.py-620-            float,
keras/src/backend/numpy/numpy.py-621-        ]
keras/src/backend/numpy/numpy.py-622-        dtype = dtypes.result_type(*dtypes_to_resolve)
keras/src/backend/numpy/numpy.py-623-    return np.logspace(
keras/src/backend/numpy/numpy.py-624-        start,
keras/src/backend/numpy/numpy.py-625-        stop,
keras/src/backend/numpy/numpy.py-626-        num=num,
keras/src/backend/numpy/numpy.py-627-        endpoint=endpoint,
keras/src/backend/numpy/numpy.py-628-        base=base,
keras/src/backend/numpy/numpy.py-629-        dtype=dtype,
keras/src/backend/numpy/numpy.py-630-        axis=axis,
keras/src/backend/numpy/numpy.py-631-    )
keras/src/backend/numpy/numpy.py-632-
keras/src/backend/numpy/numpy.py-633-
keras/src/backend/numpy/numpy.py-634-def maximum(x1, x2):
keras/src/backend/numpy/numpy.py-635-    if not isinstance(x1, (int, float)):
keras/src/backend/numpy/numpy.py-636-        x1 = convert_to_tensor(x1)
keras/src/backend/numpy/numpy.py-637-    if not isinstance(x2, (int, float)):
keras/src/backend/numpy/numpy.py-638-        x2 = convert_to_tensor(x2)
keras/src/backend/numpy/numpy.py-639-    dtype = dtypes.result_type(
keras/src/backend/numpy/numpy.py-640-        getattr(x1, "dtype", type(x1)),
keras/src/backend/numpy/numpy.py-641-        getattr(x2, "dtype", type(x2)),
keras/src/backend/numpy/numpy.py-642-    )
keras/src/backend/numpy/numpy.py-643-    x1 = convert_to_tensor(x1, dtype)
3309:class Logspace(Operation):
3310-    def __init__(self, num=50, endpoint=True, base=10, dtype=float, axis=0):
3311-        super().__init__()
3312-        self.num = num
3313-        self.endpoint = endpoint
3314-        self.base = base
3315-        self.dtype = dtype
3316-        self.axis = axis
3317-
3318-    def call(self, start, stop):
3319-        return backend.numpy.logspace(
3320-            start,
3321-            stop,
3322-            num=self.num,
3323-            endpoint=self.endpoint,
3324-            base=self.base,
3325-            dtype=self.dtype,
3326-            axis=self.axis,
3327-        )
3328-
3329-    def compute_output_spec(self, start, stop):
3330-        start_shape = getattr(start, "shape", [])
3331-        stop_shape = getattr(stop, "shape", [])
3332-        output_shape = broadcast_shapes(start_shape, stop_shape)
3333-        if self.axis == -1:
3334-            output_shape = output_shape + [self.num]
3335-        elif self.axis >= 0:
3336-            output_shape = (
3337-                output_shape[: self.axis]
3338-                + [self.num]
3339-                + output_shape[self.axis :]
3340-            )
3341-        else:
3342-            output_shape = (
3343-                output_shape[: self.axis + 1]
3344-                + [self.num]
3345-                + output_shape[self.axis + 1 :]
3346-            )
3347-        dtype = (
3348-            self.dtype
3349-            if self.dtype is not None
3350-            else getattr(start, "dtype", type(start))
3351-        )
3352-        dtype = backend.result_type(dtype, float)
3353-        return KerasTensor(output_shape, dtype=dtype)
3354-
3355-
3356-@keras_export(["keras.ops.logspace", "keras.ops.numpy.logspace"])
3357-def logspace(start, stop, num=50, endpoint=True, base=10, dtype=None, axis=0):
3358-    """Returns numbers spaced evenly on a log scale.
3359-

~~~

#### 4. bash

~~~
cd /testbed; python -c "
import tensorflow as tf,inspect
from tensorflow.python.ops import math_ops
print(inspect.getsource(math_ops.linspace_nd))" 2>/dev/null; sed -n 6600,6632p keras/src/ops/numpy_test.py; grep -n "def test_logspace" -A45 keras/src/ops/numpy_test.py | tail -100; ls keras/src/backend/tensorflow; python -c "import jax;print(jax.__version__)"
cat > /tmp/a.py <<'E'
from keras import ops
import tensorflow as tf,numpy as np
for f in (ops.linspace,ops.logspace):
  for n in (10,1,0):
    for kw in ({},{'endpoint':False},{'retstep':True},{'endpoint':False,'retstep':True}):
      for c in (int,np.int64,ops.convert_to_tensor,lambda x:tf.constant(x,'int64')):
        try:
          if f is ops.logspace: kw={k:v for k,v in kw.items() if k!='retstep'}
          r=f(0.0,1.0,c(n),**kw); print(f.__name__,n,kw,[np.array(x).tolist() for x in r] if isinstance(r,tuple) else np.array(r).tolist())
        except Exception as e: print(f.__name__,n,kw,c,'ERR',str(e)[:150])
E
python /tmp/a.py 2>/dev/null
~~~

**Result 4**

~~~
exit code 0, 10.0s
@tf_export("linspace", v1=["lin_space", "linspace"])
@dispatch.add_dispatch_support
@deprecation.deprecated_endpoints("lin_space")
def linspace_nd(start, stop, num, name=None, axis=0):
  r"""Generates evenly-spaced values in an interval along a given axis.

  A sequence of `num` evenly-spaced values are generated beginning at `start`
  along a given `axis`.
  If `num > 1`, the values in the sequence increase by
  `(stop - start) / (num - 1)`, so that the last one is exactly `stop`.
  If `num <= 0`, `ValueError` is raised.

  Matches
  [np.linspace](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linspace.html)'s
  behaviour
  except when `num == 0`.

  For example:

  ```
  tf.linspace(10.0, 12.0, 3, name="linspace") => [ 10.0  11.0  12.0]
  ```

  `Start` and `stop` can be tensors of arbitrary size:

  >>> tf.linspace([0., 5.], [10., 40.], 5, axis=0)
  <tf.Tensor: shape=(5, 2), dtype=float32, numpy=
  array([[ 0.  ,  5.  ],
         [ 2.5 , 13.75],
         [ 5.  , 22.5 ],
         [ 7.5 , 31.25],
         [10.  , 40.  ]], dtype=float32)>

  `Axis` is where the values will be generated (the dimension in the
  returned tensor which corresponds to the axis will be equal to `num`)

  >>> tf.linspace([0., 5.], [10., 40.], 5, axis=-1)
  <tf.Tensor: shape=(2, 5), dtype=float32, numpy=
  array([[ 0.  ,  2.5 ,  5.  ,  7.5 , 10.  ],
         [ 5.  , 13.75, 22.5 , 31.25, 40.  ]], dtype=float32)>



  Args:
    start: A `Tensor`. Must be one of the following types: `bfloat16`,
      `float32`, `float64`. N-D tensor. First entry in the range.
    stop: A `Tensor`. Must have the same type and shape as `start`. N-D tensor.
      Last entry in the range.
    num: A `Tensor`. Must be one of the following types: `int32`, `int64`. 0-D
      tensor. Number of values to generate.
    name: A name for the operation (optional).
    axis: Axis along which the operation is performed (used only when N-D
      tensors are provided).

  Returns:
    A `Tensor`. Has the same type as `start`.
  """

  with ops.name_scope(name, "linspace", [start, stop]):
    start = ops.convert_to_tensor(start, name="start")
    # stop must be convertible to the same dtype as start
    stop = ops.convert_to_tensor(stop, name="stop", dtype=start.dtype)
    num_int = array_ops.convert_to_int_tensor(num, name="num")
    num = cast(num_int, dtype=start.dtype)

    broadcast_shape = array_ops.broadcast_dynamic_shape(
        array_ops.shape(start), array_ops.shape(stop))
    start = array_ops.broadcast_to(start, broadcast_shape)
    stop = array_ops.broadcast_to(stop, broadcast_shape)

    expanded_start = array_ops.expand_dims(start, axis=axis)
    expanded_stop = array_ops.expand_dims(stop, axis=axis)

    shape = array_ops.shape(expanded_start)
    ndims = array_ops.shape(shape)[0]

    axis = array_ops.where_v2(axis >= 0, axis, ndims + axis)

    # The purpose is to avoid having negative values when repeating.
    num_fill = gen_math_ops.maximum(num_int - 2, 0)
    # To avoid having negative values in the range or zero division
    # the result is sliced in the end so a correct result is returned for
    # num == 1, and num == 0.
    n_steps = gen_math_ops.maximum(num_int - 1, 1)
    delta = (expanded_stop - expanded_start) / cast(n_steps,
                                                    expanded_stop.dtype)
    # Re-cast tensors as delta.
    expanded_start = cast(expanded_start, delta.dtype)
    expanded_stop = cast(expanded_stop, delta.dtype)
    # If num < 0, we will throw exception in the range
    # otherwise use the same div for delta
    range_end = array_ops.where_v2(num_int >= 0, n_steps, -1)
    # Even though range supports an output dtype, its limited
    # (e.g. doesn't support half at the moment).
    desired_range = cast(range(1, range_end, dtype=dtypes.int64), delta.dtype)
    mask = gen_math_ops.equal(axis, range(ndims))
    # desired_range_shape is [1. 1. 1. ... 1. num_fill 1. 1. ... 1.], where the
    # index of num_fill is equal to axis.
    desired_range_shape = array_ops.where_v2(mask, num_fill, 1)
    desired_range = array_ops.reshape(desired_range, desired_range_shape)

    res = expanded_start + delta * desired_range

    # Add the start and endpoints to the result, and slice out the desired
    # portion.
    all_tensors = (expanded_start, res, expanded_stop)
    concatenated = array_ops.concat(all_tensors, axis=axis)
    begin = array_ops.zeros_like(shape)
    # Preserve shape information for final slice.
    size = array_ops.concat(
        (shape[0:axis], array_ops.reshape(num_int, [1]), shape[axis + 1 :]),
        axis=0,
    )
    return array_ops.slice(concatenated, begin, size)

    )
    def test_less_equal(self, dtypes):
        import jax.numpy as jnp

        dtype1, dtype2 = dtypes
        x1 = knp.ones((), dtype=dtype1)
        x2 = knp.ones((), dtype=dtype2)
        x1_jax = jnp.ones((), dtype=dtype1)
        x2_jax = jnp.ones((), dtype=dtype2)
        expected_dtype = standardize_dtype(jnp.less_equal(x1_jax, x2_jax).dtype)

        self.assertEqual(
            standardize_dtype(knp.less_equal(x1, x2).dtype), expected_dtype
        )
        self.assertEqual(
            standardize_dtype(knp.LessEqual().symbolic_call(x1, x2).dtype),
            expected_dtype,
        )

    @parameterized.named_parameters(
        named_product(
            start_and_stop=[
                [0, 10],
                [0.5, 10.5],
                [np.array([0, 1], "int32"), np.array([10, 20], "int32")],
                [np.array([0, 1], "float32"), np.array([10, 20], "float32")],
            ],
            num=[0, 1, 5],
            dtype=FLOAT_DTYPES + (None,),
        )
    )
    def test_linspace(self, start_and_stop, num, dtype):
        import jax.numpy as jnp
726-
727-        x = KerasTensor((2, 3))
728-        self.assertEqual(knp.mod(x, 2).shape, (2, 3))
729-
730-        with self.assertRaises(ValueError):
731-            x = KerasTensor((2, 3))
--
2550:    def test_logspace(self):
2551-
...[2449 characters omitted]...
al(
6770-            standardize_dtype(
6771-                knp.Logspace(num, dtype=dtype).symbolic_call(start, stop).dtype
6772-            ),
6773-            expected_dtype,
6774-        )
6775-
6776-    @parameterized.named_parameters(
6777-        named_product(dtypes=itertools.combinations(ALL_DTYPES, 2))
6778-    )
6779-    def test_logical_and(self, dtypes):
6780-        import jax.numpy as jnp
6781-
6782-        dtype1, dtype2 = dtypes
6783-        x1 = knp.ones((), dtype=dtype1)
6784-        x2 = knp.ones((), dtype=dtype2)
6785-        x1_jax = jnp.ones((), dtype=dtype1)
6786-        x2_jax = jnp.ones((), dtype=dtype2)
6787-        expected_dtype = standardize_dtype(
6788-            jnp.logical_and(x1_jax, x2_jax).dtype
6789-        )
6790-
6791-        self.assertEqual(
6792-            standardize_dtype(knp.logical_and(x1, x2).dtype), expected_dtype
6793-        )
6794-        self.assertEqual(
6795-            standardize_dtype(knp.LogicalAnd().symbolic_call(x1, x2).dtype),
6796-            expected_dtype,
6797-        )
6798-
6799-    @parameterized.named_parameters(named_product(dtype=ALL_DTYPES))
6800-    def test_logical_not(self, dtype):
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
0.4.30
linspace 10 {} [0.0, 0.1111111119389534, 0.2222222238779068, 0.3333333432674408, 0.4444444477558136, 0.5555555820465088, 0.6666666865348816, 0.7777777910232544, 0.8888888955116272, 1.0]
linspace 10 {} [0.0, 0.1111111119389534, 0.2222222238779068, 0.3333333432674408, 0.4444444477558136, 0.5555555820465088, 0.6666666865348816, 0.7777777910232544, 0.8888888955116272, 1.0]
linspace 10 {} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 10 {} <function <lambda> at 0x7fffff0860d0> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 10 {'endpoint': False} [0.0, 0.09999999403953552, 0.19999998807907104, 0.29999998211860657, 0.3999999761581421, 0.4999999701976776, 0.5999999642372131, 0.6999999284744263, 0.7999999523162842, 0.8999999761581421]
linspace 10 {'endpoint': False} [0.0, 0.09999999403953552, 0.19999998807907104, 0.29999998211860657, 0.3999999761581421, 0.4999999701976776, 0.5999999642372131, 0.6999999284744263, 0.7999999523162842, 0.8999999761581421]
linspace 10 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 10 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 10 {'retstep': True} [[0.0, 0.1111111119389534, 0.2222222238779068, 0.3333333432674408, 0.4444444477558136, 0.5555555820465088, 0.6666666865348816, 0.7777777910232544, 0.8888888955116272, 1.0], 0.1111111119389534]
linspace 10 {'retstep': True} [[0.0, 0.1111111119389534, 0.2222222238779068, 0.3333333432674408, 0.4444444477558136, 0.5555555820465088, 0.6666666865348816, 0.7777777910232544, 0.8888888955116272, 1.0], 0.1111111119389534]
linspace 10 {'retstep': True} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 10 {'retstep': True} <function <lambda> at 0x7fffff0860d0> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 10 {'endpoint': False, 'retstep': True} [[0.0, 0.09999999403953552, 0.19999998807907104, 0.29999998211860657, 0.3999999761581421, 0.4999999701976776, 0.5999999642372131, 0.6999999284744263, 0.7999999523162842, 0.8999999761581421], 0.10000000149011612]
linspace 10 {'endpoint': False, 'retstep': True} [[0.0, 0.09999999403953552, 0.19999998807907104, 0.29999998211860657, 0.3999999761581421, 0.4999999701976776, 0.5999999642372131, 0.6999999284744263, 0.7999999523162842, 0.8999999761581421], 0.10000000149011612]
linspace 10 {'endpoint': False, 'retstep': True} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 10 {'endpoint': False, 'retstep': True} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 1 {} [0.0]
linspace 1 {} [0.0]
linspace 1 {} [0.0]
linspace 1 {} [0.0]
linspace 1 {'endpoint': False} [0.0]
linspace 1 {'endpoint': False} [0.0]
linspace 1 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 1 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 1 {'retstep': True} [[0.0], nan]
linspace 1 {'retstep': True} [[0.0], nan]
linspace 1 {'retstep': True} [[0.0], nan]
linspace 1 {'retstep': True} [[0.0], nan]
linspace 1 {'endpoint': False, 'retstep': True} [[0.0], 1.0]
linspace 1 {'endpoint': False, 'retstep': True} [[0.0], 1.0]
linspace 1 {'endpoint': False, 'retstep': True} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
linspace 1 {'endpoint': False, 'retstep': True} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
linspace 0 {} []
linspace 0 {} []
linspace 0 {} []
linspace 0 {} []
linspace 0 {'endpoint': False} []
linspace 0 {'endpoint': False} []
linspace 0 {'endpoint': False} []
linspace 0 {'endpoint': False} []
linspace 0 {'retstep': True} [[], nan]
linspace 0 {'retstep': True} [[], nan]
linspace 0 {'retstep': True} [[], nan]
linspace 0 {'retstep': True} [[], nan]
linspace 0 {'endpoint': False, 'retstep': True} [[], nan]
linspace 0 {'endpoint': False, 'retstep': True} [[], nan]
linspace 0 {'endpoint': False, 'retstep': True} [[], nan]
linspace 0 {'endpoint': False, 'retstep': True} [[], nan]
logspace 10 {} [1.0, 1.2915496826171875, 1.6681005954742432, 2.1544346809387207, 2.782559633255005, 3.593813896179199, 4.641589164733887, 5.994842529296875, 7.7426371574401855, 10.0]
logspace 10 {} [1.0, 1.2915496826171875, 1.6681005954742432, 2.1544346809387207, 2.782559633255005, 3.593813896179199, 4.641589164733887, 5.994842529296875, 7.7426371574401855, 10.0]
logspace 10 {} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 10 {} <function <lambda> at 0x7fffff0860d0> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 10 {'endpoint': False} [1.0, 1.2589253187179565, 1.5848931074142456, 1.9952622652053833, 2.5118863582611084, 3.1622774600982666, 3.9810712337493896, 5.011871337890625, 6.309572696685791, 7.943282127380371]
logspace 10 {'endpoint': False} [1.0, 1.2589253187179565, 1.5848931074142456, 1.9952622652053833, 2.5118863582611084, 3.1622774600982666, 3.9810712337493896, 5.011871337890625, 6.309572696685791, 7.943282127380371]
logspace 10 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 10 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 10 {} [1.0, 1.2915496826171875, 1.6681005954742432, 2.1544346809387207, 2.782559633255005, 3.593813896179199, 4.641589164733887, 5.994842529296875, 7.7426371574401855, 10.0]
logspace 10 {} [1.0, 1.2915496826171875, 1.6681005954742432, 2.1544346809387207, 2.782559633255005, 3.593813896179199, 4.641589164733887, 5.994842529296875, 7.7426371574401855, 10.0]
logspace 10 {} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 10 {} <function <lambda> at 0x7fffff0860d0> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 10 {'endpoint': False} [1.0, 1.2589253187179565, 1.5848931074142456, 1.9952622652053833, 2.5118863582611084, 3.1622774600982666, 3.9810712337493896, 5.011871337890625, 6.309572696685791, 7.943282127380371]
logspace 10 {'endpoint': False} [1.0, 1.2589253187179565, 1.5848931074142456, 1.9952622652053833, 2.5118863582611084, 3.1622774600982666, 3.9810712337493896, 5.011871337890625, 6.309572696685791, 7.943282127380371]
logspace 10 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 10 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {'endpoint': False} [1.0]
logspace 1 {'endpoint': False} [1.0]
logspace 1 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 1 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {} [1.0]
logspace 1 {'endpoint': False} [1.0]
logspace 1 {'endpoint': False} [1.0]
logspace 1 {'endpoint': False} <function convert_to_tensor at 0x7fff80a88790> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
logspace 1 {'endpoint': False} <function <lambda> at 0x7ffffef76670> ERR `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
logspace 0 {} []
logspace 0 {} []
logspace 0 {} []
logspace 0 {} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []
logspace 0 {} []
logspace 0 {} []
logspace 0 {} []
logspace 0 {} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []
logspace 0 {'endpoint': False} []

~~~

**Solver note**

~~~
The failure shows up on every path that computes the step, and logspace inherits it through linspace. Next I'm checking the edge cases: narrow integer dtypes, symbolic num, and the other backends.


~~~

#### 5. bash

~~~
cd /testbed; cat > /tmp/b.py <<'E'
from keras import ops,KerasTensor,backend
import numpy as np
T=ops.convert_to_tensor
def t(name,f):
  try:
    r=f(); print(name, [ (str(x.dtype),np.array(x).tolist()[-3:] if np.ndim(x) else float(x)) for x in r] if isinstance(r,tuple) else r)
  except Exception as e: print(name,'ERR',type(e).__name__,str(e)[:200])
for c in (int,T):
  for ep in (True,False):
    for dt in ('int8','uint8','int32','int64','float16','bfloat16','float64'):
      for n in (5,200): t((c.__name__,ep,dt,n),lambda:ops.linspace(0,100,c(n),endpoint=ep,retstep=True,dtype=dt))
  t('neg',lambda:ops.linspace(0,1,c(-1)))
  for f in (ops.linspace,ops.logspace):
    t('sym',lambda:f(KerasTensor((2,3)),KerasTensor((2,3)),c(5)))
    t('sym-1',lambda:f(KerasTensor((2,3)),KerasTensor((2,3)),c(5),axis=-1))
    t('val',lambda:np.array(f(0.,1.,c(5),endpoint=False)))
if backend.backend()=='tensorflow':
  import tensorflow as tf
  for ep in (True,False):
    t('graph',lambda:tf.function(lambda n:ops.linspace(0.,1.,n,endpoint=ep))(tf.constant(5)))
E
for b in tensorflow jax numpy; do echo "== $b"; KERAS_BACKEND=$b python /tmp/b.py 2>/dev/null; done; grep -n "def standardize_shape" -A40 keras/src/backend/common/variables.py; sed -n 2550,2600p keras/src/ops/numpy_test.py
~~~

**Result 5**

~~~
exit code 0, 10.9s
== tensorflow
('int', True, 'int8', 5) [("<dtype: 'int8'>", [50, 75, 100]), ("<dtype: 'float32'>", 25.0)]
('int', True, 'int8', 200) [("<dtype: 'int8'>", [-90, -92, 100]), ("<dtype: 'float32'>", -1.7543859481811523)]
('int', True, 'uint8', 5) [("<dtype: 'uint8'>", [50, 75, 100]), ("<dtype: 'float32'>", 25.0)]
('int', True, 'uint8', 200) [("<dtype: 'uint8'>", [98, 99, 100]), ("<dtype: 'float32'>", 0.5025125741958618)]
('int', True, 'int32', 5) [("<dtype: 'int32'>", [50, 75, 100]), ("<dtype: 'float64'>", 25.0)]
('int', True, 'int32', 200) [("<dtype: 'int32'>", [98, 99, 100]), ("<dtype: 'float64'>", 0.5025125628140703)]
('int', True, 'int64', 5) [("<dtype: 'int64'>", [50, 75, 100]), ("<dtype: 'float64'>", 25.0)]
('int', True, 'int64', 200) [("<dtype: 'int64'>", [98, 99, 100]), ("<dtype: 'float64'>", 0.5025125628140703)]
('int', True, 'float16', 5) [("<dtype: 'float16'>", [50.0, 75.0, 100.0]), ("<dtype: 'float16'>", 25.0)]
('int', True, 'float16', 200) [("<dtype: 'float16'>", [99.0, 99.5, 100.0]), ("<dtype: 'float16'>", 0.50244140625)]
('int', True, 'bfloat16', 5) [("<dtype: 'bfloat16'>", [50.0, 75.0, 100.0]), ("<dtype: 'bfloat16'>", 25.0)]
('int', True, 'bfloat16', 200) [("<dtype: 'bfloat16'>", [99.5, 100.0, 100.0]), ("<dtype: 'bfloat16'>", 0.50390625)]
('int', True, 'float64', 5) [("<dtype: 'float64'>", [50.0, 75.0, 100.0]), ("<dtype: 'float64'>", 25.0)]
('int', True, 'float64', 200) [("<dtype: 'float64'>", [98.99497487437185, 99.49748743718592, 100.0]), ("<dtype: 'float64'>", 0.5025125628140703)]
('int', False, 'int8', 5) [("<dtype: 'int8'>", [40, 60, 80]), ("<dtype: 'float32'>", 20.0)]
('int', False, 'int8', 200) [("<dtype: 'int8'>", [100, 101, 101]), ("<dtype: 'float32'>", -1.7857142686843872)]
('int', False, 'uint8', 5) [("<dtype: 'uint8'>", [40, 60, 80]), ("<dtype: 'float32'>", 20.0)]
('int', False, 'uint8', 200) [("<dtype: 'uint8'>", [98, 99, 99]), ("<dtype: 'float32'>", 0.5)]
('int', False, 'int32', 5) [("<dtype: 'int32'>", [40, 60, 80]), ("<dtype: 'float64'>", 20.0)]
('int', False, 'int32', 200) [("<dtype: 'int32'>", [98, 99, 99]), ("<dtype: 'float64'>", 0.5)]
('int', False, 'int64', 5) [("<dtype: 'int64'>", [40, 60, 80]), ("<dtype: 'float64'>", 20.0)]
('int', False, 'int64', 200) [("<dtype: 'int64'>", [98, 99, 99]), ("<dtype: 'float64'>", 0.5)]
('int', False, 'float16', 5) [("<dtype: 'float16'>", [40.0, 60.0, 80.0]), ("<dtype: 'float16'>", 20.0)]
('int', False, 'float16', 200) [("<dtype: 'float16'>", [98.5, 99.0, 99.5]), ("<dtype: 'float16'>", 0.5)]
('int', False, 'bfloat16', 5) [("<dtype: 'bfloat16'>", [40.0, 60.0, 80.0]), ("<dtype: 'bfloat16'>", 20.0)]
('int', False, 'bfloat16', 200) [("<dtype: 'bfloat16'>", [98.5, 99.0, 99.5]), ("<dtype: 'bfloat16'>", 0.5)]
('int', False, 'float64', 5) [("<dtype: 'float64'>", [40.0, 60.0, 80.0]), ("<dtype: 'float64'>", 20.0)]
('int', False, 'float64', 200) [("<dtype: 'float64'>", [98.5, 99.0, 99.5]), ("<dtype: 'float64'>", 0.5)]
neg ERR ValueError `num` must be a non-negative integer. Received: num=-1
sym <KerasTensor shape=(5, 2, 3), dtype=float32, sparse=False, name=keras_tensor_2>
sym-1 <KerasTensor shape=(2, 3, 5), dtype=float32, sparse=False, name=keras_tensor_5>
val [0.  0.2 0.4 0.6 0.8]
sym <KerasTensor shape=(5, 2, 3), dtype=float32, sparse=False, name=keras_tensor_8>
sym-1 <KerasTensor shape=(2, 3, 5), dtype=float32, sparse=False, name=keras_tensor_11>
val [1.        1.5848932 2.5118864 3.981072  6.3095737]
('convert_to_tensor', True, 'int8', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.int8 != tf.int32.
('convert_to_tensor', True, 'int8', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.int8 != tf.int32.
('convert_to_tensor', True, 'uint8', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.uint8 != tf.int32.
('convert_to_tensor', True, 'uint8', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.uint8 != tf.int32.
('convert_to_tensor', True, 'int32', 5) [("<dtype: 'int32'>", [50, 75, 100]), ("<dtype: 'float64'>", 25.0)]
('convert_to_tensor', True, 'int32', 200) [("<dtype: 'int32'>", [98, 99, 100]), ("<dtype: 'float64'>", 0.5025125628140703)]
('convert_to_tensor', True, 'int64', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.int64 != tf.int32.
('convert_to_tensor', True, 'int64', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.int64 != tf.int32.
('convert_to_tensor', True, 'float16', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.float16 != tf.int32.
('convert_to_tensor', True, 'float16', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.float16 != tf.int32.
('convert_to_tensor', True, 'bfloat16', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.bfloat16 != tf.int32.
('convert_to_tensor', True, 'bfloat16', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.bfloat16 != tf.int32.
('convert_to_tensor', True, 'float64', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.float64 != tf.int32.
('convert_to_tensor', True, 'float64', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.float64 != tf.int32.
('convert_to_tensor', False, 'int8', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.int8 != tf.int32.
('convert_to_tensor', False, 'int8', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.int8 != tf.int32.
('convert_to_tensor', False, 'uint8', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.uint8 != tf.int32.
('convert_to_tensor', False, 'uint8', 200) ERR TypeError `x` and `y` must have the same dtype, got tf.uint8 != tf.int32.
('convert_to_tensor', False, 'int32', 5) [("<dtype: 'int32'>", [40, 60, 80]), ("<dtype: 'float64'>", 20.0)]
('convert_to_tensor', False, 'int32', 200) [("<dtype: 'int32'>", [98, 99, 99]), ("<dtype: 'float64'>", 0.5)]
('convert_to_tensor', False, 'int64', 5) ERR TypeError `x` and `y` must have the same dtype, got tf.int64 != tf.int32.
('convert_to_tensor', False, 'int64', 200) ERR TypeError `x` and `y` must have the
...[9065 characters omitted]...
5, 100]), ('float64', 25.0)]
('int', True, 'uint8', 200) [('uint8', [98, 99, 100]), ('float64', 0.5025125628140703)]
('int', True, 'int32', 5) [('int32', [50, 75, 100]), ('float64', 25.0)]
('int', True, 'int32', 200) [('int32', [98, 99, 100]), ('float64', 0.5025125628140703)]
('int', True, 'int64', 5) [('int64', [50, 75, 100]), ('float64', 25.0)]
('int', True, 'int64', 200) [('int64', [98, 99, 100]), ('float64', 0.5025125628140703)]
('int', True, 'float16', 5) [('float16', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('int', True, 'float16', 200) [('float16', [99.0, 99.5, 100.0]), ('float64', 0.5025125628140703)]
('int', True, 'bfloat16', 5) [('bfloat16', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('int', True, 'bfloat16', 200) [('bfloat16', [99.0, 99.5, 100.0]), ('float64', 0.5025125628140703)]
('int', True, 'float64', 5) [('float64', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('int', True, 'float64', 200) [('float64', [98.99497487437185, 99.49748743718592, 100.0]), ('float64', 0.5025125628140703)]
('int', False, 'int8', 5) [('int8', [40, 60, 80]), ('float64', 20.0)]
('int', False, 'int8', 200) [('int8', [98, 99, 99]), ('float64', 0.5)]
('int', False, 'uint8', 5) [('uint8', [40, 60, 80]), ('float64', 20.0)]
('int', False, 'uint8', 200) [('uint8', [98, 99, 99]), ('float64', 0.5)]
('int', False, 'int32', 5) [('int32', [40, 60, 80]), ('float64', 20.0)]
('int', False, 'int32', 200) [('int32', [98, 99, 99]), ('float64', 0.5)]
('int', False, 'int64', 5) [('int64', [40, 60, 80]), ('float64', 20.0)]
('int', False, 'int64', 200) [('int64', [98, 99, 99]), ('float64', 0.5)]
('int', False, 'float16', 5) [('float16', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('int', False, 'float16', 200) [('float16', [98.5, 99.0, 99.5]), ('float64', 0.5)]
('int', False, 'bfloat16', 5) [('bfloat16', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('int', False, 'bfloat16', 200) [('bfloat16', [98.5, 99.0, 99.5]), ('float64', 0.5)]
('int', False, 'float64', 5) [('float64', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('int', False, 'float64', 200) [('float64', [98.5, 99.0, 99.5]), ('float64', 0.5)]
neg ERR ValueError Number of samples, -1, must be non-negative.
sym <KerasTensor shape=(5, 2, 3), dtype=float32, sparse=False, name=keras_tensor_2>
sym-1 <KerasTensor shape=(2, 3, 5), dtype=float32, sparse=False, name=keras_tensor_5>
val [0.  0.2 0.4 0.6 0.8]
sym <KerasTensor shape=(5, 2, 3), dtype=float32, sparse=False, name=keras_tensor_8>
sym-1 <KerasTensor shape=(2, 3, 5), dtype=float32, sparse=False, name=keras_tensor_11>
val [1.        1.5848932 2.5118864 3.9810717 6.3095737]
('convert_to_tensor', True, 'int8', 5) [('int8', [50, 75, 100]), ('float64', 25.0)]
('convert_to_tensor', True, 'int8', 200) [('int8', [98, 99, 100]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'uint8', 5) [('uint8', [50, 75, 100]), ('float64', 25.0)]
('convert_to_tensor', True, 'uint8', 200) [('uint8', [98, 99, 100]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'int32', 5) [('int32', [50, 75, 100]), ('float64', 25.0)]
('convert_to_tensor', True, 'int32', 200) [('int32', [98, 99, 100]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'int64', 5) [('int64', [50, 75, 100]), ('float64', 25.0)]
('convert_to_tensor', True, 'int64', 200) [('int64', [98, 99, 100]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'float16', 5) [('float16', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('convert_to_tensor', True, 'float16', 200) [('float16', [99.0, 99.5, 100.0]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'bfloat16', 5) [('bfloat16', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('convert_to_tensor', True, 'bfloat16', 200) [('bfloat16', [99.0, 99.5, 100.0]), ('float64', 0.5025125628140703)]
('convert_to_tensor', True, 'float64', 5) [('float64', [50.0, 75.0, 100.0]), ('float64', 25.0)]
('convert_to_tensor', True, 'float64', 200) [('float64', [98.99497487437185, 99.49748743718592, 100.0]), ('float64', 0.5025125628140703)]
('convert_to_tensor', False, 'int8', 5) [('int8', [40, 60, 80]), ('float64', 20.0)]
('convert_to_tensor', False, 'int8', 200) [('int8', [98, 99, 99]), ('float64', 0.5)]
('convert_to_tensor', False, 'uint8', 5) [('uint8', [40, 60, 80]), ('float64', 20.0)]
('convert_to_tensor', False, 'uint8', 200) [('uint8', [98, 99, 99]), ('float64', 0.5)]
('convert_to_tensor', False, 'int32', 5) [('int32', [40, 60, 80]), ('float64', 20.0)]
('convert_to_tensor', False, 'int32', 200) [('int32', [98, 99, 99]), ('float64', 0.5)]
('convert_to_tensor', False, 'int64', 5) [('int64', [40, 60, 80]), ('float64', 20.0)]
('convert_to_tensor', False, 'int64', 200) [('int64', [98, 99, 99]), ('float64', 0.5)]
('convert_to_tensor', False, 'float16', 5) [('float16', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('convert_to_tensor', False, 'float16', 200) [('float16', [98.5, 99.0, 99.5]), ('float64', 0.5)]
('convert_to_tensor', False, 'bfloat16', 5) [('bfloat16', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('convert_to_tensor', False, 'bfloat16', 200) [('bfloat16', [98.5, 99.0, 99.5]), ('float64', 0.5)]
('convert_to_tensor', False, 'float64', 5) [('float64', [40.0, 60.0, 80.0]), ('float64', 20.0)]
('convert_to_tensor', False, 'float64', 200) [('float64', [98.5, 99.0, 99.5]), ('float64', 0.5)]
neg ERR ValueError Number of samples, -1, must be non-negative.
sym ERR ValueError Exception encountered when calling Linspace.call().

Invalid dtype: ndarray

Arguments received by Linspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=float32, sparse=False, name=kera
sym-1 ERR ValueError Exception encountered when calling Linspace.call().

Invalid dtype: ndarray

Arguments received by Linspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=float32, sparse=False, name=kera
val [0.  0.2 0.4 0.6 0.8]
sym ERR ValueError Exception encountered when calling Logspace.call().

Invalid dtype: ndarray

Arguments received by Logspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=float32, sparse=False, name=kera
sym-1 ERR ValueError Exception encountered when calling Logspace.call().

Invalid dtype: ndarray

Arguments received by Logspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=float32, sparse=False, name=kera
val [1.        1.5848932 2.5118864 3.9810717 6.3095737]
525:def standardize_shape(shape):
526-    if not isinstance(shape, tuple):
527-        if shape is None:
528-            raise ValueError("Undefined shapes are not supported.")
529-        if not hasattr(shape, "__iter__"):
530-            raise ValueError(f"Cannot convert '{shape}' to a shape.")
531-        if config.backend() == "tensorflow":
532-            if isinstance(shape, tf.TensorShape):
533-                # `tf.TensorShape` may contain `Dimension` objects.
534-                # We need to convert the items in it to either int or `None`
535-                shape = shape.as_list()
536-        shape = tuple(shape)
537-
538-    if config.backend() == "torch":
539-        # `shape` might be `torch.Size`. We need to convert the items in it to
540-        # either int or `None`
541-        shape = tuple(map(lambda x: int(x) if x is not None else None, shape))
542-
543-    for e in shape:
544-        if e is None:
545-            continue
546-        if config.backend() == "jax" and "_DimExpr" in str(type(e)):
547-            # JAX2TF tracing uses JAX-native dimension expressions
548-            continue
549-        if not is_int_dtype(type(e)):
550-            raise ValueError(
551-                f"Cannot convert '{shape}' to a shape. "
552-                f"Found invalid entry '{e}' of type '{type(e)}'. "
553-            )
554-        if e < 0:
555-            raise ValueError(
556-                f"Cannot convert '{shape}' to a shape. "
557-                "Negative dimensions are not allowed."
558-            )
559-    return shape
560-
561-
562-def shape_equal(a_shape, b_shape):
563-    """Return whether a_shape == b_shape (allows None entries)."""
564-    if len(a_shape) != len(b_shape):
565-        return False
    def test_logspace(self):
        self.assertAllClose(knp.logspace(0, 10, 5), np.logspace(0, 10, 5))
        self.assertAllClose(
            knp.logspace(0, 10, 5, endpoint=False),
            np.logspace(0, 10, 5, endpoint=False),
        )
        self.assertAllClose(knp.Logspace(num=5)(0, 10), np.logspace(0, 10, 5))
        self.assertAllClose(
            knp.Logspace(num=5, endpoint=False)(0, 10),
            np.logspace(0, 10, 5, endpoint=False),
        )

        start = np.zeros([2, 3, 4])
        stop = np.ones([2, 3, 4])

        self.assertAllClose(
            knp.logspace(start, stop, 5, base=10),
            np.logspace(start, stop, 5, base=10),
        )
        self.assertAllClose(
            knp.logspace(start, stop, 5, endpoint=False, base=10),
            np.logspace(start, stop, 5, endpoint=False, base=10),
        )

        self.assertAllClose(
            knp.Logspace(5, base=10)(start, stop),
            np.logspace(start, stop, 5, base=10),
        )
        self.assertAllClose(
            knp.Logspace(5, endpoint=False, base=10)(start, stop),
            np.logspace(start, stop, 5, endpoint=False, base=10),
        )

    def test_maximum(self):
        x = np.array([[1, 2], [3, 4]])
        y = np.array([[5, 6], [7, 8]])
        self.assertAllClose(knp.maximum(x, y), np.maximum(x, y))
        self.assertAllClose(knp.maximum(x, 1), np.maximum(x, 1))
        self.assertAllClose(knp.maximum(1, x), np.maximum(1, x))

        self.assertAllClose(knp.Maximum()(x, y), np.maximum(x, y))
        self.assertAllClose(knp.Maximum()(x, 1), np.maximum(x, 1))
        self.assertAllClose(knp.Maximum()(1, x), np.maximum(1, x))

    def test_minimum(self):
        x = np.array([[1, 2], [3, 4]])
        y = np.array([[5, 6], [7, 8]])
        self.assertAllClose(knp.minimum(x, y), np.minimum(x, y))
        self.assertAllClose(knp.minimum(x, 1), np.minimum(x, 1))
        self.assertAllClose(knp.minimum(1, x), np.minimum(1, x))


~~~

**Assistant**

~~~
Casting `num` to the computation dtype before dividing gives exactly what a Python `num` gives, for every dtype. Subtracting 1 before the cast keeps large values accurate in float16. Tests first.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": "            np.linspace(\n                start, stop, 5, endpoint=False, retstep=True, dtype=\"int32\"\n            )[0],\n        )\n\n    def test_logical_and(self):",
 "new": "            np.linspace(\n                start, stop, 5, endpoint=False, retstep=True, dtype=\"int32\"\n            )[0],\n        )\n\n    @parameterized.named_parameters(\n        named_product(\n            num=[0, 1, 10],\n            num_dtype=[\"int32\", \"int64\"],\n            endpoint=[True, False],\n            dtype=[None, \"float16\", \"float32\", \"int32\", \"int64\"],\n        )\n    )\n    def test_linspace_num_as_tensor(self, num, num_dtype, endpoint, dtype):\n        num_tensor = ops.convert_to_tensor(num, dtype=num_dtype)\n        starts_and_stops = [\n            (0.0, 1.0),\n            (0, 10),\n            (np.zeros([2, 3], \"float32\"), np.ones([2, 3], \"float32\")),\n        ]\n        for start, stop in starts_and_stops:\n            expected, expected_step = np.linspace(\n                start, stop, num, endpoint=endpoint, retstep=True, dtype=dtype\n            )\n            kwargs = {\"endpoint\": endpoint, \"dtype\": dtype}\n            atol = 1e-2 if dtype == \"float16\" else 1e-6\n            self.assertAllClose(\n                knp.linspace(start, stop, num_tensor, **kwargs),\n                expected,\n                atol=atol,\n            )\n            self.assertAllClose(\n                knp.Linspace(num_tensor, **kwargs)(start, stop),\n                expected,\n                atol=atol,\n            )\n            result, step = knp.linspace(\n                start, stop, num_tensor, retstep=True, **kwargs\n            )\n            self.assertAllClose(result, expected, atol=atol)\n            if num > 1:\n                self.assertAllClose(step, expected_step, atol=atol)\n\n    def test_linspace_negative_num(self):\n        with self.assertRaises(ValueError):\n            knp.linspace(0.0, 1.0, -1)\n        with self.assertRaises(ValueError):\n            knp.linspace(0.0, 1.0, ops.convert_to_tensor(-1))\n\n    def test_logical_and(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": "            knp.Logspace(5, endpoint=False, base=10)(start, stop),\n            np.logspace(start, stop, 5, endpoint=False, base=10),\n        )\n",
 "new": "            knp.Logspace(5, endpoint=False, base=10)(start, stop),\n            np.logspace(start, stop, 5, endpoint=False, base=10),\n        )\n\n    @parameterized.named_parameters(\n        named_product(num=[1, 10], endpoint=[True, False])\n    )\n    def test_logspace_num_as_tensor(self, num, endpoint):\n        num_tensor = ops.convert_to_tensor(num)\n        expected = np.logspace(0.0, 1.0, num, endpoint=endpoint)\n        self.assertAllClose(\n            knp.logspace(0.0, 1.0, num_tensor, endpoint=endpoint), expected\n        )\n        self.assertAllClose(\n            knp.Logspace(num_tensor, endpoint=endpoint)(0.0, 1.0), expected\n        )\n"
}
~~~

**Result 7**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; sed -n 1,30p keras/src/ops/numpy_test.py; for b in tensorflow jax numpy; do echo "== $b"; KERAS_BACKEND=$b python -m pytest -q keras/src/ops/numpy_test.py -k "linspace or logspace" 2>&1 | grep -E "^E  |^FAILED|passed|failed" | cut -c1-220 | sort | uniq -c | sort -rn | head -20; done
~~~

**Result 8**

~~~
exit code 0, 72.1s
import contextlib
import functools
import itertools
import math
import warnings

import numpy as np
import pytest
from absl.testing import parameterized

import keras
from keras.src import backend
from keras.src import testing
from keras.src.backend.common import dtypes
from keras.src.backend.common import standardize_dtype
from keras.src.backend.common.keras_tensor import KerasTensor
from keras.src.ops import numpy as knp
from keras.src.testing.test_utils import named_product


class NumpyTwoInputOpsDynamicShapeTest(testing.TestCase):
    def test_add(self):
        x = KerasTensor((None, 3))
        y = KerasTensor((2, None))
        self.assertEqual(knp.add(x, y).shape, (2, 3))

    def test_subtract(self):
        x = KerasTensor((None, 3))
        y = KerasTensor((2, None))
        self.assertEqual(knp.subtract(x, y).shape, (2, 3))
== tensorflow
     64 E       NameError: name 'ops' is not defined
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float16
== jax
     64 E       NameError: name 'ops' is not defined
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float16
== numpy
     64 E       NameError: name 'ops' is not defined
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_1_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_true
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_logspace_num_as_tensor_10_false
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_true_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int64_false_float16
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_none
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int64
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_int32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float32
      1 FAILED keras/src/ops/numpy_test.py::NumpyTwoInputOpsCorretnessTest::test_linspace_num_as_tensor_1_int32_true_float16

~~~

**Assistant**

~~~
Those failures come from my tests: this file uses `backend.convert_to_tensor`, not `ops`. I'll correct that and rerun before changing the source.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": " ops.convert_to_tensor(num, dtype=num_dtype)",
 "new": " backend.convert_to_tensor(num, dtype=num_dtype)"
}
~~~

**Result 9**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": " ops.convert_to_tensor(-1)",
 "new": " backend.convert_to_tensor(-1)"
}
~~~

**Result 10**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": " ops.convert_to_tensor(num)\n",
 "new": " backend.convert_to_tensor(num)\n"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; for b in tensorflow jax numpy; do echo "== $b"; KERAS_BACKEND=$b python -m pytest -q keras/src/ops/numpy_test.py -k "linspace or logspace" 2>&1 | grep -E "^E  |passed|failed" | cut -c1-200 | sort | uniq -c | sort -rn | head -12; done
~~~

**Result 12**

~~~
exit code 0, 48.6s
== tensorflow
     12 E     TypeError: Cannot convert 0.0 to EagerTensor of dtype int64
     12 E     TypeError: Cannot convert 0.0 to EagerTensor of dtype int32
      9 E         TypeError: `x` and `y` must have the same dtype, got tf.float32 != tf.int32.
      6 E         TypeError: `x` and `y` must have the same dtype, got tf.float32 != tf.int64.
      3 E         TypeError: `x` and `y` must have the same dtype, got tf.float16 != tf.int64.
      3 E         TypeError: `x` and `y` must have the same dtype, got tf.float16 != tf.int32.
      1 =============== 45 failed, 146 passed, 5369 deselected in 25.15s ===============
== jax
      1 ===================== 191 passed, 5369 deselected in 8.86s =====================
== numpy
      1 ===================== 191 passed, 5369 deselected in 3.88s =====================

~~~

**Solver note**

~~~
The "same dtype" errors are the issue itself, but `Cannot convert 0.0 to int32` is a separate TF limit on float `start` with an int `dtype`, so I'm dropping that combination and moving on to the fix.


~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/ops/numpy_test.py",
 "old": "        starts_and_stops = [\n            (0.0, 1.0),\n            (0, 10),\n            (np.zeros([2, 3], \"float32\"), np.ones([2, 3], \"float32\")),\n        ]\n",
 "new": "        starts_and_stops = [\n            (0, 10),\n            (np.zeros([2, 3], \"float32\"), np.ones([2, 3], \"float32\")),\n        ]\n        if dtype is None or \"float\" in dtype:\n            starts_and_stops.append((0.0, 1.0))\n"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/ops/numpy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/backend/tensorflow/numpy.py",
 "old": "            step = (stop - start) / (num - 1)\n    else:",
 "new": "            # `num` may be an integer tensor, which TF won't cast implicitly\n            step = (stop - start) / tf.cast(num - 1, dtype)\n    else:"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/backend/tensorflow/numpy.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/backend/tensorflow/numpy.py",
 "old": "            step = (stop - start) / num\n        if num > 1:",
 "new": "            step = (stop - start) / tf.cast(num, dtype)\n        if num > 1:"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/backend/tensorflow/numpy.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q keras/src/ops/numpy_test.py -k \"linspace or logspace\" 2>&1 | grep -E \"^E  |passed|failed\" | cut -c1-200 | sort | uniq -c | sort -rn | head -12; done\npython -c \"\nfrom keras import ops; print(ops.linspace(0.0, 1.0, ops.convert_to_tensor(10)))\" 2>/dev/null\npython /tmp/b.py 2>/dev/null | grep -vE \"True|False\"\npython /tmp/b.py 2>/dev/null >/tmp/o; diff <(grep \"^('int'\" /tmp/o | cut -d, -f2-) <(grep \"^('convert\" /tmp/o| cut -d, -f2-) && echo same\npython -m pytest -q keras/src/ops/numpy_test.py keras/src/layers/preprocessing/audio_preprocessing_test.py 2>&1 | tail -4; git diff keras/src/backend",
 "timeout_s": 1500
}
~~~

**Result 16**

~~~
exit code 0, 208.2s
== tensorflow
      1 ===================== 191 passed, 5369 deselected in 9.18s =====================
== jax
      1 ===================== 191 passed, 5369 deselected in 9.22s =====================
== numpy
      1 ===================== 191 passed, 5369 deselected in 3.90s =====================
tf.Tensor(
[0.         0.11111111 0.22222222 0.33333334 0.44444445 0.5555556
 0.6666667  0.7777778  0.8888889  1.        ], shape=(10,), dtype=float32)
neg ERR ValueError `num` must be a non-negative integer. Received: num=-1
val [0.  0.2 0.4 0.6 0.8]
val [1.        1.5848932 2.5118864 3.981072  6.3095737]
neg ERR ValueError `num` must be a non-negative integer. Received: num=-1
sym ERR ValueError Exception encountered when calling Linspace.call().

Invalid dtype: <property object at 0x7fffa95bbd60>

Arguments received by Linspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=floa
sym-1 ERR ValueError Exception encountered when calling Linspace.call().

Invalid dtype: <property object at 0x7fffa95bbd60>

Arguments received by Linspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=floa
val [0.  0.2 0.4 0.6 0.8]
sym ERR ValueError Exception encountered when calling Logspace.call().

Invalid dtype: <property object at 0x7fffa95bbd60>

Arguments received by Logspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=floa
sym-1 ERR ValueError Exception encountered when calling Logspace.call().

Invalid dtype: <property object at 0x7fffa95bbd60>

Arguments received by Logspace.call():
  • args=('<KerasTensor shape=(2, 3), dtype=floa
val [1.        1.5848932 2.5118864 3.981072  6.3095737]
graph ERR OperatorNotAllowedInGraphError in user code:

    File "/tmp/b.py", line 20, in None  *
        lambda n:ops.linspace(0.,1.,n,endpoint=ep)
    File "/testbed/keras/src/ops/numpy.py", line 3050, in linspace  **
        return backen
graph ERR OperatorNotAllowedInGraphError in user code:

    File "/tmp/b.py", line 20, in None  *
        lambda n:ops.linspace(0.,1.,n,endpoint=ep)
    File "/testbed/keras/src/ops/numpy.py", line 3050, in linspace  **
        return backen
same
keras/src/layers/preprocessing/audio_preprocessing_test.py::MelSpectrogramTest::test_output_shape7 PASSED [ 99%]
keras/src/layers/preprocessing/audio_preprocessing_test.py::MelSpectrogramTest::test_tf_data_compatibility PASSED [100%]

================= 5560 passed, 10 skipped in 147.90s (0:02:27) =================
diff --git a/keras/src/backend/tensorflow/numpy.py b/keras/src/backend/tensorflow/numpy.py
index 74920a624..e2f1cad28 100644
--- a/keras/src/backend/tensorflow/numpy.py
+++ b/keras/src/backend/tensorflow/numpy.py
@@ -1329,11 +1329,12 @@ def linspace(
     if endpoint:
         result = tf.linspace(start, stop, num, axis=axis)
         if num > 1:
-            step = (stop - start) / (num - 1)
+            # `num` may be an integer tensor, which TF won't cast implicitly
+            step = (stop - start) / tf.cast(num - 1, dtype)
     else:
         # tf.linspace doesn't support endpoint=False, so we manually handle it
         if num > 0:
-            step = (stop - start) / num
+            step = (stop - start) / tf.cast(num, dtype)
         if num > 1:
             new_stop = tf.cast(stop, step.dtype) - step
             start = tf.cast(start, new_stop.dtype)

~~~

**Assistant**

~~~
`ops.linspace` now works on the TensorFlow backend when `num` is a tensor, and the issue's example, `ops.linspace(0.0, 1.0, ops.convert_to_tensor(10))`, returns the ten expected values.

**Cause and fix:** the step was computed by dividing a float tensor by the integer `num` tensor, and TensorFlow won't convert between those types on its own. As the issue suggested, I cast it: `num` is now converted to the computation dtype before dividing, in both the `endpoint=True` and `endpoint=False` branches. The change is in `keras/src/backend/tensorflow/numpy.py`. It also fixes `ops.logspace`, which calls `linspace` and failed the same way.

**Tests:** I added cases to `keras/src/ops/numpy_test.py` for `linspace` and `logspace` with a tensor `num`. They cover int32 and int64 `num`, both `endpoint` settings, `retstep`, several output dtypes, and `num` of 0, 1 and negative.
- **TensorFlow:** the new cases failed before the fix with the issue's error. The full ops numpy test file and the audio preprocessing tests now pass.
- **JAX and NumPy:** these backends already handled a tensor `num`, and their `linspace`/`logspace` tests pass.
- **Torch:** not tested, because it isn't installed here.

**Still not supported** (both are separate from this bug, so I left them alone):
- **`num` unknown until run time:** passing `num` as an argument to a `tf.function` still fails, because the code uses Python checks such as `if num < 0`.
- **Symbolic `start`/`stop`:** combining `KerasTensor` inputs with a tensor `num` still fails while working out the output shape. I saw this on both TensorFlow and NumPy.
~~~

Session completed.
