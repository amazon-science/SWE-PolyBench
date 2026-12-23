# huggingface__transformers-28535

Local evaluation result: resolved.

Submitted patch SHA-256: `638c00c587af481782d972741b07daf7680d579885b893add8fe78e9840199ec`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; cat src/transformers/models/esm/tokenization_esm.py tests/models/esm/test_tokenization_esm.py; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; sed -n 330,620p src/transformers/tokenization_utils.py; grep -rn "def _add_tokens\|def get_vocab_size\|def __len__\|def add_tokens" src/transformers/ --include=*token*.py; git log --oneline -8 -- src/transformers/models/esm/tokenization_esm.py tests/models/esm/test_tokenization_esm.py
~~~

**Result 1**

~~~
exit code 0, 4.2s
 M setup.py
07ae53e6e Fix/speecht5 bug (#28481)
66db33ddc Fix mismatching loading in from_pretrained with/without accelerate (#28414)
002566f39 Improving Training Performance and Scalability Documentation (#28497)
# coding=utf-8
# Copyright 2022 Meta and The HuggingFace Inc. team. All rights reserved.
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
"""Tokenization classes for ESM."""
import os
from typing import List, Optional, Union

from ...tokenization_utils import PreTrainedTokenizer
from ...tokenization_utils_base import AddedToken
from ...utils import logging


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "vocab.txt"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "facebook/esm2_t6_8M_UR50D": "https://huggingface.co/facebook/esm2_t6_8M_UR50D/resolve/main/vocab.txt",
        "facebook/esm2_t12_35M_UR50D": "https://huggingface.co/facebook/esm2_t12_35M_UR50D/resolve/main/vocab.txt",
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "facebook/esm2_t6_8M_UR50D": 1024,
    "facebook/esm2_t12_35M_UR50D": 1024,
}


def load_vocab_file(vocab_file):
    with open(vocab_file, "r") as f:
        lines = f.read().splitlines()
        return [l.strip() for l in lines]


class EsmTokenizer(PreTrainedTokenizer):
    """
    Constructs an ESM tokenizer.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        unk_token="<unk>",
        cls_token="<cls>",
        pad_token="<pad>",
        mask_token="<mask>",
        eos_token="<eos>",
        **kwargs,
    ):
        self.all_tokens = load_vocab_file(vocab_file)
        self._id_to_token = dict(enumerate(self.all_tokens))
        self._token_to_id = {tok: ind for ind, tok in enumerate(self.all_tokens)}
        super().__init__(
            unk_token=unk_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            eos_token=eos_token,
            **kwargs,
        )

        # TODO, all the tokens are added? But they are also part of the vocab... bit strange.
        # none of them are special, but they all need special splitting.

        self.unique_no_split_tokens = self.all_tokens
        self._update_trie(self.unique_no_split_tokens)

    def _convert_id_to_token(self, index: int) -> str:
        return self._id_to_token.get(index, self.unk_token)

    def _convert_token_to_id(self, token: str) -> int:
        return self._token_to_id.get(token, self._token_to_id.get(self.unk_token))

    def _tokenize(self, text, **kwargs):
        return text.split()

    def get_vocab_size(self, with_added_tokens=False):
        return len(self._id_to_token)

    def get_vocab(self):
        return {token: i for i, token in enumerate(self.all_tokens)}

    def token_to_id(self, token: str) -> int:
        return self._token_to_id.get(token, self._token_to_id.get(self.unk_token))

    def id_to_token(self, index: int) -> str:
        return self._id_to_token.get(index, self.unk_token)

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        cls = [self.cls_token_id]
        sep = [self.eos_token_id]  # No sep token in ESM vocabulary
        if token_ids_1 is None:
            if self.eos_token_id is None:
                return cls + token_ids_0
            else:
                return cls + token_ids_0 + sep
        elif self.eos_token_id is None:
            raise ValueError("Cannot tokenize multiple sequences when EOS token is not set!")
        return cls + token_ids_0 + sep + token_ids_1 + sep  # Multiple inputs always have an EOS token

    def get_special_tokens_mask(
        self, token_ids_0: List, token_ids_1: Optional[List] = None, already_has_special_tokens: bool = False
    ) -> List[int]:
        """
        Retrieves sequence ids from a token list that has no special tokens added. This method is called when adding
        special tokens using the tokenizer `prepare_for_model` or `encode_plus` methods.

        Args:
            token_ids_0 (`List[int]`):
                List of ids of the first sequence.
            token_ids_1 (`List[int]`, *optional*):
                List of ids of the second sequence.
            already_has_special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not the token list is already formatted with special tokens for the model.

        Returns:
            A list of integers in the range [0, 1]: 1 for a special token, 0 for a sequence token.
        """
        if already_has_special_tokens:
            if token_ids_1 is not None:
                raise ValueError(
                    "You should not supply a second sequence if the provided sequence of "
                    "ids is already formatted with special tokens for the model."
                )

            return [1 if token in self.all_special_ids else 0 for token in token_ids_0]
        mask = [1] + ([0] * len(token_ids_0)) + [1]
        if token_ids_1 is not None:
            mask += [0] * len(token_ids_1) + [1]
        return mask

    def save_vocabulary(self, save_directory, filename_prefix):
        vocab_file = os.path.join(save_directory, (filename_prefix + "-" if filename_prefix else "") + "vocab.txt")
        with open(vocab_file, "w") as f:
            f.write("\n".join(self.all_tokens))
        return (vocab_file,)

    @property
    def vocab_size(self) -> int:
        return self.get_vocab_size(with_added_tokens=False)

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        return super()._add_tokens(new_tokens, special_tokens=True)
# coding=utf-8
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


import os
import tempfile
import unittest
from typing import List

from transformers.models.esm.tokenization_esm import VOCAB_FILES_NAMES, EsmTokenizer
from transformers.testing_utils import require_tokenizers
from transformers.tokenization_utils import PreTrainedTokenizer
from transformers.tokenization_utils_base import PreTrainedTokenizerBase


@require_tokenizers
class ESMTokenizationTest(unittest.TestCase):
    tokenizer_class = EsmTokenizer

    def setUp(self):
        super().setUp()
        self.tmpdirname = tempfile.mkdtemp()
        vocab_tokens: List[str] = ["<cls>", "<pad>", "<eos>", "<unk>", "L", "A", "G", "V", "S", "E", "R", "T", "I", "D", "P", "K", "Q", "N", "F", "Y", "M", "H", "W", "C", "X", "B", "U", "Z", "O", ".", "-", "<null_1>", "<mask>"]  # fmt: skip
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def get_tokenizers(self, **kwargs) -> List[PreTrainedTokenizerBase]:
        return [self.get_tokenizer(**kwargs)]

    def get_tokenizer(self, **kwargs) -> PreTrainedTokenizer:
        return self.tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)

    def test_tokenizer_single_example(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        tokens = tokenizer.tokenize("LAGVS")
        self.assertListEqual(tokens, ["L", "A", "G", "V", "S"])
        self.assertListEqual(tokenizer.convert_tokens_to_ids(tokens), [4, 5, 6, 7, 8])

    def test_tokenizer_encode_single(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        seq = "LAGVS"
        self.assertListEqual(tokenizer.encode(seq), [0, 4, 5, 6, 7, 8, 2])

    def test_tokenizer_call_no_pad(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        seq_batch = ["LAGVS", "WCB"]
        tokens_batch = tokenizer(seq_batch, padding=False)["input_ids"]

        self.assertListEqual(tokens_batch, [[0, 4, 5, 6, 7, 8, 2], [0, 22, 23, 25, 2]])

    def test_tokenizer_call_pad(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        seq_batch = ["LAGVS", "WCB"]
        tokens_batch = tokenizer(seq_batch, padding=True)["input_ids"]

        self.assertListEqual(tokens_batch, [[0, 4, 5, 6, 7, 8, 2], [0, 22, 23, 25, 2, 1, 1]])

    def test_tokenize_special_tokens(self):
        """Test `tokenize` with special tokens."""
        tokenizers = self.get_tokenizers(fast=True)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                SPECIAL_TOKEN_1 = "<unk>"
                SPECIAL_TOKEN_2 = "<mask>"

                token_1 = tokenizer.tokenize(SPECIAL_TOKEN_1)
                token_2 = tokenizer.tokenize(SPECIAL_TOKEN_2)

                self.assertEqual(len(token_1), 1)
                self.assertEqual(len(token_2), 1)
                self.assertEqual(token_1[0], SPECIAL_TOKEN_1)
                self.assertEqual(token_2[0], SPECIAL_TOKEN_2)
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.4s
        return
    else:
        token_list.insert(insertion_idx, new_token)


@add_end_docstrings(INIT_TOKENIZER_DOCSTRING)
class PreTrainedTokenizer(PreTrainedTokenizerBase):
    """
    Base class for all slow tokenizers.

    Inherits from [`~tokenization_utils_base.PreTrainedTokenizerBase`].

    Handle all the shared methods for tokenization and special tokens as well as methods downloading/caching/loading
    pretrained tokenizers as well as adding tokens to the vocabulary.

    This class also contain the added tokens in a unified way on top of all tokenizers so we don't have to handle the
    specific vocabulary augmentation methods of the various underlying dictionary structures (BPE, sentencepiece...).
    """

    def __init__(self, **kwargs):
        # 1. Init the parent class

        self.tokens_trie = Trie()

        # 2. init `_added_tokens_decoder` if child class did not
        if not hasattr(self, "_added_tokens_decoder"):
            self._added_tokens_decoder: Dict[int, AddedToken] = {}

        # 3. if a `added_tokens_decoder` is passed, we are loading from a saved tokenizer, we overwrite
        self._added_tokens_decoder.update(kwargs.pop("added_tokens_decoder", {}))
        self._added_tokens_encoder: Dict[str, int] = {k.content: v for v, k in self._added_tokens_decoder.items()}

        # 4 init the parent class
        super().__init__(**kwargs)

        # 4. If some of the special tokens are not part of the vocab, we add them, at the end.
        # the order of addition is the same as self.SPECIAL_TOKENS_ATTRIBUTES following `tokenizers`
        self._add_tokens(
            [token for token in self.all_special_tokens_extended if token not in self._added_tokens_encoder],
            special_tokens=True,
        )

        self._decode_use_source_tokenizer = False

    @property
    def is_fast(self) -> bool:
        return False

    @property
    def vocab_size(self) -> int:
        """
        `int`: Size of the base vocabulary (without the added tokens).
        """
        raise NotImplementedError

    @property
    def added_tokens_encoder(self) -> Dict[str, int]:
        """
        Returns the sorted mapping from string to index. The added tokens encoder is cached for performance
        optimisation in `self._added_tokens_encoder` for the slow tokenizers.
        """
        return {k.content: v for v, k in sorted(self._added_tokens_decoder.items(), key=lambda item: item[0])}

    @property
    def added_tokens_decoder(self) -> Dict[int, AddedToken]:
        """
        Returns the added tokens in the vocabulary as a dictionary of index to AddedToken.

        Returns:
            `Dict[str, int]`: The added tokens.
        """
        return dict(sorted(self._added_tokens_decoder.items(), key=lambda item: item[0]))

    @added_tokens_decoder.setter
    def added_tokens_decoder(self, value: Dict[int, Union[AddedToken, str]]) -> Dict[int, AddedToken]:
        # Always raise an error if string because users should define the behavior
        for index, token in value.items():
            if not isinstance(token, (str, AddedToken)) or not isinstance(index, int):
                raise ValueError(
                    f"The provided `added_tokens_decoder` has an element of type {index.__class__, token.__class__}, should be a dict of {int, Union[AddedToken, str]}"
                )

            self._added_tokens_decoder[index] = AddedToken(token) if isinstance(token, str) else token
            self._added_tokens_encoder[str(token)] = index

    def get_added_vocab(self) -> Dict[str, int]:
        """
        Returns the added tokens in the vocabulary as a dictionary of token to index. Results might be different from
        the fast call because for now we always add the tokens even if they are already in the vocabulary. This is
        something we should change.

        Returns:
            `Dict[str, int]`: The added tokens.
        """
        return self._added_tokens_encoder

    def __len__(self):
        """
        Size of the full vocabulary with the added tokens. Counts the `keys` and not the `values` because otherwise if
        there is a hole in the vocab, we will add tokenizers at a wrong index.
        """
        return len(set(self.get_vocab().keys()))

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        """
        Add a list of new tokens to the tokenizer class. If the new tokens are not in the vocabulary, they are added to
        it with indices starting from length of the current vocabulary. Special tokens are sometimes already in the
        vocab which is why they have to be handled specifically.

        Args:
            new_tokens (`List[str]`or `List[tokenizers.AddedToken]`):
                Token(s) to add in vocabulary. A token is counted as added if it's not already in the vocabulary
                (tested by checking if the tokenizer assign the index of the `unk_token` to them). If a token is part
                of the vocabulary then we simply mark this token as an `AddedToken` which allows to control the
                stripping and normalization of this token. This is NOT possible in `tokenizers`.
            special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not the tokens should be added as special tokens.

        Returns:
            `int`: The number of tokens actually added to the vocabulary.

        Examples:

        ```python
        # Let's see how to increase the vocabulary of Bert model and tokenizer
        tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")
        model = BertModel.from_pretrained("bert-base-uncased")

        num_added_toks = tokenizer.add_tokens(["new_tok1", "my_new-tok2"])
        print("We have added", num_added_toks, "tokens")
        # Note: resize_token_embeddings expects to receive the full size of the new vocabulary, i.e. the length of the tokenizer.
        model.resize_token_embeddings(len(tokenizer))
        ```"""
        added_tokens = 0
        if new_tokens is None:
            return added_tokens
        # TODO this is fairly slow to improve!
        current_vocab = self.get_vocab().copy()
        new_idx = len(current_vocab)  # only call this once, len gives the last index + 1
        for token in new_tokens:
            if not isinstance(token, (str, AddedToken)):
                raise TypeError(f"Token {token} is not a string but a {type(token)}.")
            if str(token) == "":
                continue
            if isinstance(token, str):
                if token in self._added_tokens_encoder:
                    continue
                else:
                    # very important for fast and slow equivalence!
                    is_special = token in self.all_special_tokens or special_tokens
                    token = AddedToken(
                        token, rstrip=False, lstrip=False, normalized=not is_special, special=is_special
                    )
            elif special_tokens:
                # doing token.special=True changes the normalization! will fix in rust
                # this is important and the only reason why the AddedTokens in each class are normalized by default
                token.__setstate__({"special": True, "normalized": token.normalized})
            if token in self._added_tokens_decoder:
                continue
            if not token.special and token.normalized and getattr(self, "do_lower_case", False):
                # Normalize if requested
                token.content = token.content.lower()
            if token.content not in current_vocab:
                token_index = new_idx + added_tokens
                current_vocab[token.content] = token_index
                added_tokens += 1
            else:
                token_index = current_vocab[token.content]

            if token.special and str(token) not in self.all_special_tokens:
                self._additional_special_tokens.append(token)
            # the setter automatically updates the reverse map
            self._added_tokens_decoder[token_index] = token
            self._added_tokens_encoder[token.content] = token_index
            if self.verbose:
                logger.info(f"Adding {token} to the vocabulary")

        self._update_trie()
        return added_tokens

    def _update_trie(self, unique_no_split_tokens: Optional[str] = []):
        for token in self._added_tokens_decoder.values():
            if token not in self.tokens_trie._tokens:
                self.tokens_trie.add(token.content)
        for token in unique_no_split_tokens:
            if token not in self.tokens_trie._tokens:
                self.tokens_trie.add(token)

    def num_special_tokens_to_add(self, pair: bool = False) -> int:
        """
        Returns the number of added tokens when encoding a sequence with special tokens.

        <Tip>

        This encodes a dummy input and checks the number of added tokens, and is therefore not efficient. Do not put
        this inside your training loop.

        </Tip>

        Args:
            pair (`bool`, *optional*, defaults to `False`):
                Whether the number of added tokens should be computed in the case of a sequence pair or a single
                sequence.

        Returns:
            `int`: Number of special tokens added to sequences.
        """
        token_ids_0 = []
        token_ids_1 = []
        return len(self.build_inputs_with_special_tokens(token_ids_0, token_ids_1 if pair else None))

    def tokenize(self, text: TextInput, **kwargs) -> List[str]:
        """
        Converts a string into a sequence of tokens, using the tokenizer.

        Split in words for word-based vocabulary or sub-words for sub-word-based vocabularies
        (BPE/SentencePieces/WordPieces). Takes care of added tokens.

        Args:
            text (`str`):
                The sequence to be encoded.
            **kwargs (additional keyword arguments):
                Passed along to the model-specific `prepare_for_tokenization` preprocessing method.

        Returns:
            `List[str]`: The list of tokens.
        """
        split_special_tokens = kwargs.pop("split_special_tokens", self.split_special_tokens)

        text, kwargs = self.prepare_for_tokenization(text, **kwargs)

        if kwargs:
            logger.warning(f"Keyword arguments {kwargs} not recognized.")

        if hasattr(self, "do_lower_case") and self.do_lower_case:
            # convert non-special tokens to lowercase. Might be super slow as well?
            escaped_special_toks = [re.escape(s_tok) for s_tok in (self.all_special_tokens)]
            escaped_special_toks += [
                re.escape(s_tok.content)
                for s_tok in (self._added_tokens_decoder.values())
                if not s_tok.special and s_tok.normalized
            ]
            pattern = r"(" + r"|".join(escaped_special_toks) + r")|" + r"(.+?)"
            text = re.sub(pattern, lambda m: m.groups()[0] or m.groups()[1].lower(), text)

        if split_special_tokens:
            no_split_token = []
            tokens = [text]
        else:
            no_split_token = self._added_tokens_encoder.keys()  # don't split on any of the added tokens
            # "This is something<special_token_1>  else"
            tokens = self.tokens_trie.split(text)

        # ["This is something", "<special_token_1>", "  else"]
        for i, token in enumerate(tokens):
            if token in no_split_token:
                tok_extended = self._added_tokens_decoder.get(self._added_tokens_encoder[token], None)
                left = tokens[i - 1] if i > 0 else None
                right = tokens[i + 1] if i < len(tokens) - 1 else None
                if isinstance(tok_extended, AddedToken):
                    if tok_extended.rstrip and right:
                        # A bit counter-intuitive but we strip the left of the string
                        # since tok_extended.rstrip means the special token is eating all white spaces on its right
                        tokens[i + 1] = right.lstrip()
                    # Strip white spaces on the left
                    if tok_extended.lstrip and left:
                        tokens[i - 1] = left.rstrip()  # Opposite here
                    if tok_extended.single_word and left and left[-1] != " ":
                        tokens[i - 1] += token
                        tokens[i] = ""
                    elif tok_extended.single_word and right and right[0] != " ":
                        tokens[i + 1] = token + tokens[i + 1]
                        tokens[i] = ""
                else:
                    raise ValueError(
                        f"{tok_extended} cannot be tokenized because it was not properly added"
                        f" to the tokenizer. This means that it is not an `AddedToken` but a {type(tok_extended)}"
                    )
        # ["This is something", "<special_token_1>", "else"]
        tokenized_text = []
        for token in tokens:
            # Need to skip eventual empty (fully stripped) tokens
            if not token:
                continue
            if token in no_split_token:
                tokenized_text.append(token)
            else:
                tokenized_text.extend(self._tokenize(token))
        # ["This", " is", " something", "<special_token_1>", "else"]
        return tokenized_text

src/transformers/models/wav2vec2/tokenization_wav2vec2.py:271:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
src/transformers/models/esm/tokenization_esm.py:94:    def get_vocab_size(self, with_added_tokens=False):
src/transformers/models/esm/tokenization_esm.py:161:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
src/transformers/models/gpt_neox_japanese/tokenization_gpt_neox_japanese.py:272:    def __len__(self):
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:181:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
src/transformers/models/gptsan_japanese/tokenization_gptsan_japanese.py:456:    def __len__(self):
src/transformers/tokenization_utils_base.py:974:    def add_tokens(
src/transformers/tokenization_utils_base.py:1023:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
src/transformers/tokenization_utils_base.py:1662:    def __len__(self) -> int:
src/transformers/tokenization_utils_fast.py:247:    def __len__(self) -> int:
src/transformers/tokenization_utils_fast.py:342:    def _add_tokens(self, new_tokens: List[Union[str, AddedToken]], special_tokens=False) -> int:
src/transformers/tokenization_utils.py:426:    def __len__(self):
src/transformers/tokenization_utils.py:433:    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
651408a07 [`Styling`] stylify using ruff (#27144)
2da885377 🚨🚨 🚨🚨 [`Tokenizer`] attemp to fix add_token issues🚨🚨 🚨🚨  (#23909)
898efca72 Fix to removing ESM special tokens (#22870)
06e737fba Tweak ESM tokenizer for Nucleotide Transformer (#22770)
ef28df057 Fix quality due to ruff release
5fda1fbd4 Update ESM checkpoints to point to `facebook/` (#19675)
3b3024da7 TF port of ESM (#19587)
368b649af Rebase ESM PR and update all file formats (#19055)

~~~

#### 3. bash

~~~
cd /testbed; grep -rn -A6 "def get_vocab(self" src/transformers/models --include=tokenization*.py | grep -v _fast.py | grep -v '"""'; sed -n 265,300p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; sed -n 175,205p src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py; grep -rn "with_added_tokens\|\.token_to_id(\|\.id_to_token(" src/transformers --include=*.py | grep -v convert_slow | head -20
~~~

**Result 3**

~~~
exit code 0, 0.3s
src/transformers/models/code_llama/tokenization_code_llama.py:255:    def get_vocab(self):
src/transformers/models/code_llama/tokenization_code_llama.py-257-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/code_llama/tokenization_code_llama.py-258-        vocab.update(self.added_tokens_encoder)
src/transformers/models/code_llama/tokenization_code_llama.py-259-        return vocab
src/transformers/models/code_llama/tokenization_code_llama.py-260-
src/transformers/models/code_llama/tokenization_code_llama.py-261-    def tokenize(self, prefix, suffix=None, suffix_first=False, **kwargs) -> List[int]:
--
src/transformers/models/openai/tokenization_openai.py:303:    def get_vocab(self):
src/transformers/models/openai/tokenization_openai.py-304-        return dict(self.encoder, **self.added_tokens_encoder)
src/transformers/models/openai/tokenization_openai.py-305-
src/transformers/models/openai/tokenization_openai.py-306-    def bpe(self, token):
src/transformers/models/openai/tokenization_openai.py-307-        word = tuple(token[:-1]) + (token[-1] + "</w>",)
src/transformers/models/openai/tokenization_openai.py-308-        if token in self.cache:
src/transformers/models/openai/tokenization_openai.py-309-            return self.cache[token]
--
src/transformers/models/mbart/tokenization_mbart.py:281:    def get_vocab(self):
src/transformers/models/mbart/tokenization_mbart.py-282-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/mbart/tokenization_mbart.py-283-        vocab.update(self.added_tokens_encoder)
src/transformers/models/mbart/tokenization_mbart.py-284-        return vocab
src/transformers/models/mbart/tokenization_mbart.py-285-
src/transformers/models/mbart/tokenization_mbart.py-286-    def _tokenize(self, text: str) -> List[str]:
src/transformers/models/mbart/tokenization_mbart.py-287-        return self.sp_model.encode(text, out_type=str)
--
src/transformers/models/squeezebert/tokenization_squeezebert.py:181:    def get_vocab(self):
src/transformers/models/squeezebert/tokenization_squeezebert.py-182-        return dict(self.vocab, **self.added_tokens_encoder)
src/transformers/models/squeezebert/tokenization_squeezebert.py-183-
src/transformers/models/squeezebert/tokenization_squeezebert.py-184-    def _tokenize(self, text, split_special_tokens=False):
src/transformers/models/squeezebert/tokenization_squeezebert.py-185-        split_tokens = []
src/transformers/models/squeezebert/tokenization_squeezebert.py-186-        if self.do_basic_tokenize:
src/transformers/models/squeezebert/tokenization_squeezebert.py-187-            for token in self.basic_tokenizer.tokenize(
--
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py:354:    def get_vocab(self):
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-355-        vocab = dict(self.encoder).copy()
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-356-        vocab.update(self.added_tokens_encoder)
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-357-        return vocab
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-358-
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-359-    # Copied from transformers.models.roberta.tokenization_roberta.RobertaTokenizer.bpe
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py-360-    def bpe(self, token):
--
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py:252:    def get_vocab(self) -> Dict[str, int]:
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-253-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-254-        vocab.update(self.added_tokens_encoder)
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-255-        return vocab
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-256-
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-257-    # Copied from transformers.models.albert.tokenization_albert.AlbertTokenizer.save_vocabulary
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py-258-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
--
src/transformers/models/byt5/tokenization_byt5.py:106:    def get_vocab(self):
src/transformers/models/byt5/tokenization_byt5.py-107-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size + self.offset)}
src/transformers/models/byt5/tokenization_byt5.py-108-        vocab.update(self.added_tokens_encoder)
src/transformers/models/byt5/tokenization_byt5.py-109-        return vocab
src/transformers/models/byt5/tokenization_byt5.py-110-
src/transformers/models/byt5/tokenization_byt5.py-111-    def get_special_tokens_mask(
src/transformers/models/byt5/tokenization_byt5.py-112-        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None, already_has_special_tokens: bool = False
--
src/transformers/models/layoutlm/tokenization_layoutlm.py:177:    def get_vocab(self):
src/transformers/models/layoutlm/tokenization_layoutlm.py-178-        return dict(self.vocab, **self.added_tokens_encoder)
src/transformers/models/layoutlm/tokenization_layoutlm.py-179-
src/transformers/models/layoutlm/tokenization_layoutlm.py-180-    def _tokenize(self, text, split_special_tokens=False):
src/transformers/models/layoutlm/tokenization_layoutlm.py-181-        split_tokens = []
src/transformers/models/layoutlm/tokenization_layoutlm.py-182-        if self.do_basic_tokenize:
src/transformers/models/layoutlm/tokenization_layoutlm.py-183-            for token in self.basic_tokenizer.tokenize(
--
src/transformers/models/speecht5/tokenization_speecht5.py:147:    def get_vocab(self):
src/transformers/models/speecht5/tokenization_speecht5.py-148-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/speecht5/tokenization_speecht5.py-149-
...[52617 characters omitted]...
odels/ctrl/tokenization_ctrl.py-158-
src/transformers/models/ctrl/tokenization_ctrl.py-159-    def bpe(self, token):
src/transformers/models/ctrl/tokenization_ctrl.py-160-        if token in self.cache:
src/transformers/models/ctrl/tokenization_ctrl.py-161-            return self.cache[token]
src/transformers/models/ctrl/tokenization_ctrl.py-162-        word = tuple(token)
--
src/transformers/models/bartpho/tokenization_bartpho.py:274:    def get_vocab(self):
src/transformers/models/bartpho/tokenization_bartpho.py-275-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/bartpho/tokenization_bartpho.py-276-        vocab.update(self.added_tokens_encoder)
src/transformers/models/bartpho/tokenization_bartpho.py-277-        return vocab
src/transformers/models/bartpho/tokenization_bartpho.py-278-
src/transformers/models/bartpho/tokenization_bartpho.py-279-    def _tokenize(self, text: str) -> List[str]:
src/transformers/models/bartpho/tokenization_bartpho.py-280-        return self.sp_model.encode(text, out_type=str)
--
src/transformers/models/markuplm/tokenization_markuplm.py:315:    def get_vocab(self):
src/transformers/models/markuplm/tokenization_markuplm.py-316-        vocab = self.encoder.copy()
src/transformers/models/markuplm/tokenization_markuplm.py-317-        vocab.update(self.added_tokens_encoder)
src/transformers/models/markuplm/tokenization_markuplm.py-318-        return vocab
src/transformers/models/markuplm/tokenization_markuplm.py-319-
src/transformers/models/markuplm/tokenization_markuplm.py-320-    def bpe(self, token):
src/transformers/models/markuplm/tokenization_markuplm.py-321-        if token in self.cache:
--
src/transformers/models/funnel/tokenization_funnel.py:204:    def get_vocab(self):
src/transformers/models/funnel/tokenization_funnel.py-205-        return dict(self.vocab, **self.added_tokens_encoder)
src/transformers/models/funnel/tokenization_funnel.py-206-
src/transformers/models/funnel/tokenization_funnel.py-207-    # Copied from transformers.models.bert.tokenization_bert.BertTokenizer._tokenize
src/transformers/models/funnel/tokenization_funnel.py-208-    def _tokenize(self, text, split_special_tokens=False):
src/transformers/models/funnel/tokenization_funnel.py-209-        split_tokens = []
src/transformers/models/funnel/tokenization_funnel.py-210-        if self.do_basic_tokenize:
--
src/transformers/models/rembert/tokenization_rembert.py:142:    def get_vocab(self):
src/transformers/models/rembert/tokenization_rembert.py-143-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/rembert/tokenization_rembert.py-144-        vocab.update(self.added_tokens_encoder)
src/transformers/models/rembert/tokenization_rembert.py-145-        return vocab
src/transformers/models/rembert/tokenization_rembert.py-146-
src/transformers/models/rembert/tokenization_rembert.py-147-    def __getstate__(self):
src/transformers/models/rembert/tokenization_rembert.py-148-        state = self.__dict__.copy()
--
src/transformers/models/mgp_str/tokenization_mgp_str.py:80:    def get_vocab(self):
src/transformers/models/mgp_str/tokenization_mgp_str.py-81-        vocab = dict(self.vocab).copy()
src/transformers/models/mgp_str/tokenization_mgp_str.py-82-        vocab.update(self.added_tokens_encoder)
src/transformers/models/mgp_str/tokenization_mgp_str.py-83-        return vocab
src/transformers/models/mgp_str/tokenization_mgp_str.py-84-
src/transformers/models/mgp_str/tokenization_mgp_str.py-85-    def _tokenize(self, text):
--
src/transformers/models/m2m_100/tokenization_m2m_100.py:199:    def get_vocab(self) -> Dict:
src/transformers/models/m2m_100/tokenization_m2m_100.py-200-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/m2m_100/tokenization_m2m_100.py-201-        vocab.update(self.added_tokens_encoder)
src/transformers/models/m2m_100/tokenization_m2m_100.py-202-        return vocab
src/transformers/models/m2m_100/tokenization_m2m_100.py-203-
src/transformers/models/m2m_100/tokenization_m2m_100.py-204-    @property
src/transformers/models/m2m_100/tokenization_m2m_100.py-205-    def src_lang(self) -> str:
--
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:414:    def get_vocab(self):
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-415-        vocab = {
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-416-            self.convert_ids_to_tokens(i): i for i in range(self.fairseq_offset, self.vocab_size + self.fairseq_offset)
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-417-        }
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-418-        vocab.update(self.added_tokens_encoder)
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-419-        return vocab
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py-420-
--
src/transformers/models/prophetnet/tokenization_prophetnet.py:389:    def get_vocab(self):
src/transformers/models/prophetnet/tokenization_prophetnet.py-390-        return dict(self.vocab, **self.added_tokens_encoder)
src/transformers/models/prophetnet/tokenization_prophetnet.py-391-
src/transformers/models/prophetnet/tokenization_prophetnet.py-392-    def _tokenize(self, text):
src/transformers/models/prophetnet/tokenization_prophetnet.py-393-        split_tokens = []
src/transformers/models/prophetnet/tokenization_prophetnet.py-394-        if self.do_basic_tokenize:
src/transformers/models/prophetnet/tokenization_prophetnet.py-395-            for token in self.basic_tokenizer.tokenize(text, never_split=self.all_special_tokens):
--
src/transformers/models/xlnet/tokenization_xlnet.py:185:    def get_vocab(self):
src/transformers/models/xlnet/tokenization_xlnet.py-186-        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
src/transformers/models/xlnet/tokenization_xlnet.py-187-        vocab.update(self.added_tokens_encoder)
src/transformers/models/xlnet/tokenization_xlnet.py-188-        return vocab
src/transformers/models/xlnet/tokenization_xlnet.py-189-
src/transformers/models/xlnet/tokenization_xlnet.py-190-    def __getstate__(self):
src/transformers/models/xlnet/tokenization_xlnet.py-191-        state = self.__dict__.copy()

    def get_vocab(self) -> Dict:
        vocab = dict(self.encoder)
        vocab.update(self.added_tokens_encoder)
        return vocab

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        # Overwritten to never strip!
        to_add = []
        for token in new_tokens:
            if isinstance(token, str):
                to_add.append(AddedToken(token, rstrip=False, lstrip=False, normalized=False))
            else:
                to_add.append(token)

        return super()._add_tokens(to_add, special_tokens)

    def _tokenize(self, text, **kwargs):
        """
        Converts a string into a sequence of tokens (string), using the tokenizer.
        """
        if self.do_lower_case:
            text = text.upper()

        return list(text.replace(" ", self.word_delimiter_token))

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (str) in an index (integer) using the vocab."""
        return self.encoder.get(token, self.encoder.get(self.unk_token))

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(

    def get_vocab(self) -> Dict:
        vocab = dict(self.encoder.copy())
        vocab.update(self.added_tokens_encoder)
        return vocab

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        # Overwritten to never strip!
        to_add = []
        for token in new_tokens:
            if isinstance(token, str):
                to_add.append(AddedToken(token, rstrip=False, lstrip=False, normalized=True, special=special_tokens))
            else:
                to_add.append(token)

        return super()._add_tokens(to_add, special_tokens)

    def init_backend(self, phonemizer_lang: str):
        """
        Initializes the backend.

        Args:
            phonemizer_lang (`str`): The language to be used.
        """
        requires_backends(self, "phonemizer")
        from phonemizer.backend import BACKENDS

        self.backend = BACKENDS[self.phonemizer_backend](phonemizer_lang, language_switch="remove-flags")

    def prepare_for_tokenization(
        self,
src/transformers/models/esm/tokenization_esm.py:94:    def get_vocab_size(self, with_added_tokens=False):
src/transformers/models/esm/tokenization_esm.py:159:        return self.get_vocab_size(with_added_tokens=False)
src/transformers/tokenization_utils_fast.py:211:        return self._tokenizer.get_vocab_size(with_added_tokens=False)
src/transformers/tokenization_utils_fast.py:214:        return self._tokenizer.get_vocab(with_added_tokens=True)
src/transformers/tokenization_utils_fast.py:251:        return self._tokenizer.get_vocab_size(with_added_tokens=True)
src/transformers/tokenization_utils_fast.py:334:        index = self._tokenizer.token_to_id(token)
src/transformers/tokenization_utils_fast.py:340:        return self._tokenizer.id_to_token(int(index))
src/transformers/tokenization_utils_fast.py:386:            return self._tokenizer.id_to_token(ids)
src/transformers/tokenization_utils_fast.py:392:            tokens.append(self._tokenizer.id_to_token(index))
src/transformers/tokenization_utils_fast.py:802:                    post_processor["special_tokens"][key]["ids"] = [tokenizer.token_to_id(token) for token in tokens]
src/transformers/tokenization_utils_fast.py:809:                    token_id = tokenizer.token_to_id(token)

~~~

#### 4. bash

~~~
cd /testbed; grep -n "def test_.*add\|def test_.*vocab\|def test_.*special" tests/test_tokenization_common.py; grep -n -A45 "def test_add_tokens_tokenizer\|def test_add_tokens(" tests/test_tokenization_common.py; grep -rln "def test_add_tokens\|def test_.*added" tests/models tests/tokenization; sed -n 880,1022p src/transformers/tokenization_utils_base.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
392:    def test_tokenize_special_tokens(self):
678:    def test_tokenizers_special_tokens_properties_unset(self, verbose):
813:    def test_pickle_added_tokens(self):
819:    def test_added_tokens_do_lower_case(self):
887:    def test_add_tokens_tokenizer(self):
945:    def test_add_special_tokens(self):
1126:    def test_number_of_added_tokens(self):
1522:    # def test_swap_special_token(self):
1564:    def test_special_tokens_mask(self):
1583:    def test_special_tokens_mask_input_pairs(self):
1608:    def test_padding_side_in_kwargs(self):
1686:    def test_right_and_left_padding(self):
1806:    def test_padding_to_max_length(self):
1841:    def test_padding_to_multiple_of(self):
1875:    def test_padding_with_attention_mask(self):
1894:    def test_encode_plus_with_padding(self):
1997:    def test_padding_warning_message_fast_tokenizer(self):
2051:    def test_get_vocab(self):
2166:    def test_added_token_are_matched_longest_first(self):
2194:    def test_added_token_serializable(self):
2206:    def test_batch_encode_plus_padding(self):
2919:    def test_num_special_tokens_to_add_equal(self):
2951:    def test_special_tokens_map_equal(self):
2968:    def test_add_tokens(self):
3199:    def test_build_inputs_with_special_tokens(self):
3244:    def test_padding(self, max_length=50):
3470:    def test_padding_different_model_input_name(self):
3583:    def test_embeded_special_tokens(self):
3612:    def test_compare_add_special_tokens(self):
3670:    def test_special_tokens_initialization(self):
3701:    def test_special_tokens_initialization_with_non_empty_additional_special_tokens(self):
3789:    def test_training_new_tokenizer_with_special_tokens_change(self):
4037:    def test_split_special_tokens(self):
4069:    def test_added_tokens_serialization(self):
887:    def test_add_tokens_tokenizer(self):
888-        tokenizers = self.get_tokenizers(do_lower_case=False)
889-        for tokenizer in tokenizers:
890-            with self.subTest(f"{tokenizer.__class__.__name__}"):
891-                vocab_size = tokenizer.vocab_size
892-                all_size = len(tokenizer)
893-
894-                self.assertNotEqual(vocab_size, 0)
895-
896-                # We usually have added tokens from the start in tests (but also otherwise) because our vocab fixtures are
897-                # smaller than the original vocabs - let's not assert this
898-                # self.assertEqual(vocab_size, all_size)
899-
900-                new_toks = [
901-                    AddedToken("aaaaa bbbbbb", rstrip=True, lstrip=True),
902-                    AddedToken("cccccccccdddddddd", rstrip=True, lstrip=True),
903-                ]
904-                added_toks = tokenizer.add_tokens(new_toks)
905-                vocab_size_2 = tokenizer.vocab_size
906-                all_size_2 = len(tokenizer)
907-
908-                self.assertNotEqual(vocab_size_2, 0)
909-                self.assertEqual(vocab_size, vocab_size_2)
910-                self.assertEqual(added_toks, len(new_toks))
911-                self.assertEqual(all_size_2, all_size + len(new_toks))
912-
913-                tokens = tokenizer.encode("aaaaa bbbbbb low cccccccccdddddddd l", add_special_tokens=False)
914-
915-                self.assertGreaterEqual(len(tokens), 4)
916-                self.assertGreater(tokens[0], tokenizer.vocab_size - 1)
917-                self.assertGreater(tokens[-2], tokenizer.vocab_size - 1)
918-
919-                new_toks_2 = {
920-                    "eos_token": AddedToken(">>>>|||<||<<|<<", rstrip=True, lstrip=True),
921-                    "pad_token": AddedToken("<<<<<|||>|>>>>|>", rstrip=True, lstrip=True),
922-                }
923-                added_toks_2 = tokenizer.add_special_tokens(new_toks_2)
924-                vocab_size_3 = tokenizer.vocab_size
925-                all_size_3 = len(tokenizer)
926-
927-                self.assertNotEqual(vocab_size_3, 0)
928-                self.assertEqual(vocab_size, vocab_size_3)
929-                self.assertEqual(added_toks_2, len(new_toks_2))
930-                self.assertEqual(all_size_3, all_size_2 + len(new_toks_2))
931-
932-                tokens = tokenizer.encode(
--
2968:    def test_add_tokens(self):
2969-        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2970-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2971-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2972-
2973-                vocab_size = len(tokenizer_r)
2974-                self.assertEqual(tokenizer_r.add_tokens(""), 0)
2975-                self.assertEqual(tokenizer_r.add_tokens("testoken"), 1)
2976-                self.assertEqual(tokenizer_r.add_tokens(["testoken1", "testtoken2"]), 2)
2977-                self.assertEqual(len(tokenizer_r), vocab_size + 3)
2978-
2979-                self.assertEqual(tokenizer_r.add_special_tokens({}), 0)
2980-                self.assertEqual(tokenizer_r.add_special_tokens({"bos_token": "[BOS]", "eos_token": "[EOS]"}), 2)
2981-                self.assertRaises(
2982-                    AssertionError, tokenizer_r.add_special_tokens, {"additional_special_tokens": "<testtoken1>"}
2983-                )
2984-                self.assertEqual(tokenizer_r.add_special_tokens({"additional_special_tokens": ["<testtoken2>"]}), 1)
2985-                self.assertEqual(
2986-                    tokenizer_r.add_special_tokens({"additional_special_tokens": ["<testtoken3>", "<testtoken4>"]}), 2
2987-                )
2988-                self.assertIn("<testtoken3>", tokenizer_r.special_tokens_map["additional_special_tokens"])
2989-                self.assertIsInstance(tokenizer_r.special_tokens_map["additional_special_tokens"], list)
2990-                self.assertGreaterEqual(len(tokenizer_r.special_tokens_map["additional_special_tokens"]), 2)
2991-
2992-                self.assertEqual(len(tokenizer_r), vocab_size + 8)
2993-
2994-    def test_offsets_mapping(self):
2995-        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2996-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2997-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2998-
2999-                text = "Wonderful no inspiration example with subtoken"
3000-                pair = "Along with an awesome pair"
3001-
3002-                # No pair
3003-                tokens_with_offsets = tokenizer_r.encode_plus(
3004-                    text, return_special_tokens_mask=True, return_offsets_mapping=True, add_special_tokens=True
3005-                )
3006-                added_tokens = tokenizer_r.num_special_tokens_to_add(False)
3007-                offsets = tokens_with_offsets["offset_mapping"]
3008-
3009-                # Assert there is the same number of tokens and offsets
3010-                self.assertEqual(len(offsets), len(tokens_with_offsets["input_ids"]))
3011-
3012-                # Assert there is online added_tokens special_tokens
3013-                self.assertEqual(sum(tokens_with_offsets["special_tokens_mask"]), added_tokens)
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py
tests/models/speecht5/test_tokenization_speecht5.py
tests/models/clip/test_tokenization_clip.py
tests/models/layoutxlm/test_tokenization_layoutxlm.py
tests/models/wav2vec2/test_tokenization_wav2vec2.py
tests/models/layoutlmv2/test_tokenization_layoutlmv2.py
tests/models/vits/test_tokenization_vits.py
tests/models/tapas/test_tokenization_tapas.py
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py
tests/models/camembert/test_tokenization_camembert.py
tests/models/fastspeech2_conformer/test_tokenization_fastspeech2_conformer.py
tests/models/canine/test_tokenization_canine.py
tests/models/pegasus/test_tokenization_pegasus.py
tests/models/markuplm/test_tokenization_markuplm.py
tests/models/rembert/test_tokenization_rembert.py
tests/models/mgp_str/test_tokenization_mgp_str.py
tests/tokenization/test_tokenization_fast.py

        When adding new tokens to the vocabulary, you should make sure to also resize the token embedding matrix of the
        model so that its embedding matrix matches the tokenizer.

        In order to do that, please use the [`~PreTrainedModel.resize_token_embeddings`] method.

        Using `add_special_tokens` will ensure your special tokens can be used in several ways:

        - Special tokens can be skipped when decoding using `skip_special_tokens = True`.
        - Special tokens are carefully handled by the tokenizer (they are never split), similar to `AddedTokens`.
        - You can easily refer to special tokens using tokenizer class attributes like `tokenizer.cls_token`. This
          makes it easy to develop model-agnostic training and fine-tuning scripts.

        When possible, special tokens are already registered for provided pretrained models (for instance
        [`BertTokenizer`] `cls_token` is already registered to be :obj*'[CLS]'* and XLM's one is also registered to be
        `'</s>'`).

        Args:
            special_tokens_dict (dictionary *str* to *str* or `tokenizers.AddedToken`):
                Keys should be in the list of predefined special attributes: [`bos_token`, `eos_token`, `unk_token`,
                `sep_token`, `pad_token`, `cls_token`, `mask_token`, `additional_special_tokens`].

                Tokens are only added if they are not already in the vocabulary (tested by checking if the tokenizer
                assign the index of the `unk_token` to them).
            replace_additional_special_tokens (`bool`, *optional*,, defaults to `True`):
                If `True`, the existing list of additional special tokens will be replaced by the list provided in
                `special_tokens_dict`. Otherwise, `self._additional_special_tokens` is just extended. In the former
                case, the tokens will NOT be removed from the tokenizer's full vocabulary - they are only being flagged
                as non-special tokens. Remember, this only affects which tokens are skipped during decoding, not the
                `added_tokens_encoder` and `added_tokens_decoder`. This means that the previous
                `additional_special_tokens` are still added tokens, and will not be split by the model.

        Returns:
            `int`: Number of tokens added to the vocabulary.

        Examples:

        ```python
        # Let's see how to add a new classification token to GPT-2
        tokenizer = GPT2Tokenizer.from_pretrained("gpt2")
        model = GPT2Model.from_pretrained("gpt2")

        special_tokens_dict = {"cls_token": "<CLS>"}

        num_added_toks = tokenizer.add_special_tokens(special_tokens_dict)
        print("We have added", num_added_toks, "tokens")
        # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e., the length of the tokenizer.
        model.resize_token_embeddings(len(tokenizer))

        assert tokenizer.cls_token == "<CLS>"
        ```"""
        if not special_tokens_dict:
            return 0

        added_tokens = []
        for key, value in special_tokens_dict.items():
            assert key in self.SPECIAL_TOKENS_ATTRIBUTES, f"Key {key} is not a special token"

            if self.verbose:
                logger.info(f"Assigning {value} to the {key} key of the tokenizer")

            if key == "additional_special_tokens":
                assert isinstance(value, (list, tuple)) and all(
                    isinstance(t, (str, AddedToken)) for t in value
                ), f"Tokens {value} for key {key} should all be str or AddedToken instances"

                to_add = set()
                for token in value:
                    if isinstance(token, str):
                        # for legacy purpose we default to stripping. `test_add_tokens_tokenizer` depends on this
                        token = AddedToken(token, rstrip=False, lstrip=False, normalized=False, special=True)
                    if str(token) not in self.additional_special_tokens:
                        to_add.add(token)
                if replace_additional_special_tokens:
                    setattr(self, key, list(to_add))
                else:
                    self._additional_special_tokens.extend(to_add)
                added_tokens += to_add

            else:
                if not isinstance(value, (str, AddedToken)):
                    raise ValueError(f"Token {value} for key {key} should be a str or an AddedToken instance")
                if isinstance(value, (str)):
                    # for legacy purpose we default to stripping. `False` depends on this
                    value = AddedToken(value, rstrip=False, lstrip=False, normalized=False, special=True)
                if isinstance(value, AddedToken):
                    setattr(self, key, value)
                if value not in added_tokens:
                    added_tokens.append(value)

        # if we are adding tokens that were not part of the vocab, we ought to add them
        added_tokens = self.add_tokens(added_tokens, special_tokens=True)
        return added_tokens

    def add_tokens(
        self, new_tokens: Union[str, AddedToken, List[Union[str, AddedToken]]], special_tokens: bool = False
    ) -> int:
        """
        Add a list of new tokens to the tokenizer class. If the new tokens are not in the vocabulary, they are added to
        it with indices starting from length of the current vocabulary and and will be isolated before the tokenization
        algorithm is applied. Added tokens and tokens from the vocabulary of the tokenization algorithm are therefore
        not treated in the same way.

        Note, when adding new tokens to the vocabulary, you should make sure to also resize the token embedding matrix
        of the model so that its embedding matrix matches the tokenizer.

        In order to do that, please use the [`~PreTrainedModel.resize_token_embeddings`] method.

        Args:
            new_tokens (`str`, `tokenizers.AddedToken` or a list of *str* or `tokenizers.AddedToken`):
                Tokens are only added if they are not already in the vocabulary. `tokenizers.AddedToken` wraps a string
                token to let you personalize its behavior: whether this token should only match against a single word,
                whether this token should strip all potential whitespaces on the left side, whether this token should
                strip all potential whitespaces on the right side, etc.
            special_tokens (`bool`, *optional*, defaults to `False`):
                Can be used to specify if the token is a special token. This mostly change the normalization behavior
                (special tokens like CLS or [MASK] are usually not lower-cased for instance).

                See details for `tokenizers.AddedToken` in HuggingFace tokenizers library.

        Returns:
            `int`: Number of tokens added to the vocabulary.

        Examples:

        ```python
        # Let's see how to increase the vocabulary of Bert model and tokenizer
        tokenizer = BertTokenizerFast.from_pretrained("bert-base-uncased")
        model = BertModel.from_pretrained("bert-base-uncased")

        num_added_toks = tokenizer.add_tokens(["new_tok1", "my_new-tok2"])
        print("We have added", num_added_toks, "tokens")
        # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e., the length of the tokenizer.
        model.resize_token_embeddings(len(tokenizer))
        ```"""
        if not new_tokens:
            return 0

        if not isinstance(new_tokens, (list, tuple)):
            new_tokens = [new_tokens]

        return self._add_tokens(new_tokens, special_tokens=special_tokens)


~~~

#### 5. bash

~~~
cd /testbed; cat > /tmp/f.py <<'E'
import ast,glob
for f in sorted(glob.glob('src/transformers/models/*/tokenization*.py')):
    s=open(f).read()
    for c in ast.walk(ast.parse(s)):
        if isinstance(c,ast.ClassDef):
            for n in c.body:
                if isinstance(n,ast.FunctionDef):
                    t=ast.get_source_segment(s,n)
                    if n.name=='get_vocab' and 'added_tokens_encoder' not in t: print(f,c.name,t)
                    if n.name in('_add_tokens','add_tokens'): print(f,c.name,n.name)
E
python /tmp/f.py; git show 898efca72 | head -80
grep -n "AddedToken\|_tokenizer.*get_vocab\|def test" tests/models/mgp_str/test_tokenization_mgp_str.py | head -20; grep -rn "EsmTokenizer" src tests --include=*.py -l; sed -n 620,720p src/transformers/tokenization_utils.py
~~~

**Result 5**

~~~
exit code 0, 13.1s
src/transformers/models/deberta_v2/tokenization_deberta_v2.py DebertaV2Tokenizer def get_vocab(self):
        vocab = self.vocab.copy()
        vocab.update(self.get_added_vocab())
        return vocab
src/transformers/models/esm/tokenization_esm.py EsmTokenizer def get_vocab(self):
        return {token: i for i, token in enumerate(self.all_tokens)}
src/transformers/models/esm/tokenization_esm.py EsmTokenizer _add_tokens
src/transformers/models/fsmt/tokenization_fsmt.py FSMTTokenizer def get_vocab(self) -> Dict[str, int]:
        return self.get_src_vocab()
src/transformers/models/jukebox/tokenization_jukebox.py JukeboxTokenizer def get_vocab(self):
        return {
            "artists_encoder": self.artists_encoder,
            "genres_encoder": self.genres_encoder,
            "lyrics_encoder": self.lyrics_encoder,
        }
src/transformers/models/marian/tokenization_marian.py MarianTokenizer def get_vocab(self) -> Dict:
        return self.get_src_vocab()
src/transformers/models/wav2vec2/tokenization_wav2vec2.py Wav2Vec2CTCTokenizer _add_tokens
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py Wav2Vec2PhonemeCTCTokenizer _add_tokens
commit 898efca72a507cad41b02991a0d4da1181e8246b
Author: [author removed]
Date:   Wed Apr 19 19:42:29 2023 +0100

    Fix to removing ESM special tokens (#22870)

    Fix to make sure the EOS token doesn't come back

diff --git a/src/transformers/models/esm/tokenization_esm.py b/src/transformers/models/esm/tokenization_esm.py
index 2eeda3c1b..f19d0de58 100644
--- a/src/transformers/models/esm/tokenization_esm.py
+++ b/src/transformers/models/esm/tokenization_esm.py
@@ -54,16 +54,25 @@ class EsmTokenizer(PreTrainedTokenizer):
     max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
     model_input_names = ["input_ids", "attention_mask"]

-    def __init__(self, vocab_file, **kwargs):
+    def __init__(
+        self,
+        vocab_file,
+        unk_token="<unk>",
+        cls_token="<cls>",
+        pad_token="<pad>",
+        mask_token="<mask>",
+        eos_token="<eos>",
+        **kwargs,
+    ):
         super().__init__(**kwargs)
         self.all_tokens = load_vocab_file(vocab_file)
         self._id_to_token = dict(enumerate(self.all_tokens))
         self._token_to_id = {tok: ind for ind, tok in enumerate(self.all_tokens)}
-        self.unk_token = "<unk>"
-        self.cls_token = "<cls>"
-        self.pad_token = "<pad>"
-        self.mask_token = "<mask>"
-        self.eos_token = "<eos>"
+        self.unk_token = unk_token
+        self.cls_token = cls_token
+        self.pad_token = pad_token
+        self.mask_token = mask_token
+        self.eos_token = eos_token
         self.unique_no_split_tokens = self.all_tokens
         self._create_trie(self.unique_no_split_tokens)

54:    def test_added_tokens_do_lower_case(self):
57:    def test_add_special_tokens(self):
70:    def test_internal_consistency(self):
89:    def test_maximum_encoding_length_pair_input(self):
93:    def test_pretokenized_inputs(self):
src/transformers/models/esm/convert_esm.py
src/transformers/models/esm/tokenization_esm.py
src/transformers/models/esm/__init__.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/__init__.py
tests/models/esm/test_tokenization_esm.py

    def _tokenize(self, text, **kwargs):
        """
        Converts a string into a sequence of tokens (string), using the tokenizer. Split in words for word-based
        vocabulary or sub-words for sub-word-based vocabularies (BPE/SentencePieces/WordPieces).

        Do NOT take care of added tokens.
        """
        raise NotImplementedError

    def convert_tokens_to_ids(self, tokens: Union[str, List[str]]) -> Union[int, List[int]]:
        """
        Converts a token string (or a sequence of tokens) in a single integer id (or a sequence of ids), using the
        vocabulary.

        Args:
            tokens (`str` or `List[str]`): One or several token(s) to convert to token id(s).

        Returns:
            `int` or `List[int]`: The token id or list of token ids.
        """
        if tokens is None:
            return None

        if isinstance(tokens, str):
            return self._convert_token_to_id_with_added_voc(tokens)

        ids = []
        for token in tokens:
            ids.append(self._convert_token_to_id_with_added_voc(token))
        return ids

    def _convert_token_to_id_with_added_voc(self, token):
        if token is None:
            return None

        if token in self._added_tokens_encoder:
            return self._added_tokens_encoder[token]
        return self._convert_token_to_id(token)

    def _convert_token_to_id(self, token):
        raise NotImplementedError

    def _encode_plus(
        self,
        text: Union[TextInput, PreTokenizedInput, EncodedInput],
        text_pair: Optional[Union[TextInput, PreTokenizedInput, EncodedInput]] = None,
        add_special_tokens: bool = True,
        padding_strategy: PaddingStrategy = PaddingStrategy.DO_NOT_PAD,
        truncation_strategy: TruncationStrategy = TruncationStrategy.DO_NOT_TRUNCATE,
        max_length: Optional[int] = None,
        stride: int = 0,
        is_split_into_words: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        return_token_type_ids: Optional[bool] = None,
        return_attention_mask: Optional[bool] = None,
        return_overflowing_tokens: bool = False,
        return_special_tokens_mask: bool = False,
        return_offsets_mapping: bool = False,
        return_length: bool = False,
        verbose: bool = True,
        **kwargs,
    ) -> BatchEncoding:
        def get_input_ids(text):
            if isinstance(text, str):
                tokens = self.tokenize(text, **kwargs)
                return self.convert_tokens_to_ids(tokens)
            elif isinstance(text, (list, tuple)) and len(text) > 0 and isinstance(text[0], str):
                if is_split_into_words:
                    tokens = list(
                        itertools.chain(*(self.tokenize(t, is_split_into_words=True, **kwargs) for t in text))
                    )
                    return self.convert_tokens_to_ids(tokens)
                else:
                    return self.convert_tokens_to_ids(text)
            elif isinstance(text, (list, tuple)) and len(text) > 0 and isinstance(text[0], int):
                return text
            else:
                if is_split_into_words:
                    raise ValueError(
                        f"Input {text} is not valid. Should be a string or a list/tuple of strings when"
                        " `is_split_into_words=True`."
                    )
                else:
                    raise ValueError(
                        f"Input {text} is not valid. Should be a string, a list/tuple of strings or a list/tuple of"
                        " integers."
                    )

        if return_offsets_mapping:
            raise NotImplementedError(
                "return_offset_mapping is not available when using Python tokenizers. "
                "To use this feature, change your tokenizer to one deriving from "
                "transformers.PreTrainedTokenizerFast. "
                "More information on available tokenizers at "
                "https://github.com/huggingface/transformers/pull/2674"
            )

        first_ids = get_input_ids(text)
        second_ids = get_input_ids(text_pair) if text_pair is not None else None

~~~

**Assistant**

~~~
Every other tokenizer's `get_vocab` includes added tokens, so ESM is the only one affected. I'm writing the tests first.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/models/esm/test_tokenization_esm.py",
 "old": "                self.assertEqual(token_1[0], SPECIAL_TOKEN_1)\n                self.assertEqual(token_2[0], SPECIAL_TOKEN_2)\n",
 "new": "                self.assertEqual(token_1[0], SPECIAL_TOKEN_1)\n                self.assertEqual(token_2[0], SPECIAL_TOKEN_2)\n\n    def test_add_tokens(self):\n        tokenizer = self.tokenizer_class(self.vocab_file)\n\n        vocab_size = len(tokenizer)\n        self.assertEqual(tokenizer.add_tokens(\"\"), 0)\n        self.assertEqual(tokenizer.add_tokens([]), 0)\n        self.assertEqual(tokenizer.add_tokens(\"testoken\"), 1)\n        self.assertEqual(tokenizer.add_tokens([\"testoken1\", \"testtoken2\"]), 2)\n        self.assertEqual(len(tokenizer), vocab_size + 3)\n\n        self.assertEqual(tokenizer.add_special_tokens({}), 0)\n        self.assertEqual(tokenizer.add_special_tokens({\"bos_token\": \"[BOS]\", \"eos_token\": \"[EOS]\"}), 2)\n        self.assertRaises(AssertionError, tokenizer.add_special_tokens, {\"additional_special_tokens\": \"<testtoken1>\"})\n        self.assertEqual(tokenizer.add_special_tokens({\"additional_special_tokens\": [\"<testtoken2>\"]}), 1)\n        self.assertEqual(\n            tokenizer.add_special_tokens({\"additional_special_tokens\": [\"<testtoken3>\", \"<testtoken4>\"]}), 2\n        )\n        self.assertIn(\"<testtoken3>\", tokenizer.special_tokens_map[\"additional_special_tokens\"])\n        self.assertEqual(len(tokenizer), vocab_size + 8)\n        # every token got its own id, and the base vocabulary is unchanged\n        self.assertEqual(sorted(tokenizer.get_vocab().values()), list(range(vocab_size + 8)))\n        self.assertEqual(tokenizer.vocab_size, vocab_size)\n\n    def test_add_non_special_token(self):\n        for new_token in [\"J\", AddedToken(\"J\", special=False)]:\n            with self.subTest(type(new_token).__name__):\n                tokenizer = self.tokenizer_class(self.vocab_file)\n\n                self.assertEqual(tokenizer.add_tokens([new_token], special_tokens=False), 1)\n                self.assertEqual(len(tokenizer), 34)\n                self.assertEqual(tokenizer.vocab_size, 33)\n                self.assertEqual(tokenizer.get_vocab()[\"J\"], 33)\n                self.assertFalse(tokenizer.added_tokens_decoder[33].special)\n                self.assertNotIn(\"J\", tokenizer.all_special_tokens)\n                self.assertEqual(tokenizer.additional_special_tokens, [])\n\n                ids = tokenizer.encode(\"LAJGV\")\n                self.assertListEqual(ids, [0, 4, 5, 33, 6, 7, 2])\n                self.assertEqual(tokenizer.decode(ids, skip_special_tokens=True), \"L A J G V\")\n\n                # adding it again, or adding a token of the base vocabulary, does not grow the vocabulary\n                self.assertEqual(tokenizer.add_tokens([\"J\", \"L\"]), 0)\n                self.assertEqual(len(tokenizer), 34)\n                self.assertNotIn(\"L\", tokenizer.all_special_tokens)\n\n    def test_add_special_token(self):\n        tokenizer = self.tokenizer_class(self.vocab_file)\n\n        self.assertEqual(tokenizer.add_tokens([\"J\"], special_tokens=True), 1)\n        self.assertEqual(len(tokenizer), 34)\n        self.assertTrue(tokenizer.added_tokens_decoder[33].special)\n        self.assertIn(\"J\", tokenizer.all_special_tokens)\n        self.assertEqual(tokenizer.decode(tokenizer.encode(\"LAJ\"), skip_special_tokens=True), \"L A\")\n\n    def test_added_tokens_lookup(self):\n        tokenizer = self.tokenizer_class(self.vocab_file)\n        tokenizer.add_tokens([\"J\"])\n\n        self.assertEqual(tokenizer.get_vocab_size(), 33)\n        self.assertEqual(tokenizer.get_vocab_size(with_added_tokens=True), 34)\n        self.assertEqual(tokenizer.token_to_id(\"J\"), 33)\n        self.assertEqual(tokenizer.id_to_token(33), \"J\")\n        self.assertEqual(tokenizer.token_to_id(\"L\"), 4)\n        self.assertEqual(tokenizer.id_to_token(4), \"L\")\n        self.assertEqual(tokenizer.token_to_id(\"not a token\"), tokenizer.unk_token_id)\n        self.assertEqual(tokenizer.id_to_token(1000), tokenizer.unk_token)\n\n    def test_added_tokens_save_and_load(self):\n        tokenizer = self.tokenizer_class(self.vocab_file)\n        tokenizer.add_tokens([\"J\"])\n\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            tokenizer.save_pretrained(tmp_dir)\n            reloaded = self.tokenizer_class.from_pretrained(tmp_dir)\n\n        self.assertEqual(len(reloaded), 34)\n        self.assertEqual(reloaded.vocab_size, 33)\n        self.assertDictEqual(reloaded.get_vocab(), tokenizer.get_vocab())\n        self.assertNotIn(\"J\", reloaded.all_special_tokens)\n        self.assertEqual(reloaded.add_tokens([\"j\"]), 1)\n        self.assertEqual(reloaded.convert_tokens_to_ids(\"j\"), 34)\n"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/models/esm/test_tokenization_esm.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/models/esm/test_tokenization_esm.py",
 "old": "from transformers.tokenization_utils_base import PreTrainedTokenizerBase",
 "new": "from transformers.tokenization_utils_base import AddedToken, PreTrainedTokenizerBase"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/models/esm/test_tokenization_esm.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest -q tests/models/esm/test_tokenization_esm.py 2>&1 | grep -v Warn | tail -40
~~~

**Result 8**

~~~
exit code 0, 10.9s
        tokenizer.add_tokens(["J"])

        self.assertEqual(tokenizer.get_vocab_size(), 33)
>       self.assertEqual(tokenizer.get_vocab_size(with_added_tokens=True), 34)
E       AssertionError: 33 != 34

tests/models/esm/test_tokenization_esm.py:150: AssertionError
_____________ ESMTokenizationTest.test_added_tokens_save_and_load ______________

self = <tests.models.esm.test_tokenization_esm.ESMTokenizationTest testMethod=test_added_tokens_save_and_load>

    def test_added_tokens_save_and_load(self):
        tokenizer = self.tokenizer_class(self.vocab_file)
        tokenizer.add_tokens(["J"])

        with tempfile.TemporaryDirectory() as tmp_dir:
            tokenizer.save_pretrained(tmp_dir)
            reloaded = self.tokenizer_class.from_pretrained(tmp_dir)

>       self.assertEqual(len(reloaded), 34)
E       AssertionError: 33 != 34

tests/models/esm/test_tokenization_esm.py:166: AssertionError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/esm/test_tokenization_esm.py::ESMTokenizationTest::test_add_non_special_token
FAILED tests/models/esm/test_tokenization_esm.py::ESMTokenizationTest::test_add_special_token
FAILED tests/models/esm/test_tokenization_esm.py::ESMTokenizationTest::test_add_tokens
FAILED tests/models/esm/test_tokenization_esm.py::ESMTokenizationTest::test_added_tokens_lookup
FAILED tests/models/esm/test_tokenization_esm.py::ESMTokenizationTest::test_added_tokens_save_and_load
5 failed, 5 passed, 3 warnings in 1.13s

~~~

**Assistant**

~~~
All five new tests fail for the issue's reason. Next is the source fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/transformers/models/esm/tokenization_esm.py",
 "old": "        return len(self._id_to_token)\n\n    def get_vocab(self):\n        return {token: i for i, token in enumerate(self.all_tokens)}\n\n    def token_to_id(self, token: str) -> int:\n        return self._token_to_id.get(token, self._token_to_id.get(self.unk_token))\n\n    def id_to_token(self, index: int) -> str:\n        return self._id_to_token.get(index, self.unk_token)",
 "new": "        return len(self) if with_added_tokens else len(self._id_to_token)\n\n    def get_vocab(self):\n        vocab = self._token_to_id.copy()\n        vocab.update(self.added_tokens_encoder)\n        return vocab\n\n    def token_to_id(self, token: str) -> int:\n        return self.convert_tokens_to_ids(token)\n\n    def id_to_token(self, index: int) -> str:\n        return self.convert_ids_to_tokens(index)"
}
~~~

**Result 9**

~~~
Edited /testbed/src/transformers/models/esm/tokenization_esm.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/models/esm/tokenization_esm.py",
 "old": "        return self.get_vocab_size(with_added_tokens=False)\n\n    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:\n        return super()._add_tokens(new_tokens, special_tokens=True)\n",
 "new": "        return self.get_vocab_size(with_added_tokens=False)\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/models/esm/tokenization_esm.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/models/esm/tokenization_esm.py",
 "old": "from typing import List, Optional, Union\n\nfrom ...tokenization_utils import PreTrainedTokenizer\nfrom ...tokenization_utils_base import AddedToken\n",
 "new": "from typing import List, Optional\n\nfrom ...tokenization_utils import PreTrainedTokenizer\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/models/esm/tokenization_esm.py (1 replacement(s)).
~~~

#### 12. bash

~~~
cd /testbed; python -m pytest -q tests/models/esm/test_tokenization_esm.py 2>&1 | grep -v Warn | tail -30; ruff check src/transformers/models/esm tests/models/esm; ruff format --check src/transformers/models/esm tests/models/esm; git diff src; grep -n "vocab\|token" src/transformers/models/esm/convert_esm.py | head -30
~~~

#### 13. bash

~~~
cd /testbed; cat > /tmp/r.py <<'E'
import tempfile,os
from transformers import EsmConfig,EsmForMaskedLM,EsmTokenizer
d=tempfile.mkdtemp();p=os.path.join(d,"vocab.txt")
open(p,"w").write("\n".join(["<cls>","<pad>","<eos>","<unk>"]+list("LAGVSERTIDPKQNFYMHWCXBUZO.-")+["<null_1>","<mask>"]))
t=EsmTokenizer(p)
m=EsmForMaskedLM(EsmConfig(vocab_size=33,hidden_size=8,num_hidden_layers=1,num_attention_heads=2,intermediate_size=8,pad_token_id=1,mask_token_id=32))
print(t.add_tokens(['J'],special_tokens=False),len(t)); m.resize_token_embeddings(len(t))
print(m(**t("LAJ",return_tensors="pt")).logits.shape, t)
E
python /tmp/r.py 2>&1 | tail -15
~~~

**Result 12**

~~~
exit code 0, 9.4s
..........                                                               [100%]
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
10 passed, 3 warnings in 0.83s
21 files left unchanged
diff --git a/src/transformers/models/esm/tokenization_esm.py b/src/transformers/models/esm/tokenization_esm.py
index 065eaae1d..20c107742 100644
--- a/src/transformers/models/esm/tokenization_esm.py
+++ b/src/transformers/models/esm/tokenization_esm.py
@@ -14,10 +14,9 @@
 # limitations under the License.
 """Tokenization classes for ESM."""
 import os
-from typing import List, Optional, Union
+from typing import List, Optional

 from ...tokenization_utils import PreTrainedTokenizer
-from ...tokenization_utils_base import AddedToken
 from ...utils import logging


@@ -92,16 +91,18 @@ class EsmTokenizer(PreTrainedTokenizer):
         return text.split()

     def get_vocab_size(self, with_added_tokens=False):
-        return len(self._id_to_token)
+        return len(self) if with_added_tokens else len(self._id_to_token)

     def get_vocab(self):
-        return {token: i for i, token in enumerate(self.all_tokens)}
+        vocab = self._token_to_id.copy()
+        vocab.update(self.added_tokens_encoder)
+        return vocab

     def token_to_id(self, token: str) -> int:
-        return self._token_to_id.get(token, self._token_to_id.get(self.unk_token))
+        return self.convert_tokens_to_ids(token)

     def id_to_token(self, index: int) -> str:
-        return self._id_to_token.get(index, self.unk_token)
+        return self.convert_ids_to_tokens(index)

     def build_inputs_with_special_tokens(
         self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
@@ -157,6 +158,3 @@ class EsmTokenizer(PreTrainedTokenizer):
     @property
     def vocab_size(self) -> int:
         return self.get_vocab_size(with_added_tokens=False)
-
-    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
-        return super()._add_tokens(new_tokens, special_tokens=True)
39:from transformers.models.esm.tokenization_esm import EsmTokenizer
78:def get_esmfold_tokenizer():
80:        vocab = "\n".join(restypes_with_extras)
81:        vocab_file = Path(tempdir) / "vocab.txt"
82:        vocab_file.write_text(vocab)
83:        hf_tokenizer = EsmTokenizer(vocab_file=str(vocab_file))
84:    hf_tokenizer.pad_token_id = 0  # Overlaps with 'A' but that seems to be what they want
85:    return hf_tokenizer
97:    model: str, pytorch_dump_folder_path: str, classification_head: bool, push_to_repo: str, auth_token: str
113:        token_dropout = esm.esm.token_dropout
133:        token_dropout = esm.args.token_dropout
144:        token_dropout = esm.token_dropout
152:    vocab_list = tuple(alphabet.all_toks)
153:    mask_token_id = alphabet.mask_idx
154:    pad_token_id = alphabet.padding_idx
162:        vocab_size=original_esm_model.embed_tokens.num_embeddings,
163:        mask_token_id=mask_token_id,
172:        pad_token_id=pad_token_id,
174:        token_dropout=token_dropout,
178:        vocab_list=vocab_list,
195:    model.esm.embeddings.word_embeddings.weight = original_esm_model.embed_tokens.weight
292:        # Folding models aren't trained on masked inputs and don't like mask tokens.
298:        hf_tokenizer = get_esmfold_tokenizer()
299:        hf_tokens = hf_tokenizer(
300:            [row[1] for row in sample_data], return_tensors="pt", padding=True, add_special_tokens=False
303:        success = torch.all(hf_tokens["input_ids"] == esmfold_aas) and torch.all(
304:            hf_tokens["attention_mask"] == esmfold_mask
309:        batch_labels, batch_strs, batch_tokens = batch_converter(sample_data)
310:        # Prepare tokenizer and make sure it matches
312:            vocab = "\n".join(alphabet.all_toks)

~~~

**Result 13**

~~~
exit code 0, 5.6s
  File "/tmp/r.py", line 8, in <module>
    print(m(**t("LAJ",return_tensors="pt")).logits.shape, t)
  File "/usr/local/lib/python3.10/site-packages/torch/nn/modules/module.py", line 1736, in _wrapped_call_impl
    return self._call_impl(*args, **kwargs)
  File "/usr/local/lib/python3.10/site-packages/torch/nn/modules/module.py", line 1747, in _call_impl
    return forward_call(*args, **kwargs)
  File "/testbed/src/transformers/models/esm/modeling_esm.py", line 1021, in forward
    prediction_scores = self.lm_head(sequence_output)
  File "/usr/local/lib/python3.10/site-packages/torch/nn/modules/module.py", line 1736, in _wrapped_call_impl
    return self._call_impl(*args, **kwargs)
  File "/usr/local/lib/python3.10/site-packages/torch/nn/modules/module.py", line 1747, in _call_impl
    return forward_call(*args, **kwargs)
  File "/testbed/src/transformers/models/esm/modeling_esm.py", line 1062, in forward
    x = self.decoder(x) + self.bias
RuntimeError: The size of tensor a (34) must match the size of tensor b (33) at non-singleton dimension 2

~~~

**Assistant**

~~~
The tokenizer is fixed, but the issue's full snippet still leaves an unusable model: after `resize_token_embeddings`, the LM head bias keeps its old size. I'll check how that is handled.
~~~

#### 14. bash

~~~
cd /testbed; sed -n 930,1070p src/transformers/models/esm/modeling_esm.py; grep -n -B2 -A3 "resize\|skip" tests/models/esm/test_modeling_esm.py; grep -n -A25 "def _tie_or_clone_weights" src/transformers/modeling_utils.py; grep -n -A45 "class RobertaLMHead" src/transformers/models/roberta/modeling_roberta.py; grep -n "resize\|bias" src/transformers/models/esm/modeling_tf_esm.py; grep -n -A45 "def _resize_token_embeddings" src/transformers/modeling_utils.py; grep -n "_tied_weights_keys" src/transformers/models/{esm,roberta}/modeling_*.py
~~~

**Result 14**

~~~
exit code 0, 0.4s
            return (sequence_output, pooled_output) + encoder_outputs[1:]

        return BaseModelOutputWithPoolingAndCrossAttentions(
            last_hidden_state=sequence_output,
            pooler_output=pooled_output,
            past_key_values=encoder_outputs.past_key_values,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
            cross_attentions=encoder_outputs.cross_attentions,
        )

    def predict_contacts(self, tokens, attention_mask):
        attns = self(tokens, attention_mask=attention_mask, return_dict=True, output_attentions=True).attentions
        attns = torch.stack(attns, dim=1)  # Matches the original model layout
        # In the original model, attentions for padding tokens are completely zeroed out.
        # This makes no difference most of the time because the other tokens won't attend to them,
        # but it does for the contact prediction task, which takes attentions as input,
        # so we have to mimic that here.
        attns *= attention_mask.unsqueeze(1).unsqueeze(2).unsqueeze(3)
        attns *= attention_mask.unsqueeze(1).unsqueeze(2).unsqueeze(4)
        return self.contact_head(tokens, attns)


@add_start_docstrings("""ESM Model with a `language modeling` head on top.""", ESM_START_DOCSTRING)
class EsmForMaskedLM(EsmPreTrainedModel):
    _tied_weights_keys = ["lm_head.decoder.weight"]

    def __init__(self, config):
        super().__init__(config)

        if config.is_decoder:
            logger.warning(
                "If you want to use `EsmForMaskedLM` make sure `config.is_decoder=False` for "
                "bi-directional self-attention."
            )

        self.esm = EsmModel(config, add_pooling_layer=False)
        self.lm_head = EsmLMHead(config)

        self.init_weights()

    def get_output_embeddings(self):
        return self.lm_head.decoder

    def set_output_embeddings(self, new_embeddings):
        self.lm_head.decoder = new_embeddings

    @add_start_docstrings_to_model_forward(ESM_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        checkpoint=_CHECKPOINT_FOR_DOC,
        output_type=MaskedLMOutput,
        config_class=_CONFIG_FOR_DOC,
        mask="<mask>",
    )
    def forward(
        self,
        input_ids: Optional[torch.LongTensor] = None,
        attention_mask: Optional[torch.Tensor] = None,
        position_ids: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        inputs_embeds: Optional[torch.FloatTensor] = None,
        encoder_hidden_states: Optional[torch.FloatTensor] = None,
        encoder_attention_mask: Optional[torch.Tensor] = None,
        labels: Optional[torch.LongTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, MaskedLMOutput]:
        r"""
        labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
            Labels for computing the masked language modeling loss. Indices should be in `[-100, 0, ...,
            config.vocab_size]` (see `input_ids` docstring) Tokens with indices set to `-100` are ignored (masked), the
            loss is only computed for the tokens with labels in `[0, ..., config.vocab_size]`
        kwargs (`Dict[str, any]`, optional, defaults to *{}*):
            Used to hide legacy arguments that have been deprecated.
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        outputs = self.esm(
            input_ids,
            attention_mask=attention_mask,
            position_ids=position_ids,
            head_mask=head_mask,
            inputs_embeds=inputs_embeds,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        sequence_output = outputs[0]
        prediction_scores = self.lm_head(sequence_output)

        masked_lm_loss = None
        if labels is not None:
            loss_fct = CrossEntropyLoss()

            labels = labels.to(prediction_scores.device)
            masked_lm_loss = loss_fct(prediction_scores.view(-1, self.config.vocab_size), labels.view(-1))

        if not return_dict:
            output = (prediction_scores,) + outputs[2:]
            return ((masked_lm_loss,) + output) if masked_lm_loss is not None else output

        return MaskedLMOutput(
            loss=masked_lm_loss,
            logits=prediction_scores,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )

    def predict_contacts(self, tokens, attention_mask):
        return self.esm.predict_contacts(tokens, attention_mask=attention_mask)


class EsmLMHead(nn.Module):
    """ESM Head for masked language modeling."""

    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)

        self.decoder = nn.Linear(config.hidden_size, config.vocab_size, bias=False)
        self.bias = nn.Parameter(torch.zeros(config.vocab_size))

    def forward(self, features, **kwargs):
        x = self.dense(features)
        x = gelu(x)
        x = self.layer_norm(x)

        # project back to size of vocabulary with bias
        x = self.decoder(x) + self.bias
        return x


@add_start_docstrings(
    """
    ESM Model transformer with a sequence classification/regression head on top (a linear layer on top of the pooled
    output) e.g. for GLUE tasks.
    """,
295-        self.assertTrue(torch.all(torch.eq(position_ids, expected_positions)))
296-
297:    @unittest.skip("Esm does not support embedding resizing")
298:    def test_resize_embeddings_untied(self):
299-        pass
300-
301:    @unittest.skip("Esm does not support embedding resizing")
302:    def test_resize_tokens_embeddings(self):
303-        pass
304-
305-
1728:    def _tie_or_clone_weights(self, output_embeddings, input_embeddings):
1729-        """Tie or clone module weights depending of whether we are using TorchScript or not"""
1730-        if self.config.torchscript:
1731-            output_embeddings.weight = nn.Parameter(input_embeddings.weight.clone())
1732-        else:
1733-            output_embeddings.weight = input_embeddings.weight
1734-
1735-        if getattr(output_embeddings, "bias", None) is not None:
1736-            output_embeddings.bias.data = nn.functional.pad(
1737-                output_embeddings.bias.data,
1738-                (
1739-                    0,
1740-                    output_embeddings.weight.shape[0] - output_embeddings.bias.shape[0],
1741-                ),
1742-                "constant",
1743-                0,
1744-            )
1745-        if hasattr(output_embeddings, "out_features") and hasattr(input_embeddings, "num_embeddings"):
1746-            output_embeddings.out_features = input_embeddings.num_embeddings
1747-
1748-    def _get_no_split_modules(self, device_map: str):
1749-        """
1750-        Get the modules of the model that should not be spit when using device_map. We iterate through the modules to
1751-        get the underlying `_no_split_modules`.
1752-
1753-        Args:
1119:class RobertaLMHead(nn.Module):
1120-    """Roberta Head for masked language modeling."""
1121-
1122-    def __init__(self, config):
1123-        super().__init__()
1124-        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
1125-        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
1126-
1127-        self.decoder = nn.Linear(config.hidden_size, config.vocab_size)
1128-        self.bias = nn.Parameter(torch.zeros(config.vocab_size))
1129-        self.decoder.bias = self.bias
1130-
1131-    def forward(self, features, **kwargs):
1132-        x = self.dense(features)
1133-        x = gelu(x)
1134-        x = self.layer_norm(x)
1135-
1136-        # project back to size of vocabulary with bias
1137-        x = self.decoder(x)
1138-
1139-        return x
1140-
1141-    def _tie_weights(self):
1142-        # To tie those two weights if they get disconnected (on TPU or when the bias is resized)
1143-        # For accelerate compatibility and to not break backward compatibility
1144-        if self.decoder.bias.device.type == "meta":
1145-            self.decoder.bias = self.bias
1146-        else:
1147-            self.bias = self.decoder.bias
1148-
1149-
1150-@add_start_docstrings(
1151-    """
1152-    RoBERTa Model transformer with a sequence classification/regression head on top (a linear layer on top of the
1153-    pooled output) e.g. for GLUE tasks.
1154-    """,
1155-    ROBERTA_START_DOCSTRING,
1156-)
1157-class RobertaForSequenceClassification(RobertaPreTrainedModel):
1158-    def __init__(self, config):
1159-        super().__init__(config)
1160-        self.num_labels = config.num_labels
1161-        self.config = config
1162-
1163-        self.roberta = RobertaModel(config, add_pooling_layer=False)
1164-        self.classifier = RobertaClassificationHead(config)
143:        bias=True,
150:        self.regression = Dense(1, use_bias=bias, activation="sigmoid", name="regression")
903:            in_features=self.config.num_hidden_layers * self.config.num_attention_heads, bias=True, name="contact_head"
1308:                use_bias=False,
1313:        # Separate bias to match the PT model and allow weight cross-loading to work
1318:        self.bias = self.add_weight("bias", shape=(self.config.vocab_size,), initializer="zeros", trainable=True)
1329:    def get_bias(self):
1330:        return {"bias": self.bias}
1337:        # project back to size of vocabulary with bias
1339:            x = tf.matmul(x, self.decoder, transpose_b=True) + self.bias
1341:            x = self.decoder(x) + self.bias
1815:    def _resize_token_embeddings(self, new_num_tokens, pad_to_multiple_of=None):
1816-        old_embeddings = self.get_input_embeddings()
1817-        new_embeddings = self._get_resized_embeddings(old_embeddings, new_num_tokens, pad_to_multiple_of)
1818-        if hasattr(old_embeddings, "_hf_hook"):
1819-            hook = old_embeddings._hf_hook
1820-            add_hook_to_module(new_embeddings, hook)
1821-        old_embeddings_requires_grad = old_embeddings.weight.requires_grad
1822-        new_embeddings.requires_grad_(old_embeddings_requires_grad)
1823-        self.set_input_embeddings(new_embeddings)
1824-
1825-        # Update new_num_tokens with the actual size of new_embeddings
1826-        if pad_to_multiple_of is not None:
1827-            if is_deepspeed_zero3_enabled():
1828-                import deepspeed
1829-
1830-                with deepspeed.zero.GatheredParameters(new_embeddings.weight, modifier_rank=None):
1831-                    new_num_tokens = new_embeddings.weight.shape[0]
1832-            else:
1833-                new_num_tokens = new_embeddings.weight.shape[0]
1834-
1835-        # if word embeddings are not tied, make sure that lm head is resized as well
1836-        if self.get_output_embeddings() is not None and not self.config.tie_word_embeddings:
1837-            old_lm_head = self.get_output_embeddings()
1838-            new_lm_head = self._get_resized_lm_head(old_lm_head, new_num_tokens)
1839-            if hasattr(old_lm_head, "_hf_hook"):
1840-                hook = old_lm_head._hf_hook
1841-                add_hook_to_module(new_lm_head, hook)
1842-            old_lm_head_requires_grad = old_lm_head.weight.requires_grad
1843-            new_lm_head.requires_grad_(old_lm_head_requires_grad)
1844-            self.set_output_embeddings(new_lm_head)
1845-
1846-        return self.get_input_embeddings()
1847-
1848-    def _get_resized_embeddings(
1849-        self,
1850-        old_embeddings: nn.Embedding,
1851-        new_num_tokens: Optional[int] = None,
1852-        pad_to_multiple_of: Optional[int] = None,
1853-    ) -> nn.Embedding:
1854-        """
1855-        Build a resized Embedding Module from a provided token Embedding Module. Increasing the size will add newly
1856-        initialized vectors at the end. Reducing the size will remove vectors from the end
1857-
1858-        Args:
1859-            old_embeddings (`torch.nn.Embedding`):
1860-                Old embeddings to be resized.
src/transformers/models/esm/modeling_esm.py:955:    _tied_weights_keys = ["lm_head.decoder.weight"]
src/transformers/models/roberta/modeling_roberta.py:867:    _tied_weights_keys = ["lm_head.decoder.weight", "lm_head.decoder.bias"]
src/transformers/models/roberta/modeling_roberta.py:1027:    _tied_weights_keys = ["lm_head.decoder.weight", "lm_head.decoder.bias"]

~~~

#### 15. bash

~~~
cd /testbed; sed -n '/def test_resize_embeddings_untied/,/def test_model_common_attributes/p;/def test_resize_tokens_embeddings/,/def test_resize_embeddings_untied/p' tests/test_modeling_common.py | head -130; grep -n "lm_head.bias\|decoder.bias\|bias" src/transformers/models/esm/convert_esm.py | grep -i "lm_head\|decoder"; git log --oneline -S"self.decoder(x) + self.bias" -- src/transformers/models/esm/modeling_esm.py
~~~

**Result 15**

~~~
exit code 0, 0.9s
    def test_resize_tokens_embeddings(self):
        (
            original_config,
            inputs_dict,
        ) = self.model_tester.prepare_config_and_inputs_for_common()
        if not self.test_resize_embeddings:
            return

        for model_class in self.all_model_classes:
            config = copy.deepcopy(original_config)
            model = model_class(config)
            model.to(torch_device)

            if self.model_tester.is_training is False:
                model.eval()

            model_vocab_size = config.vocab_size
            # Retrieve the embeddings and clone theme
            model_embed = model.resize_token_embeddings(model_vocab_size)
            cloned_embeddings = model_embed.weight.clone()

            # Check that resizing the token embeddings with a larger vocab size increases the model's vocab size
            model_embed = model.resize_token_embeddings(model_vocab_size + 10)
            self.assertEqual(model.config.vocab_size, model_vocab_size + 10)
            # Check that it actually resizes the embeddings matrix
            self.assertEqual(model_embed.weight.shape[0], cloned_embeddings.shape[0] + 10)
            # Check that the model can still do a forward pass successfully (every parameter should be resized)
            model(**self._prepare_for_class(inputs_dict, model_class))

            # Check that resizing the token embeddings with a smaller vocab size decreases the model's vocab size
            model_embed = model.resize_token_embeddings(model_vocab_size - 15)
            self.assertEqual(model.config.vocab_size, model_vocab_size - 15)
            # Check that it actually resizes the embeddings matrix
            self.assertEqual(model_embed.weight.shape[0], cloned_embeddings.shape[0] - 15)

            # Check that the model can still do a forward pass successfully (every parameter should be resized)
            # Input ids should be clamped to the maximum size of the vocabulary
            inputs_dict["input_ids"].clamp_(max=model_vocab_size - 15 - 1)

            # make sure that decoder_input_ids are resized as well
            if "decoder_input_ids" in inputs_dict:
                inputs_dict["decoder_input_ids"].clamp_(max=model_vocab_size - 15 - 1)
            model(**self._prepare_for_class(inputs_dict, model_class))

            # Check that adding and removing tokens has not modified the first part of the embedding matrix.
            models_equal = True
            for p1, p2 in zip(cloned_embeddings, model_embed.weight):
                if p1.data.ne(p2.data).sum() > 0:
                    models_equal = False

            self.assertTrue(models_equal)

            config = copy.deepcopy(original_config)
            model = model_class(config)
            model.to(torch_device)

            model_vocab_size = config.vocab_size
            model.resize_token_embeddings(model_vocab_size + 10, pad_to_multiple_of=1)
            self.assertTrue(model.config.vocab_size + 10, model_vocab_size)

            model_embed = model.resize_token_embeddings(model_vocab_size, pad_to_multiple_of=64)
            self.assertTrue(model_embed.weight.shape[0] // 64, 0)

            self.assertTrue(model_embed.weight.shape[0], model.config.vocab_size)
            self.assertTrue(model.config.vocab_size, model.vocab_size)

            model_embed = model.resize_token_embeddings(model_vocab_size + 13, pad_to_multiple_of=64)
            self.assertTrue(model_embed.weight.shape[0] // 64, 0)

            # Check that resizing a model to a multiple of pad_to_multiple leads to a model of exactly that size
            target_dimension = 128
            model_embed = model.resize_token_embeddings(target_dimension, pad_to_multiple_of=64)
            self.assertTrue(model_embed.weight.shape[0], target_dimension)

            with self.assertRaisesRegex(
                ValueError,
                "Asking to pad the embedding matrix to a multiple of `1.3`, which is not and integer. Please make sure to pass an integer",
            ):
                model.resize_token_embeddings(model_vocab_size, pad_to_multiple_of=1.3)

    def test_resize_embeddings_untied(self):
    def test_resize_embeddings_untied(self):
        (
            original_config,
            inputs_dict,
        ) = self.model_tester.prepare_config_and_inputs_for_common()
        if not self.test_resize_embeddings:
            return

        original_config.tie_word_embeddings = False

        # if model cannot untied embeddings -> leave test
        if original_config.tie_word_embeddings:
            return

        for model_class in self.all_model_classes:
            config = copy.deepcopy(original_config)
            model = model_class(config).to(torch_device)

            # if no output embeddings -> leave test
            if model.get_output_embeddings() is None:
                continue

            # Check that resizing the token embeddings with a larger vocab size increases the model's vocab size
            model_vocab_size = config.vocab_size
            model.resize_token_embeddings(model_vocab_size + 10)
            self.assertEqual(model.config.vocab_size, model_vocab_size + 10)
            output_embeds = model.get_output_embeddings()
            self.assertEqual(output_embeds.weight.shape[0], model_vocab_size + 10)
            # Check bias if present
            if output_embeds.bias is not None:
                self.assertEqual(output_embeds.bias.shape[0], model_vocab_size + 10)
            # Check that the model can still do a forward pass successfully (every parameter should be resized)
            model(**self._prepare_for_class(inputs_dict, model_class))

            # Check that resizing the token embeddings with a smaller vocab size decreases the model's vocab size
            model.resize_token_embeddings(model_vocab_size - 15)
            self.assertEqual(model.config.vocab_size, model_vocab_size - 15)
            # Check that it actually resizes the embeddings matrix
            output_embeds = model.get_output_embeddings()
            self.assertEqual(output_embeds.weight.shape[0], model_vocab_size - 15)
            # Check bias if present
            if output_embeds.bias is not None:
                self.assertEqual(output_embeds.bias.shape[0], model_vocab_size - 15)
            # Check that the model can still do a forward pass successfully (every parameter should be resized)
            # Input ids should be clamped to the maximum size of the vocabulary
            inputs_dict["input_ids"].clamp_(max=model_vocab_size - 15 - 1)
            if "decoder_input_ids" in inputs_dict:
                inputs_dict["decoder_input_ids"].clamp_(max=model_vocab_size - 15 - 1)
            # Check that the model can still do a forward pass successfully (every parameter should be resized)
281:        model.lm_head.dense.bias = esm.lm_head.dense.bias
283:        model.lm_head.layer_norm.bias = esm.lm_head.layer_norm.bias
285:        model.lm_head.bias = esm.lm_head.bias
3b3024da7 TF port of ESM (#19587)

~~~

**Solver note**

~~~
ESM's tests skip LM-head resizing as unsupported, a separate limitation I'll leave alone and report. Next I'll confirm what still works after a resize and run the wider tests.


~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; sed -i 's/^print(m(\\*\\*.*$/print(m.get_input_embeddings(), m.esm(**t(\"LAJ\",return_tensors=\"pt\")).last_hidden_state.shape, m.lm_head.bias.shape); print(t)/' /tmp/r.py; python /tmp/r.py 2>&1 | tail -15; python -m pytest -q tests/models/esm tests/tokenization tests/models/wav2vec2/test_tokenization_wav2vec2.py 2>&1 | tail -15; git status --short",
 "timeout_s": 1200
}
~~~

**Result 16**

~~~
exit code 0, 51.9s
1 34
Embedding(34, 8) torch.Size([1, 5, 8]) torch.Size([33])
EsmTokenizer(name_or_path='', vocab_size=33, model_max_length=1000000000000000019884624838656, is_fast=False, padding_side='right', truncation_side='right', special_tokens={'eos_token': '<eos>', 'unk_token': '<unk>', 'pad_token': '<pad>', 'cls_token': '<cls>', 'mask_token': '<mask>'}, clean_up_tokenization_spaces=True),  added_tokens_decoder={
	0: AddedToken("<cls>", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
	1: AddedToken("<pad>", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
	2: AddedToken("<eos>", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
	3: AddedToken("<unk>", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
	32: AddedToken("<mask>", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
	33: AddedToken("J", rstrip=False, lstrip=False, single_word=False, normalized=True, special=False),
}
FAILED tests/tokenization/test_tokenization_utils.py::TokenizerUtilsTest::test_padding_accepts_tensors
FAILED tests/tokenization/test_tokenization_utils.py::TokenizerUtilsTest::test_padding_accepts_tensors_pt
FAILED tests/tokenization/test_tokenization_utils.py::TokenizerUtilsTest::test_padding_accepts_tensors_tf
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
117 failed, 241 passed, 160 skipped, 322 warnings in 37.89s
 M setup.py
 M src/transformers/models/esm/tokenization_esm.py
 M tests/models/esm/test_tokenization_esm.py

~~~

**Assistant**

~~~
Many failures here. I need to know whether they come only from the missing network.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/esm tests/tokenization tests/models/wav2vec2/test_tokenization_wav2vec2.py 2>&1 > /tmp/o; grep \"^FAILED\" /tmp/o | cut -d: -f1 | sort | uniq -c; grep \"^E  \" /tmp/o | grep -o \"^E  *[A-Za-z_.]*\\(Error\\|Exception\\)[^:]*:.\\{0,60\\}\" | sort | uniq -c | sort -rn | head -20\ngrep \"^FAILED\" /tmp/o | sort > /tmp/after\nrm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base; cd /tmp/base; PYTHONPATH=/tmp/base/src python -c 'import transformers;print(transformers.__file__)'; PYTHONPATH=/tmp/base/src python -m pytest -q tests/models/esm tests/tokenization tests/models/wav2vec2/test_tokenization_wav2vec2.py 2>&1 | tee /tmp/b | grep \"^FAILED\" | sort > /tmp/before; tail -1 /tmp/b; diff <(cut -d' ' -f2 /tmp/before) <(cut -d' ' -f2 /tmp/after) && echo same",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 82.7s
      5 FAILED tests/models/esm/test_modeling_esm.py
      5 FAILED tests/models/esm/test_modeling_tf_esm.py
     11 FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py
     88 FAILED tests/tokenization/test_tokenization_fast.py
      8 FAILED tests/tokenization/test_tokenization_utils.py
     85 E           OSError: Can't load tokenizer for 'robot-test/dummy-tokenizer-fast'.
     10 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-E
     10 E           OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If
      8 E           OSError: Can't load tokenizer for 'bert-base-cased'. If you were try
      2 E           OSError: We couldn't connect to 'https://huggingface.co' to load thi
      2 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgo
      1 E           OSError: Can't load tokenizer for 'robot-test/dummy-tokenizer-wordle
      1 E           OSError: Can't load tokenizer for 'bert-base-uncased'. If you were t
/tmp/base/src/transformers/__init__.py
117 failed, 236 passed, 160 skipped, 322 warnings in 28.56s
same

~~~

**Assistant**

~~~
Adding a token to the ESM tokenizer now behaves as it does for BERT. After `add_tokens(['J'], special_tokens=False)`, `len(tokenizer)` goes from 33 to 34. "J" gets id 33, isn't marked as special, and stays in the text when you decode with `skip_special_tokens=True`.

**One problem remains:** the issue's full snippet still doesn't give you a working `EsmForMaskedLM`. `resize_token_embeddings(len(tokenizer))` does grow the embeddings to 34, and the base `EsmModel` runs. The masked-LM head has a separate bias that stays at 33, so its forward pass fails with a size mismatch.

I left that alone because the project skips its ESM resize tests with the note "Esm does not support embedding resizing". Until that is changed, you can pad the bias yourself after resizing (I haven't run this):

```python
model.lm_head.bias = torch.nn.Parameter(torch.nn.functional.pad(model.lm_head.bias.data, (0, num_added_toks)))
```

If you want this fixed in the library too, `RobertaLMHead` already ties its bias to the decoder and could be the model for a follow-up.

**The cause**, all in `src/transformers/models/esm/tokenization_esm.py`:
- **Always special:** ESM had its own `_add_tokens` that forced `special_tokens=True`. I removed it, so the shared code now respects what you pass.
- **Length never changed:** `get_vocab()` left out added tokens, so the length stayed at 33 and tokens added in later calls could get the same id. It now includes them, as the other tokenizers do.
- **Lookups:** `token_to_id`, `id_to_token` and `get_vocab_size(with_added_tokens=True)` now recognise added tokens too. `vocab_size` is still the base 33.

**Tests:** I added five tests to `tests/models/esm/test_tokenization_esm.py`, covering the issue's example, special tokens, repeated adds, lookups, and save/reload. They failed before the fix, and the whole file passes now. In the wider run (ESM, shared tokenizer and wav2vec2 tests), 117 tests fail because they need files from the Hugging Face Hub and there is no network here. The same 117 fail without my change.
~~~

Session completed.
