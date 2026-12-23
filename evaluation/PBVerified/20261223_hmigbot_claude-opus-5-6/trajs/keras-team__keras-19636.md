# keras-team__keras-19636

Local evaluation result: resolved.

Submitted patch SHA-256: `180a69457c6cd9c0e346668fc19b0fbb38220c9076f32133afc50f0f81fb0e45`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; grep -rn "autocast\|convert_input_args\|_maybe_convert" keras --include=*.py | grep -v "_test.py" | head -80; ls
~~~

**Result 1**

~~~
exit code 0, 0.2s
880f0cdd6 Fix `ops.ctc_decode` (#19633)
d5c95408c fix(ops): specify NonZero output dtype and add test coverage (#19635)
81c004708 Fix `argpartition` cuda bug in torch (#19634)
keras/src/models/functional.py:170:        self._convert_input_args = False
keras/src/dtype_policies/dtype_policy.py:137:    def convert_input(self, x, autocast, dtype):
keras/src/dtype_policies/dtype_policy.py:141:                autocast
keras/src/dtype_policies/dtype_policy.py:149:                autocast
keras/src/layers/normalization/batch_normalization.py:179:                autocast=False,
keras/src/layers/normalization/batch_normalization.py:189:                autocast=False,
keras/src/layers/normalization/batch_normalization.py:196:            autocast=False,
keras/src/layers/normalization/batch_normalization.py:203:            autocast=False,
keras/src/layers/normalization/layer_normalization.py:145:        self.autocast = False
keras/src/layers/normalization/layer_normalization.py:161:                autocast=False,
keras/src/layers/normalization/layer_normalization.py:174:                autocast=False,
keras/src/layers/core/dense.py:371:            "autocast": False,
keras/src/layers/core/dense.py:378:            "autocast": False,
keras/src/layers/core/embedding.py:101:        self.autocast = False
keras/src/layers/core/einsum_dense.py:457:            "autocast": False,
keras/src/layers/core/einsum_dense.py:464:            "autocast": False,
keras/src/layers/preprocessing/random_flip.py:47:        self._convert_input_args = False
keras/src/layers/preprocessing/category_encoding.py:114:        self._convert_input_args = False
keras/src/layers/preprocessing/random_crop.py:66:        self._convert_input_args = False
keras/src/layers/preprocessing/integer_lookup.py:354:        self._convert_input_args = False
keras/src/layers/preprocessing/hashed_crossing.py:106:        self._convert_input_args = False
keras/src/layers/preprocessing/string_lookup.py:335:        self._convert_input_args = False
keras/src/layers/preprocessing/index_lookup.py:165:        self._convert_input_args = False
keras/src/layers/preprocessing/text_vectorization.py:354:        self._convert_input_args = False
keras/src/layers/preprocessing/tf_data_layer.py:34:            switch_convert_input_args = False
keras/src/layers/preprocessing/tf_data_layer.py:35:            if self._convert_input_args:
keras/src/layers/preprocessing/tf_data_layer.py:36:                self._convert_input_args = False
keras/src/layers/preprocessing/tf_data_layer.py:37:                switch_convert_input_args = True
keras/src/layers/preprocessing/tf_data_layer.py:42:                if switch_convert_input_args:
keras/src/layers/preprocessing/tf_data_layer.py:43:                    self._convert_input_args = True
keras/src/layers/preprocessing/hashing.py:205:        self._convert_input_args = False
keras/src/layers/layer.py:9:- autocasting
keras/src/layers/layer.py:241:        autocast=True,
keras/src/layers/layer.py:270:        self.autocast = autocast
keras/src/layers/layer.py:289:        self._convert_input_args = True
keras/src/layers/layer.py:435:        autocast=True,
keras/src/layers/layer.py:449:            autocast=autocast,
keras/src/layers/layer.py:461:        autocast=True,
keras/src/layers/layer.py:483:            autocast: Boolean, whether to autocast layers variables when
keras/src/layers/layer.py:516:                autocast=autocast,
keras/src/layers/layer.py:733:                x, self.autocast, self.input_dtype
keras/src/layers/layer.py:742:        ) and self._convert_input_args:
keras/src/layers/layer.py:826:                current_scope = backend.get_autocast_scope()
keras/src/layers/layer.py:830:                    if not self.autocast:
keras/src/layers/layer.py:834:                        # dtype, we should not autocast in this case.
keras/src/testing/test_case.py:542:                            if layer.autocast
keras/src/backend/__init__.py:18:from keras.src.backend.common.variables import get_autocast_scope
keras/src/backend/common/__init__.py:5:from keras.src.backend.common.variables import get_autocast_scope
keras/src/backend/common/variables.py:86:        autocast=True,
keras/src/backend/common/variables.py:116:        self._autocast = autocast
keras/src/backend/common/variables.py:193:    def _maybe_autocast(self, value):
keras/src/backend/common/variables.py:194:        autocast_scope = get_autocast_scope()
keras/src/backend/common/variables.py:195:        if self._autocast and autocast_scope is not None:
keras/src/backend/common/variables.py:196:            return autocast_scope.maybe_cast(value)
keras/src/backend/common/variables.py:212:                return self._maybe_autocast(value)
keras/src/backend/common/variables.py:218:            return self._maybe_autocast(
keras/src/backend/common/variables.py:221:        return self._maybe_autocast(self._value)
keras/src/backend/common/variables.py:248:        autocast_scope = get_autocast_scope()
keras/src/backend/common/variables.py:250:            self._autocast
keras/src/backend/common/variables.py:251:            and autocast_scope is not None
keras/src/backend/common/variables.py:254:            return autocast_scope.dtype
keras/src/backend/common/variables.py:584:def get_autocast_scope():
keras/src/backend/common/variables.py:585:    return global_state.get_global_attribute("autocast_scope")
keras/src/backend/common/variables.py:589:    """Context manager that enables the autocasting of float variables.
keras/src/backend/common/variables.py:615:        self.original_scope = get_autocast_scope()
keras/src/backend/common/variables.py:616:        global_state.set_global_attribute("autocast_scope", self)
keras/src/backend/common/variables.py:619:        global_state.set_global_attribute("autocast_scope", self.original_scope)
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
api_gen.py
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
requirements-jax-cuda.txt
requirements-tensorflow-cuda.txt
requirements-torch-cuda.txt
requirements.txt
setup.cfg
setup.py
shell

~~~

#### 2. bash

~~~
cd /testbed && grep -n "autocast\|convert" -r keras/layers/layer_test.py keras/dtype_policies/*_test.py keras/backend/common/*_test.py keras/models/*_test.py; cat keras/dtype_policies/dtype_policy.py; python -c 'import keras; print(keras.__file__, keras.backend.backend())'
~~~

**Result 2**

~~~
exit code 0, 7.5s
/usr/bin/grep: keras/layers/layer_test.py: No such file or directory
/usr/bin/grep: keras/dtype_policies/*_test.py: No such file or directory
/usr/bin/grep: keras/backend/common/*_test.py: No such file or directory
/usr/bin/grep: keras/models/*_test.py: No such file or directory
cat: keras/dtype_policies/dtype_policy.py: No such file or directory
2026-12-23 11:31:40.651133: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:31:41.713471: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow

~~~

#### 3. bash

~~~
cd /testbed && cat keras/src/dtype_policies/dtype_policy.py; sed -n 700,790p keras/src/layers/layer.py; sed -n 570,680p keras/src/backend/common/variables.py; ls keras/src/dtype_policies; git log --oneline -8 -- keras/src/dtype_policies/dtype_policy.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
from keras.src import backend
from keras.src import ops
from keras.src.api_export import keras_export
from keras.src.backend.common import global_state

QUANTIZATION_MODES = ("int8", "float8")


@keras_export(
    [
        "keras.DTypePolicy",
        "keras.dtype_policies.DTypePolicy",
        "keras.mixed_precision.DTypePolicy",  # Legacy
        "keras.mixed_precision.Policy",  # Legacy
    ]
)
class DTypePolicy:
    """A dtype policy for a Keras layer.

    A dtype policy determines a layer's computation and variable dtypes. Each
    layer has a policy. Policies can be passed to the `dtype` argument of layer
    constructors, or a global policy can be set with
    `keras.config.set_dtype_policy`.

    Args:
        name: The policy name, which determines the compute and variable dtypes.
            Can be any dtype name, such as `"float32"` or `"float64"`,
            which causes both the compute and variable dtypes
            will be that dtype.
            Can also be the string `"mixed_float16"` or `"mixed_bfloat16"`,
            which causes the compute dtype to be `float16` or `bfloat16`
            and the variable dtype to be `float32`.

    Typically you only need to interact with dtype policies when using mixed
    precision, which is the use of float16 or bfloat16 for computations and
    float32 for variables. This is why the term `mixed_precision` appears in the
    API name. Mixed precision can be enabled by passing `"mixed_float16"` or
    `"mixed_bfloat16"` to `keras.mixed_precision.set_dtype_policy()`.

    >>> keras.config.set_dtype_policy("mixed_float16")
    >>> layer1 = keras.layers.Dense(10)
    >>> layer1.dtype_policy  # layer1 will automatically use mixed precision
    <DTypePolicy "mixed_float16">
    >>> # Can optionally override layer to use float32
    >>> # instead of mixed precision.
    >>> layer2 = keras.layers.Dense(10, dtype="float32")
    >>> layer2.dtype_policy
    <DTypePolicy "float32">
    >>> # Set policy back to initial float32.
    >>> keras.config.set_dtype_policy('float32')

    In the example above, passing `dtype="float32"` to the layer is
    equivalent to passing
    `dtype=keras.config.DTypePolicy("float32")`.
    In general, passing a dtype policy name to a layer is equivalent
    to passing the corresponding policy, so it is never necessary
    to explicitly construct a `DTypePolicy` object.
    """

    def __new__(cls, name, *args, **kwargs):
        if not isinstance(name, str):
            raise TypeError(
                "'name' must be a string, such as 'mixed_float16'. "
                f"Received: name={name} (of type {type(name)})"
            )
        # For backwards compatibility
        # TODO: We should consider deprecating this behavior
        if cls is __class__:
            if name.startswith(QUANTIZATION_MODES):
                return _get_quantized_dtype_policy_by_str(name)
            return FloatDTypePolicy(name)
        return super().__new__(cls)

    def __getnewargs__(self):
        # To support `copy`, `deepcopy` and `pickle`
        return (self._name,)

    def __init__(self, name):
        self._name = name
        self._compute_dtype = backend.floatx()
        self._variable_dtype = backend.floatx()

    def _parse_name(self, name):
        """Parses a `DTypePolicy` name into a compute and variable dtype.

        Args:
            name: The name of the policy.

        Returns:
            The `(compute_dtype, variable_dtype)` pair.
        """
        raise NotImplementedError

    @property
    def variable_dtype(self):
        """The variable dtype of this policy.

        This is the dtype layers will create their variables in, unless a layer
        explicitly chooses a different dtype. If this is different than
        `DTypePolicy.compute_dtype`, Layers will cast variables to
        the compute dtype to avoid type errors.

        Variable regularizers are run in the variable dtype, not the compute
        dtype.

        Returns:
            The variable dtype of this policy, as a string.
        """
        return self._variable_dtype

    @property
    def compute_dtype(self):
        """The compute dtype of this policy.

        This is the dtype layers will do their computations in. Typically layers
        output tensors with the compute dtype as well.

        Note that even if the compute dtype is float16 or bfloat16, hardware
        devices may not do individual adds, multiplies, and other fundamental
        operations in float16 or bfloat16, but instead may do some of them in
        float32 for numeric stability. The compute dtype is the dtype of the
        inputs and outputs of the ops that the layer executes.
        Internally, many ops will do certain internal calculations in
        float32 or some other device-internal intermediate format with higher
        precision than float16/bfloat16, to increase numeric stability.

        Returns:
            The compute dtype of this policy, as a string.
        """
        return self._compute_dtype

    @property
    def name(self):
        """Returns the name of this policy."""
        return self._name

    def convert_input(self, x, autocast, dtype):
        dtype = backend.standardize_dtype(dtype)
        if backend.is_tensor(x):
            if (
                autocast
                and backend.is_float_dtype(x.dtype)
                and x.dtype != dtype
            ):
                x = backend.cast(x, dtype=dtype)
            return x
        elif backend.is_keras_tensor(x):
            if (
                autocast
                and backend.is_float_dtype(x.dtype)
                and x.dtype != dtype
            ):
                x.dtype = dtype
            return x
        elif hasattr(x, "__array__"):
            return ops.convert_to_tensor(x, dtype=dtype)
        return x

    def get_config(self):
        return {"name": self.name}

    @classmethod
    def from_config(cls, config):
        return cls(**confi
...[1782 characters omitted]...
rror(error_msg)
        if from_name == "mixed_float16" and mode != "int8":
            return mode, "float16", "float32"
        elif from_name == "mixed_bfloat16":
            return mode, "bfloat16", "float32"
        try:
            dtype = backend.standardize_dtype(from_name)
            if dtype == "float16" and mode == "int8":
                raise ValueError
            return mode, dtype, dtype
        except ValueError:
            raise ValueError(error_msg)

    @property
    def quantization_mode(self):
        """The quantization mode of this policy.

        Returns:
            The quantization mode of this policy, as a string.
        """
        return self._quantization_mode

    def __repr__(self):
        return f'<QuantizedDTypePolicy "{self._name}">'

    def _get_all_valid_policies(self):
        valid_float_policies = [
            "float32",
            "float16",
            "bfloat16",
            "mixed_float16",
            "mixed_bfloat16",
        ]
        valid_policies = [
            f"{mode}_from_{policy}"
            for mode in ("int8",)
            for policy in valid_float_policies
        ]
        # Remove invalid policies
        valid_policies.remove("int8_from_float16")
        valid_policies.remove("int8_from_mixed_float16")
        return valid_policies


@keras_export("keras.dtype_policies.QuantizedFloat8DTypePolicy")
class QuantizedFloat8DTypePolicy(QuantizedDTypePolicy):
    def __init__(self, name, amax_history_length=1024):
        super().__init__(name)
        if not isinstance(amax_history_length, int):
            raise TypeError(
                "`amax_history_length` must be an integer. "
                f"Received: amax_history_length={amax_history_length}"
            )
        self._amax_history_length = amax_history_length

    @property
    def amax_history_length(self):
        """The length of the amax history window.

        This property is used for scaling factor computation in float8 training.
        """
        return self._amax_history_length

    def __repr__(self):
        return f'<QuantizedFloat8DTypePolicy "{self._name}">'

    def _get_all_valid_policies(self):
        valid_float_policies = [
            "float32",
            "float16",
            "bfloat16",
            "mixed_float16",
            "mixed_bfloat16",
        ]
        valid_policies = [
            f"{mode}_from_{policy}"
            for mode in ("float8")
            for policy in valid_float_policies
        ]
        return valid_policies

    def get_config(self):
        config = super().get_config()
        config.update({"amax_history_length": self.amax_history_length})
        return config


@keras_export(
    [
        "keras.config.set_dtype_policy",
        "keras.mixed_precision.set_dtype_policy",  # Legacy
        "keras.mixed_precision.set_global_policy",  # Legacy
    ]
)
def set_dtype_policy(policy):
    """Sets the default dtype policy globally.

    Example:

    >>> keras.config.set_dtype_policy("mixed_float16")
    """
    if not isinstance(policy, DTypePolicy):
        if isinstance(policy, str):
            if policy.startswith(QUANTIZATION_MODES):
                policy = _get_quantized_dtype_policy_by_str(policy)
            else:
                policy = FloatDTypePolicy(policy)
        else:
            raise ValueError(
                "Invalid `policy` argument. "
                "Expected the string name of a policy "
                "(such as 'mixed_float16') or a `DTypePolicy` "
                f"instance. Received: policy={policy} "
                f"(of type {type(policy)})"
            )
    global_state.set_global_attribute("dtype_policy", policy)


@keras_export(
    [
        "keras.config.dtype_policy",
        "keras.mixed_precision.dtype_policy",  # Legacy
        "keras.mixed_precision.global_policy",  # Legacy
    ]
)
def dtype_policy():
    """Returns the current default dtype policy object."""
    policy = global_state.get_global_attribute("dtype_policy", None)
    if policy is None:
        policy = FloatDTypePolicy(backend.floatx())
        set_dtype_policy(policy)
    return policy


def _get_quantized_dtype_policy_by_str(policy):
    if not isinstance(policy, str):
        raise TypeError(f"`policy` must be a string. Received: policy={policy}")
    if not policy.startswith(QUANTIZATION_MODES):
        raise ValueError(
            "`policy` is incompatible with the current supported quantization."
        )
    if policy.startswith("int8"):
        return QuantizedDTypePolicy(policy)
    elif policy.startswith("float8"):
        return QuantizedFloat8DTypePolicy(policy)
    else:
        raise NotImplementedError

    @property
    def variable_dtype(self):
        """The dtype of the state (weights) of the layer."""
        return self.dtype_policy.variable_dtype

    @property
    def input_dtype(self):
        """The dtype layer inputs should be converted to."""
        return self.dtype_policy.compute_dtype

    @property
    def supports_masking(self):
        """Whether this layer supports computing a mask using `compute_mask`."""
        return self._supports_masking

    @supports_masking.setter
    def supports_masking(self, value):
        self._supports_masking = value

    @utils.default
    def compute_mask(self, inputs, previous_mask):
        return previous_mask

    @traceback_utils.filter_traceback
    def __call__(self, *args, **kwargs):
        self._check_super_called()
        self._called = True

        #####################################
        # 1. Convert any array arguments to tensors of correct dtype.
        def maybe_convert(x):
            return self.dtype_policy.convert_input(
                x, self.autocast, self.input_dtype
            )

        # Used to avoid expensive `tree` operations in the most common case.
        if (
            kwargs
            or len(args) != 1
            or not backend.is_tensor(args[0])
            or backend.standardize_dtype(args[0].dtype) != self.input_dtype
        ) and self._convert_input_args:
            args = tree.map_structure(maybe_convert, args)
            kwargs = tree.map_structure(maybe_convert, kwargs)

        ##########################################################
        # 2. Enforce that only tensors can be passed positionally.
        if not self._allow_non_tensor_positional_args:
            for arg in tree.flatten(args):
                if not isinstance(arg, KerasTensor) and not backend.is_tensor(
                    arg
                ):
                    raise ValueError(
                        "Only input tensors may be passed as "
                        "positional arguments. The following argument value "
                        f"should be passed as a keyword argument: {arg} "
                        f"(of type {type(arg)})"
                    )

        # Caches info about `call()` signature, args, kwargs.
        call_spec = CallSpec(self._call_signature, args, kwargs)

        ############################################
        # 3. Check input spec for 1st positional arg.
        # TODO: consider extending this to all args and kwargs.
        self._assert_input_compatibility(call_spec.first_arg)

        ################
        # 4. Call build
        with self._open_name_scope():
            self._maybe_build(call_spec)

        ##########################
        # 5. Infer training value
        # Training phase for `Layer.call` is set via (in order of priority):
        # (1) The `training` argument passed to this `Layer.call`, if not None
        # (2) The training argument of an outer `Layer.call`.
        # (4) Any non-None default value for `training` in the call signature
        # (5) False (treating the layer as if it's in inference)

        # Maintains info about the `Layer.call` stack
        # across nested calls.
        call_context = self._get_call_context()

        # This is the value explicitly passed by the user
        training = call_spec.user_arguments_dict.get("training", None)
        if training is None:
            # Wasn't passed explicitly: use context value
            training = call_context.training
            if training is None:


@keras_export("keras.backend.is_float_dtype")
def is_float_dtype(dtype):
    dtype = standardize_dtype(dtype)
    return dtype.startswith("float") or dtype.startswith("bfloat")


@keras_export("keras.backend.is_int_dtype")
def is_int_dtype(dtype):
    dtype = standardize_dtype(dtype)
    return dtype.startswith("int") or dtype.startswith("uint")


def get_autocast_scope():
    return global_state.get_global_attribute("autocast_scope")


class AutocastScope:
    """Context manager that enables the autocasting of float variables.

    Under this context manager, float `KerasVariables`s will be cast to `dtype`
    (note that `dtype` must also be float).
    """

    def __init__(self, dtype):
        if dtype is not None:
            dtype = standardize_dtype(dtype)
            if not is_float_dtype(dtype):
                raise ValueError(
                    "`AutocastScope` can only be used with "
                    "a floating-point target dtype, such as 'float16'. "
                    f"Received: dtype={dtype}"
                )
        self.dtype = dtype
        self.original_scope = None

    def maybe_cast(self, value):
        from keras.src import backend

        if self.dtype is not None and is_float_dtype(value.dtype):
            return backend.cast(value, dtype=self.dtype)
        return value

    def __enter__(self):
        self.original_scope = get_autocast_scope()
        global_state.set_global_attribute("autocast_scope", self)

    def __exit__(self, *args, **kwargs):
        global_state.set_global_attribute("autocast_scope", self.original_scope)
__init__.py
__pycache__
dtype_policy.py
dtype_policy_test.py
3afc089aa Fix the apis of `dtype_polices` (#19580)
9fd057bfd Update APIs
1937d487b Generate API (#19530)

~~~

#### 4. bash

~~~
cd /testbed && cat keras/src/dtype_policies/dtype_policy_test.py; grep -n "autocast\|convert_input\|numpy\|np\.\|def test" keras/src/layers/layer_test.py; grep -rn "is_float_dtype\|convert_input(" keras/src --include=*.py; git log --oneline -S"def convert_input" -- keras
~~~

#### 5. bash

~~~
cd /testbed && cat keras/src/layers/preprocessing/tf_data_layer.py; for b in tensorflow jax torch numpy; do echo "== $b"; grep -n -A45 "^def convert_to_tensor" keras/src/backend/$b/core.py; grep -n -A8 "^def is_tensor" keras/src/backend/$b/core.py; done; pip list 2>/dev/null | grep -i "torch\|jax\|tensorflow\|numpy"
~~~

**Result 4**

~~~
exit code 0, 1.7s
from absl.testing import parameterized

from keras.src.dtype_policies import deserialize
from keras.src.dtype_policies import get
from keras.src.dtype_policies import serialize
from keras.src.dtype_policies.dtype_policy import DTypePolicy
from keras.src.dtype_policies.dtype_policy import FloatDTypePolicy
from keras.src.dtype_policies.dtype_policy import QuantizedDTypePolicy
from keras.src.dtype_policies.dtype_policy import QuantizedFloat8DTypePolicy
from keras.src.dtype_policies.dtype_policy import dtype_policy
from keras.src.dtype_policies.dtype_policy import set_dtype_policy
from keras.src.testing import test_case


class DTypePolicyTest(test_case.TestCase):
    def test_initialization_valid_name(self):
        """Test initialization with a valid name."""
        policy = DTypePolicy("mixed_float16")
        self.assertEqual(policy.compute_dtype, "float16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_initialization_invalid_name(self):
        """Test initialization with an invalid name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            DTypePolicy("invalid_name")

    def test_initialization_non_string_name(self):
        """Test initialization with a non-string name."""
        with self.assertRaisesRegex(TypeError, "'name' must be a string"):
            DTypePolicy(123)

    def test_properties_mixed_float16(self):
        """Test properties for 'mixed_float16'."""
        policy = DTypePolicy("mixed_float16")
        self.assertEqual(policy.compute_dtype, "float16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_properties_mixed_bfloat16(self):
        """Test properties for 'mixed_bfloat16'."""
        policy = DTypePolicy("mixed_bfloat16")
        self.assertEqual(policy.compute_dtype, "bfloat16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_initialization_with_invalid_name_behaviour(self):
        """Test initialization behavior with an invalid name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            DTypePolicy("invalid_name")

    def test_properties(self):
        """Test variable_dtype, compute_dtype, and name properties."""
        policy = DTypePolicy("mixed_float16")
        self.assertEqual(policy.variable_dtype, "float32")
        self.assertEqual(policy.compute_dtype, "float16")
        self.assertEqual(policy.name, "mixed_float16")

    def test_repr(self):
        """Test __repr__ method."""
        policy = DTypePolicy("mixed_float16")
        self.assertEqual(repr(policy), '<FloatDTypePolicy "mixed_float16">')

    def test_get_config_from_config(self):
        """Test get_config and from_config methods."""
        policy = DTypePolicy("mixed_float16")
        config = policy.get_config()
        self.assertEqual(config, {"name": "mixed_float16"})

        new_policy = DTypePolicy.from_config(config)
        self.assertEqual(new_policy.name, "mixed_float16")

    def test_python_serialization(self):
        """Test builtin serialization methods."""
        import copy
        import pickle

        policy = DTypePolicy("mixed_float16")

        # copy.deepcopy
        copied_policy = copy.deepcopy(policy)
        self.assertEqual(
            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
        )
        # copy.copy
        copied_policy = copy.copy(policy)
        self.assertEqual(
            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
        )
        # pickle
        temp_dir = self.get_temp_dir()
        with open(f"{temp_dir}/policy.pickle", "wb") as f:
            pickle.dump(policy, f)
        with open(f"{temp_dir}/policy.pickle", "rb") as f:
            copied_policy = pickle.load(f)
        self.assertEqual(
            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
        )

    def test_serialization(self):
        policy = DTypePolicy("mixed_float16")
        config = serialize(policy)
        reloaded_policy = deserialize(config)
        self.assertEqual(policy.name, reloaded_policy.name)

        # Test `dtype_policies.get`
        reloaded_policy = get(config)
        self.assertEqual(policy.name, reloaded_policy.name)


class FloatDTypePolicyTest(test_case.TestCase):
    def test_initialization_valid_name(self):
        """Test initialization with a valid name."""
        policy = FloatDTypePolicy("mixed_float16")
        self.assertEqual(policy.compute_dtype, "float16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_initialization_invalid_name(self):
        """Test initialization with an invalid name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("invalid_name")

    def test_initialization_non_string_name(self):
        """Test initialization with a non-string name."""
        with self.assertRaisesRegex(TypeError, "'name' must be a string"):
            FloatDTypePolicy(123)

    def test_properties_mixed_float16(self):
        """Test properties for 'mixed_float16'."""
        policy = FloatDTypePolicy("mixed_float16")
        self.assertEqual(policy.compute_dtype, "float16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_properties_mixed_bfloat16(self):
        """Test properties for 'mixed_bfloat16'."""
        policy = FloatDTypePolicy("mixed_bfloat16")
        self.assertEqual(policy.compute_dtype, "bfloat16")
        self.assertEqual(policy.variable_dtype, "float32")

    def test_initialization_with_invalid_name_behaviour(self):
        """Test initialization behavior with an invalid name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("invalid_name")

    def test_properties(self):
        """Test variable_dtype, compute_dtype, and name properties."""
        policy = FloatDTypePolicy("mixed_float16")
        self.assertEqual(policy.variable_dtype, "float32")
        self.assertEqual(policy.compute_
...[8720 characters omitted]...
antized_dtype_policy_by_str("float7")


class DTypePolicyGlobalFunctionsTest(test_case.TestCase):
    def setUp(self):
        """Reset the global dtype policy before each test."""
        set_dtype_policy("float32")

    def test_set_dtype_policy_valid_string(self):
        """Test set_dtype_policy with a valid string."""
        set_dtype_policy("mixed_float16")
        policy = dtype_policy()
        self.assertEqual(policy.name, "mixed_float16")

    def test_set_dtype_policy_valid_string_quantized(self):
        """Test set_dtype_policy with a valid string."""
        set_dtype_policy("int8_from_mixed_bfloat16")
        policy = dtype_policy()
        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")

    def test_set_dtype_policy_valid_policy(self):
        """Test set_dtype_policy with a valid FloatDTypePolicy object."""
        policy_obj = FloatDTypePolicy("mixed_float16")
        set_dtype_policy(policy_obj)
        policy = dtype_policy()
        self.assertEqual(policy.name, "mixed_float16")

    def test_set_dtype_policy_valid_policy_quantized(self):
        """Test set_dtype_policy with a valid FloatDTypePolicy object."""
        policy_obj = QuantizedDTypePolicy("int8_from_mixed_bfloat16")
        set_dtype_policy(policy_obj)
        policy = dtype_policy()
        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")

    def test_set_dtype_policy_invalid(self):
        """Test set_dtype_policy with an invalid input."""
        with self.assertRaisesRegex(ValueError, "Invalid `policy` argument"):
            set_dtype_policy(12345)

    def test_dtype_policy_default(self):
        """Test dtype_policy default value."""
        policy = dtype_policy()
        self.assertEqual(policy.name, "float32")


class FloatDTypePolicyEdgeCasesTest(test_case.TestCase):
    def test_empty_name(self):
        """Test initialization with an empty name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("")

    def test_special_character_name(self):
        """Test initialization with special characters in the name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("@mixed_float16!")

    def test_very_long_name(self):
        """Test initialization with a very long name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("mixed_float16" * 100)

    def test_almost_valid_name(self):
        """Test initialization with a name close to a valid one."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            FloatDTypePolicy("mixed_float15")


class QuantizedDTypePolicyEdgeCasesTest(test_case.TestCase):
    def test_empty_name(self):
        """Test initialization with an empty name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            QuantizedDTypePolicy("")

    def test_special_character_name(self):
        """Test initialization with special characters in the name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            QuantizedDTypePolicy("@int8_from_mixed_bfloat16!")

    def test_very_long_name(self):
        """Test initialization with a very long name."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            QuantizedDTypePolicy("int8_from_mixed_bfloat16" * 100)

    def test_almost_valid_name(self):
        """Test initialization with a name close to a valid one."""
        with self.assertRaisesRegex(ValueError, "Cannot convert"):
            QuantizedDTypePolicy("int7_from_mixed_bfloat16")


class DTypePolicyGlobalFunctionsEdgeCasesTest(test_case.TestCase):
    def setUp(self):
        """Reset the global dtype policy before each test."""
        set_dtype_policy("float32")

    def test_set_policy_multiple_times(self):
        """Test setting the policy multiple times in a row."""
        set_dtype_policy("mixed_float16")
        policy = dtype_policy()
        self.assertEqual(policy.name, "mixed_float16")

        set_dtype_policy("float32")
        policy = dtype_policy()
        self.assertEqual(policy.name, "float32")

    def test_set_policy_none(self):
        """Test setting the policy to None."""
        with self.assertRaisesRegex(ValueError, "Invalid `policy` argument"):
            set_dtype_policy(None)
3:import numpy as np
17:    def test_compute_output_spec(self):
126:    def test_positional_arg_error(self):
142:    def test_rng_seed_tracking(self):
154:        layer(np.ones((3, 4)))
177:        layer(np.ones((3, 4)))
181:    def test_layer_tracking(self):
214:        layer(np.zeros((1, 3)))
220:        layer(np.zeros((1, 3)))
226:        layer(np.zeros((1, 3)))
230:    def test_metric_tracking(self):
279:    def test_build_on_call(self):
309:    def test_activity_regularization(self):
315:        layer(np.ones((1,)))
320:        layer(np.ones((1,)))
330:    def test_add_loss(self):
337:        layer(np.ones((1,)))
343:        layer(np.ones((1,)))
349:        model(np.ones((1,)))
355:        model(np.ones((1,)))
359:    def test_training_arg_value_resolution(self):
372:        x = np.ones((4, 4))
388:        x = np.ones((4, 4))
406:        x = np.ones((4, 4))
416:        x = np.ones((4, 4))
433:    def test_mixed_precision(self):
434:        x = np.ones((4, 4))
453:    def test_autocast(self):
469:                # Should not autocast.
485:                # Should not autocast.
489:        # A layer that is explicitly mixed precision but with autocast=False
498:                    autocast=False,
503:                # Should not autocast `self.v`.
522:                # Should autocast.
529:        y = layer(np.array(0.0))
533:        backend.backend() == "numpy",
536:    def test_masking(self):
547:        x = backend.numpy.ones((4, 4))
548:        x._keras_mask = backend.numpy.ones((4,))
551:        layer(backend.numpy.ones((4, 4)), mask=backend.numpy.ones((4,)))
566:        x1 = backend.numpy.ones((4, 4))
567:        x1._keras_mask = backend.numpy.ones((4,))
568:        x2 = backend.numpy.ones((4, 4))
569:        x2._keras_mask = backend.numpy.ones((4,))
573:            [backend.numpy.ones((4, 4)), backend.numpy.ones((4, 4))],
574:            mask=[backend.numpy.ones((4,)), backend.numpy.ones((4,))],
604:        x1_1 = backend.numpy.ones((4, 4))
605:        x1_1._keras_mask = backend.numpy.ones((4,))
606:        x1_2 = backend.numpy.ones((4, 4))
607:        x1_2._keras_mask = backend.numpy.ones((4,))
608:        x2 = backend.numpy.ones((4, 4))
609:        x2._keras_mask = backend.numpy.ones((4,))
613:    def test_stateless_call(self):
640:        data = np.random.random((3, 4))
683:    def test_trainable_setting(self):
755:    def test_build_signature_errors(self):
796:        foo = backend.numpy.ones((4, 1))
797:        bar = backend.numpy.ones((4, 2))
798:        baz = backend.numpy.ones((4, 3))
830:    def test_training_arg_not_specified(self):
845:    def test_tracker_locking(self):
856:            layer(np.random.random((3, 2)))
858:    def test_init_after_state_tracking(self):
862:                self.w = backend.Variable(np.random.random((2,)))
868:    def test_add_weight_defaults(self):
886:        self.assertAllClose(backend.convert_to_numpy(layer.w2), 0)
890:        self.assertAllClose(backend.convert_to_numpy(layer.w3), False)
895:            backend.convert_to_numpy(layer.w4), np.zeros((2, 2))
900:        self.assertAllClose(backend.convert_to_numpy(layer.w5), np.ones((2, 2)))
902:    def test_remove_weight(self):
930:    def test_trainable_init_arg(self):
951:    def test_dtype_policy_setter(self):
964:    def test_pickle_layer(self):
keras/src/random/random.py:106:    if dtype and not backend.is_float_dtype(dtype):
keras/src/dtype_policies/dtype_policy.py:137:    def convert_input(self, x, autocast, dtype):
keras/src/dtype_policies/dtype_policy.py:142:                and backend.is_float_dtype(x.dtype)
keras/src/dtype_policies/dtype_policy.py:150:                and backend.is_float_dtype(x.dtype)
keras/src/trainers/data_adapters/array_slicing.py:414:                and backend.is_float_dtype(dtype)
keras/src/layers/preprocessing/feature_space.py:692:    def _convert_input(self, x):
keras/src/layers/preprocessing/feature_space.py:709:        data = {key: self._convert_input(value) for key, value in data.items()}
keras/src/layers/preprocessing/feature_space.py:724:                lambda x: self._convert_input(x), preprocessed_data
keras/src/layers/preprocessing/feature_space.py:729:                lambda x: self._convert_input(x), crossed_data
keras/src/layers/layer.py:732:            return self.dtype_policy.convert_input(
keras/src/layers/layer.py:832:                    elif not backend.is_float_dtype(self.compute_dtype):
keras/src/testing/test_case.py:13:from keras.src.backend.common import is_float_dtype
keras/src/testing/test_case.py:543:                            and backend.is_float_dtype(spec.dtype)
keras/src/testing/test_case.py:562:                    if is_float_dtype(dtype):
keras/src/backend/__init__.py:19:from keras.src.backend.common.variables import is_float_dtype
keras/src/backend/common/__init__.py:6:from keras.src.backend.common.variables import is_float_dtype
keras/src/backend/common/variables.py:252:            and is_float_dtype(self._dtype)
keras/src/backend/common/variables.py:572:@keras_export("keras.backend.is_float_dtype")
keras/src/backend/common/variables.py:573:def is_float_dtype(dtype):
keras/src/backend/common/variables.py:598:            if not is_float_dtype(dtype):
keras/src/backend/common/variables.py:610:        if self.dtype is not None and is_float_dtype(value.dtype):
ca179cf1d Update `DTypePolicy` and add support for hardware-accelerated int8 `ops.matmul` (#19137)
ac9aadc47 Clearing existing files
af76a1a39 Revert image KPLs back to pre-KerasCV state to resolve performance regression.
4fd825ddf Initial commit for tensorflow/python/keras to Github project keras-team/keras.

~~~

**Result 5**

~~~
exit code 0, 1.1s
import keras.src.backend
from keras.src import tree
from keras.src.layers.layer import Layer
from keras.src.random.seed_generator import SeedGenerator
from keras.src.utils import backend_utils
from keras.src.utils import tracking


class TFDataLayer(Layer):
    """Layer that can safely used in a tf.data pipeline.

    The `call()` method must solely rely on `self.backend` ops.

    Only supports a single input tensor argument.
    """

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.backend = backend_utils.DynamicBackend()
        self._allow_non_tensor_positional_args = True

    def __call__(self, inputs, **kwargs):
        if backend_utils.in_tf_graph() and not isinstance(
            inputs, keras.KerasTensor
        ):
            # We're in a TF graph, e.g. a tf.data pipeline.
            self.backend.set_backend("tensorflow")
            inputs = tree.map_structure(
                lambda x: self.backend.convert_to_tensor(
                    x, dtype=self.compute_dtype
                ),
                inputs,
            )
            switch_convert_input_args = False
            if self._convert_input_args:
                self._convert_input_args = False
                switch_convert_input_args = True
            try:
                outputs = super().__call__(inputs, **kwargs)
            finally:
                self.backend.reset()
                if switch_convert_input_args:
                    self._convert_input_args = True
            return outputs
        return super().__call__(inputs, **kwargs)

    @tracking.no_automatic_dependency_tracking
    def _get_seed_generator(self, backend=None):
        if backend is None or backend == keras.backend.backend():
            return self.generator
        if not hasattr(self, "_backend_generators"):
            self._backend_generators = {}
        if backend in self._backend_generators:
            return self._backend_generators[backend]
        seed_generator = SeedGenerator(self.seed, backend=self.backend)
        self._backend_generators[backend] = seed_generator
        return seed_generator
== tensorflow
102:def convert_to_tensor(x, dtype=None, sparse=None):
103-    if isinstance(x, tf.SparseTensor) and sparse is not None and not sparse:
104-        x = sparse_to_dense(x)
105-    if dtype is not None:
106-        dtype = standardize_dtype(dtype)
107-    if not tf.is_tensor(x):
108-        if dtype == "bool":
109-            # TensorFlow boolean conversion is stricter than other backends.
110-            # It does not allow ints. We convert without dtype and cast instead.
111-            x = tf.convert_to_tensor(x)
112-            return tf.cast(x, dtype)
113-        return tf.convert_to_tensor(x, dtype=dtype)
114-    elif dtype is not None and not x.dtype == dtype:
115-        if isinstance(x, tf.SparseTensor):
116-            x_shape = x.shape
117-            x = tf.cast(x, dtype)
118-            x.set_shape(x_shape)
119-            return x
120-        return tf.cast(x, dtype=dtype)
121-    return x
122-
123-
124-def convert_to_numpy(x):
125-    if isinstance(x, tf.SparseTensor):
126-        x = sparse_to_dense(x)
127-    elif isinstance(x, tf.IndexedSlices):
128-        x = tf.convert_to_tensor(x)
129-    elif isinstance(x, tf.RaggedTensor):
130-        x = x.to_tensor()
131-    return np.asarray(x)
132-
133-
134-def is_tensor(x):
135-    return tf.is_tensor(x)
136-
137-
138-def shape(x):
139-    """Always return a tuple shape.
140-
141-    `tf.shape` will return a `tf.Tensor`, which differs from the tuple return
142-    type on the torch and jax backends. We write our own method instead which
143-    always returns a tuple, with integer values when the shape is known, and
144-    tensor values when the shape is unknown (this is tf specific, as dynamic
145-    shapes do not apply in other backends).
146-    """
147-    if isinstance(x, KerasTensor):
134:def is_tensor(x):
135-    return tf.is_tensor(x)
136-
137-
138-def shape(x):
139-    """Always return a tuple shape.
140-
141-    `tf.shape` will return a `tf.Tensor`, which differs from the tuple return
142-    type on the torch and jax backends. We write our own method instead which
== jax
47:def convert_to_tensor(x, dtype=None, sparse=True):
48-    if dtype is not None:
49-        dtype = standardize_dtype(dtype)
50-    if isinstance(x, (jnp.ndarray, jax.Array)) and (
51-        dtype is None or x.dtype == dtype
52-    ):
53-        # Skip the conversion early if the instance is already a JAX array.
54-        # This is important in the multi-process context since jax.array(x) for
55-        # an existing distributed jax array will raise error.
56-        return x
57-
58-    if isinstance(x, Variable):
59-        if dtype is not None and x.dtype != dtype:
60-            return x.value.astype(dtype)
61-        return x.value
62-
63-    if isinstance(x, jax_sparse.JAXSparse):
64-        if sparse is not None and not sparse:
65-            x = x.todense()
66-        elif dtype is not None and x.dtype != dtype:
67-            return x.astype(dtype)
68-        else:
69-            return x
70-
71-    if not is_tensor(x) and standardize_dtype(dtype) == "bfloat16":
72-        # Can't create bfloat16 arrays on the fly (e.g. from a h5 Dataset).
73-        # Instead we convert "as is" (to stored dtype) and cast.
74-        return jnp.asarray(x).astype(dtype)
75-    return jnp.asarray(x, dtype=dtype)
76-
77-
78-def convert_to_numpy(x):
79-    if isinstance(x, jax_sparse.JAXSparse):
80-        x = x.todense()
81-    if is_tensor(x) and x.dtype == "bfloat16":
82-        return np.asarray(x, ml_dtypes.bfloat16)
83-    return np.asarray(x)
84-
85-
86-def is_tensor(x):
87-    if isinstance(x, (jnp.ndarray, jax_sparse.JAXSparse)):
88-        return True
89-    return False
90-
91-
92-def shape(x):
86:def is_tensor(x):
87-    if isinstance(x, (jnp.ndarray, jax_sparse.JAXSparse)):
88-        return True
89-    return False
90-
91-
92-def shape(x):
93-    # This will work as long as we disallow
94-    # dynamic shapes in JAX.
== torch
155:def convert_to_tensor(x, dtype=None, sparse=None):
156-    if sparse:
157-        raise ValueError("`sparse=True` is not supported with torch backend")
158-    if is_tensor(x):
159-        device = get_device()
160-        if x.device != device:
161-            x = x.to(device)
162-        if dtype is None:
163-            return x
164-        return x.to(to_torch_dtype(dtype))
165-    if isinstance(x, Variable):
166-        # TorchDynamo has bugs supporting nn.Parameter type check.
167-        # Return it directly instead of pass it to the rest of the logic in the
168-        # function.
169-        return x.value
170-    if dtype is None:
171-        if isinstance(x, bool):
172-            return torch.as_tensor(x, dtype=torch.bool, device=get_device())
173-        elif isinstance(x, int):
174-            return torch.as_tensor(x, dtype=torch.int32, device=get_device())
175-        elif isinstance(x, float):
176-            return torch.as_tensor(
177-                x, dtype=to_torch_dtype(floatx()), device=get_device()
178-            )
179-
180-    # Convert to np in case of any array-like that is not list or tuple.
181-    if not isinstance(x, (list, tuple)):
182-        x = np.array(x)
183-    elif len(x) > 0 and any(isinstance(x1, torch.Tensor) for x1 in x):
184-        # Handle list or tuple of torch tensors
185-        return torch.stack([convert_to_tensor(x1) for x1 in x])
186-    if isinstance(x, np.ndarray):
187-        if x.dtype == np.uint32:
188-            # Torch backend does not support uint32.
189-            x = x.astype(np.int64)
190-        if standardize_dtype(x.dtype) == "bfloat16":
191-            # Torch backend does not support converting bfloat16 ndarray.
192-            x = x.astype(np.float32)
193-            dtype = "bfloat16"
194-        dtype = dtype or x.dtype
195-    if dtype is None:
196-        dtype = result_type(
197-            *[getattr(item, "dtype", type(item)) for item in tree.flatten(x)]
198-        )
199-    dtype = to_torch_dtype(dtype)
200-    return torch.as_tensor(x, dtype=dtype, device=get_device())
224:def is_tensor(x):
225-    # Using the built-in `isinstance` is recommended by pytorch
226-    # over using torch.is_tensor
227-    # see: https://pytorch.org/docs/stable/generated/torch.is_tensor.html
228-    #
229-    # Also, `torch.is_tensor()` causes issues with dynamo caching when
230-    # a torch.Tensor and numpy.ndarray of the same size, shape, and dtype
231-    # is passed, if called on a Tensor first the second call with ndarray
232-    # will return `True` and vice-versa.
== numpy
28:def convert_to_tensor(x, dtype=None, sparse=None):
29-    if sparse:
30-        raise ValueError("`sparse=True` is not supported with numpy backend")
31-    if dtype is not None:
32-        dtype = standardize_dtype(dtype)
33-    if isinstance(x, Variable):
34-        if dtype and dtype != x.dtype:
35-            return x.value.astype(dtype)
36-        return x.value
37-    if not is_tensor(x) and standardize_dtype(dtype) == "bfloat16":
38-        # Can't create bfloat16 arrays on the fly (e.g. from a h5 Dataset).
39-        # Instead we convert "as is" (to stored dtype) and cast.
40-        return np.asarray(x).astype(dtype)
41-    if dtype is None:
42-        dtype = result_type(
43-            *[getattr(item, "dtype", type(item)) for item in tree.flatten(x)]
44-        )
45-    return np.array(x, dtype=dtype)
46-
47-
48-def convert_to_numpy(x):
49-    return np.array(x)
50-
51-
52-def is_tensor(x):
53-    if isinstance(x, (np.generic, np.ndarray)):
54-        return True
55-    return False
56-
57-
58-def shape(x):
59-    return x.shape
60-
61-
62-def cast(x, dtype):
63-    return convert_to_tensor(x, dtype=dtype)
64-
65-
66-def cond(pred, true_fn, false_fn):
67-    if pred:
68-        return true_fn()
69-    return false_fn()
70-
71-
72-def vectorized_map(function, elements):
73-    if not isinstance(elements, (list, tuple)):
52:def is_tensor(x):
53-    if isinstance(x, (np.generic, np.ndarray)):
54-        return True
55-    return False
56-
57-
58-def shape(x):
59-    return x.shape
60-
jax                     0.4.30
jaxlib                  0.4.30
numpy                   2.0.2
tensorflow              2.20.0

~~~

**Solver note**

~~~
The bug is in DTypePolicy.convert_input, where the __array__ branch always forces the compute dtype, unlike the tensor branches that only cast floats. I'm taking a baseline and checking the sibling tests next.


~~~

#### 6. bash

~~~
cd /testbed && sed -n 1,16p keras/src/layers/layer_test.py; sed -n 430,536p keras/src/layers/layer_test.py; sed -n 945,1000p keras/src/layers/layer_test.py; git diff --stat; nproc; pip list 2>/dev/null | grep -i "xdist\|pandas\|pytest"; grep -n "_convert_input\|def _standardize_inputs\|def _adjust\|def _convert" -A22 keras/src/models/functional.py | sed -n 1,110p
~~~

**Result 6**

~~~
exit code 0, 0.8s
import pickle

import numpy as np
import pytest

from keras.src import backend
from keras.src import dtype_policies
from keras.src import layers
from keras.src import metrics
from keras.src import models
from keras.src import ops
from keras.src import testing


class LayerTest(testing.TestCase):

        backend.backend() == "torch",
        reason="Some torch ops not implemented for float16 on CPU.",
    )
    def test_mixed_precision(self):
        x = np.ones((4, 4))

        layer = layers.Dense(2, dtype="float16")
        y = layer(x)
        self.assertEqual(layer.compute_dtype, "float16")
        self.assertEqual(layer.variable_dtype, "float16")
        self.assertEqual(backend.standardize_dtype(y.dtype), "float16")

        layer = layers.Dense(2, dtype="mixed_float16")
        y = layer(x)
        self.assertEqual(layer.compute_dtype, "float16")
        self.assertEqual(layer.variable_dtype, "float32")
        self.assertEqual(backend.standardize_dtype(y.dtype), "float16")
        self.assertEqual(layer.kernel.dtype, "float32")

    @pytest.mark.skipif(
        backend.backend() == "torch",
        reason="Some torch ops not implemented for float16 on CPU.",
    )
    def test_autocast(self):
        assertEqual = self.assertEqual

        # A layer with a int dtype (some preprocessing layers do this).
        class InnerLayerOne(layers.Layer):
            def __init__(self):
                super().__init__(dtype="int")
                self.v = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=True,
                    dtype="float32",
                )
                self.built = True

            def call(self, x):
                # Should not autocast.
                assertEqual(backend.standardize_dtype(self.v.dtype), "float32")
                return ops.cast(x, "float32") + self.v

        # A layer that is explicitly full precision.
        class InnerLayerTwo(layers.Layer):
            def __init__(self):
                super().__init__(dtype="float32")
                self.v = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=True,
                )
                self.built = True

            def call(self, x):
                # Should not autocast.
                assertEqual(backend.standardize_dtype(self.v.dtype), "float32")
                return x + self.v

        # A layer that is explicitly mixed precision but with autocast=False
        # weight.
        class InnerLayerThree(layers.Layer):
            def __init__(self):
                super().__init__(dtype="mixed_float16")
                self.v = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=True,
                    autocast=False,
                )
                self.built = True

            def call(self, x):
                # Should not autocast `self.v`.
                assertEqual(backend.standardize_dtype(self.v.dtype), "float32")
                return ops.add(x, self.v)

        # A layer that is explicitly mixed precision with inner layers.
        class MixedPrecisionLayer(layers.Layer):
            def __init__(self):
                super().__init__(dtype="mixed_float16")
                self.v = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=True,
                )
                self.inner_one = InnerLayerOne()
                self.inner_two = InnerLayerTwo()
                self.inner_three = InnerLayerThree()
                self.built = True

            def call(self, x):
                # Should autocast.
                assertEqual(backend.standardize_dtype(self.v.dtype), "float16")
                return self.inner_three(
                    self.inner_two(self.inner_one(x + self.v))
                )

        layer = MixedPrecisionLayer()
        y = layer(np.array(0.0))
        self.assertEqual(y, 4.0)

    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_masking(self):
        self.assertLen(layer._trainable_variables, 2)
        self.assertLen(layer._non_trainable_variables, 0)
        self.assertLen(layer.trainable_weights, 2)
        self.assertLen(model.trainable_weights, 2)
        self.assertLen(model.non_trainable_weights, 0)

    def test_dtype_policy_setter(self):
        layer = layers.Dense(2)
        # Set by string
        layer.dtype_policy = "mixed_bfloat16"
        self.assertEqual(layer.dtype_policy.name, "mixed_bfloat16")
        self.assertEqual(layer.dtype_policy.compute_dtype, "bfloat16")
        self.assertEqual(layer.dtype_policy.variable_dtype, "float32")
        # Set by FloatDTypePolicy
        layer.dtype_policy = dtype_policies.FloatDTypePolicy("mixed_float16")
        self.assertEqual(layer.dtype_policy.name, "mixed_float16")
        self.assertEqual(layer.dtype_policy.compute_dtype, "float16")
        self.assertEqual(layer.dtype_policy.variable_dtype, "float32")

    def test_pickle_layer(self):
        layer = layers.Dense(2)
        reloaded = pickle.loads(pickle.dumps(layer))
        self.assertEqual(layer.get_config(), reloaded.get_config())
8
pytest                  8.4.1
pytest-json-report      1.5.0
pytest-metadata         3.1.1
170:        self._convert_input_args = False
171-        self._allow_non_tensor_positional_args = True
172-        output_layers = [x._keras_history[0] for x in self.outputs]
173-        self.output_names = [x.name for x in output_layers]
174-
175-    def _lock_state(self):
176-        # Unlike other layers, we allow Functional state to be mutable after
177-        # build. E.g. to attach a layer to a model that is not part of the
178-        # functional DAG.
179-        pass
180-
181-    def _obj_type(self):
182-        return "Functional"
183-
184-    @property
185-    def layers(self):
186-        layers = []
187-        for operation in self._operations:
188-            if isinstance(operation, Layer):
189-                layers.append(operation)
190-        return layers
191-
192-    def call(self, inputs, training=None, mask=None):
--
263:    def _convert_inputs_to_tensors(self, flat_inputs):
264-        converted = []
265-        for x, input in zip(flat_inputs, self._inputs):
266-            converted.append(
267-                ops.convert_to_tensor(x, dtype=input.dtype, sparse=input.sparse)
268-            )
269-        return converted
270-
271:    def _adjust_input_rank(self, flat_inputs):
272-        flat_ref_shapes = [x.shape for x in self._inputs]
273-        adjusted = []
274-        for x, ref_shape in zip(flat_inputs, flat_ref_shapes):
275-            x_rank = len(x.shape)
276-            ref_rank = len(ref_shape)
277-            if x_rank == ref_rank:
278-                adjusted.append(x)
279-                continue
280-            if x_rank == ref_rank + 1:
281-                if x.shape[-1] == 1:
282-                    adjusted.append(ops.squeeze(x, axis=-1))
283-                    continue
284-            if x_rank == ref_rank - 1:
285-                if ref_shape[-1] == 1:
286-                    adjusted.append(ops.expand_dims(x, axis=-1))
287-                    continue
288-            raise ValueError(
289-                f"Invalid input shape for input {x}. Expected shape "
290-                f"{ref_shape}, but input has incompatible shape {x.shape}"
291-            )
292-        # Add back metadata.
293-        for i in range(len(flat_inputs)):
--
300:    def _standardize_inputs(self, inputs):
301-        flat_inputs = self._flatten_to_reference_inputs(inputs)
302:        flat_inputs = self._convert_inputs_to_tensors(flat_inputs)
303-        return self._adjust_input_rank(flat_inputs)
304-
305-    @property
306-    def input(self):
307-        # For backwards compatibility,
308-        # override `input` to retrieve the used-provided
309-        # constructor inputs
310-        return self._inputs_struct
311-
312-    @property
313-    def output(self):
314-        return self._outputs_struct
315-
316-    def add_loss(self, loss):
317-        # Symbolic only. TODO
318-        raise NotImplementedError
319-
320-    @property
321-    def input_spec(self):
322-        if hasattr(self, "_manual_input_spec"):
323-            return self._manual_input_spec
324-

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && (for b in tensorflow jax; do KERAS_BACKEND=$b timeout 2800 python -m pytest keras/src/layers keras/src/models keras/src/dtype_policies keras/src/trainers keras/src/testing keras/src/utils keras/src/quantizers keras/src/saving -q -x --maxfail=1000 -p no:cacheprovider $(python -c 'import xdist' 2>/dev/null && echo \"-n 8\") > /tmp/base_$b.txt 2>&1; tail -40 /tmp/base_$b.txt; done)",
 "timeout_s": 6000
}
~~~

**Result 7**

~~~
exit code 0, 12.7s
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/py_dataset_adapter_test.py:8: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_ ERROR collecting keras/src/trainers/data_adapters/tf_dataset_adapter_test.py _
ImportError while importing test module '/testbed/keras/src/trainers/data_adapters/tf_dataset_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/tf_dataset_adapter_test.py:7: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_ ERROR collecting keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py _
ImportError while importing test module '/testbed/keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py:6: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_____________ ERROR collecting keras/src/utils/torch_utils_test.py _____________
ImportError while importing test module '/testbed/keras/src/utils/torch_utils_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/utils/torch_utils_test.py:5: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
=========================== short test summary info ============================
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/generator_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/py_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/tf_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py
ERROR keras/src/utils/torch_utils_test.py
!!!!!!!!!!!!!!!!!!! Interrupted: 6 errors during collection !!!!!!!!!!!!!!!!!!!!
============================== 6 errors in 1.34s ===============================
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/py_dataset_adapter_test.py:8: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_ ERROR collecting keras/src/trainers/data_adapters/tf_dataset_adapter_test.py _
ImportError while importing test module '/testbed/keras/src/trainers/data_adapters/tf_dataset_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/tf_dataset_adapter_test.py:7: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_ ERROR collecting keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py _
ImportError while importing test module '/testbed/keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py:6: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
_____________ ERROR collecting keras/src/utils/torch_utils_test.py _____________
ImportError while importing test module '/testbed/keras/src/utils/torch_utils_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/utils/torch_utils_test.py:5: in <module>
    import torch
E   ModuleNotFoundError: No module named 'torch'
=========================== short test summary info ============================
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/generator_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/py_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/tf_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py
ERROR keras/src/utils/torch_utils_test.py
!!!!!!!!!!!!!!!!!!! Interrupted: 6 errors during collection !!!!!!!!!!!!!!!!!!!!
============================== 6 errors in 3.04s ===============================

~~~

**Assistant**

~~~
The torch-only modules can't be collected here, because torch isn't installed. I'll run the baseline in the background from an untouched copy, on three backends, and write the tests in the meantime.
~~~

#### 8. bash

~~~
cp -r /testbed /tmp/base && cat > /tmp/run.sh <<'E'
# usage: run.sh <root> <tag>
cd $1
IGN=$(grep -rln "^import torch" keras/src --include=*_test.py | sed 's/^/--ignore=/')
for b in tensorflow jax numpy; do
 for g in "keras/src/layers/preprocessing" "keras/src/layers --ignore=keras/src/layers/preprocessing" "keras/src --ignore=keras/src/layers --ignore=keras/src/ops --ignore=keras/src/applications --ignore=keras/src/random --ignore=keras/src/backend"; do
  n=$(echo $g | md5sum | cut -c1-4)
  KERAS_BACKEND=$b python -m pytest $g $IGN -q -rfE -p no:cacheprovider > /tmp/$2_${b}_$n.txt 2>&1 &
 done
done
wait
touch /tmp/$2_done
E
nohup bash /tmp/run.sh /tmp/base base >/dev/null 2>&1 &
sleep 1; cd /testbed; grep -n "convert_input\|def test_.*dtype\|int32\|np.array" keras/src/models/model_test.py keras/src/models/functional_test.py keras/src/models/sequential_test.py keras/src/trainers/trainer_test.py | head -40; sed -n 370,430p keras/src/trainers/data_adapters/array_slicing.py
~~~

#### 9. bash

~~~
cd /testbed; for f in preprocessing/rescaling preprocessing/normalization preprocessing/center_crop preprocessing/resizing preprocessing/random_brightness preprocessing/random_contrast preprocessing/random_zoom preprocessing/random_translation preprocessing/random_rotation normalization/layer_normalization core/embedding regularization/gaussian_noise activations/softmax; do echo "=== $f"; awk '/def call\(/{p=1} /def (get_config|compute_output_shape)/{p=0} p' keras/src/layers/$f.py; done; grep -rn "input_dtype" keras/src --include=*.py | head -20
~~~

**Result 8**

~~~
exit code 0, 1.9s
keras/src/models/model_test.py:142:        self.assertAllClose(np.array(pred_reloaded), np.array(pred))
keras/src/models/functional_test.py:238:    def test_dtype_standardization(self):
keras/src/models/functional_test.py:240:        int_input = Input(shape=(2,), dtype="int32")
keras/src/models/functional_test.py:247:        self.assertEqual(backend.standardize_dtype(int_data.dtype), "int32")
keras/src/trainers/trainer_test.py:826:        self.assertAllClose(output[0], np.array([3.789511, 3.789511, 3.789511]))
keras/src/trainers/trainer_test.py:834:        self.assertAllClose(output[0], np.array([3.689468, 3.689468, 3.689468]))
keras/src/trainers/trainer_test.py:860:        self.assertAllClose(output[0], np.array([4.0, 4.0, 4.0]))

    def convert_single_array(x):
        if x is None:
            return x

        # Step 1. Determine which Sliceable class to use.
        if isinstance(x, np.ndarray):
            sliceable_class = NumpySliceable
        elif data_adapter_utils.is_tensorflow_tensor(x):
            if data_adapter_utils.is_tensorflow_ragged(x):
                sliceable_class = TensorflowRaggedSliceable
            elif data_adapter_utils.is_tensorflow_sparse(x):
                sliceable_class = TensorflowSparseSliceable
            else:
                sliceable_class = TensorflowSliceable
        elif data_adapter_utils.is_jax_array(x):
            if data_adapter_utils.is_jax_sparse(x):
                sliceable_class = JaxSparseSliceable
            else:
                sliceable_class = JaxSliceable
        elif data_adapter_utils.is_torch_tensor(x):
            sliceable_class = TorchSliceable
        elif pandas is not None and isinstance(x, pandas.DataFrame):
            sliceable_class = PandasDataFrameSliceable
        elif pandas is not None and isinstance(x, pandas.Series):
            sliceable_class = PandasSeriesSliceable
        elif data_adapter_utils.is_scipy_sparse(x):
            sliceable_class = ScipySparseSliceable
        elif hasattr(x, "__array__"):
            x = np.asarray(x)
            sliceable_class = NumpySliceable
        else:
            raise ValueError(
                "Expected a NumPy array, tf.Tensor, tf.RaggedTensor, "
                "tf.SparseTensor, jax.np.ndarray, "
                "jax.experimental.sparse.JAXSparse, torch.Tensor, "
                "Pandas Dataframe, or Pandas Series. Received invalid input: "
                f"{x} (of type {type(x)})"
            )

        # Step 2. Normalize floats to floatx.
        def is_non_floatx_float(dtype):
            return (
                not dtype == object
                and backend.is_float_dtype(dtype)
                and not backend.standardize_dtype(dtype) == backend.floatx()
            )

        cast_dtype = None
        if pandas is not None and isinstance(x, pandas.DataFrame):
            if any(is_non_floatx_float(d) for d in x.dtypes.values):
                cast_dtype = backend.floatx()
        else:
            if is_non_floatx_float(x.dtype):
                cast_dtype = backend.floatx()

        if cast_dtype is not None:
            x = sliceable_class.cast(x, cast_dtype)

        # Step 3. Apply target backend specific logic and optimizations.
        if target_backend is None:

~~~

**Result 9**

~~~
exit code 0, 3.0s
=== preprocessing/rescaling
    def call(self, inputs):
        dtype = self.compute_dtype
        scale = self.backend.cast(self.scale, dtype)
        offset = self.backend.cast(self.offset, dtype)
        scale_shape = self.backend.core.shape(scale)
        if (
            len(scale_shape) > 0
            and backend.image_data_format() == "channels_first"
        ):
            scale = self.backend.numpy.reshape(
                scale, scale_shape + (1,) * (3 - len(scale_shape))
            )
        return self.backend.cast(inputs, dtype) * scale + offset

=== preprocessing/normalization
    def call(self, inputs):
        inputs = backend.convert_to_tensor(inputs, dtype=self.compute_dtype)
        if self.invert:
            return ops.add(
                self.mean,
                ops.multiply(
                    inputs,
                    ops.maximum(ops.sqrt(self.variance), backend.epsilon()),
                ),
            )
        else:
            return ops.divide(
                ops.subtract(inputs, self.mean),
                ops.maximum(ops.sqrt(self.variance), backend.epsilon()),
            )

=== preprocessing/center_crop
    def call(self, inputs):
        inputs = self.backend.cast(inputs, self.compute_dtype)
        if self.data_format == "channels_first":
            init_height = inputs.shape[-2]
            init_width = inputs.shape[-1]
        else:
            init_height = inputs.shape[-3]
            init_width = inputs.shape[-2]

        if init_height is None or init_width is None:
            # Dynamic size case. TODO.
            raise ValueError(
                "At this time, CenterCrop can only "
                "process images with a static spatial "
                f"shape. Received: inputs.shape={inputs.shape}"
            )

        h_diff = init_height - self.height
        w_diff = init_width - self.width

        h_start = int(h_diff / 2)
        w_start = int(w_diff / 2)

        if h_diff >= 0 and w_diff >= 0:
            if len(inputs.shape) == 4:
                if self.data_format == "channels_first":
                    return inputs[
                        :,
                        :,
                        h_start : h_start + self.height,
                        w_start : w_start + self.width,
                    ]
                return inputs[
                    :,
                    h_start : h_start + self.height,
                    w_start : w_start + self.width,
                    :,
                ]
            elif len(inputs.shape) == 3:
                if self.data_format == "channels_first":
                    return inputs[
                        :,
                        h_start : h_start + self.height,
                        w_start : w_start + self.width,
                    ]
                return inputs[
                    h_start : h_start + self.height,
                    w_start : w_start + self.width,
                    :,
                ]

        return image_utils.smart_resize(
            inputs,
            [self.height, self.width],
            data_format=self.data_format,
            backend_module=self.backend,
        )

=== preprocessing/resizing
    def call(self, inputs):
        size = (self.height, self.width)
        return self.backend.image.resize(
            inputs,
            size=size,
            interpolation=self.interpolation,
            data_format=self.data_format,
            crop_to_aspect_ratio=self.crop_to_aspect_ratio,
            pad_to_aspect_ratio=self.pad_to_aspect_ratio,
            fill_mode=self.fill_mode,
            fill_value=self.fill_value,
        )

=== preprocessing/random_brightness
    def call(self, inputs, training=True):
        inputs = self.backend.cast(inputs, self.compute_dtype)
        if training:
            return self._randomly_adjust_brightness(inputs)
        else:
            return inputs

    def _randomly_adjust_brightness(self, images):
        images_shape = self.backend.shape(images)
        rank = len(images_shape)
        if rank == 3:
            rgb_delta_shape = (1, 1, 1)
        elif rank == 4:
            # Keep only the batch dim. This will ensure to have same adjustment
            # with in one image, but different across the images.
            rgb_delta_shape = [images_shape[0], 1, 1, 1]
        else:
            raise ValueError(
                "Expected the input image to be rank 3 or 4. Received "
                f"inputs.shape={images_shape}"
            )

        seed_generator = self._get_seed_generator(self.backend._backend)
        rgb_delta = self.backend.random.uniform(
            minval=self._factor[0],
            maxval=self._factor[1],
            shape=rgb_delta_shape,
            seed=seed_generator,
        )
        rgb_delta = rgb_delta * (self.value_range[1] - self.value_range[0])
        rgb_delta = self.backend.cast(rgb_delta, images.dtype)
        images += rgb_delta
        return self.backend.numpy.clip(
            images, self.value_range[0], self.value_range[1]
        )

=== preprocessing/random_contrast
    def call(self, inputs, training=True):
        inputs = self.backend.cast(inputs, self.compute_dtype)
        if training:
            seed_generator = self._get_seed_generator(self.backend._backend)
            factor = self.backend.random.uniform(
                shape=(),
                minval=1.0 - self.lower,
                maxval=1.0 + self.upper,
                seed=seed_generator,
                dtype=self.compute_dtype,
            )

            outputs = self._adjust_constrast(inputs, factor)
            outputs = self.backend.numpy.clip(outputs, 0, 255)
            self.backend.numpy.reshape(outputs, self.backend.shape(inputs))
            return outputs
        else:
            return inputs

    def _adjust_constrast(self, inputs, contrast_factor):
        # reduce mean on height
        inp_mean = self.backend.numpy.mean(inputs, axis=-3, keepdims=True)

...[2075 characters omitted]...

        if unbatched:
            outputs = self.backend.numpy.squeeze(outputs, axis=0)
        return outputs

    def _get_zoom_matrix(self, zooms, image_height, image_width):
        num_zooms = self.backend.shape(zooms)[0]
        # The zoom matrix looks like:
        #     [[zx 0 0]
        #      [0 zy 0]
        #      [0 0 1]]
        # where the last entry is implicit.
        # zoom matrices are always float32.
        x_offset = ((self.backend.cast(image_width, "float32") - 1.0) / 2.0) * (
            1.0 - zooms[:, 0:1]
        )
        y_offset = (
            (self.backend.cast(image_height, "float32") - 1.0) / 2.0
        ) * (1.0 - zooms[:, 1:])
        return self.backend.numpy.concatenate(
            [
                zooms[:, 0:1],
                self.backend.numpy.zeros((num_zooms, 1)),
                x_offset,
                self.backend.numpy.zeros((num_zooms, 1)),
                zooms[:, 1:],
                y_offset,
                self.backend.numpy.zeros((num_zooms, 2)),
            ],
            axis=1,
        )

=== preprocessing/random_translation
    def call(self, inputs, training=True):
        inputs = self.backend.cast(inputs, self.compute_dtype)
        if training:
            return self._randomly_translate_inputs(inputs)
        else:
            return inputs

    def _randomly_translate_inputs(self, inputs):
        inputs_shape = self.backend.shape(inputs)
        unbatched = len(inputs_shape) == 3
        if unbatched:
            inputs = self.backend.numpy.expand_dims(inputs, axis=0)
            inputs_shape = self.backend.shape(inputs)

        batch_size = inputs_shape[0]
        if self.data_format == "channels_first":
            height = inputs_shape[-2]
            width = inputs_shape[-1]
        else:
            height = inputs_shape[-3]
            width = inputs_shape[-2]

        seed_generator = self._get_seed_generator(self.backend._backend)
        height_translate = self.backend.random.uniform(
            minval=self.height_lower,
            maxval=self.height_upper,
            shape=[batch_size, 1],
            seed=seed_generator,
        )
        height_translate = self.backend.numpy.multiply(height_translate, height)
        width_translate = self.backend.random.uniform(
            minval=self.width_lower,
            maxval=self.width_upper,
            shape=[batch_size, 1],
            seed=seed_generator,
        )
        width_translate = self.backend.numpy.multiply(width_translate, width)
        translations = self.backend.cast(
            self.backend.numpy.concatenate(
                [width_translate, height_translate], axis=1
            ),
            dtype="float32",
        )

        outputs = self.backend.image.affine_transform(
            inputs,
            transform=self._get_translation_matrix(translations),
            interpolation=self.interpolation,
            fill_mode=self.fill_mode,
            fill_value=self.fill_value,
            data_format=self.data_format,
        )

        if unbatched:
            outputs = self.backend.numpy.squeeze(outputs, axis=0)
        return outputs

    def _get_translation_matrix(self, translations):
        num_translations = self.backend.shape(translations)[0]
        # The translation matrix looks like:
        #     [[1 0 -dx]
        #      [0 1 -dy]
        #      [0 0 1]]
        # where the last entry is implicit.
        # translation matrices are always float32.
        return self.backend.numpy.concatenate(
            [
                self.backend.numpy.ones((num_translations, 1)),
                self.backend.numpy.zeros((num_translations, 1)),
                -translations[:, 0:1],
                self.backend.numpy.zeros((num_translations, 1)),
                self.backend.numpy.ones((num_translations, 1)),
                -translations[:, 1:],
                self.backend.numpy.zeros((num_translations, 2)),
            ],
            axis=1,
        )

=== preprocessing/random_rotation
    def call(self, inputs, training=True):
        inputs = self.backend.cast(inputs, self.compute_dtype)
        if training:
            rotation_matrix = self._get_rotation_matrix(inputs)
            transformed_image = self.backend.image.affine_transform(
                image=inputs,
                transform=rotation_matrix,
                interpolation=self.interpolation,
                fill_mode=self.fill_mode,
                fill_value=self.fill_value,
                data_format=self.data_format,
            )
            return transformed_image
        else:
            return inputs

=== normalization/layer_normalization
    def call(self, inputs):
        inputs = ops.cast(inputs, self.compute_dtype)
        # Compute the axes along which to reduce the mean / variance
        input_shape = inputs.shape
        ndims = len(input_shape)

        # Broadcasting only necessary for norm when the axis is not just
        # the last dimension
        broadcast_shape = [1] * ndims
        for dim in self.axis:
            broadcast_shape[dim] = input_shape[dim]

        def _broadcast(v):
            if (
                v is not None
                and len(v.shape) != ndims
                and self.axis != [ndims - 1]
            ):
                return ops.reshape(v, broadcast_shape)
            return v

        input_dtype = inputs.dtype
        if input_dtype in ("float16", "bfloat16") and self.dtype == "float32":
            # If mixed precision is used, cast inputs to float32 so that
            # this is at least as numerically stable as the fused version.
            inputs = ops.cast(inputs, "float32")

        if self.rms_scaling:
            # Calculate outputs with only variance and gamma if rms scaling
            # is enabled
            # Calculate the variance along self.axis (layer activations).
            variance = ops.var(inputs, axis=self.axis, keepdims=True)
            inv = ops.rsqrt(variance + self.epsilon)

            outputs = inputs * inv * ops.cast(self.gamma, inputs.dtype)
        else:
            # Calculate the mean & variance along self.axis (layer activations).
            mean, variance = ops.moments(inputs, axes=self.axis, keepdims=True)
            gamma, beta = _broadcast(self.gamma), _broadcast(self.beta)

            inv = ops.rsqrt(variance + self.epsilon)
            if gamma is not None:
                gamma = ops.cast(gamma, inputs.dtype)
                inv = inv * gamma

            res = -mean * inv
            if beta is not None:
                beta = ops.cast(beta, inputs.dtype)
                res = res + beta

            outputs = inputs * inv + res

        return ops.cast(outputs, input_dtype)

=== core/embedding
    def call(self, inputs):
        if inputs.dtype != "int32" and inputs.dtype != "int64":
            inputs = ops.cast(inputs, "int32")
        outputs = ops.take(self.embeddings, inputs, axis=0)
        return ops.cast(outputs, dtype=self.compute_dtype)

    def compute_mask(self, inputs, mask=None):
        if not self.mask_zero:
            return None
        return ops.not_equal(inputs, 0)

=== regularization/gaussian_noise
    def call(self, inputs, training=False):
        if training and self.stddev > 0:
            return inputs + backend.random.normal(
                shape=ops.shape(inputs),
                mean=0.0,
                stddev=self.stddev,
                dtype=self.compute_dtype,
                seed=self.seed_generator,
            )
        return inputs

=== activations/softmax
    def call(self, inputs, mask=None):
        if mask is not None:
            adder = (
                1.0 - backend.cast(mask, inputs.dtype)
            ) * _large_negative_number(inputs.dtype)
            inputs += adder
        if isinstance(self.axis, (tuple, list)):
            if len(self.axis) > 1:
                return backend.numpy.exp(
                    inputs
                    - backend.math.logsumexp(
                        inputs, axis=self.axis, keepdims=True
                    )
                )
            else:
                return activations.softmax(inputs, axis=self.axis[0])
        return activations.softmax(inputs, axis=self.axis)

keras/src/models/cloning.py:295:        input_dtype = ref_input_layer._dtype
keras/src/models/cloning.py:298:        input_dtype = None
keras/src/models/cloning.py:320:                dtype=input_dtype,
keras/src/models/sequential.py:288:    def input_dtype(self):
keras/src/models/sequential.py:294:        return super().input_dtype
keras/src/layers/regularization/activity_regularization_test.py:21:            input_dtype="float32",
keras/src/layers/normalization/batch_normalization.py:217:        input_dtype = standardize_dtype(inputs.dtype)
keras/src/layers/normalization/batch_normalization.py:218:        if input_dtype in ("float16", "bfloat16"):
keras/src/layers/normalization/batch_normalization.py:259:        if input_dtype in ("float16", "bfloat16"):
keras/src/layers/normalization/batch_normalization.py:260:            outputs = ops.cast(outputs, input_dtype)
keras/src/layers/normalization/layer_normalization.py:202:        input_dtype = inputs.dtype
keras/src/layers/normalization/layer_normalization.py:203:        if input_dtype in ("float16", "bfloat16") and self.dtype == "float32":
keras/src/layers/normalization/layer_normalization.py:233:        return ops.cast(outputs, input_dtype)
keras/src/layers/core/embedding_test.py:24:            input_dtype="int32",
keras/src/layers/core/embedding_test.py:36:            input_dtype="int64",
keras/src/layers/core/embedding_test.py:54:            input_dtype="int32",
keras/src/layers/core/embedding_test.py:190:            input_dtype="int32",
keras/src/layers/core/embedding_test.py:278:            input_dtype="int32",
keras/src/layers/core/embedding_test.py:295:            input_dtype="int64",
keras/src/layers/preprocessing/discretization.py:158:    def input_dtype(self):

~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/src/layers/layer_test.py",
 "old": "        layer = MixedPrecisionLayer()\n        y = layer(np.array(0.0))\n        self.assertEqual(y, 4.0)\n",
 "new": "        layer = MixedPrecisionLayer()\n        y = layer(np.array(0.0))\n        self.assertEqual(y, 4.0)\n\n    @parameterized.named_parameters(\n        (\"float32\", \"float32\", \"float32\"),\n        (\"float16\", \"float16\", \"float16\"),\n        (\"mixed_float16\", \"mixed_float16\", \"float16\"),\n        (\"mixed_bfloat16\", \"mixed_bfloat16\", \"bfloat16\"),\n    )\n    def test_autocast_with_np_array(self, policy, compute_dtype):\n        assertEqual = self.assertEqual\n\n        class MixedInputs(layers.Layer):\n            def call(self, inputs, extra=None):\n                x_float, x_int, x_uint, x_bool = inputs\n                assertEqual(\n                    backend.standardize_dtype(x_float.dtype), compute_dtype\n                )\n                assertEqual(backend.standardize_dtype(x_int.dtype), \"int32\")\n                assertEqual(backend.standardize_dtype(x_uint.dtype), \"uint8\")\n                assertEqual(backend.standardize_dtype(x_bool.dtype), \"bool\")\n                # Keyword arguments follow the same rule.\n                assertEqual(backend.standardize_dtype(extra.dtype), \"int32\")\n                assertEqual(backend.is_tensor(x_int), True)\n                return x_int\n\n        # This value isn't representable in any of the compute dtypes.\n        big = 2**24 + 1\n        for float_dtype in (\"float16\", \"float32\", \"float64\"):\n            y = MixedInputs(dtype=policy)(\n                (\n                    np.ones((2,), dtype=float_dtype),\n                    np.array([big, 1], dtype=\"int32\"),\n                    np.ones((2,), dtype=\"uint8\"),\n                    np.array([True, False]),\n                ),\n                extra=np.int32(3),\n            )\n            self.assertEqual(int(y[0]), big)\n\n        # Empty arrays\n        MixedInputs(dtype=policy)(\n            tuple(\n                np.array([], dtype=d)\n                for d in (\"float32\", \"int32\", \"uint8\", \"bool\")\n            ),\n            extra=np.array([], dtype=\"int32\"),\n        )\n\n    def test_no_autocast_with_np_array(self):\n        assertEqual = self.assertEqual\n\n        class NoAutocast(layers.Layer):\n            def __init__(self):\n                super().__init__(dtype=\"mixed_float16\", autocast=False)\n\n            def call(self, inputs):\n                x_float, x_int = inputs\n                assertEqual(backend.standardize_dtype(x_float.dtype), \"float32\")\n                assertEqual(backend.standardize_dtype(x_int.dtype), \"int32\")\n                return x_float\n\n        x = (np.ones((2,), dtype=\"float32\"), np.ones((2,), dtype=\"int32\"))\n        NoAutocast()(x)\n        # Same behavior as with backend tensors.\n        NoAutocast()(tuple(backend.convert_to_tensor(a) for a in x))\n\n    @pytest.mark.skipif(\n        backend.backend() == \"numpy\",\n        reason=\"Trainer not implemented for NumPy backend.\",\n    )\n    def test_model_with_mixed_np_inputs(self):\n        assertEqual = self.assertEqual\n\n        class MixedInputModel(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(1)\n\n            def call(self, inputs):\n                x, idx = inputs\n                assertEqual(backend.standardize_dtype(x.dtype), \"float32\")\n                assertEqual(backend.standardize_dtype(idx.dtype), \"int32\")\n                return self.dense(ops.take_along_axis(x, idx, axis=1))\n\n        x = np.random.random((4, 3))\n        idx = np.array([[0], [1], [2], [0]], dtype=\"int32\")\n        model = MixedInputModel()\n        y = model((x, idx))\n        self.assertEqual(tuple(y.shape), (4, 1))\n        self.assertAllClose(model.predict((x, idx), verbose=0), y, atol=1e-5)\n        model.compile(loss=\"mse\", optimizer=\"sgd\")\n        model.fit((x, idx), np.ones((4, 1)), verbose=0)\n"
}
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/layers/layer_test.py",
 "old": "import pytest\n\nfrom keras.src import backend\n",
 "new": "import pytest\nfrom absl.testing import parameterized\n\nfrom keras.src import backend\n"
}
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; grep -n \"^class TestCase\" keras/src/testing/test_case.py; for b in tensorflow jax numpy; do KERAS_BACKEND=$b python -m pytest keras/src/layers/layer_test.py -q -p no:cacheprovider 2>&1 | grep -E \"^(FAILED|E  |ERROR)|passed|failed\"; done\nsed -n 120,215p keras/src/layers/preprocessing/discretization.py",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
Edited /testbed/keras/src/layers/layer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
Edited /testbed/keras/src/layers/layer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; cat > /tmp/probe.py <<'E'
import numpy as np, sys
import tensorflow as tf, jax.numpy as jnp
for name,a in dict(objf=np.array([1,2.5],dtype=object),objf2=np.array([1.5,2],dtype=object),objn=np.array([np.float64(1),np.float32(2)],dtype=object),obji=np.array([1,2],dtype=object),s=np.array(["a"])).items():
  for f,n in ((tf.convert_to_tensor,"tf"),(jnp.asarray,"jax")):
    for d in ("float32",None):
      try: r=f(a,dtype=d).dtype
      except Exception as e: r=type(e).__name__+": "+str(e)[:80]
      print(name,n,d,r)
E
python /tmp/probe.py 2>/dev/null; ls /tmp/base_*
~~~

**Result 12**

~~~
exit code 0, 134.5s
21:class TestCase(unittest.TestCase):
E     RuntimeError: You appear to be running a parameterized test case without having inherited from parameterized.TestCase. This is bad because none of your test cases are actually being run. You may also be using another decorator before the parameterized one, in which case you should reverse the order.
E   AssertionError: 'float32' != 'int32'
E   - float32
E   + int32
E   AssertionError: 'float16' != 'float32'
E   - float16
E   ?      ^^
E   + float32
E   ?      ^^
FAILED keras/src/layers/layer_test.py::LayerTest::test_autocast_with_np_array
FAILED keras/src/layers/layer_test.py::LayerTest::test_model_with_mixed_np_inputs
FAILED keras/src/layers/layer_test.py::LayerTest::test_no_autocast_with_np_array
========================= 3 failed, 23 passed in 6.59s =========================
E     RuntimeError: You appear to be running a parameterized test case without having inherited from parameterized.TestCase. This is bad because none of your test cases are actually being run. You may also be using another decorator before the parameterized one, in which case you should reverse the order.
E   AssertionError: 'float32' != 'int32'
E   - float32
E   + int32
E   AssertionError: 'float16' != 'float32'
E   - float16
E   ?      ^^
E   + float32
E   ?      ^^
FAILED keras/src/layers/layer_test.py::LayerTest::test_autocast_with_np_array
FAILED keras/src/layers/layer_test.py::LayerTest::test_model_with_mixed_np_inputs
FAILED keras/src/layers/layer_test.py::LayerTest::test_no_autocast_with_np_array
======================== 3 failed, 23 passed in 33.84s =========================
E     RuntimeError: You appear to be running a parameterized test case without having inherited from parameterized.TestCase. This is bad because none of your test cases are actually being run. You may also be using another decorator before the parameterized one, in which case you should reverse the order.
FAILED keras/src/layers/layer_test.py::LayerTest::test_autocast_with_np_array
=================== 1 failed, 22 passed, 3 skipped in 12.63s ===================
                "multi_hot",
                "count",
            ),
            caller_name=self.__class__.__name__,
            arg_name="output_mode",
        )

        if num_bins is not None and num_bins < 0:
            raise ValueError(
                "`num_bins` must be greater than or equal to 0. "
                f"Received: `num_bins={num_bins}`"
            )
        if num_bins is not None and bin_boundaries is not None:
            if len(bin_boundaries) != num_bins - 1:
                raise ValueError(
                    "Both `num_bins` and `bin_boundaries` should not be "
                    f"set. Received: `num_bins={num_bins}` and "
                    f"`bin_boundaries={bin_boundaries}`"
                )

        self.input_bin_boundaries = bin_boundaries
        self.bin_boundaries = (
            bin_boundaries if bin_boundaries is not None else []
        )
        self.num_bins = num_bins
        self.epsilon = epsilon
        self.output_mode = output_mode
        self.sparse = sparse

        if self.bin_boundaries:
            self.summary = None
        else:
            self.summary = np.array([[], []], dtype="float32")

    def build(self, input_shape=None):
        self.built = True

    @property
    def input_dtype(self):
        return backend.floatx()

    def adapt(self, data, steps=None):
        """Computes bin boundaries from quantiles in a input dataset.

        Calling `adapt()` on a `Discretization` layer is an alternative to
        passing in a `bin_boundaries` argument during construction. A
        `Discretization` layer should always be either adapted over a dataset or
        passed `bin_boundaries`.

        During `adapt()`, the layer will estimate the quantile boundaries of the
        input dataset. The number of quantiles can be controlled via the
        `num_bins` argument, and the error tolerance for quantile boundaries can
        be controlled via the `epsilon` argument.

        Arguments:
            data: The data to train on. It can be passed either as a
                batched `tf.data.Dataset`,
                or as a NumPy array.
            steps: Integer or `None`.
                Total number of steps (batches of samples) to process.
                If `data` is a `tf.data.Dataset`, and `steps` is `None`,
                `adapt()` will run until the input dataset is exhausted.
                When passing an infinitely
                repeating dataset, you must specify the `steps` argument. This
                argument is not supported with array inputs or list inputs.
        """
        if self.input_bin_boundaries is not None:
            raise ValueError(
                "Cannot adapt a Discretization layer that has been initialized "
                "with `bin_boundaries`, use `num_bins` instead."
            )
        self.reset_state()
        if isinstance(data, tf.data.Dataset):
            if steps is not None:
                data = data.take(steps)
            for batch in data:
                self.update_state(batch)
        else:
            self.update_state(data)
        self.finalize_state()

    def update_state(self, data):
        data = np.array(data).astype("float32")
        summary = summarize(data, self.epsilon)
        self.summary = merge_summaries(summary, self.summary, self.epsilon)

    def finalize_state(self):
        if self.input_bin_boundaries is not None:
            return
        self.bin_boundaries = get_bin_boundaries(
            self.summary, self.num_bins
        ).tolist()

    def reset_state(self):
        if self.input_bin_boundaries is not None:
            return

~~~

**Result 13**

~~~
exit code 0, 22.7s
objf tf float32 <dtype: 'float32'>
objf tf None ValueError: Failed to convert a NumPy array to a Tensor (Unsupported object type int).
objf jax float32 float32
objf jax None TypeError: Dtype object is not a valid JAX array type. Only arrays of numeric types are sup
objf2 tf float32 <dtype: 'float32'>
objf2 tf None ValueError: Failed to convert a NumPy array to a Tensor (Unsupported object type float).
objf2 jax float32 float32
objf2 jax None TypeError: Dtype object is not a valid JAX array type. Only arrays of numeric types are sup
objn tf float32 <dtype: 'float32'>
objn tf None ValueError: Failed to convert a NumPy array to a Tensor (Unsupported object type numpy.float
objn jax float32 float32
objn jax None TypeError: Dtype object is not a valid JAX array type. Only arrays of numeric types are sup
obji tf float32 <dtype: 'float32'>
obji tf None ValueError: Failed to convert a NumPy array to a Tensor (Unsupported object type int).
obji jax float32 float32
obji jax None TypeError: Dtype object is not a valid JAX array type. Only arrays of numeric types are sup
s tf float32 ValueError: could not convert string to float: np.str_('a')
s tf None <dtype: 'string'>
s jax float32 ValueError: could not convert string to float: np.str_('a')
s jax None TypeError: Dtype <U1 is not a valid JAX array type. Only arrays of numeric types are suppor
/tmp/base_jax.txt
/tmp/base_jax_44d1.txt
/tmp/base_jax_7aac.txt
/tmp/base_jax_f93f.txt
/tmp/base_numpy_44d1.txt
/tmp/base_numpy_7aac.txt
/tmp/base_numpy_f93f.txt
/tmp/base_tensorflow.txt
/tmp/base_tensorflow_44d1.txt
/tmp/base_tensorflow_7aac.txt
/tmp/base_tensorflow_f93f.txt

~~~

**Solver note**

~~~
The failing tests come from the issue itself, except for a missing `parameterized.TestCase` base that was my error. Numeric object arrays only convert when a dtype is given, so I'm adding a test to keep that working.


~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/layers/layer_test.py",
 "old": "class LayerTest(testing.TestCase):",
 "new": "class LayerTest(testing.TestCase, parameterized.TestCase):"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/layers/layer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/layers/layer_test.py",
 "old": "    def test_no_autocast_with_np_array(self):",
 "new": "    @pytest.mark.skipif(\n        backend.backend() == \"numpy\",\n        reason=\"Object arrays are already tensors with the NumPy backend.\",\n    )\n    def test_np_object_array_uses_compute_dtype(self):\n        # There is no numeric dtype to preserve in this case.\n        y = layers.Identity()(np.array([1, 2.5], dtype=object))\n        self.assertEqual(backend.standardize_dtype(y.dtype), \"float32\")\n        self.assertAllClose(y, [1.0, 2.5])\n\n    def test_no_autocast_with_np_array(self):"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/layers/layer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy.py",
 "old": "        dtype = backend.standardize_dtype(dtype)\n        if backend.is_tensor(x):\n            if (\n                autocast\n                and backend.is_float_dtype(x.dtype)\n                and x.dtype != dtype\n            ):\n                x = backend.cast(x, dtype=dtype)\n            return x\n        elif backend.is_keras_tensor(x):\n            if (\n                autocast\n                and backend.is_float_dtype(x.dtype)\n                and x.dtype != dtype\n            ):\n                x.dtype = dtype\n            return x\n        elif hasattr(x, \"__array__\"):\n            return ops.convert_to_tensor(x, dtype=dtype)\n        return x\n\n    def get_config(self):",
 "new": "        \"\"\"Converts a layer input to a tensor, autocasting floats to `dtype`.\n\n        Only floating point inputs are ever autocast. Inputs of any other type\n        (e.g. integers and booleans) keep their dtype, whether they are backend\n        tensors, `KerasTensor`s or array-likes such as NumPy arrays.\n        \"\"\"\n        dtype = backend.standardize_dtype(dtype)\n        if backend.is_keras_tensor(x):\n            if self._should_cast(x, autocast, dtype):\n                x.dtype = dtype\n            return x\n        if not backend.is_tensor(x):\n            if not hasattr(x, \"__array__\"):\n                return x\n            try:\n                x = ops.convert_to_tensor(x)\n            except (TypeError, ValueError):\n                # The array has no dtype that the backend can preserve (e.g. a\n                # NumPy array of `object`s), so an explicit one is required.\n                x = ops.convert_to_tensor(x, dtype=dtype)\n        if self._should_cast(x, autocast, dtype):\n            x = backend.cast(x, dtype=dtype)\n        return x\n\n    def _should_cast(self, x, autocast, dtype):\n        if not autocast:\n            return False\n        x_dtype = backend.standardize_dtype(x.dtype)\n        return backend.is_float_dtype(x_dtype) and x_dtype != dtype\n\n    def get_config(self):"
}
~~~

**Result 16**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy.py (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; grep -n \"def standardize_dtype\" -B25 -A25 keras/src/backend/common/variables.py; for i in $(seq 100); do [ -f /tmp/base_done ] && break; sleep 10; done; ls /tmp/base_done; for b in tensorflow jax numpy; do KERAS_BACKEND=$b python -m pytest keras/src/layers/layer_test.py keras/src/dtype_policies -q -p no:cacheprovider 2>&1 | grep -E \"^(FAILED|E  |ERROR)|passed|failed\"; done",
 "timeout_s": 1800
}
~~~

**Result 17**

~~~
exit code 0, 538.8s
482-        return value.__xor__(self._convert_to_tensor(other, dtype=value.dtype))
483-
484-    def __rxor__(self, other):
485-        value = self.value
486-        return value.__rxor__(self._convert_to_tensor(other, dtype=value.dtype))
487-
488-
489-def register_uninitialized_variable(variable):
490-    uninitialized_variables = global_state.get_global_attribute(
491-        "uninitialized_variables", [], set_to_default=True
492-    )
493-    uninitialized_variables.append(variable)
494-
495-
496-def initialize_all_variables():
497-    collection = global_state.get_global_attribute("uninitialized_variables")
498-    if collection:
499-        for v in collection:
500-            v._deferred_initialize()
501-    global_state.set_global_attribute("uninitialized_variables", [])
502-
503-
504-@keras_export(
505-    ["keras.utils.standardize_dtype", "keras.backend.standardize_dtype"]
506-)
507:def standardize_dtype(dtype):
508-    if dtype is None:
509-        return config.floatx()
510-    dtype = dtypes.PYTHON_DTYPES_MAP.get(dtype, dtype)
511-    if hasattr(dtype, "name"):
512-        dtype = dtype.name
513-    elif hasattr(dtype, "__str__") and (
514-        "torch" in str(dtype) or "jax.numpy" in str(dtype)
515-    ):
516-        dtype = str(dtype).split(".")[-1]
517-    elif hasattr(dtype, "__name__"):
518-        dtype = dtype.__name__
519-
520-    if dtype not in dtypes.ALLOWED_DTYPES:
521-        raise ValueError(f"Invalid dtype: {dtype}")
522-    return dtype
523-
524-
525-def standardize_shape(shape):
526-    if not isinstance(shape, tuple):
527-        if shape is None:
528-            raise ValueError("Undefined shapes are not supported.")
529-        if not hasattr(shape, "__iter__"):
530-            raise ValueError(f"Cannot convert '{shape}' to a shape.")
531-        if config.backend() == "tensorflow":
532-            if isinstance(shape, tf.TensorShape):
/tmp/base_done
============================== 92 passed in 1.78s ==============================
============================== 92 passed in 6.01s ==============================
======================== 88 passed, 4 skipped in 2.18s =========================

~~~

**Solver note**

~~~
The target tests pass on all three backends, and I'm running the full comparison plus a probe for int, uint8 and bool inputs to layers, since those used to be silently converted to float and could regress.


~~~

#### 18. bash

~~~
{
 "command": "cat > /tmp/layers_probe.py <<'E'\nimport sys, os\nsys.path.insert(0, os.getcwd())\nimport numpy as np, keras\nfrom keras import layers as L\nrs=np.random.RandomState(0)\nS=lambda *s:(lambda d: rs.randint(0,2 if d==\"bool\" else 5,s).astype(d))\nseq,im,vol,vec=S(2,6,4),S(2,8,8,3),S(2,6,6,6,2),S(2,4)\nC={\n\"Dense\":(lambda:L.Dense(2),vec),\"EinsumDense\":(lambda:L.EinsumDense(\"ab,bc->ac\",2),vec),\n\"Embedding\":(lambda:L.Embedding(9,2),vec),\n\"Conv1D\":(lambda:L.Conv1D(2,3),seq),\"Conv2D\":(lambda:L.Conv2D(2,3),im),\"Conv3D\":(lambda:L.Conv3D(2,3),vol),\n\"Conv1DT\":(lambda:L.Conv1DTranspose(2,3),seq),\"Conv2DT\":(lambda:L.Conv2DTranspose(2,3),im),\n\"Depth\":(lambda:L.DepthwiseConv2D(3),im),\"Sep\":(lambda:L.SeparableConv2D(2,3),im),\"Sep1\":(lambda:L.SeparableConv1D(2,3),seq),\n\"MaxP\":(lambda:L.MaxPooling2D(),im),\"AvgP\":(lambda:L.AveragePooling2D(),im),\"AvgP1\":(lambda:L.AveragePooling1D(),seq),\"GMax\":(lambda:L.GlobalMaxPooling2D(),im),\"GAvg\":(lambda:L.GlobalAveragePooling2D(),im),\n\"BN\":(lambda:L.BatchNormalization(),im),\"LN\":(lambda:L.LayerNormalization(),im),\"GN\":(lambda:L.GroupNormalization(1),im),\"UN\":(lambda:L.UnitNormalization(),vec),\"SN\":(lambda:L.SpectralNormalization(L.Dense(2)),vec),\n\"LSTM\":(lambda:L.LSTM(2),seq),\"GRU\":(lambda:L.GRU(2),seq),\"RNN\":(lambda:L.SimpleRNN(2),seq),\"Bi\":(lambda:L.Bidirectional(L.LSTM(2)),seq),\"TD\":(lambda:L.TimeDistributed(L.Dense(2)),seq),\"ConvLSTM1D\":(lambda:L.ConvLSTM1D(2,3),S(2,3,6,2)),\n\"ReLU\":(lambda:L.ReLU(),vec),\"Leaky\":(lambda:L.LeakyReLU(),vec),\"PReLU\":(lambda:L.PReLU(),vec),\"ELU\":(lambda:L.ELU(),vec),\"Softmax\":(lambda:L.Softmax(),vec),\"Act\":(lambda:L.Activation(\"gelu\"),vec),\n\"Dropout\":(lambda:L.Dropout(.5,seed=1),vec),\"GD\":(lambda:L.GaussianDropout(.5,seed=1),vec),\"GNoise\":(lambda:L.GaussianNoise(.5,seed=1),vec),\"AD\":(lambda:L.AlphaDropout(.5,seed=1),vec),\"SD\":(lambda:L.SpatialDropout1D(.5,seed=1),seq),\"ActReg\":(lambda:L.ActivityRegularization(.1,.1),vec),\n\"Flatten\":(lambda:L.Flatten(),im),\"Up\":(lambda:L.UpSampling2D(),im),\"UpB\":(lambda:L.UpSampling2D(interpolation=\"bilinear\"),im),\"Zero\":(lambda:L.ZeroPadding2D(),im),\"Mask\":(lambda:L.Masking(),seq),\n\"Rescaling\":(lambda:L.Rescaling(.5),im),\"Resizing\":(lambda:L.Resizing(5,5),im),\"Center\":(lambda:L.CenterCrop(4,4),im),\"Norm\":(lambda:L.Normalization(mean=1.,variance=2.),vec),\"Disc\":(lambda:L.Discretization(bin_boundaries=[1.,3.]),vec),\n\"RCrop\":(lambda:L.RandomCrop(4,4,seed=1),im),\"RFlip\":(lambda:L.RandomFlip(seed=1),im),\"RBr\":(lambda:L.RandomBrightness(.2,seed=1),im),\"RCo\":(lambda:L.RandomContrast(.2,seed=1),im),\"RZ\":(lambda:L.RandomZoom(.2,seed=1),im),\"RT\":(lambda:L.RandomTranslation(.2,.2,seed=1),im),\"RR\":(lambda:L.RandomRotation(.2,seed=1),im),\n\"MHA\":(lambda:(lambda l:(lambda x,**k:l(x,x)))(L.MultiHeadAttention(1,2)),seq),\"Att\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.Attention()),seq),\"AAtt\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.AdditiveAttention()),seq),\n\"Add\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.Add()),vec),\"Average\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.Average()),vec),\"Dot\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.Dot(1)),vec),\"DotN\":(lambda:(lambda l:(lambda x,**k:l([x,x])))(L.Dot(1,normalize=True)),vec),\"Seq\":(lambda:keras.Sequential([L.Dense(2)]),vec),\n}\nfor n,(mk,g) in C.items():\n  for pol in (\"float32\",\"mixed_float16\"):\n    for d in (\"int32\",\"uint8\",\"bool\"):\n      keras.utils.set_random_seed(0); keras.config.set_dtype_policy(pol); rs.seed(0)\n      x=g(d)\n      if len(sys.argv)>1: x=keras.ops.convert_to_tensor(x)\n      f=mk()\n      try:\n        kw={\"training\":True} if n in(\"Dropout\",\"GD\",\"GNoise\",\"AD\",\"SD\") else {}\n        y=f(x,**kw); r=f\"{keras.backend.standardize_dtype(y.dtype)} {float(np.asarray(y).astype('float64').sum()):.3g}\"\n      except Exception as e: r=\"ERR \"+type(e).__name__+\" \"+str(e).strip().replace(\"\\n\",\" \")[:110]\n      print(n,pol,d,r)\nE\nfor b in tensorflow jax; do export KERAS_BACKEND=$b\n(cd /tmp/base; python /tmp/layers_probe.py >/tmp/p_base_$b 2>/tmp/err; python /tmp/layers_probe.py t >/tmp/p_tensor_$b 2>/dev/null); (cd /testbed; python /tmp/layers_probe.py >/tmp/p_new_$b 2>/dev/null)\necho \"### $b\"; wc -l /tmp/p_*_$b; echo \"base ERR:\"; grep -c ERR /tmp/p_base_$b; echo \"new-vs-tensor(base):\"; diff /tmp/p_tensor_$b /tmp/p_new_$b; echo \"new ERR:\"; diff /tmp/p_base_$b /tmp/p_new_$b | grep \"^>.*ERR\"; done",
 "timeout_s": 1800
}
~~~

#### 19. bash

~~~
{
 "command": "bash /tmp/run.sh /testbed new; cd /tmp; for f in base_*_*.txt; do n=new_${f#base_}; echo \"== $f\"; tail -1 $f; tail -1 $n; diff <(grep -E \"^(FAILED|ERROR)\" $f | sed 's/ - .*//' | sort) <(grep -E \"^(FAILED|ERROR)\" $n | sed 's/ - .*//'| sort); done; cd /testbed; git status --short",
 "timeout_s": 3600
}
~~~

**Result 18**

~~~
exit code 0, 39.8s
### tensorflow
   72 /tmp/p_base_tensorflow
   72 /tmp/p_new_tensorflow
   72 /tmp/p_tensor_tensorflow
  216 total
base ERR:
0
new-vs-tensor(base):
new ERR:
> Conv1D float32 int32 ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  cannot compute Conv2D as input #1(zero-based) was expec
> Conv1D float32 uint8 ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  Value for attr 'T' of uint8 is not in the list of allow
> Conv1D float32 bool ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  Value for attr 'T' of bool is not in the list of allowe
> Conv1D mixed_float16 int32 ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  cannot compute Conv2D as input #1(zero-based) was expec
> Conv1D mixed_float16 uint8 ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  Value for attr 'T' of uint8 is not in the list of allow
> Conv1D mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling Conv1D.call().  Value for attr 'T' of bool is not in the list of allowe
> Conv2D float32 int32 ERR ValueError Exception encountered when calling Conv2D.call().  Incompatible type conversion requested to type int32 fo
> Conv2D float32 uint8 ERR ValueError Exception encountered when calling Conv2D.call().  Incompatible type conversion requested to type uint8 fo
> Conv2D float32 bool ERR ValueError Exception encountered when calling Conv2D.call().  Incompatible type conversion requested to type bool for
> Conv2D mixed_float16 int32 ERR ValueError Exception encountered when calling Conv2D.call().  Tensor conversion requested dtype int32 for Tensor with
> Conv2D mixed_float16 uint8 ERR ValueError Exception encountered when calling Conv2D.call().  Tensor conversion requested dtype uint8 for Tensor with
> Conv2D mixed_float16 bool ERR ValueError Exception encountered when calling Conv2D.call().  Tensor conversion requested dtype bool for Tensor with
> Conv3D float32 int32 ERR ValueError Exception encountered when calling Conv3D.call().  Incompatible type conversion requested to type int32 fo
> Conv3D float32 uint8 ERR ValueError Exception encountered when calling Conv3D.call().  Incompatible type conversion requested to type uint8 fo
> Conv3D float32 bool ERR ValueError Exception encountered when calling Conv3D.call().  Incompatible type conversion requested to type bool for
> Conv3D mixed_float16 int32 ERR ValueError Exception encountered when calling Conv3D.call().  Tensor conversion requested dtype int32 for Tensor with
> Conv3D mixed_float16 uint8 ERR ValueError Exception encountered when calling Conv3D.call().  Tensor conversion requested dtype uint8 for Tensor with
> Conv3D mixed_float16 bool ERR ValueError Exception encountered when calling Conv3D.call().  Tensor conversion requested dtype bool for Tensor with
> Conv1DT float32 int32 ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv1DT float32 uint8 ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv1DT float32 bool ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv1DT mixed_float16 int32 ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv1DT mixed_float16 uint8 ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv1DT mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().  cannot compute Conv2DBackpropInput as input #2
> Conv2DT float32 int32 ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Incompatible type conversion requested to type
> Conv2DT float32 uint8 ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Incompatible type conversion requested to type
> Conv2DT float32 bool ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Incompatible type conversion requested to type
> Conv2DT mixed_float16 int32 ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Tensor conversion requested dtype int32 for Te
> Conv2DT mixed_float16 uint8 ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Tensor conversion requested dtype uint8 for Te
> Conv2DT mixed_float16 bool ERR ValueError Exception encountered when calling Conv2DTranspose.call().  Tensor conversion requested dtype bool for Ten
> Depth float32 int32 ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of int32 is not in the list
> Depth float32 uint8 ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of uint8 is not in the list
> Depth float32 bool ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of bool is not in the list
> Depth mixed_float16 int32 ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of int32 is not in the list
> Depth mixed_float16 uint8 ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of uint8 is not in the list
> Depth mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().  Value for attr 'T' of bool is not in the list
> Sep float32 int32 ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of int32 is not in the list
> Sep float32 uint8 ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of uint8 is not in the list
> Sep float32 bool ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of bool is not in the list
> Sep mixed_float16 int32 ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of int32 is not in the list
> Sep mixed_float16 uint8 ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of uint8 is not in the list
> Sep mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call().  Value for attr 'T' of bool is not in the list
> Sep1 float32 int32 ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of int32 is not in the list
> Sep1 float32 uint8 ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of uint8 is not in the list
> Sep1 float32 bool ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of bool is not in the list
> Sep1 mixed_float16 int32 ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of int32 is not in the list
> Sep1 mixed_float16 uint8 ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of uint8 is not in the list
> Sep1 mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().  Value for attr 'T' of bool is not in the list
> MaxP float32 bool ERR InvalidArgumentError Exception encountered when calling MaxPooling2D.call().  Value for attr 'T' of bool is not in the list of
> MaxP mixed_float16 bool ERR InvalidArgumentError Exception encountered when calling MaxPooling2D.call().  Value for attr 'T' of bool is not in the list of
### jax
   72 /tmp/p_base_jax
   72 /tmp/p_new_jax
   72 /tmp/p_tensor_jax
  216 total
base ERR:
0
new-vs-tensor(base):
new ERR:
> Conv1D float32 int32 ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1D float32 uint8 ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1D float32 bool ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1D mixed_float16 int32 ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1D mixed_float16 uint8 ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1D mixed_float16 bool ERR TypeError Exception encountered when calling Conv1D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D float32 int32 ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D float32 uint8 ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D float32 bool ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D mixed_float16 int32 ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D mixed_float16 uint8 ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv2D mixed_float16 bool ERR TypeError Exception encountered when calling Conv2D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D float32 int32 ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D float32 uint8 ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D float32 bool ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D mixed_float16 int32 ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D mixed_float16 uint8 ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv3D mixed_float16 bool ERR TypeError Exception encountered when calling Conv3D.call().  lax.conv_general_dilated requires arguments to have the
> Conv1DT float32 int32 ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv1DT float32 uint8 ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv1DT float32 bool ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv1DT mixed_float16 int32 ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv1DT mixed_float16 uint8 ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv1DT mixed_float16 bool ERR TypeError Exception encountered when calling Conv1DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT float32 int32 ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT float32 uint8 ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT float32 bool ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT mixed_float16 int32 ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT mixed_float16 uint8 ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Conv2DT mixed_float16 bool ERR TypeError Exception encountered when calling Conv2DTranspose.call().  lax.conv_general_dilated requires arguments to
> Depth float32 int32 ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Depth float32 uint8 ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Depth float32 bool ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Depth mixed_float16 int32 ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Depth mixed_float16 uint8 ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Depth mixed_float16 bool ERR TypeError Exception encountered when calling DepthwiseConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep float32 int32 ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep float32 uint8 ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep float32 bool ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep mixed_float16 int32 ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep mixed_float16 uint8 ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep mixed_float16 bool ERR TypeError Exception encountered when calling SeparableConv2D.call().  lax.conv_general_dilated requires arguments to
> Sep1 float32 int32 ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to
> Sep1 float32 uint8 ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to
> Sep1 float32 bool ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to
> Sep1 mixed_float16 int32 ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to
> Sep1 mixed_float16 uint8 ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to
> Sep1 mixed_float16 bool ERR TypeError Exception encountered when calling SeparableConv1D.call().  lax.conv_general_dilated requires arguments to

~~~

**Result 19**

~~~
exit code 0, 510.0s
/tmp/run.sh: line 10: 30497 Killed                  KERAS_BACKEND=$b python -m pytest $g $IGN -q -rfE -p no:cacheprovider > /tmp/$2_${b}_$n.txt 2>&1
== base_jax_44d1.txt
=========== 13 failed, 1452 passed, 30 skipped in 505.70s (0:08:25) ============
keras/src/testing/test_utils_test.py::ClassDistributionTests::test_large_number_of_classes 1,13d0
< FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
< FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
< FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
< FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
< FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
< FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
< FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
< FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
< FAILED keras/src/utils/dataset_utils_test.py::DatasetUtilsTest::test_split_dataset_torch
< FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences
< FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_float
< FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_str
< FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_vector
== base_jax_7aac.txt
================= 1010 passed, 82 skipped in 669.84s (0:11:09) =================
============ 1 failed, 1016 passed, 82 skipped in 484.55s (0:08:04) ============
0a1
> FAILED keras/src/layers/normalization/spectral_normalization_test.py::SpectralNormalizationTest::test_basic_spectralnorm
== base_jax_f93f.txt
============ 231 passed, 22 skipped, 1 xfailed in 192.72s (0:03:12) ============
============ 231 passed, 22 skipped, 1 xfailed in 161.32s (0:02:41) ============
== base_numpy_44d1.txt
============ 5 failed, 1127 passed, 363 skipped in 82.49s (0:01:22) ============
============ 5 failed, 1127 passed, 363 skipped in 88.28s (0:01:28) ============
== base_numpy_7aac.txt
================= 686 passed, 406 skipped in 64.58s (0:01:04) ==================
================= 691 passed, 408 skipped in 61.72s (0:01:01) ==================
== base_numpy_f93f.txt
============ 163 passed, 83 skipped, 1 xpassed in 87.35s (0:01:27) =============
============ 163 passed, 83 skipped, 1 xpassed in 81.86s (0:01:21) =============
== base_tensorflow_44d1.txt
=========== 14 failed, 1426 passed, 55 skipped in 452.44s (0:07:32) ============
=========== 14 failed, 1426 passed, 55 skipped in 375.15s (0:06:15) ============
== base_tensorflow_7aac.txt
================= 1009 passed, 83 skipped in 410.03s (0:06:50) =================
============ 1 failed, 1015 passed, 83 skipped in 349.76s (0:05:49) ============
0a1
> FAILED keras/src/layers/normalization/spectral_normalization_test.py::SpectralNormalizationTest::test_basic_spectralnorm
== base_tensorflow_f93f.txt
============ 251 passed, 2 skipped, 1 xpassed in 110.16s (0:01:50) =============
============ 251 passed, 2 skipped, 1 xpassed in 105.40s (0:01:45) =============
 M keras/src/dtype_policies/dtype_policy.py
 M keras/src/layers/layer_test.py

~~~

**Solver note**

~~~
The dtype rule fixes the spectral norm test's integer input, but the probe shows the same regression in every conv layer and also crashed on the average pooling cases in the base copy too. I'm looking into both.


~~~

#### 20. bash

~~~
cd /testbed; tail -5 /tmp/err; grep -n "def test_basic_spectralnorm" -A45 keras/src/layers/normalization/spectral_normalization_test.py; grep -n "E  " /tmp/new_tensorflow_7aac.txt | head; for f in base_conv base_conv_transpose base_depthwise_conv base_separable_conv; do echo "== $f"; grep -n "^from\|^import" keras/src/layers/convolutional/$f.py; awk '/def call\(/{p=1} /def compute_output_shape/{p=0} p{print NR": "$0}' keras/src/layers/convolutional/$f.py; done; grep -rn "ops.conv\|ops.depthwise\|ops.separable\|def call" keras/src/layers --include=*.py | grep -v _test | grep "conv"
~~~

**Result 20**

~~~
exit code 0, 0.4s
  File "/tmp/layers_probe.py", line 31, in <module>
    f=mk()
  File "/tmp/layers_probe.py", line 14, in <lambda>
    "MaxP":(lambda:L.MaxPooling2D(),im),"AvgP":(lambda:L.AveragePooling2D(),im),"AvgP1":(lambda:L.AveragePooling1D(),seq),"GMax":(lambda:L.GlobalMaxPooling2D(),im),"GAvg":(lambda:L.GlobalAveragePooling2D(),im),
TypeError: __init__() missing 1 required positional argument: 'pool_size'
13:    def test_basic_spectralnorm(self):
14-        self.run_layer_test(
15-            layers.SpectralNormalization,
16-            init_kwargs={"layer": layers.Dense(2)},
17-            input_data=np.random.uniform(size=(10, 3, 4)),
18-            expected_output_shape=(10, 3, 2),
19-            expected_num_trainable_weights=2,
20-            expected_num_non_trainable_weights=1,
21-            expected_num_seed_generators=0,
22-            expected_num_losses=0,
23-            supports_masking=False,
24-        )
25-        self.run_layer_test(
26-            layers.SpectralNormalization,
27-            init_kwargs={"layer": layers.Embedding(10, 4)},
28-            input_data=np.random.randint(10, size=(10,)),
29-            expected_output_shape=(10, 4),
30-            expected_num_trainable_weights=1,
31-            expected_num_non_trainable_weights=1,
32-            expected_num_seed_generators=0,
33-            expected_num_losses=0,
34-            supports_masking=False,
35-            run_training_check=False,
36-        )
37-
38-    def test_invalid_power_iterations(self):
39-        with self.assertRaisesRegex(
40-            ValueError, "`power_iterations` should be greater than zero."
41-        ):
42-            layers.SpectralNormalization(layers.Dense(2), power_iterations=0)
43-
44-    def test_invalid_layer(self):
45-        layer = layers.SpectralNormalization(layers.ReLU())
46-        inputs = np.ones(shape=(4, 2))
47-        with self.assertRaisesRegex(
48-            ValueError, "object has no attribute 'kernel' nor 'embeddings'"
49-        ):
50-            layer(inputs)
51-
52-    def test_apply_layer(self):
53-        if backend.config.image_data_format() == "channels_last":
54-            images = np.ones((1, 2, 2, 1))
55-        else:
56-            images = np.ones((1, 1, 2, 2))
57-        sn_wrapper = layers.SpectralNormalization(
58-            layers.Conv2D(
1144:E   AssertionError: 'int64' != 'float16'
1145:E   - int64
1146:E   + float16
== base_conv
3:from keras.src import activations
4:from keras.src import constraints
5:from keras.src import initializers
6:from keras.src import ops
7:from keras.src import regularizers
8:from keras.src.backend import standardize_data_format
9:from keras.src.layers.input_spec import InputSpec
10:from keras.src.layers.layer import Layer
11:from keras.src.ops.operation_utils import compute_conv_output_shape
12:from keras.src.utils.argument_validation import standardize_padding
13:from keras.src.utils.argument_validation import standardize_tuple
242:     def call(self, inputs):
243:         outputs = self.convolution_op(
244:             inputs,
245:             self.kernel,
246:         )
247:         if self.use_bias:
248:             if self.data_format == "channels_last":
249:                 bias_shape = (1,) * (self.rank + 1) + (self.filters,)
250:             else:
251:                 bias_shape = (1, self.filters) + (1,) * self.rank
252:             bias = ops.reshape(self.bias, bias_shape)
253:             outputs += bias
254:
255:         if self.activation is not None:
256:             return self.activation(outputs)
257:         return outputs
258:
== base_conv_transpose
3:from keras.src import activations
4:from keras.src import constraints
5:from keras.src import initializers
6:from keras.src import ops
7:from keras.src import regularizers
8:from keras.src.backend import standardize_data_format
9:from keras.src.backend.common.backend_utils import (
12:from keras.src.layers.input_spec import InputSpec
13:from keras.src.layers.layer import Layer
14:from keras.src.utils.argument_validation import standardize_padding
15:from keras.src.utils.argument_validation import standardize_tuple
191:     def call(self, inputs):
192:         outputs = ops.conv_transpose(
193:             inputs,
194:             self.kernel,
195:             strides=list(self.strides),
196:             padding=self.padding,
197:             output_padding=self.output_padding,
198:             dilation_rate=self.dilation_rate,
199:             data_format=self.data_format,
200:         )
201:
202:         if self.use_bias:
203:             if self.data_format == "channels_last":
204:                 bias_shape = (1,) * (self.rank + 1) + (self.filters,)
205:             else:
206:                 bias_shape = (1, self.filters) + (1,) * self.rank
207:             bias = ops.reshape(self.bias, bias_shape)
208:             outputs += bias
209:
210:         if self.activation is not None:
211:             return self.activation(outputs)
212:         return outputs
213:
== base_depthwise_conv
3:from keras.src import activations
4:from keras.src import constraints
5:from keras.src import initializers
6:from keras.src import ops
7:from keras.src import regularizers
8:from keras.src.backend import standardize_data_format
9:from keras.src.layers.input_spec import InputSpec
10:from keras.src.layers.layer import Layer
11:from keras.src.ops.operation_utils import compute_conv_output_shape
12:from keras.src.utils.argument_validation import standardize_padding
13:from keras.src.utils.argument_validation import standardize_tuple
202:     def call(self, inputs):
203:         input_channel = self._get_input_channel(inputs.shape)
204:         outputs = ops.depthwise_conv(
205:             inputs,
206:             self.kernel,
207:             strides=self.strides,
208:             padding=self.padding,
209:             dilation_rate=self.dilation_rate,
210:             data_format=self.data_format,
211:         )
212:
213:         if self.use_bias:
214:             if self.data_format == "channels_last":
215:                 bias_shape = (1,) * (self.rank + 1) + (
216:                     self.depth_multiplier * input_channel,
217:                 )
218:             else:
219:                 bias_shape = (1, self.depth_multiplier * input_channel) + (
220:                     1,
221:                 ) * self.rank
222:             bias = ops.reshape(self.bias, bias_shape)
223:             outputs += bias
224:
225:         if self.activation is not None:
226:             return self.activation(outputs)
227:         return outputs
228:
== base_separable_conv
3:from keras.src import activations
4:from keras.src import constraints
5:from keras.src import initializers
6:from keras.src import ops
7:from keras.src import regularizers
8:from keras.src.backend import standardize_data_format
9:from keras.src.layers.input_spec import InputSpec
10:from keras.src.layers.layer import Layer
11:from keras.src.ops.operation_utils import compute_conv_output_shape
12:from keras.src.utils.argument_validation import standardize_padding
13:from keras.src.utils.argument_validation import standardize_tuple
218:     def call(self, inputs):
219:         outputs = ops.separable_conv(
220:             inputs,
221:             self.depthwise_kernel,
222:             self.pointwise_kernel,
223:             strides=self.strides,
224:             padding=self.padding,
225:             dilation_rate=self.dilation_rate,
226:             data_format=self.data_format,
227:         )
228:
229:         if self.use_bias:
230:             if self.data_format == "channels_last":
231:                 bias_shape = (1,) * (self.rank + 1) + (self.filters,)
232:             else:
233:                 bias_shape = (1, self.filters) + (1,) * self.rank
234:             bias = ops.reshape(self.bias, bias_shape)
235:             outputs += bias
236:
237:         if self.activation is not None:
238:             return self.activation(outputs)
239:         return outputs
240:
keras/src/layers/rnn/conv_lstm.py:232:    def call(self, inputs, states, training=False):
keras/src/layers/rnn/conv_lstm.py:310:        conv_out = ops.conv(
keras/src/layers/rnn/conv_lstm.py:331:        conv_out = ops.conv(
keras/src/layers/rnn/conv_lstm.py:526:    def call(self, sequences, initial_state=None, mask=None, training=False):
keras/src/layers/convolutional/base_conv.py:233:        return ops.conv(
keras/src/layers/convolutional/base_conv.py:242:    def call(self, inputs):
keras/src/layers/convolutional/base_separable_conv.py:218:    def call(self, inputs):
keras/src/layers/convolutional/base_separable_conv.py:219:        outputs = ops.separable_conv(
keras/src/layers/convolutional/conv1d.py:142:    def call(self, inputs):
keras/src/layers/convolutional/conv1d.py:149:        outputs = ops.conv(
keras/src/layers/convolutional/base_depthwise_conv.py:202:    def call(self, inputs):
keras/src/layers/convolutional/base_depthwise_conv.py:204:        outputs = ops.depthwise_conv(
keras/src/layers/convolutional/base_conv_transpose.py:191:    def call(self, inputs):
keras/src/layers/convolutional/base_conv_transpose.py:192:        outputs = ops.conv_transpose(
keras/src/layers/core/dense.py:438:            ops.convert_to_tensor(self._kernel),
keras/src/layers/core/dense.py:439:            ops.convert_to_tensor(self.kernel_scale),
keras/src/layers/core/dense.py:507:                ops.convert_to_tensor(self.inputs_scale),
keras/src/layers/core/dense.py:508:                ops.convert_to_tensor(self.inputs_amax_history),
keras/src/layers/core/dense.py:511:                ops.convert_to_tensor(self._kernel),
keras/src/layers/core/dense.py:512:                ops.convert_to_tensor(self.kernel_scale),
keras/src/layers/core/dense.py:513:                ops.convert_to_tensor(self.kernel_amax_history),
keras/src/layers/core/dense.py:522:            ops.convert_to_tensor(self.outputs_grad_scale),
keras/src/layers/core/dense.py:523:            ops.convert_to_tensor(self.outputs_grad_amax_history),
keras/src/layers/core/einsum_dense.py:552:            ops.convert_to_tensor(self._kernel),
keras/src/layers/core/einsum_dense.py:553:            ops.convert_to_tensor(self.kernel_scale),
keras/src/layers/core/einsum_dense.py:622:                ops.convert_to_tensor(self.inputs_scale),
keras/src/layers/core/einsum_dense.py:623:                ops.convert_to_tensor(self.inputs_amax_history),
keras/src/layers/core/einsum_dense.py:626:                ops.convert_to_tensor(self._kernel),
keras/src/layers/core/einsum_dense.py:627:                ops.convert_to_tensor(self.kernel_scale),
keras/src/layers/core/einsum_dense.py:628:                ops.convert_to_tensor(self.kernel_amax_history),
keras/src/layers/core/einsum_dense.py:637:            ops.convert_to_tensor(self.outputs_grad_scale),
keras/src/layers/core/einsum_dense.py:638:            ops.convert_to_tensor(self.outputs_grad_amax_history),
keras/src/layers/preprocessing/normalization.py:189:            mean = ops.convert_to_tensor(self.input_mean)
keras/src/layers/preprocessing/normalization.py:190:            variance = ops.convert_to_tensor(self.input_variance)
keras/src/layers/attention/attention.py:242:        return ops.convert_to_tensor(mask[0])

~~~

#### 21. bash

~~~
cd /testbed; for b in tensorflow jax; do echo "== $b"; awk '/^def (max_pool|average_pool|conv|depthwise_conv|separable_conv|conv_transpose|_conv|_conv_xla)\(/{p=1} /^def /&&!/^def (max_pool|average_pool|conv|depthwise_conv|separable_conv|conv_transpose|_conv|_conv_xla)\(/{p=0} p{print NR": "$0}' keras/src/backend/$b/nn.py | head -230; done; git log --oneline -6 -- keras/src/layers/convolutional/base_conv.py
~~~

**Result 21**

~~~
exit code 0, 0.4s
== tensorflow
133: def max_pool(
134:     inputs,
135:     pool_size,
136:     strides=None,
137:     padding="valid",
138:     data_format=None,
139: ):
140:     data_format = backend.standardize_data_format(data_format)
141:     strides = pool_size if strides is None else strides
142:     padding = padding.upper()
143:     tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
144:     if data_format == "channels_first":
145:         # Tensorflow pooling does not support `channels_first` format, so
146:         # we need to transpose to `channels_last` format.
147:         inputs = _transpose_spatial_inputs(inputs)
148:
149:     outputs = tf.nn.max_pool(
150:         inputs,
151:         pool_size,
152:         strides,
153:         padding,
154:         tf_data_format,
155:     )
156:     if data_format == "channels_first":
157:         outputs = _transpose_spatial_outputs(outputs)
158:     return outputs
159:
160:
161: def average_pool(
162:     inputs,
163:     pool_size,
164:     strides=None,
165:     padding="valid",
166:     data_format=None,
167: ):
168:     data_format = backend.standardize_data_format(data_format)
169:     strides = pool_size if strides is None else strides
170:     padding = padding.upper()
171:     tf_data_format = _convert_data_format("channels_last", len(inputs.shape))
172:     if data_format == "channels_first":
173:         # Tensorflow pooling does not support `channels_first` format, so
174:         # we need to transpose to `channels_last` format.
175:         inputs = _transpose_spatial_inputs(inputs)
176:
177:     outputs = tf.nn.avg_pool(
178:         inputs,
179:         pool_size,
180:         strides,
181:         padding,
182:         tf_data_format,
183:     )
184:     if data_format == "channels_first":
185:         outputs = _transpose_spatial_outputs(outputs)
186:     return outputs
187:
188:
221: def conv(
222:     inputs,
223:     kernel,
224:     strides=1,
225:     padding="valid",
226:     data_format=None,
227:     dilation_rate=1,
228: ):
229:     def _conv():
230:         tf_data_format = _convert_data_format(data_format, len(inputs.shape))
231:         return tf.nn.convolution(
232:             inputs,
233:             kernel,
234:             strides,
235:             padding.upper(),
236:             data_format=tf_data_format,
237:             dilations=dilation_rate,
238:         )
239:
240:     # Reason for making this function is in Tensorflow, `groups > 1` does not
241:     # work on CPU for `tf.nn.convolution`, but wrapping it by XLA works.
242:     @tf.function(jit_compile=True)
243:     def _conv_xla():
244:         return _conv()
245:
246:     data_format = backend.standardize_data_format(data_format)
247:     if data_format == "channels_last":
248:         channels = inputs.shape[-1]
249:     else:
250:         channels = inputs.shape[1]
251:     if channels != kernel.shape[-2]:
252:         # If kernel's in_channel does not match input's channels,  it indicates
253:         # convolution is broken down into groups.
254:         return _conv_xla()
255:     return _conv()
256:
257:
258: def depthwise_conv(
259:     inputs,
260:     kernel,
261:     strides=1,
262:     padding="valid",
263:     data_format=None,
264:     dilation_rate=1,
265: ):
266:     data_format = backend.standardize_data_format(data_format)
267:     num_spatial_dims = len(inputs.shape) - 2
268:     if num_spatial_dims > 2:
269:         raise ValueError(
270:             "`inputs` rank must be 3 (1D conv) or 4 (2D conv). Received: "
271:             "{inputs.ndim}."
272:         )
273:     # Because we use `tf.nn.depthwise_conv2d` for both 1D and 2D convs, we set
274:     # `tf_data_format` using 2D conv format.
275:     tf_data_format = _convert_data_format(data_format, 4)
276:     padding = padding.upper()
277:     if isinstance(strides, int):
278:         strides = (strides,) * num_spatial_dims
279:     if isinstance(dilation_rate, int):
280:         dilation_rate = (dilation_rate,) * num_spatial_dims
281:     if num_spatial_dims == 1:
282:         # 1D depthwise conv.
283:         if data_format == "channels_last":
284:             strides = (1,) + strides * 2 + (1,)
285:             spatial_start_dim = 1
286:         else:
287:             strides = (1, 1) + strides * 2
288:             spatial_start_dim = 2
289:         inputs = tf.expand_dims(inputs, spatial_start_dim)
290:         kernel = tf.expand_dims(kernel, axis=0)
291:
292:         dilation_rate = None if dilation_rate is None else (1,) + dilation_rate
293:
294:         outputs = tf.nn.depthwise_conv2d(
295:             inputs,
296:             kernel,
297:             strides,
298:             padding,
299:             data_format=tf_data_format,
300:             dilations=dilation_rate,
301:         )
302:         return tf.squeeze(outputs, [spatial_start_dim])
303:
304:     if data_format == "channels_last":
305:         strides = (1,) + strides + (1,)
306:         spatial_start_dim = 1
307:     else:
308:         strides = (1, 1) + strides
309:         spatial_start_dim = 2
310:     return tf.nn.depthwise_conv2d(
311:         inputs,
312:         kernel,
313:         strides,
314:         padding,
315:         data_format=tf_data_format,
316:         dilations=dilation_rate,
317:     )
318:
319:
320: def separable_conv(
321:     inputs,
322:     depthwise_kernel,
323:     pointwise_kernel,
324:     strides=1,
325:     padding="valid",
326:     data_format=None,
327:     dilation_rate=1,
328: ):
329:     data_format = backend.standardize_data_format(data_format)
330:     num_spatial_dims = len(inputs.shape) - 2
331:     if num_spatial_dims > 2:
332:         raise ValueError(
333:             "`num_spatial_dims` must be 1 or 2. Received: "
334:             f"num_spatial_dims={num_spatial_dims}."
335:         )
336:     # Because we use `tf.nn.separable_conv2d` for both 1D and 2D convs, we set
337:     # `tf_data_format` using 2D conv format.
338:     tf_data_format = _convert_data_format(data_format, 4)
339:     padding = padding.upper()
340:     if isinstance(strides, int):
341:         strides = (strides,) * num_spatial_dims
342:     if isinstance(dilation_rate, int):
343:         dilation_rate = (dilation_rate,) * num_spatial_dims
344:     if num_spatial_dims == 1:
345:         # 1D depthwise conv.
346:         if data_format == "channels_last":
347:             strides = (1,) + strides * 2 + (1,)
348:             spatial_start_dim = 1
349:         else:
350:             strides = (1, 1) + strides * 2
351:             spatial_start_dim = 2
352:         inputs = tf.expand_dims(inputs, spatial_start_dim)
353:         depthwise_kernel = tf.expand_dims(depthwise_kernel, axis=0)
354:         pointwise_kernel = tf.expand_dims(pointwise_kernel, axis=0)
355:         dilation_rate = None if dilation_rate is None else (1,) + dilation_rate
356:
357:         outputs = tf.nn.separable_conv2d(
358:             inputs,
359:             depthwise_kernel,
360:             pointwise_kernel,
361:             strides,
362:             padding,
363:             data_format=tf_data_format,
364:             dilations=dilation_rate,
365:         )
366:         return tf.squeeze(outputs, [spatial_start_dim])
367:
368:     if data_format == "channels_last":
369:         strides = (1,) + strides + (1,)
370:     else:
371:         strides = (1, 1) + strides
372:     return tf.nn.separable_conv2d(
373:         inputs,
374:         depthwise_kernel,
375:         pointwise_kernel,
376:         strides,
377:         padding,
378:         data_format=tf_data_format,
379:         dilations=dilation_rate,
380:     )
381:
382:
383: def conv_transpose(
384:     inputs,
385:     kernel,
386:     strides=1,
387:     padding="valid",
388:     output_padding=None,
389:     data_format=None,
390:     dilation_rate=1,
391: ):
392:     data_format = backend.standardize_data_format(data_format)
393:     tf_data_format = _convert_data_format(data_format, len(inputs.shape))
394:     kernel_size = kernel.shape[:-2]
== jax
153: def max_pool(
154:     inputs,
155:     pool_size,
156:     strides=None,
157:     padding="valid",
158:     data_format=None,
159: ):
160:     data_format = backend.standardize_data_format(data_format)
161:     num_spatial_dims = inputs.ndim - 2
162:     pool_size = _convert_to_spatial_operand(
163:         pool_size, num_spatial_dims, data_format
164:     )
165:     strides = pool_size if strides is None else strides
166:     strides = _convert_to_spatial_operand(
167:         strides, num_spatial_dims, data_format
168:     )
169:     return _pool(inputs, -jnp.inf, lax.max, pool_size, strides, padding)
170:
171:
172: def average_pool(
173:     inputs,
174:     pool_size,
175:     strides,
176:     padding,
177:     data_format=None,
178: ):
179:     data_format = backend.standardize_data_format(data_format)
180:     num_spatial_dims = inputs.ndim - 2
181:     pool_size = _convert_to_spatial_operand(
182:         pool_size, num_spatial_dims, data_format
183:     )
184:     strides = pool_size if strides is None else strides
185:     strides = _convert_to_spatial_operand(
186:         strides, num_spatial_dims, data_format
187:     )
188:
189:     pooled = _pool(inputs, 0.0, lax.add, pool_size, strides, padding)
190:     if padding == "valid":
191:         # Avoid the extra reduce_window.
192:         return pooled / math.prod(pool_size)
193:     else:
194:         # Count the number of valid entries at each input point, then use that
195:         # for computing average. Assumes that any two arrays of same shape will
196:         # be padded the same. Avoid broadcasting on axis where pooling is
197:         # skipped.
198:         shape = [
199:             (a if b != 1 else 1) for (a, b) in zip(inputs.shape, pool_size)
200:         ]
201:         window_counts = _pool(
202:             jnp.ones(shape, inputs.dtype),
203:             0.0,
204:             lax.add,
205:             pool_size,
206:             strides,
207:             padding,
208:         )
209:         return pooled / window_counts
210:
211:
237: def conv(
238:     inputs,
239:     kernel,
240:     strides=1,
241:     padding="valid",
242:     data_format=None,
243:     dilation_rate=1,
244: ):
245:     data_format = backend.standardize_data_format(data_format)
246:     num_spatial_dims = inputs.ndim - 2
247:     dimension_numbers = _convert_to_lax_conv_dimension_numbers(
248:         num_spatial_dims,
249:         data_format,
250:         transpose=False,
251:     )
252:     strides = _convert_to_spatial_operand(
253:         strides,
254:         num_spatial_dims,
255:         data_format,
256:         include_batch_and_channels=False,
257:     )
258:     dilation_rate = _convert_to_spatial_operand(
259:         dilation_rate,
260:         num_spatial_dims,
261:         data_format,
262:         include_batch_and_channels=False,
263:     )
264:     if data_format == "channels_last":
265:         channels = inputs.shape[-1]
266:     else:
267:         channels = inputs.shape[1]
268:     kernel_in_channels = kernel.shape[-2]
269:     if channels % kernel_in_channels > 0:
270:         raise ValueError(
271:             "The number of input channels must be evenly divisible by "
272:             f"kernel's in_channels. Received input channels {channels} and "
273:             f"kernel in_channels {kernel_in_channels}. "
274:         )
275:     feature_group_count = channels // kernel_in_channels
276:     return jax.lax.conv_general_dilated(
277:         convert_to_tensor(inputs),
278:         convert_to_tensor(kernel),
279:         strides,
280:         padding,
281:         rhs_dilation=dilation_rate,
282:         dimension_numbers=dimension_numbers,
283:         feature_group_count=feature_group_count,
284:     )
285:
286:
287: def depthwise_conv(
288:     inputs,
289:     kernel,
290:     strides=1,
291:     padding="valid",
292:     data_format=None,
293:     dilation_rate=1,
294: ):
295:     data_format = backend.standardize_data_format(data_format)
296:     num_spatial_dims = inputs.ndim - 2
297:     dimension_numbers = _convert_to_lax_conv_dimension_numbers(
298:         num_spatial_dims,
299:         data_format,
300:         transpose=False,
301:     )
302:     strides = _convert_to_spatial_operand(
303:         strides,
304:         num_spatial_dims,
305:         data_format,
306:         include_batch_and_channels=False,
307:     )
308:     dilation_rate = _convert_to_spatial_operand(
309:         dilation_rate,
310:         num_spatial_dims,
311:         data_format,
312:         include_batch_and_channels=False,
313:     )
314:     feature_group_count = (
315:         inputs.shape[-1] if data_format == "channels_last" else inputs.shape[1]
316:     )
317:     kernel = jnp.reshape(
318:         kernel,
319:         kernel.shape[:-2] + (1, feature_group_count * kernel.shape[-1]),
320:     )
321:     return jax.lax.conv_general_dilated(
322:         inputs,
323:         kernel,
324:         strides,
325:         padding,
326:         rhs_dilation=dilation_rate,
327:         dimension_numbers=dimension_numbers,
328:         feature_group_count=feature_group_count,
329:     )
330:
331:
332: def separable_conv(
333:     inputs,
334:     depthwise_kernel,
335:     pointwise_kernel,
336:     strides=1,
337:     padding="valid",
338:     data_format=None,
339:     dilation_rate=1,
340: ):
341:     data_format = backend.standardize_data_format(data_format)
342:     depthwise_conv_output = depthwise_conv(
343:         inputs,
344:         depthwise_kernel,
345:         strides,
346:         padding,
347:         data_format,
348:         dilation_rate,
349:     )
350:     return conv(
351:         depthwise_conv_output,
352:         pointwise_kernel,
353:         strides=1,
354:         padding="valid",
355:         data_format=data_format,
356:         dilation_rate=dilation_rate,
357:     )
358:
359:
360: def conv_transpose(
361:     inputs,
362:     kernel,
363:     strides=1,
364:     padding="valid",
365:     output_padding=None,
366:     data_format=None,
367:     dilation_rate=1,
368: ):
369:     data_format = backend.standardize_data_format(data_format)
370:     num_spatial_dims = inputs.ndim - 2
371:     padding_values = compute_conv_transpose_padding_args_for_jax(
372:         input_shape=inputs.shape,
373:         kernel_shape=kernel.shape,
374:         strides=strides,
375:         padding=padding,
376:         output_padding=output_padding,
377:         dilation_rate=dilation_rate,
378:     )
379:     dimension_numbers = _convert_to_lax_conv_dimension_numbers(
380:         num_spatial_dims,
381:         data_format,
382:         transpose=False,
383:     )
384:     strides = _convert_to_spatial_operand(
385:         strides,
386:         num_spatial_dims,
387:         data_format,
388:         include_batch_and_channels=False,
389:     )
390:     dilation_rate = _convert_to_spatial_operand(
391:         dilation_rate,
392:         num_spatial_dims,
393:         data_format,
394:         include_batch_and_channels=False,
395:     )
396:
397:     return jax.lax.conv_transpose(
398:         inputs,
399:         kernel,
400:         strides,
401:         padding=padding_values,
402:         rhs_dilation=dilation_rate,
403:         dimension_numbers=dimension_numbers,
404:         transpose_kernel=True,
405:     )
406:
407:
afc92f5b3 Fix keys of `save_own_variables` and `load_own_variables` (#19581)
1937d487b Generate API (#19530)

~~~

**Solver note**

~~~
`SpectralNormalization` casts its output back to the input dtype, which was already a problem for integer tensors and is now reachable with numpy ones. I'm fixing the probe first (it needs `pool_size` in this version) before deciding where the fix belongs.


~~~

#### 22. bash

~~~
{
 "command": "sed -i 's/L.AveragePooling2D()/L.AveragePooling2D(2)/;s/L.AveragePooling1D()/L.AveragePooling1D(2)/' /tmp/layers_probe.py\ncat > /tmp/p.sh <<'E'\nfor b in tensorflow jax; do export KERAS_BACKEND=$b\n(cd /tmp/base; python /tmp/layers_probe.py >/tmp/p_base_$b 2>/tmp/err_$b; python /tmp/layers_probe.py t >/tmp/p_tensor_$b 2>/dev/null); (cd /testbed; python /tmp/layers_probe.py >/tmp/p_new_$b 2>/dev/null)\ntail -1 /tmp/err_$b; echo \"### $b\"; wc -l /tmp/p_*_$b; echo \"base ERR: $(grep -c ERR /tmp/p_base_$b)\"; echo \"new-vs-tensor(base):\"; diff /tmp/p_tensor_$b /tmp/p_new_$b | cut -c1-150; echo \"base -> new:\"; join -j1 <(awk '{k=$1\"|\"$2\"|\"$3;$1=$2=$3=\"\";print k,$0}' /tmp/p_base_$b|sort) <(awk '{k=$1\"|\"$2\"|\"$3;$1=$2=$3=\"\";print k,\" => \"$0}' /tmp/p_new_$b|sort) | awk -F' => ' '{split($1,a,\" \");split($2,c,\" \"); if(a[2]\" \"a[3]!=c[1]\" \"c[2]) print}' | grep -v \"^[^ ]*|mixed\" | cut -c1-120; done\nE\nbash /tmp/p.sh; sed -n 85,130p /testbed/keras/src/layers/normalization/spectral_normalization.py",
 "timeout_s": 1800
}
~~~

**Result 22**

~~~
exit code 0, 79.6s
2026-12-23 11:55:15.075361: I tensorflow/core/framework/local_rendezvous.cc:407] Local rendezvous is aborting with status: INVALID_ARGUMENT: Input to reshape is a tensor with 1 values, but the requested shape has 4
### tensorflow
  384 /tmp/p_base_tensorflow
  384 /tmp/p_new_tensorflow
  384 /tmp/p_tensor_tensorflow
 1152 total
base ERR: 6
new-vs-tensor(base):
base -> new:
AAtt|float32|bool float32 28.8 => ERR InvalidArgumentError Exception encountered when calling AdditiveAttention.call().
AD|float32|bool float32 0.214 => ERR TypeError Exception encountered when calling AlphaDropout.call(). Cannot conver
AD|float32|int32 float32 6.42 => ERR TypeError Exception encountered when calling AlphaDropout.call(). Cannot conver
AD|float32|uint8 float32 6.42 => ERR TypeError Exception encountered when calling AlphaDropout.call(). Cannot conver
ActReg|float32|bool float32 6 => ERR TypeError Cannot convert 0.1 to EagerTensor of dtype int32
ActReg|float32|int32 float32 19 => ERR TypeError Cannot convert 0.0 to EagerTensor of dtype int32
ActReg|float32|uint8 float32 19 => ERR TypeError Cannot convert 0.0 to EagerTensor of dtype uint8
Act|float32|bool float32 5.05 => ERR ValueError Exception encountered when calling Activation.call(). `features.dtyp
Act|float32|int32 float32 18.8 => ERR ValueError Exception encountered when calling Activation.call(). `features.dty
Act|float32|uint8 float32 18.8 => ERR ValueError Exception encountered when calling Activation.call(). `features.dty
Add|float32|bool float32 12 => ERR InvalidArgumentError Exception encountered when calling Add.call(). Value for att
Add|float32|int32 float32 38 => int32 38
Add|float32|uint8 float32 38 => uint8 38
Att|float32|bool float32 34 => ERR InvalidArgumentError Exception encountered when calling Attention.call(). Value f
Att|float32|int32 float32 118 => ERR InvalidArgumentError Exception encountered when calling Attention.call(). Value
Att|float32|uint8 float32 118 => ERR InvalidArgumentError Exception encountered when calling Attention.call(). Value
Average|float32|bool float32 6 => ERR InvalidArgumentError Exception encountered when calling Average.call(). Value
Average|float32|int32 float32 19 => float64 19
AvgP1|float32|bool float32 14.5 => ERR InvalidArgumentError Exception encountered when calling AveragePooling1D.call().
AvgP1|float32|int32 float32 44.5 => ERR InvalidArgumentError Exception encountered when calling AveragePooling1D.call().
AvgP1|float32|uint8 float32 44.5 => ERR InvalidArgumentError Exception encountered when calling AveragePooling1D.call().
AvgP|float32|bool float32 50.2 => ERR InvalidArgumentError Exception encountered when calling AveragePooling2D.call().
AvgP|float32|int32 float32 187 => ERR InvalidArgumentError Exception encountered when calling AveragePooling2D.call().
AvgP|float32|uint8 float32 187 => ERR InvalidArgumentError Exception encountered when calling AveragePooling2D.call().
BN|float32|bool float32 201 => ERR InvalidArgumentError Exception encountered when calling BatchNormalization.call(). [
BN|float32|int32 float32 747 => ERR InvalidArgumentError Exception encountered when calling BatchNormalization.call().
BN|float32|uint8 float32 747 => ERR InvalidArgumentError Exception encountered when calling BatchNormalization.call().
Conv1DT|float32|bool float32 5.73 => ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call().
Conv1DT|float32|int32 float32 19.5 => ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call()
Conv1DT|float32|uint8 float32 19.5 => ERR InvalidArgumentError Exception encountered when calling Conv1DTranspose.call()
Conv1D|float32|bool float32 0.153 => ERR InvalidArgumentError Exception encountered when calling Conv1D.call(). Valu
Conv1D|float32|int32 float32 11 => ERR InvalidArgumentError Exception encountered when calling Conv1D.call(). cannot
Conv1D|float32|uint8 float32 11 => ERR InvalidArgumentError Exception encountered when calling Conv1D.call(). Value
Conv2DT|float32|bool float32 205 => ERR ValueError Exception encountered when calling Conv2DTranspose.call(). Incomp
Conv2DT|float32|int32 float32 768 => ERR ValueError Exception encountered when calling Conv2DTranspose.call(). Incom
Conv2DT|float32|uint8 float32 768 => ERR ValueError Exception encountered when calling Conv2DTranspose.call(). Incom
Conv2D|float32|bool float32 121 => ERR ValueError Exception encountered when calling Conv2D.call(). Incompatible typ
Conv2D|float32|int32 float32 426 => ERR ValueError Exception encountered when calling Conv2D.call(). Incompatible ty
Conv2D|float32|uint8 float32 426 => ERR ValueError Exception encountered when calling Conv2D.call(). Incompatible ty
Conv3D|float32|bool float32 108 => ERR ValueError Exception encountered when calling Conv3D.call(). Incompatible typ
Conv3D|float32|int32 float32 456 => ERR ValueError Exception encountered when calling Conv3D.call(). Incompatible ty
Conv3D|float32|uint8 float32 456 => ERR ValueError Exception encountered when calling Conv3D.call(). Incompatible ty
ConvLSTM1D|float32|bool float32 -0.786 => ERR InvalidArgumentError Exception encountered when calling ConvLSTMCell.call(
ConvLSTM1D|float32|int32 float32 -0.695 => ERR InvalidArgumentError Exception encountered when calling ConvLSTMCell.call
ConvLSTM1D|float32|uint8 float32 -0.695 => ERR InvalidArgumentError Exception encountered when calling ConvLSTMCell.call
Depth|float32|bool float32 29.1 => ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().
Depth|float32|int32 float32 128 => ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().
Depth|float32|uint8 float32 128 => ERR InvalidArgumentError Exception encountered when calling DepthwiseConv2D.call().
Dot|float32|bool float32 6 => bool 2
Dot|float32|int32 float32 57 => int32 57
Dot|float32|uint8 float32 57 => uint8 57
Dr
...[3244 characters omitted]...
ol float32 20 => ERR ValueError Exception encountered when calling SpatialDropout1D.call(). `x.dtype` m
SD|float32|int32 float32 70 => ERR ValueError Exception encountered when calling SpatialDropout1D.call(). `x.dtype`
SD|float32|uint8 float32 70 => ERR ValueError Exception encountered when calling SpatialDropout1D.call(). `x.dtype`
SN|float32|bool float32 -1.27 => bool 4
SN|float32|int32 float32 -2.72 => int32 -1
SN|float32|uint8 float32 -2.72 => uint8 255
Sep1|float32|bool float32 -0.0519 => ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().
Sep1|float32|int32 float32 0.256 => ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().
Sep1|float32|uint8 float32 0.256 => ERR InvalidArgumentError Exception encountered when calling SeparableConv1D.call().
Sep|float32|bool float32 8.51 => ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call(). [1
Sep|float32|int32 float32 30.5 => ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call(). [
Sep|float32|uint8 float32 30.5 => ERR InvalidArgumentError Exception encountered when calling SeparableConv2D.call(). [
Softmax|float32|bool float32 2 => ERR InvalidArgumentError Exception encountered when calling Softmax.call(). Value
Softmax|float32|int32 float32 2 => ERR InvalidArgumentError Exception encountered when calling Softmax.call(). Value
Softmax|float32|uint8 float32 2 => ERR InvalidArgumentError Exception encountered when calling Softmax.call(). Value
UpB|float32|bool float32 804 => ERR InvalidArgumentError Exception encountered when calling UpSampling2D.call(). Val
UpB|float32|int32 float32 2.99e+03 => int32 2.29e+03
UpB|float32|uint8 float32 2.99e+03 => uint8 2.29e+03
Up|float32|bool float32 804 => bool 804
Up|float32|int32 float32 2.99e+03 => int32 2.99e+03
Up|float32|uint8 float32 2.99e+03 => uint8 2.99e+03
Zero|float32|bool float32 201 => bool 201
Zero|float32|int32 float32 747 => int32 747
Zero|float32|uint8 float32 747 => uint8 747
  return jnp.asarray(x, dtype=dtype)
### jax
  384 /tmp/p_base_jax
  384 /tmp/p_new_jax
  384 /tmp/p_tensor_jax
 1152 total
base ERR: 6
new-vs-tensor(base):
base -> new:
AAtt|float32|bool float32 30.1 => float32 29.8
ActReg|float32|bool float32 6 => bool 6
ActReg|float32|int32 float32 19 => int32 19
ActReg|float32|uint8 float32 19 => uint8 19
Add|float32|bool float32 12 => bool 6
Add|float32|int32 float32 38 => int32 38
Add|float32|uint8 float32 38 => uint8 38
Att|float32|bool float32 34 => ERR TypeError Exception encountered when calling Attention.call(). sub does not accep
Att|float32|uint8 float32 118 => float32 nan
Average|float32|bool float32 6 => float32 3
AvgP1|float32|bool float32 14.5 => ERR TypeError Exception encountered when calling AveragePooling1D.call(). operand
AvgP|float32|bool float32 50.2 => ERR TypeError Exception encountered when calling AveragePooling2D.call(). operand
BN|float32|bool float32 201 => ERR TypeError Exception encountered when calling BatchNormalization.call(). neg does
Conv1DT|float32|bool float32 -5.34 => ERR TypeError Exception encountered when calling Conv1DTranspose.call(). lax.c
Conv1DT|float32|int32 float32 0.301 => ERR TypeError Exception encountered when calling Conv1DTranspose.call(). lax.
Conv1DT|float32|uint8 float32 0.301 => ERR TypeError Exception encountered when calling Conv1DTranspose.call(). lax.
Conv1D|float32|bool float32 -1.41 => ERR TypeError Exception encountered when calling Conv1D.call(). lax.conv_genera
Conv1D|float32|int32 float32 2.34 => ERR TypeError Exception encountered when calling Conv1D.call(). lax.conv_genera
Conv1D|float32|uint8 float32 2.34 => ERR TypeError Exception encountered when calling Conv1D.call(). lax.conv_genera
Conv2DT|float32|bool float32 29.2 => ERR TypeError Exception encountered when calling Conv2DTranspose.call(). lax.co
Conv2DT|float32|int32 float32 118 => ERR TypeError Exception encountered when calling Conv2DTranspose.call(). lax.co
Conv2DT|float32|uint8 float32 118 => ERR TypeError Exception encountered when calling Conv2DTranspose.call(). lax.co
Conv2D|float32|bool float32 11.5 => ERR TypeError Exception encountered when calling Conv2D.call(). lax.conv_general
Conv2D|float32|int32 float32 59.9 => ERR TypeError Exception encountered when calling Conv2D.call(). lax.conv_genera
Conv2D|float32|uint8 float32 59.9 => ERR TypeError Exception encountered when calling Conv2D.call(). lax.conv_genera
Conv3D|float32|bool float32 153 => ERR TypeError Exception encountered when calling Conv3D.call(). lax.conv_general_
Conv3D|float32|int32 float32 624 => ERR TypeError Exception encountered when calling Conv3D.call(). lax.conv_general
Conv3D|float32|uint8 float32 624 => ERR TypeError Exception encountered when calling Conv3D.call(). lax.conv_general
ConvLSTM1D|float32|bool float32 1.31 => ERR TypeError Exception encountered when calling ConvLSTMCell.call(). lax.co
ConvLSTM1D|float32|int32 float32 2.21 => ERR TypeError Exception encountered when calling ConvLSTMCell.call(). lax.c
ConvLSTM1D|float32|uint8 float32 2.21 => ERR TypeError Exception encountered when calling ConvLSTMCell.call(). lax.c
Depth|float32|bool float32 5.42 => ERR TypeError Exception encountered when calling DepthwiseConv2D.call(). lax.conv
Depth|float32|int32 float32 13.7 => ERR TypeError Exception encountered when calling DepthwiseConv2D.call(). lax.con
Depth|float32|uint8 float32 13.7 => ERR TypeError Exception encountered when calling DepthwiseConv2D.call(). lax.con
Dot|float32|bool float32 6 => bool 2
Dot|float32|int32 float32 57 => int32 57
Dot|float32|uint8 float32 57 => uint8 57
Dropout|float32|bool float32 4 => ERR TypeError Exception encountered when calling Dropout.call(). lax.select requir
Dropout|float32|int32 float32 8 => ERR TypeError Exception encountered when calling Dropout.call(). lax.select requi
Dropout|float32|uint8 float32 8 => ERR TypeError Exception encountered when calling Dropout.call(). lax.select requi
Flatten|float32|bool float32 201 => bool 201
Flatten|float32|int32 float32 747 => int32 747
Flatten|float32|uint8 float32 747 => uint8 747
GMax|float32|bool float32 6 => bool 6
GMax|float32|int32 float32 24 => int32 24
GMax|float32|uint8 float32 24 => uint8 24
GN|float32|uint8 float32 -1.35e-05 => float32 -1.11e-05
Mask|float32|bool float32 29 => bool 29
Mask|float32|int32 float32 89 => int32 89
Mask|float32|uint8 float32 89 => uint8 89
MaxP|float32|bool float32 90 => bool 90
MaxP|float32|int32 float32 331 => int32 331
MaxP|float32|uint8 float32 331 => uint8 331
PReLU|float32|bool float32 6 => ERR TypeError Exception encountered when calling PReLU.call(). neg does not accept d
ReLU|float32|bool float32 6 => int32 6
ReLU|float32|int32 float32 19 => int32 19
ReLU|float32|uint8 float32 19 => uint8 19
SD|float32|bool float32 14 => ERR TypeError Exception encountered when calling SpatialDropout1D.call(). lax.select r
SD|float32|int32 float32 58 => ERR TypeError Exception encountered when calling SpatialDropout1D.call(). lax.select
SD|float32|uint8 float32 58 => ERR TypeError Exception encountered when calling SpatialDropout1D.call(). lax.select
SN|float32|bool float32 -0.968 => bool 4
SN|float32|int32 float32 -6.5 => int32 -6
SN|float32|uint8 float32 -6.5 => uint8 0
Sep1|float32|bool float32 4.29 => ERR TypeError Exception encountered when calling SeparableConv1D.call(). lax.conv_
Sep1|float32|int32 float32 11.1 => ERR TypeError Exception encountered when calling SeparableConv1D.call(). lax.conv
Sep1|float32|uint8 float32 11.1 => ERR TypeError Exception encountered when calling SeparableConv1D.call(). lax.conv
Sep|float32|bool float32 -19.1 => ERR TypeError Exception encountered when calling SeparableConv2D.call(). lax.conv_
Sep|float32|int32 float32 -68.8 => ERR TypeError Exception encountered when calling SeparableConv2D.call(). lax.conv
Sep|float32|uint8 float32 -68.8 => ERR TypeError Exception encountered when calling SeparableConv2D.call(). lax.conv
Softmax|float32|bool float32 2 => ERR TypeError Exception encountered when calling Softmax.call(). sub does not acce
Softmax|float32|uint8 float32 2 => float32 nan
Up|float32|bool float32 804 => bool 804
Up|float32|int32 float32 2.99e+03 => int32 2.99e+03
Up|float32|uint8 float32 2.99e+03 => uint8 2.99e+03
Zero|float32|bool float32 201 => bool 201
Zero|float32|int32 float32 747 => int32 747
Zero|float32|uint8 float32 747 => uint8 747
            self.kernel.assign(new_kernel)

        output = self.layer(inputs)
        return ops.cast(output, inputs.dtype)

    def compute_output_shape(self, input_shape):
        return self.layer.compute_output_shape(input_shape)

    def normalized_weights(self):
        """Generate spectral normalized weights.

        This method returns the updated value for `self.kernel` with the
        spectral normalized value, so that the layer is ready for `call()`.
        """

        weights = ops.reshape(self.kernel, [-1, self.kernel_shape[-1]])
        vector_u = self.vector_u.value

        for _ in range(self.power_iterations):
            vector_v = normalize(
                ops.matmul(vector_u, ops.transpose(weights)), axis=None
            )
            vector_u = normalize(ops.matmul(vector_v, weights), axis=None)
        # vector_u = tf.stop_gradient(vector_u)
        # vector_v = tf.stop_gradient(vector_v)
        sigma = ops.matmul(
            ops.matmul(vector_v, weights), ops.transpose(vector_u)
        )
        kernel = ops.reshape(ops.divide(self.kernel, sigma), self.kernel_shape)
        return ops.cast(vector_u, self.vector_u.dtype), ops.cast(
            kernel, self.kernel.dtype
        )

    def get_config(self):
        config = {"power_iterations": self.power_iterations}
        base_config = super().get_config()
        return {**base_config, **config}

~~~

**Solver note**

~~~
The probe shows built-in layers already match backend tensors for int, uint8 and bool inputs, so I won't add per-layer casts. I'm fixing `SpectralNormalization`, which truncates its float output to the integer input dtype, and adding a test for it.


~~~

#### 23. edit

~~~
{
 "path": "/testbed/keras/src/layers/normalization/spectral_normalization.py",
 "old": "        return ops.cast(output, inputs.dtype)",
 "new": "        # Don't rely on `inputs.dtype` here: the inputs may be integers, e.g. when\n        # wrapping an `Embedding` layer.\n        return ops.cast(output, self.compute_dtype)"
}
~~~

**Result 23**

~~~
Edited /testbed/keras/src/layers/normalization/spectral_normalization.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/keras/src/layers/normalization/spectral_normalization_test.py",
 "old": "    def test_invalid_power_iterations(self):",
 "new": "    def test_integer_inputs(self):\n        embedding = layers.Embedding(10, 4)\n        layer = layers.SpectralNormalization(embedding)\n        x = np.array([1, 2, 3], dtype=\"int32\")\n        for inputs in (x, backend.convert_to_tensor(x)):\n            y = layer(inputs)\n            self.assertEqual(backend.standardize_dtype(y.dtype), \"float32\")\n            self.assertAllClose(y, embedding(x))\n\n    def test_invalid_power_iterations(self):"
}
~~~

**Result 24**

~~~
Edited /testbed/keras/src/layers/normalization/spectral_normalization_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest keras/src/layers/normalization keras/src/layers/layer_test.py keras/src/dtype_policies -q -p no:cacheprovider 2>&1 | grep -E \"^(FAILED|E  |ERROR)|passed|failed\"; done\nIGN=$(grep -rln \"^import torch\" keras/src --include=*_test.py | sed 's/^/--ignore=/')\nKERAS_BACKEND=jax python -m pytest keras/src --ignore=keras/src/layers --ignore=keras/src/ops --ignore=keras/src/applications --ignore=keras/src/random --ignore=keras/src/backend $IGN -q -rfE -p no:cacheprovider > /tmp/new_jax_44d1.txt 2>&1; tail -1 /tmp/new_jax_44d1.txt\ndiff <(grep -E \"^(FAILED|ERROR)\" /tmp/base_jax_44d1.txt | sed 's/ - .*//' | sort) <(grep -E \"^(FAILED|ERROR)\" /tmp/new_jax_44d1.txt | sed 's/ - .*//'| sort) && echo same\ngit diff keras/src/dtype_policies keras/src/layers/normalization/spectral_normalization.py; git status --short; awk 'length>80' keras/src/dtype_policies/dtype_policy.py keras/src/layers/normalization/spectral_normalization.py keras/src/layers/layer_test.py",
 "timeout_s": 3600
}
~~~

**Result 25**

~~~
exit code 0, 176.8s
== tensorflow
============================= 142 passed in 5.19s ==============================
== jax
============================= 142 passed in 14.79s =============================
== numpy
======================= 126 passed, 16 skipped in 3.17s ========================
=========== 13 failed, 1452 passed, 30 skipped in 133.14s (0:02:13) ============
same
diff --git a/keras/src/dtype_policies/dtype_policy.py b/keras/src/dtype_policies/dtype_policy.py
index a55eaa4c0..f93d15d0b 100644
--- a/keras/src/dtype_policies/dtype_policy.py
+++ b/keras/src/dtype_policies/dtype_policy.py
@@ -135,27 +135,36 @@ class DTypePolicy:
         return self._name

     def convert_input(self, x, autocast, dtype):
+        """Converts a layer input to a tensor, autocasting floats to `dtype`.
+
+        Only floating point inputs are ever autocast. Inputs of any other type
+        (e.g. integers and booleans) keep their dtype, whether they are backend
+        tensors, `KerasTensor`s or array-likes such as NumPy arrays.
+        """
         dtype = backend.standardize_dtype(dtype)
-        if backend.is_tensor(x):
-            if (
-                autocast
-                and backend.is_float_dtype(x.dtype)
-                and x.dtype != dtype
-            ):
-                x = backend.cast(x, dtype=dtype)
-            return x
-        elif backend.is_keras_tensor(x):
-            if (
-                autocast
-                and backend.is_float_dtype(x.dtype)
-                and x.dtype != dtype
-            ):
+        if backend.is_keras_tensor(x):
+            if self._should_cast(x, autocast, dtype):
                 x.dtype = dtype
             return x
-        elif hasattr(x, "__array__"):
-            return ops.convert_to_tensor(x, dtype=dtype)
+        if not backend.is_tensor(x):
+            if not hasattr(x, "__array__"):
+                return x
+            try:
+                x = ops.convert_to_tensor(x)
+            except (TypeError, ValueError):
+                # The array has no dtype that the backend can preserve (e.g. a
+                # NumPy array of `object`s), so an explicit one is required.
+                x = ops.convert_to_tensor(x, dtype=dtype)
+        if self._should_cast(x, autocast, dtype):
+            x = backend.cast(x, dtype=dtype)
         return x

+    def _should_cast(self, x, autocast, dtype):
+        if not autocast:
+            return False
+        x_dtype = backend.standardize_dtype(x.dtype)
+        return backend.is_float_dtype(x_dtype) and x_dtype != dtype
+
     def get_config(self):
         return {"name": self.name}

diff --git a/keras/src/layers/normalization/spectral_normalization.py b/keras/src/layers/normalization/spectral_normalization.py
index 727d6bb58..14c005a21 100644
--- a/keras/src/layers/normalization/spectral_normalization.py
+++ b/keras/src/layers/normalization/spectral_normalization.py
@@ -85,7 +85,9 @@ class SpectralNormalization(Wrapper):
             self.kernel.assign(new_kernel)

         output = self.layer(inputs)
-        return ops.cast(output, inputs.dtype)
+        # Don't rely on `inputs.dtype` here: the inputs may be integers, e.g. when
+        # wrapping an `Embedding` layer.
+        return ops.cast(output, self.compute_dtype)

     def compute_output_shape(self, input_shape):
         return self.layer.compute_output_shape(input_shape)
 M keras/src/dtype_policies/dtype_policy.py
 M keras/src/layers/layer_test.py
 M keras/src/layers/normalization/spectral_normalization.py
 M keras/src/layers/normalization/spectral_normalization_test.py
        # Don't rely on `inputs.dtype` here: the inputs may be integers, e.g. when

~~~

#### 26. edit

~~~
{
 "path": "/testbed/keras/src/layers/normalization/spectral_normalization.py",
 "old": "        # Don't rely on `inputs.dtype` here: the inputs may be integers, e.g. when\n        # wrapping an `Embedding` layer.",
 "new": "        # Don't rely on `inputs.dtype` here: the inputs may be integers, e.g.\n        # when wrapping an `Embedding` layer."
}
~~~

**Result 26**

~~~
Edited /testbed/keras/src/layers/normalization/spectral_normalization.py (1 replacement(s)).
~~~

#### 27. bash

~~~
cd /testbed; python -m pytest keras/src/layers/normalization/spectral_normalization_test.py keras/src/layers/layer_test.py -q -p no:cacheprovider 2>&1 | tail -1; rm -rf /tmp/base; git status --short
~~~

**Result 27**

~~~
exit code 0, 9.3s
============================== 36 passed in 2.97s ==============================
 M keras/src/dtype_policies/dtype_policy.py
 M keras/src/layers/layer_test.py
 M keras/src/layers/normalization/spectral_normalization.py
 M keras/src/layers/normalization/spectral_normalization_test.py

~~~

**Assistant**

~~~
The issue is fixed: integer and boolean numpy inputs now keep their dtype under every policy, and only float arrays are autocast. A model that takes a mix of float and int arrays now gets the ints as ints, as in Keras 2.

**Cause:** `DTypePolicy.convert_input` only cast floats when given backend tensors, but converted every numpy array to the policy's compute dtype. That also ignored `autocast=False`.

**Changes**
- **`dtype_policies/dtype_policy.py`:** numpy arrays now follow the same rule as tensors. Arrays of Python objects have no usable dtype, so they still convert to the compute dtype as before.
- **`layers/normalization/spectral_normalization.py`:** this layer cast its output back to the input's dtype. With integer inputs, such as when wrapping an `Embedding`, that truncated the result to ints. It now returns the compute dtype.

**Tests:** I added tests for:
- mixed inputs under four policies, including keyword arguments and empty arrays
- `autocast=False`
- object arrays
- a model with mixed inputs, called directly and through `predict` and `fit`
- the spectral normalization case

They pass on TensorFlow, JAX and numpy (the `predict`/`fit` test is skipped on numpy). In the existing suites I ran (layers, models, trainers, utils and similar), the only failures are ones that also occur without my change. Torch isn't installed here, so that backend and the test files that import it were not run. I also left out the `ops`, `backend`, `random` and `applications` suites.

**Behaviour change:** some layers only worked on integer numpy arrays because of the silent cast. Calling `Conv2D` directly on a `uint8` image array now raises an error, and `Add` returns ints. In a probe of about 60 built-in layers on TensorFlow and JAX, numpy inputs now give the same result as integer tensors already did. Anyone affected can cast to float first or add a `Rescaling` layer. This may be worth a release note.
~~~

Session completed.
