# keras-team__keras-19863

Local evaluation result: resolved.

Submitted patch SHA-256: `77a25dcdb80f4acd0ee3e8b453b01727218206fce75d40561704cb3269bf9409`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat keras/src/models/model.py | head -420; python -c 'import keras; print(keras.__file__, keras.backend.backend())'
~~~

#### 2. bash

~~~
cd /testbed; sed -n 200,420p keras/src/layers/layer.py; grep -n "def \|build" keras/src/layers/layer.py | sed -n 1,400p
~~~

#### 3. bash

~~~
cd /testbed; cat keras/src/models/model_test.py | head -170; grep -n "def test" keras/src/models/model_test.py; cat keras/src/utils/summary_utils.py keras/src/utils/summary_utils_test.py; grep -rn "might_have_unbuilt_state\|_build_shapes_dict\|build_wrapper\|is_default\|_build_by_run" keras --include=*.py
~~~

**Result 1**

~~~
exit code 0, 6.5s
f6cf6a0e7 Fix CI
e0eaac473 Add option to save unzipped Keras model.
0ee33b5a8 Remove redundancy in device_mesh specification in ModelParallel
45e1175b7 Exclude benchmarks directory from distribution (#19861)
727b7ae4e Fix code formatting error in docstring (#19862)
import inspect
import json
import typing
import warnings

from keras.src import backend
from keras.src import utils
from keras.src.api_export import keras_export
from keras.src.layers.layer import Layer
from keras.src.models.variable_mapping import map_saveable_variables
from keras.src.saving import saving_api
from keras.src.trainers import trainer as base_trainer
from keras.src.utils import summary_utils
from keras.src.utils import traceback_utils

if backend.backend() == "tensorflow":
    from keras.src.backend.tensorflow.trainer import (
        TensorFlowTrainer as Trainer,
    )
elif backend.backend() == "jax":
    from keras.src.backend.jax.trainer import JAXTrainer as Trainer
elif backend.backend() == "torch":
    from keras.src.backend.torch.trainer import TorchTrainer as Trainer
elif backend.backend() == "numpy":
    from keras.src.backend.numpy.trainer import NumpyTrainer as Trainer
else:
    raise RuntimeError(
        f"Backend '{backend.backend()}' must implement the Trainer class."
    )


@keras_export(["keras.Model", "keras.models.Model"])
class Model(Trainer, base_trainer.Trainer, Layer):
    """A model grouping layers into an object with training/inference features.

    There are three ways to instantiate a `Model`:

    ## With the "Functional API"

    You start from `Input`,
    you chain layer calls to specify the model's forward pass,
    and finally, you create your model from inputs and outputs:

    ```python
    inputs = keras.Input(shape=(37,))
    x = keras.layers.Dense(32, activation="relu")(inputs)
    outputs = keras.layers.Dense(5, activation="softmax")(x)
    model = keras.Model(inputs=inputs, outputs=outputs)
    ```

    Note: Only dicts, lists, and tuples of input tensors are supported. Nested
    inputs are not supported (e.g. lists of list or dicts of dict).

    A new Functional API model can also be created by using the
    intermediate tensors. This enables you to quickly extract sub-components
    of the model.

    Example:

    ```python
    inputs = keras.Input(shape=(None, None, 3))
    processed = keras.layers.RandomCrop(width=128, height=128)(inputs)
    conv = keras.layers.Conv2D(filters=32, kernel_size=3)(processed)
    pooling = keras.layers.GlobalAveragePooling2D()(conv)
    feature = keras.layers.Dense(10)(pooling)

    full_model = keras.Model(inputs, feature)
    backbone = keras.Model(processed, conv)
    activations = keras.Model(conv, feature)
    ```

    Note that the `backbone` and `activations` models are not
    created with `keras.Input` objects, but with the tensors that originate
    from `keras.Input` objects. Under the hood, the layers and weights will
    be shared across these models, so that user can train the `full_model`, and
    use `backbone` or `activations` to do feature extraction.
    The inputs and outputs of the model can be nested structures of tensors as
    well, and the created models are standard Functional API models that support
    all the existing APIs.

    ## By subclassing the `Model` class

    In that case, you should define your
    layers in `__init__()` and you should implement the model's forward pass
    in `call()`.

    ```python
    class MyModel(keras.Model):
        def __init__(self):
            super().__init__()
            self.dense1 = keras.layers.Dense(32, activation="relu")
            self.dense2 = keras.layers.Dense(5, activation="softmax")

        def call(self, inputs):
            x = self.dense1(inputs)
            return self.dense2(x)

    model = MyModel()
    ```

    If you subclass `Model`, you can optionally have
    a `training` argument (boolean) in `call()`, which you can use to specify
    a different behavior in training and inference:

    ```python
    class MyModel(keras.Model):
        def __init__(self):
            super().__init__()
            self.dense1 = keras.layers.Dense(32, activation="relu")
            self.dense2 = keras.layers.Dense(5, activation="softmax")
            self.dropout = keras.layers.Dropout(0.5)

        def call(self, inputs, training=False):
            x = self.dense1(inputs)
            x = self.dropout(x, training=training)
            return self.dense2(x)

    model = MyModel()
    ```

    Once the model is created, you can config the model with losses and metrics
    with `model.compile()`, train the model with `model.fit()`, or use the model
    to do prediction with `model.predict()`.

    ## With the `Sequential` class

    In addition, `keras.Sequential` is a special case of model where
    the model is purely a stack of single-input, single-output layers.

    ```python
    model = keras.Sequential([
        keras.Input(shape=(None, None, 3)),
        keras.layers.Conv2D(filters=32, kernel_size=3),
    ])
    ```
    """

    def __new__(cls, *args, **kwargs):
        # Signature detection for usage of `Model` as a `Functional`
        if functional_init_arguments(args, kwargs) and cls == Model:
            from keras.src.models.functional import Functional

            return Functional.__new__(Functional, *args, **kwargs)
        return typing.cast(Model, super().__new__(cls))

    def __init__(self, *args, **kwargs):
        Trainer.__init__(self)
        from keras.src.models import functional

        # Signature detection for usage of a `Model` subclass
        # as a `Functional` subclass
        if functional_init_arguments(args, kwargs):
            inject_functional_model_class(self.__class__)
            functional.Functional.__init__(self, *args, **kwargs)
        else:
            Layer.__init__(self, *args, **kwargs)

    def call(self, *args, **kwargs):
        raise NotImplementedError(
            f"Model {self.__class__.__name__} d
...[802 characters omitted]...
.

        Returns:
            A layer instance.
        """
        if index is not None and name is not None:
            raise ValueError(
                "Provide only a layer name or a layer index. Received: "
                f"index={index}, name={name}."
            )
        if index is not None:
            if len(self.layers) <= index:
                raise ValueError(
                    f"Was asked to retrieve layer at index {index}"
                    f" but model only has {len(self.layers)}"
                    " layers."
                )
            else:
                return self.layers[index]

        if name is not None:
            for layer in self.layers:
                if layer.name == name:
                    return layer
            raise ValueError(
                f"No such layer: {name}. Existing layers are: "
                f"{list(layer.name for layer in self.layers)}."
            )
        raise ValueError(
            "Provide either a layer name or layer index at `get_layer`."
        )

    @traceback_utils.filter_traceback
    def summary(
        self,
        line_length=None,
        positions=None,
        print_fn=None,
        expand_nested=False,
        show_trainable=False,
        layer_range=None,
    ):
        """Prints a string summary of the network.

        Args:
            line_length: Total length of printed lines
                (e.g. set this to adapt the display to different
                terminal window sizes).
            positions: Relative or absolute positions of log elements
                in each line. If not provided, becomes
                `[0.3, 0.6, 0.70, 1.]`. Defaults to `None`.
            print_fn: Print function to use. By default, prints to `stdout`.
                If `stdout` doesn't work in your environment, change to `print`.
                It will be called on each line of the summary.
                You can set it to a custom function
                in order to capture the string summary.
            expand_nested: Whether to expand the nested models.
                Defaults to `False`.
            show_trainable: Whether to show if a layer is trainable.
                Defaults to `False`.
            layer_range: a list or tuple of 2 strings,
                which is the starting layer name and ending layer name
                (both inclusive) indicating the range of layers to be printed
                in summary. It also accepts regex patterns instead of exact
                names. In this case, the start predicate will be
                the first element that matches `layer_range[0]`
                and the end predicate will be the last element
                that matches `layer_range[1]`.
                By default `None` considers all layers of the model.

        Raises:
            ValueError: if `summary()` is called before the model is built.
        """
        summary_utils.print_summary(
            self,
            line_length=line_length,
            positions=positions,
            print_fn=print_fn,
            expand_nested=expand_nested,
            show_trainable=show_trainable,
            layer_range=layer_range,
        )

    @traceback_utils.filter_traceback
    def save(self, filepath, overwrite=True, zipped=True, **kwargs):
        """Saves a model as a `.keras` file.

        Args:
            filepath: `str` or `pathlib.Path` object.
                The path where to save the model. Must end in `.keras`
                (unless saving the model as an unzipped directory
                via `zipped=False`).
            overwrite: Whether we should overwrite any existing model at
                the target location, or instead ask the user via
                an interactive prompt.
            zipped: Whether to save the model as a zipped `.keras`
                archive (default), or as an unzipped directory.

        Example:

        ```python
        model = keras.Sequential(
            [
                keras.layers.Dense(5, input_shape=(3,)),
                keras.layers.Softmax(),
            ],
        )
        model.save("model.keras")
        loaded_model = keras.saving.load_model("model.keras")
        x = keras.random.uniform((10, 3))
        assert np.allclose(model.predict(x), loaded_model.predict(x))
        ```

        Note that `model.save()` is an alias for `keras.saving.save_model()`.

        The saved `.keras` file contains:

        - The model's configuration (architecture)
        - The model's weights
        - The model's optimizer's state (if any)

        Thus models can be reinstantiated in the exact same state.
        """
        return saving_api.save_model(
            self, filepath, overwrite=overwrite, zipped=zipped, **kwargs
        )

    @traceback_utils.filter_traceback
    def save_weights(self, filepath, overwrite=True):
        """Saves all layer weights to a `.weights.h5` file.

        Args:
            filepath: `str` or `pathlib.Path` object.
                Path where to save the model. Must end in `.weights.h5`.
            overwrite: Whether we should overwrite any existing model
                at the target location, or instead ask the user
                via an interactive prompt.
        """
        return saving_api.save_weights(self, filepath, overwrite=overwrite)

    @traceback_utils.filter_traceback
    def load_weights(self, filepath, skip_mismatch=False, **kwargs):
        """Load weights from a file saved via `save_weights()`.

        Weights are loaded based on the network's
        topology. This means the architecture should be the same as when the
        weights were saved. Note that layers that don't have weights are not
        taken into account in the topological ordering, so adding or removing
        layers is fine as long as they don't have weights.

        **Partial weight loading**

        If you have modified your model, for instance by adding a new layer
        (with weights) or by changing the shape of the weights of a layer,
        you can choose to ignore errors and continue loading
        by setting `skip_mismatch=True`. In this case any layer with
        mismatching weights will be skipped. A warning will be displayed
        for each skipped layer.

        Args:
            filepath: String, path to the weights file to load.
                It can either be a `.weights.h5` file
                or a legacy `.h5` weights file.
            skip_mismatch: Boolean, whether to skip loading of layers where
                there is a mismatch in the number of weights, or a mismatch in
                the shape of the weights.
        """
        saving_api.load_weights(
            self, filepath, skip_mismatch=skip_mismatch, **kwargs
        )

    def quantize(self, mode):
        """Quantize the weights of the model.

        Note that the model must be built first before calling this method.
        `quantize` will recursively call `quantize(mode)` in all layers and
        will be skipped if the layer doesn't implement the function.

        Args:
            mode: The mode of the quantization. Only 'int8' is supported at this
                time.
        """
        from keras.src.dtype_policies import QUANTIZATION_MODES

        if not self.built:
            raise ValueError(
                "The model must be built first before calling `quantize()`."
            )
        if mode not in QUANTIZATION_MODES:
            raise ValueError(
                "Invalid quantization mode. "
                f"Expected one of {QUANTIZATION_MODES}. Received: mode={mode}"
            )
        mode_changed = False
        for layer in self._flatten_layers():
            list_of_sublayers = list(layer._flatten_layers())
            if len(list_of_sublayers) == 1:  # leaves of the model
                try:
                    layer.quantize(mode)
                    mode_changed = True
                except NotImplementedError as e:
                    warnings.warn(str(e))
        # We need to set these functions to `None` to remake them for changed
        # call function
        if mode_changed:
            self.train_function = None
            self.test_function = None
            self.predict_function = None

    def build_from_config(self, config):
        if not config:
            return
        if "input_shape" in config:
            # Case: all inputs are in the first arg (possibly nested).
            if utils.is_default(self.build):
                status = self._build_by_run_for_single_pos_arg(
                    config["input_shape"]
                )
            else:
                try:
                    self.build(config["input_shape"])
                    status = True
                except:
                    status = False
            self._build_shapes_dict = config

        elif "shapes_dict" in config:
            # Case: inputs were recorded as multiple keyword arguments.
            if utils.is_default(self.build):
                status = self._build_by_run_for_kwargs(config["shapes_dict"])
            else:
                try:
                    self.build(**config["shapes_dict"])
                    status = True
                except:
                    status = False
            self._build_shapes_dict = config["shapes_dict"]
2026-12-23 12:13:22.952623: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:13:24.223513: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 12:13:26.512606: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
/testbed/keras/__init__.py tensorflow

~~~

**Result 2**

~~~
exit code 0, 0.2s
          self.total.assign(self.total + ops.sum(inputs))
          return self.total

    my_sum = ComputeSum(2)
    x = ops.ones((2, 2))
    y = my_sum(x)

    assert my_sum.weights == [my_sum.total]
    assert my_sum.non_trainable_weights == [my_sum.total]
    assert my_sum.trainable_weights == []
    ```
    """

    def __new__(cls, *args, **kwargs):
        # Wrap the user-provided build method in the build_decorator
        # to add name scope support and serialization support.
        obj = super().__new__(cls, *args, **kwargs)

        original_build_method = obj.build

        @wraps(original_build_method)
        def build_wrapper(*args, **kwargs):
            with obj._open_name_scope():
                original_build_method(*args, **kwargs)
            # Record build config.
            signature = inspect.signature(original_build_method)
            obj._build_shapes_dict = signature.bind(*args, **kwargs).arguments
            # Set built, post build actions, and lock state.
            obj.built = True
            obj._post_build()
            obj._lock_state()

        obj.build = build_wrapper
        return obj

    def __init__(
        self,
        *,
        activity_regularizer=None,
        trainable=True,
        dtype=None,
        autocast=True,
        name=None,
        **kwargs,
    ):
        BackendLayer.__init__(self)
        self._lock = False
        Operation.__init__(self, dtype=dtype, name=name)
        self.activity_regularizer = regularizers.get(activity_regularizer)
        input_dim_arg = kwargs.pop("input_dim", None)
        if input_dim_arg is not None:
            input_shape_arg = (input_dim_arg,)
        else:
            input_shape_arg = kwargs.pop("input_shape", None)
        if input_shape_arg is not None:
            warnings.warn(
                "Do not pass an `input_shape`/`input_dim` argument to "
                "a layer. When using Sequential models, "
                "prefer using an `Input(shape)` object as the "
                "first layer in the model instead.",
                stacklevel=2,
            )
            self._input_shape_arg = input_shape_arg
        if kwargs:
            raise ValueError(
                "Unrecognized keyword arguments "
                f"passed to {self.__class__.__name__}: {kwargs}"
            )

        self.built = False
        self.autocast = autocast
        self._input_spec = None
        self._called = False
        self.supports_jit = True

        self._trainable = trainable
        self._losses = []
        self._loss_ids = set()
        self._losses_override = []

        self._call_signature = inspect.signature(self.call)
        call_signature_parameters = [
            p.name for p in self._call_signature.parameters.values()
        ]
        self._call_has_training_arg = "training" in call_signature_parameters
        self._call_has_mask_arg = "mask" in call_signature_parameters

        self._supports_masking = not utils.is_default(self.compute_mask)
        # Whether to automatically convert (+ auto-cast) inputs to `call()`.
        self._convert_input_args = True
        # Whether to allow non-tensors as positional arguments in `call()`.
        self._allow_non_tensor_positional_args = False
        # Dict of shapes that were used to call `build()`.
        self._build_shapes_dict = None
        # Parent path
        self._parent_path = None
        self._initialize_tracker()

    @tracking.no_automatic_dependency_tracking
    def _initialize_tracker(self):
        if hasattr(self, "_tracker"):
            return

        trainable_variables = []
        non_trainable_variables = []
        layers = []
        metrics = []
        seed_generators = []
        self._tracker = tracking.Tracker(
            {
                "trainable_variables": (
                    lambda x: isinstance(x, backend.Variable) and x.trainable,
                    trainable_variables,
                ),
                "non_trainable_variables": (
                    lambda x: isinstance(x, backend.Variable)
                    and not x.trainable,
                    non_trainable_variables,
                ),
                "metrics": (lambda x: isinstance(x, Metric), metrics),
                "layers": (
                    lambda x: isinstance(x, Layer)
                    and not isinstance(x, Metric),
                    layers,
                ),
                "seed_generators": (
                    lambda x: isinstance(x, backend.random.SeedGenerator),
                    seed_generators,
                ),
            },
            exclusions={"non_trainable_variables": ["trainable_variables"]},
        )
        if backend.backend() == "tensorflow":
            # Remove attribute tracking for lists (TF-specific attribute)
            _self_setattr_tracking = getattr(
                self, "_self_setattr_tracking", True
            )
            self._self_setattr_tracking = False

        self._trainable_variables = trainable_variables
        self._non_trainable_variables = non_trainable_variables
        self._layers = layers
        self._metrics = metrics
        self._seed_generators = seed_generators

        if backend.backend() == "tensorflow":
            # Reset attribute tracking (TF-specific)
            self._self_setattr_tracking = _self_setattr_tracking

    @property
    def input_spec(self):
        return self._input_spec

    @input_spec.setter
    def input_spec(self, value):
        self._input_spec = value

    @utils.default
    def build(self, input_shape):
        self._check_super_called()
        if utils.is_default(self.build) and might_have_unbuilt_state(self):
            warnings.warn(
                f"`build()` was called on layer '{self.name}', however "
                "the layer does not have a `build()` method implemented "
                "and it looks like it has unbuilt state. This will cause "
                "the layer to be marked as built, despite not being "
                "actually built, which may cause failures down the line. "
                "Make sure to implement a proper `build()` method."
            )
        self.built = True

    def _lock_state(self):
        """Prevent further state updates, called automatically in `build()`."""
        if not self._tracker.locked:
            self._tracker.lock(
                msg=(
                    "You cannot add new elements of state "
                    "(variables or sub-layers) "
                    "to a layer that is already built. All state "
                    "must be created in the `__init__()` method or "
                    "in the `build()` method."
                )
            )

    def get_build_config(self):
        """Returns a dictionary with the layer's input shape.

        This method returns a config dict that can be used by
        `build_from_config(config)` to create all states (e.g. Variables and
        Lookup tables) needed by the layer.

        By default, the config only contains the input shape that the layer
        was built with. If you're writing a custom layer that creates state in
        an unusual way, you should override this method to make sure this state
        is already created when Keras attempts to load its value upon model
        loading.

        Returns:
            A dict containing the input shape associated with the layer.
        """
        if self._build_shapes_dict is not None:
            if len(self._build_shapes_dict) == 1:
                return {
                    "input_shape": tuple(self._build_shapes_dict.values())[0],
                }
            else:
                return {"shapes_dict": self._build_shapes_dict}

    def build_from_config(self, config):
        """Builds the layer's states with the supplied config dict.

        By default, this method calls the `build(config["input_shape"])` method,
        which creates weights based on the layer's input shape in the supplied
        config. If your config contains other information needed to load the
        layer's state, you should override this method.

        Args:
            config: Dict containing the input shape associated with this layer.
        """
        if config:
            if "input_shape" in config:
6:- deferred build
69:    * in the optional `build()` method, which is invoked by the first
76:    `__init__()` method or `build()` method.
117:    * `build(self, input_shape)`: This method can be used to create weights that
119:        state. `__call__()` will automatically build the layer
120:        (if it has not been built yet) by calling `build()`.
122:        sure `build()` has been called. `call()` performs the logic of applying
141:    It shows how to implement `build()` and `call()`.
147:        def __init__(self, units=32):
152:        def build(self, input_shape):
167:        def call(self, inputs):
173:    # This will also call `build(input_shape)` and create the weights.
189:      def __init__(self, input_dim):
199:      def call(self, inputs):
213:    def __new__(cls, *args, **kwargs):
214:        # Wrap the user-provided build method in the build_decorator
218:        original_build_method = obj.build
220:        @wraps(original_build_method)
221:        def build_wrapper(*args, **kwargs):
223:                original_build_method(*args, **kwargs)
224:            # Record build config.
225:            signature = inspect.signature(original_build_method)
226:            obj._build_shapes_dict = signature.bind(*args, **kwargs).arguments
227:            # Set built, post build actions, and lock state.
229:            obj._post_build()
232:        obj.build = build_wrapper
235:    def __init__(
292:        # Dict of shapes that were used to call `build()`.
293:        self._build_shapes_dict = None
299:    def _initialize_tracker(self):
350:    def input_spec(self):
354:    def input_spec(self, value):
358:    def build(self, input_shape):
360:        if utils.is_default(self.build) and might_have_unbuilt_state(self):
362:                f"`build()` was called on layer '{self.name}', however "
363:                "the layer does not have a `build()` method implemented "
367:                "Make sure to implement a proper `build()` method."
371:    def _lock_state(self):
372:        """Prevent further state updates, called automatically in `build()`."""
380:                    "in the `build()` method."
384:    def get_build_config(self):
388:        `build_from_config(config)` to create all states (e.g. Variables and
400:        if self._build_shapes_dict is not None:
401:            if len(self._build_shapes_dict) == 1:
403:                    "input_shape": tuple(self._build_shapes_dict.values())[0],
406:                return {"shapes_dict": self._build_shapes_dict}
408:    def build_from_config(self, config):
411:        By default, this method calls the `build(config["input_shape"])` method,
421:                self.build(config["input_shape"])
423:                self.build(**config["shapes_dict"])
426:    def _obj_type(self):
429:    def add_variable(
455:    def add_weight(
527:    def trainable(self):
532:    def trainable(self, value):
552:    def variables(self):
579:    def trainable_variables(self):
589:    def non_trainable_variables(self):
600:    def weights(self):
621:    def trainable_weights(self):
631:    def non_trainable_weights(self):
643:    def metrics(self):
651:    def metrics_variables(self):
658:    def get_weights(self):
662:    def set_weights(self, weights):
681:    def dtype_policy(self):
685:    def dtype_policy(self, value):
692:    def dtype(self):
697:    def compute_dtype(self):
702:    def variable_dtype(self):
707:    def input_dtype(self):
712:    def supports_masking(self):
717:    def supports_masking(self, value):
721:    def compute_mask(self, inputs, previous_mask):
725:    def __call__(self, *args, **kwargs):
731:        def maybe_convert(x):
771:        # 4. Call build
773:            self._maybe_build(call_spec)
893:    def call(self, *args, **kwargs):
899:    def quantized_call(self, *args, **kwargs):
906:    def stateless_call(
963:                "You can build it by calling it on some data."
1013:    def compute_output_spec(self, *args, **kwargs):
1058:    def compute_output_shape(self, *args, **kwargs):
1061:            "`def compute_output_shape(self, input_shape)`."
1064:    def add_loss(self, loss):
1072:            def call(self, x):
1082:                    "`add_loss()` can only be called from inside `build()` or "
1094:    def _get_own_losses(self):
1105:    def _get_regularization_losses(self):
1118:    def losses(self):
1129:    def _clear_losses(self):
1141:    def quantize(self, mode):
1147:    def _check_quantize_args(self, mode, compute_dtype):
1174:    def save_own_variables(self, store):
1187:    def load_own_variables(self, store):
1206:                    "implements a `build()` method, but calling the "
1207:                    "parent's `build()` method did NOT create the state of "
1208:                    f"the child layer '{self.name}'. A `build()` method "
1212:                    "the `def build_from_config(self, config)` method "
1213:                    f"on layer '{self.name}', to specify how to rebuild "
1216:                    "method that generates the build config at saving time, "
1217:                    "`def get_build_config(self)`. "
1218:                    "The method `build_from_config()` is meant "
1231:    def _track_variable(self, variable):
1240:    def _untrack_variable(self, variable):
1248:    def add_metric(self):
1252:    def count_params(self):
1263:                "You can build it manually via: "
1264:                f"`layer.build(input_shape)`."
1268:    def _maybe_build(self, call_spec):
1275:        # If the layer has a build method, call it with our input shapes.
1276:        if not utils.is_default(self.build):
1278:                self.build,
1283:            self.build(**shapes_dict)
1284:            # Check input spec again (after build, since self.input_spec
1289:        # Otherwise, attempt to build the layer by calling it on symbolic input.
1297:                    # Will let the actual eager call do state-building
1302:                    "build it automatically. Possible causes:\n"
1308:                    "to implement the `def build(self, input_shape)` method on "
1310:                    "layer (e.g. by calling `layer.build()` on all its "
1314:        self.build(first_shape)
1316:    def _build_by_run_for_single_pos_arg(self, input_shape):
1327:    def _build_by_run_for_kwargs(self, shapes_dict):
1345:    def __repr__(self):
1351:    def __str__(self):
1354:    def __setattr__(self, name, value):
1363:    def _check_super_called(self):
1371:    def _assert_input_compatibility(self, arg_0):
1377:    def _get_call_context(self):
1389:    def _maybe_reset_call_context(self):
1394:    def _flatten_layers(self, include_self=True, recursive=True):
1411:    def _set_mask_metadata(self, inputs, outputs, previous_mask):
1440:    def get_config(self):
1453:    def _open_name_scope(self):
1459:def is_backend_tensor_or_symbolic(x, allow_none=False):
1466:    def __init__(self, signature, args, kwargs):
1525:def get_arguments_dict(fn, args, kwargs):
1535:def get_shapes_dict(call_spec):
1562:def update_shapes_dict_for_target_fn(
1568:    """Updates a `shapes_dict` for `build()` or `compute_output_shape()`.
1571:    passed to `call`, with the signatures of `build()` or
1576:    - If `build()` or `compute_output_shape()` accept only one argument,
1579:    - If `build()` or `compute_output_shape()` accept multiple arguments,
1639:    def __init__(self, entry_layer):
1644:def is_shape_tuple(s):
1650:def might_have_unbuilt_state(layer):

~~~

**Result 3**

~~~
exit code 0, 0.2s
import pickle

import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import backend
from keras.src import layers
from keras.src import testing
from keras.src.layers.core.input_layer import Input
from keras.src.models.functional import Functional
from keras.src.models.model import Model
from keras.src.models.model import model_from_json


def _get_model():
    input_a = Input(shape=(3,), batch_size=2, name="input_a")
    input_b = Input(shape=(3,), batch_size=2, name="input_b")
    x = input_a + input_b
    x = layers.Dense(5)(x)
    outputs = layers.Dense(4)(x)
    model = Model([input_a, input_b], outputs)
    return model


def _get_model_multi_outputs_list():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1, name="output_a")(x)
    output_b = layers.Dense(1, name="output_b", activation="sigmoid")(x)
    model = Model(x, [output_a, output_b])
    return model


def _get_model_multi_outputs_list_no_output_names():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1)(x)
    output_b = layers.Dense(1, activation="sigmoid")(x)
    model = Model(x, [output_a, output_b])
    return model


def _get_model_single_output():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1, name="output_a")(x)
    model = Model(x, output_a)
    return model


def _get_model_single_output_list():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1, name="output_a")(x)
    model = Model(x, [output_a])
    return model


def _get_model_single_output_dict():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1, name="output_a")(x)
    model = Model(x, {"output_a": output_a})
    return model


def _get_model_multi_outputs_dict():
    x = Input(shape=(3,), name="input_a")
    output_a = layers.Dense(1, name="output_a")(x)
    output_b = layers.Dense(1, name="output_b", activation="sigmoid")(x)
    model = Model(x, {"output_a": output_a, "output_b": output_b})
    return model


@pytest.mark.requires_trainable_backend
class ModelTest(testing.TestCase, parameterized.TestCase):
    def test_functional_rerouting(self):
        model = _get_model()
        self.assertIsInstance(model, Functional)

    def test_json_serialization(self):
        model = _get_model()
        json_string = model.to_json()
        new_model = model_from_json(json_string)
        self.assertEqual(json_string, new_model.to_json())

    def test_tuple_input_model_subclass(self):
        # https://github.com/keras-team/keras/issues/324

        class MultiInputModel(Model):
            def __init__(self, **kwargs):
                super().__init__(**kwargs)
                self.dense1 = layers.Dense(4)

            def call(self, inputs):
                a, b = inputs
                r = self.dense1(a)
                return layers.concatenate([r, b])

        model = MultiInputModel()
        x1 = np.random.rand(3, 3)
        x2 = np.random.rand(3, 2)
        out = model((x1, x2))
        self.assertEqual(out.shape, (3, 6))

    def test_reviving_functional_from_config_custom_layer(self):
        class CustomDense(layers.Layer):
            def __init__(self, units, **kwargs):
                super().__init__(**kwargs)
                self.dense = layers.Dense(units)

            def call(self, x):
                return self.dense(x)

        inputs = layers.Input((4,))
        outputs = CustomDense(10)(inputs)
        model = Model(inputs, outputs)
        config = model.get_config()

        new_model = Model.from_config(
            config, custom_objects={"CustomDense": CustomDense}
        )
        self.assertIsInstance(new_model, Functional)

    @parameterized.named_parameters(
        ("single_output_1", _get_model_single_output),
        ("single_output_2", _get_model_single_output),
        ("single_output_3", _get_model_single_output),
        ("single_output_4", _get_model_single_output),
        ("single_list_output_1", _get_model_single_output_list),
        ("single_list_output_2", _get_model_single_output_list),
        ("single_list_output_3", _get_model_single_output_list),
        ("single_list_output_4", _get_model_single_output_list),
    )
    def test_functional_pickling(self, model_fn):
        model = model_fn()
        self.assertIsInstance(model, Functional)
        model.compile()
        x = np.random.rand(8, 3)

        reloaded_pickle = pickle.loads(pickle.dumps(model))

        pred_reloaded = reloaded_pickle.predict(x)
        pred = model.predict(x)

        self.assertAllClose(np.array(pred_reloaded), np.array(pred))

    @parameterized.named_parameters(
        ("single_output_1", _get_model_single_output, None),
        ("single_output_2", _get_model_single_output, "list"),
        ("single_output_3", _get_model_single_output, "dict"),
        ("single_output_4", _get_model_single_output, "dict_list"),
        ("single_list_output_1", _get_model_single_output_list, None),
        ("single_list_output_2", _get_model_single_output_list, "list"),
        ("single_list_output_3", _get_model_single_output_list, "dict"),
        ("single_list_output_4", _get_model_single_output_list, "dict_list"),
        ("single_dict_output_1", _get_model_single_output_dict, None),
        ("single_dict_output_2", _get_model_single_output_dict, "list"),
        ("single_dict_output_3", _get_model_single_output_dict, "dict"),
        ("single_dict_output_4", _get_model_single_output_dict, "dict_list"),
    )
    def test_functional_single_output(self, model_fn, loss_type):
        model = model_fn()
        self.assertIsInstance(model, Functional)
        loss = "mean_squared_error"
        if loss_type == "list":
            loss = [loss]
        elif loss_type == "dict":
            loss = {"output_a": loss}
        elif loss_type == "dict_list":
            loss = {"output_a": [loss]}
        model.compile(
            optimizer="sgd",
            loss=loss,
73:    def test_functional_rerou
...[10353 characters omitted]...
ayer.weights:
                fields.append(
                    bold_text("Y", color=34)
                    if layer.trainable
                    else bold_text("N", color=9)
                )
            else:
                fields.append(bold_text("-"))
        return fields

    def print_layer(layer, nested_level=0):
        if nested_level:
            prefix = "   " * nested_level + "└" + " "
        else:
            prefix = ""

        fields = get_layer_fields(layer, prefix=prefix)

        rows = [fields]
        if expand_nested and hasattr(layer, "layers") and layer.layers:
            nested_layers = layer.layers
            nested_level += 1
            for i in range(len(nested_layers)):
                rows.extend(
                    print_layer(nested_layers[i], nested_level=nested_level)
                )
        return rows

    # Render all layers to the rich table.
    layer_range = get_layer_index_bound_by_layer_name(layers, layer_range)
    for layer in layers[layer_range[0] : layer_range[1]]:
        for row in print_layer(layer):
            table.add_row(*row)

    # After the table, append information about parameter count and size.
    if hasattr(model, "_collected_trainable_weights"):
        trainable_count = count_params(model._collected_trainable_weights)
        trainable_memory_size = weight_memory_size(
            model._collected_trainable_weights
        )
    else:
        trainable_count = count_params(model.trainable_weights)
        trainable_memory_size = weight_memory_size(model.trainable_weights)

    non_trainable_count = count_params(model.non_trainable_weights)
    non_trainable_memory_size = weight_memory_size(model.non_trainable_weights)

    if model.compiled and model.optimizer and model.optimizer.built:
        optimizer_weight_count = count_params(model.optimizer.variables)
        optimizer_memory_size = weight_memory_size(model.optimizer.variables)
        optimizer_built = True
    else:
        optimizer_weight_count = 0
        optimizer_memory_size = 0
        optimizer_built = False

    total_count = trainable_count + non_trainable_count + optimizer_weight_count
    total_memory_size = (
        trainable_memory_size
        + non_trainable_memory_size
        + optimizer_memory_size
    )

    # Create a rich console for printing. Capture for non-interactive logging.
    if print_fn:
        console = rich.console.Console(
            highlight=False, force_terminal=False, color_system=None
        )
        console.begin_capture()
    else:
        console = rich.console.Console(highlight=False)

    # Print the to the console.
    console.print(bold_text(f'Model: "{rich.markup.escape(model.name)}"'))
    console.print(table)
    console.print(
        bold_text(" Total params: ")
        + highlight_number(f"{total_count:,}")
        + f" ({readable_memory_size(total_memory_size)})"
    )
    console.print(
        bold_text(" Trainable params: ")
        + highlight_number(f"{trainable_count:,}")
        + f" ({readable_memory_size(trainable_memory_size)})"
    )
    console.print(
        bold_text(" Non-trainable params: ")
        + highlight_number(f"{non_trainable_count:,}")
        + f" ({readable_memory_size(non_trainable_memory_size)})"
    )
    if optimizer_built:
        console.print(
            bold_text(" Optimizer params: ")
            + highlight_number(f"{optimizer_weight_count:,}")
            + f" ({readable_memory_size(optimizer_memory_size)})"
        )

    # Output captured summary for non-interactive logging.
    if print_fn:
        if print_fn is io_utils.print_msg:
            print_fn(console.end_capture(), line_break=False)
        else:
            print_fn(console.end_capture())


def get_layer_index_bound_by_layer_name(layers, layer_range=None):
    """Get the layer indexes from the model based on layer names.

    The layer indexes can be used to slice the model into sub models for
    display.

    Args:
        model: `Model` instance.
        layer_names: a list or tuple of 2 strings, the starting layer name and
            ending layer name (both inclusive) for the result. All layers will
            be included when `None` is provided.

    Returns:
        The index value of layer based on its unique name (layer_names).
        Output will be [first_layer_index, last_layer_index + 1].
    """
    if layer_range is not None:
        if len(layer_range) != 2:
            raise ValueError(
                "layer_range must be a list or tuple of length 2. Received: "
                f"layer_range = {layer_range} of length {len(layer_range)}"
            )
        if not isinstance(layer_range[0], str) or not isinstance(
            layer_range[1], str
        ):
            raise ValueError(
                "layer_range should contain string type only. "
                f"Received: {layer_range}"
            )
    else:
        return [0, len(layers)]

    lower_index = [
        idx
        for idx, layer in enumerate(layers)
        if re.match(layer_range[0], layer.name)
    ]
    upper_index = [
        idx
        for idx, layer in enumerate(layers)
        if re.match(layer_range[1], layer.name)
    ]

    if not lower_index or not upper_index:
        raise ValueError(
            "Passed layer_names do not match the layer names in the model. "
            f"Received: {layer_range}"
        )

    if min(lower_index) > max(upper_index):
        return [min(upper_index), max(lower_index) + 1]
    return [min(lower_index), max(upper_index) + 1]
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import layers
from keras.src import models
from keras.src import testing
from keras.src.utils import summary_utils


class SummaryUtilsTest(testing.TestCase, parameterized.TestCase):
    @parameterized.parameters([("adam",), (None,)])
    @pytest.mark.requires_trainable_backend
    def test_print_model_summary(self, optimizer):
        inputs = layers.Input((2,))
        outputs = layers.Dense(3)(inputs)
        model = models.Model(inputs, outputs)
        model.compile(optimizer=optimizer, loss="mse", metrics=["mse"])
        if optimizer:
            # Trigger the optimizer weights creation
            model.fit(x=np.zeros([4, 2]), y=np.zeros([4, 3]))

        summary_content = []

        def print_to_variable(text, line_break=False):
            summary_content.append(text)

        try:
            summary_utils.print_summary(model, print_fn=print_to_variable)
            summary_content = "\n".join(summary_content)
            if optimizer:
                self.assertIn("Total params: 29", summary_content)
                self.assertIn("Trainable params: 9", summary_content)
                self.assertIn("Non-trainable params: 0", summary_content)
                self.assertIn("Optimizer params: 20", summary_content)
            else:
                self.assertIn("Total params: 9", summary_content)
                self.assertIn("Trainable params: 9", summary_content)
                self.assertIn("Non-trainable params: 0", summary_content)
                self.assertNotIn("Optimizer params", summary_content)
        except ImportError:
            pass
keras/src/models/cloning.py:179:        if utils.is_default(model.get_config) or (
keras/src/models/model.py:398:            if utils.is_default(self.build):
keras/src/models/model.py:399:                status = self._build_by_run_for_single_pos_arg(
keras/src/models/model.py:408:            self._build_shapes_dict = config
keras/src/models/model.py:412:            if utils.is_default(self.build):
keras/src/models/model.py:413:                status = self._build_by_run_for_kwargs(config["shapes_dict"])
keras/src/models/model.py:420:            self._build_shapes_dict = config["shapes_dict"]
keras/src/utils/__init__.py:18:from keras.src.utils.python_utils import is_default
keras/src/utils/python_utils.py:10:    method._is_default = True
keras/src/utils/python_utils.py:14:def is_default(method):
keras/src/utils/python_utils.py:16:    return getattr(method, "_is_default", False)
keras/src/ops/operation.py:159:        if not python_utils.is_default(self.get_config):
keras/src/layers/layer.py:221:        def build_wrapper(*args, **kwargs):
keras/src/layers/layer.py:226:            obj._build_shapes_dict = signature.bind(*args, **kwargs).arguments
keras/src/layers/layer.py:232:        obj.build = build_wrapper
keras/src/layers/layer.py:287:        self._supports_masking = not utils.is_default(self.compute_mask)
keras/src/layers/layer.py:293:        self._build_shapes_dict = None
keras/src/layers/layer.py:360:        if utils.is_default(self.build) and might_have_unbuilt_state(self):
keras/src/layers/layer.py:400:        if self._build_shapes_dict is not None:
keras/src/layers/layer.py:401:            if len(self._build_shapes_dict) == 1:
keras/src/layers/layer.py:403:                    "input_shape": tuple(self._build_shapes_dict.values())[0],
keras/src/layers/layer.py:406:                return {"shapes_dict": self._build_shapes_dict}
keras/src/layers/layer.py:1014:        if utils.is_default(self.compute_output_shape):
keras/src/layers/layer.py:1276:        if not utils.is_default(self.build):
keras/src/layers/layer.py:1290:        if might_have_unbuilt_state(self):
keras/src/layers/layer.py:1316:    def _build_by_run_for_single_pos_arg(self, input_shape):
keras/src/layers/layer.py:1327:    def _build_by_run_for_kwargs(self, shapes_dict):
keras/src/layers/layer.py:1587:    if utils.is_default(target_fn):
keras/src/layers/layer.py:1650:def might_have_unbuilt_state(layer):
keras/src/export/export_lib.py:635:    shapes_dict = getattr(model, "_build_shapes_dict", None)
keras/src/legacy/saving/serialization.py:565:def is_default(method):
keras/src/legacy/saving/serialization.py:567:    return getattr(method, "_is_default", False)
keras/src/backend/tensorflow/layer.py:104:            shapes_dict = self._build_shapes_dict

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1010,1065p keras/src/layers/layer.py; sed -n 1265,1395p keras/src/layers/layer.py; sed -n 1450,1660p keras/src/layers/layer.py; cat keras/src/utils/python_utils.py | head -20
~~~

**Result 4**

~~~
exit code 0, 0.2s
            return outputs, non_trainable_variables, losses
        return outputs, non_trainable_variables

    def compute_output_spec(self, *args, **kwargs):
        if utils.is_default(self.compute_output_shape):
            return super().compute_output_spec(*args, **kwargs)
        else:
            # Use compute_output_shape() to return the right output spec
            call_spec = CallSpec(self._call_signature, args, kwargs)
            shapes_dict = get_shapes_dict(call_spec)
            shapes_dict = update_shapes_dict_for_target_fn(
                self.compute_output_shape,
                shapes_dict=shapes_dict,
                call_spec=call_spec,
                class_name=self.__class__.__name__,
            )
            output_shape = self.compute_output_shape(**shapes_dict)

            if (
                isinstance(output_shape, list)
                and output_shape
                and isinstance(output_shape[0], (int, type(None)))
            ):
                output_shape = tuple(output_shape)
            if not isinstance(output_shape, (list, tuple, dict)):
                try:
                    output_shape = tuple(output_shape)
                except:
                    raise ValueError(
                        "Method `compute_output_shape()` of layer "
                        f"{self.__class__.__name__} is returning "
                        "a type that cannot be interpreted as a shape. "
                        "It should return a shape tuple. "
                        f"Received: {output_shape}"
                    )
            if (
                isinstance(output_shape, tuple)
                and output_shape
                and isinstance(output_shape[0], (int, type(None)))
            ):
                return KerasTensor(output_shape, dtype=self.compute_dtype)
            # Case: nested. Could be a tuple/list of shapes, or a dict of
            # shapes. Could be deeply nested.
            return tree.map_shape_structure(
                lambda s: KerasTensor(s, dtype=self.compute_dtype), output_shape
            )

    @utils.default
    def compute_output_shape(self, *args, **kwargs):
        raise NotImplementedError(
            f"Layer {self.__class__.__name__} should implement "
            "`def compute_output_shape(self, input_shape)`."
        )

    def add_loss(self, loss):
        """Can be called inside of the `call()` method to add a scalar loss.
            )
        return summary_utils.count_params(self.weights)

    def _maybe_build(self, call_spec):
        if self.built:
            return

        shapes_dict = get_shapes_dict(call_spec)
        first_shape = next(iter(shapes_dict.values()), None)

        # If the layer has a build method, call it with our input shapes.
        if not utils.is_default(self.build):
            shapes_dict = update_shapes_dict_for_target_fn(
                self.build,
                shapes_dict=shapes_dict,
                call_spec=call_spec,
                class_name=self.__class__.__name__,
            )
            self.build(**shapes_dict)
            # Check input spec again (after build, since self.input_spec
            # may have been updated
            self._assert_input_compatibility(call_spec.first_arg)
            return

        # Otherwise, attempt to build the layer by calling it on symbolic input.
        if might_have_unbuilt_state(self):
            try:
                backend.compute_output_spec(
                    self.call, **call_spec.arguments_dict
                )
            except Exception as e:
                if call_spec.eager:
                    # Will let the actual eager call do state-building
                    return
                warnings.warn(
                    f"Layer '{self.name}' looks like it has unbuilt state, but "
                    "Keras is not able to trace the layer `call()` in order to "
                    "build it automatically. Possible causes:\n"
                    "1. The `call()` method of your layer may be crashing. Try "
                    "to `__call__()` the layer eagerly on some test input "
                    "first to see if it works. "
                    "E.g. `x = np.random.random((3, 4)); y = layer(x)`\n"
                    "2. If the `call()` method is correct, then you may need "
                    "to implement the `def build(self, input_shape)` method on "
                    "your layer. It should create all variables used by the "
                    "layer (e.g. by calling `layer.build()` on all its "
                    "children layers).\n"
                    f"Exception encountered: ''{e}''"
                )
        self.build(first_shape)

    def _build_by_run_for_single_pos_arg(self, input_shape):
        # Case: all inputs are in the first arg (possibly nested).
        input_tensors = tree.map_shape_structure(
            lambda s: backend.KerasTensor(s), input_shape
        )
        try:
            backend.compute_output_spec(self.call, input_tensors)
            return True
        except:
            return False

    def _build_by_run_for_kwargs(self, shapes_dict):
        # Case: inputs were recorded as multiple keyword arguments.
        if all(is_shape_tuple(s) for s in shapes_dict.values()):
            # Case: all input keyword arguments were plain tensors.
            input_tensors = {
                # We strip the `_shape` suffix to recover kwarg names.
                utils.removesuffix(k, "_shape"): backend.KerasTensor(shape)
                for k, shape in shapes_dict.items()
            }
            try:
                backend.compute_output_spec(self.call, **input_tensors)
                return True
            except:
                return False
        else:
            # Not supported: nested input keyword arguments.
            return False

    def __repr__(self):
        return (
            f"<{self.__class__.__name__} "
            f"name={self.name}, built={self.built}>"
        )

    def __str__(self):
        return self.__repr__()

    def __setattr__(self, name, value):
        # Track Variables, Layers, Metrics, SeedGenerators.
        name, value = self._setattr_hook(name, value)
        if name != "_tracker":
            if not hasattr(self, "_tracker"):
                self._initialize_tracker()
            value = self._tracker.track(value)
        return super().__setattr__(name, value)

    def _check_super_called(self):
        if getattr(self, "_lock", True):
            raise RuntimeError(
                f"In layer '{self.__class__.__name__}', you forgot to call "
                "`super().__init__()` as the first statement "
                "in the `__init__()` method. Go add it!"
            )

    def _assert_input_compatibility(self, arg_0):
        if self.input_spec:
            input_spec.assert_input_compatibility(
                self.input_spec, arg_0, layer_name=self.name
            )

    def _get_call_context(self):
        """Returns currently active `CallContext`."""
        layer_call_ctx = global_state.get_global_attribute("current_call_ctx")
        if layer_call_ctx is None:
            # Enter new call context.
            layer_call_ctx = CallContext(entry_layer=self)
            global_state.set_global_attribute(
                "current_call_ctx", layer_call_ctx
            )
            self._clear_losses()
        return layer_call_ctx

    def _maybe_reset_call_context(self):
        layer_call_ctx = global_state.get_global_attribute("current_call_ctx")
        if layer_call_ctx is None or layer_call_ctx.entry_layer == self:
            global_state.set_global_attribute("current_call_ctx", None)

    def _flatten_layers(self, include_self=True, recursive=True):
        layers = []
            )
        return {**base_config, **config}

    def _open_name_scope(self):
        if self._parent_path is None:
            self._parent_path = current_path()
        return backend.name_scope(self.name, caller=self)


def is_backend_tensor_or_symbolic(x, allow_none=False):
    if allow_none and x is None:
        return True
    return backend.is_tensor(x) or isinstance(x, backend.KerasTensor)


class CallSpec:
    def __init__(self, signature, args, kwargs):
        # `training` and `mask` are special kwargs that are always available in
        # a layer, if user specifies them in their call without adding to spec,
        # we remove them to be able to bind variables. User is not using
        # `training` anyway so we can ignore.
        # TODO: If necessary use workaround for `mask`
        if "training" in kwargs and "training" not in signature.parameters:
            kwargs.pop("training")
            bound_args = signature.bind(*args, **kwargs)
        else:
            bound_args = signature.bind(*args, **kwargs)
        self.user_arguments_dict = {
            k: v for k, v in bound_args.arguments.items()
        }
        bound_args.apply_defaults()
        arg_dict = {}
        arg_names = []
        tensor_arg_dict = {}
        tensor_args = []
        tensor_arg_names = []
        nested_tensor_arg_names = []
        for name, value in bound_args.arguments.items():
            arg_dict[name] = value
            arg_names.append(name)
            if is_backend_tensor_or_symbolic(value):
                tensor_args.append(value)
                tensor_arg_names.append(name)
                tensor_arg_dict[name] = value
            elif tree.is_nested(value) and len(value) > 0:
                flat_values = tree.flatten(value)
                if all(
                    is_backend_tensor_or_symbolic(x, allow_none=True)
                    for x in flat_values
                ):
                    tensor_args.append(value)
                    tensor_arg_names.append(name)
                    tensor_arg_dict[name] = value
                    nested_tensor_arg_names.append(name)
                elif any(is_backend_tensor_or_symbolic(x) for x in flat_values):
                    raise ValueError(
                        "In a nested call() argument, "
                        "you cannot mix tensors and non-tensors. "
                        "Received invalid mixed argument: "
                        f"{name}={value}"
                    )
        self.arguments_dict = arg_dict
        self.argument_names = arg_names
        self.tensor_arguments_dict = tensor_arg_dict
        self.tensor_arguments_names = tensor_arg_names
        self.nested_tensor_argument_names = nested_tensor_arg_names
        self.first_arg = arg_dict[arg_names[0]]
        if all(
            backend.is_tensor(x) for x in self.tensor_arguments_dict.values()
        ):
            self.eager = True
        else:
            self.eager = False


def get_arguments_dict(fn, args, kwargs):
    """Return a dict mapping argument names to their values."""
    sig = inspect.signature(fn)
    bound_args = sig.bind(*args, **kwargs)
    arg_dict = {}
    for name, value in bound_args.arguments.items():
        arg_dict[name] = value
    return arg_dict


def get_shapes_dict(call_spec):
    """Convert the call() arguments dict into a dict of input shape arguments.

    Example:

    ```
    >>> get_shapes_dict(call_spec)
    {"input_a_shape": (2, 3)}
    ```
    """
    shapes_dict = {}
    for k, v in call_spec.tensor_arguments_dict.items():
        if k == "mask" or k.endswith("_mask"):
            # Do not include mask tensors in shapes dict
            continue
        if k == "kwargs" or k == "args":
            # Do not include catch-alls in shapes dict
            continue
        if k in call_spec.nested_tensor_argument_names:
            shapes_dict[f"{k}_shape"] = tree.map_structure(
                lambda x: backend.standardize_shape(x.shape), v
            )
        else:
            shapes_dict[f"{k}_shape"] = backend.standardize_shape(v.shape)
    return shapes_dict


def update_shapes_dict_for_target_fn(
    target_fn,
    shapes_dict,
    call_spec,
    class_name,
):
    """Updates a `shapes_dict` for `build()` or `compute_output_shape()`.

    This function will align a dictionary of the shapes of all tensor
    passed to `call`, with the signatures of `build()` or
    `compute_output_shape()`.

    The alignment is a follows:

    - If `build()` or `compute_output_shape()` accept only one argument,
        forward the shape of the first positional argument from call without
        checking any argument names.
    - If `build()` or `compute_output_shape()` accept multiple arguments,
        enforce that all argument names match a call argument name, e.g.
        `foo_shape` would match call argument `foo`.

    Returns:
        An updated `shapes_dict` that can be used to invoke
        `target_fn(**shapes_dict)`.
    """
    if utils.is_default(target_fn):
        return None
    sig = inspect.signature(target_fn)
    expected_names = []
    for name, param in sig.parameters.items():
        if param.kind in (
            param.POSITIONAL_OR_KEYWORD,
            param.POSITIONAL_ONLY,
            param.KEYWORD_ONLY,
        ):
            expected_names.append(name)

    # Single arg: don't check names, pass first shape.
    if len(expected_names) == 1:
        key = expected_names[0]
        values = tuple(shapes_dict.values())
        if values:
            input_shape = values[0]
        else:
            input_shape = None
        return {key: input_shape}

    # Multiple args: check that all names line up.
    kwargs = {}
    for name in expected_names:
        method_name = target_fn.__name__
        error_preamble = (
            f"For a `{method_name}()` method with more than one argument, all "
            "arguments should have a `_shape` suffix and match an argument "
            f"from `call()`. E.g. `{method_name}(self, foo_shape, bar_shape)` "
        )
        if not name.endswith("_shape"):
            raise ValueError(
                f"{error_preamble} For layer '{class_name}', "
                f"Received `{method_name}()` argument "
                f"`{name}`, which does not end in `_shape`."
            )
        expected_call_arg = utils.removesuffix(name, "_shape")
        if expected_call_arg not in call_spec.arguments_dict:
            raise ValueError(
                f"{error_preamble} For layer '{class_name}', "
                f"received `{method_name}()` argument "
                f"`{name}`, but `call()` does not have argument "
                f"`{expected_call_arg}`."
            )
        if name in shapes_dict:
            kwargs[name] = shapes_dict[name]

    return kwargs


class CallContext:
    def __init__(self, entry_layer):
        self.entry_layer = entry_layer
        self.training = None


def is_shape_tuple(s):
    return isinstance(s, (list, tuple)) and all(
        d is None or isinstance(d, int) for d in s
    )


def might_have_unbuilt_state(layer):
    return any(not lr.built for lr in layer._layers)
import binascii
import codecs
import marshal
import os
import types as python_types


def default(method):
    """Decorates a method to detect overrides in subclasses."""
    method._is_default = True
    return method


def is_default(method):
    """Check if a method is decorated with the `default` wrapper."""
    return getattr(method, "_is_default", False)


def func_dump(func):
    """Serializes a user-defined function.

~~~

#### 5. bash

~~~
cd /testbed; sed -n 390,600p keras/src/models/model.py; sed -n 1,200p keras/src/utils/summary_utils.py
~~~

**Result 5**

~~~
exit code 0, 0.1s
            self.test_function = None
            self.predict_function = None

    def build_from_config(self, config):
        if not config:
            return
        if "input_shape" in config:
            # Case: all inputs are in the first arg (possibly nested).
            if utils.is_default(self.build):
                status = self._build_by_run_for_single_pos_arg(
                    config["input_shape"]
                )
            else:
                try:
                    self.build(config["input_shape"])
                    status = True
                except:
                    status = False
            self._build_shapes_dict = config

        elif "shapes_dict" in config:
            # Case: inputs were recorded as multiple keyword arguments.
            if utils.is_default(self.build):
                status = self._build_by_run_for_kwargs(config["shapes_dict"])
            else:
                try:
                    self.build(**config["shapes_dict"])
                    status = True
                except:
                    status = False
            self._build_shapes_dict = config["shapes_dict"]

        if not status:
            warnings.warn(
                f"Model '{self.name}' had a build config, but the model "
                "cannot be built automatically in "
                "`build_from_config(config)`. "
                "You should implement "
                "`def build_from_config(self, config)`, "
                "and you might also want to implement the method "
                " that generates the config at saving time, "
                "`def get_build_config(self)`. "
                "The method `build_from_config()` is meant to "
                "create the state of the model (i.e. its variables) "
                "upon deserialization.",
                stacklevel=2,
            )

    def to_json(self, **kwargs):
        """Returns a JSON string containing the network configuration.

        To load a network from a JSON save file, use
        `keras.models.model_from_json(json_string, custom_objects={...})`.

        Args:
            **kwargs: Additional keyword arguments to be passed to
                `json.dumps()`.

        Returns:
            A JSON string.
        """
        from keras.src.saving import serialization_lib

        model_config = serialization_lib.serialize_keras_object(self)
        return json.dumps(model_config, **kwargs)

    def export(self, filepath, format="tf_saved_model"):
        """Create a TF SavedModel artifact for inference.

        **Note:** This can currently only be used with
        the TensorFlow or JAX backends.

        This method lets you export a model to a lightweight SavedModel artifact
        that contains the model's forward pass only (its `call()` method)
        and can be served via e.g. TF-Serving. The forward pass is registered
        under the name `serve()` (see example below).

        The original code of the model (including any custom layers you may
        have used) is *no longer* necessary to reload the artifact -- it is
        entirely standalone.

        Args:
            filepath: `str` or `pathlib.Path` object. Path where to save
                the artifact.

        Example:

        ```python
        # Create the artifact
        model.export("path/to/location")

        # Later, in a different process/environment...
        reloaded_artifact = tf.saved_model.load("path/to/location")
        predictions = reloaded_artifact.serve(input_data)
        ```

        If you would like to customize your serving endpoints, you can
        use the lower-level `keras.export.ExportArchive` class. The
        `export()` method relies on `ExportArchive` internally.
        """
        from keras.src.export import export_lib

        export_lib.export_model(self, filepath)

    @classmethod
    def from_config(cls, config, custom_objects=None):
        from keras.src.models.functional import Functional

        functional_config_keys = [
            "name",
            "layers",
            "input_layers",
            "output_layers",
        ]
        is_functional_config = all(
            key in config for key in functional_config_keys
        )
        argspec = inspect.getfullargspec(cls.__init__)
        functional_init_args = inspect.getfullargspec(Functional.__init__).args[
            1:
        ]
        revivable_as_functional = (
            cls in {Functional, Model}
            or argspec.args[1:] == functional_init_args
            or (argspec.varargs == "args" and argspec.varkw == "kwargs")
        )
        if is_functional_config and revivable_as_functional:
            # Revive Functional model
            # (but not Functional subclasses with a custom __init__)
            from keras.src.models.functional import functional_from_config

            return functional_from_config(
                cls, config, custom_objects=custom_objects
            )

        # Either the model has a custom __init__, or the config
        # does not contain all the information necessary to
        # revive a Functional model. This happens when the user creates
        # subclassed models where `get_config()` is returning
        # insufficient information to be considered a Functional model.
        # In this case, we fall back to provide all config into the
        # constructor of the class.
        try:
            return cls(**config)
        except TypeError as e:
            raise TypeError(
                "Unable to revive model from config. When overriding "
                "the `get_config()` method, make sure that the "
                "returned config contains all items used as arguments "
                f"in the  constructor to {cls}, "
                "which is the default behavior. "
                "You can override this default behavior by defining a "
                "`from_config(cls, config)` class method to specify "
                "how to create an "
                f"instance of {cls.__name__} from its config.\n\n"
                f"Received config={config}\n\n"
                f"Error encountered during deserialization: {e}"
            )

    def _get_variable_map(self):
        store = {}
        map_saveable_variables(self, store=store, visited_saveables=set())
        return store


@keras_export("keras.models.model_from_json")
def model_from_json(json_string, custom_objects=None):
    """Parses a JSON model configuration string and returns a model instance.

    Example:

    >>> model = keras.Sequential([
    ...     keras.layers.Dense(5, input_shape=(3,)),
    ...     keras.layers.Softmax()])
    >>> config = model.to_json()
    >>> loaded_model = keras.models.model_from_json(config)

    Args:
        json_string: JSON string encoding a model configuration.
        custom_objects: Optional dictionary mapping names
            (strings) to custom classes or functions to be
            considered during deserialization.

    Returns:
        A Keras model instance (uncompiled).
    """
    from keras.src.saving import serialization_lib

    model_config = json.loads(json_string)
    return serialization_lib.deserialize_keras_object(
        model_config, custom_objects=custom_objects
    )


def functional_init_arguments(args, kwargs):
    return (
        (len(args) == 2)
        or (len(args) == 1 and "outputs" in kwargs)
        or ("inputs" in kwargs and "outputs" in kwargs)
    )


def inject_functional_model_class(cls):
    """Inject `Functional` into the hierarchy of this class if needed."""
    from keras.src.models import functional

    if cls == Model:
        return functional.Functional
    # In case there is any multiple inheritance, we stop injecting the
    # class if keras model is not in its class hierarchy.
    if cls == object:
import math
import re
import shutil

import rich
import rich.console
import rich.markup

# See https://github.com/keras-team/keras/issues/448
# for below imports
import rich.table

from keras.src import backend
from keras.src import tree
from keras.src.utils import dtype_utils
from keras.src.utils import io_utils


def count_params(weights):
    shapes = [v.shape for v in weights]
    return int(sum(math.prod(p) for p in shapes))


def weight_memory_size(weights):
    """Compute the memory footprint for weights based on their dtypes.

    Args:
        weights: An iterable contains the weights to compute weight size.

    Returns:
        The total memory size (in Bytes) of the weights.
    """
    unique_weights = {id(w): w for w in weights}.values()
    total_memory_size = 0
    for w in unique_weights:
        weight_shape = math.prod(w.shape)
        dtype = backend.standardize_dtype(w.dtype)
        per_param_size = dtype_utils.dtype_size(dtype)
        total_memory_size += weight_shape * per_param_size
    return total_memory_size / 8


def readable_memory_size(weight_memory_size):
    """Convert the weight memory size (Bytes) to a readable string."""
    units = ["B", "KB", "MB", "GB", "TB", "PB"]
    scale = 1024
    for unit in units:
        if weight_memory_size / scale < 1:
            return "{:.2f} {}".format(weight_memory_size, unit)
        else:
            weight_memory_size /= scale
    return "{:.2f} {}".format(weight_memory_size, units[-1])


def highlight_number(x):
    """Themes numbers in a summary using rich markup.

    We use a separate color for `None`s, e.g. in a layer shape.
    """
    if x is None:
        return f"[color(45)]{x}[/]"
    else:
        return f"[color(34)]{x}[/]"


def highlight_symbol(x):
    """Themes keras symbols in a summary using rich markup."""
    return f"[color(33)]{x}[/]"


def bold_text(x, color=None):
    """Bolds text using rich markup."""
    if color:
        return f"[bold][color({color})]{x}[/][/]"
    return f"[bold]{x}[/]"


def format_layer_shape(layer):
    if not layer._inbound_nodes:
        return "?"

    def format_shape(shape):
        highlighted = [highlight_number(x) for x in shape]
        return "(" + ", ".join(highlighted) + ")"

    for i in range(len(layer._inbound_nodes)):
        outputs = layer._inbound_nodes[i].output_tensors
        output_shapes = tree.map_structure(
            lambda x: format_shape(x.shape), outputs
        )
    if len(output_shapes) == 1:
        return output_shapes[0]
    out = str(output_shapes)
    out = out.replace("'", "")
    return out


def print_summary(
    model,
    line_length=None,
    positions=None,
    print_fn=None,
    expand_nested=False,
    show_trainable=False,
    layer_range=None,
):
    """Prints a summary of a model.

    Args:
        model: Keras model instance.
        line_length: Total length of printed lines
            (e.g. set this to adapt the display to different
            terminal window sizes).
        positions: Relative or absolute positions of log elements in each line.
            If not provided, defaults to `[0.3, 0.6, 0.70, 1.]`.
        print_fn: Print function to use.
            It will be called on each line of the summary.
            You can set it to a custom function
            in order to capture the string summary.
            It defaults to `print` (prints to stdout).
        expand_nested: Whether to expand the nested models.
            If not provided, defaults to `False`.
        show_trainable: Whether to show if a layer is trainable.
            If not provided, defaults to `False`.
        layer_range: List or tuple containing two strings,
            the starting layer name and ending layer name (both inclusive),
            indicating the range of layers to be printed in the summary. The
            strings could also be regexes instead of an exact name. In this
             case, the starting layer will be the first layer that matches
            `layer_range[0]` and the ending layer will be the last element that
            matches `layer_range[1]`. By default (`None`) all
            layers in the model are included in the summary.
    """
    from keras.src.models import Functional
    from keras.src.models import Sequential

    if not print_fn and not io_utils.is_interactive_logging_enabled():
        print_fn = io_utils.print_msg

    if isinstance(model, Sequential):
        sequential_like = True
        layers = model.layers
    elif not isinstance(model, Functional):
        # We treat subclassed models as a simple sequence of layers, for logging
        # purposes.
        sequential_like = True
        layers = model.layers
    else:
        layers = model._operations
        sequential_like = True
        nodes_by_depth = model._nodes_by_depth.values()
        nodes = []
        for v in nodes_by_depth:
            if (len(v) > 1) or (
                len(v) == 1 and len(tree.flatten(v[0].input_tensors)) > 1
            ):
                # if the model has multiple nodes
                # or if the nodes have multiple inbound_layers
                # the model is no longer sequential
                sequential_like = False
                break
            nodes += v
        if sequential_like:
            # search for shared layers
            for layer in model.layers:
                flag = False
                for node in layer._inbound_nodes:
                    if node in nodes:
                        if flag:
                            sequential_like = False
                            break
                        else:
                            flag = True
                if not sequential_like:
                    break

    if sequential_like:
        default_line_length = 88
        positions = positions or [0.45, 0.80, 1.0]
        # header names for the different log elements
        header = ["Layer (type)", "Output Shape", "Param #"]
        alignment = ["left", "left", "right"]
    else:
        default_line_length = 108
        positions = positions or [0.3, 0.56, 0.74, 1.0]
        # header names for the different log elements
        header = ["Layer (type)", "Output Shape", "Param #", "Connected to"]
        alignment = ["left", "left", "right", "left"]
        relevant_nodes = []
        for v in model._nodes_by_depth.values():
            relevant_nodes += v

    if show_trainable:
        default_line_length += 12
        positions = [p * 0.90 for p in positions] + [1.0]
        header.append("Trainable")
        alignment.append("center")

    # Compute columns widths
    default_line_length = min(

~~~

#### 6. bash

~~~
cd /testbed; grep -n "def test" keras/src/models/model_test.py; tail -60 keras/src/models/model_test.py; grep -rn "\.build(" keras integration_tests --include=*_test.py | grep -iv "optimizer\|layer.build(\|metric" | head -80; cat keras/src/backend/tensorflow/layer.py | sed -n 85,125p; sed -n 620,660p keras/src/export/export_lib.py
~~~

**Result 6**

~~~
exit code 0, 0.2s
73:    def test_functional_rerouting(self):
77:    def test_json_serialization(self):
83:    def test_tuple_input_model_subclass(self):
102:    def test_reviving_functional_from_config_custom_layer(self):
131:    def test_functional_pickling(self, model_fn):
158:    def test_functional_single_output(self, model_fn, loss_type):
199:    def test_functional_list_outputs_list_losses(self):
230:    def test_functional_list_outputs_list_losses_abbr(self):
263:    def test_functional_list_outputs_nested_list_losses(self):
294:    def test_functional_dict_outputs_dict_losses(self):
345:    def test_functional_list_outputs_dict_losses_metrics(self):
390:    def test_functional_list_outputs_dict_losses_metrics_uniq_weighted(self):
431:    def test_functional_list_outputs_dict_losses_partial_metrics(self):
462:    def test_functional_list_outputs_dict_losses_invalid_keys(self):
483:    def test_functional_list_outputs_dict_losses_no_output_names(self):
501:    def test_functional_list_outputs_dict_metrics_invalid_keys(self):
525:    def test_functional_dict_outputs_dict_losses_invalid_keys(self):
546:    def test_functional_dict_outputs_dict_metrics_invalid_keys(self):
570:    def test_functional_list_outputs_invalid_nested_list_losses(self):
595:    def test_quantize(self, mode):
613:    def test_quantize_unbuilt(self, mode):
636:    def test_quantize_invalid_args(self):
647:    def test_quantize_nested_model(self, mode):
        with self.assertRaisesRegex(
            ValueError, "The model must be built first before calling"
        ):
            model.quantize(mode)

        x = np.random.rand(2, 3)
        _ = model(x)
        model.quantize(mode)

    def test_quantize_invalid_args(self):
        model = _get_model()
        with self.assertRaisesRegex(
            ValueError, "Invalid quantization mode. Expected one of"
        ):
            model.quantize("abc")

    @parameterized.named_parameters(
        ("int8", "int8"),
        ("float8", "float8"),
    )
    def test_quantize_nested_model(self, mode):
        class NestedLayer(layers.Layer):
            def __init__(self, units):
                super().__init__()
                self.dense = layers.Dense(units)

            def call(self, x):
                x = self.dense(x)
                return x

        class DoubleNestedLayer(layers.Layer):
            def __init__(self, units):
                super().__init__()
                self.nested_dense1 = NestedLayer(units)
                self.nested_dense2 = NestedLayer(units)
                self.dense = layers.Dense(units)

            def call(self, x):
                x = self.nested_dense1(x)
                x = self.nested_dense2(x)
                x = self.dense(x)
                return x

        inputs = layers.Input([3])
        outputs = DoubleNestedLayer(8)(inputs)
        model = Model(inputs, outputs)
        model.quantize(mode)

        if mode == "int8":
            kernel_count = 0
            for weight in model.weights:
                if weight.name == "kernel":
                    kernel_count += 1
                    self.assertEqual(
                        backend.standardize_dtype(weight.dtype), "int8"
                    )
            self.assertEqual(kernel_count, 3)
        if mode == "float8":
            # kernel + bias + scale * 3 + amax_history * 3 == 8
            self.assertEqual(len(model.weights), 3 * 8)
keras/src/models/variable_mapping_test.py:18:        model.build((None, 1))
keras/src/models/sequential_test.py:203:            model.build((3, 4))
keras/src/models/sequential_test.py:205:        model.build((3, 2))
keras/src/models/sequential_test.py:230:        model.build((2, 3))
keras/src/models/sequential_test.py:288:            model.build((None, 2))
keras/src/utils/jax_layer_test.py:682:        layer1.build(shape)
keras/src/utils/jax_layer_test.py:685:        layer2.build(shape)
keras/src/trainers/compile_utils_test.py:246:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:250:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:261:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:265:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:283:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:293:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:317:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:331:        compile_loss.build(y_true, y_pred)
keras/src/trainers/compile_utils_test.py:339:        compile_loss.build(y_true, y_pred)
keras/src/layers/layer_test.py:238:                self.dense.build(input_shape)
keras/src/layers/layer_test.py:729:                self.nested.build(None)
keras/src/layers/convolutional/conv_test.py:709:        new_model.build(input_shape)
keras/src/layers/convolutional/conv_test.py:727:                self.conv2d.build(input_shape)
keras/src/layers/convolutional/conv_test.py:733:        model.build((None, 5, 5, 4))
keras/src/layers/core/einsum_dense_test.py:355:        new_model.build((None, 3))
keras/src/layers/core/einsum_dense_test.py:676:        new_model.build((None, 3))
keras/src/layers/core/einsum_dense_test.py:880:        new_model.build((None, 3))
keras/src/layers/core/dense_test.py:265:        new_model.build((None, 8))
keras/src/layers/core/dense_test.py:283:                self.dense.build(input_shape)
keras/src/layers/core/dense_test.py:289:        model.build((None, 8))
keras/src/layers/core/dense_test.py:548:        new_model.build((None, 8))
keras/src/layers/core/dense_test.py:742:        new_model.build((None, 8))
keras/src/export/export_lib_test.py:736:        model.build((2, 10))
keras/src/saving/serialization_lib_test.py:133:        dense.build((None, 2))
keras/src/saving/saving_lib_test.py:68:        return super().build(input_shape)
keras/src/backend/tensorflow/distribute_test.py:37:            dense.build([4, 2])
keras/src/backend/tensorflow/saved_model_test.py:179:                super().build(input_shape)
integration_tests/model_visualization_test.py:148:    model.build((None, 3))
            return None

        inputs = None
        if (
            isinstance(self, Sequential)
            and getattr(self, "_functional", None) is not None
        ):
            inputs = self._functional.input
        elif isinstance(self, Functional):
            inputs = self.input

        if inputs is not None:
            input_signature = [
                tree.map_structure(
                    lambda x: tf.TensorSpec(x.shape, self.compute_dtype),
                    inputs,
                )
            ]
        else:
            shapes_dict = self._build_shapes_dict
            if len(shapes_dict) == 1:
                input_shape = tuple(shapes_dict.values())[0]
                input_signature = [
                    tf.TensorSpec(input_shape, self.compute_dtype)
                ]
            else:
                input_signature = [
                    tree.map_structure(
                        lambda x: tf.TensorSpec(x.shape, self.compute_dtype),
                        shapes_dict,
                    )
                ]

        @tf.function(input_signature=input_signature)
        def serving_default(inputs):
            return self(inputs)

        return serving_default
        if isinstance(input_signature, list) and len(input_signature) > 1:
            input_signature = [input_signature]
        export_archive.add_endpoint("serve", model.__call__, input_signature)
    else:
        input_signature = _get_input_signature(model)
        if not input_signature or not model._called:
            raise ValueError(
                "The model provided has never called. "
                "It must be called at least once before export."
            )
        export_archive.add_endpoint("serve", model.__call__, input_signature)
    export_archive.write_out(filepath)


def _get_input_signature(model):
    shapes_dict = getattr(model, "_build_shapes_dict", None)
    if not shapes_dict:
        return None

    def make_tensor_spec(structure):
        # We need to turn wrapper structures like TrackingDict or _DictWrapper
        # into plain Python structures because they don't work with jax2tf/JAX.
        if isinstance(structure, dict):
            return {k: make_tensor_spec(v) for k, v in structure.items()}
        if isinstance(structure, (list, tuple)):
            if all(isinstance(d, (int, type(None))) for d in structure):
                return tf.TensorSpec(
                    shape=(None,) + structure[1:], dtype=model.input_dtype
                )
            result = [make_tensor_spec(v) for v in structure]
            return tuple(result) if isinstance(structure, tuple) else result
        else:
            raise ValueError(
                f"Unsupported type {type(structure)} for {structure}"
            )

    return [make_tensor_spec(value) for value in shapes_dict.values()]


@keras_export("keras.layers.TFSMLayer")
class TFSMLayer(Layer):

~~~

#### 7. bash

~~~
cd /testbed; git log --oneline -S"_build_by_run_for_single_pos_arg" ; git log --oneline -S"might_have_unbuilt_state"; grep -n "def build" -B3 -A45 keras/src/models/sequential.py | head -130; grep -n "build" keras/src/models/functional.py; grep -rn "def build\b" keras/src/trainers keras/src/backend/*/trainer.py; grep -n "_symbolic_build" -A60 keras/src/trainers/trainer.py | tail -75; ls ~/.keras; pip list 2>/dev/null | grep -i "jax\|torch\|tensorflow"
~~~

**Result 7**

~~~
exit code 0, 4.1s
fa7bb6749 Improvements in Layer and Sequential building error recovery
3cccbc539 Temp fixes
6cf28ba09 Add `TorchModuleWrapper` (#779)
3c8c310d3 Minor fixes
c373b6e1d Improve argument name checks for build/compute_output_signature (#391)
fd5760fa1 Add warning for build() incorrectly called
3c8c310d3 Minor fixes
145-    def _obj_type(self):
146-        return "Sequential"
147-
148:    def build(self, input_shape=None):
149-        if not isinstance(input_shape, (tuple, list)):
150-            # Do not attempt to build if the model does not have a single
151-            # input tensor.
152-            return
153-        if input_shape and not (
154-            isinstance(input_shape[0], int) or input_shape[0] is None
155-        ):
156-            # Do not attempt to build if the model does not have a single
157-            # input tensor.
158-            return
159-        if not self._layers:
160-            raise ValueError(
161-                f"Sequential model {self.name} cannot be built because it has "
162-                "no layers. Call `model.add(layer)`."
163-            )
164-        if isinstance(self._layers[0], InputLayer):
165-            if self._layers[0].batch_shape != input_shape:
166-                raise ValueError(
167-                    f"Sequential model '{self.name}' has already been "
168-                    "configured to use input shape "
169-                    f"{self._layers[0].batch_shape}. You cannot build it "
170-                    f"with input_shape {input_shape}"
171-                )
172-        else:
173-            dtype = self._layers[0].compute_dtype
174-            self._layers = [
175-                InputLayer(batch_shape=input_shape, dtype=dtype)
176-            ] + self._layers
177-
178-        # Build functional model
179-        inputs = self._layers[0].output
180-        x = inputs
181-        for layer in self._layers[1:]:
182-            try:
183-                x = layer(x)
184-            except NotImplementedError:
185-                # Can happen if shape inference is not implemented.
186-                # TODO: consider reverting inbound nodes on layers processed.
187-                return
188-            except TypeError as e:
189-                signature = inspect.signature(layer.call)
190-                positional_args = [
191-                    param
192-                    for param in signature.parameters.values()
193-                    if param.default == inspect.Parameter.empty
18:from keras.src.ops.function import _build_map
141:        self.build(None)
150:        # build. E.g. to attach a layer to a model that is not part of the
188:    def build(self, input_shape):
442:        # and building the layer if needed.
706:    nodes, _ = _build_map(inputs, outputs)
keras/src/trainers/compile_utils.py:172:    def build(self, y_true, y_pred):
keras/src/trainers/compile_utils.py:432:    def build(self, y_true, y_pred):
995:    def _symbolic_build(self, iterator=None, data_batch=None):
996-        model_unbuilt = not all(layer.built for layer in self._flatten_layers())
997-        compile_metrics_unbuilt = (
998-            self._compile_metrics is not None
999-            and not self._compile_metrics.built
1000-        )
1001-        optimizer_unbuilt = (
1002-            self.optimizer is not None and not self.optimizer.built
1003-        )
1004-        if model_unbuilt or compile_metrics_unbuilt or optimizer_unbuilt:
1005-            if data_batch is None:
1006-                for _, data in iterator.enumerate_epoch():
1007-                    data_batch = data[0]
1008-                    break
1009-
1010-        if model_unbuilt or compile_metrics_unbuilt:
1011-            # Create symbolic tensors matching an input batch.
1012-
1013-            def to_symbolic_input(v):
1014-                if v is None:
1015-                    return None
1016-                return backend.KerasTensor(
1017-                    v.shape, backend.standardize_dtype(v.dtype)
1018-                )
1019-
1020-            data_batch = tree.map_structure(to_symbolic_input, data_batch)
1021-            (
1022-                x,
1023-                y,
1024-                sample_weight,
1025-            ) = data_adapter_utils.unpack_x_y_sample_weight(data_batch)
1026-
1027-            # Build all model state with `backend.compute_output_spec`.
1028-            try:
1029-                y_pred = backend.compute_output_spec(self, x)
1030-            except Exception as e:
1031-                raise RuntimeError(
1032-                    "Unable to automatically build the model. "
1033-                    "Please build it yourself before calling "
1034-                    "fit/evaluate/predict. "
1035-                    "A model is 'built' when its variables have "
1036-                    "been created and its `self.built` attribute "
1037-                    "is True. Usually, calling the model on a batch "
1038-                    "of data is the right way to build it.\n"
1039-                    "Exception encountered:\n"
1040-                    f"'{e}'"
1041-                )
1042-            if compile_metrics_unbuilt:
1043-                # Build all metric state with `backend.compute_output_spec`.
1044-                backend.compute_output_spec(
1045-                    self.compute_metrics,
1046-                    x,
1047-                    y,
1048-                    y_pred,
1049-                    sample_weight=sample_weight,
1050-                )
1051-        if optimizer_unbuilt:
1052-            # Build optimizer
1053-            self.optimizer.build(self.trainable_variables)
1054-        self._post_build()
1055-
keras.json
tensorflow              2.20.0

~~~

#### 8. bash

~~~
cd /testbed; grep -rn "_called\b" keras/src --include=*.py | grep -v super_called; sed -n 725,892p keras/src/layers/layer.py; grep -rn "was called\|unbuilt state" keras --include=*.py; sed -n 280,330p keras/src/tree/tree_api.py; grep -n "def map_shape_structure" -A25 keras/src/tree/*.py; grep -n "def standardize_shape" -A40 keras/src/backend/common/variables.py; sed -n 140,240p keras/src/backend/tensorflow/core.py
~~~

**Result 8**

~~~
exit code 0, 0.3s
keras/src/trainers/trainer.py:986:    def _assert_compile_called(self, method_name=None):
keras/src/trainers/data_adapters/py_dataset_adapter.py:98:    def _warn_if_super_not_called(self):
keras/src/trainers/data_adapters/py_dataset_adapter.py:121:        self._warn_if_super_not_called()
keras/src/trainers/data_adapters/py_dataset_adapter.py:130:        self._warn_if_super_not_called()
keras/src/trainers/data_adapters/py_dataset_adapter.py:139:        self._warn_if_super_not_called()
keras/src/layers/layer.py:272:        self._called = False
keras/src/layers/layer.py:727:        self._called = True
keras/src/export/export_lib.py:625:        if not input_signature or not model._called:
keras/src/saving/saving_lib_test.py:435:    # def test_gfile_copy_local_called(self):
keras/src/saving/saving_lib_test.py:448:    #         mock_re_match.assert_called()
keras/src/saving/saving_lib_test.py:449:    #         mock_copy.assert_called()
keras/src/backend/jax/trainer.py:350:        self._assert_compile_called("fit")
keras/src/backend/jax/trainer.py:519:        self._assert_compile_called("evaluate")
keras/src/backend/jax/trainer.py:704:        self._assert_compile_called("train_on_batch")
keras/src/backend/jax/trainer.py:763:        self._assert_compile_called("test_on_batch")
keras/src/backend/numpy/trainer.py:302:        self._assert_compile_called("test_on_batch")
keras/src/backend/tensorflow/trainer.py:260:        self._assert_compile_called("fit")
keras/src/backend/tensorflow/trainer.py:388:        self._assert_compile_called("evaluate")
keras/src/backend/tensorflow/trainer.py:527:        self._assert_compile_called("train_on_batch")
keras/src/backend/tensorflow/trainer.py:557:        self._assert_compile_called("test_on_batch")
keras/src/backend/torch/trainer.py:449:        self._assert_compile_called("train_on_batch")
keras/src/backend/torch/trainer.py:481:        self._assert_compile_called("test_on_batch")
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
                if (
                    not isinstance(arg, KerasTensor)
                    and not backend.is_tensor(arg)
                    and arg is not None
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
                # Get signature default value
                training = call_spec.arguments_dict.get("training", None)
        call_context.training = training
        if self._call_has_training_arg and training is not None:
            # Only populate arg if it has a concrete value
            kwargs["training"] = training

        ##############################
        # 6. Populate mask argument(s)
        if len(call_spec.tensor_arguments_dict) == 1:
            if (
                "mask" in call_spec.argument_names
                and call_spec.arguments_dict["mask"] is None
            ):
                arg_name = list(call_spec.tensor_arguments_dict.keys())[0]
                only_tensor_arg = call_spec.tensor_arguments_dict[arg_name]
                mask = tree.map_structure(
                    lambda x: getattr(x, "_keras_mask", None),
                    only_tensor_arg,
                )
                kwargs["mask"] = mask
        elif len(call_spec.tensor_arguments_dict) > 1:
            for k, v in call_spec.tensor_arguments_dict.items():
                expected_mask_arg_name = f"{k}_mask"
                if expected_mask_arg_name in cal
...[2797 characters omitted]...
ing this to all args and kwargs.
            previous_mask = tree.map_structure(
                lambda x: getattr(x, "_keras_mask", None), call_spec.first_arg
            )
            if self.supports_masking:
                self._set_mask_metadata(
                    call_spec.first_arg, outputs, previous_mask
                )
            elif any(m is not None for m in tree.flatten(previous_mask)):
                warnings.warn(
                    f"Layer '{self.name}' (of type {self.__class__.__name__}) "
                    "was passed an input with a mask attached to it. "
                    "However, this layer does not support masking and will "
                    "therefore destroy the mask information. Downstream "
                    "layers will not see the mask."
                )
        finally:
            # Destroy call context if we created it
            self._maybe_reset_call_context()
        return outputs

keras/src/utils/traceback_utils.py:136:            was called with.
keras/src/ops/operation.py:243:        the operation was called.
keras/src/ops/operation.py:255:        the operation was called.
keras/src/ops/function.py:190:                "Function was called with an invalid input structure. "
keras/src/ops/node.py:17:    the operation that was called, and the resulting output tensors.
keras/src/ops/node.py:33:        operation: The Operation that was called in the `op.__call__()`
keras/src/ops/node.py:35:        call_args: The positional arguments the operation was called with.
keras/src/ops/node.py:36:        call_kwargs: The keyword arguments the operation was called with.
keras/src/layers/layer.py:362:                f"`build()` was called on layer '{self.name}', however "
keras/src/layers/layer.py:364:                "and it looks like it has unbuilt state. This will cause "
keras/src/layers/layer.py:1300:                    f"Layer '{self.name}' looks like it has unbuilt state, but "
keras/src/optimizers/base_optimizer.py:796:                "check if the optimizer was called on your model."
keras/src/tree/dmtree_impl.py:143:def map_shape_structure(func, structure):
keras/src/tree/dmtree_impl.py-144-    if is_shape_tuple(structure):
keras/src/tree/dmtree_impl.py-145-        return func(tuple(structure))
keras/src/tree/dmtree_impl.py-146-    if isinstance(structure, list):
keras/src/tree/dmtree_impl.py-147-        return [map_shape_structure(func, e) for e in structure]
keras/src/tree/dmtree_impl.py-148-    if isinstance(structure, tuple):
keras/src/tree/dmtree_impl.py-149-        return tuple(map_shape_structure(func, e) for e in structure)
keras/src/tree/dmtree_impl.py-150-    if isinstance(structure, dict):
keras/src/tree/dmtree_impl.py-151-        return {k: map_shape_structure(func, v) for k, v in structure.items()}
keras/src/tree/dmtree_impl.py-152-    else:
keras/src/tree/dmtree_impl.py-153-        raise ValueError(f"Cannot map function to unknown object {structure}")
--
keras/src/tree/optree_impl.py:178:def map_shape_structure(func, structure):
keras/src/tree/optree_impl.py-179-
keras/src/tree/optree_impl.py-180-    def is_shape_tuple(x):
keras/src/tree/optree_impl.py-181-        return isinstance(x, (list, tuple)) and all(
keras/src/tree/optree_impl.py-182-            isinstance(e, (int, type(None))) for e in x
keras/src/tree/optree_impl.py-183-        )
keras/src/tree/optree_impl.py-184-
keras/src/tree/optree_impl.py-185-    if not callable(func):
keras/src/tree/optree_impl.py-186-        raise TypeError(f"`func` must be callable. Received: func={func}")
keras/src/tree/optree_impl.py-187-    return optree.tree_map(
keras/src/tree/optree_impl.py-188-        func,
keras/src/tree/optree_impl.py-189-        structure,
keras/src/tree/optree_impl.py-190-        is_leaf=is_shape_tuple,
keras/src/tree/optree_impl.py-191-        none_is_leaf=True,
keras/src/tree/optree_impl.py-192-        namespace="keras",
keras/src/tree/optree_impl.py-193-    )
keras/src/tree/optree_impl.py-194-
keras/src/tree/optree_impl.py-195-
keras/src/tree/optree_impl.py-196-class _MapToNone:
keras/src/tree/optree_impl.py-197-    """A special object used as a sentinel within `traverse`."""
keras/src/tree/optree_impl.py-198-
keras/src/tree/optree_impl.py-199-    def __repr__(self):
keras/src/tree/optree_impl.py-200-        return "keras.utils.tree._MAP_TO_NONE"
keras/src/tree/optree_impl.py-201-
keras/src/tree/optree_impl.py-202-
keras/src/tree/optree_impl.py-203-_MAP_TO_NONE = _MapToNone()
--
keras/src/tree/tree_api.py:273:def map_shape_structure(func, structure):
keras/src/tree/tree_api.py-274-    """Variant of keras.tree.map_structure that operates on shape tuples."""
keras/src/tree/tree_api.py-275-    return tree_impl.map_shape_structure(func, structure)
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

    `tf.shape` will return a `tf.Tensor`, which differs from the tuple return
    type on the torch and jax backends. We write our own method instead which
    always returns a tuple, with integer values when the shape is known, and
    tensor values when the shape is unknown (this is tf specific, as dynamic
    shapes do not apply in other backends).
    """
    if isinstance(x, KerasTensor):
        return x.shape
    if not tf.is_tensor(x):
        x = tf.convert_to_tensor(x)
    if x.shape == tf.TensorShape(None):
        raise ValueError(
            "All tensors passed to `ops.shape` must have a statically known "
            f"rank. Received: x={x} with unknown rank."
        )
    shape = x.shape.as_list()
    dynamic = tf.shape(x)
    for i in range(len(shape)):
        if shape[i] is None:
            try:
                shape[i] = dynamic[i]
            except:
                # With RaggedTensors, accessing a ragged dimension will fail,
                # we leave it as None.
                pass
    return tuple(shape)


def cast(x, dtype):
    dtype = standardize_dtype(dtype)
    if isinstance(x, tf.SparseTensor):
        x_shape = x.shape
        x = tf.cast(x, dtype)
        x.set_shape(x_shape)
        return x
    else:
        return tf.cast(x, dtype=dtype)


def compute_output_spec(fn, *args, **kwargs):
    with StatelessScope():
        graph_name = auto_name("scratch_graph")
        with tf.__internal__.FuncGraph(graph_name).as_default():

            def convert_keras_tensor_to_tf(x):
                if isinstance(x, KerasTensor):
                    if x.sparse:
                        return tf.compat.v1.sparse_placeholder(
                            shape=x.shape, dtype=x.dtype
                        )
                    else:
                        return tf.compat.v1.placeholder(
                            shape=x.shape, dtype=x.dtype
                        )
                return x

            args, kwargs = tree.map_structure(
                convert_keras_tensor_to_tf, (args, kwargs)
            )
            tf_out = fn(*args, **kwargs)

            def convert_tf_to_keras_tensor(x):
                if tf.is_tensor(x):
                    return KerasTensor(
                        x.shape, x.dtype, sparse=isinstance(x, tf.SparseTensor)
                    )
                return x

            output_spec = tree.map_structure(convert_tf_to_keras_tensor, tf_out)
    return output_spec


def cond(pred, true_fn, false_fn):
    return tf.cond(pred, true_fn=true_fn, false_fn=false_fn)


def vectorized_map(function, elements):
    return tf.vectorized_map(function, elements)


def scan(f, init, xs=None, length=None, reverse=False, unroll=1):
    # We have reimplemented `scan` to match the behavior of `jax.lax.scan`
    # Ref: tf.scan, jax.lax.scan
    if not callable(f):
        raise TypeError(f"`f` should be a callable. Received: f={f}")
    if not isinstance(unroll, bool):
        if not isinstance(unroll, int) or unroll < 1:
            raise ValueError(
                "`unroll` must be an positive integer or boolean. "
                f"Received: unroll={unroll}"
            )
    if xs is None and length is None:
        raise ValueError("Got no `xs` to scan over and `length` not provided.")

    input_is_sequence = tree.is_nested(xs)
    output_is_sequence = tree.is_nested(init)

    def pack_input(x):
        return tree.pack_sequence_as(xs, x) if input_is_sequence else x[0]


~~~

#### 9. bash

~~~
cd /testbed; sed -n 215,420p keras/src/utils/summary_utils.py | head -110; grep -rn "summary(\|format_layer_shape" keras/src integration_tests --include=*.py; sed -n 60,260p keras/src/utils/model_visualization.py; git log -5 --format='%h %s' -- keras/src/utils/summary_utils.py; sed -n 225,250p keras/src/layers/layer_test.py; sed -n 715,740p keras/src/layers/layer_test.py
~~~

**Result 9**

~~~
exit code 0, 0.3s
    # Right align parameter counts.
    for i, name in enumerate(header):
        column = rich.table.Column(
            name,
            justify=alignment[i],
            width=column_widths[i],
        )
        columns.append(column)

    table = rich.table.Table(*columns, width=line_length, show_lines=True)

    def get_connections(layer):
        connections = ""
        for node in layer._inbound_nodes:
            if relevant_nodes and node not in relevant_nodes:
                # node is not part of the current network
                continue
            for kt in node.input_tensors:
                keras_history = kt._keras_history
                inbound_layer = keras_history.operation
                node_index = highlight_number(keras_history.node_index)
                tensor_index = highlight_number(keras_history.tensor_index)
                if connections:
                    connections += ", "
                connections += (
                    f"{inbound_layer.name}[{node_index}][{tensor_index}]"
                )
        if not connections:
            connections = "-"
        return connections

    def get_layer_fields(layer, prefix=""):
        output_shape = format_layer_shape(layer)
        name = prefix + layer.name
        cls_name = layer.__class__.__name__
        name = rich.markup.escape(name)
        name += f" ({highlight_symbol(rich.markup.escape(cls_name))})"

        if not hasattr(layer, "built"):
            params = highlight_number(0)
        elif not layer.built:
            params = highlight_number(0) + " (unbuilt)"
        else:
            params = highlight_number(f"{layer.count_params():,}")

        fields = [name, output_shape, params]
        if not sequential_like:
            fields.append(get_connections(layer))
        if show_trainable:
            if layer.weights:
                fields.append(
                    bold_text("Y", color=34)
                    if layer.trainable
                    else bold_text("N", color=9)
                )
            else:
                fields.append(bold_text("-"))
        return fields

    def print_layer(layer, nested_level=0):
        if nested_level:
            prefix = "   " * nested_level + "└" + " "
        else:
            prefix = ""

        fields = get_layer_fields(layer, prefix=prefix)

        rows = [fields]
        if expand_nested and hasattr(layer, "layers") and layer.layers:
            nested_layers = layer.layers
            nested_level += 1
            for i in range(len(nested_layers)):
                rows.extend(
                    print_layer(nested_layers[i], nested_level=nested_level)
                )
        return rows

    # Render all layers to the rich table.
    layer_range = get_layer_index_bound_by_layer_name(layers, layer_range)
    for layer in layers[layer_range[0] : layer_range[1]]:
        for row in print_layer(layer):
            table.add_row(*row)

    # After the table, append information about parameter count and size.
    if hasattr(model, "_collected_trainable_weights"):
        trainable_count = count_params(model._collected_trainable_weights)
        trainable_memory_size = weight_memory_size(
            model._collected_trainable_weights
        )
    else:
        trainable_count = count_params(model.trainable_weights)
        trainable_memory_size = weight_memory_size(model.trainable_weights)

    non_trainable_count = count_params(model.non_trainable_weights)
    non_trainable_memory_size = weight_memory_size(model.non_trainable_weights)

    if model.compiled and model.optimizer and model.optimizer.built:
        optimizer_weight_count = count_params(model.optimizer.variables)
        optimizer_memory_size = weight_memory_size(model.optimizer.variables)
        optimizer_built = True
    else:
        optimizer_weight_count = 0
        optimizer_memory_size = 0
        optimizer_built = False

    total_count = trainable_count + non_trainable_count + optimizer_weight_count
    total_memory_size = (
        trainable_memory_size
        + non_trainable_memory_size
        + optimizer_memory_size
keras/src/models/functional_test.py:26:        model.summary()
keras/src/models/functional_test.py:50:        model.summary()
keras/src/models/model.py:217:    def summary(
keras/src/models/model.py:255:            ValueError: if `summary()` is called before the model is built.
keras/src/models/model.py:257:        summary_utils.print_summary(
keras/src/models/sequential_test.py:22:        model.summary()
keras/src/models/sequential_test.py:100:        model.summary()
keras/src/models/sequential_test.py:108:        model.summary()
keras/src/models/sequential_test.py:163:        model.summary()
keras/src/models/sequential_test.py:175:        model.summary()
keras/src/models/sequential_test.py:219:        model.summary()
keras/src/utils/summary_utils_test.py:14:    def test_print_model_summary(self, optimizer):
keras/src/utils/summary_utils_test.py:29:            summary_utils.print_summary(model, print_fn=print_to_variable)
keras/src/utils/jax_layer_test.py:231:        model1.summary()
keras/src/utils/jax_layer_test.py:304:        model2.summary()
keras/src/utils/jax_layer_test.py:319:        model3.summary()
keras/src/utils/summary_utils.py:78:def format_layer_shape(layer):
keras/src/utils/summary_utils.py:98:def print_summary(
keras/src/utils/summary_utils.py:247:        output_shape = format_layer_shape(layer)
keras/src/layers/preprocessing/discretization.py:300:    return compress_summary(merged, epsilon)
keras/src/layers/preprocessing/discretization.py:304:    return compress_summary(summary, 1.0 / num_bins)[0, :-1]
keras/src/layers/preprocessing/discretization.py:307:def compress_summary(summary, epsilon):
keras/src/callbacks/tensorboard_test.py:455:    def test_custom_summary(self):
keras/src/callbacks/tensorboard.py:125:    def my_summary(x):
keras/src/callbacks/tensorboard.py:216:            self._write_keras_model_summary()
keras/src/callbacks/tensorboard.py:222:    def summary(self):
keras/src/callbacks/tensorboard.py:260:    def _write_keras_model_summary(self):
keras/src/callbacks/tensorboard.py:267:                keras_model_summary("keras", self.model, step=0)
keras/src/callbacks/tensorboard.py:630:def keras_model_summary(name, data, step=None):
keras/src/applications/convnext.py:98:When calling the `summary()` method after instantiating a ConvNeXt model,
keras/src/applications/convnext.py:99:prefer setting the `expand_nested` argument `summary()` to `True` to better
integration_tests/tf_distribute_training_test.py:37:    model.summary()
def make_layer_label(layer, **kwargs):
    class_name = layer.__class__.__name__

    show_layer_names = kwargs.pop("show_layer_names")
    show_layer_activations = kwargs.pop("show_layer_activations")
    show_dtype = kwargs.pop("show_dtype")
    show_shapes = kwargs.pop("show_shapes")
    show_trainable = kwargs.pop("show_trainable")
    if kwargs:
        raise ValueError(f"Invalid kwargs: {kwargs}")

    table = (
        '<<table border="0" cellborder="1" bgcolor="black" cellpadding="10">'
    )

    colspan_max = sum(int(x) for x in (show_dtype, show_trainable))
    if show_shapes:
        colspan_max += 2
    colspan = max(1, colspan_max)

    if show_layer_names:
        table += (
            f'<tr><td colspan="{colspan}" bgcolor="black">'
            '<font point-size="16" color="white">'
            f"<b>{layer.name}</b> ({class_name})"
            "</font></td></tr>"
        )
    else:
        table += (
            f'<tr><td colspan="{colspan}" bgcolor="black">'
            '<font point-size="16" color="white">'
            f"<b>{class_name}</b>"
            "</font></td></tr>"
        )
    if (
        show_layer_activations
        and hasattr(layer, "activation")
        and layer.activation is not None
    ):
        table += (
            f'<tr><td bgcolor="white" colspan="{colspan}">'
            '<font point-size="14">'
            f"Activation: <b>{get_layer_activation_name(layer)}</b>"
            "</font></td></tr>"
        )

    cols = []
    if show_shapes:
        input_shape = None
        output_shape = None
        try:
            input_shape = tree.map_structure(lambda x: x.shape, layer.input)
            output_shape = tree.map_structure(lambda x: x.shape, layer.output)
        except (ValueError, AttributeError):
            pass

        def format_shape(shape):
            if shape is not None:
                if isinstance(shape, dict):
                    shape_str = ", ".join(
                        [f"{k}: {v}" for k, v in shape.items()]
                    )
                else:
                    shape_str = f"{shape}"
                shape_str = shape_str.replace("}", "").replace("{", "")
            else:
                shape_str = "?"
            return shape_str

        if class_name != "InputLayer":
            cols.append(
                (
                    '<td bgcolor="white"><font point-size="14">'
                    f"Input shape: <b>{format_shape(input_shape)}</b>"
                    "</font></td>"
                )
            )
        cols.append(
            (
                '<td bgcolor="white"><font point-size="14">'
                f"Output shape: <b>{format_shape(output_shape)}</b>"
                "</font></td>"
            )
        )
    if show_dtype:
        dtype = None
        try:
            dtype = tree.map_structure(lambda x: x.dtype, layer.output)
        except (ValueError, AttributeError):
            pass
        cols.append(
            (
                '<td bgcolor="white"><font point-size="14">'
                f'Output dtype: <b>{dtype or "?"}</b>'
                "</font></td>"
            )
        )
    if show_trainable and hasattr(layer, "trainable") and layer.weights:
        if layer.trainable:
            cols.append(
                (
                    '<td bgcolor="forestgreen">'
                    '<font point-size="14" color="white">'
                    "<b>Trainable</b></font></td>"
                )
            )
        else:
            cols.append(
                (
                    '<td bgcolor="firebrick">'
                    '<font point-size="14" color="white">'
                    "<b>Non-trainable</b></font></td>"
                )
            )
    if cols:
        colspan = len(cols)
    else:
        colspan = 1

    if cols:
        table += "<tr>" + "".join(cols) + "</tr>"
    table += "</table>>"
    return table


def make_node(layer, **kwargs):
    node = pydot.Node(str(id(layer)), label=make_layer_label(layer, **kwargs))
    node.set("fontname", "Helvetica")
    node.set("border", "0")
    node.set("margin", "0")
    return node


@keras_export("keras.utils.model_to_dot")
def model_to_dot(
    model,
    show_shapes=False,
    show_dtype=False,
    show_layer_names=True,
    rankdir="TB",
    expand_nested=False,
    dpi=200,
    subgraph=False,
    show_layer_activations=False,
    show_trainable=False,
    **kwargs,
):
    """Convert a Keras model to dot format.

    Args:
        model: A Keras model instance.
        show_shapes: whether to display shape information.
        show_dtype: whether to display layer dtypes.
        show_layer_names: whether to display layer names.
        rankdir: `rankdir` argument passed to PyDot,
            a string specifying the format of the plot: `"TB"`
            creates a vertical plot; `"LR"` creates a horizontal plot.
        expand_nested: whether to expand nested Functional models
            into clusters.
        dpi: Image resolution in dots per inch.
        subgraph: whether to return a `pydot.Cluster` instance.
        show_layer_activations: Display layer activations (only for layers that
            have an `activation` property).
        show_trainable: whether to display if a layer is trainable.

    Returns:
        A `pydot.Dot` instance representing the Keras model or
        a `pydot.Cluster` instance representing nested model if
        `subgraph=True`.
    """
    from keras.src.ops.function import make_node_key

    if not model.built:
        raise ValueError(
            "This model has not yet been built. "
            "Build the model first by calling `build()` or by calling "
            "the model on a batch of data."
        )

    from keras.src.models import functional
    from keras.src.models import sequential

    # from keras.src.layers import Wrapper

    if not check_pydot():
        raise ImportError(
            "You must install pydot (`pip install pydot`) for "
            "model_to_dot to work."
        )

    if subgraph:
        dot = pydot.Cluster(style="dashed", graph_name=model.name)
        dot.set("label", model.name)
        dot.set("labeljust", "l")
    else:
        dot = pydot.Dot()
        dot.set("rankdir", rankdir)
        dot.set("concentrate", True)
        dot.set("dpi", dpi)
        dot.set("splines", "ortho")
        dot.set_node_defaults(shape="record")
1937d487b Generate API (#19530)
        self.assertLen(layer._layers, 1)
        layer(np.zeros((1, 3)))
        self.assertLen(layer.variables, 9)
        self.assertLen(layer.weights, 8)

    def test_metric_tracking(self):
        class LayerWithMetric(layers.Layer):
            def __init__(self, units):
                super().__init__()
                self.dense = layers.Dense(units)
                self.metric = metrics.MeanSquaredError(name="my_metric")

            def build(self, input_shape):
                self.dense.build(input_shape)

            def call(self, x):
                return self.dense(x)

        class ParentLayerWithMetric(layers.Layer):
            def __init__(self, inner_layer):
                super().__init__()
                self.inner_layer = inner_layer
                self.metric = metrics.MeanSquaredError(name="my_metric")

            def build(self, input_shape):
                self.inner_layer.build(input_shape)

        class NestedNonTrainableWeightsLayer(layers.Layer):
            def build(self, _):
                self.w1 = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=True,
                )
                self.w2 = self.add_weight(
                    shape=(),
                    initializer="ones",
                    trainable=False,
                )
                self.nested = NonTrainableWeightsLayer()
                self.nested.build(None)

            def call(self, inputs):
                return inputs

        layer = NestedNonTrainableWeightsLayer()
        layer.build(None)
        self.assertEqual(len(layer.trainable_weights), 2)
        self.assertEqual(len(layer.trainable_variables), 2)
        self.assertEqual(len(layer.non_trainable_weights), 2)
        self.assertEqual(len(layer.non_trainable_variables), 3)


~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; (python -m pytest -q keras/src/models keras/src/utils keras/src/saving keras/src/layers/layer_test.py keras/src/trainers keras/src/export keras/src/backend/tensorflow -x --maxfail=100 2>&1 | tail -25)",
 "timeout_s": 1800
}
~~~

**Result 10**

~~~
exit code 0, 3.5s
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/tf_dataset_adapter_test.py:3: in <module>
    import jax
E   ModuleNotFoundError: No module named 'jax'
_ ERROR collecting keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py _
ImportError while importing test module '/testbed/keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py:3: in <module>
    import jax
E   ModuleNotFoundError: No module named 'jax'
=========================== short test summary info ============================
ERROR keras/src/utils/jax_layer_test.py
ERROR keras/src/utils/torch_utils_test.py
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/generator_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/py_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/tf_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py
!!!!!!!!!!!!!!!!!!! Interrupted: 7 errors during collection !!!!!!!!!!!!!!!!!!!!
============================== 7 errors in 0.56s ===============================

~~~

**Solver note**

~~~
Two source fixes are planned: have `Model.build()` create sublayer state by tracing `call()`, and make `summary()` report shapes for layers built without a symbolic node. I'm writing the tests before touching the source.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils_test.py",
 "old": "                self.assertNotIn(\"Optimizer params\", summary_content)\n        except ImportError:\n            pass\n",
 "new": "                self.assertNotIn(\"Optimizer params\", summary_content)\n        except ImportError:\n            pass\n\n    def _get_summary(self, model, **kwargs):\n        summary_content = []\n\n        def print_to_variable(text, line_break=False):\n            summary_content.append(text)\n\n        summary_utils.print_summary(\n            model, print_fn=print_to_variable, **kwargs\n        )\n        return \"\\n\".join(summary_content)\n\n    def test_print_model_summary_subclass_default_build(self):\n        # The example of the `Model` docs.\n        class MyModel(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.dense1 = layers.Dense(32, activation=\"relu\")\n                self.dense2 = layers.Dense(5, activation=\"softmax\")\n\n            def call(self, inputs):\n                x = self.dense1(inputs)\n                return self.dense2(x)\n\n        model = MyModel()\n        model.build(input_shape=(None, 10))\n        summary_content = self._get_summary(model)\n        self.assertIn(\"(None, 32)\", summary_content)\n        self.assertIn(\"(None, 5)\", summary_content)\n        self.assertIn(\"352\", summary_content)\n        self.assertIn(\"165\", summary_content)\n        self.assertNotIn(\"unbuilt\", summary_content)\n        self.assertNotIn(\"?\", summary_content)\n        self.assertIn(\"Total params: 517\", summary_content)\n        self.assertIn(\"Trainable params: 517\", summary_content)\n        self.assertIn(\"Non-trainable params: 0\", summary_content)\n\n    def test_print_model_summary_subclass_custom_build(self):\n        class MyModel(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.dense1 = layers.Dense(4, activation=\"relu\")\n                self.dense2 = layers.Dense(2, activation=\"softmax\")\n                self.unbuilt_dense = layers.Dense(1)\n\n            def build(self, input_shape):\n                self.dense1.build(input_shape)\n                input_shape = self.dense1.compute_output_shape(input_shape)\n                self.dense2.build(input_shape)\n\n            def call(self, inputs):\n                x = self.dense1(inputs)\n                return self.dense2(x)\n\n        model = MyModel()\n        model.build((None, 3))\n        summary_content = self._get_summary(model)\n        self.assertIn(\"(None, 4)\", summary_content)\n        self.assertIn(\"(None, 2)\", summary_content)\n        self.assertIn(\"?\", summary_content)  # unbuilt_dense\n        self.assertIn(\"0 (unbuilt)\", summary_content)\n        self.assertIn(\"Total params: 26\", summary_content)\n\n    def test_print_model_summary_subclass_called(self):\n        class MyModel(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(4)\n                self.dropout = layers.Dropout(0.5)\n\n            def call(self, inputs):\n                return self.dropout(self.dense(inputs))\n\n        model = MyModel()\n        model(np.zeros((3, 2)))\n        summary_content = self._get_summary(model)\n        self.assertEqual(summary_content.count(\"(3, 4)\"), 2)\n        self.assertNotIn(\"?\", summary_content)\n        self.assertIn(\"Total params: 12\", summary_content)\n\n    def test_format_layer_shape(self):\n        # Never built.\n        self.assertEqual(summary_utils.format_layer_shape(layers.Dense(3)), \"?\")\n\n        def plain(layer):\n            text = summary_utils.format_layer_shape(layer)\n            return text.replace(\"[color(34)]\", \"\").replace(\n                \"[color(45)]\", \"\"\n            ).replace(\"[/]\", \"\")\n\n        # `build()` with several shapes.\n        layer = layers.MultiHeadAttention(num_heads=2, key_dim=2)\n        layer.build((None, 4, 6), (None, 5, 6))\n        self.assertEqual(plain(layer), \"(None, 4, 6)\")\n\n        # List of input shapes.\n        layer = layers.Concatenate()\n        layer.build([(None, 2), (None, 3)])\n        self.assertEqual(plain(layer), \"(None, 5)\")\n\n        class MultiOutput(layers.Layer):\n            def build(self, input_shape):\n                pass\n\n            def compute_output_shape(self, input_shape):\n                return {\"a\": input_shape, \"b\": (input_shape[0], 1)}\n\n        layer = MultiOutput()\n        layer.build((None, 2))\n        self.assertEqual(plain(layer), \"[(None, 2), (None, 1)]\")\n\n        class SingleKeyOutput(layers.Layer):\n            def compute_output_shape(self, input_shape):\n                return {\"a\": input_shape}\n\n        layer = SingleKeyOutput()\n        layer.build((None, 2))\n        self.assertEqual(plain(layer), \"(None, 2)\")\n\n        # No `compute_output_shape()`, or no known input shape.\n        class NoOutputShape(layers.Layer):\n            pass\n\n        layer = NoOutputShape()\n        layer.build((None, 2))\n        self.assertEqual(plain(layer), \"?\")\n        layer = layers.Dropout(0.5)\n        layer.build(None)\n        self.assertEqual(plain(layer), \"?\")\n"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/utils/summary_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; tail -5 keras/src/models/model_test.py; grep -n "def build\|def compute_output_shape" -A22 keras/src/models/functional.py keras/src/models/sequential.py | sed -n 1,140p; sed -n 170,190p keras/src/backend/tensorflow/saved_model_test.py; sed -n 50,75p keras/src/saving/saving_lib_test.py
~~~

**Result 12**

~~~
exit code 0, 0.2s
                    )
            self.assertEqual(kernel_count, 3)
        if mode == "float8":
            # kernel + bias + scale * 3 + amax_history * 3 == 8
            self.assertEqual(len(model.weights), 3 * 8)
keras/src/models/functional.py:184:    def compute_output_shape(self, input_shape):
keras/src/models/functional.py-185-        # From Function
keras/src/models/functional.py-186-        return super().compute_output_shape(input_shape)
keras/src/models/functional.py-187-
keras/src/models/functional.py:188:    def build(self, input_shape):
keras/src/models/functional.py-189-        self.built = True
keras/src/models/functional.py-190-
keras/src/models/functional.py-191-    @property
keras/src/models/functional.py-192-    def input_shape(self):
keras/src/models/functional.py-193-        input_shapes = tree.map_structure(lambda x: x.shape, self.inputs)
keras/src/models/functional.py-194-        if isinstance(input_shapes, list) and len(input_shapes) == 1:
keras/src/models/functional.py-195-            return input_shapes[0]
keras/src/models/functional.py-196-        return input_shapes
keras/src/models/functional.py-197-
keras/src/models/functional.py-198-    @property
keras/src/models/functional.py-199-    def output_shape(self):
keras/src/models/functional.py-200-        output_shapes = tree.map_structure(lambda x: x.shape, self.outputs)
keras/src/models/functional.py-201-        if isinstance(output_shapes, list) and len(output_shapes) == 1:
keras/src/models/functional.py-202-            return output_shapes[0]
keras/src/models/functional.py-203-        return output_shapes
keras/src/models/functional.py-204-
keras/src/models/functional.py-205-    def _assert_input_compatibility(self, *args):
keras/src/models/functional.py-206-        return super(Model, self)._assert_input_compatibility(*args)
keras/src/models/functional.py-207-
keras/src/models/functional.py-208-    def _flatten_to_reference_inputs(self, inputs):
keras/src/models/functional.py-209-        return tree.flatten(inputs)
keras/src/models/functional.py-210-
--
keras/src/models/sequential.py:148:    def build(self, input_shape=None):
keras/src/models/sequential.py-149-        if not isinstance(input_shape, (tuple, list)):
keras/src/models/sequential.py-150-            # Do not attempt to build if the model does not have a single
keras/src/models/sequential.py-151-            # input tensor.
keras/src/models/sequential.py-152-            return
keras/src/models/sequential.py-153-        if input_shape and not (
keras/src/models/sequential.py-154-            isinstance(input_shape[0], int) or input_shape[0] is None
keras/src/models/sequential.py-155-        ):
keras/src/models/sequential.py-156-            # Do not attempt to build if the model does not have a single
keras/src/models/sequential.py-157-            # input tensor.
keras/src/models/sequential.py-158-            return
keras/src/models/sequential.py-159-        if not self._layers:
keras/src/models/sequential.py-160-            raise ValueError(
keras/src/models/sequential.py-161-                f"Sequential model {self.name} cannot be built because it has "
keras/src/models/sequential.py-162-                "no layers. Call `model.add(layer)`."
keras/src/models/sequential.py-163-            )
keras/src/models/sequential.py-164-        if isinstance(self._layers[0], InputLayer):
keras/src/models/sequential.py-165-            if self._layers[0].batch_shape != input_shape:
keras/src/models/sequential.py-166-                raise ValueError(
keras/src/models/sequential.py-167-                    f"Sequential model '{self.name}' has already been "
keras/src/models/sequential.py-168-                    "configured to use input shape "
keras/src/models/sequential.py-169-                    f"{self._layers[0].batch_shape}. You cannot build it "
keras/src/models/sequential.py-170-                    f"with input_shape {input_shape}"
--
keras/src/models/sequential.py:255:    def compute_output_shape(self, input_shape):
keras/src/models/sequential.py-256-        if self._functional:
keras/src/models/sequential.py-257-            return self._functional.compute_output_shape(input_shape)
keras/src/models/sequential.py-258-        # Direct application
keras/src/models/sequential.py-259-        for layer in self.layers:
keras/src/models/sequential.py-260-            output_shape = layer.compute_output_shape(input_shape)
keras/src/models/sequential.py-261-            input_shape = output_shape
keras/src/models/sequential.py-262-        return output_shape
keras/src/models/sequential.py-263-
keras/src/models/sequential.py-264-    @property
keras/src/models/sequential.py-265-    def input_shape(self):
keras/src/models/sequential.py-266-        if self._functional:
keras/src/models/sequential.py-267-            return self._functional.input_shape
keras/src/models/sequential.py-268-        raise ValueError(
keras/src/models/sequential.py-269-            f"Sequential model '{self.name}' has no defined input shape yet."
keras/src/models/sequential.py-270-        )
keras/src/models/sequential.py-271-
keras/src/models/sequential.py-272-    @property
keras/src/models/sequential.py-273-    def output_shape(self):
keras/src/models/sequential.py-274-        if self._functional:
keras/src/models/sequential.py-275-            return self._functional.output_shape
keras/src/models/sequential.py-276-        raise ValueError(
keras/src/models/sequential.py-277-            f"Sequential model '{self.name}' has no defined output shape yet."
        @object_registration.register_keras_serializable(package="my_package")
        class CustomLayer(layers.Layer):
            def __call__(self, *input_list):
                self.add_loss(input_list[-2] * 2)
                return sum(input_list)

        @object_registration.register_keras_serializable(package="my_package")
        class CustomModel(models.Model):
            def build(self, input_shape):
                super().build(input_shape)
                self.layer = CustomLayer()

            @tf.function
            def call(self, *inputs):
                inputs = list(inputs)
                return self.layer(*inputs)

        model = CustomModel()
        inp = [
            tf.constant(i, shape=[1, 1], dtype=tf.float32) for i in range(1, 4)
        ]
        self.nested_layer.build(input_shape)

    def call(self, inputs):
        return self.nested_layer(inputs)

    def two(self):
        return 2


ASSETS_DATA = "These are my assets"
VARIABLES_DATA = np.random.random((10,))


@keras.saving.register_keras_serializable(package="my_custom_package")
class LayerWithCustomSaving(MyDense):
    def build(self, input_shape):
        self.assets = ASSETS_DATA
        self.stored_variables = VARIABLES_DATA
        return super().build(input_shape)

    def save_assets(self, inner_path):
        with open(os.path.join(inner_path, "assets.txt"), "w") as f:
            f.write(self.assets)

    def save_own_variables(self, store):
        store["variables"] = self.stored_variables

~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "            # kernel + bias + scale * 3 + amax_history * 3 == 8\n            self.assertEqual(len(model.weights), 3 * 8)\n",
 "new": "            # kernel + bias + scale * 3 + amax_history * 3 == 8\n            self.assertEqual(len(model.weights), 3 * 8)\n\n    def _build_without_warning(self, model, *args, **kwargs):\n        with warnings.catch_warnings():\n            warnings.simplefilter(\"error\")\n            model.build(*args, **kwargs)\n\n    @parameterized.named_parameters(\n        (\"tuple\", (None, 10)),\n        (\"list\", [None, 10]),\n        (\"static_batch\", (2, 10)),\n    )\n    def test_default_build(self, input_shape):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense1 = layers.Dense(32, activation=\"relu\")\n                self.dropout = layers.Dropout(0.5)\n                self.dense2 = layers.Dense(5, activation=\"softmax\")\n\n            def call(self, inputs, training=False):\n                x = self.dense1(inputs)\n                x = self.dropout(x, training=training)\n                return self.dense2(x)\n\n        model = MyModel()\n        self._build_without_warning(model, input_shape=input_shape)\n        self.assertTrue(model.built)\n        self.assertTrue(all(layer.built for layer in model.layers))\n        self.assertEqual(model.count_params(), 517)\n        called_model = MyModel()\n        called_model(np.zeros((2, 10)))\n        self.assertEqual(\n            [w.path.split(\"/\", 1)[1].split(\"/\")[-1] for w in model.weights],\n            [w.path.split(\"/\", 1)[1].split(\"/\")[-1] for w in called_model.weights],\n        )\n        self.assertTrue(\n            all(w.path.startswith(model.name + \"/\") for w in model.weights)\n        )\n        # Building again and calling keep the same variables.\n        weights = model.weights\n        self._build_without_warning(model, input_shape)\n        self.assertEqual(model(np.zeros((2, 10))).shape, (2, 5))\n        self.assertTrue(all(a is b for a, b in zip(weights, model.weights)))\n\n        model.compile(optimizer=\"sgd\", loss=\"mse\")\n        model.fit(np.zeros((2, 10)), np.zeros((2, 5)), verbose=0)\n\n    @parameterized.named_parameters(\n        (\"list\", lambda a, b: [a, b]),\n        (\"tuple\", lambda a, b: (a, b)),\n        (\"dict\", lambda a, b: {\"a\": a, \"b\": b}),\n    )\n    def test_default_build_nested_input(self, pack):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense_a = layers.Dense(4)\n                self.dense_b = layers.Dense(4)\n\n            def call(self, inputs):\n                if isinstance(inputs, dict):\n                    a, b = inputs[\"a\"], inputs[\"b\"]\n                else:\n                    a, b = inputs\n                return self.dense_a(a) + self.dense_b(b)\n\n        model = MyModel()\n        self._build_without_warning(model, pack((None, 3), (None, 2)))\n        self.assertEqual(model.dense_a.kernel.shape, (3, 4))\n        self.assertEqual(model.dense_b.kernel.shape, (2, 4))\n\n    def test_default_build_nested_model(self):\n        class Inner(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(4)\n\n            def call(self, x):\n                return self.dense(x)\n\n        class Outer(Model):\n            def __init__(self):\n                super().__init__()\n                self.inner = Inner()\n                self.seq = Sequential([layers.Dense(3)])\n\n            def call(self, x):\n                return self.seq(self.inner(x))\n\n        model = Outer()\n        self._build_without_warning(model, (None, 2))\n        self.assertTrue(all(lr.built for lr in model._flatten_layers()))\n        self.assertEqual(model.count_params(), 12 + 15)\n\n    def test_default_build_failure_warns(self):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(4)\n\n            def call(self, a, b):\n                return self.dense(a) + b\n\n        for input_shape in ((None, 4), None):\n            model = MyModel()\n            with self.assertWarnsRegex(UserWarning, \"`build\\\\(\\\\)` was called\"):\n                model.build(input_shape)\n            self.assertEqual(model(np.ones((1, 4)), np.ones((1, 4))).shape, (1, 4))\n\n    def test_calling_does_not_build_unused_layers(self):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense_a = layers.Dense(4)\n                self.dense_b = layers.Dense(4)\n\n            def call(self, a, b=None):\n                return self.dense_a(a) if b is None else self.dense_b(b)\n\n        model = MyModel()\n        model(np.ones((1, 3)), np.ones((1, 2)))\n        self.assertFalse(model.dense_a.built)\n        self.assertTrue(model.dense_b.built)\n\n    def test_custom_build_is_not_traced(self):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(4)\n\n            def build(self, input_shape):\n                self.dense.build(input_shape)\n                super().build(input_shape)\n\n            def call(self, x):\n                raise RuntimeError(\"Should not be called.\")\n\n        model = MyModel()\n        self._build_without_warning(model, (None, 3))\n        self.assertEqual(model.count_params(), 16)\n\n    def test_default_build_save_weights(self):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()\n                self.dense = layers.Dense(4)\n\n            def call(self, x):\n                return self.dense(x)\n\n        path = os.path.join(self.get_temp_dir(), \"model.weights.h5\")\n        model, new_model = MyModel(), MyModel()\n        model.build((None, 3))\n        new_model.build((None, 3))\n        model.save_weights(path)\n        new_model.load_weights(path)\n        self.assertAllClose(model.dense.kernel, new_model.dense.kernel)\n\n        path = os.path.join(self.get_temp_dir(), \"model.keras\")\n        model.save(path)\n        loaded = load_model(path, custom_objects={\"MyModel\": MyModel})\n        self.assertAllClose(model.dense.kernel, loaded.dense.kernel)\n"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "import pickle\n\nimport numpy",
 "new": "import os\nimport pickle\nimport warnings\n\nimport numpy"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "from keras.src.models.model import model_from_json\n",
 "new": "from keras.src.models.model import model_from_json\nfrom keras.src.models.sequential import Sequential\nfrom keras.src.saving.saving_api import load_model\n"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/models/model_test.py keras/src/utils/summary_utils_test.py 2>&1 | grep -v Warn | tail -60; python -m pytest -q keras/src/models keras/src/utils keras/src/saving keras/src/layers keras/src/trainers keras/src/export keras/src/backend/tensorflow keras/src/callbacks --continue-on-collection-errors 2>&1 | grep \"^FAILED\\|^ERROR\\|passed\" > /tmp/base.txt; tail -40 /tmp/base.txt",
 "timeout_s": 3000
}
~~~

**Result 16**

~~~
exit code 0, 237.0s
        class MyModel(models.Model):
            def __init__(self):
                super().__init__()
                self.dense1 = layers.Dense(4, activation="relu")
                self.dense2 = layers.Dense(2, activation="softmax")
                self.unbuilt_dense = layers.Dense(1)

            def build(self, input_shape):
                self.dense1.build(input_shape)
                input_shape = self.dense1.compute_output_shape(input_shape)
                self.dense2.build(input_shape)

            def call(self, inputs):
                x = self.dense1(inputs)
                return self.dense2(x)

        model = MyModel()
        model.build((None, 3))
        summary_content = self._get_summary(model)
>       self.assertIn("(None, 4)", summary_content)
E       AssertionError: '(None, 4)' not found in 'Model: "my_model"\n┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓\n┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃\n┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩\n│ dense (Dense)                   │ ?                      │            16 │\n├─────────────────────────────────┼────────────────────────┼───────────────┤\n│ dense_1 (Dense)                 │ ?                      │            10 │\n├─────────────────────────────────┼────────────────────────┼───────────────┤\n│ dense_2 (Dense)                 │ ?                      │   0 (unbuilt) │\n└─────────────────────────────────┴────────────────────────┴───────────────┘\n Total params: 26 (104.00 B)\n Trainable params: 26 (104.00 B)\n Non-trainable params: 0 (0.00 B)\n'

keras/src/utils/summary_utils_test.py:100: AssertionError
_______ SummaryUtilsTest.test_print_model_summary_subclass_default_build _______

self = <keras.src.utils.summary_utils_test.SummaryUtilsTest testMethod=test_print_model_summary_subclass_default_build>

    def test_print_model_summary_subclass_default_build(self):
        # The example of the `Model` docs.
        class MyModel(models.Model):
            def __init__(self):
                super().__init__()
                self.dense1 = layers.Dense(32, activation="relu")
                self.dense2 = layers.Dense(5, activation="softmax")

            def call(self, inputs):
                x = self.dense1(inputs)
                return self.dense2(x)

        model = MyModel()
        model.build(input_shape=(None, 10))
        summary_content = self._get_summary(model)
>       self.assertIn("(None, 32)", summary_content)
E       AssertionError: '(None, 32)' not found in 'Model: "my_model"\n┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓\n┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃\n┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩\n│ dense (Dense)                   │ ?                      │   0 (unbuilt) │\n├─────────────────────────────────┼────────────────────────┼───────────────┤\n│ dense_1 (Dense)                 │ ?                      │   0 (unbuilt) │\n└─────────────────────────────────┴────────────────────────┴───────────────┘\n Total params: 0 (0.00 B)\n Trainable params: 0 (0.00 B)\n Non-trainable params: 0 (0.00 B)\n'

keras/src/utils/summary_utils_test.py:70: AssertionError
=========================== short test summary info ============================
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_list - U...
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_dict
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_list
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_tuple
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_model
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_save_weights
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_static_batch
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_tuple - ...
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_format_layer_shape
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_called
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_custom_build
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_default_build
======================== 12 failed, 49 passed in 9.88s =========================
FAILED keras/src/utils/backend_utils_test.py::BackendUtilsTest::test_dynamic_backend_jax
FAILED keras/src/utils/backend_utils_test.py::BackendUtilsTest::test_dynamic_backend_torch
FAILED keras/src/utils/dataset_utils_test.py::DatasetUtilsTest::test_split_dataset_torch
FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences
FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_float
FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_str
FAILED keras/src/utils/sequence_utils_test.py::PadSequencesTest::test_pad_sequences_vector
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_format_layer_shape
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_called
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_custom_build
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_default_build
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_evaluate_sparse_jax_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_evaluate_sparse_jax_graph
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_evaluate_sparse_scipy_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_evaluate_sparse_scipy_graph
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_fit_sparse_jax_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_fit_sparse_jax_graph
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_fit_sparse_scipy_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_fit_sparse_scipy_graph
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_predict_sparse_jax_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_predict_sparse_jax_graph
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_predict_sparse_scipy_eager
FAILED keras/src/trainers/trainer_test.py::TestTrainer::test_predict_sparse_scipy_graph
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_with_tf_distribute
ERROR keras/src/utils/jax_layer_test.py
ERROR keras/src/utils/torch_utils_test.py
ERROR keras/src/trainers/data_adapters/array_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/generator_data_adapter_test.py
ERROR keras/src/trainers/data_adapters/py_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/tf_dataset_adapter_test.py
ERROR keras/src/trainers/data_adapters/torch_data_loader_adapter_test.py
= 40 failed, 1876 passed, 97 skipped, 1 xpassed, 7 errors in 214.43s (0:03:34) =

~~~

#### 17. edit

~~~
{
 "path": "/testbed/keras/src/models/model.py",
 "old": "    def build_from_config(self, config):\n        if not config:",
 "new": "    @utils.default\n    def build(self, input_shape):\n        \"\"\"Creates the state of the model for a given input shape.\n\n        By default, the state of the layers of the model is created by tracing\n        `call()` on symbolic inputs. This requires `call()` to take all of its\n        inputs in its first argument.\n\n        Args:\n            input_shape: Shape tuple, or list, tuple or dict of shape tuples\n                if the model takes a nested structure as its input.\n        \"\"\"\n        self._check_super_called()\n        if (\n            utils.is_default(self.build)\n            and not self._is_building_from_call\n            and might_have_unbuilt_state(self)\n        ):\n            self._build_by_run_for_single_pos_arg(input_shape)\n        # Warns if some state is still missing.\n        super().build(input_shape)\n\n    # `True` while `build()` is invoked by `__call__()`, in which case `call()`\n    # has already been traced with the actual arguments. It must not be traced\n    # again with only the first one, which could build unrelated layers.\n    _is_building_from_call = False\n\n    def _maybe_build(self, call_spec):\n        if self.built:\n            return\n        self._is_building_from_call = True\n        try:\n            super()._maybe_build(call_spec)\n        finally:\n            self._is_building_from_call = False\n\n    def build_from_config(self, config):\n        if not config:"
}
~~~

**Result 17**

~~~
Edited /testbed/keras/src/models/model.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/keras/src/models/model.py",
 "old": "from keras.src.layers.layer import Layer\n",
 "new": "from keras.src.layers.layer import Layer\nfrom keras.src.layers.layer import might_have_unbuilt_state\n"
}
~~~

**Result 18**

~~~
Edited /testbed/keras/src/models/model.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/keras/src/layers/layer.py",
 "old": "        input_tensors = tree.map_shape_structure(\n            lambda s: backend.KerasTensor(s), input_shape\n        )\n        try:\n            backend",
 "new": "        try:\n            input_tensors = tree.map_shape_structure(\n                lambda s: backend.KerasTensor(s), input_shape\n            )\n            backend"
}
~~~

**Result 19**

~~~
Edited /testbed/keras/src/layers/layer.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils.py",
 "old": "    if not layer._inbound_nodes:\n        return \"?\"\n\n    def format_shape(shape):\n        highlighted = [highlight_number(x) for x in shape]\n        return \"(\" + \", \".join(highlighted) + \")\"\n\n    for i in range(len(layer._inbound_nodes)):\n        outputs = layer._inbound_nodes[i].output_tensors\n        output_shapes = tree.map_structure(\n            lambda x: format_shape(x.shape), outputs\n        )\n",
 "new": "    def format_shape(shape):\n        highlighted = [highlight_number(x) for x in shape]\n        return \"(\" + \", \".join(highlighted) + \")\"\n\n    build_shapes_dict = getattr(layer, \"_build_shapes_dict\", None)\n    if layer._inbound_nodes:\n        # The layer was called on symbolic inputs, e.g. in a Functional model.\n        for i in range(len(layer._inbound_nodes)):\n            outputs = layer._inbound_nodes[i].output_tensors\n            output_shapes = tree.map_structure(\n                lambda x: format_shape(x.shape), outputs\n            )\n    elif build_shapes_dict:\n        # The layer was built without being part of a graph of layers, e.g. in\n        # a subclassed model. Infer the output shape from the build shapes.\n        try:\n            if len(build_shapes_dict) == 1:\n                # The names of the arguments of `build()` and\n                # `compute_output_shape()` may differ.\n                output_shape = layer.compute_output_shape(\n                    *build_shapes_dict.values()\n                )\n            else:\n                output_shape = layer.compute_output_shape(**build_shapes_dict)\n            output_shapes = tree.flatten(\n                tree.map_shape_structure(format_shape, output_shape)\n            )\n        except Exception:\n            # `compute_output_shape()` is optional, and it may not support the\n            # shapes that the layer was built with.\n            return \"?\"\n    else:\n        return \"?\"\n"
}
~~~

**Result 20**

~~~
Edited /testbed/keras/src/utils/summary_utils.py (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/models/model_test.py keras/src/utils/summary_utils_test.py 2>&1 | grep \"^E  \\|^FAILED\\|passed\"; python -m pytest -q keras/src/models keras/src/utils keras/src/saving keras/src/layers keras/src/trainers keras/src/export keras/src/backend/tensorflow keras/src/callbacks --continue-on-collection-errors 2>&1 | grep \"^FAILED\\|^ERROR\\|passed\" > /tmp/new.txt; diff /tmp/base.txt /tmp/new.txt\ncat > /tmp/ex.py <<'E'\nimport keras\nclass MyModel(keras.Model):\n    def __init__(self):\n        super().__init__()\n        self.dense1 = keras.layers.Dense(32, activation=\"relu\")\n        self.dense2 = keras.layers.Dense(5, activation=\"softmax\")\n    def call(self, inputs):\n        x = self.dense1(inputs)\n        return self.dense2(x)\nmodel = MyModel()\nmodel.build(input_shape=(None, 10))\nmodel.summary()\nprint([w.path for w in model.weights])\nE\nfor b in tensorflow numpy; do KERAS_BACKEND=$b python /tmp/ex.py 2>&1 | grep -v \"tensorflow/\\|xla\\|^To enable\"; done; black --version; grep -n line keras pyproject.toml 2>/dev/null | head",
 "timeout_s": 3000
}
~~~

**Result 21**

~~~
exit code 0, 257.9s
E           TypeError: __init__() got an unexpected keyword argument 'trainable'
          the arguments passed to `register_keras_serializable()`. If `name` is not
E           TypeError: Unable to revive model from config. When overriding the `get_config()` method, make sure that the returned config contains all items used as arguments in the  constructor to <class 'keras.src.models.model_test.ModelTest.test_default_build_save_weights.<locals>.MyModel'>, which is the default behavior. You can override this default behavior by defining a `from_config(cls, config)` class method to specify how to create an instance of MyModel from its config.
E
E           Received config={'trainable': True, 'dtype': {'module': 'keras', 'class_name': 'FloatDTypePolicy', 'config': {'name': 'float32'}, 'registered_name': None}}
E
E           Error encountered during deserialization: __init__() got an unexpected keyword argument 'trainable'
          the arguments passed to `register_keras_serializable()`. If `name` is not
E               TypeError: <class 'keras.src.models.model_test.ModelTest.test_default_build_save_weights.<locals>.MyModel'> could not be deserialized properly. Please ensure that components that are Python object instances (layers, models, etc.) returned by `get_config()` are explicitly deserialized in the model's `from_config()` method.
E
E               config={'module': 'keras.src.models.model_test', 'class_name': 'MyModel', 'config': {'trainable': True, 'dtype': {'module': 'keras', 'class_name': 'FloatDTypePolicy', 'config': {'name': 'float32'}, 'registered_name': None}}, 'registered_name': 'MyModel', 'build_config': {'input_shape': [None, 3]}}.
E
E               Exception encountered: Unable to revive model from config. When overriding the `get_config()` method, make sure that the returned config contains all items used as arguments in the  constructor to <class 'keras.src.models.model_test.ModelTest.test_default_build_save_weights.<locals>.MyModel'>, which is the default behavior. You can override this default behavior by defining a `from_config(cls, config)` class method to specify how to create an instance of MyModel from its config.
E
E               Received config={'trainable': True, 'dtype': {'module': 'keras', 'class_name': 'FloatDTypePolicy', 'config': {'name': 'float32'}, 'registered_name': None}}
E
E               Error encountered during deserialization: __init__() got an unexpected keyword argument 'trainable'
FAILED keras/src/models/model_test.py::ModelTest::test_default_build_save_weights
======================== 1 failed, 60 passed in 15.00s =========================
1,5c1,2
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_list - U...
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_dict
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_list
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_input_tuple
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_nested_model
---
>           the arguments passed to `register_keras_serializable()`. If `name` is not
>           the arguments passed to `register_keras_serializable()`. If `name` is not
7,8d3
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_static_batch
< FAILED keras/src/models/model_test.py::ModelTest::test_default_build_tuple - ...
16,19d10
< FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_format_layer_shape
< FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_called
< FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_custom_build
< FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_subclass_default_build
48c39
< = 40 failed, 1876 passed, 97 skipped, 1 xpassed, 7 errors in 214.43s (0:03:34) =
---
> = 29 failed, 1887 passed, 97 skipped, 1 xpassed, 7 errors in 222.04s (0:03:42) =
Model: "my_model"
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ dense (Dense)                   │ (None, 32)             │           352 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ (None, 5)              │           165 │
└─────────────────────────────────┴────────────────────────┴───────────────┘
 Total params: 517 (2.02 KB)
 Trainable params: 517 (2.02 KB)
 Non-trainable params: 0 (0.00 B)
['my_model/dense/kernel', 'my_model/dense/bias', 'my_model/dense_1/kernel', 'my_model/dense_1/bias']
Traceback (most recent call last):
  File "/tmp/ex.py", line 1, in <module>
    import keras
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
  File "/testbed/keras/src/backend/__init__.py", line 41, in <module>
    from keras.src.backend.numpy import *  # noqa: F403
  File "/testbed/keras/src/backend/numpy/__init__.py", line 2, in <module>
    from keras.src.backend.numpy import image
  File "/testbed/keras/src/backend/numpy/image.py", line 1, in <module>
    import jax
ModuleNotFoundError: No module named 'jax'
/usr/bin/bash: line 17: black: command not found
pyproject.toml:2:line-length = 80
pyproject.toml:15:force_single_line = "True"
pyproject.toml:18:line_length = 80
pyproject.toml:39:exclude_lines = [

~~~

**Assistant**

~~~
The one remaining failure is a mistake in my test: a revivable model has to accept `**kwargs`. I'll fix that and wrap the overlong lines.
~~~

#### 22. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "    def test_default_build_save_weights(self):\n        class MyModel(Model):\n            def __init__(self):\n                super().__init__()",
 "new": "    def test_default_build_save_weights(self):\n        class MyModel(Model):\n            def __init__(self, **kwargs):\n                super().__init__(**kwargs)"
}
~~~

**Result 22**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "        self.assertEqual(\n            [w.path.split(\"/\", 1)[1].split(\"/\")[-1] for w in model.weights],\n            [w.path.split(\"/\", 1)[1].split(\"/\")[-1] for w in called_model.weights],\n        )",
 "new": "        self.assertEqual(\n            [(w.name, w.shape) for w in model.weights],\n            [(w.name, w.shape) for w in called_model.weights],\n        )"
}
~~~

**Result 23**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/keras/src/models/model_test.py",
 "old": "            self.assertEqual(model(np.ones((1, 4)), np.ones((1, 4))).shape, (1, 4))",
 "new": "            x = np.ones((1, 4))\n            self.assertEqual(model(x, x).shape, (1, 4))"
}
~~~

**Result 24**

~~~
Edited /testbed/keras/src/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/models/model_test.py keras/src/utils/summary_utils_test.py integration_tests/model_visualization_test.py 2>&1 | grep \"^E  \\|^FAILED\\|passed\"; git status --short; git diff -- keras/src/models/model.py keras/src/layers keras/src/utils/summary_utils.py | grep '^+' | awk 'length>81'",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 17.2s
============================= 61 passed in 12.64s ==============================
 M keras/src/layers/layer.py
 M keras/src/models/model.py
 M keras/src/models/model_test.py
 M keras/src/utils/summary_utils.py
 M keras/src/utils/summary_utils_test.py

~~~

**Assistant**

~~~
The issue's example now builds without a warning. Its summary shows `(None, 32)` / 352, `(None, 5)` / 165 and 517 total params.

**Cause**
- `Model` had no `build()` of its own. The default one from `Layer` marked the model as built without creating any sublayer state.
- `summary()` only knew output shapes for layers in a functional graph. Subclassed models showed `?` even when they were built correctly.

**Changes**
- **`keras/src/models/model.py`**:
  - `Model.build(input_shape)` now creates the layers' state by tracing `call()` on symbolic inputs. It accepts a single shape, or a list, tuple or dict of shapes.
  - A custom `build()` is left alone.
  - Calling the model on data doesn't trace it a second time, so layers that call didn't use stay unbuilt as before.
- **`keras/src/utils/summary_utils.py`**: for layers outside a functional graph, the output shape is worked out from the shapes they were built with. This also covers models with a custom `build()` and models called directly on data. `?` remains when a shape can't be inferred, for example for a custom layer without `compute_output_shape()`.
- **`keras/src/layers/layer.py`**: an unusable input shape, such as `None`, now counts as a failed trace instead of raising an error.

**Remaining limit:** if `call()` needs several separate input arguments, one `input_shape` isn't enough to trace it. `build()` then still gives the existing warning, and the layers are built on the first real call.

**Tests:** I added cases to `model_test.py` and `summary_utils_test.py`, and they all pass. In the wider run (models, layers, saving, trainers, export, callbacks, utils), the only new failure was a mistake in one of my own tests, now fixed. The other 28 failures and 7 collection errors were there before the change. Only the TensorFlow backend could be tested, because JAX and PyTorch aren't installed here.
~~~

Session completed.
