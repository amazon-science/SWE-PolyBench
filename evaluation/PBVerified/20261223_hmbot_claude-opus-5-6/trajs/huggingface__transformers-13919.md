# huggingface__transformers-13919

Local evaluation result: resolved.

Submitted patch SHA-256: `87a64109822f8d43a87cca1c3b11a9ab81f3ca18270f0e7f34f38de516a44ecd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
I'll start with the generation code and how it's tested.
~~~

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; python -c 'import transformers,torch; print(transformers.__file__, torch.__version__)'; grep -rn "max_new_tokens" src tests docs --include=* | head -60; grep -n "max_length" src/transformers/generation_utils.py
~~~

#### 2. bash

~~~
git log --oneline -12 -- src/transformers/generation_utils.py; git log --oneline -S'max_new_tokens' | head; cat src/transformers/generation_stopping_criteria.py tests/test_generation_stopping_criteria.py; grep -n "max_length" src/transformers/generation_tf_utils.py src/transformers/generation_flax_utils.py | head -80
~~~

#### 3. bash

~~~
sed -n 640,1130p src/transformers/generation_utils.py
~~~

**Result 1**

~~~
exit code 0, 8.3s
279ce5b70 Add an example of exporting BartModel + BeamSearch to ONNX module. (#13765)
0d309ce39 Raise exceptions instead of asserts (#13907)
5be59a364 Deploy docs for v4.11.3
/testbed/src/transformers/__init__.py 1.10.0+cu102
src/transformers/generation_utils.py:632:        self, max_length: Optional[int], max_time: Optional[float], max_new_tokens: Optional[int], start_length: int
src/transformers/generation_utils.py:639:        if max_new_tokens is not None:
src/transformers/generation_utils.py:640:            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))
src/transformers/generation_utils.py:665:        max_new_tokens: Optional[int] = None,
src/transformers/generation_utils.py:699:            max_new_tokens (:obj:`int`, `optional`, defaults to None):
src/transformers/generation_utils.py:701:                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose.
src/transformers/generation_utils.py:869:        if max_length is None and max_new_tokens is None:
src/transformers/generation_utils.py:872:        elif max_length is not None and max_new_tokens is not None:
src/transformers/generation_utils.py:875:                "Both `max_length` and `max_new_tokens` have been set but they serve the same purpose.", UserWarning
src/transformers/generation_utils.py:979:            max_length=max_length, max_time=max_time, max_new_tokens=max_new_tokens, start_length=cur_len
src/transformers/generation_stopping_criteria.py:62:    This class can be used to stop generation whenever the generated number of tokens exceeds :obj:`max_new_tokens`.
src/transformers/generation_stopping_criteria.py:69:        max_new_tokens (:obj:`int`):
src/transformers/generation_stopping_criteria.py:73:    def __init__(self, start_length: int, max_new_tokens: int):
src/transformers/generation_stopping_criteria.py:75:        self.max_new_tokens = max_new_tokens
src/transformers/generation_stopping_criteria.py:76:        self.max_length = start_length + max_new_tokens
tests/test_generation_stopping_criteria.py:62:    def test_max_new_tokens_criteria(self):
tests/test_generation_stopping_criteria.py:63:        criteria = MaxNewTokensCriteria(start_length=5, max_new_tokens=5)
tests/test_generation_utils.py:1620:    def test_max_new_tokens(self):
tests/test_generation_utils.py:1629:        max_new_tokens = 3
tests/test_generation_utils.py:1630:        outputs = bart_model.generate(input_ids, max_new_tokens=max_new_tokens)
tests/test_generation_utils.py:1635:        outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=max_new_tokens)
tests/test_generation_utils.py:1639:        # max_new_tokens and max_length serve the same purpose and should not be used together.
tests/test_generation_utils.py:1641:            outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=10, max_length=20)
64:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
68:            at each generation step. :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`torch.FloatTensor`
94:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
98:            at each generation step. :obj:`(max_length-1,)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor
134:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
138:            at each generation step. :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`torch.FloatTensor`
165:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
169:            at each generation step. :obj:`(max_length-1,)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor
205:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
212:            . :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor of
240:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
247:            . :obj:`(max_length-1,)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor of shape
286:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
293:            . :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor of
320:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
327:            . :obj:`(max_length-1,)`-shaped tuple of :obj:`torch.FloatTensor` with each tensor of shape
557:        max_length: int,
626:            processors.append(ForcedEOSTokenLogitsProcessor(max_length, forced_eos_token_id))
632:        self, max_length: Optional[int], max_time: Optional[float], max_new_tokens: Optional[int], start_length: int
635:        if max_length is not None:
636:            stopping_criteria.append(MaxLengthCriteria(max_length=max_length))
647:        max_length: Optional[int] = None,
697:            max_length (:obj:`int`, `optional`, defaults to :obj:`model.config.max_length`):
701:                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose.
783:                The id of the token to force as the last generated token when :obj:`max_length` is reached.
788:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
822:            >>> outputs = model.generate(max_length=40)
844:            >>> outputs = model.generate(input_ids=input_ids, max_length=20, num_return_sequences=3, do_sample=True)
853:            >>> outputs = model.generate(input_ids=input_ids, max_length=20, repetition_penalty=1.2)
864:            >>> outputs = model.generate(input_ids=input_ids, max_length=20, do_sample=True, bad_words_ids=bad_words_ids)
869:        if max_length is None and max_new_tokens is None:
871:            max_length = self.config.max_length
872:        elif max_length is not None and max_new_tokens is not None:
875:                "Both `max_length` and `max_new_tokens` have been set but they serve the same purpose.", UserWarning
878:        max_length = max_length if max_length is not None else self.config.max_length
935:        if input_ids.shape[-1] >= max_length:
938:                f"Input length of {input_ids_string} is {input_ids.shape[-1]}, but ``max_length`` is set to {max_length}."
939:                "This can lead to unexpected behavior. You should consider increasing ``config.max_length`` or ``max_length``."
966:            max_length=max_length,
979:            max_length=max_length, max_time=max_time, max_new_tokens=max_new_tokens, start_length=cur_len
1038:            if stopping_criteria.max_length is None:
1039:                raise ValueError("`max_length` needs to be a stopping_criteria for now.")
1074:            if stopping_criteria.max_length is None:
1075:                raise ValueError("`max_length` needs to be a stopping_criteria for now.")
1118:            if stopping_criteria.max_length is None:
1119:                raise ValueError("`max_length` needs to be a stopping_criteria for now.")
1124:                max_length=stopping_criteria.max_length,
1153:        max_length: Optional[int] = None,
1178:            max_length (:obj:`int`, `optional`, defaults to 20):
1196:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
1240:        if max_length is not None:
1242:                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
1245:            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
1378:        max_length: Optional[int] = None,
1406:            max_length (:obj:`int`, `optional`, defaults to 20):
1424:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
1476:        if max_length is not None:
1478:                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
1481:            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
1618:        max_length: Optional[int] = None,
1646:            max_length (:obj:`int`, `optional`, defaults to 20):
1664:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
1727:        if max_length is not None:
1729:                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
1732:            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
1875:            max_length=stopping_criteria.max_length,
1910:        max_length: Optional[int] = None,
1942:            max_length (:obj:`int`, `optional`, defaults to 20):
1960:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
2007:            ...     max_length=model.config.max_length,
2031:        if max_length is not None:
2033:                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
2036:            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
2178:            max_length=stopping_criteria.max_length,
2212:        max_length: Optional[int] = None,
2240:            max_length (:obj:`int`, `optional`, defaults to 20):
2258:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
2307:            ...     max_length=model.config.max_length,
2326:        if max_length is not None:
2328:                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
2331:            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
2519:            max_length=stopping_criteria.max_length,

~~~

**Result 2**

~~~
exit code 0, 5.8s
7a26307e3 Fixes for the documentation (#13361)
b13c6c18d correcting group beam search function output score bug (#13211)
1fec32adc Fix generation docstrings regarding input_ids=None (#12823)
33929448a Replace // operator with / operator + long() (#13013)
cee2d2135 [Flax Generation] Correct inconsistencies PyTorch/Flax (#12662)
1ed2ebf60 [style] consistent nn. and nn.functional (#12124)
1eb58b456 typo correction (#11973)
80d712fac Adding new argument `max_new_tokens` for generate. (#11476)
680d181ce Fix usage of head masks by PT encoder-decoder models' `generate()` function (#11621)
1e8e06862 Fixes a useless warning. (#11566)
980208650 Fixed docs for the shape of `scores` in `generate()` (#10057)
741d48f5c Remove max length beam scorer (#11378)
80d712fac Adding new argument `max_new_tokens` for generate. (#11476)
import time
import warnings
from abc import ABC
from copy import deepcopy
from typing import Optional

import torch

from .file_utils import add_start_docstrings


STOPPING_CRITERIA_INPUTS_DOCSTRING = r"""
    Args:
        input_ids (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`):
            Indices of input sequence tokens in the vocabulary.

            Indices can be obtained using :class:`~transformers.BertTokenizer`. See
            :meth:`transformers.PreTrainedTokenizer.encode` and :meth:`transformers.PreTrainedTokenizer.__call__` for
            details.

            `What are input IDs? <../glossary.html#input-ids>`__
        scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, config.vocab_size)`):
            Prediction scores of a language modeling head. These can be scores for each vocabulary token before SoftMax
            or scores for each vocabulary token after SoftMax.
        kwargs:
            Additional stopping criteria specific kwargs.

    Return:
        :obj:`bool`. :obj:`False` indicates we should continue, :obj:`True` indicates we should stop.

"""


class StoppingCriteria(ABC):
    """Abstract base class for all stopping criteria that can be applied during generation."""

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        raise NotImplementedError("StoppingCriteria needs to be subclassed")


class MaxLengthCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the full generated number of tokens exceeds :obj:`max_length`.
    Keep in mind for decoder-only type of transformers, this will include the initial prompted tokens.

    Args:
        max_length (:obj:`int`):
            The maximum length that the output sequence can have in number of tokens.
    """

    def __init__(self, max_length: int):
        self.max_length = max_length

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        return input_ids.shape[-1] >= self.max_length


class MaxNewTokensCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the generated number of tokens exceeds :obj:`max_new_tokens`.
    Keep in mind for decoder-only type of transformers, this will **not** include the initial prompted tokens. This is
    very close to :obj:`MaxLengthCriteria` but ignores the number of initial tokens.

    Args:
        start_length (:obj:`int`):
            The number of initial tokens.
        max_new_tokens (:obj:`int`):
            The maximum number of tokens to generate.
    """

    def __init__(self, start_length: int, max_new_tokens: int):
        self.start_length = start_length
        self.max_new_tokens = max_new_tokens
        self.max_length = start_length + max_new_tokens

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        return input_ids.shape[-1] >= self.max_length


class MaxTimeCriteria(StoppingCriteria):
    """
    This class can be used to stop generation whenever the full generation exceeds some amount of time. By default, the
    time will start being counted when you initialize this function. You can override this by passing an
    :obj:`initial_time`.

    Args:
        max_time (:obj:`float`):
            The maximum allowed time in seconds for the generation.
        initial_time (:obj:`float`, `optional`, defaults to :obj:`time.time()`):
            The start of the generation allowed time.
    """

    def __init__(self, max_time: float, initial_timestamp: Optional[float] = None):
        self.max_time = max_time
        self.initial_timestamp = time.time() if initial_timestamp is None else initial_timestamp

    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        return time.time() - self.initial_timestamp > self.max_time


class StoppingCriteriaList(list):
    @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        return any(criteria(input_ids, scores) for criteria in self)

    @property
    def max_length(self) -> Optional[int]:
        for stopping_criterium in self:
            if isinstance(stopping_criterium, MaxLengthCriteria):
                return stopping_criterium.max_length
            elif isinstance(stopping_criterium, MaxNewTokensCriteria):
                return stopping_criterium.max_length
        return None


def validate_stopping_criteria(stopping_criteria: StoppingCriteriaList, max_length: int) -> StoppingCriteriaList:
    stopping_max_length = stopping_criteria.max_length
    new_stopping_criteria = deepcopy(stopping_criteria)
    if stopping_max_length is not None and stopping_max_length != max_length:
        warnings.warn("You set different `max_length` for st
...[3412 characters omitted]...
:42:            at each generation step. :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`tf.Tensor` with
src/transformers/generation_tf_utils.py:68:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:72:            at each generation step. :obj:`(max_length-1,)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:108:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:112:            at each generation step. :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`tf.Tensor` with
src/transformers/generation_tf_utils.py:139:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:143:            at each generation step. :obj:`(max_length-1,)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:179:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:186:            . :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:213:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:220:            . :obj:`(max_length-1,)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:259:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:266:            . :obj:`(max_length-input_ids.shape[-1],)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:292:            The generated sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or
src/transformers/generation_tf_utils.py:299:            . :obj:`(max_length-1,)`-shaped tuple of :obj:`tf.Tensor` with each tensor of shape
src/transformers/generation_tf_utils.py:359:        max_length=None,
src/transformers/generation_tf_utils.py:405:            max_length (:obj:`int`, `optional`, defaults to 20):
src/transformers/generation_tf_utils.py:470:                The id of the token to force as the last generated token when :obj:`max_length` is reached.
src/transformers/generation_tf_utils.py:499:            outputs = model.generate(max_length=40)  # do greedy decoding
src/transformers/generation_tf_utils.py:514:            outputs = model.generate(input_ids=input_ids, max_length=40, temperature=0.7, num_return_sequences=3, do_sample=True)  # generate 3 candidates using sampling
src/transformers/generation_tf_utils.py:522:            outputs = model.generate(input_ids=input_ids, max_length=50, temperature=0.7, repetition_penalty=1.2)  # generate sequences
src/transformers/generation_tf_utils.py:530:            outputs = model.generate(input_ids=input_ids, max_length=100, do_sample=True, bad_words_ids=bad_words_ids)  # generate sequences without allowing bad_words to be generated
src/transformers/generation_tf_utils.py:540:        max_length = max_length if max_length is not None else self.config.max_length
src/transformers/generation_tf_utils.py:591:        assert isinstance(max_length, int) and max_length > 0, "`max_length` should be a strictly positive integer."
src/transformers/generation_tf_utils.py:732:            cur_len < max_length
src/transformers/generation_tf_utils.py:733:        ), f"The context has {cur_len} number of tokens, but `max_length` is only {max_length}. Please make sure that `max_length` is bigger than the number of tokens, by setting either `generate(max_length=...,...)` or `config.max_length = ...`"
src/transformers/generation_tf_utils.py:739:                max_length=max_length,
src/transformers/generation_tf_utils.py:768:                max_length=max_length,
src/transformers/generation_tf_utils.py:794:        max_length,
src/transformers/generation_tf_utils.py:820:        sent_lengths = tf.ones_like(input_ids[:, 0]) * max_length
src/transformers/generation_tf_utils.py:840:        while cur_len < max_length:
src/transformers/generation_tf_utils.py:1035:        max_length,
src/transformers/generation_tf_utils.py:1064:            BeamHypotheses(num_beams, max_length, length_penalty, early_stopping=early_stopping)
src/transformers/generation_tf_utils.py:1101:        while cur_len < max_length:
src/transformers/generation_tf_utils.py:1132:                    max_length=max_length,
src/transformers/generation_tf_utils.py:1369:            sent_max_len = min(tf.reduce_max(sent_lengths).numpy() + 1, max_length)
src/transformers/generation_tf_utils.py:1385:                    if sent_lengths[i] < max_length:
src/transformers/generation_tf_utils.py:1397:            assert (len(hypo) == max_length for hypo in best)
src/transformers/generation_tf_utils.py:1443:        self, logits, cur_len, max_length, forced_bos_token_id, forced_eos_token_id, **kwargs
src/transformers/generation_tf_utils.py:1452:        elif cur_len == max_length - 1 and forced_eos_token_id is not None:
src/transformers/generation_tf_utils.py:1622:    def __init__(self, num_beams, max_length, length_penalty, early_stopping):
src/transformers/generation_tf_utils.py:1626:        self.max_length = max_length - 1  # ignoring bos_token
src/transformers/generation_flax_utils.py:51:        sequences (:obj:`jnp.ndarray` of shape :obj:`(batch_size, max_length)`):
src/transformers/generation_flax_utils.py:65:        sequences (:obj:`jnp.ndarray` of shape :obj:`(batch_size, max_length)`):
src/transformers/generation_flax_utils.py:79:        sequences (:obj:`jnp.ndarray` of shape :obj:`(batch_size, max_length)`):
src/transformers/generation_flax_utils.py:159:        max_length: Optional[int] = None,
src/transformers/generation_flax_utils.py:195:            max_length (:obj:`int`, `optional`, defaults to 20):
src/transformers/generation_flax_utils.py:236:            >>> outputs = model.generate(input_ids=input_ids, max_length=20, top_k=30, do_sample=True)
src/transformers/generation_flax_utils.py:240:        max_length = max_length if max_length is not None else self.config.max_length
src/transformers/generation_flax_utils.py:263:                no_repeat_ngram_size, min_length, max_length, eos_token_id, forced_bos_token_id, forced_eos_token_id
src/transformers/generation_flax_utils.py:267:                max_length,
src/transformers/generation_flax_utils.py:278:                no_repeat_ngram_size, min_length, max_length, eos_token_id, forced_bos_token_id, forced_eos_token_id
src/transformers/generation_flax_utils.py:282:                max_length,
src/transformers/generation_flax_utils.py:307:                no_repeat_ngram_size, min_length, max_length, eos_token_id, forced_bos_token_id, forced_eos_token_id
src/transformers/generation_flax_utils.py:312:                max_length,
src/transformers/generation_flax_utils.py:355:        max_length: int,
src/transformers/generation_flax_utils.py:386:            processors.append(FlaxForcedEOSTokenLogitsProcessor(max_length, forced_eos_token_id))
src/transformers/generation_flax_utils.py:392:        max_length: Optional[int] = None,
src/transformers/generation_flax_utils.py:401:        max_length = max_length if max_length is not None else self.config.max_length
src/transformers/generation_flax_utils.py:412:        sequences = jnp.full((batch_size, max_length), pad_token_id, dtype=jnp.int32)
src/transformers/generation_flax_utils.py:422:        model_kwargs = self.prepare_inputs_for_generation(input_ids, max_length, **model_kwargs)
src/transformers/generation_flax_utils.py:435:            has_reached_max_length = state.cur_len == max_length
src/transformers/generation_flax_utils.py:437:            finish_generation = jnp.logical_or(has_reached_max_length, all_sequence_finished)
src/transformers/generation_flax_utils.py:478:        max_length: Optional[int] = None,
src/transformers/generation_flax_utils.py:489:        max_length = max_length if max_length is not None else self.config.max_length
src/transformers/generation_flax_utils.py:501:        sequences = jnp.full((batch_size, max_length), pad_token_id, dtype=jnp.int32)
src/transformers/generation_flax_utils.py:512:        model_kwargs = self.prepare_inputs_for_generation(input_ids, max_length, **model_kwargs)
src/transformers/generation_flax_utils.py:526:            has_reached_max_length = state.cur_len == max_length
src/transformers/generation_flax_utils.py:528:            finish_generation = jnp.logical_or(has_reached_max_length, all_sequence_finished)
src/transformers/generation_flax_utils.py:575:        max_length: Optional[int] = None,
src/transformers/generation_flax_utils.py:622:        max_length = max_length if max_length is not None else self.config.max_length
src/transformers/generation_flax_utils.py:635:        sequences = jnp.full((batch_size, num_beams, max_length), pad_token_id, dtype=jnp.int32)
src/transformers/generation_flax_utils.py:636:        running_sequences = jnp.full((batch_size, num_beams, max_length), pad_token_id, dtype=jnp.int32)
src/transformers/generation_flax_utils.py:659:        model_kwargs = self.prepare_inputs_for_generation(flatten_beam_dim(input_ids), max_length, **model_kwargs)
src/transformers/generation_flax_utils.py:676:            not_max_length_yet = state.cur_len < max_length
src/transformers/generation_flax_utils.py:679:            best_running_score = state.running_scores[:, -1:] / (max_length ** length_penalty)
src/transformers/generation_flax_utils.py:688:            return not_max_length_yet & still_open_beam & improvement_still_possible

~~~

**Result 3**

~~~
exit code 0, 0.3s
            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))
        return stopping_criteria

    @torch.no_grad()
    def generate(
        self,
        input_ids: Optional[torch.LongTensor] = None,
        max_length: Optional[int] = None,
        min_length: Optional[int] = None,
        do_sample: Optional[bool] = None,
        early_stopping: Optional[bool] = None,
        num_beams: Optional[int] = None,
        temperature: Optional[float] = None,
        top_k: Optional[int] = None,
        top_p: Optional[float] = None,
        repetition_penalty: Optional[float] = None,
        bad_words_ids: Optional[Iterable[int]] = None,
        bos_token_id: Optional[int] = None,
        pad_token_id: Optional[int] = None,
        eos_token_id: Optional[int] = None,
        length_penalty: Optional[float] = None,
        no_repeat_ngram_size: Optional[int] = None,
        encoder_no_repeat_ngram_size: Optional[int] = None,
        num_return_sequences: Optional[int] = None,
        max_time: Optional[float] = None,
        max_new_tokens: Optional[int] = None,
        decoder_start_token_id: Optional[int] = None,
        use_cache: Optional[bool] = None,
        num_beam_groups: Optional[int] = None,
        diversity_penalty: Optional[float] = None,
        prefix_allowed_tokens_fn: Optional[Callable[[int, torch.Tensor], List[int]]] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        output_scores: Optional[bool] = None,
        return_dict_in_generate: Optional[bool] = None,
        forced_bos_token_id: Optional[int] = None,
        forced_eos_token_id: Optional[int] = None,
        remove_invalid_values: Optional[bool] = None,
        synced_gpus: Optional[bool] = None,
        **model_kwargs,
    ) -> Union[GreedySearchOutput, SampleOutput, BeamSearchOutput, BeamSampleOutput, torch.LongTensor]:
        r"""
        Generates sequences for models with a language modeling head. The method currently supports greedy decoding,
        multinomial sampling, beam-search decoding, and beam-search multinomial sampling.

        Apart from :obj:`input_ids` and :obj:`attention_mask`, all the arguments below will default to the value of the
        attribute of the same name inside the :class:`~transformers.PretrainedConfig` of the model. The default values
        indicated are the default values of those config.

        Most of these parameters are explained in more detail in `this blog post
        <https://huggingface.co/blog/how-to-generate>`__.

        Parameters:

            input_ids (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
                The sequence used as a prompt for the generation. If :obj:`None` the method initializes it with
                :obj:`bos_token_id` and a batch size of 1.
            max_length (:obj:`int`, `optional`, defaults to :obj:`model.config.max_length`):
                The maximum length of the sequence to be generated.
            max_new_tokens (:obj:`int`, `optional`, defaults to None):
                The maximum numbers of tokens to generate, ignore the current number of tokens. Use either
                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose.
            min_length (:obj:`int`, `optional`, defaults to 10):
                The minimum length of the sequence to be generated.
            do_sample (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to use sampling ; use greedy decoding otherwise.
            early_stopping (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether to stop the beam search when at least ``num_beams`` sentences are finished per batch or not.
            num_beams (:obj:`int`, `optional`, defaults to 1):
                Number of beams for beam search. 1 means no beam search.
            temperature (:obj:`float`, `optional`, defaults to 1.0):
                The value used to module the next token probabilities.
            top_k (:obj:`int`, `optional`, defaults to 50):
                The number of highest probability vocabulary tokens to keep for top-k-filtering.
            top_p (:obj:`float`, `optional`, defaults to 1.0):
                If set to float < 1, only the most probable tokens with probabilities that add up to :obj:`top_p` or
                higher are kept for generation.
            repetition_penalty (:obj:`float`, `optional`, defaults to 1.0):
                The parameter for repetition penalty. 1.0 means no penalty. See `this paper
                <https://arxiv.org/pdf/1909.05858.pdf>`__ for more details.
            pad_token_id (:obj:`int`, `optional`):
                The id of the `padding` token.
            bos_token_id (:obj:`int`, `optional`):
                The id of the `beginning-of-sequence` token.
            eos_token_id (:obj:`int`, `optional`):
                The id of the `end-of-sequence` token.
            length_penalty (:obj:`float`, `optional`, defaults to 1.0):
                Exponential penalty to the length. 1.0 means no penalty. Set to values < 1.0 in order to encourage the
                model to generate shorter sequences, to a value > 1.0 in order to encourage the model to produce longer
                sequences.
            no_repeat_ngram_size (:obj:`int`, `optional`, defaults to 0):
                If set to int > 0, all ngrams of that size can only occur once.
            encoder_no_repeat_ngram_size (:obj:`int`, `optional`, defaults to 0):
                If set to int > 0, all ngrams of that size that occur in the ``encoder_input_ids`` cannot occur in the
                ``decoder_input_ids``.
            bad_words_ids(:obj:`List[List[int]]`, `optional`):
                List of token ids that are not allowed to be generated. In order to get the tokens of the words that
                should not appe
...[12074 characters omitted]...
d, eos_token_id
            )

        # special case if pad_token_id is not defined
        if pad_token_id is None and eos_token_id is not None:
            logger.warning(f"Setting `pad_token_id` to `eos_token_id`:{eos_token_id} for open-end generation.")
            pad_token_id = eos_token_id

        # Storing encoder_input_ids for logits_processor that could use them
        encoder_input_ids = input_ids if self.config.is_encoder_decoder else None

        if self.config.is_encoder_decoder:
            # add encoder_outputs to model_kwargs
            model_kwargs = self._prepare_encoder_decoder_kwargs_for_generation(input_ids, model_kwargs)

            # set input_ids as decoder_input_ids
            if "decoder_input_ids" in model_kwargs:
                input_ids = model_kwargs.pop("decoder_input_ids")
            else:
                input_ids = self._prepare_decoder_input_ids_for_generation(
                    input_ids, decoder_start_token_id=decoder_start_token_id, bos_token_id=bos_token_id
                )

            if "encoder_outputs" not in model_kwargs or not isinstance(model_kwargs["encoder_outputs"], ModelOutput):
                raise ValueError("Make sure that `model_kwargs` include `encoder_outputs` of type `ModelOutput`.")

        if input_ids.shape[-1] >= max_length:
            input_ids_string = "decoder_input_ids" if self.config.is_encoder_decoder else "input_ids"
            logger.warning(
                f"Input length of {input_ids_string} is {input_ids.shape[-1]}, but ``max_length`` is set to {max_length}."
                "This can lead to unexpected behavior. You should consider increasing ``config.max_length`` or ``max_length``."
            )

        # determine generation mode
        is_greedy_gen_mode = (num_beams == 1) and (num_beam_groups == 1) and do_sample is False
        is_sample_gen_mode = (num_beams == 1) and (num_beam_groups == 1) and do_sample is True
        is_beam_gen_mode = (num_beams > 1) and (num_beam_groups == 1) and do_sample is False
        is_beam_sample_gen_mode = (num_beams > 1) and (num_beam_groups == 1) and do_sample is True
        is_group_beam_gen_mode = (num_beams > 1) and (num_beam_groups > 1)
        if num_beam_groups > num_beams:
            raise ValueError("`num_beam_groups` has to be smaller or equal to `num_beams`")
        if is_group_beam_gen_mode and do_sample is True:
            raise ValueError(
                "Diverse beam search cannot be used in sampling mode. Make sure that `do_sample` is set to `False`."
            )

        # set model_kwargs
        model_kwargs["use_cache"] = use_cache

        # get distribution pre_processing samplers
        logits_processor = self._get_logits_processor(
            repetition_penalty=repetition_penalty,
            no_repeat_ngram_size=no_repeat_ngram_size,
            encoder_no_repeat_ngram_size=encoder_no_repeat_ngram_size,
            encoder_input_ids=encoder_input_ids,
            bad_words_ids=bad_words_ids,
            min_length=min_length,
            max_length=max_length,
            eos_token_id=eos_token_id,
            forced_bos_token_id=forced_bos_token_id,
            forced_eos_token_id=forced_eos_token_id,
            prefix_allowed_tokens_fn=prefix_allowed_tokens_fn,
            num_beams=num_beams,
            num_beam_groups=num_beam_groups,
            diversity_penalty=diversity_penalty,
            remove_invalid_values=remove_invalid_values,
        )

        cur_len = input_ids.shape[-1]
        stopping_criteria = self._get_stopping_criteria(
            max_length=max_length, max_time=max_time, max_new_tokens=max_new_tokens, start_length=cur_len
        )

        if is_greedy_gen_mode:
            if num_return_sequences > 1:
                raise ValueError(
                    f"num_return_sequences has to be 1, but is {num_return_sequences} when doing greedy search."
                )

            # greedy search
            return self.greedy_search(
                input_ids,
                logits_processor=logits_processor,
                stopping_criteria=stopping_criteria,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                output_scores=output_scores,
                return_dict_in_generate=return_dict_in_generate,
                synced_gpus=synced_gpus,
                **model_kwargs,
            )

        elif is_sample_gen_mode:
            # get probability distribution warper
            logits_warper = self._get_logits_warper(
                top_k=top_k, top_p=top_p, temperature=temperature, num_beams=num_beams
            )

            # expand input_ids with `num_return_sequences` additional sequences per batch
            input_ids, model_kwargs = self._expand_inputs_for_generation(
                input_ids,
                expand_size=num_return_sequences,
                is_encoder_decoder=self.config.is_encoder_decoder,
                **model_kwargs,
            )

            # sample
            return self.sample(
                input_ids,
                logits_processor=logits_processor,
                logits_warper=logits_warper,
                stopping_criteria=stopping_criteria,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                output_scores=output_scores,
                return_dict_in_generate=return_dict_in_generate,
                synced_gpus=synced_gpus,
                **model_kwargs,
            )

        elif is_beam_gen_mode:
            batch_size = input_ids.shape[0]

            length_penalty = length_penalty if length_penalty is not None else self.config.length_penalty
            early_stopping = early_stopping if early_stopping is not None else self.config.early_stopping

            if num_return_sequences > num_beams:
                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")

            if stopping_criteria.max_length is None:
                raise ValueError("`max_length` needs to be a stopping_criteria for now.")

            beam_scorer = BeamSearchScorer(
                batch_size=batch_size,
                num_beams=num_beams,
                device=self.device,
                length_penalty=length_penalty,
                do_early_stopping=early_stopping,
                num_beam_hyps_to_keep=num_return_sequences,
            )
            # interleave with `num_beams`
            input_ids, model_kwargs = self._expand_inputs_for_generation(
                input_ids, expand_size=num_beams, is_encoder_decoder=self.config.is_encoder_decoder, **model_kwargs
            )
            return self.beam_search(
                input_ids,
                beam_scorer,
                logits_processor=logits_processor,
                stopping_criteria=stopping_criteria,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                output_scores=output_scores,
                return_dict_in_generate=return_dict_in_generate,
                synced_gpus=synced_gpus,
                **model_kwargs,
            )

        elif is_beam_sample_gen_mode:
            logits_warper = self._get_logits_warper(
                top_k=top_k, top_p=top_p, temperature=temperature, num_beams=num_beams
            )

            batch_size = input_ids.shape[0] * num_return_sequences

            length_penalty = length_penalty if length_penalty is not None else self.config.length_penalty
            if stopping_criteria.max_length is None:
                raise ValueError("`max_length` needs to be a stopping_criteria for now.")
            beam_scorer = BeamSearchScorer(
                batch_size=batch_size,
                num_beams=num_beams,
                device=self.device,
                length_penalty=length_penalty,
                do_early_stopping=early_stopping,
            )

            # interleave with `num_beams * num_return_sequences`
            input_ids, model_kwargs = self._expand_inputs_for_generation(
                input_ids,
                expand_size=num_beams * num_return_sequences,
                is_encoder_decoder=self.config.is_encoder_decoder,
                **model_kwargs,
            )

            return self.beam_sample(
                input_ids,
                beam_scorer,
                logits_processor=logits_processor,
                logits_warper=logits_warper,
                stopping_criteria=stopping_criteria,
                pad_token_id=pad_token_id,
                eos_token_id=eos_token_id,
                output_scores=output_scores,
                return_dict_in_generate=return_dict_in_generate,
                synced_gpus=synced_gpus,
                **model_kwargs,
            )

        elif is_group_beam_gen_mode:
            batch_size = input_ids.shape[0]

            length_penalty = length_penalty if length_penalty is not None else self.config.length_penalty
            early_stopping = early_stopping if early_stopping is not None else self.config.early_stopping

            if num_return_sequences > num_beams:
                raise ValueError("`num_return_sequences` has to be smaller or equal to `num_beams`.")

            if num_beams % num_beam_groups != 0:
                raise ValueError("`num_beams` should be divisible by `num_beam_groups` for group beam search.")

            if stopping_criteria.max_length is None:
                raise ValueError("`max_length` needs to be a stopping_criteria for now.")

            diverse_beam_scorer = BeamSearchScorer(
                batch_size=batch_size,
                num_beams=num_beams,
                max_length=stopping_criteria.max_length,
                device=self.device,
                length_penalty=length_penalty,
                do_early_stopping=early_stopping,
                num_beam_hyps_to_keep=num_return_sequences,
                num_beam_groups=num_beam_groups,
            )

~~~

**Solver note**

~~~
The prompt already exceeds max_length=100, so only one token gets generated, and float16 isn't the cause. I'm checking whether line 878 still applies config.max_length despite max_new_tokens.


~~~

#### 4. bash

~~~
sed -n 555,642p src/transformers/generation_utils.py; echo -----; sed -n 866,935p src/transformers/generation_utils.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
        bad_words_ids: List[List[int]],
        min_length: int,
        max_length: int,
        eos_token_id: int,
        forced_bos_token_id: int,
        forced_eos_token_id: int,
        prefix_allowed_tokens_fn: Callable[[int, torch.Tensor], List[int]],
        num_beams: int,
        num_beam_groups: int,
        diversity_penalty: float,
        remove_invalid_values: bool,
    ) -> LogitsProcessorList:
        """
        This class returns a :obj:`~transformers.LogitsProcessorList` list object that contains all relevant
        :obj:`~transformers.LogitsProcessor` instances used to modify the scores of the language model head.
        """
        processors = LogitsProcessorList()

        # init warp parameters
        repetition_penalty = repetition_penalty if repetition_penalty is not None else self.config.repetition_penalty
        no_repeat_ngram_size = (
            no_repeat_ngram_size if no_repeat_ngram_size is not None else self.config.no_repeat_ngram_size
        )
        encoder_no_repeat_ngram_size = (
            encoder_no_repeat_ngram_size
            if encoder_no_repeat_ngram_size is not None
            else self.config.encoder_no_repeat_ngram_size
        )
        bad_words_ids = bad_words_ids if bad_words_ids is not None else self.config.bad_words_ids
        min_length = min_length if min_length is not None else self.config.min_length
        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id
        diversity_penalty = diversity_penalty if diversity_penalty is not None else self.config.diversity_penalty
        forced_bos_token_id = (
            forced_bos_token_id if forced_bos_token_id is not None else self.config.forced_bos_token_id
        )
        forced_eos_token_id = (
            forced_eos_token_id if forced_eos_token_id is not None else self.config.forced_eos_token_id
        )
        remove_invalid_values = (
            remove_invalid_values if remove_invalid_values is not None else self.config.remove_invalid_values
        )
        # instantiate processors list

        # the following idea is largely copied from this PR: https://github.com/huggingface/transformers/pull/5420/files
        # all samplers can be found in `generation_utils_samplers.py`
        if diversity_penalty is not None and diversity_penalty > 0.0:
            processors.append(
                HammingDiversityLogitsProcessor(
                    diversity_penalty=diversity_penalty, num_beams=num_beams, num_beam_groups=num_beam_groups
                )
            )
        if repetition_penalty is not None and repetition_penalty != 1.0:
            processors.append(RepetitionPenaltyLogitsProcessor(penalty=repetition_penalty))
        if no_repeat_ngram_size is not None and no_repeat_ngram_size > 0:
            processors.append(NoRepeatNGramLogitsProcessor(no_repeat_ngram_size))
        if encoder_no_repeat_ngram_size is not None and encoder_no_repeat_ngram_size > 0:
            if self.config.is_encoder_decoder:
                processors.append(EncoderNoRepeatNGramLogitsProcessor(encoder_no_repeat_ngram_size, encoder_input_ids))
            else:
                raise ValueError(
                    "It's impossible to use `encoder_no_repeat_ngram_size` with decoder-only architecture"
                )
        if bad_words_ids is not None:
            processors.append(NoBadWordsLogitsProcessor(bad_words_ids, eos_token_id))
        if min_length is not None and eos_token_id is not None and min_length > -1:
            processors.append(MinLengthLogitsProcessor(min_length, eos_token_id))
        if prefix_allowed_tokens_fn is not None:
            processors.append(PrefixConstrainedLogitsProcessor(prefix_allowed_tokens_fn, num_beams // num_beam_groups))
        if forced_bos_token_id is not None:
            processors.append(ForcedBOSTokenLogitsProcessor(forced_bos_token_id))
        if forced_eos_token_id is not None:
            processors.append(ForcedEOSTokenLogitsProcessor(max_length, forced_eos_token_id))
        if remove_invalid_values is True:
            processors.append(InfNanRemoveLogitsProcessor())
        return processors

    def _get_stopping_criteria(
        self, max_length: Optional[int], max_time: Optional[float], max_new_tokens: Optional[int], start_length: int
    ) -> StoppingCriteriaList:
        stopping_criteria = StoppingCriteriaList()
        if max_length is not None:
            stopping_criteria.append(MaxLengthCriteria(max_length=max_length))
        if max_time is not None:
            stopping_criteria.append(MaxTimeCriteria(max_time=max_time))
        if max_new_tokens is not None:
            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))
        return stopping_criteria

-----
        """

        # set init values
        if max_length is None and max_new_tokens is None:
            # Both are None, default
            max_length = self.config.max_length
        elif max_length is not None and max_new_tokens is not None:
            # Both are set, this is odd, raise a warning
            warnings.warn(
                "Both `max_length` and `max_new_tokens` have been set but they serve the same purpose.", UserWarning
            )

        max_length = max_length if max_length is not None else self.config.max_length
        num_beams = num_beams if num_beams is not None else self.config.num_beams
        num_beam_groups = num_beam_groups if num_beam_groups is not None else self.config.num_beam_groups
        do_sample = do_sample if do_sample is not None else self.config.do_sample
        num_return_sequences = (
            num_return_sequences if num_return_sequences is not None else self.config.num_return_sequences
        )

        pad_token_id = pad_token_id if pad_token_id is not None else self.config.pad_token_id
        bos_token_id = bos_token_id if bos_token_id is not None else self.config.bos_token_id
        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id

        output_scores = output_scores if output_scores is not None else self.config.output_scores
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict_in_generate = (
            return_dict_in_generate if return_dict_in_generate is not None else self.config.return_dict_in_generate
        )

        model_kwargs["output_attentions"] = output_attentions
        model_kwargs["output_hidden_states"] = output_hidden_states

        if input_ids is None and "inputs_embeds" not in model_kwargs:
            # init `input_ids` with bos_token_id
            input_ids = self._prepare_input_ids_for_generation(bos_token_id, model_kwargs.get("encoder_outputs"))

        if model_kwargs.get("attention_mask", None) is None:
            # init `attention_mask` depending on `pad_token_id`
            model_kwargs["attention_mask"] = self._prepare_attention_mask_for_generation(
                input_ids, pad_token_id, eos_token_id
            )

        # special case if pad_token_id is not defined
        if pad_token_id is None and eos_token_id is not None:
            logger.warning(f"Setting `pad_token_id` to `eos_token_id`:{eos_token_id} for open-end generation.")
            pad_token_id = eos_token_id

        # Storing encoder_input_ids for logits_processor that could use them
        encoder_input_ids = input_ids if self.config.is_encoder_decoder else None

        if self.config.is_encoder_decoder:
            # add encoder_outputs to model_kwargs
            model_kwargs = self._prepare_encoder_decoder_kwargs_for_generation(input_ids, model_kwargs)

            # set input_ids as decoder_input_ids
            if "decoder_input_ids" in model_kwargs:
                input_ids = model_kwargs.pop("decoder_input_ids")
            else:
                input_ids = self._prepare_decoder_input_ids_for_generation(
                    input_ids, decoder_start_token_id=decoder_start_token_id, bos_token_id=bos_token_id
                )

            if "encoder_outputs" not in model_kwargs or not isinstance(model_kwargs["encoder_outputs"], ModelOutput):
                raise ValueError("Make sure that `model_kwargs` include `encoder_outputs` of type `ModelOutput`.")

        if input_ids.shape[-1] >= max_length:

~~~

#### 5. bash

~~~
sed -n 1555,1760p tests/test_generation_utils.py; echo ----; sed -n 1,60p tests/test_generation_utils.py; git show 80d712fac --stat; git show 1e8e06862 | head -80
~~~

**Result 5**

~~~
exit code 0, 0.3s
        diverse_beam_scorer = BeamSearchScorer(
            batch_size=batch_size,
            num_beams=num_beams,
            device=torch_device,
            num_beam_hyps_to_keep=num_return_sequences,
            num_beam_groups=num_beam_groups,
        )
        with self.assertWarns(UserWarning):
            bart_model.group_beam_search(
                input_ids,
                diverse_beam_scorer,
                stopping_criteria=stopping_criteria,
                num_beams=num_beams,
                max_length=max_length,
                **model_kwargs,
            )

    def test_beam_search_warning_if_max_length_is_passed(self):
        article = """Justin Timberlake and Jessica Biel, welcome to parenthood."""
        bart_tokenizer = BartTokenizer.from_pretrained("sshleifer/bart-tiny-random")
        bart_model = BartForConditionalGeneration.from_pretrained("sshleifer/bart-tiny-random").to(torch_device)

        batch_size = 1
        num_beams = 3

        input_ids = bart_tokenizer(article, return_tensors="pt").input_ids.to(torch_device)
        input_ids = input_ids.expand(num_beams, -1)
        model_kwargs = bart_model._prepare_encoder_decoder_kwargs_for_generation(input_ids, {})

        stopping_criteria_max_length = 18
        stopping_criteria = StoppingCriteriaList([MaxLengthCriteria(max_length=stopping_criteria_max_length)])

        with self.assertWarns(UserWarning):
            beam_scorer = BeamSearchScorer(
                batch_size=batch_size,
                num_beams=num_beams,
                device=torch_device,
                max_length=10,
            )

        generated_ids = bart_model.beam_search(
            input_ids,
            num_beams=num_beams,
            stopping_criteria=stopping_criteria,
            beam_scorer=beam_scorer,
            **model_kwargs,
        )

        beam_scorer_no_max_len = BeamSearchScorer(
            batch_size=batch_size,
            num_beams=num_beams,
            device=torch_device,
        )

        generated_ids_no_max_len = bart_model.beam_search(
            input_ids,
            num_beams=num_beams,
            stopping_criteria=stopping_criteria,
            beam_scorer=beam_scorer_no_max_len,
            **model_kwargs,
        )

        # BeamSearchScorer max_length should not influence "real" max_length
        self.assertEqual(generated_ids.tolist(), generated_ids_no_max_len.tolist())

    def test_max_new_tokens(self):
        article = """Justin Timberlake and Jessica Biel, welcome to parenthood."""
        bart_tokenizer = BartTokenizer.from_pretrained("sshleifer/bart-tiny-random")
        bart_model = BartForConditionalGeneration.from_pretrained("sshleifer/bart-tiny-random").to(torch_device)
        input_ids = bart_tokenizer(article, return_tensors="pt").input_ids.to(torch_device)

        self.assertEqual(list(input_ids.shape), [1, 15])

        # Encoder decoder call
        max_new_tokens = 3
        outputs = bart_model.generate(input_ids, max_new_tokens=max_new_tokens)
        # 1 BOS + 3 new tokens
        self.assertEqual(list(outputs.shape), [1, 4])

        # Decoder only call
        outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=max_new_tokens)
        # 15 + 3 new tokens
        self.assertEqual(list(outputs.shape), [1, 18])

        # max_new_tokens and max_length serve the same purpose and should not be used together.
        with self.assertWarns(UserWarning):
            outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=10, max_length=20)
----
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


import inspect
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device


if is_torch_available():
    import torch

    from transformers import BartForConditionalGeneration, BartTokenizer, top_k_top_p_filtering
    from transformers.generation_beam_search import BeamSearchScorer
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
    from transformers.generation_stopping_criteria import MaxLengthCriteria, StoppingCriteriaList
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

commit 80d712fac6ccae308a2f408ebbc0c4d8c482d509
Author: [author removed]
Date:   Thu May 27 14:22:58 2021 +0200

    Adding new argument `max_new_tokens` for generate. (#11476)

    * Adding new argument `max_new_tokens` for generate.

    This is a proposal to add a new argument `max_new_tokens` to `generate`.
    This include a `MaxNewTokensCriteria` that enables callers that don't
    know about the token length ahead (like pipelines callers) to manage
    more easily the length of their generated output.

    * Adding a test for the user warning when both`max_length` and
    `max_new_tokens` are used together.

    * Removed redundant `no_grad`.

 src/transformers/generation_stopping_criteria.py | 25 ++++++++++++++++++++++
 src/transformers/generation_utils.py             | 27 +++++++++++++++++++-----
 tests/test_generation_stopping_criteria.py       | 16 ++++++++++++++
 tests/test_generation_utils.py                   | 23 ++++++++++++++++++++
 4 files changed, 86 insertions(+), 5 deletions(-)
commit 1e8e06862ff6fb7dcbec91ad85536a41ba7a6f02
Author: [author removed]
Date:   Mon May 3 18:48:13 2021 +0200

    Fixes a useless warning. (#11566)

    Fixes #11525

diff --git a/src/transformers/generation_utils.py b/src/transformers/generation_utils.py
index 8798052e7..87bca772f 100644
--- a/src/transformers/generation_utils.py
+++ b/src/transformers/generation_utils.py
@@ -959,12 +959,6 @@ class GenerationMixin:
         )

         stopping_criteria = self._get_stopping_criteria(max_length=max_length, max_time=max_time)
-        if max_length is not None:
-            warnings.warn(
-                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
-                UserWarning,
-            )
-            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)

         if is_greedy_gen_mode:
             if num_return_sequences > 1:

~~~

#### 6. bash

~~~
sed -n 1,130p tests/test_generation_stopping_criteria.py; grep -rn "MaxNewTokensCriteria\|_get_stopping_criteria\|def generate(" src docs templates examples tests | grep -v "generation_utils.py:[0-9]*:  *>>>"; grep -n "max_length\|generate" src/transformers/pipelines/text_generation.py; ls ~/.cache/huggingface 2>&1 | head
~~~

**Result 6**

~~~
exit code 0, 0.6s
import time
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, torch_device

from .test_modeling_common import ids_tensor


if is_torch_available():
    import torch

    from transformers.generation_stopping_criteria import (
        MaxLengthCriteria,
        MaxNewTokensCriteria,
        MaxTimeCriteria,
        StoppingCriteriaList,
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

        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(criteria(input_ids, scores))

    def test_max_length_criteria(self):
        criteria = MaxLengthCriteria(max_length=10)

        input_ids, scores = self._get_tensors(5)
        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(criteria(input_ids, scores))

    def test_max_new_tokens_criteria(self):
        criteria = MaxNewTokensCriteria(start_length=5, max_new_tokens=5)

        input_ids, scores = self._get_tensors(5)
        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(9)
        self.assertFalse(criteria(input_ids, scores))

        input_ids, scores = self._get_tensors(10)
        self.assertTrue(criteria(input_ids, scores))

        criteria_list = StoppingCriteriaList([criteria])
        self.assertEqual(criteria_list.max_length, 10)

    def test_max_time_criteria(self):
        input_ids, scores = self._get_tensors(5)

        criteria = MaxTimeCriteria(max_time=0.1)
        self.assertFalse(criteria(input_ids, scores))

        criteria = MaxTimeCriteria(max_time=0.1, initial_timestamp=time.time() - 0.2)
        self.assertTrue(criteria(input_ids, scores))

    def test_validate_stopping_criteria(self):
        validate_stopping_criteria(StoppingCriteriaList([MaxLengthCriteria(10)]), 10)

        with self.assertWarns(UserWarning):
            validate_stopping_criteria(StoppingCriteriaList([MaxLengthCriteria(10)]), 11)

        stopping_criteria = validate_stopping_criteria(StoppingCriteriaList(), 11)

        self.assertEqual(len(stopping_criteria), 1)
src/transformers/models/rag/modeling_tf_rag.py:1045:    def generate(
src/transformers/models/rag/modeling_tf_rag.py:1716:    def generate(
src/transformers/models/rag/modeling_rag.py:896:    def generate(
src/transformers/models/rag/modeling_rag.py:1352:    def generate(
src/transformers/generation_utils.py:45:    MaxNewTokensCriteria,
src/transformers/generation_utils.py:631:    def _get_stopping_criteria(
src/transformers/generation_utils.py:640:            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))
src/transformers/generation_utils.py:644:    def generate(
src/transformers/generation_utils.py:978:        stopping_criteria = self._get_stopping_criteria(
src/transformers/generation_stopping_criteria.py:60:class MaxNewTokensCriteria(StoppingCriteria):
src/transformers/generation_stopping_criteria.py:115:            elif isinstance(stopping_criterium, MaxNewTokensCriteria):
src/transformers/generation_flax_utils.py:156:    def generate(
src/transformers/generation_tf_utils.py:356:    def generate(
tests/test_generation_stopping_criteria.py:15:        MaxNewTokensCriteria,
tests/test_generation_stopping_criteria.py:63:        criteria = MaxNewTokensCriteria(start_length=5, max_new_tokens=5)
51:            # It also defines both some preprocess_kwargs and generate_kwargs
65:                # Recalculate some generate_kwargs linked to prefix.
78:        **generate_kwargs
88:            if "max_length" in generate_kwargs:
89:                generate_kwargs["max_length"] += prefix_length
91:                generate_kwargs["max_length"] = self.model.config.max_length + prefix_length
93:            if "min_length" in generate_kwargs:
94:                generate_kwargs["min_length"] += prefix_length
96:        forward_params = generate_kwargs
139:            generate_kwargs:
140:                Additional keyword arguments to pass along to the generate method of the model (see the generate method
146:            - **generated_text** (:obj:`str`, present when ``return_text=True``) -- The generated text.
147:            - **generated_token_ids** (:obj:`torch.Tensor` or :obj:`tf.Tensor`, present when ``return_tensors=True``)
148:              -- The token ids of the generated text.
159:    def _forward(self, model_inputs, **generate_kwargs):
165:        generated_sequence = self.model.generate(input_ids=input_ids, **generate_kwargs)  # BS x SL
166:        return {"generated_sequence": generated_sequence, "input_ids": input_ids, "prompt_text": prompt_text}
169:        generated_sequence = model_outputs["generated_sequence"]
172:        if self.framework == "pt" and generated_sequence is not None:
173:            generated_sequence = generated_sequence.cpu()
174:        generated_sequence = generated_sequence.numpy().tolist()
176:            record = {"generated_token_ids": generated_sequence}
180:            for sequence in generated_sequence:
204:                item = {"generated_text": all_text}
/usr/bin/ls: cannot access '/root/.cache/huggingface': No such file or directory

~~~

#### 7. bash

~~~
sed -n 555,640p src/transformers/models/rag/modeling_rag.py | head -5; grep -n "max_length\|max_new" src/transformers/models/rag/modeling_rag.py; sed -n 1236,1250p src/transformers/generation_utils.py; grep -n "max_length" src/transformers/generation_beam_search.py
~~~

**Result 7**

~~~
exit code 0, 0.3s
        r"""
        Returns:

        Example::

959:            sequences. The second dimension (sequence length) is either equal to :obj:`max_length` or shorter if all
1359:        max_length=None,
1418:            max_length (:obj:`int`, `optional`, defaults to 20):
1477:                The id of the token to force as the last generated token when :obj:`max_length` is reached.
1484:            sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or shorter if all
1491:        max_length = max_length if max_length is not None else self.config.max_length
1579:            max_length=max_length,
1598:                max_length=max_length,
1620:                max_length=max_length,
        """
        # init values
        logits_processor = logits_processor if logits_processor is not None else LogitsProcessorList()
        stopping_criteria = stopping_criteria if stopping_criteria is not None else StoppingCriteriaList()
        if max_length is not None:
            warnings.warn(
                "`max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.",
                UserWarning,
            )
            stopping_criteria = validate_stopping_criteria(stopping_criteria, max_length)
        pad_token_id = pad_token_id if pad_token_id is not None else self.config.pad_token_id
        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id
        output_scores = output_scores if output_scores is not None else self.config.output_scores
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
82:        sequences. The second dimension (sequence_length) is either equal to :obj:`max_length` or shorter if all
114:        max_length: int,
133:        max_length (:obj:`int`):
195:        if "max_length" in kwargs:
197:                "Passing `max_length` to BeamSearchScorer is deprecated and has no effect."
198:                "`max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`"
289:        max_length: int,
327:        sent_max_len = min(sent_lengths.max().item() + 1, max_length)
337:            if sent_lengths[i] < max_length:

~~~

**Solver note**

~~~
Confirmed: `max_new_tokens` is overridden by the default `MaxLengthCriteria` of 20, so long prompts still get one token, and forced EOS has the same wrong length. Next I'll check the pipeline's own `max_length` for prefixed models and whether the tests can run offline.


~~~

#### 8. bash

~~~
sed -n 45,166p src/transformers/pipelines/text_generation.py; cat tests/test_pipelines_text_generation.py; grep -n "max_length" src/transformers/pipelines/text2text_generation.py src/transformers/pipelines/conversational.py
~~~

**Result 8**

~~~
exit code 0, 0.4s
        self.check_model_type(
            TF_MODEL_FOR_CAUSAL_LM_MAPPING if self.framework == "tf" else MODEL_FOR_CAUSAL_LM_MAPPING
        )
        if "prefix" not in self._preprocess_params:
            # This is very specific. The logic is quite complex and needs to be done
            # as a "default".
            # It also defines both some preprocess_kwargs and generate_kwargs
            # which is why we cannot put them in their respective methods.
            prefix = None
            if self.model.config.prefix is not None:
                prefix = self.model.config.prefix
            if prefix is None and self.model.__class__.__name__ in [
                "XLNetLMHeadModel",
                "TransfoXLLMHeadModel",
                "TFXLNetLMHeadModel",
                "TFTransfoXLLMHeadModel",
            ]:
                # For XLNet and TransformerXL we add an article to the prompt to give more state to the model.
                prefix = self.XL_PREFIX
            if prefix is not None:
                # Recalculate some generate_kwargs linked to prefix.
                preprocess_params, forward_params, _ = self._sanitize_parameters(prefix=prefix, **self._forward_params)
                self._preprocess_params = {**self._preprocess_params, **preprocess_params}
                self._forward_params = {**self._forward_params, **forward_params}

    def _sanitize_parameters(
        self,
        return_full_text=None,
        return_tensors=None,
        return_text=None,
        return_type=None,
        clean_up_tokenization_spaces=None,
        prefix=None,
        **generate_kwargs
    ):
        preprocess_params = {}
        if prefix is not None:
            preprocess_params["prefix"] = prefix
        if prefix:
            prefix_inputs = self.tokenizer(
                prefix, padding=False, add_special_tokens=False, return_tensors=self.framework
            )
            prefix_length = prefix_inputs["input_ids"].shape[-1]
            if "max_length" in generate_kwargs:
                generate_kwargs["max_length"] += prefix_length
            else:
                generate_kwargs["max_length"] = self.model.config.max_length + prefix_length

            if "min_length" in generate_kwargs:
                generate_kwargs["min_length"] += prefix_length

        forward_params = generate_kwargs

        postprocess_params = {}
        if return_full_text is not None and return_type is None:
            return_type = ReturnType.FULL_TEXT if return_full_text else ReturnType.NEW_TEXT
        if return_tensors is not None and return_type is None:
            return_type = ReturnType.TENSORS
        if return_type is not None:
            postprocess_params["return_type"] = return_type
        if clean_up_tokenization_spaces is not None:
            postprocess_params["clean_up_tokenization_spaces"] = clean_up_tokenization_spaces

        return preprocess_params, forward_params, postprocess_params

    # overriding _parse_and_tokenize to allow for unusual language-modeling tokenizer arguments
    def _parse_and_tokenize(self, *args, **kwargs):
        """
        Parse arguments and tokenize
        """
        # Parse arguments
        if self.model.__class__.__name__ in ["TransfoXLLMHeadModel"]:
            kwargs.update({"add_space_before_punct_symbol": True})

        return super()._parse_and_tokenize(*args, **kwargs)

    def __call__(self, text_inputs, **kwargs):
        """
        Complete the prompt(s) given as inputs.

        Args:
            args (:obj:`str` or :obj:`List[str]`):
                One or several prompts (or one list of prompts) to complete.
            return_tensors (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to include the tensors of predictions (as token indices) in the outputs.
            return_text (:obj:`bool`, `optional`, defaults to :obj:`True`):
                Whether or not to include the decoded texts in the outputs.
            return_full_text (:obj:`bool`, `optional`, defaults to :obj:`True`):
                If set to :obj:`False` only added text is returned, otherwise the full text is returned Only meaningful
                if `return_text` is set to True.
            clean_up_tokenization_spaces (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to clean up the potential extra spaces in the text output.
            prefix (:obj:`str`, `optional`):
                Prefix added to prompt.
            generate_kwargs:
                Additional keyword arguments to pass along to the generate method of the model (see the generate method
                corresponding to your framework `here <./model.html#generative-models>`__).

        Return:
            A list or a list of list of :obj:`dict`: Each result comes as a dictionary with the following keys:

            - **generated_text** (:obj:`str`, present when ``return_text=True``) -- The generated text.
            - **generated_token_ids** (:obj:`torch.Tensor` or :obj:`tf.Tensor`, present when ``return_tensors=True``)
              -- The token ids of the generated text.
        """
        return super().__call__(text_inputs, **kwargs)

    def preprocess(self, prompt_text, prefix=""):
        inputs = self.tokenizer(
            prefix + prompt_text, padding=False, add_special_tokens=False, return_tensors=self.framework
        )
        inputs["prompt_text"] = prompt_text
        return inputs

    def _forward(self, model_inputs, **generate_kwargs):
        input_ids = model_inputs["input_ids"]
        # Allow empty prompts
        if input_ids.shape[1] == 0:
            input_ids = None
        prompt_text = model_inputs.pop("prompt_text")
        generated_sequence = self.model.generate(input_ids=input_ids, **generate_kwargs)  # BS x SL
        return {"generated_sequence": generated_sequence, "input_ids": input_ids, "prompt_text": prompt_text}
# Copyright 2020 The HuggingFace Team. All rights reserved.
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

from transformers import MODEL_FOR_CAUSAL_LM_MAPPING, TF_MODEL_FOR_CAUSAL_LM_MAPPING, TextGenerationPipeline, pipeline
from transformers.testing_utils import is_pipeline_test, require_tf, require_torch

from .test_pipelines_common import ANY, PipelineTestCaseMeta


@is_pipeline_test
class TextGenerationPipelineTests(unittest.TestCase, metaclass=PipelineTestCaseMeta):
    model_mapping = MODEL_FOR_CAUSAL_LM_MAPPING
    tf_model_mapping = TF_MODEL_FOR_CAUSAL_LM_MAPPING

    @require_torch
    def test_small_model_pt(self):
        text_generator = pipeline(task="text-generation", model="sshleifer/tiny-ctrl", framework="pt")
        # Using `do_sample=False` to force deterministic output
        outputs = text_generator("This is a test", do_sample=False)
        self.assertEqual(
            outputs,
            [
                {
                    "generated_text": "This is a test ☃ ☃ segmental segmental segmental 议议eski eski flutter flutter Lacy oscope. oscope. FiliFili@@"
                }
            ],
        )

        outputs = text_generator(["This is a test", "This is a second test"])
        self.assertEqual(
            outputs,
            [
                [
                    {
                        "generated_text": "This is a test ☃ ☃ segmental segmental segmental 议议eski eski flutter flutter Lacy oscope. oscope. FiliFili@@"
                    }
                ],
                [
                    {
                        "generated_text": "This is a second test ☃ segmental segmental segmental 议议eski eski flutter flutter Lacy oscope. oscope. FiliFili@@"
                    }
                ],
            ],
        )

    @require_tf
    def test_small_model_tf(self):
        text_generator = pipeline(task="text-generation", model="sshleifer/tiny-ctrl", framework="tf")

        # Using `do_sample=False` to force deterministic output
        outputs = text_generator("This is a test", do_sample=False)
        self.assertEqual(
            outputs,
            [
                {
                    "generated_text": "This is a test FeyFeyFey(Croatis.), s.), Cannes Cannes Cannes 閲閲Cannes Cannes Cannes 攵 please,"
                }
            ],
        )

        outputs = text_generator(["This is a test", "This is a second test"], do_sample=False)
        self.assertEqual(
            outputs,
            [
                [
                    {
                        "generated_text": "This is a test FeyFeyFey(Croatis.), s.), Cannes Cannes Cannes 閲閲Cannes Cannes Cannes 攵 please,"
                    }
                ],
                [
                    {
                        "generated_text": "This is a second test Chieftain Chieftain prefecture prefecture prefecture Cannes Cannes Cannes 閲閲Cannes Cannes Cannes 攵 please,"
                    }
                ],
            ],
        )

    def run_pipeline_test(self, model, tokenizer, feature_extractor):
        text_generator = TextGenerationPipeline(model=model, tokenizer=tokenizer)
        outputs = text_generator("This is a test")
        self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        self.assertTrue(outputs[0]["generated_text"].startswith("This is a test"))

        outputs = text_generator("This is a test", return_full_text=False)
        self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        self.assertNotIn("This is a test", outputs[0]["generated_text"])

        text_generator = pipeline(task="text-generation", model=model, tokenizer=tokenizer, return_full_text=False)
        outputs = text_generator("This is a test")
        self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        self.assertNotIn("This is a test", outputs[0]["generated_text"])

        outputs = text_generator("This is a test", return_full_text=True)
        self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        self.assertTrue(outputs[0]["generated_text"].startswith("This is a test"))

        # Empty prompt is slighly special
        # it requires BOS token to exist.
        # Special case for Pegasus which will always append EOS so will
        # work even without BOS.
        if text_generator.tokenizer.bos_token_id is not None or "Pegasus" in tokenizer.__class__.__name__:
            outputs = text_generator("")
            self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        else:
            with self.assertRaises((ValueError, AssertionError)):
                outputs = text_generator("")
src/transformers/pipelines/text2text_generation.py:80:    def check_inputs(self, input_length: int, min_length: int, max_length: int):
src/transformers/pipelines/text2text_generation.py:123:                to truncate the input to fit the model's max_length instead of throwing an error down the line.
src/transformers/pipelines/text2text_generation.py:152:        generate_kwargs["max_length"] = generate_kwargs.get("max_length", self.model.config.max_length)
src/transformers/pipelines/text2text_generation.py:153:        self.check_inputs(input_length, generate_kwargs["min_length"], generate_kwargs["max_length"])
src/transformers/pipelines/text2text_generation.py:188:        summarizer("An apple a day, keeps the doctor away", min_length=5, max_length=20)
src/transformers/pipelines/text2text_generation.py:192:        summarizer("An apple a day, keeps the doctor away", min_length=5, max_length=20)
src/transformers/pipelines/text2text_generation.py:225:    def check_inputs(self, input_length: int, min_length: int, max_length: int) -> bool:
src/transformers/pipelines/text2text_generation.py:235:        if input_length < max_length:
src/transformers/pipelines/text2text_generation.py:237:                f"Your max_length is set to {max_length}, but you input_length is only {input_length}. You might "
src/transformers/pipelines/text2text_generation.py:238:                "consider decreasing max_length manually, e.g. summarizer('...', max_length=50)"
src/transformers/pipelines/text2text_generation.py:262:    def check_inputs(self, input_length: int, min_length: int, max_length: int):
src/transformers/pipelines/text2text_generation.py:263:        if input_length > 0.9 * max_length:
src/transformers/pipelines/text2text_generation.py:265:                f"Your input_length: {input_length} is bigger than 0.9 * max_length: {max_length}. You might consider "
src/transformers/pipelines/text2text_generation.py:266:                "increasing your max_length manually, e.g. translator('...', max_length=400)"
src/transformers/pipelines/conversational.py:210:        if "max_length" in generate_kwargs:
src/transformers/pipelines/conversational.py:211:            forward_params["max_length"] = generate_kwargs["max_length"]
src/transformers/pipelines/conversational.py:212:            # self.max_length = generate_kwargs.get("max_length", self.model.config.max_length)
src/transformers/pipelines/conversational.py:267:        max_length = generate_kwargs.get("max_length", self.model.config.max_length)
src/transformers/pipelines/conversational.py:270:        if max_length - minimum_tokens < n:
src/transformers/pipelines/conversational.py:271:            logger.warning(f"Conversation input is to long ({n}), trimming it to ({max_length} - {minimum_tokens})")
src/transformers/pipelines/conversational.py:272:            trim = max_length - minimum_tokens
src/transformers/pipelines/conversational.py:277:        model_inputs["max_length"] = max_length
src/transformers/pipelines/conversational.py:306:        if len(input_ids) > self.tokenizer.model_max_length:
src/transformers/pipelines/conversational.py:307:            input_ids = input_ids[-self.tokenizer.model_max_length :]

~~~

#### 9. bash

~~~
{
 "command": "env | grep -i \"hf_\\|transformers\\|cache\"; python -m pytest -q tests/test_generation_utils.py tests/test_generation_stopping_criteria.py tests/test_pipelines_text_generation.py 2>&1 | tail -30; grep -rn \"Input length of\" src tests | head",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 16.1s
..s...........sssssssssssssssssssssssssssssssss                          [100%]
=============================== warnings summary ===============================
src/transformers/models/auto/dynamic.py:76
  /testbed/src/transformers/models/auto/dynamic.py:76: DeprecationWarning: invalid escape sequence \s
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/models/auto/dynamic.py:78
  /testbed/src/transformers/models/auto/dynamic.py:78: DeprecationWarning: invalid escape sequence \s
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
13 passed, 34 skipped, 2 warnings in 9.08s
/usr/bin/grep: src/transformers/__pycache__/generation_utils.cpython-38.pyc: binary file matches
src/transformers/generation_utils.py:938:                f"Input length of {input_ids_string} is {input_ids.shape[-1]}, but ``max_length`` is set to {max_length}."

~~~

**Assistant**

~~~
The pipelines have the same problem: each fills in `max_length` from the config before it calls `generate`. I'll look at those two, and at why 34 tests are skipped.
~~~

#### 10. bash

~~~
sed -n 62,175p src/transformers/pipelines/text2text_generation.py; echo; echo ------; sed -n 218,270p src/transformers/pipelines/text2text_generation.py; echo -----; sed -n 185,320p src/transformers/pipelines/conversational.py
~~~

**Result 10**

~~~
exit code 0, 0.3s
    ):
        preprocess_params = {}
        if truncation is not None:
            preprocess_params["truncation"] = truncation

        forward_params = generate_kwargs

        postprocess_params = {}
        if return_tensors is not None and return_type is None:
            return_type = ReturnType.TENSORS if return_tensors else ReturnType.TEXT
        if return_type is not None:
            postprocess_params["return_type"] = return_type

        if clean_up_tokenization_spaces is not None:
            postprocess_params["clean_up_tokenization_spaces"] = clean_up_tokenization_spaces

        return preprocess_params, forward_params, postprocess_params

    def check_inputs(self, input_length: int, min_length: int, max_length: int):
        """
        Checks whether there might be something wrong with given input with regard to the model.
        """
        return True

    def _parse_and_tokenize(self, *args, truncation):
        prefix = self.model.config.prefix if self.model.config.prefix is not None else ""
        if isinstance(args[0], list):
            if self.tokenizer.pad_token_id is None:
                raise ValueError("Please make sure that the tokenizer has a pad_token_id when using a batch input")
            args = ([prefix + arg for arg in args[0]],)
            padding = True

        elif isinstance(args[0], str):
            args = (prefix + args[0],)
            padding = False
        else:
            raise ValueError(
                f" `args[0]`: {args[0]} have the wrong format. The should be either of type `str` or type `list`"
            )
        inputs = self.tokenizer(*args, padding=padding, truncation=truncation, return_tensors=self.framework)
        # This is produced by tokenizers but is an invalid generate kwargs
        if "token_type_ids" in inputs:
            del inputs["token_type_ids"]
        return inputs

    def __call__(self, *args, **kwargs):
        r"""
        Generate the output text(s) using text(s) given as inputs.

        Args:
            args (:obj:`str` or :obj:`List[str]`):
                Input text for the encoder.
            return_tensors (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to include the tensors of predictions (as token indices) in the outputs.
            return_text (:obj:`bool`, `optional`, defaults to :obj:`True`):
                Whether or not to include the decoded texts in the outputs.
            clean_up_tokenization_spaces (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to clean up the potential extra spaces in the text output.
            truncation (:obj:`TruncationStrategy`, `optional`, defaults to :obj:`TruncationStrategy.DO_NOT_TRUNCATE`):
                The truncation strategy for the tokenization within the pipeline.
                :obj:`TruncationStrategy.DO_NOT_TRUNCATE` (default) will never truncate, but it is sometimes desirable
                to truncate the input to fit the model's max_length instead of throwing an error down the line.
            generate_kwargs:
                Additional keyword arguments to pass along to the generate method of the model (see the generate method
                corresponding to your framework `here <./model.html#generative-models>`__).

        Return:
            A list or a list of list of :obj:`dict`: Each result comes as a dictionary with the following keys:

            - **generated_text** (:obj:`str`, present when ``return_text=True``) -- The generated text.
            - **generated_token_ids** (:obj:`torch.Tensor` or :obj:`tf.Tensor`, present when ``return_tensors=True``)
              -- The token ids of the generated text.
        """

        result = super().__call__(*args, **kwargs)
        if isinstance(result, dict):
            return [result]
        return result

    def preprocess(self, inputs, truncation=TruncationStrategy.DO_NOT_TRUNCATE, **kwargs):
        inputs = self._parse_and_tokenize(inputs, truncation=truncation, **kwargs)
        return inputs

    def _forward(self, model_inputs, **generate_kwargs):
        if self.framework == "pt":
            input_length = model_inputs["input_ids"].shape[-1]
        elif self.framework == "tf":
            input_length = tf.shape(model_inputs["input_ids"])[-1].numpy()

        generate_kwargs["min_length"] = generate_kwargs.get("min_length", self.model.config.min_length)
        generate_kwargs["max_length"] = generate_kwargs.get("max_length", self.model.config.max_length)
        self.check_inputs(input_length, generate_kwargs["min_length"], generate_kwargs["max_length"])
        output_ids = self.model.generate(**model_inputs, **generate_kwargs)
        return {"output_ids": output_ids}

    def postprocess(self, model_outputs, return_type=ReturnType.TEXT, clean_up_tokenization_spaces=False):
        record = {}
        if return_type == ReturnType.TENSORS:
            record = {f"{self.return_name}_token_ids": model_outputs}
        elif return_type == ReturnType.TEXT:
            record = {
                f"{self.return_name}_text": self.tokenizer.decode(
                    model_outputs["output_ids"][0],
                    skip_special_tokens=True,
                    clean_up_tokenization_spaces=clean_up_tokenization_spaces,
                )
            }
        return record


@add_end_docstrings(PIPELINE_INIT_ARGS)
class SummarizationPipeline(Text2TextGenerationPipeline):
    """
    Summarize news articles and other documents.

------
            - **summary_text** (:obj:`str`, present when ``return_text=True``) -- The summary of the corresponding
              input.
            - **summary_token_ids** (:obj:`torch.Tensor` or :obj:`tf.Tensor`, present when ``return_tensors=True``) --
              The token ids of the summary.
        """
        return super().__call__(*args, **kwargs)

    def check_inputs(self, input_length: int, min_length: int, max_length: int) -> bool:
        """
        Checks whether there might be something wrong with given input with regard to the model.
        """
        if input_length < min_length // 2:
            logger.warning(
                f"Your min_length is set to {min_length}, but you input_length is only {input_length}. You might "
                "consider decreasing min_length manually, e.g. summarizer('...', min_length=10)"
            )

        if input_length < max_length:
            logger.warning(
                f"Your max_length is set to {max_length}, but you input_length is only {input_length}. You might "
                "consider decreasing max_length manually, e.g. summarizer('...', max_length=50)"
            )


@add_end_docstrings(PIPELINE_INIT_ARGS)
class TranslationPipeline(Text2TextGenerationPipeline):
    """
    Translates from one language to another.

    This translation pipeline can currently be loaded from :func:`~transformers.pipeline` using the following task
    identifier: :obj:`"translation_xx_to_yy"`.

    The models that this pipeline can use are models that have been fine-tuned on a translation task. See the
    up-to-date list of available models on `huggingface.co/models
    <https://huggingface.co/models?filter=translation>`__.

    Usage::
        en_fr_translator = pipeline("translation_en_to_fr")
        en_fr_translator("How old are you?")
    """

    # Used in the return key of the pipeline.
    return_name = "translation"

    def check_inputs(self, input_length: int, min_length: int, max_length: int):
        if input_length > 0.9 * max_length:
            logger.warning(
                f"Your input_length: {input_length} is bigger than 0.9 * max_length: {max_length}. You might consider "
                "increasing your max_length manually, e.g. translator('...', max_length=400)"
            )
        return True

    def preprocess(self, *args, truncation=TruncationStrategy.DO_NOT_TRUNCATE, src_lang=None, tgt_lang=None):
-----
        conversational_pipeline([conversation_1, conversation_2])

        conversation_1.add_user_input("Is it an action movie?")
        conversation_2.add_user_input("What is the genre of this book?")

        conversational_pipeline([conversation_1, conversation_2])
    """

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        if self.tokenizer.pad_token_id is None:
            self.tokenizer.pad_token = self.tokenizer.eos_token

    def _sanitize_parameters(
        self, min_length_for_response=None, minimum_tokens=None, clean_up_tokenization_spaces=None, **generate_kwargs
    ):
        preprocess_params = {}
        forward_params = {}
        postprocess_params = {}

        if min_length_for_response is not None:
            preprocess_params["min_length_for_response"] = min_length_for_response
        if minimum_tokens is not None:
            forward_params["minimum_tokens"] = minimum_tokens

        if "max_length" in generate_kwargs:
            forward_params["max_length"] = generate_kwargs["max_length"]
            # self.max_length = generate_kwargs.get("max_length", self.model.config.max_length)
        if clean_up_tokenization_spaces is not None:
            postprocess_params["clean_up_tokenization_spaces"] = clean_up_tokenization_spaces

        if generate_kwargs:
            forward_params.update(generate_kwargs)
        return preprocess_params, forward_params, postprocess_params

    def __call__(self, conversations: Union[Conversation, List[Conversation]], num_workers=0, **kwargs):
        r"""
        Generate responses for the conversation(s) given as inputs.

        Args:
            conversations (a :class:`~transformers.Conversation` or a list of :class:`~transformers.Conversation`):
                Conversations to generate responses for.
            clean_up_tokenization_spaces (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to clean up the potential extra spaces in the text output.
            generate_kwargs:
                Additional keyword arguments to pass along to the generate method of the model (see the generate method
                corresponding to your framework `here <./model.html#generative-models>`__).

        Returns:
            :class:`~transformers.Conversation` or a list of :class:`~transformers.Conversation`: Conversation(s) with
            updated generated responses for those containing a new user input.
        """
        # XXX: num_workers==0 is required to be backward compatible
        # Otherwise the threads will require a Conversation copy.
        # This will definitely hinder performance on GPU, but has to be opted
        # in because of this BC change.
        outputs = super().__call__(conversations, num_workers=num_workers, **kwargs)
        if isinstance(outputs, list) and len(outputs) == 1:
            return outputs[0]
        return outputs

    def preprocess(self, conversation: Conversation) -> Dict[str, Any]:
        if not isinstance(conversation, Conversation):
            raise ValueError("ConversationalPipeline, expects Conversation as inputs")
        if conversation.new_user_input is None:
            raise ValueError(
                f"Conversation with UUID {type(conversation.uuid)} does not contain new user input to process. "
                "Add user inputs with the conversation's `add_user_input` method"
            )
        if hasattr(self.tokenizer, "_build_conversation_input_ids"):
            input_ids = self.tokenizer._build_conversation_input_ids(conversation)
        else:
            # If the tokenizer cannot handle conversations, we default to only the old version
            input_ids = self._legacy_parse_and_tokenize(conversation)

        if self.framework == "pt":
            input_ids = torch.LongTensor([input_ids])
        elif self.framework == "tf":
            input_ids = tf.constant([input_ids])
        return {"input_ids": input_ids, "conversation": conversation}

    def _forward(self, model_inputs, minimum_tokens=10, **generate_kwargs):
        max_length = generate_kwargs.get("max_length", self.model.config.max_length)

        n = model_inputs["input_ids"].shape[1]
        if max_length - minimum_tokens < n:
            logger.warning(f"Conversation input is to long ({n}), trimming it to ({max_length} - {minimum_tokens})")
            trim = max_length - minimum_tokens
            model_inputs["input_ids"] = model_inputs["input_ids"][:, -trim:]
            if "attention_mask" in model_inputs:
                model_inputs["attention_mask"] = model_inputs["attention_mask"][:, -trim:]
        conversation = model_inputs.pop("conversation")
        model_inputs["max_length"] = max_length
        output_ids = self.model.generate(**model_inputs, **generate_kwargs)
        if self.model.config.is_encoder_decoder:
            start_position = 1
        else:
            start_position = n
        return {"output_ids": output_ids[0, start_position:], "conversation": conversation}

    def postprocess(self, model_outputs, clean_up_tokenization_spaces=True):
        output_ids = model_outputs["output_ids"]
        answer = self.tokenizer.decode(
            output_ids,
            skip_special_tokens=True,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
        )
        conversation = model_outputs["conversation"]
        conversation.mark_processed()
        conversation.append_response(answer)
        return conversation

    def _legacy_parse_and_tokenize(self, conversation: Conversation) -> Dict:
        eos_token_id = self.tokenizer.eos_token_id
        input_ids = []
        for is_user, text in conversation.iter_texts():
            if eos_token_id is not None:
                input_ids.extend(self.tokenizer.encode(text, add_special_tokens=False) + [eos_token_id])
            else:
                input_ids.extend(self.tokenizer.encode(text, add_special_tokens=False))

        if len(input_ids) > self.tokenizer.model_max_length:
            input_ids = input_ids[-self.tokenizer.model_max_length :]
        return input_ids

~~~

#### 11. bash

~~~
{
 "command": "python -m pytest -q -rs tests/test_generation_utils.py tests/test_pipelines_text_generation.py 2>&1 | grep SKIP | head; cat tests/test_pipelines_text2text_generation.py | sed -n 15,120p; python -m pytest -q tests/test_generation_utils.py -k max_new 2>&1 | tail -5; find / -name \"*bart-tiny*\" -not -path \"/proc/*\" 2>/dev/null | head; grep -n \"prefix\" tests/test_pipelines*.py | head",
 "timeout_s": 300
}
~~~

#### 12. bash

~~~
{
 "command": "grep -n \"RUN_PIPELINE\\|def is_pipeline_test\" -A12 src/transformers/testing_utils.py | head -60; sed -n 30,200p tests/test_pipelines_conversational.py; RUN_PIPELINE_TESTS=yes python -m pytest -q tests/test_pipelines_text_generation.py tests/test_pipelines_text2text_generation.py tests/test_pipelines_conversational.py tests/test_pipelines_summarization.py tests/test_pipelines_translation.py 2>&1 | tail -30",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 18.1s
SKIPPED [1] tests/test_generation_utils.py:1353: test is slow
SKIPPED [31] tests/test_pipelines_common.py:107: test is pipeline test
SKIPPED [1] tests/test_pipelines_text_generation.py:28: test is pipeline test
SKIPPED [1] tests/test_pipelines_text_generation.py:59: test is pipeline test
import unittest

from transformers import (
    MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
    TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
    Text2TextGenerationPipeline,
    pipeline,
)
from transformers.testing_utils import is_pipeline_test, require_tf, require_torch

from .test_pipelines_common import ANY, PipelineTestCaseMeta


@is_pipeline_test
class Text2TextGenerationPipelineTests(unittest.TestCase, metaclass=PipelineTestCaseMeta):
    model_mapping = MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
    tf_model_mapping = TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING

    def run_pipeline_test(self, model, tokenizer, feature_extractor):
        generator = Text2TextGenerationPipeline(model=model, tokenizer=tokenizer)

        outputs = generator("Something there")
        self.assertEqual(outputs, [{"generated_text": ANY(str)}])
        # These are encoder decoder, they don't just append to incoming string
        self.assertFalse(outputs[0]["generated_text"].startswith("Something there"))

        with self.assertRaises(ValueError):
            generator(4)

    @require_torch
    def test_small_model_pt(self):
        generator = pipeline("text2text-generation", model="patrickvonplaten/t5-tiny-random", framework="pt")
        # do_sample=False necessary for reproducibility
        outputs = generator("Something there", do_sample=False)
        self.assertEqual(outputs, [{"generated_text": ""}])

    @require_tf
    def test_small_model_tf(self):
        generator = pipeline("text2text-generation", model="patrickvonplaten/t5-tiny-random", framework="tf")
        # do_sample=False necessary for reproducibility
        outputs = generator("Something there", do_sample=False)
        self.assertEqual(outputs, [{"generated_text": ""}])
.                                                                        [100%]
1 passed, 8 deselected in 0.78s
/testbed/sshleifer/bart-tiny-random
tests/test_pipelines_common.py:138:        for prefix, key in [("pt", "model_mapping"), ("tf", "tf_model_mapping")]:
tests/test_pipelines_common.py:162:                            test_name = f"test_{prefix}_{configuration.__name__}_{model_architecture.__name__}_{tokenizer_name}_{feature_extractor_name}"
tests/test_pipelines_token_classification.py:342:    def test_aggregation_strategy_no_b_i_prefix(self):

~~~

**Result 12**

~~~
exit code 0, 17.8s
102:_run_pipeline_tests = parse_flag_from_env("RUN_PIPELINE_TESTS", default=False)
103-_run_git_lfs_tests = parse_flag_from_env("RUN_GIT_LFS_TESTS", default=False)
104-_tf_gpu_memory_limit = parse_int_from_env("TF_GPU_MEMORY_LIMIT", default=None)
105-
106-
107-def is_pt_tf_cross_test(test_case):
108-    """
109-    Decorator marking a test as a test that control interactions between PyTorch and TensorFlow.
110-
111-    PT+TF tests are skipped by default and we can run only them by setting RUN_PT_TF_CROSS_TESTS environment variable
112-    to a truthy value and selecting the is_pt_tf_cross_test pytest mark.
113-
114-    """
--
145:def is_pipeline_test(test_case):
146-    """
147-    Decorator marking a test as a pipeline test.
148-
149:    Pipeline tests are skipped by default and we can run only them by setting RUN_PIPELINE_TESTS environment variable
150-    to a truthy value and selecting the is_pipeline_test pytest mark.
151-
152-    """
153-    if not _run_pipeline_tests:
154-        return unittest.skip("test is pipeline test")(test_case)
155-    else:
156-        try:
157-            import pytest  # We don't need a hard dependency on pytest in the main library
158-        except ImportError:
159-            return test_case
160-        else:
161-            return pytest.mark.is_pipeline_test()(test_case)
    pipeline,
)
from transformers.testing_utils import is_pipeline_test, require_tf, require_torch, slow, torch_device

from .test_pipelines_common import ANY, PipelineTestCaseMeta


DEFAULT_DEVICE_NUM = -1 if torch_device == "cpu" else 0


@is_pipeline_test
class ConversationalPipelineTests(unittest.TestCase, metaclass=PipelineTestCaseMeta):
    model_mapping = dict(
        list(MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING.items())
        if MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
        else [] + list(MODEL_FOR_CAUSAL_LM_MAPPING.items())
        if MODEL_FOR_CAUSAL_LM_MAPPING
        else []
    )
    tf_model_mapping = dict(
        list(TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING.items())
        if TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
        else [] + list(TF_MODEL_FOR_CAUSAL_LM_MAPPING.items())
        if TF_MODEL_FOR_CAUSAL_LM_MAPPING
        else []
    )

    def run_pipeline_test(self, model, tokenizer, feature_extractor):
        conversation_agent = ConversationalPipeline(model=model, tokenizer=tokenizer)
        # Simple
        outputs = conversation_agent(Conversation("Hi there!"))
        self.assertEqual(outputs, Conversation(past_user_inputs=["Hi there!"], generated_responses=[ANY(str)]))

        # Single list
        outputs = conversation_agent([Conversation("Hi there!")])
        self.assertEqual(outputs, Conversation(past_user_inputs=["Hi there!"], generated_responses=[ANY(str)]))

        # Batch
        conversation_1 = Conversation("Going to the movies tonight - any suggestions?")
        conversation_2 = Conversation("What's the last book you have read?")
        self.assertEqual(len(conversation_1.past_user_inputs), 0)
        self.assertEqual(len(conversation_2.past_user_inputs), 0)

        outputs = conversation_agent([conversation_1, conversation_2])
        self.assertEqual(outputs, [conversation_1, conversation_2])
        self.assertEqual(
            outputs,
            [
                Conversation(
                    past_user_inputs=["Going to the movies tonight - any suggestions?"],
                    generated_responses=[ANY(str)],
                ),
                Conversation(past_user_inputs=["What's the last book you have read?"], generated_responses=[ANY(str)]),
            ],
        )

        # One conversation with history
        conversation_2.add_user_input("Why do you recommend it?")
        outputs = conversation_agent(conversation_2)
        self.assertEqual(outputs, conversation_2)
        self.assertEqual(
            outputs,
            Conversation(
                past_user_inputs=["What's the last book you have read?", "Why do you recommend it?"],
                generated_responses=[ANY(str), ANY(str)],
            ),
        )
        with self.assertRaises(ValueError):
            conversation_agent("Hi there!")
        with self.assertRaises(ValueError):
            conversation_agent(Conversation())
        # Conversation have been consumed and are not valid anymore
        # Inactive conversations passed to the pipeline raise a ValueError
        with self.assertRaises(ValueError):
            conversation_agent(conversation_2)

    @require_torch
    @slow
    def test_integration_torch_conversation(self):
        # When
        conversation_agent = pipeline(task="conversational", device=DEFAULT_DEVICE_NUM)
        conversation_1 = Conversation("Going to the movies tonight - any suggestions?")
        conversation_2 = Conversation("What's the last book you have read?")
        # Then
        self.assertEqual(len(conversation_1.past_user_inputs), 0)
        self.assertEqual(len(conversation_2.past_user_inputs), 0)
        # When
        result = conversation_agent([conversation_1, conversation_2], do_sample=False, max_length=1000)
        # Then
        self.assertEqual(result, [conversation_1, conversation_2])
        self.assertEqual(len(result[0].past_user_inputs), 1)
        self.assertEqual(len(result[1].past_user_inputs), 1)
        self.assertEqual(len(result[0].generated_responses), 1)
        self.assertEqual(len(result[1].generated_responses), 1)
        self.assertEqual(result[0].past_user_inputs[0], "Going to the movies tonight - any suggestions?")
        self.assertEqual(result[0].generated_responses[0], "The Big Lebowski")
        self.assertEqual(result[1].past_user_inputs[0], "What's the last book you have read?")
        self.assertEqual(result[1].generated_responses[0], "The Last Question")
        # When
        conversation_2.add_user_input("Why do you recommend it?")
        result = conversation_agent(conversation_2, do_sample=False, max_length=1000)
        # Then
        self.assertE
...[67086 characters omitted]...
ature contradicts the classical mr which saturates at sufficiently large magnetic field @xmath187 . note that here we only present the calculated @xmath157 for magnetic field @xmath2 larger than @xmath188 t , for which a sufficient energy gap @xmath135 is assumed to open that with further increase of the magnetic field the states in the `` + ' ' -branch levels no longer shrink into the zero level and thus it should be excluded from the conduction band . this is of course not true for very weak magnetic field . when @xmath189 the energy gap @xmath190 , the situation becomes similar to the case of @xmath131 : the whole upper half of the zero - level states are available to electron occupation and we should have a flat resistivity @xmath157 when changing magnetic field . with increasing @xmath2 the portion of the zero - level states available to conduction electrons decreases until the magnetic field reaches @xmath191 . as a result the resistivity @xmath157 should exhibit a crossover from a flat changing at small @xmath2 to positively linear increasing at @xmath192 . this is just the behavior observed in the ti bi@xmath0se@xmath1.@xcite    note that in the case of @xmath170 , the broadened landau - level widths are always larger than the neighboring level interval : @xmath193 , which requires @xmath194 ^ 2 $ ] , even for the lowest landau level @xmath195 , i.e. the whole landau - level spectrum is smeared . with increasing the zero - field mobility the magnitude of resistivity @xmath157 decreases , and when the broadened landau - level width becomes smaller than the neighboring level interval , @xmath196 , a weak sdh oscillation begin to occur around the linearly - dependent average value of @xmath157 at higher portion of the magnetic field range , as seen in fig.[rhob](c ) , ( d ) and ( e ) for @xmath197 and @xmath198 . on the other hand , in the case of large mobility , e.g. @xmath199 , where the broadened landau - level widths @xmath200 are much smaller than the neighboring level interval even for level index @xmath120 as large as @xmath201 , the magnetoresistivity shows pronounced sdh oscillation and the linear - dependent behavior disappears , before the appearance of quantum hall effect,@xcite as shown in fig.[rhob](f ) . abrikosov s model for the lmr requires the applied magnetic field large enough to reach the quantum limit at which all the carriers are within the lowest landau level,@xcite while it is obvious that more than one landau levels are occupied in the experimental samples in the field range in which the linear and non - saturating magnetoresistivity was observed.@xcite for the given electron surface density @xmath202 , the number of occupied landau levels , or the filling factor @xmath172 , at different magnetic fields is shown in fig.[rhob](f ) , as well as in the fig.[rhob](d ) and ( e ) , where the integer - number positions of @xmath203 , i.e. filling up to entire @xmath182 landau levels , coincide with the minima of the density - of - states or the dips of sdh oscillation . this is in contrast with @xmath131 case , where the integer number of @xmath203 , which implies a filling up to the center position of the @xmath182th landau levels , locates at a peak of sdh oscillation , as shown in fig.[diffg]b . the observed sdh oscillations in the bi@xmath0se@xmath1 nanoribbon exhibiting nonsaturating surface lmr in the experiment@xcite favor the former case : a finite positive effective @xmath133 .     is plotted as a function of the surface electron density @xmath33 at magnetic field @xmath204 : ( a ) at different values of zero - field mobility @xmath5 , and ( b ) at different values of zero - field conductivity @xmath205.,scaledwidth=40.0% ]     at various lattice temperatures . here the zero - magnetic - field mobility at zero temperature is @xmath206.,scaledwidth=35.0% ]    next , we examine the density - dependence of the linear magnetoresistivity . to compare with abrikosov s quantum magnetoresistance which suggests a @xmath207 behavior,@xcite we show the calculated @xmath208 for above lmr versus the carrier sheet density @xmath33 in fig.[rhon ] at fixed magnetic field @xmath209 t . the mobility is taken respectively to be @xmath210 and @xmath211m@xmath212/vs to make the resistivity in the lmr regime . a clearly linear dependence of @xmath213 on the surface density @xmath33 is seen in all cases , indicating that this non - saturating linear resistivity is almost inversely proportional to the carrier density . in the figure we also show @xmath208 versus @xmath33 under the condition of different given conductivity @xmath214 and @xmath215 . in this case the half - width @xmath216 is independent of surface density . the linear dependence still holds , indicating that this linear behavior is not sensitive to the modest @xmath33-dependence of landau level broadening @xmath216 as long as the system is in the overlapped landau level regime . from the above discussion , it is obvious that lmr shows up in the system having overlapped landau levels and the separation of landau levels makes the mr departure from the linear increase . at high temperature , the thermal energy would smear the level separation and phonon scatterings further broaden landau levels . hence , it is believed that this lmr will be robust against raising temperature . this is indeed the case as seen in fig.[rhot ] , where we plot the calculated magnetoresistivity @xmath157 for the above system with zero - temperature linear mobility @xmath217m@xmath212/vs versus the magnetic field at different lattice temperatures . we can see that raising temperature to room temperature has little effect on the linearity of mr . due to the decreased mobility at higher temperature from phonon scattering , the weak sdh oscillation on the linear background tends to vanish . these features are in good agreement with the experimental report.@xcite in summary , we have studied the two - dimensional magnetotransport in the flat surface of a three - dimensional ti , which arises from the surface states with a wavevector - linear energy dispersion and a finite , positive zeeman splitting within the bulk energy gap . when the level broadening is comparable to or larger than the landau - level separation and the conduction electrons spread over many landau levels , a positive , dominantly linear and non - saturating magnetoresistance appears within a quite wide range of magnetic field and persists up to room temperature . this remarkable lmr provides a possible mechanism for the recently observed linear magnetoresistance in topological insulator bi@xmath0se@xmath1 nanoribbons.@xcite    in contrast to quantum hall effect which appears in the case of well formed landau levels and to abrikosov s quantum magnetotransport,@xcite which is limited to the extreme quantum limit that all electrons coalesce into the lowest landau level , the discussed lmr is a phenomena of pure classical two - dimensional magnetotransport in a system having linear - energy - dispersion , appearing in the regime of overlapped landau levels , irrespective of its showing up in relatively high magnetic field range . furthermore , the present scheme deals with spatially uniform case without invoking the mobility fluctuation in a strongly inhomogeneous system , which is required in the classical parish and littlewood model to produce a lmr.@xcite    the appearance of this significant positive - increasing linear magnetoresistance depends on the existence of a positive and sizable effective g - factor . if the zeeman energy splitting is quite small the resistivity @xmath157 would exhibit little change with changing magnetic field . in the case of a negative and sizable effective g - factor the magnetoresistivity would decrease linearly with increasing magnetic field . therefore , the behavior of the longitudinal resistivity versus magnetic field may provide a useful way for judging the direction and the size of the effective zeeman energy splitting in ti surface states . this work was supported by the national science foundation of china ( grant no . 11104002 ) , the national basic research program of china ( grant no . 2012cb927403 ) and by the program for science&technology innovation talents in universities of henan province ( grant no . 2012hastit029 ) ."""

tests/test_pipelines_text_generation.py::TextGenerationPipelineTests::test_pt_CTRLConfig_CTRLLMHeadModel_CTRLTokenizer_nofeature_extractor
  /testbed/src/transformers/models/ctrl/modeling_ctrl.py:45: UserWarning: __floordiv__ is deprecated, and its behavior will change in a future version of pytorch. It currently rounds toward 0 (like the 'trunc' function NOT 'floor'). This results in incorrect rounding for negative values. To keep the current behavior, use torch.div(a, b, rounding_mode='trunc'), or for actual floor division, use torch.div(a, b, rounding_mode='floor').
    angle_rates = 1 / torch.pow(10000, (2 * (i // 2)) / d_model_size)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_pipelines_text_generation.py::TextGenerationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_text2text_generation.py::Text2TextGenerationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_conversational.py::ConversationalPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_summarization.py::SummarizationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_translation.py::TranslationPipelineTests::test_en_to_de_pt
FAILED tests/test_pipelines_translation.py::TranslationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_translation.py::TranslationNewFormatPipelineTests::test_translation_default_language_selection
FAILED tests/test_pipelines_translation.py::TranslationNewFormatPipelineTests::test_translation_on_odd_language
8 failed, 1 passed, 103 skipped, 3 warnings in 9.84s

~~~

**Solver note**

~~~
The 8 pipeline failures predate my changes and likely need the hub, so I'll compare after the fix. Next I'm writing offline tests with bart-tiny-random covering prompt length, decoding modes, forced EOS, pipeline defaults, and unchanged behaviour.


~~~

#### 13. edit

~~~
{
 "path": "tests/test_generation_utils.py",
 "old": "        # max_new_tokens and max_length serve the same purpose and should not be used together.\n        with self.assertWarns(UserWarning):\n            outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=10, max_length=20)\n",
 "new": "        # max_new_tokens and max_length serve the same purpose and should not be used together.\n        with self.assertWarns(UserWarning):\n            outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=10, max_length=20)\n\n    def test_max_new_tokens_encoder_decoder_long_input(self):\n        bart_model = BartForConditionalGeneration.from_pretrained(\"sshleifer/bart-tiny-random\").to(torch_device)\n        bart_model.config.eos_token_id = None\n        bart_model.config.forced_eos_token_id = None\n        bart_model.config.max_length = 20\n        input_ids = torch.full((1, 29), 5, dtype=torch.long, device=torch_device)\n\n        # 1 BOS + 25 new tokens\n        outputs = bart_model.generate(input_ids, max_new_tokens=25)\n        self.assertEqual(list(outputs.shape), [1, 26])\n\n        # 29 + 3 new tokens\n        outputs = bart_model.generate(decoder_input_ids=input_ids, max_new_tokens=3)\n        self.assertEqual(list(outputs.shape), [1, 32])\n\n    def _get_tiny_gpt2(self, **kwargs):\n        config = GPT2Config(\n            vocab_size=50, n_positions=128, n_embd=16, n_layer=1, n_head=2, bos_token_id=0, eos_token_id=None, **kwargs\n        )\n        return GPT2LMHeadModel(config).to(torch_device).eval()\n\n    def test_max_new_tokens_decoder_only(self):\n        model = self._get_tiny_gpt2(pad_token_id=1)\n        self.assertEqual(model.config.max_length, 20)\n\n        generation_modes = {\n            \"greedy\": {},\n            \"sample\": {\"do_sample\": True},\n            \"beam\": {\"num_beams\": 2},\n            \"beam_sample\": {\"num_beams\": 2, \"do_sample\": True},\n            \"group_beam\": {\"num_beams\": 2, \"num_beam_groups\": 2, \"diversity_penalty\": 1.0},\n        }\n        # shorter than, equal to and longer than `config.max_length`\n        for input_length in [9, 20, 29]:\n            input_ids = torch.full((1, input_length), 5, dtype=torch.long, device=torch_device)\n            for mode, kwargs in generation_modes.items():\n                with self.subTest(mode=mode, input_length=input_length):\n                    outputs = model.generate(input_ids, max_new_tokens=15, **kwargs)\n                    self.assertEqual(list(outputs.shape), [1, input_length + 15])\n\n        # no prompt: 1 BOS + 25 new tokens\n        self.assertEqual(list(model.generate(max_new_tokens=25).shape), [1, 26])\n\n    def test_max_new_tokens_forced_eos(self):\n        model = self._get_tiny_gpt2(pad_token_id=1)\n        input_ids = torch.full((1, 9), 5, dtype=torch.long, device=torch_device)\n        for max_new_tokens in [3, 20]:\n            outputs = model.generate(input_ids, max_new_tokens=max_new_tokens, forced_eos_token_id=7)\n            self.assertEqual(list(outputs.shape), [1, 9 + max_new_tokens])\n            self.assertEqual(outputs[0, -1].item(), 7)\n\n    def test_max_new_tokens_and_max_length_defaults(self):\n        model = self._get_tiny_gpt2(pad_token_id=1)\n        input_ids = torch.full((1, 9), 5, dtype=torch.long, device=torch_device)\n\n        # `config.max_length` is only the default\n        self.assertEqual(list(model.generate(input_ids).shape), [1, 20])\n        self.assertEqual(list(model.generate(input_ids, max_length=12).shape), [1, 12])\n\n        # both are set: warn and respect both limits\n        for max_length, max_new_tokens, expected in [(12, 10, 12), (30, 5, 14)]:\n            with self.assertWarns(UserWarning):\n                outputs = model.generate(input_ids, max_length=max_length, max_new_tokens=max_new_tokens)\n            self.assertEqual(list(outputs.shape), [1, expected])\n\n    def test_input_length_warning(self):\n        model = self._get_tiny_gpt2(pad_token_id=1)\n        input_ids = torch.full((1, 29), 5, dtype=torch.long, device=torch_device)\n        logger = logging.get_logger(\"transformers.generation_utils\")\n\n        # the prompt is already longer than `max_length`\n        with CaptureLogger(logger) as cl:\n            model.generate(input_ids, max_length=25)\n        self.assertIn(\"Input length of input_ids is 29, but ``max_length`` is set to 25. \", cl.out)\n        self.assertIn(\"max_new_tokens\", cl.out)\n\n        # there is always space for `max_new_tokens`\n        with CaptureLogger(logger) as cl:\n            model.generate(input_ids, max_new_tokens=5)\n        self.assertNotIn(\"Input length\", cl.out)\n"
}
~~~

#### 14. edit

~~~
{
 "path": "tests/test_generation_utils.py",
 "old": "from transformers.testing_utils import require_torch, slow, torch_device\n",
 "new": "from transformers.testing_utils import CaptureLogger, require_torch, slow, torch_device\nfrom transformers.utils import logging\n"
}
~~~

**Result 13**

~~~
Edited tests/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
Edited tests/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "tests/test_generation_utils.py",
 "old": "    from transformers import BartForConditionalGeneration, BartTokenizer, top_k_top_p_filtering\n",
 "new": "    from transformers import (\n        BartForConditionalGeneration,\n        BartTokenizer,\n        GPT2Config,\n        GPT2LMHeadModel,\n        top_k_top_p_filtering,\n    )\n"
}
~~~

**Result 15**

~~~
Edited tests/test_generation_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "tests/test_pipelines_text_generation.py",
 "old": "    def run_pipeline_test(self, model, tokenizer, feature_extractor):",
 "new": "    @require_torch\n    def test_max_new_tokens_with_prefix_pt(self):\n        from transformers import BartTokenizer, GPT2Config, GPT2LMHeadModel\n\n        tokenizer = BartTokenizer.from_pretrained(\"sshleifer/bart-tiny-random\")\n        config = GPT2Config(\n            vocab_size=len(tokenizer),\n            n_positions=128,\n            n_embd=16,\n            n_layer=1,\n            n_head=2,\n            bos_token_id=0,\n            eos_token_id=None,\n            pad_token_id=1,\n            prefix=\"This is a prefix\",\n        )\n        model = GPT2LMHeadModel(config).eval()\n        prefix_length = len(tokenizer(\"This is a prefix\", add_special_tokens=False).input_ids)\n        input_length = len(tokenizer(\"This is a prefix\" + \" This is a test\", add_special_tokens=False).input_ids)\n\n        def generated_length(text_generator, **kwargs):\n            with patch.object(model, \"generate\", wraps=model.generate) as generate:\n                outputs = []\n                generate.side_effect = lambda *args, **kw: outputs.append(GPT2LMHeadModel.generate(model, *args, **kw))\n                generate.side_effect = None\n                text_generator(\" This is a test\", **kwargs)\n                return GPT2LMHeadModel.generate(model, **generate.call_args[1]).shape[-1]\n\n        text_generator = TextGenerationPipeline(model=model, tokenizer=tokenizer)\n        self.assertEqual(generated_length(text_generator), config.max_length + prefix_length)\n        self.assertEqual(generated_length(text_generator, max_new_tokens=40), input_length + 40)\n        self.assertEqual(generated_length(text_generator, prefix=\"\", max_new_tokens=40), input_length - prefix_length + 40)\n\n        text_generator = TextGenerationPipeline(model=model, tokenizer=tokenizer, max_new_tokens=40)\n        self.assertEqual(generated_length(text_generator), input_length + 40)\n\n    def run_pipeline_test(self, model, tokenizer, feature_extractor):"
}
~~~

#### 17. edit

~~~
{
 "path": "tests/test_pipelines_text_generation.py",
 "old": "import unittest\n\nfrom",
 "new": "import unittest\nfrom unittest.mock import patch\n\nfrom"
}
~~~

**Result 16**

~~~
Edited tests/test_pipelines_text_generation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
Edited tests/test_pipelines_text_generation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "tests/test_pipelines_text2text_generation.py",
 "old": "    @require_torch\n    def test_small_model_pt(self):",
 "new": "    @require_torch\n    def test_max_new_tokens_pt(self):\n        from transformers import (\n            BartForConditionalGeneration,\n            BartTokenizer,\n            SummarizationPipeline,\n            TranslationPipeline,\n        )\n\n        tokenizer = BartTokenizer.from_pretrained(\"sshleifer/bart-tiny-random\")\n        model = BartForConditionalGeneration.from_pretrained(\"sshleifer/bart-tiny-random\").eval()\n        model.config.eos_token_id = None\n        model.config.forced_eos_token_id = None\n        model.config.max_length = 20\n\n        for pipeline_class in [Text2TextGenerationPipeline, SummarizationPipeline, TranslationPipeline]:\n            with self.subTest(pipeline_class=pipeline_class.__name__):\n                generator = pipeline_class(model=model, tokenizer=tokenizer)\n                model_inputs = generator.preprocess(\"Something there\")\n                self.assertEqual(generator._forward(model_inputs)[\"output_ids\"].shape[-1], 20)\n                self.assertEqual(generator._forward(model_inputs, max_length=10)[\"output_ids\"].shape[-1], 10)\n                # 1 BOS + 40 new tokens\n                self.assertEqual(generator._forward(model_inputs, max_new_tokens=40)[\"output_ids\"].shape[-1], 41)\n\n    @require_torch\n    def test_small_model_pt(self):"
}
~~~

**Result 18**

~~~
Edited tests/test_pipelines_text2text_generation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
sed -n 14,34p tests/test_pipelines_conversational.py; grep -n "    @require_torch" tests/test_pipelines_conversational.py; grep -n "class CaptureLogger" -A40 src/transformers/testing_utils.py | head -50; sed -n 660,1100p src/transformers/pipelines/base.py | grep -n "_forward_params\|_sanitize" ; sed -n 55,62p src/transformers/pipelines/text2text_generation.py
~~~

**Result 19**

~~~
exit code 0, 0.5s

import unittest

from transformers import (
    MODEL_FOR_CAUSAL_LM_MAPPING,
    MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
    TF_MODEL_FOR_CAUSAL_LM_MAPPING,
    TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
    AutoModelForCausalLM,
    AutoModelForSeq2SeqLM,
    AutoTokenizer,
    BlenderbotSmallForConditionalGeneration,
    BlenderbotSmallTokenizer,
    Conversation,
    ConversationalPipeline,
    TFAutoModelForCausalLM,
    pipeline,
)
from transformers.testing_utils import is_pipeline_test, require_tf, require_torch, slow, torch_device

from .test_pipelines_common import ANY, PipelineTestCaseMeta
106:    @require_torch
138:    @require_torch
164:    @require_torch
182:    @require_torch
199:    @require_torch
269:    @require_torch
307:    @require_torch
354:    @require_torch
730:class CaptureLogger:
731-    """
732-    Context manager to capture `logging` streams
733-
734-    Args:
735-
736-    - logger: 'logging` logger object
737-
738-    Results:
739-        The captured output is available via `self.out`
740-
741-    Example::
742-
743-        >>> from transformers import logging
744-        >>> from transformers.testing_utils import CaptureLogger
745-
746-        >>> msg = "Testing 1, 2, 3"
747-        >>> logging.set_verbosity_info()
748-        >>> logger = logging.get_logger("transformers.models.bart.tokenization_bart")
749-        >>> with CaptureLogger(logger) as cl:
750-        ...     logger.info(msg)
751-        >>> assert cl.out, msg+"\n"
752-    """
753-
754-    def __init__(self, logger):
755-        self.logger = logger
756-        self.io = StringIO()
757-        self.sh = logging.StreamHandler(self.io)
758-        self.out = ""
759-
760-    def __enter__(self):
761-        self.logger.addHandler(self.sh)
762-        return self
763-
764-    def __exit__(self, *exc):
765-        self.logger.removeHandler(self.sh)
766-        self.out = self.io.getvalue()
767-
768-    def __repr__(self):
769-        return f"captured: {self.out}\n"
770-
45:        self._preprocess_params, self._forward_params, self._postprocess_params = self._sanitize_parameters(**kwargs)
162:    def _sanitize_parameters(self, **pipeline_parameters):
164:        _sanitize_parameters will be called with any excessive named arguments from either `__init__` or `__call__`
172:        raise NotImplementedError("_sanitize_parameters not implemented")
231:        preprocess_params, forward_params, postprocess_params = self._sanitize_parameters(**kwargs)
235:        forward_params = {**self._forward_params, **forward_params}
        self,
        return_tensors=None,
        return_text=None,
        return_type=None,
        clean_up_tokenization_spaces=None,
        truncation=None,
        **generate_kwargs
    ):

~~~

**Assistant**

~~~
The pipeline helper I wrote is messier than it needs to be. I'll simplify it, add the conversational case, and run the tests against the unfixed code.
~~~

#### 20. edit

~~~
{
 "path": "tests/test_pipelines_text_generation.py",
 "old": "            with patch.object(model, \"generate\", wraps=model.generate) as generate:\n                outputs = []\n                generate.side_effect = lambda *args, **kw: outputs.append(GPT2LMHeadModel.generate(model, *args, **kw))\n                generate.side_effect = None\n                text_generator(\" This is a test\", **kwargs)\n                return GPT2LMHeadModel.generate(model, **generate.call_args[1]).shape[-1]",
 "new": "            with patch.object(text_generator, \"postprocess\", side_effect=lambda outputs, **_: outputs):\n                outputs = text_generator(\" This is a test\", **kwargs)\n            return len(outputs[\"generated_sequence\"][0])"
}
~~~

**Result 20**

~~~
Edited tests/test_pipelines_text_generation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "tests/test_pipelines_conversational.py",
 "old": "    @require_torch\n    @slow\n    def test_integration_torch_conversation(self):",
 "new": "    @require_torch\n    def test_max_new_tokens_pt(self):\n        import torch\n\n        from transformers import BartForConditionalGeneration, BartTokenizer\n\n        tokenizer = BartTokenizer.from_pretrained(\"sshleifer/bart-tiny-random\")\n        model = BartForConditionalGeneration.from_pretrained(\"sshleifer/bart-tiny-random\").eval()\n        model.config.eos_token_id = None\n        model.config.forced_eos_token_id = None\n        model.config.max_length = 20\n        conversation_agent = ConversationalPipeline(model=model, tokenizer=tokenizer)\n\n        # The output excludes the BOS\n        for kwargs, expected in [({}, 19), ({\"max_length\": 30}, 29), ({\"max_new_tokens\": 40}, 40)]:\n            with self.subTest(kwargs=kwargs):\n                model_inputs = {\"input_ids\": torch.full((1, 15), 5), \"conversation\": Conversation(\"Hi there!\")}\n                outputs = conversation_agent._forward(model_inputs, **kwargs)\n                self.assertEqual(outputs[\"output_ids\"].shape[-1], expected)\n\n    @require_torch\n    @slow\n    def test_integration_torch_conversation(self):"
}
~~~

**Result 21**

~~~
Edited tests/test_pipelines_conversational.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "RUN_PIPELINE_TESTS=yes python -m pytest -q tests/test_generation_utils.py tests/test_pipelines_text_generation.py tests/test_pipelines_text2text_generation.py tests/test_pipelines_conversational.py -k \"max_new or input_length_warning\" 2>&1 | grep -E \"^E  |^FAILED|passed|failed\"",
 "timeout_s": 600
}
~~~

**Result 22**

~~~
exit code 0, 14.0s
E       AssertionError: 'Input length of input_ids is 29, but ``max_length`` is set to 25. ' not found in 'Input length of input_ids is 29, but ``max_length`` is set to 25.This can lead to unexpected behavior. You should consider increasing ``config.max_length`` or ``max_length``.\n'
E                   AssertionError: Lists differ: [1, 20] != [1, 24]
E
E                   First differing element 1:
E                   20
E                   24
E
E                   - [1, 20]
E                   ?      ^
E
E                   + [1, 24]
E                   ?      ^
E       AssertionError: Lists differ: [1, 20] != [1, 26]
E
E       First differing element 1:
E       20
E       26
E
E       - [1, 20]
E       ?      ^
E
E       + [1, 26]
E       ?      ^
E           AssertionError: 18 != 7
E       AssertionError: 24 != 48
E               AssertionError: 20 != 41
E       TypeError: generate() got multiple values for keyword argument 'max_length'
FAILED tests/test_generation_utils.py::GenerationIntegrationTests::test_input_length_warning
FAILED tests/test_generation_utils.py::GenerationIntegrationTests::test_max_new_tokens_decoder_only
FAILED tests/test_generation_utils.py::GenerationIntegrationTests::test_max_new_tokens_encoder_decoder_long_input
FAILED tests/test_generation_utils.py::GenerationIntegrationTests::test_max_new_tokens_forced_eos
FAILED tests/test_pipelines_text_generation.py::TextGenerationPipelineTests::test_max_new_tokens_with_prefix_pt
FAILED tests/test_pipelines_text2text_generation.py::Text2TextGenerationPipelineTests::test_max_new_tokens_pt
FAILED tests/test_pipelines_conversational.py::ConversationalPipelineTests::test_max_new_tokens_pt
7 failed, 2 passed, 80 deselected, 2 warnings in 5.76s

~~~

**Solver note**

~~~
The failing tests stem from output being capped at max_length 20, and a separate TypeError occurs when max_length is passed to the conversational pipeline. I'm making generate compute one effective max_length from the decoder prompt and use it throughout.


~~~

#### 23. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "        if max_length is None and max_new_tokens is None:\n            # Both are None, default\n            max_length = self.config.max_length\n        elif max_length is not None and max_new_tokens is not None:\n            # Both are set, this is odd, raise a warning\n            warnings.warn(\n                \"Both `max_length` and `max_new_tokens` have been set but they serve the same purpose.\", UserWarning\n            )\n\n        max_length = max_length if max_length is not None else self.config.max_length\n        num_beams",
 "new": "        if max_length is None and max_new_tokens is None:\n            # Both are None, default\n            max_length = self.config.max_length\n        elif max_length is not None and max_new_tokens is not None:\n            # Both are set, this is odd, raise a warning\n            warnings.warn(\n                \"Both `max_length` and `max_new_tokens` have been set but they serve the same purpose. \"\n                \"Generation will stop at whichever limit is reached first.\",\n                UserWarning,\n            )\n\n        num_beams"
}
~~~

**Result 23**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "        if input_ids.shape[-1] >= max_length:\n            input_ids_string = \"decoder_input_ids\" if self.config.is_encoder_decoder else \"input_ids\"\n            logger.warning(\n                f\"Input length of {input_ids_string} is {input_ids.shape[-1]}, but ``max_length`` is set to {max_length}.\"\n                \"This can lead to unexpected behavior. You should consider increasing ``config.max_length`` or ``max_length``.\"\n            )",
 "new": "        cur_len = input_ids.shape[-1]\n        if max_length is not None and cur_len >= max_length:\n            input_ids_string = \"decoder_input_ids\" if self.config.is_encoder_decoder else \"input_ids\"\n            logger.warning(\n                f\"Input length of {input_ids_string} is {cur_len}, but ``max_length`` is set to {max_length}. \"\n                \"This can lead to unexpected behavior, such as the generation stopping after a single token. You should \"\n                \"consider increasing ``config.max_length`` or ``max_length``, or using ``max_new_tokens`` instead.\"\n            )\n\n        # `max_new_tokens` is relative to the prompt, whose length is only known now. `config.max_length` is just a\n        # default and must not limit it.\n        if max_new_tokens is not None:\n            max_length_from_new_tokens = cur_len + max_new_tokens\n            max_length = (\n                max_length_from_new_tokens if max_length is None else min(max_length, max_length_from_new_tokens)\n            )"
}
~~~

**Result 24**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "        cur_len = input_ids.shape[-1]\n        stopping_criteria = self._get_stopping_criteria(\n            max_length=max_length, max_time=max_time, max_new_tokens=max_new_tokens, start_length=cur_len\n        )\n",
 "new": "        stopping_criteria = self._get_stopping_criteria(max_length=max_length, max_time=max_time)\n"
}
~~~

**Result 25**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "    def _get_stopping_criteria(\n        self, max_length: Optional[int], max_time: Optional[float], max_new_tokens: Optional[int], start_length: int\n    ) -> StoppingCriteriaList:",
 "new": "    def _get_stopping_criteria(self, max_length: Optional[int], max_time: Optional[float]) -> StoppingCriteriaList:"
}
~~~

**Result 26**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "            stopping_criteria.append(MaxTimeCriteria(max_time=max_time))\n        if max_new_tokens is not None:\n            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))\n",
 "new": "            stopping_criteria.append(MaxTimeCriteria(max_time=max_time))\n"
}
~~~

#### 28. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "    MaxNewTokensCriteria,\n",
 "new": ""
}
~~~

**Result 27**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

**Result 28**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/transformers/generation_utils.py",
 "old": "                The maximum length of the sequence to be generated.\n            max_new_tokens (:obj:`int`, `optional`, defaults to None):\n                The maximum numbers of tokens to generate, ignore the current number of tokens. Use either\n                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose.",
 "new": "                The maximum length of the sequence to be generated. For decoder-only models, this includes the length\n                of the prompt :obj:`input_ids`.\n            max_new_tokens (:obj:`int`, `optional`, defaults to None):\n                The maximum numbers of tokens to generate, ignore the current number of tokens. Use either\n                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose. If set,\n                :obj:`model.config.max_length` is ignored."
}
~~~

**Result 29**

~~~
Edited src/transformers/generation_utils.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/transformers/pipelines/text_generation.py",
 "old": "            if \"max_length\" in generate_kwargs:\n                generate_kwargs[\"max_length\"] += prefix_length\n            else:\n                generate_kwargs[\"max_length\"] = self.model.config.max_length + prefix_length\n\n            if \"min_length\" in generate_kwargs:\n                generate_kwargs[\"min_length\"] += prefix_length\n\n        forward_params = generate_kwargs",
 "new": "            if generate_kwargs.get(\"max_length\") is not None:\n                generate_kwargs[\"max_length\"] += prefix_length\n            elif generate_kwargs.get(\"max_new_tokens\") is None:\n                generate_kwargs[\"max_length\"] = self.model.config.max_length + prefix_length\n\n            if \"min_length\" in generate_kwargs:\n                generate_kwargs[\"min_length\"] += prefix_length\n\n        if generate_kwargs.get(\"max_new_tokens\") is not None:\n            # Overrides the default `max_length` that `__init__` may have stored for models with a prefix.\n            generate_kwargs.setdefault(\"max_length\", None)\n\n        forward_params = generate_kwargs"
}
~~~

**Result 30**

~~~
Edited src/transformers/pipelines/text_generation.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/transformers/pipelines/text2text_generation.py",
 "old": "        generate_kwargs[\"max_length\"] = generate_kwargs.get(\"max_length\", self.model.config.max_length)\n        self.check_inputs(input_length, generate_kwargs[\"min_length\"], generate_kwargs[\"max_length\"])",
 "new": "        max_length = generate_kwargs.get(\"max_length\")\n        if max_length is None:\n            # `config.max_length` is only a default, it must not limit `max_new_tokens`\n            max_length = generate_kwargs.get(\"max_new_tokens\")\n            if max_length is None:\n                max_length = generate_kwargs[\"max_length\"] = self.model.config.max_length\n        self.check_inputs(input_length, generate_kwargs[\"min_length\"], max_length)"
}
~~~

**Result 31**

~~~
Edited src/transformers/pipelines/text2text_generation.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/transformers/pipelines/conversational.py",
 "old": "        max_length = generate_kwargs.get(\"max_length\", self.model.config.max_length)\n\n        n = model_inputs[\"input_ids\"].shape[1]\n        if max_length - minimum_tokens < n:",
 "new": "        max_length = generate_kwargs.pop(\"max_length\", None)\n        if max_length is None and generate_kwargs.get(\"max_new_tokens\") is None:\n            # `config.max_length` is only a default, it must not limit `max_new_tokens`\n            max_length = self.model.config.max_length\n\n        n = model_inputs[\"input_ids\"].shape[1]\n        if max_length is not None and max_length - minimum_tokens < n:"
}
~~~

**Result 32**

~~~
Edited src/transformers/pipelines/conversational.py (1 replacement(s)).
~~~

#### 33. bash

~~~
{
 "command": "RUN_PIPELINE_TESTS=yes python -m pytest -q tests/test_generation_utils.py tests/test_generation_stopping_criteria.py tests/test_pipelines_text_generation.py tests/test_pipelines_text2text_generation.py tests/test_pipelines_conversational.py tests/test_pipelines_summarization.py tests/test_pipelines_translation.py 2>&1 | grep -E \"^E  .{0,200}$|^FAILED|passed|failed\"\npython -m pytest -q tests/test_modeling_{gpt2,gptj,bart,t5,xlnet,transfo_xl,rag,encoder_decoder,speech_to_text,led,prophetnet}.py 2>&1 | grep -E \"^FAILED|passed|failed\"\nblack --check -l 119 src/transformers/generation_utils.py src/transformers/pipelines tests/test_generation_utils.py tests/test_pipelines_*gen*.py; flake8 src/transformers/generation_utils.py src/transformers/pipelines; git diff src",
 "timeout_s": 1800
}
~~~

**Result 33**

~~~
exit code 0, 212.5s
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
E           Failed: DID NOT WARN. No warnings of type (<class 'UserWarning'>,) were emitted.
E            Emitted warnings: [].
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
  /testbed/src/transformers/generation_beam_search.py:196: UserWarning: Passing `max_length` to BeamSearchScorer is deprecated and has no effect.`max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`,or `group_beam_search(...)`.
FAILED tests/test_pipelines_text_generation.py::TextGenerationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_text2text_generation.py::Text2TextGenerationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_conversational.py::ConversationalPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_summarization.py::SummarizationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_translation.py::TranslationPipelineTests::test_en_to_de_pt
FAILED tests/test_pipelines_translation.py::TranslationPipelineTests::test_small_model_pt
FAILED tests/test_pipelines_translation.py::TranslationNewFormatPipelineTests::test_translation_default_language_selection
FAILED tests/test_pipelines_translation.py::TranslationNewFormatPipelineTests::test_translation_on_odd_language
8 failed, 22 passed, 104 skipped, 5 warnings in 13.67s
  /testbed/src/transformers/generation_beam_search.py:196: UserWarning: Passing `max_length` to BeamSearchScorer is deprecated and has no effect.`max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`,or `group_beam_search(...)`.
664 passed, 160 skipped, 231 warnings in 187.71s (0:03:07)
Traceback (most recent call last):
  File "/usr/local/bin/black", line 8, in <module>
    sys.exit(patched_main())
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.8/site-packages/click/__init__.py)
/usr/bin/bash: line 3: flake8: command not found
diff --git a/src/transformers/generation_utils.py b/src/transformers/generation_utils.py
index 75cdb488b..049ac333d 100644
--- a/src/transformers/generation_utils.py
+++ b/src/transformers/generation_utils.py
@@ -42,7 +42,6 @@ from .generation_logits_process import (
 )
 from .generation_stopping_criteria import (
     MaxLengthCriteria,
-    MaxNewTokensCriteria,
     MaxTimeCriteria,
     StoppingCriteriaList,
     validate_stopping_criteria,
@@ -628,16 +627,12 @@ class GenerationMixin:
             processors.append(InfNanRemoveLogitsProcessor())
         return processors

-    def _get_stopping_criteria(
-        self, max_length: Optional[int], max_time: Optional[float], max_new_tokens: Optional[int], start_length: int
-    ) -> StoppingCriteriaList:
+    def _get_stopping_criteria(self, max_length: Optional[int], max_time: Optional[float]) -> StoppingCriteriaList:
         stopping_criteria = StoppingCriteriaList()
         if max_length is not None:
             stopping_criteria.append(MaxLengthCriteria(max_length=max_length))
         if max_time is not None:
             stopping_criteria.append(MaxTimeCriteria(max_time=max_time))
-        if max_new_tokens is not None:
-            stopping_criteria.append(MaxNewTokensCriteria(start_length=start_length, max_new_tokens=max_new_tokens))
         return stopping_criteria

     @torch.no_grad()
@@ -695,10 +690,12 @@ class GenerationMixin:
                 The sequence used as a prompt for the generation. If :obj:`None` the method initializes it with
                 :obj:`bos_token_id` and a batch size of 1.
             max_length (:obj:`int`, `optional`, defaults to :obj:`model.config.max_length`):
-                The maximum length of the sequence to be generated.
+                The maximum length of the sequence to be generated. For decoder-only models, this includes the length
+                of the prompt :obj:`input_ids`.
             max_new_tokens (:obj:`int`, `optional`, defaults to None):
                 The maximum numbers of tokens to generate, ignore the current number of tokens. Use either
-                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose.
+                :obj:`max_new_tokens` or :obj:`max_length` but not both, they serve the same purpose. If set,
+                :obj:`model.config.max_length` is ignored.
             min_length (:obj:`int`, `optional`, defaults to 10):
                 The minimum length of the sequence to be generated.
             do_sample (:obj:`bool`, `optional`, defaults to :obj:`False`):
@@ -872,10 +869,11 @@ class GenerationMixin:
         elif max_length is not None and max_new_tokens is not None:
             # Both are set, this is odd, raise a warning
             warnings.warn(
-                "Both `max_length` and `max_new_tokens` have been set but they serve the same purpose.", UserWarning
+                "Both `max_length` and `max_new_tokens` have been set but they serve the same purpose. "
+                "Generation will stop at whichever limit is reached first.",
+                UserWarning,
             )

-        max_length = max_length if max_length is not None else self.config.max_length
         num_beams = num_beams if num_beams is not None else self.config.num_beams
         num_beam_groups = num_beam_groups if num_beam_groups is not None else self.config.num_beam_groups
         do_sample = do_sample if do_sample is not None else self.config.do_sample
@@ -932,11 +930,21 @@ class GenerationMixin:
             if "encoder_outputs" not in model_kwargs or not isinstance(model_kwargs["encoder_outputs"], ModelOutput):
                 raise ValueError("Make sure that `model_kwargs` include `encoder_outputs` of type `ModelOutput`.")

-        if input_ids.shape[-1] >= max_length:
+        cur_len = input_ids.shape[-1]
+        if max_length is not None and cur_len >= max_length:
             input_ids_string = "decoder_input_ids" if self.config.is_encoder_decoder else "input_ids"
             logger.warning(
-                f"Input length of {input_ids_string} is {input_ids.shape[-1]}, but ``max_length`` is set to {max_length}."
-                "This can lead to unexpected behavior. You should consider increasing ``config.max_length`` or ``max_length``."
+                f"Input length of {input_ids_string} is {cur_len}, but ``max_length`` is set to {max_length}. "
+                "This can lead to unexpected behavior, such as the generation stopping after a single token. You should "
+                "consider increasing ``config.max_length`` or ``max_length``, or using ``max_new_tokens`` instead."
+            )
+
+        # `max_new_tokens` is relative to the prompt, whose length is only known now. `config.max_length` is just a
+        # default and must not limit it.
+        if max_new_tokens is not None:
+            max_length_from_new_tokens = cur_len + max_new_tokens
+            max_length = (
+                max_length_from_new_tokens if max_length is None else min(max_length, max_length_from_new_tokens)
             )

         # determine generation mode
@@ -974,10 +982,7 @@ class GenerationMixin:
             remove_invalid_values=remove_invalid_values,
         )

-        cur_len = input_ids.shape[-1]
-        stopping_criteria = self._get_stopping_criteria(
-            max_length=max_length, max_time=max_time, max_new_tokens=max_new_tokens, start_length=cur_len
-        )
+        stopping_criteria = self._get_stopping_criteria(max_length=max_length, max_time=max_time)

         if is_greedy_gen_mode:
             if num_return_sequences > 1:
diff --git a/src/transformers/pipelines/conversational.py b/src/transformers/pipelines/conversational.py
index 4cb0e888a..7d8daa362 100644
--- a/src/transformers/pipelines/conversational.py
+++ b/src/transformers/pipelines/conversational.py
@@ -264,10 +264,13 @@ class ConversationalPipeline(Pipeline):
         return {"input_ids": input_ids, "conversation": conversation}

     def _forward(self, model_inputs, minimum_tokens=10, **generate_kwargs):
-        max_length = generate_kwargs.get("max_length", self.model.config.max_length)
+        max_length = generate_kwargs.pop("max_length", None)
+        if max_length is None and generate_kwargs.get("max_new_tokens") is None:
+            # `config.max_length` is only a default, it must not limit `max_new_tokens`
+            max_length = self.model.config.max_length

         n = model_inputs["input_ids"].shape[1]
-        if max_length - minimum_tokens < n:
+        if max_length is not None and max_length - minimum_tokens < n:
             logger.warning(f"Conversation input is to long ({n}), trimming it to ({max_length} - {minimum_tokens})")
             trim = max_length - minimum_tokens
             model_inputs["input_ids"] = model_inputs["input_ids"][:, -trim:]
diff --git a/src/transformers/pipelines/text2text_generation.py b/src/transformers/pipelines/text2text_generation.py
index 163ee4e0c..2bb3faabe 100644
--- a/src/transformers/pipelines/text2text_generation.py
+++ b/src/transformers/pipelines/text2text_generation.py
@@ -149,8 +149,13 @@ class Text2TextGenerationPipeline(Pipeline):
             input_length = tf.shape(model_inputs["input_ids"])[-1].numpy()

         generate_kwargs["min_length"] = generate_kwargs.get("min_length", self.model.config.min_length)
-        generate_kwargs["max_length"] = generate_kwargs.get("max_length", self.model.config.max_length)
-        self.check_inputs(input_length, generate_kwargs["min_length"], generate_kwargs["max_length"])
+        max_length = generate_kwargs.get("max_length")
+        if max_length is None:
+            # `config.max_length` is only a default, it must not limit `max_new_tokens`
+            max_length = generate_kwargs.get("max_new_tokens")
+            if max_length is None:
+                max_length = generate_kwargs["max_length"] = self.model.config.max_length
+        self.check_inputs(input_length, generate_kwargs["min_length"], max_length)
         output_ids = self.model.generate(**model_inputs, **generate_kwargs)
         return {"output_ids": output_ids}

diff --git a/src/transformers/pipelines/text_generation.py b/src/transformers/pipelines/text_generation.py
index 03d9621b4..83d8fc864 100644
--- a/src/transformers/pipelines/text_generation.py
+++ b/src/transformers/pipelines/text_generation.py
@@ -85,14 +85,18 @@ class TextGenerationPipeline(Pipeline):
                 prefix, padding=False, add_special_tokens=False, return_tensors=self.framework
             )
             prefix_length = prefix_inputs["input_ids"].shape[-1]
-            if "max_length" in generate_kwargs:
+            if generate_kwargs.get("max_length") is not None:
                 generate_kwargs["max_length"] += prefix_length
-            else:
+            elif generate_kwargs.get("max_new_tokens") is None:
                 generate_kwargs["max_length"] = self.model.config.max_length + prefix_length

             if "min_length" in generate_kwargs:
                 generate_kwargs["min_length"] += prefix_length

+        if generate_kwargs.get("max_new_tokens") is not None:
+            # Overrides the default `max_length` that `__init__` may have stored for models with a prefix.
+            generate_kwargs.setdefault("max_length", None)
+
         forward_params = generate_kwargs

         postprocess_params = {}

~~~

**Assistant**

~~~
The early stop in the issue comes from the length limit, not from float16. The question-with-context prompt is already longer than `max_length=100`, and for GPT-style models `max_length` counts the prompt too, so generation stops after one token.

**To get the full answer, the script needs `max_new_tokens=…` instead of `max_length=100`.** That option was broken: `generate` also applied the model's default `max_length` (usually 20), so long prompts still got only one token. That is what I fixed. The original script, run unchanged, will still stop after one word, but its warning now explains why and suggests `max_new_tokens`.

**What changed**
- **`generate()` (PyTorch):** `max_new_tokens` is now counted from the end of the prompt, and the model's default no longer caps it. This holds for greedy, sampling and all the beam search modes. A forced end token now lands in the right place too.
- **Both options set:** you still get a warning and the shorter limit still applies; the warning now says so.
- **Pipelines:** text generation (for models with a prefix), text2text, summarization, translation and conversational also applied the default over `max_new_tokens`, and no longer do.
- **Conversational pipeline:** passing `max_length` used to crash with a `TypeError`; that now works.

**Tests**
- I wrote the tests first. Seven failed before the fix and all pass now.
- The existing generation tests pass, as do the test files for 11 model families, including GPT-2, GPT-J, BART and T5.
- Eight pipeline tests fail both before and after the change. The errors are almost all failed model downloads, since there is no network here.
- I couldn't run GPT-J 6B itself; the new tests use tiny GPT-2 and BART models.
- `black` and `flake8` don't run in this environment, so formatting is unchecked.

**Not fixed:** for GPT-style models, when the conversational pipeline trims a long conversation, it still uses the untrimmed length to find where the reply starts, so replies may be cut short. I only saw this while reading the code and haven't tested it.
~~~

Session completed.
