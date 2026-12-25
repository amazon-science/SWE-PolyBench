# huggingface__transformers-30964

Local evaluation result: resolved.

Submitted patch SHA-256: `8e27931baa9bfd2a59c67a3e114b79d34268df17b036013d7fcfdc5d9d67efac`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; grep -rln "add_prefix_space\|add_dummy_prefix_space" src/transformers | head -80; cat src/transformers/models/llama/tokenization_llama.py src/transformers/models/llama/tokenization_llama_fast.py
~~~

#### 2. bash

~~~
cd /testbed && cat src/transformers/convert_slow_tokenizer.py | sed -n '400,640p;1120,1450p'; grep -rn "legacy" src/transformers --include=*token*.py | grep -v "^src/transformers/models/llama/" | head -80
~~~

**Result 1**

~~~
exit code 0, 1.1s
6739e1d26 test_custom_4d_attention_mask skip with sliding window attn (#30833)
87a351818 Docs / Quantization: refactor quantization documentation (#30942)
d583f1317 Quantized KV Cache (#30483)
src/transformers/models/udop/tokenization_udop.py
src/transformers/models/layoutlmv3/tokenization_layoutlmv3_fast.py
src/transformers/models/layoutlmv3/tokenization_layoutlmv3.py
src/transformers/models/layoutlm/modeling_layoutlm.py
src/transformers/models/layoutlm/modeling_tf_layoutlm.py
src/transformers/models/t5/tokenization_t5.py
src/transformers/models/t5/tokenization_t5_fast.py
src/transformers/models/codegen/tokenization_codegen_fast.py
src/transformers/models/codegen/tokenization_codegen.py
src/transformers/models/deprecated/tapex/tokenization_tapex.py
src/transformers/models/gpt_neox/tokenization_gpt_neox_fast.py
src/transformers/models/cpmant/tokenization_cpmant.py
src/transformers/models/clvp/tokenization_clvp.py
src/transformers/models/cohere/tokenization_cohere_fast.py
src/transformers/models/qwen2/tokenization_qwen2.py
src/transformers/models/whisper/tokenization_whisper_fast.py
src/transformers/models/whisper/tokenization_whisper.py
src/transformers/models/jukebox/tokenization_jukebox.py
src/transformers/models/roberta/tokenization_roberta.py
src/transformers/models/roberta/tokenization_roberta_fast.py
src/transformers/models/gpt2/tokenization_gpt2_fast.py
src/transformers/models/gpt2/tokenization_gpt2.py
src/transformers/models/deberta_v2/tokenization_deberta_v2.py
src/transformers/models/deberta/tokenization_deberta.py
src/transformers/models/deberta/tokenization_deberta_fast.py
src/transformers/models/longformer/tokenization_longformer.py
src/transformers/models/longformer/tokenization_longformer_fast.py
src/transformers/models/luke/tokenization_luke.py
src/transformers/models/luke/convert_luke_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/luke/modeling_luke.py
src/transformers/models/blenderbot_small/tokenization_blenderbot_small_fast.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/models/blenderbot/tokenization_blenderbot.py
src/transformers/models/blenderbot/tokenization_blenderbot_fast.py
src/transformers/models/led/tokenization_led_fast.py
src/transformers/models/led/tokenization_led.py
src/transformers/models/bloom/tokenization_bloom_fast.py
src/transformers/models/bart/tokenization_bart_fast.py
src/transformers/models/bart/tokenization_bart.py
src/transformers/models/mvp/tokenization_mvp_fast.py
src/transformers/models/mvp/tokenization_mvp.py
src/transformers/models/canine/tokenization_canine.py
src/transformers/models/llama/tokenization_llama_fast.py
src/transformers/models/llama/tokenization_llama.py
src/transformers/models/markuplm/tokenization_markuplm.py
src/transformers/models/markuplm/tokenization_markuplm_fast.py
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
src/transformers/configuration_utils.py
src/transformers/integrations/ggml.py
src/transformers/generation/tf_logits_process.py
src/transformers/generation/logits_process.py
src/transformers/data/processors/squad.py
src/transformers/convert_slow_tokenizer.py
# coding=utf-8
# Copyright 2022 EleutherAI and the HuggingFace Inc. team. All rights reserved.
#
# This code is based on EleutherAI's GPT-NeoX library and the GPT-NeoX
# and OPT implementations in this library. It has been modified from its
# original forms to accommodate minor architectural differences compared
# to GPT-NeoX and OPT used by the Meta AI team that trained the model.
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

"""Tokenization classes for LLaMA."""

import os
from shutil import copyfile
from typing import TYPE_CHECKING, Any, Dict, List, Optional, Tuple

import sentencepiece as spm

from ...convert_slow_tokenizer import import_protobuf
from ...tokenization_utils import AddedToken, PreTrainedTokenizer
from ...utils import logging


if TYPE_CHECKING:
    from ...tokenization_utils_base import TextInput

logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "tokenizer.model"}

SPIECE_UNDERLINE = "▁"

B_INST, E_INST = "[INST]", "[/INST]"
B_SYS, E_SYS = "<<SYS>>\n", "\n<</SYS>>\n\n"

# fmt: off
DEFAULT_SYSTEM_PROMPT = """You are a helpful, respectful and honest assistant. Always answer as helpfully as possible, while being safe. Your \
answers should not include any harmful, unethical, racist, sexist, toxic, dangerous, or illegal content. Please ensure\
 that your responses are socially unbiased and positive in nature.

If a question does not make any sense, or is not factually coherent, explain why instead of answering something not \
correct. If you don't know the answer to a question, please don't share false information."""
# fmt: on


class LlamaTokenizer(PreTrainedTokenizer):
    """
    Construct a Llama tokenizer. Based on byte-level Byte-Pair-Encoding. The default padding token is unset as there is
    no padding token in the original model.

    Args:
        vocab_file (`str`):
            Path to the vocabulary file.
        unk_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        bos_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<s>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.
        eos_tok
...[23249 characters omitted]...
l`, *optional*, defaults to `False`):
            Whether or not to add an `eos_token` at the end of sequences.
        use_default_system_prompt (`bool`, *optional*, defaults to `False`):
            Whether or not the default system prompt for Llama should be used
        legacy (`bool`, *optional*):
            Whether or not the `legacy` behavior of the tokenizer should be used. Legacy is before the merge of #24622
            and #25224 which includes fixes to properly handle tokens that appear after special tokens.
            Make sure to also set `from_slow` to `True`.
            A simple example:

            - `legacy=True`:
            ```python
            >>> from transformers import LlamaTokenizerFast

            >>> tokenizer = LlamaTokenizerFast.from_pretrained("huggyllama/llama-7b", legacy=True, from_slow=True)
            >>> tokenizer.encode("Hello <s>.") # 869 is '▁.'
            [1, 15043, 29871, 1, 869]
            ```
            - `legacy=False`:
            ```python
            >>> from transformers import LlamaTokenizerFast

            >>> tokenizer = LlamaTokenizerFast.from_pretrained("huggyllama/llama-7b", legacy=False, from_slow=True)
            >>> tokenizer.encode("Hello <s>.")  # 29889 is '.'
            [1, 15043, 29871, 1, 29889]
            ```
            Checkout the [pull request](https://github.com/huggingface/transformers/pull/24565) for more details.
        add_prefix_space (`bool`, *optional*):
            Whether or not the tokenizer should automatically add a prefix space
    """

    vocab_files_names = VOCAB_FILES_NAMES
    slow_tokenizer_class = LlamaTokenizer
    padding_side = "left"
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        clean_up_tokenization_spaces=False,
        unk_token="<unk>",
        bos_token="<s>",
        eos_token="</s>",
        add_bos_token=True,
        add_eos_token=False,
        use_default_system_prompt=False,
        legacy=None,
        add_prefix_space=None,
        **kwargs,
    ):
        if legacy is None:
            logger.warning_once(
                f"You are using the default legacy behaviour of the {self.__class__}. This is"
                " expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you."
                " If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it"
                " means, and thoroughly read the reason why this was added as explained in"
                " https://github.com/huggingface/transformers/pull/24565"
            )
            legacy = True
        self.legacy = legacy

        if add_prefix_space is not None:
            kwargs["from_slow"] = True

        super().__init__(
            vocab_file=vocab_file,
            tokenizer_file=tokenizer_file,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            add_bos_token=add_bos_token,
            add_eos_token=add_eos_token,
            use_default_system_prompt=use_default_system_prompt,
            legacy=legacy,
            **kwargs,
        )
        self._add_bos_token = add_bos_token
        self._add_eos_token = add_eos_token
        self.update_post_processor()
        self.use_default_system_prompt = use_default_system_prompt
        self.vocab_file = vocab_file

    @property
    def can_save_slow_tokenizer(self) -> bool:
        return os.path.isfile(self.vocab_file) if self.vocab_file else False

    def update_post_processor(self):
        """
        Updates the underlying post processor with the current `bos_token` and `eos_token`.
        """
        bos = self.bos_token
        bos_token_id = self.bos_token_id
        if bos is None and self.add_bos_token:
            raise ValueError("add_bos_token = True but bos_token = None")

        eos = self.eos_token
        eos_token_id = self.eos_token_id
        if eos is None and self.add_eos_token:
            raise ValueError("add_eos_token = True but eos_token = None")

        single = f"{(bos+':0 ') if self.add_bos_token else ''}$A:0{(' '+eos+':0') if self.add_eos_token else ''}"
        pair = f"{single}{(' '+bos+':1') if self.add_bos_token else ''} $B:1{(' '+eos+':1') if self.add_eos_token else ''}"

        special_tokens = []
        if self.add_bos_token:
            special_tokens.append((bos, bos_token_id))
        if self.add_eos_token:
            special_tokens.append((eos, eos_token_id))
        self._tokenizer.post_processor = processors.TemplateProcessing(
            single=single, pair=pair, special_tokens=special_tokens
        )

    @property
    def add_eos_token(self):
        return self._add_eos_token

    @property
    def add_bos_token(self):
        return self._add_bos_token

    @add_eos_token.setter
    def add_eos_token(self, value):
        self._add_eos_token = value
        self.update_post_processor()

    @add_bos_token.setter
    def add_bos_token(self, value):
        self._add_bos_token = value
        self.update_post_processor()

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not self.can_save_slow_tokenizer:
            raise ValueError(
                "Your fast tokenizer does not have the necessary information to save the vocabulary for a slow "
                "tokenizer."
            )

        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
            copyfile(self.vocab_file, out_vocab_file)

        return (out_vocab_file,)

    @property
    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.default_chat_template
    def default_chat_template(self):
        """
        LLaMA uses [INST] and [/INST] to indicate user messages, and <<SYS>> and <</SYS>> to indicate system messages.
        Assistant messages do not have special tokens, because LLaMA chat models are generally trained with strict
        user/assistant/user/assistant message ordering, and so assistant messages can be identified from the ordering
        rather than needing special tokens. The system message is partly 'embedded' in the first user message, which
        results in an unusual token ordering when it is present. This template should definitely be changed if you wish
        to fine-tune a model with more flexible role ordering!

        The output should look something like:

        <bos>[INST] B_SYS SystemPrompt E_SYS Prompt [/INST] Answer <eos><bos>[INST] Prompt [/INST] Answer <eos>
        <bos>[INST] Prompt [/INST]

        The reference for this chat template is [this code
        snippet](https://github.com/facebookresearch/llama/blob/556949fdfb72da27c2f4a40b7f0e4cf0b8153a28/llama/generation.py#L320-L362)
        in the original repository.
        """
        template = (
            "{% if messages[0]['role'] == 'system' %}"
            "{% set loop_messages = messages[1:] %}"  # Extract system message if it's present
            "{% set system_message = messages[0]['content'] %}"
            "{% elif USE_DEFAULT_PROMPT == true and not '<<SYS>>' in messages[0]['content'] %}"
            "{% set loop_messages = messages %}"  # Or use the default system message if the flag is set
            "{% set system_message = 'DEFAULT_SYSTEM_MESSAGE' %}"
            "{% else %}"
            "{% set loop_messages = messages %}"
            "{% set system_message = false %}"
            "{% endif %}"
            "{% for message in loop_messages %}"  # Loop over all non-system messages
            "{% if (message['role'] == 'user') != (loop.index0 % 2 == 0) %}"
            "{{ raise_exception('Conversation roles must alternate user/assistant/user/assistant/...') }}"
            "{% endif %}"
            "{% if loop.index0 == 0 and system_message != false %}"  # Embed system message in first message
            "{% set content = '<<SYS>>\\n' + system_message + '\\n<</SYS>>\\n\\n' + message['content'] %}"
            "{% else %}"
            "{% set content = message['content'] %}"
            "{% endif %}"
            "{% if message['role'] == 'user' %}"  # After all of that, handle messages/roles in a fairly normal way
            "{{ bos_token + '[INST] ' + content.strip() + ' [/INST]' }}"
            "{% elif message['role'] == 'system' %}"
            "{{ '<<SYS>>\\n' + content.strip() + '\\n<</SYS>>\\n\\n' }}"
            "{% elif message['role'] == 'assistant' %}"
            "{{ ' '  + content.strip() + ' ' + eos_token }}"
            "{% endif %}"
            "{% endfor %}"
        )
        template = template.replace("USE_DEFAULT_PROMPT", "true" if self.use_default_system_prompt else "false")
        default_message = DEFAULT_SYSTEM_PROMPT.replace("\n", "\\n").replace("'", "\\'")
        template = template.replace("DEFAULT_SYSTEM_MESSAGE", default_message)

        return template

    # TODO ArthurZ let's rely on the template processor instead, refactor all fast tokenizers
    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.build_inputs_with_special_tokens
    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        bos_token_id = [self.bos_token_id] if self.add_bos_token else []
        eos_token_id = [self.eos_token_id] if self.add_eos_token else []

        output = bos_token_id + token_ids_0 + eos_token_id

        if token_ids_1 is not None:
            output = output + bos_token_id + token_ids_1 + eos_token_id

        return output

~~~

**Result 2**

~~~
exit code 0, 0.3s
        return tokenizer


class Qwen2Converter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.encoder
        merges = list(self.original_tokenizer.bpe_ranks.keys())

        tokenizer = Tokenizer(
            BPE(
                vocab=vocab,
                merges=merges,
                dropout=None,
                unk_token=None,
                continuing_subword_prefix="",
                end_of_word_suffix="",
                fuse_unk=False,
                byte_fallback=False,
            )
        )

        tokenizer.normalizer = normalizers.NFC()

        tokenizer.pre_tokenizer = pre_tokenizers.Sequence(
            [
                pre_tokenizers.Split(
                    Regex(
                        r"""(?i:'s|'t|'re|'ve|'m|'ll|'d)|[^\r\n\p{L}\p{N}]?\p{L}+|\p{N}| ?[^\s\p{L}\p{N}]+[\r\n]*|\s*[\r\n]+|\s+(?!\S)|\s+"""
                    ),
                    behavior="isolated",
                    invert=False,
                ),
                pre_tokenizers.ByteLevel(
                    add_prefix_space=getattr(self.original_tokenizer, "add_prefix_space", False),
                    use_regex=False,
                ),
            ]
        )

        tokenizer.decoder = decoders.ByteLevel()
        tokenizer.post_processor = processors.ByteLevel(trim_offsets=False)

        return tokenizer


class RobertaConverter(Converter):
    def converted(self) -> Tokenizer:
        ot = self.original_tokenizer
        vocab = ot.encoder
        merges = list(ot.bpe_ranks.keys())

        tokenizer = Tokenizer(
            BPE(
                vocab=vocab,
                merges=merges,
                dropout=None,
                continuing_subword_prefix="",
                end_of_word_suffix="",
                fuse_unk=False,
            )
        )

        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
        tokenizer.decoder = decoders.ByteLevel()
        tokenizer.post_processor = processors.RobertaProcessing(
            sep=(ot.sep_token, ot.sep_token_id),
            cls=(ot.cls_token, ot.cls_token_id),
            add_prefix_space=ot.add_prefix_space,
            trim_offsets=True,  # True by default on Roberta (historical)
        )

        return tokenizer


class RoFormerConverter(Converter):
    def converted(self) -> Tokenizer:
        from .models.roformer.tokenization_utils import JiebaPreTokenizer

        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        strip_accents = False
        do_lower_case = False
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=False,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.PreTokenizer.custom(JiebaPreTokenizer(vocab))

        cls = str(self.original_tokenizer.cls_token)
        sep = str(self.original_tokenizer.sep_token)
        cls_token_id = self.original_tokenizer.cls_token_id
        sep_token_id = self.original_tokenizer.sep_token_id

        tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{cls}:0 $A:0 {sep}:0",
            pair=f"{cls}:0 $A:0 {sep}:0 $B:1 {sep}:1",
            special_tokens=[
                (cls, cls_token_id),
                (sep, sep_token_id),
            ],
        )
        tokenizer.decoder = decoders.WordPiece(prefix="##")

        return tokenizer


class DebertaConverter(Converter):
    def converted(self) -> Tokenizer:
        ot = self.original_tokenizer
        vocab = ot.encoder
        merges = list(ot.bpe_ranks.keys())

        tokenizer = Tokenizer(
            BPE(
                vocab=vocab,
                merges=merges,
                dropout=None,
                continuing_subword_prefix="",
                end_of_word_suffix="",
                fuse_unk=False,
            )
        )

        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
        tokenizer.decoder = decoders.ByteLevel()
        tokenizer.post_processor = processors.TemplateProcessing(
            single="[CLS]:0 $A:0 [SEP]:0",
            pair="[CLS]:0 $A:0 [SEP]:0 $B:1 [SEP]:1",
            special_tokens=[
                ("[CLS]", self.original_tokenizer.convert_tokens_to_ids("[CLS]")),
                ("[SEP]", self.original_tokenizer.convert_tokens_to_ids("[SEP]")),
            ],
        )

        return tokenizer


class SpmConverter(Converter):
    def __init__(self, *args):
        requires_backends(self, "protobuf")

        super().__init__(*args)

        # from .utils import sentencepiece_model_pb2 as model_pb2
        model_pb2 = import_protobuf()

        m = model_pb2.ModelProto()
        with open(self.original_tokenizer.vocab_file, "rb") as f:
            m.ParseFromString(f.read())
        self.proto = m

        if self.proto.trainer_spec.byte_fallback:
            if not getattr(self, "handle_byte_fallback", None):
                warnings.warn(
                    "The sentencepiece tokenizer that you are converting to a fast tokenizer uses the byte fallback option"
                    " which is not implemented in the fast tokenizers. In practice this means that the fast version of the"
                    " tokenizer can produce unknown tokens whereas the sentencepiece version would have converted these "
                    "unknown tokens into a sequence of byte tokens matching the original piece of text."
                )

    def vocab(self, proto):
        return [(piece.piece, piece.score) for piece in proto.pieces]

    def unk_id(sel
...[14770 characters omitted]...
ep_token_id),
            ],
        )

        return tokenizer
src/transformers/models/udop/tokenization_udop.py:210:        legacy (`bool`, *optional*, defaults to `True`):
src/transformers/models/udop/tokenization_udop.py:211:            Whether or not the `legacy` behaviour of the tokenizer should be used. Legacy is before the merge of #24622
src/transformers/models/udop/tokenization_udop.py:213:            - `legacy=True`:
src/transformers/models/udop/tokenization_udop.py:217:            >>> tokenizer = T5Tokenizer.from_pretrained("t5-base", legacy=True)
src/transformers/models/udop/tokenization_udop.py:221:            - `legacy=False`:
src/transformers/models/udop/tokenization_udop.py:225:            >>> tokenizer = T5Tokenizer.from_pretrained("t5-base", legacy=False)
src/transformers/models/udop/tokenization_udop.py:257:        legacy=True,
src/transformers/models/udop/tokenization_udop.py:266:        self.legacy = legacy
src/transformers/models/udop/tokenization_udop.py:292:            legacy=legacy,
src/transformers/models/udop/tokenization_udop.py:422:        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
src/transformers/models/udop/tokenization_udop.py:425:        if self.legacy or len(text) == 0:
src/transformers/models/udop/tokenization_udop.py:450:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/models/t5/tokenization_t5.py:93:        legacy (`bool`, *optional*):
src/transformers/models/t5/tokenization_t5.py:94:            Whether or not the `legacy` behaviour of the tokenizer should be used. Legacy is before the merge of #24622
src/transformers/models/t5/tokenization_t5.py:98:            - `legacy=True`:
src/transformers/models/t5/tokenization_t5.py:102:            >>> tokenizer = T5Tokenizer.from_pretrained("google-t5/t5-base", legacy=True)
src/transformers/models/t5/tokenization_t5.py:106:            - `legacy=False`:
src/transformers/models/t5/tokenization_t5.py:110:            >>> tokenizer = T5Tokenizer.from_pretrained("google-t5/t5-base", legacy=False)
src/transformers/models/t5/tokenization_t5.py:136:        legacy=None,
src/transformers/models/t5/tokenization_t5.py:166:        # for legacy purpose, we keep this. Will be removed and tests updated. (when `added_tokens_decoder` is not passed as kwargs)
src/transformers/models/t5/tokenization_t5.py:173:        if legacy is None:
src/transformers/models/t5/tokenization_t5.py:175:                f"You are using the default legacy behaviour of the {self.__class__}. This is"
src/transformers/models/t5/tokenization_t5.py:176:                " expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you."
src/transformers/models/t5/tokenization_t5.py:177:                " If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it"
src/transformers/models/t5/tokenization_t5.py:181:            legacy = True
src/transformers/models/t5/tokenization_t5.py:183:        self.legacy = legacy
src/transformers/models/t5/tokenization_t5.py:196:            legacy=legacy,
src/transformers/models/t5/tokenization_t5.py:204:        if self.legacy or from_slow:  # no dependency on protobuf
src/transformers/models/t5/tokenization_t5.py:210:            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
src/transformers/models/t5/tokenization_t5.py:362:        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
src/transformers/models/t5/tokenization_t5.py:365:        if self.legacy or len(text) == 0:
src/transformers/models/t5/tokenization_t5.py:393:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/models/roformer/tokenization_roformer_fast.py:171:        legacy_format=None,
src/transformers/models/roformer/tokenization_roformer_fast.py:177:        return super().save_pretrained(save_directory, legacy_format, filename_prefix, push_to_hub, **kwargs)
src/transformers/models/whisper/tokenization_whisper_fast.py:353:            # legacy method to decode timestamps when not included in the tokenizer vocabulary
src/transformers/models/whisper/tokenization_whisper.py:707:            # legacy method to decode timestamps when not included in the tokenizer vocabulary
src/transformers/models/nllb/tokenization_nllb_fast.py:133:        legacy_behaviour=False,
src/transformers/models/nllb/tokenization_nllb_fast.py:146:        self.legacy_behaviour = legacy_behaviour
src/transformers/models/nllb/tokenization_nllb_fast.py:160:            legacy_behaviour=legacy_behaviour,
src/transformers/models/nllb/tokenization_nllb_fast.py:280:        - In legacy mode: No prefix and suffix=[eos, src_lang_code].
src/transformers/models/nllb/tokenization_nllb_fast.py:285:        if self.legacy_behaviour:
src/transformers/models/nllb/tokenization_nllb_fast.py:303:        - In legacy mode: No prefix and suffix=[eos, tgt_lang_code].
src/transformers/models/nllb/tokenization_nllb_fast.py:307:        if self.legacy_behaviour:
src/transformers/models/nllb/tokenization_nllb.py:128:        legacy_behaviour=False,
src/transformers/models/nllb/tokenization_nllb.py:145:        self.legacy_behaviour = legacy_behaviour
src/transformers/models/nllb/tokenization_nllb.py:187:            legacy_behaviour=legacy_behaviour,
src/transformers/models/nllb/tokenization_nllb.py:411:        - In legacy mode: No prefix and suffix=[eos, src_lang_code].
src/transformers/models/nllb/tokenization_nllb.py:415:        if self.legacy_behaviour:
src/transformers/models/nllb/tokenization_nllb.py:424:        - In legacy mode: No prefix and suffix=[eos, tgt_lang_code].
src/transformers/models/nllb/tokenization_nllb.py:428:        if self.legacy_behaviour:
src/transformers/models/camembert/tokenization_camembert.py:148:        # legacy: camemebert is a particular case were we have to make sure `"<unk>NOTUSED"` is here
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:142:        self.legacy = False
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:421:        if self.legacy or from_slow:  # no dependency on protobuf
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:427:            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:439:        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:442:        if self.legacy or len(text) == 0:
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:467:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/tokenization_utils_base.py:961:                        # for legacy purpose we default to stripping. `test_add_tokens_tokenizer` depends on this
src/transformers/tokenization_utils_base.py:976:                    # for legacy purpose we default to stripping. `False` depends on this
src/transformers/tokenization_utils_base.py:1790:                "Default chat templates are a legacy feature and will be removed in Transformers v4.43, at which "
src/transformers/tokenization_utils_base.py:2020:                    "added_tokens_file": ADDED_TOKENS_FILE,  # kept only for legacy
src/transformers/tokenization_utils_base.py:2021:                    "special_tokens_map_file": SPECIAL_TOKENS_MAP_FILE,  # kept only for legacy
src/transformers/tokenization_utils_base.py:2277:            # begin legacy: read the added_tokens_file and update kwargs with special_tokens_map if modified
src/transformers/tokenization_utils_base.py:2297:            # slow -> slow|fast, legacy: convert the `"added_tokens.json"` file to `added_tokens_decoder`.
src/transformers/tokenization_utils_base.py:2298:            # this is for legacy purpose. We don't add the tokens after init for efficiency.
src/transformers/tokenization_utils_base.py:2329:            # end legacy
src/transformers/tokenization_utils_base.py:2386:        legacy_format: Optional[bool] = None,
src/transformers/tokenization_utils_base.py:2403:            legacy_format (`bool`, *optional*):
src/transformers/tokenization_utils_base.py:2405:                format as well as in legacy format if it exists, i.e. with tokenizer specific vocabulary and a separate
src/transformers/tokenization_utils_base.py:2412:                If `True`, will save the tokenizer in legacy format. If the "slow" tokenizer doesn't exits, a value
src/transformers/tokenization_utils_base.py:2535:            legacy_format=legacy_format,
src/transformers/tokenization_utils_base.py:2554:        legacy_format: Optional[bool] = None,
src/transformers/tokenization_utils_base.py:2558:        Save a tokenizer using the slow-tokenizer/legacy format: vocabulary + added tokens.
src/transformers/tokenization_utils_base.py:2563:        if legacy_format is False:
src/transformers/tokenization_utils_base.py:2565:                "Only fast tokenizers (instances of PreTrainedTokenizerFast) can be saved in non legacy format."
src/transformers/tokenization_utils_fast.py:167:        # allows converting a slow -> fast, non-legacy: if the `tokenizer.json` does not have all the added tokens
src/transformers/tokenization_utils_fast.py:650:        legacy_format: Optional[bool] = None,
src/transformers/tokenization_utils_fast.py:654:        Save a tokenizer using the slow-tokenizer/legacy format: vocabulary + added tokens as well as in a unique JSON
src/transformers/tokenization_utils_fast.py:659:        if self.slow_tokenizer_class is None and legacy_format is True:
src/transformers/tokenization_utils_fast.py:661:                "Your tokenizer does not have a legacy version defined and therefore cannot register this version. You"

~~~

#### 3. bash

~~~
cd /testbed && cat tests/models/llama/test_tokenization_llama.py; git log --oneline -8 -- src/transformers/models/llama/tokenization_llama.py; grep -rn "add_prefix_space\|spaces_between_special" tests --include=*.py | head -60; ls ~/.cache/huggingface/hub 2>/dev/null; find / -name "*.model" -not -path "/proc/*" 2>/dev/null | head -30; python -c 'import transformers,tokenizers,sentencepiece; print(transformers.__file__, tokenizers.__version__, sentencepiece.__version__)'
~~~

**Result 3**

~~~
exit code 0, 6.1s
# coding=utf-8
# Copyright 2023 The HuggingFace Team. All rights reserved.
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
import pickle
import shutil
import tempfile
import unittest

from datasets import load_dataset

from transformers import (
    SPIECE_UNDERLINE,
    AddedToken,
    LlamaTokenizer,
    LlamaTokenizerFast,
    is_torch_available,
)
from transformers.convert_slow_tokenizer import convert_slow_tokenizer
from transformers.testing_utils import (
    get_tests_dir,
    nested_simplify,
    require_jinja,
    require_sentencepiece,
    require_tokenizers,
    require_torch,
    slow,
)

from ...test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece.model")


if is_torch_available():
    pass


@require_sentencepiece
@require_tokenizers
class LlamaTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    from_pretrained_id = ["hf-internal-testing/llama-tokenizer", "meta-llama/Llama-2-7b-hf"]
    tokenizer_class = LlamaTokenizer
    rust_tokenizer_class = LlamaTokenizerFast

    test_rust_tokenizer = False
    test_sentencepiece = True
    from_pretrained_kwargs = {}

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = LlamaTokenizer(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.pad_token = tokenizer.eos_token
        tokenizer.save_pretrained(self.tmpdirname)

    def get_tokenizers(self, **kwargs):
        kwargs.update({"pad_token": "<PAD>"})
        return super().get_tokenizers(**kwargs)

    def test_full_tokenizer(self):
        tokenizer = LlamaTokenizer(SAMPLE_VOCAB, keep_accents=True)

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
            [8, 21, 84, 55, 24, 19, 7, 0, 602, 347, 347, 347, 3, 12, 66, 46, 72, 80, 6, 0, 4],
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

    @unittest.skip("Let's wait for the fast tokenizer!")
    def test_save_pretrained(self):
        self.tokenizers_list += (self.rust_tokenizer_class, "hf-internal-testing/llama-tokenizer", {})
        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
                tokenizer_p = self.tokenizer_class.from_pretrained(pretrained_name, **kwargs)

                tmpdirname2 = tempfile.mkdtemp()

                tokenizer_r_files = tokenizer_r.save_pretrained(tmpdirname2)
                tokenizer_p_files = tokenizer_p.save_pretrained(tmpdirname2)

                # Checks it save with the same files + the tokenizer.json file for the fast one
                self.assertTrue(any("tokenizer.json" in f for f in tokenizer_r_files))
                tokenizer_r_files = tuple(f for f in tokenizer_r_files if "tokenizer.json" not in f)
                self.assertSequenceEqual(tokenizer_r_files, tokenizer_p_files)

                # Checks everything loads correctly in the same way
                tokenizer_rp = tokenizer_r.from_pretrained(tmpdirname2)
                tokenizer_pp = tokenizer_p.from_pretrained(tmpdirname2)

                # Check special tokens are set accordingly on Rust and Python
                for key in tokenizer_pp.special_tokens_map:
                    self.assertTrue(hasattr(tokenizer_rp, key))

                shutil.rmtree(tmpdirname2)

                # Save tokenizer rust, legacy_format=True
                tmpdirname2 = tempfile.mkdtemp()

                tokenizer_r_files = tokenizer_r.save_pretrained(tmpdirname2, legacy_format=True)
...[31906 characters omitted]...
he last token should be 100
        self.assertEqual(input_ids[-1], sp_encode[-1])
        tokens = self.tokenizer.tokenize("<s>I")
        self.assertEqual(tokens, ["<s>", "I"])

        input_ids = self.tokenizer.encode("Hello, <s>,")
        self.assertEqual(input_ids, [156, 86, 20, 3, 1, 3])
        tokens = self.tokenizer.tokenize("Hello, <s>,")
        self.assertEqual(tokens, ["▁He", "ll", "o", ",", "<s>", ","])

    def test_special_tokens_strip(self):
        input_ids = self.tokenizer.encode(" <s> ,")
        self.assertEqual(input_ids, [1, 7, 3])
        tokens = self.tokenizer.tokenize(" <s> ,")
        # spaces are eaten by rstrip / lstrip + spm sp_model.encode("  ") = []
        self.assertEqual(tokens, ["<s>", "▁", ","])

        input_ids = self.tokenizer.encode("No <s> ▁He")
        self.assertEqual(input_ids, [284, 1, 156])
        tokens = self.tokenizer.tokenize("No <s> ▁He")
        self.assertEqual(tokens, ["▁No", "<s>", "▁He"])  # spaces are eaten by rstrip / lstrip
673440d07 update ruff version (#30932)
4b4da18f5 Refactor default chat template warnings (#30551)
e34da3ee3 [`LlamaTokenizerFast`] Refactor default llama (#28881)
0927bfd00 Deprecate default chat templates (#30346)
a2a7f7160 [ `TokenizationLlama`] fix the way we convert tokens to strings to keep leading spaces 🚨 breaking fix (#29453)
39114c038 Remove static pretrained maps from the library's internals (#29112)
7c87f3577 [`T5 and Llama Tokenizer`] remove warning (#29346)
15cfe3894 [`Core tokenization`]  `add_dummy_prefix_space` option to help with latest issues (#28010)
tests/models/code_llama/test_tokenization_code_llama.py:528:            tokenizer.encode("<REPR_END>inform", add_special_tokens=False), spaces_between_special_tokens=False
tests/models/code_llama/test_tokenization_code_llama.py:532:            tokenizer.encode("<REPR_END>inform", add_special_tokens=False), spaces_between_special_tokens=True
tests/models/code_llama/test_tokenization_code_llama.py:540:            tokenizer.encode(" <REPR_END> inform", add_special_tokens=False), spaces_between_special_tokens=False
tests/models/udop/test_tokenization_udop.py:254:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=self.space_between_special_tokens)
tests/models/udop/test_tokenization_udop.py:955:                    # add_prefix_space=False,
tests/models/udop/test_tokenization_udop.py:1910:        # due tothe former having  `spaces_between_special_tokens=True` by default
tests/models/udop/test_tokenization_udop.py:1914:        decoding = tokenizer_p.decode(ids, spaces_between_special_tokens=False)
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:151:        tokens = tokenizer.tokenize(text)  # , add_prefix_space=True)
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:265:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=self.space_between_special_tokens)
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:962:                    # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:1827:                )  # , add_prefix_space=False)
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:1983:                        # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2012:                            # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2034:                        # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2061:                            # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2081:                    # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2121:                    # add_prefix_space=False,
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py:2243:                    # add_prefix_space=False,
tests/models/t5/test_tokenization_t5.py:457:    def test_add_prefix_space(self):
tests/models/t5/test_tokenization_t5.py:463:        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=False, legacy=False)
tests/models/t5/test_tokenization_t5.py:465:            pretrained_name, add_prefix_space=False, legacy=False, from_slow=True
tests/models/t5/test_tokenization_t5.py:476:        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
tests/models/t5/test_tokenization_t5.py:477:        fast_ = self.rust_tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
tests/models/clip/test_tokenization_clip.py:134:    def test_offsets_mapping_with_different_add_prefix_space_argument(self):
tests/models/clip/test_tokenization_clip.py:135:        # Test which aims to verify that the offsets are well adapted to the argument `add_prefix_space`
tests/models/codegen/test_tokenization_codegen.py:35:    from_pretrained_kwargs = {"add_prefix_space": True}
tests/models/codegen/test_tokenization_codegen.py:93:        tokens = tokenizer.tokenize(text, add_prefix_space=True)
tests/models/codegen/test_tokenization_codegen.py:105:        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)
tests/models/codegen/test_tokenization_codegen.py:110:        tokens = tokenizer.tokenize(sequence, add_prefix_space=True)
tests/models/codegen/test_tokenization_codegen.py:115:        ids = tokenizer.encode(sequence, add_special_tokens=False, add_prefix_space=True)
tests/models/codegen/test_tokenization_codegen.py:120:        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)
tests/models/codegen/test_tokenization_codegen.py:121:        ids = tokenizer.encode(sequence, add_prefix_space=True)
tests/models/layoutxlm/test_tokenization_layoutxlm.py:301:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=self.space_between_special_tokens)
tests/models/layoutxlm/test_tokenization_layoutxlm.py:990:                    # add_prefix_space=False,
tests/models/wav2vec2/test_tokenization_wav2vec2.py:484:        expected_sent = tokenizer.decode(tokenizer(sent).input_ids, spaces_between_special_tokens=True)
tests/models/wav2vec2/test_tokenization_wav2vec2.py:490:        expected_sent = tokenizer.decode(tokenizer(sent).input_ids, spaces_between_special_tokens=True)
tests/models/clvp/test_tokenization_clvp.py:31:    from_pretrained_kwargs = {"add_prefix_space": True}
tests/models/clvp/test_tokenization_clvp.py:108:        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)
tests/models/clvp/test_tokenization_clvp.py:113:        tokens = tokenizer.tokenize(sequence, add_prefix_space=True)
tests/models/clvp/test_tokenization_clvp.py:118:        ids = tokenizer.encode(sequence, add_special_tokens=False, add_prefix_space=True)
tests/models/clvp/test_tokenization_clvp.py:123:        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)
tests/models/clvp/test_tokenization_clvp.py:124:        ids = tokenizer.encode(sequence, add_prefix_space=True)
tests/models/clvp/test_tokenization_clvp.py:271:        tokens = tokenizer.tokenize(text, add_prefix_space=False)
tests/models/cohere/test_tokenization_cohere.py:292:    def test_add_prefix_space_fast(self):
tests/models/cohere/test_tokenization_cohere.py:293:        tokenizer_w_prefix = self.get_rust_tokenizer(add_prefix_space=True)
tests/models/cohere/test_tokenization_cohere.py:294:        tokenizer_wo_prefix = self.get_rust_tokenizer(add_prefix_space=False)
tests/models/mluke/test_tokenization_mluke.py:79:            "sequence builders", add_special_tokens=True, add_prefix_space=False
tests/models/mluke/test_tokenization_mluke.py:82:            "sequence builders", "multi-sequence build", add_special_tokens=True, add_prefix_space=False
tests/models/mluke/test_tokenization_mluke.py:233:            tokenizer.decode(encoding["input_ids"], spaces_between_special_tokens=False),
tests/models/mluke/test_tokenization_mluke.py:237:            tokenizer.decode(encoding["input_ids"][1:5], spaces_between_special_tokens=False), "ISO 639-3"
tests/models/mluke/test_tokenization_mluke.py:239:        self.assertEqual(tokenizer.decode(encoding["input_ids"][17], spaces_between_special_tokens=False), "Iran")
tests/models/mluke/test_tokenization_mluke.py:241:            tokenizer.decode(encoding["input_ids"][19:25], spaces_between_special_tokens=False), "アフガニスタン"
tests/models/mluke/test_tokenization_mluke.py:244:            tokenizer.decode(encoding["input_ids"][26], spaces_between_special_tokens=False), "Afghanistan"
tests/models/mluke/test_tokenization_mluke.py:280:            tokenizer.decode(encoding["input_ids"], spaces_between_special_tokens=False),
tests/models/mluke/test_tokenization_mluke.py:284:            tokenizer.decode(encoding["input_ids"][1:5], spaces_between_special_tokens=False), "ISO 639-3"
tests/models/mluke/test_tokenization_mluke.py:286:        self.assertEqual(tokenizer.decode(encoding["input_ids"][17], spaces_between_special_tokens=False), "Iran")
tests/models/mluke/test_tokenization_mluke.py:288:            tokenizer.decode(encoding["input_ids"][20:25], spaces_between_special_tokens=False), "アフガニスタン"
tests/models/mluke/test_tokenization_mluke.py:291:            tokenizer.decode(encoding["input_ids"][26], spaces_between_special_tokens=False), "Afghanistan"
tests/models/mluke/test_tokenization_mluke.py:367:            tokenizer.decode(encoding["input_ids"], spaces_between_special_tokens=False),
tests/models/mluke/test_tokenization_mluke.py:372:            tokenizer.decode(encoding["input_ids"][1:5], spaces_between_special_tokens=False), "ISO 639-3"
/testbed/tests/fixtures/test_sentencepiece_bpe.model
/testbed/tests/fixtures/test_sentencepiece_bpe_char.model
/testbed/tests/fixtures/spiece.model
/testbed/tests/fixtures/test_sentencepiece_no_bos.model
/testbed/tests/fixtures/test_sentencepiece.model
/testbed/tests/fixtures/test_sentencepiece_with_bytefallback.model
/testbed/src/transformers/__init__.py 0.19.1 0.2.1

~~~

#### 4. bash

~~~
cd /testbed && sed -n 125,430p src/transformers/models/llama/tokenization_llama.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
            Whether or not to add an initial space to the input. This allows to treat the leading word just as any
            other word. Again, this should be set with `from_slow=True` to make sure it's taken into account.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        unk_token="<unk>",
        bos_token="<s>",
        eos_token="</s>",
        pad_token=None,
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        add_bos_token=True,
        add_eos_token=False,
        clean_up_tokenization_spaces=False,
        use_default_system_prompt=False,
        spaces_between_special_tokens=False,
        legacy=None,
        add_prefix_space=True,
        **kwargs,
    ):
        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs
        bos_token = AddedToken(bos_token, normalized=False, special=True) if isinstance(bos_token, str) else bos_token
        eos_token = AddedToken(eos_token, normalized=False, special=True) if isinstance(eos_token, str) else eos_token
        unk_token = AddedToken(unk_token, normalized=False, special=True) if isinstance(unk_token, str) else unk_token
        pad_token = AddedToken(pad_token, normalized=False, special=True) if isinstance(pad_token, str) else pad_token

        if legacy is None:
            logger.warning_once(
                f"You are using the default legacy behaviour of the {self.__class__}. This is"
                " expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you."
                " If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it"
                " means, and thoroughly read the reason why this was added as explained in"
                " https://github.com/huggingface/transformers/pull/24565"
            )
            legacy = True

        self.legacy = legacy
        self.vocab_file = vocab_file
        self.add_bos_token = add_bos_token
        self.add_eos_token = add_eos_token
        self.use_default_system_prompt = use_default_system_prompt
        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
        self.add_prefix_space = add_prefix_space

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            add_bos_token=add_bos_token,
            add_eos_token=add_eos_token,
            sp_model_kwargs=self.sp_model_kwargs,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            use_default_system_prompt=use_default_system_prompt,
            spaces_between_special_tokens=spaces_between_special_tokens,
            legacy=legacy,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

    @property
    def unk_token_length(self):
        return len(self.sp_model.encode(str(self.unk_token)))

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
    def get_spm_processor(self, from_slow=False):
        tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        if self.legacy or from_slow:  # no dependency on protobuf
            tokenizer.Load(self.vocab_file)
            return tokenizer

        with open(self.vocab_file, "rb") as f:
            sp_model = f.read()
            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
            model = model_pb2.ModelProto.FromString(sp_model)
            normalizer_spec = model_pb2.NormalizerSpec()
            normalizer_spec.add_dummy_prefix = False
            model.normalizer_spec.MergeFrom(normalizer_spec)
            sp_model = model.SerializeToString()
            tokenizer.LoadFromSerializedProto(sp_model)
        return tokenizer

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        state["sp_model_proto"] = self.sp_model.serialized_model_proto()
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.LoadFromSerializedProto(self.sp_model_proto)

    @property
    def vocab_size(self):
        """Returns vocab size"""
        return self.sp_model.get_piece_size()

    def get_vocab(self):
        """Returns vocab as a dict"""
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.tokenize
    def tokenize(self, text: "TextInput", **kwargs) -> List[str]:
        """
        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
        first token is special.
        """
        if self.legacy or len(text) == 0:
            return super().tokenize(text, **kwargs)

        text = text.replace(SPIECE_UNDERLINE, " ")
        if self.add_prefix_space:
            text = SPIECE_UNDERLINE + text

        tokens = super().tokenize(text, **kwargs)

        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
            tokens = tokens[1:]
        return tokens

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._tokenize
    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE. For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give
        `['H', 'e', 'y']` instead of `['▁He', 'y']`. Thus we always encode `f"{unk_token}text"` and strip the
        `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        tokens = self.sp_model.encode(text, out_type=str)
        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
            return tokens

        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
        return self.sp_model.piece_to_id(token)

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        token = self.sp_model.IdToPiece(index)
        return token

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        # since we manually add the prefix space, we have to remove it when decoding
        if tokens[0].startswith(SPIECE_UNDERLINE) and self.add_prefix_space:
            tokens[0] = tokens[0][1:]

        current_sub_tokens = []
        out_string = ""
        prev_is_special = False
        for i, token in enumerate(tokens):
            # make sure that special tokens are not decoded using sentencepiece model
            if token in self.all_special_tokens:
                if not prev_is_special and i != 0 and self.legacy:
                    out_string += " "
                out_string += self.sp_model.decode(current_sub_tokens) + token
                prev_is_special = True
                current_sub_tokens = []
            else:
                if prev_is_special and i == 1 and self.add_prefix_space and not token.startswith(SPIECE_UNDERLINE):
                    out_string += " "
                current_sub_tokens.append(token)
                prev_is_special = False
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string

    def save_vocabulary(self, save_directory, filename_prefix: Optional[str] = None) -> Tuple[str]:
        """
        Save the vocabulary and special tokens file to a directory.

        Args:
            save_directory (`str`):
                The directory in which to save the vocabulary.

        Returns:
            `Tuple(str)`: Paths to the files saved.
        """
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file) and os.path.isfile(self.vocab_file):
            copyfile(self.vocab_file, out_vocab_file)
        elif not os.path.isfile(self.vocab_file):
            with open(out_vocab_file, "wb") as fi:
                content_spiece_model = self.sp_model.serialized_model_proto()
                fi.write(content_spiece_model)

        return (out_vocab_file,)

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        bos_token_id = [self.bos_token_id] if self.add_bos_token else []
        eos_token_id = [self.eos_token_id] if self.add_eos_token else []

        output = bos_token_id + token_ids_0 + eos_token_id

        if token_ids_1 is not None:
            output = output + bos_token_id + token_ids_1 + eos_token_id

        return output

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

        bos_token_id = [1] if self.add_bos_token else []
        eos_token_id = [1] if self.add_eos_token else []

        if token_ids_1 is None:
            return bos_token_id + ([0] * len(token_ids_0)) + eos_token_id
        return (
            bos_token_id
            + ([0] * len(token_ids_0))
            + eos_token_id
            + bos_token_id
            + ([0] * len(token_ids_1))
            + eos_token_id
        )

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Creates a mask from the two sequences passed to be used in a sequence-pair classification task. An ALBERT
        sequence pair mask has the following format:

        ```
        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
        | first sequence    | second sequence |
        ```

        if token_ids_1 is None, only returns the first portion of the mask (0s).

        Args:
            token_ids_0 (`List[int]`):
                List of ids.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [token type IDs](../glossary#token-type-ids) according to the given sequence(s).
        """
        bos_token_id = [self.bos_token_id] if self.add_bos_token else []
        eos_token_id = [self.eos_token_id] if self.add_eos_token else []

        output = [0] * len(bos_token_id + token_ids_0 + eos_token_id)

        if token_ids_1 is not None:
            output += [1] * len(bos_token_id + token_ids_1 + eos_token_id)

        return output

    @property
    def default_chat_template(self):
        """
        LLaMA uses [INST] and [/INST] to indicate user messages, and <<SYS>> and <</SYS>> to indicate system messages.
        Assistant messages do not have special tokens, because LLaMA chat models are generally trained with strict
        user/assistant/user/assistant message ordering, and so assistant messages can be identified from the ordering
        rather than needing special tokens. The system message is partly 'embedded' in the first user message, which
        results in an unusual token ordering when it is present. This template should definitely be changed if you wish
        to fine-tune a model with more flexible role ordering!

        The output should look something like:

        <bos>[INST] B_SYS SystemPrompt E_SYS Prompt [/INST] Answer <eos><bos>[INST] Prompt [/INST] Answer <eos>
        <bos>[INST] Prompt [/INST]

        The reference for this chat template is [this code
        snippet](https://github.com/facebookresearch/llama/blob/556949fdfb72da27c2f4a40b7f0e4cf0b8153a28/llama/generation.py#L320-L362)

~~~

#### 5. bash

~~~
cd /testbed && sed -n 440,490p tests/models/t5/test_tokenization_t5.py; git show 15cfe3894 --stat; sed -n 500,650p src/transformers/convert_slow_tokenizer.py; grep -n "class .*SpmConverter\|^class\|add_prefix_space" src/transformers/convert_slow_tokenizer.py; grep -n "class LlamaConverter" -A95 src/transformers/convert_slow_tokenizer.py
~~~

**Result 5**

~~~
exit code 0, 0.2s
        with self.subTest(f"fast {edge_case} normalized = False"):
            self.assertEqual(fast_tokenizer.tokenize(hard_case), EXPECTED_SLOW)

        fast_tokenizer = T5TokenizerFast.from_pretrained("google-t5/t5-base", legacy=False, from_slow=True)
        fast_tokenizer.add_tokens(AddedToken("<new_token_test_>", rstrip=False, lstrip=False, normalized=True))

        # `normalized=True` is the default normalization scheme when adding a token. Normalize -> don't strip the space.
        # the issue now is that our slow tokenizer should NOT strip the space if we want to simulate sentencepiece token addition.

        EXPECTED_FAST = ["▁Hey", "!", "<new_token_test_>", ".", "▁How", "</s>", "He", "y", "▁", "<new_token_test_>", "!"]  # fmt: skip
        with self.subTest(f"fast {edge_case} normalized = True"):
            self.assertEqual(fast_tokenizer.tokenize(edge_case), EXPECTED_FAST)

        EXPECTED_FAST = ['▁Hey', '!', '▁', '<new_token_test_>', '.', '▁How', '</s>', '▁Hey','▁', '<new_token_test_>', '▁', '!', '▁', '.']  # fmt: skip
        with self.subTest(f"fast {edge_case} normalized = False"):
            self.assertEqual(fast_tokenizer.tokenize(hard_case), EXPECTED_FAST)

    def test_add_prefix_space(self):
        pretrained_name = "google-t5/t5-base"
        inputs = "Hey how are you doing"
        EXPECTED_WITH_SPACE = [9459, 149, 33, 25, 692, 1]
        EXPECTED_WO_SPACE = [3845, 63, 149, 33, 25, 692, 1]

        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=False, legacy=False)
        fast_ = self.rust_tokenizer_class.from_pretrained(
            pretrained_name, add_prefix_space=False, legacy=False, from_slow=True
        )
        self.assertEqual(slow_.encode(inputs), EXPECTED_WO_SPACE)
        self.assertEqual(slow_.encode(inputs), fast_.encode(inputs))
        self.assertEqual(slow_.tokenize(inputs), ["He", "y", "▁how", "▁are", "▁you", "▁doing"])
        self.assertEqual(slow_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True), inputs)
        self.assertEqual(
            slow_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True),
            fast_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True),
        )

        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
        fast_ = self.rust_tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
        self.assertEqual(slow_.encode(inputs), EXPECTED_WITH_SPACE)
        self.assertEqual(slow_.encode(inputs), fast_.encode(inputs))
        self.assertEqual(slow_.tokenize(inputs), ["▁Hey", "▁how", "▁are", "▁you", "▁doing"])
        self.assertEqual(slow_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True), inputs)
        self.assertEqual(
            slow_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),
            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),
        )


@require_sentencepiece
@require_tokenizers
class CommonSpmIntegrationTests(unittest.TestCase):
commit 15cfe38942e4012f5476e7f45dfacf26791b0ccc
Author: [author removed]
Date:   Tue Feb 20 12:50:31 2024 +0100

    [`Core tokenization`]  `add_dummy_prefix_space` option to help with latest issues (#28010)

    * add add_dummy_prefix_space option to slow

    * checking kwargs might be better. Should be there for all spm tokenizer IMO

    * nits

    * fix copies

    * more copied

    * nits

    * add prefix space

    * nit

    * nits

    * Update src/transformers/convert_slow_tokenizer.py

    * fix inti

    * revert wrong styling

    * fix

    * nits

    * style

    * updates

    * make sure we use slow tokenizer for conversion instead of looking for the decoder

    * support llama ast well

    * update llama tokenizer fast

    * nits

    * nits nits nits

    * update the doc

    * update

    * update to fix tests

    * skip unrelated tailing test

    * Update src/transformers/convert_slow_tokenizer.py

    * add proper testing

    * test decode as well

    * more testing

    * format

    * fix llama test

    * Apply suggestions from code review

 src/transformers/convert_slow_tokenizer.py         | 31 ++++++++++++----------
 .../models/llama/tokenization_llama.py             | 14 ++++++++--
 .../models/llama/tokenization_llama_fast.py        |  9 +++++++
 .../seamless_m4t/tokenization_seamless_m4t.py      | 15 +++++++++--
 .../models/siglip/tokenization_siglip.py           |  3 ---
 src/transformers/models/t5/tokenization_t5.py      | 19 ++++++++++---
 src/transformers/models/t5/tokenization_t5_fast.py | 11 ++++++++
 tests/models/llama/test_tokenization_llama.py      | 28 +++++++++++++++++++
 .../seamless_m4t/test_tokenization_seamless_m4t.py |  1 +
 tests/models/t5/test_tokenization_t5.py            | 30 +++++++++++++++++++++
 10 files changed, 136 insertions(+), 25 deletions(-)
        tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{cls}:0 $A:0 {sep}:0",
            pair=f"{cls}:0 $A:0 {sep}:0 $B:1 {sep}:1",
            special_tokens=[
                (cls, cls_token_id),
                (sep, sep_token_id),
            ],
        )
        tokenizer.decoder = decoders.WordPiece(prefix="##")

        return tokenizer


class DebertaConverter(Converter):
    def converted(self) -> Tokenizer:
        ot = self.original_tokenizer
        vocab = ot.encoder
        merges = list(ot.bpe_ranks.keys())

        tokenizer = Tokenizer(
            BPE(
                vocab=vocab,
                merges=merges,
                dropout=None,
                continuing_subword_prefix="",
                end_of_word_suffix="",
                fuse_unk=False,
            )
        )

        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
        tokenizer.deco
...[3231 characters omitted]...
placement=replacement, prepend_scheme=prepend_scheme)

    def post_processor(self):
        return None

    def decoder(self, replacement, add_prefix_space):
        prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
        return decoders.Metaspace(replacement=replacement, prepend_scheme=prepend_scheme)

    def converted(self) -> Tokenizer:
        tokenizer = self.tokenizer(self.proto)

        # Tokenizer assemble
        normalizer = self.normalizer(self.proto)
        if normalizer is not None:
            tokenizer.normalizer = normalizer

        replacement = "▁"
        add_prefix_space = True
        if hasattr(self.original_tokenizer, "add_prefix_space"):
            add_prefix_space = self.original_tokenizer.add_prefix_space

        pre_tokenizer = self.pre_tokenizer(replacement, add_prefix_space)
        if pre_tokenizer is not None:
            tokenizer.pre_tokenizer = pre_tokenizer

        tokenizer.decoder = self.decoder(replacement, add_prefix_space)
        post_processor = self.post_processor()
        if post_processor:
            tokenizer.post_processor = post_processor

        return tokenizer


class AlbertConverter(SpmConverter):
    def vocab(self, proto):
        return [
            (piece.piece, piece.score) if check_number_comma(piece.piece) else (piece.piece, piece.score - 100)
            for piece in proto.pieces
        ]
46:def _get_prepend_scheme(add_prefix_space: bool, original_tokenizer) -> str:
47:    if add_prefix_space:
56:class SentencePieceExtractor:
97:class GemmaSentencePieceExtractor(SentencePieceExtractor):
135:class Converter:
143:class BertConverter(Converter):
182:class SplinterConverter(Converter):
232:class FunnelConverter(Converter):
271:class MPNetConverter(Converter):
310:class OpenAIGPTConverter(Converter):
337:class GPT2Converter(Converter):
353:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=self.original_tokenizer.add_prefix_space)
372:class HerbertConverter(Converter):
403:class Qwen2Converter(Converter):
433:                    add_prefix_space=getattr(self.original_tokenizer, "add_prefix_space", False),
445:class RobertaConverter(Converter):
462:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
467:            add_prefix_space=ot.add_prefix_space,
474:class RoFormerConverter(Converter):
513:class DebertaConverter(Converter):
530:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
544:class SpmConverter(Converter):
609:    def pre_tokenizer(self, replacement, add_prefix_space):
610:        prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
616:    def decoder(self, replacement, add_prefix_space):
617:        prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
629:        add_prefix_space = True
630:        if hasattr(self.original_tokenizer, "add_prefix_space"):
631:            add_prefix_space = self.original_tokenizer.add_prefix_space
633:        pre_tokenizer = self.pre_tokenizer(replacement, add_prefix_space)
637:        tokenizer.decoder = self.decoder(replacement, add_prefix_space)
645:class AlbertConverter(SpmConverter):
682:class BarthezConverter(SpmConverter):
698:class CamembertConverter(SpmConverter):
727:class DebertaV2Converter(SpmConverter):
728:    def pre_tokenizer(self, replacement, add_prefix_space):
732:        prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
760:class MBartConverter(SpmConverter):
813:class MBart50Converter(SpmConverter):
840:class NllbConverter(SpmConverter):
865:class SeamlessM4TConverter(SpmConverter):
890:class XLMRobertaConverter(SpmConverter):
917:class XLNetConverter(SpmConverter):
954:class ReformerConverter(SpmConverter):
958:class RemBertConverter(SpmConverter):
990:class BertGenerationConverter(SpmConverter):
994:class PegasusConverter(SpmConverter):
1017:    def pre_tokenizer(self, replacement, add_prefix_space):
1018:        prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
1034:class T5Converter(SpmConverter):
1051:class UdopConverter(SpmConverter):
1062:class WhisperConverter(Converter):
1078:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=self.original_tokenizer.add_prefix_space)
1098:class BigBirdConverter(SpmConverter):
1110:class CLIPConverter(Converter):
1138:                pre_tokenizers.ByteLevel(add_prefix_space=False),
1147:            add_prefix_space=False,
1153:class LayoutLMv2Converter(Converter):
1192:class BlenderbotConverter(Converter):
1209:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
1221:class XGLMConverter(SpmConverter):
1248:class GemmaConvert(SpmConverter):
1278:    def pre_tokenizer(self, replacement, add_prefix_space):
1285:    def decoder(self, replacement, add_prefix_space):
1338:class LlamaConverter(SpmConverter):
1354:    def decoder(self, replacement, add_prefix_space):
1360:        if add_prefix_space:
1398:            if getattr(self.original_tokenizer, "add_prefix_space", True):
1404:    def pre_tokenizer(self, replacement, add_prefix_space):
1406:            prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
1415:class MarkupLMConverter(Converter):
1433:        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)
1478:class TikTokenConverter:
1487:        add_prefix_space=False,
1493:        self.add_prefix_space = add_prefix_space
1538:                pre_tokenizers.ByteLevel(add_prefix_space=self.add_prefix_space, use_regex=False),
1338:class LlamaConverter(SpmConverter):
1339-    handle_byte_fallback = True
1340-
1341-    def vocab(self, proto):
1342-        vocab = [
1343-            (self.original_tokenizer.convert_ids_to_tokens(0), 0.0),
1344-            (self.original_tokenizer.convert_ids_to_tokens(1), 0.0),
1345-            (self.original_tokenizer.convert_ids_to_tokens(2), 0.0),
1346-        ]
1347-        vocab += [(piece.piece, piece.score) for piece in proto.pieces[3:]]
1348-        return vocab
1349-
1350-    def unk_id(self, proto):
1351-        unk_id = 0
1352-        return unk_id
1353-
1354-    def decoder(self, replacement, add_prefix_space):
1355-        sequence = [
1356-            decoders.Replace("▁", " "),
1357-            decoders.ByteFallback(),
1358-            decoders.Fuse(),
1359-        ]
1360-        if add_prefix_space:
1361-            sequence += [decoders.Strip(content=" ", left=1)]
1362-        return decoders.Sequence(sequence)
1363-
1364-    def tokenizer(self, proto):
1365-        model_type = proto.trainer_spec.model_type
1366-        vocab_scores = self.vocab(proto)
1367-        if model_type == 1:
1368-            import tokenizers
1369-
1370-            if version.parse(tokenizers.__version__) < version.parse("0.14.0"):
1371-                tokenizer = Tokenizer(Unigram(vocab_scores, 0))
1372-            else:
1373-                tokenizer = Tokenizer(Unigram(vocab_scores, 0, byte_fallback=True))
1374-
1375-        elif model_type == 2:
1376-            _, merges = SentencePieceExtractor(self.original_tokenizer.vocab_file).extract(vocab_scores)
1377-            bpe_vocab = {word: i for i, (word, _score) in enumerate(vocab_scores)}
1378-            tokenizer = Tokenizer(
1379-                BPE(bpe_vocab, merges, unk_token=proto.trainer_spec.unk_piece, fuse_unk=True, byte_fallback=True)
1380-            )
1381-            tokenizer.add_special_tokens(
1382-                [
1383-                    AddedToken(self.original_tokenizer.convert_ids_to_tokens(0), normalized=False, special=True),
1384-                    AddedToken(self.original_tokenizer.convert_ids_to_tokens(1), normalized=False, special=True),
1385-                    AddedToken(self.original_tokenizer.convert_ids_to_tokens(2), normalized=False, special=True),
1386-                ]
1387-            )
1388-        else:
1389-            raise Exception(
1390-                "You're trying to run a `Unigram` model but you're file was trained with a different algorithm"
1391-            )
1392-
1393-        return tokenizer
1394-
1395-    def normalizer(self, proto):
1396-        if getattr(self.original_tokenizer, "legacy", True):
1397-            sequence = []
1398-            if getattr(self.original_tokenizer, "add_prefix_space", True):
1399-                sequence += [normalizers.Prepend(prepend="▁")]
1400-            sequence += [normalizers.Replace(pattern=" ", content="▁")]
1401-            return normalizers.Sequence(sequence)
1402-        return None  # non-legacy, no normalizer
1403-
1404-    def pre_tokenizer(self, replacement, add_prefix_space):
1405-        if not getattr(self.original_tokenizer, "legacy", True):  # non-legacy, we need a replace
1406-            prepend_scheme = _get_prepend_scheme(add_prefix_space, self.original_tokenizer)
1407-            return pre_tokenizers.Metaspace(replacement=replacement, prepend_scheme=prepend_scheme, split=False)
1408-        return None
1409-
1410-    def post_processor(self):
1411-        # the processor is defined in the LlamaTokenizerFast class.
1412-        return None
1413-
1414-
1415-class MarkupLMConverter(Converter):
1416-    def converted(self) -> Tokenizer:
1417-        ot = self.original_tokenizer
1418-        vocab = ot.encoder
1419-        merges = list(ot.bpe_ranks.keys())
1420-
1421-        tokenizer = Tokenizer(
1422-            BPE(
1423-                vocab=vocab,
1424-                merges=merges,
1425-                dropout=None,
1426-                continuing_subword_prefix="",
1427-                end_of_word_suffix="",
1428-                fuse_unk=False,
1429-                unk_token=self.original_tokenizer.unk_token,
1430-            )
1431-        )
1432-
1433-        tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=ot.add_prefix_space)

~~~

#### 6. bash

~~~
cd /testbed && sed -n 85,180p src/transformers/tokenization_utils_fast.py; sed -n 60,140p src/transformers/models/t5/tokenization_t5_fast.py; sed -n 140,440p src/transformers/models/t5/tokenization_t5.py
~~~

**Result 6**

~~~
exit code 0, 0.4s
    Inherits from [`~tokenization_utils_base.PreTrainedTokenizerBase`].

    Handles all the shared methods for tokenization and special tokens, as well as methods for
    downloading/caching/loading pretrained tokenizers, as well as adding tokens to the vocabulary.

    This class also contains the added tokens in a unified way on top of all tokenizers so we don't have to handle the
    specific vocabulary augmentation methods of the various underlying dictionary structures (BPE, sentencepiece...).
    """

    vocab_files_names = VOCAB_FILES_NAMES
    slow_tokenizer_class: PreTrainedTokenizer = None

    def __init__(self, *args, **kwargs):
        tokenizer_object = kwargs.pop("tokenizer_object", None)
        slow_tokenizer = kwargs.pop("__slow_tokenizer", None)
        gguf_file = kwargs.pop("gguf_file", None)
        fast_tokenizer_file = kwargs.pop("tokenizer_file", None)
        from_slow = kwargs.pop("from_slow", False)
        added_tokens_decoder = kwargs.pop("added_tokens_decoder", {})

        if from_slow and slow_tokenizer is None and self.slow_tokenizer_class is None:
            raise ValueError(
                "Cannot instantiate this tokenizer from a slow version. If it's based on sentencepiece, make sure you "
                "have sentencepiece installed."
            )

        if tokenizer_object is not None:
            fast_tokenizer = copy.deepcopy(tokenizer_object)
        elif fast_tokenizer_file is not None and not from_slow:
            # We have a serialization from tokenizers which let us directly build the backend
            fast_tokenizer = TokenizerFast.from_file(fast_tokenizer_file)
        elif slow_tokenizer is not None:
            # We need to convert a slow tokenizer to build the backend
            fast_tokenizer = convert_slow_tokenizer(slow_tokenizer)
        elif gguf_file is not None:
            # We need to convert a slow tokenizer to build the backend
            tokenizer_dict = load_gguf_checkpoint(kwargs.get("vocab_file"))["tokenizer"]
            fast_tokenizer = convert_gguf_tokenizer(tokenizer_dict)
        elif self.slow_tokenizer_class is not None:
            # We need to create and convert a slow tokenizer to build the backend
            slow_tokenizer = self.slow_tokenizer_class(*args, **kwargs)
            fast_tokenizer = convert_slow_tokenizer(slow_tokenizer)
        else:
            raise ValueError(
                "Couldn't instantiate the backend tokenizer from one of: \n"
                "(1) a `tokenizers` library serialization file, \n"
                "(2) a slow tokenizer instance to convert or \n"
                "(3) an equivalent slow tokenizer class to instantiate and convert. \n"
                "You need to have sentencepiece installed to convert a slow tokenizer to a fast one."
            )

        self._tokenizer = fast_tokenizer

        if slow_tokenizer is not None:
            kwargs.update(slow_tokenizer.init_kwargs)

        self._decode_use_source_tokenizer = False

        _truncation = self._tokenizer.truncation

        if _truncation is not None:
            self._tokenizer.enable_truncation(**_truncation)
            kwargs.setdefault("max_length", _truncation["max_length"])
            kwargs.setdefault("truncation_side", _truncation["direction"])
            kwargs.setdefault("stride", _truncation["stride"])
            kwargs.setdefault("truncation_strategy", _truncation["strategy"])
        else:
            self._tokenizer.no_truncation()

        _padding = self._tokenizer.padding
        if _padding is not None:
            self._tokenizer.enable_padding(**_padding)
            kwargs.setdefault("pad_token", _padding["pad_token"])
            kwargs.setdefault("pad_token_type_id", _padding["pad_type_id"])
            kwargs.setdefault("padding_side", _padding["direction"])
            kwargs.setdefault("max_length", _padding["length"])
            kwargs.setdefault("pad_to_multiple_of", _padding["pad_to_multiple_of"])

        # We call this after having initialized the backend tokenizer because we update it.
        super().__init__(**kwargs)

        # The following logic will be replace with a single add_tokens once a fix is pushed to tokenizers
        # allows converting a slow -> fast, non-legacy: if the `tokenizer.json` does not have all the added tokens
        # uses the information stored in `added_tokens_decoder`.
        # this is costly for fast tokenizers as we re-compute the regex again. But not all tokens are added tokens
        tokens_to_add = [
            token
            for index, token in sorted(added_tokens_decoder.items(), key=lambda x: x[0])
            if token not in self.added_tokens_decoder
        ]
        encoder = list(self.added_tokens_encoder.keys()) + [str(token) for token in tokens_to_add]
        # if some of the special tokens are strings, we check if we don't already have a token
        tokens_to_add += [
            token for token in self.all_special_tokens_extended if token not in encoder and token not in tokens_to_add
        ]
        if len(tokens_to_add) > 0:

            </Tip>

        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (`str`, *optional*, defaults to `"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        extra_ids (`int`, *optional*, defaults to 100):
            Add a number of extra ids added to the vocabulary for use as sentinels. These tokens are accessible as
            "<extra_id_{%d}>" where "{%d}" is a number between 0 and extra_ids-1. These tokens can be retrieved by
            calling get_sentinel_tokens method and token ids can be by calling get_sentinel_token_ids method
        additional_special_tokens (`List[str]`, *optional*):
            Additional special tokens used by t
...[6536 characters omitted]...
geFrom(normalizer_spec)
            sp_model = model.SerializeToString()
            tokenizer.LoadFromSerializedProto(sp_model)
        return tokenizer

    @staticmethod
    def _eventually_correct_t5_max_length(pretrained_model_name_or_path, max_model_length, init_max_model_length):
        if pretrained_model_name_or_path in T5Tokenizer.max_model_input_sizes:
            deprecated_max_model_length = T5Tokenizer.max_model_input_sizes[pretrained_model_name_or_path]
            if init_max_model_length is not None and init_max_model_length != max_model_length:
                return init_max_model_length
            elif init_max_model_length is None:
                warnings.warn(
                    "This tokenizer was incorrectly instantiated with a model max length of"
                    f" {deprecated_max_model_length} which will be corrected in Transformers v5.\nFor now, this"
                    " behavior is kept to avoid breaking backwards compatibility when padding/encoding with"
                    " `truncation is True`.\n- Be aware that you SHOULD NOT rely on"
                    f" {pretrained_model_name_or_path} automatically truncating your input to"
                    f" {deprecated_max_model_length} when padding/encoding.\n- If you want to encode/pad to sequences"
                    f" longer than {deprecated_max_model_length} you can either instantiate this tokenizer with"
                    " `model_max_length` or pass `max_length` when encoding/padding.\n- To avoid this warning, please"
                    " instantiate this tokenizer with `model_max_length` set to your preferred value.",
                    FutureWarning,
                )

        return max_model_length

    @property
    def vocab_size(self):
        return self.sp_model.get_piece_size()

    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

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

        # normal case: some special tokens
        if token_ids_1 is None:
            return ([0] * len(token_ids_0)) + [1]
        return ([0] * len(token_ids_0)) + [1] + ([0] * len(token_ids_1)) + [1]

    def get_sentinel_tokens(self):
        return list(
            set(filter(lambda x: bool(re.search(r"<extra_id_\d+>", x)) is not None, self.additional_special_tokens))
        )

    def get_sentinel_token_ids(self):
        return [self.convert_tokens_to_ids(token) for token in self.get_sentinel_tokens()]

    def _add_eos_if_not_present(self, token_ids: List[int]) -> List[int]:
        """Do not add eos again if user already added it."""
        if len(token_ids) > 0 and token_ids[-1] == self.eos_token_id:
            warnings.warn(
                f"This sequence already has {self.eos_token}. In future versions this behavior may lead to duplicated"
                " eos tokens being added."
            )
            return token_ids
        else:
            return token_ids + [self.eos_token_id]

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. T5 does not make
        use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of zeros.
        """
        eos = [self.eos_token_id]

        if token_ids_1 is None:
            return len(token_ids_0 + eos) * [0]
        return len(token_ids_0 + eos + token_ids_1 + eos) * [0]

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A sequence has the following format:

        - single sequence: `X </s>`
        - pair of sequences: `A </s> B </s>`

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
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

        # for backward compatibility
        if not hasattr(self, "sp_model_kwargs"):
            self.sp_model_kwargs = {}

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(self.vocab_file)

    def tokenize(self, text: "TextInput", **kwargs) -> List[str]:
        """
        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
        first token is special.
        """
        if self.legacy or len(text) == 0:
            return super().tokenize(text, **kwargs)

        text = text.replace(SPIECE_UNDERLINE, " ")
        if self.add_prefix_space:
            text = SPIECE_UNDERLINE + text

        tokens = super().tokenize(text, **kwargs)

        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
            tokens = tokens[1:]
        return tokens

    @property
    def unk_token_length(self):
        return len(self.sp_model.encode(str(self.unk_token)))

    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE. For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give
        `['H', 'e', 'y']` instead of `['▁He', 'y']`. Thus we always encode `f"{unk_token}text"` and strip the
        `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        tokens = self.sp_model.encode(text, out_type=str)
        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
            return tokens

        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
        return self.sp_model.piece_to_id(token)

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        token = self.sp_model.IdToPiece(index)
        return token

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        # since we manually add the prefix space, we have to remove it when decoding
        if tokens[0].startswith(SPIECE_UNDERLINE) and self.add_prefix_space:
            tokens[0] = tokens[0][1:]

        current_sub_tokens = []
        out_string = ""
        prev_is_special = False
        for token in tokens:
            # make sure that special tokens are not decoded using sentencepiece model
            if token in self.all_special_tokens:
                if not prev_is_special:
                    out_string += " "
                out_string += self.sp_model.decode(current_sub_tokens) + token
                prev_is_special = True
                current_sub_tokens = []
            else:
                current_sub_tokens.append(token)
                prev_is_special = False
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string.strip()

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )


~~~

#### 7. bash

~~~
cd /testbed && grep -rln "LlamaTokenizer\|LlamaConverter\|def _tokenize\b.*\|unk_token_length" src/transformers --include=*.py | xargs grep -ln "unk_token_length\|LlamaTokenizer\|SPIECE_UNDERLINE, \" \""; sed -n 60,330p src/transformers/models/code_llama/tokenization_code_llama.py; sed -n 60,190p src/transformers/models/code_llama/tokenization_code_llama_fast.py
~~~

**Result 7**

~~~
exit code 0, 0.5s
src/transformers/models/code_llama/tokenization_code_llama_fast.py
src/transformers/models/code_llama/__init__.py
src/transformers/models/code_llama/tokenization_code_llama.py
src/transformers/models/mbart/tokenization_mbart.py
src/transformers/models/llava_next/processing_llava_next.py
src/transformers/models/udop/tokenization_udop.py
src/transformers/models/paligemma/processing_paligemma.py
src/transformers/models/t5/tokenization_t5.py
src/transformers/models/layoutxlm/tokenization_layoutxlm.py
src/transformers/models/deprecated/open_llama/__init__.py
src/transformers/models/idefics/processing_idefics.py
src/transformers/models/gpt_neox/tokenization_gpt_neox_fast.py
src/transformers/models/clvp/tokenization_clvp.py
src/transformers/models/mluke/tokenization_mluke.py
src/transformers/models/idefics2/processing_idefics2.py
src/transformers/models/marian/tokenization_marian.py
src/transformers/models/plbart/tokenization_plbart.py
src/transformers/models/video_llava/processing_video_llava.py
src/transformers/models/mistral/convert_mistral_weights_to_hf.py
src/transformers/models/cpm/tokenization_cpm.py
src/transformers/models/nllb/tokenization_nllb.py
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py
src/transformers/models/llava/processing_llava.py
src/transformers/models/siglip/tokenization_siglip.py
src/transformers/models/ernie_m/tokenization_ernie_m.py
src/transformers/models/xlm_prophetnet/tokenization_xlm_prophetnet.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/models/gemma/tokenization_gemma.py
src/transformers/models/gemma/tokenization_gemma_fast.py
src/transformers/models/xglm/tokenization_xglm.py
src/transformers/models/persimmon/convert_persimmon_weights_to_hf.py
src/transformers/models/llama/tokenization_llama_fast.py
src/transformers/models/llama/tokenization_llama.py
src/transformers/models/llama/__init__.py
src/transformers/models/llama/convert_llama_weights_to_hf.py
src/transformers/models/instructblip/convert_instructblip_original_to_pytorch.py
src/transformers/models/fuyu/processing_fuyu.py
src/transformers/models/fuyu/convert_fuyu_model_weights_to_hf.py
src/transformers/models/bartpho/tokenization_bartpho.py
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
src/transformers/models/xlnet/tokenization_xlnet.py
src/transformers/utils/dummy_tokenizers_objects.py
src/transformers/utils/dummy_sentencepiece_objects.py
src/transformers/__init__.py
src/transformers/convert_slow_tokenizer.py
            Path to the vocabulary file.
        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        bos_token (`str`, *optional*, defaults to `"<s>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.
        eos_token (`str`, *optional*, defaults to `"</s>"`):
            The end of sequence token.

            <Tip>

            When building a sequence using special tokens, this is not the token that is used for the end of sequence.
            The token used is the `sep_token`.

            </Tip>

        prefix_token (`str`, *optional*, defaults to `"▁<PRE>"`):
            Prefix token used for infilling.
        middle_token (`str`, *optional*, defaults to `"▁<MID>"`):
            Middle token used for infilling.
        suffix_token (`str`, *optional*, defaults to `"▁<SUF>"`):
            Suffix token used for infilling.
        eot_token (`str`, *optional*, defaults to `"▁<EOT>"`):
            End of text token used for infilling.
        fill_token (`str`, *optional*, defaults to `"<FILL_ME>"`):
            The token used to split the input between the prefix and suffix.
        suffix_first (`bool`, *optional*, defaults to `False`):
            Whether the input prompt and suffix should be formatted with the suffix first.
        sp_model_kwargs (`dict`, *optional*):
            Will be passed to the `SentencePieceProcessor.__init__()` method. The [Python wrapper for
            SentencePiece](https://github.com/google/sentencepiece/tree/master/python) can be used, among other things,
            to set:

            - `enable_sampling`: Enable subword regularization.
            - `nbest_size`: Sampling parameters for unigram. Invalid for BPE-Dropout.

              - `nbest_size = {0,1}`: No sampling is performed.
              - `nbest_size > 1`: samples from the nbest_size results.
              - `nbest_size < 0`: assuming that nbest_size is infinite and samples from the all hypothesis (lattice)
                using forward-filtering-and-backward-sampling algorithm.

            - `alpha`: Smoothing parameter for unigram sampling, and dropout probability of merge operations for
              BPE-dropout.
        add_bos_token (`bool`, *optional*, defaults to `True`):
            Whether to add a beginning of sequence token at the start of sequences.
        add_eos_token (`bool`, *optional*, defaults to `False`):
            Whether to add an end of sequence token at the end of sequences.
        clean_up_tokenization_spaces (`bool`, *optional*, defaults to `False`):
            Whether or not to clean up the tokenization spaces.
        additional_special_tokens (`List[str]`, *optional*):
            Additional special tokens used by the tokenizer.
        use_default_system_prompt (`bool`, *optional*, defaults to `False`):
            Whether or not the default system prompt for Llama should be used.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        unk_token="<unk>",
        bos_token="<s>",
        eos_token="</s>",
        prefix_token="▁<PRE>",
        middle_token="▁<MID>",
        suffix_token="▁<SUF>",
        eot_token="▁<EOT>",
        fill_token="<FILL_ME>",
        suffi
...[4748 characters omitted]...
super().tokenize(prefix, **kwargs)
            if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
                tokens = tokens[1:]
            return tokens

        prefix_tokens = self._tokenize(prefix)  # prefix has an extra `SPIECE_UNDERLINE`

        if None in (self.prefix_id, self.middle_id, self.suffix_id):
            raise ValueError(
                "The input either includes a `prefix` and a `suffix` used for the infilling task,"
                f"  or can be split on the {self.fill_token} token, creating a suffix and prefix,"
                " but the model does not support `infilling`."
            )
        suffix_tokens = self._tokenize(suffix)  # make sure CodeLlama sp model does not mess up

        suffix_first = suffix_first if suffix_first is not None else self.suffix_first
        if suffix_first:
            # format as " <PRE> <SUF>{suf} <MID> {pre}"
            return [self.prefix_token, self.suffix_token] + suffix_tokens + [self.middle_token] + prefix_tokens
        else:
            # format as " <PRE> {pre} <SUF>{suf} <MID>"
            return [self.prefix_token] + prefix_tokens + [self.suffix_token] + suffix_tokens + [self.middle_token]

    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE. For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give
        `['H', 'e', 'y']` instead of `['▁He', 'y']`. Thus we always encode `f"{unk_token}text"` and strip the
        `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        tokens = self.sp_model.encode(text, out_type=str)
        if not text.startswith((SPIECE_UNDERLINE, " ")):
            return tokens
        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_token_to_id
    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
        return self.sp_model.piece_to_id(token)

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_id_to_token
    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        token = self.sp_model.IdToPiece(index)
        return token

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        # since we manually add the prefix space, we have to remove it when decoding
        if tokens[0].startswith(SPIECE_UNDERLINE):
            tokens[0] = tokens[0][1:]

        current_sub_tokens = []
        out_string = ""
        for _, token in enumerate(tokens):
            # make sure that special tokens are not decoded using sentencepiece model
            if token in self.all_special_tokens:
                out_string += self.sp_model.decode(current_sub_tokens) + token
                current_sub_tokens = []
            else:
                current_sub_tokens.append(token)
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.save_vocabulary
    def save_vocabulary(self, save_directory, filename_prefix: Optional[str] = None) -> Tuple[str]:
        """

    >>> tokenizer = CodeLlamaTokenizerFast.from_pretrained("hf-internal-testing/llama-tokenizer")
    >>> tokenizer.encode("Hello this is a test")
    [1, 15043, 445, 338, 263, 1243]
    ```

    If you want to change the `bos_token` or the `eos_token`, make sure to specify them when initializing the model, or
    call `tokenizer.update_post_processor()` to make sure that the post-processing is correctly done (otherwise the
    values of the first token and final token of an encoded sequence will not be correct). For more details, checkout
    [post-processors] (https://huggingface.co/docs/tokenizers/api/post-processors) documentation.


    This tokenizer inherits from [`PreTrainedTokenizerFast`] which contains most of the main methods. Users should
    refer to this superclass for more information regarding those methods. The default configuration match that of
    [meta-llama/CodeLlama-7b-Instruct-hf](https://huggingface.co/meta-llama/CodeLlama-7b-Instruct-hf/blob/main/tokenizer_config.json)
    which supports prompt infilling.

    Args:
        vocab_file (`str`, *optional*):
            [SentencePiece](https://github.com/google/sentencepiece) file (generally has a .model extension) that
            contains the vocabulary necessary to instantiate a tokenizer.
        tokenizer_file (`str`, *optional*):
            [tokenizers](https://github.com/huggingface/tokenizers) file (generally has a .json extension) that
            contains everything needed to load the tokenizer.
        clean_up_tokenization_spaces (`str`, *optional*, defaults to `False`):
            Wether to cleanup spaces after decoding, cleanup consists in removing potential artifacts like extra
            spaces.
        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        bos_token (`str`, *optional*, defaults to `"<s>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.
        eos_token (`str`, *optional*, defaults to `"</s>"`):
            The end of sequence token.
        prefix_token (`str`, *optional*, defaults to `"▁<PRE>"`):
            Prefix token used for infilling.
        middle_token (`str`, *optional*, defaults to `"▁<MID>"`):
            Middle token used for infilling.
        suffix_token (`str`, *optional*, defaults to `"▁<SUF>"`):
            Suffix token used for infilling.
        eot_token (`str`, *optional*, defaults to `"▁<EOT>"`):
            End of text token used for infilling.
        fill_token (`str`, *optional*, defaults to `"<FILL_ME>"`):
            The token used to split the input between the prefix and suffix.
        additional_special_tokens (`List[str]`, *optional*):
            Additional special tokens used by the tokenizer.
        add_bos_token (`bool`, *optional*, defaults to `True`):
            Whether to add a beginning of sequence token at the start of sequences.
        add_eos_token (`bool`, *optional*, defaults to `False`):
            Whether to add an end of sequence token at the end of sequences.
        use_default_system_prompt (`bool`, *optional*, defaults to `False`):
            Whether or not the default system prompt for Llama should be used.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    slow_tokenizer_class = CodeLlamaTokenizer
    padding_side = "left"
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        clean_up_tokenization_spaces=False,
        unk_token="<unk>",
        bos_token="<s>",
        eos_token="</s>",
        prefix_token="▁<PRE>",
        middle_token="▁<MID>",
        suffix_token="▁<SUF>",
        eot_token="▁<EOT>",
        fill_token="<FILL_ME>",
        additional_special_tokens=None,
        add_bos_token=True,
        add_eos_token=False,
        use_default_system_prompt=False,
        **kwargs,
    ):
        # mark tokens special to skip them
        additional_special_tokens = additional_special_tokens or []
        for token in [prefix_token, middle_token, suffix_token, eot_token]:
            additional_special_tokens += [token] if token is not None else []
        self.use_default_system_prompt = use_default_system_prompt

        super().__init__(
            vocab_file=vocab_file,
            tokenizer_file=tokenizer_file,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            additional_special_tokens=additional_special_tokens,
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            add_bos_token=add_bos_token,
            add_eos_token=add_eos_token,
            prefix_token=prefix_token,
            middle_token=middle_token,
            suffix_token=suffix_token,
            eot_token=eot_token,
            fill_token=fill_token,
            use_default_system_prompt=use_default_system_prompt,
            **kwargs,
        )
        self._add_bos_token = add_bos_token
        self._add_eos_token = add_eos_token
        self.update_post_processor()

        self.vocab_file = vocab_file

        self._prefix_token = prefix_token
        self._middle_token = middle_token
        self._suffix_token = suffix_token
        self._eot_token = eot_token
        self.fill_token = fill_token

    @property
    def can_save_slow_tokenizer(self) -> bool:
        return os.path.isfile(self.vocab_file) if self.vocab_file else False

    # Copied from transformers.models.llama.tokenization_llama_fast.LlamaTokenizerFast.update_post_processor
    def update_post_processor(self):
        """
        Updates the underlying post processor with the current `bos_token` and `eos_token`.
        """
        bos = self.bos_token
        bos_token_id = self.bos_token_id
        if bos is None and self.add_bos_token:
            raise ValueError("add_bos_token = True but bos_token = None")

        eos = self.eos_token
        eos_token_id = self.eos_token_id
        if eos is None and self.add_eos_token:

~~~

#### 8. bash

~~~
cd /testbed && sed -n 30,330p src/transformers/models/gemma/tokenization_gemma.py; sed -n 60,140p src/transformers/models/gemma/tokenization_gemma_fast.py; sed -n 100,200p src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py; sed -n 410,520p src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
~~~

**Result 8**

~~~
exit code 0, 0.3s

logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "tokenizer.model"}

SPIECE_UNDERLINE = "▁"


class GemmaTokenizer(PreTrainedTokenizer):
    """
    Construct a Gemma tokenizer. Based on byte-level Byte-Pair-Encoding. The default padding token is unset as there is
    no padding token in the original model.

    Args:
        vocab_file (`str`):
            Path to the vocabulary file.
        unk_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        bos_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<bos>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.
        eos_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<eos>"`):
            The end of sequence token.
        pad_token (`str` or `tokenizers.AddedToken`, *optional*, defaults to `"<pad>"`):
            A special token used to make arrays of tokens the same size for batching purpose. Will then be ignored by
            attention mechanisms or loss computation.
        sp_model_kwargs (`Dict[str, Any]`, `Optional`, *optional*):
            Will be passed to the `SentencePieceProcessor.__init__()` method. The [Python wrapper for
            SentencePiece](https://github.com/google/sentencepiece/tree/master/python) can be used, among other things,
            to set:

            - `enable_sampling`: Enable subword regularization.
            - `nbest_size`: Sampling parameters for unigram. Invalid for BPE-Dropout.

              - `nbest_size = {0,1}`: No sampling is performed.
              - `nbest_size > 1`: samples from the nbest_size results.
              - `nbest_size < 0`: assuming that nbest_size is infinite and samples from the all hypothesis (lattice)
                using forward-filtering-and-backward-sampling algorithm.

            - `alpha`: Smoothing parameter for unigram sampling, and dropout probability of merge operations for
              BPE-dropout.

        add_bos_token (`bool`, *optional*, defaults to `True`):
            Whether or not to add an `bos_token` at the start of sequences.
        add_eos_token (`bool`, *optional*, defaults to `False`):
            Whether or not to add an `eos_token` at the end of sequences.
        clean_up_tokenization_spaces (`bool`, *optional*, defaults to `False`):
            Whether or not to cleanup spaces after decoding, cleanup consists in removing potential artifacts like
            extra spaces.
        use_default_system_prompt (`bool`, *optional*, defaults to `False`):
            Whether or not the default system prompt for Gemma should be used.
        spaces_between_special_tokens (`bool`, *optional*, defaults to `False`):
            Whether or not to add spaces between special tokens.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        unk_token="<unk>",
        bos_token="<bos>",
        eos_token="<eos>",
        pad_token="<pad>",
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        add_bos_token=True,
        add_eos_token=False,
        clean_up_tokenization_spaces=False,
        use_default_system_prompt=False,
        spaces_between_special_tokens=False,
        **kwargs,
    ):
        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs
        bos_token = AddedToken(bos_token, normalized=False, special=True) if isinstance(bos_token, str) else bos_token
        eos_token = AddedToken(eos_token, normalized=False, special=True) if isinstance(eos_token, str) else eos_token
        unk_token = AddedToken(unk_token, normalized=False, special=True) if isinstance(unk_token, str) else unk_token
        pad_token = AddedToken(pad_token, normalized=False, special=True) if isinstance(pad_token, str) else pad_token

        self.vocab_file = vocab_file
        self.add_bos_token = add_bos_token
        self.add_eos_token = add_eos_token
        self.use_default_system_prompt = use_default_system_prompt

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(vocab_file)

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            add_bos_token=add_bos_token,
            add_eos_token=add_eos_token,
            sp_model_kwargs=self.sp_model_kwargs,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            use_default_system_prompt=use_default_system_prompt,
            spaces_between_special_tokens=spaces_between_special_tokens,
            **kwargs,
        )

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.__getstate__
    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        state["sp_model_proto"] = self.sp_model.serialized_model_proto()
        return state

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.__setstate__
    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.LoadFromSerializedProto(self.sp_model_proto)

    @property
    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.vocab_size
    def vocab_size(self):
        """Returns vocab size"""
        return self.sp_model.get_piece_size()

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.get_vocab
    def get_vocab(self):
        """Returns vocab as a dict"""
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab
...[10415 characters omitted]...
id
        if eos is None and self.add_eos_token:
            raise ValueError("add_eos_token = True but eos_token = None")

        single = f"{(bos+':0 ') if self.add_bos_token else ''}$A:0{(' '+eos+':0') if self.add_eos_token else ''}"
        pair = f"{single}{(' '+bos+':1') if self.add_bos_token else ''} $B:1{(' '+eos+':1') if self.add_eos_token else ''}"
            The token used for padding, for example when batching sequences of different lengths.
        tokenizer_file (`str`, *optional*):
            The path to a tokenizer file to use instead of the vocab file.
        src_lang (`str`, *optional*, defaults to `"eng"`):
            The language to use as source language for translation.
        tgt_lang (`str`, *optional*, defaults to `"fra"`):
            The language to use as target language for translation.
        sp_model_kwargs (`Dict[str, Any]`, *optional*):
            Additional keyword arguments to pass to the model initialization.
        additional_special_tokens (tuple or list of `str` or `tokenizers.AddedToken`, *optional*):
            A tuple or a list of additional special tokens. Can be used to specify the list of languages that will be
            supported by the tokenizer.
        add_prefix_space (`bool`, *optional*, defaults to `True`):
            Whether or not to add an initial space to the input. This allows to treat the leading word just as any
            other word.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    prefix_tokens: List[int] = []
    suffix_tokens: List[int] = []

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        sep_token="</s>",
        cls_token="<s>",
        unk_token="<unk>",
        pad_token="<pad>",
        tokenizer_file=None,
        src_lang="eng",
        tgt_lang="fra",
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        additional_special_tokens=None,
        add_prefix_space=True,
        **kwargs,
    ):
        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs
        # Add this unused argument to keep some important Copied from statements
        self.legacy = False
        self.vocab_file = vocab_file

        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))

        # Vocab    |    0    |    1    |   2    |    3    |  4   |  5   |  6   |   7  |   8  |  9
        # -------- | ------- | ------- | ------ | ------- | ---- | ---- | ---- | ---- | ---- | ----
        # spm  | '<unk>'   | '<s>' | '</s>' | 'an' | 'en' | '_d' | 'er' | 'in' | '_s' | '_a'
        # fairseq  | '<pad>'   | '<unk>' | '<s>' | '</s>' | 'an' | 'en' | '▁d' | 'er' | 'in' | '▁s'

        # Mimic fairseq token-to-id alignment for the first 4 token
        self._added_tokens_decoder = {
            0: AddedToken(pad_token, special=True) if isinstance(pad_token, str) else pad_token,
            1: AddedToken(unk_token, special=True) if isinstance(unk_token, str) else unk_token,
            2: AddedToken(bos_token, special=True) if isinstance(bos_token, str) else bos_token,
            3: AddedToken(eos_token, special=True) if isinstance(eos_token, str) else eos_token,
        }

        # The first "real" token "an" has position 4 in the original fairseq vocab and position 3 in the spm vocab
        self.fairseq_offset = 1

        self.sp_model_size = len(self.sp_model)

        self._src_lang = f"__{src_lang}__" if "__" not in src_lang else src_lang
        self._tgt_lang = f"__{tgt_lang}__" if "__" not in tgt_lang else tgt_lang
        self.add_prefix_space = add_prefix_space

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            tokenizer_file=tokenizer_file,
            src_lang=src_lang,
            tgt_lang=tgt_lang,
            additional_special_tokens=additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

        self.set_src_lang_special_tokens(self._src_lang)
        self.set_tgt_lang_special_tokens(self._tgt_lang)

    # Copied from transformers.models.nllb.tokenization_nllb.NllbTokenizer.__getstate__
    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        state["sp_model_proto"] = self.sp_model.serialized_model_proto()
        return state

    # Copied from transformers.models.nllb.tokenization_nllb.NllbTokenizer.__setstate__
    def __setstate__(self, d):
        self.__dict__ = d

        # for backward compatibility
        if not hasattr(self, "sp_model_kwargs"):
        }
        vocab.update(self.added_tokens_encoder)
        return vocab

    @property
    def unk_token_length(self):
        return len(self.sp_model.encode(str(self.unk_token)))

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
    def get_spm_processor(self, from_slow=False):
        tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        if self.legacy or from_slow:  # no dependency on protobuf
            tokenizer.Load(self.vocab_file)
            return tokenizer

        with open(self.vocab_file, "rb") as f:
            sp_model = f.read()
            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
            model = model_pb2.ModelProto.FromString(sp_model)
            normalizer_spec = model_pb2.NormalizerSpec()
            normalizer_spec.add_dummy_prefix = False
            model.normalizer_spec.MergeFrom(normalizer_spec)
            sp_model = model.SerializeToString()
            tokenizer.LoadFromSerializedProto(sp_model)
        return tokenizer

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.tokenize
    def tokenize(self, text: "TextInput", **kwargs) -> List[str]:
        """
        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
        first token is special.
        """
        if self.legacy or len(text) == 0:
            return super().tokenize(text, **kwargs)

        text = text.replace(SPIECE_UNDERLINE, " ")
        if self.add_prefix_space:
            text = SPIECE_UNDERLINE + text

        tokens = super().tokenize(text, **kwargs)

        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
            tokens = tokens[1:]
        return tokens

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._tokenize
    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE. For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give
        `['H', 'e', 'y']` instead of `['▁He', 'y']`. Thus we always encode `f"{unk_token}text"` and strip the
        `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        tokens = self.sp_model.encode(text, out_type=str)
        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
            return tokens

        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
        spm_id = self.sp_model.PieceToId(token)

        # Need to return unknown token if the SP model returned 0
        return spm_id + self.fairseq_offset if spm_id else self.unk_token_id

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        return self.sp_model.IdToPiece(index - self.fairseq_offset)

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (strings for sub-words) in a single string."""
        # since we manually add the prefix space, we have to remove it when decoding
        if tokens[0].startswith(SPIECE_UNDERLINE) and self.add_prefix_space:
            tokens[0] = tokens[0][1:]

        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
        return out_string

    # Copied from transformers.models.nllb.tokenization_nllb.NllbTokenizer.save_vocabulary
    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file) and os.path.isfile(self.vocab_file):
            copyfile(self.vocab_file, out_vocab_file)
        elif not os.path.isfile(self.vocab_file):
            with open(out_vocab_file, "wb") as fi:
                content_spiece_model = self.sp_model.serialized_model_proto()
                fi.write(content_spiece_model)

        return (out_vocab_file,)

    # Copied from transformers.models.nllb.tokenization_nllb.NllbTokenizer.prepare_seq2seq_batch with eng_Latn->eng, fra_Latn->fra
    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        src_lang: str = "eng",
        tgt_texts: Optional[List[str]] = None,
        tgt_lang: str = "fra",
        **kwargs,

~~~

#### 9. bash

~~~
cd /testbed && sed -n 80,150p src/transformers/models/t5/tokenization_t5_fast.py; sed -n 112,222p src/transformers/models/t5/tokenization_t5.py; sed -n 40,56p src/transformers/convert_slow_tokenizer.py
~~~

**Result 9**

~~~
exit code 0, 0.2s
    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]
    slow_tokenizer_class = T5Tokenizer

    prefix_tokens: List[int] = []

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        extra_ids=100,
        additional_special_tokens=None,
        add_prefix_space=None,
        **kwargs,
    ):
        # Add extra_ids to the special token list
        if additional_special_tokens is not None:
            extra_tokens = [x for x in additional_special_tokens if "<extra_id_" in str(x)]
            if len(extra_tokens) < 1:
                additional_special_tokens += [f"<extra_id_{i}>" for i in range(extra_ids)]
            elif extra_ids > 0 and extra_ids != len(extra_tokens):
                raise ValueError(
                    f"Both extra_ids ({extra_ids}) and additional_special_tokens ({additional_special_tokens}) are"
                    " provided to T5Tokenizer. In this case the additional_special_tokens must include the extra_ids"
                    " tokens"
                )
        else:
            extra_tokens = [f"<extra_id_{i}>" for i in range(extra_ids)]
            additional_special_tokens = extra_tokens

        if add_prefix_space is not None:
            logger.warning_once(
                "You set `add_prefix_space`. The tokenizer needs to be converted from the slow tokenizers"
            )
            kwargs["from_slow"] = True

        super().__init__(
            vocab_file,
            tokenizer_file=tokenizer_file,
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            extra_ids=extra_ids,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        self.vocab_file = vocab_file
        self._extra_ids = extra_ids

    @property
    def can_save_slow_tokenizer(self) -> bool:
        return os.path.isfile(self.vocab_file) if self.vocab_file else False

    @staticmethod
    def _eventually_correct_t5_max_length(pretrained_model_name_or_path, max_model_length, init_max_model_length):
        if pretrained_model_name_or_path in T5TokenizerFast.max_model_input_sizes:
            deprecated_max_model_length = T5TokenizerFast.max_model_input_sizes[pretrained_model_name_or_path]
            if init_max_model_length is not None and init_max_model_length != max_model_length:
                return init_max_model_length
            elif init_max_model_length is None:
                warnings.warn(
                    "This tokenizer was incorrectly instantiated with a model max length of"
                    f" {deprecated_max_model_length} which will be corrected in Transformers v5.\nFor now, this"
                    " behavior is kept to avoid breaking backwards compatibility when padding/encoding with"
                    " `truncation is True`.\n- Be aware that you SHOULD NOT rely on"
                    f" {pretrained_model_name_or_path} automatically truncating your input to"
                    f" {deprecated_max_model_length} when padding/encoding.\n- If you want to encode/pad to sequences"
            [8774, 32099, 5, 1]
            ```
            Checkout the [pull request](https://github.com/huggingface/transformers/pull/24565) for more details.
        add_prefix_space (`bool`, *optional*, defaults to `False`):
            Whether or not to add an initial space to the input. This allows to treat the leading word just as any
            other word.

    Attributes:
        sp_model (`SentencePieceProcessor`):
            The *SentencePiece* processor that is used for every conversion (string, tokens and IDs).
    """

    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        extra_ids=100,
        additional_special_tokens=None,
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        legacy=None,
        add_prefix_space=True,
        **kwargs,
    ) -> None:
        pad_token = AddedToken(pad_token, special=True) if isinstance(pad_token, str) else pad_token
        unk_token = AddedToken(unk_token, special=True) if isinstance(unk_token, str) else unk_token
        eos_token = AddedToken(eos_token, special=True) if isinstance(eos_token, str) else eos_token

        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs

        self.vocab_file = vocab_file
        self._extra_ids = extra_ids

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(vocab_file)

        if additional_special_tokens is not None:
            extra_tokens = [x for x in additional_special_tokens if "<extra_id_" in str(x)]
            if len(extra_tokens) < 1:
                additional_special_tokens += [f"<extra_id_{i}>" for i in range(extra_ids)]
            elif extra_ids > 0 and extra_ids != len(extra_tokens):
                raise ValueError(
                    f"Both extra_ids ({extra_ids}) and additional_special_tokens ({additional_special_tokens}) are"
                    " provided to T5Tokenizer. In this case the additional_special_tokens must include the extra_ids"
                    " tokens"
                )
        else:
            extra_tokens = [f"<extra_id_{i}>" for i in range(extra_ids)]
            additional_special_tokens = extra_tokens

        # for legacy purpose, we keep this. Will be removed and tests updated. (when `added_tokens_decoder` is not passed as kwargs)
        self._added_tokens_decoder = {}
        for i in range(len(extra_tokens)):
            self._added_tokens_decoder[len(self.sp_model) - 1 + extra_ids - i] = AddedToken(
                f"<extra_id_{i}>", single_word=False, lstrip=True, rstrip=True, special=True, normalized=False
            )

        if legacy is None:
            logger.warning_once(
                f"You are using the default legacy behaviour of the {self.__class__}. This is"
                " expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you."
                " If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it"
                " means, and thoroughly read the reason why this was added as explained in"
                " https://github.com/huggingface/transformers/pull/24565"
            )
            legacy = True

        self.legacy = legacy
        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
        self.vocab_file = vocab_file
        self._extra_ids = extra_ids
        self.add_prefix_space = add_prefix_space

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            extra_ids=extra_ids,
            additional_special_tokens=additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            legacy=legacy,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
    def get_spm_processor(self, from_slow=False):
        tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        if self.legacy or from_slow:  # no dependency on protobuf
            tokenizer.Load(self.vocab_file)
            return tokenizer

        with open(self.vocab_file, "rb") as f:
            sp_model = f.read()
            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
            model = model_pb2.ModelProto.FromString(sp_model)
            normalizer_spec = model_pb2.NormalizerSpec()
            normalizer_spec.add_dummy_prefix = False
            model.normalizer_spec.MergeFrom(normalizer_spec)
            sp_model = model.SerializeToString()
            tokenizer.LoadFromSerializedProto(sp_model)
        return tokenizer

    @staticmethod
    def _eventually_correct_t5_max_length(pretrained_model_name_or_path, max_model_length, init_max_model_length):
        if pretrained_model_name_or_path in T5Tokenizer.max_model_input_sizes:
            deprecated_max_model_length = T5Tokenizer.max_model_input_sizes[pretrained_model_name_or_path]
            from transformers.utils import sentencepiece_model_pb2_new as sentencepiece_model_pb2
        return sentencepiece_model_pb2
    else:
        raise ImportError(PROTOBUF_IMPORT_ERROR.format(error_message))


def _get_prepend_scheme(add_prefix_space: bool, original_tokenizer) -> str:
    if add_prefix_space:
        prepend_scheme = "always"
        if not getattr(original_tokenizer, "legacy", True):
            prepend_scheme = "first"
    else:
        prepend_scheme = "never"
    return prepend_scheme


class SentencePieceExtractor:

~~~

#### 10. bash

~~~
cd /testbed && sed -n 2190,2380p src/transformers/tokenization_utils_base.py; sed -n 205,235p src/transformers/tokenization_utils_fast.py
~~~

**Result 10**

~~~
exit code 0, 0.2s
                init_kwargs["custom_pipelines"] = add_model_info_to_custom_pipelines(
                    init_kwargs["custom_pipelines"], pretrained_model_name_or_path
                )

        if config_tokenizer_class is None:
            # Matt: This entire block is only used to decide if the tokenizer class matches the class in the repo.
            #       If not, it raises a warning, but otherwise continues. Since we mostly load tokenizers with
            #       AutoTokenizer these days, it seems like a lot of work (and a source of bugs) for little gain.
            #       Maybe we can just remove this entirely?
            from .models.auto.configuration_auto import AutoConfig  # tests_ignore

            # Second attempt. If we have not yet found tokenizer_class, let's try to use the config.
            try:
                config = AutoConfig.from_pretrained(
                    pretrained_model_name_or_path,
                    token=token,
                    cache_dir=cache_dir,
                    local_files_only=local_files_only,
                    trust_remote_code=trust_remote_code,
                    _commit_hash=_commit_hash,
                )
                config_tokenizer_class = config.tokenizer_class
            except (OSError, ValueError, KeyError):
                # skip if an error occurred.
                config = None
            if config_tokenizer_class is None:
                # Third attempt. If we have not yet found the original type of the tokenizer,
                # we are loading we see if we can infer it from the type of the configuration file
                from .models.auto.tokenization_auto import TOKENIZER_MAPPING_NAMES  # tests_ignore

                if hasattr(config, "model_type"):
                    model_type = config.model_type
                else:
                    # Fallback: use pattern matching on the string.
                    model_type = None
                    for pattern in TOKENIZER_MAPPING_NAMES.keys():
                        if pattern in str(pretrained_model_name_or_path):
                            model_type = pattern
                            break

                if model_type is not None:
                    config_tokenizer_class, config_tokenizer_class_fast = TOKENIZER_MAPPING_NAMES.get(
                        model_type, (None, None)
                    )
                    if config_tokenizer_class is None:
                        config_tokenizer_class = config_tokenizer_class_fast

        if config_tokenizer_class is not None:
            if cls.__name__.replace("Fast", "") != config_tokenizer_class.replace("Fast", ""):
                logger.warning(
                    "The tokenizer class you load from this checkpoint is not the same type as the class this"
                    " function is called from. It may result in unexpected tokenization. \nThe tokenizer class you"
                    f" load from this checkpoint is '{config_tokenizer_class}'. \nThe class this function is called"
                    f" from is '{cls.__name__}'."
                )

        # Update with newly provided kwargs
        init_kwargs.update(kwargs)

        # Merge resolved_vocab_files arguments in init_kwargs.
        added_tokens_file = resolved_vocab_files.pop("added_tokens_file", None)
        special_tokens_map_file = resolved_vocab_files.pop("special_tokens_map_file", None)
        for args_name, file_path in resolved_vocab_files.items():
            if args_name not in init_kwargs:
                init_kwargs[args_name] = file_path
        tokenizer_file = resolved_vocab_files.pop("tokenizer_file", None)

        if slow_tokenizer is not None:
            init_kwargs["__slow_tokenizer"] = slow_tokenizer
        init_kwargs["name_or_path"] = pretrained_model_name_or_path

        #### Handle tokenizer serialization of added and special tokens
        added_tokens_decoder: Dict[int, AddedToken] = {}
        added_tokens_map: Dict[str, AddedToken] = {}
        # if we have info on the slow added tokens
        if "added_tokens_decoder" in init_kwargs:
            for idx, token in init_kwargs["added_tokens_decoder"].items():
                if isinstance(token, dict):
                    token = AddedToken(**token)
                if isinstance(token, AddedToken):
                    added_tokens_decoder[int(idx)] = token
                    added_tokens_map[str(token)] = token
                else:
                    raise ValueError(
                        f"Found a {token.__class__} in the saved `added_tokens_decoder`, should be a dictionary or an AddedToken instance"
                    )
        else:
            # begin legacy: read the added_tokens_file and update kwargs with special_tokens_map if modified
            if special_tokens_map_file is not None:
                with open(special_tokens_map_file, encoding="utf-8") as special_tokens_map_handle:
                    special_tokens_map = json.load(special_tokens_map_handle)
                    for key, value in special_tokens_map.items():
                        if key in kwargs and kwargs[key]:
                            # This value has already been redefined by the kwargs
                            # We keep this new value and ignore the one stored in the special_tokens_map_file
                            continue
                        if isinstance(value, dict):
                            value = AddedToken(**value, special=True)
                        elif key == "additional_special_tokens" and isinstance(value, list):
                            additional_special_tokens = init_kwargs.pop("additional_special_tokens", []) or []
                            for token in value:
                                token = AddedToken(**token, special=True) if isinstance(token, dict) else token
                                if token not in additional_special_tokens:
                                    additional_special_tokens.append(token)
                            value = additional_special_tokens
                        init_kwargs[key] = value

            # slow -> slow|fast, legacy: convert the `"added_tokens.json"` file to `added_tokens_decoder`.
            # this is for legacy purpose. We don't add the tokens after init for efficiency.
            if added_tokens_file is not None:
                special_tokens = []
                for key in cls.SPECIAL_TOKENS_ATTRIBUTES & init_kwargs.keys():
                    if init_kwargs[key] is not None:
                        if key == "additional_special_tokens":
                            special_tokens += [str(token) for token in init_kwargs[key]]
                        else:
                            special_tokens.append(str(init_kwargs[key]))

                with open(added_tokens_file, encoding="utf-8") as added_tokens_handle:
                    added_tok_encoder = json.load(added_tokens_handle)
                for str_token, index in added_tok_encoder.items():
                    # if index not in added_tokens_decoder and str_token not in added_tokens_map:
                    special = str_token in special_tokens
                    added_tokens_decoder[index] = AddedToken(
                        str_token, rstrip=False, lstrip=False, normalized=not special, special=special
                    )
                    added_tokens_map[str(token)] = added_tokens_decoder[index]

            # allows converting a fast -> slow: add the `tokenizer.json`'s `"added_tokens"` to the slow tokenizer
            # if `tokenizer_config.json` is `None`
            if tokenizer_file is not None:
                # This is for slow so can be done before
                with open(tokenizer_file, encoding="utf-8") as tokenizer_file_handle:
                    tokenizer_file_handle = json.load(tokenizer_file_handle)
                    added_tokens = tokenizer_file_handle.pop("added_tokens")
                for serialized_tokens in added_tokens:
                    idx = serialized_tokens.pop("id")
                    added_tokens_decoder[idx] = AddedToken(**serialized_tokens)
                    added_tokens_map[str(added_tokens_decoder[idx])] = added_tokens_decoder[idx]
            # end legacy

        # Passing AddedTokens and not strings to the class to prevent it from casting the string to a different AddedToken
        # convert {'__type': 'AddedToken', 'content': '<ent>', 'lstrip': False, 'normalized': True, ...} to AddedTokens
        init_kwargs["added_tokens_decoder"] = added_tokens_decoder
        init_kwargs = cls.convert_added_tokens(init_kwargs, save=False)
        for key in cls.SPECIAL_TOKENS_ATTRIBUTES & init_kwargs.keys():
            if added_tokens_map != {} and init_kwargs[key] is not None:
                if key != "additional_special_tokens":
                    init_kwargs[key] = added_tokens_map.get(str(init_kwargs[key]), init_kwargs[key])

        # Instantiate the tokenizer.
        try:
            tokenizer = cls(*init_inputs, **init_kwargs)
        except OSError:
            raise OSError(
                "Unable to load vocabulary from file. "
                "Please check that the provided vocabulary is accessible and not corrupted."
            )

        if added_tokens_decoder != {} and max(list(added_tokens_decoder.keys())[-1], 0) > tokenizer.vocab_size:
            logger.warning_advice(
                "Special tokens have been added in the vocabulary, make sure the associated word embeddings are"
                " fine-tuned or trained."
            )
        return tokenizer

    @staticmethod
    def _eventually_correct_t5_max_length(pretrained_model_name_or_path, max_model_length, init_max_model_length):
        # This method should be deleted in Transformers v5
        # Its only purpose is to potentially throw a warning
        # that incorrectly defined max lengths of T5's tokenizer are used
        # which we will correct in Transformers v5.
        return max_model_length

    @classmethod
    def convert_added_tokens(cls, obj: Union[AddedToken, Any], save=False, add_type_field=True):
        if isinstance(obj, dict) and "__type" in obj and obj["__type"] == "AddedToken":
            obj.pop("__type")
            return AddedToken(**obj)
        if isinstance(obj, AddedToken) and save:
            obj = obj.__getstate__()
            if add_type_field:
                obj["__type"] = "AddedToken"
            else:
                # Don't save "special" for previous tokenizers
                obj.pop("special")
            return obj
        elif isinstance(obj, (list, tuple)):
            return [cls.convert_added_tokens(o, save=save, add_type_field=add_type_field) for o in obj]
        elif isinstance(obj, dict):
            return {k: cls.convert_added_tokens(v, save=save, add_type_field=add_type_field) for k, v in obj.items()}

    @property
    def can_save_slow_tokenizer(self) -> bool:
        """
        `bool`: Whether or not the slow tokenizer can be saved. Usually for sentencepiece based slow tokenizer, this
        can only be `True` if the original `"sentencepiece.model"` was not deleted.
        """
        return True

    @property
    def vocab_size(self) -> int:
        """
        `int`: Size of the base vocabulary (without the added tokens).
        """
        return self._tokenizer.get_vocab_size(with_added_tokens=False)

    def get_vocab(self) -> Dict[str, int]:
        return self._tokenizer.get_vocab(with_added_tokens=True)

    @property
    def vocab(self) -> Dict[str, int]:
        return self.get_vocab()

    @property
    def added_tokens_encoder(self) -> Dict[str, int]:
        """
        Returns the sorted mapping from string to index. The added tokens encoder is cached for performance
        optimisation in `self._added_tokens_encoder` for the slow tokenizers.
        """
        return {k.content: v for v, k in sorted(self.added_tokens_decoder.items(), key=lambda item: item[0])}


~~~

#### 11. bash

~~~
cd /testbed && sed -n 290,400p tests/models/llama/test_tokenization_llama.py; grep -n "    def test_\|^class" tests/models/llama/test_tokenization_llama.py; sed -n 640,760p tests/models/llama/test_tokenization_llama.py
~~~

**Result 11**

~~~
exit code 0, 0.2s
            model_name="hf-internal-testing/llama-tokenizer",
            revision="0984d03108b1a041ed679bd253b6519b7e1a4778",
            padding=False,
        )

    def test_picklable(self):
        with tempfile.NamedTemporaryFile() as f:
            shutil.copyfile(SAMPLE_VOCAB, f.name)
            tokenizer = LlamaTokenizer(f.name, keep_accents=True)
            pickled_tokenizer = pickle.dumps(tokenizer)
        pickle.loads(pickled_tokenizer)

    @unittest.skip("worker 'gw4' crashed on CI, passing locally.")
    def test_pickle_subword_regularization_tokenizer(self):
        pass

    @unittest.skip("worker 'gw4' crashed on CI, passing locally.")
    def test_subword_regularization_tokenizer(self):
        pass

    def test_add_prefix_space(self):
        pretrained_name = "hf-internal-testing/llama-tokenizer-non-normalized"
        inputs = "Hey how are you doing"
        EXPECTED_WITH_SPACE = [1, 18637, 920, 526, 366, 2599]
        EXPECTED_WO_SPACE = [1, 29950, 1032, 920, 526, 366, 2599]

        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=False, legacy=False)
        fast_ = self.rust_tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=False, legacy=False)
        self.assertEqual(slow_.encode(inputs), EXPECTED_WO_SPACE)
        self.assertEqual(slow_.encode(inputs), fast_.encode(inputs))
        self.assertEqual(slow_.tokenize(inputs), ["H", "ey", "▁how", "▁are", "▁you", "▁doing"])
        self.assertEqual(slow_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True), inputs)
        self.assertEqual(
            slow_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True),
            fast_.decode(EXPECTED_WO_SPACE, skip_special_tokens=True),
        )

        slow_ = self.tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
        fast_ = self.rust_tokenizer_class.from_pretrained(pretrained_name, add_prefix_space=True, legacy=False)
        self.assertEqual(slow_.encode(inputs), EXPECTED_WITH_SPACE)
        self.assertEqual(slow_.encode(inputs), fast_.encode(inputs))
        self.assertEqual(slow_.tokenize(inputs), ["▁Hey", "▁how", "▁are", "▁you", "▁doing"])
        self.assertEqual(slow_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True), inputs)
        self.assertEqual(
            slow_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),
            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),
        )


@require_torch
@require_sentencepiece
@require_tokenizers
class LlamaIntegrationTest(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        checkpoint_name = "hf-internal-testing/llama-tokenizer-non-normalized"
        cls.tokenizer: LlamaTokenizer = LlamaTokenizer.from_pretrained(checkpoint_name)
        cls.rust_tokenizer = LlamaTokenizerFast.from_pretrained(checkpoint_name)
        return cls

    @require_torch
    def integration_tests(self):
        inputs = self.tokenizer(
            ["The following string should be properly encoded: Hello.", "But ird and ปี   ird   ด"],
            return_tensors="pt",
        )

        self.assertEqual(
            nested_simplify(inputs),
            {
                "input_ids": [
                    [1, 450, 1494, 1347, 881, 367, 6284, 18511, 29901, 15043, 29889],
                    [1, 1205, 29871, 1823, 322, 29871, 31010, 30691, 1678, 1823, 1678, 30718],
                ],
                "attention_mask": [[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]],
            },
        )

    def test_fast_special_tokens(self):
        slow_tokenizer = self.tokenizer
        fast_tokenizer = self.rust_tokenizer
        slow = slow_tokenizer.encode("A sample test", add_special_tokens=True)
        assert slow == [1, 319, 4559, 1243]

        fast_tokenizer.add_eos_token = False
        fast = fast_tokenizer.encode("A sample test", add_special_tokens=True)
        assert fast == [1, 319, 4559, 1243]

        fast_tokenizer.add_eos_token = True
        fast = fast_tokenizer.encode("A sample test", add_special_tokens=True)
        assert fast == [1, 319, 4559, 1243, 2]

        slow_tokenizer.add_eos_token = True
        slow = slow_tokenizer.encode("A sample test", add_special_tokens=True)
        assert slow == [1, 319, 4559, 1243, 2]

        fast_tokenizer = LlamaTokenizerFast.from_pretrained(
            "hf-internal-testing/llama-tokenizer", add_eos_token=True, add_bos_token=False
        )
        fast = fast_tokenizer.encode("A sample test", add_special_tokens=True)
        assert fast == [319, 4559, 1243, 2]

        slow_tokenizer = LlamaTokenizer.from_pretrained(
            "hf-internal-testing/llama-tokenizer", add_eos_token=True, add_bos_token=False
        )
        slow = slow_tokenizer.encode("A sample test", add_special_tokens=True)
        assert slow == [319, 4559, 1243, 2]

        self.tokenizer.add_eos_token = False
        self.rust_tokenizer.add_eos_token = False

54:class LlamaTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
75:    def test_full_tokenizer(self):
148:    def test_save_pretrained(self):
214:    def test_batch_tokenization(self):
248:    def test_save_slow_from_fast_and_reload_fast(self):
251:    def test_special_tokens_initialization(self):
285:    def test_tokenizer_integration(self):
295:    def test_picklable(self):
303:    def test_pickle_subword_regularization_tokenizer(self):
307:    def test_subword_regularization_tokenizer(self):
310:    def test_add_prefix_space(self):
342:class LlamaIntegrationTest(unittest.TestCase):
368:    def test_fast_special_tokens(self):
402:    def test_conversion(self):
422:    def test_simple_encode_decode(self):
470:    def test_no_differences_showcase(self):
488:    def test_no_differences_decode(self):
498:    def test_no_differences_special_tokens(self):
511:    def test_integration_test_xnli(self):
544:    def test_special_token_special_word(self):
604:    def test_no_prefix_space(self):
661:    def test_some_edge_cases(self):
689:    def test_fast_post_processor(self):
703:    def test_tokenization_for_chat(self):
731:class CommonSpmIntegrationTests(unittest.TestCase):
743:    def test_add_dummy_prefix(self):
765:    def test_remove_extra_whitespaces(self):
799:    def test_character_after_special_token(self):
815:    def test_special_tokens_strip(self):
        # Let's make sure that if there are any spaces, we don't remove them!
        input_ids = tokenizer.encode(" <s> Hello<s> how", add_special_tokens=False)
        self.assertEqual(input_ids, [29871, 1, 15043, 1, 920])
        tokens = tokenizer.tokenize(" <s> Hello<s> how", add_special_tokens=False)
        self.assertEqual(tokens, ["▁", "<s>", "▁Hello", "<s>", "▁how"])
        decoded_tokens = tokenizer.decode(input_ids)
        self.assertEqual(decoded_tokens, " <s> Hello<s> how")

        # Let's make sure the space is preserved
        input_ids = tokenizer.encode("hello", add_special_tokens=True)
        self.assertEqual(input_ids, [1, 12199])
        tokens = tokenizer.tokenize("hello")
        self.assertEqual(tokens, ["hello"])
        decoded_tokens = tokenizer.decode(input_ids)
        self.assertEqual(decoded_tokens, "<s>hello")

        input_ids = tokenizer.encode("hello", add_special_tokens=False)
        self.assertEqual(input_ids, [12199])
        decoded_tokens = tokenizer.decode(input_ids)
        self.assertEqual(decoded_tokens, "hello")

    def test_some_edge_cases(self):
        tokenizer = LlamaTokenizer.from_pretrained("huggyllama/llama-7b", legacy=False)

        sp_tokens = tokenizer.sp_model.encode("<s>>", out_type=str)
        self.assertEqual(sp_tokens, ["<", "s", ">>"])
        tokens = tokenizer.tokenize("<s>>")
        self.assertNotEqual(sp_tokens, tokens)
        self.assertEqual(tokens, ["<s>", ">"])

        tokens = tokenizer.tokenize("")
        self.assertEqual(tokens, [])
        self.assertEqual(tokens, tokenizer.sp_model.encode("", out_type=str))

        tokens = tokenizer.tokenize(" ")
        self.assertEqual(tokens, ["▁▁"])
        # a dummy prefix space is not added by the sp_model as it was de-activated
        self.assertEqual(tokens, tokenizer.sp_model.encode("  ", out_type=str))

        tokens = tokenizer.tokenize("▁")
        self.assertEqual(tokens, ["▁▁"])
        # a dummy prefix space is not added by the sp_model as it was de-activated
        self.assertEqual(tokens, tokenizer.sp_model.encode("▁▁", out_type=str))

        tokens = tokenizer.tokenize(" ▁")
        self.assertEqual(tokens, ["▁▁▁"])
        # a dummy prefix space is not added by the sp_model as it was de-activated
        self.assertEqual(tokens, tokenizer.sp_model.encode("▁▁▁", out_type=str))

    def test_fast_post_processor(self):
        tokenizer = LlamaTokenizerFast(
            SAMPLE_VOCAB, eos_token=None, bos_token=None, add_bos_token=False, add_eos_token=False
        )
        tokenizer.encode(" Hey ")

        with self.assertRaises(ValueError):
            tokenizer = LlamaTokenizerFast(
                SAMPLE_VOCAB, bos_token=None, eos_token="<s>", add_bos_token=True, add_eos_token=False
            )
        with self.assertRaises(ValueError):
            tokenizer = LlamaTokenizerFast(SAMPLE_VOCAB, eos_token=None, add_bos_token=True, add_eos_token=True)

    @require_jinja
    def test_tokenization_for_chat(self):
        tokenizer = LlamaTokenizer.from_pretrained("huggyllama/llama-7b", legacy=False)

        test_chats = [
            [{"role": "system", "content": "You are a helpful chatbot."}, {"role": "user", "content": "Hello!"}],
            [
                {"role": "system", "content": "You are a helpful chatbot."},
                {"role": "user", "content": "Hello!"},
                {"role": "assistant", "content": "Nice to meet you."},
            ],
            [{"role": "user", "content": "Hello!"}],
        ]
        # Matt: The third test case tests the default system message, but if this is ever changed in the
        #       class/repo code then that test will fail, and the case will need to be updated.
        tokenized_chats = [tokenizer.apply_chat_template(test_chat) for test_chat in test_chats]
        # fmt: off
        expected_tokens = [
            [1, 29961, 25580, 29962, 3532, 14816, 29903, 6778, 13, 3492, 526, 263, 8444, 13563, 7451, 29889, 13, 29966, 829, 14816, 29903, 6778, 13, 13, 10994, 29991, 518, 29914, 25580, 29962],
            [1, 29961, 25580, 29962, 3532, 14816, 29903, 6778, 13, 3492, 526, 263, 8444, 13563, 7451, 29889, 13, 29966, 829, 14816, 29903, 6778, 13, 13, 10994, 29991, 518, 29914, 25580, 29962, 20103, 304, 5870, 366, 29889, 29871, 2],
            [1, 29961, 25580, 29962, 15043, 29991, 518, 29914, 25580, 29962]
        ]
        # fmt: on
        for tokenized_chat, expected_tokens in zip(tokenized_chats, expected_tokens):
            self.assertListEqual(tokenized_chat, expected_tokens)


@require_sentencepiece
@require_tokenizers
class CommonSpmIntegrationTests(unittest.TestCase):
    """
    A class that regroups important test to make sure that we properly handle the special tokens.
    """

    @classmethod
    def setUpClass(cls):
        tokenizer = LlamaTokenizer(SAMPLE_VOCAB, extra_ids=0, add_bos_token=False, legacy=False)
        tokenizer.add_special_tokens({"additional_special_tokens": [AddedToken("<s>", rstrip=False, lstrip=False)]})
        cls.tokenizer = tokenizer
        return cls

    def test_add_dummy_prefix(self):
        # make sure `'▁'` is prepended, and outputs match sp_model's
        # `sentencepiece.NormalizerSpec.add_dummy_prefix` attribute
        input_ids = self.tokenizer.encode(". Hello")
        self.assertEqual(input_ids, [7, 4, 156, 86, 20])
        sp_encode = self.tokenizer.sp_model.encode(". Hello")
        self.assertEqual(input_ids, [7] + sp_encode)
        tokens = self.tokenizer.tokenize(". Hello")
        self.assertEqual(tokens, ["▁", ".", "▁He", "ll", "o"])

        tokens = self.tokenizer.tokenize("")
        self.assertEqual(tokens, [])
        self.assertEqual(tokens, self.tokenizer.sp_model.encode("", out_type=str))

        tokens = self.tokenizer.tokenize(" ")
        self.assertEqual(tokens, [])
        self.assertEqual(tokens, self.tokenizer.sp_model.encode(" ", out_type=str))


~~~

#### 12. bash

~~~
cd /testbed && sed -n 243,480p src/transformers/models/udop/tokenization_udop.py; grep -n "def get_spm_processor" -A22 -r src/transformers/models/siglip src/transformers/models/code_llama src/transformers/models/udop; grep -rn "get_spm_processor" src tests; sed -n 85,160p src/transformers/models/seamless_m4t/tokenization_seamless_m4t_fast.py; grep -rn "Copied from.*T5Tokenizer\|Copied from.*LlamaTokenizer.*\(init\|token\)" src | head -40
~~~

**Result 12**

~~~
exit code 0, 0.4s

    def __init__(
        self,
        vocab_file,
        eos_token="</s>",
        unk_token="<unk>",
        sep_token="</s>",
        pad_token="<pad>",
        sep_token_box=[1000, 1000, 1000, 1000],
        pad_token_box=[0, 0, 0, 0],
        pad_token_label=-100,
        only_label_first_subword=True,
        additional_special_tokens=None,
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        legacy=True,
        add_prefix_space=True,
        **kwargs,
    ) -> None:
        eos_token = AddedToken(eos_token, special=True) if isinstance(eos_token, str) else eos_token
        unk_token = AddedToken(unk_token, special=True) if isinstance(unk_token, str) else unk_token
        sep_token = AddedToken(sep_token, special=True) if isinstance(sep_token, str) else sep_token
        pad_token = AddedToken(pad_token, special=True) if isinstance(pad_token, str) else pad_token

        self.legacy = legacy
        self.add_prefix_space = add_prefix_space
        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs

        self.vocab_file = vocab_file

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(vocab_file)

        # additional properties
        self.sep_token_box = sep_token_box
        self.pad_token_box = pad_token_box
        self.pad_token_label = pad_token_label
        self.only_label_first_subword = only_label_first_subword

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            pad_token=pad_token,
            sep_token_box=sep_token_box,
            pad_token_box=pad_token_box,
            pad_token_label=pad_token_label,
            only_label_first_subword=only_label_first_subword,
            additional_special_tokens=additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            legacy=legacy,
            add_prefix_space=add_prefix_space,
            **kwargs,
        )

    @property
    def vocab_size(self):
        return len(self.sp_model)

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_vocab
    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_special_tokens_mask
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

        # normal case: some special tokens
        if token_ids_1 is None:
            return ([0] * len(token_ids_0)) + [1]
        return ([0] * len(token_ids_0)) + [1] + ([0] * len(token_ids_1)) + [1]

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_sentinel_tokens
    def get_sentinel_tokens(self):
        return list(
            set(filter(lambda x: bool(re.search(r"<extra_id_\d+>", x)) is not None, self.additional_special_tokens))
        )

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_sentinel_token_ids
    def get_sentinel_token_ids(self):
        return [self.convert_tokens_to_ids(token) for token in self.get_sentinel_tokens()]

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._add_eos_if_not_present
    def _add_eos_if_not_present(self, token_ids: List[int]) -> List[int]:
        """Do not add eos again if user already added it."""
        if len(token_ids) > 0 and token_ids[-1] == self.eos_token_id:
            warnings.warn(
                f"This sequence already has {self.eos_token}. In future versions this behavior may lead to duplicated"
                " eos tokens being added."
            )
            return token_ids
        else:
            return token_ids + [self.eos_token_id]

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.create_token_type_ids_from_sequences
    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. T5 does not make
        use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of zeros.
        """
        eos = [self.eos_token_id]

        if token_ids_1 is None:
            return len(token_ids_0 + eos) * [0]
        return len(token_ids_0 + eos + token_ids_1 + eos) * [0]

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.build_inputs_with_special_tokens
    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Bu
...[9913 characters omitted]...
ers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
src/transformers/models/llama/tokenization_llama.py:194:    def get_spm_processor(self, from_slow=False):
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:145:        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:418:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:419:    def get_spm_processor(self, from_slow=False):

            When building a sequence using special tokens, this is not the token that is used for the end of sequence.
            The token used is the `sep_token`.

            </Tip>

        sep_token (`str`, *optional*, defaults to `"</s>"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequence built with special tokens.
        cls_token (`str`, *optional*, defaults to `"<s>"`):
            The classifier token which is used when doing sequence classification (classification of the whole sequence
            instead of per-token classification). It is the first token of the sequence when built with special tokens.
        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (`str`, *optional*, defaults to `"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        src_lang (`str`, *optional*, defaults to `"eng"`):
            The language to use as source language for translation.
        tgt_lang (`str`, *optional*, defaults to `"fra"`):
            The language to use as target language for translation.
        additional_special_tokens (tuple or list of `str` or `tokenizers.AddedToken`, *optional*):
            A tuple or a list of additional special tokens.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    slow_tokenizer_class = SeamlessM4TTokenizer
    model_input_names = ["input_ids", "attention_mask"]

    prefix_tokens: List[int] = []
    suffix_tokens: List[int] = []

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        bos_token="<s>",
        eos_token="</s>",
        sep_token="</s>",
        cls_token="<s>",
        unk_token="<unk>",
        pad_token="<pad>",
        src_lang="eng",
        tgt_lang="fra",
        additional_special_tokens=None,
        **kwargs,
    ):
        super().__init__(
            vocab_file=vocab_file,
            tokenizer_file=tokenizer_file,
            bos_token=bos_token,
            eos_token=eos_token,
            sep_token=sep_token,
            cls_token=cls_token,
            unk_token=unk_token,
            pad_token=pad_token,
            src_lang=src_lang,
            tgt_lang=tgt_lang,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        self.vocab_file = vocab_file
        self._src_lang = f"__{src_lang}__" if "__" not in src_lang else src_lang
        self._tgt_lang = f"__{tgt_lang}__" if "__" not in tgt_lang else tgt_lang
        self.set_src_lang_special_tokens(self._src_lang)
        self.set_tgt_lang_special_tokens(self._tgt_lang)

    @property
    def can_save_slow_tokenizer(self) -> bool:
        return os.path.isfile(self.vocab_file) if self.vocab_file else False

    @property
    # Copied from transformers.models.nllb.tokenization_nllb.NllbTokenizer.src_lang
    def src_lang(self) -> str:
src/transformers/models/code_llama/tokenization_code_llama.py:299:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_token_to_id
src/transformers/models/code_llama/tokenization_code_llama.py:304:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_id_to_token
src/transformers/models/code_llama/tokenization_code_llama.py:356:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.build_inputs_with_special_tokens
src/transformers/models/code_llama/tokenization_code_llama.py:368:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.get_special_tokens_mask
src/transformers/models/code_llama/tokenization_code_llama.py:406:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.create_token_type_ids_from_sequences
src/transformers/models/udop/tokenization_udop.py:301:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_vocab
src/transformers/models/udop/tokenization_udop.py:307:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_special_tokens_mask
src/transformers/models/udop/tokenization_udop.py:336:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_sentinel_tokens
src/transformers/models/udop/tokenization_udop.py:342:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_sentinel_token_ids
src/transformers/models/udop/tokenization_udop.py:346:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._add_eos_if_not_present
src/transformers/models/udop/tokenization_udop.py:358:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.create_token_type_ids_from_sequences
src/transformers/models/udop/tokenization_udop.py:381:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.build_inputs_with_special_tokens
src/transformers/models/udop/tokenization_udop.py:408:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__getstate__
src/transformers/models/udop/tokenization_udop.py:419:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.tokenize
src/transformers/models/udop/tokenization_udop.py:438:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._tokenize
src/transformers/models/udop/tokenization_udop.py:466:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.convert_tokens_to_string
src/transformers/models/udop/tokenization_udop.py:490:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.save_vocabulary
src/transformers/models/t5/tokenization_t5.py:201:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
src/transformers/models/gpt_neox/tokenization_gpt_neox_fast.py:178:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.get_special_tokens_mask
src/transformers/models/gpt_neox/tokenization_gpt_neox_fast.py:216:    # Copied from transformers.models.llama.tokenization_llama_fast.LlamaTokenizerFast.build_inputs_with_special_tokens
src/transformers/models/clvp/tokenization_clvp.py:247:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.build_inputs_with_special_tokens
src/transformers/models/siglip/tokenization_siglip.py:151:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.vocab_size
src/transformers/models/siglip/tokenization_siglip.py:155:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_vocab
src/transformers/models/siglip/tokenization_siglip.py:161:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_special_tokens_mask
src/transformers/models/siglip/tokenization_siglip.py:190:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._add_eos_if_not_present
src/transformers/models/siglip/tokenization_siglip.py:202:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.create_token_type_ids_from_sequences
src/transformers/models/siglip/tokenization_siglip.py:225:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.build_inputs_with_special_tokens
src/transformers/models/siglip/tokenization_siglip.py:252:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__getstate__
src/transformers/models/siglip/tokenization_siglip.py:258:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__setstate__
src/transformers/models/siglip/tokenization_siglip.py:305:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.unk_token_length
src/transformers/models/siglip/tokenization_siglip.py:329:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._convert_token_to_id
src/transformers/models/siglip/tokenization_siglip.py:334:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._convert_id_to_token
src/transformers/models/siglip/tokenization_siglip.py:359:    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.save_vocabulary
src/transformers/models/gemma/tokenization_gemma.py:163:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_token_to_id
src/transformers/models/gemma/tokenization_gemma.py:168:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_id_to_token
src/transformers/models/gemma/tokenization_gemma.py:245:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.build_inputs_with_special_tokens
src/transformers/models/gemma/tokenization_gemma.py:257:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.get_special_tokens_mask
src/transformers/models/gemma/tokenization_gemma.py:295:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.create_token_type_ids_from_sequences
src/transformers/models/gemma/tokenization_gemma_fast.py:189:    # Copied from transformers.models.llama.tokenization_llama_fast.LlamaTokenizerFast.build_inputs_with_special_tokens
src/transformers/models/llama/tokenization_llama_fast.py:298:    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer.build_inputs_with_special_tokens

~~~

#### 13. bash

~~~
cd /testbed && sed -n 85,150p src/transformers/models/siglip/tokenization_siglip.py; sed -n 250,330p src/transformers/models/siglip/tokenization_siglip.py; sed -n 405,465p src/transformers/models/udop/tokenization_udop.py; grep -n "add_prefix_space" -r src/transformers/models/{deberta_v2,udop,siglip,seamless_m4t} src/transformers/integrations/ggml.py; sed -n 15,60p tests/models/t5/test_tokenization_t5.py; grep -n "LLAMA\|legacy\|SeamlessM4T.*(" tests/models/seamless_m4t/test_tokenization_seamless_m4t.py | head -20
~~~

**Result 13**

~~~
exit code 0, 0.6s
    vocab_files_names = VOCAB_FILES_NAMES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="</s>",
        additional_special_tokens=None,
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        model_max_length=64,
        do_lower_case=True,
        **kwargs,
    ) -> None:
        requires_backends(self, "protobuf")

        pad_token = (
            AddedToken(pad_token, rstrip=True, lstrip=True, normalized=False, special=True)
            if isinstance(pad_token, str)
            else pad_token
        )
        unk_token = (
            AddedToken(unk_token, rstrip=True, lstrip=True, normalized=False, special=True)
            if isinstance(unk_token, str)
            else unk_token
        )
        eos_token = (
            AddedToken(eos_token, rstrip=True, lstrip=True, normalized=False, special=True)
            if isinstance(eos_token, str)
            else eos_token
        )

        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs

        self.do_lower_case = do_lower_case
        self.vocab_file = vocab_file

        self.sp_model = self.get_spm_processor()
        self.vocab_file = vocab_file

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            additional_special_tokens=additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            model_max_length=model_max_length,
            do_lower_case=do_lower_case,
            **kwargs,
        )

    def get_spm_processor(self):
        tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        with open(self.vocab_file, "rb") as f:
            sp_model = f.read()
            model_pb2 = import_protobuf()
            model = model_pb2.ModelProto.FromString(sp_model)
            normalizer_spec = model_pb2.NormalizerSpec()
            normalizer_spec.add_dummy_prefix = False
            model.normalizer_spec.MergeFrom(normalizer_spec)
            sp_model = model.SerializeToString()
            tokenizer.LoadFromSerializedProto(sp_model)
        return tokenizer

    @property
            return token_ids_0 + token_ids_1

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__getstate__
    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__setstate__
    def __setstate__(self, d):
        self.__dict__ = d

        # for backward compatibility
        if not hasattr(self, "sp_model_kwargs"):
            self.sp_model_kwargs = {}

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(self.vocab_file)

    def remove_punctuation(self, text: str) -> str:
        return text.translate(str.maketrans("", "", string.punctuation))

    # source: https://github.com/google-research/big_vision/blob/3b8e5ab6ad4f96e32b32826f9e1b8fd277914f9c/big_vision/evaluators/proj/image_text/prompt_engineering.py#L94
    def canonicalize_text(self, text, *, keep_punctuation_exact_string=None):
        """Returns canonicalized `text` (puncuation removed).

        Args:
            text (`str`):
                String to be canonicalized.
            keep_punctuation_exact_string (`str`, *optional*):
                If provided, then this exact string is kept. For example providing '{}' will keep any occurrences of '{}'
                (but will still remove '{' and '}' that appear separately).
        """
        if keep_punctuation_exact_string:
            text = keep_punctuation_exact_string.join(
                self.remove_punctuation(part) for part in text.split(keep_punctuation_exact_string)
            )
        else:
            text = self.remove_punctuation(text)
        text = re.sub(r"\s+", " ", text)
        text = text.strip()

        return text

    def tokenize(self, text: "TextInput", add_special_tokens=False, **kwargs) -> List[str]:
        """
        Converts a string to a list of tokens.
        """
        tokens = super().tokenize(SPIECE_UNDERLINE + text.replace(SPIECE_UNDERLINE, " "), **kwargs)

        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
            tokens = tokens[1:]
        return tokens

    @property
    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.unk_token_length
    def unk_token_length(self):
        return len(self.sp_model.encode(str(self.unk_token)))

    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE.

        For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give `['H', 'e', 'y']` instead of `['▁He', 'y']`.

        Thus we always encode `f"{unk_token}text"` and strip the `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        text = self.canonicalize_text(text, keep_punctuation_exact_string=None)
        tokens = self.sp_model.encode(text, out_type=str)

        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._convert_token_to_id
    def _convert_token_to_id(self, token):
            token_ids_1 = self._add_eos_if_not_present(token_ids_1)
            return token_ids_0 + token_ids_1

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.__getstate__
    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(self.vocab_file)

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.tokenize
    def tokenize(self, text: "TextInput", **kwargs) -> List[str]:
        """
        Converts a string to a list of tokens. If `self.legacy` is set to `False`, a prefix token is added unless the
        first token is special.
        """
        if self.legacy or len(text) == 0:
            return super().tokenize(text, **kwargs)

        text = text.replace(SPIECE_UNDERLINE, " ")
        if self.add_prefix_space:
            text = SPIECE_UNDERLINE + text

        tokens = super().tokenize(text, **kwargs)

        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
            tokens = tokens[1:]
        return tokens

    # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer._tokenize
    def _tokenize(self, text, **kwargs):
        """
        Returns a tokenized string.

        We de-activated the `add_dummy_prefix` option, thus the sentencepiece internals will always strip any
        SPIECE_UNDERLINE. For example: `self.sp_model.encode(f"{SPIECE_UNDERLINE}Hey", out_type = str)` will give
        `['H', 'e', 'y']` instead of `['▁He', 'y']`. Thus we always encode `f"{unk_token}text"` and strip the
        `unk_token`. Here is an example with `unk_token = "<unk>"` and `unk_token_length = 4`.
        `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
        """
        tokens = self.sp_model.encode(text, out_type=str)
        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
            return tokens

        # 1. Encode string + prefix ex: "<unk> Hey"
        tokens = self.sp_model.encode(self.unk_token + text, out_type=str)
        # 2. Remove self.unk_token from ['<','unk','>', '▁Hey']
        return tokens[self.unk_token_length :] if len(tokens) >= self.unk_token_length else tokens

    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
        return self.sp_model.piece_to_id(token)

    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        return self.sp_model.IdToPiece(index)

src/transformers/models/deberta_v2/tokenization_deberta_v2.py:237:        add_prefix_space = kwargs.pop("add_prefix_space", False)
src/transformers/models/deberta_v2/tokenization_deberta_v2.py:238:        if is_split_into_words or add_prefix_space:
src/transformers/models/udop/tokenization_udop.py:231:        add_prefix_space (`bool`, *optional*, defaults to `True`):
src/transformers/models/udop/tokenization_udop.py:258:        add_prefix_space=True,
src/transformers/models/udop/tokenization_udop.py:267:        self.add_prefix_space = add_prefix_space
src/transformers/models/udop/tokenization_udop.py:293:            add_prefix_space=add_prefix_space,
src/transformers/models/udop/tokenization_udop.py:429:        if self.add_prefix_space:
src/transformers/models/udop/tokenization_udop.py:470:        if tokens[0].startswith(SPIECE_UNDERLINE) and self.add_prefix_space:
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:112:        add_prefix_space (`bool`, *optional*, defaults to `True`):
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:137:        add_prefix_space=True,
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:167:        self.add_prefix_space = add_prefix_space
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:181:            add_prefix_space=add_prefix_space,
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:446:        if self.add_prefix_space:
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:489:        if tokens[0].startswith(SPIECE_UNDERLINE) and self.add_prefix_space:
src/transformers/integrations/ggml.py:156:        "ggml.add_space_prefix": "add_prefix_space",
src/transformers/integrations/ggml.py:554:    def decoder(self, replacement, add_prefix_space):
src/transformers/integrations/ggml.py:560:        if add_prefix_space:
import json
import os
import re
import tempfile
import unittest

from transformers import SPIECE_UNDERLINE, AddedToken, BatchEncoding, T5Tokenizer, T5TokenizerFast
from transformers.testing_utils import get_tests_dir, require_sentencepiece, require_seqio, require_tokenizers, slow
from transformers.utils import cached_property, is_tf_available, is_torch_available

from ...test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece.model")

if is_torch_available():
    FRAMEWORK = "pt"
elif is_tf_available():
    FRAMEWORK = "tf"
else:
    FRAMEWORK = "jax"


@require_sentencepiece
@require_tokenizers
class T5TokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    from_pretrained_id = "google-t5/t5-small"
    tokenizer_class = T5Tokenizer
    rust_tokenizer_class = T5TokenizerFast
    test_rust_tokenizer = True
    test_sentencepiece = True

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = T5Tokenizer(SAMPLE_VOCAB)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_convert_token_and_id(self):
        """Test ``_convert_token_to_id`` and ``_convert_id_to_token``."""
        token = "<s>"
        token_id = 1

        self.assertEqual(self.get_tokenizer()._convert_token_to_id(token), token_id)
        self.assertEqual(self.get_tokenizer()._convert_id_to_token(token_id), token)
55:class SeamlessM4TTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
67:        tokenizer = SeamlessM4TTokenizer(SAMPLE_VOCAB, keep_accents=True)
71:        tokenizer = SeamlessM4TTokenizer(SAMPLE_VOCAB, keep_accents=True)
441:class SeamlessM4TDistilledIntegrationTest(unittest.TestCase):
458:        cls.tokenizer: SeamlessM4TTokenizer = SeamlessM4TTokenizer.from_pretrained(
507:        new_tok = SeamlessM4TTokenizer.from_pretrained(tmpdirname)
580:        tokenizer = SeamlessM4TTokenizer(SAMPLE_VOCAB, extra_ids=0, add_bos_token=False, legacy=False)

~~~

#### 14. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q -x --co tests/models/llama/test_tokenization_llama.py 2>&1 | tail -3; python -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py tests/models/seamless_m4t/test_tokenization_seamless_m4t.py tests/models/udop/test_tokenization_udop.py tests/models/siglip/test_tokenization_siglip.py tests/models/code_llama/test_tokenization_code_llama.py -n 8 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\" | sed 's/ - .*//' | sort > /tmp/base.txt; tail -3 /tmp/base.txt; wc -l /tmp/base.txt",
 "timeout_s": 1500
}
~~~

**Result 14**

~~~
exit code 0, 117.7s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
113 tests collected in 3.47s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
FAILED tests/models/udop/test_tokenization_udop.py::UdopTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/models/udop/test_tokenization_udop.py::UdopTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/models/udop/test_tokenization_udop.py::UdopTokenizationTest::test_truncation_side_in_kwargs
415 /tmp/base.txt

~~~

#### 15. edit

~~~
{
 "path": "tests/models/llama/test_tokenization_llama.py",
 "old": "            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),\n        )\n\n\n@require_torch",
 "new": "            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),\n        )\n\n    def _check_prefix_space(self, tokenizer, add_prefix_space):\n        inputs = \"This is a test\"\n        first_token = SPIECE_UNDERLINE + \"This\" if add_prefix_space else \"T\"\n        tokens = tokenizer.tokenize(inputs)\n        self.assertEqual(tokens[0], first_token)\n        self.assertEqual(\"\".join(tokens), SPIECE_UNDERLINE * add_prefix_space + inputs.replace(\" \", SPIECE_UNDERLINE))\n        # no unknown token in there, so that the ids can be decoded back\n        ids = tokenizer.encode(\"is is\", add_special_tokens=False)\n        self.assertEqual(tokenizer.decode(ids), \"is is\")\n        self.assertEqual(tokenizer.tokenize(\"\"), [])\n\n    def test_add_prefix_space_is_respected(self):\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            LlamaTokenizerFast(SAMPLE_VOCAB).save_pretrained(tmp_dir)\n            self.assertTrue(os.path.isfile(os.path.join(tmp_dir, \"tokenizer.json\")))\n\n            for use_fast in (True, False):\n                cls = self.rust_tokenizer_class if use_fast else self.tokenizer_class\n                for legacy in ({}, {\"legacy\": True}, {\"legacy\": False}):\n                    for add_prefix_space in (True, False):\n                        kwargs = {\"add_prefix_space\": add_prefix_space, **legacy}\n                        with self.subTest(use_fast=use_fast, **kwargs):\n                            self._check_prefix_space(cls(SAMPLE_VOCAB, **kwargs), add_prefix_space)\n                            tokenizer = AutoTokenizer.from_pretrained(tmp_dir, use_fast=use_fast, **kwargs)\n                            self._check_prefix_space(tokenizer, add_prefix_space)\n                            self._check_prefix_space(pickle.loads(pickle.dumps(tokenizer)), add_prefix_space)\n\n                            # the choice is saved with the tokenizer\n                            with tempfile.TemporaryDirectory() as tmp_dir_2:\n                                tokenizer.save_pretrained(tmp_dir_2)\n                                tokenizer = AutoTokenizer.from_pretrained(tmp_dir_2, use_fast=use_fast)\n                                self._check_prefix_space(tokenizer, add_prefix_space)\n\n                    # adding the prefix space is the default\n                    with self.subTest(use_fast=use_fast, **legacy):\n                        self._check_prefix_space(cls(SAMPLE_VOCAB, **legacy), True)\n                        self._check_prefix_space(cls.from_pretrained(tmp_dir, **legacy), True)\n\n                with self.subTest(use_fast=use_fast, from_slow=True):\n                    tokenizer = cls.from_pretrained(tmp_dir, add_prefix_space=False, legacy=False, from_slow=True)\n                    self._check_prefix_space(tokenizer, False)\n\n    def test_no_prefix_space_slow_fast_equivalence(self):\n        for legacy in (True, False):\n            slow = LlamaTokenizer(SAMPLE_VOCAB, add_prefix_space=False, legacy=legacy)\n            fast = LlamaTokenizerFast(SAMPLE_VOCAB, add_prefix_space=False, legacy=legacy)\n            for text in (\"This is\", \" This is\", \"is<s>is\", \"is<s> is\", \"<s>is\"):\n                with self.subTest(legacy=legacy, text=text):\n                    self.assertEqual(slow.tokenize(text), fast.tokenize(text))\n\n\n@require_torch"
}
~~~

**Result 15**

~~~
Edited tests/models/llama/test_tokenization_llama.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "tests/models/llama/test_tokenization_llama.py",
 "old": "    AddedToken,\n    LlamaTokenizer,",
 "new": "    AddedToken,\n    AutoTokenizer,\n    LlamaTokenizer,"
}
~~~

**Result 16**

~~~
Edited tests/models/llama/test_tokenization_llama.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "tests/models/t5/test_tokenization_t5.py",
 "old": "            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),\n        )\n\n",
 "new": "            fast_.decode(EXPECTED_WITH_SPACE, skip_special_tokens=True),\n        )\n\n    def test_add_prefix_space_is_respected(self):\n        inputs = \"This is a test\"\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            T5TokenizerFast(SAMPLE_VOCAB).save_pretrained(tmp_dir)\n            for cls in (self.tokenizer_class, self.rust_tokenizer_class):\n                for legacy in ({}, {\"legacy\": True}, {\"legacy\": False}):\n                    for kwargs in ({}, {\"add_prefix_space\": True}, {\"add_prefix_space\": False}):\n                        prefix = SPIECE_UNDERLINE if kwargs.get(\"add_prefix_space\", True) else \"\"\n                        with self.subTest(cls=cls.__name__, **legacy, **kwargs):\n                            for tokenizer in (\n                                cls(SAMPLE_VOCAB, **legacy, **kwargs),\n                                cls.from_pretrained(tmp_dir, **legacy, **kwargs),\n                            ):\n                                tokens = tokenizer.tokenize(inputs)\n                                self.assertEqual(\"\".join(tokens), prefix + inputs.replace(\" \", SPIECE_UNDERLINE))\n\n"
}
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py -k \"respected or equivalence\" 2>&1 | grep -vi warn | tail -60",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
Edited tests/models/t5/test_tokenization_t5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
exit code 0, 6.8s
            fast = LlamaTokenizerFast(SAMPLE_VOCAB, add_prefix_space=False, legacy=legacy)
            for text in ("This is", " This is", "is<s>is", "is<s> is", "<s>is"):
                with self.subTest(legacy=legacy, text=text):
>                   self.assertEqual(slow.tokenize(text), fast.tokenize(text))
E                   AssertionError: Lists differ: ['▁This', '▁is'] != ['▁', '▁This', '▁is']
E
E                   First differing element 0:
E                   '▁This'
E                   '▁'
E
E                   Second list contains 1 additional elements.
E                   First extra element 2:
E                   '▁is'
E
E                   - ['▁This', '▁is']
E                   + ['▁', '▁This', '▁is']
E                   ?  +++++

tests/models/llama/test_tokenization_llama.py:387: AssertionError
____________ T5TokenizationTest.test_add_prefix_space_is_respected _____________

self = <tests.models.t5.test_tokenization_t5.T5TokenizationTest testMethod=test_add_prefix_space_is_respected>

    def test_add_prefix_space_is_respected(self):
        inputs = "This is a test"
        with tempfile.TemporaryDirectory() as tmp_dir:
            T5TokenizerFast(SAMPLE_VOCAB).save_pretrained(tmp_dir)
            for cls in (self.tokenizer_class, self.rust_tokenizer_class):
                for legacy in ({}, {"legacy": True}, {"legacy": False}):
                    for kwargs in ({}, {"add_prefix_space": True}, {"add_prefix_space": False}):
                        prefix = SPIECE_UNDERLINE if kwargs.get("add_prefix_space", True) else ""
                        with self.subTest(cls=cls.__name__, **legacy, **kwargs):
                            for tokenizer in (
                                cls(SAMPLE_VOCAB, **legacy, **kwargs),
                                cls.from_pretrained(tmp_dir, **legacy, **kwargs),
                            ):
                                tokens = tokenizer.tokenize(inputs)
>                               self.assertEqual("".join(tokens), prefix + inputs.replace(" ", SPIECE_UNDERLINE))
E                               AssertionError: '▁This▁is▁a▁test' != 'This▁is▁a▁test'
E                               - ▁This▁is▁a▁test
E                               ? -
E                               + This▁is▁a▁test

tests/models/t5/test_tokenization_t5.py:501: AssertionError
----------------------------- Captured stderr call -----------------------------
You are using the default legacy behaviour of the <class 'transformers.models.t5.tokenization_t5.T5Tokenizer'>. This is expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you. If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it means, and thoroughly read the reason why this was added as explained in https://github.com/huggingface/transformers/pull/24565
Special tokens have been added in the vocabulary, make sure the associated word embeddings are fine-tuned or trained.
Special tokens have been added in the vocabulary, make sure the associated word embeddings are fine-tuned or trained.
Special tokens have been added in the vocabulary, make sure the associated word embeddings are fine-tuned or trained.
<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373


=========================== short test summary info ============================
FAILED tests/models/llama/test_tokenization_llama.py::LlamaTokenizationTest::test_add_prefix_space_is_respected
FAILED tests/models/llama/test_tokenization_llama.py::LlamaTokenizationTest::test_no_prefix_space_slow_fast_equivalence
FAILED tests/models/t5/test_tokenization_t5.py::T5TokenizationTest::test_add_prefix_space_is_respected

~~~

#### 19. bash

~~~
cd /testbed && grep -n "self.legacy or from_slow\|if self.legacy or not text\|(with \`self.legacy = False\`)\|self.add_prefix_space = \|self.sp_model = self.get" -r src/transformers/models/{llama,t5,udop,seamless_m4t}; grep -n "import_protobuf\|PROTOBUF_IMPORT" -A4 src/transformers/convert_slow_tokenizer.py | head -30
~~~

**Result 19**

~~~
exit code 0, 0.4s
src/transformers/models/llama/tokenization_llama.py:170:        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
src/transformers/models/llama/tokenization_llama.py:171:        self.add_prefix_space = add_prefix_space
src/transformers/models/llama/tokenization_llama.py:196:        if self.legacy or from_slow:  # no dependency on protobuf
src/transformers/models/llama/tokenization_llama.py:202:            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
src/transformers/models/llama/tokenization_llama.py:264:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/models/t5/tokenization_t5.py:184:        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
src/transformers/models/t5/tokenization_t5.py:187:        self.add_prefix_space = add_prefix_space
src/transformers/models/t5/tokenization_t5.py:204:        if self.legacy or from_slow:  # no dependency on protobuf
src/transformers/models/t5/tokenization_t5.py:210:            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
src/transformers/models/t5/tokenization_t5.py:393:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/models/udop/tokenization_udop.py:267:        self.add_prefix_space = add_prefix_space
src/transformers/models/udop/tokenization_udop.py:450:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:145:        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:167:        self.add_prefix_space = add_prefix_space
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:421:        if self.legacy or from_slow:  # no dependency on protobuf
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:427:            model_pb2 = import_protobuf(f"The new behaviour of {self.__class__.__name__} (with `self.legacy = False`)")
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:467:        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
30:from .utils.import_utils import PROTOBUF_IMPORT_ERROR
31-
32-
33:def import_protobuf(error_message=""):
34-    if is_protobuf_available():
35-        import google.protobuf
36-
37-        if version.parse(google.protobuf.__version__) < version.parse("4.0.0"):
--
43:        raise ImportError(PROTOBUF_IMPORT_ERROR.format(error_message))
44-
45-
46-def _get_prepend_scheme(add_prefix_space: bool, original_tokenizer) -> str:
47-    if add_prefix_space:
--
551:        model_pb2 = import_protobuf()
552-
553-        m = model_pb2.ModelProto()
554-        with open(self.original_tokenizer.vocab_file, "rb") as f:
555-            m.ParseFromString(f.read())

~~~

#### 20. edit

~~~
{
 "path": "src/transformers/models/llama/tokenization_llama_fast.py",
 "old": "        if add_prefix_space is not None:\n            kwargs[\"from_slow\"] = True\n",
 "new": "        if add_prefix_space is not None:\n            # the slow tokenizer that is converted has to be created with the requested value\n            kwargs[\"from_slow\"] = True\n            kwargs[\"add_prefix_space\"] = add_prefix_space\n"
}
~~~

**Result 20**

~~~
Edited src/transformers/models/llama/tokenization_llama_fast.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/transformers/models/t5/tokenization_t5_fast.py",
 "old": "            kwargs[\"from_slow\"] = True\n",
 "new": "            # the slow tokenizer that is converted has to be created with the requested value\n            kwargs[\"from_slow\"] = True\n            kwargs[\"add_prefix_space\"] = add_prefix_space\n"
}
~~~

**Result 21**

~~~
Edited src/transformers/models/t5/tokenization_t5_fast.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/transformers/models/llama/tokenization_llama.py",
 "old": "        self.sp_model = self.get_spm_processor(kwargs.pop(\"from_slow\", False))\n        self.add_prefix_space = add_prefix_space\n",
 "new": "        self.add_prefix_space = add_prefix_space\n        self.sp_model = self.get_spm_processor(kwargs.pop(\"from_slow\", False))\n"
}
~~~

**Result 22**

~~~
Edited src/transformers/models/llama/tokenization_llama.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/transformers/models/t5/tokenization_t5.py",
 "old": "        self.sp_model = self.get_spm_processor(kwargs.pop(\"from_slow\", False))\n        self.vocab_file = vocab_file\n        self._extra_ids = extra_ids\n        self.add_prefix_space = add_prefix_space\n",
 "new": "        self.add_prefix_space = add_prefix_space\n        self.sp_model = self.get_spm_processor(kwargs.pop(\"from_slow\", False))\n        self.vocab_file = vocab_file\n        self._extra_ids = extra_ids\n"
}
~~~

**Result 23**

~~~
Edited src/transformers/models/t5/tokenization_t5.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py",
 "old": "        self.vocab_file = vocab_file\n\n        self.sp_model = self.get_spm_processor(",
 "new": "        self.vocab_file = vocab_file\n        self.add_prefix_space = add_prefix_space\n\n        self.sp_model = self.get_spm_processor("
}
~~~

**Result 24**

~~~
Edited src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py",
 "old": "        self._tgt_lang = f\"__{tgt_lang}__\" if \"__\" not in tgt_lang else tgt_lang\n        self.add_prefix_space = add_prefix_space\n",
 "new": "        self._tgt_lang = f\"__{tgt_lang}__\" if \"__\" not in tgt_lang else tgt_lang\n"
}
~~~

**Result 25**

~~~
Edited src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/models/llama/tokenization_llama.py",
 "old": "        if self.legacy or from_slow:  # no dependency on protobuf",
 "new": "        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below\n        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf"
}
~~~

**Result 26**

~~~
Edited src/transformers/models/llama/tokenization_llama.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/transformers/models/t5/tokenization_t5.py",
 "old": "        if self.legacy or from_slow:  # no dependency on protobuf",
 "new": "        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below\n        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf"
}
~~~

**Result 27**

~~~
Edited src/transformers/models/t5/tokenization_t5.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py",
 "old": "        if self.legacy or from_slow:  # no dependency on protobuf",
 "new": "        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below\n        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf"
}
~~~

**Result 28**

~~~
Edited src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/transformers/models/llama/tokenization_llama.py",
 "old": "        if self.legacy or not text.startswith((SPIECE_UNDERLINE, \" \")):",
 "new": "        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, \" \")):"
}
~~~

**Result 29**

~~~
Edited src/transformers/models/llama/tokenization_llama.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/transformers/models/t5/tokenization_t5.py",
 "old": "        if self.legacy or not text.startswith((SPIECE_UNDERLINE, \" \")):",
 "new": "        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, \" \")):"
}
~~~

**Result 30**

~~~
Edited src/transformers/models/t5/tokenization_t5.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py",
 "old": "        if self.legacy or not text.startswith((SPIECE_UNDERLINE, \" \")):",
 "new": "        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, \" \")):"
}
~~~

**Result 31**

~~~
Edited src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/transformers/models/udop/tokenization_udop.py",
 "old": "        if self.legacy or not text.startswith((SPIECE_UNDERLINE, \" \")):",
 "new": "        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, \" \")):"
}
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed && python utils/check_copies.py; git diff src; python -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py -k \"respected or equivalence\" 2>&1 | grep -vi warn | tail -60",
 "timeout_s": 600
}
~~~

**Result 32**

~~~
Edited src/transformers/models/udop/tokenization_udop.py (1 replacement(s)).
~~~

**Result 33**

~~~
exit code 124 (timed out), 600.3s
diff --git a/src/transformers/models/llama/tokenization_llama.py b/src/transformers/models/llama/tokenization_llama.py
index 5392afb76..d12affd4b 100644
--- a/src/transformers/models/llama/tokenization_llama.py
+++ b/src/transformers/models/llama/tokenization_llama.py
@@ -167,8 +167,8 @@ class LlamaTokenizer(PreTrainedTokenizer):
         self.add_bos_token = add_bos_token
         self.add_eos_token = add_eos_token
         self.use_default_system_prompt = use_default_system_prompt
-        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
         self.add_prefix_space = add_prefix_space
+        self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))

         super().__init__(
             bos_token=bos_token,
@@ -193,7 +193,8 @@ class LlamaTokenizer(PreTrainedTokenizer):
     # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
     def get_spm_processor(self, from_slow=False):
         tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
-        if self.legacy or from_slow:  # no dependency on protobuf
+        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below
+        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf
             tokenizer.Load(self.vocab_file)
             return tokenizer

@@ -261,7 +262,7 @@ class LlamaTokenizer(PreTrainedTokenizer):
         `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
         """
         tokens = self.sp_model.encode(text, out_type=str)
-        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
+        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, " ")):
             return tokens

         # 1. Encode string + prefix ex: "<unk> Hey"
diff --git a/src/transformers/models/llama/tokenization_llama_fast.py b/src/transformers/models/llama/tokenization_llama_fast.py
index 580290841..0db11ca60 100644
--- a/src/transformers/models/llama/tokenization_llama_fast.py
+++ b/src/transformers/models/llama/tokenization_llama_fast.py
@@ -151,7 +151,9 @@ class LlamaTokenizerFast(PreTrainedTokenizerFast):
         self.legacy = legacy

         if add_prefix_space is not None:
+            # the slow tokenizer that is converted has to be created with the requested value
             kwargs["from_slow"] = True
+            kwargs["add_prefix_space"] = add_prefix_space

         super().__init__(
             vocab_file=vocab_file,
diff --git a/src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py b/src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
index 230283a0d..bd8a3da34 100644
--- a/src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
+++ b/src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
@@ -141,6 +141,7 @@ class SeamlessM4TTokenizer(PreTrainedTokenizer):
         # Add this unused argument to keep some important Copied from statements
         self.legacy = False
         self.vocab_file = vocab_file
+        self.add_prefix_space = add_prefix_space

         self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))

@@ -164,7 +165,6 @@ class SeamlessM4TTokenizer(PreTrainedTokenizer):

         self._src_lang = f"__{src_lang}__" if "__" not in src_lang else src_lang
         self._tgt_lang = f"__{tgt_lang}__" if "__" not in tgt_lang else tgt_lang
-        self.add_prefix_space = add_prefix_space

         super().__init__(
             bos_token=bos_token,
@@ -418,7 +418,8 @@ class SeamlessM4TTokenizer(PreTrainedTokenizer):
     # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
     def get_spm_processor(self, from_slow=False):
         tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
-        if self.legacy or from_slow:  # no dependency on protobuf
+        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below
+        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf
             tokenizer.Load(self.vocab_file)
             return tokenizer

@@ -464,7 +465,7 @@ class SeamlessM4TTokenizer(PreTrainedTokenizer):
         `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
         """
         tokens = self.sp_model.encode(text, out_type=str)
-        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
+        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, " ")):
             return tokens

         # 1. Encode string + prefix ex: "<unk> Hey"
diff --git a/src/transformers/models/t5/tokenization_t5.py b/src/transformers/models/t5/tokenization_t5.py
index 0f2ae101c..03659bf6e 100644
--- a/src/transformers/models/t5/tokenization_t5.py
+++ b/src/transformers/models/t5/tokenization_t5.py
@@ -181,10 +181,10 @@ class T5Tokenizer(PreTrainedTokenizer):
             legacy = True

         self.legacy = legacy
+        self.add_prefix_space = add_prefix_space
         self.sp_model = self.get_spm_processor(kwargs.pop("from_slow", False))
         self.vocab_file = vocab_file
         self._extra_ids = extra_ids
-        self.add_prefix_space = add_prefix_space

         super().__init__(
             eos_token=eos_token,
@@ -201,7 +201,8 @@ class T5Tokenizer(PreTrainedTokenizer):
     # Copied from transformers.models.t5.tokenization_t5.T5Tokenizer.get_spm_processor
     def get_spm_processor(self, from_slow=False):
         tokenizer = spm.SentencePieceProcessor(**self.sp_model_kwargs)
-        if self.legacy or from_slow:  # no dependency on protobuf
+        # sentencepiece itself adds the prefix space, unless `add_dummy_prefix` is de-activated below
+        if self.add_prefix_space and (self.legacy or from_slow):  # no dependency on protobuf
             tokenizer.Load(self.vocab_file)
             return tokenizer

@@ -390,7 +391,7 @@ class T5Tokenizer(PreTrainedTokenizer):
         `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
         """
         tokens = self.sp_model.encode(text, out_type=str)
-        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
+        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, " ")):
             return tokens

         # 1. Encode string + prefix ex: "<unk> Hey"
diff --git a/src/transformers/models/t5/tokenization_t5_fast.py b/src/transformers/models/t5/tokenization_t5_fast.py
index 0a92803f1..18a091824 100644
--- a/src/transformers/models/t5/tokenization_t5_fast.py
+++ b/src/transformers/models/t5/tokenization_t5_fast.py
@@ -114,7 +114,9 @@ class T5TokenizerFast(PreTrainedTokenizerFast):
             logger.warning_once(
                 "You set `add_prefix_space`. The tokenizer needs to be converted from the slow tokenizers"
             )
+            # the slow tokenizer that is converted has to be created with the requested value
             kwargs["from_slow"] = True
+            kwargs["add_prefix_space"] = add_prefix_space

         super().__init__(
             vocab_file,
diff --git a/src/transformers/models/udop/tokenization_udop.py b/src/transformers/models/udop/tokenization_udop.py
index 704b5c48d..731397ab1 100644
--- a/src/transformers/models/udop/tokenization_udop.py
+++ b/src/transformers/models/udop/tokenization_udop.py
@@ -447,7 +447,7 @@ class UdopTokenizer(PreTrainedTokenizer):
         `self.tokenizer.sp_model.encode("<unk> Hey", out_type = str)[4:]`.
         """
         tokens = self.sp_model.encode(text, out_type=str)
-        if self.legacy or not text.startswith((SPIECE_UNDERLINE, " ")):
+        if (self.legacy and self.add_prefix_space) or not text.startswith((SPIECE_UNDERLINE, " ")):
             return tokens

         # 1. Encode string + prefix ex: "<unk> Hey"

[harness] Stopped at the time limit of 600 s.

~~~

**Assistant**

~~~
Something in the tests hangs now; finding out where.
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed && pkill pytest; timeout 90 python -X faulthandler -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py -k \"respected or equivalence\" -v -o faulthandler_timeout=30 2>&1 | grep -E \"PASS|FAIL|File|Timeout\" | head -40",
 "timeout_s": 120
}
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed && cat > /tmp/t.py <<'E'\nimport faulthandler; faulthandler.dump_traceback_later(25, exit=True)\nimport time\nfrom transformers import LlamaTokenizer, LlamaTokenizerFast\nV=\"tests/fixtures/test_sentencepiece.model\"\nfor c in (LlamaTokenizer, LlamaTokenizerFast):\n  for l in (True, False):\n    for a in (True, False):\n      t=time.time(); k=c(V,legacy=l,add_prefix_space=a)\n      print(c.__name__,l,a,[k.tokenize(x) for x in (\"This is a test\",\" This is\",\"is<s>is\",\"is<s> is\",\"<s>is\",\"  is\",\"\")], round(time.time()-t,2), flush=True)\nE\ntimeout 60 python /tmp/t.py 2>&1 | grep -v legacy",
 "timeout_s": 100
}
~~~

**Result 34**

~~~
exit code 0, 22.6s
/usr/bin/bash: line 1: pkill: command not found
=================================== FAILURES ===================================
FAILED tests/models/llama/test_tokenization_llama.py::LlamaTokenizationTest::test_add_prefix_space_is_respected

~~~

**Result 35**

~~~
exit code 0, 9.8s
LlamaTokenizer True True [['▁This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['▁is', '<s>', '▁is'], ['▁is', '<s>', '▁is'], ['<s>', '▁is'], ['▁is'], []] 0.01
LlamaTokenizer True False [['This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['is', '<s>', 'is'], ['is', '<s>', '▁is'], ['<s>', 'is'], ['▁is'], []] 0.05
LlamaTokenizer False True [['▁This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['▁is', '<s>', 'is'], ['▁is', '<s>', '▁is'], ['<s>', 'is'], ['▁is'], []] 0.0
LlamaTokenizer False False [['This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['is', '<s>', 'is'], ['is', '<s>', '▁is'], ['<s>', 'is'], ['▁is'], []] 0.0
LlamaTokenizerFast True True [['▁This', '▁is', '▁a', '▁t', 'est'], ['▁', '▁This', '▁is'], ['▁is', '<s>', '▁is'], ['▁is', '<s>', '▁', '▁is'], ['<s>', '▁is'], ['▁', '▁', '▁is'], []] 0.02
LlamaTokenizerFast True False [['This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['is', '<s>', 'is'], ['is', '<s>', '▁is'], ['<s>', 'is'], ['▁', '▁is'], []] 0.0
LlamaTokenizerFast False True [['▁This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['▁is', '<s>', 'is'], ['▁is', '<s>', '▁is'], ['<s>', 'is'], ['▁', '▁is'], []] 0.0
LlamaTokenizerFast False False [['This', '▁is', '▁a', '▁t', 'est'], ['▁This', '▁is'], ['is', '<s>', 'is'], ['is', '<s>', '▁is'], ['<s>', 'is'], ['▁', '▁is'], []] 0.0

~~~

**Assistant**

~~~
The "respected" failure is my test guessing the wrong first piece: `This` is itself in the fixture vocab. I'll fix that and rerun a few times to see whether the hang comes back.
~~~

#### 36. edit

~~~
{
 "path": "tests/models/llama/test_tokenization_llama.py",
 "old": "        first_token = SPIECE_UNDERLINE + \"This\" if add_prefix_space else \"T\"\n        tokens = tokenizer.tokenize(inputs)\n        self.assertEqual(tokens[0], first_token)\n        self.assertEqual(\"\".join(tokens), SPIECE_UNDERLINE * add_prefix_space + inputs.replace(\" \", SPIECE_UNDERLINE))\n        # no unknown token in there, so that the ids can be decoded back",
 "new": "        first_token = SPIECE_UNDERLINE + \"This\" if add_prefix_space else \"This\"\n        self.assertEqual(tokenizer.tokenize(inputs), [first_token, \"▁is\", \"▁a\", \"▁t\", \"est\"])"
}
~~~

**Result 36**

~~~
Edited tests/models/llama/test_tokenization_llama.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed && for i in 1 2 3 4; do timeout 100 python -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py -k \"respected or equivalence\" -o faulthandler_timeout=50 > /tmp/o$i 2>&1; echo \"rc $?\"; grep -E \"^E  |^FAILED|passed|File \\\"\" /tmp/o$i | head -20; done; time timeout 100 python utils/check_copies.py; ruff check src/transformers/models/{llama,t5,udop,seamless_m4t} tests/models/{llama,t5}; ruff format --check src/transformers/models/{llama,t5,udop,seamless_m4t} tests/models/{llama,t5}",
 "timeout_s": 550
}
~~~

**Result 37**

~~~
exit code 0, 147.8s
rc 0
3 passed, 228 deselected, 3 warnings in 3.05s
rc 0
3 passed, 228 deselected, 3 warnings in 4.96s
rc 0
3 passed, 228 deselected, 3 warnings in 3.13s
rc 0
3 passed, 228 deselected, 3 warnings in 3.89s

real	1m40.099s
user	1m19.189s
sys	0m13.970s
All checks passed!
41 files already formatted

~~~

**Solver note**

~~~
The test hang turned out to be `check_copies.py` scanning the whole repo, not the tests. I'm running the related suites against the baseline now, with the copy check limited to my changed files.


~~~

#### 38. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/llama/test_tokenization_llama.py tests/models/t5/test_tokenization_t5.py tests/models/seamless_m4t/test_tokenization_seamless_m4t.py tests/models/udop/test_tokenization_udop.py tests/models/siglip/test_tokenization_siglip.py tests/models/code_llama/test_tokenization_code_llama.py -n 8 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\" | sed 's/ - .*//' | sort > /tmp/new.txt; diff /tmp/base.txt /tmp/new.txt; grep -h passed /tmp/base.txt /tmp/new.txt",
 "timeout_s": 900
}
~~~

#### 39. bash

~~~
{
 "command": "cd /testbed && python - <<'E'\nimport sys; sys.path.insert(0,\"utils\")\nimport check_copies as c\nfor f in [\"llama/tokenization_llama\",\"llama/tokenization_llama_fast\",\"t5/tokenization_t5\",\"t5/tokenization_t5_fast\",\"udop/tokenization_udop\",\"seamless_m4t/tokenization_seamless_m4t\",\"siglip/tokenization_siglip\"]:\n    print(f, c.is_copy_consistent(f\"src/transformers/models/{f}.py\"))\nE\ngit status --short",
 "timeout_s": 300
}
~~~

#### 40. bash

~~~
cd /testbed && python - 2>&1 <<'E' | grep -v legacy
from transformers import SeamlessM4TTokenizer, SeamlessM4TTokenizerFast, T5Tokenizer, UdopTokenizer
import pickle
V="tests/fixtures/test_sentencepiece.model"
for c in (SeamlessM4TTokenizer, SeamlessM4TTokenizerFast, UdopTokenizer):
    for a in (True,False): print(c.__name__,a,c(V,add_prefix_space=a).tokenize("This is"))
for l in (True,False):
    t=T5Tokenizer(V,add_prefix_space=False,legacy=l); print("t5 pickled",l,t.tokenize("This is"),pickle.loads(pickle.dumps(t)).tokenize("This is"))
E
~~~

**Result 38**

~~~
exit code 0, 81.4s
277c277
< 107 failed, 438 passed, 66 skipped, 43 warnings, 31 errors in 90.49s (0:01:30)
---
> 107 failed, 441 passed, 66 skipped, 43 warnings, 31 errors in 67.16s (0:01:07)
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed along to the Tokenizer `__in
...[37324 characters omitted]...
sed to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
107 failed, 441 passed, 66 skipped, 43 warnings, 31 errors in 67.16s (0:01:07)

~~~

**Result 39**

~~~
exit code 0, 5.0s
llama/tokenization_llama []
llama/tokenization_llama_fast []
t5/tokenization_t5 []
t5/tokenization_t5_fast []
udop/tokenization_udop []
seamless_m4t/tokenization_seamless_m4t []
siglip/tokenization_siglip []
 M src/transformers/models/llama/tokenization_llama.py
 M src/transformers/models/llama/tokenization_llama_fast.py
 M src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py
 M src/transformers/models/t5/tokenization_t5.py
 M src/transformers/models/t5/tokenization_t5_fast.py
 M src/transformers/models/udop/tokenization_udop.py
 M tests/models/llama/test_tokenization_llama.py
 M tests/models/t5/test_tokenization_t5.py

~~~

**Result 40**

~~~
exit code 0, 3.4s
`src_lang=__eng__` has not be found in the vocabulary. Behaviour will probably be unexpected because the language token id will be replaced by the unknown token id.
`tgt_lang=__fra__` has not be found in the vocabulary. Behaviour will probably be unexpected because the language token id will be replaced by the unknown token id.
SeamlessM4TTokenizer True ['▁This', '▁is']
SeamlessM4TTokenizer False ['This', '▁is']
`tgt_lang=__eng__` has not be found in the `vocabulary`. Behaviour will probably be unexpected because the language token id will be replaced by the unknown token id.
`tgt_lang=__fra__` has not be found in the `vocabulary`. Behaviour will probably be unexpected because the language token id will be replaced by the unknown token id.
SeamlessM4TTokenizerFast True ['▁This', '▁is']
SeamlessM4TTokenizerFast False ['This', '▁is']
UdopTokenizer True ['▁This', '▁is']
UdopTokenizer False ['▁This', '▁is']
t5 pickled True ['This', '▁is'] ['▁This', '▁is']
t5 pickled False ['This', '▁is'] ['▁This', '▁is']

~~~

**Assistant**

~~~
`add_prefix_space=False` now works for the Llama tokenizers, fast and slow, with either `legacy` setting. `tokenize("This is a test")` starts with `This` instead of `▁This`. The default still adds the prefix space.

I had no network, so I couldn't run the issue's `meta-llama/Llama-2-7b-hf` example. I tested the same `AutoTokenizer.from_pretrained(..., add_prefix_space=False)` call on a tokenizer saved from the repo's small test vocabulary.

**Causes**
- **Fast tokenizer (the issue's case):** `LlamaTokenizerFast` rebuilt itself from the slow tokenizer when you set `add_prefix_space`, but never passed the value on. The slow tokenizer then used its default, `True`. `T5TokenizerFast` had the same bug, and both now pass it on.
- **Slow tokenizer:** with `legacy=True` (the default) or `from_slow=True`, the sentencepiece library added the space itself, whatever the option said. That is now switched off when `add_prefix_space=False`. The code is shared, so the T5 and SeamlessM4T slow tokenizers get the same fix. UDOP only changed to keep its copied code in sync.

**Tests:** I added Llama and T5 tests for each `legacy` and `add_prefix_space` combination, built directly and loaded from disk. The Llama tests also cover pickling, saving and reloading, and slow/fast agreement. They all pass. Across the related tokenizer suites, the same 107 failures and 31 errors appear before and after the change. Those suites include tests that download from the Hub, among them the existing `test_add_prefix_space` tests, so run them with network access.

**Things to know**
- A slow tokenizer with `legacy=True, add_prefix_space=False` now needs `protobuf`, as `legacy=False` already did.
- Setting `add_prefix_space` on a fast tokenizer still needs the original `tokenizer.model` file, not just `tokenizer.json`.

**Not fixed**
- A slow `T5Tokenizer` loses the setting when pickled, because it reloads the original vocabulary file.
- `UdopTokenizer` (slow) still ignores `add_prefix_space=False`.
- `SeamlessM4TTokenizerFast` has no handling for the option when it loads from an existing `tokenizer.json`, so it is probably ignored there; I didn't test that case.
~~~

Session completed.
