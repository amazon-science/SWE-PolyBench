# huggingface__transformers-18851

Local evaluation result: resolved.

Submitted patch SHA-256: `0f8e407caa4237887dfa3b318ea1826fcfd5b95fcf714aa106a2dbaee9d886fa`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; grep -rn "beam_indices" --include=*.py src tests examples | grep -v "^src/transformers/generation_utils.py" | head -120; git log --oneline -S"beam_indices" -- src tests | head
~~~

#### 2. bash

~~~
cd /testbed; grep -n "beam_indices" src/transformers/generation_utils.py; cat src/transformers/generation_beam_search.py
~~~

#### 3. bash

~~~
cd /testbed; cat tests/generation/test_generation_beam_search.py; grep -n "compute_transition\|beam_indices\|transition" -r tests/generation tests/models | head -60
~~~

**Result 1**

~~~
exit code 0, 15.2s
f719c0377 Minor typo in prose of model outputs documentation. (#18848)
fafbb57df Pin rouge_score (#18247)
e7da38f5d add a script to get time info. from GA workflow jobs (#18822)
src/transformers/generation_beam_search.py:55:            - **next_beam_indices** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Beam indices
src/transformers/generation_beam_search.py:73:        final_beam_indices (`torch.FloatTensor` of shape `(batch_size * num_beams)`):
src/transformers/generation_beam_search.py:215:        beam_indices: Optional[torch.LongTensor] = None,
src/transformers/generation_beam_search.py:234:        next_beam_indices = torch.zeros((batch_size, self.group_size), dtype=next_indices.dtype, device=device)
src/transformers/generation_beam_search.py:245:                next_beam_indices[batch_idx, :] = 0
src/transformers/generation_beam_search.py:260:                    if beam_indices is not None:
src/transformers/generation_beam_search.py:261:                        beam_index = beam_indices[batch_beam_idx]
src/transformers/generation_beam_search.py:269:                        beam_indices=beam_index,
src/transformers/generation_beam_search.py:275:                    next_beam_indices[batch_idx, beam_idx] = batch_beam_idx
src/transformers/generation_beam_search.py:297:                "next_beam_indices": next_beam_indices.view(-1),
src/transformers/generation_beam_search.py:306:        final_beam_indices: torch.LongTensor,
src/transformers/generation_beam_search.py:310:        beam_indices: Optional[torch.LongTensor] = None,
src/transformers/generation_beam_search.py:325:                beam_index = beam_indices[batch_beam_idx] if beam_indices is not None else None
src/transformers/generation_beam_search.py:326:                beam_hyp.add(final_tokens, final_score, beam_indices=beam_index)
src/transformers/generation_beam_search.py:384:                "beam_indices": indices,
src/transformers/generation_beam_search.py:526:                - **next_beam_indices** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Beam indices
src/transformers/generation_beam_search.py:548:        next_beam_indices = torch.zeros((batch_size, self.group_size), dtype=next_indices.dtype, device=device)
src/transformers/generation_beam_search.py:559:                next_beam_indices[batch_idx, :] = 0
src/transformers/generation_beam_search.py:586:                    next_beam_indices[batch_idx, beam_idx] = batch_beam_idx
src/transformers/generation_beam_search.py:599:                next_beam_indices[batch_idx],
src/transformers/generation_beam_search.py:604:            next_beam_indices[batch_idx] = new_indices
src/transformers/generation_beam_search.py:621:                "next_beam_indices": next_beam_indices.view(-1),
src/transformers/generation_beam_search.py:632:        sent_beam_indices: torch.LongTensor,
src/transformers/generation_beam_search.py:645:        orig_len = sent_beam_indices.size(0)
src/transformers/generation_beam_search.py:646:        device = sent_beam_indices.device
src/transformers/generation_beam_search.py:655:        full_hypotheses = torch.cat((input_ids[sent_beam_indices], sent_beam_tokens.unsqueeze(-1)), dim=-1)
src/transformers/generation_beam_search.py:695:                # Basically, `sent_beam_indices` often chooses very little among `input_ids` the generated sequences that
src/transformers/generation_beam_search.py:700:                # Without this step, if `sent_beam_indices` is something like [1,1], then
src/transformers/generation_beam_search.py:707:                # especially if it's not in the list of `sent_beam_indices`. But this often leads to lengthened beam
src/transformers/generation_beam_search.py:762:            sent_beam_indices = torch.cat((sent_beam_indices, new_indices))[indices]
src/transformers/generation_beam_search.py:764:        return sent_beam_scores, sent_beam_tokens, sent_beam_indices
src/transformers/generation_beam_search.py:771:        final_beam_indices: torch.LongTensor,
src/transformers/generation_beam_search.py:868:    def add(self, hyp: torch.LongTensor, sum_logprobs: float, beam_indices: Optional[torch.LongTensor] = None):
src/transformers/generation_beam_search.py:874:            self.beams.append((score, hyp, beam_indices))
src/transformers/generation_flax_utils.py:687:        def gather_beams(nested, beam_indices, batch_size, new_num_beams):
src/transformers/generation_flax_utils.py:689:            Gathers the beam slices indexed by beam_indices into new beam array.
src/transformers/generation_flax_utils.py:700:                    return tensor[batch_indices, beam_indices]
src/transformers/generation_flax_utils.py:824:            topk_beam_indices = topk_indices // vocab_size
src/transformers/generation_flax_utils.py:826:                state.running_sequences, topk_beam_indices, batch_size, beams_to_keep
src/transformers/generation_flax_utils.py:875:            next_running_indices = gather_beams(topk_beam_indices, next_topk_indices, batch_size, num_beams)
src/transformers/generation_tf_utils.py:2688:        def gather_beams(nested, beam_indices, batch_axis=0):
src/transformers/generation_tf_utils.py:2689:            """Gathers the beam slices indexed by beam_indices into new beam array."""
src/transformers/generation_tf_utils.py:2697:                gathered_tensor = tf.gather(params=tensor, indices=beam_indices, axis=1, batch_dims=1)
src/transformers/generation_tf_utils.py:2866:            topk_beam_indices = topk_indices // vocab_size
src/transformers/generation_tf_utils.py:2867:            topk_running_sequences = gather_beams(running_sequences, topk_beam_indices)
src/transformers/generation_tf_utils.py:2941:                next_running_indices = gather_beams(topk_beam_indices, next_topk_indices)
tests/generation/test_generation_utils.py:2232:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2259:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2290:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2319:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2348:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2379:            sequences=result.sequences, scores=result.scores, beam_indices=result.beam_indices
tests/generation/test_generation_beam_search.py:129:        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
tests/generation/test_generation_beam_search.py:130:        beam_indices = tuple(tuple(b) for b in beam_indices)
tests/generation/test_generation_beam_search.py:132:            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
tests/generation/test_generation_beam_search.py:143:            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
tests/generation/test_generation_beam_search.py:147:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:168:        expected_beam_indices = list(range(10))
tests/generation/test_generation_beam_search.py:175:                expected_beam_indices + [next_indices[batch_idx, 1].item()],
tests/generation/test_generation_beam_search.py:195:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:200:        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
tests/generation/test_generation_beam_search.py:201:        beam_indices = tuple(tuple(b) for b in beam_indices)
tests/generation/test_generation_beam_search.py:210:            beam_indices=beam_indices,
tests/generation/test_generation_beam_search.py:240:            beam_indices=beam_indices,
tests/generation/test_generation_beam_search.py:386:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:448:        output_indices = beam_outputs["next_beam_indices"]
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:466:        next_beam_indices = torch.zeros((batch_size, self.group_size), dtype=next_indices.dtype, device=device)
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:479:                next_beam_indices[batch_idx, :] = 0
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:503:                    next_beam_indices[batch_idx, beam_idx] = batch_beam_idx
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:523:        return next_beam_scores.view(-1), next_beam_tokens.view(-1), next_beam_indices.view(-1)
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:530:        final_beam_indices: torch.Tensor,
518bd02c9 [Generation] Fix Transition probs (#17311)
3f43d824b TF generate refactor - Beam Search (#16374)
2b5603f6a Constrained Beam Search [without disjunctive decoding] (#15416)
8d6acc6c2 [Beam Search] Correct returned beam scores (#14654)
c3c39f7e8 [Flax] Add Beam Search (#12131)
02d0e0355 Diverse beam search 2 (#9006)
a1bbcf3f6 Refactoring the generate() function (#6949)

~~~

**Result 2**

~~~
exit code 0, 0.9s
219:        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
233:    beam_indices: Optional[torch.LongTensor] = None
256:        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
281:    beam_indices: Optional[torch.LongTensor] = None
305:        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
319:    beam_indices: Optional[torch.LongTensor] = None
342:        beam_indices (`torch.LongTensor`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
365:    beam_indices: Optional[torch.LongTensor] = None
808:        beam_indices: torch.Tensor,
819:        # 2. cut beam_indices to longest beam length
820:        beam_indices_mask = beam_indices < 0
821:        max_beam_length = (1 - beam_indices_mask.long()).sum(-1).max()
822:        beam_indices = beam_indices[:, :max_beam_length]
823:        beam_indices_mask = beam_indices_mask[:, :max_beam_length]
827:        beam_indices[beam_indices_mask] = 0
829:        # 4. multiply beam_indices with vocab size to gather correctly from scores
830:        beam_sequence_indices = beam_indices * self.config.vocab_size
840:        transition_scores[beam_indices_mask] = 0
2201:        beam_indices = (
2293:                beam_indices=beam_indices,
2298:            beam_idx = beam_outputs["next_beam_indices"]
2309:                beam_indices = tuple((beam_indices[beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices))))
2328:            beam_indices=beam_indices,
2340:                    beam_indices=sequence_outputs["beam_indices"],
2352:                    beam_indices=sequence_outputs["beam_indices"],
2514:        beam_indices = (
2611:                beam_indices=beam_indices,
2615:            beam_idx = beam_outputs["next_beam_indices"]
2626:                beam_indices = tuple((beam_indices[beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices))))
2645:            beam_indices=beam_indices,
2657:                    beam_indices=sequence_outputs["beam_indices"],
2669:                    beam_indices=sequence_outputs["beam_indices"],
2826:            beam_indices = [tuple(() for _ in range(num_sub_beams * batch_size)) for _ in range(num_beam_groups)]
2828:            beam_indices = None
2934:                process_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
2942:                    beam_indices=process_beam_indices,
2946:                beam_idx = beam_outputs["next_beam_indices"]
2949:                    beam_indices[beam_group_idx] = tuple(
2950:                        beam_indices[beam_group_idx][beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices[0]))
2998:        final_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
3007:            beam_indices=final_beam_indices,
3019:                    beam_indices=sequence_outputs["beam_indices"],
3031:                    beam_indices=sequence_outputs["beam_indices"],
3295:            beam_idx = beam_outputs["next_beam_indices"]
# coding=utf-8
# Copyright 2020 The HuggingFace Inc. team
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

import warnings
from abc import ABC, abstractmethod
from collections import UserDict
from typing import List, Optional, Tuple

import numpy as np
import torch

from .generation_beam_constraints import Constraint, ConstraintListState
from .utils import add_start_docstrings


PROCESS_INPUTS_DOCSTRING = r"""
    Args:
        input_ids (`torch.LongTensor` of shape `(batch_size * num_beams, sequence_length)`):
            Indices of input sequence tokens in the vocabulary.

            Indices can be obtained using any class inheriting from [`PreTrainedTokenizer`]. See
            [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details.

            [What are input IDs?](../glossary#input-ids)
        next_scores (`torch.FloatTensor` of shape `(batch_size, 2 * num_beams)`):
            Current scores of the top `2 * num_beams` non-finished beam hypotheses.
        next_tokens (`torch.LongTensor` of shape `(batch_size, 2 * num_beams)`):
            `input_ids` of the tokens corresponding to the top `2 * num_beams` non-finished beam hypotheses.
        next_indices (`torch.LongTensor` of shape `(batch_size, 2 * num_beams)`):
            Beam indices indicating to which beam hypothesis the `next_tokens` correspond.
        pad_token_id (`int`, *optional*):
            The id of the *padding* token.
        eos_token_id (`int`, *optional*):
            The id of the *end-of-sequence* token.

    Return:
        `UserDict`: A dictionary composed of the fields as defined above:

            - **next_beam_scores** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Updated scores of all
              non-finished beams.
            - **next_beam_tokens** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Next tokens to be added
              to the non-finished beam_hypotheses.
            - **next_beam_indices** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Beam indices
              indicating to which beam the next tokens shall be added.

"""

FINALIZE_INPUTS_DOCSTRING = r"""
    Args:
        input_ids (`torch.LongTensor` of shape `(batch_
...[28820 characters omitted]...
             if advance_seq not in track_new["new_seqs"]:
                        # prevent duplicates, which are basically bound to happen in this process.
                        track_new["new_seqs"].append(advance_seq)
                        track_new["new_indices"].append(sidx + seq_idx)  # idx -> global idx across all the batches
                        track_new["new_tokens"].append(advance_token)
                        track_new["new_scores"].append(this_batch_token_scores[seq_idx].take(advance_token))
                        track_new["new_states"].append(new_state)
            elif push_progress:
                # Basically, `sent_beam_indices` often chooses very little among `input_ids` the generated sequences that
                # actually fulfill our constraints. For example, let constraints == ["loves pies"] and

                #     pre_seq_1 = "The child loves pies and" pre_seq_2 = "The child plays in the playground and"

                # Without this step, if `sent_beam_indices` is something like [1,1], then
                #     1. `pre_seq_1` won't be added to the list of (topk) hypothesis since it's not in the indices and
                #     2.  it won't be added to the list of (advance) hypothesis since it's completed already. (this is
                #         the else part of `if constraints_completed[seq_idx]`)
                #     3. it ends up simply getting removed from consideration.

                # #3 might be fine and actually desired, since it's likely that it's a low-probability output anyways,
                # especially if it's not in the list of `sent_beam_indices`. But this often leads to lengthened beam
                # search times, since completed sequences keep getting removed after all this effort for constrained
                # generation.

                # Here, we basically take `pre_seq_1` and to "push" it into the considered list of hypotheses, by simply
                # appending the next likely token in the vocabulary and adding it to the list of hypotheses.

                new_score, new_token = torch.max(this_batch_token_scores[seq_idx], 0)  # some next probable token
                advance_seq = torch.cat((pre_seq, new_token.unsqueeze(0)), -1)

                advance_state = advance_constraint_states[seq_idx]

                advance_seq = advance_seq.cpu().tolist()

                advance_state.reset(advance_seq)
                if advance_seq not in track_new["new_seqs"]:
                    # but still don't want to have duplicates
                    track_new["new_seqs"].append(advance_seq)
                    track_new["new_indices"].append(seq_idx)
                    track_new["new_tokens"].append(new_token)
                    track_new["new_scores"].append(new_score)
                    track_new["new_states"].append(advance_state)

        if len(track_new["new_indices"]) > 0:
            new_indices = torch.tensor(track_new["new_indices"]).to(device)
            new_tokens = torch.stack(track_new["new_tokens"]).to(device)
            new_scores = torch.stack(track_new["new_scores"]).to(device)

            all_states = topk_contraint_states + track_new["new_states"]
            all_tokens = torch.cat((sent_beam_tokens, new_tokens), -1)
            all_scores = torch.cat((sent_beam_scores, new_scores), -1)
            all_banks = torch.tensor([one.get_bank() for one in all_states]).to(device)

            zipped = all_banks * 100 + all_scores
            indices = zipped.sort(descending=True).indices
            sorted_banks = all_banks[indices]

            # Then we end up with {sorted among bank C}, {sorted among bank C-1}, ..., {sorted among bank 0}

            counter = -1
            cur_bank = sorted_banks[0]
            increments = []
            for bank in sorted_banks:
                if bank == cur_bank:
                    counter += 1
                else:
                    counter = 0
                    cur_bank = bank
                increments.append(counter)
            rearrangers = torch.tensor(np.argsort(increments, kind="mergesort"))

            indices = indices[rearrangers][:orig_len]

            sent_beam_scores = all_scores[indices]
            sent_beam_tokens = all_tokens[indices]
            sent_beam_indices = torch.cat((sent_beam_indices, new_indices))[indices]

        return sent_beam_scores, sent_beam_tokens, sent_beam_indices

    def finalize(
        self,
        input_ids: torch.LongTensor,
        final_beam_scores: torch.FloatTensor,
        final_beam_tokens: torch.LongTensor,
        final_beam_indices: torch.LongTensor,
        max_length: int,
        pad_token_id: Optional[int] = None,
        eos_token_id: Optional[int] = None,
    ) -> Tuple[torch.LongTensor]:
        batch_size = len(self._beam_hyps)

        # finalize all open beam hypotheses and add to generated hypotheses
        for batch_idx, beam_hyp in enumerate(self._beam_hyps):
            if self._done[batch_idx]:
                continue

            # all open beam hypotheses are added to the beam hypothesis
            # beam hypothesis class automatically keeps the best beams

            ids_collect = []
            for beam_id in range(self.num_beams):
                batch_beam_idx = batch_idx * self.num_beams + beam_id
                final_score = final_beam_scores[batch_beam_idx].item()
                final_tokens = input_ids[batch_beam_idx]

                completes_constraint = self.check_completes_constraints(final_tokens.cpu().tolist())
                if completes_constraint:
                    beam_hyp.add(final_tokens, final_score)
                    ids_collect.append(beam_id)

            # due to overly complex constraints or other factors, sometimes we can't gaurantee a successful
            # generation. In these cases we simply return the highest scoring outputs.
            if len(ids_collect) < self.num_beam_hyps_to_keep:
                for beam_id in range(self.num_beams):
                    if beam_id not in ids_collect:
                        batch_beam_idx = batch_idx * self.num_beams + beam_id
                        final_score = final_beam_scores[batch_beam_idx].item()
                        final_tokens = input_ids[batch_beam_idx]
                        beam_hyp.add(final_tokens, final_score)
                    if len(ids_collect) >= self.num_beam_hyps_to_keep:
                        break

        # select the best hypotheses
        sent_lengths = input_ids.new(batch_size * self.num_beam_hyps_to_keep)
        best = []
        best_scores = torch.zeros(batch_size * self.num_beam_hyps_to_keep, device=self.device, dtype=torch.float32)

        # retrieve best hypotheses
        for i, beam_hyp in enumerate(self._beam_hyps):
            sorted_hyps = sorted(beam_hyp.beams, key=lambda x: x[0])
            for j in range(self.num_beam_hyps_to_keep):
                best_hyp_tuple = sorted_hyps.pop()
                best_score = best_hyp_tuple[0]
                best_hyp = best_hyp_tuple[1]
                sent_lengths[self.num_beam_hyps_to_keep * i + j] = len(best_hyp)

                # append to lists
                best.append(best_hyp)
                best_scores[i * self.num_beam_hyps_to_keep + j] = best_score

        # prepare for adding eos
        sent_lengths_max = sent_lengths.max().item() + 1

        sent_max_len = min(sent_lengths_max, max_length) if max_length is not None else sent_lengths_max
        decoded: torch.LongTensor = input_ids.new(batch_size * self.num_beam_hyps_to_keep, sent_max_len)
        # shorter batches are padded if needed
        if sent_lengths.min().item() != sent_lengths.max().item():
            assert pad_token_id is not None, "`pad_token_id` has to be defined"
            decoded.fill_(pad_token_id)

        # fill with hypotheses and eos_token_id if the latter fits in
        for i, hypo in enumerate(best):
            decoded[i, : sent_lengths[i]] = hypo
            if sent_lengths[i] < sent_max_len:
                decoded[i, sent_lengths[i]] = eos_token_id

        return UserDict(
            {
                "sequences": decoded,
                "sequence_scores": best_scores,
            }
        )


class BeamHypotheses:
    def __init__(self, num_beams: int, length_penalty: float, early_stopping: bool):
        """
        Initialize n-best list of hypotheses.
        """
        self.length_penalty = length_penalty
        self.early_stopping = early_stopping
        self.num_beams = num_beams
        self.beams = []
        self.worst_score = 1e9

    def __len__(self):
        """
        Number of hypotheses in the list.
        """
        return len(self.beams)

    def add(self, hyp: torch.LongTensor, sum_logprobs: float, beam_indices: Optional[torch.LongTensor] = None):
        """
        Add a new hypothesis to the list.
        """
        score = sum_logprobs / (hyp.shape[-1] ** self.length_penalty)
        if len(self) < self.num_beams or score > self.worst_score:
            self.beams.append((score, hyp, beam_indices))
            if len(self) > self.num_beams:
                sorted_next_scores = sorted([(s, idx) for idx, (s, _, _) in enumerate(self.beams)])
                del self.beams[sorted_next_scores[0][1]]
                self.worst_score = sorted_next_scores[1][0]
            else:
                self.worst_score = min(score, self.worst_score)

    def is_done(self, best_sum_logprobs: float, cur_len: int) -> bool:
        """
        If there are enough hypotheses and that none of the hypotheses being generated can become better than the worst
        one in the heap, then we are done with this sentence.
        """

        if len(self) < self.num_beams:
            return False
        elif self.early_stopping:
            return True
        else:
            cur_score = best_sum_logprobs / cur_len**self.length_penalty
            ret = self.worst_score >= cur_score
            return ret

~~~

**Result 3**

~~~
exit code 0, 1.2s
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


import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, torch_device

from ..test_modeling_common import floats_tensor, ids_tensor


if is_torch_available():
    import torch

    from transformers.generation_beam_constraints import DisjunctiveConstraint, PhrasalConstraint
    from transformers.generation_beam_search import BeamHypotheses, BeamSearchScorer, ConstrainedBeamSearchScorer


class BeamSearchTester:
    def __init__(
        self,
        parent,
        batch_size=3,
        sequence_length=10,
        vocab_size=99,
        pad_token_id=0,
        max_length=20,
        num_beams=4,
        length_penalty=2.0,
        do_early_stopping=True,
        num_beam_hyps_to_keep=2,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.sequence_length = sequence_length
        self.vocab_size = vocab_size
        self.pad_token_id = pad_token_id
        self.max_length = max_length
        self.num_beams = num_beams
        self.length_penalty = length_penalty
        self.do_early_stopping = do_early_stopping
        self.num_beam_hyps_to_keep = num_beam_hyps_to_keep

        # cannot be randomely generated
        self.eos_token_id = vocab_size + 1

    def prepare_beam_scorer(self, **kwargs):
        return BeamSearchScorer(
            batch_size=kwargs.get("batch_size", self.batch_size),
            num_beams=kwargs.get("num_beams", self.num_beams),
            device=torch_device,
            length_penalty=kwargs.get("length_penalty", self.length_penalty),
            do_early_stopping=kwargs.get("do_early_stopping", self.do_early_stopping),
            num_beam_hyps_to_keep=kwargs.get("num_beam_hyps_to_keep", self.num_beam_hyps_to_keep),
        )

    def prepare_inputs(self):
        input_ids = ids_tensor((self.batch_size * self.num_beams, self.sequence_length), self.vocab_size)
        next_tokens = ids_tensor((self.batch_size, 2 * self.num_beams), self.vocab_size).to(torch_device)
        next_indices = ids_tensor((self.batch_size, 2 * self.num_beams), self.num_beams).to(torch_device)
        next_scores, _ = (-floats_tensor((self.batch_size, 2 * self.num_beams)).to(torch_device)).sort(descending=True)
        return (input_ids, next_tokens, next_indices, next_scores)

    def check_beam_hypotheses(self, input_ids, *args):
        # check that correct number of beam hypotheses is set in beam scorer
        beam_scorer = self.prepare_beam_scorer(do_early_stopping=True)
        beam_hyp = beam_scorer._beam_hyps[0]

        self.parent.assertEqual(len(beam_scorer._beam_hyps), self.batch_size)

        # check correct type
        self.parent.assertTrue(isinstance(beam_hyp, BeamHypotheses))

        # check that num_beams is correctly set
        self.parent.assertEqual(beam_hyp.num_beams, self.num_beams)

        # check for early stopping deactivated
        for beam_idx in range(self.num_beams):
            beam_hyp.add(input_ids[beam_idx], -10.0)

        # if early stopping True -> score does not matter
        self.parent.assertTrue(beam_hyp.is_done(-10.0, 5))

        # re-init
        beam_scorer = self.prepare_beam_scorer(do_early_stopping=False)
        beam_hyp = beam_scorer._beam_hyps[0]

        # add `num_beams + 1` beams to change `worst_score`
        for beam_idx in range(self.num_beams + 1):
            beam_hyp.add(input_ids[beam_idx], -10.0 + float(beam_idx))

        # -10.0 is removed => -9.0 is worst score
        self.parent.assertAlmostEqual(beam_hyp.worst_score, -9.0 / (self.sequence_length**beam_hyp.length_penalty))

        # -5.0 is better than worst score => should not be finished
        self.parent.assertFalse(beam_hyp.is_done(-5.0, self.sequence_length))

        # -20.0 is worse than worst score => should be finished
        self.parent.assertTrue(beam_hyp.is_done(-20.0, self.sequence_length))

    def check_beam_scorer_update(self, input_ids, next_tokens, next_indices, next_scores):
        # check too many eos tokens
        beam_scorer = self.prepare_beam_scorer()

        tokens = next_tokens.clone()
        tokens[0, :] = self.eos_token_id

        with self.parent.assertRaises(ValueError):
            beam_scorer.process(input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id)

        # check all batches are done
        beam_scorer = self.prepare_beam_scorer()

        tokens = next_tokens.clone()
        tokens[:, : self.num_beams] = self.eos_token_id
        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
        beam_indices = tuple(tuple(b) for b in beam_indices)
        beam_scorer.process(
            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
        )
        # beam scorer should be done
        self.parent.assertTrue(beam_scorer.is_done)

        # check
        beam_scorer = self.prepare_beam_scorer()

        tokens = next_tokens.clone()
        tokens[:, 1] = self.eos_token_id
        beam_outputs = beam_scorer.process(
            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
        )
        output_scores = beam_outputs["next_beam_scores"]
        output_tokens = beam_outputs["next_beam_tokens"]
        output_indices = beam_outputs["next_bea
...[14567 characters omitted]...
batch_size` x `max_length`
        self.parent.assertListEqual(list(sequences.shape), [self.batch_size, max_length])
        self.parent.assertListEqual(list(sequence_scores.shape), [self.batch_size])

        # check sequence_scores
        self.parent.assertFalse((sequence_scores > 0).any().item())

        # first batch has to finish with eos_token
        self.parent.assertEqual(sequences[0, -1].item(), self.eos_token_id)

        # other batches cannot finish with eos token
        self.parent.assertNotEqual(sequences[1, -1].item(), self.eos_token_id)
        self.parent.assertNotEqual(sequences[2, -1].item(), self.eos_token_id)

        # test that the constraint is indeed fulfilled
        for output, constraint in [(s, c) for s in sequences for c in constraints]:
            forced_token_ids = constraint.token_ids
            if isinstance(forced_token_ids[0], list):
                # disjunctive case
                flag = False
                for token_ids in forced_token_ids:
                    if self._check_sequence_inside_sequence(output, token_ids):
                        flag = True
                        break
                self.parent.assertEqual(flag, True)
            else:
                self.parent.assertEqual(self._check_sequence_inside_sequence(output, forced_token_ids), True)

        # now test that if `num_beam_hyps_to_keep` is 3 => all beams are returned

        # constrained_beam_scorer.num_beam_hyps_to_keep = self.num_beams
        constrained_beam_scorer = self.prepare_constrained_beam_scorer(
            num_beam_hyps_to_keep=self.num_beams, length_penalty=1.0, do_early_stopping=False
        )

        sequence_output = constrained_beam_scorer.finalize(
            input_ids,
            output_scores,
            output_tokens,
            output_indices,
            pad_token_id=self.pad_token_id,
            eos_token_id=self.eos_token_id,
            max_length=max_length,
        )
        sequences = sequence_output["sequences"]
        sequence_scores = sequence_output["sequence_scores"]

        self.parent.assertListEqual(list(sequences.shape), [self.num_beams * self.batch_size, max_length])
        self.parent.assertListEqual(list(sequence_scores.shape), [self.num_beams * self.batch_size])

    def _check_sequence_inside_sequence(self, tensor_1, tensor_2):
        # check if tensor_1 inside tensor_2 or tensor_2 inside tensor_1.
        # set to same device. we don't care what device.

        if not isinstance(tensor_1, list):
            tensor_1 = tensor_1.cpu().tolist()
        if not isinstance(tensor_2, list):
            tensor_2 = tensor_2.cpu().tolist()

        in_order = len(tensor_1) <= len(tensor_2)
        longer = tensor_2 if in_order else tensor_1
        shorter = tensor_1 if in_order else tensor_2

        flag = False
        chunk_size = len(shorter)
        for chunk_idx in range(len(longer) - chunk_size + 1):
            subseq = longer[chunk_idx : chunk_idx + chunk_size]
            if subseq == shorter:
                flag = True
                break

        return flag


@require_torch
class BeamSearchTest(unittest.TestCase):
    def setUp(self):
        self.beam_search_tester = BeamSearchTester(self)

    def test_beam_hypotheses(self):
        inputs = self.beam_search_tester.prepare_inputs()
        self.beam_search_tester.check_beam_hypotheses(*inputs)

    def test_beam_scorer_update(self):
        inputs = self.beam_search_tester.prepare_inputs()
        self.beam_search_tester.check_beam_scorer_update(*inputs)

    def test_beam_scorer_finalize(self):
        inputs = self.beam_search_tester.prepare_inputs()
        self.beam_search_tester.check_beam_scores_finalize(*inputs)


@require_torch
class ConstrainedBeamSearchTest(unittest.TestCase):
    def setUp(self):
        self.constrained_beam_search_tester = ConstrainedBeamSearchTester(self)

    def test_constrained_beam_hypotheses(self):
        inputs = self.constrained_beam_search_tester.prepare_inputs()
        self.constrained_beam_search_tester.check_beam_hypotheses(*inputs)

    def test_constrained_beam_scorer_update(self):
        inputs = self.constrained_beam_search_tester.prepare_inputs()
        self.constrained_beam_search_tester.check_constrained_beam_scorer_update(*inputs)

    def test_constrained_beam_scorer_finalize(self):
        inputs = self.constrained_beam_search_tester.prepare_inputs()
        self.constrained_beam_search_tester.check_constrained_beam_scorer_finalize(*inputs)
tests/generation/test_generation_utils.py:2210:    def test_transition_scores_beam_search_encoder_decoder(self):
tests/generation/test_generation_utils.py:2231:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2232:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2234:        transition_scores_sum = transition_scores.sum(-1)
tests/generation/test_generation_utils.py:2236:        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))
tests/generation/test_generation_utils.py:2238:    def test_transition_scores_beam_search_encoder_decoder_with_eos(self):
tests/generation/test_generation_utils.py:2258:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2259:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2261:        transition_scores_sum = transition_scores.sum(-1)
tests/generation/test_generation_utils.py:2263:        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))
tests/generation/test_generation_utils.py:2265:    def test_transition_scores_beam_search_decoder_only(self):
tests/generation/test_generation_utils.py:2289:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2290:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2292:        transition_scores_sum = transition_scores.sum(-1)
tests/generation/test_generation_utils.py:2294:        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))
tests/generation/test_generation_utils.py:2296:    def test_transition_scores_beam_sample_encoder_decoder(self):
tests/generation/test_generation_utils.py:2318:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2319:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2321:        transition_scores_sum = transition_scores.sum(-1)
tests/generation/test_generation_utils.py:2323:        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))
tests/generation/test_generation_utils.py:2325:    def test_transition_scores_group_beam_search_encoder_decoder(self):
tests/generation/test_generation_utils.py:2347:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2348:            outputs.sequences, outputs.scores, outputs.beam_indices
tests/generation/test_generation_utils.py:2350:        transition_scores_sum = transition_scores.sum(-1)
tests/generation/test_generation_utils.py:2352:        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))
tests/generation/test_generation_utils.py:2355:    def test_transition_scores_early_stopping(self):
tests/generation/test_generation_utils.py:2357:        # transition scores are computed correctly for varying `num_return_sequences`,
tests/generation/test_generation_utils.py:2378:        transition_scores = model.compute_transition_beam_scores(
tests/generation/test_generation_utils.py:2379:            sequences=result.sequences, scores=result.scores, beam_indices=result.beam_indices
tests/generation/test_generation_utils.py:2382:        sum_transition_scores = torch.sum(transition_scores, dim=1)
tests/generation/test_generation_utils.py:2384:        self.assertListEqual(sum_transition_scores.cpu().tolist(), result.sequences_scores.cpu().tolist())
tests/generation/test_generation_beam_search.py:129:        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
tests/generation/test_generation_beam_search.py:130:        beam_indices = tuple(tuple(b) for b in beam_indices)
tests/generation/test_generation_beam_search.py:132:            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
tests/generation/test_generation_beam_search.py:143:            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
tests/generation/test_generation_beam_search.py:147:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:168:        expected_beam_indices = list(range(10))
tests/generation/test_generation_beam_search.py:175:                expected_beam_indices + [next_indices[batch_idx, 1].item()],
tests/generation/test_generation_beam_search.py:195:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:200:        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
tests/generation/test_generation_beam_search.py:201:        beam_indices = tuple(tuple(b) for b in beam_indices)
tests/generation/test_generation_beam_search.py:210:            beam_indices=beam_indices,
tests/generation/test_generation_beam_search.py:240:            beam_indices=beam_indices,
tests/generation/test_generation_beam_search.py:386:        output_indices = beam_outputs["next_beam_indices"]
tests/generation/test_generation_beam_search.py:448:        output_indices = beam_outputs["next_beam_indices"]

~~~

#### 4. view

~~~
{
 "path": "/testbed/src/transformers/generation_beam_search.py",
 "start": 60,
 "end": 390
}
~~~

#### 5. view

~~~
{
 "path": "/testbed/src/transformers/generation_beam_search.py",
 "start": 480,
 "end": 695
}
~~~

**Result 4**

~~~
/testbed/src/transformers/generation_beam_search.py, lines 60-390 of 895
60	FINALIZE_INPUTS_DOCSTRING = r"""
61	    Args:
62	        input_ids (`torch.LongTensor` of shape `(batch_size * num_beams, sequence_length)`):
63	            Indices of input sequence tokens in the vocabulary.
64
65	            Indices can be obtained using any class inheriting from [`PreTrainedTokenizer`]. See
66	            [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details.
67
68	            [What are input IDs?](../glossary#input-ids)
69	        final_beam_scores (`torch.FloatTensor` of shape `(batch_size * num_beams)`):
70	            The final scores of all non-finished beams.
71	        final_beam_tokens (`torch.FloatTensor` of shape `(batch_size * num_beams)`):
72	            The last tokens to be added to the non-finished beam_hypotheses.
73	        final_beam_indices (`torch.FloatTensor` of shape `(batch_size * num_beams)`):
74	            The beam indices indicating to which beam the `final_beam_tokens` shall be added.
75	        pad_token_id (`int`, *optional*):
76	            The id of the *padding* token.
77	        eos_token_id (`int`, *optional*):
78	            The id of the *end-of-sequence* token.
79
80	    Return:
81	        `torch.LongTensor` of shape `(batch_size * num_return_sequences, sequence_length)`: The generated sequences.
82	        The second dimension (sequence_length) is either equal to `max_length` or shorter if all batches finished early
83	        due to the `eos_token_id`.
84
85	"""
86
87
88	class BeamScorer(ABC):
89	    """
90	    Abstract base class for all beam scorers that are used for [`~PreTrainedModel.beam_search`] and
91	    [`~PreTrainedModel.beam_sample`].
92	    """
93
94	    @abstractmethod
95	    @add_start_docstrings(PROCESS_INPUTS_DOCSTRING)
96	    def process(
97	        self,
98	        input_ids: torch.LongTensor,
99	        next_scores: torch.FloatTensor,
100	        next_tokens: torch.LongTensor,
101	        next_indices: torch.LongTensor,
102	        **kwargs
103	    ) -> Tuple[torch.Tensor]:
104	        raise NotImplementedError("This is an abstract method.")
105
106	    @abstractmethod
107	    @add_start_docstrings(FINALIZE_INPUTS_DOCSTRING)
108	    def finalize(
109	        self,
110	        input_ids: torch.LongTensor,
111	        next_scores: torch.FloatTensor,
112	        next_tokens: torch.LongTensor,
113	        next_indices: torch.LongTensor,
114	        max_length: int,
115	        **kwargs
116	    ) -> torch.LongTensor:
117	        raise NotImplementedError("This is an abstract method.")
118
119
120	class BeamSearchScorer(BeamScorer):
121	    r"""
122	    [`BeamScorer`] implementing standard beam search decoding.
123
124	    Adapted in part from [Facebook's XLM beam search
125	    code](https://github.com/facebookresearch/XLM/blob/9e6f6814d17be4fe5b15f2e6c43eb2b2d76daeb4/src/model/transformer.py#L529).
126
127	    Reference for the diverse beam search algorithm and implementation [Ashwin Kalyan's DBS
128	    implementation](https://github.com/ashwinkalyan/dbs/blob/master/dbs/beam_utils.lua)
129
130	    Args:
131	        batch_size (`int`):
132	            Batch Size of `input_ids` for which standard beam search decoding is run in parallel.
133	        max_length (`int`):
134	            The maximum length of the sequence to be generated.
135	        num_beams (`int`):
136	            Number of beams for beam search.
137	        device (`torch.device`):
138	            Defines the device type (*e.g.*, `"cpu"` or `"cuda"`) on which this instance of `BeamSearchScorer` will be
139	            allocated.
140	        length_penalty (`float`, *optional*, defaults to 1.0):
141	            Exponential penalty to the length. 1.0 means no penalty. Set to values < 1.0 in order to encourage the
142	            model to generate shorter sequences, to a value > 1.0 in order to encourage the model to produce longer
143	            sequences.
144	        do_early_stopping (`bool`, *optional*, defaults to `False`):
145	            Whether to stop the beam search when at least `num_beams` sentences are finished per batch or not.
146	        num_beam_hyps_to_keep (`int`, *optional*, defaults to 1):
147	            The number of beam hypotheses that shall be returned upon calling
148	            [`~transformer.BeamSearchScorer.finalize`].
149	        num_beam_groups (`int`):
150	            Number of groups to divide `num_beams` into in order to ensure diversity among different groups of beams.
151	            See [this paper](https://arxiv.org/pdf/1610.02424.pdf) for more details.
152	    """
153
154	    def __init__(
155	        self,
156	        batch_size: int,
157	        num_beams: int,
158	        device: torch.device,
159	        length_penalty: Optional[float] = 1.0,
160	        do_early_stopping: Optional[bool] = False,
161	        num_beam_hyps_to_keep: Optional[int] = 1,
162	        num_beam_groups: Optional[int] = 1,
163	        **kwargs,
164	    ):
165	        self.num_beams = num_beams
166	        self.device = device
167	        self.length_penalty = length_penalty
168	        self.do_early_stopping = do_early_stopping
169	        self.num_beam_hyps_to_keep = num_beam_hyps_to_keep
170	        self.num_beam_groups = num_beam_groups
171	        self.group_size = self.num_beams // self.num_beam_groups
172
173	        self._is_init = False
174	        self._beam_hyps = [
175	            BeamHypotheses(
176	                num_beams=self.num_beams,
177	                length_penalty=self.length_penalty,
178	                early_stopping=self.do_early_stopping,
179	            )
180	            for _ in range(batch_size)
181	        ]
182	        self._done = torch.tensor([False for _ in range(batch_size)], dtype=torch.bool, device=self.device)
183
184	        if not isinstance(num_beams, int) or num_beams <= 1:
185	            raise ValueError(
186	                f"`num_beams` has to be an integer strictly greater than 1, but is {num_beams}. For `num_beams` == 1,"
187	                " one should make use of `greedy_search` instead."
188	            )
189
190	        if not isinstance(num_beam_groups, int) or (num_beam_groups > num_beams) or (num_beams % num_beam_groups != 0):
191	            raise ValueError(
192	                "`num_beam_groups` has to be an integer smaller or equal than `num_beams` and `num_beams` has to be"
193	                f" divisible by `num_beam_groups`, but is {num_beam_groups} with `num_beams` being {num_beams}."
194	            )
195
196	        if "max_length" in kwargs:
197	            warnings.warn(
198	                "Passing `max_length` to BeamSearchScorer is deprecated and has no effect. "
199	                "`max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`"
200	                ", or `group_beam_search(...)`."
201	            )
202
203	    @property
204	    def is_done(self) -> bool:
205	        return self._done.all()
206
207	    def process(
208	        self,
209	        input_ids: torch.LongTensor,
210	        next_scores: torch.FloatTensor,
211	        next_tokens: torch.LongTensor,
212	        next_indices: torch.LongTensor,
213	        pad_token_id: Optional[int] = None,
214	        eos_token_id: Optional[int] = None,
215	        beam_indices: Optional[torch.LongTensor] = None,
216	    ) -> Tuple[torch.Tensor]:
217	        cur_len = input_ids.shape[-1]
218	        batch_size = len(self._beam_hyps)
219	        if not (batch_size == (input_ids.shape[0] // self.group_size)):
220	            if self.num_beam_groups > 1:
221	                raise ValueError(
222	                    f"A group beam size of {input_ids.shape[0]} is used as the input, but a group beam "
223	                    f"size of {self.group_size} is expected by the beam scorer."
224	                )
225	            else:
226	                raise ValueError(
227	                    f"A beam size of {input_ids.shape[0]} is used as the input, but a beam size of "
228	                    f"{self.group_size} is expected by the beam scorer."
229	                )
230
231	        device = input_ids.device
232	        next_beam_scores = torch.zeros((batch_size, self.group_size), dtype=next_scores.dtype, device=device)
233	        next_beam_tokens = torch.zeros((batch_size, self.group_size), dtype=next_tokens.dtype, device=device)
234	        next_beam_indices = torch.zeros((batch_size, self.group_size), dtype=next_indices.dtype, device=device)
235
236	        for batch_idx, beam_hyp in enumerate(self._beam_hyps):
237	            if self._done[batch_idx]:
238	                if self.num_beams < len(beam_hyp):
239	                    raise ValueError(f"Batch can only be done if at least {self.num_beams} beams have been generated")
240	                if eos_token_id is None or pad_token_id is None:
241	                    raise ValueError("Generated beams >= num_beams -> eos_token_id and pad_token have to be defined")
242	                # pad the batch
243	                next_beam_scores[batch_idx, :] = 0
244	                next_beam_tokens[batch_idx, :] = pad_token_id
245	                next_beam_indices[batch_idx, :] = 0
246	                continue
247
248	            # next tokens for this sentence
249	            beam_idx = 0
250	            for beam_token_rank, (next_token, next_score, next_index) in enumerate(
251	                zip(next_tokens[batch_idx], next_scores[batch_idx], next_indices[batch_idx])
252	            ):
253	                batch_beam_idx = batch_idx * self.group_size + next_index
254	                # add to generated hypotheses if end of sentence
255	                if (eos_token_id is not None) and (next_token.item() == eos_token_id):
256	                    # if beam_token does not belong to top num_beams tokens, it should not be added
257	                    is_beam_token_worse_than_top_num_beams = beam_token_rank >= self.group_size
258	                    if is_beam_token_worse_than_top_num_beams:
259	                        continue
260	                    if beam_indices is not None:
261	                        beam_index = beam_indices[batch_beam_idx]
262	                        beam_index = beam_index + (next_index,)
263	                    else:
264	                        beam_index = None
265
266	                    beam_hyp.add(
267	                        input_ids[batch_beam_idx].clone(),
268	                        next_score.item(),
269	                        beam_indices=beam_index,
270	                    )
271	                else:
272	                    # add next predicted token since it is not eos_token
273	                    next_beam_scores[batch_idx, beam_idx] = next_score
274	                    next_beam_tokens[batch_idx, beam_idx] = next_token
275	                    next_beam_indices[batch_idx, beam_idx] = batch_beam_idx
276	                    beam_idx += 1
277
278	                # once the beam for next step is full, don't add more tokens to it.
279	                if beam_idx == self.group_size:
280	                    break
281
282	            if beam_idx < self.group_size:
283	                raise ValueError(
284	                    f"At most {self.group_size} tokens in {next_tokens[batch_idx]} can be equal to `eos_token_id:"
285	                    f" {eos_token_id}`. Make sure {next_tokens[batch_idx]} are corrected."
286	                )
287
288	            # Check if we are done so that we can save a pad step if all(done)
289	            self._done[batch_idx] = self._done[batch_idx] or beam_hyp.is_done(
290	                next_scores[batch_idx].max().item(), cur_len
291	            )
292
293	        return UserDict(
294	            {
295	                "next_beam_scores": next_beam_scores.view(-1),
296	                "next_beam_tokens": next_beam_tokens.view(-1),
297	                "next_beam_indices": next_beam_indices.view(-1),
298	            }
299	        )
300
301	    def finalize(
302	        self,
303	        input_ids: torch.LongTensor,
304	        final_beam_scores: torch.FloatTensor,
305	        final_beam_tokens: torch.LongTensor,
306	        final_beam_indices: torch.LongTensor,
307	        max_length: int,
308	        pad_token_id: Optional[int] = None,
309	        eos_token_id: Optional[int] = None,
310	        beam_indices: Optional[torch.LongTensor] = None,
311	    ) -> Tuple[torch.LongTensor]:
312	        batch_size = len(self._beam_hyps)
313
314	        # finalize all open beam hypotheses and add to generated hypotheses
315	        for batch_idx, beam_hyp in enumerate(self._beam_hyps):
316	            if self._done[batch_idx]:
317	                continue
318
319	            # all open beam hypotheses are added to the beam hypothesis
320	            # beam hypothesis class automatically keeps the best beams
321	            for beam_id in range(self.num_beams):
322	                batch_beam_idx = batch_idx * self.num_beams + beam_id
323	                final_score = final_beam_scores[batch_beam_idx].item()
324	                final_tokens = input_ids[batch_beam_idx]
325	                beam_index = beam_indices[batch_beam_idx] if beam_indices is not None else None
326	                beam_hyp.add(final_tokens, final_score, beam_indices=beam_index)
327
328	        # select the best hypotheses
329	        sent_lengths = input_ids.new(batch_size * self.num_beam_hyps_to_keep)
330	        best = []
331	        best_indices = []
332	        best_scores = torch.zeros(batch_size * self.num_beam_hyps_to_keep, device=self.device, dtype=torch.float32)
333
334	        # retrieve best hypotheses
335	        for i, beam_hyp in enumerate(self._beam_hyps):
336	            sorted_hyps = sorted(beam_hyp.beams, key=lambda x: x[0])
337	            for j in range(self.num_beam_hyps_to_keep):
338	                best_hyp_tuple = sorted_hyps.pop()
339	                best_score = best_hyp_tuple[0]
340	                best_hyp = best_hyp_tuple[1]
341	                best_index = best_hyp_tuple[2]
342	                sent_lengths[self.num_beam_hyps_to_keep * i + j] = len(best_hyp)
343
344	                # append hyp to lists
345	                best.append(best_hyp)
346
347	                # append indices to list
348	                best_indices.append(best_index)
349
350	                best_scores[i * self.num_beam_hyps_to_keep + j] = best_score
351
352	        # prepare for adding eos
353	        sent_lengths_max = sent_lengths.max().item() + 1
354	        sent_max_len = min(sent_lengths_max, max_length) if max_length is not None else sent_lengths_max
355	        decoded: torch.LongTensor = input_ids.new(batch_size * self.num_beam_hyps_to_keep, sent_max_len)
356
357	        if len(best_indices) > 0 and best_indices[0] is not None:
358	            indices: torch.LongTensor = input_ids.new(batch_size * self.num_beam_hyps_to_keep, sent_max_len)
359	        else:
360	            indices = None
361
362	        # shorter batches are padded if needed
363	        if sent_lengths.min().item() != sent_lengths.max().item():
364	            assert pad_token_id is not None, "`pad_token_id` has to be defined"
365	            decoded.fill_(pad_token_id)
366
367	        if indices is not None:
368	            indices.fill_(-1)
369
370	        # fill with hypotheses and eos_token_id if the latter fits in
371	        for i, (hypo, best_idx) in enumerate(zip(best, best_indices)):
372	            decoded[i, : sent_lengths[i]] = hypo
373
374	            if indices is not None:
375	                indices[i, : len(best_idx)] = torch.tensor(best_idx)
376
377	            if sent_lengths[i] < sent_max_len:
378	                decoded[i, sent_lengths[i]] = eos_token_id
379
380	        return UserDict(
381	            {
382	                "sequences": decoded,
383	                "sequence_scores": best_scores,
384	                "beam_indices": indices,
385	            }
386	        )
387
388
389	class ConstrainedBeamSearchScorer(BeamScorer):
390	    r"""
~~~

**Result 5**

~~~
/testbed/src/transformers/generation_beam_search.py, lines 480-695 of 895
480	        new_state = self.make_constraint_states(1)[0]
481	        new_state.reset(sequence)
482	        return new_state.completed
483
484	    def process(
485	        self,
486	        input_ids: torch.LongTensor,
487	        next_scores: torch.FloatTensor,
488	        next_tokens: torch.LongTensor,
489	        next_indices: torch.LongTensor,
490	        scores_for_all_vocab: torch.FloatTensor,
491	        pad_token_id: Optional[int] = None,
492	        eos_token_id: Optional[int] = None,
493	    ) -> Tuple[torch.Tensor]:
494	        r"""
495	        Args:
496	            input_ids (`torch.LongTensor` of shape `(batch_size * num_beams, sequence_length)`):
497	                Indices of input sequence tokens in the vocabulary.
498
499	                Indices can be obtained using any class inheriting from [`PreTrainedTokenizer`]. See
500	                [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details.
501
502	                [What are input IDs?](../glossary#input-ids)
503	            next_scores (`torch.FloatTensor` of shape `(batch_size, 2 * num_beams)`):
504	                Current scores of the top `2 * num_beams` non-finished beam hypotheses.
505	            next_tokens (`torch.LongTensor` of shape `(batch_size, 2 * num_beams)`):
506	                `input_ids` of the tokens corresponding to the top `2 * num_beams` non-finished beam hypotheses.
507	            next_indices (`torch.LongTensor` of shape `(batch_size, 2 * num_beams)`):
508	                Beam indices indicating to which beam hypothesis the `next_tokens` correspond.
509	            scores_for_all_vocab (`torch.FloatTensor` of shape `(batch_size * num_beams, sequence_length)`):
510	                The scores of all tokens in the vocabulary for each of the beam hypotheses.
511	            pad_token_id (`int`, *optional*):
512	                The id of the *padding* token.
513	            eos_token_id (`int`, *optional*):
514	                The id of the *end-of-sequence* token.
515
516	        Return:
517	            `UserDict`: A dictionary composed of the fields as defined above:
518
519	                - **next_beam_scores** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Updated scores of
520	                  all
521	                non-finished beams.
522
523	                - **next_beam_tokens** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Next tokens to be
524	                  added
525	                to the non-finished beam_hypotheses.
526	                - **next_beam_indices** (`torch.FloatTensor` of shape `(batch_size * num_beams)`) -- Beam indices
527	                indicating to which beam the next tokens shall be added.
528	        """
529
530	        cur_len = input_ids.shape[-1]
531	        batch_size = len(self._beam_hyps)
532	        if not (batch_size == (input_ids.shape[0] // self.group_size)):
533	            if self.num_beam_groups > 1:
534	                raise ValueError(
535	                    f"A group beam size of {input_ids.shape[0]} is used as the input, but a group beam "
536	                    f"size of {self.group_size} is expected by the beam scorer."
537	                )
538	            else:
539	                raise ValueError(
540	                    f"A beam size of {input_ids.shape[0]} is used as the input, but a beam size of "
541	                    f"{self.group_size} is expected by the beam scorer."
542	                )
543
544	        device = input_ids.device
545
546	        next_beam_scores = torch.zeros((batch_size, self.group_size), dtype=next_scores.dtype, device=device)
547	        next_beam_tokens = torch.zeros((batch_size, self.group_size), dtype=next_tokens.dtype, device=device)
548	        next_beam_indices = torch.zeros((batch_size, self.group_size), dtype=next_indices.dtype, device=device)
549
550	        for batch_idx, beam_hyp in enumerate(self._beam_hyps):
551	            if self._done[batch_idx]:
552	                if self.num_beams < len(beam_hyp):
553	                    raise ValueError(f"Batch can only be done if at least {self.num_beams} beams have been generated")
554	                if eos_token_id is None or pad_token_id is None:
555	                    raise ValueError("Generated beams >= num_beams -> eos_token_id and pad_token have to be defined")
556	                # pad the batch
557	                next_beam_scores[batch_idx, :] = 0
558	                next_beam_tokens[batch_idx, :] = pad_token_id
559	                next_beam_indices[batch_idx, :] = 0
560	                continue
561
562	            # next tokens for this sentence.
563	            beam_idx = 0
564	            for beam_token_rank, (next_token, next_score, next_index) in enumerate(
565	                zip(next_tokens[batch_idx], next_scores[batch_idx], next_indices[batch_idx])
566	            ):
567	                batch_beam_idx = batch_idx * self.group_size + next_index
568	                # add to generated hypotheses if end of sentence
569	                if (eos_token_id is not None) and (next_token.item() == eos_token_id):
570
571	                    # if beam_token does not belong to top num_beams tokens, it should not be added
572	                    is_beam_token_worse_than_top_num_beams = beam_token_rank >= self.group_size
573	                    if is_beam_token_worse_than_top_num_beams:
574	                        continue
575
576	                    completes_constraint = self.check_completes_constraints(input_ids[batch_beam_idx].cpu().tolist())
577	                    if completes_constraint:
578	                        beam_hyp.add(
579	                            input_ids[batch_beam_idx].clone(),
580	                            next_score.item(),
581	                        )
582	                else:
583	                    # add next predicted token since it is not eos_token
584	                    next_beam_scores[batch_idx, beam_idx] = next_score
585	                    next_beam_tokens[batch_idx, beam_idx] = next_token
586	                    next_beam_indices[batch_idx, beam_idx] = batch_beam_idx
587	                    beam_idx += 1
588
589	                # once the beam for next step is full, don't add more tokens to it.
590	                if beam_idx == self.group_size:
591	                    break
592
593	            new_scores, new_tokens, new_indices = self.step_sentence_constraint(
594	                batch_idx,
595	                input_ids,
596	                scores_for_all_vocab,
597	                next_beam_scores[batch_idx],
598	                next_beam_tokens[batch_idx],
599	                next_beam_indices[batch_idx],
600	            )
601
602	            next_beam_scores[batch_idx] = new_scores
603	            next_beam_tokens[batch_idx] = new_tokens
604	            next_beam_indices[batch_idx] = new_indices
605
606	            if beam_idx < self.group_size:
607	                raise ValueError(
608	                    f"At most {self.group_size} tokens in {next_tokens[batch_idx]} can be equal to `eos_token_id:"
609	                    f" {eos_token_id}`. Make sure {next_tokens[batch_idx]} are corrected."
610	                )
611
612	            # Check if we are done so that we can save a pad step if all(done)
613	            self._done[batch_idx] = self._done[batch_idx] or beam_hyp.is_done(
614	                next_scores[batch_idx].max().item(), cur_len
615	            )
616
617	        return UserDict(
618	            {
619	                "next_beam_scores": next_beam_scores.view(-1),
620	                "next_beam_tokens": next_beam_tokens.view(-1),
621	                "next_beam_indices": next_beam_indices.view(-1),
622	            }
623	        )
624
625	    def step_sentence_constraint(
626	        self,
627	        batch_idx: int,
628	        input_ids: torch.LongTensor,
629	        vocab_scores: torch.FloatTensor,
630	        sent_beam_scores: torch.FloatTensor,
631	        sent_beam_tokens: torch.LongTensor,
632	        sent_beam_indices: torch.LongTensor,
633	        push_progress: bool = False,
634	    ):
635	        # sent_beam_tokens are the next {num_beams} number of tokens that are under consideration for this beam
636	        # (candidate next tokens)
637
638	        # 1. Adding "advance_tokens"
639	        #     using ConstraintStateList.advance(), we propose new tokens to be added into this "candidate list" that will
640	        #     advance us in fulfilling the constraints.
641
642	        # 2. Selecting best candidates such that we end up with highest probable candidates
643	        #     that fulfill our constraints.
644
645	        orig_len = sent_beam_indices.size(0)
646	        device = sent_beam_indices.device
647
648	        # initialize states
649	        topk_contraint_states = self.make_constraint_states(orig_len)
650	        advance_constraint_states = self.make_constraint_states(orig_len)
651
652	        sidx, eidx = batch_idx * orig_len, (batch_idx + 1) * orig_len
653	        this_batch_input_ids = input_ids[sidx:eidx]
654	        this_batch_token_scores = vocab_scores[sidx:eidx]
655	        full_hypotheses = torch.cat((input_ids[sent_beam_indices], sent_beam_tokens.unsqueeze(-1)), dim=-1)
656
657	        # need to make new hypothesis that advance the constraints
658	        track_new = {
659	            "new_seqs": full_hypotheses.tolist(),
660	            "new_states": [],
661	            "new_indices": [],
662	            "new_tokens": [],
663	            "new_scores": [],
664	        }
665	        for seq_idx, pre_seq in enumerate(this_batch_input_ids):
666	            # pre_seq = ith sequence generated before this step.
667
668	            # input_ids -> (topk) generic beam search best model next tokens
669	            #           -> (advance) constraints forcing the next token
670	            # either way, we need to sort them into "banks" later, so store a "ConstraintListState" for all types of
671	            # hypotheses.
672
673	            topk_state = topk_contraint_states[seq_idx]
674	            topk_state.reset(full_hypotheses[seq_idx].cpu().tolist())
675
676	            advance_state = advance_constraint_states[seq_idx]
677	            advance_state.reset(pre_seq.cpu().tolist())
678
679	            if not advance_state.completed:
680	                advance_tokens = torch.LongTensor(advance_state.advance()).to(device)
681	                for advance_token in advance_tokens:
682	                    # since adding each `advance_token` leads to a different hypothesis, create new state instance.
683	                    new_state = advance_state.copy(stateful=True)
684	                    new_state.add(advance_token.cpu().tolist())
685
686	                    advance_seq = torch.cat((pre_seq, advance_token.unsqueeze(0)), -1).cpu().tolist()
687	                    if advance_seq not in track_new["new_seqs"]:
688	                        # prevent duplicates, which are basically bound to happen in this process.
689	                        track_new["new_seqs"].append(advance_seq)
690	                        track_new["new_indices"].append(sidx + seq_idx)  # idx -> global idx across all the batches
691	                        track_new["new_tokens"].append(advance_token)
692	                        track_new["new_scores"].append(this_batch_token_scores[seq_idx].take(advance_token))
693	                        track_new["new_states"].append(new_state)
694	            elif push_progress:
695	                # Basically, `sent_beam_indices` often chooses very little among `input_ids` the generated sequences that
~~~

#### 6. bash

~~~
cd /testbed; sed -n 800,845p src/transformers/generation_utils.py; echo =====BS; sed -n 2190,2365p src/transformers/generation_utils.py; echo ====SAMPLE; sed -n 2570,2650p src/transformers/generation_utils.py
~~~

#### 7. bash

~~~
cd /testbed; echo ====GROUP; sed -n 2800,3045p src/transformers/generation_utils.py
~~~

#### 8. bash

~~~
cd /testbed; echo ====CONSTR; sed -n 3165,3370p src/transformers/generation_utils.py
~~~

**Result 6**

~~~
exit code 0, 1.5s
                    )
        default_list.extend(custom_list)
        return default_list

    def compute_transition_beam_scores(
        self,
        sequences: torch.Tensor,
        scores: Tuple[torch.Tensor],
        beam_indices: torch.Tensor,
        eos_token_id: int = None,
    ):
        """compute the transition probabilities of sequences given generation
        scores and beam indices"""

        # 1. reshape scores as [vocab_size * batch_size, # generation steps]
        # with batch_size being 2 * vocab_size and # generation steps being
        # seq_len - input_length
        scores = torch.stack(scores).reshape(len(scores), -1).transpose(0, 1)

        # 2. cut beam_indices to longest beam length
        beam_indices_mask = beam_indices < 0
        max_beam_length = (1 - beam_indices_mask.long()).sum(-1).max()
        beam_indices = beam_indices[:, :max_beam_length]
        beam_indices_mask = beam_indices_mask[:, :max_beam_length]

        # 3. Set indices of beams that finished early to 0
        # such indices will be masked correctly afterwards
        beam_indices[beam_indices_mask] = 0

        # 4. multiply beam_indices with vocab size to gather correctly from scores
        beam_sequence_indices = beam_indices * self.config.vocab_size

        # 5. Define which indices contributed to scores
        cut_idx = sequences.shape[-1] - max_beam_length
        indices = sequences[:, cut_idx:] + beam_sequence_indices

        # 6. Compute scores
        transition_scores = scores.gather(0, indices)

        # 7. Mask out transition_scores of beams that stopped early
        transition_scores[beam_indices_mask] = 0

        return transition_scores

    def _validate_model_kwargs(self, model_kwargs: Dict[str, Any]):
        """Validates model kwargs for generation. Generate argument typos will also be caught here."""
=====BS
        num_beams = beam_scorer.num_beams

        batch_beam_size, cur_len = input_ids.shape

        if num_beams * batch_size != batch_beam_size:
            raise ValueError(
                f"Batch dimension of `input_ids` should be {num_beams * batch_size}, but is {batch_beam_size}."
            )

        # init attention / hidden states / scores tuples
        scores = () if (return_dict_in_generate and output_scores) else None
        beam_indices = (
            tuple(() for _ in range(batch_beam_size)) if (return_dict_in_generate and output_scores) else None
        )
        decoder_attentions = () if (return_dict_in_generate and output_attentions) else None
        cross_attentions = () if (return_dict_in_generate and output_attentions) else None
        decoder_hidden_states = () if (return_dict_in_generate and output_hidden_states) else None

        # if model is an encoder-decoder, retrieve encoder attention weights and hidden states
        if return_dict_in_generate and self.config.is_encoder_decoder:
            encoder_attentions = model_kwargs["encoder_outputs"].get("attentions") if output_attentions else None
            encoder_hidden_states = (
                model_kwargs["encoder_outputs"].get("hidden_states") if output_hidden_states else None
            )

        beam_scores = torch.zeros((batch_size, num_beams), dtype=torch.float, device=input_ids.device)
        beam_scores[:, 1:] = -1e9
        beam_scores = beam_scores.view((batch_size * num_beams,))

        this_peer_finished = False  # used by synced_gpus only
        while True:

            if synced_gpus:
                # Under synced_gpus the `forward` call must continue until all gpus complete their sequence.
                # The following logic allows an early break if all peers finished generating their sequence
                this_peer_finished_flag = torch.tensor(0.0 if this_peer_finished else 1.0).to(input_ids.device)
                # send 0.0 if we finished, 1.0 otherwise
                dist.all_reduce(this_peer_finished_flag, op=dist.ReduceOp.SUM)
                # did all peers finish? the reduced sum will be 0.0 then
                if this_peer_finished_flag.item() == 0.0:
                    break

            model_inputs = self.prepare_inputs_for_generation(input_ids, **model_kwargs)

            outputs = self(
                **model_inputs,
                return_dict=True,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
            )

            if synced_gpus and this_peer_finished:
                cur_len = cur_len + 1
                continue  # don't waste resources running the code we don't need

            next_token_logits = outputs.logits[:, -1, :]
            # hack: adjust tokens for Marian. For Marian we have to make sure that the `pad_token_id`
            # cannot be generated both before and after the `nn.functional.log_softmax` operation.
            next_token_logits = self.adjust_logits_during_generation(next_token_logits, cur_len=cur_len)
            next_token_scores = nn.functional.log_softmax(
                next_token_logits, dim=-1
            )  # (batch_size * num_beams, vocab_size)

            next_token_scores_processed = logits_processor(input_ids, next_token_scores)
            next_token_scores = next_token_scores_processed + beam_scores[:, None].expand_as(next_token_scores)

            # Store scores, attentions and hidden_states when required
            if return_dict_in_generate:
                if output_scores:
                    scores += (next_token_scores_processed,)
                if output_attentions:
                    decoder_attentions += (
                        (outputs.decoder_attentions,) if self.config.is_encoder_decoder else (outputs.attentions,)
                    )
                    if self.config.is_encoder_decoder:
                        cross_attentions += (outputs.cross_attentions,)

                if output_hidden_states:
                    decoder_hidden_states += (
                        (outputs.decoder_hidden_states,)
                        if self.config.is_encoder_decoder
                        else (outputs.hidden_states,)
                    )

            # reshape for beam search
            vocab_size = next_token_scores.shape[-1]
            next_token_scores = next_token_scores.view(batch_size, num_beams * vocab_size)

            next_token_scores, next_tokens = torch.topk(
                next_token_scores, 2 * num_beams, dim=1, largest=True, sorted=True
            )

            next_indices = torch_int_div(next_tokens, vocab_size)
            next_tokens = next_tokens % vocab_size

            # stateless
            beam_outputs = beam_scorer.process(
                input_ids,
                next_token_scores,
                next_tokens,
                next_indices,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                beam_indices=beam_indices,
            )

            beam_scores = beam_outputs["next_beam_scores"]
            beam_next_tokens = beam_outputs["next_beam_tokens"]
            beam_idx = beam_outputs["next_beam_indices"]

            input_ids = torch.cat([input_ids[beam_idx, :], beam_next_tokens.unsqueeze(-1)], dim=-1)

            model_kwargs = self._update_model_kwargs_for_generation(
                outputs, model_kwargs, is_encoder_decoder=self.config.is_encoder_decoder
            )
            if model_kwargs["past"] is not None:
                model_kwargs["past"] = self._reorder_cache(model_kwargs["past"], beam_idx)

            if return_dict_in_generate and output_scores:
                beam_indices = tuple((beam_indices[beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices))))

            # increase cur_len
            cur_len = cur_len + 1

            if beam_scorer.is_done or stopping_criteria(input_ids, scores):
                if not synced_gpus:
                    break
                else:
                    this_peer_finished = True

        sequence_outputs = beam_scorer.finalize(
            input_ids,
            beam_scores,
            next_tokens,
            next_indices,
            pad_token_id=pad_token_id,
            eos_token_id=eos_token_id,
            max_length=stopping_criteria.max_length,
            beam_indices=beam_indices,
        )

        if return_dict_in_generate:
            if not output_scores:
                sequence_outputs["sequence_scores"] = None

            if self.config.is_encoder_decoder:
                return BeamSearchEncoderDecoderOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    beam_indices=sequence_outputs["beam_indices"],
                    encoder_attentions=encoder_attentions,
                    encoder_hidden_states=encoder_hidden_states,
                    decoder_attentions=decoder_attentions,
                    cross_attentions=cross_attentions,
                    decoder_hidden_states=decoder_hidden_states,
                )
            else:
                return BeamSearchDecoderOnlyOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    beam_indices=sequence_outputs["beam_indices"],
                    attentions=decoder_attentions,
                    hidden_states=decoder_hidden_states,
                )
        else:
            return sequence_outputs["sequences"]

    def beam_sample(
        self,
        input_ids: torch.LongTensor,
        beam_scorer: BeamScorer,
        logits_processor: Optional[LogitsProcessorList] = None,
        stopping_criteria: Optional[StoppingCriteriaList] = None,
        logits_warper: Optional[LogitsProcessorList] = None,
====SAMPLE
            # Store scores, attentions and hidden_states when required
            if return_dict_in_generate:
                if output_scores:
                    scores += (logits_warper(input_ids, next_token_scores_processed),)
                if output_attentions:
                    decoder_attentions += (
                        (outputs.decoder_attentions,) if self.config.is_encoder_decoder else (outputs.attentions,)
                    )
                    if self.config.is_encoder_decoder:
                        cross_attentions += (outputs.cross_attentions,)

                if output_hidden_states:
                    decoder_hidden_states += (
                        (outputs.decoder_hidden_states,)
                        if self.config.is_encoder_decoder
                        else (outputs.hidden_states,)
                    )

            # reshape for beam search
            vocab_size = next_token_scores.shape[-1]
            next_token_scores = next_token_scores.view(batch_size, num_beams * vocab_size)

            probs = nn.functional.softmax(next_token_scores, dim=-1)

            next_tokens = torch.multinomial(probs, num_samples=2 * num_beams)
            next_token_scores = torch.gather(next_token_scores, -1, next_tokens)

            next_token_scores, _indices = torch.sort(next_token_scores, descending=True, dim=1)
            next_tokens = torch.gather(next_tokens, -1, _indices)

            next_indices = torch_int_div(next_tokens, vocab_size)
            next_tokens = next_tokens % vocab_size

            # stateless
            beam_outputs = beam_scorer.process(
                input_ids,
                next_token_scores,
                next_tokens,
                next_indices,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                beam_indices=beam_indices,
            )
            beam_scores = beam_outputs["next_beam_scores"]
            beam_next_tokens = beam_outputs["next_beam_tokens"]
            beam_idx = beam_outputs["next_beam_indices"]

            input_ids = torch.cat([input_ids[beam_idx, :], beam_next_tokens.unsqueeze(-1)], dim=-1)

            model_kwargs = self._update_model_kwargs_for_generation(
                outputs, model_kwargs, is_encoder_decoder=self.config.is_encoder_decoder
            )
            if model_kwargs["past"] is not None:
                model_kwargs["past"] = self._reorder_cache(model_kwargs["past"], beam_idx)

            if return_dict_in_generate and output_scores:
                beam_indices = tuple((beam_indices[beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices))))

            # increase cur_len
            cur_len = cur_len + 1

            if beam_scorer.is_done or stopping_criteria(input_ids, scores):
                if not synced_gpus:
                    break
                else:
                    this_peer_finished = True

        sequence_outputs = beam_scorer.finalize(
            input_ids,
            beam_scores,
            next_tokens,
            next_indices,
            pad_token_id=pad_token_id,
            eos_token_id=eos_token_id,
            max_length=stopping_criteria.max_length,
            beam_indices=beam_indices,
        )

        if return_dict_in_generate:
            if not output_scores:
                sequence_outputs["sequence_scores"] = None

~~~

#### 9. bash

~~~
cd /testbed; sed -n 120,265p tests/generation/test_generation_beam_search.py; echo; echo =====UTILS; sed -n 2205,2390p tests/generation/test_generation_utils.py
~~~

#### 10. bash

~~~
cd /testbed; git show 518bd02c9 --stat; git show 518bd02c9 -- tests | head -300; grep -rn "\.process(\|\.finalize(\|BeamScorer" --include=*.py src examples | grep -v "^src/transformers/generation_"
~~~

**Result 7**

~~~
exit code 0, 0.9s
====GROUP
            warnings.warn(
                "`max_length` is deprecated in this function, use"
                " `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
                UserWarning,
            )
            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
        pad_token_id = pad_token_id if pad_token_id is not None else self.config.pad_token_id
        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id
        output_scores = output_scores if output_scores is not None else self.config.output_scores
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict_in_generate = (
            return_dict_in_generate if return_dict_in_generate is not None else self.config.return_dict_in_generate
        )

        batch_size = len(beam_scorer._beam_hyps)
        num_beams = beam_scorer.num_beams
        num_beam_groups = beam_scorer.num_beam_groups
        num_sub_beams = num_beams // num_beam_groups
        device = input_ids.device

        batch_beam_size, cur_len = input_ids.shape

        if return_dict_in_generate and output_scores:
            beam_indices = [tuple(() for _ in range(num_sub_beams * batch_size)) for _ in range(num_beam_groups)]
        else:
            beam_indices = None

        if num_beams * batch_size != batch_beam_size:
            raise ValueError(
                f"Batch dimension of `input_ids` should be {num_beams * batch_size}, but is {batch_beam_size}."
            )

        # init attention / hidden states / scores tuples
        scores = () if (return_dict_in_generate and output_scores) else None
        decoder_attentions = () if (return_dict_in_generate and output_attentions) else None
        cross_attentions = () if (return_dict_in_generate and output_attentions) else None
        decoder_hidden_states = () if (return_dict_in_generate and output_hidden_states) else None

        # if model is an encoder-decoder, retrieve encoder attention weights and hidden states
        if return_dict_in_generate and self.config.is_encoder_decoder:
            encoder_attentions = model_kwargs["encoder_outputs"].get("attentions") if output_attentions else None
            encoder_hidden_states = (
                model_kwargs["encoder_outputs"].get("hidden_states") if output_hidden_states else None
            )

        beam_scores = torch.full((batch_size, num_beams), -1e9, dtype=torch.float, device=device)
        # initialise score of first beam of each group with 0 and the rest with 1e-9. This ensures that the beams in
        # the same group don't produce same tokens everytime.
        beam_scores[:, ::num_sub_beams] = 0
        beam_scores = beam_scores.view((batch_size * num_beams,))

        this_peer_finished = False  # used by synced_gpus only
        while True:

            if synced_gpus:
                # Under synced_gpus the `forward` call must continue until all gpus complete their sequence.
                # The following logic allows an early break if all peers finished generating their sequence
                this_peer_finished_flag = torch.tensor(0.0 if this_peer_finished else 1.0).to(input_ids.device)
                # send 0.0 if we finished, 1.0 otherwise
                dist.all_reduce(this_peer_finished_flag, op=dist.ReduceOp.SUM)
                # did all peers finish? the reduced sum will be 0.0 then
                if this_peer_finished_flag.item() == 0.0:
                    break

            # predicted tokens in cur_len step
            current_tokens = torch.zeros(batch_size * num_beams, dtype=input_ids.dtype, device=device)

            # indices which will form the beams in the next time step
            reordering_indices = torch.zeros(batch_size * num_beams, dtype=torch.long, device=device)

            # do one decoder step on all beams of all sentences in batch
            model_inputs = self.prepare_inputs_for_generation(input_ids, **model_kwargs)
            outputs = self(
                **model_inputs,
                return_dict=True,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
            )

            if synced_gpus and this_peer_finished:
                cur_len = cur_len + 1
                continue  # don't waste resources running the code we don't need

            if output_scores:
                processed_score = torch.zeros_like(outputs.logits[:, -1, :])

            for beam_group_idx in range(num_beam_groups):
                group_start_idx = beam_group_idx * num_sub_beams
                group_end_idx = min(group_start_idx + num_sub_beams, num_beams)
                group_size = group_end_idx - group_start_idx

                # indices of beams of current group among all sentences in batch
                batch_group_indices = []

                for batch_idx in range(batch_size):
                    batch_group_indices.extend(
                        [batch_idx * num_beams + idx for idx in range(group_start_idx, group_end_idx)]
                    )
                group_input_ids = input_ids[batch_group_indices]

                # select outputs of beams of current group only
                next_token_logits = outputs.logits[batch_group_indices, -1, :]

                # hack: adjust tokens for Marian. For Marian we have to make sure that the `pad_token_id`
                # cannot be generated both before and after the `nn.functional.log_softmax` operation.
                next_token_logits = self.adjust_logits_during_generation(next_token_logits, cur_len=cur_len)
                next_token_scores = nn.functional.log_softmax(
                    next_token_logits, dim=-1
                )  # (batch_size * group_size, vocab_size)
                vocab_size = next_token_scores.shape[-1]

                next_token_scores_processed = logits_processor(
                    group_input_ids, next_token_scores, current_tokens=current_tokens, beam_group_idx=beam_group_idx
                )
                next_token_scores = next_token_scores_processed + beam_scores[batch_group_indices].unsqueeze(-1)
                next_token_scores = next_token_scores.expand_as(next_token_scores_processed)

                if output_scores:
                    processed_score[batch_group_indices] = next_token_scores_processed

                # reshape for beam search
                next_token_scores = next_token_scores.view(batch_size, group_size * vocab_size)

                next_token_scores, next_tokens = torch.topk(
                    next_token_scores, 2 * group_size, dim=1, largest=True, sorted=True
                )

                next_indices = torch_int_div(next_tokens, vocab_size)
                next_tokens = next_tokens % vocab_size

                # stateless
                process_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
                beam_outputs = beam_scorer.process(
                    group_input_ids,
                    next_token_scores,
                    next_tokens,
                    next_indices,
                    pad_token_id=pad_token_id,
                    eos_token_id=eos_token_id,
                    beam_indices=process_beam_indices,
                )
                beam_scores[batch_group_indices] = beam_outputs["next_beam_scores"]
                beam_next_tokens = beam_outputs["next_beam_tokens"]
                beam_idx = beam_outputs["next_beam_indices"]

                if return_dict_in_generate and output_scores:
                    beam_indices[beam_group_idx] = tuple(
                        beam_indices[beam_group_idx][beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices[0]))
                    )

                input_ids[batch_group_indices] = group_input_ids[beam_idx]
                group_input_ids = torch.cat([group_input_ids[beam_idx, :], beam_next_tokens.unsqueeze(-1)], dim=-1)
                current_tokens[batch_group_indices] = group_input_ids[:, -1]

                # (beam_idx // group_size) -> batch_idx
                # (beam_idx % group_size) -> offset of idx inside the group
                reordering_indices[batch_group_indices] = (
                    num_beams * torch_int_div(beam_idx, group_size) + group_start_idx + (beam_idx % group_size)
                )

            # Store scores, attentions and hidden_states when required
            if return_dict_in_generate:
                if output_scores:
                    scores += (processed_score,)
                if output_attentions:
                    decoder_attentions += (
                        (outputs.decoder_attentions,) if self.config.is_encoder_decoder else (outputs.attentions,)
                    )
                    if self.config.is_encoder_decoder:
                        cross_attentions += (outputs.cross_attentions,)

                if output_hidden_states:
                    decoder_hidden_states += (
                        (outputs.decoder_hidden_states,)
                        if self.config.is_encoder_decoder
                        else (outputs.hidden_states,)
                    )

            input_ids = torch.cat([input_ids, current_tokens.unsqueeze(-1)], dim=-1)

            model_kwargs = self._update_model_kwargs_for_generation(
                outputs, model_kwargs, is_encoder_decoder=self.config.is_encoder_decoder
            )
            if model_kwargs["past"] is not None:
                model_kwargs["past"] = self._reorder_cache(model_kwargs["past"], reordering_indices)

            # increase cur_len
            cur_len = cur_len + 1

            if beam_scorer.is_done or stopping_criteria(input_ids, scores):
                if not synced_gpus:
                    break
                else:
                    this_peer_finished = True

        final_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
        sequence_outputs = beam_scorer.finalize(
            input_ids,
            beam_scores,
            next_tokens,
            next_indices,
            pad_token_id=pad_token_id,
            eos_token_id=eos_token_id,
            max_length=stopping_criteria.max_length,
            beam_indices=final_beam_indices,
        )

        if return_dict_in_generate:
            if not output_scores:
                sequence_outputs["sequence_scores"] = None

            if self.config.is_encoder_decoder:
                return BeamSearchEncoderDecoderOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    beam_indices=sequence_outputs["beam_indices"],
                    encoder_attentions=encoder_attentions,
                    encoder_hidden_states=encoder_hidden_states,
                    decoder_attentions=decoder_attentions,
                    cross_attentions=cross_attentions,
                    decoder_hidden_states=decoder_hidden_states,
                )
            else:
                return BeamSearchDecoderOnlyOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    beam_indices=sequence_outputs["beam_indices"],
                    attentions=decoder_attentions,
                    hidden_states=decoder_hidden_states,
                )
        else:
            return sequence_outputs["sequences"]

    def constrained_beam_search(
        self,
        input_ids: torch.LongTensor,
        constrained_beam_scorer: ConstrainedBeamSearchScorer,
        logits_processor: Optional[LogitsProcessorList] = None,
        stopping_criteria: Optional[StoppingCriteriaList] = None,
        max_length: Optional[int] = None,
        pad_token_id: Optional[int] = None,

~~~

**Result 8**

~~~
exit code 0, 0.9s
====CONSTR
        logits_processor = logits_processor if logits_processor is not None else LogitsProcessorList()
        stopping_criteria = stopping_criteria if stopping_criteria is not None else StoppingCriteriaList()
        if max_length is not None:
            warnings.warn(
                "`max_length` is deprecated in this function, use"
                " `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
                UserWarning,
            )
            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
        if len(stopping_criteria) == 0:
            warnings.warn("You don't have defined any stopping_criteria, this will likely loop forever", UserWarning)
        pad_token_id = pad_token_id if pad_token_id is not None else self.config.pad_token_id
        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id
        output_scores = output_scores if output_scores is not None else self.config.output_scores
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict_in_generate = (
            return_dict_in_generate if return_dict_in_generate is not None else self.config.return_dict_in_generate
        )

        # init attention / hidden states / scores tuples
        scores = () if (return_dict_in_generate and output_scores) else None
        decoder_attentions = () if (return_dict_in_generate and output_attentions) else None
        cross_attentions = () if (return_dict_in_generate and output_attentions) else None
        decoder_hidden_states = () if (return_dict_in_generate and output_hidden_states) else None

        # if model is an encoder-decoder, retrieve encoder attention weights and hidden states
        if return_dict_in_generate and self.config.is_encoder_decoder:
            encoder_attentions = model_kwargs["encoder_outputs"].get("attentions") if output_attentions else None
            encoder_hidden_states = (
                model_kwargs["encoder_outputs"].get("hidden_states") if output_hidden_states else None
            )

        batch_size = len(constrained_beam_scorer._beam_hyps)
        num_beams = constrained_beam_scorer.num_beams

        batch_beam_size, cur_len = input_ids.shape

        if num_beams * batch_size != batch_beam_size:
            raise ValueError(
                f"Batch dimension of `input_ids` should be {num_beams * batch_size}, but is {batch_beam_size}."
            )

        beam_scores = torch.zeros((batch_size, num_beams), dtype=torch.float, device=input_ids.device)
        beam_scores[:, 1:] = -1e9
        beam_scores = beam_scores.view((batch_size * num_beams,))

        this_peer_finished = False  # used by synced_gpus only
        while True:

            if synced_gpus:
                # Under synced_gpus the `forward` call must continue until all gpus complete their sequence.
                # The following logic allows an early break if all peers finished generating their sequence
                this_peer_finished_flag = torch.tensor(0.0 if this_peer_finished else 1.0).to(input_ids.device)
                # send 0.0 if we finished, 1.0 otherwise
                dist.all_reduce(this_peer_finished_flag, op=dist.ReduceOp.SUM)
                # did all peers finish? the reduced sum will be 0.0 then
                if this_peer_finished_flag.item() == 0.0:
                    break

            model_inputs = self.prepare_inputs_for_generation(input_ids, **model_kwargs)

            outputs = self(
                **model_inputs,
                return_dict=True,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
            )

            if synced_gpus and this_peer_finished:
                cur_len = cur_len + 1
                continue  # don't waste resources running the code we don't need

            next_token_logits = outputs.logits[:, -1, :]
            # hack: adjust tokens for Marian. For Marian we have to make sure that the `pad_token_id`
            # cannot be generated both before and after the `nn.functional.log_softmax` operation.
            next_token_logits = self.adjust_logits_during_generation(next_token_logits, cur_len=cur_len)
            next_token_scores = nn.functional.log_softmax(
                next_token_logits, dim=-1
            )  # (batch_size * num_beams, vocab_size)

            next_token_scores_processed = logits_processor(input_ids, next_token_scores)

            next_token_scores = next_token_scores_processed + beam_scores[:, None].expand_as(next_token_scores)

            scores_for_all_vocab = next_token_scores.clone()

            # Store scores, attentions and hidden_states when required
            if return_dict_in_generate:
                if output_scores:
                    scores += (next_token_scores,)
                if output_attentions:
                    decoder_attentions += (
                        (outputs.decoder_attentions,) if self.config.is_encoder_decoder else (outputs.attentions,)
                    )
                    if self.config.is_encoder_decoder:
                        cross_attentions += (outputs.cross_attentions,)

                if output_hidden_states:
                    decoder_hidden_states += (
                        (outputs.decoder_hidden_states,)
                        if self.config.is_encoder_decoder
                        else (outputs.hidden_states,)
                    )

            # reshape for beam search
            vocab_size = next_token_scores.shape[-1]
            next_token_scores = next_token_scores.view(batch_size, num_beams * vocab_size)

            next_token_scores, next_tokens = torch.topk(
                next_token_scores, 2 * num_beams, dim=1, largest=True, sorted=True
            )

            next_indices = (next_tokens / vocab_size).long()
            next_tokens = next_tokens % vocab_size

            # stateless
            beam_outputs = constrained_beam_scorer.process(
                input_ids,
                next_token_scores,
                next_tokens,
                next_indices,
                scores_for_all_vocab,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
            )
            beam_scores = beam_outputs["next_beam_scores"]
            beam_next_tokens = beam_outputs["next_beam_tokens"]
            beam_idx = beam_outputs["next_beam_indices"]

            input_ids = torch.cat([input_ids[beam_idx, :], beam_next_tokens.unsqueeze(-1)], dim=-1)
            model_kwargs = self._update_model_kwargs_for_generation(
                outputs, model_kwargs, is_encoder_decoder=self.config.is_encoder_decoder
            )
            if model_kwargs["past"] is not None:
                model_kwargs["past"] = self._reorder_cache(model_kwargs["past"], beam_idx)

            # increase cur_len
            cur_len = cur_len + 1

            if constrained_beam_scorer.is_done or stopping_criteria(input_ids, scores):
                if not synced_gpus:
                    break
                else:
                    this_peer_finished = True

        sequence_outputs = constrained_beam_scorer.finalize(
            input_ids,
            beam_scores,
            next_tokens,
            next_indices,
            pad_token_id=pad_token_id,
            eos_token_id=eos_token_id,
            max_length=stopping_criteria.max_length,
        )

        if return_dict_in_generate:
            if not output_scores:
                sequence_outputs["sequence_scores"] = None
            if self.config.is_encoder_decoder:
                return BeamSearchEncoderDecoderOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    encoder_attentions=encoder_attentions,
                    encoder_hidden_states=encoder_hidden_states,
                    decoder_attentions=decoder_attentions,
                    cross_attentions=cross_attentions,
                    decoder_hidden_states=decoder_hidden_states,
                )
            else:
                return BeamSearchDecoderOnlyOutput(
                    sequences=sequence_outputs["sequences"],
                    sequences_scores=sequence_outputs["sequence_scores"],
                    scores=scores,
                    attentions=decoder_attentions,
                    hidden_states=decoder_hidden_states,
                )
        else:
            return sequence_outputs["sequences"]


def top_k_top_p_filtering(
    logits: torch.FloatTensor,
    top_k: int = 0,
    top_p: float = 1.0,
    filter_value: float = -float("Inf"),
    min_tokens_to_keep: int = 1,
) -> torch.FloatTensor:
    """
    Filter a distribution of logits using top-k and/or nucleus (top-p) filtering

    Args:
        logits: logits distribution shape (batch size, vocabulary size)
        top_k (`int`, *optional*, defaults to 0):
            If > 0, only keep the top k tokens with highest probability (top-k filtering)
        top_p (`float`, *optional*, defaults to 1.0):
            If < 1.0, only keep the top tokens with cumulative probability >= top_p (nucleus filtering). Nucleus
            filtering is described in Holtzman et al. (http://arxiv.org/abs/1904.09751)
        min_tokens_to_keep (`int`, *optional*, defaults to 1):
            Minimumber of tokens we keep per batch example in the output.

    From: https://gist.github.com/thomwolf/1a5a29f6962089e871b94cbd09daf317
    """

~~~

**Result 9**

~~~
exit code 0, 1.5s

        with self.parent.assertRaises(ValueError):
            beam_scorer.process(input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id)

        # check all batches are done
        beam_scorer = self.prepare_beam_scorer()

        tokens = next_tokens.clone()
        tokens[:, : self.num_beams] = self.eos_token_id
        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
        beam_indices = tuple(tuple(b) for b in beam_indices)
        beam_scorer.process(
            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
        )
        # beam scorer should be done
        self.parent.assertTrue(beam_scorer.is_done)

        # check
        beam_scorer = self.prepare_beam_scorer()

        tokens = next_tokens.clone()
        tokens[:, 1] = self.eos_token_id
        beam_outputs = beam_scorer.process(
            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
        )
        output_scores = beam_outputs["next_beam_scores"]
        output_tokens = beam_outputs["next_beam_tokens"]
        output_indices = beam_outputs["next_beam_indices"]

        def cut_expected_tensor(tensor):
            return torch.cat([tensor[:, :1], tensor[:, 2 : self.num_beams + 1]], dim=1).flatten()

        # check all outptus
        # cut out id of eos token and take best `num_beams` outputs
        expected_output_tokens = cut_expected_tensor(tokens)
        expected_output_scores = cut_expected_tensor(next_scores)

        # add num_beams * batch_idx
        expected_output_indices = (
            cut_expected_tensor(next_indices)
            + (torch.arange(self.num_beams * self.batch_size, device=torch_device) // self.num_beams) * self.num_beams
        )

        self.parent.assertListEqual(expected_output_tokens.tolist(), output_tokens.tolist())
        self.parent.assertListEqual(expected_output_indices.tolist(), output_indices.tolist())
        self.parent.assertTrue(torch.allclose(expected_output_scores, output_scores, atol=1e-3))

        # make sure ids of eos token are correctly saved in beam_hyps of beam scorer
        expected_beam_indices = list(range(10))
        for batch_idx in range(self.batch_size):
            correct_idx = batch_idx * self.num_beams + next_indices[batch_idx, 1]
            self.parent.assertListEqual(
                input_ids[correct_idx].tolist(), beam_scorer._beam_hyps[batch_idx].beams[0][1].tolist()
            )
            self.parent.assertListEqual(
                expected_beam_indices + [next_indices[batch_idx, 1].item()],
                torch.tensor(beam_scorer._beam_hyps[batch_idx].beams[0][2]).tolist(),
            )

    def check_beam_scores_finalize(self, input_ids, next_tokens, next_indices, next_scores):
        # max_length should be only one more than current input_ids to check that eos is correctly appended
        max_length = self.sequence_length + 1
        beam_scorer = self.prepare_beam_scorer(num_beam_hyps_to_keep=1, length_penalty=1.0, do_early_stopping=False)

        # update beams and append to input_ids
        tokens = next_tokens.clone()
        # first batch, first output has to finish with eos token id since scores are correctly sorted
        tokens[0, 0] = self.eos_token_id
        # make sure corresponding score is as good as possible to surely be picked first
        next_scores[0, 0] = 0.0
        beam_outputs = beam_scorer.process(
            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id
        )
        output_scores = beam_outputs["next_beam_scores"]
        output_tokens = beam_outputs["next_beam_tokens"]
        output_indices = beam_outputs["next_beam_indices"]

        input_ids = torch.cat([input_ids[output_indices, :], output_tokens.unsqueeze(-1)], dim=-1)

        # finalize
        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
        beam_indices = tuple(tuple(b) for b in beam_indices)
        sequence_output = beam_scorer.finalize(
            input_ids,
            output_scores,
            output_tokens,
            output_indices,
            pad_token_id=self.pad_token_id,
            eos_token_id=self.eos_token_id,
            max_length=max_length,
            beam_indices=beam_indices,
        )

        sequences = sequence_output["sequences"]
        sequence_scores = sequence_output["sequence_scores"]

        # since `num_beam_hyps_to_keep` = 1 => only return `batch_size` x `max_length`
        self.parent.assertListEqual(list(sequences.shape), [self.batch_size, max_length])
        self.parent.assertListEqual(list(sequence_scores.shape), [self.batch_size])

        # check sequence_scores
        self.parent.assertFalse((sequence_scores > 0).any().item())

        # first batch has to finish with eos_token
        self.parent.assertEqual(sequences[0, -1].item(), self.eos_token_id)

        # other batches cannot finish with eos token
        self.parent.assertNotEqual(sequences[1, -1].item(), self.eos_token_id)
        self.parent.assertNotEqual(sequences[2, -1].item(), self.eos_token_id)

        # now test that if `num_beam_hyps_to_keep` is 3 => all beams are returned
        beam_scorer.num_beam_hyps_to_keep = self.num_beams
        sequence_output = beam_scorer.finalize(
            input_ids,
            output_scores,
            output_tokens,
            output_indices,
            pad_token_id=self.pad_token_id,
            eos_token_id=self.eos_token_id,
            max_length=max_length,
            beam_indices=beam_indices,
        )
        sequences = sequence_output["sequences"]
        sequence_scores = sequence_output["sequence_scores"]

        self.parent.assertListEqual(list(sequences.shape), [self.num_beams * self.batch_size, max_length])
        self.parent.assertListEqual(list(sequence_scores.shape), [self.num_beams * self.batch_size])


class ConstrainedBeamSearchTester:
    def __init__(
        self,
        parent,
        constraints=None,
        batch_size=3,
        sequence_length=10,
        vocab_size=99,
        pad_token_id=0,
        max_length=20,
        num_beams=4,
        length_penalty=2.0,
        do_early_stopping=True,
        num_beam_hyps_to_keep=2,
    ):
        self.parent = parent
        self.batch_size = batch_size

=====UTILS
        output_sequences_with_mask = model.generate(encoder_outputs=encoder_outputs, attention_mask=attention_mask)
        output_sequences_with_mask = output_sequences_with_mask.cpu()

        self.assertListEqual(output_sequences_no_mask.tolist(), output_sequences_with_mask.tolist())

    def test_transition_scores_beam_search_encoder_decoder(self):
        articles = [
            "Justin Timberlake and Jessica Biel, welcome to parenthood.",
            "Michael Phelps is arguably the most decorated Olympian of all time.",
        ]
        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        model = BartForConditionalGeneration.from_pretrained(
            "hf-internal-testing/tiny-random-bart",
            max_length=10,
            num_beams=4,
            num_return_sequences=2,
            eos_token_id=None,
            return_dict_in_generate=True,
            output_scores=True,
            length_penalty=0.0,
        )
        model = model.to(torch_device)

        input_ids = tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        outputs = model.generate(input_ids=input_ids)

        transition_scores = model.compute_transition_beam_scores(
            outputs.sequences, outputs.scores, outputs.beam_indices
        )
        transition_scores_sum = transition_scores.sum(-1)

        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

    def test_transition_scores_beam_search_encoder_decoder_with_eos(self):
        articles = [
            "Justin Timberlake and Jessica Biel, welcome to parenthood.",
            "Michael Phelps is arguably the most decorated Olympian of all time.",
        ]
        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        model = BartForConditionalGeneration.from_pretrained(
            "hf-internal-testing/tiny-random-bart",
            max_length=10,
            num_beams=4,
            num_return_sequences=2,
            return_dict_in_generate=True,
            output_scores=True,
            length_penalty=0.0,
        )
        model = model.to(torch_device)

        input_ids = tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        outputs = model.generate(input_ids=input_ids)

        transition_scores = model.compute_transition_beam_scores(
            outputs.sequences, outputs.scores, outputs.beam_indices
        )
        transition_scores_sum = transition_scores.sum(-1)

        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

    def test_transition_scores_beam_search_decoder_only(self):
        articles = [
            "Justin Timberlake",
            "Michael Phelps",
        ]
        tokenizer = GPT2Tokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        tokenizer.pad_token = tokenizer.eos_token

        model = GPT2LMHeadModel.from_pretrained(
            "hf-internal-testing/tiny-random-gpt2",
            max_length=10,
            num_beams=4,
            num_return_sequences=2,
            pad_token_id=tokenizer.eos_token_id,
            eos_token_id=None,
            return_dict_in_generate=True,
            output_scores=True,
            length_penalty=0.0,
        )
        model = model.to(torch_device)

        input_ids = tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        outputs = model.generate(input_ids=input_ids)

        transition_scores = model.compute_transition_beam_scores(
            outputs.sequences, outputs.scores, outputs.beam_indices
        )
        transition_scores_sum = transition_scores.sum(-1)

        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

    def test_transition_scores_beam_sample_encoder_decoder(self):
        articles = [
            "Justin Timberlake and Jessica Biel, welcome to parenthood.",
            "Michael Phelps is arguably the most decorated Olympian of all time.",
        ]
        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        model = BartForConditionalGeneration.from_pretrained(
            "hf-internal-testing/tiny-random-bart",
            do_sample=True,
            max_length=10,
            num_beams=4,
            num_return_sequences=2,
            eos_token_id=None,
            return_dict_in_generate=True,
            output_scores=True,
            length_penalty=0.0,
        )
        model = model.to(torch_device)

        input_ids = tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        outputs = model.generate(input_ids=input_ids)

        transition_scores = model.compute_transition_beam_scores(
            outputs.sequences, outputs.scores, outputs.beam_indices
        )
        transition_scores_sum = transition_scores.sum(-1)

        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

    def test_transition_scores_group_beam_search_encoder_decoder(self):
        articles = [
            "Justin Timberlake and Jessica Biel, welcome to parenthood.",
            "Michael Phelps is arguably the most decorated Olympian of all time.",
        ]
        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        model = BartForConditionalGeneration.from_pretrained(
            "hf-internal-testing/tiny-random-bart",
            max_length=10,
            num_beams=2,
            num_beam_groups=2,
            num_return_sequences=2,
            eos_token_id=None,
            return_dict_in_generate=True,
            output_scores=True,
            length_penalty=0.0,
        )
        model = model.to(torch_device)

        input_ids = tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        outputs = model.generate(input_ids=input_ids)

        transition_scores = model.compute_transition_beam_scores(
            outputs.sequences, outputs.scores, outputs.beam_indices
        )
        transition_scores_sum = transition_scores.sum(-1)

        self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

    @slow
    def test_transition_scores_early_stopping(self):
        # This is an aggressive test that makes sure that `beam_search's`
        # transition scores are computed correctly for varying `num_return_sequences`,
        # `num_beams` and `batch_size > 1`
        # 2 x input_ids for "question: How are you? \n context: I had a long day, "
        input_ids = torch.tensor(2 * [[822, 10, 571, 33, 25, 58, 2625, 10, 27, 141, 3, 9, 307, 239, 6, 1]]).to(
            torch_device
        )

        model = AutoModelForSeq2SeqLM.from_pretrained("t5-small").to(torch_device)

        result = model.generate(
            input_ids,
            max_length=10,
            return_dict_in_generate=True,
            output_scores=True,
            forced_eos_token_id=model.config.eos_token_id,
            num_beams=4,
            do_sample=False,
            num_return_sequences=3,
            length_penalty=0.0,
        )

        transition_scores = model.compute_transition_beam_scores(
            sequences=result.sequences, scores=result.scores, beam_indices=result.beam_indices
        )

        sum_transition_scores = torch.sum(transition_scores, dim=1)

        self.assertListEqual(sum_transition_scores.cpu().tolist(), result.sequences_scores.cpu().tolist())

    def test_log_scores_sample_decoder_only(self):
        articles = ["I need input_ids to generate", "Short and"]
        tokenizer = GPT2Tokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        tokenizer.padding_side = "left"
        tokenizer.pad_token = tokenizer.eos_token

~~~

**Result 10**

~~~
exit code 0, 3.4s
commit 518bd02c9b71291333ef374f055a4d1ac3042654
Author: [author removed]
Date:   Thu May 19 22:17:02 2022 +0200

    [Generation] Fix Transition probs (#17311)

    * [Draft] fix transition probs

    * up

    * up

    * up

    * make it work

    * fix

    * finish

    * update

 src/transformers/generation_beam_search.py      |  45 ++++++++--
 src/transformers/generation_utils.py            | 106 +++++++++++-------------
 tests/generation/test_generation_beam_search.py |  21 ++++-
 tests/generation/test_generation_utils.py       | 100 ++++++++++++++++++++--
 4 files changed, 197 insertions(+), 75 deletions(-)
commit 518bd02c9b71291333ef374f055a4d1ac3042654
Author: [author removed]
Date:   Thu May 19 22:17:02 2022 +0200

    [Generation] Fix Transition probs (#17311)

    * [Draft] fix transition probs

    * up

    * up

    * up

    * make it work

    * fix

    * finish

    * update

diff --git a/tests/generation/test_generation_beam_search.py b/tests/generation/test_generation_beam_search.py
index 7ca4ac9b0..885cefa62 100644
--- a/tests/generation/test_generation_beam_search.py
+++ b/tests/generation/test_generation_beam_search.py
@@ -126,7 +126,11 @@ class BeamSearchTester:

         tokens = next_tokens.clone()
         tokens[:, : self.num_beams] = self.eos_token_id
-        beam_scorer.process(input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id)
+        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
+        beam_indices = tuple(tuple(b) for b in beam_indices)
+        beam_scorer.process(
+            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
+        )
         # beam scorer should be done
         self.parent.assertTrue(beam_scorer.is_done)

@@ -136,7 +140,7 @@ class BeamSearchTester:
         tokens = next_tokens.clone()
         tokens[:, 1] = self.eos_token_id
         beam_outputs = beam_scorer.process(
-            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id
+            input_ids, next_scores, tokens, next_indices, eos_token_id=self.eos_token_id, beam_indices=beam_indices
         )
         output_scores = beam_outputs["next_beam_scores"]
         output_tokens = beam_outputs["next_beam_tokens"]
@@ -161,10 +165,15 @@ class BeamSearchTester:
         self.parent.assertTrue(torch.allclose(expected_output_scores, output_scores, atol=1e-3))

         # make sure ids of eos token are correctly saved in beam_hyps of beam scorer
+        expected_beam_indices = list(range(10))
         for batch_idx in range(self.batch_size):
             correct_idx = batch_idx * self.num_beams + next_indices[batch_idx, 1]
             self.parent.assertListEqual(
-                input_ids[correct_idx].tolist(), beam_scorer._beam_hyps[batch_idx].beams[0][-1].tolist()
+                input_ids[correct_idx].tolist(), beam_scorer._beam_hyps[batch_idx].beams[0][1].tolist()
+            )
+            self.parent.assertListEqual(
+                expected_beam_indices + [next_indices[batch_idx, 1].item()],
+                torch.tensor(beam_scorer._beam_hyps[batch_idx].beams[0][2]).tolist(),
             )

     def check_beam_scores_finalize(self, input_ids, next_tokens, next_indices, next_scores):
@@ -188,6 +197,8 @@ class BeamSearchTester:
         input_ids = torch.cat([input_ids[output_indices, :], output_tokens.unsqueeze(-1)], dim=-1)

         # finalize
+        beam_indices = torch.zeros_like(input_ids) + torch.arange(input_ids.shape[-1], device=input_ids.device)
+        beam_indices = tuple(tuple(b) for b in beam_indices)
         sequence_output = beam_scorer.finalize(
             input_ids,
             output_scores,
@@ -196,6 +207,7 @@ class BeamSearchTester:
             pad_token_id=self.pad_token_id,
             eos_token_id=self.eos_token_id,
             max_length=max_length,
+            beam_indices=beam_indices,
         )

         sequences = sequence_output["sequences"]
@@ -225,6 +237,7 @@ class BeamSearchTester:
             pad_token_id=self.pad_token_id,
             eos_token_id=self.eos_token_id,
             max_length=max_length,
+            beam_indices=beam_indices,
         )
         sequences = sequence_output["sequences"]
         sequence_scores = sequence_output["sequence_scores"]
@@ -394,7 +407,7 @@ class ConstrainedBeamSearchTester:
         for batch_idx in range(self.batch_size):
             correct_idx = batch_idx * self.num_beams + next_indices[batch_idx, 1]
             self.parent.assertListEqual(
-                input_ids[correct_idx].tolist(), constrained_beam_scorer._beam_hyps[batch_idx].beams[0][-1].tolist()
+                input_ids[correct_idx].tolist(), constrained_beam_scorer._beam_hyps[batch_idx].beams[0][1].tolist()
             )

     def check_constrained_beam_scorer_finalize(
diff --git a/tests/generation/test_generation_utils.py b/tests/generation/test_generation_utils.py
index 707f1f84d..952b9792d 100644
--- a/tests/generation/test_generation_utils.py
+++ b/tests/generation/test_generation_utils.py
@@ -2322,6 +2322,94 @@ class GenerationIntegrationTests(unittest.TestCase):

         self.assertTrue(torch.allclose(transition_scores_sum, outputs.sequences_scores, atol=1e-3))

+    @slow
+    def test_transition_scores_early_stopping(self):
+        # This is an aggressive test that makes sure that `beam_search's`
+        # transition scores are computed correctly for varying `num_return_sequences`,
+        # `num_beams` and `batch_size > 1`
+        # 2 x input_ids for "question: How are you? \n context: I had a long day, "
+        input_ids = torch.tensor(2 * [[822, 10, 571, 33, 25, 58, 2625, 10, 27, 141, 3, 9, 307, 239, 6, 1]]).to(
+            torch_device
+        )
+
+        model = AutoModelForSeq2SeqLM.from_pretrained("t5-small").to(torch_device)
+
+        result = model.generate(
+            input_ids,
+            max_length=10,
+            return_dict_in_generate=True,
+            output_scores=True,
+            forced_eos_token_id=model.config.eos_token_id,
+            num_beams=4,
+            do_sample=False,
+            num_return_sequences=3,
+            length_penalty=0.0,
+        )
+
+        transition_scores = model.compute_transition_beam_scores(
+            sequences=result.sequences, scores=result.scores, beam_indices=result.beam_indices
+        )
+
+        sum_transition_scores = torch.sum(transition_scores, dim=1)
+
+        self.assertListEqual(sum_transition_scores.cpu().tolist(), result.sequences_scores.cpu().tolist())
+
+    def test_log_scores_sample_decoder_only(self):
+        articles = ["I need input_ids to generate", "Short and"]
+        tokenizer = GPT2Tokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
+        tokenizer.padding_side = "left"
+        tokenizer.pad_token = tokenizer.eos_token
+
+        model = GPT2LMHeadModel.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
+
+        inputs = tokenizer(articles, return_tensors="pt", padding=True).to(torch_device)
+
+        result = model.generate(
+            **inputs,
+            max_length=15,
+            return_dict_in_generate=True,
+            do_sample=False,
+            output_scores=True,
+        )
+
+        # decoder-only starts generating from `input_ids`
+        begin_generation = inputs.input_ids.shape[-1]
+
+        gen_sequences = result.sequences[:, begin_generation:]
+        probs = torch.stack(result.scores, dim=1).softmax(-1)
+
+        gen_probs = torch.gather(probs, 2, gen_sequences[:, :, None]).squeeze(-1)
+        expected_probs = torch.tensor([[0.0014, 0.0015], [0.0014, 0.0014]])
+
+        self.assertTrue(torch.allclose(gen_probs.cpu(), expected_probs, atol=1e-3))
+
+    def test_log_scores_sample_encoder_decoder(self):
+        articles = ["I need input_ids to generate", "Short and"]
+        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
+        model = BartForConditionalGeneration.from_pretrained("hf-internal-testing/tiny-random-bart").to(torch_device)
+
+        inputs = tokenizer(articles, return_tensors="pt", padding=True).to(torch_device)
+
+        result = model.generate(
+            **inputs,
+            max_length=3,
+            return_dict_in_generate=True,
+            do_sample=False,
+            num_beams=1,
+            output_scores=True,
+        )
+
+        # encoder-decoder has one decoder_start_token_id by default
+        begin_generation = 1
+
+        gen_sequences = result.sequences[:, begin_generation:]
+        probs = torch.stack(result.scores, dim=1).softmax(-1)
+
+        gen_probs = torch.gather(probs, 2, gen_sequences[:, :, None]).squeeze(-1)
+        expected_probs = torch.tensor([[0.0013, 1.0000], [0.0013, 1.0000]])
+
+        self.assertTrue(torch.allclose(gen_probs.cpu(), expected_probs, atol=1e-3))
+
     @slow
     def test_beam_search_example_integration(self):
         # exactly the example provided in the docstrings of beam search, which previously
@@ -2366,8 +2454,8 @@ class GenerationIntegrationTests(unittest.TestCase):

     @slow
     def test_constrained_beam_search(self):
-        model = GPT2LMHeadModel.from_pretrained("../gpt2").to(torch_device)
-        tokenizer = GPT2Tokenizer.from_pretrained("../gpt2")
+        model = GPT2LMHeadModel.from_pretrained("gpt2").to(torch_device)
+        tokenizer = GPT2Tokenizer.from_pretrained("gpt2")

         force_tokens = tokenizer("scared", add_prefix_space=True, add_special_tokens=False).input_ids
         force_tokens_2 = tokenizer("big weapons", add_prefix_space=True, add_special_tokens=False).input_ids
@@ -2403,8 +2491,8 @@ class GenerationIntegrationTests(unittest.TestCase):

     @slow
     def test_constrained_beam_search_mixed(self):
-        model = GPT2LMHeadModel.from_pretrained("../gpt2").to(torch_device)
-        tokenizer = GPT2Tokenizer.from_pretrained("../gpt2")
+        model = GPT2LMHeadModel.from_pretrained("gpt2").to(torch_device)
+        tokenizer = GPT2Tokenizer.from_pretrained("gpt2")

         force_phrase = tokenizer("scared", add_prefix_space=True, add_special_tokens=False).input_ids
         flexible_phrases = tokenizer(
@@ -2442,8 +2530,8 @@ class GenerationIntegrationTests(unittest.TestCase):

     @slow
     def test_constrained_beam_search_mixed_mixin(self):
-        model = GPT2LMHeadModel.from_pretrained("../gpt2").to(torch_device)
-        tokenizer = GPT2Tokenizer.from_pretrained("../gpt2")
+        model = GPT2LMHeadModel.from_pretrained("gpt2").to(torch_device)
+        tokenizer = GPT2Tokenizer.from_pretrained("gpt2")

         force_word = "scared"
         force_flexible = ["scream", "screams", "screaming", "screamed"]
src/transformers/trainer.py:3552:        eval_loss = eval_losses_gatherer.finalize()
src/transformers/trainer.py:3553:        preds = preds_gatherer.finalize() if not prediction_loss_only else None
src/transformers/trainer.py:3554:        label_ids = labels_gatherer.finalize() if not prediction_loss_only else None
src/transformers/trainer.py:3555:        inputs_ids = inputs_gatherer.finalize() if not prediction_loss_only else None
src/transformers/utils/dummy_pt_objects.py:111:class BeamScorer(metaclass=DummyObject):
src/transformers/pipelines/pt_utils.py:17:        processed = self.process(item, **self.params)
src/transformers/__init__.py:739:    _import_structure["generation_beam_search"] = ["BeamScorer", "BeamSearchScorer", "ConstrainedBeamSearchScorer"]
src/transformers/__init__.py:3484:        from .generation_beam_search import BeamScorer, BeamSearchScorer, ConstrainedBeamSearchScorer
examples/research_projects/lxmert/extracting_data.py:124:            num_examples, num_bytes = writer.finalize()
examples/research_projects/visual_bert/extracting_data.py:124:            num_examples, num_bytes = writer.finalize()
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:679:            beam_scores, beam_next_tokens, beam_idx = self.beam_scorer.process(
examples/research_projects/onnx/summarization/bart_onnx/generation_onnx.py:698:        sequences, sequence_scores = self.beam_scorer.finalize(

~~~

**Solver note**

~~~
The bug is in `BeamSearchScorer.process`, which stores batch-local indices where global ones are needed, and `group_beam_search` seems to have a similar mismatch. I'll test both before touching the source.


~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -c 'import transformers,torch; print(transformers.__file__, torch.__version__)'; ls ~/.cache/huggingface 2>/dev/null; ls ~/.cache/huggingface/transformers ~/.cache/huggingface/hub 2>/dev/null | head; python -m pytest tests/generation/test_generation_beam_search.py tests/generation/test_generation_utils.py -q -k \"transition or beam\" 2>&1 | tail -25; sed -n 15,75p tests/generation/test_generation_utils.py; grep -n \"BartConfig\\|Config(\" tests/generation/*.py | head",
 "timeout_s": 600
}
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/generation/test_generation_beam_search.py",
 "old": "                expected_beam_indices + [next_indices[batch_idx, 1].item()],\n                torch.tensor(beam_scorer._beam_hyps[batch_idx].beams[0][2]).tolist(),\n            )\n",
 "new": "                expected_beam_indices + [correct_idx.item()],\n                torch.tensor(beam_scorer._beam_hyps[batch_idx].beams[0][2]).tolist(),\n            )\n"
}
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/generation/test_generation_utils.py",
 "old": "    @slow\n    def test_transition_scores_early_stopping(self):",
 "new": "    def _check_beam_indices(self, is_encoder_decoder=True, batch_size=2, num_beams=10, **generate_kwargs):\n        # `beam_indices` have to index the rows of `scores`, which are of shape `(batch_size * num_beams, vocab_size)`\n        num_return_sequences = 5\n        # small vocabulary, so that many beams finish early with EOS; large init so that the scores differ clearly\n        torch.manual_seed(0)\n        if is_encoder_decoder:\n            config = BartConfig(\n                vocab_size=12,\n                d_model=16,\n                encoder_layers=1,\n                decoder_layers=1,\n                encoder_attention_heads=2,\n                decoder_attention_heads=2,\n                encoder_ffn_dim=16,\n                decoder_ffn_dim=16,\n                max_position_embeddings=32,\n                init_std=0.5,\n                forced_eos_token_id=None,\n            )\n            model = BartForConditionalGeneration(config)\n        else:\n            config = GPT2Config(\n                vocab_size=12,\n                n_embd=16,\n                n_layer=1,\n                n_head=2,\n                n_positions=32,\n                initializer_range=0.5,\n                bos_token_id=0,\n                pad_token_id=1,\n                eos_token_id=2,\n            )\n            model = GPT2LMHeadModel(config)\n        model = model.to(torch_device).eval()\n        input_ids = torch.randint(3, 12, (batch_size, 4), device=torch_device)\n\n        outputs = model.generate(\n            input_ids,\n            max_length=10,\n            num_beams=num_beams,\n            num_return_sequences=num_return_sequences,\n            return_dict_in_generate=True,\n            output_scores=True,\n            length_penalty=0.0,\n            **generate_kwargs,\n        )\n\n        # make sure that beams which are finished with EOS are covered in every batch\n        prompt_length = 1 if is_encoder_decoder else input_ids.shape[-1]\n        has_eos = (outputs.sequences[:, prompt_length:] == config.eos_token_id).any(-1)\n        self.assertTrue(has_eos.view(batch_size, -1).any(-1).all().item())\n\n        # every sequence only depends on beams of its own batch\n        for i, beam_indices in enumerate(outputs.beam_indices.tolist()):\n            batch_idx = i // num_return_sequences\n            for beam_idx in beam_indices:\n                if beam_idx >= 0:\n                    self.assertEqual(beam_idx // num_beams, batch_idx)\n\n        transition_scores = model.compute_transition_beam_scores(\n            outputs.sequences, outputs.scores, outputs.beam_indices\n        )\n        self.assertTrue(torch.allclose(transition_scores.sum(-1), outputs.sequences_scores, atol=1e-3))\n\n    def test_beam_indices_beam_search_encoder_decoder(self):\n        self._check_beam_indices()\n\n    def test_beam_indices_beam_search_decoder_only(self):\n        self._check_beam_indices(is_encoder_decoder=False)\n\n    def test_beam_indices_beam_search_single_batch(self):\n        self._check_beam_indices(batch_size=1)\n\n    def test_beam_indices_beam_search_early_stopping(self):\n        self._check_beam_indices(batch_size=3, early_stopping=True)\n\n    def test_beam_indices_beam_sample(self):\n        self._check_beam_indices(do_sample=True, top_k=0)\n\n    def test_beam_indices_group_beam_search_encoder_decoder(self):\n        self._check_beam_indices(num_beam_groups=2, diversity_penalty=1.0)\n\n    def test_beam_indices_group_beam_search_decoder_only(self):\n        self._check_beam_indices(is_encoder_decoder=False, num_beam_groups=5, diversity_penalty=1.0)\n\n    def test_beam_indices_group_beam_search_single_batch(self):\n        self._check_beam_indices(batch_size=1, num_beam_groups=2, diversity_penalty=1.0)\n\n    @slow\n    def test_transition_scores_early_stopping(self):"
}
~~~

**Result 11**

~~~
exit code 0, 59.7s
You are offline and the cache for model files in Transformers v4.22.0 has been updated while your local cache seems to be the one of a previous version. It is very likely that all your calls to any `from_pretrained()` method will fail. Remove the offline mode and enable internet connection to have your cache be updated automatically, then you can go back to offline mode.
Moving 0 files to the new cache system

0it [00:00, ?it/s]
0it [00:00, ?it/s]
/testbed/src/transformers/__init__.py 2.5.1+cpu
hub
/root/.cache/huggingface/hub:
version.txt
            # In those cases, we cannot force download.
            if force_download:
                raise ValueError(
                    "We have no connection or you passed local_files_only, so"
                    " force_download is not an accepted option."
                )
            if REGEX_COMMIT_HASH.match(revision):
                commit_hash = revision
            else:
                ref_path = os.path.join(storage_folder, "refs", revision)
>               with open(ref_path) as f:
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'

/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:1078: FileNotFoundError
=========================== short test summary info ============================
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_search_warning_if_max_length_is_passed
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_constrained_beam_search_mixin_type_checks
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_beam_search
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_group_beam_search
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_sample_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_decoder_only
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder_with_eos
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_group_beam_search_encoder_decoder
9 failed, 6 passed, 8 skipped, 25 deselected in 15.91s


import inspect
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device

from ..test_modeling_common import floats_tensor, ids_tensor


if is_torch_available():
    import torch

    from transformers import (
        AutoModelForSeq2SeqLM,
        AutoTokenizer,
        BartForConditionalGeneration,
        BartTokenizer,
        GPT2LMHeadModel,
        GPT2Tokenizer,
        ImageGPTForCausalImageModeling,
        Speech2TextForConditionalGeneration,
        SpeechEncoderDecoderModel,
        VisionEncoderDecoderModel,
        top_k_top_p_filtering,
    )
    from transformers.generation_beam_constraints import DisjunctiveConstraint, PhrasalConstraint
    from transformers.generation_beam_search import BeamSearchScorer, ConstrainedBeamSearchScorer
    from transformers.generation_logits_process import (
        ForcedBOSTokenLogitsProcessor,
        ForcedEOSTokenLogitsProcessor,
        HammingDiversityLogitsProcessor,
        InfNanRemoveLogitsProcessor,
        LogitsProcessorList,
        MinLengthLogitsProcessor,
        NoBadWordsLogitsProcessor,
        NoRepeatNGramLogitsProcessor,
        RepetitionPenaltyLogitsProcessor,
        TemperatureLogitsWarper,
        TopKLogitsWarper,
        TopPLogitsWarper,
    )
    from transformers.generation_stopping_criteria import MaxLengthCriteria, StoppingCriteria, StoppingCriteriaList
    from transformers.generation_utils import (
        BeamSampleDecoderOnlyOutput,
        BeamSampleEncoderDecoderOutput,
        BeamSearchDecoderOnlyOutput,
        BeamSearchEncoderDecoderOutput,
        GreedySearchDecoderOnlyOutput,
        GreedySearchEncoderDecoderOutput,
        SampleDecoderOnlyOutput,
        SampleEncoderDecoderOutput,
    )


class GenerationTesterMixin:
    model_tester = None
    all_generative_model_classes = ()
    input_name = "input_ids"


~~~

**Result 12**

~~~
Edited /testbed/tests/generation/test_generation_beam_search.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
Edited /testbed/tests/generation/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Solver note**

~~~
The 9 failures before any change come from missing hub access, since the tiny checkpoints aren't cached. I'm adding the imports to my tests to confirm they fail for that reason.


~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/generation/test_generation_utils.py",
 "old": "        BartForConditionalGeneration,\n        BartTokenizer,\n        GPT2LMHeadModel,",
 "new": "        BartConfig,\n        BartForConditionalGeneration,\n        BartTokenizer,\n        GPT2Config,\n        GPT2LMHeadModel,"
}
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/generation/test_generation_beam_search.py tests/generation/test_generation_utils.py -q -k \"beam_indices or scorer\" 2>&1 | grep -E \"^E  |^tests.*Error|^(FAILED|PASSED)|passed|failed\"",
 "timeout_s": 600
}
~~~

**Result 14**

~~~
Edited /testbed/tests/generation/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
exit code 0, 34.1s
E   AssertionError: Lists differ: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 4] != [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0]
E
E   First differing element 10:
E   4
E   0
E
E   - [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 4]
E   ?                                ^
E
E   + [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0]
E   ?                                ^
E   AssertionError: 0 != 1
E   AssertionError: 0 != 1
E   AssertionError: 0 != 1
E   AssertionError: 0 != 1
E   AssertionError: 0 != 1
E   AssertionError: 0 != 1
E   AssertionError: False is not true
  /testbed/src/transformers/generation_beam_search.py:197: UserWarning: Passing `max_length` to BeamSearchScorer is deprecated and has no effect. `max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`, or `group_beam_search(...)`.
FAILED tests/generation/test_generation_beam_search.py::BeamSearchTest::test_beam_scorer_update
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_beam_sample
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_beam_search_decoder_only
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_beam_search_early_stopping
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_beam_search_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_group_beam_search_decoder_only
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_group_beam_search_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_group_beam_search_single_batch
8 failed, 4 passed, 44 deselected, 3 warnings in 10.71s

~~~

**Solver note**

~~~
The failing tests stem from the issue: the single-batch plain beam search case passes since its offset is 0, but group beam search is wrong even with one batch. I'm applying the same rule there, so every recorded index must be a row of `scores`.


~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/generation_beam_search.py",
 "old": "        beam_indices: Optional[torch.LongTensor] = None,\n    ) -> Tuple[torch.Tensor]:\n        cur_len = input_ids.shape[-1]",
 "new": "        beam_indices: Optional[torch.LongTensor] = None,\n        group_index: int = 0,\n    ) -> Tuple[torch.Tensor]:\n        # `beam_indices` holds, for each of the `batch_size * num_beams` beams, the beam indices selected so far.\n        # `group_index` is the index of the beam group that `input_ids` belongs to (only used for `num_beam_groups > 1`).\n        cur_len = input_ids.shape[-1]"
}
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/generation_beam_search.py",
 "old": "                    if beam_indices is not None:\n                        beam_index = beam_indices[batch_beam_idx]\n                        beam_index = beam_index + (next_index,)\n                    else:",
 "new": "                    if beam_indices is not None:\n                        # `batch_beam_idx` is relative to the beams of the current group, whereas `beam_indices` refer\n                        # to all `batch_size * num_beams` beams (both are the same if there is only one group)\n                        global_beam_idx = batch_idx * self.num_beams + group_index * self.group_size + next_index\n                        beam_index = beam_indices[global_beam_idx]\n                        beam_index = beam_index + (global_beam_idx,)\n                    else:"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/generation_beam_search.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "            beam_indices = [tuple(() for _ in range(num_sub_beams * batch_size)) for _ in range(num_beam_groups)]\n        else:",
 "new": "            beam_indices = tuple(() for _ in range(batch_beam_size))\n        else:"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/generation_beam_search.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "                process_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None\n                beam_outputs",
 "new": "                beam_outputs"
}
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "                    beam_indices=process_beam_indices,\n                )",
 "new": "                    beam_indices=beam_indices,\n                    group_index=beam_group_idx,\n                )"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "                if return_dict_in_generate and output_scores:\n                    beam_indices[beam_group_idx] = tuple(\n                        beam_indices[beam_group_idx][beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices[0]))\n                    )\n\n",
 "new": ""
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "                model_kwargs[\"past\"] = self._reorder_cache(model_kwargs[\"past\"], reordering_indices)\n",
 "new": "                model_kwargs[\"past\"] = self._reorder_cache(model_kwargs[\"past\"], reordering_indices)\n\n            if return_dict_in_generate and output_scores:\n                beam_indices = tuple(\n                    beam_indices[reordering_indices[i]] + (reordering_indices[i],) for i in range(len(beam_indices))\n                )\n"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "        final_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None\n        sequence_outputs",
 "new": "        sequence_outputs"
}
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/generation_utils.py",
 "old": "            beam_indices=final_beam_indices,",
 "new": "            beam_indices=beam_indices,"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; git diff src; python -m pytest tests/generation/test_generation_beam_search.py tests/generation/test_generation_utils.py tests/models/bart/test_modeling_bart.py tests/models/gpt2/test_modeling_gpt2.py tests/models/t5/test_modeling_t5.py -q -k \"beam or scorer or generate or transition\" 2>&1 | grep -E \"^E  .*(Error|differ)|^FAILED|passed|failed\"; for i in 1 2 3 4 5; do python -m pytest tests/generation/test_generation_beam_search.py -q 2>&1 | tail -1; done; black --check src/transformers/generation_*.py tests/generation 2>&1 | tail -3; flake8 src/transformers/generation_beam_search.py src/transformers/generation_utils.py tests/generation/test_generation_utils.py",
 "timeout_s": 1200
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/generation_utils.py (1 replacement(s)).
~~~

**Result 25**

~~~
exit code 127, 336.1s
diff --git a/src/transformers/generation_beam_search.py b/src/transformers/generation_beam_search.py
index e0514edaf..c16408824 100644
--- a/src/transformers/generation_beam_search.py
+++ b/src/transformers/generation_beam_search.py
@@ -213,7 +213,10 @@ class BeamSearchScorer(BeamScorer):
         pad_token_id: Optional[int] = None,
         eos_token_id: Optional[int] = None,
         beam_indices: Optional[torch.LongTensor] = None,
+        group_index: int = 0,
     ) -> Tuple[torch.Tensor]:
+        # `beam_indices` holds, for each of the `batch_size * num_beams` beams, the beam indices selected so far.
+        # `group_index` is the index of the beam group that `input_ids` belongs to (only used for `num_beam_groups > 1`).
         cur_len = input_ids.shape[-1]
         batch_size = len(self._beam_hyps)
         if not (batch_size == (input_ids.shape[0] // self.group_size)):
@@ -258,8 +261,11 @@ class BeamSearchScorer(BeamScorer):
                     if is_beam_token_worse_than_top_num_beams:
                         continue
                     if beam_indices is not None:
-                        beam_index = beam_indices[batch_beam_idx]
-                        beam_index = beam_index + (next_index,)
+                        # `batch_beam_idx` is relative to the beams of the current group, whereas `beam_indices` refer
+                        # to all `batch_size * num_beams` beams (both are the same if there is only one group)
+                        global_beam_idx = batch_idx * self.num_beams + group_index * self.group_size + next_index
+                        beam_index = beam_indices[global_beam_idx]
+                        beam_index = beam_index + (global_beam_idx,)
                     else:
                         beam_index = None

diff --git a/src/transformers/generation_utils.py b/src/transformers/generation_utils.py
index dcbe6e594..252fd7932 100644
--- a/src/transformers/generation_utils.py
+++ b/src/transformers/generation_utils.py
@@ -2823,7 +2823,7 @@ class GenerationMixin:
         batch_beam_size, cur_len = input_ids.shape

         if return_dict_in_generate and output_scores:
-            beam_indices = [tuple(() for _ in range(num_sub_beams * batch_size)) for _ in range(num_beam_groups)]
+            beam_indices = tuple(() for _ in range(batch_beam_size))
         else:
             beam_indices = None

@@ -2931,7 +2931,6 @@ class GenerationMixin:
                 next_tokens = next_tokens % vocab_size

                 # stateless
-                process_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
                 beam_outputs = beam_scorer.process(
                     group_input_ids,
                     next_token_scores,
@@ -2939,17 +2938,13 @@ class GenerationMixin:
                     next_indices,
                     pad_token_id=pad_token_id,
                     eos_token_id=eos_token_id,
-                    beam_indices=process_beam_indices,
+                    beam_indices=beam_indices,
+                    group_index=beam_group_idx,
                 )
                 beam_scores[batch_group_indices] = beam_outputs["next_beam_scores"]
                 beam_next_tokens = beam_outputs["next_beam_tokens"]
                 beam_idx = beam_outputs["next_beam_indices"]

-                if return_dict_in_generate and output_scores:
-                    beam_indices[beam_group_idx] = tuple(
-                        beam_indices[beam_group_idx][beam_idx[i]] + (beam_idx[i],) for i in range(len(beam_indices[0]))
-                    )
-
                 input_ids[batch_group_indices] = group_input_ids[beam_idx]
                 group_input_ids = torch.cat([group_input_ids[beam_idx, :], beam_next_tokens.unsqueeze(-1)], dim=-1)
                 current_tokens[batch_group_indices] = group_input_ids[:, -1]
@@ -2986,6 +2981,11 @@ class GenerationMixin:
             if model_kwargs["past"] is not None:
                 model_kwargs["past"] = self._reorder_cache(model_kwargs["past"], reordering_indices)

+            if return_dict_in_generate and output_scores:
+                beam_indices = tuple(
+                    beam_indices[reordering_indices[i]] + (reordering_indices[i],) for i in range(len(beam_indices))
+                )
+
             # increase cur_len
             cur_len = cur_len + 1

@@ -2995,7 +2995,6 @@ class GenerationMixin:
                 else:
                     this_peer_finished = True

-        final_beam_indices = sum(beam_indices, ()) if beam_indices is not None else None
         sequence_outputs = beam_scorer.finalize(
             input_ids,
             beam_scores,
@@ -3004,7 +3003,7 @@ class GenerationMixin:
             pad_token_id=pad_token_id,
             eos_token_id=eos_token_id,
             max_length=stopping_criteria.max_length,
-            beam_indices=final_beam_indices,
+            beam_indices=beam_indices,
         )

         if return_dict_in_generate:
E   AssertionError: 1 != 0
_ GenerationIntegrationTests.test_beam_search_warning_if_max_length_is_passed __
self = <tests.generation.test_generation_utils.GenerationIntegrationTests testMethod=test_beam_search_warning_if_max_length_is_passed>
    def test_beam_search_warning_if_max_length_is_passed(self):
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_
...[2609 characters omitted]...
ing--tiny-random-speech_to_text/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-gpt2/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-speech-encoder-decoder/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-gpt2/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-imagegpt/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-vision-encoder-decoder/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-gpt2/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-gpt2/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # etag is None == we don't have a connection or we passed local_files_only.
                    "We have no connection or you passed local_files_only, so"
E               FileNotFoundError: [Errno 2] No such file or directory: '/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-bart/refs/main'
  /testbed/src/transformers/generation_beam_search.py:197: UserWarning: Passing `max_length` to BeamSearchScorer is deprecated and has no effect. `max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`, or `group_beam_search(...)`.
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_indices_beam_sample
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_beam_search_warning_if_max_length_is_passed
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_constrained_beam_search_mixin_type_checks
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_decoder_generate_with_inputs_embeds
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_encoder_decoder_generate_attention_mask
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_encoder_decoder_generate_with_inputs_embeds
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_encoder_outputs_attention_mask
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_input_features_as_encoder_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_input_ids_as_encoder_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_input_ids_as_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_input_values_as_encoder_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_inputs_and_encoder_kwargs
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_non_nlp_input_ids_as_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_pixel_values_as_encoder_kwarg
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_generate_too_many_encoder_kwargs
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_beam_search
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_group_beam_search
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_sample_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_decoder_only
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder_with_eos
FAILED tests/generation/test_generation_utils.py::GenerationIntegrationTests::test_transition_scores_group_beam_search_encoder_decoder
22 failed, 81 passed, 17 skipped, 309 deselected, 71 warnings in 158.09s (0:02:38)
6 passed in 7.51s
6 passed in 5.49s
6 passed in 6.71s
6 passed in 5.82s
6 passed in 6.03s
All done! ✨ 🍰 ✨
18 files would be left unchanged.
/usr/bin/bash: line 1: flake8: command not found

~~~

**Assistant**

~~~
One of my own cases still fails: `beam_sample`. A sequence in batch 0 points into beam block 1, so I need to find out whether that's the code or my expectation.
~~~

#### 26. bash

~~~
cd /testbed; grep -n "is_beam_sample_gen_mode:" -A48 src/transformers/generation_utils.py; grep -n "num_return_sequences" src/transformers/generation_utils.py; grep -n "scores (\`tuple" -A5 src/transformers/generation_utils.py | sed -n 20,60p
~~~

**Result 26**

~~~
exit code 0, 1.1s
1399:        elif is_beam_sample_gen_mode:
1400-            # 10. prepare logits warper
1401-            logits_warper = self._get_logits_warper(
1402-                top_k=top_k,
1403-                top_p=top_p,
1404-                typical_p=typical_p,
1405-                temperature=temperature,
1406-                num_beams=num_beams,
1407-                renormalize_logits=renormalize_logits,
1408-            )
1409-
1410-            if stopping_criteria.max_length is None:
1411-                raise ValueError("`max_length` needs to be a stopping_criteria for now.")
1412-            # 11. prepare beam search scorer
1413-            beam_scorer = BeamSearchScorer(
1414-                batch_size=batch_size * num_return_sequences,
1415-                num_beams=num_beams,
1416-                device=inputs_tensor.device,
1417-                length_penalty=length_penalty,
1418-                do_early_stopping=early_stopping,
1419-            )
1420-
1421-            # 12. interleave input_ids with `num_beams` additional sequences per batch
1422-            input_ids, model_kwargs = self._expand_inputs_for_generation(
1423-                input_ids,
1424-                expand_size=num_beams * num_return_sequences,
1425-                is_encoder_decoder=self.config.is_encoder_decoder,
1426-                **model_kwargs,
1427-            )
1428-
1429-            # 13. run beam sample
1430-            return self.beam_sample(
1431-                input_ids,
1432-                beam_scorer,
1433-                logits_processor=logits_processor,
1434-                logits_warper=logits_warper,
1435-                stopping_criteria=stopping_criteria,
1436-                pad_token_id=pad_token_id,
1437-                eos_token_id=eos_token_id,
1438-                output_scores=output_scores,
1439-                return_dict_in_generate=return_dict_in_generate,
1440-                synced_gpus=synced_gpus,
1441-                **model_kwargs,
1442-            )
1443-
1444-        elif is_group_beam_gen_mode:
1445-            if num_return_sequences > num_beams:
1446-                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")
1447-
138:        sequences (`torch.LongTensor` of shape `(batch_size*num_return_sequences, sequence_length)`):
144:            each generated token), with each tensor of shape `(batch_size*num_return_sequences, config.vocab_size)`.
147:            `torch.FloatTensor` of shape `(num_return_sequences*batch_size, num_heads, generated_length,
151:            `torch.FloatTensor` of shape `(num_return_sequences*batch_size, generated_length, hidden_size)`.
169:        sequences (`torch.LongTensor` of shape `(batch_size*num_return_sequences, sequence_length)`):
175:            each generated token), with each tensor of shape `(batch_size*num_return_sequences, config.vocab_size)`.
178:            `(batch_size*num_return_sequences, num_heads, sequence_length, sequence_length)`.
181:            shape `(batch_size*num_return_sequences, sequence_length, hidden_size)`.
184:            `torch.FloatTensor` of shape `(batch_size*num_return_sequences, num_heads, generated_length,
191:            `torch.FloatTensor` of shape `(batch_size*num_return_sequences, generated_length, hidden_size)`.
209:        sequences (`torch.LongTensor` of shape `(batch_size*num_return_sequences, sequence_length)`):
212:        sequences_scores (`torch.FloatTensor` of shape `(batch_size*num_return_sequences)`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
218:            with each tensor of shape `(batch_size*num_beams*num_return_sequences, config.vocab_size)`.
221:            `(batch_size*num_return_sequences, input_ids.shape[-1])`.
227:            `torch.FloatTensor` of shape `(batch_size*num_beams*num_return_sequences, generated_length, hidden_size)`.
246:        sequences (`torch.LongTensor` of shape `(batch_size*num_return_sequences, sequence_length)`):
249:        sequences_scores (`torch.FloatTensor` of shape `(batch_size*num_return_sequences)`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
258:            `(batch_size*num_return_sequences, max_length-1)`.
265:            shape `(batch_size*num_beams*num_return_sequences, sequence_length, hidden_size)`.
268:            `torch.FloatTensor` of shape `(batch_size*num_beams*num_return_sequences, num_heads, generated_length,
275:            `torch.FloatTensor` of shape `(batch_size*num_beams*num_return_sequences, generated_length, hidden_size)`.
295:        sequences (`torch.LongTensor` of shape `(batch_size*num_return_sequences, sequence_length)`):
304:            with each tensor of shape `(batch_size*num_beams*num_return_sequences, config.vocab_size)`.
307:            `(batch_size*num_return_sequences, input_ids.shape[-1])`.
344:            `(batch_size*num_return_sequences, max_length-1)`.
889:        num_return_sequences: Optional[int] = None,
999:            num_return_sequences(`int`, *optional*, defaults to `model.config.num_return_sequences` or 1 if the config does not set any value):
1156:        num_return_sequences = (
1157:            num_return_sequences if num_return_sequences is not None else self.config.num_return_sequences
1314:            if num_return_sequences > 1:
1316:                    f"num_return_sequences has to be 1, but is {num_return_sequences} when doing greedy search."
1343:            # 11. expand input_ids with `num_return_sequences` additional sequences per batch
1346:                expand_size=num_return_sequences,
1366:            if num_return_sequences > num_beams:
1367:                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")
1379:                num_beam_hyps_to_keep=num_return_sequences,
1414:                batch_size=batch_size * num_return_sequences,
1424:                expand_size=num_beams * num_return_sequences,
1445:            if num_return_sequences > num_beams:
1446:                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")
1462:                num_beam_hyps_to_keep=num_return_sequences,
1484:            if num_return_sequences > num_beams:
1485:                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")
1544:                num_beam_hyps_to_keep=num_return_sequences,
146-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
--
172:        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
173-            Processed prediction scores of the language modeling head (scores for each vocabulary token before SoftMax)
174-            at each generation step. Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for
175-            each generated token), with each tensor of shape `(batch_size*num_return_sequences, config.vocab_size)`.
176-        encoder_attentions (`tuple(torch.FloatTensor)`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
177-            Tuple of `torch.FloatTensor` (one for each layer of the decoder) of shape
--
214:        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
215-            Beam transition scores for each vocabulary token at each generation step. Beam transition scores consisting
216-            of log probabilities of tokens conditioned on log softmax of previously generated tokens in this beam.
217-            Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for each generated token),
218-            with each tensor of shape `(batch_size*num_beams*num_return_sequences, config.vocab_size)`.
219-        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
--
251:        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
252-            Beam transition scores for each vocabulary token at each generation step. Beam transition scores consisting
253-            of log probabilities of tokens conditioned on log softmax of previously generated tokens in this beam.
254-            Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for each generated token),
255-            with each tensor of shape `(batch_size*num_beams, config.vocab_size)`.
256-        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
--
300:        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
301-            Beam transition scores for each vocabulary token at each generation step. Beam transition scores consisting
302-            of log probabilities of tokens conditioned on log softmax of previously generated tokens in this beam.
303-            Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for each generated token),
304-            with each tensor of shape `(batch_size*num_beams*num_return_sequences, config.vocab_size)`.
305-        beam_indices (`tuple(tuple(torch.LongTensor))`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
--
337:        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
338-            Beam transition scores for each vocabulary token at each generation step. Beam transition scores consisting
339-            of log probabilities of tokens conditioned on log softmax of previously generated tokens in this beam.
340-            Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for each generated token),
341-            with each tensor of shape `(batch_size*num_beams, config.vocab_size)`).
342-        beam_indices (`torch.LongTensor`, *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):

~~~

**Solver note**

~~~
Beam_sample runs one beam search per returned sequence, so the scores layout differs from what I expected; I'm fixing the test to match.


~~~

#### 27. edit

~~~
{
 "path": "/testbed/tests/generation/test_generation_utils.py",
 "old": "        # every sequence only depends on beams of its own batch\n        for i, beam_indices in enumerate(outputs.beam_indices.tolist()):\n            batch_idx = i // num_return_sequences",
 "new": "        # every sequence only depends on beams of its own batch (beam sample runs one beam search per returned sequence)\n        for i, beam_indices in enumerate(outputs.beam_indices.tolist()):\n            batch_idx = i if generate_kwargs.get(\"do_sample\") else i // num_return_sequences"
}
~~~

**Result 27**

~~~
Edited /testbed/tests/generation/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/generation -q 2>&1 | grep -E \"^FAILED|^E  .*(Assertion|TypeError)|passed|failed\" | grep -v UserWarn > /tmp/after.txt; tail -1 /tmp/after.txt; grep -E \"beam_indices|scorer|Assertion|TypeError\" /tmp/after.txt; black --check tests/generation src/transformers/generation_*.py 2>&1 | tail -1\nmkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base; cd /tmp/base; PYTHONPATH=/tmp/base/src python -m pytest tests/generation -q 2>&1 | grep -E \"^FAILED\" | sort > /tmp/b.txt; grep ^FAILED /tmp/after.txt | sort | diff - /tmp/b.txt && echo same failures\ncd /testbed; for i in 1 2 3; do git show HEAD:tests/generation/test_generation_beam_search.py > /tmp/old_t.py; done; git status --short",
 "timeout_s": 1500
}
~~~

**Result 28**

~~~
exit code 0, 120.8s
32 failed, 42 passed, 36 skipped, 5 warnings in 27.18s
18 files would be left unchanged.
same failures
 M src/transformers/generation_beam_search.py
 M src/transformers/generation_utils.py
 M tests/generation/test_generation_beam_search.py
 M tests/generation/test_generation_utils.py

~~~

**Assistant**

~~~
I fixed this: `beam_indices` from `generate()` now always point at the right rows of `output.scores`, so the token scores they select add up to `sequences_scores`. All the new tests pass. The 32 tests in `tests/generation` that still fail are the same ones that fail without my change; the ones I looked at need checkpoints from the Hub, which I can't reach here.

**Cause:** when a beam finished with the end-of-sequence token, its last index was counted from the start of its own batch item, not across the whole batch. That is the missing `+10` (`num_beams`) in your screenshot. It affected every batch item after the first, in both beam search and beam sampling.

**Group beam search had a related bug:** it counted every index within its group, so results could be wrong even with a single input.

**Changes in `src/transformers`:**
- **`generation_beam_search.py`**: `BeamSearchScorer.process` now records the position across all beams. It takes a new optional `group_index` argument, default 0.
- **`generation_utils.py`**: `group_beam_search` now tracks indices across all beams, the same way `beam_search` does.

**Tests:** I couldn't run your exact example because the BART checkpoint isn't available offline. Instead I used small BART and GPT-2 models with random weights and your settings (10 beams, 5 returned sequences, max length 10). They cover beam search, beam sampling and group beam search, and the bug showed up in them before the fix.

**Before you merge:**
- **An existing test has to change:** `test_beam_scorer_update` expected the old, wrong index, so the original version will fail with this fix. I updated it to expect the correct one, but test edits aren't part of the patch, so you'll need to make that change too.
- **Custom scorers:** a custom beam scorer used with `group_beam_search` must now accept `group_index` if it overrides `process` without `**kwargs`.
- **Not changed:** constrained beam search still doesn't return `beam_indices` at all.
~~~

Session completed.
