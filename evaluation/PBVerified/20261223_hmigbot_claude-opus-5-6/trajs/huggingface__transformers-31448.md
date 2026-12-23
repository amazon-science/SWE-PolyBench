# huggingface__transformers-31448

Local evaluation result: resolved.

Submitted patch SHA-256: `1193ec280245dd7ecb8d7ccbfa56b38cd66c4a0a7643f6646afb6d7b2fcf9a49`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
sed -n 1,520p src/transformers/generation/stopping_criteria.py; git log --oneline -5 -- src/transformers/generation/stopping_criteria.py
~~~

**Result 1**

~~~
exit code 0, 0.2s
import time
import warnings
from abc import ABC
from collections import OrderedDict
from copy import deepcopy
from typing import Dict, List, Optional, Tuple, Union

import numpy as np
import torch
from torch.nn import functional as F

from ..tokenization_utils_base import PreTrainedTokenizerBase
from ..utils import add_start_docstrings, logging


logger = logging.get_logger(__name__)
# We maintain a module-level cache of the embedding vectors for the stop string criterion
# because they are slow to compute
STOP_STRING_EMBEDDING_CACHE = OrderedDict()


STOPPING_CRITERIA_INPUTS_DOCSTRING = r"""
    Args:
        input_ids (`torch.LongTensor` of shape `(batch_size, sequence_length)`):
            Indices of input sequence tokens in the vocabulary.

            Indices can be obtained using [`AutoTokenizer`]. See [`PreTrainedTokenizer.encode`] and
            [`PreTrainedTokenizer.__call__`] for details.

            [What are input IDs?](../glossary#input-ids)
        scores (`torch.FloatTensor` of shape `(batch_size, config.vocab_size)`):
            Prediction scores of a language modeling head. These can be scores for each vocabulary token before SoftMax
            or scores for each vocabulary token after SoftMax. If this stopping criteria depends on the `scores` input,
            make sure you pass `return_dict_in_generate=True, output_scores=True` to `generate`.
        kwargs (`Dict[str, Any]`, *optional*):
            Additional stopping criteria specific kwargs.

    Return:
        `torch.BoolTensor`. (`torch.BoolTensor` of shape `(batch_size, 1)`), where `True` indicates we stop generation
            for a particular row, `True` indicates we should continue.

"""


class StoppingCriteria(ABC):
    """Abstract base class for all stopping criteria that can be applied during generation.

    If your stopping criteria depends on the `scores` input, make sure you pass `return_dict_in_generate=True,
    output_scores=True` to `generate`.
    """

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.BoolTensor:
        raise NotImplementedError("StoppingCriteria needs to be subclassed")


class MaxLengthCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the full generated number of tokens exceeds `max_length`. Keep
    in mind for decoder-only type of transformers, this will include the initial prompted tokens.

    Args:
        max_length (`int`):
            The maximum length that the output sequence can have in number of tokens.
        max_position_embeddings (`int`, *optional*):
            The maximum model length, as defined by the model's `config.max_position_embeddings` attribute.
    """

    def __init__(self, max_length: int, max_position_embeddings: Optional[int] = None):
        self.max_length = max_length
        self.max_position_embeddings = max_position_embeddings

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.BoolTensor:
        cur_len = input_ids.shape[-1]
        is_done = cur_len >= self.max_length
        if self.max_position_embeddings is not None and not is_done and cur_len >= self.max_position_embeddings:
            logger.warning_once(
                "This is a friendly reminder - the current text generation call will exceed the model's predefined "
                f"maximum length ({self.max_position_embeddings}). Depending on the model, you may observe "
                "exceptions, performance degradation, or nothing at all."
            )
        return torch.full((input_ids.shape[0],), is_done, device=input_ids.device, dtype=torch.bool)


class MaxNewTokensCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the generated number of tokens exceeds `max_new_tokens`. Keep in
    mind for decoder-only type of transformers, this will **not** include the initial prompted tokens. This is very
    close to `MaxLengthCriteria` but ignores the number of initial tokens.

    Args:
        start_length (`int`):
            The number of initial tokens.
        max_new_tokens (`int`):
            The maximum number of tokens to generate.
    """

    def __init__(self, start_length: int, max_new_tokens: int):
        warnings.warn(
            "The class `MaxNewTokensCriteria` is deprecated and will be removed in v4.43. "
            f"Please use `MaxLengthCriteria(max_length={start_length + max_new_tokens})` "
            "with `max_length = start_length + max_new_tokens` instead.",
            FutureWarning,
        )
        self.start_length = start_length
        self.max_new_tokens = max_new_tokens
        self.max_length = start_length + max_new_tokens

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.BoolTensor:
        is_done = input_ids.shape[-1] >= self.max_length
        return torch.full((input_ids.shape[0],), is_done, device=input_ids.device, dtype=torch.bool)


class MaxTimeCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the full generation exceeds some amount of time. By default, the
    time will start being counted when you initialize this function. You can override this by passing an
    `initial_time`.

    Args:
        max_time (`float`):
            The maximum allowed time in seconds for the generation.
        initial_time (`float`, *optional*, defaults to `time.time()`):
            The start of the generation allowed time.
    """

    def __init__(self, max_time: float, initial_timestamp: Optional[float] = None):
        self.max_time = max_time
        self.initial_timestamp = time.time() if initial_timestamp is None else initial_timestamp

    @add_start_docstrings(STOPPING_CRITERIA_I
...[12678 characters omitted]...
The reason for computing these may seem a bit cryptic - please see the docstring for StopStringCriteria for a full
        explanation of what these values are for!"""

        token_valid_positions = {}
        token_end_overlaps = {}
        for stop_string in stop_strings:
            reversed_stop_string = stop_string[::-1]
            token_valid_positions[stop_string] = {}
            token_end_overlaps[stop_string] = {}
            for token, tok_idx in zip(token_list, token_indices):
                reversed_token = token[::-1]
                matching_positions = []
                possible_end_lengths = []
                for i in range(1 - len(token), len(stop_string)):
                    if i < 0:
                        tok = reversed_token[-i:]
                        i = 0
                    else:
                        tok = reversed_token
                    stop = reversed_stop_string[i : i + len(tok)]
                    if tok.startswith(stop):
                        if i == 0:
                            possible_end_lengths.append(min(len(tok), len(stop)))
                        else:
                            matching_positions.append(i)

                if matching_positions:
                    token_valid_positions[stop_string][tok_idx] = matching_positions
                if possible_end_lengths:
                    token_end_overlaps[stop_string][tok_idx] = possible_end_lengths
        return token_valid_positions, token_end_overlaps

    @staticmethod
    def _stop_string_create_embedding_vec(token_list, token_indices, stop_strings) -> Dict[str, torch.tensor]:
        """This function precomputes everything needed for the run-time checks in StopStringCriteria, and packs
        them into an embedding tensor that can be accessed with pure tensor operations. For the specifics of the values
        that are precomputed and what they are used for, please refer to the StopStringCriteria docstring!"""
        token_valid_positions, token_end_overlaps = StopStringCriteria._stop_string_get_matching_positions(
            token_list, token_indices, stop_strings
        )

        max_valid_positions = max(
            len(val) for positions in token_valid_positions.values() for val in positions.values()
        )
        max_valid_end_lens = max(len(val) for positions in token_end_overlaps.values() for val in positions.values())
        vec_size = len(stop_strings) * (max_valid_positions + max_valid_end_lens) + 1
        gather_vec = np.full((len(token_list), vec_size), dtype=np.int32, fill_value=-1)

        for i, stop_string in enumerate(stop_strings):
            positions = token_valid_positions[stop_string]
            end_lens = token_end_overlaps[stop_string]

            # Since this is lots of very small assignments of lists, we build it with numpy rather
            # than torch for speed + simplicity, then convert to torch at the end
            for token_idx, valid_positions in positions.items():
                gather_vec[token_idx, max_valid_positions * i : max_valid_positions * i + len(valid_positions)] = (
                    valid_positions
                )
            for token_idx, possible_end_lens in end_lens.items():
                gather_vec[
                    token_idx,
                    max_valid_positions * len(stop_strings) + max_valid_end_lens * i : max_valid_positions
                    * len(stop_strings)
                    + max_valid_end_lens * i
                    + len(possible_end_lens),
                ] = possible_end_lens
            for token, token_idx in zip(token_list, token_indices):
                gather_vec[token_idx, -1] = len(token)

        gather_vec = torch.tensor(gather_vec, dtype=torch.int32)

        return gather_vec, max_valid_positions, max_valid_end_lens

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.Tensor:
        self.embedding_vec = self.embedding_vec.to(input_ids.device)
        self.target_lens = self.target_lens.to(input_ids.device)
        # The maximum length we need to consider is 1 token per character. Note that input_ids can also be
        # *shorter* than the global max, and the code below should be ready for that
        input_ids = input_ids[:, -self.maximum_token_len :]

        # Flip input_ids because we're only matching strings at the end of the generated sequence
        flipped_ids = torch.flip(input_ids, (1,))

        # Size of the vector of positions a single token can match
        max_valid_positions = self.max_valid_positions

        # The embedding vec contains the valid positions, end_lengths and total lengths for each token
        embedded = F.embedding(flipped_ids, self.embedding_vec)

        # Now we split the embedding vector. valid_positions is the positions in the stop string the token can fit
        valid_positions = embedded[:, 1:, : max_valid_positions * self.num_stop_strings].unflatten(
            -1, (self.num_stop_strings, -1)
        )
        # end_lengths is the number of characters from the string, counting from the end, that the token
        # contains. It can have multiple values if the same token can overlap different end lengths
        end_lengths = embedded[:, :1, max_valid_positions * self.num_stop_strings : -1].unflatten(
            -1, (self.num_stop_strings, -1)
        )
        # Lengths is the total length of each token. Unlike the others, it always has a single value
        lengths = embedded[:, 1:, None, -1:]  # Insert a dummy dimension for stop_strings even though lengths are const

        # Concatenate lengths onto each possible end_lengths value
        lengths = lengths.expand((-1, -1, end_lengths.shape[-2], end_lengths.shape[-1]))
        lengths_with_ends = torch.cat([end_lengths, lengths], dim=1)

        # cumsum() to get the number of matched characters in the stop string after each token
        cumsum = lengths_with_ends.cumsum(dim=1)  # B x maximum_token_len x num_stop_strings x max_valid_end_lens

        # The calculation above assumes that all tokens are in valid positions. Now we mask the ones that are not.
        # First, tokens match the start of the string if they have a positive value in the end_lengths vector
        initial_match = end_lengths > 0

        # Tokens continue the string if the cumsum() so far is one of the valid positions for that token
        # Note that we're actually tracking one cumsum() for for each possible end_length
        later_match = torch.any(cumsum[:, :-1, :, None] == valid_positions[:, :, :, :, None], axis=-2)

        # The match vector is a boolean vector that indicates which positions have valid tokens
        match = torch.cat([initial_match, later_match], dim=1)

        # Once a single position does not match, all positions following that position are masked
        mask = (~match).cumsum(dim=1, dtype=torch.int32)
        mask = mask == 0

        # The string is matched if we reached a cumsum equal to or greater than the length of the string
        # before hitting the mask
        string_matches = torch.amax(cumsum * mask, dim=(1, -1)) >= self.target_lens[None, :]

        # We return a per-sample vector that is True if any stop string is matched for that sample
        return torch.any(string_matches, dim=-1)


class EosTokenCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the "end-of-sequence" token is generated.
    By default, it uses the `model.generation_config.eos_token_id`.

    Args:
        eos_token_id (`Union[int, List[int], torch.Tensor]`):
            The id(s) of the *end-of-sequence* token.
    """

    def __init__(self, eos_token_id: Union[int, List[int], torch.Tensor]):
        if not isinstance(eos_token_id, torch.Tensor):
            if isinstance(eos_token_id, int):
                eos_token_id = [eos_token_id]
            eos_token_id = torch.tensor(eos_token_id)
        self.eos_token_id = eos_token_id

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.BoolTensor:
        self.eos_token_id = self.eos_token_id.to(input_ids.device)
        if input_ids.device.type == "mps":
            # https://github.com/pytorch/pytorch/issues/77764#issuecomment-2067838075
            is_done = (
                input_ids[:, -1]
                .tile(self.eos_token_id.shape[0], 1)
                .eq(self.eos_token_id.unsqueeze(1))
                .sum(dim=0)
                .bool()
                .squeeze()
            )
        else:
            is_done = torch.isin(input_ids[:, -1], self.eos_token_id)
        return is_done


class StoppingCriteriaList(list):
    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> torch.BoolTensor:
        is_done = torch.full((input_ids.shape[0],), False, device=input_ids.device, dtype=torch.bool)
        for criteria in self:
            is_done = is_done | criteria(input_ids, scores, **kwargs)
        return is_done

    @property
    def max_length(self) -> Optional[int]:
        for stopping_criterium in self:
            if isinstance(stopping_criterium, MaxLengthCriteria):
                return stopping_criterium.max_length
            elif isinstance(stopping_criterium, MaxNewTokensCriteria):
                return stopping_criterium.max_length
        return None


def validate_stopping_criteria(stopping_criteria: StoppingCriteriaList, max_length: int) -> StoppingCriteriaList:
66875ac07 Specify dtype=torch.bool to avoid xla error (#31191)
673440d07 update ruff version (#30932)
7130a22db Generate: consistently handle special tokens as tensors (#30624)
66abe1395 Docs: add missing `StoppingCriteria` autodocs (#30617)
4b63d0139 Make EosTokenCriteria compatible with mps (#30376)

~~~

#### 2. bash

~~~
cat tests/generation/test_stopping_criteria.py; grep -rn "stop_strings" --include=*.py tests src | grep -v "stopping_criteria.py"; git status --short; ls ~/.cache/huggingface/hub 2>/dev/null; python -c 'import transformers; print(transformers.__file__)'
~~~

**Result 2**

~~~
exit code 0, 4.3s
# coding=utf-8
# Copyright 2020 The HuggingFace Team Inc.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a clone of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

import time
import unittest

from transformers import AutoTokenizer, is_torch_available
from transformers.testing_utils import require_torch, torch_device

from ..test_modeling_common import ids_tensor


if is_torch_available():
    import torch

    from transformers.generation import (
        EosTokenCriteria,
        MaxLengthCriteria,
        MaxNewTokensCriteria,
        MaxTimeCriteria,
        StoppingCriteriaList,
        StopStringCriteria,
        validate_stopping_criteria,
    )


@require_torch
class StoppingCriteriaTestCase(unittest.TestCase):
    def _get_tensors(self, length):
        batch_size = 3
        vocab_size = 250

        input_ids = ids_tensor((batch_size, length), vocab_size)
        scores = torch.ones((batch_size, length), device=torch_device, dtype=torch.float) / length
        return input_ids, scores

    def test_list_criteria(self):
        input_ids, scores = self._get_tensors(5)

        criteria = StoppingCriteriaList(
            [
                MaxLengthCriteria(max_length=10),
                MaxTimeCriteria(max_time=0.1),
            ]
        )

        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(all(criteria(input_ids, scores)))

    def test_max_length_criteria(self):
        criteria = MaxLengthCriteria(max_length=10)

        input_ids, scores = self._get_tensors(5)
        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(all(criteria(input_ids, scores)))

    def test_max_new_tokens_criteria(self):
        criteria = MaxNewTokensCriteria(start_length=5, max_new_tokens=5)

        input_ids, scores = self._get_tensors(5)
        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(all(criteria(input_ids, scores)))

        criteria_list = StoppingCriteriaList([criteria])
        self.assertEqual(criteria_list.max_length, 10)

    def test_max_time_criteria(self):
        input_ids, scores = self._get_tensors(5)

        criteria = MaxTimeCriteria(max_time=0.1)
        self.assertFalse(all(criteria(input_ids, scores)))

        criteria = MaxTimeCriteria(max_time=0.1, initial_timestamp=time.time() - 0.2)
        self.assertTrue(all(criteria(input_ids, scores)))

    def test_eos_token_criteria(self):
        criteria = EosTokenCriteria(eos_token_id=0)

        input_ids, scores = self._get_tensors(5)
        input_ids[:, -1] = 0
        self.assertTrue(all(criteria(input_ids, scores)))

        input_ids, scores = self._get_tensors(5)
        input_ids[:2, -1] = 0
        input_ids[2, -1] = 1
        self.assertListEqual(criteria(input_ids, scores).tolist(), [True, True, False])

        input_ids, scores = self._get_tensors(5)
        input_ids[:, -1] = 1
        self.assertListEqual(criteria(input_ids, scores).tolist(), [False, False, False])

    def test_validate_stopping_criteria(self):
        validate_stopping_criteria(StoppingCriteriaList([MaxLengthCriteria(10)]), 10)

        with self.assertWarns(UserWarning):
            validate_stopping_criteria(StoppingCriteriaList([MaxLengthCriteria(10)]), 11)

        stopping_criteria = validate_stopping_criteria(StoppingCriteriaList(), 11)

        self.assertEqual(len(stopping_criteria), 1)

    def test_stop_string_criteria(self):
        true_strings = [
            "<|im_start|><|im_end|>",
            "<|im_start|><|im_end|<|im_end|>",
            ">><|im_start|>>stop",
            "stop",
            "e nd",
        ]
        false_strings = [
            "<|im_start|><|im_end|",
            "<|im_start|><|im_end|<|im_end|",
            "<|im_end|><|im_start|>",
            "<|im_end|<>stop<|im_end|",
            "end",
            "en d",
            "eNd",
            "<|im_end|",
            "|im_end|>",
            "s",
        ]
        stop_strings = ["<|im_end|>", "stop", "e nd"]

        # Use a tokenizer that won't actually have special tokens for these
        tokenizer = AutoTokenizer.from_pretrained("openai-community/gpt2")
        tokenizer.pad_token_id = tokenizer.eos_token_id
        tokenizer.padding_side = "left"
        true_input_ids = tokenizer(true_strings, return_tensors="pt", padding="longest", add_special_tokens=False)
        false_input_ids = tokenizer(false_strings, return_tensors="pt", padding="longest", add_special_tokens=False)

        scores = None
        criteria = StopStringCriteria(tokenizer=tokenizer, stop_strings=stop_strings)
        for i in range(len(true_strings)):
            self.assertTrue(criteria(true_input_ids["input_ids"][i : i + 1], scores))
        for i in range(len(false_strings)):
            self.assertFalse(criteria(false_input_ids["input_ids"][i : i + 1], scores))

        # Now try it with a tokenizer where those are actually special tokens
        tokenizer = AutoTokenizer.from_pretrained("cognitivecomputations/dolphin-2.5-mixtral-8x7b")
        tokenizer.padding_side = "left"
        true_input_ids = tokenizer(true_strings, return_tensors="pt", padding="longest", add_special_tokens=False)
        false_input_ids = tokenizer(false_strings, return_tensors="pt", padding="longest", add_special_tokens=False)

        criteria = StopStringCriteria(tokenizer=tokenizer, stop_strings=stop_strings)
        for i in range(len(true_strings)):
            self.assertTrue(criteria(true_input_ids["input_ids"][i : i + 1], scores))
        for i in range(len(false_strings)):
            self.assertFalse(criteria(false_input_ids["input_ids"][i : i + 1], scores))

    def test_stop_string_matching_positions(self):
        stop_string = "stop"
        token_list = ["last", "top", "topper", "s", "p"]
        token_indices = list(range(len(token_list)))
        all_token_valid_positions, all_token_end_overlaps = StopStringCriteria._stop_string_get_matching_positions(
            token_list=token_list, token_indices=token_indices, stop_strings=[stop_string]
        )
        valid_positions = {
            token_list[idx]: positions for idx, positions in all_token_valid_positions[stop_string].items()
        }
        end_overlaps = {token_list[idx]: overlaps for idx, overlaps in all_token_end_overlaps[stop_string].items()}
        self.assertEqual(valid_positions, {"s": [3], "last": [2]})
        self.assertEqual(end_overlaps, {"top": [3], "topper": [3], "p": [1]})

    def test_stop_string_embedding_vecs(self):
        stop_string = "stop"
        token_list = ["last", "top", "topper", "s", "p"]
        token_indices = list(range(len(token_list)))
        embedding_vec, max_valid_positions, max_valid_end_lens = StopStringCriteria._stop_string_create_embedding_vec(
            token_list=token_list, token_indices=token_indices, stop_strings=[stop_string]
        )

        # Positions inside the stop string where the token matches (excluding end overlaps)
        valid_positions = embedding_vec[:, 0].tolist()
        self.assertEqual(valid_positions, [2, -1, -1, 3, -1])

        # Overlap lengths between end of stop string and start of token
        end_overlaps = embedding_vec[:, 1].tolist()
        self.assertEqual(end_overlaps, [-1, 3, 3, -1, 1])

        # Length of each token
        token_lengths = embedding_vec[:, 2].tolist()
        self.assertEqual(token_lengths, [len(token) for token in token_list])

    def test_criterias_per_row(self):
        text = "They completed the challenging puzzle, revealing the hidden image at the end"
        stop_strings = ["end"]

        tokenizer = AutoTokenizer.from_pretrained("openai-community/gpt2")
        tokenizer.pad_token_id = tokenizer.eos_token_id
        inputs = tokenizer(text, return_tensors="pt", add_special_tokens=False)

        scores = None
        criteria = StoppingCriteriaList(
            [
                MaxLengthCriteria(max_length=20),
                StopStringCriteria(tokenizer=tokenizer, stop_strings=stop_strings),
            ]
        )

        # trigger stopping when at leat one criteria is satisfied, one value per batch
        self.assertTrue(criteria(inputs["input_ids"], scores))

        # return False when neither is satisfied
        self.assertFalse(criteria(inputs["input_ids"][:, :-1], scores))

    def test_criterias_per_row_batched(self):
        text = [
            "They completed the challenging puzzle, revealing the hidden image at the end",
            "Today a dragon flew over France",
            "The aroma of freshly baked pizza filled the kitchen",
        ]
        stop_strings = ["end"]

        tokenizer = AutoTokenizer.from_pretrained("openai-community/gpt2")
        tokenizer.pad_token_id = tokenizer.eos_token_id
        tokenizer.padding_side = "left"
        inputs = tokenizer(text, return_tensors="pt", padding="longest", add_special_tokens=False)

        scores = None
        criteria = StoppingCriteriaList(
            [
                MaxLengthCriteria(max_length=20),
                StopStringCriteria(tokenizer=tokenizer, stop_strings=stop_strings),
            ]
        )

        # trigger stopping when at leat one criteria is satisfied
        self.assertListEqual(criteria(inputs["input_ids"], scores).tolist(), [True, False, False])

        # False when neither is satisfied
        self.assertListEqual(criteria(inputs["input_ids"][:, :-1], scores).tolist(), [False, False, False])
tests/generation/test_utils.py:2421:        stop_strings = ["secrets"]
tests/generation/test_utils.py:2442:        out = model.generate(input_ids, max_length=15, stop_strings=stop_strings, tokenizer=tokenizer)
src/transformers/generation/utils.py:981:        if generation_config.stop_strings is not None:
src/transformers/generation/utils.py:988:            criteria.append(StopStringCriteria(stop_strings=generation_config.stop_strings, tokenizer=tokenizer))
src/transformers/generation/configuration_utils.py:117:        stop_strings(`str or List[str]`, *optional*):
src/transformers/generation/configuration_utils.py:334:        self.stop_strings = kwargs.pop("stop_strings", None)
/testbed/src/transformers/__init__.py

~~~

#### 3. bash

~~~
sed -n 135,345p src/transformers/generation/stopping_criteria.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
        is_done = time.time() - self.initial_timestamp > self.max_time
        return torch.full((input_ids.shape[0],), is_done, device=input_ids.device, dtype=torch.bool)


class StopStringCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever specific string sequences are generated. It preprocesses
    the strings together with the tokenizer vocab to find positions where tokens can validly complete the stop strings.

    Generation is stopped as soon as a token is generated that completes any of the stop strings.
    We want to catch any instance in which the stop string would be present in the decoded output, which means
    we must also catch cases with "overhangs" off one or both ends. To make this more concrete, for the stop string
    "stop", any of the following token sequences would trigger the match:

    - ["st", "op"]
    - ["stop"]
    - ["st", "opera"]
    - ["sto", "pper"]
    - ["las", "topper"]
    - ["s", "to", "pped"]

    Note that a match will only be triggered if the stop string is at the end of the generated sequence. In other
    words, these sequences will not trigger a match:

    - ["stop", "at"]
    - ["st", "op", "at"]
    - ["st", "opera", "tion"]

    The reason these are not a match is that the stop string does not overlap with the final token. If you can remove
    one or more tokens from the end of the sequence without destroying the stop string, then this criterion will not
    match that stop string. This is by design; because this check is run after each token is generated, we can't miss a
    valid stop string if one is generated, but we don't want to halt generation just because the stop string exists
    somewhere in the past input_ids.

    How is the match actually performed, though? We do it in quite a confusing way, because we want the entire match
    process to be compilable with Torch or XLA, which means we cannot use standard string methods. However, it is possible,
    with some work, to do string matching with pure tensor operations. We'll begin by describing the algorithm we use
    with standard string operations, and then at the end we'll explain how this is converted to pure tensor operations.

    The key to the algorithm is an observation: Because the stop string must overlap with the end of the token sequence, we can start at
    the end of the sequence and work backwards. Specifically, we check that there is an overlap between the start of
    the final token and the end of the stop_string, or to put it another way, stop_string[-i:] == token[:i] for
    some i > 0. If you look at the positive examples above, you'll see the last token in all of them fulfills this
    property:

    - ["st", "op"] (overlap is "op", overlap length == 2)
    - ["stop"]  (overlap is "stop", overlap length == 4)
    - ["st", "opera"]  (overlap is "op", overlap length == 2)
    - ["sto", "pper"]  (overlap is "p", overlap length == 1)
    - ["las", "topper"]  (overlap is "top", overlap length == 3)
    - ["s", "to", "pped"]  (overlap is "p", overlap length == 1)

    It's impossible to construct a matching sequence that does not have this property (feel free to verify this
    yourself). However, although this overlap between the start of the final token and the end of the stop string is
    necessary for a match, it is not sufficient. We also need to check that the rest of the token sequence is
    consistent with the stop string.

    How do we do that? Let's use ["s", "to", "pped"] as an example. We know that the final token, "pped", has an
    overlap of 1 with the stop string, "stop". We then go back to the previous token, "to". Since we have already
    matched 1 character from the stop string, the remainder to check is "sto". We check that the next token "to"
    matches the end of the remainder, which it does. We have now matched 3 characters from the stop string, and the
    remainder to match is "s". We go back to the previous token again, which is also "s". This is a match, and so
    we have matched the entire stop string.

    How does it work when the tokens run off the start of the stop string, though? Let's consider the example of
    ["las", "topper"]. The final token, "topper", has an overlap of 3 with the stop string, "stop". Therefore,
    the remaining stop string to match is "s". We go back to the previous token, "las". Because the remainder to
    match is just "s", with length 1, we consider only the final 1 character from the token, which is "s". This
    matches the stop string, and so the entire string is matched.

    How do we compute these matches with tensor operations, though? Simply: we efficiently precompute the necessary
    information for all tokens! For every token, we compute:
    - Its overlap with the end of the stop string, if any
    - The positions inside the stop string where the token matches, including matches that run off the start.
    - The total length of the token

    For example, for the token "pped", we would compute an end overlap of 1, no internal matching positions,
    and a length of 4. For the token "to", we would compute no end overlap, a single internal matching position
    of 1 (counting from the end), and a length of 2. For the token "s", we would compute no end overlap,
    a single internal matching position of 3 (again counting from the end) and a length of 1.

    As long as we have this information, we can execute the algorithm above without any string comparison
    operations. We simply perform the following steps:
    - Check if the final token has an end-overlap with the start string
    - Continue backwards, keeping track of how much of the stop string we've matched so far
    - At each point, check if the next token has the current position as one of its valid positions
    - Continue until either a match fails, or we completely match the whole stop string

    Again, consider ["s", "to", "pped"] as an example. "pped" has an end overlap of 1, so we can begin a match.
    We have matched 1 character so far, so we check that the next token "to", has 1 as a valid position (again,
    counting from the end). It does, so we add the length of "to" to our position tracker. We have now matched
    3 characters, so we check that the next token "s" has 3 as a valid position. It does, so we add its length
    to the position tracker. The position tracker is now 4, which is the length of the stop string. We have matched the
    entire stop string.

    In the second case, ["las", "topper"], "topper" has an end overlap of 3, so we can begin a match. We have
    matched 3 characters so far, so we check that the next token "las" has 3 as a valid position. It does, because we
    allow tokens to match positions that run off the start of the stop string. We add its length to the position
    tracker. The position tracker is now 6, which is greater than the length of the stop string! Don't panic, though -
    this also counts as a match of the stop string. We have matched the entire stop string.


    Args:
        tokenizer (`PreTrainedTokenizer`):
            The model's associated tokenizer (necessary to extract vocab and tokenize the termination sequences)
        stop_strings (`Union[str, List[str]]`):
            A list of strings that should end generation. If a string is passed, it will be treated like a
            list with a single element.

    Examples:

    ```python
    >>> from transformers import AutoModelForCausalLM, AutoTokenizer

    >>> tokenizer = AutoTokenizer.from_pretrained("microsoft/phi-2")
    >>> model = AutoModelForCausalLM.from_pretrained("microsoft/phi-2")
    >>> inputs = tokenizer("The biggest states in the USA by land area:", return_tensors="pt")

    >>> gen_out = model.generate(**inputs)
    >>> print(tokenizer.batch_decode(gen_out, skip_special_tokens=True)[0])
    The biggest states in the USA by land area:
    - Alaska
    - Texas
    - California

    >>> # Passing one or more stop strings will halt generation after those strings are emitted
    >>> # Note that generating with stop strings requires you to pass the tokenizer too
    >>> gen_out = model.generate(**inputs, stop_strings=["Texas"], tokenizer=tokenizer)
    >>> print(tokenizer.batch_decode(gen_out, skip_special_tokens=True)[0])
    The biggest states in the USA by land area:
    - Alaska
    - Texas
    ```
    """

    def __init__(self, tokenizer: PreTrainedTokenizerBase, stop_strings: Union[str, List[str]]):
        if isinstance(stop_strings, str):
            stop_strings = [stop_strings]
        self.stop_strings: Tuple[str, ...] = tuple(stop_strings)
        vocab = tokenizer.get_vocab()
        token_list, token_indices = tuple(vocab.keys()), tuple(vocab.values())
        self.embedding_vec, self.max_valid_positions, self.max_valid_end_lens = self.clean_and_embed_tokens_with_cache(
            token_list, token_indices, self.stop_strings, tokenizer
        )

        self.maximum_token_len = max([len(stop_string) for stop_string in self.stop_strings])
        self.num_stop_strings = len(self.stop_strings)
        self.target_lens = torch.tensor([len(stop_string) for stop_string in stop_strings], dtype=torch.int32)

    def clean_and_embed_tokens_with_cache(self, token_list, token_indices, stop_strings, tokenizer):
        # We don't use the tokenizer in the cache key, because I don't trust it to have well-behaved equality
        if (token_list, token_indices, stop_strings) in STOP_STRING_EMBEDDING_CACHE:
            embedding_vec, max_valid_positions, max_valid_end_lens = STOP_STRING_EMBEDDING_CACHE[
                (token_list, token_indices, self.stop_strings)
            ]
            STOP_STRING_EMBEDDING_CACHE.move_to_end((token_list, token_indices, stop_strings))
        else:
            clean_token_list, clean_token_indices = self.clean_tokenizer_vocab(tokenizer)
            embedding_vec, max_valid_positions, max_valid_end_lens = self._stop_string_create_embedding_vec(
                clean_token_list, clean_token_indices, stop_strings
            )
            STOP_STRING_EMBEDDING_CACHE[(token_list, token_indices, stop_strings)] = (
                embedding_vec,
                max_valid_positions,
                max_valid_end_lens,
            )
            if len(STOP_STRING_EMBEDDING_CACHE) > 8:
                STOP_STRING_EMBEDDING_CACHE.popitem(last=False)  # Pop from the start, the least recently used item
        return embedding_vec, max_valid_positions, max_valid_end_lens

    @staticmethod
    def clean_tokenizer_vocab(tokenizer, static_prefix="abcdef"):
        """
        This method turns a tokenizer vocab into a "clean" vocab where each token represents the actual string
        it will yield, without any special prefixes like "##" or "Ġ". This is trickier than it looks - the method
        tokenizer.convert_tokens_to_string() does not always return the correct string because of issues with prefix
        space addition/removal. To work around this, we add a static prefix to the start of the token, then remove
        it (and any prefix that may have been introduced with it) after calling convert_tokens_to_string().
        """
        vocab = tokenizer.get_vocab()
        clean_token_list = []
        clean_token_indices = []
        sentence_base = tokenizer(static_prefix, add_special_tokens=False)["input_ids"]
        tokens_base = [tokenizer._convert_id_to_token(tok) for tok in sentence_base]
        for token, token_idx in vocab.items():
            token_string = tokenizer.convert_tokens_to_string(tokens_base + [token])
            token_string = token_string[token_string.index(static_prefix) + len(static_prefix) :]
            clean_token_list.append(token_string)
            clean_token_indices.append(token_idx)
        return tuple(clean_token_list), tuple(clean_token_indices)

    @staticmethod
    def _stop_string_get_matching_positions(
        token_list, token_indices, stop_strings
    ) -> Tuple[Dict[str, Dict[str, List[int]]], Dict[str, Dict[str, List[int]]]]:
        """This function preprocesses stop strings and the tokenizer vocabulary to determine where tokens can
        validly appear in the stop strings. For each token, it computes a list of positions in the stop string where the
        token appears, as well as a list of the possible "end overlaps" for that token - that is, the number of characters
        from the end of the stop string that overlap with the start of the token, which can have more than one value.

        The reason for computing these may seem a bit cryptic - please see the docstring for StopStringCriteria for a full
        explanation of what these values are for!"""

        token_valid_positions = {}
        token_end_overlaps = {}
        for stop_string in stop_strings:
            reversed_stop_string = stop_string[::-1]
            token_valid_positions[stop_string] = {}
            token_end_overlaps[stop_string] = {}
            for token, tok_idx in zip(token_list, token_indices):
                reversed_token = token[::-1]

~~~

#### 4. bash

~~~
sed -n 2405,2460p tests/generation/test_utils.py; sed -n 960,1000p src/transformers/generation/utils.py; sed -n 112,122p src/transformers/generation/configuration_utils.py; python - <<'E'
from transformers import AutoTokenizer
for n in ["openai-community/gpt2","distilbert/distilgpt2"]:
    try: print(n,len(AutoTokenizer.from_pretrained(n)))
    except Exception as e: print(n,repr(e)[:200])
E
find / -name "tokenizer*.json" -o -name "vocab.json" -not -path "/proc/*" 2>/dev/null | head; git log --oneline -S"_stop_string_create_embedding_vec" --stat | head -30
~~~

**Result 4**

~~~
exit code 0, 13.6s
            force_words_ids=[constraint_token_ids],
            min_length=5,
            eos_token_id=model.config.eos_token_id,
            **model_kwargs,
        )
        outputs = tokenizer.batch_decode(outputs, skip_special_tokens=True)

        self.assertListEqual(outputs, ["Wie alt sind Sie?"])

    @slow
    def test_per_row_stopping_criteria(self):
        text = [
            "They completed the challenging puzzle, revealing the hidden",
            "Today a dragon flew over France",
            "The aroma of freshly baked pizza filled the kitchen",
        ]
        stop_strings = ["secrets"]

        model = AutoModelForCausalLM.from_pretrained("openai-community/gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("openai-community/gpt2")
        tokenizer.padding_side = "left"
        tokenizer.pad_token_id = tokenizer.eos_token_id
        input_ids = tokenizer(text, return_tensors="pt", padding="longest", add_special_tokens=False).input_ids.to(
            torch_device
        )

        # normal generation with one stopping criteria
        out = model.generate(input_ids, max_length=15)
        out_text = tokenizer.batch_decode(out)
        expected_out = [
            "They completed the challenging puzzle, revealing the hidden secrets of the world.\n",
            "<|endoftext|><|endoftext|><|endoftext|>Today a dragon flew over France and the French government was forced",
            "The aroma of freshly baked pizza filled the kitchen with a sense of freshness",
        ]
        self.assertListEqual(out_text, expected_out)

        # generation should stop at "secrets" for first batch only, filling the rest with eos tokens
        out = model.generate(input_ids, max_length=15, stop_strings=stop_strings, tokenizer=tokenizer)
        out_text = tokenizer.batch_decode(out)
        expected_out = [
            "They completed the challenging puzzle, revealing the hidden secrets<|endoftext|><|endoftext|><|endoftext|><|endoftext|><|endoftext|>",
            "<|endoftext|><|endoftext|><|endoftext|>Today a dragon flew over France and the French government was forced",
            "The aroma of freshly baked pizza filled the kitchen with a sense of freshness",
        ]
        self.assertListEqual(out_text, expected_out)

    def test_constrained_beam_search_mixin_type_checks(self):
        # PT-only test: TF doesn't have constrained beam search
        tokenizer = AutoTokenizer.from_pretrained("patrickvonplaten/t5-tiny-random")
        model = AutoModelForSeq2SeqLM.from_pretrained("patrickvonplaten/t5-tiny-random")

        encoder_input_str = "translate English to German: How old are you?"
        input_ids = tokenizer(encoder_input_str, return_tensors="pt").input_ids

        with self.assertRaises(ValueError):
            force_words = ["sind"]
            processors.append(LogitNormalization())
        return processors

    def _get_stopping_criteria(
        self,
        generation_config: GenerationConfig,
        stopping_criteria: Optional[StoppingCriteriaList],
        tokenizer: Optional["PreTrainedTokenizerBase"] = None,
        **kwargs,
    ) -> StoppingCriteriaList:
        criteria = StoppingCriteriaList()
        if generation_config.max_length is not None:
            max_position_embeddings = getattr(self.config, "max_position_embeddings", None)
            criteria.append(
                MaxLengthCriteria(
                    max_length=generation_config.max_length,
                    max_position_embeddings=max_position_embeddings,
                )
            )
        if generation_config.max_time is not None:
            criteria.append(MaxTimeCriteria(max_time=generation_config.max_time))
        if generation_config.stop_strings is not None:
            if tokenizer is None:
                raise ValueError(
                    "There are one or more stop strings, either in the arguments to `generate` or in the "
                    "model's generation config, but we could not locate a tokenizer. When generating with "
                    "stop strings, you must pass the model's tokenizer to the `tokenizer` argument of `generate`."
                )
            criteria.append(StopStringCriteria(stop_strings=generation_config.stop_strings, tokenizer=tokenizer))
        if generation_config.eos_token_id is not None:
            criteria.append(EosTokenCriteria(eos_token_id=generation_config.eos_token_id))
        criteria = self._merge_criteria_processor_list(criteria, stopping_criteria)
        return criteria

    def _merge_criteria_processor_list(
        self,
        default_list: Union[LogitsProcessorList, StoppingCriteriaList],
        custom_list: Union[LogitsProcessorList, StoppingCriteriaList],
    ) -> Union[LogitsProcessorList, StoppingCriteriaList]:
        if len(custom_list) == 0:
            return default_list
            `"never"`, where the beam search procedure only stops when there cannot be better candidates (canonical
            beam search algorithm).
        max_time(`float`, *optional*):
            The maximum amount of time you allow the computation to run for in seconds. generation will still finish
            the current pass after allocated time has been passed.
        stop_strings(`str or List[str]`, *optional*):
            A string or a list of strings that should terminate generation if the model outputs them.

        > Parameters that control the generation strategy used

        do_sample (`bool`, *optional*, defaults to `False`):
openai-community/gpt2 OSError("We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory containing a fil
distilbert/distilgpt2 OSError("We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like distilbert/distilgpt2 is not the path to a directory containing a fil
/testbed/tests/fixtures/vocab.json
0d84901cb Terminator strings for generate() (#28932)
 src/transformers/generation/stopping_criteria.py | 337 ++++++++++++++++++++++-
 tests/generation/test_stopping_criteria.py       | 134 ++++++++-
 2 files changed, 469 insertions(+), 2 deletions(-)

~~~

**Solver note**

~~~
The crash happens on single-character stop strings, which leave no valid internal token positions for `max()` to work with. I'm writing tests first, using a small local byte-level tokenizer since there's no network.


~~~

#### 5. edit

~~~
{
 "path": "tests/generation/test_stopping_criteria.py",
 "old": "    def test_criterias_per_row(self):",
 "new": "    def _get_byte_level_tokenizer(self):\n        # Small GPT-2 style tokenizer, where \"abc\" and \"stop\" are single tokens\n        vocab = {char: idx for idx, char in enumerate(sorted(ByteLevel.alphabet()))}\n        for token in [\"ab\", \"abc\", \"st\", \"op\", \"stop\", \"<|endoftext|>\"]:\n            vocab[token] = len(vocab)\n        merges = [(\"a\", \"b\"), (\"ab\", \"c\"), (\"s\", \"t\"), (\"o\", \"p\"), (\"st\", \"op\")]\n        backend = Tokenizer(BPE(vocab=vocab, merges=merges))\n        backend.pre_tokenizer = ByteLevel(add_prefix_space=False)\n        backend.decoder = ByteLevelDecoder()\n        return PreTrainedTokenizerFast(\n            tokenizer_object=backend, eos_token=\"<|endoftext|>\", pad_token=\"<|endoftext|>\", padding_side=\"left\"\n        )\n\n    def _check_stop_strings(self, stop_strings, true_strings, false_strings):\n        tokenizer = self._get_byte_level_tokenizer()\n        criteria = StopStringCriteria(tokenizer=tokenizer, stop_strings=stop_strings)\n        strings = true_strings + false_strings\n        expected = [True] * len(true_strings) + [False] * len(false_strings)\n        # Unpadded, one by one\n        for string, is_done in zip(strings, expected):\n            input_ids = tokenizer(string, return_tensors=\"pt\")[\"input_ids\"]\n            self.assertListEqual(criteria(input_ids, None).tolist(), [is_done], msg=repr(string))\n        # Batched\n        input_ids = tokenizer(strings, return_tensors=\"pt\", padding=\"longest\")[\"input_ids\"]\n        self.assertListEqual(criteria(input_ids, None).tolist(), expected)\n\n    def test_single_letter_stop_string(self):\n        true_strings = [\"a\", \"baa\", \"abc\"]  # \"abc\" is a single token\n        false_strings = [\"abbbbbbb\", \"b\"]  # \"abbbbbbb\" is split into multiple tokens\n        for stop_strings in (\"a\", [\"a\"]):\n            self._check_stop_strings(stop_strings, true_strings, false_strings)\n\n    def test_several_single_letter_stop_strings(self):\n        self._check_stop_strings([\"a\", \"\\n\"], [\"a\", \"b\\n\", \"abc\"], [\"\\nb\", \"b\", \"abb\"])\n\n    def test_single_letter_and_longer_stop_strings(self):\n        self._check_stop_strings([\"a\", \"stop\"], [\"ba\", \"stop\", \"sstop\"], [\"sto\", \"top\", \"stopb\"])\n\n    def test_stop_string_without_overlapping_tokens(self):\n        # No token decodes to a piece of the emoji, so it can never match, but the other strings still do\n        self._check_stop_strings(\"🤗\", [], [\"a\", \"stop\", \"🤗\"])\n        self._check_stop_strings([\"🤗\", \"a\"], [\"ba\"], [\"b\", \"stop\"])\n\n    def test_single_letter_stop_string_embedding_vecs(self):\n        token_list = [\"a\", \"ab\", \"ba\", \"b\"]\n        embedding_vec, max_valid_positions, max_valid_end_lens = StopStringCriteria._stop_string_create_embedding_vec(\n            token_list=token_list, token_indices=list(range(len(token_list))), stop_strings=[\"a\"]\n        )\n        self.assertEqual(max_valid_end_lens, 1)\n        # No token has a valid internal position\n        self.assertTrue((embedding_vec[:, :max_valid_positions] == -1).all())\n        self.assertEqual(embedding_vec[:, -2].tolist(), [1, 1, -1, -1])\n        self.assertEqual(embedding_vec[:, -1].tolist(), [1, 2, 2, 1])\n\n    def test_generate_with_unseen_single_letter_stop_string(self):\n        tokenizer = self._get_byte_level_tokenizer()\n        config = GPT2Config(\n            vocab_size=len(tokenizer),\n            n_embd=8,\n            n_layer=1,\n            n_head=2,\n            n_positions=32,\n            bos_token_id=tokenizer.eos_token_id,\n            eos_token_id=tokenizer.eos_token_id,\n        )\n        model = GPT2LMHeadModel(config).to(torch_device).eval()\n        a_id = tokenizer.convert_tokens_to_ids(\"a\")\n        b_id = tokenizer.convert_tokens_to_ids(\"b\")\n\n        # \"a\" is never generated: same length as without stop strings\n        kwargs = {\"tokenizer\": tokenizer, \"max_new_tokens\": 4, \"stop_strings\": \"a\", \"do_sample\": False}\n        eos_id = tokenizer.eos_token_id\n        output_ids = model.generate(prefix_allowed_tokens_fn=lambda batch_id, ids: [b_id], **kwargs)\n        self.assertListEqual(output_ids.tolist(), [[eos_id] + [b_id] * 4])\n\n        # \"a\" is generated: stops right away\n        output_ids = model.generate(prefix_allowed_tokens_fn=lambda batch_id, ids: [a_id], **kwargs)\n        self.assertListEqual(output_ids.tolist(), [[eos_id, a_id]])\n\n    def test_criterias_per_row(self):"
}
~~~

**Result 5**

~~~
Edited tests/generation/test_stopping_criteria.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "tests/generation/test_stopping_criteria.py",
 "old": "from transformers import AutoTokenizer, is_torch_available\nfrom transformers.testing_utils import require_torch, torch_device\n\nfrom ..test_modeling_common import ids_tensor\n\n\nif is_torch_available():\n    import torch\n\n",
 "new": "from tokenizers import Tokenizer\nfrom tokenizers.decoders import ByteLevel as ByteLevelDecoder\nfrom tokenizers.models import BPE\nfrom tokenizers.pre_tokenizers import ByteLevel\n\nfrom transformers import AutoTokenizer, PreTrainedTokenizerFast, is_torch_available\nfrom transformers.testing_utils import require_torch, torch_device\n\nfrom ..test_modeling_common import ids_tensor\n\n\nif is_torch_available():\n    import torch\n\n    from transformers import GPT2Config, GPT2LMHeadModel\n"
}
~~~

**Result 6**

~~~
Edited tests/generation/test_stopping_criteria.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "python -m pytest tests/generation/test_stopping_criteria.py -q 2>&1 | grep -E \"^(E  |FAILED|[0-9]+ )|passed\" | cut -c1-220 | tail -50",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 5.9s
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fffcdcb9fc0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnectionError('<urllib3.c
E           requests.exceptions.ConnectionError: (MaxRetryError("HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnecti
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try aga
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory containing a file named
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fffcc5a4e80>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnectionError('<urllib3.c
E           requests.exceptions.ConnectionError: (MaxRetryError("HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnecti
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try aga
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory containing a file named
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
E       ValueError: max() arg is an empty sequence
E       ValueError: max() arg is an empty sequence
E       ValueError: max() arg is an empty sequence
E       ValueError: max() arg is an empty sequence
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fffcd4304c0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnectionError('<urllib3.c
E           requests.exceptions.ConnectionError: (MaxRetryError("HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /openai-community/gpt2/resolve/main/config.json (Caused by NewConnecti
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try aga
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory containing a file named
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
E       ValueError: max() arg is an empty sequence
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row_batched
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_generate_with_unseen_single_letter_stop_string
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_several_single_letter_stop_strings
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_single_letter_stop_string
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_single_letter_stop_string_embedding_vecs
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_stop_string_criteria
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_stop_string_without_overlapping_tokens
8 failed, 9 passed, 4 warnings in 1.94s

~~~

**Solver note**

~~~
The new cases fail with the issue's exact error, and the other three failures are Hub downloads. Next I'm adding a reserved "no match" column so the later reshapes stay well defined.


~~~

#### 8. edit

~~~
{
 "path": "src/transformers/generation/stopping_criteria.py",
 "old": "        max_valid_positions = max(\n            len(val) for positions in token_valid_positions.values() for val in positions.values()\n        )\n        max_valid_end_lens = max(len(val) for positions in token_end_overlaps.values() for val in positions.values())\n",
 "new": "        # There may be no token with a valid internal position (e.g. when all stop strings are a single character) or\n        # with a valid end overlap (when no token can complete a stop string). In those cases we still keep one entry\n        # per stop string, which retains the fill value of -1 (\"no match\") for every token.\n        max_valid_positions = max(\n            (len(val) for positions in token_valid_positions.values() for val in positions.values()), default=1\n        )\n        max_valid_end_lens = max(\n            (len(val) for positions in token_end_overlaps.values() for val in positions.values()), default=1\n        )\n"
}
~~~

**Result 8**

~~~
Edited src/transformers/generation/stopping_criteria.py (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "python -m pytest tests/generation/test_stopping_criteria.py -q 2>&1 | grep -E \"^(FAILED|E +(Assert|Value|Runtime))|passed\" | cut -c1-200|tail -20; ruff check src/transformers/generation tests/generation/test_stopping_criteria.py; ruff format --check src/transformers/generation tests/generation/test_stopping_criteria.py; git diff src",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 7.5s
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E       AssertionError: Lists differ: [1, 1, 1, -1] != [1, 1, -1, -1]
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row_batched
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_single_letter_stop_string_embedding_vecs
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_stop_string_criteria
4 failed, 13 passed, 4 warnings in 1.84s
All checks passed!
15 files already formatted
diff --git a/src/transformers/generation/stopping_criteria.py b/src/transformers/generation/stopping_criteria.py
index 9cc485e46..035f5345a 100644
--- a/src/transformers/generation/stopping_criteria.py
+++ b/src/transformers/generation/stopping_criteria.py
@@ -373,10 +373,15 @@ class StopStringCriteria(StoppingCriteria):
             token_list, token_indices, stop_strings
         )

+        # There may be no token with a valid internal position (e.g. when all stop strings are a single character) or
+        # with a valid end overlap (when no token can complete a stop string). In those cases we still keep one entry
+        # per stop string, which retains the fill value of -1 ("no match") for every token.
         max_valid_positions = max(
-            len(val) for positions in token_valid_positions.values() for val in positions.values()
+            (len(val) for positions in token_valid_positions.values() for val in positions.values()), default=1
+        )
+        max_valid_end_lens = max(
+            (len(val) for positions in token_end_overlaps.values() for val in positions.values()), default=1
         )
-        max_valid_end_lens = max(len(val) for positions in token_end_overlaps.values() for val in positions.values())
         vec_size = len(stop_strings) * (max_valid_positions + max_valid_end_lens) + 1
         gather_vec = np.full((len(token_list), vec_size), dtype=np.int32, fill_value=-1)


~~~

**Solver note**

~~~
The one failure left that's mine is a wrong expectation in the test, since the class docs say `"ba"` does complete `"a"`; I'm correcting the test.


~~~

#### 10. edit

~~~
{
 "path": "tests/generation/test_stopping_criteria.py",
 "old": "        self.assertEqual(embedding_vec[:, -2].tolist(), [1, 1, -1, -1])",
 "new": "        # \"ba\" also completes the stop string, with an overhang at its start\n        self.assertEqual(embedding_vec[:, -2].tolist(), [1, 1, 1, -1])"
}
~~~

**Result 10**

~~~
Edited tests/generation/test_stopping_criteria.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "python -m pytest tests/generation/test_stopping_criteria.py -q 2>&1 | grep -E \"^FAILED|^E +(Assert|Value|Runtime|OSErr)|[0-9]+ passed\" | cut -c1-200|tail -20; git stash list; python -m pytest tests/models/gpt2/test_modeling_gpt2.py -q -k \"generate\" 2>&1 | tail -4",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 21.3s
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory cont
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory cont
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like openai-community/gpt2 is not the path to a directory cont
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_criterias_per_row_batched
FAILED tests/generation/test_stopping_criteria.py::StoppingCriteriaTestCase::test_stop_string_criteria
3 failed, 14 passed, 4 warnings in 2.56s
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
21 passed, 10 skipped, 138 deselected, 7 warnings in 7.94s

~~~

**Assistant**

~~~
`model.generate(..., stop_strings="a")` no longer crashes. If the stop string never appears, generation runs to its normal end, and if it does appear, generation still stops there.

**Cause:** the crash wasn't really about the stop string going unseen; it happened during setup, before any token was generated. `StopStringCriteria` precomputes where each token can sit inside a stop string. A one-character string has no inside positions, so `max()` got an empty list. A stop string that no token in the vocabulary overlaps (some emoji, for example) failed the same way at the next `max()`.

**Fix:** in `src/transformers/generation/stopping_criteria.py`, both `max()` calls now fall back to 1. That keeps one column filled with `-1` ("no match"), so the matching code works unchanged. Behaviour for stop strings that already worked is the same.

**Tests:** I added cases to `tests/generation/test_stopping_criteria.py`:
- one or several single-letter stop strings, and single-letter mixed with longer ones
- stop strings that no token overlaps
- the precomputed table itself
- `generate()` on a tiny GPT-2, with the stop string both seen and unseen

All the new tests pass, as do the GPT-2 generation tests that could run. Three existing tests in that file (`test_stop_string_criteria`, `test_criterias_per_row` and `test_criterias_per_row_batched`) couldn't run because they download tokenizers and there is no network here. For the same reason I didn't run the issue's exact `distilgpt2` example; the new tests use a small tokenizer built locally instead.

**Not changed:** an empty list, `stop_strings=[]`, still raises an error, because the issue doesn't say what it should do.
~~~

Session completed.
