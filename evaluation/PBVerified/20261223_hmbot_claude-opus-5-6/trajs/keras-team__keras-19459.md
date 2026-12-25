# keras-team__keras-19459

Local evaluation result: unresolved.

Submitted patch SHA-256: `1de89531f88438b3d25d1b5fd333ab83013d06ada8c1f52f9b082b238bf0a437`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls keras/layers/regularization keras/src/layers/regularization 2>/dev/null; D=$(dirname $(git ls-files | grep regularization/gaussian_dropout.py)); cat $D/gaussian_dropout.py $D/gaussian_noise.py $D/alpha_dropout.py $D/dropout.py $D/spatial_dropout.py; cat $D/gaussian_dropout_test.py $D/gaussian_noise_test.py $D/alpha_dropout_test.py $D/dropout_test.py; cat ~/.keras/keras.json; python -c 'import keras; print(keras.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "random\.(normal|uniform|truncated_normal|dropout|randint|gamma|beta|binomial|categorical|shuffle)\(" --include=*.py keras | grep -v _test.py | grep -v "np.random\|tf.random\|torch.random"; git log --oneline -i --grep="dtype\|mixed" | head -30; grep -rn "mixed_\|bfloat16" --include=*_test.py keras | head -60
~~~

**Result 1**

~~~
exit code 0, 6.1s
68e0368c6 Fix error msg
5dd801a15 Fix CI
c2733bfa9 Refactor testing logic
keras/layers/regularization:
__init__.py
activity_regularization.py
activity_regularization_test.py
alpha_dropout.py
alpha_dropout_test.py
dropout.py
dropout_test.py
gaussian_dropout.py
gaussian_dropout_test.py
gaussian_noise.py
gaussian_noise_test.py
spatial_dropout.py
spatial_dropout_test.py
import math

from keras import backend
from keras import layers
from keras import ops
from keras.api_export import keras_export


@keras_export("keras.layers.GaussianDropout")
class GaussianDropout(layers.Layer):
    """Apply multiplicative 1-centered Gaussian noise.

    As it is a regularization layer, it is only active at training time.

    Args:
        rate: Float, drop probability (as with `Dropout`).
            The multiplicative noise will have
            standard deviation `sqrt(rate / (1 - rate))`.
        seed: Integer, optional random seed to enable deterministic behavior.

    Call arguments:
        inputs: Input tensor (of any rank).
        training: Python boolean indicating whether the layer should behave in
            training mode (adding dropout) or in inference mode (doing nothing).
    """

    def __init__(self, rate, seed=None, **kwargs):
        super().__init__(**kwargs)
        if not 0 <= rate <= 1:
            raise ValueError(
                f"Invalid value received for argument "
                "`rate`. Expected a float value between 0 and 1. "
                f"Received: rate={rate}"
            )
        self.rate = rate
        self.seed = seed
        self.seed_generator = backend.random.SeedGenerator(seed)
        self.supports_masking = True

    def call(self, inputs, training=False):
        if training and self.rate > 0:
            stddev = math.sqrt(self.rate / (1.0 - self.rate))
            return inputs * backend.random.normal(
                shape=ops.shape(inputs),
                mean=1.0,
                stddev=stddev,
                seed=self.seed_generator,
            )
        return inputs

    def compute_output_shape(self, input_shape):
        return input_shape

    def get_config(self):
        base_config = super().get_config()
        config = {
            "rate": self.rate,
            "seed": self.seed,
        }
        return {**base_config, **config}
from keras import backend
from keras import layers
from keras import ops
from keras.api_export import keras_export


@keras_export("keras.layers.GaussianNoise")
class GaussianNoise(layers.Layer):
    """Apply additive zero-centered Gaussian noise.

    This is useful to mitigate overfitting
    (you could see it as a form of random data augmentation).
    Gaussian Noise (GS) is a natural choice as corruption process
    for real valued inputs.

    As it is a regularization layer, it is only active at training time.

    Args:
        stddev: Float, standard deviation of the noise distribution.
        seed: Integer, optional random seed to enable deterministic behavior.

    Call arguments:
        inputs: Input tensor (of any rank).
        training: Python boolean indicating whether the layer should behave in
            training mode (adding noise) or in inference mode (doing nothing).
    """

    def __init__(self, stddev, seed=None, **kwargs):
        super().__init__(**kwargs)
        if not 0 <= stddev <= 1:
            raise ValueError(
                f"Invalid value received for argument "
                "`stddev`. Expected a float value between 0 and 1. "
                f"Received: stddev={stddev}"
            )
        self.stddev = stddev
        self.seed = seed
        self.seed_generator = backend.random.SeedGenerator(seed)
        self.supports_masking = True

    def call(self, inputs, training=False):
        if training and self.stddev > 0:
            return inputs + backend.random.normal(
                shape=ops.shape(inputs),
                mean=0.0,
                stddev=self.stddev,
                seed=self.seed_generator,
            )
        return inputs

    def compute_output_shape(self, input_shape):
        return input_shape

    def get_config(self):
        base_config = super().get_config()
        config = {
            "stddev": self.stddev,
            "seed": self.seed,
        }
        return {**base_config, **config}
from keras import backend
from keras import ops
from keras.api_export import keras_export
from keras.layers.layer import Layer


@keras_export("keras.layers.AlphaDropout")
class AlphaDropout(Layer):
    """Applies Alpha Dropout to the input.

    Alpha Dropout is a `Dropout` that keeps mean and variance of inputs
    to their original values, in order to ensure the self-normalizing property
    even after this dropout.
    Alpha Dropout fits well to Scaled Exponential Linear Units (SELU) by
    randomly setting activations to the negative saturation value.

    Args:
        rate: Float between 0 and 1. The multiplicative noise will have
            standard deviation `sqrt(rate / (1 - rate))`.
        noise_shape: 1D integer tensor representing the shape of the
            binary alpha dropout mask that will be multiplied with the input.
            For instance, if your inputs have shape
            `(batch_size, timesteps, features)` and
            you want the alpha dropout mask to be the same for all timesteps,
            you can use `noise_shape=(batch_size, 1, features)`.
        seed: A Python integer to use as random seed.

    Call arguments:
        inputs: Input tensor (of any rank).
        training: Python boolean indicating whether the layer should behave in
            training mode (adding alpha dropout) or in inference mode
            (doing nothing).
    """

    def __init__(self, rate, noise_shape=None, seed=None, **kwargs):
        super().__init__(**kwargs)
        if not 0 <= rate <= 1:
            raise ValueError(
                f"Invalid value received for argument "
                "`rate`. Expected a float va
...[8881 characters omitted]...
14](https://arxiv.org/abs/1411.4280)
    """

    def __init__(
        self, rate, data_format=None, seed=None, name=None, dtype=None
    ):
        super().__init__(rate, seed=seed, name=name, dtype=dtype)
        self.data_format = backend.standardize_data_format(data_format)
        self.input_spec = InputSpec(ndim=4)

    def _get_noise_shape(self, inputs):
        input_shape = ops.shape(inputs)
        if self.data_format == "channels_first":
            return (input_shape[0], input_shape[1], 1, 1)
        elif self.data_format == "channels_last":
            return (input_shape[0], 1, 1, input_shape[3])

    def get_config(self):
        base_config = super().get_config()
        config = {
            "data_format": self.data_format,
        }
        return {**base_config, **config}


@keras_export("keras.layers.SpatialDropout3D")
class SpatialDropout3D(BaseSpatialDropout):
    """Spatial 3D version of Dropout.

    This version performs the same function as Dropout, however, it drops
    entire 3D feature maps instead of individual elements. If adjacent voxels
    within feature maps are strongly correlated (as is normally the case in
    early convolution layers) then regular dropout will not regularize the
    activations and will otherwise just result in an effective learning rate
    decrease. In this case, SpatialDropout3D will help promote independence
    between feature maps and should be used instead.

    Args:
        rate: Float between 0 and 1. Fraction of the input units to drop.
        data_format: `"channels_first"` or `"channels_last"`.
            In `"channels_first"` mode, the channels dimension (the depth)
            is at index 1, in `"channels_last"` mode is it at index 4.
            It defaults to the `image_data_format` value found in your
            Keras config file at `~/.keras/keras.json`.
            If you never set it, then it will be `"channels_last"`.

    Call arguments:
        inputs: A 5D tensor.
        training: Python boolean indicating whether the layer
                should behave in training mode (applying dropout)
                or in inference mode (pass-through).

    Input shape:
        5D tensor with shape: `(samples, channels, dim1, dim2, dim3)` if
            data_format='channels_first'
        or 5D tensor with shape: `(samples, dim1, dim2, dim3, channels)` if
            data_format='channels_last'.

    Output shape: Same as input.

    Reference:

    - [Tompson et al., 2014](https://arxiv.org/abs/1411.4280)
    """

    def __init__(
        self, rate, data_format=None, seed=None, name=None, dtype=None
    ):
        super().__init__(rate, seed=seed, name=name, dtype=dtype)
        self.data_format = backend.standardize_data_format(data_format)
        self.input_spec = InputSpec(ndim=5)

    def _get_noise_shape(self, inputs):
        input_shape = ops.shape(inputs)
        if self.data_format == "channels_first":
            return (input_shape[0], input_shape[1], 1, 1, 1)
        elif self.data_format == "channels_last":
            return (input_shape[0], 1, 1, 1, input_shape[4])

    def get_config(self):
        base_config = super().get_config()
        config = {
            "data_format": self.data_format,
        }
        return {**base_config, **config}
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras import testing


class GaussianDropoutTest(testing.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_gaussian_dropout_basics(self):
        self.run_layer_test(
            layers.GaussianDropout,
            init_kwargs={
                "rate": 0.2,
            },
            input_shape=(2, 3),
            expected_output_shape=(2, 3),
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
        )

    def test_gaussian_dropout_correctness(self):
        inputs = np.ones((20, 500))
        layer = layers.GaussianDropout(0.3, seed=1337)
        outputs = layer(inputs, training=True)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(outputs)),
            np.sqrt(0.3 / (1 - 0.3)),
            atol=0.02,
        )
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras import testing


class GaussianNoiseTest(testing.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_gaussian_noise_basics(self):
        self.run_layer_test(
            layers.GaussianNoise,
            init_kwargs={
                "stddev": 0.2,
            },
            input_shape=(2, 3),
            expected_output_shape=(2, 3),
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
        )

    def test_gaussian_noise_correctness(self):
        inputs = np.ones((20, 500))
        layer = layers.GaussianNoise(0.3, seed=1337)
        outputs = layer(inputs, training=True)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(outputs)), 0.3, atol=0.02
        )
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras import testing


class AlphaDropoutTest(testing.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_alpha_dropout_basics(self):
        self.run_layer_test(
            layers.AlphaDropout,
            init_kwargs={
                "rate": 0.2,
            },
            input_shape=(2, 3),
            expected_output_shape=(2, 3),
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
        )

    def test_alpha_dropout_correctness(self):
        inputs = np.ones((20, 500)).astype("float32")
        layer = layers.AlphaDropout(0.3, seed=1337)
        outputs = layer(inputs, training=True)
        self.assertAllClose(
            np.std(backend.convert_to_numpy(outputs)), 1.0, atol=1e-1
        )

    def test_alpha_dropout_partial_noise_shape_dynamic(self):
        inputs = np.ones((20, 5, 10))
        layer = layers.AlphaDropout(0.5, noise_shape=(None, 1, None))
        outputs = layer(inputs, training=True)
        self.assertAllClose(outputs[:, 0, :], outputs[:, 1, :])

    def test_alpha_dropout_partial_noise_shape_static(self):
        inputs = np.ones((20, 5, 10))
        layer = layers.AlphaDropout(0.5, noise_shape=(20, 1, 10))
        outputs = layer(inputs, training=True)
        self.assertAllClose(outputs[:, 0, :], outputs[:, 1, :])

    def test_alpha_dropout_negative_rate(self):
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value received for argument `rate`. "
            "Expected a float value between 0 and 1.",
        ):
            _ = layers.AlphaDropout(rate=-0.5)

    def test_alpha_dropout_rate_greater_than_one(self):
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value received for argument `rate`. "
            "Expected a float value between 0 and 1.",
        ):
            _ = layers.AlphaDropout(rate=1.5)
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras import testing


class DropoutTest(testing.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_dropout_basics(self):
        self.run_layer_test(
            layers.Dropout,
            init_kwargs={
                "rate": 0.2,
            },
            input_shape=(2, 3),
            expected_output_shape=(2, 3),
            expected_num_trainable_weights=0,
            expected_num_non_trainable_weights=0,
            expected_num_seed_generators=1,
            expected_num_losses=0,
            supports_masking=True,
        )

    def test_dropout_rescaling(self):
        inputs = np.ones((20, 500))
        layer = layers.Dropout(0.5, seed=1337)
        outputs = layer(inputs, training=True)
        outputs = backend.convert_to_numpy(outputs)
        self.assertAllClose(np.mean(outputs), 1.0, atol=0.02)
        self.assertAllClose(np.max(outputs), 2.0)

    def test_dropout_partial_noise_shape_dynamic(self):
        inputs = np.ones((20, 5, 10))
        layer = layers.Dropout(0.5, noise_shape=(None, 1, None))
        outputs = layer(inputs, training=True)
        self.assertAllClose(outputs[:, 0, :], outputs[:, 1, :])

    def test_dropout_partial_noise_shape_static(self):
        inputs = np.ones((20, 5, 10))
        layer = layers.Dropout(0.5, noise_shape=(20, 1, 10))
        outputs = layer(inputs, training=True)
        self.assertAllClose(outputs[:, 0, :], outputs[:, 1, :])

    def test_dropout_negative_rate(self):
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value received for argument `rate`. "
            "Expected a float value between 0 and 1.",
        ):
            _ = layers.Dropout(rate=-0.5)

    def test_dropout_rate_greater_than_one(self):
        with self.assertRaisesRegex(
            ValueError,
            "Invalid value received for argument `rate`. "
            "Expected a float value between 0 and 1.",
        ):
            _ = layers.Dropout(rate=1.5)
cat: /root/.keras/keras.json: No such file or directory
2026-12-23 11:21:55.463103: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 11:21:56.437240: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/testbed/keras/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
keras/random/random.py:27:    return backend.random.normal(
keras/random/random.py:72:    return backend.random.categorical(
keras/random/random.py:111:    return backend.random.uniform(
keras/random/random.py:150:    return backend.random.randint(
keras/random/random.py:181:    return backend.random.truncated_normal(
keras/random/random.py:188:    return backend.random.dropout(
keras/random/random.py:210:    return backend.random.shuffle(x, axis=axis, seed=seed)
keras/random/random.py:233:    return backend.random.gamma(shape, alpha=alpha, dtype=dtype, seed=seed)
keras/random/random.py:263:    return backend.random.binomial(
keras/random/random.py:298:    return backend.random.beta(
keras/random/seed_generator.py:15:    In Keras, all RNG-using methods (such as `keras.random.normal()`)
keras/random/seed_generator.py:26:    values = keras.random.normal(shape=(2, 3), seed=seed_gen)
keras/random/seed_generator.py:27:    new_values = keras.random.normal(shape=(2, 3), seed=seed_gen)
keras/random/seed_generator.py:40:                return keras.random.dropout(
keras/random/seed_generator.py:114:            "out = keras.random.normal(shape=(1,), seed=self.seed_generator)\n"
keras/random/seed_generator.py:125:    return python_random.randint(1, int(1e9))
keras/models/model.py:288:        x = keras.random.uniform((10, 3))
keras/utils/dataset_utils.py:72:            seed = random.randint(0, int(1e6))
keras/utils/dataset_utils.py:74:        random.shuffle(dataset_as_list)
keras/trainers/data_adapters/py_dataset_adapter.py:241:                    random.shuffle(order)
keras/trainers/data_adapters/py_dataset_adapter.py:525:            random.shuffle(indices)
keras/initializers/initializer.py:30:            return keras.random.normal(
keras/initializers/random_initializers.py:54:        return random.normal(
keras/initializers/random_initializers.py:114:        return random.truncated_normal(
keras/initializers/random_initializers.py:171:        return random.uniform(
keras/initializers/random_initializers.py:284:            return random.truncated_normal(
keras/initializers/random_initializers.py:289:            return random.normal(
keras/initializers/random_initializers.py:294:            return random.uniform(
keras/initializers/random_initializers.py:691:        a = random.normal(flat_shape, seed=self.seed, dtype=dtype)
keras/layers/regularization/gaussian_noise.py:43:            return inputs + backend.random.normal(
keras/layers/regularization/alpha_dropout.py:60:                ops.random.uniform(noise_shape, seed=self.seed_generator),
keras/layers/regularization/gaussian_dropout.py:43:            return inputs * backend.random.normal(
keras/layers/regularization/spatial_dropout.py:14:            return backend.random.dropout(
keras/layers/regularization/dropout.py:59:            return backend.random.dropout(
keras/layers/rnn/dropout_rnn_cell.py:27:            self._dropout_mask = backend.random.dropout(
keras/layers/rnn/dropout_rnn_cell.py:37:            self._recurrent_dropout_mask = backend.random.dropout(
keras/layers/preprocessing/random_translation.py:182:        height_translate = self.backend.random.uniform(
keras/layers/preprocessing/random_translation.py:189:        width_translate = self.backend.random.uniform(
keras/layers/preprocessing/random_flip.py:62:                self.backend.random.uniform(
keras/layers/preprocessing/random_flip.py:71:                self.backend.random.uniform(
keras/layers/preprocessing/random_contrast.py:65:            factor = self.backend.random.uniform(
keras/layers/preprocessing/audio_preprocessing.py:39:    >>> layer(keras.random.uniform(shape=(16000,))).shape
keras/layers/preprocessing/audio_preprocessing.py:48:    >>> layer(keras.random.uniform(shape=(2, 16000))).shape
keras/layers/preprocessing/random_zoom.py:189:        height_zoom = self.backend.random.uniform(
keras/layers/preprocessing/random_zoom.py:196:            width_zoom = self.backend.random.uniform(
keras/layers/preprocessing/random_crop.py:87:                self.backend.random.uniform(
keras/layers/preprocessing/random_crop.py:96:                self.backend.random.uniform(
keras/layers/preprocessing/random_rotation.py:186:        angle = self.backend.random.uniform(
keras/layers/preprocessing/random_brightness.py:141:        rgb_delta = self.backend.random.uniform(
keras/layers/attention/attention.py:179:            weights = backend.random.dropout(
keras/applications/convnext.py:166:            random_tensor = keep_prob + random.uniform(shape, 0, 1)
keras/saving/saving_api.py:39:    x = keras.random.uniform((10, 3))
keras/testing/test_case.py:627:                random.uniform(shape, dtype="float32") * 3, dtype=dt
keras/legacy/preprocessing/sequence.py:301:        random.shuffle(words)
keras/legacy/preprocessing/sequence.py:304:            [words[i % len(words)], random.randint(1, vocabulary_size - 1)]
keras/legacy/preprocessing/sequence.py:314:            seed = random.randint(0, 10e6)
keras/legacy/preprocessing/sequence.py:316:        random.shuffle(couples)
keras/legacy/preprocessing/sequence.py:318:        random.shuffle(labels)
keras/legacy/layers.py:39:                backend.random.uniform(noise_shape),
keras/legacy/layers.py:101:            height_factor = backend.random.uniform(
keras/legacy/layers.py:176:            width_factor = backend.random.uniform(
keras/backend/jax/random.py:19:    sample = jax.random.normal(seed, shape=shape, dtype=dtype)
keras/backend/jax/random.py:26:    return jax.random.uniform(
keras/backend/jax/random.py:36:    output = jax.random.categorical(
keras/backend/jax/random.py:44:    return jax.random.randint(
keras/backend/jax/random.py:52:    sample = jax.random.truncated_normal(
keras/backend/jax/random.py:92:    return jax.random.gamma(seed, alpha, shape=shape, dtype=dtype)
keras/backend/jax/random.py:101:    sample = jax.random.binomial(
keras/backend/jax/random.py:113:    sample = jax.random.beta(
97b082dfe Refactor dtypes and add float8_* dtypes (#19401)
c9a1073d8 Fix `DTypePolicy` serialization (#19387)
f02247666 add `dtype=float32` to PadSequencesTest (#19378)
c7fa3990c Update `build` in `Dense` and `EinsumDense` for `QuantizedDTypePolicy` (#19347)
4c3563062 Set dtype policy for uint8 (#19327)
c59132916 Fix mixed precision check in TestCase.run_layer_test: compare with output_spec dtype instead of hardcoded float16 (#19297)
2c9682998 Fix TestCase.run_layer_test for multi-output layers (#19293)
ce06c6509 Introduce dynamic int8 quantization API (#19263)
9259a5a48 Add: `MelSpectrogram` layer (#19194)
af3106a83 Add workflow test for multiple unknown JAX dimensions (#19212)
8d3057da1 Alias standardize_dtype
ca179cf1d Update `DTypePolicy` and add support for hardware-accelerated int8 `ops.matmul` (#19137)
e3ebd4b4b Add unit tests to `backend/common/dtypes_test.py` (#19123)
4766e80b9 Dtype policy refactor
b4d9567e2 Dtype policy refactor
a762b418b Refactor handling of bfloat16 dtype in h5 files.
7924aff56 Attempt to add support for saving/loading bfloat16 (#19091)
096b848e6 Allow bfloat16 default dtype (#19074)
86bd12ce7 Replace `tfnp` with native tf ops wherever possible (#18998)
92f4d17d9 Ensure dtype consistency for activation functions (#18876)
f0b7062e4 Add `hard_swish` to `ops.nn` and dtype tests for `hard_swish` and `hard_sigmoid` (#18860)
4223aeadb support numpy int dtypes in shapes (#18850)
cbe397c09 Improve dtype inference of `add`, `divide`, `maximum`, `minimum`, `multiply` and `subtract` when using python native dtypes (#18820)
f0f29d14a added dtype arg to cumsum/cumprod, fixes inconsistency bug (#18813)
56bf7f7fc Revisit tf's numpy api (#18787)
f889c1f20 Apply `backend.result_type` to `append`, `average`, `broadcast_to`, `concatenate`, `copy`, `count_nonzero`, `cross`, `diag*`, `diff` and `digitize` (#18779)
21a3c0b7c Bug fix for the JAX ops.arange warning (#18775)
23dcdc2b3 Fix tensorflow convert_to_tensor for boolean types (#18774)
541d18650 Added jax support for standardize_dtype (#18764)
bb1fea72b Apply `backend.result_type` to `array` and `convert_to_tensor` (#18752)
keras/utils/dtype_utils_test.py:7:    def test_bfloat16_dtype_size(self):
keras/utils/dtype_utils_test.py:8:        self.assertEqual(dtype_utils.dtype_size("bfloat16"), 16)
keras/utils/dtype_utils_test.py:100:    def test_cast_to_common_dtype_float16_bfloat16(self):
keras/utils/dtype_utils_test.py:102:        tensor2 = KerasTensor([4, 5, 6], dtype="bfloat16")
keras/utils/dtype_utils_test.py:114:    def test_cast_to_common_dtype_mixed_types(self):
keras/utils/dtype_utils_test.py:131:    def test_cast_to_common_dtype_float16_bfloat16_promotion(self):
keras/utils/dtype_utils_test.py:132:        tensor1 = KerasTensor([4, 5, 6], dtype="bfloat16")
keras/utils/dtype_utils_test.py:141:    # def test_cast_to_common_dtype_bfloat16_float16_promotion(self):
keras/utils/dtype_utils_test.py:143:    #     tensor2 = KerasTensor([4, 5, 6], dtype="bfloat16")
keras/dtype_policies/dtype_policy_test.py:12:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:26:    def test_properties_mixed_float16(self):
keras/dtype_policies/dtype_policy_test.py:27:        """Test properties for 'mixed_float16'."""
keras/dtype_policies/dtype_policy_test.py:28:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:32:    def test_properties_mixed_bfloat16(self):
keras/dtype_policies/dtype_policy_test.py:33:        """Test properties for 'mixed_bfloat16'."""
keras/dtype_policies/dtype_policy_test.py:34:        policy = DTypePolicy("mixed_bfloat16")
keras/dtype_policies/dtype_policy_test.py:35:        self.assertEqual(policy.compute_dtype, "bfloat16")
keras/dtype_policies/dtype_policy_test.py:45:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:48:        self.assertEqual(policy.name, "mixed_float16")
keras/dtype_policies/dtype_policy_test.py:52:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:53:        self.assertEqual(repr(policy), '<FloatDTypePolicy "mixed_float16">')
keras/dtype_policies/dtype_policy_test.py:57:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:59:        self.assertEqual(config, {"name": "mixed_float16"})
keras/dtype_policies/dtype_policy_test.py:62:        self.assertEqual(new_policy.name, "mixed_float16")
keras/dtype_policies/dtype_policy_test.py:70:        policy = DTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:73:            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
keras/dtype_policies/dtype_policy_test.py:78:            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
keras/dtype_policies/dtype_policy_test.py:87:            repr(copied_policy), '<FloatDTypePolicy "mixed_float16">'
keras/dtype_policies/dtype_policy_test.py:94:        policy = FloatDTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:108:    def test_properties_mixed_float16(self):
keras/dtype_policies/dtype_policy_test.py:109:        """Test properties for 'mixed_float16'."""
keras/dtype_policies/dtype_policy_test.py:110:        policy = FloatDTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:114:    def test_properties_mixed_bfloat16(self):
keras/dtype_policies/dtype_policy_test.py:115:        """Test properties for 'mixed_bfloat16'."""
keras/dtype_policies/dtype_policy_test.py:116:        policy = FloatDTypePolicy("mixed_bfloat16")
keras/dtype_policies/dtype_policy_test.py:117:        self.assertEqual(policy.compute_dtype, "bfloat16")
keras/dtype_policies/dtype_policy_test.py:127:        policy = FloatDTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:130:        self.assertEqual(policy.name, "mixed_float16")
keras/dtype_policies/dtype_policy_test.py:141:        policy = FloatDTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:142:        self.assertEqual(repr(policy), '<FloatDTypePolicy "mixed_float16">')
keras/dtype_policies/dtype_policy_test.py:146:        policy = FloatDTypePolicy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:148:        self.assertEqual(config, {"name": "mixed_float16"})
keras/dtype_policies/dtype_policy_test.py:151:        self.assertEqual(new_policy.name, "mixed_float16")
keras/dtype_policies/dtype_policy_test.py:157:        policy = QuantizedDTypePolicy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:171:    def test_properties_mixed_float16(self):
keras/dtype_policies/dtype_policy_test.py:172:        """Test properties for 'mixed_float16'."""
keras/dtype_policies/dtype_policy_test.py:173:        policy = QuantizedDTypePolicy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:177:    def test_properties_mixed_bfloat16(self):
keras/dtype_policies/dtype_policy_test.py:178:        """Test properties for 'mixed_bfloat16'."""
keras/dtype_policies/dtype_policy_test.py:179:        policy = QuantizedDTypePolicy("int8_from_mixed_bfloat16")
keras/dtype_policies/dtype_policy_test.py:180:        self.assertEqual(policy.compute_dtype, "bfloat16")
keras/dtype_policies/dtype_policy_test.py:190:        policy = QuantizedDTypePolicy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:193:        self.assertEqual(policy.name, "int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:197:        policy = QuantizedDTypePolicy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:199:            repr(policy), '<QuantizedDTypePolicy "int8_from_mixed_float16">'
keras/dtype_policies/dtype_policy_test.py:204:        policy = QuantizedDTypePolicy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:206:        self.assertEqual(config, {"name": "int8_from_mixed_float16"})
keras/dtype_policies/dtype_policy_test.py:209:        self.assertEqual(new_policy.name, "int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:219:        set_dtype_policy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:221:        self.assertEqual(policy.name, "mixed_float16")

~~~

#### 3. bash

~~~
cd /testbed; sed -n 60,560p keras/testing/test_case.py
~~~

**Result 3**

~~~
exit code 0, 0.1s
        if not isinstance(x1, np.ndarray):
            x1 = backend.convert_to_numpy(x1)
        if not isinstance(x2, np.ndarray):
            x2 = backend.convert_to_numpy(x2)
        np.testing.assert_almost_equal(x1, x2, decimal=decimal)

    def assertAllEqual(self, x1, x2, msg=None):
        self.assertEqual(len(x1), len(x2), msg=msg)
        for e1, e2 in zip(x1, x2):
            if isinstance(e1, (list, tuple)) or isinstance(e2, (list, tuple)):
                self.assertAllEqual(e1, e2, msg=msg)
            else:
                e1 = backend.convert_to_numpy(e1)
                e2 = backend.convert_to_numpy(e2)
                self.assertEqual(e1, e2, msg=msg)

    def assertLen(self, iterable, expected_len, msg=None):
        self.assertEqual(len(iterable), expected_len, msg=msg)

    def assertSparse(self, x, sparse=True):
        if isinstance(x, KerasTensor):
            self.assertEqual(x.sparse, sparse)
        elif backend.backend() == "tensorflow":
            import tensorflow as tf

            if sparse:
                self.assertIsInstance(x, tf.SparseTensor)
            else:
                self.assertNotIsInstance(x, tf.SparseTensor)
        elif backend.backend() == "jax":
            import jax.experimental.sparse as jax_sparse

            if sparse:
                self.assertIsInstance(x, jax_sparse.JAXSparse)
            else:
                self.assertNotIsInstance(x, jax_sparse.JAXSparse)
        else:
            self.assertFalse(
                sparse,
                f"Backend {backend.backend()} does not support sparse tensors",
            )

    def run_class_serialization_test(self, instance, custom_objects=None):
        from keras.saving import custom_object_scope
        from keras.saving import deserialize_keras_object
        from keras.saving import serialize_keras_object

        # get_config roundtrip
        cls = instance.__class__
        config = instance.get_config()
        config_json = json.dumps(config, sort_keys=True, indent=4)
        ref_dir = dir(instance)[:]
        with custom_object_scope(custom_objects):
            revived_instance = cls.from_config(config)
        revived_config = revived_instance.get_config()
        revived_config_json = json.dumps(
            revived_config, sort_keys=True, indent=4
        )
        self.assertEqual(config_json, revived_config_json)
        self.assertEqual(set(ref_dir), set(dir(revived_instance)))

        # serialization roundtrip
        serialized = serialize_keras_object(instance)
        serialized_json = json.dumps(serialized, sort_keys=True, indent=4)
        with custom_object_scope(custom_objects):
            revived_instance = deserialize_keras_object(
                json.loads(serialized_json)
            )
        revived_config = revived_instance.get_config()
        revived_config_json = json.dumps(
            revived_config, sort_keys=True, indent=4
        )
        self.assertEqual(config_json, revived_config_json)
        new_dir = dir(revived_instance)[:]
        for lst in [ref_dir, new_dir]:
            if "__annotations__" in lst:
                lst.remove("__annotations__")
        self.assertEqual(set(ref_dir), set(new_dir))
        return revived_instance

    def run_layer_test(
        self,
        layer_cls,
        init_kwargs,
        input_shape=None,
        input_dtype=None,
        input_sparse=False,
        input_data=None,
        call_kwargs=None,
        expected_output_shape=None,
        expected_output_dtype=None,
        expected_output_sparse=False,
        expected_output=None,
        expected_num_trainable_weights=None,
        expected_num_non_trainable_weights=None,
        expected_num_non_trainable_variables=None,
        expected_num_seed_generators=None,
        expected_num_losses=None,
        supports_masking=None,
        expected_mask_shape=None,
        custom_objects=None,
        run_training_check=True,
        run_mixed_precision_check=True,
    ):
        """Run basic checks on a layer.

        Args:
            layer_cls: The class of the layer to test.
            init_kwargs: Dict of arguments to be used to
                instantiate the layer.
            input_shape: Shape tuple (or list/dict of shape tuples)
                to call the layer on.
            input_dtype: Corresponding input dtype.
            input_sparse: Whether the input is a sparse tensor (this requires
                the backend to support sparse tensors).
            input_data: Tensor (or list/dict of tensors)
                to call the layer on.
            call_kwargs: Dict of arguments to use when calling the
                layer (does not include the first input tensor argument)
            expected_output_shape: Shape tuple
                (or list/dict of shape tuples)
                expected as output.
            expected_output_dtype: dtype expected as output.
            expected_output_sparse: Whether the output is expected to be sparse
                (this requires the backend to support sparse tensors).
            expected_output: Expected output tensor -- only
                to be specified if input_data is provided.
            expected_num_trainable_weights: Expected number
                of trainable weights of the layer once built.
            expected_num_non_trainable_weights: Expected number
                of non-trainable weights of the layer once built.
            expected_num_seed_generators: Expected number of
                SeedGenerators objects of the layer once built.
            expected_num_losses: Expected number of loss tensors
                produced when calling the layer.
            supports_masking: If True, will check that the layer
                supports masking.
            expected_mask_shape: Expected mask shape tuple
                returned by compute_mask() (only supports 1 shape).
            custom_objects: Dict of any custom objects to be
                considered durin
...[5398 characters omitted]...

                        set(output.keys()),
                        set(expected_output_shape.keys()),
                        msg="Unexpected output dict keys",
                    )
                    output_shape = {k: v.shape for k, v in output.items()}
                    self.assertEqual(
                        expected_output_shape,
                        output_shape,
                        msg="Unexpected output shape",
                    )
                elif isinstance(expected_output_shape, list):
                    self.assertIsInstance(output, list)
                    self.assertEqual(
                        len(output),
                        len(expected_output_shape),
                        msg="Unexpected number of outputs",
                    )
                    output_shape = [v.shape for v in output]
                    self.assertEqual(
                        expected_output_shape,
                        output_shape,
                        msg="Unexpected output shape",
                    )
                else:
                    raise ValueError(
                        "The type of expected_output_shape is not supported"
                    )
            if expected_output_dtype is not None:
                if isinstance(expected_output_dtype, tuple):
                    self.assertIsInstance(output, tuple)
                    self.assertEqual(
                        len(output),
                        len(expected_output_dtype),
                        msg="Unexpected number of outputs",
                    )
                    output_dtype = tuple(
                        backend.standardize_dtype(v.dtype) for v in output
                    )
                    self.assertEqual(
                        expected_output_dtype,
                        output_dtype,
                        msg="Unexpected output dtype",
                    )
                elif isinstance(expected_output_dtype, dict):
                    self.assertIsInstance(output, dict)
                    self.assertEqual(
                        set(output.keys()),
                        set(expected_output_dtype.keys()),
                        msg="Unexpected output dict keys",
                    )
                    output_dtype = {
                        k: backend.standardize_dtype(v.dtype)
                        for k, v in output.items()
                    }
                    self.assertEqual(
                        expected_output_dtype,
                        output_dtype,
                        msg="Unexpected output dtype",
                    )
                elif isinstance(expected_output_dtype, list):
                    self.assertIsInstance(output, list)
                    self.assertEqual(
                        len(output),
                        len(expected_output_dtype),
                        msg="Unexpected number of outputs",
                    )
                    output_dtype = [
                        backend.standardize_dtype(v.dtype) for v in output
                    ]
                    self.assertEqual(
                        expected_output_dtype,
                        output_dtype,
                        msg="Unexpected output dtype",
                    )
                else:
                    output_dtype = tree.flatten(output)[0].dtype
                    self.assertEqual(
                        expected_output_dtype,
                        backend.standardize_dtype(output_dtype),
                        msg="Unexpected output dtype",
                    )
            if expected_output_sparse:
                for x in tree.flatten(output):
                    self.assertSparse(x)
            if eager:
                if expected_output is not None:
                    self.assertEqual(type(expected_output), type(output))
                    for ref_v, v in zip(
                        tree.flatten(expected_output), tree.flatten(output)
                    ):
                        self.assertAllClose(
                            ref_v, v, msg="Unexpected output value"
                        )
                if expected_num_losses is not None:
                    self.assertLen(layer.losses, expected_num_losses)

        def run_training_step(layer, input_data, output_data):
            class TestModel(Model):
                def __init__(self, layer):
                    super().__init__()
                    self.layer = layer

                def call(self, x, training=False):
                    return self.layer(x, training=training)

            model = TestModel(layer)

            data = (input_data, output_data)
            if backend.backend() == "torch":
                data = tree.map_structure(backend.convert_to_numpy, data)

            def data_generator():
                while True:
                    yield data

            # test the "default" path for each backend by setting
            # jit_compile="auto".
            # for tensorflow and jax backends auto is jitted
            # Note that tensorflow cannot be jitted with sparse tensors
            # for torch backend auto is eager
            #
            # NB: for torch, jit_compile=True turns on torchdynamo
            #  which may not always succeed in tracing depending
            #  on the model. Run your program with these env vars
            #  to get debug traces of dynamo:
            #    TORCH_LOGS="+dynamo"
            #    TORCHDYNAMO_VERBOSE=1
            #    TORCHDYNAMO_REPORT_GUARD_FAILURES=1
            jit_compile = "auto"
            if backend.backend() == "tensorflow" and input_sparse:
                jit_compile = False
            model.compile(optimizer="sgd", loss="mse", jit_compile=jit_compile)
            model.fit(data_generator(), steps_per_epoch=1, verbose=0)

        # Build test.
        if input_data is not None or input_shape is not None:
            if input_shape is None:
                build_shape = tree.map_structure(
                    lambda x: ops.shape(x), input_data
                )
            else:
                build_shape = input_shape
            layer = layer_cls(**init_kwargs)
            if isinstance(build_shape, dict):
                layer.build(**build_shape)
            else:
                layer.build(build_shape)
            run_build_asserts(layer)

            # Symbolic call test.
            if input_shape is None:
                keras_tensor_inputs = tree.map_structure(
                    lambda x: create_keras_tensors(
                        ops.shape(x), x.dtype, input_sparse
                    ),
                    input_data,
                )
            else:
                keras_tensor_inputs = create_keras_tensors(
                    input_shape, input_dtype, input_sparse
                )
            layer = layer_cls(**init_kwargs)
            if isinstance(keras_tensor_inputs, dict):
                keras_tensor_outputs = layer(
                    **keras_tensor_inputs, **call_kwargs
                )
            else:
                keras_tensor_outputs = layer(keras_tensor_inputs, **call_kwargs)
            run_build_asserts(layer)
            run_output_asserts(layer, keras_tensor_outputs, eager=False)

            if expected_mask_shape is not None:
                output_mask = layer.compute_mask(keras_tensor_inputs)
                self.assertEqual(expected_mask_shape, output_mask.shape)

        # Eager call test and compiled training test.
        if input_data is not None or input_shape is not None:
            if input_data is None:
                input_data = create_eager_tensors(
                    input_shape, input_dtype, input_sparse
                )
            layer = layer_cls(**init_kwargs)
            if isinstance(input_data, dict):
                output_data = layer(**input_data, **call_kwargs)
            else:
                output_data = layer(input_data, **call_kwargs)
            run_output_asserts(layer, output_data, eager=True)

            if run_training_check:
                run_training_step(layer, input_data, output_data)

            # Never test mixed precision on torch CPU. Torch lacks support.
            if run_mixed_precision_check and backend.backend() == "torch":
                import torch

                run_mixed_precision_check = torch.cuda.is_available()

            if run_mixed_precision_check:
                layer = layer_cls(**{**init_kwargs, "dtype": "mixed_float16"})
                input_spec = tree.map_structure(
                    lambda spec: KerasTensor(
                        spec.shape,
                        dtype=(
                            layer.compute_dtype
                            if layer.autocast
                            and backend.is_float_dtype(spec.dtype)
                            else spec.dtype
                        ),
                    ),
                    keras_tensor_inputs,
                )
                if isinstance(input_data, dict):
                    output_data = layer(**input_data, **call_kwargs)
                    output_spec = layer.compute_output_spec(**input_spec)
                else:
                    output_data = layer(input_data, **call_kwargs)
                    output_spec = layer.compute_output_spec(input_spec)
                for tensor, spec in zip(
                    tree.flatten(output_data), tree.flatten(output_spec)
                ):
                    dtype = standardize_dtype(tensor.dtype)
                    self.assertEqual(dtype, spec.dtype)
                for weight in layer.weights:
                    dtype = standardize_dtype(weight.dtype)
                    if is_float_dtype(dtype):
                        self.assertEqual(dtype, "float32")


def tensorflow_uses_gpu():
    return backend.backend() == "tensorflow" and uses_gpu()


def jax_uses_gpu():
    return backend.backend() == "jax" and uses_gpu()



~~~

#### 4. bash

~~~
cd /testbed; sed -n 35,110p keras/layers/regularization/alpha_dropout.py; sed -n 1,45p keras/layers/regularization/spatial_dropout.py; sed -n 40,80p keras/layers/regularization/dropout.py; cat keras/layers/regularization/spatial_dropout_test.py keras/layers/rnn/dropout_rnn_cell.py; sed -n 150,200p keras/layers/attention/attention.py; sed -n 140,180p keras/applications/convnext.py; cat keras/backend/tensorflow/random.py; sed -n 1,80p keras/legacy/layers.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
    def __init__(self, rate, noise_shape=None, seed=None, **kwargs):
        super().__init__(**kwargs)
        if not 0 <= rate <= 1:
            raise ValueError(
                f"Invalid value received for argument "
                "`rate`. Expected a float value between 0 and 1. "
                f"Received: rate={rate}"
            )
        self.rate = rate
        self.seed = seed
        self.noise_shape = noise_shape
        self.seed_generator = backend.random.SeedGenerator(seed)
        self.supports_masking = True
        self.built = True

    def call(self, inputs, training=False):
        if training and self.rate > 0:
            noise_shape = self._get_concrete_noise_shape(
                inputs, self.noise_shape
            )
            alpha = 1.6732632423543772848170429916717
            scale = 1.0507009873554804934193349852946
            alpha_p = -alpha * scale

            kept_idx = ops.greater_equal(
                ops.random.uniform(noise_shape, seed=self.seed_generator),
                self.rate,
            )
            kept_idx = ops.cast(kept_idx, inputs.dtype)

            # Compute affine transformation parameters
            a = ((1 - self.rate) * (1 + self.rate * alpha_p**2)) ** -0.5
            b = -a * alpha_p * self.rate

            # Apply mask
            x = inputs * kept_idx + alpha_p * (1 - kept_idx)
            return a * x + b

        return inputs

    def compute_output_shape(self, input_shape):
        return input_shape

    def _get_concrete_noise_shape(self, inputs, noise_shape):
        if noise_shape is None:
            return ops.shape(inputs)

        concrete_inputs_shape = ops.shape(inputs)
        concrete_noise_shape = []
        for i, value in enumerate(noise_shape):
            concrete_noise_shape.append(
                concrete_inputs_shape[i] if value is None else value
            )
        return concrete_noise_shape

    def get_config(self):
        base_config = super().get_config()
        config = {
            "rate": self.rate,
            "seed": self.seed,
            "noise_shape": self.noise_shape,
        }
        return {**base_config, **config}
from keras import backend
from keras import ops
from keras.api_export import keras_export
from keras.layers.input_spec import InputSpec
from keras.layers.regularization.dropout import Dropout


class BaseSpatialDropout(Dropout):
    def __init__(self, rate, seed=None, name=None, dtype=None):
        super().__init__(rate, seed=seed, name=name, dtype=dtype)

    def call(self, inputs, training=False):
        if training and self.rate > 0:
            return backend.random.dropout(
                inputs,
                self.rate,
                noise_shape=self._get_noise_shape(inputs),
                seed=self.seed_generator,
            )
        return inputs

    def get_config(self):
        return {
            "rate": self.rate,
            "seed": self.seed,
            "name": self.name,
            "dtype": self.dtype,
        }


@keras_export("keras.layers.SpatialDropout1D")
class SpatialDropout1D(BaseSpatialDropout):
    """Spatial 1D version of Dropout.

    This layer performs the same function as Dropout, however, it drops
    entire 1D feature maps instead of individual elements. If adjacent frames
    within feature maps are strongly correlated (as is normally the case in
    early convolution layers) then regular dropout will not regularize the
    activations and will otherwise just result in an effective learning rate
    decrease. In this case, `SpatialDropout1D` will help promote independence
    between feature maps and should be used instead.

    Args:
        rate: Float between 0 and 1. Fraction of the input units to drop.


    def __init__(self, rate, noise_shape=None, seed=None, **kwargs):
        super().__init__(**kwargs)
        if not 0 <= rate <= 1:
            raise ValueError(
                f"Invalid value received for argument "
                "`rate`. Expected a float value between 0 and 1. "
                f"Received: rate={rate}"
            )
        self.rate = rate
        self.seed = seed
        self.noise_shape = noise_shape
        if rate > 0:
            self.seed_generator = backend.random.SeedGenerator(seed)
        self.supports_masking = True
        self.built = True

    def call(self, inputs, training=False):
        if training and self.rate > 0:
            return backend.random.dropout(
                inputs,
                self.rate,
                noise_shape=self.noise_shape,
                seed=self.seed_generator,
            )
        return inputs

    def compute_output_shape(self, input_shape):
        return input_shape

    def get_config(self):
        base_config = super().get_config()
        config = {
            "rate": self.rate,
            "seed": self.seed,
            "noise_shape": self.noise_shape,
        }
        return {**base_config, **config}
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras.testing import test_case


class SpatialDropoutTest(test_case.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_spatial_dropout_1d(self):
        self.run_layer_test(
            layers.SpatialDropout1D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4),
        )

        self.run_layer_test(
            layers.SpatialDropout1D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": False},
            input_shape=(2, 3, 4),
        )

    @pytest.mark.requires_trainable_backend
    def test_spatial_dropout_2d(self):
        self.run_layer_test(
            layers.SpatialDropout2D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4, 5),
        )

        self.run_layer_test(
            layers.SpatialDropout2D,
            init_kwargs={"rate": 0.5, "dat
...[6092 characters omitted]...
random.dropout(
                weights,
                self.dropout,
                seed=self.seed_generator,
            )
        return ops.matmul(weights, value), weights

    def _calculate_score_mask(self, scores, v_mask, use_causal_mask):
        if use_causal_mask:
            # Creates a lower triangular mask, so position i cannot attend to
            # positions j > i. This prevents the flow of information from the
            # future into the past.
            score_shape = ops.shape(scores)
            # causal_mask_shape = [1, Tq, Tv].
            mask_shape = (1, score_shape[-2], score_shape[-1])
            ones_mask = ops.ones(shape=mask_shape, dtype="int32")
            row_index = ops.cumsum(ones_mask, axis=-2)
            col_index = ops.cumsum(ones_mask, axis=-1)
            causal_mask = ops.greater_equal(row_index, col_index)

            if v_mask is not None:
                # Mask of shape [batch_size, 1, Tv].
class StochasticDepth(Layer):
    """Stochastic Depth module.

    It performs batch-wise dropping rather than sample-wise. In libraries like
    `timm`, it's similar to `DropPath` layers that drops residual paths
    sample-wise.

    References:
    - https://github.com/rwightman/pytorch-image-models

    Args:
      drop_path_rate (float): Probability of dropping paths. Should be within
        [0, 1].

    Returns:
      Tensor either with the residual path dropped or kept.
    """

    def __init__(self, drop_path_rate, **kwargs):
        super().__init__(**kwargs)
        self.drop_path_rate = drop_path_rate

    def call(self, x, training=None):
        if training:
            keep_prob = 1 - self.drop_path_rate
            shape = (ops.shape(x)[0],) + (1,) * (len(ops.shape(x)) - 1)
            random_tensor = keep_prob + random.uniform(shape, 0, 1)
            random_tensor = ops.floor(random_tensor)
            return (x / keep_prob) * random_tensor
        return x

    def get_config(self):
        config = super().get_config()
        config.update({"drop_path_rate": self.drop_path_rate})
        return config


class LayerScale(Layer):
    """Layer scale module.

    References:
import tensorflow as tf
from tensorflow.experimental import numpy as tfnp

from keras.backend.common import standardize_dtype
from keras.backend.config import floatx
from keras.random.seed_generator import SeedGenerator
from keras.random.seed_generator import draw_seed
from keras.random.seed_generator import make_default_seed


def tf_draw_seed(seed):
    # TF ops only accept int32/64 seeds but our base seed is uint32.
    return tf.cast(draw_seed(seed), dtype="int32")


def normal(shape, mean=0.0, stddev=1.0, dtype=None, seed=None):
    dtype = dtype or floatx()
    seed = tf_draw_seed(seed)
    return tf.random.stateless_normal(
        shape=shape, mean=mean, stddev=stddev, dtype=dtype, seed=seed
    )


def uniform(shape, minval=0.0, maxval=1.0, dtype=None, seed=None):
    dtype = dtype or floatx()
    seed = tf_draw_seed(seed)
    return tf.random.stateless_uniform(
        shape=shape,
        minval=tf.cast(minval, dtype),
        maxval=tf.cast(maxval, dtype),
        dtype=dtype,
        seed=seed,
    )


def categorical(logits, num_samples, dtype="int64", seed=None):
    seed = tf_draw_seed(seed)
    output = tf.random.stateless_categorical(logits, num_samples, seed=seed)
    return tf.cast(output, dtype)


def randint(shape, minval, maxval, dtype="int32", seed=None):
    intemediate_dtype = dtype
    if standardize_dtype(dtype) not in ["int32", "int64"]:
        intemediate_dtype = "int64"
    seed = tf_draw_seed(seed)
    output = tf.random.stateless_uniform(
        shape=shape,
        minval=minval,
        maxval=maxval,
        dtype=intemediate_dtype,
        seed=seed,
    )
    return tf.cast(output, dtype)


def truncated_normal(shape, mean=0.0, stddev=1.0, dtype=None, seed=None):
    dtype = dtype or floatx()
    seed = tf_draw_seed(seed)
    return tf.random.stateless_truncated_normal(
        shape=shape, mean=mean, stddev=stddev, dtype=dtype, seed=seed
    )


def _get_concrete_noise_shape(inputs, noise_shape):
    if noise_shape is None:
        return tf.shape(inputs)

    concrete_inputs_shape = tf.shape(inputs)
    concrete_noise_shape = []
    for i, value in enumerate(noise_shape):
        concrete_noise_shape.append(
            concrete_inputs_shape[i] if value is None else value
        )
    return concrete_noise_shape


def dropout(inputs, rate, noise_shape=None, seed=None):
    seed = tf_draw_seed(seed)
    noise_shape = _get_concrete_noise_shape(inputs, noise_shape)
    return tf.nn.experimental.stateless_dropout(
        inputs,
        rate=rate,
        noise_shape=noise_shape,
        seed=seed,
    )


def shuffle(x, axis=0, seed=None):
    seed = tf_draw_seed(seed)
    if axis == 0:
        return tf.random.experimental.stateless_shuffle(x, seed=seed)
    x = tfnp.swapaxes(x, axis1=0, axis2=axis)
    x = tf.random.experimental.stateless_shuffle(x, seed=seed)
    x = tfnp.swapaxes(x, axis1=0, axis2=axis)
    return x


def gamma(shape, alpha, dtype=None, seed=None):
    dtype = dtype or floatx()
    seed = tf_draw_seed(seed)
    return tf.random.stateless_gamma(
        shape,
        alpha=alpha,
        dtype=dtype,
        seed=seed,
    )


def binomial(shape, counts, probabilities, dtype=None, seed=None):
    dtype = dtype or floatx()
    seed = tf_draw_seed(seed)
    sample = tf.random.stateless_binomial(
        shape=shape,
        seed=seed,
        counts=counts,
        probs=probabilities,
        output_dtype=dtype,
    )
    return sample


def beta(shape, alpha, beta, dtype=None, seed=None):
    dtype = dtype or floatx()
    # since tensorflow doesn't offer a beta distribution function
    # so we'll use the formula U(a,b) = (X(a) / (X(a) + Y(b)),
    # where U(a,b) is a beta-distributed random variable with
    # parameters a and b, and X(a) and Y(b) are gamma-distributed
    # random variables with parameters a and b respectively.

    # Additionally, we'll use two different seeds for our two
    # gamma random variables to prevent any unintended
    # dependencies and correlations between the generated values
    # due to the usage of same seed.
    seed_1 = tf_draw_seed(seed)
    # The choice of 12 is totally arbitrary, as we're
    # incrementing the first drawn seed by a CONSTANT to
    # ensure deterministic results.
    seed_2 = seed_1 + 12

    alpha = tf.convert_to_tensor(alpha, dtype=dtype)
    beta = tf.convert_to_tensor(beta, dtype=dtype)

    # tensorflow's tf.random.stateless_gamma has a bit of unconventional
    # implementation of the stateless_gamma function where it checks the
    # broadcastability of alpha's shape with ONLY the RIGHTMOST dimension of
    # the specified output shape instead of considering the whole.
    # Consequently, it then results in errors for perfectly broadcastable shapes
    # such as for output shape of (2, 3) and alpha shape of (1, 3)
    # So to resolve this, we explicitly broadcast alpha and beta to shape before
    # passing them to the stateless_gamma function.
    if tf.rank(alpha) > 1:
        alpha = tf.broadcast_to(alpha, shape)
    if tf.rank(beta) > 1:
        beta = tf.broadcast_to(beta, shape)

    gamma_a = tf.random.stateless_gamma(
        shape=shape, seed=seed_1, alpha=alpha, dtype=dtype
    )
    gamma_b = tf.random.stateless_gamma(
        shape=shape, seed=seed_2, alpha=beta, dtype=dtype
    )
    sample = gamma_a / (gamma_a + gamma_b)
    return sample
"""Legacy Keras 1/2 layers.

AlphaDropout
RandomHeight
RandomWidth
ThresholdedReLU
"""

from keras import backend
from keras.api_export import keras_export
from keras.layers.layer import Layer
from keras.utils.module_utils import tensorflow as tf


@keras_export("keras._legacy.layers.AlphaDropout")
class AlphaDropout(Layer):
    """DEPRECATED."""

    def __init__(self, rate, noise_shape=None, seed=None, **kwargs):
        super().__init__(**kwargs)
        self.rate = rate
        self.seed = seed
        self.noise_shape = noise_shape
        self.seed_generator = backend.random.SeedGenerator(seed)
        self.supports_masking = True
        self.built = True

    def call(self, inputs, training=False):
        if training and self.rate > 0:
            alpha = 1.6732632423543772848170429916717
            scale = 1.0507009873554804934193349852946
            alpha_p = -alpha * scale

            if self.noise_shape is None:
                noise_shape = tf.shape(inputs)
            else:
                noise_shape = self.noise_shape
            kept_idx = tf.greater_equal(
                backend.random.uniform(noise_shape),
                self.rate,
                seed=self.seed_generator,
            )
            kept_idx = tf.cast(kept_idx, inputs.dtype)

            # Get affine transformation params
            a = ((1 - self.rate) * (1 + self.rate * alpha_p**2)) ** -0.5
            b = -a * alpha_p * self.rate

            # Apply mask
            x = inputs * kept_idx + alpha_p * (1 - kept_idx)

            # Do affine transformation
            return a * x + b
        return inputs

    def get_config(self):
        config = {"rate": self.rate, "seed": self.seed}
        base_config = super().get_config()
        return {**base_config, **config}

    def compute_output_shape(self, input_shape):
        return input_shape


@keras_export("keras._legacy.layers.RandomHeight")
class RandomHeight(Layer):
    """DEPRECATED."""

    def __init__(self, factor, interpolation="bilinear", seed=None, **kwargs):
        super().__init__(**kwargs)
        self.seed_generator = backend.random.SeedGenerator(seed)
        self.factor = factor
        if isinstance(factor, (tuple, list)):
            self.height_lower = factor[0]
            self.height_upper = factor[1]
        else:
            self.height_lower = -factor
            self.height_upper = factor

        if self.height_upper < self.height_lower:

~~~

#### 5. bash

~~~
cd /testbed; for f in translation flip contrast zoom crop rotation brightness; do echo "== $f"; grep -n -B2 -A14 "backend.random.uniform(" keras/layers/preprocessing/random_$f.py; grep -n "compute_dtype\|super().__init__" keras/layers/preprocessing/random_$f.py; done; git log --oneline -8 -- keras/layers/regularization; pip list 2>/dev/null | grep -i "jax\|torch\|tensorflow"
~~~

**Result 5**

~~~
exit code 0, 0.9s
== translation
180-
181-        seed_generator = self._get_seed_generator(self.backend._backend)
182:        height_translate = self.backend.random.uniform(
183-            minval=self.height_lower,
184-            maxval=self.height_upper,
185-            shape=[batch_size, 1],
186-            seed=seed_generator,
187-        )
188-        height_translate = self.backend.numpy.multiply(height_translate, height)
189:        width_translate = self.backend.random.uniform(
190-            minval=self.width_lower,
191-            maxval=self.width_upper,
192-            shape=[batch_size, 1],
193-            seed=seed_generator,
194-        )
195-        width_translate = self.backend.numpy.multiply(width_translate, width)
196-        translations = self.backend.cast(
197-            self.backend.numpy.concatenate(
198-                [width_translate, height_translate], axis=1
199-            ),
200-            dtype="float32",
201-        )
202-
203-        outputs = self.backend.image.affine_transform(
102:        super().__init__(**kwargs)
160:        inputs = self.backend.cast(inputs, self.compute_dtype)
== flip
60-        if self.mode == HORIZONTAL or self.mode == HORIZONTAL_AND_VERTICAL:
61-            flipped_outputs = self.backend.numpy.where(
62:                self.backend.random.uniform(
63-                    shape=(batch_size, 1, 1, 1), seed=seed_generator
64-                )
65-                <= 0.5,
66-                self.backend.numpy.flip(flipped_outputs, axis=-2),
67-                flipped_outputs,
68-            )
69-        if self.mode == VERTICAL or self.mode == HORIZONTAL_AND_VERTICAL:
70-            flipped_outputs = self.backend.numpy.where(
71:                self.backend.random.uniform(
72-                    shape=(batch_size, 1, 1, 1), seed=seed_generator
73-                )
74-                <= 0.5,
75-                self.backend.numpy.flip(flipped_outputs, axis=-3),
76-                flipped_outputs,
77-            )
78-        if unbatched:
79-            flipped_outputs = self.backend.numpy.squeeze(
80-                flipped_outputs, axis=0
81-            )
82-        return flipped_outputs
83-
84-    def call(self, inputs, training=True):
85-        inputs = self.backend.cast(inputs, self.compute_dtype)
43:        super().__init__(**kwargs)
85:        inputs = self.backend.cast(inputs, self.compute_dtype)
== contrast
63-        if training:
64-            seed_generator = self._get_seed_generator(self.backend._backend)
65:            factor = self.backend.random.uniform(
66-                shape=(),
67-                minval=1.0 - self.lower,
68-                maxval=1.0 + self.upper,
69-                seed=seed_generator,
70-                dtype=self.compute_dtype,
71-            )
72-
73-            outputs = self._adjust_constrast(inputs, factor)
74-            outputs = self.backend.numpy.clip(outputs, 0, 255)
75-            self.backend.numpy.reshape(outputs, self.backend.shape(inputs))
76-            return outputs
77-        else:
78-            return inputs
79-
45:        super().__init__(**kwargs)
62:        inputs = self.backend.cast(inputs, self.compute_dtype)
70:                dtype=self.compute_dtype,
== zoom
187-
188-        seed_generator = self._get_seed_generator(self.backend._backend)
189:        height_zoom = self.backend.random.uniform(
190-            minval=1.0 + self.height_lower,
191-            maxval=1.0 + self.height_upper,
192-            shape=[batch_size, 1],
193-            seed=seed_generator,
194-        )
195-        if self.width_factor is not None:
196:            width_zoom = self.backend.random.uniform(
197-                minval=1.0 + self.width_lower,
198-                maxval=1.0 + self.width_upper,
199-                shape=[batch_size, 1],
200-                seed=seed_generator,
201-            )
202-        else:
203-            width_zoom = height_zoom
204-        zooms = self.backend.cast(
205-            self.backend.numpy.concatenate([width_zoom, height_zoom], axis=1),
206-            dtype="float32",
207-        )
208-
209-        outputs = self.backend.image.affine_transform(
210-            inputs,
108:        super().__init__(**kwargs)
167:        inputs = self.backend.cast(inputs, self.compute_dtype)
== crop
85-            seed_generator = self._get_seed_generator(self.backend._backend)
86-            h_start = self.backend.cast(
87:                self.backend.random.uniform(
88-                    (),
89-                    0,
90-                    maxval=float(input_height - self.height + 1),
91-                    seed=seed_generator,
92-                ),
93-                "int32",
94-            )
95-            w_start = self.backend.cast(
96:                self.backend.random.uniform(
97-                    (),
98-                    0,
99-                    maxval=float(input_width - self.width + 1),
100-                    seed=seed_generator,
101-                ),
102-                "int32",
103-            )
104-            if self.data_format == "channels_last":
105-                return self.backend.core.slice(
106-                    inputs,
107-                    self.backend.numpy.stack([0, h_start, w_start, 0]),
108-                    [
109-                        self.backend.shape(inputs)[0],
110-                        self.height,
48:        super().__init__(name=name, **kwargs)
70:        inputs = self.backend.cast(inputs, self.compute_dtype)
135:            return self.backend.cast(outputs, self.compute_dtype)
== rotation
184-
185-        seed_generator = self._get_seed_generator(self.backend._backend)
186:        angle = self.backend.random.uniform(
187-            shape=(batch_size,),
188-            minval=lower,
189-            maxval=upper,
190-            seed=seed_generator,
191-        )
192-
193-        cos_theta = self.backend.numpy.cos(angle)
194-        sin_theta = self.backend.numpy.sin(angle)
195-        image_height = self.backend.core.cast(image_height, cos_theta.dtype)
196-        image_width = self.backend.core.cast(image_width, cos_theta.dtype)
197-
198-        x_offset = (
199-            (image_width - 1)
200-            - (cos_theta * (image_width - 1) - sin_theta * (image_height - 1))
92:        super().__init__(**kwargs)
225:        inputs = self.backend.cast(inputs, self.compute_dtype)
== brightness
139-
140-        seed_generator = self._get_seed_generator(self.backend._backend)
141:        rgb_delta = self.backend.random.uniform(
142-            minval=self._factor[0],
143-            maxval=self._factor[1],
144-            shape=rgb_delta_shape,
145-            seed=seed_generator,
146-        )
147-        rgb_delta = rgb_delta * (self.value_range[1] - self.value_range[0])
148-        rgb_delta = self.backend.cast(rgb_delta, images.dtype)
149-        images += rgb_delta
150-        return self.backend.numpy.clip(
151-            images, self.value_range[0], self.value_range[1]
152-        )
153-
154-    def compute_output_shape(self, input_shape):
155-        return input_shape
74:        super().__init__(**kwargs)
119:        inputs = self.backend.cast(inputs, self.compute_dtype)
05dd51e1d Fix `test_case.run_layer` which was not training with `training=True`.
2588a1544 Always create dropout layer in MHA layer
a14af8538 Add `ops.random.alpha_dropout` and `layers.AlphaDropout` (#18940)
a27718562 Support channels_first in SpatialDropout (#18802)
15926e1f8 Increase test coverage in `layers` (#18664)
b9be76a13 Convert Keras Core to Keras 3.
ac9aadc47 Clearing existing files
f752a15a7 Enable the tf.random.Generator for all the keras RNG related code.
jax                     0.4.30
jaxlib                  0.4.30
tensorflow              2.20.0

~~~

**Assistant**

~~~
The bug is noise drawn in `floatx()` and then combined with inputs in the compute dtype. `GaussianNoise` and ConvNeXt's `StochasticDepth` have the same pattern. I'll write the tests first.
~~~

#### 6. bash

~~~
cd /testbed; sed -n 1,60p keras/applications/applications_test.py; grep -n "def test\|^class\|parameterized" keras/applications/applications_test.py; grep -n "StochasticDepth" -r keras; sed -n 1,25p keras/applications/convnext.py; grep -rn "set_dtype_policy" --include=*_test.py keras | head; git show 05dd51e1d --stat | head -40; sed -n 1,75p keras/layers/regularization/spatial_dropout_test.py
~~~

**Result 6**

~~~
exit code 0, 0.3s
import os

import numpy as np
import pytest
from absl.testing import parameterized

from keras import backend
from keras import testing
from keras.applications import convnext
from keras.applications import densenet
from keras.applications import efficientnet
from keras.applications import efficientnet_v2
from keras.applications import inception_resnet_v2
from keras.applications import inception_v3
from keras.applications import mobilenet
from keras.applications import mobilenet_v2
from keras.applications import mobilenet_v3
from keras.applications import nasnet
from keras.applications import resnet
from keras.applications import resnet_v2
from keras.applications import vgg16
from keras.applications import vgg19
from keras.applications import xception
from keras.saving import serialization_lib
from keras.utils import file_utils
from keras.utils import image_utils

try:
    import PIL
except ImportError:
    PIL = None

MODEL_LIST = [
    # vgg
    (vgg16.VGG16, 512, vgg16),
    (vgg19.VGG19, 512, vgg19),
    # xception
    (xception.Xception, 2048, xception),
    # inception
    (inception_v3.InceptionV3, 2048, inception_v3),
    (inception_resnet_v2.InceptionResNetV2, 1536, inception_resnet_v2),
    # mobilenet
    (mobilenet.MobileNet, 1024, mobilenet),
    (mobilenet_v2.MobileNetV2, 1280, mobilenet_v2),
    (mobilenet_v3.MobileNetV3Small, 576, mobilenet_v3),
    (mobilenet_v3.MobileNetV3Large, 960, mobilenet_v3),
    # efficientnet
    (efficientnet.EfficientNetB0, 1280, efficientnet),
    (efficientnet.EfficientNetB1, 1280, efficientnet),
    (efficientnet.EfficientNetB2, 1408, efficientnet),
    (efficientnet.EfficientNetB3, 1536, efficientnet),
    (efficientnet.EfficientNetB4, 1792, efficientnet),
    (efficientnet.EfficientNetB5, 2048, efficientnet),
    (efficientnet.EfficientNetB6, 2304, efficientnet),
    (efficientnet.EfficientNetB7, 2560, efficientnet),
    (efficientnet_v2.EfficientNetV2B0, 1280, efficientnet_v2),
    (efficientnet_v2.EfficientNetV2B1, 1280, efficientnet_v2),
    (efficientnet_v2.EfficientNetV2B2, 1408, efficientnet_v2),
    (efficientnet_v2.EfficientNetV2B3, 1536, efficientnet_v2),
    (efficientnet_v2.EfficientNetV2S, 1280, efficientnet_v2),
5:from absl.testing import parameterized
121:class ApplicationsTest(testing.TestCase, parameterized.TestCase):
147:    @parameterized.named_parameters(test_parameters)
148:    def test_application_notop_variable_input_channels(
179:    @parameterized.named_parameters(test_parameters)
181:    def test_application_base(self, app, _, app_module, image_data_format):
221:    @parameterized.named_parameters(test_parameters)
222:    def test_application_notop_custom_input_shape(
242:    @parameterized.named_parameters(test_parameters)
243:    def test_application_pooling(self, app, last_dim, _, image_data_format):
255:    @parameterized.named_parameters(test_parameters)
256:    def test_application_classifier_activation(self, app, *_):
keras/applications/convnext.py:140:class StochasticDepth(Layer):
keras/applications/convnext.py:270:            layer = StochasticDepth(
import numpy as np

from keras import backend
from keras import initializers
from keras import layers
from keras import ops
from keras import random
from keras.api_export import keras_export
from keras.applications import imagenet_utils
from keras.layers.layer import Layer
from keras.models import Functional
from keras.models import Sequential
from keras.ops import operation_utils
from keras.utils import file_utils

BASE_WEIGHTS_PATH = (
    "https://storage.googleapis.com/tensorflow/keras-applications/convnext/"
)

WEIGHTS_HASHES = {
    "convnext_tiny": (
        "8ae6e78ce2933352b1ef4008e6dd2f17bc40771563877d156bc6426c7cf503ff",
        "d547c096cabd03329d7be5562c5e14798aa39ed24b474157cef5e85ab9e49ef1",
    ),
    "convnext_small": (
keras/dtype_policies/dtype_policy_test.py:5:from keras.dtype_policies.dtype_policy import set_dtype_policy
keras/dtype_policies/dtype_policy_test.py:215:        set_dtype_policy("float32")
keras/dtype_policies/dtype_policy_test.py:217:    def test_set_dtype_policy_valid_string(self):
keras/dtype_policies/dtype_policy_test.py:218:        """Test set_dtype_policy with a valid string."""
keras/dtype_policies/dtype_policy_test.py:219:        set_dtype_policy("mixed_float16")
keras/dtype_policies/dtype_policy_test.py:223:    def test_set_dtype_policy_valid_string_quantized(self):
keras/dtype_policies/dtype_policy_test.py:224:        """Test set_dtype_policy with a valid string."""
keras/dtype_policies/dtype_policy_test.py:225:        set_dtype_policy("int8_from_mixed_float16")
keras/dtype_policies/dtype_policy_test.py:229:    def test_set_dtype_policy_valid_policy(self):
keras/dtype_policies/dtype_policy_test.py:230:        """Test set_dtype_policy with a valid FloatDTypePolicy object."""
commit 05dd51e1d9a6a9915474708f9d8027508fe36e86
Author: [author removed]
Date:   Thu Feb 22 11:39:58 2024 -0800

    Fix `test_case.run_layer` which was not training with `training=True`.

    Added the training argument to `TestModel.call` so that `training=True` is actually passed to the layer during the training test.

    This uncovered some issues:
    - `SpectralNormalization` had an `if` that should have been a `ops.cond`. https://github.com/keras-team/keras/issues/19183
    - `AlphaDropout` should have been using `ops.shape`.
    - The dropout mask for `StackedRNNCells` was not constructed with the correct size.

 .../layers/normalization/spectral_normalization.py | 47 +++++++++++-----------
 keras/layers/regularization/alpha_dropout.py       |  4 +-
 keras/layers/rnn/rnn.py                            | 12 ++++--
 keras/testing/test_case.py                         |  4 +-
 4 files changed, 37 insertions(+), 30 deletions(-)
import numpy as np
import pytest

from keras import backend
from keras import layers
from keras.testing import test_case


class SpatialDropoutTest(test_case.TestCase):
    @pytest.mark.requires_trainable_backend
    def test_spatial_dropout_1d(self):
        self.run_layer_test(
            layers.SpatialDropout1D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4),
        )

        self.run_layer_test(
            layers.SpatialDropout1D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": False},
            input_shape=(2, 3, 4),
        )

    @pytest.mark.requires_trainable_backend
    def test_spatial_dropout_2d(self):
        self.run_layer_test(
            layers.SpatialDropout2D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4, 5),
        )

        self.run_layer_test(
            layers.SpatialDropout2D,
            init_kwargs={"rate": 0.5, "data_format": "channels_first"},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4, 5),
        )

    @pytest.mark.requires_trainable_backend
    def test_spatial_dropout_3d(self):
        self.run_layer_test(
            layers.SpatialDropout3D,
            init_kwargs={"rate": 0.5},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4, 4, 5),
        )

        self.run_layer_test(
            layers.SpatialDropout3D,
            init_kwargs={"rate": 0.5, "data_format": "channels_first"},
            call_kwargs={"training": True},
            input_shape=(2, 3, 4, 4, 5),
        )

    def test_spatial_dropout_1D_dynamic(self):
        inputs = layers.Input((3, 2))
        layer = layers.SpatialDropout1D(0.5)
        layer(inputs, training=True)

    def test_spatial_dropout_1D_correctness(self):
        inputs = np.ones((10, 3, 10))
        layer = layers.SpatialDropout1D(0.5)
        outputs = layer(inputs, training=True)
        self.assertAllClose(outputs[:, 0, :], outputs[:, 1, :])

    def test_spatial_dropout_2D_dynamic(self):
        inputs = layers.Input((3, 2, 4))
        layer = layers.SpatialDropout2D(0.5)
        layer(inputs, training=True)

    def test_spatial_dropout_2D_correctness(self):
        if backend.config.image_data_format() == "channels_last":

~~~

#### 7. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "            supports_masking=True,\n        )\n\n    def test_gaussian_dropout_correctness(self):",
 "new": "            supports_masking=True,\n        )\n        self.run_layer_test(\n            layers.GaussianDropout,\n            init_kwargs={\n                \"rate\": 0.2,\n            },\n            call_kwargs={\"training\": True},\n            input_shape=(2, 3),\n            expected_output_shape=(2, 3),\n            expected_num_trainable_weights=0,\n            expected_num_non_trainable_weights=0,\n            expected_num_seed_generators=1,\n            expected_num_losses=0,\n            supports_masking=True,\n        )\n\n    @parameterized.parameters(\n        \"mixed_bfloat16\", \"mixed_float16\", \"bfloat16\", \"float16\", \"float32\"\n    )\n    def test_gaussian_dropout_dtype(self, dtype):\n        layer = layers.GaussianDropout(0.3, seed=1337, dtype=dtype)\n        inputs = np.ones((20, 500), dtype=\"float32\")\n        for training in (True, False):\n            outputs = layer(inputs, training=training)\n            self.assertEqual(\n                backend.standardize_dtype(outputs.dtype), layer.compute_dtype\n            )\n        outputs = ops.cast(layer(inputs, training=True), \"float32\")\n        self.assertAllClose(\n            np.std(backend.convert_to_numpy(outputs)),\n            np.sqrt(0.3 / (1 - 0.3)),\n            atol=0.02,\n        )\n\n    @pytest.mark.requires_trainable_backend\n    def test_gaussian_dropout_global_mixed_bfloat16_fit(self):\n        original_policy = dtype_policies.dtype_policy()\n        dtype_policies.set_dtype_policy(\"mixed_bfloat16\")\n        try:\n            inputs = layers.Input((8,))\n            x = layers.Dense(64)(inputs)\n            x = layers.GaussianDropout(0.2, name=\"gaussian_dropout_0\")(x)\n            outputs = layers.Dense(1, dtype=\"float32\")(x)\n            model = models.Model(inputs, outputs)\n            model.compile(optimizer=\"sgd\", loss=\"mse\")\n            model.fit(np.ones((4, 8)), np.ones((4, 1)), verbose=0)\n        finally:\n            dtype_policies.set_dtype_policy(original_policy)\n\n    def test_gaussian_dropout_correctness(self):"
}
~~~

**Result 7**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "import pytest\n\nfrom keras import backend\nfrom keras import layers\n",
 "new": "import pytest\nfrom absl.testing import parameterized\n\nfrom keras import backend\nfrom keras import dtype_policies\nfrom keras import layers\nfrom keras import models\nfrom keras import ops\n"
}
~~~

**Result 8**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_noise_test.py",
 "old": "            supports_masking=True,\n        )\n\n    def test_gaussian_noise_correctness(self):",
 "new": "            supports_masking=True,\n        )\n        self.run_layer_test(\n            layers.GaussianNoise,\n            init_kwargs={\n                \"stddev\": 0.2,\n            },\n            call_kwargs={\"training\": True},\n            input_shape=(2, 3),\n            expected_output_shape=(2, 3),\n            expected_num_trainable_weights=0,\n            expected_num_non_trainable_weights=0,\n            expected_num_seed_generators=1,\n            expected_num_losses=0,\n            supports_masking=True,\n        )\n\n    @parameterized.parameters(\n        \"mixed_bfloat16\", \"mixed_float16\", \"bfloat16\", \"float16\", \"float32\"\n    )\n    def test_gaussian_noise_dtype(self, dtype):\n        layer = layers.GaussianNoise(0.3, seed=1337, dtype=dtype)\n        inputs = np.ones((20, 500), dtype=\"float32\")\n        for training in (True, False):\n            outputs = layer(inputs, training=training)\n            self.assertEqual(\n                backend.standardize_dtype(outputs.dtype), layer.compute_dtype\n            )\n        outputs = ops.cast(layer(inputs, training=True), \"float32\")\n        self.assertAllClose(\n            np.std(backend.convert_to_numpy(outputs)), 0.3, atol=0.02\n        )\n\n    def test_gaussian_noise_correctness(self):"
}
~~~

**Result 9**

~~~
Edited keras/layers/regularization/gaussian_noise_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_noise_test.py",
 "old": "import pytest\n\nfrom keras import backend\nfrom keras import layers\n",
 "new": "import pytest\nfrom absl.testing import parameterized\n\nfrom keras import backend\nfrom keras import layers\nfrom keras import ops\n"
}
~~~

**Result 10**

~~~
Edited keras/layers/regularization/gaussian_noise_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "keras/layers/regularization/alpha_dropout_test.py",
 "old": "            supports_masking=True,\n        )\n\n    def test_alpha_dropout_correctness(self):",
 "new": "            supports_masking=True,\n        )\n        self.run_layer_test(\n            layers.AlphaDropout,\n            init_kwargs={\n                \"rate\": 0.2,\n            },\n            call_kwargs={\"training\": True},\n            input_shape=(2, 3),\n            expected_output_shape=(2, 3),\n            expected_num_trainable_weights=0,\n            expected_num_non_trainable_weights=0,\n            expected_num_seed_generators=1,\n            expected_num_losses=0,\n            supports_masking=True,\n        )\n\n    def test_alpha_dropout_correctness(self):"
}
~~~

**Result 11**

~~~
Edited keras/layers/regularization/alpha_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "keras/layers/regularization/dropout_test.py",
 "old": "            supports_masking=True,\n        )\n\n    def test_dropout_rescaling(self):",
 "new": "            supports_masking=True,\n        )\n        self.run_layer_test(\n            layers.Dropout,\n            init_kwargs={\n                \"rate\": 0.2,\n            },\n            call_kwargs={\"training\": True},\n            input_shape=(2, 3),\n            expected_output_shape=(2, 3),\n            expected_num_trainable_weights=0,\n            expected_num_non_trainable_weights=0,\n            expected_num_seed_generators=1,\n            expected_num_losses=0,\n            supports_masking=True,\n        )\n\n    def test_dropout_rescaling(self):"
}
~~~

**Result 12**

~~~
Edited keras/layers/regularization/dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "class GaussianDropoutTest(testing.TestCase):",
 "new": "class GaussianDropoutTest(testing.TestCase, parameterized.TestCase):"
}
~~~

**Result 13**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_noise_test.py",
 "old": "class GaussianNoiseTest(testing.TestCase):",
 "new": "class GaussianNoiseTest(testing.TestCase, parameterized.TestCase):"
}
~~~

**Result 14**

~~~
Edited keras/layers/regularization/gaussian_noise_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "keras/applications/convnext_test.py",
 "content": "import numpy as np\nfrom absl.testing import parameterized\n\nfrom keras import backend\nfrom keras import ops\nfrom keras import testing\nfrom keras.applications import convnext\n\n\nclass StochasticDepthTest(testing.TestCase, parameterized.TestCase):\n    @parameterized.parameters(\n        \"mixed_bfloat16\", \"mixed_float16\", \"bfloat16\", \"float16\", \"float32\"\n    )\n    def test_stochastic_depth_dtype(self, dtype):\n        layer = convnext.StochasticDepth(0.5, dtype=dtype)\n        inputs = np.ones((200, 2, 2, 3), dtype=\"float32\")\n        for training in (True, False):\n            outputs = layer(inputs, training=training)\n            self.assertEqual(\n                backend.standardize_dtype(outputs.dtype), layer.compute_dtype\n            )\n        outputs = ops.cast(layer(inputs, training=True), \"float32\")\n        outputs = backend.convert_to_numpy(outputs)\n        # Each sample is either dropped or rescaled by `1 / keep_prob`.\n        self.assertEqual(set(np.unique(outputs)), {0.0, 2.0})\n        self.assertAllClose(outputs, np.broadcast_to(outputs[:, :1, :1, :1], outputs.shape))\n"
}
~~~

**Result 15**

~~~
Created keras/applications/convnext_test.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b python -m pytest -q keras/layers/regularization keras/applications/convnext_test.py 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed|failed\" | cut -c1-220; done",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 16.6s
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:Mul] name:
E       TypeError: 'module' object is not callable
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute AddV2 as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:AddV2] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute AddV2 as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:AddV2] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute AddV2 as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:AddV2] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute AddV2 as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:AddV2] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute AddV2 as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:AddV2] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a bfloat16 tensor but is a float tensor [Op:Mul] name:
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: cannot compute Mul as input #1(zero-based) was expected to be a half tensor but is a float tensor [Op:Mul] name:
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_basics
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype0
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype1
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype2
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype3
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_global_mixed_bfloat16_fit
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_basics
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype0
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype1
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype2
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype3
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype0
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype1
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype2
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype3
======================== 15 failed, 28 passed in 3.23s =========================
E   AssertionError:
E   - float32
E   + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
E       TypeError: 'module' object is not callable
E   AssertionError:
E   - float32
E   + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
E           AssertionError:
E           - float32
E           + bfloat16
E           AssertionError:
E           - float32
E           + float16
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_basics
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype0
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype1
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype2
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_dtype3
FAILED keras/layers/regularization/gaussian_dropout_test.py::GaussianDropoutTest::test_gaussian_dropout_global_mixed_bfloat16_fit
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_basics
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype0
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype1
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype2
FAILED keras/layers/regularization/gaussian_noise_test.py::GaussianNoiseTest::test_gaussian_noise_dtype3
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype0
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype1
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype2
FAILED keras/applications/convnext_test.py::StochasticDepthTest::test_stochastic_depth_dtype3
======================== 15 failed, 28 passed in 7.45s =========================

~~~

**Assistant**

~~~
The tests fail for the issue's reason on both backends. On JAX the output is silently promoted to float32. One failure is a wrong import in my own test, which I'll correct along with the source fix.
~~~

#### 17. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout.py",
 "old": "                stddev=stddev,\n                seed=self.seed_generator,",
 "new": "                stddev=stddev,\n                dtype=self.compute_dtype,\n                seed=self.seed_generator,"
}
~~~

**Result 17**

~~~
Edited keras/layers/regularization/gaussian_dropout.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_noise.py",
 "old": "                stddev=self.stddev,\n                seed=self.seed_generator,",
 "new": "                stddev=self.stddev,\n                dtype=self.compute_dtype,\n                seed=self.seed_generator,"
}
~~~

**Result 18**

~~~
Edited keras/layers/regularization/gaussian_noise.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "keras/applications/convnext.py",
 "old": "            random_tensor = ops.floor(random_tensor)\n",
 "new": "            # Sample in `floatx()` and only cast the resulting binary mask, so\n            # that the drop rate isn't affected by low precision rounding.\n            random_tensor = ops.cast(ops.floor(random_tensor), x.dtype)\n"
}
~~~

**Result 19**

~~~
Edited keras/applications/convnext.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "        original_policy = dtype_policies.dtype_policy()\n        dtype_policies.set_dtype_policy(\"mixed_bfloat16\")",
 "new": "        original_policy = dtype_policy.dtype_policy()\n        dtype_policy.set_dtype_policy(\"mixed_bfloat16\")"
}
~~~

**Result 20**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "            dtype_policies.set_dtype_policy(original_policy)",
 "new": "            dtype_policy.set_dtype_policy(original_policy)"
}
~~~

**Result 21**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "keras/layers/regularization/gaussian_dropout_test.py",
 "old": "from keras import dtype_policies\nfrom keras import layers\nfrom keras import models\nfrom keras import ops\nfrom keras import testing\n",
 "new": "from keras import layers\nfrom keras import models\nfrom keras import ops\nfrom keras import testing\nfrom keras.dtype_policies import dtype_policy\n"
}
~~~

**Result 22**

~~~
Edited keras/layers/regularization/gaussian_dropout_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "keras/applications/convnext_test.py",
 "old": "        self.assertAllClose(outputs, np.broadcast_to(outputs[:, :1, :1, :1], outputs.shape))",
 "new": "        self.assertAllClose(\n            outputs, np.broadcast_to(outputs[:, :1, :1, :1], outputs.shape)\n        )"
}
~~~

**Result 23**

~~~
Edited keras/applications/convnext_test.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; for b in tensorflow jax; do KERAS_BACKEND=$b python -m pytest -q keras/layers/regularization keras/applications/convnext_test.py keras/layers/attention keras/layers/rnn 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed|failed\" | cut -c1-220; done\ncat > /tmp/t.py <<'E'\nimport keras, numpy as np\nkeras.mixed_precision.set_global_policy(\"mixed_bfloat16\")\nm=keras.applications.ConvNeXtTiny(weights=None,include_top=False,input_shape=(32,32,3),pooling=\"avg\")\nprint(m(np.ones((2,32,32,3)),training=True).dtype)\nE\nfor b in tensorflow jax; do KERAS_BACKEND=$b PYTHONPATH=/testbed python /tmp/t.py 2>&1 | tail -2; done; git status --short; git diff keras/applications/convnext.py",
 "timeout_s": 1500
}
~~~

**Result 24**

~~~
exit code 0, 87.5s
============================= 163 passed in 21.60s =============================
============================= 163 passed in 52.94s =============================
    keras.mixed_precision.set_global_policy("mixed_bfloat16")
AttributeError: module 'keras' has no attribute 'mixed_precision'
    keras.mixed_precision.set_global_policy("mixed_bfloat16")
AttributeError: module 'keras' has no attribute 'mixed_precision'
 M keras/applications/convnext.py
 M keras/layers/regularization/alpha_dropout_test.py
 M keras/layers/regularization/dropout_test.py
 M keras/layers/regularization/gaussian_dropout.py
 M keras/layers/regularization/gaussian_dropout_test.py
 M keras/layers/regularization/gaussian_noise.py
 M keras/layers/regularization/gaussian_noise_test.py
?? keras/applications/convnext_test.py
diff --git a/keras/applications/convnext.py b/keras/applications/convnext.py
index f658a2da1..580a8ca5a 100644
--- a/keras/applications/convnext.py
+++ b/keras/applications/convnext.py
@@ -164,7 +164,9 @@ class StochasticDepth(Layer):
             keep_prob = 1 - self.drop_path_rate
             shape = (ops.shape(x)[0],) + (1,) * (len(ops.shape(x)) - 1)
             random_tensor = keep_prob + random.uniform(shape, 0, 1)
-            random_tensor = ops.floor(random_tensor)
+            # Sample in `floatx()` and only cast the resulting binary mask, so
+            # that the drop rate isn't affected by low precision rounding.
+            random_tensor = ops.cast(ops.floor(random_tensor), x.dtype)
             return (x / keep_prob) * random_tensor
         return x


~~~

**Assistant**

~~~
The end-to-end ConvNeXt script failed only because I used the wrong API path, so I'm rerunning it.
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; sed -i 's/keras.mixed_precision.set_global_policy/keras.config.set_dtype_policy/' /tmp/t.py\nfor b in tensorflow jax; do KERAS_BACKEND=$b PYTHONPATH=/testbed python /tmp/t.py 2>&1 | tail -2; done; rm /tmp/t.py",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 5.5s
    keras.config.set_dtype_policy("mixed_bfloat16")
AttributeError: module 'keras' has no attribute 'config'
    keras.config.set_dtype_policy("mixed_bfloat16")
AttributeError: module 'keras' has no attribute 'config'

~~~

#### 26. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/t.py <<'E'\nimport numpy as np\nfrom keras.dtype_policies.dtype_policy import set_dtype_policy\nfrom keras.applications.convnext import ConvNeXtTiny\nset_dtype_policy(\"mixed_bfloat16\")\nm=ConvNeXtTiny(weights=None,include_top=False,input_shape=(32,32,3),pooling=\"avg\")\nprint(m(np.ones((2,32,32,3)),training=True).dtype)\nE\nfor b in tensorflow jax; do KERAS_BACKEND=$b PYTHONPATH=/testbed python /tmp/t.py 2>&1 | tail -2; done; rm /tmp/t.py",
 "timeout_s": 900
}
~~~

**Result 26**

~~~
exit code 0, 16.8s
WARNING:tensorflow:6 out of the last 6 calls to <function conv.<locals>._conv_xla at 0x7fff7c2c6c10> triggered tf.function retracing. Tracing is expensive and the excessive number of tracings could be due to (1) creating @tf.function repeatedly in a loop, (2) passing tensors with different shapes, (3) passing Python objects instead of tensors. For (1), please define your @tf.function outside of the loop. For (2), @tf.function has reduce_retracing=True option that can avoid unnecessary retracing. For (3), please refer to https://www.tensorflow.org/guide/function#controlling_retracing and https://www.tensorflow.org/api_docs/python/tf/function for  more details.
<dtype: 'bfloat16'>
bfloat16

~~~

**Assistant**

~~~
`GaussianDropout` now works under `mixed_bfloat16`, and under every other dtype policy I tried. You no longer need the `K.set_floatx('bfloat16')` workaround.

**Cause:** the layer drew its noise in `floatx()` (float32) and then multiplied it with inputs already cast to bfloat16. TensorFlow raised the error you saw. JAX didn't fail, but it silently returned float32.

**Fix:**
- **`GaussianDropout`:** the noise is now drawn in the layer's compute dtype.
- **`GaussianNoise`:** it had the same bug and gets the same fix.
- **`StochasticDepth` (in `keras/applications/convnext.py`):** it also had the bug, so ConvNeXt failed under mixed precision when called with `training=True`. Here I still sample in `floatx()` and cast only the final 0/1 mask, so low-precision rounding doesn't change the drop rate.

`Dropout`, the `SpatialDropout` layers and `AlphaDropout` were already correct, so I left them alone.

**Tests:** the new tests cover:
- a `fit` run with your global `mixed_bfloat16` setup
- all three fixed layers under mixed and pure bfloat16/float16 and float32
- `training=True` runs for `Dropout` and `AlphaDropout`

The new tests for the three layers failed before the fix. All 163 tests in the regularization, attention, RNN and new ConvNeXt test files pass on both TensorFlow and JAX. A full ConvNeXtTiny training-mode call under `mixed_bfloat16` also returns bfloat16 on both. I didn't run the rest of the test suite, and PyTorch isn't installed here, so that backend is untested.
~~~

Session completed.
