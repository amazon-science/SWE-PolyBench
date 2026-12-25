# keras-team__keras-19484

Local evaluation result: resolved.

Submitted patch SHA-256: `51097ebd79315dd44cf837ee8316a557f664250d98f6ff308af174df722a65d9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; cat keras/src/optimizers/base_optimizer.py; grep -rn "learning_rate" keras/src --include=*.py -l; ls keras/src/optimizers
~~~

**Result 1**

~~~
exit code 2, 0.3s
6a9bc4c05 Add full `bincount` and `digitize` sparse support. (#19481)
29130d3a1 Update version number
a6b3f432d Merge branch 'master' of github.com:keras-team/keras
cat: keras/src/optimizers/base_optimizer.py: No such file or directory
/usr/bin/grep: keras/src: No such file or directory
ls: cannot access 'keras/src/optimizers': No such file or directory

~~~

#### 2. bash

~~~
cd /testbed && cat keras/src/optimizers/optimizer_test.py; cat keras/src/optimizers/loss_scale_optimizer.py; grep -rn "_get_current_learning_rate\|\._learning_rate" keras --include=*.py; ls ~/.keras; cat ~/.keras/keras.json; python -c 'import keras;print(keras.__file__)'
~~~

**Result 2**

~~~
exit code 0, 7.9s
cat: keras/src/optimizers/optimizer_test.py: No such file or directory
cat: keras/src/optimizers/loss_scale_optimizer.py: No such file or directory
keras/optimizers/base_optimizer.py:120:            self._learning_rate = learning_rate
keras/optimizers/base_optimizer.py:122:            self._learning_rate = learning_rate
keras/optimizers/base_optimizer.py:141:            self._learning_rate = learning_rate
keras/optimizers/base_optimizer.py:500:        return self._get_current_learning_rate()
keras/optimizers/base_optimizer.py:507:            self._learning_rate = learning_rate
keras/optimizers/base_optimizer.py:509:            self._learning_rate = learning_rate
keras/optimizers/base_optimizer.py:512:                self._learning_rate, learning_rate_schedule.LearningRateSchedule
keras/optimizers/base_optimizer.py:521:            self._learning_rate.assign(learning_rate)
keras/optimizers/base_optimizer.py:564:    def _get_current_learning_rate(self):
keras/optimizers/base_optimizer.py:566:            self._learning_rate, learning_rate_schedule.LearningRateSchedule
keras/optimizers/base_optimizer.py:568:            return self._learning_rate(self.iterations)
keras/optimizers/base_optimizer.py:569:        elif callable(self._learning_rate):
keras/optimizers/base_optimizer.py:570:            return self._learning_rate(self.iterations)
keras/optimizers/base_optimizer.py:571:        return self._learning_rate
keras/optimizers/base_optimizer.py:758:            self._learning_rate, learning_rate_schedule.LearningRateSchedule
keras/optimizers/base_optimizer.py:761:                self._learning_rate
keras/optimizers/base_optimizer.py:763:        elif isinstance(self._learning_rate, backend.Variable):
keras/optimizers/base_optimizer.py:764:            learning_rate = float(self._learning_rate.numpy())
keras/optimizers/base_optimizer.py:765:        elif ops.is_tensor(self._learning_rate):
keras/optimizers/base_optimizer.py:766:            learning_rate = float(self._learning_rate)
keras/optimizers/base_optimizer.py:767:        elif callable(self._learning_rate):
keras/optimizers/base_optimizer.py:769:                self._learning_rate
keras/optimizers/adafactor.py:141:        if not callable(self._learning_rate) and self.relative_step:
keras/backend/torch/optimizers/torch_optimizer.py:44:            1 - self.weight_decay * self._get_current_learning_rate(),
ls: cannot access '/root/.keras': No such file or directory
cat: /root/.keras/keras.json: No such file or directory
2026-12-23 11:25:58.958915: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:26:00.218575: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py

~~~

#### 3. bash

~~~
cd /testbed && cat keras/optimizers/base_optimizer.py; ls keras/optimizers
~~~

**Result 3**

~~~
exit code 0, 0.2s
import re
import warnings

import numpy as np

from keras import backend
from keras import initializers
from keras import ops
from keras.optimizers.schedules import learning_rate_schedule
from keras.saving import serialization_lib
from keras.utils import tracking
from keras.utils.naming import auto_name


class BaseOptimizer:
    def __init__(
        self,
        learning_rate,
        weight_decay=None,
        clipnorm=None,
        clipvalue=None,
        global_clipnorm=None,
        use_ema=False,
        ema_momentum=0.99,
        ema_overwrite_frequency=None,
        loss_scale_factor=None,
        gradient_accumulation_steps=None,
        name=None,
        **kwargs,
    ):
        self._lock = False

        if kwargs.pop("decay", None) is not None:
            warnings.warn(
                "Argument `decay` is no longer supported and will be ignored."
            )
        if kwargs:
            raise ValueError(f"Argument(s) not recognized: {kwargs}")

        if name is None:
            name = auto_name(self.__class__.__name__)
        self.name = name
        self.weight_decay = weight_decay
        self.clipnorm = clipnorm
        self.global_clipnorm = global_clipnorm
        self.clipvalue = clipvalue
        self.use_ema = use_ema
        self.loss_scale_factor = loss_scale_factor
        self.gradient_accumulation_steps = gradient_accumulation_steps

        if gradient_accumulation_steps:
            if not gradient_accumulation_steps >= 2:
                raise ValueError(
                    "`gradient_accumulation_steps` must be an integer >= 2. "
                    "Received: gradient_accumulation_steps="
                    f"{gradient_accumulation_steps}"
                )

        if use_ema:
            # Verify the arguments related to EMA.
            if ema_momentum > 1 or ema_momentum < 0:
                raise ValueError(
                    "`ema_momentum` must be in the range [0, 1]. "
                    f"Received: ema_momentum={ema_momentum}"
                )
            if ema_overwrite_frequency and (
                not isinstance(ema_overwrite_frequency, int)
                or ema_overwrite_frequency < 1
            ):
                raise ValueError(
                    "`ema_overwrite_frequency` must be an integer >= 1 or "
                    "None. Received: ema_overwrite_frequency="
                    f"{ema_overwrite_frequency}"
                )
        self.ema_momentum = ema_momentum
        self.ema_overwrite_frequency = ema_overwrite_frequency

        clip_args_sum = sum(
            a is not None for a in [clipnorm, clipvalue, global_clipnorm]
        )
        if clip_args_sum > 1:
            raise ValueError(
                "Only one of `clipnorm`, `clipvalue` and `global_clipnorm` can "
                f"be set. Received: clipnorm={clipnorm}, "
                f"clipvalue={clipvalue}, global_clipnorm={global_clipnorm}"
            )
        self.built = False

        # Set up variable tracking.
        self._variables = []
        self._trainable_variables = []
        self._tracker = tracking.Tracker(
            {
                "variables": (
                    lambda x: isinstance(x, backend.Variable),
                    self._variables,
                ),
            }
        )
        self._trainable_variables_indices = {}

        # Create iteration variable
        # Note: dtype="int" will resolve to int32 in JAX
        # (since int64 is disallowed in JAX) and to int64 in TF.
        with backend.name_scope(self.name, caller=self):
            iterations = backend.Variable(
                0,
                name="iteration",
                dtype="int",
                trainable=False,
                aggregation="only_first_replica",
            )
        self._track_variable(iterations)
        self.iterations = iterations

        # Create learning rate (schedule or variable)
        if isinstance(
            learning_rate, learning_rate_schedule.LearningRateSchedule
        ):
            self._learning_rate = learning_rate
        elif callable(learning_rate):
            self._learning_rate = learning_rate
        else:
            if not isinstance(learning_rate, float):
                raise ValueError(
                    "Argument `learning_rate` should be float, or an instance "
                    "of LearningRateSchedule, or a callable "
                    "(that takes in the current iteration value "
                    "and returns the corresponding learning rate value). "
                    f"Received instead: learning_rate={learning_rate}"
                )
            with backend.name_scope(self.name, caller=self):
                learning_rate = backend.Variable(
                    learning_rate,
                    name="learning_rate",
                    dtype=backend.floatx(),
                    trainable=False,
                    aggregation="only_first_replica",
                )
            self._track_variable(learning_rate)
            self._learning_rate = learning_rate

    def _track_variable(self, variable):
        self._tracker.add_to_store("variables", variable)

    @tracking.no_automatic_dependency_tracking
    def build(self, variables):
        if self.use_ema:
            self._model_variables_moving_average = []
        if self.gradient_accumulation_steps:
            self._accumulated_gradients = []
        for i, variable in enumerate(variables):
            self._trainable_variables_indices[self._var_key(variable)] = i
            if self.use_ema:
                self._model_variables_moving_average.append(
                    self.add_variable_from_reference(
                        variable,
                        name="average",
                    )
                )
            if self.gradient_accumulation_steps:
                self._accumulated_gradients.append(
                    self.add_variable_from_reference(
                        variable
...[21197 characters omitted]...
ot hasattr(self, "_lock"):
            raise RuntimeError(
                f"In optimizer '{self.__class__.__name__}', you forgot to call "
                "`super().__init__()` as the first statement "
                "in the `__init__()` method. "
                "Go add it!"
            )

    def _update_model_variables_moving_average(self, trainable_variables):
        """Update the stored moving average using the latest value."""
        if self.use_ema:
            for var, average in zip(
                trainable_variables, self._model_variables_moving_average
            ):
                not_first_step = ops.not_equal(self.iterations, 0)
                momentum = (
                    ops.cast(not_first_step, var.dtype) * self.ema_momentum
                )
                average.assign(momentum * average + (1 - momentum) * var)

    def _overwrite_model_variables_with_average_value(
        self, trainable_variables
    ):
        """Overwrite model variables with its moving average."""
        if len(trainable_variables) != len(
            self._model_variables_moving_average
        ):
            raise ValueError(
                f"The length of model variables ({len(trainable_variables)}) "
                "to override does not match the length of model variables "
                "stored in the optimizer "
                f"({len(self._model_variables_moving_average)}). Please "
                "check if the optimizer was called on your model."
            )
        for var, average_var in zip(
            trainable_variables, self._model_variables_moving_average
        ):
            var.assign(average_var)

    def finalize_variable_values(self, var_list):
        """Set the final value of model's trainable variables.

        Sometimes there are some extra steps before ending the variable updates,
        such as overriding the model variables with its average value.

        Args:
          var_list: list of model variables.
        """
        if self.use_ema:
            # If the optimizer uses EMA, then when finalizing, we replace the
            # model variable value with its moving average stored inside
            # optimizer.
            self._overwrite_model_variables_with_average_value(var_list)

    def get_config(self):
        """Returns the config of the optimizer.

        An optimizer config is a Python dictionary (serializable)
        containing the configuration of an optimizer.
        The same optimizer can be reinstantiated later
        (without any saved state) from this configuration.

        Subclass optimizer should override this method to include other
        hyperparameters.

        Returns:
            Python dictionary.
        """

        if isinstance(
            self._learning_rate, learning_rate_schedule.LearningRateSchedule
        ):
            learning_rate = learning_rate_schedule.serialize(
                self._learning_rate
            )
        elif isinstance(self._learning_rate, backend.Variable):
            learning_rate = float(self._learning_rate.numpy())
        elif ops.is_tensor(self._learning_rate):
            learning_rate = float(self._learning_rate)
        elif callable(self._learning_rate):
            learning_rate = serialization_lib.serialize_keras_object(
                self._learning_rate
            )

        config = {
            "name": self.name,
            "learning_rate": learning_rate,
            "weight_decay": self.weight_decay,
            "clipnorm": self.clipnorm,
            "global_clipnorm": self.global_clipnorm,
            "clipvalue": self.clipvalue,
            "use_ema": self.use_ema,
            "ema_momentum": self.ema_momentum,
            "ema_overwrite_frequency": self.ema_overwrite_frequency,
            "loss_scale_factor": self.loss_scale_factor,
            "gradient_accumulation_steps": self.gradient_accumulation_steps,
        }
        return config

    @classmethod
    def from_config(cls, config, custom_objects=None):
        """Creates an optimizer from its config.

        This method is the reverse of `get_config`, capable of instantiating the
        same optimizer from the config dictionary.

        Args:
            config: A Python dictionary, typically the output of get_config.
            custom_objects: A Python dictionary mapping names to additional
              user-defined Python objects needed to recreate this optimizer.

        Returns:
            An optimizer instance.
        """
        if "learning_rate" in config:
            if isinstance(config["learning_rate"], dict):
                config["learning_rate"] = (
                    serialization_lib.deserialize_keras_object(
                        config["learning_rate"], custom_objects=custom_objects
                    )
                )
        return cls(**config)

    def __setattr__(self, name, value):
        # Prevent users from attaching state to the
        # layer before `super()` is called -- since that
        # state would silently not be tracked.
        if name != "_lock":
            self._check_super_called()
        # Track Variables.
        if hasattr(self, "_tracker"):
            value = self._tracker.track(value)
        return super().__setattr__(name, value)

    def _clip_by_norm(self, values, axes=None):
        # Calculate L2-norm, clip elements by ratio of clip_norm to L2-norm
        l2sum = ops.sum(ops.square(values), axes, keepdims=True)
        pred = l2sum > 0
        # Two-tap tf.where trick to bypass NaN gradients
        l2sum_safe = ops.where(pred, l2sum, ops.ones_like(l2sum))
        l2norm = ops.where(pred, ops.sqrt(l2sum_safe), l2sum)
        intermediate = ops.multiply(values, self.clipnorm)
        values_clip = ops.convert_to_tensor(intermediate) / ops.maximum(
            l2norm, self.clipnorm
        )
        return values_clip


base_optimizer_keyword_args = """name: String. The name to use
            for momentum accumulator weights created by
            the optimizer.
        weight_decay: Float. If set, weight decay is applied.
        clipnorm: Float. If set, the gradient of each weight is individually
            clipped so that its norm is no higher than this value.
        clipvalue: Float. If set, the gradient of each weight is clipped to be
            no higher than this value.
        global_clipnorm: Float. If set, the gradient of all weights is clipped
            so that their global norm is no higher than this value.
        use_ema: Boolean, defaults to `False`.
            If `True`, exponential moving average
            (EMA) is applied. EMA consists of computing an exponential moving
            average of the weights of the model (as the weight values change
            after each training batch), and periodically overwriting the
            weights with their moving average.
        ema_momentum: Float, defaults to 0.99. Only used if `use_ema=True`.
            This is the momentum to use when computing
            the EMA of the model's weights:
            `new_average = ema_momentum * old_average + (1 - ema_momentum) *
            current_variable_value`.
        ema_overwrite_frequency: Int or None, defaults to None. Only used if
            `use_ema=True`. Every `ema_overwrite_frequency` steps of iterations,
            we overwrite the model variable by its moving average.
            If None, the optimizer
            does not overwrite model variables in the middle of training,
            and you need to explicitly overwrite the variables
            at the end of training by calling
            `optimizer.finalize_variable_values()` (which updates the model
            variables in-place). When using the built-in `fit()` training loop,
            this happens automatically after the last epoch,
            and you don't need to do anything.
        loss_scale_factor: Float or `None`. If a float, the scale factor will
            be multiplied the loss before computing gradients, and the inverse
            of the scale factor will be multiplied by the gradients before
            updating variables. Useful for preventing underflow during
            mixed precision training. Alternately,
            `keras.optimizers.LossScaleOptimizer` will
            automatically set a loss scale factor.
        gradient_accumulation_steps: Int or `None`. If an int, model & optimizer
            variables will not be updated at every step; instead they will be
            updated every `gradient_accumulation_steps` steps, using the average
            value of the gradients since the last update. This is known as
            "gradient accumulation". This can be useful
            when your batch size is very small, in order to reduce gradient
            noise at each update step.
"""


def global_norm(value_list):
    """Computes the global norm of multiple tensors."""
    squared_norms = [
        ops.sum(ops.square(v)) for v in value_list if v is not None
    ]
    squared_norm = ops.sum(ops.stack(squared_norms))
    return ops.sqrt(squared_norm)


def clip_by_global_norm(value_list, clip_norm):
    use_norm = global_norm(value_list)
    # Calculate L2-norm, clip elements by ratio of clip_norm to L2-norm
    scale_for_finite = clip_norm * ops.minimum(1.0 / use_norm, 1.0 / clip_norm)
    # If use_norm is any finite number, this is a no-op. For inf/-inf/NaN,
    # this will make scale NaN.
    scale = scale_for_finite + (use_norm - use_norm)
    return [v * scale if v is not None else v for v in value_list]
__init__.py
__pycache__
adadelta.py
adadelta_test.py
adafactor.py
adafactor_test.py
adagrad.py
adagrad_test.py
adam.py
adam_test.py
adamax.py
adamax_test.py
adamw.py
adamw_test.py
base_optimizer.py
ftrl.py
ftrl_test.py
lion.py
lion_test.py
loss_scale_optimizer.py
loss_scale_optimizer_test.py
nadam.py
nadam_test.py
optimizer.py
optimizer_sparse_test.py
optimizer_test.py
rmsprop.py
rmsprop_test.py
schedules
sgd.py
sgd_test.py

~~~

#### 4. bash

~~~
cd /testbed && cat keras/optimizers/optimizer_test.py keras/optimizers/loss_scale_optimizer.py keras/optimizers/adamw_test.py; cat keras/backend/tensorflow/optimizer.py; cat keras/backend/torch/optimizers/torch_optimizer.py; grep -rn "callable" keras/optimizers keras/backend/*/opt* keras/callbacks; git log --oneline -8 -- keras/optimizers/base_optimizer.py keras/optimizers/optimizer_test.py
~~~

**Result 4**

~~~
exit code 0, 0.3s
import os

import numpy as np
import pytest

from keras import backend
from keras import constraints
from keras import layers
from keras import models
from keras import optimizers
from keras import testing


class OptimizerTest(testing.TestCase):
    def test_iterations_counter(self):
        v = backend.Variable([[1.0, 2.0], [3.0, 4.0]])
        grads = backend.convert_to_tensor([[1.0, 1.0], [1.0, 1.0]])
        optimizer = optimizers.Adam(learning_rate=1.0)
        self.assertAllClose(optimizer.iterations, 0)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(optimizer.iterations, 1)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(optimizer.iterations, 2)

    def test_empty_gradients(self):
        # Test no valid gradient
        v = backend.Variable([[3.0, 4.0], [5.0, 6.0]])
        grads = None
        optimizer = optimizers.SGD(learning_rate=1.0)
        with self.assertRaisesRegexp(
            ValueError, "No gradients provided for any variable."
        ):
            optimizer.apply_gradients([(grads, v)])

        # Test filtering of empty gradients
        v2 = backend.Variable([[3.0, 4.0], [5.0, 6.0]])
        grads2 = backend.convert_to_tensor([[1.0, 1.0], [1.0, 1.0]])
        optimizer = optimizers.SGD(learning_rate=1.0)
        with self.assertWarns(Warning):
            optimizer.apply_gradients([(grads, v), (grads2, v2)])
        self.assertAllClose(v, [[3.0, 4.0], [5.0, 6.0]])
        self.assertAllClose(v2, [[2.0, 3.0], [4.0, 5.0]])

    def test_clip_args(self):
        optimizer = optimizers.SGD(learning_rate=1.0, clipnorm=0.1)
        self.assertEqual(optimizer.clipnorm, 0.1)
        optimizer = optimizers.SGD(learning_rate=1.0, clipvalue=0.1)
        self.assertEqual(optimizer.clipvalue, 0.1)
        optimizer = optimizers.SGD(learning_rate=1.0, global_clipnorm=0.1)
        self.assertEqual(optimizer.global_clipnorm, 0.1)

        # Test invalid arguments
        with self.assertRaisesRegex(
            ValueError,
            "Only one of `clipnorm`, `clipvalue` and `global_clipnorm` can",
        ):
            optimizers.SGD(
                learning_rate=1.0,
                clipnorm=0.1,
                clipvalue=0.1,
            )
        with self.assertRaisesRegex(
            ValueError,
            "Only one of `clipnorm`, `clipvalue` and `global_clipnorm` can",
        ):
            optimizers.SGD(
                learning_rate=1.0,
                clipnorm=0.1,
                global_clipnorm=0.1,
            )

    def test_clip_norm(self):
        optimizer = optimizers.SGD(clipnorm=1)
        grad = backend.convert_to_tensor([100.0, 100.0])
        clipped_grad = optimizer._clip_gradients([grad])
        self.assertAllClose(clipped_grad[0], [2**0.5 / 2, 2**0.5 / 2])

    def test_clip_value(self):
        optimizer = optimizers.SGD(clipvalue=1)
        grad = backend.convert_to_tensor([100.0, 100.0])
        clipped_grad = optimizer._clip_gradients([grad])
        self.assertAllClose(clipped_grad[0], [1.0, 1.0])

    def test_global_clip_norm(self):
        optimizer = optimizers.SGD(global_clipnorm=1)
        grad = np.array([50.0, 100.0], dtype="float32")
        global_norm = np.linalg.norm(grad)
        clipped_grad = optimizer._clip_gradients(
            [backend.convert_to_tensor(grad)]
        )
        self.assertAllClose(clipped_grad[0], grad / global_norm)

    def test_ema(self):
        v = backend.Variable([[3.0, 4.0], [5.0, 6.0]])
        grads = backend.convert_to_tensor([[1.0, 1.0], [1.0, 1.0]])
        optimizer = optimizers.SGD(
            learning_rate=1.0,
            use_ema=True,
            ema_momentum=0.9,
            ema_overwrite_frequency=3,
        )
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[2.0, 3.0], [4.0, 5.0]])
        self.assertAllClose(
            optimizer._model_variables_moving_average[0],
            [[2.0, 3.0], [4.0, 5.0]],  # initialized after first step
        )
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[1.0, 2.0], [3.0, 4.0]])
        self.assertAllClose(
            optimizer._model_variables_moving_average[0],
            [[1.9, 2.9], [3.9, 4.9]],
        )
        optimizer.apply_gradients([(grads, v)])
        # Variables were overwritten with EMA
        self.assertAllClose(v, [[1.71, 2.71], [3.71, 4.71]])
        self.assertAllClose(
            optimizer._model_variables_moving_average[0],
            [[1.71, 2.71], [3.71, 4.71]],
        )

    @pytest.mark.requires_trainable_backend
    def test_ema_with_model_fit(self):
        x_train = np.ones((1, 1)).astype("float32")
        y_train = np.zeros((1, 1)).astype("float32")
        optimizer = optimizers.SGD(
            learning_rate=0.1, use_ema=True, ema_momentum=0.9
        )
        model = models.Sequential(
            [layers.Dense(2, kernel_initializer="ones", use_bias=False)]
        )
        model.compile(loss="mse", optimizer=optimizer, run_eagerly=True)
        model.fit(x_train, y_train, batch_size=1, epochs=2)
        self.assertAllClose(
            optimizer._model_variables_moving_average[0].numpy(),
            [[0.891, 0.891]],
            atol=1e-5,
        )
        self.assertAllClose(
            model.trainable_variables[0].numpy(),
            [[0.891, 0.891]],
            atol=1e-5,
        )

    def test_constraints_are_applied(self):
        v = backend.Variable(np.random.random((2, 2)) - 1.0)
        v.constraint = constraints.NonNeg()
        optimizer = optimizers.SGD(learning_rate=0.0001)
        grad = backend.numpy.zeros((2, 2))
        optimizer.apply_gradients([(grad, v)])
        self.assertAlmostEqual(np.min(v), 0.0)

    def test_get_method(self):
        obj = optimizers.get("sgd")
        self.assertIsInstance(obj, optimizers.SGD)
        obj = optimizers.get("adamw")
        self.assertIsInstance(obj, optimizers.AdamW)

        obj = optimizers.get(None)
        self.a
...[25249 characters omitted]...
         v.value if isinstance(v, backend.Variable) else v
            for v in trainable_variables
        ]
        # Override model variable by the stored average value on all devices.
        for var, average_var in zip(
            trainable_variables, self._model_variables_moving_average
        ):
            self._distribution_strategy.extended.update(
                var, lambda a, b: a.assign(b), args=(average_var,)
            )

    def _backend_increment_gradient_accumulators(self, grads):
        def update_accumulator(var, grad):
            var.assign(var + grad)

        accumulators = [v.value for v in self._accumulated_gradients]

        def _distributed_tf_increment_grad_acc(
            distribution, grads, accumulators
        ):
            for grad, var in zip(grads, accumulators):
                distribution.extended.update(
                    var, update_accumulator, args=(grad,), group=False
                )

        tf.__internal__.distribute.interim.maybe_merge_call(
            _distributed_tf_increment_grad_acc,
            self._distribution_strategy,
            grads,
            accumulators,
        )

    def _clip_by_norm(self, values, axes=None):
        # We need to use TF-specific OP to support the case,
        # when `values` are `tf.IndexedSlices`.
        return tf.clip_by_norm(values, self.clipnorm, axes)


def filter_empty_gradients(grads_and_vars):
    """Filter out `(grad, var)` pairs that have a gradient equal to `None`."""
    grads_and_vars = tuple(grads_and_vars)
    if not grads_and_vars:
        return grads_and_vars

    filtered = []
    vars_with_empty_grads = []
    for grad, var in grads_and_vars:
        if grad is None:
            vars_with_empty_grads.append(var)
        else:
            filtered.append((grad, var))
    filtered = tuple(filtered)

    if not filtered:
        variable = ([v.name for _, v in grads_and_vars],)
        raise ValueError(
            f"No gradients provided for any variable: {variable}. "
            f"Provided `grads_and_vars` is {grads_and_vars}."
        )
    if vars_with_empty_grads:
        warnings.warn(
            "Gradients do not exist for variables %s when minimizing the "
            "loss. If you're using `model.compile()`, did you forget to "
            "provide a `loss` argument?",
            ([v.name for v in vars_with_empty_grads]),
        )
    return filtered
import torch

from keras import optimizers
from keras.optimizers.base_optimizer import BaseOptimizer
from keras.utils import torch_utils


class TorchOptimizer(BaseOptimizer):
    def __new__(cls, *args, **kwargs):
        # Import locally to avoid circular imports.
        from keras.backend.torch.optimizers import torch_adadelta
        from keras.backend.torch.optimizers import torch_adagrad
        from keras.backend.torch.optimizers import torch_adam
        from keras.backend.torch.optimizers import torch_adamax
        from keras.backend.torch.optimizers import torch_adamw
        from keras.backend.torch.optimizers import torch_lion
        from keras.backend.torch.optimizers import torch_nadam
        from keras.backend.torch.optimizers import torch_rmsprop
        from keras.backend.torch.optimizers import torch_sgd

        OPTIMIZERS = {
            optimizers.Adadelta: torch_adadelta.Adadelta,
            optimizers.Adagrad: torch_adagrad.Adagrad,
            optimizers.Adam: torch_adam.Adam,
            optimizers.Adamax: torch_adamax.Adamax,
            optimizers.AdamW: torch_adamw.AdamW,
            optimizers.Lion: torch_lion.Lion,
            optimizers.Nadam: torch_nadam.Nadam,
            optimizers.RMSprop: torch_rmsprop.RMSprop,
            optimizers.SGD: torch_sgd.SGD,
        }

        if cls in OPTIMIZERS:
            return OPTIMIZERS[cls](*args, **kwargs)
        return super().__new__(cls)

    @torch_utils.no_grad
    def _apply_weight_decay(self, variables):
        if self.weight_decay is None:
            return

        torch._foreach_mul_(
            [v.value for v in variables if self._use_weight_decay(v)],
            1 - self.weight_decay * self._get_current_learning_rate(),
        )
keras/optimizers/adamw.py:26:            a callable that takes no arguments and returns the actual value to
keras/optimizers/adamw.py:28:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adamw.py:32:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/adam.py:23:            a callable that takes no arguments and returns the actual value to
keras/optimizers/adam.py:25:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adam.py:29:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/sgd.py:33:            a callable that takes no arguments and returns the actual value to
keras/optimizers/adamax.py:39:            a callable that takes no arguments and returns the actual value to
keras/optimizers/ftrl.py:57:            a callable that takes no arguments and returns the actual value to
keras/optimizers/lion.py:24:            a callable that takes no arguments and returns the actual value to
keras/optimizers/lion.py:26:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/lion.py:30:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/adadelta.py:26:            a callable that takes no arguments and returns the actual value to
keras/optimizers/adagrad.py:19:            a callable that takes no arguments and returns the actual value to
keras/optimizers/base_optimizer.py:121:        elif callable(learning_rate):
keras/optimizers/base_optimizer.py:127:                    "of LearningRateSchedule, or a callable "
keras/optimizers/base_optimizer.py:508:        elif callable(learning_rate):
keras/optimizers/base_optimizer.py:569:        elif callable(self._learning_rate):
keras/optimizers/base_optimizer.py:767:        elif callable(self._learning_rate):
keras/optimizers/adafactor.py:22:            a callable that takes no arguments and returns the actual value to
keras/optimizers/adafactor.py:141:        if not callable(self._learning_rate) and self.relative_step:
keras/optimizers/nadam.py:17:            a callable that takes no arguments and returns the actual value to
keras/optimizers/nadam.py:19:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/nadam.py:23:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/schedules/learning_rate_schedule.py:87:    The schedule is a 1-arg callable that produces a decayed learning
keras/optimizers/schedules/learning_rate_schedule.py:136:        A 1-arg callable learning rate schedule that takes the current optimizer
keras/optimizers/schedules/learning_rate_schedule.py:191:    The function returns a 1-arg callable to compute the piecewise constant
keras/optimizers/schedules/learning_rate_schedule.py:226:        A 1-arg callable learning rate schedule that takes the current optimizer
keras/optimizers/schedules/learning_rate_schedule.py:318:    The schedule is a 1-arg callable that produces a decayed learning rate
keras/optimizers/schedules/learning_rate_schedule.py:382:        A 1-arg callable learning rate schedule that takes the current optimizer
keras/optimizers/schedules/learning_rate_schedule.py:470:    The schedule is a 1-arg callable that produces a decayed learning
keras/optimizers/schedules/learning_rate_schedule.py:518:        A 1-arg callable learning rate schedule that takes the current optimizer
keras/optimizers/schedules/learning_rate_schedule.py:593:    The schedule is a 1-arg callable that produces a warmup followed by a
keras/optimizers/schedules/learning_rate_schedule.py:664:        A 1-arg callable learning rate schedule that takes the current optimizer
keras/optimizers/schedules/learning_rate_schedule.py:776:    The schedule is a 1-arg callable that produces a decayed learning
keras/optimizers/schedules/learning_rate_schedule.py:812:        A 1-arg callable learning rate schedule that takes the current optimizer
/usr/bin/grep: keras/optimizers/schedules/__pycache__/learning_rate_schedule.cpython-39.pyc: binary file matches
keras/optimizers/rmsprop.py:23:            a callable that takes no arguments and returns the actual value to
/usr/bin/grep: keras/optimizers/__pycache__/lion.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adagrad.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/sgd.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/base_optimizer.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/ftrl.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adamax.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adam.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adafactor.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/rmsprop.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/nadam.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adadelta.cpython-39.pyc: binary file matches
/usr/bin/grep: keras/optimizers/__pycache__/adamw.cpython-39.pyc: binary file matches
4de2c745a Improve `_filter_empty_gradients` and `_use_weight_decay` in `Optimizer` and fix the type annotation (#19474)
ddb80da84 Add aggregation argument to annotate variables for custom pmap based loops
21341c608 Fix various docstrings
c1dfba322 Fix TF Checkpoint support in optimizer.
2ad117c44 Add `_untrack_variable` to `Layer` and explicitly define `constraint` and `regularizer` to `KerasVariable` (#19206)
a44c05155 Update code format.
b1a1107ed Fix `clipnorm` for TF models with `Embedding` layer(s). (#18986)
e2fc5fa8b Fix CI

~~~

#### 5. bash

~~~
cd /testbed && grep -rn "learning_rate" keras --include=*.py | grep -v "_test.py\|^keras/optimizers/\|applications"; grep -n "learning_rate:" -A6 keras/optimizers/*.py | head -150; cat keras/optimizers/adafactor.py | sed -n 95,200p
~~~

**Result 5**

~~~
exit code 0, 0.2s
keras/trainers/trainer.py:49:            optimizer=keras.optimizers.Adam(learning_rate=1e-3),
keras/callbacks/__init__.py:8:from keras.callbacks.learning_rate_scheduler import LearningRateScheduler
keras/callbacks/reduce_lr_on_plateau.py:107:        logs["learning_rate"] = float(
keras/callbacks/reduce_lr_on_plateau.py:108:            backend.convert_to_numpy(self.model.optimizer.learning_rate)
keras/callbacks/reduce_lr_on_plateau.py:132:                            self.model.optimizer.learning_rate
keras/callbacks/reduce_lr_on_plateau.py:138:                        self.model.optimizer.learning_rate = new_lr
keras/callbacks/learning_rate_scheduler.py:36:    >>> round(model.optimizer.learning_rate, 5)
keras/callbacks/learning_rate_scheduler.py:42:    >>> round(model.optimizer.learning_rate, 5)
keras/callbacks/learning_rate_scheduler.py:53:        if not hasattr(self.model.optimizer, "learning_rate"):
keras/callbacks/learning_rate_scheduler.py:54:            raise ValueError('Optimizer must have a "learning_rate" attribute.')
keras/callbacks/learning_rate_scheduler.py:57:            learning_rate = float(
keras/callbacks/learning_rate_scheduler.py:58:                backend.convert_to_numpy(self.model.optimizer.learning_rate)
keras/callbacks/learning_rate_scheduler.py:60:            learning_rate = self.schedule(epoch, learning_rate)
keras/callbacks/learning_rate_scheduler.py:62:            learning_rate = self.schedule(epoch)
keras/callbacks/learning_rate_scheduler.py:64:        if not isinstance(learning_rate, (float, np.float32, np.float64)):
keras/callbacks/learning_rate_scheduler.py:67:                f"Got: {learning_rate}"
keras/callbacks/learning_rate_scheduler.py:70:        self.model.optimizer.learning_rate = learning_rate
keras/callbacks/learning_rate_scheduler.py:74:                f"rate to {learning_rate}."
keras/callbacks/learning_rate_scheduler.py:79:        logs["learning_rate"] = float(
keras/callbacks/learning_rate_scheduler.py:80:            backend.convert_to_numpy(self.model.optimizer.learning_rate)
keras/callbacks/tensorboard.py:497:    def _collect_learning_rate(self, logs):
keras/callbacks/tensorboard.py:499:            logs["learning_rate"] = float(
keras/callbacks/tensorboard.py:500:                ops.convert_to_numpy(self.model.optimizer.learning_rate)
keras/callbacks/tensorboard.py:532:        train_logs = self._collect_learning_rate(train_logs)
keras/saving/serialization_lib.py:432:            "learning_rate": 0.0010000000474974513,
keras/backend/jax/optimizer.py:50:                grads, trainable_variables, self.learning_rate
keras/backend/jax/optimizer.py:74:                grads, trainable_variables, self.learning_rate
keras/backend/tensorflow/optimizer.py:97:                    lr = tf.cast(self.learning_rate, variable.dtype)
keras/backend/tensorflow/optimizer.py:114:    def _backend_update_step(self, grads, trainable_variables, learning_rate):
keras/backend/tensorflow/optimizer.py:123:            learning_rate,
keras/backend/tensorflow/optimizer.py:127:        self, distribution, grads_and_vars, learning_rate
keras/backend/tensorflow/optimizer.py:132:            return self.update_step(grad, var, learning_rate)
keras/backend/torch/optimizers/torch_nadam.py:14:        learning_rate,
keras/backend/torch/optimizers/torch_nadam.py:20:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_sgd.py:12:        learning_rate,
keras/backend/torch/optimizers/torch_sgd.py:27:            torch._foreach_add_(bufs, grads, alpha=-learning_rate)
keras/backend/torch/optimizers/torch_sgd.py:30:                torch._foreach_add_(variables, grads, alpha=-learning_rate)
keras/backend/torch/optimizers/torch_sgd.py:36:            torch._foreach_add_(variables, grads, alpha=-learning_rate)
keras/backend/torch/optimizers/torch_optimizer.py:44:            1 - self.weight_decay * self._get_current_learning_rate(),
keras/backend/torch/optimizers/torch_adadelta.py:15:        learning_rate,
keras/backend/torch/optimizers/torch_adadelta.py:21:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_adagrad.py:15:        learning_rate,
keras/backend/torch/optimizers/torch_adagrad.py:21:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_adam.py:13:        learning_rate,
keras/backend/torch/optimizers/torch_adam.py:19:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_adamax.py:15:        learning_rate,
keras/backend/torch/optimizers/torch_adamax.py:21:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_parallel_optimizer.py:9:    def _backend_update_step(self, grads, trainable_variables, learning_rate):
keras/backend/torch/optimizers/torch_parallel_optimizer.py:13:            learning_rate,
keras/backend/torch/optimizers/torch_lion.py:13:        learning_rate,
keras/backend/torch/optimizers/torch_lion.py:19:        lr = ops.cast(learning_rate, dtype)
keras/backend/torch/optimizers/torch_rmsprop.py:15:        learning_rate,
keras/backend/torch/optimizers/torch_rmsprop.py:21:        lr = ops.cast(learning_rate, dtype)
keras/optimizers/adadelta.py:24:        learning_rate: A float, a
keras/optimizers/adadelta.py-25-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/adadelta.py-26-            a callable that takes no arguments and returns the actual value to
keras/optimizers/adadelta.py-27-            use. The learning rate. Defaults to `0.001`. Note that `Adadelta`
keras/optimizers/adadelta.py-28-            tends to benefit from higher initial learning rate values compared
keras/optimizers/adadelta.py-29-            to other optimizers. To match the exact form in the original paper,
keras/optimizers/adadelta.py-30-            use 1.0.
--
keras/optimizers/adafactor.py:20:        learning_rate: A float, a
keras/optimizers/adafactor.py-21-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
k
...[475 characters omitted]...
m 0.
--
keras/optimizers/adagrad.py:17:        learning_rate: A float, a
keras/optimizers/adagrad.py-18-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/adagrad.py-19-            a callable that takes no arguments and returns the actual value to
keras/optimizers/adagrad.py-20-            use. The learning rate. Defaults to `0.001`. Note that `Adagrad`
keras/optimizers/adagrad.py-21-            tends to benefit from higher initial learning rate values compared
keras/optimizers/adagrad.py-22-            to other optimizers. To match the exact form in the original paper,
keras/optimizers/adagrad.py-23-            use `1.0`.
--
keras/optimizers/adam.py:21:        learning_rate: A float, a
keras/optimizers/adam.py-22-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/adam.py-23-            a callable that takes no arguments and returns the actual value to
keras/optimizers/adam.py-24-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/adam.py-25-        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adam.py-26-            that takes no arguments and returns the actual value to use. The
keras/optimizers/adam.py-27-            exponential decay rate for the 1st moment estimates. Defaults to
--
keras/optimizers/adamax.py:37:        learning_rate: A float, a
keras/optimizers/adamax.py-38-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/adamax.py-39-            a callable that takes no arguments and returns the actual value to
keras/optimizers/adamax.py-40-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/adamax.py-41-        beta_1: A float value or a constant float tensor. The exponential decay
keras/optimizers/adamax.py-42-            rate for the 1st moment estimates.
keras/optimizers/adamax.py-43-        beta_2: A float value or a constant float tensor. The exponential decay
--
keras/optimizers/adamw.py:24:        learning_rate: A float, a
keras/optimizers/adamw.py-25-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/adamw.py-26-            a callable that takes no arguments and returns the actual value to
keras/optimizers/adamw.py-27-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/adamw.py-28-        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adamw.py-29-            that takes no arguments and returns the actual value to use. The
keras/optimizers/adamw.py-30-            exponential decay rate for the 1st moment estimates.
--
keras/optimizers/ftrl.py:55:        learning_rate: A float, a
keras/optimizers/ftrl.py-56-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/ftrl.py-57-            a callable that takes no arguments and returns the actual value to
keras/optimizers/ftrl.py-58-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/ftrl.py-59-        learning_rate_power: A float value, must be less or equal to zero.
keras/optimizers/ftrl.py-60-            Controls how the learning rate decreases during training. Use zero
keras/optimizers/ftrl.py-61-            for a fixed learning rate.
--
keras/optimizers/lion.py:22:        learning_rate: A float, a
keras/optimizers/lion.py-23-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/lion.py-24-            a callable that takes no arguments and returns the actual value to
keras/optimizers/lion.py-25-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/lion.py-26-        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/lion.py-27-            that takes no arguments and returns the actual value to use. The
keras/optimizers/lion.py-28-            rate to combine the current gradient and the 1st moment estimate.
--
keras/optimizers/nadam.py:15:        learning_rate: A float, a
keras/optimizers/nadam.py-16-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/nadam.py-17-            a callable that takes no arguments and returns the actual value to
keras/optimizers/nadam.py-18-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/nadam.py-19-        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/nadam.py-20-            that takes no arguments and returns the actual value to use. The
keras/optimizers/nadam.py-21-            exponential decay rate for the 1st moment estimates.
--
keras/optimizers/rmsprop.py:21:        learning_rate: A float, a
keras/optimizers/rmsprop.py-22-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/rmsprop.py-23-            a callable that takes no arguments and returns the actual value to
keras/optimizers/rmsprop.py-24-            use. The learning rate. Defaults to `0.001`.
keras/optimizers/rmsprop.py-25-        rho: float, defaults to 0.9. Discounting factor for the old gradients.
keras/optimizers/rmsprop.py-26-        momentum: float, defaults to 0.0. If not 0.0., the optimizer tracks the
keras/optimizers/rmsprop.py-27-            momentum value, with a decay rate equals to `1 - momentum`.
--
keras/optimizers/sgd.py:31:        learning_rate: A float, a
keras/optimizers/sgd.py-32-            `keras.optimizers.schedules.LearningRateSchedule` instance, or
keras/optimizers/sgd.py-33-            a callable that takes no arguments and returns the actual value to
keras/optimizers/sgd.py-34-            use. The learning rate. Defaults to `0.01`.
keras/optimizers/sgd.py-35-        momentum: float hyperparameter >= 0 that accelerates gradient descent in
keras/optimizers/sgd.py-36-            the relevant direction and dampens oscillations. 0 is vanilla
keras/optimizers/sgd.py-37-            gradient descent. Defaults to `0.0`.
        for var in var_list:
            if len(var.shape) < 2:
                # Don't factor if variable is of dimension < 2, but we still
                # need to create dummy variables as placeholder.
                with backend.name_scope(self.name, caller=self):
                    self._r.append(
                        backend.Variable(0, name=var.name, trainable=False)
                    )
                    self._c.append(
                        backend.Variable(0, name=var.name, trainable=False)
                    )
            else:
                # Always factor the last 2 dimensions.
                r_shape = var.shape[:-1]
                c_shape = var.shape[:-2] + (var.shape[-1],)
                self._r.append(
                    self.add_variable(
                        shape=r_shape,
                        dtype=var.dtype,
                        name=var.name,
                    )
                )
                self._c.append(
                    self.add_variable(
                        shape=c_shape,
                        dtype=var.dtype,
                        name=var.name,
                    )
                )
            self._v.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="velocity"
                )
            )

    def _rms(self, x):
        return ops.sqrt(ops.mean(ops.square(x)))

    def update_step(self, gradient, variable, learning_rate):
        """Update step given gradient and the associated model variable."""

        lr = ops.cast(learning_rate, variable.dtype)
        gradient = ops.cast(gradient, variable.dtype)
        epsilon_2 = ops.cast(self.epsilon_2, variable.dtype)
        one = ops.cast(1.0, variable.dtype)
        local_step = ops.cast(self.iterations + 1, variable.dtype)
        if not callable(self._learning_rate) and self.relative_step:
            lr = ops.minimum(lr, 1 / ops.sqrt(local_step))

        r = self._r[self._get_variable_index(variable)]
        c = self._c[self._get_variable_index(variable)]
        v = self._v[self._get_variable_index(variable)]

        rho_t = ops.minimum(lr, 1 / ops.sqrt(local_step))
        alpha_t = ops.maximum(epsilon_2, self._rms(variable)) * rho_t
        regulated_grad_square = ops.add(ops.square(gradient), self.epsilon_1)
        beta_2_t = 1 - ops.power(local_step, self.beta_2_decay)

        if len(variable.shape) >= 2:
            # `r` deletes the last dimension of gradient, so it is of shape
            # `gradient.shape[:-1]`.
            self.assign(
                r,
                beta_2_t * r
                + (1 - beta_2_t) * ops.mean(regulated_grad_square, axis=-1),
            )
            # `c` deletes the second last dimension of gradient, so it is of
            # shape `gradient.shape[:-2] + gradient.shape[-1]`.
            self.assign(
                c,
                beta_2_t * c
                + (1 - beta_2_t) * ops.mean(regulated_grad_square, axis=-2),
            )
            self.assign(
                v,
                ops.expand_dims(
                    r / ops.mean(r, axis=-1, keepdims=True), axis=-1
                )
                * ops.expand_dims(c, -2),
            )
        else:
            self.assign(
                v, beta_2_t * v + (1 - beta_2_t) * regulated_grad_square
            )

        u_t = ops.divide(gradient, ops.sqrt(v))
        u_t_hat = ops.divide(
            u_t,
            ops.maximum(one, ops.divide(self._rms(u_t), self.clip_threshold)),
        )
        self.assign_sub(variable, ops.multiply(alpha_t, u_t_hat))

    def get_config(self):
        config = super().get_config()

        config.update(
            {
                "beta_2_decay": self.beta_2_decay,
                "epsilon_1": self.epsilon_1,
                "epsilon_2": self.epsilon_2,
                "clip_threshold": self.clip_threshold,
                "relative_step": self.relative_step,
            }
        )
        return config


~~~

**Solver note**

~~~
Every optimizer's docs describe `learning_rate` as a no-argument callable, but the base class passes it `iterations`, so I'm checking the `beta_1` and `beta_2` docs for the same mismatch next.


~~~

#### 6. bash

~~~
cd /testbed && sed -n 165,200p keras/optimizers/base_optimizer.py; echo -----; sed -n 485,640p keras/optimizers/base_optimizer.py; grep -rn "beta_1\b\|beta_2\b" keras/optimizers/{adam,adamw,adamax,lion,nadam}.py keras/backend/*/optimizers/*.py keras/backend/*/optimizer.py
~~~

**Result 6**

~~~
exit code 0, 0.2s
                        name="gradient_accumulator",
                    )
                )
        self._trainable_variables = variables[:]
        self.built = True

    def _var_key(self, variable):
        # Helper function to get a stable ID and the variable instance mapping.
        return id(variable)

    @property
    def variables(self):
        return self._variables[:]

    def _get_variable_index(self, variable):
        return self._trainable_variables_indices[self._var_key(variable)]

    def add_variable(
        self,
        shape,
        initializer="zeros",
        dtype=None,
        aggregation="mean",
        name=None,
    ):
        self._check_super_called()
        initializer = initializers.get(initializer)
        with backend.name_scope(self.name, caller=self):
            variable = backend.Variable(
                initializer=initializer,
                shape=shape,
                dtype=dtype,
                trainable=False,
                aggregation=aggregation,
                name=name,
            )
-----
        return trainable_variables, optimizer_variables

    def scale_loss(self, loss):
        """Scale the loss before computing gradients.

        Scales the loss before gradients are computed in a `train_step`. This
        is primarily useful during mixed precision training to prevent numeric
        underflow.
        """
        if self.loss_scale_factor is not None:
            return loss * self.loss_scale_factor
        return loss

    @property
    def learning_rate(self):
        return self._get_current_learning_rate()

    @learning_rate.setter
    def learning_rate(self, learning_rate):
        if isinstance(
            learning_rate, learning_rate_schedule.LearningRateSchedule
        ):
            self._learning_rate = learning_rate
        elif callable(learning_rate):
            self._learning_rate = learning_rate
        else:
            if isinstance(
                self._learning_rate, learning_rate_schedule.LearningRateSchedule
            ):
                raise TypeError(
                    "This optimizer was created with a `LearningRateSchedule`"
                    " object as its `learning_rate` constructor argument, "
                    "hence its learning rate is not settable. If you need the"
                    " learning rate to be settable, you should instantiate "
                    "the optimizer with a float `learning_rate` argument."
                )
            self._learning_rate.assign(learning_rate)

    def set_weights(self, weights):
        """Set the weights of the optimizer."""
        if not self.built:
            raise ValueError(
                "You are calling `set_weights()` on an optimizer that has not "
                "yet been built. Please call "
                "`optimizer.build(trainable_variables)` to create the "
                "optimizer weights before calling `set_weights()`."
            )
        for variable, weight in zip(self._variables, weights):
            if variable.shape != weight.shape:
                raise ValueError(
                    f"Optimizer variable {self._var_key(variable)} has shape "
                    f"{str(variable.shape)} not compatible with provided "
                    f"weight shape {str(weight.shape)}."
                )
            variable.assign(weight)

    def save_own_variables(self, store):
        """Get the state of this optimizer object."""
        for i, variable in enumerate(self.variables):
            store[str(i)] = variable.numpy()

    def load_own_variables(self, store):
        """Set the state of this optimizer object."""
        if len(store.keys()) != len(self.variables):
            msg = (
                f"Skipping variable loading for optimizer '{self.name}', "
                f"because it has {len(self.variables)} variables whereas "
                f"the saved optimizer has {len(store.keys())} variables. "
            )
            if len(self.variables) == 0:
                msg += (
                    "This is likely because the optimizer has not been "
                    "called/built yet."
                )
            warnings.warn(msg, stacklevel=2)
            return
        for i, variable in enumerate(self.variables):
            variable.assign(store[str(i)])

    def _get_current_learning_rate(self):
        if isinstance(
            self._learning_rate, learning_rate_schedule.LearningRateSchedule
        ):
            return self._learning_rate(self.iterations)
        elif callable(self._learning_rate):
            return self._learning_rate(self.iterations)
        return self._learning_rate

    def _filter_empty_gradients(self, grads, vars):
        filtered_grads = list(grads)
        filtered_vars = list(vars)
        missing_grad_vars = []

        # Iterate from right to left for safe popping
        for i in range(len(filtered_grads) - 1, -1, -1):
            if filtered_grads[i] is None:
                filtered_grads.pop(i)
                v = filtered_vars.pop(i)
                missing_grad_vars.append(v.name)

        if not filtered_grads:
            raise ValueError("No gradients provided for any variable.")
        if missing_grad_vars:
            warnings.warn(
                "Gradients do not exist for variables "
                f"{list(reversed(missing_grad_vars))} when minimizing the loss."
                " If using `model.compile()`, did you forget to provide a "
                "`loss` argument?"
            )
        return filtered_grads, filtered_vars

    def _clip_gradients(self, grads):
        if self.clipnorm and self.clipnorm > 0:
            return [
                self._clip_by_norm(g) if g is not None else g for g in grads
            ]
        elif self.global_clipnorm and self.global_clipnorm > 0:
            return clip_by_global_norm(grads, self.global_clipnorm)
        elif self.clipvalue and self.clipvalue > 0:
            v = self.clipvalue
            return [ops.clip(g, -v, v) if g is not None else g for g in grads]
        else:
            return grads

    def exclude_from_weight_decay(self, var_list=None, var_names=None):
        """Exclude variables from weight decay.

        This method must be called before the optimizer's `build` method is
        called. You can set specific variables to exclude out, or set a list of
        strings as the anchor words, if any of which appear in a variable's
        name, then the variable is excluded.

        Args:
            var_list: A list of `Variable`s to exclude from weight decay.
            var_names: A list of strings. If any string in `var_names` appear
                in the model variable's name, then this model variable is
                excluded from weight decay. For example, `var_names=['bias']`
                excludes all bias variables from weight decay.
        """
        if hasattr(self, "_built") and self._built:
            raise ValueError(
                "`exclude_from_weight_decay()` can only be configued before "
                "the optimizer is built."
            )

        # Use a `set` for the ids of `var_list` to speed up the searching
        if var_list:
            self._exclude_from_weight_decay = set(
                self._var_key(variable) for variable in var_list
            )
        else:
            self._exclude_from_weight_decay = set()

        # Precompile the pattern for `var_names` to speed up the searching
        if var_names and len(var_names) > 0:
            self._exclude_from_weight_decay_pattern = re.compile(
keras/optimizers/adam.py:25:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adam.py:29:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/adam.py:46:        beta_1=0.9,
keras/optimizers/adam.py:47:        beta_2=0.999,
keras/optimizers/adam.py:72:        self.beta_1 = beta_1
keras/optimizers/adam.py:73:        self.beta_2 = beta_2
keras/optimizers/adam.py:117:            ops.cast(self.beta_1, variable.dtype), local_step
keras/optimizers/adam.py:120:            ops.cast(self.beta_2, variable.dtype), local_step
keras/optimizers/adam.py:129:            m, ops.multiply(ops.subtract(gradient, m), 1 - self.beta_1)
keras/optimizers/adam.py:134:                ops.subtract(ops.square(gradient), v), 1 - self.beta_2
keras/optimizers/adam.py:152:                "beta_1": self.beta_1,
keras/optimizers/adam.py:153:                "beta_2": self.beta_2,
keras/optimizers/adamw.py:28:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/adamw.py:32:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/adamw.py:57:        beta_1=0.9,
keras/optimizers/adamw.py:58:        beta_2=0.999,
keras/optimizers/adamw.py:72:            beta_1=beta_1,
keras/optimizers/adamw.py:73:            beta_2=beta_2,
keras/optimizers/adamax.py:41:        beta_1: A float value or a constant float tensor. The exponential decay
keras/optimizers/adamax.py:43:        beta_2: A float value or a constant float tensor. The exponential decay
keras/optimizers/adamax.py:56:        beta_1=0.9,
keras/optimizers/adamax.py:57:        beta_2=0.999,
keras/optimizers/adamax.py:81:        self.beta_1 = beta_1
keras/optimizers/adamax.py:82:        self.beta_2 = beta_2
keras/optimizers/adamax.py:117:            ops.cast(self.beta_1, variable.dtype), local_step
keras/optimizers/adamax.py:124:            m, ops.multiply(ops.subtract(gradient, m), (1 - self.beta_1))
keras/optimizers/adamax.py:127:            u, ops.maximum(ops.multiply(self.beta_2, u), ops.abs(gradient))
keras/optimizers/adamax.py:142:                "beta_1": self.beta_1,
keras/optimizers/adamax.py:143:                "beta_2": self.beta_2,
keras/optimizers/lion.py:26:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/lion.py:30:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/lion.py:47:        beta_1=0.9,
keras/optimizers/lion.py:48:        beta_2=0.99,
keras/optimizers/lion.py:71:        self.beta_1 = beta_1
keras/optimizers/lion.py:72:        self.beta_2 = beta_2
keras/optimizers/lion.py:73:        if beta_1 <= 0 or beta_1 > 1:
keras/optimizers/lion.py:75:                "Argument `beta_1` must be in the [0, 1] range. Otherwise, the "
keras/optimizers/lion.py:76:                f"optimizer degenerates to SignSGD. Received: beta_1={beta_1}."
keras/optimizers/lion.py:102:        beta_1 = ops.cast(self.beta_1, variable.dtype)
keras/optimizers/lion.py:103:        beta_2 = ops.cast(self.beta_2, variable.dtype)
keras/optimizers/lion.py:112:                        ops.multiply(m, beta_1),
keras/optimizers/lion.py:113:                        ops.multiply(gradient, (1.0 - beta_1)),
keras/optimizers/lion.py:121:                ops.multiply(m, beta_2), ops.multiply(gradient, (1.0 - beta_2))
keras/optimizers/lion.py:129:                "beta_1": self.beta_1,
keras/optimizers/lion.py:130:                "beta_2": self.beta_2,
keras/optimizers/nadam.py:19:        beta_1: A float value or a constant float tensor, or a callable
keras/optimizers/nadam.py:23:        beta_2: A float value or a constant float tensor, or a callable
keras/optimizers/nadam.py:42:        beta_1=0.9,
keras/optimizers/nadam.py:43:        beta_2=0.999,
keras/optimizers/nadam.py:67:        self.beta_1 = beta_1
keras/optimizers/nadam.py:68:        self.beta_2 = beta_2
keras/optimizers/nadam.py:107:            * self.beta_1
keras/optimizers/nadam.py:124:        beta_1 = ops.cast(self.beta_1, var_dtype)
keras/optimizers/nadam.py:125:        beta_2 = ops.cast(self.beta_2, var_dtype)
keras/optimizers/nadam.py:126:        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))
keras/optimizers/nadam.py:127:        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))
keras/optimizers/nadam.py:131:        beta_2_power = ops.power(beta_2, local_step)
keras/optimizers/nadam.py:137:            m, ops.multiply(ops.subtract(gradient, m), (1 - beta_1))
keras/optimizers/nadam.py:140:            v, ops.multiply(ops.subtract(ops.square(gradient), v), (1 - beta_2))
keras/optimizers/nadam.py:160:                "beta_1": self.beta_1,
keras/optimizers/nadam.py:161:                "beta_2": self.beta_2,
keras/backend/torch/optimizers/torch_adam.py:22:        beta_1_power = ops.power(ops.cast(self.beta_1, dtype), local_step)
keras/backend/torch/optimizers/torch_adam.py:23:        beta_2_power = ops.power(ops.cast(self.beta_2, dtype), local_step)
keras/backend/torch/optimizers/torch_adam.py:35:        torch._foreach_mul_(m_list, self.beta_1)
keras/backend/torch/optimizers/torch_adam.py:36:        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)
keras/backend/torch/optimizers/torch_adam.py:38:        torch._foreach_mul_(v_list, self.beta_2)
keras/backend/torch/optimizers/torch_adam.py:40:            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2
keras/backend/torch/optimizers/torch_adamax.py:25:        beta_1_power = ops.power(ops.cast(self.beta_1, dtype), local_step)
keras/backend/torch/optimizers/torch_adamax.py:36:        torch._foreach_mul_(m_list, self.beta_1)
keras/backend/torch/optimizers/torch_adamax.py:37:        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)
keras/backend/torch/optimizers/torch_adamax.py:39:        torch._foreach_mul_(u_list, self.beta_2)
keras/backend/torch/optimizers/torch_lion.py:26:        c_t = torch._foreach_mul(m_list, self.beta_1)
keras/backend/torch/optimizers/torch_lion.py:27:        torch._foreach_add_(c_t, grads, alpha=1 - self.beta_1)
keras/backend/torch/optimizers/torch_lion.py:36:        torch._foreach_mul_(m_list, self.beta_2)
keras/backend/torch/optimizers/torch_lion.py:37:        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_2)
keras/backend/torch/optimizers/torch_nadam.py:25:        beta_1 = ops.cast(self.beta_1, dtype)
keras/backend/torch/optimizers/torch_nadam.py:26:        beta_2 = ops.cast(self.beta_2, dtype)
keras/backend/torch/optimizers/torch_nadam.py:27:        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))
keras/backend/torch/optimizers/torch_nadam.py:28:        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))
keras/backend/torch/optimizers/torch_nadam.py:31:        beta_2_power = ops.power(beta_2, local_step)
keras/backend/torch/optimizers/torch_nadam.py:44:        torch._foreach_mul_(m_list, self.beta_1)
keras/backend/torch/optimizers/torch_nadam.py:45:        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)
keras/backend/torch/optimizers/torch_nadam.py:47:        torch._foreach_mul_(v_list, self.beta_2)
keras/backend/torch/optimizers/torch_nadam.py:49:            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2

~~~

#### 7. bash

~~~
cd /testbed && sed -n 60,190p keras/optimizers/nadam.py; echo ----; cat keras/backend/torch/optimizers/torch_{nadam,adam,lion}.py; sed -n 85,170p keras/optimizers/adam.py; sed -n 60,150p keras/optimizers/lion.py
~~~

**Result 7**

~~~
exit code 0, 0.2s
            clipvalue=clipvalue,
            global_clipnorm=global_clipnorm,
            use_ema=use_ema,
            ema_momentum=ema_momentum,
            ema_overwrite_frequency=ema_overwrite_frequency,
            **kwargs,
        )
        self.beta_1 = beta_1
        self.beta_2 = beta_2
        self.epsilon = epsilon

    def build(self, var_list):
        """Initialize optimizer variables.

        Nadam optimizer has 2 types of variables: momentums and velocities.

        Args:
            var_list: list of model variables to build Nadam variables on.
        """
        if self.built:
            return
        if var_list:
            dtype = var_list[0].dtype
        else:
            dtype = backend.floatx()
        super().build(var_list)
        self._momentums = []
        self._velocities = []
        self._u_product = backend.Variable(1.0, dtype=dtype)

        for var in var_list:
            self._momentums.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="momentum"
                )
            )
            self._velocities.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="velocity"
                )
            )

    def _backend_update_step(self, grads, trainable_variables, learning_rate):
        dtype = self._u_product.dtype
        self.assign(
            self._u_product,
            self._u_product
            * self.beta_1
            * (
                1.0
                - 0.5 * ops.power(0.96, ops.cast(self.iterations + 1, dtype))
            ),
        )
        super()._backend_update_step(grads, trainable_variables, learning_rate)

    def update_step(self, gradient, variable, learning_rate):
        """Update step given gradient and the associated model variable."""
        var_dtype = variable.dtype
        lr = ops.cast(learning_rate, var_dtype)
        gradient = ops.cast(gradient, var_dtype)

        local_step = ops.cast(self.iterations + 1, var_dtype)
        next_step = ops.cast(self.iterations + 2, var_dtype)
        decay = ops.cast(0.96, var_dtype)
        beta_1 = ops.cast(self.beta_1, var_dtype)
        beta_2 = ops.cast(self.beta_2, var_dtype)
        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))
        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))
        u_product_t = ops.cast(self._u_product, var_dtype)

        u_product_t_1 = u_product_t * u_t_1
        beta_2_power = ops.power(beta_2, local_step)

        m = self._momentums[self._get_variable_index(variable)]
        v = self._velocities[self._get_variable_index(variable)]

        self.assign_add(
            m, ops.multiply(ops.subtract(gradient, m), (1 - beta_1))
        )
        self.assign_add(
            v, ops.multiply(ops.subtract(ops.square(gradient), v), (1 - beta_2))
        )
        m_hat = ops.add(
            ops.divide(ops.multiply(u_t_1, m), 1 - u_product_t_1),
            ops.divide(ops.multiply(1 - u_t, gradient), 1 - u_product_t),
        )
        v_hat = ops.divide(v, (1 - beta_2_power))

        self.assign_sub(
            variable,
            ops.divide(
                ops.multiply(m_hat, lr), ops.add(ops.sqrt(v_hat), self.epsilon)
            ),
        )

    def get_config(self):
        config = super().get_config()

        config.update(
            {
                "beta_1": self.beta_1,
                "beta_2": self.beta_2,
                "epsilon": self.epsilon,
            }
        )
        return config


Nadam.__doc__ = Nadam.__doc__.replace(
    "{{base_optimizer_keyword_args}}", optimizer.base_optimizer_keyword_args
)
----
import torch

from keras import ops
from keras import optimizers
from keras.backend.torch import core
from keras.backend.torch.optimizers import torch_parallel_optimizer


class Nadam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Nadam):
    def _parallel_update_step(
        self,
        grads,
        variables,
        learning_rate,
    ):
        keras_variables = variables
        variables = [v.value for v in variables]

        dtype = variables[0].dtype
        lr = ops.cast(learning_rate, dtype)

        local_step = ops.cast(self.iterations + 1, dtype)
        next_step = ops.cast(self.iterations + 2, dtype)
        decay = ops.cast(0.96, dtype)
        beta_1 = ops.cast(self.beta_1, dtype)
        beta_2 = ops.cast(self.beta_2, dtype)
        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))
        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))
        u_product_t = self._u_product.value * u_t
        u_product_t_1 = u_product_t * u_t_1
        beta_2_power = ops.power(beta_2, local_step)

        self._u_product.assign(u_product_t)

        m_list = [
            self._momentums[self._get_variable_index(variable)].value
            for variable in keras_variables
        ]
        v_list = [
            self._velocities[self._get_variable_index(variable)].value
            for variable in keras_variables
        ]

        torch._foreach_mul_(m_list, self.beta_1)
        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)

        torch._foreach_mul_(v_list, self.beta_2)
        torch._foreach_add_(
            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2
        )

        m_hat_list = torch._foreach_add(
            torch._foreach_div(
                torch._foreach_mul(m_list, u_t_1),
                1 - core.convert_to_numpy(u_product_t_1),
            ),
            torch._foreach_div(
                torch._foreach_mul(grads, 1 - u_t),
                1 - core.convert_to_numpy(u_product_t),
            ),
        )

        v_hat_list = torch._foreach_div(v_list, 1 - beta_2_power)

        torch._foreach_add_(
            variables,
            torch._foreach_div(
                torch._foreach_mul(m_hat_list, lr),
                torch._foreach_add(
                    torch._foreach_sqrt(v_hat_list), self.epsilon
                ),
            ),
            alpha=-1,
        )
import torch

from keras import ops
from keras import optimizers
from keras.backend.torch.optimizers import torch_parallel_optimizer


class Adam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Adam):
    def _parallel_update_step(
        self,
        grads,
        variables,
        learning_rate,
    ):
        keras_variables = variables
        variables = [v.value for v in variables]

        dtype = variables[0].dtype
        lr = ops.cast(learning_rate, dtype)
        local_step = ops.cast(self.iterations + 1, dtype)

        beta_1_power = ops.power(ops.cast(self.beta_1, dtype), local_step)
        beta_2_power = ops.power(ops.cast(self.beta_2, dtype), local_step)
        alpha = lr * ops.sqrt(1 - beta_2_power) / (1 - beta_1_power)

        m_list = [
            self._momentums[self._get_variable_index(variable)].value
            for variable in keras_variables
        ]
        v_list = [
            self._velocities[self._get_variable_index(variable)].value
            for variable in keras_variables
        ]

        torch._foreach_mul_(m_list, self.beta_1)
        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)

        torch._foreach_mul_(v_list, self.beta_2)
        torch._foreach_add_(
            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2
        )

        if self.amsgrad:
            v_hat_list = [
                self._velocity_hats[self._get_variable_index(variable)].value
                for variable in keras_variables
            ]
            torch._foreach_maximum_(v_hat_list, v_list)
            v_list = v_hat_list

        torch._foreach_add_(
            variables,
            torch._foreach_div(
                torch._foreach_mul(m_list, alpha),
                torch._foreach_add(torch._foreach_sqrt(v_list), self.epsilon),
            ),
            alpha=-1,
        )
import torch

from keras import ops
from keras import optimizers
from keras.backend.torch.optimizers import torch_parallel_optimizer


class Lion(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Lion):
    def _parallel_update_step(
        self,
        grads,
        variables,
        learning_rate,
    ):
        keras_variables = variables
        variables = [v.value for v in variables]

        dtype = variables[0].dtype
        lr = ops.cast(learning_rate, dtype)

        m_list = [
            self._momentums[self._get_variable_index(variable)].value
            for variable in keras_variables
        ]

        c_t = torch._foreach_mul(m_list, self.beta_1)
        torch._foreach_add_(c_t, grads, alpha=1 - self.beta_1)
        c_t = [c.sign() for c in c_t]

        torch._foreach_add_(
            variables,
            torch._foreach_mul(c_t, lr),
            alpha=-1,
        )

        torch._foreach_mul_(m_list, self.beta_2)
        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_2)
        """
        if self.built:
            return
        super().build(var_list)
        self._momentums = []
        self._velocities = []
        for var in var_list:
            self._momentums.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="momentum"
                )
            )
            self._velocities.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="velocity"
                )
            )
        if self.amsgrad:
            self._velocity_hats = []
            for var in var_list:
                self._velocity_hats.append(
                    self.add_variable_from_reference(
                        reference_variable=var, name="velocity_hat"
                    )
                )

    def update_step(self, gradient, variable, learning_rate):
        """Update step given gradient and the associated model variable."""
        lr = ops.cast(learning_rate, variable.dtype)
        gradient = ops.cast(gradient, variable.dtype)
        local_step = ops.cast(self.iterations + 1, variable.dtype)
        beta_1_power = ops.power(
            ops.cast(self.beta_1, variable.dtype), local_step
        )
        beta_2_power = ops.power(
            ops.cast(self.beta_2, variable.dtype), local_step
        )

        m = self._momentums[self._get_variable_index(variable)]
        v = self._velocities[self._get_variable_index(variable)]

        alpha = lr * ops.sqrt(1 - beta_2_power) / (1 - beta_1_power)

        self.assign_add(
            m, ops.multiply(ops.subtract(gradient, m), 1 - self.beta_1)
        )
        self.assign_add(
            v,
            ops.multiply(
                ops.subtract(ops.square(gradient), v), 1 - self.beta_2
            ),
        )
        if self.amsgrad:
            v_hat = self._velocity_hats[self._get_variable_index(variable)]
            self.assign(v_hat, ops.maximum(v_hat, v))
            v = v_hat
        self.assign_sub(
            variable,
            ops.divide(
                ops.multiply(m, alpha), ops.add(ops.sqrt(v), self.epsilon)
            ),
        )

    def get_config(self):
        config = super().get_config()
        config.update(
            {
                "beta_1": self.beta_1,
                "beta_2": self.beta_2,
                "epsilon": self.epsilon,
                "amsgrad": self.amsgrad,
            }
        )
        return config


Adam.__doc__ = Adam.__doc__.replace(
    "{{base_optimizer_keyword_args}}", optimizer.base_optimizer_keyword_args
)
            learning_rate=learning_rate,
            name=name,
            weight_decay=weight_decay,
            clipnorm=clipnorm,
            clipvalue=clipvalue,
            global_clipnorm=global_clipnorm,
            use_ema=use_ema,
            ema_momentum=ema_momentum,
            ema_overwrite_frequency=ema_overwrite_frequency,
            **kwargs,
        )
        self.beta_1 = beta_1
        self.beta_2 = beta_2
        if beta_1 <= 0 or beta_1 > 1:
            raise ValueError(
                "Argument `beta_1` must be in the [0, 1] range. Otherwise, the "
                f"optimizer degenerates to SignSGD. Received: beta_1={beta_1}."
            )

    def build(self, var_list):
        """Initialize optimizer variables.

        Lion optimizer has one variable `momentums`.

        Args:
            var_list: list of model variables to build Lion variables on.
        """
        if self.built:
            return
        super().build(var_list)
        self._momentums = []
        for var in var_list:
            self._momentums.append(
                self.add_variable_from_reference(
                    reference_variable=var, name="momentum"
                )
            )

    def update_step(self, gradient, variable, learning_rate):
        """Update step given gradient and the associated model variable."""
        lr = ops.cast(learning_rate, variable.dtype)
        gradient = ops.cast(gradient, variable.dtype)
        beta_1 = ops.cast(self.beta_1, variable.dtype)
        beta_2 = ops.cast(self.beta_2, variable.dtype)
        m = self._momentums[self._get_variable_index(variable)]

        self.assign_sub(
            variable,
            ops.multiply(
                lr,
                ops.sign(
                    ops.add(
                        ops.multiply(m, beta_1),
                        ops.multiply(gradient, (1.0 - beta_1)),
                    )
                ),
            ),
        )
        self.assign(
            m,
            ops.add(
                ops.multiply(m, beta_2), ops.multiply(gradient, (1.0 - beta_2))
            ),
        )

    def get_config(self):
        config = super().get_config()
        config.update(
            {
                "beta_1": self.beta_1,
                "beta_2": self.beta_2,
            }
        )
        return config


Lion.__doc__ = Lion.__doc__.replace(
    "{{base_optimizer_keyword_args}}", optimizer.base_optimizer_keyword_args
)

~~~

#### 8. bash

~~~
cd /testbed && sed -n 155,330p keras/optimizers/optimizer_test.py; echo; echo -----; cat keras/optimizers/adamw_test.py; grep -n "learning_rate" -B3 -A12 keras/optimizers/loss_scale_optimizer.py; git log --oneline -S"self._learning_rate(self.iterations)" -- keras keras_core | cat; grep -rnE "learning_rate ?= ?(lambda|[a-z_]*(fn|schedule))" keras integration_tests examples --include=*.py | head -20; python -c "import torch,jax;print(torch.__version__,jax.__version__)"
~~~

**Result 8**

~~~
exit code 1, 1.7s
        self.assertIsInstance(obj, optimizers.SGD)
        obj = optimizers.get("adamw")
        self.assertIsInstance(obj, optimizers.AdamW)

        obj = optimizers.get(None)
        self.assertEqual(obj, None)

        with self.assertRaises(ValueError):
            optimizers.get("typo")

    def test_static_loss_scaling(self):
        v = backend.Variable([[1.0, 2.0], [3.0, 4.0]])
        grads = backend.convert_to_tensor([[1.0, 2.0], [3.0, 4.0]]) * 1024.0
        optimizer = optimizers.SGD(learning_rate=1.0, loss_scale_factor=1024.0)
        optimizer.apply_gradients([(grads, v)])
        self.assertEqual(optimizer.scale_loss(1.0), 1024.0)
        self.assertAllClose(v, [[0.0, 0.0], [0.0, 0.0]])

    def test_set_weights(self):
        x = backend.Variable([[1.0, 2.0], [3.0, 4.0]])
        optimizer_1 = optimizers.Adam()
        grads = backend.convert_to_tensor([[1.0, 2.0], [3.0, 4.0]])
        optimizer_1.apply_gradients(zip([grads], [x]))
        optimizer_2 = optimizers.Adam()
        with self.assertRaisesRegex(ValueError, "You are calling*"):
            optimizer_2.set_weights(optimizer_1.variables)
        optimizer_2.build([x])
        optimizer_2.set_weights(optimizer_1.variables)
        for i in range(len(optimizer_1.variables)):
            self.assertAllClose(
                optimizer_1.variables[i],
                optimizer_2.variables[i],
            )

    def test_gradient_accumulation(self):
        v = backend.Variable([[1.0, 2.0], [3.0, 4.0]])
        grads = backend.convert_to_tensor([[1.0, 1.0], [1.0, 1.0]])
        optimizer = optimizers.SGD(
            learning_rate=1.0, gradient_accumulation_steps=3
        )
        self.assertEqual(optimizer.gradient_accumulation_steps, 3)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[1.0, 2.0], [3.0, 4.0]])
        self.assertAllClose(
            optimizer._accumulated_gradients[0], [[1.0, 1.0], [1.0, 1.0]]
        )
        self.assertAllClose(optimizer.iterations, 1)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[1.0, 2.0], [3.0, 4.0]])
        self.assertAllClose(
            optimizer._accumulated_gradients[0], [[2.0, 2.0], [2.0, 2.0]]
        )
        self.assertAllClose(optimizer.iterations, 2)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[0.0, 1.0], [2.0, 3.0]])
        self.assertAllClose(
            optimizer._accumulated_gradients[0], [[0.0, 0.0], [0.0, 0.0]]
        )
        self.assertAllClose(optimizer.iterations, 3)
        optimizer.apply_gradients([(grads, v)])
        self.assertAllClose(v, [[0.0, 1.0], [2.0, 3.0]])
        self.assertAllClose(
            optimizer._accumulated_gradients[0], [[1.0, 1.0], [1.0, 1.0]]
        )
        self.assertAllClose(optimizer.iterations, 4)

    @pytest.mark.skipif(backend.backend() != "tensorflow", reason="Requires TF")
    def test_tf_checkpointing(self):
        import tensorflow as tf

        model = models.Sequential([layers.Dense(2)])
        optimizer = optimizers.Adam()
        x, y = np.random.random((1, 2)), np.random.random((1, 2))
        model.compile(optimizer, "mse")
        model.train_on_batch(x, y)
        ref_pred = model.predict(x)

        # Both model and optimizer are Trackables
        checkpoint = tf.train.Checkpoint(model, optimizer=optimizer)
        temp_filepath = os.path.join(self.get_temp_dir(), "tf_ckpt")
        save_path = checkpoint.save(temp_filepath)

        # Keep training the model (predictions now differ)
        model.train_on_batch(x, y)
        pred = model.predict(x)
        self.assertNotAllClose(pred, ref_pred, atol=1e-3)

        # Restore the model and check prediction correctness
        checkpoint.restore(save_path)
        pred = model.predict(x)
        self.assertAllClose(pred, ref_pred, atol=1e-5)

-----
# flake8: noqa


import numpy as np

from keras import backend
from keras import ops
from keras import testing
from keras.optimizers.adamw import AdamW


class AdamWTest(testing.TestCase):
    def test_config(self):
        optimizer = AdamW(
            learning_rate=0.5,
            weight_decay=0.008,
            beta_1=0.5,
            beta_2=0.67,
            epsilon=1e-5,
            amsgrad=True,
        )
        self.run_class_serialization_test(optimizer)

    def test_single_step(self):
        optimizer = AdamW(learning_rate=0.5)
        grads = ops.array([1.0, 6.0, 7.0, 2.0])
        vars = backend.Variable([1.0, 2.0, 3.0, 4.0])
        optimizer.apply_gradients(zip([grads], [vars]))
        self.assertAllClose(
            vars, [0.4980, 1.4960, 2.494, 3.492], rtol=1e-4, atol=1e-4
        )

    def test_weight_decay(self):
        grads, var1, var2, var3 = (
            ops.zeros(()),
            backend.Variable(2.0),
            backend.Variable(2.0, name="exclude"),
            backend.Variable(2.0),
        )
        optimizer_1 = AdamW(learning_rate=1.0, weight_decay=0.004)
        optimizer_1.apply_gradients(zip([grads], [var1]))

        optimizer_2 = AdamW(learning_rate=1.0, weight_decay=0.004)
        optimizer_2.exclude_from_weight_decay(var_names=["exclude"])
        optimizer_2.apply_gradients(zip([grads, grads], [var1, var2]))

        optimizer_3 = AdamW(learning_rate=1.0, weight_decay=0.004)
        optimizer_3.exclude_from_weight_decay(var_list=[var3])
        optimizer_3.apply_gradients(zip([grads, grads], [var1, var3]))

        self.assertAlmostEqual(var1.numpy(), 1.9760959, decimal=6)
        self.assertAlmostEqual(var2.numpy(), 2.0, decimal=6)
        self.assertAlmostEqual(var3.numpy(), 2.0, decimal=6)

    def test_correctness_with_golden(self):
        optimizer = AdamW(learning_rate=1.0, weight_decay=0.5, epsilon=2)

        x = backend.Variable(np.ones([10]))
        grads = ops.arange(0.1, 1.1, 0.1)
        first_grads = ops.full((10,), 0.01)

        # fmt: off
        golden = np.array(
            [[0.4998, 0.4998, 0.4998, 0.4998, 0.4998, 0.4998, 0.4998, 0.4998, 0.4998, 0.4998],
            [0.2486, 0.2475, 0.2463, 0.2451, 0.244, 0.2428, 0.2417, 0.2405, 0.2394, 0.2382],
            [0.1223, 0.1198, 0.1174, 0.1149, 0.1124, 0.11, 0.1075, 0.1051, 0.1027, 0.1003],
            [0.0586, 0.0549, 0.0512, 0.0475, 0.0439, 0.0402, 0.0366, 0.033, 0.0294, 0.0258],
            [0.0263, 0.0215, 0.0167, 0.012, 0.0073, 0.0026, -0.0021, -0.0067, -0.0113, -0.0159]]
        )
        # fmt: on

        optimizer.apply_gradients(zip([first_grads], [x]))
        for i in range(5):
            self.assertAllClose(x, golden[i], rtol=5e-4, atol=5e-4)
            optimizer.apply_gradients(zip([grads], [x]))

    def test_clip_norm(self):
        optimizer = AdamW(clipnorm=1)
        grad = [np.array([100.0, 100.0])]
        clipped_grad = optimizer._clip_gradients(grad)
        self.assertAllClose(clipped_grad[0], [2**0.5 / 2, 2**0.5 / 2])

    def test_clip_value(self):
        optimizer = AdamW(clipvalue=1)
        grad = [np.array([100.0, 100.0])]
        clipped_grad = optimizer._clip_gradients(grad)
        self.assertAllClose(clipped_grad[0], [1.0, 1.0])
56-                "Instead, simply set `loss_scale_factor` directly on the "
57-                "`inner_optimizer`."
58-            )
59:        super().__init__(learning_rate=0.0, **kwargs)
60-        self.inner_optimizer = inner_optimizer
61-        self.initial_scale = initial_scale
62-        self.dynamic_growth_steps = dynamic_growth_steps
63-
64-    @tracking.no_automatic_dependency_tracking
65-    def build(self, var_list):
66-        self.step_counter = self.add_variable(
67-            shape=(),
68-            dtype="int",
69-            initializer=initializers.Zeros(),
70-            name="step_counter",
71-        )
--
253-        return ops.all(ops.convert_to_tensor(finite_grads))
254-
255-    @property
256:    def learning_rate(self):
257:        return self.inner_optimizer.learning_rate
258-
259:    @learning_rate.setter
260:    def learning_rate(self, learning_rate):
261:        self.inner_optimizer.learning_rate = learning_rate
262-
263-    def scale_loss(self, loss):
264-        scale = self.dynamic_scale if self.built else self.initial_scale
265-        return loss * scale
266-
267-    def finalize_variable_values(self, var_list):
268-        self.inner_optimizer.finalize_variable_values(var_list)
269-
270-    def get_config(self):
271-        config = super().get_config()
272-        inner_optimizer_config = serialization_lib.serialize_keras_object(
273-            self.inner_optimizer
--
279-                "dynamic_growth_steps": self.dynamic_growth_steps,
280-            }
281-        )
282:        del config["learning_rate"]
283-        return config
284-
285-    @classmethod
286-    def from_config(cls, config, custom_objects=None):
287-        inner_optimizer = serialization_lib.deserialize_keras_object(
288-            config.pop("inner_optimizer"),
289-            custom_objects=custom_objects,
290-        )
291-        return cls(inner_optimizer, **config)
292-
293-
294-LossScaleOptimizer.__doc__ = LossScaleOptimizer.__doc__.replace(
2d40cb20b Adds CategoryEncoding layer, bincount op, and tests (#161)
ff0db1c03 Initialize expected modules and import torch early
0e4bf48c5 Add distribution support for optimizer (#150)
160473c47 Initial draft of the codebase.
ac9aadc47 Clearing existing files
90700cef9 Fix some optimizer issues.
2c2f41fce Currently if optimizer's learning rate is configured as LearningRateSchedule, then during each update step we call LearningRateSchedule for multiple times, which is harmful for performance. Thus, we place the LearningRateSchedule in apply_gradients so that each update round only calls LearningRateSchedule once.
keras/optimizers/base_optimizer.py:760:            learning_rate = learning_rate_schedule.serialize(
keras/optimizers/schedules/learning_rate_schedule.py:26:    optimizer = keras.optimizers.SGD(learning_rate=lr_schedule)
keras/optimizers/schedules/learning_rate_schedule.py:114:    model.compile(optimizer=keras.optimizers.SGD(learning_rate=lr_schedule),
keras/optimizers/schedules/learning_rate_schedule.py:206:    learning_rate = learning_rate_fn(step)
keras/optimizers/schedules/learning_rate_schedule.py:359:                      learning_rate=learning_rate_fn),
keras/optimizers/schedules/learning_rate_schedule.py:501:                      learning_rate=learning_rate_fn),
keras/optimizers/schedules/learning_rate_schedule_test.py:27:            learning_rate=schedules.ExponentialDecay(
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'torch'

~~~

**Solver note**

~~~
All optimizers share the faulty learning-rate getter, and one-argument `beta_1`/`beta_2` callables must keep working, so I'm writing tests for that first.


~~~

#### 9. edit

~~~
{
 "path": "keras/optimizers/optimizer_test.py",
 "old": "    @pytest.mark.skipif(backend.backend() != \"tensorflow\", reason=\"Requires TF\")\n    def test_tf_checkpointing(self):",
 "new": "    @parameterized.parameters(ALL_OPTIMIZERS)\n    def test_callable_learning_rate(self, name):\n        cls = getattr(optimizers, name)\n        grads = backend.convert_to_tensor([[1.0, 2.0], [3.0, 4.0]])\n        results = []\n        for learning_rate in (0.01, lambda: 0.01, lambda step: 0.01):\n            v = backend.Variable([[1.0, 2.0], [3.0, 4.0]])\n            optimizer = cls(learning_rate=learning_rate, weight_decay=0.1)\n            self.assertAllClose(optimizer.learning_rate, 0.01)\n            for _ in range(3):\n                optimizer.apply_gradients([(grads, v)])\n            self.assertAllClose(optimizer.iterations, 3)\n            results.append(backend.convert_to_numpy(v))\n        self.assertNotAllClose(results[0], [[1.0, 2.0], [3.0, 4.0]])\n        self.assertAllClose(results[1], results[0])\n        self.assertAllClose(results[2], results[0])\n\n    def test_callable_learning_rate_is_reevaluated(self):\n        state = {\"lr\": 1.0}\n        v = backend.Variable([5.0])\n        grads = backend.convert_to_tensor([1.0])\n        optimizer = optimizers.SGD(learning_rate=lambda: state[\"lr\"])\n        optimizer.apply_gradients([(grads, v)])\n        self.assertAllClose(v, [4.0])\n        state[\"lr\"] = 2.0\n        optimizer.apply_gradients([(grads, v)])\n        self.assertAllClose(v, [2.0])\n\n    def test_callable_learning_rate_receives_iterations(self):\n        def with_default(step=100):\n            return step + 1\n\n        for learning_rate in (lambda step: step + 1, with_default):\n            v = backend.Variable([5.0])\n            grads = backend.convert_to_tensor([1.0])\n            optimizer = optimizers.SGD(learning_rate=learning_rate)\n            optimizer.apply_gradients([(grads, v)])\n            self.assertAllClose(v, [4.0])\n            optimizer.apply_gradients([(grads, v)])\n            self.assertAllClose(v, [2.0])\n\n    def test_callable_learning_rate_error_is_propagated(self):\n        def learning_rate():\n            raise TypeError(\"user error\")\n\n        optimizer = optimizers.SGD(learning_rate=learning_rate)\n        with self.assertRaisesRegex(TypeError, \"user error\"):\n            optimizer.learning_rate\n\n    def test_set_callable_learning_rate(self):\n        optimizer = optimizers.SGD(learning_rate=1.0)\n        optimizer.learning_rate = lambda: 0.5\n        self.assertAllClose(optimizer.learning_rate, 0.5)\n\n        optimizer = optimizers.LossScaleOptimizer(\n            optimizers.SGD(learning_rate=lambda: 0.25)\n        )\n        self.assertAllClose(optimizer.learning_rate, 0.25)\n\n    @pytest.mark.skipif(backend.backend() != \"tensorflow\", reason=\"Requires TF\")\n    def test_tf_function_learning_rate(self):\n        import tensorflow as tf\n\n        optimizer = optimizers.SGD(learning_rate=tf.function(lambda: 0.5))\n        self.assertAllClose(optimizer.learning_rate, 0.5)\n        optimizer = optimizers.SGD(\n            learning_rate=tf.function(lambda step: step + 1)\n        )\n        self.assertAllClose(optimizer.learning_rate, 1)\n\n    @pytest.mark.requires_trainable_backend\n    def test_callable_learning_rate_with_model_fit(self):\n        x, y = np.ones((2, 1)), np.zeros((2, 1))\n        weights = []\n        for learning_rate in (0.1, lambda: 0.1):\n            model = models.Sequential(\n                [layers.Dense(1, kernel_initializer=\"ones\", use_bias=False)]\n            )\n            model.compile(\n                loss=\"mse\", optimizer=optimizers.AdamW(learning_rate)\n            )\n            model.fit(x, y, batch_size=1, epochs=2)\n            weights.append(model.get_weights()[0])\n        self.assertAllClose(weights[0], weights[1])\n\n    @parameterized.parameters(\"Adam\", \"AdamW\", \"Nadam\", \"Lion\")\n    def test_callable_betas(self, name):\n        cls = getattr(optimizers, name)\n        grads_list = [[0.1, -0.2], [-0.3, 0.1], [0.05, 0.4]]\n        results = []\n        for beta_1, beta_2 in ((0.8, 0.9), (lambda: 0.8, lambda: 0.9)):\n            v = backend.Variable([1.0, 2.0])\n            optimizer = cls(learning_rate=0.1, beta_1=beta_1, beta_2=beta_2)\n            for grads in grads_list:\n                grads = backend.convert_to_tensor(grads)\n                optimizer.apply_gradients([(grads, v)])\n            results.append(backend.convert_to_numpy(v))\n        self.assertNotAllClose(results[0], [1.0, 2.0])\n        self.assertAllClose(results[1], results[0])\n\n    @parameterized.parameters(\"Adam\", \"AdamW\", \"Nadam\", \"Lion\")\n    def test_callable_hyperparameters_config(self, name):\n        cls = getattr(optimizers, name)\n        optimizer = cls(\n            learning_rate=constant_hyperparameter,\n            beta_1=constant_hyperparameter,\n            beta_2=constant_hyperparameter,\n        )\n        custom_objects = {\"constant_hyperparameter\": constant_hyperparameter}\n        config = json.loads(json.dumps(optimizers.serialize(optimizer)))\n        restored = optimizers.deserialize(config, custom_objects=custom_objects)\n        self.assertIs(restored._learning_rate, constant_hyperparameter)\n        self.assertIs(restored.beta_1, constant_hyperparameter)\n        self.assertIs(restored.beta_2, constant_hyperparameter)\n\n    @pytest.mark.skipif(backend.backend() != \"tensorflow\", reason=\"Requires TF\")\n    def test_tf_checkpointing(self):"
}
~~~

**Result 9**

~~~
Edited keras/optimizers/optimizer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "keras/optimizers/optimizer_test.py",
 "old": "import os\n\nimport numpy as np\nimport pytest\n",
 "new": "import json\nimport os\n\nimport numpy as np\nimport pytest\nfrom absl.testing import parameterized\n"
}
~~~

**Result 10**

~~~
Edited keras/optimizers/optimizer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "keras/optimizers/optimizer_test.py",
 "old": "class OptimizerTest(testing.TestCase):",
 "new": "ALL_OPTIMIZERS = (\n    \"Adadelta\",\n    \"Adafactor\",\n    \"Adagrad\",\n    \"Adam\",\n    \"AdamW\",\n    \"Adamax\",\n    \"Ftrl\",\n    \"Lion\",\n    \"Nadam\",\n    \"RMSprop\",\n    \"SGD\",\n)\n\n\ndef constant_hyperparameter():\n    return 0.5\n\n\nclass OptimizerTest(testing.TestCase, parameterized.TestCase):"
}
~~~

**Result 11**

~~~
Edited keras/optimizers/optimizer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "keras/optimizers/adamw_test.py",
 "old": "    def test_weight_decay(self):",
 "new": "    def test_callable_learning_rate(self):\n        # Reference values computed as in the NumPy AdamW update.\n        lr, beta_1, beta_2, eps, wd = 0.01, 0.9, 0.999, 1e-7, 0.1\n        for amsgrad in (False, True):\n            optimizer = AdamW(\n                learning_rate=lambda: lr, weight_decay=wd, amsgrad=amsgrad\n            )\n            expected = [np.array([1.0, 2.0]), np.array([3.0, 4.0])]\n            grads = [np.array([0.1, 0.1]), np.array([0.01, 0.01])]\n            m, v = [0.0, 0.0], [0.0, 0.0]\n            vars = [backend.Variable(x, dtype=\"float32\") for x in expected]\n            for t in range(1, 4):\n                optimizer.apply_gradients(\n                    zip([ops.array(g, dtype=\"float32\") for g in grads], vars)\n                )\n                lr_t = lr * np.sqrt(1 - beta_2**t) / (1 - beta_1**t)\n                for i, g in enumerate(grads):\n                    m[i] = beta_1 * m[i] + (1 - beta_1) * g\n                    v[i] = beta_2 * v[i] + (1 - beta_2) * g**2\n                    expected[i] = expected[i] * (1 - wd * lr) - lr_t * m[i] / (\n                        np.sqrt(v[i]) + eps\n                    )\n                    self.assertAllClose(vars[i], expected[i], rtol=1e-5)\n\n    def test_weight_decay(self):"
}
~~~

**Result 12**

~~~
Edited keras/optimizers/adamw_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed && python -m pytest -q keras/optimizers/optimizer_test.py keras/optimizers/adamw_test.py 2>&1 | grep -v Warn | tail -60; python - <<'E' 2>/dev/null
import tensorflow as tf, inspect
print(inspect.signature(tf.function(lambda:1)), inspect.signature(tf.function(lambda s:1)))
E
grep -rn "Argument .learning_rate. should" keras; python -c "import jax" 2>&1 | tail -1
~~~

**Result 13**

~~~
exit code 0, 12.6s
            for t in range(1, 4):
>               optimizer.apply_gradients(
                    zip([ops.array(g, dtype="float32") for g in grads], vars)
                )

keras/optimizers/adamw_test.py:45:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
keras/optimizers/base_optimizer.py:279: in apply_gradients
    self.apply(grads, trainable_variables)
keras/optimizers/base_optimizer.py:337: in apply
    self._apply_weight_decay(trainable_variables)
keras/backend/tensorflow/optimizer.py:108: in _apply_weight_decay
    tf.__internal__.distribute.interim.maybe_merge_call(
/usr/local/lib/python3.9/site-packages/tensorflow/python/distribute/merge_call_interim.py:51: in maybe_merge_call
    return fn(strategy, *args, **kwargs)
keras/backend/tensorflow/optimizer.py:104: in distributed_apply_weight_decay
    distribution.extended.update(
/usr/local/lib/python3.9/site-packages/tensorflow/python/distribute/distribute_lib.py:3005: in update
    return self._update(var, fn, args, kwargs, group)
/usr/local/lib/python3.9/site-packages/tensorflow/python/distribute/distribute_lib.py:4075: in _update
    return self._update_non_slot(var, fn, (var,) + tuple(args), kwargs, group)
/usr/local/lib/python3.9/site-packages/tensorflow/python/distribute/distribute_lib.py:4081: in _update_non_slot
    result = fn(*args, **kwargs)
/usr/local/lib/python3.9/site-packages/tensorflow/python/autograph/impl/api.py:596: in wrapper
    return func(*args, **kwargs)
keras/backend/tensorflow/optimizer.py:97: in weight_decay_fn
    lr = tf.cast(self.learning_rate, variable.dtype)
keras/optimizers/base_optimizer.py:500: in learning_rate
    return self._get_current_learning_rate()
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <keras.optimizers.adamw.AdamW object at 0x7fff7c1085e0>

    def _get_current_learning_rate(self):
        if isinstance(
            self._learning_rate, learning_rate_schedule.LearningRateSchedule
        ):
            return self._learning_rate(self.iterations)
        elif callable(self._learning_rate):
>           return self._learning_rate(self.iterations)
E           TypeError: <lambda>() takes 0 positional arguments but 1 was given

keras/optimizers/base_optimizer.py:570: TypeError
=========================== short test summary info ============================
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_betas0
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_betas1
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_betas2
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_betas3
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_hyperparameters_config0
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_hyperparameters_config1
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_hyperparameters_config2
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_hyperparameters_config3
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_learning_rate0
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_learning_rate_error_is_propagated
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_learning_rate_is_reevaluated
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_callable_learning_rate_with_model_fit
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_set_callable_learning_rate
FAILED keras/optimizers/optimizer_test.py::OptimizerTest::test_tf_function_learning_rate
FAILED keras/optimizers/adamw_test.py::AdamWTest::test_callable_learning_rate
======================== 15 failed, 21 passed in 2.85s =========================
() (s)
keras/optimizers/base_optimizer.py:126:                    "Argument `learning_rate` should be float, or an instance "
/usr/bin/grep: keras/optimizers/__pycache__/base_optimizer.cpython-39.pyc: binary file matches

~~~

**Assistant**

~~~
The failures come from the issue's cause. One mistake in my test: the tuple needs unpacking to parameterize over every optimizer. Now the fix.
~~~

#### 14. edit

~~~
{
 "path": "keras/optimizers/optimizer_test.py",
 "old": "parameters(ALL_OPTIMIZERS)",
 "new": "parameters(*ALL_OPTIMIZERS)"
}
~~~

**Result 14**

~~~
Edited keras/optimizers/optimizer_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "keras/optimizers/base_optimizer.py",
 "old": "        elif callable(self._learning_rate):\n            return self._learning_rate(self.iterations)\n        return self._learning_rate\n",
 "new": "        elif callable(self._learning_rate):\n            # Callables take no arguments, or optionally the current iteration.\n            if _accepts_positional_argument(self._learning_rate):\n                return self._learning_rate(self.iterations)\n            return self._learning_rate()\n        return self._learning_rate\n\n    def _get_hyperparameter_value(self, value):\n        \"\"\"Returns the value of a hyperparameter that may be a callable.\"\"\"\n        return value() if callable(value) else value\n\n    def _serialize_hyperparameter(self, value):\n        \"\"\"Serializes a hyperparameter that may be a callable.\"\"\"\n        if callable(value):\n            return serialization_lib.serialize_keras_object(value)\n        return value\n"
}
~~~

**Result 15**

~~~
Edited keras/optimizers/base_optimizer.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "keras/optimizers/base_optimizer.py",
 "old": "        if \"learning_rate\" in config:\n            if isinstance(config[\"learning_rate\"], dict):\n                config[\"learning_rate\"] = (\n                    serialization_lib.deserialize_keras_object(\n                        config[\"learning_rate\"], custom_objects=custom_objects\n                    )\n                )\n        return cls(**config)",
 "new": "        # These hyperparameters may be serialized schedules or callables.\n        for key in (\"learning_rate\", \"beta_1\", \"beta_2\"):\n            if isinstance(config.get(key), dict):\n                config[key] = serialization_lib.deserialize_keras_object(\n                    config[key], custom_objects=custom_objects\n                )\n        return cls(**config)"
}
~~~

**Result 16**

~~~
Edited keras/optimizers/base_optimizer.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "keras/optimizers/base_optimizer.py",
 "old": "                    \"(that takes in the current iteration value \"\n                    \"and returns the corresponding learning rate value). \"",
 "new": "                    \"(that takes no arguments, or optionally the current \"\n                    \"iteration value, and returns the corresponding learning \"\n                    \"rate value). \""
}
~~~

**Result 17**

~~~
Edited keras/optimizers/base_optimizer.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "keras/optimizers/base_optimizer.py",
 "old": "def global_norm(value_list):",
 "new": "def _accepts_positional_argument(fn):\n    \"\"\"Whether `fn` can be called with a single positional argument.\"\"\"\n    try:\n        inspect.signature(fn).bind(None)\n    except (TypeError, ValueError):\n        # `ValueError` is raised when no signature is available.\n        return False\n    return True\n\n\ndef global_norm(value_list):"
}
~~~

**Result 18**

~~~
Edited keras/optimizers/base_optimizer.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "keras/optimizers/base_optimizer.py",
 "old": "import re\nimport warnings",
 "new": "import inspect\nimport re\nimport warnings"
}
~~~

**Result 19**

~~~
Edited keras/optimizers/base_optimizer.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "keras/optimizers/adam.py",
 "old": "        beta_1_power = ops.power(\n            ops.cast(self.beta_1, variable.dtype), local_step\n        )\n        beta_2_power = ops.power(\n            ops.cast(self.beta_2, variable.dtype), local_step\n        )\n",
 "new": "        beta_1 = self._get_hyperparameter_value(self.beta_1)\n        beta_2 = self._get_hyperparameter_value(self.beta_2)\n        beta_1_power = ops.power(ops.cast(beta_1, variable.dtype), local_step)\n        beta_2_power = ops.power(ops.cast(beta_2, variable.dtype), local_step)\n"
}
~~~

**Result 20**

~~~
Edited keras/optimizers/adam.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "keras/optimizers/adam.py",
 "old": "        self.assign_add(\n            m, ops.multiply(ops.subtract(gradient, m), 1 - self.beta_1)\n        )\n        self.assign_add(\n            v,\n            ops.multiply(\n                ops.subtract(ops.square(gradient), v), 1 - self.beta_2\n            ),\n        )",
 "new": "        self.assign_add(m, ops.multiply(ops.subtract(gradient, m), 1 - beta_1))\n        self.assign_add(\n            v,\n            ops.multiply(ops.subtract(ops.square(gradient), v), 1 - beta_2),\n        )"
}
~~~

**Result 21**

~~~
Edited keras/optimizers/adam.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "keras/optimizers/adam.py",
 "old": "                \"beta_1\": self.beta_1,\n                \"beta_2\": self.beta_2,",
 "new": "                \"beta_1\": self._serialize_hyperparameter(self.beta_1),\n                \"beta_2\": self._serialize_hyperparameter(self.beta_2),"
}
~~~

**Result 22**

~~~
Edited keras/optimizers/adam.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "keras/optimizers/nadam.py",
 "old": "                \"beta_1\": self.beta_1,\n                \"beta_2\": self.beta_2,",
 "new": "                \"beta_1\": self._serialize_hyperparameter(self.beta_1),\n                \"beta_2\": self._serialize_hyperparameter(self.beta_2),"
}
~~~

**Result 23**

~~~
Edited keras/optimizers/nadam.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "keras/optimizers/nadam.py",
 "old": "            * self.beta_1\n",
 "new": "            * self._get_hyperparameter_value(self.beta_1)\n"
}
~~~

**Result 24**

~~~
Edited keras/optimizers/nadam.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "keras/optimizers/nadam.py",
 "old": "        beta_1 = ops.cast(self.beta_1, var_dtype)\n        beta_2 = ops.cast(self.beta_2, var_dtype)",
 "new": "        beta_1 = ops.cast(\n            self._get_hyperparameter_value(self.beta_1), var_dtype\n        )\n        beta_2 = ops.cast(\n            self._get_hyperparameter_value(self.beta_2), var_dtype\n        )"
}
~~~

**Result 25**

~~~
Edited keras/optimizers/nadam.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "keras/optimizers/lion.py",
 "old": "        beta_1 = ops.cast(self.beta_1, variable.dtype)\n        beta_2 = ops.cast(self.beta_2, variable.dtype)",
 "new": "        beta_1 = ops.cast(\n            self._get_hyperparameter_value(self.beta_1), variable.dtype\n        )\n        beta_2 = ops.cast(\n            self._get_hyperparameter_value(self.beta_2), variable.dtype\n        )"
}
~~~

**Result 26**

~~~
Edited keras/optimizers/lion.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "keras/optimizers/lion.py",
 "old": "                \"beta_1\": self.beta_1,\n                \"beta_2\": self.beta_2,",
 "new": "                \"beta_1\": self._serialize_hyperparameter(self.beta_1),\n                \"beta_2\": self._serialize_hyperparameter(self.beta_2),"
}
~~~

**Result 27**

~~~
Edited keras/optimizers/lion.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "keras/optimizers/lion.py",
 "old": "        if beta_1 <= 0 or beta_1 > 1:",
 "new": "        beta_1 = self._get_hyperparameter_value(beta_1)\n        if beta_1 <= 0 or beta_1 > 1:"
}
~~~

**Result 28**

~~~
Edited keras/optimizers/lion.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_adam.py",
 "old": "        beta_1_power = ops.power(ops.cast(self.beta_1, dtype), local_step)\n        beta_2_power = ops.power(ops.cast(self.beta_2, dtype), local_step)",
 "new": "        beta_1 = self._get_hyperparameter_value(self.beta_1)\n        beta_2 = self._get_hyperparameter_value(self.beta_2)\n        beta_1_power = ops.power(ops.cast(beta_1, dtype), local_step)\n        beta_2_power = ops.power(ops.cast(beta_2, dtype), local_step)"
}
~~~

**Result 29**

~~~
Edited keras/backend/torch/optimizers/torch_adam.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_adam.py",
 "old": "        torch._foreach_mul_(m_list, self.beta_1)\n        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)\n\n        torch._foreach_mul_(v_list, self.beta_2)\n        torch._foreach_add_(\n            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2\n        )",
 "new": "        torch._foreach_mul_(m_list, beta_1)\n        torch._foreach_add_(m_list, grads, alpha=1 - beta_1)\n\n        torch._foreach_mul_(v_list, beta_2)\n        torch._foreach_add_(\n            v_list, torch._foreach_mul(grads, grads), alpha=1 - beta_2\n        )"
}
~~~

**Result 30**

~~~
Edited keras/backend/torch/optimizers/torch_adam.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_nadam.py",
 "old": "        beta_1 = ops.cast(self.beta_1, dtype)\n        beta_2 = ops.cast(self.beta_2, dtype)\n        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))\n        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))\n        u_product_t = self._u_product.value * u_t\n        u_product_t_1 = u_product_t * u_t_1\n        beta_2_power = ops.power(beta_2, local_step)",
 "new": "        beta_1 = self._get_hyperparameter_value(self.beta_1)\n        beta_2 = self._get_hyperparameter_value(self.beta_2)\n        beta_1_t = ops.cast(beta_1, dtype)\n        u_t = beta_1_t * (1.0 - 0.5 * (ops.power(decay, local_step)))\n        u_t_1 = beta_1_t * (1.0 - 0.5 * (ops.power(decay, next_step)))\n        u_product_t = self._u_product.value * u_t\n        u_product_t_1 = u_product_t * u_t_1\n        beta_2_power = ops.power(ops.cast(beta_2, dtype), local_step)"
}
~~~

**Result 31**

~~~
Edited keras/backend/torch/optimizers/torch_nadam.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_nadam.py",
 "old": "        torch._foreach_mul_(m_list, self.beta_1)\n        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)\n\n        torch._foreach_mul_(v_list, self.beta_2)\n        torch._foreach_add_(\n            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2\n        )",
 "new": "        torch._foreach_mul_(m_list, beta_1)\n        torch._foreach_add_(m_list, grads, alpha=1 - beta_1)\n\n        torch._foreach_mul_(v_list, beta_2)\n        torch._foreach_add_(\n            v_list, torch._foreach_mul(grads, grads), alpha=1 - beta_2\n        )"
}
~~~

**Result 32**

~~~
Edited keras/backend/torch/optimizers/torch_nadam.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_lion.py",
 "old": "        c_t = torch._foreach_mul(m_list, self.beta_1)\n        torch._foreach_add_(c_t, grads, alpha=1 - self.beta_1)",
 "new": "        beta_1 = self._get_hyperparameter_value(self.beta_1)\n        beta_2 = self._get_hyperparameter_value(self.beta_2)\n\n        c_t = torch._foreach_mul(m_list, beta_1)\n        torch._foreach_add_(c_t, grads, alpha=1 - beta_1)"
}
~~~

**Result 33**

~~~
Edited keras/backend/torch/optimizers/torch_lion.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "keras/backend/torch/optimizers/torch_lion.py",
 "old": "        torch._foreach_mul_(m_list, self.beta_2)\n        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_2)",
 "new": "        torch._foreach_mul_(m_list, beta_2)\n        torch._foreach_add_(m_list, grads, alpha=1 - beta_2)"
}
~~~

**Result 34**

~~~
Edited keras/backend/torch/optimizers/torch_lion.py (1 replacement(s)).
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed && T=\"keras/optimizers keras/callbacks keras/trainers keras/saving keras/backend/tensorflow keras/models\"; for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q $T 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed|failed\" | sort | uniq -c| tail -25; done; python -m py_compile keras/backend/torch/optimizers/torch_{adam,nadam,lion}.py; git status --short; (black --check keras/optimizers keras/backend/torch/optimizers; ruff check keras/optimizers || flake8 keras/optimizers) 2>&1 | tail; git diff -- keras/optimizers/base_optimizer.py keras/backend/torch",
 "timeout_s": 1500
}
~~~

**Result 35**

~~~
exit code 0, 15.7s
== tensorflow
      1 E   ModuleNotFoundError: No module named 'pandas'
      4 E   ModuleNotFoundError: No module named 'torch'
      1 ERROR keras/trainers/data_adapters/array_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/generator_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/py_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/tf_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/torch_data_loader_adapter_test.py
== jax
      1 E   ModuleNotFoundError: No module named 'pandas'
      4 E   ModuleNotFoundError: No module named 'torch'
      1 ERROR keras/trainers/data_adapters/array_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/generator_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/py_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/tf_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/torch_data_loader_adapter_test.py
== numpy
      1 E   ModuleNotFoundError: No module named 'pandas'
      4 E   ModuleNotFoundError: No module named 'torch'
      1 ERROR keras/trainers/data_adapters/array_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/generator_data_adapter_test.py
      1 ERROR keras/trainers/data_adapters/py_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/tf_dataset_adapter_test.py
      1 ERROR keras/trainers/data_adapters/torch_data_loader_adapter_test.py
 M keras/backend/torch/optimizers/torch_adam.py
 M keras/backend/torch/optimizers/torch_lion.py
 M keras/backend/torch/optimizers/torch_nadam.py
 M keras/optimizers/adam.py
 M keras/optimizers/adamw_test.py
 M keras/optimizers/base_optimizer.py
 M keras/optimizers/lion.py
 M keras/optimizers/nadam.py
 M keras/optimizers/optimizer_test.py
/usr/bin/bash: line 1: black: command not found
/usr/bin/bash: line 1: ruff: command not found
/usr/bin/bash: line 1: flake8: command not found
diff --git a/keras/backend/torch/optimizers/torch_adam.py b/keras/backend/torch/optimizers/torch_adam.py
index 7819a0396..49190f9f3 100644
--- a/keras/backend/torch/optimizers/torch_adam.py
+++ b/keras/backend/torch/optimizers/torch_adam.py
@@ -19,8 +19,10 @@ class Adam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Adam):
         lr = ops.cast(learning_rate, dtype)
         local_step = ops.cast(self.iterations + 1, dtype)

-        beta_1_power = ops.power(ops.cast(self.beta_1, dtype), local_step)
-        beta_2_power = ops.power(ops.cast(self.beta_2, dtype), local_step)
+        beta_1 = self._get_hyperparameter_value(self.beta_1)
+        beta_2 = self._get_hyperparameter_value(self.beta_2)
+        beta_1_power = ops.power(ops.cast(beta_1, dtype), local_step)
+        beta_2_power = ops.power(ops.cast(beta_2, dtype), local_step)
         alpha = lr * ops.sqrt(1 - beta_2_power) / (1 - beta_1_power)

         m_list = [
@@ -32,12 +34,12 @@ class Adam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Adam):
             for variable in keras_variables
         ]

-        torch._foreach_mul_(m_list, self.beta_1)
-        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)
+        torch._foreach_mul_(m_list, beta_1)
+        torch._foreach_add_(m_list, grads, alpha=1 - beta_1)

-        torch._foreach_mul_(v_list, self.beta_2)
+        torch._foreach_mul_(v_list, beta_2)
         torch._foreach_add_(
-            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2
+            v_list, torch._foreach_mul(grads, grads), alpha=1 - beta_2
         )

         if self.amsgrad:
diff --git a/keras/backend/torch/optimizers/torch_lion.py b/keras/backend/torch/optimizers/torch_lion.py
index 9bb58d6fe..74b0952d5 100644
--- a/keras/backend/torch/optimizers/torch_lion.py
+++ b/keras/backend/torch/optimizers/torch_lion.py
@@ -23,8 +23,11 @@ class Lion(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Lion):
             for variable in keras_variables
         ]

-        c_t = torch._foreach_mul(m_list, self.beta_1)
-        torch._foreach_add_(c_t, grads, alpha=1 - self.beta_1)
+        beta_1 = self._get_hyperparameter_value(self.beta_1)
+        beta_2 = self._get_hyperparameter_value(self.beta_2)
+
+        c_t = torch._foreach_mul(m_list, beta_1)
+        torch._foreach_add_(c_t, grads, alpha=1 - beta_1)
         c_t = [c.sign() for c in c_t]

         torch._foreach_add_(
@@ -33,5 +36,5 @@ class Lion(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Lion):
             alpha=-1,
         )

-        torch._foreach_mul_(m_list, self.beta_2)
-        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_2)
+        torch._foreach_mul_(m_list, beta_2)
+        torch._foreach_add_(m_list, grads, alpha=1 - beta_2)
diff --git a/keras/backend/torch/optimizers/torch_nadam.py b/keras/backend/torch/optimizers/torch_nadam.py
index 08b73bb0c..1f6e27f85 100644
--- a/keras/backend/torch/optimizers/torch_nadam.py
+++ b/keras/backend/torch/optimizers/torch_nadam.py
@@ -22,13 +22,14 @@ class Nadam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Nadam):
         local_step = ops.cast(self.iterations + 1, dtype)
         next_step = ops.cast(self.iterations + 2, dtype)
         decay = ops.cast(0.96, dtype)
-        beta_1 = ops.cast(self.beta_1, dtype)
-        beta_2 = ops.cast(self.beta_2, dtype)
-        u_t = beta_1 * (1.0 - 0.5 * (ops.power(decay, local_step)))
-        u_t_1 = beta_1 * (1.0 - 0.5 * (ops.power(decay, next_step)))
+        beta_1 = self._get_hyperparameter_value(self.beta_1)
+        beta_2 = self._get_hyperparameter_value(self.beta_2)
+        beta_1_t = ops.cast(beta_1, dtype)
+        u_t = beta_1_t * (1.0 - 0.5 * (ops.power(decay, local_step)))
+        u_t_1 = beta_1_t * (1.0 - 0.5 * (ops.power(decay, next_step)))
         u_product_t = self._u_product.value * u_t
         u_product_t_1 = u_product_t * u_t_1
-        beta_2_power = ops.power(beta_2, local_step)
+        beta_2_power = ops.power(ops.cast(beta_2, dtype), local_step)

         self._u_product.assign(u_product_t)

@@ -41,12 +42,12 @@ class Nadam(torch_parallel_optimizer.TorchParallelOptimizer, optimizers.Nadam):
             for variable in keras_variables
         ]

-        torch._foreach_mul_(m_list, self.beta_1)
-        torch._foreach_add_(m_list, grads, alpha=1 - self.beta_1)
+        torch._foreach_mul_(m_list, beta_1)
+        torch._foreach_add_(m_list, grads, alpha=1 - beta_1)

-        torch._foreach_mul_(v_list, self.beta_2)
+        torch._foreach_mul_(v_list, beta_2)
         torch._foreach_add_(
-            v_list, torch._foreach_mul(grads, grads), alpha=1 - self.beta_2
+            v_list, torch._foreach_mul(grads, grads), alpha=1 - beta_2
         )

         m_hat_list = torch._foreach_add(
diff --git a/keras/optimizers/base_optimizer.py b/keras/optimizers/base_optimizer.py
index e18f3c1de..1d68d4491 100644
--- a/keras/optimizers/base_optimizer.py
+++ b/keras/optimizers/base_optimizer.py
@@ -1,3 +1,4 @@
+import inspect
 import re
 import warnings

@@ -125,8 +126,9 @@ class BaseOptimizer:
                 raise ValueError(
                     "Argument `learning_rate` should be float, or an instance "
                     "of LearningRateSchedule, or a callable "
-                    "(that takes in the current iteration value "
-                    "and returns the corresponding learning rate value). "
+                    "(that takes no arguments, or optionally the current "
+                    "iteration value, and returns the corresponding learning "
+                    "rate value). "
                     f"Received instead: learning_rate={learning_rate}"
                 )
             with backend.name_scope(self.name, caller=self):
@@ -567,9 +569,22 @@ class BaseOptimizer:
         ):
             return self._learning_rate(self.iterations)
         elif callable(self._learning_rate):
-            return self._learning_rate(self.iterations)
+            # Callables take no arguments, or optionally the current iteration.
+            if _accepts_positional_argument(self._learning_rate):
+                return self._learning_rate(self.iterations)
+            return self._learning_rate()
         return self._learning_rate

+    def _get_hyperparameter_value(self, value):
+        """Returns the value of a hyperparameter that may be a callable."""
+        return value() if callable(value) else value
+
+    def _serialize_hyperparameter(self, value):
+        """Serializes a hyperparameter that may be a callable."""
+        if callable(value):
+            return serialization_lib.serialize_keras_object(value)
+        return value
+
     def _filter_empty_gradients(self, grads, vars):
         filtered_grads = list(grads)
         filtered_vars = list(vars)
@@ -799,12 +814,11 @@ class BaseOptimizer:
         Returns:
             An optimizer instance.
         """
-        if "learning_rate" in config:
-            if isinstance(config["learning_rate"], dict):
-                config["learning_rate"] = (
-                    serialization_lib.deserialize_keras_object(
-                        config["learning_rate"], custom_objects=custom_objects
-                    )
+        # These hyperparameters may be serialized schedules or callables.
+        for key in ("learning_rate", "beta_1", "beta_2"):
+            if isinstance(config.get(key), dict):
+                config[key] = serialization_lib.deserialize_keras_object(
+                    config[key], custom_objects=custom_objects
                 )
         return cls(**config)

@@ -882,6 +896,16 @@ base_optimizer_keyword_args = """name: String. The name to use
 """


+def _accepts_positional_argument(fn):
+    """Whether `fn` can be called with a single positional argument."""
+    try:
+        inspect.signature(fn).bind(None)
+    except (TypeError, ValueError):
+        # `ValueError` is raised when no signature is available.
+        return False
+    return True
+
+
 def global_norm(value_list):
     """Computes the global norm of multiple tensors."""
     squared_norms = [

~~~

**Assistant**

~~~
`torch` and `pandas` aren't installed here, so test collection stopped before anything ran. I'll rerun without those modules.
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed && T=\"keras/optimizers keras/callbacks keras/trainers keras/saving keras/backend/tensorflow keras/models\"; for b in tensorflow jax numpy; do echo \"== $b\"; KERAS_BACKEND=$b python -m pytest -q $T --ignore=keras/trainers/data_adapters 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed|failed\" | sort | uniq -c| tail -25; done; git status --short",
 "timeout_s": 2400
}
~~~

**Result 36**

~~~
exit code 0, 158.5s
== tensorflow
      1 ============= 9 failed, 507 passed, 11 skipped in 80.50s (0:01:20) =============
      9 E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
      1 FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
      1 FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
      1 FAILED keras/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
      1 FAILED keras/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_with_tf_distribute
== jax
      1 ================== 8 failed, 478 passed, 41 skipped in 58.82s ==================
      8 E           AttributeError: `np.Inf` was removed in the NumPy 2.0 release. Use `np.inf` instead.
      1 FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_loading
      1 FAILED keras/callbacks/model_checkpoint_test.py::ModelCheckpointTest::test_model_checkpoint_options
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_cooldown
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_honors_min_lr
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_reduces_lr_with_model_fit
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_throws_when_optimizer_has_schedule
      1 FAILED keras/callbacks/reduce_lr_on_plateau_test.py::ReduceLROnPlateauTest::test_verbose_logging
      1 FAILED keras/callbacks/swap_ema_weights_test.py::SwapEMAWeightsTest::test_swap_ema_weights_on_epoch
== numpy
      1 ======================= 246 passed, 281 skipped in 3.54s =======================
 M keras/backend/torch/optimizers/torch_adam.py
 M keras/backend/torch/optimizers/torch_lion.py
 M keras/backend/torch/optimizers/torch_nadam.py
 M keras/optimizers/adam.py
 M keras/optimizers/adamw_test.py
 M keras/optimizers/base_optimizer.py
 M keras/optimizers/lion.py
 M keras/optimizers/nadam.py
 M keras/optimizers/optimizer_test.py

~~~

**Assistant**

~~~
The example from the issue now works: `AdamW(learning_rate=lambda: 0.01)` trains and matches the issue's NumPy reference, with and without `amsgrad`.

**Cause:** every optimizer documents `learning_rate` as "a callable that takes no arguments". The shared base class always passed it the current iteration, so a zero-argument lambda raised a `TypeError`. This affected all optimizers, not just AdamW.

**Changes**
- **Learning rate (`base_optimizer.py`):** callables that take no arguments now work in every optimizer. Callables that accept the iteration still receive it, because that already worked and the constructor's error message described it. I updated that message to cover both forms.
- **`beta_1` / `beta_2`:** Adam, AdamW, Nadam and Lion also document these as possible callables, but passing one failed. They now work, including saving to and loading from a config. The issue's script doesn't actually pass its beta callables to the optimizer, so this goes a little beyond the reported error.
- **Torch versions:** I made the same beta changes in the Torch versions of Adam, Nadam and Lion.

**Tests:** I added tests for all 11 optimizers, covering:
- zero- and one-argument callables
- `tf.function` learning rates
- `fit()`
- callable betas
- config round trips

They pass on TensorFlow and JAX, and on NumPy where they apply (the `fit()` and `tf.function` tests don't run there).

In the wider run (optimizers, callbacks, trainers, saving, models), 9 callback tests fail on TensorFlow and 8 on JAX. All of them fail because `np.Inf` was removed in NumPy 2.0, which this change doesn't touch.

**Not tested**
- PyTorch isn't installed here, so the Torch changes are only checked for syntax. Run the optimizer tests with `KERAS_BACKEND=torch` before merging.
- I skipped the `keras/trainers/data_adapters` tests because they need `torch` or `pandas`.
~~~

Session completed.
