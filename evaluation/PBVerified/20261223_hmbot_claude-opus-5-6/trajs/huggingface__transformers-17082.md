# huggingface__transformers-17082

Local evaluation result: resolved.

Submitted patch SHA-256: `56e227e1f99acda03f90d7f2eee9af7eb88ce79a401143eec64d3aa03bdc72bd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls src/transformers/models/deberta* tests/deberta* ; cat src/transformers/models/deberta/tokenization_deberta.py src/transformers/models/deberta/tokenization_deberta_fast.py; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; cat tests/deberta/test_tokenization_deberta.py; grep -rn "token_type_ids" tests/test_tokenization_common.py tests/*/test_tokenization*.py | head -80; grep -n "create_token_type_ids_from_sequences" -A28 src/transformers/models/deberta_v2/tokenization_deberta_v2*.py
~~~

#### 3. bash

~~~
cd /testbed; grep -rln "GPT2Tokenizer\b\|RobertaTokenizer\b\|DebertaTokenizer\b\|DebertaTokenizerFast" src | head -60; grep -n "class RobertaConverter" -B2 -A40 src/transformers/convert_slow_tokenizer.py; grep -n "class Deberta" -A40 src/transformers/convert_slow_tokenizer.py; ls ~/.cache/huggingface 2>/dev/null
~~~

**Result 1**

~~~
exit code 0, 7.5s
d76d2a2af Make sure telemetry arguments are not returned as unused kwargs (#17063)
675e2d166 Remove masked image modeling from BEIT ONNX export (#16980)
4bb1d0ec8 Skip RoFormer ONNX test if rjieba not installed (#16981)
 M src/transformers/utils/hub.py
ls: cannot access 'tests/deberta*': No such file or directory
src/transformers/models/deberta:
__init__.py
__pycache__
configuration_deberta.py
modeling_deberta.py
modeling_tf_deberta.py
tokenization_deberta.py
tokenization_deberta_fast.py

src/transformers/models/deberta_v2:
__init__.py
__pycache__
configuration_deberta_v2.py
modeling_deberta_v2.py
modeling_tf_deberta_v2.py
tokenization_deberta_v2.py
tokenization_deberta_v2_fast.py
# coding=utf-8
# Copyright 2020 Microsoft and the HuggingFace Inc. team.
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
""" Tokenization class for model DeBERTa."""

from typing import List, Optional

from ...tokenization_utils import AddedToken
from ...utils import logging
from ..gpt2.tokenization_gpt2 import GPT2Tokenizer


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "vocab.json", "merges_file": "merges.txt"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "microsoft/deberta-base": "https://huggingface.co/microsoft/deberta-base/resolve/main/vocab.json",
        "microsoft/deberta-large": "https://huggingface.co/microsoft/deberta-large/resolve/main/vocab.json",
        "microsoft/deberta-xlarge": "https://huggingface.co/microsoft/deberta-xlarge/resolve/main/vocab.json",
        "microsoft/deberta-base-mnli": "https://huggingface.co/microsoft/deberta-base-mnli/resolve/main/vocab.json",
        "microsoft/deberta-large-mnli": "https://huggingface.co/microsoft/deberta-large-mnli/resolve/main/vocab.json",
        "microsoft/deberta-xlarge-mnli": "https://huggingface.co/microsoft/deberta-xlarge-mnli/resolve/main/vocab.json",
    },
    "merges_file": {
        "microsoft/deberta-base": "https://huggingface.co/microsoft/deberta-base/resolve/main/merges.txt",
        "microsoft/deberta-large": "https://huggingface.co/microsoft/deberta-large/resolve/main/merges.txt",
        "microsoft/deberta-xlarge": "https://huggingface.co/microsoft/deberta-xlarge/resolve/main/merges.txt",
        "microsoft/deberta-base-mnli": "https://huggingface.co/microsoft/deberta-base-mnli/resolve/main/merges.txt",
        "microsoft/deberta-large-mnli": "https://huggingface.co/microsoft/deberta-large-mnli/resolve/main/merges.txt",
        "microsoft/deberta-xlarge-mnli": "https://huggingface.co/microsoft/deberta-xlarge-mnli/resolve/main/merges.txt",
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "microsoft/deberta-base": 512,
    "microsoft/deberta-large": 512,
    "microsoft/deberta-xlarge": 512,
    "microsoft/deberta-base-mnli": 512,
    "microsoft/deberta-large-mnli": 512,
    "microsoft/deberta-xlarge-mnli": 512,
}

PRETRAINED_INIT_CONFIGURATION = {
    "microsoft/deberta-base": {"do_lower_case": False},
    "microsoft/deberta-large": {"do_lower_case": False},
}


class DebertaTokenizer(GPT2Tokenizer):
    r"""
    Constructs a DeBERTa tokenizer, which runs end-to-end tokenization: punctuation splitting + wordpiece

    Args:
        vocab_file (`str`):
            File containing the vocabulary.
        do_lower_case (`bool`, *optional*, defaults to `True`):
            Whether or not to lowercase the input when tokenizing.
        unk_token (`str`, *optional*, defaults to `"[UNK]"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        sep_token (`str`, *optional*, defaults to `"[SEP]"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequence built with special tokens.
        pad_token (`str`, *optional*, defaults to `"[PAD]"`):
            The token used for padding, for example when batching sequences of different lengths.
        cls_token (`str`, *optional*, defaults to `"[CLS]"`):
            The classifier token which is used when doing sequence classification (classification of the whole sequence
            instead of per-token classification). It is the first token of the sequence when built with special tokens.
        mask_token (`str`, *optional*, defaults to `"[MASK]"`):
            The token used for masking values. This is the token used when training this model with masked language
            modeling. This is the token which the model will try to predict.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask", "token_type_ids"]

    def __init__(
        self,
        vocab_file,
        merges_file,
        errors="replace",
        bos_token="[CLS]",
        eos_token="[SEP]",
        sep_token="[SEP]",
        cls_token="[CLS]",
        unk_token="[UNK]",
        pad_token="[PAD]",
        mask_token="[MASK]",
        add_prefix_space=False,
        **kwargs
    ):
        bos_token = AddedToken(bos_token, lstrip=False, rstrip=False) if isinstance(bos_token, str) else bos_token
        eos_token = AddedToken(eos_token, lstrip=False, rstrip=False) if isinstance(eos_token, str) else eos_tok
...[3866 characters omitted]...
sequence |
        ```

        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
        """
        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]

    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
        add_prefix_space = kwargs.pop("add_prefix_space", self.add_prefix_space)
        if (is_split_into_words or add_prefix_space) and (len(text) > 0 and not text[0].isspace()):
            text = " " + text
        return (text, kwargs)
# coding=utf-8
# Copyright 2020 Microsoft and the HuggingFace Inc. team.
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
""" Fast Tokenization class for model DeBERTa."""

from typing import List, Optional

from ...tokenization_utils_base import AddedToken
from ...utils import logging
from ..gpt2.tokenization_gpt2_fast import GPT2TokenizerFast
from .tokenization_deberta import DebertaTokenizer


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "vocab.json", "merges_file": "merges.txt", "tokenizer_file": "tokenizer.json"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "microsoft/deberta-base": "https://huggingface.co/microsoft/deberta-base/resolve/main/vocab.json",
        "microsoft/deberta-large": "https://huggingface.co/microsoft/deberta-large/resolve/main/vocab.json",
        "microsoft/deberta-xlarge": "https://huggingface.co/microsoft/deberta-xlarge/resolve/main/vocab.json",
        "microsoft/deberta-base-mnli": "https://huggingface.co/microsoft/deberta-base-mnli/resolve/main/vocab.json",
        "microsoft/deberta-large-mnli": "https://huggingface.co/microsoft/deberta-large-mnli/resolve/main/vocab.json",
        "microsoft/deberta-xlarge-mnli": "https://huggingface.co/microsoft/deberta-xlarge-mnli/resolve/main/vocab.json",
    },
    "merges_file": {
        "microsoft/deberta-base": "https://huggingface.co/microsoft/deberta-base/resolve/main/merges.txt",
        "microsoft/deberta-large": "https://huggingface.co/microsoft/deberta-large/resolve/main/merges.txt",
        "microsoft/deberta-xlarge": "https://huggingface.co/microsoft/deberta-xlarge/resolve/main/merges.txt",
        "microsoft/deberta-base-mnli": "https://huggingface.co/microsoft/deberta-base-mnli/resolve/main/merges.txt",
        "microsoft/deberta-large-mnli": "https://huggingface.co/microsoft/deberta-large-mnli/resolve/main/merges.txt",
        "microsoft/deberta-xlarge-mnli": "https://huggingface.co/microsoft/deberta-xlarge-mnli/resolve/main/merges.txt",
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "microsoft/deberta-base": 512,
    "microsoft/deberta-large": 512,
    "microsoft/deberta-xlarge": 512,
    "microsoft/deberta-base-mnli": 512,
    "microsoft/deberta-large-mnli": 512,
    "microsoft/deberta-xlarge-mnli": 512,
}

PRETRAINED_INIT_CONFIGURATION = {
    "microsoft/deberta-base": {"do_lower_case": False},
    "microsoft/deberta-large": {"do_lower_case": False},
}


class DebertaTokenizerFast(GPT2TokenizerFast):
    """
    Constructs a "fast" DeBERTa tokenizer, which runs end-to-end tokenization: punctuation splitting + wordpiece. It is
    backed by HuggingFace's *tokenizers* library.

    Args:
        vocab_file (`str`):
            File containing the vocabulary.
        do_lower_case (`bool`, *optional*, defaults to `True`):
            Whether or not to lowercase the input when tokenizing.
        unk_token (`str`, *optional*, defaults to `"[UNK]"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        sep_token (`str`, *optional*, defaults to `"[SEP]"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequence built with special tokens.
        pad_token (`str`, *optional*, defaults to `"[PAD]"`):
            The token used for padding, for example when batching sequences of different lengths.
        cls_token (`str`, *optional*, defaults to `"[CLS]"`):
            The classifier token which is used when doing sequence classification (classification of the whole sequence
            instead of per-token classification). It is the first token of the sequence when built with special tokens.
        mask_token (`str`, *optional*, defaults to `"[MASK]"`):
            The token used for masking values. This is the token used when training this model with masked language
            modeling. This is the token which the model will try to predict.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask", "token_type_ids"]
    slow_tokenizer_class = DebertaTokenizer

    def __init__(
        self,
        vocab_file=None,
        merges_file=None,
        tokenizer_file=None,
        errors="replace",
        bos_token="[CLS]",
        eos_token="[SEP]",
        sep_token="[SEP]",
        cls_token="[CLS]",
        unk_token="[UNK]",
        pad_token="[PAD]",
        mask_token="[MASK]",
        add_prefix_space=False,
        **kwargs
    ):

        super().__init__(
            vocab_file,
            merges_file,
            tokenizer_file=tokenizer_file,
            errors=errors,
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

    @property
    def mask_token(self) -> str:
        """
        `str`: Mask token, to use when training a model with masked-language modeling. Log an error if used while not
        having been set.

        Deberta tokenizer has a special mask token to be used in the fill-mask pipeline. The mask token will greedily
        comprise the space before the *[MASK]*.
        """
        if self._mask_token is None and self.verbose:
            logger.error("Using mask_token, but it is not set yet.")
            return None
        return str(self._mask_token)

    @mask_token.setter
    def mask_token(self, value):
        """
        Overriding the default behavior of the mask token to have it eat the space before it.
        """
        # Mask token behave like a normal word, i.e. include the space before it
        # So we set lstrip to True
        value = AddedToken(value, lstrip=True, rstrip=False) if isinstance(value, str) else value
        self._mask_token = value

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A DeBERTa sequence has the following format:

        - single sequence: [CLS] X [SEP]
        - pair of sequences: [CLS] A [SEP] B [SEP]

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        if token_ids_1 is None:
            return [self.cls_token_id] + token_ids_0 + [self.sep_token_id]
        cls = [self.cls_token_id]
        sep = [self.sep_token_id]
        return cls + token_ids_0 + sep + token_ids_1 + sep

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A DeBERTa
        sequence pair mask has the following format:

        ```
        0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
        | first sequence    | second sequence |
        ```

        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
        """
        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 1.3s
cat: tests/deberta/test_tokenization_deberta.py: No such file or directory
tests/test_tokenization_common.py:902:                    and "token_type_ids" in tokenizer.model_input_names
tests/test_tokenization_common.py:907:                    sequences, mask = information["input_ids"], information["token_type_ids"]
tests/test_tokenization_common.py:910:    def test_token_type_ids(self):
tests/test_tokenization_common.py:920:                output = tokenizer(seq_0, return_token_type_ids=True)
tests/test_tokenization_common.py:921:                self.assertIn(0, output["token_type_ids"])
tests/test_tokenization_common.py:1788:                if "token_type_ids" in tokenizer.model_input_names:
tests/test_tokenization_common.py:1789:                    token_type_ids = encoded_sequence["token_type_ids"]
tests/test_tokenization_common.py:1790:                    left_padded_token_type_ids = left_padded_sequence["token_type_ids"]
tests/test_tokenization_common.py:1791:                    right_padded_token_type_ids = right_padded_sequence["token_type_ids"]
tests/test_tokenization_common.py:1794:                        token_type_ids + [token_type_padding_idx] * padding_size, right_padded_token_type_ids
tests/test_tokenization_common.py:1797:                        [token_type_padding_idx] * padding_size + token_type_ids, left_padded_token_type_ids
tests/test_tokenization_common.py:2701:                for key in filter(lambda x: x in ["input_ids", "token_type_ids", "attention_mask"], input_p.keys()):
tests/test_tokenization_common.py:2707:                for key in filter(lambda x: x in ["input_ids", "token_type_ids", "attention_mask"], input_p.keys()):
tests/test_tokenization_common.py:2714:                for key in filter(lambda x: x in ["input_ids", "token_type_ids", "attention_mask"], input_p.keys()):
tests/test_tokenization_common.py:2725:                for key in filter(lambda x: x in ["input_ids", "token_type_ids", "attention_mask"], input_p.keys()):
tests/test_tokenization_common.py:2930:                    # "return_token_type_ids": True,  # Use the defaults for each tokenizers
tests/test_tokenization_common.py:2939:                    # "return_token_type_ids": True,  # Use the defaults for each tokenizers
tests/test_tokenization_common.py:2984:    def test_create_token_type_ids(self):
tests/test_tokenization_common.py:2997:                output_r = tokenizer_r.create_token_type_ids_from_sequences(input_simple)
tests/test_tokenization_common.py:2998:                output_p = tokenizer_p.create_token_type_ids_from_sequences(input_simple)
tests/test_tokenization_common.py:3002:                output_r = tokenizer_r.create_token_type_ids_from_sequences(input_simple, input_pair)
tests/test_tokenization_common.py:3003:                output_p = tokenizer_p.create_token_type_ids_from_sequences(input_simple, input_pair)
tests/test_tokenization_common.py:3399:                if "token_type_ids" in tokens_r:
tests/test_tokenization_common.py:3400:                    self.assertEqual(sum(tokens_r["token_type_ids"]), sum(tokens_p["token_type_ids"]))
src/transformers/models/deberta_v2/tokenization_deberta_v2.py:229:    def create_token_type_ids_from_sequences(self, token_ids_0, token_ids_1=None):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-230-        """
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-231-        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A DeBERTa
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-232-        sequence pair mask has the following format:
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-233-
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-234-        ```
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-235-        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-236-        | first sequence    | second sequence |
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-237-        ```
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-238-
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-239-        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-240-
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-241-        Args:
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-242-            token_ids_0 (`List[int]`):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-243-                List of IDs.
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-244-            token_ids_1 (`List[int]`, *optional*):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-245-                Optional second list of IDs for sequence pairs.
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-246-
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-247-        Returns:
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-248-            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-249-        """
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-250-        sep = [self.sep_token_id]
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-251-        cls = [self.cls_token_id]
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-252-        if token_ids_1 is None:
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-253-            return len(cls + token_ids_0 + sep) * [0]
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-254-        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-255-
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-256-    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py-257-        add_prefix_space = kwargs.pop("add_prefix_space", False)
--
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py:199:    def create_token_type_ids_from_sequences(self, token_ids_0, token_ids_1=None):
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-200-        """
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-201-        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A DeBERTa
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-202-        sequence pair mask has the following format:
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-203-
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-204-        ```
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-205-        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-206-        | first sequence    | second sequence |
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-207-        ```
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-208-
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-209-        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-210-
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-211-        Args:
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-212-            token_ids_0 (`List[int]`):
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-213-                List of IDs.
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-214-            token_ids_1 (`List[int]`, *optional*):
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-215-                Optional second list of IDs for sequence pairs.
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-216-
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-217-        Returns:
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-218-            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-219-        """
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-220-        sep = [self.sep_token_id]
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-221-        cls = [self.cls_token_id]
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-222-        if token_ids_1 is None:
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-223-            return len(cls + token_ids_0 + sep) * [0]
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-224-        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-225-
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-226-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py-227-        if not self.can_save_slow_tokenizer:

~~~

**Result 3**

~~~
exit code 0, 2.6s
src/transformers/models/mbart/tokenization_mbart.py
src/transformers/models/layoutxlm/tokenization_layoutxlm_fast.py
src/transformers/models/layoutxlm/tokenization_layoutxlm.py
src/transformers/models/ibert/modeling_ibert.py
src/transformers/models/mluke/convert_mluke_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/mluke/tokenization_mluke.py
src/transformers/models/plbart/tokenization_plbart.py
src/transformers/models/encoder_decoder/modeling_flax_encoder_decoder.py
src/transformers/models/roberta/tokenization_roberta.py
src/transformers/models/roberta/modeling_flax_roberta.py
src/transformers/models/roberta/modeling_tf_roberta.py
src/transformers/models/roberta/__init__.py
src/transformers/models/roberta/modeling_roberta.py
src/transformers/models/roberta/tokenization_roberta_fast.py
src/transformers/models/roberta/__pycache__/__init__.cpython-310.pyc
src/transformers/models/gpt2/modeling_gpt2.py
src/transformers/models/gpt2/modeling_tf_gpt2.py
src/transformers/models/gpt2/tokenization_gpt2_fast.py
src/transformers/models/gpt2/__init__.py
src/transformers/models/gpt2/tokenization_gpt2.py
src/transformers/models/gpt2/modeling_flax_gpt2.py
src/transformers/models/gpt2/__pycache__/tokenization_gpt2_fast.cpython-310.pyc
src/transformers/models/gpt2/__pycache__/__init__.cpython-310.pyc
src/transformers/models/gpt2/__pycache__/tokenization_gpt2.cpython-310.pyc
src/transformers/models/xlm_roberta/__init__.py
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py
src/transformers/models/xlm_roberta/tokenization_xlm_roberta_fast.py
src/transformers/models/trocr/processing_trocr.py
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py
src/transformers/models/vision_encoder_decoder/convert_trocr_unilm_to_pytorch.py
src/transformers/models/deberta/__init__.py
src/transformers/models/deberta/tokenization_deberta.py
src/transformers/models/deberta/modeling_tf_deberta.py
src/transformers/models/deberta/modeling_deberta.py
src/transformers/models/deberta/tokenization_deberta_fast.py
src/transformers/models/deberta/__pycache__/tokenization_deberta_fast.cpython-310.pyc
src/transformers/models/deberta/__pycache__/__init__.cpython-310.pyc
src/transformers/models/deberta/__pycache__/tokenization_deberta.cpython-310.pyc
src/transformers/models/longformer/tokenization_longformer.py
src/transformers/models/luke/tokenization_luke.py
src/transformers/models/luke/convert_luke_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/gpt_neo/modeling_flax_gpt_neo.py
src/transformers/models/gpt_neo/modeling_gpt_neo.py
src/transformers/models/bort/convert_bort_original_gluonnlp_checkpoint_to_pytorch.py
src/transformers/models/xlm_prophetnet/modeling_xlm_prophetnet.py
src/transformers/models/xlm_prophetnet/tokenization_xlm_prophetnet.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/models/auto/__pycache__/tokenization_auto.cpython-310.pyc
src/transformers/models/xglm/tokenization_xglm_fast.py
src/transformers/models/xglm/tokenization_xglm.py
src/transformers/models/xlm_roberta_xl/modeling_xlm_roberta_xl.py
src/transformers/models/blenderbot/tokenization_blenderbot.py
src/transformers/models/camembert/tokenization_camembert.py
src/transformers/models/camembert/tokenization_camembert_fast.py
src/transformers/models/gptj/modeling_gptj.py
src/transformers/models/bartpho/tokenization_bartpho.py
src/transformers/models/data2vec/modeling_data2vec_text.py
src/transformers/utils/dummy_tokenizers_objects.py
src/transformers/utils/dummy_sentencepiece_objects.py
319-
320-
321:class RobertaConverter(Converter):
322-    def converted(self) -> Tokenizer:
323-        ot = self.original_tokenizer
324-        vocab = ot.encoder
325-        merges = list(ot.bpe_ranks.keys())
326-
327-        tokenizer = Tokenizer(
328-            BPE(
329-                vocab=vocab,
330-                merges=merges,
331-                dropout=None,
332-                continuing_subword_prefix="",
333-                end_of_word_suffix="",
334-                fuse_unk=False,
335-            )
336-        )
337-
338-        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
339-        tokenizer.decoder = decoders.ByteLevel()
340-        tokenizer.post_processor = processors.RobertaProcessing(
341-            sep=(ot.sep_token, ot.sep_token_id),
342-            cls=(ot.cls_token, ot.cls_token_id),
343-            add_prefix_space=ot.add_prefix_space,
344-            trim_offsets=True,  # True by default on Roberta (historical)
345-        )
346-
347-        return tokenizer
348-
349-
350-class RoFormerConverter(Converter):
351-    def converted(self) -> Tokenizer:
352-        from .models.roformer.tokenization_utils import JiebaPreTokenizer
353-
354-        vocab = self.original_tokenizer.vocab
355-        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))
356-
357-        strip_accents = False
358-        do_lower_case = False
359-        if hasattr(self.original_tokenizer, "basic_tokenizer"):
360-            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
361-            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case
389:class DebertaConverter(Converter):
390-    def converted(self) -> Tokenizer:
391-        ot = self.original_tokenizer
392-        vocab = ot.encoder
393-        merges = list(ot.bpe_ranks.keys())
394-
395-        tokenizer = Tokenizer(
396-            BPE(
397-                vocab=vocab,
398-                merges=merges,
399-                dropout=None,
400-                continuing_subword_prefix="",
401-                end_of_word_suffix="",
402-                fuse_unk=False,
403-            )
404-        )
405-
406-        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
407-        tokenizer.decoder = decoders.ByteLevel()
408-        tokenizer.post_processor = processors.TemplateProcessing(
409-            single="[CLS]:0 $A:0 [SEP]:0",
410-            pair="[CLS]:0 $A:0 [SEP]:0 $B:0 [SEP]:0",
411-            special_tokens=[
412-                ("[CLS]", self.original_tokenizer.convert_tokens_to_ids("[CLS]")),
413-                ("[SEP]", self.original_tokenizer.convert_tokens_to_ids("[SEP]")),
414-            ],
415-        )
416-
417-        return tokenizer
418-
419-
420-class SpmConverter(Converter):
421-    def __init__(self, *args):
422-        requires_backends(self, "protobuf")
423-
424-        super().__init__(*args)
425-
426-        from .utils import sentencepiece_model_pb2 as model_pb2
427-
428-        m = model_pb2.ModelProto()
429-        with open(self.original_tokenizer.vocab_file, "rb") as f:
--
583:class DebertaV2Converter(SpmConverter):
584-    def pre_tokenizer(self, replacement, add_prefix_space):
585-        list_pretokenizers = []
586-        if self.original_tokenizer.split_by_punct:
587-            list_pretokenizers.append(pre_tokenizers.Punctuation(behavior="isolated"))
588-        list_pretokenizers.append(pre_tokenizers.Metaspace(replacement=replacement, add_prefix_space=add_prefix_space))
589-        return pre_tokenizers.Sequence(list_pretokenizers)
590-
591-    def normalizer(self, proto):
592-        list_normalizers = []
593-        if self.original_tokenizer.do_lower_case:
594-            list_normalizers.append(normalizers.Lowercase())
595-        list_normalizers.append(normalizers.Strip())
596-
597-        precompiled_charsmap = proto.normalizer_spec.precompiled_charsmap
598-        if precompiled_charsmap:
599-            list_normalizers.append(normalizers.Precompiled(precompiled_charsmap))
600-        list_normalizers.append(normalizers.Replace(Regex(" {2,}"), " "))
601-
602-        return normalizers.Sequence(list_normalizers)
603-
604-    def post_processor(self):
605-        return processors.TemplateProcessing(
606-            single="[CLS]:0 $A:0 [SEP]:0",
607-            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
608-            special_tokens=[
609-                ("[CLS]", self.original_tokenizer.convert_tokens_to_ids("[CLS]")),
610-                ("[SEP]", self.original_tokenizer.convert_tokens_to_ids("[SEP]")),
611-            ],
612-        )
613-
614-
615-class MBartConverter(SpmConverter):
616-    def vocab(self, proto):
617-        vocab = [
618-            ("<s>", 0.0),
619-            ("<pad>", 0.0),
620-            ("</s>", 0.0),
621-            ("<unk>", 0.0),
622-        ]
623-        vocab += [(piece.piece, piece.score) for piece in proto.pieces[3:]]
transformers

~~~

#### 4. bash

~~~
cd /testbed; cat tests/models/deberta/test_tokenization_deberta.py; git log --oneline -5 -- tests/models/deberta tests/deberta; ls ~/.cache/huggingface/* | head; grep -rn "token_type_ids" tests/models/deberta* tests/models/funnel/test_tok* tests/models/bert/test_tok*; grep -rn "microsoft/deberta-\|Deberta.*Tokenizer" tests docs src --include=*.py --include=*.mdx -l; git diff | head -30
~~~

#### 5. bash

~~~
cd /testbed; for f in $(grep -rlE "sep \+ token_ids_1 \+ sep\) \* \[0\]|token_ids_1 \+ (sep|eos)\) \* \[0\]" src templates --include=*.py); do echo "$f: $(grep -h 'model_input_names' $f | tr -d '\n')"; done; grep -n 'pair=' src/transformers/convert_slow_tokenizer.py; grep -n "class.*Converter\|\$B:0" src/transformers/convert_slow_tokenizer.py
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; sed -n 105,215p src/transformers/models/deberta/tokenization_deberta.py; grep -n \"post_processor\\|def __init__\" -A6 src/transformers/models/gpt2/tokenization_gpt2_fast.py; python -m pytest tests/models/deberta/test_tokenization_deberta.py -q 2>&1 | tail -15",
 "timeout_s": 900
}
~~~

**Result 4**

~~~
exit code 0, 7.0s
# coding=utf-8
# Copyright 2019 Hugging Face inc.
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


import json
import os
import unittest

from transformers import DebertaTokenizer, DebertaTokenizerFast
from transformers.models.deberta.tokenization_deberta import VOCAB_FILES_NAMES
from transformers.testing_utils import slow

from ...test_tokenization_common import TokenizerTesterMixin


class DebertaTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = DebertaTokenizer
    test_rust_tokenizer = True
    rust_tokenizer_class = DebertaTokenizerFast

    def setUp(self):
        super().setUp()

        # Adapted from Sennrich et al. 2015 and https://github.com/rsennrich/subword-nmt
        vocab = [
            "l",
            "o",
            "w",
            "e",
            "r",
            "s",
            "t",
            "i",
            "d",
            "n",
            "\u0120",
            "\u0120l",
            "\u0120n",
            "\u0120lo",
            "\u0120low",
            "er",
            "\u0120lowest",
            "\u0120newer",
            "\u0120wider",
            "[UNK]",
        ]
        vocab_tokens = dict(zip(vocab, range(len(vocab))))
        merges = ["#version: 0.2", "\u0120 l", "\u0120l o", "\u0120lo w", "e r", ""]
        self.special_tokens_map = {"unk_token": "[UNK]"}

        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        self.merges_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["merges_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")
        with open(self.merges_file, "w", encoding="utf-8") as fp:
            fp.write("\n".join(merges))

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return self.tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)

    def get_input_output_texts(self, tokenizer):
        input_text = "lower newer"
        output_text = "lower newer"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = self.get_tokenizer()
        text = "lower newer"
        bpe_tokens = ["l", "o", "w", "er", "\u0120", "n", "e", "w", "er"]
        tokens = tokenizer.tokenize(text)
        self.assertListEqual(tokens, bpe_tokens)

        input_tokens = tokens + [tokenizer.unk_token]
        input_bpe_tokens = [0, 1, 2, 15, 10, 9, 3, 2, 15, 19]
        self.assertListEqual(tokenizer.convert_tokens_to_ids(input_tokens), input_bpe_tokens)

    @slow
    def test_sequence_builders(self):
        tokenizer = self.tokenizer_class.from_pretrained("microsoft/deberta-base")

        text = tokenizer.encode("sequence builders", add_special_tokens=False)
        text_2 = tokenizer.encode("multi-sequence build", add_special_tokens=False)

        encoded_text_from_decode = tokenizer.encode(
            "sequence builders", add_special_tokens=True, add_prefix_space=False
        )
        encoded_pair_from_decode = tokenizer.encode(
            "sequence builders", "multi-sequence build", add_special_tokens=True, add_prefix_space=False
        )

        encoded_sentence = tokenizer.build_inputs_with_special_tokens(text)
        encoded_pair = tokenizer.build_inputs_with_special_tokens(text, text_2)

        assert encoded_sentence == encoded_text_from_decode
        assert encoded_pair == encoded_pair_from_decode

    @slow
    def test_tokenizer_integration(self):
        tokenizer_classes = [self.tokenizer_class]
        if self.test_rust_tokenizer:
            tokenizer_classes.append(self.rust_tokenizer_class)

        for tokenizer_class in tokenizer_classes:
            tokenizer = tokenizer_class.from_pretrained("microsoft/deberta-base")

            sequences = [
                "ALBERT: A Lite BERT for Self-supervised Learning of Language Representations",
                "ALBERT incorporates two parameter reduction techniques",
                "The first one is a factorized embedding parameterization. By decomposing the large vocabulary embedding matrix into two small matrices, we separate the size of the hidden layers from the size of vocabulary embedding.",
            ]

            encoding = tokenizer(sequences, padding=True)
            decoded_sequences = [tokenizer.decode(seq, skip_special_tokens=True) for seq in encoding["input_ids"]]

            # fmt: off
            expected_encoding = {
                'input_ids': [
                    [1, 2118, 11126, 565, 35, 83, 25191, 163, 18854, 13, 12156, 12, 16101, 25376, 13807, 9, 22205, 27893, 1635, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
                    [1, 2118, 11126, 565, 24536, 80, 43797, 4878, 7373, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
                    [1, 133, 78, 65, 16, 10, 3724, 1538, 33183, 11303, 43797, 1938, 4, 870, 24165, 29105, 5, 739, 32644, 33183, 11303, 36173, 88, 80, 650, 7821, 45940, 6, 52, 2559, 5, 1836, 9, 5, 7397, 13171, 31, 5, 1836, 9, 32644, 33183, 11303, 4, 2]
                ],
                'token_type_ids': [
                    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
                    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
...[7963 characters omitted]...
35052, 81436, 18, 9367, 16899, 18, 15937, 53, 594, 773, 18, 16287, 30465, 36, 15937, 6, 41139, 38, 36979, 60763, 191, 6, 34132, 99, 6, 50538, 390, 43230, 6, 34132, 2779, 20850, 14, 699, 1072, 1194, 36, 382, 10901, 53, 7, 699, 1072, 2084, 36, 20422, 630, 53, 19, 105, 3049, 1896, 1053, 16899, 1506, 11, 37978, 4243, 7, 1237, 31869, 200, 16566, 654, 6, 35052, 81436, 7, 55630, 13593, 4, 2], [1, 26, 15011, 13, 667, 8, 1053, 18, 23611, 1237, 72356, 12820, 34, 104134, 1209, 35, 13313, 6627, 21, 202, 347, 7, 164, 2399, 11, 46, 4485, 4, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [1, 5, 1232, 2864, 15785, 14951, 105, 5, 8581, 1250, 4, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]], 'token_type_ids': [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]], 'attention_mask': [[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]}  # noqa: E501
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:46:        use_token_type_ids=True,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:72:        self.use_token_type_ids = use_token_type_ids
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:100:        token_type_ids = None
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:101:        if self.use_token_type_ids:
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:102:            token_type_ids = ids_tensor([self.batch_size, self.seq_length], self.type_vocab_size)
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:128:        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:131:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:134:        inputs = {"input_ids": input_ids, "attention_mask": input_mask, "token_type_ids": token_type_ids}
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:144:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:150:            "token_type_ids": token_type_ids,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:156:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:163:            "token_type_ids": token_type_ids,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:170:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:177:            "token_type_ids": token_type_ids,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:183:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:189:            "token_type_ids": token_type_ids,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:201:            token_type_ids,
tests/models/deberta_v2/test_modeling_tf_deberta_v2.py:207:        inputs_dict = {"input_ids": input_ids, "token_type_ids": token_type_ids, "attention_mask": input_mask}
tests/models/deberta_v2/test_modeling_deberta_v2.py:45:        use_token_type_ids=True,
tests/models/deberta_v2/test_modeling_deberta_v2.py:71:        self.use_token_type_ids = use_token_type_ids
tests/models/deberta_v2/test_modeling_deberta_v2.py:99:        token_type_ids = None
tests/models/deberta_v2/test_modeling_deberta_v2.py:100:        if self.use_token_type_ids:
tests/models/deberta_v2/test_modeling_deberta_v2.py:101:            token_type_ids = ids_tensor([self.batch_size, self.seq_length], self.type_vocab_size)
tests/models/deberta_v2/test_modeling_deberta_v2.py:113:        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:137:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:142:        sequence_output = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)[0]
tests/models/deberta_v2/test_modeling_deberta_v2.py:143:        sequence_output = model(input_ids, token_type_ids=token_type_ids)[0]
tests/models/deberta_v2/test_modeling_deberta_v2.py:149:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:154:        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
tests/models/deberta_v2/test_modeling_deberta_v2.py:159:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:165:        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=sequence_labels)
tests/models/deberta_v2/test_modeling_deberta_v2.py:170:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:176:        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
tests/models/deberta_v2/test_modeling_deberta_v2.py:180:        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
tests/models/deberta_v2/test_modeling_deberta_v2.py:188:            token_type_ids=token_type_ids,
tests/models/deberta_v2/test_modeling_deberta_v2.py:200:            token_type_ids,
tests/models/deberta_v2/test_modeling_deberta_v2.py:206:        inputs_dict = {"input_ids": input_ids, "token_type_ids": token_type_ids, "attention_mask": input_mask}
tests/models/funnel/test_tokenization_funnel.py:75:    def test_token_type_ids(self):
tests/models/funnel/test_tokenization_funnel.py:80:            self.assertListEqual(inputs["token_type_ids"], [2] + [0] * sentence_len)
tests/models/funnel/test_tokenization_funnel.py:83:            self.assertListEqual(inputs["token_type_ids"], [2] + [0] * sentence_len + [1] * sentence_len)
tests/models/bert/test_tokenization_bert.py:260:                    return_token_type_ids=False,
tests/models/deberta_v2/test_tokenization_deberta_v2.py
tests/models/deberta_v2/test_modeling_deberta_v2.py
tests/models/deberta/test_tokenization_deberta.py
tests/models/deberta/test_modeling_deberta.py
docs/source/en/model_doc/deberta-v2.mdx
docs/source/en/model_doc/deberta.mdx
src/transformers/models/deberta_v2/__init__.py
src/transformers/models/deberta_v2/tokenization_deberta_v2.py
src/transformers/models/deberta_v2/tokenization_deberta_v2_fast.py
src/transformers/models/deberta_v2/modeling_tf_deberta_v2.py
src/transformers/models/deberta_v2/modeling_deberta_v2.py
src/transformers/models/deberta_v2/configuration_deberta_v2.py
src/transformers/models/deberta/__init__.py
src/transformers/models/deberta/tokenization_deberta.py
src/transformers/models/deberta/configuration_deberta.py
src/transformers/models/deberta/modeling_tf_deberta.py
src/transformers/models/deberta/modeling_deberta.py
src/transformers/models/deberta/tokenization_deberta_fast.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/utils/dummy_tokenizers_objects.py
src/transformers/utils/dummy_sentencepiece_objects.py
src/transformers/__init__.py
src/transformers/convert_slow_tokenizer.py
diff --git a/src/transformers/utils/hub.py b/src/transformers/utils/hub.py
index 7386fe34f..194c17fa7 100644
--- a/src/transformers/utils/hub.py
+++ b/src/transformers/utils/hub.py
@@ -582,7 +582,7 @@ def get_from_cache(
         with temp_file_manager() as temp_file:
             logger.info(f"{url} not found in cache or force_download set to True, downloading to {temp_file.name}")

-            http_get(url_to_download, temp_file, proxies=proxies, resume_size=resume_size, headers=headers)
+            http_get("https://huggingface.co" + url_to_download, temp_file, proxies=proxies, resume_size=resume_size, headers=headers)

         logger.info(f"storing {url} in cache at {cache_path}")
         os.replace(temp_file.name, cache_path)

~~~

**Result 5**

~~~
exit code 0, 6.3s
src/transformers/models/mbart/tokenization_mbart_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/mbart/tokenization_mbart.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/byt5/tokenization_byt5.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/t5/tokenization_t5.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/t5/tokenization_t5_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/bertweet/tokenization_bertweet.py:
src/transformers/models/layoutxlm/tokenization_layoutxlm_fast.py:     model_input_names = ["input_ids", "attention_mask"]            return_attention_mask = "attention_mask" in self.model_input_names        required_input = encoded_inputs[self.model_input_names[0]]                encoded_inputs[self.model_input_names[0]] = required_input + [self.pad_token_id] * difference                encoded_inputs[self.model_input_names[0]] = [self.pad_token_id] * difference + required_input
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:     model_input_names = ["input_ids", "attention_mask"]            return_token_type_ids = "token_type_ids" in self.model_input_names            return_attention_mask = "attention_mask" in self.model_input_names            return_attention_mask = "attention_mask" in self.model_input_names        required_input = encoded_inputs[self.model_input_names[0]]                encoded_inputs[self.model_input_names[0]] = required_input + [self.pad_token_id] * difference                encoded_inputs[self.model_input_names[0]] = [self.pad_token_id] * difference + required_input
src/transformers/models/barthez/tokenization_barthez_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/barthez/tokenization_barthez.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/mluke/tokenization_mluke.py:               if *"token_type_ids"* is in `self.model_input_names`).              `return_attention_mask=True` or if *"attention_mask"* is in `self.model_input_names`).              `return_token_type_ids=True` or if *"entity_token_type_ids"* is in `self.model_input_names`).              (when `return_attention_mask=True` or if *"entity_attention_mask"* is in `self.model_input_names`).    model_input_names = ["input_ids", "attention_mask"]            return_token_type_ids = "token_type_ids" in self.model_input_names            return_attention_mask = "attention_mask" in self.model_input_names        if self.model_input_names[0] not in encoded_inputs:                f"that includes {self.model_input_names[0]}, but you provided {list(encoded_inputs.keys())}"        required_input = encoded_inputs[self.model_input_names[0]]        required_input = encoded_inputs[self.model_input_names[0]]            return_attention_mask = "attention_mask" in self.model_input_names
src/transformers/models/tapex/tokenization_tapex.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/plbart/tokenization_plbart.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/roberta/tokenization_roberta.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/roberta/tokenization_roberta_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/xlm_roberta/tokenization_xlm_roberta_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/deberta/tokenization_deberta.py:     model_input_names = ["input_ids", "attention_mask", "token_type_ids"]
src/transformers/models/deberta/tokenization_deberta_fast.py:     model_input_names = ["input_ids", "attention_mask", "token_type_ids"]
src/transformers/models/blenderbot_small/tokenization_blenderbot_small_fast.py:
src/transformers/models/mpnet/tokenization_mpnet_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/mpnet/tokenization_mpnet.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/xlm_prophetnet/tokenization_xlm_prophetnet.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/phobert/tokenization_phobert.py:
src/transformers/models/camembert/tokenization_camembert.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/camembert/tokenization_camembert_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/bart/tokenization_bart_fast.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/bart/tokenization_bart.py:     model_input_names = ["input_ids", "attention_mask"]
src/transformers/models/bartpho/tokenization_bartpho.py:     model_input_names = ["input_ids", "attention_mask"]
templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}/tokenization_{{cookiecutter.lowercase_modelname}}.py:     model_input_names = ["input_ids", "attention_mask"]    model_input_names = ["input_ids", "attention_mask"]
templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}/tokenization_fast_{{cookiecutter.lowercase_modelname}}.py:
101:            pair=f"{cls}:0 $A:0 {sep}:0 $B:1 {sep}:1",
149:            pair=pair,
190:            pair=f"{cls}:2 $A:0 {sep}:0 $B:1 {sep}:1",
229:            pair=f"{cls}:0 $A:0 {sep}:0 {sep}:0 $B:1 {sep}:1",  # MPNet uses two [SEP] tokens
378:            pair=f"{cls}:0 $A:0 {sep}:0 $B:1 {sep}:1",
410:            pair="[CLS]:0 $A:0 [SEP]:0 $B:0 [SEP]:0",
530:            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
546:            pair="<s> $A </s> </s> $B </s>",
575:            pair="<s> $A </s> </s> $B </s>",
607:            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
660:            pair="$A $B </s> en_XX",
689:            pair="en_XX $A $B </s>",
716:            pair="<s> $A </s> </s> $B </s>",
750:            pair="$A:0 <sep>:0 $B:1 <sep>:1 <cls>:2",
783:            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
831:        return processors.TemplateProcessing(single=["$A", eos], pair=["$A", "$B", eos], special_tokens=special_tokens)
844:            pair=["$A", "</s>", "$B", "</s>"],
855:            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
934:            pair=f"{cls}:0 $A:0 {sep}:0 $B:1 {sep}:1",
995:            pair="</s> $A </s> </s> $B",
65:class Converter:
73:class BertConverter(Converter):
112:class SplinterConverter(Converter):
162:class FunnelConverter(Converter):
201:class MPNetConverter(Converter):
240:class OpenAIGPTConverter(Converter):
267:class GPT2Converter(Converter):
290:class HerbertConverter(Converter):
321:class RobertaConverter(Converter):
350:class RoFormerConverter(Converter):
389:class DebertaConverter(Converter):
410:            pair="[CLS]:0 $A:0 [SEP]:0 $B:0 [SEP]:0",
420:class SpmConverter(Converter):
504:class AlbertConverter(SpmConverter):
538:class BarthezConverter(SpmConverter):
554:class CamembertConverter(SpmConverter):
583:class DebertaV2Converter(SpmConverter):
615:class MBartConverter(SpmConverter):
668:class MBart50Converter(SpmConverter):
697:class XLMRobertaConverter(SpmConverter):
724:class XLNetConverter(SpmConverter):
758:class ReformerConverter(SpmConverter):
762:class RemBertConverter(SpmConverter):
791:class BertGenerationConverter(SpmConverter):
795:class PegasusConverter(SpmConverter):
834:class T5Converter(SpmConverter):
851:class BigBirdConverter(SpmConverter):
863:class CLIPConverter(Converter):
906:class LayoutLMv2Converter(Converter):
945:class BlenderbotConverter(Converter):
974:class XGLMConverter(SpmConverter):

~~~

**Result 6**

~~~
exit code 0, 77.9s
        add_prefix_space=False,
        **kwargs
    ):
        bos_token = AddedToken(bos_token, lstrip=False, rstrip=False) if isinstance(bos_token, str) else bos_token
        eos_token = AddedToken(eos_token, lstrip=False, rstrip=False) if isinstance(eos_token, str) else eos_token
        sep_token = AddedToken(sep_token, lstrip=False, rstrip=False) if isinstance(sep_token, str) else sep_token
        cls_token = AddedToken(cls_token, lstrip=False, rstrip=False) if isinstance(cls_token, str) else cls_token
        unk_token = AddedToken(unk_token, lstrip=False, rstrip=False) if isinstance(unk_token, str) else unk_token
        pad_token = AddedToken(pad_token, lstrip=False, rstrip=False) if isinstance(pad_token, str) else pad_token

        # Mask token behave like a normal word, i.e. include the space before it
        mask_token = AddedToken(mask_token, lstrip=True, rstrip=False) if isinstance(mask_token, str) else mask_token

        super().__init__(
            vocab_file=vocab_file,
            merges_file=merges_file,
            errors=errors,
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A DeBERTa sequence has the following format:

        - single sequence: [CLS] X [SEP]
        - pair of sequences: [CLS] A [SEP] B [SEP]

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        if token_ids_1 is None:
            return [self.cls_token_id] + token_ids_0 + [self.sep_token_id]
        cls = [self.cls_token_id]
        sep = [self.sep_token_id]
        return cls + token_ids_0 + sep + token_ids_1 + sep

    def get_special_tokens_mask(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """
        Retrieves sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer `prepare_for_model` or `encode_plus` methods.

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

        if token_ids_1 is None:
            return [1] + ([0] * len(token_ids_0)) + [1]
        return [1] + ([0] * len(token_ids_0)) + [1] + ([0] * len(token_ids_1)) + [1]

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A DeBERTa
        sequence pair mask has the following format:

        ```
        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
        | first sequence    | second sequence |
        ```

        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
        """
        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]

    def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
127:    def __init__(
128-        self,
129-        vocab_file=None,
130-        merges_file=None,
131-        tokenizer_file=None,
132-        unk_token="<|endoftext|>",
133-        bos_token="<|endoftext|>",

  Here is a short example:

  model_inputs = tokenizer(src_texts, ...)
  with tokenizer.as_target_tokenizer():
      labels = tokenizer(tgt_texts, ...)
  model_inputs["labels"] = labels["input_ids"]

  See the documentation of your specific tokenizer for more details on the specific arguments to the tokenizer of choice.
  For a more complete example, see the implementation of `prepare_seq2seq_batch`.

    warnings.warn(formatted_warning, FutureWarning)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
77 passed, 6 skipped, 6 warnings in 42.87s

~~~

**Solver note**

~~~
The DeBERTa bug sits in the slow tokenizer, the fast tokenizer's Python method, and DebertaConverter, unlike RoBERTa-style models, which return no token_type_ids on purpose. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "tests/models/deberta/test_tokenization_deberta.py",
 "old": "    @slow\n    def test_sequence_builders(self):",
 "new": "    def test_token_type_ids(self):\n        tokenizer = self.get_tokenizer()\n        tokd = tokenizer(\"Hello\", \"World\")\n        # [CLS] + 5 characters + [SEP], then 5 characters + [SEP]\n        expected_token_type_ids = [0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1]\n        self.assertListEqual(tokd[\"token_type_ids\"], expected_token_type_ids)\n\n    def test_token_type_ids_slow_and_fast(self):\n        # \"lower\" -> l o w er, \"newer\" -> n e w er\n        for tokenizer in [self.get_tokenizer(), self.get_rust_tokenizer(unk_token=\"[UNK]\")]:\n            with self.subTest(tokenizer.__class__.__name__):\n                pair = [0] * 6 + [1] * 5\n                self.assertListEqual(tokenizer(\"lower\")[\"token_type_ids\"], [0] * 6)\n                self.assertListEqual(tokenizer(\"lower\", \"newer\")[\"token_type_ids\"], pair)\n                self.assertListEqual(tokenizer.encode_plus(\"lower\", \"newer\")[\"token_type_ids\"], pair)\n                self.assertListEqual(tokenizer(\"lower\", \"\")[\"token_type_ids\"], [0] * 6 + [1])\n                self.assertListEqual(\n                    tokenizer(\"lower\", \"newer\", add_special_tokens=False)[\"token_type_ids\"], [0] * 4 + [1] * 4\n                )\n\n                # batch of pairs, padded with token type 0\n                batch = tokenizer([\"lower\", \"low\"], [\"newer\", \"new\"], padding=True)\n                self.assertListEqual(batch[\"token_type_ids\"], [pair, [0] * 5 + [1] * 4 + [0] * 2])\n\n                # truncation keeps the types aligned with the remaining tokens\n                truncated = tokenizer(\"lower\", \"newer\", truncation=\"only_second\", max_length=9)\n                self.assertListEqual(truncated[\"token_type_ids\"], [0] * 6 + [1] * 3)\n\n                self.assertListEqual(tokenizer.create_token_type_ids_from_sequences([5, 6]), [0] * 4)\n                self.assertListEqual(\n                    tokenizer.create_token_type_ids_from_sequences([5, 6], [7, 8, 9]), [0] * 4 + [1] * 4\n                )\n                self.assertListEqual(tokenizer.create_token_type_ids_from_sequences([5, 6], []), [0] * 4 + [1])\n\n    @slow\n    def test_token_type_ids_integration(self):\n        for tokenizer_class in [self.tokenizer_class, self.rust_tokenizer_class]:\n            tokenizer = tokenizer_class.from_pretrained(\"microsoft/deberta-large\")\n            encoding = tokenizer(\"Hello\", \"World\")\n            self.assertListEqual(encoding[\"input_ids\"], [1, 31414, 2, 10988, 2])\n            self.assertListEqual(encoding[\"token_type_ids\"], [0, 0, 0, 1, 1])\n\n    @slow\n    def test_sequence_builders(self):"
}
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/deberta/test_tokenization_deberta.py -q -k token_type_ids 2>&1 | grep -E \"^E  |passed|failed|FAILED\" | head -40",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
Edited tests/models/deberta/test_tokenization_deberta.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 0, 37.8s
E       AssertionError: Lists differ: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0] != [0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1]
E
E       First differing element 7:
E       0
E       1
E
E       - [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
E       ?                       ^  ^  ^  ^  ^  ^
E
E       + [0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1]
E       ?                       ^  ^  ^  ^  ^  ^
E               AssertionError: Lists differ: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0] != [0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1]
E
E               First differing element 6:
E               0
E               1
E
E               - [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
E               ?                    ^  ^  ^  ^  ^
E
E               + [0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1]
E               ?                    ^  ^  ^  ^  ^
FAILED tests/models/deberta/test_tokenization_deberta.py::DebertaTokenizationTest::test_token_type_ids
FAILED tests/models/deberta/test_tokenization_deberta.py::DebertaTokenizationTest::test_token_type_ids_slow_and_fast
2 failed, 1 passed, 1 skipped, 81 deselected, 1 warning in 11.48s

~~~

**Assistant**

~~~
Both fail for the reason given in the issue. Now the source fix.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/models/deberta/tokenization_deberta.py",
 "old": "        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]",
 "new": "        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]"
}
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/models/deberta/tokenization_deberta_fast.py",
 "old": "        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]",
 "new": "        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]"
}
~~~

**Result 9**

~~~
Edited src/transformers/models/deberta/tokenization_deberta.py (1 replacement(s)).
~~~

#### 11. bash

~~~
cd /testbed; grep -n "0 0 0 0 0 0 0" src/transformers/models/deberta/tokenization_deberta*.py
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/convert_slow_tokenizer.py",
 "old": "            pair=\"[CLS]:0 $A:0 [SEP]:0 $B:0 [SEP]:0\",",
 "new": "            pair=\"[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1\","
}
~~~

**Result 10**

~~~
Edited src/transformers/models/deberta/tokenization_deberta_fast.py (1 replacement(s)).
~~~

**Result 11**

~~~
exit code 0, 0.8s
src/transformers/models/deberta/tokenization_deberta.py:193:        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
src/transformers/models/deberta/tokenization_deberta_fast.py:186:        0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

~~~

**Result 12**

~~~
Edited src/transformers/convert_slow_tokenizer.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/models/deberta/tokenization_deberta_fast.py",
 "old": "        0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0\n",
 "new": "        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1\n"
}
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/deberta/test_tokenization_deberta.py tests/models/deberta_v2/test_tokenization_deberta_v2.py -q 2>&1 | grep -E \"^E  |passed|failed|FAILED\" | head -40; python utils/check_copies.py; git diff --stat",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
Edited src/transformers/models/deberta/tokenization_deberta_fast.py (1 replacement(s)).
~~~

**Result 14**

~~~
exit code 0, 137.3s
E               AssertionError: Lists differ: [0, 0, 0, 0, 0, 0, 0, 0] != [0, 0, 0, 0, 1, 1, 1, 1]
E
E               First differing element 4:
E               0
E               1
E
E               - [0, 0, 0, 0, 0, 0, 0, 0]
E               ?              ^  ^  ^  ^
E
E               + [0, 0, 0, 0, 1, 1, 1, 1]
E               ?              ^  ^  ^  ^
FAILED tests/models/deberta/test_tokenization_deberta.py::DebertaTokenizationTest::test_token_type_ids_slow_and_fast
1 failed, 77 passed, 98 skipped, 6 warnings in 57.30s
 src/transformers/convert_slow_tokenizer.py         |  2 +-
 .../models/deberta/tokenization_deberta.py         |  2 +-
 .../models/deberta/tokenization_deberta_fast.py    |  4 +--
 src/transformers/utils/hub.py                      |  2 +-
 tests/models/deberta/test_tokenization_deberta.py  | 42 ++++++++++++++++++++++
 5 files changed, 47 insertions(+), 5 deletions(-)

~~~

**Assistant**

~~~
One failure is left, my `add_special_tokens=False` case. I'll check whether anything supports that expectation.
~~~

#### 15. bash

~~~
cd /testbed; grep -n "create_token_type_ids_from_sequences(ids" -B8 -A4 src/transformers/tokenization_utils_base.py; cat > /tmp/t.py <<'E'
import tempfile,os
from transformers import BertTokenizer,BertTokenizerFast
d=tempfile.mkdtemp();f=os.path.join(d,"vocab.txt");open(f,"w").write("\n".join(["[UNK]","[CLS]","[SEP]","[PAD]","[MASK]","a","b"]))
for c in (BertTokenizer,BertTokenizerFast):
    print(c.__name__, c(f)("a a","b b",add_special_tokens=False)["token_type_ids"])
E
python /tmp/t.py
~~~

**Result 15**

~~~
exit code 0, 5.3s
3009-
3010-        if return_overflowing_tokens:
3011-            encoded_inputs["overflowing_tokens"] = overflowing_tokens
3012-            encoded_inputs["num_truncated_tokens"] = total_len - max_length
3013-
3014-        # Add special tokens
3015-        if add_special_tokens:
3016-            sequence = self.build_inputs_with_special_tokens(ids, pair_ids)
3017:            token_type_ids = self.create_token_type_ids_from_sequences(ids, pair_ids)
3018-        else:
3019-            sequence = ids + pair_ids if pair else ids
3020-            token_type_ids = [0] * len(ids) + ([0] * len(pair_ids) if pair else [])
3021-
BertTokenizer [0, 0, 0, 0]
BertTokenizerFast [0, 0, 1, 1]

~~~

**Solver note**

~~~
The issue doesn't back the claim that this is DeBERTa-specific: with add_special_tokens=False, the shared slow-tokenizer base returns all zeros for every model, BERT included. I'm dropping that test case.


~~~

#### 16. edit

~~~
{
 "path": "tests/models/deberta/test_tokenization_deberta.py",
 "old": "                self.assertListEqual(\n                    tokenizer(\"lower\", \"newer\", add_special_tokens=False)[\"token_type_ids\"], [0] * 4 + [1] * 4\n                )\n\n",
 "new": "\n"
}
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/deberta/test_tokenization_deberta.py -q 2>&1 | grep -E \"^E  |passed|failed|FAILED\"; python -m black --check -l 119 -t py35 tests/models/deberta src/transformers/models/deberta src/transformers/convert_slow_tokenizer.py 2>&1 | tail -3; git diff src/transformers/models src/transformers/convert_slow_tokenizer.py",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
Edited tests/models/deberta/test_tokenization_deberta.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
exit code 0, 75.3s
E               AssertionError: Lists differ: [0, 0, 0, 0, 0, 0] != [0, 0, 0, 0, 0, 0, 1]
E
E               Second list contains 1 additional elements.
E               First extra element 6:
E               1
E
E               - [0, 0, 0, 0, 0, 0]
E               + [0, 0, 0, 0, 0, 0, 1]
E               ?                  +++
FAILED tests/models/deberta/test_tokenization_deberta.py::DebertaTokenizationTest::test_token_type_ids_slow_and_fast
1 failed, 77 passed, 7 skipped, 6 warnings in 47.58s
All done! ✨ 🍰 ✨
11 files would be left unchanged.
diff --git a/src/transformers/convert_slow_tokenizer.py b/src/transformers/convert_slow_tokenizer.py
index 4f41f6b61..6f32a4456 100644
--- a/src/transformers/convert_slow_tokenizer.py
+++ b/src/transformers/convert_slow_tokenizer.py
@@ -407,7 +407,7 @@ class DebertaConverter(Converter):
         tokenizer.decoder = decoders.ByteLevel()
         tokenizer.post_processor = processors.TemplateProcessing(
             single="[CLS]:0 $A:0 [SEP]:0",
-            pair="[CLS]:0 $A:0 [SEP]:0 $B:0 [SEP]:0",
+            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
             special_tokens=[
                 ("[CLS]", self.original_tokenizer.convert_tokens_to_ids("[CLS]")),
                 ("[SEP]", self.original_tokenizer.convert_tokens_to_ids("[SEP]")),
diff --git a/src/transformers/models/deberta/tokenization_deberta.py b/src/transformers/models/deberta/tokenization_deberta.py
index 6bca0ed58..13bb8b481 100644
--- a/src/transformers/models/deberta/tokenization_deberta.py
+++ b/src/transformers/models/deberta/tokenization_deberta.py
@@ -210,7 +210,7 @@ class DebertaTokenizer(GPT2Tokenizer):

         if token_ids_1 is None:
             return len(cls + token_ids_0 + sep) * [0]
-        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]
+        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]

     def prepare_for_tokenization(self, text, is_split_into_words=False, **kwargs):
         add_prefix_space = kwargs.pop("add_prefix_space", self.add_prefix_space)
diff --git a/src/transformers/models/deberta/tokenization_deberta_fast.py b/src/transformers/models/deberta/tokenization_deberta_fast.py
index 74c2e4aca..62deff8b1 100644
--- a/src/transformers/models/deberta/tokenization_deberta_fast.py
+++ b/src/transformers/models/deberta/tokenization_deberta_fast.py
@@ -183,7 +183,7 @@ class DebertaTokenizerFast(GPT2TokenizerFast):
         sequence pair mask has the following format:

         ```
-        0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
+        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
         | first sequence    | second sequence |
         ```

@@ -203,4 +203,4 @@ class DebertaTokenizerFast(GPT2TokenizerFast):

         if token_ids_1 is None:
             return len(cls + token_ids_0 + sep) * [0]
-        return len(cls + token_ids_0 + sep + token_ids_1 + sep) * [0]
+        return len(cls + token_ids_0 + sep) * [0] + len(token_ids_1 + sep) * [1]

~~~

#### 18. bash

~~~
cd /testbed; cat >> /tmp/t.py <<'E'
for c in (BertTokenizer,BertTokenizerFast):
    print(c.__name__, c(f)("a a",""))
E
python /tmp/t.py; grep -n "text_pair else\|if text_pair\|text_pair is not None" src/transformers/tokenization_utils*.py
~~~

**Result 18**

~~~
exit code 0, 7.0s
BertTokenizer [0, 0, 0, 0]
BertTokenizerFast [0, 0, 1, 1]
BertTokenizer {'input_ids': [1, 5, 5, 2, 2], 'token_type_ids': [0, 0, 0, 0, 1], 'attention_mask': [1, 1, 1, 1, 1]}
BertTokenizerFast {'input_ids': [1, 5, 5, 2], 'token_type_ids': [0, 0, 0, 0], 'attention_mask': [1, 1, 1, 1]}
src/transformers/tokenization_utils.py:647:        second_ids = get_input_ids(text_pair) if text_pair is not None else None
src/transformers/tokenization_utils_base.py:2456:        if text_pair is not None and not _is_valid_text_input(text_pair):
src/transformers/tokenization_utils_base.py:2472:            if text_pair is not None and len(text) != len(text_pair):
src/transformers/tokenization_utils_base.py:2476:            batch_text_or_text_pairs = list(zip(text, text_pair)) if text_pair is not None else text
src/transformers/tokenization_utils_fast.py:497:        batched_input = [(text, text_pair)] if text_pair else [text]

~~~

**Solver note**

~~~
An empty second string gets dropped too, since fast tokenizers and BERT both treat it as "no pair"; an empty list of IDs is still caught by the direct method check.


~~~

#### 19. edit

~~~
{
 "path": "tests/models/deberta/test_tokenization_deberta.py",
 "old": "                self.assertListEqual(tokenizer(\"lower\", \"\")[\"token_type_ids\"], [0] * 6 + [1])\n",
 "new": ""
}
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/deberta/test_tokenization_deberta.py -q 2>&1 | grep -E \"^E  |passed|failed|FAILED\"; python -m black --check -l 119 tests/models/deberta 2>&1 | tail -2; rm /tmp/t.py",
 "timeout_s": 900
}
~~~

**Result 19**

~~~
Edited tests/models/deberta/test_tokenization_deberta.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 20**

~~~
exit code 0, 63.8s
78 passed, 7 skipped, 6 warnings in 38.68s
All done! ✨ 🍰 ✨
4 files would be left unchanged.

~~~

**Assistant**

~~~
DeBERTa tokenizers now give the second sequence (and its closing `[SEP]`) token type ID 1, in both the slow and fast versions. The issue's example should therefore return `[0, 0, 0, 1, 1]`. I couldn't run that exact example because `microsoft/deberta-large` has to be downloaded and there's no network here. I added it as a `@slow` test, which was skipped; the same check passes on the small test vocabulary. The DeBERTa tokenizer tests pass (78 passed, 7 skipped).

**The fix**
- **Slow and fast tokenizers:** `create_token_type_ids_from_sequences` in `tokenization_deberta.py` and `tokenization_deberta_fast.py` returned all zeros for pairs. It now follows DeBERTa-v2 and BERT. I also corrected the fast version's docstring, which showed all zeros.
- **Converter:** the pair template of `DebertaConverter` in `convert_slow_tokenizer.py` now marks the second sequence as 1. This is what sets the fast tokenizer's real output, and `AutoTokenizer` picks the fast one by default.

Single sequences still get all zeros. I left RoBERTa-style tokenizers alone: they zero the IDs on purpose and don't return them by default.

**Tests:** the new ones cover pairs, padded batches, truncation and direct method calls for both tokenizers.

**Worth knowing**
- **Saved fast tokenizers:** a DeBERTa `tokenizer.json` saved before this fix has the old template stored in it, so it will keep returning zeros until it is regenerated from the vocab and merges files.
- **Slow/fast differences I didn't change:** these affect other models too, including BERT. With `add_special_tokens=False`, slow tokenizers return all zeros for pairs. Fast tokenizers treat an empty second string as no pair.
- **Existing change in `utils/hub.py`:** this uncommitted edit was there before I started, and I didn't touch it.
~~~

Session completed.
