# huggingface__transformers-23223

Local evaluation result: resolved.

Submitted patch SHA-256: `d205fb531bec0444077c12bfceaccfebcaecdd1b584e13b78f39166197077e57`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "is_batched\b" src/transformers --include=*.py | grep -v "tokenization\|if is_batched\|if not is_batched"; python -c 'import transformers,torch; print(transformers.__file__)'; grep -rln "FeatureExtractionTestMixin\|SequenceFeatureExtractionTest" tests
~~~

#### 2. bash

~~~
cd /testbed; sed -n 80,260p src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py; cat tests/models/wav2vec2/test_feature_extraction_wav2vec2.py
~~~

**Result 1**

~~~
exit code 0, 6.6s
9088fcae8 Bring back the PR `Refactor doctests + add CI` to `main` (#23271)
b2846afda Remove missplaced test file (#23275)
6d6b7c923 Fix link displayed for custom tools (#23274)
src/transformers/models/speecht5/feature_extraction_speecht5.py:310:        is_batched = bool(
src/transformers/models/speecht5/modeling_speecht5.py:3231:        is_batched = spectrogram.dim() == 3
src/transformers/models/efficientformer/image_processing_efficientformer.py:36:    is_batched,
src/transformers/models/deta/image_processing_deta.py:43:    is_batched,
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:184:        is_batched = bool(
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:203:        is_batched = bool(
src/transformers/models/whisper/feature_extraction_whisper.py:206:        is_batched = bool(
src/transformers/models/clap/feature_extraction_clap.py:315:        is_batched = bool(
src/transformers/models/mask2former/image_processing_mask2former.py:40:    is_batched,
src/transformers/models/tvlt/feature_extraction_tvlt.py:179:        is_batched = bool(
src/transformers/models/bridgetower/image_processing_bridgetower.py:32:    is_batched,
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:163:        is_batched = bool(
src/transformers/models/mctct/feature_extraction_mctct.py:234:        is_batched = bool(
src/transformers/models/markuplm/feature_extraction_markuplm.py:162:        is_batched = bool(isinstance(html_strings, (list, tuple)) and (isinstance(html_strings[0], str)))
src/transformers/image_utils.py:93:def is_batched(img):
/testbed/src/transformers/__init__.py
tests/models/speecht5/test_feature_extraction_speecht5.py
tests/models/wav2vec2/test_feature_extraction_wav2vec2.py
tests/models/speech_to_text/test_feature_extraction_speech_to_text.py
tests/models/whisper/test_feature_extraction_whisper.py
tests/models/clap/test_feature_extraction_clap.py
tests/models/tvlt/test_feature_extraction_tvlt.py
tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py
tests/models/mctct/test_feature_extraction_mctct.py
tests/test_sequence_feature_extraction_common.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
    @staticmethod
    def zero_mean_unit_var_norm(
        input_values: List[np.ndarray], attention_mask: List[np.ndarray], padding_value: float = 0.0
    ) -> List[np.ndarray]:
        """
        Every array in the list is normalized to have zero mean and unit variance
        """
        if attention_mask is not None:
            attention_mask = np.array(attention_mask, np.int32)
            normed_input_values = []

            for vector, length in zip(input_values, attention_mask.sum(-1)):
                normed_slice = (vector - vector[:length].mean()) / np.sqrt(vector[:length].var() + 1e-7)
                if length < normed_slice.shape[0]:
                    normed_slice[length:] = padding_value

                normed_input_values.append(normed_slice)
        else:
            normed_input_values = [(x - x.mean()) / np.sqrt(x.var() + 1e-7) for x in input_values]

        return normed_input_values

    def __call__(
        self,
        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        truncation: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        sampling_rate: Optional[int] = None,
        **kwargs,
    ) -> BatchFeature:
        """
        Main method to featurize and prepare for the model one or several sequence(s).

        Args:
            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrays or a list of list of float values.
            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `False`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                - `True` or `'longest'`: Pad to the longest sequence in the batch (or no padding if only a single
                  sequence if provided).
                - `'max_length'`: Pad to a maximum length specified with the argument `max_length` or to the maximum
                  acceptable input length for the model if that argument is not provided.
                - `False` or `'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of different
                  lengths).
            max_length (`int`, *optional*):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (`bool`):
                Activates truncation to cut input sequences longer than *max_length* to *max_length*.
            pad_to_multiple_of (`int`, *optional*):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                `>= 7.5` (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (`bool`, *optional*):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                [What are attention masks?](../glossary#attention-mask)

                <Tip>

                Wav2Vec2 models that have set `config.feat_extract_norm == "group"`, such as
                [wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base-960h), have **not** been trained using
                `attention_mask`. For such models, `input_values` should simply be padded with 0 and no
                `attention_mask` should be passed.

                For Wav2Vec2 models that have set `config.feat_extract_norm == "layer"`, such as
                [wav2vec2-lv60](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self), `attention_mask` should
                be passed for batched inference.

                </Tip>

            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return Numpy `np.ndarray` objects.
            sampling_rate (`int`, *optional*):
                The sampling rate at which the `raw_speech` input was sampled. It is strongly recommended to pass
                `sampling_rate` at the forward call to prevent silent errors.
            padding_value (`float`, defaults to 0.0):
        """

        if sampling_rate is not None:
            if sampling_rate != self.sampling_rate:
                raise ValueError(
                    f"The model corresponding to this feature extractor: {self} was trained using a sampling rate of"
                    f" {self.sampling_rate}. Please make sure that the provided `raw_speech` input was sampled with"
                    f" {self.sampling_rate} and not {sampling_rate}."
                )
        else:
            logger.warning(
                "It is strongly recommended to pass the ``sampling_rate`` argument to this function. "
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchFeature({"input_values": raw_spe
...[1730 characters omitted]...
sk, padding_value=self.padding_value
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs
# coding=utf-8
# Copyright 2021 HuggingFace Inc.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.


import itertools
import random
import unittest

import numpy as np

from transformers import WAV_2_VEC_2_PRETRAINED_MODEL_ARCHIVE_LIST, Wav2Vec2Config, Wav2Vec2FeatureExtractor
from transformers.testing_utils import require_torch, slow

from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin


global_rng = random.Random()


def floats_list(shape, scale=1.0, rng=None, name=None):
    """Creates a random float32 tensor"""
    if rng is None:
        rng = global_rng

    values = []
    for batch_idx in range(shape[0]):
        values.append([])
        for _ in range(shape[1]):
            values[-1].append(rng.random() * scale)

    return values


class Wav2Vec2FeatureExtractionTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        min_seq_length=400,
        max_seq_length=2000,
        feature_size=1,
        padding_value=0.0,
        sampling_rate=16000,
        return_attention_mask=True,
        do_normalize=True,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.min_seq_length = min_seq_length
        self.max_seq_length = max_seq_length
        self.seq_length_diff = (self.max_seq_length - self.min_seq_length) // (self.batch_size - 1)
        self.feature_size = feature_size
        self.padding_value = padding_value
        self.sampling_rate = sampling_rate
        self.return_attention_mask = return_attention_mask
        self.do_normalize = do_normalize

    def prepare_feat_extract_dict(self):
        return {
            "feature_size": self.feature_size,
            "padding_value": self.padding_value,
            "sampling_rate": self.sampling_rate,
            "return_attention_mask": self.return_attention_mask,
            "do_normalize": self.do_normalize,
        }

    def prepare_inputs_for_common(self, equal_length=False, numpify=False):
        def _flatten(list_of_lists):
            return list(itertools.chain(*list_of_lists))

        if equal_length:
            speech_inputs = floats_list((self.batch_size, self.max_seq_length))
        else:
            # make sure that inputs increase in size
            speech_inputs = [
                _flatten(floats_list((x, self.feature_size)))
                for x in range(self.min_seq_length, self.max_seq_length, self.seq_length_diff)
            ]

        if numpify:
            speech_inputs = [np.asarray(x) for x in speech_inputs]

        return speech_inputs


class Wav2Vec2FeatureExtractionTest(SequenceFeatureExtractionTestMixin, unittest.TestCase):
    feature_extraction_class = Wav2Vec2FeatureExtractor

    def setUp(self):
        self.feat_extract_tester = Wav2Vec2FeatureExtractionTester(self)

    def _check_zero_mean_unit_variance(self, input_vector):
        self.assertTrue(np.all(np.mean(input_vector, axis=0) < 1e-3))
        self.assertTrue(np.all(np.abs(np.var(input_vector, axis=0) - 1) < 1e-3))

    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_sequences_1 = feat_extract(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feat_extract(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_zero_mean_unit_variance_normalization_np(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 1600, None]
        for max_length, padding in zip(max_lengths, paddings):
            processed = feat_extract(speech_inputs, padding=padding, max_length=max_length, return_tensors="np")
            input_values = processed.input_values

            self._check_zero_mean_unit_variance(input_values[0][:800])
            self.assertTrue(input_values[0][800:].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_values[1][:1000])
            self.assertTrue(input_values[0][1000:].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_values[2][:1200])

    def test_zero_mean_unit_variance_normalization(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        lengths = range(800, 1400, 200)
        speech_inputs = [floats_list((1, x))[0] for x in lengths]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 1600, None]

        for max_length, padding in zip(max_lengths, paddings):
            processed = feat_extract(speech_inputs, max_length=max_length, padding=padding)
            input_values = processed.input_values

            self._check_zero_mean_unit_variance(input_values[0][:800])
            self._check_zero_mean_unit_variance(input_values[1][:1000])
            self._check_zero_mean_unit_variance(input_values[2][:1200])

    def test_zero_mean_unit_variance_normalization_trunc_np_max_length(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=1000, padding="max_length", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1])
        self._check_zero_mean_unit_variance(input_values[2])

    def test_zero_mean_unit_variance_normalization_trunc_np_longest(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=1000, padding="longest", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1, :1000])
        self._check_zero_mean_unit_variance(input_values[2])

        # make sure that if max_length < longest -> then pad to max_length
        self.assertTrue(input_values.shape == (3, 1000))

        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=2000, padding="longest", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1, :1000])
        self._check_zero_mean_unit_variance(input_values[2])

        # make sure that if max_length > longest -> then pad to longest
        self.assertTrue(input_values.shape == (3, 1200))

    @require_torch
    def test_double_precision_pad(self):
        import torch

        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        np_speech_inputs = np.random.rand(100).astype(np.float64)
        py_speech_inputs = np_speech_inputs.tolist()

        for inputs in [py_speech_inputs, np_speech_inputs]:
            np_processed = feature_extractor.pad([{"input_values": inputs}], return_tensors="np")
            self.assertTrue(np_processed.input_values.dtype == np.float32)
            pt_processed = feature_extractor.pad([{"input_values": inputs}], return_tensors="pt")
            self.assertTrue(pt_processed.input_values.dtype == torch.float32)

    @slow
    @require_torch
    def test_pretrained_checkpoints_are_set_correctly(self):
        # this test makes sure that models that are using
        # group norm don't have their feature extractor return the
        # attention_mask
        for model_id in WAV_2_VEC_2_PRETRAINED_MODEL_ARCHIVE_LIST:
            config = Wav2Vec2Config.from_pretrained(model_id)
            feat_extract = Wav2Vec2FeatureExtractor.from_pretrained(model_id)

            # only "layer" feature extraction norm should make use of
            # attention_mask
            self.assertEqual(feat_extract.return_attention_mask, config.feat_extract_norm == "layer")

~~~

#### 3. bash

~~~
cd /testbed; for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct; do F=src/transformers/models/$f/feature_extraction_$f.py; echo "=== $F"; L=$(grep -n "is_batched = bool" $F | cut -d: -f1); sed -n "$((L-3)),$((L+75))p" $F; done; sed -n 180,240p src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
~~~

**Result 3**

~~~
exit code 0, 1.1s
=== src/transformers/models/speecht5/feature_extraction_speecht5.py
        return_tensors: Optional[Union[str, TensorType]] = None,
        **kwargs,
    ) -> BatchFeature:
        is_batched = bool(
            isinstance(speech, (list, tuple))
            and (isinstance(speech[0], np.ndarray) or isinstance(speech[0], (tuple, list)))
        )

        if is_batched:
            speech = [np.asarray(speech, dtype=np.float32) for speech in speech]
        elif not is_batched and not isinstance(speech, np.ndarray):
            speech = np.asarray(speech, dtype=np.float32)
        elif isinstance(speech, np.ndarray) and speech.dtype is np.dtype(np.float64):
            speech = speech.astype(np.float32)

        # always return batch
        if not is_batched:
            speech = [speech]

        # needed to make pad() work on spectrogram inputs
        feature_size_hack = self.feature_size

        # convert into correct format for padding
        if is_target:
            features = [self._extract_mel_features(waveform) for waveform in speech]
            encoded_inputs = BatchFeature({"input_values": features})
            self.feature_size = self.num_mel_bins
        else:
            encoded_inputs = BatchFeature({"input_values": speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask,
            **kwargs,
        )

        self.feature_size = feature_size_hack

        # convert input values to correct format
        input_values = padded_inputs["input_values"]
        if not isinstance(input_values[0], np.ndarray):
            padded_inputs["input_values"] = [np.asarray(array, dtype=np.float32) for array in input_values]
        elif (
            not isinstance(input_values, np.ndarray)
            and isinstance(input_values[0], np.ndarray)
            and input_values[0].dtype is np.dtype(np.float64)
        ):
            padded_inputs["input_values"] = [array.astype(np.float32) for array in input_values]
        elif isinstance(input_values, np.ndarray) and input_values.dtype is np.dtype(np.float64):
            padded_inputs["input_values"] = input_values.astype(np.float32)

        # convert attention_mask to correct format
        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        # zero-mean and unit-variance normalization
        if not is_target and self.do_normalize:
            attention_mask = (
                attention_mask
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                else None
            )
            padded_inputs["input_values"] = self.zero_mean_unit_var_norm(
                padded_inputs["input_values"], attention_mask=attention_mask, padding_value=self.padding_value
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs

    def to_dict(self) -> Dict[str, Any]:
        output = super().to_dict()

=== src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        if is_batched:
            raw_speech = [np.asarray(speech, dtype=np.float32) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float32)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float32)

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # extract fbank features
        features = [self._extract_fbank_features(waveform) for waveform in raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchFeature({"input_features": features})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask,
            **kwargs,
        )

        # make sure list is in array format
        input_features = padded_inputs.get("input_features")
        if isinstance(input_features[0], list):
            padded_inputs["input_features"] = [np.asarray(feature, dtype=np.float32) for feature in input_features]

        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        # Utterance-level cepstral mean and variance normalization
        if self.do_ceptral_normalize:
            attention_mask = (
                np.array(attention_mask, dtype=np.int32)
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                else None
            )
            padded_inputs["input_features"] = self.normalize(
                padded_inputs["input_features"], attention_mask=attention_mask
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs
=== src/transformers/models/whisper/feature_extraction_whisper.py
                "Failing to do so can
...[4429 characters omitted]...
and_idx] = True

        if isinstance(input_mel[0], List):
            input_mel = [np.asarray(feature, dtype=np.float64) for feature in input_mel]

        # is_longer is a list of bool
        is_longer = [[longer] for longer in is_longer]

        input_features = {"input_features": input_mel, "is_longer": is_longer}
        input_features = BatchFeature(input_features)

        if return_tensors is not None:
            input_features = input_features.convert_to_tensors(return_tensors)

        return input_features
=== src/transformers/models/tvlt/feature_extraction_tvlt.py
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )
        if is_batched:
            raw_speech = [np.asarray([speech], dtype=np.float32).T for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float32)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float32)
        # always return batch
        if not is_batched:
            raw_speech = [np.asarray([raw_speech]).T]

        # Convert audio signals to log mel spectrograms, truncate by time axis
        audio_features = [
            self._np_extract_fbank_features(waveform.squeeze()).T[: self.spectrogram_length] for waveform in raw_speech
        ]
        if isinstance(audio_features[0], List):
            audio_features = [np.asarray(feature, dtype=np.float32) for feature in audio_features]

        # Create audio attention mask
        max_patch_len = max(
            [ceil(feature.shape[0] / self.patch_size[0]) * self.freq_len for feature in audio_features]
        )  # The maximum number of audio patches in a batch
        if return_attention_mask:
            audio_mask = [
                (ceil(feature.shape[0] / self.patch_size[0]) * self.freq_len) * [1]
                + (max_patch_len - ceil(feature.shape[0] / self.patch_size[0]) * self.freq_len) * [0]
                for feature in audio_features
            ]
            audio_mask = np.array(audio_mask).astype(np.float32)

        # convert into correct format for padding
        max_time_len = max_patch_len // self.freq_len * self.patch_size[0]  # The maximum audio size in a batch
        padded_audio_features = np.ones([len(audio_features), 1, max_time_len, self.feature_size]).astype(np.float32)
        padded_audio_features = padded_audio_features * self.padding_value
        for i in range(len(audio_features)):
            feature = audio_features[i]
            padded_audio_features[i, :, : feature.shape[0], :] = feature

        # return as BatchFeature
        if return_attention_mask:
            data = {"audio_values": padded_audio_features, "audio_mask": audio_mask}
        else:
            data = {"audio_values": padded_audio_features}

        encoded_inputs = BatchFeature(data=data, tensor_type=return_tensors)
        return encoded_inputs
=== src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        if is_batched:
            raw_speech = [np.asarray(speech, dtype=np.float32) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float32)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float32)

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # extract fbank features and pad/truncate to max_length
        features = [self._extract_fbank_features(waveform, max_length=self.max_length) for waveform in raw_speech]

        # convert into BatchFeature
        padded_inputs = BatchFeature({"input_values": features})

        # make sure list is in array format
        input_values = padded_inputs.get("input_values")
        if isinstance(input_values[0], list):
            padded_inputs["input_values"] = [np.asarray(feature, dtype=np.float32) for feature in input_values]

        # normalization
        if self.do_normalize:
            padded_inputs["input_values"] = [self.normalize(feature) for feature in input_values]

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs
=== src/transformers/models/mctct/feature_extraction_mctct.py
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        if is_batched:
            raw_speech = [np.asarray(speech, dtype=np.float32) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float32)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float32)

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # extract fbank features
        features = [self._extract_mfsc_features(one_waveform) for one_waveform in raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchFeature({"input_features": features})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=True,
            **kwargs,
        )
        # make sure list is in array format
        input_features = padded_inputs.get("input_features")
        if isinstance(input_features[0], list):
            padded_inputs["input_features"] = [np.asarray(feature, dtype=np.float32) for feature in input_features]

        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        if self.normalize_means or self.normalize_vars:
            attention_mask = (
                np.array(attention_mask, dtype=np.int32)
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                and padding
                else None
            )
            padded_inputs["input_features"] = self.normalize(
                padded_inputs["input_features"], attention_mask=attention_mask
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs
                "It is strongly recommended to pass the ``sampling_rate`` argument to this function. "
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchFeature({"input_values": raw_speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask,
        )

        # convert input values to correct format
        input_values = padded_inputs["input_values"]
        if not isinstance(input_values[0], np.ndarray):
            padded_inputs["input_values"] = [np.asarray(array, dtype=np.float32) for array in input_values]
        elif (
            not isinstance(input_values, np.ndarray)
            and isinstance(input_values[0], np.ndarray)
            and input_values[0].dtype is np.dtype(np.float64)
        ):
            padded_inputs["input_values"] = [array.astype(np.float32) for array in input_values]
        elif isinstance(input_values, np.ndarray) and input_values.dtype is np.dtype(np.float64):
            padded_inputs["input_values"] = input_values.astype(np.float32)

        # convert attention_mask to correct format
        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        # zero-mean and unit-variance normalization
        if self.do_normalize:
            attention_mask = (
                attention_mask
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                else None
            )
            padded_inputs["input_values"] = self.zero_mean_unit_var_norm(
                padded_inputs["input_values"], attention_mask=attention_mask, padding_value=self.padding_value
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs

~~~

#### 4. bash

~~~
cd /testbed; for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct; do F=src/transformers/models/$f/feature_extraction_$f.py; echo "=== $F"; grep -n "^import\|^from\|List\[np.ndarray\]" $F;  sed -n "/def _extract_fbank/,/return/p;/def _np_extract/,/return/p;/def _extract_mfsc/,/return/p" $F; done; ls src/transformers/models/*/feature_extraction*.py | xargs grep -ln "raw_speech\|raw_audio\|audio" ; sed -n 230,330p src/transformers/models/speecht5/feature_extraction_speecht5.py
~~~

#### 5. bash

~~~
cd /testbed; for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct; do F=tests/models/$f/test_feature_extraction_$f.py; echo "=== $F"; sed -n "/def test_call/,/^    def test_[^c]/p" $F; done
~~~

**Result 4**

~~~
exit code 0, 1.4s
=== src/transformers/models/speecht5/feature_extraction_speecht5.py
17:import warnings
18:from typing import Any, Dict, List, Optional, Union
20:import numpy as np
21:import torch
23:from ...audio_utils import mel_filter_bank, optimal_fft_length, spectrogram
24:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
25:from ...feature_extraction_utils import BatchFeature
26:from ...utils import PaddingStrategy, TensorType, logging
143:        input_values: List[np.ndarray], attention_mask: List[np.ndarray], padding_value: float = 0.0
144:    ) -> List[np.ndarray]:
184:        audio: Optional[Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]]] = None,
185:        audio_target: Optional[Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]]] = None,
202:            audio (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`, *optional*):
205:            audio_target (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`, *optional*):
300:        speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
=== src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
19:from typing import List, Optional, Union
21:import numpy as np
22:import torch
23:import torchaudio.compliance.kaldi as ta_kaldi
25:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
26:from ...feature_extraction_utils import BatchFeature
27:from ...utils import PaddingStrategy, TensorType, logging
118:        self, input_features: List[np.ndarray], attention_mask: Optional[np.ndarray] = None
119:    ) -> List[np.ndarray]:
128:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
142:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
    def _extract_fbank_features(
        self,
        waveform: np.ndarray,
    ) -> np.ndarray:
        """
        Get mel-filter bank features using TorchAudio. Note that TorchAudio requires 16-bit signed integers as inputs
        and hence the waveform should not be normalized before feature extraction.
        """
        waveform = waveform * (2**15)  # Kaldi compliance: 16-bit signed integers
        waveform = torch.from_numpy(waveform).unsqueeze(0)
        features = ta_kaldi.fbank(waveform, num_mel_bins=self.num_mel_bins, sample_frequency=self.sampling_rate)
        return features.numpy()
=== src/transformers/models/whisper/feature_extraction_whisper.py
18:import copy
19:from typing import Any, Dict, List, Optional, Union
21:import numpy as np
23:from ...audio_utils import mel_filter_bank, spectrogram, window_function
24:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
25:from ...feature_extraction_utils import BatchFeature
26:from ...utils import TensorType, logging
116:        input_values: List[np.ndarray], attention_mask: List[np.ndarray], padding_value: float = 0.0
117:    ) -> List[np.ndarray]:
138:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
153:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
    def _np_extract_fbank_features(self, waveform: np.array) -> np.ndarray:
        """
        Compute the log-mel spectrogram of the provided audio, gives similar results to Whisper's original torch
        implementation with 1e-5 tolerance.
        """
        log_spec = spectrogram(
            waveform,
            window_function(self.n_fft, "hann"),
            frame_length=self.n_fft,
            hop_length=self.hop_length,
            power=2.0,
            mel_filters=self.mel_filters,
            log_mel="log10",
        )
        log_spec = log_spec[:, :-1]
        log_spec = np.maximum(log_spec, log_spec.max() - 8.0)
        log_spec = (log_spec + 4.0) / 4.0
        return log_spec
=== src/transformers/models/clap/feature_extraction_clap.py
18:import copy
19:from typing import Any, Dict, List, Optional, Union
21:import numpy as np
22:import torch
24:from ...audio_utils import mel_filter_bank, spectrogram, window_function
25:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
26:from ...feature_extraction_utils import BatchFeature
27:from ...utils import TensorType, logging
261:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
273:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
    def _np_extract_fbank_features(self, waveform: np.array, mel_filters: Optional[np.array] = None) -> np.ndarray:
        """
        Compute the log-mel spectrogram of the provided `waveform` using the Hann window. In CLAP, two different filter
        banks are used depending on the truncation pattern:
            - `self.mel_filters`: they correspond to the default parameters of `torchaudio` which can be obtained from
              calling `torchaudio.transforms.MelSpectrogram().mel_scale.fb`. These filters are used when `truncation`
              is set to `"fusion"`.
            - `self.mel_filteres_slaney` : they correspond to the default parameters of `librosa` which used
              `librosa.filters.mel` when computing the mel spectrogram. These filters were only used in the original
              implementation when the truncation mode is not `"fusion"`.
        """
        log_mel_spectrogram = spectrogram(
            waveform,
            window_function(self.fft_window_size, "hann"),
            frame_length=self.fft_window_size,
            hop_length=self.hop_length,
            power=2.0,
            mel_filters=mel_filters,
            log_mel="dB",
        )
        return log_mel_spectrogram.T
=== src/transformers/models/tvlt/feature_extraction_tvlt.py
17:from math import ceil
18:from typing import List, Optional, Union
20:import numpy as np
22:from ...audio_utils import mel_filter_bank, spectrogram, window_function
23:from ...feature_extraction_sequence_utils import BatchFeature, SequenceFeatureExtractor
24:from ...utils import TensorType, logging
118:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
130:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
    def _np_extract_fbank_features(self, waveform: np.array) -> np.ndarray:
        """
        Compute the log-mel spectrogram of the provided audio, gives similar results to Whisper's original torch
        implementation with 1e-5 tolerance.
        """
        log_spec = spectrogram(
            waveform,
            window_function(self.n_fft, "hann"),
            frame_length=self.n_fft,
            hop_length=self.hop_length,
            power=2.0,
            mel_filters=self.mel_filters.T,
            log_mel="dB",
            db_range=80.0,
        )
        log_spec = log_spec[:, :-1]
        log_spec = log_spec - 20.0
        log_spec = np.clip(log_spec / 40.0, -2.0, 0.0) + 1.0
        return log_spec
=== src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py
19:from typing import List, Optional, Union
21:import numpy as np
22:import torch
23:import torchaudio.compliance.kaldi as ta_kaldi
25:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
26:from ...feature_extraction_utils import BatchFeature
27:from ...utils import TensorType, logging
127:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
136:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
    def _extract_fbank_features(
        self,
        waveform: np.ndarray,
        max_length: int,
    ) -> np.ndarray:
        """
        Get mel-filter bank features using TorchAudio. Note that TorchAudio requires 16-bit signed integers as inputs
        and hence the waveform should not be normalized before feature extraction.
        """
        # waveform = waveform * (2**15)  # Kaldi compliance: 16-bit signed integers
        waveform = torch.from_numpy(waveform).unsqueeze(0)
        fbank = ta_kaldi.fbank(
            waveform,
            htk_compat=True,
            sample_frequency=self.sampling_rate,
            use_energy=False,
            window_type="hanning",
            num_mel_bins=self.num_mel_bins,
            dither=0.0,
            frame_shift=10,
        )

        n_frames = fbank.shape[0]
        difference = max_length - n_frames

        # pad or truncate, depending on difference
        if difference > 0:
            pad_module = torch.nn.ZeroPad2d((0, 0, 0, difference))
            fbank = pad_module(fbank)
        elif difference < 0:
            fbank = fbank[0:max_length, :]

        fbank = fbank.numpy()

        return fbank
=== src/transformers/models/mctct/feature_extraction_mctct.py
19:from typing import List, Optional, Union
21:import numpy as np
22:import torch
24:from ...audio_utils import mel_filter_bank, optimal_fft_length, spectrogram
25:from ...feature_extraction_sequence_utils import SequenceFeatureExtractor
26:from ...feature_extraction_utils import BatchFeature
27:from ...file_utils import PaddingStrategy, TensorType
28:from ...utils import logging
159:        self, input_features: List[np.ndarray], attention_mask: Optional[np.ndarray] = None
160:    ) -> List[np.ndarray]:
166:        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
181:            raw_speech (`torch.Tensor`, `np.ndarray`, `List[float]`, `List[torch.Tensor]`, `List[np.ndarray]`, `List[List[float]]`):
    def _extract_mfsc_features(self, one_waveform: np.array) -> np.ndarray:
        """
        Extracts MFSC Features for one waveform vector (unbatched). Adapted from Flashlight's C++ MFSC code.
        """
        if self.win_function == "hamming_window":
            window = torch.hamming_window(window_length=self.sample_size, periodic=False, alpha=0.54, beta=0.46)
        else:
            window = getattr(torch, self.win_function)()

        window = window.numpy()

        fbanks = mel_filter_bank(
            num_frequency_bins=self.n_freqs,
            num_mel_filters=self.feature_size,
            min_frequency=0.0,
            max_frequency=self.sampling_rate / 2.0,
            sampling_rate=self.sampling_rate,
        )

        msfc_features = spectrogram(
            one_waveform * self.frame_signal_scale,
            window=window,
            frame_length=self.sample_size,
            hop_length=self.sample_stride,
            fft_length=self.n_fft,
            center=False,
            preemphasis=self.preemphasis_coeff,
            mel_filters=fbanks,
            mel_floor=self.mel_floor,
            log_mel="log",
        )
        return msfc_features.T
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py
src/transformers/models/auto/feature_extraction_auto.py
src/transformers/models/clap/feature_extraction_clap.py
src/transformers/models/mctct/feature_extraction_mctct.py
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
src/transformers/models/speecht5/feature_extraction_speecht5.py
src/transformers/models/tvlt/feature_extraction_tvlt.py
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
src/transformers/models/whisper/feature_extraction_whisper.py
                to the specific feature_extractor's default.

                [What are attention masks?](../glossary#attention-mask)

            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return Numpy `np.ndarray` objects.
            sampling_rate (`int`, *optional*):
                The sampling rate at which the `audio` or `audio_target` input was sampled. It is strongly recommended
                to pass `sampling_rate` at the forward call to prevent silent errors.
        """
        if audio is None and audio_target is None:
            raise ValueError("You must provide either `audio` or `audio_target` values.")

        if sampling_rate is not None:
            if sampling_rate != self.sampling_rate:
                raise ValueError(
                    f"The model corresponding to this feature extractor: {self} was trained using a sampling rate of"
                    f" {self.sampling_rate}. Please make sure that the provided audio input was sampled with"
                    f" {self.sampling_rate} and not {sampling_rate}."
                )
        else:
            logger.warning(
                "It is strongly recommended to pass the ``sampling_rate`` argument to this function. "
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        if audio is not None:
            inputs = self._process_audio(
                audio,
                False,
                padding,
                max_length,
                truncation,
                pad_to_multiple_of,
                return_attention_mask,
                return_tensors,
                **kwargs,
            )
        else:
            inputs = None

        if audio_target is not None:
            inputs_target = self._process_audio(
                audio_target,
                True,
                padding,
                max_length,
                truncation,
                pad_to_multiple_of,
                return_attention_mask,
                return_tensors,
                **kwargs,
            )

            if inputs is None:
                return inputs_target
            else:
                inputs["labels"] = inputs_target["input_values"]
                decoder_attention_mask = inputs_target.get("attention_mask")
                if decoder_attention_mask is not None:
                    inputs["decoder_attention_mask"] = decoder_attention_mask

        return inputs

    def _process_audio(
        self,
        speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        is_target: bool = False,
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        truncation: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        **kwargs,
    ) -> BatchFeature:
        is_batched = bool(
            isinstance(speech, (list, tuple))
            and (isinstance(speech[0], np.ndarray) or isinstance(speech[0], (tuple, list)))
        )

        if is_batched:
            speech = [np.asarray(speech, dtype=np.float32) for speech in speech]
        elif not is_batched and not isinstance(speech, np.ndarray):
            speech = np.asarray(speech, dtype=np.float32)
        elif isinstance(speech, np.ndarray) and speech.dtype is np.dtype(np.float64):
            speech = speech.astype(np.float32)

        # always return batch
        if not is_batched:
            speech = [speech]

        # needed to make pad() work on spectrogram inputs
        feature_size_hack = self.feature_size

        # convert into correct format for padding
        if is_target:

~~~

#### 6. bash

~~~
cd /testbed; sed -n 60,260p src/transformers/feature_extraction_sequence_utils.py; grep -n "def to_numpy" -A25 src/transformers/utils/generic.py; git log --oneline -5 -- src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py tests/test_sequence_feature_extraction_common.py
~~~

**Result 5**

~~~
exit code 0, 0.9s
=== tests/models/speecht5/test_feature_extraction_speecht5.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_sequences_1 = feat_extract(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feat_extract(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_zero_mean_unit_variance_normalization_np(self):
    def test_call_target(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 8000, 14000, and 2000
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test feature size
        input_values = feature_extractor(audio_target=np_speech_inputs, padding=True, return_tensors="np").input_values
        self.assertTrue(input_values.ndim == 3)
        self.assertTrue(input_values.shape[-1] == feature_extractor.num_mel_bins)

        # Test not batched input
        encoded_sequences_1 = feature_extractor(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = feature_extractor(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feature_extractor(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = feature_extractor(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_batch_feature_target(self):
=== tests/models/speech_to_text/test_feature_extraction_speech_to_text.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test feature size
        input_features = feature_extractor(np_speech_inputs, padding=True, return_tensors="np").input_features
        self.assertTrue(input_features.ndim == 3)
        self.assertTrue(input_features.shape[-1] == feature_extractor.feature_size)

        # Test not batched input
        encoded_sequences_1 = feature_extractor(speech_inputs[0], return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs[0], return_tensors="np").input_features
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feature_extractor(speech_inputs, return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs, return_tensors="np").input_features
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_cepstral_mean_and_variance_normalization(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 16, None]
        for max_length, padding in zip(max_lengths, paddings):
            inputs = feature_extractor(
                speech_inputs, padding=padding, max_length=max_length, return_attention_mask=True
            )
            input_features = inputs.input_features
            attention_mask = inputs.attention_mask
            fbank_feat_lengths = [np.sum(x) for x in attention_mask]

            self._check_zero_mean_unit_variance(input_features[0][: fbank_feat_lengths[0]])
            self._check_zero_mean_unit_variance(input_features[1][: fbank_feat_lengths[1]])
            self._check_zero_mean_unit_variance(input_features[2][: fbank_feat_lengths[2]])

    def test_cepstral_mean_and_variance_normalization_np(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 16, None]
        for max_length, padding in zip(max_lengths, paddings):
            inputs = feature_extractor(
                speech_inputs, max_length=max_length, padding=padding, return_tensors="np", return_attention_mask=True
            )
            input_features = inputs.input_features
            attention_mask = inputs.attention_mask
            fbank_feat_lengths = [np.sum(x) for x in attention_mas
...[7431 characters omitted]...
t((1, x))[0] for x in range(8000, 14000, 20000)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_audios = feature_extractor(np_speech_inputs[0], return_tensors="np", sampling_rate=44100).audio_values

        self.assertTrue(encoded_audios.ndim == 4)
        self.assertTrue(encoded_audios.shape[-1] == feature_extractor.feature_size)
        self.assertTrue(encoded_audios.shape[-2] <= feature_extractor.spectrogram_length)
        self.assertTrue(encoded_audios.shape[-3] == feature_extractor.num_channels)

        # Test batched
        encoded_audios = feature_extractor(np_speech_inputs, return_tensors="np", sampling_rate=44100).audio_values

        self.assertTrue(encoded_audios.ndim == 4)
        self.assertTrue(encoded_audios.shape[-1] == feature_extractor.feature_size)
        self.assertTrue(encoded_audios.shape[-2] <= feature_extractor.spectrogram_length)
        self.assertTrue(encoded_audios.shape[-3] == feature_extractor.num_channels)

        # Test audio masking
        encoded_audios = feature_extractor(
            np_speech_inputs, return_tensors="np", sampling_rate=44100, mask_audio=True
        ).audio_values

        self.assertTrue(encoded_audios.ndim == 4)
        self.assertTrue(encoded_audios.shape[-1] == feature_extractor.feature_size)
        self.assertTrue(encoded_audios.shape[-2] <= feature_extractor.spectrogram_length)
        self.assertTrue(encoded_audios.shape[-3] == feature_extractor.num_channels)

    def _load_datasamples(self, num_samples):
        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
        # automatic decoding with librispeech
        speech_samples = ds.sort("id").select(range(num_samples))[:num_samples]["audio"]

        return [x["array"] for x in speech_samples]

    def test_integration(self):
=== tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_sequences_1 = feat_extract(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feat_extract(speech_inputs, padding=True, return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs, padding=True, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    @require_torch
    def test_double_precision_pad(self):
=== tests/models/mctct/test_feature_extraction_mctct.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 12000
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test feature size
        input_features = feature_extractor(np_speech_inputs, padding=True, return_tensors="np").input_features
        self.assertTrue(input_features.ndim == 3)
        self.assertTrue(input_features.shape[-1] == feature_extractor.feature_size)

        # Test not batched input
        encoded_sequences_1 = feature_extractor(speech_inputs[0], return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs[0], return_tensors="np").input_features
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feature_extractor(speech_inputs, return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs, return_tensors="np").input_features
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_cepstral_mean_and_variance_normalization(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 16, None]
        for max_length, padding in zip(max_lengths, paddings):
            inputs = feature_extractor(
                speech_inputs,
                padding=padding,
                max_length=max_length,
                return_attention_mask=True,
                truncation=max_length is not None,  # reference to #16419
            )
            input_features = inputs.input_features
            attention_mask = inputs.attention_mask
            fbank_feat_lengths = [np.sum(x) for x in attention_mask]
            self._check_zero_mean_unit_variance(input_features[0][: fbank_feat_lengths[0]])
            self._check_zero_mean_unit_variance(input_features[1][: fbank_feat_lengths[1]])
            self._check_zero_mean_unit_variance(input_features[2][: fbank_feat_lengths[2]])

    def test_cepstral_mean_and_variance_normalization_np(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 16, None]
        for max_length, padding in zip(max_lengths, paddings):
            inputs = feature_extractor(
                speech_inputs,
                max_length=max_length,
                padding=padding,
                return_tensors="np",
                return_attention_mask=True,
                truncation=max_length is not None,
            )
            input_features = inputs.input_features
            attention_mask = inputs.attention_mask
            fbank_feat_lengths = [np.sum(x) for x in attention_mask]

            self._check_zero_mean_unit_variance(input_features[0][: fbank_feat_lengths[0]])
            self.assertTrue(input_features[0][fbank_feat_lengths[0] :].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_features[1][: fbank_feat_lengths[1]])
            self.assertTrue(input_features[0][fbank_feat_lengths[1] :].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_features[2][: fbank_feat_lengths[2]])

    def test_cepstral_mean_and_variance_normalization_trunc_max_length(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]
        inputs = feature_extractor(
            speech_inputs,
            padding="max_length",
            max_length=4,
            truncation=True,
            return_tensors="np",
            return_attention_mask=True,
        )
        input_features = inputs.input_features
        attention_mask = inputs.attention_mask
        fbank_feat_lengths = np.sum(attention_mask == 1, axis=1)

        self._check_zero_mean_unit_variance(input_features[0, : fbank_feat_lengths[0]])
        self._check_zero_mean_unit_variance(input_features[1])
        self._check_zero_mean_unit_variance(input_features[2])

    def test_cepstral_mean_and_variance_normalization_trunc_longest(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]
        inputs = feature_extractor(
            speech_inputs,
            padding="longest",
            max_length=4,
            truncation=True,
            return_tensors="np",
            return_attention_mask=True,
        )
        input_features = inputs.input_features
        attention_mask = inputs.attention_mask
        fbank_feat_lengths = np.sum(attention_mask == 1, axis=1)

        self._check_zero_mean_unit_variance(input_features[0, : fbank_feat_lengths[0]])
        self._check_zero_mean_unit_variance(input_features[1, : fbank_feat_lengths[1]])
        self._check_zero_mean_unit_variance(input_features[2])

        # make sure that if max_length < longest -> then pad to max_length
        self.assertEqual(input_features.shape, (3, 4, 24))

        speech_inputs = [floats_list((1, x))[0] for x in range(8000, 14000, 2000)]
        inputs = feature_extractor(
            speech_inputs,
            padding="longest",
            max_length=16,
            truncation=True,
            return_tensors="np",
            return_attention_mask=True,
        )
        input_features = inputs.input_features
        attention_mask = inputs.attention_mask
        fbank_feat_lengths = np.sum(attention_mask == 1, axis=1)

        self._check_zero_mean_unit_variance(input_features[0, : fbank_feat_lengths[0]])
        self._check_zero_mean_unit_variance(input_features[1, : fbank_feat_lengths[1]])
        self._check_zero_mean_unit_variance(input_features[2])

        # make sure that if max_length < longest -> then pad to max_length
        self.assertEqual(input_features.shape, (3, 16, 24))

    def test_double_precision_pad(self):

~~~

**Result 6**

~~~
exit code 0, 0.6s
        ],
        padding: Union[bool, str, PaddingStrategy] = True,
        max_length: Optional[int] = None,
        truncation: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
    ) -> BatchFeature:
        """
        Pad input values / input vectors or a batch of input values / input vectors up to predefined length or to the
        max sequence length in the batch.

        Padding side (left/right) padding values are defined at the feature extractor level (with `self.padding_side`,
        `self.padding_value`)

        <Tip>

        If the `processed_features` passed are dictionary of numpy arrays, PyTorch tensors or TensorFlow tensors, the
        result will use the same type unless you provide a different tensor type with `return_tensors`. In the case of
        PyTorch tensors, you will lose the specific device of your tensors however.

        </Tip>

        Args:
            processed_features ([`BatchFeature`], list of [`BatchFeature`], `Dict[str, List[float]]`, `Dict[str, List[List[float]]` or `List[Dict[str, List[float]]]`):
                Processed inputs. Can represent one input ([`BatchFeature`] or `Dict[str, List[float]]`) or a batch of
                input values / vectors (list of [`BatchFeature`], *Dict[str, List[List[float]]]* or *List[Dict[str,
                List[float]]]*) so you can use this method during preprocessing as well as in a PyTorch Dataloader
                collate function.

                Instead of `List[float]` you can have tensors (numpy arrays, PyTorch tensors or TensorFlow tensors),
                see the note above for the return type.
            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `True`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                - `True` or `'longest'`: Pad to the longest sequence in the batch (or no padding if only a single
                  sequence if provided).
                - `'max_length'`: Pad to a maximum length specified with the argument `max_length` or to the maximum
                  acceptable input length for the model if that argument is not provided.
                - `False` or `'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of different
                  lengths).
            max_length (`int`, *optional*):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (`bool`):
                Activates truncation to cut input sequences longer than `max_length` to `max_length`.
            pad_to_multiple_of (`int`, *optional*):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                `>= 7.5` (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (`bool`, *optional*):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                [What are attention masks?](../glossary#attention-mask)
            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return Numpy `np.ndarray` objects.
        """
        # If we have a list of dicts, let's convert it in a dict of lists
        # We do this to allow using this method as a collate_fn function in PyTorch Dataloader
        if isinstance(processed_features, (list, tuple)) and isinstance(processed_features[0], (dict, BatchFeature)):
            processed_features = {
                key: [example[key] for example in processed_features] for key in processed_features[0].keys()
            }

        # The model's main input name, usually `input_values`, has be passed for padding
        if self.model_input_names[0] not in processed_features:
            raise ValueError(
                "You should supply an instance of `transformers.BatchFeature` or list of `transformers.BatchFeature`"
                f" to this method that includes {self.model_input_names[0]}, but you provided"
                f" {list(processed_features.keys())}"
            )

        required_input = processed_features[self.model_input_names[0]]
        return_attention_mask = (
            return_attention_mask if return_attention_mask is not None else self.return_attention_mask
        )

        if not required_input:
            if return_attention_mask:
                processed_features["attention_mask"] = []
            return processed_features

        # If we have PyTorch/TF tensors or lists as inputs, we cast them as Numpy arrays
        # and rebuild them afterwards if no return_tensors is specified
        # Note that we lose the specific device the tensor may be on for PyTorch

        first_element = required_input[0]
        if isinstance(first_element, (list, tuple)):
            # first_element might be an empty list/tuple in some edge cases so we grab the first non empty element.
            index = 0
            while len(required_input[index]) == 0:
                index += 1
            if index < len(required_input):
                first_element = required_input[index][0]

        if return_tensors is None:
            if is_tf_tensor(first_element):
                return_tensors = "tf"
            elif is_torch_tensor(first_element):
                return_tensors = "pt"
            elif isinstance(first_element, (int, float, list, tuple, np.ndarray)):
                return_tensors = "np"
            else:
                raise ValueError(
                    f"type of {first_element} unknown: {type(first_element)}. "
                    "Should be one of a python, numpy, pytorch or tensorflow object."
                )

        for key, value in processed_features.items():
            if isinstance(value[0], (int, float)):
                processed_features[key] = to_numpy(value)
            else:
                processed_features[key] = [to_numpy(v) for v in value]

        # Convert padding_strategy in PaddingStrategy
        padding_strategy = self._get_padding_strategies(padding=padding, max_length=max_length)

        required_input = processed_features[self.model_input_names[0]]

        batch_size = len(required_input)
        if not all(len(v) == batch_size for v in processed_features.values()):
            raise ValueError("Some items in the output dictionary have a different batch size than others.")

        truncated_inputs = []
        for i in range(batch_size):
            inputs = {k: v[i] for k, v in processed_features.items()}
            # truncation
            inputs_slice = self._truncate(
                inputs,
                max_length=max_length,
                pad_to_multiple_of=pad_to_multiple_of,
                truncation=truncation,
            )
            truncated_inputs.append(inputs_slice)

        if padding_strategy == PaddingStrategy.LONGEST:
            # make sure that `max_length` cannot be longer than the longest truncated length
            max_length = max(len(input_slice[self.model_input_names[0]]) for input_slice in truncated_inputs)
            padding_strategy = PaddingStrategy.MAX_LENGTH

        batch_outputs = {}
        for i in range(batch_size):
            # padding
            outputs = self._pad(
                truncated_inputs[i],
                max_length=max_length,
                padding_strategy=padding_strategy,
                pad_to_multiple_of=pad_to_multiple_of,
                return_attention_mask=return_attention_mask,
            )

            for key, value in outputs.items():
                if key not in batch_outputs:
                    batch_outputs[key] = []
                if value.dtype is np.dtype(np.float64):
                    value = value.astype(np.float32)
                batch_outputs[key].append(value)

        return BatchFeature(batch_outputs, tensor_type=return_tensors)

    def _pad(
        self,
        processed_features: Union[Dict[str, np.ndarray], BatchFeature],
        max_length: Optional[int] = None,
        padding_strategy: PaddingStrategy = PaddingStrategy.DO_NOT_PAD,
        pad_to_multiple_of: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
    ) -> dict:
        """
        Pad inputs (on left/right and up to predefined length or max length in the batch)

        Args:
            processed_features (`Union[Dict[str, np.ndarray], BatchFeature]`):
                Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch
                of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
            max_length (`int`, *optional*):
                Maximum length of the returned list and optionally padding length (see below)
            padding_strategy (`PaddingStrategy`, *optional*, default to `PaddingStrategy.DO_NOT_PAD`):
                PaddingStrategy to use for padding.

                - PaddingStrategy.LONGEST Pad to the longest sequence in the batch
                - PaddingStrategy.MAX_LENGTH: Pad to the max length (default)
                - PaddingStrategy.DO_NOT_PAD: Do not pad
                The feature_extractor padding sides are defined in self.padding_side:

                    - 'left': pads on the left of the sequences
                    - 'right': pads on the right of the sequences
            pad_to_multiple_of (`int`, *optional*):
                Integer if set will pad the sequence to a multiple of the provided value. This is especially useful to
                enable the use of Tensor Core on NVIDIA hardware with compute capability `>= 7.5` (Volta), or on TPUs
                which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (`bool`, *optional*):
                Set to False to avoid returning attention mask (default: set to model specifics)
        """
        required_input = processed_features[self.model_input_names[0]]
219:def to_numpy(obj):
220-    """
221-    Convert a TensorFlow tensor, PyTorch tensor, Numpy array or python list to a Numpy array.
222-    """
223-    if isinstance(obj, (dict, UserDict)):
224-        return {k: to_numpy(v) for k, v in obj.items()}
225-    elif isinstance(obj, (list, tuple)):
226-        return np.array(obj)
227-    elif is_tf_tensor(obj):
228-        return obj.numpy()
229-    elif is_torch_tensor(obj):
230-        return obj.detach().cpu().numpy()
231-    elif is_jax_tensor(obj):
232-        return np.asarray(obj)
233-    else:
234-        return obj
235-
236-
237-class ModelOutput(OrderedDict):
238-    """
239-    Base class for all model outputs as dataclass. Has a `__getitem__` that allows indexing by integer or slice (like a
240-    tuple) or strings (like a dictionary) that will ignore the `None` attributes. Otherwise behaves like a regular
241-    python dictionary.
242-
243-    <Tip warning={true}>
244-
5e8c8eb5b Apply ruff flake8-comprehensions (#21694)
6f79d2644 Update quality tooling for formatting (#21480)
9b42c68f7 hertz is already per second (#21188)
9b468a7cd workaround documentation rendering bug (#21189)
331ea019d Remove unneded words from audio-related feature extractors (#19405)

~~~

#### 7. bash

~~~
cd /testbed; for f in whisper clap; do F=tests/models/$f/test_feature_extraction_$f.py; echo "=== $F"; sed -n "/def test_call/,/^    def test_[^c]/p" $F; F=src/transformers/models/$f/feature_extraction_$f.py;  L=$(grep -n "is_batched = bool" $F | cut -d: -f1); sed -n "$((L-3)),$((L+30))p" $F; done; grep -rn "raw_speech\[0\]\|raw_audio\[0\]\|is_batched = bool" src templates examples --include=*.py; grep -n "def is_tensor" -A28 src/transformers/utils/generic.py; sed -n 15,32p src/transformers/feature_extraction_sequence_utils.py
~~~

**Result 7**

~~~
exit code 0, 1.6s
=== tests/models/whisper/test_feature_extraction_whisper.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test feature size
        input_features = feature_extractor(np_speech_inputs, padding="max_length", return_tensors="np").input_features
        self.assertTrue(input_features.ndim == 3)
        self.assertTrue(input_features.shape[-1] == feature_extractor.nb_max_frames)
        self.assertTrue(input_features.shape[-2] == feature_extractor.feature_size)

        # Test not batched input
        encoded_sequences_1 = feature_extractor(speech_inputs[0], return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs[0], return_tensors="np").input_features
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feature_extractor(speech_inputs, return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs, return_tensors="np").input_features
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

        # Test truncation required
        speech_inputs = [floats_list((1, x))[0] for x in range(200, (feature_extractor.n_samples + 500), 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        speech_inputs_truncated = [x[: feature_extractor.n_samples] for x in speech_inputs]
        np_speech_inputs_truncated = [np.asarray(speech_input) for speech_input in speech_inputs_truncated]

        encoded_sequences_1 = feature_extractor(np_speech_inputs, return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs_truncated, return_tensors="np").input_features
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_double_precision_pad(self):
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        if is_batched:
            raw_speech = [np.asarray([speech], dtype=np.float32).T for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float32)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float32)

        # always return batch
        if not is_batched:
            raw_speech = [np.asarray([raw_speech]).T]

        batched_speech = BatchFeature({"input_features": raw_speech})

        # convert into correct format for padding

        padded_inputs = self.pad(
            batched_speech,
            padding=padding,
            max_length=max_length if max_length else self.n_samples,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask or do_normalize,
        )

        # zero-mean and unit-variance normalization
        if do_normalize:
=== tests/models/clap/test_feature_extraction_clap.py
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test feature size
        input_features = feature_extractor(np_speech_inputs, padding="max_length", return_tensors="np").input_features
        self.assertTrue(input_features.ndim == 4)

        # Test not batched input
        encoded_sequences_1 = feature_extractor(speech_inputs[0], return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs[0], return_tensors="np").input_features
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feature_extractor(speech_inputs, return_tensors="np").input_features
        encoded_sequences_2 = feature_extractor(np_speech_inputs, return_tensors="np").input_features
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_double_precision_pad(self):
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        if is_batched:
            raw_speech = [np.asarray(speech, dtype=np.float64) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech, dtype=np.float64)
        elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
            raw_speech = raw_speech.astype(np.float64)

        # always return batch
        if not is_batched:
            raw_speech = [np.asarray(raw_speech)]

        # convert to mel spectrogram, truncate and pad if needed.
        padded_inputs = [
            self._get_input_mel(waveform, max_length if max_length else self.nb_max_samples, truncation, padding)
            for waveform in raw_speech
        ]

        input_mel = []
        is_longer = []
        for mel, longer in padded_inputs:
            input_mel.append(mel)
            is_longer.append(longer)

        if truncation == "fusion" and sum(is_longer) == 0:
            # if no audio is longer than 10s, then randomly select one audio to be longer
            rand_idx = np.random.randint(0, len(input_mel))
src/transformers/models/speecht5/feature_extraction_speecht5.py:310:        is_batched = bool(
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:184:        is_batched = bool(
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:186:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:823:        is_batched = bool(
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:825:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:829:        if is_batched and not isinstance(raw_speech[0], np.ndarray):
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:203:        is_batched = bool(
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:205:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/mluke/tokenization_mluke.py:444:        is_batched = bool(isinstance(text, (list, tuple)))
src/transformers/models/whisper/feature_extraction_whisper.py:206:        is_batched = bool(
src/transformers/models/whisper/feature_extraction_whisper.py:208:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/clap/feature_extraction_clap.py:315:        is_batched = bool(
src/transformers/models/clap/feature_extraction_clap.py:317:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/tvlt/feature_extraction_tvlt.py:179:        is_batched = bool(
src/transformers/models/tvlt/feature_extraction_tvlt.py:181:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/luke/tokenization_luke.py:654:        is_batched = bool(isinstance(text, (list, tuple)))
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:163:        is_batched = bool(
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:165:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/mctct/feature_extraction_mctct.py:234:        is_batched = bool(
src/transformers/models/mctct/feature_extraction_mctct.py:236:            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
src/transformers/models/markuplm/feature_extraction_markuplm.py:162:        is_batched = bool(isinstance(html_strings, (list, tuple)) and (isinstance(html_strings[0], str)))
74:def is_tensor(x):
75-    """
76-    Tests if `x` is a `torch.Tensor`, `tf.Tensor`, `jaxlib.xla_extension.DeviceArray` or `np.ndarray`.
77-    """
78-    if is_torch_fx_proxy(x):
79-        return True
80-    if is_torch_available():
81-        import torch
82-
83-        if isinstance(x, torch.Tensor):
84-            return True
85-    if is_tf_available():
86-        import tensorflow as tf
87-
88-        if isinstance(x, tf.Tensor):
89-            return True
90-
91-    if is_flax_available():
92-        import jax.numpy as jnp
93-        from jax.core import Tracer
94-
95-        if isinstance(x, (jnp.ndarray, Tracer)):
96-            return True
97-
98-    return isinstance(x, np.ndarray)
99-
100-
101-def _is_numpy(x):
102-    return isinstance(x, np.ndarray)
"""
 Sequence feature extraction class for common feature extractors to preprocess sequences.
"""
from typing import Dict, List, Optional, Union

import numpy as np

from .feature_extraction_utils import BatchFeature, FeatureExtractionMixin
from .utils import PaddingStrategy, TensorType, is_tf_tensor, is_torch_tensor, logging, to_numpy


logger = logging.get_logger(__name__)


class SequenceFeatureExtractor(FeatureExtractionMixin):
    """
    This is a general feature extraction class for speech recognition.


~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; tail -75 src/transformers/feature_extraction_sequence_utils.py; for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct wav2vec2; do echo \"== $f\"; grep -n -A5 \"np.ndarray\\`, .*List\\[List\\[float\\]\\]\\`\" src/transformers/models/$f/feature_extraction_$f.py; done; python -m pytest -q $(for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct wav2vec2; do echo tests/models/$f/test_feature_extraction_$f.py; done) 2>&1 | tail -15",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 52.6s

    def _truncate(
        self,
        processed_features: Union[Dict[str, np.ndarray], BatchFeature],
        max_length: Optional[int] = None,
        pad_to_multiple_of: Optional[int] = None,
        truncation: Optional[bool] = None,
    ):
        """
        Truncate inputs to predefined length or max length in the batch

        Args:
            processed_features(`Union[Dict[str, np.ndarray], BatchFeature]`):
                Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch
                of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
            max_length (`int`, *optional*):
                maximum length of the returned list and optionally padding length (see below)
            pad_to_multiple_of (`int`, *optional*) :
                Integer if set will pad the sequence to a multiple of the provided value. This is especially useful to
                enable the use of Tensor Core on NVIDIA hardware with compute capability `>= 7.5` (Volta), or on TPUs
                which benefit from having sequence lengths be a multiple of 128.
            truncation (`bool`, *optional*):
                Activates truncation to cut input sequences longer than `max_length` to `max_length`.
        """
        if not truncation:
            return processed_features
        elif truncation and max_length is None:
            raise ValueError("When setting ``truncation=True``, make sure that ``max_length`` is defined.")

        required_input = processed_features[self.model_input_names[0]]

        # find `max_length` that fits `pad_to_multiple_of`
        if max_length is not None and pad_to_multiple_of is not None and (max_length % pad_to_multiple_of != 0):
            max_length = ((max_length // pad_to_multiple_of) + 1) * pad_to_multiple_of

        needs_to_be_truncated = len(required_input) > max_length

        if needs_to_be_truncated:
            processed_features[self.model_input_names[0]] = processed_features[self.model_input_names[0]][:max_length]
            if "attention_mask" in processed_features:
                processed_features["attention_mask"] = processed_features["attention_mask"][:max_length]

        return processed_features

    def _get_padding_strategies(self, padding=False, max_length=None):
        """
        Find the correct padding strategy
        """

        # Get padding strategy
        if padding is not False:
            if padding is True:
                padding_strategy = PaddingStrategy.LONGEST  # Default to pad to the longest sequence in the batch
            elif not isinstance(padding, PaddingStrategy):
                padding_strategy = PaddingStrategy(padding)
            elif isinstance(padding, PaddingStrategy):
                padding_strategy = padding
        else:
            padding_strategy = PaddingStrategy.DO_NOT_PAD

        # Set max length if needed
        if max_length is None:
            if padding_strategy == PaddingStrategy.MAX_LENGTH:
                raise ValueError(
                    f"When setting ``padding={PaddingStrategy.MAX_LENGTH}``, make sure that max_length is defined"
                )

        # Test if we have a padding value
        if padding_strategy != PaddingStrategy.DO_NOT_PAD and (self.padding_value is None):
            raise ValueError(
                "Asking to pad but the feature_extractor does not have a padding value. Please select a value to use"
                " as `padding_value`. For example: `feature_extractor.padding_value = 0.0`."
            )

        return padding_strategy
== speecht5
202:            audio (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`, *optional*):
203-                The sequence or batch of sequences to be processed. Each sequence can be a numpy array, a list of float
204-                values, a list of numpy arrays or a list of list of float values. This outputs waveform features.
205:            audio_target (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`, *optional*):
206-                The sequence or batch of sequences to be processed as targets. Each sequence can be a numpy array, a
207-                list of float values, a list of numpy arrays or a list of list of float values. This outputs log-mel
208-                spectrogram features.
209-            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `False`):
210-                Select a strategy to pad the returned sequences (according to the model's padding side and padding
== speech_to_text
142:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
143-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
144-                values, a list of numpy arrays or a list of list of float values.
145-            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `True`):
146-                Select a strategy to pad the returned sequences (according to the model's padding side and padding
147-                index) among:
== whisper
153:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
154-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
155-                values, a list of numpy arrays or a list of list of float values.
156-            truncation (`bool`, *optional*, default to `True`):
157-                Activates truncation to cut input sequences longer than *max_length* to *max_length*.
158-            pad_to_multiple_of (`int`, *optional*, defaults to None):
== clap
273:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
274-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
275-                values, a list of numpy arrays or a list of list of float values.
276-            truncation (`str`, *optional*):
277-                Truncation pattern for long audio inputs. Two patterns are available:
278-                    - `fusion` will use `_random_mel_fusion`, which stacks 3 random crops from the mel spectrogram and
== tvlt
130:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
131-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
132-                values, a list of numpy arrays or a list of list of float values.
133-            return_tensors (`str` or [`~utils.TensorType`], *optional*):
134-                If set, will return tensors instead of list of python integers. Acceptable values are:
135-                - `'pt'`: Return PyTorch `torch.Tensor` objects.
== audio_spectrogram_transformer
136:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
137-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
138-                values, a list of numpy arrays or a list of list of float values.
139-            sampling_rate (`int`, *optional*):
140-                The sampling rate at which the `raw_speech` input was sampled. It is strongly recommended to pass
141-                `sampling_rate` at the forward call to prevent silent errors.
== mctct
181:            raw_speech (`torch.Tensor`, `np.ndarray`, `List[float]`, `List[torch.Tensor]`, `List[np.ndarray]`, `List[List[float]]`):
182-                The sequence or batch of sequences to be padded. Each sequence can be a tensor, a numpy array, a list
183-                of float values, a list of tensors, a list of numpy arrays or a list of list of float values.
184-            padding (`bool`, `str` or [`~file_utils.PaddingStrategy`], *optional*, defaults to `False`):
185-                Select a strategy to pad the returned sequences (according to the model's padding side and padding
186-                index) among:
== wav2vec2
118:            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
119-                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
120-                values, a list of numpy arrays or a list of list of float values.
121-            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `False`):
122-                Select a strategy to pad the returned sequences (according to the model's padding side and padding
123-                index) among:
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration_target
FAILED tests/models/speech_to_text/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_integration
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_integration
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_zero_mean_unit_variance_normalization_trunc_np_longest
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_fusion_long_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_fusion_short_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_rand_trunc_long_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_rand_trunc_short_input
FAILED tests/models/tvlt/test_feature_extraction_tvlt.py::TvltFeatureExtractionTest::test_integration
FAILED tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py::ASTFeatureExtractionTest::test_integration
FAILED tests/models/mctct/test_feature_extraction_mctct.py::MCTCTFeatureExtractionTest::test_integration
12 failed, 151 passed, 17 skipped, 77 warnings in 42.34s

~~~

#### 9. bash

~~~
cd /testbed; sed -n 20,50p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; sed -n 785,875p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; grep -n "def test_tokenizer_call\|def test_.*call\|^class\|^import\|^from" tests/models/wav2vec2/test_tokenization_wav2vec2.py; sed -n "/def test_tokenizer_slow_store/,/def test_padding(/p" tests/models/wav2vec2/test_tokenization_wav2vec2.py | head -5; sed -n "/def test_call/,/    def test_[^c]/p" tests/models/wav2vec2/test_tokenization_wav2vec2.py; sed -n 15,40p src/transformers/audio_utils.py; tail -60 src/transformers/audio_utils.py; sed -n 15,45p tests/utils/test_audio_utils.py; tail -20 tests/utils/test_audio_utils.py; grep -n "audio_utils\|autodoc" docs/source/en/internal/audio_utils.mdx
~~~

#### 10. bash

~~~
cd /testbed; for f in speecht5 speech_to_text whisper clap audio_spectrogram_transformer mctct wav2vec2; do F=tests/models/$f/test_feature_extraction_$f.py; echo "== $f"; grep -n "np.allclose(enc_seq_1" -A3 $F; grep -n "require_torch\|^import\|^from" $F; done; grep -n "Test audio masking" -B8 -A12 tests/models/tvlt/test_feature_extraction_tvlt.py
~~~

**Result 9**

~~~
exit code 0, 1.4s
import warnings
from dataclasses import dataclass
from itertools import groupby
from typing import TYPE_CHECKING, Dict, List, Optional, Tuple, Union

import numpy as np

from ...tokenization_utils import PreTrainedTokenizer, _insert_one_token_to_ordered_list
from ...tokenization_utils_base import AddedToken, BatchEncoding
from ...utils import (
    ModelOutput,
    PaddingStrategy,
    TensorType,
    add_end_docstrings,
    is_flax_available,
    is_tf_available,
    is_torch_available,
    logging,
    to_py_obj,
)


logger = logging.get_logger(__name__)


if TYPE_CHECKING:
    if is_torch_available():
        import torch
    if is_tf_available():
        import tensorflow as tf
    if is_flax_available():
    def word_delimiter_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the word_delimiter_token in the vocabulary. Returns `None` if the token has not been
        set.
        """
        if self._word_delimiter_token is None:
            return None
        return self.convert_tokens_to_ids(self.word_delimiter_token)

    @word_delimiter_token.setter
    def word_delimiter_token(self, value):
        self._word_delimiter_token = value

    @word_delimiter_token_id.setter
    def word_delimiter_token_id(self, value):
        self._word_delimiter_token = self.convert_tokens_to_ids(value)

    @add_end_docstrings(WAV2VEC2_KWARGS_DOCSTRING)
    def __call__(
        self,
        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        pad_to_multiple_of: Optional[int] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        verbose: bool = True,
        **kwargs,
    ) -> BatchEncoding:
        """
        Main method to tokenize and prepare for the model one or several sequence(s) or one or several pair(s) of
        sequences.

        Args:
            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrayr or a list of list of float values.
        """

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        # make sure input is in list format
        if is_batched and not isinstance(raw_speech[0], np.ndarray):
            raw_speech = [np.asarray(speech) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech)

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # zero-mean and unit-variance normalization
        if self.do_normalize:
            raw_speech = [(x - np.mean(x)) / np.sqrt(np.var(x) + 1e-5) for x in raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchEncoding({"input_values": raw_speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=self.return_attention_mask,
            return_tensors=return_tensors,
            verbose=verbose,
        )

        return padded_inputs

    @property
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        return dict(self.encoder, **self.added_tokens_encoder)

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (str) in an index (integer) using the vocab."""
        return self.encoder.get(token, self.encoder.get(self.unk_token))

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(self, tokens: List[str]) -> str:
        """
        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
16:import inspect
17:import json
18:import os
19:import random
20:import shutil
21:import tempfile
22:import unittest
24:import numpy as np
26:from transformers import (
32:from transformers.models.wav2vec2.tokenization_wav2vec2 import VOCAB_FILES_NAMES, Wav2Vec2CTCTokenizerOutput
33:from transformers.testing_utils import require_torch, slow
35:from ...test_tokenization_common import TokenizerTesterMixin
55:class Wav2Vec2TokenizerTest(unittest.TestCase):
149:    def test_call(self):
357:class Wav2Vec2CTCTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
    def test_tokenizer_slow_store_full_signature(self):
        signature = inspect.signature(self.tokenizer_class.__init__)
        tokenizer = self.get_tokenizer()

        for parameter_name, parameter in signature.parameters.items():
    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        tokenizer = self.get_tokenizer()
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_sequences_1 = tokenizer(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = tokenizer(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = tokenizer(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = tokenizer(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_padding(self, max_length=50):
"""
Audio processing functions to extract features from audio waveforms. This code is pure numpy to support all frameworks
and remove unnecessary dependencies.
"""
import warnings
from typing import Optional, Union

import numpy as np


def hertz_to_mel(freq: Union[float, np.ndarray], mel_scale: str = "htk") -> Union[float, np.ndarray]:
    """
    Convert frequency from hertz to mels.

    Args:
        freq (`float` or `np.ndarray`):
            The frequency, or multiple frequencies, in hertz (Hz).
        mel_scale (`str`, *optional*, defaults to `"htk"`):
            The mel frequency scale to use, `"htk"` or `"slaney"`.

    Returns:
        `float` or `np.ndarray`: The frequencies on the mel scale.
    """

    if mel_scale not in ["slaney", "htk"]:
        raise ValueError('mel_scale should be one of "htk" or "slaney".')
def stft(frames: np.array, windowing_function: np.array, fft_window_size: int = None):
    """
    Calculates the complex Short-Time Fourier Transform (STFT) of the given framed signal. Should give the same results
    as `torch.stft`.

    Args:
        frames (`np.array` of dimension `(num_frames, fft_window_size)`):
            A framed audio signal obtained using `audio_utils.fram_wav`.
        windowing_function (`np.array` of dimension `(nb_frequency_bins, nb_mel_filters)`:
            A array reprensenting the function that will be used to reduces the amplitude of the discontinuities at the
            boundaries of each frame when computing the STFT. Each frame will be multiplied by the windowing_function.
            For more information on the discontinuities, called *Spectral leakage*, refer to [this
            tutorial]https://download.ni.com/evaluation/pxi/Understanding%20FFTs%20and%20Windowing.pdf
        fft_window_size (`int`, *optional*):
            Size of the window om which the Fourier transform is applied. This controls the frequency resolution of the
            spectrogram. 400 means that the fourrier transform is computed on windows of 400 samples. The number of
            frequency bins (`nb_frequency_bins`) used to divide the window into equal strips is equal to
            `(1+fft_window_size)//2`. An increase of the fft_window_size slows the calculus time proportionnally.

    Example:

    ```python
    >>> from transformers.audio_utils import stft, fram_wave
    >>> import numpy as np

    >>> audio = np.random.rand(50)
    >>> fft_window_size = 10
    >>> hop_length = 2
    >>> framed_audio = fram_wave(audio, hop_length, fft_window_size)
    >>> spectrogram = stft(framed_audio, np.hanning(fft_window_size + 1))
    ```

    Returns:
        spectrogram (`np.ndarray`):
            A spectrogram of shape `(num_frames, nb_frequency_bins)` obtained using the STFT algorithm
    """
    warnings.warn(
        "The function `stft` is deprecated and will be removed in version 4.31.0 of Transformers",
        FutureWarning,
    )
    frame_size = frames.shape[1]

    if fft_window_size is None:
        fft_window_size = frame_size

    if fft_window_size < frame_size:
        raise ValueError("FFT size must greater or equal the frame size")
    # number of FFT bins to store
    nb_frequency_bins = (fft_window_size >> 1) + 1

    spectrogram = np.empty((len(frames), nb_frequency_bins), dtype=np.complex64)
    fft_signal = np.zeros(fft_window_size)

    for f, frame in enumerate(frames):
        if windowing_function is not None:
            np.multiply(frame, windowing_function, out=fft_signal[:frame_size])
        else:
            fft_signal[:frame_size] = frame
        spectrogram[f] = np.fft.fft(fft_signal, axis=0)[:nb_frequency_bins]
    return spectrogram.T

import unittest

import numpy as np
import pytest

from transformers.audio_utils import (
    amplitude_to_db,
    hertz_to_mel,
    mel_filter_bank,
    mel_to_hertz,
    power_to_db,
    spectrogram,
    window_function,
)


class AudioUtilsFunctionTester(unittest.TestCase):
    def test_hertz_to_mel(self):
        self.assertEqual(hertz_to_mel(0.0), 0.0)
        self.assertAlmostEqual(hertz_to_mel(100), 150.48910241)

        inputs = np.array([100, 200])
        expected = np.array([150.48910241, 283.22989816])
        self.assertTrue(np.allclose(hertz_to_mel(inputs), expected))

        self.assertEqual(hertz_to_mel(0.0, "slaney"), 0.0)
        self.assertEqual(hertz_to_mel(100, "slaney"), 1.5)

        inputs = np.array([60, 100, 200, 1000, 1001, 2000])
        expected = np.array([0.9, 1.5, 3.0, 15.0, 15.01453781, 25.08188016])
        self.assertTrue(np.allclose(output, expected))

        output = amplitude_to_db(spectrogram, db_range=80)
        expected = np.array([[6.02059991, -6.02059991, -3.01161172], [-73.97940009, 0.0, -73.97940009]])
        self.assertTrue(np.allclose(output, expected))

        output = amplitude_to_db(spectrogram, reference=2.0, db_range=80)
        expected = np.array([[0.0, -12.04119983, -9.03221164], [-80.0, -6.02059991, -80.0]])
        self.assertTrue(np.allclose(output, expected))

        output = amplitude_to_db(spectrogram, reference=2.0, min_value=1e-3, db_range=80)
        expected = np.array([[0.0, -12.04119983, -9.03221164], [-66.02059991, -6.02059991, -66.02059991]])
        self.assertTrue(np.allclose(output, expected))

        with pytest.raises(ValueError):
            amplitude_to_db(spectrogram, reference=0.0)
        with pytest.raises(ValueError):
            amplitude_to_db(spectrogram, min_value=0.0)
        with pytest.raises(ValueError):
            amplitude_to_db(spectrogram, db_range=-80)
21:[[autodoc]] audio_utils.hertz_to_mel
23:[[autodoc]] audio_utils.mel_to_hertz
25:[[autodoc]] audio_utils.mel_filter_bank
27:[[autodoc]] audio_utils.optimal_fft_length
29:[[autodoc]] audio_utils.window_function
31:[[autodoc]] audio_utils.spectrogram
33:[[autodoc]] audio_utils.power_to_db
35:[[autodoc]] audio_utils.amplitude_to_db

~~~

**Result 10**

~~~
exit code 0, 1.7s
== speecht5
170:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
171-
172-    def test_zero_mean_unit_variance_normalization_np(self):
173-        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
--
276:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
277-
278-    def test_batch_feature_target(self):
279-        speech_inputs = self.feat_extract_tester.prepare_inputs_for_target()
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import BatchFeature, is_speech_available
24:from transformers.testing_utils import require_torch
25:from transformers.utils.import_utils import is_torch_available
27:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
54:@require_torch
143:@require_torch
300:    @require_torch
318:    @require_torch
== speech_to_text
137:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
138-
139-    def test_cepstral_mean_and_variance_normalization(self):
140-        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import is_speech_available
24:from transformers.testing_utils import require_torch, require_torchaudio
26:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
49:@require_torch
50:@require_torchaudio
104:@require_torch
105:@require_torchaudio
== whisper
174:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
175-
176-        # Test truncation required
177-        speech_inputs = [floats_list((1, x))[0] for x in range(200, (feature_extractor.n_samples + 500), 200)]
--
186:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
187-
188-    def test_double_precision_pad(self):
189-        import torch
17:import itertools
18:import os
19:import random
20:import tempfile
21:import unittest
23:import numpy as np
24:from datasets import load_dataset
26:from transformers import is_speech_available
27:from transformers.testing_utils import check_json_file_has_correct_format, require_torch, require_torchaudio
28:from transformers.utils.import_utils import is_torch_available
30:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
56:@require_torch
57:@require_torchaudio
114:@require_torch
115:@require_torchaudio
== clap
140:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
141-
142-    def test_double_precision_pad(self):
143-        import torch
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import ClapFeatureExtractor
24:from transformers.testing_utils import require_torch, require_torchaudio
25:from transformers.trainer_utils import set_seed
26:from transformers.utils.import_utils import is_torch_available
28:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
52:@require_torch
53:@require_torchaudio
111:@require_torch
112:@require_torchaudio
== audio_spectrogram_transformer
126:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
127-
128-    @require_torch
129-    def test_double_precision_pad(self):
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import ASTFeatureExtractor
24:from transformers.testing_utils import require_torch, require_torchaudio
25:from transformers.utils.import_utils import is_torch_available
27:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
102:@require_torch
103:@require_torchaudio
128:    @require_torch
151:    @require_torch
== mctct
135:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
136-
137-    def test_cepstral_mean_and_variance_normalization(self):
138-        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import is_speech_available
24:from transformers.testing_utils import require_torch
26:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
49:@require_torch
103:@require_torch
== wav2vec2
124:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
125-
126-    def test_zero_mean_unit_variance_normalization_np(self):
127-        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
17:import itertools
18:import random
19:import unittest
21:import numpy as np
23:from transformers import WAV_2_VEC_2_PRETRAINED_MODEL_ARCHIVE_LIST, Wav2Vec2Config, Wav2Vec2FeatureExtractor
24:from transformers.testing_utils import require_torch, slow
26:from ...test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin
198:    @require_torch
213:    @require_torch
174-        # Test batched
175-        encoded_audios = feature_extractor(np_speech_inputs, return_tensors="np", sampling_rate=44100).audio_values
176-
177-        self.assertTrue(encoded_audios.ndim == 4)
178-        self.assertTrue(encoded_audios.shape[-1] == feature_extractor.feature_size)
179-        self.assertTrue(encoded_audios.shape[-2] <= feature_extractor.spectrogram_length)
180-        self.assertTrue(encoded_audios.shape[-3] == feature_extractor.num_channels)
181-
182:        # Test audio masking
183-        encoded_audios = feature_extractor(
184-            np_speech_inputs, return_tensors="np", sampling_rate=44100, mask_audio=True
185-        ).audio_values
186-
187-        self.assertTrue(encoded_audios.ndim == 4)
188-        self.assertTrue(encoded_audios.shape[-1] == feature_extractor.feature_size)
189-        self.assertTrue(encoded_audios.shape[-2] <= feature_extractor.spectrogram_length)
190-        self.assertTrue(encoded_audios.shape[-3] == feature_extractor.num_channels)
191-
192-    def _load_datasamples(self, num_samples):
193-        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
194-        # automatic decoding with librispeech

~~~

**Assistant**

~~~
Existing failures are only network-dependent ones (I'll recheck this afterwards). The same check is in all 8 audio feature extractors, plus the deprecated `Wav2Vec2Tokenizer`. Tests first.
~~~

#### 11. bash

~~~
cd /testbed; sed -n 15,60p tests/test_sequence_feature_extraction_common.py; tail -25 tests/test_sequence_feature_extraction_common.py; python -c "
from transformers import is_tf_available,is_flax_available
print(is_tf_available(),is_flax_available())"; grep -n "np.allclose(enc_seq_1" -A3 tests/models/wav2vec2/test_tokenization_wav2vec2.py
~~~

**Result 11**

~~~
exit code 0, 5.0s


import numpy as np

from transformers import BatchFeature
from transformers.testing_utils import require_tf, require_torch

from .test_feature_extraction_common import FeatureExtractionSavingTestMixin


class SequenceFeatureExtractionTestMixin(FeatureExtractionSavingTestMixin):
    # to overwrite at feature extractactor specific tests
    feat_extract_tester = None
    feature_extraction_class = None

    @property
    def feat_extract_dict(self):
        return self.feat_extract_tester.prepare_feat_extract_dict()

    def test_feat_extract_common_properties(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        self.assertTrue(hasattr(feat_extract, "feature_size"))
        self.assertTrue(hasattr(feat_extract, "sampling_rate"))
        self.assertTrue(hasattr(feat_extract, "padding_value"))

    def test_batch_feature(self):
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common()
        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        input_name = feat_extract.model_input_names[0]

        processed_features = BatchFeature({input_name: speech_inputs})

        self.assertTrue(all(len(x) == len(y) for x, y in zip(speech_inputs, processed_features[input_name])))

        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(equal_length=True)
        processed_features = BatchFeature({input_name: speech_inputs}, tensor_type="np")

        batch_features_input = processed_features[input_name]

        if len(batch_features_input.shape) < 3:
            batch_features_input = batch_features_input[:, :, None]

        self.assertTrue(
            batch_features_input.shape
            == (self.feat_extract_tester.batch_size, len(speech_inputs[0]), self.feat_extract_tester.feature_size)
        )
        self.assertIn("attention_mask", processed)
        self.assertListEqual(list(processed.attention_mask.shape), list(processed[input_name].shape[:2]))
        self.assertListEqual(processed.attention_mask.sum(-1).tolist(), input_lenghts)

    def test_attention_mask_with_truncation(self):
        feat_dict = self.feat_extract_dict
        feat_dict["return_attention_mask"] = True
        feat_extract = self.feature_extraction_class(**feat_dict)
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common()
        input_lenghts = [len(x) for x in speech_inputs]
        input_name = feat_extract.model_input_names[0]

        processed = BatchFeature({input_name: speech_inputs})
        max_length = min(input_lenghts)

        processed_pad = feat_extract.pad(
            processed, padding="max_length", max_length=max_length, truncation=True, return_tensors="np"
        )
        self.assertIn("attention_mask", processed_pad)
        self.assertListEqual(
            list(processed_pad.attention_mask.shape), [processed_pad[input_name].shape[0], max_length]
        )
        self.assertListEqual(
            processed_pad.attention_mask[:, :max_length].sum(-1).tolist(), [max_length for x in speech_inputs]
        )
False False
165:            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))
166-
167-    def test_padding(self, max_length=50):
168-        def _input_values_have_equal_length(input_values):

~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/test_sequence_feature_extraction_common.py",
 "old": "    def test_batch_feature(self):\n",
 "new": "    def _check_call_batching(self, to_tensor):\n        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)\n        input_name = feat_extract.model_input_names[0]\n\n        def extract(speech):\n            processed = feat_extract(speech, sampling_rate=feat_extract.sampling_rate, return_tensors=\"np\")\n            return processed[input_name]\n\n        batch = np.random.RandomState(0).rand(3, 8000).astype(np.float32)\n        expected_batch = extract(list(batch))\n        expected_single = extract(batch[0])\n        self.assertEqual(len(expected_batch), 3)\n        self.assertEqual(len(expected_single), 1)\n\n        # (batch, samples) and sequences of waveforms are batches\n        for inputs in [to_tensor(batch), [to_tensor(x) for x in batch], tuple(to_tensor(x) for x in batch)]:\n            outputs = extract(inputs)\n            self.assertEqual(outputs.shape, expected_batch.shape)\n            self.assertTrue(np.allclose(outputs, expected_batch, atol=1e-3))\n\n        # a batch of one stays a batch of one, a single waveform gets a batch dimension\n        for inputs in [to_tensor(batch[:1]), to_tensor(batch[0])]:\n            outputs = extract(inputs)\n            self.assertEqual(outputs.shape, expected_single.shape)\n            self.assertTrue(np.allclose(outputs, expected_single, atol=1e-3))\n\n    def test_call_batching_np(self):\n        self._check_call_batching(np.asarray)\n        self._check_call_batching(lambda x: np.asarray(x, dtype=np.float64))\n\n    def test_call_batching_list(self):\n        self._check_call_batching(lambda x: x.tolist())\n\n    @require_torch\n    def test_call_batching_pt(self):\n        import torch\n\n        self._check_call_batching(torch.tensor)\n\n    @require_tf\n    def test_call_batching_tf(self):\n        import tensorflow as tf\n\n        self._check_call_batching(tf.convert_to_tensor)\n\n    def test_batch_feature(self):\n"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/test_sequence_feature_extraction_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/models/wav2vec2/test_feature_extraction_wav2vec2.py",
 "old": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n    def test_zero_mean_unit_variance_normalization_np(self):",
 "new": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n    @require_torch\n    def test_call_multidimensional_batch(self):\n        import torch\n\n        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())\n        batch = 4\n        inputs = np.random.randn(batch, 10, 10)\n\n        output = feat_extract(torch.tensor(inputs), return_tensors=\"pt\")\n        self.assertEqual(output[\"input_values\"].shape, (batch, 10, 10))\n\n        output = feat_extract(inputs, return_tensors=\"np\")\n        self.assertEqual(output[\"input_values\"].shape, (batch, 10, 10))\n\n    def test_zero_mean_unit_variance_normalization_np(self):"
}
~~~

**Result 13**

~~~
Edited /testbed/tests/models/wav2vec2/test_feature_extraction_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/models/speecht5/test_feature_extraction_speecht5.py",
 "old": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n    def test_batch_feature_target(self):",
 "new": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n        # Test 2-D numpy arrays are batched.\n        speech_inputs = [floats_list((1, x))[0] for x in (8000, 8000, 8000)]\n        encoded_sequences_1 = feature_extractor(audio_target=speech_inputs, return_tensors=\"np\").input_values\n        encoded_sequences_2 = feature_extractor(\n            audio_target=np.asarray(speech_inputs), return_tensors=\"np\"\n        ).input_values\n        self.assertEqual(encoded_sequences_1.shape, encoded_sequences_2.shape)\n        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))\n\n    def test_batch_feature_target(self):"
}
~~~

**Result 14**

~~~
Edited /testbed/tests/models/speecht5/test_feature_extraction_speecht5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n    def test_padding(self, max_length=50):",
 "new": "            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))\n\n        # Test 2-D numpy arrays are batched.\n        speech_inputs = [floats_list((1, x))[0] for x in (800, 800, 800)]\n        np_speech_inputs = np.asarray(speech_inputs)\n        encoded_sequences_1 = tokenizer(speech_inputs, return_tensors=\"np\").input_values\n        encoded_sequences_2 = tokenizer(np_speech_inputs, return_tensors=\"np\").input_values\n        self.assertEqual(encoded_sequences_1.shape, encoded_sequences_2.shape)\n        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))\n\n    @require_torch\n    def test_call_pt(self):\n        import torch\n\n        tokenizer = self.get_tokenizer()\n        speech_inputs = np.asarray(floats_list((3, 800)))\n        expected = tokenizer(list(speech_inputs), return_tensors=\"np\").input_values\n        for inputs in [torch.tensor(speech_inputs), [torch.tensor(x) for x in speech_inputs]]:\n            outputs = tokenizer(inputs, return_tensors=\"np\").input_values\n            self.assertEqual(outputs.shape, expected.shape)\n            self.assertTrue(np.allclose(outputs, expected, atol=1e-3))\n\n    def test_padding(self, max_length=50):"
}
~~~

**Result 15**

~~~
Edited /testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/wav2vec2/test_tokenization_wav2vec2.py $(for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct wav2vec2; do echo tests/models/$f/test_feature_extraction_$f.py; done) -k \"call\" 2>&1 | grep -E \"^(FAILED|E  )|passed\"",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 95.1s
E       AssertionError: Tuples differ: (3, 800) != (1, 3, 800)
E
E       First differing element 0:
E       3
E       1
E
E       Second tuple contains 1 additional elements.
E       First extra element 2:
E       800
E
E       - (3, 800)
E       + (1, 3, 800)
E       ?  +++
E           AssertionError: Tuples differ: (1, 3, 800) != (3, 800)
E
E           First differing element 0:
E           1
E           3
E
E           First tuple contains 1 additional elements.
E           First extra element 2:
E           800
E
E           - (1, 3, 800)
E           ?  ---
E
E           + (3, 800)
E   AssertionError: Tuples differ: (1, 3, 8000) != (3, 8000)
E
E   First differing element 0:
E   1
E   3
E
E   First tuple contains 1 additional elements.
E   First extra element 2:
E   8000
E
E   - (1, 3, 8000)
E   ?  ---
E
E   + (3, 8000)
E   AssertionError: Tuples differ: (1, 3, 8000) != (3, 8000)
E
E   First differing element 0:
E   1
E   3
E
E   First tuple contains 1 additional elements.
E   First extra element 2:
E   8000
E
E   - (1, 3, 8000)
E   ?  ---
E
E   + (3, 8000)
E           ValueError: Input waveform must have only one dimension, shape is (3, 8000)
E       AssertionError: choose a window size 400 that is [2, 3]
E       AssertionError: choose a window size 400 that is [2, 3]
E       ValueError: operands could not be broadcast together with remapped shapes [original->remapped]: (2,2)  and requested shape (3,2)
E       ValueError: operands could not be broadcast together with remapped shapes [original->remapped]: (2,2)  and requested shape (3,2)
E       numpy.core._exceptions._ArrayMemoryError: Unable to allocate 15.5 TiB for an array with shape (40000, 106703997) and data type float32
E       numpy.core._exceptions._ArrayMemoryError: Unable to allocate 31.1 TiB for an array with shape (40000, 106703997) and data type float64
E           ValueError: Input waveform must have only one dimension, shape is (8000, 3)
E           ValueError: Input waveform must have only one dimension, shape is (8000, 3)
E       AssertionError: choose a window size 400 that is [2, 3]
E       AssertionError: choose a window size 400 that is [2, 3]
E           ValueError: Input waveform must have only one dimension, shape is (3, 8000)
E           ValueError: Input waveform must have only one dimension, shape is (3, 8000)
E   AssertionError: Tuples differ: (1, 3, 8000) != (3, 8000)
E
E   First differing element 0:
E   1
E   3
E
E   First tuple contains 1 additional elements.
E   First extra element 2:
E   8000
E
E   - (1, 3, 8000)
E   ?  ---
E
E   + (3, 8000)
E   AssertionError: Tuples differ: (1, 3, 8000) != (3, 8000)
E
E   First differing element 0:
E   1
E   3
E
E   First tuple contains 1 additional elements.
E   First extra element 2:
E   8000
E
E   - (1, 3, 8000)
E   ?  ---
E
E   + (3, 8000)
E       AssertionError: torch.Size([1, 4, 10, 10]) != (4, 10, 10)
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_call
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_call_pt
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_call_batching_np
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_call_batching_pt
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_call_target
FAILED tests/models/speech_to_text/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call_batching_np
FAILED tests/models/speech_to_text/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_call_batching_np
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_call_batching_np
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/tvlt/test_feature_extraction_tvlt.py::TvltFeatureExtractionTest::test_call_batching_np
FAILED tests/models/tvlt/test_feature_extraction_tvlt.py::TvltFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py::ASTFeatureExtractionTest::test_call_batching_np
FAILED tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py::ASTFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/mctct/test_feature_extraction_mctct.py::MCTCTFeatureExtractionTest::test_call_batching_np
FAILED tests/models/mctct/test_feature_extraction_mctct.py::MCTCTFeatureExtractionTest::test_call_batching_pt
FAILED tests/models/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call_batching_np
FAILED tests/models/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call_batching_pt
FAILED tests/models/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call_multidimensional_batch
20 failed, 17 passed, 8 skipped, 276 deselected, 17 warnings in 83.93s (0:01:23)

~~~

#### 17. bash

~~~
cd /testbed; grep -n "is_tensor\|to_numpy" src/transformers/utils/__init__.py; grep -n "audio_utils" src/transformers/models/{speecht5,whisper,clap,tvlt,mctct}/feature*.py; grep -n -B1 -A4 "is_batched = bool" src/transformers/models/{speecht5,whisper,clap,tvlt,mctct,speech_to_text,audio_spectrogram_transformer,wav2vec2}/feature*.py | grep -v "isinstance"
~~~

**Result 17**

~~~
exit code 0, 0.5s
44:    is_tensor,
54:    to_numpy,
147:    is_tensorflow_probability_available,
148:    is_tensorflow_text_available,
src/transformers/models/speecht5/feature_extraction_speecht5.py:23:from ...audio_utils import mel_filter_bank, optimal_fft_length, spectrogram
src/transformers/models/whisper/feature_extraction_whisper.py:23:from ...audio_utils import mel_filter_bank, spectrogram, window_function
src/transformers/models/clap/feature_extraction_clap.py:24:from ...audio_utils import mel_filter_bank, spectrogram, window_function
src/transformers/models/clap/feature_extraction_clap.py:68:            `audio_utils.power_to_db` function
src/transformers/models/tvlt/feature_extraction_tvlt.py:22:from ...audio_utils import mel_filter_bank, spectrogram, window_function
src/transformers/models/mctct/feature_extraction_mctct.py:24:from ...audio_utils import mel_filter_bank, optimal_fft_length, spectrogram
src/transformers/models/speecht5/feature_extraction_speecht5.py-309-    ) -> BatchFeature:
src/transformers/models/speecht5/feature_extraction_speecht5.py:310:        is_batched = bool(
src/transformers/models/speecht5/feature_extraction_speecht5.py-313-        )
src/transformers/models/speecht5/feature_extraction_speecht5.py-314-
--
src/transformers/models/whisper/feature_extraction_whisper.py-205-
src/transformers/models/whisper/feature_extraction_whisper.py:206:        is_batched = bool(
src/transformers/models/whisper/feature_extraction_whisper.py-209-        )
src/transformers/models/whisper/feature_extraction_whisper.py-210-
--
src/transformers/models/clap/feature_extraction_clap.py-314-
src/transformers/models/clap/feature_extraction_clap.py:315:        is_batched = bool(
src/transformers/models/clap/feature_extraction_clap.py-318-        )
src/transformers/models/clap/feature_extraction_clap.py-319-
--
src/transformers/models/tvlt/feature_extraction_tvlt.py-178-
src/transformers/models/tvlt/feature_extraction_tvlt.py:179:        is_batched = bool(
src/transformers/models/tvlt/feature_extraction_tvlt.py-182-        )
src/transformers/models/tvlt/feature_extraction_tvlt.py-183-        if is_batched:
--
src/transformers/models/mctct/feature_extraction_mctct.py-233-
src/transformers/models/mctct/feature_extraction_mctct.py:234:        is_batched = bool(
src/transformers/models/mctct/feature_extraction_mctct.py-237-        )
src/transformers/models/mctct/feature_extraction_mctct.py-238-
--
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py-202-
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:203:        is_batched = bool(
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py-206-        )
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py-207-
--
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py-162-
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:163:        is_batched = bool(
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py-166-        )
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py-167-
--
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py-183-
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:184:        is_batched = bool(
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py-187-        )
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py-188-

~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/audio_utils.py",
 "old": "from typing import Optional, Union\n\nimport numpy as np\n\n\n",
 "new": "from typing import Any, Optional, Tuple, Union\n\nimport numpy as np\n\nfrom .utils import is_tensor, to_numpy\n\n\ndef split_audio_batch(raw_speech: Any) -> Tuple[Any, bool]:\n    \"\"\"\n    Determine whether `raw_speech` holds a single audio example or a batch of examples, and split it into a list of\n    examples in the latter case. PyTorch, TensorFlow and JAX tensors are converted to NumPy arrays.\n\n    The input is a batch if its elements are sequences themselves, i.e. if it is an array or tensor with more than one\n    dimension (the first one being the batch dimension), or a list or tuple of arrays, tensors, lists or tuples.\n\n    Args:\n        raw_speech (`np.ndarray`, tensor, `List[float]`, `List[np.ndarray]`, `List[tensor]`, `List[List[float]]`):\n            The audio example or batch of audio examples.\n\n    Returns:\n        `Tuple[Any, bool]`: The list of examples and `True` if the input is a batch, the single example and `False`\n        otherwise.\n    \"\"\"\n    if is_tensor(raw_speech):\n        raw_speech = to_numpy(raw_speech)\n        is_batched = raw_speech.ndim > 1\n    else:\n        first_element = raw_speech[0]\n        is_batched = isinstance(first_element, (list, tuple)) or (\n            is_tensor(first_element) and len(first_element.shape) > 0\n        )\n\n    if is_batched:\n        raw_speech = [to_numpy(speech) if is_tensor(speech) else speech for speech in raw_speech]\n\n    return raw_speech, is_batched\n\n\n"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/audio_utils.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/models/whisper/feature_extraction_whisper.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/models/whisper/feature_extraction_whisper.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/models/clap/feature_extraction_clap.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/models/clap/feature_extraction_clap.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/models/mctct/feature_extraction_mctct.py",
 "old": "        is_batched = bool(\n            isinstance(raw_speech, (list, tuple))\n            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))\n        )\n",
 "new": "        raw_speech, is_batched = split_audio_batch(raw_speech)\n"
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/models/mctct/feature_extraction_mctct.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py",
 "old": "        is_batched = bool(\n            isinstance(speech, (list, tuple))\n            and (isinstance(speech[0], np.ndarray) or isinstance(speech[0], (tuple, list)))\n        )\n",
 "new": "        speech, is_batched = split_audio_batch(speech)\n"
}
~~~

**Result 27**

~~~
Edited /testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py",
 "old": "import mel_filter_bank, optimal_fft_length, spectrogram\n",
 "new": "import mel_filter_bank, optimal_fft_length, spectrogram, split_audio_batch\n"
}
~~~

**Result 28**

~~~
Edited /testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/transformers/models/mctct/feature_extraction_mctct.py",
 "old": "import mel_filter_bank, optimal_fft_length, spectrogram\n",
 "new": "import mel_filter_bank, optimal_fft_length, spectrogram, split_audio_batch\n"
}
~~~

**Result 29**

~~~
Edited /testbed/src/transformers/models/mctct/feature_extraction_mctct.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/src/transformers/models/whisper/feature_extraction_whisper.py",
 "old": "import mel_filter_bank, spectrogram, window_function\n",
 "new": "import mel_filter_bank, spectrogram, split_audio_batch, window_function\n"
}
~~~

**Result 30**

~~~
Edited /testbed/src/transformers/models/whisper/feature_extraction_whisper.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/src/transformers/models/clap/feature_extraction_clap.py",
 "old": "import mel_filter_bank, spectrogram, window_function\n",
 "new": "import mel_filter_bank, spectrogram, split_audio_batch, window_function\n"
}
~~~

**Result 31**

~~~
Edited /testbed/src/transformers/models/clap/feature_extraction_clap.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py",
 "old": "import mel_filter_bank, spectrogram, window_function\n",
 "new": "import mel_filter_bank, spectrogram, split_audio_batch, window_function\n"
}
~~~

**Result 32**

~~~
Edited /testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py",
 "old": "from ...feature_extraction_sequence_utils import",
 "new": "from ...audio_utils import split_audio_batch\nfrom ...feature_extraction_sequence_utils import"
}
~~~

**Result 33**

~~~
Edited /testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py",
 "old": "from ...feature_extraction_sequence_utils import",
 "new": "from ...audio_utils import split_audio_batch\nfrom ...feature_extraction_sequence_utils import"
}
~~~

**Result 34**

~~~
Edited /testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py",
 "old": "from ...feature_extraction_sequence_utils import",
 "new": "from ...audio_utils import split_audio_batch\nfrom ...feature_extraction_sequence_utils import"
}
~~~

**Result 35**

~~~
Edited /testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "from ...tokenization_utils import PreTrainedTokenizer, _insert",
 "new": "from ...audio_utils import split_audio_batch\nfrom ...tokenization_utils import PreTrainedTokenizer, _insert"
}
~~~

**Result 36**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (1 replacement(s)).
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/utils/test_audio_utils.py tests/models/wav2vec2/test_tokenization_wav2vec2.py tests/models/*/test_processor_{wav2vec2,whisper,clap,speecht5,tvlt,speech_to_text,mctct,wav2vec2_with_lm}.py $(for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct wav2vec2; do echo tests/models/$f/test_feature_extraction_$f.py; done) 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed\"; ruff check src/transformers tests 2>&1 | tail -5; black --check src/transformers/audio_utils.py src/transformers/models/{wav2vec2,speecht5,clap,whisper,mctct,tvlt} tests/test_sequence_feature_extraction_common.py tests/models/{wav2vec2,speecht5} 2>&1 | tail -5; python utils/check_copies.py; git diff --stat",
 "timeout_s": 1500
}
~~~

**Result 37**

~~~
exit code 0, 36.9s
E   ImportError: cannot import name 'SpeechT5Tokenizer' from 'transformers.models.speecht5' (/testbed/src/transformers/models/speecht5/__init__.py)
E   ModuleNotFoundError: No module named 'sentencepiece'
ERROR tests/models/speecht5/test_processor_speecht5.py
ERROR tests/models/speech_to_text/test_processor_speech_to_text.py
/usr/bin/bash: line 1: ruff: command not found
All done! ✨ 🍰 ✨
60 files would be left unchanged.
 src/transformers/audio_utils.py                    | 35 ++++++++++++++++-
 ...ure_extraction_audio_spectrogram_transformer.py |  6 +--
 .../models/clap/feature_extraction_clap.py         |  7 +---
 .../models/mctct/feature_extraction_mctct.py       |  7 +---
 .../feature_extraction_speech_to_text.py           |  6 +--
 .../models/speecht5/feature_extraction_speecht5.py |  7 +---
 .../models/tvlt/feature_extraction_tvlt.py         |  7 +---
 .../models/wav2vec2/feature_extraction_wav2vec2.py |  6 +--
 .../models/wav2vec2/tokenization_wav2vec2.py       |  6 +--
 .../models/whisper/feature_extraction_whisper.py   |  7 +---
 .../speecht5/test_feature_extraction_speecht5.py   |  9 +++++
 .../wav2vec2/test_feature_extraction_wav2vec2.py   | 14 +++++++
 .../models/wav2vec2/test_tokenization_wav2vec2.py  | 20 ++++++++++
 tests/test_sequence_feature_extraction_common.py   | 45 ++++++++++++++++++++++
 14 files changed, 140 insertions(+), 42 deletions(-)

~~~

**Assistant**

~~~
Two test modules can't be collected because `sentencepiece` isn't installed, so I'm rerunning without them. I'm also documenting the accepted inputs.
~~~

#### 38. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. An array or tensor with more than one\n                dimension is a batch of sequences, with the batch dimension first.\n"
}
~~~

**Result 38**

~~~
Edited /testbed/src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "                values, a list of numpy arrayr or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. An array or tensor with more than one\n                dimension is a batch of sequences, with the batch dimension first.\n"
}
~~~

**Result 39**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/src/transformers/models/whisper/feature_extraction_whisper.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first.\n"
}
~~~

**Result 40**

~~~
Edited /testbed/src/transformers/models/whisper/feature_extraction_whisper.py (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/src/transformers/models/clap/feature_extraction_clap.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first.\n"
}
~~~

**Result 41**

~~~
Edited /testbed/src/transformers/models/clap/feature_extraction_clap.py (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first.\n"
}
~~~

**Result 42**

~~~
Edited /testbed/src/transformers/models/tvlt/feature_extraction_tvlt.py (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first.\n"
}
~~~

**Result 43**

~~~
Edited /testbed/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py",
 "old": "                values, a list of numpy arrays or a list of list of float values.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first.\n"
}
~~~

**Result 44**

~~~
Edited /testbed/src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/src/transformers/models/mctct/feature_extraction_mctct.py",
 "old": "                of float values, a list of tensors, a list of numpy arrays or a list of list of float values.\n",
 "new": "                of float values, a list of tensors, a list of numpy arrays or a list of list of float values. A 2-D\n                array or tensor is a batch of sequences, with the batch dimension first.\n"
}
~~~

**Result 45**

~~~
Edited /testbed/src/transformers/models/mctct/feature_extraction_mctct.py (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py",
 "old": "                values, a list of numpy arrays or a list of list of float values. This outputs waveform features.\n",
 "new": "                values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor is a batch of\n                sequences, with the batch dimension first. This outputs waveform features.\n"
}
~~~

**Result 46**

~~~
Edited /testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py",
 "old": "                list of float values, a list of numpy arrays or a list of list of float values. This outputs log-mel\n                spectrogram features.\n",
 "new": "                list of float values, a list of numpy arrays or a list of list of float values. A 2-D array or tensor\n                is a batch of sequences, with the batch dimension first. This outputs log-mel spectrogram features.\n"
}
~~~

**Result 47**

~~~
Edited /testbed/src/transformers/models/speecht5/feature_extraction_speecht5.py (1 replacement(s)).
~~~

#### 48. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/utils/test_audio_utils.py tests/models/wav2vec2/test_tokenization_wav2vec2.py tests/models/{wav2vec2,whisper,clap,tvlt,mctct,wav2vec2_with_lm}/test_processor*.py tests/pipelines/test_pipelines_{automatic_speech_recognition,audio_classification}.py $(for f in speecht5 speech_to_text whisper clap tvlt audio_spectrogram_transformer mctct wav2vec2; do echo tests/models/$f/test_feature_extraction_$f.py; done) 2>&1 | grep -E \"^(FAILED|ERROR|E  .*(Error|Exception))|passed\" | cut -c1-220; awk 'length>119{print FILENAME\": \"FNR}' $(git diff --name-only); python utils/check_copies.py; git status --short",
 "timeout_s": 1500
}
~~~

**Result 48**

~~~
exit code 0, 67.7s
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure '
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NameResolutionError: <urllib3.connection.HTTPSConnection object at 0x7fffa54de800>: Failed to resolve 'huggingface.co' ([Errno -3] Temporary failure in name resolution)
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /ZinengTang/tvlt-base/resolve/main/preprocessor_config.json (Caused by NameResolutionErro
E           requests.exceptions.ConnectionError: (MaxRetryError('HTTPSConnectionPool(host=\'huggingface.co\', port=443): Max retries exceeded with url: /ZinengTang/tvlt-base/resolve/main/preprocessor_config.json (Caused
        #     _commit_hash: passed when we are cha
...[49835 characters omitted]...
                      ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
E                       ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
FAILED tests/utils/test_audio_utils.py::AudioUtilsFunctionTester::test_mel_spectrogram
FAILED tests/utils/test_audio_utils.py::AudioUtilsFunctionTester::test_spectrogram_center_padding
FAILED tests/utils/test_audio_utils.py::AudioUtilsFunctionTester::test_spectrogram_integration_test
FAILED tests/utils/test_audio_utils.py::AudioUtilsFunctionTester::test_spectrogram_power
FAILED tests/utils/test_audio_utils.py::AudioUtilsFunctionTester::test_spectrogram_shapes
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_save_pretrained
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_added_tokens
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_special
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_clean_up_tokenization_spaces
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_offsets_integration
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_chars
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_words
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_added_tokens
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_special
FAILED tests/models/tvlt/test_processor_tvlt.py::TvltProcessorTest::test_feature_extractor
FAILED tests/models/tvlt/test_processor_tvlt.py::TvltProcessorTest::test_image_processor
FAILED tests/models/tvlt/test_processor_tvlt.py::TvltProcessorTest::test_model_input_names
FAILED tests/models/tvlt/test_processor_tvlt.py::TvltProcessorTest::test_processor
FAILED tests/models/tvlt/test_processor_tvlt.py::TvltProcessorTest::test_save_load_pretrained_default
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_batch_0
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_batch_1_fork
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_batch_2_spawn
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_download_ignores_files
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_local_files
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_with_params
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_with_params_of_lm
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_feature_extractor
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_load_decoder_tokenizer_mismatch_content
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_model_input_names
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_offsets_integration_fast
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_offsets_integration_fast_batch
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_processor_from_auto_processor
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_save_load_pretrained_additional_features
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_save_load_pretrained_default
FAILED tests/models/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_tokenizer
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast_with_lm
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_return_timestamps_ctc_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_return_timestamps_in_preprocess
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt_seq2seq
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt_seq2seq_gen_kwargs
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_lm_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_local_lm_fast
FAILED tests/pipelines/test_pipelines_audio_classification.py::AudioClassificationPipelineTests::test_small_model_pt
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration_target
FAILED tests/models/speech_to_text/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_integration
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_integration
FAILED tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTest::test_zero_mean_unit_variance_normalization_trunc_np_longest
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_fusion_long_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_fusion_short_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_rand_trunc_long_input
FAILED tests/models/clap/test_feature_extraction_clap.py::ClapFeatureExtractionTest::test_integration_rand_trunc_short_input
FAILED tests/models/tvlt/test_feature_extraction_tvlt.py::TvltFeatureExtractionTest::test_integration
FAILED tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py::ASTFeatureExtractionTest::test_integration
FAILED tests/models/mctct/test_feature_extraction_mctct.py::MCTCTFeatureExtractionTest::test_integration
63 failed, 291 passed, 69 skipped, 130 warnings in 41.42s
src/transformers/models/clap/feature_extraction_clap.py: 229
src/transformers/models/clap/feature_extraction_clap.py: 241
src/transformers/models/mctct/feature_extraction_mctct.py: 181
src/transformers/models/speecht5/feature_extraction_speecht5.py: 131
src/transformers/models/speecht5/feature_extraction_speecht5.py: 141
src/transformers/models/wav2vec2/tokenization_wav2vec2.py: 587
src/transformers/models/wav2vec2/tokenization_wav2vec2.py: 638
src/transformers/models/whisper/feature_extraction_whisper.py: 114
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 452
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 468
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 624
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 625
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 668
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 674
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 675
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 676
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 678
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 679
tests/models/wav2vec2/test_tokenization_wav2vec2.py: 680
 M src/transformers/audio_utils.py
 M src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py
 M src/transformers/models/clap/feature_extraction_clap.py
 M src/transformers/models/mctct/feature_extraction_mctct.py
 M src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
 M src/transformers/models/speecht5/feature_extraction_speecht5.py
 M src/transformers/models/tvlt/feature_extraction_tvlt.py
 M src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/whisper/feature_extraction_whisper.py
 M tests/models/speecht5/test_feature_extraction_speecht5.py
 M tests/models/wav2vec2/test_feature_extraction_wav2vec2.py
 M tests/models/wav2vec2/test_tokenization_wav2vec2.py
 M tests/test_sequence_feature_extraction_common.py

~~~

**Assistant**

~~~
The 12 feature-extractor failures are the same as in the baseline. I still need to check that the other failures (processors, pipelines) are all network errors too.
~~~

#### 49. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q --tb=line tests/utils/test_audio_utils.py tests/models/wav2vec2/test_tokenization_wav2vec2.py tests/models/{tvlt,wav2vec2_with_lm}/test_processor*.py tests/pipelines/test_pipelines_{automatic_speech_recognition,audio_classification}.py tests/models/{whisper,clap,tvlt}/test_feature_extraction*.py 2>&1 | grep -E \"^(/|E )\" | sed 's/.*[0-9]: //' | cut -c1-130 | sort | uniq -c",
 "timeout_s": 900
}
~~~

**Result 49**

~~~
exit code 0, 44.6s
      1 AssertionError: "include" does not match "An error happened while trying to locate the files on the Hub and we cannot find the app
     12 ConnectionError: Couldn't reach 'hf-internal-testing/librispeech_asr_dummy' on the Hub (LocalEntryNotFoundError)
      1 OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make su
     10 OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models
     21 OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like
     13 huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the files on the Hub and we cannot find t

~~~

**Assistant**

~~~
The issue is fixed: a batched array or tensor is now treated as a batch, so an input of shape `(4, 10, 10)` comes back as `(4, 10, 10)` instead of `(1, 4, 10, 10)`. I ran the issue's example on a locally built feature extractor, since the `facebook/hubert-large-ls960-ft` checkpoint can't be downloaded here.

**Cause:** the check only recognised a batch when the outer container was a list or tuple. The same check was copied into eight audio feature extractors and the deprecated `Wav2Vec2Tokenizer`.

**Fix:** I added one helper, `split_audio_batch`, in `src/transformers/audio_utils.py`, and all nine places now use it:
- **Batch:** an array or tensor with more than one dimension, or a list or tuple of arrays, tensors, lists or tuples. Lists of PyTorch tensors used to be misread as well.
- **Single example:** a 1-D array, 1-D tensor or list of floats, as before.
- **Where it applies:** Wav2Vec2, Whisper, SpeechT5 (including `audio_target`), Speech2Text, CLAP, TVLT, AST, MCTCT and the tokenizer. I updated their docstrings to match.

**Behaviour changes to know about:**
- An array of shape `(1, N)` passed to Wav2Vec2 now gives `(1, N)`, not `(1, 1, N)`.
- A stereo array of shape `(2, N)` is read as two mono examples.
- Extractors that compute spectrograms still need 1-D audio per example. Only the ones that return raw waveforms accept extra dimensions, as in the issue.

**Tests:** I added a shared batching test that runs for all eight extractors, plus cases for the issue's example, SpeechT5 targets and the tokenizer. The NumPy and PyTorch cases failed before the fix and pass now.
- **Remaining failures:** the ones left in the audio tests I ran come from files that can't be downloaded without network access. The 12 in the feature extractor tests also failed before my change.
- **Not run:** the TensorFlow case is skipped because TensorFlow isn't installed. The SpeechT5 and Speech2Text processor tests need `sentencepiece`, and `ruff` isn't available here.
~~~

Session completed.
