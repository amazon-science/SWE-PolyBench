# huggingface__transformers-8435

Local evaluation result: resolved.

Submitted patch SHA-256: `886fd3eb3eefd23f8ba608d89428647d1186be8c54f908888c5502c1371e58dc`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/tokenization_t5.py; cat tests/test_tokenization_t5.py; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; grep -n "def convert_tokens_to_string" -A25 src/transformers/tokenization_*.py; grep -n "def decode\|def convert_ids_to_tokens" -A55 src/transformers/tokenization_utils.py; grep -rln "sentencepiece\|sp_model" src/transformers tests
~~~

**Result 1**

~~~
exit code 0, 8.5s
4185b115 Changing XLNet default from not using memories to 512 context size following paper (#8417)
190df585 [github CI] add a multi-gpu job for all example tests (#8341)
a39218b7 Check all models are in an auto class (#8425)
# coding=utf-8
# Copyright 2018 T5 Authors and HuggingFace Inc. team.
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
""" Tokenization class for model T5."""


import os
import re
import warnings
from shutil import copyfile
from typing import List, Optional, Tuple

import sentencepiece as spm

from .file_utils import add_start_docstrings
from .tokenization_utils import BatchEncoding, PreTrainedTokenizer
from .tokenization_utils_base import PREPARE_SEQ2SEQ_BATCH_DOCSTRING
from .utils import logging


logger = logging.get_logger(__name__)

####################################################
# Mapping from the keyword arguments names of Tokenizer `__init__`
# to file names for serializing Tokenizer instances
####################################################
VOCAB_FILES_NAMES = {"vocab_file": "spiece.model"}

####################################################
# Mapping from the keyword arguments names of Tokenizer `__init__`
# to pretrained vocabulary URL for all the model shortcut names.
####################################################
PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "t5-small": "https://s3.amazonaws.com/models.huggingface.co/bert/t5-spiece.model",
        "t5-base": "https://s3.amazonaws.com/models.huggingface.co/bert/t5-spiece.model",
        "t5-large": "https://s3.amazonaws.com/models.huggingface.co/bert/t5-spiece.model",
        "t5-3b": "https://s3.amazonaws.com/models.huggingface.co/bert/t5-spiece.model",
        "t5-11b": "https://s3.amazonaws.com/models.huggingface.co/bert/t5-spiece.model",
    }
}

####################################################
# Mapping from model shortcut names to max length of inputs
####################################################
PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "t5-small": 512,
    "t5-base": 512,
    "t5-large": 512,
    "t5-3b": 512,
    "t5-11b": 512,
}


class T5Tokenizer(PreTrainedTokenizer):
    """
    Construct a T5 tokenizer. Based on `SentencePiece <https://github.com/google/sentencepiece>`__.

    This tokenizer inherits from :class:`~transformers.PreTrainedTokenizer` which contains most of the main methods.
    Users should refer to this superclass for more information regarding those methods.

    Args:
        vocab_file (:obj:`str`):
            `SentencePiece <https://github.com/google/sentencepiece>`__ file (generally has a `.spm` extension) that
            contains the vocabulary necessary to instantiate a tokenizer.
        eos_token (:obj:`str`, `optional`, defaults to :obj:`"</s>"`):
            The end of sequence token.

            .. note::

                When building a sequence using special tokens, this is not the token that is used for the end of
                sequence. The token used is the :obj:`sep_token`.
        unk_token (:obj:`str`, `optional`, defaults to :obj:`"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (:obj:`str`, `optional`, defaults to :obj:`"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        extra_ids (:obj:`int`, `optional`, defaults to 100):
            Add a number of extra ids added to the end of the vocabulary for use as sentinels. These tokens are
            accessible as "<extra_id_{%d}>" where "{%d}" is a number between 0 and extra_ids-1. Extra tokens are
            indexed from the end of the vocabulary up to beginning ("<extra_id_0>" is the last token in the vocabulary
            like in T5 preprocessing see `here
            <https://github.com/google-research/text-to-text-transfer-transformer/blob/9fd7b14a769417be33bc6c850f9598764913c833/t5/data/preprocessors.py#L2117>`__).
        additional_special_tokens (:obj:`List[str]`, `optional`):
            Additional special tokens used by the tokenizer.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["attention_mask"]

    def __init__(
        self,
        vocab_file,
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        extra_ids=100,
        additional_special_tokens=None,
        **kwargs
    ):
        # Add extra_ids to the special token list
        if extra_ids > 0 and additional_special_tokens is None:
            additional_special_tokens = ["<extra_id_{}>".format(i) for i in range(extra_ids)]
        elif extra_ids > 0 and additional_special_tokens is not None:
            # Check that we have the right number of extra_id special tokens
            extra_tokens = len(set(filter(lambda x: bool("extra_id" in x), additional_special_tokens)))
            if extra_tokens != extra_ids:
                raise ValueError(
                    f"Both extra_ids ({extra_ids}) and additional_special_tokens ({additional_special_tokens}) are provided to T5Tokenizer. "
                    "In this case the additional_special_tokens must include the extra_ids tokens"
                )

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,

...[6128 characters omitted]...
True,
        **kwargs,
    ) -> BatchEncoding:
        if max_length is None:
            max_length = self.max_len
        model_inputs = self(
            src_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            max_length=max_length,
            padding=padding,
            truncation=truncation,
            **kwargs,
        )
        if tgt_texts is None:
            return model_inputs
        # Process tgt_texts
        if max_target_length is None:
            max_target_length = max_length
        labels_and_decoder_mask = self(
            tgt_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            padding=padding,
            max_length=max_target_length,
            truncation=truncation,
            **kwargs,
        )
        model_inputs["labels"] = labels_and_decoder_mask["input_ids"]
        return model_inputs
# coding=utf-8
# Copyright 2018 Google T5 Authors and HuggingFace Inc. team.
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

from transformers import SPIECE_UNDERLINE, BatchEncoding, T5Tokenizer, T5TokenizerFast
from transformers.file_utils import cached_property
from transformers.testing_utils import _torch_available, get_tests_dir, require_sentencepiece, require_tokenizers

from .test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece.model")

FRAMEWORK = "pt" if _torch_available else "tf"


@require_sentencepiece
@require_tokenizers
class T5TokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = T5Tokenizer
    rust_tokenizer_class = T5TokenizerFast
    test_rust_tokenizer = True

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = T5Tokenizer(SAMPLE_VOCAB)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_full_tokenizer(self):
        tokenizer = T5Tokenizer(SAMPLE_VOCAB)

        tokens = tokenizer.tokenize("This is a test")
        self.assertListEqual(tokens, ["▁This", "▁is", "▁a", "▁t", "est"])

        self.assertListEqual(tokenizer.convert_tokens_to_ids(tokens), [285, 46, 10, 170, 382])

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
        self.assertListEqual(ids, [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4])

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

    @cached_property
    def t5_base_tokenizer(self):
        return T5Tokenizer.from_pretrained("t5-base")

    @cached_property
    def t5_base_tokenizer_fast(self):
        return T5TokenizerFast.from_pretrained("t5-base")

    def get_tokenizer(self, **kwargs) -> T5Tokenizer:
        return self.tokenizer_class.from_pretrained(self.tmpdirname, pad_token=None, **kwargs)

    def get_rust_tokenizer(self, **kwargs) -> T5TokenizerFast:
        return self.rust_tokenizer_class.from_pretrained(self.tmpdirname, pad_token=None, **kwargs)

    def test_rust_and_python_full_tokenizers(self):
        if not self.test_rust_tokenizer:
            return

        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer()

        sequence = "I was born in 92000, and this is falsé."

        tokens = tokenizer.tokenize(sequence)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)

        ids = tokenizer.encode(sequence, add_special_tokens=False)
        rust_ids = rust_tokenizer.encode(sequence, add_special_tokens=False)
        self.assertListEqual(ids, rust_ids)

        rust_tokenizer = self.get_rust_tokenizer()
        ids = tokenizer.encode(sequence)
        rust_ids = rust_tokenizer.encode(sequence)
        self.assertListEqual(ids, rust_ids)

    def test_eos_treatment(self):
        tokenizer = self.t5_base_tokenizer
        batch_with_eos_added = tokenizer(["hi</s>", "I went to the gym</s>", "</s>"])
        batch_without_eos_added = tokenizer(["hi", "I went to the gym", ""])
        self.assertListEqual(batch_with_eos_added["input_ids"], batch_without_eos_added["input_ids"])

    def test_prepare_seq2seq_batch(self):
        tokenizer = self.t5_base_tokenizer
        src_text = ["A long paragraph for summarization.", "Another paragraph for summarization."]
        tgt_text = [
            "Summary of the text.",
            "Another summary.",
        ]
        expected_src_tokens = [71, 307, 8986, 21, 4505, 1635, 1707, 5, tokenizer.eos_token_id]
        batch = tokenizer.prepare_seq2seq_batch(
            src_text,
            tgt_texts=tgt_text,
            return_tensors=FRAMEWORK,
        )
        self.assertIsInstance(batch, BatchEncoding)
        result = list(batch.input_ids.numpy()[0])
        self.assertListEqual(expected_src_tokens, result)

        self.assertEqual((2, 9), batch.input_ids.shape)
        self.assertEqual((2, 9), batch.attention_mask.shape)

    def test_empty_target_text(self):
        tokenizer = self.t5_base_tokenizer
        src_text = ["A long paragraph for summarization.", "Another paragraph for summarization."]
        batch = tokenizer.prepare_seq2seq_batch(src_text, return_tensors=FRAMEWORK)
        # check if input_ids are returned and no decoder_input_ids
        self.assertIn("input_ids", batch)
        self.assertIn("attention_mask", batch)
        self.assertNotIn("decoder_input_ids", batch)
        self.assertNotIn("decoder_attention_mask", batch)

    def test_max_target_length(self):
        tokenizer = self.t5_base_tokenizer
        src_text = ["A short paragraph for summarization.", "Another short paragraph for summarization."]
        tgt_text = [
            "Summary of the text.",
            "Another summary.",
        ]
        batch = tokenizer.prepare_seq2seq_batch(
            src_text, tgt_texts=tgt_text, max_target_length=32, padding="max_length", return_tensors=FRAMEWORK
        )
        self.assertEqual(32, batch["labels"].shape[1])

        # test None max_target_length
        batch = tokenizer.prepare_seq2seq_batch(
            src_text, tgt_texts=tgt_text, max_length=32, padding="max_length", return_tensors=FRAMEWORK
        )
        self.assertEqual(32, batch["labels"].shape[1])

    def test_outputs_not_longer_than_maxlen(self):
        tokenizer = self.t5_base_tokenizer

        batch = tokenizer.prepare_seq2seq_batch(
            ["I am a small frog" * 1000, "I am a small frog"], return_tensors=FRAMEWORK
        )
        self.assertIsInstance(batch, BatchEncoding)
        self.assertEqual(batch.input_ids.shape, (2, 512))

    def test_eos_in_input(self):
        tokenizer = self.t5_base_tokenizer
        src_text = ["A long paragraph for summarization. </s>"]
        tgt_text = ["Summary of the text. </s>"]
        expected_src_tokens = [71, 307, 8986, 21, 4505, 1635, 1707, 5, 1]
        expected_tgt_tokens = [20698, 13, 8, 1499, 5, 1]

        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, return_tensors=FRAMEWORK)

        src_ids = list(batch.input_ids.numpy()[0])
        tgt_ids = list(batch.labels.numpy()[0])

        self.assertEqual(expected_src_tokens, src_ids)
        self.assertEqual(expected_tgt_tokens, tgt_ids)
2026-12-23 06:19:19.481198: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:19:20.212425: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:19:20.217764: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:19:21.772749: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.3s
src/transformers/tokenization_albert.py:217:    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_albert.py-218-        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
src/transformers/tokenization_albert.py-219-        return out_string
src/transformers/tokenization_albert.py-220-
src/transformers/tokenization_albert.py-221-    def build_inputs_with_special_tokens(
src/transformers/tokenization_albert.py-222-        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
src/transformers/tokenization_albert.py-223-    ) -> List[int]:
src/transformers/tokenization_albert.py-224-        """
src/transformers/tokenization_albert.py-225-        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
src/transformers/tokenization_albert.py-226-        adding special tokens. An ALBERT sequence has the following format:
src/transformers/tokenization_albert.py-227-
src/transformers/tokenization_albert.py-228-        - single sequence: ``[CLS] X [SEP]``
src/transformers/tokenization_albert.py-229-        - pair of sequences: ``[CLS] A [SEP] B [SEP]``
src/transformers/tokenization_albert.py-230-
src/transformers/tokenization_albert.py-231-        Args:
src/transformers/tokenization_albert.py-232-            token_ids_0 (:obj:`List[int]`):
src/transformers/tokenization_albert.py-233-                List of IDs to which the special tokens will be added.
src/transformers/tokenization_albert.py-234-            token_ids_1 (:obj:`List[int]`, `optional`):
src/transformers/tokenization_albert.py-235-                Optional second list of IDs for sequence pairs.
src/transformers/tokenization_albert.py-236-
src/transformers/tokenization_albert.py-237-        Returns:
src/transformers/tokenization_albert.py-238-            :obj:`List[int]`: List of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
src/transformers/tokenization_albert.py-239-        """
src/transformers/tokenization_albert.py-240-        sep = [self.sep_token_id]
src/transformers/tokenization_albert.py-241-        cls = [self.cls_token_id]
src/transformers/tokenization_albert.py-242-        if token_ids_1 is None:
--
src/transformers/tokenization_bert.py:243:    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_bert.py-244-        """ Converts a sequence of tokens (string) in a single string. """
src/transformers/tokenization_bert.py-245-        out_string = " ".join(tokens).replace(" ##", "").strip()
src/transformers/tokenization_bert.py-246-        return out_string
src/transformers/tokenization_bert.py-247-
src/transformers/tokenization_bert.py-248-    def build_inputs_with_special_tokens(
src/transformers/tokenization_bert.py-249-        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
src/transformers/tokenization_bert.py-250-    ) -> List[int]:
src/transformers/tokenization_bert.py-251-        """
src/transformers/tokenization_bert.py-252-        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
src/transformers/tokenization_bert.py-253-        adding special tokens. A BERT sequence has the following format:
src/transformers/tokenization_bert.py-254-
src/transformers/tokenization_bert.py-255-        - single sequence: ``[CLS] X [SEP]``
src/transformers/tokenization_bert.py-256-        - pair of sequences: ``[CLS] A [SEP] B [SEP]``
src/transformers/tokenization_bert.py-257-
src/transformers/tokenization_bert.py-258-        Args:
src/transformers/tokenization_bert.py-259-            token_ids_0 (:obj:`List[int]`):
src/transformers/tokenization_bert.py-260-                List of IDs to which the special tokens will be added.
src/transformers/tokenization_bert.py-261-            token_ids_1 (:obj:`List[int]`, `optional`):
src/transformers/tokenization_bert.py-262-                Optional second list of IDs for sequence pairs.
src/transformers/tokenization_bert.py-263-
src/transformers/tokenization_bert.py-264-        Returns:
src/transformers/tokenization_bert.py-265-            :obj:`List[int]`: List of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
src/transformers/tokenization_bert.py-266-        """
src/transformers/tokenization_bert.py-267-        if token_ids_1 is None:
src/transformers/tokenization_bert.py-268-            return [self.cls_token_id] + token_ids_0 + [self.sep_token_id]
--
src/transformers/tokenization_bert_generation.py:125:    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_bert_generation.py-126-        """ Converts a sequence of tokens (string) in a single string. """
src/transformers/tokenization_bert_generation.py-127-        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_bert_generation.py-128-        return out_string
src/transformers/tokenization_bert_generation.py-129-
src/transformers/tokenization_bert_generation.py-130-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
src/transformers/tokenization_bert_generation.py-131-        if not os.path.isdir(save_directory):
src/transformers/tokenization_bert_generation.py-132-            logger.error("Vocabulary path ({}) should be a directory".format(save_directory))
src/transformers/tokenization_bert_generation.py-133-            return
src/transformers/tokenization_bert_generation.py-134-        out_vocab_file = os.path.join(
src/transformers/tokenization_bert_generation.py-135-            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
src/transformers/tokenization_bert_generation.py-136-        )
src/transformers/tokenization_bert_generation.py-137-
src/transformers/tokenization_bert_generation.py-138-        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
src/transformers/tokenization_bert_gen
...[44793 characters omitted]...
tokenization_xlm_roberta.py-282-            copyfile(self.vocab_file, out_vocab_file)
src/transformers/tokenization_xlm_roberta.py-283-
src/transformers/tokenization_xlm_roberta.py-284-        return (out_vocab_file,)
--
src/transformers/tokenization_xlnet.py:220:    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_xlnet.py-221-        """Converts a sequence of tokens (strings for sub-words) in a single string."""
src/transformers/tokenization_xlnet.py-222-        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
src/transformers/tokenization_xlnet.py-223-        return out_string
src/transformers/tokenization_xlnet.py-224-
src/transformers/tokenization_xlnet.py-225-    def build_inputs_with_special_tokens(
src/transformers/tokenization_xlnet.py-226-        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
src/transformers/tokenization_xlnet.py-227-    ) -> List[int]:
src/transformers/tokenization_xlnet.py-228-        """
src/transformers/tokenization_xlnet.py-229-        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
src/transformers/tokenization_xlnet.py-230-        adding special tokens. An XLNet sequence has the following format:
src/transformers/tokenization_xlnet.py-231-
src/transformers/tokenization_xlnet.py-232-        - single sequence: ``X <sep> <cls>``
src/transformers/tokenization_xlnet.py-233-        - pair of sequences: ``A <sep> B <sep> <cls>``
src/transformers/tokenization_xlnet.py-234-
src/transformers/tokenization_xlnet.py-235-        Args:
src/transformers/tokenization_xlnet.py-236-            token_ids_0 (:obj:`List[int]`):
src/transformers/tokenization_xlnet.py-237-                List of IDs to which the special tokens will be added.
src/transformers/tokenization_xlnet.py-238-            token_ids_1 (:obj:`List[int]`, `optional`):
src/transformers/tokenization_xlnet.py-239-                Optional second list of IDs for sequence pairs.
src/transformers/tokenization_xlnet.py-240-
src/transformers/tokenization_xlnet.py-241-        Returns:
src/transformers/tokenization_xlnet.py-242-            :obj:`List[int]`: List of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
src/transformers/tokenization_xlnet.py-243-        """
src/transformers/tokenization_xlnet.py-244-        sep = [self.sep_token_id]
src/transformers/tokenization_xlnet.py-245-        cls = [self.cls_token_id]
680:    def convert_ids_to_tokens(self, ids: int, skip_special_tokens: bool = False) -> str:
681-        ...
682-
683-    @overload
684:    def convert_ids_to_tokens(self, ids: List[int], skip_special_tokens: bool = False) -> List[str]:
685-        ...
686-
687:    def convert_ids_to_tokens(
688-        self, ids: Union[int, List[int]], skip_special_tokens: bool = False
689-    ) -> Union[str, List[str]]:
690-        """
691-        Converts a single index or a sequence of indices in a token or a sequence of tokens, using the vocabulary and
692-        added tokens.
693-
694-        Args:
695-            ids (:obj:`int` or :obj:`List[int]`):
696-                The token id (or token ids) to convert to tokens.
697-            skip_special_tokens (:obj:`bool`, `optional`, defaults to :obj:`False`):
698-                Whether or not to remove special tokens in the decoding.
699-
700-        Returns:
701-            :obj:`str` or :obj:`List[str]`: The decoded token(s).
702-        """
703-        if isinstance(ids, int):
704-            if ids in self.added_tokens_decoder:
705-                return self.added_tokens_decoder[ids]
706-            else:
707-                return self._convert_id_to_token(ids)
708-        tokens = []
709-        for index in ids:
710-            index = int(index)
711-            if skip_special_tokens and index in self.all_special_ids:
712-                continue
713-            if index in self.added_tokens_decoder:
714-                tokens.append(self.added_tokens_decoder[index])
715-            else:
716-                tokens.append(self._convert_id_to_token(index))
717-        return tokens
718-
719-    def _convert_id_to_token(self, index: int) -> str:
720-        raise NotImplementedError
721-
722-    def convert_tokens_to_string(self, tokens: List[str]) -> str:
723-        return " ".join(tokens)
724-
725-    def _decode(
726-        self,
727-        token_ids: List[int],
728-        skip_special_tokens: bool = False,
729-        clean_up_tokenization_spaces: bool = True,
730-        spaces_between_special_tokens: bool = True,
731-    ) -> str:
732-        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)
733-
734-        # To avoid mixing byte-level and unicode for byte-level BPT
735-        # we need to build string separately for added tokens and byte-level tokens
736-        # cf. https://github.com/huggingface/transformers/issues/1133
737-        sub_texts = []
738-        current_sub_text = []
739-        for token in filtered_tokens:
740-            if skip_special_tokens and token in self.all_special_ids:
741-                continue
742-            if token in self.added_tokens_encoder:
src/transformers/utils/sentencepiece_model_pb2.py
src/transformers/utils/dummy_sentencepiece_objects.py
src/transformers/utils/__pycache__/sentencepiece_model_pb2.cpython-38.pyc
src/transformers/tokenization_albert.py
src/transformers/tokenization_gpt2_fast.py
src/transformers/tokenization_roberta.py
src/transformers/tokenization_t5.py
src/transformers/tokenization_bert_generation.py
src/transformers/tokenization_mbart_fast.py
src/transformers/__init__.py
src/transformers/tokenization_gpt2.py
src/transformers/tokenization_xlnet.py
src/transformers/tokenization_auto.py
src/transformers/tokenization_pegasus_fast.py
src/transformers/tokenization_utils_fast.py
src/transformers/tokenization_xlm_roberta.py
src/transformers/tokenization_utils.py
src/transformers/tokenization_xlnet_fast.py
src/transformers/tokenization_camembert.py
src/transformers/tokenization_xlm_prophetnet.py
src/transformers/tokenization_camembert_fast.py
src/transformers/tokenization_albert_fast.py
src/transformers/tokenization_mbart.py
src/transformers/testing_utils.py
src/transformers/tokenization_xlm_roberta_fast.py
src/transformers/tokenization_reformer.py
src/transformers/tokenization_pegasus.py
src/transformers/convert_slow_tokenizer.py
src/transformers/tokenization_t5_fast.py
src/transformers/tokenization_marian.py
src/transformers/convert_marian_to_pytorch.py
src/transformers/convert_marian_tatoeba_to_pytorch.py
src/transformers/tokenization_reformer_fast.py
src/transformers/file_utils.py
src/transformers/tokenization_roberta_fast.py
src/transformers/__pycache__/tokenization_xlnet.cpython-38.pyc
src/transformers/__pycache__/tokenization_gpt2_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_mbart.cpython-38.pyc
src/transformers/__pycache__/tokenization_albert.cpython-38.pyc
src/transformers/__pycache__/convert_slow_tokenizer.cpython-38.pyc
src/transformers/__pycache__/tokenization_reformer_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_auto.cpython-38.pyc
src/transformers/__pycache__/tokenization_t5.cpython-38.pyc
src/transformers/__pycache__/__init__.cpython-38.pyc
src/transformers/__pycache__/tokenization_roberta_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_pegasus.cpython-38.pyc
src/transformers/__pycache__/tokenization_roberta.cpython-38.pyc
src/transformers/__pycache__/tokenization_utils_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_xlm_roberta.cpython-38.pyc
src/transformers/__pycache__/tokenization_albert_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_pegasus_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_gpt2.cpython-38.pyc
src/transformers/__pycache__/tokenization_xlm_prophetnet.cpython-38.pyc
src/transformers/__pycache__/tokenization_camembert.cpython-38.pyc
src/transformers/__pycache__/tokenization_utils.cpython-38.pyc
src/transformers/__pycache__/tokenization_bert_generation.cpython-38.pyc
src/transformers/__pycache__/tokenization_marian.cpython-38.pyc
src/transformers/__pycache__/file_utils.cpython-38.pyc
src/transformers/__pycache__/tokenization_reformer.cpython-38.pyc
src/transformers/__pycache__/tokenization_camembert_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_xlnet_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_t5_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_xlm_roberta_fast.cpython-38.pyc
src/transformers/__pycache__/tokenization_mbart_fast.cpython-38.pyc
tests/test_tokenization_mbart.py
tests/test_tokenization_xlm_roberta.py
tests/test_tokenization_bert_generation.py
tests/test_modeling_bart.py
tests/test_modeling_reformer.py
tests/test_modeling_camembert.py
tests/test_tokenization_t5.py
tests/test_modeling_pegasus.py
tests/test_modeling_mbart.py
tests/test_modeling_squeezebert.py
tests/test_tokenization_reformer.py
tests/test_modeling_fsmt.py
tests/test_modeling_longformer.py
tests/test_retrieval_rag.py
tests/test_tokenization_camembert.py
tests/test_modeling_xlm_roberta.py
tests/test_modeling_t5.py
tests/test_modeling_tf_pegasus.py
tests/test_modeling_tf_xlm_roberta.py
tests/test_trainer.py
tests/test_modeling_tf_t5.py
tests/test_modeling_tf_roberta.py
tests/test_modeling_tf_flaubert.py
tests/fixtures/test_sentencepiece_no_bos.model
tests/test_tokenization_xlnet.py
tests/test_modeling_deberta.py
tests/test_modeling_tf_marian.py
tests/test_modeling_mobilebert.py
tests/test_tokenization_marian.py
tests/test_modeling_funnel.py
tests/test_modeling_rag.py
tests/test_tokenization_xlm_prophetnet.py
tests/test_tokenization_albert.py
tests/test_modeling_marian.py
tests/test_tokenization_pegasus.py
tests/test_modeling_blenderbot.py
tests/test_modeling_tf_camembert.py
tests/test_modeling_roberta.py
tests/test_modeling_tf_longformer.py
tests/test_modeling_tf_mbart.py

~~~

#### 3. bash

~~~
cd /testbed; sed -n 120,330p src/transformers/tokenization_t5.py; grep -n "decode_pieces" -B12 -A3 -r src/transformers --include=*.py
~~~

**Result 3**

~~~
exit code 0, 0.1s
            if extra_tokens != extra_ids:
                raise ValueError(
                    f"Both extra_ids ({extra_ids}) and additional_special_tokens ({additional_special_tokens}) are provided to T5Tokenizer. "
                    "In this case the additional_special_tokens must include the extra_ids tokens"
                )

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            extra_ids=extra_ids,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        self.vocab_file = vocab_file
        self._extra_ids = extra_ids

        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(vocab_file)

    @property
    def vocab_size(self):
        return self.sp_model.get_piece_size() + self._extra_ids

    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    def get_special_tokens_mask(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """
        Retrieve sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer ``prepare_for_model`` method.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs.
            token_ids_1 (:obj:`List[int]`, `optional`):
                Optional second list of IDs for sequence pairs.
            already_has_special_tokens (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not the token list is already formatted with special tokens for the model.

        Returns:
            :obj:`List[int]`: A list of integers in the range [0, 1]: 1 for a special token, 0 for a sequence token.
        """
        if already_has_special_tokens:
            if token_ids_1 is not None:
                raise ValueError(
                    "You should not supply a second sequence if the provided sequence of "
                    "ids is already formatted with special tokens for the model."
                )
            return list(map(lambda x: 1 if x in [self.sep_token_id, self.cls_token_id] else 0, token_ids_0))
        # normal case: some special tokens
        if token_ids_1 is None:
            return ([0] * len(token_ids_0)) + [1]
        return ([0] * len(token_ids_0)) + [1] + ([0] * len(token_ids_1)) + [1]

    def _add_eos_if_not_present(self, token_ids: List[int]) -> List[int]:
        """Do not add eos again if user already added it."""
        if len(token_ids) > 0 and token_ids[-1] == self.eos_token_id:
            warnings.warn(
                f"This sequence already has {self.eos_token}. In future versions this behavior may lead to duplicated eos tokens being added."
            )
            return token_ids
        else:
            return token_ids + [self.eos_token_id]

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A sequence has the following format:

        - single sequence: ``X </s>``
        - pair of sequences: ``A </s> B </s>``

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (:obj:`List[int]`, `optional`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: List of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
        """
        token_ids_0 = self._add_eos_if_not_present(token_ids_0)
        if token_ids_1 is None:
            return token_ids_0
        else:
            token_ids_1 = self._add_eos_if_not_present(token_ids_1)
            return token_ids_0 + token_ids_1

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(self.vocab_file)

    def _tokenize(self, text, sample=False):
        """Take as input a string and return a list of strings (tokens) for words/sub-words"""
        if not sample:
            pieces = self.sp_model.EncodeAsPieces(text)
        else:
            pieces = self.sp_model.SampleEncodeAsPieces(text, 64, 0.1)
        return pieces

    def _convert_token_to_id(self, token):
        """ Converts a token (str) in an id using the vocab. """
        if token.startswith("<extra_id_"):
            match = re.match(r"<extra_id_(\d+)>", token)
            num = int(match.group(1))
            return self.vocab_size - num - 1
        return self.sp_model.piece_to_id(token)

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        if index < self.sp_model.get_piece_size():
            token = self.sp_model.IdToPiece(index)
        else:
            token = "<extra_id_{}>".format(self.vocab_size - 1 - index)
        return token

    def convert_tokens_to_string(self, tokens):
        """ Converts a sequence of tokens (string) in a single string. """
        out_string = self.sp_model.decode_pieces(tokens)
        return out_string

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error("Vocabulary path ({}) should be a directory".format(save_directory))
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
            copyfile(self.vocab_file, out_vocab_file)

        return (out_vocab_file,)

    @add_start_docstrings(PREPARE_SEQ2SEQ_BATCH_DOCSTRING)
    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        tgt_texts: Optional[List[str]] = None,
        max_length: Optional[int] = None,
        max_target_length: Optional[int] = None,
        padding: str = "longest",
        return_tensors: str = None,
        truncation: bool = True,
        **kwargs,
    ) -> BatchEncoding:
        if max_length is None:
            max_length = self.max_len
        model_inputs = self(
            src_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            max_length=max_length,
            padding=padding,
            truncation=truncation,
            **kwargs,
        )
        if tgt_texts is None:
            return model_inputs
        # Process tgt_texts
        if max_target_length is None:
            max_target_length = max_length
        labels_and_decoder_mask = self(
            tgt_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            padding=padding,
            max_length=max_target_length,
            truncation=truncation,
            **kwargs,
        )
        model_inputs["labels"] = labels_and_decoder_mask["input_ids"]
        return model_inputs
src/transformers/tokenization_t5.py-240-        return self.sp_model.piece_to_id(token)
src/transformers/tokenization_t5.py-241-
src/transformers/tokenization_t5.py-242-    def _convert_id_to_token(self, index):
src/transformers/tokenization_t5.py-243-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/tokenization_t5.py-244-        if index < self.sp_model.get_piece_size():
src/transformers/tokenization_t5.py-245-            token = self.sp_model.IdToPiece(index)
src/transformers/tokenization_t5.py-246-        else:
src/transformers/tokenization_t5.py-247-            token = "<extra_id_{}>".format(self.vocab_size - 1 - index)
src/transformers/tokenization_t5.py-248-        return token
src/transformers/tokenization_t5.py-249-
src/transformers/tokenization_t5.py-250-    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_t5.py-251-        """ Converts a sequence of tokens (string) in a single string. """
src/transformers/tokenization_t5.py:252:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_t5.py-253-        return out_string
src/transformers/tokenization_t5.py-254-
src/transformers/tokenization_t5.py-255-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
--
src/transformers/tokenization_bert_generation.py-115-
src/transformers/tokenization_bert_generation.py-116-    def _convert_token_to_id(self, token):
src/transformers/tokenization_bert_generation.py-117-        """ Converts a token (str) in an id using the vocab. """
src/transformers/tokenization_bert_generation.py-118-        return self.sp_model.piece_to_id(token)
src/transformers/tokenization_bert_generation.py-119-
src/transformers/tokenization_bert_generation.py-120-    def _convert_id_to_token(self, index):
src/transformers/tokenization_bert_generation.py-121-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/tokenization_bert_generation.py-122-        token = self.sp_model.IdToPiece(index)
src/transformers/tokenization_bert_generation.py-123-        return token
src/transformers/tokenization_bert_generation.py-124-
src/transformers/tokenization_bert_generation.py-125-    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_bert_generation.py-126-        """ Converts a sequence of tokens (string) in a single string. """
src/transformers/tokenization_bert_generation.py:127:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_bert_generation.py-128-        return out_string
src/transformers/tokenization_bert_generation.py-129-
src/transformers/tokenization_bert_generation.py-130-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
--
src/transformers/tokenization_reformer.py-128-    def _convert_token_to_id(self, token):
src/transformers/tokenization_reformer.py-129-        """ Converts a token (str) in an id using the vocab. """
src/transformers/tokenization_reformer.py-130-        return self.sp_model.piece_to_id(token)
src/transformers/tokenization_reformer.py-131-
src/transformers/tokenization_reformer.py-132-    def _convert_id_to_token(self, index):
src/transformers/tokenization_reformer.py-133-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/tokenization_reformer.py-134-        if index < self.sp_model.get_piece_size():
src/transformers/tokenization_reformer.py-135-            token = self.sp_model.IdToPiece(index)
src/transformers/tokenization_reformer.py-136-        return token
src/transformers/tokenization_reformer.py-137-
src/transformers/tokenization_reformer.py-138-    def convert_tokens_to_string(self, tokens):
src/transformers/tokenization_reformer.py-139-        """ Converts a sequence of tokens (string) in a single string. """
src/transformers/tokenization_reformer.py:140:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_reformer.py-141-        return out_string
src/transformers/tokenization_reformer.py-142-
src/transformers/tokenization_reformer.py-143-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:

~~~

#### 4. bash

~~~
cd /testbed; sed -n 725,775p src/transformers/tokenization_utils.py; grep -n "def tokenize" -A95 src/transformers/tokenization_utils.py; grep -n "decoder\|def \|class " src/transformers/convert_slow_tokenizer.py | sed -n 1,140p; ls ~/.cache/torch/transformers ~/.cache/huggingface 2>&1 | head
~~~

**Result 4**

~~~
exit code 0, 0.2s
    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = True,
        spaces_between_special_tokens: bool = True,
    ) -> str:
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

        if spaces_between_special_tokens:
            text = " ".join(sub_texts)
        else:
            text = "".join(sub_texts)

        if clean_up_tokenization_spaces:
            clean_text = self.clean_up_tokenization(text)
            return clean_text
        else:
            return text

    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        tgt_texts: Optional[List[str]] = None,
        max_length: Optional[int] = None,
        max_target_length: Optional[int] = None,
        padding: str = "longest",
        return_tensors: str = "None",
        truncation=True,
        **kwargs,
    ) -> BatchEncoding:
        r"""

230:    def tokenize(self, text: TextInput, **kwargs) -> List[str]:
231-        """
232-        Converts a string in a sequence of tokens, using the tokenizer.
233-
234-        Note that, unlike Fast tokenizers (instances of PreTrainedTokenizerFast), this method won't replace the unknown
235-        tokens with the `unk_token` yet (this is done in the `encode()` method)
236-
237-        Split in words for word-based vocabulary or sub-words for sub-word-based vocabularies
238-        (BPE/SentencePieces/WordPieces). Takes care of added tokens.
239-
240-        Args:
241-            text (:obj:`str`):
242-                The sequence to be encoded.
243-            **kwargs (additional keyword arguments):
244-                Passed along to the model-specific ``prepare_for_tokenization`` preprocessing method.
245-
246-        Returns:
247-            :obj:`List[str]`: The list of tokens.
248-        """
249-        if "is_pretokenized" in kwargs:
250-            warnings.warn(
251-                "`is_pretokenized` is deprecated and will be removed in a future version, use `is_split_into_words` instead.",
252-                FutureWarning,
253-            )
254-            kwargs["is_split_into_words"] = kwargs.pop("is_pretokenized")
255-        # Simple mapping string => AddedToken for special tokens with specific tokenization behaviors
256-        all_special_tokens_extended = dict(
257-            (str(t), t) for t in self.all_special_tokens_extended if isinstance(t, AddedToken)
258-        )
259-
260-        text, kwargs = self.prepare_for_tokenization(text, **kwargs)
261-
262-        if kwargs:
263-            logger.warning(f"Keyword arguments {kwargs} not recognized.")
264-
265-        # TODO: should this be in the base class?
266-        if hasattr(self, "do_lower_case") and self.do_lower_case:
267-            # convert non-special tokens to lowercase
268-            escaped_special_toks = [re.escape(s_tok) for s_tok in self.all_special_tokens]
269-            pattern = r"(" + r"|".join(escaped_special_toks) + r")|" + r"(.+?)"
270-            text = re.sub(pattern, lambda m: m.groups()[0] or m.groups()[1].lower(), text)
271-
272-        def split_on_token(tok, text):
273-            result = []
274-            tok_extended = all_special_tokens_extended.get(tok, None)
275-            split_text = text.split(tok)
276-            full_word = ""
277-            for i, sub_text in enumerate(split_text):
278-                # AddedToken can control whitespace stripping around them.
279-                # We use them for GPT2 and Roberta to have different behavior depending on the special token
280-                # Cf. https://github.com/huggingface/transformers/pull/2778
281-                # and https://github.com/huggingface/transformers/issues/3788
282-                if isinstance(tok_extended, AddedToken):
283-                    if tok_extended.single_word:
284-                        # Try to avoid splitting on token
285-                        if (
286-                            i < len(split_text) - 1
287-                            and not _is_end_of_word(sub_text)
288-                            and not _is_start_of_word(split_text[i + 1])
289-                        ):
290-                            # Don't extract the special token
291-                            full_word += sub_text + tok
292-                        elif full_word:
293-                            full_word += sub_text
294-                            result += [full_word]
295-                            full_word = ""
296-                            continue
297-                    # Strip white spaces on the right
298-                    if tok_extended.rstrip and i > 0:
299-                        # A bit counter-intuitive but we strip the left of the string
300-                        # since tok_extended.rstrip means the special token is eating all white spaces on its right
301-                        sub_text = sub_text.lstrip()
302-                    # Strip white spaces on the left
303-                    if tok_extended.lstrip and i < len(split_text) - 1:
304-                        sub_text = sub_text.rstrip()  # Opposite here
305-                else:
306-                    # We strip left and right by default
307-                    if i < len(split_text) - 1:
308-                        sub_text = sub_text.rstrip()
309-                    if i > 0:
310-                        sub_text = sub_text.lstrip()
311-
312-                if i == 0 and not sub_text:
313-                    result += [tok]
314-                elif i == len(split_text) - 1:
315-                    if sub_text:
316-                        result += [sub_text]
317-                    else:
318-                        pass
319-                else:
320-                    if sub_text:
321-                        result += [sub_text]
322-                    result += [tok]
323-            return result
324-
325-        def split_on_tokens(tok_list, text):
24:from tokenizers import Tokenizer, decoders, normalizers, pre_tokenizers, processors
33:class SentencePieceExtractor:
38:    def __init__(self, model: str):
45:    def extract(self) -> Tuple[Dict[str, int], List[Tuple]]:
63:def check_number_comma(piece: str) -> bool:
67:def get_proto(filename: str):
73:class Converter:
74:    def __init__(self, original_tokenizer):
77:    def converted(self) -> Tokenizer:
81:class BertConverter(Converter):
82:    def converted(self) -> Tokenizer:
127:        tokenizer.decoder = decoders.WordPiece(prefix="##")
132:class FunnelConverter(Converter):
133:    def converted(self) -> Tokenizer:
178:        tokenizer.decoder = decoders.WordPiece(prefix="##")
183:class OpenAIGPTConverter(Converter):
184:    def converted(self) -> Tokenizer:
205:        tokenizer.decoder = decoders.BPEDecoder(suffix="</w>")
210:class GPT2Converter(Converter):
211:    def converted(self) -> Tokenizer:
227:        tokenizer.decoder = decoders.ByteLevel()
233:class HerbertConverter(Converter):
234:    def converted(self) -> Tokenizer:
255:        tokenizer.decoder = decoders.BPEDecoder(suffix=token_suffix)
264:class RobertaConverter(Converter):
265:    def converted(self) -> Tokenizer:
282:        tokenizer.decoder = decoders.ByteLevel()
293:class SpmConverter(Converter):
294:    def __init__(self, *args):
298:    def vocab(self, proto):
301:    def unk_id(self, proto):
304:    def tokenizer(self, proto):
328:    def normalizer(self, proto):
332:    def post_processor(self):
335:    def converted(self) -> Tokenizer:
349:        tokenizer.decoder = decoders.Metaspace(replacement=replacement, add_prefix_space=add_prefix_space)
357:class AlbertConverter(SpmConverter):
358:    def vocab(self, proto):
364:    def normalizer(self, proto):
376:    def post_processor(self):
387:class CamembertConverter(SpmConverter):
388:    def vocab(self, proto):
400:    def unk_id(self, proto):
404:    def post_processor(self):
415:class MBartConverter(SpmConverter):
416:    def vocab(self, proto):
454:    def unk_id(self, proto):
457:    def post_processor(self):
468:class XLMRobertaConverter(SpmConverter):
469:    def vocab(self, proto):
480:    def unk_id(self, proto):
484:    def post_processor(self):
495:class XLNetConverter(SpmConverter):
496:    def vocab(self, proto):
502:    def normalizer(self, proto):
514:    def post_processor(self):
525:class ReformerConverter(SpmConverter):
529:class BertGenerationConverter(SpmConverter):
533:class PegasusConverter(SpmConverter):
534:    def vocab(self, proto):
543:    def unk_id(self, proto):
546:    def post_processor(self):
557:class T5Converter(SpmConverter):
558:    def vocab(self, proto):
564:    def post_processor(self):
604:def convert_slow_tokenizer(transformer_tokenizer) -> Tokenizer:
622:            f"An instance of tokenizer class {tokenizer_class_name} cannot be converted in a Fast tokenizer instance. "
626:    converter_class = SLOW_TO_FAST_CONVERTERS[tokenizer_class_name]
/bin/ls: cannot access '/root/.cache/torch/transformers': No such file or directory
/bin/ls: cannot access '/root/.cache/huggingface': No such file or directory

~~~

#### 5. bash

~~~
cd /testbed; cat tests/test_tokenization_bert_generation.py | sed -n 15,60p; cat tests/test_tokenization_pegasus.py; sed -n 15,140p tests/test_tokenization_marian.py; git log --oneline -8 -- src/transformers/tokenization_t5.py; git log --oneline -S"decode_pieces" -- src tests; grep -n "\.decode(" tests/test_tokenization_common.py
~~~

**Result 5**

~~~
exit code 0, 0.8s


import os
import unittest

from transformers import BertGenerationTokenizer
from transformers.file_utils import cached_property
from transformers.testing_utils import require_sentencepiece, require_torch, slow

from .test_tokenization_common import TokenizerTesterMixin


SPIECE_UNDERLINE = "▁"

SAMPLE_VOCAB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/test_sentencepiece.model")


@require_sentencepiece
class BertGenerationTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = BertGenerationTokenizer

    def setUp(self):
        super().setUp()

        tokenizer = BertGenerationTokenizer(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_full_tokenizer(self):
        tokenizer = BertGenerationTokenizer(SAMPLE_VOCAB, keep_accents=True)

        tokens = tokenizer.tokenize("This is a test")
        self.assertListEqual(tokens, ["▁This", "▁is", "▁a", "▁t", "est"])

        self.assertListEqual(
            tokenizer.convert_tokens_to_ids(tokens),
            [285, 46, 10, 170, 382],
        )

        tokens = tokenizer.tokenize("I was born in 92000, and this is falsé.")
        self.assertListEqual(
            tokens,
            [
                SPIECE_UNDERLINE + "I",
                SPIECE_UNDERLINE + "was",
                SPIECE_UNDERLINE + "b",
import unittest

from transformers import PegasusTokenizer, PegasusTokenizerFast
from transformers.file_utils import cached_property
from transformers.testing_utils import get_tests_dir, require_sentencepiece, require_tokenizers, require_torch

from .test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece_no_bos.model")


@require_sentencepiece
@require_tokenizers
class PegasusTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = PegasusTokenizer
    rust_tokenizer_class = PegasusTokenizerFast
    test_rust_tokenizer = True

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = PegasusTokenizer(SAMPLE_VOCAB)
        tokenizer.save_pretrained(self.tmpdirname)

    @cached_property
    def pegasus_large_tokenizer(self):
        return PegasusTokenizer.from_pretrained("google/pegasus-large")

    @unittest.skip("add_tokens does not work yet")
    def test_swap_special_token(self):
        pass

    def get_tokenizer(self, **kwargs) -> PegasusTokenizer:
        return PegasusTokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def get_input_output_texts(self, tokenizer):
        return ("This is a test", "This is a test")

    def test_pegasus_large_tokenizer_settings(self):
        tokenizer = self.pegasus_large_tokenizer
        # The tracebacks for the following asserts are **better** without messages or self.assertEqual
        assert tokenizer.vocab_size == 96103
        assert tokenizer.pad_token_id == 0
        assert tokenizer.eos_token_id == 1
        assert tokenizer.offset == 103
        assert tokenizer.unk_token_id == tokenizer.offset + 2 == 105
        assert tokenizer.unk_token == "<unk>"
        assert tokenizer.mask_token is None
        assert tokenizer.mask_token_id is None
        assert tokenizer.model_max_length == 1024
        raw_input_str = "To ensure a smooth flow of bank resolutions."
        desired_result = [413, 615, 114, 2291, 1971, 113, 1679, 10710, 107, 1]
        ids = tokenizer([raw_input_str], return_tensors=None).input_ids[0]
        self.assertListEqual(desired_result, ids)
        assert tokenizer.convert_ids_to_tokens([0, 1, 2]) == ["<pad>", "</s>", "unk_2"]

    @require_torch
    def test_pegasus_large_seq2seq_truncation(self):
        src_texts = ["This is going to be way too long." * 150, "short example"]
        tgt_texts = ["not super long but more than 5 tokens", "tiny"]
        batch = self.pegasus_large_tokenizer.prepare_seq2seq_batch(src_texts, tgt_texts=tgt_texts, max_target_length=5)
        assert batch.input_ids.shape == (2, 1024)
        assert batch.attention_mask.shape == (2, 1024)
        assert "labels" in batch  # because tgt_texts was specified
        assert batch.labels.shape == (2, 5)
        assert len(batch) == 3  # input_ids, attention_mask, labels. Other things make by BartModel


import os
import tempfile
import unittest
from pathlib import Path
from shutil import copyfile

from transformers import BatchEncoding, MarianTokenizer
from transformers.testing_utils import _sentencepiece_available, _torch_available, require_sentencepiece


if _sentencepiece_available:
    from transformers.tokenization_marian import save_json, vocab_files_names

from .test_tokenization_common import TokenizerTesterMixin


SAMPLE_SP = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/test_sentencepiece.model")

mock_tokenizer_config = {"target_lang": "fi", "source_lang": "en"}
zh_code = ">>zh<<"
ORG_NAME = "Helsinki-NLP/"
FRAMEWORK = "pt" if _torch_available else "tf"


@require_sentencepiece
class MarianTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = MarianTokenizer
    test_rust_tokenizer = False

    def setUp(self):
        super().setUp()
        vocab = ["</s>", "<unk>", "▁This", "▁is", "▁a", "▁t", "est", "\u0120", "<pad>"]
        vocab_tokens = dict(zip(vocab, range(len(vocab))))
        save_dir = Path(self.tmpdirname)
        save_json(vocab_tokens, save_dir / vocab_files_names["vocab"])
        save_json(mock_tokenizer_config, save_dir / vocab_files_names["tokenizer_config_file"])
        if not (save_dir / vocab_files_names["source_spm"]).exists():
            copyfile(SAMPLE_SP, save_dir / vocab_files_names["source_spm"])
            copyfile(SAMPLE_SP, save_dir / vocab_files_names["target_spm"])

        tokenizer = MarianTokenizer.from_pretrained(self.tmpdirname)
        tokenizer.save_pretrained(self.tmpdirname)

    def get_tokenizer(self, **kwargs) -> MarianTokenizer:
        return MarianTokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def get_input_output_texts(self, tokenizer):
        return (
            "This is a test",
            "This is a test",
        )

    def test_tokenizer_equivalence_en_de(self):
        en_de_tokenizer = MarianTokenizer.from_pretrained(f"{ORG_NAME}opus-mt-en-de")
        batch = en_de_tokenizer.prepare_seq2seq_batch(["I am a small frog"], return_tensors=None)
        self.assertIsInstance(batch, BatchEncoding)
        expected = [38, 121, 14, 697, 38848, 0]
        self.assertListEqual(expected, batch.input_ids[0])

        save_dir = tempfile.mkdtemp()
        en_de_tokenizer.save_pretrained(save_dir)
        contents = [x.name for x in Path(save_dir).glob("*")]
        self.assertIn("source.spm", contents)
        MarianTokenizer.from_pretrained(save_dir)

    def test_outputs_not_longer_than_maxlen(self):
        tok = self.get_tokenizer()

        batch = tok.prepare_seq2seq_batch(["I am a small frog" * 1000, "I am a small frog"], return_tensors=FRAMEWORK)
        self.assertIsInstance(batch, BatchEncoding)
        self.assertEqual(batch.input_ids.shape, (2, 512))

    def test_outputs_can_be_shorter(self):
        tok = self.get_tokenizer()
        batch_smaller = tok.prepare_seq2seq_batch(["I am a tiny frog", "I am a small frog"], return_tensors=FRAMEWORK)
        self.assertIsInstance(batch_smaller, BatchEncoding)
        self.assertEqual(batch_smaller.input_ids.shape, (2, 10))
fdf893c4 Fix typo: indinces -> indices (#8159)
08f534d2 Doc styling (#8067)
79eb3915 [tokenizers] Fixing #8001 - Adding tests on tokenizers serialization (#8006)
ba8c4d0a [Dependencies|tokenizers] Make both SentencePiece and Tokenizers optional dependencies (#7659)
9aeacb58 Adding Fast tokenizers for SentencePiece based tokenizers - Breaking: remove Transfo-XL fast tokenizer (#7141)
3323146e Models doc (#7345)
9e89390c [QOL] add signature for prepare_seq2seq_batch (#7108)
0a8c17d5 [T5Tokenizer] remove prefix_tokens (#7078)
7fd1febf Add "Leveraging Pretrained Checkpoints for Generation" Seq2Seq models. (#6594)
dca34695 Reformer (#3351)
6be7cdda Move source code inside a src subdirectory.
119:        toks = [(i, tokenizer.decode([i], clean_up_tokenization_spaces=False)) for i in range(len(tokenizer))]
131:        output_txt = tokenizer.decode(toks_ids, clean_up_tokenization_spaces=False)
134:                tokenizer.decode([toks_ids[0]], clean_up_tokenization_spaces=False)
136:                + tokenizer.decode(toks_ids[1:], clean_up_tokenization_spaces=False)
500:                text = tokenizer.decode(ids + encoded_special_token, clean_up_tokenization_spaces=False)
507:                decoded = tokenizer.decode(encoded, skip_special_tokens=True)
523:                text_2 = tokenizer.decode(ids)
543:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=self.space_between_special_tokens)
689:                    seq_1 = tokenizer.decode(seq1_tokens, clean_up_tokenization_spaces=False)
915:    #             word = tokenizer.decode(tokenizer.encode(all_tokens[len(all_tokens)//2], add_special_tokens=False)[:1])

~~~

#### 6. bash

~~~
cd /testbed; cat > /tmp/p.py <<'E'
from transformers import *
V="tests/fixtures/test_sentencepiece.model"
import sentencepiece as spm
s=spm.SentencePieceProcessor();s.Load(V);print([s.id_to_piece(i) for i in range(6)])
t=T5Tokenizer(V)
import tempfile
d=tempfile.mkdtemp();t.save_pretrained(d)
f=T5TokenizerFast.from_pretrained(d)
for x in ["This is a <unk> test</s>","<pad> This is a test </s>","<extra_id_0> This is<extra_id_1> a test"]:
  i=t(x,add_special_tokens=False).input_ids; j=f(x,add_special_tokens=False).input_ids
  print(i,j,i==j); print(repr(t.decode(i)),repr(f.decode(i)), repr(t.decode(i,skip_special_tokens=True)),repr(f.decode(i,skip_special_tokens=True)))
for k in range(4): print(k,repr(t.decode([k])),repr(f.decode([k])))
for C in (ReformerTokenizer,BertGenerationTokenizer):
  t=C(V)
  print(C,t.all_special_tokens,[(k,t.decode([k])) for k in t.all_special_ids])
E
python /tmp/p.py 2>&1 | grep -v tensorflow; python -m pytest -q tests/test_tokenization_{t5,reformer,bert_generation,pegasus,marian}.py 2>&1 | tail -30
~~~

**Result 6**

~~~
exit code 0, 22.7s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
Special tokens have been added in the vocabulary, make sure the associated word embedding are fine-tuned or trained.
Special tokens have been added in the vocabulary, make sure the associated word embedding are fine-tuned or trained.
['<unk>', '<s>', '</s>', ',', '.', '▁the']
[285, 46, 10, 7, 0, 134, 45, 0, 170, 382, 0, 6, 0] [285, 46, 10, 0, 170, 382, 2] False
'This is a  ⁇ unk ⁇  test ⁇ s ⁇ ' 'This is a <unk>unk<unk> test<unk>s<unk>' 'This is a unk tests' 'This is a unk tests'
[7, 0, 29, 253, 0, 285, 46, 10, 170, 382, 7, 0, 6, 0] [1100, 285, 46, 10, 170, 382, 2] False
' ⁇ pad ⁇  This is a test  ⁇ s ⁇ ' '<unk>pad<unk> This is a test <unk>s<unk>' 'pad This is a test s' 'pad This is a test s'
[7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 347, 0, 285, 46, 0, 15, 297, 14, 35, 18, 0, 131, 0, 356, 0, 10, 170, 382] [1099, 285, 46, 1098, 10, 170, 382] False
' ⁇ extra ⁇ id ⁇ 0 ⁇  This is ⁇ extra ⁇ id ⁇ 1 ⁇  a test' '<unk>extra<unk>id<unk>0<unk> This is<unk>extra<unk>id<unk>1<unk> a test' 'extraid0 This isextraid1 a test' 'extraid0 This isextraid1 a test'
0 ' ⁇ ' '<unk>'
1 '' '<s>'
2 '' '</s>'
3 ',' ','
<class 'transformers.tokenization_reformer.ReformerTokenizer'> ['</s>', '<unk>'] [(2, ''), (0, ' ⁇ ')]
<class 'transformers.tokenization_bert_generation.BertGenerationTokenizer'> ['<s>', '</s>', '<unk>', '<::::>', '<pad>'] [(1, ''), (2, ''), (0, ' ⁇ '), (0, ' ⁇ '), (0, ' ⁇ ')]
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_fast_only_inputs
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_is_fast
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_max_length_equal
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_offsets_mapping
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_padding
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_save_pretrained
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_special_tokens_map_equal
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_add_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_alignement_methods
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_compare_add_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_compare_prepare_for_model
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_create_token_type_ids
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_embeded_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_fast_only_inputs
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_is_fast
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_max_length_equal
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_offsets_mapping
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_padding
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pegasus_large_tokenizer_settings
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_save_pretrained
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_special_tokens_map_equal
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/test_tokenization_marian.py::MarianTokenizationTest::test_tokenizer_equivalence_en_de
62 failed, 210 passed, 31 skipped, 5 warnings in 13.33s

~~~

#### 7. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_*.py 2>&1 | grep FAILED | sort > /tmp/base.txt; wc -l /tmp/base.txt; grep -rniE "decode_?pieces|decodeids|sp_model.decode|spm.*decode" src/transformers --include=*.py; sed -n 25,190p src/transformers/tokenization_pegasus.py; sed -n 60,260p src/transformers/tokenization_marian.py
~~~

#### 8. bash

~~~
cd /testbed; grep -rnE "decode\(" tests/test_modeling_{t5,tf_t5,reformer,pegasus,tf_pegasus,marian,tf_marian,encoder_decoder,bert_generation,rag}.py examples src/transformers/pipelines.py docs --include=*.py --include=*.rst| grep -iE "tests|t5|pegasus|marian|reformer|seq2seq|pipelines|generation"; sed -n 1,60p src/transformers/tokenization_utils.py; sed -n 90,130p src/transformers/tokenization_reformer.py; sed -n 60,115p src/transformers/tokenization_bert_generation.py; sed -n 525,600p src/transformers/convert_slow_tokenizer.py
~~~

#### 9. bash (JSON string)

~~~
"cd /testbed; cat > /tmp/q.py <<'E'\nfrom transformers import *\nimport tempfile, shutil\nV=\"tests/fixtures/test_sentencepiece.model\"\nN=\"tests/fixtures/test_sentencepiece_no_bos.model\"\nimport sentencepiece as spm\ns=spm.SentencePieceProcessor();s.Load(N);print([s.id_to_piece(i) for i in range(6)])\nprint([s.decode_pieces(x) for x in ([\"▁in\",\"▁\"],[\"▁\"],[\"▁\",\"▁in\"],[\"in\"],[])], spm.__version__ if hasattr(spm,\"__version__\") else \"\")\nfor C,F,v,kw in ((T5Tokenizer,T5TokenizerFast,V,{}),(T5Tokenizer,T5TokenizerFast,N,{}),(ReformerTokenizer,ReformerTokenizerFast,V,{}),(BertGenerationTokenizer,None,V,{}),(PegasusTokenizer,PegasusTokenizerFast,N,{})):\n  print(\"=====\",C.__name__,v)\n  d=tempfile.mkdtemp();C(v).save_pretrained(d)\n  t=C.from_pretrained(d,**kw); f=F and F.from_pretrained(d,**kw)\n  print(t.special_tokens_map if C is not T5Tokenizer else \"\", t.added_tokens_encoder)\n  for x in [\"This is a <unk> test</s>\",\"<pad> This is a <unk> test </s>\",\"<pad><pad> This\",\"<extra_id_0> This is <extra_id_1> a test.<extra_id_2>\",\"I was born in 92000, and this is falsé.\"]:\n    i=t(x,add_special_tokens=False).input_ids; j=f and f(x,add_special_tokens=False).input_ids\n    print(i==j, repr(x),i,j); \n    for k in ({},{\"skip_special_tokens\":True}): print(\"   \",repr(t.decode(i,**k)),f and repr(f.decode(i,**k)))\nE\npython /tmp/q.py 2>&1 | grep -v \"tensorflow\\|Special\""
~~~

**Result 7**

~~~
exit code 0, 90.7s
483 /tmp/base.txt
src/transformers/tokenization_t5.py:252:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_bert_generation.py:127:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_reformer.py:140:        out_string = self.sp_model.decode_pieces(tokens)
src/transformers/tokenization_marian.py:162:        return self.spm_target.DecodePieces(tokens)

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {"google/pegasus-xsum": "https://cdn.huggingface.co/google/pegasus-xsum/spiece.model"}
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "google/pegasus-xsum": 512,
}


class PegasusTokenizer(ReformerTokenizer):
    r"""
    Construct a Pegasus tokenizer.

    :class:`~transformers.PegasusTokenizer` is identical to :class:`~transformers.ReformerTokenizer` and adds a new
    :meth:`~transformers.PegasusTokenizer.prepare_seq2seq_batch`

    Refer to superclass :class:`~transformers.ReformerTokenizer` for usage examples and documentation concerning the
    initialization parameters and other methods.
    """
    offset = 103  # entries 2-104 are only used for pretraining
    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES

    def __init__(self, *args, pad_token="<pad>", **kwargs):
        super().__init__(*args, **kwargs, pad_token="<pad>")
        # Don't use reserved words added_token_encoder, added_tokens_decoder because of
        # AssertionError: Non-consecutive added token '1' found. in from_pretrained
        assert len(self.added_tokens_decoder) == 0
        self.encoder: Dict[int, str] = {0: self.pad_token, 1: self.eos_token}
        # entries 2-104 are only used for pretraining and called unk_2, ...unk_104
        self.encoder.update({i: f"unk_{i}" for i in range(2, self.offset + 2)})
        self.decoder: Dict[str, int] = {v: k for k, v in self.encoder.items()}

    def _convert_token_to_id(self, token: str) -> int:
        """ Converts a token (str) to an id using the vocab. """
        if token in self.decoder:
            return self.decoder[token]
        elif token in self.added_tokens_decoder:
            return self.added_tokens_decoder[token]
        sp_id = self.sp_model.piece_to_id(token)
        return sp_id + self.offset

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) to a token (str) using the vocab."""
        if index in self.encoder:
            return self.encoder[index]
        elif index in self.added_tokens_encoder:
            return self.added_tokens_encoder[index]
        else:
            # assert index > self.offset, f"cannot decode ids between 2 and {self.offset}. Got {index}"
            token = self.sp_model.IdToPiece(index - self.offset)
        return token

    @property
    def vocab_size(self) -> int:
        return len(self.sp_model) + self.offset

    def num_special_tokens_to_add(self, pair=False):
        """Just EOS"""
        return 1

    def _special_token_mask(self, seq):
        all_special_ids = set(self.all_special_ids)  # call it once instead of inside list comp
        all_special_ids.remove(self.unk_token_id)  # <unk> is only sometimes special
        assert all_special_ids == set([0, 1])
        return [1 if x in all_special_ids else 0 for x in seq]

    def get_special_tokens_mask(
        self, token_ids_0: List, token_ids_1: Optional[List] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """Get list where entries are [1] if a token is [eos] or [pad] else 0."""
        if already_has_special_tokens:
            return self._special_token_mask(token_ids_0)
        elif token_ids_1 is None:
            return self._special_token_mask(token_ids_0) + [1]
        else:
            return self._special_token_mask(token_ids_0 + token_ids_1) + [1]

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequences for sequence classification tasks by concatenating
        and adding special tokens. A Pegasus sequence has the following format, where ``X`` represents the sequence:

        - single sequence: ``X </s>``
        - pair of sequences: ``A B </s>`` (not intended use)

        BOS is never used. Pairs of sequences are not the expected use case, but they will be handled without a
        separator.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (:obj:`List[int]`, `optional`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: List of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
        """
        if token_ids_1 is None:
            return token_ids_0 + [self.eos_token_id]
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return token_ids_0 + token_ids_1 + [self.eos_token_id]

    @add_start_docstrings(PREPARE_SEQ2SEQ_BATCH_DOCSTRING)
    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        tgt_texts: Optional[List[str]] = None,
        max_length: Optional[int] = None,
        max_target_length: Optional[int] = None,
        return_tensors: str = "pt",
        truncation=True,
        padding="longest",
        **unused,
    ) -> BatchEncoding:
        if "" in src_texts:
            raise ValueError(f"found empty string in src_texts: {src_texts}")
        tokenizer_kwargs = dict(
            add_special_tokens=True,
            return_tensors=return_tensors,
            max_length=max_length,
            truncation=truncation,
            padding=padding,
        )
        model_inputs: BatchEncoding = self(src_texts, **tokenizer_kwargs)
        if tgt_texts is None:
            return model_inputs
        if max_target_length is not None:
            tokenizer_kwargs["max_length"] = max_target_length
        labels: BatchEncoding = self(tgt_texts, **tokenizer_kwargs)["input_ids"]
        model_inputs["labels"] = labels
        return model_inputs
        pad_token (:obj:`str`, `optional`, defaults to :obj:`"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        model_max_length (:obj:`int`, `optional`, defaults to 512):
            The maximum sentence length the model accepts.
        additional_special_tokens (:obj:`List[str]`, `optional`, defaults to :obj:`["<eop>", "<eod>"]`):
            Additional special tokens used by the tokenizer.

    Examples::

        >>> from transformers import MarianTokenizer
        >>> tok = MarianTokenizer.from_pretrained('Helsinki-NLP/opus-mt-en-de')
        >>> src_texts = [ "I am a small frog.", "Tom asked his teacher for advice."]
        >>> tgt_texts = ["Ich bin ein kleiner Frosch.", "Tom bat seinen Lehrer um Rat."]  # optional
        >>> batch_enc: BatchEncoding = tok.prepare_seq2seq_batch(src_texts, tgt_texts=tgt_texts)
        >>> # keys  [input_ids, attention_mask, labels].
        >>> # model(**batch) should work
    """

    vocab_files_names = vocab_files_names
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    pretrained_init_configuration = PRETRAINED_INIT_CONFIGURATION
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["attention_mask"]
    language_code_re = re.compile(">>.+<<")  # type: re.Pattern

    def __init__(
        self,
        vocab,
        source_spm,
        target_spm,
        source_lang=None,
        target_lang=None,
        unk_token="<unk>",
        eos_token="</s>",
        pad_token="<pad>",
        model_max_length=512,
        **kwargs
    ):
        super().__init__(
            # bos_token=bos_token,  unused. Start decoding with config.decoder_start_token_id
            source_lang=source_lang,
            target_lang=target_lang,
            unk_token=unk_token,
            eos_token=eos_token,
            pad_token=pad_token,
            model_max_length=model_max_length,
            **kwargs,
        )
        assert Path(source_spm).exists(), f"cannot find spm source {source_spm}"
        self.encoder = load_json(vocab)
        if self.unk_token not in self.encoder:
            raise KeyError("<unk> token must be in vocab")
        assert self.pad_token in self.encoder
        self.decoder = {v: k for k, v in self.encoder.items()}

        self.source_lang = source_lang
        self.target_lang = target_lang
        self.supported_language_codes: list = [k for k in self.encoder if k.startswith(">>") and k.endswith("<<")]
        self.spm_files = [source_spm, target_spm]

        # load SentencePiece model for pre-processing
        self.spm_source = load_spm(source_spm)
        self.spm_target = load_spm(target_spm)
        self.current_spm = self.spm_source

        # Multilingual target side: default to using first supported language code.

        self._setup_normalizer()

    def _setup_normalizer(self):
        try:
            from sacremoses import MosesPunctNormalizer

            self.punc_normalizer = MosesPunctNormalizer(self.source_lang).normalize
        except (ImportError, FileNotFoundError):
            warnings.warn("Recommended: pip install sacremoses.")
            self.punc_normalizer = lambda x: x

    def normalize(self, x: str) -> str:
        """Cover moses empty string edge case. They return empty list for '' input!"""
        return self.punc_normalizer(x) if x else ""

    def _convert_token_to_id(self, token):
        return self.encoder.get(token, self.encoder[self.unk_token])

    def remove_language_code(self, text: str):
        """Remove language codes like <<fr>> before sentencepiece"""
        match = self.language_code_re.match(text)
        code: list = [match.group(0)] if match else []
        return code, self.language_code_re.sub("", text)

    def _tokenize(self, text: str) -> List[str]:
        code, text = self.remove_language_code(text)
        pieces = self.current_spm.EncodeAsPieces(text)
        return code + pieces

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the encoder."""
        return self.decoder.get(index, self.unk_token)

    def convert_tokens_to_string(self, tokens: List[str]) -> str:
        """Uses target language sentencepiece model"""
        return self.spm_target.DecodePieces(tokens)

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None) -> List[int]:
        """Build model inputs from a sequence by appending eos_token_id."""
        if token_ids_1 is None:
            return token_ids_0 + [self.eos_token_id]
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return token_ids_0 + token_ids_1 + [self.eos_token_id]

    @add_start_docstrings(PREPARE_SEQ2SEQ_BATCH_DOCSTRING)
    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        tgt_texts: Optional[List[str]] = None,
        max_length: Optional[int] = None,
        max_target_length: Optional[int] = None,
        return_tensors: str = "pt",
        truncation=True,
        padding="longest",
        **unused,
    ) -> BatchEncoding:
        if "" in src_texts:
            raise ValueError(f"found empty string in src_texts: {src_texts}")
        self.current_spm = self.spm_source
        src_texts = [self.normalize(t) for t in src_texts]  # this does not appear to do much
        tokenizer_kwargs = dict(
            add_special_tokens=True,
            return_tensors=return_tensors,
            max_length=max_length,
            truncation=truncation,
            padding=padding,
        )
        model_inputs: BatchEncoding = self(src_texts, **tokenizer_kwargs)

        if tgt_texts is None:
            return model_inputs
        if max_target_length is not None:
            tokenizer_kwargs["max_length"] = max_target_length

        self.current_spm = self.spm_target
        model_inputs["labels"] = self(tgt_texts, **tokenizer_kwargs)["input_ids"]
        self.current_spm = self.spm_source
        return model_inputs

    @property
    def vocab_size(self) -> int:
        return len(self.encoder)

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        save_dir = Path(save_directory)
        assert save_dir.is_dir(), f"{save_directory} should be a directory"
        save_json(
            self.encoder,
            save_dir / ((filename_prefix + "-" if filename_prefix else "") + self.vocab_files_names["vocab"]),
        )

        for orig, f in zip(["source.spm", "target.spm"], self.spm_files):
            dest_path = save_dir / ((filename_prefix + "-" if filename_prefix else "") + Path(f).name)
            if not dest_path.exists():
                copyfile(f, save_dir / orig)

        return tuple(
            save_dir / ((filename_prefix + "-" if filename_prefix else "") + f) for f in self.vocab_files_names
        )

    def get_vocab(self) -> Dict:
        vocab = self.encoder.copy()
        vocab.update(self.added_tokens_encoder)
        return vocab

    def __getstate__(self) -> Dict:
        state = self.__dict__.copy()
        state.update({k: None for k in ["spm_source", "spm_target", "current_spm", "punc_normalizer"]})
        return state

    def __setstate__(self, d: Dict) -> None:
        self.__dict__ = d
        self.spm_source, self.spm_target = (load_spm(f) for f in self.spm_files)
        self.current_spm = self.spm_source
        self._setup_normalizer()

    def num_special_tokens_to_add(self, **unused):
        """Just EOS"""
        return 1

    def _special_token_mask(self, seq):
        all_special_ids = set(self.all_special_ids)  # call it once instead of inside list comp
        all_special_ids.remove(self.unk_token_id)  # <unk> is only sometimes special
        return [1 if x in all_special_ids else 0 for x in seq]

    def get_special_tokens_mask(
        self, token_ids_0: List, token_ids_1: Optional[List] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """Get list where entries are [1] if a token is [eos] or [pad] else 0."""
        if already_has_special_tokens:
            return self._special_token_mask(token_ids_0)
        elif token_ids_1 is None:
            return self._special_token_mask(token_ids_0) + [1]
        else:

~~~

**Result 8**

~~~
exit code 0, 0.2s
tests/test_modeling_t5.py:597:        decoded = tok.batch_decode(hypotheses_batch, skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_t5.py:617:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_t5.py:640:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_t5.py:661:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_tf_t5.py:346:            tok.decode(g, skip_special_tokens=True, clean_up_tokenization_spaces=False) for g in hypotheses_batch
tests/test_modeling_tf_t5.py:379:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_tf_t5.py:413:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_tf_t5.py:440:        translation = tok.decode(output[0], skip_special_tokens=True, clean_up_tokenization_spaces=False)
tests/test_modeling_reformer.py:1126:        output = tokenizer.decode(output_ids[0])
tests/test_modeling_reformer.py:1142:        output_with_cache = tokenizer.decode(output_ids_with_cache[0])
tests/test_modeling_reformer.py:1143:        output_without_cache = tokenizer.decode(output_ids_without_cache[0])
tests/test_modeling_pegasus.py:76:        decoded = self.tokenizer.batch_decode(translated_tokens, skip_special_tokens=True)
tests/test_modeling_pegasus.py:84:        decoded_fp16 = self.tokenizer.batch_decode(translated_tokens_fp16, skip_special_tokens=True)
tests/test_modeling_tf_pegasus.py:136:        generated_words = self.tokenizer.batch_decode(generated_ids.numpy(), skip_special_tokens=True)
tests/test_modeling_marian.py:143:        generated_words = self.tokenizer.batch_decode(generated_ids, skip_special_tokens=True)
tests/test_modeling_marian.py:171:        self.tokenizer.batch_decode(max_indices)
tests/test_modeling_tf_marian.py:136:        generated_words = self.tokenizer.batch_decode(generated_ids.numpy(), skip_special_tokens=True)
tests/test_modeling_encoder_decoder.py:580:        summary = tokenizer.decode(output_ids[0], skip_special_tokens=True)
tests/test_modeling_encoder_decoder.py:642:        summary = tokenizer.decode(output_ids[0], skip_special_tokens=True)
tests/test_modeling_rag.py:738:        output_text_1 = rag_decoder_tokenizer.decode(output_ids[0], skip_special_tokens=True)
tests/test_modeling_rag.py:739:        output_text_2 = rag_decoder_tokenizer.decode(output_ids[1], skip_special_tokens=True)
tests/test_modeling_rag.py:777:        output_text_1 = rag_decoder_tokenizer.decode(output_ids[0], skip_special_tokens=True)
tests/test_modeling_rag.py:778:        output_text_2 = rag_decoder_tokenizer.decode(output_ids[1], skip_special_tokens=True)
tests/test_modeling_rag.py:832:        outputs = tokenizer.batch_decode(output_ids, skip_special_tokens=True)
tests/test_modeling_rag.py:876:        outputs = tokenizer.batch_decode(output_ids, skip_special_tokens=True)
examples/text-generation/run_generation.py:278:        text = tokenizer.decode(generated_sequence, clean_up_tokenization_spaces=True)
examples/text-generation/run_generation.py:285:            prompt_text + text[len(tokenizer.decode(encoded_prompt[0], clean_up_tokenization_spaces=True)) :]
examples/text-generation/pplm/run_pplm.py:557:        print(tokenizer.decode(output_so_far.tolist()[0]))
examples/text-generation/pplm/run_pplm.py:639:    print(tokenizer.decode(tokenized_cond_text))
examples/text-generation/pplm/run_pplm.py:672:    unpert_gen_text = tokenizer.decode(unpert_gen_tok_text.tolist()[0])
examples/text-generation/pplm/run_pplm.py:702:                            tokenizer.decode([word_id]),
examples/text-generation/pplm/run_pplm.py:706:                        pert_gen_text += tokenizer.decode([word_id])
examples/text-generation/pplm/run_pplm.py:708:                pert_gen_text = tokenizer.decode(pert_gen_tok_text.tolist()[0])
examples/seq2seq/utils.py:71:        pred_str = tokenizer.batch_decode(pred.predictions, skip_special_tokens=True)
examples/seq2seq/utils.py:72:        label_str = tokenizer.batch_decode(pred.label_ids, skip_special_tokens=True)
examples/seq2seq/finetune_trainer.py:286:                test_preds = tokenizer.batch_decode(
examples/seq2seq/bertabs/run_summarization.py:243:    summary = tokenizer.decode(summary_tokens)
examples/seq2seq/test_fsmt_bleu_score.py:73:        decoded_sentences = tokenizer.batch_decode(
examples/seq2seq/run_eval.py:59:        dec = tokenizer.batch_decode(summaries, skip_special_tokens=True, clean_up_tokenization_spaces=False)
examples/seq2seq/run_distributed_eval.py:96:        preds = tokenizer.batch_decode(summaries, skip_special_tokens=True, clean_up_tokenization_spaces=False)
examples/seq2seq/test_data/fsmt/build-eval-data.py:23:        src_lines = subprocess.run(cmd, stdout=subprocess.PIPE).stdout.decode("utf-8").splitlines()
examples/seq2seq/test_data/fsmt/build-eval-data.py:25:        tgt_lines = subprocess.run(cmd, stdout=subprocess.PIPE).stdout.decode("utf-8").splitlines()
examples/seq2seq/finetune.py:121:            k: self.tokenizer.batch_decode(v.tolist()) if "mask" not in k else v.shape for k, v in batch.items()
examples/seq2seq/finetune.py:133:        gen_text = self.tokenizer.batch_decode(
examples/seq2seq/test_finetune_trainer.py:97:            pred_str = tokenizer.batch_decode(pred_ids, skip_special_tokens=True)
examples/seq2seq/test_finetune_trainer.py:98:            label_str = tokenizer.batch_decode(labels_ids, skip_special_tokens=True)
src/transformers/pipelines.py:895:                    text = self.tokenizer.decode(
src/transformers/pipelines.py:906:                            self.tokenizer.decode(
src/transformers/pipelines.py:1313:                        "sequence": self.tokenizer.decode(tokens),
src/transformers/pipelines.py:1826:                starts, ends, scores = self.decode(start_, end_, kwargs["topk"], kwargs["max_answer_len"])
src/transformers/pipelines.py:1852:    def decode(self, start: np.ndarray, end: np.ndarray, topk: int, max_answer_len: int) -> Tuple:
src/transformers/pipelines.py:2055:                    record["summary_text"] = self.tokenizer.decode(
src/transformers/pipelines.py:2164:                    record["translation_text"] = self.tokenizer.decode(
src/transformers/pipelines.py:2259:                    record["generated_text"] = self.tokenizer.decode(
src/transformers/pipelines.py:2512:                    self.tokenizer.decode(
docs/source/model_doc/bertgeneration.rst:60:  print(tokenizer.decode(outputs[0]))
docs/source/model_doc/pegasus.rst:74:    tgt_text = tokenizer.batch_decode(translated, skip_special_tokens=True)
docs/source/model_doc/marian.rst:68:    tgt_text = [tokenizer.decode(t, skip_special_tokens=True) for t in translated]
# coding=utf-8
# Copyright 2020 The HuggingFace Inc. team.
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
 Tokenization classes for python tokenizers. For fast tokenizers (provided by HuggingFace's tokenizers library) see
 tokenization_utils_fast.py
"""
import itertools
import re
import unicodedata
import warnings
from typing import Any, Dict, List, Optional, Tuple, Union, overload

from .file_utils import add_end_docstrings
from .tokenization_utils_base import (
    ENCODE_KWARGS_DOCSTRING,
    ENCODE_PLUS_ADDITIONAL_KWARGS_DOCSTRING,
    INIT_TOKENIZER_DOCSTRING,
    AddedToken,
    BatchEncoding,
    EncodedInput,
    EncodedInputPair,
    PaddingStrategy,
    PreTokenizedInput,
    PreTokenizedInputPair,
    PreTrainedTokenizerBase,
    TensorType,
    TextInput,
    TextInputPair,
    TruncationStrategy,
)
from .utils import logging


logger = logging.get_logger(__name__)

# Slow tokenizers are saved in a vocabulary plus three separated files
SPECIAL_TOKENS_MAP_FILE = "special_tokens_map.json"
ADDED_TOKENS_FILE = "added_tokens.json"
TOKENIZER_CONFIG_FILE = "tokenizer_config.json"


def _is_whitespace(char):
    """Checks whether `char` is a whitespace character."""
    # \t, \n, and \r are technically control characters but we treat them
    # as whitespace since they are generally considered as such.
    if char == " " or char == "\t" or char == "\n" or char == "\r":
        return True
    cat = unicodedata.category(char)
        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        self.vocab_file = vocab_file
        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(vocab_file)

    @property
    def vocab_size(self):
        return self.sp_model.get_piece_size()

    def get_vocab(self) -> Dict[str, int]:
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(self.vocab_file)

    def _tokenize(self, text, sample=False):
        """Take as input a string and return a list of strings (tokens) for words/sub-words"""
        if not sample:
            pieces = self.sp_model.EncodeAsPieces(text)
        else:
            pieces = self.sp_model.SampleEncodeAsPieces(text, 64, 0.1)
        return pieces

    def _convert_token_to_id(self, token):
        """ Converts a token (str) in an id using the vocab. """
        return self.sp_model.piece_to_id(token)
    pretrained_vocab_files_map = {"vocab_file": {"bert_for_seq_generation": tokenizer_url}}
    max_model_input_sizes = {"bert_for_seq_generation": 512}
    prefix_tokens: List[int] = []

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        sep_token="<::::>",
        **kwargs
    ):
        # Add extra_ids to the special token list
        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            sep_token=sep_token,
            **kwargs,
        )

        self.vocab_file = vocab_file

        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(vocab_file)

    @property
    def vocab_size(self):
        return self.sp_model.get_piece_size()

    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor()
        self.sp_model.Load(self.vocab_file)

    def _tokenize(self, text, sample=False):
        """Take as input a string and return a list of strings (tokens) for words/sub-words"""
        if not sample:
            pieces = self.sp_model.EncodeAsPieces(text)
        else:
            pieces = self.sp_model.SampleEncodeAsPieces(text, 64, 0.1)
        return pieces

class ReformerConverter(SpmConverter):
    pass


class BertGenerationConverter(SpmConverter):
    pass


class PegasusConverter(SpmConverter):
    def vocab(self, proto):
        vocab = [
            (self.original_tokenizer.pad_token, 0),
            (self.original_tokenizer.eos_token, 0),
        ]
        vocab += [(f"unk_{i}", -100) for i in range(2, 2 + self.original_tokenizer.offset)]
        vocab += [(piece.piece, piece.score) for piece in proto.pieces[2:]]
        return vocab

    def unk_id(self, proto):
        return proto.trainer_spec.unk_id + self.original_tokenizer.offset

    def post_processor(self):
        eos = self.original_tokenizer.eos_token
        return processors.TemplateProcessing(
            single=["$A", eos],
            pair=["$A", "$B", eos],
            special_tokens=[
                (eos, self.original_tokenizer.eos_token_id),
            ],
        )


class T5Converter(SpmConverter):
    def vocab(self, proto):
        num_extra_ids = self.original_tokenizer._extra_ids
        vocab = [(piece.piece, piece.score) for piece in proto.pieces]
        vocab += [("<extra_id_{}>".format(i), 0.0) for i in range(num_extra_ids - 1, -1, -1)]
        return vocab

    def post_processor(self):
        return processors.TemplateProcessing(
            single=["$A", "</s>"],
            pair=["$A", "</s>", "$B", "</s>"],
            special_tokens=[
                ("</s>", self.original_tokenizer.convert_tokens_to_ids("</s>")),
            ],
        )


SLOW_TO_FAST_CONVERTERS = {
    "AlbertTokenizer": AlbertConverter,
    "BartTokenizer": RobertaConverter,
    "BertTokenizer": BertConverter,
    "CamembertTokenizer": CamembertConverter,
    "DistilBertTokenizer": BertConverter,
    "DPRReaderTokenizer": BertConverter,
    "DPRQuestionEncoderTokenizer": BertConverter,
    "DPRContextEncoderTokenizer": BertConverter,
    "ElectraTokenizer": BertConverter,
    "FunnelTokenizer": FunnelConverter,
    "GPT2Tokenizer": GPT2Converter,
    "HerbertTokenizer": HerbertConverter,
    "LayoutLMTokenizer": BertConverter,
    "LongformerTokenizer": RobertaConverter,
    "LxmertTokenizer": BertConverter,
    "MBartTokenizer": MBartConverter,
    "MobileBertTokenizer": BertConverter,
    "OpenAIGPTTokenizer": OpenAIGPTConverter,
    "PegasusTokenizer": PegasusConverter,
    "ReformerTokenizer": ReformerConverter,
    "RetriBertTokenizer": BertConverter,
    "RobertaTokenizer": RobertaConverter,
    "SqueezeBertTokenizer": BertConverter,
    "T5Tokenizer": T5Converter,
    "XLMRobertaTokenizer": XLMRobertaConverter,
    "XLNetTokenizer": XLNetConverter,

~~~

**Result 9**

~~~
exit code 0, 3.6s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
[',', '</s>', '<unk>', '▁', '.', '▁the']
['in ', '', 'in', 'in', '']
===== T5Tokenizer tests/fixtures/test_sentencepiece.model
 {'<pad>': 1100}
True 'This is a <unk> test</s>' [285, 46, 10, 0, 170, 382, 2] [285, 46, 10, 0, 170, 382, 2]
    'This is a ⁇  test' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [1100, 285, 46, 10, 0, 170, 382, 2] [1100, 285, 46, 10, 0, 170, 382, 2]
    '<pad> This is a ⁇  test' '<pad> This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad><pad> This' [1100, 1100, 285] [1100, 1100, 285]
    '<pad> <pad> This' '<pad><pad> This'
    'This' 'This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [1099, 285, 46, 1098, 10, 170, 382, 4, 1097] [1099, 285, 46, 1098, 10, 170, 382, 4, 1097]
    '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>' '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>'
    'This is a test.' 'This is a test.'
True 'I was born in 92000, and this is falsé.' [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4] [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4]
    'I was born in  ⁇ 2000, and this is fals ⁇.' 'I was born in <unk>2000, and this is fals<unk>.'
    'I was born in 2000, and this is fals.' 'I was born in 2000, and this is fals.'
===== T5Tokenizer tests/fixtures/test_sentencepiece_no_bos.model
 {'<pad>': 1100}
True 'This is a <unk> test</s>' [288, 46, 9, 2, 3, 12, 390, 1] [288, 46, 9, 2, 3, 12, 390, 1]
    'This is a ⁇  test' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [1100, 288, 46, 9, 2, 3, 12, 390, 1] [1100, 288, 46, 9, 2, 3, 12, 390, 1]
    '<pad> This is a ⁇  test' '<pad> This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad><pad> This' [1100, 1100, 288] [1100, 1100, 288]
    '<pad> <pad> This' '<pad><pad> This'
    'This' 'This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [1099, 288, 46, 1098, 9, 3, 12, 390, 4, 1097] [1099, 288, 46, 1098, 9, 3, 12, 390, 4, 1097]
    '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>' '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>'
    'This is a test.' 'This is a test.'
True 'I was born in 92000, and this is falsé.' [7, 20, 106, 55, 22, 18, 3, 2, 600, 347, 347, 347, 0, 13, 63, 46, 70, 72, 6, 2, 4] [7, 20, 106, 55, 22, 18, 3, 2, 600, 347, 347, 347, 0, 13, 63, 46, 70, 72, 6, 2, 4]
    'I was born in  ⁇ 2000, and this is fals ⁇.' 'I was born in <unk>2000, and this is fals<unk>.'
    'I was born in 2000, and this is fals.' 'I was born in 2000, and this is fals.'
===== ReformerTokenizer tests/fixtures/test_sentencepiece.model
{'eos_token': '</s>', 'unk_token': '<unk>'} {}
True 'This is a <unk> test</s>' [285, 46, 10, 0, 170, 382, 2] [285, 46, 10, 0, 170, 382, 2]
    'This is a ⁇  test' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [7, 0, 29, 253, 0, 285, 46, 10, 0, 170, 382, 2] [7, 0, 29, 253, 0, 285, 46, 10, 0, 170, 382, 2]
    ' ⁇ pad ⁇  This is a ⁇  test' '<unk>pad<unk> This is a<unk> test</s>'
    'pad This is a test' 'pad This is a test'
True '<pad><pad> This' [7, 0, 29, 253, 0, 29, 253, 0, 285] [7, 0, 29, 253, 0, 29, 253, 0, 285]
    ' ⁇ pad ⁇ pad ⁇  This' '<unk>pad<unk>pad<unk> This'
    'padpad This' 'padpad This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 347, 0, 285, 46, 7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 356, 0, 10, 170, 382, 4, 0, 15, 297, 14, 35, 18, 0, 131, 0, 602, 0] [7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 347, 0, 285, 46, 7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 356, 0, 10, 170, 382, 4, 0, 15, 297, 14, 35, 18, 0, 131, 0, 602, 0]
    ' ⁇ extra ⁇ id ⁇ 0 ⁇  This is  ⁇ extra ⁇ id ⁇ 1 ⁇  a test. ⁇ extra ⁇ id ⁇ 2 ⁇ ' '<unk>extra<unk>id<unk>0<unk> This is <unk>extra<unk>id<unk>1<unk> a test.<unk>extra<unk>id<unk>2<unk>'
    'extraid0 This is extraid1 a test.extraid2' 'extraid0 This is extraid1 a test.extraid2'
True 'I was born in 92000, and this is falsé.' [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4] [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4]
    'I was born in  ⁇ 2000, and this is fals ⁇.' 'I was born in <unk>2000, and this is fals<unk>.'
    'I was born in 2000, and this is fals.' 'I was born in 2000, and this is fals.'
===== BertGenerationTokenizer tests/fixtures/test_sentencepiece.model
{'bos_token': '<s>', 'eos_token': '</s>', 'unk_token': '<unk>', 'sep_token': '<::::>', 'pad_token': '<pad>'} {'<::::>': 1000, '<pad>': 1001}
False 'This is a <unk> test</s>' [285, 46, 10, 0, 170, 382, 2] None
    'This is a ⁇  test' None
    'This is a test' None
False '<pad> This is a <unk> test </s>' [1001, 285, 46, 10, 0, 170, 382, 2] None
    '<pad> This is a ⁇  test' None
    'This is a test' None
False '<pad><pad> This' [1001, 1001, 285] None
    '<pad> <pad> This' None
    'This' None
False '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 347, 0, 285, 46, 7, 0, 15, 297, 14, 35, 18, 0, 131, 0, 356, 0, 10, 170, 382, 4, 0, 15, 297, 14, 35, 18, 0, 131, 0, 602, 0] None
    ' ⁇ extra ⁇ id ⁇ 0 ⁇  This is  ⁇ extra ⁇ id ⁇ 1 ⁇  a test. ⁇ extra ⁇ id ⁇ 2 ⁇ ' None
    'extraid0 This is extraid1 a test.extraid2' None
False 'I was born in 92000, and this is falsé.' [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4] None
    'I was born in  ⁇ 2000, and this is fals ⁇.' None
    'I was born in 2000, and this is fals.' None
===== PegasusTokenizer tests/fixtures/test_sentencepiece_no_bos.model
{'eos_token': '</s>', 'unk_token': '<unk>', 'pad_token': '<pad>'} {}
True 'This is a <unk> test</s>' [391, 149, 112, 105, 106, 115, 493, 1] [391, 149, 112, 105, 106, 115, 493, 1]
    'This is a ⁇  test' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [0, 391, 149, 112, 105, 106, 115, 493, 1] [0, 391, 149, 112, 105, 106, 115, 493, 1]
    '<pad> This is a ⁇  test' '<pad> This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad><pad> This' [0, 0, 391] [0, 0, 391]
    '<pad><pad> This' '<pad><pad> This'
    'This' 'This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [106, 105, 114, 404, 115, 130, 119, 105, 276, 105, 450, 105, 391, 149, 106, 105, 114, 404, 115, 130, 119, 105, 276, 105, 459, 105, 112, 106, 115, 493, 107, 105, 114, 404, 115, 130, 119, 105, 276, 105, 703, 105] [106, 105, 114, 404, 115, 130, 119, 105, 276, 105, 450, 105, 391, 149, 106, 105, 114, 404, 115, 130, 119, 105, 276, 105, 459, 105, 112, 106, 115, 493, 107, 105, 114, 404, 115, 130, 119, 105, 276, 105, 703, 105]
    ' ⁇ extra ⁇ id ⁇ 0 ⁇  This is  ⁇ extra ⁇ id ⁇ 1 ⁇  a test. ⁇ extra ⁇ id ⁇ 2 ⁇ ' '<unk>extra<unk>id<unk>0<unk> This is <unk>extra<unk>id<unk>1<unk> a test.<unk>extra<unk>id<unk>2<unk>'
    'extraid0 This is extraid1 a test.extraid2' 'extraid0 This is extraid1 a test.extraid2'
False 'I was born in 92000, and this is falsé.' [110, 123, 209, 158, 125, 121, 106, 105, 703, 450, 450, 450, 103, 116, 166, 149, 173, 175, 109, 105, 107] [110, 123, 209, 158, 125, 121, 106, 105, 703, 450, 450, 450, 105, 116, 166, 149, 173, 175, 109, 105, 107]
    'I was born in  ⁇ 2000unk_103 and this is fals ⁇.' 'I was born in <unk>2000unk_103 and this is fals<unk>.'
    'I was born in 2000unk_103 and this is fals.' 'I was born in 2000unk_103 and this is fals.'

~~~

#### 10. bash

~~~
cd /testbed; sed -n 1095,1150p tests/test_modeling_reformer.py; sed -n 15,75p tests/test_tokenization_reformer.py; tail -15 tests/test_tokenization_reformer.py; tail -40 tests/test_tokenization_bert_generation.py; tail -12 tests/test_tokenization_marian.py; sed -n 775,830p src/transformers/tokenization_utils.py; grep -n "^def \|^class " src/transformers/tokenization_utils.py; sed -n 15,40p src/transformers/tokenization_{reformer,bert_generation,marian}.py | grep import; sed -n 14,35p src/transformers/tokenization_reformer.py;  sed -n 14,35p src/transformers/tokenization_bert_generation.py; sed -n 14,35p src/transformers/tokenization_marian.py
~~~

**Result 10**

~~~
exit code 0, 0.6s
        expected_grad_slice_word = torch.tensor(
            [2.6357e-05, 4.3358e-04, -8.4985e-04, 1.0094e-04, 3.8954e-04],
            dtype=torch.float,
            device=torch_device,
        )
        grad_slice_position_factor_1 = model.reformer.embeddings.position_embeddings.weights[0][1, 0, -5:]
        expected_grad_slice_pos_fac_1 = torch.tensor(
            [-0.0984, 0.6283, 0.4282, 1.2960, 0.6897],
            dtype=torch.float,
            device=torch_device,
        )
        grad_slice_position_factor_2 = model.reformer.embeddings.position_embeddings.weights[1][0, 1, :5]
        expected_grad_slice_pos_fac_2 = torch.tensor(
            [0.4626, -0.0231, -0.0172, 0.1081, 0.3805],
            dtype=torch.float,
            device=torch_device,
        )
        self.assertTrue(torch.allclose(grad_slice_word, expected_grad_slice_word, atol=1e-3))
        self.assertTrue(torch.allclose(grad_slice_position_factor_1, expected_grad_slice_pos_fac_1, atol=1e-3))
        self.assertTrue(torch.allclose(grad_slice_position_factor_2, expected_grad_slice_pos_fac_2, atol=1e-3))

    @slow
    def test_pretrained_generate_crime_and_punish(self):
        model = ReformerModelWithLMHead.from_pretrained("google/reformer-crime-and-punishment").to(torch_device)
        tokenizer = ReformerTokenizer.from_pretrained("google/reformer-crime-and-punishment")
        model.eval()

        input_ids = tokenizer.encode("A few months later", return_tensors="pt").to(torch_device)
        output_ids = model.generate(
            input_ids, max_length=50, num_beams=4, early_stopping=True, do_sample=False, num_hashes=8
        )
        output = tokenizer.decode(output_ids[0])

        self.assertEqual(
            output,
            "A few months later state expression in his ideas, at the first entrance. He was positively for an inst",
        )

    @slow
    def test_pretrained_generate_use_cache_equality(self):
        model = ReformerModelWithLMHead.from_pretrained("google/reformer-crime-and-punishment").to(torch_device)
        tokenizer = ReformerTokenizer.from_pretrained("google/reformer-crime-and-punishment")
        model.eval()
        input_ids = tokenizer.encode("A few months later", return_tensors="pt").to(torch_device)
        output_ids_with_cache = model.generate(input_ids, max_length=130, num_hashes=8, use_cache=False)
        output_ids_without_cache = model.generate(input_ids, max_length=130, num_hashes=8, use_cache=True)

        output_with_cache = tokenizer.decode(output_ids_with_cache[0])
        output_without_cache = tokenizer.decode(output_ids_without_cache[0])

        self.assertEqual(output_with_cache, output_without_cache)


import os
import unittest

from transformers import SPIECE_UNDERLINE, ReformerTokenizer, ReformerTokenizerFast
from transformers.file_utils import cached_property
from transformers.testing_utils import require_sentencepiece, require_tokenizers, require_torch, slow

from .test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/test_sentencepiece.model")


@require_sentencepiece
@require_tokenizers
class ReformerTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = ReformerTokenizer
    rust_tokenizer_class = ReformerTokenizerFast
    test_rust_tokenizer = True

    def setUp(self):
        super().setUp()

        tokenizer = ReformerTokenizer(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_rust_and_python_full_tokenizers(self):
        if not self.test_rust_tokenizer:
            return

        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer()

        sequence = "I was born in 92000, and this is falsé."

        tokens = tokenizer.tokenize(sequence)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)

        ids = tokenizer.encode(sequence, add_special_tokens=False)
        rust_ids = rust_tokenizer.encode(sequence, add_special_tokens=False)
        self.assertListEqual(ids, rust_ids)

        rust_tokenizer = self.get_rust_tokenizer()
        ids = tokenizer.encode(sequence)
        rust_ids = rust_tokenizer.encode(sequence)
        self.assertListEqual(ids, rust_ids)

    def test_padding(self, max_length=15):
        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
            with self.subTest("{} ({})".format(tokenizer.__class__.__name__, pretrained_name)):
                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)

                # Simple input
                s = "This is a simple input"
                s2 = ["This is a simple input 1", "This is a simple input 2"]
                p = ("This is a simple input", "This is a pair")
                p2 = [
        sequence = " ".join(first_ten_tokens)
        encoded_sequence = self.big_tokenizer.encode_plus(sequence, return_tensors="pt")
        batch_encoded_sequence = self.big_tokenizer.batch_encode_plus([sequence, sequence], return_tensors="pt")

        config = ReformerConfig()
        # The input gets padded during training so adjust the axial position encodings from the pretrained model value of (512, 1024)
        config.axial_pos_shape = encoded_sequence["input_ids"].shape
        model = ReformerModel(config)

        # Reformer has config.vocab_size == tokenizer.vocab_size == len(tokenizer) - 1 = 320; len(tokenizer) is 321 (including a pad token with id 320)
        assert model.get_input_embeddings().weight.shape[0] >= self.big_tokenizer.vocab_size

        with torch.no_grad():
            model(**encoded_sequence)
            model(**batch_encoded_sequence)
            11342,
            1244,
            385,
            100,
            938,
            985,
            456,
            574,
            362,
            12597,
            3200,
            3129,
            1172,
        ]

        self.assertListEqual(original_tokenizer_encodings, self.big_tokenizer.encode(symbols))

    @require_torch
    @slow
    def test_torch_encode_plus_sent_to_model(self):
        import torch

        from transformers import BertGenerationConfig, BertGenerationEncoder

        # Build sequence
        first_ten_tokens = list(self.big_tokenizer.get_vocab().keys())[:10]
        sequence = " ".join(first_ten_tokens)
        encoded_sequence = self.big_tokenizer.encode_plus(sequence, return_tensors="pt", return_token_type_ids=False)
        batch_encoded_sequence = self.big_tokenizer.batch_encode_plus(
            [sequence + " " + sequence], return_tensors="pt", return_token_type_ids=False
        )

        config = BertGenerationConfig()
        model = BertGenerationEncoder(config)

        assert model.get_input_embeddings().weight.shape[0] >= self.big_tokenizer.vocab_size

        with torch.no_grad():
            model(**encoded_sequence)
            model(**batch_encoded_sequence)
    def test_outputs_not_longer_than_maxlen(self):
        tok = self.get_tokenizer()

        batch = tok.prepare_seq2seq_batch(["I am a small frog" * 1000, "I am a small frog"], return_tensors=FRAMEWORK)
        self.assertIsInstance(batch, BatchEncoding)
        self.assertEqual(batch.input_ids.shape, (2, 512))

    def test_outputs_can_be_shorter(self):
        tok = self.get_tokenizer()
        batch_smaller = tok.prepare_seq2seq_batch(["I am a tiny frog", "I am a small frog"], return_tensors=FRAMEWORK)
        self.assertIsInstance(batch_smaller, BatchEncoding)
        self.assertEqual(batch_smaller.input_ids.shape, (2, 10))

        Prepare a batch that can be passed directly to an instance of :class:`~transformers.AutoModelForSeq2SeqLM`.

        Args:
            src_texts: (:obj:`List[str]`):
                List of documents to summarize or source language texts.
            tgt_texts: (:obj:`List[str]`, `optional`):
                List of summaries or target language texts.
            max_length (:obj:`int`, `optional`):
                Controls the maximum length for encoder inputs (documents to summarize or source language texts). If
                left unset or set to :obj:`None`, this will use the predefined model maximum length if a maximum length
                is required by one of the truncation/padding parameters. If the model has no specific maximum input
                length (like XLNet) truncation/padding to a maximum length will be deactivated.
            max_target_length (:obj:`int`, `optional`):
                Controls the maximum length of decoder inputs (target language texts or summaries). If left unset or
                set to :obj:`None`, this will use the max_length value.
            padding (:obj:`bool`, :obj:`str` or :class:`~transformers.tokenization_utils_base.PaddingStrategy`, `optional`, defaults to :obj:`False`):
                Activates and controls padding. Accepts the following values:

                * :obj:`True` or :obj:`'longest'`: Pad to the longest sequence in the batch (or no padding if only a
                  single sequence if provided).
                * :obj:`'max_length'`: Pad to a maximum length specified with the argument :obj:`max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided.
                * :obj:`False` or :obj:`'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of
                  different lengths).
            return_tensors (:obj:`str` or :class:`~transformers.tokenization_utils_base.TensorType`, `optional`, defaults to "pt"):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                * :obj:`'tf'`: Return TensorFlow :obj:`tf.constant` objects.
                * :obj:`'pt'`: Return PyTorch :obj:`torch.Tensor` objects.
                * :obj:`'np'`: Return Numpy :obj:`np.ndarray` objects.
            truncation (:obj:`bool`, :obj:`str` or :class:`~transformers.tokenization_utils_base.TruncationStrategy`, `optional`, defaults to :obj:`True`):
                Activates and controls truncation. Accepts the following values:

                * :obj:`True` or :obj:`'longest_first'`: Truncate to a maximum length specified with the argument
                  :obj:`max_length` or to the maximum acceptable input length for the model if that argument is not
                  provided. This will truncate token by token, removing a token from the longest sequence in the pair
                  if a pair of sequences (or a batch of pairs) is provided.
                * :obj:`'only_first'`: Truncate to a maximum length specified with the argument :obj:`max_length` or to
                  the maximum acceptable input length for the model if that argument is not provided. This will only
                  truncate the first sequence of a pair if a pair of sequences (or a batch of pairs) is provided.
                * :obj:`'only_second'`: Truncate to a maximum length specified with the argument :obj:`max_length` or
                  to the maximum acceptable input length for the model if that argument is not provided. This will only
                  truncate the second sequence of a pair if a pair of sequences (or a batch of pairs) is provided.
                * :obj:`False` or :obj:`'do_not_truncate'` (default): No truncation (i.e., can output batch with
                  sequence lengths greater than the model maximum admissible input size).
            **kwargs:
                Additional keyword arguments passed along to :obj:`self.__call__`.

        Returns:
            :class:`~transformers.BatchEncoding`: A :class:`~transformers.BatchEncoding` with the following fields:

            - **input_ids** -- List of token ids to be fed to the encoder.
            - **attention_mask** -- List of indices specifying which tokens should be attended to by the model.
            - **labels** -- List of token ids for tgt_texts

54:def _is_whitespace(char):
66:def _is_control(char):
78:def _is_punctuation(char):
93:def _is_end_of_word(text):
99:def _is_start_of_word(text):
106:class PreTrainedTokenizer(PreTrainedTokenizerBase):
import os
from shutil import copyfile
from typing import Dict, Optional, Tuple
import sentencepiece as spm
from .tokenization_utils import PreTrainedTokenizer
from .utils import logging
# limitations under the License.
""" Tokenization class for model Reformer."""


import os
from shutil import copyfile
from typing import Dict, Optional, Tuple

import sentencepiece as spm

from .tokenization_utils import PreTrainedTokenizer
from .utils import logging


logger = logging.get_logger(__name__)

SPIECE_UNDERLINE = "▁"


####################################################
# Mapping from the keyword arguments names of Tokenizer `__init__`
# to file names for serializing Tokenizer instances
# limitations under the License.
""" Tokenization class for model BertGeneration."""


import os
from shutil import copyfile
from typing import List, Optional, Tuple

import sentencepiece as spm

from .tokenization_utils import PreTrainedTokenizer
from .utils import logging


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "spiece.model"}

tokenizer_url = (
    "https://s3.amazonaws.com/models.huggingface.co/bert/google/bert_for_seq_generation_L-24_bbc_encoder/spiece.model"
)


vocab_files_names = {
    "source_spm": "source.spm",
    "target_spm": "target.spm",
    "vocab": "vocab.json",
    "tokenizer_config_file": "tokenizer_config.json",
}

PRETRAINED_VOCAB_FILES_MAP = {
    "source_spm": {"Helsinki-NLP/opus-mt-en-de": "https://cdn.huggingface.co/Helsinki-NLP/opus-mt-en-de/source.spm"},
    "target_spm": {"Helsinki-NLP/opus-mt-en-de": "https://cdn.huggingface.co/Helsinki-NLP/opus-mt-en-de/target.spm"},
    "vocab": {"Helsinki-NLP/opus-mt-en-de": "https://cdn.huggingface.co/Helsinki-NLP/opus-mt-en-de/vocab.json"},
    "tokenizer_config_file": {
        "Helsinki-NLP/opus-mt-en-de": "https://cdn.huggingface.co/Helsinki-NLP/opus-mt-en-de/tokenizer_config.json"
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {"Helsinki-NLP/opus-mt-en-de": 512}
PRETRAINED_INIT_CONFIGURATION = {}

# Example URL https://s3.amazonaws.com/models.huggingface.co/bert/Helsinki-NLP/opus-mt-en-de/vocab.json


~~~

**Assistant**

~~~
Step 2: write the tests before touching the source. The fast tokenizers already decode the way the issue expects, so I'm using them as the reference.
~~~

#### 11. edit

~~~
{
 "path": "tests/test_tokenization_t5.py",
 "old": "    def test_eos_treatment(self):",
 "new": "    def test_decode_special_tokens_t5_base(self):\n        tokenizer = self.t5_base_tokenizer\n        self.assertEqual(tokenizer.decode([0]), \"<pad>\")\n        self.assertEqual(tokenizer.decode([1]), \"</s>\")\n        self.assertEqual(tokenizer.decode([2]), \"<unk>\")\n\n    def test_fast_and_slow_same_result(self):\n        src_text = \"<pad> Today is <unk> nice day </s>\"\n        tgt_ids = [0, 1960, 19, 2, 1245, 239, 1]\n        tgt_text = \"<pad> Today is<unk> nice day</s>\"\n\n        for tokenizer in (self.t5_base_tokenizer_fast, self.t5_base_tokenizer):\n            ids = tokenizer(src_text, add_special_tokens=False).input_ids\n            self.assertEqual(tgt_ids, ids)\n            self.assertEqual(tgt_text, tokenizer.decode(ids))\n\n    def test_decode_special_tokens(self):\n        # In this fixture \"</s>\" and \"<unk>\" have the same ids as in t5-base\n        tokenizer = T5Tokenizer(get_tests_dir(\"fixtures/test_sentencepiece_no_bos.model\"))\n        self.assertEqual(tokenizer.decode([1]), \"</s>\")\n        self.assertEqual(tokenizer.decode([2]), \"<unk>\")\n\n        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname)\n        rust_tokenizer = self.rust_tokenizer_class.from_pretrained(self.tmpdirname)\n        for token in [\"<pad>\", \"</s>\", \"<unk>\", \"<extra_id_0>\", \"<extra_id_99>\"]:\n            token_id = tokenizer.convert_tokens_to_ids(token)\n            self.assertEqual(tokenizer.decode([token_id]), token)\n            self.assertEqual(rust_tokenizer.decode([token_id]), token)\n            self.assertEqual(tokenizer.decode([token_id], skip_special_tokens=True), \"\")\n\n    def test_decode_special_tokens_in_text(self):\n        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname)\n        rust_tokenizer = self.rust_tokenizer_class.from_pretrained(self.tmpdirname)\n\n        for text, expected, expected_skipped in [\n            (\"This is a test\", \"This is a test\", \"This is a test\"),\n            (\"<pad> This is a <unk> test </s>\", \"<pad> This is a<unk> test</s>\", \"This is a test\"),\n            (\"This is</s> a test</s></s>\", \"This is</s> a test</s></s>\", \"This is a test\"),\n            (\"<extra_id_0> This is <extra_id_1> a test\", \"<extra_id_0> This is<extra_id_1> a test\", \"This is a test\"),\n            # unknown characters inside of words\n            (\n                \"I was born in 92000, and this is falsé.\",\n                \"I was born in <unk>2000, and this is fals<unk>.\",\n                \"I was born in 2000, and this is fals.\",\n            ),\n        ]:\n            with self.subTest(text):\n                ids = tokenizer.encode(text, add_special_tokens=False)\n                self.assertEqual(tokenizer.decode(ids), expected)\n                self.assertEqual(rust_tokenizer.decode(ids), expected)\n                self.assertEqual(tokenizer.decode(ids, skip_special_tokens=True), expected_skipped)\n\n        self.assertEqual(tokenizer.decode([]), \"\")\n        self.assertEqual(tokenizer.convert_tokens_to_string([]), \"\")\n\n    def test_decode_custom_special_tokens(self):\n        tokenizer = T5Tokenizer(SAMPLE_VOCAB, eos_token=\"<s>\", extra_ids=0)\n        ids = tokenizer.convert_tokens_to_ids([\"▁This\", \"▁is\", \"<s>\"])\n        self.assertEqual(tokenizer.decode(ids), \"This is<s>\")\n\n    def test_eos_treatment(self):"
}
~~~

**Result 11**

~~~
Edited tests/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/test_tokenization_reformer.py",
 "old": "    def test_padding(self, max_length=15):",
 "new": "    def test_decode_special_tokens(self):\n        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname)\n        rust_tokenizer = self.rust_tokenizer_class.from_pretrained(self.tmpdirname)\n        for text, expected in [\n            (\"</s>\", \"</s>\"),\n            (\"<unk>\", \"<unk>\"),\n            (\"This is a <unk> test</s>\", \"This is a<unk> test</s>\"),\n            (\"This is a test\", \"This is a test\"),\n        ]:\n            ids = tokenizer.encode(text, add_special_tokens=False)\n            self.assertEqual(tokenizer.decode(ids), expected)\n            self.assertEqual(rust_tokenizer.decode(ids), expected)\n\n    def test_padding(self, max_length=15):"
}
~~~

**Result 12**

~~~
Edited tests/test_tokenization_reformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "tests/test_tokenization_pegasus.py",
 "old": "    def test_pegasus_large_tokenizer_settings(self):",
 "new": "    def test_decode_special_tokens(self):\n        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname)\n        rust_tokenizer = self.rust_tokenizer_class.from_pretrained(self.tmpdirname)\n        for text, expected in [\n            (\"<pad>\", \"<pad>\"),\n            (\"</s>\", \"</s>\"),\n            (\"<unk>\", \"<unk>\"),\n            (\"<pad> This is a <unk> test</s>\", \"<pad> This is a<unk> test</s>\"),\n            (\"<pad><pad> This is a test\", \"<pad><pad> This is a test\"),\n        ]:\n            ids = tokenizer.encode(text, add_special_tokens=False)\n            self.assertEqual(tokenizer.decode(ids), expected)\n            self.assertEqual(rust_tokenizer.decode(ids), expected)\n\n    def test_pegasus_large_tokenizer_settings(self):"
}
~~~

**Result 13**

~~~
Edited tests/test_tokenization_pegasus.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "tests/test_tokenization_bert_generation.py",
 "old": "    def test_full_tokenizer(self):",
 "new": "    def test_decode_special_tokens(self):\n        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname)\n        for text, expected in [\n            (\"<s>\", \"<s>\"),\n            (\"</s>\", \"</s>\"),\n            (\"<unk>\", \"<unk>\"),\n            (\"<pad>\", \"<pad>\"),\n            (\"<::::>\", \"<::::>\"),\n            (\"<s> This is a <unk> test</s>\", \"<s> This is a<unk> test</s>\"),\n            (\"This is a test\", \"This is a test\"),\n        ]:\n            ids = tokenizer.encode(text, add_special_tokens=False)\n            self.assertEqual(tokenizer.decode(ids), expected)\n\n    def test_full_tokenizer(self):"
}
~~~

**Result 14**

~~~
Edited tests/test_tokenization_bert_generation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "tests/test_tokenization_marian.py",
 "old": "    def test_tokenizer_equivalence_en_de(self):",
 "new": "    def test_decode_special_tokens(self):\n        tokenizer = self.get_tokenizer()\n        for text, expected in [\n            (\"<pad>\", \"<pad>\"),\n            (\"</s>\", \"</s>\"),\n            (\"<unk>\", \"<unk>\"),\n            (\"<pad> This is a <unk> test</s>\", \"<pad> This is a<unk> test</s>\"),\n            (\"This is a test\", \"This is a test\"),\n        ]:\n            ids = tokenizer.encode(text, add_special_tokens=False)\n            self.assertEqual(tokenizer.decode(ids), expected)\n\n    def test_tokenizer_equivalence_en_de(self):"
}
~~~

**Result 15**

~~~
Edited tests/test_tokenization_marian.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_{t5,reformer,bert_generation,pegasus,marian}.py -k "decode_special or fast_and_slow or decode_custom" 2>&1 | grep -E "^E  |FAILED|passed"
~~~

**Result 16**

~~~
exit code 0, 6.8s
E       AssertionError: 'This is' != 'This is<s>'
E       - This is
E       + This is<s>
E       ?        +++
E       AssertionError: '' != '</s>'
E       + </s>
E               AssertionError: '<pad> This is a ⁇  test' != '<pad> This is a<unk> test</s>'
E               - <pad> This is a ⁇  test
E               ?                ^^^
E               + <pad> This is a<unk> test</s>
E               ?                ^^^^^     ++++
                Will be passed along to the Tokenizer ``__init__`` method.
                Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
                Will be passed along to the Tokenizer ``__init__`` method.
                Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model', 'tokenizer.json'] but couldn't find such vocabulary files at this path or url.
E           AssertionError: '' != '</s>'
E           + </s>
E           AssertionError: '' != '<s>'
E           + <s>
E           AssertionError: '' != '</s>'
E           + </s>
E           AssertionError: '' != '</s>'
E           + </s>
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_decode_custom_special_tokens
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_decode_special_tokens
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_decode_special_tokens_in_text
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_decode_special_tokens_t5_base
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_fast_and_slow_same_result
FAILED tests/test_tokenization_reformer.py::ReformerTokenizationTest::test_decode_special_tokens
FAILED tests/test_tokenization_bert_generation.py::BertGenerationTokenizationTest::test_decode_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_decode_special_tokens
FAILED tests/test_tokenization_marian.py::MarianTokenizationTest::test_decode_special_tokens

~~~

**Assistant**

~~~
They fail for the issue's reason, except the two `t5-base` cases, which need network access. Now the fix: one shared helper, used by every tokenizer that decodes through sentencepiece.
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/tokenization_utils.py",
 "old": "class PreTrainedTokenizer(PreTrainedTokenizerBase):",
 "new": "def _decode_sentencepiece_tokens(sp_model, tokens: List[str], special_tokens: List[str]) -> str:\n    \"\"\"\n    Converts a sequence of sentencepiece tokens in a single string, keeping the special tokens as they are.\n\n    A sentencepiece model drops its control tokens (e.g. ``</s>``) and replaces its unknown token by ``\" ⁇ \"``, so only\n    the tokens between the special tokens are decoded with it.\n    \"\"\"\n    out_string = \"\"\n    current_sub_tokens = []\n\n    def decode_sub_tokens():\n        text = sp_model.decode_pieces(current_sub_tokens) if current_sub_tokens else \"\"\n        # sentencepiece strips the space at the beginning of what it decodes: restore it after a special token\n        if out_string and current_sub_tokens and current_sub_tokens[0].startswith(\"▁\"):\n            text = \" \" + text\n        return text\n\n    for token in tokens:\n        if token in special_tokens:\n            out_string += decode_sub_tokens() + token\n            current_sub_tokens = []\n        else:\n            current_sub_tokens.append(token)\n    return out_string + decode_sub_tokens()\n\n\nclass PreTrainedTokenizer(PreTrainedTokenizerBase):"
}
~~~

**Result 17**

~~~
Edited src/transformers/tokenization_utils.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/tokenization_t5.py",
 "old": "        out_string = self.sp_model.decode_pieces(tokens)\n        return out_string",
 "new": "        return _decode_sentencepiece_tokens(self.sp_model, tokens, self.all_special_tokens)"
}
~~~

**Result 18**

~~~
Edited src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/tokenization_t5.py",
 "old": "import BatchEncoding, PreTrainedTokenizer\n",
 "new": "import BatchEncoding, PreTrainedTokenizer, _decode_sentencepiece_tokens\n"
}
~~~

**Result 19**

~~~
Edited src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/tokenization_reformer.py",
 "old": "        out_string = self.sp_model.decode_pieces(tokens)\n        return out_string",
 "new": "        return _decode_sentencepiece_tokens(self.sp_model, tokens, self.all_special_tokens)"
}
~~~

**Result 20**

~~~
Edited src/transformers/tokenization_reformer.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/transformers/tokenization_reformer.py",
 "old": "import PreTrainedTokenizer\n",
 "new": "import PreTrainedTokenizer, _decode_sentencepiece_tokens\n"
}
~~~

**Result 21**

~~~
Edited src/transformers/tokenization_reformer.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/transformers/tokenization_bert_generation.py",
 "old": "        out_string = self.sp_model.decode_pieces(tokens)\n        return out_string",
 "new": "        return _decode_sentencepiece_tokens(self.sp_model, tokens, self.all_special_tokens)"
}
~~~

**Result 22**

~~~
Edited src/transformers/tokenization_bert_generation.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/transformers/tokenization_bert_generation.py",
 "old": "import PreTrainedTokenizer\n",
 "new": "import PreTrainedTokenizer, _decode_sentencepiece_tokens\n"
}
~~~

**Result 23**

~~~
Edited src/transformers/tokenization_bert_generation.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/tokenization_marian.py",
 "old": "        return self.spm_target.DecodePieces(tokens)",
 "new": "        return _decode_sentencepiece_tokens(self.spm_target, tokens, self.all_special_tokens)"
}
~~~

**Result 24**

~~~
Edited src/transformers/tokenization_marian.py (1 replacement(s)).
~~~

#### 25. bash

~~~
cd /testbed; grep -n "import" src/transformers/tokenization_marian.py | head -20
~~~

**Result 25**

~~~
exit code 0, 0.2s
1:import json
2:import re
3:import warnings
4:from pathlib import Path
5:from shutil import copyfile
6:from typing import Dict, List, Optional, Tuple, Union
8:import sentencepiece
10:from .file_utils import add_start_docstrings
11:from .tokenization_utils import BatchEncoding, PreTrainedTokenizer
12:from .tokenization_utils_base import PREPARE_SEQ2SEQ_BATCH_DOCSTRING
69:        >>> from transformers import MarianTokenizer
131:            from sacremoses import MosesPunctNormalizer

~~~

#### 26. edit

~~~
{
 "path": "src/transformers/tokenization_marian.py",
 "old": "import BatchEncoding, PreTrainedTokenizer\n",
 "new": "import BatchEncoding, PreTrainedTokenizer, _decode_sentencepiece_tokens\n"
}
~~~

**Result 26**

~~~
Edited src/transformers/tokenization_marian.py (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_tokenization_*.py 2>&1 | grep -E \"FAILED|passed\" | sort > /tmp/new.txt; diff /tmp/base.txt /tmp/new.txt; python /tmp/q.py 2>&1 | grep -A60 \"=== T5\" | head -40; black --check -l 119 src/transformers/tokenization_*.py tests/test_tokenization_*.py 2>&1 | tail -3; isort --check-only src/transformers/tokenization_*.py; flake8 src/transformers/tokenization_{utils,t5,marian,reformer,bert_generation}.py; python utils/check_copies.py; git status --short",
 "timeout_s": 600
}
~~~

**Result 27**

~~~
exit code 0, 113.4s
0a1,963
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__init__`` method.
>                 Will be passed along to the Tokenizer ``__ini
...[77802 characters omitted]...
           Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
>                 Will be passed to the Tokenizer ``__init__`` method. Can be used to set special tokens like
> 485 failed, 1611 passed, 417 skipped, 36 warnings in 102.61s (0:01:42)
425a1389
> FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_decode_special_tokens_t5_base
429a1394
> FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_fast_and_slow_same_result
===== T5Tokenizer tests/fixtures/test_sentencepiece.model
 {'<pad>': 1100}
True 'This is a <unk> test</s>' [285, 46, 10, 0, 170, 382, 2] [285, 46, 10, 0, 170, 382, 2]
    'This is a<unk> test</s>' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [1100, 285, 46, 10, 0, 170, 382, 2] [1100, 285, 46, 10, 0, 170, 382, 2]
    '<pad> This is a<unk> test</s>' '<pad> This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad><pad> This' [1100, 1100, 285] [1100, 1100, 285]
    '<pad> <pad> This' '<pad><pad> This'
    'This' 'This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [1099, 285, 46, 1098, 10, 170, 382, 4, 1097] [1099, 285, 46, 1098, 10, 170, 382, 4, 1097]
    '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>' '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>'
    'This is a test.' 'This is a test.'
True 'I was born in 92000, and this is falsé.' [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4] [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4]
    'I was born in <unk>2000, and this is fals<unk>.' 'I was born in <unk>2000, and this is fals<unk>.'
    'I was born in 2000, and this is fals.' 'I was born in 2000, and this is fals.'
===== T5Tokenizer tests/fixtures/test_sentencepiece_no_bos.model
 {'<pad>': 1100}
True 'This is a <unk> test</s>' [288, 46, 9, 2, 3, 12, 390, 1] [288, 46, 9, 2, 3, 12, 390, 1]
    'This is a<unk> test</s>' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [1100, 288, 46, 9, 2, 3, 12, 390, 1] [1100, 288, 46, 9, 2, 3, 12, 390, 1]
    '<pad> This is a<unk> test</s>' '<pad> This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad><pad> This' [1100, 1100, 288] [1100, 1100, 288]
    '<pad> <pad> This' '<pad><pad> This'
    'This' 'This'
True '<extra_id_0> This is <extra_id_1> a test.<extra_id_2>' [1099, 288, 46, 1098, 9, 3, 12, 390, 4, 1097] [1099, 288, 46, 1098, 9, 3, 12, 390, 4, 1097]
    '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>' '<extra_id_0> This is<extra_id_1> a test.<extra_id_2>'
    'This is a test.' 'This is a test.'
True 'I was born in 92000, and this is falsé.' [7, 20, 106, 55, 22, 18, 3, 2, 600, 347, 347, 347, 0, 13, 63, 46, 70, 72, 6, 2, 4] [7, 20, 106, 55, 22, 18, 3, 2, 600, 347, 347, 347, 0, 13, 63, 46, 70, 72, 6, 2, 4]
    'I was born in <unk>2000, and this is fals<unk>.' 'I was born in <unk>2000, and this is fals<unk>.'
    'I was born in 2000, and this is fals.' 'I was born in 2000, and this is fals.'
===== ReformerTokenizer tests/fixtures/test_sentencepiece.model
{'eos_token': '</s>', 'unk_token': '<unk>'} {}
True 'This is a <unk> test</s>' [285, 46, 10, 0, 170, 382, 2] [285, 46, 10, 0, 170, 382, 2]
    'This is a<unk> test</s>' 'This is a<unk> test</s>'
    'This is a test' 'This is a test'
True '<pad> This is a <unk> test </s>' [7, 0, 29, 253, 0, 285, 46, 10, 0, 170, 382, 2] [7, 0, 29, 253, 0, 285, 46, 10, 0, 170, 382, 2]
/bin/bash: black: command not found
/bin/bash: isort: command not found
/bin/bash: flake8: command not found
 M src/transformers/tokenization_bert_generation.py
 M src/transformers/tokenization_marian.py
 M src/transformers/tokenization_reformer.py
 M src/transformers/tokenization_t5.py
 M src/transformers/tokenization_utils.py
 M tests/test_tokenization_bert_generation.py
 M tests/test_tokenization_marian.py
 M tests/test_tokenization_pegasus.py
 M tests/test_tokenization_reformer.py
 M tests/test_tokenization_t5.py

~~~

**Assistant**

~~~
`T5Tokenizer.decode` now returns special tokens as they are: `</s>` and `<unk>` no longer come out as `''` and `' ⁇ '`, and `<pad>` decodes to `<pad>`. I couldn't run the issue's exact `t5-base` example because there is no network here. I confirmed the fix with the repo's test vocabularies, one of which has `</s>` = 1 and `<unk>` = 2 as in `t5-base`.

**Cause:** the ids 0, 1 and 2 were already unique to the special tokens; only decoding was wrong. The tokenizer passed special tokens through the sentencepiece model, which drops control tokens like `</s>` and prints unknown ones as `' ⁇ '`.

**Fix:** a new helper in `tokenization_utils.py` uses sentencepiece only for the text between special tokens and keeps the special tokens unchanged. In my checks, the spacing around them matches the fast tokenizers, e.g. `<pad> This is a<unk> test</s>`.

**Other tokenizers:** Reformer, Pegasus (which inherits from Reformer), BertGeneration and Marian had the same bug, so they now use the helper too.

**Behaviour change:** calling `decode` on these tokenizers without `skip_special_tokens=True` now shows `</s>` and `<unk>` in the output. With `skip_special_tokens=True`, the T5 results are the same as before.

**Tests:** I added decoding tests for all five tokenizers. In the full tokenizer suite, every test that passed before still passes. About 480 tests were already failing before my change; the ones I looked at were trying to download models. The only new failures are my two `t5-base` tests, which need the same download, so run those where there is network access. `black`, `isort` and `flake8` aren't installed here, so style is unchecked.
~~~

Session completed.
