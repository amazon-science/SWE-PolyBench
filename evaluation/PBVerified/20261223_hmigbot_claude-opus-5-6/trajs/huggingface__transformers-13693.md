# huggingface__transformers-13693

Local evaluation result: resolved.

Submitted patch SHA-256: `607ddc64600739f1382cb95fa2ba914a98466be2e5f9245efa5b6912cf11b3ce`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/feature_extraction_sequence_utils.py; ls tests | grep -i feature_extr; grep -rln "SequenceFeatureExtractor" src tests templates
~~~

#### 2. bash

~~~
cd /testbed; cat tests/test_sequence_feature_extraction_common.py; sed -n 60,260p src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
~~~

**Result 1**

~~~
exit code 0, 0.6s
8e908c8c [AutoTokenizer] Allow creation of tokenizers by tokenizer type (#13668)
2608944d up (#13688)
8565d38f Update modeling_flax_wav2vec2.py (#13680)
# coding=utf-8
# Copyright 2021 The HuggingFace Inc. team.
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
"""
 Sequence feature extraction class for common feature extractors to preprocess sequences.
"""
from typing import Dict, List, Optional, Union

import numpy as np

from .feature_extraction_utils import BatchFeature, FeatureExtractionMixin
from .file_utils import (
    PaddingStrategy,
    TensorType,
    _is_tensorflow,
    _is_torch,
    is_tf_available,
    is_torch_available,
    to_numpy,
)
from .utils import logging


logger = logging.get_logger(__name__)


class SequenceFeatureExtractor(FeatureExtractionMixin):
    """
    This is a general feature extraction class for speech recognition.

    Args:
        feature_size (:obj:`int`):
            The feature dimension of the extracted features.
        sampling_rate (:obj:`int`):
            The sampling rate at which the audio files should be digitalized expressed in Hertz per second (Hz).
        padding_value (:obj:`float`):
            The value that is used to fill the padding values / vectors.
    """

    def __init__(self, feature_size: int, sampling_rate: int, padding_value: float, **kwargs):
        self.feature_size = feature_size
        self.sampling_rate = sampling_rate
        self.padding_value = padding_value

        self.padding_side = kwargs.pop("padding_side", "right")
        self.return_attention_mask = kwargs.pop("return_attention_mask", True)

        super().__init__(**kwargs)

    def pad(
        self,
        processed_features: Union[
            BatchFeature,
            List[BatchFeature],
            Dict[str, BatchFeature],
            Dict[str, List[BatchFeature]],
            List[Dict[str, BatchFeature]],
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

        Padding side (left/right) padding values are defined at the feature extractor level (with
        ``self.padding_side``, ``self.padding_value``)

        .. note::

            If the ``processed_features`` passed are dictionary of numpy arrays, PyTorch tensors or TensorFlow tensors,
            the result will use the same type unless you provide a different tensor type with ``return_tensors``. In
            the case of PyTorch tensors, you will lose the specific device of your tensors however.

        Args:
            processed_features (:class:`~transformers.BatchFeature`, list of :class:`~transformers.BatchFeature`, :obj:`Dict[str, List[float]]`, :obj:`Dict[str, List[List[float]]` or :obj:`List[Dict[str, List[float]]]`):
                Processed inputs. Can represent one input (:class:`~transformers.BatchFeature` or :obj:`Dict[str,
                List[float]]`) or a batch of input values / vectors (list of :class:`~transformers.BatchFeature`,
                `Dict[str, List[List[float]]]` or `List[Dict[str, List[float]]]`) so you can use this method during
                preprocessing as well as in a PyTorch Dataloader collate function.

                Instead of :obj:`List[float]` you can have tensors (numpy arrays, PyTorch tensors or TensorFlow
                tensors), see the note above for the return type.
            padding (:obj:`bool`, :obj:`str` or :class:`~transformers.file_utils.PaddingStrategy`, `optional`, defaults to :obj:`True`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                * :obj:`True` or :obj:`'longest'`: Pad to the longest sequence in the batch (or no padding if only a
                  single sequence if provided).
                * :obj:`'max_length'`: Pad to a maximum length specified with the argument :obj:`max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided.
                * :obj:`False` or :obj:`'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of
                  different lengths).
            max_length (:obj:`int`, `optional`):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (:obj:`bool`):
                Activates truncation to cut input sequences longer than :obj:`max_length` to :obj:`max_length`.
            pad_to_multiple_of (:obj:`int`, `optional`):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                >= 7.5 (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (:obj:`bool`, `optional`):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                `What are a
...[4115 characters omitted]...
    return_attention_mask=return_attention_mask,
            )
            return BatchFeature(processed_features, tensor_type=return_tensors)

        batch_size = len(required_input)
        if not all(len(v) == batch_size for v in processed_features.values()):
            raise ValueError("Some items in the output dictionary have a different batch size than others.")

        truncated_inputs = []
        for i in range(batch_size):
            inputs = dict((k, v[i]) for k, v in processed_features.items())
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
            processed_features: Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
            max_length: maximum length of the returned list and optionally padding length (see below)
            padding_strategy: PaddingStrategy to use for padding.

                - PaddingStrategy.LONGEST Pad to the longest sequence in the batch
                - PaddingStrategy.MAX_LENGTH: Pad to the max length (default)
                - PaddingStrategy.DO_NOT_PAD: Do not pad
                The feature_extractor padding sides are defined in self.padding_side:

                    - 'left': pads on the left of the sequences
                    - 'right': pads on the right of the sequences
            pad_to_multiple_of: (optional) Integer if set will pad the sequence to a multiple of the provided value.
                This is especially useful to enable the use of Tensor Core on NVIDIA hardware with compute capability
                >= 7.5 (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask: (optional) Set to False to avoid returning attention mask (default: set to model specifics)
        """
        required_input = processed_features[self.model_input_names[0]]

        if padding_strategy == PaddingStrategy.LONGEST:
            max_length = len(required_input)

        if max_length is not None and pad_to_multiple_of is not None and (max_length % pad_to_multiple_of != 0):
            max_length = ((max_length // pad_to_multiple_of) + 1) * pad_to_multiple_of

        needs_to_be_padded = padding_strategy != PaddingStrategy.DO_NOT_PAD and len(required_input) < max_length

        if needs_to_be_padded:
            difference = max_length - len(required_input)
            if self.padding_side == "right":
                if return_attention_mask:
                    attention_mask = np.zeros(max_length, dtype=np.int32)
                    attention_mask[: len(required_input)] = 1
                    processed_features["attention_mask"] = attention_mask
                padding_shape = ((0, difference), (0, 0)) if self.feature_size > 1 else (0, difference)
                processed_features[self.model_input_names[0]] = np.pad(
                    required_input, padding_shape, "constant", constant_values=self.padding_value
                )
            elif self.padding_side == "left":
                if return_attention_mask:
                    attention_mask = np.zeros(max_length, dtype=np.int32)
                    attention_mask[-len(required_input) :] = 1
                    processed_features["attention_mask"] = attention_mask
                padding_shape = ((difference, 0), (0, 0)) if self.feature_size > 1 else (difference, 0)
                processed_features[self.model_input_names[0]] = np.pad(
                    required_input, padding_shape, "constant", constant_values=self.padding_value
                )
            else:
                raise ValueError("Invalid padding strategy:" + str(self.padding_side))
        elif return_attention_mask and "attention_mask" not in processed_features:
            processed_features["attention_mask"] = np.ones(len(required_input), dtype=np.int32)

        return processed_features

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
            processed_features: Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
            max_length: maximum length of the returned list and optionally padding length (see below)
            pad_to_multiple_of: (optional) Integer if set will pad the sequence to a multiple of the provided value.
                This is especially useful to enable the use of Tensor Core on NVIDIA hardware with compute capability
                >= 7.5 (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            truncation: (optional) Activates truncation to cut input sequences longer than `max_length` to `max_length`.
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
                    f"When setting ``padding={PaddingStrategy.MAX_LENGTH}``, make sure that" f" max_length is defined"
                )

        # Test if we have a padding value
        if padding_strategy != PaddingStrategy.DO_NOT_PAD and (self.padding_value is None):
            raise ValueError(
                "Asking to pad but the feature_extractor does not have a padding value. "
                "Please select a value to use as `padding_value`. For example: `feature_extractor.padding_value = 0.0`."
            )

        return padding_strategy
test_feature_extraction_auto.py
test_feature_extraction_beit.py
test_feature_extraction_clip.py
test_feature_extraction_common.py
test_feature_extraction_deit.py
test_feature_extraction_detr.py
test_feature_extraction_layoutlmv2.py
test_feature_extraction_speech_to_text.py
test_feature_extraction_vit.py
test_feature_extraction_wav2vec2.py
test_pipelines_feature_extraction.py
test_sequence_feature_extraction_common.py
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
src/transformers/models/wav2vec2/processing_wav2vec2.py
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
src/transformers/models/layoutlmv2/processing_layoutlmv2.py
src/transformers/models/speech_to_text_2/processing_speech_to_text_2.py
src/transformers/pipelines/automatic_speech_recognition.py
src/transformers/__init__.py
src/transformers/feature_extraction_utils.py
src/transformers/feature_extraction_sequence_utils.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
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

    @require_torch
    def test_batch_feature_pt(self):
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(equal_length=True)
        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        input_name = feat_extract.model_input_names[0]

        processed_features = BatchFeature({input_name: speech_inputs}, tensor_type="pt")

        batch_features_input = processed_features[input_name]

        if len(batch_features_input.shape) < 3:
            batch_features_input = batch_features_input[:, :, None]

        self.assertTrue(
            batch_features_input.shape
            == (self.feat_extract_tester.batch_size, len(speech_inputs[0]), self.feat_extract_tester.feature_size)
        )

    @require_tf
    def test_batch_feature_tf(self):
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(equal_length=True)
        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        input_name = feat_extract.model_input_names[0]

        processed_features = BatchFeature({input_name: speech_inputs}, tensor_type="tf")

        batch_features_input = processed_features[input_name]

        if len(batch_features_input.shape) < 3:
            batch_features_input = batch_features_input[:, :, None]

        self.assertTrue(
            batch_features_input.shape
            == (self.feat_extract_tester.batch_size, len(speech_inputs[0]), self.feat_extract_tester.feature_size)
        )

    def _check_padding(self, numpify=False):
        def _inputs_have_equal_length(input):
            length = len(input[0])
            for input_slice in input[1:]:
                if len(input_slice) != length:
                    return False
            return True

        def _inputs_are_equal(input_1, input_2):
            if len(input_1) != len(input_2):
                return False

            for input_slice_1, input_slice_2 in zip(input_1, input_2):
                if not np.allclose(np.asarray(input_slice_1), np.asarray(input_slice_2), atol=1e-3):
                    return False
            return True

        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(numpify=numpify)
        input_name = feat_extract.model_input_names[0]

        processed_features = BatchFeature({input_name: speech_inputs})

        pad_diff = self.feat_extract_tester.seq_length_diff
        pad_max_length = self.feat_extract_tester.max_seq_length + pad_diff
        pad_min_length = self.feat_extract_tester.min_seq_length
        batch_size = self.feat_extract_tester.batch_size
        feature_size = self.feat_extract_tester.feature_size

        # test padding for List[int] + numpy
        input_1 = feat_extract.pad(processed_features, padding=False)
        input_1 = input_1[input_name]

        input_2 = feat_extract.pad(processed_features, padding="longest")
        input_2 = input_2[input_name]

        input_3 = feat_extract.pad(processed_features, padding="max_length", max_length=len(speech_inputs[-1]))
        input_3 = input_3[input_name]

        input_4 = feat_extract.pad(processed_features, padding="longest", return_tensors="np")
        input_4 = input_4[input_name]

        # max_length parameter has to be provided when setting `padding="max_length"`
        with self.assertRaises(ValueError):
            feat_extract.pad(processed_features, padding="max_length")[input_name]

        input_5 = feat_extract.pad(
            processed_features, padding="
...[10950 characters omitted]...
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
            list(processed_pad.attention_mask.shape), list((processed_pad[input_name].shape[0], max_length))
        )
        self.assertListEqual(
            processed_pad.attention_mask[:, :max_length].sum(-1).tolist(), [max_length for x in speech_inputs]
        )

                For Wav2Vec2 models that have set ``config.feat_extract_norm == "layer"``, such as `wav2vec2-lv60
                <https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self>`__, :obj:`attention_mask` should be
                passed for batched inference.
    """

    model_input_names = ["input_values", "attention_mask"]

    def __init__(
        self,
        feature_size=1,
        sampling_rate=16000,
        padding_value=0.0,
        return_attention_mask=False,
        do_normalize=True,
        **kwargs
    ):
        super().__init__(feature_size=feature_size, sampling_rate=sampling_rate, padding_value=padding_value, **kwargs)
        self.return_attention_mask = return_attention_mask
        self.do_normalize = do_normalize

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
        **kwargs
    ) -> BatchFeature:
        """
        Main method to featurize and prepare for the model one or several sequence(s). sequences.

        Args:
            raw_speech (:obj:`np.ndarray`, :obj:`List[float]`, :obj:`List[np.ndarray]`, :obj:`List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrays or a list of list of float values.
            padding (:obj:`bool`, :obj:`str` or :class:`~transformers.file_utils.PaddingStrategy`, `optional`, defaults to :obj:`False`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                * :obj:`True` or :obj:`'longest'`: Pad to the longest sequence in the batch (or no padding if only a
                  single sequence if provided).
                * :obj:`'max_length'`: Pad to a maximum length specified with the argument :obj:`max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided.
                * :obj:`False` or :obj:`'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of
                  different lengths).
            max_length (:obj:`int`, `optional`):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (:obj:`bool`):
                Activates truncation to cut input sequences longer than `max_length` to `max_length`.
            pad_to_multiple_of (:obj:`int`, `optional`):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                >= 7.5 (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (:obj:`bool`, `optional`):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                `What are attention masks? <../glossary.html#attention-mask>`__

                .. note::

                    Wav2Vec2 models that have set ``config.feat_extract_norm == "group"``, such as `wav2vec2-base
                    <https://huggingface.co/facebook/wav2vec2-base-960h>`__, have **not** been trained using
                    :obj:`attention_mask`. For such models, :obj:`input_values` should simply be padded with 0 and no
                    :obj:`attention_mask` should be passed.

                    For Wav2Vec2 models that have set ``config.feat_extract_norm == "layer"``, such as `wav2vec2-lv60
                    <https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self>`__, :obj:`attention_mask` should be
                    passed for batched inference.

            return_tensors (:obj:`str` or :class:`~transformers.file_utils.TensorType`, `optional`):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                * :obj:`'tf'`: Return TensorFlow :obj:`tf.constant` objects.
                * :obj:`'pt'`: Return PyTorch :obj:`torch.Tensor` objects.
                * :obj:`'np'`: Return Numpy :obj:`np.ndarray` objects.
            sampling_rate (:obj:`int`, `optional`):
                The sampling rate at which the ``raw_speech`` input was sampled. It is strongly recommended to pass
                ``sampling_rate`` at the forward call to prevent silent errors.
            padding_value (:obj:`float`, defaults to 0.0):
        """

        if sampling_rate is not None:
            if sampling_rate != self.sampling_rate:
                raise ValueError(
                    f"The model corresponding to this feature extractor: {self} was trained using a sampling rate of {self.sampling_rate}."
                    f"Please make sure that the provided `raw_speech` input was sampled with {self.sampling_rate} and not {sampling_rate}."
                )
        else:
            logger.warning(
                "It is strongly recommended to pass the ``sampling_rate`` argument to this function."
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

#### 3. bash

~~~
cd /testbed; sed -n 60,260p src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py; cat tests/test_feature_extraction_wav2vec2.py tests/test_feature_extraction_speech_to_text.py; sed -n 60,140p src/transformers/feature_extraction_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.3s

    model_input_names = ["input_features", "attention_mask"]

    def __init__(
        self,
        feature_size=80,
        sampling_rate=16000,
        num_mel_bins=80,
        padding_value=0.0,
        do_ceptral_normalize=True,
        normalize_means=True,
        normalize_vars=True,
        **kwargs
    ):
        super().__init__(feature_size=feature_size, sampling_rate=sampling_rate, padding_value=padding_value, **kwargs)
        self.num_mel_bins = num_mel_bins
        self.do_ceptral_normalize = do_ceptral_normalize
        self.normalize_means = normalize_means
        self.normalize_vars = normalize_vars
        self.return_attention_mask = True

    def _extract_fbank_features(
        self,
        waveform: np.ndarray,
    ) -> np.ndarray:
        """
        Get mel-filter bank features using TorchAudio. Note that TorchAudio requires 16-bit signed integers as inputs
        and hence the waveform should not be normalized before feature extraction.
        """
        waveform = waveform * (2 ** 15)  # Kaldi compliance: 16-bit signed integers
        waveform = torch.from_numpy(waveform).unsqueeze(0)
        features = ta_kaldi.fbank(waveform, num_mel_bins=self.num_mel_bins, sample_frequency=self.sampling_rate)
        return features.numpy()

    @staticmethod
    def utterance_cmvn(
        x: np.ndarray,
        input_length: int,
        normalize_means: Optional[bool] = True,
        normalize_vars: Optional[bool] = True,
        padding_value: float = 0.0,
    ) -> np.ndarray:
        # make sure we normalize float32 arrays
        if normalize_means:
            mean = x[:input_length].mean(axis=0)
            x = np.subtract(x, mean)
        if normalize_vars:
            std = x[:input_length].std(axis=0)
            x = np.divide(x, std)

        if input_length < x.shape[0]:
            x[input_length:] = padding_value

        # make sure array is in float32
        x = x.astype(np.float32)

        return x

    def normalize(
        self, input_features: List[np.ndarray], attention_mask: Optional[np.ndarray] = None
    ) -> List[np.ndarray]:
        lengths = attention_mask.sum(-1) if attention_mask is not None else [x.shape[0] for x in input_features]
        return [
            self.utterance_cmvn(x, n, self.normalize_means, self.normalize_vars, self.padding_value)
            for x, n in zip(input_features, lengths)
        ]

    def __call__(
        self,
        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        truncation: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        sampling_rate: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
        **kwargs
    ) -> BatchFeature:
        """
        Main method to featurize and prepare for the model one or several sequence(s). sequences.

        Args:
            raw_speech (:obj:`np.ndarray`, :obj:`List[float]`, :obj:`List[np.ndarray]`, :obj:`List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrays or a list of list of float values.
            padding (:obj:`bool`, :obj:`str` or :class:`~transformers.file_utils.PaddingStrategy`, `optional`, defaults to :obj:`True`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                * :obj:`True` or :obj:`'longest'`: Pad to the longest sequence in the batch (or no padding if only a
                  single sequence if provided).
                * :obj:`'max_length'`: Pad to a maximum length specified with the argument :obj:`max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided.
                * :obj:`False` or :obj:`'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of
                  different lengths).
            max_length (:obj:`int`, `optional`):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (:obj:`bool`):
                Activates truncation to cut input sequences longer than `max_length` to `max_length`.
            pad_to_multiple_of (:obj:`int`, `optional`):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                >= 7.5 (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (:obj:`bool`, `optional`):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                `What are attention masks? <../glossary.html#attention-mask>`__

                .. note::

                    For Speech2TextTransoformer models, :obj:`attention_mask` should alwys be passed for batched
                    inference, to avoid subtle bugs.

            return_tensors (:obj:`str` or :class:`~transformers.file_utils.TensorType`, `optional`):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                * :obj:`'tf'`: Return TensorFlow :obj:`tf.constant` objects.
                * :obj:`'pt'`: Return PyTorch :obj:`torch.Tensor` objects.
                * :obj:`'np'`: Return Numpy :obj:`np.ndarray` objects.
            sampling_rate (:obj:`int`, `optional`):
                The sampling rate at which the :obj:`raw_speech` input was sampled. It is strongly recommended to pass
                :obj:`sampling_rate` at the forward
...[15656 characters omitted]...
nTest(SequenceFeatureExtractionTestMixin, unittest.TestCase):

    feature_extraction_class = Speech2TextFeatureExtractor if is_speech_available() else None

    def setUp(self):
        self.feat_extract_tester = Speech2TextFeatureExtractionTester(self)

    def _check_zero_mean_unit_variance(self, input_vector):
        self.assertTrue(np.all(np.mean(input_vector, axis=0) < 1e-3))
        self.assertTrue(np.all(np.abs(np.var(input_vector, axis=0) - 1) < 1e-3))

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
            fbank_feat_lengths = [np.sum(x) for x in attention_mask]

            self._check_zero_mean_unit_variance(input_features[0][: fbank_feat_lengths[0]])
            self.assertTrue(input_features[0][fbank_feat_lengths[0] :].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_features[1][: fbank_feat_lengths[1]])
            self.assertTrue(input_features[0][fbank_feat_lengths[1] :].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_features[2][: fbank_feat_lengths[2]])

    def test_cepstral_mean_and_variance_normalization_trunc_max_length(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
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
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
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

        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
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
        self.assertEqual(input_features.shape, (3, 6, 24))
    This class is derived from a python dictionary and can be used as a dictionary.

    Args:
        data (:obj:`dict`):
            Dictionary of lists/arrays/tensors returned by the __call__/pad methods ('input_values', 'attention_mask',
            etc.).
        tensor_type (:obj:`Union[None, str, TensorType]`, `optional`):
            You can give a tensor_type here to convert the lists of integers in PyTorch/TensorFlow/Numpy Tensors at
            initialization.
    """

    def __init__(self, data: Optional[Dict[str, Any]] = None, tensor_type: Union[None, str, TensorType] = None):
        super().__init__(data)
        self.convert_to_tensors(tensor_type=tensor_type)

    def __getitem__(self, item: str) -> Union[Any]:
        """
        If the key is a string, returns the value of the dict associated to :obj:`key` ('input_values',
        'attention_mask', etc.).
        """
        if isinstance(item, str):
            return self.data[item]
        else:
            raise KeyError("Indexing with integers is not available when using Python based feature extractors")

    def __getattr__(self, item: str):
        try:
            return self.data[item]
        except KeyError:
            raise AttributeError

    def __getstate__(self):
        return {"data": self.data}

    def __setstate__(self, state):
        if "data" in state:
            self.data = state["data"]

    # Copied from transformers.tokenization_utils_base.BatchEncoding.keys
    def keys(self):
        return self.data.keys()

    # Copied from transformers.tokenization_utils_base.BatchEncoding.values
    def values(self):
        return self.data.values()

    # Copied from transformers.tokenization_utils_base.BatchEncoding.items
    def items(self):
        return self.data.items()

    def convert_to_tensors(self, tensor_type: Optional[Union[str, TensorType]] = None):
        """
        Convert the inner content to tensors.

        Args:
            tensor_type (:obj:`str` or :class:`~transformers.file_utils.TensorType`, `optional`):
                The type of tensors to use. If :obj:`str`, should be one of the values of the enum
                :class:`~transformers.file_utils.TensorType`. If :obj:`None`, no modification is done.
        """
        if tensor_type is None:
            return self

        # Convert to TensorType
        if not isinstance(tensor_type, TensorType):
            tensor_type = TensorType(tensor_type)

        # Get a function reference for the correct framework
        if tensor_type == TensorType.TENSORFLOW:
            if not is_tf_available():
                raise ImportError(
                    "Unable to convert output to TensorFlow tensors format, TensorFlow is not installed."
                )
            import tensorflow as tf

            as_tensor = tf.constant
            is_tensor = tf.is_tensor
        elif tensor_type == TensorType.PYTORCH:
            if not is_torch_available():
                raise ImportError("Unable to convert output to PyTorch tensors format, PyTorch is not installed.")
            import torch


~~~

#### 4. bash

~~~
cd /testbed; grep -n "What are a" src/transformers/feature_extraction_sequence_utils.py; sed -n 118,215p src/transformers/feature_extraction_sequence_utils.py; echo =======; sed -n 128,180p src/transformers/feature_extraction_utils.py; echo ======; sed -n 185,270p src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py; grep -n "def to_numpy" -A18 src/transformers/file_utils.py
~~~

**Result 4**

~~~
exit code 0, 0.3s
122:                `What are attention masks? <../glossary.html#attention-mask>`__
            return_attention_mask (:obj:`bool`, `optional`):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                `What are attention masks? <../glossary.html#attention-mask>`__
            return_tensors (:obj:`str` or :class:`~transformers.file_utils.TensorType`, `optional`):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                * :obj:`'tf'`: Return TensorFlow :obj:`tf.constant` objects.
                * :obj:`'pt'`: Return PyTorch :obj:`torch.Tensor` objects.
                * :obj:`'np'`: Return Numpy :obj:`np.ndarray` objects.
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
                "You should supply an instance of :class:`~transformers.BatchFeature` or list of :class:`~transformers.BatchFeature` to this method"
                f"that includes {self.model_input_names[0]}, but you provided {list(processed_features.keys())}"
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
            if is_tf_available() and _is_tensorflow(first_element):
                return_tensors = "tf"
            elif is_torch_available() and _is_torch(first_element):
                return_tensors = "pt"
            elif isinstance(first_element, (int, float, list, tuple, np.ndarray)):
                return_tensors = "np"
            else:
                raise ValueError(
                    f"type of {first_element} unknown: {type(first_element)}. "
                    f"Should be one of a python, numpy, pytorch or tensorflow object."
                )

        for key, value in processed_features.items():
            if isinstance(value[0], (int, float)):
                processed_features[key] = to_numpy(value)
            else:
                processed_features[key] = [to_numpy(v) for v in value]

        # Convert padding_strategy in PaddingStrategy
        padding_strategy = self._get_padding_strategies(padding=padding, max_length=max_length)

        required_input = processed_features[self.model_input_names[0]]
        if required_input and not isinstance(required_input[0], np.ndarray):
            # truncation
            processed_features = self._truncate(
                processed_features,
                max_length=max_length,
                pad_to_multiple_of=pad_to_multiple_of,
                truncation=truncation,
            )
            # padding
            processed_features = self._pad(
                processed_features,
                max_length=max_length,
                padding_strategy=padding_strategy,
                pad_to_multiple_of=pad_to_multiple_of,
                return_attention_mask=return_attention_mask,
            )
            return BatchFeature(processed_features, tensor_type=return_tensors)

        batch_size = len(required_input)
        if not all(len(v) == batch_size for v in processed_features.values()):
            raise ValueError("Some items in the output dictionary have a different batch size than others.")

        truncated_inputs = []
        for i in range(batch_size):
            inputs = dict((k, v[i]) for k, v in processed_features.items())
            # truncation
 =======
            if not is_tf_available():
                raise ImportError(
                    "Unable to convert output to TensorFlow tensors format, TensorFlow is not installed."
                )
            import tensorflow as tf

            as_tensor = tf.constant
            is_tensor = tf.is_tensor
        elif tensor_type == TensorType.PYTORCH:
            if not is_torch_available():
                raise ImportError("Unable to convert output to PyTorch tensors format, PyTorch is not installed.")
            import torch

            as_tensor = torch.tensor
            is_tensor = torch.is_tensor
        elif tensor_type == TensorType.JAX:
            if not is_flax_available():
                raise ImportError("Unable to convert output to JAX tensors format, JAX is not installed.")
            import jax.numpy as jnp  # noqa: F811

            as_tensor = jnp.array
            is_tensor = _is_jax
        else:
            as_tensor = np.asarray
            is_tensor = _is_numpy

        # Do the tensor conversion in batch
        for key, value in self.items():
            try:
                if not is_tensor(value):
                    tensor = as_tensor(value)

                    self[key] = tensor
            except:  # noqa E722
                if key == "overflowing_values":
                    raise ValueError("Unable to create tensor returning overflowing values of different lengths. ")
                raise ValueError(
                    "Unable to create tensor, you should probably activate padding "
                    "with 'padding=True' to have batched tensors with the same length."
                )

        return self

    @torch_required
    # Copied from transformers.tokenization_utils_base.BatchEncoding.to with BatchEncoding->BatchFeature
    def to(self, device: Union[str, "torch.device"]) -> "BatchFeature":
        """
        Send all values to device by calling :obj:`v.to(device)` (PyTorch only).

        Args:
            device (:obj:`str` or :obj:`torch.device`): The device to put the tensors on.

        Returns:
======
            padding_value (:obj:`float`, defaults to 0.0):
                The value that is used to fill the padding values / vectors.
        """

        if sampling_rate is not None:
            if sampling_rate != self.sampling_rate:
                raise ValueError(
                    f"The model corresponding to this feature extractor: {self} was trained using a sampling rate of {self.sampling_rate}."
                    f"Please make sure that the provided `raw_speech` input was sampled with {self.sampling_rate} and not {sampling_rate}."
                )
        else:
            logger.warning(
                "It is strongly recommended to pass the `sampling_rate` argument to this function."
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
1866:def to_numpy(obj):
1867-    """
1868-    Convert a TensorFlow tensor, PyTorch tensor, Numpy array or python list to a Numpy array.
1869-    """
1870-    if isinstance(obj, (dict, UserDict)):
1871-        return {k: to_numpy(v) for k, v in obj.items()}
1872-    elif isinstance(obj, (list, tuple)):
1873-        return np.array(obj)
1874-    elif is_tf_available() and _is_tensorflow(obj):
1875-        return obj.numpy()
1876-    elif is_torch_available() and _is_torch(obj):
1877-        return obj.detach().cpu().numpy()
1878-    elif is_flax_available() and _is_jax(obj):
1879-        return np.asarray(obj)
1880-    else:
1881-        return obj
1882-
1883-
1884-class ModelOutput(OrderedDict):

~~~

#### 5. bash

~~~
cd /testbed; sed -n 150,330p tests/test_sequence_feature_extraction_common.py
~~~

**Result 5**

~~~
exit code 0, 0.3s
        self.assertFalse(_inputs_have_equal_length(input_1))
        self.assertTrue(_inputs_have_equal_length(input_2))
        self.assertTrue(_inputs_have_equal_length(input_3))
        self.assertTrue(_inputs_are_equal(input_2, input_3))
        self.assertTrue(len(input_1[0]) == pad_min_length)
        self.assertTrue(len(input_1[1]) == pad_min_length + pad_diff)
        self.assertTrue(input_4.shape[:2] == (batch_size, len(input_3[0])))
        self.assertTrue(input_5.shape[:2] == (batch_size, pad_max_length))

        if feature_size > 1:
            self.assertTrue(input_4.shape[2] == input_5.shape[2] == feature_size)

        # test padding for `pad_to_multiple_of` for List[int] + numpy
        input_6 = feat_extract.pad(processed_features, pad_to_multiple_of=10)
        input_6 = input_6[input_name]

        input_7 = feat_extract.pad(processed_features, padding="longest", pad_to_multiple_of=10)
        input_7 = input_7[input_name]

        input_8 = feat_extract.pad(
            processed_features, padding="max_length", pad_to_multiple_of=10, max_length=pad_max_length
        )
        input_8 = input_8[input_name]

        input_9 = feat_extract.pad(
            processed_features,
            padding="max_length",
            pad_to_multiple_of=10,
            max_length=pad_max_length,
            return_tensors="np",
        )
        input_9 = input_9[input_name]

        self.assertTrue(all(len(x) % 10 == 0 for x in input_6))
        self.assertTrue(_inputs_are_equal(input_6, input_7))

        expected_mult_pad_length = pad_max_length if pad_max_length % 10 == 0 else (pad_max_length // 10 + 1) * 10
        self.assertTrue(all(len(x) == expected_mult_pad_length for x in input_8))
        self.assertTrue(input_9.shape[:2], (batch_size, expected_mult_pad_length))

        if feature_size > 1:
            self.assertTrue(input_9.shape[2] == feature_size)

        # Check padding value is correct
        padding_vector_sum = (np.ones(self.feat_extract_tester.feature_size) * feat_extract.padding_value).sum()
        self.assertTrue(
            abs(np.asarray(input_2[0])[pad_min_length:].sum() - padding_vector_sum * (pad_max_length - pad_min_length))
            < 1e-3
        )
        self.assertTrue(
            abs(
                np.asarray(input_2[1])[pad_min_length + pad_diff :].sum()
                - padding_vector_sum * (pad_max_length - pad_min_length - pad_diff)
            )
            < 1e-3
        )
        self.assertTrue(
            abs(
                np.asarray(input_2[2])[pad_min_length + 2 * pad_diff :].sum()
                - padding_vector_sum * (pad_max_length - pad_min_length - 2 * pad_diff)
            )
            < 1e-3
        )
        self.assertTrue(
            abs(input_5[0, pad_min_length:].sum() - padding_vector_sum * (pad_max_length - pad_min_length)) < 1e-3
        )
        self.assertTrue(
            abs(input_9[0, pad_min_length:].sum() - padding_vector_sum * (expected_mult_pad_length - pad_min_length))
            < 1e-3
        )

    def _check_truncation(self, numpify=False):
        def _inputs_have_equal_length(input):
            length = len(input[0])
            for input_slice in input[1:]:
                if len(input_slice) != length:
                    return False
            return True

        def _inputs_are_equal(input_1, input_2):
            if len(input_1) != len(input_2):
                return False

            for input_slice_1, input_slice_2 in zip(input_1, input_2):
                if not np.allclose(np.asarray(input_slice_1), np.asarray(input_slice_2), atol=1e-3):
                    return False
            return True

        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)
        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(numpify=numpify)
        input_name = feat_extract.model_input_names[0]

        processed_features = BatchFeature({input_name: speech_inputs})

        # truncate to smallest
        input_1 = feat_extract.pad(
            processed_features, padding="max_length", max_length=len(speech_inputs[0]), truncation=True
        )
        input_1 = input_1[input_name]

        input_2 = feat_extract.pad(processed_features, padding="max_length", max_length=len(speech_inputs[0]))
        input_2 = input_2[input_name]

        self.assertTrue(_inputs_have_equal_length(input_1))
        self.assertFalse(_inputs_have_equal_length(input_2))

        # truncate to smallest with np
        input_3 = feat_extract.pad(
            processed_features,
            padding="max_length",
            max_length=len(speech_inputs[0]),
            return_tensors="np",
            truncation=True,
        )
        input_3 = input_3[input_name]

        input_4 = feat_extract.pad(
            processed_features, padding="max_length", max_length=len(speech_inputs[0]), return_tensors="np"
        )
        input_4 = input_4[input_name]

        self.assertTrue(_inputs_have_equal_length(input_3))
        self.assertTrue(input_3.shape[1] == len(speech_inputs[0]))

        # since truncation forces padding to be smaller than longest input
        # function can't return `np.ndarray`, but has to return list
        self.assertFalse(_inputs_have_equal_length(input_4))

        # truncate to middle
        input_5 = feat_extract.pad(
            processed_features,
            padding="max_length",
            max_length=len(speech_inputs[1]),
            truncation=True,
            return_tensors="np",
        )
        input_5 = input_5[input_name]

        input_6 = feat_extract.pad(
            processed_features, padding="max_length", max_length=len(speech_inputs[1]), truncation=True
        )
        input_6 = input_6[input_name]

        input_7 = feat_extract.pad(
            processed_features, padding="max_length", max_length=len(speech_inputs[1]), return_tensors="np"
        )
        input_7 = input_7[input_name]

        self.assertTrue(input_5.shape[1] == len(speech_inputs[1]))
        self.assertTrue(_inputs_have_equal_length(input_5))
        self.assertTrue(_inputs_have_equal_length(input_6))
        self.assertTrue(_inputs_are_equal(input_5, input_6))

        # since truncation forces padding to be smaller than longest input
        # function can't return `np.ndarray`, but has to return list
        self.assertFalse(_inputs_have_equal_length(input_7))
        self.assertTrue(len(input_7[-1]) == len(speech_inputs[-1]))

        # padding has to be max_length when setting `truncation=True`
        with self.assertRaises(ValueError):
            feat_extract.pad(processed_features, truncation=True)[input_name]

        # padding has to be max_length when setting `truncation=True`
        with self.assertRaises(ValueError):
            feat_extract.pad(processed_features, padding="longest", truncation=True)[input_name]

        # padding has to be max_length when setting `truncation=True`
        with self.assertRaises(ValueError):
            feat_extract.pad(processed_features, padding="longest", truncation=True)[input_name]

        # max_length parameter has to be provided when setting `truncation=True` and padding="max_length"
        with self.assertRaises(ValueError):
            feat_extract.pad(processed_features, padding="max_length", truncation=True)[input_name]

        # test truncation for `pad_to_multiple_of` for List[int] + numpy
        pad_to_multiple_of = 12
        input_8 = feat_extract.pad(
            processed_features,
            padding="max_length",
            max_length=len(speech_inputs[0]),
            pad_to_multiple_of=pad_to_multiple_of,

~~~

#### 6. bash

~~~
cd /testbed; sed -n 15,240p tests/test_feature_extraction_wav2vec2.py; echo =====; sed -n 15,115p tests/test_feature_extraction_speech_to_text.py
~~~

**Result 6**

~~~
exit code 0, 0.4s


import itertools
import random
import unittest

import numpy as np

from transformers import WAV_2_VEC_2_PRETRAINED_MODEL_ARCHIVE_LIST, Wav2Vec2Config, Wav2Vec2FeatureExtractor
from transformers.testing_utils import require_torch, slow

from .test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin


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
=====


import itertools
import random
import unittest

import numpy as np

from transformers import is_speech_available
from transformers.testing_utils import require_torch, require_torchaudio

from .test_sequence_feature_extraction_common import SequenceFeatureExtractionTestMixin


if is_speech_available():
    from transformers import Speech2TextFeatureExtractor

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


@require_torch
@require_torchaudio
class Speech2TextFeatureExtractionTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        min_seq_length=400,
        max_seq_length=2000,
        feature_size=24,
        num_mel_bins=24,
        padding_value=0.0,
        sampling_rate=16_000,
        return_attention_mask=True,
        do_normalize=True,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.min_seq_length = min_seq_length
        self.max_seq_length = max_seq_length
        self.seq_length_diff = (self.max_seq_length - self.min_seq_length) // (self.batch_size - 1)
        self.feature_size = feature_size
        self.num_mel_bins = num_mel_bins
        self.padding_value = padding_value
        self.sampling_rate = sampling_rate
        self.return_attention_mask = return_attention_mask
        self.do_normalize = do_normalize

    def prepare_feat_extract_dict(self):
        return {
            "feature_size": self.feature_size,
            "num_mel_bins": self.num_mel_bins,
            "padding_value": self.padding_value,
            "sampling_rate": self.sampling_rate,
            "return_attention_mask": self.return_attention_mask,
            "do_normalize": self.do_normalize,
        }

    def prepare_inputs_for_common(self, equal_length=False, numpify=False):
        def _flatten(list_of_lists):
            return list(itertools.chain(*list_of_lists))

        if equal_length:
            speech_inputs = [floats_list((self.max_seq_length, self.feature_size)) for _ in range(self.batch_size)]
        else:
            # make sure that inputs increase in size
            speech_inputs = [
                floats_list((x, self.feature_size))
                for x in range(self.min_seq_length, self.max_seq_length, self.seq_length_diff)
            ]
        if numpify:
            speech_inputs = [np.asarray(x) for x in speech_inputs]
        return speech_inputs


@require_torch
@require_torchaudio
class Speech2TextFeatureExtractionTest(SequenceFeatureExtractionTestMixin, unittest.TestCase):

    feature_extraction_class = Speech2TextFeatureExtractor if is_speech_available() else None

    def setUp(self):
        self.feat_extract_tester = Speech2TextFeatureExtractionTester(self)

    def _check_zero_mean_unit_variance(self, input_vector):
        self.assertTrue(np.all(np.mean(input_vector, axis=0) < 1e-3))
        self.assertTrue(np.all(np.abs(np.var(input_vector, axis=0) - 1) < 1e-3))

~~~

#### 7. bash

~~~
cd /testbed; git log --oneline -8 -- src/transformers/feature_extraction_sequence_utils.py; H=$(git log --format=%h -1 --grep=13650); echo $H; git show $H --stat | cat; git show $H -- src | head -420; grep -rn "extractor\.pad(" src examples templates | head -20; python -c "import torch,numpy,transformers;print(torch.__version__,numpy.__version__,transformers.__file__)"; python -c "import tensorflow as t;print(t.__version__)" 2>&1 | tail -1;python -c "import torchaudio" 2>&1 | tail -1
~~~

**Result 7**

~~~
exit code 0, 12.5s
1417978c [SequenceFeatureExtractor] Rewrite padding logic from pure python to numpy (#13650)
4d5b4c78 Feature Extractor: Wav2Vec2 & Speech2Text - Allow truncation + padding=longest (#13600)
d7b3b709 [Wav2Vec2] Fix normalization for non-padded tensors (#13512)
73caccde fix bug (#13051)
f6e25447 [Sequence Feature Extraction] Add truncation (#12804)
b24ead87 fix some typos in docs, comments, logging/errors (#11432)
2199608c Make a base init in FeatureExtractionMixin (#11074)
9a06b6b1 [FeatureExtractorSavingUtils] Refactor PretrainedFeatureExtractor (#10594)
1417978c
commit 1417978cd49181fd08837e7722c34dd5c8c113e3
Author: [author removed]
Date:   Tue Sep 21 17:10:13 2021 +0300

    [SequenceFeatureExtractor] Rewrite padding logic from pure python to numpy (#13650)

    * Test np padding

    * Pass feature extraction tests

    * Update type hints

    * Fix flaky integration tests

    * Try a more stable waveform

    * Add to_numpy jax support

    * int32 attention masks

    * Refactor normalization tests

 .../feature_extraction_sequence_utils.py           | 67 ++++++++++---------
 src/transformers/file_utils.py                     | 20 ++++++
 .../feature_extraction_speech_to_text.py           | 15 ++---
 tests/test_feature_extraction_speech_to_text.py    | 77 +++++++---------------
 tests/test_feature_extraction_wav2vec2.py          | 50 ++++++--------
 tests/test_modeling_speech_to_text.py              | 14 ++--
 .../test_pipelines_automatic_speech_recognition.py | 32 ++++-----
 tests/test_sequence_feature_extraction_common.py   |  4 +-
 8 files changed, 133 insertions(+), 146 deletions(-)
commit 1417978cd49181fd08837e7722c34dd5c8c113e3
Author: [author removed]
Date:   Tue Sep 21 17:10:13 2021 +0300

    [SequenceFeatureExtractor] Rewrite padding logic from pure python to numpy (#13650)

    * Test np padding

    * Pass feature extraction tests

    * Update type hints

    * Fix flaky integration tests

    * Try a more stable waveform

    * Add to_numpy jax support

    * int32 attention masks

    * Refactor normalization tests

diff --git a/src/transformers/feature_extraction_sequence_utils.py b/src/transformers/feature_extraction_sequence_utils.py
index 0ac97da7..39d1a1b9 100644
--- a/src/transformers/feature_extraction_sequence_utils.py
+++ b/src/transformers/feature_extraction_sequence_utils.py
@@ -27,7 +27,7 @@ from .file_utils import (
     _is_torch,
     is_tf_available,
     is_torch_available,
-    to_py_obj,
+    to_numpy,
 )
 from .utils import logging

@@ -151,7 +151,7 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):
                 processed_features["attention_mask"] = []
             return processed_features

-        # If we have PyTorch/TF/NumPy tensors/arrays as inputs, we cast them as python objects
+        # If we have PyTorch/TF tensors or lists as inputs, we cast them as Numpy arrays
         # and rebuild them afterwards if no return_tensors is specified
         # Note that we lose the specific device the tensor may be on for PyTorch

@@ -163,28 +163,31 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):
                 index += 1
             if index < len(required_input):
                 first_element = required_input[index][0]
-        # At this state, if `first_element` is still a list/tuple, it's an empty one so there is nothing to do.
-        if not isinstance(first_element, (float, int, list, tuple)):
+
+        if return_tensors is None:
             if is_tf_available() and _is_tensorflow(first_element):
-                return_tensors = "tf" if return_tensors is None else return_tensors
+                return_tensors = "tf"
             elif is_torch_available() and _is_torch(first_element):
-                return_tensors = "pt" if return_tensors is None else return_tensors
-            elif isinstance(first_element, np.ndarray):
-                return_tensors = "np" if return_tensors is None else return_tensors
+                return_tensors = "pt"
+            elif isinstance(first_element, (int, float, list, tuple, np.ndarray)):
+                return_tensors = "np"
             else:
                 raise ValueError(
                     f"type of {first_element} unknown: {type(first_element)}. "
                     f"Should be one of a python, numpy, pytorch or tensorflow object."
                 )

-            for key, value in processed_features.items():
-                processed_features[key] = to_py_obj(value)
+        for key, value in processed_features.items():
+            if isinstance(value[0], (int, float)):
+                processed_features[key] = to_numpy(value)
+            else:
+                processed_features[key] = [to_numpy(v) for v in value]

         # Convert padding_strategy in PaddingStrategy
         padding_strategy = self._get_padding_strategies(padding=padding, max_length=max_length)

         required_input = processed_features[self.model_input_names[0]]
-        if required_input and not isinstance(required_input[0], (list, tuple)):
+        if required_input and not isinstance(required_input[0], np.ndarray):
             # truncation
             processed_features = self._truncate(
                 processed_features,
@@ -203,9 +206,8 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):
             return BatchFeature(processed_features, tensor_type=return_tensors)

         batch_size = len(required_input)
-        assert all(
-            len(v) == batch_size for v in processed_features.values()
-        ), "Some items in the output dictionary have a different batch size than others."
+        if not all(len(v) == batch_size for v in processed_features.values()):
+            raise ValueError("Some items in the output dictionary have a different batch size than others.")

         truncated_inputs = []
         for i in range(batch_size):
@@ -244,7 +246,7 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):

     def _pad(
         self,
-        processed_features: Union[Dict[str, List[float]], BatchFeature],
+        processed_features: Union[Dict[str, np.ndarray], BatchFeature],
         max_length: Optional[int] = None,
         padding_strategy: PaddingStrategy = PaddingStrategy.DO_NOT_PAD,
         pad_to_multiple_of: Optional[int] = None,
@@ -254,7 +256,7 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):
         Pad inputs (on left/right and up to predefined length or max length in the batch)

         Args:
-            processed_features: Dictionary of input values (`List[float]`) / input vectors (`List[List[float]]`) or batch of inputs values (`List[List[int]]`) / input vectors (`List[List[List[int]]]`)
+            processed_features: Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
             max_length: maximum length of the returned list and optionally padding length (see below)
             padding_strategy: PaddingStrategy to use for padding.

@@ -278,42 +280,47 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):
         if max_length is not None and pad_to_multiple_of is not None and (max_length % pad_to_multiple_of != 0):
             max_length = ((max_length // pad_to_multiple_of) + 1) * pad_to_multiple_of

-        needs_to_be_padded = padding_strategy != PaddingStrategy.DO_NOT_PAD and len(required_input) != max_length
+        needs_to_be_padded = padding_strategy != PaddingStrategy.DO_NOT_PAD and len(required_input) < max_length

         if needs_to_be_padded:
             difference = max_length - len(required_input)
-            padding_vector = self.feature_size * [self.padding_value] if self.feature_size > 1 else self.padding_value
             if self.padding_side == "right":
                 if return_attention_mask:
-                    processed_features["attention_mask"] = [1] * len(required_input) + [0] * difference
-                processed_features[self.model_input_names[0]] = required_input + [
-                    padding_vector for _ in range(difference)
-                ]
+                    attention_mask = np.zeros(max_length, dtype=np.int32)
+                    attention_mask[: len(required_input)] = 1
+                    processed_features["attention_mask"] = attention_mask
+                padding_shape = ((0, difference), (0, 0)) if self.feature_size > 1 else (0, difference)
+                processed_features[self.model_input_names[0]] = np.pad(
+                    required_input, padding_shape, "constant", constant_values=self.padding_value
+                )
             elif self.padding_side == "left":
                 if return_attention_mask:
-                    processed_features["attention_mask"] = [0] * difference + [1] * len(required_input)
-                processed_features[self.model_input_names[0]] = [
-                    padding_vector for _ in range(difference)
-                ] + required_input
+                    attention_mask = np.zeros(max_length, dtype=np.int32)
+                    attention_mask[-len(required_input) :] = 1
+                    processed_features["attention_mask"] = attention_mask
+                padding_shape = ((difference, 0), (0, 0)) if self.feature_size > 1 else (difference, 0)
+                processed_features[self.model_input_names[0]] = np.pad(
+                    required_input, padding_shape, "constant", constant_values=self.padding_value
+                )
             else:
                 raise ValueError("Invalid padding strategy:" + str(self.padding_side))
         elif return_attention_mask and "attention_mask" not in processed_features:
-            processed_features["attention_mask"] = [1] * len(required_input)
+            processed_features["attention_mask"] = np.ones(len(required_input), dtype=np.int32)

         return processed_features

     def _truncate(
         self,
-        processed_features: Union[Dict[str, List[float]], BatchFeature],
+        processed_features: Union[Dict[str, np.ndarray], BatchFeature],
         max_length: Optional[int] = None,
         pad_to_multiple_of: Optional[int] = None,
         truncation: Optional[bool] = None,
     ):
         """
-        Pad inputs (on left/right and up to predefined length or max length in the batch)
+        Truncate inputs to predefined length or max length in the batch

         Args:
-            processed_features: Dictionary of input values (`List[float]`) / input vectors (`List[List[float]]`) or batch of inputs values (`List[List[int]]`) / input vectors (`List[List[List[int]]]`)
+            processed_features: Dictionary of input values (`np.ndarray[float]`) / input vectors (`List[np.ndarray[float]]`) or batch of inputs values (`List[np.ndarray[int]]`) / input vectors (`List[np.ndarray[int]]`)
             max_length: maximum length of the returned list and optionally padding length (see below)
             pad_to_multiple_of: (optional) Integer if set will pad the sequence to a multiple of the provided value.
                 This is especially useful to enable the use of Tensor Core on NVIDIA hardware with compute capability
diff --git a/src/transformers/file_utils.py b/src/transformers/file_utils.py
index 83f8192c..cd18a268 100644
--- a/src/transformers/file_utils.py
+++ b/src/transformers/file_utils.py
@@ -1855,12 +1855,32 @@ def to_py_obj(obj):
         return obj.numpy().tolist()
     elif is_torch_available() and _is_torch(obj):
         return obj.detach().cpu().tolist()
+    elif is_flax_available() and _is_jax(obj):
+        return np.asarray(obj).tolist()
     elif isinstance(obj, np.ndarray):
         return obj.tolist()
     else:
         return obj


+def to_numpy(obj):
+    """
+    Convert a TensorFlow tensor, PyTorch tensor, Numpy array or python list to a Numpy array.
+    """
+    if isinstance(obj, (dict, UserDict)):
+        return {k: to_numpy(v) for k, v in obj.items()}
+    elif isinstance(obj, (list, tuple)):
+        return np.array(obj)
+    elif is_tf_available() and _is_tensorflow(obj):
+        return obj.numpy()
+    elif is_torch_available() and _is_torch(obj):
+        return obj.detach().cpu().numpy()
+    elif is_flax_available() and _is_jax(obj):
+        return np.asarray(obj)
+    else:
+        return obj
+
+
 class ModelOutput(OrderedDict):
     """
     Base class for all model outputs as dataclass. Has a ``__getitem__`` that allows indexing by integer or slice (like
diff --git a/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py b/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
index d3c821b4..d4d7e30e 100644
--- a/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
+++ b/src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
@@ -99,15 +99,12 @@ class Speech2TextFeatureExtractor(SequenceFeatureExtractor):
         normalize_vars: Optional[bool] = True,
         padding_value: float = 0.0,
     ) -> np.ndarray:
-        # make sure we normalie float32 arrays
-        mean = x[:input_length].mean(axis=0)
-        square_sums = (x[:input_length] ** 2).sum(axis=0)
-
+        # make sure we normalize float32 arrays
         if normalize_means:
+            mean = x[:input_length].mean(axis=0)
             x = np.subtract(x, mean)
         if normalize_vars:
-            var = square_sums / x[:input_length].shape[0] - mean ** 2
-            std = np.sqrt(np.maximum(var, 1e-10))
+            std = x[:input_length].std(axis=0)
             x = np.divide(x, std)

         if input_length < x.shape[0]:
@@ -206,10 +203,10 @@ class Speech2TextFeatureExtractor(SequenceFeatureExtractor):
             and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
         )

-        if is_batched and not isinstance(raw_speech[0], np.ndarray):
-            raw_speech = [np.asarray(speech) for speech in raw_speech]
+        if is_batched:
+            raw_speech = [np.asarray(speech, dtype=np.float32) for speech in raw_speech]
         elif not is_batched and not isinstance(raw_speech, np.ndarray):
-            raw_speech = np.asarray(raw_speech)
+            raw_speech = np.asarray(raw_speech, dtype=np.float32)
         elif isinstance(raw_speech, np.ndarray) and raw_speech.dtype is np.dtype(np.float64):
             raw_speech = raw_speech.astype(np.float32)

examples/research_projects/wav2vec2/run_pretrain.py:169:        batch = self.feature_extractor.pad(
examples/research_projects/jax-projects/wav2vec2/run_wav2vec2_pretrain_flax.py:168:        batch = self.feature_extractor.pad(
2.4.1+cu121 1.24.4 /testbed/src/transformers/__init__.py
ModuleNotFoundError: No module named 'tensorflow'

~~~

**Solver note**

~~~
The regression looks like it comes from pad() now passing numpy dtypes through instead of building Python lists, which changed torch's output to float32. That PR may also have broken pad() on single unbatched dict inputs, so I'll write tests first and compare against the pre-PR code.


~~~

#### 8. edit

~~~
{
 "path": "tests/test_sequence_feature_extraction_common.py",
 "old": "    def _check_padding(self, numpify=False):",
 "new": "    def _check_pad_dtype(self, return_tensors, expected_dtype):\n        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)\n        input_name = feat_extract.model_input_names[0]\n        py_inputs = self.feat_extract_tester.prepare_inputs_for_common()[:2]\n\n        for dtype in [None, np.float64, np.float32, np.float16]:\n            inputs = py_inputs if dtype is None else [np.asarray(x, dtype=dtype) for x in py_inputs]\n            # a single example (nothing to pad), a list of examples and a dict of lists\n            for features in [\n                [{input_name: inputs[0]}],\n                [{input_name: x} for x in inputs],\n                BatchFeature({input_name: inputs}),\n            ]:\n                processed = feat_extract.pad(features, return_attention_mask=True, return_tensors=return_tensors)\n                self.assertEqual(processed[input_name].dtype, expected_dtype)\n                self.assertFalse(\"float\" in str(processed[\"attention_mask\"].dtype))\n\n    def test_pad_dtype_np(self):\n        self._check_pad_dtype(\"np\", np.float32)\n\n    @require_torch\n    def test_pad_dtype_pt(self):\n        import torch\n\n        self._check_pad_dtype(\"pt\", torch.float32)\n\n    @require_torch\n    def test_pad_dtype_pt_inputs(self):\n        import torch\n\n        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)\n        input_name = feat_extract.model_input_names[0]\n        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common()[:2]\n\n        features = [{input_name: torch.tensor(x, dtype=torch.float64)} for x in speech_inputs]\n        processed = feat_extract.pad(features)\n        self.assertEqual(processed[input_name].dtype, torch.float32)\n\n    def test_pad_dtype_no_tensors(self):\n        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)\n        input_name = feat_extract.model_input_names[0]\n\n        for numpify in [False, True]:\n            speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(numpify=numpify)\n            for padding in [True, False]:\n                processed = feat_extract.pad(BatchFeature({input_name: speech_inputs}), padding=padding)\n                self.assertTrue(all(np.asarray(x).dtype == np.float32 for x in processed[input_name]))\n\n    def test_pad_keeps_integer_dtype(self):\n        feat_extract = self.feature_extraction_class(**self.feat_extract_dict)\n        input_name = feat_extract.model_input_names[0]\n        speech_inputs = self.feat_extract_tester.prepare_inputs_for_common()[:1]\n\n        features = [{input_name: x, \"extra\": np.arange(3, dtype=np.int64)} for x in speech_inputs]\n        processed = feat_extract.pad(features, return_tensors=\"np\")\n        self.assertEqual(processed[\"extra\"].dtype, np.int64)\n\n    def _check_padding(self, numpify=False):"
}
~~~

**Result 8**

~~~
Edited tests/test_sequence_feature_extraction_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/test_feature_extraction_wav2vec2.py",
 "old": "    @slow\n    @require_torch\n    def test_pretrained_checkpoints",
 "new": "    @require_torch\n    def test_double_precision_pad(self):\n        import torch\n\n        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())\n        rand_input = np.ones((100,), dtype=np.float64)\n\n        out = feature_extractor.pad([{\"input_values\": rand_input}], return_tensors=\"pt\")\n        self.assertEqual(out.input_values.dtype, torch.float32)\n        self.assertEqual(out.input_values.shape, (1, 100))\n\n    @require_torch\n    def test_pad_single_unbatched_input(self):\n        import torch\n\n        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())\n        speech_input = floats_list((1, 100))[0]\n\n        out = feature_extractor.pad(\n            {\"input_values\": speech_input}, padding=\"max_length\", max_length=120, return_tensors=\"pt\"\n        )\n        self.assertEqual(out.input_values.dtype, torch.float32)\n        self.assertEqual(out.input_values.shape, (120,))\n        self.assertEqual(out.attention_mask.sum().item(), 100)\n\n    @slow\n    @require_torch\n    def test_pretrained_checkpoints"
}
~~~

**Result 9**

~~~
Edited tests/test_feature_extraction_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; python -m pytest -q tests/test_feature_extraction_wav2vec2.py tests/test_feature_extraction_speech_to_text.py 2>&1 | tail -30
echo "=== pre-#13650 behaviour"
rm -rf /tmp/old && mkdir /tmp/old && git archive 1417978c~1 src | tar x -C /tmp/old
cat > /tmp/old/chk.py <<'E'
import numpy as np, transformers
from transformers import Wav2Vec2FeatureExtractor as W
print(transformers.__file__)
f=W(return_attention_mask=True)
for d in (np.float64,np.float32,np.float16):
    print(d, f.pad([{"input_values":np.ones(100,dtype=d)}],return_tensors="pt").input_values.dtype)
o=f.pad({"input_values":[.5]*100},padding="max_length",max_length=120,return_tensors="pt")
print(o.input_values.dtype,o.input_values.shape,o.attention_mask.sum())
E
PYTHONPATH=/tmp/old/src python /tmp/old/chk.py 2>&1 | tail
~~~

**Result 10**

~~~
exit code 0, 11.4s

==================================== ERRORS ====================================
__________ ERROR collecting tests/test_feature_extraction_wav2vec2.py __________
/usr/local/lib/python3.8/unittest/case.py:545: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'Wav2Vec2FeatureExtractionTester' object has no attribute '_testMethodName'
_______ ERROR collecting tests/test_feature_extraction_speech_to_text.py _______
/usr/local/lib/python3.8/unittest/case.py:545: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'Speech2TextFeatureExtractionTester' object has no attribute '_testMethodName'
=========================== short test summary info ============================
ERROR tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTester
!!!!!!!!!!!!!!!!!!! Interrupted: 2 errors during collection !!!!!!!!!!!!!!!!!!!!
2 errors in 1.48s
=== pre-#13650 behaviour
/tmp/old/src/transformers/__init__.py
<class 'numpy.float64'> torch.float32
<class 'numpy.float32'> torch.float32
<class 'numpy.float16'> torch.float32
torch.float32 torch.Size([120]) tensor(100)

~~~

**Solver note**

~~~
The pre-#13650 code returns float32 for float64, float32 and float16 inputs and handles a single unbatched input, which matches my test expectations. The collection error comes from the helper Tester class under this pytest version, so I'm selecting the test classes directly.


~~~

#### 11. bash

~~~
cd /testbed; python -m pytest -q tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest 2>&1 | grep -E "^(E  |FAILED|[0-9]+ )"
~~~

**Result 11**

~~~
exit code 0, 9.2s
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E       AssertionError: torch.float64 != torch.float32
E               AssertionError: False is not true
E   AssertionError: dtype('float64') != <class 'numpy.float32'>
E   AssertionError: torch.float64 != torch.float32
E       AssertionError: torch.float64 != torch.float32
E       ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (3,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E               AssertionError: False is not true
E   AssertionError: dtype('float64') != <class 'numpy.float32'>
E   AssertionError: torch.float64 != torch.float32
E       AssertionError: torch.float64 != torch.float32
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
E                   ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape after 1 dimensions. The detected shape was (7,) + inhomogeneous part.
E               ValueError: Unable to create tensor, you should probably activate padding with 'padding=True' to have batched tensors with the same length.
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_double_precision_pad
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_dtype_no_tensors
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_dtype_np
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_dtype_pt
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_dtype_pt_inputs
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_single_unbatched_input
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_pad_dtype_no_tensors
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_pad_dtype_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_pad_dtype_pt
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_pad_dtype_pt_inputs
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_list
24 failed, 26 passed, 5 skipped, 1 warning in 3.72s

~~~

**Solver note**

~~~
My new dtype and unbatched tests fail as expected, and the other failures come from numpy 1.24 rejecting ragged arrays, so they predate this change. I'm normalising the dtype once, where pad() converts its inputs to numpy.


~~~

#### 12. edit

~~~
{
 "path": "src/transformers/feature_extraction_sequence_utils.py",
 "old": "        for key, value in processed_features.items():\n            if isinstance(value[0], (int, float)):\n                processed_features[key] = to_numpy(value)\n            else:\n                processed_features[key] = [to_numpy(v) for v in value]\n",
 "new": "        for key, value in processed_features.items():\n            if isinstance(value[0], (int, float)):\n                processed_features[key] = self._to_numpy_single_precision(value)\n            else:\n                processed_features[key] = [self._to_numpy_single_precision(v) for v in value]\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/feature_extraction_sequence_utils.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/feature_extraction_sequence_utils.py",
 "old": "        if required_input and not isinstance(required_input[0], np.ndarray):",
 "new": "        if not isinstance(required_input[0], np.ndarray):"
}
~~~

**Result 13**

~~~
Edited src/transformers/feature_extraction_sequence_utils.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/feature_extraction_sequence_utils.py",
 "old": "        return BatchFeature(batch_outputs, tensor_type=return_tensors)\n\n    def _pad(",
 "new": "        return BatchFeature(batch_outputs, tensor_type=return_tensors)\n\n    @staticmethod\n    def _to_numpy_single_precision(obj):\n        \"\"\"\n        Convert :obj:`obj` to a Numpy array. Floating point values are always returned in single precision, which is\n        what the models expect, whereas other data types (e.g. integers) are left unchanged.\n        \"\"\"\n        array = to_numpy(obj)\n        if isinstance(array, (np.ndarray, np.generic)) and np.issubdtype(array.dtype, np.floating):\n            array = array.astype(np.float32, copy=False) if isinstance(array, np.ndarray) else np.float32(array)\n        return array\n\n    def _pad("
}
~~~

**Result 14**

~~~
Edited src/transformers/feature_extraction_sequence_utils.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/feature_extraction_sequence_utils.py",
 "old": "            the case of PyTorch tensors, you will lose the specific device of your tensors however.\n\n        Args:\n            processed_features (:class:",
 "new": "            the case of PyTorch tensors, you will lose the specific device of your tensors however. Floating point\n            values are always returned in single precision (``float32``).\n\n        Args:\n            processed_features (:class:"
}
~~~

**Result 15**

~~~
Edited src/transformers/feature_extraction_sequence_utils.py (1 replacement(s)).
~~~

**Assistant**

~~~
numpy scalars support `astype` too, so that branch can be simpler.
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/feature_extraction_sequence_utils.py",
 "old": "            array = array.astype(np.float32, copy=False) if isinstance(array, np.ndarray) else np.float32(array)",
 "new": "            array = array.astype(np.float32, copy=False)"
}
~~~

**Result 16**

~~~
Edited src/transformers/feature_extraction_sequence_utils.py (1 replacement(s)).
~~~

#### 17. bash

~~~
cd /testbed; T="tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest"
python -m pytest -q $T 2>&1 | grep -E "^(FAILED|[0-9]+ )"
echo "== baseline source, same tests"
rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && (cd /tmp/base && PYTHONPATH=/tmp/base/src python -m pytest -q $T 2>&1 | grep -E "^(FAILED|[0-9]+ )")
echo "== ragged allowed via numpy shim: existing+new tests"
cat > /tmp/base/shim_ragged.py <<'E'
import numpy as np
_a=np.asarray
def asarray(x,*a,**k):
    try: return _a(x,*a,**k)
    except ValueError:
        if a or k: raise
        o=np.empty(len(x),dtype=object)
        for i,v in enumerate(x): o[i]=v
        return o
np.asarray=asarray
E
PYTHONPATH=/tmp/base python -c "
import shim_ragged,sys,pytest,transformers;print(transformers.__file__)
sys.exit(pytest.main(['-q']+'$T'.split()))" 2>&1 | grep -E "^(/|FAILED|E  |[0-9]+ )"
python - <<'E'
import numpy as np
from transformers import Wav2Vec2FeatureExtractor as W
f=W()
print(f.pad({"input_values":[np.float32(.5)]*10},return_tensors="pt").input_values.dtype, f.pad({"input_values":[np.float64(.5)]*10},return_tensors="pt").input_values.dtype)
print(f.pad({"input_values":[]}))
E
python -m black --check -l 119 src/transformers/feature_extraction_sequence_utils.py; python -m flake8 src/transformers/feature_extraction_sequence_utils.py; git status --short; git diff src
~~~

#### 18. bash

~~~
cd /testbed; python -m pytest -q tests/test_processor_wav2vec2.py tests/test_processor_speech_to_text.py tests/test_pipelines_automatic_speech_recognition.py 2>&1 | tail -15
~~~

**Result 17**

~~~
exit code 0, 45.2s
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_pad_dtype_no_tensors
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_pad_dtype_no_tensors
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_list
16 failed, 34 passed, 5 skipped, 1 warning in 7.49s
== baseline source, same tests
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_list
14 failed, 24 passed, 5 skipped, 1 warning in 3.91s
== ragged allowed via numpy shim: existing+new tests
/testbed/src/transformers/__init__.py
50 passed, 5 skipped, 1 warning in 5.65s
torch.float32 torch.float32
{'input_values': []}
Traceback (most recent call last):
  File "/usr/local/lib/python3.8/runpy.py", line 194, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "/usr/local/lib/python3.8/runpy.py", line 87, in _run_code
    exec(code, run_globals)
  File "/usr/local/lib/python3.8/site-packages/black/__main__.py", line 3, in <module>
    patched_main()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.8/site-packages/click/__init__.py)
/usr/local/bin/python: No module named flake8
 M src/transformers/feature_extraction_sequence_utils.py
 M tests/test_feature_extraction_wav2vec2.py
 M tests/test_sequence_feature_extraction_common.py
diff --git a/src/transformers/feature_extraction_sequence_utils.py b/src/transformers/feature_extraction_sequence_utils.py
index 39d1a1b9..aad290d7 100644
--- a/src/transformers/feature_extraction_sequence_utils.py
+++ b/src/transformers/feature_extraction_sequence_utils.py
@@ -85,7 +85,8 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):

             If the ``processed_features`` passed are dictionary of numpy arrays, PyTorch tensors or TensorFlow tensors,
             the result will use the same type unless you provide a different tensor type with ``return_tensors``. In
-            the case of PyTorch tensors, you will lose the specific device of your tensors however.
+            the case of PyTorch tensors, you will lose the specific device of your tensors however. Floating point
+            values are always returned in single precision (``float32``).

         Args:
             processed_features (:class:`~transformers.BatchFeature`, list of :class:`~transformers.BatchFeature`, :obj:`Dict[str, List[float]]`, :obj:`Dict[str, List[List[float]]` or :obj:`List[Dict[str, List[float]]]`):
@@ -179,15 +180,15 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):

         for key, value in processed_features.items():
             if isinstance(value[0], (int, float)):
-                processed_features[key] = to_numpy(value)
+                processed_features[key] = self._to_numpy_single_precision(value)
             else:
-                processed_features[key] = [to_numpy(v) for v in value]
+                processed_features[key] = [self._to_numpy_single_precision(v) for v in value]

         # Convert padding_strategy in PaddingStrategy
         padding_strategy = self._get_padding_strategies(padding=padding, max_length=max_length)

         required_input = processed_features[self.model_input_names[0]]
-        if required_input and not isinstance(required_input[0], np.ndarray):
+        if not isinstance(required_input[0], np.ndarray):
             # truncation
             processed_features = self._truncate(
                 processed_features,
@@ -244,6 +245,17 @@ class SequenceFeatureExtractor(FeatureExtractionMixin):

         return BatchFeature(batch_outputs, tensor_type=return_tensors)

+    @staticmethod
+    def _to_numpy_single_precision(obj):
+        """
+        Convert :obj:`obj` to a Numpy array. Floating point values are always returned in single precision, which is
+        what the models expect, whereas other data types (e.g. integers) are left unchanged.
+        """
+        array = to_numpy(obj)
+        if isinstance(array, (np.ndarray, np.generic)) and np.issubdtype(array.dtype, np.floating):
+            array = array.astype(np.float32, copy=False)
+        return array
+
     def _pad(
         self,
         processed_features: Union[Dict[str, np.ndarray], BatchFeature],

~~~

**Result 18**

~~~
exit code 0, 7.7s
E   ModuleNotFoundError: No module named 'sentencepiece'
=============================== warnings summary ===============================
src/transformers/models/auto/dynamic.py:76
  /testbed/src/transformers/models/auto/dynamic.py:76: DeprecationWarning: invalid escape sequence \s
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/models/auto/dynamic.py:78
  /testbed/src/transformers/models/auto/dynamic.py:78: DeprecationWarning: invalid escape sequence \s
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/test_processor_speech_to_text.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
2 warnings, 1 error in 1.20s

~~~

**Solver note**

~~~
With numpy 1.24's ragged-array limitation bypassed, all 50 tests pass, and the 14 failures that also occur on untouched code are from that limitation. My own test_pad_dtype_no_tensors hits it too, so I'm switching its inputs to equal length.


~~~

#### 19. edit

~~~
{
 "path": "tests/test_sequence_feature_extraction_common.py",
 "old": "            speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(numpify=numpify)\n            for padding in [True, False]:",
 "new": "            speech_inputs = self.feat_extract_tester.prepare_inputs_for_common(equal_length=True, numpify=numpify)\n            for padding in [True, False]:"
}
~~~

**Result 19**

~~~
Edited tests/test_sequence_feature_extraction_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
cd /testbed; python -m pytest -q tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest 2>&1 | grep -E "^(FAILED|[0-9]+ )"
echo == processors; python -m pytest -q tests/test_processor_wav2vec2.py tests/test_pipelines_automatic_speech_recognition.py 2>&1 | tail -6
echo == base; cd /tmp/base && PYTHONPATH=/tmp/base/src python -m pytest -q tests/test_processor_wav2vec2.py tests/test_pipelines_automatic_speech_recognition.py 2>&1 | tail -6
rm -rf /tmp/base /tmp/old; cd /testbed; git status --short
~~~

**Result 20**

~~~
exit code 0, 26.0s
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_truncation_from_list
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization
FAILED tests/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTest::test_zero_mean_unit_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_call
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_cepstral_mean_and_variance_normalization_np
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_padding_from_list
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_array
FAILED tests/test_feature_extraction_speech_to_text.py::Speech2TextFeatureExtractionTest::test_truncation_from_list
14 failed, 36 passed, 5 skipped, 1 warning in 6.07s
== processors
.....sssssss                                                             [100%]
5 passed, 7 skipped in 0.80s
== base
src/transformers/models/auto/dynamic.py:78
  /tmp/base/src/transformers/models/auto/dynamic.py:78: DeprecationWarning: invalid escape sequence \s
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
5 passed, 7 skipped, 2 warnings in 0.98s
 M src/transformers/feature_extraction_sequence_utils.py
 M tests/test_feature_extraction_wav2vec2.py
 M tests/test_sequence_feature_extraction_common.py

~~~

**Assistant**

~~~
`feature_extractor.pad(...)` returns `float32` again, so the padding call in the issue now gives `torch.float32`. The fix is in the shared `SequenceFeatureExtractor.pad` in `src/transformers/feature_extraction_sequence_utils.py`, so it covers both Wav2Vec2 and Speech2Text.

**Cause:** before #13650, `pad()` converted inputs to Python lists, and torch turned those into `float32`. The numpy rewrite kept whatever type came in, so `float64` passed straight through.

**What changed**
- **Float type:** `pad()` now converts every floating-point input to `float32`, whether it arrives as lists, numpy arrays or tensors. Integers such as attention masks keep their type. I ran the code from before #13650, and it also returned `float32` for `float16` input, so I restored that too.
- **Single unbatched input:** `pad({"input_values": [0.1, 0.2, ...]})` is documented, but #13650 made it crash with "truth value of an array is ambiguous". It works again.
- **Docs:** the `pad()` docstring now mentions the `float32` output.

`return_tensors="np"` now also gives `float32`; before #13650 `float64` input stayed `float64` there.

**Tests:** I added tests for the issue's example, the different input forms and types, integer types staying as they are, and the unbatched case. They all pass.

14 existing tests in the two feature-extraction test files still fail, and the same 14 fail without my change. The installed numpy 1.24 refuses to build arrays from sequences of different lengths; with a temporary workaround for that, all of them passed.

I couldn't check three things here:
- TensorFlow isn't installed, so TensorFlow inputs and outputs are untested.
- `sentencepiece` is missing, so the Speech2Text processor tests couldn't run.
- The style checks couldn't run: `black` is broken and `flake8` is missing.
~~~

Session completed.
