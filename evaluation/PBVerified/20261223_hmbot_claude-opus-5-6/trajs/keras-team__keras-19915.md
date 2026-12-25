# keras-team__keras-19915

Local evaluation result: resolved.

Submitted patch SHA-256: `15fa57115f80cd34b5361d547e244eb37f52866d0ded42b30a1b0fb6d7f57cc2`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat keras/src/export/export_lib.py; grep -rn "build_shapes_dict\|_build_shapes_dict\|get_build_config\|build_from_config" --include=*.py keras | grep -v "_test.py"
~~~

**Result 1**

~~~
exit code 0, 0.3s
f0bae9122 Update version number
208e70d30 Merge branch 'master' of github.com:keras-team/keras
c03e7b072 Skip sparse tests on GPU
"""Library for exporting inference-only Keras models/layers."""

import inspect
import itertools
import string

from absl import logging

from keras.src import backend
from keras.src import tree
from keras.src.api_export import keras_export
from keras.src.backend.common.stateless_scope import StatelessScope
from keras.src.layers import Layer
from keras.src.models import Functional
from keras.src.models import Sequential
from keras.src.utils import io_utils
from keras.src.utils.module_utils import tensorflow as tf


@keras_export("keras.export.ExportArchive")
class ExportArchive:
    """ExportArchive is used to write SavedModel artifacts (e.g. for inference).

    If you have a Keras model or layer that you want to export as SavedModel for
    serving (e.g. via TensorFlow-Serving), you can use `ExportArchive`
    to configure the different serving endpoints you need to make available,
    as well as their signatures. Simply instantiate an `ExportArchive`,
    use `track()` to register the layer(s) or model(s) to be used,
    then use the `add_endpoint()` method to register a new serving endpoint.
    When done, use the `write_out()` method to save the artifact.

    The resulting artifact is a SavedModel and can be reloaded via
    `tf.saved_model.load`.

    Examples:

    Here's how to export a model for inference.

    ```python
    export_archive = ExportArchive()
    export_archive.track(model)
    export_archive.add_endpoint(
        name="serve",
        fn=model.call,
        input_signature=[tf.TensorSpec(shape=(None, 3), dtype=tf.float32)],
    )
    export_archive.write_out("path/to/location")

    # Elsewhere, we can reload the artifact and serve it.
    # The endpoint we added is available as a method:
    serving_model = tf.saved_model.load("path/to/location")
    outputs = serving_model.serve(inputs)
    ```

    Here's how to export a model with one endpoint for inference and one
    endpoint for a training-mode forward pass (e.g. with dropout on).

    ```python
    export_archive = ExportArchive()
    export_archive.track(model)
    export_archive.add_endpoint(
        name="call_inference",
        fn=lambda x: model.call(x, training=False),
        input_signature=[tf.TensorSpec(shape=(None, 3), dtype=tf.float32)],
    )
    export_archive.add_endpoint(
        name="call_training",
        fn=lambda x: model.call(x, training=True),
        input_signature=[tf.TensorSpec(shape=(None, 3), dtype=tf.float32)],
    )
    export_archive.write_out("path/to/location")
    ```

    **Note on resource tracking:**

    `ExportArchive` is able to automatically track all `tf.Variables` used
    by its endpoints, so most of the time calling `.track(model)`
    is not strictly required. However, if your model uses lookup layers such
    as `IntegerLookup`, `StringLookup`, or `TextVectorization`,
    it will need to be tracked explicitly via `.track(model)`.

    Explicit tracking is also required if you need to be able to access
    the properties `variables`, `trainable_variables`, or
    `non_trainable_variables` on the revived archive.
    """

    def __init__(self):
        self._endpoint_names = []
        self._endpoint_signatures = {}
        self.tensorflow_version = tf.__version__

        self._tf_trackable = tf.__internal__.tracking.AutoTrackable()
        self._tf_trackable.variables = []
        self._tf_trackable.trainable_variables = []
        self._tf_trackable.non_trainable_variables = []

        if backend.backend() == "jax":
            self._backend_variables = []
            self._backend_trainable_variables = []
            self._backend_non_trainable_variables = []

        if backend.backend() not in ("tensorflow", "jax"):
            raise NotImplementedError(
                "The export API is only compatible with JAX and TF backends."
            )

    @property
    def variables(self):
        return self._tf_trackable.variables

    @property
    def trainable_variables(self):
        return self._tf_trackable.trainable_variables

    @property
    def non_trainable_variables(self):
        return self._tf_trackable.non_trainable_variables

    def track(self, resource):
        """Track the variables (and other assets) of a layer or model.

        By default, all variables used by an endpoint function
        are automatically tracked when you call `add_endpoint()`.
        However, non-variables assets such as lookup tables
        need to be tracked manually. Note that lookup tables
        used by built-in Keras layers
        (`TextVectorization`, `IntegerLookup`, `StringLookup`)
        are automatically tracked in `add_endpoint()`.

        Arguments:
            resource: A trackable TensorFlow resource.
        """
        if backend.backend() == "tensorflow" and not isinstance(
            resource, tf.__internal__.tracking.Trackable
        ):
            raise ValueError(
                "Invalid resource type. Expected an instance of a "
                "TensorFlow `Trackable` (such as a Keras `Layer` or `Model`). "
                f"Received instead an object of type '{type(resource)}'. "
                f"Object received: {resource}"
            )
        if backend.backend() == "jax" and not isinstance(
            resource, backend.jax.layer.JaxLayer
        ):
            raise ValueError(
                "Invalid resource type. Expected an instance of a "
                "JAX-based Keras `Layer` or `Model`. "
                f"Received instead an object of type '{type(resource)}'. "
                f"Object received: {resource}"
            )
        if isinstance(resource, Layer):
            if not resource.built:
                raise ValueError(
                    "The layer provided has not yet been built. "
                    "It must be built before export."
                )

        # Layers
...[22604 characters omitted]...
 (i.e. if you need the reloaded object to support a `training=True` argument
    in `__call__()`), make sure that the training-time call function is
    saved as a standalone endpoint in the artifact, and provide its name
    to the `TFSMLayer` via the `call_training_endpoint` argument.
    """

    def __init__(
        self,
        filepath,
        call_endpoint="serve",
        call_training_endpoint=None,
        trainable=True,
        name=None,
        dtype=None,
    ):
        if backend.backend() != "tensorflow":
            raise NotImplementedError(
                "The TFSMLayer is only currently supported with the "
                "TensorFlow backend."
            )

        # Initialize an empty layer, then add_weight() etc. as needed.
        super().__init__(trainable=trainable, name=name, dtype=dtype)

        self._reloaded_obj = tf.saved_model.load(filepath)

        self.filepath = filepath
        self.call_endpoint = call_endpoint
        self.call_training_endpoint = call_training_endpoint

        # Resolve the call function.
        if hasattr(self._reloaded_obj, call_endpoint):
            # Case 1: it's set as an attribute.
            self.call_endpoint_fn = getattr(self._reloaded_obj, call_endpoint)
        elif call_endpoint in self._reloaded_obj.signatures:
            # Case 2: it's listed in the `signatures` field.
            self.call_endpoint_fn = self._reloaded_obj.signatures[call_endpoint]
        else:
            raise ValueError(
                f"The endpoint '{call_endpoint}' "
                "is neither an attribute of the reloaded SavedModel, "
                "nor an entry in the `signatures` field of "
                "the reloaded SavedModel. Select another endpoint via "
                "the `call_endpoint` argument. Available endpoints for "
                "this SavedModel: "
                f"{list(self._reloaded_obj.signatures.keys())}"
            )

        # Resolving the training function.
        if call_training_endpoint:
            if hasattr(self._reloaded_obj, call_training_endpoint):
                self.call_training_endpoint_fn = getattr(
                    self._reloaded_obj, call_training_endpoint
                )
            elif call_training_endpoint in self._reloaded_obj.signatures:
                self.call_training_endpoint_fn = self._reloaded_obj.signatures[
                    call_training_endpoint
                ]
            else:
                raise ValueError(
                    f"The endpoint '{call_training_endpoint}' "
                    "is neither an attribute of the reloaded SavedModel, "
                    "nor an entry in the `signatures` field of "
                    "the reloaded SavedModel. Available endpoints for "
                    "this SavedModel: "
                    f"{list(self._reloaded_obj.signatures.keys())}"
                )

        # Add trainable and non-trainable weights from the call_endpoint_fn.
        all_fns = [self.call_endpoint_fn]
        if call_training_endpoint:
            all_fns.append(self.call_training_endpoint_fn)
        tvs, ntvs = _list_variables_used_by_fns(all_fns)
        for v in tvs:
            self._add_existing_weight(v)
        for v in ntvs:
            self._add_existing_weight(v)
        self.built = True

    def _add_existing_weight(self, weight):
        """Tracks an existing weight."""
        self._track_variable(weight)

    def call(self, inputs, training=False, **kwargs):
        if training:
            if self.call_training_endpoint:
                return self.call_training_endpoint_fn(inputs, **kwargs)
        return self.call_endpoint_fn(inputs, **kwargs)

    def get_config(self):
        base_config = super().get_config()
        config = {
            # Note: this is not intended to be portable.
            "filepath": self.filepath,
            "call_endpoint": self.call_endpoint,
            "call_training_endpoint": self.call_training_endpoint,
        }
        return {**base_config, **config}


def _make_tensor_spec(x):
    shape = (None,) + x.shape[1:]
    return tf.TensorSpec(shape, dtype=x.dtype, name=x.name)


def _print_signature(fn, name):
    concrete_fn = fn._list_all_concrete_functions()[0]
    pprinted_signature = concrete_fn.pretty_printed_signature(verbose=True)
    lines = pprinted_signature.split("\n")
    lines = [f"* Endpoint '{name}'"] + lines[1:]
    endpoint = "\n".join(lines)
    return endpoint


def _list_variables_used_by_fns(fns):
    trainable_variables = []
    non_trainable_variables = []
    trainable_variables_ids = set()
    non_trainable_variables_ids = set()
    for fn in fns:
        if hasattr(fn, "concrete_functions"):
            concrete_functions = fn.concrete_functions
        elif hasattr(fn, "get_concrete_function"):
            concrete_functions = [fn.get_concrete_function()]
        else:
            concrete_functions = [fn]
        for concrete_fn in concrete_functions:
            for v in concrete_fn.trainable_variables:
                if id(v) not in trainable_variables_ids:
                    trainable_variables.append(v)
                    trainable_variables_ids.add(id(v))

            for v in concrete_fn.variables:
                if (
                    id(v) not in trainable_variables_ids
                    and id(v) not in non_trainable_variables_ids
                ):
                    non_trainable_variables.append(v)
                    non_trainable_variables_ids.add(id(v))
    return trainable_variables, non_trainable_variables
keras/src/models/model.py:393:    def build_from_config(self, config):
keras/src/models/model.py:408:            self._build_shapes_dict = config
keras/src/models/model.py:420:            self._build_shapes_dict = config["shapes_dict"]
keras/src/models/model.py:426:                "`build_from_config(config)`. "
keras/src/models/model.py:428:                "`def build_from_config(self, config)`, "
keras/src/models/model.py:431:                "`def get_build_config(self)`. "
keras/src/models/model.py:432:                "The method `build_from_config()` is meant to "
keras/src/utils/summary_utils.py:79:    if not layer._inbound_nodes and not layer._build_shapes_dict:
keras/src/utils/summary_utils.py:89:    # 2. Using `layer._build_shapes_dict`, which is possible if users manually
keras/src/utils/summary_utils.py:99:            outputs = layer.compute_output_shape(**layer._build_shapes_dict)
keras/src/layers/convolutional/base_conv.py:386:                    "the `def build_from_config(self, config)` method "
keras/src/layers/convolutional/base_conv.py:391:                    "`def get_build_config(self)`. "
keras/src/layers/convolutional/base_conv.py:392:                    "The method `build_from_config()` is meant "
keras/src/layers/core/dense.py:284:                    "the `def build_from_config(self, config)` method "
keras/src/layers/core/dense.py:289:                    "`def get_build_config(self)`. "
keras/src/layers/core/dense.py:290:                    "The method `build_from_config()` is meant "
keras/src/layers/core/embedding.py:269:                    "the `def build_from_config(self, config)` method "
keras/src/layers/core/embedding.py:274:                    "`def get_build_config(self)`. "
keras/src/layers/core/embedding.py:275:                    "The method `build_from_config()` is meant "
keras/src/layers/core/einsum_dense.py:344:                    "the `def build_from_config(self, config)` method "
keras/src/layers/core/einsum_dense.py:349:                    "`def get_build_config(self)`. "
keras/src/layers/core/einsum_dense.py:350:                    "The method `build_from_config()` is meant "
keras/src/layers/preprocessing/feature_space.py:769:    def get_build_config(self):
keras/src/layers/preprocessing/feature_space.py:771:            name: feature.preprocessor.get_build_config()
keras/src/layers/preprocessing/feature_space.py:775:    def build_from_config(self, config):
keras/src/layers/preprocessing/feature_space.py:779:                preprocessor.build_from_config(config[name])
keras/src/layers/preprocessing/normalization.py:351:    def get_build_config(self):
keras/src/layers/preprocessing/normalization.py:355:    def build_from_config(self, config):
keras/src/layers/preprocessing/index_lookup.py:536:    def get_build_config(self):
keras/src/layers/preprocessing/index_lookup.py:539:    def build_from_config(self, config):
keras/src/layers/layer.py:228:            obj._build_shapes_dict = signature.bind(*args, **kwargs).arguments
keras/src/layers/layer.py:296:        self._build_shapes_dict = None
keras/src/layers/layer.py:395:    def get_build_config(self):
keras/src/layers/layer.py:399:        `build_from_config(config)` to create all states (e.g. Variables and
keras/src/layers/layer.py:411:        if self._build_shapes_dict is not None:
keras/src/layers/layer.py:412:            if len(self._build_shapes_dict) == 1:
keras/src/layers/layer.py:414:                    "input_shape": tuple(self._build_shapes_dict.values())[0],
keras/src/layers/layer.py:417:                return {"shapes_dict": self._build_shapes_dict}
keras/src/layers/layer.py:419:    def build_from_config(self, config):
keras/src/layers/layer.py:1244:                    "the `def build_from_config(self, config)` method "
keras/src/layers/layer.py:1249:                    "`def get_build_config(self)`. "
keras/src/layers/layer.py:1250:                    "The method `build_from_config()` is meant "
keras/src/export/export_lib.py:648:    shapes_dict = getattr(model, "_build_shapes_dict", None)
keras/src/saving/serialization_lib.py:283:    if hasattr(obj, "get_build_config"):
keras/src/saving/serialization_lib.py:284:        build_config = obj.get_build_config()
keras/src/saving/serialization_lib.py:730:            instance.build_from_config(build_config)
keras/src/backend/tensorflow/layer.py:104:            shapes_dict = self._build_shapes_dict

~~~

#### 2. bash

~~~
cd /testbed; cat keras/src/export/export_lib_test.py; git log --oneline -8 -- keras/src/export; cat ~/.keras/keras.json; python -c "import keras;print(keras.__file__)"
~~~

**Result 2**

~~~
exit code 0, 7.1s
"""Tests for inference-only model/layer exporting utilities."""

import os

import numpy as np
import pytest
import tensorflow as tf
from absl.testing import parameterized

from keras.src import backend
from keras.src import layers
from keras.src import models
from keras.src import ops
from keras.src import random
from keras.src import testing
from keras.src import tree
from keras.src import utils
from keras.src.export import export_lib
from keras.src.saving import saving_lib
from keras.src.testing.test_utils import named_product


class CustomModel(models.Model):
    def __init__(self, layer_list):
        super().__init__()
        self.layer_list = layer_list

    def call(self, input):
        output = input
        for layer in self.layer_list:
            output = layer(output)
        return output


def get_model(type="sequential", input_shape=(10,), layer_list=None):
    layer_list = layer_list or [
        layers.Dense(10, activation="relu"),
        layers.BatchNormalization(),
        layers.Dense(1, activation="sigmoid"),
    ]
    if type == "sequential":
        return models.Sequential(layer_list)
    elif type == "functional":
        input = output = tree.map_shape_structure(layers.Input, input_shape)
        for layer in layer_list:
            output = layer(output)
        return models.Model(inputs=input, outputs=output)
    elif type == "subclass":
        return CustomModel(layer_list)


@pytest.mark.skipif(
    backend.backend() not in ("tensorflow", "jax"),
    reason="Export only currently supports the TF and JAX backends.",
)
class ExportArchiveTest(testing.TestCase, parameterized.TestCase):
    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_standard_model_export(self, model_type):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model(model_type)
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.serve(ref_input))
        # Test with a different batch size
        revived_model.serve(tf.random.normal((6, 10)))

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_model_with_rng_export(self, model_type):

        class RandomLayer(layers.Layer):
            def __init__(self):
                super().__init__()
                self.seed_generator = backend.random.SeedGenerator()

            def call(self, inputs):
                return inputs + random.uniform(
                    ops.shape(inputs), seed=self.seed_generator
                )

        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model(model_type, layer_list=[RandomLayer()])
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertEqual(ref_output.shape, revived_model.serve(ref_input).shape)
        # Test with a different batch size
        input = tf.random.normal((6, 10))
        output1 = revived_model.serve(input)
        output2 = revived_model.serve(input)
        # Verify RNG seeding works and produces random outputs
        self.assertNotAllClose(output1, output2)

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_model_with_non_trainable_state_export(self, model_type):

        class StateLayer(layers.Layer):
            def __init__(self):
                super().__init__()
                self.counter = self.add_variable(
                    (), "zeros", "int32", trainable=False
                )

            def call(self, inputs):
                self.counter.assign_add(1)
                return ops.array(inputs), ops.array(self.counter.value)

        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model(model_type, layer_list=[StateLayer()])
        model(tf.random.normal((3, 10)))

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)

        # The non-trainable counter is expected to increment
        input = tf.random.normal((6, 10))
        output1, counter1 = revived_model.serve(input)
        self.assertAllClose(output1, input)
        self.assertAllClose(counter1, 2)
        output2, counter2 = revived_model.serve(input)
        self.assertAllClose(output2, input)
        self.assertAllClose(counter2, 3)

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_model_with_tf_data_layer(self, model_type):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model(model_type, layer_list=[layers.Rescaling(scale=2.0)])
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.serve(ref_input))
        # Test with a different batch size
        revived_model.serve(tf.random.normal((6, 10)))

    @parameterized.named_parameters(
        named_product(struct_type=["tuple", "array", "dict"])
    )
    def test_model_with_input_structure(self, struct_type):

        class TupleModel(models.Model):

            def call(self, inputs):
                x, y = inputs
                return ops.add(x, y)

        class ArrayModel(models.Model):

            def call(self, inputs):
                x = inputs[0]
                y = inputs[1]
                return ops.add(x, y)

        class DictModel(model
...[22860 characters omitted]...
t(temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertLen(revived_model.my_vars, 2)

    def test_export_model_errors(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        # Model has not been built
        model = models.Sequential([layers.Dense(2)])
        with self.assertRaisesRegex(ValueError, "It must be built"):
            export_lib.export_model(model, temp_filepath)

        # Subclassed model has not been called
        model = get_model("subclass")
        model.build((2, 10))
        with self.assertRaisesRegex(ValueError, "It must be called"):
            export_lib.export_model(model, temp_filepath)

    def test_export_archive_errors(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = models.Sequential([layers.Dense(2)])
        model(tf.random.normal((2, 3)))

        # Endpoint name reuse
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[tf.TensorSpec(shape=(None, 3), dtype=tf.float32)],
        )
        with self.assertRaisesRegex(ValueError, "already taken"):
            export_archive.add_endpoint(
                "call",
                model.__call__,
                input_signature=[
                    tf.TensorSpec(shape=(None, 3), dtype=tf.float32)
                ],
            )

        # Write out with no endpoints
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        with self.assertRaisesRegex(ValueError, "No endpoints have been set"):
            export_archive.write_out(temp_filepath)

        # Invalid object type
        with self.assertRaisesRegex(ValueError, "Invalid resource type"):
            export_archive = export_lib.ExportArchive()
            export_archive.track("model")

        # Set endpoint with no input signature
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        with self.assertRaisesRegex(
            ValueError, "you must provide an `input_signature`"
        ):
            export_archive.add_endpoint("call", model.__call__)

        # Set endpoint that has never been called
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)

        @tf.function()
        def my_endpoint(x):
            return model(x)

        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        with self.assertRaisesRegex(
            ValueError, "you must either provide a function"
        ):
            export_archive.add_endpoint("call", my_endpoint)

    def test_export_no_assets(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        # Case where there are legitimately no assets.
        model = models.Sequential([layers.Flatten()])
        model(tf.random.normal((2, 3)))
        export_archive = export_lib.ExportArchive()
        export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[tf.TensorSpec(shape=(None, 3), dtype=tf.float32)],
        )
        export_archive.write_out(temp_filepath)

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_model_export_method(self, model_type):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model(model_type)
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        model.export(temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.serve(ref_input))
        # Test with a different batch size
        revived_model.serve(tf.random.normal((6, 10)))


@pytest.mark.skipif(
    backend.backend() != "tensorflow",
    reason="TFSM Layer reloading is only for the TF backend.",
)
class TestTFSMLayer(testing.TestCase):
    def test_reloading_export_archive(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model()
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_lib.export_model(model, temp_filepath)
        reloaded_layer = export_lib.TFSMLayer(temp_filepath)
        self.assertAllClose(reloaded_layer(ref_input), ref_output, atol=1e-7)
        self.assertLen(reloaded_layer.weights, len(model.weights))
        self.assertLen(
            reloaded_layer.trainable_weights, len(model.trainable_weights)
        )
        self.assertLen(
            reloaded_layer.non_trainable_weights,
            len(model.non_trainable_weights),
        )

        # TODO(nkovela): Expand test coverage/debug fine-tuning and
        # non-trainable use cases here.

    def test_reloading_default_saved_model(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model()
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        tf.saved_model.save(model, temp_filepath)
        reloaded_layer = export_lib.TFSMLayer(
            temp_filepath, call_endpoint="serving_default"
        )
        # The output is a dict, due to the nature of SavedModel saving.
        new_output = reloaded_layer(ref_input)
        self.assertAllClose(
            new_output[list(new_output.keys())[0]],
            ref_output,
            atol=1e-7,
        )
        self.assertLen(reloaded_layer.weights, len(model.weights))
        self.assertLen(
            reloaded_layer.trainable_weights, len(model.trainable_weights)
        )
        self.assertLen(
            reloaded_layer.non_trainable_weights,
            len(model.non_trainable_weights),
        )

    def test_call_training(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        utils.set_random_seed(1337)
        model = models.Sequential(
            [
                layers.Input((10,)),
                layers.Dense(10),
                layers.Dropout(0.99999),
            ]
        )
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        export_archive.add_endpoint(
            name="call_inference",
            fn=lambda x: model(x, training=False),
            input_signature=[tf.TensorSpec(shape=(None, 10), dtype=tf.float32)],
        )
        export_archive.add_endpoint(
            name="call_training",
            fn=lambda x: model(x, training=True),
            input_signature=[tf.TensorSpec(shape=(None, 10), dtype=tf.float32)],
        )
        export_archive.write_out(temp_filepath)
        reloaded_layer = export_lib.TFSMLayer(
            temp_filepath,
            call_endpoint="call_inference",
            call_training_endpoint="call_training",
        )
        inference_output = reloaded_layer(
            tf.random.normal((1, 10)), training=False
        )
        training_output = reloaded_layer(
            tf.random.normal((1, 10)), training=True
        )
        self.assertAllClose(np.mean(training_output), 0.0, atol=1e-7)
        self.assertNotAllClose(np.mean(inference_output), 0.0, atol=1e-7)

    def test_serialization(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = get_model()
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_lib.export_model(model, temp_filepath)
        reloaded_layer = export_lib.TFSMLayer(temp_filepath)

        # Test reinstantiation from config
        config = reloaded_layer.get_config()
        rereloaded_layer = export_lib.TFSMLayer.from_config(config)
        self.assertAllClose(rereloaded_layer(ref_input), ref_output, atol=1e-7)

        # Test whole model saving with reloaded layer inside
        model = models.Sequential([reloaded_layer])
        temp_model_filepath = os.path.join(self.get_temp_dir(), "m.keras")
        model.save(temp_model_filepath, save_format="keras_v3")
        reloaded_model = saving_lib.load_model(
            temp_model_filepath,
            custom_objects={"TFSMLayer": export_lib.TFSMLayer},
        )
        self.assertAllClose(reloaded_model(ref_input), ref_output, atol=1e-7)

    def test_errors(self):
        # Test missing call endpoint
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = models.Sequential([layers.Input((2,)), layers.Dense(3)])
        export_lib.export_model(model, temp_filepath)
        with self.assertRaisesRegex(ValueError, "The endpoint 'wrong'"):
            export_lib.TFSMLayer(temp_filepath, call_endpoint="wrong")

        # Test missing call training endpoint
        with self.assertRaisesRegex(ValueError, "The endpoint 'wrong'"):
            export_lib.TFSMLayer(
                temp_filepath,
                call_endpoint="serve",
                call_training_endpoint="wrong",
            )
596d5ba42 Fix JAX export support of `TFDataLayer`. (#19902)
4f3fa0e06 Fix for JAX exported model not updating non-trainable variables. (#19901)
20bc26771 Fix export for subclass models with multiple inputs. (#19720)
d84c6ee3e Fix UpSampling2D TF issue
76118ac5a Fix bug in `model.export()` when inputs in a structure. (#19663)
1937d487b Generate API (#19530)
cat: /root/.keras/keras.json: No such file or directory
2026-12-23 12:14:04.148666: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:14:05.178903: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py

~~~

#### 3. bash

~~~
cd /testbed; sed -n 560,700p keras/src/export/export_lib.py; echo =====MODEL; sed -n 385,480p keras/src/models/model.py; echo ====LAYER; sed -n 205,300p keras/src/layers/layer.py; sed -n 340,445p keras/src/layers/layer.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
            jax2tf_kwargs = {}

        if "native_serialization" not in jax2tf_kwargs:
            jax2tf_kwargs["native_serialization"] = (
                self._check_device_compatible()
            )

        variables_shapes = self._to_polymorphic_shape(
            self._backend_variables, allow_none=False
        )
        if "polymorphic_shapes" in jax2tf_kwargs:
            input_shapes = jax2tf_kwargs["polymorphic_shapes"]
        else:
            input_shapes = self._to_polymorphic_shape(input_signature)
        jax2tf_kwargs["polymorphic_shapes"] = [variables_shapes] + input_shapes

        return jax2tf.convert(fn, **jax2tf_kwargs)

    def _to_polymorphic_shape(self, struct, allow_none=True):
        if allow_none:
            # Generates unique names: a, b, ... z, aa, ab, ... az, ba, ... zz
            # for unknown non-batch dims. Defined here to be scope per endpoint.
            dim_names = itertools.chain(
                string.ascii_lowercase,
                itertools.starmap(
                    lambda a, b: a + b,
                    itertools.product(string.ascii_lowercase, repeat=2),
                ),
            )

        def convert_shape(x):
            poly_shape = []
            for index, dim in enumerate(list(x.shape)):
                if dim is not None:
                    poly_shape.append(str(dim))
                elif not allow_none:
                    raise ValueError(
                        f"Illegal None dimension in {x} with shape {x.shape}"
                    )
                elif index == 0:
                    poly_shape.append("batch")
                else:
                    poly_shape.append(next(dim_names))
            return "(" + ", ".join(poly_shape) + ")"

        return tree.map_structure(convert_shape, struct)

    def _check_device_compatible(self):
        from jax import default_backend as jax_device

        if (
            jax_device() == "gpu"
            and len(tf.config.list_physical_devices("GPU")) == 0
        ):
            logging.warning(
                "JAX backend is using GPU for export, but installed "
                "TF package cannot access GPU, so reloading the model with "
                "the TF runtime in the same environment will not work. "
                "To use JAX-native serialization for high-performance export "
                "and serving, please install `tensorflow-gpu` and ensure "
                "CUDA version compatiblity between your JAX and TF "
                "installations."
            )
            return False
        else:
            return True


def export_model(model, filepath):
    export_archive = ExportArchive()
    export_archive.track(model)
    if isinstance(model, (Functional, Sequential)):
        input_signature = tree.map_structure(_make_tensor_spec, model.inputs)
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
    """Reload a Keras model/layer that was saved via SavedModel / ExportArchive.

    Arguments:
        filepath: `str` or `pathlib.Path` object. The path to the SavedModel.
        call_endpoint: Name of the endpoint to use as the `call()` method
            of the reloaded layer. If the SavedModel was created
            via `model.export()`,
            then the default endpoint name is `'serve'`. In other cases
            it may be named `'serving_default'`.

    Example:

    ```python
    model.export("path/to/artifact")
    reloaded_layer = TFSMLayer("path/to/artifact")
    outputs = reloaded_layer(inputs)
    ```

    The reloaded object can be used like a regular Keras layer, and supports
    training/fine-tuning of its trainable weights. Note that the reloaded
    object retains none of the internal structure or custom methods of the
    original object -- it's a brand new layer created around the saved
    function.

    **Limitations:**

    * Only call endpoints with a single `inputs` tensor argument
=====MODEL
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

...[515 characters omitted]...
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

====LAYER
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

        self._path = None  # Will be determined in `build_wrapper`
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
    def path(self):
        """The path of the layer.

        If the layer has not been built yet, it will be `None`.
        """
        return self._path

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

~~~

#### 4. bash

~~~
cd /testbed; cat keras/src/backend/tensorflow/layer.py; echo ====SUM; sed -n 70,130p keras/src/utils/summary_utils.py; echo ===SER; sed -n 270,300p keras/src/saving/serialization_lib.py; sed -n 715,740p keras/src/saving/serialization_lib.py; echo; sed -n 1215,1400p keras/src/layers/layer.py; grep -n "def map_shape_structure" -A25 keras/src/tree/*.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
import tensorflow as tf

from keras.src import tree
from keras.src.backend.tensorflow.trackable import KerasAutoTrackable
from keras.src.utils import tf_utils
from keras.src.utils import tracking


class TFLayer(KerasAutoTrackable):
    def __init__(self, *args, **kwargs):
        # Export-related attributes
        self._saved_model_inputs_spec = None
        self._saved_model_arg_spec = None
        self._tracked = []

    @tf.__internal__.tracking.no_automatic_dependency_tracking
    def _set_save_spec(self, inputs, args=None, kwargs=None):
        """Defines the save spec so that serialization can trace layer calls.

        The TensorSpecs of the call function `inputs`, `args`, and `kwargs` are
        saved into a tuple of `([inputs] + args, kwargs)`.

        Args:
          inputs: possibly nested inputs passed into the call function.
          args: a list of positional arguments passed into call.
          kwargs: a dictionary of keyword arguments passed into call.
        """
        if self._saved_model_inputs_spec is not None:
            return  # Already set.

        inputs_spec = tree.map_structure(tf_utils.get_tensor_spec, inputs)
        args_spec = tree.map_structure(tf_utils.get_tensor_spec, args or [])
        kwargs_spec = {}
        # Filter out non-tensor arguments from kwargs.
        for key, kwarg in kwargs.items():
            flat_kwarg = tree.flatten(kwarg)
            flat_specs = [tf_utils.get_tensor_spec(x) for x in flat_kwarg]
            if any(s is None for s in flat_specs):
                continue
            kwargs_spec[key] = tree.pack_sequence_as(kwarg, flat_specs)

        self._saved_model_inputs_spec = inputs_spec
        self._saved_model_arg_spec = (
            [inputs_spec] + list(args_spec),
            kwargs_spec,
        )

    def _trackable_children(self, save_type="checkpoint", **kwargs):
        if save_type == "savedmodel":
            # SavedModel needs to ignore the execution functions.
            train_function = getattr(self, "train_function", None)
            test_function = getattr(self, "test_function", None)
            predict_function = getattr(self, "predict_function", None)
            self.train_function = None
            self.test_function = None
            self.predict_function = None

        children = super()._trackable_children(save_type, **kwargs)

        if save_type == "savedmodel":
            self.train_function = train_function
            self.test_function = test_function
            self.predict_function = predict_function

            for tracked_attr in self._tracked:
                tracked_item = getattr(self, tracked_attr)
                if isinstance(tracked_item, tracking.TrackedList):
                    children[tracked_attr] = list(tracked_item)
                if isinstance(tracked_item, tracking.TrackedDict):
                    children[tracked_attr] = dict(tracked_item)
                if isinstance(tracked_item, tracking.TrackedSet):
                    children[tracked_attr] = list(tracked_item)

        return children

    @property
    def _default_save_signature(self):
        """For SavedModel support: returns the default serving signature."""

        from keras.src.models.functional import Functional
        from keras.src.models.model import Model
        from keras.src.models.sequential import Sequential

        if not isinstance(self, Model):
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
====SUM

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
...[3388 characters omitted]...
    if len(all_vars) == 0 and not self.built:
                raise ValueError(
                    f"Layer '{self.name}' was never built "
                    "and thus it doesn't have any variables. "
                    f"However the weights file lists {len(store.keys())} "
                    "variables for this layer.\n"
                    "In most cases, this error indicates that either:\n\n"
                    "1. The layer is owned by a parent layer that "
                    "implements a `build()` method, but calling the "
                    "parent's `build()` method did NOT create the state of "
                    f"the child layer '{self.name}'. A `build()` method "
                    "must create ALL state for the layer, including "
                    "the state of any children layers.\n\n"
                    "2. You need to implement "
                    "the `def build_from_config(self, config)` method "
                    f"on layer '{self.name}', to specify how to rebuild "
                    "it during loading. "
                    "In this case, you might also want to implement the "
                    "method that generates the build config at saving time, "
                    "`def get_build_config(self)`. "
                    "The method `build_from_config()` is meant "
                    "to create the state "
                    "of the layer (i.e. its variables) upon deserialization.",
                )
            raise ValueError(
                f"Layer '{self.name}' expected {len(all_vars)} variables, "
                "but received "
                f"{len(store.keys())} variables during loading. "
                f"Expected: {[v.name for v in all_vars]}"
            )
        for i, v in enumerate(all_vars):
            v.assign(store[f"{i}"])

    def _track_variable(self, variable):
        if variable.trainable:
            self._tracker.add_to_store("trainable_variables", variable)
        else:
            self._tracker.add_to_store("non_trainable_variables", variable)
        if not self.trainable:
            variable.trainable = False
        self._post_track_variable(variable)

    def _untrack_variable(self, variable):
        previous_lock_state = self._tracker.locked
        self._tracker.unlock()
        self._tracker.untrack(variable)
        if previous_lock_state is True:
            self._tracker.lock()
        self._post_untrack_variable(variable)

    def add_metric(self):
        # Permanently disabled
        raise NotImplementedError

    def count_params(self):
        """Count the total number of scalars composing the weights.

        Returns:
            An integer count.
        """
        if not self.built:
            raise ValueError(
                "You tried to call `count_params` "
                f"on layer '{self.name}', "
                "but the layer isn't built. "
                "You can build it manually via: "
                f"`layer.build(input_shape)`."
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

~~~

#### 5. bash

~~~
cd /testbed; sed -n 165,345p keras/src/export/export_lib_test.py; grep -rn "build_config\|_build_shapes_dict\|build_from_config" --include=*_test.py keras integration_tests
~~~

**Result 5**

~~~
exit code 1, 0.2s
                return ops.add(x, y)

        class DictModel(models.Model):

            def call(self, inputs):
                x = inputs["x"]
                y = inputs["y"]
                return ops.add(x, y)

        if struct_type == "tuple":
            model = TupleModel()
            ref_input = (tf.random.normal((3, 10)), tf.random.normal((3, 10)))
        elif struct_type == "array":
            model = ArrayModel()
            ref_input = [tf.random.normal((3, 10)), tf.random.normal((3, 10))]
        elif struct_type == "dict":
            model = DictModel()
            ref_input = {
                "x": tf.random.normal((3, 10)),
                "y": tf.random.normal((3, 10)),
            }

        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        ref_output = model(tree.map_structure(ops.convert_to_tensor, ref_input))

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.serve(ref_input))
        # Test with a different batch size
        bigger_input = tree.map_structure(
            lambda x: tf.concat([x, x], axis=0), ref_input
        )
        revived_model.serve(bigger_input)

    def test_model_with_multiple_inputs(self):

        class TwoInputsModel(models.Model):
            def call(self, x, y):
                return x + y

            def build(self, y_shape, x_shape):
                self.built = True

        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")
        model = TwoInputsModel()
        ref_input_x = tf.random.normal((3, 10))
        ref_input_y = tf.random.normal((3, 10))
        ref_output = model(ref_input_x, ref_input_y)

        export_lib.export_model(model, temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(
            ref_output, revived_model.serve(ref_input_x, ref_input_y)
        )
        # Test with a different batch size
        revived_model.serve(
            tf.random.normal((6, 10)), tf.random.normal((6, 10))
        )

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_low_level_model_export(self, model_type):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        model = get_model(model_type)
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        # Test variable tracking
        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        self.assertLen(export_archive.variables, 8)
        self.assertLen(export_archive.trainable_variables, 6)
        self.assertLen(export_archive.non_trainable_variables, 2)

        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[tf.TensorSpec(shape=(None, 10), dtype=tf.float32)],
        )
        export_archive.write_out(temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.call(ref_input))
        # Test with a different batch size
        revived_model.call(tf.random.normal((6, 10)))

    def test_low_level_model_export_with_alias(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        model = get_model()
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        fn = export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[tf.TensorSpec(shape=(None, 10), dtype=tf.float32)],
        )
        export_archive.write_out(
            temp_filepath,
            tf.saved_model.SaveOptions(function_aliases={"call_alias": fn}),
        )
        revived_model = tf.saved_model.load(
            temp_filepath,
            options=tf.saved_model.LoadOptions(
                experimental_load_function_aliases=True
            ),
        )
        self.assertAllClose(
            ref_output, revived_model.function_aliases["call_alias"](ref_input)
        )
        # Test with a different batch size
        revived_model.function_aliases["call_alias"](tf.random.normal((6, 10)))

    @parameterized.named_parameters(
        named_product(model_type=["sequential", "functional", "subclass"])
    )
    def test_low_level_model_export_with_dynamic_dims(self, model_type):

        class ReductionLayer(layers.Layer):
            def call(self, inputs):
                return ops.max(inputs, axis=1)

        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        model = get_model(
            model_type,
            input_shape=[(None,), (None,)],
            layer_list=[layers.Concatenate(), ReductionLayer()],
        )
        ref_input = [tf.random.normal((3, 8)), tf.random.normal((3, 6))]
        ref_output = model(ref_input)

        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[
                [
                    tf.TensorSpec(shape=(None, None), dtype=tf.float32),
                    tf.TensorSpec(shape=(None, None), dtype=tf.float32),
                ]
            ],
        )
        export_archive.write_out(temp_filepath)
        revived_model = tf.saved_model.load(temp_filepath)
        self.assertAllClose(ref_output, revived_model.call(ref_input))
        # Test with a different batch size
        revived_model.call([tf.random.normal((6, 8)), tf.random.normal((6, 6))])
        # Test with a different batch size and different dynamic sizes
        revived_model.call([tf.random.normal((6, 3)), tf.random.normal((6, 5))])

    @pytest.mark.skipif(
        backend.backend() != "jax",
        reason="This test is only for the JAX backend.",
    )
    def test_low_level_model_export_with_jax2tf_kwargs(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "exported_model")

        model = get_model()
        ref_input = tf.random.normal((3, 10))
        ref_output = model(ref_input)

        export_archive = export_lib.ExportArchive()
        export_archive.track(model)
        export_archive.add_endpoint(
            "call",
            model.__call__,
            input_signature=[tf.TensorSpec(shape=(None, 10), dtype=tf.float32)],
            jax2tf_kwargs={
                "native_serialization": True,
                "native_serialization_platforms": ("cpu", "tpu"),
            },
        )
        with self.assertRaisesRegex(

~~~

#### 6. bash

~~~
cd /testbed; sed -n 340,365p keras/src/layers/preprocessing/normalization.py; sed -n 530,545p keras/src/layers/preprocessing/index_lookup.py; sed -n 760,790p keras/src/layers/preprocessing/feature_space.py; sed -n 90,165p keras/src/models/sequential.py; grep -n "build" keras/src/models/functional.py; git show 20bc26771 --stat; git show 76118ac5a --stat
~~~

**Result 6**

~~~
exit code 0, 0.2s
                "mean": np.array(self.input_mean).tolist(),
                "variance": np.array(self.input_variance).tolist(),
            }
        )
        return config

    def load_own_variables(self, store):
        super().load_own_variables(store)
        # Ensure that we call finalize_state after variable loading.
        self.finalize_state()

    def get_build_config(self):
        if self._build_input_shape:
            return {"input_shape": self._build_input_shape}

    def build_from_config(self, config):
        if config:
            self.build(config["input_shape"])
            )
            self.idf_weights_const = self.idf_weights.value()

    def build(self):
        self.built = True

    def get_build_config(self):
        return {}

    def build_from_config(self, config):
        self.build()

    @property
    def compute_dtype(self):
        return self.vocabulary_dtype

            "crossing_dim": self.crossing_dim,
            "hashing_dim": self.hashing_dim,
            "num_discretization_bins": self.num_discretization_bins,
        }

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def get_build_config(self):
        return {
            name: feature.preprocessor.get_build_config()
            for name, feature in self.features.items()
        }

    def build_from_config(self, config):
        for name in config.keys():
            preprocessor = self.features[name].preprocessor
            if not preprocessor.built:
                preprocessor.build_from_config(config[name])
        self._is_adapted = True

    def save(self, filepath):
        """Save the `FeatureSpace` instance to a `.keras` file.

        You can reload it via `keras.models.load_model()`:

        ```python
        feature_space.save("featurespace.keras")
        reloaded_fs = keras.models.load_model("featurespace.keras")
        ```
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
18:from keras.src.ops.function import _build_map
141:        self.build(None)
150:        # build. E.g. to attach a layer to a model that is not part of the
188:    def build(self, input_shape):
442:        # and building the layer if needed.
706:    nodes, _ = _build_map(inputs, outputs)
commit 20bc26771ca64fe6874a6b856b812b71b1ed7f59
Author: [author removed]
Date:   Fri May 17 10:52:35 2024 -0700

    Fix export for subclass models with multiple inputs. (#19720)

    The export now supports subclasses of `Model` for which the `call` method takes more than one input argument. Note that it is required for the model class to implement a `build` method with a signature that matches the `call` method.

 keras/src/export/export_lib.py      | 18 ++++--------------
 keras/src/export/export_lib_test.py | 25 +++++++++++++++++++++++++
 2 files changed, 29 insertions(+), 14 deletions(-)
commit 76118ac5a8a244a5772eba588849d073020539d5
Author: [author removed]
Date:   Fri May 3 15:46:25 2024 -0700

    Fix bug in `model.export()` when inputs in a structure. (#19663)

    The code computing the `call` signature was not going through the structure correctly.
    `TrackedDict` and `_DictWrapper` do not play nice with `jax2tf`/JAX so we need to turn them to plain Python collections when using `_build_shapes_dict`.

    Also tweaked tracking in `Layer` class as the first attribute set was not tracked.

 keras/src/export/export_lib.py      | 27 +++++++++++++++-----
 keras/src/export/export_lib_test.py | 50 +++++++++++++++++++++++++++++++++++++
 keras/src/layers/layer.py           |  6 ++---
 3 files changed, 74 insertions(+), 9 deletions(-)

~~~

#### 7. bash

~~~
cd /testbed; grep -rn "_called\b" --include=*.py keras/src | grep -v "_super_called\|_test.py"; sed -n 275,300p keras/src/saving/serialization_lib.py; sed -n 715,740p keras/src/saving/serialization_lib.py; sed -n 393,424p keras/src/models/model.py; sed -n 225,384p keras/src/models/model.py | grep -n "def \|default" ; grep -n "def is_shape_tuple" -A8 -r keras/src; grep -n "_build_config\|build_config" -r keras/src/saving keras/src/legacy keras/src/models | head -40; pip list 2>/dev/null | grep -i "jax\|tensorflow\|torch\|optree\|dm-tree"; sed -n 150,190p keras/src/models/sequential.py; sed -n 180,195p keras/src/models/functional.py
~~~

**Result 7**

~~~
exit code 0, 0.6s
keras/src/trainers/trainer.py:986:    def _assert_compile_called(self, method_name=None):
keras/src/trainers/data_adapters/py_dataset_adapter.py:98:    def _warn_if_super_not_called(self):
keras/src/trainers/data_adapters/py_dataset_adapter.py:121:        self._warn_if_super_not_called()
keras/src/trainers/data_adapters/py_dataset_adapter.py:130:        self._warn_if_super_not_called()
keras/src/trainers/data_adapters/py_dataset_adapter.py:139:        self._warn_if_super_not_called()
keras/src/layers/layer.py:275:        self._called = False
keras/src/layers/layer.py:761:        self._called = True
keras/src/export/export_lib.py:638:        if not input_signature or not model._called:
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
        "registered_name": registered_name,
    }
    get_build_and_compile_config(obj, config)
    record_object_after_serialization(obj, config)
    return config


def get_build_and_compile_config(obj, config):
    if hasattr(obj, "get_build_config"):
        build_config = obj.get_build_config()
        if build_config is not None:
            config["build_config"] = serialize_dict(build_config)
    if hasattr(obj, "get_compile_config"):
        compile_config = obj.get_compile_config()
        if compile_config is not None:
            config["compile_config"] = serialize_dict(compile_config)
    return


def serialize_with_public_class(cls, inner_config=None):
    """Serializes classes from public Keras API or object registration.

    Called to check and retrieve the config of any class that has a public
    Keras API or has been registered as serializable via
    `keras.saving.register_keras_serializable()`.
    """
    safe_mode_scope = SafeModeScope(safe_mode)
    with custom_obj_scope, safe_mode_scope:
        try:
            instance = cls.from_config(inner_config)
        except TypeError as e:
            raise TypeError(
                f"{cls} could not be deserialized properly. Please"
                " ensure that components that are Python object"
                " instances (layers, models, etc.) returned by"
                " `get_config()` are explicitly deserialized in the"
                " model's `from_config()` method."
                f"\n\nconfig={config}.\n\nException encountered: {e}"
            )
        build_config = config.get("build_config", None)
        if build_config and not instance.built:
            instance.build_from_config(build_config)
            instance.built = True
        compile_config = config.get("compile_config", None)
        if compile_config:
            instance.compile_from_config(compile_config)
            instance.compiled = True

    if "shared_object_id" in config:
        record_object_after_deserialization(
            instance, config["shared_object_id"]
        )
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
11:            print_fn: Print function to use. By default, prints to `stdout`.
28:                By default `None` considers all layers of the model.
44:    def save(self, filepath, overwrite=True, zipped=True, **kwargs):
56:                archive (default), or as an unzipped directory.
88:    def save_weights(self, filepath, overwrite=True):
101:    def load_weights(self, filepath, skip_mismatch=False, **kwargs):
131:    def quantize(self, mode):
keras/src/tree/optree_impl.py:180:    def is_shape_tuple(x):
keras/src/tree/optree_impl.py-181-        return isinstance(x, (list, tuple)) and all(
keras/src/tree/optree_impl.py-182-            isinstance(e, (int, type(None))) for e in x
keras/src/tree/optree_impl.py-183-        )
keras/src/tree/optree_impl.py-184-
keras/src/tree/optree_impl.py-185-    if not callable(func):
keras/src/tree/optree_impl.py-186-        raise TypeError(f"`func` must be callable. Received: func={func}")
keras/src/tree/optree_impl.py-187-    return optree.tree_map(
keras/src/tree/optree_impl.py-188-        func,
--
keras/src/tree/dmtree_impl.py:136:def is_shape_tuple(x):
keras/src/tree/dmtree_impl.py-137-    if isinstance(x, (list, tuple)):
keras/src/tree/dmtree_impl.py-138-        if all(isinstance(e, (int, type(None))) for e in x):
keras/src/tree/dmtree_impl.py-139-            return True
keras/src/tree/dmtree_impl.py-140-    return False
keras/src/tree/dmtree_impl.py-141-
keras/src/tree/dmtree_impl.py-142-
keras/src/tree/dmtree_impl.py-143-def map_shape_structure(func, structure):
keras/src/tree/dmtree_impl.py-144-    if is_shape_tuple(structure):
--
keras/src/layers/layer.py:1676:def is_shape_tuple(s):
keras/src/layers/layer.py-1677-    return isinstance(s, (list, tuple)) and all(
keras/src/layers/layer.py-1678-        d is None or isinstance(d, int) for d in s
keras/src/layers/layer.py-1679-    )
keras/src/layers/layer.py-1680-
keras/src/layers/layer.py-1681-
keras/src/layers/layer.py-1682-def might_have_unbuilt_state(layer):
keras/src/layers/layer.py-1683-    return any(not lr.built for lr in layer._layers)
--
keras/src/testing/test_case.py:665:def is_shape_tuple(x):
keras/src/testing/test_case.py-666-    return isinstance(x, (list, tuple)) and all(
keras/src/testing/test_case.py-667-        isinstance(e, (int, type(None))) for e in x
keras/src/testing/test_case.py-668-    )
keras/src/testing/test_case.py-669-
keras/src/testing/test_case.py-670-
keras/src/testing/test_case.py-671-def map_shape_dtype_structure(fn, shape, dtype):
keras/src/testing/test_case.py-672-    """Variant of tree.map_structure that operates on shape tuples."""
keras/src/testing/test_case.py-673-    if is_shape_tuple(shape):
/usr/bin/grep: keras/src/saving/__pycache__/serialization_lib.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/src/models/__pycache__/model.cpython-39.pyc: binary file matches
keras/src/saving/serialization_lib.py:283:    if hasattr(obj, "get_build_config"):
keras/src/saving/serialization_lib.py:284:        build_config = obj.get_build_config()
keras/src/saving/serialization_lib.py:285:        if build_config is not None:
keras/src/saving/serialization_lib.py:286:            config["build_config"] = serialize_dict(build_config)
keras/src/saving/serialization_lib.py:728:        build_config = config.get("build_config", None)
keras/src/saving/serialization_lib.py:729:        if build_config and not instance.built:
keras/src/saving/serialization_lib.py:730:            instance.build_from_config(build_config)
keras/src/models/model.py:431:                "`def get_build_config(self)`. "
jax                     0.4.30
jaxlib                  0.4.30
optree                  0.17.0
tensorflow              2.20.0
torch                   2.8.0+cpu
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

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/r.py <<'E'\nimport sys, traceback, tempfile, os\nimport numpy as np, keras, tensorflow as tf\n@keras.saving.register_keras_serializable()\nclass M(keras.Model):\n    def __init__(s, **k):\n        super().__init__(**k); s.d=keras.layers.Dense(4)\n    def call(s,x): return s.d(x)\n@keras.saving.register_keras_serializable()\nclass B(M):\n    def build(s, input_shape): s.d.build(input_shape)\n@keras.saving.register_keras_serializable()\nclass T(M):\n    def call(s,x): a,b=x; return s.d(a+b)\n@keras.saving.register_keras_serializable()\nclass D(M):\n    def call(s,x): return s.d(x[\"a\"]+x[\"b\"])\n@keras.saving.register_keras_serializable()\nclass Two(M):\n    def call(s,x,y): return s.d(x+y)\n    def build(s,x_shape,y_shape): s.d.build(x_shape)\nx=np.ones((3,10),\"float32\")\ndef fn():\n    i=keras.Input((10,)); return keras.Model(i,keras.layers.Dense(4)(i))\ndef sq(): return keras.Sequential([keras.layers.Dense(4)])\nfor n,m,a in [(\"func\",fn(),(x,)),(\"seq\",sq(),(x,)),(\"sub\",M(),(x,)),(\"subbuild\",B(),(x,)),(\"tuple\",T(),((x,x),)),(\"list\",T(),([x,x],)),(\"dict\",D(),({\"a\":x,\"b\":x},)),(\"two\",Two(),(x,x))]:\n  for call in (False,True):\n    d=tempfile.mkdtemp()\n    try:\n        ref=m(*a); m.save(d+\"/m.keras\"); r=keras.models.load_model(d+\"/m.keras\")\n        sh=r._build_shapes_dict\n        if call: r(*a)\n        r.export(d+\"/e\")\n        o=tf.saved_model.load(d+\"/e\").serve(*a)\n        print(\"RES\",n,call,\"ok\",np.allclose(o,ref),dict(sh or {}))\n    except Exception as e:\n        print(\"RES\",n,call,type(e).__name__,str(e)[:150].replace(\"\\n\",\" \"), r._build_shapes_dict)\nE\nfor b in tensorflow jax; do echo == $b; KERAS_BACKEND=$b python /tmp/r.py 2>&1 | grep \"^RES\\|Error\"; done",
 "timeout_s": 600
}
~~~

**Result 8**

~~~
exit code 0, 8.9s
== tensorflow
RES func False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': None}
RES func True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': None}
RES seq False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES seq True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES sub False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES sub True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES subbuild False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES subbuild True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES tuple False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES tuple True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES list False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES list True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES dict False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES dict True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES two False TypeError can only concatenate tuple (not "list") to tuple {'x_shape': [3, 10], 'y_shape': [3, 10]}
RES two True TypeError can only concatenate tuple (not "list") to tuple {'x_shape': [3, 10], 'y_shape': [3, 10]}
== jax
RES func False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': None}
RES func True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': None}
RES seq False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES seq True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES sub False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES sub True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES subbuild False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES subbuild True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [3, 10]}
RES tuple False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES tuple True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES list False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES list True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': [[3, 10], [3, 10]]}
RES dict False TypeError can only concatenate tuple (not "list") to tuple {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES dict True TypeError can only concatenate tuple (not "list") to tuple {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES two False TypeError can only concatenate tuple (not "list") to tuple {'x_shape': [3, 10], 'y_shape': [3, 10]}
RES two True TypeError can only concatenate tuple (not "list") to tuple {'x_shape': [3, 10], 'y_shape': [3, 10]}

~~~

#### 9. bash

~~~
cd /testbed; grep -n "tuple" keras/src/saving/serialization_lib.py | head -30; sed -n 118,135p keras/src/saving/serialization_lib.py; grep -n "^def serialize_dict" -A4 keras/src/saving/serialization_lib.py; sed -n 745,765p keras/src/layers/layer.py; sed -n 385,425p keras/src/models/model.py; grep -n "build_config\|from_config" keras/src/models/model_test.py keras/src/saving/saving_lib_test.py | head -20
cat > /tmp/t.py <<'E'
import tensorflow as tf
m=tf.Module(); s=tf.TensorSpec((None,2))
m.f=tf.function(lambda x:x[0]+x[1],input_signature=[[s,s]])
tf.saved_model.save(m,"/tmp/mm"); r=tf.saved_model.load("/tmp/mm"); a=tf.ones((3,2))
for v in ([a,a],(a,a)):
    try: r.f(v); print("RES ok",type(v))
    except Exception as e: print("RES",type(v),str(e)[:300])
E
python /tmp/t.py 2>&1 | grep -A6 RES
~~~

**Result 9**

~~~
exit code 0, 3.5s
144:    if isinstance(obj, (list, tuple)):
146:        return tuple(config_arr) if isinstance(obj, tuple) else config_arr
518:    if isinstance(config, (list, tuple)):
670:        return obj._deserialize(tuple(inner_config))
    [
        "keras.saving.serialize_keras_object",
        "keras.utils.serialize_keras_object",
    ]
)
def serialize_keras_object(obj):
    """Retrieve the config dict by serializing the Keras object.

    `serialize_keras_object()` serializes a Keras object to a python dictionary
    that represents the object, and is a reciprocal function of
    `deserialize_keras_object()`. See `deserialize_keras_object()` for more
    information about the config format.

    Args:
        obj: the Keras object to serialize.

    Returns:
        A python dict that represents the object. The python dict can be
389:def serialize_dict(obj):
390-    return {key: serialize_keras_object(value) for key, value in obj.items()}
391-
392-
393-@keras_export(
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
keras/src/models/model_test.py:102:    def test_reviving_functional_from_config_custom_layer(self):
keras/src/models/model_test.py:116:        new_model = Model.from_config(
keras/src/saving/saving_lib_test.py:152:    def from_config(cls, config):
keras/src/saving/saving_lib_test.py:777:# `from_config()` for deserialization.
keras/src/saving/saving_lib_test.py:804:# in its `get_config`. Explicit deserialization in a `from_config` override
keras/src/saving/saving_lib_test.py:831:    def test_custom_object_without_from_config(self):
RES ok <class 'list'>
RES <class 'tuple'> Binding inputs to tf.function failed due to `Can not cast (<tf.Tensor: shape=(3, 2), dtype=float32, numpy=
array([[1., 1.],
       [1., 1.],
       [1., 1.]], dtype=float32)>, <tf.Tensor: shape=(3, 2), dtype=float32, numpy=
array([[1., 1.],
       [1., 1.],
       [1., 1.]], dtype=float32)>) to list

~~~

**Solver note**

~~~
Both backends reproduce every subclassed input form failing with the issue's error; the func/seq failures are from my script dropping the SavedModel reference, and the post-reload export would trip the _called check once shapes are fixed. Writing tests first.


~~~

#### 10. edit

~~~
{
 "path": "keras/src/export/export_lib_test.py",
 "old": "        # Test with a different batch size\n        revived_model.serve(tf.random.normal((6, 10)))\n\n\n@pytest.mark.skipif(\n    backend.backend() != \"tensorflow\",",
 "new": "        # Test with a different batch size\n        revived_model.serve(tf.random.normal((6, 10)))\n\n    def _save_and_reload(self, model, custom_objects=None):\n        temp_filepath = os.path.join(self.get_temp_dir(), \"model.keras\")\n        model.save(temp_filepath)\n        return saving_lib.load_model(\n            temp_filepath, custom_objects=custom_objects\n        )\n\n    @parameterized.named_parameters(\n        named_product(\n            model_type=[\"sequential\", \"functional\", \"subclass\", \"custom_build\"],\n            call_after_reload=[False, True],\n        )\n    )\n    def test_export_reloaded_model(self, model_type, call_after_reload):\n\n        class SubclassedModel(models.Model):\n            def __init__(self, **kwargs):\n                super().__init__(**kwargs)\n                self.dense = layers.Dense(4)\n\n            def call(self, inputs):\n                return self.dense(inputs)\n\n        class CustomBuildModel(SubclassedModel):\n            def build(self, input_shape):\n                self.dense.build(input_shape)\n\n        if model_type == \"subclass\":\n            model = SubclassedModel()\n        elif model_type == \"custom_build\":\n            model = CustomBuildModel()\n        else:\n            model = get_model(model_type)\n        ref_input = tf.random.normal((3, 10))\n        ref_output = model(ref_input)\n\n        reloaded_model = self._save_and_reload(\n            model,\n            {\n                \"SubclassedModel\": SubclassedModel,\n                \"CustomBuildModel\": CustomBuildModel,\n            },\n        )\n        if call_after_reload:\n            self.assertAllClose(ref_output, reloaded_model(ref_input))\n\n        temp_filepath = os.path.join(self.get_temp_dir(), \"exported_model\")\n        reloaded_model.export(temp_filepath)\n        revived_model = tf.saved_model.load(temp_filepath)\n        self.assertAllClose(ref_output, revived_model.serve(ref_input))\n        # Test with a different batch size\n        revived_model.serve(tf.random.normal((6, 10)))\n\n    @parameterized.named_parameters(\n        named_product(struct_type=[\"tuple\", \"array\", \"dict\"])\n    )\n    def test_export_reloaded_model_with_input_structure(self, struct_type):\n\n        class StructModel(models.Model):\n            def call(self, inputs):\n                x, y = tree.flatten(inputs)\n                return ops.add(x, y)\n\n        x, y = tf.random.normal((3, 10)), tf.random.normal((3, 10))\n        ref_input = {\n            \"tuple\": (x, y),\n            \"array\": [x, y],\n            \"dict\": {\"x\": x, \"y\": y},\n        }[struct_type]\n        model = StructModel()\n        ref_output = model(tree.map_structure(ops.convert_to_tensor, ref_input))\n        reloaded_model = self._save_and_reload(\n            model, {\"StructModel\": StructModel}\n        )\n\n        temp_filepath = os.path.join(self.get_temp_dir(), \"exported_model\")\n        reloaded_model.export(temp_filepath)\n        revived_model = tf.saved_model.load(temp_filepath)\n        # The `.keras` format is JSON-based: tuples are reloaded as lists.\n        if struct_type == \"tuple\":\n            ref_input = list(ref_input)\n        self.assertAllClose(ref_output, revived_model.serve(ref_input))\n        # Test with a different batch size\n        revived_model.serve(\n            tree.map_structure(lambda x: tf.concat([x, x], axis=0), ref_input)\n        )\n\n    def test_export_reloaded_model_with_multiple_inputs(self):\n\n        class TwoInputsModel(models.Model):\n            def call(self, x, y):\n                return x + y\n\n            def build(self, y_shape, x_shape):\n                self.built = True\n\n        model = TwoInputsModel()\n        ref_input_x = tf.random.normal((3, 10))\n        ref_input_y = tf.random.normal((3, 10))\n        ref_output = model(ref_input_x, ref_input_y)\n        reloaded_model = self._save_and_reload(\n            model, {\"TwoInputsModel\": TwoInputsModel}\n        )\n\n        temp_filepath = os.path.join(self.get_temp_dir(), \"exported_model\")\n        reloaded_model.export(temp_filepath)\n        revived_model = tf.saved_model.load(temp_filepath)\n        self.assertAllClose(\n            ref_output, revived_model.serve(ref_input_x, ref_input_y)\n        )\n        # Test with a different batch size\n        revived_model.serve(\n            tf.random.normal((6, 10)), tf.random.normal((6, 10))\n        )\n\n    def test_export_model_built_with_list_shape(self):\n        temp_filepath = os.path.join(self.get_temp_dir(), \"exported_model\")\n        model = get_model(\"subclass\")\n        model.build([None, 10])\n        ref_input = tf.random.normal((3, 10))\n        ref_output = model(ref_input)\n\n        model.export(temp_filepath)\n        revived_model = tf.saved_model.load(temp_filepath)\n        self.assertAllClose(ref_output, revived_model.serve(ref_input))\n\n    def test_export_reloaded_model_failed_build(self):\n\n        class FailingBuildModel(models.Model):\n            def call(self, inputs):\n                return inputs\n\n            def build(self, input_shape):\n                if isinstance(input_shape, list):\n                    raise ValueError(\"Cannot build\")\n                self.built = True\n\n        model = FailingBuildModel()\n        model(tf.random.normal((3, 10)))\n        reloaded_model = self._save_and_reload(\n            model, {\"FailingBuildModel\": FailingBuildModel}\n        )\n        # The model could not be rebuilt, so it still has to be called.\n        temp_filepath = os.path.join(self.get_temp_dir(), \"exported_model\")\n        with self.assertRaisesRegex(ValueError, \"It must be called\"):\n            reloaded_model.export(temp_filepath)\n\n\n@pytest.mark.skipif(\n    backend.backend() != \"tensorflow\","
}
~~~

**Result 10**

~~~
Edited keras/src/export/export_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b python -m pytest -q keras/src/export/export_lib_test.py 2>&1 | grep -v Warning | tail -30; done",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 40.1s
    return [make_tensor_spec(value) for value in shapes_dict.values()]
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

structure = [3, 10]

    def make_tensor_spec(structure):
        # We need to turn wrapper structures like TrackingDict or _DictWrapper
        # into plain Python structures because they don't work with jax2tf/JAX.
        if isinstance(structure, dict):
            return {k: make_tensor_spec(v) for k, v in structure.items()}
        if isinstance(structure, (list, tuple)):
            if all(isinstance(d, (int, type(None))) for d in structure):
                return tf.TensorSpec(
>                   shape=(None,) + structure[1:], dtype=model.input_dtype
                )
E               TypeError: can only concatenate tuple (not "list") to tuple

keras/src/export/export_lib.py:660: TypeError
=========================== short test summary info ============================
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_model_built_with_list_shape
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_custom_build_false
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_custom_build_true
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_failed_build
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_subclass_false
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_subclass_true
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_array
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_dict
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_tuple
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_multiple_inputs
=================== 10 failed, 45 passed, 4 skipped in 7.60s ===================
    return [make_tensor_spec(value) for value in shapes_dict.values()]
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

structure = [3, 10]

    def make_tensor_spec(structure):
        # We need to turn wrapper structures like TrackingDict or _DictWrapper
        # into plain Python structures because they don't work with jax2tf/JAX.
        if isinstance(structure, dict):
            return {k: make_tensor_spec(v) for k, v in structure.items()}
        if isinstance(structure, (list, tuple)):
            if all(isinstance(d, (int, type(None))) for d in structure):
                return tf.TensorSpec(
>                   shape=(None,) + structure[1:], dtype=model.input_dtype
                )
E               TypeError: can only concatenate tuple (not "list") to tuple

keras/src/export/export_lib.py:660: TypeError
=========================== short test summary info ============================
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_model_built_with_list_shape
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_custom_build_false
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_custom_build_true
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_failed_build
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_subclass_false
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_subclass_true
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_array
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_dict
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_input_structure_tuple
FAILED keras/src/export/export_lib_test.py::ExportArchiveTest::test_export_reloaded_model_with_multiple_inputs
================== 10 failed, 43 passed, 6 skipped in 20.95s ===================

~~~

**Assistant**

~~~
All ten fail with the issue's error. Now the source fix.
~~~

#### 12. edit

~~~
{
 "path": "keras/src/export/export_lib.py",
 "old": "                return tf.TensorSpec(\n                    shape=(None,) + structure[1:], dtype=model.input_dtype\n                )",
 "new": "                # Shapes may be lists, e.g. when the model was reloaded from a\n                # `.keras` file, since JSON doesn't have tuples.\n                return tf.TensorSpec(\n                    shape=(None,) + tuple(structure[1:]),\n                    dtype=model.input_dtype,\n                )"
}
~~~

**Result 12**

~~~
Edited keras/src/export/export_lib.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "keras/src/models/model.py",
 "old": "            self._build_shapes_dict = config[\"shapes_dict\"]\n\n        if not status:",
 "new": "            self._build_shapes_dict = config[\"shapes_dict\"]\n\n        if status:\n            # The state was fully recreated from the recorded input shapes, so\n            # the model can be used (e.g. exported) as if it had been called.\n            self._called = True\n        else:"
}
~~~

**Result 13**

~~~
Edited keras/src/models/model.py (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b python -m pytest -q keras/src/export keras/src/models keras/src/saving keras/src/layers/layer_test.py keras/src/utils/summary_utils_test.py 2>&1 | tail -8; KERAS_BACKEND=$b python /tmp/r.py 2>&1 | grep \"^RES [stldt]\"; done; git status --short; git diff keras/src/models keras/src/export/export_lib.py; git stash list",
 "timeout_s": 1800
}
~~~

**Result 14**

~~~
exit code 0, 132.5s
keras/src/layers/layer_test.py::LayerTest::test_trainable_setting PASSED [ 98%]
keras/src/layers/layer_test.py::LayerTest::test_training_arg_not_specified PASSED [ 98%]
keras/src/layers/layer_test.py::LayerTest::test_training_arg_value_resolution PASSED [ 98%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary0 PASSED [ 99%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary1 PASSED [ 99%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_custom_build PASSED [100%]

======================= 269 passed, 5 skipped in 45.46s ========================
RES seq False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES seq True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES sub False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES sub True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES subbuild False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES subbuild True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES tuple False TypeError Binding inputs to tf.function failed due to `Can not cast (array([[1., 1., 1., 1., 1., 1., 1., 1., 1., 1.],        [1., 1., 1., 1., 1., 1., 1., 1., 1. {'input_shape': [[3, 10], [3, 10]]}
RES tuple True TypeError Binding inputs to tf.function failed due to `Can not cast (array([[1., 1., 1., 1., 1., 1., 1., 1., 1., 1.],        [1., 1., 1., 1., 1., 1., 1., 1., 1. {'input_shape': [[3, 10], [3, 10]]}
RES list False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [[3, 10], [3, 10]]}
RES list True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [[3, 10], [3, 10]]}
RES dict False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES dict True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES two False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'x_shape': [3, 10], 'y_shape': [3, 10]}
RES two True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'x_shape': [3, 10], 'y_shape': [3, 10]}
keras/src/layers/layer_test.py::LayerTest::test_trainable_setting PASSED [ 98%]
keras/src/layers/layer_test.py::LayerTest::test_training_arg_not_specified PASSED [ 98%]
keras/src/layers/layer_test.py::LayerTest::test_training_arg_value_resolution PASSED [ 98%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary0 PASSED [ 99%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary1 PASSED [ 99%]
keras/src/utils/summary_utils_test.py::SummaryUtilsTest::test_print_model_summary_custom_build PASSED [100%]

======================= 267 passed, 7 skipped in 52.81s ========================
RES seq False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES seq True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': (3, 10)}
RES sub False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES sub True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES subbuild False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES subbuild True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [3, 10]}
RES tuple False TypeError Binding inputs to tf.function failed due to `Can not cast (array([[1., 1., 1., 1., 1., 1., 1., 1., 1., 1.],        [1., 1., 1., 1., 1., 1., 1., 1., 1. {'input_shape': [[3, 10], [3, 10]]}
RES tuple True TypeError Binding inputs to tf.function failed due to `Can not cast (array([[1., 1., 1., 1., 1., 1., 1., 1., 1., 1.],        [1., 1., 1., 1., 1., 1., 1., 1., 1. {'input_shape': [[3, 10], [3, 10]]}
RES list False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [[3, 10], [3, 10]]}
RES list True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': [[3, 10], [3, 10]]}
RES dict False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES dict True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'input_shape': {'a': [3, 10], 'b': [3, 10]}}
RES two False AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'x_shape': [3, 10], 'y_shape': [3, 10]}
RES two True AssertionError Called a function referencing variables which have been deleted. This likely means that function-local variables were created and not referenced elsew {'x_shape': [3, 10], 'y_shape': [3, 10]}
 M keras/src/export/export_lib.py
 M keras/src/export/export_lib_test.py
 M keras/src/models/model.py
diff --git a/keras/src/export/export_lib.py b/keras/src/export/export_lib.py
index 02714c55c..63fe467d0 100644
--- a/keras/src/export/export_lib.py
+++ b/keras/src/export/export_lib.py
@@ -656,8 +656,11 @@ def _get_input_signature(model):
             return {k: make_tensor_spec(v) for k, v in structure.items()}
         if isinstance(structure, (list, tuple)):
             if all(isinstance(d, (int, type(None))) for d in structure):
+                # Shapes may be lists, e.g. when the model was reloaded from a
+                # `.keras` file, since JSON doesn't have tuples.
                 return tf.TensorSpec(
-                    shape=(None,) + structure[1:], dtype=model.input_dtype
+                    shape=(None,) + tuple(structure[1:]),
+                    dtype=model.input_dtype,
                 )
             result = [make_tensor_spec(v) for v in structure]
             return tuple(result) if isinstance(structure, tuple) else result
diff --git a/keras/src/models/model.py b/keras/src/models/model.py
index 9211fc9f7..ae8f45c95 100644
--- a/keras/src/models/model.py
+++ b/keras/src/models/model.py
@@ -419,7 +419,11 @@ class Model(Trainer, base_trainer.Trainer, Layer):
                     status = False
             self._build_shapes_dict = config["shapes_dict"]

-        if not status:
+        if status:
+            # The state was fully recreated from the recorded input shapes, so
+            # the model can be used (e.g. exported) as if it had been called.
+            self._called = True
+        else:
             warnings.warn(
                 f"Model '{self.name}' had a build config, but the model "
                 "cannot be built automatically in "

~~~

**Assistant**

~~~
A subclassed model saved as `.keras` and reloaded can now be exported directly, on both the TensorFlow and JAX backends. The export, models, saving, layer and summary tests pass on both, including the new ones.

**Cause:** `.keras` files store their config as JSON, which has no tuples, so the recorded input shapes come back as lists. The export code joined them to a tuple and crashed. Only subclassed models were affected; Sequential and Functional models already exported fine after reloading.

**Changes:**
- **`keras/src/export/export_lib.py`:** the export signature now accepts shapes as lists or tuples. This covers single, list, tuple and dict inputs, multiple call arguments, and models built with `model.build([None, 10])`.
- **`keras/src/models/model.py`:** fixing the shapes alone would have led to a "must be called at least once before export" error when following the issue's steps. A model that is successfully rebuilt on reload now counts as called. If it can't be rebuilt, or was only built by hand and never called, you still get that error.

**Tests:** I added cases to `export_lib_test.py` for all of these input forms, exporting with and without calling the reloaded model first, and a model that can't be rebuilt. The ones for the reported bug failed with the issue's error before the fix.

**Remaining limitation:** if a model takes a tuple of tensors as its input, the `serve` endpoint exported after reloading expects a list (`serve([x, y])`) and rejects a tuple. The file doesn't record which one it was, so fixing that would mean changing the save format.
~~~

Session completed.
