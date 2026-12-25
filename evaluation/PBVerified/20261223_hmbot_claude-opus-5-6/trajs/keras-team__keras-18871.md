# keras-team__keras-18871

Local evaluation result: unresolved.

Submitted patch SHA-256: `1f0d1af399567d91c150704539cc55e15ddb5eeda147fa602dd856d31e031947`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat keras/saving/saving_api.py; sed -n 1,30p keras/models/model.py; sed -n 255,420p keras/models/model.py; cat keras/saving/saving_api_test.py
~~~

**Result 1**

~~~
exit code 0, 0.6s
10252a9e7 Add a `force_download` arg to `get_file` (#18868)
8954e5e3e [TODO] : Complete test for orthogonal regularizer (#18867)
f0b7062e4 Add `hard_swish` to `ops.nn` and dtype tests for `hard_swish` and `hard_sigmoid` (#18860)
import os
import zipfile

from absl import logging

from keras.api_export import keras_export
from keras.legacy.saving import legacy_h5_format
from keras.saving import saving_lib
from keras.utils import file_utils
from keras.utils import io_utils

try:
    import h5py
except ImportError:
    h5py = None


@keras_export(["keras.saving.save_model", "keras.models.save_model"])
def save_model(model, filepath, overwrite=True, **kwargs):
    """Saves a model as a `.keras` file.

    Args:
        model: Keras model instance to be saved.
        filepath: `str` or `pathlib.Path` object. Path where to save the model.
        overwrite: Whether we should overwrite any existing model at the target
            location, or instead ask the user via an interactive prompt.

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
    include_optimizer = kwargs.pop("include_optimizer", True)
    save_format = kwargs.pop("save_format", False)
    if save_format:
        if str(filepath).endswith((".h5", ".hdf5")) or str(filepath).endswith(
            ".keras"
        ):
            logging.warning(
                "The `save_format` argument is deprecated in Keras 3. "
                "We recommend removing this argument as it can be inferred "
                "from the file path. "
                f"Received: save_format={save_format}"
            )
        else:
            raise ValueError(
                "The `save_format` argument is deprecated in Keras 3. "
                "Please remove this argument and pass a file path with "
                "either `.keras` or `.h5` extension."
                f"Received: save_format={save_format}"
            )
    if kwargs:
        raise ValueError(
            "The following argument(s) are not supported: "
            f"{list(kwargs.keys())}"
        )

    # Deprecation warnings
    if str(filepath).endswith((".h5", ".hdf5")):
        logging.warning(
            "You are saving your model as an HDF5 file via `model.save()`. "
            "This file format is considered legacy. "
            "We recommend using instead the native Keras format, "
            "e.g. `model.save('my_model.keras')`."
        )

    if str(filepath).endswith(".keras"):
        # If file exists and should not be overwritten.
        try:
            exists = os.path.exists(filepath)
        except TypeError:
            exists = False
        if exists and not overwrite:
            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
            if not proceed:
                return
        saving_lib.save_model(model, filepath)
    elif str(filepath).endswith((".h5", ".hdf5")):
        legacy_h5_format.save_model_to_hdf5(
            model, filepath, overwrite, include_optimizer
        )
    else:
        raise ValueError(
            "Invalid filepath extension for saving. "
            "Please add either a `.keras` extension for the native Keras "
            f"format (recommended) or a `.h5` extension. "
            "Use `tf.saved_model.save()` if you want to export a SavedModel "
            "for use with TFLite/TFServing/etc. "
            f"Received: filepath={filepath}."
        )


@keras_export(["keras.saving.load_model", "keras.models.load_model"])
def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
    """Loads a model saved via `model.save()`.

    Args:
        filepath: `str` or `pathlib.Path` object, path to the saved model file.
        custom_objects: Optional dictionary mapping names
            (strings) to custom classes or functions to be
            considered during deserialization.
        compile: Boolean, whether to compile the model after loading.
        safe_mode: Boolean, whether to disallow unsafe `lambda` deserialization.
            When `safe_mode=False`, loading an object has the potential to
            trigger arbitrary code execution. This argument is only
            applicable to the Keras v3 model format. Defaults to True.

    Returns:
        A Keras model instance. If the original model was compiled,
        and the argument `compile=True` is set, then the returned model
        will be compiled. Otherwise, the model will be left uncompiled.

    Example:

    ```python
    model = keras.Sequential([
        keras.layers.Dense(5, input_shape=(3,)),
        keras.layers.Softmax()])
    model.save("model.keras")
    loaded_model = keras.saving.load_model("model.keras")
    x = np.random.random((10, 3))
    assert np.allclose(model.predict(x), loaded_model.predict(x))
    ```

    Note that the model variables may have different name values
    (`var.name` property, e.g. `"dense_1/kernel:0"`) after being reloaded.
    It is recommended that you use layer attributes to
    access specific variables, e.g. `model.get_layer("dense_1").kernel`.
    """
    is_keras_zip = str(filepath).endswith(".keras") and zipfile.is_zipfile(
        filepath
    )

    # Support for remote zip files
    if (
        file_utils.is_remote_path(filepath)
        and not file_utils.isdir(filepath)
        and not is_keras_zip
    ):
        local_path = os.path.join(
            saving_lib.
...[7294 characters omitted]...
, ".hdf5")):
            # Deprecation warnings
            warnings.warn(
                "You are saving your model as an HDF5 file via `model.save()`. "
                "This file format is considered legacy. "
                "We recommend using instead the native Keras format, "
                "e.g. `model.save('my_model.keras')`."
            )
            legacy_h5_format.save_model_to_hdf5(
                self, filepath, overwrite, include_optimizer
            )
        else:
            raise ValueError(
                "Invalid filepath extension for saving. "
                "Please add either a `.keras` extension for the native Keras "
                f"format (recommended) or a `.h5` extension. "
                "Use `tf.saved_model.save()` if you want to export a "
                "SavedModel for use with TFLite/TFServing/etc. "
                f"Received: filepath={filepath}."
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
        if not str(filepath).endswith(".weights.h5"):
            raise ValueError(
                "The filename must end in `.weights.h5`. "
                f"Received: filepath={filepath}"
            )
        try:
            exists = os.path.exists(filepath)
        except TypeError:
            exists = False
        if exists and not overwrite:
            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
            if not proceed:
                return
        saving_lib.save_weights_only(self, filepath)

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

    def build_from_config(self, config):
        if not config:
            return
import os
import unittest.mock as mock

import numpy as np
from absl import logging

from keras import layers
from keras.models import Sequential
from keras.saving import saving_api
from keras.testing import test_case


class SaveModelTests(test_case.TestCase):
    def get_model(self):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,)),
                layers.Softmax(),
            ]
        )

    def test_basic_saving(self):
        """Test basic model saving and loading."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_model.keras")
        saving_api.save_model(model, filepath)

        loaded_model = saving_api.load_model(filepath)
        x = np.random.uniform(size=(10, 3))
        self.assertTrue(np.allclose(model.predict(x), loaded_model.predict(x)))

    def test_invalid_save_format(self):
        """Test deprecated save_format argument."""
        model = self.get_model()
        with self.assertRaisesRegex(
            ValueError, "The `save_format` argument is deprecated"
        ):
            saving_api.save_model(model, "model.txt", save_format=True)

    def test_unsupported_arguments(self):
        """Test unsupported argument during model save."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_model.keras")
        with self.assertRaisesRegex(
            ValueError, r"The following argument\(s\) are not supported"
        ):
            saving_api.save_model(model, filepath, random_arg=True)

    def test_save_h5_format(self):
        """Test saving model in h5 format."""
        model = self.get_model()
        filepath_h5 = os.path.join(self.get_temp_dir(), "test_model.h5")
        saving_api.save_model(model, filepath_h5)
        self.assertTrue(os.path.exists(filepath_h5))
        os.remove(filepath_h5)

    def test_save_unsupported_extension(self):
        """Test saving model with unsupported extension."""
        model = self.get_model()
        with self.assertRaisesRegex(
            ValueError, "Invalid filepath extension for saving"
        ):
            saving_api.save_model(model, "model.png")


class LoadModelTests(test_case.TestCase):
    def get_model(self):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,)),
                layers.Softmax(),
            ]
        )

    def test_basic_load(self):
        """Test basic model loading."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_model.keras")
        saving_api.save_model(model, filepath)

        loaded_model = saving_api.load_model(filepath)
        x = np.random.uniform(size=(10, 3))
        self.assertTrue(np.allclose(model.predict(x), loaded_model.predict(x)))

    def test_load_unsupported_format(self):
        """Test loading model with unsupported format."""
        with self.assertRaisesRegex(ValueError, "File format not supported"):
            saving_api.load_model("model.pkl")

    def test_load_keras_not_zip(self):
        """Test loading keras file that's not a zip."""
        with self.assertRaisesRegex(ValueError, "File not found"):
            saving_api.load_model("not_a_zip.keras")

    def test_load_h5_format(self):
        """Test loading model in h5 format."""
        model = self.get_model()
        filepath_h5 = os.path.join(self.get_temp_dir(), "test_model.h5")
        saving_api.save_model(model, filepath_h5)
        loaded_model = saving_api.load_model(filepath_h5)
        x = np.random.uniform(size=(10, 3))
        self.assertTrue(np.allclose(model.predict(x), loaded_model.predict(x)))
        os.remove(filepath_h5)

    def test_load_model_with_custom_objects(self):
        """Test loading model with custom objects."""

        class CustomLayer(layers.Layer):
            def call(self, inputs):
                return inputs

        model = Sequential([CustomLayer(input_shape=(3,))])
        filepath = os.path.join(self.get_temp_dir(), "custom_model.keras")
        model.save(filepath)
        loaded_model = saving_api.load_model(
            filepath, custom_objects={"CustomLayer": CustomLayer}
        )
        self.assertIsInstance(loaded_model.layers[0], CustomLayer)
        os.remove(filepath)


class LoadWeightsTests(test_case.TestCase):
    def get_model(self):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,)),
                layers.Softmax(),
            ]
        )

    def test_load_keras_weights(self):
        """Test loading keras weights."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_weights.weights.h5")
        model.save_weights(filepath)
        original_weights = model.get_weights()
        model.load_weights(filepath)
        loaded_weights = model.get_weights()
        for orig, loaded in zip(original_weights, loaded_weights):
            self.assertTrue(np.array_equal(orig, loaded))

    def test_load_h5_weights_by_name(self):
        """Test loading h5 weights by name."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_weights.weights.h5")
        model.save_weights(filepath)
        with self.assertRaisesRegex(ValueError, "Invalid keyword arguments"):
            model.load_weights(filepath, by_name=True)

    def test_load_weights_invalid_extension(self):
        """Test loading weights with unsupported extension."""
        model = self.get_model()
        with self.assertRaisesRegex(ValueError, "File format not supported"):
            model.load_weights("invalid_extension.pkl")


class SaveModelTestsWarning(test_case.TestCase):
    def get_model(self):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,)),
                layers.Softmax(),
            ]
        )

    def test_h5_deprecation_warning(self):
        """Test deprecation warning for h5 format."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_model.h5")

        with mock.patch.object(logging, "warning") as mock_warn:
            saving_api.save_model(model, filepath)
            mock_warn.assert_called_once_with(
                "You are saving your model as an HDF5 file via `model.save()`. "
                "This file format is considered legacy. "
                "We recommend using instead the native Keras format, "
                "e.g. `model.save('my_model.keras')`."
            )

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "saving_api\|legacy_h5_format\|\.save(\|save_model(" keras --include=*.py | grep -v "^keras/saving/saving_api"; cat keras/models/model_test.py | head -40; grep -n "save\|def test" keras/models/model_test.py; git log --oneline -8 -- keras/saving/saving_api.py keras/saving/saving_api_test.py; ls ~/.keras; python -c 'import keras; print(keras.__file__, keras.backend.backend())'
~~~

**Result 2**

~~~
exit code 0, 16.4s
keras/models/model.py:10:from keras.legacy.saving import legacy_h5_format
keras/models/model.py:12:from keras.saving import saving_api
keras/models/model.py:289:        model.save("model.keras")
keras/models/model.py:295:        Note that `model.save()` is an alias for
keras/models/model.py:296:        `keras.saving.save_model()`.
keras/models/model.py:339:            saving_lib.save_model(self, filepath)
keras/models/model.py:343:                "You are saving your model as an HDF5 file via `model.save()`. "
keras/models/model.py:346:                "e.g. `model.save('my_model.keras')`."
keras/models/model.py:348:            legacy_h5_format.save_model_to_hdf5(
keras/models/model.py:356:                "Use `tf.saved_model.save()` if you want to export a "
keras/models/model.py:414:        saving_api.load_weights(
keras/utils/torch_utils.py:139:        torch.save(self.module, buffer)
keras/utils/image_utils.py:175:        **kwargs: Additional keyword arguments passed to `PIL.Image.save()`.
keras/utils/image_utils.py:184:    img.save(path, format=file_format, **kwargs)
keras/utils/image_dataset_utils_test.py:65:            img.save(os.path.join(temp_dir, filename))
keras/utils/image_dataset_utils_test.py:77:            img.save(os.path.join(directory, filename))
keras/utils/torch_utils_test.py:130:        model.save(temp_filepath)
keras/utils/torch_utils_test.py:179:        model.save(temp_filepath)
keras/layers/preprocessing/index_lookup_test.py:12:from keras.saving import saving_api
keras/layers/preprocessing/index_lookup_test.py:383:        model.save(path)
keras/layers/preprocessing/index_lookup_test.py:384:        model = saving_api.load_model(path)
keras/layers/preprocessing/index_lookup_test.py:399:        model.save(path)
keras/layers/preprocessing/index_lookup_test.py:400:        model = saving_api.load_model(path)
keras/layers/preprocessing/feature_space.py:266:    feature_space.save("featurespace.keras")
keras/layers/preprocessing/feature_space.py:789:        feature_space.save("featurespace.keras")
keras/layers/preprocessing/feature_space.py:793:        saving_lib.save_model(self, filepath)
keras/layers/preprocessing/feature_space_test.py:12:from keras.saving import saving_api
keras/layers/preprocessing/feature_space_test.py:508:        fs.save(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:509:        fs = saving_api.load_model(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:513:        fs.save(temp_filepath)
keras/layers/preprocessing/feature_space_test.py:527:        fs = saving_api.load_model(temp_filepath)
keras/layers/preprocessing/hashing_test.py:357:        model.save(output_path)
keras/layers/preprocessing/discretization_test.py:10:from keras.saving import saving_api
keras/layers/preprocessing/discretization_test.py:103:        model.save(fpath)
keras/layers/preprocessing/discretization_test.py:104:        model = saving_api.load_model(fpath)
keras/layers/preprocessing/discretization_test.py:122:        model.save(fpath)
keras/layers/preprocessing/discretization_test.py:123:        model = saving_api.load_model(fpath)
keras/layers/layer.py:1106:        the layer is saved upon calling `model.save()`.
keras/export/export_lib_test.py:589:        tf.saved_model.save(model, temp_filepath)
keras/export/export_lib_test.py:663:        model.save(temp_model_filepath, save_format="keras_v3")
keras/export/export_lib.py:395:        tf.saved_model.save(
keras/callbacks/backup_and_restore_callback.py:103:            self._save_model()
keras/callbacks/backup_and_restore_callback.py:107:            self._save_model()
keras/callbacks/backup_and_restore_callback.py:109:    def _save_model(self):
keras/callbacks/model_checkpoint.py:111:            saved (`model.save(filepath)`).
keras/callbacks/model_checkpoint.py:198:            self._save_model(epoch=self._current_epoch, batch=batch, logs=logs)
keras/callbacks/model_checkpoint.py:205:            self._save_model(epoch=epoch, batch=None, logs=logs)
keras/callbacks/model_checkpoint.py:223:    def _save_model(self, epoch, batch, logs):
keras/callbacks/model_checkpoint.py:262:                            self.model.save(filepath, overwrite=True)
keras/callbacks/model_checkpoint.py:278:                    self.model.save(filepath, overwrite=True)
keras/saving/saving_lib.py:36:def save_model(model, filepath, weights_format="h5"):
keras/saving/__init__.py:7:from keras.saving.saving_api import load_model
keras/saving/saving_lib_test.py:209:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:245:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:292:        subclassed_model.save(temp_filepath)
keras/saving/saving_lib_test.py:304:        subclassed_model.save(temp_filepath)
keras/saving/saving_lib_test.py:336:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:355:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:378:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:398:    #         model.save(temp_filepath)
keras/saving/saving_lib_test.py:426:        saving_lib.save_model(model, temp_filepath)
keras/saving/saving_lib_test.py:440:        saving_lib.save_model(model, temp_filepath)
keras/saving/saving_lib_test.py:450:    #     model.save(temp_filepath)
keras/saving/saving_lib_test.py:451:    #     model.save(temp_filepath, overwrite=True)
keras/saving/saving_lib_test.py:453:    #         model.save(temp_filepath, overwrite=False)
keras/saving/saving_lib_test.py:473:        original_model.save(temp_filepath)
keras/saving/saving_lib_test.py:526:    def test_saving_api_errors(self):
keras/saving/saving_lib_test.py:527:        from keras.saving import saving_api
keras/saving/saving_lib_test.py:534:            saving_api.save_model(model, temp_filepath, save_format="keras")
keras/saving/saving_lib_test.py:538:            saving_api.save_model(model, temp_filepath)
keras/saving/saving_lib_test.py:542:            saving_api.save_model(model, temp_filepath, invalid_arg="hello")
keras/saving/saving_lib_test.py:549:            _ = saving_api.load_model(temp_filepath)
keras/saving/saving_lib_test.py:553:            _ = saving_api.load_model(temp_filepath)
keras/saving/saving_lib_test.py:560:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:569:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:579:            model.save(temp_filepath, save_format="keras")
keras/saving/saving_lib_test.py:583:            model.save(temp_filepath)
keras/saving/saving_lib_test.py:587:            model.save(temp_filepath, invalid_arg="hello")
keras/saving/saving_lib_test.py:597:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:614:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:630:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:701:        model.save(temp_filepath)
keras/saving/saving_lib_test.py:715:        model.save(temp_filepath)
keras/legacy/preprocessing/image.py:342:                img.save(os.path.join(self.save_to_dir, fname))
keras/legacy/preprocessing/image.py:671:                img.save(os.path.join(self.save_to_dir, fname))
keras/legacy/saving/legacy_h5_format.py:29:            "`save_model()` using h5 format requires h5py. Could not "
keras/legacy/saving/legacy_h5_format_test.py:11:from keras.legacy.saving import legacy_h5_format
keras/legacy/saving/legacy_h5_format_test.py:105:        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:106:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:142:        legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:143:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:157:        legacy_h5_format.save_model_to_hdf5(
keras/legacy/saving/legacy_h5_format_test.py:160:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:253:            legacy_h5_format.save_model_to_hdf5(model, temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:254:            loaded_model = legacy_h5_format.load_model_from_hdf5(
keras/legacy/saving/legacy_h5_format_test.py:271:        tf_keras_model.save(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:272:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:319:        tf_keras_model.save(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:320:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:334:        tf_keras_model.save(temp_filepath, include_optimizer=False)
keras/legacy/saving/legacy_h5_format_test.py:335:        loaded = legacy_h5_format.load_model_from_hdf5(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:435:        tf_keras_model.save(temp_filepath)
keras/legacy/saving/legacy_h5_format_test.py:472:        loaded_model = legacy_h5_format.load_model_from_hdf5(
keras/legacy/saving/legacy_h5_format_test.py:498:        legacy_h5_format.save_model_to_hdf5(model, filepath)
keras/legacy/saving/legacy_h5_format_test.py:500:        loaded_model = legacy_h5_format.load_model_from_hdf5(filepath)
keras/backend/tensorflow/saved_model_test.py:60:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:84:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:106:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:137:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:152:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:193:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:221:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:255:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:277:        tf.saved_model.save(model, path)
keras/backend/tensorflow/saved_model_test.py:291:        tf.saved_model.save(model, no_fn_path)
keras/backend/tensorflow/saved_model_test.py:297:        tf.saved_model.save(
keras/backend/tensorflow/saved_model_test.py:314:        tf.saved_model.save(model, model_no_signatures_path)
keras/backend/tensorflow/saved_model_test.py:347:        tf.saved_model.save(model, model_with_signature_path, signatures=call)
keras/backend/tensorflow/saved_model_test.py:368:        tf.saved_model.save(
import numpy as np
import pytest
from absl.testing import parameterized

from keras import layers
from keras import testing
from keras.layers.core.input_layer import Input
from keras.models.functional import Functional
from keras.models.model import Model
from keras.models.model import model_from_json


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
70:    def test_functional_rerouting(self):
74:    def test_json_serialization(self):
80:    def test_tuple_input_model_subclass(self):
99:    def test_reviving_functional_from_config_custom_layer(self):
132:    def test_functional_single_output(self, model_fn, loss_type):
173:    def test_functional_list_outputs_list_losses(self):
204:    def test_functional_list_outputs_list_losses_abbr(self):
237:    def test_functional_list_outputs_nested_list_losses(self):
268:    def test_functional_dict_outputs_dict_losses(self):
319:    def test_functional_list_outputs_dict_losses_metrics(self):
364:    def test_functional_list_outputs_dict_losses_metrics_uniq_weighted(self):
405:    def test_functional_list_outputs_dict_losses_partial_metrics(self):
436:    def test_functional_list_outputs_dict_losses_invalid_keys(self):
457:    def test_functional_list_outputs_dict_losses_no_output_names(self):
475:    def test_functional_list_outputs_dict_metrics_invalid_keys(self):
499:    def test_functional_dict_outputs_dict_losses_invalid_keys(self):
520:    def test_functional_dict_outputs_dict_metrics_invalid_keys(self):
544:    def test_functional_list_outputs_invalid_nested_list_losses(self):
7cc0d7cff fixes TypeError where copy() is called with a keyword arguement that doesn't exist (#18737)
148ea83a8 Fix code format
b9be76a13 Convert Keras Core to Keras 3.
ac9aadc47 Clearing existing files
ecb4f9809 Removes untraced functions warning messages during model saving that occurs during `ModelCheckpoint` callback usages.
901950201 Add remote directory support for saving/loading models in new Keras v3 saving.
86f4f03a0 Prepare to turn on v3 saving.
8e5776c61 Create a `keras.saving` endpoint and add the ExportArchive class to the public API.
ls: cannot access '/root/.keras': No such file or directory
2026-12-23 11:13:16.557565: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:13:18.700817: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow

~~~

#### 3. view

~~~
{
 "path": "keras/models/model.py",
 "end": 30
}
~~~

**Result 3**

~~~
keras/models/model.py, lines 1-30 of 643
1	import inspect
2	import json
3	import os
4	import warnings
5
6	from keras import backend
7	from keras import utils
8	from keras.api_export import keras_export
9	from keras.layers.layer import Layer
10	from keras.legacy.saving import legacy_h5_format
11	from keras.models.variable_mapping import map_trackable_variables
12	from keras.saving import saving_api
13	from keras.saving import saving_lib
14	from keras.trainers import trainer as base_trainer
15	from keras.utils import io_utils
16	from keras.utils import summary_utils
17	from keras.utils import traceback_utils
18
19	if backend.backend() == "tensorflow":
20	    from keras.backend.tensorflow.trainer import TensorFlowTrainer as Trainer
21	elif backend.backend() == "jax":
22	    from keras.backend.jax.trainer import JAXTrainer as Trainer
23	elif backend.backend() == "torch":
24	    from keras.backend.torch.trainer import TorchTrainer as Trainer
25	elif backend.backend() == "numpy":
26	    from keras.backend.numpy.trainer import NumpyTrainer as Trainer
27	else:
28	    raise RuntimeError(
29	        f"Backend '{backend.backend()}' must implement the Trainer class."
30	    )
~~~

#### 4. view

~~~
{
 "path": "keras/models/model.py",
 "start": 262,
 "end": 390
}
~~~

**Result 4**

~~~
keras/models/model.py, lines 262-390 of 643
262	            expand_nested=expand_nested,
263	            show_trainable=show_trainable,
264	            layer_range=layer_range,
265	        )
266
267	    @traceback_utils.filter_traceback
268	    def save(self, filepath, overwrite=True, **kwargs):
269	        """Saves a model as a `.keras` file.
270
271	        Args:
272	            filepath: `str` or `pathlib.Path` object.
273	                Path where to save the model. Must end in `.keras`.
274	            overwrite: Whether we should overwrite any existing model
275	                at the target location, or instead ask the user
276	                via an interactive prompt.
277	            save_format: Format to use, as a string. Only the `"keras"`
278	                format is supported at this time.
279
280	        Example:
281
282	        ```python
283	        model = keras.Sequential(
284	            [
285	                keras.layers.Dense(5, input_shape=(3,)),
286	                keras.layers.Softmax(),
287	            ],
288	        )
289	        model.save("model.keras")
290	        loaded_model = keras.saving.load_model("model.keras")
291	        x = keras.random.uniform((10, 3))
292	        assert np.allclose(model.predict(x), loaded_model.predict(x))
293	        ```
294
295	        Note that `model.save()` is an alias for
296	        `keras.saving.save_model()`.
297
298	        The saved `.keras` file contains:
299
300	        - The model's configuration (architecture)
301	        - The model's weights
302	        - The model's optimizer's state (if any)
303
304	        Thus models can be reinstantiated in the exact same state.
305	        """
306	        include_optimizer = kwargs.pop("include_optimizer", True)
307	        save_format = kwargs.pop("save_format", None)
308	        if kwargs:
309	            raise ValueError(
310	                "The following argument(s) are not supported: "
311	                f"{list(kwargs.keys())}"
312	            )
313	        if save_format:
314	            if str(filepath).endswith((".h5", ".hdf5")) or str(
315	                filepath
316	            ).endswith(".keras"):
317	                warnings.warn(
318	                    "The `save_format` argument is deprecated in Keras 3. "
319	                    "We recommend removing this argument as it can be inferred "
320	                    "from the file path. "
321	                    f"Received: save_format={save_format}"
322	                )
323	            else:
324	                raise ValueError(
325	                    "The `save_format` argument is deprecated in Keras 3. "
326	                    "Please remove this argument and pass a file path with "
327	                    "either `.keras` or `.h5` extension."
328	                    f"Received: save_format={save_format}"
329	                )
330	        try:
331	            exists = os.path.exists(filepath)
332	        except TypeError:
333	            exists = False
334	        if exists and not overwrite:
335	            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
336	            if not proceed:
337	                return
338	        if str(filepath).endswith(".keras"):
339	            saving_lib.save_model(self, filepath)
340	        elif str(filepath).endswith((".h5", ".hdf5")):
341	            # Deprecation warnings
342	            warnings.warn(
343	                "You are saving your model as an HDF5 file via `model.save()`. "
344	                "This file format is considered legacy. "
345	                "We recommend using instead the native Keras format, "
346	                "e.g. `model.save('my_model.keras')`."
347	            )
348	            legacy_h5_format.save_model_to_hdf5(
349	                self, filepath, overwrite, include_optimizer
350	            )
351	        else:
352	            raise ValueError(
353	                "Invalid filepath extension for saving. "
354	                "Please add either a `.keras` extension for the native Keras "
355	                f"format (recommended) or a `.h5` extension. "
356	                "Use `tf.saved_model.save()` if you want to export a "
357	                "SavedModel for use with TFLite/TFServing/etc. "
358	                f"Received: filepath={filepath}."
359	            )
360
361	    @traceback_utils.filter_traceback
362	    def save_weights(self, filepath, overwrite=True):
363	        """Saves all layer weights to a `.weights.h5` file.
364
365	        Args:
366	            filepath: `str` or `pathlib.Path` object.
367	                Path where to save the model. Must end in `.weights.h5`.
368	            overwrite: Whether we should overwrite any existing model
369	                at the target location, or instead ask the user
370	                via an interactive prompt.
371	        """
372	        if not str(filepath).endswith(".weights.h5"):
373	            raise ValueError(
374	                "The filename must end in `.weights.h5`. "
375	                f"Received: filepath={filepath}"
376	            )
377	        try:
378	            exists = os.path.exists(filepath)
379	        except TypeError:
380	            exists = False
381	        if exists and not overwrite:
382	            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
383	            if not proceed:
384	                return
385	        saving_lib.save_weights_only(self, filepath)
386
387	    @traceback_utils.filter_traceback
388	    def load_weights(self, filepath, skip_mismatch=False, **kwargs):
389	        """Load weights from a file saved via `save_weights()`.
390
~~~

#### 5. bash

~~~
cd /testbed; sed -n 520,625p keras/saving/saving_lib_test.py; sed -n 145,260p keras/saving/saving_api.py; cat keras/saving/__init__.py; grep -n "legacy_h5_format\|warnings\|io_utils\|os\.\|saving_lib" keras/models/*.py; sed -n 20,75p keras/legacy/saving/legacy_h5_format.py; sed -n 245,285p keras/callbacks/model_checkpoint.py; sed -n 775,800p keras/layers/preprocessing/feature_space.py; sed -n 30,110p keras/saving/saving_lib.py
~~~

**Result 5**

~~~
exit code 0, 0.2s
            np.array(new_model.layers[2].kernel), new_layer_kernel_value
        )


@pytest.mark.requires_trainable_backend
class SavingAPITest(testing.TestCase):
    def test_saving_api_errors(self):
        from keras.saving import saving_api

        model = _get_basic_functional_model()

        # Saving API errors
        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel")
        with self.assertRaisesRegex(ValueError, "argument is deprecated"):
            saving_api.save_model(model, temp_filepath, save_format="keras")

        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.notkeras")
        with self.assertRaisesRegex(ValueError, "Invalid filepath extension"):
            saving_api.save_model(model, temp_filepath)

        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.keras")
        with self.assertRaisesRegex(ValueError, "are not supported"):
            saving_api.save_model(model, temp_filepath, invalid_arg="hello")

        # Loading API errors
        temp_filepath = os.path.join(self.get_temp_dir(), "non_existent.keras")
        with self.assertRaisesRegex(
            ValueError, "Please ensure the file is an accessible"
        ):
            _ = saving_api.load_model(temp_filepath)

        temp_filepath = os.path.join(self.get_temp_dir(), "my_saved_model")
        with self.assertRaisesRegex(ValueError, "File format not supported"):
            _ = saving_api.load_model(temp_filepath)

    def test_model_api_endpoint(self):
        temp_filepath = Path(os.path.join(self.get_temp_dir(), "mymodel.keras"))
        model = _get_basic_functional_model()
        ref_input = np.random.random((2, 4))
        ref_output = model.predict(ref_input)
        model.save(temp_filepath)
        model = keras.saving.load_model(temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)

    def test_model_api_endpoint_h5(self):
        temp_filepath = Path(os.path.join(self.get_temp_dir(), "mymodel.h5"))
        model = _get_basic_functional_model()
        ref_input = np.random.random((2, 4))
        ref_output = model.predict(ref_input)
        model.save(temp_filepath)
        model = keras.saving.load_model(temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)

    def test_model_api_errors(self):
        model = _get_basic_functional_model()

        # Saving API errors
        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel")
        with self.assertRaisesRegex(ValueError, "argument is deprecated"):
            model.save(temp_filepath, save_format="keras")

        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.notkeras")
        with self.assertRaisesRegex(ValueError, "Invalid filepath extension"):
            model.save(temp_filepath)

        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.keras")
        with self.assertRaisesRegex(ValueError, "are not supported"):
            model.save(temp_filepath, invalid_arg="hello")

    def test_safe_mode(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "unsafe_model.keras")
        model = keras.Sequential(
            [
                keras.Input(shape=(3,)),
                keras.layers.Lambda(lambda x: x * 2),
            ]
        )
        model.save(temp_filepath)
        with self.assertRaisesRegex(ValueError, "Deserializing it is unsafe"):
            model = saving_lib.load_model(temp_filepath)
        model = saving_lib.load_model(temp_filepath, safe_mode=False)

    def test_normalization_kpl(self):
        # With adapt
        temp_filepath = os.path.join(self.get_temp_dir(), "norm_model.keras")
        model = keras.Sequential(
            [
                keras.Input(shape=(3,)),
                keras.layers.Normalization(),
            ]
        )
        data = np.random.random((3, 3))
        model.layers[0].adapt(data)
        ref_out = model(data)
        model.save(temp_filepath)
        model = saving_lib.load_model(temp_filepath)
        out = model(data)
        self.assertAllClose(ref_out, out, atol=1e-6)

        # Without adapt
        model = keras.Sequential(
            [
                keras.Input(shape=(3,)),
                keras.layers.Normalization(
                    mean=np.random.random((3,)),
                    variance=np.random.random((3,)),
    Note that the model variables may have different name values
    (`var.name` property, e.g. `"dense_1/kernel:0"`) after being reloaded.
    It is recommended that you use layer attributes to
    access specific variables, e.g. `model.get_layer("dense_1").kernel`.
    """
    is_keras_zip = str(filepath).endswith(".keras") and zipfile.is_zipfile(
        filepath
    )

    # Support for remote zip files
    if (
        file_utils.is_remote_path(filepath)
        and not file_utils.isdir(filepath)
        and not is_keras_zip
    ):
        local_path = os.path.join(
            saving_lib.get_temp_dir(), os.path.basename(filepath)
        )

        # Copy from remote to temporary local directory
        file_utils.copy(filepath, local_path)

        # Switch filepath to local zipfile for loading model
        if zipfile.is_zipfile(local_path):
            filepath = local_path
            is_keras_zip = True

    if is_keras_zip:
        return saving_lib.load_model(
            filepath,
            custom_objects=custom_objects,
            compile=compile,
            safe_mode=safe_mode,
        )
    if str(filepath).endswith((".h5", ".hdf5")):
        return legacy_h5_format.load_model_from_hdf5(filepath)
    elif str(filepath).endswith(".keras"):
        raise ValueError(
            f"File not found: filepath={filepath}. "
            "Please ensure the file is an accessible `.keras` "
            "zip file."
        )
    else:
        raise ValueError(
            f"File format not supported: filepath={filepath}. "
            "Keras 3 only supports V3 `.keras` files and "

...[2667 characters omitted]...
      warnings.warn(
keras/models/functional.py:236:                warnings.warn(
keras/models/functional_test.py:1:import warnings
keras/models/functional_test.py:142:        with warnings.catch_warnings():
keras/models/functional_test.py:143:            warnings.simplefilter("error")
keras/models/functional_test.py:151:        with warnings.catch_warnings():
keras/models/functional_test.py:152:            warnings.simplefilter("error")
keras/models/model.py:4:import warnings
keras/models/model.py:10:from keras.legacy.saving import legacy_h5_format
keras/models/model.py:13:from keras.saving import saving_lib
keras/models/model.py:15:from keras.utils import io_utils
keras/models/model.py:317:                warnings.warn(
keras/models/model.py:331:            exists = os.path.exists(filepath)
keras/models/model.py:335:            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
keras/models/model.py:339:            saving_lib.save_model(self, filepath)
keras/models/model.py:341:            # Deprecation warnings
keras/models/model.py:342:            warnings.warn(
keras/models/model.py:348:            legacy_h5_format.save_model_to_hdf5(
keras/models/model.py:378:            exists = os.path.exists(filepath)
keras/models/model.py:382:            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
keras/models/model.py:385:        saving_lib.save_weights_only(self, filepath)
keras/models/model.py:448:            warnings.warn(
keras/models/variable_mapping.py:4:from keras.saving import saving_lib
keras/models/variable_mapping.py:35:    for child_attr, child_obj in saving_lib._walk_trackable(trackable):
keras/models/variable_mapping.py:36:        if saving_lib._is_keras_trackable(child_obj):
keras/models/variable_mapping.py:55:        if saving_lib._is_keras_trackable(trackable):
keras/models/variable_mapping_test.py:4:from keras.saving import saving_lib_test
keras/models/variable_mapping_test.py:9:        model = saving_lib_test._get_basic_functional_model()
keras/models/variable_mapping_test.py:17:        model = saving_lib_test._get_basic_sequential_model()
keras/models/variable_mapping_test.py:24:        model = saving_lib_test._get_subclassed_model()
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


                        f"Can save best model only with {self.monitor} "
                        "available, skipping.",
                        stacklevel=2,
                    )
                else:
                    if self.monitor_op(current, self.best):
                        if self.verbose > 0:
                            io_utils.print_msg(
                                f"\nEpoch {epoch + 1}: {self.monitor} "
                                "improved "
                                f"from {self.best:.5f} to {current:.5f}, "
                                f"saving model to {filepath}"
                            )
                        self.best = current
                        if self.save_weights_only:
                            self.model.save_weights(filepath, overwrite=True)
                        else:
                            self.model.save(filepath, overwrite=True)
                    else:
                        if self.verbose > 0:
                            io_utils.print_msg(
                                f"\nEpoch {epoch + 1}: "
                                f"{self.monitor} did not improve "
                                f"from {self.best:.5f}"
                            )
            else:
                if self.verbose > 0:
                    io_utils.print_msg(
                        f"\nEpoch {epoch + 1}: saving model to {filepath}"
                    )
                if self.save_weights_only:
                    self.model.save_weights(filepath, overwrite=True)
                else:
                    self.model.save(filepath, overwrite=True)
        except IsADirectoryError:  # h5py 3.x
            raise IOError(
                "Please specify a non-directory filepath for "
                "ModelCheckpoint. Filepath used is an existing "
                f"directory: {filepath}"
            )
        except IOError as e:  # h5py 2.x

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
        """
        saving_lib.save_model(self, filepath)

    def save_own_variables(self, store):
        return

    def load_own_variables(self, store):
        return
_CONFIG_FILENAME = "config.json"
_METADATA_FILENAME = "metadata.json"
_VARS_FNAME = "model.weights"  # Will become e.g. "model.weights.h5"
_ASSETS_DIRNAME = "assets"


def save_model(model, filepath, weights_format="h5"):
    """Save a zip-archive representing a Keras model to the given filepath.

    The zip-based archive contains the following structure:

    - JSON-based configuration file (config.json): Records of model, layer, and
        other trackables' configuration.
    - H5-based trackable state files, found in respective directories, such as
        model/states.npz, model/dense_layer/states.npz, etc.
    - Metadata file.

    The states of Keras trackables (layers, optimizers, loss, and metrics) are
    automatically saved as long as they can be discovered through the attributes
    returned by `dir(Model)`. Typically, the state includes the variables
    associated with the trackable, but some specially purposed layers may
    contain more such as the vocabularies stored in the hashmaps. The trackables
    define how their states are saved by exposing `save_state()` and
    `load_state()` APIs.

    For the case of layer states, the variables will be visited as long as
    they are either 1) referenced via layer attributes, or 2) referenced via a
    container (list, tuple, or dict), and the container is referenced via a
    layer attribute.
    """
    filepath = str(filepath)
    if not filepath.endswith(".keras"):
        raise ValueError(
            "Invalid `filepath` argument: expected a `.keras` extension. "
            f"Received: filepath={filepath}"
        )
    if weights_format == "h5" and h5py is None:
        raise ImportError("h5py must be installed in order to save a model.")

    if not model.built:
        warnings.warn(
            "You are saving a model that has not yet been built. "
            "It might not contain any weights yet. "
            "Consider building the model first by calling it "
            "on some data.",
            stacklevel=2,
        )

    with ObjectSharingScope():
        serialized_model_dict = serialize_keras_object(model)
    config_json = json.dumps(serialized_model_dict)
    metadata_json = json.dumps(
        {
            "keras_version": keras_version,
            "date_saved": datetime.datetime.now().strftime("%Y-%m-%d@%H:%M:%S"),
        }
    )
    if file_utils.is_remote_path(filepath):
        # Remote path. Zip to local memory byte io and copy to remote
        zip_filepath = io.BytesIO()
    else:
        zip_filepath = filepath

    with zipfile.ZipFile(zip_filepath, "w") as zf:
        with zf.open(_METADATA_FILENAME, "w") as f:
            f.write(metadata_json.encode())
        with zf.open(_CONFIG_FILENAME, "w") as f:
            f.write(config_json.encode())

        if weights_format == "h5":
            weights_store = H5IOStore(_VARS_FNAME + ".h5", archive=zf, mode="w")
        elif weights_format == "npz":
            weights_store = NpzIOStore(
                _VARS_FNAME + ".npz", archive=zf, mode="w"
            )
        else:
            raise ValueError(
                "Unknown `weights_format` argument. "
                "Expected 'h5' or 'npz'. "
                f"Received: weights_format={weights_format}"
            )

~~~

**Solver note**

~~~
The two copies have drifted: `model.save()` warns through `warnings` while `save_model()` uses `absl.logging`, and the HDF5 overwrite prompt fires twice. I'm writing tests first.


~~~

#### 6. bash

~~~
cd /testbed; cat keras/saving/__init__.py; tail -25 keras/saving/saving_api_test.py; grep -n "training_config" -r keras --include=*.py | head; grep -n "def ask_to" -A22 keras/utils/io_utils.py
~~~

**Result 6**

~~~
exit code 0, 0.4s
from keras.saving.object_registration import CustomObjectScope
from keras.saving.object_registration import custom_object_scope
from keras.saving.object_registration import get_custom_objects
from keras.saving.object_registration import get_registered_name
from keras.saving.object_registration import get_registered_object
from keras.saving.object_registration import register_keras_serializable
from keras.saving.saving_api import load_model
from keras.saving.serialization_lib import deserialize_keras_object
from keras.saving.serialization_lib import serialize_keras_object
            model.load_weights("invalid_extension.pkl")


class SaveModelTestsWarning(test_case.TestCase):
    def get_model(self):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,)),
                layers.Softmax(),
            ]
        )

    def test_h5_deprecation_warning(self):
        """Test deprecation warning for h5 format."""
        model = self.get_model()
        filepath = os.path.join(self.get_temp_dir(), "test_model.h5")

        with mock.patch.object(logging, "warning") as mock_warn:
            saving_api.save_model(model, filepath)
            mock_warn.assert_called_once_with(
                "You are saving your model as an HDF5 file via `model.save()`. "
                "This file format is considered legacy. "
                "We recommend using instead the native Keras format, "
                "e.g. `model.save('my_model.keras')`."
            )
keras/legacy/saving/legacy_h5_format.py:142:            training_config = f.attrs.get("training_config")
keras/legacy/saving/legacy_h5_format.py:143:            if hasattr(training_config, "decode"):
keras/legacy/saving/legacy_h5_format.py:144:                training_config = training_config.decode("utf-8")
keras/legacy/saving/legacy_h5_format.py:145:            if training_config is None:
keras/legacy/saving/legacy_h5_format.py:151:            training_config = json_utils.decode(training_config)
keras/legacy/saving/legacy_h5_format.py:155:                **saving_utils.compile_args_from_training_config(
keras/legacy/saving/legacy_h5_format.py:156:                    training_config, custom_objects
keras/legacy/saving/saving_utils.py:111:            training_config = model._compile_config.config
keras/legacy/saving/saving_utils.py:112:            training_config.pop("optimizer", None)  # Handled separately.
keras/legacy/saving/saving_utils.py:113:            metadata["training_config"] = _serialize_nested_config(
104:def ask_to_proceed_with_overwrite(filepath):
105-    """Produces a prompt asking about overwriting a file.
106-
107-    Args:
108-        filepath: the path to the file to be overwritten.
109-
110-    Returns:
111-        True if we can proceed with overwrite, False otherwise.
112-    """
113-    overwrite = (
114-        input(f"[WARNING] {filepath} already exists - overwrite? [y/n]")
115-        .strip()
116-        .lower()
117-    )
118-    while overwrite not in ("y", "n"):
119-        overwrite = (
120-            input('Enter "y" (overwrite) or "n" (cancel).').strip().lower()
121-        )
122-    if overwrite == "n":
123-        return False
124-    print_msg("[TIP] Next time specify overwrite=True!")
125-    return True

~~~

#### 7. edit

~~~
{
 "path": "keras/saving/saving_api_test.py",
 "old": "class LoadModelTests(test_case.TestCase):",
 "new": "class ModelSaveAliasTests(test_case.TestCase, parameterized.TestCase):\n    \"\"\"`model.save()` must behave exactly like `saving_api.save_model()`.\"\"\"\n\n    def get_model(self):\n        return Sequential(\n            [\n                layers.Dense(5, input_shape=(3,)),\n                layers.Softmax(),\n            ]\n        )\n\n    def test_public_endpoint(self):\n        self.assertIs(keras.saving.save_model, saving_api.save_model)\n\n    def test_delegates_to_save_model(self):\n        model = self.get_model()\n        with mock.patch.object(saving_api, \"save_model\") as mock_save:\n            model.save(\"model.keras\")\n            model.save(\"model.h5\", overwrite=False, include_optimizer=False)\n        self.assertEqual(mock_save.call_count, 2)\n        self.assertIs(mock_save.call_args[0][0], model)\n\n    @parameterized.named_parameters(\n        (\"keras\", \"model.keras\"),\n        (\"h5\", \"model.h5\"),\n        (\"hdf5\", \"model.hdf5\"),\n    )\n    def test_roundtrip(self, filename):\n        model = self.get_model()\n        for filepath in (\n            os.path.join(self.get_temp_dir(), filename),\n            pathlib.Path(self.get_temp_dir()) / filename,\n        ):\n            model.save(filepath)\n            loaded_model = saving_api.load_model(filepath)\n            x = np.random.uniform(size=(10, 3))\n            self.assertAllClose(model.predict(x), loaded_model.predict(x))\n\n    @parameterized.named_parameters(\n        (\"keras\", \"model.keras\"),\n        (\"h5\", \"model.h5\"),\n        (\"hdf5\", \"model.hdf5\"),\n    )\n    def test_overwrite(self, filename):\n        model = self.get_model()\n        filepath = os.path.join(self.get_temp_dir(), filename)\n        with mock.patch.object(\n            io_utils, \"ask_to_proceed_with_overwrite\", return_value=False\n        ) as mock_ask:\n            # No existing file: no prompt.\n            model.save(filepath, overwrite=False)\n            mock_ask.assert_not_called()\n            with open(filepath, \"rb\") as f:\n                original = f.read()\n\n            # Existing file: a single prompt, and the file is kept.\n            model.set_weights([w + 1 for w in model.get_weights()])\n            model.save(filepath, overwrite=False)\n            mock_ask.assert_called_once_with(filepath)\n            with open(filepath, \"rb\") as f:\n                self.assertEqual(f.read(), original)\n\n            # Accepting the prompt overwrites, also after a single prompt.\n            mock_ask.reset_mock()\n            mock_ask.return_value = True\n            model.save(filepath, overwrite=False)\n            mock_ask.assert_called_once_with(filepath)\n            with open(filepath, \"rb\") as f:\n                self.assertNotEqual(f.read(), original)\n\n            # By default the file is overwritten without a prompt.\n            mock_ask.reset_mock()\n            model.save(filepath)\n            mock_ask.assert_not_called()\n\n    @parameterized.named_parameters((\"true\", True), (\"false\", False))\n    def test_include_optimizer(self, include_optimizer):\n        model = self.get_model()\n        model.compile(optimizer=\"sgd\", loss=\"mse\")\n        filepath = os.path.join(self.get_temp_dir(), \"model.h5\")\n        model.save(filepath, include_optimizer=include_optimizer)\n        with h5py.File(filepath, \"r\") as f:\n            self.assertEqual(\"training_config\" in f.attrs, include_optimizer)\n\n    def test_h5_deprecation_warning(self):\n        model = self.get_model()\n        filepath = os.path.join(self.get_temp_dir(), \"model.h5\")\n        with mock.patch.object(logging, \"warning\") as mock_warn:\n            model.save(filepath)\n        mock_warn.assert_called_once()\n        self.assertIn(\"HDF5 file\", mock_warn.call_args[0][0])\n\n    def test_save_format_deprecation_warning(self):\n        model = self.get_model()\n        filepath = os.path.join(self.get_temp_dir(), \"model.keras\")\n        with mock.patch.object(logging, \"warning\") as mock_warn:\n            model.save(filepath, save_format=\"keras\")\n        mock_warn.assert_called_once()\n        self.assertIn(\n            \"The `save_format` argument is deprecated\",\n            mock_warn.call_args[0][0],\n        )\n        self.assertTrue(os.path.exists(filepath))\n\n    def test_errors(self):\n        model = self.get_model()\n        with self.assertRaisesRegex(\n            ValueError, \"The `save_format` argument is deprecated\"\n        ):\n            model.save(\"model.txt\", save_format=True)\n        with self.assertRaisesRegex(\n            ValueError, r\"The following argument\\(s\\) are not supported\"\n        ):\n            model.save(\"model.keras\", random_arg=True)\n        with self.assertRaisesRegex(\n            ValueError, \"Invalid filepath extension for saving\"\n        ):\n            model.save(\"model.png\")\n\n\nclass LoadModelTests(test_case.TestCase):"
}
~~~

**Result 7**

~~~
Edited keras/saving/saving_api_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "keras/saving/saving_api_test.py",
 "old": "import os\nimport unittest.mock as mock\n\nimport numpy as np\nfrom absl import logging\n\nfrom keras import layers\nfrom keras.models import Sequential\nfrom keras.saving import saving_api\nfrom keras.testing import test_case\n",
 "new": "import os\nimport pathlib\nimport unittest.mock as mock\n\nimport h5py\nimport numpy as np\nfrom absl import logging\nfrom absl.testing import parameterized\n\nimport keras\nfrom keras import layers\nfrom keras.models import Sequential\nfrom keras.saving import saving_api\nfrom keras.testing import test_case\nfrom keras.utils import io_utils\n"
}
~~~

**Result 8**

~~~
Edited keras/saving/saving_api_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/saving/saving_api_test.py 2>&1 | grep -E \"^E  |^FAILED|passed|failed\" | cut -c1-200",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 13.5s
E       AssertionError: 0 != 2
E           AssertionError: Expected 'warning' to have been called once. Called 0 times.
E           AssertionError: Expected 'ask_to_proceed_with_overwrite' to be called once. Called 2 times.
E           Calls: [call('/tmp/tmp9a_30i0b/model.h5'), call('/tmp/tmp9a_30i0b/model.h5')].
E           AssertionError: Expected 'ask_to_proceed_with_overwrite' to be called once. Called 2 times.
E           Calls: [call('/tmp/tmp740xa_ct/model.hdf5'), call('/tmp/tmp740xa_ct/model.hdf5')].
E       AttributeError: module 'keras.saving' has no attribute 'save_model'
E           AssertionError: Expected 'warning' to have been called once. Called 0 times.
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_delegates_to_save_model
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_h5_deprecation_warning
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_overwrite_h5
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_overwrite_hdf5
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_public_endpoint
FAILED keras/saving/saving_api_test.py::ModelSaveAliasTests::test_save_format_deprecation_warning
========================= 6 failed, 21 passed in 4.42s =========================

~~~

**Assistant**

~~~
The six failures are the drift described above, plus `keras.saving.save_model` not resolving from the source tree. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "keras/models/model.py",
 "old": "        include_optimizer = kwargs.pop(\"include_optimizer\", True)\n        save_format = kwargs.pop(\"save_format\", None)\n        if kwargs:\n            raise ValueError(\n                \"The following argument(s) are not supported: \"\n                f\"{list(kwargs.keys())}\"\n            )\n        if save_format:\n            if str(filepath).endswith((\".h5\", \".hdf5\")) or str(\n                filepath\n            ).endswith(\".keras\"):\n                warnings.warn(\n                    \"The `save_format` argument is deprecated in Keras 3. \"\n                    \"We recommend removing this argument as it can be inferred \"\n                    \"from the file path. \"\n                    f\"Received: save_format={save_format}\"\n                )\n            else:\n                raise ValueError(\n                    \"The `save_format` argument is deprecated in Keras 3. \"\n                    \"Please remove this argument and pass a file path with \"\n                    \"either `.keras` or `.h5` extension.\"\n                    f\"Received: save_format={save_format}\"\n                )\n        try:\n            exists = os.path.exists(filepath)\n        except TypeError:\n            exists = False\n        if exists and not overwrite:\n            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)\n            if not proceed:\n                return\n        if str(filepath).endswith(\".keras\"):\n            saving_lib.save_model(self, filepath)\n        elif str(filepath).endswith((\".h5\", \".hdf5\")):\n            # Deprecation warnings\n            warnings.warn(\n                \"You are saving your model as an HDF5 file via `model.save()`. \"\n                \"This file format is considered legacy. \"\n                \"We recommend using instead the native Keras format, \"\n                \"e.g. `model.save('my_model.keras')`.\"\n            )\n            legacy_h5_format.save_model_to_hdf5(\n                self, filepath, overwrite, include_optimizer\n            )\n        else:\n            raise ValueError(\n                \"Invalid filepath extension for saving. \"\n                \"Please add either a `.keras` extension for the native Keras \"\n                f\"format (recommended) or a `.h5` extension. \"\n                \"Use `tf.saved_model.save()` if you want to export a \"\n                \"SavedModel for use with TFLite/TFServing/etc. \"\n                f\"Received: filepath={filepath}.\"\n            )\n",
 "new": "        return saving_api.save_model(\n            self, filepath, overwrite=overwrite, **kwargs\n        )\n"
}
~~~

**Result 10**

~~~
Edited keras/models/model.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "keras/models/model.py",
 "old": "from keras.legacy.saving import legacy_h5_format\n",
 "new": ""
}
~~~

**Result 11**

~~~
Edited keras/models/model.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "keras/saving/__init__.py",
 "old": "from keras.saving.saving_api import load_model\n",
 "new": "from keras.saving.saving_api import load_model\nfrom keras.saving.saving_api import save_model\n"
}
~~~

**Result 12**

~~~
Edited keras/saving/__init__.py (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/saving keras/models keras/legacy/saving keras/callbacks keras/export keras/utils/torch_utils_test.py keras/layers/preprocessing 2>&1 | grep -E \"^E  |^FAILED|^ERROR|passed|failed\" | cut -c1-200; git diff -- keras/models keras/saving/__init__.py; ruff --version && ruff check keras/models keras/saving; black --check keras/models keras/saving; isort --check keras/models keras/saving; flake8 keras/models/model.py keras/saving",
 "timeout_s": 1800
}
~~~

**Result 13**

~~~
exit code 127, 4.8s
E   ModuleNotFoundError: No module named 'torch'
ERROR keras/utils/torch_utils_test.py
diff --git a/keras/models/model.py b/keras/models/model.py
index ee89bb424..4e87c19f9 100644
--- a/keras/models/model.py
+++ b/keras/models/model.py
@@ -7,7 +7,6 @@ from keras import backend
 from keras import utils
 from keras.api_export import keras_export
 from keras.layers.layer import Layer
-from keras.legacy.saving import legacy_h5_format
 from keras.models.variable_mapping import map_trackable_variables
 from keras.saving import saving_api
 from keras.saving import saving_lib
@@ -303,60 +302,9 @@ class Model(Trainer, Layer):

         Thus models can be reinstantiated in the exact same state.
         """
-        include_optimizer = kwargs.pop("include_optimizer", True)
-        save_format = kwargs.pop("save_format", None)
-        if kwargs:
-            raise ValueError(
-                "The following argument(s) are not supported: "
-                f"{list(kwargs.keys())}"
-            )
-        if save_format:
-            if str(filepath).endswith((".h5", ".hdf5")) or str(
-                filepath
-            ).endswith(".keras"):
-                warnings.warn(
-                    "The `save_format` argument is deprecated in Keras 3. "
-                    "We recommend removing this argument as it can be inferred "
-                    "from the file path. "
-                    f"Received: save_format={save_format}"
-                )
-            else:
-                raise ValueError(
-                    "The `save_format` argument is deprecated in Keras 3. "
-                    "Please remove this argument and pass a file path with "
-                    "either `.keras` or `.h5` extension."
-                    f"Received: save_format={save_format}"
-                )
-        try:
-            exists = os.path.exists(filepath)
-        except TypeError:
-            exists = False
-        if exists and not overwrite:
-            proceed = io_utils.ask_to_proceed_with_overwrite(filepath)
-            if not proceed:
-                return
-        if str(filepath).endswith(".keras"):
-            saving_lib.save_model(self, filepath)
-        elif str(filepath).endswith((".h5", ".hdf5")):
-            # Deprecation warnings
-            warnings.warn(
-                "You are saving your model as an HDF5 file via `model.save()`. "
-                "This file format is considered legacy. "
-                "We recommend using instead the native Keras format, "
-                "e.g. `model.save('my_model.keras')`."
-            )
-            legacy_h5_format.save_model_to_hdf5(
-                self, filepath, overwrite, include_optimizer
-            )
-        else:
-            raise ValueError(
-                "Invalid filepath extension for saving. "
-                "Please add either a `.keras` extension for the native Keras "
-                f"format (recommended) or a `.h5` extension. "
-                "Use `tf.saved_model.save()` if you want to export a "
-                "SavedModel for use with TFLite/TFServing/etc. "
-                f"Received: filepath={filepath}."
-            )
+        return saving_api.save_model(
+            self, filepath, overwrite=overwrite, **kwargs
+        )

     @traceback_utils.filter_traceback
     def save_weights(self, filepath, overwrite=True):
diff --git a/keras/saving/__init__.py b/keras/saving/__init__.py
index 9f709a3c1..963ad1b6f 100644
--- a/keras/saving/__init__.py
+++ b/keras/saving/__init__.py
@@ -5,5 +5,6 @@ from keras.saving.object_registration import get_registered_name
 from keras.saving.object_registration import get_registered_object
 from keras.saving.object_registration import register_keras_serializable
 from keras.saving.saving_api import load_model
+from keras.saving.saving_api import save_model
 from keras.saving.serialization_lib import deserialize_keras_object
 from keras.saving.serialization_lib import serialize_keras_object
/usr/bin/bash: line 1: ruff: command not found
/usr/bin/bash: line 1: black: command not found
/usr/bin/bash: line 1: isort: command not found
/usr/bin/bash: line 1: flake8: command not found

~~~

**Assistant**

~~~
The torch test can't be collected because torch isn't installed, and that aborted the whole run. I'll rerun without it and add the `save_format` entry missing from the `save_model` docstring.
~~~

#### 14. edit

~~~
{
 "path": "keras/saving/saving_api.py",
 "old": "            location, or instead ask the user via an interactive prompt.\n\n    Example:",
 "new": "            location, or instead ask the user via an interactive prompt.\n        save_format: Deprecated. The format is inferred from the extension\n            of `filepath`.\n\n    Example:"
}
~~~

**Result 14**

~~~
Edited keras/saving/saving_api.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "keras/models/model.py",
 "old": "            save_format: Format to use, as a string. Only the `\"keras\"`\n                format is supported at this time.",
 "new": "            save_format: Deprecated. The format is inferred from the\n                extension of `filepath`."
}
~~~

**Result 15**

~~~
Edited keras/models/model.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/saving keras/models keras/legacy/saving keras/callbacks keras/export keras/layers/preprocessing 2>&1 | grep -E \"^E  |^FAILED|^ERROR|passed|failed\" | cut -c1-200; git status --short",
 "timeout_s": 1800
}
~~~

**Result 16**

~~~
exit code 0, 41.1s
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
============= 7 failed, 396 passed, 2 skipped, 1 xpassed in 37.25s =============
 M keras/models/model.py
 M keras/saving/__init__.py
 M keras/saving/saving_api.py
 M keras/saving/saving_api_test.py
?? model.h5
?? model.keras

~~~

**Solver note**

~~~
Seven tests still fail on `np.Inf`, which NumPy 2 removed, in callback code I haven't touched. I'll run the ModelCheckpoint tests with a temporary shim, then delete the two stray files from the earlier test run.


~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; rm model.h5 model.keras; python -c \"\nimport numpy as np, sys, pytest\nnp.Inf = np.inf\nsys.exit(pytest.main(['-q','keras/callbacks/model_checkpoint_test.py','keras/callbacks/reduce_lr_on_plateau_test.py','keras/saving/saving_api_test.py']))\" 2>&1 | grep -E \"^E  |^FAILED|passed|failed\"; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 17.6s
============================= 34 passed in 12.59s ==============================
 M keras/models/model.py
 M keras/saving/__init__.py
 M keras/saving/saving_api.py
 M keras/saving/saving_api_test.py

~~~

**Assistant**

~~~
`model.save()` now just calls `keras.saving.save_model()`, so the saving logic lives in one place. The saving, model, export and preprocessing tests pass.

Seven callback tests fail in this environment, all because the callbacks use `np.Inf`, which NumPy 2 removed. I didn't touch that code, and those tests pass when I temporarily define `np.Inf`. `torch_utils_test.py` couldn't run because torch isn't installed.

**Changes**
- **`keras/models/model.py`**: the duplicated body of `Model.save()` is gone; it passes `overwrite` and any other arguments straight through.
- **`keras/saving/__init__.py`**: now also exports `save_model`. Before this, `keras.saving.save_model` didn't resolve when running from the source tree, even though `load_model` did.
- **Docstrings**: both now describe `save_format` as deprecated.

**Behaviour changes in `model.save()`**
- **Warnings:** the HDF5 and `save_format` deprecation messages now go through `absl.logging` instead of Python's `warnings`. An existing test requires this for `save_model()`. Anyone filtering or catching them with the `warnings` module will notice.
- **Overwrite prompt:** saving over an existing `.h5` or `.hdf5` file with `overwrite=False` now asks once. It used to ask twice.
- **Unsupported extensions:** these now give an error straight away, without asking about overwriting first.

I added tests to `keras/saving/saving_api_test.py` that hold `model.save()` to the same behaviour as `save_model()`. They cover file formats, overwriting, `include_optimizer`, warnings and errors.

`FeatureSpace.save()` is separate: it isn't a `Model` method and never had the duplicated code, so I left it alone.
~~~

Session completed.
