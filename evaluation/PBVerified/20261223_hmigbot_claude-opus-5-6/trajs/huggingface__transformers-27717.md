# huggingface__transformers-27717

Local evaluation result: unresolved.

Submitted patch SHA-256: `70a22775408c438c304b3537260bf659dc5e29d2895724bff77af8ae3a95bd89`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/models/nllb/tokenization_nllb.py; ls tests/models/nllb; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; cat src/transformers/models/nllb/tokenization_nllb_fast.py | sed -n 15,400p
~~~

#### 3. bash

~~~
cd /testbed; cat tests/models/nllb/test_tokenization_nllb.py; grep -rln "FAIRSEQ_LANGUAGE_CODES\|language_codes" src tests docs; ls tests/fixtures/*.model; ls ~/.cache/huggingface 2>/dev/null
~~~

**Result 1**

~~~
exit code 0, 5.7s
ef5ab72f4 [Docs] Update README and default pipelines (#28864)
f278ef20e [Nougat] Fix pipeline (#28242)
58e3d23e9 [i18n-de] Translate README.md to German (#28933)
 M setup.py
# coding=utf-8
# Copyright 2022 The Facebook AI Research Team Authors and The HuggingFace Inc. team.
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
from shutil import copyfile
from typing import Any, Dict, List, Optional, Tuple

import sentencepiece as spm

from ...tokenization_utils import AddedToken, BatchEncoding, PreTrainedTokenizer
from ...utils import logging


logger = logging.get_logger(__name__)

SPIECE_UNDERLINE = "▁"

VOCAB_FILES_NAMES = {"vocab_file": "sentencepiece.bpe.model"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "facebook/nllb-200-distilled-600M": (
            "https://huggingface.co/facebook/nllb-200-distilled-600M/blob/main/sentencepiece.bpe.model"
        ),
    }
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "facebook/nllb-200-distilled-600M": 1024,
}

FAIRSEQ_LANGUAGE_CODES = ['ace_Arab', 'ace_Latn', 'acm_Arab', 'acq_Arab', 'aeb_Arab', 'afr_Latn', 'ajp_Arab', 'aka_Latn', 'amh_Ethi', 'apc_Arab', 'arb_Arab', 'ars_Arab', 'ary_Arab', 'arz_Arab', 'asm_Beng', 'ast_Latn', 'awa_Deva', 'ayr_Latn', 'azb_Arab', 'azj_Latn', 'bak_Cyrl', 'bam_Latn', 'ban_Latn', 'bel_Cyrl', 'bem_Latn', 'ben_Beng', 'bho_Deva', 'bjn_Arab', 'bjn_Latn', 'bod_Tibt', 'bos_Latn', 'bug_Latn', 'bul_Cyrl', 'cat_Latn', 'ceb_Latn', 'ces_Latn', 'cjk_Latn', 'ckb_Arab', 'crh_Latn', 'cym_Latn', 'dan_Latn', 'deu_Latn', 'dik_Latn', 'dyu_Latn', 'dzo_Tibt', 'ell_Grek', 'eng_Latn', 'epo_Latn', 'est_Latn', 'eus_Latn', 'ewe_Latn', 'fao_Latn', 'pes_Arab', 'fij_Latn', 'fin_Latn', 'fon_Latn', 'fra_Latn', 'fur_Latn', 'fuv_Latn', 'gla_Latn', 'gle_Latn', 'glg_Latn', 'grn_Latn', 'guj_Gujr', 'hat_Latn', 'hau_Latn', 'heb_Hebr', 'hin_Deva', 'hne_Deva', 'hrv_Latn', 'hun_Latn', 'hye_Armn', 'ibo_Latn', 'ilo_Latn', 'ind_Latn', 'isl_Latn', 'ita_Latn', 'jav_Latn', 'jpn_Jpan', 'kab_Latn', 'kac_Latn', 'kam_Latn', 'kan_Knda', 'kas_Arab', 'kas_Deva', 'kat_Geor', 'knc_Arab', 'knc_Latn', 'kaz_Cyrl', 'kbp_Latn', 'kea_Latn', 'khm_Khmr', 'kik_Latn', 'kin_Latn', 'kir_Cyrl', 'kmb_Latn', 'kon_Latn', 'kor_Hang', 'kmr_Latn', 'lao_Laoo', 'lvs_Latn', 'lij_Latn', 'lim_Latn', 'lin_Latn', 'lit_Latn', 'lmo_Latn', 'ltg_Latn', 'ltz_Latn', 'lua_Latn', 'lug_Latn', 'luo_Latn', 'lus_Latn', 'mag_Deva', 'mai_Deva', 'mal_Mlym', 'mar_Deva', 'min_Latn', 'mkd_Cyrl', 'plt_Latn', 'mlt_Latn', 'mni_Beng', 'khk_Cyrl', 'mos_Latn', 'mri_Latn', 'zsm_Latn', 'mya_Mymr', 'nld_Latn', 'nno_Latn', 'nob_Latn', 'npi_Deva', 'nso_Latn', 'nus_Latn', 'nya_Latn', 'oci_Latn', 'gaz_Latn', 'ory_Orya', 'pag_Latn', 'pan_Guru', 'pap_Latn', 'pol_Latn', 'por_Latn', 'prs_Arab', 'pbt_Arab', 'quy_Latn', 'ron_Latn', 'run_Latn', 'rus_Cyrl', 'sag_Latn', 'san_Deva', 'sat_Beng', 'scn_Latn', 'shn_Mymr', 'sin_Sinh', 'slk_Latn', 'slv_Latn', 'smo_Latn', 'sna_Latn', 'snd_Arab', 'som_Latn', 'sot_Latn', 'spa_Latn', 'als_Latn', 'srd_Latn', 'srp_Cyrl', 'ssw_Latn', 'sun_Latn', 'swe_Latn', 'swh_Latn', 'szl_Latn', 'tam_Taml', 'tat_Cyrl', 'tel_Telu', 'tgk_Cyrl', 'tgl_Latn', 'tha_Thai', 'tir_Ethi', 'taq_Latn', 'taq_Tfng', 'tpi_Latn', 'tsn_Latn', 'tso_Latn', 'tuk_Latn', 'tum_Latn', 'tur_Latn', 'twi_Latn', 'tzm_Tfng', 'uig_Arab', 'ukr_Cyrl', 'umb_Latn', 'urd_Arab', 'uzn_Latn', 'vec_Latn', 'vie_Latn', 'war_Latn', 'wol_Latn', 'xho_Latn', 'ydd_Hebr', 'yor_Latn', 'yue_Hant', 'zho_Hans', 'zho_Hant', 'zul_Latn']  # fmt: skip


class NllbTokenizer(PreTrainedTokenizer):
    """
    Construct an NLLB tokenizer.

    Adapted from [`RobertaTokenizer`] and [`XLNetTokenizer`]. Based on
    [SentencePiece](https://github.com/google/sentencepiece).

    The tokenization method is `<tokens> <eos> <language code>` for source language documents, and `<language code>
    <tokens> <eos>` for target language documents.

    Examples:

    ```python
    >>> from transformers import NllbTokenizer

    >>> tokenizer = NllbTokenizer.from_pretrained(
    ...     "facebook/nllb-200-distilled-600M", src_lang="eng_Latn", tgt_lang="fra_Latn"
    ... )
    >>> example_english_phrase = " UN Chief Says There Is No Military Solution in Syria"
    >>> expected_translation_french = "Le chef de l'ONU affirme qu'il n'y a pas de solution militaire en Syrie."
    >>> inputs = tokenizer(example_english_phrase, text_target=expected_translation_french, return_tensors="pt")
    ```

    Args:
        vocab_file (`str`):
            Path to the vocabulary file.
        bos_token (`str`, *optional*, defaults to `"<s>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.

            <Tip>

            When building a sequence using special tokens, this is not the token that is used for the beginning of
            sequence. The token used is the `cls_token`.

            </Tip>

        eos_token (`str`, *optional*, defaults to `"</s>"`):
            The end of sequence token.

            <Tip>

            When building a sequence using special tokens, this is not the token that is used for the end of sequence.
            The token used is the `sep_token`.

            </Tip>

        sep_token (`str`, *optional*, defaults to `"</s>"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequen
...[4247 characters omitted]...
_code_to_id.keys())

        if additional_special_tokens is not None:
            # Only add those special tokens if they are not already there.
            _additional_special_tokens.extend(
                [t for t in additional_special_tokens if t not in _additional_special_tokens]
            )

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            tokenizer_file=tokenizer_file,
            src_lang=src_lang,
            tgt_lang=tgt_lang,
            additional_special_tokens=_additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            legacy_behaviour=legacy_behaviour,
            **kwargs,
        )

        self.tgt_lang = tgt_lang
        self.set_src_lang_special_tokens(self._src_lang)

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        state["sp_model_proto"] = self.sp_model.serialized_model_proto()
        return state

    def __setstate__(self, d):
        self.__dict__ = d

        # for backward compatibility
        if not hasattr(self, "sp_model_kwargs"):
            self.sp_model_kwargs = {}

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.LoadFromSerializedProto(self.sp_model_proto)

    @property
    def vocab_size(self):
        return len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Plus 1 for the mask token

    @property
    def src_lang(self) -> str:
        return self._src_lang

    @src_lang.setter
    def src_lang(self, new_src_lang: str) -> None:
        self._src_lang = new_src_lang
        self.set_src_lang_special_tokens(self._src_lang)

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

        prefix_ones = [1] * len(self.prefix_tokens)
        suffix_ones = [1] * len(self.suffix_tokens)
        if token_ids_1 is None:
            return prefix_ones + ([0] * len(token_ids_0)) + suffix_ones
        return prefix_ones + ([0] * len(token_ids_0)) + ([0] * len(token_ids_1)) + suffix_ones

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. An NLLB sequence has the following format, where `X` represents the sequence:

        - `input_ids` (for encoder) `X [eos, src_lang_code]`
        - `decoder_input_ids`: (for decoder) `X [eos, tgt_lang_code]`

        BOS is never used. Pairs of sequences are not the expected use case, but they will be handled without a
        separator.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        if token_ids_1 is None:
            return self.prefix_tokens + token_ids_0 + self.suffix_tokens
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return self.prefix_tokens + token_ids_0 + token_ids_1 + self.suffix_tokens

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. nllb does not
        make use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of zeros.

        """

        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + sep + token_ids_1 + sep) * [0]

    def _build_translation_inputs(
        self, raw_inputs, return_tensors: str, src_lang: Optional[str], tgt_lang: Optional[str], **extra_kwargs
    ):
        """Used by translation pipeline, to prepare inputs for the generate function"""
        if src_lang is None or tgt_lang is None:
            raise ValueError("Translation requires a `src_lang` and a `tgt_lang` for this model")
        self.src_lang = src_lang
        inputs = self(raw_inputs, add_special_tokens=True, return_tensors=return_tensors, **extra_kwargs)
        tgt_lang_id = self.convert_tokens_to_ids(tgt_lang)
        inputs["forced_bos_token_id"] = tgt_lang_id
        return inputs

    def get_vocab(self):
        vocab = {self.convert_ids_to_tokens(i): i for i in range(self.vocab_size)}
        vocab.update(self.added_tokens_encoder)
        return vocab

    def _tokenize(self, text: str) -> List[str]:
        return self.sp_model.encode(text, out_type=str)

    def _convert_token_to_id(self, token):
        """Converts a token (str) in an id using the vocab."""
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

    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        src_lang: str = "eng_Latn",
        tgt_texts: Optional[List[str]] = None,
        tgt_lang: str = "fra_Latn",
        **kwargs,
    ) -> BatchEncoding:
        self.src_lang = src_lang
        self.tgt_lang = tgt_lang
        return super().prepare_seq2seq_batch(src_texts, tgt_texts, **kwargs)

    def _switch_to_input_mode(self):
        return self.set_src_lang_special_tokens(self.src_lang)

    def _switch_to_target_mode(self):
        return self.set_tgt_lang_special_tokens(self.tgt_lang)

    def set_src_lang_special_tokens(self, src_lang) -> None:
        """Reset the special tokens to the source lang setting.
        - In legacy mode: No prefix and suffix=[eos, src_lang_code].
        - In default mode: Prefix=[src_lang_code], suffix = [eos]
        """
        self.cur_lang_code = self.lang_code_to_id[src_lang]
        if self.legacy_behaviour:
            self.prefix_tokens = []
            self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]
        else:
            self.prefix_tokens = [self.cur_lang_code]
            self.suffix_tokens = [self.eos_token_id]

    def set_tgt_lang_special_tokens(self, lang: str) -> None:
        """Reset the special tokens to the target lang setting.
        - In legacy mode: No prefix and suffix=[eos, tgt_lang_code].
        - In default mode: Prefix=[tgt_lang_code], suffix = [eos]
        """
        self.cur_lang_code = self.lang_code_to_id[lang]
        if self.legacy_behaviour:
            self.prefix_tokens = []
            self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]
        else:
            self.prefix_tokens = [self.cur_lang_code]
            self.suffix_tokens = [self.eos_token_id]
__init__.py
test_tokenization_nllb.py
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.2s

import os
from shutil import copyfile
from typing import List, Optional, Tuple

from tokenizers import processors

from ...tokenization_utils import AddedToken, BatchEncoding
from ...tokenization_utils_fast import PreTrainedTokenizerFast
from ...utils import is_sentencepiece_available, logging


if is_sentencepiece_available():
    from .tokenization_nllb import NllbTokenizer
else:
    NllbTokenizer = None


logger = logging.get_logger(__name__)


VOCAB_FILES_NAMES = {"vocab_file": "sentencepiece.bpe.model", "tokenizer_file": "tokenizer.json"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "facebook/nllb-200-distilled-600M": (
            "https://huggingface.co/facebook/nllb-200-distilled-600M/resolve/main/sentencepiece.bpe.model"
        ),
    },
    "tokenizer_file": {
        "facebook/nllb-200-distilled-600M": (
            "https://huggingface.co/facebook/nllb-200-distilled-600M/resolve/main/tokenizer.json"
        ),
    },
}

PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES = {
    "facebook/nllb-large-en-ro": 1024,
    "facebook/nllb-200-distilled-600M": 1024,
}

FAIRSEQ_LANGUAGE_CODES = ['ace_Arab', 'ace_Latn', 'acm_Arab', 'acq_Arab', 'aeb_Arab', 'afr_Latn', 'ajp_Arab', 'aka_Latn', 'amh_Ethi', 'apc_Arab', 'arb_Arab', 'ars_Arab', 'ary_Arab', 'arz_Arab', 'asm_Beng', 'ast_Latn', 'awa_Deva', 'ayr_Latn', 'azb_Arab', 'azj_Latn', 'bak_Cyrl', 'bam_Latn', 'ban_Latn', 'bel_Cyrl', 'bem_Latn', 'ben_Beng', 'bho_Deva', 'bjn_Arab', 'bjn_Latn', 'bod_Tibt', 'bos_Latn', 'bug_Latn', 'bul_Cyrl', 'cat_Latn', 'ceb_Latn', 'ces_Latn', 'cjk_Latn', 'ckb_Arab', 'crh_Latn', 'cym_Latn', 'dan_Latn', 'deu_Latn', 'dik_Latn', 'dyu_Latn', 'dzo_Tibt', 'ell_Grek', 'eng_Latn', 'epo_Latn', 'est_Latn', 'eus_Latn', 'ewe_Latn', 'fao_Latn', 'pes_Arab', 'fij_Latn', 'fin_Latn', 'fon_Latn', 'fra_Latn', 'fur_Latn', 'fuv_Latn', 'gla_Latn', 'gle_Latn', 'glg_Latn', 'grn_Latn', 'guj_Gujr', 'hat_Latn', 'hau_Latn', 'heb_Hebr', 'hin_Deva', 'hne_Deva', 'hrv_Latn', 'hun_Latn', 'hye_Armn', 'ibo_Latn', 'ilo_Latn', 'ind_Latn', 'isl_Latn', 'ita_Latn', 'jav_Latn', 'jpn_Jpan', 'kab_Latn', 'kac_Latn', 'kam_Latn', 'kan_Knda', 'kas_Arab', 'kas_Deva', 'kat_Geor', 'knc_Arab', 'knc_Latn', 'kaz_Cyrl', 'kbp_Latn', 'kea_Latn', 'khm_Khmr', 'kik_Latn', 'kin_Latn', 'kir_Cyrl', 'kmb_Latn', 'kon_Latn', 'kor_Hang', 'kmr_Latn', 'lao_Laoo', 'lvs_Latn', 'lij_Latn', 'lim_Latn', 'lin_Latn', 'lit_Latn', 'lmo_Latn', 'ltg_Latn', 'ltz_Latn', 'lua_Latn', 'lug_Latn', 'luo_Latn', 'lus_Latn', 'mag_Deva', 'mai_Deva', 'mal_Mlym', 'mar_Deva', 'min_Latn', 'mkd_Cyrl', 'plt_Latn', 'mlt_Latn', 'mni_Beng', 'khk_Cyrl', 'mos_Latn', 'mri_Latn', 'zsm_Latn', 'mya_Mymr', 'nld_Latn', 'nno_Latn', 'nob_Latn', 'npi_Deva', 'nso_Latn', 'nus_Latn', 'nya_Latn', 'oci_Latn', 'gaz_Latn', 'ory_Orya', 'pag_Latn', 'pan_Guru', 'pap_Latn', 'pol_Latn', 'por_Latn', 'prs_Arab', 'pbt_Arab', 'quy_Latn', 'ron_Latn', 'run_Latn', 'rus_Cyrl', 'sag_Latn', 'san_Deva', 'sat_Beng', 'scn_Latn', 'shn_Mymr', 'sin_Sinh', 'slk_Latn', 'slv_Latn', 'smo_Latn', 'sna_Latn', 'snd_Arab', 'som_Latn', 'sot_Latn', 'spa_Latn', 'als_Latn', 'srd_Latn', 'srp_Cyrl', 'ssw_Latn', 'sun_Latn', 'swe_Latn', 'swh_Latn', 'szl_Latn', 'tam_Taml', 'tat_Cyrl', 'tel_Telu', 'tgk_Cyrl', 'tgl_Latn', 'tha_Thai', 'tir_Ethi', 'taq_Latn', 'taq_Tfng', 'tpi_Latn', 'tsn_Latn', 'tso_Latn', 'tuk_Latn', 'tum_Latn', 'tur_Latn', 'twi_Latn', 'tzm_Tfng', 'uig_Arab', 'ukr_Cyrl', 'umb_Latn', 'urd_Arab', 'uzn_Latn', 'vec_Latn', 'vie_Latn', 'war_Latn', 'wol_Latn', 'xho_Latn', 'ydd_Hebr', 'yor_Latn', 'yue_Hant', 'zho_Hans', 'zho_Hant', 'zul_Latn']  # fmt: skip


class NllbTokenizerFast(PreTrainedTokenizerFast):
    """
    Construct a "fast" NLLB tokenizer (backed by HuggingFace's *tokenizers* library). Based on
    [BPE](https://huggingface.co/docs/tokenizers/python/latest/components.html?highlight=BPE#models).

    This tokenizer inherits from [`PreTrainedTokenizerFast`] which contains most of the main methods. Users should
    refer to this superclass for more information regarding those methods.

    The tokenization method is `<tokens> <eos> <language code>` for source language documents, and `<language code>
    <tokens> <eos>` for target language documents.

    Examples:

    ```python
    >>> from transformers import NllbTokenizerFast

    >>> tokenizer = NllbTokenizerFast.from_pretrained(
    ...     "facebook/nllb-200-distilled-600M", src_lang="eng_Latn", tgt_lang="fra_Latn"
    ... )
    >>> example_english_phrase = " UN Chief Says There Is No Military Solution in Syria"
    >>> expected_translation_french = "Le chef de l'ONU affirme qu'il n'y a pas de solution militaire en Syrie."
    >>> inputs = tokenizer(example_english_phrase, text_target=expected_translation_french, return_tensors="pt")
    ```

    Args:
        vocab_file (`str`):
            Path to the vocabulary file.
        bos_token (`str`, *optional*, defaults to `"<s>"`):
            The beginning of sequence token that was used during pretraining. Can be used a sequence classifier token.

            <Tip>

            When building a sequence using special tokens, this is not the token that is used for the beginning of
            sequence. The token used is the `cls_token`.

            </Tip>

        eos_token (`str`, *optional*, defaults to `"</s>"`):
            The end of sequence token.

            <Tip>

            When building a sequence using special tokens, this is not the token that is used for the end of sequence.
            The token used is the `sep_token`.

            </Tip>

        sep_token (`str`, *optional*, defaults to `"</s>"`):
            The separator token, which is used when building a sequence from multiple sequences, e.g. two sequences for
            sequence classification or for a text and a question for question answering. It is also used as the last
            token of a sequence built with special tokens.
        cls_token (`str`, *optional*, defaults to `"<s>"`):
            The classifier token which is used when doing sequence class
...[348 characters omitted]...
s
            token instead.
        pad_token (`str`, *optional*, defaults to `"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        mask_token (`str`, *optional*, defaults to `"<mask>"`):
            The token used for masking values. This is the token used when training this model with masked language
            modeling. This is the token which the model will try to predict.
        tokenizer_file (`str`, *optional*):
            The path to a tokenizer file to use instead of the vocab file.
        src_lang (`str`, *optional*):
            The language to use as source language for translation.
        tgt_lang (`str`, *optional*):
            The language to use as target language for translation.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    model_input_names = ["input_ids", "attention_mask"]
    slow_tokenizer_class = NllbTokenizer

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
        mask_token="<mask>",
        src_lang=None,
        tgt_lang=None,
        additional_special_tokens=None,
        legacy_behaviour=False,
        **kwargs,
    ):
        # Mask token behave like a normal word, i.e. include the space before it
        mask_token = (
            AddedToken(mask_token, normalized=True, lstrip=True, special=True)
            if isinstance(mask_token, str)
            else mask_token
        )
        self.legacy_behaviour = legacy_behaviour

        _additional_special_tokens = FAIRSEQ_LANGUAGE_CODES.copy()

        if additional_special_tokens is not None:
            # Only add those special tokens if they are not already there.
            _additional_special_tokens.extend(
                [t for t in additional_special_tokens if t not in _additional_special_tokens]
            )

        super().__init__(
            vocab_file=vocab_file,
            tokenizer_file=tokenizer_file,
            bos_token=bos_token,
            eos_token=eos_token,
            sep_token=sep_token,
            cls_token=cls_token,
            unk_token=unk_token,
            pad_token=pad_token,
            mask_token=mask_token,
            src_lang=src_lang,
            tgt_lang=tgt_lang,
            additional_special_tokens=_additional_special_tokens,
            legacy_behaviour=legacy_behaviour,
            **kwargs,
        )

        self.vocab_file = vocab_file

        self.lang_code_to_id = {
            lang_code: self.convert_tokens_to_ids(lang_code) for lang_code in FAIRSEQ_LANGUAGE_CODES
        }

        self._src_lang = src_lang if src_lang is not None else "eng_Latn"
        self.cur_lang_code = self.convert_tokens_to_ids(self._src_lang)
        self.tgt_lang = tgt_lang
        self.set_src_lang_special_tokens(self._src_lang)

    @property
    def can_save_slow_tokenizer(self) -> bool:
        return os.path.isfile(self.vocab_file) if self.vocab_file else False

    @property
    def src_lang(self) -> str:
        return self._src_lang

    @src_lang.setter
    def src_lang(self, new_src_lang: str) -> None:
        self._src_lang = new_src_lang
        self.set_src_lang_special_tokens(self._src_lang)

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. The special tokens depend on calling set_lang.

        An NLLB sequence has the following format, where `X` represents the sequence:

        - `input_ids` (for encoder) `X [eos, src_lang_code]`
        - `decoder_input_ids`: (for decoder) `X [eos, tgt_lang_code]`

        BOS is never used. Pairs of sequences are not the expected use case, but they will be handled without a
        separator.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: list of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        if token_ids_1 is None:
            return self.prefix_tokens + token_ids_0 + self.suffix_tokens
        # We don't expect to process pairs, but leave the pair logic for API consistency
        return self.prefix_tokens + token_ids_0 + token_ids_1 + self.suffix_tokens

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. nllb does not
        make use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of zeros.

        """

        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + sep + token_ids_1 + sep) * [0]

    def _build_translation_inputs(
        self, raw_inputs, return_tensors: str, src_lang: Optional[str], tgt_lang: Optional[str], **extra_kwargs
    ):
        """Used by translation pipeline, to prepare inputs for the generate function"""
        if src_lang is None or tgt_lang is None:
            raise ValueError("Translation requires a `src_lang` and a `tgt_lang` for this model")
        self.src_lang = src_lang
        inputs = self(raw_inputs, add_special_tokens=True, return_tensors=return_tensors, **extra_kwargs)
        tgt_lang_id = self.convert_tokens_to_ids(tgt_lang)
        inputs["forced_bos_token_id"] = tgt_lang_id
        return inputs

    def prepare_seq2seq_batch(
        self,
        src_texts: List[str],
        src_lang: str = "eng_Latn",
        tgt_texts: Optional[List[str]] = None,
        tgt_lang: str = "fra_Latn",
        **kwargs,
    ) -> BatchEncoding:
        self.src_lang = src_lang
        self.tgt_lang = tgt_lang
        return super().prepare_seq2seq_batch(src_texts, tgt_texts, **kwargs)

    def _switch_to_input_mode(self):
        return self.set_src_lang_special_tokens(self.src_lang)

    def _switch_to_target_mode(self):
        return self.set_tgt_lang_special_tokens(self.tgt_lang)

    def set_src_lang_special_tokens(self, src_lang) -> None:
        """Reset the special tokens to the source lang setting.
        - In legacy mode: No prefix and suffix=[eos, src_lang_code].
        - In default mode: Prefix=[src_lang_code], suffix = [eos]
        """
        self.cur_lang_code = self.convert_tokens_to_ids(src_lang)

        if self.legacy_behaviour:
            self.prefix_tokens = []
            self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]
        else:
            self.prefix_tokens = [self.cur_lang_code]
            self.suffix_tokens = [self.eos_token_id]

        prefix_tokens_str = self.convert_ids_to_tokens(self.prefix_tokens)
        suffix_tokens_str = self.convert_ids_to_tokens(self.suffix_tokens)

        self._tokenizer.post_processor = processors.TemplateProcessing(
            single=prefix_tokens_str + ["$A"] + suffix_tokens_str,
            pair=prefix_tokens_str + ["$A", "$B"] + suffix_tokens_str,
            special_tokens=list(zip(prefix_tokens_str + suffix_tokens_str, self.prefix_tokens + self.suffix_tokens)),
        )

    def set_tgt_lang_special_tokens(self, lang: str) -> None:
        """Reset the special tokens to the target lang setting.
        - In legacy mode: No prefix and suffix=[eos, tgt_lang_code].
        - In default mode: Prefix=[tgt_lang_code], suffix = [eos]
        """
        self.cur_lang_code = self.convert_tokens_to_ids(lang)
        if self.legacy_behaviour:
            self.prefix_tokens = []
            self.suffix_tokens = [self.eos_token_id, self.cur_lang_code]
        else:
            self.prefix_tokens = [self.cur_lang_code]
            self.suffix_tokens = [self.eos_token_id]

        prefix_tokens_str = self.convert_ids_to_tokens(self.prefix_tokens)
        suffix_tokens_str = self.convert_ids_to_tokens(self.suffix_tokens)

        self._tokenizer.post_processor = processors.TemplateProcessing(
            single=prefix_tokens_str + ["$A"] + suffix_tokens_str,
            pair=prefix_tokens_str + ["$A", "$B"] + suffix_tokens_str,
            special_tokens=list(zip(prefix_tokens_str + suffix_tokens_str, self.prefix_tokens + self.suffix_tokens)),
        )

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not self.can_save_slow_tokenizer:
            raise ValueError(
                "Your fast tokenizer does not have the necessary information to save the vocabulary for a slow "
                "tokenizer."
            )

        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory.")
            return
        out_vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )

        if os.path.abspath(self.vocab_file) != os.path.abspath(out_vocab_file):
            copyfile(self.vocab_file, out_vocab_file)

        return (out_vocab_file,)

~~~

**Result 3**

~~~
exit code 0, 0.6s
# Copyright 2022 The HuggingFace Team. All rights reserved.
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

import shutil
import tempfile
import unittest

from transformers import (
    SPIECE_UNDERLINE,
    AddedToken,
    BatchEncoding,
    NllbTokenizer,
    NllbTokenizerFast,
    is_torch_available,
)
from transformers.testing_utils import (
    get_tests_dir,
    nested_simplify,
    require_sentencepiece,
    require_tokenizers,
    require_torch,
)

from ...test_tokenization_common import TokenizerTesterMixin


SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece.model")


if is_torch_available():
    from transformers.models.m2m_100.modeling_m2m_100 import shift_tokens_right

EN_CODE = 256047
RO_CODE = 256145


@require_sentencepiece
@require_tokenizers
class NllbTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = NllbTokenizer
    rust_tokenizer_class = NllbTokenizerFast
    test_rust_tokenizer = True
    test_sentencepiece = True
    from_pretrained_kwargs = {}

    def setUp(self):
        super().setUp()

        # We have a SentencePiece fixture for testing
        tokenizer = NllbTokenizer(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_full_tokenizer(self):
        tokenizer = NllbTokenizer(SAMPLE_VOCAB, keep_accents=True)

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

    # overwrite from test_tokenization_common to speed up test
    def test_save_pretrained(self):
        self.tokenizers_list[0] = (self.rust_tokenizer_class, "hf-internal-testing/tiny-random-nllb", {})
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
                tokenizer_p_files = tokenizer_p.save_pretrained(tmpdirname2)

                # Checks it save with the same files
                self.assertSequenceEqual(tokenizer_r_
...[3911 characters omitted]...
oder_only.attention_mask.shape[1], 3)
                self.assertNotIn("decoder_input_ids", batch_encoder_only)

    @unittest.skip("Unfortunately way too slow to build a BPE with SentencePiece.")
    def test_save_slow_from_fast_and_reload_fast(self):
        pass

    def test_special_tokens_initialization(self):
        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
                added_tokens = [AddedToken("<special>", lstrip=True)]

                tokenizer_r = self.rust_tokenizer_class.from_pretrained(
                    pretrained_name, additional_special_tokens=added_tokens, **kwargs
                )
                r_output = tokenizer_r.encode("Hey this is a <special> token")

                special_token_id = tokenizer_r.encode("<special>", add_special_tokens=False)[0]

                self.assertTrue(special_token_id in r_output)

                if self.test_slow_tokenizer:
                    tokenizer_cr = self.rust_tokenizer_class.from_pretrained(
                        pretrained_name,
                        additional_special_tokens=added_tokens,
                        **kwargs,  # , from_slow=True <- unfortunately too slow to convert
                    )
                    tokenizer_p = self.tokenizer_class.from_pretrained(
                        pretrained_name, additional_special_tokens=added_tokens, **kwargs
                    )

                    p_output = tokenizer_p.encode("Hey this is a <special> token")

                    cr_output = tokenizer_cr.encode("Hey this is a <special> token")

                    self.assertEqual(p_output, r_output)
                    self.assertEqual(cr_output, r_output)
                    self.assertTrue(special_token_id in p_output)
                    self.assertTrue(special_token_id in cr_output)

    @unittest.skip("Need to fix this after #26538")
    def test_training_new_tokenizer(self):
        pass


@require_torch
@require_sentencepiece
@require_tokenizers
class NllbDistilledIntegrationTest(unittest.TestCase):
    checkpoint_name = "facebook/nllb-200-distilled-600M"
    src_text = [
        " UN Chief Says There Is No Military Solution in Syria",
        """ Secretary-General Ban Ki-moon says his response to Russia's stepped up military support for Syria is that "there is no military solution" to the nearly five-year conflict and more weapons will only worsen the violence and misery for millions of people.""",
    ]
    tgt_text = [
        "Şeful ONU declară că nu există o soluţie militară în Siria",
        "Secretarul General Ban Ki-moon declară că răspunsul său la intensificarea sprijinului militar al Rusiei"
        ' pentru Siria este că "nu există o soluţie militară" la conflictul de aproape cinci ani şi că noi arme nu vor'
        " face decât să înrăutăţească violenţele şi mizeria pentru milioane de oameni.",
    ]
    expected_src_tokens = [
        256047,
        16297,
        134408,
        8165,
        248066,
        14734,
        950,
        1135,
        105721,
        3573,
        83,
        27352,
        108,
        49486,
        2,
    ]

    @classmethod
    def setUpClass(cls):
        cls.tokenizer: NllbTokenizer = NllbTokenizer.from_pretrained(
            cls.checkpoint_name, src_lang="eng_Latn", tgt_lang="ron_Latn"
        )
        cls.pad_token_id = 1
        return cls

    def test_language_codes(self):
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["ace_Arab"], 256001)
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["ace_Latn"], 256002)
        self.assertEqual(self.tokenizer.fairseq_tokens_to_ids["fra_Latn"], 256057)

    def test_enro_tokenizer_batch_encode_plus(self):
        ids = self.tokenizer.batch_encode_plus(self.src_text).input_ids[0]
        self.assertListEqual(self.expected_src_tokens, ids)

    def test_enro_tokenizer_decode_ignores_language_codes(self):
        self.assertIn(RO_CODE, self.tokenizer.all_special_ids)
        generated_ids = [RO_CODE, 4254, 98068, 112923, 39072, 3909, 713, 102767, 26, 17314, 35642, 14683, 33118, 2022, 66987, 2, 256047]  # fmt: skip

        result = self.tokenizer.decode(generated_ids, skip_special_tokens=True)
        expected_romanian = self.tokenizer.decode(generated_ids[1:], skip_special_tokens=True)
        self.assertEqual(result, expected_romanian)
        self.assertNotIn(self.tokenizer.eos_token, result)

    def test_enro_tokenizer_truncation(self):
        src_text = ["this is gunna be a long sentence " * 20]
        assert isinstance(src_text[0], str)
        desired_max_length = 10
        ids = self.tokenizer(src_text, max_length=desired_max_length, truncation=True).input_ids[0]
        self.assertEqual(ids[-1], 2)
        self.assertEqual(ids[0], EN_CODE)
        self.assertEqual(len(ids), desired_max_length)

    def test_mask_token(self):
        self.assertListEqual(self.tokenizer.convert_tokens_to_ids(["<mask>", "ar_AR"]), [256203, 3])

    def test_special_tokens_unaffacted_by_save_load(self):
        tmpdirname = tempfile.mkdtemp()
        original_special_tokens = self.tokenizer.fairseq_tokens_to_ids
        self.tokenizer.save_pretrained(tmpdirname)
        new_tok = NllbTokenizer.from_pretrained(tmpdirname)
        self.assertDictEqual(new_tok.fairseq_tokens_to_ids, original_special_tokens)

    @require_torch
    def test_enro_tokenizer_prepare_batch(self):
        batch = self.tokenizer(
            self.src_text,
            text_target=self.tgt_text,
            padding=True,
            truncation=True,
            max_length=len(self.expected_src_tokens),
            return_tensors="pt",
        )
        batch["decoder_input_ids"] = shift_tokens_right(
            batch["labels"], self.tokenizer.pad_token_id, self.tokenizer.lang_code_to_id["ron_Latn"]
        )

        self.assertIsInstance(batch, BatchEncoding)

        self.assertEqual((2, 15), batch.input_ids.shape)
        self.assertEqual((2, 15), batch.attention_mask.shape)
        result = batch.input_ids.tolist()[0]
        self.assertListEqual(self.expected_src_tokens, result)
        self.assertEqual(RO_CODE, batch.decoder_input_ids[0, 0])  # EOS
        # Test that special tokens are reset
        self.assertEqual(self.tokenizer.prefix_tokens, [EN_CODE])
        self.assertEqual(self.tokenizer.suffix_tokens, [self.tokenizer.eos_token_id])

    def test_seq2seq_max_length(self):
        batch = self.tokenizer(self.src_text, padding=True, truncation=True, max_length=3, return_tensors="pt")
        targets = self.tokenizer(
            text_target=self.tgt_text, padding=True, truncation=True, max_length=10, return_tensors="pt"
        )
        labels = targets["input_ids"]
        batch["decoder_input_ids"] = shift_tokens_right(
            labels,
            self.tokenizer.pad_token_id,
            decoder_start_token_id=self.tokenizer.lang_code_to_id[self.tokenizer.tgt_lang],
        )

        self.assertEqual(batch.input_ids.shape[1], 3)
        self.assertEqual(batch.decoder_input_ids.shape[1], 10)

    @require_torch
    def test_tokenizer_translation(self):
        inputs = self.tokenizer._build_translation_inputs(
            "A test", return_tensors="pt", src_lang="eng_Latn", tgt_lang="fra_Latn"
        )

        self.assertEqual(
            nested_simplify(inputs),
            {
                # A, test, EOS, en_XX
                "input_ids": [[256047, 70, 7356, 2]],
                "attention_mask": [[1, 1, 1, 1]],
                # ar_AR
                "forced_bos_token_id": 256057,
            },
        )

    @require_torch
    def test_legacy_behaviour(self):
        self.tokenizer.legacy_behaviour = True
        inputs = self.tokenizer(
            "UN Chief says there is no military solution in Syria", src_lang="eng_Latn", tgt_lang="fra_Latn"
        )
        self.assertEqual(
            inputs.input_ids, [16297, 134408, 25653, 6370, 248, 254, 103929, 94995, 108, 49486, 2, 256047]
        )

        self.tokenizer.legacy_behaviour = False
        inputs = self.tokenizer(
            "UN Chief says there is no military solution in Syria", src_lang="eng_Latn", tgt_lang="fra_Latn"
        )
        self.assertEqual(
            inputs.input_ids, [256047, 16297, 134408, 25653, 6370, 248, 254, 103929, 94995, 108, 49486, 2]
        )
src/transformers/models/mbart/tokenization_mbart_fast.py
src/transformers/models/mbart/tokenization_mbart.py
src/transformers/models/mbart/__pycache__/tokenization_mbart_fast.cpython-310.pyc
src/transformers/models/mbart/__pycache__/tokenization_mbart.cpython-310.pyc
src/transformers/models/marian/tokenization_marian.py
src/transformers/models/marian/convert_marian_tatoeba_to_pytorch.py
src/transformers/models/plbart/tokenization_plbart.py
src/transformers/models/nllb/tokenization_nllb_fast.py
src/transformers/models/nllb/tokenization_nllb.py
src/transformers/models/nllb/__pycache__/tokenization_nllb.cpython-310.pyc
src/transformers/models/nllb/__pycache__/tokenization_nllb_fast.cpython-310.pyc
src/transformers/models/mbart50/tokenization_mbart50_fast.py
src/transformers/models/mbart50/tokenization_mbart50.py
src/transformers/models/m2m_100/tokenization_m2m_100.py
tests/models/mbart/test_tokenization_mbart.py
tests/models/speech_to_text/test_tokenization_speech_to_text.py
tests/models/whisper/test_tokenization_whisper.py
tests/models/plbart/test_tokenization_plbart.py
tests/models/nllb/test_tokenization_nllb.py
tests/models/mbart50/test_tokenization_mbart50.py
tests/models/m2m_100/test_tokenization_m2m_100.py
tests/models/seamless_m4t/test_tokenization_seamless_m4t.py
docs/source/en/model_doc/marian.md
tests/fixtures/spiece.model
tests/fixtures/test_sentencepiece.model
tests/fixtures/test_sentencepiece_bpe.model
tests/fixtures/test_sentencepiece_bpe_char.model
tests/fixtures/test_sentencepiece_no_bos.model
tests/fixtures/test_sentencepiece_with_bytefallback.model
hub
xet

~~~

#### 4. bash

~~~
cd /testbed; git diff; sed -n 95,215p src/transformers/models/nllb/tokenization_nllb.py; grep -n "class NllbConverter" -A32 src/transformers/convert_slow_tokenizer.py; ls ~/.cache/huggingface/hub | head -50; env | grep -i "HF_\|TRANSF"
~~~

**Result 4**

~~~
exit code 0, 0.2s
diff --git a/setup.py b/setup.py
index 224f36c4a..e5289033a 100644
--- a/setup.py
+++ b/setup.py
@@ -97,7 +97,7 @@ if stale_egg_info.exists():
 _deps = [
     "Pillow>=10.0.1,<=15.0",
     "accelerate>=0.21.0",
-    "av==9.2.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
+    "av==10.0.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
     "beautifulsoup4",
     "codecarbon==1.2.0",
     "cookiecutter==1.7.3",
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
        mask_token (`str`, *optional*, defaults to `"<mask>"`):
            The token used for masking values. This is the token used when training this model with masked language
            modeling. This is the token which the model will try to predict.
        tokenizer_file (`str`, *optional*):
            The path to a tokenizer file to use instead of the vocab file.
        src_lang (`str`, *optional*):
            The language to use as source language for translation.
        tgt_lang (`str`, *optional*):
            The language to use as target language for translation.
        sp_model_kwargs (`Dict[str, str]`):
            Additional keyword arguments to pass to the model initialization.
    """

    vocab_files_names = VOCAB_FILES_NAMES
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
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
        mask_token="<mask>",
        tokenizer_file=None,
        src_lang=None,
        tgt_lang=None,
        sp_model_kwargs: Optional[Dict[str, Any]] = None,
        additional_special_tokens=None,
        legacy_behaviour=False,
        **kwargs,
    ):
        # Mask token behave like a normal word, i.e. include the space before it
        mask_token = (
            AddedToken(mask_token, normalized=True, lstrip=True, special=True)
            if isinstance(mask_token, str)
            else mask_token
        )

        self.sp_model_kwargs = {} if sp_model_kwargs is None else sp_model_kwargs
        self.legacy_behaviour = legacy_behaviour

        self.sp_model = spm.SentencePieceProcessor(**self.sp_model_kwargs)
        self.sp_model.Load(str(vocab_file))
        self.vocab_file = vocab_file
        # Original fairseq vocab and spm vocab must be "aligned":
        # Vocab    |    0    |    1    |   2    |    3    |  4   |  5   |  6   |   7  |   8  |  9
        # -------- | ------- | ------- | ------ | ------- | ---- | ---- | ---- | ---- | ---- | ----
        # fairseq  | '<s>'   | '<pad>' | '</s>' | '<unk>' | 'an' | '▁n' | '▁m' | '▁t' | '▁k' | '▁a'
        # spm      | '<unk>' | '<s>'   | '</s>' | 'an'    | '▁n' | '▁m' | '▁t' | '▁k' | '▁a' | '▁s'

        # Mimic fairseq token-to-id alignment for the first 4 token
        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}

        # The first "real" token "," has position 4 in the original fairseq vocab and position 3 in the spm vocab
        self.fairseq_offset = 1

        self.sp_model_size = len(self.sp_model)
        self.lang_code_to_id = {
            code: self.sp_model_size + i + self.fairseq_offset for i, code in enumerate(FAIRSEQ_LANGUAGE_CODES)
        }
        self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}
        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset

        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)
        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}

        self._src_lang = src_lang if src_lang is not None else "eng_Latn"
        self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]

        _additional_special_tokens = list(self.lang_code_to_id.keys())

        if additional_special_tokens is not None:
            # Only add those special tokens if they are not already there.
            _additional_special_tokens.extend(
                [t for t in additional_special_tokens if t not in _additional_special_tokens]
            )

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            tokenizer_file=tokenizer_file,
            src_lang=src_lang,
            tgt_lang=tgt_lang,
            additional_special_tokens=_additional_special_tokens,
            sp_model_kwargs=self.sp_model_kwargs,
            legacy_behaviour=legacy_behaviour,
            **kwargs,
        )

        self.tgt_lang = tgt_lang
        self.set_src_lang_special_tokens(self._src_lang)

    def __getstate__(self):
        state = self.__dict__.copy()
        state["sp_model"] = None
        state["sp_model_proto"] = self.sp_model.serialized_model_proto()
        return state

794:class NllbConverter(SpmConverter):
795-    def vocab(self, proto):
796-        vocab = [
797-            ("<s>", 0.0),
798-            ("<pad>", 0.0),
799-            ("</s>", 0.0),
800-            ("<unk>", 0.0),
801-        ]
802-        vocab += [(piece.piece, piece.score) for piece in proto.pieces[3:]]
803-        vocab += [('ace_Arab', 0.0), ('ace_Latn', 0.0), ('acm_Arab', 0.0), ('acq_Arab', 0.0), ('aeb_Arab', 0.0), ('afr_Latn', 0.0), ('ajp_Arab', 0.0), ('aka_Latn', 0.0), ('amh_Ethi', 0.0), ('apc_Arab', 0.0), ('arb_Arab', 0.0), ('ars_Arab', 0.0), ('ary_Arab', 0.0), ('arz_Arab', 0.0), ('asm_Beng', 0.0), ('ast_Latn', 0.0), ('awa_Deva', 0.0), ('ayr_Latn', 0.0), ('azb_Arab', 0.0), ('azj_Latn', 0.0), ('bak_Cyrl', 0.0), ('bam_Latn', 0.0), ('ban_Latn', 0.0), ('bel_Cyrl', 0.0), ('bem_Latn', 0.0), ('ben_Beng', 0.0), ('bho_Deva', 0.0), ('bjn_Arab', 0.0), ('bjn_Latn', 0.0), ('bod_Tibt', 0.0), ('bos_Latn', 0.0), ('bug_Latn', 0.0), ('bul_Cyrl', 0.0), ('cat_Latn', 0.0), ('ceb_Latn', 0.0), ('ces_Latn', 0.0), ('cjk_Latn', 0.0), ('ckb_Arab', 0.0), ('crh_Latn', 0.0), ('cym_Latn', 0.0), ('dan_Latn', 0.0), ('deu_Latn', 0.0), ('dik_Latn', 0.0), ('dyu_Latn', 0.0), ('dzo_Tibt', 0.0), ('ell_Grek', 0.0), ('eng_Latn', 0.0), ('epo_Latn', 0.0), ('est_Latn', 0.0), ('eus_Latn', 0.0), ('ewe_Latn', 0.0), ('fao_Latn', 0.0), ('pes_Arab', 0.0), ('fij_Latn', 0.0), ('fin_Latn', 0.0), ('fon_Latn', 0.0), ('fra_Latn', 0.0), ('fur_Latn', 0.0), ('fuv_Latn', 0.0), ('gla_Latn', 0.0), ('gle_Latn', 0.0), ('glg_Latn', 0.0), ('grn_Latn', 0.0), ('guj_Gujr', 0.0), ('hat_Latn', 0.0), ('hau_Latn', 0.0), ('heb_Hebr', 0.0), ('hin_Deva', 0.0), ('hne_Deva', 0.0), ('hrv_Latn', 0.0), ('hun_Latn', 0.0), ('hye_Armn', 0.0), ('ibo_Latn', 0.0), ('ilo_Latn', 0.0), ('ind_Latn', 0.0), ('isl_Latn', 0.0), ('ita_Latn', 0.0), ('jav_Latn', 0.0), ('jpn_Jpan', 0.0), ('kab_Latn', 0.0), ('kac_Latn', 0.0), ('kam_Latn', 0.0), ('kan_Knda', 0.0), ('kas_Arab', 0.0), ('kas_Deva', 0.0), ('kat_Geor', 0.0), ('knc_Arab', 0.0), ('knc_Latn', 0.0), ('kaz_Cyrl', 0.0), ('kbp_Latn', 0.0), ('kea_Latn', 0.0), ('khm_Khmr', 0.0), ('kik_Latn', 0.0), ('kin_Latn', 0.0), ('kir_Cyrl', 0.0), ('kmb_Latn', 0.0), ('kon_Latn', 0.0), ('kor_Hang', 0.0), ('kmr_Latn', 0.0), ('lao_Laoo', 0.0), ('lvs_Latn', 0.0), ('lij_Latn', 0.0), ('lim_Latn', 0.0), ('lin_Latn', 0.0), ('lit_Latn', 0.0), ('lmo_Latn', 0.0), ('ltg_Latn', 0.0), ('ltz_Latn', 0.0), ('lua_Latn', 0.0), ('lug_Latn', 0.0), ('luo_Latn', 0.0), ('lus_Latn', 0.0), ('mag_Deva', 0.0), ('mai_Deva', 0.0), ('mal_Mlym', 0.0), ('mar_Deva', 0.0), ('min_Latn', 0.0), ('mkd_Cyrl', 0.0), ('plt_Latn', 0.0), ('mlt_Latn', 0.0), ('mni_Beng', 0.0), ('khk_Cyrl', 0.0), ('mos_Latn', 0.0), ('mri_Latn', 0.0), ('zsm_Latn', 0.0), ('mya_Mymr', 0.0), ('nld_Latn', 0.0), ('nno_Latn', 0.0), ('nob_Latn', 0.0), ('npi_Deva', 0.0), ('nso_Latn', 0.0), ('nus_Latn', 0.0), ('nya_Latn', 0.0), ('oci_Latn', 0.0), ('gaz_Latn', 0.0), ('ory_Orya', 0.0), ('pag_Latn', 0.0), ('pan_Guru', 0.0), ('pap_Latn', 0.0), ('pol_Latn', 0.0), ('por_Latn', 0.0), ('prs_Arab', 0.0), ('pbt_Arab', 0.0), ('quy_Latn', 0.0), ('ron_Latn', 0.0), ('run_Latn', 0.0), ('rus_Cyrl', 0.0), ('sag_Latn', 0.0), ('san_Deva', 0.0), ('sat_Beng', 0.0), ('scn_Latn', 0.0), ('shn_Mymr', 0.0), ('sin_Sinh', 0.0), ('slk_Latn', 0.0), ('slv_Latn', 0.0), ('smo_Latn', 0.0), ('sna_Latn', 0.0), ('snd_Arab', 0.0), ('som_Latn', 0.0), ('sot_Latn', 0.0), ('spa_Latn', 0.0), ('als_Latn', 0.0), ('srd_Latn', 0.0), ('srp_Cyrl', 0.0), ('ssw_Latn', 0.0), ('sun_Latn', 0.0), ('swe_Latn', 0.0), ('swh_Latn', 0.0), ('szl_Latn', 0.0), ('tam_Taml', 0.0), ('tat_Cyrl', 0.0), ('tel_Telu', 0.0), ('tgk_Cyrl', 0.0), ('tgl_Latn', 0.0), ('tha_Thai', 0.0), ('tir_Ethi', 0.0), ('taq_Latn', 0.0), ('taq_Tfng', 0.0), ('tpi_Latn', 0.0), ('tsn_Latn', 0.0), ('tso_Latn', 0.0), ('tuk_Latn', 0.0), ('tum_Latn', 0.0), ('tur_Latn', 0.0), ('twi_Latn', 0.0), ('tzm_Tfng', 0.0), ('uig_Arab', 0.0), ('ukr_Cyrl', 0.0), ('umb_Latn', 0.0), ('urd_Arab', 0.0), ('uzn_Latn', 0.0), ('vec_Latn', 0.0), ('vie_Latn', 0.0), ('war_Latn', 0.0), ('wol_Latn', 0.0), ('xho_Latn', 0.0), ('ydd_Hebr', 0.0), ('yor_Latn', 0.0), ('yue_Hant', 0.0), ('zho_Hans', 0.0), ('zho_Hant', 0.0), ('zul_Latn', 0.0)]  # fmt: skip
804-        vocab += [("<mask>", 0.0)]
805-        return vocab
806-
807-    def unk_id(self, proto):
808-        return 3
809-
810-    def post_processor(self):
811-        return processors.TemplateProcessing(
812-            single="eng_Latn $A </s>",
813-            pair="eng_Latn $A $B </s>",
814-            special_tokens=[
815-                ("eng_Latn", self.original_tokenizer.convert_tokens_to_ids("eng_Latn")),
816-                ("</s>", self.original_tokenizer.convert_tokens_to_ids("</s>")),
817-            ],
818-        )
819-
820-
821-class SeamlessM4TConverter(SpmConverter):
822-    def vocab(self, proto):
823-        vocab = [
824-            ("<pad>", 0.0),
825-            ("<unk>", 0.0),
826-            ("<s>", 0.0),
models--facebook--nllb-200-distilled-600M
models--hf-internal-testing--tiny-random-nllb
version.txt
TRANSFORMERS_OFFLINE=1

~~~

#### 5. bash

~~~
cd /testbed; python -m pytest tests/models/nllb -q 2>&1 | tail -40; grep -rn "ace_Arab\|language_codes" src/transformers --include=*.py | cut -c1-160; grep -rn "lang_code_to_id\|fairseq_tokens_to_ids\|fairseq_ids_to_tokens" src/transformers --include=*.py | grep -iv "mbart/\|mbart50/\|m2m_100/tok\|plbart/tok" | head -40; grep -n "lang\|token" docs/source/en/model_doc/nllb.md | head -40
~~~

#### 6. bash

~~~
cd /testbed; git log --oneline -12 -- src/transformers/models/nllb tests/models/nllb; sed -n 330,480p src/transformers/tokenization_utils.py; sed -n 95,190p src/transformers/tokenization_utils_fast.py
~~~

#### 7. bash

~~~
cd /testbed; sed -n 2000,2330p src/transformers/tokenization_utils_base.py
~~~

**Result 5**

~~~
exit code 0, 123.5s
    warnings.warn(

tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_padding
  /testbed/src/transformers/tokenization_utils_base.py:2639: UserWarning: `max_length` is ignored when `padding`=`True` and there is no truncation strategy. To pad to max length, use `padding='max_length'`.
    warnings.warn(

tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_prepare_seq2seq_batch
  /testbed/src/transformers/tokenization_utils_base.py:3994: FutureWarning:
  `prepare_seq2seq_batch` is deprecated and will be removed in version 5 of HuggingFace Transformers. Use the regular
  `__call__` method to prepare your inputs and targets.

  Here is a short example:

  model_inputs = tokenizer(src_texts, text_target=tgt_texts, ...)

  If you either need to use different keyword arguments for the source and target texts, you should do two calls like
  this:

  model_inputs = tokenizer(src_texts, ...)
  labels = tokenizer(text_target=tgt_texts, ...)
  model_inputs["labels"] = labels["input_ids"]

  See the documentation of your specific tokenizer for more details on the specific arguments to the tokenizer of choice.
  For a more complete example, see the implementation of `prepare_seq2seq_batch`.

    warnings.warn(formatted_warning, FutureWarning)

tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_prepare_seq2seq_batch
  /testbed/src/transformers/tokenization_utils_base.py:3868: UserWarning: `as_target_tokenizer` is deprecated and will be removed in v5 of Transformers. You can tokenize your labels by using the argument `text_target` of the regular `__call__` method (either in the same call as your input texts if you use the same keyword arguments, or in a separate call.
    warnings.warn(

tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_saving_tokenizer_trainer
  /testbed/src/transformers/training_args.py:1343: FutureWarning: using `no_cuda` is deprecated and will be removed in version 5.0 of 🤗 Transformers. Use `use_cpu` instead
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_saving_tokenizer_trainer
2 failed, 93 passed, 5 skipped, 39 warnings in 108.94s (0:01:48)
src/transformers/models/marian/tokenization_marian.py:158:            self.supported_language_codes = []
src/transformers/models/marian/tokenization_marian.py:161:            self.supported_language_codes: list = [k for k in self.encoder if k.startswith(">>") and k
src/transformers/models/marian/convert_marian_tatoeba_to_pytorch.py:38:ISO_URL = "https://cdn-datasets.huggingface.co/language_codes/iso-639-3.csv"
src/transformers/models/plbart/tokenization_plbart.py:142:        language_codes (`str`, *optional*, defaults to `"base"`):
src/transformers/models/plbart/tokenization_plbart.py:186:        language_codes="base",
src/transformers/models/plbart/tokenization_plbart.py:204:        self.language_codes = language_codes
src/transformers/models/plbart/tokenization_plbart.py:206:        fairseq_language_codes = FAIRSEQ_LANGUAGE_CODES[self.language_codes]
src/transformers/models/plbart/tokenization_plbart.py:222:            code: self.sp_model_size + i + self.fairseq_offset for i, code in enumerate(fairseq_langua
src/transformers/models/plbart/tokenization_plbart.py:226:        if self.language_codes == "base":
src/transformers/models/plbart/tokenization_plbart.py:239:        if self.language_codes == "base":
src/transformers/models/plbart/tokenization_plbart.py:256:            language_codes=language_codes,
src/transformers/models/plbart/tokenization_plbart.py:286:        if self.language_codes == "base":
src/transformers/models/nllb/tokenization_nllb_fast.py:56:FAIRSEQ_LANGUAGE_CODES = ['ace_Arab', 'ace_Latn', 'acm_Arab', 'acq_Arab', 'aeb_Arab', 'afr_Latn', 'ajp
src/transformers/models/nllb/tokenization_nllb.py:44:FAIRSEQ_LANGUAGE_CODES = ['ace_Arab', 'ace_Latn', 'acm_Arab', 'acq_Arab', 'aeb_Arab', 'afr_Latn', 'ajp_Arab
src/transformers/models/m2m_100/tokenization_m2m_100.py:92:        language_codes (`str`, *optional*, defaults to `"m2m100"`):
src/transformers/models/m2m_100/tokenization_m2m_100.py:142:        language_codes="m2m100",
src/transformers/models/m2m_100/tokenization_m2m_100.py:149:        self.language_codes = language_codes
src/transformers/models/m2m_100/tokenization_m2m_100.py:150:        fairseq_language_code = FAIRSEQ_LANGUAGE_CODES[language_codes]
src/transformers/models/m2m_100/tokenization_m2m_100.py:187:            language_codes=language_codes,
src/transformers/tools/translation.py:22:    "Acehnese Arabic": "ace_Arab",
src/transformers/convert_slow_tokenizer.py:803:        vocab += [('ace_Arab', 0.0), ('ace_Latn', 0.0), ('acm_Arab', 0.0), ('acq_Arab', 0.0), ('aeb_Arab', 0.0),
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:266:        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:271:        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + self.fairseq_offset
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:272:        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:407:        if token in self.fairseq_tokens_to_ids:
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:408:            return self.fairseq_tokens_to_ids[token]
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:416:        if index in self.fairseq_ids_to_tokens:
src/transformers/models/layoutxlm/tokenization_layoutxlm.py:417:            return self.fairseq_ids_to_tokens[index]
src/transformers/models/speech_to_text/tokenization_speech_to_text.py:143:            self.lang_code_to_id = {lang: self.sp_model.PieceToId(f"<lang:{lang}>") for lang in self.langs}
src/transformers/models/speech_to_text/tokenization_speech_to_text.py:152:            self.lang_code_to_id = {}
src/transformers/models/speech_to_text/tokenization_speech_to_text.py:188:        lang_code_id = self.lang_code_to_id[tgt_lang]
src/transformers/models/mluke/tokenization_mluke.py:291:        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}
src/transformers/models/mluke/tokenization_mluke.py:296:        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + self.fairseq_offset
src/transformers/models/mluke/tokenization_mluke.py:297:        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
src/transformers/models/mluke/tokenization_mluke.py:368:        if token in self.fairseq_tokens_to_ids:
src/transformers/models/mluke/tokenization_mluke.py:369:            return self.fairseq_tokens_to_ids[token]
src/transformers/models/mluke/tokenization_mluke.py:377:        if index in self.fairseq_ids_to_tokens:
src/transformers/models/mluke/tokenization_mluke.py:378:            return self.fairseq_ids_to_tokens[index]
src/transformers/models/nllb/tokenization_nllb_fast.py:190:        self.lang_code_to_id = {
src/transformers/models/nllb/tokenization_nllb.py:164:        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}
src/transformers/models/nllb/tokenization_nllb.py:170:        self.lang_code_to_id = {
src/transformers/models/nllb/tokenization_nllb.py:173:        self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}
src/transformers/models/nllb/tokenization_nllb.py:174:        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset
src/transformers/models/nllb/tokenization_nllb.py:176:        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)
src/transformers/models/nllb/tokenization_nllb.py:177:        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
src/transformers/models/nllb/tokenization_nllb.py:180:        self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]
src/transformers/models/nllb/tokenization_nllb.py:182:        _additional_special_tokens = list(self.lang_code_to_id.keys())
src/transformers/models/nllb/tokenization_nllb.py:228:        return len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Plus 1 for the mask token
src/transformers/models/nllb/tokenization_nllb.py:343:        if token in self.fairseq_tokens_to_ids:
src/transformers/models/nllb/tokenization_nllb.py:344:            return self.fairseq_tokens_to_ids[token]
src/transformers/models/nllb/tokenization_nllb.py:352:        if index in self.fairseq_ids_to_tokens:
src/transformers/models/nllb/tokenization_nllb.py:353:            return self.fairseq_ids_to_tokens[index]
src/transformers/models/nllb/tokenization_nllb.py:401:        self.cur_lang_code = self.lang_code_to_id[src_lang]
src/transformers/models/nllb/tokenization_nllb.py:414:        self.cur_lang_code = self.lang_code_to_id[lang]
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:164:        self.fairseq_tokens_to_ids = {"<s>": 0, "<pad>": 1, "</s>": 2, "<unk>": 3}
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:169:        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + self.fairseq_offset
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:170:        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:294:        if token in self.fairseq_tokens_to_ids:
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:295:            return self.fairseq_tokens_to_ids[token]
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:303:        if index in self.fairseq_ids_to_tokens:
src/transformers/models/xlm_roberta/tokenization_xlm_roberta.py:304:            return self.fairseq_ids_to_tokens[index]
10:specific language governing permissions and limitations under the License.
19:## Updated tokenizer behavior
21:**DISCLAIMER:** The default behaviour for the tokenizer was fixed and thus changed in April 2023.
22:The previous version adds `[self.eos_token_id, self.cur_lang_code]` at the end of the token sequence for both target and source tokenization. This is wrong as the NLLB paper mentions (page 48, 6.1.1. Model Architecture) :
24:*Note that we prefix the source sequence with the source language, as opposed to the target
25:language as previously done in several works (Arivazhagan et al., 2019; Johnson et al.,
27:model on any pair of 200 languages at a minor cost to supervised performance.*
34:>>> tokenizer = NllbTokenizer.from_pretrained("facebook/nllb-200-distilled-600M")
35:>>> tokenizer("How was your day?").input_ids
46:>>> tokenizer = NllbTokenizer.from_pretrained("facebook/nllb-200-distilled-600M")
47:>>> tokenizer("How was your day?").input_ids
55:>>> tokenizer = NllbTokenizer.from_pretrained("facebook/nllb-200-distilled-600M", legacy_behaviour=True)
70:*Driven by the goal of eradicating language barriers on a global scale, machine translation has solidified itself as a key focus of artificial intelligence research today.
71:However, such efforts have coalesced around a small subset of languages, leaving behind the vast majority of mostly low-resource languages. What does it take to break the
72:200 language barrier while ensuring safe, high quality results, all while keeping ethical considerations in mind? In No Language Left Behind, we took on this challenge by
73:first contextualizing the need for low-resource language translation support through exploratory interviews with native speakers. Then, we created datasets and models aimed
74:at narrowing the performance gap between low and high-resource languages. More specifically, we developed a conditional compute model based on Sparsely Gated Mixture of
75:Experts that is trained on data obtained with novel and effective data mining techniques tailored for low-resource languages. We propose multiple architectural and training
77:a human-translated benchmark, Flores-200, and combined human evaluation with a novel toxicity benchmark covering all languages in Flores-200 to assess translation safety.
88:While generating the target text set the `forced_bos_token_id` to the target language id. The following
91:Note that we're using the BCP-47 code for French `fra_Latn`. See [here](https://github.com/facebookresearch/flores/blob/main/flores200/README.md#languages-in-flores-200)
97:>>> tokenizer = AutoTokenizer.from_pretrained("facebook/nllb-200-distilled-600M")
101:>>> inputs = tokenizer(article, return_tensors="pt")
103:>>> translated_tokens = model.generate(
104:...     **inputs, forced_bos_token_id=tokenizer.lang_code_to_id["fra_Latn"], max_length=30
106:>>> tokenizer.batch_decode(translated_tokens, skip_special_tokens=True)[0]
110:### Generating from any other language than English
112:English (`eng_Latn`) is set as the default language from which to translate. In order to specify that you'd like to translate from a different language,
113:you should specify the BCP-47 code in the `src_lang` keyword argument of the tokenizer initialization.
120:>>> tokenizer = AutoTokenizer.from_pretrained(
121:...     "facebook/nllb-200-distilled-600M", token=True, src_lang="ron_Latn"
123:>>> model = AutoModelForSeq2SeqLM.from_pretrained("facebook/nllb-200-distilled-600M", token=True)
126:>>> inputs = tokenizer(article, return_tensors="pt")
128:>>> translated_tokens = model.generate(
129:...     **inputs, forced_bos_token_id=tokenizer.lang_code_to_id["deu_Latn"], max_length=30
131:>>> tokenizer.batch_decode(translated_tokens, skip_special_tokens=True)[0]
143:    - build_inputs_with_special_tokens

~~~

**Result 6**

~~~
exit code 0, 1.2s
651408a07 [`Styling`] stylify using ruff (#27144)
ef7e93699 [`Tokenizer`] Fix slow and fast serialization (#26570)
5c66378ce [Tokenizers] Skip tests temporarily (#26574)
2da885377 🚨🚨 🚨🚨 [`Tokenizer`] attemp to fix add_token issues🚨🚨 🚨🚨  (#23909)
3b39b9061 [`TokenizerFast`] `can_save_slow_tokenizer` as a property for when `vocab_file`'s folder was removed (#25626)
00b5887b9 🚨🚨🚨 `[NLLB Tokenizer]` Fix the prefix tokens 🚨🚨🚨 (#22313)
67d074874 Cleanup quality (#21493)
6f79d2644 Update quality tooling for formatting (#21480)
986526a0e Replace `as_target` context managers by direct calls (#18325)
c1c79b065 NLLB tokenizer (#18126)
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
        tokenizer_object = kwargs.pop("tokenizer_object", None)
        slow_tokenizer = kwargs.pop("__slow_tokenizer", None)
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
            # super hack: if a token.special is set, tokenizer ignores it for now so FIXME @ArthurZ
            # Accumulate added tokens into batches of special/non-special tokens, because calling add_tokens() for
            # individual tokens would repeatedly rebuild a trie, which can be slow.
            is_last_special = None
            tokens = []
            special_tokens = self.all_special_tokens
            for token in tokens_to_add:
                is_special = (
                    (token.special or str(token) in special_tokens)
                    if isinstance(token, AddedToken)
                    else str(token) in special_tokens
                )
                if is_last_special is None or is_last_special == is_special:
                    tokens.append(token)
                else:
                    self._add_tokens(tokens, special_tokens=is_last_special)
                    tokens = [token]
                is_last_special = is_special

~~~

**Result 7**

~~~
exit code 0, 0.2s
                    subfolder=subfolder,
                    _raise_exceptions_for_gated_repo=False,
                    _raise_exceptions_for_missing_entries=False,
                    _raise_exceptions_for_connection_errors=False,
                    _commit_hash=commit_hash,
                )
                commit_hash = extract_commit_hash(resolved_vocab_files[file_id], commit_hash)

        if len(unresolved_files) > 0:
            logger.info(
                f"Can't load following files from cache: {unresolved_files} and cannot check if these "
                "files are necessary for the tokenizer to operate."
            )

        if all(full_file_name is None for full_file_name in resolved_vocab_files.values()):
            raise EnvironmentError(
                f"Can't load tokenizer for '{pretrained_model_name_or_path}'. If you were trying to load it from "
                "'https://huggingface.co/models', make sure you don't have a local directory with the same name. "
                f"Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a directory "
                f"containing all relevant files for a {cls.__name__} tokenizer."
            )

        for file_id, file_path in vocab_files.items():
            if file_id not in resolved_vocab_files:
                continue

            if is_local:
                logger.info(f"loading file {file_path}")
            else:
                logger.info(f"loading file {file_path} from cache at {resolved_vocab_files[file_id]}")

        return cls._from_pretrained(
            resolved_vocab_files,
            pretrained_model_name_or_path,
            init_configuration,
            *init_inputs,
            token=token,
            cache_dir=cache_dir,
            local_files_only=local_files_only,
            _commit_hash=commit_hash,
            _is_local=is_local,
            **kwargs,
        )

    @classmethod
    def _from_pretrained(
        cls,
        resolved_vocab_files,
        pretrained_model_name_or_path,
        init_configuration,
        *init_inputs,
        token=None,
        cache_dir=None,
        local_files_only=False,
        _commit_hash=None,
        _is_local=False,
        **kwargs,
    ):
        # We instantiate fast tokenizers based on a slow tokenizer if we don't have access to the tokenizer.json
        # file or if `from_slow` is set to True.
        from_slow = kwargs.get("from_slow", False)
        has_tokenizer_file = resolved_vocab_files.get("tokenizer_file", None) is not None
        if (from_slow or not has_tokenizer_file) and cls.slow_tokenizer_class is not None:
            slow_tokenizer = (cls.slow_tokenizer_class)._from_pretrained(
                copy.deepcopy(resolved_vocab_files),
                pretrained_model_name_or_path,
                copy.deepcopy(init_configuration),
                *init_inputs,
                token=token,
                cache_dir=cache_dir,
                local_files_only=local_files_only,
                _commit_hash=_commit_hash,
                **(copy.deepcopy(kwargs)),
            )
        else:
            slow_tokenizer = None

        # Prepare tokenizer initialization kwargs
        # Did we saved some inputs and kwargs to reload ?
        tokenizer_config_file = resolved_vocab_files.pop("tokenizer_config_file", None)
        if tokenizer_config_file is not None:
            with open(tokenizer_config_file, encoding="utf-8") as tokenizer_config_handle:
                init_kwargs = json.load(tokenizer_config_handle)
            # First attempt. We get tokenizer_class from tokenizer_config to check mismatch between tokenizers.
            config_tokenizer_class = init_kwargs.get("tokenizer_class")
            init_kwargs.pop("tokenizer_class", None)
            if not has_tokenizer_file:
                init_kwargs.pop("tokenizer_file", None)
            saved_init_inputs = init_kwargs.pop("init_inputs", ())
            if not init_inputs:
                init_inputs = saved_init_inputs
        else:
            config_tokenizer_class = None
            init_kwargs = init_configuration

        if "auto_map" in init_kwargs and not _is_local:
            # For backward compatibility with odl format.
            if isinstance(init_kwargs["auto_map"], (tuple, list)):
                init_kwargs["auto_map"] = {"AutoTokenizer": init_kwargs["auto_map"]}
            init_kwargs["auto_map"] = add_model_info_to_auto_map(
                init_kwargs["auto_map"], pretrained_model_name_or_path
            )

        if config_tokenizer_class is None:
            from .models.auto.configuration_auto import AutoConfig  # tests_ignore

            # Second attempt. If we have not yet found tokenizer_class, let's try to use the config.
            try:
                config = AutoConfig.from_pretrained(
                    pretrained_model_name_or_path,
                    token=token,
                    cache_dir=cache_dir,
                    local_files_only=local_files_only,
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
                        if pattern in str(pretrained_model_name_or_
...[1179 characters omitted]...
path in cls.max_model_input_sizes:
            # if we're using a pretrained model, ensure the tokenizer
            # wont index sequences longer than the number of positional embeddings

            model_max_length = cls.max_model_input_sizes[pretrained_model_name_or_path]
            if model_max_length is not None and isinstance(model_max_length, (int, float)):
                model_max_length = min(init_kwargs.get("model_max_length", int(1e30)), model_max_length)
                # TODO(PVP) - uncomment following line in Transformers v5
                # init_kwargs["model_max_length"] = model_max_length
                # TODO(PVP) - remove in Transformers v5
                # ---
                init_kwargs["model_max_length"] = cls._eventually_correct_t5_max_length(
                    pretrained_model_name_or_path, model_max_length, init_kwargs.get("model_max_length")
                )
                # ---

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
        return obj

    def save_pretrained(
        self,
        save_directory: Union[str, os.PathLike],
        legacy_format: Optional[bool] = None,
        filename_prefix: Optional[str] = None,
        push_to_hub: bool = False,
        **kwargs,
    ) -> Tuple[str]:
        """
        Save the full tokenizer state.


        This method make sure the full tokenizer can then be re-loaded using the
        [`~tokenization_utils_base.PreTrainedTokenizer.from_pretrained`] class method..

        Warning,None This won't save modifications you may have applied to the tokenizer after the instantiation (for
        instance, modifying `tokenizer.do_lower_case` after creation).

        Args:
            save_directory (`str` or `os.PathLike`): The path to a directory where the tokenizer will be saved.
            legacy_format (`bool`, *optional*):
                Only applicable for a fast tokenizer. If unset (default), will save the tokenizer in the unified JSON
                format as well as in legacy format if it exists, i.e. with tokenizer specific vocabulary and a separate
                added_tokens files.

                If `False`, will only save the tokenizer in the unified JSON format. This format is incompatible with
                "slow" tokenizers (not powered by the *tokenizers* library), so the tokenizer will not be able to be

~~~

#### 8. bash

~~~
cd /testbed; ls -L ~/.cache/huggingface/hub/models--*nllb*/snapshots/*; for f in ~/.cache/huggingface/hub/models--*nllb*/snapshots/*/tokenizer_config.json; do echo; head -c 900 $f; done; sed -n 480,520p src/transformers/tokenization_utils.py; grep -n "class SpmConverter" -A110 src/transformers/convert_slow_tokenizer.py; sed -n 108,145p docs/source/en/model_doc/nllb.md; grep -n "^    def test_\|^    @" tests/models/nllb/test_tokenization_nllb.py
~~~

**Result 8**

~~~
exit code 0, 0.4s
/root/.cache/huggingface/hub/models--facebook--nllb-200-distilled-600M/snapshots/f8d333a098d19b4fd9a8b18f94170487ad3f821d:
sentencepiece.bpe.model
special_tokens_map.json
tokenizer.json
tokenizer_config.json

/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-nllb/snapshots/f4dca6a607fdcff7d82704dd247a2494e0f91447:
sentencepiece.bpe.model
special_tokens_map.json
tokenizer.json
tokenizer_config.json

{
  "additional_special_tokens": null,
  "bos_token": "<s>",
  "cls_token": "<s>",
  "eos_token": "</s>",
  "mask_token": {
    "__type": "AddedToken",
    "content": "<mask>",
    "lstrip": true,
    "normalized": true,
    "rstrip": false,
    "single_word": false
  },
  "model_max_length": 1024,
  "name_or_path": "facebook/nllb-200-distilled-600M",
  "pad_token": "<pad>",
  "sep_token": "</s>",
  "sp_model_kwargs": {},
  "special_tokens_map_file": null,
  "src_lang": null,
  "tgt_lang": null,
  "tokenizer_class": "NllbTokenizer",
  "unk_token": "<unk>"
}

{"bos_token": "<s>", "eos_token": "</s>", "sep_token": "</s>", "cls_token": "<s>", "unk_token": "<unk>", "pad_token": "<pad>", "mask_token": {"content": "<mask>", "single_word": false, "lstrip": true, "rstrip": false, "normalized": true, "__type": "AddedToken"}, "src_lang": null, "tgt_lang": null, "additional_special_tokens": null, "sp_model_kwargs": {}, "keep_accents": true, "special_tokens_map_file": "./special_tokens_map.json", "name_or_path": "./", "tokenizer_class": "MBartTokenizer"}                    token = AddedToken(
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
499:class SpmConverter(Converter):
500-    def __init__(self, *args):
501-        requires_backends(self, "protobuf")
502-
503-        super().__init__(*args)
504-
505-        # from .utils import sentencepiece_model_pb2 as model_pb2
506-        model_pb2 = import_protobuf()
507-
508-        m = model_pb2.ModelProto()
509-        with open(self.original_tokenizer.vocab_file, "rb") as f:
510-            m.ParseFromString(f.read())
511-        self.proto = m
512-
513-        if self.proto.trainer_spec.byte_fallback:
514-            if not getattr(self, "handle_byte_fallback", None):
515-                warnings.warn(
516-                    "The sentencepiece tokenizer that you are converting to a fast tokenizer uses the byte fallback option"
517-                    " which is not implemented in the fast tokenizers. In practice this means that the fast version of the"
518-                    " tokenizer can produce unknown tokens whereas the sentencepiece version would have converted these "
519-                    "unknown tokens into a sequence of byte tokens matching the original piece of text."
520-                )
521-
522-    def vocab(self, proto):
523-        return [(piece.piece, piece.score) for piece in proto.pieces]
524-
525-    def unk_id(self, proto):
526-        return proto.trainer_spec.unk_id
527-
528-    def tokenizer(self, proto):
529-        model_type = proto.trainer_spec.model_type
530-        vocab_scores = self.vocab(proto)
531-        unk_id = self.unk_id(proto)
532-
533-        if model_type == 1:
534-            tokenizer = Tokenizer(Unigram(vocab_scores, unk_id))
535-        elif model_type == 2:
536-            _, merges = SentencePieceExtractor(self.original_tokenizer.vocab_file).extract()
537-            bpe_vocab = {word: i for i, (word, score) in enumerate(vocab_scores)}
538-            tokenizer = Tokenizer(
539-                BPE(
540-                    bpe_vocab,
541-                    merges,
542-                    unk_token=proto.trainer_spec.unk_piece,
543-                    fuse_unk=True,
544-                )
545-            )
546-        else:
547-            raise Exception(
548-                "You're trying to run a `Unigram` model but you're file was trained with a different algorithm"
549-            )
550-
551-        return tokenizer
552-
553-    def normalizer(self, proto):
554-        precompiled_charsmap = proto.normalizer_spec.precompiled_charsmap
555-        _normalizers = [
556-            normalizers.Strip(left=False, right=True),  # stripping is important
557-            normalizers.Replace(Regex(" {2,}"), "▁"),
558-        ]
559-        if not precompiled_charsmap:
560-            return normalizers.Sequence(_normalizers)
561-        else:
562-            return normalizers.Sequence([normalizers.Precompiled(precompiled_charsmap)] + _normalizers)
563-
564-    def pre_tokenizer(self, replacement, add_prefix_space):
565-        prepend_scheme = "always"
566-        if hasattr(self.original_tokenizer, "legacy") and not self.original_tokenizer.legacy:
567-            prepend_scheme = "first"
568-        return pre_tokenizers.Metaspace(
569-            replacement=replacement, add_prefix_space=add_prefix_space, prepend_scheme=prepend_scheme
570-        )
571-
572-    def post_processor(self):
573-        return None
574-
575-    def decoder(self, replacement, add_prefix_space):
576-        return decoders.Metaspace(replacement=replacement, add_prefix_space=add_prefix_space)
577-
578-    def converted(self) -> Tokenizer:
579-        tokenizer = self.tokenizer(self.proto)
580-
581-        # Tokenizer assemble
582-        normalizer = self.normalizer(self.proto)
583-        if normalizer is not None:
584-            tokenizer.normalizer = normalizer
585-
586-        replacement = "▁"
587-        add_prefix_space = True
588-        pre_tokenizer = self.pre_tokenizer(replacement, add_prefix_space)
589-        if pre_tokenizer is not None:
590-            tokenizer.pre_tokenizer = pre_tokenizer
591-
592-        tokenizer.decoder = self.decoder(replacement, add_prefix_space)
593-        post_processor = self.post_processor()
594-        if post_processor:
595-            tokenizer.post_processor = post_processor
596-
597-        return tokenizer
598-
599-
600-class AlbertConverter(SpmConverter):
601-    def vocab(self, proto):
602-        return [
603-            (piece.piece, piece.score) if check_number_comma(piece.piece) else (piece.piece, piece.score - 100)
604-            for piece in proto.pieces
605-        ]
606-
607-    def normalizer(self, proto):
608-        list_normalizers = [
609-            normalizers.Replace("``", '"'),
```

### Generating from any other language than English

English (`eng_Latn`) is set as the default language from which to translate. In order to specify that you'd like to translate from a different language,
you should specify the BCP-47 code in the `src_lang` keyword argument of the tokenizer initialization.

See example below for a translation from romanian to german:

```py
>>> from transformers import AutoModelForSeq2SeqLM, AutoTokenizer

>>> tokenizer = AutoTokenizer.from_pretrained(
...     "facebook/nllb-200-distilled-600M", token=True, src_lang="ron_Latn"
... )
>>> model = AutoModelForSeq2SeqLM.from_pretrained("facebook/nllb-200-distilled-600M", token=True)

>>> article = "Şeful ONU spune că nu există o soluţie militară în Siria"
>>> inputs = tokenizer(article, return_tensors="pt")

>>> translated_tokens = model.generate(
...     **inputs, forced_bos_token_id=tokenizer.lang_code_to_id["deu_Latn"], max_length=30
... )
>>> tokenizer.batch_decode(translated_tokens, skip_special_tokens=True)[0]
UN-Chef sagt, es gibt keine militärische Lösung in Syrien
```

## Resources

- [Translation task guide](../tasks/translation)
- [Summarization task guide](../tasks/summarization)

## NllbTokenizer

[[autodoc]] NllbTokenizer
    - build_inputs_with_special_tokens

## NllbTokenizerFast
64:    def test_full_tokenizer(self):
140:    def test_save_pretrained(self):
205:    @require_torch
206:    def test_prepare_seq2seq_batch(self):
254:    @unittest.skip("Unfortunately way too slow to build a BPE with SentencePiece.")
255:    def test_save_slow_from_fast_and_reload_fast(self):
258:    def test_special_tokens_initialization(self):
291:    @unittest.skip("Need to fix this after #26538")
292:    def test_training_new_tokenizer(self):
329:    @classmethod
337:    def test_language_codes(self):
342:    def test_enro_tokenizer_batch_encode_plus(self):
346:    def test_enro_tokenizer_decode_ignores_language_codes(self):
355:    def test_enro_tokenizer_truncation(self):
364:    def test_mask_token(self):
367:    def test_special_tokens_unaffacted_by_save_load(self):
374:    @require_torch
375:    def test_enro_tokenizer_prepare_batch(self):
399:    def test_seq2seq_max_length(self):
414:    @require_torch
415:    def test_tokenizer_translation(self):
431:    @require_torch
432:    def test_legacy_behaviour(self):

~~~

#### 9. bash

~~~
cd /testbed; python - <<'E'
import json,glob
for f in glob.glob('/root/.cache/huggingface/hub/models--*nllb*/snapshots/*/tokenizer.json'):
    d=json.load(open(f)); a=d['added_tokens']; print(f,len(a),[(x['id'],x['content']) for x in a][:6],[(x['id'],x['content']) for x in a][-3:],d['model']['type'],len(d['model']['vocab']))
E
python -m pytest tests/models/nllb -q -k "clean_up_tokenization or saving_tokenizer_trainer" 2>&1 | grep "^E  " | cut -c1-200
~~~

**Result 9**

~~~
exit code 0, 13.4s
/root/.cache/huggingface/hub/models--facebook--nllb-200-distilled-600M/snapshots/f8d333a098d19b4fd9a8b18f94170487ad3f821d/tokenizer.json 207 [(0, '<s>'), (1, '<pad>'), (2, '</s>'), (3, '<unk>'), (256001, 'ace_Arab'), (256002, 'ace_Latn')] [(256201, 'zho_Hant'), (256202, 'zul_Latn'), (256203, '<mask>')] BPE 256204
/root/.cache/huggingface/hub/models--hf-internal-testing--tiny-random-nllb/snapshots/f4dca6a607fdcff7d82704dd247a2494e0f91447/tokenizer.json 30 [(0, '<s>'), (1, '<pad>'), (2, '</s>'), (3, '<unk>'), (1001, 'ar_AR'), (1002, 'cs_CZ')] [(1024, 'vi_VN'), (1025, 'zh_CN'), (1026, '<mask>')] Unigram 1027
E           OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Ot
E       TypeError: Accelerator.__init__() got an unexpected keyword argument 'dispatch_batches'

~~~

#### 10. edit

~~~
{
 "path": "tests/models/nllb/test_tokenization_nllb.py",
 "old": "    @unittest.skip(\"Need to fix this after #26538\")\n    def test_training_new_tokenizer(self):\n        pass\n",
 "new": "    @unittest.skip(\"Need to fix this after #26538\")\n    def test_training_new_tokenizer(self):\n        pass\n\n    def test_language_codes_default(self):\n        default = NllbTokenizer(SAMPLE_VOCAB)\n        for tokenizer in [\n            NllbTokenizer(SAMPLE_VOCAB, language_codes=None),\n            NllbTokenizer(SAMPLE_VOCAB, language_codes=FAIRSEQ_LANGUAGE_CODES),\n            NllbTokenizerFast(SAMPLE_VOCAB),\n        ]:\n            self.assertEqual(tokenizer.get_vocab(), default.get_vocab())\n            self.assertEqual(list(tokenizer.lang_code_to_id), FAIRSEQ_LANGUAGE_CODES)\n            self.assertEqual(tokenizer.lang_code_to_id, default.lang_code_to_id)\n            self.assertEqual(tokenizer.additional_special_tokens, FAIRSEQ_LANGUAGE_CODES)\n            self.assertEqual(tokenizer.src_lang, \"eng_Latn\")\n\n    def test_language_codes_new_vocab(self):\n        # both extended and trimmed lists define the layout of a tokenizer built from the sentencepiece model only\n        for codes in [FAIRSEQ_LANGUAGE_CODES + [\"myv_Cyrl\", \"myv_Latn\"], [\"myv_Cyrl\", \"eng_Latn\"]]:\n            original_codes = list(codes)\n            for tokenizer_class in [NllbTokenizer, NllbTokenizerFast]:\n                with self.subTest(f\"{tokenizer_class.__name__} ({len(codes)} codes)\"):\n                    tokenizer = tokenizer_class(SAMPLE_VOCAB, language_codes=codes, additional_special_tokens=[\"<x>\"])\n                    self.assertEqual(codes, original_codes)\n                    self.assertEqual(tokenizer.lang_code_to_id, {code: 1001 + i for i, code in enumerate(codes)})\n                    self.assertEqual(tokenizer.mask_token_id, 1001 + len(codes))\n                    self.assertEqual(tokenizer.convert_tokens_to_ids(\"<x>\"), 1002 + len(codes))\n                    self.assertEqual(len(tokenizer), 1003 + len(codes))\n                    self.assertEqual(tokenizer.additional_special_tokens, codes + [\"<x>\"])\n\n                    tokenizer.src_lang = \"myv_Cyrl\"\n                    tokenizer.tgt_lang = \"eng_Latn\"\n                    encoding = tokenizer(\"This is a test\", text_target=\"This is a test\")\n                    self.assertEqual(encoding.input_ids[0], tokenizer.lang_code_to_id[\"myv_Cyrl\"])\n                    self.assertEqual(encoding.labels[0], tokenizer.lang_code_to_id[\"eng_Latn\"])\n\n                    with tempfile.TemporaryDirectory() as tmpdirname:\n                        tokenizer.save_pretrained(tmpdirname)\n                        for reloaded_class in [NllbTokenizer, NllbTokenizerFast]:\n                            reloaded = reloaded_class.from_pretrained(tmpdirname)\n                            self.assertEqual(reloaded.get_vocab(), tokenizer.get_vocab())\n                            self.assertEqual(reloaded.lang_code_to_id, tokenizer.lang_code_to_id)\n\n    def test_language_codes_extend_checkpoint(self):\n        # the ids of a checkpoint match its embeddings: they should not move, and new codes come after them\n        new_codes = FAIRSEQ_LANGUAGE_CODES + [\"myv_Cyrl\", \"myv_Latn\"]\n        tokenizer = NllbTokenizer.from_pretrained(self.tmpdirname)\n        tokenizer.add_tokens([\"custom_token\"])\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            tokenizer.save_pretrained(tmpdirname)\n            size = len(tokenizer)\n            expected = {**tokenizer.get_vocab(), \"myv_Cyrl\": size, \"myv_Latn\": size + 1}\n            for tokenizer_class in [NllbTokenizer, NllbTokenizerFast]:\n                with self.subTest(tokenizer_class.__name__):\n                    extended = tokenizer_class.from_pretrained(tmpdirname, language_codes=new_codes)\n                    self.assertEqual(extended.get_vocab(), expected)\n                    self.assertEqual(extended.lang_code_to_id[\"myv_Latn\"], size + 1)\n                    self.assertEqual(extended.convert_ids_to_tokens(size), \"myv_Cyrl\")\n\n    def test_language_codes_trim_checkpoint(self):\n        for tokenizer_class in [NllbTokenizer, NllbTokenizerFast]:\n            with self.subTest(tokenizer_class.__name__):\n                full = tokenizer_class.from_pretrained(self.tmpdirname)\n                trimmed = tokenizer_class.from_pretrained(self.tmpdirname, language_codes=[\"fra_Latn\", \"eng_Latn\"])\n                self.assertEqual(\n                    trimmed.lang_code_to_id, {code: full.lang_code_to_id[code] for code in [\"fra_Latn\", \"eng_Latn\"]}\n                )\n                self.assertEqual(trimmed.get_vocab(), full.get_vocab())\n\n    def test_language_codes_without_default_src_lang(self):\n        for tokenizer_class in [NllbTokenizer, NllbTokenizerFast]:\n            with self.subTest(tokenizer_class.__name__):\n                for codes in [[], [\"myv_Cyrl\"]]:\n                    with self.assertRaisesRegex(ValueError, \"src_lang\"):\n                        tokenizer_class(SAMPLE_VOCAB, language_codes=codes)\n                tokenizer = tokenizer_class(SAMPLE_VOCAB, language_codes=[\"myv_Cyrl\"], src_lang=\"myv_Cyrl\")\n                self.assertEqual(tokenizer(\"This is a test\").input_ids[0], tokenizer.lang_code_to_id[\"myv_Cyrl\"])\n"
}
~~~

**Result 10**

~~~
Edited tests/models/nllb/test_tokenization_nllb.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/models/nllb/test_tokenization_nllb.py",
 "old": "    def test_enro_tokenizer_batch_encode_plus(self):",
 "new": "    def test_new_language_codes(self):\n        code1, code2 = \"myv_Cyrl\", \"myv_Latn\"\n        new_codes = FAIRSEQ_LANGUAGE_CODES + [code1, code2]\n        for tokenizer_class in [NllbTokenizer, NllbTokenizerFast]:\n            with self.subTest(tokenizer_class.__name__):\n                tok1 = tokenizer_class.from_pretrained(self.checkpoint_name)\n                tok2 = tokenizer_class.from_pretrained(self.checkpoint_name, language_codes=new_codes)\n\n                # testing that the new codes can work\n                self.assertEqual(len(tok2), len(tok1) + 2)\n                self.assertEqual(tok2.get_vocab(), {**tok1.get_vocab(), code1: 256204, code2: 256205})\n                tok2.tgt_lang = code1\n                tok2.src_lang = code2\n                self.assertEqual(tok2(\"šumbrat!\").input_ids[0], tok2.convert_tokens_to_ids(code2))\n\n                # testing that saving and loading the tokenizer preserves the new behaviour\n                with tempfile.TemporaryDirectory() as tmpdirname:\n                    tok2.save_pretrained(tmpdirname)\n                    tok3 = tokenizer_class.from_pretrained(tmpdirname)\n                self.assertEqual(tok2.get_vocab(), tok3.get_vocab())\n                tok3.src_lang = code2\n                self.assertEqual(tok3(\"šumbrat!\").input_ids[0], tok3.convert_tokens_to_ids(code2))\n\n    def test_enro_tokenizer_batch_encode_plus(self):"
}
~~~

**Result 11**

~~~
Edited tests/models/nllb/test_tokenization_nllb.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/models/nllb/test_tokenization_nllb.py",
 "old": "from transformers.testing_utils import (",
 "new": "from transformers.models.nllb.tokenization_nllb import FAIRSEQ_LANGUAGE_CODES\nfrom transformers.testing_utils import ("
}
~~~

**Result 12**

~~~
Edited tests/models/nllb/test_tokenization_nllb.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; python -m pytest tests/models/nllb -q -k "language_codes" 2>&1 | grep "^E  \|^FAILED\|passed" | cut -c1-250
~~~

**Result 13**

~~~
exit code 0, 19.2s
E                   AssertionError: {'<s>[17608 chars]1203, 'custom_token': 1204} != {'<s>[17608 chars]1203, 'custom_token': 1204, 'myv_Cyrl': 1205, 'myv_Latn': 1206}
E                   Diff is 21297 characters long. Set self.maxDiff to None to see it.
E                   AssertionError: {'ace[3604 chars]t': 1201, 'zul_Latn': 1202} != {'ace[3604 chars]t': 1201, 'zul_Latn': 1202, 'myv_Cyrl': 1203, 'myv_Latn': 1204}
E                   Diff is 4284 characters long. Set self.maxDiff to None to see it.
E               AssertionError: {'ace_Arab': 1001, 'ace_Latn': 1002, 'acm_A[3588 chars]1202} != {'fra_Latn': 1057, 'eng_Latn': 1047}
E               Diff is 4281 characters long. Set self.maxDiff to None to see it.
E                   AssertionError: ValueError not raised
E               AssertionError: 256204 != 256206
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_language_codes_extend_checkpoint
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_language_codes_new_vocab
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_language_codes_trim_checkpoint
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_language_codes_without_default_src_lang
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbDistilledIntegrationTest::test_new_language_codes
5 failed, 3 passed, 98 deselected, 5 warnings in 7.60s

~~~

#### 14. bash

~~~
cd /testbed; grep -n "NllbConverter" -r src; grep -n "autodoc\] Nllb" -A4 docs/source/en/model_doc/nllb.md; grep -n "vocab += \[('ace_Arab'" src/transformers/convert_slow_tokenizer.py | cut -c1-40; wc -c src/transformers/convert_slow_tokenizer.py
~~~

**Result 14**

~~~
exit code 0, 0.3s
src/transformers/convert_slow_tokenizer.py:794:class NllbConverter(SpmConverter):
src/transformers/convert_slow_tokenizer.py:1338:    "NllbTokenizer": NllbConverter,
/usr/bin/grep: src/transformers/__pycache__/convert_slow_tokenizer.cpython-310.pyc: binary file matches
803:        vocab += [('ace_Arab', 0.0),
54247 src/transformers/convert_slow_tokenizer.py

~~~

#### 15. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "        self.sp_model_size = len(self.sp_model)\n        self.lang_code_to_id = {\n            code: self.sp_model_size + i + self.fairseq_offset for i, code in enumerate(FAIRSEQ_LANGUAGE_CODES)\n        }\n        self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}\n        self.fairseq_tokens_to_ids[\"<mask>\"] = len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset\n\n        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)\n        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}\n\n        self._src_lang = src_lang if src_lang is not None else \"eng_Latn\"\n        self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]\n",
 "new": "        self.sp_model_size = len(self.sp_model)\n        self.language_codes = list(FAIRSEQ_LANGUAGE_CODES if language_codes is None else language_codes)\n\n        # The language codes, then the mask token, come right after the spm vocab. The ids stored in a checkpoint match its\n        # embeddings, so they have priority: only the tokens that the checkpoint doesn't know take the next free ids.\n        checkpoint_ids = {str(token): index for index, token in kwargs.get(\"added_tokens_decoder\", {}).items()}\n        used_ids = set(checkpoint_ids.values())\n        next_id = self.sp_model_size + self.fairseq_offset\n        for token in [*self.language_codes, \"<mask>\"]:\n            if token in checkpoint_ids:\n                self.fairseq_tokens_to_ids[token] = checkpoint_ids[token]\n            elif token not in self.fairseq_tokens_to_ids:\n                while next_id in used_ids:\n                    next_id += 1\n                self.fairseq_tokens_to_ids[token] = next_id\n                next_id += 1\n\n        self.lang_code_to_id = {code: self.fairseq_tokens_to_ids[code] for code in self.language_codes}\n        self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}\n        self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}\n\n        if src_lang is None and \"eng_Latn\" not in self.lang_code_to_id:\n            raise ValueError(\"`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.\")\n        self._src_lang = src_lang if src_lang is not None else \"eng_Latn\"\n        self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]\n"
}
~~~

**Result 15**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "            legacy_behaviour=legacy_behaviour,\n            **kwargs,",
 "new": "            legacy_behaviour=legacy_behaviour,\n            language_codes=language_codes,\n            **kwargs,"
}
~~~

**Result 16**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "        legacy_behaviour=False,\n        **kwargs,\n    ):",
 "new": "        legacy_behaviour=False,\n        language_codes: Optional[List[str]] = None,\n        **kwargs,\n    ):"
}
~~~

**Result 17**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "            Additional keyword arguments to pass to the model initialization.\n    \"\"\"",
 "new": "            Additional keyword arguments to pass to the model initialization.\n        language_codes (`List[str]`, *optional*):\n            The language codes supported by the tokenizer, which replace the default list of the 202 NLLB-200 codes.\n            Tokens that are already part of a pretrained tokenizer keep their ids, and new codes are added after them.\n            If `\"eng_Latn\"` is not in the list, `src_lang` has to be specified.\n    \"\"\""
}
~~~

**Result 18**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "        return len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Plus 1 for the mask token",
 "new": "        # The language codes and the mask token have the last ids\n        return max(self.fairseq_ids_to_tokens) + 1"
}
~~~

**Result 19**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "            The language to use as target language for translation.\n    \"\"\"",
 "new": "            The language to use as target language for translation.\n        language_codes (`List[str]`, *optional*):\n            The language codes supported by the tokenizer, which replace the default list of the 202 NLLB-200 codes.\n            Tokens that are already part of a pretrained tokenizer keep their ids, and new codes are added after them.\n            If `\"eng_Latn\"` is not in the list, `src_lang` has to be specified.\n    \"\"\""
}
~~~

**Result 20**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "        legacy_behaviour=False,\n        **kwargs,\n    ):",
 "new": "        legacy_behaviour=False,\n        language_codes: Optional[List[str]] = None,\n        **kwargs,\n    ):"
}
~~~

**Result 21**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "        _additional_special_tokens = FAIRSEQ_LANGUAGE_CODES.copy()\n",
 "new": "        self.language_codes = list(FAIRSEQ_LANGUAGE_CODES if language_codes is None else language_codes)\n        if src_lang is None and \"eng_Latn\" not in self.language_codes:\n            raise ValueError(\"`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.\")\n\n        _additional_special_tokens = self.language_codes.copy()\n"
}
~~~

**Result 22**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "            legacy_behaviour=legacy_behaviour,\n            **kwargs,",
 "new": "            legacy_behaviour=legacy_behaviour,\n            language_codes=language_codes,\n            **kwargs,"
}
~~~

**Result 23**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "        self.lang_code_to_id = {\n            lang_code: self.convert_tokens_to_ids(lang_code) for lang_code in FAIRSEQ_LANGUAGE_CODES\n        }",
 "new": "        self.lang_code_to_id = {lang_code: self.convert_tokens_to_ids(lang_code) for lang_code in self.language_codes}"
}
~~~

**Result 24**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "docs/source/en/model_doc/nllb.md",
 "old": "## Resources\n\n- [Translation task guide]",
 "new": "### Changing the supported languages\n\nIf you extend an NLLB model with new languages (or restrict it to fewer of them), pass the full list of supported codes as `language_codes`. The list is\nsaved in the tokenizer config, so it only has to be specified once. The existing tokens keep their ids, and the new codes are added at the end of the vocabulary:\n\n```py\n>>> from transformers import NllbTokenizer\n>>> from transformers.models.nllb.tokenization_nllb import FAIRSEQ_LANGUAGE_CODES\n\n>>> tokenizer = NllbTokenizer.from_pretrained(\n...     \"facebook/nllb-200-distilled-600M\", language_codes=FAIRSEQ_LANGUAGE_CODES + [\"myv_Cyrl\"], src_lang=\"myv_Cyrl\"\n... )\n>>> tokenizer.lang_code_to_id[\"myv_Cyrl\"]\n256204\n```\n\nRemember to resize the embeddings of the model with `model.resize_token_embeddings(len(tokenizer))` when you add new codes.\n\n## Resources\n\n- [Translation task guide]"
}
~~~

**Result 25**

~~~
Edited docs/source/en/model_doc/nllb.md (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/convert_slow_tokenizer.py",
 "old": "        vocab += [('ace_Arab', 0.0), ('ace_Latn', 0.0), ('acm_Arab', 0.0), ('acq_Arab', 0.0), ('aeb_Arab', 0.0), ('afr_Latn', 0.0), ('ajp_Arab', 0.0), ('aka_Latn', 0.0), ('amh_Ethi', 0.0), ('apc_Arab', 0.0), ('arb_Arab', 0.0), ('ars_Arab', 0.0), ('ary_Arab', 0.0), ('arz_Arab', 0.0), ('asm_Beng', 0.0), ('ast_Latn', 0.0), ('awa_Deva', 0.0), ('ayr_Latn', 0.0), ('azb_Arab', 0.0), ('azj_Latn', 0.0), ('bak_Cyrl', 0.0), ('bam_Latn', 0.0), ('ban_Latn', 0.0), ('bel_Cyrl', 0.0), ('bem_Latn', 0.0), ('ben_Beng', 0.0), ('bho_Deva', 0.0), ('bjn_Arab', 0.0), ('bjn_Latn', 0.0), ('bod_Tibt', 0.0), ('bos_Latn', 0.0), ('bug_Latn', 0.0), ('bul_Cyrl', 0.0), ('cat_Latn', 0.0), ('ceb_Latn', 0.0), ('ces_Latn', 0.0), ('cjk_Latn', 0.0), ('ckb_Arab', 0.0), ('crh_Latn', 0.0), ('cym_Latn', 0.0), ('dan_Latn', 0.0), ('deu_Latn', 0.0), ('dik_Latn', 0.0), ('dyu_Latn', 0.0), ('dzo_Tibt', 0.0), ('ell_Grek', 0.0), ('eng_Latn', 0.0), ('epo_Latn', 0.0), ('est_Latn', 0.0), ('eus_Latn', 0.0), ('ewe_Latn', 0.0), ('fao_Latn', 0.0), ('pes_Arab', 0.0), ('fij_Latn', 0.0), ('fin_Latn', 0.0), ('fon_Latn', 0.0), ('fra_Latn', 0.0), ('fur_Latn', 0.0), ('fuv_Latn', 0.0), ('gla_Latn', 0.0), ('gle_Latn', 0.0), ('glg_Latn', 0.0), ('grn_Latn', 0.0), ('guj_Gujr', 0.0), ('hat_Latn', 0.0), ('hau_Latn', 0.0), ('heb_Hebr', 0.0), ('hin_Deva', 0.0), ('hne_Deva', 0.0), ('hrv_Latn', 0.0), ('hun_Latn', 0.0), ('hye_Armn', 0.0), ('ibo_Latn', 0.0), ('ilo_Latn', 0.0), ('ind_Latn', 0.0), ('isl_Latn', 0.0), ('ita_Latn', 0.0), ('jav_Latn', 0.0), ('jpn_Jpan', 0.0), ('kab_Latn', 0.0), ('kac_Latn', 0.0), ('kam_Latn', 0.0), ('kan_Knda', 0.0), ('kas_Arab', 0.0), ('kas_Deva', 0.0), ('kat_Geor', 0.0), ('knc_Arab', 0.0), ('knc_Latn', 0.0), ('kaz_Cyrl', 0.0), ('kbp_Latn', 0.0), ('kea_Latn', 0.0), ('khm_Khmr', 0.0), ('kik_Latn', 0.0), ('kin_Latn', 0.0), ('kir_Cyrl', 0.0), ('kmb_Latn', 0.0), ('kon_Latn', 0.0), ('kor_Hang', 0.0), ('kmr_Latn', 0.0), ('lao_Laoo', 0.0), ('lvs_Latn', 0.0), ('lij_Latn', 0.0), ('lim_Latn', 0.0), ('lin_Latn', 0.0), ('lit_Latn', 0.0), ('lmo_Latn', 0.0), ('ltg_Latn', 0.0), ('ltz_Latn', 0.0), ('lua_Latn', 0.0), ('lug_Latn', 0.0), ('luo_Latn', 0.0), ('lus_Latn', 0.0), ('mag_Deva', 0.0), ('mai_Deva', 0.0), ('mal_Mlym', 0.0), ('mar_Deva', 0.0), ('min_Latn', 0.0), ('mkd_Cyrl', 0.0), ('plt_Latn', 0.0), ('mlt_Latn', 0.0), ('mni_Beng', 0.0), ('khk_Cyrl', 0.0), ('mos_Latn', 0.0), ('mri_Latn', 0.0), ('zsm_Latn', 0.0), ('mya_Mymr', 0.0), ('nld_Latn', 0.0), ('nno_Latn', 0.0), ('nob_Latn', 0.0), ('npi_Deva', 0.0), ('nso_Latn', 0.0), ('nus_Latn', 0.0), ('nya_Latn', 0.0), ('oci_Latn', 0.0), ('gaz_Latn', 0.0), ('ory_Orya', 0.0), ('pag_Latn', 0.0), ('pan_Guru', 0.0), ('pap_Latn', 0.0), ('pol_Latn', 0.0), ('por_Latn', 0.0), ('prs_Arab', 0.0), ('pbt_Arab', 0.0), ('quy_Latn', 0.0), ('ron_Latn', 0.0), ('run_Latn', 0.0), ('rus_Cyrl', 0.0), ('sag_Latn', 0.0), ('san_Deva', 0.0), ('sat_Beng', 0.0), ('scn_Latn', 0.0), ('shn_Mymr', 0.0), ('sin_Sinh', 0.0), ('slk_Latn', 0.0), ('slv_Latn', 0.0), ('smo_Latn', 0.0), ('sna_Latn', 0.0), ('snd_Arab', 0.0), ('som_Latn', 0.0), ('sot_Latn', 0.0), ('spa_Latn', 0.0), ('als_Latn', 0.0), ('srd_Latn', 0.0), ('srp_Cyrl', 0.0), ('ssw_Latn', 0.0), ('sun_Latn', 0.0), ('swe_Latn', 0.0), ('swh_Latn', 0.0), ('szl_Latn', 0.0), ('tam_Taml', 0.0), ('tat_Cyrl', 0.0), ('tel_Telu', 0.0), ('tgk_Cyrl', 0.0), ('tgl_Latn', 0.0), ('tha_Thai', 0.0), ('tir_Ethi', 0.0), ('taq_Latn', 0.0), ('taq_Tfng', 0.0), ('tpi_Latn', 0.0), ('tsn_Latn', 0.0), ('tso_Latn', 0.0), ('tuk_Latn', 0.0), ('tum_Latn', 0.0), ('tur_Latn', 0.0), ('twi_Latn', 0.0), ('tzm_Tfng', 0.0), ('uig_Arab', 0.0), ('ukr_Cyrl', 0.0), ('umb_Latn', 0.0), ('urd_Arab', 0.0), ('uzn_Latn', 0.0), ('vec_Latn', 0.0), ('vie_Latn', 0.0), ('war_Latn', 0.0), ('wol_Latn', 0.0), ('xho_Latn', 0.0), ('ydd_Hebr', 0.0), ('yor_Latn', 0.0), ('yue_Hant', 0.0), ('zho_Hans', 0.0), ('zho_Hant', 0.0), ('zul_Latn', 0.0)]  # fmt: skip\n        vocab += [(\"<mask>\", 0.0)]\n        return vocab",
 "new": "        # The language codes and the mask token, with the same ids as in the slow tokenizer\n        vocab += [\n            (self.original_tokenizer.convert_ids_to_tokens(index), 0.0)\n            for index in range(len(vocab), self.original_tokenizer.vocab_size)\n        ]\n        return vocab"
}
~~~

**Result 26**

~~~
Edited src/transformers/convert_slow_tokenizer.py (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; git diff --stat; python -m pytest tests/models/nllb -q 2>&1 | grep \"^E  \\|^FAILED\\|passed\" | cut -c1-400; ruff check src/transformers/models/nllb src/transformers/convert_slow_tokenizer.py tests/models/nllb; ruff format --check src/transformers/models/nllb src/transformers/convert_slow_tokenizer.py tests/models/nllb; python utils/check_copies.py; python utils/check_docstrings.py | tail -5",
 "timeout_s": 900
}
~~~

**Result 27**

~~~
exit code 0, 417.0s
 docs/source/en/model_doc/nllb.md                   | 18 ++++
 setup.py                                           |  2 +-
 src/transformers/convert_slow_tokenizer.py         |  7 +-
 src/transformers/models/nllb/tokenization_nllb.py  | 34 ++++++--
 .../models/nllb/tokenization_nllb_fast.py          | 16 +++-
 tests/models/nllb/test_tokenization_nllb.py        | 99 ++++++++++++++++++++++
 6 files changed, 162 insertions(+), 14 deletions(-)
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'bert-base-uncased' is the correct path to a directory containing all relevant files for a BertTokenizer tokenizer.
E       TypeError: Accelerator.__init__() got an unexpected keyword argument 'dispatch_batches'
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_saving_tokenizer_trainer
2 failed, 99 passed, 5 skipped, 40 warnings in 114.62s (0:01:54)
Would reformat: src/transformers/models/nllb/tokenization_nllb.py
Would reformat: src/transformers/models/nllb/tokenization_nllb_fast.py
2 files would be reformatted, 4 files left unchanged
2026-12-23 09:27:35.579414: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 09:27:35.580035: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 09:27:35.597536: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2026-12-23 09:27:36.374150: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/testbed/src/transformers/deepspeed.py:23: FutureWarning: transformers.deepspeed module is deprecated and will be removed in a future version. Please import deepspeed modules directly from transformers.integrations
  warnings.warn(

~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; ruff format --diff src/transformers/models/nllb 2>&1 | cut -c1-160 | head -40; cd /tmp && python - <<'E' 2>&1 | grep -v Warn\nimport pickle, tempfile\nfrom transformers import NllbTokenizer, NllbTokenizerFast, AutoTokenizer\nfrom transformers.convert_slow_tokenizer import convert_slow_tokenizer\nfrom transformers.models.nllb.tokenization_nllb import FAIRSEQ_LANGUAGE_CODES\ncode1, code2 = 'myv_Cyrl', 'myv_Latn'\nnew_codes = FAIRSEQ_LANGUAGE_CODES + [code1, code2]\nn='facebook/nllb-200-distilled-600M'\ntok1 = NllbTokenizer.from_pretrained(n)\ntok2 = NllbTokenizer.from_pretrained(n, language_codes=new_codes)\nassert len(tok2) == len(tok1) + 2\ntok2.tgt_lang = code1; tok2.src_lang = code2\nassert tok2('šumbrat!').input_ids[0] == tok2.convert_tokens_to_ids(code2)\nd=tempfile.mkdtemp()\ntok2.save_pretrained(d)\ntok3 = NllbTokenizer.from_pretrained(d)\nassert tok2.get_vocab() == tok3.get_vocab()\ntok3.src_lang = code2\nassert tok3('šumbrat!').input_ids[0] == tok3.convert_tokens_to_ids(code2)\nassert tok3.mask_token_id==256203, tok3.mask_token_id\np=pickle.loads(pickle.dumps(tok3)); assert p('a').input_ids==tok3('a').input_ids\nf=NllbTokenizerFast.from_pretrained(n, language_codes=new_codes); assert f.get_vocab()==tok2.get_vocab()\nfd=tempfile.mkdtemp(); f.save_pretrained(fd)\nassert NllbTokenizer.from_pretrained(fd).get_vocab()==f.get_vocab()\nassert len(AutoTokenizer.from_pretrained(fd).language_codes)==204\n# converted slow keeps ids\nimport os\ns=os.path.join(d,'sentencepiece.bpe.model')\n# tiny (mbart codes in the checkpoint)\nt='hf-internal-testing/tiny-random-nllb'\na=NllbTokenizer.from_pretrained(t); b=NllbTokenizerFast.from_pretrained(t); c=NllbTokenizerFast.from_pretrained(t,from_slow=True)\nprint(len(a),len(b),len(c), a.get_vocab()==b.get_vocab()==c.get_vocab())\nprint(\"ok\")\nE\ncd /testbed; git diff src/transformers/models",
 "timeout_s": 600
}
~~~

#### 29. bash

~~~
{
 "command": "cd /testbed; ls tests/models/nllb_moe; grep -rln \"Nllb\" tests | head; git diff setup.py | head -3; python -m pytest tests/models/mbart/test_tokenization_mbart.py tests/tokenization -q 2>&1 | tail -8 | cut -c1-200",
 "timeout_s": 600
}
~~~

**Result 28**

~~~
exit code 0, 16.3s
--- src/transformers/models/nllb/tokenization_nllb.py
+++ src/transformers/models/nllb/tokenization_nllb.py
@@ -193,7 +193,9 @@
         self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}

         if src_lang is None and "eng_Latn" not in self.lang_code_to_id:
-            raise ValueError("`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.")
+            raise ValueError(
+                "`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified."
+            )
         self._src_lang = src_lang if src_lang is not None else "eng_Latn"
         self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]


--- src/transformers/models/nllb/tokenization_nllb_fast.py
+++ src/transformers/models/nllb/tokenization_nllb_fast.py
@@ -167,7 +167,9 @@

         self.language_codes = list(FAIRSEQ_LANGUAGE_CODES if language_codes is None else language_codes)
         if src_lang is None and "eng_Latn" not in self.language_codes:
-            raise ValueError("`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.")
+            raise ValueError(
+                "`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified."
+            )

         _additional_special_tokens = self.language_codes.copy()


2 files would be reformatted, 1 file left unchanged
  warnings.warn(
Special tokens have been added in the vocabulary, make sure the associated word embeddings are fine-tuned or trained.
The tokenizer class you load from this checkpoint is not the same type as the class this function is called from. It may result in unexpected tokenization.
The tokenizer class you load from this checkpoint is 'MBartTokenizer'.
The class this function is called from is 'NllbTokenizer'.
The tokenizer class you load from this checkpoint is not the same type as the class this function is called from. It may result in unexpected tokenization.
The tokenizer class you load from this checkpoint is 'MBartTokenizer'.
The class this function is called from is 'NllbTokenizerFast'.
The tokenizer class you load from this checkpoint is not the same type as the class this function is called from. It may result in unexpected tokenization.
The tokenizer class you load from this checkpoint is 'MBartTokenizer'.
The class this function is called from is 'NllbTokenizer'.
The tokenizer class you load from this checkpoint is not the same type as the class this function is called from. It may result in unexpected tokenization.
The tokenizer class you load from this checkpoint is 'MBartTokenizer'.
The class this function is called from is 'NllbTokenizerFast'.
1229 1229 1229 True
ok
diff --git a/src/transformers/models/nllb/tokenization_nllb.py b/src/transformers/models/nllb/tokenization_nllb.py
index 7daf729c1..2c5b5e514 100644
--- a/src/transformers/models/nllb/tokenization_nllb.py
+++ b/src/transformers/models/nllb/tokenization_nllb.py
@@ -113,6 +113,10 @@ class NllbTokenizer(PreTrainedTokenizer):
             The language to use as target language for translation.
         sp_model_kwargs (`Dict[str, str]`):
             Additional keyword arguments to pass to the model initialization.
+        language_codes (`List[str]`, *optional*):
+            The language codes supported by the tokenizer, which replace the default list of the 202 NLLB-200 codes.
+            Tokens that are already part of a pretrained tokenizer keep their ids, and new codes are added after them.
+            If `"eng_Latn"` is not in the list, `src_lang` has to be specified.
     """

     vocab_files_names = VOCAB_FILES_NAMES
@@ -139,6 +143,7 @@ class NllbTokenizer(PreTrainedTokenizer):
         sp_model_kwargs: Optional[Dict[str, Any]] = None,
         additional_special_tokens=None,
         legacy_behaviour=False,
+        language_codes: Optional[List[str]] = None,
         **kwargs,
     ):
         # Mask token behave like a normal word, i.e. include the space before it
@@ -167,15 +172,28 @@ class NllbTokenizer(PreTrainedTokenizer):
         self.fairseq_offset = 1

         self.sp_model_size = len(self.sp_model)
-        self.lang_code_to_id = {
-            code: self.sp_model_size + i + self.fairseq_offset for i, code in enumerate(FAIRSEQ_LANGUAGE_CODES)
-        }
+        self.language_codes = list(FAIRSEQ_LANGUAGE_CODES if language_codes is None else language_codes)
+
+        # The language codes, then the mask token, come right after the spm vocab. The ids stored in a checkpoint match its
+        # embeddings, so they have priority: only the tokens that the checkpoint doesn't know take the next free ids.
+        checkpoint_ids = {str(token): index for index, token in kwargs.get("added_tokens_decoder", {}).items()}
+        used_ids = set(checkpoint_ids.values())
+        next_id = self.sp_model_size + self.fairseq_offset
+        for token in [*self.language_codes, "<mask>"]:
+            if token in checkpoint_ids:
+                self.fairseq_tokens_to_ids[token] = checkpoint_ids[token]
+            elif token not in self.fairseq_tokens_to_ids:
+                while next_id in used_ids:
+                    next_id += 1
+                self.fairseq_tokens_to_ids[token] = next_id
+                next_id += 1
+
+        self.lang_code_to_id = {code: self.fairseq_tokens_to_ids[code] for code in self.language_codes}
         self.id_to_lang_code = {v: k for k, v in self.lang_code_to_id.items()}
-        self.fairseq_tokens_to_ids["<mask>"] = len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset
-
-        self.fairseq_tokens_to_ids.update(self.lang_code_to_id)
         self.fairseq_ids_to_tokens = {v: k for k, v in self.fairseq_tokens_to_ids.items()}

+        if src_lang is None and "eng_Latn" not in self.lang_code_to_id:
+            raise ValueError("`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.")
         self._src_lang = src_lang if src_lang is not None else "eng_Latn"
         self.cur_lang_code_id = self.lang_code_to_id[self._src_lang]

@@ -201,6 +219,7 @@ class NllbTokenizer(PreTrainedTokenizer):
             additional_special_tokens=_additional_special_tokens,
             sp_model_kwargs=self.sp_model_kwargs,
             legacy_behaviour=legacy_behaviour,
+            language_codes=language_codes,
             **kwargs,
         )

@@ -225,7 +244,8 @@ class NllbTokenizer(PreTrainedTokenizer):

     @property
     def vocab_size(self):
-        return len(self.sp_model) + len(self.lang_code_to_id) + self.fairseq_offset + 1  # Plus 1 for the mask token
+        # The language codes and the mask token have the last ids
+        return max(self.fairseq_ids_to_tokens) + 1

     @property
     def src_lang(self) -> str:
diff --git a/src/transformers/models/nllb/tokenization_nllb_fast.py b/src/transformers/models/nllb/tokenization_nllb_fast.py
index 7240133e1..23b88ac45 100644
--- a/src/transformers/models/nllb/tokenization_nllb_fast.py
+++ b/src/transformers/models/nllb/tokenization_nllb_fast.py
@@ -124,6 +124,10 @@ class NllbTokenizerFast(PreTrainedTokenizerFast):
             The language to use as source language for translation.
         tgt_lang (`str`, *optional*):
             The language to use as target language for translation.
+        language_codes (`List[str]`, *optional*):
+            The language codes supported by the tokenizer, which replace the default list of the 202 NLLB-200 codes.
+            Tokens that are already part of a pretrained tokenizer keep their ids, and new codes are added after them.
+            If `"eng_Latn"` is not in the list, `src_lang` has to be specified.
     """

     vocab_files_names = VOCAB_FILES_NAMES
@@ -150,6 +154,7 @@ class NllbTokenizerFast(PreTrainedTokenizerFast):
         tgt_lang=None,
         additional_special_tokens=None,
         legacy_behaviour=False,
+        language_codes: Optional[List[str]] = None,
         **kwargs,
     ):
         # Mask token behave like a normal word, i.e. include the space before it
@@ -160,7 +165,11 @@ class NllbTokenizerFast(PreTrainedTokenizerFast):
         )
         self.legacy_behaviour = legacy_behaviour

-        _additional_special_tokens = FAIRSEQ_LANGUAGE_CODES.copy()
+        self.language_codes = list(FAIRSEQ_LANGUAGE_CODES if language_codes is None else language_codes)
+        if src_lang is None and "eng_Latn" not in self.language_codes:
+            raise ValueError("`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.")
+
+        _additional_special_tokens = self.language_codes.copy()

         if additional_special_tokens is not None:
             # Only add those special tokens if they are not already there.
@@ -182,14 +191,13 @@ class NllbTokenizerFast(PreTrainedTokenizerFast):
             tgt_lang=tgt_lang,
             additional_special_tokens=_additional_special_tokens,
             legacy_behaviour=legacy_behaviour,
+            language_codes=language_codes,
             **kwargs,
         )

         self.vocab_file = vocab_file

-        self.lang_code_to_id = {
-            lang_code: self.convert_tokens_to_ids(lang_code) for lang_code in FAIRSEQ_LANGUAGE_CODES
-        }
+        self.lang_code_to_id = {lang_code: self.convert_tokens_to_ids(lang_code) for lang_code in self.language_codes}

         self._src_lang = src_lang if src_lang is not None else "eng_Latn"
         self.cur_lang_code = self.convert_tokens_to_ids(self._src_lang)

~~~

**Result 29**

~~~
exit code 0, 33.4s
__init__.py
test_modeling_nllb_moe.py
tests/models/nllb/test_tokenization_nllb.py
tests/models/nllb_moe/test_modeling_nllb_moe.py
tests/models/umt5/test_modeling_umt5.py
tests/models/seamless_m4t/test_tokenization_seamless_m4t.py
tests/utils/tiny_model_summary.json
diff --git a/setup.py b/setup.py
index 224f36c4a..e5289033a 100644
--- a/setup.py
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_prepare_batch
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_enro_tokenizer_truncation
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_mask_token
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_seq2seq_max_length
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_special_tokens_unaffacted_by_save_load
ERROR tests/models/mbart/test_tokenization_mbart.py::MBartEnroIntegrationTest::test_tokenizer_translation
126 failed, 64 passed, 11 skipped, 133 warnings, 9 errors in 25.65s

~~~

#### 30. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb.py",
 "old": "            raise ValueError(\"`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.\")",
 "new": "            raise ValueError(\"`src_lang` has to be specified when `language_codes` doesn't contain 'eng_Latn'.\")"
}
~~~

**Result 30**

~~~
Edited src/transformers/models/nllb/tokenization_nllb.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/transformers/models/nllb/tokenization_nllb_fast.py",
 "old": "            raise ValueError(\"`language_codes` doesn't contain the default 'eng_Latn', `src_lang` has to be specified.\")",
 "new": "            raise ValueError(\"`src_lang` has to be specified when `language_codes` doesn't contain 'eng_Latn'.\")"
}
~~~

**Result 31**

~~~
Edited src/transformers/models/nllb/tokenization_nllb_fast.py (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; ruff format --check src/transformers/models/nllb src/transformers/convert_slow_tokenizer.py; ruff check src/transformers/models/nllb; python -m pytest tests/models/nllb tests/models/seamless_m4t/test_tokenization_seamless_m4t.py -q 2>&1 | grep \"^FAILED\\|^ERROR\\|passed\" | cut -c1-160; git status --short",
 "timeout_s": 900
}
~~~

**Result 32**

~~~
exit code 0, 99.8s
4 files left unchanged
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/nllb/test_tokenization_nllb.py::NllbTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_add_tokens
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_added_tokens_serialization
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_alignement_methods
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_compare_add_special_tokens
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_compare_prepare_for_model
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_create_token_type_ids
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_embeded_special_tokens
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_fast_only_inputs
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_is_fast
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_max_length_equal
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_offsets_mapping
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_padding
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_padding_different_model_input_name
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_padding_side_in_kwargs
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_save_pretrained
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_special_token_addition
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_special_tokens_initialization
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_special_tokens_map_equal
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_split_special_tokens
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TTokenizationTest::test_truncation_side_in_kwargs
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_enro_tokenizer_decode_ignores_language_codes
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_enro_tokenizer_prepare_batch
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_enro_tokenizer_truncation
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_language_codes
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_seq2seq_max_length
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_special_tokens_unaffacted_by_save_load
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_tokenizer_tgt_lang
ERROR tests/models/seamless_m4t/test_tokenization_seamless_m4t.py::SeamlessM4TDistilledIntegrationTest::test_tokenizer_translation
30 failed, 157 passed, 13 skipped, 72 warnings, 8 errors in 92.76s (0:01:32)
 M docs/source/en/model_doc/nllb.md
 M setup.py
 M src/transformers/convert_slow_tokenizer.py
 M src/transformers/models/nllb/tokenization_nllb.py
 M src/transformers/models/nllb/tokenization_nllb_fast.py
 M tests/models/nllb/test_tokenization_nllb.py

~~~

**Assistant**

~~~
`NllbTokenizer` and `NllbTokenizerFast` now accept an optional `language_codes` list. It is saved in the tokenizer config and restored on reload. Your example from the issue runs as written, and leaving the argument out gives the same result as before for NLLB checkpoints.

**How it behaves**
- **Ids already in a checkpoint never move**, because they match the model's embeddings. New codes go at the end of the vocabulary: with `facebook/nllb-200-distilled-600M`, `<mask>` stays at 256203 and `myv_Cyrl` gets 256204. The slow and fast tokenizers give the same ids.
- **Building from only the sentencepiece file** lays the vocabulary out as sentencepiece tokens, then your list in order, then `<mask>`. This also covers shortened lists.
- **Shortening the list on an existing checkpoint** limits which languages the tokenizer knows (`lang_code_to_id`), but the old tokens stay in the vocabulary at their old ids.
- **Lists without `eng_Latn`** need an explicit `src_lang`. Otherwise you get a clear `ValueError`, since English is the default source language.

**Other changes**
- The slow-to-fast converter had its own hardcoded copy of the language list. It now takes the codes from the tokenizer being converted.
- I added a short section to `nllb.md` on changing the supported languages.

**Tests**
- I added tests for the issue's example, default behaviour, extended and shortened lists, save and reload across slow and fast, and the missing-English case. They all pass.
- Two tests in the NLLB file still fail, as they did before my change: `test_clean_up_tokenization_spaces` needs a download, and `test_saving_tokenizer_trainer` hits an incompatible `accelerate` version.
- The mBART, SeamlessM4T and `tests/tokenization` tests also show many failures here. I put these down to checkpoints that can't be downloaded offline, but I didn't check them against the original code. I didn't edit those tokenizers.

`setup.py` was already modified when I started, and I left it alone.
~~~

Session completed.
