# keras-team__keras-19844

Local evaluation result: resolved.

Submitted patch SHA-256: `b2d485bcb7afee5d9abedfe766ae639a0ca68272c63755abd05c8fe61581bd97`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat keras/src/initializers/__init__.py; ls keras/src/initializers keras/src/legacy keras/src/legacy/saving; cat keras/src/initializers/random_initializers.py | grep -n "class \|export" ; grep -rn "Orthogonal\|implementation" keras/src --include=*.py | grep -v "random_initializers.py" | head -60
~~~

**Result 1**

~~~
exit code 0, 0.3s
1c60668f6 Fix code style
a8aac9720 Make batch norm mask shape error more descriptive (#19829)
224de2892 Use `absl.testing.parameterized` for `tree_test.py`. (#19842)
import inspect

from keras.src.api_export import keras_export
from keras.src.initializers.constant_initializers import Constant
from keras.src.initializers.constant_initializers import Identity
from keras.src.initializers.constant_initializers import Ones
from keras.src.initializers.constant_initializers import Zeros
from keras.src.initializers.initializer import Initializer
from keras.src.initializers.random_initializers import GlorotNormal
from keras.src.initializers.random_initializers import GlorotUniform
from keras.src.initializers.random_initializers import HeNormal
from keras.src.initializers.random_initializers import HeUniform
from keras.src.initializers.random_initializers import LecunNormal
from keras.src.initializers.random_initializers import LecunUniform
from keras.src.initializers.random_initializers import OrthogonalInitializer
from keras.src.initializers.random_initializers import RandomNormal
from keras.src.initializers.random_initializers import RandomUniform
from keras.src.initializers.random_initializers import TruncatedNormal
from keras.src.initializers.random_initializers import VarianceScaling
from keras.src.saving import serialization_lib
from keras.src.utils.naming import to_snake_case

ALL_OBJECTS = {
    Initializer,
    Constant,
    Identity,
    Ones,
    Zeros,
    GlorotNormal,
    GlorotUniform,
    HeNormal,
    HeUniform,
    LecunNormal,
    LecunUniform,
    RandomNormal,
    TruncatedNormal,
    RandomUniform,
    VarianceScaling,
    OrthogonalInitializer,
}

ALL_OBJECTS_DICT = {cls.__name__: cls for cls in ALL_OBJECTS}
ALL_OBJECTS_DICT.update(
    {to_snake_case(cls.__name__): cls for cls in ALL_OBJECTS}
)
# Aliases
ALL_OBJECTS_DICT.update(
    {
        "uniform": RandomUniform,
        "normal": RandomNormal,
        "orthogonal": OrthogonalInitializer,
        "one": Ones,
        "zero": Zeros,
    }
)


@keras_export("keras.initializers.serialize")
def serialize(initializer):
    """Returns the initializer configuration as a Python dict."""
    return serialization_lib.serialize_keras_object(initializer)


@keras_export("keras.initializers.deserialize")
def deserialize(config, custom_objects=None):
    """Returns a Keras initializer object via its configuration."""
    return serialization_lib.deserialize_keras_object(
        config,
        module_objects=ALL_OBJECTS_DICT,
        custom_objects=custom_objects,
    )


@keras_export("keras.initializers.get")
def get(identifier):
    """Retrieves a Keras initializer object via an identifier.

    The `identifier` may be the string name of a initializers function or class
    (case-sensitively).

    >>> identifier = 'Ones'
    >>> keras.initializers.deserialize(identifier)
    <...keras.initializers.initializers.Ones...>

    You can also specify `config` of the initializer to this function by passing
    dict containing `class_name` and `config` as an identifier. Also note that
    the `class_name` must map to a `Initializer` class.

    >>> cfg = {'class_name': 'Ones', 'config': {}}
    >>> keras.initializers.deserialize(cfg)
    <...keras.initializers.initializers.Ones...>

    In the case that the `identifier` is a class, this method will return a new
    instance of the class by its constructor.

    Args:
        identifier: String or dict that contains the initializer name or
            configurations.

    Returns:
        Initializer instance base on the input identifier.
    """
    if identifier is None:
        return None
    if isinstance(identifier, dict):
        obj = deserialize(identifier)
    elif isinstance(identifier, str):
        config = {"class_name": str(identifier), "config": {}}
        obj = deserialize(config)
    else:
        obj = identifier

    if callable(obj):
        if inspect.isclass(obj):
            obj = obj()
        return obj
    else:
        raise ValueError(
            f"Could not interpret initializer identifier: {identifier}"
        )
keras/src/initializers:
__init__.py
constant_initializers.py
constant_initializers_test.py
initializer.py
random_initializers.py
random_initializers_test.py

keras/src/legacy:
__init__.py
backend.py
layers.py
losses.py
preprocessing
saving

keras/src/legacy/saving:
__init__.py
json_utils.py
json_utils_test.py
legacy_h5_format.py
legacy_h5_format_test.py
saving_options.py
saving_utils.py
serialization.py
4:from keras.src.api_export import keras_export
10:@keras_export(
16:class RandomNormal(Initializer):
67:@keras_export(
73:class TruncatedNormal(Initializer):
127:@keras_export(
133:class RandomUniform(Initializer):
188:@keras_export(
194:class VarianceScaling(Initializer):
308:@keras_export(
314:class GlorotUniform(VarianceScaling):
357:@keras_export(
363:class GlorotNormal(VarianceScaling):
410:@keras_export(
416:class LecunNormal(VarianceScaling):
463:@keras_export(
469:class LecunUniform(VarianceScaling):
512:@keras_export(["keras.initializers.HeNormal", "keras.initializers.he_normal"])
513:class HeNormal(VarianceScaling):
556:@keras_export(["keras.initializers.HeUniform", "keras.initializers.he_uniform"])
557:class HeUniform(VarianceScaling):
628:@keras_export(
635:class OrthogonalInitializer(Initializer):
keras/src/metrics/regression_metrics.py:358:# Adapted from TF-Addons implementation (RSquare class).
keras/src/metrics/metrics_utils.py:147:    # In the implementation, we use ops.ceil() - 1 to achieve this.
keras/src/metrics/metrics_utils.py:158:    This implementation exhibits a run time and space complexity of O(T + N),
keras/src/metrics/metrics_utils.py:160:    Metrics that rely on standard implementation instead exhibit a complexity of
keras/src/metrics/metric.py:54:    Example subclass implementation:
keras/src/ops/image_test.py:315:    # SciPy's implementation of map_coordinates handles boundaries incorrectly,
keras/src/ops/core.py:63:    implementation:
keras/src/ops/core.py:334:    The semantics of `switch` are given roughly by this Python implementation:
keras/src/ops/core.py:395:    """While loop implementation.
keras/src/ops/core.py:492:    """For loop implementation.
keras/src/ops/math_test.py:19:    # pure numpy version of stft that matches librosa's implementation
keras/src/ops/math_test.py:65:    # pure numpy version of istft that matches librosa's implementation
keras/src/ops/math_test.py:760:            # these backends have different implementation for the boundary of
keras/src/ops/math_test.py:789:            # these backends have different implementation for the boundary of
keras/src/trainers/trainer.py:314:        del x  # The default implementation does not use `x`.
keras/src/trainers/trainer.py:411:        del x  # The default implementation does not use `x`.
keras/src/initializers/__init__.py:15:from keras.src.initializers.random_initializers import OrthogonalInitializer
keras/src/initializers/__init__.py:39:    OrthogonalInitializer,
keras/src/initializers/__init__.py:51:        "orthogonal": OrthogonalInitializer,
keras/src/initializers/random_initializers_test.py:130:        initializer = initializers.OrthogonalInitializer(gain=gain, seed=seed)
keras/src/layers/normalization/layer_normalization.py:63:    Note that other implementations of layer normalization may choose to define
keras/src/layers/normalization/layer_normalization.py:69:    So, this Layer Normalization implementation will not match a Group
keras/src/layers/rnn/conv_lstm3d.py:118:        (the current implementation does not include the feedback loop on the
keras/src/layers/rnn/rnn.py:34:            or other values based on the cell's implementation.
keras/src/layers/rnn/gru.py:112:        implementation = kwargs.pop("implementation", 2)
keras/src/layers/rnn/gru.py:114:        self.implementation = implementation
keras/src/layers/rnn/gru.py:201:        if self.implementation == 1:
keras/src/layers/rnn/gru.py:335:    will choose different implementations (cuDNN-based or backend-native)
keras/src/layers/rnn/gru.py:338:    (see below for details), the layer will use a fast cuDNN implementation
keras/src/layers/rnn/gru.py:341:    The requirements to use the cuDNN implementation are:
keras/src/layers/rnn/gru.py:352:    There are two variants of the GRU implementation. The default one is based
keras/src/layers/rnn/gru.py:434:        use_cudnn: Whether to use a cuDNN-backed implementation. `"auto"` will
keras/src/layers/rnn/gru.py:436:            default implementation if not.
keras/src/layers/rnn/gru.py:553:                    # implementation of the inner GRU loop. In the case of
keras/src/layers/rnn/gru.py:582:                "to a non-cuDNN implementation."
keras/src/layers/rnn/gru_test.py:41:    def test_correctness(self, implementation):
keras/src/layers/rnn/conv_lstm2d.py:119:        (the current implementation does not include the feedback loop on the
keras/src/layers/rnn/lstm_test.py:41:    def test_correctness(self, implementation):
keras/src/layers/rnn/lstm_test.py:48:            implementation=implementation,
keras/src/layers/rnn/lstm_test.py:68:            implementation=implementation,
keras/src/layers/rnn/lstm_test.py:88:            implementation=implementation,
keras/src/layers/rnn/lstm_test.py:108:            implementation=implementation,
keras/src/layers/rnn/lstm_test.py:128:            implementation=implementation,
keras/src/layers/rnn/conv_lstm1d.py:119:        (the current implementation does not include the feedback loop on the
keras/src/layers/rnn/lstm.py:114:        implementation = kwargs.pop("implementation", 2)
keras/src/layers/rnn/lstm.py:141:        self.implementation = implementation
keras/src/layers/rnn/lstm.py:239:        if self.implementation == 1:
keras/src/layers/rnn/lstm.py:323:    will choose different implementations (cuDNN-based or backend-native)
keras/src/layers/rnn/lstm.py:326:    (see below for details), the layer will use a fast cuDNN implementation
keras/src/layers/rnn/lstm.py:328:    The requirements to use the cuDNN implementation are:
keras/src/layers/rnn/lstm.py:415:        use_cudnn: Whether to use a cuDNN-backed implementation. `"auto"` will
keras/src/layers/rnn/lstm.py:417:            default implementation if not.
keras/src/layers/rnn/lstm.py:484:            implementation=kwargs.pop("implementation", 2),
keras/src/layers/rnn/lstm.py:534:                    # implementation of the inner LSTM loop. In the case of
keras/src/layers/rnn/lstm.py:563:                "to a non-cuDNN implementation."
keras/src/layers/rnn/conv_lstm.py:378:    """Abstract N-D Convolutional LSTM layer (used as implementation base).
keras/src/layers/convolutional/base_conv.py:17:    """Abstract N-D convolution layer (private, used as implementation base).
keras/src/layers/merging/base_merge.py:271:        # Default implementation does an OR between the masks, which works
keras/src/layers/attention/multi_head_attention.py:23:    This is an implementation of multi-headed attention as described in the
keras/src/layers/attention/multi_head_attention.py:393:        customized attention implementation.

~~~

#### 2. bash

~~~
cd /testbed; cat keras/src/legacy/saving/legacy_h5_format.py | head -200; cat keras/src/legacy/saving/saving_utils.py keras/src/legacy/saving/legacy_h5_format_test.py
~~~

**Result 2**

~~~
exit code 0, 0.1s
import json
import os
import warnings

import numpy as np
from absl import logging

from keras.src import backend
from keras.src import optimizers
from keras.src.backend.common import global_state
from keras.src.legacy.saving import json_utils
from keras.src.legacy.saving import saving_options
from keras.src.legacy.saving import saving_utils
from keras.src.saving import object_registration
from keras.src.utils import io_utils

try:
    import h5py
except ImportError:
    h5py = None


HDF5_OBJECT_HEADER_LIMIT = 64512


def save_model_to_hdf5(model, filepath, overwrite=True, include_optimizer=True):
    if h5py is None:
        raise ImportError(
            "`save_model()` using h5 format requires h5py. Could not "
            "import h5py."
        )

    if not isinstance(filepath, h5py.File):
        # If file exists and should not be overwritten.
        if not overwrite and os.path.isfile(filepath):
            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
            if not proceed:
                return

        dirpath = os.path.dirname(filepath)
        if dirpath and not os.path.exists(dirpath):
            os.makedirs(dirpath, exist_ok=True)

        f = h5py.File(filepath, mode="w")
        opened_new_file = True
    else:
        f = filepath
        opened_new_file = False
    try:
        with saving_options.keras_option_scope(use_legacy_config=True):
            model_metadata = saving_utils.model_metadata(
                model, include_optimizer
            )
            for k, v in model_metadata.items():
                if isinstance(v, (dict, list, tuple)):
                    f.attrs[k] = json.dumps(
                        v, default=json_utils.get_json_type
                    ).encode("utf8")
                else:
                    f.attrs[k] = v

            model_weights_group = f.create_group("model_weights")
            save_weights_to_hdf5_group(model_weights_group, model)

            # TODO(b/128683857): Add integration tests between tf.keras and
            # external Keras, to avoid breaking TF.js users.
            if include_optimizer and hasattr(model, "optimizer"):
                save_optimizer_weights_to_hdf5_group(f, model.optimizer)

        f.flush()
    finally:
        if opened_new_file:
            f.close()


def load_model_from_hdf5(filepath, custom_objects=None, compile=True):
    """Loads a model saved via `save_model_to_hdf5`.

    Args:
        filepath: One of the following:
            - String, path to the saved model
            - `h5py.File` object from which to load the model
        custom_objects: Optional dictionary mapping names
            (strings) to custom classes or functions to be
            considered during deserialization.
        compile: Boolean, whether to compile the model
            after loading.

    Returns:
        A Keras model instance. If an optimizer was found
        as part of the saved model, the model is already
        compiled. Otherwise, the model is uncompiled and
        a warning will be displayed. When `compile` is set
        to `False`, the compilation is omitted without any
        warning.

    Raises:
        ImportError: if h5py is not available.
        ValueError: In case of an invalid savefile.
    """
    if h5py is None:
        raise ImportError(
            "`load_model()` using h5 format requires h5py. Could not "
            "import h5py."
        )

    if not custom_objects:
        custom_objects = {}

    gco = object_registration.GLOBAL_CUSTOM_OBJECTS
    tlco = global_state.get_global_attribute("custom_objects_scope_dict", {})
    custom_objects = {**custom_objects, **gco, **tlco}

    opened_new_file = not isinstance(filepath, h5py.File)
    if opened_new_file:
        f = h5py.File(filepath, mode="r")
    else:
        f = filepath

    model = None
    try:
        # instantiate model
        model_config = f.attrs.get("model_config")
        if model_config is None:
            raise ValueError(
                f"No model config found in the file at {filepath}."
            )
        if hasattr(model_config, "decode"):
            model_config = model_config.decode("utf-8")
        model_config = json_utils.decode(model_config)

        with saving_options.keras_option_scope(use_legacy_config=True):
            model = saving_utils.model_from_config(
                model_config, custom_objects=custom_objects
            )

            # set weights
            load_weights_from_hdf5_group(f["model_weights"], model)

        if compile:
            # instantiate optimizer
            training_config = f.attrs.get("training_config")
            if hasattr(training_config, "decode"):
                training_config = training_config.decode("utf-8")
            if training_config is None:
                logging.warning(
                    "No training configuration found in the save file, so "
                    "the model was *not* compiled. Compile it manually."
                )
                return model
            training_config = json_utils.decode(training_config)

            # Compile model.
            model.compile(
                **saving_utils.compile_args_from_training_config(
                    training_config, custom_objects
                )
            )
            saving_utils.try_build_compiled_arguments(model)

            # Set optimizer weights.
            if "optimizer_weights" in f:
                try:
                    if isinstance(model.optimizer, optimizers.Optimizer):
                        model.optimizer.build(model._trainable_variables)
                    else:
                        model.optimizer._create_all_weights(
                            model._trainable_variables
                        )
                except (NotImplementedError, AttributeError):
                    logging.warning(
                        "Error when creating the weights of optimizer {}, "
                        "making it
...[19646 characters omitted]...
ve_model_to_hdf5(model, temp_filepath)
            loaded_model = legacy_h5_format.load_model_from_hdf5(
                temp_filepath, custom_objects={"MyLayer": MyLayer}
            )
            loaded_layer = loaded_model.layers[0]

            self.assertIsInstance(loaded_layer.sublayers[0], layers.Dense)
            self.assertEqual(loaded_layer.sublayers[0].name, "MyDense")
            self.assertIsInstance(loaded_layer.sublayers[1], RegisteredSubLayer)
            self.assertEqual(loaded_layer.sublayers[1].name, "MySubLayer")


@pytest.mark.requires_trainable_backend
class LegacyH5BackwardsCompatTest(testing.TestCase):
    def _check_reloading_model(self, ref_input, model, tf_keras_model):
        # Whole model file
        ref_output = tf_keras_model(ref_input)
        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
        tf_keras_model.save(temp_filepath)
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
        output = loaded(ref_input)
        self.assertAllClose(ref_output, output, atol=1e-5)

    def DISABLED_test_sequential_model(self):
        model = get_sequential_model(keras)
        tf_keras_model = get_sequential_model(tf_keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_model(ref_input, model, tf_keras_model)

    def DISABLED_test_functional_model(self):
        tf_keras_model = get_functional_model(tf_keras)
        model = get_functional_model(keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_model(ref_input, model, tf_keras_model)

    def DISABLED_test_compiled_model_with_various_layers(self):
        model = models.Sequential()
        model.add(layers.Dense(2, input_shape=(3,)))
        model.add(layers.RepeatVector(3))
        model.add(layers.TimeDistributed(layers.Dense(3)))
        model.compile(optimizer="rmsprop", loss="mse")

        tf_keras_model = tf_keras.Sequential()
        tf_keras_model.add(tf_keras.layers.Dense(2, input_shape=(3,)))
        tf_keras_model.add(tf_keras.layers.RepeatVector(3))
        tf_keras_model.add(
            tf_keras.layers.TimeDistributed(tf_keras.layers.Dense(3))
        )
        tf_keras_model.compile(optimizer="rmsprop", loss="mse")

        ref_input = np.random.random((1, 3))
        self._check_reloading_model(ref_input, model, tf_keras_model)

    def DISABLED_test_saving_lambda(self):
        mean = np.random.random((4, 2, 3))
        std = np.abs(np.random.random((4, 2, 3))) + 1e-5
        inputs = tf_keras.layers.Input(shape=(4, 2, 3))
        output = tf_keras.layers.Lambda(
            lambda image, mu, std: (image - mu) / std,
            arguments={"mu": mean, "std": std},
            output_shape=inputs.shape,
        )(inputs)
        tf_keras_model = tf_keras.Model(inputs, output)
        tf_keras_model.compile(loss="mse", optimizer="sgd", metrics=["acc"])

        temp_filepath = os.path.join(self.get_temp_dir(), "lambda_model.h5")
        tf_keras_model.save(temp_filepath)
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)

        self.assertAllClose(mean, loaded.layers[1].arguments["mu"])
        self.assertAllClose(std, loaded.layers[1].arguments["std"])

    def DISABLED_test_saving_include_optimizer_false(self):
        tf_keras_model = tf_keras.Sequential()
        tf_keras_model.add(tf_keras.layers.Dense(1))
        tf_keras_model.compile("adam", loss="mse")
        x, y = np.ones((10, 10)), np.ones((10, 1))
        tf_keras_model.fit(x, y)
        ref_output = tf_keras_model(x)

        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
        tf_keras_model.save(temp_filepath, include_optimizer=False)
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
        output = loaded(x)

        # Assert that optimizer does not exist in loaded model
        with self.assertRaises(AttributeError):
            _ = loaded.optimizer

        # Compare output
        self.assertAllClose(ref_output, output, atol=1e-5)

    def DISABLED_test_custom_sequential_registered_no_scope(self):
        @tf_keras.saving.register_keras_serializable(package="my_package")
        class MyDense(tf_keras.layers.Dense):
            def __init__(self, units, **kwargs):
                super().__init__(units, **kwargs)

        inputs = tf_keras.layers.Input(shape=[1])
        custom_layer = MyDense(1)
        tf_keras_model = tf_keras.Sequential(layers=[inputs, custom_layer])

        # Re-implement and re-register in Keras 3
        @object_registration.register_keras_serializable(package="my_package")
        class MyDense(layers.Dense):
            def __init__(self, units, **kwargs):
                super().__init__(units, **kwargs)

        inputs = layers.Input(shape=[1])
        custom_layer = MyDense(1)
        model = models.Sequential(layers=[inputs, custom_layer])

        ref_input = np.array([5])
        self._check_reloading_model(ref_input, model, tf_keras_model)

    def DISABLED_test_custom_functional_registered_no_scope(self):
        @tf_keras.saving.register_keras_serializable(package="my_package")
        class MyDense(tf_keras.layers.Dense):
            def __init__(self, units, **kwargs):
                super().__init__(units, **kwargs)

        inputs = tf_keras.layers.Input(shape=[1])
        outputs = MyDense(1)(inputs)
        tf_keras_model = tf_keras.Model(inputs, outputs)

        # Re-implement and re-register in Keras 3
        @object_registration.register_keras_serializable(package="my_package")
        class MyDense(layers.Dense):
            def __init__(self, units, **kwargs):
                super().__init__(units, **kwargs)

        inputs = layers.Input(shape=[1])
        outputs = MyDense(1)(inputs)
        model = models.Model(inputs, outputs)

        ref_input = np.array([5])
        self._check_reloading_model(ref_input, model, tf_keras_model)

    def DISABLED_test_nested_layers(self):
        class MyLayer(tf_keras.layers.Layer):
            def __init__(self, sublayers, **kwargs):
                super().__init__(**kwargs)
                self.sublayers = sublayers

            def call(self, x):
                prev_input = x
                for layer in self.sublayers:
                    prev_input = layer(prev_input)
                return prev_input

            def get_config(self):
                config = super().get_config()
                config["sublayers"] = tf_keras.saving.serialize_keras_object(
                    self.sublayers
                )
                return config

            @classmethod
            def from_config(cls, config):
                config["sublayers"] = tf_keras.saving.deserialize_keras_object(
                    config["sublayers"]
                )
                return cls(**config)

        @tf_keras.saving.register_keras_serializable(package="Foo")
        class RegisteredSubLayer(layers.Layer):
            def call(self, x):
                return x

        layer = MyLayer(
            [
                tf_keras.layers.Dense(2, name="MyDense"),
                RegisteredSubLayer(name="MySubLayer"),
            ]
        )
        tf_keras_model = tf_keras.Sequential([layer])

        x = np.random.random((4, 2))
        ref_output = tf_keras_model(x)

        # Save TF Keras model to H5 file
        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
        tf_keras_model.save(temp_filepath)

        # Re-implement in Keras 3
        class MyLayer(layers.Layer):
            def __init__(self, sublayers, **kwargs):
                super().__init__(**kwargs)
                self.sublayers = sublayers

            def call(self, x):
                prev_input = x
                for layer in self.sublayers:
                    prev_input = layer(prev_input)
                return prev_input

            def get_config(self):
                config = super().get_config()
                config["sublayers"] = serialization_lib.serialize_keras_object(
                    self.sublayers
                )
                return config

            @classmethod
            def from_config(cls, config):
                config["sublayers"] = (
                    serialization_lib.deserialize_keras_object(
                        config["sublayers"]
                    )
                )
                return cls(**config)

        # Re-implement and re-register in Keras 3
        @object_registration.register_keras_serializable(package="Foo")
        class RegisteredSubLayer(layers.Layer):
            def call(self, x):
                return x

        # Load in Keras 3
        loaded_model = legacy_h5_format.load_model_from_hdf5(
            temp_filepath, custom_objects={"MyLayer": MyLayer}
        )
        loaded_layer = loaded_model.layers[0]
        output = loaded_model(x)

        # Ensure nested layer structure
        self.assertIsInstance(loaded_layer.sublayers[0], layers.Dense)
        self.assertEqual(loaded_layer.sublayers[0].name, "MyDense")
        self.assertIsInstance(loaded_layer.sublayers[1], RegisteredSubLayer)
        self.assertEqual(loaded_layer.sublayers[1].name, "MySubLayer")

        # Compare output
        self.assertAllClose(ref_output, output, atol=1e-5)


@pytest.mark.requires_trainable_backend
class DirectoryCreationTest(testing.TestCase):
    def DISABLED_test_directory_creation_on_save(self):
        """Test if directory is created on model save."""
        model = get_sequential_model(keras)
        nested_dirpath = os.path.join(
            self.get_temp_dir(), "dir1", "dir2", "dir3"
        )
        filepath = os.path.join(nested_dirpath, "model.h5")
        self.assertFalse(os.path.exists(nested_dirpath))
        legacy_h5_format.save_model_to_hdf5(model, filepath)
        self.assertTrue(os.path.exists(nested_dirpath))
        loaded_model = legacy_h5_format.load_model_from_hdf5(filepath)
        self.assertEqual(model.to_json(), loaded_model.to_json())

~~~

#### 3. bash

~~~
cd /testbed; cat keras/src/layers/rnn/gru.py; grep -n "implementation\|kwargs\|time_major" -r keras/src/layers/rnn/*.py; cat keras/src/initializers/random_initializers_test.py; ls keras/src/initializers/*_test.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
from keras.src import activations
from keras.src import backend
from keras.src import constraints
from keras.src import initializers
from keras.src import ops
from keras.src import regularizers
from keras.src import tree
from keras.src.api_export import keras_export
from keras.src.layers.input_spec import InputSpec
from keras.src.layers.layer import Layer
from keras.src.layers.rnn.dropout_rnn_cell import DropoutRNNCell
from keras.src.layers.rnn.rnn import RNN


@keras_export("keras.layers.GRUCell")
class GRUCell(Layer, DropoutRNNCell):
    """Cell class for the GRU layer.

    This class processes one step within the whole time sequence input, whereas
    `keras.layer.GRU` processes the whole sequence.

    Args:
        units: Positive integer, dimensionality of the output space.
        activation: Activation function to use. Default: hyperbolic tangent
            (`tanh`). If you pass None, no activation is applied
            (ie. "linear" activation: `a(x) = x`).
        recurrent_activation: Activation function to use for the recurrent step.
            Default: sigmoid (`sigmoid`). If you pass `None`, no activation is
            applied (ie. "linear" activation: `a(x) = x`).
        use_bias: Boolean, (default `True`), whether the layer
            should use a bias vector.
        kernel_initializer: Initializer for the `kernel` weights matrix,
            used for the linear transformation of the inputs. Default:
            `"glorot_uniform"`.
        recurrent_initializer: Initializer for the `recurrent_kernel`
            weights matrix, used for the linear transformation
            of the recurrent state. Default: `"orthogonal"`.
        bias_initializer: Initializer for the bias vector. Default: `"zeros"`.
        kernel_regularizer: Regularizer function applied to the `kernel` weights
            matrix. Default: `None`.
        recurrent_regularizer: Regularizer function applied to the
            `recurrent_kernel` weights matrix. Default: `None`.
        bias_regularizer: Regularizer function applied to the bias vector.
            Default: `None`.
        kernel_constraint: Constraint function applied to the `kernel` weights
            matrix. Default: `None`.
        recurrent_constraint: Constraint function applied to the
            `recurrent_kernel` weights matrix. Default: `None`.
        bias_constraint: Constraint function applied to the bias vector.
            Default: `None`.
        dropout: Float between 0 and 1. Fraction of the units to drop for the
            linear transformation of the inputs. Default: 0.
        recurrent_dropout: Float between 0 and 1. Fraction of the units to drop
            for the linear transformation of the recurrent state. Default: 0.
        reset_after: GRU convention (whether to apply reset gate after or
            before matrix multiplication). False = "before",
            True = "after" (default and cuDNN compatible).
        seed: Random seed for dropout.

    Call arguments:
        inputs: A 2D tensor, with shape `(batch, features)`.
        states: A 2D tensor with shape `(batch, units)`, which is the state
            from the previous time step.
        training: Python boolean indicating whether the layer should behave in
            training mode or in inference mode. Only relevant when `dropout` or
            `recurrent_dropout` is used.

    Example:

    >>> inputs = np.random.random((32, 10, 8))
    >>> rnn = keras.layers.RNN(keras.layers.GRUCell(4))
    >>> output = rnn(inputs)
    >>> output.shape
    (32, 4)
    >>> rnn = keras.layers.RNN(
    ...    keras.layers.GRUCell(4),
    ...    return_sequences=True,
    ...    return_state=True)
    >>> whole_sequence_output, final_state = rnn(inputs)
    >>> whole_sequence_output.shape
    (32, 10, 4)
    >>> final_state.shape
    (32, 4)
    """

    def __init__(
        self,
        units,
        activation="tanh",
        recurrent_activation="sigmoid",
        use_bias=True,
        kernel_initializer="glorot_uniform",
        recurrent_initializer="orthogonal",
        bias_initializer="zeros",
        kernel_regularizer=None,
        recurrent_regularizer=None,
        bias_regularizer=None,
        kernel_constraint=None,
        recurrent_constraint=None,
        bias_constraint=None,
        dropout=0.0,
        recurrent_dropout=0.0,
        reset_after=True,
        seed=None,
        **kwargs,
    ):
        if units <= 0:
            raise ValueError(
                "Received an invalid value for argument `units`, "
                f"expected a positive integer, got {units}."
            )
        implementation = kwargs.pop("implementation", 2)
        super().__init__(**kwargs)
        self.implementation = implementation
        self.units = units
        self.activation = activations.get(activation)
        self.recurrent_activation = activations.get(recurrent_activation)
        self.use_bias = use_bias

        self.kernel_initializer = initializers.get(kernel_initializer)
        self.recurrent_initializer = initializers.get(recurrent_initializer)
        self.bias_initializer = initializers.get(bias_initializer)

        self.kernel_regularizer = regularizers.get(kernel_regularizer)
        self.recurrent_regularizer = regularizers.get(recurrent_regularizer)
        self.bias_regularizer = regularizers.get(bias_regularizer)

        self.kernel_constraint = constraints.get(kernel_constraint)
        self.recurrent_constraint = constraints.get(recurrent_constraint)
        self.bias_constraint = constraints.get(bias_constraint)

        self.dropout = min(1.0, max(0.0, dropout))
        self.recurrent_dropout = min(1.0, max(0.0, recurrent_dropout))
        self.seed = seed
        self.seed_generator = backend.random.SeedGenerator(seed=seed)

        self.reset_after = reset_after
        self.state_size = self.units
        self.output_size = self.units

    def build(self, input_shape):
        super().build(input_shape)
        i
...[31514 characters omitted]...
ras/src/layers/rnn/rnn_test.py:95:            init_kwargs={"cell": OneStateRNNCell(5, state_size=(5,))},
keras/src/layers/rnn/rnn_test.py:105:            init_kwargs={"cell": OneStateRNNCell(5), "return_sequences": True},
keras/src/layers/rnn/rnn_test.py:115:            init_kwargs={
keras/src/layers/rnn/rnn_test.py:129:            init_kwargs={"cell": TwoStatesRNNCell(5, state_size=[5, 5])},
keras/src/layers/rnn/rnn_test.py:139:            init_kwargs={"cell": TwoStatesRNNCell(5, state_size=(5, 5))},
keras/src/layers/rnn/rnn_test.py:149:            init_kwargs={"cell": TwoStatesRNNCell(5), "return_sequences": True},
keras/src/layers/rnn/simple_rnn.py:96:        **kwargs,
keras/src/layers/rnn/simple_rnn.py:103:        super().__init__(**kwargs)
keras/src/layers/rnn/simple_rnn.py:320:        **kwargs,
keras/src/layers/rnn/simple_rnn.py:338:            dtype=kwargs.get("dtype", None),
keras/src/layers/rnn/simple_rnn.py:339:            trainable=kwargs.get("trainable", True),
keras/src/layers/rnn/simple_rnn.py:349:            **kwargs,
keras/src/layers/rnn/simple_rnn_test.py:14:            init_kwargs={"units": 3, "dropout": 0.5, "recurrent_dropout": 0.5},
keras/src/layers/rnn/simple_rnn_test.py:16:            call_kwargs={"training": True},
keras/src/layers/rnn/simple_rnn_test.py:25:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells.py:34:    def __init__(self, cells, **kwargs):
keras/src/layers/rnn/stacked_rnn_cells.py:35:        super().__init__(**kwargs)
keras/src/layers/rnn/stacked_rnn_cells.py:87:    def call(self, inputs, states, training=False, **kwargs):
keras/src/layers/rnn/stacked_rnn_cells.py:94:                kwargs["training"] = training
keras/src/layers/rnn/stacked_rnn_cells.py:96:                kwargs.pop("training", None)
keras/src/layers/rnn/stacked_rnn_cells.py:98:            inputs, states = cell_call_fn(inputs, states, **kwargs)
keras/src/layers/rnn/stacked_rnn_cells_test.py:15:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:32:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:51:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:68:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:86:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:103:            init_kwargs={
keras/src/layers/rnn/stacked_rnn_cells_test.py:120:            init_kwargs={
keras/src/layers/rnn/time_distributed.py:47:    def __init__(self, layer, **kwargs):
keras/src/layers/rnn/time_distributed.py:53:        super().__init__(layer, **kwargs)
keras/src/layers/rnn/time_distributed.py:97:            kwargs = {}
keras/src/layers/rnn/time_distributed.py:99:                kwargs["mask"] = mask[i]
keras/src/layers/rnn/time_distributed.py:101:                kwargs["training"] = training
keras/src/layers/rnn/time_distributed.py:102:            return self.layer.call(inputs[i], **kwargs)
keras/src/layers/rnn/time_distributed_test.py:16:            init_kwargs={"layer": layers.Dense(1, use_bias=False)},
keras/src/layers/rnn/time_distributed_test.py:54:            def __init__(self, units, **kwargs):
keras/src/layers/rnn/time_distributed_test.py:60:                super().__init__(layer, **kwargs)
import numpy as np

from keras.src import backend
from keras.src import initializers
from keras.src import testing
from keras.src import utils


class InitializersTest(testing.TestCase):
    def test_random_normal(self):
        utils.set_random_seed(1337)
        shape = (25, 20)
        mean = 0.0
        stddev = 1.0
        seed = 1234
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=seed
        )
        values = initializer(shape=shape)
        self.assertEqual(initializer.mean, mean)
        self.assertEqual(initializer.stddev, stddev)
        self.assertEqual(initializer.seed, seed)
        self.assertEqual(values.shape, shape)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(values)), stddev, atol=1e-1
        )

        self.run_class_serialization_test(initializer)

        # Test that a fixed seed yields the same results each call.
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=1337
        )
        values = initializer(shape=shape)
        next_values = initializer(shape=shape)
        self.assertAllClose(values, next_values)

        # Test that a SeedGenerator yields different results each call.
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=backend.random.SeedGenerator(1337)
        )
        values = initializer(shape=shape)
        next_values = initializer(shape=shape)
        self.assertNotAllClose(values, next_values)

        # Test serialization with SeedGenerator
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=backend.random.SeedGenerator(1337)
        )
        values = initializer(shape=shape)

        # Test that unseeded generator gets different results after cloning
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=None
        )
        values = initializer(shape=shape)
        cloned_initializer = initializers.RandomNormal.from_config(
            initializer.get_config()
        )
        new_values = cloned_initializer(shape=shape)
        self.assertNotAllClose(values, new_values)

        # Test that seeded generator gets same results after cloning
        initializer = initializers.RandomNormal(
            mean=mean, stddev=stddev, seed=1337
        )
        values = initializer(shape=shape)
        cloned_initializer = initializers.RandomNormal.from_config(
            initializer.get_config()
        )
        new_values = cloned_initializer(shape=shape)
        self.assertAllClose(values, new_values)

    def test_random_uniform(self):
        shape = (5, 5)
        minval = -1.0
        maxval = 1.0
        seed = 1234
        initializer = initializers.RandomUniform(
            minval=minval, maxval=maxval, seed=seed
        )
        values = initializer(shape=shape)
        self.assertEqual(initializer.minval, minval)
        self.assertEqual(initializer.maxval, maxval)
        self.assertEqual(initializer.seed, seed)
        self.assertEqual(values.shape, shape)
        values = backend.convert_to_numpy(values)
        self.assertGreaterEqual(np.min(values), minval)
        self.assertLess(np.max(values), maxval)

        self.run_class_serialization_test(initializer)

    def test_variance_scaling(self):
        utils.set_random_seed(1337)
        shape = (25, 20)
        scale = 2.0
        seed = 1234
        initializer = initializers.VarianceScaling(
            scale=scale, seed=seed, mode="fan_in"
        )
        values = initializer(shape=shape)
        self.assertEqual(initializer.scale, scale)
        self.assertEqual(initializer.seed, seed)
        self.assertEqual(values.shape, shape)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(values)),
            np.sqrt(scale / 25),
            atol=1e-1,
        )
        self.run_class_serialization_test(initializer)

        initializer = initializers.VarianceScaling(
            scale=scale, seed=seed, mode="fan_out"
        )
        values = initializer(shape=shape)
        self.assertEqual(initializer.scale, scale)
        self.assertEqual(initializer.seed, seed)
        self.assertEqual(values.shape, shape)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(values)),
            np.sqrt(scale / 20),
            atol=1e-1,
        )
        self.run_class_serialization_test(initializer)

    def test_orthogonal_initializer(self):
        shape = (5, 5)
        gain = 2.0
        seed = 1234
        initializer = initializers.OrthogonalInitializer(gain=gain, seed=seed)
        values = initializer(shape=shape)
        self.assertEqual(initializer.seed, seed)
        self.assertEqual(initializer.gain, gain)

        self.assertEqual(values.shape, shape)
        array = backend.convert_to_numpy(values)
        # Making sure that the columns have gain * unit norm value
        for column in array.T:
            self.assertAlmostEqual(np.linalg.norm(column), gain * 1.0)

        # Making sure that each column is orthonormal to the other column
        for i in range(array.shape[-1]):
            for j in range(i + 1, array.shape[-1]):
                self.assertAlmostEqual(
                    np.dot(array[..., i], array[..., j]), 0.0
                )

        self.run_class_serialization_test(initializer)

    def test_get_method(self):
        obj = initializers.get("glorot_normal")
        self.assertTrue(obj, initializers.GlorotNormal)

        obj = initializers.get(None)
        self.assertEqual(obj, None)

        with self.assertRaises(ValueError):
            initializers.get("typo")

    def test_variance_scaling_invalid_scale(self):
        seed = 1234

        with self.assertRaisesRegex(
            ValueError, "Argument `scale` must be positive float."
        ):
            initializers.VarianceScaling(scale=-1.0, seed=seed, mode="fan_in")

    def test_variance_scaling_invalid_mode(self):
        scale = 2.0
        seed = 1234

        with self.assertRaisesRegex(ValueError, "Invalid `mode` argument:"):
            initializers.VarianceScaling(
                scale=scale, seed=seed, mode="invalid_mode"
            )

    def test_variance_scaling_invalid_distribution(self):
        scale = 2.0
        seed = 1234

        with self.assertRaisesRegex(
            ValueError, "Invalid `distribution` argument:"
        ):
            initializers.VarianceScaling(
                scale=scale,
                seed=seed,
                mode="fan_in",
                distribution="invalid_dist",
            )
keras/src/initializers/constant_initializers_test.py
keras/src/initializers/random_initializers_test.py

~~~

#### 4. bash

~~~
cd /testbed; sed -n 455,640p keras/src/layers/rnn/gru.py; echo -------; sed -n 440,500p keras/src/layers/rnn/lstm.py; echo; sed -n 600,720p keras/src/layers/rnn/lstm.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
        self,
        units,
        activation="tanh",
        recurrent_activation="sigmoid",
        use_bias=True,
        kernel_initializer="glorot_uniform",
        recurrent_initializer="orthogonal",
        bias_initializer="zeros",
        kernel_regularizer=None,
        recurrent_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        recurrent_constraint=None,
        bias_constraint=None,
        dropout=0.0,
        recurrent_dropout=0.0,
        seed=None,
        return_sequences=False,
        return_state=False,
        go_backwards=False,
        stateful=False,
        unroll=False,
        reset_after=True,
        use_cudnn="auto",
        **kwargs,
    ):
        cell = GRUCell(
            units,
            activation=activation,
            recurrent_activation=recurrent_activation,
            use_bias=use_bias,
            kernel_initializer=kernel_initializer,
            recurrent_initializer=recurrent_initializer,
            bias_initializer=bias_initializer,
            kernel_regularizer=kernel_regularizer,
            recurrent_regularizer=recurrent_regularizer,
            bias_regularizer=bias_regularizer,
            kernel_constraint=kernel_constraint,
            recurrent_constraint=recurrent_constraint,
            bias_constraint=bias_constraint,
            dropout=dropout,
            recurrent_dropout=recurrent_dropout,
            reset_after=reset_after,
            dtype=kwargs.get("dtype", None),
            trainable=kwargs.get("trainable", True),
            name="gru_cell",
            seed=seed,
        )
        super().__init__(
            cell,
            return_sequences=return_sequences,
            return_state=return_state,
            go_backwards=go_backwards,
            stateful=stateful,
            unroll=unroll,
            activity_regularizer=activity_regularizer,
            **kwargs,
        )
        self.input_spec = InputSpec(ndim=3)
        if use_cudnn not in ("auto", True, False):
            raise ValueError(
                "Invalid valid received for argument `use_cudnn`. "
                "Expected one of {'auto', True, False}. "
                f"Received: use_cudnn={use_cudnn}"
            )
        self.use_cudnn = use_cudnn
        if (
            backend.backend() == "tensorflow"
            and backend.cudnn_ok(
                cell.activation,
                cell.recurrent_activation,
                self.unroll,
                cell.use_bias,
                reset_after=reset_after,
            )
            and use_cudnn in (True, "auto")
        ):
            self.supports_jit = False

    def inner_loop(self, sequences, initial_state, mask, training=False):
        if tree.is_nested(initial_state):
            initial_state = initial_state[0]
        if tree.is_nested(mask):
            mask = mask[0]
        if self.use_cudnn in ("auto", True):
            if not self.recurrent_dropout:
                try:
                    if self.dropout:
                        dp_mask = self.cell.get_dropout_mask(sequences[:, 0, :])
                        dp_mask = ops.expand_dims(dp_mask, axis=1)
                        dp_mask = ops.broadcast_to(
                            dp_mask, ops.shape(sequences)
                        )
                        dp_sequences = sequences * dp_mask
                    else:
                        dp_sequences = sequences
                    # Backends are allowed to specify (optionally) optimized
                    # implementation of the inner GRU loop. In the case of
                    # TF for instance, it will leverage cuDNN when feasible, and
                    # it will raise NotImplementedError otherwise.
                    out = backend.gru(
                        dp_sequences,
                        initial_state,
                        mask,
                        kernel=self.cell.kernel,
                        recurrent_kernel=self.cell.recurrent_kernel,
                        bias=self.cell.bias,
                        activation=self.cell.activation,
                        recurrent_activation=self.cell.recurrent_activation,
                        return_sequences=self.return_sequences,
                        go_backwards=self.go_backwards,
                        unroll=self.unroll,
                        reset_after=self.cell.reset_after,
                    )
                    # We disable jit_compile for the model in this case,
                    # since cuDNN ops aren't XLA compatible.
                    if backend.backend() == "tensorflow":
                        self.supports_jit = False
                    return out
                except NotImplementedError:
                    pass
        if self.use_cudnn is True:
            raise ValueError(
                "use_cudnn=True was specified, "
                "but cuDNN is not supported for this layer configuration "
                "with this backend. Pass use_cudnn='auto' to fallback "
                "to a non-cuDNN implementation."
            )
        return super().inner_loop(
            sequences, initial_state, mask=mask, training=training
        )

    def call(self, sequences, initial_state=None, mask=None, training=False):
        return super().call(
            sequences, mask=mask, training=training, initial_state=initial_state
        )

    @property
    def units(self):
        return self.cell.units

    @property
    def activation(self):
        return self.cell.activation

    @property
    def recurrent_activation(self):
        return self.cell.recurrent_activation

    @property
    def use_bias(self):
        return self.cell.use_bias

    @property
    def kernel_initializer(self):
        return self.cell.kernel_initializer

    @property
    def recurrent_initializer(self):
        return self.cell.recurrent_initializer

    @property
    def bias_initializer(self):
        return self.cell.bias_initializer

    @property
    def kernel_regularizer(self):
        return self.cell.kernel_regularizer

    @property
    def recurrent_regularizer(self):
        return self.cell.recurrent_regularizer

    @property
    def bias_regularizer(self):
        return self.cell.bias_regularizer

    @property
    def kernel_constraint(self):
        return self.cell.kernel_constraint

    @property
    def recurrent_constraint(self):
        return self.cell.recurrent_constraint

-------
        use_bias=True,
        kernel_initializer="glorot_uniform",
        recurrent_initializer="orthogonal",
        bias_initializer="zeros",
        unit_forget_bias=True,
        kernel_regularizer=None,
        recurrent_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        recurrent_constraint=None,
        bias_constraint=None,
        dropout=0.0,
        recurrent_dropout=0.0,
        seed=None,
        return_sequences=False,
        return_state=False,
        go_backwards=False,
        stateful=False,
        unroll=False,
        use_cudnn="auto",
        **kwargs,
    ):
        cell = LSTMCell(
            units,
            activation=activation,
            recurrent_activation=recurrent_activation,
            use_bias=use_bias,
            kernel_initializer=kernel_initializer,
            unit_forget_bias=unit_forget_bias,
            recurrent_initializer=recurrent_initializer,
            bias_initializer=bias_initializer,
            kernel_regularizer=kernel_regularizer,
            recurrent_regularizer=recurrent_regularizer,
            bias_regularizer=bias_regularizer,
            kernel_constraint=kernel_constraint,
            recurrent_constraint=recurrent_constraint,
            bias_constraint=bias_constraint,
            dropout=dropout,
            recurrent_dropout=recurrent_dropout,
            dtype=kwargs.get("dtype", None),
            trainable=kwargs.get("trainable", True),
            name="lstm_cell",
            seed=seed,
            implementation=kwargs.pop("implementation", 2),
        )
        super().__init__(
            cell,
            return_sequences=return_sequences,
            return_state=return_state,
            go_backwards=go_backwards,
            stateful=stateful,
            unroll=unroll,
            activity_regularizer=activity_regularizer,
            **kwargs,
        )
        self.input_spec = InputSpec(ndim=3)
        if use_cudnn not in ("auto", True, False):
            raise ValueError(
                "Invalid valid received for argument `use_cudnn`. "
                "Expected one of {'auto', True, False}. "

        return self.cell.recurrent_initializer

    @property
    def bias_initializer(self):
        return self.cell.bias_initializer

    @property
    def kernel_regularizer(self):
        return self.cell.kernel_regularizer

    @property
    def recurrent_regularizer(self):
        return self.cell.recurrent_regularizer

    @property
    def bias_regularizer(self):
        return self.cell.bias_regularizer

    @property
    def kernel_constraint(self):
        return self.cell.kernel_constraint

    @property
    def recurrent_constraint(self):
        return self.cell.recurrent_constraint

    @property
    def bias_constraint(self):
        return self.cell.bias_constraint

    @property
    def dropout(self):
        return self.cell.dropout

    @property
    def recurrent_dropout(self):
        return self.cell.recurrent_dropout

    def get_config(self):
        config = {
            "units": self.units,
            "activation": activations.serialize(self.activation),
            "recurrent_activation": activations.serialize(
                self.recurrent_activation
            ),
            "use_bias": self.use_bias,
            "kernel_initializer": initializers.serialize(
                self.kernel_initializer
            ),
            "recurrent_initializer": initializers.serialize(
                self.recurrent_initializer
            ),
            "bias_initializer": initializers.serialize(self.bias_initializer),
            "unit_forget_bias": self.unit_forget_bias,
            "kernel_regularizer": regularizers.serialize(
                self.kernel_regularizer
            ),
            "recurrent_regularizer": regularizers.serialize(
                self.recurrent_regularizer
            ),
            "bias_regularizer": regularizers.serialize(self.bias_regularizer),
            "activity_regularizer": regularizers.serialize(
                self.activity_regularizer
            ),
            "kernel_constraint": constraints.serialize(self.kernel_constraint),
            "recurrent_constraint": constraints.serialize(
                self.recurrent_constraint
            ),
            "bias_constraint": constraints.serialize(self.bias_constraint),
            "dropout": self.dropout,
            "recurrent_dropout": self.recurrent_dropout,
            "seed": self.cell.seed,
        }
        base_config = super().get_config()
        del base_config["cell"]
        return {**base_config, **config}

    @classmethod
    def from_config(cls, config):
        return cls(**config)

~~~

#### 5. bash

~~~
cd /testbed; sed -n 75,215p keras/src/layers/rnn/simple_rnn.py; sed -n 295,460p keras/src/layers/rnn/simple_rnn.py; grep -n "kwargs" keras/src/layers/rnn/conv_lstm*.py keras/src/layers/rnn/rnn.py keras/src/layers/rnn/bidirectional.py
~~~

**Result 5**

~~~
exit code 0, 0.2s
    whole_sequence_output, final_state = rnn(inputs)
    ```
    """

    def __init__(
        self,
        units,
        activation="tanh",
        use_bias=True,
        kernel_initializer="glorot_uniform",
        recurrent_initializer="orthogonal",
        bias_initializer="zeros",
        kernel_regularizer=None,
        recurrent_regularizer=None,
        bias_regularizer=None,
        kernel_constraint=None,
        recurrent_constraint=None,
        bias_constraint=None,
        dropout=0.0,
        recurrent_dropout=0.0,
        seed=None,
        **kwargs,
    ):
        if units <= 0:
            raise ValueError(
                "Received an invalid value for argument `units`, "
                f"expected a positive integer, got {units}."
            )
        super().__init__(**kwargs)
        self.seed = seed
        self.seed_generator = backend.random.SeedGenerator(seed)

        self.units = units
        self.activation = activations.get(activation)
        self.use_bias = use_bias

        self.kernel_initializer = initializers.get(kernel_initializer)
        self.recurrent_initializer = initializers.get(recurrent_initializer)
        self.bias_initializer = initializers.get(bias_initializer)

        self.kernel_regularizer = regularizers.get(kernel_regularizer)
        self.recurrent_regularizer = regularizers.get(recurrent_regularizer)
        self.bias_regularizer = regularizers.get(bias_regularizer)

        self.kernel_constraint = constraints.get(kernel_constraint)
        self.recurrent_constraint = constraints.get(recurrent_constraint)
        self.bias_constraint = constraints.get(bias_constraint)

        self.dropout = min(1.0, max(0.0, dropout))
        self.recurrent_dropout = min(1.0, max(0.0, recurrent_dropout))
        self.state_size = self.units
        self.output_size = self.units

    def build(self, input_shape):
        self.kernel = self.add_weight(
            shape=(input_shape[-1], self.units),
            name="kernel",
            initializer=self.kernel_initializer,
            regularizer=self.kernel_regularizer,
            constraint=self.kernel_constraint,
        )
        self.recurrent_kernel = self.add_weight(
            shape=(self.units, self.units),
            name="recurrent_kernel",
            initializer=self.recurrent_initializer,
            regularizer=self.recurrent_regularizer,
            constraint=self.recurrent_constraint,
        )
        if self.use_bias:
            self.bias = self.add_weight(
                shape=(self.units,),
                name="bias",
                initializer=self.bias_initializer,
                regularizer=self.bias_regularizer,
                constraint=self.bias_constraint,
            )
        else:
            self.bias = None
        self.built = True

    def call(self, sequence, states, training=False):
        prev_output = states[0] if isinstance(states, (list, tuple)) else states
        dp_mask = self.get_dropout_mask(sequence)
        rec_dp_mask = self.get_recurrent_dropout_mask(prev_output)

        if training and dp_mask is not None:
            sequence = sequence * dp_mask
        h = ops.matmul(sequence, self.kernel)
        if self.bias is not None:
            h += self.bias

        if training and rec_dp_mask is not None:
            prev_output = prev_output * rec_dp_mask
        output = h + ops.matmul(prev_output, self.recurrent_kernel)
        if self.activation is not None:
            output = self.activation(output)

        new_state = [output] if isinstance(states, (list, tuple)) else output
        return output, new_state

    def get_initial_state(self, batch_size=None):
        return [
            ops.zeros((batch_size, self.state_size), dtype=self.compute_dtype)
        ]

    def get_config(self):
        config = {
            "units": self.units,
            "activation": activations.serialize(self.activation),
            "use_bias": self.use_bias,
            "kernel_initializer": initializers.serialize(
                self.kernel_initializer
            ),
            "recurrent_initializer": initializers.serialize(
                self.recurrent_initializer
            ),
            "bias_initializer": initializers.serialize(self.bias_initializer),
            "kernel_regularizer": regularizers.serialize(
                self.kernel_regularizer
            ),
            "recurrent_regularizer": regularizers.serialize(
                self.recurrent_regularizer
            ),
            "bias_regularizer": regularizers.serialize(self.bias_regularizer),
            "kernel_constraint": constraints.serialize(self.kernel_constraint),
            "recurrent_constraint": constraints.serialize(
                self.recurrent_constraint
            ),
            "bias_constraint": constraints.serialize(self.bias_constraint),
            "dropout": self.dropout,
            "recurrent_dropout": self.recurrent_dropout,
            "seed": self.seed,
        }
        base_config = super().get_config()
        return {**base_config, **config}


@keras_export("keras.layers.SimpleRNN")
class SimpleRNN(RNN):
    """Fully-connected RNN where the output is to be fed back as the new input.

    """

    def __init__(
        self,
        units,
        activation="tanh",
        use_bias=True,
        kernel_initializer="glorot_uniform",
        recurrent_initializer="orthogonal",
        bias_initializer="zeros",
        kernel_regularizer=None,
        recurrent_regularizer=None,
        bias_regularizer=None,
        activity_regularizer=None,
        kernel_constraint=None,
        recurrent_constraint=None,
        bias_constraint=None,
        dropout=0.0,
        recurrent_dropout=0.0,
        return_sequences=False,
        return_state=False,
        go_backwards=False,
        stateful=False,
        unroll=False,
        seed=None,
        **kwargs,
    ):
        cell = SimpleRNNCell(
            units,
            activation=activation,
            use_bias=use_bias,
            kernel_initializer=kernel_initializer,
            recurrent_initializer=recurrent_initializer,
            bias_initializer=bias_initializer,
            kernel_regularizer=kernel_regularizer,
            recurrent_regularizer=recurrent_regularizer,
            bias_regularizer=bias_regularizer,
            kernel_constraint=kernel_constraint,
            recurrent_constraint=recurrent_constraint,
            bias_constraint=bias_constraint,
            dropout=dropout,
            recurrent_dropout=recurrent_dropout,
            seed=seed,
            dtype=kwargs.get("dtype", None),
            trainable=kwargs.get("trainable", True),
            name="simple_rnn_cell",
        )
        super().__init__(
            cell,
            return_sequences=return_sequences,
            return_state=return_state,
            go_backwards=go_backwards,
            stateful=stateful,
            unroll=unroll,
            **kwargs,
        )
        self.input_spec = [InputSpec(ndim=3)]

    def call(self, sequences, initial_state=None, mask=None, training=False):
        return super().call(
            sequences, mask=mask, training=training, initial_state=initial_state
        )

    @property
    def units(self):
        return self.cell.units

    @property
    def activation(self):
        return self.cell.activation

    @property
    def use_bias(self):
        return self.cell.use_bias

    @property
    def kernel_initializer(self):
        return self.cell.kernel_initializer

    @property
    def recurrent_initializer(self):
        return self.cell.recurrent_initializer

    @property
    def bias_initializer(self):
        return self.cell.bias_initializer

    @property
    def kernel_regularizer(self):
        return self.cell.kernel_regularizer

    @property
    def recurrent_regularizer(self):
        return self.cell.recurrent_regularizer

    @property
    def bias_regularizer(self):
        return self.cell.bias_regularizer

    @property
    def kernel_constraint(self):
        return self.cell.kernel_constraint

    @property
    def recurrent_constraint(self):
        return self.cell.recurrent_constraint

    @property
    def bias_constraint(self):
        return self.cell.bias_constraint

    @property
    def dropout(self):
        return self.cell.dropout

    @property
    def recurrent_dropout(self):
        return self.cell.recurrent_dropout

    def get_config(self):
        config = {
            "units": self.units,
            "activation": activations.serialize(self.activation),
            "use_bias": self.use_bias,
            "kernel_initializer": initializers.serialize(
                self.kernel_initializer
            ),
            "recurrent_initializer": initializers.serialize(
                self.recurrent_initializer
            ),
            "bias_initializer": initializers.serialize(self.bias_initializer),
            "kernel_regularizer": regularizers.serialize(
                self.kernel_regularizer
            ),
            "recurrent_regularizer": regularizers.serialize(
                self.recurrent_regularizer
            ),
            "bias_regularizer": regularizers.serialize(self.bias_regularizer),
            "activity_regularizer": regularizers.serialize(
                self.activity_regularizer
            ),
            "kernel_constraint": constraints.serialize(self.kernel_constraint),
            "recurrent_constraint": constraints.serialize(
                self.recurrent_constraint
            ),
            "bias_constraint": constraints.serialize(self.bias_constraint),
            "dropout": self.dropout,
            "recurrent_dropout": self.recurrent_dropout,
        }
        base_config = super().get_config()
        del base_config["cell"]
        return {**base_config, **config}

    @classmethod
    def from_config(cls, config):
        return cls(**config)
keras/src/layers/rnn/conv_lstm.py:110:        **kwargs,
keras/src/layers/rnn/conv_lstm.py:112:        super().__init__(**kwargs)
keras/src/layers/rnn/conv_lstm.py:204:                def bias_initializer(_, *args, **kwargs):
keras/src/layers/rnn/conv_lstm.py:208:                                (self.filters,), *args, **kwargs
keras/src/layers/rnn/conv_lstm.py:211:                                (self.filters,), *args, **kwargs
keras/src/layers/rnn/conv_lstm.py:214:                                (self.filters * 2,), *args, **kwargs
keras/src/layers/rnn/conv_lstm.py:487:        **kwargs,
keras/src/layers/rnn/conv_lstm.py:514:            dtype=kwargs.get("dtype"),
keras/src/layers/rnn/conv_lstm.py:522:            **kwargs,
keras/src/layers/rnn/conv_lstm1d.py:152:        **kwargs
keras/src/layers/rnn/conv_lstm1d.py:183:            **kwargs
keras/src/layers/rnn/conv_lstm1d_test.py:16:            init_kwargs={"filters": 5, "kernel_size": 3, "padding": "same"},
keras/src/layers/rnn/conv_lstm1d_test.py:25:            init_kwargs={
keras/src/layers/rnn/conv_lstm1d_test.py:32:            call_kwargs={"training": True},
keras/src/layers/rnn/conv_lstm1d_test.py:40:            init_kwargs={
keras/src/layers/rnn/conv_lstm2d.py:152:        **kwargs
keras/src/layers/rnn/conv_lstm2d.py:183:            **kwargs
keras/src/layers/rnn/conv_lstm2d_test.py:16:            init_kwargs={"filters": 5, "kernel_size": 3, "padding": "same"},
keras/src/layers/rnn/conv_lstm2d_test.py:27:            init_kwargs={
keras/src/layers/rnn/conv_lstm2d_test.py:34:            call_kwargs={"training": True},
keras/src/layers/rnn/conv_lstm2d_test.py:44:            init_kwargs={
keras/src/layers/rnn/conv_lstm3d.py:151:        **kwargs
keras/src/layers/rnn/conv_lstm3d.py:182:            **kwargs
keras/src/layers/rnn/conv_lstm3d_test.py:16:            init_kwargs={"filters": 5, "kernel_size": 3, "padding": "same"},
keras/src/layers/rnn/conv_lstm3d_test.py:29:            init_kwargs={
keras/src/layers/rnn/conv_lstm3d_test.py:38:            call_kwargs={"training": True},
keras/src/layers/rnn/conv_lstm3d_test.py:48:            init_kwargs={
keras/src/layers/rnn/rnn.py:142:        def __init__(self, units, **kwargs):
keras/src/layers/rnn/rnn.py:143:            super().__init__(**kwargs)
keras/src/layers/rnn/rnn.py:188:        **kwargs,
keras/src/layers/rnn/rnn.py:204:        super().__init__(**kwargs)
keras/src/layers/rnn/rnn.py:333:        cell_kwargs = {}
keras/src/layers/rnn/rnn.py:335:            cell_kwargs["training"] = training
keras/src/layers/rnn/rnn.py:338:            output, new_states = self.cell(inputs, states, **cell_kwargs)
keras/src/layers/rnn/bidirectional.py:89:        **kwargs,
keras/src/layers/rnn/bidirectional.py:107:        super().__init__(**kwargs)
keras/src/layers/rnn/bidirectional.py:199:        kwargs = {}
keras/src/layers/rnn/bidirectional.py:201:            kwargs["training"] = training
keras/src/layers/rnn/bidirectional.py:203:            kwargs["mask"] = mask
keras/src/layers/rnn/bidirectional.py:219:            forward_inputs, initial_state=forward_state, **kwargs
keras/src/layers/rnn/bidirectional.py:222:            backward_inputs, initial_state=backward_state, **kwargs

~~~

#### 6. bash

~~~
cd /testbed; cat keras/src/layers/rnn/gru_test.py; sed -n 1,60p keras/src/layers/rnn/lstm_test.py; cat keras/src/layers/rnn/simple_rnn_test.py | tail -60
~~~

**Result 6**

~~~
exit code 0, 0.2s
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import initializers
from keras.src import layers
from keras.src import testing


class GRUTest(testing.TestCase, parameterized.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_basics(self):
        self.run_layer_test(
            layers.GRU,
            init_kwargs={"units": 3, "dropout": 0.5, "recurrent_dropout": 0.5},
            input_shape=(3, 2, 4),
            call_kwargs={"training": True},
            expected_output_shape=(3, 3),
            expected_num_trainable_weights=3,
            expected_num_non_trainable_weights=0,
            supports_masking=True,
        )
        self.run_layer_test(
            layers.GRU,
            init_kwargs={
                "units": 3,
                "return_sequences": True,
                "bias_regularizer": "l1",
                "kernel_regularizer": "l2",
                "recurrent_regularizer": "l2",
            },
            input_shape=(3, 2, 4),
            expected_output_shape=(3, 2, 3),
            expected_num_losses=3,
            expected_num_trainable_weights=3,
            expected_num_non_trainable_weights=0,
            supports_masking=True,
        )

    @parameterized.parameters([1, 2])
    def test_correctness(self, implementation):
        sequence = np.arange(72).reshape((3, 6, 4)).astype("float32")
        layer = layers.GRU(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.5217289, 0.5217289, 0.5217289],
                    [0.6371659, 0.6371659, 0.6371659],
                    [0.39384964, 0.39384964, 0.3938496],
                ]
            ),
            output,
        )

        layer = layers.GRU(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            go_backwards=True,
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.24406259, 0.24406259, 0.24406259],
                    [0.611516, 0.611516, 0.611516],
                    [0.3928808, 0.3928808, 0.3928808],
                ]
            ),
            output,
        )

        layer = layers.GRU(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            unroll=True,
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.5217289, 0.5217289, 0.5217289],
                    [0.6371659, 0.6371659, 0.6371659],
                    [0.39384964, 0.39384964, 0.3938496],
                ]
            ),
            output,
        )

        layer = layers.GRU(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            reset_after=False,
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.51447755, 0.51447755, 0.51447755],
                    [0.6426879, 0.6426879, 0.6426879],
                    [0.40208298, 0.40208298, 0.40208298],
                ]
            ),
            output,
        )

        layer = layers.GRU(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            use_bias=False,
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.49988455, 0.49988455, 0.49988455],
                    [0.64701194, 0.64701194, 0.64701194],
                    [0.4103359, 0.4103359, 0.4103359],
                ]
            ),
            output,
        )

    def test_statefulness(self):
        sequence = np.arange(24).reshape((2, 3, 4)).astype("float32")
        layer = layers.GRU(
            4,
            stateful=True,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
        )
        layer(sequence)
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.29542392, 0.29542392, 0.29542392, 0.29542392],
                    [0.5885018, 0.5885018, 0.5885018, 0.5885018],
                ]
            ),
            output,
        )
        layer.reset_state()
        layer(sequence)
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.29542392, 0.29542392, 0.29542392, 0.29542392],
                    [0.5885018, 0.5885018, 0.5885018, 0.5885018],
                ]
            ),
            output,
        )

    def test_pass_initial_state(self):
        sequence = np.arange(24).reshape((2, 4, 3)).astype("float32")
        initial_state = np.arange(4).reshape((2, 2)).astype("float32")
        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
        )
        output = layer(sequence, initial_state=initial_state)
        self.assertAllClose(
            np.array([[0.23774096, 0.33508456], [0.83659905, 1.0227708]]),
            output,
        )

        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            go_backwards=True,
        )
        output = layer(sequence, initial_state=initial_state)
        self.assertAllClose(
            np.array([[0.13486053, 0.23261218], [0.78257304, 0.9691353]]),
            output,
        )

    def test_masking(self):
        sequence = np.arange(24).reshape((2, 4, 3)).astype("float32")
        mask = np.array([[True, True, False, True], [True, False, False, True]])
        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            unroll=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array([[0.19393763, 0.19393763], [0.30818558, 0.30818558]]),
            output,
        )

        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            return_sequences=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array(
                [
                    [0.03606692, 0.03606692],
                    [0.09497581, 0.09497581],
                    [0.09497581, 0.09497581],
                    [0.19393763, 0.19393763],
                ],
            ),
            output[0],
        )
        self.assertAllClose(
            np.array(
                [
                    [0.16051409, 0.16051409],
                    [0.16051409, 0.16051409],
                    [0.16051409, 0.16051409],
                    [0.30818558, 0.30818558],
                ],
            ),
            output[1],
        )

        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            return_sequences=True,
            zero_output_for_mask=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array(
                [
                    [0.03606692, 0.03606692],
                    [0.09497581, 0.09497581],
                    [0.0, 0.0],
                    [0.19393763, 0.19393763],
                ],
            ),
            output[0],
        )
        self.assertAllClose(
            np.array(
                [
                    [0.16051409, 0.16051409],
                    [0.0, 0.0],
                    [0.0, 0.0],
                    [0.30818558, 0.30818558],
                ],
            ),
            output[1],
        )

        layer = layers.GRU(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            go_backwards=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array([[0.11669192, 0.11669192], [0.28380975, 0.28380975]]),
            output,
        )
import numpy as np
import pytest
from absl.testing import parameterized

from keras.src import initializers
from keras.src import layers
from keras.src import testing


class LSTMTest(testing.TestCase, parameterized.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_basics(self):
        self.run_layer_test(
            layers.LSTM,
            init_kwargs={"units": 3, "dropout": 0.5, "recurrent_dropout": 0.5},
            input_shape=(3, 2, 4),
            call_kwargs={"training": True},
            expected_output_shape=(3, 3),
            expected_num_trainable_weights=3,
            expected_num_non_trainable_weights=0,
            supports_masking=True,
        )
        self.run_layer_test(
            layers.LSTM,
            init_kwargs={
                "units": 3,
                "return_sequences": True,
                "bias_regularizer": "l1",
                "kernel_regularizer": "l2",
                "recurrent_regularizer": "l2",
            },
            input_shape=(3, 2, 4),
            expected_output_shape=(3, 2, 3),
            expected_num_losses=3,
            expected_num_trainable_weights=3,
            expected_num_non_trainable_weights=0,
            supports_masking=True,
        )

    @parameterized.parameters([1, 2])
    def test_correctness(self, implementation):
        sequence = np.arange(72).reshape((3, 6, 4)).astype("float32")
        layer = layers.LSTM(
            3,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            implementation=implementation,
        )
        output = layer(sequence)
        self.assertAllClose(
            np.array(
                [
                    [0.6288687, 0.6288687, 0.6288687],
                    [0.86899155, 0.86899155, 0.86899155],
                    [0.9460773, 0.9460773, 0.9460773],
                ]
            ),
            output,
        )
            np.array(
                [
                    [0.3969304, 0.3969304],
                    [0.3969304, 0.3969304],
                    [0.3969304, 0.3969304],
                    [0.608085, 0.608085],
                ],
            ),
            output[1],
        )

        layer = layers.SimpleRNN(
            2,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            return_sequences=True,
            zero_output_for_mask=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array(
                [
                    [0.0599281, 0.0599281],
                    [0.15122814, 0.15122814],
                    [0.0, 0.0],
                    [0.32394567, 0.32394567],
                ],
            ),
            output[0],
        )
        self.assertAllClose(
            np.array(
                [
                    [0.3969304, 0.3969304],
                    [0.0, 0.0],
                    [0.0, 0.0],
                    [0.608085, 0.608085],
                ],
            ),
            output[1],
        )

        layer = layers.SimpleRNN(
            4,
            kernel_initializer=initializers.Constant(0.01),
            recurrent_initializer=initializers.Constant(0.02),
            bias_initializer=initializers.Constant(0.03),
            go_backwards=True,
        )
        output = layer(sequence, mask=mask)
        self.assertAllClose(
            np.array(
                [
                    [0.07376196, 0.07376196, 0.07376196, 0.07376196],
                    [0.43645123, 0.43645123, 0.43645123, 0.43645123],
                ]
            ),
            output,
        )

~~~

#### 7. bash

~~~
cd /testbed; sed -n 300,360p keras/src/initializers/random_initializers.py; sed -n 600,720p keras/src/initializers/random_initializers.py; grep -n "export" -A4 keras/src/initializers/constant_initializers.py; grep -rn "rthogonal" keras/api | head -20; git ls-files keras/api | head; cat keras/src/legacy/saving/saving_utils.py | head -120; python -c "
import tf_keras,keras;print(tf_keras.__version__,keras.__file__)"
~~~

**Result 7**

~~~
exit code 1, 0.3s
        return {
            "scale": self.scale,
            "mode": self.mode,
            "distribution": self.distribution,
            "seed": seed_config,
        }


@keras_export(
    [
        "keras.initializers.GlorotUniform",
        "keras.initializers.glorot_uniform",
    ]
)
class GlorotUniform(VarianceScaling):
    """The Glorot uniform initializer, also called Xavier uniform initializer.

    Draws samples from a uniform distribution within `[-limit, limit]`, where
    `limit = sqrt(6 / (fan_in + fan_out))` (`fan_in` is the number of input
    units in the weight tensor and `fan_out` is the number of output units).

    Examples:

    >>> # Standalone usage:
    >>> initializer = GlorotUniform()
    >>> values = initializer(shape=(2, 2))

    >>> # Usage in a Keras layer:
    >>> initializer = GlorotUniform()
    >>> layer = Dense(3, kernel_initializer=initializer)

    Args:
        seed: A Python integer or instance of
            `keras.backend.SeedGenerator`.
            Used to make the behavior of the initializer
            deterministic. Note that an initializer seeded with an integer
            or `None` (unseeded) will produce the same random values
            across multiple calls. To get different random values
            across multiple calls, use as seed an instance
            of `keras.backend.SeedGenerator`.

    Reference:

    - [Glorot et al., 2010](http://proceedings.mlr.press/v9/glorot10a.html)
    """

    def __init__(self, seed=None):
        super().__init__(
            scale=1.0, mode="fan_avg", distribution="uniform", seed=seed
        )

    def get_config(self):
        return {
            "seed": serialization_lib.serialize_keras_object(self._init_seed)
        }


@keras_export(
    [
        "keras.initializers.GlorotNormal",
        "keras.initializers.glorot_normal",
def compute_fans(shape):
    """Computes the number of input and output units for a weight shape.

    Args:
        shape: Integer shape tuple.

    Returns:
        A tuple of integer scalars: `(fan_in, fan_out)`.
    """
    shape = tuple(shape)
    if len(shape) < 1:  # Just to avoid errors for constants.
        fan_in = fan_out = 1
    elif len(shape) == 1:
        fan_in = fan_out = shape[0]
    elif len(shape) == 2:
        fan_in = shape[0]
        fan_out = shape[1]
    else:
        # Assuming convolution kernels (2D, 3D, or more).
        # kernel shape: (..., input_depth, depth)
        receptive_field_size = 1
        for dim in shape[:-2]:
            receptive_field_size *= dim
        fan_in = shape[-2] * receptive_field_size
        fan_out = shape[-1] * receptive_field_size
    return int(fan_in), int(fan_out)


@keras_export(
    [
        "keras.initializers.OrthogonalInitializer",
        "keras.initializers.Orthogonal",
        "keras.initializers.orthogonal",
    ]
)
class OrthogonalInitializer(Initializer):
    """Initializer that generates an orthogonal matrix.

    If the shape of the tensor to initialize is two-dimensional, it is
    initialized with an orthogonal matrix obtained from the QR decomposition of
    a matrix of random numbers drawn from a normal distribution. If the matrix
    has fewer rows than columns then the output will have orthogonal rows.
    Otherwise, the output will have orthogonal columns.

    If the shape of the tensor to initialize is more than two-dimensional,
    a matrix of shape `(shape[0] * ... * shape[n - 2], shape[n - 1])`
    is initialized, where `n` is the length of the shape vector.
    The matrix is subsequently reshaped to give a tensor of the desired shape.

    Examples:

    >>> # Standalone usage:
    >>> initializer = keras.initializers.Orthogonal()
    >>> values = initializer(shape=(2, 2))

    >>> # Usage in a Keras layer:
    >>> initializer = keras.initializers.Orthogonal()
    >>> layer = keras.layers.Dense(3, kernel_initializer=initializer)

    Args:
        gain: Multiplicative factor to apply to the orthogonal matrix.
        seed: A Python integer. Used to make the behavior of the initializer
            deterministic.

    Reference:

    - [Saxe et al., 2014](https://openreview.net/forum?id=_wzZwKpTDF_9C)
    """

    def __init__(self, gain=1.0, seed=None):
        self.gain = gain
        self._init_seed = seed
        self.seed = seed if seed is not None else random.make_default_seed()

    def __call__(self, shape, dtype=None):
        if len(shape) < 2:
            raise ValueError(
                "The tensor to initialize must be "
                "at least two-dimensional. Received: "
                f"shape={shape} of rank {len(shape)}."
            )

        # Flatten the input shape with the last dimension remaining
        # its original shape so it works for conv2d
        num_rows = 1
        for dim in shape[:-1]:
            num_rows *= dim
        num_cols = shape[-1]
        flat_shape = (max(num_cols, num_rows), min(num_cols, num_rows))

        # Generate a random matrix
        a = random.normal(flat_shape, seed=self.seed, dtype=dtype)
        # Compute the qr factorization
        q, r = ops.qr(a)
        # Make Q uniform
        d = ops.diag(r)
        q *= ops.sign(d)
        if num_rows < num_cols:
            q = ops.transpose(q)
        return self.gain * ops.reshape(q, shape)

    def get_config(self):
        seed_config = serialization_lib.serialize_keras_object(self._init_seed)
        return {"gain": self.gain, "seed": seed_config}
2:from keras.src.api_export import keras_export
3-from keras.src.backend import standardize_dtype
4-from keras.src.initializers.initializer import Initializer
5-from keras.src.saving import serialization_lib
6-
--
8:@keras_export(["keras.initializers.Constant", "keras.initializers.constant"])
9-class Constant(Initializer):
10-    """Initializer that generates tensors with constant values.
11-
12-    Only scalar values are allowed.
--
48:@keras_export(["keras.initializers.Zeros", "keras.initializers.zeros"])
49-class Zeros(Initializer):
50-    """Initializer that generates tensors initialized to 0.
51-
52-    Examples:
--
77:@keras_export(["keras.initializers.Ones", "keras.initializers.ones"])
78-class Ones(Initializer):
79-    """Initializer that generates tensors initialized to 1.
80-
81-    Also available via the shortcut function `ones`.
--
108:@keras_export(
109-    [
110-        "keras.initializers.IdentityInitializer",
111-        "keras.initializers.Identity",
112-        "keras.initializers.identity",
keras/api/_tf_keras/keras/initializers/__init__.py:42:from keras.src.initializers.random_initializers import OrthogonalInitializer
keras/api/_tf_keras/keras/initializers/__init__.py:44:    OrthogonalInitializer as Orthogonal,
keras/api/_tf_keras/keras/initializers/__init__.py:47:    OrthogonalInitializer as orthogonal,
keras/api/_tf_keras/keras/regularizers/__init__.py:16:from keras.src.regularizers.regularizers import OrthogonalRegularizer
keras/api/_tf_keras/keras/regularizers/__init__.py:18:    OrthogonalRegularizer as orthogonal_regularizer,
keras/api/initializers/__init__.py:42:from keras.src.initializers.random_initializers import OrthogonalInitializer
keras/api/initializers/__init__.py:44:    OrthogonalInitializer as Orthogonal,
keras/api/initializers/__init__.py:47:    OrthogonalInitializer as orthogonal,
keras/api/regularizers/__init__.py:16:from keras.src.regularizers.regularizers import OrthogonalRegularizer
keras/api/regularizers/__init__.py:18:    OrthogonalRegularizer as orthogonal_regularizer,
keras/api/__init__.py
keras/api/_tf_keras/__init__.py
keras/api/_tf_keras/keras/__init__.py
keras/api/_tf_keras/keras/activations/__init__.py
keras/api/_tf_keras/keras/applications/__init__.py
keras/api/_tf_keras/keras/applications/convnext/__init__.py
keras/api/_tf_keras/keras/applications/densenet/__init__.py
keras/api/_tf_keras/keras/applications/efficientnet/__init__.py
keras/api/_tf_keras/keras/applications/efficientnet_v2/__init__.py
keras/api/_tf_keras/keras/applications/imagenet_utils/__init__.py
import json
import threading

from absl import logging

from keras.src import backend
from keras.src import layers
from keras.src import losses
from keras.src import metrics as metrics_module
from keras.src import models
from keras.src import optimizers
from keras.src import tree
from keras.src.legacy.saving import serialization
from keras.src.saving import object_registration

MODULE_OBJECTS = threading.local()

# Legacy lambda arguments not found in Keras 3
LAMBDA_DEP_ARGS = (
    "module",
    "function_type",
    "output_shape_type",
    "output_shape_module",
)


def model_from_config(config, custom_objects=None):
    """Instantiates a Keras model from its config.

    Args:
        config: Configuration dictionary.
        custom_objects: Optional dictionary mapping names
            (strings) to custom classes or functions to be
            considered during deserialization.

    Returns:
        A Keras model instance (uncompiled).

    Raises:
        TypeError: if `config` is not a dictionary.
    """
    if isinstance(config, list):
        raise TypeError(
            "`model_from_config` expects a dictionary, not a list. "
            f"Received: config={config}. Did you meant to use "
            "`Sequential.from_config(config)`?"
        )

    global MODULE_OBJECTS

    if not hasattr(MODULE_OBJECTS, "ALL_OBJECTS"):
        MODULE_OBJECTS.ALL_OBJECTS = layers.__dict__
        MODULE_OBJECTS.ALL_OBJECTS["InputLayer"] = layers.InputLayer
        MODULE_OBJECTS.ALL_OBJECTS["Functional"] = models.Functional
        MODULE_OBJECTS.ALL_OBJECTS["Model"] = models.Model
        MODULE_OBJECTS.ALL_OBJECTS["Sequential"] = models.Sequential

    batch_input_shape = config["config"].pop("batch_input_shape", None)
    if batch_input_shape is not None:
        if config["class_name"] == "InputLayer":
            config["config"]["batch_shape"] = batch_input_shape
        else:
            config["config"]["input_shape"] = batch_input_shape

    axis = config["config"].pop("axis", None)
    if axis is not None and isinstance(axis, list) and len(axis) == 1:
        config["config"]["axis"] = int(axis[0])

    # Handle backwards compatibility for Keras lambdas
    if config["class_name"] == "Lambda":
        for dep_arg in LAMBDA_DEP_ARGS:
            _ = config["config"].pop(dep_arg, None)
        function_config = config["config"]["function"]
        if isinstance(function_config, list):
            function_dict = {"class_name": "__lambda__", "config": {}}
            function_dict["config"]["code"] = function_config[0]
            function_dict["config"]["defaults"] = function_config[1]
            function_dict["config"]["closure"] = function_config[2]
            config["config"]["function"] = function_dict

    # TODO(nkovela): Swap find and replace args during Keras 3.0 release
    # Replace keras refs with keras
    config = _find_replace_nested_dict(config, "keras.", "keras.")

    return serialization.deserialize_keras_object(
        config,
        module_objects=MODULE_OBJECTS.ALL_OBJECTS,
        custom_objects=custom_objects,
        printable_module_name="layer",
    )


def model_metadata(model, include_optimizer=True, require_config=True):
    """Returns a dictionary containing the model metadata."""
    from keras.src import __version__ as keras_version

    model_config = {"class_name": model.__class__.__name__}
    try:
        model_config["config"] = model.get_config()
    except NotImplementedError as e:
        if require_config:
            raise e

    metadata = dict(
        keras_version=str(keras_version),
        backend=backend.backend(),
        model_config=model_config,
    )
    if getattr(model, "optimizer", False) and include_optimizer:
        if model.compiled:
            training_config = model._compile_config.config
            training_config.pop("optimizer", None)  # Handled separately.
            metadata["training_config"] = _serialize_nested_config(
                training_config
            )
            optimizer_config = {
                "class_name": object_registration.get_registered_name(
                    model.optimizer.__class__
                ),
                "config": model.optimizer.get_config(),
Traceback (most recent call last):
  File "<string>", line 2, in <module>
ModuleNotFoundError: No module named 'tf_keras'

~~~

#### 8. bash

~~~
cd /testbed; sed -n 480,800p keras/src/saving/serialization_lib.py; git log --oneline -S'"implementation"' | cat; git log --oneline -S'time_major' -- keras | cat; grep -n "h5\|class.*Test\|def test" keras/src/legacy/saving/legacy_h5_format_test.py
~~~

**Result 8**

~~~
exit code 0, 2.8s
    }
    # Returns the `ModifiedMeanSquaredError` object
    deserialize_keras_object(dict_structure)
    ```

    Args:
        config: Python dict describing the object.
        custom_objects: Python dict containing a mapping between custom
            object names the corresponding classes or functions.
        safe_mode: Boolean, whether to disallow unsafe `lambda` deserialization.
            When `safe_mode=False`, loading an object has the potential to
            trigger arbitrary code execution. This argument is only
            applicable to the Keras v3 model format. Defaults to `True`.

    Returns:
        The object described by the `config` dictionary.
    """
    safe_scope_arg = in_safe_mode()  # Enforces SafeModeScope
    safe_mode = safe_scope_arg if safe_scope_arg is not None else safe_mode

    module_objects = kwargs.pop("module_objects", None)
    custom_objects = custom_objects or {}
    tlco = global_state.get_global_attribute("custom_objects_scope_dict", {})
    gco = object_registration.GLOBAL_CUSTOM_OBJECTS
    custom_objects = {**custom_objects, **tlco, **gco}

    if config is None:
        return None

    if (
        isinstance(config, str)
        and custom_objects
        and custom_objects.get(config) is not None
    ):
        # This is to deserialize plain functions which are serialized as
        # string names by legacy saving formats.
        return custom_objects[config]

    if isinstance(config, (list, tuple)):
        return [
            deserialize_keras_object(
                x, custom_objects=custom_objects, safe_mode=safe_mode
            )
            for x in config
        ]

    if module_objects is not None:
        inner_config, fn_module_name, has_custom_object = None, None, False

        if isinstance(config, dict):
            if "config" in config:
                inner_config = config["config"]
            if "class_name" not in config:
                raise ValueError(
                    f"Unknown `config` as a `dict`, config={config}"
                )

            # Check case where config is function or class and in custom objects
            if custom_objects and (
                config["class_name"] in custom_objects
                or config.get("registered_name") in custom_objects
                or (
                    isinstance(inner_config, str)
                    and inner_config in custom_objects
                )
            ):
                has_custom_object = True

            # Case where config is function but not in custom objects
            elif config["class_name"] == "function":
                fn_module_name = config["module"]
                if fn_module_name == "builtins":
                    config = config["config"]
                else:
                    config = config["registered_name"]

            # Case where config is class but not in custom objects
            else:
                if config.get("module", "_") is None:
                    raise TypeError(
                        "Cannot deserialize object of type "
                        f"`{config['class_name']}`. If "
                        f"`{config['class_name']}` is a custom class, please "
                        "register it using the "
                        "`@keras.saving.register_keras_serializable()` "
                        "decorator."
                    )
                config = config["class_name"]

        if not has_custom_object:
            # Return if not found in either module objects or custom objects
            if config not in module_objects:
                # Object has already been deserialized
                return config
            if isinstance(module_objects[config], types.FunctionType):
                return deserialize_keras_object(
                    serialize_with_public_fn(
                        module_objects[config], config, fn_module_name
                    ),
                    custom_objects=custom_objects,
                )
            return deserialize_keras_object(
                serialize_with_public_class(
                    module_objects[config], inner_config=inner_config
                ),
                custom_objects=custom_objects,
            )

    if isinstance(config, PLAIN_TYPES):
        return config
    if not isinstance(config, dict):
        raise TypeError(f"Could not parse config: {config}")

    if "class_name" not in config or "config" not in config:
        return {
            key: deserialize_keras_object(
                value, custom_objects=custom_objects, safe_mode=safe_mode
            )
            for key, value in config.items()
        }

    class_name = config["class_name"]
    inner_config = config["config"] or {}
    custom_objects = custom_objects or {}

    # Special cases:
    if class_name == "__keras_tensor__":
        obj = backend.KerasTensor(
            inner_config["shape"], dtype=inner_config["dtype"]
        )
        obj._pre_serialization_keras_history = inner_config["keras_history"]
        return obj

    if class_name == "__tensor__":
        return backend.convert_to_tensor(
            inner_config["value"], dtype=inner_config["dtype"]
        )
    if class_name == "__numpy__":
        return np.array(inner_config["value"], dtype=inner_config["dtype"])
    if config["class_name"] == "__bytes__":
        return inner_config["value"].encode("utf-8")
    if config["class_name"] == "__ellipsis__":
        return Ellipsis
    if config["class_name"] == "__slice__":
        return slice(
            deserialize_keras_object(
                inner_config["start"],
                custom_objects=custom_objects,
                safe_mode=safe_mode,
            ),
            deserialize_keras_object(
                inner_config["stop"],
                custom_objects=custom_objects,
                safe_mode=safe_mode,
            ),
            deserialize_keras_object(
                inner_config["step"],
                custom_objects=custom_objects,
                safe_mode=safe_mode,
            ),
        )
    if config["class_name"] == "__lambda__":
        if safe_mode:
            raise ValueError(
                "Requested the deserialization of a `lambda` object. "
                "This carries a potential risk of arbitrary code execution "
                "and thus it is disallowed by default. If you trust the "
                "source of the saved model, you can pass `safe_mode=False` to "
                "the loading function in order to allow `lambda` loading, "
                "or call `keras.config.enable_unsafe_deserialization()`."
            )
        return python_utils.func_load(inner_config["value"])
    if tf is not None and config["class_name"] == "__typespec__":
        obj = _retrieve_class_or_fn(
            config["spec_name"],
            config["registered_name"],
            config["module"],
            obj_type="class",
            full_config=config,
            custom_objects=custom_objects,
        )
        # Conversion to TensorShape and DType
        inner_config = map(
            lambda x: (
                tf.TensorShape(x)
                if isinstance(x, list)
                else (getattr(tf, x) if hasattr(tf.dtypes, str(x)) else x)
            ),
            inner_config,
        )
        return obj._deserialize(tuple(inner_config))

    # Below: classes and functions.
    module = config.get("module", None)
    registered_name = config.get("registered_name", class_name)

    if class_name == "function":
        fn_name = inner_config
        return _retrieve_class_or_fn(
            fn_name,
            registered_name,
            module,
            obj_type="function",
            full_config=config,
            custom_objects=custom_objects,
        )

    # Below, handling of all classes.
    # First, is it a shared object?
    if "shared_object_id" in config:
        obj = get_shared_object(config["shared_object_id"])
        if obj is not None:
            return obj

    cls = _retrieve_class_or_fn(
        class_name,
        registered_name,
        module,
        obj_type="class",
        full_config=config,
        custom_objects=custom_objects,
    )

    if isinstance(cls, types.FunctionType):
        return cls
    if not hasattr(cls, "from_config"):
        raise TypeError(
            f"Unable to reconstruct an instance of '{class_name}' because "
            f"the class is missing a `from_config()` method. "
            f"Full object config: {config}"
        )

    # Instantiate the class from its config inside a custom object scope
    # so that we can catch any custom objects that the config refers to.
    custom_obj_scope = object_registration.CustomObjectScope(custom_objects)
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
    return instance


def _retrieve_class_or_fn(
    name, registered_name, module, obj_type, full_config, custom_objects=None
):
    # If there is a custom object registered via
    # `register_keras_serializable()`, that takes precedence.
    if obj_type == "function":
        custom_obj = object_registration.get_registered_object(
            name, custom_objects=custom_objects
        )
    else:
        custom_obj = object_registration.get_registered_object(
            registered_name, custom_objects=custom_objects
        )
    if custom_obj is not None:
        return custom_obj

    if module:
        # If it's a Keras built-in object,
        # we cannot always use direct import, because the exported
        # module name might not match the package structure
        # (e.g. experimental symbols).
        if module == "keras" or module.startswith("keras."):
            api_name = module + "." + name

            obj = api_export.get_symbol_from_name(api_name)
            if obj is not None:
                return obj

        # Configs of Keras built-in functions do not contain identifying
        # information other than their name (e.g. 'acc' or 'tanh'). This special
        # case searches the Keras modules that contain built-ins to retrieve
        # the corresponding function from the identifying string.
        if obj_type == "function" and module == "builtins":
            for mod in BUILTIN_MODULES:
                obj = api_export.get_symbol_from_name(
                    "keras." + mod + "." + name
                )
                if obj is not None:
                    return obj

            # Retrieval of registered custom function in a package
            filtered_dict = {
                k: v
                for k, v in custom_objects.items()
                if k.endswith(full_config["config"])
            }
            if filtered_dict:
                return next(iter(filtered_dict.values()))

        # Otherwise, attempt to retrieve the class object given the `module`
        # and `class_name`. Import the module, find the class.
        try:
            mod = importlib.import_module(module)
        except ModuleNotFoundError:
            raise TypeError(
                f"Could not deserialize {obj_type} '{name}' because "
                f"its parent module {module} cannot be imported. "
2d40cb20b Adds CategoryEncoding layer, bincount op, and tests (#161)
ff0db1c03 Initialize expected modules and import torch early
cc1482d10 Add LSTM layer
ac9aadc47 Clearing existing files
84afc5193 Reformatting the codebase with black.
5d2ad76a6 Add API golden file for keras API endpoints.
f93ca5174 Sync OSS keras to head.
4fd825ddf Initial commit for tensorflow/python/keras to Github project keras-team/keras.
04cad4027 Only rely on CudnnRNNV3 in TF
2f90dab48 fix cudnn support
b451d660a Fix cudnn TF support
6a6e4f8ee CTC API for JAX (#18952)
d09e73d20 Fix LSTM performance on TF Backend (#18859)
b9be76a13 Convert Keras Core to Keras 3.
ac9aadc47 Clearing existing files
dd588d3c6 Use the fallback method for GRU and LSTM on ROCm if padded I/O is needed
6d882bb8e Update GRU and LSTM GPU functions for correct output format
62aab556c Refactor RNN classes such that V2 cells and layers no longer depend on V1 counterparts.
01c906c41 Reorganize RNN layers, cells and wrappers into smaller logically organized files hosted under an `rnn` directory.
5d2ad76a6 Add API golden file for keras API endpoints.
f1d2a776d Sync OSS keras to head.
35146d00b Sync OSS keras to head.
4fd825ddf Initial commit for tensorflow/python/keras to Github project keras-team/keras.
11:from keras.src.legacy.saving import legacy_h5_format
65:class LegacyH5WeightsTest(testing.TestCase):
70:        temp_filepath = os.path.join(self.get_temp_dir(), "weights.h5")
100:class LegacyH5WholeModelTest(testing.TestCase):
104:        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
105:        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
106:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
141:        temp_filepath = os.path.join(self.get_temp_dir(), "lambda_model.h5")
142:        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
143:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
156:        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
157:        legacy_h5_format.save_model_to_hdf5(
160:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
252:            temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
253:            legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
254:            loaded_model = legacy_h5_format.load_model_from_hdf5(
266:class LegacyH5BackwardsCompatTest(testing.TestCase):
270:        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
272:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
318:        temp_filepath = os.path.join(self.get_temp_dir(), "lambda_model.h5")
320:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
333:        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
335:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
434:        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
472:        loaded_model = legacy_h5_format.load_model_from_hdf5(
489:class DirectoryCreationTest(testing.TestCase):
496:        filepath = os.path.join(nested_dirpath, "model.h5")
498:        legacy_h5_format.save_model_to_hdf5(model, filepath)
500:        loaded_model = legacy_h5_format.load_model_from_hdf5(filepath)

~~~

#### 9. bash

~~~
cd /testbed; P=$(git rev-parse ac9aadc47^); git ls-tree -r --name-only $P | grep -E "layers/rnn/(simple_rnn|gru|lstm|base_conv_lstm|conv_lstm2d).*py|initializers/__init__"; for f in simple_rnn gru lstm gru_lstm_utils base_rnn base_conv_lstm conv_lstm2d base_conv_rnn; do echo "== $f"; git show $P:keras/layers/rnn/$f.py 2>/dev/null| grep -n "implementation\"\|implementation'\|time_major\"\|def from_config\|def get_config" -A2; done; git show $P:keras/initializers/__init__.py | sed -n 30,140p
~~~

**Result 9**

~~~
exit code 0, 0.5s
keras/initializers/__init__.py
keras/layers/rnn/base_conv_lstm.py
keras/layers/rnn/conv_lstm2d.py
keras/layers/rnn/gru.py
keras/layers/rnn/gru_lstm_test.py
keras/layers/rnn/gru_lstm_utils.py
keras/layers/rnn/gru_test.py
keras/layers/rnn/gru_v1.py
keras/layers/rnn/gru_v1_test.py
keras/layers/rnn/lstm.py
keras/layers/rnn/lstm_test.py
keras/layers/rnn/lstm_v1.py
keras/layers/rnn/lstm_v1_test.py
keras/layers/rnn/simple_rnn.py
keras/layers/rnn/simple_rnn_test.py
== simple_rnn
221:    def get_config(self):
222-        config = {
223-            "units": self.units,
--
365:        if "implementation" in kwargs:
366:            kwargs.pop("implementation")
367-            logging.warning(
368-                "The `implementation` argument "
--
471:    def get_config(self):
472-        config = {
473-            "units": self.units,
--
507:    def from_config(cls, config):
508:        if "implementation" in config:
509:            config.pop("implementation")
510-        return cls(**config)
== gru
173:        implementation = kwargs.pop("implementation", 2)
174-        if self.recurrent_dropout != 0 and implementation != 1:
175-            logging.debug(RECURRENT_DROPOUT_WARNING_MSG)
--
352:    def get_config(self):
353-        config = {
354-            "units": self.units,
--
381:            "implementation": self.implementation,
382-            "reset_after": self.reset_after,
383-        }
--
553:        implementation = kwargs.pop("implementation", 2)
554-        if implementation == 0:
555-            logging.warning(
--
767:    def get_config(self):
768-        config = {
769-            "units": self.units,
--
799:            "implementation": self.implementation,
800-            "reset_after": self.reset_after,
801-        }
--
808:    def from_config(cls, config):
809:        if "implementation" in config and config["implementation"] == 0:
810:            config["implementation"] = 1
811-        return cls(**config)
812-
--
836:                "time_major": self.time_major,
837-                "go_backwards": self.go_backwards,
838-                "sequence_lengths": sequence_lengths,
--
857:                "time_major": self.time_major,
858-                "go_backwards": self.go_backwards,
859-                "sequence_lengths": sequence_lengths,
--
1197:        "time_major": time_major,
1198-        "go_backwards": go_backwards,
1199-        "sequence_lengths": sequence_lengths,
--
1279:            "time_major": time_major,
1280-            "go_backwards": go_backwards,
1281-        }
== lstm
177:        implementation = kwargs.pop("implementation", 2)
178-        if self.recurrent_dropout != 0 and implementation != 1:
179-            logging.debug(RECURRENT_DROPOUT_WARNING_MSG)
--
338:    def get_config(self):
339-        config = {
340-            "units": self.units,
--
368:            "implementation": self.implementation,
369-        }
370-        config.update(rnn_utils.config_for_enable_caching_device(self))
--
526:        implementation = kwargs.pop("implementation", 2)
527-        if implementation == 0:
528-            logging.warning(
--
671:                    "time_major": self.time_major,
672-                    "go_backwards": self.go_backwards,
673-                    "sequence_lengths": row_lengths,
--
700:                    "time_major": self.time_major,
701-                    "go_backwards": self.go_backwards,
702-                    "sequence_lengths": row_lengths,
--
847:    def get_config(self):
848-        config = {
849-            "units": self.units,
--
880:            "implementation": self.implementation,
881-        }
882-        config.update(rnn_utils.config_for_enable_caching_device(self.cell))
--
888:    def from_config(cls, config):
889:        if "implementation" in config and config["implementation"] == 0:
890:            config["implementation"] = 1
891-        return cls(**config)
892-
--
1235:        "time_major": time_major,
1236-        "go_backwards": go_backwards,
1237-        "sequence_lengths": sequence_lengths,
--
1321:            "time_major": time_major,
1322-            "go_backwards": go_backwards,
1323-        }
== gru_lstm_utils
69:            "time_major": self.time_major,
70-            "go_backwards": self.go_backwards,
71-            _FUNCTION_API_NAME_ATTRIBUTE: self.layer_name
== base_rnn
947:    def get_config(self):
948-        config = {
949-            "return_sequences": self.return_sequences,
--
954:            "time_major": self.time_major,
955-        }
956-        if self._num_constants:
--
966:    def from_config(cls, config, custom_objects=None):
967-        from keras.layers import deserialize as deserialize_layer
968-
== base_conv_lstm
319:    def get_config(self):
320-        config = {
321-            "filters": self.filters,
--
595:    def get_config(self):
596-        config = {
597-            "filters": self.filters,
--
639:    def from_config(cls, config):
640-        return cls(**config)
== conv_lstm2d
== base_conv_rnn
from tensorflow.python.ops import init_ops
from tensorflow.python.util.tf_export import keras_export

# LOCAL.ALL_OBJECTS is meant to be a global mutable. Hence we need to make it
# thread-local to avoid concurrent mutations.
LOCAL = threading.local()


def populate_deserializable_objects():
    """Populates dict ALL_OBJECTS with every built-in initializer."""
    global LOCAL
    if not hasattr(LOCAL, "ALL_OBJECTS"):
        LOCAL.ALL_OBJECTS = {}
        LOCAL.GENERATED_WITH_V2 = None

    if (
        LOCAL.ALL_OBJECTS
        and LOCAL.GENERATED_WITH_V2 == tf.__internal__.tf2.enabled()
    ):
        # Objects dict is already generated for the proper TF version:
        # do nothing.
        return

    LOCAL.ALL_OBJECTS = {}
    LOCAL.GENERATED_WITH_V2 = tf.__internal__.tf2.enabled()

    # Compatibility aliases (need to exist in both V1 and V2).
    LOCAL.ALL_OBJECTS["ConstantV2"] = initializers.Constant
    LOCAL.ALL_OBJECTS["GlorotNormalV2"] = initializers.GlorotNormal
    LOCAL.ALL_OBJECTS["GlorotUniformV2"] = initializers.GlorotUniform
    LOCAL.ALL_OBJECTS["HeNormalV2"] = initializers.HeNormal
    LOCAL.ALL_OBJECTS["HeUniformV2"] = initializers.HeUniform
    LOCAL.ALL_OBJECTS["IdentityV2"] = initializers.Identity
    LOCAL.ALL_OBJECTS["LecunNormalV2"] = initializers.LecunNormal
    LOCAL.ALL_OBJECTS["LecunUniformV2"] = initializers.LecunUniform
    LOCAL.ALL_OBJECTS["OnesV2"] = initializers.Ones
    LOCAL.ALL_OBJECTS["OrthogonalV2"] = initializers.Orthogonal
    LOCAL.ALL_OBJECTS["RandomNormalV2"] = initializers.RandomNormal
    LOCAL.ALL_OBJECTS["RandomUniformV2"] = initializers.RandomUniform
    LOCAL.ALL_OBJECTS["TruncatedNormalV2"] = initializers.TruncatedNormal
    LOCAL.ALL_OBJECTS["VarianceScalingV2"] = initializers.VarianceScaling
    LOCAL.ALL_OBJECTS["ZerosV2"] = initializers.Zeros

    # Out of an abundance of caution we also include these aliases that have
    # a non-zero probability of having been included in saved configs in the
    # past.
    LOCAL.ALL_OBJECTS["glorot_normalV2"] = initializers.GlorotNormal
    LOCAL.ALL_OBJECTS["glorot_uniformV2"] = initializers.GlorotUniform
    LOCAL.ALL_OBJECTS["he_normalV2"] = initializers.HeNormal
    LOCAL.ALL_OBJECTS["he_uniformV2"] = initializers.HeUniform
    LOCAL.ALL_OBJECTS["lecun_normalV2"] = initializers.LecunNormal
    LOCAL.ALL_OBJECTS["lecun_uniformV2"] = initializers.LecunUniform

    if tf.__internal__.tf2.enabled():
        # For V2, entries are generated automatically based on the content of
        # initializers.py.
        v2_objs = {}
        base_cls = initializers.Initializer
        generic_utils.populate_dict_with_module_objects(
            v2_objs,
            [initializers],
            obj_filter=lambda x: inspect.isclass(x) and issubclass(x, base_cls),
        )
        for key, value in v2_objs.items():
            LOCAL.ALL_OBJECTS[key] = value
            # Functional aliases.
            LOCAL.ALL_OBJECTS[generic_utils.to_snake_case(key)] = value
    else:
        # V1 initializers.
        v1_objs = {
            "Constant": tf.compat.v1.constant_initializer,
            "GlorotNormal": tf.compat.v1.glorot_normal_initializer,
            "GlorotUniform": tf.compat.v1.glorot_uniform_initializer,
            "Identity": tf.compat.v1.initializers.identity,
            "Ones": tf.compat.v1.ones_initializer,
            "Orthogonal": tf.compat.v1.orthogonal_initializer,
            "VarianceScaling": tf.compat.v1.variance_scaling_initializer,
            "Zeros": tf.compat.v1.zeros_initializer,
            "HeNormal": initializers_v1.HeNormal,
            "HeUniform": initializers_v1.HeUniform,
            "LecunNormal": initializers_v1.LecunNormal,
            "LecunUniform": initializers_v1.LecunUniform,
            "RandomNormal": initializers_v1.RandomNormal,
            "RandomUniform": initializers_v1.RandomUniform,
            "TruncatedNormal": initializers_v1.TruncatedNormal,
        }
        for key, value in v1_objs.items():
            LOCAL.ALL_OBJECTS[key] = value
            # Functional aliases.
            LOCAL.ALL_OBJECTS[generic_utils.to_snake_case(key)] = value

    # More compatibility aliases.
    LOCAL.ALL_OBJECTS["normal"] = LOCAL.ALL_OBJECTS["random_normal"]
    LOCAL.ALL_OBJECTS["uniform"] = LOCAL.ALL_OBJECTS["random_uniform"]
    LOCAL.ALL_OBJECTS["one"] = LOCAL.ALL_OBJECTS["ones"]
    LOCAL.ALL_OBJECTS["zero"] = LOCAL.ALL_OBJECTS["zeros"]


# For backwards compatibility, we populate this file with the objects
# from ALL_OBJECTS. We make no guarantees as to whether these objects will
# using their correct version.
populate_deserializable_objects()
globals().update(LOCAL.ALL_OBJECTS)

# Utility functions


@keras_export("keras.initializers.serialize")
def serialize(initializer, use_legacy_format=False):
    if use_legacy_format:
        return legacy_serialization.serialize_keras_object(initializer)

~~~

#### 10. bash

~~~
cd /testbed; sed -n 1,165p keras/src/legacy/saving/legacy_h5_format_test.py; cat keras/src/initializers/constant_initializers_test.py; for l in GRU LSTM SimpleRNN GRUCell LSTMCell SimpleRNNCell; do python -c "
from keras import layers
layers.$l(3,implementation=0);print('$l ok')" 2>&1 | tail -1; done
~~~

**Result 10**

~~~
exit code 0, 21.5s
import os

import numpy as np
import pytest

import keras
from keras.src import layers
from keras.src import models
from keras.src import ops
from keras.src import testing
from keras.src.legacy.saving import legacy_h5_format
from keras.src.saving import object_registration
from keras.src.saving import serialization_lib

# TODO: more thorough testing. Correctness depends
# on exact weight ordering for each layer, so we need
# to test across all types of layers.

# TODO: reenable tests after tf_keras is available.
tf_keras = None


def get_sequential_model(keras):
    return keras.Sequential(
        [
            keras.layers.Input((3,), batch_size=2),
            keras.layers.Dense(4, activation="relu"),
            keras.layers.BatchNormalization(
                moving_mean_initializer="uniform", gamma_initializer="uniform"
            ),
            keras.layers.Dense(5, activation="softmax"),
        ]
    )


def get_functional_model(keras):
    inputs = keras.Input((3,), batch_size=2)
    x = keras.layers.Dense(4, activation="relu")(inputs)
    residual = x
    x = keras.layers.BatchNormalization(
        moving_mean_initializer="uniform", gamma_initializer="uniform"
    )(x)
    x = keras.layers.Dense(4, activation="relu")(x)
    x = keras.layers.add([x, residual])
    outputs = keras.layers.Dense(5, activation="softmax")(x)
    return keras.Model(inputs, outputs)


def get_subclassed_model(keras):
    class MyModel(keras.Model):
        def __init__(self, **kwargs):
            super().__init__(**kwargs)
            self.dense_1 = keras.layers.Dense(3, activation="relu")
            self.dense_2 = keras.layers.Dense(1, activation="sigmoid")

        def call(self, x):
            return self.dense_2(self.dense_1(x))

    model = MyModel()
    model(np.random.random((2, 3)))
    return model


@pytest.mark.requires_trainable_backend
class LegacyH5WeightsTest(testing.TestCase):
    def _check_reloading_weights(self, ref_input, model, tf_keras_model):
        ref_output = tf_keras_model(ref_input)
        initial_weights = model.get_weights()
        # Check weights only file
        temp_filepath = os.path.join(self.get_temp_dir(), "weights.h5")
        tf_keras_model.save_weights(temp_filepath)
        model.load_weights(temp_filepath)
        output = model(ref_input)
        self.assertAllClose(ref_output, output, atol=1e-5)
        model.set_weights(initial_weights)
        model.load_weights(temp_filepath)
        output = model(ref_input)
        self.assertAllClose(ref_output, output, atol=1e-5)

    def DISABLED_test_sequential_model_weights(self):
        model = get_sequential_model(keras)
        tf_keras_model = get_sequential_model(tf_keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_weights(ref_input, model, tf_keras_model)

    def DISABLED_test_functional_model_weights(self):
        model = get_functional_model(keras)
        tf_keras_model = get_functional_model(tf_keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_weights(ref_input, model, tf_keras_model)

    def DISABLED_test_subclassed_model_weights(self):
        model = get_subclassed_model(keras)
        tf_keras_model = get_subclassed_model(tf_keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_weights(ref_input, model, tf_keras_model)


@pytest.mark.requires_trainable_backend
class LegacyH5WholeModelTest(testing.TestCase):
    def _check_reloading_model(self, ref_input, model):
        # Whole model file
        ref_output = model(ref_input)
        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
        output = loaded(ref_input)
        self.assertAllClose(ref_output, output, atol=1e-5)

    def DISABLED_test_sequential_model(self):
        model = get_sequential_model(keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_model(ref_input, model)

    def DISABLED_test_functional_model(self):
        model = get_functional_model(keras)
        ref_input = np.random.random((2, 3))
        self._check_reloading_model(ref_input, model)

    def DISABLED_test_compiled_model_with_various_layers(self):
        model = models.Sequential()
        model.add(layers.Dense(2, input_shape=(3,)))
        model.add(layers.RepeatVector(3))
        model.add(layers.TimeDistributed(layers.Dense(3)))

        model.compile(optimizer="rmsprop", loss="mse")
        ref_input = np.random.random((1, 3))
        self._check_reloading_model(ref_input, model)

    def DISABLED_test_saving_lambda(self):
        mean = ops.random.uniform((4, 2, 3))
        std = ops.abs(ops.random.uniform((4, 2, 3))) + 1e-5
        inputs = layers.Input(shape=(4, 2, 3))
        output = layers.Lambda(
            lambda image, mu, std: (image - mu) / std,
            arguments={"mu": mean, "std": std},
        )(inputs)
        model = models.Model(inputs, output)
        model.compile(loss="mse", optimizer="sgd", metrics=["acc"])

        temp_filepath = os.path.join(self.get_temp_dir(), "lambda_model.h5")
        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)

        self.assertAllClose(mean, loaded.layers[1].arguments["mu"])
        self.assertAllClose(std, loaded.layers[1].arguments["std"])

    def DISABLED_test_saving_include_optimizer_false(self):
        model = models.Sequential()
        model.add(layers.Dense(1))
        model.compile("adam", loss="mse")
        x, y = np.ones((10, 10)), np.ones((10, 1))
        model.fit(x, y)
        ref_output = model(x)

        temp_filepath = os.path.join(self.get_temp_dir(), "model.h5")
        legacy_h5_format.save_model_to_hdf5(
            model, temp_filepath, include_optimizer=False
        )
        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
        output = loaded(x)

        # Assert that optimizer does not exist in loaded model
        with self.assertRaises(AttributeError):
            _ = loaded.optimizer
import numpy as np

from keras.src import backend
from keras.src import initializers
from keras.src import testing


class ConstantInitializersTest(testing.TestCase):
    def test_zeros_initializer(self):
        shape = (3, 3)

        initializer = initializers.Zeros()
        values = initializer(shape=shape)
        self.assertEqual(values.shape, shape)
        np_values = backend.convert_to_numpy(values)
        self.assertAllClose(np_values, np.zeros(shape=shape))

        self.run_class_serialization_test(initializer)

    def test_ones_initializer(self):
        shape = (3, 3)

        initializer = initializers.Ones()
        values = initializer(shape=shape)
        self.assertEqual(values.shape, shape)
        np_values = backend.convert_to_numpy(values)
        self.assertAllClose(np_values, np.ones(shape=shape))

        self.run_class_serialization_test(initializer)

    def test_constant_initializer(self):
        shape = (3, 3)
        constant_value = 6.0

        initializer = initializers.Constant(value=constant_value)
        values = initializer(shape=shape)
        self.assertEqual(values.shape, shape)
        np_values = backend.convert_to_numpy(values)
        self.assertAllClose(
            np_values, np.full(shape=shape, fill_value=constant_value)
        )

        self.run_class_serialization_test(initializer)

    def test_constant_initializer_array_value(self):
        shape = (3, 3)
        constant_value = np.random.random((3, 3))

        initializer = initializers.Constant(value=constant_value)
        values = initializer(shape=shape)
        self.assertEqual(values.shape, shape)
        np_values = backend.convert_to_numpy(values)
        self.assertAllClose(
            np_values, np.full(shape=shape, fill_value=constant_value)
        )

        self.run_class_serialization_test(initializer)

    def test_identity_initializer(self):
        shape = (3, 3)
        gain = 2

        initializer = initializers.Identity(gain=gain)
        values = initializer(shape=shape)
        self.assertEqual(values.shape, shape)
        np_values = backend.convert_to_numpy(values)
        self.assertAllClose(np_values, np.eye(*shape) * gain)

        self.run_class_serialization_test(initializer)
ValueError: Unrecognized keyword arguments passed to GRU: {'implementation': 0}
LSTM ok
ValueError: Unrecognized keyword arguments passed to SimpleRNN: {'implementation': 0}
GRUCell ok
LSTMCell ok
ValueError: Unrecognized keyword arguments passed to SimpleRNNCell: {'implementation': 0}

~~~

**Solver note**

~~~
Two gaps turned up: the "Orthogonal" class name isn't registered, and GRU never passes implementation to its cell while SimpleRNN rejects it. I'm writing the tests first.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/keras/src/initializers/random_initializers_test.py",
 "old": "    def test_get_method(self):",
 "new": "    def test_orthogonal_legacy_class_name(self):\n        # Config written by Keras 2.\n        config = {\"class_name\": \"Orthogonal\", \"config\": {\"gain\": 2.0, \"seed\": 3}}\n        for fn in (initializers.get, initializers.deserialize):\n            initializer = fn(config)\n            self.assertIsInstance(\n                initializer, initializers.OrthogonalInitializer\n            )\n            self.assertEqual(initializer.gain, 2.0)\n            self.assertEqual(initializer.seed, 3)\n\n        initializer = initializers.get(\n            {\"class_name\": \"Orthogonal\", \"config\": {\"gain\": 1.0, \"seed\": None}}\n        )\n        self.assertIsInstance(initializer, initializers.OrthogonalInitializer)\n\n        for name in (\n            \"Orthogonal\",\n            \"orthogonal\",\n            \"OrthogonalInitializer\",\n            \"orthogonal_initializer\",\n        ):\n            self.assertIsInstance(\n                initializers.get(name), initializers.OrthogonalInitializer\n            )\n\n        # The serialized name is unchanged.\n        self.assertEqual(\n            initializers.serialize(initializer)[\"class_name\"],\n            \"OrthogonalInitializer\",\n        )\n\n    def test_get_method(self):"
}
~~~

**Result 11**

~~~
Edited /testbed/keras/src/initializers/random_initializers_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/keras/src/layers/rnn/gru_test.py",
 "old": "    def test_statefulness(self):",
 "new": "    def test_legacy_config(self):\n        # Config written by Keras 2.\n        layer = layers.GRU.from_config(\n            {\n                \"name\": \"decoder_gru0\",\n                \"trainable\": True,\n                \"return_sequences\": True,\n                \"return_state\": False,\n                \"go_backwards\": False,\n                \"stateful\": False,\n                \"unroll\": False,\n                \"implementation\": 0,\n                \"units\": 488,\n                \"activation\": \"tanh\",\n                \"recurrent_activation\": \"hard_sigmoid\",\n                \"use_bias\": True,\n                \"kernel_initializer\": {\n                    \"class_name\": \"VarianceScaling\",\n                    \"config\": {\n                        \"scale\": 1.0,\n                        \"mode\": \"fan_avg\",\n                        \"distribution\": \"uniform\",\n                        \"seed\": None,\n                    },\n                },\n                \"recurrent_initializer\": {\n                    \"class_name\": \"Orthogonal\",\n                    \"config\": {\"gain\": 1.0, \"seed\": None},\n                },\n                \"bias_initializer\": {\"class_name\": \"Zeros\", \"config\": {}},\n            }\n        )\n        self.assertIsInstance(\n            layer.recurrent_initializer, initializers.OrthogonalInitializer\n        )\n        output = layer(np.ones((2, 3, 4), dtype=\"float32\"))\n        self.assertEqual(tuple(output.shape), (2, 3, 488))\n\n    @parameterized.parameters([0, 1, 2])\n    def test_legacy_implementation_argument(self, implementation):\n        sequence = np.arange(72).reshape((3, 6, 4)).astype(\"float32\")\n        layer = layers.GRU(\n            3,\n            kernel_initializer=initializers.Constant(0.01),\n            recurrent_initializer=initializers.Constant(0.02),\n            bias_initializer=initializers.Constant(0.03),\n            use_cudnn=False,\n        )\n        config = layer.get_config()\n        config[\"implementation\"] = implementation\n        layer = layers.GRU.from_config(config)\n        self.assertEqual(layer.cell.implementation, implementation)\n        output = layer(sequence)\n        self.assertAllClose(\n            np.array(\n                [\n                    [0.5217289, 0.5217289, 0.5217289],\n                    [0.6371659, 0.6371659, 0.6371659],\n                    [0.39384964, 0.39384964, 0.3938496],\n                ]\n            ),\n            output,\n        )\n\n    def test_statefulness(self):"
}
~~~

**Result 12**

~~~
Edited /testbed/keras/src/layers/rnn/gru_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/src/layers/rnn/lstm_test.py",
 "old": "    def test_statefulness(self):",
 "new": "    @parameterized.parameters([0, 1, 2])\n    def test_legacy_implementation_argument(self, implementation):\n        sequence = np.arange(72).reshape((3, 6, 4)).astype(\"float32\")\n        layer = layers.LSTM(\n            3,\n            kernel_initializer=initializers.Constant(0.01),\n            recurrent_initializer=initializers.Constant(0.02),\n            bias_initializer=initializers.Constant(0.03),\n            use_cudnn=False,\n        )\n        config = layer.get_config()\n        config[\"implementation\"] = implementation\n        layer = layers.LSTM.from_config(config)\n        output = layer(sequence)\n        self.assertAllClose(\n            np.array(\n                [\n                    [0.6288687, 0.6288687, 0.6288687],\n                    [0.86899155, 0.86899155, 0.86899155],\n                    [0.9460773, 0.9460773, 0.9460773],\n                ]\n            ),\n            output,\n        )\n\n    def test_statefulness(self):"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/src/layers/rnn/lstm_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/src/layers/rnn/simple_rnn_test.py",
 "old": "    def test_statefulness(self):",
 "new": "    def test_legacy_implementation_argument(self):\n        sequence = np.arange(72).reshape((3, 6, 4)).astype(\"float32\")\n        layer = layers.SimpleRNN(\n            3,\n            kernel_initializer=initializers.Constant(0.01),\n            recurrent_initializer=initializers.Constant(0.02),\n            bias_initializer=initializers.Constant(0.03),\n        )\n        expected = layer(sequence)\n        config = layer.get_config()\n        config[\"implementation\"] = 0\n        layer = layers.SimpleRNN.from_config(config)\n        self.assertAllClose(expected, layer(sequence))\n\n        with self.assertRaisesRegex(ValueError, \"Unrecognized keyword\"):\n            layers.SimpleRNN(3, not_an_argument=0)\n\n    def test_statefulness(self):"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/src/layers/rnn/simple_rnn_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/keras/src/legacy/saving/legacy_h5_format_test.py",
 "old": "@pytest.mark.requires_trainable_backend\nclass LegacyH5BackwardsCompatTest(testing.TestCase):",
 "new": "@pytest.mark.requires_trainable_backend\nclass LegacyH5RNNConfigTest(testing.TestCase, parameterized.TestCase):\n    @parameterized.parameters([\"GRU\", \"LSTM\", \"SimpleRNN\"])\n    def test_keras_2_rnn_config(self, class_name):\n        model = models.Sequential(\n            [\n                layers.Input((3, 4)),\n                getattr(layers, class_name)(5, name=\"rnn\"),\n            ]\n        )\n        ref_input = np.random.random((2, 3, 4)).astype(\"float32\")\n        ref_output = model(ref_input)\n        temp_filepath = os.path.join(self.get_temp_dir(), \"model.h5\")\n        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)\n\n        # Rewrite the layer config the way Keras 2 wrote it.\n        with h5py.File(temp_filepath, \"r+\") as f:\n            model_config = json.loads(f.attrs[\"model_config\"])\n            rnn_config = model_config[\"config\"][\"layers\"][-1][\"config\"]\n            rnn_config[\"implementation\"] = 0\n            rnn_config[\"recurrent_initializer\"] = {\n                \"class_name\": \"Orthogonal\",\n                \"config\": {\"gain\": 1.0, \"seed\": None},\n            }\n            f.attrs[\"model_config\"] = json.dumps(model_config).encode(\"utf8\")\n\n        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)\n        self.assertAllClose(ref_output, loaded(ref_input), atol=1e-5)\n\n\n@pytest.mark.requires_trainable_backend\nclass LegacyH5BackwardsCompatTest(testing.TestCase):"
}
~~~

**Result 15**

~~~
Edited /testbed/keras/src/legacy/saving/legacy_h5_format_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/keras/src/legacy/saving/legacy_h5_format_test.py",
 "old": "import os\n\nimport numpy as np\nimport pytest\n",
 "new": "import json\nimport os\n\nimport h5py\nimport numpy as np\nimport pytest\nfrom absl.testing import parameterized\n"
}
~~~

**Result 16**

~~~
Edited /testbed/keras/src/legacy/saving/legacy_h5_format_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/initializers keras/src/layers/rnn/{gru,lstm,simple_rnn}_test.py keras/src/legacy/saving 2>&1 | grep -E \"^(FAILED|E  )|passed|failed\"",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
exit code 0, 9.5s
E           ValueError: Could not interpret initializer identifier: {'class_name': 'Orthogonal', 'config': {'gain': 2.0, 'seed': 3}}
E           ValueError: Could not interpret initializer identifier: {'class_name': 'Orthogonal', 'config': {'gain': 1.0, 'seed': None}}
                f"passed to {self.__class__.__name__}: {kwargs}"
E           ValueError: Unrecognized keyword arguments passed to GRU: {'implementation': 0}
                f"passed to {self.__class__.__name__}: {kwargs}"
E           ValueError: Unrecognized keyword arguments passed to GRU: {'implementation': 1}
                f"passed to {self.__class__.__name__}: {kwargs}"
E           ValueError: Unrecognized keyword arguments passed to GRU: {'implementation': 2}
                f"passed to {self.__class__.__name__}: {kwargs}"
E           ValueError: Unrecognized keyword arguments passed to SimpleRNN: {'implementation': 0}
E           ValueError: Could not interpret initializer identifier: {'class_name': 'Orthogonal', 'config': {'gain': 1.0, 'seed': None}}
E           ValueError: Could not interpret initializer identifier: {'class_name': 'Orthogonal', 'config': {'gain': 1.0, 'seed': None}}
E           ValueError: Could not interpret initializer identifier: {'class_name': 'Orthogonal', 'config': {'gain': 1.0, 'seed': None}}
FAILED keras/src/initializers/random_initializers_test.py::InitializersTest::test_orthogonal_legacy_class_name
FAILED keras/src/layers/rnn/gru_test.py::GRUTest::test_legacy_config - ValueE...
FAILED keras/src/layers/rnn/gru_test.py::GRUTest::test_legacy_implementation_argument0
FAILED keras/src/layers/rnn/gru_test.py::GRUTest::test_legacy_implementation_argument1
FAILED keras/src/layers/rnn/gru_test.py::GRUTest::test_legacy_implementation_argument2
FAILED keras/src/layers/rnn/simple_rnn_test.py::SimpleRNNTest::test_legacy_implementation_argument
FAILED keras/src/legacy/saving/legacy_h5_format_test.py::LegacyH5RNNConfigTest::test_keras_2_rnn_config0
FAILED keras/src/legacy/saving/legacy_h5_format_test.py::LegacyH5RNNConfigTest::test_keras_2_rnn_config1
FAILED keras/src/legacy/saving/legacy_h5_format_test.py::LegacyH5RNNConfigTest::test_keras_2_rnn_config2
========================= 9 failed, 40 passed in 5.67s =========================

~~~

**Assistant**

~~~
The new tests fail with the two errors from the issue. Now the fix.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/keras/src/initializers/__init__.py",
 "old": "        \"orthogonal\": OrthogonalInitializer,\n",
 "new": "        \"orthogonal\": OrthogonalInitializer,\n        \"Orthogonal\": OrthogonalInitializer,  # Legacy class name\n"
}
~~~

**Result 18**

~~~
Edited /testbed/keras/src/initializers/__init__.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/keras/src/layers/rnn/gru.py",
 "old": "            name=\"gru_cell\",\n            seed=seed,\n        )",
 "new": "            name=\"gru_cell\",\n            seed=seed,\n            implementation=kwargs.pop(\"implementation\", 2),\n        )"
}
~~~

**Result 19**

~~~
Edited /testbed/keras/src/layers/rnn/gru.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/keras/src/layers/rnn/simple_rnn.py",
 "old": "        **kwargs,\n    ):\n        cell = SimpleRNNCell(",
 "new": "        **kwargs,\n    ):\n        # Legacy argument, accepted for backwards compatibility. It has no\n        # effect, since `SimpleRNNCell` has a single implementation.\n        kwargs.pop(\"implementation\", None)\n        cell = SimpleRNNCell("
}
~~~

**Result 20**

~~~
Edited /testbed/keras/src/layers/rnn/simple_rnn.py (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/initializers keras/src/layers/rnn keras/src/legacy keras/src/saving 2>&1 | grep -E \"^(FAILED|E  )|passed|failed\"; git diff -- keras/src/initializers/__init__.py keras/src/layers/rnn/gru.py keras/src/layers/rnn/simple_rnn.py; python -c \"\nfrom keras import layers\nlayers.GRU(3,time_major=False)\" 2>&1 | tail -1",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 36.7s
============================= 176 passed in 29.48s =============================
diff --git a/keras/src/initializers/__init__.py b/keras/src/initializers/__init__.py
index af46b7ff9..6cfe9f9df 100644
--- a/keras/src/initializers/__init__.py
+++ b/keras/src/initializers/__init__.py
@@ -49,6 +49,7 @@ ALL_OBJECTS_DICT.update(
         "uniform": RandomUniform,
         "normal": RandomNormal,
         "orthogonal": OrthogonalInitializer,
+        "Orthogonal": OrthogonalInitializer,  # Legacy class name
         "one": Ones,
         "zero": Zeros,
     }
diff --git a/keras/src/layers/rnn/gru.py b/keras/src/layers/rnn/gru.py
index 8a516d0b4..7372d769b 100644
--- a/keras/src/layers/rnn/gru.py
+++ b/keras/src/layers/rnn/gru.py
@@ -500,6 +500,7 @@ class GRU(RNN):
             trainable=kwargs.get("trainable", True),
             name="gru_cell",
             seed=seed,
+            implementation=kwargs.pop("implementation", 2),
         )
         super().__init__(
             cell,
diff --git a/keras/src/layers/rnn/simple_rnn.py b/keras/src/layers/rnn/simple_rnn.py
index 79105f153..159faab79 100644
--- a/keras/src/layers/rnn/simple_rnn.py
+++ b/keras/src/layers/rnn/simple_rnn.py
@@ -319,6 +319,9 @@ class SimpleRNN(RNN):
         seed=None,
         **kwargs,
     ):
+        # Legacy argument, accepted for backwards compatibility. It has no
+        # effect, since `SimpleRNNCell` has a single implementation.
+        kwargs.pop("implementation", None)
         cell = SimpleRNNCell(
             units,
             activation=activation,
ValueError: Unrecognized keyword arguments passed to GRU: {'time_major': False}

~~~

**Assistant**

~~~
Both errors from the issue are fixed. The issue's GRU config now deserializes without needing `custom_objects`. The initializer, RNN, legacy and saving tests all pass, including the new ones.

**Changes**
- **`keras/src/initializers/__init__.py`**: `"Orthogonal"`, the class name Keras 2 wrote, now resolves to `OrthogonalInitializer`. The name Keras 3 writes when saving is unchanged.
- **`keras/src/layers/rnn/gru.py`**: `GRU` now accepts `implementation` and passes it to its `GRUCell`, as `LSTM` already did.
- **`keras/src/layers/rnn/simple_rnn.py`**: `SimpleRNN` had the same problem. It now accepts `implementation` and ignores it, as Keras 2 did. Other unknown arguments still raise an error.

**Tests**
- I added tests for the issue's exact GRU config, the `Orthogonal` name in its different forms, and `implementation` on GRU, LSTM and SimpleRNN.
- There is also an h5 save and load test for each of the three layers. `tf_keras` isn't installed here, so it uses a file saved by Keras 3 with its config rewritten in Keras 2 style. I haven't tried a real Keras 2 file.

**Related problems I left alone**
- **`time_major`**: later Keras 2 versions also save `time_major: false` for these layers, and Keras 3 still rejects it. The config in the issue doesn't have it, but other old files will hit this.
- **`reset_after`**: the issue's snippet is cut off, so I can't tell whether the file sets this for its GRUs. If it's missing, Keras 3 assumes `True`. A model trained with `reset_after=False` would then expect a different bias shape and could fail when loading weights.
~~~

Session completed.
