# huggingface__transformers-19590

Local evaluation result: resolved.

Submitted patch SHA-256: `833db79f1ee09d7edcbb0d1278307b192b1b7f5471dbc249331fbe4dd3ced377`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && cat src/transformers/models/bert/tokenization_bert_tf.py; cat tests/models/bert/test_tokenization_bert_tf.py; git log --oneline -- src/transformers/models/bert/tokenization_bert_tf.py tests/models/bert/test_tokenization_bert_tf.py; git status --short; python -c 'import transformers,tensorflow as tf; print(transformers.__file__, tf.__version__); import tensorflow_text as t; print(t.__version__)' 2>&1 | tail -3
~~~

#### 2. bash

~~~
cd /testbed && grep -rn "TFBertTokenizer\|FastBertTokenizer\|tensorflow_text\|tensorflow-text" --include=* -r src tests docs setup.py | grep -v "\.pyc" | head -50
~~~

**Result 1**

~~~
exit code 0, 47.6s
import os
from typing import List, Union

import tensorflow as tf

from tensorflow_text import FastBertTokenizer, ShrinkLongestTrimmer, case_fold_utf8, combine_segments, pad_model_inputs

from .tokenization_bert import BertTokenizer


class TFBertTokenizer(tf.keras.layers.Layer):
    """
    This is an in-graph tokenizer for BERT. It should be initialized similarly to other tokenizers, using the
    `from_pretrained()` method. It can also be initialized with the `from_tokenizer()` method, which imports settings
    from an existing standard tokenizer object.

    In-graph tokenizers, unlike other Hugging Face tokenizers, are actually Keras layers and are designed to be run
    when the model is called, rather than during preprocessing. As a result, they have somewhat more limited options
    than standard tokenizer classes. They are most useful when you want to create an end-to-end model that goes
    straight from `tf.string` inputs to outputs.

    Args:
        vocab_list (`list`):
            List containing the vocabulary.
        do_lower_case (`bool`, *optional*, defaults to `True`):
            Whether or not to lowercase the input when tokenizing.
        cls_token_id (`str`, *optional*, defaults to `"[CLS]"`):
            The classifier token which is used when doing sequence classification (classification of the whole sequence
            instead of per-token classification). It is the first token of the sequence when built with special tokens.
        sep_token_id (`str`, *optional*, defaults to `"[SEP]"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequence built with special tokens.
        pad_token_id (`str`, *optional*, defaults to `"[PAD]"`):
            The token used for padding, for example when batching sequences of different lengths.
        padding (`str`, defaults to `"longest"`):
            The type of padding to use. Can be either `"longest"`, to pad only up to the longest sample in the batch,
            or `"max_length", to pad all inputs to the maximum length supported by the tokenizer.
        truncation (`bool`, *optional*, defaults to `True`):
            Whether to truncate the sequence to the maximum length.
        max_length (`int`, *optional*, defaults to `512`):
            The maximum length of the sequence, used for padding (if `padding` is "max_length") and/or truncation (if
            `truncation` is `True`).
        pad_to_multiple_of (`int`, *optional*, defaults to `None`):
            If set, the sequence will be padded to a multiple of this value.
        return_token_type_ids (`bool`, *optional*, defaults to `True`):
            Whether to return token_type_ids.
        return_attention_mask (`bool`, *optional*, defaults to `True`):
            Whether to return the attention_mask.
    """

    def __init__(
        self,
        vocab_list: List,
        do_lower_case: bool,
        cls_token_id: int = None,
        sep_token_id: int = None,
        pad_token_id: int = None,
        padding: str = "longest",
        truncation: bool = True,
        max_length: int = 512,
        pad_to_multiple_of: int = None,
        return_token_type_ids: bool = True,
        return_attention_mask: bool = True,
    ):
        super().__init__()
        self.tf_tokenizer = FastBertTokenizer(
            vocab_list, token_out_type=tf.int64, lower_case_nfd_strip_accents=do_lower_case
        )
        self.vocab_list = vocab_list
        self.do_lower_case = do_lower_case
        self.cls_token_id = cls_token_id or vocab_list.index("[CLS]")
        self.sep_token_id = sep_token_id or vocab_list.index("[SEP]")
        self.pad_token_id = pad_token_id or vocab_list.index("[PAD]")
        self.paired_trimmer = ShrinkLongestTrimmer(max_length - 3, axis=1)  # Allow room for special tokens
        self.max_length = max_length
        self.padding = padding
        self.truncation = truncation
        self.pad_to_multiple_of = pad_to_multiple_of
        self.return_token_type_ids = return_token_type_ids
        self.return_attention_mask = return_attention_mask

    @classmethod
    def from_tokenizer(cls, tokenizer: "PreTrainedTokenizerBase", **kwargs):  # noqa: F821
        """
        Initialize a `TFBertTokenizer` from an existing `Tokenizer`.

        Args:
            tokenizer (`PreTrainedTokenizerBase`):
                The tokenizer to use to initialize the `TFBertTokenizer`.

        Examples:

        ```python
        from transformers import AutoTokenizer, TFBertTokenizer

        tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
        tf_tokenizer = TFBertTokenizer.from_tokenizer(tokenizer)
        ```
        """
        vocab = tokenizer.get_vocab()
        vocab = sorted([(wordpiece, idx) for wordpiece, idx in vocab.items()], key=lambda x: x[1])
        vocab_list = [entry[0] for entry in vocab]
        return cls(
            vocab_list=vocab_list,
            do_lower_case=tokenizer.do_lower_case,
            cls_token_id=tokenizer.cls_token_id,
            sep_token_id=tokenizer.sep_token_id,
            pad_token_id=tokenizer.pad_token_id,
            **kwargs,
        )

    @classmethod
    def from_pretrained(cls, pretrained_model_name_or_path: Union[str, os.PathLike], *init_inputs, **kwargs):
        """
        Instantiate a `TFBertTokenizer` from a pre-trained tokenizer.

        Args:
            pretrained_model_name_or_path (`str` or `os.PathLike`):
                The name or path to the pre-trained tokenizer.

        Examples:

        ```python
        from transformers import TFBertTokenizer

        tf_tokenizer = TFBertTokenizer.from_pretrained("bert-base-uncased")
        ```
        """
        try:
            tokenizer = BertTokenizer.from_pretrained(pretrained_model_name_or_path, *init_inputs, **kwargs)
        except:  # noqa: E722
            from .tokenization_bert_fast import BertTokenizerFast

            tokenizer = BertTokenizerFast.from_pretrained(pretrained_model_name_or_path, *init_inputs, **kwargs)
        return cls.from_tokenizer(tokenizer, **kwargs)

    def unpaired_tokenize(self, texts):
        if self.do_lower_case:
            texts = case_fold_utf8(texts)
        return self.tf_tokenizer.tokenize(texts)

    def call(
        self,
        text,
        text_pair=None,
        padding=None,
        truncation=None,
        max_length=None,
        pad_to_multiple_of=None,
        return_token_type_ids=None,
        return_attention_mask=None,
    ):
        if padding is None:
            padding = self.padding
        if padding not in ("longest", "max_length"):
            raise ValueError("Padding must be either 'longest' or 'max_length'!")
        if max_length is not None and text_pair is not None:
            # Because we have to instantiate a Trimmer to do it properly
            raise ValueError("max_length cannot be overridden at call time when truncating paired texts!")
        if max_length is None:
            max_length = self.max_length
        if truncation is None:
            truncation = self.truncation
        if pad_to_multiple_of is None:
            pad_to_multiple_of = self.pad_to_multiple_of
        if return_token_type_ids is None:
            return_token_type_ids = self.return_token_type_ids
        if return_attention_mask is None:
            return_attention_mask = self.return_attention_mask
        if not isinstance(text, tf.Tensor):
            text = tf.convert_to_tensor(text)
        if text_pair is not None and not isinstance(text_pair, tf.Tensor):
            text_pair = tf.convert_to_tensor(text_pair)
        if text_pair is not None:
            if text.shape.rank > 1:
                raise ValueError("text argument should not be multidimensional when a text pair is supplied!")
            if text_pair.shape.rank > 1:
                raise ValueError("text_pair should not be multidimensional!")
        if text.shape.rank == 2:
            text, text_pair = text[:, 0], text[:, 1]
        text = self.unpaired_tokenize(text)
        if text_pair is None:  # Unpaired text
            if truncation:
                text = text[:, : max_length - 2]  # Allow room for special tokens
            input_ids, token_type_ids = combine_segments(
                (text,), start_of_sequence_id=self.cls_token_id, end_of_segment_id=self.sep_token_id
            )
        else:  # Paired text
            text_pair = self.unpaired_tokenize(text_pair)
            if truncation:
                text, text_pair = self.paired_trimmer.trim([text, text_pair])
            input_ids, token_type_ids = combine_segments(
                (text, text_pair), start_of_sequence_id=self.cls_token_id, end_of_segment_id=self.sep_token_id
            )
        if padding == "longest":
            pad_length = input_ids.bounding_shape(axis=1)
            if pad_to_multiple_of is not None:
                # No ceiling division in tensorflow, so we negate floordiv instead
                pad_length = pad_to_multiple_of * (-tf.math.floordiv(-pad_length, pad_to_multiple_of))
        else:
            pad_length = max_length

        input_ids, attention_mask = pad_model_inputs(input_ids, max_seq_length=pad_length, pad_value=self.pad_token_id)
        output = {"input_ids": input_ids}
        if return_attention_mask:
            output["attention_mask"] = attention_mask
        if return_token_type_ids:
            token_type_ids, _ = pad_model_inputs(
                token_type_ids, max_seq_length=pad_length, pad_value=self.pad_token_id
            )
            output["token_type_ids"] = token_type_ids
        return output

    def get_config(self):
        return {
            "vocab_list": self.vocab_list,
            "do_lower_case": self.do_lower_case,
            "cls_token_id": self.cls_token_id,
            "sep_token_id": self.sep_token_id,
            "pad_token_id": self.pad_token_id,
        }
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory

from transformers import AutoConfig, TFAutoModel, is_tensorflow_text_available, is_tf_available
from transformers.models.bert.tokenization_bert import BertTokenizer
from transformers.testing_utils import require_tensorflow_text, slow


if is_tensorflow_text_available():
    from transformers.models.bert import TFBertTokenizer

if is_tf_available():
    import tensorflow as tf


TOKENIZER_CHECKPOINTS = ["bert-base-uncased", "bert-base-cased"]
TINY_MODEL_CHECKPOINT = "hf-internal-testing/tiny-bert-tf-only"

if is_tf_available():

    class ModelToSave(tf.keras.Model):
        def __init__(self, tokenizer):
            super().__init__()
            self.tokenizer = tokenizer
            config = AutoConfig.from_pretrained(TINY_MODEL_CHECKPOINT)
            self.bert = TFAutoModel.from_config(config)

        def call(self, inputs):
            tokenized = self.tokenizer(inputs)
            out = self.bert(**tokenized)
            return out["pooler_output"]


@require_tensorflow_text
class BertTokenizationTest(unittest.TestCase):
    # The TF tokenizers are usually going to be used as pretrained tokenizers from existing model checkpoints,
    # so that's what we focus on here.

    def setUp(self):
        super().setUp()

        self.tokenizers = [BertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS]
        self.tf_tokenizers = [TFBertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS]
        self.test_sentences = [
            "This is a straightforward English test sentence.",
            "This one has some weird characters\rto\nsee\r\nif  those\u00E9break things.",
            "Now we're going to add some Chinese: 一 二 三 一二三",
            "And some much more rare Chinese: 齉 堃 齉堃",
            "Je vais aussi écrire en français pour tester les accents",
            "Classical Irish also has some unusual characters, so in they go: Gaelaċ, ꝼ",
        ]
        self.paired_sentences = list(zip(self.test_sentences, self.test_sentences[::-1]))

    def test_output_equivalence(self):
        for tokenizer, tf_tokenizer in zip(self.tokenizers, self.tf_tokenizers):
            for test_inputs in (self.test_sentences, self.paired_sentences):
                python_outputs = tokenizer(test_inputs, return_tensors="tf", padding="longest")
                tf_outputs = tf_tokenizer(test_inputs)

                for key in python_outputs.keys():
                    self.assertTrue(tf.reduce_all(python_outputs[key].shape == tf_outputs[key].shape))
                    self.assertTrue(tf.reduce_all(tf.cast(python_outputs[key], tf.int64) == tf_outputs[key]))

    @slow
    def test_different_pairing_styles(self):
        for tf_tokenizer in self.tf_tokenizers:
            merged_outputs = tf_tokenizer(self.paired_sentences)
            separated_outputs = tf_tokenizer(
                text=[sentence[0] for sentence in self.paired_sentences],
                text_pair=[sentence[1] for sentence in self.paired_sentences],
            )
            for key in merged_outputs.keys():
                self.assertTrue(tf.reduce_all(tf.cast(merged_outputs[key], tf.int64) == separated_outputs[key]))

    @slow
    def test_graph_mode(self):
        for tf_tokenizer in self.tf_tokenizers:
            compiled_tokenizer = tf.function(tf_tokenizer)
            for test_inputs in (self.test_sentences, self.paired_sentences):
                test_inputs = tf.constant(test_inputs)
                compiled_outputs = compiled_tokenizer(test_inputs)
                eager_outputs = tf_tokenizer(test_inputs)

                for key in eager_outputs.keys():
                    self.assertTrue(tf.reduce_all(eager_outputs[key] == compiled_outputs[key]))

    @slow
    def test_saved_model(self):
        for tf_tokenizer in self.tf_tokenizers:
            model = ModelToSave(tokenizer=tf_tokenizer)
            test_inputs = tf.convert_to_tensor(self.test_sentences)
            out = model(test_inputs)  # Build model with some sample inputs
            with TemporaryDirectory() as tempdir:
                save_path = Path(tempdir) / "saved.model"
                model.save(save_path)
                loaded_model = tf.keras.models.load_model(save_path)
            loaded_output = loaded_model(test_inputs)
            # We may see small differences because the loaded model is compiled, so we need an epsilon for the test
            self.assertLessEqual(tf.reduce_max(tf.abs(out - loaded_output)), 1e-5)
ee0d001de Add a TF in-graph tokenizer for BERT (#17701)
2026-12-23 07:54:02.447940: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Cannot dlopen some TensorRT libraries. If you would like to use Nvidia GPU with TensorRT, please make sure the missing libraries mentioned above are installed properly.
/testbed/src/transformers/__init__.py 2.11.1
2.11.0

~~~

**Result 2**

~~~
exit code 0, 4.1s
/usr/bin/grep: src/transformers/models/ernie/__pycache__/__init__.cpython-310.pyc: binary file matches
/usr/bin/grep: src/transformers/models/bert/__pycache__/__init__.cpython-310.pyc: binary file matches
/usr/bin/grep: src/transformers/utils/__pycache__/__init__.cpython-310.pyc: binary file matches
/usr/bin/grep: src/transformers/utils/__pycache__/import_utils.cpython-310.pyc: binary file matches
/usr/bin/grep: src/transformers/__pycache__/__init__.cpython-310.pyc: binary file matches
/usr/bin/grep: src/transformers/__pycache__/dependency_versions_table.cpython-310.pyc: binary file matches
src/transformers/models/ernie/__init__.py:21:from ...utils import OptionalDependencyNotAvailable, _LazyModule, is_tensorflow_text_available, is_torch_available
src/transformers/models/bert_generation/modeling_bert_generation.py:463:        import tensorflow_text  # noqa: F401
src/transformers/models/bert/__init__.py:25:    is_tensorflow_text_available,
src/transformers/models/bert/__init__.py:89:    if not is_tensorflow_text_available():
src/transformers/models/bert/__init__.py:94:    _import_structure["tokenization_bert_tf"] = ["TFBertTokenizer"]
src/transformers/models/bert/__init__.py:172:        if not is_tensorflow_text_available():
src/transformers/models/bert/__init__.py:177:        from .tokenization_bert_tf import TFBertTokenizer
src/transformers/models/bert/tokenization_bert_tf.py:6:from tensorflow_text import FastBertTokenizer, ShrinkLongestTrimmer, case_fold_utf8, combine_segments, pad_model_inputs
src/transformers/models/bert/tokenization_bert_tf.py:11:class TFBertTokenizer(tf.keras.layers.Layer):
src/transformers/models/bert/tokenization_bert_tf.py:67:        self.tf_tokenizer = FastBertTokenizer(
src/transformers/models/bert/tokenization_bert_tf.py:86:        Initialize a `TFBertTokenizer` from an existing `Tokenizer`.
src/transformers/models/bert/tokenization_bert_tf.py:90:                The tokenizer to use to initialize the `TFBertTokenizer`.
src/transformers/models/bert/tokenization_bert_tf.py:95:        from transformers import AutoTokenizer, TFBertTokenizer
src/transformers/models/bert/tokenization_bert_tf.py:98:        tf_tokenizer = TFBertTokenizer.from_tokenizer(tokenizer)
src/transformers/models/bert/tokenization_bert_tf.py:116:        Instantiate a `TFBertTokenizer` from a pre-trained tokenizer.
src/transformers/models/bert/tokenization_bert_tf.py:125:        from transformers import TFBertTokenizer
src/transformers/models/bert/tokenization_bert_tf.py:127:        tf_tokenizer = TFBertTokenizer.from_pretrained("bert-base-uncased")
src/transformers/dependency_versions_table.py:66:    "tensorflow-text": "tensorflow-text",
src/transformers/utils/__init__.py:128:    is_tensorflow_text_available,
src/transformers/utils/import_utils.py:561:def is_tensorflow_text_available():
src/transformers/utils/import_utils.py:562:    return importlib.util.find_spec("tensorflow_text") is not None
src/transformers/utils/import_utils.py:841:{0} requires the tensorflow_text library but it was not found in your environment. You can install it with pip as
src/transformers/utils/import_utils.py:938:        ("tensorflow_text", (is_tensorflow_text_available, TENSORFLOW_TEXT_IMPORT_ERROR)),
src/transformers/utils/dummy_tensorflow_text_objects.py:6:class TFBertTokenizer(metaclass=DummyObject):
src/transformers/utils/dummy_tensorflow_text_objects.py:7:    _backends = ["tensorflow_text"]
src/transformers/utils/dummy_tensorflow_text_objects.py:10:        requires_backends(self, ["tensorflow_text"])
src/transformers/__init__.py:38:    is_tensorflow_text_available,
src/transformers/__init__.py:500:        "is_tensorflow_text_available",
src/transformers/__init__.py:649:    if not is_tensorflow_text_available():
src/transformers/__init__.py:652:    from .utils import dummy_tensorflow_text_objects
src/transformers/__init__.py:654:    _import_structure["utils.dummy_tensorflow_text_objects"] = [
src/transformers/__init__.py:655:        name for name in dir(dummy_tensorflow_text_objects) if not name.startswith("_")
src/transformers/__init__.py:658:    _import_structure["models.bert"].append("TFBertTokenizer")
src/transformers/__init__.py:3509:        is_tensorflow_text_available,
src/transformers/__init__.py:3632:        if not is_tensorflow_text_available():
src/transformers/__init__.py:3635:        from .utils.dummy_tensorflow_text_objects import *
src/transformers/__init__.py:3637:        from .models.bert import TFBertTokenizer
src/transformers/testing_utils.py:74:    is_tensorflow_text_available,
src/transformers/testing_utils.py:385:def require_tensorflow_text(test_case):
src/transformers/testing_utils.py:387:    Decorator marking a test that requires tensorflow_text. These tests are skipped when tensroflow_text isn't
src/transformers/testing_utils.py:390:    return unittest.skipUnless(is_tensorflow_text_available(), "test requires tensorflow_text")(test_case)
src/transformers.egg-info/requires.txt:21:tensorflow-text
src/transformers.egg-info/requires.txt:85:tensorflow-text
src/transformers.egg-info/requires.txt:164:tensorflow-text
src/transformers.egg-info/requires.txt:232:tensorflow-text
src/transformers.egg-info/requires.txt:372:tensorflow-text
src/transformers.egg-info/requires.txt:378:tensorflow-text
src/transformers.egg-info/SOURCES.txt:977:src/transformers/utils/dummy_tensorflow_text_objects.py
src/transformers.egg-info/PKG-INFO:48:Requires-Dist: tensorflow-text; extra == "tf"
src/transformers.egg-info/PKG-INFO:53:Requires-Dist: tensorflow-text; extra == "tf-cpu"

~~~

**Assistant**

~~~
The new option can't change anything that already works, so I'm checking how the two tensorflow_text layers differ (output rank, unknown tokens) and whether the checkpoints are available offline.
~~~

#### 3. bash

~~~
cd /testbed && D=$(python -c 'import importlib.util as u;print(u.find_spec("tensorflow_text").submodule_search_locations[0])') && sed -n 150,330p $D/python/ops/bert_tokenizer.py; grep -n "def \|unknown_token\|return " $D/python/ops/wordpiece_tokenizer.py | head -60; grep -n "def tokenize\b\|def tokenize(" -A45 $D/python/ops/fast_bert_tokenizer.py
~~~

#### 4. bash

~~~
cd /testbed && RUN_SLOW=1 python -m pytest tests/models/bert/test_tokenization_bert_tf.py -q 2>&1 | tail -30; env | grep -i "HF_\|TRANSFORMERS"; ls ~/.cache/huggingface* 2>/dev/null; git log -5 --oneline; grep -n "TFBert\|autodoc" docs/source/en/model_doc/bert.mdx | head -40
~~~

**Result 3**

~~~
exit code 0, 2.7s
    text_input = normalize_utf8(text_input, "NFD")
    text_input = string_ops.regex_replace(text_input, r"\p{Mn}", "")
    return text_input


class AccentPreservingBasicTokenizer(BasicTokenizer):
  """I18n-friendly tokenizer that keeps accent characters during lowercasing."""

  def __init__(self, *args, **kwargs):
    super(AccentPreservingBasicTokenizer, self).__init__(*args, **kwargs)

  def lower_case(self, text_input):
    return string_ops.string_lower(text_input, encoding="utf-8")


class BertTokenizer(TokenizerWithOffsets, Detokenizer):
  r"""Tokenizer used for BERT.

    This tokenizer applies an end-to-end, text string to wordpiece tokenization.
    It first applies basic tokenization, followed by wordpiece
    tokenization.

    See `WordpieceTokenizer` for details on the subword tokenization.

    For an example of use, see
    https://www.tensorflow.org/text/guide/bert_preprocessing_guide

  Attributes:
    vocab_lookup_table: A lookup table implementing the LookupInterface
      containing the vocabulary of subwords or a string which is the file path
      to the vocab.txt file.
    suffix_indicator: (optional) The characters prepended to a wordpiece to
      indicate that it is a suffix to another subword. Default is '##'.
    max_bytes_per_word: (optional) Max size of input token. Default is 100.
    max_chars_per_token: (optional) Max size of subwords, excluding suffix
      indicator. If known, providing this improves the efficiency of decoding
      long words.
    token_out_type: (optional) The type of the token to return. This can be
      `tf.int64` IDs, or `tf.string` subwords. The default is `tf.int64`.
    unknown_token: (optional) The value to use when an unknown token is found.
      Default is "[UNK]". If this is set to a string, and `token_out_type` is
      `tf.int64`, the `vocab_lookup_table` is used to convert the
      `unknown_token` to an integer. If this is set to `None`, out-of-vocabulary
      tokens are left as is.
    split_unknown_characters: (optional) Whether to split out single unknown
      characters as subtokens. If False (default), words containing unknown
      characters will be treated as single unknown tokens.
    lower_case: bool - If true, a preprocessing step is added to lowercase the
      text, apply NFD normalization, and strip accents characters.
    keep_whitespace: bool - If true, preserves whitespace characters instead of
      stripping them away.
    normalization_form: If set to a valid value and lower_case=False, the input
      text will be normalized to `normalization_form`. See normalize_utf8() op
      for a list of valid values.
    preserve_unused_token: If true, text in the regex format `\\[unused\\d+\\]`
      will be treated as a token and thus remain preserved as is to be looked up
      in the vocabulary.
    basic_tokenizer_class: If set, the class to use instead of BasicTokenizer
  """

  def __init__(self,
               vocab_lookup_table,
               suffix_indicator="##",
               max_bytes_per_word=100,
               max_chars_per_token=None,
               token_out_type=dtypes.int64,
               unknown_token="[UNK]",
               split_unknown_characters=False,
               lower_case=False,
               keep_whitespace=False,
               normalization_form=None,
               preserve_unused_token=False,
               basic_tokenizer_class=BasicTokenizer):
    super(BertTokenizer, self).__init__()
    _tf_text_bert_tokenizer_op_create_counter.get_cell().increase_by(1)

    self._basic_tokenizer = basic_tokenizer_class(lower_case, keep_whitespace,
                                                  normalization_form,
                                                  preserve_unused_token)
    self._wordpiece_tokenizer = WordpieceTokenizer(
        vocab_lookup_table, suffix_indicator, max_bytes_per_word,
        max_chars_per_token, token_out_type, unknown_token,
        split_unknown_characters)

  def tokenize_with_offsets(self, text_input):
    r"""Tokenizes a tensor of string tokens into subword tokens for BERT.

    Example:
    >>> import pathlib
    >>> pathlib.Path('/tmp/tok_vocab.txt').write_text(
    ...     "they ##' ##re the great ##est".replace(' ', '\n'))
    >>> tokenizer = BertTokenizer(
    ...     vocab_lookup_table='/tmp/tok_vocab.txt')
    >>> text_inputs = tf.constant(['greatest'.encode('utf-8')])
    >>> tokenizer.tokenize_with_offsets(text_inputs)
    (<tf.RaggedTensor [[[4, 5]]]>,
     <tf.RaggedTensor [[[0, 5]]]>,
     <tf.RaggedTensor [[[5, 8]]]>)

    Args:
      text_input: input: A `Tensor` or `RaggedTensor` of untokenized UTF-8
        strings.

    Returns:
      A tuple of `RaggedTensor`s where the first element is the tokens where
      `tokens[i1...iN, j]`, the second element is the starting offsets, the
      third element is the end offset. (Please look at `tokenize` for details
      on tokens.)

    """
    tokens, begin, _ = self._basic_tokenizer.tokenize_with_offsets(text_input)
    wordpieces, wp_begin, wp_end = (
        self._wordpiece_tokenizer.tokenize_with_offsets(tokens))
    begin_expanded = array_ops.expand_dims(begin, axis=2)
    final_begin = begin_expanded + wp_begin
    final_end = begin_expanded + wp_end
    return wordpieces, final_begin, final_end

  def tokenize(self, text_input):
    r"""Tokenizes a tensor of string tokens into subword tokens for BERT.

    Example:
    >>> import pathlib
    >>> pathlib.Path('/tmp/tok_vocab.txt').write_text(
    ...     "they ##' ##re the great ##est".replace(' ', '\n'))
    >>> tokenizer = BertTokenizer(
    ...     vocab_lookup_table='/tmp/tok_vocab.txt')
    >>> text_inputs = tf.constant(['greatest'.encode('utf-8') ])
    >>> tokenizer.tokenize(text_inputs)
    <tf.RaggedTensor [[[4, 5]]]>

    Args:
      text_input: input: A `Tensor` or `RaggedTensor` of untokenized UTF-8
        strings.

    Returns:
      A `RaggedTensor` of tokens where `tokens[i1...iN, j]` is the string
      contents (or ID in the vocab_lookup_table representing that string)
      of the `jth` token in `input[i1...iN]`
    """
    tokens = self._basic_tokenizer.tokenize(text_input)
    return self._wordpiece_tokenizer.tokenize(tokens)

  def detokenize(self, token_ids):
    r"""Convert a `Tensor` or `RaggedTensor` of wordpiece IDs to string-words.

    See `WordpieceTokenizer.detokenize` for details.

    Note: `BertTokenizer.tokenize`/`BertTokenizer.detokenize` does not round
    trip losslessly. The result of `detokenize` will not, in general, have the
    same content or offsets as the input to `tokenize`. This is because the
    "basic tokenization" step, that splits the strings into words before
    applying the `WordpieceTokenizer`, includes irreversible
    steps like lower-casing and splitting on punctuation. `WordpieceTokenizer`
    on the other hand **is** reversible.

    Note: This method assumes wordpiece IDs are dense on the interval
    `[0, vocab_size)`.

    Example:
    >>> import pathlib
    >>> pathlib.Path('/tmp/tok_vocab.txt').write_text(
    ...    "they ##' ##re the great ##est".replace(' ', '\n'))
    >>> tokenizer = BertTokenizer(
    ...    vocab_lookup_table='/tmp/tok_vocab.txt')
    >>> text_inputs = tf.constant(['greatest'.encode('utf-8')])
    >>> tokenizer.detokenize([[4, 5]])
    <tf.RaggedTensor [[b'greatest']]>

    Args:
      token_ids: A `RaggedTensor` or `Tensor` with an int dtype.

    Returns:
      A `RaggedTensor` with dtype `string` and the same rank as the input
      `token_ids`.
    """
    return self._wordpiece_tokenizer.detokenize(token_ids)
60:  continues. The `unknown_token` (UNK) is used when what remains of the token is
107:  def __init__(self,
113:               unknown_token='[UNK]',
130:      unknown_token: (optional) The string value to substitute for an unknown
159:    self._unknown_token = unknown_token if unknown_token else '[UNK]'
160:    self._use_unknown_token = True if unknown_token else False
163:  def _get_vocab_and_ids(self):
184:    return vocab, ids
186:  def vocab_size(self, name=None):
196:      return self._vocab_lookup_table.size()
198:  def tokenize(self, input):  # pylint: disable=redefined-builtin
222:    return subword
224:  def tokenize_with_offsets(self, input):  # pylint: disable=redefined-builtin
274:        return wordpieces.values, starts.values, ends.values
285:        return (tokens.with_flat_values(wordpieces),
302:              use_unknown_token=self._use_unknown_token,
305:              unknown_token=self._unknown_token,
310:      # return the string values.
323:      return wordpieces, starts, ends
325:  def detokenize(self, token_ids):
377:    vocab = array_ops.concat([vocab, [self._unknown_token]], axis=0)
398:    return words
140:  def tokenize(self, text_input):
141-    r"""Tokenizes a tensor of string tokens into subword tokens for BERT.
142-
143-    Example:
144-    >>> vocab = ['they', "##'", '##re', 'the', 'great', '##est', '[UNK]']
145-    >>> tokenizer = FastBertTokenizer(vocab=vocab)
146-    >>> text_inputs = tf.constant(['greatest'.encode('utf-8') ])
147-    >>> tokenizer.tokenize(text_inputs)
148-    <tf.RaggedTensor [[4, 5]]>
149-
150-    Args:
151-      text_input: input: A `Tensor` or `RaggedTensor` of untokenized UTF-8
152-        strings.
153-
154-    Returns:
155-      A `RaggedTensor` of tokens where `tokens[i1...iN, j]` is the string
156-      contents (or ID in the vocab_lookup_table representing that string)
157-      of the `jth` token in `input[i1...iN]`
158-    """
159-    normalized_input = self._fast_bert_normalizer.normalize(text_input)
160-    return self._fast_wordpiece_tokenizer.tokenize(normalized_input)
161-
162-  def detokenize(self, token_ids):
163-    r"""Convert a `Tensor` or `RaggedTensor` of wordpiece IDs to string-words.
164-
165-    See `WordpieceTokenizer.detokenize` for details.
166-
167-    Note: `FastBertTokenizer.tokenize`/`FastBertTokenizer.detokenize` does not
168-    round trip losslessly. The result of `detokenize` will not, in general, have
169-    the same content or offsets as the input to `tokenize`. This is because the
170-    "basic tokenization" step, that splits the strings into words before
171-    applying the `WordpieceTokenizer`, includes irreversible steps like
172-    lower-casing and splitting on punctuation. `WordpieceTokenizer` on the other
173-    hand **is** reversible.
174-
175-    Note: This method assumes wordpiece IDs are dense on the interval
176-    `[0, vocab_size)`.
177-
178-    Example:
179-    >>> vocab = ['they', "##'", '##re', 'the', 'great', '##est', '[UNK]']
180-    >>> tokenizer = FastBertTokenizer(vocab=vocab, support_detokenization=True)
181-    >>> tokenizer.detokenize([[4, 5]])
182-    <tf.Tensor: shape=(1,), dtype=string, numpy=array([b'greatest'],
183-    dtype=object)>
184-
185-    Args:

~~~

**Result 4**

~~~
exit code 0, 137.8s
            if resolved_file is not None and resolved_file != _CACHED_NO_EXIST:
                return resolved_file
            if not _raise_exceptions_for_missing_entries or not _raise_exceptions_for_connection_errors:
                return None
>           raise EnvironmentError(
                f"We couldn't connect to '{HUGGINGFACE_CO_RESOLVE_ENDPOINT}' to load this file, couldn't find it in the"
                f" cached files and it looks like {path_or_repo_id} is not the path to a directory containing a file named"
                f" {full_filename}.\nCheckout your internet connection or see how to run the library in offline mode at"
                " 'https://huggingface.co/docs/transformers/installation#offline-mode'."
            )
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-bert-tf-only is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.

src/transformers/utils/hub.py:443: OSError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/tensorflow/python/framework/dtypes.py:246
  /usr/local/lib/python3.10/site-packages/tensorflow/python/framework/dtypes.py:246: DeprecationWarning: `np.bool8` is a deprecated alias for `np.bool_`.  (Deprecated NumPy 1.24)
    np.bool8: (False, True),

tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_different_pairing_styles
tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_graph_mode
tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_output_equivalence
tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_model
  /usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possible. If you want to force a new download, use `force_download=True`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_model
1 failed, 3 passed, 5 warnings in 82.78s (0:01:22)
TRANSFORMERS_OFFLINE=1
hub
3d320c78c [Doctest] adds trajectory_transformer config to Docs test (#19586)
1f6a28c71 [Doctests] add `configuration_blenderbot.py` (#19577)
f06a6f7e3 [WIP] Add type hints for Lxmert (TF) (#19441)
036e80851 Added type hints to `DebertaV2ForMultipleChoice` Pytorch (#19536)
7180e1725 [Doctests] Config files for `ViTMAE` and `YOSO` (#19567)
46:[[autodoc]] BertConfig
51:[[autodoc]] BertTokenizer
59:[[autodoc]] BertTokenizerFast
61:## TFBertTokenizer
63:[[autodoc]] TFBertTokenizer
67:[[autodoc]] models.bert.modeling_bert.BertForPreTrainingOutput
69:[[autodoc]] models.bert.modeling_tf_bert.TFBertForPreTrainingOutput
71:[[autodoc]] models.bert.modeling_flax_bert.FlaxBertForPreTrainingOutput
75:[[autodoc]] BertModel
80:[[autodoc]] BertForPreTraining
85:[[autodoc]] BertLMHeadModel
90:[[autodoc]] BertForMaskedLM
95:[[autodoc]] BertForNextSentencePrediction
100:[[autodoc]] BertForSequenceClassification
105:[[autodoc]] BertForMultipleChoice
110:[[autodoc]] BertForTokenClassification
115:[[autodoc]] BertForQuestionAnswering
118:## TFBertModel
120:[[autodoc]] TFBertModel
123:## TFBertForPreTraining
125:[[autodoc]] TFBertForPreTraining
128:## TFBertModelLMHeadModel
130:[[autodoc]] TFBertLMHeadModel
133:## TFBertForMaskedLM
135:[[autodoc]] TFBertForMaskedLM
138:## TFBertForNextSentencePrediction
140:[[autodoc]] TFBertForNextSentencePrediction
143:## TFBertForSequenceClassification
145:[[autodoc]] TFBertForSequenceClassification
148:## TFBertForMultipleChoice
150:[[autodoc]] TFBertForMultipleChoice
153:## TFBertForTokenClassification
155:[[autodoc]] TFBertForTokenClassification
158:## TFBertForQuestionAnswering
160:[[autodoc]] TFBertForQuestionAnswering
165:[[autodoc]] FlaxBertModel
170:[[autodoc]] FlaxBertForPreTraining
175:[[autodoc]] FlaxBertForCausalLM
180:[[autodoc]] FlaxBertForMaskedLM
185:[[autodoc]] FlaxBertForNextSentencePrediction

~~~

**Solver note**

~~~
Checkpoint vocabularies are cached, but the tiny model's config is missing, so test_saved_model fails offline regardless of my change. I'm writing the tests first, since BertTokenizer adds an extra dimension that the fast layer doesn't.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/models/bert/test_tokenization_bert_tf.py",
 "old": "        self.tokenizers = [BertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS]\n        self.tf_tokenizers = [TFBertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS]\n",
 "new": "        # Every checkpoint is tested with both the FastBertTokenizer and the BertTokenizer layers of TF Text\n        self.tokenizers = [BertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS] * 2\n        self.tf_tokenizers = [TFBertTokenizer.from_pretrained(checkpoint) for checkpoint in TOKENIZER_CHECKPOINTS] + [\n            TFBertTokenizer.from_pretrained(checkpoint, use_fast_bert_tokenizer=False)\n            for checkpoint in TOKENIZER_CHECKPOINTS\n        ]\n"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/models/bert/test_tokenization_bert_tf.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/models/bert/test_tokenization_bert_tf.py",
 "old": "    @slow\n    def test_different_pairing_styles(self):",
 "new": "    def test_output_equivalence_edge_cases(self):\n        # Empty strings, whitespace, unknown wordpieces, special tokens in the text and overlong words\n        test_inputs = [\"\", \"   \", \"\\U0001F917 hello \\U0001F917\", \"unaffable, Hello!\", \"a\" * 101, \"HÉLLO wörld\"]\n        for tokenizer, tf_tokenizer in zip(self.tokenizers, self.tf_tokenizers):\n            python_outputs = tokenizer(test_inputs, return_tensors=\"tf\", padding=\"longest\")\n            tf_outputs = tf_tokenizer(test_inputs)\n            for key in python_outputs.keys():\n                self.assertEqual(python_outputs[key].numpy().tolist(), tf_outputs[key].numpy().tolist())\n\n    def test_padding_and_truncation(self):\n        for tokenizer, tf_tokenizer in zip(self.tokenizers, self.tf_tokenizers):\n            python_outputs = tokenizer(\n                self.test_sentences, return_tensors=\"tf\", padding=\"max_length\", truncation=True, max_length=12\n            )\n            tf_outputs = tf_tokenizer(self.test_sentences, padding=\"max_length\", truncation=True, max_length=12)\n            for key in python_outputs.keys():\n                self.assertEqual(python_outputs[key].numpy().tolist(), tf_outputs[key].numpy().tolist())\n\n    def test_use_fast_bert_tokenizer(self):\n        def get_op_types(tf_tokenizer):\n            function = tf.function(tf_tokenizer).get_concrete_function(tf.TensorSpec([None], tf.string))\n            graph_def = function.graph.as_graph_def()\n            nodes = list(graph_def.node) + [node for func in graph_def.library.function for node in func.node_def]\n            return {node.op for node in nodes}\n\n        tokenizer = self.tokenizers[0]\n        for kwargs, uses_fast_ops in (\n            ({}, True),\n            ({\"use_fast_bert_tokenizer\": True}, True),\n            ({\"use_fast_bert_tokenizer\": False}, False),\n        ):\n            tf_tokenizer = TFBertTokenizer.from_tokenizer(tokenizer, **kwargs)\n            from_config = TFBertTokenizer.from_config(tf_tokenizer.get_config())\n            for layer in (tf_tokenizer, from_config):\n                self.assertEqual(any(\"Fast\" in op for op in get_op_types(layer)), uses_fast_ops)\n\n    def test_saved_tokenizer(self):\n        for tf_tokenizer in self.tf_tokenizers:\n            inputs = tf.keras.Input(shape=(), dtype=tf.string)\n            model = tf.keras.Model(inputs, tf_tokenizer(inputs))\n            test_inputs = tf.constant(self.test_sentences)\n            out = model(test_inputs)\n            with TemporaryDirectory() as tempdir:\n                save_path = Path(tempdir) / \"saved.model\"\n                tf.saved_model.save(model, str(save_path))\n                loaded_model = tf.saved_model.load(str(save_path))\n                loaded_out = loaded_model.signatures[\"serving_default\"](test_inputs)\n            for key in out.keys():\n                self.assertTrue(tf.reduce_all(out[key] == loaded_out[key]))\n\n    @slow\n    def test_different_pairing_styles(self):"
}
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && python -m pytest tests/models/bert/test_tokenization_bert_tf.py -q 2>&1 | grep -E \"^E  |FAILED|passed|failed\" | head -30",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
Edited /testbed/tests/models/bert/test_tokenization_bert_tf.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
exit code 0, 92.2s
E       TypeError: TFBertTokenizer.__init__() got an unexpected keyword argument 'use_fast_bert_tokenizer'
2026-12-23 07:58:26.965657: W tensorflow/compiler/xla/stream_executor/cuda/cuda_driver.cc:265] failed call to cuInit: UNKNOWN ERROR (303)
E       TypeError: TFBertTokenizer.__init__() got an unexpected keyword argument 'use_fast_bert_tokenizer'
E       TypeError: TFBertTokenizer.__init__() got an unexpected keyword argument 'use_fast_bert_tokenizer'
E       TypeError: TFBertTokenizer.__init__() got an unexpected keyword argument 'use_fast_bert_tokenizer'
E       TypeError: TFBertTokenizer.__init__() got an unexpected keyword argument 'use_fast_bert_tokenizer'
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_output_equivalence
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_output_equivalence_edge_cases
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_padding_and_truncation
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_tokenizer
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_use_fast_bert_tokenizer
5 failed, 3 skipped, 6 warnings in 36.45s

~~~

**Assistant**

~~~
They fail for the expected reason. Now the source change.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/transformers/models/bert/tokenization_bert_tf.py",
 "old": "from tensorflow_text import FastBertTokenizer, ShrinkLongestTrimmer, case_fold_utf8, combine_segments, pad_model_inputs\n",
 "new": "from tensorflow_text import BertTokenizer as BertTokenizerLayer\nfrom tensorflow_text import FastBertTokenizer, ShrinkLongestTrimmer, case_fold_utf8, combine_segments, pad_model_inputs\n"
}
~~~

**Result 8**

~~~
Edited /testbed/src/transformers/models/bert/tokenization_bert_tf.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/transformers/models/bert/tokenization_bert_tf.py",
 "old": "            Whether to return the attention_mask.\n    \"\"\"",
 "new": "            Whether to return the attention_mask.\n        use_fast_bert_tokenizer (`bool`, *optional*, defaults to `True`):\n            Whether to tokenize with the `FastBertTokenizer` layer from Tensorflow Text. If set to `False`, the\n            `BertTokenizer` layer from Tensorflow Text is used instead. It is slower, but it can be served by TF\n            Serving, which does not support the operations of `FastBertTokenizer`.\n    \"\"\""
}
~~~

**Result 9**

~~~
Edited /testbed/src/transformers/models/bert/tokenization_bert_tf.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/models/bert/tokenization_bert_tf.py",
 "old": "        return_attention_mask: bool = True,\n    ):\n        super().__init__()\n        self.tf_tokenizer = FastBertTokenizer(\n            vocab_list, token_out_type=tf.int64, lower_case_nfd_strip_accents=do_lower_case\n        )\n",
 "new": "        return_attention_mask: bool = True,\n        use_fast_bert_tokenizer: bool = True,\n    ):\n        super().__init__()\n        if use_fast_bert_tokenizer:\n            self.tf_tokenizer = FastBertTokenizer(\n                vocab_list, token_out_type=tf.int64, lower_case_nfd_strip_accents=do_lower_case\n            )\n        else:\n            lookup_table = tf.lookup.StaticVocabularyTable(\n                tf.lookup.KeyValueTensorInitializer(\n                    keys=vocab_list,\n                    key_dtype=tf.string,\n                    values=tf.range(tf.size(vocab_list, out_type=tf.int64), dtype=tf.int64),\n                    value_dtype=tf.int64,\n                ),\n                num_oov_buckets=1,\n            )\n            self.tf_tokenizer = BertTokenizerLayer(lookup_table, token_out_type=tf.int64, lower_case=do_lower_case)\n\n        self.use_fast_bert_tokenizer = use_fast_bert_tokenizer\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/models/bert/tokenization_bert_tf.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/models/bert/tokenization_bert_tf.py",
 "old": "        return self.tf_tokenizer.tokenize(texts)\n",
 "new": "        tokens = self.tf_tokenizer.tokenize(texts)\n        # BertTokenizer returns [batch, words, wordpieces], FastBertTokenizer already returns [batch, wordpieces]\n        return tokens.merge_dims(1, -1)\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/models/bert/tokenization_bert_tf.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/models/bert/tokenization_bert_tf.py",
 "old": "            \"pad_token_id\": self.pad_token_id,\n        }",
 "new": "            \"pad_token_id\": self.pad_token_id,\n            \"use_fast_bert_tokenizer\": self.use_fast_bert_tokenizer,\n        }"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/models/bert/tokenization_bert_tf.py (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed && RUN_SLOW=1 python -m pytest tests/models/bert/test_tokenization_bert_tf.py -q 2>&1 | grep -E \"^E  |^>|FAILED|passed|failed|^tests.*Error\" | head -40; for t in \"black --check\" \"isort --check-only\" flake8; do python -m $t src/transformers/models/bert/tokenization_bert_tf.py tests/models/bert/test_tokenization_bert_tf.py; done",
 "timeout_s": 1500
}
~~~

**Result 13**

~~~
exit code 1, 119.8s
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
>           resolved_file = hf_hub_download(
        """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
                raise ValueError("Force download failed due to the above error.") from head_call_error
>           raise LocalEntryNotFoundError(
E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to False.
>           model = ModelToSave(tokenizer=tf_tokenizer)
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
>           raise EnvironmentError(
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-bert-tf-only is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
>               self.assertTrue(tf.reduce_all(out[key] == loaded_out[key]))
E               KeyError: 'input_ids'
tests/models/bert/test_tokenization_bert_tf.py:117: KeyError
>               self.assertEqual(any("Fast" in op for op in get_op_types(layer)), uses_fast_ops)
E               AssertionError: True != False
tests/models/bert/test_tokenization_bert_tf.py:103: AssertionError
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_model
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_tokenizer
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_use_fast_bert_tokenizer
3 failed, 5 passed, 9 warnings in 100.06s (0:01:40)
All done! ✨ 🍰 ✨
2 files would be left unchanged.
/usr/local/bin/python: No module named isort
/usr/local/bin/python: No module named flake8

~~~

**Assistant**

~~~
Equivalence passes. Two of my new tests still fail, so I'm checking whether the source or the tests are at fault, starting with which "Fast" op remains in the graph.
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed && cat > /tmp/chk.py <<'E'\nimport tensorflow as tf, tempfile\nfrom transformers import TFBertTokenizer\nfor fast in (True, False):\n    t = TFBertTokenizer.from_pretrained(\"bert-base-uncased\", use_fast_bert_tokenizer=fast)\n    f = tf.function(t).get_concrete_function(tf.TensorSpec([None], tf.string))\n    g = f.graph.as_graph_def()\n    print(\"OPS\", fast, sorted({n.op for n in list(g.node)+[n for x in g.library.function for n in x.node_def]}))\n    i = tf.keras.Input(shape=(), dtype=tf.string)\n    m = tf.keras.Model(i, t(i))\n    d = tempfile.mkdtemp()\n    tf.saved_model.save(m, d)\n    l = tf.saved_model.load(d)\n    print(\"SIG\", l.signatures[\"serving_default\"].structured_outputs)\n    print(\"CALL\", {k: v.shape for k, v in l(tf.constant([\"hello there\"])).items()})\nE\npython /tmp/chk.py 2>&1 | grep -E \"^(OPS|SIG|CALL)|Error\"; grep -n \"WordpieceTokenizeWithOffsets\\|Fast\" $(python -c 'import importlib.util as u;print(u.find_spec(\"tensorflow_text\").submodule_search_locations[0])')/python/ops/{wordpiece_tokenizer,bert_tokenizer,normalize_ops,pad_model_inputs_ops}.py",
 "timeout_s": 600
}
~~~

**Result 14**

~~~
exit code 0, 139.5s
OPS True ['AddV2', 'All', 'Assert', 'CaseFoldUTF8', 'Cast', 'ConcatV2', 'Const', 'Equal', 'ExpandDims', 'FastBertNormalize', 'FastWordpieceTokenizeWithOffsets', 'Fill', 'GatherV2', 'Identity', 'If', 'Max', 'Maximum', 'Minimum', 'Mul', 'NoOp', 'Pack', 'Placeholder', 'RaggedGather', 'RaggedRange', 'RaggedTensorToTensor', 'Range', 'Reshape', 'Shape', 'StridedSlice', 'Sub', 'Tile', 'Transpose']
SIG {'tf_bert_tokenizer_2': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer_2'), 'tf_bert_tokenizer_1': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer_1'), 'tf_bert_tokenizer': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer')}
CALL {'input_ids': TensorShape([1, 4]), 'token_type_ids': TensorShape([1, 4]), 'attention_mask': TensorShape([1, 4])}
OPS False ['AddV2', 'All', 'Assert', 'CaseFoldUTF8', 'Cast', 'ConcatV2', 'Const', 'Equal', 'ExpandDims', 'Fill', 'GatherV2', 'Identity', 'If', 'LessEqual', 'LookupTableFindV2', 'LookupTableSizeV2', 'Max', 'Maximum', 'Minimum', 'Mul', 'NoOp', 'NormalizeUTF8', 'NotEqual', 'Pack', 'Placeholder', 'RaggedGather', 'RaggedRange', 'RaggedTensorToTensor', 'Range', 'RegexSplitWithOffsets', 'Reshape', 'SelectV2', 'Shape', 'StaticRegexReplace', 'StridedSlice', 'StringToHashBucketFast', 'Sub', 'Tile', 'Transpose', 'WordpieceTokenizeWithOffsets']
SIG {'tf_bert_tokenizer_1': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer_1'), 'tf_bert_tokenizer_1_2': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer_1_2'), 'tf_bert_tokenizer_1_1': TensorSpec(shape=(None, None), dtype=tf.int64, name='tf_bert_tokenizer_1_1')}
CALL {'input_ids': TensorShape([1, 4]), 'attention_mask': TensorShape([1, 4]), 'token_type_ids': TensorShape([1, 4])}
/usr/local/lib/python3.10/site-packages/tensorflow_text/python/ops/wordpiece_tokenizer.py:263:        name, 'WordpieceTokenizeWithOffsets',

~~~

**Solver note**

~~~
The source was fine; both failures were in my tests, which I'll fix now. The leftover match was a core TensorFlow op, and the two unsupported ops are no longer in the graph.


~~~

#### 15. edit

~~~
{
 "path": "/testbed/tests/models/bert/test_tokenization_bert_tf.py",
 "old": "                self.assertEqual(any(\"Fast\" in op for op in get_op_types(layer)), uses_fast_ops)",
 "new": "                op_types = get_op_types(layer)\n                # The operations that TF Serving does not support\n                for op_type in (\"FastBertNormalize\", \"FastWordpieceTokenizeWithOffsets\"):\n                    self.assertEqual(op_type in op_types, uses_fast_ops)"
}
~~~

#### 16. edit

~~~
{
 "path": "/testbed/tests/models/bert/test_tokenization_bert_tf.py",
 "old": "                loaded_out = loaded_model.signatures[\"serving_default\"](test_inputs)",
 "new": "                loaded_out = loaded_model(test_inputs)"
}
~~~

**Result 15**

~~~
Edited /testbed/tests/models/bert/test_tokenization_bert_tf.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && RUN_SLOW=1 python -m pytest tests/models/bert/test_tokenization_bert_tf.py -q 2>&1 | grep -E \"^E  |FAILED|passed|failed\" | head -40; python -m black --check src/transformers/models/bert/tokenization_bert_tf.py tests/models/bert/test_tokenization_bert_tf.py; git status --short; git diff src",
 "timeout_s": 1500
}
~~~

**Result 16**

~~~
Edited /testbed/tests/models/bert/test_tokenization_bert_tf.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
exit code 0, 306.7s
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
                raise ValueError("Force download failed due to the above error.") from head_call_error
E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to False.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-bert-tf-only is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
FAILED tests/models/bert/test_tokenization_bert_tf.py::BertTokenizationTest::test_saved_model
1 failed, 7 passed, 9 warnings in 266.19s (0:04:26)
All done! ✨ 🍰 ✨
2 files would be left unchanged.
 M src/transformers/models/bert/tokenization_bert_tf.py
 M tests/models/bert/test_tokenization_bert_tf.py
diff --git a/src/transformers/models/bert/tokenization_bert_tf.py b/src/transformers/models/bert/tokenization_bert_tf.py
index 477ba37e0..84e82bd59 100644
--- a/src/transformers/models/bert/tokenization_bert_tf.py
+++ b/src/transformers/models/bert/tokenization_bert_tf.py
@@ -3,6 +3,7 @@ from typing import List, Union

 import tensorflow as tf

+from tensorflow_text import BertTokenizer as BertTokenizerLayer
 from tensorflow_text import FastBertTokenizer, ShrinkLongestTrimmer, case_fold_utf8, combine_segments, pad_model_inputs

 from .tokenization_bert import BertTokenizer
@@ -47,6 +48,10 @@ class TFBertTokenizer(tf.keras.layers.Layer):
             Whether to return token_type_ids.
         return_attention_mask (`bool`, *optional*, defaults to `True`):
             Whether to return the attention_mask.
+        use_fast_bert_tokenizer (`bool`, *optional*, defaults to `True`):
+            Whether to tokenize with the `FastBertTokenizer` layer from Tensorflow Text. If set to `False`, the
+            `BertTokenizer` layer from Tensorflow Text is used instead. It is slower, but it can be served by TF
+            Serving, which does not support the operations of `FastBertTokenizer`.
     """

     def __init__(
@@ -62,11 +67,26 @@ class TFBertTokenizer(tf.keras.layers.Layer):
         pad_to_multiple_of: int = None,
         return_token_type_ids: bool = True,
         return_attention_mask: bool = True,
+        use_fast_bert_tokenizer: bool = True,
     ):
         super().__init__()
-        self.tf_tokenizer = FastBertTokenizer(
-            vocab_list, token_out_type=tf.int64, lower_case_nfd_strip_accents=do_lower_case
-        )
+        if use_fast_bert_tokenizer:
+            self.tf_tokenizer = FastBertTokenizer(
+                vocab_list, token_out_type=tf.int64, lower_case_nfd_strip_accents=do_lower_case
+            )
+        else:
+            lookup_table = tf.lookup.StaticVocabularyTable(
+                tf.lookup.KeyValueTensorInitializer(
+                    keys=vocab_list,
+                    key_dtype=tf.string,
+                    values=tf.range(tf.size(vocab_list, out_type=tf.int64), dtype=tf.int64),
+                    value_dtype=tf.int64,
+                ),
+                num_oov_buckets=1,
+            )
+            self.tf_tokenizer = BertTokenizerLayer(lookup_table, token_out_type=tf.int64, lower_case=do_lower_case)
+
+        self.use_fast_bert_tokenizer = use_fast_bert_tokenizer
         self.vocab_list = vocab_list
         self.do_lower_case = do_lower_case
         self.cls_token_id = cls_token_id or vocab_list.index("[CLS]")
@@ -138,7 +158,9 @@ class TFBertTokenizer(tf.keras.layers.Layer):
     def unpaired_tokenize(self, texts):
         if self.do_lower_case:
             texts = case_fold_utf8(texts)
-        return self.tf_tokenizer.tokenize(texts)
+        tokens = self.tf_tokenizer.tokenize(texts)
+        # BertTokenizer returns [batch, words, wordpieces], FastBertTokenizer already returns [batch, wordpieces]
+        return tokens.merge_dims(1, -1)

     def call(
         self,
@@ -219,4 +241,5 @@ class TFBertTokenizer(tf.keras.layers.Layer):
             "cls_token_id": self.cls_token_id,
             "sep_token_id": self.sep_token_id,
             "pad_token_id": self.pad_token_id,
+            "use_fast_bert_tokenizer": self.use_fast_bert_tokenizer,
         }

~~~

**Assistant**

~~~
`TFBertTokenizer` now takes `use_fast_bert_tokenizer` (default `True`, so existing behaviour doesn't change). Setting it to `False` uses TF Text's regular `BertTokenizer` with a lookup table, as the issue proposes:

```python
tf_tokenizer = TFBertTokenizer.from_pretrained("bert-base-uncased", use_fast_bert_tokenizer=False)
```

**The change** (all in `src/transformers/models/bert/tokenization_bert_tf.py`)
- The option works through the constructor, `from_tokenizer` and `from_pretrained`, and it is documented in the docstring.
- It is included in `get_config()`, so a layer rebuilt from its config keeps the choice.
- The regular layer groups wordpieces by word, so its output is flattened to match the fast layer.

**Testing**
- **Same output:** both settings match the Python `BertTokenizer` on the cased and uncased checkpoints. That covers sentence pairs, empty strings, unknown characters, overlong words, padding and truncation.
- **Unsupported ops:** with the option off, `FastBertNormalize` and `FastWordpieceTokenizeWithOffsets` no longer appear in the graph.
- **Saving:** a Keras model wrapping the tokenizer gives the same output after being saved and reloaded, with either setting.
- **Existing slow test:** `test_saved_model` still fails here, as it did before the change, because the config for `hf-internal-testing/tiny-bert-tf-only` isn't cached and there is no network. The other 7 tests in the file pass, including slow ones.

I couldn't try it on TF Serving itself. The regular tokenizer still uses other TF Text ops, such as `CaseFoldUTF8`, `NormalizeUTF8` and `WordpieceTokenizeWithOffsets`, so your TF Serving build needs to support those.
~~~

Session completed.
