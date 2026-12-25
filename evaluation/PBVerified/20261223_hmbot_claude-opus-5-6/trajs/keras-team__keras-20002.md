# keras-team__keras-20002

Local evaluation result: unresolved.

Submitted patch SHA-256: `520f2b42ca46e802c613bd8f78f89ad2e7c92f2640bf12c8e3def3c3638d949d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat keras/src/utils/summary_utils.py; cat keras/src/utils/summary_utils_test.py; grep -rn "Undefined shapes" keras | head; git log --oneline -8 -- keras/src/utils/summary_utils.py
~~~

**Result 1**

~~~
exit code 0, 0.4s
576daec84 Fix CI
24b853618 Touch up test
1e1007099 Add tf_keras to requirements, for unit testing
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
    if not layer._inbound_nodes and not layer._build_shapes_dict:
        return "?"

    def format_shape(shape):
        highlighted = [highlight_number(x) for x in shape]
        return "(" + ", ".join(highlighted) + ")"

    # There are 2 approaches to get output shapes:
    # 1. Using `layer._inbound_nodes`, which is possible if the model is a
    # Sequential or Functional.
    # 2. Using `layer._build_shapes_dict`, which is possible if users manually
    # build the layer.
    if len(layer._inbound_nodes) > 0:
        for i in range(len(layer._inbound_nodes)):
            outputs = layer._inbound_nodes[i].output_tensors
            output_shapes = tree.map_structure(
                lambda x: format_shape(x.shape), outputs
            )
    else:
        try:
            outputs = layer.compute_output_shape(**layer._build_shapes_dict)
        except NotImplementedError:
            return "?"
        output_shapes = tree.map_shape_structure(
            lambda x: format_shape(x), outputs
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
        if sequential_lik
...[2549 characters omitted]...
_index = highlight_number(keras_history.node_index)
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

    def test_print_model_summary_custom_build(self):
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
        model.build((None, 2))

        summary_content = []

        def print_to_variable(text, line_break=False):
            summary_content.append(text)

        summary_utils.print_summary(model, print_fn=print_to_variable)
        summary_content = "\n".join(summary_content)
        self.assertIn("(None, 4)", summary_content)  # dense1
        self.assertIn("(None, 2)", summary_content)  # dense2
        self.assertIn("?", summary_content)  # unbuilt_dense
        self.assertIn("Total params: 22", summary_content)
        self.assertIn("Trainable params: 22", summary_content)
        self.assertIn("Non-trainable params: 0", summary_content)
keras/src/backend/common/variables.py:509:            raise ValueError("Undefined shapes are not supported.")
keras/src/backend/common/variables_test.py:207:            ValueError, "Undefined shapes are not supported."
c250afad3 Improve `Model.summary` (#19863)
1937d487b Generate API (#19530)

~~~

#### 2. bash

~~~
cd /testbed; cat keras/src/models/model.py; grep -n "standardize_shape" -r keras/src | head -40; grep -n "def standardize_shape" -A45 keras/src/backend/common/variables.py; python -c 'import keras; print(keras.__file__, keras.backend.backend())'; pip list 2>/dev/null | grep -i -E "torch|jax|tensorflow|optree"
~~~

**Result 2**

~~~
exit code 0, 8.1s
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
            f"Model {self.__class__.__name__} does not have a `call()` "
            "method implemented."
        )

    @property
    def layers(self):
        return list(self._flatten_layers(include_self=False, recursive=False))

    @layers.setter
    def layers(self, _):
        raise AttributeError(

...[13691 characters omitted]...
l_from_config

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
        return object

    cls.__bases__ = tuple(
        inject_functional_model_class(base) for base in cls.__bases__
    )
    # Trigger any `__new__` class swapping that needed to happen on `Functional`
    # but did not because functional was not in the class hierarchy.
    cls.__new__(cls)

    return cls
keras/src/layers/merging/merging_test.py:235:        self.assertEqual(backend.standardize_shape(c.shape), (1, 2, 1, 2))
keras/src/layers/core/input_layer.py:47:            shape = backend.standardize_shape(shape)
keras/src/layers/layer.py:1590:                lambda x: backend.standardize_shape(x.shape), v
keras/src/layers/layer.py:1593:            shapes_dict[f"{k}_shape"] = backend.standardize_shape(v.shape)
keras/src/layers/input_spec.py:67:            self.shape = backend.standardize_shape(shape)
keras/src/layers/input_spec.py:181:        shape = backend.standardize_shape(x.shape)
keras/src/backend/__init__.py:22:from keras.src.backend.common.variables import standardize_shape
keras/src/backend/common/__init__.py:9:from keras.src.backend.common.variables import standardize_shape
keras/src/backend/common/variables.py:185:        shape = standardize_shape(shape)
keras/src/backend/common/variables.py:506:def standardize_shape(shape):
keras/src/backend/common/variables_test.py:14:from keras.src.backend.common.variables import standardize_shape
keras/src/backend/common/variables_test.py:204:    def test_standardize_shape_with_none(self):
keras/src/backend/common/variables_test.py:209:            standardize_shape(None)
keras/src/backend/common/variables_test.py:211:    def test_standardize_shape_with_non_iterable(self):
keras/src/backend/common/variables_test.py:216:            standardize_shape(42)
keras/src/backend/common/variables_test.py:218:    def test_standardize_shape_with_valid_input(self):
keras/src/backend/common/variables_test.py:221:        standardized_shape = standardize_shape(shape)
keras/src/backend/common/variables_test.py:224:    def test_standardize_shape_with_negative_entry(self):
keras/src/backend/common/variables_test.py:230:            standardize_shape([3, 4, -5])
keras/src/backend/common/variables_test.py:972:    reason="Tests for standardize_shape with Torch backend",
keras/src/backend/common/variables_test.py:975:    """Tests for standardize_shape with Torch backend."""
keras/src/backend/common/variables_test.py:977:    def test_standardize_shape_with_torch_size_containing_negative_value(self):
keras/src/backend/common/variables_test.py:984:            _ = standardize_shape(shape_with_negative_value)
keras/src/backend/common/variables_test.py:986:    def test_standardize_shape_with_torch_size_valid(self):
keras/src/backend/common/variables_test.py:989:        standardized_shape = standardize_shape(shape_valid)
keras/src/backend/common/variables_test.py:992:    def test_standardize_shape_with_torch_size_multidimensional(self):
keras/src/backend/common/variables_test.py:998:        standardized_shape = standardize_shape(shape)
keras/src/backend/common/variables_test.py:1001:    def test_standardize_shape_with_torch_size_single_dimension(self):
keras/src/backend/common/variables_test.py:1007:        standardized_shape = standardize_shape(shape)
keras/src/backend/common/variables_test.py:1010:    def test_standardize_shape_with_torch_size_with_valid_1_dimension(self):
keras/src/backend/common/variables_test.py:1013:        standardized_shape = standardize_shape(shape_valid)
keras/src/backend/common/variables_test.py:1016:    def test_standardize_shape_with_torch_size_with_valid_2_dimension(self):
keras/src/backend/common/variables_test.py:1019:        standardized_shape = standardize_shape(shape_valid)
keras/src/backend/common/variables_test.py:1022:    def test_standardize_shape_with_torch_size_with_valid_3_dimension(self):
keras/src/backend/common/variables_test.py:1025:        standardized_shape = standardize_shape(shape_valid)
keras/src/backend/common/variables_test.py:1028:    def test_standardize_shape_with_torch_size_with_negative_value(self):
keras/src/backend/common/variables_test.py:1039:            _ = standardize_shape(shape_with_negative)
keras/src/backend/common/variables_test.py:1041:    def test_standardize_shape_with_non_integer_entry(self):
keras/src/backend/common/variables_test.py:1048:            standardize_shape([3, 4, "a"])
keras/src/backend/common/variables_test.py:1050:    def test_standardize_shape_with_negative_entry(self):
506:def standardize_shape(shape):
507-    if not isinstance(shape, tuple):
508-        if shape is None:
509-            raise ValueError("Undefined shapes are not supported.")
510-        if not hasattr(shape, "__iter__"):
511-            raise ValueError(f"Cannot convert '{shape}' to a shape.")
512-        if config.backend() == "tensorflow":
513-            if isinstance(shape, tf.TensorShape):
514-                # `tf.TensorShape` may contain `Dimension` objects.
515-                # We need to convert the items in it to either int or `None`
516-                shape = shape.as_list()
517-        shape = tuple(shape)
518-
519-    if config.backend() == "torch":
520-        # `shape` might be `torch.Size`. We need to convert the items in it to
521-        # either int or `None`
522-        shape = tuple(map(lambda x: int(x) if x is not None else None, shape))
523-
524-    for e in shape:
525-        if e is None:
526-            continue
527-        if config.backend() == "jax" and "_DimExpr" in str(type(e)):
528-            # JAX2TF tracing uses JAX-native dimension expressions
529-            continue
530-        if not is_int_dtype(type(e)):
531-            raise ValueError(
532-                f"Cannot convert '{shape}' to a shape. "
533-                f"Found invalid entry '{e}' of type '{type(e)}'. "
534-            )
535-        if e < 0:
536-            raise ValueError(
537-                f"Cannot convert '{shape}' to a shape. "
538-                "Negative dimensions are not allowed."
539-            )
540-    return shape
541-
542-
543-def shape_equal(a_shape, b_shape):
544-    """Return whether a_shape == b_shape (allows None entries)."""
545-    if len(a_shape) != len(b_shape):
546-        return False
547-    for e1, e2 in zip(a_shape, b_shape):
548-        if e1 is not None and e2 is not None and e1 != e2:
549-            return False
550-    return True
551-
2026-12-23 12:27:11.571120: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:27:12.708852: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow
jax                     0.4.30
jaxlib                  0.4.30
optree                  0.17.0
tensorflow              2.20.0

~~~

#### 3. bash

~~~
cd /testbed; cat > /tmp/r.py <<'E'
import sys; sys.path.insert(0,'/testbed')
import keras, traceback
from keras import ops
keras.config.disable_traceback_filtering()
def ed(v):
    x,y=v
    return ops.sqrt(ops.maximum(ops.sum(ops.square(x-y),axis=1,keepdims=True),1e-7))
class S(keras.Model):
    def __init__(self):
        super().__init__()
        self.inputs = keras.layers.Input((128, 128, 3))
        self.input_1 = keras.layers.Input((128, 128, 3),name="input_layer_base_r")
        self.input_2 = keras.layers.Input((128, 128, 3),name="input_layer_base_l")
        self.base = keras.applications.EfficientNetB0(include_top=False, weights=None,input_tensor=self.inputs, pooling = 'max')
        self.dense_1 = keras.layers.Dense(256, activation="relu")
        self.dense_2 = keras.layers.Dense(32)
        self.merge_layer = keras.layers.Lambda(ed, output_shape=(1,))
        self.output_layer = keras.layers.Dense(1, activation="sigmoid")
    def call(self, inputs):
        pass
m=S(); m.compile(optimizer='adam',loss='mse')
print(m.base._build_shapes_dict, len(m.base._inbound_nodes))
try: m.summary()
except Exception: traceback.print_exc()
E
python /tmp/r.py 2>&1 | grep -v tensorflow/ | tail -50
cat keras/src/models/functional.py | sed -n 1,420p
~~~

#### 4. bash

~~~
cd /testbed; grep -rn "_build_shapes_dict\|map_shape_structure" keras --include=*.py; cat keras/src/models/sequential.py | sed -n 60,300p; git log -3 --stat -- keras/src/models/functional.py; cat keras/src/tree/optree_impl.py | grep -n "def map_shape" -A25; grep -n "def compute_output_shape\|def compute_output_spec" -A25 keras/src/layers/layer.py keras/src/ops/operation.py keras/src/ops/function.py
~~~

#### 5. bash

~~~
cd /testbed; cat keras/src/models/functional_test.py; grep -n "summary\|compute_output_shape" -r keras/src/models/*_test.py keras/src/layers/layer_test.py
~~~

**Result 3**

~~~
exit code 0, 4.8s
2026-12-23 12:27:31.157918: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 12:27:33.972684: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
Traceback (most recent call last):
  File "/tmp/r.py", line 23, in <module>
    try: m.summary()
  File "/testbed/keras/src/utils/traceback_utils.py", line 113, in error_handler
    return fn(*args, **kwargs)
  File "/testbed/keras/src/models/model.py", line 257, in summary
    summary_utils.print_summary(
  File "/testbed/keras/src/utils/summary_utils.py", line 309, in print_summary
    for row in print_layer(layer):
  File "/testbed/keras/src/utils/summary_utils.py", line 294, in print_layer
    fields = get_layer_fields(layer, prefix=prefix)
  File "/testbed/keras/src/utils/summary_utils.py", line 261, in get_layer_fields
    output_shape = format_layer_shape(layer)
  File "/testbed/keras/src/utils/summary_utils.py", line 99, in format_layer_shape
    outputs = layer.compute_output_shape(**layer._build_shapes_dict)
  File "/testbed/keras/src/models/functional.py", line 186, in compute_output_shape
    return super().compute_output_shape(input_shape)
  File "/testbed/keras/src/ops/function.py", line 124, in compute_output_shape
    input_shape_struct = tree.map_shape_structure(
  File "/testbed/keras/src/tree/tree_api.py", line 275, in map_shape_structure
    return tree_impl.map_shape_structure(func, structure)
  File "/testbed/keras/src/tree/optree_impl.py", line 187, in map_shape_structure
    return optree.tree_map(
  File "/usr/local/lib/python3.9/site-packages/optree/ops.py", line 766, in tree_map
    return treespec.unflatten(map(func, *flat_args))
  File "/testbed/keras/src/ops/function.py", line 125, in <lambda>
    lambda x: KerasTensor(shape=x), input_shape
  File "/testbed/keras/src/backend/common/keras_tensor.py", line 40, in __init__
    self._shape = backend.standardize_shape(shape)
  File "/testbed/keras/src/backend/common/variables.py", line 509, in standardize_shape
    raise ValueError("Undefined shapes are not supported.")
ValueError: Undefined shapes are not supported.
{'input_shape': None} 0
import copy
import inspect
import typing
import warnings

from keras.src import backend
from keras.src import ops
from keras.src import tree
from keras.src.backend.common import global_state
from keras.src.layers.core.input_layer import Input
from keras.src.layers.core.input_layer import InputLayer
from keras.src.layers.input_spec import InputSpec
from keras.src.layers.layer import Layer
from keras.src.legacy.saving import saving_utils
from keras.src.legacy.saving import serialization as legacy_serialization
from keras.src.models.model import Model
from keras.src.ops.function import Function
from keras.src.ops.function import _build_map
from keras.src.ops.function import make_node_key
from keras.src.ops.node import KerasHistory
from keras.src.ops.node import Node
from keras.src.saving import serialization_lib
from keras.src.utils import tracking


class Functional(Function, Model):
    """A `Functional` model is a `Model` defined as a directed graph of layers.

    Three types of `Model` exist: subclassed `Model`, `Functional` model,
    and `Sequential` (a special case of `Functional`).

    A `Functional` model can be instantiated by passing two arguments to
    `__init__()`. The first argument is the `keras.Input` objects
    that represent the inputs to the model.
    The second argument specifies the output tensors that represent
    the outputs of this model. Both arguments can be a nested structure
    of tensors.

    Example:

    ```
    inputs = {'x1': keras.Input(shape=(10,), name='x1'),
              'x2': keras.Input(shape=(1,), name='x2')}
    t = keras.layers.Dense(1, activation='relu')(inputs['x1'])
    outputs = keras.layers.Add()([t, inputs['x2']])
    model = keras.Model(inputs, outputs)
    ```

    A `Functional` model constructed using the Functional API can also
    include raw Keras 3 ops.

    Example:

    ```python
    inputs = keras.Input(shape=(10,))
    x = keras.layers.Dense(1)(inputs)
    outputs = ops.nn.relu(x)
    model = keras.Model(inputs, outputs)
    ```

    A new `Functional` model can also be created by using the
    intermediate tensors. This enables you to quickly extract sub-components
    of the model.

    Example:

    ```python
    inputs = keras.Input(shape=(None, None, 3))
    processed = keras.layers.RandomCrop(width=32, height=32)(inputs)
    conv = keras.layers.Conv2D(filters=2, kernel_size=3)(processed)
    pooling = keras.layers.GlobalAveragePooling2D()(conv)
    feature = keras.layers.Dense(10)(pooling)

    full_model = keras.Model(inputs, feature)
    backbone = keras.Model(processed, conv)
    activations = keras.Model(conv, feature)
    ```

    Note that the `backbone` and `activations` models are not
    created with `keras.Input` objects, but with the tensors
    that are originated from `keras.Input` objects.
    Under the hood, the layers and weights will
    be shared across these models, so that user can train the `full_model`, and
    use `backbone` or `activations` to do feature extraction.
    The inputs and outputs of the model can be nested structures of tensors as
    well, and the created models are standard `Functional` model that support
    all the existing API.

    Args:
        inputs: List of input tensors (must be created via `keras.Input()`
            or originated from `keras.Input()`).
        outputs: List of output tensors.
        name: String, optional. Name of the model.
        trainable: Boolean, optional. If the model's variables should be
            trainable.
    """

    def __new__(cls, *args, **kwargs):
        return typing.cast
...[2456 characters omitted]...
  layers = []
        for operation in self._operations:
            if isinstance(operation, Layer):
                layers.append(operation)
        return layers

    def call(self, inputs, training=None, mask=None):
        # Add support for traning, masking
        inputs = self._standardize_inputs(inputs)
        if mask is None:
            masks = [None] * len(inputs)
        else:
            masks = self._flatten_to_reference_inputs(mask)
            for x, mask in zip(inputs, masks):
                if mask is not None:
                    x._keras_mask = mask
        outputs = self._run_through_graph(
            inputs, operation_fn=lambda op: operation_fn(op, training=training)
        )
        return unpack_singleton(outputs)

    def compute_output_spec(self, inputs, training=None, mask=None):
        # From Function
        return super().compute_output_spec(inputs)

    def compute_output_shape(self, input_shape):
        # From Function
        return super().compute_output_shape(input_shape)

    def build(self, input_shape):
        self.built = True

    @property
    def input_shape(self):
        input_shapes = tree.map_structure(lambda x: x.shape, self.inputs)
        if isinstance(input_shapes, list) and len(input_shapes) == 1:
            return input_shapes[0]
        return input_shapes

    @property
    def output_shape(self):
        output_shapes = tree.map_structure(lambda x: x.shape, self.outputs)
        if isinstance(output_shapes, list) and len(output_shapes) == 1:
            return output_shapes[0]
        return output_shapes

    def _assert_input_compatibility(self, *args):
        return super(Model, self)._assert_input_compatibility(*args)

    def _flatten_to_reference_inputs(self, inputs):
        return tree.flatten(inputs)

    def _convert_inputs_to_tensors(self, flat_inputs):
        converted = []
        for x, input in zip(flat_inputs, self._inputs):
            if x is None:  # TODO: check if optional
                converted.append(x)
            else:
                converted.append(
                    ops.convert_to_tensor(
                        x, dtype=input.dtype, sparse=input.sparse
                    )
                )
        return converted

    def _adjust_input_rank(self, flat_inputs):
        flat_ref_shapes = [x.shape for x in self._inputs]
        adjusted = []
        for x, ref_shape in zip(flat_inputs, flat_ref_shapes):
            if x is None:
                adjusted.append(x)
                continue
            x_rank = len(x.shape)
            ref_rank = len(ref_shape)
            if x_rank == ref_rank:
                adjusted.append(x)
                continue
            if x_rank == ref_rank + 1:
                if x.shape[-1] == 1:
                    adjusted.append(ops.squeeze(x, axis=-1))
                    continue
            if x_rank == ref_rank - 1:
                if ref_shape[-1] == 1:
                    adjusted.append(ops.expand_dims(x, axis=-1))
                    continue
            raise ValueError(
                f"Invalid input shape for input {x}. Expected shape "
                f"{ref_shape}, but input has incompatible shape {x.shape}"
            )
        # Add back metadata.
        for i in range(len(flat_inputs)):
            if hasattr(flat_inputs[i], "_keras_history"):
                adjusted[i]._keras_history = flat_inputs[i]._keras_history
            if hasattr(flat_inputs[i], "_keras_mask"):
                adjusted[i]._keras_mask = flat_inputs[i]._keras_mask
        return adjusted

    def _standardize_inputs(self, inputs):
        flat_inputs = self._flatten_to_reference_inputs(inputs)
        flat_inputs = self._convert_inputs_to_tensors(flat_inputs)
        return self._adjust_input_rank(flat_inputs)

    @property
    def input(self):
        # For backwards compatibility,
        # override `input` to retrieve the used-provided
        # constructor inputs
        return self._inputs_struct

    @property
    def output(self):
        return self._outputs_struct

    def add_loss(self, loss):
        # Symbolic only. TODO
        raise NotImplementedError

    @property
    def input_spec(self):
        if hasattr(self, "_manual_input_spec"):
            return self._manual_input_spec

        def shape_with_no_batch_size(x):
            x = list(x)
            if x:
                x[0] = None
            return tuple(x)

        def make_spec_for_tensor(x):
            optional = False
            if isinstance(x._keras_history[0], InputLayer):
                if x._keras_history[0].optional:
                    optional = True
            return InputSpec(
                shape=shape_with_no_batch_size(x.shape),
                allow_last_axis_squeeze=True,
                name=x._keras_history[0].name,
                optional=optional,
            )

        if isinstance(self._inputs_struct, dict):
            if all(
                isinstance(x, backend.KerasTensor)
                for x in self._inputs_struct.values()
            ):
                # Case where `_nested_inputs` is a plain dict of Inputs.
                names = sorted(self._inputs_struct.keys())
                return [
                    InputSpec(
                        shape=shape_with_no_batch_size(
                            self._inputs_struct[name].shape
                        ),
                        allow_last_axis_squeeze=True,
                        name=name,
                    )
                    for name in names
                ]
            return None  # Deeply nested dict: skip checks.
        return [make_spec_for_tensor(x) for x in self.inputs]

    @input_spec.setter
    def input_spec(self, value):
        self._manual_input_spec = value

    def get_config(self):
        if not functional_like_constructor(self.__class__):
            # Subclassed networks are not serializable
            # (unless serialization is implemented by
            # the author of the subclassed network).
            return Model.get_config(self)

        config = {
            "name": self.name,
            "trainable": self.trainable,
        }
        # Build a map from a layer unique name (make_node_key)
        # to the index of the nodes that are saved in the config.
        # Only nodes in network_nodes are saved.
        node_reindexing_map = {}
        for operation in self.operations:
            if issubclass(operation.__class__, Functional):
                # Functional models start with a pre-existing node
                # linking their input to output.
                kept_nodes = 1
            else:
                kept_nodes = 0
            for original_node_index, node in enumerate(
                operation._inbound_nodes
            ):
                node_key = make_node_key(operation, original_node_index)
                if node_key in self._nodes:
                    # i.e. we mark it to be saved
                    node_reindexing_map[node_key] = kept_nodes
                    kept_nodes += 1

        # serialize and save the layers in layer_configs
        layer_configs = []
        for operation in self.operations:  # From the earliest layers on.
            filtered_inbound_nodes = []
            for original_node_index, node in enumerate(
                operation._inbound_nodes
            ):
                node_key = make_node_key(operation, original_node_index)
                if node_key in self._nodes:
                    # The node is relevant to the model:
                    # add to filtered_inbound_nodes.
                    node_data = serialize_node(node, own_nodes=self._nodes)
                    if node_data is not None:
                        filtered_inbound_nodes.append(node_data)

            serialize_obj_fn = serialization_lib.serialize_keras_object
            if global_state.get_global_attribute("use_legacy_config", False):
                # Legacy format serialization used for H5 and SavedModel
                serialize_obj_fn = legacy_serialization.serialize_keras_object
            layer_config = serialize_obj_fn(operation)
            layer_config["name"] = operation.name
            layer_config["inbound_nodes"] = filtered_inbound_nodes
            layer_configs.append(layer_config)
        config["layers"] = layer_configs

        # Gather info about inputs and outputs.
        def get_tensor_config(tensor):
            operation = tensor._keras_history[0]
            node_index = tensor._keras_history[1]
            tensor_index = tensor._keras_history[2]
            node_key = make_node_key(operation, node_index)
            assert node_key in self._nodes
            new_node_index = node_reindexing_map[node_key]
            return [operation.name, new_node_index, tensor_index]

        def map_tensors(tensors):
            if isinstance(tensors, backend.KerasTensor):
                return [get_tensor_config(tensors)]
            return tree.map_structure(get_tensor_config, tensors)

        config["input_layers"] = map_tensors(self._inputs_struct)
        config["output_layers"] = map_tensors(self._outputs_struct)
        return copy.deepcopy(config)


def functional_from_config(cls, config, custom_objects=None):
    """Instantiates a Functional model from its config (from `get_config()`).

    Args:
        cls: Class of the model, e.g. a custom subclass of `Model`.
        config: Output of `get_config()` for the original model instance.
        custom_objects: Optional dict of custom objects.

    Returns:
        An instance of `cls`.
    """
    # Layer instances created during
    # the graph reconstruction process
    created_layers = {}

    # Dictionary mapping layer instances to
    # node data that specifies a layer call.
    # It acts as a queue that maintains any unprocessed
    # layer call until it becomes possible to process it
    # (i.e. until the input tensors to the call all exist).
    unprocessed_nodes = {}


~~~

**Result 4**

~~~
exit code 0, 0.3s
keras/api/tree/__init__.py:11:from keras.src.tree.tree_api import map_shape_structure
keras/api/_tf_keras/keras/tree/__init__.py:11:from keras.src.tree.tree_api import map_shape_structure
keras/src/models/model.py:410:            self._build_shapes_dict = config
keras/src/models/model.py:422:            self._build_shapes_dict = config["shapes_dict"]
keras/src/utils/summary_utils.py:79:    if not layer._inbound_nodes and not layer._build_shapes_dict:
keras/src/utils/summary_utils.py:89:    # 2. Using `layer._build_shapes_dict`, which is possible if users manually
keras/src/utils/summary_utils.py:99:            outputs = layer.compute_output_shape(**layer._build_shapes_dict)
keras/src/utils/summary_utils.py:102:        output_shapes = tree.map_shape_structure(
keras/src/utils/jax_layer.py:366:        init_inputs = tree.map_shape_structure(create_input, input_shape)
keras/src/tree/tree_api.py:272:@keras_export("keras.tree.map_shape_structure")
keras/src/tree/tree_api.py:273:def map_shape_structure(func, structure):
keras/src/tree/tree_api.py:275:    return tree_impl.map_shape_structure(func, structure)
keras/src/tree/optree_impl.py:178:def map_shape_structure(func, structure):
keras/src/tree/__init__.py:5:from keras.src.tree.tree_api import map_shape_structure
keras/src/tree/dmtree_impl.py:143:def map_shape_structure(func, structure):
keras/src/tree/dmtree_impl.py:147:        return [map_shape_structure(func, e) for e in structure]
keras/src/tree/dmtree_impl.py:149:        return tuple(map_shape_structure(func, e) for e in structure)
keras/src/tree/dmtree_impl.py:151:        return {k: map_shape_structure(func, v) for k, v in structure.items()}
keras/src/ops/function.py:124:        input_shape_struct = tree.map_shape_structure(
keras/src/layers/core/lambda_layer.py:88:                inputs = tree.map_shape_structure(
keras/src/layers/core/lambda_layer.py:110:        return tree.map_shape_structure(_add_batch, self._output_shape)
keras/src/layers/layer.py:228:            obj._build_shapes_dict = signature.bind(*args, **kwargs).arguments
keras/src/layers/layer.py:296:        self._build_shapes_dict = None
keras/src/layers/layer.py:411:        if self._build_shapes_dict is not None:
keras/src/layers/layer.py:412:            if len(self._build_shapes_dict) == 1:
keras/src/layers/layer.py:414:                    "input_shape": tuple(self._build_shapes_dict.values())[0],
keras/src/layers/layer.py:417:                return {"shapes_dict": self._build_shapes_dict}
keras/src/layers/layer.py:1085:            return tree.map_shape_structure(
keras/src/layers/layer.py:1353:        input_tensors = tree.map_shape_structure(
keras/src/export/export_lib_test.py:44:        input = output = tree.map_shape_structure(layers.Input, input_shape)
keras/src/export/export_lib.py:648:    shapes_dict = getattr(model, "_build_shapes_dict", None)
keras/src/testing/test_case.py:270:            input_dtype = tree.map_shape_structure(
keras/src/backend/tensorflow/layer.py:104:                tree.map_shape_structure(
keras/src/backend/tensorflow/layer.py:107:                for value in self._build_shapes_dict.values()
    model.fit(x, y, batch_size=32, epochs=10)
    ```
    """

    def __new__(cls, *args, **kwargs):
        return typing.cast(Sequential, super().__new__(cls))

    def __init__(self, layers=None, trainable=True, name=None):
        super().__init__(trainable=trainable, name=name)
        self._functional = None
        self._layers = []
        if layers:
            for layer in layers:
                self.add(layer, rebuild=False)
            self._maybe_rebuild()

    def add(self, layer, rebuild=True):
        """Adds a layer instance on top of the layer stack.

        Args:
            layer: layer instance.
        """
        # Legacy case: if the first layer has an input_shape arg,
        # use it to build an InputLayer.
        if not self._layers:
            if getattr(layer, "_input_shape_arg", None) is not None:
                self.add(InputLayer(shape=layer._input_shape_arg))

        # If we are passed a Keras tensor created by keras.Input(), we
        # extract the input layer from its keras history and use that.
        if hasattr(layer, "_keras_history"):
            origin_layer = layer._keras_history[0]
            if isinstance(origin_layer, InputLayer):
                layer = origin_layer
        if not isinstance(layer, Layer):
            raise ValueError(
                "Only instances of `keras.Layer` can be "
                f"added to a Sequential model. Received: {layer} "
                f"(of type {type(layer)})"
            )
        if not self._is_layer_name_unique(layer):
            raise ValueError(
                "All layers added to a Sequential model "
                f"should have unique names. Name '{layer.name}' is already "
                "the name of a layer in this model. Update the `name` argument "
                "to pass a unique name."
            )
        if (
            isinstance(layer, InputLayer)
            and self._layers
            and isinstance(self._layers[0], InputLayer)
        ):
            raise ValueError(
                f"Sequential model '{self.name}' has already been configured "
                f"to use input shape {self._layers[0].batch_shape}. You cannot "
                f"add a different Input layer to it."
            )

        self._layers.append(layer)
        if rebuild:
            self._maybe_rebuild()
        else:
            self.built = False
            self._functional = None

    def pop(self, rebuild=True):
        """Removes the last layer in the model."""
        layer = self._layers.pop()
        self.built = False
        self._functional = None
        if rebuild:
            self._maybe_rebuild()
        return layer

    def _maybe_rebuild(self):
        self.built = False
        self._functional = None
        if isinstance(self._layers[0], InputLayer) and len(self._layers) > 1:

...[7218 characters omitted]...
(x):
181-        return isinstance(x, (list, tuple)) and all(
182-            isinstance(e, (int, type(None))) for e in x
183-        )
184-
185-    if not callable(func):
186-        raise TypeError(f"`func` must be callable. Received: func={func}")
187-    return optree.tree_map(
188-        func,
189-        structure,
190-        is_leaf=is_shape_tuple,
191-        none_is_leaf=True,
192-        namespace="keras",
193-    )
194-
195-
196-class _MapToNone:
197-    """A special object used as a sentinel within `traverse`."""
198-
199-    def __repr__(self):
200-        return "keras.utils.tree._MAP_TO_NONE"
201-
202-
203-_MAP_TO_NONE = _MapToNone()
keras/src/layers/layer.py:1045:    def compute_output_spec(self, *args, **kwargs):
keras/src/layers/layer.py-1046-        if utils.is_default(self.compute_output_shape):
keras/src/layers/layer.py-1047-            return super().compute_output_spec(*args, **kwargs)
keras/src/layers/layer.py-1048-        else:
keras/src/layers/layer.py-1049-            # Use compute_output_shape() to return the right output spec
keras/src/layers/layer.py-1050-            call_spec = CallSpec(self._call_signature, args, kwargs)
keras/src/layers/layer.py-1051-            shapes_dict = get_shapes_dict(call_spec)
keras/src/layers/layer.py-1052-            shapes_dict = update_shapes_dict_for_target_fn(
keras/src/layers/layer.py-1053-                self.compute_output_shape,
keras/src/layers/layer.py-1054-                shapes_dict=shapes_dict,
keras/src/layers/layer.py-1055-                call_spec=call_spec,
keras/src/layers/layer.py-1056-                class_name=self.__class__.__name__,
keras/src/layers/layer.py-1057-            )
keras/src/layers/layer.py-1058-            output_shape = self.compute_output_shape(**shapes_dict)
keras/src/layers/layer.py-1059-
keras/src/layers/layer.py-1060-            if (
keras/src/layers/layer.py-1061-                isinstance(output_shape, list)
keras/src/layers/layer.py-1062-                and output_shape
keras/src/layers/layer.py-1063-                and isinstance(output_shape[0], (int, type(None)))
keras/src/layers/layer.py-1064-            ):
keras/src/layers/layer.py-1065-                output_shape = tuple(output_shape)
keras/src/layers/layer.py-1066-            if not isinstance(output_shape, (list, tuple, dict)):
keras/src/layers/layer.py-1067-                try:
keras/src/layers/layer.py-1068-                    output_shape = tuple(output_shape)
keras/src/layers/layer.py-1069-                except:
keras/src/layers/layer.py-1070-                    raise ValueError(
--
keras/src/layers/layer.py:1090:    def compute_output_shape(self, *args, **kwargs):
keras/src/layers/layer.py-1091-        raise NotImplementedError(
keras/src/layers/layer.py-1092-            f"Layer {self.__class__.__name__} should implement "
keras/src/layers/layer.py:1093:            "`def compute_output_shape(self, input_shape)`."
keras/src/layers/layer.py-1094-        )
keras/src/layers/layer.py-1095-
keras/src/layers/layer.py-1096-    def add_loss(self, loss):
keras/src/layers/layer.py-1097-        """Can be called inside of the `call()` method to add a scalar loss.
keras/src/layers/layer.py-1098-
keras/src/layers/layer.py-1099-        Example:
keras/src/layers/layer.py-1100-
keras/src/layers/layer.py-1101-        ```python
keras/src/layers/layer.py-1102-        class MyLayer(Layer):
keras/src/layers/layer.py-1103-            ...
keras/src/layers/layer.py-1104-            def call(self, x):
keras/src/layers/layer.py-1105-                self.add_loss(ops.sum(x))
keras/src/layers/layer.py-1106-                return x
keras/src/layers/layer.py-1107-        ```
keras/src/layers/layer.py-1108-        """
keras/src/layers/layer.py-1109-        # Eager only.
keras/src/layers/layer.py-1110-        losses = tree.flatten(loss)
keras/src/layers/layer.py-1111-        for x in losses:
keras/src/layers/layer.py-1112-            if not backend.is_tensor(x):
keras/src/layers/layer.py-1113-                raise ValueError(
keras/src/layers/layer.py-1114-                    "`add_loss()` can only be called from inside `build()` or "
keras/src/layers/layer.py-1115-                    f"`call()`, on a tensor input. Received invalid value: {x}"
keras/src/layers/layer.py-1116-                )
keras/src/layers/layer.py-1117-        if backend.in_stateless_scope():
keras/src/layers/layer.py-1118-            scope = backend.get_stateless_scope()
--
keras/src/ops/operation.py:76:    def compute_output_spec(self, *args, **kwargs):
keras/src/ops/operation.py-77-        try:
keras/src/ops/operation.py-78-            return backend.compute_output_spec(self.call, *args, **kwargs)
keras/src/ops/operation.py-79-        except Exception as e:
keras/src/ops/operation.py-80-            new_e = e.__class__(
keras/src/ops/operation.py-81-                "Could not automatically infer the output shape / dtype of "
keras/src/ops/operation.py-82-                f"'{self.name}' (of type {self.__class__.__name__}). "
keras/src/ops/operation.py-83-                f"Either the `{self.__class__.__name__}.call()` method "
keras/src/ops/operation.py-84-                f"is incorrect, or you need to implement the "
keras/src/ops/operation.py-85-                f"`{self.__class__.__name__}.compute_output_spec() / "
keras/src/ops/operation.py-86-                "compute_output_shape()` method. "
keras/src/ops/operation.py-87-                f"Error encountered:\n\n{e}"
keras/src/ops/operation.py-88-            )
keras/src/ops/operation.py-89-            raise new_e.with_traceback(e.__traceback__) from None
keras/src/ops/operation.py-90-
keras/src/ops/operation.py-91-    def __new__(cls, *args, **kwargs):
keras/src/ops/operation.py-92-        """We override __new__ to saving serializable constructor arguments.
keras/src/ops/operation.py-93-
keras/src/ops/operation.py-94-        These arguments are used to auto-generate an object serialization
keras/src/ops/operation.py-95-        config, which enables user-created subclasses to be serializable
keras/src/ops/operation.py-96-        out of the box in most cases without forcing the user
keras/src/ops/operation.py-97-        to manually implement `get_config()`.
keras/src/ops/operation.py-98-        """
keras/src/ops/operation.py-99-        instance = super(Operation, cls).__new__(cls)
keras/src/ops/operation.py-100-
keras/src/ops/operation.py-101-        # Generate a config to be returned by default by `get_config()`.
--
keras/src/ops/function.py:99:    def compute_output_spec(self, inputs):
keras/src/ops/function.py-100-        self._assert_input_compatibility(inputs)
keras/src/ops/function.py-101-        # Check if input shapes are identical to ref input shapes,
keras/src/ops/function.py-102-        # if so take a shortcut.
keras/src/ops/function.py-103-        shortcut = True
keras/src/ops/function.py-104-        for x, x_ref in zip(tree.flatten(inputs), self._inputs):
keras/src/ops/function.py-105-            if x.shape != x_ref.shape:
keras/src/ops/function.py-106-                shortcut = False
keras/src/ops/function.py-107-                break
keras/src/ops/function.py-108-        if shortcut:
keras/src/ops/function.py-109-            return tree.map_structure(
keras/src/ops/function.py-110-                lambda x: KerasTensor(shape=x.shape, dtype=x.dtype),
keras/src/ops/function.py-111-                self._outputs_struct,
keras/src/ops/function.py-112-            )
keras/src/ops/function.py-113-        # No luck; take the long road through the graph.
keras/src/ops/function.py-114-        # Original Keras used a cache to avoid recomputing all this
keras/src/ops/function.py-115-        # when known input shapes where seen again. Perhaps a good
keras/src/ops/function.py-116-        # idea to bring that back.
keras/src/ops/function.py-117-        return self._run_through_graph(
keras/src/ops/function.py-118-            inputs, operation_fn=lambda op: op.compute_output_spec
keras/src/ops/function.py-119-        )
keras/src/ops/function.py-120-
keras/src/ops/function.py:121:    def compute_output_shape(self, input_shape):
keras/src/ops/function.py-122-        # Wrap `input_shape` into the structure of KerasTensor to utilize
keras/src/ops/function.py-123-        # `compute_output_spec`.
keras/src/ops/function.py-124-        input_shape_struct = tree.map_shape_structure(
keras/src/ops/function.py-125-            lambda x: KerasTensor(shape=x), input_shape
keras/src/ops/function.py-126-        )
keras/src/ops/function.py-127-        # Ensure that dtype and sparse settings are the same as self._inputs,
keras/src/ops/function.py-128-        # because we only care about the shape in this function.
keras/src/ops/function.py-129-        for x, x_ref in zip(tree.flatten(input_shape_struct), self._inputs):
keras/src/ops/function.py-130-            x._dtype = x_ref.dtype
keras/src/ops/function.py-131-            x._sparse = x_ref.sparse
keras/src/ops/function.py-132-        output_spec = self.compute_output_spec(input_shape_struct)
keras/src/ops/function.py-133-        return tree.map_structure(lambda x: x.shape, output_spec)
keras/src/ops/function.py-134-
keras/src/ops/function.py-135-    def call(self, inputs):
keras/src/ops/function.py-136-        """Computes output tensors for new inputs."""
keras/src/ops/function.py-137-        self._assert_input_compatibility(inputs)
keras/src/ops/function.py-138-        return self._run_through_graph(inputs, operation_fn=lambda op: op)
keras/src/ops/function.py-139-
keras/src/ops/function.py-140-    def _run_through_graph(self, inputs, operation_fn, call_fn=None):
keras/src/ops/function.py-141-        """Execute the graph.
keras/src/ops/function.py-142-
keras/src/ops/function.py-143-        At each node we compute outputs via
keras/src/ops/function.py-144-        `operation_fn(node.operation)(*args, **kwargs)`.
keras/src/ops/function.py-145-        """
keras/src/ops/function.py-146-        inputs = tree.flatten(inputs)

~~~

**Result 5**

~~~
exit code 0, 0.1s
import os
import warnings

import numpy as np
import pytest

from keras.src import applications
from keras.src import backend
from keras.src import layers
from keras.src import saving
from keras.src import testing
from keras.src.layers.core.input_layer import Input
from keras.src.layers.input_spec import InputSpec
from keras.src.models import Functional
from keras.src.models import Model
from keras.src.models import Sequential


class FunctionalTest(testing.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_basic_flow_multi_input(self):
        input_a = Input(shape=(3,), batch_size=2, name="input_a")
        input_b = Input(shape=(3,), batch_size=2, name="input_b")
        x = input_a + input_b
        x = layers.Dense(5)(x)
        outputs = layers.Dense(4)(x)
        model = Functional([input_a, input_b], outputs, name="basic")
        model.summary()

        self.assertEqual(model.name, "basic")
        self.assertIsInstance(model, Functional)
        self.assertIsInstance(model, Model)

        # Eager call
        in_val = [np.random.random((2, 3)), np.random.random((2, 3))]
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

        # Symbolic call
        input_a_2 = Input(shape=(3,), batch_size=2, name="input_a_2")
        input_b_2 = Input(shape=(3,), batch_size=2, name="input_b_2")
        in_val = [input_a_2, input_b_2]
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

    @pytest.mark.requires_trainable_backend
    def test_scalar_input(self):
        input_a = Input(shape=(3,), batch_size=2, name="input_a")
        input_b = Input(shape=(), batch_size=2, name="input_b")
        outputs = input_a + input_b[:, None]
        model = Functional([input_a, input_b], outputs)
        model.summary()

        in_val = [np.zeros((2, 3)), np.ones((2,))]
        out_val = model(in_val)
        self.assertAllClose(out_val, np.ones((2, 3)))

    @pytest.mark.requires_trainable_backend
    def test_mutable_state(self):
        inputs = Input(shape=(3,), batch_size=2, name="input")
        x = layers.Dense(5)(inputs)
        outputs = layers.Dense(5)(x)
        model = Functional(inputs, outputs)
        # Allow attaching state to a model that isn't directly part of the DAG.
        # Most useful for functional subclasses.
        model.extra_layer = layers.Dense(5)

    @pytest.mark.requires_trainable_backend
    def test_basic_flow_multi_output(self):
        inputs = Input(shape=(3,), batch_size=2, name="input")
        x = layers.Dense(5)(inputs)
        output_a = layers.Dense(4)(x)
        output_b = layers.Dense(5)(x)
        model = Functional(inputs, [output_a, output_b])

        # Eager call
        in_val = np.random.random((2, 3))
        out_val = model(in_val)
        self.assertIsInstance(out_val, list)
        self.assertEqual(len(out_val), 2)
        self.assertEqual(out_val[0].shape, (2, 4))
        self.assertEqual(out_val[1].shape, (2, 5))

        # Symbolic call
        out_val = model(Input(shape=(3,), batch_size=2))
        self.assertIsInstance(out_val, list)
        self.assertEqual(len(out_val), 2)
        self.assertEqual(out_val[0].shape, (2, 4))
        self.assertEqual(out_val[1].shape, (2, 5))

    @pytest.mark.requires_trainable_backend
    def test_basic_flow_dict_io(self):
        input_a = Input(shape=(3,), batch_size=2, name="a")
        input_b = Input(shape=(3,), batch_size=2, name="b")
        x = input_a + input_b
        x = layers.Dense(5)(x)
        outputs = layers.Dense(4)(x)

        with self.assertRaisesRegex(
            ValueError, "All `inputs` values must be KerasTensors"
        ):
            model = Functional({"a": "input_a", "b": input_b}, outputs)

        with self.assertRaisesRegex(
            ValueError, "All `outputs` values must be KerasTensors"
        ):
            model = Functional({"a": input_a, "b": input_b}, "outputs")

        model = Functional({"a": input_a, "b": input_b}, outputs)

        # Eager call
        in_val = {"a": np.random.random((2, 3)), "b": np.random.random((2, 3))}
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

        # Symbolic call
        input_a_2 = Input(shape=(3,), batch_size=2)
        input_b_2 = Input(shape=(3,), batch_size=2)
        in_val = {"a": input_a_2, "b": input_b_2}
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

    def test_basic_flow_as_a_submodel(self):
        # Build submodel
        submodel_inputs = Input([4])
        submodel_outputs = layers.Flatten()(submodel_inputs)
        submodel = Model(submodel_inputs, submodel_outputs)

        inputs = Input((None, 4))
        outputs = layers.TimeDistributed(submodel)(inputs)
        model = Model(inputs=inputs, outputs=outputs)

        x = np.random.random((2, 3, 4))
        y = model(x)
        self.assertEqual(y.shape, (2, 3, 4))

    @pytest.mark.requires_trainable_backend
    def test_named_input_dict_io(self):
        input_a = Input(shape=(3,), batch_size=2, name="a")
        x = layers.Dense(5)(input_a)
        outputs = layers.Dense(4)(x)

        model = Functional(input_a, outputs)

        # Eager call
        in_val = {"a": np.random.random((2, 3))}
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

        # Symbolic call
        input_a_2 = Input(shape=(3,), batch_size=2)
        in_val = {"a": input_a_2}
        out_val = model(in_val)
        self.assertEqual(out_val.shape, (2, 4))

    @pytest.mark.requires_trainable_backend
    def test_input_dict_with_extra_field(self):
        input_a = Input(shape=(3,), batch_size=2, name="a")
        x = input_a * 5
        outputs = x + 2

        model = Functional({"a": input_a}, outputs)

        # Eager call
        with warnings.catch_warnings():
            warnings.simplefilter("error")
            in_val = {
                "a": np.random.random((2, 3)),
                "b": np.random.r
...[4189 characters omitted]...
tch_size=2)
        outputs = layers.Dense(3)(inputs)
        model = Functional(inputs, outputs, trainable=False)
        self.run_class_serialization_test(model)

        # Test multi-io model
        input_a = Input(shape=(3,), batch_size=2, name="input_a")
        input_b = Input(shape=(3,), batch_size=2, name="input_b")
        xa = layers.Dense(5, name="middle_a")(input_a)
        xb = layers.Dense(5, name="middle_b")(input_b)
        output_a = layers.Dense(4, name="output_a")(xa)
        output_b = layers.Dense(4, name="output_b")(xb)
        model = Functional(
            [input_a, input_b], [output_a, output_b], name="func"
        )
        self.run_class_serialization_test(model)

        # Test model that includes floating ops
        input_a = Input(shape=(3,), batch_size=2, name="input_a")
        input_b = Input(shape=(3,), batch_size=2, name="input_b")
        x = input_a + input_b
        x = layers.Dense(5, name="middle")(x)
        output_a = layers.Dense(4, name="output_a")(x)
        output_b = layers.Dense(4, name="output_b")(x)
        model = Functional(
            [input_a, input_b], [output_a, output_b], name="func"
        )
        self.run_class_serialization_test(model)

        # Test model with dict i/o
        input_a = Input(shape=(3,), batch_size=2, name="a")
        input_b = Input(shape=(3,), batch_size=2, name="b")
        x = input_a + input_b
        x = layers.Dense(5)(x)
        outputs = layers.Dense(4)(x)
        model = Functional({"a": input_a, "b": input_b}, outputs)
        self.run_class_serialization_test(model)

    @pytest.mark.requires_trainable_backend
    def test_bad_input_spec(self):
        # Single input
        inputs = Input(shape=(4,))
        outputs = layers.Dense(2)(inputs)
        model = Functional(inputs, outputs)
        with self.assertRaisesRegex(
            ValueError, r"expected shape=\(None, 4\), found shape=\(2, 3\)"
        ):
            model(np.zeros((2, 3)))
        with self.assertRaisesRegex(ValueError, "expects 1 input"):
            model([np.zeros((2, 4)), np.zeros((2, 4))])

        # List input
        input_a = Input(shape=(4,), name="a")
        input_b = Input(shape=(4,), name="b")
        x = input_a + input_b
        outputs = layers.Dense(2)(x)
        model = Functional([input_a, input_b], outputs)
        with self.assertRaisesRegex(ValueError, "expects 2 input"):
            model(np.zeros((2, 3)))
        with self.assertRaisesRegex(
            ValueError, r"expected shape=\(None, 4\), found shape=\(2, 3\)"
        ):
            model([np.zeros((2, 3)), np.zeros((2, 4))])

        # Dict input
        model = Functional({"a": input_a, "b": input_b}, outputs)
        with self.assertRaisesRegex(ValueError, "expects 2 input"):
            model(np.zeros((2, 3)))
        with self.assertRaisesRegex(
            ValueError, r"expected shape=\(None, 4\), found shape=\(2, 3\)"
        ):
            model({"a": np.zeros((2, 3)), "b": np.zeros((2, 4))})

    @pytest.mark.requires_trainable_backend
    def test_manual_input_spec(self):
        inputs = Input(shape=(None, 3))
        outputs = layers.Dense(2)(inputs)
        model = Functional(inputs, outputs)
        model.input_spec = InputSpec(shape=(None, 4, 3))
        with self.assertRaisesRegex(
            ValueError,
            r"expected shape=\(None, 4, 3\), found shape=\(2, 3, 3\)",
        ):
            model(np.zeros((2, 3, 3)))
        model(np.zeros((2, 4, 3)))

    def test_functional_slicing(self):
        inputs = Input(shape=(None, 2), name="input")
        x1 = layers.Dense(3, name="dense1")(inputs)
        x2 = layers.Dense(4, name="dense2")(x1)
        outputs = layers.Dense(5, name="dense3")(x2)

        full_model = Functional(inputs, outputs, name="full_model")
        self.assertLen(full_model.layers, 4)

        partial_model_1 = Functional(x2, outputs, name="partial1")
        self.assertLen(partial_model_1.layers, 2)  # input_layer, dense3
        self.assertIsInstance(partial_model_1.layers[0], layers.InputLayer)
        self.assertEqual(partial_model_1.layers[1].name, "dense3")

        partial_model_2 = Functional(x1, x2, name="partial2")
        self.assertLen(partial_model_2.layers, 2)  # input_layer, dense2
        self.assertIsInstance(partial_model_2.layers[0], layers.InputLayer)
        self.assertEqual(partial_model_2.layers[1].name, "dense2")

        partial_model_3 = Functional(
            full_model.get_layer("dense2").input, outputs, name="partial3"
        )
        self.assertLen(partial_model_3.layers, 3)  # input_layer, dense2, dense3
        self.assertIsInstance(partial_model_3.layers[0], layers.InputLayer)
        self.assertEqual(partial_model_3.layers[1].name, "dense2")
        self.assertEqual(partial_model_3.layers[2].name, "dense3")

        partial_model_4 = Functional(
            full_model.get_layer("dense1").input,
            full_model.get_layer("dense2").output,
            name="partial4",
        )
        self.assertLen(partial_model_4.layers, 3)  # input_layer, dense1, dense2
        self.assertIsInstance(partial_model_4.layers[0], layers.InputLayer)
        self.assertEqual(partial_model_4.layers[1].name, "dense1")
        self.assertEqual(partial_model_4.layers[2].name, "dense2")

    def test_deeply_nested_model(self):
        i1, i2, i3 = Input((1,)), Input((2,)), Input((3,))
        o1, o2, o3 = (
            layers.Dense(1)(i1),
            layers.Dense(2)(i2),
            layers.Dense(3)(i3),
        )
        model = Model(
            {"1": i1, "others": {"2": i2, "3": i3}},
            {"1": o1, "others": {"2": o2, "3": o3}},
        )
        out_eager = model(
            {
                "1": np.ones((2, 1)),
                "others": {"2": np.ones((2, 2)), "3": np.ones((2, 3))},
            }
        )
        out_symbolic = model(
            {
                "1": Input((1,), batch_size=2),
                "others": {
                    "2": Input((2,), batch_size=2),
                    "3": Input((3,), batch_size=2),
                },
            }
        )
        for out in [out_eager, out_symbolic]:
            self.assertIsInstance(out, dict)
            self.assertEqual(set(out.keys()), {"1", "others"})
            self.assertEqual(out["1"].shape, (2, 1))
            self.assertIsInstance(out["others"], dict)
            self.assertEqual(set(out["others"].keys()), {"2", "3"})
            self.assertEqual(out["others"]["2"].shape, (2, 2))
            self.assertEqual(out["others"]["3"].shape, (2, 3))

        # Test serialization boundaries
        temp_filepath = os.path.join(self.get_temp_dir(), "deeply_nested.keras")
        model.save(temp_filepath)
        loaded_model = saving.load_model(temp_filepath)
        new_out_eager = loaded_model(
            {
                "1": np.ones((2, 1)),
                "others": {"2": np.ones((2, 2)), "3": np.ones((2, 3))},
            }
        )
        self.assertAllClose(out_eager["1"], new_out_eager["1"])
        self.assertAllClose(
            out_eager["others"]["2"], new_out_eager["others"]["2"]
        )
        self.assertAllClose(
            out_eager["others"]["3"], new_out_eager["others"]["3"]
        )

    def test_optional_inputs(self):
        class OptionalInputLayer(layers.Layer):
            def call(self, x, y=None):
                if y is not None:
                    return x + y
                return x

            def compute_output_shape(self, x_shape):
                return x_shape

        i1 = Input((2,))
        i2 = Input((2,), optional=True)
        outputs = OptionalInputLayer()(i1, i2)
        model = Model([i1, i2], outputs)

        # Eager test
        out = model([np.ones((2, 2)), None])
        self.assertAllClose(out, np.ones((2, 2)))
        # Note: it's not intended to work in symbolic mode (yet).

    def test_for_functional_in_sequential(self):
        # Test for a v3.4.1 regression.
        if backend.image_data_format() == "channels_first":
            image_size = (3, 100, 100)
        else:
            image_size = (100, 100, 3)
        base_model = applications.mobilenet.MobileNet(
            include_top=False, weights=None
        )
        model = Sequential()
        model.add(layers.Input(shape=image_size))
        model.add(base_model)
        model.add(layers.GlobalAveragePooling2D())
        model.add(layers.Dense(7, activation="softmax"))
        config = model.get_config()
        model = Sequential.from_config(config)

    def test_add_loss(self):
        # TODO
        pass
keras/src/models/functional_test.py:28:        model.summary()
keras/src/models/functional_test.py:52:        model.summary()
keras/src/models/functional_test.py:458:            def compute_output_shape(self, x_shape):
keras/src/models/sequential_test.py:22:        model.summary()
keras/src/models/sequential_test.py:100:        model.summary()
keras/src/models/sequential_test.py:108:        model.summary()
keras/src/models/sequential_test.py:163:        model.summary()
keras/src/models/sequential_test.py:175:        model.summary()
keras/src/models/sequential_test.py:219:        model.summary()
keras/src/models/sequential_test.py:290:    def test_compute_output_shape(self):
keras/src/models/sequential_test.py:292:        output_shape = layer.compute_output_shape((1, 2))
keras/src/layers/layer_test.py:19:        # Test that implementing compute_output_shape
keras/src/layers/layer_test.py:27:            def compute_output_shape(self, input_shape):
keras/src/layers/layer_test.py:40:            def compute_output_shape(self, input_shape):
keras/src/layers/layer_test.py:55:            def compute_output_shape(self, input_shape):
keras/src/layers/layer_test.py:70:            def compute_output_shape(self, input_shape):
keras/src/layers/layer_test.py:85:            def compute_output_shape(self, input_shape):
keras/src/layers/layer_test.py:111:            def compute_output_shape(self, input_shape):

~~~

#### 6. bash

~~~
cd /testbed; sed -n 98,170p keras/src/models/functional.py; sed -n 135,215p keras/src/models/sequential.py
~~~

**Result 6**

~~~
exit code 0, 0.2s
    def __new__(cls, *args, **kwargs):
        return typing.cast(Functional, super().__new__(cls))

    @tracking.no_automatic_dependency_tracking
    def __init__(self, inputs, outputs, name=None, **kwargs):
        if isinstance(inputs, dict):
            for k, v in inputs.items():
                if isinstance(v, backend.KerasTensor) and k != v.name:
                    warnings.warn(
                        "When providing `inputs` as a dict, all keys in the "
                        "dict must match the names of the corresponding "
                        f"tensors. Received key '{k}' mapping to value {v} "
                        f"which has name '{v.name}'. Change the tensor name to "
                        f"'{k}' (via `Input(..., name='{k}')`)"
                    )

        trainable = kwargs.pop("trainable", None)
        flat_inputs = tree.flatten(inputs)
        flat_outputs = tree.flatten(outputs)
        for x in flat_inputs:
            if not isinstance(x, backend.KerasTensor):
                raise ValueError(
                    "All `inputs` values must be KerasTensors. Received: "
                    f"inputs={inputs} including invalid value {x} of "
                    f"type {type(x)}"
                )
        for x in flat_outputs:
            if not isinstance(x, backend.KerasTensor):
                raise ValueError(
                    "All `outputs` values must be KerasTensors. Received: "
                    f"outputs={outputs} including invalid value {x} of "
                    f"type {type(x)}"
                )

        if not all(is_input_keras_tensor(t) for t in flat_inputs):
            inputs, outputs = clone_graph_nodes(inputs, outputs)

        Function.__init__(self, inputs, outputs, name=name, **kwargs)

        if trainable is not None:
            self.trainable = trainable

        self._layers = self.layers
        self.build(None)
        # We will convert directly (to the correct dtype per input).
        self._convert_input_args = False
        self._allow_non_tensor_positional_args = True
        output_layers = [x._keras_history[0] for x in self.outputs]
        self.output_names = [x.name for x in output_layers]

    def _lock_state(self):
        # Unlike other layers, we allow Functional state to be mutable after
        # build. E.g. to attach a layer to a model that is not part of the
        # functional DAG.
        pass

    def _obj_type(self):
        return "Functional"

    @property
    def layers(self):
        layers = []
        for operation in self._operations:
            if isinstance(operation, Layer):
                layers.append(operation)
        return layers

    def call(self, inputs, training=None, mask=None):
        # Add support for traning, masking
        inputs = self._standardize_inputs(inputs)
        if mask is None:
            masks = [None] * len(inputs)
        else:
        self.built = False
        self._functional = None
        if isinstance(self._layers[0], InputLayer) and len(self._layers) > 1:
            input_shape = self._layers[0].batch_shape
            self.build(input_shape)

    def _lock_state(self):
        # Unlike other layers, Sequential is mutable after build.
        pass

    def _obj_type(self):
        return "Sequential"

    def build(self, input_shape=None):
        if not isinstance(input_shape, (tuple, list)):
            # Do not attempt to build if the model does not have a single
            # input tensor.
            return
        if input_shape and not (
            isinstance(input_shape[0], int) or input_shape[0] is None
        ):
            # Do not attempt to build if the model does not have a single
            # input tensor.
            return
        if not self._layers:
            raise ValueError(
                f"Sequential model {self.name} cannot be built because it has "
                "no layers. Call `model.add(layer)`."
            )
        if isinstance(self._layers[0], InputLayer):
            if self._layers[0].batch_shape != input_shape:
                raise ValueError(
                    f"Sequential model '{self.name}' has already been "
                    "configured to use input shape "
                    f"{self._layers[0].batch_shape}. You cannot build it "
                    f"with input_shape {input_shape}"
                )
        else:
            dtype = self._layers[0].compute_dtype
            self._layers = [
                InputLayer(batch_shape=input_shape, dtype=dtype)
            ] + self._layers

        # Build functional model
        inputs = self._layers[0].output
        x = inputs
        for layer in self._layers[1:]:
            try:
                x = layer(x)
            except NotImplementedError:
                # Can happen if shape inference is not implemented.
                # TODO: consider reverting inbound nodes on layers processed.
                return
            except TypeError as e:
                signature = inspect.signature(layer.call)
                positional_args = [
                    param
                    for param in signature.parameters.values()
                    if param.default == inspect.Parameter.empty
                ]
                if len(positional_args) != 1:
                    raise ValueError(
                        "Layers added to a Sequential model "
                        "can only have a single positional argument, "
                        f"the input tensor. Layer {layer.__class__.__name__} "
                        f"has multiple positional arguments: {positional_args}"
                    )
                raise e
        outputs = x
        self._functional = Functional(inputs=inputs, outputs=outputs)
        self.built = True

    def call(self, inputs, training=None, mask=None):
        if self._functional:
            return self._functional.call(inputs, training=training, mask=mask)

        # Fallback: Just apply the layer sequence.
        # This typically happens if `inputs` is a nested struct.
        for layer in self.layers:
            # During each iteration, `inputs` are the inputs to `layer`, and
            # `outputs` are the outputs of `layer` applied to `inputs`. At the

~~~

#### 7. bash

~~~
cd /testbed; sed -n 215,300p keras/src/models/sequential.py;  sed -n 340,430p keras/src/models/model.py
~~~

**Result 7**

~~~
exit code 0, 0.1s
            # `outputs` are the outputs of `layer` applied to `inputs`. At the
            # end of each iteration `inputs` is set to `outputs` to prepare for
            # the next layer.
            kwargs = {}
            if layer._call_has_mask_arg:
                kwargs["mask"] = mask
            if layer._call_has_training_arg and training is not None:
                kwargs["training"] = training
            outputs = layer(inputs, **kwargs)
            inputs = outputs

            def _get_mask_from_keras_tensor(kt):
                return getattr(kt, "_keras_mask", None)

            mask = tree.map_structure(_get_mask_from_keras_tensor, outputs)
        return outputs

    @property
    def layers(self):
        # Historically, `sequential.layers` only returns layers that were added
        # via `add`, and omits the auto-generated `InputLayer` that comes at the
        # bottom of the stack.
        layers = self._layers
        if layers and isinstance(layers[0], InputLayer):
            return layers[1:]
        return layers[:]

    def compute_output_spec(self, inputs, training=None, mask=None):
        if self._functional:
            return self._functional.compute_output_spec(
                inputs, training=training, mask=mask
            )
        # Direct application
        for layer in self.layers:
            outputs = layer.compute_output_spec(
                inputs, training=training
            )  # Ignore mask
            inputs = outputs
        return outputs

    def compute_output_shape(self, input_shape):
        if self._functional:
            return self._functional.compute_output_shape(input_shape)
        # Direct application
        for layer in self.layers:
            output_shape = layer.compute_output_shape(input_shape)
            input_shape = output_shape
        return output_shape

    @property
    def input_shape(self):
        if self._functional:
            return self._functional.input_shape
        raise ValueError(
            f"Sequential model '{self.name}' has no defined input shape yet."
        )

    @property
    def output_shape(self):
        if self._functional:
            return self._functional.output_shape
        raise ValueError(
            f"Sequential model '{self.name}' has no defined output shape yet."
        )

    @property
    def inputs(self):
        if self._functional:
            return self._functional.inputs
        raise ValueError(
            f"Sequential model '{self.name}' has no defined inputs yet."
        )

    @property
    def outputs(self):
        if self._functional:
            return self._functional.outputs
        raise ValueError(
            f"Sequential model '{self.name}' has no defined outputs yet."
        )

    @property
    def input_dtype(self):
        # Sequential.__call__ will try to convert its inputs
        # to the dtype expected by its input layer, if any.
        layers = self._layers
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

        if not status:
            warnings.warn(
                f"Model '{self.name}' had a build config, but the model "
                "cannot be built automatically in "
                "`build_from_config(config)`. "
                "You should implement "
                "`def build_from_config(self, config)`, "

~~~

#### 8. bash

~~~
cd /testbed; sed -n 215,245p keras/src/layers/layer.py; sed -n 375,450p keras/src/layers/layer.py; sed -n 635,680p keras/src/export/export_lib.py; sed -n 90,120p keras/src/backend/tensorflow/layer.py; grep -rn "def output_shape" keras/src; grep -rn "build(None)" keras/src; grep -n "build_config" -r keras/src | head -30
~~~

**Result 8**

~~~
exit code 0, 0.3s
        # Wrap the user-provided build method in the build_decorator
        # to add name scope support and serialization support.
        obj = super().__new__(cls, *args, **kwargs)

        original_build_method = obj.build

        @wraps(original_build_method)
        def build_wrapper(*args, **kwargs):
            with obj._open_name_scope():
                obj._path = current_path()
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
                self.build(config["input_shape"])
            elif "shapes_dict" in config:
                self.build(**config["shapes_dict"])
            self.built = True

    def _obj_type(self):
        return "Layer"

    def add_variable(
        self,
        shape,
        initializer,
        dtype=None,
        trainable=True,
        autocast=True,
        regularizer=None,
        constraint=None,
        name=None,
    ):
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
        elif isinstance(structure, tuple):
            if all(isinstance(d, (int, type(None))) for d in structure):
                return tf.TensorSpec(
                    shape=(None,) + structure[1:], dtype=model.input_dtype
                )
            return tuple(make_tensor_spec(v) for v in structure)
        elif isinstance(structure, list):
            if all(isinstance(d, (int, type(None))) for d in structure):
                return tf.TensorSpec(
                    shape=[None] + structure[1:], dtype=model.input_dtype
                )
            return [make_tensor_spec(v) for v in structure]
        else:
            raise ValueError(
                f"Unsupported type {type(structure)} for {structure}"
            )

    return [make_tensor_spec(value) for value in shapes_dict.values()]


@keras_export("keras.layers.TFSMLayer")
class TFSMLayer(Layer):
    """Reload a Keras model/layer that was saved via SavedModel / ExportArchive.

            and getattr(self, "_functional", None) is not None
        ):
            inputs = self._functional.input
        elif isinstance(self, Functional):
            inputs = self.input

        if inputs is not None:
            input_signature = (
                tree.map_structure(
                    lambda x: tf.TensorSpec(x.shape, x.dtype), inputs
                ),
            )
        else:
            input_signature = tuple(
                tree.map_shape_structure(
                    lambda s: tf.TensorSpec(s, self.input_dtype), value
                )
                for value in self._build_shapes_dict.values()
            )

        @tf.function(input_signature=input_signature)
        def serving_default(inputs):
            return self(inputs)

        return serving_default
keras/src/models/functional.py:199:    def output_shape(self):
keras/src/models/sequential.py:273:    def output_shape(self):
keras/src/layers/attention/multi_head_attention.py:165:    def output_shape(self):
keras/src/models/functional.py:141:        self.build(None)
keras/src/metrics/confusion_metrics.py:1288:            self._build(None)
keras/src/layers/layer_test.py:730:                self.nested.build(None)
keras/src/layers/layer_test.py:736:        layer.build(None)
keras/src/layers/layer_test.py:759:        layer.build(None)
keras/src/layers/layer_test.py:1072:        layer.build(None)
keras/src/layers/layer_test.py:1276:        layer1.build(None)
keras/src/layers/layer_test.py:1280:        layer2.build(None)
/usr/bin/grep: keras/src/models/__pycache__/model.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/convolutional/__pycache__/base_conv.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/core/__pycache__/dense.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/core/__pycache__/einsum_dense.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/core/__pycache__/embedding.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/preprocessing/__pycache__/index_lookup.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/preprocessing/__pycache__/feature_space.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/preprocessing/__pycache__/normalization.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/layers/__pycache__/layer.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/saving/__pycache__/serialization_lib.cpython-39.pyc: binary file matches
keras/src/models/model.py:433:                "`def get_build_config(self)`. "
keras/src/layers/convolutional/base_conv.py:391:                    "`def get_build_config(self)`. "
keras/src/layers/core/dense.py:289:                    "`def get_build_config(self)`. "
keras/src/layers/core/embedding.py:274:                    "`def get_build_config(self)`. "
keras/src/layers/core/einsum_dense.py:349:                    "`def get_build_config(self)`. "
keras/src/layers/preprocessing/feature_space.py:769:    def get_build_config(self):
keras/src/layers/preprocessing/feature_space.py:771:            name: feature.preprocessor.get_build_config()
keras/src/layers/preprocessing/normalization.py:351:    def get_build_config(self):
keras/src/layers/preprocessing/index_lookup.py:536:    def get_build_config(self):
keras/src/layers/layer.py:395:    def get_build_config(self):
keras/src/layers/layer.py:1252:                    "`def get_build_config(self)`. "
keras/src/saving/serialization_lib.py:283:    if hasattr(obj, "get_build_config"):
keras/src/saving/serialization_lib.py:284:        build_config = obj.get_build_config()
keras/src/saving/serialization_lib.py:285:        if build_config is not None:
keras/src/saving/serialization_lib.py:286:            config["build_config"] = serialize_dict(build_config)
keras/src/saving/serialization_lib.py:728:        build_config = config.get("build_config", None)
keras/src/saving/serialization_lib.py:729:        if build_config and not instance.built:
keras/src/saving/serialization_lib.py:730:            instance.build_from_config(build_config)

~~~

#### 9. bash

~~~
cd /testbed; git log --oneline -6 -- keras/src/models/functional.py; git show c250afad3 --stat; git show c250afad3 -- keras/src/models keras/src/utils/summary_utils.py | head -300
~~~

**Result 9**

~~~
exit code 0, 0.2s
0be3e7845 Fix serialization bug.
bf607fffb Enable `Sequential` and `Functional` model to be used as a submodel (#19799)
7412791b7 Add support for optional Functional inputs.
8cb1829d1 Add support for arbitrary input/output structures in Functional models.
276776268 Pickle support for all saveables (#19592)
1937d487b Generate API (#19530)
commit c250afad33a58faff9e6012c8022065babf0b79d
Author: [author removed]
Date:   Tue Jun 18 00:12:17 2024 +0800

    Improve `Model.summary` (#19863)

 keras/src/utils/summary_utils.py      | 24 +++++++++++++++++++-----
 keras/src/utils/summary_utils_test.py | 34 ++++++++++++++++++++++++++++++++++
 2 files changed, 53 insertions(+), 5 deletions(-)
commit c250afad33a58faff9e6012c8022065babf0b79d
Author: [author removed]
Date:   Tue Jun 18 00:12:17 2024 +0800

    Improve `Model.summary` (#19863)

diff --git a/keras/src/utils/summary_utils.py b/keras/src/utils/summary_utils.py
index 94c82af7f..7fe10f776 100644
--- a/keras/src/utils/summary_utils.py
+++ b/keras/src/utils/summary_utils.py
@@ -76,17 +76,31 @@ def bold_text(x, color=None):


 def format_layer_shape(layer):
-    if not layer._inbound_nodes:
+    if not layer._inbound_nodes and not layer._build_shapes_dict:
         return "?"

     def format_shape(shape):
         highlighted = [highlight_number(x) for x in shape]
         return "(" + ", ".join(highlighted) + ")"

-    for i in range(len(layer._inbound_nodes)):
-        outputs = layer._inbound_nodes[i].output_tensors
-        output_shapes = tree.map_structure(
-            lambda x: format_shape(x.shape), outputs
+    # There are 2 approaches to get output shapes:
+    # 1. Using `layer._inbound_nodes`, which is possible if the model is a
+    # Sequential or Functional.
+    # 2. Using `layer._build_shapes_dict`, which is possible if users manually
+    # build the layer.
+    if len(layer._inbound_nodes) > 0:
+        for i in range(len(layer._inbound_nodes)):
+            outputs = layer._inbound_nodes[i].output_tensors
+            output_shapes = tree.map_structure(
+                lambda x: format_shape(x.shape), outputs
+            )
+    else:
+        try:
+            outputs = layer.compute_output_shape(**layer._build_shapes_dict)
+        except NotImplementedError:
+            return "?"
+        output_shapes = tree.map_shape_structure(
+            lambda x: format_shape(x), outputs
         )
     if len(output_shapes) == 1:
         return output_shapes[0]

~~~

**Solver note**

~~~
The crash is caused by Functional.__init__ calling build(None), leaving a functional sub-model with no recorded input shape, which summary() then passes to compute_output_shape. I'm writing the tests first.


~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils_test.py",
 "old": "        self.assertIn(\"?\", summary_content)  # unbuilt_dense\n        self.assertIn(\"Total params: 22\", summary_content)\n        self.assertIn(\"Trainable params: 22\", summary_content)\n        self.assertIn(\"Non-trainable params: 0\", summary_content)\n",
 "new": "        self.assertIn(\"?\", summary_content)  # unbuilt_dense\n        self.assertIn(\"Total params: 22\", summary_content)\n        self.assertIn(\"Trainable params: 22\", summary_content)\n        self.assertIn(\"Non-trainable params: 0\", summary_content)\n\n    def _get_summary(self, model, **kwargs):\n        content = []\n        summary_utils.print_summary(\n            model,\n            print_fn=lambda text, line_break=False: content.append(text),\n            line_length=120,\n            **kwargs,\n        )\n        return \"\\n\".join(content)\n\n    def _wrap(self, submodel):\n        class Wrapper(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.submodel = submodel\n\n            def call(self, inputs):\n                return self.submodel(inputs)\n\n        return Wrapper()\n\n    def test_print_model_summary_siamese_subclass(self):\n        # See https://github.com/keras-team/keras/issues/19961\n        def euclidean_distance(vects):\n            x, y = vects\n            sum_square = ops.sum(ops.square(x - y), axis=1, keepdims=True)\n            return ops.sqrt(ops.maximum(sum_square, backend.epsilon()))\n\n        class SiameseModel(models.Model):\n            def __init__(self):\n                super().__init__()\n                self.inputs = layers.Input((8, 8, 3))\n                self.input_1 = layers.Input((8, 8, 3), name=\"base_r\")\n                self.input_2 = layers.Input((8, 8, 3), name=\"base_l\")\n                x = layers.Conv2D(4, 3)(self.inputs)\n                x = layers.GlobalMaxPooling2D(data_format=\"channels_last\")(x)\n                self.base = models.Model(self.inputs, x)\n                self.dense_1 = layers.Dense(256, activation=\"relu\")\n                self.dense_2 = layers.Dense(32)\n                self.merge_layer = layers.Lambda(\n                    euclidean_distance, output_shape=(1,)\n                )\n                self.output_layer = layers.Dense(1, activation=\"sigmoid\")\n\n            def call(self, inputs):\n                head = self.base.output\n                x = self.dense_1(head)\n                x = self.dense_2(x)\n                embedding_network = models.Model(inputs, x)\n                tower_1 = embedding_network(self.input_1)\n                tower_2 = embedding_network(self.input_2)\n                merge = self.merge_layer([tower_1, tower_2])\n                output = self.output_layer(merge)\n                return models.Model(\n                    inputs=[self.input_1, self.input_2], outputs=output\n                )\n\n        model = SiameseModel()\n        model.compile(optimizer=\"adam\", loss=\"mse\")\n        summary = self._get_summary(model)\n        self.assertRegex(summary, r\"\\(Functional\\)[^\\n]*\\(None, \\d+\\)\")\n        self.assertRegex(summary, r\"\\(Dense\\)[^\\n]*\\?\")\n\n    def test_print_model_summary_functional_submodel(self):\n        inputs = layers.Input((2,))\n        submodel = models.Model(inputs, layers.Dense(3)(inputs))\n        model = self._wrap(submodel)\n\n        summary = self._get_summary(model)\n        self.assertRegex(summary, r\"\\(Functional\\)[^\\n]*\\(None, 3\\)\")\n        self.assertIn(\"Total params: 9\", summary)\n\n        summary = self._get_summary(model, expand_nested=True)\n        self.assertRegex(summary, r\"\\(Functional\\)[^\\n]*\\(None, 3\\)\")\n        self.assertRegex(summary, r\"\\(InputLayer\\)[^\\n]*\\(None, 2\\)\")\n        self.assertRegex(summary, r\"\\(Dense\\)[^\\n]*\\(None, 3\\)\")\n\n        # Same result once the model has been called.\n        model(np.zeros((4, 2)))\n        summary = self._get_summary(model)\n        self.assertRegex(summary, r\"\\(Functional\\)[^\\n]*\\(None, 3\\)\")\n\n    def test_print_model_summary_functional_submodel_structures(self):\n        a = layers.Input((2,), name=\"a\")\n        b = layers.Input((3,), name=\"b\")\n        x = layers.Dense(4)(a)\n        y = layers.Dense(5)(b)\n\n        for outputs in ([x, y], {\"x\": x, \"y\": y}):\n            model = self._wrap(models.Model({\"a\": a, \"b\": b}, outputs))\n            self.assertRegex(\n                self._get_summary(model),\n                r\"\\(Functional\\)[^\\n]*\\[\\(None, 4\\), \\(None, 5\\)\\]\",\n            )\n        for outputs in ([x], {\"x\": x}):\n            model = self._wrap(models.Model([a], outputs))\n            self.assertRegex(\n                self._get_summary(model), r\"\\(Functional\\)[^\\n]* \\(None, 4\\) \"\n            )\n\n    def test_print_model_summary_sequential_submodel(self):\n        # Known input shape.\n        model = self._wrap(\n            models.Sequential([layers.Input((2,)), layers.Dense(3)])\n        )\n        self.assertRegex(\n            self._get_summary(model), r\"\\(Sequential\\)[^\\n]*\\(None, 3\\)\"\n        )\n        # Unknown input shape.\n        model = self._wrap(models.Sequential([layers.Dense(3)]))\n        self.assertRegex(self._get_summary(model), r\"\\(Sequential\\)[^\\n]*\\?\")\n        model.submodel.build(None)\n        self.assertRegex(self._get_summary(model), r\"\\(Sequential\\)[^\\n]*\\?\")\n\n    def test_print_model_summary_layer_built_without_shape(self):\n        class MyLayer(layers.Layer):\n            def __init__(self, fixed):\n                super().__init__()\n                self.fixed = fixed\n\n            def build(self, input_shape):\n                self.w = self.add_weight(shape=(2, 2))\n\n            def call(self, x):\n                return ops.matmul(x, self.w)\n\n            def compute_output_shape(self, input_shape):\n                if self.fixed:\n                    return (None, 2)\n                return input_shape[:-1] + (2,)\n\n        for fixed, expected in ((True, r\"\\(None, 2\\)\"), (False, r\"\\?\")):\n            layer = MyLayer(fixed)\n            layer.build(None)\n            self.assertRegex(\n                self._get_summary(self._wrap(layer)),\n                r\"\\(MyLayer\\)[^\\n]*\" + expected,\n            )\n"
}
~~~

**Result 10**

~~~
Edited /testbed/keras/src/utils/summary_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils_test.py",
 "old": "from keras.src import layers\nfrom keras.src import models\nfrom keras.src import testing\n",
 "new": "from keras.src import backend\nfrom keras.src import layers\nfrom keras.src import models\nfrom keras.src import ops\nfrom keras.src import testing\n"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/utils/summary_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; python -m pytest -q keras/src/utils/summary_utils_test.py 2>&1 | grep -E "^E  |passed|failed|^FAILED"
~~~

**Result 12**

~~~
exit code 0, 7.0s
E               ValueError: Undefined shapes are not supported.
E               ValueError: Undefined shapes are not supported.
E       TypeError: 'NoneType' object is not subscriptable
E       TypeError: 'NoneType' object is not iterable
E               ValueError: Undefined shapes are not supported.
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_functional_submodel
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_functional_submodel_structures
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_layer_built_without_shape
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_sequential_submodel
FAILED keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_siamese_subclass
========================= 5 failed, 3 passed in 1.69s ==========================

~~~

**Assistant**

~~~
All five fail for the issue's reason. I don't have a source for the issue number I put in a test comment, so I'll remove it along with the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils_test.py",
 "old": "        # See https://github.com/keras-team/keras/issues/19961\n",
 "new": ""
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/utils/summary_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils.py",
 "old": "def format_layer_shape(layer):\n    if not",
 "new": "def format_layer_shape(layer):\n    from keras.src.models import Functional\n\n    if not"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/utils/summary_utils.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils.py",
 "old": "    # There are 2 approaches to get output shapes:\n    # 1. Using `layer._inbound_nodes`, which is possible if the model is a\n    # Sequential or Functional.\n    # 2. Using `layer._build_shapes_dict`, which is possible if users manually\n    # build the layer.",
 "new": "    # There are 3 approaches to get output shapes:\n    # 1. Using `layer._inbound_nodes`, which is possible if the model is a\n    # Sequential or Functional.\n    # 2. Using `layer.output_shape`, if the layer is itself a Functional model\n    # that was never called symbolically (e.g. it is an attribute of a\n    # subclassed model). Its output shapes are known from its own graph, while\n    # its `_build_shapes_dict` doesn't hold any shape.\n    # 3. Using `layer._build_shapes_dict`, which is possible if users manually\n    # build the layer."
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/utils/summary_utils.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/keras/src/utils/summary_utils.py",
 "old": "    else:\n        try:\n            outputs = layer.compute_output_shape(**layer._build_shapes_dict)\n        except NotImplementedError:\n            return \"?\"\n        output_shapes",
 "new": "    else:\n        if isinstance(layer, Functional):\n            outputs = layer.output_shape\n        else:\n            shapes_dict = layer._build_shapes_dict\n            try:\n                outputs = layer.compute_output_shape(**shapes_dict)\n            except NotImplementedError:\n                return \"?\"\n            except Exception:\n                # The layer was built without a shape, e.g. `build(None)`, and\n                # its output shape depends on it.\n                if any(shape is None for shape in shapes_dict.values()):\n                    return \"?\"\n                raise\n        output_shapes"
}
~~~

**Result 16**

~~~
Edited /testbed/keras/src/utils/summary_utils.py (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/utils/summary_utils_test.py keras/src/models keras/src/layers/layer_test.py 2>&1 | grep -E \"^E  |passed|failed|^FAILED\"\nfor b in jax; do KERAS_BACKEND=$b python -m pytest -q keras/src/utils/summary_utils_test.py 2>&1 | tail -4; done\npython /tmp/r.py 2>&1 | tail -40; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 29.0s
======================= 129 passed, 1 skipped in 13.76s ========================
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_sequential_submodel PASSED [ 87%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_siamese_subclass PASSED [100%]

============================== 8 passed in 2.51s ===============================
2026-12-23 12:29:13.779038: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:29:14.164074: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 12:29:16.802060: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
{'input_shape': None} 0
Model: "s"
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ efficientnetb0 (Functional)     │ (None, 1280)           │     4,049,571 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense (Dense)                   │ ?                      │   0 (unbuilt) │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ ?                      │   0 (unbuilt) │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ lambda (Lambda)                 │ ?                      │   0 (unbuilt) │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_2 (Dense)                 │ ?                      │   0 (unbuilt) │
└─────────────────────────────────┴────────────────────────┴───────────────┘
 Total params: 4,049,571 (15.45 MB)
 Trainable params: 4,007,548 (15.29 MB)
 Non-trainable params: 42,023 (164.16 KB)
 M keras/src/utils/summary_utils.py
 M keras/src/utils/summary_utils_test.py

~~~

**Assistant**

~~~
`model.summary()` no longer crashes with "Undefined shapes are not supported." on a model like the one in the issue. The new tests, the existing model tests and the layer tests pass on TensorFlow. The summary tests also pass on JAX.

**Cause:** when a functional model (here `EfficientNetB0`) is created, Keras builds it without an input shape. If you store it as an attribute of a subclassed model and never call it, `summary()` tried to work out its output shape from that missing input shape and raised the error.

**Fix (`format_layer_shape` in `keras/src/utils/summary_utils.py`):**
- **Functional sub-models:** the summary now uses the output shape the model already knows from its own graph. For the issue's model it shows `efficientnetb0 (Functional)` with `(None, 1280)`, and the layers that haven't been built yet show `?`.
- **Other layers built without a shape:** for example, a `Sequential` or custom layer after `build(None)` now shows `?` instead of crashing. If a layer can give its output shape anyway, that is still shown, and genuine errors for layers with known shapes are still raised.

I added tests to `summary_utils_test.py` for:
- a smaller version of the issue's Siamese model
- nested functional models, including several outputs and dict inputs/outputs
- `Sequential` sub-models
- layers built without a shape

**The issue's code also needs a change:** its `call()` builds and returns a new `keras.Model`, but it should return output tensors. The summary now prints, but training that class still won't work as written. The fix on the user's side is to build the embedding network in `__init__`, then in `call()` unpack the two inputs, run each through that network, and return `self.output_layer(self.merge_layer([tower_1, tower_2]))`.
~~~

Session completed.
