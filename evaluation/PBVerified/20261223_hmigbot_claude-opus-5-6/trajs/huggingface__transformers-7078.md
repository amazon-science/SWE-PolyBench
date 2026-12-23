# huggingface__transformers-7078

Local evaluation result: resolved.

Submitted patch SHA-256: `5961f8189945a56958185e280dff1bfbd7fd39e5fddf4ae92251ce4bee877166`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/tokenization_t5.py | sed -n 90,420p; grep -rn "prefix_tokens" src examples tests templates| grep -v "^src/transformers/tokenization_t5.py"
~~~

**Result 1**

~~~
exit code 0, 0.3s
4cbd50e6 Compute loss method (#7074)
ae736163 Add tests and fix various bugs in ModelOutput (#7073)
e841b75d Automate the lists in auto-xxx docs (#7061)
        additional_special_tokens (:obj:`List[str]`, `optional`):
            Additional special tokens used by the tokenizer.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["attention_mask"]

    prefix_tokens: List[int] = []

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
        if extra_ids > 0:
            if additional_special_tokens is None:
                additional_special_tokens = []
            additional_special_tokens.extend(["<extra_id_{}>".format(i) for i in range(extra_ids)])

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        try:
            import sentencepiece as spm
        except ImportError:
            logger.warning(
                "You need to install SentencePiece to use T5Tokenizer:"
                "https://github.com/google/sentencepiece"
                "pip install sentencepiece"
            )
            raise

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
        Retrieves sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer ``prepare_for_model`` method.

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of ids.
            token_ids_1 (:obj:`List[int]`, `optional`):
                Optional second list of IDs for sequence pairs.
            already_has_special_tokens (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Set to True if the token list is already formatted with special tokens for the model

        Returns:
            :obj:`List[int]`: A list of integers in the range [0, 1], 1 for a special token, 0 for a sequence token.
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
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks
        by concatenating and adding special tokens.
        For some t5 tasks, model.config.prefix is specified. This must be used before tokenization.
        A sequence has the following format:

        - single sequence: ``X </s>``
        - pair of sequences: ``A </s> B </s>``

        Args:
            token_ids_0 (:obj:`List[int]`):
                List of IDs to which the special tokens will be added
            token_ids_1 (:obj:`List[int]`, `optional`):
                Optional second list of IDs for sequence pairs.

        Returns:
            :obj:`List[int]`: list of `input IDs <../glossary.html#input-ids>`__ with the appropriate special tokens.
        """
        token_ids_0 = self._add_eos_if_not_present(token_ids_0)
        if token_ids_1 is None:
            return self.prefix_tokens + token_ids_0
        else:
            token_ids_1 = self._add_eos_if_not_present(token_ids_1)
            return self.prefix_tokens + token_ids_0 + token_ids_1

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
                "You need to install SentencePiece to use T5Tokenizer: https://github.com/google/sentencepiece"
                "pip install sentencepiece"
            )
            raise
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

    def save_vocabulary(self, save_directory):
        """Save the sentencepiece vocabulary (copy original file) and special tokens file
        to a directory.
        """
        if not os.path.isdir(save_directory):
            logger.error("Vocabulary path ({}) should be a directory".format(save_directory))
            return
        out_vocab_file = os.path.join(save_directory, VOCAB_FILES_NAMES["vocab_file"])

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
            copyfile(self.vocab_file, out_vocab_file)

        return (out_vocab_file,)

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
        r"""
        Prepare a batch that can be passed directly to an instance of :class:`~transformers.T5Model`.
        Args:
            src_texts: (:obj:`List[str]`):
                List of documents to summarize or source language texts.
            tgt_texts: (:obj:`List[str]`, `optional`):
                List of summaries or target language texts.
            max_length (:obj:`int`, `optional`):
                Controls the maximum length for encoder inputs (documents to summarize or source language texts).
                If left unset or set to :obj:`None`, this will use the predefined model maximum length if a maximum
                length is required by one of the truncation/padding parameters. If the model has no specific maximum
                input length (like XLNet) truncation/padding to a maximum length will be deactivated.
            max_target_length (:obj:`int`, `optional`):
                Controls the maximum length of decoder inputs (target language texts or summaries).
                If left unset or set to :obj:`None`, this will use the max_length value.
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
            - **decoder_input_ids** -- List of token ids to be fed to the decoder.
            - **decoder_attention_mask** -- List of indices specifying which tokens should be attended to by the decoder.
                This does not include causal mask, which is built by the model.
            The full set of keys ``[input_ids, attention_mask, decoder_input_ids,  decoder_attention_mask]``,
            will only be returned if tgt_texts is passed. Otherwise, input_ids, attention_mask will be the only keys.
        """
        if max_length is None:
            max_length = self.max_len
        self.prefix_tokens = []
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
        # set prefix_tokens for target text
        self.prefix_tokens = [self.pad_token_id]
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
        self.prefix_tokens = []
        return model_inputs
src/transformers/tokenization_bert_generation.py:58:    prefix_tokens: List[int] = []
src/transformers/tokenization_mbart.py:82:    prefix_tokens: List[int] = []
src/transformers/tokenization_mbart.py:127:        prefix_ones = [1] * len(self.prefix_tokens)
src/transformers/tokenization_mbart.py:155:            return self.prefix_tokens + token_ids_0 + self.suffix_tokens
src/transformers/tokenization_mbart.py:157:        return self.prefix_tokens + token_ids_0 + token_ids_1 + self.suffix_tokens
src/transformers/tokenization_mbart.py:271:        self.prefix_tokens = []
src/transformers/tokenization_mbart.py:277:        self.prefix_tokens = []
tests/test_tokenization_mbart.py:198:        self.assertEqual(self.tokenizer.prefix_tokens, [])
tests/test_tokenization_t5.py:143:        self.assertEqual(tokenizer.prefix_tokens, [])

~~~

#### 2. bash

~~~
cd /testbed; cat tests/test_tokenization_t5.py; grep -rn "prepare_seq2seq_batch" --include=* -r src examples tests docs templates | head -80; git log --oneline -8 -- src/transformers/tokenization_t5.py tests/test_tokenization_t5.py
~~~

**Result 2**

~~~
exit code 0, 0.2s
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


import os
import unittest

from transformers import BatchEncoding
from transformers.file_utils import cached_property
from transformers.testing_utils import _torch_available
from transformers.tokenization_t5 import T5Tokenizer

from .test_tokenization_common import TokenizerTesterMixin


SPIECE_UNDERLINE = "▁"

SAMPLE_VOCAB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/test_sentencepiece.model")

FRAMEWORK = "pt" if _torch_available else "tf"


class T5TokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = T5Tokenizer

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

        # Test that special tokens are reset
        self.assertEqual(tokenizer.prefix_tokens, [])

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
        expected_tgt_tokens = [0, 20698, 13, 8, 1499, 5, 1]

        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, return_tensors=FRAMEWORK)

        src_ids = list(batch.input_ids.numpy()[0])
        tgt_ids = list(batch.labels.numpy()[0])

        self.assertEqual(expected_src_tokens, src_ids)
        self.assertEqual(expected_tgt_tokens, tgt_ids)
src/transformers/modeling_pegasus.py:47:        >>> batch = tok.prepare_seq2seq_batch(src_texts=[PGE_ARTICLE])  # don't need tgt_text for inference
src/transformers/tokenization_t5.py:279:    def prepare_seq2seq_batch(
src/transformers/modeling_marian.py:43:        >>> batch = tok.prepare_seq2seq_batch(src_texts=[sample_text])  # don't need tgt_text for inference
src/transformers/modeling_mbart.py:42:        >>> batch = tokenizer.prepare_seq2seq_batch(src_texts=[article])
src/transformers/tokenization_mbart.py:61:    This inherits from XLMRobertaTokenizer. ``prepare_seq2seq_batch`` should be used to encode inputs.
src/transformers/tokenization_mbart.py:72:        >>> batch: dict = tokenizer.prepare_seq2seq_batch(
src/transformers/tokenization_mbart.py:160:    def prepare_seq2seq_batch(
src/transformers/tokenization_pegasus.py:108:    def prepare_seq2seq_batch(
src/transformers/tokenization_bart.py:48:    def prepare_seq2seq_batch(
src/transformers/tokenization_bart.py:160:    def prepare_seq2seq_batch(
src/transformers/tokenization_marian.py:35:        >>> batch_enc: BatchEncoding = tok.prepare_seq2seq_batch(src_texts, tgt_texts=tgt_texts)
src/transformers/tokenization_marian.py:129:    def prepare_seq2seq_batch(
examples/seq2seq/utils.py:165:    """A dataset that calls prepare_seq2seq_batch."""
examples/seq2seq/utils.py:179:        """Call prepare_seq2seq_batch."""
examples/seq2seq/utils.py:180:        batch_encoding = self.tokenizer.prepare_seq2seq_batch(
examples/seq2seq/README.md:85:Datasets: `LegacySeq2SeqDataset` will be used for all tokenizers without a `prepare_seq2seq_batch` method. Otherwise, `Seq2SeqDataset` will be used.
examples/seq2seq/finetune.py:113:            Seq2SeqDataset if hasattr(self.tokenizer, "prepare_seq2seq_batch") else LegacySeq2SeqDataset
tests/test_tokenization_mbart.py:145:        ids = self.tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_mbart.py:164:    # prepare_seq2seq_batch tests below
tests/test_tokenization_mbart.py:168:        batch: BatchEncoding = self.tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_mbart.py:183:    def test_enro_tokenizer_prepare_seq2seq_batch(self):
tests/test_tokenization_mbart.py:184:        batch = self.tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_mbart.py:202:        batch = self.tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_mbart.py:209:        batch = self.tokenizer.prepare_seq2seq_batch(self.src_text, tgt_texts=self.tgt_text, max_length=3)
tests/test_tokenization_common.py:1553:    def test_prepare_seq2seq_batch(self):
tests/test_tokenization_common.py:1556:        if not hasattr(tokenizer, "prepare_seq2seq_batch"):
tests/test_tokenization_common.py:1569:        batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_common.py:1580:        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, max_length=3)
tests/test_tokenization_common.py:1584:        batch_encoder_only = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_t5.py:122:    def test_prepare_seq2seq_batch(self):
tests/test_tokenization_t5.py:130:        batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_t5.py:148:        batch = tokenizer.prepare_seq2seq_batch(src_text, return_tensors=FRAMEWORK)
tests/test_tokenization_t5.py:162:        batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_t5.py:168:        batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_t5.py:176:        batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_t5.py:189:        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, return_tensors=FRAMEWORK)
tests/test_modeling_mbart.py:86:        batch: BatchEncoding = self.tokenizer.prepare_seq2seq_batch(self.src_text).to(torch_device)
tests/test_modeling_mbart.py:138:        inputs = self.tokenizer.prepare_seq2seq_batch([self.src_text[0]]).to(torch_device)
tests/test_modeling_mbart.py:148:        inputs = self.tokenizer.prepare_seq2seq_batch(["One of the best <mask> I ever read!"]).to(torch_device)
tests/test_tokenization_marian.py:67:        batch = en_de_tokenizer.prepare_seq2seq_batch(["I am a small frog"], return_tensors=None)
tests/test_tokenization_marian.py:81:        batch = tok.prepare_seq2seq_batch(["I am a small frog" * 1000, "I am a small frog"], return_tensors=FRAMEWORK)
tests/test_tokenization_marian.py:87:        batch_smaller = tok.prepare_seq2seq_batch(["I am a tiny frog", "I am a small frog"], return_tensors=FRAMEWORK)
tests/test_modeling_marian.py:102:        model_inputs = self.tokenizer.prepare_seq2seq_batch(src_texts=self.src_text, **tokenizer_kwargs).to(
tests/test_modeling_marian.py:119:        model_inputs: dict = self.tokenizer.prepare_seq2seq_batch(src, tgt_texts=tgt).to(torch_device)
tests/test_modeling_marian.py:139:        ids = t.prepare_seq2seq_batch(["||"]).to(torch_device).input_ids[0].tolist()
tests/test_modeling_marian.py:144:        input_ids_w_pad = self.tokenizer.prepare_seq2seq_batch(["I am a small frog <pad>"]).input_ids[0].tolist()
tests/test_modeling_marian.py:248:            self.tokenizer.prepare_seq2seq_batch([""])
tests/test_tokenization_pegasus.py:63:        batch = self.pegasus_large_tokenizer.prepare_seq2seq_batch(src_texts, tgt_texts=tgt_texts, max_target_length=5)
tests/test_tokenization_bart.py:71:    def test_prepare_seq2seq_batch(self):
tests/test_tokenization_bart.py:80:            batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_bart.py:96:            batch = tokenizer.prepare_seq2seq_batch(src_text, return_tensors="pt")
tests/test_tokenization_bart.py:111:            batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_bart.py:117:            batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_bart.py:125:            batch = tokenizer.prepare_seq2seq_batch(
tests/test_tokenization_bart.py:139:            batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, return_tensors="pt")
docs/source/model_doc/mbart.rst:23:The ```MBartTokenizer.prepare_seq2seq_batch``` handles this automatically and should be used to encode
docs/source/model_doc/mbart.rst:32:    batch = tokenizer.prepare_seq2seq_batch(example_english_phrase, src_lang="en_XX", tgt_lang="ro_RO", tgt_texts=expected_translation_romanian)
docs/source/model_doc/mbart.rst:50:    batch = tokenizer.prepare_seq2seq_batch(src_texts=[article], src_lang="en_XX")
docs/source/model_doc/mbart.rst:67:    :members: build_inputs_with_special_tokens, prepare_seq2seq_batch
docs/source/model_doc/pegasus.rst:60:    batch = tokenizer.prepare_seq2seq_batch(src_text, truncation=True, padding='longest').to(torch_device)
docs/source/model_doc/pegasus.rst:114:    :members: __call__, prepare_seq2seq_batch
docs/source/model_doc/marian.rst:51:    translated = model.generate(**tokenizer.prepare_seq2seq_batch(src_text))
docs/source/model_doc/marian.rst:107:    :members: prepare_seq2seq_batch
7fd1febf Add "Leveraging Pretrained Checkpoints for Generation" Seq2Seq models. (#6594)
48ff6d51 [doc] remove the implied defaults to :obj:`None`, s/True/ :obj:`True/, etc. (#6956)
563485bf [tests] fix typos in inputs (#6818)
3cac867f t5 model should make decoder_attention_mask (#6800)
9336086a prepare_seq2seq_batch makes labels/ decoder_input_ids made later. (#6654)
a75c64d8 Black 20 release
77abd1e7 Centralize logging (#6434)
62449570 T5Tokenizer adds EOS token if not already added (#5866)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1545,1610p tests/test_tokenization_common.py; sed -n 85,245p examples/seq2seq/utils.py; sed -n 125,185p examples/seq2seq/finetune.py; grep -rniE "t5|shift_right" examples/seq2seq/*.py | head -40; grep -n "_shift_right" -A28 src/transformers/modeling_t5.py | head -60; git show 9336086a --stat; ls ~/.cache/torch/transformers ~/.cache/huggingface 2>/dev/null | head
~~~

**Result 3**

~~~
exit code 0, 0.2s
            # This is currently here to make flake8 happy !
            if encoded_sequence_fast is None:
                raise ValueError("Cannot convert list to numpy tensor on  encode_plus() (fast)")

            if batch_encoded_sequence_fast is None:
                raise ValueError("Cannot convert list to numpy tensor on  batch_encode_plus() (fast)")

    @require_torch
    def test_prepare_seq2seq_batch(self):
        tokenizer = self.get_tokenizer()

        if not hasattr(tokenizer, "prepare_seq2seq_batch"):
            return
        # Longer text that will definitely require truncation.
        src_text = [
            " UN Chief Says There Is No Military Solution in Syria",
            " Secretary-General Ban Ki-moon says his response to Russia's stepped up military support for Syria is that 'there is no military solution' to the nearly five-year conflict and more weapons will only worsen the violence and misery for millions of people.",
        ]
        tgt_text = [
            "Şeful ONU declară că nu există o soluţie militară în Siria",
            "Secretarul General Ban Ki-moon declară că răspunsul său la intensificarea sprijinului militar al Rusiei "
            'pentru Siria este că "nu există o soluţie militară" la conflictul de aproape cinci ani şi că noi arme nu '
            "vor face decât să înrăutăţească violenţele şi mizeria pentru milioane de oameni.",
        ]
        batch = tokenizer.prepare_seq2seq_batch(
            src_texts=src_text,
            tgt_texts=tgt_text,
            max_length=3,
            max_target_length=10,
            return_tensors="pt",
            src_lang="en_XX",  # this should be ignored (for all but mbart) but not cause an error
        )
        self.assertEqual(batch.input_ids.shape[1], 3)
        self.assertEqual(batch.labels.shape[1], 10)
        # max_target_length will default to max_length if not specified
        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text, max_length=3)
        self.assertEqual(batch.input_ids.shape[1], 3)
        self.assertEqual(batch.labels.shape[1], 3)

        batch_encoder_only = tokenizer.prepare_seq2seq_batch(
            src_texts=src_text, max_length=3, max_target_length=10, return_tensors="pt"
        )
        self.assertEqual(batch_encoder_only.input_ids.shape[1], 3)
        self.assertEqual(batch_encoder_only.attention_mask.shape[1], 3)
        self.assertNotIn("decoder_input_ids", batch_encoder_only)
        max_source_length,
        max_target_length,
        type_path="train",
        n_obs=None,
        src_lang=None,
        tgt_lang=None,
        prefix="",
    ):
        super().__init__()
        self.src_file = Path(data_dir).joinpath(type_path + ".source")
        self.tgt_file = Path(data_dir).joinpath(type_path + ".target")
        self.src_lens = self.get_char_lens(self.src_file)
        self.max_source_length = max_source_length
        self.max_target_length = max_target_length
        assert min(self.src_lens) > 0, f"found empty line in {self.src_file}"
        self.tokenizer = tokenizer
        self.prefix = prefix
        if n_obs is not None:
            self.src_lens = self.src_lens[:n_obs]
        self.pad_token_id = self.tokenizer.pad_token_id
        self.src_lang = src_lang
        self.tgt_lang = tgt_lang
        self.add_prefix_space = isinstance(self.tokenizer, BartTokenizer)

    def __len__(self):
        return len(self.src_lens)

    @staticmethod
    def get_char_lens(data_file):
        return [len(x) for x in Path(data_file).open().readlines()]

    def make_sortish_sampler(self, batch_size, distributed=False):
        if distributed:
            return DistributedSortishSampler(self, batch_size)
        else:
            return SortishSampler(self.src_lens, batch_size)

    def __getitem__(self, item):
        raise NotImplementedError("You must implement this")

    def collate_fn(self, batch):
        raise NotImplementedError("You must implement this")


class LegacySeq2SeqDataset(AbstractSeq2SeqDataset):
    def __getitem__(self, index) -> Dict[str, torch.Tensor]:
        """Call tokenizer on src and tgt_lines"""
        index = index + 1  # linecache starts at 1
        source_line = self.prefix + linecache.getline(str(self.src_file), index).rstrip("\n")
        tgt_line = linecache.getline(str(self.tgt_file), index).rstrip("\n")
        assert source_line, f"empty source line for index {index}"
        assert tgt_line, f"empty tgt line for index {index}"
        source_inputs = encode_line(self.tokenizer, source_line, self.max_source_length)
        target_inputs = encode_line(self.tokenizer, tgt_line, self.max_target_length)

        source_ids = source_inputs["input_ids"].squeeze()
        target_ids = target_inputs["input_ids"].squeeze()
        src_mask = source_inputs["attention_mask"].squeeze()
        return {
            "input_ids": source_ids,
            "attention_mask": src_mask,
            "labels": target_ids,
        }

    def collate_fn(self, batch) -> Dict[str, torch.Tensor]:
        input_ids = torch.stack([x["input_ids"] for x in batch])
        masks = torch.stack([x["attention_mask"] for x in batch])
        target_ids = torch.stack([x["labels"] for x in batch])
        pad_token_id = self.pad_token_id
        y = trim_batch(target_ids, pad_token_id)
        source_ids, source_mask = trim_batch(input_ids, pad_token_id, attention_mask=masks)
        batch = {
            "input_ids": source_ids,
            "attention_mask": source_mask,
            "labels": y,
        }
        return batch


class Seq2SeqDataset(AbstractSeq2SeqDataset):
    """A dataset that calls prepare_seq2seq_batch."""

    def __getitem__(self, index) -> Dict[str, str]:
        index = index + 1  # linecache starts at 1
        source_line = self.prefix + linecache.getline(str(self.src_file), index).rstrip("\n")
        tgt_line = linecache.getline(str(self.tgt_file), index).rstrip("\n")
        assert source_line, f"empty s
...[4062 characters omitted]...
t_ids, pad_token_id)

        outputs = self(src_ids, attention_mask=src_mask, decoder_input_ids=decoder_input_ids, use_cache=False)
        lm_logits = outputs[0]
        if self.hparams.label_smoothing == 0:
            # Same behavior as modeling_bart.py, besides ignoring pad_token_id
            ce_loss_fct = torch.nn.CrossEntropyLoss(ignore_index=pad_token_id)

            assert lm_logits.shape[-1] == self.model.config.vocab_size
            loss = ce_loss_fct(lm_logits.view(-1, lm_logits.shape[-1]), tgt_ids.view(-1))
        else:
            lprobs = torch.nn.functional.log_softmax(lm_logits, dim=-1)
            loss, nll_loss = label_smoothed_nll_loss(
                lprobs, tgt_ids, self.hparams.label_smoothing, ignore_index=pad_token_id
            )
        return (loss,)

    @property
    def pad(self) -> int:
        return self.tokenizer.pad_token_id

    def training_step(self, batch, batch_idx) -> Dict:
        loss_tensors = self._step(batch)

        logs = {name: loss for name, loss in zip(self.loss_names, loss_tensors)}
        # tokens per batch
        logs["tpb"] = batch["input_ids"].ne(self.pad).sum() + batch["labels"].ne(self.pad).sum()
        return {"loss": loss_tensors[0], "log": logs}

    def validation_step(self, batch, batch_idx) -> Dict:
        return self._generative_step(batch)

    def validation_epoch_end(self, outputs, prefix="val") -> Dict:
        self.step_count += 1
        losses = {k: torch.stack([x[k] for x in outputs]).mean() for k in self.loss_names}
examples/seq2seq/distillation.py:14:from transformers import AutoModelForSeq2SeqLM, MBartTokenizer, T5Config, T5ForConditionalGeneration
examples/seq2seq/distillation.py:116:        if teacher.config.model_type == "t5":
examples/seq2seq/distillation.py:117:            return self.copy_t5_to_student(d_layers_to_copy, e_layers_to_copy, hparams, student, teacher)
examples/seq2seq/distillation.py:125:    def copy_t5_to_student(self, d_layers_to_copy, e_layers_to_copy, hparams, student, teacher):
examples/seq2seq/distillation.py:299:class T5SummarizationDistiller(BartSummarizationDistiller):
examples/seq2seq/distillation.py:301:        raise NotImplementedError("T5 Distillation does not work yet")
examples/seq2seq/distillation.py:304:        teacher = T5ForConditionalGeneration.from_pretrained(hparams.teacher)
examples/seq2seq/distillation.py:316:        student_cfg = T5Config(**kw)
examples/seq2seq/distillation.py:317:        student = T5ForConditionalGeneration(student_cfg)
examples/seq2seq/distillation.py:337:        """T5"""
examples/seq2seq/distillation.py:417:    t5 = "t5" in args.model_name_or_path
examples/seq2seq/distillation.py:420:    elif t5:  # DISTILL T5 WITH TEACHER FOR SUMMARIZATION
examples/seq2seq/distillation.py:421:        assert "translation" not in args.task, "t5 translation distillation not supported"
examples/seq2seq/distillation.py:422:        module_cls = T5SummarizationDistiller
examples/seq2seq/finetune.py:16:from transformers import MBartTokenizer, T5ForConditionalGeneration
examples/seq2seq/finetune.py:124:        """Freeze token embeddings and positional embeddings for bart, just token embeddings for t5."""
examples/seq2seq/finetune.py:148:        if isinstance(self.model, T5ForConditionalGeneration):
examples/seq2seq/finetune.py:149:            decoder_input_ids = self.model._shift_right(tgt_ids)
examples/seq2seq/pack_dataset.py:64:    parser.add_argument("--tok_name", type=str, help="like facebook/bart-large-cnn,t5-base, etc.")
examples/seq2seq/run_eval.py:55:        if "t5" in model_name:
examples/seq2seq/run_eval.py:75:    parser.add_argument("model_name", type=str, help="like facebook/bart-large-cnn,t5-base, etc.")
examples/seq2seq/run_eval.py:92:    examples = [" " + x.rstrip() if "t5" in args.model_name else x.rstrip() for x in open(args.input_path).readlines()]
examples/seq2seq/test_seq2seq_examples.py:104:T5_TINY = "patrickvonplaten/t5-tiny-random"
examples/seq2seq/test_seq2seq_examples.py:231:    @unittest.skip("T5 distillation is broken at the moment")
examples/seq2seq/test_seq2seq_examples.py:232:    def test_distill_t5(self):
examples/seq2seq/test_seq2seq_examples.py:237:            teacher=T5_TINY,
examples/seq2seq/test_seq2seq_examples.py:238:            model_name_or_path=T5_TINY,
examples/seq2seq/test_seq2seq_examples.py:239:            tokenizer_name=T5_TINY,
examples/seq2seq/test_seq2seq_examples.py:286:@pytest.mark.parametrize(["model"], [pytest.param(T5_TINY), pytest.param(BART_TINY), pytest.param(MBART_TINY)])
examples/seq2seq/test_seq2seq_examples.py:294:    task = "translation_en_to_de" if model == T5_TINY else "summarization"
examples/seq2seq/test_seq2seq_examples.py:317:    [pytest.param(T5_TINY), pytest.param(BART_TINY), pytest.param(MBART_TINY), pytest.param(MARIAN_TINY)],
examples/seq2seq/test_seq2seq_examples.py:346:    if model == T5_TINY:
examples/seq2seq/test_seq2seq_examples.py:397:    model = T5_TINY
examples/seq2seq/test_seq2seq_examples.py:494:        pytest.param(T5_TINY),
622:    def _shift_right(self, input_ids):
623-        decoder_start_token_id = self.config.decoder_start_token_id
624-        pad_token_id = self.config.pad_token_id
625-
626-        assert (
627-            decoder_start_token_id is not None
628-        ), "self.model.config.decoder_start_token_id has to be defined. In T5 it is usually set to the pad_token_id. See T5 docs for more information"
629-
630-        # shift inputs to the right
631-        shifted_input_ids = input_ids.new_zeros(input_ids.shape)
632-        shifted_input_ids[..., 1:] = input_ids[..., :-1].clone()
633-        shifted_input_ids[..., 0] = decoder_start_token_id
634-
635-        assert pad_token_id is not None, "self.model.config.pad_token_id has to be defined."
636-        # replace possible -100 values in labels by `pad_token_id`
637-        shifted_input_ids.masked_fill_(shifted_input_ids == -100, pad_token_id)
638-
639-        assert torch.all(shifted_input_ids >= 0).item(), "Verify that `shifted_input_ids` has only positive values"
640-
641-        return shifted_input_ids
642-
643-
644-class T5Stack(T5PreTrainedModel):
645-    def __init__(self, config, embed_tokens=None):
646-        super().__init__(config)
647-
648-        self.embed_tokens = embed_tokens
649-        self.is_decoder = config.is_decoder
650-
--
1171:            decoder_input_ids = self._shift_right(labels)
1172-
1173-        # If decoding with past key value states, only the last tokens
1174-        # should be given as an input
1175-        if past_key_values is not None:
1176-            assert labels is None, "Decoder should not use cached key value states when training."
1177-            if decoder_input_ids is not None:
1178-                decoder_input_ids = decoder_input_ids[:, -1:]
1179-            if decoder_inputs_embeds is not None:
1180-                decoder_inputs_embeds = decoder_inputs_embeds[:, -1:]
1181-
1182-        # Decode
1183-        decoder_outputs = self.decoder(
1184-            input_ids=decoder_input_ids,
1185-            attention_mask=decoder_attention_mask,
1186-            inputs_embeds=decoder_inputs_embeds,
1187-            past_key_value_states=past_key_values,
1188-            encoder_hidden_states=hidden_states,
1189-            encoder_attention_mask=attention_mask,
1190-            head_mask=head_mask,
1191-            use_cache=use_cache,
1192-            output_attentions=output_attentions,
1193-            output_hidden_states=output_hidden_states,
1194-            return_dict=return_dict,
1195-        )
1196-
1197-        sequence_output = decoder_outputs[0]
1198-        # Rescale output before projecting on vocab
1199-        # See https://github.com/tensorflow/mesh/blob/fa19d69eafc9a482aff0b59ddd96b025c0cb207d/mesh_tensorflow/transformer/transformer.py#L586
commit 9336086ab5d232cccd9512333518cf4299528882
Author: [author removed]
Date:   Fri Aug 28 11:15:17 2020 -0400

    prepare_seq2seq_batch makes labels/ decoder_input_ids made later. (#6654)

    * broken test

    * batch parity

    * tests pass

    * boom boom

    * boom boom

    * split out bart tokenizer tests

    * fix tests

    * boom boom

    * Fixed dataset bug

    * Fix marian

    * Undo extra

    * Get marian working

    * Fix t5 tok tests

    * Test passing

    * Cleanup

    * better assert msg

    * require torch

    * Fix mbart tests

    * undo extra decoder_attn_mask change

    * Fix import

    * pegasus tokenizer can ignore src_lang kwargs

    * unused kwarg test cov

    * boom boom

    * add todo for pegasus issue

    * cover one word translation edge case

    * Cleanup

    * doc

 examples/seq2seq/README.md                |   6 +-
 examples/seq2seq/distillation.py          | 118 ++++++++++++++----------
 examples/seq2seq/finetune.py              |  44 +++++----
 examples/seq2seq/run_eval.py              |   2 +
 examples/seq2seq/test_seq2seq_examples.py |  38 +++++---
 examples/seq2seq/utils.py                 |  51 ++++++-----
 src/transformers/modeling_bart.py         |   3 +
 src/transformers/modeling_t5.py           |   2 +-
 src/transformers/tokenization_bart.py     |  19 ++--
 src/transformers/tokenization_marian.py   |   4 +-
 src/transformers/tokenization_mbart.py    |  65 +++++++-------
 src/transformers/tokenization_pegasus.py  |   9 +-
 src/transformers/tokenization_t5.py       |   9 +-
 tests/test_modeling_bart.py               |  82 +----------------
 tests/test_tokenization_bart.py           | 145 ++++++++++++++++++++++++++++++
 tests/test_tokenization_common.py         |  11 ++-
 tests/test_tokenization_mbart.py          |  88 +++++++++++-------
 tests/test_tokenization_pegasus.py        |   7 +-
 tests/test_tokenization_roberta.py        |   8 +-
 tests/test_tokenization_t5.py             |   8 +-
 20 files changed, 429 insertions(+), 290 deletions(-)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 255,300p src/transformers/tokenization_mbart.py; sed -n 105,150p src/transformers/tokenization_pegasus.py; sed -n 125,175p src/transformers/tokenization_marian.py; grep -n "labels" src/transformers/tokenization_bart.py; python -c 'import transformers; print(transformers.__file__)'; python -m pytest -q tests/test_tokenization_t5.py 2>&1 | tail -20; grep -rn "pad\b.*prefix\|prefix.*pad\b" docs/source/model_doc/t5.rst
~~~

**Result 4**

~~~
exit code 1, 11.1s
        labels = self(
            tgt_texts,
            add_special_tokens=True,
            return_tensors=return_tensors,
            padding=padding,
            max_length=max_target_length,
            truncation=True,
            **kwargs,
        )["input_ids"]
        model_inputs["labels"] = labels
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
        self.prefix_tokens = []
        self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]
        return token_ids_0 + token_ids_1 + [self.eos_token_id]

    @add_start_docstrings_to_callable(PREPARE_SEQ2SEQ_BATCH_DOCSTRING)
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
        """
        Prepare model inputs for summarization or translation.

        """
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
        # TODO(@sshleifer): maybe tgt_texts = [self.pad_token + t for t in tgt_texts]  # add decoder_start_token_id
        labels: BatchEncoding = self(tgt_texts, **tokenizer_kwargs)["input_ids"]
        model_inputs["labels"] = labels
        # for k, v in decoder_inputs.items():
        #    model_inputs[f"decoder_{k}"] = v
        return model_inputs
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return token_ids_0 + token_ids_1 + [self.eos_token_id]

    @add_start_docstrings_to_callable(PREPARE_SEQ2SEQ_BATCH_DOCSTRING)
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
        """Prepare model inputs for translation. For best performance, translate one sentence at a time."""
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

        if max_target_length is not None:
            tokenizer_kwargs["max_length"] = max_target_length

        self.current_spm = self.spm_target
        model_inputs["labels"] = self(tgt_texts, **tokenizer_kwargs)["input_ids"]
        self.current_spm = self.spm_source
        return model_inputs

    @property
    def vocab_size(self) -> int:
        return len(self.encoder)

    def save_vocabulary(self, save_directory: str) -> Tuple[str]:
        """save vocab file to json and copy spm files from their original path."""
        save_dir = Path(save_directory)
        assert save_dir.is_dir(), f"{save_directory} should be a directory"
        save_json(self.encoder, save_dir / self.vocab_files_names["vocab"])
139:        labels = self(
148:        model_inputs["labels"] = labels
249:        labels = self(
258:        model_inputs["labels"] = labels
/testbed/src/transformers/__init__.py

src/transformers/tokenization_utils_base.py:1524: OSError
=============================== warnings summary ===============================
tests/test_tokenization_t5.py::T5TokenizationTest::test_padding_to_max_length
  /testbed/src/transformers/tokenization_utils_base.py:1764: FutureWarning: The `pad_to_max_length` argument is deprecated and will be removed in a future version, use `padding=True` or `padding='longest'` to pad to the longest sequence in the batch, or use `padding='max_length'` to pad to a max length. In this case, you can give a specific length with `max_length` (e.g. `max_length=45`) or leave max_length to None to pad to the maximal input size of the model (e.g. 512 for Bert).
    warnings.warn(

tests/test_tokenization_t5.py::T5TokenizationTest::test_save_and_load_tokenizer
  /testbed/src/transformers/tokenization_utils_base.py:1319: FutureWarning: The `max_len` attribute has been deprecated and will be removed in a future version, use `model_max_length` instead.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_empty_target_text
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_in_input
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_treatment
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_max_target_length
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_outputs_not_longer_than_maxlen
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch
6 failed, 32 passed, 4 skipped, 2 warnings in 4.68s

~~~

#### 5. bash

~~~
cd /testbed; sed -n 312,375p examples/seq2seq/test_seq2seq_examples.py; sed -n 175,200p examples/seq2seq/utils.py; sed -n 138,152p examples/seq2seq/finetune.py; grep -n "def _prepare_decoder\|shift_right\|decoder_start\|pad_token_id" examples/seq2seq/distillation.py; sed -n 1,75p docs/source/model_doc/t5.rst
~~~

**Result 5**

~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.2s
        os.remove(Path(output_file_name))


@pytest.mark.parametrize(
    ["model"],
    [pytest.param(T5_TINY), pytest.param(BART_TINY), pytest.param(MBART_TINY), pytest.param(MARIAN_TINY)],
)
def test_finetune(model):
    args_d: dict = CHEAP_ARGS.copy()
    task = "translation" if model in [MBART_TINY, MARIAN_TINY] else "summarization"
    args_d["label_smoothing"] = 0.1 if task == "translation" else 0

    tmp_dir = make_test_data_dir()
    output_dir = tempfile.mkdtemp(prefix="output_")
    args_d.update(
        data_dir=tmp_dir,
        model_name_or_path=model,
        tokenizer_name=None,
        train_batch_size=2,
        eval_batch_size=2,
        output_dir=output_dir,
        do_predict=True,
        task=task,
        src_lang="en_XX",
        tgt_lang="ro_RO",
        freeze_encoder=True,
        freeze_embeds=True,
    )
    assert "n_train" in args_d
    args = argparse.Namespace(**args_d)
    module = main(args)

    input_embeds = module.model.get_input_embeddings()
    assert not input_embeds.weight.requires_grad
    if model == T5_TINY:
        lm_head = module.model.lm_head
        assert not lm_head.weight.requires_grad
        assert (lm_head.weight == input_embeds.weight).all().item()

    else:
        bart = module.model.model
        embed_pos = bart.decoder.embed_positions
        assert not embed_pos.weight.requires_grad
        assert not bart.shared.weight.requires_grad
        # check that embeds are the same
        assert bart.decoder.embed_tokens == bart.encoder.embed_tokens
        assert bart.decoder.embed_tokens == bart.shared


def test_finetune_extra_model_args():
    args_d: dict = CHEAP_ARGS.copy()

    task = "summarization"
    tmp_dir = make_test_data_dir()

    args_d.update(
        data_dir=tmp_dir,
        tokenizer_name=None,
        train_batch_size=2,
        eval_batch_size=2,
        do_predict=False,
        task=task,
        src_lang="en_XX",
        tgt_lang="ro_RO",
            "src_texts": source_line,
        }

    def collate_fn(self, batch) -> Dict[str, torch.Tensor]:
        """Call prepare_seq2seq_batch."""
        batch_encoding = self.tokenizer.prepare_seq2seq_batch(
            [x["src_texts"] for x in batch],
            src_lang=self.src_lang,
            tgt_texts=[x["tgt_texts"] for x in batch],
            tgt_lang=self.tgt_lang,
            max_length=self.max_source_length,
            max_target_length=self.max_target_length,
            return_tensors="pt",
            add_prefix_space=self.add_prefix_space,
        )
        return batch_encoding.data


class SortishSampler(Sampler):
    "Go through the text data by order of src length with a bit of randomness. From fastai repo."

    def __init__(self, data, batch_size):
        self.data, self.bs = data, batch_size

    def __len__(self) -> int:
        return len(self.data)
    def ids_to_clean_text(self, generated_ids: List[int]):
        gen_text = self.tokenizer.batch_decode(
            generated_ids, skip_special_tokens=True, clean_up_tokenization_spaces=True
        )
        return lmap(str.strip, gen_text)

    def _step(self, batch: dict) -> Tuple:
        pad_token_id = self.tokenizer.pad_token_id
        src_ids, src_mask = batch["input_ids"], batch["attention_mask"]
        tgt_ids = batch["labels"]
        if isinstance(self.model, T5ForConditionalGeneration):
            decoder_input_ids = self.model._shift_right(tgt_ids)
        else:
            decoder_input_ids = shift_tokens_right(tgt_ids, pad_token_id)

177:        pad_token_id = self.tokenizer.pad_token_id
179:        decoder_input_ids = shift_tokens_right(tgt_ids, pad_token_id)
193:            # Same behavior as modeling_bart.py, besides ignoring pad_token_id
194:            loss_fct = torch.nn.CrossEntropyLoss(ignore_index=pad_token_id)
199:                lprobs, tgt_ids, self.hparams.label_smoothing, ignore_index=pad_token_id
230:        dec_mask = decoder_input_ids.ne(pad_token_id)
286:        if self.model.config.decoder_start_token_id is None and isinstance(self.tokenizer, MBartTokenizer):
287:            self.decoder_start_token_id = self.tokenizer.lang_code_to_id[hparams.tgt_lang]
352:        pad_token_id = self.tokenizer.pad_token_id
356:        labels[y[:, 1:] == pad_token_id] = -100
358:        dec_mask = decoder_input_ids.ne(pad_token_id)
T5
----------------------------------------------------
**DISCLAIMER:** This model is still a work in progress, if you see something strange,
file a `Github Issue <https://github.com/huggingface/transformers/issues/new?assignees=&labels=&template=bug-report.md&title>`_

Overview
~~~~~~~~~~~~~~~~~~~~~

The T5 model was presented in `Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer <https://arxiv.org/pdf/1910.10683.pdf>`_ by Colin Raffel, Noam Shazeer, Adam Roberts, Katherine Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li, Peter J. Liu in
Here the abstract:

*Transfer learning, where a model is first pre-trained on a data-rich task before being fine-tuned on a downstream task, has emerged as a powerful technique in natural language processing (NLP). The effectiveness of transfer learning has given rise to a diversity of approaches, methodology, and practice.
In this paper, we explore the landscape of transfer learning techniques for NLP by introducing a unified framework that converts every language problem into a text-to-text format.
Our systematic study compares pre-training objectives, architectures, unlabeled datasets, transfer approaches, and other factors on dozens of language understanding tasks.
By combining the insights from our exploration with scale and our new "Colossal Clean Crawled Corpus", we achieve state-of-the-art results on many benchmarks covering summarization, question answering, text classification, and more.
To facilitate future work on transfer learning for NLP, we release our dataset, pre-trained models, and code.*

Tips:

- T5 is an encoder-decoder model pre-trained on a multi-task mixture of unsupervised
  and supervised tasks and for which each task is converted into a text-to-text format.
  T5 works well on a variety of tasks out-of-the-box by prepending a different prefix to the input corresponding to each task, e.g.: for translation: *translate English to German: ..., summarize: ...*.
  For more information about which prefix to use, it is easiest to look into Appendix D of the `paper <https://arxiv.org/pdf/1910.10683.pdf>`_ .
- For sequence to sequence generation, it is recommended to use ``T5ForConditionalGeneration.generate()``. The method takes care of feeding the encoded input via cross-attention layers to the decoder and auto-regressively generates the decoder output.
- T5 uses relative scalar embeddings. Encoder input padding can be done on the left and on the right.

The original code can be found `here <https://github.com/google-research/text-to-text-transfer-transformer>`_.

Training
~~~~~~~~~~~~~~~~~~~~~

T5 is an encoder-decoder model and converts all NLP problems into a text-to-text format. It is trained using teacher forcing.
This means that for training we always need an input sequence and a target sequence.
The input sequence is fed to the model using ``input_ids``. The target sequence is shifted to the right, *i.e.* prepended by a start-sequence token and fed to the decoder using the `decoder_input_ids`. In teacher-forcing style, the target sequence is then appended by the EOS token and corresponds to the ``labels``. The PAD token is hereby used as the start-sequence token.
T5 can be trained / fine-tuned both in a supervised and unsupervised fashion.

- Unsupervised denoising training

  In this setup spans of the input sequence are masked by so-called sentinel tokens (*a.k.a* unique mask tokens)
  and the output sequence is formed as a concatenation of the same sentinel tokens and the *real* masked tokens.
  Each sentinel token represents a unique mask token for this sentence and should start with ``<extra_id_0>``, ``<extra_id_1>``, ... up to ``<extra_id_99>``. As a default 100 sentinel tokens are available in ``T5Tokenizer``.
  *E.g.* the sentence "The cute dog walks in the park" with the masks put on "cute dog" and "the" should be processed as follows:

::

  input_ids = tokenizer.encode('The <extra_id_0> walks in <extra_id_1> park', return_tensors='pt')
  labels = tokenizer.encode('<extra_id_0> cute dog <extra_id_1> the <extra_id_2> </s>', return_tensors='pt')
  # the forward function automatically creates the correct decoder_input_ids
  model(input_ids=input_ids, labels=labels)

- Supervised training

  In this setup the input sequence and output sequence are standard sequence to sequence input output mapping.
  In translation, *e.g.* the input sequence "The house is wonderful." and output sequence "Das Haus ist wunderbar." should
  be processed as follows:

::

  input_ids = tokenizer.encode('translate English to German: The house is wonderful. </s>', return_tensors='pt')
  labels = tokenizer.encode('Das Haus ist wunderbar. </s>', return_tensors='pt')
  # the forward function automatically creates the correct decoder_input_ids
  model(input_ids=input_ids, labels=labels)


T5Config
~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.T5Config
    :members:


T5Tokenizer
~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.T5Tokenizer

~~~~~~~~~~~~~~~~~~~~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_t5.py",
 "old": "        expected_tgt_tokens = [0, 20698, 13, 8, 1499, 5, 1]\n",
 "new": "        expected_tgt_tokens = [20698, 13, 8, 1499, 5, 1]\n"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_t5.py",
 "old": "    def test_empty_target_text(self):",
 "new": "    def test_prepare_seq2seq_batch_labels_have_no_prefix(self):\n        # runs on the local fixture vocab, so that no download is needed\n        tokenizer = T5Tokenizer(SAMPLE_VOCAB, pad_token=\"<s>\")\n        eos, pad = tokenizer.eos_token_id, tokenizer.pad_token_id\n        self.assertNotEqual(eos, pad)\n\n        def ids(text):\n            return tokenizer.convert_tokens_to_ids(tokenizer.tokenize(text))\n\n        # single strings\n        batch = tokenizer.prepare_seq2seq_batch(\"src text\", \"target text\")\n        self.assertListEqual(batch[\"input_ids\"], ids(\"src text\") + [eos])\n        self.assertListEqual(batch[\"labels\"], ids(\"target text\") + [eos])\n\n        # lists: labels are only padded on the right\n        src_text, tgt_text = [\"This is a test\", \"a test\"], [\"This is a test\", \"a test\"]\n        batch = tokenizer.prepare_seq2seq_batch(src_text, tgt_texts=tgt_text)\n        long, short = ids(tgt_text[0]) + [eos], ids(tgt_text[1]) + [eos]\n        self.assertListEqual(batch[\"labels\"], [long, short + [pad] * (len(long) - len(short))])\n        # same text gives the same ids on both sides\n        self.assertListEqual(batch[\"labels\"], batch[\"input_ids\"])\n\n        # eos already present, empty target\n        batch = tokenizer.prepare_seq2seq_batch([\"a test\"], tgt_texts=[\"a test </s>\"])\n        self.assertListEqual(batch[\"labels\"], [short])\n        batch = tokenizer.prepare_seq2seq_batch([\"a test\"], tgt_texts=[\"\"])\n        self.assertListEqual(batch[\"labels\"], [[eos]])\n\n        # truncation leaves the whole max_target_length to the text and eos\n        batch = tokenizer.prepare_seq2seq_batch(src_text[:1], tgt_texts=tgt_text[:1], max_target_length=3)\n        self.assertListEqual(batch[\"labels\"], [long[:2] + [eos]])\n\n        # no target, no labels\n        self.assertNotIn(\"labels\", tokenizer.prepare_seq2seq_batch(src_text))\n\n    @require_torch\n    def test_shift_right_labels_have_single_start_token(self):\n        from transformers import T5Config, T5Model\n\n        tokenizer = T5Tokenizer(SAMPLE_VOCAB, pad_token=\"<s>\")\n        pad = tokenizer.pad_token_id\n        config = T5Config(\n            vocab_size=tokenizer.vocab_size,\n            d_model=8,\n            d_kv=4,\n            d_ff=8,\n            num_layers=1,\n            num_heads=2,\n            pad_token_id=pad,\n            decoder_start_token_id=pad,\n        )\n        labels = tokenizer.prepare_seq2seq_batch([\"src text\"], [\"target text\"], return_tensors=\"pt\")[\"labels\"]\n        decoder_input_ids = T5Model(config)._shift_right(labels)\n        self.assertListEqual(decoder_input_ids[0].tolist(), [pad] + labels[0, :-1].tolist())\n        self.assertEqual(decoder_input_ids.eq(pad).sum().item(), 1)\n\n    def test_empty_target_text(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_t5.py",
 "old": "from transformers.testing_utils import _torch_available\n",
 "new": "from transformers.testing_utils import _torch_available, require_torch\n"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_t5.py 2>&1 | grep -E "^E  |FAILED|passed"
~~~

**Result 9**

~~~
exit code 0, 5.6s
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assumed 't5-base' was a path, a model identifier, or url to a directory containing vocabulary files named ['spiece.model'] but couldn't find such vocabulary files at this path or url.
E       AssertionError: Lists differ: [1, 170, 49, 42, 15, 14, 7, 181, 297, 14, 2] != [170, 49, 42, 15, 14, 7, 181, 297, 14, 2]
E
E       First differing element 0:
E       1
E       170
E
E       First list contains 1 additional elements.
E       First extra element 10:
E       2
E
E       - [1, 170, 49, 42, 15, 14, 7, 181, 297, 14, 2]
E       ?  ---
E
E       + [170, 49, 42, 15, 14, 7, 181, 297, 14, 2]
E       AssertionError: 2 != 1
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_empty_target_text
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_in_input
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_treatment
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_max_target_length
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_outputs_not_longer_than_maxlen
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch_labels_have_no_prefix
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_shift_right_labels_have_single_start_token
8 failed, 32 passed, 4 skipped, 4 warnings in 5.02s

~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_t5.py",
 "old": "        # set prefix_tokens for target text\n        self.prefix_tokens = [self.pad_token_id]\n        labels_and_decoder_mask",
 "new": "        # The labels get no decoder start token: the model adds it when it shifts them to make decoder_input_ids.\n        labels_and_decoder_mask"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_t5.py",
 "old": "        model_inputs[\"labels\"] = labels_and_decoder_mask[\"input_ids\"]\n        self.prefix_tokens = []\n",
 "new": "        model_inputs[\"labels\"] = labels_and_decoder_mask[\"input_ids\"]\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_t5.py",
 "old": "            max_length = self.max_len\n        self.prefix_tokens = []\n",
 "new": "            max_length = self.max_len\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_t5.py",
 "old": "            - **decoder_input_ids** -- List of token ids to be fed to the decoder.\n            - **decoder_attention_mask** -- List of indices specifying which tokens should be attended to by the decoder.\n                This does not include causal mask, which is built by the model.\n            The full set of keys ``[input_ids, attention_mask, decoder_input_ids,  decoder_attention_mask]``,\n            will only be returned if tgt_texts is passed. Otherwise, input_ids, attention_mask will be the only keys.",
 "new": "            - **labels** -- List of token ids for tgt_texts, in the format ``X </s>``. They do not start with the pad\n              token: the model adds it when it shifts the labels to the right to make the ``decoder_input_ids``.\n            The full set of keys ``[input_ids, attention_mask, labels]``, will only be returned if tgt_texts is passed.\n            Otherwise, input_ids, attention_mask will be the only keys."
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/tokenization_t5.py (1 replacement(s)).
~~~

#### 14. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_t5.py tests/test_modeling_t5.py tests/test_tokenization_bart.py tests/test_tokenization_pegasus.py 2>&1 | grep -E "^E  |FAILED|passed" | cut -c1-140; git diff src; sed -n 345,375p examples/seq2seq/distillation.py; black --check -l 119 src/transformers/tokenization_t5.py tests/test_tokenization_t5.py; flake8 src/transformers/tokenization_t5.py tests/test_tokenization_t5.py
~~~

**Result 14**

~~~
exit code 127, 12.7s
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E       AssertionError: Lists differ: [[10, 170, 382, 7, 0, 6, 0, 2]] != [[10, 170, 382, 2]]
E
E       First differing element 0:
E       [10, 170, 382, 7, 0, 6, 0, 2]
E       [10, 170, 382, 2]
E
E       - [[10, 170, 382, 7, 0, 6, 0, 2]]
E       ?                 ------------
E
E       + [[10, 170, 382, 2]]
E           ModuleNotFoundError: No module named 'onnx'
E           torch.onnx.errors.OnnxExporterError: Module onnx is not installed!
E           OSError: Model name 'facebook/bart-large' was not found in tokenizers model name list (facebook/bart-base, facebook/bart-large,
E           OSError: Model name 'facebook/bart-large' was not found in tokenizers model name list (facebook/bart-base, facebook/bart-large,
E           OSError: Model name 'facebook/bart-large' was not found in tokenizers model name list (facebook/bart-base, facebook/bart-large,
E           OSError: Model name 'facebook/bart-large' was not found in tokenizers model name list (facebook/bart-base, facebook/bart-large,
E           OSError: Model name 'facebook/bart-large' was not found in tokenizers model name list (facebook/bart-base, facebook/bart-large,
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
E           OSError: Model name 'google/pegasus-large' was not found in tokenizers model name list (google/reformer-crime-and-punishment). W
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_empty_target_text
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_in_input
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_treatment
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_max_target_length
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_outputs_not_longer_than_maxlen
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch_labels_have_no_prefix
FAILED tests/test_modeling_t5.py::T5ModelTest::test_export_to_onnx - torch.on...
FAILED tests/test_tokenization_bart.py::TestTokenizationBart::test_prepare_seq2seq_batch
FAILED tests/test_tokenization_bart.py::TestTokenizationBart::test_seq2seq_batch_empty_target_text
FAILED tests/test_tokenization_bart.py::TestTokenizationBart::test_seq2seq_batch_max_target_length
FAILED tests/test_tokenization_bart.py::TestTokenizationBart::test_seq2seq_batch_not_longer_than_maxlen
FAILED tests/test_tokenization_bart.py::TestTokenizationBart::test_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_add_special_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_add_tokens_tokenizer
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_added_token_serializable
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_added_tokens_do_lower_case
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_batch_encode_plus_batch_sequence_length
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_batch_encode_plus_overflowing_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_batch_encode_plus_padding
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_call
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_conversion_reversible
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_encode_decode_with_spaces
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_encode_plus_with_padding
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_get_vocab
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_internal_consistency
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_mask_output
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_maximum_encoding_length_pair_input
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_maximum_encoding_length_single_input
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_number_of_added_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_padding_to_max_length
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_padding_to_multiple_of
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pegasus_large_seq2seq_truncation
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pegasus_large_tokenizer_settings
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pickle_added_tokens
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pickle_tokenizer
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_prepare_for_model
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_prepare_seq2seq_batch
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pretokenized_inputs
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_pretrained_model_lists
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_right_and_left_padding
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_save_and_load_tokenizer
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_separate_tokenizers
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_special_tokens_mask
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_special_tokens_mask_input_pairs
FAILED tests/test_tokenization_pegasus.py::PegasusTokenizationTest::test_tokenizers_common_properties
46 failed, 93 passed, 20 skipped, 12 warnings in 11.80s
diff --git a/src/transformers/tokenization_t5.py b/src/transformers/tokenization_t5.py
index fa4ac656..4e88f97b 100644
--- a/src/transformers/tokenization_t5.py
+++ b/src/transformers/tokenization_t5.py
@@ -335,15 +335,13 @@ class T5Tokenizer(PreTrainedTokenizer):
             :class:`~transformers.BatchEncoding`: A :class:`~transformers.BatchEncoding` with the following fields:
             - **input_ids** -- List of token ids to be fed to the encoder.
             - **attention_mask** -- List of indices specifying which tokens should be attended to by the model.
-            - **decoder_input_ids** -- List of token ids to be fed to the decoder.
-            - **decoder_attention_mask** -- List of indices specifying which tokens should be attended to by the decoder.
-                This does not include causal mask, which is built by the model.
-            The full set of keys ``[input_ids, attention_mask, decoder_input_ids,  decoder_attention_mask]``,
-            will only be returned if tgt_texts is passed. Otherwise, input_ids, attention_mask will be the only keys.
+            - **labels** -- List of token ids for tgt_texts, in the format ``X </s>``. They do not start with the pad
+              token: the model adds it when it shifts the labels to the right to make the ``decoder_input_ids``.
+            The full set of keys ``[input_ids, attention_mask, labels]``, will only be returned if tgt_texts is passed.
+            Otherwise, input_ids, attention_mask will be the only keys.
         """
         if max_length is None:
             max_length = self.max_len
-        self.prefix_tokens = []
         model_inputs = self(
             src_texts,
             add_special_tokens=True,
@@ -358,8 +356,7 @@ class T5Tokenizer(PreTrainedTokenizer):
         # Process tgt_texts
         if max_target_length is None:
             max_target_length = max_length
-        # set prefix_tokens for target text
-        self.prefix_tokens = [self.pad_token_id]
+        # The labels get no decoder start token: the model adds it when it shifts them to make decoder_input_ids.
         labels_and_decoder_mask = self(
             tgt_texts,
             add_special_tokens=True,
@@ -370,5 +367,4 @@ class T5Tokenizer(PreTrainedTokenizer):
             **kwargs,
         )
         model_inputs["labels"] = labels_and_decoder_mask["input_ids"]
-        self.prefix_tokens = []
         return model_inputs
            del self.teacher.model.encoder
        if self.different_decoder:
            assert any_requires_grad(self.model.decoder)
        else:
            freeze_params(self.model.decoder)  # TODO(SS): very suspicious

    def _step(self, batch):
        pad_token_id = self.tokenizer.pad_token_id
        source_ids, source_mask, y = batch["input_ids"], batch["attention_mask"], batch["decoder_input_ids"]
        decoder_input_ids = y[:, :-1].contiguous()
        labels = y[:, 1:].clone()
        labels[y[:, 1:] == pad_token_id] = -100
        # noinspection PyCallingNonCallable
        dec_mask = decoder_input_ids.ne(pad_token_id)

        sloss, slogits, dec_hidden, enc_outputs, enc_hidden_state = self(
            source_ids,
            attention_mask=source_mask,
            decoder_input_ids=decoder_input_ids,
            labels=labels,
            output_hidden_states=True,
            output_attentions=False,
            use_cache=False,
        )

        def zero_tensor():
            return torch.tensor(0.0).type_as(sloss)

        loss_encoder, hid_loss_enc, hid_loss_dec = zero_tensor(), zero_tensor(), zero_tensor()
        if self.different_encoder:
            with torch.no_grad():
/bin/bash: black: command not found
/bin/bash: flake8: command not found

~~~

**Assistant**

~~~
The remaining failure in my own test comes from the fixture: a directly constructed tokenizer doesn't keep `</s>` whole. I'll load it with `from_pretrained`, as the existing EOS tests do.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_t5.py",
 "old": "        tokenizer = T5Tokenizer(SAMPLE_VOCAB, pad_token=\"<s>\")\n        eos, pad",
 "new": "        tokenizer = self.get_tokenizer(pad_token=\"<s>\")\n        eos, pad"
}
~~~

**Result 15**

~~~
Edited /testbed/tests/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_t5.py 2>&1 | grep -E "^E  |FAILED|passed" | cut -c1-140
git stash list; python -m pytest -q tests/test_modeling_t5.py 2>&1 | tail -4
awk 'length>119 && /labels|token:/' src/transformers/tokenization_t5.py; git status --short
~~~

**Result 16**

~~~
exit code 0, 12.7s
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
E           OSError: Model name 't5-base' was not found in tokenizers model name list (t5-small, t5-base, t5-large, t5-3b, t5-11b). We assum
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_empty_target_text
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_in_input
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_eos_treatment
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_max_target_length
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_outputs_not_longer_than_maxlen
FAILED tests/test_tokenization_t5.py::T5TokenizationTest::test_prepare_seq2seq_batch
6 failed, 34 passed, 4 skipped, 5 warnings in 4.92s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_modeling_t5.py::T5ModelTest::test_export_to_onnx - torch.on...
1 failed, 29 passed, 7 skipped, 6 warnings in 6.21s
 M src/transformers/tokenization_t5.py
 M tests/test_tokenization_t5.py

~~~

**Assistant**

~~~
`T5Tokenizer.prepare_seq2seq_batch` no longer puts the pad token in front of `labels`, so they now come out as `X </s>`. `_shift_right` then adds the only start token, which removes the doubled pad from the issue.

**The fix** (`src/transformers/tokenization_t5.py`)
- I removed the code that switched `prefix_tokens` to `[pad]` for target texts and reset it afterwards. The `prefix_tokens` attribute is still there and stays `[]`, because an existing test checks it.
- With `max_target_length` set, the full length now goes to the text and `</s>`, since pad no longer takes a slot.
- The docstring listed `decoder_input_ids` and `decoder_attention_mask` as outputs, which the method doesn't return. It now describes `labels`.
- `finetune.py` needed no change, and the BART, mBART, Pegasus and Marian tokenizers don't add a prefix to labels.

**Tests** (`tests/test_tokenization_t5.py`)
- `test_eos_in_input` expected the old leading `0`, so I corrected it. The original version of that test will fail with this fix.
- I added two tests that run without a download. One checks the labels for the issue's texts, lists with padding, targets that already end in `</s>`, empty targets, truncation and no target. The other checks that `_shift_right` gives exactly one pad at the start. Both failed before the fix and pass now.

**Not verified here**
- Six tests in the T5 tokenizer file, including `test_eos_in_input`, need to download `t5-base`, so they can't run without a network. They failed the same way before my change.
- In the T5 model tests, only the ONNX export test fails, because `onnx` isn't installed.
- `black` and `flake8` aren't installed either, so formatting and lint are unchecked.

**Separate problem:** the T5 distiller in `examples/seq2seq/distillation.py` still reads `batch["decoder_input_ids"]`, which the batch doesn't contain. It is already marked as not working, so I left it alone.
~~~

Session completed.
