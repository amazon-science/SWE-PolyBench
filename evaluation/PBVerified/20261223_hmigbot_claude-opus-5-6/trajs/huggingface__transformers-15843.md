# huggingface__transformers-15843

Local evaluation result: unresolved.

Submitted patch SHA-256: `b266eed5227fa4366f4e85bc9d9c4230b6a612ffa3d0669e15ed1780ff940aee`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash (JSON string)

~~~
"cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/pipelines/automatic_speech_recognition.py; grep -rn \"apply_stride\\|rescale_stride\" --include=*.py . "
~~~

#### 2. bash

~~~
cd /testbed; cat tests/pipelines/test_pipelines_automatic_speech_recognition.py; git log --oneline -8 -- src/transformers/pipelines/automatic_speech_recognition.py
~~~

**Result 1**

~~~
exit code 0, 1.4s
84eaa6acf Add TFConvNextModel (#15750)
0b5bf6abe Framework split model report (#15825)
0118c4f6a Re-enable doctests for the quicktour (#15828)
# Copyright 2021 The HuggingFace Team. All rights reserved.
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
from collections import defaultdict
from typing import TYPE_CHECKING, Dict, Optional, Union

import numpy as np

from ..file_utils import is_torch_available
from ..utils import logging
from .audio_utils import ffmpeg_read
from .base import ChunkPipeline


if TYPE_CHECKING:
    from ...feature_extraction_sequence_utils import SequenceFeatureExtractor

logger = logging.get_logger(__name__)

if is_torch_available():
    from ..models.auto.modeling_auto import MODEL_FOR_CTC_MAPPING, MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING


def rescale_stride(tokens_or_logits, stride):
    """
    Rescales the stride values from audio space to tokens/logits space.

    (160_000, 16_000, 16_000) -> (2000, 200, 200) for instance.
    """
    # Shape is [B, SEQ] for tokens
    # [B, SEQ, V] for logits

    max_token_n = tokens_or_logits.shape[1]
    max_input_n = max(input_n for input_n, _, _ in stride)
    ratio = max_token_n / max_input_n
    new_strides = []
    for input_n, left, right in stride:
        token_n = int(round(input_n * ratio))
        left = int(round(left / input_n * token_n))
        right = int(round(right / input_n * token_n))
        new_stride = (token_n, left, right)
        new_strides.append(new_stride)

    return new_strides


def apply_stride(tokens, stride):
    new_stride = rescale_stride(tokens, stride)
    for i, (input_n, left, right) in enumerate(new_stride):
        left_token = left
        right_token = input_n - right
        # This is CTC to preseve decoding, we need to duplicate
        # next letter, and last letter

        first_letter = tokens[i, left_token]
        tokens[i, :left_token] = first_letter

        last_letter = tokens[i, right_token - 1]
        tokens[i, right_token:] = last_letter


def chunk_iter(inputs, feature_extractor, chunk_len, stride_left, stride_right):
    inputs_len = inputs.shape[0]
    step = chunk_len - stride_left - stride_right
    for i in range(0, inputs_len, step):
        # add start and end paddings to the chunk
        chunk = inputs[i : i + chunk_len]
        processed = feature_extractor(chunk, sampling_rate=feature_extractor.sampling_rate, return_tensors="pt")
        _stride_left = 0 if i == 0 else stride_left
        is_last = i + step >= inputs_len
        _stride_right = 0 if is_last else stride_right

        if chunk.shape[0] > _stride_left:
            yield {"is_last": is_last, "stride": (chunk.shape[0], _stride_left, _stride_right), **processed}


class AutomaticSpeechRecognitionPipeline(ChunkPipeline):
    """
    Pipeline that aims at extracting spoken text contained within some audio.

    The input can be either a raw waveform or a audio file. In case of the audio file, ffmpeg should be installed for
    to support multiple audio formats
    """

    def __init__(self, feature_extractor: Union["SequenceFeatureExtractor", str], *args, **kwargs):
        """
        Arguments:
            model ([`PreTrainedModel`] or [`TFPreTrainedModel`]):
                The model that will be used by the pipeline to make predictions. This needs to be a model inheriting
                from [`PreTrainedModel`] for PyTorch and [`TFPreTrainedModel`] for TensorFlow.
            tokenizer ([`PreTrainedTokenizer`]):
                The tokenizer that will be used by the pipeline to encode data for the model. This object inherits from
                [`PreTrainedTokenizer`].
            feature_extractor ([`SequenceFeatureExtractor`]):
                The feature extractor that will be used by the pipeline to encode waveform for the model.
            chunk_length_s (`float`, *optional*, defaults to 0):
                The input length for in each chunk. If `0` then chunking is disabled (default). Only available for CTC
                models.
            stride_length_s (`float`, *optional*, defaults to `chunk_length_s / 6`):
                The length of stride on the left and right of each chunk. Used only with `chunk_length_s > 0`. This
                enables the model to *see* more context and infer letters better than without this context but the
                pipeline discards the stride bits at the end to make the final reconstitution as perfect as possible.
            framework (`str`, *optional*):
                The framework to use, either `"pt"` for PyTorch or `"tf"` for TensorFlow. The specified framework must
                be installed.

                If no framework is specified, will default to the one currently installed. If no framework is specified
                and both frameworks are installed, will default to the framework of the `model`, or to PyTorch if no
                model is provided.
            device (`int`, *optional*, defaults to -1):
                Device ordinal for CPU/GPU supports. Setting this to -1 will leverage CPU, a positive will run the
                model on the associated CUDA device id.
        """

        super().__init__(*args, **kwargs)
        self.feature_extractor = feature_extractor

        if self.model.__class__ in MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.values():
            self.type = "seq2seq"
        elif (
            feature_extractor._processor_class
            and feature_extractor._processor_class.endswith("WithLM")

...[5698 characters omitted]...
ts.shape[0], int(round(stride[0] * ratio)), int(round(stride[1] * ratio)))
        if not isinstance(inputs, np.ndarray):
            raise ValueError(f"We expect a numpy ndarray as input, got `{type(inputs)}`")
        if len(inputs.shape) != 1:
            raise ValueError("We expect a single channel audio input for AutomaticSpeechRecognitionPipeline")

        if chunk_length_s:
            if stride_length_s is None:
                stride_length_s = chunk_length_s / 6

            chunk_len = int(round(chunk_length_s * self.feature_extractor.sampling_rate))

            if isinstance(stride_length_s, (int, float)):
                stride_length_s = [stride_length_s, stride_length_s]

            stride_left = int(round(stride_length_s[0] * self.feature_extractor.sampling_rate))
            stride_right = int(round(stride_length_s[1] * self.feature_extractor.sampling_rate))

            if self.type not in {"ctc", "ctc_with_lm"}:
                raise ValueError(
                    "`chunk_length_s` is only valid for CTC models, use other chunking options for other models"
                )
            if chunk_len < stride_left + stride_right:
                raise ValueError("Chunk length must be superior to stride length")

            # make sure that
            for item in chunk_iter(inputs, self.feature_extractor, chunk_len, stride_left, stride_right):
                yield item
        else:
            processed = self.feature_extractor(
                inputs, sampling_rate=self.feature_extractor.sampling_rate, return_tensors="pt"
            )
            if stride is not None:
                if self.model.__class__ in MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.values():
                    raise ValueError("Stride is only usable with CTC models, try removing it")

                processed["stride"] = stride
            yield {"is_last": True, **processed, **extra}

    def _forward(self, model_inputs):
        is_last = model_inputs.pop("is_last")
        if self.type == "seq2seq":
            encoder = self.model.get_encoder()
            # we need to pass `processed.get("attention_mask")` here since audio encoder
            # attention mask  length is different from expected text decoder `encoder_attention_mask` length
            # `generate` magic to create the mask automatically won't work, we basically need to help
            # it here.
            # Consume values so we can let extra information flow freely through
            # the pipeline (important for `partial` in microphone)
            if "input_features" in model_inputs:
                inputs = model_inputs.pop("input_features")
            elif "input_values" in model_inputs:
                inputs = model_inputs.pop("input_values")
            else:
                raise ValueError(
                    "Seq2Seq speech recognition model requires either a "
                    f"`input_features` or `input_values` key, but only has {model_inputs.keys()}"
                )

            attention_mask = model_inputs.pop("attention_mask", None)
            tokens = self.model.generate(
                encoder_outputs=encoder(inputs, attention_mask=attention_mask),
                attention_mask=attention_mask,
            )
            out = {"tokens": tokens}
        elif self.type == "ctc_with_lm":
            stride = model_inputs.pop("stride", None)
            input_values = model_inputs.pop("input_values")
            attention_mask = model_inputs.pop("attention_mask", None)
            outputs = self.model(input_values=input_values, attention_mask=attention_mask)
            logits = outputs.logits
            out = {"logits": logits}
            if stride is not None:
                # Send stride to `postprocess`.
                # it needs to be handled there where
                # the pieces are to be concatenated.
                if isinstance(stride, tuple):
                    out["stride"] = rescale_stride(logits, [stride])[0]
                else:
                    out["stride"] = rescale_stride(logits, stride)
        elif self.type == "ctc":
            stride = model_inputs.pop("stride", None)
            # Consume values so we can let extra information flow freely through
            # the pipeline (important for `partial` in microphone)
            input_values = model_inputs.pop("input_values")
            attention_mask = model_inputs.pop("attention_mask", None)
            outputs = self.model(input_values=input_values, attention_mask=attention_mask)
            tokens = outputs.logits.argmax(dim=-1)
            if stride is not None:
                if isinstance(stride, tuple):
                    stride = [stride]

                apply_stride(tokens, stride)
            out = {"tokens": tokens}
        else:
            logger.warning("This is an unknown class, treating it as CTC.")
            outputs = self.model(**model_inputs)
            tokens = outputs.logits.argmax(dim=-1)
            out = {"tokens": tokens}
        # Leftover
        extra = model_inputs
        return {"is_last": is_last, **out, **extra}

    def postprocess(self, model_outputs, decoder_kwargs: Optional[Dict] = None, return_timestamps=None):
        # Optional return types
        optional = {}

        if return_timestamps and self.type != "ctc":
            raise ValueError("We cannot return_timestamps yet on non-ctc models !")

        if self.type == "ctc_with_lm":
            final_logits = []
            for outputs in model_outputs:
                logits = outputs["logits"].numpy()
                stride = outputs.pop("stride", None)
                if stride is not None:
                    total_n, left, right = stride
                    # Total_n might be < logits.shape[1]
                    # because of padding, that's why
                    # we need to reconstruct this information
                    # This won't work with left padding (which doesn't exist right now)
                    right_n = total_n - right
                    logits = logits[:, left:right_n]
                final_logits.append(logits)
            if decoder_kwargs is None:
                decoder_kwargs = {}
            logits = np.concatenate(final_logits, axis=1)
            logits = logits.squeeze(0)
            text = self.decoder.decode_beams(logits, **decoder_kwargs)[0][0]
        else:
            skip_special_tokens = self.type != "ctc"
            tokens = np.concatenate([outputs["tokens"].numpy() for outputs in model_outputs], axis=-1)
            tokens = tokens.squeeze(0)
            text = self.tokenizer.decode(tokens, skip_special_tokens=skip_special_tokens)

            if return_timestamps:
                if return_timestamps == "char":
                    decoded = self.tokenizer.decode(
                        tokens, skip_special_tokens=skip_special_tokens, output_char_offsets=True
                    )
                elif return_timestamps == "word":
                    decoded = self.tokenizer.decode(
                        tokens, skip_special_tokens=skip_special_tokens, output_word_offsets=True
                    )
                chunks = []
                for item in decoded[f"{return_timestamps}_offsets"]:
                    start = (
                        item["start_offset"]
                        * self.model.config.inputs_to_logits_ratio
                        / self.feature_extractor.sampling_rate
                    )
                    stop = (
                        item["end_offset"]
                        * self.model.config.inputs_to_logits_ratio
                        / self.feature_extractor.sampling_rate
                    )
                    chunks.append({"text": item[return_timestamps], "timestamp": (start, stop)})
                optional["chunks"] = chunks

        extra = defaultdict(list)
        for output in model_outputs:
            output.pop("tokens", None)
            output.pop("logits", None)
            for k, v in output.items():
                if k == "is_last":
                    continue
                extra[k].append(v)
        return {"text": text, **optional, **extra}
./src/transformers/pipelines/automatic_speech_recognition.py:34:def rescale_stride(tokens_or_logits, stride):
./src/transformers/pipelines/automatic_speech_recognition.py:57:def apply_stride(tokens, stride):
./src/transformers/pipelines/automatic_speech_recognition.py:58:    new_stride = rescale_stride(tokens, stride)
./src/transformers/pipelines/automatic_speech_recognition.py:315:                    out["stride"] = rescale_stride(logits, [stride])[0]
./src/transformers/pipelines/automatic_speech_recognition.py:317:                    out["stride"] = rescale_stride(logits, stride)
./src/transformers/pipelines/automatic_speech_recognition.py:330:                apply_stride(tokens, stride)
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:32:from transformers.pipelines.automatic_speech_recognition import apply_stride, chunk_iter
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:681:    def test_apply_stride(self):
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:685:        apply_stride(tokens, [(100, 0, 0), (100, 0, 0)])
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:690:    def test_apply_stride_real_stride(self):
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:693:        apply_stride(tokens, [(100, 20, 0), (100, 0, 20)])
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:698:        apply_stride(tokens, [(100, 15, 0), (100, 0, 15)])
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:703:        apply_stride(tokens, [(100, 5, 0), (100, 0, 5)])
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:706:    def test_apply_stride_with_padding(self):
./tests/pipelines/test_pipelines_automatic_speech_recognition.py:709:        apply_stride(tokens, [(100, 20, 0), (60, 0, 20)])

~~~

**Result 2**

~~~
exit code 0, 0.5s
# Copyright 2021 The HuggingFace Team. All rights reserved.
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

import unittest

import numpy as np
import pytest
from datasets import load_dataset

from huggingface_hub import snapshot_download
from transformers import (
    MODEL_FOR_CTC_MAPPING,
    MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING,
    AutoFeatureExtractor,
    AutoTokenizer,
    Speech2TextForConditionalGeneration,
    Wav2Vec2ForCTC,
)
from transformers.pipelines import AutomaticSpeechRecognitionPipeline, pipeline
from transformers.pipelines.audio_utils import chunk_bytes_iter
from transformers.pipelines.automatic_speech_recognition import apply_stride, chunk_iter
from transformers.testing_utils import (
    is_pipeline_test,
    is_torch_available,
    nested_simplify,
    require_pyctcdecode,
    require_tf,
    require_torch,
    require_torchaudio,
    slow,
)

from .test_pipelines_common import ANY, PipelineTestCaseMeta


if is_torch_available():
    import torch


# We can't use this mixin because it assumes TF support.
# from .test_pipelines_common import CustomInputPipelineCommonMixin


@is_pipeline_test
class AutomaticSpeechRecognitionPipelineTests(unittest.TestCase, metaclass=PipelineTestCaseMeta):
    model_mapping = {
        k: v
        for k, v in (list(MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.items()) if MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING else [])
        + (MODEL_FOR_CTC_MAPPING.items() if MODEL_FOR_CTC_MAPPING else [])
    }

    def get_test_pipeline(self, model, tokenizer, feature_extractor):
        if tokenizer is None:
            # Side effect of no Fast Tokenizer class for these model, so skipping
            # But the slow tokenizer test should still run as they're quite small
            self.skipTest("No tokenizer available")
            return
            # return None, None

        speech_recognizer = AutomaticSpeechRecognitionPipeline(
            model=model, tokenizer=tokenizer, feature_extractor=feature_extractor
        )

        # test with a raw waveform
        audio = np.zeros((34000,))
        audio2 = np.zeros((14000,))
        return speech_recognizer, [audio, audio2]

    def run_pipeline_test(self, speech_recognizer, examples):
        audio = np.zeros((34000,))
        outputs = speech_recognizer(audio)
        self.assertEqual(outputs, {"text": ANY(str)})

        # Striding
        audio = {"raw": audio, "stride": (0, 4000), "sampling_rate": speech_recognizer.feature_extractor.sampling_rate}
        if speech_recognizer.type == "ctc":
            outputs = speech_recognizer(audio)
            self.assertEqual(outputs, {"text": ANY(str)})

        else:
            # Non CTC models cannot use striding.
            with self.assertRaises(ValueError):
                outputs = speech_recognizer(audio)

        # Timestamps
        audio = np.zeros((34000,))
        if speech_recognizer.type == "ctc":
            outputs = speech_recognizer(audio, return_timestamps="char")
            self.assertIsInstance(outputs["chunks"], list)
            n = len(outputs["chunks"])
            self.assertEqual(
                outputs,
                {
                    "text": ANY(str),
                    "chunks": [{"text": ANY(str), "timestamp": (ANY(float), ANY(float))} for i in range(n)],
                },
            )

            outputs = speech_recognizer(audio, return_timestamps="word")
            self.assertIsInstance(outputs["chunks"], list)
            n = len(outputs["chunks"])
            self.assertEqual(
                outputs,
                {
                    "text": ANY(str),
                    "chunks": [{"text": ANY(str), "timestamp": (ANY(float), ANY(float))} for i in range(n)],
                },
            )
        else:
            # Non CTC models cannot use return_timestamps
            with self.assertRaises(ValueError):
                outputs = speech_recognizer(audio, return_timestamps="char")

    @require_torch
    @slow
    def test_pt_defaults(self):
        pipeline("automatic-speech-recognition", framework="pt")

    @require_torch
    def test_small_model_pt(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="facebook/s2t-small-mustc-en-fr-st",
            tokenizer="facebook/s2t-small-mustc-en-fr-st",
            framework="pt",
        )
        waveform = np.tile(np.arange(1000, dtype=np.float32), 34)
        output = speech_recognizer(waveform)
        self.assertEqual(output, {"text": "(Applaudissements)"})

    @require_torch
    def test_small_model_pt_seq2seq(self):
        model_id = "hf-internal-testing/tiny-random-speech-encoder-decoder"
        tokenizer = AutoTokenizer.from_pretrained(model_id)
        feature_extractor = AutoFeatureExtractor.from_pretrained(model_id)

        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model=model_id,
            tokenizer=tokenizer,
            feature_extractor=feature_extractor,
            framework="pt",
        )

        waveform = np.tile(np.arange(1000, dtype=np.float32), 34)
        output = speech_recognizer(waveform)
        self.assertEqual(output, {"text": "あл ش 湯 清 ه ܬ া लᆨしث ल eか u w 全 u"})

    @slow
    @require_torch
    @require_pyctcdecode
    def test_large_model_pt_with_lm(self):
        dataset = load_dataset("Narsil/asr_dummy")
        filename = dataset["test"][3]["file"]

        speech_recognizer = pipeline(
            task="automatic-sp
...[18001 characters omitted]...
] for o in outs], [True])

        # two chunks no stride
        outs = list(chunk_iter(inputs, feature_extractor, 50, 0, 0))
        self.assertEqual(len(outs), 2)
        self.assertEqual([o["stride"] for o in outs], [(50, 0, 0), (50, 0, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 50), (1, 50)])
        self.assertEqual([o["is_last"] for o in outs], [False, True])

        # two chunks incomplete last
        outs = list(chunk_iter(inputs, feature_extractor, 80, 0, 0))
        self.assertEqual(len(outs), 2)
        self.assertEqual([o["stride"] for o in outs], [(80, 0, 0), (20, 0, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 80), (1, 20)])
        self.assertEqual([o["is_last"] for o in outs], [False, True])

    @require_torch
    def test_chunk_iterator_stride(self):
        feature_extractor = AutoFeatureExtractor.from_pretrained("facebook/wav2vec2-base-960h")
        inputs = torch.arange(100).long()
        input_values = feature_extractor(inputs, sampling_rate=feature_extractor.sampling_rate, return_tensors="pt")[
            "input_values"
        ]

        outs = list(chunk_iter(inputs, feature_extractor, 100, 20, 10))
        self.assertEqual(len(outs), 2)
        self.assertEqual([o["stride"] for o in outs], [(100, 0, 10), (30, 20, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 100), (1, 30)])
        self.assertEqual([o["is_last"] for o in outs], [False, True])

        outs = list(chunk_iter(inputs, feature_extractor, 80, 20, 10))
        self.assertEqual(len(outs), 2)
        self.assertEqual([o["stride"] for o in outs], [(80, 0, 10), (50, 20, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 80), (1, 50)])
        self.assertEqual([o["is_last"] for o in outs], [False, True])

        outs = list(chunk_iter(inputs, feature_extractor, 90, 20, 0))
        self.assertEqual(len(outs), 2)
        self.assertEqual([o["stride"] for o in outs], [(90, 0, 0), (30, 20, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 90), (1, 30)])

        inputs = torch.LongTensor([i % 2 for i in range(100)])
        input_values = feature_extractor(inputs, sampling_rate=feature_extractor.sampling_rate, return_tensors="pt")[
            "input_values"
        ]
        outs = list(chunk_iter(inputs, feature_extractor, 30, 5, 5))
        self.assertEqual(len(outs), 5)
        self.assertEqual([o["stride"] for o in outs], [(30, 0, 5), (30, 5, 5), (30, 5, 5), (30, 5, 5), (20, 5, 0)])
        self.assertEqual([o["input_values"].shape for o in outs], [(1, 30), (1, 30), (1, 30), (1, 30), (1, 20)])
        self.assertEqual([o["is_last"] for o in outs], [False, False, False, False, True])
        # (0, 25)
        self.assertEqual(nested_simplify(input_values[:, :30]), nested_simplify(outs[0]["input_values"]))
        # (25, 45)
        self.assertEqual(nested_simplify(input_values[:, 20:50]), nested_simplify(outs[1]["input_values"]))
        # (45, 65)
        self.assertEqual(nested_simplify(input_values[:, 40:70]), nested_simplify(outs[2]["input_values"]))
        # (65, 85)
        self.assertEqual(nested_simplify(input_values[:, 60:90]), nested_simplify(outs[3]["input_values"]))
        # (85, 100)
        self.assertEqual(nested_simplify(input_values[:, 80:100]), nested_simplify(outs[4]["input_values"]))

    @require_torch
    def test_stride(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="hf-internal-testing/tiny-random-wav2vec2",
        )
        waveform = np.tile(np.arange(1000, dtype=np.float32), 10)
        output = speech_recognizer({"raw": waveform, "stride": (0, 0), "sampling_rate": 16_000})
        self.assertEqual(output, {"text": "OB XB  B EB BB  B EB B OB X"})

        # 0 effective ids Just take the middle one
        output = speech_recognizer({"raw": waveform, "stride": (5000, 5000), "sampling_rate": 16_000})
        self.assertEqual(output, {"text": "B"})

        # Only 1 arange.
        output = speech_recognizer({"raw": waveform, "stride": (0, 9000), "sampling_rate": 16_000})
        self.assertEqual(output, {"text": "O"})

        # 2nd arange
        output = speech_recognizer({"raw": waveform, "stride": (1000, 8000), "sampling_rate": 16_000})
        self.assertEqual(output, {"text": "B XB"})


@require_torch
class ApplyStrideTest(unittest.TestCase):
    def test_apply_stride(self):
        tokens = torch.arange(10).long().reshape((2, 5))

        # No stride
        apply_stride(tokens, [(100, 0, 0), (100, 0, 0)])

        expected = torch.arange(10).long().reshape((2, 5))
        self.assertEqual(expected.tolist(), tokens.tolist())

    def test_apply_stride_real_stride(self):
        # Stride aligned
        tokens = torch.arange(10).long().reshape((2, 5))
        apply_stride(tokens, [(100, 20, 0), (100, 0, 20)])
        self.assertEqual([[1, 1, 2, 3, 4], [5, 6, 7, 8, 8]], tokens.tolist())

        # Stride rounded
        tokens = torch.arange(10).long().reshape((2, 5))
        apply_stride(tokens, [(100, 15, 0), (100, 0, 15)])
        self.assertEqual([[1, 1, 2, 3, 4], [5, 6, 7, 8, 8]], tokens.tolist())

        # No stride rounded
        tokens = torch.arange(10).long().reshape((2, 5))
        apply_stride(tokens, [(100, 5, 0), (100, 0, 5)])
        self.assertEqual([[0, 1, 2, 3, 4], [5, 6, 7, 8, 9]], tokens.tolist())

    def test_apply_stride_with_padding(self):
        # Stride aligned
        tokens = torch.arange(10).long().reshape((2, 5))
        apply_stride(tokens, [(100, 20, 0), (60, 0, 20)])
        self.assertEqual([[1, 1, 2, 3, 4], [5, 6, 6, 6, 6]], tokens.tolist())


def require_ffmpeg(test_case):
    """
    Decorator marking a test that requires FFmpeg.

    These tests are skipped when FFmpeg isn't installed.

    """
    import subprocess

    try:
        subprocess.check_output(["ffmpeg", "-h"], stderr=subprocess.DEVNULL)
        return test_case
    except Exception:
        return unittest.skip("test requires ffmpeg")(test_case)


def bytes_iter(chunk_size, chunks):
    for i in range(chunks):
        yield bytes(range(i * chunk_size, (i + 1) * chunk_size))


@require_ffmpeg
class AudioUtilsTest(unittest.TestCase):
    def test_chunk_bytes_iter_too_big(self):
        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=2), 10, stride=(0, 0)))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02\x03\x04\x05", "stride": (0, 0)})
        with self.assertRaises(StopIteration):
            next(iter_)

    def test_chunk_bytes_iter(self):
        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=2), 3, stride=(0, 0)))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02", "stride": (0, 0)})
        self.assertEqual(next(iter_), {"raw": b"\x03\x04\x05", "stride": (0, 0)})
        with self.assertRaises(StopIteration):
            next(iter_)

    def test_chunk_bytes_iter_stride(self):
        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=2), 3, stride=(1, 1)))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02", "stride": (0, 1)})
        self.assertEqual(next(iter_), {"raw": b"\x01\x02\x03", "stride": (1, 1)})
        self.assertEqual(next(iter_), {"raw": b"\x02\x03\x04", "stride": (1, 1)})
        # This is finished, but the chunk_bytes doesn't know it yet.
        self.assertEqual(next(iter_), {"raw": b"\x03\x04\x05", "stride": (1, 1)})
        self.assertEqual(next(iter_), {"raw": b"\x04\x05", "stride": (1, 0)})
        with self.assertRaises(StopIteration):
            next(iter_)

    def test_chunk_bytes_iter_stride_stream(self):
        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=2), 5, stride=(1, 1), stream=True))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02", "stride": (0, 0), "partial": True})
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02\x03\x04", "stride": (0, 1), "partial": False})
        self.assertEqual(next(iter_), {"raw": b"\x03\x04\x05", "stride": (1, 0), "partial": False})
        with self.assertRaises(StopIteration):
            next(iter_)

        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=3), 5, stride=(1, 1), stream=True))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02", "stride": (0, 0), "partial": True})
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02\x03\x04", "stride": (0, 1), "partial": False})
        self.assertEqual(next(iter_), {"raw": b"\x03\x04\x05\x06\x07", "stride": (1, 1), "partial": False})
        self.assertEqual(next(iter_), {"raw": b"\x06\x07\x08", "stride": (1, 0), "partial": False})
        with self.assertRaises(StopIteration):
            next(iter_)

        iter_ = iter(chunk_bytes_iter(bytes_iter(chunk_size=3, chunks=3), 10, stride=(1, 1), stream=True))
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02", "stride": (0, 0), "partial": True})
        self.assertEqual(next(iter_), {"raw": b"\x00\x01\x02\x03\x04\x05", "stride": (0, 0), "partial": True})
        self.assertEqual(
            next(iter_), {"raw": b"\x00\x01\x02\x03\x04\x05\x06\x07\x08", "stride": (0, 0), "partial": True}
        )
        self.assertEqual(
            next(iter_), {"raw": b"\x00\x01\x02\x03\x04\x05\x06\x07\x08", "stride": (0, 0), "partial": False}
        )
        with self.assertRaises(StopIteration):
            next(iter_)
ad0d7d174 Adding the option to return_timestamps on pure CTC ASR models. (#15792)
a3dbbc346 Add `decoder_kwargs` to send to LM on asr pipeline. (#15646)
5f1918a4a [ASR pipeline] correct asr pipeline for seq2seq models (#15541)
13297ac71 Fic docstring of ASR pipeline (#15481)
623d8cb47 Adding support for `microphone` streaming within pipeline. (#15046)
eac4aecc3 Remove old debug code leftover. (#15306)
3fefee991 Make chuking smartly (long files) work on asr ctc_with_lm. (#15219)
dea563c94 `is_ctc` needs to be updated to `self.type == "ctc". (#15194)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 135,240p src/transformers/pipelines/automatic_speech_recognition.py; grep -rn "inputs_to_logits_ratio" --include=*.py src; grep -n "MODEL_FOR_CTC_MAPPING_NAMES" -A14 src/transformers/models/auto/modeling_auto.py; grep -rn "stride" docs/source/*/pip* docs/source/pip* docs/source/main_classes/pip* | head; cat src/transformers/pipelines/audio_utils.py | head -260 | grep -n stride
~~~

**Result 3**

~~~
exit code 0, 0.4s
            self.decoder = kwargs["decoder"]
            self.type = "ctc_with_lm"
        else:
            self.type = "ctc"

        if self.framework == "tf":
            raise ValueError("The AutomaticSpeechRecognitionPipeline is only available in PyTorch.")

        self.check_model_type(dict(MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.items() + MODEL_FOR_CTC_MAPPING.items()))

    def __call__(
        self,
        inputs: Union[np.ndarray, bytes, str],
        **kwargs,
    ):
        """
        Classify the sequence(s) given as inputs. See the [`AutomaticSpeechRecognitionPipeline`] documentation for more
        information.

        Args:
            inputs (`np.ndarray` or `bytes` or `str` or `dict`):
                The inputs is either :
                    - `str` that is the filename of the audio file, the file will be read at the correct sampling rate
                      to get the waveform using *ffmpeg*. This requires *ffmpeg* to be installed on the system.
                    - `bytes` it is supposed to be the content of an audio file and is interpreted by *ffmpeg* in the
                      same way.
                    - (`np.ndarray` of shape (n, ) of type `np.float32` or `np.float64`)
                        Raw audio at the correct sampling rate (no further check will be done)
                    - `dict` form can be used to pass raw audio sampled at arbitrary `sampling_rate` and let this
                      pipeline do the resampling. The dict must be in the format `{"sampling_rate": int, "raw":
                      np.array}` with optionally a `"stride": (left: int, right: int)` than can ask the pipeline to
                      treat the first `left` samples and last `right` samples to be ignored in decoding (but used at
                      inference to provide more context to the model). Only use `stride` with CTC models.
            return_timestamps (*optional*, `str`):
                Only available for pure CTC models. If set to `"char"`, the pipeline will return `timestamps` along the
                text for every character in the text. For instance if you get `[{"text": "h", "timestamps": (0.5,0.6),
                {"text": "i", "timestamps": (0.7, .9)}]`, then it means the model predicts that the letter "h" was
                pronounced after `0.5` and before `0.6` seconds. If set to `"word"`, the pipeline will return
                `timestamps` along the text for every word in the text. For instance if you get `[{"text": "hi ",
                "timestamps": (0.5,0.9), {"text": "there", "timestamps": (1.0, .1.5)}]`, then it means the model
                predicts that the word "hi" was pronounces before 0.5 and after 0.9 seconds.

        Return:
            `Dict`: A dictionary with the following keys:
                - **text** (`str` ) -- The recognized text.
                - **chunks** (*optional(, `List[Dict]`)
                        When using `return_timestamps`, the `chunks` will become a list containing all the various text
                        chunks identified by the model, *e.g.* `[{"text": "hi ", "timestamps": (0.5,0.9), {"text":
                        "there", "timestamps": (1.0, 1.5)}]`. The original full text can roughly be recovered by doing
                        `"".join(chunk["text"] for chunk in output["chunks"])`.
        """
        return super().__call__(inputs, **kwargs)

    def _sanitize_parameters(self, **kwargs):
        # No parameters on this pipeline right now
        preprocess_params = {}
        if "chunk_length_s" in kwargs:
            preprocess_params["chunk_length_s"] = kwargs["chunk_length_s"]
        if "stride_length_s" in kwargs:
            preprocess_params["stride_length_s"] = kwargs["stride_length_s"]

        postprocess_params = {}
        if "decoder_kwargs" in kwargs:
            postprocess_params["decoder_kwargs"] = kwargs["decoder_kwargs"]
        if "return_timestamps" in kwargs:
            postprocess_params["return_timestamps"] = kwargs["return_timestamps"]

        return preprocess_params, {}, postprocess_params

    def preprocess(self, inputs, chunk_length_s=0, stride_length_s=None):
        if isinstance(inputs, str):
            with open(inputs, "rb") as f:
                inputs = f.read()

        if isinstance(inputs, bytes):
            inputs = ffmpeg_read(inputs, self.feature_extractor.sampling_rate)

        stride = None
        extra = {}
        if isinstance(inputs, dict):
            stride = inputs.pop("stride", None)
            _inputs = inputs.pop("raw")
            in_sampling_rate = inputs.pop("sampling_rate")
            extra = inputs
            inputs = _inputs
            if in_sampling_rate != self.feature_extractor.sampling_rate:
                import torch
                from torchaudio import functional as F

                inputs = F.resample(
                    torch.from_numpy(inputs), in_sampling_rate, self.feature_extractor.sampling_rate
                ).numpy()
                ratio = self.feature_extractor.sampling_rate / in_sampling_rate
            else:
                ratio = 1
            if stride is not None:
                if stride[0] + stride[1] > inputs.shape[0]:
                    raise ValueError("Stride is too large for input")

                # Stride needs to get the chunk length here, it's going to get
                # swallowed by the `feature_extractor` later, and then batching
                # can add extra data in the inputs, so we need to keep track
                # of the original length in the stride so we can cut properly.
                stride = (inputs.shape[0], int(round(stride[0] * ratio)), int(round(stride[1] * ratio)))
        if not isinstance(inputs, np.ndarray):
            raise ValueError(f"We expect a numpy ndarray as input, got `{type(inputs)}`")
src/transformers/models/wav2vec2/configuration_wav2vec2.py:337:    def inputs_to_logits_ratio(self):
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:555:        >>> time_offset = model.config.inputs_to_logits_ratio / feature_extractor.sampling_rate
src/transformers/models/sew/configuration_sew.py:251:    def inputs_to_logits_ratio(self):
src/transformers/models/unispeech/configuration_unispeech.py:297:    def inputs_to_logits_ratio(self):
src/transformers/models/wavlm/configuration_wavlm.py:338:    def inputs_to_logits_ratio(self):
src/transformers/models/sew_d/configuration_sew_d.py:287:    def inputs_to_logits_ratio(self):
src/transformers/models/unispeech_sat/configuration_unispeech_sat.py:314:    def inputs_to_logits_ratio(self):
src/transformers/models/hubert/configuration_hubert.py:256:    def inputs_to_logits_ratio(self):
src/transformers/pipelines/automatic_speech_recognition.py:386:                        * self.model.config.inputs_to_logits_ratio
src/transformers/pipelines/automatic_speech_recognition.py:391:                        * self.model.config.inputs_to_logits_ratio
589:MODEL_FOR_CTC_MAPPING_NAMES = OrderedDict(
590-    [
591-        # Model for Connectionist temporal classification (CTC) mapping
592-        ("wav2vec2", "Wav2Vec2ForCTC"),
593-        ("unispeech-sat", "UniSpeechSatForCTC"),
594-        ("unispeech", "UniSpeechForCTC"),
595-        ("hubert", "HubertForCTC"),
596-        ("sew", "SEWForCTC"),
597-        ("sew-d", "SEWDForCTC"),
598-        ("wavlm", "WavLMForCTC"),
599-    ]
600-)
601-
602-MODEL_FOR_AUDIO_FRAME_CLASSIFICATION_MAPPING_NAMES = OrderedDict(
603-    [
--
664:MODEL_FOR_CTC_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, MODEL_FOR_CTC_MAPPING_NAMES)
665-MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING_NAMES)
666-MODEL_FOR_AUDIO_FRAME_CLASSIFICATION_MAPPING = _LazyAutoMapping(
667-    CONFIG_MAPPING_NAMES, MODEL_FOR_AUDIO_FRAME_CLASSIFICATION_MAPPING_NAMES
668-)
669-MODEL_FOR_AUDIO_XVECTOR_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, MODEL_FOR_AUDIO_XVECTOR_MAPPING_NAMES)
670-
671-
672-class AutoModel(_BaseAutoModelClass):
673-    _model_mapping = MODEL_MAPPING
674-
675-
676-AutoModel = auto_class_update(AutoModel)
677-
678-
100:    stride_length_s: Optional[Union[Tuple[float, float], float]] = None,
116:        stride_length_s (`float` or `int` or `(float, float)`, *optional*, defaults to `None`)
126:        `{"sampling_rate": int, "raw": np.array(), "partial" bool}` With optionnally a `"stride" (int, int)` key if
127:        `stride_length_s` is defined.
129:        `stride` and `raw` are all expressed in `samples`, and `partial` is a boolean saying if the current yield item
149:    if stride_length_s is None:
150:        stride_length_s = chunk_length_s / 6
152:    if isinstance(stride_length_s, (int, float)):
153:        stride_length_s = [stride_length_s, stride_length_s]
155:    stride_left = int(round(sampling_rate * stride_length_s[0])) * size_of_sample
156:    stride_right = int(round(sampling_rate * stride_length_s[1])) * size_of_sample
157:    for item in chunk_bytes_iter(microphone, chunk_len, stride=(stride_left, stride_right), stream=True):
160:        item["stride"] = (
161:            item["stride"][0] // size_of_sample,
162:            item["stride"][1] // size_of_sample,
168:def chunk_bytes_iter(iterator, chunk_len: int, stride: Tuple[int, int], stream: bool = False):
170:    Reads raw bytes from an iterator and does chunks of length `chunk_len`. Optionally adds `stride` to each chunks to
174:    stride_left, stride_right = stride
175:    if stride_left + stride_right >= chunk_len:
177:            f"Stride needs to be strictly smaller than chunk_len: ({stride_left}, {stride_right}) vs {chunk_len}"
179:    _stride_left = 0
183:            stride = (_stride_left, 0)
184:            yield {"raw": acc[:chunk_len], "stride": stride, "partial": True}
188:                stride = (_stride_left, stride_right)
189:                item = {"raw": acc[:chunk_len], "stride": stride}
193:                _stride_left = stride_left
194:                acc = acc[chunk_len - stride_left - stride_right :]
196:    if len(acc) > stride_left:
197:        item = {"raw": acc, "stride": (_stride_left, 0)}

~~~

#### 4. bash

~~~
cd /testbed; sed -n 158,560p tests/pipelines/test_pipelines_automatic_speech_recognition.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
        self.assertEqual(output, {"text": "あл ش 湯 清 ه ܬ া लᆨしث ल eか u w 全 u"})

    @slow
    @require_torch
    @require_pyctcdecode
    def test_large_model_pt_with_lm(self):
        dataset = load_dataset("Narsil/asr_dummy")
        filename = dataset["test"][3]["file"]

        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="patrickvonplaten/wav2vec2-large-xlsr-53-spanish-with-lm",
            framework="pt",
        )
        self.assertEqual(speech_recognizer.type, "ctc_with_lm")

        output = speech_recognizer(filename)
        self.assertEqual(
            output,
            {"text": "y en las ramas medio sumergidas revoloteaban algunos pájaros de quimérico y legendario plumaje"},
        )

        # Override back to pure CTC
        speech_recognizer.type = "ctc"
        output = speech_recognizer(filename)
        # plumajre != plumaje
        self.assertEqual(
            output,
            {
                "text": "y en las ramas medio sumergidas revoloteaban algunos pájaros de quimérico y legendario plumajre"
            },
        )

    @require_tf
    def test_small_model_tf(self):
        self.skipTest("Tensorflow not supported yet.")

    @require_torch
    def test_torch_small_no_tokenizer_files(self):
        # test that model without tokenizer file cannot be loaded
        with pytest.raises(OSError):
            pipeline(
                task="automatic-speech-recognition",
                model="patrickvonplaten/tiny-wav2vec2-no-tokenizer",
                framework="pt",
            )

    @require_torch
    @slow
    def test_torch_large(self):

        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="facebook/wav2vec2-base-960h",
            tokenizer="facebook/wav2vec2-base-960h",
            framework="pt",
        )
        waveform = np.tile(np.arange(1000, dtype=np.float32), 34)
        output = speech_recognizer(waveform)
        self.assertEqual(output, {"text": ""})

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]
        output = speech_recognizer(filename)
        self.assertEqual(output, {"text": "A MAN SAID TO THE UNIVERSE SIR I EXIST"})

    @require_torch
    @slow
    def test_torch_speech_encoder_decoder(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="facebook/s2t-wav2vec2-large-en-de",
            feature_extractor="facebook/s2t-wav2vec2-large-en-de",
            framework="pt",
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]
        output = speech_recognizer(filename)
        self.assertEqual(output, {"text": 'Ein Mann sagte zum Universum : " Sir, ich existiert! "'})

    @slow
    @require_torch
    def test_simple_wav2vec2(self):
        model = Wav2Vec2ForCTC.from_pretrained("facebook/wav2vec2-base-960h")
        tokenizer = AutoTokenizer.from_pretrained("facebook/wav2vec2-base-960h")
        feature_extractor = AutoFeatureExtractor.from_pretrained("facebook/wav2vec2-base-960h")

        asr = AutomaticSpeechRecognitionPipeline(model=model, tokenizer=tokenizer, feature_extractor=feature_extractor)

        waveform = np.tile(np.arange(1000, dtype=np.float32), 34)
        output = asr(waveform)
        self.assertEqual(output, {"text": ""})

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]
        output = asr(filename)
        self.assertEqual(output, {"text": "A MAN SAID TO THE UNIVERSE SIR I EXIST"})

        filename = ds[40]["file"]
        with open(filename, "rb") as f:
            data = f.read()
        output = asr(data)
        self.assertEqual(output, {"text": "A MAN SAID TO THE UNIVERSE SIR I EXIST"})

    @slow
    @require_torch
    @require_torchaudio
    def test_simple_s2t(self):

        model = Speech2TextForConditionalGeneration.from_pretrained("facebook/s2t-small-mustc-en-it-st")
        tokenizer = AutoTokenizer.from_pretrained("facebook/s2t-small-mustc-en-it-st")
        feature_extractor = AutoFeatureExtractor.from_pretrained("facebook/s2t-small-mustc-en-it-st")

        asr = AutomaticSpeechRecognitionPipeline(model=model, tokenizer=tokenizer, feature_extractor=feature_extractor)

        waveform = np.tile(np.arange(1000, dtype=np.float32), 34)

        output = asr(waveform)
        self.assertEqual(output, {"text": "(Applausi)"})

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]
        output = asr(filename)
        self.assertEqual(output, {"text": "Un uomo disse all'universo: \"Signore, io esisto."})

        filename = ds[40]["file"]
        with open(filename, "rb") as f:
            data = f.read()
        output = asr(data)
        self.assertEqual(output, {"text": "Un uomo disse all'universo: \"Signore, io esisto."})

    @slow
    @require_torch
    @require_torchaudio
    def test_xls_r_to_en(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="facebook/wav2vec2-xls-r-1b-21-to-en",
            feature_extractor="facebook/wav2vec2-xls-r-1b-21-to-en",
            framework="pt",
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]
        output = speech_recognizer(filename)
        self.assertEqual(output, {"text": "A man said to the universe: “Sir, I exist."})

    @slow
    @require_torch
    @require_torchaudio
    def test_xls_r_from_en(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="facebook/wav2vec2-xls-r-1b-en-to-15
...[910 characters omitted]...
ummy", "clean", split="validation").sort("id")
        filename = ds[40]["file"]

        output = speech_recognizer(filename)
        self.assertEqual(output, {"text": "a man said to the universe sir i exist"})

    @require_torch
    def test_chunking_fast(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="hf-internal-testing/tiny-random-wav2vec2",
            chunk_length_s=10.0,
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        audio = ds[40]["audio"]["array"]

        n_repeats = 2
        audio_tiled = np.tile(audio, n_repeats)
        output = speech_recognizer([audio_tiled], batch_size=2)
        self.assertEqual(output, [{"text": ANY(str)}])
        self.assertEqual(output[0]["text"][:6], "ZBT ZC")

    @require_torch
    def test_return_timestamps_ctc_fast(self):
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model="hf-internal-testing/tiny-random-wav2vec2",
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        # Take short audio to keep the test readable
        audio = ds[40]["audio"]["array"][:800]

        output = speech_recognizer(audio, return_timestamps="char")
        self.assertEqual(
            output,
            {
                "text": "ZBT ZX G",
                "chunks": [
                    {"text": " ", "timestamp": (0.0, 0.012)},
                    {"text": "Z", "timestamp": (0.012, 0.016)},
                    {"text": "B", "timestamp": (0.016, 0.02)},
                    {"text": "T", "timestamp": (0.02, 0.024)},
                    {"text": " ", "timestamp": (0.024, 0.028)},
                    {"text": "Z", "timestamp": (0.028, 0.032)},
                    {"text": "X", "timestamp": (0.032, 0.036)},
                    {"text": " ", "timestamp": (0.036, 0.04)},
                    {"text": "G", "timestamp": (0.04, 0.044)},
                ],
            },
        )

        output = speech_recognizer(audio, return_timestamps="word")
        self.assertEqual(
            output,
            {
                "text": "ZBT ZX G",
                "chunks": [
                    {"text": "ZBT", "timestamp": (0.012, 0.024)},
                    {"text": "ZX", "timestamp": (0.028, 0.036)},
                    {"text": "G", "timestamp": (0.04, 0.044)},
                ],
            },
        )

    @require_torch
    @require_pyctcdecode
    def test_chunking_fast_with_lm(self):
        speech_recognizer = pipeline(
            model="hf-internal-testing/processor_with_lm",
            chunk_length_s=10.0,
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        audio = ds[40]["audio"]["array"]

        n_repeats = 2
        audio_tiled = np.tile(audio, n_repeats)
        # Batch_size = 1
        output1 = speech_recognizer([audio_tiled], batch_size=1)
        self.assertEqual(output1, [{"text": ANY(str)}])
        self.assertEqual(output1[0]["text"][:6], "<s> <s")

        # batch_size = 2
        output2 = speech_recognizer([audio_tiled], batch_size=2)
        self.assertEqual(output2, [{"text": ANY(str)}])
        self.assertEqual(output2[0]["text"][:6], "<s> <s")

        # TODO There is an offby one error because of the ratio.
        # Maybe logits get affected by the padding on this random
        # model is more likely. Add some masking ?
        # self.assertEqual(output1, output2)

    @require_torch
    @require_pyctcdecode
    def test_with_lm_fast(self):
        speech_recognizer = pipeline(
            model="hf-internal-testing/processor_with_lm",
        )
        self.assertEqual(speech_recognizer.type, "ctc_with_lm")

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        audio = ds[40]["audio"]["array"]

        n_repeats = 2
        audio_tiled = np.tile(audio, n_repeats)

        output = speech_recognizer([audio_tiled], batch_size=2)
        self.assertEqual(output, [{"text": ANY(str)}])
        self.assertEqual(output[0]["text"][:6], "<s> <s")

        # Making sure the argument are passed to the decoder
        # Since no change happens in the result, check the error comes from
        # the `decode_beams` function.
        with self.assertRaises(TypeError) as e:
            output = speech_recognizer([audio_tiled], decoder_kwargs={"num_beams": 2})
            self.assertContains(e.msg, "TypeError: decode_beams() got an unexpected keyword argument 'num_beams'")
        output = speech_recognizer([audio_tiled], decoder_kwargs={"beam_width": 2})

    @require_torch
    @require_pyctcdecode
    def test_with_local_lm_fast(self):
        local_dir = snapshot_download("hf-internal-testing/processor_with_lm")
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model=local_dir,
        )
        self.assertEqual(speech_recognizer.type, "ctc_with_lm")

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        audio = ds[40]["audio"]["array"]

        n_repeats = 2
        audio_tiled = np.tile(audio, n_repeats)

        output = speech_recognizer([audio_tiled], batch_size=2)

        self.assertEqual(output, [{"text": ANY(str)}])
        self.assertEqual(output[0]["text"][:6], "<s> <s")

    @require_torch
    @slow
    def test_chunking_and_timestamps(self):
        model = Wav2Vec2ForCTC.from_pretrained("facebook/wav2vec2-base-960h")
        tokenizer = AutoTokenizer.from_pretrained("facebook/wav2vec2-base-960h")
        feature_extractor = AutoFeatureExtractor.from_pretrained("facebook/wav2vec2-base-960h")
        speech_recognizer = pipeline(
            task="automatic-speech-recognition",
            model=model,
            tokenizer=tokenizer,
            feature_extractor=feature_extractor,
            framework="pt",
            chunk_length_s=10.0,
        )

        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation").sort("id")
        audio = ds[40]["audio"]["array"]

        n_repeats = 10
        audio_tiled = np.tile(audio, n_repeats)
        output = speech_recognizer([audio_tiled], batch_size=2)
        self.assertEqual(output, [{"text": ("A MAN SAID TO THE UNIVERSE SIR I EXIST " * n_repeats).strip()}])

        output = speech_recognizer(audio, return_timestamps="char")
        self.assertEqual(audio.shape, (74_400,))
        self.assertEqual(speech_recognizer.feature_extractor.sampling_rate, 16_000)
        # The audio is 74_400 / 16_000 = 4.65s long.
        self.assertEqual(
            output,
            {
                "text": "A MAN SAID TO THE UNIVERSE SIR I EXIST",
                "chunks": [
                    {"text": "A", "timestamp": (0.6, 0.62)},
                    {"text": " ", "timestamp": (0.62, 0.66)},
                    {"text": "M", "timestamp": (0.68, 0.7)},
                    {"text": "A", "timestamp": (0.78, 0.8)},
                    {"text": "N", "timestamp": (0.84, 0.86)},
                    {"text": " ", "timestamp": (0.92, 0.98)},
                    {"text": "S", "timestamp": (1.06, 1.08)},
                    {"text": "A", "timestamp": (1.14, 1.16)},
                    {"text": "I", "timestamp": (1.16, 1.18)},
                    {"text": "D", "timestamp": (1.2, 1.24)},
                    {"text": " ", "timestamp": (1.24, 1.28)},
                    {"text": "T", "timestamp": (1.28, 1.32)},
                    {"text": "O", "timestamp": (1.34, 1.36)},
                    {"text": " ", "timestamp": (1.38, 1.42)},
                    {"text": "T", "timestamp": (1.42, 1.44)},
                    {"text": "H", "timestamp": (1.44, 1.46)},
                    {"text": "E", "timestamp": (1.46, 1.5)},
                    {"text": " ", "timestamp": (1.5, 1.56)},
                    {"text": "U", "timestamp": (1.58, 1.62)},
                    {"text": "N", "timestamp": (1.64, 1.68)},
                    {"text": "I", "timestamp": (1.7, 1.72)},
                    {"text": "V", "timestamp": (1.76, 1.78)},
                    {"text": "E", "timestamp": (1.84, 1.86)},
                    {"text": "R", "timestamp": (1.86, 1.9)},
                    {"text": "S", "timestamp": (1.96, 1.98)},
                    {"text": "E", "timestamp": (1.98, 2.02)},
                    {"text": " ", "timestamp": (2.02, 2.06)},
                    {"text": "S", "timestamp": (2.82, 2.86)},
                    {"text": "I", "timestamp": (2.94, 2.96)},
                    {"text": "R", "timestamp": (2.98, 3.02)},
                    {"text": " ", "timestamp": (3.06, 3.12)},
                    {"text": "I", "timestamp": (3.5, 3.52)},
                    {"text": " ", "timestamp": (3.58, 3.6)},
                    {"text": "E", "timestamp": (3.66, 3.68)},
                    {"text": "X", "timestamp": (3.68, 3.7)},
                    {"text": "I", "timestamp": (3.9, 3.92)},
                    {"text": "S", "timestamp": (3.94, 3.96)},
                    {"text": "T", "timestamp": (4.0, 4.02)},
                    {"text": " ", "timestamp": (4.06, 4.1)},
                ],
            },
        )
        output = speech_recognizer(audio, return_timestamps="word")
        self.assertEqual(
            output,
            {
                "text": "A MAN SAID TO THE UNIVERSE SIR I EXIST",
                "chunks": [
                    {"text": "A", "timestamp": (0.6, 0.62)},
                    {"text": "MAN", "timestamp": (0.68, 0.86)},
                    {"text": "SAID", "timestamp": (1.06, 1.24)},
                    {"text": "TO", "timestamp": (1.28, 1.36)},
                    {"text": "THE", "timestamp": (1.42, 1.5)},
                    {"text": "UNIVERSE", "timestamp": (1.58, 2.02)},

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; python -c 'import transformers; print(transformers.__file__)'; python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py 2>&1 | tail -60; ls ~/.cache/huggingface/* | head -40; env | grep -i -E \"HF_|OFFLINE\"",
 "timeout_s": 900
}
~~~

**Result 5**

~~~
exit code 0, 36.0s
/testbed/src/transformers/__init__.py
ssssssssssssssssssssssssss...ssss                                        [100%]
=============================== warnings summary ===============================
src/transformers/dynamic_module_utils.py:75
  /testbed/src/transformers/dynamic_module_utils.py:75: DeprecationWarning: invalid escape sequence '\s'
    relative_imports = re.findall("^\s*import\s+\.(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:77
  /testbed/src/transformers/dynamic_module_utils.py:77: DeprecationWarning: invalid escape sequence '\s'
    relative_imports += re.findall("^\s*from\s+\.(\S+)\s+import", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:119
  /testbed/src/transformers/dynamic_module_utils.py:119: DeprecationWarning: invalid escape sequence '\s'
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:121
  /testbed/src/transformers/dynamic_module_utils.py:121: DeprecationWarning: invalid escape sequence '\s'
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
3 passed, 30 skipped, 6 warnings in 6.88s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
ls: cannot access '/root/.cache/huggingface/*': No such file or directory
TRANSFORMERS_OFFLINE=1

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; RUN_PIPELINE_TESTS=1 python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py 2>&1 | grep -E \"^(FAILED|ERROR|[0-9]+ (passed|failed))|passed|OSError: |ConnectionError\" | cut -c1-220 | sort | uniq -c; grep -rn \"inputs_to_logits_ratio\" tests examples templates | head; which ffmpeg; python -c \"import pyctcdecode\"; git log -3 --stat ad0d7d174 | head -30",
 "timeout_s": 900
}
~~~

#### 7. bash

~~~
cd /testbed; sed -n 325,345p src/transformers/models/wav2vec2/configuration_wav2vec2.py; grep -rln "add_adapter" src/transformers; grep -n "adapter" src/transformers/models/wav2vec2/modeling_wav2vec2.py; grep -n "def inputs_to_logits_ratio" -A3 src/transformers/models/*/configuration_*.py; grep -n "stride\|isinstance(element" -n src/transformers/pipelines/pt_utils.py src/transformers/pipelines/base.py; sed -n 25,135p src/transformers/pipelines/pt_utils.py
~~~

**Result 6**

~~~
exit code 0, 24.1s
      8                 # Actually raise for those subclasses of ConnectionError
      2                 Dictionary mapping protocol to the URL of the proxy passed to
      2                 Note that the `tqdm_class` is not passed to each individual download.
      2                 data before giving up which is passed to `requests.request`.
      2                 if not isinstance(e.reason, NewConnectionError):
      1                 requests.exceptions.ConnectionError,
      2             Additional parameters are passed to
      7             except (requests.exceptions.ConnectionError, requests.exceptions.Timeout):
      2             raise ConnectionError(err, request=request)
      7         # etag is None == we don't have a connection or we passed local_files_only.
      2         # passed down into the recursive call, and its value will be respected.
      2 /usr/local/lib/python3.10/site-packages/requests/adapters.py:677: ConnectionError
      2 /usr/local/lib/python3.10/site-packages/urllib3/connection.py:186: NewConnectionError
      1 10 failed, 4 passed, 19 skipped, 6 warnings in 6.25s
      2 >           raise ConnectionError(e, request=request)
      2 >           raise NewConnectionError(
      1 E           OSError: Can't load config for 'facebook/s2t-small-mustc-en-fr-st'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise
      1 E           OSError: Can't load config for 'hf-internal-testing/tiny-random-speech-encoder-decoder'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the
      3 E           OSError: Can't load config for 'hf-internal-testing/tiny-random-wav2vec2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Ot
      2 E           OSError: Can't load feature extractor for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Othe
      2 E           RuntimeError: Instantiating a pipeline without a task set raised an error: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/hf-internal-testing/processor_with_l
      2 E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/hf-internal-testing/processor_with_lm (Caused by NewConnectionError('<urll
      2 E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/hf-internal-testing/processor_with_lm (Caused by NewConnectionError('<urllib3
      1 E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fff09411060>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
      1 E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fff51d70940>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator_stride
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast_with_lm
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_return_timestamps_ctc_fast
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt_seq2seq
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_stride
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_lm_fast
      1 FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_local_lm_fast
      1 error = NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7fff09411060>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution')
      1 error = NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7fff51d70940>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution')
kenlm python bindings are not installed. Most likely you want to install it using: pip install https://github.com/kpu/kenlm/archive/master.zip
kenlm python bindings are not installed. Most likely you want to install it using: pip install https://github.com/kpu/kenlm/archive/master.zip
commit ad0d7d17451fea6457c9ee81898f7f64ad7ef848
Author: [author removed]
Date:   Fri Feb 25 14:06:45 2022 +0100

    Adding the option to return_timestamps on pure CTC ASR models. (#15792)

    * Adding the option to return_timestamps on pure CTC ASR models.

    * Remove `math.prod` which was introduced in Python 3.8

    * int are not floats.

    * Reworking the PR to support "char" vs "word" output.

    * Fixup!

    * Update src/transformers/pipelines/automatic_speech_recognition.py

    Co-authored-by: Patrick von Platen <[email removed]>

    * Update src/transformers/pipelines/automatic_speech_recognition.py

    Co-authored-by: Patrick von Platen <[email removed]>

    * Update src/transformers/pipelines/automatic_speech_recognition.py

    Co-authored-by: Patrick von Platen <[email removed]>

    * Update src/transformers/pipelines/automatic_speech_recognition.py


~~~

**Result 7**

~~~
exit code 0, 0.6s
        self.output_hidden_size = output_hidden_size or hidden_size

        # SequenceClassification-specific parameter. Feel free to ignore for other classes.
        self.classifier_proj_size = classifier_proj_size

        # XVector-specific parameters. Feel free to ignore for other classes.
        self.tdnn_dim = list(tdnn_dim)
        self.tdnn_kernel = list(tdnn_kernel)
        self.tdnn_dilation = list(tdnn_dilation)
        self.xvector_output_dim = xvector_output_dim

    @property
    def inputs_to_logits_ratio(self):
        return functools.reduce(operator.mul, self.conv_stride, 1)
src/transformers/models/wav2vec2/modeling_flax_wav2vec2.py
src/transformers/models/wav2vec2/modeling_wav2vec2.py
src/transformers/models/wav2vec2/configuration_wav2vec2.py
src/transformers/models/sew/modeling_sew.py
src/transformers/models/unispeech/modeling_unispeech.py
src/transformers/models/wavlm/configuration_wavlm.py
src/transformers/models/wavlm/modeling_wavlm.py
src/transformers/models/speech_encoder_decoder/convert_mbart_wav2vec2_seq2seq_original_to_pytorch.py
src/transformers/models/sew_d/modeling_sew_d.py
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py
src/transformers/models/hubert/modeling_hubert.py
1045:        self.layers = nn.ModuleList(Wav2Vec2AdapterLayer(config) for _ in range(config.num_adapter_layers))
1071:            config.adapter_kernel_size,
1072:            stride=config.adapter_stride,
1129:        self, input_lengths: Union[torch.LongTensor, int], add_adapter: Optional[bool] = None
1135:        add_adapter = self.config.add_adapter if add_adapter is None else add_adapter
1145:        if add_adapter:
1146:            for _ in range(self.config.num_adapter_layers):
1147:                input_lengths = _conv_out_length(input_lengths, 1, self.config.adapter_stride)
1152:        self, feature_vector_length: int, attention_mask: torch.LongTensor, add_adapter=None
1158:        output_lengths = self._get_feat_extract_output_lengths(non_padded_lengths, add_adapter=add_adapter)
1253:        self.adapter = Wav2Vec2Adapter(config) if config.add_adapter else None
1353:                extract_features.shape[1], attention_mask, add_adapter=False
1371:        if self.adapter is not None:
1372:            hidden_states = self.adapter(hidden_states)
1537:                extract_features.shape[1], attention_mask, add_adapter=False
1706:            config.output_hidden_size if hasattr(config, "add_adapter") and config.add_adapter else config.hidden_size
1825:        if hasattr(config, "add_adapter") and config.add_adapter:
1827:                "Sequence classification does not support the use of Wav2Vec2 adapters (config.add_adapter=True)"
1948:        if hasattr(config, "add_adapter") and config.add_adapter:
1950:                "Audio frame classification does not support the use of Wav2Vec2 adapters (config.add_adapter=True)"
src/transformers/models/hubert/configuration_hubert.py:256:    def inputs_to_logits_ratio(self):
src/transformers/models/hubert/configuration_hubert.py-257-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/sew/configuration_sew.py:251:    def inputs_to_logits_ratio(self):
src/transformers/models/sew/configuration_sew.py-252-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/sew_d/configuration_sew_d.py:287:    def inputs_to_logits_ratio(self):
src/transformers/models/sew_d/configuration_sew_d.py-288-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/unispeech/configuration_unispeech.py:297:    def inputs_to_logits_ratio(self):
src/transformers/models/unispeech/configuration_unispeech.py-298-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/unispeech_sat/configuration_unispeech_sat.py:314:    def inputs_to_logits_ratio(self):
src/transformers/models/unispeech_sat/configuration_unispeech_sat.py-315-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/wav2vec2/configuration_wav2vec2.py:337:    def inputs_to_logits_ratio(self):
src/transformers/models/wav2vec2/configuration_wav2vec2.py-338-        return functools.reduce(operator.mul, self.conv_stride, 1)
--
src/transformers/models/wavlm/configuration_wavlm.py:338:    def inputs_to_logits_ratio(self):
src/transformers/models/wavlm/configuration_wavlm.py-339-        return functools.reduce(operator.mul, self.conv_stride, 1)
src/transformers/pipelines/pt_utils.py:79:                if k in {"hidden_states", "past_key_values", "attentions"} and isinstance(element, tuple):
src/transformers/pipelines/pt_utils.py:81:                    if isinstance(element[0], torch.Tensor):
src/transformers/pipelines/pt_utils.py:83:                    elif isinstance(element[0], np.ndarray):
src/transformers/pipelines/pt_utils.py:86:                if isinstance(element[self._loader_batch_index], torch.Tensor):
src/transformers/pipelines/pt_utils.py:91:                elif isinstance(element[self._loader_batch_index], np.ndarray):

        ```
        for item in loader:
            yield infer(item, **params)
        ```

                Arguments:
                    loader (`torch.utils.data.DataLoader` or any iterator):
                        The iterator that will be used to apply `infer` on.
                    infer (any function):
                        The function to apply of each element of `loader`.
                    params (`dict`):
                        The parameters passed to `infer` along with every item
                    loader_batch_size (`int`, *optional*):
                        If specified, the items of `loader` are supposed to come as batch, and are loader_batched here
                        making it roughly behave as


        ```
        for items in loader:
            for i in loader_batch_size:
                item = items[i]
                yield infer(item, **params)
        ```"""
        self.loader = loader
        self.infer = infer
        self.params = params
        if loader_batch_size == 1:
            # Let's spare some time by deactivating altogether
            loader_batch_size = None
        self.loader_batch_size = loader_batch_size

        # Internal bookkeeping
        self._loader_batch_index = None
        self._loader_batch_data = None

    def __len__(self):
        return len(self.loader)

    def __iter__(self):
        self.iterator = iter(self.loader)
        return self

    def loader_batch_item(self):
        """
        Return item located at `loader_batch_index` within the current `loader_batch_data`.
        """
        if isinstance(self._loader_batch_data, torch.Tensor):
            # Batch data is simple tensor, just fetch the slice
            result = self._loader_batch_data[self._loader_batch_index]
        else:
            # Batch data is assumed to be BaseModelOutput (or dict)
            loader_batched = {}
            for k, element in self._loader_batch_data.items():
                if k in {"hidden_states", "past_key_values", "attentions"} and isinstance(element, tuple):
                    # Those are stored as lists of tensors so need specific unbatching.
                    if isinstance(element[0], torch.Tensor):
                        loader_batched[k] = tuple(el[self._loader_batch_index].unsqueeze(0) for el in element)
                    elif isinstance(element[0], np.ndarray):
                        loader_batched[k] = tuple(np.expand_dims(el[self._loader_batch_index], 0) for el in element)
                    continue
                if isinstance(element[self._loader_batch_index], torch.Tensor):
                    # Take correct batch data, but make it looked like batch_size=1
                    # For compatibility with other methods within transformers

                    loader_batched[k] = element[self._loader_batch_index].unsqueeze(0)
                elif isinstance(element[self._loader_batch_index], np.ndarray):
                    # Take correct batch data, but make it looked like batch_size=1
                    # For compatibility with other methods within transformers
                    loader_batched[k] = np.expand_dims(element[self._loader_batch_index], 0)
                else:
                    # This is typically a list, so no need to `unsqueeze`.
                    loader_batched[k] = element[self._loader_batch_index]
            # Recreate the element by reusing the original class to make it look
            # batch_size=1
            result = self._loader_batch_data.__class__(loader_batched)
        self._loader_batch_index += 1
        return result

    def __next__(self):
        if self._loader_batch_index is not None and self._loader_batch_index < self.loader_batch_size:
            # We are currently unrolling a batch so we just need to return
            # the current item within a batch
            return self.loader_batch_item()

        # We're out of items within a batch
        item = next(self.iterator)
        processed = self.infer(item, **self.params)
        # We now have a batch of "inferred things".
        if self.loader_batch_size is not None:
            # Try to infer the size of the batch
            if isinstance(processed, torch.Tensor):
                first_tensor = processed
            else:
                key = list(processed.keys())[0]
                first_tensor = processed[key]
            if isinstance(first_tensor, list):
                observed_batch_size = len(first_tensor)
            else:
                observed_batch_size = first_tensor.shape[0]
            if 0 < observed_batch_size < self.loader_batch_size:
                # could be last batch so we can't unroll as many
                # elements.
                self.loader_batch_size = observed_batch_size
            # Setting internal index to unwrap the batch
            self._loader_batch_data = processed
            self._loader_batch_index = 0
            return self.loader_batch_item()
        else:
            # We're not unrolling batches
            return processed

~~~

#### 8. bash

~~~
cd /testbed; grep -n "adapter" src/transformers/models/wavlm/configuration_wavlm.py src/transformers/models/wav2vec2/configuration_wav2vec2.py; grep -n "adapter" src/transformers/models/wavlm/modeling_wavlm.py | head -30; grep -n "^from\|^import\|def test_\|^class" tests/wav2vec2/test_modeling_wav2vec2.py | head -60; grep -n "adapter" tests/wav2vec2/test_modeling_wav2vec2.py | head -40; ls tests/wavlm tests/wav2vec2; grep -n "_offsets\|clean_up" src/transformers/models/wav2vec2/tokenization_wav2vec2.py | head -40
~~~

**Result 8**

~~~
exit code 0, 0.9s
src/transformers/models/wavlm/configuration_wavlm.py:160:        add_adapter (`bool`, *optional*, defaults to `False`):
src/transformers/models/wavlm/configuration_wavlm.py:163:        adapter_kernel_size (`int`, *optional*, defaults to 3):
src/transformers/models/wavlm/configuration_wavlm.py:164:            Kernel size of the convolutional layers in the adapter network. Only relevant if `add_adapter is True`.
src/transformers/models/wavlm/configuration_wavlm.py:165:        adapter_stride (`int`, *optional*, defaults to 2):
src/transformers/models/wavlm/configuration_wavlm.py:166:            Stride of the convolutional layers in the adapter network. Only relevant if `add_adapter is True`.
src/transformers/models/wavlm/configuration_wavlm.py:167:        num_adapter_layers (`int`, *optional*, defaults to 3):
src/transformers/models/wavlm/configuration_wavlm.py:168:            Number of convolutional layers that should be used in the adapter network. Only relevant if `add_adapter is
src/transformers/models/wavlm/configuration_wavlm.py:172:            if `add_adapter is True`.
src/transformers/models/wavlm/configuration_wavlm.py:249:        add_adapter=False,
src/transformers/models/wavlm/configuration_wavlm.py:250:        adapter_kernel_size=3,
src/transformers/models/wavlm/configuration_wavlm.py:251:        adapter_stride=2,
src/transformers/models/wavlm/configuration_wavlm.py:252:        num_adapter_layers=3,
src/transformers/models/wavlm/configuration_wavlm.py:321:        # adapter
src/transformers/models/wavlm/configuration_wavlm.py:322:        self.add_adapter = add_adapter
src/transformers/models/wavlm/configuration_wavlm.py:323:        self.adapter_kernel_size = adapter_kernel_size
src/transformers/models/wavlm/configuration_wavlm.py:324:        self.adapter_stride = adapter_stride
src/transformers/models/wavlm/configuration_wavlm.py:325:        self.num_adapter_layers = num_adapter_layers
src/transformers/models/wav2vec2/configuration_wav2vec2.py:170:        add_adapter (`bool`, *optional*, defaults to `False`):
src/transformers/models/wav2vec2/configuration_wav2vec2.py:173:        adapter_kernel_size (`int`, *optional*, defaults to 3):
src/transformers/models/wav2vec2/configuration_wav2vec2.py:174:            Kernel size of the convolutional layers in the adapter network. Only relevant if `add_adapter is True`.
src/transformers/models/wav2vec2/configuration_wav2vec2.py:175:        adapter_stride (`int`, *optional*, defaults to 2):
src/transformers/models/wav2vec2/configuration_wav2vec2.py:176:            Stride of the convolutional layers in the adapter network. Only relevant if `add_adapter is True`.
src/transformers/models/wav2vec2/configuration_wav2vec2.py:177:        num_adapter_layers (`int`, *optional*, defaults to 3):
src/transformers/models/wav2vec2/configuration_wav2vec2.py:178:            Number of convolutional layers that should be used in the adapter network. Only relevant if `add_adapter is
src/transformers/models/wav2vec2/configuration_wav2vec2.py:182:            if `add_adapter is True`.
src/transformers/models/wav2vec2/configuration_wav2vec2.py:251:        add_adapter=False,
src/transformers/models/wav2vec2/configuration_wav2vec2.py:252:        adapter_kernel_size=3,
src/transformers/models/wav2vec2/configuration_wav2vec2.py:253:        adapter_stride=2,
src/transformers/models/wav2vec2/configuration_wav2vec2.py:254:        num_adapter_layers=3,
src/transformers/models/wav2vec2/configuration_wav2vec2.py:320:        # adapter
src/transformers/models/wav2vec2/configuration_wav2vec2.py:321:        self.add_adapter = add_adapter
src/transformers/models/wav2vec2/configuration_wav2vec2.py:322:        self.adapter_kernel_size = adapter_kernel_size
src/transformers/models/wav2vec2/configuration_wav2vec2.py:323:        self.adapter_stride = adapter_stride
src/transformers/models/wav2vec2/configuration_wav2vec2.py:324:        self.num_adapter_layers = num_adapter_layers
994:        self.layers = nn.ModuleList(WavLMAdapterLayer(config) for _ in range(config.num_adapter_layers))
1021:            config.adapter_kernel_size,
1022:            stride=config.adapter_stride,
1080:        self, input_lengths: Union[torch.LongTensor, int], add_adapter: Optional[bool] = None
1086:        add_adapter = self.config.add_adapter if add_adapter is None else add_adapter
1096:        if add_adapter:
1097:            for _ in range(self.config.num_adapter_layers):
1098:                input_lengths = _conv_out_length(input_lengths, 1, self.config.adapter_stride)
1103:        self, feature_vector_length: int, attention_mask: torch.LongTensor, add_adapter=None
1109:        output_lengths = self._get_feat_extract_output_lengths(non_padded_lengths, add_adapter=add_adapter)
1204:        self.adapter = WavLMAdapter(config) if config.add_adapter else None
1304:                extract_features.shape[1], attention_mask, add_adapter=False
1322:        if self.adapter is not None:
1323:            hidden_states = self.adapter(hidden_states)
1356:            config.output_hidden_size if hasattr(config, "add_adapter") and config.add_adapter else config.hidden_size
1476:        if hasattr(config, "add_adapter") and config.add_adapter:
1478:                "Sequence classification does not support the use of WavLM adapters (config.add_adapter=True)"
1600:        if hasattr(config, "add_adapter") and config.add_adapter:
1602:                "Audio frame classification does not support the use of WavLM adapters (config.add_adapter=True)"
17:import math
18:import unittest
20:import numpy as np
21:from datasets import load_dataset
23:from transformers import Wav2Vec2Config, is_torch_available
24:from transformers.testing_utils import (
36:from ..test_configuration_common import ConfigTester
37:from ..test_modeling_common import (
75:class Wav2Vec2ModelTester:
408:class Wav2Vec2ModelTest(ModelTesterMixin, unittest.TestCase):
422:    def test_config(self):
425:    def test_model(self):
429:    def test_model_with_adapter(self):
433:    def test_model_with_adapter_for_ctc(self):
437:    def test_model_with_adapter_proj_dim(self):
441:    def test_ctc_loss_inference(self):
445:    def test_seq_classifier_loss_inference(self):
449:    def test_ctc_train(self):
453:    def test_seq_classifier_train(self):
457:    def test_xvector_train(self):
461:    def test_labels_out_of_vocab(self):
466:    def test_inputs_embeds(self):
470:    def test_forward_signature(self):
475:    def test_resize_tokens_embeddings(self):
481:    def test_model_common_attributes(self):
486:    def test_equivalence_flax_to_pt(self):
491:    def test_equivalence_pt_to_flax(self):
494:    def test_retain_grad_hidden_states_attentions(self):
534:    def test_initialization(self):
582:    def test_mask_feature_prob_ctc(self):
605:    def test_mask_time_prob_ctc(self):
629:    def test_feed_forward_chunking(self):
633:    def test_model_from_pretrained(self):
639:class Wav2Vec2RobustModelTest(ModelTesterMixin, unittest.TestCase):
663:    def test_config(self):
666:    def test_model(self):
670:    def test_model_with_adapter(self):
674:    def test_model_with_adapter_proj_dim(self):
678:    def test_batched_inference(self):
682:    def test_ctc_loss_inference(self):
686:    def test_seq_classifier_loss_inference(self):
690:    def test_ctc_train(self):
694:    def test_seq_classifier_train(self):
698:    def test_xvector_train(self):
702:    def test_labels_out_of_vocab(self):
707:    def test_inputs_embeds(self):
711:    def test_forward_signature(self):
716:    def test_resize_tokens_embeddings(self):
722:    def test_model_common_attributes(self):
725:    def test_retain_grad_hidden_states_attentions(self):
765:    def test_initialization(self):
813:    def test_model_for_pretraining(self):
855:    def test_mask_feature_prob_ctc(self):
878:    def test_mask_time_prob_ctc(self):
901:    def test_mask_time_feature_prob_ctc_single_batch(self):
929:    def test_feed_forward_chunking(self):
933:    def test_model_from_pretrained(self):
939:class Wav2Vec2UtilsTest(unittest.TestCase):
940:    def test_compute_mask_indices(self):
951:    def test_compute_mask_indices_low_prob(self):
103:        num_adapter_layers=1,
104:        adapter_stride=2,
134:        self.num_adapter_layers = num_adapter_layers
135:        self.adapter_stride = adapter_stride
150:        self.adapter_output_seq_length = (self.output_seq_length - 1) // adapter_stride + 1
183:            num_adapter_layers=self.num_adapter_layers,
184:            adapter_stride=self.adapter_stride,
200:    def create_and_check_model_with_adapter(self, config, input_values, attention_mask):
201:        config.add_adapter = True
207:            result.last_hidden_state.shape, (self.batch_size, self.adapter_output_seq_length, self.hidden_size)
210:    def create_and_check_model_with_adapter_for_ctc(self, config, input_values, attention_mask):
211:        config.add_adapter = True
218:            result.logits.shape, (self.batch_size, self.adapter_output_seq_length, self.vocab_size)
221:    def create_and_check_model_with_adapter_proj_dim(self, config, input_values, attention_mask):
222:        config.add_adapter = True
230:            (self.batch_size, self.adapter_output_seq_length, config.output_hidden_size),
429:    def test_model_with_adapter(self):
431:        self.model_tester.create_and_check_model_with_adapter(*config_and_inputs)
433:    def test_model_with_adapter_for_ctc(self):
435:        self.model_tester.create_and_check_model_with_adapter_for_ctc(*config_and_inputs)
437:    def test_model_with_adapter_proj_dim(self):
439:        self.model_tester.create_and_check_model_with_adapter_proj_dim(*config_and_inputs)
670:    def test_model_with_adapter(self):
672:        self.model_tester.create_and_check_model_with_adapter(*config_and_inputs)
674:    def test_model_with_adapter_proj_dim(self):
676:        self.model_tester.create_and_check_model_with_adapter_proj_dim(*config_and_inputs)
tests/wav2vec2:
__init__.py
test_feature_extraction_wav2vec2.py
test_modeling_flax_wav2vec2.py
test_modeling_tf_wav2vec2.py
test_modeling_wav2vec2.py
test_processor_wav2vec2.py
test_tokenization_wav2vec2.py

tests/wavlm:
__init__.py
test_modeling_wavlm.py
109:        char_offsets (`Dict[str, Union[int, str]]` or `Dict[str, Union[int, str]]`):
113:        word_offsets (`Dict[str, Union[int, str]]` or `Dict[str, Union[int, str]]`):
119:    char_offsets: List[Dict[str, Union[float, str]]] = None
120:    word_offsets: List[Dict[str, Union[float, str]]] = None
255:        output_char_offsets: bool = False,
256:        output_word_offsets: bool = False,
277:        char_offsets = word_offsets = None
278:        if output_char_offsets or output_word_offsets:
279:            char_offsets = self._compute_offsets(char_repetitions, chars, self.pad_token)
281:            if len(char_offsets) != len(processed_chars):
283:                    f"`char_offsets`: {char_offsets} and `processed_tokens`: {processed_chars}"
285:                    f"`len(offsets)`: {len(char_offsets)} and `len(processed_tokens)`:"
291:                char_offsets[i]["char"] = char
294:            word_offsets = None
295:            if output_word_offsets:
296:                word_offsets = self._get_word_offsets(char_offsets, self.replace_word_delimiter_char)
305:        return {"text": string, "char_offsets": char_offsets, "word_offsets": word_offsets}
308:    def _compute_offsets(
323:    def _get_word_offsets(
326:        word_offsets = []
345:                word_offsets.append(word_offset)
350:        return word_offsets
361:        clean_up_tokenization_spaces: bool = True,
364:        output_word_offsets: Optional[bool] = False,
365:        output_char_offsets: Optional[bool] = False,
384:            output_word_offsets=output_word_offsets,
385:            output_char_offsets=output_char_offsets,
390:        if clean_up_tokenization_spaces:
391:            text = self.clean_up_tokenization(text)
393:        if output_word_offsets or output_char_offsets:
396:                char_offsets=string_output["char_offsets"],
397:                word_offsets=string_output["word_offsets"],
404:    # because we need docs for `output_char_offsets` here
409:        clean_up_tokenization_spaces: bool = True,
410:        output_char_offsets: bool = False,
411:        output_word_offsets: bool = False,
422:            clean_up_tokenization_spaces (`bool`, *optional*, defaults to `True`):
424:            output_char_offsets (`bool`, *optional*, defaults to `False`):
431:                understand how to make use of `output_word_offsets`.
436:            output_word_offsets (`bool`, *optional*, defaults to `False`):

~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "        self.assertEqual(output, {\"text\": \"B\"})\n\n        # Only 1 arange.\n        output = speech_recognizer({\"raw\": waveform, \"stride\": (0, 9000), \"sampling_rate\": 16_000})\n        self.assertEqual(output, {\"text\": \"O\"})\n\n        # 2nd arange\n        output = speech_recognizer({\"raw\": waveform, \"stride\": (1000, 8000), \"sampling_rate\": 16_000})\n        self.assertEqual(output, {\"text\": \"B XB\"})\n",
 "new": "        self.assertEqual(output, {\"text\": \"\"})\n\n        # Only 1 arange.\n        output = speech_recognizer({\"raw\": waveform, \"stride\": (0, 9000), \"sampling_rate\": 16_000})\n        self.assertEqual(output, {\"text\": \"OB\"})\n\n        # 2nd arange\n        output = speech_recognizer({\"raw\": waveform, \"stride\": (1000, 8000), \"sampling_rate\": 16_000})\n        self.assertEqual(output, {\"text\": \"XB\"})\n\n\n# Predictions and offsets computed without chunking, from https://github.com/huggingface/transformers/issues/15840\n# fmt: off\nUNCHUNKED_PRED_IDS = [\n    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 12, 14, 14, 0, 0, 0,\n    22, 11, 0, 7, 4, 15, 16, 0, 0, 4, 17, 5, 7, 7, 4, 0, 14, 14,\n    18, 18, 15, 4, 4, 0, 7, 5, 0, 0, 13, 0, 9, 0, 0, 0, 8, 0,\n    11, 11, 0, 0, 0, 27, 4, 4, 0, 23, 0, 16, 0, 5, 7, 7, 0, 25,\n    25, 0, 0, 22, 7, 7, 11, 0, 0, 0, 10, 10, 0, 0, 8, 0, 5, 5,\n    0, 0, 19, 19, 0, 4, 4, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,\n    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,\n    0, 0, 5, 0, 6, 4, 4, 0, 25, 0, 14, 14, 16, 0, 0, 0, 0, 10,\n    9, 9, 0, 0, 0, 0, 25, 0, 0, 0, 0, 0, 26, 26, 16, 12, 12, 0,\n    0, 0, 19, 0, 5, 0, 8, 8, 4, 4, 27, 0, 16, 0, 0, 4, 4, 0,\n    3, 3, 0, 0, 0, 0, 0, 0, 0, 0, 4, 4, 17, 11, 11, 13, 0, 13,\n    11, 14, 16, 16, 0, 6, 5, 6, 6, 4, 0, 5, 5, 16, 16, 0, 0, 7,\n    14, 0, 0, 4, 4, 12, 5, 0, 0, 0, 26, 0, 13, 14, 0, 0, 0, 0,\n    23, 0, 0, 21, 11, 11, 11, 0, 5, 5, 5, 7, 7, 0, 8, 0, 4, 4,\n    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,\n    0, 0, 0, 12, 21, 11, 11, 11, 0, 4, 4, 0, 0, 12, 11, 11, 0, 0,\n    0, 0, 0, 7, 7, 5, 5, 0, 0, 0, 0, 23, 0, 0, 8, 0, 0, 4,\n    4, 0, 0, 0, 0, 12, 5, 0, 0, 4, 4, 10, 0, 0, 24, 14, 14, 0,\n    7, 7, 0, 8, 8, 10, 10, 0, 0, 0, 26, 5, 5, 0, 0, 0, 20, 5,\n    0, 0, 0, 5, 0, 0, 19, 0, 16, 16, 6, 6, 19, 19, 5, 5, 6, 6,\n    4, 0, 14, 0, 18, 15, 15, 4, 4, 0, 0, 25, 0, 16, 0, 4, 4, 19,\n    16, 8, 0, 0, 8, 0, 4, 0, 0, 23, 0, 14, 0, 17, 0, 0, 0, 17,\n    5, 5, 6, 6, 4, 4,\n]\nUNCHUNKED_WORD_OFFSETS = [\n    (\"dofir\", 12, 22), (\"hu\", 23, 25), (\"mer\", 28, 32), (\"och\", 34, 39), (\"relativ\", 42, 60),\n    (\"kuerzfristeg\", 63, 94), (\"en\", 128, 131), (\"zousazbudget\", 134, 170), (\"vu\", 172, 175), (\"<unk>\", 180, 182),\n    (\"milliounen\", 192, 207), (\"euro\", 209, 217), (\"deblokéiert\", 221, 249), (\"déi\", 273, 278), (\"direkt\", 283, 303),\n    (\"de\", 311, 313), (\"sportsbeweegungen\", 317, 360), (\"och\", 362, 367), (\"zu\", 371, 374), (\"gutt\", 377, 383),\n    (\"kommen\", 387, 400),\n]\n# fmt: on\n\n\n@is_pipeline_test\n@require_torch\nclass ChunkingTimestampsTest(unittest.TestCase):\n    \"\"\"\n    Chunking must not change the position of the predictions. The model is replaced by one which reads the token to\n    predict directly from the audio, so that the predictions do not depend on the context.\n    \"\"\"\n\n    ratio = 320\n    sampling_rate = 16_000\n\n    def get_pipeline(self, **config_kwargs):\n        vocab = [\"<pad>\", \"<s>\", \"</s>\", \"<unk>\", \"|\"] + list(\"enrtasildmohucgwéfkpzbvjqxy\")\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            vocab_file = os.path.join(tmp_dir, \"vocab.json\")\n            with open(vocab_file, \"w\") as f:\n                json.dump({token: i for i, token in enumerate(vocab)}, f)\n            tokenizer = Wav2Vec2CTCTokenizer(vocab_file)\n\n        config = Wav2Vec2Config(\n            vocab_size=len(vocab),\n            hidden_size=16,\n            num_hidden_layers=1,\n            num_attention_heads=2,\n            intermediate_size=16,\n            conv_dim=(16,) * 7,\n            num_conv_pos_embeddings=16,\n            num_conv_pos_embedding_groups=2,\n            **config_kwargs,\n        )\n        model = Wav2Vec2ForCTC(config)\n\n        def forward(input_values, attention_mask=None):\n            n_tokens = int(model._get_feat_extract_output_lengths(input_values.shape[1]))\n            stride = self.ratio\n            if config.add_adapter:\n                stride *= config.adapter_stride**config.num_adapter_layers\n            tokens = input_values[:, ::stride][:, :n_tokens].round().long()\n            return CausalLMOutput(logits=torch.nn.functional.one_hot(tokens, len(vocab)).float())\n\n        model.forward = forward\n        feature_extractor = Wav2Vec2FeatureExtractor(do_normalize=False)\n        return AutomaticSpeechRecognitionPipeline(model=model, tokenizer=tokenizer, feature_extractor=feature_extractor)\n\n    def get_audio(self, tokens, ratio=None):\n        # The last window is not complete, so there's 1 token less than expected.\n        return np.repeat(np.array(tokens + [0], dtype=np.float32), ratio or self.ratio)\n\n    def expected_words(self):\n        time = self.ratio / self.sampling_rate\n        return [(word, round(start * time, 5), round(stop * time, 5)) for word, start, stop in UNCHUNKED_WORD_OFFSETS]\n\n    def simplify(self, output):\n        return [\n            (chunk[\"text\"], round(chunk[\"timestamp\"][0], 5), round(chunk[\"timestamp\"][1], 5))\n            for chunk in output[\"chunks\"]\n        ]\n\n    def test_no_chunking(self):\n        output = self.get_pipeline()(self.get_audio(UNCHUNKED_PRED_IDS), return_timestamps=\"word\")\n        self.assertEqual(self.simplify(output), self.expected_words())\n\n    def test_chunking(self):\n        speech_recognizer = self.get_pipeline()\n        audio = self.get_audio(UNCHUNKED_PRED_IDS)\n        expected_char = speech_recognizer(audio, return_timestamps=\"char\")\n\n        for chunk_length_s, stride_length_s in [\n            (2.0, None),\n            (2.0, 0.5),\n            (2.0, (0.4, 0.2)),\n            (2.0, (0, 0.2)),\n            # Not aligned on the tokens\n            (1.99, 0.33),\n            (1.111, (0.123, 0.234)),\n            # Single chunk\n            (30.0, None),\n        ]:\n            for batch_size in [1, 2, 3]:\n                with self.subTest(chunk_length_s=chunk_length_s, stride_length_s=stride_length_s, batch=batch_size):\n                    kwargs = {\n                        \"chunk_length_s\": chunk_length_s,\n                        \"stride_length_s\": stride_length_s,\n                        \"batch_size\": batch_size,\n                    }\n                    output = speech_recognizer(audio, return_timestamps=\"word\", **kwargs)\n                    self.assertEqual(self.simplify(output), self.expected_words())\n                    self.assertEqual(output[\"text\"], \" \".join(word for word, _, _ in UNCHUNKED_WORD_OFFSETS))\n                    self.assertEqual(set(output), {\"text\", \"chunks\"})\n\n                    output = speech_recognizer(audio, return_timestamps=\"char\", **kwargs)\n                    self.assertEqual(output, expected_char)\n\n    def test_raw_stride(self):\n        speech_recognizer = self.get_pipeline()\n        audio = self.get_audio(UNCHUNKED_PRED_IDS)\n        # Keep only `relativ` (42, 60)\n        stride = (40 * self.ratio, audio.shape[0] - 62 * self.ratio)\n        raw = {\"raw\": audio, \"stride\": stride, \"sampling_rate\": self.sampling_rate}\n        output = speech_recognizer(raw, return_timestamps=\"word\")\n        self.assertEqual(output[\"text\"], \"relativ\")\n        self.assertEqual(self.simplify(output), [(\"relativ\", 0.04, 0.4)])\n\n        # Everything is ignored\n        half = audio.shape[0] // 2\n        raw = {\"raw\": audio, \"stride\": (half, half), \"sampling_rate\": self.sampling_rate}\n        self.assertEqual(speech_recognizer(raw, return_timestamps=\"word\"), {\"text\": \"\", \"chunks\": []})\n\n    def test_chunking_with_lm(self):\n        speech_recognizer = self.get_pipeline()\n        speech_recognizer.type = \"ctc_with_lm\"\n        speech_recognizer.decoder = Mock()\n        speech_recognizer.decoder.decode_beams.return_value = [(\"text\",)]\n\n        for batch_size in [1, 2]:\n            output = speech_recognizer(\n                self.get_audio(UNCHUNKED_PRED_IDS), chunk_length_s=1.99, stride_length_s=0.33, batch_size=batch_size\n            )\n            self.assertEqual(output, {\"text\": \"text\"})\n            logits = speech_recognizer.decoder.decode_beams.call_args[0][0]\n            self.assertEqual(logits.argmax(-1)[: len(UNCHUNKED_PRED_IDS)].tolist(), UNCHUNKED_PRED_IDS)\n\n    def test_chunking_with_adapter(self):\n        speech_recognizer = self.get_pipeline(add_adapter=True)\n        ratio = speech_recognizer.model.config.inputs_to_logits_ratio\n        self.assertEqual(ratio, 320 * 2**3)\n\n        tokens = UNCHUNKED_PRED_IDS[:100]\n        output = speech_recognizer(self.get_audio(tokens, ratio), chunk_length_s=4.0, return_timestamps=\"word\")\n        self.assertEqual(\n            [(word, int(round(start * 16_000 / ratio)), int(round(stop * 16_000 / ratio)))\n             for word, start, stop in self.simplify(output)],\n            UNCHUNKED_WORD_OFFSETS[:6],\n        )\n"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "import unittest\n\nimport numpy as np",
 "new": "import json\nimport os\nimport tempfile\nimport unittest\nfrom unittest.mock import Mock\n\nimport numpy as np"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "    Speech2TextForConditionalGeneration,\n    Wav2Vec2ForCTC,\n)",
 "new": "    Speech2TextForConditionalGeneration,\n    Wav2Vec2Config,\n    Wav2Vec2CTCTokenizer,\n    Wav2Vec2FeatureExtractor,\n    Wav2Vec2ForCTC,\n)\nfrom transformers.modeling_outputs import CausalLMOutput"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "list(\"enrtasildmohucgwéfkpzbvjqxy\")",
 "new": "list(\"enrtasidlohumcgwéfkpzbvjqxy\")"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "        self.assertEqual(output[\"text\"], \"relativ\")\n        self.assertEqual(self.simplify(output), [(\"relativ\", 0.04, 0.4)])\n",
 "new": "        self.assertEqual(output[\"text\"], \"relativ\")\n        self.assertEqual([chunk[\"text\"] for chunk in output[\"chunks\"]], [\"relativ\"])\n"
}
~~~

#### 14. bash

~~~
cd /testbed; RUN_PIPELINE_TESTS=1 python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py -k "ChunkingTimestamps or ApplyStride" 2>&1 | grep -E "^(E  |FAILED|[0-9]+ )|passed" | cut -c1-300 | head -60
~~~

**Result 13**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
exit code 0, 27.1s
E                   AssertionError: Lists differ: [('do[122 chars].26, 2.54), ('en', 3.22, 3.28), ('zousazbudget[296 chars]0.9)] != [('do[122 chars].26, 1.88), ('en', 2.56, 2.62), ('zousazbudget[314 chars]8.0)]
E
E                   First differing element 5:
E                   ('kuerzfristeg', 1.26, 2.54)
E                   ('kuerzfristeg', 1.26, 1.88)
E
E                   Second list contains 1 additional elements.
E                   First extra element 20:
E                   ('kommen', 7.74, 8.0)
E
E                   Diff is 1502 characters long. Set self.maxDiff to None to see it.
E       AssertionError: 320 != 2560
E           AssertionError: Lists differ: [0, 0[268 chars] 10, 10, 0, 0, 8, 0, 5, 5, 0, 0, 19, 19, 0, 4,[938 chars]4, 0] != [0, 0[268 chars] 10, 0, 0, 8, 0, 5, 5, 0, 0, 19, 19, 0, 4, 4, [979 chars]4, 4]
E
E           First differing element 84:
E           10
E           0
E
E           Second list contains 13 additional elements.
E           First extra element 389:
E           14
E
E           Diff is 2535 characters long. Set self.maxDiff to None to see it.
E       AssertionError: {'text': 'u', 'chunks': [{'text': 'u', 'timestamp': (0.0, 8.04)}]} != {'text': '', 'chunks': []}
E       - {'chunks': [{'text': 'u', 'timestamp': (0.0, 8.04)}], 'text': 'u'}
E       + {'chunks': [], 'text': ''}
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_adapter
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_lm
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_raw_stride
4 failed, 4 passed, 30 deselected, 11 warnings in 5.19s

~~~

**Assistant**

~~~
The issue reproduces: words are stretched across chunk borders. The LM path also drops frames at each border, because the stride scaling is based on the measured logits length. Now the source fix.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/pipelines/automatic_speech_recognition.py",
 "old": "def rescale_stride(tokens_or_logits, stride):\n    \"\"\"\n    Rescales the stride values from audio space to tokens/logits space.\n\n    (160_000, 16_000, 16_000) -> (2000, 200, 200) for instance.\n    \"\"\"\n    # Shape is [B, SEQ] for tokens\n    # [B, SEQ, V] for logits\n\n    max_token_n = tokens_or_logits.shape[1]\n    max_input_n = max(input_n for input_n, _, _ in stride)\n    ratio = max_token_n / max_input_n\n    new_strides = []\n    for input_n, left, right in stride:\n        token_n = int(round(input_n * ratio))\n        left = int(round(left / input_n * token_n))\n        right = int(round(right / input_n * token_n))\n        new_stride = (token_n, left, right)\n        new_strides.append(new_stride)\n\n    return new_strides\n\n\ndef apply_stride(tokens, stride):\n    new_stride = rescale_stride(tokens, stride)\n    for i, (input_n, left, right) in enumerate(new_stride):",
 "new": "def rescale_stride(stride, ratio):\n    \"\"\"\n    Rescales the stride values from audio space to tokens/logits space. `ratio` is the number of tokens/logits per\n    audio sample.\n\n    (160_000, 16_000, 16_000) -> (500, 50, 50) for instance with a ratio of 1 / 320.\n    \"\"\"\n    return [tuple(int(round(n * ratio)) for n in chunk_stride) for chunk_stride in stride]\n\n\ndef apply_stride(tokens, stride):\n    \"\"\"\n    Overwrites, in place, the strided tokens with their closest kept neighbour. This preserves the decoded CTC text but\n    not the position of the tokens, so the pipeline doesn't use it: it removes the strided tokens in `postprocess`.\n    \"\"\"\n    ratio = tokens.shape[1] / max(input_n for input_n, _, _ in stride)\n    new_stride = rescale_stride(stride, ratio)\n    for i, (input_n, left, right) in enumerate(new_stride):"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/pipelines/automatic_speech_recognition.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/pipelines/automatic_speech_recognition.py",
 "old": "            chunk_len = int(round(chunk_length_s * self.feature_extractor.sampling_rate))\n\n            if isinstance(stride_length_s, (int, float)):\n                stride_length_s = [stride_length_s, stride_length_s]\n\n            stride_left = int(round(stride_length_s[0] * self.feature_extractor.sampling_rate))\n            stride_right = int(round(stride_length_s[1] * self.feature_extractor.sampling_rate))\n\n            if self.type not in {\"ctc\", \"ctc_with_lm\"}:\n                raise ValueError(\n                    \"`chunk_length_s` is only valid for CTC models, use other chunking options for other models\"\n                )\n            if",
 "new": "            if self.type not in {\"ctc\", \"ctc_with_lm\"}:\n                raise ValueError(\n                    \"`chunk_length_s` is only valid for CTC models, use other chunking options for other models\"\n                )\n\n            if isinstance(stride_length_s, (int, float)):\n                stride_length_s = [stride_length_s, stride_length_s]\n\n            # Chunks and strides need to contain a whole number of logits, otherwise\n            # the logits of consecutive chunks are not aligned with each other.\n            align_to = self.model.config.inputs_to_logits_ratio\n            sampling_rate = self.feature_extractor.sampling_rate\n            chunk_len = int(round(chunk_length_s * sampling_rate / align_to)) * align_to\n            stride_left = int(round(stride_length_s[0] * sampling_rate / align_to)) * align_to\n            stride_right = int(round(stride_length_s[1] * sampling_rate / align_to)) * align_to\n\n            if"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/pipelines/automatic_speech_recognition.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/pipelines/automatic_speech_recognition.py",
 "old": "        elif self.type == \"ctc_with_lm\":\n            stride = model_inputs.pop(\"stride\", None)\n            input_values = model_inputs.pop(\"input_values\")\n            attention_mask = model_inputs.pop(\"attention_mask\", None)\n            outputs = self.model(input_values=input_values, attention_mask=attention_mask)\n            logits = outputs.logits\n            out = {\"logits\": logits}\n            if stride is not None:\n                # Send stride to `postprocess`.\n                # it needs to be handled there where\n                # the pieces are to be concatenated.\n                if isinstance(stride, tuple):\n                    out[\"stride\"] = rescale_stride(logits, [stride])[0]\n                else:\n                    out[\"stride\"] = rescale_stride(logits, stride)\n        elif self.type == \"ctc\":\n            stride = model_inputs.pop(\"stride\", None)\n            # Consume values so we can let extra information flow freely through\n            # the pipeline (important for `partial` in microphone)\n            input_values = model_inputs.pop(\"input_values\")\n            attention_mask = model_inputs.pop(\"attention_mask\", None)\n            outputs = self.model(input_values=input_values, attention_mask=attention_mask)\n            tokens = outputs.logits.argmax(dim=-1)\n            if stride is not None:\n                if isinstance(stride, tuple):\n                    stride = [stride]\n\n                apply_stride(tokens, stride)\n            out = {\"tokens\": tokens}\n        else:",
 "new": "        elif self.type in {\"ctc\", \"ctc_with_lm\"}:\n            stride = model_inputs.pop(\"stride\", None)\n            # Consume values so we can let extra information flow freely through\n            # the pipeline (important for `partial` in microphone)\n            input_values = model_inputs.pop(\"input_values\")\n            attention_mask = model_inputs.pop(\"attention_mask\", None)\n            outputs = self.model(input_values=input_values, attention_mask=attention_mask)\n            if self.type == \"ctc_with_lm\":\n                out = {\"logits\": outputs.logits}\n            else:\n                out = {\"tokens\": outputs.logits.argmax(dim=-1)}\n            if stride is not None:\n                # Send stride to `postprocess`.\n                # it needs to be handled there where\n                # the pieces are to be concatenated.\n                ratio = 1 / self.model.config.inputs_to_logits_ratio\n                if isinstance(stride, tuple):\n                    out[\"stride\"] = rescale_stride([stride], ratio)[0]\n                else:\n                    out[\"stride\"] = rescale_stride(stride, ratio)\n        else:"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/pipelines/automatic_speech_recognition.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/pipelines/automatic_speech_recognition.py",
 "old": "        if self.type == \"ctc_with_lm\":\n            final_logits = []\n            for outputs in model_outputs:\n                logits = outputs[\"logits\"].numpy()\n                stride = outputs.pop(\"stride\", None)\n                if stride is not None:\n                    total_n, left, right = stride\n                    # Total_n might be < logits.shape[1]\n                    # because of padding, that's why\n                    # we need to reconstruct this information\n                    # This won't work with left padding (which doesn't exist right now)\n                    right_n = total_n - right\n                    logits = logits[:, left:right_n]\n                final_logits.append(logits)\n            if decoder_kwargs is None:\n                decoder_kwargs = {}\n            logits = np.concatenate(final_logits, axis=1)\n            logits = logits.squeeze(0)\n            text = self.decoder.decode_beams(logits, **decoder_kwargs)[0][0]\n        else:\n            skip_special_tokens = self.type != \"ctc\"\n            tokens = np.concatenate([outputs[\"tokens\"].numpy() for outputs in model_outputs], axis=-1)\n            tokens = tokens.squeeze(0)\n            text",
 "new": "        final_items = []\n        key = \"logits\" if self.type == \"ctc_with_lm\" else \"tokens\"\n        for outputs in model_outputs:\n            items = outputs[key].numpy()\n            stride = outputs.pop(\"stride\", None)\n            if stride is not None:\n                total_n, left, right = stride\n                # Total_n might be < items.shape[1]\n                # because of padding, that's why\n                # we need to reconstruct this information\n                # This won't work with left padding (which doesn't exist right now)\n                right_n = total_n - right\n                items = items[:, left:right_n]\n            final_items.append(items)\n        items = np.concatenate(final_items, axis=1)\n        items = items.squeeze(0)\n\n        if self.type == \"ctc_with_lm\":\n            if decoder_kwargs is None:\n                decoder_kwargs = {}\n            text = self.decoder.decode_beams(items, **decoder_kwargs)[0][0]\n        else:\n            skip_special_tokens = self.type != \"ctc\"\n            tokens = items\n            text"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/pipelines/automatic_speech_recognition.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/configuration_wav2vec2.py",
 "old": "        return functools.reduce(operator.mul, self.conv_stride, 1)",
 "new": "        ratio = functools.reduce(operator.mul, self.conv_stride, 1)\n        if self.add_adapter:\n            ratio *= self.adapter_stride**self.num_adapter_layers\n        return ratio"
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/models/wav2vec2/configuration_wav2vec2.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/models/wavlm/configuration_wavlm.py",
 "old": "        return functools.reduce(operator.mul, self.conv_stride, 1)",
 "new": "        ratio = functools.reduce(operator.mul, self.conv_stride, 1)\n        if self.add_adapter:\n            ratio *= self.adapter_stride**self.num_adapter_layers\n        return ratio"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/models/wavlm/configuration_wavlm.py (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; black --version; black -l 119 tests/pipelines/test_pipelines_automatic_speech_recognition.py --check; flake8 src/transformers/pipelines/automatic_speech_recognition.py tests/pipelines/test_pipelines_automatic_speech_recognition.py\nRUN_PIPELINE_TESTS=1 python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py 2>&1 | grep -E \"^(E  .*(Assert|OSErr|Diff|Runtime)|FAILED|[0-9]+ )|passed\" | cut -c1-200\npython -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py tests/wav2vec2/test_modeling_wav2vec2.py tests/wavlm 2>&1 | tail -8\ngit stash list; git show HEAD:tests/pipelines/test_pipelines_automatic_speech_recognition.py > tests/pipelines/test_tmp_orig.py; python -m pytest -q tests/pipelines/test_tmp_orig.py 2>&1 | tail -3; rm tests/pipelines/test_tmp_orig.py; git diff src; git status --short",
 "timeout_s": 1500
}
~~~

**Result 21**

~~~
exit code 0, 138.0s
black, 22.12.0 (compiled: yes)
Python (CPython) 3.10.18
would reformat tests/pipelines/test_pipelines_automatic_speech_recognition.py

Oh no! 💥 💔 💥
1 file would be reformatted.
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load feature extractor for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load feature extractor for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load config for 'hf-internal-testing/tiny-random-wav2vec2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory wi
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           RuntimeError: Instantiating a pipeline without a task set raised an error: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/hf-internal-test
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load config for 'hf-internal-testing/tiny-random-wav2vec2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory wi
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load config for 'facebook/s2t-small-mustc-en-fr-st'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load config for 'hf-internal-testing/tiny-random-speech-encoder-decoder'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a loca
        # etag is None == we don't have a connection or we passed local_files_only.
E           OSError: Can't load config for 'hf-internal-testing/tiny-random-wav2vec2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory wi
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           RuntimeError: Instantiating a pipeline without a task set raised an error: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/models/hf-internal-test
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
                Note that the `tqdm_class` is not passed to each individual download.
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
                Note that the `tqdm_class` is not passed to each individual download.
E                   AssertionError: Lists differ: [('do[424 chars]'zu', 7.42, 7.48), ('gutt', 7.54, 7.66)] != [('do[424 chars]'zu', 7.42, 7.48), ('gutt', 7.54, 7.66), ('kommen', 7.74, 8.0)]
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast_with_lm
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_return_timestamps_ctc_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt_seq2seq
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_lm_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_local_lm_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_raw_stride
12 failed, 7 passed, 19 skipped, 11 warnings in 8.01s
FAILED tests/wav2vec2/test_modeling_wav2vec2.py::Wav2Vec2UtilsTest::test_sample_negatives
FAILED tests/wav2vec2/test_modeling_wav2vec2.py::Wav2Vec2UtilsTest::test_sample_negatives_with_mask
FAILED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_ctc_train - A...
FAILED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_labels_out_of_vocab
FAILED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_seq_classifier_train
27 failed, 112 passed, 86 skipped, 147 warnings in 59.78s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
3 passed, 30 skipped, 6 warnings in 5.78s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
diff
...[306 characters omitted]...
5,7 @@ class Wav2Vec2Config(PretrainedConfig):

     @property
     def inputs_to_logits_ratio(self):
-        return functools.reduce(operator.mul, self.conv_stride, 1)
+        ratio = functools.reduce(operator.mul, self.conv_stride, 1)
+        if self.add_adapter:
+            ratio *= self.adapter_stride**self.num_adapter_layers
+        return ratio
diff --git a/src/transformers/models/wavlm/configuration_wavlm.py b/src/transformers/models/wavlm/configuration_wavlm.py
index 1a44fc10d..aa5203b33 100644
--- a/src/transformers/models/wavlm/configuration_wavlm.py
+++ b/src/transformers/models/wavlm/configuration_wavlm.py
@@ -336,4 +336,7 @@ class WavLMConfig(PretrainedConfig):

     @property
     def inputs_to_logits_ratio(self):
-        return functools.reduce(operator.mul, self.conv_stride, 1)
+        ratio = functools.reduce(operator.mul, self.conv_stride, 1)
+        if self.add_adapter:
+            ratio *= self.adapter_stride**self.num_adapter_layers
+        return ratio
diff --git a/src/transformers/pipelines/automatic_speech_recognition.py b/src/transformers/pipelines/automatic_speech_recognition.py
index 3552a23ce..150868e9a 100644
--- a/src/transformers/pipelines/automatic_speech_recognition.py
+++ b/src/transformers/pipelines/automatic_speech_recognition.py
@@ -31,31 +31,23 @@ if is_torch_available():
     from ..models.auto.modeling_auto import MODEL_FOR_CTC_MAPPING, MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING


-def rescale_stride(tokens_or_logits, stride):
+def rescale_stride(stride, ratio):
     """
-    Rescales the stride values from audio space to tokens/logits space.
+    Rescales the stride values from audio space to tokens/logits space. `ratio` is the number of tokens/logits per
+    audio sample.

-    (160_000, 16_000, 16_000) -> (2000, 200, 200) for instance.
+    (160_000, 16_000, 16_000) -> (500, 50, 50) for instance with a ratio of 1 / 320.
     """
-    # Shape is [B, SEQ] for tokens
-    # [B, SEQ, V] for logits
-
-    max_token_n = tokens_or_logits.shape[1]
-    max_input_n = max(input_n for input_n, _, _ in stride)
-    ratio = max_token_n / max_input_n
-    new_strides = []
-    for input_n, left, right in stride:
-        token_n = int(round(input_n * ratio))
-        left = int(round(left / input_n * token_n))
-        right = int(round(right / input_n * token_n))
-        new_stride = (token_n, left, right)
-        new_strides.append(new_stride)
-
-    return new_strides
+    return [tuple(int(round(n * ratio)) for n in chunk_stride) for chunk_stride in stride]


 def apply_stride(tokens, stride):
-    new_stride = rescale_stride(tokens, stride)
+    """
+    Overwrites, in place, the strided tokens with their closest kept neighbour. This preserves the decoded CTC text but
+    not the position of the tokens, so the pipeline doesn't use it: it removes the strided tokens in `postprocess`.
+    """
+    ratio = tokens.shape[1] / max(input_n for input_n, _, _ in stride)
+    new_stride = rescale_stride(stride, ratio)
     for i, (input_n, left, right) in enumerate(new_stride):
         left_token = left
         right_token = input_n - right
@@ -245,18 +237,22 @@ class AutomaticSpeechRecognitionPipeline(ChunkPipeline):
             if stride_length_s is None:
                 stride_length_s = chunk_length_s / 6

-            chunk_len = int(round(chunk_length_s * self.feature_extractor.sampling_rate))
+            if self.type not in {"ctc", "ctc_with_lm"}:
+                raise ValueError(
+                    "`chunk_length_s` is only valid for CTC models, use other chunking options for other models"
+                )

             if isinstance(stride_length_s, (int, float)):
                 stride_length_s = [stride_length_s, stride_length_s]

-            stride_left = int(round(stride_length_s[0] * self.feature_extractor.sampling_rate))
-            stride_right = int(round(stride_length_s[1] * self.feature_extractor.sampling_rate))
+            # Chunks and strides need to contain a whole number of logits, otherwise
+            # the logits of consecutive chunks are not aligned with each other.
+            align_to = self.model.config.inputs_to_logits_ratio
+            sampling_rate = self.feature_extractor.sampling_rate
+            chunk_len = int(round(chunk_length_s * sampling_rate / align_to)) * align_to
+            stride_left = int(round(stride_length_s[0] * sampling_rate / align_to)) * align_to
+            stride_right = int(round(stride_length_s[1] * sampling_rate / align_to)) * align_to

-            if self.type not in {"ctc", "ctc_with_lm"}:
-                raise ValueError(
-                    "`chunk_length_s` is only valid for CTC models, use other chunking options for other models"
-                )
             if chunk_len < stride_left + stride_right:
                 raise ValueError("Chunk length must be superior to stride length")

@@ -300,35 +296,26 @@ class AutomaticSpeechRecognitionPipeline(ChunkPipeline):
                 attention_mask=attention_mask,
             )
             out = {"tokens": tokens}
-        elif self.type == "ctc_with_lm":
+        elif self.type in {"ctc", "ctc_with_lm"}:
             stride = model_inputs.pop("stride", None)
+            # Consume values so we can let extra information flow freely through
+            # the pipeline (important for `partial` in microphone)
             input_values = model_inputs.pop("input_values")
             attention_mask = model_inputs.pop("attention_mask", None)
             outputs = self.model(input_values=input_values, attention_mask=attention_mask)
-            logits = outputs.logits
-            out = {"logits": logits}
+            if self.type == "ctc_with_lm":
+                out = {"logits": outputs.logits}
+            else:
+                out = {"tokens": outputs.logits.argmax(dim=-1)}
             if stride is not None:
                 # Send stride to `postprocess`.
                 # it needs to be handled there where
                 # the pieces are to be concatenated.
+                ratio = 1 / self.model.config.inputs_to_logits_ratio
                 if isinstance(stride, tuple):
-                    out["stride"] = rescale_stride(logits, [stride])[0]
+                    out["stride"] = rescale_stride([stride], ratio)[0]
                 else:
-                    out["stride"] = rescale_stride(logits, stride)
-        elif self.type == "ctc":
-            stride = model_inputs.pop("stride", None)
-            # Consume values so we can let extra information flow freely through
-            # the pipeline (important for `partial` in microphone)
-            input_values = model_inputs.pop("input_values")
-            attention_mask = model_inputs.pop("attention_mask", None)
-            outputs = self.model(input_values=input_values, attention_mask=attention_mask)
-            tokens = outputs.logits.argmax(dim=-1)
-            if stride is not None:
-                if isinstance(stride, tuple):
-                    stride = [stride]
-
-                apply_stride(tokens, stride)
-            out = {"tokens": tokens}
+                    out["stride"] = rescale_stride(stride, ratio)
         else:
             logger.warning("This is an unknown class, treating it as CTC.")
             outputs = self.model(**model_inputs)
@@ -345,29 +332,30 @@ class AutomaticSpeechRecognitionPipeline(ChunkPipeline):
         if return_timestamps and self.type != "ctc":
             raise ValueError("We cannot return_timestamps yet on non-ctc models !")

+        final_items = []
+        key = "logits" if self.type == "ctc_with_lm" else "tokens"
+        for outputs in model_outputs:
+            items = outputs[key].numpy()
+            stride = outputs.pop("stride", None)
+            if stride is not None:
+                total_n, left, right = stride
+                # Total_n might be < items.shape[1]
+                # because of padding, that's why
+                # we need to reconstruct this information
+                # This won't work with left padding (which doesn't exist right now)
+                right_n = total_n - right
+                items = items[:, left:right_n]
+            final_items.append(items)
+        items = np.concatenate(final_items, axis=1)
+        items = items.squeeze(0)
+
         if self.type == "ctc_with_lm":
-            final_logits = []
-            for outputs in model_outputs:
-                logits = outputs["logits"].numpy()
-                stride = outputs.pop("stride", None)
-                if stride is not None:
-                    total_n, left, right = stride
-                    # Total_n might be < logits.shape[1]
-                    # because of padding, that's why
-                    # we need to reconstruct this information
-                    # This won't work with left padding (which doesn't exist right now)
-                    right_n = total_n - right
-                    logits = logits[:, left:right_n]
-                final_logits.append(logits)
             if decoder_kwargs is None:
                 decoder_kwargs = {}
-            logits = np.concatenate(final_logits, axis=1)
-            logits = logits.squeeze(0)
-            text = self.decoder.decode_beams(logits, **decoder_kwargs)[0][0]
+            text = self.decoder.decode_beams(items, **decoder_kwargs)[0][0]
         else:
             skip_special_tokens = self.type != "ctc"
-            tokens = np.concatenate([outputs["tokens"].numpy() for outputs in model_outputs], axis=-1)
-            tokens = tokens.squeeze(0)
+            tokens = items
             text = self.tokenizer.decode(tokens, skip_special_tokens=skip_special_tokens)

             if return_timestamps:
 M src/transformers/models/wav2vec2/configuration_wav2vec2.py
 M src/transformers/models/wavlm/configuration_wavlm.py
 M src/transformers/pipelines/automatic_speech_recognition.py
 M tests/pipelines/test_pipelines_automatic_speech_recognition.py

~~~

**Solver note**

~~~
Two cases still fail: the missing "kommen" points at chunk_iter, where a chunk cut short by the audio's end drops its right stride and skips some audio. I'm checking that along with the raw-stride failure next.


~~~

#### 22. bash

~~~
cd /testbed; cat > /tmp/cov.py <<'E'
import torch
from transformers import Wav2Vec2FeatureExtractor
from transformers.pipelines.automatic_speech_recognition import chunk_iter
fe=Wav2Vec2FeatureExtractor(do_normalize=False)
bad=0;n=0
for N in range(1,130):
  for c,l,r in [(100,20,10),(80,20,10),(90,20,0),(30,5,5),(50,0,0),(50,0,10),(30,14,15)]:
    kept=[];outs=list(chunk_iter(torch.arange(N).float(),fe,c,l,r))
    for o in outs:
      t,a,b=o["stride"]; kept+=o["input_values"][0][a:t-b].tolist()
    n+=1; ok = kept==list(range(N)) and [o["is_last"] for o in outs]==[False]*(len(outs)-1)+[True]
    if not ok:
      bad+=1
      if bad<4: print(N,c,l,r,[o["stride"] for o in outs],[o["is_last"] for o in outs])
print(bad,n)
E
python /tmp/cov.py 2>&1 | tail -5
RUN_PIPELINE_TESTS=1 python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py -k "raw_stride or test_chunking" 2>&1 | grep -B30 -A3 "Error" | grep -A25 "test_raw_stride\|kwargs = \|chunk_length_s *=" | tail -50
~~~

**Result 22**

~~~
exit code 0, 56.9s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2 30 14 15 [(2, 0, 15)] [False]
3 30 14 15 [(3, 0, 15)] [False]
4 30 14 15 [(4, 0, 15)] [False]
316 903
                    output = speech_recognizer(audio, return_timestamps="word", **kwargs)
>                   self.assertEqual(self.simplify(output), self.expected_words())
E                   AssertionError: Lists differ: [('do[424 chars]'zu', 7.42, 7.48), ('gutt', 7.54, 7.66)] != [('do[424 chars]'zu', 7.42, 7.48), ('gutt', 7.54, 7.66), ('kommen', 7.74, 8.0)]
E
E                   Second list contains 1 additional elements.
E                   First extra element 20:
E                   ('kommen', 7.74, 8.0)
E
E                     [('dofir', 0.24, 0.44),
E                      ('hu', 0.46, 0.5),
E                      ('mer', 0.56, 0.64),
E                      ('och', 0.68, 0.78),
E                      ('relativ', 0.84, 1.2),
E                      ('kuerzfristeg', 1.26, 1.88),
E                      ('en', 2.56, 2.62),
E                      ('zousazbudget', 2.68, 3.4),
E                      ('vu', 3.44, 3.5),
E                      ('<unk>', 3.6, 3.64),
E                      ('milliounen', 3.84, 4.14),
E                      ('euro', 4.18, 4.34),
E                      ('deblokéiert', 4.42, 4.98),
--
____________________ ChunkingTimestampsTest.test_raw_stride ____________________

self = <tests.pipelines.test_pipelines_automatic_speech_recognition.ChunkingTimestampsTest testMethod=test_raw_stride>
--
src/transformers/pipelines/base.py:1027: in __call__
    return self.run_single(inputs, preprocess_params, forward_params, postprocess_params)
src/transformers/pipelines/base.py:1051: in run_single
    outputs = self.postprocess(all_outputs, **postprocess_params)
src/transformers/pipelines/automatic_speech_recognition.py:359: in postprocess
    text = self.tokenizer.decode(tokens, skip_special_tokens=skip_special_tokens)
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:575: in decode
    return self._decode(
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:380: in _decode
    string_output = self.convert_tokens_to_string(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = PreTrainedTokenizer(name_or_path='', vocab_size=32, model_max_len=1000000000000000019884624838656, is_fast=False, padd...ion_side='right', special_tokens={'bos_token': '<s>', 'eos_token': '</s>', 'unk_token': '<unk>', 'pad_token': '<pad>'})
tokens = [], group_tokens = True, spaces_between_special_tokens = False
output_char_offsets = False, output_word_offsets = False

    def convert_tokens_to_string(
        self,
        tokens: List[str],
        group_tokens: bool = True,
        spaces_between_special_tokens: bool = False,
        output_char_offsets: bool = False,
        output_word_offsets: bool = False,
    ) -> Dict[str, Union[str, float]]:

~~~

**Solver note**

~~~
`chunk_iter` leaves gaps in 316 of 903 length/stride combinations, and the CTC tokenizer crashes on an empty sequence that the strides can now produce. I'm fixing both next.


~~~

#### 23. bash

~~~
cd /testbed; sed -n 246,352p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; grep -rn "in groupby\|groupby(" src/transformers --include=*.py; grep -n "def convert_tokens_to_string" -A45 src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py; grep -n "def test_\|get_tokenizer(" tests/wav2vec2/test_tokenization_wav2vec2.py tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py | grep -i "offset\|decode"
~~~

**Result 23**

~~~
exit code 0, 1.3s
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(
        self,
        tokens: List[str],
        group_tokens: bool = True,
        spaces_between_special_tokens: bool = False,
        output_char_offsets: bool = False,
        output_word_offsets: bool = False,
    ) -> Dict[str, Union[str, float]]:
        """
        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
        """
        # group same tokens into non-repeating tokens in CTC style decoding
        if group_tokens:
            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
        else:
            chars = tokens
            char_repetitions = len(tokens) * [1]

        # filter self.pad_token which is used as CTC-blank token
        processed_chars = list(filter(lambda char: char != self.pad_token, chars))

        # replace delimiter token
        processed_chars = [
            self.replace_word_delimiter_char if char == self.word_delimiter_token else char for char in processed_chars
        ]

        # retrieve offsets
        char_offsets = word_offsets = None
        if output_char_offsets or output_word_offsets:
            char_offsets = self._compute_offsets(char_repetitions, chars, self.pad_token)

            if len(char_offsets) != len(processed_chars):
                raise ValueError(
                    f"`char_offsets`: {char_offsets} and `processed_tokens`: {processed_chars}"
                    " have to be of the same length, but are: "
                    f"`len(offsets)`: {len(char_offsets)} and `len(processed_tokens)`:"
                    f" {len(processed_chars)}"
                )

            # set tokens to correct processed token
            for i, char in enumerate(processed_chars):
                char_offsets[i]["char"] = char

            # retrieve word offsets from character offsets
            word_offsets = None
            if output_word_offsets:
                word_offsets = self._get_word_offsets(char_offsets, self.replace_word_delimiter_char)

        # join to string
        join_char = " " if spaces_between_special_tokens else ""
        string = join_char.join(processed_chars).strip()

        if self.do_lower_case:
            string = string.lower()

        return {"text": string, "char_offsets": char_offsets, "word_offsets": word_offsets}

    @staticmethod
    def _compute_offsets(
        char_repetitions: List[int], chars: List[str], ctc_token: int
    ) -> List[Dict[str, Union[str, int]]]:
        end_indices = np.asarray(char_repetitions).cumsum()
        start_indices = np.concatenate(([0], end_indices[:-1]))

        offsets = [
            {"char": t, "start_offset": s, "end_offset": e} for t, s, e in zip(chars, start_indices, end_indices)
        ]

        # filter out CTC token
        offsets = list(filter(lambda offsets: offsets["char"] != ctc_token, offsets))
        return offsets

    @staticmethod
    def _get_word_offsets(
        offsets: Dict[str, Union[str, float]], word_delimiter_char: str = " "
    ) -> Dict[str, Union[str, float]]:
        word_offsets = []
        final_offset_idx = len(offsets) - 1

        for i, offset in enumerate(offsets):
            # define previous, next and current char
            char = offset["char"]
            prev_char = offsets[i - 1]["char"] if i > 0 else None
            next_char = offsets[i + 1]["char"] if i < final_offset_idx else None

            # derive whether word begins, ends and whether current char is in word
            word_begin = (i == 0 and char != word_delimiter_char) or (prev_char == word_delimiter_char)
            word_end = (i == final_offset_idx and char != word_delimiter_char) or (next_char == word_delimiter_char)
            char_is_in_word = char != word_delimiter_char

            if word_begin:
                word_offset = {"word": "", "start_offset": offset["start_offset"]}

            if word_end:
                word_offset["end_offset"] = offset["end_offset"]
                word_offsets.append(word_offset)

            if char_is_in_word:
                word_offset["word"] += offset["char"]

        return word_offsets

    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:263:            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:859:        grouped_tokens = [token_group[0] for token_group in groupby(tokens)]
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:331:            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
318:    def convert_tokens_to_string(
319-        self,
320-        tokens: List[str],
321-        group_tokens: bool = True,
322-        spaces_between_special_tokens: bool = False,
323-        filter_word_delimiter_token: bool = True,
324-        output_char_offsets: bool = False,
325-    ) -> str:
326-        """
327-        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
328-        """
329-        # group same tokens into non-repeating tokens in CTC style decoding
330-        if group_tokens:
331-            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
332-        else:
333-            chars = tokens
334-            char_repetitions = len(tokens) * [1]
335-
336-        # filter self.pad_token which is used as CTC-blank token
337-        processed_chars = list(filter(lambda char: char != self.pad_token, chars))
338-
339-        # also filter self.word_delimiter_token if not not
340-        if filter_word_delimiter_token and self.word_delimiter_token is not None:
341-            processed_chars = list(filter(lambda token: token != self.word_delimiter_token, processed_chars))
342-
343-        # retrieve offsets
344-        char_offsets = None
345-        if output_char_offsets:
346-            word_delimiter_token_for_offsets = (
347-                self.word_delimiter_token if filter_word_delimiter_token is True else None
348-            )
349-            char_offsets = self._compute_offsets(
350-                char_repetitions, chars, self.pad_token, word_delimiter_token=word_delimiter_token_for_offsets
351-            )
352-
353-            if len(char_offsets) != len(processed_chars):
354-                raise ValueError(
355-                    f"`char_offsets`: {char_offsets} and `processed_tokens`: {processed_chars}"
356-                    f" have to be of the same length, but are: `len(offsets)`: "
357-                    f"{len(char_offsets)} and `len(processed_tokens)`: {len(processed_chars)}"
358-                )
359-
360-            # set tokens to correct processed token
361-            for i, char in enumerate(processed_chars):
362-                char_offsets[i]["char"] = char
363-
tests/wav2vec2/test_tokenization_wav2vec2.py:75:    def test_tokenizer_decode(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:88:    def test_tokenizer_decode_special(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:119:    def test_tokenizer_decode_added_tokens(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:410:    def test_tokenizer_decode(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:422:    def test_tokenizer_decode_special(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:441:    def test_tokenizer_decode_added_tokens(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:481:    def test_offsets(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:543:    def test_offsets_batch(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:591:    def test_offsets_integration(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:118:    def test_encode_decode(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:127:    def test_decode(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:159:    def test_decode_with_del(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:184:    def test_encode_decode_with_del(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:197:    def test_encode_decode_with_del_filter(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:237:    def test_tokenizer_decode_added_tokens(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:257:    def test_offsets(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:289:    def test_offsets_batch(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:331:    def test_encode_decode_with_spaces(self):

~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/pipelines/automatic_speech_recognition.py",
 "old": "        _stride_left = 0 if i == 0 else stride_left\n        is_last = i + step >= inputs_len\n        _stride_right = 0 if is_last else stride_right\n\n        if chunk.shape[0] > _stride_left:\n            yield {\"is_last\": is_last, \"stride\": (chunk.shape[0], _stride_left, _stride_right), **processed}\n",
 "new": "        _stride_left = 0 if i == 0 else stride_left\n        # A chunk cut by the end of the inputs is the last one: there's no context on its right, so all of\n        # its content needs to be kept. The next chunk would start after what `stride_right` removes.\n        chunk_end = i + chunk_len\n        is_last = chunk_end > inputs_len if stride_right > 0 else chunk_end >= inputs_len\n        _stride_right = 0 if is_last else stride_right\n\n        yield {\"is_last\": is_last, \"stride\": (chunk.shape[0], _stride_left, _stride_right), **processed}\n        if is_last:\n            break\n"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/pipelines/automatic_speech_recognition.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "        if group_tokens:\n            chars, char_repetitions = zip(",
 "new": "        if group_tokens and len(tokens) > 0:\n            chars, char_repetitions = zip("
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py",
 "old": "        if group_tokens:\n            chars, char_repetitions = zip(",
 "new": "        if group_tokens and len(tokens) > 0:\n            chars, char_repetitions = zip("
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/tests/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "    def test_offsets_batch(self):",
 "new": "    def test_decode_empty(self):\n        tokenizer = self.get_tokenizer()\n\n        self.assertEqual(tokenizer.decode([]), \"\")\n        self.assertEqual(tokenizer.batch_decode([[], []]), [\"\", \"\"])\n\n        outputs = tokenizer.decode([], output_char_offsets=True, output_word_offsets=True)\n        self.assertEqual(outputs.text, \"\")\n        self.assertEqual(outputs.char_offsets, [])\n        self.assertEqual(outputs.word_offsets, [])\n\n    def test_offsets_batch(self):"
}
~~~

**Result 27**

~~~
Edited /testbed/tests/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "/testbed/tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py",
 "old": "    def test_offsets_batch(self):",
 "new": "    def test_decode_empty(self):\n        tokenizer = self.get_tokenizer(word_delimiter_token=\"|\")\n\n        self.assertEqual(tokenizer.decode([]), \"\")\n        outputs = tokenizer.decode([], output_char_offsets=True)\n        self.assertEqual(outputs.text, \"\")\n        self.assertEqual(outputs.char_offsets, [])\n\n    def test_offsets_batch(self):"
}
~~~

**Result 28**

~~~
Edited /testbed/tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "/testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py",
 "old": "    def test_raw_stride(self):",
 "new": "    def test_chunk_iterator_keeps_everything(self):\n        feature_extractor = Wav2Vec2FeatureExtractor(do_normalize=False)\n        for chunk_len, left, right in [(100, 20, 10), (80, 20, 10), (90, 20, 0), (30, 5, 5), (50, 0, 0), (50, 0, 10)]:\n            for n in [1, 10, 50, 79, 80, 81, 95, 100, 129]:\n                with self.subTest(chunk_len=chunk_len, left=left, right=right, n=n):\n                    outs = list(chunk_iter(torch.arange(n).float(), feature_extractor, chunk_len, left, right))\n                    kept = []\n                    for out in outs:\n                        total_n, _left, _right = out[\"stride\"]\n                        kept += out[\"input_values\"][0, _left : total_n - _right].tolist()\n                    self.assertEqual(kept, list(range(n)))\n                    self.assertEqual([out[\"is_last\"] for out in outs], [False] * (len(outs) - 1) + [True])\n\n    def test_raw_stride(self):"
}
~~~

**Result 29**

~~~
Edited /testbed/tests/pipelines/test_pipelines_automatic_speech_recognition.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; python /tmp/cov.py 2>&1 | tail -3\n# existing chunk_iter tests with an offline equivalent of the hub feature extractor\ncat > /tmp/ci.py <<'E'\nimport os; os.environ[\"RUN_PIPELINE_TESTS\"]=\"1\"\nimport unittest\nfrom transformers import Wav2Vec2FeatureExtractor\nimport tests.pipelines.test_pipelines_automatic_speech_recognition as t\nclass A:\n    @staticmethod\n    def from_pretrained(*a): return Wav2Vec2FeatureExtractor()\nt.AutoFeatureExtractor=A\ns=unittest.TestSuite(t.AutomaticSpeechRecognitionPipelineTests(n) for n in [\"test_chunk_iterator\",\"test_chunk_iterator_stride\"])\nunittest.TextTestRunner().run(s)\nE\nPYTHONPATH=. python /tmp/ci.py 2>&1 | tail -30\nT=\"tests/pipelines/test_pipelines_automatic_speech_recognition.py tests/wav2vec2 tests/wavlm tests/wav2vec2_phoneme tests/wav2vec2_with_lm\"\nRUN_PIPELINE_TESTS=1 python -m pytest -q $T 2>&1 | grep -E \"^(FAILED|ERROR)| passed\" | sed 's/ - .*//' | sort > /tmp/after\ngit stash -q; RUN_PIPELINE_TESTS=1 python -m pytest -q $T 2>&1 | grep -E \"^(FAILED|ERROR)| passed\" | sed 's/ - .*//'| sort > /tmp/before; git stash pop -q\ndiff /tmp/before /tmp/after; black -l 119 --check src/transformers/pipelines src/transformers/models/wav2vec2* src/transformers/models/wavlm; flake8 src/transformers/pipelines src/transformers/models/wav2vec2*; python utils/check_copies.py; git status --short",
 "timeout_s": 1800
}
~~~

**Result 30**

~~~
exit code 0, 70.7s
2026-12-23 07:37:33.287111: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
0 903
2026-12-23 07:37:48.892953: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:37:49.431520: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
Can't retrieve checkpoint from SpeechEncoderDecoderModel
No model tester class for SpeechEncoderDecoderConfig
No model tester class for Speech2TextConfig
No model tester class for Wav2Vec2Config
No model tester class for UniSpeechSatConfig
No model tester class for UniSpeechConfig
No model tester class for HubertConfig
No model tester class for SEWConfig
No model tester class for SEWDConfig
No model tester class for WavLMConfig
..
----------------------------------------------------------------------
Ran 2 tests in 0.034s

OK
All done! ✨ 🍰 ✨
39 files would be left unchanged.
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:123:16: E721 do not compare types, for exact checks use `is` / `is not`, for instance checks use `isinstance()`
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:179:43: E721 do not compare types, for exact checks use `is` / `is not`, for instance checks use `isinstance()`
 M src/transformers/models/wav2vec2/configuration_wav2vec2.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
 M src/transformers/models/wavlm/configuration_wavlm.py
 M src/transformers/pipelines/automatic_speech_recognition.py
 M tests/pipelines/test_pipelines_automatic_speech_recognition.py
 M tests/wav2vec2/test_tokenization_wav2vec2.py
 M tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py

~~~

**Assistant**

~~~
The before/after diff is empty, and it should at least show my new tests, so that pytest run probably errored out. Checking.
~~~

#### 31. bash

~~~
{
 "command": "cd /testbed; cat /tmp/after | head; ls -d tests/wav2vec2*\nT=\"tests/pipelines/test_pipelines_automatic_speech_recognition.py $(ls -d tests/wav2vec2* tests/wavlm)\"\nexport RUN_PIPELINE_TESTS=1\nrun(){ python -m pytest -q -rA $T 2>&1 | grep -E \"^(FAILED|ERROR|PASSED) |[0-9]+ passed\" | sed 's/ - .*//; s/ in [0-9.]*s.*//' | sort > $1; }\nrun /tmp/after; git stash -q; run /tmp/before; git stash pop -q\ndiff /tmp/before /tmp/after; wc -l /tmp/before /tmp/after; git status --short | wc -l",
 "timeout_s": 1800
}
~~~

**Result 31**

~~~
exit code 0, 28.1s
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
tests/wav2vec2
tests/wav2vec2_phoneme
tests/wav2vec2_with_lm
  1 /tmp/before
  1 /tmp/after
  2 total
8

~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; ls -d tests/wav2vec2* tests/wavlm; python -m pytest -q tests/pipelines/test_pipelines_automatic_speech_recognition.py tests/wav2vec2 2>&1 | grep -E \"Error|error\" | head\nexport RUN_PIPELINE_TESTS=1\nrun(){ : > $1; for f in tests/pipelines/test_pipelines_automatic_speech_recognition.py $(ls tests/wav2vec2*/test_*.py tests/wavlm/test_*.py | grep -v _tf_); do timeout 900 python -m pytest -q -rA $f 2>&1 | grep -E \"^(FAILED|ERROR|PASSED) |[0-9]+ passed\" | sed 's/ - .*//; s/ in [0-9.]*s.*//' >> $1; done; sort -o $1 $1; }\nrun /tmp/after; git stash -q; run /tmp/before; git stash pop -q\ndiff /tmp/before /tmp/after; wc -l /tmp/before /tmp/after; git status --short | wc -l",
 "timeout_s": 3000
}
~~~

**Result 32**

~~~
MCP server "hmig" tool "bash" sent no response or progress for 1800s; aborting. If this server is configured in your MCP settings, set a per-server "timeout" (ms) to allow longer silent runs for just this server; otherwise set CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT (ms) globally (0 disables).
~~~

**Assistant**

~~~
That call hung, possibly partway through the stash, so I'm checking the working tree first.
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; git stash list; git status --short; ps aux | grep -E \"pytest|bash -c|timeout\" | grep -v grep | cut -c1-160; wc -l /tmp/before /tmp/after; tail -5 /tmp/after",
 "timeout_s": 30
}
~~~

**Result 33**

~~~
exit code 0, 0.6s
stash@{0}: WIP on _current: 84eaa6acf Add TFConvNextModel (#15750)
/usr/bin/bash: line 1: ps: command not found
  328 /tmp/before
  387 /tmp/after
  715 total
PASSED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_tie_model_weights
PASSED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_torch_fx
PASSED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_torch_fx_output_loss
PASSED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_training
PASSED tests/wavlm/test_modeling_wavlm.py::WavLMModelTest::test_training_gradient_checkpointing

~~~

**Assistant**

~~~
My changes are still in the stash. Before popping it, I need to know whether the old command is still alive, since it would pop the stash itself.
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; for p in /proc/[0-9]*; do c=$(tr '\\0' ' ' < $p/cmdline 2>/dev/null | cut -c1-170); [ -n \"$c\" ] && echo \"${p#/proc/} $c\"; done; ls -la --time-sort /tmp/before /tmp/after 2>/dev/null || ls -lat /tmp/before /tmp/after; date; tail -3 /tmp/before",
 "timeout_s": 30
}
~~~

**Result 34**

~~~
exit code 0, 0.9s
1 /bin/bash -c while :; do sleep 3600; done
13 /usr/bin/sleep 3600
3406 /usr/bin/timeout -k 5 50 bash -c
limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$
watch() {
  local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid
  descendants() {  # every process of the command, without this watcher
    local s line rest parent grew=1; all=" $$ "
    while [ $grew = 1 ]; do
      grew=0
      for s in /proc/[0-9]*/stat; do
        read -r line < "$s" || continue
        pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}
        [ "$pid" = "$me" ] && continue
        case "$all" in *" $pid "*) continue ;; esac
        case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac
      done
    done
    all=${all#" $$ "}
  }
  programs() {  # those that are neither shells nor filters; everything when there are only such
    local name; list=; descendants
    for pid in $all; do
      read -r name < "/proc/$pid/comm" || continue
      case "$name" in
        bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;
        *) list="$list $pid" ;;
      esac
    done
    [ -n "$list" ] || list=$all
  }
  while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do
    if [ $((SECONDS - start)) -ge "$limit" ]; then
      echo limit >> "$note"; programs; kill -TERM $list; sleep 2
      descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return
    fi
    now=
    while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat
    [ -n "$now" ] || continue
    used[n]=$now; n=$((n + 1))
    if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%
      echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0
    fi
  done
}
watch > /dev/null 2>&1 < /dev/null &
watcher=$!
exec 3>&2 2> /dev/null  # bash's own "Terminated" lines
bash -c "$3" 2>&3 3>&-; code=$?
kill $watcher
[ -s "$note" ] || exit $code
read -r why < "$note"; rm -f "$note"
if [ "$why" = idle ]; then
  echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done a
else
  echo; echo "[harness] Stopped at the time limit of $limit s."
fi
exit 124
 hmig 30 60 cd /testbed; for p in /proc/[0-9]*; do c=$(tr '\0' ' ' < $p/cmdline 2>/dev/null | cut -c1-170); [ -n "$c" ] && echo "${p#/proc/} $c"; done; ls -la --time-sort
3412 /usr/bin/bash -c
limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$
watch() {
  local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid
  descendants() {  # every process of the command, without this watcher
    local s line rest parent grew=1; all=" $$ "
    while [ $grew = 1 ]; do
      grew=0
      for s in /proc/[0-9]*/stat; do
        read -r line < "$s" || continue
        pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}
        [ "$pid" = "$me" ] && continue
        case "$all" in *" $pid "*) continue ;; esac
        case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac
      done
    done
    all=${all#" $$ "}
  }
  programs() {  # those that are neither shells nor filters; everything when there are only such
    local name; list=; descendants
    for pid in $all; do
      read -r name < "/proc/$pid/comm" || continue
      case "$name" in
        bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;
        *) list="$list $pid" ;;
      esac
    done
    [ -n "$list" ] || list=$all
  }
  while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do
    if [ $((SECONDS - start)) -ge "$limit" ]; then
      echo limit >> "$note"; programs; kill -TERM $list; sleep 2
      descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return
    fi
    now=
    while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat
    [ -n "$now" ] || continue
    used[n]=$now; n=$((n + 1))
    if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%
      echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0
    fi
  done
}
watch > /dev/null 2>&1 < /dev/null &
watcher=$!
exec 3>&2 2> /dev/null  # bash's own "Terminated" lines
bash -c "$3" 2>&3 3>&-; code=$?
kill $watcher
[ -s "$note" ] || exit $code
read -r why < "$note"; rm -f "$note"
if [ "$why" = idle ]; then
  echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done a
else
  echo; echo "[harness] Stopped at the time limit of $limit s."
fi
exit 124
 hmig 30 60 cd /testbed; for p in /proc/[0-9]*; do c=$(tr '\0' ' ' < $p/cmdline 2>/dev/null | cut -c1-170); [ -n "$c" ] && echo "${p#/proc/} $c"; done; ls -la --time-sort
3413 /usr/bin/bash -c
limit=$1 idle=$2 note=/tmp/.hmig_stopped_$$
watch() {
  local me=$BASHPID start=$SECONDS used=() n=0 all list left now k v pid
  descendants() {  # every process of the command, without this watcher
    local s line rest parent grew=1; all=" $$ "
    while [ $grew = 1 ]; do
      grew=0
      for s in /proc/[0-9]*/stat; do
        read -r line < "$s" || continue
        pid=${line%% *} rest=${line##*) }; rest=${rest#* } parent=${rest%% *}
        [ "$pid" = "$me" ] && continue
        case "$all" in *" $pid "*) continue ;; esac
        case "$all" in *" $parent "*) all="$all$pid "; grew=1 ;; esac
      done
    done
    all=${all#" $$ "}
  }
  programs() {  # those that are neither shells nor filters; everything when there are only such
    local name; list=; descendants
    for pid in $all; do
      read -r name < "/proc/$pid/comm" || continue
      case "$name" in
        bash|sh|dash|timeout|time|tail|head|grep|egrep|sed|awk|gawk|mawk|cat|tee|sort|uniq|wc|cut|tr|xargs) ;;
        *) list="$list $pid" ;;
      esac
    done
    [ -n "$list" ] || list=$all
  }
  while left=$((limit - SECONDS + start)); sleep $((left > 5 ? 5 : left > 0 ? left : 1)); do
    if [ $((SECONDS - start)) -ge "$limit" ]; then
      echo limit >> "$note"; programs; kill -TERM $list; sleep 2
      descendants; kill -TERM $all; sleep 3; descendants; kill -KILL $all; return
    fi
    now=
    while read -r k v; do [ "$k" = usage_usec ] && now=$v && break; done < /sys/fs/cgroup/cpu.stat
    [ -n "$now" ] || continue
    used[n]=$now; n=$((n + 1))
    if [ $((n * 5)) -gt "$idle" ] && [ $((now - used[n - 1 - idle / 5])) -lt $((idle * 10000)) ]; then  # under 1%
      echo idle >> "$note"; programs; kill -TERM $list; sleep 2; kill -KILL $list; used=() n=0
    fi
  done
}
watch > /dev/null 2>&1 < /dev/null &
watcher=$!
exec 3>&2 2> /dev/null  # bash's own "Terminated" lines
bash -c "$3" 2>&3 3>&-; code=$?
kill $watcher
[ -s "$note" ] || exit $code
read -r why < "$note"; rm -f "$note"
if [ "$why" = idle ]; then
  echo; echo "[harness] Stopped a program that had gone idle: for $idle s it neither ended nor used the processor. If the output above looks complete, the work was done a
else
  echo; echo "[harness] Stopped at the time limit of $limit s."
fi
exit 124
 hmig 30 60 cd /testbed; for p in /proc/[0-9]*; do c=$(tr '\0' ' ' < $p/cmdline 2>/dev/null | cut -c1-170); [ -n "$c" ] && echo "${p#/proc/} $c"; done; ls -la --time-sort
3414 /usr/bin/bash -c cd /testbed; for p in /proc/[0-9]*; do c=$(tr '\0' ' ' < $p/cmdline 2>/dev/null | cut -c1-170); [ -n "$c" ] && echo "${p#/proc/} $c"; done; ls -la --time
3415 /usr/bin/sleep 5
-rw-r--r-- 1 root root 36279 Dec 23 08:09 /tmp/before
-rw-r--r-- 1 root root 42023 Dec 23 07:56 /tmp/after
Wed Dec 23 08:09:32 UTC 2026
FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_tokenizer_add_new_tokens
FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_tokenizer_decode_added_tokens
32 failed, 53 passed, 8 skipped, 7 warnings

~~~

**Assistant**

~~~
The old command is gone, so it's safe to restore my changes. The remaining baseline file is wavlm, which I'll run from a separate worktree so I don't stash again.
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed; git stash pop -q; git stash list; git status --short; git diff --stat\nrm -rf /tmp/base; git worktree add -q /tmp/base HEAD && cd /tmp/base && PYTHONPATH=/tmp/base/src RUN_PIPELINE_TESTS=1 timeout 500 python -m pytest -q -rA tests/wavlm/test_modeling_wavlm.py 2>&1 | grep -E \"^(FAILED|ERROR|PASSED) |[0-9]+ passed\" | sed 's/ - .*//; s/ in [0-9.]*s.*//' > /tmp/before_wavlm\ncd /testbed; git worktree remove --force /tmp/base; git worktree list\ncat /tmp/before /tmp/before_wavlm | sort -u > /tmp/b; sort -u /tmp/after > /tmp/a; diff /tmp/b /tmp/a",
 "timeout_s": 700
}
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; RUN_PIPELINE_TESTS=1 timeout 200 python -m pytest -q -rA tests/pipelines/test_pipelines_automatic_speech_recognition.py 2>&1 | grep -E \"^(PASSED|FAILED)\" | cut -c1-230; git show HEAD:tests/pipelines/test_pipelines_automatic_speech_recognition.py > tests/pipelines/test_tmp_orig.py; timeout 200 python -m pytest -q tests/pipelines/test_tmp_orig.py 2>&1 | tail -2; rm tests/pipelines/test_tmp_orig.py; black -q -l 119 tests/pipelines/test_pipelines_automatic_speech_recognition.py; git status --short",
 "timeout_s": 500
}
~~~

**Result 35**

~~~
exit code 1, 61.1s
 M src/transformers/models/wav2vec2/configuration_wav2vec2.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
 M src/transformers/models/wavlm/configuration_wavlm.py
 M src/transformers/pipelines/automatic_speech_recognition.py
 M tests/pipelines/test_pipelines_automatic_speech_recognition.py
 M tests/wav2vec2/test_tokenization_wav2vec2.py
 M tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py
 .../models/wav2vec2/configuration_wav2vec2.py      |   5 +-
 .../models/wav2vec2/tokenization_wav2vec2.py       |   2 +-
 .../tokenization_wav2vec2_phoneme.py               |   2 +-
 .../models/wavlm/configuration_wavlm.py            |   5 +-
 .../pipelines/automatic_speech_recognition.py      | 124 ++++++-------
 .../test_pipelines_automatic_speech_recognition.py | 200 ++++++++++++++++++++-
 tests/wav2vec2/test_tokenization_wav2vec2.py       |  11 ++
 .../test_tokenization_wav2vec2_phoneme.py          |   8 +
 8 files changed, 284 insertions(+), 73 deletions(-)
/testbed  84eaa6acf [_current]
1,2c1,2
< 10 failed, 4 passed, 19 skipped, 6 warnings
< 13 failed, 81 passed, 5 skipped, 15 warnings
---
> 10 failed, 10 passed, 19 skipped, 11 warnings
> 13 failed, 82 passed, 5 skipped, 15 warnings
5c5
< 32 failed, 53 passed, 8 skipped, 7 warnings
---
> 32 failed, 54 passed, 8 skipped, 7 warnings
106a107,118
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_batch
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_download_ignores_files
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_local_files
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_with_params
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_decoder_with_params_of_lm
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_feature_extractor
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_load_decoder_tokenizer_mismatch_content
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_processor_from_auto_processor
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_save_load_pretrained_additional_features
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_save_load_pretrained_default
> FAILED tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py::Wav2Vec2ProcessorWithLMTest::test_tokenizer
114a127,132
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunk_iterator_keeps_everything
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_adapter
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_lm
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_no_chunking
> PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_raw_stride
217a236
> PASSED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_decode_empty
291a311
> PASSED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_decode_empty

~~~

**Result 36**

~~~
exit code 0, 63.2s
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_torch_small_no_tokenizer_files
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunk_iterator_keeps_everything
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_adapter
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_chunking_with_lm
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_no_chunking
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ChunkingTimestampsTest::test_raw_stride
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ApplyStrideTest::test_apply_stride
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ApplyStrideTest::test_apply_stride_real_stride
PASSED tests/pipelines/test_pipelines_automatic_speech_recognition.py::ApplyStrideTest::test_apply_stride_with_padding
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunk_iterator_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_chunking_fast_with_lm
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_return_timestamps_ctc_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_small_model_pt_seq2seq
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_stride
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_lm_fast
FAILED tests/pipelines/test_pipelines_automatic_speech_recognition.py::AutomaticSpeechRecognitionPipelineTests::test_with_local_lm_fast
3 passed, 30 skipped, 6 warnings in 3.55s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
 M src/transformers/models/wav2vec2/configuration_wav2vec2.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
 M src/transformers/models/wavlm/configuration_wavlm.py
 M src/transformers/pipelines/automatic_speech_recognition.py
 M tests/pipelines/test_pipelines_automatic_speech_recognition.py
 M tests/wav2vec2/test_tokenization_wav2vec2.py
 M tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py

~~~

**Assistant**

~~~
There are no regressions in the files I could compare. The baseline run hung before reaching `wav2vec2_with_lm`, so I'm checking why those 12 tests fail.
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; timeout 250 python -m pytest -q -x --maxfail=3 tests/wav2vec2_with_lm 2>&1 | grep -E \"^E  \" | cut -c1-250 | sort | uniq -c | head; grep -n \"HF_\\|hub\\|BeamSearchDecoderCTC.load\" tests/wav2vec2_with_lm/test_processor_wav2vec2_with_lm.py | head",
 "timeout_s": 280
}
~~~

**Result 37**

~~~
exit code 0, 31.0s
      1 E                       FileNotFoundError: Cannot find the requested files in the cached path and outgoing traffic has been disabled. To enable model look-ups and downloads online, set 'local_files_only' to False.
      2 E                   huggingface_hub.errors.LocalEntryNotFoundError: Cannot find an appropriate cached snapshot folder for the specified revision on the local disk and outgoing traffic has been disabled. To enable repo look-ups and downloads online, s
      1 E           OSError: Can't load feature extractor for 'hf-internal-testing/processor_with_lm'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf
      2 E       huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/api/models/hf-internal-testing/ngram-beam-search-decoder/revision/main: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment var
35:    from huggingface_hub import snapshot_download
68:        # load decoder from hub
80:        return BeamSearchDecoderCTC.load_from_hf_hub(self.decoder_name, **kwargs)
332:        # test that both decoder form hub and local files in cache are the same

~~~

**Assistant**

~~~
The pipeline's timestamps now match `Wav2Vec2CTCTokenizer.decode()` on unchunked audio, and they no longer run past the end of the signal. I checked this with the issue's own prediction IDs and word offsets, across several chunk, stride and batch sizes, using a stub model because there is no network here.

**What was wrong**, in `automatic_speech_recognition.py`:
- **Strides:** strided tokens were overwritten with their neighbours instead of removed, as the issue says. They are now cut out when the chunks are joined, for both plain CTC and CTC with a language model.
- **Alignment:** cutting alone still drifted, because the stride was scaled by the measured output length, which is slightly short. Chunks and strides are now rounded to whole model frames and scaled by the model's `inputs_to_logits_ratio`.
- **Lost audio at the end:** when the audio ended partway through a chunk, `chunk_iter` could drop a piece of it. In my test this lost the final "kommen".

**Two supporting fixes:**
- The Wav2Vec2 and Wav2Vec2Phoneme tokenizers crashed on empty input, which can now happen if the strides cover everything. They return an empty string instead.
- `inputs_to_logits_ratio` ignored the optional adapter layers in Wav2Vec2 and WavLM, which would have broken chunking for those models.

**Tests:** my new tests pass, and the related test files I compared before and after show no new failures. The tests that download models can't run here, including `wav2vec2_with_lm`, where the errors I looked at were all blocked downloads.

**Please check:**
- **`test_stride` will fail as it stands:** it expects the old duplicated letters. By my reasoning the results should be `""`, `"OB"` and `"XB"`, but I couldn't run it against the real model.
- **Manual `stride` input:** if you pass your own `stride` with raw audio, timestamps now count from the start of the kept part, not the start of the raw input.
- **Zero stride:** with `stride_length_s=0`, timestamps can still drift by about one frame per chunk, because the model outputs one frame fewer for each chunk.
- **`apply_stride`:** the pipeline no longer uses it. I kept it only because existing tests import it.
~~~

Session completed.
