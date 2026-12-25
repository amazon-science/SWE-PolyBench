# huggingface__transformers-6098

Local evaluation result: resolved.

Submitted patch SHA-256: `4766f8cee2f3b82df201a1e5da139c3e8de366b001dbb0c56420ca8f7afb0c57`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls src/transformers | grep -i bart; cat src/transformers/tokenization_mbart*.py src/transformers/tokenization_bart.py; cat tests/test_tokenization_mbart.py; grep -rn "MBartTokenizer\|250001\|250026" --include=* -r src tests docs examples | grep -v "^src/transformers/tokenization_"
~~~

**Result 1**

~~~
exit code 0, 0.3s
dafa296c [s2s] Delete useless method, log tokens_per_batch (#6081)
dc4755c6 create model-card for lordtt13/emo-mobilebert (#6030)
28931f81 Fix #6092 (#6093)
configuration_bart.py
convert_bart_original_pytorch_checkpoint_to_pytorch.py
modeling_bart.py
tokenization_bart.py
/usr/bin/cat: 'src/transformers/tokenization_mbart*.py': No such file or directory
# coding=utf-8
# Copyright 2020 The Facebook AI Research Team Authors and The HuggingFace Inc. team.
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

import logging
from typing import List, Optional

from .tokenization_roberta import RobertaTokenizer, RobertaTokenizerFast
from .tokenization_utils import BatchEncoding
from .tokenization_xlm_roberta import XLMRobertaTokenizer


logger = logging.getLogger(__name__)


# vocab and merges same as roberta
vocab_url = "https://s3.amazonaws.com/models.huggingface.co/bert/roberta-large-vocab.json"
merges_url = "https://s3.amazonaws.com/models.huggingface.co/bert/roberta-large-merges.txt"
_all_bart_models = [
    "facebook/bart-base",
    "facebook/bart-large",
    "facebook/bart-large-mnli",
    "facebook/bart-large-cnn",
    "facebook/bart-large-xsum",
    "yjernite/bart_eli5",
]


class BartTokenizer(RobertaTokenizer):
    # merges and vocab same as Roberta
    max_model_input_sizes = {m: 1024 for m in _all_bart_models}
    pretrained_vocab_files_map = {
        "vocab_file": {m: vocab_url for m in _all_bart_models},
        "merges_file": {m: merges_url for m in _all_bart_models},
    }


class BartTokenizerFast(RobertaTokenizerFast):
    # merges and vocab same as Roberta
    max_model_input_sizes = {m: 1024 for m in _all_bart_models}
    pretrained_vocab_files_map = {
        "vocab_file": {m: vocab_url for m in _all_bart_models},
        "merges_file": {m: merges_url for m in _all_bart_models},
    }


_all_mbart_models = ["facebook/mbart-large-en-ro", "facebook/mbart-large-cc25"]
SPM_URL = "https://s3.amazonaws.com/models.huggingface.co/bert/facebook/mbart-large-en-ro/sentence.bpe.model"

FAIRSEQ_LANGUAGE_CODES = [
    "ar_AR",
    "cs_CZ",
    "de_DE",
    "en_XX",
    "es_XX",
    "et_EE",
    "fi_FI",
    "fr_XX",
    "gu_IN",
    "hi_IN",
    "it_IT",
    "ja_XX",
    "kk_KZ",
    "ko_KR",
    "lt_LT",
    "lv_LV",
    "my_MM",
    "ne_NP",
    "nl_XX",
    "ro_RO",
    "ru_RU",
    "si_LK",
    "tr_TR",
    "vi_VN",
    "zh_CN",
]


class MBartTokenizer(XLMRobertaTokenizer):
    """
    This inherits from XLMRobertaTokenizer. ``prepare_translation_batch`` should be used to encode inputs.
    Other tokenizer methods like ``encode`` do not work properly.
    The tokenization method is ``<tokens> <eos> <language code>`` for source language documents, and
    ``<language code> <tokens> <eos>``` for target language documents.

    Examples::

        >>> from transformers import MBartTokenizer
        >>> tokenizer = MBartTokenizer.from_pretrained('facebook/mbart-large-en-ro')
        >>> example_english_phrase = " UN Chief Says There Is No Military Solution in Syria"
        >>> expected_translation_romanian = "Şeful ONU declară că nu există o soluţie militară în Siria"
        >>> batch: dict = tokenizer.prepare_translation_batch(
        ...     example_english_phrase, src_lang="en_XX", tgt_lang="ro_RO", tgt_texts=expected_translation_romanian
        ... )

    """

    vocab_files_names = {"vocab_file": "sentencepiece.bpe.model"}
    max_model_input_sizes = {m: 1024 for m in _all_mbart_models}
    pretrained_vocab_files_map = {"vocab_file": {m: SPM_URL for m in _all_mbart_models}}

    prefix_tokens: List[int] = []
    suffix_tokens: List[int] = []

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.sp_model_size = len(self.sp_model)
        self.lang_code_to_id = {
            code: self.sp_model_size + i + self.fairseq_offset for i, code in enumerate(FAIRSEQ_LANGUAGE_CODES)
        }
        self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}
        self.cur_lang_code = self.lang_code_to_id["en_XX"]

        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)
        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
        self._additional_special_tokens = list(self.lang_code_to_id.keys())
        self.set_src_lang_special_tokens(kwargs.get("src_lang", "en_XX"))

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks
        by concatenating and adding special tokens. The special tokens depend on calling set_lang.
        An MBART sequence has the following format, where ``X`` represents the sequence:
        - ``input_ids`` (for encoder) ``X [eos, src_lang_code]``
        - ``decoder_input_ids``: (for decoder) ``[tgt_lang_code] X [eos]``
        BOS is never used.
        Pairs of sequences are not the expected use case, but they will be handled without a separator.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs to which the special tokens will be added
            token_ids_1 (:obj:`List[int]`, `optional`, defaults to :obj:`None`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: list of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
        """
        if token_ids_1
...[3314 characters omitted]...
,
            return_tensors=return_tensors,
            max_length=max_length,
            padding=padding,
            truncation=True,
            **kwargs,
        )
        if tgt_texts is None:
            return model_inputs
        # Process tgt_texts
        if max_target_length is None:
            max_target_length = max_length
        self.set_tgt_lang_special_tokens(tgt_lang)
        decoder_inputs: BatchEncoding = self(
            tgt_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            padding=padding,
            max_length=max_target_length,
            truncation=True,
            **kwargs,
        )
        for k, v in decoder_inputs.items():
            model_inputs[f"decoder_{k}"] = v

        self.set_src_lang_special_tokens(src_lang)  # sets to src_lang
        return model_inputs

    def set_src_lang_special_tokens(self, src_lang) -> None:
        """Reset the special tokens to the source lang setting. No prefix and suffix=[eos, cur_lang_code]."""
        self.cur_lang_code = self.lang_code_to_id[src_lang]
        self.prefix_tokens = []
        self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]

    def set_tgt_lang_special_tokens(self, lang: str) -> None:
        """Reset the special tokens to the target language setting. Prefix [tgt_lang_code], suffix =[eos]."""
        self.cur_lang_code = self.lang_code_to_id[lang]
        self.prefix_tokens = [self.cur_lang_code]
        self.suffix_tokens = [self.eos_token_id]
import unittest

from transformers import AutoTokenizer, BatchEncoding, MBartTokenizer
from transformers.testing_utils import require_torch

from .test_tokenization_common import TokenizerTesterMixin
from .test_tokenization_xlm_roberta import SAMPLE_VOCAB, SPIECE_UNDERLINE


EN_CODE = 250004
RO_CODE = 250020


class MBartTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = MBartTokenizer

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_full_tokenizer(self):
        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)

        tokens = tokenizer.tokenize("This is a test")
        self.assertListEqual(tokens, ["▁This", "▁is", "▁a", "▁t", "est"])

        self.assertListEqual(
            tokenizer.convert_tokens_to_ids(tokens),
            [value + tokenizer.fairseq_offset for value in [285, 46, 10, 170, 382]],
        )

        tokens = tokenizer.tokenize("I was born in 92000, and this is falsé.")
        self.assertListEqual(
            tokens,
            [
                SPIECE_UNDERLINE + "I",
                SPIECE_UNDERLINE + "was",
                SPIECE_UNDERLINE + "b",
                "or",
                "n",
                SPIECE_UNDERLINE + "in",
                SPIECE_UNDERLINE + "",
                "9",
                "2",
                "0",
                "0",
                "0",
                ",",
                SPIECE_UNDERLINE + "and",
                SPIECE_UNDERLINE + "this",
                SPIECE_UNDERLINE + "is",
                SPIECE_UNDERLINE + "f",
                "al",
                "s",
                "é",
                ".",
            ],
        )
        ids = tokenizer.convert_tokens_to_ids(tokens)
        self.assertListEqual(
            ids,
            [
                value + tokenizer.fairseq_offset
                for value in [8, 21, 84, 55, 24, 19, 7, 2, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 2, 4]
                #                                       ^ unk: 2 + 1 = 3                  unk: 2 + 1 = 3 ^
            ],
        )

        back_tokens = tokenizer.convert_ids_to_tokens(ids)
        self.assertListEqual(
            back_tokens,
            [
                SPIECE_UNDERLINE + "I",
                SPIECE_UNDERLINE + "was",
                SPIECE_UNDERLINE + "b",
                "or",
                "n",
                SPIECE_UNDERLINE + "in",
                SPIECE_UNDERLINE + "",
                "<unk>",
                "2",
                "0",
                "0",
                "0",
                ",",
                SPIECE_UNDERLINE + "and",
                SPIECE_UNDERLINE + "this",
                SPIECE_UNDERLINE + "is",
                SPIECE_UNDERLINE + "f",
                "al",
                "s",
                "<unk>",
                ".",
            ],
        )


@require_torch
class MBartEnroIntegrationTest(unittest.TestCase):
    checkpoint_name = "facebook/mbart-large-en-ro"
    src_text = [
        " UN Chief Says There Is No Military Solution in Syria",
        """ Secretary-General Ban Ki-moon says his response to Russia's stepped up military support for Syria is that "there is no military solution" to the nearly five-year conflict and more weapons will only worsen the violence and misery for millions of people.""",
    ]
    tgt_text = [
        "Şeful ONU declară că nu există o soluţie militară în Siria",
        'Secretarul General Ban Ki-moon declară că răspunsul său la intensificarea sprijinului militar al Rusiei pentru Siria este că "nu există o soluţie militară" la conflictul de aproape cinci ani şi că noi arme nu vor face decât să înrăutăţească violenţele şi mizeria pentru milioane de oameni.',
    ]
    expected_src_tokens = [8274, 127873, 25916, 7, 8622, 2071, 438, 67485, 53, 187895, 23, 51712, 2, EN_CODE]

    @classmethod
    def setUpClass(cls):
        cls.tokenizer: MBartTokenizer = AutoTokenizer.from_pretrained(cls.checkpoint_name)
        cls.pad_token_id = 1
        return cls

    def check_language_codes(self):
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["ar_AR"], 250001)
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["en_EN"], 250004)
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["ro_RO"], 250020)

    def test_enro_tokenizer_prepare_translation_batch(self):
        batch = self.tokenizer.prepare_translation_batch(
            self.src_text, tgt_texts=self.tgt_text, max_length=len(self.expected_src_tokens),
        )
        self.assertIsInstance(batch, BatchEncoding)

        self.assertEqual((2, 14), batch.input_ids.shape)
        self.assertEqual((2, 14), batch.attention_mask.shape)
        result = batch.input_ids.tolist()[0]
        self.assertListEqual(self.expected_src_tokens, result)
        self.assertEqual(2, batch.decoder_input_ids[0, -1])  # EOS
        # Test that special tokens are reset
        self.assertEqual(self.tokenizer.prefix_tokens, [])
        self.assertEqual(self.tokenizer.suffix_tokens, [self.tokenizer.eos_token_id, EN_CODE])

    def test_max_target_length(self):

        batch = self.tokenizer.prepare_translation_batch(
            self.src_text, tgt_texts=self.tgt_text, max_length=3, max_target_length=10
        )
        self.assertEqual(batch.input_ids.shape[1], 3)
        self.assertEqual(batch.decoder_input_ids.shape[1], 10)
        # max_target_length will default to max_length if not specified
        batch = self.tokenizer.prepare_translation_batch(self.src_text, tgt_texts=self.tgt_text, max_length=3)
        self.assertEqual(batch.input_ids.shape[1], 3)
        self.assertEqual(batch.decoder_input_ids.shape[1], 3)

    def test_enro_tokenizer_batch_encode_plus(self):
        ids = self.tokenizer.batch_encode_plus(self.src_text).input_ids[0]
        self.assertListEqual(self.expected_src_tokens, ids)

    def test_enro_tokenizer_decode_ignores_language_codes(self):
        self.assertIn(RO_CODE, self.tokenizer.all_special_ids)
        generated_ids = [RO_CODE, 884, 9019, 96, 9, 916, 86792, 36, 18743, 15596, 5, 2]
        result = self.tokenizer.decode(generated_ids, skip_special_tokens=True)
        expected_romanian = self.tokenizer.decode(generated_ids[1:], skip_special_tokens=True)
        self.assertEqual(result, expected_romanian)
        self.assertNotIn(self.tokenizer.eos_token, result)

    def test_enro_tokenizer_truncation(self):
        src_text = ["this is gunna be a long sentence " * 20]
        assert isinstance(src_text[0], str)
        desired_max_length = 10
        ids = self.tokenizer.prepare_translation_batch(
            src_text, return_tensors=None, max_length=desired_max_length
        ).input_ids[0]
        self.assertEqual(ids[-2], 2)
        self.assertEqual(ids[-1], EN_CODE)
        self.assertEqual(len(ids), desired_max_length)
src/transformers/__init__.py:127:from .tokenization_bart import BartTokenizer, BartTokenizerFast, MBartTokenizer
tests/test_tokenization_mbart.py:3:from transformers import AutoTokenizer, BatchEncoding, MBartTokenizer
tests/test_tokenization_mbart.py:15:    tokenizer_class = MBartTokenizer
tests/test_tokenization_mbart.py:21:        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)
tests/test_tokenization_mbart.py:25:        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)
tests/test_tokenization_mbart.py:116:        cls.tokenizer: MBartTokenizer = AutoTokenizer.from_pretrained(cls.checkpoint_name)
tests/test_tokenization_mbart.py:121:        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["ar_AR"], 250001)
docs/source/model_doc/bart.rst:42:MBartTokenizer
docs/source/model_doc/bart.rst:45:.. autoclass:: transformers.MBartTokenizer
examples/seq2seq/test_seq2seq_examples.py:15:from transformers import AutoModelForSeq2SeqLM, AutoTokenizer, MBartTokenizer
examples/seq2seq/test_seq2seq_examples.py:299:    tokenizer = MBartTokenizer.from_pretrained(MBART_TINY)
examples/seq2seq/finetune.py:17:from transformers import MBartTokenizer, T5ForConditionalGeneration, get_linear_schedule_with_warmup
examples/seq2seq/finetune.py:108:        if self.model.config.decoder_start_token_id is None and isinstance(self.tokenizer, MBartTokenizer):
examples/seq2seq/finetune.py:111:        if isinstance(self.tokenizer, MBartTokenizer):

~~~

#### 2. bash

~~~
cd /testbed; cat src/transformers/tokenization_xlm_roberta.py; git log --oneline -- tests/test_tokenization_mbart.py tests/test_modeling_mbart.py | head; python -c 'import transformers; print(transformers.__file__)'; ls ~/.cache/torch/transformers 2>/dev/null | head
~~~

**Result 2**

~~~
exit code 0, 10.5s
# coding=utf-8
# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.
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
# limitations under the License
""" Tokenization classes for XLM-RoBERTa model."""


import logging
import os
from shutil import copyfile
from typing import List, Optional

from .tokenization_utils import PreTrainedTokenizer
from .tokenization_xlnet import SPIECE_UNDERLINE


logger = logging.getLogger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "sentencepiece.bpe.model"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "xlm-roberta-base": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-base-sentencepiece.bpe.model",
        "xlm-roberta-large": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-large-sentencepiece.bpe.model",
        "xlm-roberta-large-finetuned-conll02-dutch": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-large-finetuned-conll02-dutch-sentencepiece.bpe.model",
        "xlm-roberta-large-finetuned-conll02-spanish": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-large-finetuned-conll02-spanish-sentencepiece.bpe.model",
        "xlm-roberta-large-finetuned-conll03-english": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-large-finetuned-conll03-english-sentencepiece.bpe.model",
        "xlm-roberta-large-finetuned-conll03-german": "https://s3.amazonaws.com/models.huggingface.co/bert/xlm-roberta-large-finetuned-conll03-german-sentencepiece.bpe.model",
    }
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "xlm-roberta-base": 512,
    "xlm-roberta-large": 512,
    "xlm-roberta-large-finetuned-conll02-dutch": 512,
    "xlm-roberta-large-finetuned-conll02-spanish": 512,
    "xlm-roberta-large-finetuned-conll03-english": 512,
    "xlm-roberta-large-finetuned-conll03-german": 512,
}


class XLMRobertaTokenizer(PreTrainedTokenizer):
    """
        Adapted from RobertaTokenizer and XLNetTokenizer
        SentencePiece based tokenizer. Peculiarities:

        - requires `SentencePiece <https://github.com/google/sentencepiece>`_

    This tokenizer inherits from :class:`~transformers.PreTrainedTokenizer` which contains most of the methods. Users
    should refer to the superclass for more information regarding methods.

    Args:
        vocab_file (:obj:`str`):
            Path to the vocabulary file.
        bos_token (:obj:`string`, `optional`, defaults to "<s>"):
            The beginning of sequence token that was used during pre-training. Can be used a sequence classifier token.

            .. note::

                When building a sequence using special tokens, this is not the token that is used for the beginning
                of sequence. The token used is the :obj:`cls_token`.
        eos_token (:obj:`string`, `optional`, defaults to "</s>"):
            The end of sequence token.

            .. note::

                When building a sequence using special tokens, this is not the token that is used for the end
                of sequence. The token used is the :obj:`sep_token`.
        sep_token (:obj:`string`, `optional`, defaults to "</s>"):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences
            for sequence classification or for a text and a question for question answering.
            It is also used as the last token of a sequence built with special tokens.
        cls_token (:obj:`string`, `optional`, defaults to "<s>"):
            The classifier token which is used when doing sequence classification (classification of the whole
            sequence instead of per-token classification). It is the first token of the sequence when built with
            special tokens.
        unk_token (:obj:`string`, `optional`, defaults to "<unk>"):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (:obj:`string`, `optional`, defaults to "<pad>"):
            The token used for padding, for example when batching sequences of different lengths.
        mask_token (:obj:`string`, `optional`, defaults to "<mask>"):
            The token used for masking values. This is the token used when training this model with masked language
            modeling. This is the token which the model will try to predict.
        additional_special_tokens (:obj:`List[str]`, `optional`, defaults to :obj:`["<s>NOTUSED", "</s>NOTUSED"]`):
            Additional special tokens used by the tokenizer.

    Attributes:
        sp_model (:obj:`SentencePieceProcessor`):
            The `SentencePiece` processor that is used for every conversion (string, tokens and IDs).
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["attention_mask"]

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        sep_token="</s>",
        cls_token="<s>",
        unk_token="<unk>",
        pad_token="<pad>",
        mask_token="<mask>",
        **kwargs
    ):
        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            **kwargs,
        )

        try:
            import sentencepiece as spm
        except ImportError:
            logger.warning(
                "You need to install SentencePiece to use XLMRobertaTokenizer: https://github.com/google/sentencepiece"
                "pip install sentencepiece"
            )
            raise

        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(str(vocab_file))
        self.vocab_file = vocab_file

        # Original fairseq vocab and spm vocab must be "aligned":
        # Vocab    |    0    |    1    |   2    |    3    |  4  |  5  |  6  |   7   |   8   |  9
        # -------- | ------- | ------- | ------ | ------- | --- | --- | --- | ----- | ----- | ----
        # fairseq  | '<s>'   | '<pad>' | '</s>' | '<unk>' | ',' | '.' | '▁' | 's'   | '▁de' | '-'
        # spm      | '<unk>' | '<s>'   | '</s>' | ','     | '.' | '▁' | 's' | '▁de' | '-'   | '▁a'

        # Mimic fairseq token-to-id alignment for the first 4 token
        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}

        # The first "real" token "," has position 4 in the original fairseq vocab and position 3 in the spm vocab
        self.fairseq_offset = 1

        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + self.fairseq_offset
        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        try:
            import sentencepiece as spm
        except ImportError:
            logger.warning(
                "You need to install SentencePiece to use XLMRobertaTokenizer: https://github.com/google/sentencepiece"
                "pip install sentencepiece"
            )
            raise
        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(self.vocab_file)

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks
        by concatenating and adding special tokens.
        A XLM-R sequence has the following format:

        - single sequence: ``<s> X </s>``
        - pair of sequences: ``<s> A </s></s> B </s>``

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs to which the special tokens will be added
            token_ids_1 (:obj:`List[int]`, `optional`, defaults to :obj:`None`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: list of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
        """

        if token_ids_1 is None:
            return [self.cls_token_id] + token_ids_0 + [self.sep_token_id]
        cls = [self.cls_token_id]
        sep = [self.sep_token_id]
        return cls + token_ids_0 + sep + sep + token_ids_1 + sep

    def get_special_tokens_mask(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """
        Retrieves sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer ``prepare_for_model`` methods.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of ids.
            token_ids_1 (:obj:`List[int]`, `optional`, defaults to :obj:`None`):
                Optional second list of IDs for sequence pairs.
            already_has_special_tokens (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Set to True if the token list is already formatted with special tokens for the model

        Returns:
            :obj:`List[int]`: A list of integers in the range [0, 1]: 1 for a special token, 0 for a sequence token.
        """

        if already_has_special_tokens:
            if token_ids_1 is not None:
                raise ValueError(
                    "You should not supply a second sequence if the provided sequence of "
                    "ids is already formated with special tokens for the model."
                )
            return list(map(lambda x: 1 if x in [self.sep_token_id, self.cls_token_id] else 0, token_ids_0))

        if token_ids_1 is None:
            return [1] + ([0] * len(token_ids_0)) + [1]
        return [1] + ([0] * len(token_ids_0)) + [1, 1] + ([0] * len(token_ids_1)) + [1]

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Creates a mask from the two sequences passed to be used in a sequence-pair classification task.
        XLM-R does not make use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of ids.
            token_ids_1 (:obj:`List[int]`, `optional`, defaults to :obj:`None`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: List of zeros.

        """

        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + sep + token_ids_1 + sep) * [0]

    @property
    def vocab_size(self):
        return len(self.sp_model) + self.fairseq_offset + 1  # Add the <mask> token

    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    def _tokenize(self, text):
        return self.sp_model.EncodeAsPieces(text)

    def _convert_token_to_id(self, token):
        """ Converts a token (str) in an id using the vocab. """
        if token in self.fairseq_tokens_to_ids:
            return self.fairseq_tokens_to_ids[token]
        spm_id = self.sp_model.PieceToId(token)

        # Need to return unknown token if the SP model returned 0
        return spm_id + self.fairseq_offset if spm_id else self.unk_token_id

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        if index in self.fairseq_ids_to_tokens:
            return self.fairseq_ids_to_tokens[index]
        return self.sp_model.IdToPiece(index - self.fairseq_offset)

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (strings for sub-words) in a single string."""
        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
        return out_string

    def save_vocabulary(self, save_directory):
        """
        Save the sentencepiece vocabulary (copy original file) and special tokens file to a directory.

        Args:
            save_directory (:obj:`str`):
                The directory in which to save the vocabulary.

        Returns:
            :obj:`Tuple(str)`: Paths to the files saved.
        """
        if not os.path.isdir(save_directory):
            logger.error("Vocabulary path ({}) should be a directory".format(save_directory))
            return
        out_vocab_file = os.path.join(save_directory, VOCAB_FILES_NAMES["vocab_file"])

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
            copyfile(self.vocab_file, out_vocab_file)

        return (out_vocab_file,)
3c7fbf35 MBART: support summarization tasks where max_src_len > max_tgt_len (#6003)
9827d666 MbartTokenizer: do not hardcode vocab size (#5998)
838950ee [fix] mbart_en_ro_generate test now identical to fairseq (#5731)
353b8f1e Add mbart-large-cc25, support translation finetuning (#5129)
2026-12-23 06:10:39.702051: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:10:40.502879: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:10:42.101023: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/testbed/src/transformers/__init__.py

~~~

**Solver note**

~~~
The parent class's `<mask>` token collides with the language-code slot, which also throws off `vocab_size`. I'm checking who depends on `vocab_size` and how the common tests exercise it next.


~~~

#### 3. bash

~~~
cd /testbed; grep -n "vocab_size\|len(self)\|len(tokenizer)\|added_tokens_encoder" src/transformers/tokenization_utils*.py tests/test_tokenization_common.py examples/seq2seq/*.py; grep -n "def _from_pretrained" -A150 src/transformers/tokenization_utils_base.py | sed -n '95,150p'; grep -n "def test_" tests/test_tokenization_common.py | wc -l; sed -n 105,160p src/transformers/tokenization_utils.py; grep -n "def _add_tokens" -A60 src/transformers/tokenization_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
src/transformers/tokenization_utils.py:161:        self.added_tokens_encoder: Dict[str, int] = {}
src/transformers/tokenization_utils.py:170:    def vocab_size(self) -> int:
src/transformers/tokenization_utils.py:179:        return self.added_tokens_encoder
src/transformers/tokenization_utils.py:183:        return self.vocab_size + len(self.added_tokens_encoder)
src/transformers/tokenization_utils.py:205:            model.resize_token_embeddings(len(tokenizer))  # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e. the length of the tokenizer.
src/transformers/tokenization_utils.py:223:        added_tok_encoder = dict((tok, len(self) + i) for i, tok in enumerate(tokens_to_add))
src/transformers/tokenization_utils.py:225:        self.added_tokens_encoder.update(added_tok_encoder)
src/transformers/tokenization_utils.py:395:        if token in self.added_tokens_encoder:
src/transformers/tokenization_utils.py:396:            return self.added_tokens_encoder[token]
src/transformers/tokenization_utils.py:698:            if token in self.added_tokens_encoder:
src/transformers/tokenization_utils_base.py:657:            model.resize_token_embeddings(len(tokenizer))  # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e. the length of the tokenizer.
src/transformers/tokenization_utils_base.py:712:            model.resize_token_embeddings(len(tokenizer))  # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e. the length of the tokenizer.
src/transformers/tokenization_utils_base.py:1054:    def max_len(self) -> int:
src/transformers/tokenization_utils_base.py:1324:                assert index == len(tokenizer), (
src/transformers/tokenization_utils_base.py:1326:                    f"Should have index {len(tokenizer)} but has index {index} in saved vocabulary."
src/transformers/tokenization_utils_fast.py:120:    def vocab_size(self) -> int:
src/transformers/tokenization_utils_fast.py:121:        return self._tokenizer.get_vocab_size(with_added_tokens=False)
src/transformers/tokenization_utils_fast.py:133:        return self._tokenizer.get_vocab_size(with_added_tokens=True)
tests/test_tokenization_common.py:76:        toks = [(i, tokenizer.decode([i], clean_up_tokenization_spaces=False)) for i in range(len(tokenizer))]
tests/test_tokenization_common.py:152:                        "added_tokens_encoder",
tests/test_tokenization_common.py:305:                vocab_size = tokenizer.vocab_size
tests/test_tokenization_common.py:306:                all_size = len(tokenizer)
tests/test_tokenization_common.py:308:                self.assertNotEqual(vocab_size, 0)
tests/test_tokenization_common.py:312:                # self.assertEqual(vocab_size, all_size)
tests/test_tokenization_common.py:316:                vocab_size_2 = tokenizer.vocab_size
tests/test_tokenization_common.py:317:                all_size_2 = len(tokenizer)
tests/test_tokenization_common.py:319:                self.assertNotEqual(vocab_size_2, 0)
tests/test_tokenization_common.py:320:                self.assertEqual(vocab_size, vocab_size_2)
tests/test_tokenization_common.py:327:                self.assertGreater(tokens[0], tokenizer.vocab_size - 1)
tests/test_tokenization_common.py:328:                self.assertGreater(tokens[-2], tokenizer.vocab_size - 1)
tests/test_tokenization_common.py:332:                vocab_size_3 = tokenizer.vocab_size
tests/test_tokenization_common.py:333:                all_size_3 = len(tokenizer)
tests/test_tokenization_common.py:335:                self.assertNotEqual(vocab_size_3, 0)
tests/test_tokenization_common.py:336:                self.assertEqual(vocab_size, vocab_size_3)
tests/test_tokenization_common.py:345:                self.assertGreater(tokens[0], tokenizer.vocab_size - 1)
tests/test_tokenization_common.py:347:                self.assertGreater(tokens[-2], tokenizer.vocab_size - 1)
tests/test_tokenization_common.py:1066:                self.assertEqual(len(vocab), len(tokenizer))
tests/test_tokenization_common.py:1075:                self.assertEqual(len(vocab), len(tokenizer))
tests/test_tokenization_common.py:1417:                    (model.get_input_embeddings().weight.shape[0] >= len(tokenizer))
tests/test_tokenization_common.py:1463:                assert model.config.vocab_size >= len(tokenizer)
examples/seq2seq/finetune.py:154:            assert lm_logits.shape[-1] == self.model.config.vocab_size
1242-
1243-        if all(full_file_name is None for full_file_name in resolved_vocab_files.values()):
1244-            raise EnvironmentError(
1245-                "Model name '{}' was not found in tokenizers model name list ({}). "
1246-                "We assumed '{}' was a path, a model identifier, or url to a directory containing vocabulary files "
1247-                "named {} but couldn't find such vocabulary files at this path or url.".format(
1248-                    pretrained_model_name_or_path,
1249-                    ", ".join(s3_models),
1250-                    pretrained_model_name_or_path,
1251-                    list(cls.vocab_files_names.values()),
1252-                )
1253-            )
1254-
1255-        for file_id, file_path in vocab_files.items():
1256-            if file_path == resolved_vocab_files[file_id]:
1257-                logger.info("loading file {}".format(file_path))
1258-            else:
1259-                logger.info("loading file {} from cache at {}".format(file_path, resolved_vocab_files[file_id]))
1260-
1261-        # Prepare tokenizer initialization kwargs
1262-        # Did we saved some inputs and kwargs to reload ?
1263-        tokenizer_config_file = resolved_vocab_files.pop("tokenizer_config_file", None)
1264-        if tokenizer_config_file is not None:
1265-            with open(tokenizer_config_file, encoding="utf-8") as tokenizer_config_handle:
1266-                init_kwargs = json.load(tokenizer_config_handle)
1267-            saved_init_inputs = init_kwargs.pop("init_inputs", ())
1268-            if not init_inputs:
1269-                init_inputs = saved_init_inputs
1270-        else:
1271-            init_kwargs = init_configuration
1272-
1273-        # Update with newly provided kwargs
1274-        init_kwargs.update(kwargs)
1275-
1276-        # Set max length if needed
1277-        if pretrained_model_name_or_path in cls.max_model_input_sizes:
1278-            # if we're using a pretrained model, ensure the tokenizer
1279-            # wont index sequences longer than the number of positional embeddings
1280-            model_max_length = cls.max_model_input_sizes[pretrained_model_name_or_path]
1281-            if model_max_length is not None and isinstance(model_max_length, (int, float)):
1282-                init_kwargs["model_max_length"] = min(init_kwargs.get("model_max_length", int(1e30)), model_max_length)
1283-
1284-        # Merge resolved_vocab_files arguments in init_kwargs.
1285-        added_tokens_file = resolved_vocab_files.pop("added_tokens_file", None)
1286-        for args_name, file_path in resolved_vocab_files.items():
1287-            if args_name not in init_kwargs:
1288-                init_kwargs[args_name] = file_path
1289-
1290-        # Instantiate tokenizer.
1291-        try:
1292-            tokenizer = cls(*init_inputs, **init_kwargs)
1293-        except OSError:
1294-            raise OSError(
1295-                "Unable to load vocabulary from file. "
1296-                "Please check that the provided vocabulary is accessible and not corrupted."
1297-            )
34
    have to handle the specific vocabulary augmentation methods of the various underlying
    dictionary structures (BPE, sentencepiece...).

    Class attributes (overridden by derived classes):

    - ``vocab_files_names``: a python ``dict`` with, as keys, the ``__init__`` keyword name of each vocabulary file
      required by the model, and as associated values, the filename for saving the associated file (string).
    - ``pretrained_vocab_files_map``: a python ``dict of dict`` the high-level keys
      being the ``__init__`` keyword name of each vocabulary file required by the model, the low-level being the
      `short-cut-names` (string) of the pretrained models with, as associated values, the `url` (string) to the
      associated pretrained vocabulary file.
    - ``max_model_input_sizes``: a python ``dict`` with, as keys, the `short-cut-names` (string) of the pretrained
      models, and as associated values, the maximum length of the sequence inputs of this model, or None if the
      model has no maximum input size.
    - ``pretrained_init_configuration``: a python ``dict`` with, as keys, the `short-cut-names` (string) of the
      pretrained models, and as associated values, a dictionnary of specific arguments to pass to the
      ``__init__``method of the tokenizer class for this pretrained model when loading the tokenizer with the
      ``from_pretrained()`` method.

    Args:
        - ``model_max_length``: (`Optional`) int: the maximum length in number of tokens for the inputs to the transformer model.
            When the tokenizer is loaded with `from_pretrained`, this will be set to the value stored for the associated
            model in ``max_model_input_sizes`` (see above). If no value is provided, will default to VERY_LARGE_INTEGER (`int(1e30)`).
            no associated max_length can be found in ``max_model_input_sizes``.
        - ``padding_side``: (`Optional`) string: the side on which the model should have padding applied.
            Should be selected between ['right', 'left']
        - ``model_input_names``: (`Optional`) List[string]: the list of the forward pass inputs accepted by the
            model ("token_type_ids", "attention_mask"...).
        - ``bos_token``: (`Optional`) string: a beginning of sentence token.
            Will be associated to ``self.bos_token`` and ``self.bos_token_id``
        - ``eos_token``: (`Optional`) string: an end of sentence token.
            Will be associated to ``self.eos_token`` and ``self.eos_token_id``
        - ``unk_token``: (`Optional`) string: an unknown token.
            Will be associated to ``self.unk_token`` and ``self.unk_token_id``
        - ``sep_token``: (`Optional`) string: a separation token (e.g. to separate context and query in an input sequence).
            Will be associated to ``self.sep_token`` and ``self.sep_token_id``
        - ``pad_token``: (`Optional`) string: a padding token.
            Will be associated to ``self.pad_token`` and ``self.pad_token_id``
        - ``cls_token``: (`Optional`) string: a classification token (e.g. to extract a summary of an input sequence
            leveraging self-attention along the full depth of the model).
            Will be associated to ``self.cls_token`` and ``self.cls_token_id``
        - ``mask_token``: (`Optional`) string: a masking token (e.g. when training a model with masked-language
            modeling). Will be associated to ``self.mask_token`` and ``self.mask_token_id``
        - ``additional_special_tokens``: (`Optional`) list: a list of additional special tokens.
            Adding all special tokens here ensure they won't be split by the tokenization process.
            Will be associated to ``self.additional_special_tokens`` and ``self.additional_special_tokens_ids``


    .. automethod:: __call__
    """

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        # Added tokens - We store this for both slow and fast tokenizers
        # until the serialization of Fast tokenizers is updated
185:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens=False) -> int:
186-        """
187-        Add a list of new tokens to the tokenizer class. If the new tokens are not in the
188-        vocabulary, they are added to it with indices starting from length of the current vocabulary.
189-
190-        Args:
191-            new_tokens: string or list of string. Each string is a token to add. Tokens are only added if they are not
192-                already in the vocabulary (tested by checking if the tokenizer assign the index of the ``unk_token`` to them).
193-
194-        Returns:
195-            Number of tokens added to the vocabulary.
196-
197-        Examples::
198-
199-            # Let's see how to increase the vocabulary of Bert model and tokenizer
200-            tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
201-            model = BertModel.from_pretrained('bert-base-uncased')
202-
203-            num_added_toks = tokenizer.add_tokens(['new_tok1', 'my_new-tok2'])
204-            print('We have added', num_added_toks, 'tokens')
205-            model.resize_token_embeddings(len(tokenizer))  # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e. the length of the tokenizer.
206-        """
207-        new_tokens = [str(tok) for tok in new_tokens]
208-
209-        tokens_to_add = []
210-        for token in new_tokens:
211-            assert isinstance(token, str)
212-            if not special_tokens and self.init_kwargs.get("do_lower_case", False):
213-                token = token.lower()
214-            if (
215-                token != self.unk_token
216-                and self.convert_tokens_to_ids(token) == self.convert_tokens_to_ids(self.unk_token)
217-                and token not in tokens_to_add
218-            ):
219-                tokens_to_add.append(token)
220-                if self.verbose:
221-                    logger.info("Adding %s to the vocabulary", token)
222-
223-        added_tok_encoder = dict((tok, len(self) + i) for i, tok in enumerate(tokens_to_add))
224-        added_tok_decoder = {v: k for k, v in added_tok_encoder.items()}
225-        self.added_tokens_encoder.update(added_tok_encoder)
226-        self.added_tokens_decoder.update(added_tok_decoder)
227-
228-        # Make sure we don't split on any special tokens (even they were already in the vocab before e.g. for Albert)
229-        if special_tokens:
230-            self.unique_no_split_tokens = list(set(self.unique_no_split_tokens).union(set(new_tokens)))
231-        else:
232-            # Or on the newly added tokens
233-            self.unique_no_split_tokens = list(set(self.unique_no_split_tokens).union(set(tokens_to_add)))
234-
235-        return len(tokens_to_add)
236-
237-    def num_special_tokens_to_add(self, pair=False):
238-        """
239-        Returns the number of added tokens when encoding a sequence with special tokens.
240-
241-        Note:
242-            This encodes inputs and checks the number of added tokens, and is therefore not efficient. Do not put this
243-            inside your training loop.
244-
245-        Args:

~~~

#### 4. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_mbart.py tests/test_tokenization_xlm_roberta.py 2>&1 | tail -20; grep -rn -i "mask" tests/test_tokenization_camembert.py tests/test_tokenization_xlm_roberta.py tests/test_tokenization_t5.py; grep -n "vocab_size\|offset" src/transformers/tokenization_{camembert,xlnet,t5,pegasus,reformer}.py; find / -name "*.json" -path "*torch/transformers*" 2>/dev/null | head; tail -n 12 tests/test_tokenization_mbart.py; sed -n 290,320p examples/seq2seq/test_seq2seq_examples.py
~~~

**Result 4**

~~~
exit code 0, 6.9s
E
E           - or 'facebook/mbart-large-en-ro' is the correct path to a directory containing a config.json file

src/transformers/configuration_utils.py:339: OSError
=============================== warnings summary ===============================
tests/test_tokenization_mbart.py::MBartTokenizationTest::test_padding_to_max_length
tests/test_tokenization_mbart.py::MBartTokenizationTest::test_padding_to_max_length
tests/test_tokenization_xlm_roberta.py::XLMRobertaTokenizationTest::test_padding_to_max_length
tests/test_tokenization_xlm_roberta.py::XLMRobertaTokenizationTest::test_padding_to_max_length
  /testbed/src/transformers/tokenization_utils_base.py:1463: DeprecationWarning: The `pad_to_max_length` argument is deprecated and will be removed in a future version, use `padding=True` or `padding='longest'` to pad to the longest sequence in the batch, or use `padding='max_length'` to pad to a max length. In this case, you can give a specific length with `max_length` (e.g. `max_length=45`) or leave max_length to None to pad to the maximal input size of the model (e.g. 512 for Bert).
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_batch_encode_plus
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_prepare_translation_batch
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_truncation
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_max_target_length
62 passed, 8 skipped, 4 warnings, 5 errors in 5.57s
/usr/bin/grep: tests/test_tokenization_camembert.py: No such file or directory
src/transformers/tokenization_camembert.py:138:        self.fairseq_offset = len(self.fairseq_tokens_to_ids)
src/transformers/tokenization_camembert.py:224:    def vocab_size(self):
src/transformers/tokenization_camembert.py:237:        return self.fairseq_offset + self.sp_model.PieceToId(token)
src/transformers/tokenization_camembert.py:243:        return self.sp_model.IdToPiece(index - self.fairseq_offset)
src/transformers/tokenization_xlnet.py:161:    def vocab_size(self):
src/transformers/tokenization_xlnet.py:165:        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/tokenization_t5.py:140:    def vocab_size(self):
src/transformers/tokenization_t5.py:144:        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/tokenization_t5.py:180:            return self.vocab_size - num - 1
src/transformers/tokenization_t5.py:188:            token = "<extra_id_{}>".format(self.vocab_size - 1 - index)
/usr/bin/grep: src/transformers/tokenization_pegasus.py: No such file or directory
src/transformers/tokenization_reformer.py:118:    def vocab_size(self):
src/transformers/tokenization_reformer.py:122:        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        self.assertNotIn(self.tokenizer.eos_token, result)

    def test_enro_tokenizer_truncation(self):
        src_text = ["this is gunna be a long sentence " * 20]
        assert isinstance(src_text[0], str)
        desired_max_length = 10
        ids = self.tokenizer.prepare_translation_batch(
            src_text, return_tensors=None, max_length=desired_max_length
        ).input_ids[0]
        self.assertEqual(ids[-2], 2)
        self.assertEqual(ids[-1], EN_CODE)
        self.assertEqual(len(ids), desired_max_length)
    # orig: [' Sam ate lunch today.\n', 'Sams lunch ingredients.']
    # desired_packed: [' Sam ate lunch today.\n Sams lunch ingredients.']
    assert len(packed_examples) < len(orig_examples)
    assert len(packed_examples) == 1
    assert len(packed_examples[0]) == sum(len(x) for x in orig_examples)
    assert orig_paths == new_paths


def test_mbart_dataset_truncation():
    tokenizer = MBartTokenizer.from_pretrained(MBART_TINY)
    tmp_dir = make_test_data_dir()
    max_len_source = max(len(tokenizer.encode(a)) for a in ARTICLES)
    max_len_target = max(len(tokenizer.encode(a)) for a in SUMMARIES)
    max_src_len = 4
    max_tgt_len = 8
    assert max_len_target > max_src_len  # Truncated
    assert max_len_source > max_src_len
    src_lang, tgt_lang = "ro_RO", "de_DE"  # NOT WHAT IT WAS TRAINED ON
    train_dataset = MBartDataset(
        tokenizer,
        data_dir=tmp_dir,
        type_path="train",
        max_source_length=max_src_len,
        max_target_length=max_tgt_len,  # ignored
        src_lang=src_lang,
        tgt_lang=tgt_lang,
    )
    dataloader = DataLoader(train_dataset, batch_size=2, collate_fn=train_dataset.collate_fn)
    for batch in dataloader:
        assert isinstance(batch, dict)
        assert batch["attention_mask"].shape == batch["input_ids"].shape

~~~

**Solver note**

~~~
The 5 errors are integration tests that need the hub, so they fail without network. I'm writing fixture-based versions first so they can run here.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_mbart.py",
 "old": "                \"<unk>\",\n                \".\",\n            ],\n        )\n\n\n@require_torch",
 "new": "                \"<unk>\",\n                \".\",\n            ],\n        )\n\n    def test_mask_token_is_last_in_vocab(self):\n        # fairseq order: sentencepiece vocab, then language codes, then <mask>\n        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)\n        first_code = len(tokenizer.sp_model) + tokenizer.fairseq_offset\n        mask_id = first_code + len(FAIRSEQ_LANGUAGE_CODES)\n\n        self.assertListEqual(tokenizer.convert_tokens_to_ids([\"<mask>\", \"ar_AR\"]), [mask_id, first_code])\n        self.assertEqual(tokenizer.mask_token_id, mask_id)\n        self.assertListEqual(tokenizer.convert_ids_to_tokens([mask_id, first_code]), [\"<mask>\", \"ar_AR\"])\n        self.assertEqual(tokenizer.vocab_size, mask_id + 1)\n\n        input_ids = tokenizer.prepare_translation_batch([\"This is <mask> test\"], return_tensors=None).input_ids[0]\n        self.assertEqual(input_ids.count(mask_id), 1)\n        self.assertNotIn(first_code, input_ids)\n\n    def test_special_tokens_have_distinct_ids(self):\n        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)\n        special_tokens = [\"<s>\", \"<pad>\", \"</s>\", \"<unk>\", \"<mask>\"] + FAIRSEQ_LANGUAGE_CODES\n        ids = tokenizer.convert_tokens_to_ids(special_tokens)\n        self.assertEqual(len(set(ids)), len(special_tokens))\n        self.assertListEqual(tokenizer.convert_ids_to_tokens(ids), special_tokens)\n        vocab = tokenizer.get_vocab()\n        self.assertListEqual([vocab.get(token) for token in special_tokens], ids)\n\n    def test_added_tokens_do_not_overlap_special_tokens(self):\n        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)\n        mask_id = tokenizer.mask_token_id\n        self.assertEqual(tokenizer.add_tokens([\"new_tok1\", \"new_tok2\"]), 2)\n        self.assertListEqual(tokenizer.convert_tokens_to_ids([\"new_tok1\", \"new_tok2\"]), [mask_id + 1, mask_id + 2])\n        self.assertEqual(tokenizer.convert_ids_to_tokens(tokenizer.lang_code_to_id[\"cs_CZ\"]), \"cs_CZ\")\n\n    def test_special_tokens_unaffected_by_save_load(self):\n        tokenizer = MBartTokenizer(SAMPLE_VOCAB, keep_accents=True)\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            tokenizer.save_pretrained(tmpdirname)\n            new_tokenizer = MBartTokenizer.from_pretrained(tmpdirname)\n        self.assertDictEqual(new_tokenizer.fairseq_tokens_to_ids, tokenizer.fairseq_tokens_to_ids)\n        self.assertEqual(len(new_tokenizer), len(tokenizer))\n\n\n@require_torch"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/test_tokenization_mbart.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_mbart.py",
 "old": "    def test_enro_tokenizer_prepare_translation_batch(self):",
 "new": "    def test_mask_token(self):\n        self.assertListEqual(self.tokenizer.convert_tokens_to_ids([\"<mask>\", \"ar_AR\"]), [250026, 250001])\n\n    def test_enro_tokenizer_prepare_translation_batch(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/test_tokenization_mbart.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_mbart.py",
 "old": "import unittest\n\nfrom transformers import AutoTokenizer, BatchEncoding, MBartTokenizer\nfrom transformers.testing_utils import require_torch\n",
 "new": "import tempfile\nimport unittest\n\nfrom transformers import AutoTokenizer, BatchEncoding, MBartTokenizer\nfrom transformers.testing_utils import require_torch\nfrom transformers.tokenization_bart import FAIRSEQ_LANGUAGE_CODES\n"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_tokenization_mbart.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_mbart.py 2>&1 | grep -E "^(E  .*Error|FAILED|ERROR)|passed"; sed -n 1298,1345p src/transformers/tokenization_utils_base.py
~~~

**Result 8**

~~~
exit code 0, 5.6s
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E               OSError
E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
E       AssertionError: 'new_tok1' != 'cs_CZ'
E       AssertionError: Lists differ: [1001, 1001] != [1026, 1001]
E       AssertionError: 29 != 30
FAILED tests/test_tokenization_mbart.py::MBartTokenizationTest::test_added_tokens_do_not_overlap_special_tokens
FAILED tests/test_tokenization_mbart.py::MBartTokenizationTest::test_mask_token_is_last_in_vocab
FAILED tests/test_tokenization_mbart.py::MBartTokenizationTest::test_special_tokens_have_distinct_ids
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_batch_encode_plus
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_prepare_translation_batch
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_truncation
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_mask_token
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_max_target_length
3 failed, 32 passed, 3 skipped, 2 warnings, 6 errors in 4.83s

        # Save inputs and kwargs for saving and re-loading with ``save_pretrained``
        tokenizer.init_inputs = init_inputs
        tokenizer.init_kwargs = init_kwargs

        # If there is a complementary special token map, load it
        special_tokens_map_file = resolved_vocab_files.pop("special_tokens_map_file", None)
        if special_tokens_map_file is not None:
            with open(special_tokens_map_file, encoding="utf-8") as special_tokens_map_handle:
                special_tokens_map = json.load(special_tokens_map_handle)

            for key, value in special_tokens_map.items():
                if isinstance(value, dict):
                    value = AddedToken(**value)
                setattr(tokenizer, key, value)

        # Add supplementary tokens.
        special_tokens = tokenizer.all_special_tokens
        if added_tokens_file is not None:
            with open(added_tokens_file, encoding="utf-8") as added_tokens_handle:
                added_tok_encoder = json.load(added_tokens_handle)

            # Sort added tokens by index
            added_tok_encoder_sorted = list(sorted(added_tok_encoder.items(), key=lambda x: x[1]))

            for token, index in added_tok_encoder_sorted:
                assert index == len(tokenizer), (
                    f"Non-consecutive added token '{token}' found. "
                    f"Should have index {len(tokenizer)} but has index {index} in saved vocabulary."
                )
                tokenizer.add_tokens(token, special_tokens=bool(token in special_tokens))

        # Check all our special tokens are registrered as "no split" token (we don't cut them) and are in the vocab
        added_tokens = tokenizer.sanitize_special_tokens()
        if added_tokens:
            logger.warning(
                "Special tokens have been added in the vocabulary, make sure the associated word emebedding are fine-tuned or trained."
            )

        return tokenizer

    def save_pretrained(self, save_directory) -> Tuple[str]:
        """ Save the tokenizer vocabulary files together with:
                - added tokens,
                - special-tokens-to-class-attributes-mapping,
                - tokenizer instantiation positional and keywords inputs (e.g. do_lower_case for Bert).

            Warning: This won't save modifications you may have applied to the tokenizer after the instantiation

~~~

**Assistant**

~~~
The new tests fail for the reason in the issue, and they show that `add_tokens` overwrites language codes too. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_bart.py",
 "old": "        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)\n        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}\n        self._additional_special_tokens = list(self.lang_code_to_id.keys())\n        self.set_src_lang_special_tokens(kwargs.get(\"src_lang\", \"en_XX\"))\n",
 "new": "        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)\n        # As in fairseq, <mask> comes after the language codes and is the last token of the vocabulary\n        self.fairseq_tokens_to_ids[\"<mask>\"] = self.sp_model_size + len(self.lang_code_to_id) + self.fairseq_offset\n        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}\n        self._additional_special_tokens = list(self.lang_code_to_id.keys())\n        self.set_src_lang_special_tokens(kwargs.get(\"src_lang\", \"en_XX\"))\n\n    @property\n    def vocab_size(self):\n        return self.sp_model_size + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Add the <mask> token\n"
}
~~~

**Result 9**

~~~
Edited /testbed/src/transformers/tokenization_bart.py (1 replacement(s)).
~~~

#### 10. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_mbart.py tests/test_tokenization_xlm_roberta.py tests/test_tokenization_bart.py tests/test_modeling_bart.py tests/test_modeling_mbart.py 2>&1 | grep -E "^(FAILED|ERROR)|passed"; flake8 src/transformers/tokenization_bart.py tests/test_tokenization_mbart.py; black --version && black --check --line-length 119 src/transformers/tokenization_bart.py
# real checkpoint's layout: 250000 sentencepiece pieces
python - 2>/dev/null <<'E'
from transformers import MBartTokenizer
import sentencepiece as s
class Big(s.SentencePieceProcessor):
    def __len__(self): return 250000
s.SentencePieceProcessor=Big
t=MBartTokenizer("tests/fixtures/test_sentencepiece.model")
print(t.convert_tokens_to_ids(['<mask>','ar_AR','en_XX','ro_RO']), t.vocab_size)
E
git status --short
~~~

**Result 10**

~~~
exit code 0, 5.6s
ERROR: file or directory not found: tests/test_tokenization_bart.py
/usr/bin/bash: line 1: flake8: command not found
/usr/bin/bash: line 1: black: command not found
[250026, 250001, 250004, 250020] 250027
 M src/transformers/tokenization_bart.py
 M tests/test_tokenization_mbart.py

~~~

#### 11. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_mbart.py tests/test_tokenization_xlm_roberta.py tests/test_modeling_bart.py tests/test_modeling_mbart.py 2>&1 | grep -E "^(FAILED|ERROR|E  .*Error)|passed" | sort | uniq -c; git diff src
~~~

**Result 11**

~~~
exit code 0, 10.5s
      1 6 failed, 97 passed, 17 skipped, 20 warnings, 11 errors in 9.57s
     13 E               OSError
      1 E           OSError: Can't load config for 'facebook/bart-large-xsum'. Make sure that:
      1 E           OSError: Can't load config for 'facebook/mbart-large-cc25'. Make sure that:
     10 E           OSError: Can't load config for 'facebook/mbart-large-en-ro'. Make sure that:
      1 E           OSError: Can't load config for 'sshleifer/bart-tiny-random'. Make sure that:
      1 E       AssertionError: 0 != 1
      3 E       RuntimeError: a view of a leaf Variable that requires grad is being used in an in-place operation.
      1 ERROR tests/test_modeling_mbart.py::MBartCC25IntegrationTest::test_cc25_generate
      1 ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_enro_forward
      1 ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_enro_generate
      1 ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_mbart_enro_config
      1 ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_mbart_fast_forward
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_batch_encode_plus
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_prepare_translation_batch
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_truncation
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_mask_token
      1 ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_max_target_length
      1 FAILED tests/test_modeling_bart.py::BARTModelTest::test_tiny_model - OSError:...
      1 FAILED tests/test_modeling_bart.py::BartModelIntegrationTests::test_xsum_config_generation_params
      1 FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_odd_embed_dim
      1 FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_positional_emb_cache_logic
      1 FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_positional_emb_weights_against_marian
      1 FAILED tests/test_tokenization_mbart.py::MBartTokenizationTest::test_mask_token_is_last_in_vocab
diff --git a/src/transformers/tokenization_bart.py b/src/transformers/tokenization_bart.py
index c83ad0d3..dc8cfca9 100644
--- a/src/transformers/tokenization_bart.py
+++ b/src/transformers/tokenization_bart.py
@@ -124,10 +124,16 @@ class MBartTokenizer(XLMRobertaTokenizer):
         self.cur_lang_code = self.lang_code_to_id["en_XX"]

         self.fairseq_tokens_to_ids.update(self.lang_code_to_id)
+        # As in fairseq, <mask> comes after the language codes and is the last token of the vocabulary
+        self.fairseq_tokens_to_ids["<mask>"] = self.sp_model_size + len(self.lang_code_to_id) + self.fairseq_offset
         self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
         self._additional_special_tokens = list(self.lang_code_to_id.keys())
         self.set_src_lang_special_tokens(kwargs.get("src_lang", "en_XX"))

+    @property
+    def vocab_size(self):
+        return self.sp_model_size + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Add the <mask> token
+
     def build_inputs_with_special_tokens(
         self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
     ) -> List[int]:

~~~

**Assistant**

~~~
One of my own assertions still fails: `<mask>` inside text isn't encoded to the mask id. I'll find out why before deciding which side is wrong.
~~~

#### 12. bash

~~~
cd /testbed; grep -n "unique_no_split_tokens" -r src/transformers/tokenization_utils*.py; python - 2>/dev/null <<'E'
from transformers import MBartTokenizer, XLMRobertaTokenizer
import tempfile
for c in (XLMRobertaTokenizer, MBartTokenizer):
    t=c("tests/fixtures/test_sentencepiece.model")
    print(c.__name__,"direct",t.tokenize("This is <mask> test"), t.unique_no_split_tokens)
    with tempfile.TemporaryDirectory() as d:
        t.save_pretrained(d); n=c.from_pretrained(d)
    print("  loaded",n.tokenize("This is <mask> test"), n("This is <mask> test").input_ids, n.mask_token_id)
E
git stash -q; python -m pytest -q tests/test_modeling_bart.py 2>&1 | grep -E "^FAILED|passed"; git stash pop
~~~

**Result 12**

~~~
exit code 0, 14.6s
src/transformers/tokenization_utils.py:163:        self.unique_no_split_tokens: List[str] = []
src/transformers/tokenization_utils.py:230:            self.unique_no_split_tokens = list(set(self.unique_no_split_tokens).union(set(new_tokens)))
src/transformers/tokenization_utils.py:233:            self.unique_no_split_tokens = list(set(self.unique_no_split_tokens).union(set(tokens_to_add)))
src/transformers/tokenization_utils.py:348:                    if sub_text not in self.unique_no_split_tokens:
src/transformers/tokenization_utils.py:357:                        self._tokenize(token) if token not in self.unique_no_split_tokens else [token]
src/transformers/tokenization_utils.py:363:        no_split_token = self.unique_no_split_tokens
XLMRobertaTokenizer direct ['▁This', '▁is', '▁', '<', 'm', 'as', 'k', '>', '▁t', 'est'] []
  loaded ['▁This', '▁is', '<mask>', '▁t', 'est'] [0, 286, 47, 1001, 171, 383, 2] 1001
MBartTokenizer direct ['▁This', '▁is', '▁', '<', 'm', 'as', 'k', '>', '▁t', 'est'] []
  loaded ['▁This', '▁is', '<mask>', '▁t', 'est'] [286, 47, 1026, 171, 383, 2, 1004] 1026
FAILED tests/test_modeling_bart.py::BARTModelTest::test_tiny_model - OSError:...
FAILED tests/test_modeling_bart.py::BartModelIntegrationTests::test_xsum_config_generation_params
FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_odd_embed_dim
FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_positional_emb_cache_logic
FAILED tests/test_modeling_bart.py::TestSinusoidalPositionalEmbeddings::test_positional_emb_weights_against_marian
5 failed, 32 passed, 9 skipped, 16 warnings in 9.31s
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   src/transformers/tokenization_bart.py
	modified:   tests/test_tokenization_mbart.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (29037a77ed9d02fc6bb395377b72519008dff294)

~~~

**Solver note**

~~~
The test expected the wrong thing, not the fix: slow tokenizers here only register special tokens as no-split in from_pretrained, as the issue does. I'm moving that assertion onto a loaded tokenizer next.


~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_mbart.py",
 "old": "        input_ids = tokenizer.prepare_translation_batch(",
 "new": "        # special tokens are only kept whole in text once loaded through from_pretrained\n        tokenizer = MBartTokenizer.from_pretrained(self.tmpdirname)\n        input_ids = tokenizer.prepare_translation_batch("
}
~~~

**Result 13**

~~~
Edited /testbed/tests/test_tokenization_mbart.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_mbart.py tests/test_tokenization_xlm_roberta.py 2>&1 | grep -E "^(FAILED|ERROR)|passed"; git status --short
~~~

**Result 14**

~~~
exit code 0, 6.9s
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_batch_encode_plus
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_prepare_translation_batch
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_truncation
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_mask_token
ERROR tests/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_max_target_length
66 passed, 8 skipped, 4 warnings, 6 errors in 6.11s
 M src/transformers/tokenization_bart.py
 M tests/test_tokenization_mbart.py

~~~

**Assistant**

~~~
The mBART tokenizer now gives `<mask>` its own id, after all the language codes, as in fairseq. For the real vocabulary size that means `<mask>` is 250026 and `ar_AR` stays 250001.

**Cause:** `MBartTokenizer` inherits from the XLM-R tokenizer, which puts `<mask>` right after the sentencepiece vocabulary. mBART then gave its first language code, `ar_AR`, that same id.

**Fix (`src/transformers/tokenization_bart.py`):**
- `<mask>` is now placed after the last language code. The language code ids don't change, and XLM-R is untouched.
- `vocab_size` now counts the language codes, giving 250027 for the released vocabulary. Before, `add_tokens` handed new tokens ids already used by language codes such as `cs_CZ`, and `get_vocab()` left most codes out.

**Tests:** I added tests for the mask id, distinct special token ids, added tokens and save/load, and they pass along with the existing mBART and XLM-R tokenizer tests that can run offline. The tests that download `facebook/mbart-*` can't run here, including the one with the issue's exact example. I checked the ids above by simulating a 250,000-piece vocabulary, and I haven't re-run the issue's text generation example. Five tests in `test_modeling_bart.py` fail, and the same five fail without this change.

**Things to know:**
- **Saved tokenizers with added tokens:** an mBART tokenizer saved earlier with custom tokens will now fail to load with a "Non-consecutive added token" error. Its saved ids overlapped the language codes, so those tokens need to be added again.
- **Not changed:** I left the language codes as `en_XX` rather than fairseq's `[en_XX]`, which the issue calls a contrived case. I also didn't touch the skipped first token, which is tracked in #5755.
~~~

Session completed.
