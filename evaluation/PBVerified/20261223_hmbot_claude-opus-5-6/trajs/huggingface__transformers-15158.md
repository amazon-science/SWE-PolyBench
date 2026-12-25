# huggingface__transformers-15158

Local evaluation result: resolved.

Submitted patch SHA-256: `a69c8bef9b1c5591fbf576d7be7a3672f6dcec13ccda49104d9a9c564adee475`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; sed -n 15,60p src/transformers/models/bert/tokenization_bert_fast.py; sed -n 120,300p src/transformers/models/bert/tokenization_bert_fast.py; grep -rnE "normalizers|pre_tok_state|normalizer" src/transformers/models src/transformers/*.py templates | grep -v "^src/transformers/convert_slow"
~~~

#### 2. bash

~~~
cd /testbed; grep -rn "tokenize_chinese_chars\|strip_accents" src/transformers --include=*fast.py --include=convert_slow_tokenizer.py; grep -rln "(BertTokenizerFast)" src templates; sed -n 15,60p tests/test_tokenization_bert.py; sed -n 230,420p tests/test_tokenization_bert.py; ls tests | grep tokenization; python -c 'import transformers,tokenizers;print(transformers.__file__,tokenizers.__version__)'
~~~

**Result 1**

~~~
exit code 0, 1.6s
c4f7eb124 add TF glu activation function (#15146)
5f3c57fc8 Check the repo consistency in model templates test (#15141)
96881729c Remove assert on optional arg
"""Fast Tokenization classes for Bert."""

import json
from typing import List, Optional, Tuple

from tokenizers import normalizers

from ...tokenization_utils_fast import PreTrainedTokenizerFast
from ...utils import logging
from .tokenization_bert import BertTokenizer


logger = logging.get_logger(__name__)

VOCAB_FILES_NAMES = {"vocab_file": "vocab.txt", "tokenizer_file": "tokenizer.json"}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "bert-base-uncased": "https://huggingface.co/bert-base-uncased/resolve/main/vocab.txt",
        "bert-large-uncased": "https://huggingface.co/bert-large-uncased/resolve/main/vocab.txt",
        "bert-base-cased": "https://huggingface.co/bert-base-cased/resolve/main/vocab.txt",
        "bert-large-cased": "https://huggingface.co/bert-large-cased/resolve/main/vocab.txt",
        "bert-base-multilingual-uncased": "https://huggingface.co/bert-base-multilingual-uncased/resolve/main/vocab.txt",
        "bert-base-multilingual-cased": "https://huggingface.co/bert-base-multilingual-cased/resolve/main/vocab.txt",
        "bert-base-chinese": "https://huggingface.co/bert-base-chinese/resolve/main/vocab.txt",
        "bert-base-german-cased": "https://huggingface.co/bert-base-german-cased/resolve/main/vocab.txt",
        "bert-large-uncased-whole-word-masking": "https://huggingface.co/bert-large-uncased-whole-word-masking/resolve/main/vocab.txt",
        "bert-large-cased-whole-word-masking": "https://huggingface.co/bert-large-cased-whole-word-masking/resolve/main/vocab.txt",
        "bert-large-uncased-whole-word-masking-finetuned-squad": "https://huggingface.co/bert-large-uncased-whole-word-masking-finetuned-squad/resolve/main/vocab.txt",
        "bert-large-cased-whole-word-masking-finetuned-squad": "https://huggingface.co/bert-large-cased-whole-word-masking-finetuned-squad/resolve/main/vocab.txt",
        "bert-base-cased-finetuned-mrpc": "https://huggingface.co/bert-base-cased-finetuned-mrpc/resolve/main/vocab.txt",
        "bert-base-german-dbmdz-cased": "https://huggingface.co/bert-base-german-dbmdz-cased/resolve/main/vocab.txt",
        "bert-base-german-dbmdz-uncased": "https://huggingface.co/bert-base-german-dbmdz-uncased/resolve/main/vocab.txt",
        "TurkuNLP/bert-base-finnish-cased-v1": "https://huggingface.co/TurkuNLP/bert-base-finnish-cased-v1/resolve/main/vocab.txt",
        "TurkuNLP/bert-base-finnish-uncased-v1": "https://huggingface.co/TurkuNLP/bert-base-finnish-uncased-v1/resolve/main/vocab.txt",
        "wietsedv/bert-base-dutch-cased": "https://huggingface.co/wietsedv/bert-base-dutch-cased/resolve/main/vocab.txt",
    },
    "tokenizer_file": {
        "bert-base-uncased": "https://huggingface.co/bert-base-uncased/resolve/main/tokenizer.json",
        "bert-large-uncased": "https://huggingface.co/bert-large-uncased/resolve/main/tokenizer.json",
        "bert-base-cased": "https://huggingface.co/bert-base-cased/resolve/main/tokenizer.json",
        "bert-large-cased": "https://huggingface.co/bert-large-cased/resolve/main/tokenizer.json",
        "bert-base-multilingual-uncased": "https://huggingface.co/bert-base-multilingual-uncased/resolve/main/tokenizer.json",
        "bert-base-multilingual-cased": "https://huggingface.co/bert-base-multilingual-cased/resolve/main/tokenizer.json",
        "bert-base-chinese": "https://huggingface.co/bert-base-chinese/resolve/main/tokenizer.json",
        "bert-base-german-cased": "https://huggingface.co/bert-base-german-cased/resolve/main/tokenizer.json",

    This tokenizer inherits from [`PreTrainedTokenizerFast`] which contains most of the main methods. Users should
    refer to this superclass for more information regarding those methods.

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
        clean_text (`bool`, *optional*, defaults to `True`):
            Whether or not to clean the text before tokenization by removing any control characters and replacing all
            whitespaces by the classic one.
        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
            Whether or not to tokenize Chinese characters. This should likely be deactivated for Japanese (see [this
            issue](https://github.com/huggingface/transformers/issues/328)).
        strip_accents: (`bool`, *optional*):
            Whether or not to strip all accents. If this option is not specified, then it will be de
...[5315 characters omitted]...
rip_accents
src/transformers/models/roformer/tokenization_roformer_fast.py:122:            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
src/transformers/models/roformer/tokenization_roformer_fast.py:123:            pre_tok_state["lowercase"] = do_lower_case
src/transformers/models/roformer/tokenization_roformer_fast.py:124:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/roformer/tokenization_roformer_fast.py:125:            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)
src/transformers/models/roformer/tokenization_utils.py:19:from tokenizers import NormalizedString, PreTokenizedString, normalizers
src/transformers/models/roformer/tokenization_utils.py:25:        self.normalizers = normalizers.BertNormalizer(
src/transformers/models/roformer/tokenization_utils.py:48:                token_list = self.normalizers.normalize_str(token).split()
src/transformers/models/roformer/tokenization_utils.py:60:        #         token_list = self.normalizers.normalize_str(token).split()
src/transformers/models/fsmt/tokenization_fsmt.py:221:        self.cache_moses_punct_normalizer = dict()
src/transformers/models/fsmt/tokenization_fsmt.py:256:        if lang not in self.cache_moses_punct_normalizer:
src/transformers/models/fsmt/tokenization_fsmt.py:257:            punct_normalizer = sm.MosesPunctNormalizer(lang=lang)
src/transformers/models/fsmt/tokenization_fsmt.py:258:            self.cache_moses_punct_normalizer[lang] = punct_normalizer
src/transformers/models/fsmt/tokenization_fsmt.py:259:        return self.cache_moses_punct_normalizer[lang].normalize(text)
src/transformers/models/xlm/tokenization_xlm.py:633:        self.cache_moses_punct_normalizer = dict()
src/transformers/models/xlm/tokenization_xlm.py:661:        if lang not in self.cache_moses_punct_normalizer:
src/transformers/models/xlm/tokenization_xlm.py:662:            punct_normalizer = sm.MosesPunctNormalizer(lang=lang)
src/transformers/models/xlm/tokenization_xlm.py:663:            self.cache_moses_punct_normalizer[lang] = punct_normalizer
src/transformers/models/xlm/tokenization_xlm.py:665:            punct_normalizer = self.cache_moses_punct_normalizer[lang]
src/transformers/models/xlm/tokenization_xlm.py:666:        return punct_normalizer.normalize(text)
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:23:from tokenizers import normalizers
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:152:        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:154:            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:155:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:157:            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:158:            pre_tok_state["lowercase"] = do_lower_case
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:159:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:160:            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)
src/transformers/models/marian/tokenization_marian.py:171:        self._setup_normalizer()
src/transformers/models/marian/tokenization_marian.py:173:    def _setup_normalizer(self):
src/transformers/models/marian/tokenization_marian.py:177:            self.punc_normalizer = MosesPunctNormalizer(self.source_lang).normalize
src/transformers/models/marian/tokenization_marian.py:180:            self.punc_normalizer = lambda x: x
src/transformers/models/marian/tokenization_marian.py:184:        return self.punc_normalizer(x) if x else ""
src/transformers/models/marian/tokenization_marian.py:303:        state.update({k: None for k in ["spm_source", "spm_target", "current_spm", "punc_normalizer"]})
src/transformers/models/marian/tokenization_marian.py:315:        self._setup_normalizer()
src/transformers/models/lxmert/modeling_tf_lxmert.py:1207:        self.visual_loss_normalizer = config.visual_loss_normalizer
src/transformers/models/lxmert/modeling_tf_lxmert.py:1420:                weight = self.visual_loss_normalizer
src/transformers/models/lxmert/modeling_lxmert.py:1031:        self.visual_loss_normalizer = config.visual_loss_normalizer
src/transformers/models/lxmert/modeling_lxmert.py:1250:                weight = self.visual_loss_normalizer
src/transformers/models/lxmert/modeling_lxmert.py:1297:        self.visual_loss_normalizer = config.visual_loss_normalizer
src/transformers/models/lxmert/configuration_lxmert.py:76:        visual_loss_normalizer (`float`, *optional*, defaults to 1/15):
src/transformers/models/lxmert/configuration_lxmert.py:137:        visual_loss_normalizer=6.67,
src/transformers/models/lxmert/configuration_lxmert.py:166:        self.visual_loss_normalizer = visual_loss_normalizer
src/transformers/models/transfo_xl/tokenization_transfo_xl.py:208:        self.moses_punct_normalizer = sm.MosesPunctNormalizer(language)
src/transformers/models/transfo_xl/tokenization_transfo_xl.py:405:        return self.moses_punct_normalizer.normalize(text)
src/transformers/models/splinter/tokenization_splinter_fast.py:20:from tokenizers import normalizers
src/transformers/models/splinter/tokenization_splinter_fast.py:133:        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
src/transformers/models/splinter/tokenization_splinter_fast.py:135:            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
src/transformers/models/splinter/tokenization_splinter_fast.py:136:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/splinter/tokenization_splinter_fast.py:138:            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
src/transformers/models/splinter/tokenization_splinter_fast.py:139:            pre_tok_state["lowercase"] = do_lower_case
src/transformers/models/splinter/tokenization_splinter_fast.py:140:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/splinter/tokenization_splinter_fast.py:141:            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)
src/transformers/models/tapas/modeling_tapas.py:2416:        normalizer = (torch.max(torch.abs(expected_result), torch.abs(answer_masked)) + EPSILON_ZERO_DIVISION).detach()
src/transformers/models/tapas/modeling_tapas.py:2418:        normalized_answer_masked = answer_masked / normalizer
src/transformers/models/tapas/modeling_tapas.py:2419:        normalized_expected_result = expected_result / normalizer
src/transformers/models/tapas/modeling_tf_tapas.py:2366:        normalizer = tf.stop_gradient(
src/transformers/models/tapas/modeling_tf_tapas.py:2369:        normalized_answer_masked = answer_masked / normalizer
src/transformers/models/tapas/modeling_tf_tapas.py:2370:        normalized_expected_result = expected_result / normalizer
src/transformers/models/gpt2/tokenization_gpt2_fast.py:149:        pre_tok_state = json.loads(self.backend_tokenizer.pre_tokenizer.__getstate__())
src/transformers/models/gpt2/tokenization_gpt2_fast.py:150:        if pre_tok_state.get("add_prefix_space", add_prefix_space) != add_prefix_space:
src/transformers/models/gpt2/tokenization_gpt2_fast.py:151:            pre_tok_class = getattr(pre_tokenizers, pre_tok_state.pop("type"))
src/transformers/models/gpt2/tokenization_gpt2_fast.py:152:            pre_tok_state["add_prefix_space"] = add_prefix_space
src/transformers/models/gpt2/tokenization_gpt2_fast.py:153:            self.backend_tokenizer.pre_tokenizer = pre_tok_class(**pre_tok_state)
src/transformers/models/mpnet/tokenization_mpnet_fast.py:21:from tokenizers import normalizers
src/transformers/models/mpnet/tokenization_mpnet_fast.py:145:        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
src/transformers/models/mpnet/tokenization_mpnet_fast.py:147:            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
src/transformers/models/mpnet/tokenization_mpnet_fast.py:148:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/mpnet/tokenization_mpnet_fast.py:150:            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
src/transformers/models/mpnet/tokenization_mpnet_fast.py:151:            pre_tok_state["lowercase"] = do_lower_case
src/transformers/models/mpnet/tokenization_mpnet_fast.py:152:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/mpnet/tokenization_mpnet_fast.py:153:            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)
src/transformers/models/bert/tokenization_bert_fast.py:20:from tokenizers import normalizers
src/transformers/models/bert/tokenization_bert_fast.py:191:        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
src/transformers/models/bert/tokenization_bert_fast.py:193:            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
src/transformers/models/bert/tokenization_bert_fast.py:194:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/bert/tokenization_bert_fast.py:196:            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
src/transformers/models/bert/tokenization_bert_fast.py:197:            pre_tok_state["lowercase"] = do_lower_case
src/transformers/models/bert/tokenization_bert_fast.py:198:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/bert/tokenization_bert_fast.py:199:            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

~~~

**Result 2**

~~~
exit code 0, 3.6s
src/transformers/models/roformer/tokenization_roformer_fast.py:99:        tokenize_chinese_chars=True,
src/transformers/models/roformer/tokenization_roformer_fast.py:100:        strip_accents=None,
src/transformers/models/roformer/tokenization_roformer_fast.py:112:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/roformer/tokenization_roformer_fast.py:113:            strip_accents=strip_accents,
src/transformers/models/roformer/tokenization_roformer_fast.py:120:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/roformer/tokenization_roformer_fast.py:124:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:100:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:103:        strip_accents: (`bool`, *optional*):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:129:        tokenize_chinese_chars=True,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:130:        strip_accents=None,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:147:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:148:            strip_accents=strip_accents,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:155:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:159:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/splinter/tokenization_splinter_fast.py:87:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/splinter/tokenization_splinter_fast.py:90:        strip_accents: (`bool`, *optional*):
src/transformers/models/splinter/tokenization_splinter_fast.py:114:        tokenize_chinese_chars=True,
src/transformers/models/splinter/tokenization_splinter_fast.py:115:        strip_accents=None,
src/transformers/models/splinter/tokenization_splinter_fast.py:127:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/splinter/tokenization_splinter_fast.py:128:            strip_accents=strip_accents,
src/transformers/models/splinter/tokenization_splinter_fast.py:136:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/splinter/tokenization_splinter_fast.py:140:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/mpnet/tokenization_mpnet_fast.py:98:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/mpnet/tokenization_mpnet_fast.py:101:        strip_accents: (`bool`, *optional*):
src/transformers/models/mpnet/tokenization_mpnet_fast.py:125:        tokenize_chinese_chars=True,
src/transformers/models/mpnet/tokenization_mpnet_fast.py:126:        strip_accents=None,
src/transformers/models/mpnet/tokenization_mpnet_fast.py:140:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/mpnet/tokenization_mpnet_fast.py:141:            strip_accents=strip_accents,
src/transformers/models/mpnet/tokenization_mpnet_fast.py:148:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/mpnet/tokenization_mpnet_fast.py:152:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/bert/tokenization_bert_fast.py:147:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/bert/tokenization_bert_fast.py:150:        strip_accents: (`bool`, *optional*):
src/transformers/models/bert/tokenization_bert_fast.py:173:        tokenize_chinese_chars=True,
src/transformers/models/bert/tokenization_bert_fast.py:174:        strip_accents=None,
src/transformers/models/bert/tokenization_bert_fast.py:186:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/bert/tokenization_bert_fast.py:187:            strip_accents=strip_accents,
src/transformers/models/bert/tokenization_bert_fast.py:194:            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
src/transformers/models/bert/tokenization_bert_fast.py:198:            pre_tok_state["strip_accents"] = strip_accents
src/transformers/models/funnel/tokenization_funnel_fast.py:101:        tokenize_chinese_chars=True,
src/transformers/models/funnel/tokenization_funnel_fast.py:102:        strip_accents=None,
src/transformers/models/funnel/tokenization_funnel_fast.py:118:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/funnel/tokenization_funnel_fast.py:119:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:77:        tokenize_chinese_chars = False
src/transformers/convert_slow_tokenizer.py:78:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:81:            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
src/transformers/convert_slow_tokenizer.py:82:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:87:            handle_chinese_chars=tokenize_chinese_chars,
src/transformers/convert_slow_tokenizer.py:88:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:116:        tokenize_chinese_chars = False
src/transformers/convert_slow_tokenizer.py:117:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:120:            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
src/transformers/convert_slow_tokenizer.py:121:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:126:            handle_chinese_chars=tokenize_chinese_chars,
src/transformers/convert_slow_tokenizer.py:127:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:166:        tokenize_chinese_chars = False
src/transformers/convert_slow_tokenizer.py:167:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:170:            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
src/transformers/convert_slow_tokenizer.py:171:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:176:            handle_chinese_chars=tokenize_chinese_chars,
src/transformers/convert_slow_tokenizer.py:177:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:205:        tokenize_chinese_chars = False
src/transformers/convert_slow_tokenizer.py:206:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:209:            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
src/transformers/convert_slow_tokenizer.py:210:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:215:            handle_chinese_chars=tokenize_chinese_chars,
src/transformers/convert_slow_tokenizer.py:216:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:309:        tokenizer.normalizer = normalizers.BertNormalizer(lowercase=False, strip_accents=False)
src/transformers/convert_slow_tokenizer.py:356:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:359:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:365:            strip_accents=strip_accents,
src/transformers/convert_slow_tokenizer.py:850:        tokenize_chinese_chars = False
src/transformers/convert_slow_tokenizer.py:851:        strip_accents = False
src/transformers/convert_slow_tokenizer.py:854:            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
src/transformers/convert_slow_tokenizer.py:855:            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
src/transformers/convert_slow_tokenizer.py:860:            handle_chinese_chars=tokenize_chinese_chars,
src/transformers/convert_slow_tokenizer.py:861:            strip_accents=strip_accents,
src/transformers/models/squeezebert/tokenization_squeezebert_fast.py
src/transformers/models/layoutlm/tokenization_layoutlm_fast.py
src/transformers/models/lxmert/tokenization_lxmert_fast.py
src/transformers/models/electra/tokenization_electra_fast.py
src/transformers/models/mobilebert/tokenization_mobilebert_fast.py
src/transformers/models/retribert/tokenization_retribert_fast.py
src/transformers/models/dpr/tokenization_dpr_fast.py
src/transformers/models/convbert/tokenization_convbert_fast.py
src/transformers/models/distilbert/tokenization_distilbert_fast.py
src/transformers/models/funnel/tokenization_funnel_fast.py
templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}/tokenization_fast_{{cookiecutter.lowercase_modelname}}.py


import os
import unittest

from transformers import BertTokenizerFast
from transformers.models.bert.tokenization_bert import (
    VOCAB_FILES_NAMES,
    BasicTokenizer,
    BertTokenizer,
    WordpieceTokenizer,
    _is_control,
    _is_punctuation,
    _is_whitespace,
)
from transformers.testing_utils import require_tokenizers, slow

from .test_tokenization_common import TokenizerTesterMixin, filter_non_english


@require_tokenizers
class BertTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = BertTokenizer
    rust_tokenizer_class = BertTokenizerFast
    test_rust_tokenizer = True
    space_between_special_tokens = True
    from_pretrained_filter = filter_non_english

    def setUp(self):
        super().setUp()

        vocab_tokens = [
            "[UNK]",
            "[CLS]",
            "[SEP]",
            "[PAD]",
            "[MASK]",
            "want",
            "##want",
            "##ed",
            "wa",
            "un",
            "runn",
            "##ing",
            ",",

        # Example taken from the issue https://github.com/huggingface/tokenizers/issues/340
        self.assertListEqual([tokenizer.tokenize(t) for t in ["Test", "\xad", "test"]], [["[UNK]"], [], ["[UNK]"]])

        self.assertListEqual(
            [rust_tokenizer.tokenize(t) for t in ["Test", "\xad", "test"]], [["[UNK]"], [], ["[UNK]"]]
        )

    @slow
    def test_sequence_builders(self):
        tokenizer = self.tokenizer_class.from_pretrained("bert-base-uncased")

        text = tokenizer.encode("sequence builders", add_special_tokens=False)
        text_2 = tokenizer.encode("multi-sequence build", add_special_tokens=False)

        encoded_sentence = tokenizer.build_inputs_with_special_tokens(text)
        encoded_pair = tokenizer.build_inputs_with_special_tokens(text, text_2)

        assert encoded_sentence == [101] + text + [102]
        assert encoded_pair == [101] + text + [102] + text_2 + [102]

    def test_offsets_with_special_characters(self):
        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)

                sentence = f"A, naïve {tokenizer_r.mask_token} AllenNLP sentence."
                tokens = tokenizer_r.encode_plus(
                    sentence,
                    return_attention_mask=False,
                    return_token_type_ids=False,
                    return_offsets_mapping=True,
                    add_special_tokens=True,
                )

                do_lower_case = tokenizer_r.do_lower_case if hasattr(tokenizer_r, "do_lower_case") else False
                expected_results = (
                    [
                        ((0, 0), tokenizer_r.cls_token),
                        ((0, 1), "A"),
                        ((1, 2), ","),
                        ((3, 5), "na"),
                        ((5, 6), "##ï"),
                        ((6, 8), "##ve"),
                        ((9, 15), tokenizer_r.mask_token),
                        ((16, 21), "Allen"),
                        ((21, 23), "##NL"),
                        ((23, 24), "##P"),
                        ((25, 33), "sentence"),
                        ((33, 34), "."),
                        ((0, 0), tokenizer_r.sep_token),
                    ]
                    if not do_lower_case
                    else [
                        ((0, 0), tokenizer_r.cls_token),
                        ((0, 1), "a"),
                        ((1, 2), ","),
                        ((3, 8), "naive"),
                        ((9, 15), tokenizer_r.mask_token),
                        ((16, 21), "allen"),
                        ((21, 23), "##nl"),
                        ((23, 24), "##p"),
                        ((25, 33), "sentence"),
                        ((33, 34), "."),
                        ((0, 0), tokenizer_r.sep_token),
                    ]
                )

                self.assertEqual(
                    [e[1] for e in expected_results], tokenizer_r.convert_ids_to_tokens(tokens["input_ids"])
                )
                self.assertEqual([e[0] for e in expected_results], tokens["offset_mapping"])
test_tokenization_albert.py
test_tokenization_auto.py
test_tokenization_bart.py
test_tokenization_barthez.py
test_tokenization_bartpho.py
test_tokenization_bert.py
test_tokenization_bert_generation.py
test_tokenization_bert_japanese.py
test_tokenization_bertweet.py
test_tokenization_big_bird.py
test_tokenization_blenderbot.py
test_tokenization_byt5.py
test_tokenization_camembert.py
test_tokenization_canine.py
test_tokenization_clip.py
test_tokenization_common.py
test_tokenization_cpm.py
test_tokenization_ctrl.py
test_tokenization_deberta.py
test_tokenization_deberta_v2.py
test_tokenization_distilbert.py
test_tokenization_dpr.py
test_tokenization_fast.py
test_tokenization_fnet.py
test_tokenization_fsmt.py
test_tokenization_funnel.py
test_tokenization_gpt2.py
test_tokenization_herbert.py
test_tokenization_layoutlm.py
test_tokenization_layoutlmv2.py
test_tokenization_layoutxlm.py
test_tokenization_luke.py
test_tokenization_lxmert.py
test_tokenization_m2m_100.py
test_tokenization_marian.py
test_tokenization_mbart.py
test_tokenization_mbart50.py
test_tokenization_mluke.py
test_tokenization_mpnet.py
test_tokenization_openai.py
test_tokenization_pegasus.py
test_tokenization_perceiver.py
test_tokenization_phobert.py
test_tokenization_prophetnet.py
test_tokenization_rag.py
test_tokenization_reformer.py
test_tokenization_roberta.py
test_tokenization_roformer.py
test_tokenization_small_blenderbot.py
test_tokenization_speech_to_text.py
test_tokenization_speech_to_text_2.py
test_tokenization_squeezebert.py
test_tokenization_t5.py
test_tokenization_tapas.py
test_tokenization_transfo_xl.py
test_tokenization_utils.py
test_tokenization_wav2vec2.py
test_tokenization_wav2vec2_phoneme.py
test_tokenization_xlm.py
test_tokenization_xlm_prophetnet.py
test_tokenization_xlm_roberta.py
test_tokenization_xlnet.py
/testbed/src/transformers/__init__.py 0.21.4

~~~

#### 3. bash

~~~
cd /testbed/src/transformers/models; for m in bert:160,240 funnel:85,140 layoutlmv2:112,185 mpnet:108,160 splinter:95,165 roformer:78,165; do echo "=== $m"; sed -n "${m#*:}p" ${m%:*}/tokenization_${m%:*}_fast.py; done; echo; sed -n 65,240p ../convert_slow_tokenizer.py; sed -n 840,890p ../convert_slow_tokenizer.py
~~~

**Result 3**

~~~
exit code 0, 0.9s
=== bert:160,240
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    slow_tokenizer_class = BertTokenizer

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        do_lower_case=True,
        unk_token="[UNK]",
        sep_token="[SEP]",
        pad_token="[PAD]",
        cls_token="[CLS]",
        mask_token="[MASK]",
        tokenize_chinese_chars=True,
        strip_accents=None,
        **kwargs
    ):
        super().__init__(
            vocab_file,
            tokenizer_file=tokenizer_file,
            do_lower_case=do_lower_case,
            unk_token=unk_token,
            sep_token=sep_token,
            pad_token=pad_token,
            cls_token=cls_token,
            mask_token=mask_token,
            tokenize_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            **kwargs,
        )

        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
        if (
            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
        ):
            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
            pre_tok_state["lowercase"] = do_lower_case
            pre_tok_state["strip_accents"] = strip_accents
            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

        self.do_lower_case = do_lower_case

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A BERT sequence has the following format:

        - single sequence: `[CLS] X [SEP]`
        - pair of sequences: `[CLS] A [SEP] B [SEP]`

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        output = [self.cls_token_id] + token_ids_0 + [self.sep_token_id]

        if token_ids_1:
            output += token_ids_1 + [self.sep_token_id]

        return output

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A BERT sequence
        pair mask has the following format:

        ```
        0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
        | first sequence    | second sequence |
        ```

        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).

=== funnel:85,140
    slow_tokenizer_class = FunnelTokenizer
    cls_token_type_id: int = 2

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        do_lower_case=True,
        unk_token="<unk>",
        sep_token="<sep>",
        pad_token="<pad>",
        cls_token="<cls>",
        mask_token="<mask>",
        bos_token="<s>",
        eos_token="</s>",
        clean_text=True,
        tokenize_chinese_chars=True,
        strip_accents=None,
        wordpieces_prefix="##",
        **kwargs
    ):
        super().__init__(
            vocab_file,
            tokenizer_file=tokenizer_file,
            do_lower_case=do_lower_case,
            unk_token=unk_token,
            sep_token=sep_token,
            pad_token=pad_token,
            cls_token=cls_token,
            mask_token=mask_token,
            bos_token=bos_token,
            eos_token=eos_token,
            clean_text=clean_text,
            tokenize_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            wordpieces_prefix=wordpieces_prefix,
            **kwargs,
        )

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task. A Funnel
        Transformer sequence pair mask has the following format:

        ```
        2 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1
        | first sequence    | second sequence |
        ```

        If `token_ids_1` is `None`, this method only returns the first portion of the mask (0s).

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
=== layoutlmv2:112,185
    slow_tokenizer_class = LayoutLMv2Tokenizer

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        do_lower_case=True,
        unk_token="[UNK]",
        sep_token="[SEP]",
        pad_token="[PAD]",
        cls_token="[CLS]",
        mask_token="[MASK]",
        cls_token_box=[0, 0, 0, 0],
        sep_token_box=[1000, 1000, 1000, 1000],
        pad_token_box=[0, 0, 0, 0],
        pad_token_label=-100,
        only_label_first_subword=True,
        tokenize_chinese_chars=True,
        strip_accents=None,
        **kwargs
    ):
        super().__init__(
            vocab_file,
            tokenizer_file=tokenizer_file,
            do_lower_case=do_lower_case,
            unk_token=unk_token,
            sep_token=sep_token,
            pad_token=pad_token,
            cls_token=cls_token,
            mask_token=mask_token,
            cls_token_box=cls_token_box,
            sep_token_box=sep_token_box,
            pad_token_box=pad_token_box,
            pad_token_label=pad_token_label,
            only_label_first_subword=only_label_first_subword,
            tokenize_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            **kwargs,
        )

        pre_tok_state
...[8449 characters omitted]...
ild_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A RoFormer sequence has the following format:

        - single sequence: `[CLS] X [SEP]`
        - pair of sequences: `[CLS] A [SEP] B [SEP]`

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        output = [self.cls_token_id] + token_ids_0 + [self.sep_token_id]

        if token_ids_1:
            output += token_ids_1 + [self.sep_token_id]

        return output

    def create_token_type_ids_from_sequences(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:

    def __init__(self, original_tokenizer):
        self.original_tokenizer = original_tokenizer

    def converted(self) -> Tokenizer:
        raise NotImplementedError()


class BertConverter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        tokenize_chinese_chars = False
        strip_accents = False
        do_lower_case = False
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.BertPreTokenizer()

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


class SplinterConverter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        tokenize_chinese_chars = False
        strip_accents = False
        do_lower_case = False
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.BertPreTokenizer()

        cls = str(self.original_tokenizer.cls_token)
        sep = str(self.original_tokenizer.sep_token)
        question = str(self.original_tokenizer.question_token)
        dot = "."
        cls_token_id = self.original_tokenizer.cls_token_id
        sep_token_id = self.original_tokenizer.sep_token_id
        question_token_id = self.original_tokenizer.question_token_id
        dot_token_id = self.original_tokenizer.convert_tokens_to_ids(".")

        if self.original_tokenizer.padding_side == "right":
            pair = f"{cls}:0 $A:0 {question} {dot} {sep}:0 $B:1 {sep}:1"
        else:
            pair = f"{cls}:0 $A:0 {sep}:0 $B:1 {question} {dot} {sep}:1"

        tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{cls}:0 $A:0 {sep}:0",
            pair=pair,
            special_tokens=[
                (cls, cls_token_id),
                (sep, sep_token_id),
                (question, question_token_id),
                (dot, dot_token_id),
            ],
        )
        tokenizer.decoder = decoders.WordPiece(prefix="##")

        return tokenizer


class FunnelConverter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        tokenize_chinese_chars = False
        strip_accents = False
        do_lower_case = False
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.BertPreTokenizer()

        cls = str(self.original_tokenizer.cls_token)
        sep = str(self.original_tokenizer.sep_token)
        cls_token_id = self.original_tokenizer.cls_token_id
        sep_token_id = self.original_tokenizer.sep_token_id

        tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{cls}:2 $A:0 {sep}:0",  # token_type_id is 2 for Funnel transformer
            pair=f"{cls}:2 $A:0 {sep}:0 $B:1 {sep}:1",
            special_tokens=[
                (cls, cls_token_id),
                (sep, sep_token_id),
            ],
        )
        tokenizer.decoder = decoders.WordPiece(prefix="##")

        return tokenizer


class MPNetConverter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        tokenize_chinese_chars = False
        strip_accents = False
        do_lower_case = False
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.BertPreTokenizer()

        cls = str(self.original_tokenizer.cls_token)
        sep = str(self.original_tokenizer.sep_token)
        cls_token_id = self.original_tokenizer.cls_token_id
        sep_token_id = self.original_tokenizer.sep_token_id

        tokenizer.post_processor = processors.TemplateProcessing(
            single=f"{cls}:0 $A:0 {sep}:0",
            pair=f"{cls}:0 $A:0 {sep}:0 {sep}:0 $B:1 {sep}:1",  # MPNet uses two [SEP] tokens
            special_tokens=[
                (cls, cls_token_id),
                (sep, sep_token_id),
            ],
        )
        tokenizer.decoder = decoders.WordPiece(prefix="##")

        return tokenizer


class OpenAIGPTConverter(Converter):
    def converted(self) -> Tokenizer:
        tokenizer.post_processor = processors.ByteLevel(trim_offsets=False)

        return tokenizer


class LayoutLMv2Converter(Converter):
    def converted(self) -> Tokenizer:
        vocab = self.original_tokenizer.vocab
        tokenizer = Tokenizer(WordPiece(vocab, unk_token=str(self.original_tokenizer.unk_token)))

        tokenize_chinese_chars = False
        strip_accents = False
        do_lower_case = True
        if hasattr(self.original_tokenizer, "basic_tokenizer"):
            tokenize_chinese_chars = self.original_tokenizer.basic_tokenizer.tokenize_chinese_chars
            strip_accents = self.original_tokenizer.basic_tokenizer.strip_accents
            do_lower_case = self.original_tokenizer.basic_tokenizer.do_lower_case

        tokenizer.normalizer = normalizers.BertNormalizer(
            clean_text=True,
            handle_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            lowercase=do_lower_case,
        )
        tokenizer.pre_tokenizer = pre_tokenizers.BertPreTokenizer()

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


class BlenderbotConverter(Converter):
    def converted(self) -> Tokenizer:
        ot = self.original_tokenizer
        vocab = ot.encoder
        merges = list(ot.bpe_ranks.keys())

        tokenizer = Tokenizer(

~~~

#### 4. bash

~~~
cd /testbed; sed -n 60,220p src/transformers/models/roformer/tokenization_roformer.py | grep -n "chinese\|strip_acc\|basic" ; cat tests/test_tokenization_roformer.py tests/test_tokenization_mpnet.py | head -150; cat src/transformers/models/roformer/tokenization_utils.py; ls tests | grep -i splinter; grep -rn "handle_chinese\|normalizer" tests/test_token*.py; T="templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}"; sed -n 50,240p "$T"/tokenization_fast*.py; grep -n "tokenize_chinese\|BasicTok" src/transformers/models/{mpnet,layoutlmv2,splinter,funnel,herbert,openai}/*.py; ls ~/.cache/huggingface* 2>/dev/null
~~~

**Result 4**

~~~
exit code 0, 0.8s
14:        do_basic_tokenize (`bool`, *optional*, defaults to `True`):
15:            Whether or not to do basic tokenization before WordPiece.
18:            `do_basic_tokenize=True`
34:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
39:        strip_accents: (`bool`, *optional*):
48:    >>> tokenizer = RoFormerTokenizer.from_pretrained("junnyu/roformer_chinese_base")
61:        do_basic_tokenize=True,
68:        tokenize_chinese_chars=True,
69:        strip_accents=None,
74:            do_basic_tokenize=do_basic_tokenize,
81:            tokenize_chinese_chars=tokenize_chinese_chars,
82:            strip_accents=strip_accents,
93:        self.do_basic_tokenize = do_basic_tokenize
94:        if do_basic_tokenize:
95:            self.basic_tokenizer = BasicTokenizer(
98:                tokenize_chinese_chars=tokenize_chinese_chars,
99:                strip_accents=strip_accents,
113:        return self.basic_tokenizer.do_lower_case
144:            if self.do_basic_tokenize:
145:                for token in self.basic_tokenizer.tokenize(text, never_split=self.all_special_tokens):
147:                    if token in self.basic_tokenizer.never_split:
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

import unittest

from transformers import RoFormerTokenizer, RoFormerTokenizerFast
from transformers.testing_utils import require_rjieba, require_tokenizers

from .test_tokenization_common import TokenizerTesterMixin


@require_rjieba
@require_tokenizers
class RoFormerTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = RoFormerTokenizer
    rust_tokenizer_class = RoFormerTokenizerFast
    space_between_special_tokens = True
    test_rust_tokenizer = True

    def setUp(self):
        super().setUp()

    def get_tokenizer(self, **kwargs):
        return self.tokenizer_class.from_pretrained("junnyu/roformer_chinese_base", **kwargs)

    def get_rust_tokenizer(self, **kwargs):
        return self.rust_tokenizer_class.from_pretrained("junnyu/roformer_chinese_base", **kwargs)

    def get_chinese_input_output_texts(self):
        input_text = "永和服装饰品有限公司,今天天气非常好"
        output_text = "永和 服装 饰品 有限公司 , 今 天 天 气 非常 好"
        return input_text, output_text

    def test_tokenizer(self):
        tokenizer = self.get_tokenizer()
        input_text, output_text = self.get_chinese_input_output_texts()
        tokens = tokenizer.tokenize(input_text)

        self.assertListEqual(tokens, output_text.split())

        input_tokens = tokens + [tokenizer.unk_token]
        exp_tokens = [22943, 21332, 34431, 45904, 117, 306, 1231, 1231, 2653, 33994, 1266, 100]
        self.assertListEqual(tokenizer.convert_tokens_to_ids(input_tokens), exp_tokens)

    def test_rust_tokenizer(self):
        tokenizer = self.get_rust_tokenizer()
        input_text, output_text = self.get_chinese_input_output_texts()
        tokens = tokenizer.tokenize(input_text)
        self.assertListEqual(tokens, output_text.split())
        input_tokens = tokens + [tokenizer.unk_token]
        exp_tokens = [22943, 21332, 34431, 45904, 117, 306, 1231, 1231, 2653, 33994, 1266, 100]
        self.assertListEqual(tokenizer.convert_tokens_to_ids(input_tokens), exp_tokens)

    # can't train new_tokenizer via Tokenizers lib
    def test_training_new_tokenizer(self):
        pass

    # can't train new_tokenizer via Tokenizers lib
    def test_training_new_tokenizer_with_special_tokens_change(self):
        pass
# coding=utf-8
# Copyright 2020 The HuggingFace Inc. team, Microsoft Corporation.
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

from transformers import MPNetTokenizerFast
from transformers.models.mpnet.tokenization_mpnet import VOCAB_FILES_NAMES, MPNetTokenizer
from transformers.testing_utils import require_tokenizers, slow

from .test_tokenization_common import TokenizerTesterMixin


@require_tokenizers
class MPNetTokenizerTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = MPNetTokenizer
    rust_tokenizer_class = MPNetTokenizerFast
    test_rust_tokenizer = True
    space_between_special_tokens = True

    def setUp(self):
        super().setUp()

        vocab_tokens = [
            "[UNK]",
            "[CLS]",
            "[SEP]",
            "[PAD]",
            "[MASK]",
            "want",
            "##want",
            "##ed",
            "wa",
            "un",
            "runn",
            "##ing",
            ",",
            "low",
            "lowest",
        ]
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def get_input_output_texts(self, tokenizer):
        input_text = "UNwant\u00E9d,running"
        output_text = "unwanted, running"
        return input_text, output_text


...[8249 characters omitted]...
S
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    slow_tokenizer_class = {{cookiecutter.camelcase_modelname}}Tokenizer

    def __init__(
            self,
            vocab_file,
            merges_file,
            unk_token="<|endoftext|>",
            bos_token="<|endoftext|>",
            eos_token="<|endoftext|>",
            add_prefix_space=False,
            trim_offsets=True,
            **kwargs
    ):
        super().__init__(
            ByteLevelBPETokenizer(
                vocab_file=vocab_file,
                merges_file=merges_file,
                add_prefix_space=add_prefix_space,
                trim_offsets=trim_offsets,
            ),
            bos_token=bos_token,
            eos_token=eos_token,
            unk_token=unk_token,
            **kwargs,
        )
        self.add_prefix_space = add_prefix_space

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        output = [self.bos_token_id] + token_ids_0 + [self.eos_token_id]
        if token_ids_1 is None:
            return output

        return output + [self.eos_token_id] + token_ids_1 + [self.eos_token_id]


    def create_token_type_ids_from_sequences(
            self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Create a mask from the two sequences passed to be used in a sequence-pair classification task.
        {{cookiecutter.modelname}} does not make use of token type ids, therefore a list of zeros is returned.

        Args:
            token_ids_0 (`List[int]`):
                List of IDs.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`:  List of zeros.
        """
        sep = [self.sep_token_id]
        cls = [self.cls_token_id]

        if token_ids_1 is None:
            return len(cls + token_ids_0 + sep) * [0]
        return len(cls + token_ids_0 + sep + sep + token_ids_1 + sep) * [0]


{% endif %}
src/transformers/models/mpnet/tokenization_mpnet.py:117:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/mpnet/tokenization_mpnet.py:146:        tokenize_chinese_chars=True,
src/transformers/models/mpnet/tokenization_mpnet.py:171:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/mpnet/tokenization_mpnet.py:185:            self.basic_tokenizer = BasicTokenizer(
src/transformers/models/mpnet/tokenization_mpnet.py:188:                tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/mpnet/tokenization_mpnet.py:327:# Copied from transformers.models.bert.tokenization_bert.BasicTokenizer
src/transformers/models/mpnet/tokenization_mpnet.py:328:class BasicTokenizer(object):
src/transformers/models/mpnet/tokenization_mpnet.py:330:    Constructs a BasicTokenizer that will run basic tokenization (punctuation splitting, lower casing, etc.).
src/transformers/models/mpnet/tokenization_mpnet.py:338:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/mpnet/tokenization_mpnet.py:348:    def __init__(self, do_lower_case=True, never_split=None, tokenize_chinese_chars=True, strip_accents=None):
src/transformers/models/mpnet/tokenization_mpnet.py:353:        self.tokenize_chinese_chars = tokenize_chinese_chars
src/transformers/models/mpnet/tokenization_mpnet.py:376:        if self.tokenize_chinese_chars:
src/transformers/models/mpnet/tokenization_mpnet.py:377:            text = self._tokenize_chinese_chars(text)
src/transformers/models/mpnet/tokenization_mpnet.py:426:    def _tokenize_chinese_chars(self, text):
src/transformers/models/mpnet/tokenization_mpnet.py:495:                already been passed through *BasicTokenizer*.
src/transformers/models/mpnet/tokenization_mpnet_fast.py:98:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/mpnet/tokenization_mpnet_fast.py:125:        tokenize_chinese_chars=True,
src/transformers/models/mpnet/tokenization_mpnet_fast.py:140:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:181:        tokenize_chinese_chars=True,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:201:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:217:            self.basic_tokenizer = BasicTokenizer(
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:220:                tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1285:# Copied from transformers.models.bert.tokenization_bert.BasicTokenizer
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1286:class BasicTokenizer(object):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1288:    Constructs a BasicTokenizer that will run basic tokenization (punctuation splitting, lower casing, etc.).
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1296:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1306:    def __init__(self, do_lower_case=True, never_split=None, tokenize_chinese_chars=True, strip_accents=None):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1311:        self.tokenize_chinese_chars = tokenize_chinese_chars
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1334:        if self.tokenize_chinese_chars:
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1335:            text = self._tokenize_chinese_chars(text)
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1384:    def _tokenize_chinese_chars(self, text):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2.py:1453:                already been passed through *BasicTokenizer*.
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:100:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:129:        tokenize_chinese_chars=True,
src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py:147:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/splinter/tokenization_splinter.py:109:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/splinter/tokenization_splinter.py:136:        tokenize_chinese_chars=True,
src/transformers/models/splinter/tokenization_splinter.py:149:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/splinter/tokenization_splinter.py:163:            self.basic_tokenizer = BasicTokenizer(
src/transformers/models/splinter/tokenization_splinter.py:166:                tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/splinter/tokenization_splinter.py:328:class BasicTokenizer(object):
src/transformers/models/splinter/tokenization_splinter.py:330:    Constructs a BasicTokenizer that will run basic tokenization (punctuation splitting, lower casing, etc.).
src/transformers/models/splinter/tokenization_splinter.py:338:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/splinter/tokenization_splinter.py:348:    def __init__(self, do_lower_case=True, never_split=None, tokenize_chinese_chars=True, strip_accents=None):
src/transformers/models/splinter/tokenization_splinter.py:353:        self.tokenize_chinese_chars = tokenize_chinese_chars
src/transformers/models/splinter/tokenization_splinter.py:376:        if self.tokenize_chinese_chars:
src/transformers/models/splinter/tokenization_splinter.py:377:            text = self._tokenize_chinese_chars(text)
src/transformers/models/splinter/tokenization_splinter.py:426:    def _tokenize_chinese_chars(self, text):
src/transformers/models/splinter/tokenization_splinter.py:494:            already been passed through *BasicTokenizer*.
src/transformers/models/splinter/tokenization_splinter_fast.py:87:        tokenize_chinese_chars (`bool`, *optional*, defaults to `True`):
src/transformers/models/splinter/tokenization_splinter_fast.py:114:        tokenize_chinese_chars=True,
src/transformers/models/splinter/tokenization_splinter_fast.py:127:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/funnel/tokenization_funnel.py:87:        tokenize_chinese_chars=True,
src/transformers/models/funnel/tokenization_funnel.py:103:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/funnel/tokenization_funnel_fast.py:101:        tokenize_chinese_chars=True,
src/transformers/models/funnel/tokenization_funnel_fast.py:118:            tokenize_chinese_chars=tokenize_chinese_chars,
src/transformers/models/herbert/tokenization_herbert.py:17:from ..bert.tokenization_bert import BasicTokenizer
src/transformers/models/herbert/tokenization_herbert.py:87:        self.bert_pre_tokenizer = BasicTokenizer(
src/transformers/models/herbert/tokenization_herbert.py:90:            tokenize_chinese_chars=False,
src/transformers/models/openai/tokenization_openai.py:25:from ..bert.tokenization_bert import BasicTokenizer
src/transformers/models/openai/tokenization_openai.py:79:      `BasicTokenizer` if not.
src/transformers/models/openai/tokenization_openai.py:110:            logger.warning("ftfy or spacy is not installed using BERT BasicTokenizer instead of SpaCy & ftfy.")
src/transformers/models/openai/tokenization_openai.py:111:            self.nlp = BasicTokenizer(do_lower_case=True)
src/transformers/models/openai/tokenization_openai.py:182:            # Using BERT's BasicTokenizer
src/transformers/models/openai/tokenization_openai_fast.py:46:    - uses BERT's BasicTokenizer for pre-BPE tokenization
transformers

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; python - <<'E'\nfrom tokenizers import normalizers as n\nimport json\nfor x in (n.BertNormalizer(lowercase=True,strip_accents=None),n.Sequence([n.BertNormalizer()]),n.Lowercase()):\n    print(x.__getstate__())\nE\npython -m pytest -q tests/test_tokenization_{bert,roformer,mpnet,layoutlmv2,funnel,fast,distilbert,layoutlm,lxmert,electra,squeezebert,dpr}.py 2>&1 | tail -60",
 "timeout_s": 1800
}
~~~

**Result 5**

~~~
exit code 0, 41.9s
b'{"type":"BertNormalizer","clean_text":true,"handle_chinese_chars":true,"strip_accents":null,"lowercase":true}'
b'{"type":"Sequence","normalizers":[{"type":"BertNormalizer","clean_text":true,"handle_chinese_chars":true,"strip_accents":null,"lowercase":true}]}'
b'{"type":"Lowercase"}'

no tests ran in 1.67s
2026-12-23 07:19:53.201771: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:19:56.932872: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
ERROR: file or directory not found: tests/test_tokenization_electra.py


~~~

#### 6. bash

~~~
cd /testbed/src/transformers/models; sed -n 85,160p roformer/tokenization_roformer_fast.py; echo =====SPL; sed -n 128,148p splinter/tokenization_splinter_fast.py; echo ====MP; sed -n 142,158p mpnet/tokenization_mpnet_fast.py; echo ===LLM; sed -n 150,170p layoutlmv2/tokenization_layoutlmv2_fast.py; sed -n 340,372p ../convert_slow_tokenizer.py; cat roformer/tokenization_utils.py | sed -n 17,70p
~~~

#### 7. bash

~~~
cd /testbed; ls tests | grep -i splinter; grep -n "get_tokenizer\|def \|import" tests/test_tokenization_{bert,mpnet,funnel,layoutlmv2}.py | head -90; grep -n "tokenizers_list\|def get_rust\|def get_tok" -A4 tests/test_tokenization_common.py | head -70; tail -25 tests/test_tokenization_mpnet.py; python -c 'import rjieba' ; git log --oneline -5 -- src/transformers/models/bert/tokenization_bert_fast.py
~~~

**Result 6**

~~~
exit code 0, 1.6s
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    pretrained_init_configuration = PRETRAINED_INIT_CONFIGURATION
    slow_tokenizer_class = RoFormerTokenizer

    def __init__(
        self,
        vocab_file=None,
        tokenizer_file=None,
        do_lower_case=True,
        unk_token="[UNK]",
        sep_token="[SEP]",
        pad_token="[PAD]",
        cls_token="[CLS]",
        mask_token="[MASK]",
        tokenize_chinese_chars=True,
        strip_accents=None,
        **kwargs
    ):
        super().__init__(
            vocab_file,
            tokenizer_file=tokenizer_file,
            do_lower_case=do_lower_case,
            unk_token=unk_token,
            sep_token=sep_token,
            pad_token=pad_token,
            cls_token=cls_token,
            mask_token=mask_token,
            tokenize_chinese_chars=tokenize_chinese_chars,
            strip_accents=strip_accents,
            **kwargs,
        )

        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
        if (
            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
        ):
            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
            pre_tok_state["lowercase"] = do_lower_case
            pre_tok_state["strip_accents"] = strip_accents
            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

        self.do_lower_case = do_lower_case

    def __getstate__(self):
        state = self.__dict__.copy()
        state["_tokenizer"].pre_tokenizer = BertPreTokenizer()
        return state

    def __setstate__(self, d):
        self.__dict__ = d
        vocab = self.__dict__["_tokenizer"].get_vocab()
        self.__dict__["_tokenizer"].pre_tokenizer = PreTokenizer.custom(JiebaPreTokenizer(vocab))

    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None):
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. A RoFormer sequence has the following format:

        - single sequence: `[CLS] X [SEP]`
        - pair of sequences: `[CLS] A [SEP] B [SEP]`

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
            token_ids_1 (`List[int]`, *optional*):
                Optional second list of IDs for sequence pairs.

        Returns:
            `List[int]`: List of [input IDs](../glossary#input-ids) with the appropriate special tokens.
        """
        output = [self.cls_token_id] + token_ids_0 + [self.sep_token_id]

        if token_ids_1:
            output += token_ids_1 + [self.sep_token_id]

=====SPL
            strip_accents=strip_accents,
            additional_special_tokens=(question_token,),
            **kwargs,
        )

        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
        if (
            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
        ):
            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
            pre_tok_state["lowercase"] = do_lower_case
            pre_tok_state["strip_accents"] = strip_accents
            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

        self.do_lower_case = do_lower_case

    @property
    def question_token_id(self):
        """
        `Optional[int]`: Id of the question token in the vocabulary, used to condition the answer on a question
====MP
            **kwargs,
        )

        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
        if (
            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
        ):
            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
            pre_tok_state["lowercase"] = do_lower_case
            pre_tok_state["strip_accents"] = strip_accents
            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

        self.do_lower_case = do_lower_case

    @property
    def mask_token(self) -> str:
===LLM
        )

        pre_tok_state = json.loads(self.backend_tokenizer.normalizer.__getstate__())
        if (
            pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
            or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
        ):
            pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
            pre_tok_state["lowercase"] = do_lower_case
            pre_tok_state["strip_accents"] = strip_accents
            self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

        self.do_lower_case = do_lower_case

        # additional properties
        self.cls_token_box = cls_token_box
        self.sep_token_box = sep_token_box
        self.pad_token_box = pad_token_box
        self.pad_token_label = pad_token_label
        self.only_label_first_subword = only_label_first_subword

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
from typing import List

from tokenizers import NormalizedString, PreTokenizedString, normalizers


class JiebaPreTokenizer:
    def __init__(self, vocab) -> None:
        self.vocab = vocab
        self.normalizers = normalizers.BertNormalizer(
            clean_text=False,
            handle_chinese_chars=True,
            strip_accents=False,
            lowercase=False,
        )
        try:
            import rjieba
        except ImportError:
            raise ImportError(
                "You need to install rjieba to use RoFormerTokenizer. "
                "See https://pypi.org/project/rjieba/ for installation."
            )
        self.jieba = rjieba

    def jieba_split(self, i: int, normalized_string: NormalizedString) -> List[NormalizedString]:
        splits = []

        # this code slice normalized_string is too slow (6s) but test_alignement_methods can pass
        for token, start, end in self.jieba.tokenize(str(normalized_string), hmm=False):
            if token in self.vocab:
                splits.append(normalized_string[start:end])
            else:
                token_list = self.normalizers.normalize_str(token).split()
                for token in token_list:
                    if token:
                        end = start + len(token)
                        splits.append(normalized_string[start:end])
                        start = end

        # this code test_alignement_methods can't pass but fast (300ms)
        # for token in self.jieba.cut(str(normalized_string), False):
        #     if token in self.vocab:
        #         splits.append(NormalizedString(token))
        #     else:
        #         token_list = self.normalizers.normalize_str(token).split()
        #         for token in token_list:
        #             if token:
        #                 splits.append(NormalizedString(token))

        return splits

    def pre_tokenize(self, pretok: PreTokenizedString):
        pretok.split(self.jieba_split)

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_tokenization_{bert,roformer,mpnet,layoutlmv2,funnel,fast,distilbert,layoutlm,lxmert,squeezebert,dpr}.py 2>&1 | tail -60 | cut -c1-220 | tee /tmp/base.txt",
 "timeout_s": 1800
}
~~~

**Result 7**

~~~
exit code 0, 1.4s
test_modeling_splinter.py
tests/test_tokenization_bert.py:17:import os
tests/test_tokenization_bert.py:18:import unittest
tests/test_tokenization_bert.py:20:from transformers import BertTokenizerFast
tests/test_tokenization_bert.py:21:from transformers.models.bert.tokenization_bert import (
tests/test_tokenization_bert.py:30:from transformers.testing_utils import require_tokenizers, slow
tests/test_tokenization_bert.py:32:from .test_tokenization_common import TokenizerTesterMixin, filter_non_english
tests/test_tokenization_bert.py:44:    def setUp(self):
tests/test_tokenization_bert.py:68:    def get_input_output_texts(self, tokenizer):
tests/test_tokenization_bert.py:73:    def test_full_tokenizer(self):
tests/test_tokenization_bert.py:80:    def test_rust_and_python_full_tokenizers(self):
tests/test_tokenization_bert.py:84:        tokenizer = self.get_tokenizer()
tests/test_tokenization_bert.py:103:        tokenizer = self.get_tokenizer(do_lower_case=True)
tests/test_tokenization_bert.py:121:    def test_chinese(self):
tests/test_tokenization_bert.py:126:    def test_basic_tokenizer_lower(self):
tests/test_tokenization_bert.py:134:    def test_basic_tokenizer_lower_strip_accents_false(self):
tests/test_tokenization_bert.py:142:    def test_basic_tokenizer_lower_strip_accents_true(self):
tests/test_tokenization_bert.py:150:    def test_basic_tokenizer_lower_strip_accents_default(self):
tests/test_tokenization_bert.py:158:    def test_basic_tokenizer_no_lower(self):
tests/test_tokenization_bert.py:165:    def test_basic_tokenizer_no_lower_strip_accents_false(self):
tests/test_tokenization_bert.py:172:    def test_basic_tokenizer_no_lower_strip_accents_true(self):
tests/test_tokenization_bert.py:179:    def test_basic_tokenizer_respects_never_split_tokens(self):
tests/test_tokenization_bert.py:186:    def test_wordpiece_tokenizer(self):
tests/test_tokenization_bert.py:200:    def test_is_whitespace(self):
tests/test_tokenization_bert.py:210:    def test_is_control(self):
tests/test_tokenization_bert.py:218:    def test_is_punctuation(self):
tests/test_tokenization_bert.py:227:    def test_clean_text(self):
tests/test_tokenization_bert.py:228:        tokenizer = self.get_tokenizer()
tests/test_tokenization_bert.py:239:    def test_sequence_builders(self):
tests/test_tokenization_bert.py:251:    def test_offsets_with_special_characters(self):
tests/test_tokenization_mpnet.py:17:import os
tests/test_tokenization_mpnet.py:18:import unittest
tests/test_tokenization_mpnet.py:20:from transformers import MPNetTokenizerFast
tests/test_tokenization_mpnet.py:21:from transformers.models.mpnet.tokenization_mpnet import VOCAB_FILES_NAMES, MPNetTokenizer
tests/test_tokenization_mpnet.py:22:from transformers.testing_utils import require_tokenizers, slow
tests/test_tokenization_mpnet.py:24:from .test_tokenization_common import TokenizerTesterMixin
tests/test_tokenization_mpnet.py:35:    def setUp(self):
tests/test_tokenization_mpnet.py:59:    def get_input_output_texts(self, tokenizer):
tests/test_tokenization_mpnet.py:64:    def test_full_tokenizer(self):
tests/test_tokenization_mpnet.py:72:    def test_sequence_builders(self):
tests/test_tokenization_funnel.py:17:import os
tests/test_tokenization_funnel.py:18:import unittest
tests/test_tokenization_funnel.py:20:from transformers import FunnelTokenizer, FunnelTokenizerFast
tests/test_tokenization_funnel.py:21:from transformers.models.funnel.tokenization_funnel import VOCAB_FILES_NAMES
tests/test_tokenization_funnel.py:22:from transformers.testing_utils import require_tokenizers
tests/test_tokenization_funnel.py:24:from .test_tokenization_common import TokenizerTesterMixin
tests/test_tokenization_funnel.py:35:    def setUp(self):
tests/test_tokenization_funnel.py:57:    def get_tokenizer(self, **kwargs):
tests/test_tokenization_funnel.py:60:    def get_rust_tokenizer(self, **kwargs):
tests/test_tokenization_funnel.py:63:    def get_input_output_texts(self, tokenizer):
tests/test_tokenization_funnel.py:68:    def test_full_tokenizer(self):
tests/test_tokenization_funnel.py:75:    def test_token_type_ids(self):
tests/test_tokenization_funnel.py:76:        tokenizers = self.get_tokenizers(do_lower_case=False)
tests/test_tokenization_layoutlmv2.py:16:import inspect
tests/test_tokenization_layoutlmv2.py:17:import os
tests/test_tokenization_layoutlmv2.py:18:import re
tests/test_tokenization_layoutlmv2.py:19:import shutil
tests/test_tokenization_layoutlmv2.py:20:import tempfile
tests/test_tokenization_layoutlmv2.py:21:import unittest
tests/test_tokenization_layoutlmv2.py:22:from typing import List
tests/test_tokenization_layoutlmv2.py:24:from transformers import AddedToken, LayoutLMv2TokenizerFast, SpecialTokensMixin, is_tf_available, is_torch_available
tests/test_tokenization_layoutlmv2.py:25:from transformers.models.layoutlmv2.tokenization_layoutlmv2 import (
tests/test_tokenization_layoutlmv2.py:34:from transformers.testing_utils import (
tests/test_tokenization_layoutlmv2.py:43:from .test_tokenization_common import (
tests/test_tokenization_layoutlmv2.py:61:    def get_words_and_boxes(self):
tests/test_tokenization_layoutlmv2.py:67:    def get_words_and_boxes_batch(self):
tests/test_tokenization_layoutlmv2.py:76:    def get_question_words_and_boxes(self):
tests/test_tokenization_layoutlmv2.py:83:    def get_question_words_and_boxes_batch(self):
tests/test_tokenization_layoutlmv2.py:93:    def setUp(self):
tests/test_tokenization_layoutlmv2.py:117:    def get_input_output_texts(self, tokenizer):
tests/test_tokenization_layoutlmv2.py:122:    def test_chinese(self):
tests/test_tokenization_layoutlmv2.py:127:    def test_basic_tokenizer_lower(self):
tests/test_tokenization_layoutlmv2.py:135:    def test_basic_tokenizer_lower_strip_accents_false(self):
tests/test_tokenization_layoutlmv2.py:143:    def test_basic_tokenizer_lower_strip_accents_true(self):
tests/test_tokenization_layoutlmv2.py:151:    def test_basic_tokenizer_lower_strip_accents_default(self):
tests/test_tokenization_layoutlmv2.py:159:    def test_basic_tokenizer_no_lower(self):
tests/test_tokenization_layoutlmv2.py:166:    def test_basic_tokenizer_no_lower_strip_accents_false(self):
tests/test_tokenization_layoutlmv2.py:173:    def test_basic_tokenizer_no_lower_strip_accents_true(self):
tests/test_tokenization_layoutlmv2.py:180:    def test_basic_tokenizer_respects_never_split_tokens(self):
tests/test_tokenization_layoutlmv2.py:187:    def test_wordpiece_tokenizer(self):
tests/test_tokenization_layoutlmv2.py:201:    def test_is_whitespace(self):
tests/test_tokenization_layoutlmv2.py:211:    def test_is_control(self):
tests/test_tokenization_layoutlmv2.py:219:    def test_is_punctuation(self):
tests/test_tokenization_layoutlmv2.py:228:    def test_clean_text(self):
tests/test_tokenization_layoutlmv2.py:229:        tokenizer = self.get_tokenizer()
tests/test_tokenization_layoutlmv2.py:235:    def test_sequence_builders(self):
tests/test_tokenization_layoutlmv2.py:251:    def test_offsets_with_special_characters(self):
tests/test_tokenization_layoutlmv2.py:280:    def test_add_special_tokens(self):
tests/test_tokenization_layoutlmv2.py:281:        tokenizers: List[LayoutLMv2Tokenizer] = self.get_tokenizers(do_lower_case=False)
tests/test_tokenization_layoutlmv2.py:297:    def test_add_tokens_tokenizer(self):
tests/test_tokenization_layoutlmv2.py:298:        tokenizers: List[LayoutLMv2Tokenizer] = self.get_tokenizers(do_lower_case=False)
133:            tokenizers_list = [
134-                (
135-                    self.rust_tokenizer_class,
136-                    pretrained_name,
137-                    self.from_pretrained_kwargs if self.from_pretrained_kwargs is not None else {},
--
145:            self.tokenizers_list = tokenizers_list[:1]  # Let's just test the first pretrained vocab for speed
146-        else:
147:            self.tokenizers_list = []
148-        with open(f"{get_tests_dir()}/fixtures/sample_text.txt", encoding="utf-8") as f_data:
149-            self._data = f_data.read().replace("\n\n", "\n").strip()
150-
151-        self.tmpdirname = tempfile.mkdtemp()
--
185:    def get_tokenizers(self, fast=True, **kwargs) -> List[PreTrainedTokenizerBase]:
186-        if fast and self.test_rust_tokenizer and self.test_slow_tokenizer:
187-            return [self.get_tokenizer(**kwargs), self.get_rust_tokenizer(**kwargs)]
188-        elif fast and self.test_rust_tokenizer:
189-            return [self.get_rust_tokenizer(**kwargs)]
--
195:    def get_tokenizer(self, **kwargs) -> PreTrainedTokenizer:
196-        return self.tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)
197-
198:    def get_rust_tokenizer(self, **kwargs) -> PreTrainedTokenizerFast:
199-        return self.rust_tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)
200-
201-    def tokenizer_integration_test_util(
202-        self,
--
2286:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2287-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2288-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2289-                # Check is_fast is set correctly
2290-                self.assertTrue(tokenizer_r.is_fast)
--
2297:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2298-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2299-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2300-
2301-                # Ensure None raise an error
--
2308:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2309-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2310-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2311-
2312-                words = ["Wonderful", "no", "inspiration", "example", "with", "subtoken"]
--
2538:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2539-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2540-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2541-                tokenizer_p = self.tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2542-
--
2579:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2580-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2581-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2582-                tokenizer_p = self.tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2583-
--
2597:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2598-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2599-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2600-                tokenizer_p = self.tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2601-
--
2611:        for tokenizer, pretrained_name, kwargs in self.tokenizers_list:
2612-            with self.subTest(f"{tokenizer.__class__.__name__} ({pretrained_name})"):
2613-                tokenizer_r = self.rust_tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2614-                tokenizer_p = self.tokenizer_class.from_pretrained(pretrained_name, **kwargs)
2615-

    def get_input_output_texts(self, tokenizer):
        input_text = "UNwant\u00E9d,running"
        output_text = "unwanted, running"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        tokens = tokenizer.tokenize("UNwant\u00E9d,running")
        self.assertListEqual(tokens, ["un", "##want", "##ed", ",", "runn", "##ing"])
        self.assertListEqual(tokenizer.convert_tokens_to_ids(tokens), [9, 6, 7, 12, 10, 11])

    @slow
    def test_sequence_builders(self):
        tokenizer = self.tokenizer_class.from_pretrained("microsoft/mpnet-base")

        text = tokenizer.encode("sequence builders", add_special_tokens=False)
        text_2 = tokenizer.encode("multi-sequence build", add_special_tokens=False)

        encoded_sentence = tokenizer.build_inputs_with_special_tokens(text)
        encoded_pair = tokenizer.build_inputs_with_special_tokens(text, text_2)

        assert encoded_sentence == [0] + text + [2]
        assert encoded_pair == [0] + text + [2] + [2] + text_2 + [2]
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'rjieba'
87e6e4fe5 Doc styler v2 (#14950)
27b3031de Mass conversion of documentation from rst to Markdown (#14866)
dc42e770b Easily train a new fast tokenizer from a given one (#12361)
117dba994 fix backend tokenizer args override: key mismatch (#10686)
4a1ab7cb6 [bert-base-german-cased] cp to hardcoded urls (#10353)

~~~

**Result 8**

~~~
exit code 0, 113.6s
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_max_length_equal
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_offsets_mapping
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_offsets_with_special_characters
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_padding
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_padding_different_model_input_name
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_save_pretrained
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_special_tokens_initialization
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_special_tokens_map_equal
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_add_tokens
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_alignement_methods
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_compare_add_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_compare_prepare_for_model
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_create_token_type_ids
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_embeded_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_fast_only_inputs
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_is_fast
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_max_length_equal
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_offsets_mapping
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_offsets_with_special_characters
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_padding
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_padding_different_model_input_name
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_save_pretrained
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_special_tokens_initialization
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_special_tokens_map_equal
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_add_tokens
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_alignement_methods
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_compare_add_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_compare_prepare_for_model
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_create_token_type_ids
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_embeded_special_tokens
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_fast_only_inputs
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_is_fast
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_max_length_equal
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_offsets_mapping
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_offsets_with_special_characters
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_padding
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_padding_different_model_input_name
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_save_pretrained
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_special_tokens_initialization
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_special_tokens_map_equal
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_tokenizer_mismatch_warning
297 failed, 913 passed, 158 skipped, 41 warnings in 91.04s (0:01:31)
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

~~~

**Solver note**

~~~
RoFormer's converter deliberately sets `handle_chinese_chars=False`, so I'll leave its behaviour alone and guard it with a check. I'm writing the tests before touching the source.


~~~

#### 9. bash

~~~
cd /testbed; sed -n 15,75p tests/test_tokenization_common.py; sed -n 190,202p tests/test_tokenization_common.py; tail -20 tests/test_tokenization_funnel.py; sed -n 55,120p tests/test_tokenization_layoutlmv2.py; sed -n 226,236p tests/test_tokenization_layoutlmv2.py; grep -n "Splinter" src/transformers/__init__.py; sed -n 45,66p tests/test_tokenization_bert.py
~~~

**Result 9**

~~~
exit code 0, 0.6s


import inspect
import itertools
import json
import os
import pickle
import re
import shutil
import tempfile
import unittest
from collections import OrderedDict
from itertools import takewhile
from typing import TYPE_CHECKING, Any, Dict, List, Tuple, Union

from huggingface_hub import Repository, delete_repo, login
from requests.exceptions import HTTPError
from transformers import (
    AlbertTokenizer,
    AlbertTokenizerFast,
    AutoTokenizer,
    BertTokenizer,
    BertTokenizerFast,
    PreTrainedTokenizer,
    PreTrainedTokenizerBase,
    PreTrainedTokenizerFast,
    SpecialTokensMixin,
    Trainer,
    TrainingArguments,
    is_tf_available,
    is_tokenizers_available,
    is_torch_available,
)
from transformers.testing_utils import (
    PASS,
    USER,
    get_tests_dir,
    is_pt_tf_cross_test,
    is_staging_test,
    require_tf,
    require_tokenizers,
    require_torch,
    slow,
)
from transformers.tokenization_utils import AddedToken, Trie


if is_torch_available():
    import torch.nn as nn


if TYPE_CHECKING:
    from transformers import PretrainedConfig, PreTrainedModel, TFPreTrainedModel


NON_ENGLISH_TAGS = ["chinese", "dutch", "french", "finnish", "german", "multilingual"]

SMALL_TRAINING_CORPUS = [
    ["This is the first sentence.", "This is the second one."],
    ["This sentence (contains #) over symbols and numbers 12 3.", "But not this one."],
]
        elif self.test_slow_tokenizer:
            return [self.get_tokenizer(**kwargs)]
        else:
            raise ValueError("This tokenizer class has no tokenizer to be tested.")

    def get_tokenizer(self, **kwargs) -> PreTrainedTokenizer:
        return self.tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)

    def get_rust_tokenizer(self, **kwargs) -> PreTrainedTokenizerFast:
        return self.rust_tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)

    def tokenizer_integration_test_util(
        self,
        input_text = "UNwant\u00E9d,running"
        output_text = "unwanted, running"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        tokens = tokenizer.tokenize("UNwant\u00E9d,running")
        self.assertListEqual(tokens, ["un", "##want", "##ed", ",", "runn", "##ing"])
        self.assertListEqual(tokenizer.convert_tokens_to_ids(tokens), [7, 4, 5, 10, 8, 9])

    def test_token_type_ids(self):
        tokenizers = self.get_tokenizers(do_lower_case=False)
        for tokenizer in tokenizers:
            inputs = tokenizer("UNwant\u00E9d,running")
            sentence_len = len(inputs["input_ids"]) - 1
            self.assertListEqual(inputs["token_type_ids"], [2] + [0] * sentence_len)

            inputs = tokenizer("UNwant\u00E9d,running", "UNwant\u00E9d,running")
            self.assertListEqual(inputs["token_type_ids"], [2] + [0] * sentence_len + [1] * sentence_len)
    rust_tokenizer_class = LayoutLMv2TokenizerFast
    test_rust_tokenizer = True
    space_between_special_tokens = True
    from_pretrained_filter = filter_non_english
    test_seq2seq = False

    def get_words_and_boxes(self):
        words = ["a", "weirdly", "test"]
        boxes = [[423, 237, 440, 251], [427, 272, 441, 287], [419, 115, 437, 129]]

        return words, boxes

    def get_words_and_boxes_batch(self):
        words = [["a", "weirdly", "test"], ["hello", "my", "name", "is", "bob"]]
        boxes = [
            [[423, 237, 440, 251], [427, 272, 441, 287], [419, 115, 437, 129]],
            [[961, 885, 992, 912], [256, 38, 330, 58], [256, 38, 330, 58], [336, 42, 353, 57], [34, 42, 66, 69]],
        ]

        return words, boxes

    def get_question_words_and_boxes(self):
        question = "what's his name?"
        words = ["a", "weirdly", "test"]
        boxes = [[423, 237, 440, 251], [427, 272, 441, 287], [419, 115, 437, 129]]

        return question, words, boxes

    def get_question_words_and_boxes_batch(self):
        questions = ["what's his name?", "how is he called?"]
        words = [["a", "weirdly", "test"], ["what", "a", "laif", "gastn"]]
        boxes = [
            [[423, 237, 440, 251], [427, 272, 441, 287], [419, 115, 437, 129]],
            [[256, 38, 330, 58], [256, 38, 330, 58], [336, 42, 353, 57], [34, 42, 66, 69]],
        ]

        return questions, words, boxes

    def setUp(self):
        super().setUp()

        vocab_tokens = [
            "[UNK]",
            "[CLS]",
            "[SEP]",
            "[PAD]",
            "[MASK]",
            "what",
            "s",
            "his",
            "name",
            "?",
            "a",
            "weird",
            "##ly",
            "test",
            "lowest",
        ]
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def get_input_output_texts(self, tokenizer):
        input_text = "UNwant\u00E9d,running"
        output_text = "unwanted, running"
        return input_text, output_text
        self.assertFalse(_is_punctuation(" "))

    def test_clean_text(self):
        tokenizer = self.get_tokenizer()

        # Example taken from the issue https://github.com/huggingface/tokenizers/issues/340
        self.assertListEqual([tokenizer.tokenize(t) for t in ["Hello", "\xad", "hello"]], [["[UNK]"], [], ["[UNK]"]])

    @slow
    def test_sequence_builders(self):
        tokenizer = self.tokenizer_class.from_pretrained("microsoft/layoutlmv2-base-uncased")
274:    "models.splinter": ["SPLINTER_PRETRAINED_CONFIG_ARCHIVE_MAP", "SplinterConfig", "SplinterTokenizer"],
443:    _import_structure["models.splinter"].append("SplinterTokenizerFast")
1286:            "SplinterForQuestionAnswering",
1287:            "SplinterLayer",
1288:            "SplinterModel",
1289:            "SplinterPreTrainedModel",
2352:    from .models.splinter import SPLINTER_PRETRAINED_CONFIG_ARCHIVE_MAP, SplinterConfig, SplinterTokenizer
2503:        from .models.splinter import SplinterTokenizerFast
3193:            SplinterForQuestionAnswering,
3194:            SplinterLayer,
3195:            SplinterModel,
3196:            SplinterPreTrainedModel,
        super().setUp()

        vocab_tokens = [
            "[UNK]",
            "[CLS]",
            "[SEP]",
            "[PAD]",
            "[MASK]",
            "want",
            "##want",
            "##ed",
            "wa",
            "un",
            "runn",
            "##ing",
            ",",
            "low",
            "lowest",
        ]
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

~~~

#### 10. edit

~~~
{
 "path": "tests/test_tokenization_common.py",
 "old": "    def tokenizer_integration_test_util(\n        self,",
 "new": "    def check_change_tokenize_chinese_chars(self):\n        \"\"\"\n        Checks that `tokenize_chinese_chars` is honored by the slow and the fast tokenizer, including when the fast\n        tokenizer is loaded from a `tokenizer.json` saved with another value. Needs a BERT-like `vocab.txt` in\n        `self.tmpdirname`.\n        \"\"\"\n        list_of_commun_chinese_char = [\"的\", \"人\", \"有\"]\n        text_with_chinese_char = \"\".join(list_of_commun_chinese_char)\n        with open(os.path.join(self.tmpdirname, \"vocab.txt\"), \"a\", encoding=\"utf-8\") as vocab_writer:\n            for char in list_of_commun_chinese_char:\n                vocab_writer.write(f\"{char}\\n##{char}\\n\")\n\n        # When it is not activated, only the first Chinese character is not preceded by \"##\".\n        expected_tokens = {True: [\"的\", \"人\", \"有\"], False: [\"的\", \"##人\", \"##有\"]}\n\n        for value, expected in expected_tokens.items():\n            tokenizer_p = self.get_tokenizer(tokenize_chinese_chars=value)\n            self.assertListEqual(tokenizer_p.tokenize(text_with_chinese_char), expected)\n        self.assertListEqual(self.get_tokenizer().tokenize(text_with_chinese_char), expected_tokens[True])\n        self.assertListEqual(self.get_rust_tokenizer().tokenize(text_with_chinese_char), expected_tokens[True])\n\n        for saved_value, new_value in itertools.product([True, False], repeat=2):\n            with self.subTest(saved_value=saved_value, new_value=new_value):\n                with tempfile.TemporaryDirectory() as tmp_dir:\n                    saved = self.get_rust_tokenizer(\n                        tokenize_chinese_chars=saved_value, do_lower_case=False, strip_accents=False\n                    )\n                    saved.save_pretrained(tmp_dir)\n                    self.assertTrue(os.path.isfile(os.path.join(tmp_dir, \"tokenizer.json\")))\n\n                    # Without the argument, the saved value is kept\n                    reloaded = self.rust_tokenizer_class.from_pretrained(tmp_dir)\n                    self.assertListEqual(reloaded.tokenize(text_with_chinese_char), expected_tokens[saved_value])\n\n                    changed = self.rust_tokenizer_class.from_pretrained(tmp_dir, tokenize_chinese_chars=new_value)\n                    ids = changed.convert_tokens_to_ids(expected_tokens[new_value])\n                    self.assertListEqual(changed.tokenize(text_with_chinese_char), expected_tokens[new_value])\n                    self.assertListEqual(changed.convert_ids_to_tokens(ids), expected_tokens[new_value])\n\n                    # The other options of the normalizer are left untouched\n                    self.assertDictEqual(\n                        json.loads(changed.backend_tokenizer.normalizer.__getstate__()),\n                        {\n                            \"type\": \"BertNormalizer\",\n                            \"clean_text\": True,\n                            \"handle_chinese_chars\": new_value,\n                            \"strip_accents\": False,\n                            \"lowercase\": False,\n                        },\n                    )\n\n                    # Directly from the `tokenizer.json` file\n                    tokenizer_file = os.path.join(tmp_dir, \"tokenizer.json\")\n                    from_file = self.rust_tokenizer_class(\n                        tokenizer_file=tokenizer_file, tokenize_chinese_chars=new_value\n                    )\n                    self.assertListEqual(from_file.tokenize(text_with_chinese_char), expected_tokens[new_value])\n\n    def tokenizer_integration_test_util(\n        self,"
}
~~~

**Result 10**

~~~
Edited tests/test_tokenization_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/test_tokenization_bert.py",
 "old": "    def test_offsets_with_special_characters(self):",
 "new": "    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n\n    @slow\n    def test_change_tokenize_chinese_chars_pretrained(self):\n        text = \"的人有\"\n        for tokenizer_class in [self.tokenizer_class, self.rust_tokenizer_class]:\n            tokenizer = tokenizer_class.from_pretrained(\"bert-base-uncased\", tokenize_chinese_chars=False)\n            self.assertListEqual(tokenizer.tokenize(text), [\"的\", \"##人\", \"##有\"])\n\n            tokenizer = tokenizer_class.from_pretrained(\"bert-base-uncased\", tokenize_chinese_chars=True)\n            self.assertListEqual(tokenizer.tokenize(text), [\"的\", \"人\", \"有\"])\n\n    def test_offsets_with_special_characters(self):"
}
~~~

**Result 11**

~~~
Edited tests/test_tokenization_bert.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/test_tokenization_mpnet.py",
 "old": "    @slow\n    def test_sequence_builders(self):",
 "new": "    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n\n    @slow\n    def test_sequence_builders(self):"
}
~~~

**Result 12**

~~~
Edited tests/test_tokenization_mpnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "tests/test_tokenization_layoutlmv2.py",
 "old": "    @slow\n    def test_sequence_builders(self):",
 "new": "    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n\n    @slow\n    def test_sequence_builders(self):"
}
~~~

**Result 13**

~~~
Edited tests/test_tokenization_layoutlmv2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "tests/test_tokenization_funnel.py",
 "old": "    def test_token_type_ids(self):",
 "new": "    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n\n    def test_token_type_ids(self):"
}
~~~

**Result 14**

~~~
Edited tests/test_tokenization_funnel.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "tests/test_tokenization_splinter.py",
 "content": "# coding=utf-8\n# Copyright 2022 The HuggingFace Team. All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\nimport os\nimport shutil\nimport tempfile\nimport unittest\n\nfrom transformers import SplinterTokenizer, SplinterTokenizerFast\nfrom transformers.testing_utils import require_tokenizers\n\nfrom . import test_tokenization_common\n\n\n@require_tokenizers\nclass SplinterTokenizationTest(unittest.TestCase):\n\n    tokenizer_class = SplinterTokenizer\n    rust_tokenizer_class = SplinterTokenizerFast\n\n    get_tokenizer = test_tokenization_common.TokenizerTesterMixin.get_tokenizer\n    get_rust_tokenizer = test_tokenization_common.TokenizerTesterMixin.get_rust_tokenizer\n    check_change_tokenize_chinese_chars = (\n        test_tokenization_common.TokenizerTesterMixin.check_change_tokenize_chinese_chars\n    )\n\n    def setUp(self):\n        self.tmpdirname = tempfile.mkdtemp()\n        vocab_tokens = [\"[UNK]\", \"[CLS]\", \"[SEP]\", \"[PAD]\", \"[MASK]\", \"[QUESTION]\", \".\", \"want\"]\n        with open(os.path.join(self.tmpdirname, \"vocab.txt\"), \"w\", encoding=\"utf-8\") as vocab_writer:\n            vocab_writer.write(\"\".join([x + \"\\n\" for x in vocab_tokens]))\n\n    def tearDown(self):\n        shutil.rmtree(self.tmpdirname)\n\n    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n"
}
~~~

#### 16. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_{bert,mpnet,layoutlmv2,funnel,splinter,distilbert,layoutlm,lxmert,squeezebert,dpr}.py -k chinese_chars 2>&1 | grep -E "^E  |FAILED|passed|failed" | cut -c1-220
~~~

**Result 15**

~~~
Created tests/test_tokenization_splinter.py. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
exit code 0, 34.0s
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E       TypeError: transformers.tokenization_utils_fast.PreTrainedTokenizerFast.__init__() got multiple values for keyword argument 'additional_special_tokens'
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
E   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
E
E   First differing element 1:
E   '人'
E   '##人'
E
E   - ['的', '人', '有']
E   + ['的', '##人', '##有']
E   ?        ++     ++
FAILED tests/test_tokenization_bert.py::BertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_mpnet.py::MPNetTokenizerTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_layoutlmv2.py::LayoutLMv2TokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_funnel.py::FunnelTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_splinter.py::SplinterTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_distilbert.py::BertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_distilbert.py::DistilBertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_squeezebert.py::BertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_squeezebert.py::SqueezeBertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_dpr.py::BertTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_dpr.py::DPRContextEncoderTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_dpr.py::DPRQuestionEncoderTokenizationTest::test_change_tokenize_chinese_chars
FAILED tests/test_tokenization_dpr.py::DPRReaderTokenizationTest::test_change_tokenize_chinese_chars
13 failed, 9 skipped, 1215 deselected, 2 warnings in 7.13s

~~~

**Solver note**

~~~
The tests fail for the reported reason, except Splinter, where the saved-tokenizer path hits a separate duplicate-token crash, so I'm testing it via tokenizer_file instead. Applying the fix next.


~~~

#### 17. edit

~~~
{
 "path": "src/transformers/models/bert/tokenization_bert_fast.py",
 "old": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n",
 "new": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n            or pre_tok_state.get(\"handle_chinese_chars\", tokenize_chinese_chars) != tokenize_chinese_chars\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n            pre_tok_state[\"handle_chinese_chars\"] = tokenize_chinese_chars\n"
}
~~~

**Result 17**

~~~
Edited src/transformers/models/bert/tokenization_bert_fast.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/mpnet/tokenization_mpnet_fast.py",
 "old": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n",
 "new": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n            or pre_tok_state.get(\"handle_chinese_chars\", tokenize_chinese_chars) != tokenize_chinese_chars\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n            pre_tok_state[\"handle_chinese_chars\"] = tokenize_chinese_chars\n"
}
~~~

**Result 18**

~~~
Edited src/transformers/models/mpnet/tokenization_mpnet_fast.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py",
 "old": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n",
 "new": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n            or pre_tok_state.get(\"handle_chinese_chars\", tokenize_chinese_chars) != tokenize_chinese_chars\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n            pre_tok_state[\"handle_chinese_chars\"] = tokenize_chinese_chars\n"
}
~~~

**Result 19**

~~~
Edited src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/models/splinter/tokenization_splinter_fast.py",
 "old": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n",
 "new": "            or pre_tok_state.get(\"strip_accents\", strip_accents) != strip_accents\n            or pre_tok_state.get(\"handle_chinese_chars\", tokenize_chinese_chars) != tokenize_chinese_chars\n        ):\n            pre_tok_class = getattr(normalizers, pre_tok_state.pop(\"type\"))\n            pre_tok_state[\"lowercase\"] = do_lower_case\n            pre_tok_state[\"strip_accents\"] = strip_accents\n            pre_tok_state[\"handle_chinese_chars\"] = tokenize_chinese_chars\n"
}
~~~

**Result 20**

~~~
Edited src/transformers/models/splinter/tokenization_splinter_fast.py (1 replacement(s)).
~~~

#### 21. create

~~~
{
 "path": "tests/test_tokenization_splinter.py",
 "content": "# coding=utf-8\n# Copyright 2022 The HuggingFace Team. All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\nimport itertools\nimport os\nimport tempfile\nimport unittest\n\nfrom transformers import SplinterTokenizer, SplinterTokenizerFast\nfrom transformers.testing_utils import require_tokenizers\n\n\n@require_tokenizers\nclass SplinterTokenizationTest(unittest.TestCase):\n    def test_change_tokenize_chinese_chars(self):\n        text = \"的人有\"\n        expected_tokens = {True: [\"的\", \"人\", \"有\"], False: [\"的\", \"##人\", \"##有\"]}\n        vocab_tokens = [\"[UNK]\", \"[CLS]\", \"[SEP]\", \"[PAD]\", \"[MASK]\", \"[QUESTION]\", \".\"]\n        vocab_tokens += [\"的\", \"人\", \"有\", \"##的\", \"##人\", \"##有\"]\n\n        for saved_value, new_value in itertools.product([True, False], repeat=2):\n            with self.subTest(saved_value=saved_value, new_value=new_value):\n                with tempfile.TemporaryDirectory() as tmp_dir:\n                    vocab_file = os.path.join(tmp_dir, \"vocab.txt\")\n                    with open(vocab_file, \"w\", encoding=\"utf-8\") as vocab_writer:\n                        vocab_writer.write(\"\".join([x + \"\\n\" for x in vocab_tokens]))\n\n                    slow = SplinterTokenizer(vocab_file, tokenize_chinese_chars=new_value)\n                    self.assertListEqual(slow.tokenize(text), expected_tokens[new_value])\n\n                    tokenizer_file = os.path.join(tmp_dir, \"tokenizer.json\")\n                    saved = SplinterTokenizerFast(vocab_file, tokenize_chinese_chars=saved_value)\n                    saved.backend_tokenizer.save(tokenizer_file)\n                    fast = SplinterTokenizerFast(tokenizer_file=tokenizer_file, tokenize_chinese_chars=new_value)\n                    self.assertListEqual(fast.tokenize(text), expected_tokens[new_value])\n"
}
~~~

**Result 21**

~~~
tests/test_tokenization_splinter.py already exists. Use edit.
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_tokenization_{bert,mpnet,layoutlmv2,funnel,splinter,distilbert,layoutlm,lxmert,squeezebert,dpr}.py -k chinese_chars 2>&1 | grep -E \"^E  |FAILED|passed|failed\" | cut -c1-220\npython -m pytest -q tests/test_tokenization_{bert,roformer,mpnet,layoutlmv2,funnel,fast,distilbert,layoutlm,lxmert,squeezebert,dpr,splinter}.py 2>&1 | grep -E \"^FAILED|passed\" | cut -c1-220 >/tmp/new.txt; tail -1 /tmp/new.txt\ngit stash -q; python -m pytest -q tests/test_tokenization_{bert,roformer,mpnet,layoutlmv2,funnel,fast,distilbert,layoutlm,lxmert,squeezebert,dpr}.py 2>&1 | grep -E \"^FAILED|passed\" | cut -c1-220 >/tmp/base.txt; git stash pop -q; diff /tmp/base.txt /tmp/new.txt; git status --short; python utils/check_copies.py; python -m black --check src/transformers/models/{bert,mpnet,layoutlmv2,splinter}",
 "timeout_s": 1800
}
~~~

**Result 22**

~~~
exit code 1, 227.7s
E       TypeError: transformers.tokenization_utils_fast.PreTrainedTokenizerFast.__init__() got multiple values for keyword argument 'additional_special_tokens'
FAILED tests/test_tokenization_splinter.py::SplinterTokenizationTest::test_change_tokenize_chinese_chars
1 failed, 12 passed, 9 skipped, 1215 deselected, 2 warnings in 4.09s
298 failed, 925 passed, 167 skipped, 41 warnings in 64.69s (0:01:04)
888c888,889
< 297 failed, 913 passed, 158 skipped, 41 warnings in 94.81s (0:01:34)
---
> FAILED tests/test_tokenization_splinter.py::SplinterTokenizationTest::test_change_tokenize_chinese_chars
> 298 failed, 925 passed, 167 skipped, 41 warnings in 64.69s (0:01:04)
 M src/transformers/models/bert/tokenization_bert_fast.py
 M src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py
 M src/transformers/models/mpnet/tokenization_mpnet_fast.py
 M src/transformers/models/splinter/tokenization_splinter_fast.py
 M tests/test_tokenization_bert.py
 M tests/test_tokenization_common.py
 M tests/test_tokenization_funnel.py
 M tests/test_tokenization_layoutlmv2.py
 M tests/test_tokenization_mpnet.py
?? tests/test_tokenization_splinter.py
Traceback (most recent call last):
  File "/usr/local/lib/python3.10/runpy.py", line 196, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "/usr/local/lib/python3.10/runpy.py", line 86, in _run_code
    exec(code, run_globals)
  File "/usr/local/lib/python3.10/site-packages/black/__main__.py", line 3, in <module>
    patched_main()
  File "/usr/local/lib/python3.10/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.10/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.10/site-packages/click/__init__.py)

~~~

**Assistant**

~~~
Everything passes except Splinter, because its test rewrite wasn't applied (the file already existed). I'll redo it with edits.
~~~

#### 23. edit

~~~
{
 "path": "tests/test_tokenization_splinter.py",
 "old": "import os\nimport shutil\nimport tempfile\nimport unittest\n\nfrom transformers import SplinterTokenizer, SplinterTokenizerFast\nfrom transformers.testing_utils import require_tokenizers\n\nfrom . import test_tokenization_common\n\n\n@require_tokenizers\nclass SplinterTokenizationTest(unittest.TestCase):\n\n    tokenizer_class = SplinterTokenizer\n    rust_tokenizer_class = SplinterTokenizerFast\n\n    get_tokenizer = test_tokenization_common.TokenizerTesterMixin.get_tokenizer\n    get_rust_tokenizer = test_tokenization_common.TokenizerTesterMixin.get_rust_tokenizer\n    check_change_tokenize_chinese_chars = (\n        test_tokenization_common.TokenizerTesterMixin.check_change_tokenize_chinese_chars\n    )\n\n    def setUp(self):\n        self.tmpdirname = tempfile.mkdtemp()\n        vocab_tokens = [\"[UNK]\", \"[CLS]\", \"[SEP]\", \"[PAD]\", \"[MASK]\", \"[QUESTION]\", \".\", \"want\"]\n        with open(os.path.join(self.tmpdirname, \"vocab.txt\"), \"w\", encoding=\"utf-8\") as vocab_writer:\n            vocab_writer.write(\"\".join([x + \"\\n\" for x in vocab_tokens]))\n\n    def tearDown(self):\n        shutil.rmtree(self.tmpdirname)\n\n    def test_change_tokenize_chinese_chars(self):\n        self.check_change_tokenize_chinese_chars()\n",
 "new": "import itertools\nimport os\nimport tempfile\nimport unittest\n\nfrom transformers import SplinterTokenizer, SplinterTokenizerFast\nfrom transformers.testing_utils import require_tokenizers\n\n\n@require_tokenizers\nclass SplinterTokenizationTest(unittest.TestCase):\n    def test_change_tokenize_chinese_chars(self):\n        text = \"的人有\"\n        expected_tokens = {True: [\"的\", \"人\", \"有\"], False: [\"的\", \"##人\", \"##有\"]}\n        vocab_tokens = [\"[UNK]\", \"[CLS]\", \"[SEP]\", \"[PAD]\", \"[MASK]\", \"[QUESTION]\", \".\"]\n        vocab_tokens += [\"的\", \"人\", \"有\", \"##的\", \"##人\", \"##有\"]\n\n        for saved_value, new_value in itertools.product([True, False], repeat=2):\n            with self.subTest(saved_value=saved_value, new_value=new_value):\n                with tempfile.TemporaryDirectory() as tmp_dir:\n                    vocab_file = os.path.join(tmp_dir, \"vocab.txt\")\n                    with open(vocab_file, \"w\", encoding=\"utf-8\") as vocab_writer:\n                        vocab_writer.write(\"\".join([x + \"\\n\" for x in vocab_tokens]))\n\n                    slow = SplinterTokenizer(vocab_file, tokenize_chinese_chars=new_value)\n                    self.assertListEqual(slow.tokenize(text), expected_tokens[new_value])\n\n                    tokenizer_file = os.path.join(tmp_dir, \"tokenizer.json\")\n                    saved = SplinterTokenizerFast(vocab_file, tokenize_chinese_chars=saved_value)\n                    saved.backend_tokenizer.save(tokenizer_file)\n                    fast = SplinterTokenizerFast(tokenizer_file=tokenizer_file, tokenize_chinese_chars=new_value)\n                    self.assertListEqual(fast.tokenize(text), expected_tokens[new_value])\n"
}
~~~

**Result 23**

~~~
Edited tests/test_tokenization_splinter.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
cd /testbed; T="tests/test_tokenization_splinter.py"; python -m pytest -q $T 2>&1 | grep -E "^E  |passed|failed"; git stash push -q src/transformers/models/splinter; python -m pytest -q $T 2>&1 | grep -E "^E  .*Error|passed|failed"; git stash pop -q; git diff src
~~~

**Result 24**

~~~
exit code 0, 25.9s
1 passed, 2 warnings in 1.03s
E                   AssertionError: Lists differ: ['的', '人', '有'] != ['的', '##人', '##有']
1 failed, 2 warnings in 1.22s
diff --git a/src/transformers/models/bert/tokenization_bert_fast.py b/src/transformers/models/bert/tokenization_bert_fast.py
index 4fd53be98..50094d5de 100644
--- a/src/transformers/models/bert/tokenization_bert_fast.py
+++ b/src/transformers/models/bert/tokenization_bert_fast.py
@@ -192,10 +192,12 @@ class BertTokenizerFast(PreTrainedTokenizerFast):
         if (
             pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
             or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
+            or pre_tok_state.get("handle_chinese_chars", tokenize_chinese_chars) != tokenize_chinese_chars
         ):
             pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
             pre_tok_state["lowercase"] = do_lower_case
             pre_tok_state["strip_accents"] = strip_accents
+            pre_tok_state["handle_chinese_chars"] = tokenize_chinese_chars
             self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

         self.do_lower_case = do_lower_case
diff --git a/src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py b/src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py
index 0292f1a58..9627817ab 100644
--- a/src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py
+++ b/src/transformers/models/layoutlmv2/tokenization_layoutlmv2_fast.py
@@ -153,10 +153,12 @@ class LayoutLMv2TokenizerFast(PreTrainedTokenizerFast):
         if (
             pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
             or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
+            or pre_tok_state.get("handle_chinese_chars", tokenize_chinese_chars) != tokenize_chinese_chars
         ):
             pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
             pre_tok_state["lowercase"] = do_lower_case
             pre_tok_state["strip_accents"] = strip_accents
+            pre_tok_state["handle_chinese_chars"] = tokenize_chinese_chars
             self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

         self.do_lower_case = do_lower_case
diff --git a/src/transformers/models/mpnet/tokenization_mpnet_fast.py b/src/transformers/models/mpnet/tokenization_mpnet_fast.py
index c913f8568..15d094e28 100644
--- a/src/transformers/models/mpnet/tokenization_mpnet_fast.py
+++ b/src/transformers/models/mpnet/tokenization_mpnet_fast.py
@@ -146,10 +146,12 @@ class MPNetTokenizerFast(PreTrainedTokenizerFast):
         if (
             pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
             or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
+            or pre_tok_state.get("handle_chinese_chars", tokenize_chinese_chars) != tokenize_chinese_chars
         ):
             pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
             pre_tok_state["lowercase"] = do_lower_case
             pre_tok_state["strip_accents"] = strip_accents
+            pre_tok_state["handle_chinese_chars"] = tokenize_chinese_chars
             self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

         self.do_lower_case = do_lower_case
diff --git a/src/transformers/models/splinter/tokenization_splinter_fast.py b/src/transformers/models/splinter/tokenization_splinter_fast.py
index 103ead72a..97760f8c2 100644
--- a/src/transformers/models/splinter/tokenization_splinter_fast.py
+++ b/src/transformers/models/splinter/tokenization_splinter_fast.py
@@ -134,10 +134,12 @@ class SplinterTokenizerFast(PreTrainedTokenizerFast):
         if (
             pre_tok_state.get("lowercase", do_lower_case) != do_lower_case
             or pre_tok_state.get("strip_accents", strip_accents) != strip_accents
+            or pre_tok_state.get("handle_chinese_chars", tokenize_chinese_chars) != tokenize_chinese_chars
         ):
             pre_tok_class = getattr(normalizers, pre_tok_state.pop("type"))
             pre_tok_state["lowercase"] = do_lower_case
             pre_tok_state["strip_accents"] = strip_accents
+            pre_tok_state["handle_chinese_chars"] = tokenize_chinese_chars
             self.backend_tokenizer.normalizer = pre_tok_class(**pre_tok_state)

         self.do_lower_case = do_lower_case

~~~

**Assistant**

~~~
The fast BERT tokenizer now respects `tokenize_chinese_chars`: with `False`, `的人有` tokenizes to `['的', '##人', '##有']`, the same as the slow one.

**Cause:** when a fast tokenizer loads from an existing `tokenizer.json`, the constructor updates the saved text-normalization settings to match its arguments. It did this for `do_lower_case` and `strip_accents` but not for `tokenize_chinese_chars`, so the saved value always won.

**Fix:** the constructor now updates that setting too. I made the same change in the MPNet, LayoutLMv2 and Splinter fast tokenizers, which had a copy of the same code. Tokenizers built on `BertTokenizerFast` (DistilBERT, ELECTRA, Funnel, DPR and others) get it automatically.

**Tests:** I added tests for changing the setting on a saved tokenizer, keeping the saved value when no argument is given, and leaving the other settings alone. They failed before the fix and pass now. The existing tokenizer tests give the same results as before; 297 of them fail with or without the change, and those I looked at need the Hugging Face Hub, which isn't reachable here. For the same reason I tested the issue's example with a small local vocabulary, not the real `bert-base-uncased`. I added a slow test for the real model, but it hasn't been run.

**Left unchanged:**
- **RoFormer:** it has the same code, but turns this setting off on purpose because jieba splits the Chinese text. Applying the fix there would break its default behaviour.
- **Splinter:** calling `from_pretrained` on a saved `SplinterTokenizerFast` already crashes with a duplicate `additional_special_tokens` error. That is a separate bug, so I tested Splinter by loading `tokenizer.json` directly.
- **`clean_text`:** `BertTokenizerFast` documents this option, but its constructor doesn't apply it either.
~~~

Session completed.
