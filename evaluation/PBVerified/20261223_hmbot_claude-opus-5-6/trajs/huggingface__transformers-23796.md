# huggingface__transformers-23796

Local evaluation result: resolved.

Submitted patch SHA-256: `e98363b0b0a1433728dfb2416b7b1e18db8161c4a96b0d3127aec741fed8cb2f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; grep -rn "get_prompt_ids\|prompt_ids" --include=*.py --include=*.md* . | head -60
~~~

#### 2. bash

~~~
cd /testbed && cat tests/models/whisper/test_tokenization_whisper.py; grep -n "add_prefix_space" -r src/transformers/models/whisper src/transformers/pipelines src/transformers/tokenization_utils*.py
~~~

**Result 1**

~~~
exit code 0, 1.4s
de9255de2 Adds AutoProcessor.from_pretrained support for MCTCTProcessor (#23856)
6451ad047 Editing issue with pickle def with lambda function (#23869)
af2aac51f [from_pretrained] imporve the error message when `_no_split_modules` is not defined (#23861)
./src/transformers/models/whisper/modeling_whisper.py:1472:        prompt_ids: Optional[torch.Tensor] = None,
./src/transformers/models/whisper/modeling_whisper.py:1530:            prompt_ids (`torch.Tensor`, *optional*):
./src/transformers/models/whisper/modeling_whisper.py:1531:                Rank-1 tensor of token IDs created by passing text to [`~WhisperProcessor.get_prompt_ids`] that is
./src/transformers/models/whisper/modeling_whisper.py:1594:        if task is not None or language is not None or (forced_decoder_ids is None and prompt_ids is not None):
./src/transformers/models/whisper/modeling_whisper.py:1629:        if prompt_ids is not None:
./src/transformers/models/whisper/modeling_whisper.py:1632:                    "When specifying `prompt_ids`, you cannot also specify `decoder_start_token_id` as it gets overwritten."
./src/transformers/models/whisper/modeling_whisper.py:1634:            prompt_ids = prompt_ids.tolist()
./src/transformers/models/whisper/modeling_whisper.py:1635:            decoder_start_token_id, *text_prompt_ids = prompt_ids
./src/transformers/models/whisper/modeling_whisper.py:1638:            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
./src/transformers/models/whisper/modeling_whisper.py:1646:            kwargs["max_new_tokens"] = non_prompt_max_length + len(text_prompt_ids)
./src/transformers/models/whisper/modeling_whisper.py:1653:                *text_prompt_ids,
./src/transformers/models/whisper/tokenization_whisper_fast.py:474:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_decoder_prompt_ids
./src/transformers/models/whisper/tokenization_whisper_fast.py:475:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
./src/transformers/models/whisper/tokenization_whisper_fast.py:494:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_prompt_ids
./src/transformers/models/whisper/tokenization_whisper_fast.py:495:    def get_prompt_ids(self, text: str, return_tensors="np"):
./src/transformers/models/whisper/tokenization_whisper.py:703:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
./src/transformers/models/whisper/tokenization_whisper.py:722:    def get_prompt_ids(self, text: str, return_tensors="np"):
./src/transformers/models/whisper/processing_whisper.py:45:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
./src/transformers/models/whisper/processing_whisper.py:46:        return self.tokenizer.get_decoder_prompt_ids(task=task, language=language, no_timestamps=no_timestamps)
./src/transformers/models/whisper/processing_whisper.py:96:    def get_prompt_ids(self, text: str, return_tensors="np"):
./src/transformers/models/whisper/processing_whisper.py:97:        return self.tokenizer.get_prompt_ids(text, return_tensors=return_tensors)
./src/transformers/models/mvp/modeling_mvp.py:543:    def forward(self, prompt_ids: torch.Tensor) -> Tuple[torch.Tensor]:
./src/transformers/models/mvp/modeling_mvp.py:544:        prompt = self.prompt_trans(self.prompt_embedding(prompt_ids))
./src/transformers/models/mvp/modeling_mvp.py:921:            prompt_ids = torch.arange(self.prompt_length).to(self.device)
./src/transformers/models/mvp/modeling_mvp.py:922:            self_attn_prompt = self.self_attn_prompt(prompt_ids)
./src/transformers/models/mvp/modeling_mvp.py:1189:            prompt_ids = torch.arange(self.prompt_length).to(self.device)
./src/transformers/models/mvp/modeling_mvp.py:1190:            self_attn_prompt = self.self_attn_prompt(prompt_ids)
./src/transformers/models/mvp/modeling_mvp.py:1191:            cross_attn_prompt = self.cross_attn_prompt(prompt_ids)
./tests/models/whisper/test_modeling_flax_whisper.py:538:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
./tests/models/whisper/test_modeling_flax_whisper.py:555:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="transcribe")
./tests/models/whisper/test_modeling_flax_whisper.py:562:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
./tests/models/whisper/test_modeling_flax_whisper.py:573:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="translate")
./tests/models/whisper/test_tokenization_whisper.py:197:    def test_skip_special_tokens_skips_prompt_ids(self):
./tests/models/whisper/test_processor_whisper.py:138:    def test_get_decoder_prompt_ids(self):
./tests/models/whisper/test_processor_whisper.py:143:        forced_decoder_ids = processor.get_decoder_prompt_ids(task="transcribe", no_timestamps=True)
./tests/models/whisper/test_processor_whisper.py:152:    def test_get_prompt_ids(self):
./tests/models/whisper/test_processor_whisper.py:154:        prompt_ids = processor.get_prompt_ids("Mr. Quilter")
./tests/models/whisper/test_processor_whisper.py:155:        decoded_prompt = processor.tokenizer.decode(prompt_ids)
./tests/models/whisper/test_processor_whisper.py:157:        self.assertListEqual(prompt_ids.tolist(), [50360, 1770, 13, 2264, 346, 353])
./tests/models/whisper/test_processor_whisper.py:160:    def test_empty_get_prompt_ids(self):
./tests/models/whisper/test_processor_whisper.py:162:        prompt_ids = processor.get_prompt_ids("")
./tests/models/whisper/test_processor_whisper.py:163:        decoded_prompt = processor.tokenizer.decode(prompt_ids)
./tests/models/whisper/test_processor_whisper.py:165:        self.assertListEqual(prompt_ids.tolist(), [50360, 220])
./tests/models/whisper/test_processor_whisper.py:168:    def test_get_prompt_ids_with_special_tokens(self):
./tests/models/whisper/test_processor_whisper.py:173:                processor.get_prompt_ids(prompt)
./tests/models/whisper/test_modeling_whisper.py:1016:    def test_generate_with_prompt_ids_and_task_and_language(self):
./tests/models/whisper/test_modeling_whisper.py:1020:        prompt_ids = np.arange(5)
./tests/models/whisper/test_modeling_whisper.py:1028:        output = model.generate(input_features, max_new_tokens=5, task=task, language=language, prompt_ids=prompt_ids)
./tests/models/whisper/test_modeling_whisper.py:1031:            *prompt_ids.tolist(),
./tests/models/whisper/test_modeling_whisper.py:1039:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
./tests/models/whisper/test_modeling_whisper.py:1043:        prompt_ids = np.asarray(range(5))
./tests/models/whisper/test_modeling_whisper.py:1047:            input_features, max_new_tokens=5, forced_decoder_ids=forced_decoder_ids, prompt_ids=prompt_ids
./tests/models/whisper/test_modeling_whisper.py:1051:            *prompt_ids.tolist(),
./tests/models/whisper/test_modeling_whisper.py:1475:    def test_generate_with_prompt_ids(self):
./tests/models/whisper/test_modeling_whisper.py:1483:        prompt_ids = processor.get_prompt_ids("Leighton")
./tests/models/whisper/test_modeling_whisper.py:1484:        output_with_prompt = model.generate(input_features, prompt_ids=prompt_ids)
./tests/models/whisper/test_modeling_whisper.py:1492:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
./tests/models/whisper/test_modeling_whisper.py:1502:        prompt_ids = processor.get_prompt_ids(prompt)
./tests/models/whisper/test_modeling_whisper.py:1504:        output = model.generate(input_features, task=task, language=language, prompt_ids=prompt_ids)
./tests/models/whisper/test_modeling_whisper.py:1511:    def test_generate_with_prompt_ids_and_no_non_prompt_forced_decoder_ids(self):

~~~

#### 3. bash

~~~
cd /testbed && cat src/transformers/models/whisper/tokenization_whisper_fast.py; grep -n "def get_prompt_ids" -B5 -A45 src/transformers/models/whisper/tokenization_whisper.py; grep -n "def prepare_for_tokenization" -A8 src/transformers/models/whisper/tokenization_whisper.py
~~~

**Result 2**

~~~
exit code 0, 0.5s
# Copyright 2022 The HuggingFace Team. All rights reserved.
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

from transformers.models.whisper import WhisperTokenizer, WhisperTokenizerFast
from transformers.models.whisper.tokenization_whisper import _find_longest_common_sequence
from transformers.testing_utils import slow

from ...test_tokenization_common import TokenizerTesterMixin


ES_CODE = 50262
EN_CODE = 50259
END_OF_TRANSCRIPT = 50257
START_OF_TRANSCRIPT = 50258
TRANSLATE = 50358
TRANSCRIBE = 50359
NOTIMESTAMPS = 50363


class WhisperTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = WhisperTokenizer
    rust_tokenizer_class = WhisperTokenizerFast
    test_rust_tokenizer = True
    test_sentencepiece = False
    test_seq2seq = False

    def setUp(self):
        super().setUp()
        tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny")
        tokenizer.pad_token_id = 50256
        tokenizer.pad_token = "<|endoftext|>"
        tokenizer.save_pretrained(self.tmpdirname)

    def test_convert_token_and_id(self):
        """Test ``_convert_token_to_id`` and ``_convert_id_to_token``."""
        token = "Where"
        token_id = 14436

        self.assertEqual(self.get_tokenizer()._convert_token_to_id(token), token_id)
        self.assertEqual(self.get_tokenizer()._convert_id_to_token(token_id), token)

    def test_get_vocab(self):
        vocab_keys = list(self.get_tokenizer().get_vocab().keys())

        self.assertEqual(vocab_keys[0], "!")
        self.assertEqual(vocab_keys[1], '"')
        self.assertEqual(vocab_keys[-1], "<|notimestamps|>")
        self.assertEqual(len(vocab_keys), 50364)

    def test_vocab_size(self):
        self.assertEqual(self.get_tokenizer().vocab_size, 50258)

    def test_full_tokenizer(self):
        tokenizer = WhisperTokenizer.from_pretrained(self.tmpdirname)

        tokens = tokenizer.tokenize("This is a test")
        self.assertListEqual(tokens, ["This", "Ġis", "Ġa", "Ġ", "test"])

        self.assertListEqual(
            tokenizer.convert_tokens_to_ids(tokens),
            [5723, 307, 257, 220, 31636],
        )

        tokens = tokenizer.tokenize("I was born in 92000, and this is falsé.")
        self.assertListEqual(
            tokens,
            # fmt: off
            ['I', 'Ġwas', 'Ġborn', 'Ġin', 'Ġ9', '2000', ',', 'Ġand', 'Ġ', 'this', 'Ġis', 'Ġfals', 'Ã©', '.'],
            # fmt: on
        )
        ids = tokenizer.convert_tokens_to_ids(tokens)
        self.assertListEqual(ids, [40, 390, 4232, 294, 1722, 25743, 11, 293, 220, 11176, 307, 16720, 526, 13])

        back_tokens = tokenizer.convert_ids_to_tokens(ids)
        self.assertListEqual(
            back_tokens,
            # fmt: off
            ['I', 'Ġwas', 'Ġborn', 'Ġin', 'Ġ9', '2000', ',', 'Ġand', 'Ġ', 'this', 'Ġis', 'Ġfals', 'Ã©', '.'],
            # fmt: on
        )

    def test_tokenizer_slow_store_full_signature(self):
        pass

    def test_tokenizer_fast_store_full_signature(self):
        pass

    def test_special_tokens_initialization(self):
        # Whisper relies on specific additional special tokens, so we skip this
        # general test. In particular, this test loads fast tokenizer from slow
        # tokenizer, and the conversion uses prefix_tokens, where we reference
        # additional special tokens by specific indices, hence overriding the
        # list with less tokens leads to out of index error
        pass

    @slow
    def test_tokenizer_integration(self):
        # fmt: off
        expected_encoding = {'input_ids': [[50257, 50362, 41762, 364, 357, 36234, 1900, 355, 12972, 13165, 354, 12, 35636, 364, 290, 12972, 13165, 354, 12, 5310, 13363, 12, 4835, 8, 3769, 2276, 12, 29983, 45619, 357, 13246, 51, 11, 402, 11571, 12, 17, 11, 5564, 13246, 38586, 11, 16276, 44, 11, 4307, 346, 33, 861, 11, 16276, 7934, 23029, 329, 12068, 15417, 28491, 357, 32572, 52, 8, 290, 12068, 15417, 16588, 357, 32572, 38, 8, 351, 625, 3933, 10, 2181, 13363, 4981, 287, 1802, 10, 8950, 290, 2769, 48817, 1799, 1022, 449, 897, 11, 9485, 15884, 354, 290, 309, 22854, 37535, 13, 50256], [50257, 50362, 13246, 51, 318, 3562, 284, 662, 12, 27432, 2769, 8406, 4154, 282, 24612, 422, 9642, 9608, 276, 2420, 416, 26913, 21143, 319, 1111, 1364, 290, 826, 4732, 287, 477, 11685, 13, 50256], [50257, 50362, 464, 2068, 7586, 21831, 18045, 625, 262, 16931, 3290, 13, 50256]], 'attention_mask': [[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]]}  # noqa: E501
        # fmt: on

        self.tokenizer_integration_test_util(
            expected_encoding=expected_encoding, model_name="openai/whisper-tiny.en", padding=False
        )

    def test_output_offsets(self):
        tokenizer = self.get_tokenizer()
        previous_sequence = [51492, 406, 3163, 1953, 466, 13, 51612, 51612]
        self.assertEqual(
            tokenizer.decode(previous_sequence, output_offsets=True),
            {
                "text": " not worth thinking about.",
                "offsets": [{"text": " not worth thinking about.", "timestamp": (22.56, 24.96)}],
            },
        )


...[5637 characters omitted]...
       169, 222, 19086, 19840, 1313, 17974
        ]
        # fmt: on

        self.assertListEqual(monolingual_tokens, EXPECTED_ENG)
        self.assertListEqual(multilingual_tokens, EXPECTED_MULTI)

    def test_tokenizer_special(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained(
            "openai/whisper-tiny", language="english", task="transcribe"
        )
        text = "Hey! How are you feeling? J'ai l'impression que 郷さん est prêt"

        multilingual_tokens = multilingual_tokenizer.encode(text)

        # fmt: off
        # format: <|startoftranscript|> <|lang-id|> <|task|> <|notimestamps|> ... transcription ids ... <|endoftext|>
        EXPECTED_MULTI = [
            START_OF_TRANSCRIPT, EN_CODE, TRANSCRIBE, NOTIMESTAMPS, 7057, 0, 1012, 366, 291,
            2633, 30, 508, 6, 1301, 287, 6, 36107, 631, 220, 11178,
            115, 15567, 871, 44393, END_OF_TRANSCRIPT
        ]
        EXPECTED_SPECIAL_TEXT = (
            "<|startoftranscript|><|en|><|transcribe|><|notimestamps|>Hey! How are you feeling? "
            "J'ai l'impression que 郷さん est prêt<|endoftext|>"
        )
        # fmt: on

        self.assertListEqual(multilingual_tokens, EXPECTED_MULTI)

        special_transcript = multilingual_tokenizer.decode(multilingual_tokens, skip_special_tokens=False)
        self.assertEqual(special_transcript, EXPECTED_SPECIAL_TEXT)

        transcript = multilingual_tokenizer.decode(multilingual_tokens, skip_special_tokens=True)
        self.assertEqual(transcript, text)

    def test_vocab_size(self):
        self.assertEqual(self.tokenizer.vocab_size, 50257)

    # Copied from transformers.tests.speech_to_test.test_tokenization_speech_to_text.py
    def test_tokenizer_decode_ignores_language_codes(self):
        self.assertIn(ES_CODE, self.tokenizer.all_special_ids)
        generated_ids = [ES_CODE, 4, 1601, 47, 7647, 2]
        result = self.tokenizer.decode(generated_ids, skip_special_tokens=True)
        expected_spanish = self.tokenizer.decode(generated_ids[1:], skip_special_tokens=True)
        self.assertEqual(result, expected_spanish)
        self.assertNotIn(self.tokenizer.eos_token, result)

    def test_batch_encoding(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained(
            "openai/whisper-tiny", language="spanish", task="translate"
        )
        batch = ["El gato ", "El gato se sentó"]
        batch_output = multilingual_tokenizer.batch_encode_plus(batch, padding=True).input_ids

        # fmt: off
        EXPECTED_MULTI = [
            [START_OF_TRANSCRIPT, ES_CODE, TRANSLATE, NOTIMESTAMPS, 17356, 290, 2513, 220,
             END_OF_TRANSCRIPT, END_OF_TRANSCRIPT, END_OF_TRANSCRIPT],
            [START_OF_TRANSCRIPT, ES_CODE, TRANSLATE, NOTIMESTAMPS, 17356, 290, 2513, 369,
             2279, 812, END_OF_TRANSCRIPT]
        ]
        # fmt: on

        self.assertListEqual(batch_output, EXPECTED_MULTI)

    def test_set_prefix_tokens(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained(
            "openai/whisper-tiny", language="spanish", task="translate"
        )

        # change the language prefix token from Spanish to English
        multilingual_tokenizer.set_prefix_tokens(language="english")

        batch = ["the cat", "the cat sat"]
        batch_output = multilingual_tokenizer.batch_encode_plus(batch, padding=True).input_ids

        # fmt: off
        EXPECTED_MULTI = [
            [START_OF_TRANSCRIPT, EN_CODE, TRANSLATE, NOTIMESTAMPS, 3322, 3857,
             END_OF_TRANSCRIPT, END_OF_TRANSCRIPT],
            [START_OF_TRANSCRIPT, EN_CODE, TRANSLATE, NOTIMESTAMPS, 3322, 3857,
             3227, END_OF_TRANSCRIPT]
        ]
        # fmt: on

        self.assertListEqual(batch_output, EXPECTED_MULTI)

    def test_batch_encoding_decoding(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="spanish")
        batch = ["hola güey", "que onda"]
        batch_encoding = multilingual_tokenizer.batch_encode_plus(batch, padding=True).input_ids
        transcription = multilingual_tokenizer.batch_decode(batch_encoding, skip_special_tokens=True)
        self.assertListEqual(batch, transcription)

    def test_offset_decoding(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny")
        # fmt: off
        INPUT_TOKENS = [
            50258, 50259, 50359, 50364, 441, 1857, 4174, 11, 5242, 366,
            257, 1333, 295, 493, 2794, 2287, 293, 12018, 14880, 11,
            293, 25730, 311, 454, 34152, 4496, 904, 50724, 50724, 366,
            382, 4048, 382, 257, 361, 18459, 13065, 13, 2221, 13,
            7145, 74, 325, 38756, 311, 29822, 7563, 412, 472, 709,
            294, 264, 51122, 51122, 912, 636, 300, 2221, 13, 2741,
            5767, 1143, 281, 7319, 702, 7798, 13, 400, 2221, 13,
            2619, 4004, 811, 2709, 702, 51449, 51449, 50257
        ]
        # fmt: on
        output = multilingual_tokenizer.decode(INPUT_TOKENS, output_offsets=True)["offsets"]

        self.assertEqual(
            output,
            [
                {
                    "text": (
                        " Lennils, pictures are a sort of upguards and atom paintings, and Mason's exquisite idles"
                    ),
                    "timestamp": (0.0, 7.2),
                },
                {
                    "text": (
                        " are as national as a jingo poem. Mr. Birkut Foster's landscapes smile at one much in the"
                    ),
                    "timestamp": (7.2, 15.16),
                },
                {
                    "text": " same way that Mr. Carker used to flash his teeth. And Mr. John Colier gives his",
                    "timestamp": (15.16, 21.7),
                },
            ],
        )
        # test `decode_with_offsets`
        output = multilingual_tokenizer.decode(INPUT_TOKENS, decode_with_timestamps=True)
        self.assertEqual(
            output,
            "<|startoftranscript|><|en|><|transcribe|><|0.00|> Lennils, pictures are a sort of upguards and atom"
            " paintings, and Mason's exquisite idles<|7.20|><|7.20|> are as national as a jingo poem. Mr. Birkut"
            " Foster's landscapes smile at one much in the<|15.16|><|15.16|> same way that Mr. Carker used to flash"
            " his teeth. And Mr. John Colier gives his<|21.70|><|21.70|><|endoftext|>",
        )
        # test a single sequence with timestamps
        # fmt: off
        INPUT_TOKENS = [
            50364, 441, 1857, 4174, 11, 5242, 366,
            257, 1333, 295, 493, 2794, 2287, 293, 12018, 14880, 11,
            293, 25730, 311, 454, 34152, 4496, 904, 50724
        ]
        # fmt: on

        output = multilingual_tokenizer.decode(INPUT_TOKENS, output_offsets=True)["offsets"]
        self.assertEqual(
            output[0],
            {
                "text": " Lennils, pictures are a sort of upguards and atom paintings, and Mason's exquisite idles",
                "timestamp": (0.0, 7.2),
            },
        )

        # test a sequence without a single timestamps
        # fmt: off
        INPUT_TOKENS = [
            441, 1857, 4174, 11, 5242, 366,
            257, 1333, 295, 493, 2794, 2287, 293, 12018, 14880, 11,
            293, 25730, 311, 454, 34152, 4496, 904, 50724
        ]
        # fmt: on

        output = multilingual_tokenizer.decode(INPUT_TOKENS, output_offsets=True)["offsets"]
        self.assertEqual(output, [])
src/transformers/models/whisper/tokenization_whisper_fast.py:112:        add_prefix_space (`bool`, *optional*, defaults to `False`):
src/transformers/models/whisper/tokenization_whisper_fast.py:143:        add_prefix_space=False,
src/transformers/models/whisper/tokenization_whisper_fast.py:156:            add_prefix_space=add_prefix_space,
src/transformers/models/whisper/tokenization_whisper_fast.py:163:        if pre_tok_state.get("add_prefix_space", add_prefix_space) != add_prefix_space:
src/transformers/models/whisper/tokenization_whisper_fast.py:165:            pre_tok_state["add_prefix_space"] = add_prefix_space
src/transformers/models/whisper/tokenization_whisper_fast.py:174:        self.add_prefix_space = add_prefix_space
src/transformers/models/whisper/tokenization_whisper_fast.py:183:        assert self.add_prefix_space or not is_split_into_words, (
src/transformers/models/whisper/tokenization_whisper_fast.py:184:            f"You need to instantiate {self.__class__.__name__} with add_prefix_space=True "
src/transformers/models/whisper/tokenization_whisper_fast.py:194:        assert self.add_prefix_space or not is_split_into_words, (
src/transformers/models/whisper/tokenization_whisper_fast.py:195:            f"You need to instantiate {self.__class__.__name__} with add_prefix_space=True "
src/transformers/models/whisper/tokenization_whisper_fast.py:497:        batch_encoding = self("<|startofprev|>", text.strip(), add_prefix_space=True, add_special_tokens=False)
src/transformers/models/whisper/tokenization_whisper.py:238:        add_prefix_space (`bool`, *optional*, defaults to `False`):
src/transformers/models/whisper/tokenization_whisper.py:267:        add_prefix_space=False,
src/transformers/models/whisper/tokenization_whisper.py:283:            add_prefix_space=add_prefix_space,
src/transformers/models/whisper/tokenization_whisper.py:298:        self.add_prefix_space = add_prefix_space
src/transformers/models/whisper/tokenization_whisper.py:689:        add_prefix_space = kwargs.pop("add_prefix_space", self.add_prefix_space)
src/transformers/models/whisper/tokenization_whisper.py:690:        if is_split_into_words or add_prefix_space:
src/transformers/models/whisper/tokenization_whisper.py:724:        batch_encoding = self("<|startofprev|>", text.strip(), add_prefix_space=True, add_special_tokens=False)
/usr/bin/grep: src/transformers/models/whisper/__pycache__/tokenization_whisper.cpython-310.pyc: binary file matches

~~~

**Result 3**

~~~
exit code 0, 0.5s
# coding=utf-8
# Copyright 2022 The HuggingFace Inc. team. All rights reserved.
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
"""Tokenization classes for Whisper."""
import json
import os
from typing import List, Optional, Tuple

import numpy as np
from tokenizers import pre_tokenizers, processors

from ...tokenization_utils_base import BatchEncoding
from ...tokenization_utils_fast import PreTrainedTokenizerFast
from ...utils import logging
from .english_normalizer import EnglishTextNormalizer
from .tokenization_whisper import LANGUAGES, TASK_IDS, TO_LANGUAGE_CODE, WhisperTokenizer, _decode_asr


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {
    "vocab_file": "vocab.json",
    "tokenizer_file": "tokenizer.json",
    "merges_file": "merges.txt",
    "normalizer_file": "normalizer.json",
}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "openai/whisper-tiny": "https://huggingface.co/openai/whisper-tiny/resolve/main/vocab.json",
        "openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/vocab.json",
        "openai/whisper-small": "https://huggingface.co/openai/whisper-small/resolve/main/vocab.json",
        "openai/whisper-medium": "https://huggingface.co/openai/whisper-medium/resolve/main/vocab.json",
        "openai/whisper-large": "https://huggingface.co/openai/whisper-large/resolve/main/vocab.json",
        "openai/whisper-tiny.en": "https://huggingface.co/openai/whisper-tiny.en/resolve/main/vocab.json",
        "openai/whisper-base.en": "https://huggingface.co/openai/whisper-base.en/resolve/main/vocab.json",
        "openai/whisper-small.en": "https://huggingface.co/openai/whisper-small.en/resolve/main/vocab.json",
        "openai/whisper-medium.en": "https://huggingface.co/openai/whisper-medium.en/resolve/main/vocab.json",
    },
    "merges_file": {
        "openai/whisper-tiny": "https://huggingface.co/openai/whisper-tiny/resolve/main/merges.txt",
        "openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/merges.txt",
        "openai/whisper-small": "https://huggingface.co/openai/whisper-small/resolve/main/merges.txt",
        "openai/whisper-medium": "https://huggingface.co/openai/whisper-medium/resolve/main/merges.txt",
        "openai/whisper-large": "https://huggingface.co/openai/whisper-large/resolve/main/merges.txt",
        "openai/whisper-tiny.en": "https://huggingface.co/openai/whisper-tiny.en/resolve/main/merges.txt",
        "openai/whisper-base.en": "https://huggingface.co/openai/whisper-base.en/resolve/main/merges.txt",
        "openai/whisper-small.en": "https://huggingface.co/openai/whisper-small.en/resolve/main/merges.txt",
        "openai/whisper-medium.en": "https://huggingface.co/openai/whisper-medium.en/resolve/main/merges.txt",
    },
    "tokenizer_file": {
        "openai/whisper-tiny": "https://huggingface.co/openai/whisper-tiny/resolve/main/tokenizer.json",
        "openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/tokenizer.json",
        "openai/whisper-small": "https://huggingface.co/openai/whisper-small/resolve/main/tokenizer.json",
        "openai/whisper-medium": "https://huggingface.co/openai/whisper-medium/resolve/main/tokenizer.json",
        "openai/whisper-large": "https://huggingface.co/openai/whisper-large/resolve/main/tokenizer.json",
        "openai/whisper-tiny.en": "https://huggingface.co/openai/whisper-tiny.en/resolve/main/tokenizer.json",
        "openai/whisper-base.en": "https://huggingface.co/openai/whisper-base.en/resolve/main/tokenizer.json",
        "openai/whisper-small.en": "https://huggingface.co/openai/whisper-small.en/resolve/main/tokenizer.json",
        "openai/whisper-medium.en": "https://huggingface.co/openai/whisper-medium.en/resolve/main/tokenizer.json",
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "openai/whisper-tiny": 1500,
    "openai/whisper-base": 1500,
    "openai/whisper-small": 1500,
    "openai/whisper-medium": 1500,
    "openai/whisper-large": 1500,
    "openai/whisper-tiny.en": 1500,
    "openai/whisper-base.en": 1500,
    "openai/whisper-small.en": 1500,
    "openai/whisper-medium.en": 1500,
}


class WhisperTokenizerFast(PreTrainedTokenizerFast):
    """
    Construct a "fast" Whisper tokenizer (backed by HuggingFace's *tokenizers* library).

    This tokenizer inherits from [`PreTrainedTokenizerFast`] which contains most of the main methods. Users should
    refer to this superclass for more information regarding those methods.

    Args:
        vocab_file (`str`):
            Path to the vocabulary file.
        merges_file (`str`):
            Path to the merges file.
        normalizer_file (`str`, *optional*, defaults to `None`):
            Path to the normalizer_file file.
        errors (`str`, *optional*, defaults to `"replace"`):
            Paradigm to follow when decoding bytes to UTF-8. See
            [bytes.decode](https://docs.python.org/3/library/stdtypes.html#bytes.decode) for more information.
        unk_token (`str`, *optional*, defaults to `<|endoftext|>`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        bos_token (`str`, *optional*, defaults to `<|startoftranscript|>`):
            The beginning of sequence token.
        eos_token (`str`, *optional*, defaults to `<|endoftext|>`):
            The end of sequence token.
        add_prefix_space (`bool`, *optional*, d
...[12710 characters omitted]...
      prefix_template = " ".join([f"{token}:0" for token in prefixes])
        self.backend_tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{prefix_template} $A:0 {eos}:0",
            pair=f"{prefix_template} $A:0 $B:1 {eos}:1",
            special_tokens=[
                (eos, eos_token_id),
                *zip(prefixes, prefix_token_ids),
            ],
        )

    @property
    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.prefix_tokens
    def prefix_tokens(self) -> List[int]:
        all_special_ids = self.all_special_ids
        bos_token_id = all_special_ids[-106]
        translate_token_id = all_special_ids[-6]
        transcribe_token_id = all_special_ids[-5]
        notimestamps_token_id = all_special_ids[-1]
        langs = tuple(LANGUAGES.keys())

        if self.language is not None:
            self.language = self.language.lower()
            if self.language in TO_LANGUAGE_CODE:
                language_id = TO_LANGUAGE_CODE[self.language]
            elif self.language in TO_LANGUAGE_CODE.values():
                language_id = self.language
            else:
                is_language_code = len(self.language) == 2
                raise ValueError(
                    f"Unsupported language: {self.language}. Language should be one of:"
                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
                )

        if self.task is not None:
            if self.task not in TASK_IDS:
                raise ValueError(f"Unsupported task: {self.task}. Task should be in: {TASK_IDS}")

        bos_sequence = [bos_token_id]
        if self.language is not None:
            bos_sequence.append(bos_token_id + 1 + langs.index(language_id))
        if self.task is not None:
            bos_sequence.append(transcribe_token_id if self.task == "transcribe" else translate_token_id)
        if not self.predict_timestamps:
            bos_sequence.append(notimestamps_token_id)
        return bos_sequence

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.build_inputs_with_special_tokens
    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None) -> List[int]:
        """Build model inputs from a sequence by appending eos_token_id."""
        if token_ids_1 is None:
            return self.prefix_tokens + token_ids_0 + [self.eos_token_id]
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return self.prefix_tokens + token_ids_0 + token_ids_1 + [self.eos_token_id]

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_special_tokens_mask
    def get_special_tokens_mask(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """
        Retrieve sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer `prepare_for_model` method.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.
            already_has_special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not the token list is already formatted with special tokens for the model.

        Returns:
            `List[int]`: A list of integers in the range [0, 1]: 1 for a special token, 0 for a sequence token.
        """

        if already_has_special_tokens:
            return super().get_special_tokens_mask(
                token_ids_0=token_ids_0, token_ids_1=token_ids_1, already_has_special_tokens=True
            )

        prefix_ones = [1] * len(self.prefix_tokens)
        suffix_ones = [1]
        if token_ids_1 is None:
            return prefix_ones + ([0] * len(token_ids_0)) + suffix_ones
        return prefix_ones + ([0] * len(token_ids_0)) + ([0] * len(token_ids_1)) + suffix_ones

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._build_conversation_input_ids
    def _build_conversation_input_ids(self, conversation) -> List[int]:
        input_ids = []
        for is_user, text in conversation.iter_texts():
            input_ids.extend(self.encode(text, add_special_tokens=False) + [self.eos_token_id])
        if len(input_ids) > self.model_max_length:
            input_ids = input_ids[-self.model_max_length :]
        return input_ids

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_decoder_prompt_ids
    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
        self.set_prefix_tokens(task=task, language=language, predict_timestamps=not no_timestamps)
        # prefix tokens are of the form: <|startoftranscript|> <|lang_id|> <|task|> <|notimestamps|>
        # we don't want to force the bos token at position 1, as this is the starting token
        # when we generate, so we slice the prefix tokens to: <|lang_id|> <|task|> <|notimestamps|>
        # to get the forced tokens
        forced_tokens = self.prefix_tokens[1:]
        forced_decoder_ids = [(rank + 1, token) for rank, token in enumerate(forced_tokens)]
        return forced_decoder_ids

    def _decode_asr(self, model_outputs, *, return_timestamps, return_language, time_precision):
        return _decode_asr(
            self,
            model_outputs,
            return_timestamps=return_timestamps,
            return_language=return_language,
            time_precision=time_precision,
        )

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_prompt_ids
    def get_prompt_ids(self, text: str, return_tensors="np"):
        """Converts prompt text to IDs that can be passed to [`~WhisperForConditionalGeneration.generate`]."""
        batch_encoding = self("<|startofprev|>", text.strip(), add_prefix_space=True, add_special_tokens=False)

        # Check for special tokens
        prompt_text_ids = batch_encoding["input_ids"][1:]
        special_token_id = next((x for x in prompt_text_ids if x >= self.all_special_ids[0]), None)
        if special_token_id is not None:
            token = self.convert_ids_to_tokens(special_token_id)
            raise ValueError(f"Encountered text in the prompt corresponding to disallowed special token: {token}.")

        batch_encoding.convert_to_tensors(tensor_type=return_tensors)
        return batch_encoding["input_ids"]

    @staticmethod
    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._strip_prompt
    def _strip_prompt(token_ids: List[int], prompt_token_id: int, decoder_start_token_id: int):
        has_prompt = isinstance(token_ids, list) and token_ids and token_ids[0] == prompt_token_id
        if has_prompt:
            if decoder_start_token_id in token_ids:
                return token_ids[token_ids.index(decoder_start_token_id) :]
            else:
                return []

        return token_ids
717-            return_timestamps=return_timestamps,
718-            return_language=return_language,
719-            time_precision=time_precision,
720-        )
721-
722:    def get_prompt_ids(self, text: str, return_tensors="np"):
723-        """Converts prompt text to IDs that can be passed to [`~WhisperForConditionalGeneration.generate`]."""
724-        batch_encoding = self("<|startofprev|>", text.strip(), add_prefix_space=True, add_special_tokens=False)
725-
726-        # Check for special tokens
727-        prompt_text_ids = batch_encoding["input_ids"][1:]
728-        special_token_id = next((x for x in prompt_text_ids if x >= self.all_special_ids[0]), None)
729-        if special_token_id is not None:
730-            token = self.convert_ids_to_tokens(special_token_id)
731-            raise ValueError(f"Encountered text in the prompt corresponding to disallowed special token: {token}.")
732-
733-        batch_encoding.convert_to_tensors(tensor_type=return_tensors)
734-        return batch_encoding["input_ids"]
735-
736-    @staticmethod
737-    def _strip_prompt(token_ids: List[int], prompt_token_id: int, decoder_start_token_id: int):
738-        has_prompt = isinstance(token_ids, list) and token_ids and token_ids[0] == prompt_token_id
739-        if has_prompt:
740-            if decoder_start_token_id in token_ids:
741-                return token_ids[token_ids.index(decoder_start_token_id) :]
742-            else:
743-                return []
744-
745-        return token_ids
746-
747-
748-def _decode_asr(tokenizer, model_outputs, *, return_timestamps, return_language, time_precision):
749-    """
750-    Internal method meant to only be used by asr pipeline. Handles all the little quirks specific to whisper to handle
751-    the various options not allowed in other seq2seq models
752-    """
753-
754-    # =========== Overview ============
755-    # - iterate over all outputs
756-    # - all tokens within output
757-    # - Each token can be
758-    #   - language token
759-    #   - special token
760-    #   - timestamp token
761-    #   - text token
762-    # - We accumulate the text tokens.
763-    # - We split on end timestamps
764-    # - Lots of complexity comes from stride and timestamps
765-
766-    last_language = None
767-
688:    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
689-        add_prefix_space = kwargs.pop("add_prefix_space", self.add_prefix_space)
690-        if is_split_into_words or add_prefix_space:
691-            text = " " + text
692-        return (text, kwargs)
693-
694-    # Copied from transformers.models.gpt2.tokenization_gpt2.GPT2Tokenizer._build_conversation_input_ids with GPT2 -> Whisper
695-    def _build_conversation_input_ids(self, conversation) -> List[int]:
696-        input_ids = []

~~~

#### 4. bash

~~~
cd /testbed && sed -n 128,345p src/transformers/models/whisper/tokenization_whisper_fast.py; echo =======SLOW; sed -n 545,690p src/transformers/models/whisper/tokenization_whisper.py
~~~

**Result 4**

~~~
exit code 0, 0.5s
    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask"]
    slow_tokenizer_class = WhisperTokenizer

    def __init__(
        self,
        vocab_file=None,
        merges_file=None,
        normalizer_file=None,
        tokenizer_file=None,
        unk_token="<|endoftext|>",
        bos_token="<|startoftranscript|>",
        eos_token="<|endoftext|>",
        add_prefix_space=False,
        language=None,
        task=None,
        predict_timestamps=False,
        **kwargs,
    ):
        super().__init__(
            vocab_file,
            merges_file,
            tokenizer_file=tokenizer_file,
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

        self.add_bos_token = kwargs.pop("add_bos_token", False)

        pre_tok_state = json.loads(self.backend_tokenizer.pre_tokenizer.__getstate__())
        if pre_tok_state.get("add_prefix_space", add_prefix_space) != add_prefix_space:
            pre_tok_class = getattr(pre_tokenizers, pre_tok_state.pop("type"))
            pre_tok_state["add_prefix_space"] = add_prefix_space
            self.backend_tokenizer.pre_tokenizer = pre_tok_class(**pre_tok_state)

        if normalizer_file is not None:
            with open(normalizer_file, encoding="utf-8") as vocab_handle:
                self.english_spelling_normalizer = json.load(vocab_handle)
        else:
            self.english_spelling_normalizer = None

        self.add_prefix_space = add_prefix_space

        self.language = language
        self.task = task
        self.predict_timestamps = predict_timestamps

    # Copied from transformers.models.gpt2.tokenization_gpt2_fast.GPT2TokenizerFast._batch_encode_plus
    def _batch_encode_plus(self, *args, **kwargs) -> BatchEncoding:
        is_split_into_words = kwargs.get("is_split_into_words", False)
        assert self.add_prefix_space or not is_split_into_words, (
            f"You need to instantiate {self.__class__.__name__} with add_prefix_space=True "
            "to use it with pretokenized inputs."
        )

        return super()._batch_encode_plus(*args, **kwargs)

    # Copied from transformers.models.gpt2.tokenization_gpt2_fast.GPT2TokenizerFast._encode_plus
    def _encode_plus(self, *args, **kwargs) -> BatchEncoding:
        is_split_into_words = kwargs.get("is_split_into_words", False)

        assert self.add_prefix_space or not is_split_into_words, (
            f"You need to instantiate {self.__class__.__name__} with add_prefix_space=True "
            "to use it with pretokenized inputs."
        )

        return super()._encode_plus(*args, **kwargs)

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._decode_with_timestamps
    def _decode_with_timestamps(self, token_ids, time_precision=0.02) -> str:
        """
        Timestamp tokens are above the special tokens' id range and are ignored by `decode()`. This method decodes
        given tokens with timestamps tokens annotated, e.g. "<|1.08|>".
        """
        timestamp_begin = self.all_special_ids[-1] + 1
        outputs = [[]]
        for token in token_ids:
            if token >= timestamp_begin:
                timestamp = f"<|{(token - timestamp_begin) * time_precision:.2f}|>"
                outputs.append(timestamp)
                outputs.append([])
            else:
                outputs[-1].append(token)
        outputs = [s if isinstance(s, str) else self.decode(s) for s in outputs]
        return "".join(outputs)

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._compute_offsets
    def _compute_offsets(self, token_ids, time_precision=0.02):
        """
        Compute offsets for a given tokenized input

        Args:
            token_ids (`Union[int, List[int], np.ndarray, torch.Tensor, tf.Tensor]`):
                List of tokenized input ids. Can be obtained using the `__call__` method.
            time_precision (`float`, `optional`, defaults to 0.02):
                The time ratio to convert from token to time.
        """
        offsets = []
        token_ids = np.array(token_ids)
        if token_ids.shape[0] > 1 and len(token_ids.shape) > 1:
            raise ValueError("Can only process a single input at a time")
        timestamp_begin = self.all_special_ids[-1] + 1
        timestamp_tokens = token_ids >= timestamp_begin

        consecutive = np.where(timestamp_tokens[:-1] & timestamp_tokens[1:])[0] + 1
        if consecutive.shape[0] == 0 and timestamp_tokens.sum() <= 1:
            # either there are no timestamps or there are no consecutive ones
            return []
        elif np.where(timestamp_tokens)[0][-1] + 1 not in consecutive:
            # we add the final timestamp if it is not already in the list
            consecutive = np.append(consecutive, np.where(timestamp_tokens)[0][-1] + 1)

        last_slice = np.where(timestamp_tokens)[0][0]
        for current_slice in consecutive:
            sliced_tokens = token_ids[last_slice:current_slice]
            if len(sliced_tokens) > 1:
                start_timestamp_position = sliced_tokens[0].item() - timestamp_begin
                end_timestamp_position = sliced_tokens[-1].item() - timestamp_begin
                offsets.append(
                    {
                        "text": self._decode(sliced_tokens),
                        "timestamp": (
                            start_timestamp_position * time_precision,
                            end_timestamp_position * time_precision,
                        ),
                    }
                )
            last_slice = current_slice

        return offsets

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.decode

...[649 characters omitted]...
Tensor]`):
                List of tokenized input ids. Can be obtained using the `__call__` method.
            skip_special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not to remove special tokens in the decoding.
            clean_up_tokenization_spaces (`bool`, *optional*):
                Whether or not to clean up the tokenization spaces. If `None`, will default to
                `self.clean_up_tokenization_spaces` (available in the `tokenizer_config`).
            kwargs (additional keyword arguments, *optional*):
                Will be passed to the underlying model specific decode method.
            output_offsets (`bool`, *optional*, defaults to `False`):
                Whether or not to output the offsets of the tokens. This should only be set if the model predicted
                timestamps.
            decode_with_timestamps (`bool`, *optional*, defaults to `False`):
                WHether or not to decode with timestamps included in the raw text.
        Returns:
            `str`: The decoded sentence.
        """
        text = super().decode(
            token_ids,
            skip_special_tokens=skip_special_tokens,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            **kwargs,
        )
        if decode_with_timestamps:
            text = self._decode_with_timestamps(token_ids, time_precision=time_precision)
        # retrieve offsets
        if output_offsets:
            offsets = None
            offsets = self._compute_offsets(token_ids, time_precision=time_precision)
            return {"text": text, "offsets": offsets}
        return text

    def _decode(self, *args, normalize: bool = False, **kwargs) -> str:
        if kwargs["skip_special_tokens"]:
            prompt_token_id = self.convert_tokens_to_ids("<|startofprev|>")
            decoder_start_token_id = self.convert_tokens_to_ids("<|startoftranscript|>")
            kwargs["token_ids"] = self._strip_prompt(kwargs["token_ids"], prompt_token_id, decoder_start_token_id)

        text = super()._decode(*args, **kwargs)

        if normalize:
            clean_text = self._normalize(text)
            return clean_text
        else:
            return text

    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._normalize
    def _normalize(self, text):
        """
        Normalize a given string using the `EnglishTextNormalizer` class, which preforms commons transformation on
        english text.
        """
        normalizer = EnglishTextNormalizer(self.english_spelling_normalizer)
        return normalizer(text)

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        files = self._tokenizer.model.save(save_directory, name=filename_prefix)

        normalizer_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["normalizer_file"]
        )

        if self.english_spelling_normalizer is not None:
            with open(normalizer_file, "w", encoding="utf-8") as f:
=======SLOW
                        "timestamp": (
                            start_timestamp_position * time_precision,
                            end_timestamp_position * time_precision,
                        ),
                    }
                )
            last_slice = current_slice

        return offsets

    def decode(
        self,
        token_ids,
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        output_offsets: bool = False,
        time_precision=0.02,
        decode_with_timestamps: bool = False,
        **kwargs,
    ) -> str:
        """
        Converts a sequence of ids in a string, using the tokenizer and vocabulary with options to remove special
        tokens and clean up tokenization spaces.

        Similar to doing `self.convert_tokens_to_string(self.convert_ids_to_tokens(token_ids))`.

        Args:
            token_ids (`Union[int, List[int], np.ndarray, torch.Tensor, tf.Tensor]`):
                List of tokenized input ids. Can be obtained using the `__call__` method.
            skip_special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not to remove special tokens in the decoding.
            clean_up_tokenization_spaces (`bool`, *optional*):
                Whether or not to clean up the tokenization spaces. If `None`, will default to
                `self.clean_up_tokenization_spaces` (available in the `tokenizer_config`).
            kwargs (additional keyword arguments, *optional*):
                Will be passed to the underlying model specific decode method.
            output_offsets (`bool`, *optional*, defaults to `False`):
                Whether or not to output the offsets of the tokens. This should only be set if the model predicted
                timestamps.
            decode_with_timestamps (`bool`, *optional*, defaults to `False`):
                WHether or not to decode with timestamps included in the raw text.
        Returns:
            `str`: The decoded sentence.
        """
        text = super().decode(
            token_ids,
            skip_special_tokens=skip_special_tokens,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            **kwargs,
        )
        if decode_with_timestamps:
            text = self._decode_with_timestamps(token_ids, time_precision=time_precision)
        # retrieve offsets
        if output_offsets:
            offsets = None
            offsets = self._compute_offsets(token_ids, time_precision=time_precision)
            return {"text": text, "offsets": offsets}
        return text

    def _decode(
        self, token_ids: Union[int, List[int]], skip_special_tokens: bool = False, normalize: bool = False, **kwargs
    ) -> str:
        self._decode_use_source_tokenizer = kwargs.pop("use_source_tokenizer", False)

        if skip_special_tokens:
            prompt_token_id = self.convert_tokens_to_ids("<|startofprev|>")
            decoder_start_token_id = self.convert_tokens_to_ids("<|startoftranscript|>")
            token_ids = self._strip_prompt(token_ids, prompt_token_id, decoder_start_token_id)

        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)

        # To avoid mixing byte-level and unicode for byte-level BPT
        # we need to build string separately for added tokens and byte-level tokens
        # cf. https://github.com/huggingface/transformers/issues/1133
        sub_texts = []
        current_sub_text = []
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            if token in self.added_tokens_encoder:
                if current_sub_text:
                    sub_texts.append(self.convert_tokens_to_string(current_sub_text))
                    current_sub_text = []
                sub_texts.append(token)
            else:
                current_sub_text.append(token)
        if current_sub_text:
            sub_texts.append(self.convert_tokens_to_string(current_sub_text))

        text = "".join(sub_texts)

        if normalize:
            clean_text = self._normalize(text)
            return clean_text
        else:
            return text

    # Copied from transformers.models.gpt2.tokenization_gpt2.GPT2Tokenizer.convert_tokens_to_string with GPT2 -> Whisper
    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        text = "".join(tokens)
        text = bytearray([self.byte_decoder[c] for c in text]).decode("utf-8", errors=self.errors)
        return text

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )
        merge_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["merges_file"]
        )
        normalizer_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["normalizer_file"]
        )

        with open(vocab_file, "w", encoding="utf-8") as f:
            f.write(json.dumps(self.encoder, indent=2, sort_keys=True, ensure_ascii=False) + "\n")

        index = 0
        with open(merge_file, "w", encoding="utf-8") as writer:
            writer.write("#version: 0.2\n")
            for bpe_tokens, token_index in sorted(self.bpe_ranks.items(), key=lambda kv: kv[1]):
                if index != token_index:
                    logger.warning(
                        f"Saving vocabulary to {merge_file}: BPE merge indices are not consecutive."
                        " Please check that the tokenizer is not corrupted!"
                    )
                    index = token_index
                writer.write(" ".join(bpe_tokens) + "\n")
                index += 1

        if self.english_spelling_normalizer is not None:
            with open(normalizer_file, "w", encoding="utf-8") as f:
                f.write(
                    json.dumps(self.english_spelling_normalizer, indent=2, sort_keys=True, ensure_ascii=False) + "\n"
                )

        return vocab_file, merge_file, normalizer_file

    # Copied from transformers.models.gpt2.tokenization_gpt2.GPT2Tokenizer.prepare_for_tokenization with GPT2 -> Whisper
    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
        add_prefix_space = kwargs.pop("add_prefix_space", self.add_prefix_space)
        if is_split_into_words or add_prefix_space:

~~~

#### 5. bash

~~~
cd /testbed && sed -n 140,265p tests/models/whisper/test_tokenization_whisper.py; sed -n 25,180p tests/models/whisper/test_processor_whisper.py; git log --oneline -8 -- src/transformers/models/whisper/tokenization_whisper_fast.py; git log --stat --oneline -4 -S"get_prompt_ids"; ls ~/.cache/huggingface/hub
~~~

#### 6. bash

~~~
cd /testbed && cat > /tmp/p.py <<'E'
from transformers import WhisperTokenizer as S, WhisperTokenizerFast as F
for k in ({},{"add_prefix_space":True},{"language":"en","task":"transcribe"}):
    for c in (S,F):
        t=c.from_pretrained("openai/whisper-tiny",**k)
        for p in ["Hello, world!","","  Mr. Quilter \n","<|startofprev|>","<|startoftranscript|> hi","hi <|endoftext|>","<|0.00|>","郷さん","<|en|>"]:
            for lab,f in (("get",lambda:t.get_prompt_ids(p).tolist()),("space",lambda:t("<|startofprev|>"," "+p.strip(),add_special_tokens=False)["input_ids"])):
                try: r=f()
                except Exception as e: r=repr(e)[:130]
                print(k,c.__name__[-4:],repr(p),lab,r)
    print()
E
python /tmp/p.py 2>&1 | grep -v Special
~~~

**Result 5**

~~~
exit code 0, 12.4s
                ),
                "offsets": [
                    {"text": " of spectators, retrievality is not worth thinking about.", "timestamp": (0.0, 5.0)},
                    {
                        "text": " His instant panic was followed by a small, sharp blow high on his chest.",
                        "timestamp": (5.0, 9.4),
                    },
                ],
            },
        )

    def test_find_longest_common_subsequence(self):
        previous_sequence = [1, 2, 3]
        next_sequence = [2, 3, 4, 5]
        merge = _find_longest_common_sequence([previous_sequence, next_sequence])
        self.assertEqual(merge, [1, 2, 3, 4, 5])

        # Now previous is larger than next.
        # We merge what we can and remove the extra right side of the left sequence
        previous_sequence = [1, 2, 3, 4, 5, 6, 7]
        next_sequence = [2, 3, 4, 5]
        merge = _find_longest_common_sequence([previous_sequence, next_sequence])
        self.assertEqual(merge, [1, 2, 3, 4, 5])

        # Nothing in common
        previous_sequence = [1, 2, 3]
        next_sequence = [4, 5, 6]
        merge = _find_longest_common_sequence([previous_sequence, next_sequence])
        self.assertEqual(merge, [1, 2, 3, 4, 5, 6])

        # Some errors in the overlap.
        # We take from previous on the left, from the next on the right of the overlap
        previous_sequence = [1, 2, 3, 4, 99]
        next_sequence = [2, 98, 4, 5, 6]
        merge = _find_longest_common_sequence([previous_sequence, next_sequence])
        self.assertEqual(merge, [1, 2, 3, 4, 5, 6])

        # We take from previous on the left, from the next on the right of the overlap
        previous_sequence = [1, 2, 99, 4, 5]
        next_sequence = [2, 3, 4, 98, 6]
        merge = _find_longest_common_sequence([previous_sequence, next_sequence])
        self.assertEqual(merge, [1, 2, 99, 4, 98, 6])

        # This works on 3 sequences
        seq1 = [1, 2, 3]
        seq2 = [2, 3, 4]
        seq3 = [3, 4, 5]
        merge = _find_longest_common_sequence([seq1, seq2, seq3])
        self.assertEqual(merge, [1, 2, 3, 4, 5])

        # This works on 3 sequences with errors
        seq1 = [1, 2, 3, 98, 5]
        seq2 = [2, 99, 4, 5, 6, 7]
        seq3 = [4, 97, 6, 7, 8]
        merge = _find_longest_common_sequence([seq1, seq2, seq3])
        self.assertEqual(merge, [1, 2, 3, 4, 5, 6, 7, 8])

    def test_skip_special_tokens_skips_prompt_ids(self):
        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer()
        # fmt: off
        encoded_input = [
            50361, 2221, 13, 2326, 388, 391, 50258, 50259, 50359,
            50363, 1282, 264, 2674, 9156, 295, 1523, 11, 2221, 13,
            2326, 388, 391, 13657, 365, 2681, 21296, 17711, 13, 50257,
        ]
        # fmt: on
        expected_with_special_tokens = "<|startofprev|> Mr. Quilter<|startoftranscript|><|en|><|transcribe|><|notimestamps|> On the general principles of art, Mr. Quilter writes with equal lucidity.<|endoftext|>"
        expected_without_special_tokens = " On the general principles of art, Mr. Quilter writes with equal lucidity."
        self.assertEqual(tokenizer.decode(encoded_input, skip_special_tokens=False), expected_with_special_tokens)
        self.assertEqual(tokenizer.decode(encoded_input, skip_special_tokens=True), expected_without_special_tokens)
        self.assertEqual(rust_tokenizer.decode(encoded_input, skip_special_tokens=False), expected_with_special_tokens)
        self.assertEqual(
            rust_tokenizer.decode(encoded_input, skip_special_tokens=True), expected_without_special_tokens
        )


class SpeechToTextTokenizerMultilinguialTest(unittest.TestCase):
    checkpoint_name = "openai/whisper-small.en"

    @classmethod
    def setUpClass(cls):
        cls.tokenizer: WhisperTokenizer = WhisperTokenizer.from_pretrained(cls.checkpoint_name)
        return cls

    def test_tokenizer_equivalence(self):
        text = "다람쥐 헌 쳇바퀴에 타고파"
        multilingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="korean")
        monolingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny.en")

        monolingual_tokens = monolingual_tokenizer.encode(text, add_special_tokens=False)
        multilingual_tokens = multilingual_tokenizer.encode(text, add_special_tokens=False)

        assert monolingual_tokenizer.decode(monolingual_tokens) == text
        assert multilingual_tokenizer.decode(multilingual_tokens) == text
        assert len(monolingual_tokens) > len(multilingual_tokens)

        # fmt: off
        EXPECTED_ENG = [
            46695, 97, 167, 252, 234, 168, 98, 238, 220, 169,
            245, 234, 23821, 111, 229, 167, 108, 242, 169, 222,
            112, 168, 245, 238, 220, 169, 225, 222, 166, 111,
            254, 169, 234, 234
        ]
        EXPECTED_MULTI = [
            9835, 22855, 168, 98, 238, 13431, 234, 43517, 229, 47053,
            169, 222, 19086, 19840, 1313, 17974
        ]
        # fmt: on

        self.assertListEqual(monolingual_tokens, EXPECTED_ENG)
        self.assertListEqual(multilingual_tokens, EXPECTED_MULTI)

    def test_tokenizer_special(self):
        multilingual_tokenizer = WhisperTokenizer.from_pretrained(
            "openai/whisper-tiny", language="english", task="transcribe"
        )
        text = "Hey! How are you feeling? J'ai l'impression que 郷さん est prêt"

        multilingual_tokens = multilingual_tokenizer.encode(text)

        # fmt: off
        # format: <|startoftranscript|> <|lang-id|> <|task|> <|notimestamps|> ... transcription ids ... <|endoftext|>
        EXPECTED_MULTI = [
            START_OF_TRANSCRIPT, EN_CODE, TRANSCRIBE, NOTIMESTAMPS, 7057, 0, 1012, 366, 291,
            2633, 30, 508, 6, 1301, 287, 6, 36107, 631, 220, 11178,


if is_speech_available():
    from transformers import WhisperFeatureExtractor, WhisperProcessor


TRANSCRIBE = 50358
NOTIMESTAMPS = 50362


@require_torch
@require_torchaudio
@require_sentencepiece
class WhisperProcessorTest(unittest.TestCase):
    def setUp(self):
        self.checkpoint = "openai/whisper-small.en"
        self.tmpdirname = tempfile.mkdtemp()

    def get_tokenizer(self, **kwargs):
        return WhisperTokenizer.from_pretrained(self.checkpoint, **kwargs)

    def get_feature_extractor(self, **kwargs):
        return WhisperFeatureExtractor.from_pretrained(self.checkpoint, **kwargs)

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def test_save_load_pretrained_default(self):
        tokenizer = self.get_tokenizer()
        feature_extractor = self.get_feature_extractor()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        processor.save_pretrained(self.tmpdirname)
        processor = WhisperProcessor.from_pretrained(self.tmpdirname)

        self.assertEqual(processor.tokenizer.get_vocab(), tokenizer.get_vocab())
        self.assertIsInstance(processor.tokenizer, WhisperTokenizer)

        self.assertEqual(processor.feature_extractor.to_json_string(), feature_extractor.to_json_string())
        self.assertIsInstance(processor.feature_extractor, WhisperFeatureExtractor)

    def test_save_load_pretrained_additional_features(self):
        processor = WhisperProcessor(tokenizer=self.get_tokenizer(), feature_extractor=self.get_feature_extractor())
        processor.save_pretrained(self.tmpdirname)

        tokenizer_add_kwargs = self.get_tokenizer(bos_token="(BOS)", eos_token="(EOS)")
        feature_extractor_add_kwargs = self.get_feature_extractor(do_normalize=False, padding_value=1.0)

        processor = WhisperProcessor.from_pretrained(
            self.tmpdirname, bos_token="(BOS)", eos_token="(EOS)", do_normalize=False, padding_value=1.0
        )

        self.assertEqual(processor.tokenizer.get_vocab(), tokenizer_add_kwargs.get_vocab())
        self.assertIsInstance(processor.tokenizer, WhisperTokenizer)

        self.assertEqual(processor.feature_extractor.to_json_string(), feature_extractor_add_kwargs.to_json_string())
        self.assertIsInstance(processor.feature_extractor, WhisperFeatureExtractor)

    def test_feature_extractor(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        raw_speech = floats_list((3, 1000))

        input_feat_extract = feature_extractor(raw_speech, return_tensors="np")
        input_processor = processor(raw_speech, return_tensors="np")

        for key in input_feat_extract.keys():
            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)

    def test_tokenizer(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        input_str = "This is a test string"

        encoded_processor = processor(text=input_str)

        encoded_tok = tokenizer(input_str)

        for key in encoded_tok.keys():
            self.assertListEqual(encoded_tok[key], encoded_processor[key])

    def test_tokenizer_decode(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        predicted_ids = [[1, 4, 5, 8, 1, 0, 8], [3, 4, 3, 1, 1, 8, 9]]

        decoded_processor = processor.batch_decode(predicted_ids)
        decoded_tok = tokenizer.batch_decode(predicted_ids)

        self.assertListEqual(decoded_tok, decoded_processor)

    def test_model_input_names(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        self.assertListEqual(
            processor.model_input_names,
            feature_extractor.model_input_names,
            msg="`processor` and `feature_extractor` model input names do not match",
        )

    def test_get_decoder_prompt_ids(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = WhisperProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)
        forced_decoder_ids = processor.get_decoder_prompt_ids(task="transcribe", no_timestamps=True)

        self.assertIsInstance(forced_decoder_ids, list)
        for ids in forced_decoder_ids:
            self.assertIsInstance(ids, (list, tuple))

        expected_ids = [TRANSCRIBE, NOTIMESTAMPS]
        self.assertListEqual([ids[-1] for ids in forced_decoder_ids], expected_ids)

    def test_get_prompt_ids(self):
        processor = WhisperProcessor(tokenizer=self.get_tokenizer(), feature_extractor=self.get_feature_extractor())
        prompt_ids = processor.get_prompt_ids("Mr. Quilter")
        decoded_prompt = processor.tokenizer.decode(prompt_ids)

        self.assertListEqual(prompt_ids.tolist(), [50360, 1770, 13, 2264, 346, 353])
        self.assertEqual(decoded_prompt, "<|startofprev|> Mr. Quilter")

    def test_empty_get_prompt_ids(self):
        processor = WhisperProcessor(tokenizer=self.get_tokenizer(), feature_extractor=self.get_feature_extractor())
        prompt_ids = processor.get_prompt_ids("")
        decoded_prompt = processor.tokenizer.decode(prompt_ids)

        self.assertListEqual(prompt_ids.tolist(), [50360, 220])
        self.assertEqual(decoded_prompt, "<|startofprev|> ")

    def test_get_prompt_ids_with_special_tokens(self):
        processor = WhisperProcessor(tokenizer=self.get_tokenizer(), feature_extractor=self.get_feature_extractor())

        def _test_prompt_error_raised_helper(prompt, special_token):
            with pytest.raises(ValueError) as excinfo:
                processor.get_prompt_ids(prompt)
            expected = f"Encountered text in the prompt corresponding to disallowed special token: {special_token}."
            self.assertEqual(expected, str(excinfo.value))

        _test_prompt_error_raised_helper("<|startofprev|> test", "<|startofprev|>")
        _test_prompt_error_raised_helper("test <|notimestamps|>", "<|notimestamps|>")
        _test_prompt_error_raised_helper("test <|zh|> test <|transcribe|>", "<|zh|>")
2acedf472 feat: Whisper prompting (#22496)
8d9c3836b Add clean_up_tokenization_spaces to config (#22341)
132545910 Refactor whisper asr pipeline to include language too. (#21427)
deafc2438 Add WhisperTokenizerFast (#21222)
2acedf472 feat: Whisper prompting (#22496)
 .../models/whisper/modeling_whisper.py             | 75 +++++++++++++----
 .../models/whisper/processing_whisper.py           |  4 +
 .../models/whisper/tokenization_whisper.py         | 30 +++++++
 .../models/whisper/tokenization_whisper_fast.py    | 32 ++++++++
 tests/models/whisper/test_modeling_whisper.py      | 96 ++++++++++++++++++++++
 tests/models/whisper/test_processor_whisper.py     | 31 +++++++
 6 files changed, 253 insertions(+), 15 deletions(-)
models--openai--whisper-small.en
models--openai--whisper-tiny
version.txt

~~~

**Result 6**

~~~
exit code 0, 3.5s
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possible. If you want to force a new download, use `force_download=True`.
  warnings.warn(
{} izer 'Hello, world!' get [50361, 2425, 11, 1002, 0]
{} izer 'Hello, world!' space [50361, 2425, 11, 1002, 0]
{} izer '' get [50361, 220]
{} izer '' space [50361, 220]
{} izer '  Mr. Quilter \n' get [50361, 2221, 13, 2326, 388, 391]
{} izer '  Mr. Quilter \n' space [50361, 2221, 13, 2326, 388, 391]
{} izer '<|startofprev|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startofprev|>.')
{} izer '<|startofprev|>' space [50361, 50361]
{} izer '<|startoftranscript|> hi' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startoftranscript|>.')
{} izer '<|startoftranscript|> hi' space [50361, 50258, 4954]
{} izer 'hi <|endoftext|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|endoftext|>.')
{} izer 'hi <|endoftext|>' space [50361, 4879, 220, 50257]
{} izer '<|0.00|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|0.00|>.')
{} izer '<|0.00|>' space [50361, 50364]
{} izer '郷さん' get [50361, 220, 11178, 115, 15567]
{} izer '郷さん' space [50361, 220, 11178, 115, 15567]
{} izer '<|en|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|en|>.')
{} izer '<|en|>' space [50361, 50259]
{} Fast 'Hello, world!' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast 'Hello, world!' space [50361, 2425, 11, 1002, 0]
{} Fast '' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '' space [50361, 220]
{} Fast '  Mr. Quilter \n' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '  Mr. Quilter \n' space [50361, 2221, 13, 2326, 388, 391]
{} Fast '<|startofprev|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '<|startofprev|>' space [50361, 220, 50361]
{} Fast '<|startoftranscript|> hi' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '<|startoftranscript|> hi' space [50361, 220, 50258, 4879]
{} Fast 'hi <|endoftext|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast 'hi <|endoftext|>' space [50361, 4879, 220, 50257]
{} Fast '<|0.00|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '<|0.00|>' space [50361, 220, 50364]
{} Fast '郷さん' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '郷さん' space [50361, 220, 11178, 115, 15567]
{} Fast '<|en|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{} Fast '<|en|>' space [50361, 220, 50259]

{'add_prefix_space': True} izer 'Hello, world!' get [50361, 2425, 11, 1002, 0]
{'add_prefix_space': True} izer 'Hello, world!' space [50361, 220, 2425, 11, 1002, 0]
{'add_prefix_space': True} izer '' get [50361, 220]
{'add_prefix_space': True} izer '' space [50361, 220, 220]
{'add_prefix_space': True} izer '  Mr. Quilter \n' get [50361, 2221, 13, 2326, 388, 391]
{'add_prefix_space': True} izer '  Mr. Quilter \n' space [50361, 220, 2221, 13, 2326, 388, 391]
{'add_prefix_space': True} izer '<|startofprev|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startofprev|>.')
{'add_prefix_space': True} izer '<|startofprev|>' space [50361, 50361]
{'add_prefix_space': True} izer '<|startoftranscript|> hi' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startoftranscript|>.')
{'add_prefix_space': True} izer '<|startoftranscript|> hi' space [50361, 50258, 4954]
{'add_prefix_space': True} izer 'hi <|endoftext|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|endoftext|>.')
{'add_prefix_space': True} izer 'hi <|endoftext|>' space [50361, 220, 4879, 220, 50257]
{'add_prefix_space': True} izer '<|0.00|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|0.00|>.')
{'add_prefix_space': True} izer '<|0.00|>' space [50361, 50364]
{'add_prefix_space': True} izer '郷さん' get [50361, 220, 11178, 115, 15567]
{'add_prefix_space': True} izer '郷さん' space [50361, 220, 220, 11178, 115, 15567]
{'add_prefix_space': True} izer '<|en|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|en|>.')
{'add_prefix_space': True} izer '<|en|>' space [50361, 50259]
{'add_prefix_space': True} Fast 'Hello, world!' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast 'Hello, world!' space [50361, 2425, 11, 1002, 0]
{'add_prefix_space': True} Fast '' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '' space [50361, 220]
{'add_prefix_space': True} Fast '  Mr. Quilter \n' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '  Mr. Quilter \n' space [50361, 2221, 13, 2326, 388, 391]
{'add_prefix_space': True} Fast '<|startofprev|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '<|startofprev|>' space [50361, 220, 50361]
{'add_prefix_space': True} Fast '<|startoftranscript|> hi' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '<|startoftranscript|> hi' space [50361, 220, 50258, 4879]
{'add_prefix_space': True} Fast 'hi <|endoftext|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast 'hi <|endoftext|>' space [50361, 4879, 220, 50257]
{'add_prefix_space': True} Fast '<|0.00|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '<|0.00|>' space [50361, 220, 50364]
{'add_prefix_space': True} Fast '郷さん' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '郷さん' space [50361, 220, 11178, 115, 15567]
{'add_prefix_space': True} Fast '<|en|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'add_prefix_space': True} Fast '<|en|>' space [50361, 220, 50259]

{'language': 'en', 'task': 'transcribe'} izer 'Hello, world!' get [50361, 2425, 11, 1002, 0]
{'language': 'en', 'task': 'transcribe'} izer 'Hello, world!' space [50361, 2425, 11, 1002, 0]
{'language': 'en', 'task': 'transcribe'} izer '' get [50361, 220]
{'language': 'en', 'task': 'transcribe'} izer '' space [50361, 220]
{'language': 'en', 'task': 'transcribe'} izer '  Mr. Quilter \n' get [50361, 2221, 13, 2326, 388, 391]
{'language': 'en', 'task': 'transcribe'} izer '  Mr. Quilter \n' space [50361, 2221, 13, 2326, 388, 391]
{'language': 'en', 'task': 'transcribe'} izer '<|startofprev|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startofprev|>.')
{'language': 'en', 'task': 'transcribe'} izer '<|startofprev|>' space [50361, 50361]
{'language': 'en', 'task': 'transcribe'} izer '<|startoftranscript|> hi' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|startoftranscript|>.')
{'language': 'en', 'task': 'transcribe'} izer '<|startoftranscript|> hi' space [50361, 50258, 4954]
{'language': 'en', 'task': 'transcribe'} izer 'hi <|endoftext|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|endoftext|>.')
{'language': 'en', 'task': 'transcribe'} izer 'hi <|endoftext|>' space [50361, 4879, 220, 50257]
{'language': 'en', 'task': 'transcribe'} izer '<|0.00|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|0.00|>.')
{'language': 'en', 'task': 'transcribe'} izer '<|0.00|>' space [50361, 50364]
{'language': 'en', 'task': 'transcribe'} izer '郷さん' get [50361, 220, 11178, 115, 15567]
{'language': 'en', 'task': 'transcribe'} izer '郷さん' space [50361, 220, 11178, 115, 15567]
{'language': 'en', 'task': 'transcribe'} izer '<|en|>' get ValueError('Encountered text in the prompt corresponding to disallowed special token: <|en|>.')
{'language': 'en', 'task': 'transcribe'} izer '<|en|>' space [50361, 50259]
{'language': 'en', 'task': 'transcribe'} Fast 'Hello, world!' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast 'Hello, world!' space [50361, 2425, 11, 1002, 0]
{'language': 'en', 'task': 'transcribe'} Fast '' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '' space [50361, 220]
{'language': 'en', 'task': 'transcribe'} Fast '  Mr. Quilter \n' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '  Mr. Quilter \n' space [50361, 2221, 13, 2326, 388, 391]
{'language': 'en', 'task': 'transcribe'} Fast '<|startofprev|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '<|startofprev|>' space [50361, 220, 50361]
{'language': 'en', 'task': 'transcribe'} Fast '<|startoftranscript|> hi' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '<|startoftranscript|> hi' space [50361, 220, 50258, 4879]
{'language': 'en', 'task': 'transcribe'} Fast 'hi <|endoftext|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast 'hi <|endoftext|>' space [50361, 4879, 220, 50257]
{'language': 'en', 'task': 'transcribe'} Fast '<|0.00|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '<|0.00|>' space [50361, 220, 50364]
{'language': 'en', 'task': 'transcribe'} Fast '郷さん' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '郷さん' space [50361, 220, 11178, 115, 15567]
{'language': 'en', 'task': 'transcribe'} Fast '<|en|>' get TypeError("PreTrainedTokenizerFast._batch_encode_plus() got an unexpected keyword argument 'add_prefix_space'")
{'language': 'en', 'task': 'transcribe'} Fast '<|en|>' space [50361, 220, 50259]


~~~

**Solver note**

~~~
The naive `" " + text` swap fixes the fast tokenizer but would add a double space in the slow one when `add_prefix_space=True`. I'm writing tests for that case before applying the fix.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/models/whisper/test_tokenization_whisper.py",
 "old": "            rust_tokenizer.decode(encoded_input, skip_special_tokens=True), expected_without_special_tokens\n        )\n\n",
 "new": "            rust_tokenizer.decode(encoded_input, skip_special_tokens=True), expected_without_special_tokens\n        )\n\n    def test_fast_tokenizer_get_prompt_ids(self):\n        # the prompt is always encoded with exactly one leading space, however the tokenizer was initialized\n        expected_ids = {\n            \"Hello, world!\": [50361, 2425, 11, 1002, 0],\n            \"  Mr. Quilter \\n\": [50361, 2221, 13, 2326, 388, 391],\n            \"郷さん\": [50361, 220, 11178, 115, 15567],\n            \"\": [50361, 220],\n        }\n        for kwargs in ({}, {\"add_prefix_space\": True}, {\"language\": \"english\", \"task\": \"transcribe\"}):\n            for tokenizer in (self.get_tokenizer(**kwargs), self.get_rust_tokenizer(**kwargs)):\n                for prompt, expected in expected_ids.items():\n                    with self.subTest(tokenizer=tokenizer.__class__.__name__, prompt=prompt, **kwargs):\n                        prompt_ids = tokenizer.get_prompt_ids(prompt)\n                        self.assertIsInstance(prompt_ids, np.ndarray)\n                        self.assertListEqual(prompt_ids.tolist(), expected)\n\n    @require_torch\n    def test_get_prompt_ids_return_tensors_pt(self):\n        for tokenizer in (self.get_tokenizer(), self.get_rust_tokenizer()):\n            with self.subTest(tokenizer=tokenizer.__class__.__name__):\n                prompt_ids = tokenizer.get_prompt_ids(\"Hello, world!\", return_tensors=\"pt\")\n                self.assertEqual(prompt_ids.__class__.__name__, \"Tensor\")\n                self.assertListEqual(prompt_ids.tolist(), [50361, 2425, 11, 1002, 0])\n\n    def test_get_prompt_ids_with_special_tokens(self):\n        for tokenizer in (self.get_tokenizer(), self.get_rust_tokenizer()):\n            for prompt, special_token in (\n                (\"<|startofprev|> test\", \"<|startofprev|>\"),\n                (\"test <|notimestamps|>\", \"<|notimestamps|>\"),\n                (\"test <|zh|> test <|transcribe|>\", \"<|zh|>\"),\n            ):\n                with self.subTest(tokenizer=tokenizer.__class__.__name__, prompt=prompt):\n                    with self.assertRaises(ValueError) as context:\n                        tokenizer.get_prompt_ids(prompt)\n                    self.assertEqual(\n                        f\"Encountered text in the prompt corresponding to disallowed special token: {special_token}.\",\n                        str(context.exception),\n                    )\n\n"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/models/whisper/test_tokenization_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/models/whisper/test_tokenization_whisper.py",
 "old": "import unittest\n\nfrom transformers.models.whisper import WhisperTokenizer, WhisperTokenizerFast\nfrom transformers.models.whisper.tokenization_whisper import _find_longest_common_sequence\nfrom transformers.testing_utils import slow\n",
 "new": "import unittest\n\nimport numpy as np\n\nfrom transformers.models.whisper import WhisperTokenizer, WhisperTokenizerFast\nfrom transformers.models.whisper.tokenization_whisper import _find_longest_common_sequence\nfrom transformers.testing_utils import require_torch, slow\n"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/models/whisper/test_tokenization_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/whisper/test_tokenization_whisper.py -k \"prompt\" 2>&1 | tail -15",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 17.9s
    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_fast_tokenizer_get_prompt_ids
tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_prompt_ids_return_tensors_pt
tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_prompt_ids_with_special_tokens
tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_skip_special_tokens_skips_prompt_ids
  /usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possible. If you want to force a new download, use `force_download=True`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_fast_tokenizer_get_prompt_ids
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_prompt_ids_return_tensors_pt
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_prompt_ids_with_special_tokens
3 failed, 1 passed, 99 deselected, 5 warnings in 9.80s

~~~

**Assistant**

~~~
They fail with the issue's `TypeError`. Next is the fix, in the fast tokenizer only.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/models/whisper/tokenization_whisper_fast.py",
 "old": "    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_prompt_ids\n    def get_prompt_ids(self, text: str, return_tensors=\"np\"):\n        \"\"\"Converts prompt text to IDs that can be passed to [`~WhisperForConditionalGeneration.generate`].\"\"\"\n        batch_encoding = self(\"<|startofprev|>\", text.strip(), add_prefix_space=True, add_special_tokens=False)\n",
 "new": "    def get_prompt_ids(self, text: str, return_tensors=\"np\"):\n        \"\"\"Converts prompt text to IDs that can be passed to [`~WhisperForConditionalGeneration.generate`].\"\"\"\n        # Unlike the slow tokenizer, fast tokenizers don't accept `add_prefix_space` when called, so the space is added\n        # to the text directly. It is not duplicated if the tokenizer was initialized with `add_prefix_space=True`.\n        batch_encoding = self(\"<|startofprev|>\", \" \" + text.strip(), add_special_tokens=False)\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/models/whisper/tokenization_whisper_fast.py (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/whisper/test_tokenization_whisper.py tests/models/whisper/test_processor_whisper.py 2>&1 | tail -12; git stash -q; python -m pytest -q tests/models/whisper/test_tokenization_whisper.py tests/models/whisper/test_processor_whisper.py 2>&1 | tail -6; git stash pop; python utils/check_copies.py; black --check src/transformers/models/whisper tests/models/whisper; ruff src/transformers/models/whisper tests/models/whisper; git diff --stat",
 "timeout_s": 1500
}
~~~

**Result 11**

~~~
exit code 0, 376.9s
  /testbed/src/transformers/tokenization_utils_base.py:2382: UserWarning: `max_length` is ignored when `padding`=`True` and there is no truncation strategy. To pad to max length, use `padding='max_length'`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_clean_up_tokenization_spaces
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_full_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_vocab
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_output_offsets
FAILED tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_offset_decoding
FAILED tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_equivalence
6 failed, 92 passed, 15 skipped, 101 warnings in 107.37s (0:01:47)
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_full_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_get_vocab
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_output_offsets
FAILED tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_offset_decoding
FAILED tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_equivalence
6 failed, 89 passed, 15 skipped, 98 warnings in 204.42s (0:03:24)
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   src/transformers/models/whisper/tokenization_whisper_fast.py
	modified:   tests/models/whisper/test_tokenization_whisper.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (88257a9a2ab0c089e39b42a4871d4293fbf49fad)
All done! ✨ 🍰 ✨
18 files would be left unchanged.
/usr/bin/bash: line 1: ruff: command not found
 .../models/whisper/tokenization_whisper_fast.py    |  5 ++-
 tests/models/whisper/test_tokenization_whisper.py  | 43 +++++++++++++++++++++-
 2 files changed, 45 insertions(+), 3 deletions(-)

~~~

**Assistant**

~~~
`WhisperTokenizerFast.get_prompt_ids` no longer throws, and it returns the same IDs as the slow tokenizer for ordinary text prompts. The issue's `"Hello, world!"` example gives `[50361, 2425, 11, 1002, 0]` from both.

**The fix:** in `tokenization_whisper_fast.py`, the leading space is now added to the text itself, as the issue suggests, instead of passing `add_prefix_space=True`, which fast tokenizers reject.

**Slow tokenizer unchanged:** the same edit there would have put two spaces before the prompt when the tokenizer is created with `add_prefix_space=True`. Because the two methods now differ, I removed the "Copied from" marker on the fast one; `utils/check_copies.py` passes.

**Tests:** I added cases to `test_tokenization_whisper.py`, run on both tokenizers, and they all pass:
- normal, padded, non-Latin and empty prompts
- tokenizers created with `add_prefix_space` or a language and task
- PyTorch output
- the error for special tokens in a prompt

In the Whisper tokenizer and processor test files, 6 other tests fail, and 6 also fail without my changes. `ruff` isn't installed here, so I couldn't run it; `black` passes.

**Not changed:**
- **`add_prefix_space` at call time:** other fast tokenizers, such as `GPT2TokenizerFast`, still reject it, so the issue's second example still errors. You can set it when creating the tokenizer instead. Accepting it per call would be a wider API decision affecting about 20 models.
- **Possible separate bug:** from reading the code, `WhisperTokenizerFast.decode(..., output_offsets=True)` looks like it can fail with a `KeyError` on `skip_special_tokens`. I didn't run it to confirm.
~~~

Session completed.
