# keras-team__keras-18975

Local evaluation result: resolved.

Submitted patch SHA-256: `fe6af63214c1d27c7e2ec323b96adedfead9f1fcf40753c9a6631f1fcd87c212`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; python -c 'import keras; print(keras.__file__, keras.backend.backend())'; ls keras/src/trainers 2>/dev/null || ls keras/trainers; f=$(git ls-files | grep 'trainers/compile_utils.py'); cat $f
~~~

#### 2. bash

~~~
cd /testbed; cat $(git ls-files | grep 'trainers/compile_utils_test.py'); git log --oneline -8 -- $(git ls-files | grep 'trainers/compile_utils'); grep -rn "crossentropy\"\|\"accuracy\"\|\"acc\"\|\"ce\"" --include=*_test.py keras | head -40
~~~

**Result 1**

~~~
exit code 0, 15.9s
4a4a139c7 Fix for https://github.com/keras-team/keras/issues/18941 (#18968)
2fbc05db8 Add a CTC loss class / function (#18967)
7972fcac7 Increase testing tolerance for Conv3d (#18966)
2026-12-23 11:16:16.270943: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:16:18.167406: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py tensorflow
__init__.py
__pycache__
compile_utils.py
compile_utils_test.py
data_adapters
epoch_iterator.py
epoch_iterator_test.py
trainer.py
trainer_test.py
import tree

from keras import backend
from keras import losses as losses_module
from keras import metrics as metrics_module
from keras import ops
from keras.utils.naming import get_object_name


class MetricsList(metrics_module.Metric):
    def __init__(self, metrics, name="metrics_list", output_name=None):
        super().__init__(name=name)
        self.metrics = metrics
        self.output_name = output_name

    def update_state(self, y_true, y_pred, sample_weight=None):
        for m in self.metrics:
            m.update_state(y_true, y_pred, sample_weight=sample_weight)

    def reset_state(self):
        for m in self.metrics:
            m.reset_state()

    def get_result(self):
        return {m.name: m.result() for m in self.metrics}

    def get_config(self):
        raise NotImplementedError

    @classmethod
    def from_config(cls, config):
        raise NotImplementedError


def is_function_like(value):
    if value is None:
        return True
    if isinstance(value, str):
        return True
    if callable(value):
        return True
    return False


def is_binary_or_sparse_categorical(y_true, y_pred):
    y_t_rank = len(y_true.shape)
    y_p_rank = len(y_pred.shape)
    y_t_last_dim = y_true.shape[-1]
    y_p_last_dim = y_pred.shape[-1]

    is_binary = y_p_last_dim == 1
    is_sparse_categorical = (
        y_t_rank < y_p_rank or y_t_last_dim == 1 and y_p_last_dim > 1
    )
    return is_binary, is_sparse_categorical


def get_metric(identifier, y_true, y_pred):
    if identifier is None:
        return None  # Ok to have no metric for an output.

    # Convenience feature for selecting b/t binary, categorical,
    # and sparse categorical.
    if str(identifier).lower() not in ["accuracy", "acc"]:
        metric_obj = metrics_module.get(identifier)
    else:
        is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(
            y_true, y_pred
        )
        if is_binary:
            metric_obj = metrics_module.BinaryAccuracy(name=str(identifier))
        elif is_sparse_categorical:
            metric_obj = metrics_module.SparseCategoricalAccuracy(
                name=str(identifier)
            )
        else:
            metric_obj = metrics_module.CategoricalAccuracy(
                name=str(identifier)
            )

    if isinstance(identifier, str):
        metric_name = identifier
    else:
        metric_name = get_object_name(metric_obj)

    if not isinstance(metric_obj, metrics_module.Metric):
        metric_obj = metrics_module.MeanMetricWrapper(metric_obj)

    metric_obj.name = metric_name
    return metric_obj


def get_loss(identifier, y_true, y_pred):
    if identifier is None:
        return None  # Ok to have no loss for an output.

    # Convenience feature for selecting b/t binary, categorical,
    # and sparse categorical.
    if str(identifier).lower() not in ["crossentropy", "ce"]:
        loss_obj = losses_module.get(identifier)
    else:
        is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(
            y_true, y_pred
        )
        if is_binary:
            loss_obj = losses_module.binary_crossentropy
        elif is_sparse_categorical:
            loss_obj = losses_module.sparse_categorical_crossentropy
        else:
            loss_obj = losses_module.categorical_crossentropy

    if not isinstance(loss_obj, losses_module.Loss):
        if isinstance(identifier, str):
            loss_name = identifier
        else:
            loss_name = get_object_name(loss_obj)
        loss_obj = losses_module.LossFunctionWrapper(loss_obj, name=loss_name)
    return loss_obj


class CompileMetrics(metrics_module.Metric):
    def __init__(
        self,
        metrics,
        weighted_metrics,
        name="compile_metric",
        output_names=None,
    ):
        super().__init__(name=name)
        if metrics and not isinstance(metrics, (list, tuple, dict)):
            raise ValueError(
                "Expected `metrics` argument to be a list, tuple, or dict. "
                f"Received instead: metrics={metrics} of type {type(metrics)}"
            )
        if weighted_metrics and not isinstance(
            weighted_metrics, (list, tuple, dict)
        ):
            raise ValueError(
                "Expected `weighted_metrics` argument to be a list, tuple, or "
                f"dict. Received instead: weighted_metrics={weighted_metrics} "
                f"of type {type(weighted_metrics)}"
            )
        self._user_metrics = metrics
        self._user_weighted_metrics = weighted_metrics
        self.built = False
        self.name = "compile_metrics"
        self.output_names = output_names

    @property
    def metrics(self):
        if not self.built:
            return []
        metrics = []
        for m in self._flat_metrics + self._flat_weighted_metrics:
            if isinstance(m, MetricsList):
                metrics.extend(m.metrics)
            elif m is not None:
                metrics.append(m)
        return metrics

    @property
    def variables(self):
        # Avoiding relying on implicit tracking since
        # CompileMetrics may be instantiated o
...[10514 characters omitted]...
sinstance(y_pred, dict):
            output_names = sorted(list(y_pred.keys()))
        elif isinstance(y_pred, (list, tuple)):
            num_outputs = len(y_pred)
            if all(hasattr(x, "_keras_history") for x in y_pred):
                output_names = [x._keras_history.operation.name for x in y_pred]
            else:
                output_names = None
        else:
            output_names = None
            num_outputs = 1
        if output_names:
            num_outputs = len(output_names)

        y_pred = self._flatten_y(y_pred)
        loss = self._user_loss
        loss_weights = self._user_loss_weights
        flat_losses = []
        flat_loss_weights = []

        if isinstance(loss, dict):
            for name in loss.keys():
                if name not in output_names:
                    raise ValueError(
                        "In the dict argument `loss`, key "
                        f"'{name}' does not correspond to any model output. "
                        f"Received:\nloss={loss}"
                    )
        if num_outputs == 1:
            if isinstance(loss, dict):
                loss = tree.flatten(loss)
            if isinstance(loss, list) and len(loss) == 1:
                loss = loss[0]
            if not is_function_like(loss):
                raise ValueError(
                    "When there is only a single output, the `loss` argument "
                    "must be a callable. "
                    f"Received instead:\nloss={loss} of type {type(loss)}"
                )

        if is_function_like(loss) and tree.is_nested(y_pred):
            # The model has multiple outputs but only one loss fn
            # was provided. Broadcast loss to all outputs.
            loss = tree.map_structure(lambda x: loss, y_pred)

        # Iterate over all possible loss formats:
        # plain function, list/tuple, dict
        if is_function_like(loss):
            flat_losses.append(get_loss(loss, y_true, y_pred))
            if loss_weights:
                if not isinstance(loss_weights, float):
                    raise ValueError(
                        "When there is only a single output, the "
                        "`loss_weights` argument "
                        "must be a Python float. "
                        f"Received instead: loss_weights={loss_weights} of "
                        f"type {type(loss_weights)}"
                    )
                flat_loss_weights.append(loss_weights)
            else:
                flat_loss_weights.append(1.0)
        elif isinstance(loss, (list, tuple)):
            loss = tree.flatten(loss)
            if len(loss) != len(y_pred):
                raise ValueError(
                    "For a model with multiple outputs, "
                    "when providing the `loss` argument as a list, "
                    "it should have as many entries as the model has outputs. "
                    f"Received:\nloss={loss}\nof length {len(loss)} "
                    f"whereas the model has {len(y_pred)} outputs."
                )
            if not all(is_function_like(e) for e in loss):
                raise ValueError(
                    "For a model with multiple outputs, "
                    "when providing the `loss` argument as a list, "
                    "each list entry should be a callable (the loss function "
                    "corresponding to that output). "
                    f"Received: loss={loss}"
                )
            flat_losses = [
                get_loss(fn, y_true, y_pred) for fn in loss if fn is not None
            ]
            if loss_weights:
                if not isinstance(loss_weights, (list, tuple)):
                    raise ValueError(
                        "If the `loss` argument is provided as a list/tuple, "
                        "the `loss_weight` argument should also be provided as "
                        "a list/tuple, of equal length. "
                        f"Received: loss_weights={loss_weights}"
                    )
                if len(loss_weights) != len(y_pred):
                    raise ValueError(
                        "For a model with multiple outputs, "
                        "when providing the `loss_weights` argument as a list, "
                        "it should have as many entries as the model has "
                        f"outputs. Received: loss_weights={loss_weights} of "
                        f"length {len(loss_weights)} whereas the model has "
                        f"{len(y_pred)} outputs."
                    )
                if not all(isinstance(e, (int, float)) for e in loss_weights):
                    raise ValueError(
                        "For a model with multiple outputs, when providing "
                        "the `loss_weights` argument as a list, "
                        "each list entry should be a Python int or float (the "
                        "weighting coefficient corresponding to the loss for "
                        f"that output). Received: loss_weights={loss_weights}"
                    )
                flat_loss_weights = list(loss_weights)
            else:
                flat_loss_weights = [1.0 for _ in loss]
        elif isinstance(loss, dict):
            if output_names is None:
                raise ValueError(
                    "Argument `loss` can only be provided as a dict "
                    "when the model also returns a dict of outputs. "
                    f"Received loss={loss}"
                )
            for name in loss.keys():
                if isinstance(loss[name], list) and len(loss[name]) == 1:
                    loss[name] = loss[name][0]
                if not is_function_like(loss[name]):
                    raise ValueError(
                        "For a model with multiple outputs, "
                        "when providing the `loss` argument as a dict, "
                        "each dict entry should be a callable (the loss "
                        "function corresponding to that output). "
                        f"At key '{name}', received invalid type:\n{loss[name]}"
                    )
            for name, yt, yp in zip(output_names, y_true, y_pred):
                if name in loss:
                    if loss[name]:
                        flat_losses.append(get_loss(loss[name], yt, yp))
                    else:
                        flat_losses.append(None)
                else:
                    flat_losses.append(None)
            if loss_weights:
                if not isinstance(loss_weights, dict):
                    raise ValueError(
                        "If the `loss` argument is provided as a dict, "
                        "the `loss_weight` argument should also be provided as "
                        f"a dict. Received: loss_weights={loss_weights}"
                    )
                for name in loss_weights.keys():
                    if name not in output_names:
                        raise ValueError(
                            "In the dict argument `loss_weights`, key "
                            f"'{name}' does not correspond to any model "
                            f"output. Received: loss_weights={loss_weights}"
                        )
                    if not isinstance(loss_weights[name], float):
                        raise ValueError(
                            "For a model with multiple outputs, "
                            "when providing the `loss_weights` argument as a "
                            "dict, each dict entry should be a Python float "
                            "(the weighting coefficient corresponding to the "
                            f"loss for that output). At key '{name}', "
                            f"received invalid type:\n{loss_weights[name]}"
                        )
                for name in output_names:
                    if name in loss_weights:
                        flat_loss_weights.append(loss_weights[name])
                    else:
                        flat_loss_weights.append(1.0)
            else:
                flat_loss_weights = [1.0 for _ in flat_losses]
        self.flat_losses = flat_losses
        self.flat_loss_weights = flat_loss_weights
        self.built = True

    def __call__(self, y_true, y_pred, sample_weight=None):
        with ops.name_scope(self.name):
            return self.call(y_true, y_pred, sample_weight)

    def _flatten_y(self, y):
        if isinstance(y, dict) and self.output_names:
            result = []
            for name in self.output_names:
                if name in y:
                    result.append(y[name])
            return result
        return tree.flatten(y)

    def call(self, y_true, y_pred, sample_weight=None):
        if not self.built:
            self.build(y_true, y_pred)

        y_true = self._flatten_y(y_true)
        y_pred = self._flatten_y(y_pred)

        if sample_weight is not None:
            sample_weight = self._flatten_y(sample_weight)
            # For multi-outputs, repeat sample weights for n outputs.
            if len(sample_weight) < len(y_true):
                sample_weight = [sample_weight[0] for _ in range(len(y_true))]
        else:
            sample_weight = [None for _ in y_true]

        loss_values = []
        for loss, y_t, y_p, loss_weight, sample_weight in zip(
            self.flat_losses,
            y_true,
            y_pred,
            self.flat_loss_weights,
            sample_weight,
        ):
            if loss:
                value = loss_weight * ops.cast(
                    loss(y_t, y_p, sample_weight), dtype=backend.floatx()
                )
                loss_values.append(value)
        if loss_values:
            total_loss = sum(loss_values)
            return total_loss
        return None

    def get_config(self):
        raise NotImplementedError

    @classmethod
    def from_config(cls, config):
        raise NotImplementedError

~~~

**Result 2**

~~~
exit code 0, 1.2s
import numpy as np
from absl.testing import parameterized

from keras import backend
from keras import metrics as losses_module
from keras import metrics as metrics_module
from keras import ops
from keras import testing
from keras.trainers.compile_utils import CompileLoss
from keras.trainers.compile_utils import CompileMetrics


class TestCompileMetrics(testing.TestCase):
    def test_single_output_case(self):
        compile_metrics = CompileMetrics(
            metrics=[metrics_module.MeanSquaredError()],
            weighted_metrics=[metrics_module.MeanSquaredError()],
        )
        # Test symbolic build
        y_true, y_pred = backend.KerasTensor((3, 4)), backend.KerasTensor(
            (3, 4)
        )
        compile_metrics.build(y_true, y_pred)
        # Test eager build
        y_true = np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]])
        y_pred = np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]])
        sample_weight = np.array([1, 0.0, 1])
        compile_metrics.build(y_true, y_pred)

        # Test update / result / reset flow
        compile_metrics.update_state(
            y_true, y_pred, sample_weight=sample_weight
        )
        y_pred = np.array([[0.3, 0.2], [0.1, 0.4], [0.2, 0.3]])
        compile_metrics.update_state(
            y_true, y_pred, sample_weight=sample_weight
        )
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 2)
        self.assertAllClose(result["mean_squared_error"], 0.055833336)
        self.assertAllClose(result["weighted_mean_squared_error"], 0.0725)

        compile_metrics.reset_state()
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 2)
        self.assertAllClose(result["mean_squared_error"], 0.0)
        self.assertAllClose(result["weighted_mean_squared_error"], 0.0)

    def test_list_output_case(self):
        compile_metrics = CompileMetrics(
            metrics=[
                [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(),
                ],
                [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(),
                ],
            ],
            weighted_metrics=[
                [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(),
                ],
                [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(),
                ],
            ],
        )
        # Test symbolic build
        y_true = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        y_pred = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        compile_metrics.build(y_true, y_pred)
        self.assertEqual(len(compile_metrics.metrics), 8)

        # Test eager build
        y_true = [
            np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
            np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
        ]
        y_pred = [
            np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]]),
            np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]]),
        ]
        sample_weight = np.array([1, 0.0, 1])
        compile_metrics.build(y_true, y_pred)
        self.assertEqual(len(compile_metrics.metrics), 8)

        # Test update / result / reset flow
        compile_metrics.update_state(
            y_true, y_pred, sample_weight=sample_weight
        )
        y_pred = [
            np.array([[0.3, 0.2], [0.1, 0.4], [0.2, 0.3]]),
            np.array([[0.3, 0.2], [0.1, 0.4], [0.2, 0.3]]),
        ]
        compile_metrics.update_state(
            y_true, y_pred, sample_weight=sample_weight
        )
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 8)
        self.assertAllClose(result["mean_squared_error"], 0.055833336)
        self.assertAllClose(result["weighted_mean_squared_error"], 0.0725)

        compile_metrics.reset_state()
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 8)
        self.assertAllClose(result["mean_squared_error"], 0.0)
        self.assertAllClose(result["weighted_mean_squared_error"], 0.0)

    def test_dict_output_case(self):
        compile_metrics = CompileMetrics(
            metrics={
                "output_1": [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(name="mse"),
                ],
                "output_2": [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(name="mse"),
                ],
            },
            weighted_metrics={
                "output_1": [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(name="mse"),
                ],
                "output_2": [
                    metrics_module.MeanSquaredError(),
                    metrics_module.MeanSquaredError(name="mse"),
                ],
            },
        )
        # Test symbolic build
        y_true = {
            "output_1": backend.KerasTensor((3, 4)),
            "output_2": backend.KerasTensor((3, 4)),
        }
        y_pred = {
            "output_1": backend.KerasTensor((3, 4)),
            "output_2": backend.KerasTensor((3, 4)),
        }
        compile_metrics.build(y_true, y_pred)
        # Test eager build
        y_true = {
            "output_1": np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
            "output_2": np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
        }
        y_pred = {
            "output_1": np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]]),
            "output_2": np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]]),
        }
        sample_weight = np
...[953 characters omitted]...
)
        self.assertAllClose(result["output_2_mean_squared_error"], 0.055833336)
        self.assertAllClose(result["output_1_mse"], 0.055833336)
        self.assertAllClose(result["output_2_mse"], 0.055833336)
        self.assertAllClose(
            result["output_1_weighted_mean_squared_error"], 0.0725
        )
        self.assertAllClose(
            result["output_2_weighted_mean_squared_error"], 0.0725
        )
        self.assertAllClose(result["output_1_weighted_mse"], 0.0725)
        self.assertAllClose(result["output_2_weighted_mse"], 0.0725)

        compile_metrics.reset_state()
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 8)
        self.assertAllClose(result["output_1_mean_squared_error"], 0.0)
        self.assertAllClose(result["output_2_mean_squared_error"], 0.0)
        self.assertAllClose(result["output_1_weighted_mean_squared_error"], 0.0)
        self.assertAllClose(result["output_2_weighted_mean_squared_error"], 0.0)

    def test_name_conversions(self):
        compile_metrics = CompileMetrics(
            metrics=["acc", "accuracy", "mse"],
            weighted_metrics=[],
        )
        y_true = np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]])
        y_pred = np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]])
        compile_metrics.build(y_true, y_pred)
        compile_metrics.update_state(y_true, y_pred, sample_weight=None)
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 3)
        self.assertAllClose(result["acc"], 0.333333)
        self.assertAllClose(result["accuracy"], 0.333333)
        self.assertTrue("mse" in result)

    def test_custom_metric_function(self):
        def my_custom_metric(y_true, y_pred):
            return ops.mean(ops.square(y_true - y_pred), axis=-1)

        compile_metrics = CompileMetrics(
            metrics=[my_custom_metric],
            weighted_metrics=[],
        )
        y_true = np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]])
        y_pred = np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]])
        compile_metrics.build(y_true, y_pred)
        compile_metrics.update_state(y_true, y_pred, sample_weight=None)
        result = compile_metrics.result()
        self.assertIsInstance(result, dict)
        self.assertEqual(len(result), 1)
        self.assertTrue("my_custom_metric" in result)


class TestCompileLoss(testing.TestCase, parameterized.TestCase):
    def test_single_output_case(self):
        compile_loss = CompileLoss(
            loss=losses_module.MeanSquaredError(),
        )
        # Test symbolic build
        y_true, y_pred = backend.KerasTensor((3, 4)), backend.KerasTensor(
            (3, 4)
        )
        compile_loss.build(y_true, y_pred)
        # Test eager build
        y_true = np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]])
        y_pred = np.array([[0.4, 0.1], [0.2, 0.6], [0.6, 0.1]])
        compile_loss.build(y_true, y_pred)
        value = compile_loss(y_true, y_pred)
        self.assertAllClose(value, 0.068333, atol=1e-5)

    @parameterized.parameters(True, False)
    def test_list_output_case(self, broadcast):
        if broadcast:
            # Test broadcasting single loss to all outputs
            compile_loss = CompileLoss(
                loss="mse",
            )
        else:
            compile_loss = CompileLoss(
                loss=["mse", "mse"],
            )
        # Test symbolic build
        y_true = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        y_pred = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        compile_loss.build(y_true, y_pred)
        # Test eager build
        y_true = [
            np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
            np.array([[0.7, 0.8], [0.9, 1.0], [1.1, 1.2]]),
        ]
        y_pred = [
            np.array([[1.2, 1.1], [1.0, 0.9], [0.8, 0.7]]),
            np.array([[0.6, 0.5], [0.4, 0.3], [0.2, 0.1]]),
        ]
        compile_loss.build(y_true, y_pred)
        value = compile_loss(y_true, y_pred)
        self.assertAllClose(value, 0.953333, atol=1e-5)

    @parameterized.parameters(True, False)
    def test_dict_output_case(self, broadcast):
        if broadcast:
            # Test broadcasting single loss to all outputs
            compile_loss = CompileLoss(
                loss="mse",
            )
        else:
            compile_loss = CompileLoss(
                loss={"a": "mse", "b": "mse"},
            )
        # Test symbolic build
        y_true = {
            "a": backend.KerasTensor((3, 4)),
            "b": backend.KerasTensor((3, 4)),
        }
        y_pred = {
            "a": backend.KerasTensor((3, 4)),
            "b": backend.KerasTensor((3, 4)),
        }
        compile_loss.build(y_true, y_pred)
        # Test eager build
        y_true = {
            "a": np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
            "b": np.array([[0.7, 0.8], [0.9, 1.0], [1.1, 1.2]]),
        }
        y_pred = {
            "a": np.array([[1.2, 1.1], [1.0, 0.9], [0.8, 0.7]]),
            "b": np.array([[0.6, 0.5], [0.4, 0.3], [0.2, 0.1]]),
        }
        sample_weight = {
            "a": np.array([1.0, 2.0, 3.0]),
            "b": np.array([3.0, 2.0, 1.0]),
        }
        compile_loss.build(y_true, y_pred)
        value = compile_loss(y_true, y_pred, sample_weight)
        self.assertAllClose(value, 1.266666, atol=1e-5)

    def test_list_loss_dict_data(self):
        compile_loss = CompileLoss(loss=["mse", "mae"], output_names=["b", "a"])
        y_true = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        y_pred = [backend.KerasTensor((3, 4)), backend.KerasTensor((3, 4))]
        compile_loss.build(y_true, y_pred)
        y_true = {
            "a": np.array([[0.1, 0.2], [0.3, 0.4], [0.5, 0.6]]),
            "b": np.array([[0.7, 0.8], [0.9, 1.0], [1.1, 1.2]]),
        }
        y_pred = {
            "a": np.array([[1.2, 1.1], [1.0, 0.9], [0.8, 0.7]]),
            "b": np.array([[0.6, 0.5], [0.4, 0.3], [0.2, 0.1]]),
        }
        value = compile_loss(y_true, y_pred)
        self.assertAllClose(value, 1.07666, atol=1e-5)
72cd8be5c Fix EarlyStopping direction inference.
d771345b6 Fix metric name for metrics with custom metric function. (#18760)
b9be76a13 Convert Keras Core to Keras 3.
keras/models/model_test.py:181:            loss=["mean_squared_error", "binary_crossentropy"],
keras/models/model_test.py:184:                ["mean_squared_error", "accuracy"],
keras/models/model_test.py:215:                ["mse", "acc"],
keras/models/model_test.py:245:            loss=["mean_squared_error", ["binary_crossentropy"]],
keras/models/model_test.py:248:                ["mean_squared_error", "accuracy"],
keras/models/model_test.py:278:                "output_b": ["binary_crossentropy"],
keras/models/model_test.py:282:                "output_b": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:286:                "output_b": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:329:                "output_b": "binary_crossentropy",
keras/models/model_test.py:333:                "output_b": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:337:                "output_b": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:374:                "output_b": "binary_crossentropy",
keras/models/model_test.py:382:                "output_b": ["accuracy"],
keras/models/model_test.py:415:                "output_b": "binary_crossentropy",
keras/models/model_test.py:418:                "output_b": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:446:                "output_c": "binary_crossentropy",
keras/models/model_test.py:485:                "output_b": "binary_crossentropy",
keras/models/model_test.py:488:                "output_c": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:509:                "output_c": "binary_crossentropy",
keras/models/model_test.py:530:                "output_b": "binary_crossentropy",
keras/models/model_test.py:533:                "output_c": ["mean_squared_error", "accuracy"],
keras/models/model_test.py:554:                ["mean_squared_error", "binary_crossentropy"],
keras/metrics/confusion_metrics_test.py:1675:            loss="binary_crossentropy",
keras/metrics/accuracy_metrics_test.py:11:        acc_obj = accuracy_metrics.Accuracy(name="accuracy", dtype="float32")
keras/metrics/accuracy_metrics_test.py:12:        self.assertEqual(acc_obj.name, "accuracy")
keras/metrics/accuracy_metrics_test.py:18:        self.assertEqual(acc_obj_config["name"], "accuracy")
keras/metrics/accuracy_metrics_test.py:23:        self.assertEqual(acc_obj2.name, "accuracy")
keras/metrics/accuracy_metrics_test.py:28:        acc_obj = accuracy_metrics.Accuracy(name="accuracy", dtype="float32")
keras/metrics/accuracy_metrics_test.py:36:        acc_obj = accuracy_metrics.Accuracy(name="accuracy", dtype="float32")
keras/ops/nn_test.py:1796:        model.compile(loss="binary_crossentropy", optimizer="sgd")
keras/trainers/compile_utils_test.py:205:            metrics=["acc", "accuracy", "mse"],
keras/trainers/compile_utils_test.py:215:        self.assertAllClose(result["acc"], 0.333333)
keras/trainers/compile_utils_test.py:216:        self.assertAllClose(result["accuracy"], 0.333333)
keras/callbacks/model_checkpoint_test.py:44:                loss="categorical_crossentropy",
keras/callbacks/model_checkpoint_test.py:46:                metrics=[metrics.Accuracy("acc")],
keras/callbacks/model_checkpoint_test.py:463:                loss="categorical_crossentropy",
keras/callbacks/model_checkpoint_test.py:465:                metrics=[metrics.Accuracy("acc")],
keras/callbacks/early_stopping_test.py:30:                "acc",
keras/callbacks/early_stopping_test.py:31:                "accuracy",
keras/callbacks/early_stopping_test.py:42:            ("auto", "acc", "max"),

~~~

#### 3. bash

~~~
cd /testbed; sed -n 175,420p keras/trainers/compile_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
            output_names = self.output_names
        elif isinstance(y_pred, dict):
            output_names = sorted(list(y_pred.keys()))
        elif isinstance(y_pred, (list, tuple)):
            num_outputs = len(y_pred)
            if all(hasattr(x, "_keras_history") for x in y_pred):
                output_names = [x._keras_history.operation.name for x in y_pred]
            else:
                output_names = None
        else:
            output_names = None
            num_outputs = 1
        if output_names:
            num_outputs = len(output_names)

        y_pred = self._flatten_y(y_pred)
        y_true = self._flatten_y(y_true)

        metrics = self._user_metrics
        weighted_metrics = self._user_weighted_metrics
        self._flat_metrics = self._build_metrics_set(
            metrics,
            num_outputs,
            output_names,
            y_true,
            y_pred,
            argument_name="metrics",
        )
        self._flat_weighted_metrics = self._build_metrics_set(
            weighted_metrics,
            num_outputs,
            output_names,
            y_true,
            y_pred,
            argument_name="weighted_metrics",
        )
        self.built = True

    def _build_metrics_set(
        self, metrics, num_outputs, output_names, y_true, y_pred, argument_name
    ):
        flat_metrics = []
        if isinstance(metrics, dict):
            for name in metrics.keys():
                if name not in output_names:
                    raise ValueError(
                        f"In the dict argument `{argument_name}`, key "
                        f"'{name}' does not correspond to any model "
                        f"output. Received:\n{argument_name}={metrics}"
                    )
        if num_outputs == 1:
            if not metrics:
                flat_metrics.append(None)
            else:
                if isinstance(metrics, dict):
                    metrics = tree.flatten(metrics)
                if not isinstance(metrics, list):
                    metrics = [metrics]
                if not all(is_function_like(m) for m in metrics):
                    raise ValueError(
                        f"Expected all entries in the `{argument_name}` list "
                        f"to be metric objects. Received instead:\n"
                        f"{argument_name}={metrics}"
                    )
                flat_metrics.append(
                    MetricsList(
                        [
                            get_metric(m, y_true[0], y_pred[0])
                            for m in metrics
                            if m is not None
                        ]
                    )
                )
        else:
            if isinstance(metrics, (list, tuple)):
                if len(metrics) != len(y_pred):
                    raise ValueError(
                        "For a model with multiple outputs, "
                        f"when providing the `{argument_name}` argument as a "
                        "list, it should have as many entries as the model has "
                        f"outputs. Received:\n{argument_name}={metrics}\nof "
                        f"length {len(metrics)} whereas the model has "
                        f"{len(y_pred)} outputs."
                    )
                for idx, (mls, yt, yp) in enumerate(
                    zip(metrics, y_true, y_pred)
                ):
                    if not isinstance(mls, list):
                        mls = [mls]
                    name = output_names[idx] if output_names else None
                    if not all(is_function_like(e) for e in mls):
                        raise ValueError(
                            f"All entries in the sublists of the "
                            f"`{argument_name}` list should be metric objects. "
                            f"Found the following sublist with unknown "
                            f"types: {mls}"
                        )
                    flat_metrics.append(
                        MetricsList(
                            [
                                get_metric(m, yt, yp)
                                for m in mls
                                if m is not None
                            ],
                            output_name=name,
                        )
                    )
            elif isinstance(metrics, dict):
                if output_names is None:
                    raise ValueError(
                        f"Argument `{argument_name}` can only be provided as a "
                        "dict when the model also returns a dict of outputs. "
                        f"Received {argument_name}={metrics}"
                    )
                for name in metrics.keys():
                    if not isinstance(metrics[name], list):
                        metrics[name] = [metrics[name]]
                    if not all(is_function_like(e) for e in metrics[name]):
                        raise ValueError(
                            f"All entries in the sublists of the "
                            f"`{argument_name}` dict should be metric objects. "
                            f"At key '{name}', found the following sublist "
                            f"with unknown types: {metrics[name]}"
                        )
                for name, yt, yp in zip(output_names, y_true, y_pred):
                    if name in metrics:
                        flat_metrics.append(
                            MetricsList(
                                [
                                    get_metric(m, yt, yp)
                                    for m in metrics[name]
                                    if m is not None
                                ],
                                output_name=name,
                            )
                        )
                    else:
                        flat_metrics.append(None)
        return flat_metrics

    def _flatten_y(self, y):
        if isinstance(y, dict) and self.output_names:
            result = []
            for name in self.output_names:
                if name in y:
                    result.append(y[name])
            return result
        return tree.flatten(y)

    def update_state(self, y_true, y_pred, sample_weight=None):
        if not self.built:
            self.build(y_true, y_pred)
        y_true = self._flatten_y(y_true)
        y_pred = self._flatten_y(y_pred)
        for m, y_t, y_p in zip(self._flat_metrics, y_true, y_pred):
            if m:
                m.update_state(y_t, y_p)
        if sample_weight is not None:
            sample_weight = self._flatten_y(sample_weight)
            # For multi-outputs, repeat sample weights for n outputs.
            if len(sample_weight) < len(y_true):
                sample_weight = [sample_weight[0] for _ in range(len(y_true))]
        else:
            sample_weight = [None for _ in range(len(y_true))]
        for m, y_t, y_p, s_w in zip(
            self._flat_weighted_metrics, y_true, y_pred, sample_weight
        ):
            if m:
                m.update_state(y_t, y_p, s_w)

    def reset_state(self):
        if not self.built:
            return
        for m in self._flat_metrics:
            if m:
                m.reset_state()
        for m in self._flat_weighted_metrics:
            if m:
                m.reset_state()

    def result(self):
        if not self.built:
            raise ValueError(
                "Cannot get result() since the metric has not yet been built."
            )
        results = {}
        unique_name_counters = {}
        for mls in self._flat_metrics:
            if not mls:
                continue
            for m in mls.metrics:
                name = m.name
                if mls.output_name:
                    name = f"{mls.output_name}_{name}"
                if name not in unique_name_counters:
                    results[name] = m.result()
                    unique_name_counters[name] = 1
                else:
                    index = unique_name_counters[name]
                    unique_name_counters[name] += 1
                    name = f"{name}_{index}"
                    results[name] = m.result()

        for mls in self._flat_weighted_metrics:
            if not mls:
                continue
            for m in mls.metrics:
                name = m.name
                if mls.output_name:
                    name = f"{mls.output_name}_{name}"
                if name not in unique_name_counters:
                    results[name] = m.result()
                    unique_name_counters[name] = 1
                else:
                    name = f"weighted_{m.name}"
                    if mls.output_name:
                        name = f"{mls.output_name}_{name}"
                    if name not in unique_name_counters:
                        unique_name_counters[name] = 1
                    else:
                        index = unique_name_counters[name]
                        unique_name_counters[name] += 1
                        name = f"{name}_{index}"
                    results[name] = m.result()
        return results

    def get_config(self):
        raise NotImplementedError

    @classmethod
    def from_config(cls, config):
        raise NotImplementedError


class CompileLoss(losses_module.Loss):
    def __init__(
        self,
        loss,
        loss_weights=None,
        reduction="sum_over_batch_size",
        output_names=None,
    ):
        if loss_weights and not isinstance(loss_weights, (list, tuple, dict)):
            raise ValueError(
                "Expected `loss_weights` argument to be a list, tuple, or "
                f"dict. Received instead: loss_weights={loss_weights} "

~~~

#### 4. bash

~~~
cd /testbed; sed -n 415,475p keras/trainers/compile_utils.py; grep -n "CompileLoss\|_compile_loss\|_symbolic_build\|output_names" -r keras --include=*.py | grep -v "compile_utils"; sed -n 1,60p keras/models/model_test.py; sed -n 140,300p keras/models/model_test.py; sed -n 535,620p keras/models/model_test.py
~~~

**Result 4**

~~~
exit code 0, 0.4s
        output_names=None,
    ):
        if loss_weights and not isinstance(loss_weights, (list, tuple, dict)):
            raise ValueError(
                "Expected `loss_weights` argument to be a list, tuple, or "
                f"dict. Received instead: loss_weights={loss_weights} "
                f"of type {type(loss_weights)}"
            )
        self._user_loss = loss
        self._user_loss_weights = loss_weights
        self.built = False
        self.output_names = output_names
        super().__init__(name="compile_loss", reduction=reduction)

    def build(self, y_true, y_pred):
        if self.output_names:
            output_names = self.output_names
        elif isinstance(y_pred, dict):
            output_names = sorted(list(y_pred.keys()))
        elif isinstance(y_pred, (list, tuple)):
            num_outputs = len(y_pred)
            if all(hasattr(x, "_keras_history") for x in y_pred):
                output_names = [x._keras_history.operation.name for x in y_pred]
            else:
                output_names = None
        else:
            output_names = None
            num_outputs = 1
        if output_names:
            num_outputs = len(output_names)

        y_pred = self._flatten_y(y_pred)
        loss = self._user_loss
        loss_weights = self._user_loss_weights
        flat_losses = []
        flat_loss_weights = []

        if isinstance(loss, dict):
            for name in loss.keys():
                if name not in output_names:
                    raise ValueError(
                        "In the dict argument `loss`, key "
                        f"'{name}' does not correspond to any model output. "
                        f"Received:\nloss={loss}"
                    )
        if num_outputs == 1:
            if isinstance(loss, dict):
                loss = tree.flatten(loss)
            if isinstance(loss, list) and len(loss) == 1:
                loss = loss[0]
            if not is_function_like(loss):
                raise ValueError(
                    "When there is only a single output, the `loss` argument "
                    "must be a callable. "
                    f"Received instead:\nloss={loss} of type {type(loss)}"
                )

        if is_function_like(loss) and tree.is_nested(y_pred):
            # The model has multiple outputs but only one loss fn
            # was provided. Broadcast loss to all outputs.
            loss = tree.map_structure(lambda x: loss, y_pred)
keras/models/functional.py:162:        self.output_names = [x.name for x in output_layers]
keras/models/model_test.py:31:def _get_model_multi_outputs_list_no_output_names():
keras/models/model_test.py:457:    def test_functional_list_outputs_dict_losses_no_output_names(self):
keras/models/model_test.py:458:        model = _get_model_multi_outputs_list_no_output_names()
keras/trainers/trainer.py:139:        if hasattr(self, "output_names"):
keras/trainers/trainer.py:140:            output_names = self.output_names
keras/trainers/trainer.py:142:            output_names = None
keras/trainers/trainer.py:144:            self._compile_loss = CompileLoss(
keras/trainers/trainer.py:145:                loss, loss_weights, output_names=output_names
keras/trainers/trainer.py:149:            self._compile_loss = None
keras/trainers/trainer.py:152:                metrics, weighted_metrics, output_names=output_names
keras/trainers/trainer.py:313:        if self._compile_loss is not None:
keras/trainers/trainer.py:314:            loss = self._compile_loss(y, y_pred, sample_weight)
keras/backend/numpy/trainer.py:92:    def _symbolic_build(self, data_batch):
keras/backend/numpy/trainer.py:247:                self._symbolic_build(data_batch)
keras/backend/numpy/trainer.py:304:        self._symbolic_build(data)
keras/backend/torch/trainer.py:166:    def _symbolic_build(self, data_batch):
keras/backend/torch/trainer.py:285:                self._symbolic_build(data_batch)
keras/backend/torch/trainer.py:410:                self._symbolic_build(data_batch)
keras/backend/torch/trainer.py:528:        self._symbolic_build(data)
keras/backend/torch/trainer.py:549:        self._symbolic_build(data)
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
        elif loss_type == "dict_lsit":
            loss = {"output_a": [loss]}
        model.compile(
            optimizer="sgd",
            loss=loss,
            metrics={
                "output_a": ["mean_squared_error", "mean_absolute_error"],
            },
            weighted_metrics={
                "output_a": "mean_squared_error",
            },
        )
        # Fit the model to make sure compile_metrics are built
        x = np.random.rand(8, 3)
        y = np.random.rand(8, 1)
        hist = model.fit(
            x,
            y,
            batch_size=2,
            epochs=1,
            verbose=0,
        )
        hist_keys = sorted(hist.history.keys())
        ref_keys = sorted(
            [
                "loss",
                "mean_absolute_error",
                "mean_squared_error",
                "weighted_mean_squared_error",
            ]
        )
        self.assertListEqual(hist_keys, ref_keys)

    def test_functional_list_outputs_list_losses(self):
        model = _get_model_multi_outputs_list()
        self.assertIsInstance(model, Functional)
        x = np.random.rand(8, 3)
        y1 = np.random.rand(8, 1)
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss=["mean_squared_error", "binary_crossentropy"],
            metrics=[
                "mean_squared_error",
                ["mean_squared_error", "accuracy"],
            ],
            loss_weights=[0.1, 2],
        )
        # Fit the model to make sure compile_metrics are built
        hist = model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)
        hist_keys = sorted(hist.history.keys())
        # TODO `tf.keras` also outputs individual losses for outputs
        ref_keys = sorted(
            [
                "loss",
                # "output_a_loss",
                "output_a_mean_squared_error",
                "output_b_accuracy",
                # "output_b_loss",
                "output_b_mean_squared_error",
            ]
        )
        self.assertListEqual(hist_keys, ref_keys)

    def test_functional_list_outputs_list_losses_abbr(self):
        model = _get_model_multi_outputs_list()
        self.assertIsInstance(model, Functional)
        x = np.random.rand(8, 3)
        y1 = np.random.rand(8, 1)
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss=["mse", "bce"],
            metrics=[
                ["bce", "mse", "mae"],
                ["mse", "acc"],
            ],
            loss_weights=[0.1, 2],
        )
        # Fit the model to make sure compile_metrics are built
        hist = model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)
        hist_keys = sorted(hist.history.keys())
        # TODO `tf.keras` also outputs individual losses for outputs
        ref_keys = sorted(
            [
                "loss",
                # "output_a_loss",
                "output_a_bce",
                "output_a_mae",
                "output_a_mse",
                "output_b_acc",
                # "output_b_loss",
                "output_b_mse",
            ]
        )
        self.assertListEqual(hist_keys, ref_keys)

    def test_functional_list_outputs_nested_list_losses(self):
        model = _get_model_multi_outputs_list()
        self.assertIsInstance(model, Functional)
        x = np.random.rand(8, 3)
        y1 = np.random.rand(8, 1)
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss=["mean_squared_error", ["binary_crossentropy"]],
            metrics=[
                "mean_squared_error",
                ["mean_squared_error", "accuracy"],
            ],
            loss_weights=[0.1, 2],
        )
        # Fit the model to make sure compile_metrics are built
        hist = model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)
        hist_keys = sorted(hist.history.keys())
        # TODO `tf.keras` also outputs individual losses for outputs
        ref_keys = sorted(
            [
                "loss",
                # "output_a_loss",
                "output_a_mean_squared_error",
                "output_b_accuracy",
                # "output_b_loss",
                "output_b_mean_squared_error",
            ]
        )
        self.assertListEqual(hist_keys, ref_keys)

    def test_functional_dict_outputs_dict_losses(self):
        model = _get_model_multi_outputs_dict()
        self.assertIsInstance(model, Functional)
        x = np.random.rand(8, 3)
        y1 = np.random.rand(8, 1)
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss={
                "output_a": "mean_squared_error",
                "output_b": ["binary_crossentropy"],
            },
            metrics={
                "output_a": ["mean_squared_error"],
                "output_b": ["mean_squared_error", "accuracy"],
            },
            weighted_metrics={
                "output_a": ["mean_squared_error"],
                "output_b": ["mean_squared_error", "accuracy"],
            },
        )
        # Check dict outputs.
        outputs = model.predict(x)
        self.assertIsInstance(outputs, dict)
        self.assertEqual(outputs["output_a"].shape, (8, 1))
        self.assertEqual(outputs["output_b"].shape, (8, 1))
        # Fit the model to make sure compile_metrics are built
        hist = model.fit(
            x,
            {"output_a": y1, "output_b": y2},
            batch_size=2,
            epochs=1,
            verbose=0,
        )
        # Fit the model to make sure compile_metrics are built
        with self.assertRaisesRegex(
            ValueError,
            "In the dict argument `metrics`, "
            "key 'output_c' does not correspond to any model output",
        ):
            model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)

    def test_functional_list_outputs_invalid_nested_list_losses(self):
        model = _get_model_multi_outputs_list()
        self.assertIsInstance(model, Functional)
        x = np.random.rand(8, 3)
        y1 = np.random.rand(8, 1)
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss=[
                "mean_squared_error",
                ["mean_squared_error", "binary_crossentropy"],
            ],
        )
        # Fit the model to make sure compile_metrics are built
        with self.assertRaisesRegex(
            ValueError,
            "when providing the `loss` argument as a list, "
            "it should have as many entries as the model has outputs",
        ):
            model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)

~~~

#### 5. bash

~~~
cd /testbed; grep -n "def sparse_categorical_crossentropy" -A60 keras/losses/losses.py; grep -n "class LossFunctionWrapper" -A30 keras/losses/losses.py; grep -n "def squeeze_to_same_rank" -A25 keras/losses/loss.py; grep -n "def _symbolic_build" -A70 keras/trainers/trainer.py
~~~

**Result 5**

~~~
exit code 1, 0.4s
1675:def sparse_categorical_crossentropy(
1676-    y_true, y_pred, from_logits=False, ignore_class=None, axis=-1
1677-):
1678-    """Computes the sparse categorical crossentropy loss.
1679-
1680-    Args:
1681-        y_true: Ground truth values.
1682-        y_pred: The predicted values.
1683-        from_logits: Whether `y_pred` is expected to be a logits tensor. By
1684-            default, we assume that `y_pred` encodes a probability distribution.
1685-        ignore_class: Optional integer. The ID of a class to be ignored during
1686-            loss computation. This is useful, for example, in segmentation
1687-            problems featuring a "void" class (commonly -1 or 255) in
1688-            segmentation maps. By default (`ignore_class=None`), all classes are
1689-            considered.
1690-        axis: Defaults to `-1`. The dimension along which the entropy is
1691-            computed.
1692-
1693-    Returns:
1694-        Sparse categorical crossentropy loss value.
1695-
1696-    Examples:
1697-
1698-    >>> y_true = [1, 2]
1699-    >>> y_pred = [[0.05, 0.95, 0], [0.1, 0.8, 0.1]]
1700-    >>> loss = keras.losses.sparse_categorical_crossentropy(y_true, y_pred)
1701-    >>> assert loss.shape == (2,)
1702-    >>> loss
1703-    array([0.0513, 2.303], dtype=float32)
1704-    """
1705-
1706-    if ignore_class is not None:
1707-        res_shape = ops.shape(y_pred)[:-1]
1708-        valid_mask = ops.not_equal(y_true, ops.cast(ignore_class, y_pred.dtype))
1709-        y_true = y_true * ops.cast(valid_mask, y_true.dtype)
1710-        y_pred = y_pred * ops.cast(
1711-            ops.expand_dims(valid_mask, -1), y_pred.dtype
1712-        )
1713-
1714-    res = ops.sparse_categorical_crossentropy(
1715-        y_true,
1716-        y_pred,
1717-        from_logits=from_logits,
1718-        axis=axis,
1719-    )
1720-
1721-    if ignore_class is not None:
1722-        valid_mask = ops.reshape(valid_mask, res_shape)
1723-        res = ops.where(valid_mask, res, 0.0)
1724-
1725-        try:
1726-            res._keras_mask = valid_mask
1727-        except AttributeError:
1728-            pass
1729-
1730-    return res
1731-
1732-
1733-@keras_export(
1734-    [
1735-        "keras.metrics.binary_crossentropy",
12:class LossFunctionWrapper(Loss):
13-    def __init__(
14-        self, fn, reduction="sum_over_batch_size", name=None, **kwargs
15-    ):
16-        super().__init__(reduction=reduction, name=name)
17-        self.fn = fn
18-        self._fn_kwargs = kwargs
19-
20-    def call(self, y_true, y_pred):
21-        y_true, y_pred = squeeze_to_same_rank(y_true, y_pred)
22-        return self.fn(y_true, y_pred, **self._fn_kwargs)
23-
24-    def get_config(self):
25-        base_config = super().get_config()
26-        config = {"fn": serialization_lib.serialize_keras_object(self.fn)}
27-        config.update(serialization_lib.serialize_keras_object(self._fn_kwargs))
28-        return {**base_config, **config}
29-
30-    @classmethod
31-    def from_config(cls, config):
32-        if "fn" in config:
33-            config = serialization_lib.deserialize_keras_object(config)
34-        return cls(**config)
35-
36-
37-@keras_export("keras.losses.MeanSquaredError")
38-class MeanSquaredError(LossFunctionWrapper):
39-    """Computes the mean of squares of errors between labels and predictions.
40-
41-    Formula:
42-
85:def squeeze_to_same_rank(x1, x2):
86-    """Squeeze last dim if ranks differ from expected by exactly 1."""
87-    x1_rank = len(x1.shape)
88-    x2_rank = len(x2.shape)
89-    if x1_rank == x2_rank:
90-        return x1, x2
91-    if x1_rank == x2_rank + 1:
92-        if x1.shape[-1] == 1:
93-            x1 = ops.squeeze(x1, axis=-1)
94-    if x2_rank == x1_rank + 1:
95-        if x2.shape[-1] == 1:
96-            x2 = ops.squeeze(x2, axis=-1)
97-    return x1, x2
98-
99-
100-def reduce_values(values, reduction="sum_over_batch_size"):
101-    if (
102-        reduction is None
103-        or reduction == "none"
104-        or tuple(values.shape) == ()
105-        or tuple(values.shape) == (0,)
106-    ):
107-        return values
108-    loss = ops.sum(values)
109-    if reduction == "sum_over_batch_size":
110-        loss /= ops.cast(

~~~

**Assistant**

~~~
Both paths in `CompileLoss.build` look wrong. The list path hands whole lists to `get_loss`, and the dict path zips an unflattened `y_true`. I'll check the documented behaviour, then write the tests.
~~~

#### 6. bash

~~~
cd /testbed; sed -n 25,136p keras/trainers/trainer.py; grep -rn "crossentropy['\"]\|['\"]ce['\"]" keras --include=*.py | grep -v _test | grep -v "keras\.\|name=" | head -20; tail -45 keras/trainers/compile_utils_test.py | head -5; sed -n 60,140p keras/models/model_test.py; tail -15 keras/models/model_test.py; cat ~/.keras/keras.json; pip list 2>/dev/null | grep -i "jax\|torch\|tensorflow \|scikit"
~~~

**Result 6**

~~~
exit code 0, 1.8s
    @traceback_utils.filter_traceback
    @tracking.no_automatic_dependency_tracking
    def compile(
        self,
        optimizer="rmsprop",
        loss=None,
        loss_weights=None,
        metrics=None,
        weighted_metrics=None,
        run_eagerly=False,
        steps_per_execution=1,
        jit_compile="auto",
        auto_scale_loss=True,
    ):
        """Configures the model for training.

        Example:

        ```python
        model.compile(
            optimizer=keras.optimizers.Adam(learning_rate=1e-3),
            loss=keras.losses.BinaryCrossentropy(),
            metrics=[
                keras.metrics.BinaryAccuracy(),
                keras.metrics.FalseNegatives(),
            ],
        )
        ```

        Args:
            optimizer: String (name of optimizer) or optimizer instance. See
                `keras.optimizers`.
            loss: Loss function. May be a string (name of loss function), or
                a `keras.losses.Loss` instance. See `keras.losses`. A
                loss function is any callable with the signature
                `loss = fn(y_true, y_pred)`, where `y_true` are the ground truth
                values, and `y_pred` are the model's predictions.
                `y_true` should have shape `(batch_size, d0, .. dN)`
                (except in the case of sparse loss functions such as
                sparse categorical crossentropy which expects integer arrays of
                shape `(batch_size, d0, .. dN-1)`).
                `y_pred` should have shape `(batch_size, d0, .. dN)`.
                The loss function should return a float tensor.
            loss_weights: Optional list or dictionary specifying scalar
                coefficients (Python floats) to weight the loss contributions of
                different model outputs. The loss value that will be minimized
                by the model will then be the *weighted sum* of all individual
                losses, weighted by the `loss_weights` coefficients.  If a list,
                it is expected to have a 1:1 mapping to the model's outputs. If
                a dict, it is expected to map output names (strings) to scalar
                coefficients.
            metrics: List of metrics to be evaluated by the model during
                training and testing. Each of this can be a string (name of a
                built-in function), function or a `keras.metrics.Metric`
                instance. See `keras.metrics`. Typically you will use
                `metrics=['accuracy']`. A function is any callable with the
                signature `result = fn(y_true, _pred)`. To specify different
                metrics for different outputs of a multi-output model, you could
                also pass a dictionary, such as
                `metrics={'a':'accuracy', 'b':['accuracy', 'mse']}`.
                You can also pass a list to specify a metric or a list of
                metrics for each output, such as
                `metrics=[['accuracy'], ['accuracy', 'mse']]`
                or `metrics=['accuracy', ['accuracy', 'mse']]`. When you pass
                the strings 'accuracy' or 'acc', we convert this to one of
                `keras.metrics.BinaryAccuracy`,
                `keras.metrics.CategoricalAccuracy`,
                `keras.metrics.SparseCategoricalAccuracy` based on the
                shapes of the targets and of the model output. A similar
                conversion is done for the strings `"crossentropy"`
                and `"ce"` as well.
                The metrics passed here are evaluated without sample weighting;
                if you would like sample weighting to apply, you can specify
                your metrics via the `weighted_metrics` argument instead.
            weighted_metrics: List of metrics to be evaluated and weighted by
                `sample_weight` or `class_weight` during training and testing.
            run_eagerly: Bool. If `True`, this model's forward pass
                 will never be compiled. It is recommended to leave this
                 as `False` when training (for best performance),
                 and to set it to `True` when debugging.
            steps_per_execution: Int. The number of batches to run
                during each a single compiled function call. Running multiple
                batches inside a single compiled function call can
                greatly improve performance on TPUs or small models with a large
                Python overhead. At most, one full epoch will be run each
                execution. If a number larger than the size of the epoch is
                passed, the execution will be truncated to the size of the
                epoch. Note that if `steps_per_execution` is set to `N`,
                `Callback.on_batch_begin` and `Callback.on_batch_end` methods
                will only be called every `N` batches (i.e. before/after
                each compiled function execution).
                Not supported with the PyTorch backend.
            jit_compile: Bool or `"auto"`. Whether to use XLA compilation when
                compiling a model. For `jax` and `tensorflow` backends,
                `jit_compile="auto"` enables XLA compilation if the model
                supports it, and disabled otherwise.
                For `torch` backend, `"auto"` will default to eager
                execution and `jit_compile=True` will run with `torch.compile`
                with the `"inductor"` backend.
            auto_scale_loss: Bool. If `True` and the model dtype policy is
                `"mixed_float16"`, the passed optimizer will be automatically
                wrapped in a `LossScaleOptimizer`, which will dynamically
                scale the loss to prevent underflow.
        """
        self.optimizer = optimizers.get(optimizer)
        if (
            auto_scale_loss
            and self.dtype_policy.name == "mixed_float16"
            and self.optimizer
            and not isinstance(self.optimizer, LossScaleOptimizer)
        ):
            self.optimizer = LossScaleOptimizer(
keras/metrics/__init__.py:166:    >>> metric = metrics.get("categorical_crossentropy")
keras/metrics/accuracy_metrics.py:51:                  loss='binary_crossentropy',
keras/metrics/accuracy_metrics.py:113:                  loss='binary_crossentropy',
keras/metrics/accuracy_metrics.py:214:                  loss='categorical_crossentropy',
keras/metrics/accuracy_metrics.py:301:                  loss='sparse_categorical_crossentropy',
keras/metrics/accuracy_metrics.py:374:                  loss='categorical_crossentropy',
keras/metrics/accuracy_metrics.py:450:                  loss='sparse_categorical_crossentropy',
keras/utils/torch_utils.py:70:        loss="sparse_categorical_crossentropy",
keras/trainers/trainer.py:94:                conversion is done for the strings `"crossentropy"`
keras/trainers/trainer.py:95:                and `"ce"` as well.
keras/trainers/compile_utils.py:99:    if str(identifier).lower() not in ["crossentropy", "ce"]:
keras/layers/rnn/bidirectional.py:69:    model.compile(loss='categorical_crossentropy', optimizer='rmsprop')
keras/layers/rnn/bidirectional.py:80:    model.compile(loss='categorical_crossentropy', optimizer='rmsprop')
keras/losses/__init__.py:137:    >>> loss = losses.get("categorical_crossentropy")
keras/losses/losses.py:1557:            "Consider using 'binary_crossentropy' if you only have 2 classes.",
keras/losses/losses.py:1635:            "Consider using 'binary_crossentropy' if you only have 2 classes.",
keras/optimizers/schedules/learning_rate_schedule.py:115:                  loss='sparse_categorical_crossentropy',
keras/optimizers/schedules/learning_rate_schedule.py:360:                  loss='sparse_categorical_crossentropy',
keras/optimizers/schedules/learning_rate_schedule.py:502:                  loss='sparse_categorical_crossentropy',
keras/legacy/saving/saving_utils.py:221:    if metric_config in ["accuracy", "acc", "crossentropy", "ce"]:
            compile_loss = CompileLoss(
                loss={"a": "mse", "b": "mse"},
            )
        # Test symbolic build
        y_true = {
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
        elif loss_type == "dict_lsit":
        y2 = np.random.randint(0, 2, (8, 1))
        model.compile(
            optimizer="sgd",
            loss=[
                "mean_squared_error",
                ["mean_squared_error", "binary_crossentropy"],
            ],
        )
        # Fit the model to make sure compile_metrics are built
        with self.assertRaisesRegex(
            ValueError,
            "when providing the `loss` argument as a list, "
            "it should have as many entries as the model has outputs",
        ):
            model.fit(x, (y1, y2), batch_size=2, epochs=1, verbose=0)
{
    "floatx": "float32",
    "epsilon": 1e-07,
    "backend": "tensorflow",
    "image_data_format": "channels_last"
}jax                     0.4.30
jaxlib                  0.4.30
tensorflow              2.20.0

~~~

**Solver note**

~~~
The docs say `compile` should also resolve `"crossentropy"`/`"ce"` as metrics by shape, which `get_metric` doesn't do yet. I'll handle that alongside the loss, starting with tests.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils_test.py",
 "old": "    def test_custom_metric_function(self):",
 "new": "    @parameterized.product(\n        name=[\"crossentropy\", \"ce\"],\n        target=[\"binary\", \"sparse\", \"sparse_2d\", \"categorical\"],\n    )\n    def test_crossentropy_conversion(self, name, target):\n        y_true, y_pred, expected = _crossentropy_data(target)\n        compile_metrics = CompileMetrics(metrics=[name], weighted_metrics=[])\n        compile_metrics.build(y_true, y_pred)\n        compile_metrics.update_state(y_true, y_pred, sample_weight=None)\n        result = compile_metrics.result()\n        self.assertEqual(list(result.keys()), [name])\n        self.assertAllClose(result[name], expected, atol=1e-5)\n\n    def test_custom_metric_function(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/keras/trainers/compile_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils_test.py",
 "old": "class TestCompileMetrics(testing.TestCase):",
 "new": "def _crossentropy_data(target):\n    \"\"\"Returns `(y_true, y_pred, expected_crossentropy)`.\"\"\"\n    if target == \"binary\":\n        y_true = np.array([[1.0], [0.0]], dtype=\"float32\")\n        y_pred = np.array([[0.8], [0.4]], dtype=\"float32\")\n        return y_true, y_pred, -np.mean(np.log([0.8, 0.6]))\n    y_pred = np.array([[0.1, 0.7, 0.2], [0.5, 0.2, 0.3]], dtype=\"float32\")\n    y_true = {\n        \"sparse\": np.array([1, 2], dtype=\"int32\"),\n        \"sparse_2d\": np.array([[1], [2]], dtype=\"int32\"),\n        \"categorical\": np.array([[0, 1, 0], [0, 0, 1]], dtype=\"float32\"),\n    }[target]\n    return y_true, y_pred, -np.mean(np.log([0.7, 0.3]))\n\n\nclass TestCompileMetrics(testing.TestCase, parameterized.TestCase):"
}
~~~

**Result 8**

~~~
Edited /testbed/keras/trainers/compile_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils_test.py",
 "old": "    def test_list_loss_dict_data(self):",
 "new": "    @parameterized.product(\n        loss=[\"crossentropy\", \"ce\", [\"crossentropy\"]],\n        target=[\"binary\", \"sparse\", \"sparse_2d\", \"categorical\"],\n        symbolic=[True, False],\n    )\n    def test_single_output_crossentropy(self, loss, target, symbolic):\n        y_true, y_pred, expected = _crossentropy_data(target)\n        compile_loss = CompileLoss(loss=loss)\n        if symbolic:\n            compile_loss.build(\n                backend.KerasTensor(y_true.shape),\n                backend.KerasTensor(y_pred.shape),\n            )\n        value = compile_loss(y_true, y_pred)\n        self.assertAllClose(value, expected, atol=1e-5)\n\n    @parameterized.parameters(True, False)\n    def test_list_output_crossentropy(self, broadcast):\n        # Each output must be resolved from its own shapes.\n        targets = [\"binary\", \"sparse\", \"categorical\"]\n        y_true, y_pred, expected = zip(*map(_crossentropy_data, targets))\n        loss = \"crossentropy\" if broadcast else [\"crossentropy\", \"ce\", \"ce\"]\n        compile_loss = CompileLoss(loss=loss)\n        value = compile_loss(list(y_true), list(y_pred))\n        self.assertAllClose(value, sum(expected), atol=1e-5)\n\n    @parameterized.product(\n        broadcast=[True, False], output_names=[None, [\"b\", \"a\"]]\n    )\n    def test_dict_output_crossentropy(self, broadcast, output_names):\n        y_true_a, y_pred_a, expected_a = _crossentropy_data(\"binary\")\n        y_true_b, y_pred_b, expected_b = _crossentropy_data(\"sparse\")\n        loss = \"crossentropy\" if broadcast else {\"a\": \"crossentropy\", \"b\": \"ce\"}\n        compile_loss = CompileLoss(loss=loss, output_names=output_names)\n        value = compile_loss(\n            {\"a\": y_true_a, \"b\": y_true_b}, {\"a\": y_pred_a, \"b\": y_pred_b}\n        )\n        self.assertAllClose(value, expected_a + expected_b, atol=1e-5)\n\n    def test_list_loss_with_none(self):\n        # `None` means no loss for that output; the others keep their position.\n        y_true_a, y_pred_a, _ = _crossentropy_data(\"binary\")\n        y_true_b, y_pred_b, expected = _crossentropy_data(\"sparse\")\n        compile_loss = CompileLoss(\n            loss=[None, \"crossentropy\"], loss_weights=[5.0, 2.0]\n        )\n        value = compile_loss([y_true_a, y_true_b], [y_pred_a, y_pred_b])\n        self.assertAllClose(value, 2.0 * expected, atol=1e-5)\n\n    def test_list_loss_dict_data(self):"
}
~~~

**Result 9**

~~~
Edited /testbed/keras/trainers/compile_utils_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/keras/models/model_test.py",
 "old": "    def test_functional_list_outputs_list_losses(self):",
 "new": "    @parameterized.product(\n        loss=[\"crossentropy\", \"ce\"],\n        target=[\"binary\", \"sparse\", \"categorical\"],\n    )\n    def test_functional_single_output_crossentropy(self, loss, target):\n        x = np.random.rand(8, 20).astype(\"float32\")\n        if target == \"binary\":\n            units, activation = 1, \"sigmoid\"\n            y = np.random.randint(0, 2, (8, 1))\n        else:\n            units, activation = 2, \"softmax\"\n            y = np.random.randint(0, 2, (8,))\n            if target == \"categorical\":\n                y = np.eye(2)[y]\n        inputs = Input(shape=(20,))\n        outputs = layers.Dense(units, activation=activation)(inputs)\n        model = Model(inputs, outputs)\n        explicit = {\n            \"binary\": \"binary_crossentropy\",\n            \"sparse\": \"sparse_categorical_crossentropy\",\n            \"categorical\": \"categorical_crossentropy\",\n        }[target]\n        model.compile(loss=explicit, optimizer=\"adam\")\n        expected = model.evaluate(x, y, verbose=0)\n\n        model.compile(loss=loss, optimizer=\"adam\", metrics=[\"accuracy\"])\n        self.assertAllClose(model.evaluate(x, y, verbose=0)[0], expected)\n        hist = model.fit(x, y, epochs=1, verbose=0)\n        self.assertEqual(sorted(hist.history.keys()), [\"accuracy\", \"loss\"])\n\n    def test_functional_list_outputs_list_losses(self):"
}
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/trainers/compile_utils_test.py keras/models/model_test.py 2>&1 | grep -v Warning | tail -70 | cut -c1-200",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
Edited /testbed/keras/models/model_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
exit code 0, 29.7s
keras/trainers/compile_utils.py:617: in call
    self.build(y_true, y_pred)
keras/trainers/compile_utils.py:511: in build
    flat_losses = [
keras/trainers/compile_utils.py:512: in <listcomp>
    get_loss(fn, y_true, y_pred) for fn in loss if fn is not None
keras/trainers/compile_utils.py:102: in get_loss
    is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

y_true = <tf.Tensor 'IteratorGetNext:1' shape=(None, 2) dtype=float32>
y_pred = [<tf.Tensor 'functional_1_1/dense_1/Softmax:0' shape=(None, 2) dtype=float32>]

    def is_binary_or_sparse_categorical(y_true, y_pred):
        y_t_rank = len(y_true.shape)
>       y_p_rank = len(y_pred.shape)
E       AttributeError: 'list' object has no attribute 'shape'

keras/trainers/compile_utils.py:47: AttributeError
----------------------------- Captured stderr call -----------------------------
WARNING:tensorflow:6 out of the last 6 calls to <function TensorFlowTrainer.make_test_function.<locals>.one_step_on_iterator at 0x7fff783ce3a0> triggered tf.function retracing. Tracing is expensive an
------------------------------ Captured log call -------------------------------
WARNING  tensorflow:polymorphic_function.py:157 6 out of the last 6 calls to <function TensorFlowTrainer.make_test_function.<locals>.one_step_on_iterator at 0x7fff783ce3a0> triggered tf.function retra
=========================== short test summary info ============================
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion0
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion1
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion2
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion3
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion4
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion5
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion6
FAILED keras/trainers/compile_utils_test.py::TestCompileMetrics::test_crossentropy_conversion7
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_dict_output_crossentropy0
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_dict_output_crossentropy1
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_dict_output_crossentropy2
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_dict_output_crossentropy3
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_list_loss_with_none
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_list_output_crossentropy0
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_list_output_crossentropy1
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy0
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy1
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy10
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy11
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy12
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy13
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy14
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy15
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy16
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy17
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy18
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy19
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy2
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy20
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy21
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy22
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy23
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy3
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy4
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy5
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy6
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy7
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy8
FAILED keras/trainers/compile_utils_test.py::TestCompileLoss::test_single_output_crossentropy9
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy0
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy1
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy2
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy3
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy4
FAILED keras/models/model_test.py::ModelTest::test_functional_single_output_crossentropy5
======================== 45 failed, 40 passed in 19.89s ========================

~~~

**Assistant**

~~~
These all fail for the expected reasons. Next is the fix: each loss gets paired with its own output's target and prediction.
~~~

#### 12. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils.py",
 "old": "            flat_losses = [\n                get_loss(fn, y_true, y_pred) for fn in loss if fn is not None\n            ]",
 "new": "            # Resolve each loss from its own output. `None` entries are kept so\n            # that losses stay aligned with the outputs and the loss weights.\n            flat_losses = [\n                get_loss(fn, yt, yp) for fn, yt, yp in zip(loss, y_true, y_pred)\n            ]"
}
~~~

**Result 12**

~~~
Edited /testbed/keras/trainers/compile_utils.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils.py",
 "old": "        y_pred = self._flatten_y(y_pred)\n        loss = self._user_loss",
 "new": "        y_pred = self._flatten_y(y_pred)\n        y_true = self._flatten_y(y_true)\n        loss = self._user_loss"
}
~~~

**Result 13**

~~~
Edited /testbed/keras/trainers/compile_utils.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/keras/trainers/compile_utils.py",
 "old": "    if str(identifier).lower() not in [\"accuracy\", \"acc\"]:\n        metric_obj = metrics_module.get(identifier)\n    else:\n        is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(\n            y_true, y_pred\n        )\n        if is_binary:\n            metric_obj = metrics_module.BinaryAccuracy(name=str(identifier))\n        elif is_sparse_categorical:\n            metric_obj = metrics_module.SparseCategoricalAccuracy(\n                name=str(identifier)\n            )\n        else:\n            metric_obj = metrics_module.CategoricalAccuracy(\n                name=str(identifier)\n            )\n",
 "new": "    if str(identifier).lower() in [\"accuracy\", \"acc\"]:\n        binary_cls = metrics_module.BinaryAccuracy\n        sparse_categorical_cls = metrics_module.SparseCategoricalAccuracy\n        categorical_cls = metrics_module.CategoricalAccuracy\n    elif str(identifier).lower() in [\"crossentropy\", \"ce\"]:\n        binary_cls = metrics_module.BinaryCrossentropy\n        sparse_categorical_cls = metrics_module.SparseCategoricalCrossentropy\n        categorical_cls = metrics_module.CategoricalCrossentropy\n    else:\n        binary_cls = None\n\n    if binary_cls is None:\n        metric_obj = metrics_module.get(identifier)\n    else:\n        is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(\n            y_true, y_pred\n        )\n        if is_binary:\n            metric_obj = binary_cls(name=str(identifier))\n        elif is_sparse_categorical:\n            metric_obj = sparse_categorical_cls(name=str(identifier))\n        else:\n            metric_obj = categorical_cls(name=str(identifier))\n"
}
~~~

**Result 14**

~~~
Edited /testbed/keras/trainers/compile_utils.py (1 replacement(s)).
~~~

#### 15. create

~~~
{
 "path": "/tmp/issue_repro/repro.py",
 "content": "import numpy as np\n\nfrom keras import Model\nfrom keras import layers\nfrom keras import ops\n\nx_train = ops.convert_to_tensor(np.random.rand(1000, 20).astype(\"float32\"))\ny_train = ops.convert_to_tensor(np.random.randint(0, 2, 1000).astype(\"int32\"))\n\ninputs = layers.Input(shape=(20,))\noutputs = layers.Dense(2, activation=\"softmax\")(inputs)\nmodel = Model(inputs=inputs, outputs=outputs)\nmodel.compile(loss=\"crossentropy\", optimizer=\"adam\", metrics=[\"accuracy\", \"ce\"])\nprint(model.fit(x_train, y_train, epochs=2, verbose=0).history)\n"
}
~~~

**Result 15**

~~~
Created /tmp/issue_repro/repro.py.
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b PYTHONPATH=/testbed python /tmp/issue_repro/repro.py 2>&1 | tail -2; done\npython -m pytest -q keras/trainers keras/models keras/losses keras/metrics keras/callbacks keras/saving keras/legacy 2>&1 | tail -15 | cut -c1-200\nKERAS_BACKEND=jax python -m pytest -q keras/trainers keras/models 2>&1 | tail -8 | cut -c1-200\nKERAS_BACKEND=numpy python -m pytest -q keras/trainers keras/models 2>&1 | tail -8 | cut -c1-200\nblack --check --line-length 80 keras/trainers/compile_utils*.py keras/models/model_test.py; git status --short",
 "timeout_s": 2400
}
~~~

**Result 16**

~~~
exit code 0, 34.2s
2026-12-23 11:18:25.360449: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
{'accuracy': [0.4880000054836273, 0.4880000054836273], 'ce': [1.0502352714538574, 0.8673784136772156], 'loss': [1.0511308908462524, 0.8682873249053955]}
{'accuracy': [0.5210000276565552, 0.5249999761581421], 'ce': [0.7055360674858093, 0.7044365406036377], 'loss': [0.7043560147285461, 0.7027603983879089]}

==================================== ERRORS ====================================
___ ERROR collecting keras/trainers/data_adapters/array_data_adapter_test.py ___
ImportError while importing test module '/testbed/keras/trainers/data_adapters/array_data_adapter_test.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
keras/trainers/data_adapters/array_data_adapter_test.py:2: in <module>
    import pandas
E   ModuleNotFoundError: No module named 'pandas'
=========================== short test summary info ============================
ERROR keras/trainers/data_adapters/array_data_adapter_test.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.15s ===============================
    return _bootstrap._gcd_import(name[level:], package, level)
keras/trainers/data_adapters/array_data_adapter_test.py:2: in <module>
    import pandas
E   ModuleNotFoundError: No module named 'pandas'
=========================== short test summary info ============================
ERROR keras/trainers/data_adapters/array_data_adapter_test.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 3.57s ===============================
    return _bootstrap._gcd_import(name[level:], package, level)
keras/trainers/data_adapters/array_data_adapter_test.py:2: in <module>
    import pandas
E   ModuleNotFoundError: No module named 'pandas'
=========================== short test summary info ============================
ERROR keras/trainers/data_adapters/array_data_adapter_test.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 3.16s ===============================
/usr/bin/bash: line 5: black: command not found
 M keras/models/model_test.py
 M keras/trainers/compile_utils.py
 M keras/trainers/compile_utils_test.py

~~~

**Assistant**

~~~
The issue's case now trains on TensorFlow and JAX. One test module needs pandas, which isn't installed here, so I'll skip it and run the rest.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; I=\"--ignore=keras/trainers/data_adapters/array_data_adapter_test.py\"\npython -m pytest -q $I keras/trainers keras/models keras/losses keras/metrics keras/callbacks keras/saving keras/legacy 2>&1 | tail -15 | cut -c1-200\nKERAS_BACKEND=jax python -m pytest -q $I keras/trainers keras/models 2>&1 | tail -8 | cut -c1-200\nKERAS_BACKEND=numpy python -m pytest -q $I keras/trainers keras/models 2>&1 | tail -8 | cut -c1-200\nawk 'length>80' keras/trainers/compile_utils*.py keras/models/model_test.py; git diff keras/trainers/compile_utils.py",
 "timeout_s": 2400
}
~~~

**Result 17**

~~~
exit code 0, 121.5s
                f"`np.{attr}` was removed in the NumPy 2.0 release. "
                f"{__expired_attributes__[attr]}"
            )
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.

/usr/local/lib/python3.9/site-packages/numpy/__init__.py:397: AttributeError
=========================== short test summary info ============================
FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
============= 7 failed, 784 passed, 8 skipped in 70.32s (0:01:10) ==============
keras/models/sequential_test.py::SequentialTest::test_functional_properties PASSED [ 97%]
keras/models/sequential_test.py::SequentialTest::test_legacy_flow_with_input_shape PASSED [ 98%]
keras/models/sequential_test.py::SequentialTest::test_list_inputs PASSED [ 98%]
keras/models/sequential_test.py::SequentialTest::test_serialization PASSED [ 99%]
keras/models/sequential_test.py::SequentialTest::test_shape_inference_failure PASSED [ 99%]
keras/models/variable_mapping_test.py::VariableMappingTest::test_basics PASSED [100%]

======================= 201 passed, 20 skipped in 28.16s =======================
keras/models/sequential_test.py::SequentialTest::test_functional_properties SKIPPED [ 97%]
keras/models/sequential_test.py::SequentialTest::test_legacy_flow_with_input_shape SKIPPED [ 98%]
keras/models/sequential_test.py::SequentialTest::test_list_inputs SKIPPED [ 98%]
keras/models/sequential_test.py::SequentialTest::test_serialization SKIPPED [ 99%]
keras/models/sequential_test.py::SequentialTest::test_shape_inference_failure SKIPPED [ 99%]
keras/models/variable_mapping_test.py::VariableMappingTest::test_basics PASSED [100%]

====================== 100 passed, 121 skipped in 11.38s =======================
diff --git a/keras/trainers/compile_utils.py b/keras/trainers/compile_utils.py
index 8f830f4c9..15ae08e15 100644
--- a/keras/trainers/compile_utils.py
+++ b/keras/trainers/compile_utils.py
@@ -61,22 +61,29 @@ def get_metric(identifier, y_true, y_pred):

     # Convenience feature for selecting b/t binary, categorical,
     # and sparse categorical.
-    if str(identifier).lower() not in ["accuracy", "acc"]:
+    if str(identifier).lower() in ["accuracy", "acc"]:
+        binary_cls = metrics_module.BinaryAccuracy
+        sparse_categorical_cls = metrics_module.SparseCategoricalAccuracy
+        categorical_cls = metrics_module.CategoricalAccuracy
+    elif str(identifier).lower() in ["crossentropy", "ce"]:
+        binary_cls = metrics_module.BinaryCrossentropy
+        sparse_categorical_cls = metrics_module.SparseCategoricalCrossentropy
+        categorical_cls = metrics_module.CategoricalCrossentropy
+    else:
+        binary_cls = None
+
+    if binary_cls is None:
         metric_obj = metrics_module.get(identifier)
     else:
         is_binary, is_sparse_categorical = is_binary_or_sparse_categorical(
             y_true, y_pred
         )
         if is_binary:
-            metric_obj = metrics_module.BinaryAccuracy(name=str(identifier))
+            metric_obj = binary_cls(name=str(identifier))
         elif is_sparse_categorical:
-            metric_obj = metrics_module.SparseCategoricalAccuracy(
-                name=str(identifier)
-            )
+            metric_obj = sparse_categorical_cls(name=str(identifier))
         else:
-            metric_obj = metrics_module.CategoricalAccuracy(
-                name=str(identifier)
-            )
+            metric_obj = categorical_cls(name=str(identifier))

     if isinstance(identifier, str):
         metric_name = identifier
@@ -444,6 +451,7 @@ class CompileLoss(losses_module.Loss):
             num_outputs = len(output_names)

         y_pred = self._flatten_y(y_pred)
+        y_true = self._flatten_y(y_true)
         loss = self._user_loss
         loss_weights = self._user_loss_weights
         flat_losses = []
@@ -508,8 +516,10 @@ class CompileLoss(losses_module.Loss):
                     "corresponding to that output). "
                     f"Received: loss={loss}"
                 )
+            # Resolve each loss from its own output. `None` entries are kept so
+            # that losses stay aligned with the outputs and the loss weights.
             flat_losses = [
-                get_loss(fn, y_true, y_pred) for fn in loss if fn is not None
+                get_loss(fn, yt, yp) for fn, yt, yp in zip(loss, y_true, y_pred)
             ]
             if loss_weights:
                 if not isinstance(loss_weights, (list, tuple)):

~~~

**Assistant**

~~~
The 7 callback failures look like an environment problem, since NumPy 2 removed `np.Inf`. I'll check that before I call them unrelated.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q keras/callbacks/model_checkpoint_test.py keras/callbacks/reduce_lr_on_plateau_test.py 2>&1 | grep -E \"^E  +[A-Za-z]+(Error|Exception)|failed\"; grep -rn \"np\\.Inf\" keras/callbacks; git diff --stat -- keras/callbacks",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 4.5s
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
2026-12-23 11:21:07.333931: E external/local_xla/xla/stream_executor/cuda/cuda_platform.cc:51] failed call to cuInit: INTERNAL: CUDA error: Failed call to cuInit: UNKNOWN ERROR (303)
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
============================== 7 failed in 0.46s ===============================
keras/callbacks/model_checkpoint.py:159:                self.best = np.Inf
keras/callbacks/model_checkpoint.py:163:                self.best = -np.Inf
keras/callbacks/model_checkpoint.py:168:                    self.best = -np.Inf
keras/callbacks/model_checkpoint.py:172:                    self.best = np.Inf
keras/callbacks/reduce_lr_on_plateau.py:95:            self.best = np.Inf
keras/callbacks/reduce_lr_on_plateau.py:98:            self.best = -np.Inf

~~~

**Assistant**

~~~
`loss="crossentropy"` (and its short form `"ce"`) now works in `compile`. It was a bug in Keras, not a mistake in the issue's code. A trimmed version of the issue's example (random data, one layer) now trains on both TensorFlow and JAX.

**Cause:** `"crossentropy"` picks the binary, sparse or categorical version by comparing the shapes of the targets and the predictions. `CompileLoss.build` was passing it the whole list of model outputs instead of a single output, hence `'list' object has no attribute 'shape'`.

**Changes, all in `keras/trainers/compile_utils.py`:**
- **One loss per output:** each loss is now chosen from its own output's target and prediction. This covers single, list and dict outputs, so one `"crossentropy"` can apply to a binary output and a sparse one in the same model.
- **`None` in a list of losses:** `loss=[None, "crossentropy"]` used to drop the `None`, which applied the loss to the wrong output. Each loss now stays with its own output and weight.
- **`"crossentropy"` / `"ce"` as metrics:** the `compile` docs already promised these would work like `"accuracy"`, but they weren't implemented. This goes slightly beyond the issue, but it is the same shorthand.

**Tests:** I added cases for all of this in `compile_utils_test.py` and `model_test.py`. They failed before the fix and pass now.
- **TensorFlow:** the trainer, model, loss, metric, callback, saving and legacy tests pass, except for 7 callback tests. Those fail because the callbacks use `np.Inf`, which the installed NumPy 2 removed; I didn't touch that code.
- **JAX and NumPy:** the trainer and model tests pass, though many are skipped on NumPy because it can't train.
- **Not run:** `array_data_adapter_test.py` needs pandas, which isn't installed here, and I didn't test the PyTorch backend.
~~~

Session completed.
