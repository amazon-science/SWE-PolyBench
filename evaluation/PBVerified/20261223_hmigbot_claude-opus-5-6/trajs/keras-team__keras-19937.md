# keras-team__keras-19937

Local evaluation result: resolved.

Submitted patch SHA-256: `643dc3995e6816fb902da5bd6d77900d3e3550824a81d0a955149ccf5d69e89f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat keras/src/losses/loss.py keras/src/dtype_policies/dtype_policy.py keras/src/dtype_policies/__init__.py; cat ~/.keras/keras.json; echo $KERAS_BACKEND
~~~

**Result 1**

~~~
exit code 0, 0.2s
309f2c9c8 Make TF seed int64 to avoid device placement issues
272af9c26 configure random seed dtype based on backend (#19928)
98198c17d Fix `ops.tril` and `ops.triu` for tensorflow backend (#19931)
from keras.src import backend
from keras.src import ops
from keras.src import tree
from keras.src.api_export import keras_export
from keras.src.saving.keras_saveable import KerasSaveable
from keras.src.utils.naming import auto_name


@keras_export(["keras.Loss", "keras.losses.Loss"])
class Loss(KerasSaveable):
    """Loss base class.

    To be implemented by subclasses:

    * `call()`: Contains the logic for loss calculation using `y_true`,
        `y_pred`.

    Example subclass implementation:

    ```python
    class MeanSquaredError(Loss):
        def call(self, y_true, y_pred):
            return ops.mean(ops.square(y_pred - y_true), axis=-1)
    ```
    """

    def __init__(self, name=None, reduction="sum_over_batch_size", dtype=None):
        self.name = name or auto_name(self.__class__.__name__)
        self.reduction = standardize_reduction(reduction)
        self.dtype = dtype or backend.floatx()

    def __call__(self, y_true, y_pred, sample_weight=None):
        in_mask = getattr(y_pred, "_keras_mask", None)

        with ops.name_scope(self.name):
            y_pred = tree.map_structure(
                lambda x: ops.convert_to_tensor(x, dtype=self.dtype), y_pred
            )
            y_true = tree.map_structure(
                lambda x: ops.convert_to_tensor(x, dtype=self.dtype), y_true
            )

            losses = self.call(y_true, y_pred)
            out_mask = getattr(losses, "_keras_mask", None)

            if in_mask is not None and out_mask is not None:
                mask = in_mask & out_mask
            elif in_mask is not None:
                mask = in_mask
            elif out_mask is not None:
                mask = out_mask
            else:
                mask = None

            return reduce_weighted_values(
                losses,
                sample_weight=sample_weight,
                mask=mask,
                reduction=self.reduction,
                dtype=self.dtype,
            )

    def call(self, y_true, y_pred):
        raise NotImplementedError

    def get_config(self):
        return {"name": self.name, "reduction": self.reduction}

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def _obj_type(self):
        return "Loss"


def standardize_reduction(reduction):
    allowed = {"sum_over_batch_size", "sum", None, "none"}
    if reduction not in allowed:
        raise ValueError(
            "Invalid value for argument `reduction`. "
            f"Expected one of {allowed}. Received: "
            f"reduction={reduction}"
        )
    return reduction


def squeeze_or_expand_to_same_rank(x1, x2, expand_rank_1=True):
    """Squeeze/expand last dim if ranks differ from expected by exactly 1."""
    x1_rank = len(x1.shape)
    x2_rank = len(x2.shape)
    if x1_rank == x2_rank:
        return x1, x2
    if x1_rank == x2_rank + 1:
        if x1.shape[-1] == 1:
            if x2_rank == 1 and expand_rank_1:
                x2 = ops.expand_dims(x2, axis=-1)
            else:
                x1 = ops.squeeze(x1, axis=-1)
    if x2_rank == x1_rank + 1:
        if x2.shape[-1] == 1:
            if x1_rank == 1 and expand_rank_1:
                x1 = ops.expand_dims(x1, axis=-1)
            else:
                x2 = ops.squeeze(x2, axis=-1)
    return x1, x2


def reduce_values(values, reduction="sum_over_batch_size"):
    if (
        reduction is None
        or reduction == "none"
        or tuple(values.shape) == ()
        or tuple(values.shape) == (0,)
    ):
        return values
    loss = ops.sum(values)
    if reduction == "sum_over_batch_size":
        loss /= ops.cast(
            ops.prod(ops.convert_to_tensor(ops.shape(values), dtype="int32")),
            loss.dtype,
        )
    return loss


def reduce_weighted_values(
    values,
    sample_weight=None,
    mask=None,
    reduction="sum_over_batch_size",
    dtype=None,
):
    reduction = standardize_reduction(reduction)

    values = ops.convert_to_tensor(values, dtype=dtype)
    if sample_weight is not None:
        sample_weight = ops.convert_to_tensor(sample_weight, dtype=dtype)
    if mask is not None:
        mask = ops.convert_to_tensor(mask, dtype=dtype)

    # Merge mask and sample weight into sample weight.
    sample_weight = apply_mask(
        sample_weight, mask, dtype=values.dtype, reduction=reduction
    )

    if sample_weight is not None:
        sample_weight = ops.cast(sample_weight, values.dtype)
        # Update dimensions of `sample_weight` to match `losses`.
        values, sample_weight = squeeze_or_expand_to_same_rank(
            values, sample_weight
        )
        values = values * sample_weight

    # Apply reduction function to the individual weighted losses.
    loss = reduce_values(values, reduction)
    return loss


def apply_mask(sample_weight, mask, dtype, reduction):
    """Applies any mask on predictions to sample weights."""
    if mask is not None:
        mask = ops.cast(mask, dtype=dtype)
        if reduction == "sum_over_batch_size":
            # Valid entries have weight `total/valid`, while invalid ones
            # have 0. When summed over batch, they will be reduced to:
            #
            # mean(loss * sample_weight * total / valid)
            #   = sum(loss * sample_weight * total / valid) / total
            #   = sum(loss * sample_weight) / total * total / valid
            #   = sum(loss * sample_weight) / valid
            total = ops.cast(
                ops.prod(ops.convert_to_tensor(ops.shape(mask), dtype="int32")),
                dtype,
            )
            valid = ops.sum(mask)  # May be 0!
            mask *= total / (valid + backend.epsilon())

        if sample_weight is not None:
            sample_weight = ops.cast(sample_weight, dtype=dtype)

...[6558 characters omitted]...
hasattr(x, "__array__"):
            try:
                x = backend.convert_to_tensor(x)
            except TypeError:
                x = backend.convert_to_tensor(x, dtype=dtype)
            if self._should_cast(x, autocast, dtype):
                x = backend.cast(x, dtype=dtype)
            return x
        return x

    def get_config(self):
        return {"name": self.name}

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def __repr__(self):
        class_name = self.__class__.__name__
        if class_name == "FloatDTypePolicy":
            class_name = "DTypePolicy"
        return f'<{class_name} "{self._name}">'

    def __eq__(self, other):
        if self.__class__ in (DTypePolicy, FloatDTypePolicy):
            if type(other) not in (DTypePolicy, FloatDTypePolicy):
                return False
        else:
            if type(other) is not self.__class__:
                return False
        return self._name == other._name

    def _should_cast(self, x, autocast, dtype):
        x_dtype = backend.standardize_dtype(x.dtype)
        if autocast and backend.is_float_dtype(x_dtype) and x_dtype != dtype:
            return True
        else:
            return False


@keras_export(
    ["keras.FloatDTypePolicy", "keras.dtype_policies.FloatDTypePolicy"]
)
class FloatDTypePolicy(DTypePolicy):
    # An alias for `DTypePolicy`
    pass


@keras_export("keras.dtype_policies.QuantizedDTypePolicy")
class QuantizedDTypePolicy(DTypePolicy):
    def __init__(self, mode, source_name=None):
        # Use the global dtype policy if `source_name` is not specified
        if source_name is None:
            source_name = dtype_policy().name
        name = f"{mode}_from_{source_name}"
        self._compute_dtype, self._variable_dtype = self._parse_name(
            source_name
        )
        self._check_quantization_mode(mode, self._compute_dtype)

        self._name = name
        self._source_name = source_name
        self._quantization_mode = mode

    def __eq__(self, other):
        if super().__eq__(other) is False:
            return False
        return (
            self._quantization_mode == other._quantization_mode
            and self._source_name == other._source_name
        )

    def get_config(self):
        return {
            "mode": self._quantization_mode,
            "source_name": self._source_name,
        }

    def _check_quantization_mode(self, mode, compute_dtype):
        if mode not in QUANTIZATION_MODES:
            raise ValueError(
                "Invalid quantization mode. "
                f"Expected one of {QUANTIZATION_MODES}. "
                f"Received: mode={mode}"
            )
        if compute_dtype == "float16" and mode == "int8":
            raise ValueError(
                f"Quantization mode='{mode}' doesn't work well with "
                "compute_dtype='float16'."
            )


@keras_export("keras.dtype_policies.QuantizedFloat8DTypePolicy")
class QuantizedFloat8DTypePolicy(QuantizedDTypePolicy):
    default_amax_history_length = 1024

    def __init__(self, mode, source_name=None, amax_history_length=1024):
        super().__init__(mode=mode, source_name=source_name)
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

    def __eq__(self, other):
        if super().__eq__(other) is False:
            return False
        return self._amax_history_length == other._amax_history_length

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
                policy = DTypePolicy(policy)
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
        policy = DTypePolicy(backend.floatx())
        set_dtype_policy(policy)
    return policy


def _get_quantized_dtype_policy_by_str(policy):
    if not isinstance(policy, str):
        raise TypeError(f"`policy` must be a string. Received: policy={policy}")
    if not policy.startswith(QUANTIZATION_MODES):
        raise ValueError(
            "`policy` is incompatible with the current supported quantization."
        )
    split_name = policy.split("_from_")
    if len(split_name) != 2:
        raise ValueError(
            "Cannot convert `policy` into a valid pair (`mode`, `source_name`) "
            "to instantiate `QuantizedDTypePolicy`. "
            f"Received: policy={policy}"
        )
    mode, source_name = split_name
    if policy.startswith("int8"):
        return QuantizedDTypePolicy(mode, source_name)
    elif policy.startswith("float8"):
        return QuantizedFloat8DTypePolicy(mode, source_name)
    else:
        raise NotImplementedError
from keras.src import backend
from keras.src.api_export import keras_export
from keras.src.dtype_policies import dtype_policy
from keras.src.dtype_policies.dtype_policy import QUANTIZATION_MODES
from keras.src.dtype_policies.dtype_policy import DTypePolicy
from keras.src.dtype_policies.dtype_policy import FloatDTypePolicy
from keras.src.dtype_policies.dtype_policy import QuantizedDTypePolicy
from keras.src.dtype_policies.dtype_policy import QuantizedFloat8DTypePolicy
from keras.src.dtype_policies.dtype_policy_map import DTypePolicyMap

ALL_OBJECTS = {
    DTypePolicy,
    FloatDTypePolicy,
    QuantizedDTypePolicy,
    QuantizedFloat8DTypePolicy,
    DTypePolicyMap,
}
ALL_OBJECTS_DICT = {cls.__name__: cls for cls in ALL_OBJECTS}


@keras_export("keras.dtype_policies.serialize")
def serialize(dtype_policy):
    """Serializes `DTypePolicy` instance.

    Args:
        dtype_policy: A Keras `DTypePolicy` instance.

    Returns:
        `DTypePolicy` configuration dictionary.
    """
    from keras.src.saving import serialization_lib

    return serialization_lib.serialize_keras_object(dtype_policy)


@keras_export("keras.dtype_policies.deserialize")
def deserialize(config, custom_objects=None):
    """Deserializes a serialized `DTypePolicy` instance.

    Args:
        config: `DTypePolicy` configuration.
        custom_objects: Optional dictionary mapping names (strings) to custom
            objects (classes and functions) to be considered during
            deserialization.

    Returns:
        A Keras `DTypePolicy` instance.
    """
    from keras.src.saving import serialization_lib

    return serialization_lib.deserialize_keras_object(
        config,
        module_objects=ALL_OBJECTS_DICT,
        custom_objects=custom_objects,
    )


@keras_export("keras.dtype_policies.get")
def get(identifier):
    """Retrieves a Keras `DTypePolicy` instance.

    The `identifier` may be the string name of a `DTypePolicy` class.

    >>> policy = dtype_policies.get("mixed_bfloat16")
    >>> type(policy)
    <class '...DTypePolicy'>

    You can also specify `config` of the dtype policy to this function by
    passing dict containing `class_name` and `config` as an identifier. Also
    note that the `class_name` must map to a `DTypePolicy` class

    >>> identifier = {"class_name": "DTypePolicy",
    ...               "config": {"name": "float32"}}
    >>> policy = dtype_policies.get(identifier)
    >>> type(policy)
    <class '...DTypePolicy'>

    Args:
        identifier: A dtype policy identifier. One of `None` or string name of a
            `DTypePolicy` or `DTypePolicy` configuration dictionary or a
            `DTypePolicy` instance.

    Returns:
        A Keras `DTypePolicy` instance.
    """
    from keras.src.dtype_policies.dtype_policy import (
        _get_quantized_dtype_policy_by_str,
    )

    if identifier is None:
        return dtype_policy.dtype_policy()
    if isinstance(identifier, DTypePolicy):
        return identifier
    if isinstance(identifier, dict):
        return deserialize(identifier)
    if isinstance(identifier, str):
        if identifier.startswith(QUANTIZATION_MODES):
            return _get_quantized_dtype_policy_by_str(identifier)
        else:
            return DTypePolicy(identifier)
    try:
        return DTypePolicy(backend.standardize_dtype(identifier))
    except:
        raise ValueError(
            "Cannot interpret `dtype` argument. Expected a string "
            f"or an instance of DTypePolicy. Received: dtype={identifier}"
        )
cat: /root/.keras/keras.json: No such file or directory


~~~

#### 2. bash

~~~
cd /testbed; grep -rn "dtype" keras/src/losses/losses.py keras/src/metrics/metric.py keras/src/metrics/reduction_metrics.py keras/src/losses/loss_test.py keras/src/metrics/metric_test.py| head -150; grep -rn "DTypePolicy\|dtype_policies" keras/src --include=*.py -l; grep -n "def standardize_dtype" -B25 -A30 keras/src/backend/common/variables.py; grep -n "__eq__\|__hash__" -r keras/src --include=*.py
~~~

**Result 2**

~~~
exit code 0, 0.2s
keras/src/losses/losses.py:18:        dtype=None,
keras/src/losses/losses.py:21:        super().__init__(name=name, reduction=reduction, dtype=dtype)
keras/src/losses/losses.py:57:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:67:        dtype=None,
keras/src/losses/losses.py:70:            mean_squared_error, name=name, reduction=reduction, dtype=dtype
keras/src/losses/losses.py:92:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:102:        dtype=None,
keras/src/losses/losses.py:105:            mean_absolute_error, name=name, reduction=reduction, dtype=dtype
keras/src/losses/losses.py:127:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:137:        dtype=None,
keras/src/losses/losses.py:143:            dtype=dtype,
keras/src/losses/losses.py:165:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:175:        dtype=None,
keras/src/losses/losses.py:181:            dtype=dtype,
keras/src/losses/losses.py:212:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:223:        dtype=None,
keras/src/losses/losses.py:229:            dtype=dtype,
keras/src/losses/losses.py:261:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:272:        dtype=None,
keras/src/losses/losses.py:275:            huber, name=name, reduction=reduction, dtype=dtype, delta=delta
keras/src/losses/losses.py:299:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:306:        self, reduction="sum_over_batch_size", name="log_cosh", dtype=None
keras/src/losses/losses.py:308:        super().__init__(log_cosh, name=name, reduction=reduction, dtype=dtype)
keras/src/losses/losses.py:332:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:339:        self, reduction="sum_over_batch_size", name="hinge", dtype=None
keras/src/losses/losses.py:341:        super().__init__(hinge, name=name, reduction=reduction, dtype=dtype)
keras/src/losses/losses.py:365:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:372:        self, reduction="sum_over_batch_size", name="squared_hinge", dtype=None
keras/src/losses/losses.py:375:            squared_hinge, name=name, reduction=reduction, dtype=dtype
keras/src/losses/losses.py:399:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:409:        dtype=None,
keras/src/losses/losses.py:412:            categorical_hinge, name=name, reduction=reduction, dtype=dtype
keras/src/losses/losses.py:438:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:445:        self, reduction="sum_over_batch_size", name="kl_divergence", dtype=None
keras/src/losses/losses.py:448:            kl_divergence, name=name, reduction=reduction, dtype=dtype
keras/src/losses/losses.py:470:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:477:        self, reduction="sum_over_batch_size", name="poisson", dtype=None
keras/src/losses/losses.py:479:        super().__init__(poisson, name=name, reduction=reduction, dtype=dtype)
keras/src/losses/losses.py:514:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:560:    array([0.235, 1.496], dtype=float32)
keras/src/losses/losses.py:578:        dtype=None,
keras/src/losses/losses.py:584:            dtype=dtype,
keras/src/losses/losses.py:650:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:729:    array([0.0017 1.1561], dtype=float32)
keras/src/losses/losses.py:736:    array([0.0004 0.8670], dtype=float32)
keras/src/losses/losses.py:749:        dtype=None,
keras/src/losses/losses.py:755:            dtype=dtype,
keras/src/losses/losses.py:807:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:837:    array([0.0513, 2.303], dtype=float32)
keras/src/losses/losses.py:854:        dtype=None,
keras/src/losses/losses.py:860:            dtype=dtype,
keras/src/losses/losses.py:944:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:974:    array([3.2058331e-05, 4.6627346e-01], dtype=float32)
keras/src/losses/losses.py:993:        dtype=None,
keras/src/losses/losses.py:1000:            dtype=dtype,
keras/src/losses/losses.py:1048:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:1076:    array([0.0513, 2.303], dtype=float32)
keras/src/losses/losses.py:1092:        dtype=None,
keras/src/losses/losses.py:1098:            dtype=dtype,
keras/src/losses/losses.py:1165:    y_true = ops.cast(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1202:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/losses/losses.py:1243:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/losses/losses.py:1246:    zero = ops.cast(0.0, y_pred.dtype)
keras/src/losses/losses.py:1284:    y_true = ops.convert_to_tensor(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1321:    y_true = ops.convert_to_tensor(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1365:    y_true = ops.convert_to_tensor(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1366:    epsilon = ops.convert_to_tensor(backend.epsilon(), dtype=y_pred.dtype)
keras/src/losses/losses.py:1412:    y_true = ops.convert_to_tensor(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1452:    y_true = ops.convert_to_tensor(y_true, dtype=y_pred.dtype)
keras/src/losses/losses.py:1493:    y_true = ops.convert_to_tensor(y_true, dtype=y_
...[1301 characters omitted]...
1847:        valid_mask = ops.not_equal(y_true, ops.cast(ignore_class, y_pred.dtype))
keras/src/losses/losses.py:1848:        y_true = y_true * ops.cast(valid_mask, y_true.dtype)
keras/src/losses/losses.py:1850:            ops.expand_dims(valid_mask, -1), y_pred.dtype
keras/src/losses/losses.py:1904:    array([0.916 , 0.714], dtype=float32)
keras/src/losses/losses.py:1907:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/losses/losses.py:1981:    array([0.330, 0.206], dtype=float32)
keras/src/losses/losses.py:1984:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/losses/losses.py:2020:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:2030:        dtype=None,
keras/src/losses/losses.py:2032:        super().__init__(ctc, name=name, reduction=reduction, dtype=dtype)
keras/src/losses/losses.py:2069:    input_length = input_length * ops.ones((batch_length,), dtype="int32")
keras/src/losses/losses.py:2071:        ops.sum(y_true != mask_index, axis=-1), dtype="int32"
keras/src/losses/losses.py:2095:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:2113:    array([0.5, 0.75757575], shape=(2,), dtype=float32)
keras/src/losses/losses.py:2118:    array(0.6164384, shape=(), dtype=float32)
keras/src/losses/losses.py:2125:    array([0.5, 0.75757575], shape=(2,), dtype=float32)
keras/src/losses/losses.py:2134:        dtype=None,
keras/src/losses/losses.py:2140:            dtype=dtype,
keras/src/losses/losses.py:2171:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/losses/losses.py:2206:        dtype: The dtype of the loss's computations. Defaults to `None`, which
keras/src/losses/losses.py:2225:        dtype=None,
keras/src/losses/losses.py:2231:            dtype=dtype,
keras/src/losses/losses.py:2271:    y_true = ops.cast(y_true, y_pred.dtype)
keras/src/metrics/metric.py:16:        dtype: (Optional) data type of the metric result.
keras/src/metrics/metric.py:73:            values = ops.cast(values, self.dtype)
keras/src/metrics/metric.py:75:                sample_weight = ops.cast(sample_weight, self.dtype)
keras/src/metrics/metric.py:87:    def __init__(self, dtype=None, name=None):
keras/src/metrics/metric.py:89:        self._dtype = dtype or backend.floatx()
keras/src/metrics/metric.py:109:            v.assign(ops.zeros(v.shape, dtype=v.dtype))
keras/src/metrics/metric.py:180:    def dtype(self):
keras/src/metrics/metric.py:181:        return self._dtype
keras/src/metrics/metric.py:187:        self, shape, initializer, dtype=None, aggregation="sum", name=None
keras/src/metrics/metric.py:195:                dtype=dtype,
keras/src/metrics/metric.py:204:    def add_weight(self, shape=(), initializer=None, dtype=None, name=None):
keras/src/metrics/metric.py:207:            shape=shape, initializer=initializer, dtype=dtype, name=name
keras/src/metrics/metric.py:224:        return {"name": self.name, "dtype": self.dtype}
keras/src/metrics/reduction_metrics.py:10:def reduce_to_samplewise_values(values, sample_weight, reduce_fn, dtype):
keras/src/metrics/reduction_metrics.py:11:    dtype = dtype or backend.floatx()
keras/src/metrics/reduction_metrics.py:13:    values = ops.cast(values, dtype=dtype)
keras/src/metrics/reduction_metrics.py:15:        sample_weight = ops.convert_to_tensor(sample_weight, dtype=dtype)
keras/src/metrics/reduction_metrics.py:19:                sample_weight, mask, dtype=dtype, reduction="sum"
keras/src/metrics/reduction_metrics.py:59:        dtype: (Optional) data type of the metric result.
keras/src/metrics/reduction_metrics.py:74:    def __init__(self, name="sum", dtype=None):
keras/src/metrics/reduction_metrics.py:75:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/reduction_metrics.py:79:            dtype=self.dtype,
keras/src/metrics/reduction_metrics.py:85:            values, sample_weight, reduce_fn=ops.sum, dtype=self.dtype
keras/src/metrics/reduction_metrics.py:93:        return ops.cast(self.total, self.dtype)
keras/src/metrics/reduction_metrics.py:108:        dtype: (Optional) data type of the metric result.
keras/src/metrics/reduction_metrics.py:124:    def __init__(self, name="mean", dtype=None):
keras/src/metrics/reduction_metrics.py:125:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/reduction_metrics.py:129:            dtype=self.dtype,
keras/src/metrics/reduction_metrics.py:135:            dtype=self.dtype,
keras/src/metrics/reduction_metrics.py:141:            values, sample_weight, reduce_fn=ops.mean, dtype=self.dtype
keras/src/metrics/reduction_metrics.py:150:        self.count.assign_add(ops.cast(num_samples, dtype=self.dtype))
keras/src/metrics/reduction_metrics.py:158:            self.total, ops.cast(self.count, dtype=self.dtype)
keras/src/metrics/reduction_metrics.py:184:        dtype: (Optional) data type of the metric result.
keras/src/metrics/reduction_metrics.py:188:    def __init__(self, fn, name=None, dtype=None, **kwargs):
keras/src/metrics/reduction_metrics.py:189:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/reduction_metrics.py:207:                sample_weight, mask, dtype=self.dtype, reduction="sum"
keras/src/losses/loss_test.py:52:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:58:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:64:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:90:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:99:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:109:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/losses/loss_test.py:117:        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
keras/src/models/model.py
keras/src/dtype_policies/dtype_policy_test.py
keras/src/dtype_policies/dtype_policy_map.py
keras/src/dtype_policies/__init__.py
keras/src/dtype_policies/dtype_policy.py
keras/src/dtype_policies/dtype_policy_map_test.py
keras/src/ops/operation.py
keras/src/ops/operation_test.py
keras/src/layers/layer_test.py
keras/src/layers/core/dense.py
keras/src/layers/core/embedding.py
keras/src/layers/core/einsum_dense.py
keras/src/layers/attention/multi_head_attention_test.py
keras/src/layers/layer.py
keras/src/layers/reshaping/zero_padding1d_test.py
keras/src/layers/reshaping/zero_padding2d_test.py
keras/src/layers/reshaping/zero_padding3d_test.py
keras/src/applications/imagenet_utils_test.py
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
533-                # `tf.TensorShape` may contain `Dimension` objects.
534-                # We need to convert the items in it to either int or `None`
535-                shape = shape.as_list()
536-        shape = tuple(shape)
537-
keras/src/dtype_policies/dtype_policy.py:190:    def __eq__(self, other):
keras/src/dtype_policies/dtype_policy.py:231:    def __eq__(self, other):
keras/src/dtype_policies/dtype_policy.py:232:        if super().__eq__(other) is False:
keras/src/dtype_policies/dtype_policy.py:280:    def __eq__(self, other):
keras/src/dtype_policies/dtype_policy.py:281:        if super().__eq__(other) is False:
keras/src/legacy/saving/serialization.py:202:            # `AbstractBaseClass` that has not overridden `__hash__`), a
keras/src/legacy/saving/serialization.py:217:            # `AbstractBaseClass` that has not overridden `__hash__`), a
keras/src/backend/common/variables.py:364:    def __eq__(self, other):
keras/src/backend/common/variables.py:366:        return value.__eq__(self._convert_to_tensor(other, dtype=value.dtype))
keras/src/backend/common/variables_test.py:401:    def test__eq__(self):
keras/src/backend/common/variables_test.py:404:        self.assertAllClose(v.__eq__(np.array([1, 2])), np.array([True, True]))
keras/src/backend/torch/core.py:149:    def __eq__(self, other):
keras/src/backend/torch/core.py:151:            return super().__eq__(other)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1,185p keras/src/dtype_policies/dtype_policy.py; cat keras/src/dtype_policies/dtype_policy_map.py | sed -n 60,300p
~~~

**Result 3**

~~~
exit code 0, 0.1s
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

    def __init__(self, name=None):
        # Use the global dtype policy if `name` is not specified
        if name is None:
            name = dtype_policy().name
        self._name = name
        self._compute_dtype, self._variable_dtype = self._parse_name(name)
        self._quantization_mode = None

    def _parse_name(self, name):
        """Parses a `DTypePolicy` name into a compute and variable dtype.

        Args:
            name: The name of the policy.

        Returns:
            The `(compute_dtype, variable_dtype)` pair.
        """
        if not isinstance(name, str):
            raise TypeError(
                "'name' must be a string, such as 'mixed_float16'. "
                f"Received: name={name} (of type {type(name)})"
            )
        if name == "mixed_float16":
            return "float16", "float32"
        elif name == "mixed_bfloat16":
            return "bfloat16", "float32"
        try:
            dtype = backend.standardize_dtype(name)
            return dtype, dtype
        except ValueError:
            raise ValueError(
                f"Cannot convert '{name}' to a mixed precision "
                "DTypePolicy. Valid policies include 'mixed_float16', "
                "'mixed_bfloat16', and the name of any float dtype such as "
                "'float32'."
            )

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

    @property
    def quantization_mode(self):
        """The quantization mode of this policy.

        Returns:
            The quantization mode of this policy, as a string. If this policy is
            not quantized, it will return `None`.
        """
        return self._quantization_mode

    def convert_input(self, x, autocast, dtype):
        """Converts the input dtype based on `autocast` and `dtype`.

        Note that `x` can be a tensor, symbolic tensor or numpy array, and this
        method will keep integer inputs untouched and only apply casting to
        floats.
        """

        dtype = backend.standardize_dtype(dtype)
        if backend.is_tensor(x):
            if self._should_cast(x, autocast, dtype):
                x = backend.cast(x, dtype=dtype)
            return x
        elif backend.is_keras_tensor(x):
            if self._should_cast(x, autocast, dtype):
                x = ops.cast(x, dtype=dtype)
            return x
        elif hasattr(x, "__array__"):
            try:
                x = backend.convert_to_tensor(x)
            except TypeError:
                x = backend.convert_to_tensor(x, dtype=dtype)
            if self._should_cast(x, autocast, dtype):
                x = backend.cast(x, dtype=dtype)
            return x
        return x

    def get_config(self):
        return {"name": self.name}

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def __repr__(self):
        class_name = self.__class__.__name__
            instances. Defaults to `None`
    """

    def __init__(self, default_policy=None, policy_map=None):
        if isinstance(default_policy, DTypePolicyMap):
            raise ValueError("`default_policy` cannot be a `DTypePolicyMap`.")
        if policy_map is not None and not isinstance(policy_map, dict):
            raise TypeError(
                "If specified, `policy_map` must be a dict. "
                f"Received: policy_map={policy_map} of type {type(policy_map)}"
            )
        self._default_policy_arg = default_policy
        self._default_policy = dtype_policies.get(default_policy)
        self._policy_map = policy_map or dict()

    @property
    def name(self):
        return "map_" + self.default_policy._name

    @property
    def default_policy(self):
        """The default dtype policy.

        If `default_policy` is not specified in the constructor, this property
        will be `keras.config.dtype_policy()`.
        """
        return dtype_policies.get(self._default_policy)

    @property
    def variable_dtype(self):
        return self.default_policy.variable_dtype

    @property
    def compute_dtype(self):
        return self.default_policy.compute_dtype

    @property
    def quantization_mode(self):
        return self.default_policy.quantization_mode

    def __getitem__(self, key):
        """Retrieves the corresponding `DTypePolicy` by the string key.

        When there isn't an exact match, all the existing keys in the map
        will be treated as a regex and map against the input key again. When
        there are multiple matches for the regex, an `ValueError` will be
        raised. Returns `self.default_policy` if there isn't any match found.

        Args:
            key: String key to query a `DTypePolicy`.

        Returns:
            Corresponding `DTypePolicy` based on the query.
        """
        if key in self._policy_map:
            return self._policy_map[key]

        matching_keys = []
        for k in self._policy_map:
            if re.search(k, key):
                matching_keys.append(k)
        if len(matching_keys) > 1:
            raise ValueError(
                f"Path '{key}' matches multiple dtype policy "
                f"specification keys: {matching_keys}. Please make "
                "sure each path only matches at most "
                "one dtype policy specification key in the DTypePolicyMap."
            )
        elif len(matching_keys) == 1:
            return self._policy_map[matching_keys[0]]
        return self.default_policy

    def __setitem__(self, key, policy):
        """Insert `DTypePolicy` to the `DTypePolicyMap`.

        Args:
            key: String key for the `DTypePolicy`.
            policy: The `DTypePolicy`.
        """
        if key in self._policy_map:
            raise ValueError(
                f"{key} already exist in the DTypePolicyMap with "
                f"value {self._policy_map[key]}. Please make sure to "
                "not use duplicated keys."
            )
        try:
            policy = dtype_policies.get(policy)
        except Exception:
            raise ValueError(
                "Cannot interpret the assigned value by "
                "`keras.dtype_policies.get`. "
                f"Received: {policy} of type {type(policy)}"
            )
        self._policy_map[key] = policy

    def __delitem__(self, key):
        # Let the dict to handle the key missing error
        return self._policy_map.pop(key)

    def __contains__(self, key):
        return key in self._policy_map

    def get_config(self):
        from keras.src.saving import serialization_lib

        policy_map = self._policy_map
        if self._default_policy_arg is None:
            # `default_policy=None` enables us to defer to
            # `keras.config.dtype_policy()` during loading.
            # To support this feature, we can set `_name` and `_source_name` to
            # `None` in `DTypePolicy` and `QuantizedDTypePolicy`,
            # respectively.
            for policy in policy_map.values():
                if isinstance(policy, dtype_policies.QuantizedDTypePolicy):
                    policy._name = None
                    policy._source_name = None
                elif isinstance(policy, dtype_policies.DTypePolicy):
                    policy._name = None
        return {
            "default_policy": self._default_policy_arg,
            "policy_map": serialization_lib.serialize_keras_object(policy_map),
        }

    @classmethod
    def from_config(cls, config, custom_objects=None):
        from keras.src.saving import serialization_lib

        config = config.copy()
        config["policy_map"] = serialization_lib.deserialize_keras_object(
            config["policy_map"], custom_objects=custom_objects
        )
        return cls(**config)

    def __len__(self):
        return len(self._policy_map)

    def __iter__(self):
        return iter(self._policy_map)

    def __repr__(self):
        default_policy = (
            self._default_policy.name
            if self._default_policy is not None
            else None
        )
        mapping = []
        for k, v in self._policy_map.items():
            mapping.append((k, v.name))
        return (
            f"<DTypePolicyMap at {hex(id(self))} "
            f"default_policy={default_policy}, "
            f"mapping={mapping}>"
        )

~~~

#### 4. bash

~~~
cd /testbed; cat keras/src/losses/loss_test.py | sed -n 1,80p; tail -60 keras/src/losses/loss_test.py; sed -n 1,60p keras/src/metrics/metric_test.py; tail -60 keras/src/metrics/metric_test.py; sed -n 1,12p keras/src/metrics/metric.py; sed -n 80,232p keras/src/metrics/metric.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
import pickle

import numpy as np
import pytest

from keras.src import backend
from keras.src import losses as losses_module
from keras.src import ops
from keras.src import testing
from keras.src.losses.loss import Loss
from keras.src.losses.loss import squeeze_or_expand_to_same_rank


class ExampleLoss(Loss):
    def call(self, y_true, y_pred):
        return (y_true - y_pred) ** 2


class LossTest(testing.TestCase):
    def test_squeeze_or_expand(self):
        x1 = ops.ones((3,))
        x2 = ops.ones((3, 1))
        x1, x2 = squeeze_or_expand_to_same_rank(x1, x2)
        self.assertEqual(ops.shape(x1), (3, 1))
        self.assertEqual(ops.shape(x2), (3, 1))

        x1 = ops.ones((3, 2))
        x2 = ops.ones((3, 2, 1))
        x1, x2 = squeeze_or_expand_to_same_rank(x1, x2)
        self.assertEqual(ops.shape(x1), (3, 2))
        self.assertEqual(ops.shape(x2), (3, 2))

        x1 = ops.ones((3,))
        x2 = ops.ones((3, 1))
        x2, x1 = squeeze_or_expand_to_same_rank(x2, x1)
        self.assertEqual(ops.shape(x1), (3, 1))
        self.assertEqual(ops.shape(x2), (3, 1))

        x1 = ops.ones((3, 2))
        x2 = ops.ones((3, 2, 1))
        x2, x1 = squeeze_or_expand_to_same_rank(x2, x1)
        self.assertEqual(ops.shape(x1), (3, 2))
        self.assertEqual(ops.shape(x2), (3, 2))

    def test_reduction(self):
        y_true = np.array([1.0, 0.0, 1.0, 0.0])
        y_pred = np.array([0.1, 0.2, 0.3, 0.4])

        # No reduction
        loss_fn = ExampleLoss(reduction=None)
        loss = loss_fn(y_true, y_pred)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
        self.assertAllClose((y_true - y_pred) ** 2, loss)

        # sum
        loss_fn = ExampleLoss(reduction="sum")
        loss = loss_fn(y_true, y_pred)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
        self.assertAllClose(np.sum((y_true - y_pred) ** 2), loss)

        # sum_over_batch_size
        loss_fn = ExampleLoss(reduction="sum_over_batch_size")
        loss = loss_fn(y_true, y_pred)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
        self.assertAllClose(np.sum((y_true - y_pred) ** 2) / 4, loss)

        # bad reduction
        with self.assertRaisesRegex(ValueError, "Invalid value for argument"):
            ExampleLoss(reduction="abc")

    @pytest.mark.skipif(
        backend.backend() == "numpy",
        reason="Numpy backend does not support masking.",
    )
    def test_mask(self):
        mask = np.array([True, False, True, True])
        y_true = np.array([1.0, 0.0, 1.0, 0.0])
        y_pred = np.array([0.1, 0.2, 0.3, 0.4])

        masked_y_true = np.array([1.0, 1.0, 0.0])
                y_true = np.expand_dims(y_true, -1)
                y_pred = np.expand_dims(y_pred, -1)

            masked_sample_weight = np.array([0.4, 0.2, 0.1])
            masked_y_true = np.array([1.0, 1.0, 0.0])
            masked_y_pred = np.array([0.1, 0.3, 0.4])

            mask = ops.convert_to_tensor(mask)
            y_true = ops.convert_to_tensor(y_true)
            y_pred = ops.convert_to_tensor(y_pred)
            y_pred._keras_mask = mask

            loss_fn = ExampleLoss()
            loss = loss_fn(y_true, y_pred, sample_weight=sample_weight)
            self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
            self.assertAllClose(
                np.sum(
                    masked_sample_weight * (masked_y_true - masked_y_pred) ** 2
                )
                / 3,
                loss,
            )

    def test_mixed_dtypes(self):
        sample_weight = np.array([0.4, 0.3, 0.2, 0.1], dtype="float64")
        y_true = np.array([1.0, 0.0, 1.0, 0.0], dtype="int32")
        y_pred = np.array([0.1, 0.2, 0.3, 0.4], dtype="float32")

        loss_fn = ExampleLoss()
        loss = loss_fn(y_true, y_pred, sample_weight=sample_weight)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float32")
        self.assertAllClose(
            np.sum(sample_weight * (y_true - y_pred) ** 2) / 4,
            loss,
        )

    def test_pickle(self):
        loss = losses_module.get("mse")
        loss = pickle.loads(pickle.dumps(loss))
        self.assertEqual(loss, losses_module.mean_squared_error)

    def test_get_method(self):
        loss = losses_module.get("mse")
        self.assertEqual(loss, losses_module.mean_squared_error)

        loss = losses_module.get(None)
        self.assertEqual(loss, None)

        with self.assertRaises(ValueError):
            losses_module.get("typo")

    def test_dtype_arg(self):
        y_true = np.array([1.0, 0.0, 1.0, 0.0], dtype="float32")
        y_pred = np.array([0.1, 0.2, 0.3, 0.4], dtype="float32")

        # Note: we use float16 and not float64 to test this because
        # JAX will map float64 to float32.
        loss_fn = ExampleLoss(dtype="float16")
        loss = loss_fn(y_true, y_pred)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float16")
import pickle

import numpy as np

from keras.src import backend
from keras.src import initializers
from keras.src import metrics as metrics_module
from keras.src import ops
from keras.src import testing
from keras.src.metrics.metric import Metric


class ExampleMetric(Metric):
    def __init__(self, name="mean_square_error", dtype=None):
        super().__init__(name=name, dtype=dtype)
        self.sum = self.add_variable(
            name="sum", shape=(), initializer=initializers.Zeros()
        )
        self.total = self.add_variable(
            name="total",
            shape=(),
            initializer=initializers.Zeros(),
            dtype="int32",
        )

    def update_state(self, y_true, y_pred):
        y_true = ops.convert_to_tensor(y_true)
        y_pred = ops.convert_to_tensor(y_pred)
        sum = ops.sum((y_true - y_pred) ** 2)
        self.sum.assign(self.sum + sum)
        batch_size = ops.shape(y_true)[0]
        self.total.assign(self.total + batch_size)

    def result(self):
        return self.sum / (ops.cast(self.total, dtype="float32") + 1e-7)

    def reset_state(self):
        self.sum.assign(0.0)
        self.total.assign(0)


class MetricTest(testing.TestCase):
    def test_end_to_end_flow(self):
        metric = ExampleMetric(name="mse")
        self.assertEqual(metric.name, "mse")
        self.assertEqual(len(metric.variables), 2)

        num_samples = 20
        y_true = np.random.random((num_samples, 3))
        y_pred = np.random.random((num_samples, 3))
        batch_size = 8
        for b in range(0, num_samples // batch_size + 1):
            y_true_batch = y_true[b * batch_size : (b + 1) * batch_size]
            y_pred_batch = y_pred[b * batch_size : (b + 1) * batch_size]
            metric.update_state(y_true_batch, y_pred_batch)

        self.assertAllClose(metric.total, 20)
        result = metric.result()
        self.assertAllClose(
            result, np.sum((y_true - y_pred) ** 2) / num_samples

        # In nested structured
        metric = ExampleMetric(name="mse")
        metric.more_vars = {"a": [backend.Variable(0.0), backend.Variable(1.0)]}
        self.assertEqual(len(metric.variables), 4)

    def test_submetric_tracking(self):
        # Plain attr
        metric = ExampleMetric(name="mse")
        metric.submetric = ExampleMetric(name="submse")
        self.assertEqual(len(metric.variables), 4)

        # In list
        metric = ExampleMetric(name="mse")
        metric.submetrics = [
            ExampleMetric(name="submse1"),
            ExampleMetric(name="submse2"),
        ]
        self.assertEqual(len(metric.variables), 6)

        # In dict
        metric = ExampleMetric(name="mse")
        metric.submetrics = {
            "1": ExampleMetric(name="submse1"),
            "2": ExampleMetric(name="submse2"),
        }
        self.assertEqual(len(metric.variables), 6)

        # Two levels deep
        metric = ExampleMetric(name="mse")
        metric.submetric = ExampleMetric(name="submse")
        metric.submetric.submetric = ExampleMetric(name="subsubmse")
        self.assertEqual(len(metric.variables), 6)

    def test_serialization(self):
        self.run_class_serialization_test(
            ExampleMetric(name="mse"),
            custom_objects={"ExampleMetric": ExampleMetric},
        )

    def test_pickle(self):
        metric = metrics_module.get("mse")
        reloaded = pickle.loads(pickle.dumps(metric))
        self.assertIsInstance(reloaded, metrics_module.MeanSquaredError)

    def test_get_method(self):
        metric = metrics_module.get("mse")
        self.assertIsInstance(metric, metrics_module.MeanSquaredError)

        metric = metrics_module.get("mean_squared_error")
        self.assertIsInstance(metric, metrics_module.MeanSquaredError)

        metric = metrics_module.get("categorical_accuracy")
        self.assertIsInstance(metric, metrics_module.CategoricalAccuracy)

        metric = metrics_module.get(None)
        self.assertEqual(metric, None)

        with self.assertRaises(ValueError):
            metrics_module.get("typo")
from keras.src import backend
from keras.src import initializers
from keras.src import ops
from keras.src.api_export import keras_export
from keras.src.saving.keras_saveable import KerasSaveable
from keras.src.utils.naming import auto_name
from keras.src.utils.tracking import Tracker


@keras_export(["keras.Metric", "keras.metrics.Metric"])
class Metric(KerasSaveable):
    """Encapsulates metric logic and state.
            self.true_positives.assign(self.true_positives + ops.sum(values))

        def result(self):
            return self.true_positives
    ```
    """

    def __init__(self, dtype=None, name=None):
        self.name = name or auto_name(self.__class__.__name__)
        self._dtype = dtype or backend.floatx()
        self._metrics = []
        self._variables = []
        self._tracker = Tracker(
            {
                "variables": (
                    lambda x: isinstance(x, backend.Variable),
                    self._variables,
                ),
                "metrics": (lambda x: isinstance(x, Metric), self._metrics),
            }
        )

    def reset_state(self):
        """Reset all of the metric state variables.

        This function is called between epochs/steps,
        when a metric is evaluated during training.
        """
        for v in self.variables:
            v.assign(ops.zeros(v.shape, dtype=v.dtype))

    def update_state(self, *args, **kwargs):
        """Accumulate statistics for the metric."""
        raise NotImplementedError

    def stateless_update_state(self, metric_variables, *args, **kwargs):
        if len(metric_variables) != len(self.variables):
            raise ValueError(
                "Argument `metric_variables` must be a list of tensors "
                f"corresponding 1:1 to {self.__class__.__name__}().variables. "
                f"Received list with length {len(metric_variables)}, but "
                f"expected {len(self.variables)} variables."
            )
        # Gather variable mapping
        mapping = list(zip(self.variables, metric_variables))

        # Call in stateless scope
        with backend.StatelessScope(state_mapping=mapping) as scope:
            self.update_state(*args, **kwargs)

        # Gather updated variables
        metric_variables = []
        for v in self.variables:
            new_v = scope.get_current_value(v)
            if new_v is not None:
                metric_variables.append(new_v)
            else:
                metric_variables.append(v)
        return metric_variables

    def result(self):
        """Compute the current metric value.

        Returns:
            A scalar tensor, or a dictionary of scalar tensors.
        """
        raise NotImplementedError

    def stateless_result(self, metric_variables):
        if len(metric_variables) != len(self.variables):
            raise ValueError(
                "Argument `metric_variables` must be a list of tensors "
                f"corresponding 1:1 to {self.__class__.__name__}().variables. "
                f"Received list with length {len(metric_variables)}, but "
                f"expected {len(self.variables)} variables."
            )
        # Gather variable mapping
        mapping = list(zip(self.variables, metric_variables))

        # Call in stateless scope
        with backend.StatelessScope(state_mapping=mapping):
            res = self.result()
        return res

    def stateless_reset_state(self):
        # Call in stateless scope
        with backend.StatelessScope() as scope:
            self.reset_state()

        # Gather updated variables
        metric_variables = []
        for v in self.variables:
            new_v = scope.get_current_value(v)
            if new_v is not None:
                metric_variables.append(new_v)
            else:
                metric_variables.append(v)
        return metric_variables

    @property
    def dtype(self):
        return self._dtype

    def _obj_type(self):
        return "Metric"

    def add_variable(
        self, shape, initializer, dtype=None, aggregation="sum", name=None
    ):
        self._check_super_called()
        with backend.name_scope(self.name.replace("/", ">"), caller=self):
            initializer = initializers.get(initializer)
            variable = backend.Variable(
                initializer=initializer,
                shape=shape,
                dtype=dtype,
                trainable=False,
                aggregation=aggregation,
                name=name,
            )
        # Prevent double-tracking
        self._tracker.add_to_store("variables", variable)
        return variable

    def add_weight(self, shape=(), initializer=None, dtype=None, name=None):
        # Backwards compatibility alias
        return self.add_variable(
            shape=shape, initializer=initializer, dtype=dtype, name=name
        )

    @property
    def variables(self):
        variables = list(self._variables)
        for metric in self._metrics:
            variables.extend(metric.variables)
        return variables

    def __call__(self, *args, **kwargs):
        self._check_super_called()
        self.update_state(*args, **kwargs)
        return self.result()

    def get_config(self):
        """Return the serializable config of the metric."""
        return {"name": self.name, "dtype": self.dtype}

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def __setattr__(self, name, value):
        # Track Variables, Layers, Metrics
        if hasattr(self, "_tracker"):

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "_dtype\b\|\.dtype = \|dtype or \|dtype=dtype" keras/src/metrics keras/src/losses keras/src/trainers keras/src/optimizers keras/src/legacy --include=*.py | grep -v _test | grep -v "losses/losses.py" ; grep -rn "super().__init__" -A3 keras/src/metrics --include=*metrics.py | grep -n dtype | wc -l; grep -n "hash\|__eq__\|assertEqual(.*policy" keras/src/dtype_policies/*_test.py; grep -n "standardize_dtype" keras/src/backend/common/*_test.py keras/src/backend/*/core.py; python -c "
import tensorflow, jax, torch, keras; print(keras.__file__, keras.backend.backend())" 2>&1 | tail -3
~~~

#### 6. bash

~~~
cd /testbed; git log --oneline -8 -- keras/src/dtype_policies/dtype_policy.py keras/src/losses/loss.py keras/src/metrics/metric.py keras/src/backend/common/variables.py; grep -rn "PYTHON_DTYPES_MAP" keras/src --include=*.py; git log -S"PYTHON_DTYPES_MAP.get" --oneline; grep -n "dtype" keras/src/layers/layer.py keras/src/ops/operation.py | head -80; grep -n "class LossWrapper\|class LossFunctionWrapper" -A45 keras/src/losses/losses.py; sed -n 175,235p keras/src/metrics/reduction_metrics.py
~~~

**Result 5**

~~~
exit code 0, 8.4s
keras/src/metrics/iou_metrics.py:59:        super().__init__(name=name, dtype=dtype or "float32")
keras/src/metrics/iou_metrics.py:240:            dtype=dtype,
keras/src/metrics/iou_metrics.py:386:            dtype=dtype,
keras/src/metrics/iou_metrics.py:418:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:508:            dtype=dtype,
keras/src/metrics/iou_metrics.py:518:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:624:            dtype=dtype,
keras/src/metrics/iou_metrics.py:636:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:735:            dtype=dtype,
keras/src/metrics/iou_metrics.py:745:            "dtype": self._dtype,
keras/src/metrics/regression_metrics.py:39:        super().__init__(fn=mean_squared_error, name=name, dtype=dtype)
keras/src/metrics/regression_metrics.py:84:        super().__init__(mean_absolute_error, name, dtype=dtype)
keras/src/metrics/regression_metrics.py:131:        super().__init__(mean_absolute_percentage_error, name, dtype=dtype)
keras/src/metrics/regression_metrics.py:178:        super().__init__(mean_squared_logarithmic_error, name, dtype=dtype)
keras/src/metrics/regression_metrics.py:226:        super().__init__(name, dtype=dtype)
keras/src/metrics/regression_metrics.py:244:        y_true = ops.convert_to_tensor(y_true, self._dtype)
keras/src/metrics/regression_metrics.py:245:        y_pred = ops.convert_to_tensor(y_pred, self._dtype)
keras/src/metrics/regression_metrics.py:303:        super().__init__(cosine_similarity, name, dtype=dtype, axis=axis)
keras/src/metrics/regression_metrics.py:350:        super().__init__(log_cosh, name, dtype=dtype)
keras/src/metrics/regression_metrics.py:418:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/regression_metrics.py:501:        y_true = ops.convert_to_tensor(y_true, dtype=self._dtype)
keras/src/metrics/regression_metrics.py:502:        y_pred = ops.convert_to_tensor(y_pred, dtype=self._dtype)
keras/src/metrics/f_score_metrics.py:74:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/f_score_metrics.py:314:            dtype=dtype,
keras/src/metrics/accuracy_metrics.py:54:        super().__init__(fn=accuracy, name=name, dtype=dtype)
keras/src/metrics/accuracy_metrics.py:120:            fn=binary_accuracy, name=name, dtype=dtype, threshold=threshold
keras/src/metrics/accuracy_metrics.py:214:        super().__init__(fn=categorical_accuracy, name=name, dtype=dtype)
keras/src/metrics/accuracy_metrics.py:301:        super().__init__(fn=sparse_categorical_accuracy, name=name, dtype=dtype)
keras/src/metrics/accuracy_metrics.py:377:            dtype=dtype,
keras/src/metrics/accuracy_metrics.py:455:            dtype=dtype,
keras/src/metrics/reduction_metrics.py:11:    dtype = dtype or backend.floatx()
keras/src/metrics/reduction_metrics.py:13:    values = ops.cast(values, dtype=dtype)
keras/src/metrics/reduction_metrics.py:15:        sample_weight = ops.convert_to_tensor(sample_weight, dtype=dtype)
keras/src/metrics/reduction_metrics.py:19:                sample_weight, mask, dtype=dtype, reduction="sum"
keras/src/metrics/reduction_metrics.py:75:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/reduction_metrics.py:125:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/reduction_metrics.py:189:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/metrics_utils.py:422:    variable_dtype = list(variables_to_update.values())[0].dtype
keras/src/metrics/metrics_utils.py:424:    y_true = ops.cast(y_true, dtype=variable_dtype)
keras/src/metrics/metrics_utils.py:425:    y_pred = ops.cast(y_pred, dtype=variable_dtype)
keras/src/metrics/metrics_utils.py:436:    thresholds = ops.convert_to_tensor(thresholds, dtype=variable_dtype)
keras/src/metrics/metrics_utils.py:459:            ops.cast(sample_weight, dtype=variable_dtype), axis=-1
keras/src/metrics/metrics_utils.py:680:    values = ops.cast(values, dtype=dtype)
keras/src/metrics/probabilistic_metrics.py:52:        super().__init__(fn=kl_divergence, name=name, dtype=dtype)
keras/src/metrics/probabilistic_metrics.py:97:        super().__init__(fn=poisson, name=name, dtype=dtype)
keras/src/metrics/probabilistic_metrics.py:157:            dtype=dtype,
keras/src/metrics/probabilistic_metrics.py:243:            dtype=dtype,
keras/src/metrics/probabilistic_metrics.py:332:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:31:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/confusion_metrics.py:118:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:162:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:206:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:250:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:340:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/confusion_metrics.py:484:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/confusion_metrics.py:568:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/confusion_metrics.py:753:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:857:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:947:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:1042:            dtype=dtype,
keras/src/metrics/confusion_metrics.py:1264:        super().__init__(name=name, dtype=dtype)
keras/src/metrics/metric.py:89:        self._dtype = dtype or backend.floatx()
keras/src/metrics/metric.py:181:        return self._dtype
keras/src/metrics/metric.py:195:                dtype=dtype,
keras/src/metrics/metric.py:207:            shape=shape, initializer=initializer, dtype=dtype, name=name
keras/src/metrics/hinge_metrics.py:33:        super().__init__(fn=hinge, name=name, dtype=dtype)
keras/src/metrics/hinge_metrics.py:66:        super().__init__(fn=squared_hinge, name=name, dtype=dtype)
keras/src/metrics/hinge_metrics.py:95:        super().__init__(fn=categori
...[12580 characters omitted]...
      self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')
keras/src/dtype_policies/dtype_policy_test.py:220:        self.assertEqual(policy, DTypePolicy("mixed_bfloat16"))
keras/src/dtype_policies/dtype_policy_test.py:221:        self.assertEqual(policy, FloatDTypePolicy("mixed_bfloat16"))
keras/src/dtype_policies/dtype_policy_test.py:251:        self.assertEqual(policy.name, name)
keras/src/dtype_policies/dtype_policy_test.py:252:        self.assertEqual(policy.compute_dtype, expected_compute_dtype)
keras/src/dtype_policies/dtype_policy_test.py:253:        self.assertEqual(policy.variable_dtype, expected_variable_dtype)
keras/src/dtype_policies/dtype_policy_test.py:254:        self.assertEqual(repr(policy), f'<QuantizedDTypePolicy "{name}">')
keras/src/dtype_policies/dtype_policy_test.py:271:        self.assertEqual(policy.name, expected_name)
keras/src/dtype_policies/dtype_policy_test.py:272:        self.assertEqual(policy.compute_dtype, expected_compute_dtype)
keras/src/dtype_policies/dtype_policy_test.py:273:        self.assertEqual(policy.variable_dtype, expected_variable_dtype)
keras/src/dtype_policies/dtype_policy_test.py:289:        self.assertEqual(policy.name, name)
keras/src/dtype_policies/dtype_policy_test.py:290:        self.assertEqual(policy.compute_dtype, expected_compute_dtype)
keras/src/dtype_policies/dtype_policy_test.py:291:        self.assertEqual(policy.variable_dtype, expected_variable_dtype)
keras/src/dtype_policies/dtype_policy_test.py:292:        self.assertEqual(repr(policy), f'<QuantizedFloat8DTypePolicy "{name}">')
keras/src/dtype_policies/dtype_policy_test.py:311:        self.assertEqual(policy.name, expected_name)
keras/src/dtype_policies/dtype_policy_test.py:312:        self.assertEqual(policy.compute_dtype, expected_compute_dtype)
keras/src/dtype_policies/dtype_policy_test.py:313:        self.assertEqual(policy.variable_dtype, expected_variable_dtype)
keras/src/dtype_policies/dtype_policy_test.py:353:        self.assertEqual(policy.variable_dtype, "float32")
keras/src/dtype_policies/dtype_policy_test.py:354:        self.assertEqual(policy.compute_dtype, "bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:355:        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:356:        self.assertEqual(policy.quantization_mode, "int8")
keras/src/dtype_policies/dtype_policy_test.py:362:        self.assertEqual(policy.variable_dtype, "float32")
keras/src/dtype_policies/dtype_policy_test.py:363:        self.assertEqual(policy.compute_dtype, "bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:364:        self.assertEqual(policy.name, "float8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:365:        self.assertEqual(policy.quantization_mode, "float8")
keras/src/dtype_policies/dtype_policy_test.py:366:        self.assertEqual(policy.amax_history_length, 1024)
keras/src/dtype_policies/dtype_policy_test.py:372:        self.assertEqual(policy.amax_history_length, 512)
keras/src/dtype_policies/dtype_policy_test.py:398:        self.assertEqual(new_policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:414:        self.assertEqual(new_policy.name, "float8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:421:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:423:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:431:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:433:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:462:        self.assertEqual(repr(copied_policy), repr_str)
keras/src/dtype_policies/dtype_policy_test.py:464:            self.assertEqual(copied_policy.amax_history_length, 123)
keras/src/dtype_policies/dtype_policy_test.py:467:        self.assertEqual(repr(copied_policy), repr_str)
keras/src/dtype_policies/dtype_policy_test.py:469:            self.assertEqual(copied_policy.amax_history_length, 123)
keras/src/dtype_policies/dtype_policy_test.py:476:        self.assertEqual(repr(copied_policy), repr_str)
keras/src/dtype_policies/dtype_policy_test.py:478:            self.assertEqual(copied_policy.amax_history_length, 123)
keras/src/dtype_policies/dtype_policy_test.py:486:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:493:        self.assertEqual(policy.name, reloaded_policy.name)
keras/src/dtype_policies/dtype_policy_test.py:502:        self.assertEqual(policy, QuantizedDTypePolicy("int8", "mixed_bfloat16"))
keras/src/dtype_policies/dtype_policy_test.py:521:        self.assertEqual(policy.name, name)
keras/src/dtype_policies/dtype_policy_test.py:546:        self.assertEqual(policy.name, "mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:552:        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:559:        self.assertEqual(policy.name, "mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:568:        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:578:        self.assertEqual(policy.name, "float32")
keras/src/dtype_policies/dtype_policy_test.py:582:        self.assertEqual(policy.name, "bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:585:        self.assertEqual(policy.name, "mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:588:        self.assertEqual(policy.name, "bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:591:        self.assertEqual(policy.name, "mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:595:        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:598:        self.assertEqual(policy.name, "float8_from_float32")
keras/src/dtype_policies/dtype_policy_test.py:601:        self.assertEqual(policy.name, "int8_from_mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:604:        self.assertEqual(policy.name, "float8_from_mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:684:        self.assertEqual(policy.name, "mixed_float16")
keras/src/dtype_policies/dtype_policy_test.py:688:        self.assertEqual(policy.name, "float32")
keras/src/backend/common/variables_test.py:11:from keras.src.backend.common.variables import standardize_dtype
keras/src/backend/common/variables_test.py:122:        self.assertEqual(backend.standardize_dtype(v.value.dtype), "float32")
keras/src/backend/common/variables_test.py:125:                backend.standardize_dtype(v.value.dtype), "float16"
keras/src/backend/common/variables_test.py:127:        self.assertEqual(backend.standardize_dtype(v.value.dtype), "float32")
keras/src/backend/common/variables_test.py:137:        self.assertEqual(backend.standardize_dtype(v.value.dtype), "int32")
keras/src/backend/common/variables_test.py:140:            self.assertEqual(backend.standardize_dtype(v.value.dtype), "int32")
keras/src/backend/common/variables_test.py:150:        self.assertEqual(backend.standardize_dtype(v.value.dtype), "float32")
keras/src/backend/common/variables_test.py:153:                backend.standardize_dtype(v.value.dtype),
keras/src/backend/common/variables_test.py:156:        self.assertEqual(backend.standardize_dtype(v.value.dtype), "float32")
keras/src/backend/common/variables_test.py:161:    def test_standardize_dtype(self, dtype):
keras/src/backend/common/variables_test.py:162:        """Tests standardize_dtype for all ALLOWED_DTYPES except string."""
keras/src/backend/common/variables_test.py:179:        actual = standardize_dtype(x.dtype)
keras/src/backend/common/variables_test.py:182:    def test_standardize_dtype_with_torch_dtype(self):
keras/src/backend/common/variables_test.py:187:        backend.standardize_dtype(x.dtype)
keras/src/backend/common/variables_test.py:640:            standardize_dtype(invalid_dtype)
keras/src/backend/jax/core.py:10:from keras.src.backend.common import standardize_dtype
keras/src/backend/jax/core.py:49:        dtype = standardize_dtype(dtype)
keras/src/backend/jax/core.py:71:    if not is_tensor(x) and standardize_dtype(dtype) == "bfloat16":
keras/src/backend/numpy/core.py:8:from keras.src.backend.common import standardize_dtype
keras/src/backend/numpy/core.py:35:        dtype = standardize_dtype(dtype)
keras/src/backend/numpy/core.py:40:    if not is_tensor(x) and standardize_dtype(dtype) == "bfloat16":
keras/src/backend/numpy/core.py:136:                flat_out.append(KerasTensor(shape, standardize_dtype(x1.dtype)))
keras/src/backend/numpy/core.py:141:                return KerasTensor(x.shape, standardize_dtype(x.dtype))
keras/src/backend/tensorflow/core.py:8:from keras.src.backend.common import standardize_dtype
keras/src/backend/tensorflow/core.py:106:        dtype = standardize_dtype(dtype)
keras/src/backend/tensorflow/core.py:170:    dtype = standardize_dtype(dtype)
keras/src/backend/torch/core.py:11:from keras.src.backend.common import standardize_dtype
keras/src/backend/torch/core.py:83:    standardized_dtype = TORCH_DTYPES.get(standardize_dtype(dtype), None)
keras/src/backend/torch/core.py:191:        if standardize_dtype(x.dtype) == "bfloat16":
keras/src/backend/torch/core.py:280:            return KerasTensor(x.shape, standardize_dtype(x.dtype))
keras/src/backend/torch/core.py:325:                flat_out.append(KerasTensor(shape, standardize_dtype(x1.dtype)))
2026-12-23 12:25:29.054298: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow

~~~

**Result 6**

~~~
exit code 0, 1.5s
f26f5507f Prevent setting attributes on `KerasTensor` (#19920)
656df40ff Internally, replace `FloatDTypePolicy` with `DTypePolicy` (#19918)
5d78ec26c Minor fix for torch
427986650 Fix `dtype` argument when it is a FloatDTypePolicy (#19896)
453350220 Introduce `DTypePolicyMap` (#19858)
47bedf141 `Metric.variables` is now recursive. (#19830)
310524702 Refactor `keras.dtype_policies` (#19711)
e620cb48e Fix unexpected dtype policy changes when quantization fails (#19690)
keras/src/backend/common/variables.py:510:    dtype = dtypes.PYTHON_DTYPES_MAP.get(dtype, dtype)
keras/src/backend/common/dtypes.py:44:PYTHON_DTYPES_MAP = {
688d303bb Merge branch 'main' of github.com:keras-team/keras-core
1baec319b Checkpoint
afa8882b3 Add numpy ops for PyTorch backend (#182)
keras/src/layers/layer.py:26:from keras.src import dtype_policies
keras/src/layers/layer.py:36:from keras.src.dtype_policies import DTypePolicyMap
keras/src/layers/layer.py:84:        dtype: The dtype of the layer's computations and weights. Can also be a
keras/src/layers/layer.py:87:            weight dtype to differ. Defaults to `None`. `None` means to use
keras/src/layers/layer.py:88:            `keras.config.dtype_policy()`,
keras/src/layers/layer.py:90:            (via `keras.config.set_dtype_policy()`).
keras/src/layers/layer.py:94:        dtype: Dtype of the layer's weights. Alias of `layer.variable_dtype`.
keras/src/layers/layer.py:95:        variable_dtype: Dtype of the layer's weights.
keras/src/layers/layer.py:96:        compute_dtype: The dtype of the layer's computations.
keras/src/layers/layer.py:97:            Layers automatically cast inputs to this dtype, which causes
keras/src/layers/layer.py:98:            the computations and output to also be in this dtype.
keras/src/layers/layer.py:101:            than `variable_dtype`.
keras/src/layers/layer.py:242:        dtype=None,
keras/src/layers/layer.py:249:        Operation.__init__(self, dtype=dtype, name=name)
keras/src/layers/layer.py:444:        dtype=None,
keras/src/layers/layer.py:458:            dtype=dtype,
keras/src/layers/layer.py:470:        dtype=None,
keras/src/layers/layer.py:488:            dtype: Dtype of the variable to create, e.g. `"float32"`. If
keras/src/layers/layer.py:489:                unspecified, defaults to the layer's variable dtype
keras/src/layers/layer.py:511:        if dtype is not None:
keras/src/layers/layer.py:512:            dtype = backend.standardize_dtype(dtype)
keras/src/layers/layer.py:514:            dtype = self.variable_dtype
keras/src/layers/layer.py:516:            if "float" in dtype:
keras/src/layers/layer.py:525:                dtype=dtype,
keras/src/layers/layer.py:692:    def dtype_policy(self):
keras/src/layers/layer.py:693:        return self._dtype_policy
keras/src/layers/layer.py:695:    @dtype_policy.setter
keras/src/layers/layer.py:696:    def dtype_policy(self, value):
keras/src/layers/layer.py:697:        policy = dtype_policies.get(value)
keras/src/layers/layer.py:698:        if isinstance(self._dtype_policy, DTypePolicyMap) and self.path:
keras/src/layers/layer.py:699:            if self.path in self._dtype_policy:
keras/src/layers/layer.py:700:                del self._dtype_policy[self.path]
keras/src/layers/layer.py:701:            self._dtype_policy[self.path] = policy
keras/src/layers/layer.py:703:            self._dtype_policy = policy
keras/src/layers/layer.py:709:    def dtype(self):
keras/src/layers/layer.py:710:        """Alias of `layer.variable_dtype`."""
keras/src/layers/layer.py:711:        return self.variable_dtype
keras/src/layers/layer.py:714:    def compute_dtype(self):
keras/src/layers/layer.py:715:        """The dtype of the computations performed by the layer."""
keras/src/layers/layer.py:716:        if isinstance(self._dtype_policy, DTypePolicyMap) and self.path:
keras/src/layers/layer.py:717:            policy = self._dtype_policy[self.path]
keras/src/layers/layer.py:719:            policy = self._dtype_policy
keras/src/layers/layer.py:720:        return policy.compute_dtype
keras/src/layers/layer.py:723:    def variable_dtype(self):
keras/src/layers/layer.py:724:        """The dtype of the state (weights) of the layer."""
keras/src/layers/layer.py:725:        if isinstance(self._dtype_policy, DTypePolicyMap) and self.path:
keras/src/layers/layer.py:726:            policy = self._dtype_policy[self.path]
keras/src/layers/layer.py:728:            policy = self._dtype_policy
keras/src/layers/layer.py:729:        return policy.variable_dtype
keras/src/layers/layer.py:734:        if isinstance(self._dtype_policy, DTypePolicyMap) and self.path:
keras/src/layers/layer.py:735:            policy = self._dtype_policy[self.path]
keras/src/layers/layer.py:737:            policy = self._dtype_policy
keras/src/layers/layer.py:741:    def input_dtype(self):
keras/src/layers/layer.py:742:        """The dtype layer inputs should be converted to."""
keras/src/layers/layer.py:743:        return self.compute_dtype
keras/src/layers/layer.py:764:        # 1. Convert any array arguments to tensors of correct dtype.
keras/src/layers/layer.py:766:            return self.dtype_policy.convert_input(
keras/src/layers/layer.py:767:                x, self.autocast, self.input_dtype
keras/src/layers/layer.py:775:            or backend.standardize_dtype(args[0].dtype) != self.input_dtype
keras/src/layers/layer.py:868:                    elif not backend.is_float_dtype(self.compute_dtype):
keras/src/layers/layer.py:870:                        # dtype, we should not autocast in this case.
keras/src/layers/layer.py:872:                    elif current_scope.dtype != self.compute_dtype:
keras/src/layers/layer.py:873:                        new_scope = backend.AutocastScope(self.compute_dtype)
keras/src/layers/layer.py:874:                elif self.compute_dtype != self.variable_dtype:
keras/src/layers/layer.py:875:                    # Enter a new scope if our dtypes are "mixed".
keras/src/layers/layer.py:876:                    new_scope = backend.AutocastScope(self.compute_dtype)
keras/src/layers/layer.py:1028:            if self.dtype_policy.quantization_mode is not None:
keras/src/layers/layer.py:1082:                return KerasTensor(output_shape, dtype=self.compute_dtype)
keras/src/layers/layer.py:1086:                lambda s: KerasTensor(s, dtype=self.compute_dtype), output_shape
keras/src/layers/layer.py:1179:    def _check_quantize_args(self, mode, compute_dtype):
keras/src/layers/layer.py:1189:                f"dtype_policy='{self.dtype_policy.name}'. "
keras/src/layers/layer.py:1192:        if mode not in dtype_policies.QUANTIZATION_MODES:
keras/src/layers/layer.py:1195:                f"Expected one of {dtype_policies.QUANTIZATION_MODES}. "
keras/src/layers/layer.py:1198:        if mode == "int8" and compute_dtype == "float16":
keras/src/layers/layer.py:1201:                "compute_dtype='float16'. Consider loading model/layer with "
keras/src/layers/layer.py:1202:                "another dtype policy such as 'mixed_bfloat16' or "
keras/src/layers/layer.py:1477:            "dtype": dtype_policies.serialize(self.dtype_policy),
keras/src/ops/operation.py:5:from keras.src import dtype_policies
keras/src/ops/operation.py:17:    def __init__(self, dtype=None, name=None):
keras/src/ops/operation.py:26:        self._dtype_policy = dtype_policies.get(dtype)
12:class LossFunctionWrapper(Loss):
13-    def __init__(
14-        self,
15-        fn,
16-        reduction="sum_over_batch_size",
17-        name=None,
18-        dtype=None,
19-        **kwargs,
20-    ):
21-        super().__init__(name=name, reduction=reduction, dtype=dtype)
22-        self.fn = fn
23-        self._fn_kwargs = kwargs
24-
25-    def call(self, y_true, y_pred):
26-        y_true, y_pred = squeeze_or_expand_to_same_rank(y_true, y_pred)
27-        return self.fn(y_true, y_pred, **self._fn_kwargs)
28-
29-    def get_config(self):
30-        config = super().get_config()
31-        config.update({"fn": serialization_lib.serialize_keras_object(self.fn)})
32-        config.update(serialization_lib.serialize_keras_object(self._fn_kwargs))
33-        return config
34-
35-    @classmethod
36-    def from_config(cls, config):
37-        if "fn" in config:
38-            config = serialization_lib.deserialize_keras_object(config)
39-        return cls(**config)
40-
41-
42-@keras_export("keras.losses.MeanSquaredError")
43-class MeanSquaredError(LossFunctionWrapper):
44-    """Computes the mean of squares of errors between labels and predictions.
45-
46-    Formula:
47-
48-    ```python
49-    loss = mean(square(y_true - y_pred))
50-    ```
51-
52-    Args:
53-        reduction: Type of reduction to apply to the loss. In almost all cases
54-            this should be `"sum_over_batch_size"`.
55-            Supported options are `"sum"`, `"sum_over_batch_size"` or `None`.
56-        name: Optional name for the loss instance.
57-        dtype: The dtype of the loss's computations. Defaults to `None`, which
        return (y_true - y_pred) ** 2

    mse_metric = MeanMetricWrapper(fn=mse)
    ```

    Args:
        fn: The metric function to wrap, with signature
            `fn(y_true, y_pred, **kwargs)`.
        name: (Optional) string name of the metric instance.
        dtype: (Optional) data type of the metric result.
        **kwargs: Keyword arguments to pass on to `fn`.
    """

    def __init__(self, fn, name=None, dtype=None, **kwargs):
        super().__init__(name=name, dtype=dtype)
        self._fn = fn
        self._fn_kwargs = kwargs

        # If we are wrapping a Keras loss, register the metric's
        # direction as "down" (needs to be minimized during training).
        if (
            self._fn in losses.ALL_OBJECTS
            or hasattr(self._fn, "__class__")
            and self._fn.__class__ in losses.ALL_OBJECTS
        ):
            self._direction = "down"

    def update_state(self, y_true, y_pred, sample_weight=None):
        mask = getattr(y_pred, "_keras_mask", None)
        values = self._fn(y_true, y_pred, **self._fn_kwargs)
        if sample_weight is not None and mask is not None:
            sample_weight = losses.loss.apply_mask(
                sample_weight, mask, dtype=self.dtype, reduction="sum"
            )
        return super().update_state(values, sample_weight=sample_weight)

    def get_config(self):
        base_config = super().get_config()
        config = {"fn": serialization_lib.serialize_keras_object(self._fn)}
        config.update(serialization_lib.serialize_keras_object(self._fn_kwargs))
        return {**base_config, **config}

    @classmethod
    def from_config(cls, config):
        if "fn" in config:
            config = serialization_lib.deserialize_keras_object(config)
        return cls(**config)

~~~

#### 7. bash

~~~
cd /testbed; grep -rnE "\bdtype(,|\)| or )|\._dtype\b" keras/src/metrics --include=*metrics.py --include=metrics_utils.py | grep -v "super().__init__\|dtype=dtype,\|\.dtype" ; echo ---; grep -rnE "\.dtype = |_dtype = " keras/src/losses keras/src/metrics keras/src/trainers keras/src/legacy keras/src/backend/*/trainer.py; echo ---; grep -rnE "dtype" keras/src/trainers/compile_utils.py keras/src/legacy/losses.py; grep -rn "\"int8\"\|'int8'" keras/src/dtype_policies/*_test.py | head -20; sed -n 40,80p keras/src/metrics/iou_metrics.py; grep -n "dtype" keras/src/metrics/confusion_metrics.py | grep -v "dtype=dtype\|dtype=None"
~~~

**Result 7**

~~~
exit code 0, 0.2s
keras/src/metrics/iou_metrics.py:418:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:518:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:636:            "dtype": self._dtype,
keras/src/metrics/iou_metrics.py:745:            "dtype": self._dtype,
keras/src/metrics/regression_metrics.py:244:        y_true = ops.convert_to_tensor(y_true, self._dtype)
keras/src/metrics/regression_metrics.py:245:        y_pred = ops.convert_to_tensor(y_pred, self._dtype)
keras/src/metrics/regression_metrics.py:501:        y_true = ops.convert_to_tensor(y_true, dtype=self._dtype)
keras/src/metrics/regression_metrics.py:502:        y_pred = ops.convert_to_tensor(y_pred, dtype=self._dtype)
keras/src/metrics/reduction_metrics.py:10:def reduce_to_samplewise_values(values, sample_weight, reduce_fn, dtype):
keras/src/metrics/reduction_metrics.py:11:    dtype = dtype or backend.floatx()
keras/src/metrics/reduction_metrics.py:13:    values = ops.cast(values, dtype=dtype)
keras/src/metrics/reduction_metrics.py:15:        sample_weight = ops.convert_to_tensor(sample_weight, dtype=dtype)
keras/src/metrics/metrics_utils.py:667:    labels = ops.convert_to_tensor(labels, dtype)
keras/src/metrics/metrics_utils.py:668:    predictions = ops.convert_to_tensor(predictions, dtype)
keras/src/metrics/metrics_utils.py:671:    predictions = ops.cast(predictions, dtype)
keras/src/metrics/metrics_utils.py:672:    labels = ops.cast(labels, dtype)
keras/src/metrics/metrics_utils.py:675:        weights = ops.convert_to_tensor(weights, dtype)
keras/src/metrics/metrics_utils.py:678:    values = ops.ones_like(predictions, dtype) if weights is None else weights
keras/src/metrics/metrics_utils.py:680:    values = ops.cast(values, dtype=dtype)
---
keras/src/losses/loss.py:30:        self.dtype = dtype or backend.floatx()
keras/src/metrics/metrics_utils.py:422:    variable_dtype = list(variables_to_update.values())[0].dtype
keras/src/metrics/metric.py:89:        self._dtype = dtype or backend.floatx()
keras/src/trainers/data_adapters/array_slicing.py:418:        cast_dtype = None
keras/src/trainers/data_adapters/array_slicing.py:421:                cast_dtype = backend.floatx()
keras/src/trainers/data_adapters/array_slicing.py:424:                cast_dtype = backend.floatx()
keras/src/legacy/backend.py:874:    tf_dtype = tf.as_dtype(dtype)
keras/src/legacy/backend.py:1076:        tf_dtype = tf.as_dtype(dtype)
keras/src/legacy/backend.py:1224:    tf_dtype = tf.as_dtype(dtype)
keras/src/legacy/backend.py:1251:    tf_dtype = tf.as_dtype(dtype)
keras/src/legacy/backend.py:2279:        tf_dtype = tf.as_dtype(dtype)
keras/src/legacy/preprocessing/image.py:447:        self.dtype = dtype
keras/src/legacy/preprocessing/image.py:543:        self.dtype = dtype
keras/src/legacy/preprocessing/image.py:749:        self.dtype = dtype
keras/src/legacy/preprocessing/image.py:1002:        self.dtype = dtype
---
keras/src/trainers/compile_utils.py:645:                    loss(y_t, y_p, sample_weight), dtype=backend.floatx()
keras/src/dtype_policies/dtype_policy_map_test.py:60:        model.quantize("int8")
keras/src/dtype_policies/dtype_policy_map_test.py:65:                    dtype_policies.QuantizedDTypePolicy("int8"),
keras/src/dtype_policies/dtype_policy_map_test.py:91:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:106:        self.assertEqual(policy.quantization_mode, "int8")
keras/src/dtype_policies/dtype_policy_map_test.py:131:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:143:            dtype_policies.QuantizedDTypePolicy("int8", "mixed_bfloat16"),
keras/src/dtype_policies/dtype_policy_map_test.py:177:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:203:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:213:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:230:                dtype_policies.QuantizedDTypePolicy("int8", "mixed_bfloat16"),
keras/src/dtype_policies/dtype_policy_map_test.py:240:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:254:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:264:            dtype_policies.QuantizedDTypePolicy("int8", "mixed_bfloat16"),
keras/src/dtype_policies/dtype_policy_map_test.py:279:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_map_test.py:289:            dtype_policies.QuantizedDTypePolicy("int8", "bfloat16"),
keras/src/dtype_policies/dtype_policy_map_test.py:306:            "int8", "mixed_bfloat16"
keras/src/dtype_policies/dtype_policy_test.py:226:            policy, QuantizedDTypePolicy("int8", "mixed_bfloat16")
keras/src/dtype_policies/dtype_policy_test.py:250:        policy = QuantizedDTypePolicy(mode="int8", source_name=source_name)
keras/src/dtype_policies/dtype_policy_test.py:270:        policy = QuantizedDTypePolicy(mode="int8", source_name=None)
keras/src/dtype_policies/dtype_policy_test.py:321:            QuantizedDTypePolicy(mode="int8", source_name=invalid_name)
            is used to determine each sample's most likely associated label.
        sparse_y_pred: Whether predictions are encoded using integers or
            dense floating point vectors. If `False`, the `argmax` function
            is used to determine each sample's most likely associated label.
        axis: (Optional) -1 is the dimension containing the logits.
            Defaults to `-1`.
    """

    def __init__(
        self,
        num_classes,
        name=None,
        dtype=None,
        ignore_class=None,
        sparse_y_true=True,
        sparse_y_pred=True,
        axis=-1,
    ):
        # defaulting to float32 to avoid issues with confusion matrix
        super().__init__(name=name, dtype=dtype or "float32")
        # Metric should be maximized during optimization.
        self._direction = "up"
        self.num_classes = num_classes
        self.ignore_class = ignore_class
        self.sparse_y_true = sparse_y_true
        self.sparse_y_pred = sparse_y_pred
        self.axis = axis

        self.total_cm = self.add_variable(
            name="total_confusion_matrix",
            shape=(num_classes, num_classes),
            initializer=initializers.Zeros(),
        )

    def update_state(self, y_true, y_pred, sample_weight=None):
        """Accumulates the confusion matrix statistics.

        Args:
            y_true: The ground truth values.
            y_pred: The predicted values.
            sample_weight: Optional weighting of each example. Can
25:        dtype: (Optional) data type of the metric result.
98:        dtype: (Optional) data type of the metric result.
142:        dtype: (Optional) data type of the metric result.
186:        dtype: (Optional) data type of the metric result.
230:        dtype: (Optional) data type of the metric result.
292:        dtype: (Optional) data type of the metric result.
450:        dtype: (Optional) data type of the metric result.
708:        dtype: (Optional) data type of the metric result.
812:        dtype: (Optional) data type of the metric result.
907:        dtype: (Optional) data type of the metric result.
997:        dtype: (Optional) data type of the metric result.
1123:        dtype: (Optional) data type of the metric result.
1270:            label_weights = ops.array(label_weights, dtype=self.dtype)

~~~

#### 8. bash

~~~
cd /testbed; sed -n 185,235p keras/src/dtype_policies/dtype_policy_test.py; sed -n 500,545p keras/src/dtype_policies/dtype_policy_test.py; sed -n 158,190p keras/src/backend/common/variables_test.py; sed -n 625,645p keras/src/backend/common/variables_test.py; sed -n 1,60p keras/src/dtype_policies/dtype_policy_map_test.py; tail -30 keras/src/dtype_policies/dtype_policy_map_test.py; sed -n 1,30p keras/src/dtype_policies/dtype_policy_map.py; grep -n "dtype" keras/src/ops/core_test.py | head -40; sed -n 50,68p keras/src/losses/losses.py; sed -n 10,25p keras/src/metrics/metric.py; grep -rn "dtype:" keras/src/losses keras/src/metrics --include=*.py -A4 | grep -v "losses.py" | head -20
~~~

**Result 8**

~~~
exit code 0, 0.3s
        # copy.deepcopy
        copied_policy = copy.deepcopy(policy)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')
        # copy.copy
        copied_policy = copy.copy(policy)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')
        # pickle
        temp_dir = self.get_temp_dir()
        with open(f"{temp_dir}/policy.pickle", "wb") as f:
            pickle.dump(policy, f)
        with open(f"{temp_dir}/policy.pickle", "rb") as f:
            copied_policy = pickle.load(f)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')

        # Test FloatDTypePolicy
        policy = FloatDTypePolicy("mixed_float16")

        # copy.deepcopy
        copied_policy = copy.deepcopy(policy)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')
        # copy.copy
        copied_policy = copy.copy(policy)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')
        # pickle
        temp_dir = self.get_temp_dir()
        with open(f"{temp_dir}/policy.pickle", "wb") as f:
            pickle.dump(policy, f)
        with open(f"{temp_dir}/policy.pickle", "rb") as f:
            copied_policy = pickle.load(f)
        self.assertEqual(repr(copied_policy), '<DTypePolicy "mixed_float16">')

    def test_eq(self):
        policy = DTypePolicy("mixed_bfloat16")

        # Test True
        self.assertEqual(policy, DTypePolicy("mixed_bfloat16"))
        self.assertEqual(policy, FloatDTypePolicy("mixed_bfloat16"))

        # Test False
        self.assertNotEqual(policy, "mixed_float16")
        self.assertNotEqual(
            policy, QuantizedDTypePolicy("int8", "mixed_bfloat16")
        )


class QuantizedDTypePolicyTest(test_case.TestCase, parameterized.TestCase):
    def setUp(self):
        """Record the global dtype policy before each test."""
        super().setUp()
        self._global_dtype_policy = dtype_policy()


        # Test True
        self.assertEqual(policy, QuantizedDTypePolicy("int8", "mixed_bfloat16"))

        # Test False
        self.assertNotEqual(policy, "mixed_bfloat16")
        self.assertNotEqual(policy, DTypePolicy("mixed_bfloat16"))
        self.assertNotEqual(
            policy, QuantizedFloat8DTypePolicy("float8", "mixed_bfloat16")
        )

    @parameterized.named_parameters(
        ("int8_from_mixed_bfloat16", "int8_from_mixed_bfloat16"),
        ("float8_from_mixed_bfloat16", "float8_from_mixed_bfloat16"),
    )
    def test_get_quantized_dtype_policy_by_str(self, name):
        from keras.src.dtype_policies.dtype_policy import (
            _get_quantized_dtype_policy_by_str,
        )

        policy = _get_quantized_dtype_policy_by_str(name)
        self.assertEqual(policy.name, name)

    def test_invalid_get_quantized_dtype_policy_by_str(self):
        from keras.src.dtype_policies.dtype_policy import (
            _get_quantized_dtype_policy_by_str,
        )

        with self.assertRaisesRegex(TypeError, "must be a string."):
            _get_quantized_dtype_policy_by_str(123)
        with self.assertRaisesRegex(
            ValueError,
            "is incompatible with the current supported quantization.",
        ):
            _get_quantized_dtype_policy_by_str("float7")


class DTypePolicyGlobalFunctionsTest(test_case.TestCase):
    def setUp(self):
        """Reset the global dtype policy before each test."""
        set_dtype_policy("float32")

    def test_set_dtype_policy_valid_string(self):
        """Test set_dtype_policy with a valid string."""
        set_dtype_policy("mixed_float16")
        policy = dtype_policy()
    @parameterized.parameters(
        *((dtype for dtype in dtypes.ALLOWED_DTYPES if dtype != "string"))
    )
    def test_standardize_dtype(self, dtype):
        """Tests standardize_dtype for all ALLOWED_DTYPES except string."""
        if backend.backend() == "torch" and dtype in (
            "uint16",
            "uint32",
            "uint64",
        ):
            self.skipTest(f"torch backend does not support dtype {dtype}")

        if backend.backend() == "jax":
            import jax

            if not jax.config.x64_enabled and "64" in dtype:
                self.skipTest(
                    f"jax backend does not support {dtype} without x64 enabled"
                )

        x = backend.convert_to_tensor(np.zeros(()), dtype)
        actual = standardize_dtype(x.dtype)
        self.assertEqual(actual, dtype)

    def test_standardize_dtype_with_torch_dtype(self):
        """Tests dtype standardization with PyTorch dtypes."""
        import torch

        x = torch.randn(4, 4)
        backend.standardize_dtype(x.dtype)

    def test_name_validation(self):
        """Tests validation of variable names."""
        neg_v = -v
        self.assertAllClose(neg_v, np.array([1, -2]))

    def test_variable_abs(self):
        """Test absolute value of a variable."""
        v = backend.Variable(initializer=np.array([-1, 2]))
        abs_v = abs(v)
        self.assertAllClose(abs_v, np.array([1, 2]))

    def test_invalid_dtype(self):
        """Test invalid dtype standardization."""
        invalid_dtype = "invalid_dtype"
        with self.assertRaisesRegex(
            ValueError, f"Invalid dtype: {invalid_dtype}"
        ):
            standardize_dtype(invalid_dtype)

    def test_negative_shape_entry(self):
        """Test negative shape entry."""
        shape = (3, -1, 5)
        with self.assertRaisesRegex(
import numpy as np
import pytest

from keras.src import dtype_policies
from keras.src import layers
from keras.src import models
from keras.src import saving
from keras.src import testing
from keras.src.dtype_policies.dtype_policy import dtype_policy
from keras.src.dtype_policies.dtype_policy import set_dtype_policy
from keras.src.dtype_policies.dtype_policy_map import DTypePolicyMap


class DTypePolicyMapTest(testing.TestCase):
    def setUp(self):
        super().setUp()
        self._global_dtype_policy = dtype_policy()

    def tearDown(self):
        super().tearDown()
        set_dtype_policy(self._global_dtype_policy)

    @pytest.mark.requires_trainable_backend
    def test_basic_usage(self):
        # Create a subclass that might contain mixing dtype policies for
        # sublayers.
        # It is important to ensure that `dtype` is passed to sublayers and
        # that each sublayer has a unique `name`.
        @saving.register_keras_serializable()
        class Subclass(layers.Layer):
            def __init__(self, dtype=None, name="subclass", **kwargs):
                super().__init__(dtype=dtype, name=name, **kwargs)
                self.dense = layers.Dense(8, dtype=dtype, name=f"{name}_dense")
                self.bn = layers.BatchNormalization(
                    dtype=dtype, name=f"{name}_bn"
                )
                self.relu = layers.ReLU(dtype=dtype, name=f"{name}_relu")

            def call(self, inputs, training=None):
                return self.relu(self.bn(self.dense(inputs), training=training))

            def get_config(self):
                # Typically, we only need to record the quantized policy for
                # `DTypePolicyMap`
                config = super().get_config()
                dtype_policy_map = DTypePolicyMap()
                for layer in self._flatten_layers():
                    if layer.quantization_mode is not None:
                        dtype_policy_map[layer.path] = layer.dtype_policy
                if len(dtype_policy_map) > 0:
                    config.update({"dtype": dtype_policy_map})
                return config

        # Instantiate the model
        inputs = layers.Input([4])
        outputs = Subclass()(inputs)
        model = models.Model(inputs, outputs)

        # Quantize the model to make mixing of dtype policies in sublayers
        model.quantize("int8")
        # Test that config remains intact during deserialization
        config = dtype_policy_map.get_config()
        original_config = config.copy()
        DTypePolicyMap.from_config(config)
        self.assertDictEqual(config, original_config)

    def test_repr(self):
        dtype_policy_map = DTypePolicyMap()
        dtype_policy_map["layer/dense_0"] = dtype_policies.DTypePolicy(
            "mixed_bfloat16"
        )
        repr_str = repr(dtype_policy_map)
        self.assertTrue("DTypePolicyMap" in repr_str)
        self.assertTrue("default_policy" in repr_str)
        self.assertTrue(
            "mapping=[('layer/dense_0', 'mixed_bfloat16')]" in repr_str
        )

    def test_invalid_policy_map(self):
        with self.assertRaisesRegex(
            TypeError, "If specified, `policy_map` must be a dict."
        ):
            DTypePolicyMap(policy_map=123)

        with self.assertRaisesRegex(
            TypeError, "If specified, `policy_map` must be a dict."
        ):
            DTypePolicyMap(
                policy_map=dtype_policies.DTypePolicy("mixed_bfloat16")
            )
import re
from collections.abc import MutableMapping

from keras.src import dtype_policies
from keras.src.api_export import keras_export
from keras.src.dtype_policies import DTypePolicy


@keras_export(["keras.dtype_policies.DTypePolicyMap"])
class DTypePolicyMap(DTypePolicy, MutableMapping):
    """Dict-like object mapping layer paths to `DTypePolicy` instances.

    `DTypePolicyMap` can be used in `get_config` in layers and subclasses to
    support a complex configurations of dtype policies.

    For example, we can modify `get_config` in `layers.MultiHeadAttention` as
    follows to support the mixing of dtype policies, such as quantization.

    ```python
    @keras.saving.register_keras_serializable("MyPackage")
    class MyMultiHeadAttention(keras.layers.MultiHeadAttention):
        def get_config(self):
            config = super().get_config()
            dtype_policy_map = dtype_policies.DTypePolicyMap()
            for layer in self._flatten_layers():
                if layer.dtype_policy.quantization_mode is not None:
                    dtype_policy_map[layer.path] = layer.dtype_policy
            if len(dtype_policy_map) > 0:
                config.update({"dtype": dtype_policy_map})
            return config
16:from keras.src.backend.common import dtypes
155:        init = np.array(0, dtype="float32")
156:        xs = np.array([1, 2, 3, 4, 10, 20], dtype="float32")
176:        init = (np.array(0, dtype="float32"), np.array(1, dtype="float32"))
182:            # tensorflow doesn't support arbitrary shape/dtype of the output of
204:        init = np.array(0, dtype="float32")
206:            "value1": np.array([1, 2, 3], dtype="float32"),
207:            "value2": np.array([10, 20, 30], dtype="float32"),
277:        updates = np.array([[0, 1, 2, 3], [3, 2, 1, 0]], dtype=np.float64)
470:        x = np.ones((2, 4), dtype=np.float32)
471:        y = rng.standard_normal((2, 4), dtype=np.float32)
477:        x = ops.random.uniform(shape=(2, 4), dtype="float32")
581:            KerasTensor((), dtype="bool"),
588:            KerasTensor((), dtype="bool"),
596:                KerasTensor((), dtype="bool"),
614:        x = ops.ones((2,), dtype="float32")
616:        self.assertIn("float16", str(y.dtype))
618:        x = ops.KerasTensor((2,), dtype="float32")
620:        self.assertEqual("float16", y.dtype)
627:    def test_cast_float8(self, float8_dtype):
629:        x = ops.ones((2,), dtype="float32")
630:        y = ops.cast(x, float8_dtype)
631:        self.assertIn(float8_dtype, str(y.dtype))
633:        self.assertIn("float32", str(x.dtype))
635:        x = ops.KerasTensor((2,), dtype="float32")
636:        y = ops.cast(x, float8_dtype)
637:        self.assertEqual(float8_dtype, y.dtype)
641:        self.assertEqual("float32", x.dtype)
649:        output = ops.vectorized_map(fn, ops.zeros((2, 3), dtype="float32"))
655:        output = ops.vectorized_map(fn, ops.zeros((2, 3), dtype="float32"))
735:        x for x in dtypes.ALLOWED_DTYPES if x not in ["string", "uint64"]
743:    # Remove float8 dtypes for the following tests
744:    ALL_DTYPES = [x for x in ALL_DTYPES if x not in dtypes.FLOAT8_TYPES]
760:            (np.array(0, dtype=dtype), None, dtype)
761:            for dtype in ALL_DTYPES
762:            if dtype is not None
765:            ([[1, 0, 1], [1, 1, 0]], dtype, dtype)
766:            for dtype in ALL_DTYPES
767:            if dtype is not None
770:    def test_convert_to_tensor(self, x, dtype, expected_dtype):
    ```

    Args:
        reduction: Type of reduction to apply to the loss. In almost all cases
            this should be `"sum_over_batch_size"`.
            Supported options are `"sum"`, `"sum_over_batch_size"` or `None`.
        name: Optional name for the loss instance.
        dtype: The dtype of the loss's computations. Defaults to `None`, which
            means using `keras.backend.floatx()`. `keras.backend.floatx()` is a
            `"float32"` unless set to different value
            (via `keras.backend.set_floatx()`).
    """

    def __init__(
        self,
        reduction="sum_over_batch_size",
        name="mean_squared_error",
        dtype=None,
    ):
@keras_export(["keras.Metric", "keras.metrics.Metric"])
class Metric(KerasSaveable):
    """Encapsulates metric logic and state.

    Args:
        name: (Optional) string name of the metric instance.
        dtype: (Optional) data type of the metric result.

    Example:

    ```python
    m = SomeMetric(...)
    for input in ...:
        m.update_state(input)
    print('Final result: ', m.result())
    ```
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--
--

~~~

**Assistant**

~~~
Next, the tests. They cover the issue's examples, the quantized and map policies, metrics (which share the loss `dtype` contract) and the behaviour that must stay the same.
~~~

#### 9. bash

~~~
cd /testbed; tail -5 keras/src/losses/loss_test.py; grep -n "def test_convert_to_tensor" -A22 keras/src/ops/core_test.py; sed -n 1,30p keras/src/ops/core_test.py; sed -n 1,20p keras/src/backend/common/variables_test.py; sed -n 1,20p keras/src/losses/losses_test.py; grep -n "dtype_arg\|dtype=\"float16\"\|bfloat16" keras/src/losses/losses_test.py | tail -5; tail -20 keras/src/losses/losses_test.py; grep -n "def test_config\|def test_eq" -A12 keras/src/metrics/reduction_metrics_test.py | head -40; sed -n 1,14p keras/src/metrics/reduction_metrics_test.py
~~~

**Result 9**

~~~
exit code 0, 0.3s
        # Note: we use float16 and not float64 to test this because
        # JAX will map float64 to float32.
        loss_fn = ExampleLoss(dtype="float16")
        loss = loss_fn(y_true, y_pred)
        self.assertEqual(backend.standardize_dtype(loss.dtype), "float16")
521:    def test_convert_to_tensor(self):
522-        x = np.ones((2,))
523-        x = ops.convert_to_tensor(x)
524-        x = ops.convert_to_numpy(x)
525-        self.assertAllEqual(x, (1, 1))
526-        self.assertIsInstance(x, np.ndarray)
527-
528-        # Empty lists should give an empty array.
529-        x = ops.convert_to_tensor([])
530-        np_x = ops.convert_to_numpy(x)
531-        self.assertTrue(ops.is_tensor(x))
532-        self.assertAllEqual(x, [])
533-        self.assertIsInstance(np_x, np.ndarray)
534-
535-        # Partially converted.
536-        x = ops.convert_to_tensor((1, ops.array(2), 3))
537-        self.assertAllEqual(x, (1, 2, 3))
538-
539-        with self.assertRaises(ValueError):
540-            ops.convert_to_numpy(KerasTensor((2,)))
541-
542-    @pytest.mark.skipif(
543-        not backend.SUPPORTS_SPARSE_TENSORS,
--
546:    def test_convert_to_tensor_sparse(self):
547-        if backend.backend() == "tensorflow":
548-            import tensorflow as tf
549-
550-            x = tf.SparseTensor([[0, 0], [1, 2]], [1.0, 2.0], (2, 3))
551-        elif backend.backend() == "jax":
552-            import jax.experimental.sparse as jax_sparse
553-
554-            x = jax_sparse.BCOO(([1.0, 2.0], [[0, 0], [1, 2]]), shape=(2, 3))
555-        else:
556-            self.fail(f"Sparse is unsupported with backend {backend.backend()}")
557-
558-        x_default = ops.convert_to_tensor(x)
559-        self.assertSparse(x_default)
560-        self.assertAllClose(x, x_default)
561-        x_sparse = ops.convert_to_tensor(x, sparse=True)
562-        self.assertSparse(x_sparse)
563-        self.assertAllClose(x, x_sparse)
564-        x_dense = ops.convert_to_tensor(x, sparse=False)
565-        self.assertSparse(x_dense, False)
566-        self.assertAllClose(x, x_dense)
567-
568-        x_numpy = ops.convert_to_numpy(x)
--
770:    def test_convert_to_tensor(self, x, dtype, expected_dtype):
771-        # We have to disable x64 for jax backend since jnp.array doesn't respect
772-        # JAX_DEFAULT_DTYPE_BITS=32 in `./conftest.py`. We also need to downcast
773-        # the expected dtype from 64 bit to 32 bit.
774-        if backend.backend() == "jax":
775-            import jax.experimental
776-
777-            jax_disable_x64 = jax.experimental.disable_x64()
778-            expected_dtype = expected_dtype.replace("64", "32")
779-        else:
780-            jax_disable_x64 = contextlib.nullcontext()
781-
782-        with jax_disable_x64:
783-            self.assertEqual(
784-                backend.standardize_dtype(
785-                    ops.convert_to_tensor(x, dtype=dtype).dtype
786-                ),
787-                expected_dtype,
788-            )
789-
790-
791-class CoreOpsCallsTests(testing.TestCase):
792-    def test_map_basic_call(self):
import contextlib
from unittest.mock import Mock

import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import layers
from keras.src import losses
from keras.src import models
from keras.src import ops
from keras.src import optimizers
from keras.src import testing
from keras.src import tree
from keras.src.backend.common import dtypes
from keras.src.backend.common.keras_tensor import KerasTensor
from keras.src.ops import core


class CoreOpsStaticShapeTest(testing.TestCase):
    def test_map(self):
        def f(x):
            return x**2

        xs = KerasTensor((6,))
        ys = core.map(f, xs)
        self.assertEqual(ys.shape, (6,))

        # Test nested output
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import initializers
from keras.src.backend.common import dtypes
from keras.src.backend.common.variables import AutocastScope
from keras.src.backend.common.variables import KerasVariable
from keras.src.backend.common.variables import shape_equal
from keras.src.backend.common.variables import standardize_dtype
from keras.src.backend.common.variables import standardize_shape
from keras.src.testing import test_case


class VariableInitializationTest(test_case.TestCase):
    """Tests for KerasVariable.__init__()"""

    def test_deferred_initialization(self):
        """Tests deferred initialization of variables."""
import numpy as np
import pytest

from keras.src import backend
from keras.src import testing
from keras.src.losses import losses


class MeanSquaredErrorTest(testing.TestCase):
    def test_config(self):
        self.run_class_serialization_test(losses.MeanSquaredError(name="mymse"))

    def test_base_function_reduction(self):
        mse_fn = losses.mean_squared_error
        y_true = np.array([4, 8, 12])
        y_pred = np.array([[3], [0], [1]])
        loss = mse_fn(y_true, y_pred)
        self.assertEqual(backend.shape(loss), (3,))

    def test_all_correct_unweighted(self):
1563:        output = losses.Dice(dtype="bfloat16")(y_true, y_pred)
1564:        self.assertDType(output, "bfloat16")
1603:    def test_dtype_arg(self):
1606:        output = losses.Tversky(dtype="bfloat16")(y_true, y_pred)
1607:        self.assertDType(output, "bfloat16")
            ([[0, 1, 0, 1], [1, 0, 1, 1], [0, 1, 0, 1], [1, 0, 1, 1]])
        )
        output = losses.Tversky()(y_true, y_pred)
        self.assertAllClose(output, 0.77777773)

    def test_binary_segmentation_custom_coefficients(self):
        y_true = np.array(
            ([[1, 0, 1, 0], [0, 1, 0, 1], [1, 0, 1, 0], [0, 1, 0, 1]])
        )
        y_pred = np.array(
            ([[0, 1, 0, 1], [1, 0, 1, 1], [0, 1, 0, 1], [1, 0, 1, 1]])
        )
        output = losses.Tversky(alpha=0.2, beta=0.8)(y_true, y_pred)
        self.assertAllClose(output, 0.7916667)

    def test_dtype_arg(self):
        y_true = np.array(([[1, 2], [1, 2]]))
        y_pred = np.array(([[4, 1], [6, 1]]))
        output = losses.Tversky(dtype="bfloat16")(y_true, y_pred)
        self.assertDType(output, "bfloat16")
11:    def test_config(self):
12-        sum_obj = reduction_metrics.Sum(name="sum", dtype="float32")
13-        self.assertEqual(sum_obj.name, "sum")
14-        self.assertEqual(len(sum_obj.variables), 1)
15-        self.assertEqual(sum_obj._dtype, "float32")
16-
17-        # Check save and restore config
18-        sum_obj2 = reduction_metrics.Sum.from_config(sum_obj.get_config())
19-        self.assertEqual(sum_obj2.name, "sum")
20-        self.assertEqual(len(sum_obj2.variables), 1)
21-        self.assertEqual(sum_obj2._dtype, "float32")
22-
23-    def test_unweighted(self):
--
49:    def test_config(self):
50-        mean_obj = reduction_metrics.Mean(name="mean", dtype="float32")
51-        self.assertEqual(mean_obj.name, "mean")
52-        self.assertEqual(len(mean_obj.variables), 2)
53-        self.assertEqual(mean_obj._dtype, "float32")
54-
55-        # Check save and restore config
56-        mean_obj2 = reduction_metrics.Mean.from_config(mean_obj.get_config())
57-        self.assertEqual(mean_obj2.name, "mean")
58-        self.assertEqual(len(mean_obj2.variables), 2)
59-        self.assertEqual(mean_obj2._dtype, "float32")
60-
61-    def test_unweighted(self):
--
107:    def test_config(self):
108-        mse_obj = reduction_metrics.MeanMetricWrapper(
109-            fn=mse, name="mse", dtype="float32"
110-        )
111-        self.assertEqual(mse_obj.name, "mse")
112-        self.assertEqual(len(mse_obj.variables), 2)
113-        self.assertEqual(mse_obj._dtype, "float32")
114-        # Check save and restore config
115-        mse_obj2 = reduction_metrics.MeanMetricWrapper.from_config(
116-            mse_obj.get_config()
117-        )
118-        self.assertEqual(mse_obj2.name, "mse")
import numpy as np

from keras.src import backend
from keras.src import testing
from keras.src.backend.common.keras_tensor import KerasTensor
from keras.src.metrics import reduction_metrics
from keras.src.saving import register_keras_serializable


class SumTest(testing.TestCase):
    def test_config(self):
        sum_obj = reduction_metrics.Sum(name="sum", dtype="float32")
        self.assertEqual(sum_obj.name, "sum")
        self.assertEqual(len(sum_obj.variables), 1)

~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/src/losses/loss_test.py",
 "old": "        loss_fn = ExampleLoss(dtype=\"float16\")\n        loss = loss_fn(y_true, y_pred)\n        self.assertEqual(backend.standardize_dtype(loss.dtype), \"float16\")\n",
 "new": "        loss_fn = ExampleLoss(dtype=\"float16\")\n        loss = loss_fn(y_true, y_pred)\n        self.assertEqual(backend.standardize_dtype(loss.dtype), \"float16\")\n\n        # Test `DTypePolicy` and policy names for `dtype` argument\n        for dtype, expected_dtype in (\n            (dtype_policies.DTypePolicy(\"float32\"), \"float32\"),\n            (dtype_policies.DTypePolicy(\"mixed_float16\"), \"float16\"),\n            (dtype_policies.FloatDTypePolicy(\"mixed_float16\"), \"float16\"),\n            (\n                dtype_policies.QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\"),\n                \"bfloat16\",\n            ),\n            (\n                dtype_policies.QuantizedFloat8DTypePolicy(\n                    \"float8\", \"mixed_float16\"\n                ),\n                \"float16\",\n            ),\n            (dtype_policies.DTypePolicyMap(\"mixed_float16\"), \"float16\"),\n            (\"mixed_float16\", \"float16\"),\n        ):\n            loss_fn = ExampleLoss(dtype=dtype)\n            self.assertEqual(loss_fn.dtype, expected_dtype)\n            loss = loss_fn(\n                y_true, y_pred, sample_weight=np.ones((4,), \"float32\")\n            )\n            self.assertEqual(\n                backend.standardize_dtype(loss.dtype), expected_dtype\n            )\n            self.assertAllClose(\n                ops.cast(loss, \"float32\"),\n                np.mean((y_true - y_pred) ** 2),\n                atol=1e-2,\n            )\n\n        # Plain dtypes that share a prefix with the quantization modes\n        self.assertEqual(ExampleLoss(dtype=\"int8\").dtype, \"int8\")\n        # Default\n        self.assertEqual(ExampleLoss().dtype, backend.floatx())\n\n        # `dtype` setter should raise AttributeError\n        with self.assertRaises(AttributeError):\n            loss_fn.dtype = \"bfloat16\"\n\n    def test_default_dtype_ignores_global_policy(self):\n        global_policy = dtype_policies.dtype_policy.dtype_policy()\n        try:\n            dtype_policies.dtype_policy.set_dtype_policy(\"mixed_float16\")\n            self.assertEqual(ExampleLoss().dtype, backend.floatx())\n        finally:\n            dtype_policies.dtype_policy.set_dtype_policy(global_policy)\n"
}
~~~

**Result 10**

~~~
Edited /testbed/keras/src/losses/loss_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/losses/loss_test.py",
 "old": "from keras.src import backend\n",
 "new": "from keras.src import backend\nfrom keras.src import dtype_policies\n"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/losses/loss_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/keras/src/metrics/metric_test.py",
 "old": "        with self.assertRaises(ValueError):\n            metrics_module.get(\"typo\")\n",
 "new": "        with self.assertRaises(ValueError):\n            metrics_module.get(\"typo\")\n\n    def test_dtype_arg(self):\n        y_true = np.array([1.0, 0.0, 1.0, 0.0], dtype=\"float32\")\n        y_pred = np.array([0.1, 0.2, 0.3, 0.4], dtype=\"float32\")\n        expected = np.mean((y_true - y_pred) ** 2)\n\n        for dtype, expected_dtype in (\n            (\"float16\", \"float16\"),\n            (dtype_policies.DTypePolicy(\"float32\"), \"float32\"),\n            (dtype_policies.DTypePolicy(\"mixed_float16\"), \"float16\"),\n            (dtype_policies.FloatDTypePolicy(\"mixed_float16\"), \"float16\"),\n            (\n                dtype_policies.QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\"),\n                \"bfloat16\",\n            ),\n            (dtype_policies.DTypePolicyMap(\"mixed_float16\"), \"float16\"),\n            (\"mixed_float16\", \"float16\"),\n        ):\n            metric = ExampleMetric(name=\"mse\", dtype=dtype)\n            self.assertEqual(metric.dtype, expected_dtype)\n            metric.update_state(y_true, y_pred)\n            self.assertAllClose(metric.result(), expected, atol=1e-2)\n\n            for metric in (\n                metrics_module.Mean(dtype=dtype),\n                metrics_module.MeanSquaredError(dtype=dtype),\n            ):\n                self.assertEqual(metric.dtype, expected_dtype)\n                self.assertEqual(metric.get_config()[\"dtype\"], expected_dtype)\n            metric.update_state(y_true[None], y_pred[None])\n            result = metric.result()\n            self.assertEqual(\n                backend.standardize_dtype(result.dtype), expected_dtype\n            )\n            self.assertAllClose(\n                ops.cast(result, \"float32\"), expected, atol=1e-2\n            )\n\n        # Plain dtypes that share a prefix with the quantization modes\n        self.assertEqual(ExampleMetric(dtype=\"int8\").dtype, \"int8\")\n        # Default\n        self.assertEqual(ExampleMetric().dtype, backend.floatx())\n\n        # `dtype` setter should raise AttributeError\n        with self.assertRaises(AttributeError):\n            metric.dtype = \"bfloat16\"\n\n    def test_serialization_with_dtype_policy(self):\n        self.run_class_serialization_test(\n            metrics_module.MeanSquaredError(\n                dtype=dtype_policies.DTypePolicy(\"mixed_float16\")\n            )\n        )\n"
}
~~~

**Result 12**

~~~
Edited /testbed/keras/src/metrics/metric_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/metrics/metric_test.py",
 "old": "from keras.src import backend\n",
 "new": "from keras.src import backend\nfrom keras.src import dtype_policies\n"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/metrics/metric_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy_test.py",
 "old": "            policy, QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\")\n        )\n\n\nclass QuantizedDTypePolicyTest(",
 "new": "            policy, QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\")\n        )\n\n    def test_hash(self):\n        policy = DTypePolicy(\"mixed_bfloat16\")\n        self.assertEqual(hash(policy), hash(DTypePolicy(\"mixed_bfloat16\")))\n        # Equal objects must have the same hash\n        self.assertEqual(hash(policy), hash(FloatDTypePolicy(\"mixed_bfloat16\")))\n        self.assertLen({policy, FloatDTypePolicy(\"mixed_bfloat16\")}, 1)\n        self.assertLen({policy, DTypePolicy(\"float32\")}, 2)\n\n    def test_as_dtype(self):\n        x = np.random.normal(size=(10, 10))\n        for cls in (DTypePolicy, FloatDTypePolicy):\n            for name in (\"float32\", \"float16\"):\n                policy = cls(name)\n                self.assertEqual(backend.standardize_dtype(policy), name)\n                y = ops.convert_to_tensor(x, dtype=policy)\n                self.assertEqual(backend.standardize_dtype(y.dtype), name)\n                y = ops.cast(y, policy)\n                self.assertEqual(backend.standardize_dtype(y.dtype), name)\n\n        policy = DTypePolicy(\"float32\")\n        self.assertIs(dtypes.PYTHON_DTYPES_MAP.get(policy, policy), policy)\n\n        # A mixed policy doesn't name a single dtype\n        with self.assertRaisesRegex(ValueError, \"Invalid dtype\"):\n            backend.standardize_dtype(DTypePolicy(\"mixed_float16\"))\n\n\nclass QuantizedDTypePolicyTest("
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy_test.py",
 "old": "            policy, QuantizedFloat8DTypePolicy(\"float8\", \"mixed_bfloat16\")\n        )\n\n    @parameterized",
 "new": "            policy, QuantizedFloat8DTypePolicy(\"float8\", \"mixed_bfloat16\")\n        )\n\n    def test_hash(self):\n        policy = QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\")\n        same = QuantizedDTypePolicy(\"int8\", \"mixed_bfloat16\")\n        self.assertEqual(hash(policy), hash(same))\n        self.assertLen({policy, same, DTypePolicy(\"mixed_bfloat16\")}, 2)\n\n        policy = QuantizedFloat8DTypePolicy(\"float8\", \"mixed_bfloat16\")\n        same = QuantizedFloat8DTypePolicy(\"float8\", \"mixed_bfloat16\")\n        other = QuantizedFloat8DTypePolicy(\n            \"float8\", \"mixed_bfloat16\", amax_history_length=8\n        )\n        self.assertEqual(hash(policy), hash(same))\n        self.assertLen({policy, same, other}, 2)\n\n    @parameterized"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
cd /testbed; sed -n 1,25p keras/src/dtype_policies/dtype_policy_test.py; sed -n 1,75p keras/src/backend/common/dtypes.py
~~~

**Result 16**

~~~
exit code 0, 0.2s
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


class DTypePolicyTest(test_case.TestCase, parameterized.TestCase):
    """Test `DTypePolicy`.

    In the tests, we also test `DTypePolicy` for historical reasons.
    """

    def setUp(self):
        """Record the global dtype policy before each test."""
        super().setUp()
        self._global_dtype_policy = dtype_policy()

import functools

from keras.src.api_export import keras_export
from keras.src.backend import config
from keras.src.backend.common.variables import standardize_dtype

BOOL_TYPES = ("bool",)
INT_TYPES = (
    "uint8",
    "uint16",
    "uint32",
    "uint64",
    "int8",
    "int16",
    "int32",
    "int64",
)
FLOAT_TYPES = ("bfloat16", "float16", "float32", "float64")
WEAK_TYPES = ("int", "float")
# We need to separate float8 from float because there are no implicit
# conversions from float8 dtypes to other dtypes.
# Ref: https://github.com/google/jax/issues/16705
FLOAT8_TYPES = ("float8_e4m3fn", "float8_e5m2")

# All supported dtypes in Keras
ALLOWED_DTYPES = (
    "float16",
    "float32",
    "float64",
    "uint8",
    "uint16",
    "uint32",
    "uint64",
    "int8",
    "int16",
    "int32",
    "int64",
    "bfloat16",
    "bool",
    "string",
    "float8_e4m3fn",
    "float8_e5m2",
)
PYTHON_DTYPES_MAP = {
    bool: "bool",
    int: "int64" if config.backend() == "tensorflow" else "int32",
    float: "float32",
    str: "string",
    # special case for string value
    "int": "int64" if config.backend() == "tensorflow" else "int32",
}

# We adapted the type promotion lattice from JAX. Ref:
# https://github.com/google/jax/blob/main/jax/_src/dtypes.py


def _type_promotion_lattice():
    """
    Return the type promotion lattice in the form of a DAG.
    This DAG maps each type to its immediately higher type on the lattice.
    """
    (b1,) = BOOL_TYPES
    (u1, u2, u4, u8, i1, i2, i4, i8) = INT_TYPES
    bf, f2, f4, f8 = FLOAT_TYPES
    i_, f_ = WEAK_TYPES
    out = {
        b1: [i_],
        u1: [i2, u2],
        u2: [i4, u4],
        u4: [i8, u8],
        u8: [f_],
        i_: [u1, i1],
        i1: [i2],
        i2: [i4],
        i4: [i8],

~~~

#### 17. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy_test.py",
 "old": "from absl.testing import parameterized\n\nfrom keras.src.dtype_policies import deserialize\n",
 "new": "import numpy as np\nfrom absl.testing import parameterized\n\nfrom keras.src import backend\nfrom keras.src import ops\nfrom keras.src.backend.common import dtypes\nfrom keras.src.dtype_policies import deserialize\n"
}
~~~

**Result 17**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
cd /testbed; python -m pytest -q keras/src/losses/loss_test.py keras/src/metrics/metric_test.py keras/src/dtype_policies 2>&1 | grep -E "^(FAILED|ERROR|E  )|passed|failed"
~~~

**Result 18**

~~~
exit code 0, 7.7s
E           AssertionError: <DTypePolicy "float32"> != 'float32'
2026-12-23 12:26:52.726051: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
E           AssertionError: <DTypePolicy "float32"> != 'float32'
E       TypeError: unhashable type: 'DTypePolicy'
E       TypeError: unhashable type: 'DTypePolicy'
E       TypeError: unhashable type: 'DTypePolicy'
E       TypeError: unhashable type: 'QuantizedDTypePolicy'
FAILED keras/src/losses/loss_test.py::LossTest::test_dtype_arg - AssertionErr...
FAILED keras/src/metrics/metric_test.py::MetricTest::test_dtype_arg - Asserti...
FAILED keras/src/metrics/metric_test.py::MetricTest::test_serialization_with_dtype_policy
FAILED keras/src/dtype_policies/dtype_policy_test.py::DTypePolicyTest::test_as_dtype
FAILED keras/src/dtype_policies/dtype_policy_test.py::DTypePolicyTest::test_hash
FAILED keras/src/dtype_policies/dtype_policy_test.py::QuantizedDTypePolicyTest::test_hash
======================== 6 failed, 103 passed in 0.83s =========================

~~~

#### 19. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy.py",
 "old": "        return self._name == other._name\n\n    def _should_cast(",
 "new": "        return self._name == other._name\n\n    # Defining `__eq__` disables the inherited `__hash__`. Policies that are\n    # equal always have the same name, regardless of their class.\n    def __hash__(self):\n        return hash(self._name)\n\n    def _should_cast("
}
~~~

**Result 19**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy.py",
 "old": "            and self._source_name == other._source_name\n        )\n",
 "new": "            and self._source_name == other._source_name\n        )\n\n    __hash__ = DTypePolicy.__hash__\n"
}
~~~

**Result 20**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy.py",
 "old": "        return self._amax_history_length == other._amax_history_length\n",
 "new": "        return self._amax_history_length == other._amax_history_length\n\n    __hash__ = QuantizedDTypePolicy.__hash__\n"
}
~~~

**Result 21**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/dtype_policy_map.py",
 "old": "    def __len__(self):\n        return len(self._policy_map)\n",
 "new": "    # Like any other mutable mapping, `DTypePolicyMap` is not hashable.\n    __hash__ = None\n\n    def __len__(self):\n        return len(self._policy_map)\n"
}
~~~

**Result 22**

~~~
Edited /testbed/keras/src/dtype_policies/dtype_policy_map.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/__init__.py",
 "old": "            f\"or an instance of DTypePolicy. Received: dtype={identifier}\"\n        )\n",
 "new": "            f\"or an instance of DTypePolicy. Received: dtype={identifier}\"\n        )\n\n\ndef get_compute_dtype(identifier):\n    \"\"\"Resolves a dtype or a dtype policy identifier to a single dtype string.\n\n    This is meant for objects that only have a compute dtype, such as losses\n    and metrics.\n\n    Args:\n        identifier: A dtype, or any identifier supported by\n            `keras.dtype_policies.get`.\n\n    Returns:\n        The compute dtype, as a string.\n    \"\"\"\n    # Plain dtypes such as `\"int8\"` must not be parsed as quantized policies.\n    if isinstance(identifier, str) and identifier in dtypes.ALLOWED_DTYPES:\n        return identifier\n    return get(identifier).compute_dtype\n"
}
~~~

**Result 23**

~~~
Edited /testbed/keras/src/dtype_policies/__init__.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/keras/src/dtype_policies/__init__.py",
 "old": "from keras.src.api_export import keras_export\n",
 "new": "from keras.src.api_export import keras_export\nfrom keras.src.backend.common import dtypes\n"
}
~~~

**Result 24**

~~~
Edited /testbed/keras/src/dtype_policies/__init__.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/keras/src/losses/loss.py",
 "old": "        self.dtype = dtype or backend.floatx()\n",
 "new": "        self._dtype = dtype_policies.get_compute_dtype(\n            backend.floatx() if dtype is None else dtype\n        )\n\n    @property\n    def dtype(self):\n        return self._dtype\n"
}
~~~

**Result 25**

~~~
Edited /testbed/keras/src/losses/loss.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/keras/src/losses/loss.py",
 "old": "from keras.src import backend\nfrom keras.src import ops\n",
 "new": "from keras.src import backend\nfrom keras.src import dtype_policies\nfrom keras.src import ops\n"
}
~~~

**Result 26**

~~~
Edited /testbed/keras/src/losses/loss.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/keras/src/losses/loss.py",
 "old": "    \"\"\"Loss base class.\n\n",
 "new": "    \"\"\"Loss base class.\n\n    Args:\n        reduction: Type of reduction to apply to the loss. In almost all cases\n            this should be `\"sum_over_batch_size\"`.\n            Supported options are `\"sum\"`, `\"sum_over_batch_size\"` or `None`.\n        name: Optional name for the loss instance.\n        dtype: The dtype of the loss's computations. Defaults to `None`, which\n            means using `keras.backend.floatx()`. `keras.backend.floatx()` is a\n            `\"float32\"` unless set to different value\n            (via `keras.backend.set_floatx()`). If a `keras.DTypePolicy` is\n            provided, then the `compute_dtype` will be utilized.\n\n"
}
~~~

**Result 27**

~~~
Edited /testbed/keras/src/losses/loss.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/keras/src/metrics/metric.py",
 "old": "        self._dtype = dtype or backend.floatx()\n",
 "new": "        self._dtype = dtype_policies.get_compute_dtype(\n            backend.floatx() if dtype is None else dtype\n        )\n"
}
~~~

**Result 28**

~~~
Edited /testbed/keras/src/metrics/metric.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/keras/src/metrics/metric.py",
 "old": "from keras.src import backend\nfrom keras.src import initializers\n",
 "new": "from keras.src import backend\nfrom keras.src import dtype_policies\nfrom keras.src import initializers\n"
}
~~~

**Result 29**

~~~
Edited /testbed/keras/src/metrics/metric.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/keras/src/metrics/metric.py",
 "old": "        dtype: (Optional) data type of the metric result.\n\n    Example:",
 "new": "        dtype: The dtype of the metric's computations. Defaults to `None`, which\n            means using `keras.backend.floatx()`. `keras.backend.floatx()` is a\n            `\"float32\"` unless set to different value\n            (via `keras.backend.set_floatx()`). If a `keras.DTypePolicy` is\n            provided, then the `compute_dtype` will be utilized.\n\n    Example:"
}
~~~

**Result 30**

~~~
Edited /testbed/keras/src/metrics/metric.py (1 replacement(s)).
~~~

#### 31. bash

~~~
{
 "command": "cd /testbed; T=\"keras/src/losses keras/src/metrics keras/src/dtype_policies keras/src/trainers keras/src/backend/common keras/src/saving keras/src/layers/layer_test.py keras/src/ops/operation_test.py keras/src/ops/core_test.py keras/src/models\"\nfor b in tensorflow jax torch numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q $T 2>&1 | grep -E \"^(FAILED|ERROR|E   )|passed|failed,\" | tail -25; done\ncat > /tmp/i.py <<'E'\nimport keras\nfrom keras import ops\nimport numpy as np\nx = np.random.normal(size=(10, 10))\nprint(ops.convert_to_tensor(x, dtype=keras.DTypePolicy('float32')).dtype)\nclass L(keras.losses.Loss):\n    def __init__(self, reduction=\"sum_over_batch_size\"):\n        super().__init__(reduction=reduction, dtype=keras.DTypePolicy('float32'))\n    def call(self,a,b): return (a-b)**2\nprint(L()(x,x+1))\nE\npython /tmp/i.py 2>&1 | tail -2; git status --short; ruff --version; black --check --line-length 80 keras/src/losses keras/src/metrics keras/src/dtype_policies 2>&1 | tail -3",
 "timeout_s": 3000
}
~~~

**Result 31**

~~~
exit code 0, 30.4s
== tensorflow
E   ModuleNotFoundError: No module named 'pandas'
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
== jax
E   ModuleNotFoundError: No module named 'pandas'
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
== torch
E   ModuleNotFoundError: No module named 'pandas'
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
== numpy
E   ModuleNotFoundError: No module named 'pandas'
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
<dtype: 'float32'>
tf.Tensor(1.0, shape=(), dtype=float32)
 M keras/src/dtype_policies/__init__.py
 M keras/src/dtype_policies/dtype_policy.py
 M keras/src/dtype_policies/dtype_policy_map.py
 M keras/src/dtype_policies/dtype_policy_test.py
 M keras/src/losses/loss.py
 M keras/src/losses/loss_test.py
 M keras/src/metrics/metric.py
 M keras/src/metrics/metric_test.py
/usr/bin/bash: line 15: ruff: command not found
/usr/bin/bash: line 15: black: command not found

~~~

**Assistant**

~~~
The issue's own script now works. The suite stopped at collection because `pandas` isn't installed, which my change doesn't affect, so I'm rerunning without that file.
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; T=\"keras/src/losses keras/src/metrics keras/src/dtype_policies keras/src/trainers keras/src/backend/common keras/src/saving keras/src/layers/layer_test.py keras/src/ops/operation_test.py keras/src/ops/core_test.py keras/src/models --ignore keras/src/trainers/data_adapters/array_data_adapter_test.py\"\nfor b in tensorflow jax torch numpy; do echo \"== $b\"; KERAS_BACKEND=$b timeout 800 python -m pytest -q $T > /tmp/$b.log 2>&1; grep -E \"^(FAILED|ERROR)|passed|failed,\" /tmp/$b.log | tail -25; done; git status --short | grep '??'",
 "timeout_s": 3300
}
~~~

**Result 32**

~~~
exit code 1, 353.0s
== tensorflow
FAILED keras/src/backend/common/dtypes_test.py::DtypesTest::test_empty_lub_in_least_upper_bound
============ 1 failed, 1514 passed, 23 skipped in 62.13s (0:01:02) =============
== jax
================= 1507 passed, 31 skipped in 81.77s (0:01:21) ==================
== torch
================= 1400 passed, 50 skipped in 162.53s (0:02:42) =================
== numpy
====================== 1331 passed, 207 skipped in 17.27s ======================

~~~

**Assistant**

~~~
TensorFlow shows one failure, so I'm checking whether it also fails on the untouched commit.
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base; cd /tmp/base; python -c \"import keras;print(keras.__file__)\" 2>/dev/null; python -m pytest -q keras/src/backend/common 2>&1 | grep -E \"^(FAILED|E  )|passed\"; cd /testbed;  python -m pytest -q keras/src/backend/common 2>&1 | grep -E \"^(FAILED|E  )|passed\"; rm -rf /tmp/base; git diff -- keras/src/losses/loss.py keras/src/metrics/metric.py keras/src/dtype_policies/__init__.py keras/src/dtype_policies/dtype_policy.py keras/src/dtype_policies/dtype_policy_map.py | grep '^[+-]'",
 "timeout_s": 600
}
~~~

**Result 33**

~~~
exit code 0, 22.0s
/tmp/base/keras/__init__.py
======================= 424 passed, 12 skipped in 1.82s ========================
======================= 424 passed, 12 skipped in 1.70s ========================
--- a/keras/src/dtype_policies/__init__.py
+++ b/keras/src/dtype_policies/__init__.py
+from keras.src.backend.common import dtypes
+
+
+def get_compute_dtype(identifier):
+    """Resolves a dtype or a dtype policy identifier to a single dtype string.
+
+    This is meant for objects that only have a compute dtype, such as losses
+    and metrics.
+
+    Args:
+        identifier: A dtype, or any identifier supported by
+            `keras.dtype_policies.get`.
+
+    Returns:
+        The compute dtype, as a string.
+    """
+    # Plain dtypes such as `"int8"` must not be parsed as quantized policies.
+    if isinstance(identifier, str) and identifier in dtypes.ALLOWED_DTYPES:
+        return identifier
+    return get(identifier).compute_dtype
--- a/keras/src/dtype_policies/dtype_policy.py
+++ b/keras/src/dtype_policies/dtype_policy.py
+    # Defining `__eq__` disables the inherited `__hash__`. Policies that are
+    # equal always have the same name, regardless of their class.
+    def __hash__(self):
+        return hash(self._name)
+
+    __hash__ = DTypePolicy.__hash__
+
+    __hash__ = QuantizedDTypePolicy.__hash__
+
--- a/keras/src/dtype_policies/dtype_policy_map.py
+++ b/keras/src/dtype_policies/dtype_policy_map.py
+    # Like any other mutable mapping, `DTypePolicyMap` is not hashable.
+    __hash__ = None
+
--- a/keras/src/losses/loss.py
+++ b/keras/src/losses/loss.py
+from keras.src import dtype_policies
+    Args:
+        reduction: Type of reduction to apply to the loss. In almost all cases
+            this should be `"sum_over_batch_size"`.
+            Supported options are `"sum"`, `"sum_over_batch_size"` or `None`.
+        name: Optional name for the loss instance.
+        dtype: The dtype of the loss's computations. Defaults to `None`, which
+            means using `keras.backend.floatx()`. `keras.backend.floatx()` is a
+            `"float32"` unless set to different value
+            (via `keras.backend.set_floatx()`). If a `keras.DTypePolicy` is
+            provided, then the `compute_dtype` will be utilized.
+
-        self.dtype = dtype or backend.floatx()
+        self._dtype = dtype_policies.get_compute_dtype(
+            backend.floatx() if dtype is None else dtype
+        )
+
+    @property
+    def dtype(self):
+        return self._dtype
--- a/keras/src/metrics/metric.py
+++ b/keras/src/metrics/metric.py
+from keras.src import dtype_policies
-        dtype: (Optional) data type of the metric result.
+        dtype: The dtype of the metric's computations. Defaults to `None`, which
+            means using `keras.backend.floatx()`. `keras.backend.floatx()` is a
+            `"float32"` unless set to different value
+            (via `keras.backend.set_floatx()`). If a `keras.DTypePolicy` is
+            provided, then the `compute_dtype` will be utilized.
-        self._dtype = dtype or backend.floatx()
+        self._dtype = dtype_policies.get_compute_dtype(
+            backend.floatx() if dtype is None else dtype
+        )

~~~

**Assistant**

~~~
On its own that test passes with and without my change, so the failure depends on the other tests in the run. I want the actual cause.
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; grep -n \"test_empty_lub_in_least_upper_bound\" -A45 /tmp/tensorflow.log | head -70; grep -n \"test_empty_lub\" -B3 -A22 keras/src/backend/common/dtypes_test.py; grep -n \"lru_cache\" -A12 keras/src/backend/common/dtypes.py\nmkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base; cd /tmp/base\npython -m pytest -q keras/src/losses keras/src/metrics keras/src/dtype_policies keras/src/trainers keras/src/backend/common --ignore keras/src/trainers/data_adapters/array_data_adapter_test.py 2>&1 | grep -E \"^FAILED|passed\"; rm -rf /tmp/base",
 "timeout_s": 900
}
~~~

**Result 34**

~~~
exit code 0, 43.8s
806:keras/src/backend/common/dtypes_test.py::DtypesTest::test_empty_lub_in_least_upper_bound FAILED [ 51%]
807-keras/src/backend/common/dtypes_test.py::DtypesTest::test_invalid_dtype_for_keras_promotion PASSED [ 52%]
808-keras/src/backend/common/dtypes_test.py::DtypesTest::test_invalid_dtype_in_least_upper_bound PASSED [ 52%]
809-keras/src/backend/common/dtypes_test.py::DtypesTest::test_invalid_float8_dtype PASSED [ 52%]
810-keras/src/backend/common/dtypes_test.py::DtypesTest::test_least_upper_bound_ensure_order_independence PASSED [ 52%]
811-keras/src/backend/common/dtypes_test.py::DtypesTest::test_least_upper_bound_no_element PASSED [ 52%]
812-keras/src/backend/common/dtypes_test.py::DtypesTest::test_least_upper_bound_single_element PASSED [ 52%]
813-keras/src/backend/common/dtypes_test.py::DtypesTest::test_least_upper_bound_with_no_common_upper_bound PASSED [ 52%]
814-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_bool PASSED [ 52%]
815-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_float PASSED [ 52%]
816-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_for_bfloat16 PASSED [ 52%]
817-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_for_bfloat16_with_precision PASSED [ 52%]
818-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_for_invalid_dtype PASSED [ 52%]
819-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_for_invalid_precision PASSED [ 52%]
820-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_int PASSED [ 52%]
821-keras/src/backend/common/dtypes_test.py::DtypesTest::test_resolve_weak_type_uint PASSED [ 52%]
822-keras/src/backend/common/dtypes_test.py::DtypesTest::test_respect_weak_type_for_bool PASSED [ 52%]
823-keras/src/backend/common/dtypes_test.py::DtypesTest::test_respect_weak_type_for_float PASSED [ 53%]
824-keras/src/backend/common/dtypes_test.py::DtypesTest::test_respect_weak_type_for_int PASSED [ 53%]
825-keras/src/backend/common/dtypes_test.py::DtypesTest::test_respect_weak_type_for_invalid_dtype PASSED [ 53%]
826-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_empty_list PASSED [ 53%]
827-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_none PASSED [ 53%]
828-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bfloat16_bool PASSED [ 53%]
829-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bfloat16_float PASSED [ 53%]
830-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bfloat16_int PASSED [ 53%]
831-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bool_bool PASSED [ 53%]
832-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bool_float PASSED [ 53%]
833-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_bool_int PASSED [ 53%]
834-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float16_bool PASSED [ 53%]
835-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float16_float PASSED [ 53%]
836-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float16_int PASSED [ 53%]
837-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float32_bool PASSED [ 53%]
838-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float32_float PASSED [ 54%]
839-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float32_int PASSED [ 54%]
840-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float64_bool PASSED [ 54%]
841-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float64_float PASSED [ 54%]
842-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_float64_int PASSED [ 54%]
843-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int16_bool PASSED [ 54%]
844-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int16_float PASSED [ 54%]
845-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int16_int PASSED [ 54%]
846-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int32_bool PASSED [ 54%]
847-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int32_float PASSED [ 54%]
848-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int32_int PASSED [ 54%]
849-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int64_bool PASSED [ 54%]
850-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int64_float PASSED [ 54%]
851-keras/src/backend/common/dtypes_test.py::DtypesTest::test_result_type_with_python_scalar_types_int64_int PASSED [ 54%]
--
1548:________________ DtypesTest.test_empty_lub_in_least_upper_bound ________________
1549-
1550:self = <keras.src.backend.common.dtypes_test.DtypesTest testMethod=test_empty_lub_in_least_upper_bound>
1551-
1552:    def test_empty_lub_in_least_upper_bound(self):
1553-        dtype1 = "float32"
1554-        dtype2 = "int32"
1555-        with patch.dict(
1556-            dtypes.LATTICE_UPPER_BOUNDS,
1557-            {"float32": set(), "int32": set()},
1558-            clear=True,
1559-        ):
1560-            with self.assertRaisesRegex(
1561-                ValueError, "no available implicit dtype promotion path"
1562-            ):
1563->               dtypes._least_upper_bound(dtype1, dtype2)
1564-E               AssertionError: ValueError not raised
1565-
1566-keras/src/backend/common/dtypes_test.py:155: AssertionError
1567-=========================== short test summary info ============================
1568:FAILED keras/src/backend/common/dtypes_test.py::DtypesTest::test_empty_lub_in_least_upper_bound
1569-============ 1 failed, 1514 passed, 23 skipped in 62.13s (0:01:02) =============
141-        ):
142-            dtypes._least_upper_bound(invalid_dtype)
143-
144:    def test_empty_lub_in_least_upper_bound(self):
145-        dtype1 = "float32"
146-        dtype2 = "int32"
147-        with patch.dict(
148-            dtypes.LATTICE_UPPER_BOUNDS,
149-            {"float32": set(), "int32": set()},
150-            clear=True,
151-        ):
152-            with self.assertRaisesRegex(
153-                ValueError, "no available implicit dtype promotion path"
154-            ):
155-                dtypes._least_upper_bound(dtype1, dtype2)
156-
157-    def test_valid_dtype_leading_to_single_lub_element(self):
158-        self.assertEqual(
159-            dtypes._least_upper_bound("float32", "int32"), "float32"
160-        )
161-
162-    def test_valid_dtype_leading_to_keyerror_and_valueerror(self):
163-        invalid_dtype = "non_existent_dtype"
164-        with self.assertRaisesRegex(
165-            ValueError, "is not a valid dtype for Keras type promotion"
166-        ):
107:@functools.lru_cache(512)
108-def _least_upper_bound(*nodes):
109-    """Compute the least upper bound of a set of nodes.
110-
111-    Args:
112-        nodes: sequence of entries from dtypes + weak_types
113-
114-    Returns:
115-        The type representing the least upper bound of the input nodes on the
116-        promotion lattice.
117-    """
118-    # This function computes the least upper bound of a set of nodes N within a
119-    # partially ordered set defined by the lattice generated above.
--
179:@functools.lru_cache(maxsize=None)
180-def _respect_weak_type(dtype, weak_type):
181-    """Return the weak dtype of `dtype` if `weak_type==True`."""
182-    if weak_type:
183-        if dtype == "bool":
184-            return dtype
185-        elif "float" in dtype:
186-            return "float"
187-        elif "int" in dtype:
188-            return "int"
189-        else:
190-            raise ValueError(
191-                "Invalid value for argument `dtype`. Expected one of "
--
197:@functools.lru_cache(maxsize=None)
198-def _resolve_weak_type(dtype, precision="32"):
199-    """Resolve weak type by the precision of `backend.floatx()`."""
200-    extended_allowed_dtypes = set(ALLOWED_DTYPES).union(WEAK_TYPES)
201-    if dtype not in extended_allowed_dtypes:
202-        raise ValueError(
203-            "Invalid value for argument `dtype`. Expected one of "
204-            f"{extended_allowed_dtypes}. Received: dtype={dtype}"
205-        )
206-    if precision not in ["16", "32", "64"]:
207-        raise ValueError(
208-            f"Invalid value for argument `precision`. Expected one of "
209-            f"('16', '32', '64'). Received: precision={precision}"
FAILED keras/src/backend/common/dtypes_test.py::DtypesTest::test_empty_lub_in_least_upper_bound
================= 1 failed, 1187 passed, 22 skipped in 37.72s ==================

~~~

**Assistant**

~~~
`ops.convert_to_tensor(x, dtype=keras.DTypePolicy("float32"))` and a custom loss built with a `DTypePolicy` both work again. I ran the issue's first example and a runnable version of its custom loss to confirm.

**Cause:** `DTypePolicy` gained an `__eq__` in 3.4, which makes Python drop the inherited `__hash__`. The dtype lookup needs to hash the policy, so it raised `unhashable type`.

**The fix**
- **Policies are hashable again:** this covers `DTypePolicy`, `FloatDTypePolicy` and both quantized policies, and equal policies hash the same. `DTypePolicyMap` stays unhashable because it is a mutable mapping.
- **Losses and metrics accept any policy:** `Loss` and `Metric` now use the policy's compute dtype. `DTypePolicy("mixed_float16")`, or just `"mixed_float16"`, computes in `float16`, which answers the issue's last question. Plain dtypes such as `"int8"` still work, and the default is still `floatx()`.
- **Docs:** I updated the `Loss` and `Metric` docstrings to describe this.

**Behaviours to know about**
- `Loss.dtype` is now read-only, as `Metric.dtype` already was. Code that assigns `self.dtype` in a loss subclass will raise `AttributeError`.
- Passing a mixed policy directly to an op like `convert_to_tensor` raises `ValueError: Invalid dtype`, because it doesn't name a single dtype.
- An invalid dtype passed to a loss or metric now fails when you create it, not when you first use it.

**Tests:** I added cases for losses, metrics and policies. They pass on TensorFlow, JAX, Torch and NumPy, along with the related existing test folders, apart from two things:
- `test_empty_lub_in_least_upper_bound` fails on TensorFlow when run after other test folders. It fails the same way without my change and passes when `keras/src/backend/common` is run alone; it looks like a leftover cached result.
- I skipped `array_data_adapter_test.py` because `pandas` isn't installed here.

`black` and `ruff` aren't installed here either, so formatting is unchecked.
~~~

Session completed.
