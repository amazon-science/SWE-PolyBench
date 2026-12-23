# keras-team__keras-19924

Local evaluation result: resolved.

Submitted patch SHA-256: `53745fc8ead16a443b39f4e559a5c0bf480aa899607e95aeb8dcfb8f600014ce`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat keras/src/saving/saving_lib.py; git log --oneline -8 -- keras/src/saving/saving_lib.py
~~~

**Result 1**

~~~
exit code 0, 0.6s
a2e9a5252 Fix compatibility of `random.beta` in tf.data (#19923)
656df40ff Internally, replace `FloatDTypePolicy` with `DTypePolicy` (#19918)
558d38c52 Fix `export_lib.make_tensor_spec` (#19915)
b038ce297 Avoid None shape entries in TimeDistributed
9cfe208f8 Skip TF sparse test on GPU
"""Python-based idempotent model-saving functionality."""

import datetime
import io
import json
import pathlib
import tempfile
import warnings
import zipfile

import ml_dtypes
import numpy as np

from keras.src import backend
from keras.src.backend.common import global_state
from keras.src.layers.layer import Layer
from keras.src.losses.loss import Loss
from keras.src.metrics.metric import Metric
from keras.src.optimizers.optimizer import Optimizer
from keras.src.saving.serialization_lib import ObjectSharingScope
from keras.src.saving.serialization_lib import deserialize_keras_object
from keras.src.saving.serialization_lib import serialize_keras_object
from keras.src.trainers.compile_utils import CompileMetrics
from keras.src.utils import file_utils
from keras.src.utils import naming
from keras.src.version import __version__ as keras_version

try:
    import h5py
except ImportError:
    h5py = None

_CONFIG_FILENAME = "config.json"
_METADATA_FILENAME = "metadata.json"
_VARS_FNAME = "model.weights"  # Will become e.g. "model.weights.h5"
_VARS_FNAME_H5 = _VARS_FNAME + ".h5"
_VARS_FNAME_NPZ = _VARS_FNAME + ".npz"
_ASSETS_DIRNAME = "assets"


def save_model(model, filepath, weights_format="h5", zipped=True):
    """Save a zip-archive representing a Keras model to the given file or path.

    The zip-based archive contains the following structure:

    - JSON-based configuration file (config.json): Records of model, layer, and
        other saveables' configuration.
    - H5-based saveable state files, found in respective directories, such as
        model/states.npz, model/dense_layer/states.npz, etc.
    - Metadata file.

    The states of Keras saveables (layers, optimizers, loss, and metrics) are
    automatically saved as long as they can be discovered through the attributes
    returned by `dir(Model)`. Typically, the state includes the variables
    associated with the saveable, but some specially purposed layers may
    contain more such as the vocabularies stored in the hashmaps. The saveables
    define how their states are saved by exposing `save_state()` and
    `load_state()` APIs.

    For the case of layer states, the variables will be visited as long as
    they are either 1) referenced via layer attributes, or 2) referenced via a
    container (list, tuple, or dict), and the container is referenced via a
    layer attribute.
    """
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

    if isinstance(filepath, io.IOBase):
        _save_model_to_fileobj(model, filepath, weights_format)
        return

    filepath = str(filepath)
    if zipped and not filepath.endswith(".keras"):
        raise ValueError(
            "Invalid `filepath` argument: expected a `.keras` extension. "
            f"Received: filepath={filepath}"
        )
    if not zipped and filepath.endswith(".keras"):
        raise ValueError(
            "When using `zipped=False`, the `filepath` argument should not "
            f"end in `.keras`. Received: filepath={filepath}"
        )
    if not zipped:
        _save_model_to_dir(model, filepath, weights_format)
    else:
        if file_utils.is_remote_path(filepath):
            # Remote path. Zip to local memory byte io and copy to remote
            zip_filepath = io.BytesIO()
            _save_model_to_fileobj(model, zip_filepath, weights_format)
            with file_utils.File(filepath, "wb") as f:
                f.write(zip_filepath.getvalue())
        else:
            with open(filepath, "wb") as f:
                _save_model_to_fileobj(model, f, weights_format)


def _serialize_model_as_json(model):
    with ObjectSharingScope():
        serialized_model_dict = serialize_keras_object(model)
    config_json = json.dumps(serialized_model_dict)
    metadata_json = json.dumps(
        {
            "keras_version": keras_version,
            "date_saved": datetime.datetime.now().strftime("%Y-%m-%d@%H:%M:%S"),
        }
    )
    return config_json, metadata_json


def _save_model_to_dir(model, dirpath, weights_format):
    if not file_utils.exists(dirpath):
        file_utils.makedirs(dirpath)
    config_json, metadata_json = _serialize_model_as_json(model)
    with open(file_utils.join(dirpath, _METADATA_FILENAME), "w") as f:
        f.write(metadata_json)
    with open(file_utils.join(dirpath, _CONFIG_FILENAME), "w") as f:
        f.write(config_json)
    weights_filepath = file_utils.join(dirpath, _VARS_FNAME_H5)
    assert_dirpath = file_utils.join(dirpath, _ASSETS_DIRNAME)
    try:
        if weights_format == "h5":
            weights_store = H5IOStore(weights_filepath, mode="w")
        elif weights_format == "npz":
            weights_store = NpzIOStore(weights_filepath, mode="w")
        else:
            raise ValueError(
                "Unknown `weights_format` argument. "
                "Expected 'h5' or 'npz'. "
                f"Received: weights_format={weights_format}"
            )
        asset_store = DiskIOStore(assert_dirpath, mode="w")
        _save_state(
            model,
            weights_store=weights_store,
            assets_store=asset_store,
            inner_path="",
            visited_saveables=set(),
        )
    finally:
        weights_store.close()
        asset_store.close()


def _save_model_to_fileobj(model, fileobj, weights_format):
    config_json, metada
...[17257 characters omitted]...
_names[name]}"
            else:
                used_names[name] = 0
            _save_state(
                saveable,
                weights_store,
                assets_store,
                inner_path=file_utils.join(inner_path, name).replace("\\", "/"),
                visited_saveables=visited_saveables,
            )


def _load_container_state(
    container,
    weights_store,
    assets_store,
    inner_path,
    skip_mismatch,
    visited_saveables,
    failed_saveables,
    error_msgs,
):
    from keras.src.saving.keras_saveable import KerasSaveable

    used_names = {}
    if isinstance(container, dict):
        container = list(container.values())

    for saveable in container:
        if isinstance(saveable, KerasSaveable):
            name = naming.to_snake_case(saveable.__class__.__name__)
            if name in used_names:
                used_names[name] += 1
                name = f"{name}_{used_names[name]}"
            else:
                used_names[name] = 0
            _load_state(
                saveable,
                weights_store,
                assets_store,
                inner_path=file_utils.join(inner_path, name).replace("\\", "/"),
                skip_mismatch=skip_mismatch,
                visited_saveables=visited_saveables,
                failed_saveables=failed_saveables,
                error_msgs=error_msgs,
            )


class DiskIOStore:
    """Asset store backed by disk storage.

    If `archive` is specified, then `root_path` refers to the filename
    inside the archive.

    If `archive` is not specified, then `root_path` refers to the full path of
    the target directory.
    """

    def __init__(self, root_path, archive=None, mode=None):
        self.mode = mode
        self.root_path = root_path
        self.archive = archive
        self.tmp_dir = None
        if self.archive:
            self.tmp_dir = get_temp_dir()
            if self.mode == "r":
                self.archive.extractall(path=self.tmp_dir)
            self.working_dir = file_utils.join(
                self.tmp_dir, self.root_path
            ).replace("\\", "/")
            if self.mode == "w":
                file_utils.makedirs(self.working_dir)
        else:
            if mode == "r":
                self.working_dir = root_path
            else:
                self.tmp_dir = get_temp_dir()
                self.working_dir = file_utils.join(
                    self.tmp_dir, self.root_path
                ).replace("\\", "/")
                file_utils.makedirs(self.working_dir)

    def make(self, path):
        if not path:
            return self.working_dir
        path = file_utils.join(self.working_dir, path).replace("\\", "/")
        if not file_utils.exists(path):
            file_utils.makedirs(path)
        return path

    def get(self, path):
        if not path:
            return self.working_dir
        path = file_utils.join(self.working_dir, path).replace("\\", "/")
        if file_utils.exists(path):
            return path
        return None

    def close(self):
        if self.mode == "w" and self.archive:
            _write_to_zip_recursively(
                self.archive, self.working_dir, self.root_path
            )
        if self.tmp_dir and file_utils.exists(self.tmp_dir):
            file_utils.rmtree(self.tmp_dir)


class H5IOStore:
    def __init__(self, root_path, archive=None, mode="r"):
        """Numerical variable store backed by HDF5.

        If `archive` is specified, then `root_path` refers to the filename
        inside the archive.

        If `archive` is not specified, then `root_path` refers to the path of
        the h5 file on disk.
        """
        self.root_path = root_path
        self.mode = mode
        self.archive = archive
        self.io_file = None

        if self.archive:
            if self.mode == "w":
                self.io_file = io.BytesIO()
            else:
                self.io_file = self.archive.open(self.root_path, "r")
            self.h5_file = h5py.File(self.io_file, mode=self.mode)
        else:
            self.h5_file = h5py.File(root_path, mode=self.mode)

    def make(self, path):
        return H5Entry(self.h5_file, path, mode="w")

    def get(self, path):
        return H5Entry(self.h5_file, path, mode="r")

    def close(self):
        self.h5_file.close()
        if self.mode == "w" and self.archive:
            self.archive.writestr(self.root_path, self.io_file.getvalue())
        if self.io_file:
            self.io_file.close()


class H5Entry:
    """Leaf entry in a H5IOStore."""

    def __init__(self, h5_file, path, mode):
        self.h5_file = h5_file
        self.path = path
        self.mode = mode

        if mode == "w":
            if not path:
                self.group = self.h5_file.create_group("vars")
            else:
                self.group = self.h5_file.create_group(self.path).create_group(
                    "vars"
                )
        else:
            found = False
            if not path:
                self.group = self.h5_file["vars"]
                found = True
            elif path in self.h5_file and "vars" in self.h5_file[path]:
                self.group = self.h5_file[path]["vars"]
                found = True
            else:
                # No hit.
                # Fix for 2.13 compatibility
                if "_layer_checkpoint_dependencies" in self.h5_file:
                    path = path.replace(
                        "layers", "_layer_checkpoint_dependencies"
                    )
                    self.path = path
                    if path in self.h5_file and "vars" in self.h5_file[path]:
                        self.group = self.h5_file[path]["vars"]
                        found = True
            if not found:
                self.group = {}

    def __len__(self):
        return self.group.__len__()

    def keys(self):
        return self.group.keys()

    def items(self):
        return self.group.items()

    def values(self):
        return self.group.values()

    def __setitem__(self, key, value):
        if self.mode != "w":
            raise ValueError("Setting a value is only allowed in write mode.")
        value = backend.convert_to_numpy(value)
        if backend.standardize_dtype(value.dtype) == "bfloat16":
            ds = self.group.create_dataset(key, data=value)
            ds.attrs["dtype"] = "bfloat16"
        else:
            self.group[key] = value

    def __getitem__(self, name):
        value = self.group[name]
        if "dtype" in value.attrs and value.attrs["dtype"] == "bfloat16":
            value = np.array(value, dtype=ml_dtypes.bfloat16)
        return value


class NpzIOStore:
    def __init__(self, root_path, archive=None, mode="r"):
        """Numerical variable store backed by NumPy.savez/load.

         If `archive` is specified, then `root_path` refers to the filename
        inside the archive.

        If `archive` is not specified, then `root_path` refers to the path of
        the npz file on disk.
        """
        self.root_path = root_path
        self.mode = mode
        self.archive = archive
        if mode == "w":
            self.contents = {}
        else:
            if self.archive:
                self.f = archive.open(root_path, mode="r")
            else:
                self.f = open(root_path, mode="rb")
            self.contents = np.load(self.f, allow_pickle=True)

    def make(self, path):
        if not path:
            self.contents["__root__"] = {}
            return self.contents["__root__"]
        self.contents[path] = {}
        return self.contents[path]

    def get(self, path):
        if not path:
            if "__root__" in self.contents:
                return dict(self.contents["__root__"])
            return {}
        if path in self.contents:
            return self.contents[path].tolist()
        return {}

    def close(self):
        if self.mode == "w":
            if self.archive:
                self.f = self.archive.open(
                    self.root_path, mode="w", force_zip64=True
                )
            else:
                self.f = open(self.root_path, mode="wb")
            np.savez(self.f, **self.contents)
        self.f.close()


def get_temp_dir():
    temp_dir = tempfile.mkdtemp()
    testfile = tempfile.TemporaryFile(dir=temp_dir)
    testfile.close()
    return temp_dir


def get_attr_skiplist(obj_type):
    skiplist = global_state.get_global_attribute(
        f"saving_attr_skiplist_{obj_type}", None
    )
    if skiplist is not None:
        return skiplist

    skiplist = [
        "_self_unconditional_dependency_names",
    ]
    if obj_type == "Layer":
        ref_obj = Layer()
        skiplist += dir(ref_obj)
    elif obj_type == "Functional":
        ref_obj = Layer()
        skiplist += dir(ref_obj) + ["operations", "_operations"]
    elif obj_type == "Sequential":
        ref_obj = Layer()
        skiplist += dir(ref_obj) + ["_functional"]
    elif obj_type == "Metric":
        ref_obj_a = Metric()
        ref_obj_b = CompileMetrics([], [])
        skiplist += dir(ref_obj_a) + dir(ref_obj_b)
    elif obj_type == "Optimizer":
        ref_obj = Optimizer(1.0)
        skiplist += dir(ref_obj)
        skiplist.remove("variables")
    elif obj_type == "Loss":
        ref_obj = Loss()
        skiplist += dir(ref_obj)
    else:
        raise ValueError(
            f"get_attr_skiplist got invalid {obj_type=}. "
            "Accepted values for `obj_type` are "
            "['Layer', 'Functional', 'Sequential', 'Metric', "
            "'Optimizer', 'Loss']"
        )

    global_state.set_global_attribute(
        f"saving_attr_skiplist_{obj_type}", skiplist
    )
    return skiplist
e0eaac473 Add option to save unzipped Keras model.
9cf4e9481 Improve `save_model` and `load_model` (#19852)
3382b31f1 Saveable logic touchups
276776268 Pickle support for all saveables (#19592)
1937d487b Generate API (#19530)

~~~

#### 2. bash

~~~
cd /testbed; cat keras/src/saving/saving_lib_test.py; grep -rn "_VARS_FNAME\|model.weights.h5\|H5IOStore\|NpzIOStore\|DiskIOStore" --include=*.py . | grep -v "saving/saving_lib"
~~~

**Result 2**

~~~
exit code 0, 0.3s
"""Tests for Keras python-based idempotent saving functions."""

import json
import os
import warnings
import zipfile
from io import BytesIO
from pathlib import Path
from unittest import mock

import numpy as np
import pytest

import keras
from keras.src import ops
from keras.src import testing
from keras.src.saving import saving_lib


@keras.saving.register_keras_serializable(package="my_custom_package")
class MyDense(keras.layers.Layer):
    def __init__(self, units, **kwargs):
        super().__init__(**kwargs)
        self.units = units
        self.nested_layer = keras.layers.Dense(self.units, name="dense")

    def build(self, input_shape):
        self.additional_weights = [
            self.add_weight(
                shape=(),
                name="my_additional_weight",
                initializer="ones",
                trainable=True,
            ),
            self.add_weight(
                shape=(),
                name="my_additional_weight_2",
                initializer="ones",
                trainable=True,
            ),
        ]
        self.weights_in_dict = {
            "my_weight": self.add_weight(
                shape=(),
                name="my_dict_weight",
                initializer="ones",
                trainable=True,
            ),
        }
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

    def load_assets(self, inner_path):
        with open(os.path.join(inner_path, "assets.txt"), "r") as f:
            text = f.read()
        self.assets = text

    def load_own_variables(self, store):
        self.stored_variables = np.array(store["variables"])


@keras.saving.register_keras_serializable(package="my_custom_package")
class CustomModelX(keras.Model):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.dense1 = MyDense(1, name="my_dense_1")
        self.dense2 = MyDense(1, name="my_dense_2")

    def call(self, inputs):
        out = self.dense1(inputs)
        return self.dense2(out)

    def one(self):
        return 1


@keras.saving.register_keras_serializable(package="my_custom_package")
class ModelWithCustomSaving(keras.Model):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.custom_dense = LayerWithCustomSaving(1)

    def call(self, inputs):
        return self.custom_dense(inputs)


@keras.saving.register_keras_serializable(package="my_custom_package")
class CompileOverridingModel(keras.Model):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.dense1 = MyDense(1)

    def compile(self, *args, **kwargs):
        super().compile(*args, **kwargs)

    def call(self, inputs):
        return self.dense1(inputs)


@keras.saving.register_keras_serializable(package="my_custom_package")
class CompileOverridingSequential(keras.Sequential):
    def compile(self, *args, **kwargs):
        super().compile(*args, **kwargs)


@keras.saving.register_keras_serializable(package="my_custom_package")
class SubclassFunctional(keras.Model):
    """Subclassed functional identical to `_get_basic_functional_model`."""

    def __init__(self, **kwargs):
        inputs = keras.Input(shape=(4,), batch_size=2)
        dense = keras.layers.Dense(1, name="first_dense")
        x = dense(inputs)
        outputs = keras.layers.Dense(1, name="second_dense")(x)
        super().__init__(inputs=inputs, outputs=outputs, **kwargs)
        # Attrs for layers in the functional graph should not affect saving
        self.layer_attr = dense

    @property
    def layer_property(self):
        # Properties for layers in the functional graph should not affect saving
        return self.layer_attr

    def get_config(self):
        return {}

    @classmethod
    def from_config(cls, config):
        return cls(**config)


@keras.saving.register_keras_serializable(package="my_custom_package")
def my_mean_squared_error(y_true, y_pred):
    """Identical to built-in `mean_squared_error`, but as a custom fn."""
    return ops.mean(ops.square(y_pred - y_true), axis=-1)


def _get_subclassed_model(compile=True):
    subclassed_model = CustomModelX(name="custom_model_x")
    if compile:
        subclassed_model.compile(
            optimizer="adam",
            loss=my_mean_squared_error,
            metrics=[keras.metrics.Hinge(), "mse"],
        )
    return subclassed_model


def _get_custom_sequential_model(compile=True):
    sequential_model = keras.Sequential(
        [MyDense(1), MyDense(1)], name="sequential"
    )
    if compile:
        sequential_model.compile(
            optimizer="adam",
            loss=my_mean_squared_error,
            metrics=[keras.metrics.Hinge(), "mse"],
        )
    return sequential_model


def _get_basic_sequential_model(compile=True):
    sequential_model = keras.Sequential(
        [
            keras.layers.Dense(1, name="dense_1"),
            keras.layers.Dense(1, name="dense_2"),
        ],
        name="sequential",
    )
    if compile:
        sequential_model.compile(
            optimizer="adam",
            loss=my_mean_squared_error,
            metrics=[keras.metrics.Hinge(), "mse"],
        )
    return sequential_model


def _get_custom_functional_model(compile=True):
    inputs = keras.Input(shape=(4,), batch_size=2)
    x
...[21798 characters omitted]...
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
                ),
            ]
        )
        ref_out = model(data)
        model.save(temp_filepath)
        model = saving_lib.load_model(temp_filepath)
        out = model(data)
        self.assertAllClose(ref_out, out, atol=1e-6)


# This class is properly registered with a `get_config()` method.
# However, since it does not subclass keras.layers.Layer, it lacks
# `from_config()` for deserialization.
@keras.saving.register_keras_serializable()
class GrowthFactor:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, inputs):
        return inputs * self.factor

    def get_config(self):
        return {"factor": self.factor}


@keras.saving.register_keras_serializable(package="Complex")
class FactorLayer(keras.layers.Layer):
    def __init__(self, factor, **kwargs):
        super().__init__(**kwargs)
        self.factor = factor

    def call(self, x):
        return x * self.factor

    def get_config(self):
        return {"factor": self.factor}


# This custom model does not explicitly deserialize the layers it includes
# in its `get_config`. Explicit deserialization in a `from_config` override
# or `__init__` is needed here, or an error will be thrown at loading time.
@keras.saving.register_keras_serializable(package="Complex")
class ComplexModel(keras.layers.Layer):
    def __init__(self, first_layer, second_layer=None, **kwargs):
        super().__init__(**kwargs)
        self.first_layer = first_layer
        if second_layer is not None:
            self.second_layer = second_layer
        else:
            self.second_layer = keras.layers.Dense(8)

    def get_config(self):
        config = super().get_config()
        config.update(
            {
                "first_layer": self.first_layer,
                "second_layer": self.second_layer,
            }
        )
        return config

    def call(self, inputs):
        return self.first_layer(self.second_layer(inputs))


class SavingBattleTest(testing.TestCase):
    def test_custom_object_without_from_config(self):
        temp_filepath = os.path.join(
            self.get_temp_dir(), "custom_fn_model.keras"
        )

        inputs = keras.Input(shape=(4, 4))
        outputs = keras.layers.Dense(1, activation=GrowthFactor(0.5))(inputs)
        model = keras.Model(inputs, outputs)

        model.save(temp_filepath)

        with self.assertRaisesRegex(
            TypeError, "Unable to reconstruct an instance"
        ):
            _ = saving_lib.load_model(temp_filepath)

    def test_complex_model_without_explicit_deserialization(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "complex_model.keras")

        inputs = keras.Input((32,))
        outputs = ComplexModel(first_layer=FactorLayer(0.5))(inputs)
        model = keras.Model(inputs, outputs)

        model.save(temp_filepath)

        with self.assertRaisesRegex(TypeError, "are explicitly deserialized"):
            _ = saving_lib.load_model(temp_filepath)

    def test_redefinition_of_trackable(self):
        """Test that a trackable can be aliased under a new name."""

        class NormalModel(keras.Model):
            def __init__(self):
                super().__init__()
                self.dense = keras.layers.Dense(3)

            def call(self, x):
                return self.dense(x)

        class WeirdModel(keras.Model):
            def __init__(self):
                super().__init__()
                # This property will be traversed first,
                # but "_dense" isn't in the saved file
                # generated by NormalModel.
                self.a_dense = keras.layers.Dense(3)

            @property
            def dense(self):
                return self.a_dense

            def call(self, x):
                return self.dense(x)

        temp_filepath = os.path.join(
            self.get_temp_dir(), "normal_model.weights.h5"
        )
        model_a = NormalModel()
        model_a(np.random.random((2, 2)))
        model_a.save_weights(temp_filepath)
        model_b = WeirdModel()
        model_b(np.random.random((2, 2)))
        model_b.load_weights(temp_filepath)
        self.assertAllClose(
            model_a.dense.kernel.numpy(), model_b.dense.kernel.numpy()
        )

    def test_legacy_h5_format(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "custom_model.h5")

        inputs = keras.Input((32,))
        x = MyDense(2)(inputs)
        outputs = CustomModelX()(x)
        model = keras.Model(inputs, outputs)

        x = np.random.random((1, 32))
        ref_out = model(x)

        model.save(temp_filepath)
        new_model = keras.saving.load_model(temp_filepath)
        out = new_model(x)
        self.assertAllClose(ref_out, out, atol=1e-6)

    def test_nested_functional_model_saving(self):
        def func(in_size=4, out_size=2, name=None):
            inputs = keras.layers.Input(shape=(in_size,))
            outputs = keras.layers.Dense(out_size)((inputs))
            return keras.Model(inputs, outputs=outputs, name=name)

        input_a, input_b = keras.Input((4,)), keras.Input((4,))
        out_a = func(out_size=2, name="func_a")(input_a)
        out_b = func(out_size=3, name="func_b")(input_b)
        model = keras.Model([input_a, input_b], outputs=[out_a, out_b])

        temp_filepath = os.path.join(self.get_temp_dir(), "nested_func.keras")
        model.save(temp_filepath)
        new_model = keras.saving.load_model(temp_filepath)
        x = [np.random.random((2, 4))], np.random.random((2, 4))
        ref_out = model(x)
        out = new_model(x)
        self.assertAllClose(ref_out[0], out[0])
        self.assertAllClose(ref_out[1], out[1])

    def test_nested_shared_functional_model_saving(self):
        def func(in_size=4, out_size=2, name=None):
            inputs = keras.layers.Input(shape=(in_size,))
            outputs = keras.layers.Dense(out_size)((inputs))
            return keras.Model(inputs, outputs=outputs, name=name)

        inputs = [keras.Input((4,)), keras.Input((4,))]
        func_shared = func(out_size=4, name="func_shared")
        shared_a = func_shared(inputs[0])
        shared_b = func_shared(inputs[1])
        out_a = keras.layers.Dense(2)(shared_a)
        out_b = keras.layers.Dense(2)(shared_b)
        model = keras.Model(inputs, outputs=[out_a, out_b])

        temp_filepath = os.path.join(
            self.get_temp_dir(), "nested_shared_func.keras"
        )
        model.save(temp_filepath)
        new_model = keras.saving.load_model(temp_filepath)
        x = [np.random.random((2, 4))], np.random.random((2, 4))
        ref_out = model(x)
        out = new_model(x)
        self.assertAllClose(ref_out[0], out[0])
        self.assertAllClose(ref_out[1], out[1])

    def test_bidirectional_lstm_saving(self):
        inputs = keras.Input((3, 2))
        outputs = keras.layers.Bidirectional(keras.layers.LSTM(64))(inputs)
        model = keras.Model(inputs, outputs)
        temp_filepath = os.path.join(self.get_temp_dir(), "bidir_lstm.keras")
        model.save(temp_filepath)
        new_model = keras.saving.load_model(temp_filepath)
        x = np.random.random((1, 3, 2))
        ref_out = model(x)
        out = new_model(x)
        self.assertAllClose(ref_out, out)
./keras/src/utils/torch_utils_test.py:103:        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.weights.h5")
./keras/src/utils/torch_utils_test.py:146:        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.weights.h5")
./keras/src/layers/convolutional/conv_test.py:691:            self.get_temp_dir(), "lora_model.weights.h5"
./keras/src/layers/core/einsum_dense_test.py:341:            self.get_temp_dir(), "lora_model.weights.h5"
./keras/src/layers/core/einsum_dense_test.py:419:            self.get_temp_dir(), "quantized_model.weights.h5"
./keras/src/layers/core/einsum_dense_test.py:672:            self.get_temp_dir(), "quantized_lora_model.weights.h5"
./keras/src/layers/core/einsum_dense_test.py:876:            self.get_temp_dir(), "quantized_lora_model.weights.h5"
./keras/src/layers/core/embedding_test.py:165:            self.get_temp_dir(), "lora_model.weights.h5"
./keras/src/layers/core/embedding_test.py:249:            self.get_temp_dir(), "quantized_model.weights.h5"
./keras/src/layers/core/embedding_test.py:416:            self.get_temp_dir(), "quantized_lora_model.weights.h5"
./keras/src/layers/core/dense_test.py:255:            self.get_temp_dir(), "lora_model.weights.h5"
./keras/src/layers/core/dense_test.py:367:            self.get_temp_dir(), "quantized_model.weights.h5"
./keras/src/layers/core/dense_test.py:544:            self.get_temp_dir(), "quantized_lora_model.weights.h5"
./keras/src/layers/core/dense_test.py:738:            self.get_temp_dir(), "quantized_float8_model.weights.h5"
./keras/src/layers/attention/multi_head_attention_test.py:343:            self.get_temp_dir(), "lora_model.weights.h5"
./keras/src/saving/saving_api_test.py:76:        filepath = os.path.join(self.get_temp_dir(), "test_model.weights.h5")
./keras/src/saving/saving_api_test.py:185:        weights_filepath = os.path.join(filepath, "model.weights.h5")

~~~

#### 3. bash

~~~
cd /testbed; git log -S"weights_file_path" --stat -p -- keras/src/saving | head -400; cat keras/src/utils/file_utils.py | head -60; cat ~/.keras/keras.json; python -c "import keras;print(keras.__file__, keras.backend.backend())"
~~~

**Result 3**

~~~
exit code 0, 11.4s
commit e0eaac473791f0481c2b292492a4af81eef14153
Author: [author removed]
Date:   Sun Jun 16 21:04:14 2024 -0700

    Add option to save unzipped Keras model.
---
 keras/src/saving/saving_lib.py | 157 +++++++++++++++++++++++++++++++++++------
 1 file changed, 135 insertions(+), 22 deletions(-)

diff --git a/keras/src/saving/saving_lib.py b/keras/src/saving/saving_lib.py
index 7e8580259..6aad62db5 100644
--- a/keras/src/saving/saving_lib.py
+++ b/keras/src/saving/saving_lib.py
@@ -38,7 +38,7 @@ _VARS_FNAME_NPZ = _VARS_FNAME + ".npz"
 _ASSETS_DIRNAME = "assets"


-def save_model(model, filepath, weights_format="h5"):
+def save_model(model, filepath, weights_format="h5", zipped=True):
     """Save a zip-archive representing a Keras model to the given file or path.

     The zip-based archive contains the following structure:
@@ -79,23 +79,31 @@ def save_model(model, filepath, weights_format="h5"):
         return

     filepath = str(filepath)
-    if not filepath.endswith(".keras"):
+    if zipped and not filepath.endswith(".keras"):
         raise ValueError(
             "Invalid `filepath` argument: expected a `.keras` extension. "
             f"Received: filepath={filepath}"
         )
-    if file_utils.is_remote_path(filepath):
-        # Remote path. Zip to local memory byte io and copy to remote
-        zip_filepath = io.BytesIO()
-        _save_model_to_fileobj(model, zip_filepath, weights_format)
-        with file_utils.File(filepath, "wb") as f:
-            f.write(zip_filepath.getvalue())
+    if not zipped and filepath.endswith(".keras"):
+        raise ValueError(
+            "When using `zipped=False`, the `filepath` argument should not "
+            f"end in `.keras`. Received: filepath={filepath}"
+        )
+    if not zipped:
+        _save_model_to_dir(model, filepath, weights_format)
     else:
-        with open(filepath, "wb") as f:
-            _save_model_to_fileobj(model, f, weights_format)
+        if file_utils.is_remote_path(filepath):
+            # Remote path. Zip to local memory byte io and copy to remote
+            zip_filepath = io.BytesIO()
+            _save_model_to_fileobj(model, zip_filepath, weights_format)
+            with file_utils.File(filepath, "wb") as f:
+                f.write(zip_filepath.getvalue())
+        else:
+            with open(filepath, "wb") as f:
+                _save_model_to_fileobj(model, f, weights_format)


-def _save_model_to_fileobj(model, fileobj, weights_format):
+def _serialize_model_as_json(model):
     with ObjectSharingScope():
         serialized_model_dict = serialize_keras_object(model)
     config_json = json.dumps(serialized_model_dict)
@@ -105,6 +113,45 @@ def _save_model_to_fileobj(model, fileobj, weights_format):
             "date_saved": datetime.datetime.now().strftime("%Y-%m-%d@%H:%M:%S"),
         }
     )
+    return config_json, metadata_json
+
+
+def _save_model_to_dir(model, dirpath, weights_format):
+    if not file_utils.exists(dirpath):
+        file_utils.makedirs(dirpath)
+    config_json, metadata_json = _serialize_model_as_json(model)
+    with open(file_utils.join(dirpath, _METADATA_FILENAME), "w") as f:
+        f.write(metadata_json)
+    with open(file_utils.join(dirpath, _CONFIG_FILENAME), "w") as f:
+        f.write(config_json)
+    weights_filepath = file_utils.join(dirpath, _VARS_FNAME_H5)
+    assert_dirpath = file_utils.join(dirpath, _ASSETS_DIRNAME)
+    try:
+        if weights_format == "h5":
+            weights_store = H5IOStore(weights_filepath, mode="w")
+        elif weights_format == "npz":
+            weights_store = NpzIOStore(weights_filepath, mode="w")
+        else:
+            raise ValueError(
+                "Unknown `weights_format` argument. "
+                "Expected 'h5' or 'npz'. "
+                f"Received: weights_format={weights_format}"
+            )
+        asset_store = DiskIOStore(assert_dirpath, mode="w")
+        _save_state(
+            model,
+            weights_store=weights_store,
+            assets_store=asset_store,
+            inner_path="",
+            visited_saveables=set(),
+        )
+    finally:
+        weights_store.close()
+        asset_store.close()
+
+
+def _save_model_to_fileobj(model, fileobj, weights_format):
+    config_json, metadata_json = _serialize_model_as_json(model)

     with zipfile.ZipFile(fileobj, "w") as zf:
         with zf.open(_METADATA_FILENAME, "w") as f:
@@ -167,6 +214,13 @@ def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
     else:
         filepath = str(filepath)
         if not filepath.endswith(".keras"):
+            is_keras_dir = file_utils.isdir(filepath) and file_utils.exists(
+                file_utils.join(filepath, "config.json")
+            )
+            if is_keras_dir:
+                return _load_model_from_dir(
+                    filepath, custom_objects, compile, safe_mode
+                )
             raise ValueError(
                 "Invalid filename: expected a `.keras` extension. "
                 f"Received: filepath={filepath}"
@@ -177,22 +231,81 @@ def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
             )


+def _load_model_from_dir(dirpath, custom_objects, compile, safe_mode):
+    if not file_utils.exists(dirpath):
+        raise ValueError(f"Directory doesn't exist: {dirpath}")
+    if not file_utils.isdir(dirpath):
+        raise ValueError(f"Path isn't a directory: {dirpath}")
+
+    with open(file_utils.join(dirpath, _CONFIG_FILENAME), "r") as f:
+        config_json = f.read()
+    model = _model_from_config(config_json, custom_objects, compile, safe_mode)
+
+    all_filenames = file_utils.listdir(dirpath)
+    try:
+        if _VARS_FNAME_H5 in all_filenames:
+            weights_file_path = file_utils.join(dirpath, _VARS_FNAME_H5)
+            weights_store = H5IOStore(weights_file_path, mode="r")
+        elif _VARS_FNAME_NPZ in all_filenam
...[1630 characters omitted]...

+
+
 def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):
     with zipfile.ZipFile(fileobj, "r") as zf:
         with zf.open(_CONFIG_FILENAME, "r") as f:
             config_json = f.read()

-        # Note: we should NOT use a custom JSON decoder. Anything that
-        # needs custom decoding must be handled in deserialize_keras_object.
-        config_dict = json.loads(config_json)
-        if not compile:
-            # Disable compilation
-            config_dict["compile_config"] = None
-        # Construct the model from the configuration file in the archive.
-        with ObjectSharingScope():
-            model = deserialize_keras_object(
-                config_dict, custom_objects, safe_mode=safe_mode
-            )
+        model = _model_from_config(
+            config_json, custom_objects, compile, safe_mode
+        )

         all_filenames = zf.namelist()
         weights_file_path = None

commit 9cf4e9481d41608ea399a17ffa4f99e4b84d8ded
Author: [author removed]
Date:   Sun Jun 16 03:55:05 2024 +0800

    Improve `save_model` and `load_model` (#19852)

    Improve `save_model` and `load_model`

    Address comments
---
 keras/src/saving/saving_lib.py | 142 +++++++++++++++++++++++++----------------
 1 file changed, 88 insertions(+), 54 deletions(-)

diff --git a/keras/src/saving/saving_lib.py b/keras/src/saving/saving_lib.py
index c16d2ffaf..7e8580259 100644
--- a/keras/src/saving/saving_lib.py
+++ b/keras/src/saving/saving_lib.py
@@ -3,6 +3,7 @@
 import datetime
 import io
 import json
+import pathlib
 import tempfile
 import warnings
 import zipfile
@@ -32,6 +33,8 @@ except ImportError:
 _CONFIG_FILENAME = "config.json"
 _METADATA_FILENAME = "metadata.json"
 _VARS_FNAME = "model.weights"  # Will become e.g. "model.weights.h5"
+_VARS_FNAME_H5 = _VARS_FNAME + ".h5"
+_VARS_FNAME_NPZ = _VARS_FNAME + ".npz"
 _ASSETS_DIRNAME = "assets"


@@ -109,30 +112,50 @@ def _save_model_to_fileobj(model, fileobj, weights_format):
         with zf.open(_CONFIG_FILENAME, "w") as f:
             f.write(config_json.encode())

-        if weights_format == "h5":
-            weights_store = H5IOStore(_VARS_FNAME + ".h5", archive=zf, mode="w")
-        elif weights_format == "npz":
-            weights_store = NpzIOStore(
-                _VARS_FNAME + ".npz", archive=zf, mode="w"
-            )
-        else:
-            raise ValueError(
-                "Unknown `weights_format` argument. "
-                "Expected 'h5' or 'npz'. "
-                f"Received: weights_format={weights_format}"
-            )
+        weights_file_path = None
+        try:
+            if weights_format == "h5":
+                if isinstance(fileobj, io.BufferedWriter):
+                    # First, open the .h5 file, then write it to `zf` at the end
+                    # of the function call.
+                    working_dir = pathlib.Path(fileobj.name).parent
+                    weights_file_path = working_dir / _VARS_FNAME_H5
+                    weights_store = H5IOStore(weights_file_path, mode="w")
+                else:
+                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
+                    # this usage is for pickling.
+                    weights_store = H5IOStore(
+                        _VARS_FNAME_H5, archive=zf, mode="w"
+                    )
+            elif weights_format == "npz":
+                weights_store = NpzIOStore(
+                    _VARS_FNAME_NPZ, archive=zf, mode="w"
+                )
+            else:
+                raise ValueError(
+                    "Unknown `weights_format` argument. "
+                    "Expected 'h5' or 'npz'. "
+                    f"Received: weights_format={weights_format}"
+                )

-        asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="w")
+            asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="w")

-        _save_state(
-            model,
-            weights_store=weights_store,
-            assets_store=asset_store,
-            inner_path="",
-            visited_saveables=set(),
-        )
-        weights_store.close()
-        asset_store.close()
+            _save_state(
+                model,
+                weights_store=weights_store,
+                assets_store=asset_store,
+                inner_path="",
+                visited_saveables=set(),
+            )
+        except:
+            # Skip the final `zf.write` if any exception is raised
+            weights_file_path = None
+            raise
+        finally:
+            weights_store.close()
+            asset_store.close()
+            if weights_file_path:
+                zf.write(weights_file_path, weights_file_path.name)


 def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
@@ -172,36 +195,49 @@ def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):
             )

         all_filenames = zf.namelist()
-        if _VARS_FNAME + ".h5" in all_filenames:
-            weights_store = H5IOStore(_VARS_FNAME + ".h5", archive=zf, mode="r")
-        elif _VARS_FNAME + ".npz" in all_filenames:
-            weights_store = NpzIOStore(
-                _VARS_FNAME + ".npz", archive=zf, mode="r"
-            )
-        else:
-            raise ValueError(
-                f"Expected a {_VARS_FNAME}.h5 or {_VARS_FNAME}.npz file."
-            )
+        weights_file_path = None
+        try:
+            if _VARS_FNAME_H5 in all_filenames:
+                if isinstance(fileobj, io.BufferedReader):
+                    # First, extract the model.weights.h5 file, then load it
+                    # using h5py.
+                    working_dir = pathlib.Path(fileobj.name).parent
+                    zf.extract(_VARS_FNAME_H5, working_dir)
+                    weights_file_path = working_dir / _VARS_FNAME_H5
+                    weights_store = H5IOStore(weights_file_path, mode="r")
+                else:
+                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
+                    # this usage is for pickling.
+                    weights_store = H5IOStore(_VARS_FNAME_H5, zf, mode="r")
+            elif _VARS_FNAME_NPZ in all_filenames:
+                weights_store = NpzIOStore(_VARS_FNAME_NPZ, zf, mode="r")
+            else:
+                raise ValueError(
+                    f"Expected a {_VARS_FNAME_H5} or {_VARS_FNAME_NPZ} file."
+                )

-        if len(all_filenames) > 3:
-            asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="r")
-        else:
-            asset_store = None
-
-        failed_saveables = set()
-        error_msgs = {}
-        _load_state(
-            model,
-            weights_store=weights_store,
-            assets_store=asset_store,
-            inner_path="",
-            visited_saveables=set(),
-            failed_saveables=failed_saveables,
-            error_msgs=error_msgs,
-        )
-        weights_store.close()
-        if asset_store:
-            asset_store.close()
+            if len(all_filenames) > 3:
+                asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="r")
+            else:
+                asset_store = None
+
+            failed_saveables = set()
+            error_msgs = {}
+            _load_state(
+                model,
+                weights_store=weights_store,
+                assets_store=asset_store,
+                inner_path="",
+                visited_saveables=set(),
+                failed_saveables=failed_saveables,
+                error_msgs=error_msgs,
+            )
+        finally:
+            weights_store.close()
+            if asset_store:
+                asset_store.close()
+            if weights_file_path:
import hashlib
import os
import pathlib
import re
import shutil
import tarfile
import urllib
import warnings
import zipfile
from urllib.request import urlretrieve

from keras.src.api_export import keras_export
from keras.src.backend import config
from keras.src.utils import io_utils
from keras.src.utils.module_utils import gfile
from keras.src.utils.progbar import Progbar


def path_to_string(path):
    """Convert `PathLike` objects to their string representation.

    If given a non-string typed path object, converts it to its string
    representation.

    If the object passed to `path` is not among the above, then it is
    returned unchanged. This allows e.g. passthrough of file objects
    through this function.

    Args:
        path: `PathLike` object that represents a path

    Returns:
        A string representation of the path argument, if Python support exists.
    """
    if isinstance(path, os.PathLike):
        return os.fspath(path)
    return path


def resolve_path(path):
    return os.path.realpath(os.path.abspath(path))


def is_path_in_dir(path, base_dir):
    return resolve_path(os.path.join(base_dir, path)).startswith(base_dir)


def is_link_in_dir(info, base):
    tip = resolve_path(os.path.join(base, os.path.dirname(info.name)))
    return is_path_in_dir(info.linkname, base_dir=tip)


def filter_safe_paths(members):
    base_dir = resolve_path(".")
    for finfo in members:
        valid_path = False
        if is_path_in_dir(finfo.name, base_dir):
            valid_path = True
            yield finfo
        elif finfo.issym() or finfo.islnk():
cat: /root/.keras/keras.json: No such file or directory
2026-12-23 12:19:11.053595: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 12:19:12.451624: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow

~~~

#### 4. view

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "start": 115,
 "end": 505
}
~~~

**Result 4**

~~~
keras/src/saving/saving_lib.py, lines 115-505 of 954
115	    )
116	    return config_json, metadata_json
117
118
119	def _save_model_to_dir(model, dirpath, weights_format):
120	    if not file_utils.exists(dirpath):
121	        file_utils.makedirs(dirpath)
122	    config_json, metadata_json = _serialize_model_as_json(model)
123	    with open(file_utils.join(dirpath, _METADATA_FILENAME), "w") as f:
124	        f.write(metadata_json)
125	    with open(file_utils.join(dirpath, _CONFIG_FILENAME), "w") as f:
126	        f.write(config_json)
127	    weights_filepath = file_utils.join(dirpath, _VARS_FNAME_H5)
128	    assert_dirpath = file_utils.join(dirpath, _ASSETS_DIRNAME)
129	    try:
130	        if weights_format == "h5":
131	            weights_store = H5IOStore(weights_filepath, mode="w")
132	        elif weights_format == "npz":
133	            weights_store = NpzIOStore(weights_filepath, mode="w")
134	        else:
135	            raise ValueError(
136	                "Unknown `weights_format` argument. "
137	                "Expected 'h5' or 'npz'. "
138	                f"Received: weights_format={weights_format}"
139	            )
140	        asset_store = DiskIOStore(assert_dirpath, mode="w")
141	        _save_state(
142	            model,
143	            weights_store=weights_store,
144	            assets_store=asset_store,
145	            inner_path="",
146	            visited_saveables=set(),
147	        )
148	    finally:
149	        weights_store.close()
150	        asset_store.close()
151
152
153	def _save_model_to_fileobj(model, fileobj, weights_format):
154	    config_json, metadata_json = _serialize_model_as_json(model)
155
156	    with zipfile.ZipFile(fileobj, "w") as zf:
157	        with zf.open(_METADATA_FILENAME, "w") as f:
158	            f.write(metadata_json.encode())
159	        with zf.open(_CONFIG_FILENAME, "w") as f:
160	            f.write(config_json.encode())
161
162	        weights_file_path = None
163	        try:
164	            if weights_format == "h5":
165	                if isinstance(fileobj, io.BufferedWriter):
166	                    # First, open the .h5 file, then write it to `zf` at the end
167	                    # of the function call.
168	                    working_dir = pathlib.Path(fileobj.name).parent
169	                    weights_file_path = working_dir / _VARS_FNAME_H5
170	                    weights_store = H5IOStore(weights_file_path, mode="w")
171	                else:
172	                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
173	                    # this usage is for pickling.
174	                    weights_store = H5IOStore(
175	                        _VARS_FNAME_H5, archive=zf, mode="w"
176	                    )
177	            elif weights_format == "npz":
178	                weights_store = NpzIOStore(
179	                    _VARS_FNAME_NPZ, archive=zf, mode="w"
180	                )
181	            else:
182	                raise ValueError(
183	                    "Unknown `weights_format` argument. "
184	                    "Expected 'h5' or 'npz'. "
185	                    f"Received: weights_format={weights_format}"
186	                )
187
188	            asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="w")
189
190	            _save_state(
191	                model,
192	                weights_store=weights_store,
193	                assets_store=asset_store,
194	                inner_path="",
195	                visited_saveables=set(),
196	            )
197	        except:
198	            # Skip the final `zf.write` if any exception is raised
199	            weights_file_path = None
200	            raise
201	        finally:
202	            weights_store.close()
203	            asset_store.close()
204	            if weights_file_path:
205	                zf.write(weights_file_path, weights_file_path.name)
206
207
208	def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
209	    """Load a zip archive representing a Keras model."""
210	    if isinstance(filepath, io.IOBase):
211	        return _load_model_from_fileobj(
212	            filepath, custom_objects, compile, safe_mode
213	        )
214	    else:
215	        filepath = str(filepath)
216	        if not filepath.endswith(".keras"):
217	            is_keras_dir = file_utils.isdir(filepath) and file_utils.exists(
218	                file_utils.join(filepath, "config.json")
219	            )
220	            if is_keras_dir:
221	                return _load_model_from_dir(
222	                    filepath, custom_objects, compile, safe_mode
223	                )
224	            raise ValueError(
225	                "Invalid filename: expected a `.keras` extension. "
226	                f"Received: filepath={filepath}"
227	            )
228	        with open(filepath, "rb") as f:
229	            return _load_model_from_fileobj(
230	                f, custom_objects, compile, safe_mode
231	            )
232
233
234	def _load_model_from_dir(dirpath, custom_objects, compile, safe_mode):
235	    if not file_utils.exists(dirpath):
236	        raise ValueError(f"Directory doesn't exist: {dirpath}")
237	    if not file_utils.isdir(dirpath):
238	        raise ValueError(f"Path isn't a directory: {dirpath}")
239
240	    with open(file_utils.join(dirpath, _CONFIG_FILENAME), "r") as f:
241	        config_json = f.read()
242	    model = _model_from_config(config_json, custom_objects, compile, safe_mode)
243
244	    all_filenames = file_utils.listdir(dirpath)
245	    try:
246	        if _VARS_FNAME_H5 in all_filenames:
247	            weights_file_path = file_utils.join(dirpath, _VARS_FNAME_H5)
248	            weights_store = H5IOStore(weights_file_path, mode="r")
249	        elif _VARS_FNAME_NPZ in all_filenames:
250	            weights_file_path = file_utils.join(dirpath, _VARS_FNAME_NPZ)
251	            weights_store = NpzIOStore(weights_file_path, mode="r")
252	        else:
253	            raise ValueError(
254	                f"Expected a {_VARS_FNAME_H5} or {_VARS_FNAME_NPZ} file."
255	            )
256	        if len(all_filenames) > 3:
257	            asset_store = DiskIOStore(
258	                file_utils.join(dirpath, _ASSETS_DIRNAME), mode="r"
259	            )
260
261	        else:
262	            asset_store = None
263
264	        failed_saveables = set()
265	        error_msgs = {}
266	        _load_state(
267	            model,
268	            weights_store=weights_store,
269	            assets_store=asset_store,
270	            inner_path="",
271	            visited_saveables=set(),
272	            failed_saveables=failed_saveables,
273	            error_msgs=error_msgs,
274	        )
275
276	    finally:
277	        weights_store.close()
278	        if asset_store:
279	            asset_store.close()
280
281	    if failed_saveables:
282	        _raise_loading_failure(error_msgs)
283	    return model
284
285
286	def _model_from_config(config_json, custom_objects, compile, safe_mode):
287	    # Note: we should NOT use a custom JSON decoder. Anything that
288	    # needs custom decoding must be handled in deserialize_keras_object.
289	    config_dict = json.loads(config_json)
290	    if not compile:
291	        # Disable compilation
292	        config_dict["compile_config"] = None
293	    # Construct the model from the configuration file in the archive.
294	    with ObjectSharingScope():
295	        model = deserialize_keras_object(
296	            config_dict, custom_objects, safe_mode=safe_mode
297	        )
298	    return model
299
300
301	def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):
302	    with zipfile.ZipFile(fileobj, "r") as zf:
303	        with zf.open(_CONFIG_FILENAME, "r") as f:
304	            config_json = f.read()
305
306	        model = _model_from_config(
307	            config_json, custom_objects, compile, safe_mode
308	        )
309
310	        all_filenames = zf.namelist()
311	        weights_file_path = None
312	        try:
313	            if _VARS_FNAME_H5 in all_filenames:
314	                if isinstance(fileobj, io.BufferedReader):
315	                    # First, extract the model.weights.h5 file, then load it
316	                    # using h5py.
317	                    working_dir = pathlib.Path(fileobj.name).parent
318	                    zf.extract(_VARS_FNAME_H5, working_dir)
319	                    weights_file_path = working_dir / _VARS_FNAME_H5
320	                    weights_store = H5IOStore(weights_file_path, mode="r")
321	                else:
322	                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
323	                    # this usage is for pickling.
324	                    weights_store = H5IOStore(_VARS_FNAME_H5, zf, mode="r")
325	            elif _VARS_FNAME_NPZ in all_filenames:
326	                weights_store = NpzIOStore(_VARS_FNAME_NPZ, zf, mode="r")
327	            else:
328	                raise ValueError(
329	                    f"Expected a {_VARS_FNAME_H5} or {_VARS_FNAME_NPZ} file."
330	                )
331
332	            if len(all_filenames) > 3:
333	                asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="r")
334	            else:
335	                asset_store = None
336
337	            failed_saveables = set()
338	            error_msgs = {}
339	            _load_state(
340	                model,
341	                weights_store=weights_store,
342	                assets_store=asset_store,
343	                inner_path="",
344	                visited_saveables=set(),
345	                failed_saveables=failed_saveables,
346	                error_msgs=error_msgs,
347	            )
348	        finally:
349	            weights_store.close()
350	            if asset_store:
351	                asset_store.close()
352	            if weights_file_path:
353	                weights_file_path.unlink()
354
355	        if failed_saveables:
356	            _raise_loading_failure(error_msgs)
357	    return model
358
359
360	def save_weights_only(model, filepath, objects_to_skip=None):
361	    """Save only the weights of a model to a target filepath (.weights.h5).
362
363	    Note: only supports h5 for now.
364	    """
365	    # TODO: if h5 filepath is remote, create the file in a temporary directory
366	    # then upload it
367	    filepath = str(filepath)
368	    if not filepath.endswith(".weights.h5"):
369	        raise ValueError(
370	            "Invalid `filepath` argument: expected a `.weights.h5` extension. "
371	            f"Received: filepath={filepath}"
372	        )
373	    weights_store = H5IOStore(filepath, mode="w")
374	    if objects_to_skip is not None:
375	        visited_saveables = set(id(o) for o in objects_to_skip)
376	    else:
377	        visited_saveables = set()
378	    _save_state(
379	        model,
380	        weights_store=weights_store,
381	        assets_store=None,
382	        inner_path="",
383	        visited_saveables=visited_saveables,
384	    )
385	    weights_store.close()
386
387
388	def load_weights_only(
389	    model, filepath, skip_mismatch=False, objects_to_skip=None
390	):
391	    """Load the weights of a model from a filepath (.keras or .weights.h5).
392
393	    Note: only supports h5 for now.
394	    """
395	    archive = None
396	    filepath = str(filepath)
397	    if filepath.endswith(".weights.h5"):
398	        # TODO: download file if h5 filepath is remote
399	        weights_store = H5IOStore(filepath, mode="r")
400	    elif filepath.endswith(".keras"):
401	        archive = zipfile.ZipFile(filepath, "r")
402	        weights_store = H5IOStore(_VARS_FNAME_H5, archive=archive, mode="r")
403
404	    failed_saveables = set()
405	    if objects_to_skip is not None:
406	        visited_saveables = set(id(o) for o in objects_to_skip)
407	    else:
408	        visited_saveables = set()
409	    error_msgs = {}
410	    _load_state(
411	        model,
412	        weights_store=weights_store,
413	        assets_store=None,
414	        inner_path="",
415	        skip_mismatch=skip_mismatch,
416	        visited_saveables=visited_saveables,
417	        failed_saveables=failed_saveables,
418	        error_msgs=error_msgs,
419	    )
420	    weights_store.close()
421	    if archive:
422	        archive.close()
423
424	    if failed_saveables:
425	        _raise_loading_failure(error_msgs, warn_only=skip_mismatch)
426
427
428	def _raise_loading_failure(error_msgs, warn_only=False):
429	    first_key = list(error_msgs.keys())[0]
430	    ex_saveable, ex_error = error_msgs[first_key]
431	    msg = (
432	        f"A total of {len(error_msgs)} objects could not "
433	        "be loaded. Example error message for "
434	        f"object {ex_saveable}:\n\n"
435	        f"{ex_error}\n\n"
436	        "List of objects that could not be loaded:\n"
437	        f"{[x[0] for x in error_msgs.values()]}"
438	    )
439	    if warn_only:
440	        warnings.warn(msg)
441	    else:
442	        raise ValueError(msg)
443
444
445	def _write_to_zip_recursively(zipfile_to_save, system_path, zip_path):
446	    if not file_utils.isdir(system_path):
447	        zipfile_to_save.write(system_path, zip_path)
448	    else:
449	        for file_name in file_utils.listdir(system_path):
450	            system_file_path = file_utils.join(system_path, file_name).replace(
451	                "\\", "/"
452	            )
453	            zip_file_path = file_utils.join(zip_path, file_name).replace(
454	                "\\", "/"
455	            )
456	            _write_to_zip_recursively(
457	                zipfile_to_save, system_file_path, zip_file_path
458	            )
459
460
461	def _name_key(name):
462	    """Make sure that private attributes are visited last."""
463	    if name.startswith("_"):
464	        return "~" + name
465	    return name
466
467
468	def _walk_saveable(saveable):
469	    from keras.src.saving.keras_saveable import KerasSaveable
470
471	    if not isinstance(saveable, KerasSaveable):
472	        raise ValueError(
473	            "Expected object to be an "
474	            "instance of `KerasSaveable`, but "
475	            f"got {saveable} of type {type(saveable)}"
476	        )
477
478	    obj_type = saveable._obj_type()
479	    attr_skiplist = get_attr_skiplist(obj_type)
480
481	    # Save all layers directly tracked by Sequential and Functional first.
482	    # This helps avoid ordering concerns for subclassed Sequential or Functional
483	    # models with extra attributes--the internal Keras state take precedence.
484	    if obj_type in ("Sequential", "Functional"):
485	        yield "layers", saveable.layers
486
487	    for child_attr in sorted(dir(saveable), key=lambda x: _name_key(x)):
488	        if child_attr.startswith("__") or child_attr in attr_skiplist:
489	            continue
490	        try:
491	            child_obj = getattr(saveable, child_attr)
492	        except Exception:
493	            # Avoid raising the exception when visiting the attributes.
494	            continue
495	        yield child_attr, child_obj
496
497
498	def _save_state(
499	    saveable,
500	    weights_store,
501	    assets_store,
502	    inner_path,
503	    visited_saveables,
504	):
505	    from keras.src.saving.keras_saveable import KerasSaveable
~~~

#### 5. bash

~~~
cd /testbed; sed -n 215,520p keras/src/saving/saving_lib_test.py
~~~

**Result 5**

~~~
exit code 0, 0.2s


def _get_basic_functional_model(compile=True):
    inputs = keras.Input(shape=(4,), batch_size=2)
    x = keras.layers.Dense(1, name="first_dense")(inputs)
    outputs = keras.layers.Dense(1, name="second_dense")(x)
    functional_model = keras.Model(inputs, outputs)
    if compile:
        functional_model.compile(
            optimizer="adam",
            loss=my_mean_squared_error,
            metrics=[keras.metrics.Hinge(), "mse"],
        )
    return functional_model


def _get_subclassed_functional_model(compile=True):
    functional_model = SubclassFunctional()
    if compile:
        functional_model.compile(
            optimizer="adam",
            loss=my_mean_squared_error,
            metrics=[keras.metrics.Hinge(), "mse"],
        )
    return functional_model


@pytest.mark.requires_trainable_backend
class SavingTest(testing.TestCase):
    def _test_inference_after_instantiation(self, model):
        x_ref = np.random.random((2, 4))
        y_ref = model(x_ref)
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        model.save(temp_filepath)

        loaded_model = saving_lib.load_model(temp_filepath)
        self.assertFalse(model.compiled)
        for w_ref, w in zip(model.variables, loaded_model.variables):
            self.assertAllClose(w_ref, w)
        self.assertAllClose(y_ref, loaded_model(x_ref))

    def test_inference_after_instantiation_subclassed(self):
        model = _get_subclassed_model(compile=False)
        self._test_inference_after_instantiation(model)

    def test_inference_after_instantiation_basic_sequential(self):
        model = _get_basic_sequential_model(compile=False)
        self._test_inference_after_instantiation(model)

    def test_inference_after_instantiation_basic_functional(self):
        model = _get_basic_functional_model(compile=False)
        self._test_inference_after_instantiation(model)

    def test_inference_after_instantiation_custom_sequential(self):
        model = _get_custom_sequential_model(compile=False)
        self._test_inference_after_instantiation(model)

    def test_inference_after_instantiation_custom_functional(self):
        model = _get_custom_functional_model(compile=False)
        self._test_inference_after_instantiation(model)

    def test_inference_after_instantiation_subclassed_functional(self):
        model = _get_subclassed_functional_model(compile=False)
        self._test_inference_after_instantiation(model)

    def _test_compile_preserved(self, model):
        x_ref = np.random.random((2, 4))
        y_ref = np.random.random((2, 1))

        model.fit(x_ref, y_ref)
        out_ref = model(x_ref)
        ref_metrics = model.evaluate(x_ref, y_ref)
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        model.save(temp_filepath)

        loaded_model = saving_lib.load_model(temp_filepath)
        self.assertTrue(model.compiled)
        self.assertTrue(loaded_model.built)
        for w_ref, w in zip(model.variables, loaded_model.variables):
            self.assertAllClose(w_ref, w)
        self.assertAllClose(out_ref, loaded_model(x_ref))

        self.assertEqual(
            model.optimizer.__class__, loaded_model.optimizer.__class__
        )
        self.assertEqual(
            model.optimizer.get_config(), loaded_model.optimizer.get_config()
        )
        for w_ref, w in zip(
            model.optimizer.variables, loaded_model.optimizer.variables
        ):
            self.assertAllClose(w_ref, w)

        new_metrics = loaded_model.evaluate(x_ref, y_ref)
        for ref_m, m in zip(ref_metrics, new_metrics):
            self.assertAllClose(ref_m, m)

    def test_compile_preserved_subclassed(self):
        model = _get_subclassed_model(compile=True)
        self._test_compile_preserved(model)

    def test_compile_preserved_basic_sequential(self):
        model = _get_basic_sequential_model(compile=True)
        self._test_compile_preserved(model)

    def test_compile_preserved_custom_sequential(self):
        model = _get_custom_sequential_model(compile=True)
        self._test_compile_preserved(model)

    def test_compile_preserved_basic_functional(self):
        model = _get_basic_functional_model(compile=True)
        self._test_compile_preserved(model)

    def test_compile_preserved_custom_functional(self):
        model = _get_custom_functional_model(compile=True)
        self._test_compile_preserved(model)

    def test_compile_preserved_subclassed_functional(self):
        model = _get_subclassed_functional_model(compile=True)
        self._test_compile_preserved(model)

    def test_saving_preserve_unbuilt_state(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        subclassed_model = CustomModelX()
        subclassed_model.save(temp_filepath)
        loaded_model = saving_lib.load_model(temp_filepath)
        self.assertEqual(subclassed_model.compiled, loaded_model.compiled)
        self.assertFalse(subclassed_model.built)
        self.assertFalse(loaded_model.built)

    def test_saved_module_paths_and_class_names(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        subclassed_model = _get_subclassed_model()
        x = np.random.random((100, 32))
        y = np.random.random((100, 1))
        subclassed_model.fit(x, y, epochs=1)
        subclassed_model.save(temp_filepath)

        with zipfile.ZipFile(temp_filepath, "r") as z:
            with z.open(saving_lib._CONFIG_FILENAME, "r") as c:
                config_json = c.read()
        config_dict = json.loads(config_json)
        self.assertEqual(
            config_dict["registered_name"], "my_custom_package>CustomModelX"
        )
        self.assertEqual(
            config_dict["compile_config"]["optimizer"],
            keras.src.saving.serialize_keras_object(
                keras.src.optimizers.get("adam")
            ),
        )
        self.assertEqual(
            config_dict["compile_config"]["loss"]["config"],
            "my_mean_squared_error",
        )

    def test_saving_custom_assets_and_variables(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        model = ModelWithCustomSaving()
        model.compile(
            optimizer="adam",
            loss="mse",
        )
        x = np.random.random((100, 32))
        y = np.random.random((100, 1))
        model.fit(x, y, epochs=1)

        # Assert that the archive has not been saved.
        self.assertFalse(os.path.exists(temp_filepath))

        model.save(temp_filepath)

        loaded_model = saving_lib.load_model(temp_filepath)
        self.assertEqual(loaded_model.custom_dense.assets, ASSETS_DATA)
        self.assertEqual(
            loaded_model.custom_dense.stored_variables.tolist(),
            VARIABLES_DATA.tolist(),
        )

    def _test_compile_overridden_warnings(self, model_type):
        temp_filepath = os.path.join(self.get_temp_dir(), "my_model.keras")
        model = (
            CompileOverridingModel()
            if model_type == "subclassed"
            else CompileOverridingSequential(
                [keras.layers.Embedding(4, 1), MyDense(1), MyDense(1)]
            )
        )
        model.compile("sgd", "mse")
        model.save(temp_filepath)

        with mock.patch.object(warnings, "warn") as mock_warn:
            saving_lib.load_model(temp_filepath)
        if not mock_warn.call_args_list:
            raise AssertionError("Did not warn.")
        self.assertIn(
            "`compile()` was not called as part of model loading "
            "because the model's `compile()` method is custom. ",
            mock_warn.call_args_list[0][0][0],
        )

    def test_compile_overridden_warnings_sequential(self):
        self._test_compile_overridden_warnings("sequential")

    def test_compile_overridden_warnings_subclassed(self):
        self._test_compile_overridden_warnings("subclassed")

    def test_metadata(self):
        temp_filepath = Path(
            os.path.join(self.get_temp_dir(), "my_model.keras")
        )
        model = CompileOverridingModel()
        model.save(temp_filepath)
        with zipfile.ZipFile(temp_filepath, "r") as z:
            with z.open(saving_lib._METADATA_FILENAME, "r") as c:
                metadata_json = c.read()
        metadata = json.loads(metadata_json)
        self.assertIn("keras_version", metadata)
        self.assertIn("date_saved", metadata)

    # def test_gfile_copy_local_called(self):
    #     temp_filepath = Path(
    #         os.path.join(self.get_temp_dir(), "my_model.keras")
    #     )
    #     model = CompileOverridingModel()
    #     with mock.patch(
    #         "re.match", autospec=True
    #     ) as mock_re_match, mock.patch(
    #         "tensorflow.compat.v2.io.file_utils.copy", autospec=True
    #     ) as mock_copy:
    #         # Mock Remote Path check to true to test gfile copy logic
    #         mock_re_match.return_value = True
    #         model.save(temp_filepath)
    #         mock_re_match.assert_called()
    #         mock_copy.assert_called()
    #         self.assertIn(str(temp_filepath), mock_re_match.call_args.args)
    #         self.assertIn(str(temp_filepath), mock_copy.call_args.args)

    def test_save_load_weights_only(self):
        temp_filepath = Path(
            os.path.join(self.get_temp_dir(), "mymodel.weights.h5")
        )
        model = _get_basic_functional_model()
        ref_input = np.random.random((2, 4))
        ref_output = model.predict(ref_input)
        saving_lib.save_weights_only(model, temp_filepath)
        model = _get_basic_functional_model()
        saving_lib.load_weights_only(model, temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)
        # Test with Model method
        model = _get_basic_functional_model()
        model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)

    def test_load_weights_only_with_keras_file(self):
        # Test loading weights from whole saved model
        temp_filepath = Path(os.path.join(self.get_temp_dir(), "mymodel.keras"))
        model = _get_basic_functional_model()
        ref_input = np.random.random((2, 4))
        ref_output = model.predict(ref_input)
        saving_lib.save_model(model, temp_filepath)
        model = _get_basic_functional_model()
        saving_lib.load_weights_only(model, temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)
        # Test with Model method
        model = _get_basic_functional_model()
        model.load_weights(temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)

    def test_save_weights_subclassed_functional(self):
        # The subclassed and basic functional model should have the same
        # weights structure.
        temp_filepath = Path(
            os.path.join(self.get_temp_dir(), "mymodel.weights.h5")
        )
        model = _get_basic_functional_model()
        ref_input = np.random.random((2, 4))
        ref_output = model.predict(ref_input)
        # Test saving basic, loading subclassed.
        saving_lib.save_weights_only(model, temp_filepath)
        model = _get_subclassed_functional_model()
        saving_lib.load_weights_only(model, temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)
        # Test saving subclassed, loading basic.
        saving_lib.save_weights_only(model, temp_filepath)
        model = _get_basic_functional_model()
        saving_lib.load_weights_only(model, temp_filepath)
        self.assertAllClose(model.predict(ref_input), ref_output, atol=1e-6)

    def test_compile_arg(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.keras")
        model = _get_basic_functional_model()
        model.compile("sgd", "mse")
        model.fit(np.random.random((2, 4)), np.random.random((2, 1)))
        saving_lib.save_model(model, temp_filepath)

        model = saving_lib.load_model(temp_filepath)
        self.assertEqual(model.compiled, True)
        model = saving_lib.load_model(temp_filepath, compile=False)
        self.assertEqual(model.compiled, False)

    # def test_overwrite(self):
    #     temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.keras")
    #     model = _get_basic_functional_model()
    #     model.save(temp_filepath)
    #     model.save(temp_filepath, overwrite=True)

~~~

#### 6. bash

~~~
cd /testbed; sed -n 520,740p keras/src/saving/saving_lib_test.py; sed -n 150,240p keras/src/saving/saving_api_test.py; grep -rn "saving_lib\._\|saving_lib\.[A-Z]\|_to_fileobj\|_from_fileobj" --include=*.py . | grep -v "saving/saving_lib"
~~~

**Result 6**

~~~
exit code 0, 0.4s
    #     model.save(temp_filepath, overwrite=True)
    #     with self.assertRaises(EOFError):
    #         model.save(temp_filepath, overwrite=False)

    #     temp_filepath = os.path.join(
    #         self.get_temp_dir(), "mymodel.weights.h5"
    #     )
    #     model = _get_basic_functional_model()
    #     model.save_weights(temp_filepath)
    #     model.save_weights(temp_filepath, overwrite=True)
    #     with self.assertRaises(EOFError):
    #         model.save_weights(temp_filepath, overwrite=False)

    def test_partial_load(self):
        temp_filepath = os.path.join(self.get_temp_dir(), "mymodel.keras")
        original_model = keras.Sequential(
            [
                keras.Input(shape=(3,), batch_size=2),
                keras.layers.Dense(4),
                keras.layers.Dense(5),
            ]
        )
        original_model.save(temp_filepath)

        # Test with a model that has a differently shaped layer
        new_model = keras.Sequential(
            [
                keras.Input(shape=(3,), batch_size=2),
                keras.layers.Dense(4),
                keras.layers.Dense(6),
            ]
        )
        new_layer_kernel_value = np.array(new_model.layers[1].kernel)
        with self.assertRaisesRegex(ValueError, "must match"):
            # Doesn't work by default
            new_model.load_weights(temp_filepath)
        # Now it works
        new_model.load_weights(temp_filepath, skip_mismatch=True)
        ref_weights = original_model.layers[0].get_weights()
        new_weights = new_model.layers[0].get_weights()
        self.assertEqual(len(ref_weights), len(new_weights))
        for ref_w, w in zip(ref_weights, new_weights):
            self.assertAllClose(ref_w, w)
        self.assertAllClose(
            np.array(new_model.layers[1].kernel), new_layer_kernel_value
        )

        # Test with a model that has a new layer at the end
        new_model = keras.Sequential(
            [
                keras.Input(shape=(3,), batch_size=2),
                keras.layers.Dense(4),
                keras.layers.Dense(5),
                keras.layers.Dense(5),
            ]
        )
        new_layer_kernel_value = np.array(new_model.layers[2].kernel)
        with self.assertRaisesRegex(ValueError, "received 0 variables"):
            # Doesn't work by default
            new_model.load_weights(temp_filepath)
        # Now it works
        new_model.load_weights(temp_filepath, skip_mismatch=True)
        for layer_index in [0, 1]:
            ref_weights = original_model.layers[layer_index].get_weights()
            new_weights = new_model.layers[layer_index].get_weights()
            self.assertEqual(len(ref_weights), len(new_weights))
            for ref_w, w in zip(ref_weights, new_weights):
                self.assertAllClose(ref_w, w)
        self.assertAllClose(
            np.array(new_model.layers[2].kernel), new_layer_kernel_value
        )

    def test_save_to_fileobj(self) -> None:
        model = keras.Sequential(
            [keras.layers.Dense(1, input_shape=(1,)), keras.layers.Dense(1)]
        )
        model.compile(optimizer="adam", loss="mse")

        out = BytesIO()
        saving_lib.save_model(model, out)
        out.seek(0)
        model = saving_lib.load_model(out)

        model.fit(np.array([1, 2]), np.array([1, 2]))
        pred1 = model.predict(np.array([1, 2]))

        out = BytesIO()
        saving_lib.save_model(model, out)
        out.seek(0)
        new_model = saving_lib.load_model(out)

        pred2 = new_model.predict(np.array([1, 2]))

        self.assertAllClose(pred1, pred2, atol=1e-5)

    def test_save_model_exception_raised(self):
        # Assume we have an error in `save_own_variables`.
        class RaiseErrorLayer(keras.layers.Layer):
            def __init__(self, **kwargs):
                super().__init__(**kwargs)

            def call(self, inputs):
                return inputs

            def save_own_variables(self, store):
                raise ValueError

        model = keras.Sequential([keras.Input([1]), RaiseErrorLayer()])
        filepath = f"{self.get_temp_dir()}/model.keras"
        with self.assertRaises(ValueError):
            saving_lib.save_model(model, filepath)

        # Ensure we don't have a bad "model.weights.h5" inside the zip file.
        self.assertTrue(Path(filepath).exists())
        with zipfile.ZipFile(filepath) as zf:
            all_filenames = zf.namelist()
            self.assertNotIn("model.weights.h5", all_filenames)

    def test_load_model_exception_raised(self):
        # Assume we have an error in `load_own_variables`.
        class RaiseErrorLayer(keras.layers.Layer):
            def __init__(self, **kwargs):
                super().__init__(**kwargs)

            def call(self, inputs):
                return inputs

            def load_own_variables(self, store):
                raise ValueError

        model = keras.Sequential([keras.Input([1]), RaiseErrorLayer()])
        filepath = f"{self.get_temp_dir()}/model.keras"
        saving_lib.save_model(model, filepath)
        with self.assertRaises(ValueError):
            saving_lib.load_model(
                filepath, custom_objects={"RaiseErrorLayer": RaiseErrorLayer}
            )

        # Ensure we don't leave a bad "model.weights.h5" on the filesystem.
        self.assertTrue(Path(filepath).exists())
        self.assertFalse(Path(filepath).with_name("model.weights.h5").exists())


@pytest.mark.requires_trainable_backend
class SavingAPITest(testing.TestCase):
    def test_saving_api_errors(self):
        from keras.src.saving import saving_api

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

    def test_save_unzipped(self):
        """Test saving/loading an unzipped model dir."""
        model = self.get_model()

        # Test error with keras extension
        bad_filepath = os.path.join(self.get_temp_dir(), "test_model.keras")
        with self.assertRaisesRegex(ValueError, "should not end in"):
            saving_api.save_model(model, bad_filepath, zipped=False)

        filepath = os.path.join(self.get_temp_dir(), "test_model_dir")
        saving_api.save_model(model, filepath, zipped=False)

        self.assertTrue(os.path.exists(filepath))
        self.assertTrue(os.path.isdir(filepath))
        config_filepath = os.path.join(filepath, "config.json")
        weights_filepath = os.path.join(filepath, "model.weights.h5")
        self.assertTrue(os.path.exists(config_filepath))
        self.assertTrue(os.path.exists(weights_filepath))

        loaded_model = saving_api.load_model(filepath)
        x = np.random.uniform(size=(10, 3))
        self.assertTrue(np.allclose(model.predict(x), loaded_model.predict(x)))


class LoadWeightsTests(test_case.TestCase, parameterized.TestCase):
    def get_model(self, dtype=None):
        return Sequential(
            [
                layers.Dense(5, input_shape=(3,), dtype=dtype),
                layers.Softmax(),
            ]
        )

    @parameterized.named_parameters(
        named_product(
            source_dtype=["float64", "float32", "float16", "bfloat16"],
            dest_dtype=["float64", "float32", "float16", "bfloat16"],
        )
    )
    def test_load_keras_weights(self, source_dtype, dest_dtype):
        """Test loading keras weights."""
        src_model = self.get_model(dtype=source_dtype)
        filepath = os.path.join(self.get_temp_dir(), "test_weights.weights.h5")
        src_model.save_weights(filepath)
        src_weights = src_model.get_weights()
        dest_model = self.get_model(dtype=dest_dtype)
        dest_model.load_weights(filepath)
        dest_weights = dest_model.get_weights()
        for orig, loaded in zip(src_weights, dest_weights):
            self.assertAllClose(
                orig.astype("float32"),
                loaded.astype("float32"),
                atol=0.001,
                rtol=0.01,
            )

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


./keras/src/models/variable_mapping.py:36:    for child_attr, child_obj in saving_lib._walk_saveable(saveable):
./keras/src/saving/keras_saveable.py:21:        return saving_lib._load_model_from_fileobj(
./keras/src/saving/keras_saveable.py:34:        saving_lib._save_model_to_fileobj(self, buf, "h5")

~~~

**Assistant**

~~~
The cause is that save and load both use a fixed `model.weights.h5` path next to the archive. I'll write the tests before changing the source.
~~~

#### 7. edit

~~~
{
 "path": "keras/src/saving/saving_lib_test.py",
 "old": "        # Ensure we don't leave a bad \"model.weights.h5\" on the filesystem.\n        self.assertTrue(Path(filepath).exists())\n        self.assertFalse(Path(filepath).with_name(\"model.weights.h5\").exists())\n\n",
 "new": "        # Ensure we don't leave a bad \"model.weights.h5\" on the filesystem.\n        self.assertTrue(Path(filepath).exists())\n        self.assertFalse(Path(filepath).with_name(\"model.weights.h5\").exists())\n        self.assertEqual(os.listdir(Path(filepath).parent), [\"model.keras\"])\n\n    def test_save_model_exception_leaves_no_files(self):\n        class RaiseErrorLayer(keras.layers.Layer):\n            def call(self, inputs):\n                return inputs\n\n            def save_own_variables(self, store):\n                raise ValueError(\"custom save error\")\n\n        model = keras.Sequential([keras.Input([1]), RaiseErrorLayer()])\n        temp_dir = self.get_temp_dir()\n        with self.assertRaisesRegex(ValueError, \"custom save error\"):\n            saving_lib.save_model(model, f\"{temp_dir}/model.keras\")\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n\n    def test_save_and_load_leave_no_extra_files(self):\n        for weights_format in (\"h5\", \"npz\"):\n            temp_dir = self.get_temp_dir()\n            filepath = os.path.join(temp_dir, \"model.keras\")\n            model = _get_basic_functional_model()\n            saving_lib.save_model(\n                model, filepath, weights_format=weights_format\n            )\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            with zipfile.ZipFile(filepath) as zf:\n                self.assertIn(f\"model.weights.{weights_format}\", zf.namelist())\n\n            loaded_model = saving_lib.load_model(filepath)\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            for w_ref, w in zip(model.variables, loaded_model.variables):\n                self.assertAllClose(w_ref, w)\n\n            loaded_model.load_weights(filepath) if weights_format == \"h5\" else 0\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n\n    def test_save_and_load_preserve_existing_weights_file(self):\n        # A \"model.weights.h5\" next to the archive belongs to the user.\n        temp_dir = self.get_temp_dir()\n        filepath = os.path.join(temp_dir, \"model.keras\")\n        weights_filepath = os.path.join(temp_dir, \"model.weights.h5\")\n        _get_basic_functional_model().save_weights(weights_filepath)\n        content = Path(weights_filepath).read_bytes()\n\n        saving_lib.save_model(_get_basic_functional_model(), filepath)\n        self.assertEqual(Path(weights_filepath).read_bytes(), content)\n        saving_lib.load_model(filepath)\n        self.assertEqual(Path(weights_filepath).read_bytes(), content)\n\n    def test_save_and_load_with_open_file(self):\n        model = _get_basic_functional_model()\n        temp_dir = self.get_temp_dir()\n        filepath = os.path.join(temp_dir, \"model.keras\")\n\n        def check(open_fn):\n            with open_fn(\"wb\") as f:\n                saving_lib.save_model(model, f)\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            with open_fn(\"rb\") as f:\n                loaded_model = saving_lib.load_model(f)\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            for w_ref, w in zip(model.variables, loaded_model.variables):\n                self.assertAllClose(w_ref, w)\n\n        check(lambda mode: open(filepath, mode))\n        check(lambda mode: open(Path(filepath), mode))\n        # The `name` of these file objects is an integer file descriptor.\n        flags = {\"wb\": os.O_WRONLY | os.O_CREAT, \"rb\": os.O_RDONLY}\n        check(lambda mode: os.fdopen(os.open(filepath, flags[mode]), mode))\n\n    def test_save_and_load_in_read_only_dir(self):\n        # Mock the failure, since permissions don't apply to the root user.\n        model = _get_basic_functional_model()\n        temp_dir = self.get_temp_dir()\n        filepath = os.path.join(temp_dir, \"model.keras\")\n        original_mkdtemp = tempfile.mkdtemp\n\n        def mkdtemp(suffix=None, prefix=None, dir=None):\n            if dir is not None and os.path.samefile(dir, temp_dir):\n                raise PermissionError(\"Read-only directory\")\n            return original_mkdtemp(suffix, prefix, dir)\n\n        with mock.patch.object(tempfile, \"mkdtemp\", mkdtemp):\n            saving_lib.save_model(model, filepath)\n            loaded_model = saving_lib.load_model(filepath)\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n        for w_ref, w in zip(model.variables, loaded_model.variables):\n            self.assertAllClose(w_ref, w)\n\n    def test_load_model_concurrently(self):\n        model = keras.Sequential([keras.Input([1]), keras.layers.Dense(2)])\n        temp_dir = self.get_temp_dir()\n        filepath = os.path.join(temp_dir, \"model.keras\")\n        saving_lib.save_model(model, filepath)\n\n        with multiprocessing.get_context(\"spawn\").Pool(4) as pool:\n            results = [\n                pool.apply_async(_load_model_repeatedly, (filepath,))\n                for _ in range(4)\n            ]\n            for result in results:\n                result.get()  # Re-raises any error from the worker.\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n\n\ndef _load_model_repeatedly(filepath):\n    for _ in range(20):\n        saving_lib.load_model(filepath)\n\n"
}
~~~

**Result 7**

~~~
Edited keras/src/saving/saving_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "keras/src/saving/saving_lib_test.py",
 "old": "            loaded_model.load_weights(filepath) if weights_format == \"h5\" else 0\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n",
 "new": "            if weights_format == \"h5\":\n                loaded_model.load_weights(filepath)\n                self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n"
}
~~~

**Result 8**

~~~
Edited keras/src/saving/saving_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "keras/src/saving/saving_lib_test.py",
 "old": "import json\nimport os\nimport warnings",
 "new": "import json\nimport multiprocessing\nimport os\nimport tempfile\nimport warnings"
}
~~~

**Result 9**

~~~
Edited keras/src/saving/saving_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/saving/saving_lib_test.py 2>&1 | tail -40; git status --short",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
exit code 0, 31.8s
E   - ['model.weights.h5', 'model.keras']
E   + ['model.keras']
_____________ SavingTest.test_save_model_exception_leaves_no_files _____________

self = <keras.src.saving.saving_lib_test.SavingTest testMethod=test_save_model_exception_leaves_no_files>

    def test_save_model_exception_leaves_no_files(self):
        class RaiseErrorLayer(keras.layers.Layer):
            def call(self, inputs):
                return inputs

            def save_own_variables(self, store):
                raise ValueError("custom save error")

        model = keras.Sequential([keras.Input([1]), RaiseErrorLayer()])
        temp_dir = self.get_temp_dir()
        with self.assertRaisesRegex(ValueError, "custom save error"):
            saving_lib.save_model(model, f"{temp_dir}/model.keras")
>       self.assertEqual(os.listdir(temp_dir), ["model.keras"])
E       AssertionError: Lists differ: ['model.weights.h5', 'model.keras'] != ['model.keras']
E
E       First differing element 0:
E       'model.weights.h5'
E       'model.keras'
E
E       First list contains 1 additional elements.
E       First extra element 1:
E       'model.keras'
E
E       - ['model.weights.h5', 'model.keras']
E       + ['model.keras']

keras/src/saving/saving_lib_test.py:677: AssertionError
=========================== short test summary info ============================
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_load_model_concurrently
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_and_load_leave_no_extra_files
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_and_load_preserve_existing_weights_file
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_and_load_with_open_file
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_model_exception_leaves_no_files
======================== 5 failed, 40 passed in 22.22s =========================
 M keras/src/saving/saving_lib_test.py

~~~

**Solver note**

~~~
The failures match the issue: a stray file, a clobbered or deleted neighbour, and concurrent load. Next I'm giving each call its own private temp directory, with a fallback to reading or writing inside the archive if one can't be created.


~~~

#### 11. edit

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "old": "        weights_file_path = None\n        try:\n            if weights_format == \"h5\":\n                if isinstance(fileobj, io.BufferedWriter):\n                    # First, open the .h5 file, then write it to `zf` at the end\n                    # of the function call.\n                    working_dir = pathlib.Path(fileobj.name).parent\n                    weights_file_path = working_dir / _VARS_FNAME_H5\n                    weights_store = H5IOStore(weights_file_path, mode=\"w\")\n                else:\n                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,\n                    # this usage is for pickling.\n                    weights_store = H5IOStore(",
 "new": "        working_dir = None\n        weights_file_path = None\n        weights_store = None\n        asset_store = None\n        try:\n            if weights_format == \"h5\":\n                working_dir = _make_working_dir(fileobj)\n                if working_dir:\n                    # First, open the .h5 file, then write it to `zf` at the end\n                    # of the function call.\n                    weights_file_path = pathlib.Path(\n                        working_dir.name, _VARS_FNAME_H5\n                    )\n                    weights_store = H5IOStore(weights_file_path, mode=\"w\")\n                else:\n                    # Fall back when there is no usable directory on disk, e.g.\n                    # when `fileobj` is an `io.BytesIO`. Typically, this usage\n                    # is for pickling.\n                    weights_store = H5IOStore("
}
~~~

**Result 11**

~~~
Edited keras/src/saving/saving_lib.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "old": "        finally:\n            weights_store.close()\n            asset_store.close()\n            if weights_file_path:\n                zf.write(weights_file_path, weights_file_path.name)\n\n",
 "new": "        finally:\n            if weights_store:\n                weights_store.close()\n            if asset_store:\n                asset_store.close()\n            if weights_file_path:\n                zf.write(weights_file_path, weights_file_path.name)\n            if working_dir:\n                working_dir.cleanup()\n\n\ndef _make_working_dir(fileobj):\n    \"\"\"Create a private temporary directory next to the file on disk.\n\n    The directory is unique to the caller, so that concurrent saving/loading\n    calls never share files, and existing files are never overwritten.\n\n    Returns:\n        A `tempfile.TemporaryDirectory`, or `None` if `fileobj` isn't a named\n        file on disk or if its parent directory isn't writable.\n    \"\"\"\n    if not isinstance(fileobj, (io.BufferedReader, io.BufferedWriter)):\n        return None\n    # `name` can be missing, or be an integer file descriptor.\n    name = getattr(fileobj, \"name\", None)\n    if not isinstance(name, (str, pathlib.Path)):\n        return None\n    try:\n        return tempfile.TemporaryDirectory(dir=pathlib.Path(name).parent)\n    except OSError:\n        return None\n\n"
}
~~~

**Result 12**

~~~
Edited keras/src/saving/saving_lib.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "old": "        weights_file_path = None\n        try:\n            if _VARS_FNAME_H5 in all_filenames:\n                if isinstance(fileobj, io.BufferedReader):\n                    # First, extract the model.weights.h5 file, then load it\n                    # using h5py.\n                    working_dir = pathlib.Path(fileobj.name).parent\n                    zf.extract(_VARS_FNAME_H5, working_dir)\n                    weights_file_path = working_dir / _VARS_FNAME_H5\n                    weights_store = H5IOStore(weights_file_path, mode=\"r\")\n                else:\n                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,\n                    # this usage is for pickling.",
 "new": "        working_dir = None\n        weights_store = None\n        asset_store = None\n        try:\n            if _VARS_FNAME_H5 in all_filenames:\n                working_dir = _make_working_dir(fileobj)\n                if working_dir:\n                    # First, extract the model.weights.h5 file, then load it\n                    # using h5py.\n                    weights_file_path = zf.extract(\n                        _VARS_FNAME_H5, working_dir.name\n                    )\n                    weights_store = H5IOStore(weights_file_path, mode=\"r\")\n                else:\n                    # Fall back when there is no usable directory on disk, e.g.\n                    # when `fileobj` is an `io.BytesIO`. Typically, this usage\n                    # is for pickling."
}
~~~

**Result 13**

~~~
Edited keras/src/saving/saving_lib.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "old": "                asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode=\"r\")\n            else:\n                asset_store = None\n\n            failed",
 "new": "                asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode=\"r\")\n\n            failed"
}
~~~

**Result 14**

~~~
Edited keras/src/saving/saving_lib.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "keras/src/saving/saving_lib.py",
 "old": "            weights_store.close()\n            if asset_store:\n                asset_store.close()\n            if weights_file_path:\n                weights_file_path.unlink()",
 "new": "            if weights_store:\n                weights_store.close()\n            if asset_store:\n                asset_store.close()\n            if working_dir:\n                working_dir.cleanup()"
}
~~~

**Result 15**

~~~
Edited keras/src/saving/saving_lib.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; git diff keras/src/saving/saving_lib.py; python -m pytest -q keras/src/saving keras/src/models keras/src/callbacks 2>&1 | tail -15\nblack --check keras/src/saving 2>&1 | tail -3; flake8 keras/src/saving/saving_lib*.py | head\ncat > /tmp/r.py <<'E'\nimport io,keras,os,tempfile\nfrom keras.src.saving import saving_lib as s\nm=keras.Sequential([keras.Input((3,)),keras.layers.Dense(2)])\nd=tempfile.mkdtemp();os.chdir(d)\nm.save(\"m.keras\");s.load_model(\"m.keras\");print(os.listdir())\ntry: s.save_model(m,\"x.keras\",weights_format=\"bad\")\nexcept Exception as e: print(type(e),e)\nE\npython /tmp/r.py 2>&1 | tail -3; git status --short",
 "timeout_s": 1800
}
~~~

**Result 16**

~~~
exit code 0, 71.4s
diff --git a/keras/src/saving/saving_lib.py b/keras/src/saving/saving_lib.py
index 6aad62db5..cdae246d5 100644
--- a/keras/src/saving/saving_lib.py
+++ b/keras/src/saving/saving_lib.py
@@ -159,18 +159,24 @@ def _save_model_to_fileobj(model, fileobj, weights_format):
         with zf.open(_CONFIG_FILENAME, "w") as f:
             f.write(config_json.encode())

+        working_dir = None
         weights_file_path = None
+        weights_store = None
+        asset_store = None
         try:
             if weights_format == "h5":
-                if isinstance(fileobj, io.BufferedWriter):
+                working_dir = _make_working_dir(fileobj)
+                if working_dir:
                     # First, open the .h5 file, then write it to `zf` at the end
                     # of the function call.
-                    working_dir = pathlib.Path(fileobj.name).parent
-                    weights_file_path = working_dir / _VARS_FNAME_H5
+                    weights_file_path = pathlib.Path(
+                        working_dir.name, _VARS_FNAME_H5
+                    )
                     weights_store = H5IOStore(weights_file_path, mode="w")
                 else:
-                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
-                    # this usage is for pickling.
+                    # Fall back when there is no usable directory on disk, e.g.
+                    # when `fileobj` is an `io.BytesIO`. Typically, this usage
+                    # is for pickling.
                     weights_store = H5IOStore(
                         _VARS_FNAME_H5, archive=zf, mode="w"
                     )
@@ -199,10 +205,36 @@ def _save_model_to_fileobj(model, fileobj, weights_format):
             weights_file_path = None
             raise
         finally:
-            weights_store.close()
-            asset_store.close()
+            if weights_store:
+                weights_store.close()
+            if asset_store:
+                asset_store.close()
             if weights_file_path:
                 zf.write(weights_file_path, weights_file_path.name)
+            if working_dir:
+                working_dir.cleanup()
+
+
+def _make_working_dir(fileobj):
+    """Create a private temporary directory next to the file on disk.
+
+    The directory is unique to the caller, so that concurrent saving/loading
+    calls never share files, and existing files are never overwritten.
+
+    Returns:
+        A `tempfile.TemporaryDirectory`, or `None` if `fileobj` isn't a named
+        file on disk or if its parent directory isn't writable.
+    """
+    if not isinstance(fileobj, (io.BufferedReader, io.BufferedWriter)):
+        return None
+    # `name` can be missing, or be an integer file descriptor.
+    name = getattr(fileobj, "name", None)
+    if not isinstance(name, (str, pathlib.Path)):
+        return None
+    try:
+        return tempfile.TemporaryDirectory(dir=pathlib.Path(name).parent)
+    except OSError:
+        return None


 def load_model(filepath, custom_objects=None, compile=True, safe_mode=True):
@@ -308,19 +340,23 @@ def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):
         )

         all_filenames = zf.namelist()
-        weights_file_path = None
+        working_dir = None
+        weights_store = None
+        asset_store = None
         try:
             if _VARS_FNAME_H5 in all_filenames:
-                if isinstance(fileobj, io.BufferedReader):
+                working_dir = _make_working_dir(fileobj)
+                if working_dir:
                     # First, extract the model.weights.h5 file, then load it
                     # using h5py.
-                    working_dir = pathlib.Path(fileobj.name).parent
-                    zf.extract(_VARS_FNAME_H5, working_dir)
-                    weights_file_path = working_dir / _VARS_FNAME_H5
+                    weights_file_path = zf.extract(
+                        _VARS_FNAME_H5, working_dir.name
+                    )
                     weights_store = H5IOStore(weights_file_path, mode="r")
                 else:
-                    # Fall back when `fileobj` is an `io.BytesIO`. Typically,
-                    # this usage is for pickling.
+                    # Fall back when there is no usable directory on disk, e.g.
+                    # when `fileobj` is an `io.BytesIO`. Typically, this usage
+                    # is for pickling.
                     weights_store = H5IOStore(_VARS_FNAME_H5, zf, mode="r")
             elif _VARS_FNAME_NPZ in all_filenames:
                 weights_store = NpzIOStore(_VARS_FNAME_NPZ, zf, mode="r")
@@ -331,8 +367,6 @@ def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):

             if len(all_filenames) > 3:
                 asset_store = DiskIOStore(_ASSETS_DIRNAME, archive=zf, mode="r")
-            else:
-                asset_store = None

             failed_saveables = set()
             error_msgs = {}
@@ -346,11 +380,12 @@ def _load_model_from_fileobj(fileobj, custom_objects, compile, safe_mode):
                 error_msgs=error_msgs,
             )
         finally:
-            weights_store.close()
+            if weights_store:
+                weights_store.close()
             if asset_store:
                 asset_store.close()
-            if weights_file_path:
-                weights_file_path.unlink()
+            if working_dir:
+                working_dir.cleanup()

         if failed_saveables:
             _raise_loading_failure(error_msgs)

/usr/local/lib/python3.9/site-packages/numpy/__init__.py:397: AttributeError
=========================== short test summary info ============================
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_and_load_leave_no_extra_files
FAILED keras/src/saving/saving_lib_test.py::SavingTest::test_save_and_load_with_open_file
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_with_tf_distribute
======================= 11 failed, 235 passed in 59.18s ========================
/usr/bin/bash: line 2: black: command not found
/usr/bin/bash: line 2: flake8: command not found
2026-12-23 12:22:18.201926: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
['m.keras']
<class 'ValueError'> Unknown `weights_format` argument. Expected 'h5' or 'npz'. Received: weights_format=bad
 M keras/src/saving/saving_lib.py
 M keras/src/saving/saving_lib_test.py

~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/saving/saving_lib_test.py 2>&1 | grep -B25 \"^E  \" | head -120; python -m pytest -q keras/src/callbacks 2>&1 | grep \"^E  \"|sort | uniq -c",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 58.0s
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
keras/src/saving/saving_lib.py:261: in load_model
    return _load_model_from_fileobj(
keras/src/saving/saving_lib.py:391: in _load_model_from_fileobj
    _raise_loading_failure(error_msgs)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

error_msgs = {140734098438512: (<Functional name=functional_1, built=True>, TypeError('iteration over a 0-d array'))}
warn_only = False

    def _raise_loading_failure(error_msgs, warn_only=False):
        first_key = list(error_msgs.keys())[0]
        ex_saveable, ex_error = error_msgs[first_key]
        msg = (
            f"A total of {len(error_msgs)} objects could not "
            "be loaded. Example error message for "
            f"object {ex_saveable}:\n\n"
            f"{ex_error}\n\n"
            "List of objects that could not be loaded:\n"
            f"{[x[0] for x in error_msgs.values()]}"
        )
        if warn_only:
            warnings.warn(msg)
        else:
>           raise ValueError(msg)
E           ValueError: A total of 1 objects could not be loaded. Example error message for object <Functional name=functional_1, built=True>:
E
E           iteration over a 0-d array
E
E           List of objects that could not be loaded:
E           [<Functional name=functional_1, built=True>]
--
    ???
h5py/h5fd.pyx:154: in h5py.h5fd.H5FD_fileobj_get_eof
    ???
h5py/h5fd.pyx:154: in h5py.h5fd.H5FD_fileobj_get_eof
    ???
/usr/local/lib/python3.9/zipfile.py:1092: in seek
    self.read(read_len)
/usr/local/lib/python3.9/zipfile.py:926: in read
    data = self._read1(n)
/usr/local/lib/python3.9/zipfile.py:1016: in _read1
    self._update_crc(data)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <zipfile.ZipExtFile name='model.weights.h5' mode='r'>
newdata = b'\x89HDF\r\n\x1a\n\x00\x00\x00\x00\x00\x08\x08\x00\x04\x00\x10\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\xf...00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'

    def _update_crc(self, newdata):
        # Update the CRC using the given data.
        if self._expected_crc is None:
            # No need to compute the CRC if we don't have a reference value
            return
        self._running_crc = crc32(newdata, self._running_crc)
        # Check the CRC if we're at the end of the file
        if self._eof and self._running_crc != self._expected_crc:
>           raise BadZipFile("Bad CRC-32 for file %r" % self.name)
E           zipfile.BadZipFile: Bad CRC-32 for file 'model.weights.h5'
      9 E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.

~~~

**Solver note**

~~~
Both remaining test failures are unrelated to the fix: an existing NpzIOStore.get bug and a missing O_TRUNC in my os.open test. I'll fix the tests and check the np.Inf callback failures against a clean checkout.


~~~

#### 18. edit

~~~
{
 "path": "keras/src/saving/saving_lib_test.py",
 "old": "        flags = {\"wb\": os.O_WRONLY | os.O_CREAT, \"rb\": os.O_RDONLY}",
 "new": "        flags = {\"wb\": os.O_WRONLY | os.O_TRUNC, \"rb\": os.O_RDONLY}"
}
~~~

**Result 18**

~~~
Edited keras/src/saving/saving_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "keras/src/saving/saving_lib_test.py",
 "old": "        for weights_format in (\"h5\", \"npz\"):\n            temp_dir = self.get_temp_dir()\n            filepath = os.path.join(temp_dir, \"model.keras\")\n            model = _get_basic_functional_model()\n            saving_lib.save_model(\n                model, filepath, weights_format=weights_format\n            )\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            with zipfile.ZipFile(filepath) as zf:\n                self.assertIn(f\"model.weights.{weights_format}\", zf.namelist())\n\n            loaded_model = saving_lib.load_model(filepath)\n            self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n            for w_ref, w in zip(model.variables, loaded_model.variables):\n                self.assertAllClose(w_ref, w)\n\n            if weights_format == \"h5\":\n                loaded_model.load_weights(filepath)\n                self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n",
 "new": "        temp_dir = self.get_temp_dir()\n        filepath = os.path.join(temp_dir, \"model.keras\")\n        model = _get_basic_functional_model()\n        saving_lib.save_model(model, filepath)\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n        with zipfile.ZipFile(filepath) as zf:\n            self.assertIn(\"model.weights.h5\", zf.namelist())\n\n        loaded_model = saving_lib.load_model(filepath)\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n        for w_ref, w in zip(model.variables, loaded_model.variables):\n            self.assertAllClose(w_ref, w)\n\n        loaded_model.load_weights(filepath)\n        self.assertEqual(os.listdir(temp_dir), [\"model.keras\"])\n"
}
~~~

**Result 19**

~~~
Edited keras/src/saving/saving_lib_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/src/saving 2>&1 | tail -5\nrm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base; cd /tmp/base\npython -m pytest -q keras/src/callbacks 2>&1 | tail -11\ncat > /tmp/n.py <<'E'\nimport keras\nfrom keras.src.saving import saving_lib as s\nprint(keras.__file__)\ni=keras.Input((4,));m=keras.Model(i,keras.layers.Dense(1)(i))\ns.save_model(m,\"/tmp/base/n.keras\",weights_format=\"npz\")\ns.load_model(\"/tmp/base/n.keras\")\nE\nPYTHONPATH=/tmp/base python /tmp/n.py 2>&1 | tail -8; rm -rf /tmp/base /tmp/n.py /tmp/r.py; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 63.1s
keras/src/saving/serialization_lib_test.py::SerializationLibTest::test_shared_object PASSED [ 97%]
keras/src/saving/serialization_lib_test.py::SerializationLibTest::test_simple_objects PASSED [ 98%]
keras/src/saving/serialization_lib_test.py::SerializationLibTest::test_tensors_and_shapes PASSED [100%]

============================= 97 passed in 21.89s ==============================
=========================== short test summary info ============================
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
FAILED keras/src/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
FAILED keras/src/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
FAILED keras/src/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_with_tf_distribute
======================== 9 failed, 49 passed in 18.65s =========================
  File "/tmp/base/keras/src/saving/saving_lib.py", line 442, in _raise_loading_failure
    raise ValueError(msg)
ValueError: A total of 1 objects could not be loaded. Example error message for object <Functional name=functional, built=True>:

iteration over a 0-d array

List of objects that could not be loaded:
[<Functional name=functional, built=True>]
 M keras/src/saving/saving_lib.py
 M keras/src/saving/saving_lib_test.py

~~~

**Assistant**

~~~
The issue is fixed: several processes can now load the same `.keras` file at once, and saving no longer leaves a `model.weights.h5` behind. All 97 tests in `keras/src/saving` pass, including a new one where four processes load the same file repeatedly.

**Cause:** both `save_model` and `load_model` used a fixed `model.weights.h5` path next to the archive as a scratch file. Saving never deleted it, and parallel loads deleted each other's copy. A `model.weights.h5` you had put there yourself would also have been overwritten or deleted.

**Fix (`keras/src/saving/saving_lib.py`):**
- **Private scratch directory:** each save or load now uses its own temporary directory next to the model file, and removes it afterwards even if an error occurs.
- **Fallback:** if that directory can't be created (for example, the model folder is read-only), the weights are read or written directly inside the archive, as already happened for in-memory files. This also covers open files that have no usable path.
- **Clearer errors:** a failure early in saving or loading a `.keras` file, such as an unknown `weights_format`, now shows the real error. Before, the cleanup code failed and hid it.

**Tests:** besides the parallel load, I added cases to `saving_lib_test.py` for:
- no leftover files, including after a failed save or load
- an existing `model.weights.h5` staying untouched
- already-open files
- a folder that can't be written to

**Existing problems I left alone:** both also happen without my change.
- Nine tests in `keras/src/callbacks` fail; the errors come from `np.Inf`, which NumPy 2 removed.
- Loading a functional model saved with `weights_format="npz"` fails with "iteration over a 0-d array".
~~~

Session completed.
