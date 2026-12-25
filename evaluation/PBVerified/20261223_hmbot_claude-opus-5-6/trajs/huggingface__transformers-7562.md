# huggingface__transformers-7562

Local evaluation result: unresolved.

Submitted patch SHA-256: `288c125db633d0f228b8539b62b0e3c89aa4b7e75fc0fb539fbfad2832d7552e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short && grep -rn -il longformer --include=* . | grep -v '^./.git/' | head -50; grep -n "attentions\|ModelOutput\|^class\|def " src/transformers/modeling_longformer.py
~~~

#### 2. bash

~~~
cd /testbed && grep -n "attentions\|ModelOutput\|^class\|def " src/transformers/modeling_tf_longformer.py; grep -n "attentions\|def " tests/test_modeling_longformer.py tests/test_modeling_tf_longformer.py
~~~

#### 3. bash

~~~
cd /testbed && sed -n 15,760p src/transformers/modeling_longformer.py
~~~

**Result 1**

~~~
exit code 0, 5.3s
52f44dd6 change TokenClassificationTask class methods to static methods (#7902)
77c8f6c6 Corrected typo in readme (#8320)
226b9deb Update PULL_REQUEST_TEMPLATE.md
./patrickvonplaten/longformer-random-tiny/tf_model.h5
./patrickvonplaten/longformer-random-tiny/config.json
./allenai/longformer-base-4096/pytorch_model.bin
./allenai/longformer-base-4096/rust_model.ot
./allenai/longformer-base-4096/README.md
./allenai/longformer-base-4096/tf_model.h5
./allenai/longformer-base-4096/config.json
./src/transformers/utils/dummy_pt_objects.py
./src/transformers/utils/dummy_tf_objects.py
./src/transformers/utils/dummy_tokenizers_objects.py
./src/transformers/configuration_longformer.py
./src/transformers/modeling_tf_auto.py
./src/transformers/modeling_tf_longformer.py
./src/transformers/tokenization_longformer.py
./src/transformers/__init__.py
./src/transformers/tokenization_auto.py
./src/transformers/modeling_auto.py
./src/transformers/tokenization_longformer_fast.py
./src/transformers/data/processors/squad.py
./src/transformers/configuration_auto.py
./src/transformers/convert_longformer_original_pytorch_lightning_to_pytorch.py
./src/transformers/convert_slow_tokenizer.py
./src/transformers/modeling_longformer.py
./src/transformers.egg-info/SOURCES.txt
./src/transformers.egg-info/PKG-INFO
./README.md
./.github/ISSUE_TEMPLATE/bug-report.md
./.github/PULL_REQUEST_TEMPLATE.md
./docs/source/model_summary.rst
./docs/source/model_doc/longformer.rst
./docs/source/index.rst
./docs/source/pretrained_models.rst
./tests/test_modeling_longformer.py
./tests/test_modeling_tf_longformer.py
./notebooks/README.md
./notebooks/05-benchmark.ipynb
./examples/question-answering/run_squad.py
./model_cards/patrickvonplaten/roberta2roberta-share-cnn_dailymail-fp16/README.md
./model_cards/patrickvonplaten/roberta2roberta-cnn_dailymail-fp16/README.md
./model_cards/patrickvonplaten/longformer2roberta-cnn_dailymail-fp16/README.md
./model_cards/mrm8488/longformer-base-4096-finetuned-squadv2/README.md
./model_cards/valhalla/longformer-base-4096-finetuned-squadv1/README.md
./model_cards/allenai/longformer-base-4096/README.md
./model_cards/allenai/longformer-base-4096-extra.pos.embd.only/README.md
34:    BaseModelOutput,
35:    BaseModelOutputWithPooling,
37:    MultipleChoiceModelOutput,
38:    QuestionAnsweringModelOutput,
66:def _get_question_end_index(input_ids, sep_token_id):
81:def _compute_global_attention_mask(input_ids, sep_token_id, before_sep_token=True):
102:def create_position_ids_from_input_ids(input_ids, padding_idx):
118:class LongformerEmbeddings(nn.Module):
124:    def __init__(self, config):
144:    def forward(self, input_ids=None, token_type_ids=None, position_ids=None, inputs_embeds=None):
176:    def create_position_ids_from_inputs_embeds(self, inputs_embeds):
194:class LongformerSelfAttention(nn.Module):
195:    def __init__(self, config, layer_id):
228:    def forward(
232:        output_attentions=False,
379:        if output_attentions:
394:        outputs = (attn_output, attn_probs) if output_attentions else (attn_output,)
398:    def _pad_and_transpose_last_two_dims(hidden_states_padded, padding):
409:    def _pad_and_diagonalize(chunked_hidden_states):
442:    def _chunk(hidden_states, window_overlap):
462:    def _mask_invalid_locations(input_tensor, affected_seq_len) -> torch.Tensor:
473:    def _sliding_chunks_query_key_matmul(self, query: torch.Tensor, key: torch.Tensor, window_overlap: int):
514:        # copy parts from diagonal_chunked_attention_scores into the combined matrix of attentions
539:    def _sliding_chunks_matmul_attn_probs_value(
581:    def _get_global_attn_indices(is_index_global_attn):
609:    def _concat_with_global_key_attn_probs(
636:    def _compute_attn_output_with_global_indices(
672:    def _compute_global_attn_output_from_hidden(
757:class LongformerSelfOutput(nn.Module):
758:    def __init__(self, config):
764:    def forward(self, hidden_states, input_tensor):
771:class LongformerAttention(nn.Module):
772:    def __init__(self, config, layer_id=0):
778:    def prune_heads(self, heads):
796:    def forward(
800:        output_attentions=False,
805:            output_attentions,
808:        outputs = (attn_output,) + self_outputs[1:]  # add attentions if we output them
813:class LongformerIntermediate(nn.Module):
814:    def __init__(self, config):
822:    def forward(self, hidden_states):
829:class LongformerOutput(nn.Module):
830:    def __init__(self, config):
836:    def forward(self, hidden_states, input_tensor):
843:class LongformerLayer(nn.Module):
844:    def __init__(self, config, layer_id=0):
852:    def forward(
856:        output_attentions=False,
861:            output_attentions=output_attentions,
864:        outputs = self_attn_outputs[1:]  # add self attentions if we output attention weights
872:    def ff_chunk(self, attn_output):
878:class LongformerEncoder(nn.Module):
879:    def __init__(self, config):
884:    def forward(
888:        output_attentions=False,
893:        all_attentions = () if output_attentions else None
900:                def create_custom_forward(module):
901:                    def custom_forward(*inputs):
902:                        return module(*inputs, output_attentions)
915:                    output_attentions,
919:            if output_attentions:
920:                all_attentions = all_attentions + (layer_outputs[1],)
927:            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)
928:        return BaseModelOutput(
929:            last_hidden_state=hidden_states, hidden_states=all_hidden_states, attentions=all_attentions
934:class LongformerPooler(nn.Module):
935:    def __init__(self, config):
940:    def forward(self, hidden_states):
950:class LongformerLMHead(nn.Module):
953:    def __init__(self, config):
964:    def forward(self, features, **kwargs):
975:class LongformerPreTrainedModel(PreTrainedModel):
985:    def _init_weights(self, module):
1060:        output_attentions (:obj:`bool`, `optional`):
1061:            Whether or not to return the attentions tensors of all attention layers. See ``attentions`` under returned
1067:            Whether or not to return a :class:`~transformers.file_utils.ModelOutput` instead of a plain tuple.
1075:class LongformerModel(LongformerPreTrainedModel):
1091:    def __init__(self, config, add_pooling_layer=True):
1111:    def get_input_embeddings(self):
1114:    def set_input_embeddings(self, value):
1117:    def _prune_heads(self, heads_to_prune):
1125:    def _pad_to_window_size(
1172:    def _merge_to_attention_mask(self, attention_mask: torch.Tensor, global_attention_mask: torch.Tensor):
1185:    @replace_return_docstrings(output_type=BaseModelOutputWithPooling, config_class=_CONFIG_FOR_DOC)
1186:    def forward(
1194:        output_attentions=None,
1226:        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
1272:            output_attentions=output_attentions,
1287:        return BaseModelOutputWithPooling(
1291:            attentions=encoder_outputs.attentions,
1296:class LongformerForMaskedLM(LongformerPreTrainedModel):
1300:    def __init__(self, config):
1308:    def get_output_embeddings(self):
1313:    def forward(
1322:        output_attentions=None,
1371:            output_attentions=output_attentions,
1391:            attentions=outputs.attentions,
1402:class LongformerForSequenceClassification(LongformerPreTrainedModel):
1406:    def __init__(self, config):
1422:    def forward(
1431:        output_attentions=None,
1456:            output_attentions=output_attentions,
1481:            attentions=outputs.attentions,
1485:class LongformerClassificationHead(nn.Module):
1488:    def __init__(self, config):
1494:    def forward(self, hidden_states, **kwargs):
1511:class LongformerForQuestionAnswering(LongformerPreTrainedModel):
1515:    def __init__(self, config):
1525:    @replace_return_docstrings(output_type=QuestionAnsweringModelOutput, config_class=_CONFIG_FOR_DOC)
1526:    def forward(
1536:        output_attentions=None,
1595:            output_attentions=output_attentions,
1628:        return QuestionAnsweringModelOutput(
1633:            attentions=outputs.attentions,
1644:class LongformerForTokenClassification(LongformerPreTrainedModel):
1648:    def __init__(self, config):
1665:    def forward(
1674:        output_attentions=None,
1692:            output_attentions=output_attentions,
1724:            attentions=outputs.attentions,
1735:class LongformerForMultipleChoice(LongformerPreTrainedModel):
1736:    def __init__(self, config):
1751:        output_type=MultipleChoiceModelOutput,
1754:    def forward(
1763:        output_attentions=None,
1810:            output_attentions=output_attentions,
1829:        return MultipleChoiceModelOutput(
1833:            attentions=outputs.attentions,

~~~

**Result 2**

~~~
exit code 0, 0.2s
24:    TFBaseModelOutput,
25:    TFBaseModelOutputWithPooling,
27:    TFQuestionAnsweringModelOutput,
56:def _compute_global_attention_mask(input_ids_shape, sep_token_indices, before_sep_token=True):
87:class TFLongformerLMHead(tf.keras.layers.Layer):
90:    def __init__(self, config, input_embeddings, **kwargs):
104:    def build(self, input_shape):
109:    def call(self, features):
121:class TFLongformerEmbeddings(tf.keras.layers.Layer):
126:    def __init__(self, config, **kwargs):
151:    def build(self, input_shape):
164:    def create_position_ids_from_input_ids(self, x):
179:    def create_position_ids_from_inputs_embeds(self, inputs_embeds):
193:    def call(
227:    def _embedding(self, input_ids, position_ids, token_type_ids, inputs_embeds, training=False):
262:    def _linear(self, inputs):
281:class TFLongformerIntermediate(tf.keras.layers.Layer):
282:    def __init__(self, config, **kwargs):
294:    def call(self, hidden_states):
302:class TFLongformerOutput(tf.keras.layers.Layer):
303:    def __init__(self, config, **kwargs):
312:    def call(self, hidden_states, input_tensor, training=False):
321:class TFLongformerPooler(tf.keras.layers.Layer):
322:    def __init__(self, config, **kwargs):
332:    def call(self, hidden_states):
342:class TFLongformerSelfOutput(tf.keras.layers.Layer):
343:    def __init__(self, config, **kwargs):
352:    def call(self, hidden_states, input_tensor, training=False):
360:class TFLongformerSelfAttention(tf.keras.layers.Layer):
361:    def __init__(self, config, layer_id, **kwargs):
419:    def call(
441:            output_attentions,
580:    def _get_global_attn_probs(attn_probs, max_num_global_attn_indices):
591:    def _sliding_chunks_query_key_matmul(self, query, key, window_overlap):
636:        # copy parts from diagonal_chunked_attention_scores into the combined matrix of attentions
703:    def _mask_invalid_locations(input_tensor, window_overlap):
732:    def _sliding_chunks_matmul_attn_probs_value(self, attn_probs, value, window_overlap):
808:    def _pad_and_transpose_last_two_dims(hidden_states_padded, paddings):
819:    def _pad_and_diagonalize(chunked_hidden_states):
855:    def _chunk(hidden_states, window_overlap):
882:    def _get_global_attn_indices(is_index_global_attn):
911:    def _concat_with_global_key_attn_probs(
964:    def _compute_attn_output_with_global_indices(
1005:    def _compute_global_attn_output_from_hidden(
1109:    def reshape_and_transpose(self, vector, batch_size):
1119:class TFLongformerAttention(tf.keras.layers.Layer):
1120:    def __init__(self, config, layer_id=0, **kwargs):
1126:    def prune_heads(self, heads):
1129:    def call(self, inputs, training=False):
1136:            output_attentions,
1140:            [hidden_states, attention_mask, is_index_masked, is_index_global_attn, is_global_attn, output_attentions],
1149:class TFLongformerLayer(tf.keras.layers.Layer):
1150:    def __init__(self, config, layer_id=0, **kwargs):
1157:    def call(self, inputs, training=False):
1164:            output_attentions,
1168:            [hidden_states, attention_mask, is_index_masked, is_index_global_attn, is_global_attn, output_attentions],
1174:        outputs = (layer_output,) + attention_outputs[1:]  # add attentions if we output them
1179:class TFLongformerEncoder(tf.keras.layers.Layer):
1180:    def __init__(self, config, **kwargs):
1184:        self.output_attentions = config.output_attentions
1189:    def call(
1198:        output_attentions=None,
1204:        all_attentions = () if output_attentions else None
1218:                    output_attentions,
1224:            if output_attentions:
1225:                all_attentions = all_attentions + (tf.transpose(layer_outputs[1], (0, 2, 1, 3)),)
1233:            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)
1235:        return TFBaseModelOutput(
1238:            attentions=all_attentions,
1243:class TFLongformerMainLayer(tf.keras.layers.Layer):
1246:    def __init__(self, config, **kwargs):
1261:        self.output_attentions = config.output_attentions
1270:    def get_input_embeddings(self):
1273:    def set_input_embeddings(self, value):
1277:    def _prune_heads(self, heads_to_prune):
1284:    def call(
1292:        output_attentions=None,
1304:            output_attentions = inputs[6] if len(inputs) > 6 else output_attentions
1315:            output_attentions = inputs.get("output_attentions", output_attentions)
1322:        output_attentions = output_attentions if output_attentions is not None else self.output_attentions
1386:            output_attentions=output_attentions,
1405:        return TFBaseModelOutputWithPooling(
1409:            attentions=encoder_outputs.attentions,
1412:    def _pad_to_window_size(
1469:    def _merge_to_attention_mask(attention_mask: tf.Tensor, global_attention_mask: tf.Tensor):
1483:class TFLongformerPreTrainedModel(TFPreTrainedModel):
1493:    def dummy_inputs(self):
1587:        output_attentions (:obj:`bool`, `optional`):
1588:            Whether or not to return the attentions tensors of all attention layers. See ``attentions`` under returned
1594:            Whether or not to return a :class:`~transformers.file_utils.ModelOutput` instead of a plain tuple.
1605:class TFLongformerModel(TFLongformerPreTrainedModel):
1622:    def __init__(self, config, *inputs, **kwargs):
1628:    def call(self, inputs, **kwargs):
1638:class TFLongformerForMaskedLM(TFLongformerPreTrainedModel, TFMaskedLanguageModelingLoss):
1642:    def __init__(self, config, *inputs, **kwargs):
1648:    def get_output_embeddings(self):
1658:    def call(
1666:        output_attentions=None,
1695:            output_attentions=output_attentions,
1713:            attentions=outputs.attentions,
1724:class TFLongformerForQuestionAnswering(TFLongformerPreTrainedModel, TFQuestionAnsweringLoss):
1728:    def __init__(self, config, *inputs, **kwargs):
1743:        output_type=TFQuestionAnsweringModelOutput,
1746:    def call(
1754:        output_attentions=None,
1811:            output_attentions=output_attentions,
1833:        return TFQuestionAnsweringModelOutput(
1838:            attentions=outputs.attentions,
tests/test_modeling_longformer.py:42:    def __init__(
tests/test_modeling_longformer.py:82:    def prepare_config_and_inputs(self):
tests/test_modeling_longformer.py:119:    def create_and_check_attention_mask_determinism(
tests/test_modeling_longformer.py:131:    def create_and_check_longformer_model(
tests/test_modeling_longformer.py:143:    def create_and_check_longformer_model_with_global_attention_mask(
tests/test_modeling_longformer.py:165:    def create_and_check_longformer_for_masked_lm(
tests/test_modeling_longformer.py:174:    def create_and_check_longformer_for_question_answering(
tests/test_modeling_longformer.py:191:    def create_and_check_longformer_for_sequence_classification(
tests/test_modeling_longformer.py:201:    def create_and_check_longformer_for_token_classification(
tests/test_modeling_longformer.py:211:    def create_and_check_longformer_for_multiple_choice(
tests/test_modeling_longformer.py:231:    def prepare_config_and_inputs_for_common(self):
tests/test_modeling_longformer.py:251:    def prepare_config_and_inputs_for_question_answering(self):
tests/test_modeling_longformer.py:291:    def setUp(self):
tests/test_modeling_longformer.py:295:    def test_config(self):
tests/test_modeling_longformer.py:298:    def test_longformer_model(self):
tests/test_modeling_longformer.py:302:    def test_longformer_model_attention_mask_determinism(self):
tests/test_modeling_longformer.py:306:    def test_longformer_model_global_attention_mask(self):
tests/test_modeling_longformer.py:310:    def test_longformer_for_masked_lm(self):
tests/test_modeling_longformer.py:314:    def test_longformer_for_question_answering(self):
tests/test_modeling_longformer.py:318:    def test_for_sequence_classification(self):
tests/test_modeling_longformer.py:322:    def test_for_token_classification(self):
tests/test_modeling_longformer.py:326:    def test_for_multiple_choice(self):
tests/test_modeling_longformer.py:335:    def _get_hidden_states(self):
tests/test_modeling_longformer.py:385:    def test_diagonalize(self):
tests/test_modeling_longformer.py:415:    def test_pad_and_transpose_last_two_dims(self):
tests/test_modeling_longformer.py:427:    def test_chunk(self):
tests/test_modeling_longformer.py:448:    def test_mask_invalid_locations(self):
tests/test_modeling_longformer.py:473:    def test_layer_local_attn(self):
tests/test_modeling_longformer.py:496:    def test_layer_global_attn(self):
tests/test_modeling_longformer.py:537:    def test_inference_no_head(self):
tests/test_modeling_longformer.py:552:    def test_inference_no_head_long(self):
tests/test_modeling_longformer.py:573:    def test_inference_masked_lm_long(self):
tests/test_modeling_tf_longformer.py:37:    def shape_list(x):
tests/test_modeling_tf_longformer.py:47:    def __init__(
tests/test_modeling_tf_longformer.py:87:    def prepare_config_and_inputs(self):
tests/test_modeling_tf_longformer.py:123:    def create_and_check_attention_mask_determinism(
tests/test_modeling_tf_longformer.py:133:    def create_and_check_longformer_model(
tests/test_modeling_tf_longformer.py:150:    def create_and_check_longformer_model_with_global_attention_mask(
tests/test_modeling_tf_longformer.py:183:    def create_and_check_longformer_for_masked_lm(
tests/test_modeling_tf_longformer.py:198:    def create_and_check_longformer_for_question_answering(
tests/test_modeling_tf_longformer.py:217:    def prepare_config_and_inputs_for_common(self):
tests/test_modeling_tf_longformer.py:244:    def prepare_config_and_inputs_for_question_answering(self):
tests/test_modeling_tf_longformer.py:278:    def setUp(self):
tests/test_modeling_tf_longformer.py:282:    def test_config(self):
tests/test_modeling_tf_longformer.py:285:    def test_longformer_model_attention_mask_determinism(self):
tests/test_modeling_tf_longformer.py:289:    def test_longformer_model(self):
tests/test_modeling_tf_longformer.py:293:    def test_longformer_model_global_attention_mask(self):
tests/test_modeling_tf_longformer.py:297:    def test_longformer_for_masked_lm(self):
tests/test_modeling_tf_longformer.py:301:    def test_longformer_for_question_answering(self):
tests/test_modeling_tf_longformer.py:306:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_longformer.py:314:    def _get_hidden_states(self):
tests/test_modeling_tf_longformer.py:363:    def test_diagonalize(self):
tests/test_modeling_tf_longformer.py:386:    def test_pad_and_transpose_last_two_dims(self):
tests/test_modeling_tf_longformer.py:403:    def test_mask_invalid_locations(self):
tests/test_modeling_tf_longformer.py:421:    def test_chunk(self):
tests/test_modeling_tf_longformer.py:438:    def test_layer_local_attn(self):
tests/test_modeling_tf_longformer.py:462:    def test_layer_global_attn(self):
tests/test_modeling_tf_longformer.py:500:    def test_inference_no_head(self):
tests/test_modeling_tf_longformer.py:518:    def test_inference_no_head_long(self):
tests/test_modeling_tf_longformer.py:541:    def test_inference_masked_lm_long(self):

~~~

**Result 3**

~~~
exit code 0, 0.1s
"""PyTorch Longformer model. """

import math
import warnings

import torch
import torch.nn as nn
from torch.nn import CrossEntropyLoss, MSELoss
from torch.nn import functional as F

from .activations import ACT2FN, gelu
from .configuration_longformer import LongformerConfig
from .file_utils import (
    add_code_sample_docstrings,
    add_start_docstrings,
    add_start_docstrings_to_model_forward,
    replace_return_docstrings,
)
from .modeling_outputs import (
    BaseModelOutput,
    BaseModelOutputWithPooling,
    MaskedLMOutput,
    MultipleChoiceModelOutput,
    QuestionAnsweringModelOutput,
    SequenceClassifierOutput,
    TokenClassifierOutput,
)
from .modeling_utils import (
    PreTrainedModel,
    apply_chunking_to_forward,
    find_pruneable_heads_and_indices,
    prune_linear_layer,
)
from .utils import logging


logger = logging.get_logger(__name__)

_CONFIG_FOR_DOC = "LongformerConfig"
_TOKENIZER_FOR_DOC = "LongformerTokenizer"

LONGFORMER_PRETRAINED_MODEL_ARCHIVE_LIST = [
    "allenai/longformer-base-4096",
    "allenai/longformer-large-4096",
    "allenai/longformer-large-4096-finetuned-triviaqa",
    "allenai/longformer-base-4096-extra.pos.embd.only",
    "allenai/longformer-large-4096-extra.pos.embd.only",
    # See all Longformer models at https://huggingface.co/models?filter=longformer
]


def _get_question_end_index(input_ids, sep_token_id):
    """
    Computes the index of the first occurance of `sep_token_id`.
    """

    sep_token_indices = (input_ids == sep_token_id).nonzero()
    batch_size = input_ids.shape[0]

    assert sep_token_indices.shape[1] == 2, "`input_ids` should have two dimensions"
    assert (
        sep_token_indices.shape[0] == 3 * batch_size
    ), f"There should be exactly three separator tokens: {sep_token_id} in every sample for questions answering. You might also consider to set `global_attention_mask` manually in the forward function to avoid this error."
    return sep_token_indices.view(batch_size, 3, 2)[:, 0, 1]


def _compute_global_attention_mask(input_ids, sep_token_id, before_sep_token=True):
    """
    Computes global attention mask by putting attention on all tokens before `sep_token_id` if `before_sep_token is
    True` else after `sep_token_id`.
    """
    question_end_index = _get_question_end_index(input_ids, sep_token_id)
    question_end_index = question_end_index.unsqueeze(dim=1)  # size: batch_size x 1
    # bool attention mask with True in locations of global attention
    attention_mask = torch.arange(input_ids.shape[1], device=input_ids.device)
    if before_sep_token is True:
        attention_mask = (attention_mask.expand_as(input_ids) < question_end_index).to(torch.uint8)
    else:
        # last token is separation token and should not be counted and in the middle are two separation tokens
        attention_mask = (attention_mask.expand_as(input_ids) > (question_end_index + 1)).to(torch.uint8) * (
            attention_mask.expand_as(input_ids) < input_ids.shape[-1]
        ).to(torch.uint8)

    return attention_mask


# Copied from transformers.modeling_roberta.create_position_ids_from_input_ids
def create_position_ids_from_input_ids(input_ids, padding_idx):
    """
    Replace non-padding symbols with their position numbers. Position numbers begin at padding_idx+1. Padding symbols
    are ignored. This is modified from fairseq's `utils.make_positions`.

    Args:
        x: torch.Tensor x:

    Returns: torch.Tensor
    """
    # The series of casts and type-conversions here are carefully balanced to both work with ONNX export and XLA.
    mask = input_ids.ne(padding_idx).int()
    incremental_indices = torch.cumsum(mask, dim=1).type_as(mask) * mask
    return incremental_indices.long() + padding_idx


class LongformerEmbeddings(nn.Module):
    """
    Same as BertEmbeddings with a tiny tweak for positional embeddings indexing.
    """

    # Copied from transformers.modeling_bert.BertEmbeddings.__init__
    def __init__(self, config):
        super().__init__()
        self.word_embeddings = nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
        self.position_embeddings = nn.Embedding(config.max_position_embeddings, config.hidden_size)
        self.token_type_embeddings = nn.Embedding(config.type_vocab_size, config.hidden_size)

        # self.LayerNorm is not snake-cased to stick with TensorFlow model variable name and be able to load
        # any TensorFlow checkpoint file
        self.LayerNorm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

        # position_ids (1, len position emb) is contiguous in memory and exported when serialized
        self.register_buffer("position_ids", torch.arange(config.max_position_embeddings).expand((1, -1)))

        # End copy
        self.padding_idx = config.pad_token_id
        self.position_embeddings = nn.Embedding(
            config.max_position_embeddings, config.hidden_size, padding_idx=self.padding_idx
        )

    def forward(self, input_ids=None, token_type_ids=None, position_ids=None, inputs_embeds=None):
        if position_ids is None:
            if input_ids is not None:
                # Create the position ids from the input token ids. Any padded tokens remain padded.
                position_ids = create_position_ids_from_input_ids(input_ids, self.padding_idx).to(input_ids.device)
            else:
                position_ids = self.create_position_ids_from_inputs_embeds(inputs_embeds)

        # Copied from transformers.modeling_bert.BertEmbeddings.forward
        if input_ids is not None:
            input_shape = input_ids.size()
        else:
            input_shape = inputs_embeds.size()[:-1]

        seq_length = input_shape[1]

        if position_ids is None:
            position_ids = self.position_ids[:, :seq_length]

        if token_type_ids is None:
            token_type_ids = torch.zeros(input_shape, dtype=torch.lo
...[18143 characters omitted]...
overlap + 1
        ).transpose(2, 1)

        self._mask_invalid_locations(diagonal_attention_scores, window_overlap)
        return diagonal_attention_scores

    def _sliding_chunks_matmul_attn_probs_value(
        self, attn_probs: torch.Tensor, value: torch.Tensor, window_overlap: int
    ):
        """
        Same as _sliding_chunks_query_key_matmul but for attn_probs and value tensors. Returned tensor will be of the
        same shape as `attn_probs`
        """
        batch_size, seq_len, num_heads, head_dim = value.size()

        assert seq_len % (window_overlap * 2) == 0
        assert attn_probs.size()[:3] == value.size()[:3]
        assert attn_probs.size(3) == 2 * window_overlap + 1
        chunks_count = seq_len // window_overlap - 1
        # group batch_size and num_heads dimensions into one, then chunk seq_len into chunks of size 2 window overlap

        chunked_attn_probs = attn_probs.transpose(1, 2).reshape(
            batch_size * num_heads, seq_len // window_overlap, window_overlap, 2 * window_overlap + 1
        )

        # group batch_size and num_heads dimensions into one
        value = value.transpose(1, 2).reshape(batch_size * num_heads, seq_len, head_dim)

        # pad seq_len with w at the beginning of the sequence and another window overlap at the end
        padded_value = F.pad(value, (0, 0, window_overlap, window_overlap), value=-1)

        # chunk padded_value into chunks of size 3 window overlap and an overlap of size window overlap
        chunked_value_size = (batch_size * num_heads, chunks_count + 1, 3 * window_overlap, head_dim)
        chunked_value_stride = padded_value.stride()
        chunked_value_stride = (
            chunked_value_stride[0],
            window_overlap * chunked_value_stride[1],
            chunked_value_stride[1],
            chunked_value_stride[2],
        )
        chunked_value = padded_value.as_strided(size=chunked_value_size, stride=chunked_value_stride)

        chunked_attn_probs = self._pad_and_diagonalize(chunked_attn_probs)

        context = torch.einsum("bcwd,bcdh->bcwh", (chunked_attn_probs, chunked_value))
        return context.view(batch_size, num_heads, seq_len, head_dim).transpose(1, 2)

    @staticmethod
    def _get_global_attn_indices(is_index_global_attn):
        """ compute global attn indices required throughout forward pass """
        # helper variable
        num_global_attn_indices = is_index_global_attn.long().sum(dim=1)

        # max number of global attn indices in batch
        max_num_global_attn_indices = num_global_attn_indices.max()

        # indices of global attn
        is_index_global_attn_nonzero = is_index_global_attn.nonzero(as_tuple=True)

        # helper variable
        is_local_index_global_attn = torch.arange(
            max_num_global_attn_indices, device=is_index_global_attn.device
        ) < num_global_attn_indices.unsqueeze(dim=-1)

        # location of the non-padding values within global attention indices
        is_local_index_global_attn_nonzero = is_local_index_global_attn.nonzero(as_tuple=True)

        # location of the padding values within global attention indices
        is_local_index_no_global_attn_nonzero = (is_local_index_global_attn == 0).nonzero(as_tuple=True)
        return (
            max_num_global_attn_indices,
            is_index_global_attn_nonzero,
            is_local_index_global_attn_nonzero,
            is_local_index_no_global_attn_nonzero,
        )

    def _concat_with_global_key_attn_probs(
        self,
        key_vectors,
        query_vectors,
        max_num_global_attn_indices,
        is_index_global_attn_nonzero,
        is_local_index_global_attn_nonzero,
        is_local_index_no_global_attn_nonzero,
    ):
        batch_size = key_vectors.shape[0]

        # create only global key vectors
        key_vectors_only_global = key_vectors.new_zeros(
            batch_size, max_num_global_attn_indices, self.num_heads, self.head_dim
        )

        key_vectors_only_global[is_local_index_global_attn_nonzero] = key_vectors[is_index_global_attn_nonzero]

        # (batch_size, seq_len, num_heads, max_num_global_attn_indices)
        attn_probs_from_global_key = torch.einsum("blhd,bshd->blhs", (query_vectors, key_vectors_only_global))

        attn_probs_from_global_key[
            is_local_index_no_global_attn_nonzero[0], :, :, is_local_index_no_global_attn_nonzero[1]
        ] = -10000.0

        return attn_probs_from_global_key

    def _compute_attn_output_with_global_indices(
        self,
        value_vectors,
        attn_probs,
        max_num_global_attn_indices,
        is_index_global_attn_nonzero,
        is_local_index_global_attn_nonzero,
    ):
        batch_size = attn_probs.shape[0]

        # cut local attn probs to global only
        attn_probs_only_global = attn_probs.narrow(-1, 0, max_num_global_attn_indices)
        # get value vectors for global only
        value_vectors_only_global = value_vectors.new_zeros(
            batch_size, max_num_global_attn_indices, self.num_heads, self.head_dim
        )
        value_vectors_only_global[is_local_index_global_attn_nonzero] = value_vectors[is_index_global_attn_nonzero]

        # use `matmul` because `einsum` crashes sometimes with fp16
        # attn = torch.einsum('blhs,bshd->blhd', (selected_attn_probs, selected_v))
        # compute attn output only global
        attn_output_only_global = torch.matmul(
            attn_probs_only_global.transpose(1, 2), value_vectors_only_global.transpose(1, 2)
        ).transpose(1, 2)

        # reshape attn probs
        attn_probs_without_global = attn_probs.narrow(
            -1, max_num_global_attn_indices, attn_probs.size(-1) - max_num_global_attn_indices
        ).contiguous()

        # compute attn output with global
        attn_output_without_global = self._sliding_chunks_matmul_attn_probs_value(
            attn_probs_without_global, value_vectors, self.one_sided_attn_window_size
        )
        return attn_output_only_global + attn_output_without_global

    def _compute_global_attn_output_from_hidden(
        self,
        hidden_states,
        max_num_global_attn_indices,
        is_local_index_global_attn_nonzero,
        is_index_global_attn_nonzero,
        is_local_index_no_global_attn_nonzero,
        is_index_masked,
    ):
        seq_len, batch_size = hidden_states.shape[:2]

        # prepare global hidden states
        global_attn_hidden_states = hidden_states.new_zeros(max_num_global_attn_indices, batch_size, self.embed_dim)
        global_attn_hidden_states[is_local_index_global_attn_nonzero[::-1]] = hidden_states[
            is_index_global_attn_nonzero[::-1]
        ]

        # global key, query, value
        global_query_vectors_only_global = self.query_global(global_attn_hidden_states)
        global_key_vectors = self.key_global(hidden_states)
        global_value_vectors = self.value_global(hidden_states)

        # normalize
        global_query_vectors_only_global /= math.sqrt(self.head_dim)

        # reshape
        global_query_vectors_only_global = (
            global_query_vectors_only_global.contiguous()
            .view(max_num_global_attn_indices, batch_size * self.num_heads, self.head_dim)
            .transpose(0, 1)
        )  # (batch_size * self.num_heads, max_num_global_attn_indices, head_dim)
        global_key_vectors = (
            global_key_vectors.contiguous().view(-1, batch_size * self.num_heads, self.head_dim).transpose(0, 1)
        )  # batch_size * self.num_heads, seq_len, head_dim)
        global_value_vectors = (
            global_value_vectors.contiguous().view(-1, batch_size * self.num_heads, self.head_dim).transpose(0, 1)
        )  # batch_size * self.num_heads, seq_len, head_dim)

        # compute attn scores
        global_attn_scores = torch.bmm(global_query_vectors_only_global, global_key_vectors.transpose(1, 2))

        assert list(global_attn_scores.size()) == [
            batch_size * self.num_heads,
            max_num_global_attn_indices,
            seq_len,
        ], f"global_attn_scores have the wrong size. Size should be {(batch_size * self.num_heads, max_num_global_attn_indices, seq_len)}, but is {global_attn_scores.size()}."

        global_attn_scores = global_attn_scores.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)

        global_attn_scores[
            is_local_index_no_global_attn_nonzero[0], :, is_local_index_no_global_attn_nonzero[1], :
        ] = -10000.0

        global_attn_scores = global_attn_scores.masked_fill(
            is_index_masked[:, None, None, :],
            -10000.0,
        )

        global_attn_scores = global_attn_scores.view(batch_size * self.num_heads, max_num_global_attn_indices, seq_len)

        # compute global attn probs
        global_attn_probs_float = F.softmax(
            global_attn_scores, dim=-1, dtype=torch.float32
        )  # use fp32 for numerical stability

        global_attn_probs = F.dropout(
            global_attn_probs_float.type_as(global_attn_scores), p=self.dropout, training=self.training
        )

        # global attn output
        global_attn_output = torch.bmm(global_attn_probs, global_value_vectors)

        assert list(global_attn_output.size()) == [
            batch_size * self.num_heads,
            max_num_global_attn_indices,
            self.head_dim,
        ], f"global_attn_output tensor has the wrong size. Size should be {(batch_size * self.num_heads, max_num_global_attn_indices, self.head_dim)}, but is {global_attn_output.size()}."

        global_attn_output = global_attn_output.view(
            batch_size, self.num_heads, max_num_global_attn_indices, self.head_dim
        )
        return global_attn_output


# Copied from transformers.modeling_bert.BertSelfOutput
class LongformerSelfOutput(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)

~~~

#### 4. bash

~~~
cd /testbed && sed -n 194,400p src/transformers/modeling_longformer.py
~~~

**Result 4**

~~~
exit code 0, 0.1s
class LongformerSelfAttention(nn.Module):
    def __init__(self, config, layer_id):
        super().__init__()
        if config.hidden_size % config.num_attention_heads != 0:
            raise ValueError(
                "The hidden size (%d) is not a multiple of the number of attention "
                "heads (%d)" % (config.hidden_size, config.num_attention_heads)
            )
        self.num_heads = config.num_attention_heads
        self.head_dim = int(config.hidden_size / config.num_attention_heads)
        self.embed_dim = config.hidden_size

        self.query = nn.Linear(config.hidden_size, self.embed_dim)
        self.key = nn.Linear(config.hidden_size, self.embed_dim)
        self.value = nn.Linear(config.hidden_size, self.embed_dim)

        # separate projection layers for tokens with global attention
        self.query_global = nn.Linear(config.hidden_size, self.embed_dim)
        self.key_global = nn.Linear(config.hidden_size, self.embed_dim)
        self.value_global = nn.Linear(config.hidden_size, self.embed_dim)

        self.dropout = config.attention_probs_dropout_prob

        self.layer_id = layer_id
        attention_window = config.attention_window[self.layer_id]
        assert (
            attention_window % 2 == 0
        ), f"`attention_window` for layer {self.layer_id} has to be an even value. Given {attention_window}"
        assert (
            attention_window > 0
        ), f"`attention_window` for layer {self.layer_id} has to be positive. Given {attention_window}"

        self.one_sided_attn_window_size = attention_window // 2

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        output_attentions=False,
    ):
        """
        LongformerSelfAttention expects `len(hidden_states)` to be multiple of `attention_window`. Padding to
        `attention_window` happens in LongformerModel.forward to avoid redoing the padding on each layer.

        The `attention_mask` is changed in `BertModel.forward` from 0, 1, 2 to -ve: no attention

              0: local attention
            +ve: global attention

        """
        attention_mask = attention_mask.squeeze(dim=2).squeeze(dim=1)

        # is index masked or global attention
        is_index_masked = attention_mask < 0
        is_index_global_attn = attention_mask > 0
        is_global_attn = is_index_global_attn.flatten().any().item()

        hidden_states = hidden_states.transpose(0, 1)

        # project hidden states
        query_vectors = self.query(hidden_states)
        key_vectors = self.key(hidden_states)
        value_vectors = self.value(hidden_states)

        seq_len, batch_size, embed_dim = hidden_states.size()
        assert (
            embed_dim == self.embed_dim
        ), f"hidden_states should have embed_dim = {self.embed_dim}, but has {embed_dim}"

        # normalize query
        query_vectors /= math.sqrt(self.head_dim)

        query_vectors = query_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)
        key_vectors = key_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)

        # attn_probs = (batch_size, seq_len, num_heads, window*2+1)
        attn_scores = self._sliding_chunks_query_key_matmul(
            query_vectors, key_vectors, self.one_sided_attn_window_size
        )

        # values to pad for attention probs
        remove_from_windowed_attention_mask = (attention_mask != 0)[:, :, None, None]

        # cast to fp32/fp16 then replace 1's with -inf
        float_mask = remove_from_windowed_attention_mask.type_as(query_vectors).masked_fill(
            remove_from_windowed_attention_mask, -10000.0
        )
        # diagonal mask with zeros everywhere and -inf inplace of padding
        diagonal_mask = self._sliding_chunks_query_key_matmul(
            float_mask.new_ones(size=float_mask.size()), float_mask, self.one_sided_attn_window_size
        )

        # pad local attention probs
        attn_scores += diagonal_mask

        assert list(attn_scores.size()) == [
            batch_size,
            seq_len,
            self.num_heads,
            self.one_sided_attn_window_size * 2 + 1,
        ], f"attn_probs should be of size ({batch_size}, {seq_len}, {self.num_heads}, {self.one_sided_attn_window_size * 2 + 1}), but is of size {attn_scores.size()}"

        # compute local attention probs from global attention keys and contact over window dim
        if is_global_attn:
            # compute global attn indices required through out forward fn
            (
                max_num_global_attn_indices,
                is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero,
                is_local_index_no_global_attn_nonzero,
            ) = self._get_global_attn_indices(is_index_global_attn)
            # calculate global attn probs from global key

            global_key_attn_scores = self._concat_with_global_key_attn_probs(
                query_vectors=query_vectors,
                key_vectors=key_vectors,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
                is_local_index_no_global_attn_nonzero=is_local_index_no_global_attn_nonzero,
            )
            # concat to attn_probs
            # (batch_size, seq_len, num_heads, extra attention count + 2*window+1)
            attn_scores = torch.cat((global_key_attn_scores, attn_scores), dim=-1)

            # free memory
            del global_key_attn_scores

        attn_probs_fp32 = F.softmax(attn_scores, dim=-1, dtype=torch.float32)  # use fp32 for numerical stability
        attn_probs = attn_probs_fp32.type_as(attn_scores)

        # free memory
        del attn_probs_fp32

        # softmax sometimes inserts NaN if all positions are masked, replace them with 0
        attn_probs = torch.masked_fill(attn_probs, is_index_masked[:, :, None, None], 0.0)

        # apply dropout
        attn_probs = F.dropout(attn_probs, p=self.dropout, training=self.training)

        value_vectors = value_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)

        # compute local attention output with global attention value and add
        if is_global_attn:
            # compute sum of global and local attn
            attn_output = self._compute_attn_output_with_global_indices(
                value_vectors=value_vectors,
                attn_probs=attn_probs,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
            )
        else:
            # compute local attn only
            attn_output = self._sliding_chunks_matmul_attn_probs_value(
                attn_probs, value_vectors, self.one_sided_attn_window_size
            )

        assert attn_output.size() == (batch_size, seq_len, self.num_heads, self.head_dim), "Unexpected size"
        attn_output = attn_output.transpose(0, 1).reshape(seq_len, batch_size, embed_dim).contiguous()

        # compute value for global attention and overwrite to attention output
        # TODO: remove the redundant computation
        if is_global_attn:
            global_attn_output = self._compute_global_attn_output_from_hidden(
                hidden_states=hidden_states,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_no_global_attn_nonzero=is_local_index_no_global_attn_nonzero,
                is_index_masked=is_index_masked,
            )

            # get only non zero global attn output
            nonzero_global_attn_output = global_attn_output[
                is_local_index_global_attn_nonzero[0], :, is_local_index_global_attn_nonzero[1]
            ]

            # overwrite values with global attention
            attn_output[is_index_global_attn_nonzero[::-1]] = nonzero_global_attn_output.view(
                len(is_local_index_global_attn_nonzero[0]), -1
            )

        attn_output = attn_output.transpose(0, 1)

        if output_attentions:
            if is_global_attn:
                # With global attention, return global attention probabilities only
                # batch_size x num_heads x max_num_global_attention_tokens x sequence_length
                # which is the attention weights from tokens with global attention to all tokens
                # It doesn't not return local attention
                # In case of variable number of global attention in the rows of a batch,
                # attn_probs are padded with -10000.0 attention scores
                attn_probs = attn_probs.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)
            else:
                # without global attention, return local attention probabilities
                # batch_size x num_heads x sequence_length x window_size
                # which is the attention weights of every token attending to its neighbours
                attn_probs = attn_probs.permute(0, 2, 1, 3)

        outputs = (attn_output, attn_probs) if output_attentions else (attn_output,)
        return outputs

    @staticmethod
    def _pad_and_transpose_last_two_dims(hidden_states_padded, padding):
        """pads rows and then flips rows and columns"""
        hidden_states_padded = F.pad(

~~~

#### 5. bash

~~~
cd /testbed && sed -n 755,975p src/transformers/modeling_longformer.py
~~~

**Result 5**

~~~
exit code 0, 0.1s

# Copied from transformers.modeling_bert.BertSelfOutput
class LongformerSelfOutput(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.LayerNorm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, hidden_states, input_tensor):
        hidden_states = self.dense(hidden_states)
        hidden_states = self.dropout(hidden_states)
        hidden_states = self.LayerNorm(hidden_states + input_tensor)
        return hidden_states


class LongformerAttention(nn.Module):
    def __init__(self, config, layer_id=0):
        super().__init__()
        self.self = LongformerSelfAttention(config, layer_id)
        self.output = LongformerSelfOutput(config)
        self.pruned_heads = set()

    def prune_heads(self, heads):
        if len(heads) == 0:
            return
        heads, index = find_pruneable_heads_and_indices(
            heads, self.self.num_attention_heads, self.self.attention_head_size, self.pruned_heads
        )

        # Prune linear layers
        self.self.query = prune_linear_layer(self.self.query, index)
        self.self.key = prune_linear_layer(self.self.key, index)
        self.self.value = prune_linear_layer(self.self.value, index)
        self.output.dense = prune_linear_layer(self.output.dense, index, dim=1)

        # Update hyper params and store pruned heads
        self.self.num_attention_heads = self.self.num_attention_heads - len(heads)
        self.self.all_head_size = self.self.attention_head_size * self.self.num_attention_heads
        self.pruned_heads = self.pruned_heads.union(heads)

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        output_attentions=False,
    ):
        self_outputs = self.self(
            hidden_states,
            attention_mask,
            output_attentions,
        )
        attn_output = self.output(self_outputs[0], hidden_states)
        outputs = (attn_output,) + self_outputs[1:]  # add attentions if we output them
        return outputs


# Copied from transformers.modeling_bert.BertIntermediate
class LongformerIntermediate(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.intermediate_size)
        if isinstance(config.hidden_act, str):
            self.intermediate_act_fn = ACT2FN[config.hidden_act]
        else:
            self.intermediate_act_fn = config.hidden_act

    def forward(self, hidden_states):
        hidden_states = self.dense(hidden_states)
        hidden_states = self.intermediate_act_fn(hidden_states)
        return hidden_states


# Copied from transformers.modeling_bert.BertOutput
class LongformerOutput(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.intermediate_size, config.hidden_size)
        self.LayerNorm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, hidden_states, input_tensor):
        hidden_states = self.dense(hidden_states)
        hidden_states = self.dropout(hidden_states)
        hidden_states = self.LayerNorm(hidden_states + input_tensor)
        return hidden_states


class LongformerLayer(nn.Module):
    def __init__(self, config, layer_id=0):
        super().__init__()
        self.attention = LongformerAttention(config, layer_id)
        self.intermediate = LongformerIntermediate(config)
        self.output = LongformerOutput(config)
        self.chunk_size_feed_forward = config.chunk_size_feed_forward
        self.seq_len_dim = 1

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        output_attentions=False,
    ):
        self_attn_outputs = self.attention(
            hidden_states,
            attention_mask,
            output_attentions=output_attentions,
        )
        attn_output = self_attn_outputs[0]
        outputs = self_attn_outputs[1:]  # add self attentions if we output attention weights

        layer_output = apply_chunking_to_forward(
            self.ff_chunk, self.chunk_size_feed_forward, self.seq_len_dim, attn_output
        )
        outputs = (layer_output,) + outputs
        return outputs

    def ff_chunk(self, attn_output):
        intermediate_output = self.intermediate(attn_output)
        layer_output = self.output(intermediate_output, attn_output)
        return layer_output


class LongformerEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.config = config
        self.layer = nn.ModuleList([LongformerLayer(config, layer_id=i) for i in range(config.num_hidden_layers)])

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        output_attentions=False,
        output_hidden_states=False,
        return_dict=False,
    ):
        all_hidden_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None
        for i, layer_module in enumerate(self.layer):
            if output_hidden_states:
                all_hidden_states = all_hidden_states + (hidden_states,)

            if getattr(self.config, "gradient_checkpointing", False):

                def create_custom_forward(module):
                    def custom_forward(*inputs):
                        return module(*inputs, output_attentions)

                    return custom_forward

                layer_outputs = torch.utils.checkpoint.checkpoint(
                    create_custom_forward(layer_module),
                    hidden_states,
                    attention_mask,
                )
            else:
                layer_outputs = layer_module(
                    hidden_states,
                    attention_mask,
                    output_attentions,
                )
            hidden_states = layer_outputs[0]

            if output_attentions:
                all_attentions = all_attentions + (layer_outputs[1],)

        # Add last layer
        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        if not return_dict:
            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)
        return BaseModelOutput(
            last_hidden_state=hidden_states, hidden_states=all_hidden_states, attentions=all_attentions
        )


# Copied from transformers.modeling_bert.BertPooler
class LongformerPooler(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.activation = nn.Tanh()

    def forward(self, hidden_states):
        # We "pool" the model by simply taking the hidden state corresponding
        # to the first token.
        first_token_tensor = hidden_states[:, 0]
        pooled_output = self.dense(first_token_tensor)
        pooled_output = self.activation(pooled_output)
        return pooled_output


# Copied from transformers.modeling_roberta.RobertaLMHead with Roberta->Longformer
class LongformerLMHead(nn.Module):
    """Longformer Head for masked language modeling."""

    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)

        self.decoder = nn.Linear(config.hidden_size, config.vocab_size, bias=False)
        self.bias = nn.Parameter(torch.zeros(config.vocab_size))

        # Need a link between the two variables so that the bias is correctly resized with `resize_token_embeddings`
        self.decoder.bias = self.bias

    def forward(self, features, **kwargs):
        x = self.dense(features)
        x = gelu(x)
        x = self.layer_norm(x)

        # project back to size of vocabulary with bias
        x = self.decoder(x)

        return x


class LongformerPreTrainedModel(PreTrainedModel):

~~~

#### 6. bash

~~~
cd /testbed && sed -n 1055,1400p src/transformers/modeling_longformer.py
~~~

**Result 6**

~~~
exit code 0, 0.1s
            `What are position IDs? <../glossary.html#position-ids>`_
        inputs_embeds (:obj:`torch.FloatTensor` of shape :obj:`({0}, hidden_size)`, `optional`):
            Optionally, instead of passing :obj:`input_ids` you can choose to directly pass an embedded representation.
            This is useful if you want more control over how to convert :obj:`input_ids` indices into associated
            vectors than the model's internal embedding lookup matrix.
        output_attentions (:obj:`bool`, `optional`):
            Whether or not to return the attentions tensors of all attention layers. See ``attentions`` under returned
            tensors for more detail.
        output_hidden_states (:obj:`bool`, `optional`):
            Whether or not to return the hidden states of all layers. See ``hidden_states`` under returned tensors for
            more detail.
        return_dict (:obj:`bool`, `optional`):
            Whether or not to return a :class:`~transformers.file_utils.ModelOutput` instead of a plain tuple.
"""


@add_start_docstrings(
    "The bare Longformer Model outputting raw hidden-states without any specific head on top.",
    LONGFORMER_START_DOCSTRING,
)
class LongformerModel(LongformerPreTrainedModel):
    """
    This class copied code from :class:`~transformers.RobertaModel` and overwrote standard self-attention with
    longformer self-attention to provide the ability to process long sequences following the self-attention approach
    described in `Longformer: the Long-Document Transformer <https://arxiv.org/abs/2004.05150>`__ by Iz Beltagy,
    Matthew E. Peters, and Arman Cohan. Longformer self-attention combines a local (sliding window) and global
    attention to extend to long documents without the O(n^2) increase in memory and compute.

    The self-attention module :obj:`LongformerSelfAttention` implemented here supports the combination of local and
    global attention but it lacks support for autoregressive attention and dilated attention. Autoregressive and
    dilated attention are more relevant for autoregressive language modeling than finetuning on downstream tasks.
    Future release will add support for autoregressive attention, but the support for dilated attention requires a
    custom CUDA kernel to be memory and compute efficient.

    """

    def __init__(self, config, add_pooling_layer=True):
        super().__init__(config)
        self.config = config

        if isinstance(config.attention_window, int):
            assert config.attention_window % 2 == 0, "`config.attention_window` has to be an even value"
            assert config.attention_window > 0, "`config.attention_window` has to be positive"
            config.attention_window = [config.attention_window] * config.num_hidden_layers  # one value per layer
        else:
            assert len(config.attention_window) == config.num_hidden_layers, (
                "`len(config.attention_window)` should equal `config.num_hidden_layers`. "
                f"Expected {config.num_hidden_layers}, given {len(config.attention_window)}"
            )

        self.embeddings = LongformerEmbeddings(config)
        self.encoder = LongformerEncoder(config)
        self.pooler = LongformerPooler(config) if add_pooling_layer else None

        self.init_weights()

    def get_input_embeddings(self):
        return self.embeddings.word_embeddings

    def set_input_embeddings(self, value):
        self.embeddings.word_embeddings = value

    def _prune_heads(self, heads_to_prune):
        """
        Prunes heads of the model. heads_to_prune: dict of {layer_num: list of heads to prune in this layer} See base
        class PreTrainedModel
        """
        for layer, heads in heads_to_prune.items():
            self.encoder.layer[layer].attention.prune_heads(heads)

    def _pad_to_window_size(
        self,
        input_ids: torch.Tensor,
        attention_mask: torch.Tensor,
        token_type_ids: torch.Tensor,
        position_ids: torch.Tensor,
        inputs_embeds: torch.Tensor,
        pad_token_id: int,
    ):
        """A helper function to pad tokens and mask to work with implementation of Longformer self-attention."""
        # padding
        attention_window = (
            self.config.attention_window
            if isinstance(self.config.attention_window, int)
            else max(self.config.attention_window)
        )

        assert attention_window % 2 == 0, f"`attention_window` should be an even value. Given {attention_window}"
        input_shape = input_ids.shape if input_ids is not None else inputs_embeds.shape
        batch_size, seq_len = input_shape[:2]

        padding_len = (attention_window - seq_len % attention_window) % attention_window
        if padding_len > 0:
            logger.info(
                "Input ids are automatically padded from {} to {} to be a multiple of `config.attention_window`: {}".format(
                    seq_len, seq_len + padding_len, attention_window
                )
            )
            if input_ids is not None:
                input_ids = F.pad(input_ids, (0, padding_len), value=pad_token_id)
            if position_ids is not None:
                # pad with position_id = pad_token_id as in modeling_roberta.RobertaEmbeddings
                position_ids = F.pad(position_ids, (0, padding_len), value=pad_token_id)
            if inputs_embeds is not None:
                input_ids_padding = inputs_embeds.new_full(
                    (batch_size, padding_len),
                    self.config.pad_token_id,
                    dtype=torch.long,
                )
                inputs_embeds_padding = self.embeddings(input_ids_padding)
                inputs_embeds = torch.cat([inputs_embeds, inputs_embeds_padding], dim=-2)

            attention_mask = F.pad(attention_mask, (0, padding_len), value=False)  # no attention on the padding tokens
            token_type_ids = F.pad(token_type_ids, (0, padding_len), value=0)  # pad wi
...[708 characters omitted]...
 `attention_mask`
            # if no `attention_mask` is given
            attention_mask = global_attention_mask + 1
        return attention_mask

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @replace_return_docstrings(output_type=BaseModelOutputWithPooling, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""

        Returns:

        Examples::

            >>> import torch
            >>> from transformers import LongformerModel, LongformerTokenizer

            >>> model = LongformerModel.from_pretrained('allenai/longformer-base-4096', return_dict=True)
            >>> tokenizer = LongformerTokenizer.from_pretrained('allenai/longformer-base-4096')

            >>> SAMPLE_TEXT = ' '.join(['Hello world! '] * 1000)  # long input document
            >>> input_ids = torch.tensor(tokenizer.encode(SAMPLE_TEXT)).unsqueeze(0)  # batch of size 1

            >>> # Attention mask values -- 0: no attention, 1: local attention, 2: global attention
            >>> attention_mask = torch.ones(input_ids.shape, dtype=torch.long, device=input_ids.device) # initialize to local attention
            >>> global_attention_mask = torch.zeros(input_ids.shape, dtype=torch.long, device=input_ids.device) # initialize to global attention to be deactivated for all tokens
            >>> global_attention_mask[:, [1, 4, 21,]] = 1  # Set global attention to random tokens for the sake of this example
            ...                                     # Usually, set global attention based on the task. For example,
            ...                                     # classification: the <s> token
            ...                                     # QA: question tokens
            ...                                     # LM: potentially on the beginning of sentences and paragraphs
            >>> outputs = model(input_ids, attention_mask=attention_mask, global_attention_mask=global_attention_mask)
            >>> sequence_output = outputs.last_hidden_state
            >>> pooled_output = outputs.pooler_output
        """

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if input_ids is not None and inputs_embeds is not None:
            raise ValueError("You cannot specify both input_ids and inputs_embeds at the same time")
        elif input_ids is not None:
            input_shape = input_ids.size()
        elif inputs_embeds is not None:
            input_shape = inputs_embeds.size()[:-1]
        else:
            raise ValueError("You have to specify either input_ids or inputs_embeds")

        device = input_ids.device if input_ids is not None else inputs_embeds.device

        if attention_mask is None:
            attention_mask = torch.ones(input_shape, device=device)
        if token_type_ids is None:
            token_type_ids = torch.zeros(input_shape, dtype=torch.long, device=device)

        # merge `global_attention_mask` and `attention_mask`
        if global_attention_mask is not None:
            attention_mask = self._merge_to_attention_mask(attention_mask, global_attention_mask)

        padding_len, input_ids, attention_mask, token_type_ids, position_ids, inputs_embeds = self._pad_to_window_size(
            input_ids=input_ids,
            attention_mask=attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            pad_token_id=self.config.pad_token_id,
        )

        # We can provide a self-attention mask of dimensions [batch_size, from_seq_length, to_seq_length]
        # ourselves in which case we just need to make it broadcastable to all heads.
        extended_attention_mask: torch.Tensor = self.get_extended_attention_mask(attention_mask, input_shape, device)

        embedding_output = self.embeddings(
            input_ids=input_ids, position_ids=position_ids, token_type_ids=token_type_ids, inputs_embeds=inputs_embeds
        )

        encoder_outputs = self.encoder(
            embedding_output,
            attention_mask=extended_attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        sequence_output = encoder_outputs[0]
        pooled_output = self.pooler(sequence_output) if self.pooler is not None else None

        # undo padding
        if padding_len > 0:
            # unpad `sequence_output` because the calling function is expecting a length == input_ids.size(1)
            sequence_output = sequence_output[:, :-padding_len]

        if not return_dict:
            return (sequence_output, pooled_output) + encoder_outputs[1:]

        return BaseModelOutputWithPooling(
            last_hidden_state=sequence_output,
            pooler_output=pooled_output,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )


@add_start_docstrings("""Longformer Model with a `language modeling` head on top. """, LONGFORMER_START_DOCSTRING)
class LongformerForMaskedLM(LongformerPreTrainedModel):

    authorized_unexpected_keys = [r"pooler"]

    def __init__(self, config):
        super().__init__(config)

        self.longformer = LongformerModel(config, add_pooling_layer=False)
        self.lm_head = LongformerLMHead(config)

        self.init_weights()

    def get_output_embeddings(self):
        return self.lm_head.decoder

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @replace_return_docstrings(output_type=MaskedLMOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        labels=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
        **kwargs
    ):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
            Labels for computing the masked language modeling loss. Indices should be in ``[-100, 0, ...,
            config.vocab_size]`` (see ``input_ids`` docstring) Tokens with indices set to ``-100`` are ignored
            (masked), the loss is only computed for the tokens with labels in ``[0, ..., config.vocab_size]``
        kwargs (:obj:`Dict[str, any]`, optional, defaults to `{}`):
            Used to hide legacy arguments that have been deprecated.

        Returns:

        Examples::

            >>> import torch
            >>> from transformers import LongformerForMaskedLM, LongformerTokenizer

            >>> model = LongformerForMaskedLM.from_pretrained('allenai/longformer-base-4096', return_dict=True)
            >>> tokenizer = LongformerTokenizer.from_pretrained('allenai/longformer-base-4096')

            >>> SAMPLE_TEXT = ' '.join(['Hello world! '] * 1000)  # long input document
            >>> input_ids = torch.tensor(tokenizer.encode(SAMPLE_TEXT)).unsqueeze(0)  # batch of size 1

            >>> attention_mask = None  # default is local attention everywhere, which is a good choice for MaskedLM
            ...                        # check ``LongformerModel.forward`` for more details how to set `attention_mask`
            >>> outputs = model(input_ids, attention_mask=attention_mask, labels=input_ids)
            >>> loss = outputs.loss
            >>> prediction_logits = output.logits
        """

        if "masked_lm_labels" in kwargs:
            warnings.warn(
                "The `masked_lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
                FutureWarning,
            )
            labels = kwargs.pop("masked_lm_labels")
        assert kwargs == {}, f"Unexpected keyword arguments: {list(kwargs.keys())}."
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        outputs = self.longformer(
            input_ids,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        sequence_output = outputs[0]
        prediction_scores = self.lm_head(sequence_output)

        masked_lm_loss = None
        if labels is not None:
            loss_fct = CrossEntropyLoss()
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


@add_start_docstrings(
    """
    Longformer Model transformer with a sequence classification/regression head on top (a linear layer on top of the
    pooled output) e.g. for GLUE tasks.
    """,
    LONGFORMER_START_DOCSTRING,

~~~

#### 7. bash

~~~
cd /testbed && sed -n 1400,1840p src/transformers/modeling_longformer.py
~~~

**Result 7**

~~~
exit code 0, 0.1s
    LONGFORMER_START_DOCSTRING,
)
class LongformerForSequenceClassification(LongformerPreTrainedModel):

    authorized_unexpected_keys = [r"pooler"]

    def __init__(self, config):
        super().__init__(config)
        self.num_labels = config.num_labels

        self.longformer = LongformerModel(config, add_pooling_layer=False)
        self.classifier = LongformerClassificationHead(config)

        self.init_weights()

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="allenai/longformer-base-4096",
        output_type=SequenceClassifierOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        labels=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for computing the sequence classification/regression loss. Indices should be in :obj:`[0, ...,
            config.num_labels - 1]`. If :obj:`config.num_labels == 1` a regression loss is computed (Mean-Square loss),
            If :obj:`config.num_labels > 1` a classification loss is computed (Cross-Entropy).
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if global_attention_mask is None:
            logger.info("Initializing global attention on CLS token...")
            global_attention_mask = torch.zeros_like(input_ids)
            # global attention on cls token
            global_attention_mask[:, 0] = 1

        outputs = self.longformer(
            input_ids,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        sequence_output = outputs[0]
        logits = self.classifier(sequence_output)

        loss = None
        if labels is not None:
            if self.num_labels == 1:
                #  We are doing regression
                loss_fct = MSELoss()
                loss = loss_fct(logits.view(-1), labels.view(-1))
            else:
                loss_fct = CrossEntropyLoss()
                loss = loss_fct(logits.view(-1, self.num_labels), labels.view(-1))

        if not return_dict:
            output = (logits,) + outputs[2:]
            return ((loss,) + output) if loss is not None else output

        return SequenceClassifierOutput(
            loss=loss,
            logits=logits,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )


class LongformerClassificationHead(nn.Module):
    """Head for sentence-level classification tasks."""

    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.out_proj = nn.Linear(config.hidden_size, config.num_labels)

    def forward(self, hidden_states, **kwargs):
        hidden_states = hidden_states[:, 0, :]  # take <s> token (equiv. to [CLS])
        hidden_states = self.dropout(hidden_states)
        hidden_states = self.dense(hidden_states)
        hidden_states = torch.tanh(hidden_states)
        hidden_states = self.dropout(hidden_states)
        output = self.out_proj(hidden_states)
        return output


@add_start_docstrings(
    """
    Longformer Model with a span classification head on top for extractive question-answering tasks like SQuAD /
    TriviaQA (a linear layers on top of the hidden-states output to compute `span start logits` and `span end logits`).
    """,
    LONGFORMER_START_DOCSTRING,
)
class LongformerForQuestionAnswering(LongformerPreTrainedModel):

    authorized_unexpected_keys = [r"pooler"]

    def __init__(self, config):
        super().__init__(config)
        self.num_labels = config.num_labels

        self.longformer = LongformerModel(config, add_pooling_layer=False)
        self.qa_outputs = nn.Linear(config.hidden_size, config.num_labels)

        self.init_weights()

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @replace_return_docstrings(output_type=QuestionAnsweringModelOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        start_positions=None,
        end_positions=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        start_positions (:obj:`torch.LongTensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for position (index) of the start of the labelled span for computing the token classification loss.
            Positions are clamped to the length of the sequence (:obj:`sequence_length`). Position outside of the
            sequence are not taken into account for computing the loss.
        end_positions (:obj:`torch.LongTensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for position (index) of the end of the labelled span for computing the token classification loss.
            Positions are clamped to the length of the sequence (:obj:`sequence_length`). Position outside of the
            sequence are not taken into account for computing the loss.

        Ret
...[1504 characters omitted]...
               logger.warning(
                    "It is not possible to automatically generate the `global_attention_mask` because input_ids is None. Please make sure that it is correctly set."
                )
            else:
                # set global attention on question tokens automatically
                global_attention_mask = _compute_global_attention_mask(input_ids, self.config.sep_token_id)

        outputs = self.longformer(
            input_ids,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        sequence_output = outputs[0]

        logits = self.qa_outputs(sequence_output)
        start_logits, end_logits = logits.split(1, dim=-1)
        start_logits = start_logits.squeeze(-1)
        end_logits = end_logits.squeeze(-1)

        total_loss = None
        if start_positions is not None and end_positions is not None:
            # If we are on multi-GPU, split add a dimension
            if len(start_positions.size()) > 1:
                start_positions = start_positions.squeeze(-1)
            if len(end_positions.size()) > 1:
                end_positions = end_positions.squeeze(-1)
            # sometimes the start/end positions are outside our model inputs, we ignore these terms
            ignored_index = start_logits.size(1)
            start_positions.clamp_(0, ignored_index)
            end_positions.clamp_(0, ignored_index)

            loss_fct = CrossEntropyLoss(ignore_index=ignored_index)
            start_loss = loss_fct(start_logits, start_positions)
            end_loss = loss_fct(end_logits, end_positions)
            total_loss = (start_loss + end_loss) / 2

        if not return_dict:
            output = (start_logits, end_logits) + outputs[2:]
            return ((total_loss,) + output) if total_loss is not None else output

        return QuestionAnsweringModelOutput(
            loss=total_loss,
            start_logits=start_logits,
            end_logits=end_logits,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )


@add_start_docstrings(
    """
    Longformer Model with a token classification head on top (a linear layer on top of the hidden-states output) e.g.
    for Named-Entity-Recognition (NER) tasks.
    """,
    LONGFORMER_START_DOCSTRING,
)
class LongformerForTokenClassification(LongformerPreTrainedModel):

    authorized_unexpected_keys = [r"pooler"]

    def __init__(self, config):
        super().__init__(config)
        self.num_labels = config.num_labels

        self.longformer = LongformerModel(config, add_pooling_layer=False)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.classifier = nn.Linear(config.hidden_size, config.num_labels)

        self.init_weights()

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="allenai/longformer-base-4096",
        output_type=TokenClassifierOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        labels=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
            Labels for computing the token classification loss. Indices should be in ``[0, ..., config.num_labels -
            1]``.
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        outputs = self.longformer(
            input_ids,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        sequence_output = outputs[0]

        sequence_output = self.dropout(sequence_output)
        logits = self.classifier(sequence_output)

        loss = None
        if labels is not None:
            loss_fct = CrossEntropyLoss()
            # Only keep active parts of the loss
            if attention_mask is not None:
                active_loss = attention_mask.view(-1) == 1
                active_logits = logits.view(-1, self.num_labels)
                active_labels = torch.where(
                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
                )
                loss = loss_fct(active_logits, active_labels)
            else:
                loss = loss_fct(logits.view(-1, self.num_labels), labels.view(-1))

        if not return_dict:
            output = (logits,) + outputs[2:]
            return ((loss,) + output) if loss is not None else output

        return TokenClassifierOutput(
            loss=loss,
            logits=logits,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )


@add_start_docstrings(
    """
    Longformer Model with a multiple choice classification head on top (a linear layer on top of the pooled output and
    a softmax) e.g. for RocStories/SWAG tasks.
    """,
    LONGFORMER_START_DOCSTRING,
)
class LongformerForMultipleChoice(LongformerPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)

        self.longformer = LongformerModel(config)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.classifier = nn.Linear(config.hidden_size, 1)

        self.init_weights()

    @add_start_docstrings_to_model_forward(
        LONGFORMER_INPUTS_DOCSTRING.format("batch_size, num_choices, sequence_length")
    )
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="allenai/longformer-base-4096",
        output_type=MultipleChoiceModelOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids=None,
        token_type_ids=None,
        attention_mask=None,
        global_attention_mask=None,
        labels=None,
        position_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for computing the multiple choice classification loss. Indices should be in ``[0, ...,
            num_choices-1]`` where :obj:`num_choices` is the size of the second dimension of the input tensors. (See
            :obj:`input_ids` above)
        """
        num_choices = input_ids.shape[1] if input_ids is not None else inputs_embeds.shape[1]
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # set global attention on question tokens
        if global_attention_mask is None and input_ids is not None:
            logger.info("Initializing global attention on multiple choice...")
            # put global attention on all tokens after `config.sep_token_id`
            global_attention_mask = torch.stack(
                [
                    _compute_global_attention_mask(input_ids[:, i], self.config.sep_token_id, before_sep_token=False)
                    for i in range(num_choices)
                ],
                dim=1,
            )

        flat_input_ids = input_ids.view(-1, input_ids.size(-1)) if input_ids is not None else None
        flat_position_ids = position_ids.view(-1, position_ids.size(-1)) if position_ids is not None else None
        flat_token_type_ids = token_type_ids.view(-1, token_type_ids.size(-1)) if token_type_ids is not None else None
        flat_attention_mask = attention_mask.view(-1, attention_mask.size(-1)) if attention_mask is not None else None
        flat_global_attention_mask = (
            global_attention_mask.view(-1, global_attention_mask.size(-1))
            if global_attention_mask is not None
            else None
        )
        flat_inputs_embeds = (
            inputs_embeds.view(-1, inputs_embeds.size(-2), inputs_embeds.size(-1))
            if inputs_embeds is not None
            else None
        )

        outputs = self.longformer(
            flat_input_ids,
            position_ids=flat_position_ids,
            token_type_ids=flat_token_type_ids,
            attention_mask=flat_attention_mask,
            global_attention_mask=flat_global_attention_mask,
            inputs_embeds=flat_inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        pooled_output = outputs[1]

        pooled_output = self.dropout(pooled_output)
        logits = self.classifier(pooled_output)
        reshaped_logits = logits.view(-1, num_choices)

        loss = None
        if labels is not None:
            loss_fct = CrossEntropyLoss()
            loss = loss_fct(reshaped_logits, labels)

        if not return_dict:
            output = (reshaped_logits,) + outputs[2:]
            return ((loss,) + output) if loss is not None else output

        return MultipleChoiceModelOutput(
            loss=loss,
            logits=reshaped_logits,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )

~~~

#### 8. bash

~~~
cd /testbed && sed -n 1,55p src/transformers/modeling_tf_longformer.py; sed -n 360,600p src/transformers/modeling_tf_longformer.py
~~~

**Result 8**

~~~
exit code 0, 0.1s
# coding=utf-8
# Copyright 2020 The Allen Institute for AI team and The HuggingFace Inc. team.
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
"""Tensorflow Longformer model. """

import tensorflow as tf

from transformers.activations_tf import get_tf_activation

from .configuration_longformer import LongformerConfig
from .file_utils import add_code_sample_docstrings, add_start_docstrings, add_start_docstrings_to_model_forward
from .modeling_tf_outputs import (
    TFBaseModelOutput,
    TFBaseModelOutputWithPooling,
    TFMaskedLMOutput,
    TFQuestionAnsweringModelOutput,
)
from .modeling_tf_utils import (
    TFMaskedLanguageModelingLoss,
    TFPreTrainedModel,
    TFQuestionAnsweringLoss,
    get_initializer,
    keras_serializable,
    shape_list,
)
from .tokenization_utils import BatchEncoding
from .utils import logging


logger = logging.get_logger(__name__)

_CONFIG_FOR_DOC = "LongformerConfig"
_TOKENIZER_FOR_DOC = "LongformerTokenizer"

TF_LONGFORMER_PRETRAINED_MODEL_ARCHIVE_LIST = [
    "allenai/longformer-base-4096",
    "allenai/longformer-large-4096",
    "allenai/longformer-large-4096-finetuned-triviaqa",
    "allenai/longformer-base-4096-extra.pos.embd.only",
    "allenai/longformer-large-4096-extra.pos.embd.only",
    # See all Longformer models at https://huggingface.co/models?filter=longformer
]


class TFLongformerSelfAttention(tf.keras.layers.Layer):
    def __init__(self, config, layer_id, **kwargs):
        super().__init__(**kwargs)

        if config.hidden_size % config.num_attention_heads != 0:
            raise ValueError(
                "The hidden size (%d) is not a multiple of the number of attention "
                "heads (%d)" % (config.hidden_size, config.num_attention_heads)
            )

        self.num_heads = config.num_attention_heads
        self.head_dim = int(config.hidden_size / config.num_attention_heads)
        self.embed_dim = config.hidden_size
        self.query = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="query",
        )
        self.key = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="key",
        )
        self.value = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="value",
        )

        # separate projection layers for tokens with global attention
        self.query_global = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="query_global",
        )
        self.key_global = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="key_global",
        )
        self.value_global = tf.keras.layers.Dense(
            self.embed_dim,
            kernel_initializer=get_initializer(config.initializer_range),
            name="value_global",
        )
        self.dropout = tf.keras.layers.Dropout(config.attention_probs_dropout_prob)
        self.global_dropout = tf.keras.layers.Dropout(config.attention_probs_dropout_prob)
        self.layer_id = layer_id
        attention_window = config.attention_window[self.layer_id]

        assert (
            attention_window % 2 == 0
        ), f"`attention_window` for layer {self.layer_id} has to be an even value. Given {attention_window}"
        assert (
            attention_window > 0
        ), f"`attention_window` for layer {self.layer_id} has to be positive. Given {attention_window}"

        self.one_sided_attn_window_size = attention_window // 2

    def call(
        self,
        inputs,
        training=False,
    ):
        """
        LongformerSelfAttention expects `len(hidden_states)` to be multiple of `attention_window`. Padding to
        `attention_window` happens in LongformerModel.forward to avoid redoing the padding on each layer.

        The `attention_mask` is changed in `BertModel.forward` from 0, 1, 2 to -ve: no attention

              0: local attention
            +ve: global attention

        """
        # retrieve input args
        (
            hidden_states,
            attention_mask,
            is_index_masked,
            is_index_global_attn,
            is_global_attn,
            output_attentions,
        ) = inputs

        # project hidden states
        query_vectors = self.query(hidden_states)
        key_vectors = self.key(hidden_states)
        value_vectors = self.value(hidden_states)
        batch_size, seq_len, embed_dim = shape_list(hidden_states)

        tf.debugging.assert_equal(
            embed_dim,
            self.embed_dim,
            message=f"hidden_states should have embed_dim = {self.embed_dim}, but has {embed_dim}",
        )

        # normalize query
        query_vectors /= tf.math.sqrt(tf.constant(self.head_dim, dtype=tf.dtypes.float32))
        query_vectors = tf.reshape(query_vectors, (batch_size, seq_len, self.num_heads, self.head_dim))
        key_vectors = tf.reshape(key_vectors, (batch_size, seq_len, self.num_heads, self.head_dim))

        # attn_probs = (batch_size, seq_len, num_heads, window*2+1)
        attn_scores = self._sliding_chunks_query_key_matmul(
            query_vectors, key_vectors, self.one_sided_attn_window_size
        )

        # diagonal mask with zeros everywhere and -inf inplace of padding
        diagonal_mask = self._sliding_chunks_query_key_matmul(
            tf.ones(shape_list(attention_mask), dtype=tf.float32),
            attention_mask,
            self.one_sided_attn_window_size,
        )

        # pad local attention probs
        attn_scores += diagonal_mask

        tf.debugging.assert_equal(
            shape_list(attn_scores),
            [batch_size, seq_len, self.num_heads, self.one_sided_attn_window_size * 2 + 1],
            message=f"attn_probs should be of size ({batch_size}, {seq_len}, {self.num_heads}, {self.one_sided_attn_window_size * 2 + 1}), but is of size {shape_list(attn_scores)}",
        )

        # compute global attn indices required through out forward fn
        (
            max_num_global_attn_indices,
            is_index_global_attn_nonzero,
            is_local_index_global_attn_nonzero,
            is_local_index_no_global_attn_nonzero,
        ) = self._get_global_attn_indices(is_index_global_attn)

        # this function is only relevant for global attention
        attn_scores = tf.cond(
            is_global_attn,
            lambda: self._concat_with_global_key_attn_probs(
                attn_scores=attn_scores,
                query_vectors=query_vectors,
                key_vectors=key_vectors,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
                is_local_index_no_global_attn_nonzero=is_local_index_no_global_attn_nonzero,
            ),
            lambda: attn_scores,
        )

        attn_probs = tf.nn.softmax(attn_scores, axis=-1)

        # softmax sometimes inserts NaN if all positions are masked, replace them with 0
        attn_probs = tf.where(
            tf.broadcast_to(is_index_masked[:, :, None, None], shape_list(attn_probs)),
            0.0,
            attn_probs,
        )

        # apply dropout
        attn_probs = self.dropout(attn_probs, training=training)
        value_vectors = tf.reshape(value_vectors, (batch_size, seq_len, self.num_heads, self.head_dim))

        # if global attention, compute sum of global and local attn
        attn_output = tf.cond(
            is_global_attn,
            lambda: self._compute_attn_output_with_global_indices(
                value_vectors=value_vectors,
                attn_probs=attn_probs,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
            ),
            lambda: self._sliding_chunks_matmul_attn_probs_value(
                attn_probs, value_vectors, self.one_sided_attn_window_size
            ),
        )

        tf.debugging.assert_equal(
            shape_list(attn_output),
            [batch_size, seq_len, self.num_heads, self.head_dim],
            message="Unexpected size",
        )

        attn_output = tf.reshape(attn_output, (batch_size, seq_len, embed_dim))

        # compute value for global attention and overwrite to attention output
        # TODO: remove the redundant computation
        attn_output = tf.cond(
            is_global_attn,
            lambda: self._compute_global_attn_output_from_hidden(
                attn_output=attn_output,
                hidden_states=hidden_states,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_no_global_attn_nonzero=is_local_index_no_global_attn_nonzero,
                is_index_masked=is_index_masked,
                training=training,
            ),
            lambda: attn_output,
        )

        # GLOBAL ATTN:
        # With global attention, return global attention probabilities only
        # batch_size x num_heads x max_num_global_attention_tokens x sequence_length
        # which is the attention weights from tokens with global attention to all tokens
        # It doesn't not return local attention
        # In case of variable number of global attention in the rows of a batch,
        # attn_probs are padded with -10000.0 attention scores
        # LOCAL ATTN:
        # without global attention, return local attention probabilities
        # batch_size x num_heads x sequence_length x window_size
        # which is the attention weights of every token attending to its neighbours
        attn_probs = tf.cond(
            is_global_attn,
            lambda: self._get_global_attn_probs(attn_probs, max_num_global_attn_indices),
            lambda: attn_probs,
        )

        outputs = (attn_output, attn_probs)

        return outputs

    @staticmethod
    def _get_global_attn_probs(attn_probs, max_num_global_attn_indices):
        # pad attn_probs to max length with 0.0 since global attn did not attend there
        attn_probs = tf.concat(
            [
                attn_probs[:, :, :, :max_num_global_attn_indices],
                tf.zeros_like(attn_probs)[:, :, :, max_num_global_attn_indices:],
            ],
            axis=-1,
        )
        return attn_probs

    def _sliding_chunks_query_key_matmul(self, query, key, window_overlap):
        """
        Matrix multiplication of query and key tensors using with a sliding window attention pattern. This
        implementation splits the input into overlapping chunks of size 2w (e.g. 512 for pretrained Longformer) with an
        overlap of size window_overlap
        """
        batch_size, seq_len, num_heads, head_dim = shape_list(query)

        tf.debugging.assert_equal(
            seq_len % (window_overlap * 2),

~~~

#### 9. bash

~~~
cd /testbed && sed -n 905,1245p src/transformers/modeling_tf_longformer.py
~~~

**Result 9**

~~~
exit code 0, 0.1s
            max_num_global_attn_indices,
            is_index_global_attn_nonzero,
            is_local_index_global_attn_nonzero,
            is_local_index_no_global_attn_nonzero,
        )

    def _concat_with_global_key_attn_probs(
        self,
        attn_scores,
        key_vectors,
        query_vectors,
        max_num_global_attn_indices,
        is_index_global_attn_nonzero,
        is_local_index_global_attn_nonzero,
        is_local_index_no_global_attn_nonzero,
    ):
        batch_size = shape_list(key_vectors)[0]

        # select global key vectors
        global_key_vectors = tf.gather_nd(key_vectors, is_index_global_attn_nonzero)

        # create only global key vectors
        key_vectors_only_global = tf.scatter_nd(
            is_local_index_global_attn_nonzero,
            global_key_vectors,
            shape=(
                batch_size,
                max_num_global_attn_indices,
                self.num_heads,
                self.head_dim,
            ),
        )

        # (batch_size, seq_len, num_heads, max_num_global_attn_indices)
        attn_probs_from_global_key = tf.einsum("blhd,bshd->blhs", query_vectors, key_vectors_only_global)

        # (batch_size, max_num_global_attn_indices, seq_len, num_heads)
        attn_probs_from_global_key_trans = tf.transpose(attn_probs_from_global_key, (0, 3, 1, 2))
        mask_shape = (shape_list(is_local_index_no_global_attn_nonzero)[0],) + tuple(
            shape_list(attn_probs_from_global_key_trans)[-2:]
        )
        mask = tf.ones(mask_shape) * -10000.0

        # scatter mask
        attn_probs_from_global_key_trans = tf.tensor_scatter_nd_update(
            attn_probs_from_global_key_trans,
            is_local_index_no_global_attn_nonzero,
            mask,
        )

        # (batch_size, seq_len, num_heads, max_num_global_attn_indices)
        attn_probs_from_global_key = tf.transpose(attn_probs_from_global_key_trans, (0, 2, 3, 1))

        # concat to attn_probs
        # (batch_size, seq_len, num_heads, extra attention count + 2*window+1)
        attn_scores = tf.concat((attn_probs_from_global_key, attn_scores), axis=-1)

        return attn_scores

    def _compute_attn_output_with_global_indices(
        self,
        value_vectors,
        attn_probs,
        max_num_global_attn_indices,
        is_index_global_attn_nonzero,
        is_local_index_global_attn_nonzero,
    ):
        batch_size = shape_list(attn_probs)[0]

        # cut local attn probs to global only
        attn_probs_only_global = attn_probs[:, :, :, :max_num_global_attn_indices]

        # select global value vectors
        global_value_vectors = tf.gather_nd(value_vectors, is_index_global_attn_nonzero)

        # create only global value vectors
        value_vectors_only_global = tf.scatter_nd(
            is_local_index_global_attn_nonzero,
            global_value_vectors,
            shape=(
                batch_size,
                max_num_global_attn_indices,
                self.num_heads,
                self.head_dim,
            ),
        )

        # compute attn output only global
        attn_output_only_global = tf.einsum("blhs,bshd->blhd", attn_probs_only_global, value_vectors_only_global)

        # reshape attn probs
        attn_probs_without_global = attn_probs[:, :, :, max_num_global_attn_indices:]

        # compute attn output with global
        attn_output_without_global = self._sliding_chunks_matmul_attn_probs_value(
            attn_probs_without_global, value_vectors, self.one_sided_attn_window_size
        )

        return attn_output_only_global + attn_output_without_global

    def _compute_global_attn_output_from_hidden(
        self,
        attn_output,
        hidden_states,
        max_num_global_attn_indices,
        is_local_index_global_attn_nonzero,
        is_index_global_attn_nonzero,
        is_local_index_no_global_attn_nonzero,
        is_index_masked,
        training,
    ):
        batch_size, seq_len = shape_list(hidden_states)[:2]

        # prepare global hidden states
        global_attn_hidden_states = tf.gather_nd(hidden_states, is_index_global_attn_nonzero)
        global_attn_hidden_states = tf.scatter_nd(
            is_local_index_global_attn_nonzero,
            global_attn_hidden_states,
            shape=(batch_size, max_num_global_attn_indices, self.embed_dim),
        )

        # global key, query, value
        global_query_vectors_only_global = self.query_global(global_attn_hidden_states)
        global_key_vectors = self.key_global(hidden_states)
        global_value_vectors = self.value_global(hidden_states)

        # normalize
        global_query_vectors_only_global /= tf.math.sqrt(tf.constant(self.head_dim, dtype=tf.dtypes.float32))
        global_query_vectors_only_global = self.reshape_and_transpose(global_query_vectors_only_global, batch_size)
        global_key_vectors = self.reshape_and_transpose(global_key_vectors, batch_size)
        global_value_vectors = self.reshape_and_transpose(global_value_vectors, batch_size)

        # compute attn scores
        global_attn_scores = tf.matmul(global_query_vectors_only_global, global_key_vectors, transpose_b=True)

        tf.debugging.assert_equal(
            shape_list(global_attn_scores),
            [batch_size * self.num_heads, max_num_global_attn_indices, seq_len],
            message=f"global_attn_scores have the wrong size. Size should be {(batch_size * self.num_heads, max_num_global_attn_indices, seq_len)}, but is {shape_list(global_attn_scores)}.",
        )

        global_attn_scores = tf.reshape(
            global_attn_scores,
            (batch_size, self.num_heads, max_num_global_attn_indices, seq_len),
        )
        global_attn_scores_trans = tf.transpose(global_attn_scores, (0, 2, 1, 3))
        mask_shape = (shape_list(is_local_index_no_global_attn_nonzero)[0],) + tuple(
            shape_list(global_attn_scores_trans)[-2:]
        )
        global_attn_mask = tf.ones(mask_shape) * -10000.0

        # scatter mask
        global_attn_scores_trans = tf.tensor_scatter_nd_update(
            global_attn_scores_trans,
            is_local_index_no_global_attn_nonzero,
            global_attn_mask,
        )
        global_attn_scores = tf.transpose(global_attn_scores_trans, (0, 2, 1, 3))

        # mask global attn scores
        attn_mask = tf.broadcast_to(is_index_masked[:, None, None, :], shape_list(global_attn_scores))
        global_attn_scores = tf.where(attn_mask, -10000.0, global_attn_scores)
        global_attn_scores = tf.reshape(
            global_attn_scores,
            (batch_size * self.num_heads, max_num_global_attn_indices, seq_len),
        )

        # compute global attn probs
        global_attn_probs_float = tf.nn.softmax(global_attn_scores, axis=-1)

        # dropout
        global_attn_probs = self.global_dropout(global_attn_probs_float, training=training)

        # global attn output
        global_attn_output = tf.matmul(global_attn_probs, global_value_vectors)

        tf.debugging.assert_equal(
            shape_list(global_attn_output),
            [batch_size * self.num_heads, max_num_global_attn_indices, self.head_dim],
            message=f"global_attn_output tensor has the wrong size. Size should be {(batch_size * self.num_heads, max_num_global_attn_indices, self.head_dim)}, but is {shape_list(global_attn_output)}.",
        )

        global_attn_output = tf.reshape(
            global_attn_output,
            (batch_size, self.num_heads, max_num_global_attn_indices, self.head_dim),
        )

        # get only non zero global attn output
        nonzero_global_attn_output = tf.gather_nd(
            tf.transpose(global_attn_output, (0, 2, 1, 3)),
            is_local_index_global_attn_nonzero,
        )
        nonzero_global_attn_output = tf.reshape(
            nonzero_global_attn_output,
            (shape_list(is_local_index_global_attn_nonzero)[0], -1),
        )

        # overwrite values with global attention
        attn_output = tf.tensor_scatter_nd_update(
            attn_output, is_index_global_attn_nonzero, nonzero_global_attn_output
        )

        return attn_output

    def reshape_and_transpose(self, vector, batch_size):
        return tf.reshape(
            tf.transpose(
                tf.reshape(vector, (batch_size, -1, self.num_heads, self.head_dim)),
                (0, 2, 1, 3),
            ),
            (batch_size * self.num_heads, -1, self.head_dim),
        )


class TFLongformerAttention(tf.keras.layers.Layer):
    def __init__(self, config, layer_id=0, **kwargs):
        super().__init__(**kwargs)

        self.self_attention = TFLongformerSelfAttention(config, layer_id, name="self")
        self.dense_output = TFLongformerSelfOutput(config, name="output")

    def prune_heads(self, heads):
        raise NotImplementedError

    def call(self, inputs, training=False):
        (
            hidden_states,
            attention_mask,
            is_index_masked,
            is_index_global_attn,
            is_global_attn,
            output_attentions,
        ) = inputs

        self_outputs = self.self_attention(
            [hidden_states, attention_mask, is_index_masked, is_index_global_attn, is_global_attn, output_attentions],
            training=training,
        )
        attention_output = self.dense_output(self_outputs[0], hidden_states, training=training)
        outputs = (attention_output,) + self_outputs[1:]

        return outputs


class TFLongformerLayer(tf.keras.layers.Layer):
    def __init__(self, config, layer_id=0, **kwargs):
        super().__init__(**kwargs)

        self.attention = TFLongformerAttention(config, layer_id, name="attention")
        self.intermediate = TFLongformerIntermediate(config, name="intermediate")
        self.longformer_output = TFLongformerOutput(config, name="output")

    def call(self, inputs, training=False):
        (
            hidden_states,
            attention_mask,
            is_index_masked,
            is_index_global_attn,
            is_global_attn,
            output_attentions,
        ) = inputs

        attention_outputs = self.attention(
            [hidden_states, attention_mask, is_index_masked, is_index_global_attn, is_global_attn, output_attentions],
            training=training,
        )
        attention_output = attention_outputs[0]
        intermediate_output = self.intermediate(attention_output)
        layer_output = self.longformer_output(intermediate_output, attention_output, training=training)
        outputs = (layer_output,) + attention_outputs[1:]  # add attentions if we output them

        return outputs


class TFLongformerEncoder(tf.keras.layers.Layer):
    def __init__(self, config, **kwargs):
        super().__init__(**kwargs)

        self.output_hidden_states = config.output_hidden_states
        self.output_attentions = config.output_attentions
        self.layer = [
            TFLongformerLayer(config, i, name="layer_._{}".format(i)) for i in range(config.num_hidden_layers)
        ]

    def call(
        self,
        hidden_states,
        attention_mask=None,
        head_mask=None,
        padding_len=0,
        is_index_masked=None,
        is_index_global_attn=None,
        is_global_attn=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
        training=False,
    ):
        all_hidden_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None

        for i, layer_module in enumerate(self.layer):
            if output_hidden_states:
                hidden_states_to_add = hidden_states[:, :-padding_len] if padding_len > 0 else hidden_states
                all_hidden_states = all_hidden_states + (hidden_states_to_add,)

            layer_outputs = layer_module(
                [
                    hidden_states,
                    attention_mask,
                    is_index_masked,
                    is_index_global_attn,
                    is_global_attn,
                    output_attentions,
                ],
                training=training,
            )
            hidden_states = layer_outputs[0]

            if output_attentions:
                all_attentions = all_attentions + (tf.transpose(layer_outputs[1], (0, 2, 1, 3)),)

        # Add last layer
        if output_hidden_states:
            hidden_states_to_add = hidden_states[:, :-padding_len] if padding_len > 0 else hidden_states
            all_hidden_states = all_hidden_states + (hidden_states_to_add,)

        if not return_dict:
            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)

        return TFBaseModelOutput(
            last_hidden_state=hidden_states,
            hidden_states=all_hidden_states,
            attentions=all_attentions,
        )


@keras_serializable
class TFLongformerMainLayer(tf.keras.layers.Layer):
    config_class = LongformerConfig


~~~

#### 10. bash

~~~
cd /testbed && sed -n 1245,1480p src/transformers/modeling_tf_longformer.py; sed -n 1605,1860p src/transformers/modeling_tf_longformer.py
~~~

**Result 10**

~~~
exit code 0, 0.1s

    def __init__(self, config, **kwargs):
        super().__init__(**kwargs)

        if isinstance(config.attention_window, int):
            assert config.attention_window % 2 == 0, "`config.attention_window` has to be an even value"
            assert config.attention_window > 0, "`config.attention_window` has to be positive"
            config.attention_window = [config.attention_window] * config.num_hidden_layers  # one value per layer
        else:
            assert len(config.attention_window) == config.num_hidden_layers, (
                "`len(config.attention_window)` should equal `config.num_hidden_layers`. "
                f"Expected {config.num_hidden_layers}, given {len(config.attention_window)}"
            )

        self.num_hidden_layers = config.num_hidden_layers
        self.initializer_range = config.initializer_range
        self.output_attentions = config.output_attentions
        self.output_hidden_states = config.output_hidden_states
        self.return_dict = config.use_return_dict
        self.pad_token_id = config.pad_token_id
        self.attention_window = config.attention_window
        self.embeddings = TFLongformerEmbeddings(config, name="embeddings")
        self.encoder = TFLongformerEncoder(config, name="encoder")
        self.pooler = TFLongformerPooler(config, name="pooler")

    def get_input_embeddings(self):
        return self.embeddings

    def set_input_embeddings(self, value):
        self.embeddings.word_embeddings = value
        self.embeddings.vocab_size = value.shape[0]

    def _prune_heads(self, heads_to_prune):
        """
        Prunes heads of the model. heads_to_prune: dict of {layer_num: list of heads to prune in this layer} See base
        class PreTrainedModel
        """
        raise NotImplementedError

    def call(
        self,
        inputs,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
        training=False,
    ):
        if isinstance(inputs, (tuple, list)):
            input_ids = inputs[0]
            attention_mask = inputs[1] if len(inputs) > 1 else attention_mask
            global_attention_mask = inputs[2] if len(inputs) > 2 else attention_mask
            token_type_ids = inputs[3] if len(inputs) > 3 else token_type_ids
            position_ids = inputs[4] if len(inputs) > 4 else position_ids
            inputs_embeds = inputs[5] if len(inputs) > 5 else inputs_embeds
            output_attentions = inputs[6] if len(inputs) > 6 else output_attentions
            output_hidden_states = inputs[7] if len(inputs) > 7 else output_hidden_states
            return_dict = inputs[8] if len(inputs) > 8 else return_dict
            assert len(inputs) <= 9, "Too many inputs."
        elif isinstance(inputs, (dict, BatchEncoding)):
            input_ids = inputs.get("input_ids")
            attention_mask = inputs.get("attention_mask", attention_mask)
            global_attention_mask = inputs.get("global_attention_mask", global_attention_mask)
            token_type_ids = inputs.get("token_type_ids", token_type_ids)
            position_ids = inputs.get("position_ids", position_ids)
            inputs_embeds = inputs.get("inputs_embeds", inputs_embeds)
            output_attentions = inputs.get("output_attentions", output_attentions)
            output_hidden_states = inputs.get("output_hidden_states", output_hidden_states)
            return_dict = inputs.get("return_dict", return_dict)
            assert len(inputs) <= 9, "Too many inputs."
        else:
            input_ids = inputs

        output_attentions = output_attentions if output_attentions is not None else self.output_attentions
        output_hidden_states = output_hidden_states if output_hidden_states is not None else self.output_hidden_states
        return_dict = return_dict if return_dict is not None else self.return_dict

        if input_ids is not None and inputs_embeds is not None:
            raise ValueError("You cannot specify both input_ids and inputs_embeds at the same time")
        elif input_ids is not None:
            input_shape = shape_list(input_ids)
        elif inputs_embeds is not None:
            input_shape = shape_list(inputs_embeds)[:-1]
        else:
            raise ValueError("You have to specify either input_ids or inputs_embeds")

        if attention_mask is None:
            attention_mask = tf.fill(input_shape, 1)
        if token_type_ids is None:
            token_type_ids = tf.fill(input_shape, 0)

        # merge `global_attention_mask` and `attention_mask`
        if global_attention_mask is not None:
            attention_mask = self._merge_to_attention_mask(attention_mask, global_attention_mask)

        (
            padding_len,
            input_ids,
            attention_mask,
            token_type_ids,
            position_ids,
            inputs_embeds,
        ) = self._pad_to_window_size(
            input_ids=input_ids,
            attention_mask=attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            pad_token_id=self.pad_token_id,
        )

        # is index masked or global attention
        is_index_masked = tf.math.less(attention_mask, 1)
        is_index_global_attn = tf.math.greater(attention_mask, 1)
        is_global_attn = tf.math.reduce_any(is_index_global_attn)

        # We create a 3D attention mask from a 2D tensor mask.
        # Sizes are [batch_size, to_seq_length, 1, 1]
        # So we can broadcast to [batch_size, num_heads, from_seq_length, to_seq_length]
        # this attention mask is more simple than the triangular masking of causal attention
        # used in OpenAI GPT, we just need to prepare the broadcast dimension here.
        extended_attention_mask = attention_mask[:, :, tf.newa
...[5324 characters omitted]...
r self-attention combines a local (sliding window) and global
    attention to extend to long documents without the O(n^2) increase in memory and compute.

    The self-attention module :obj:`TFLongformerSelfAttention` implemented here supports the combination of local and
    global attention but it lacks support for autoregressive attention and dilated attention. Autoregressive and
    dilated attention are more relevant for autoregressive language modeling than finetuning on downstream tasks.
    Future release will add support for autoregressive attention, but the support for dilated attention requires a
    custom CUDA kernel to be memory and compute efficient.

    """

    def __init__(self, config, *inputs, **kwargs):
        super().__init__(config, *inputs, **kwargs)

        self.longformer = TFLongformerMainLayer(config, name="longformer")

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    def call(self, inputs, **kwargs):
        outputs = self.longformer(inputs, **kwargs)

        return outputs


@add_start_docstrings(
    """Longformer Model with a `language modeling` head on top. """,
    LONGFORMER_START_DOCSTRING,
)
class TFLongformerForMaskedLM(TFLongformerPreTrainedModel, TFMaskedLanguageModelingLoss):

    authorized_missing_keys = [r"pooler"]

    def __init__(self, config, *inputs, **kwargs):
        super().__init__(config, *inputs, **kwargs)

        self.longformer = TFLongformerMainLayer(config, name="longformer")
        self.lm_head = TFLongformerLMHead(config, self.longformer.embeddings, name="lm_head")

    def get_output_embeddings(self):
        return self.lm_head.decoder

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="allenai/longformer-base-4096",
        output_type=TFMaskedLMOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def call(
        self,
        inputs=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
        labels=None,
        training=False,
    ):
        r"""
        labels (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
            Labels for computing the masked language modeling loss. Indices should be in ``[-100, 0, ...,
            config.vocab_size]`` (see ``input_ids`` docstring) Tokens with indices set to ``-100`` are ignored
            (masked), the loss is only computed for the tokens with labels in ``[0, ..., config.vocab_size]``
        """
        return_dict = return_dict if return_dict is not None else self.longformer.return_dict

        if isinstance(inputs, (tuple, list)):
            labels = inputs[9] if len(inputs) > 9 else labels

            if len(inputs) > 9:
                inputs = inputs[:9]
        elif isinstance(inputs, (dict, BatchEncoding)):
            labels = inputs.pop("labels", labels)

        outputs = self.longformer(
            inputs,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
            training=training,
        )
        sequence_output = outputs[0]
        prediction_scores = self.lm_head(sequence_output, training=training)
        loss = None if labels is None else self.compute_loss(labels, prediction_scores)

        if not return_dict:
            output = (prediction_scores,) + outputs[2:]

            return ((loss,) + output) if loss is not None else output

        return TFMaskedLMOutput(
            loss=loss,
            logits=prediction_scores,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )


@add_start_docstrings(
    """
    Longformer Model with a span classification head on top for extractive question-answering tasks like SQuAD /
    TriviaQA (a linear layer on top of the hidden-states output to compute `span start logits` and `span end logits`).
    """,
    LONGFORMER_START_DOCSTRING,
)
class TFLongformerForQuestionAnswering(TFLongformerPreTrainedModel, TFQuestionAnsweringLoss):

    authorized_missing_keys = [r"pooler"]

    def __init__(self, config, *inputs, **kwargs):
        super().__init__(config, *inputs, **kwargs)

        self.num_labels = config.num_labels
        self.longformer = TFLongformerMainLayer(config, name="longformer")
        self.qa_outputs = tf.keras.layers.Dense(
            config.num_labels,
            kernel_initializer=get_initializer(config.initializer_range),
            name="qa_outputs",
        )

    @add_start_docstrings_to_model_forward(LONGFORMER_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="allenai/longformer-large-4096-finetuned-triviaqa",
        output_type=TFQuestionAnsweringModelOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def call(
        self,
        inputs=None,
        attention_mask=None,
        global_attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
        start_positions=None,
        end_positions=None,
        training=False,
    ):
        r"""
        start_positions (:obj:`tf.Tensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for position (index) of the start of the labelled span for computing the token classification loss.
            Positions are clamped to the length of the sequence (`sequence_length`). Position outside of the sequence
            are not taken into account for computing the loss.
        end_positions (:obj:`tf.Tensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for position (index) of the end of the labelled span for computing the token classification loss.
            Positions are clamped to the length of the sequence (`sequence_length`). Position outside of the sequence
            are not taken into account for computing the loss.
        """
        return_dict = return_dict if return_dict is not None else self.longformer.return_dict

        if isinstance(inputs, (tuple, list)):
            input_ids = inputs[0]
            global_attention_mask = inputs[2]
            start_positions = inputs[9] if len(inputs) > 9 else start_positions
            end_positions = inputs[10] if len(inputs) > 10 else end_positions
            if len(inputs) > 9:
                inputs = inputs[:9]
        elif isinstance(inputs, (dict, BatchEncoding)):
            input_ids = inputs.get("input_ids", inputs)
            global_attention_mask = inputs.get("global_attention_mask", global_attention_mask)
            start_positions = inputs.pop("start_positions", start_positions)
            end_positions = inputs.pop("end_positions", start_positions)
        else:
            input_ids = inputs

        # set global attention on question tokens
        if global_attention_mask is None and input_ids is not None:
            if input_ids is None:
                logger.warning(
                    "It is not possible to automatically generate the `global_attention_mask`. Please make sure that it is correctly set."
                )
            elif tf.where(input_ids == self.config.sep_token_id).shape[0] != 3 * input_ids.shape[0]:
                logger.warning(
                    f"There should be exactly three separator tokens: {self.config.sep_token_id} in every sample for questions answering. You might also consider to set `global_attention_mask` manually in the forward function to avoid this. This is most likely an error."
                )
            else:
                logger.info("Initializing global attention on question tokens...")
                # put global attention on all tokens until `config.sep_token_id` is reached
                sep_token_indices = tf.where(input_ids == self.config.sep_token_id)
                global_attention_mask = _compute_global_attention_mask(shape_list(input_ids), sep_token_indices)

        outputs = self.longformer(
            inputs,
            attention_mask=attention_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
            position_ids=position_ids,
            inputs_embeds=inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
            training=training,
        )
        sequence_output = outputs[0]
        logits = self.qa_outputs(sequence_output)
        start_logits, end_logits = tf.split(logits, 2, axis=-1)
        start_logits = tf.squeeze(start_logits, axis=-1)
        end_logits = tf.squeeze(end_logits, axis=-1)
        loss = None

        if start_positions is not None and end_positions is not None:
            labels = {"start_position": start_positions}
            labels["end_position"] = end_positions
            loss = self.compute_loss(labels, (start_logits, end_logits))

        if not return_dict:
            output = (start_logits, end_logits) + outputs[2:]

            return ((loss,) + output) if loss is not None else output

        return TFQuestionAnsweringModelOutput(
            loss=loss,
            start_logits=start_logits,
            end_logits=end_logits,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )

~~~

#### 11. bash

~~~
cd /testbed && sed -n 40,345p tests/test_modeling_longformer.py
~~~

**Result 11**

~~~
exit code 0, 0.1s

class LongformerModelTester:
    def __init__(
        self,
        parent,
    ):
        self.parent = parent
        self.batch_size = 13
        self.seq_length = 7
        self.is_training = True
        self.use_input_mask = True
        self.use_token_type_ids = True
        self.use_labels = True
        self.vocab_size = 99
        self.hidden_size = 32
        self.num_hidden_layers = 5
        self.num_attention_heads = 4
        self.intermediate_size = 37
        self.hidden_act = "gelu"
        self.hidden_dropout_prob = 0.1
        self.attention_probs_dropout_prob = 0.1
        self.max_position_embeddings = 512
        self.type_vocab_size = 16
        self.type_sequence_label_size = 2
        self.initializer_range = 0.02
        self.num_labels = 3
        self.num_choices = 4
        self.scope = None
        self.attention_window = 4

        # `ModelTesterMixin.test_attention_outputs` is expecting attention tensors to be of size
        # [num_attention_heads, encoder_seq_length, encoder_key_length], but LongformerSelfAttention
        # returns attention of shape [num_attention_heads, encoder_seq_length, self.attention_window + 1]
        # because its local attention only attends to `self.attention_window + 1` locations
        self.key_length = self.attention_window + 1

        # because of padding `encoder_seq_length`, is different from `seq_length`. Relevant for
        # the `test_attention_outputs` and `test_hidden_states_output` tests
        self.encoder_seq_length = (
            self.seq_length + (self.attention_window - self.seq_length % self.attention_window) % self.attention_window
        )

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

        input_mask = None
        if self.use_input_mask:
            input_mask = random_attention_mask([self.batch_size, self.seq_length])

        token_type_ids = None
        if self.use_token_type_ids:
            token_type_ids = ids_tensor([self.batch_size, self.seq_length], self.type_vocab_size)

        sequence_labels = None
        token_labels = None
        choice_labels = None
        if self.use_labels:
            sequence_labels = ids_tensor([self.batch_size], self.type_sequence_label_size)
            token_labels = ids_tensor([self.batch_size, self.seq_length], self.num_labels)
            choice_labels = ids_tensor([self.batch_size], self.num_choices)

        config = LongformerConfig(
            vocab_size=self.vocab_size,
            hidden_size=self.hidden_size,
            num_hidden_layers=self.num_hidden_layers,
            num_attention_heads=self.num_attention_heads,
            intermediate_size=self.intermediate_size,
            hidden_act=self.hidden_act,
            hidden_dropout_prob=self.hidden_dropout_prob,
            attention_probs_dropout_prob=self.attention_probs_dropout_prob,
            max_position_embeddings=self.max_position_embeddings,
            type_vocab_size=self.type_vocab_size,
            initializer_range=self.initializer_range,
            attention_window=self.attention_window,
            return_dict=True,
        )

        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels

    def create_and_check_attention_mask_determinism(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = LongformerModel(config=config)
        model.to(torch_device)
        model.eval()

        attention_mask = torch.ones(input_ids.shape, dtype=torch.long, device=torch_device)
        output_with_mask = model(input_ids, attention_mask=attention_mask)["last_hidden_state"]
        output_without_mask = model(input_ids)["last_hidden_state"]
        self.parent.assertTrue(torch.allclose(output_with_mask[0, 0, :5], output_without_mask[0, 0, :5], atol=1e-4))

    def create_and_check_longformer_model(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = LongformerModel(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)
        result = model(input_ids, token_type_ids=token_type_ids)
        result = model(input_ids)
        self.parent.assertEqual(result.last_hidden_state.shape, (self.batch_size, self.seq_length, self.hidden_size))
        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, self.hidden_size))

    def create_and_check_longformer_model_with_global_attention_mask(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = LongformerModel(config=config)
        model.to(torch_device)
        model.eval()
        global_attention_mask = input_mask.clone()
        global_attention_mask[:, input_mask.shape[-1] // 2] = 0
        global_attention_mask = global_attention_mask.to(torch_device)

        result = model(
            input_ids,
            attention_mask=input_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
        )
        result = model(input_ids, token_type_ids=token_type_ids, global_attention_mask=global_attention_mask)
        result = model(input_ids, global_attention_mask=global_attention_mask)

        self.parent.assertEqual(result.last_hidden_state.shape, (self.batch_size, self.seq_length, self.hidden_size))
        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, self.hidden_size))

    def create_and_check_longformer_for_masked_lm(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = LongformerForMaskedLM(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.vocab_size))

    def create_and_check_longformer_for_question_answering(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = LongformerForQuestionAnswering(config=config)
        model.to(torch_device)
        model.eval()
        result = model(
            input_ids,
            attention_mask=input_mask,
            global_attention_mask=input_mask,
            token_type_ids=token_type_ids,
            start_positions=sequence_labels,
            end_positions=sequence_labels,
        )
        self.parent.assertEqual(result.start_logits.shape, (self.batch_size, self.seq_length))
        self.parent.assertEqual(result.end_logits.shape, (self.batch_size, self.seq_length))

    def create_and_check_longformer_for_sequence_classification(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.num_labels = self.num_labels
        model = LongformerForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=sequence_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.num_labels))

    def create_and_check_longformer_for_token_classification(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.num_labels = self.num_labels
        model = LongformerForTokenClassification(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.num_labels))

    def create_and_check_longformer_for_multiple_choice(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.num_choices = self.num_choices
        model = LongformerForMultipleChoice(config=config)
        model.to(torch_device)
        model.eval()
        multiple_choice_inputs_ids = input_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        multiple_choice_token_type_ids = token_type_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        multiple_choice_input_mask = input_mask.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        multiple_choice_input_mask = input_mask.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        result = model(
            multiple_choice_inputs_ids,
            attention_mask=multiple_choice_input_mask,
            global_attention_mask=multiple_choice_input_mask,
            token_type_ids=multiple_choice_token_type_ids,
            labels=choice_labels,
        )
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.num_choices))

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = config_and_inputs
        global_attention_mask = torch.zeros_like(input_ids)
        inputs_dict = {
            "input_ids": input_ids,
            "token_type_ids": token_type_ids,
            "attention_mask": input_mask,
            "global_attention_mask": global_attention_mask,
        }
        return config, inputs_dict

    def prepare_config_and_inputs_for_question_answering(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = config_and_inputs

        # Replace sep_token_id by some random id
        input_ids[input_ids == config.sep_token_id] = torch.randint(0, config.vocab_size, (1,)).item()
        # Make sure there are exactly three sep_token_id
        input_ids[:, -3:] = config.sep_token_id
        input_mask = torch.ones_like(input_ids)

        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels


@require_torch
class LongformerModelTest(ModelTesterMixin, unittest.TestCase):
    test_pruning = False  # pruning is not supported
    test_headmasking = False  # head masking is not supported
    test_torchscript = False

    all_model_classes = (
        (
            LongformerModel,
            LongformerForMaskedLM,
            LongformerForSequenceClassification,
            LongformerForQuestionAnswering,
            LongformerForTokenClassification,
            LongformerForMultipleChoice,
        )
        if is_torch_available()
        else ()
    )

    def setUp(self):
        self.model_tester = LongformerModelTester(self)
        self.config_tester = ConfigTester(self, config_class=LongformerConfig, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_longformer_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_model(*config_and_inputs)

    def test_longformer_model_attention_mask_determinism(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_attention_mask_determinism(*config_and_inputs)

    def test_longformer_model_global_attention_mask(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_model_with_global_attention_mask(*config_and_inputs)

    def test_longformer_for_masked_lm(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_for_masked_lm(*config_and_inputs)

    def test_longformer_for_question_answering(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs_for_question_answering()
        self.model_tester.create_and_check_longformer_for_question_answering(*config_and_inputs)

    def test_for_sequence_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_for_sequence_classification(*config_and_inputs)

    def test_for_token_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_for_token_classification(*config_and_inputs)

    def test_for_multiple_choice(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_for_multiple_choice(*config_and_inputs)


@require_torch
@require_sentencepiece
@require_tokenizers
class LongformerModelIntegrationTest(unittest.TestCase):
    def _get_hidden_states(self):
        return torch.tensor(
            [
                [
                    [
                        4.98332758e-01,
                        2.69175139e00,
                        -7.08081422e-03,
                        1.04915401e00,
                        -1.83476661e00,
                        7.67220476e-01,

~~~

#### 12. bash

~~~
cd /testbed && sed -n 470,535p tests/test_modeling_longformer.py; sed -n 28,315p tests/test_modeling_tf_longformer.py;  sed -n 436,500p tests/test_modeling_tf_longformer.py
~~~

**Result 12**

~~~
exit code 0, 0.2s
        LongformerSelfAttention._mask_invalid_locations(hid_states_4, 2)
        self.assertTrue(torch.isinf(hid_states_4).sum().item() == 12)

    def test_layer_local_attn(self):
        model = LongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny")
        model.eval()
        layer = model.encoder.layer[0].attention.self.to(torch_device)
        hidden_states = self._get_hidden_states()
        batch_size, seq_length, hidden_size = hidden_states.size()
        attention_mask = torch.zeros((batch_size, 1, 1, seq_length), dtype=torch.float32, device=torch_device)
        attention_mask[:, :, :, -2:] = -10000
        output_hidden_states = layer(hidden_states, attention_mask)[0]

        self.assertTrue(output_hidden_states.shape, (1, 4, 8))
        self.assertTrue(
            torch.allclose(
                output_hidden_states[0, 1],
                torch.tensor(
                    [0.0019, 0.0122, -0.0171, -0.0256, -0.0300, 0.0173, -0.0115, 0.0048],
                    dtype=torch.float32,
                    device=torch_device,
                ),
                atol=1e-3,
            )
        )

    def test_layer_global_attn(self):
        model = LongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny")
        model.eval()
        layer = model.encoder.layer[0].attention.self.to(torch_device)
        hidden_states = torch.cat([self._get_hidden_states(), self._get_hidden_states() - 0.5], dim=0)
        batch_size, seq_length, hidden_size = hidden_states.size()
        attention_mask = torch.zeros((batch_size, 1, 1, seq_length), dtype=torch.float32, device=torch_device)

        # create attn mask
        attention_mask[0, :, :, -2:] = 10000.0
        attention_mask[0, :, :, -1:] = -10000.0
        attention_mask[1, :, :, 1:] = 10000.0
        output_hidden_states = layer(hidden_states, attention_mask)[0]

        self.assertTrue(output_hidden_states.shape, (2, 4, 8))

        self.assertTrue(
            torch.allclose(
                output_hidden_states[0, 2],
                torch.tensor(
                    [-0.0651, -0.0393, 0.0309, -0.0342, -0.0066, -0.0155, -0.0209, -0.0494],
                    dtype=torch.float32,
                    device=torch_device,
                ),
                atol=1e-3,
            )
        )

        self.assertTrue(
            torch.allclose(
                output_hidden_states[1, -2],
                torch.tensor(
                    [-0.0405, -0.0384, 0.0396, -0.0374, -0.0341, 0.0136, 0.0014, -0.0571],
                    dtype=torch.float32,
                    device=torch_device,
                ),
                atol=1e-3,
            )
        )


    from transformers import (
        LongformerConfig,
        TFLongformerForMaskedLM,
        TFLongformerForQuestionAnswering,
        TFLongformerModel,
        TFLongformerSelfAttention,
    )

    def shape_list(x):
        """
        copied from transformers.modeling_tf_utils
        """
        static = x.shape.as_list()
        dynamic = tf.shape(x)
        return [dynamic[i] if s is None else s for i, s in enumerate(static)]


class TFLongformerModelTester:
    def __init__(
        self,
        parent,
    ):
        self.parent = parent
        self.batch_size = 13
        self.seq_length = 7
        self.is_training = True
        self.use_input_mask = True
        self.use_token_type_ids = True
        self.use_labels = True
        self.vocab_size = 99
        self.hidden_size = 32
        self.num_hidden_layers = 5
        self.num_attention_heads = 4
        self.intermediate_size = 37
        self.hidden_act = "gelu"
        self.hidden_dropout_prob = 0.1
        self.attention_probs_dropout_prob = 0.1
        self.max_position_embeddings = 512
        self.type_vocab_size = 16
        self.type_sequence_label_size = 2
        self.initializer_range = 0.02
        self.num_labels = 3
        self.num_choices = 4
        self.scope = None
        self.attention_window = 4

        # `ModelTesterMixin.test_attention_outputs` is expecting attention tensors to be of size
        # [num_attention_heads, encoder_seq_length, encoder_key_length], but TFLongformerSelfAttention
        # returns attention of shape [num_attention_heads, encoder_seq_length, self.attention_window + 1]
        # because its local attention only attends to `self.attention_window` and one before and one after
        self.key_length = self.attention_window + 2

        # because of padding `encoder_seq_length`, is different from `seq_length`. Relevant for
        # the `test_attention_outputs` and `test_hidden_states_output` tests
        self.encoder_seq_length = (
            self.seq_length + (self.attention_window - self.seq_length % self.attention_window) % self.attention_window
        )

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

        input_mask = None
        if self.use_input_mask:
            input_mask = ids_tensor([self.batch_size, self.seq_length], vocab_size=2)

        token_type_ids = None
        if self.use_token_type_ids:
            token_type_ids = ids_tensor([self.batch_size, self.seq_length], self.type_vocab_size)

        sequence_labels = None
        token_labels = None
        choice_labels = None
        if self.use_labels:
            sequence_labels = ids_tensor([self.batch_size], self.type_sequence_label_size)
            token_labels = ids_tensor([self.batch_size, self.seq_length], self.num_labels)
            choice_labels = ids_tensor([self.batch_size], self.num_choices)

        config = LongformerConfig(
            vocab_size=self.vocab_size,
            hidden_size=self.hidden_size,
            num_hidden_layers=self.num_hidden_layers,
            num_attention_heads=self.num_attention_heads,
            intermediate_size=self.intermediate_size,
            hidden_act=self.hidden_act,
            hidden_dropout_prob=self.hidden_dropo
...[1619 characters omitted]...
t"]), [self.batch_size, self.seq_length, self.hidden_size]
        )
        self.parent.assertListEqual(shape_list(result["pooled_output"]), [self.batch_size, self.hidden_size])

    def create_and_check_longformer_model_with_global_attention_mask(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = TFLongformerModel(config=config)
        half_input_mask_length = shape_list(input_mask)[-1] // 2
        global_attention_mask = tf.concat(
            [
                tf.zeros_like(input_mask)[:, :half_input_mask_length],
                tf.ones_like(input_mask)[:, half_input_mask_length:],
            ],
            axis=-1,
        )

        sequence_output, pooled_output = model(
            input_ids,
            attention_mask=input_mask,
            global_attention_mask=global_attention_mask,
            token_type_ids=token_type_ids,
        )
        sequence_output, pooled_output = model(
            input_ids, token_type_ids=token_type_ids, global_attention_mask=global_attention_mask
        )
        sequence_output, pooled_output = model(input_ids, global_attention_mask=global_attention_mask)

        result = {
            "sequence_output": sequence_output,
            "pooled_output": pooled_output,
        }
        self.parent.assertListEqual(
            shape_list(result["sequence_output"]), [self.batch_size, self.seq_length, self.hidden_size]
        )
        self.parent.assertListEqual(shape_list(result["pooled_output"]), [self.batch_size, self.hidden_size])

    def create_and_check_longformer_for_masked_lm(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = TFLongformerForMaskedLM(config=config)
        loss, prediction_scores = model(
            input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels
        )
        result = {
            "loss": loss,
            "prediction_scores": prediction_scores,
        }
        self.parent.assertListEqual(
            shape_list(result["prediction_scores"]), [self.batch_size, self.seq_length, self.vocab_size]
        )

    def create_and_check_longformer_for_question_answering(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = TFLongformerForQuestionAnswering(config=config)
        loss, start_logits, end_logits = model(
            input_ids,
            attention_mask=input_mask,
            token_type_ids=token_type_ids,
            start_positions=sequence_labels,
            end_positions=sequence_labels,
        )
        result = {
            "loss": loss,
            "start_logits": start_logits,
            "end_logits": end_logits,
        }
        self.parent.assertListEqual(shape_list(result["start_logits"]), [self.batch_size, self.seq_length])
        self.parent.assertListEqual(shape_list(result["end_logits"]), [self.batch_size, self.seq_length])

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = config_and_inputs

        # global attention mask has to be partly defined
        # to trace all weights
        global_attention_mask = tf.concat(
            [tf.zeros_like(input_ids)[:, :-1], tf.ones_like(input_ids)[:, -1:]],
            axis=-1,
        )

        inputs_dict = {
            "input_ids": input_ids,
            "token_type_ids": token_type_ids,
            "attention_mask": input_mask,
            "global_attention_mask": global_attention_mask,
        }
        return config, inputs_dict

    def prepare_config_and_inputs_for_question_answering(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = config_and_inputs

        # Replace sep_token_id by some random id
        input_ids = tf.where(input_ids == config.sep_token_id, 0, input_ids)
        # Make sure there are exactly three sep_token_id
        input_ids = tf.concat([input_ids[:, :-3], tf.ones_like(input_ids)[:, -3:] * config.sep_token_id], axis=-1)
        input_mask = tf.ones_like(input_ids)

        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels


@require_tf
class TFLongformerModelTest(TFModelTesterMixin, unittest.TestCase):

    all_model_classes = (
        (
            TFLongformerModel,
            TFLongformerForMaskedLM,
            TFLongformerForQuestionAnswering,
        )
        if is_tf_available()
        else ()
    )

    def setUp(self):
        self.model_tester = TFLongformerModelTester(self)
        self.config_tester = ConfigTester(self, config_class=LongformerConfig, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_longformer_model_attention_mask_determinism(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_attention_mask_determinism(*config_and_inputs)

    def test_longformer_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_model(*config_and_inputs)

    def test_longformer_model_global_attention_mask(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_model_with_global_attention_mask(*config_and_inputs)

    def test_longformer_for_masked_lm(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_longformer_for_masked_lm(*config_and_inputs)

    def test_longformer_for_question_answering(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs_for_question_answering()
        self.model_tester.create_and_check_longformer_for_question_answering(*config_and_inputs)

    @slow
    def test_saved_model_with_attentions_output(self):
        pass


@require_tf
@require_sentencepiece
@require_tokenizers
class TFLongformerModelIntegrationTest(unittest.TestCase):
    def _get_hidden_states(self):
        return tf.convert_to_tensor(
        tf.debugging.assert_near(chunked_hidden_states[0, 0, :, 0], expected_slice_along_chunk, rtol=1e-3)

    def test_layer_local_attn(self):
        model = TFLongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny", use_cdn=False)
        layer = model.longformer.encoder.layer[0].attention.self_attention
        hidden_states = self._get_hidden_states()
        batch_size, seq_length, hidden_size = hidden_states.shape

        attention_mask = tf.zeros((batch_size, seq_length), dtype=tf.dtypes.float32)
        is_index_global_attn = tf.math.greater(attention_mask, 1)
        is_global_attn = tf.math.reduce_any(is_index_global_attn)

        attention_mask = tf.where(tf.range(4)[None, :, None, None] > 1, -10000.0, attention_mask[:, :, None, None])
        is_index_masked = tf.math.less(attention_mask[:, :, 0, 0], 0)

        output_hidden_states = layer(
            [hidden_states, attention_mask, is_index_masked, is_index_global_attn, is_global_attn, None]
        )[0]

        expected_slice = tf.convert_to_tensor(
            [0.00188, 0.012196, -0.017051, -0.025571, -0.02996, 0.017297, -0.011521, 0.004848], dtype=tf.dtypes.float32
        )

        self.assertTrue(output_hidden_states.shape, (1, 4, 8))
        tf.debugging.assert_near(output_hidden_states[0, 1], expected_slice, rtol=1e-3)

    def test_layer_global_attn(self):
        model = TFLongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny", use_cdn=False)
        layer = model.longformer.encoder.layer[0].attention.self_attention
        hidden_states = self._get_hidden_states()

        hidden_states = tf.concat([self._get_hidden_states(), self._get_hidden_states() - 0.5], axis=0)
        batch_size, seq_length, hidden_size = hidden_states.shape

        # create attn mask
        attention_mask_1 = tf.zeros((1, 1, 1, seq_length), dtype=tf.dtypes.float32)
        attention_mask_2 = tf.zeros((1, 1, 1, seq_length), dtype=tf.dtypes.float32)

        attention_mask_1 = tf.where(tf.range(4)[None, :, None, None] > 1, 10000.0, attention_mask_1)
        attention_mask_1 = tf.where(tf.range(4)[None, :, None, None] > 2, -10000.0, attention_mask_1)
        attention_mask_2 = tf.where(tf.range(4)[None, :, None, None] > 0, 10000.0, attention_mask_2)
        attention_mask = tf.concat([attention_mask_1, attention_mask_2], axis=0)

        is_index_masked = tf.math.less(attention_mask[:, :, 0, 0], 0)
        is_index_global_attn = tf.math.greater(attention_mask[:, :, 0, 0], 0)
        is_global_attn = tf.math.reduce_any(is_index_global_attn)

        output_hidden_states = layer(
            [hidden_states, -tf.math.abs(attention_mask), is_index_masked, is_index_global_attn, is_global_attn, None]
        )[0]

        self.assertTrue(output_hidden_states.shape, (2, 4, 8))
        expected_slice_0 = tf.convert_to_tensor(
            [-0.06508, -0.039306, 0.030934, -0.03417, -0.00656, -0.01553, -0.02088, -0.04938], dtype=tf.dtypes.float32
        )

        expected_slice_1 = tf.convert_to_tensor(
            [-0.04055, -0.038399, 0.0396, -0.03735, -0.03415, 0.01357, 0.00145, -0.05709], dtype=tf.dtypes.float32
        )

        tf.debugging.assert_near(output_hidden_states[0, 2], expected_slice_0, rtol=1e-3)
        tf.debugging.assert_near(output_hidden_states[1, -2], expected_slice_1, rtol=1e-3)

    @slow
    def test_inference_no_head(self):

~~~

#### 13. bash

~~~
cd /testbed && cat docs/source/model_doc/longformer.rst; grep -n "def test_attention_outputs" -A95 tests/test_modeling_common.py; grep -n "def test_attention_outputs" -A75 tests/test_modeling_tf_common.py; grep -n "def test_saved_model_with_attentions_output" -A45 tests/test_modeling_tf_common.py; grep -rn "attentions" tests/test_modeling_common.py tests/test_modeling_tf_common.py | head -80
~~~

**Result 13**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.2s
Longformer
-----------------------------------------------------------------------------------------------------------------------

**DISCLAIMER:** This model is still a work in progress, if you see something strange, file a `Github Issue
<https://github.com/huggingface/transformers/issues/new?assignees=&labels=&template=bug-report.md&title>`__.

Overview
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Longformer model was presented in `Longformer: The Long-Document Transformer
<https://arxiv.org/pdf/2004.05150.pdf>`__ by Iz Beltagy, Matthew E. Peters, Arman Cohan.

The abstract from the paper is the following:

*Transformer-based models are unable to process long sequences due to their self-attention operation, which scales
quadratically with the sequence length. To address this limitation, we introduce the Longformer with an attention
mechanism that scales linearly with sequence length, making it easy to process documents of thousands of tokens or
longer. Longformer's attention mechanism is a drop-in replacement for the standard self-attention and combines a local
windowed attention with a task motivated global attention. Following prior work on long-sequence transformers, we
evaluate Longformer on character-level language modeling and achieve state-of-the-art results on text8 and enwik8. In
contrast to most prior work, we also pretrain Longformer and finetune it on a variety of downstream tasks. Our
pretrained Longformer consistently outperforms RoBERTa on long document tasks and sets new state-of-the-art results on
WikiHop and TriviaQA.*

The Authors' code can be found `here <https://github.com/allenai/longformer>`__.

Longformer Self Attention
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Longformer self attention employs self attention on both a "local" context and a "global" context. Most tokens only
attend "locally" to each other meaning that each token attends to its :math:`\frac{1}{2} w` previous tokens and
:math:`\frac{1}{2} w` succeding tokens with :math:`w` being the window length as defined in
:obj:`config.attention_window`. Note that :obj:`config.attention_window` can be of type :obj:`List` to define a
different :math:`w` for each layer. A selected few tokens attend "globally" to all other tokens, as it is
conventionally done for all tokens in :obj:`BertSelfAttention`.

Note that "locally" and "globally" attending tokens are projected by different query, key and value matrices. Also note
that every "locally" attending token not only attends to tokens within its window :math:`w`, but also to all "globally"
attending tokens so that global attention is *symmetric*.

The user can define which tokens attend "locally" and which tokens attend "globally" by setting the tensor
:obj:`global_attention_mask` at run-time appropriately. All Longformer models employ the following logic for
:obj:`global_attention_mask`:

- 0: the token attends "locally",
- 1: the token attends "globally".

For more information please also refer to :meth:`~transformers.LongformerModel.forward` method.

Using Longformer self attention, the memory and time complexity of the query-key matmul operation, which usually
represents the memory and time bottleneck, can be reduced from :math:`\mathcal{O}(n_s \times n_s)` to
:math:`\mathcal{O}(n_s \times w)`, with :math:`n_s` being the sequence length and :math:`w` being the average window
size. It is assumed that the number of "globally" attending tokens is insignificant as compared to the number of
"locally" attending tokens.

For more information, please refer to the official `paper <https://arxiv.org/pdf/2004.05150.pdf>`__.


Training
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:class:`~transformers.LongformerForMaskedLM` is trained the exact same way :class:`~transformers.RobertaForMaskedLM` is
trained and should be used as follows:

.. code-block::

    input_ids = tokenizer.encode('This is a sentence from [MASK] training data', return_tensors='pt')
    mlm_labels = tokenizer.encode('This is a sentence from the training data', return_tensors='pt')

    loss = model(input_ids, labels=input_ids, masked_lm_labels=mlm_labels)[0]


LongformerConfig
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerConfig
    :members:


LongformerTokenizer
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerTokenizer
    :members:


LongformerTokenizerFast
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerTokenizerFast
    :members:


LongformerModel
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerModel
    :members: forward


LongformerForMaskedLM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerForMaskedLM
    :members: forward


LongformerForSequenceClassification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerForSequenceClassification
    :members: forward


LongformerForMultipleChoice
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerForMultipleChoice
    :members: forward


LongformerForTokenClassification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
...[11663 characters omitted]...
el(class_inputs_dict)
214-
215-                if self.is_encoder_decoder:
216-                    output = outputs["encoder_attentions"] if isinstance(outputs, dict) else outputs[-1]
217-                else:
218-                    output = outputs["attentions"] if isinstance(outputs, dict) else outputs[-1]
219-
220-                attentions = [t.numpy() for t in output]
221-                self.assertEqual(len(outputs), num_out)
222-                self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
223-                self.assertListEqual(
224-                    list(attentions[0].shape[-3:]),
225-                    [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
226-                )
227-
228-    def test_keras_save_load(self):
229-        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
230-
231-        tf_main_layer_classes = set(
232-            module_member
233-            for model_class in self.all_model_classes
234-            for module in (import_module(model_class.__module__),)
235-            for module_member_name in dir(module)
236-            if module_member_name.endswith("MainLayer")
237-            for module_member in (getattr(module, module_member_name),)
238-            if isinstance(module_member, type)
239-            and tf.keras.layers.Layer in module_member.__bases__
240-            and getattr(module_member, "_keras_serializable", False)
241-        )
tests/test_modeling_common.py:221:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:228:            attentions = outputs[-1]
tests/test_modeling_common.py:229:            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_common.py:231:            # check that output_attentions also work using config
tests/test_modeling_common.py:232:            del inputs_dict["output_attentions"]
tests/test_modeling_common.py:233:            config.output_attentions = True
tests/test_modeling_common.py:239:            attentions = outputs["attentions"] if "attentions" in outputs.keys() else outputs[-1]
tests/test_modeling_common.py:240:            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_common.py:244:                    list(attentions[0].shape[-4:]),
tests/test_modeling_common.py:249:                    list(attentions[0].shape[-3:]),
tests/test_modeling_common.py:275:                decoder_attentions = outputs[decoder_attention_idx]
tests/test_modeling_common.py:276:                self.assertIsInstance(decoder_attentions, (list, tuple))
tests/test_modeling_common.py:277:                self.assertEqual(len(decoder_attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_common.py:279:                    list(decoder_attentions[0].shape[-3:]),
tests/test_modeling_common.py:284:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:300:            self_attentions = outputs["attentions"] if "attentions" in outputs else outputs[-1]
tests/test_modeling_common.py:301:            self.assertEqual(len(self_attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_common.py:304:                    list(self_attentions[0].shape[-4:]),
tests/test_modeling_common.py:309:                    list(self_attentions[0].shape[-3:]),
tests/test_modeling_common.py:317:    def test_torchscript_output_attentions(self):
tests/test_modeling_common.py:319:        config.output_attentions = True
tests/test_modeling_common.py:396:        inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:425:            attentions = outputs[-1]
tests/test_modeling_common.py:428:            for t in attentions:
tests/test_modeling_common.py:432:            attentions = [
tests/test_modeling_common.py:433:                t.masked_fill(torch.isnan(t), 0.0) for t in attentions
tests/test_modeling_common.py:438:            self.assertAlmostEqual(attentions[0][..., 0, :, :].flatten().sum().item(), 0.0)
tests/test_modeling_common.py:439:            self.assertNotEqual(attentions[0][..., -1, :, :].flatten().sum().item(), 0.0)
tests/test_modeling_common.py:440:            self.assertNotEqual(attentions[1][..., 0, :, :].flatten().sum().item(), 0.0)
tests/test_modeling_common.py:441:            self.assertAlmostEqual(attentions[-1][..., -2, :, :].flatten().sum().item(), 0.0)
tests/test_modeling_common.py:442:            self.assertNotEqual(attentions[-1][..., -1, :, :].flatten().sum().item(), 0.0)
tests/test_modeling_common.py:457:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:470:            attentions = outputs[-1]
tests/test_modeling_common.py:472:            self.assertEqual(attentions[0].shape[-3], 1)
tests/test_modeling_common.py:473:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:474:            self.assertEqual(attentions[-1].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:489:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:507:            attentions = outputs[-1]
tests/test_modeling_common.py:508:            self.assertEqual(attentions[0].shape[-3], 1)
tests/test_modeling_common.py:509:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:510:            self.assertEqual(attentions[-1].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:525:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:540:            attentions = outputs[-1]
tests/test_modeling_common.py:542:            self.assertEqual(attentions[0].shape[-3], 1)
tests/test_modeling_common.py:543:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:544:            self.assertEqual(attentions[-1].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:559:            inputs_dict["output_attentions"] = True
tests/test_modeling_common.py:571:            attentions = outputs[-1]
tests/test_modeling_common.py:573:            self.assertEqual(attentions[0].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:574:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads - 2)
tests/test_modeling_common.py:575:            self.assertEqual(attentions[2].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:576:            self.assertEqual(attentions[3].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:585:            attentions = outputs[-1]
tests/test_modeling_common.py:587:            self.assertEqual(attentions[0].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:588:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads - 2)
tests/test_modeling_common.py:589:            self.assertEqual(attentions[2].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:590:            self.assertEqual(attentions[3].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:597:            attentions = outputs[-1]
tests/test_modeling_common.py:599:            self.assertEqual(attentions[0].shape[-3], self.model_tester.num_attention_heads - 1)
tests/test_modeling_common.py:600:            self.assertEqual(attentions[1].shape[-3], self.model_tester.num_attention_heads - 2)
tests/test_modeling_common.py:601:            self.assertEqual(attentions[2].shape[-3], self.model_tester.num_attention_heads - 2)
tests/test_modeling_common.py:602:            self.assertEqual(attentions[3].shape[-3], self.model_tester.num_attention_heads)
tests/test_modeling_common.py:838:            check_equivalence(model, tuple_inputs, dict_inputs, {"output_attentions": True})
tests/test_modeling_common.py:846:            check_equivalence(model, tuple_inputs, dict_inputs, {"output_attentions": True})
tests/test_modeling_common.py:851:                model, tuple_inputs, dict_inputs, {"output_hidden_states": True, "output_attentions": True}
tests/test_modeling_common.py:968:            config = BertConfig.from_pretrained(model_name, output_attentions=True, output_hidden_states=True)
tests/test_modeling_common.py:973:            model = BertModel.from_pretrained(model_name, output_attentions=True, output_hidden_states=True)
tests/test_modeling_tf_common.py:196:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_common.py:198:        config.output_attentions = True
tests/test_modeling_tf_common.py:216:                    output = outputs["encoder_attentions"] if isinstance(outputs, dict) else outputs[-1]
tests/test_modeling_tf_common.py:218:                    output = outputs["attentions"] if isinstance(outputs, dict) else outputs[-1]
tests/test_modeling_tf_common.py:220:                attentions = [t.numpy() for t in output]
tests/test_modeling_tf_common.py:222:                self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_tf_common.py:224:                    list(attentions[0].shape[-3:]),
tests/test_modeling_tf_common.py:514:            inputs_dict["output_attentions"] = True
tests/test_modeling_tf_common.py:520:            attentions = [t.numpy() for t in outputs[-1]]
tests/test_modeling_tf_common.py:522:            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
tests/test_modeling_tf_common.py:524:                list(attentions[0].shape[-3:]),
tests/test_modeling_tf_common.py:531:                decoder_attentions = outputs[(out_len // 2) - 1]
tests/test_modeling_tf_common.py:533:                self.assertEqual(len(decoder_attentions), self.model_tester.num_hidden_layers)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 14. bash

~~~
cd /testbed && grep -n "def _prepare_output_docstrings" -B3 -A45 src/transformers/file_utils.py; grep -n "ModelOutput\|^from\|^import" src/transformers/modeling_tf_outputs.py | head -20; grep -n "class BaseModelOutputWithPooling" -A36 src/transformers/modeling_outputs.py; grep -n "ModelOutput)" src/transformers/modeling_dpr.py src/transformers/modeling_reformer.py src/transformers/modeling_tf_transfo_xl.py; grep -rn "longformer" -i utils/*.py; git log --oneline -8 -- src/transformers/modeling_longformer.py; python -c "import torch,tensorflow as tf;print(torch.__version__,tf.__version__)"
~~~

**Result 14**

~~~
exit code 0, 7.1s
500-    return "\n".join(blocks)
501-
502-
503:def _prepare_output_docstrings(output_type, config_class):
504-    """
505-    Prepares the return part of the docstring using `output_type`.
506-    """
507-    docstrings = output_type.__doc__
508-
509-    # Remove the head of the docstring to keep the list of args only
510-    lines = docstrings.split("\n")
511-    i = 0
512-    while i < len(lines) and re.search(r"^\s*(Args|Parameters):\s*$", lines[i]) is None:
513-        i += 1
514-    if i < len(lines):
515-        docstrings = "\n".join(lines[(i + 1) :])
516-        docstrings = _convert_output_args_doc(docstrings)
517-
518-    # Add the return introduction
519-    full_output_type = f"{output_type.__module__}.{output_type.__name__}"
520-    intro = TF_RETURN_INTRODUCTION if output_type.__name__.startswith("TF") else PT_RETURN_INTRODUCTION
521-    intro = intro.format(full_output_type=full_output_type, config_class=config_class)
522-    return intro + docstrings
523-
524-
525-PT_TOKEN_CLASSIFICATION_SAMPLE = r"""
526-    Example::
527-
528-        >>> from transformers import {tokenizer_class}, {model_class}
529-        >>> import torch
530-
531-        >>> tokenizer = {tokenizer_class}.from_pretrained('{checkpoint}')
532-        >>> model = {model_class}.from_pretrained('{checkpoint}', return_dict=True)
533-
534-        >>> inputs = tokenizer("Hello, my dog is cute", return_tensors="pt")
535-        >>> labels = torch.tensor([1] * inputs["input_ids"].size(1)).unsqueeze(0)  # Batch size 1
536-
537-        >>> outputs = model(**inputs, labels=labels)
538-        >>> loss = outputs.loss
539-        >>> logits = outputs.logits
540-"""
541-
542-PT_QUESTION_ANSWERING_SAMPLE = r"""
543-    Example::
544-
545-        >>> from transformers import {tokenizer_class}, {model_class}
546-        >>> import torch
547-
548-        >>> tokenizer = {tokenizer_class}.from_pretrained('{checkpoint}')
1:from dataclasses import dataclass
2:from typing import List, Optional, Tuple
4:import tensorflow as tf
6:from .file_utils import ModelOutput
10:class TFBaseModelOutput(ModelOutput):
36:class TFBaseModelOutputWithPooling(ModelOutput):
70:class TFBaseModelOutputWithPast(ModelOutput):
106:class TFSeq2SeqModelOutput(ModelOutput):
159:class TFCausalLMOutput(ModelOutput):
188:class TFCausalLMOutputWithPast(ModelOutput):
224:class TFMaskedLMOutput(ModelOutput):
253:class TFSeq2SeqLMOutput(ModelOutput):
305:class TFNextSentencePredictorOutput(ModelOutput):
332:class TFSequenceClassifierOutput(ModelOutput):
361:class TFSeq2SeqSequenceClassifierOutput(ModelOutput):
413:class TFMultipleChoiceModelOutput(ModelOutput):
444:class TFTokenClassifierOutput(ModelOutput):
473:class TFQuestionAnsweringModelOutput(ModelOutput):
505:class TFSeq2SeqQuestionAnsweringModelOutput(ModelOutput):
36:class BaseModelOutputWithPooling(ModelOutput):
37-    """
38-    Base class for model's outputs that also contains a pooling of the last hidden states.
39-
40-    Args:
41-        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):
42-            Sequence of hidden-states at the output of the last layer of the model.
43-        pooler_output (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, hidden_size)`):
44-            Last layer hidden-state of the first token of the sequence (classification token) further processed by a
45-            Linear layer and a Tanh activation function. The Linear layer weights are trained from the next sentence
46-            prediction (classification) objective during pretraining.
47-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
48-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
49-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
50-
51-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
52-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
53-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
54-            sequence_length, sequence_length)`.
55-
56-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
57-            heads.
58-    """
59-
60-    last_hidden_state: torch.FloatTensor
61-    pooler_output: torch.FloatTensor = None
62-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
63-    attentions: Optional[Tuple[torch.FloatTensor]] = None
64-
65-
66-@dataclass
67-class BaseModelOutputWithPast(ModelOutput):
68-    """
69-    Base class for model's outputs that may also contain a past key/values (to speed up sequential decoding).
70-
71-    Args:
72-        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):
src/transformers/modeling_dpr.py:61:class DPRContextEncoderOutput(ModelOutput):
src/transformers/modeling_dpr.py:89:class DPRQuestionEncoderOutput(ModelOutput):
src/transformers/modeling_dpr.py:117:class DPRReaderOutput(ModelOutput):
src/transformers/modeling_reformer.py:1807:class ReformerModelOutput(ModelOutput):
src/transformers/modeling_reformer.py:1845:class ReformerModelWithLMHeadOutput(ModelOutput):
src/transformers/modeling_tf_transfo_xl.py:666:class TFTransfoXLModelOutput(ModelOutput):
src/transformers/modeling_tf_transfo_xl.py:697:class TFTransfoXLLMHeadModelOutput(ModelOutput):
969859d5 Fix doc errors and typos across the board (#8139)
378142af Rename add_start_docstrings_to_callable (#8120)
08f534d2 Doc styling (#8067)
04a17f85 Doc fixes in preparation for the docstyle PR (#8061)
13c18577 Fix typo in all model docs (#7714)
e50a931c [Longformer, Bert, Roberta, ...] Fix multi gpu training (#7272)
27174bd4 Make PyTorch model files independent from each other (#7352)
3323146e Models doc (#7345)
2026-12-23 06:15:35.828867: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:15:36.505002: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:15:36.509673: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:15:37.767976: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
1.7.1 2.13.1

~~~

#### 15. bash

~~~
cd /testbed && sed -n 210,315p tests/test_modeling_common.py; sed -n 500,625p tests/test_modeling_tf_common.py; sed -n 810,858p tests/test_modeling_common.py
~~~

**Result 15**

~~~
exit code 0, 0.2s

        seq_len = getattr(self.model_tester, "seq_length", None)
        decoder_seq_length = getattr(self.model_tester, "decoder_seq_length", seq_len)
        encoder_seq_length = getattr(self.model_tester, "encoder_seq_length", seq_len)
        decoder_key_length = getattr(self.model_tester, "decoder_key_length", decoder_seq_length)
        encoder_key_length = getattr(self.model_tester, "key_length", encoder_seq_length)
        chunk_length = getattr(self.model_tester, "chunk_length", None)
        if chunk_length is not None and hasattr(self.model_tester, "num_hashes"):
            encoder_seq_length = encoder_seq_length * self.model_tester.num_hashes

        for model_class in self.all_model_classes:
            inputs_dict["output_attentions"] = True
            inputs_dict["output_hidden_states"] = False
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))
            attentions = outputs[-1]
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)

            # check that output_attentions also work using config
            del inputs_dict["output_attentions"]
            config.output_attentions = True
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class), return_dict=True)
            attentions = outputs["attentions"] if "attentions" in outputs.keys() else outputs[-1]
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)

            if chunk_length is not None:
                self.assertListEqual(
                    list(attentions[0].shape[-4:]),
                    [self.model_tester.num_attention_heads, encoder_seq_length, chunk_length, encoder_key_length],
                )
            else:
                self.assertListEqual(
                    list(attentions[0].shape[-3:]),
                    [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
                )
            out_len = len(outputs)

            if self.is_encoder_decoder:
                correct_outlen = (
                    self.model_tester.base_model_out_len if hasattr(self.model_tester, "base_model_out_len") else 4
                )
                decoder_attention_idx = (
                    self.model_tester.decoder_attention_idx
                    if hasattr(self.model_tester, "decoder_attention_idx")
                    else 1
                )

                # loss is at first position
                if "labels" in inputs_dict:
                    correct_outlen += 1  # loss is added to beginning
                    decoder_attention_idx += 1
                # Question Answering model returns start_logits and end_logits
                if model_class in MODEL_FOR_QUESTION_ANSWERING_MAPPING.values():
                    correct_outlen += 1  # start_logits and end_logits instead of only 1 output
                    decoder_attention_idx += 1

                self.assertEqual(out_len, correct_outlen)

                decoder_attentions = outputs[decoder_attention_idx]
                self.assertIsInstance(decoder_attentions, (list, tuple))
                self.assertEqual(len(decoder_attentions), self.model_tester.num_hidden_layers)
                self.assertListEqual(
                    list(decoder_attentions[0].shape[-3:]),
                    [self.model_tester.num_attention_heads, decoder_seq_length, decoder_key_length],
                )

            # Check attention is always last and order is fine
            inputs_dict["output_attentions"] = True
            inputs_dict["output_hidden_states"] = True
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))

            if hasattr(self.model_tester, "num_hidden_states_types"):
                added_hidden_states = self.model_tester.num_hidden_states_types
            elif self.is_encoder_decoder:
                added_hidden_states = 2
            else:
                added_hidden_states = 1
            self.assertEqual(out_len + added_hidden_states, len(outputs))

            self_attentions = outputs["attentions"] if "attentions" in outputs else outputs[-1]
            self.assertEqual(len(self_attentions), self.model_tester.num_hidden_layers)
            if chunk_length is not None:
                self.assertListEqual(
                    list(self_attentions[0].shape[-4:]),
                    [self.model_tester.num_attention_heads, encoder_seq_length, chunk_length, encoder_key_length],
                )
            else:
                self.assertListEqual(
                    list(self_attentions[0].shape[-3:]),
                    [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
                )

    def test_torchscript(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        self._create_and_check_torchscript(config, inputs_dict)
            output_dict = outputs_dict[0].numpy()
            output_keywords = outputs_keywords[0].numpy()

            self.assertLess(np.sum(np.abs(output_dict - output_keywords)), 1e-6)

    def test_attention_outputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        decoder_seq_length = getattr(self.model_tester, "decoder_seq_length", self.model_tester.seq_length)
        encoder_seq_length = getattr(self.model_tester, "encoder_seq_length", self.model_tester.seq_length)
        decoder_key_length = getattr(self.model_tester, "key_length", decoder_seq_length)
        encoder_key_length = getattr(self.model_tester, "key_length", encoder_seq_length)

        for model_class in self.all_model_classes:
            inputs_dict["output_attentions"] = True
            inputs_dict["use_cache"] = False
            config.output_hidden_states = False
            model = model_class(config)
            model_inputs = self._prepare_for_class(inputs_dict, model_class)
            outputs = model(model_inputs)
            attentions = [t.numpy() for t in outputs[-1]]
            self.assertEqual(model.config.output_hidden_states, False)
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
            self.assertListEqual(
                list(attentions[0].shape[-3:]),
                [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
            )
            out_len = len(outputs)

            if self.is_encoder_decoder:
                self.assertEqual(out_len % 2, 0)
                decoder_attentions = outputs[(out_len // 2) - 1]
                self.assertEqual(model.config.output_hidden_states, False)
                self.assertEqual(len(decoder_attentions), self.model_tester.num_hidden_layers)
                self.assertListEqual(
                    list(decoder_attentions[0].shape[-3:]),
                    [self.model_tester.num_attention_heads, decoder_seq_length, decoder_key_length],
                )

            # Check that output attentions can also be changed via the config
            del inputs_dict["output_attentions"]
            config.output_attentions = True
            model = model_class(config)
            outputs = model(self._prepare_for_class(inputs_dict, model_class))
            attentions = [t.numpy() for t in outputs[-1]]
            self.assertEqual(model.config.output_hidden_states, False)
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
            self.assertListEqual(
                list(attentions[0].shape[-3:]),
                [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
            )

            # Check attention is always last and order is fine
            inputs_dict["output_attentions"] = True
            config.output_hidden_states = True
            model = model_class(config)
            outputs = model(self._prepare_for_class(inputs_dict, model_class))
            self.assertEqual(out_len + (2 if self.is_encoder_decoder else 1), len(outputs))
            self.assertEqual(model.config.output_hidden_states, True)

            attentions = [t.numpy() for t in outputs[-1]]
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)
            self.assertListEqual(
                list(attentions[0].shape[-3:]),
                [self.model_tester.num_attention_heads, encoder_seq_length, encoder_key_length],
            )

    def test_hidden_states_output(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        def check_hidden_states_output(config, inputs_dict, model_class):
            model = model_class(config)
            outputs = model(self._prepare_for_class(inputs_dict, model_class))
            hidden_states = [t.numpy() for t in outputs[-1]]
            expected_num_layers = getattr(
                self.model_tester, "expected_num_hidden_layers", self.model_tester.num_hidden_layers + 1
            )
            self.assertEqual(len(hidden_states), expected_num_layers)
            self.assertListEqual(
                list(hidden_states[0].shape[-2:]),
                [self.model_tester.seq_length, self.model_tester.hidden_size],
            )

        for model_class in self.all_model_classes:
            inputs_dict["output_hidden_states"] = True
            check_hidden_states_output(config, inputs_dict, model_class)

            del inputs_dict["output_hidden_states"]
            config.output_hidden_states = True
            check_hidden_states_output(config, inputs_dict, model_class)

    def test_model_common_attributes(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            assert isinstance(model.get_input_embeddings(), (tf.keras.layers.Layer, TFAdaptiveEmbedding))
            x = model.get_output_embeddings()
            assert x is None or isinstance(x, tf.keras.layers.Layer)

    def test_determinism(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            first, second = (
                model(self._prepare_for_class(inputs_dict, model_class), training=False)[0],
                model(self._prepare_for_class(inputs_dict, model_class), training=False)[0],
            )
            out_1 = first.numpy()
            out_2 = second.numpy()
            out_1 = out_1[~np.isnan(out_1)]
            out_2 = out_2[~np.isnan(out_2)]
            max_diff = np.amax(np.abs(out_1 - out_2))
            self.assertLessEqual(max_diff, 1e-5)

    def test_model_outputs_equivalence(self):

        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        def check_equivalence(model, tuple_inputs, dict_inputs, additional_kwargs={}):
            tuple_output = model(tuple_inputs, return_dict=False, **additional_kwargs)
            dict_output = model(dict_inputs, return_dict=True, **additional_kwargs).to_tuple()

            def recursive_check(tuple_object, dict_object):
                if isinstance(tuple_object, (List, Tuple)):
                        self.assertTrue(
                            torch.allclose(
                                set_nan_tensor_to_zero(tuple_object), set_nan_tensor_to_zero(dict_object), atol=1e-5
                            ),
                            msg=f"Tuple and dict output are not equal. Difference: {torch.max(torch.abs(tuple_object - dict_object))}. Tuple has `nan`: {torch.isnan(tuple_object).any()} and `inf`: {torch.isinf(tuple_object)}. Dict has `nan`: {torch.isnan(dict_object).any()} and `inf`: {torch.isinf(dict_object)}.",
                        )

                recursive_check(tuple_output, dict_output)

        for model_class in self.all_model_classes:
            model = model_class(config)
            model.to(torch_device)
            model.eval()

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class)
            check_equivalence(model, tuple_inputs, dict_inputs)

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            check_equivalence(model, tuple_inputs, dict_inputs)

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class)
            check_equivalence(model, tuple_inputs, dict_inputs, {"output_hidden_states": True})

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class)
            check_equivalence(model, tuple_inputs, dict_inputs, {"output_attentions": True})

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            check_equivalence(model, tuple_inputs, dict_inputs, {"output_hidden_states": True})

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            check_equivalence(model, tuple_inputs, dict_inputs, {"output_attentions": True})

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            check_equivalence(
                model, tuple_inputs, dict_inputs, {"output_hidden_states": True, "output_attentions": True}
            )

    def test_inputs_embeds(self):

        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:

~~~

#### 16. bash

~~~
{
 "command": "cd /testbed && grep -rn \"specific outputs\" -A12 docs/source/model_doc/{dpr,gpt,transformerxl}.rst | head -60; sed -n 130,200p docs/source/model_doc/longformer.rst; sed -n 1378,1412p src/transformers/modeling_tf_longformer.py; sed -n 30,64p src/transformers/modeling_tf_outputs.py; grep -rn \"encoder_outputs\\[\\|outputs\\[-1\\]\\|global_attentions\" src/transformers/*.py | grep -i \"\\-1\\|global_att\" | head; python -m pytest -q tests/test_modeling_longformer.py tests/test_modeling_tf_longformer.py 2>&1 | tail -15; git status --short",
 "timeout_s": 1200
}
~~~

**Result 16**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 98.5s
docs/source/model_doc/dpr.rst:71:DPR specific outputs
docs/source/model_doc/dpr.rst-72-~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docs/source/model_doc/dpr.rst-73-
docs/source/model_doc/dpr.rst-74-.. autoclass:: transformers.modeling_dpr.DPRContextEncoderOutput
docs/source/model_doc/dpr.rst-75-    :members:
docs/source/model_doc/dpr.rst-76-
docs/source/model_doc/dpr.rst-77-.. autoclass:: transformers.modeling_dpr.DPRQuestionEncoderOutput
docs/source/model_doc/dpr.rst-78-    :members:
docs/source/model_doc/dpr.rst-79-
docs/source/model_doc/dpr.rst-80-.. autoclass:: transformers.modeling_dpr.DPRReaderOutput
docs/source/model_doc/dpr.rst-81-    :members:
docs/source/model_doc/dpr.rst-82-
docs/source/model_doc/dpr.rst-83-
--
docs/source/model_doc/gpt.rst:72:OpenAI specific outputs
docs/source/model_doc/gpt.rst-73-~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docs/source/model_doc/gpt.rst-74-
docs/source/model_doc/gpt.rst-75-.. autoclass:: transformers.modeling_openai.OpenAIGPTDoubleHeadsModelOutput
docs/source/model_doc/gpt.rst-76-    :members:
docs/source/model_doc/gpt.rst-77-
docs/source/model_doc/gpt.rst-78-.. autoclass:: transformers.modeling_tf_openai.TFOpenAIGPTDoubleHeadsModelOutput
docs/source/model_doc/gpt.rst-79-    :members:
docs/source/model_doc/gpt.rst-80-
docs/source/model_doc/gpt.rst-81-
docs/source/model_doc/gpt.rst-82-OpenAIGPTModel
docs/source/model_doc/gpt.rst-83-~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docs/source/model_doc/gpt.rst-84-
--
docs/source/model_doc/transformerxl.rst:49:TransfoXL specific outputs
docs/source/model_doc/transformerxl.rst-50-~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docs/source/model_doc/transformerxl.rst-51-
docs/source/model_doc/transformerxl.rst-52-.. autoclass:: transformers.modeling_transfo_xl.TransfoXLModelOutput
docs/source/model_doc/transformerxl.rst-53-    :members:
docs/source/model_doc/transformerxl.rst-54-
docs/source/model_doc/transformerxl.rst-55-.. autoclass:: transformers.modeling_transfo_xl.TransfoXLLMHeadModelOutput
docs/source/model_doc/transformerxl.rst-56-    :members:
docs/source/model_doc/transformerxl.rst-57-
docs/source/model_doc/transformerxl.rst-58-.. autoclass:: transformers.modeling_tf_transfo_xl.TFTransfoXLModelOutput
docs/source/model_doc/transformerxl.rst-59-    :members:
docs/source/model_doc/transformerxl.rst-60-
docs/source/model_doc/transformerxl.rst-61-.. autoclass:: transformers.modeling_tf_transfo_xl.TFTransfoXLLMHeadModelOutput
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.LongformerForQuestionAnswering
    :members: forward


TFLongformerModel
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.TFLongformerModel
    :members: call


TFLongformerForMaskedLM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.TFLongformerForMaskedLM
    :members: call


TFLongformerForQuestionAnswering
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.TFLongformerForQuestionAnswering
    :members: call

        embedding_output = self.embeddings(input_ids, position_ids, token_type_ids, inputs_embeds, training=training)
        encoder_outputs = self.encoder(
            embedding_output,
            attention_mask=extended_attention_mask,
            padding_len=padding_len,
            is_index_masked=is_index_masked,
            is_index_global_attn=is_index_global_attn,
            is_global_attn=is_global_attn,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
            training=training,
        )
        sequence_output = encoder_outputs[0]
        pooled_output = self.pooler(sequence_output)

        # undo padding
        if padding_len > 0:
            # unpad `sequence_output` because the calling function is expecting a length == input_ids.size(1)
            sequence_output = sequence_output[:, :-padding_len]

        if not return_dict:
            return (
                sequence_output,
                pooled_output,
            ) + encoder_outputs[1:]

        return TFBaseModelOutputWithPooling(
            last_hidden_state=sequence_output,
            pooler_output=pooled_output,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )

    def _pad_to_window_size(
    last_hidden_state: tf.Tensor = None
    hidden_states: Optional[Tuple[tf.Tensor]] = None
    attentions: Optional[Tuple[tf.Tensor]] = None


@dataclass
class TFBaseModelOutputWithPooling(ModelOutput):
    """
    Base class for model's outputs that also contains a pooling of the last hidden states.

    Args:
        last_hidden_state (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):
            Sequence of hidden-states at the output of the last layer of the model.
        pooler_output (:obj:`tf.Tensor` of shape :obj:`(batch_size, hidden_size)`):
            Last layer hidden-state of the first token of the sequence (classification token) further processed by a
            Linear layer and a Tanh activation function. The Linear layer weights are trained from the next sentence
            prediction (classification) objective during pretraining.

            This output is usually *not* a good summary of the semantic content of the input, you're often better with
            averaging or pooling the sequence of hidden-states for the whole input sequence.
        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of
            shape :obj:`(batch_size, sequence_length, hidden_size)`.

            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length,
            sequence_length)`.

            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
            heads.
    """

    last_hidden_state: tf.Tensor = None
    pooler_output: tf.Tensor = None
src/transformers/modeling_distilbert.py:312:            hidden_state = layer_outputs[-1]
src/transformers/modeling_tf_distilbert.py:366:            hidden_state = layer_outputs[-1]
  /usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
    return torch._C._cuda_getDeviceCount() > 0

tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_keras_save_load
  /usr/local/lib/python3.8/site-packages/keras/src/engine/training.py:3000: UserWarning: You are saving your model as an HDF5 file via `model.save()`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')`.
    saving_api.save_model(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_masked_lm
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_question_answering
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_loss_computation
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_model_outputs_equivalence
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_train_pipeline_custom_model
5 failed, 60 passed, 10 skipped, 2 warnings in 91.19s (0:01:31)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Assistant**

~~~
The baseline has 5 TF failures that predate any change. The shared tests also state a rule I need to keep: attention outputs come last. Before touching the source, I'll write the tests.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_tf_longformer.py -k \"masked_lm or question or loss or equivalence or pipeline\" 2>&1 | grep -E \"^E  \" | sort | uniq -c | head -20; sed -n 15,40p tests/test_modeling_longformer.py; grep -n \"_prepare_for_class\" -A22 tests/test_modeling_tf_common.py | head -40; grep -n \"def _prepare_for_class\" -A20 tests/test_modeling_common.py",
 "timeout_s": 600
}
~~~

#### 18. edit

~~~
{
 "path": "tests/test_modeling_longformer.py",
 "old": "        self.model_tester.create_and_check_longformer_for_multiple_choice(*config_and_inputs)\n\n",
 "new": "        self.model_tester.create_and_check_longformer_for_multiple_choice(*config_and_inputs)\n\n    def test_global_attentions_output(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        tester = self.model_tester\n        inputs_dict[\"attention_mask\"] = torch.ones_like(inputs_dict[\"input_ids\"])\n        # the number of tokens with global attention differs between the examples\n        inputs_dict[\"global_attention_mask\"][:, 0] = 1\n        inputs_dict[\"global_attention_mask\"][1:, 2] = 1\n        num_global = 2\n\n        for model_class in self.all_model_classes:\n            model = model_class(config)\n            model.to(torch_device)\n            model.eval()\n            inputs = self._prepare_for_class(inputs_dict, model_class)\n            with torch.no_grad():\n                outputs = model(**inputs, output_attentions=True, output_hidden_states=True, return_dict=True)\n                tuple_outputs = model(**inputs, output_attentions=True, output_hidden_states=True, return_dict=False)\n                outputs_without_attentions = model(**inputs, return_dict=True)\n\n            self.assertEqual(len(outputs.attentions), tester.num_hidden_layers)\n            self.assertEqual(len(outputs.global_attentions), tester.num_hidden_layers)\n            self.assertIsNone(outputs_without_attentions.attentions)\n            self.assertIsNone(outputs_without_attentions.global_attentions)\n\n            for local_attn, global_attn in zip(outputs.attentions, outputs.global_attentions):\n                self.assertEqual(\n                    local_attn.shape[1:],\n                    (tester.num_attention_heads, tester.encoder_seq_length, num_global + tester.attention_window + 1),\n                )\n                self.assertEqual(\n                    global_attn.shape[1:], (tester.num_attention_heads, tester.encoder_seq_length, num_global)\n                )\n                # tokens with global attention only have weights in `global_attentions`\n                self.assertTrue(torch.all(local_attn[:, :, 0] == 0))\n                local_sum = local_attn[:, :, 3 : tester.seq_length].sum(dim=-1)\n                self.assertTrue(torch.allclose(local_sum, torch.ones_like(local_sum), atol=1e-5))\n                global_sum = global_attn.sum(dim=2)\n                self.assertTrue(torch.allclose(global_sum, torch.ones_like(global_sum), atol=1e-5))\n\n            # attentions are always last, and the tuple has the same content as the dict\n            self.assertEqual(len(tuple_outputs), len(outputs.to_tuple()))\n            for tuple_attn, dict_attn in zip(tuple_outputs[-1], outputs.attentions):\n                self.assertTrue(torch.allclose(tuple_attn, dict_attn, atol=1e-5))\n            for tuple_attn, dict_attn in zip(tuple_outputs[-2], outputs.global_attentions):\n                self.assertTrue(torch.allclose(tuple_attn, dict_attn, atol=1e-5))\n\n    def test_no_global_attentions_without_global_attention(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        for model_class in self.all_model_classes:\n            model = model_class(config)\n            model.to(torch_device)\n            model.eval()\n            with torch.no_grad():\n                outputs = model(**self._prepare_for_class(inputs_dict, model_class), output_attentions=True)\n            self.assertIsNone(outputs.global_attentions)\n            self.assertEqual(outputs.attentions[0].shape[-1], self.model_tester.attention_window + 1)\n\n    def test_training_with_global_attentions_output(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        inputs_dict[\"global_attention_mask\"][:, 0] = 1\n        for gradient_checkpointing in (False, True):\n            config.gradient_checkpointing = gradient_checkpointing\n            model = LongformerModel(config)\n            model.to(torch_device)\n            model.train()\n            outputs = model(**inputs_dict, output_attentions=True)\n            self.assertEqual(len(outputs.global_attentions), self.model_tester.num_hidden_layers)\n            outputs.last_hidden_state.sum().backward()\n\n"
}
~~~

#### 19. edit

~~~
{
 "path": "tests/test_modeling_longformer.py",
 "old": "    @slow\n    def test_inference_no_head(self):",
 "new": "    def test_layer_attn_probs(self):\n        model = LongformerModel.from_pretrained(\"patrickvonplaten/longformer-random-tiny\")\n        model.eval()\n        layer = model.encoder.layer[0].attention.self.to(torch_device)\n        hidden_states = torch.cat([self._get_hidden_states(), self._get_hidden_states() - 0.5], dim=0)\n        batch_size, seq_length, hidden_size = hidden_states.size()\n        attention_mask = torch.zeros((batch_size, 1, 1, seq_length), dtype=torch.float32, device=torch_device)\n\n        # create attn mask\n        attention_mask[0, :, :, -2:] = 10000.0\n        attention_mask[0, :, :, -1:] = -10000.0\n        attention_mask[1, :, :, 1:] = 10000.0\n\n        with torch.no_grad():\n            attn_output, local_attentions, global_attentions = layer(\n                hidden_states, attention_mask, output_attentions=True\n            )\n            value = layer.value(hidden_states).view(batch_size, seq_length, layer.num_heads, -1)\n            value_global = layer.value_global(hidden_states).view(batch_size, seq_length, layer.num_heads, -1)\n\n        window = layer.one_sided_attn_window_size\n        num_global = 3\n        self.assertEqual(local_attentions.shape, (2, 4, 2, num_global + 2 * window + 1))\n        self.assertEqual(global_attentions.shape, (2, 2, num_global, 4))\n\n        # tokens with global attention and masked tokens have weight 0 in the local attentions\n        self.assertTrue(torch.all(local_attentions[0, 2:] == 0))\n        self.assertTrue(torch.all(local_attentions[1, 1:] == 0))\n\n        # the outputs are the values weighted by the returned attentions\n        global_positions = [[2], [1, 2, 3]]\n        for batch, positions in enumerate(global_positions):\n            for token in range(seq_length):\n                if token in positions:\n                    probs = global_attentions[batch, :, positions.index(token)]\n                    expected = torch.einsum(\"hs,shd->hd\", probs, value_global[batch])\n                elif attention_mask[batch, 0, 0, token] < 0:\n                    continue\n                else:\n                    probs = local_attentions[batch, token]\n                    expected = sum(probs[:, i, None] * value[batch, pos] for i, pos in enumerate(positions))\n                    for offset in range(-window, window + 1):\n                        if 0 <= token + offset < seq_length:\n                            weight = probs[:, num_global + window + offset, None]\n                            expected = expected + weight * value[batch, token + offset]\n                self.assertTrue(torch.allclose(attn_output[batch, token], expected.reshape(-1), atol=1e-5))\n\n    @slow\n    def test_inference_no_head(self):"
}
~~~

**Result 17**

~~~
exit code 0, 21.2s
      4 E
      2 E
      2 E
      1 E                       backend.binary_crossentropy(y_true, y_pred, from_logits=from_logits),
      1 E                       loss = self.compute_loss(x, y, y_pred, sample_weight)
      1 E                       loss_value = loss_obj(y_t, y_p, sample_weight=sw)
      1 E                       losses = call_fn(y_true, y_pred)
      1 E                       outputs = model.distribute_strategy.run(run_step, args=(data,))
      1 E                       outputs = model.train_step(data)
      1 E                       return ag_fn(y_true, y_pred, **self._fn_kwargs)
      1 E                       return self.compiled_loss(
      1 E                       return step_function(self, iterator)
      1 E                       return tf.nn.sigmoid_cross_entropy_with_logits(
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/backend.py", line 5809, in binary_crossentropy
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/compile_utils.py", line 265, in __call__
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/training.py", line 1081, in train_step
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/training.py", line 1139, in compute_loss
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/training.py", line 1303, in run_step  **
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/training.py", line 1322, in step_function  **
      1 E                   File "/usr/local/lib/python3.8/site-packages/keras/src/engine/training.py", line 1338, in train_function  *


import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_sentencepiece, require_tokenizers, require_torch, slow, torch_device

from .test_configuration_common import ConfigTester
from .test_modeling_common import ModelTesterMixin, ids_tensor, random_attention_mask


if is_torch_available():
    import torch

    from transformers import (
        LongformerConfig,
        LongformerForMaskedLM,
        LongformerForMultipleChoice,
        LongformerForQuestionAnswering,
        LongformerForSequenceClassification,
        LongformerForTokenClassification,
        LongformerModel,
        LongformerSelfAttention,
    )


79:    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False) -> dict:
80-        inputs_dict = copy.deepcopy(inputs_dict)
81-
82-        if model_class in TF_MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
83-            inputs_dict = {
84-                k: tf.tile(tf.expand_dims(v, 1), (1, self.model_tester.num_choices) + (1,) * (v.ndim - 1))
85-                if isinstance(v, tf.Tensor) and v.ndim > 0
86-                else v
87-                for k, v in inputs_dict.items()
88-            }
89-
90-        if return_labels:
91-            if model_class in TF_MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
92-                inputs_dict["labels"] = tf.ones(self.model_tester.batch_size, dtype=tf.int32)
93-            elif model_class in TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING.values():
94-                inputs_dict["start_positions"] = tf.zeros(self.model_tester.batch_size, dtype=tf.int32)
95-                inputs_dict["end_positions"] = tf.zeros(self.model_tester.batch_size, dtype=tf.int32)
96-            elif model_class in TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING.values():
97-                inputs_dict["labels"] = tf.zeros(self.model_tester.batch_size, dtype=tf.int32)
98-            elif model_class in [
99-                *TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING.values(),
100-                *TF_MODEL_FOR_CAUSAL_LM_MAPPING.values(),
101-                *TF_MODEL_FOR_MASKED_LM_MAPPING.values(),
--
117:            outputs = model(self._prepare_for_class(inputs_dict, model_class))
118-
119-            with tempfile.TemporaryDirectory() as tmpdirname:
120-                model.save_pretrained(tmpdirname)
121-                model = model_class.from_pretrained(tmpdirname)
122:                after_outputs = model(self._prepare_for_class(inputs_dict, model_class))
123-
124-                self.assert_outputs_same(after_outputs, outputs)
125-
126-    def test_graph_mode(self):
127-        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
128-        for model_class in self.all_model_classes:
129:            inputs = self._prepare_for_class(inputs_dict, model_class)
130-            model = model_class(config)
131-
132-            @tf.function
71:    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False):
72-        inputs_dict = copy.deepcopy(inputs_dict)
73-        if model_class in MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
74-            inputs_dict = {
75-                k: v.unsqueeze(1).expand(-1, self.model_tester.num_choices, -1).contiguous()
76-                if isinstance(v, torch.Tensor) and v.ndim > 1
77-                else v
78-                for k, v in inputs_dict.items()
79-            }
80-
81-        if return_labels:
82-            if model_class in MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
83-                inputs_dict["labels"] = torch.ones(self.model_tester.batch_size, dtype=torch.long, device=torch_device)
84-            elif model_class in MODEL_FOR_QUESTION_ANSWERING_MAPPING.values():
85-                inputs_dict["start_positions"] = torch.zeros(
86-                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
87-                )
88-                inputs_dict["end_positions"] = torch.zeros(
89-                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
90-                )
91-            elif model_class in MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING.values():

~~~

**Result 18**

~~~
Edited tests/test_modeling_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 19**

~~~
Edited tests/test_modeling_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "tests/test_modeling_tf_longformer.py",
 "old": "    @slow\n    def test_saved_model_with_attentions_output(self):\n        pass\n",
 "new": "    @slow\n    def test_saved_model_with_attentions_output(self):\n        pass\n\n    def test_global_attentions_output(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        tester = self.model_tester\n        shape = [tester.batch_size, tester.seq_length]\n        inputs_dict[\"attention_mask\"] = tf.ones(shape, dtype=tf.int32)\n\n        for num_global in (0, 2):\n            # the number of tokens with global attention differs between the examples\n            global_attention_mask = np.zeros(shape, dtype=np.int32)\n            if num_global > 0:\n                global_attention_mask[:, 0] = 1\n                global_attention_mask[1:, 2] = 1\n            inputs_dict[\"global_attention_mask\"] = tf.convert_to_tensor(global_attention_mask)\n\n            for model_class in self.all_model_classes:\n                model = model_class(config)\n                kwargs = {\"output_attentions\": True, \"output_hidden_states\": True}\n                outputs = model(dict(inputs_dict), return_dict=True, **kwargs)\n                tuple_outputs = model(dict(inputs_dict), return_dict=False, **kwargs)\n                outputs_without_attentions = model(dict(inputs_dict), return_dict=True)\n\n                self.assertEqual(len(outputs.attentions), tester.num_hidden_layers)\n                self.assertEqual(len(outputs.global_attentions), tester.num_hidden_layers)\n                self.assertIsNone(outputs_without_attentions.attentions)\n                self.assertIsNone(outputs_without_attentions.global_attentions)\n\n                prefix = [tester.batch_size, tester.num_attention_heads, tester.encoder_seq_length]\n                for local_attn, global_attn in zip(outputs.attentions, outputs.global_attentions):\n                    self.assertListEqual(shape_list(local_attn), prefix + [num_global + tester.attention_window + 1])\n                    self.assertListEqual(shape_list(global_attn), prefix + [num_global])\n                    # tokens with global attention only have weights in `global_attentions`\n                    if num_global > 0:\n                        self.assertTrue(np.all(local_attn[:, :, 0].numpy() == 0))\n                    local_sum = tf.reduce_sum(local_attn[:, :, 3 : tester.seq_length], axis=-1)\n                    tf.debugging.assert_near(local_sum, tf.ones_like(local_sum), atol=1e-5)\n                    global_sum = tf.reduce_sum(global_attn, axis=2)\n                    tf.debugging.assert_near(global_sum, tf.ones_like(global_sum), atol=1e-5)\n\n                # attentions are always last, and the tuple has the same content as the dict\n                self.assertEqual(len(tuple_outputs), len(outputs.to_tuple()))\n                for tuple_attn, dict_attn in zip(tuple_outputs[-1], outputs.attentions):\n                    tf.debugging.assert_near(tuple_attn, dict_attn, atol=1e-5)\n                for tuple_attn, dict_attn in zip(tuple_outputs[-2], outputs.global_attentions):\n                    tf.debugging.assert_near(tuple_attn, dict_attn, atol=1e-5)\n\n    def test_global_attentions_output_graph_mode(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        model = TFLongformerModel(config)\n        outputs = model(dict(inputs_dict), output_attentions=True, return_dict=True)\n        graph_outputs = tf.function(lambda x: model(x, output_attentions=True, return_dict=False))(dict(inputs_dict))\n        for graph_attn, attn in zip(graph_outputs[-1] + graph_outputs[-2], outputs.attentions + outputs.global_attentions):\n            tf.debugging.assert_near(graph_attn, attn, atol=1e-4)\n"
}
~~~

**Result 20**

~~~
Edited tests/test_modeling_tf_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "tests/test_modeling_tf_longformer.py",
 "old": "    @slow\n    def test_inference_no_head(self):",
 "new": "    def test_layer_attn_probs(self):\n        model = TFLongformerModel.from_pretrained(\"patrickvonplaten/longformer-random-tiny\", use_cdn=False)\n        layer = model.longformer.encoder.layer[0].attention.self_attention\n        hidden_states = tf.concat([self._get_hidden_states(), self._get_hidden_states() - 0.5], axis=0)\n        batch_size, seq_length, hidden_size = hidden_states.shape\n\n        # create attn mask\n        mask = np.array([[0, 0, 10000.0, -10000.0], [0, 10000.0, 10000.0, 10000.0]], dtype=np.float32)\n        attention_mask = tf.convert_to_tensor(mask)[:, :, None, None]\n        is_index_masked = tf.convert_to_tensor(mask < 0)\n        is_index_global_attn = tf.convert_to_tensor(mask > 0)\n        is_global_attn = tf.math.reduce_any(is_index_global_attn)\n\n        attn_output, local_attentions, global_attentions = layer(\n            [hidden_states, -tf.math.abs(attention_mask), is_index_masked, is_index_global_attn, is_global_attn, True]\n        )\n        attn_output, local_attentions, global_attentions = [\n            t.numpy() for t in (attn_output, local_attentions, global_attentions)\n        ]\n        value = layer.value(hidden_states).numpy().reshape(batch_size, seq_length, layer.num_heads, -1)\n        value_global = layer.value_global(hidden_states).numpy().reshape(batch_size, seq_length, layer.num_heads, -1)\n\n        window = layer.one_sided_attn_window_size\n        num_global = 3\n        self.assertEqual(local_attentions.shape, (2, 4, 2, num_global + 2 * window + 1))\n        self.assertEqual(global_attentions.shape, (2, 2, num_global, 4))\n\n        # tokens with global attention and masked tokens have weight 0 in the local attentions\n        self.assertTrue(np.all(local_attentions[0, 2:] == 0))\n        self.assertTrue(np.all(local_attentions[1, 1:] == 0))\n\n        # the outputs are the values weighted by the returned attentions\n        global_positions = [[2], [1, 2, 3]]\n        for batch, positions in enumerate(global_positions):\n            for token in range(seq_length):\n                if token in positions:\n                    probs = global_attentions[batch, :, positions.index(token)]\n                    expected = np.einsum(\"hs,shd->hd\", probs, value_global[batch])\n                elif mask[batch, token] < 0:\n                    continue\n                else:\n                    probs = local_attentions[batch, token]\n                    expected = sum(probs[:, i, None] * value[batch, pos] for i, pos in enumerate(positions))\n                    for offset in range(-window, window + 1):\n                        if 0 <= token + offset < seq_length:\n                            weight = probs[:, num_global + window + offset, None]\n                            expected = expected + weight * value[batch, token + offset]\n                self.assertTrue(np.allclose(attn_output[batch, token], expected.reshape(-1), atol=1e-5))\n\n    @slow\n    def test_inference_no_head(self):"
}
~~~

**Result 21**

~~~
Edited tests/test_modeling_tf_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
cd /testbed && sed -n 15,30p tests/test_modeling_tf_longformer.py
~~~

**Result 22**

~~~
exit code 0, 0.1s


import unittest

from transformers import is_tf_available
from transformers.testing_utils import require_sentencepiece, require_tf, require_tokenizers, slow

from .test_configuration_common import ConfigTester
from .test_modeling_tf_common import TFModelTesterMixin, ids_tensor


if is_tf_available():
    import tensorflow as tf

    from transformers import (
        LongformerConfig,

~~~

#### 23. edit

~~~
{
 "path": "tests/test_modeling_tf_longformer.py",
 "old": "import unittest\n\nfrom transformers import is_tf_available",
 "new": "import unittest\n\nimport numpy as np\n\nfrom transformers import is_tf_available"
}
~~~

**Result 23**

~~~
Edited tests/test_modeling_tf_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_longformer.py tests/test_modeling_tf_longformer.py -k \"global_attentions or attn_probs\" 2>&1 | grep -E \"^E  |FAILED|passed\" | head -40; sed -n 71,220p src/transformers/modeling_outputs.py | grep -n \"class\" ; grep -n \"^class \\(MaskedLMOutput\\|MultipleChoiceModelOutput\\|QuestionAnsweringModelOutput\\|SequenceClassifierOutput\\|TokenClassifierOutput\\)\" -A32 src/transformers/modeling_outputs.py",
 "timeout_s": 600
}
~~~

**Result 24**

~~~
exit code 0, 13.2s
E               RuntimeError: shape '[13, 4, 2, 8]' is invalid for input of size 2912
E           AttributeError: 'BaseModelOutputWithPooling' object has no attribute 'global_attentions'
E               RuntimeError: shape '[13, 4, 1, 8]' is invalid for input of size 2496
E               RuntimeError: shape '[2, 2, 3, 4]' is invalid for input of size 128
E               AttributeError: 'TFBaseModelOutputWithPooling' object has no attribute 'global_attentions'
E     tensorflow.python.framework.errors_impl.InvalidArgumentError: {{function_node __wrapped__AddV2_device_/job:localhost/replica:0/task:0/device:CPU:0}} Incompatible shapes: [5,13,4,8,5] vs. [13,32] [Op:AddV2] name:
E       ValueError: not enough values to unpack (expected 3, got 2)
FAILED tests/test_modeling_longformer.py::LongformerModelTest::test_global_attentions_output
FAILED tests/test_modeling_longformer.py::LongformerModelTest::test_no_global_attentions_without_global_attention
FAILED tests/test_modeling_longformer.py::LongformerModelTest::test_training_with_global_attentions_output
FAILED tests/test_modeling_longformer.py::LongformerModelIntegrationTest::test_layer_attn_probs
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_global_attentions_output
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_global_attentions_output_graph_mode
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_layer_attn_probs
32:@dataclass
33:class Seq2SeqModelOutput(ModelOutput):
35:    Base class for model encoder's outputs that also contains : pre-computed hidden states that can speed up sequential
85:@dataclass
86:class CausalLMOutput(ModelOutput):
88:    Base class for causal language model (or autoregressive) outputs.
114:@dataclass
115:class CausalLMOutputWithPast(ModelOutput):
117:    Base class for causal language model (or autoregressive) outputs.
150:@dataclass
221:class SequenceClassifierOutputWithPast(ModelOutput):
222-    """
223-    Base class for outputs of sentence classification models.
224-
225-    Args:
226-        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
227-            Classification (or regression if config.num_labels==1) loss.
228-        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, config.num_labels)`):
229-            Classification (or regression if config.num_labels==1) scores (before SoftMax).
230-        past_key_values (:obj:`List[torch.FloatTensor]`, `optional`, returned when ``use_cache=True`` is passed or when ``config.use_cache=True``):
231-            List of :obj:`torch.FloatTensor` of length :obj:`config.n_layers`, with each tensor of shape :obj:`(2,
232-            batch_size, num_heads, sequence_length, embed_size_per_head)`).
233-
234-            Contains pre-computed hidden-states (key and values in the attention blocks) that can be used (see
235-            ``past_key_values`` input) to speed up sequential decoding.
236-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
237-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
238-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
239-
240-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
241-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
242-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
243-            sequence_length, sequence_length)`.
244-
245-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
246-            heads.
247-    """
248-
249-    loss: Optional[torch.FloatTensor] = None
250-    logits: torch.FloatTensor = None
251-    past_key_values: Optional[List[torch.FloatTensor]] = None
252-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
253-    attentions: Optional[Tuple[torch.FloatTensor]] = None
--
257:class MaskedLMOutput(ModelOutput):
258-    """
259-    Base class for masked language models outputs.
260-
261-    Args:
262-        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
263-            Masked language modeling (MLM) loss.
264-        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
265-            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
266-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
267-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
268-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
269-
270-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
271-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
272-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
273-            sequence_length, sequence_length)`.
274-
275-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
276-            heads.
277-    """
278-
279-    loss: Optional[torch.FloatTensor] = None
280-    logits: torch.FloatTensor = None
281-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
282-    attentions: Optional[Tuple[torch.FloatTensor]] = None
283-
284-
285-@dataclass
286-class Seq2SeqLMOutput(ModelOutput):
287-    """
288-    Base class for sequence-to-sequence language models outputs.
289-
--
368:class SequenceClassifierOutput(ModelOutput):
369-    """
370-    Base class for outputs of sentence classification models.
371-
372-    Args:
373-        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
374-            Classification (or regression if config.num_labels==1) loss.
375-        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, config.num_labels)`):
376-            Classification (or regression if config.num_labels==1) scores (before SoftMax).
377-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
378-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
379-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
380-
381-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
382-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
383-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
384-            sequence_length, sequence_length)`.
385-
386-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
387-            heads.
388-    """
389-
390-    loss: Optional[torch.FloatTensor] = None
391-    logits: torch.FloatTensor = None
392-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
393-    attentions: Optional[Tuple[torch.FloatTensor]] = None
394-
395-
396-@dataclass
397-class Seq2SeqSequenceClassifierOutput(ModelOutput):
398-    """
399-    Base class for outputs of sequence-to-sequence sentence classification models.
400-
--
449:class MultipleChoiceModelOutput(ModelOutput):
450-    """
451-    Base class for outputs of multiple choice models.
452-
453-    Args:
454-        loss (:obj:`torch.FloatTensor` of shape `(1,)`, `optional`, returned when :obj:`labels` is provided):
455-            Classification loss.
456-        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, num_choices)`):
457-            `num_choices` is the second dimension of the input tensors. (see `input_ids` above).
458-
459-            Classification scores (before SoftMax).
460-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
461-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
462-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
463-
464-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
465-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
466-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
467-            sequence_length, sequence_length)`.
468-
469-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
470-            heads.
471-    """
472-
473-    loss: Optional[torch.FloatTensor] = None
474-    logits: torch.FloatTensor = None
475-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
476-    attentions: Optional[Tuple[torch.FloatTensor]] = None
477-
478-
479-@dataclass
480:class TokenClassifierOutput(ModelOutput):
481-    """
482-    Base class for outputs of token classification models.
483-
484-    Args:
485-        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when ``labels`` is provided) :
486-            Classification loss.
487-        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.num_labels)`):
488-            Classification scores (before SoftMax).
489-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
490-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
491-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
492-
493-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
494-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
495-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
496-            sequence_length, sequence_length)`.
497-
498-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
499-            heads.
500-    """
501-
502-    loss: Optional[torch.FloatTensor] = None
503-    logits: torch.FloatTensor = None
504-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
505-    attentions: Optional[Tuple[torch.FloatTensor]] = None
506-
507-
508-@dataclass
509:class QuestionAnsweringModelOutput(ModelOutput):
510-    """
511-    Base class for outputs of question answering models.
512-
513-    Args:
514-        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
515-            Total span extraction loss is the sum of a Cross-Entropy for the start and end positions.
516-        start_logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length)`):
517-            Span-start scores (before SoftMax).
518-        end_logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length)`):
519-            Span-end scores (before SoftMax).
520-        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
521-            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
522-            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
523-
524-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
525-        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
526-            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
527-            sequence_length, sequence_length)`.
528-
529-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
530-            heads.
531-    """
532-
533-    loss: Optional[torch.FloatTensor] = None
534-    start_logits: torch.FloatTensor = None
535-    end_logits: torch.FloatTensor = None
536-    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
537-    attentions: Optional[Tuple[torch.FloatTensor]] = None
538-
539-
540-@dataclass
541-class Seq2SeqQuestionAnsweringModelOutput(ModelOutput):

~~~

**Assistant**

~~~
These all fail for the issue's reason: the global output is missing, or the old `view` breaks. Next is the PyTorch source.
~~~

#### 25. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "import math\nimport warnings\n\nimport torch",
 "new": "import math\nimport warnings\nfrom dataclasses import dataclass\nfrom typing import Optional, Tuple\n\nimport torch"
}
~~~

**Result 25**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "from .file_utils import (\n    add_code_sample_docstrings,\n    add_start_docstrings,\n    add_start_docstrings_to_model_forward,\n    replace_return_docstrings,\n)\nfrom .modeling_outputs import (\n    BaseModelOutput,\n    BaseModelOutputWithPooling,\n    MaskedLMOutput,\n    MultipleChoiceModelOutput,\n    QuestionAnsweringModelOutput,\n    SequenceClassifierOutput,\n    TokenClassifierOutput,\n)\n",
 "new": "from .file_utils import (\n    ModelOutput,\n    add_code_sample_docstrings,\n    add_start_docstrings,\n    add_start_docstrings_to_model_forward,\n    replace_return_docstrings,\n)\n"
}
~~~

**Result 26**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "    # See all Longformer models at https://huggingface.co/models?filter=longformer\n]\n\n",
 "new": "    # See all Longformer models at https://huggingface.co/models?filter=longformer\n]\n\n\n# In all the outputs below `attentions` stays the last field, as for the other models of the library.\n\n\n@dataclass\nclass LongformerBaseModelOutput(ModelOutput):\n    \"\"\"\n    Base class for Longformer's outputs, with potential hidden states, local and global attentions.\n\n    Args:\n        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):\n            Sequence of hidden-states at the output of the last layer of the model.\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    last_hidden_state: torch.FloatTensor\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerBaseModelOutputWithPooling(ModelOutput):\n    \"\"\"\n    Base class for Longformer's outputs that also contains a pooling of the last hidden states.\n\n    Args:\n        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):\n            Sequence of hidden-states at the output of the last layer of the model.\n        pooler_output (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, hidden_size)`):\n            Last layer hidden-state of the first token of the sequence (classification token) further processed by a\n            Linear layer and a Tanh activation function. The Linear layer weights are trained from the next sentence\n            prediction (classification) objective during pretraining.\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    last_hidden_state: torch.FloatTensor\n    pooler_output: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerMaskedLMOutput(ModelOutput):\n    \"\"\"\n    Base class for masked language models outputs of Longformer.\n\n    Args:\n        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Masked language modeling (MLM) loss.\n        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):\n            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[torch.FloatTensor] = None\n    logits: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerSequenceClassifierOutput(ModelOutput):\n    \"\"\"\n    Base class for outputs of Longformer sentence classification models.\n\n    Args:\n        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Classification (or regression if config.num_labels==1) loss.\n        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, config.num_labels)`):\n            Classification (or regression if config.num_labels==1) scores (before SoftMax).\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[torch.FloatTensor] = None\n    logits: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerQuestionAnsweringModelOutput(ModelOutput):\n    \"\"\"\n    Base class for outputs of Longformer question answering models.\n\n    Args:\n        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Total span extraction loss is the sum of a Cross-Entropy for the start and end positions.\n        start_logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length)`):\n            Span-start scores (before SoftMax).\n        end_logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length)`):\n            Span-end scores (before SoftMax).\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[torch.FloatTensor] = None\n    start_logits: torch.FloatTensor = None\n    end_logits: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerTokenClassifierOutput(ModelOutput):\n    \"\"\"\n    Base class for outputs of Longformer token classification models.\n\n    Args:\n        loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when ``labels`` is provided) :\n            Classification loss.\n        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.num_labels)`):\n            Classification scores (before SoftMax).\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[torch.FloatTensor] = None\n    logits: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n\n@dataclass\nclass LongformerMultipleChoiceModelOutput(ModelOutput):\n    \"\"\"\n    Base class for outputs of Longformer multiple choice models.\n\n    Args:\n        loss (:obj:`torch.FloatTensor` of shape `(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Classification loss.\n        logits (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, num_choices)`):\n            `num_choices` is the second dimension of the input tensors. (see `input_ids` above).\n\n            Classification scores (before SoftMax).\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,\n            sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global\n            attention in an example of the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[torch.FloatTensor] = None\n    logits: torch.FloatTensor = None\n    hidden_states: Optional[Tuple[torch.FloatTensor]] = None\n    global_attentions: Optional[Tuple[torch.FloatTensor]] = None\n    attentions: Optional[Tuple[torch.FloatTensor]] = None\n\n"
}
~~~

**Result 27**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "            global_attn_output = self._compute_global_attn_output_from_hidden(",
 "new": "            global_attn_output, global_attn_probs = self._compute_global_attn_output_from_hidden("
}
~~~

**Result 28**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        attn_output = attn_output.transpose(0, 1)\n\n        if output_attentions:\n            if is_global_attn:\n                # With global attention, return global attention probabilities only\n                # batch_size x num_heads x max_num_global_attention_tokens x sequence_length\n                # which is the attention weights from tokens with global attention to all tokens\n                # It doesn't not return local attention\n                # In case of variable number of global attention in the rows of a batch,\n                # attn_probs are padded with -10000.0 attention scores\n                attn_probs = attn_probs.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)\n            else:\n                # without global attention, return local attention probabilities\n                # batch_size x num_heads x sequence_length x window_size\n                # which is the attention weights of every token attending to its neighbours\n                attn_probs = attn_probs.permute(0, 2, 1, 3)\n\n        outputs = (attn_output, attn_probs) if output_attentions else (attn_output,)\n        return outputs",
 "new": "        outputs = (attn_output.transpose(0, 1),)\n\n        if output_attentions:\n            # The local attention weights of tokens with global attention were not used to compute the output.\n            # Set them to 0, the weights that were used are in `global_attn_probs`.\n            # Not done in-place because `attn_probs` is needed to compute the gradients.\n            attn_probs = attn_probs.masked_fill(is_index_global_attn[:, :, None, None], 0.0)\n\n            # local attention: weights of every token attending to tokens with global attention and to its neighbours\n            # batch_size x sequence_length x num_heads x (max_num_global_attn_indices + window_size + 1)\n            outputs = outputs + (attn_probs,)\n\n            if is_global_attn:\n                # global attention: weights of tokens with global attention attending to all tokens\n                # batch_size x num_heads x max_num_global_attn_indices x sequence_length\n                # In case of variable number of global attention in the rows of a batch,\n                # the weights are padded with the softmax of -10000.0 attention scores\n                outputs = outputs + (global_attn_probs,)\n\n        return outputs"
}
~~~

**Result 29**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "            batch_size, self.num_heads, max_num_global_attn_indices, self.head_dim\n        )\n        return global_attn_output\n",
 "new": "            batch_size, self.num_heads, max_num_global_attn_indices, self.head_dim\n        )\n        global_attn_probs = global_attn_probs.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)\n        return global_attn_output, global_attn_probs\n"
}
~~~

**Result 30**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        all_attentions = () if output_attentions else None\n        for i, layer_module",
 "new": "        all_attentions = () if output_attentions else None  # local attentions\n        is_global_attn = output_attentions and attention_mask is not None and (attention_mask > 0).any().item()\n        all_global_attentions = () if is_global_attn else None\n\n        for i, layer_module"
}
~~~

**Result 31**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "                all_attentions = all_attentions + (layer_outputs[1],)\n\n        # Add last layer\n        if output_hidden_states:\n            all_hidden_states = all_hidden_states + (hidden_states,)\n\n        if not return_dict:\n            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)\n        return BaseModelOutput(\n            last_hidden_state=hidden_states, hidden_states=all_hidden_states, attentions=all_attentions\n        )",
 "new": "                # batch_size x num_heads x sequence_length x (max_num_global_attn_indices + window_size + 1)\n                all_attentions = all_attentions + (layer_outputs[1].transpose(1, 2),)\n\n                if is_global_attn:\n                    # batch_size x num_heads x sequence_length x max_num_global_attn_indices\n                    all_global_attentions = all_global_attentions + (layer_outputs[2].transpose(2, 3),)\n\n        # Add last layer\n        if output_hidden_states:\n            all_hidden_states = all_hidden_states + (hidden_states,)\n\n        if not return_dict:\n            return tuple(\n                v for v in [hidden_states, all_hidden_states, all_global_attentions, all_attentions] if v is not None\n            )\n        return LongformerBaseModelOutput(\n            last_hidden_state=hidden_states,\n            hidden_states=all_hidden_states,\n            global_attentions=all_global_attentions,\n            attentions=all_attentions,\n        )"
}
~~~

**Result 32**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "            attentions=encoder_outputs.attentions,",
 "new": "            global_attentions=encoder_outputs.global_attentions,\n            attentions=encoder_outputs.attentions,"
}
~~~

**Result 33**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "            attentions=outputs.attentions,",
 "new": "            global_attentions=outputs.global_attentions,\n            attentions=outputs.attentions,",
 "replace_all": true
}
~~~

**Result 34**

~~~
Edited src/transformers/modeling_longformer.py (5 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return BaseModelOutputWithPooling(",
 "new": "        return LongformerBaseModelOutputWithPooling("
}
~~~

**Result 35**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return MaskedLMOutput(",
 "new": "        return LongformerMaskedLMOutput("
}
~~~

**Result 36**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return SequenceClassifierOutput(",
 "new": "        return LongformerSequenceClassifierOutput("
}
~~~

**Result 37**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return QuestionAnsweringModelOutput(",
 "new": "        return LongformerQuestionAnsweringModelOutput("
}
~~~

**Result 38**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return TokenClassifierOutput(",
 "new": "        return LongformerTokenClassifierOutput("
}
~~~

**Result 39**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "        return MultipleChoiceModelOutput(",
 "new": "        return LongformerMultipleChoiceModelOutput("
}
~~~

**Result 40**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=BaseModelOutputWithPooling",
 "new": "output_type=LongformerBaseModelOutputWithPooling"
}
~~~

**Result 41**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=MaskedLMOutput",
 "new": "output_type=LongformerMaskedLMOutput"
}
~~~

**Result 42**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=SequenceClassifierOutput",
 "new": "output_type=LongformerSequenceClassifierOutput"
}
~~~

**Result 43**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=QuestionAnsweringModelOutput",
 "new": "output_type=LongformerQuestionAnsweringModelOutput"
}
~~~

**Result 44**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=TokenClassifierOutput",
 "new": "output_type=LongformerTokenClassifierOutput"
}
~~~

**Result 45**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "src/transformers/modeling_longformer.py",
 "old": "output_type=MultipleChoiceModelOutput",
 "new": "output_type=LongformerMultipleChoiceModelOutput"
}
~~~

**Result 46**

~~~
Edited src/transformers/modeling_longformer.py (1 replacement(s)).
~~~

#### 47. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_longformer.py 2>&1 | grep -E \"^E  |FAILED|passed\" | head -40; grep -n \"^class \\(TFMaskedLMOutput\\|TFQuestionAnsweringModelOutput\\)\" -A32 src/transformers/modeling_tf_outputs.py",
 "timeout_s": 600
}
~~~

**Result 47**

~~~
exit code 0, 14.8s
39 passed, 4 skipped, 1 warning in 8.90s
224:class TFMaskedLMOutput(ModelOutput):
225-    """
226-    Base class for masked language models outputs.
227-
228-    Args:
229-        loss (:obj:`tf.Tensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
230-            Masked language modeling (MLM) loss.
231-        logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
232-            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
233-        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
234-            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of
235-            shape :obj:`(batch_size, sequence_length, hidden_size)`.
236-
237-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
238-        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
239-            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length,
240-            sequence_length)`.
241-
242-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
243-            heads.
244-    """
245-
246-    loss: Optional[tf.Tensor] = None
247-    logits: tf.Tensor = None
248-    hidden_states: Optional[Tuple[tf.Tensor]] = None
249-    attentions: Optional[Tuple[tf.Tensor]] = None
250-
251-
252-@dataclass
253-class TFSeq2SeqLMOutput(ModelOutput):
254-    """
255-    Base class for sequence-to-sequence language models outputs.
256-
--
473:class TFQuestionAnsweringModelOutput(ModelOutput):
474-    """
475-    Base class for outputs of question answering models.
476-
477-    Args:
478-        loss (:obj:`tf.Tensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):
479-            Total span extraction loss is the sum of a Cross-Entropy for the start and end positions.
480-        start_logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length)`):
481-            Span-start scores (before SoftMax).
482-        end_logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length)`):
483-            Span-end scores (before SoftMax).
484-        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
485-            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of
486-            shape :obj:`(batch_size, sequence_length, hidden_size)`.
487-
488-            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
489-        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
490-            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length,
491-            sequence_length)`.
492-
493-            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
494-            heads.
495-    """
496-
497-    loss: Optional[tf.Tensor] = None
498-    start_logits: tf.Tensor = None
499-    end_logits: tf.Tensor = None
500-    hidden_states: Optional[Tuple[tf.Tensor]] = None
501-    attentions: Optional[Tuple[tf.Tensor]] = None
502-
503-
504-@dataclass
505-class TFSeq2SeqQuestionAnsweringModelOutput(ModelOutput):

~~~

**Assistant**

~~~
PyTorch passes. TensorFlow is next, with the same semantics.
~~~

#### 48. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "import tensorflow as tf\n\nfrom transformers.activations_tf import get_tf_activation\n\nfrom .configuration_longformer import LongformerConfig\nfrom .file_utils import add_code_sample_docstrings, add_start_docstrings, add_start_docstrings_to_model_forward\nfrom .modeling_tf_outputs import (\n    TFBaseModelOutput,\n    TFBaseModelOutputWithPooling,\n    TFMaskedLMOutput,\n    TFQuestionAnsweringModelOutput,\n)\n",
 "new": "from dataclasses import dataclass\nfrom typing import Optional, Tuple\n\nimport tensorflow as tf\n\nfrom transformers.activations_tf import get_tf_activation\n\nfrom .configuration_longformer import LongformerConfig\nfrom .file_utils import (\n    ModelOutput,\n    add_code_sample_docstrings,\n    add_start_docstrings,\n    add_start_docstrings_to_model_forward,\n)\n"
}
~~~

**Result 48**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "    # See all Longformer models at https://huggingface.co/models?filter=longformer\n]\n\n",
 "new": "    # See all Longformer models at https://huggingface.co/models?filter=longformer\n]\n\n\n# In all the outputs below `attentions` stays the last field, as for the other models of the library.\n\n\n@dataclass\nclass TFLongformerBaseModelOutput(ModelOutput):\n    \"\"\"\n    Base class for Longformer's outputs, with potential hidden states, local and global attentions.\n\n    Args:\n        last_hidden_state (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):\n            Sequence of hidden-states at the output of the last layer of the model.\n        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of\n            shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x)`,\n            where ``x`` is the largest number of tokens with global attention in an example of the batch (0 if there\n            are none).\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +\n            attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    last_hidden_state: tf.Tensor = None\n    hidden_states: Optional[Tuple[tf.Tensor]] = None\n    global_attentions: Optional[Tuple[tf.Tensor]] = None\n    attentions: Optional[Tuple[tf.Tensor]] = None\n\n\n@dataclass\nclass TFLongformerBaseModelOutputWithPooling(ModelOutput):\n    \"\"\"\n    Base class for Longformer's outputs that also contains a pooling of the last hidden states.\n\n    Args:\n        last_hidden_state (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):\n            Sequence of hidden-states at the output of the last layer of the model.\n        pooler_output (:obj:`tf.Tensor` of shape :obj:`(batch_size, hidden_size)`):\n            Last layer hidden-state of the first token of the sequence (classification token) further processed by a\n            Linear layer and a Tanh activation function. The Linear layer weights are trained from the next sentence\n            prediction (classification) objective during pretraining.\n        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of\n            shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x)`,\n            where ``x`` is the largest number of tokens with global attention in an example of the batch (0 if there\n            are none).\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +\n            attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    last_hidden_state: tf.Tensor = None\n    pooler_output: tf.Tensor = None\n    hidden_states: Optional[Tuple[tf.Tensor]] = None\n    global_attentions: Optional[Tuple[tf.Tensor]] = None\n    attentions: Optional[Tuple[tf.Tensor]] = None\n\n\n@dataclass\nclass TFLongformerMaskedLMOutput(ModelOutput):\n    \"\"\"\n    Base class for masked language models outputs of Longformer.\n\n    Args:\n        loss (:obj:`tf.Tensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Masked language modeling (MLM) loss.\n        logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):\n            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).\n        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of\n            shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x)`,\n            where ``x`` is the largest number of tokens with global attention in an example of the batch (0 if there\n            are none).\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +\n            attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[tf.Tensor] = None\n    logits: tf.Tensor = None\n    hidden_states: Optional[Tuple[tf.Tensor]] = None\n    global_attentions: Optional[Tuple[tf.Tensor]] = None\n    attentions: Optional[Tuple[tf.Tensor]] = None\n\n\n@dataclass\nclass TFLongformerQuestionAnsweringModelOutput(ModelOutput):\n    \"\"\"\n    Base class for outputs of Longformer question answering models.\n\n    Args:\n        loss (:obj:`tf.Tensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided):\n            Total span extraction loss is the sum of a Cross-Entropy for the start and end positions.\n        start_logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length)`):\n            Span-start scores (before SoftMax).\n        end_logits (:obj:`tf.Tensor` of shape :obj:`(batch_size, sequence_length)`):\n            Span-end scores (before SoftMax).\n        hidden_states (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):\n            Tuple of :obj:`tf.Tensor` (one for the output of the embeddings + one for the output of each layer) of\n            shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        global_attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x)`,\n            where ``x`` is the largest number of tokens with global attention in an example of the batch (0 if there\n            are none).\n\n            Global attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token with global attention (last\n            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are\n            padded with meaningless values in the last dimension.\n        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):\n            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +\n            attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of\n            the batch.\n\n            Local attentions weights after the attention softmax, used to compute the weighted average in the\n            self-attention heads. Those are the attention weights from every token in the sequence to every token with\n            global attention (first ``x`` values) and to every token in the attention window (remaining\n            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /\n            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the\n            attention window. The weights from tokens with global attention are all 0, their values are in\n            :obj:`global_attentions`.\n    \"\"\"\n\n    loss: Optional[tf.Tensor] = None\n    start_logits: tf.Tensor = None\n    end_logits: tf.Tensor = None\n    hidden_states: Optional[Tuple[tf.Tensor]] = None\n    global_attentions: Optional[Tuple[tf.Tensor]] = None\n    attentions: Optional[Tuple[tf.Tensor]] = None\n\n"
}
~~~

**Result 49**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        attn_output = tf.cond(\n            is_global_attn,\n            lambda: self._compute_global_attn_output_from_hidden(",
 "new": "        attn_output, global_attn_probs = tf.cond(\n            is_global_attn,\n            lambda: self._compute_global_attn_output_from_hidden("
}
~~~

**Result 50**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "            lambda: attn_output,\n        )\n\n        # GLOBAL ATTN:\n        # With global attention, return global attention probabilities only\n        # batch_size x num_heads x max_num_global_attention_tokens x sequence_length\n        # which is the attention weights from tokens with global attention to all tokens\n        # It doesn't not return local attention\n        # In case of variable number of global attention in the rows of a batch,\n        # attn_probs are padded with -10000.0 attention scores\n        # LOCAL ATTN:\n        # without global attention, return local attention probabilities\n        # batch_size x num_heads x sequence_length x window_size\n        # which is the attention weights of every token attending to its neighbours\n        attn_probs = tf.cond(\n            is_global_attn,\n            lambda: self._get_global_attn_probs(attn_probs, max_num_global_attn_indices),\n            lambda: attn_probs,\n        )\n\n        outputs = (attn_output, attn_probs)\n\n        return outputs\n\n    @staticmethod\n    def _get_global_attn_probs(attn_probs, max_num_global_attn_indices):\n        # pad attn_probs to max length with 0.0 since global attn did not attend there\n        attn_probs = tf.concat(\n            [\n                attn_probs[:, :, :, :max_num_global_attn_indices],\n                tf.zeros_like(attn_probs)[:, :, :, max_num_global_attn_indices:],\n            ],\n            axis=-1,\n        )\n        return attn_probs\n",
 "new": "            lambda: (attn_output, tf.zeros((batch_size, self.num_heads, max_num_global_attn_indices, seq_len))),\n        )\n\n        # The local attention weights of tokens with global attention were not used to compute the output.\n        # Set them to 0, the weights that were used are in `global_attn_probs`.\n        attn_probs = tf.where(\n            tf.broadcast_to(is_index_global_attn[:, :, None, None], shape_list(attn_probs)),\n            0.0,\n            attn_probs,\n        )\n\n        # LOCAL ATTN:\n        # weights of every token attending to tokens with global attention and to its neighbours\n        # batch_size x sequence_length x num_heads x (max_num_global_attn_indices + window_size + 1)\n        # GLOBAL ATTN:\n        # weights of tokens with global attention attending to all tokens\n        # batch_size x num_heads x max_num_global_attn_indices x sequence_length\n        # In case of variable number of global attention in the rows of a batch,\n        # the weights are padded with the softmax of -10000.0 attention scores\n        outputs = (attn_output, attn_probs, global_attn_probs)\n\n        return outputs\n"
}
~~~

**Result 51**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "            attn_output, is_index_global_attn_nonzero, nonzero_global_attn_output\n        )\n\n        return attn_output\n",
 "new": "            attn_output, is_index_global_attn_nonzero, nonzero_global_attn_output\n        )\n\n        global_attn_probs = tf.reshape(\n            global_attn_probs,\n            (batch_size, self.num_heads, max_num_global_attn_indices, seq_len),\n        )\n\n        return attn_output, global_attn_probs\n"
}
~~~

**Result 52**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        all_attentions = () if output_attentions else None\n\n        for i,",
 "new": "        all_attentions = () if output_attentions else None  # local attentions\n        all_global_attentions = () if output_attentions else None\n\n        for i,"
}
~~~

**Result 53**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "                all_attentions = all_attentions + (tf.transpose(layer_outputs[1], (0, 2, 1, 3)),)\n",
 "new": "                # batch_size x num_heads x sequence_length x (max_num_global_attn_indices + window_size + 1)\n                all_attentions = all_attentions + (tf.transpose(layer_outputs[1], (0, 2, 1, 3)),)\n\n                # batch_size x num_heads x sequence_length x max_num_global_attn_indices\n                all_global_attentions = all_global_attentions + (tf.transpose(layer_outputs[2], (0, 1, 3, 2)),)\n"
}
~~~

**Result 54**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)\n\n        return TFBaseModelOutput(\n            last_hidden_state=hidden_states,\n            hidden_states=all_hidden_states,\n",
 "new": "            return tuple(\n                v for v in [hidden_states, all_hidden_states, all_global_attentions, all_attentions] if v is not None\n            )\n\n        return TFLongformerBaseModelOutput(\n            last_hidden_state=hidden_states,\n            hidden_states=all_hidden_states,\n            global_attentions=all_global_attentions,\n"
}
~~~

**Result 55**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        return TFBaseModelOutputWithPooling(\n            last_hidden_state=sequence_output,\n            pooler_output=pooled_output,\n            hidden_states=encoder_outputs.hidden_states,\n",
 "new": "        return TFLongformerBaseModelOutputWithPooling(\n            last_hidden_state=sequence_output,\n            pooler_output=pooled_output,\n            hidden_states=encoder_outputs.hidden_states,\n            global_attentions=encoder_outputs.global_attentions,\n"
}
~~~

**Result 56**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "            attentions=outputs.attentions,",
 "new": "            global_attentions=outputs.global_attentions,\n            attentions=outputs.attentions,",
 "replace_all": true
}
~~~

**Result 57**

~~~
Edited src/transformers/modeling_tf_longformer.py (2 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        return TFMaskedLMOutput(",
 "new": "        return TFLongformerMaskedLMOutput("
}
~~~

**Result 58**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        return TFQuestionAnsweringModelOutput(",
 "new": "        return TFLongformerQuestionAnsweringModelOutput("
}
~~~

**Result 59**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "output_type=TFMaskedLMOutput",
 "new": "output_type=TFLongformerMaskedLMOutput"
}
~~~

**Result 60**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "output_type=TFQuestionAnsweringModelOutput",
 "new": "output_type=TFLongformerQuestionAnsweringModelOutput"
}
~~~

**Result 61**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 62. edit

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "docs/source/model_doc/longformer.rst",
 "old": ".. autoclass:: transformers.LongformerTokenizerFast\n    :members: \n\n",
 "new": ".. autoclass:: transformers.LongformerTokenizerFast\n    :members: \n\n\nLongformer specific outputs\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n\n.. autoclass:: transformers.modeling_longformer.LongformerBaseModelOutput\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerBaseModelOutputWithPooling\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerMaskedLMOutput\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerSequenceClassifierOutput\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerMultipleChoiceModelOutput\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerTokenClassifierOutput\n    :members:\n\n.. autoclass:: transformers.modeling_longformer.LongformerQuestionAnsweringModelOutput\n    :members:\n\n.. autoclass:: transformers.modeling_tf_longformer.TFLongformerBaseModelOutput\n    :members:\n\n.. autoclass:: transformers.modeling_tf_longformer.TFLongformerBaseModelOutputWithPooling\n    :members:\n\n.. autoclass:: transformers.modeling_tf_longformer.TFLongformerMaskedLMOutput\n    :members:\n\n.. autoclass:: transformers.modeling_tf_longformer.TFLongformerQuestionAnsweringModelOutput\n    :members:\n\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 62**

~~~
Edited docs/source/model_doc/longformer.rst (1 replacement(s)).
~~~

#### 63. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_longformer.py tests/test_modeling_tf_longformer.py 2>&1 | grep -E \"^E  .*Error|FAILED|passed\" | head -40; F=\"src/transformers/modeling_longformer.py src/transformers/modeling_tf_longformer.py\"; python utils/check_copies.py; python utils/check_repo.py 2>&1 | tail -5; python utils/style_doc.py $F docs/source/model_doc/longformer.rst --max_len 119 --check_only; black --check --line-length 119 $F tests/test_modeling*longformer.py; flake8 $F tests/test_modeling*longformer.py; isort --check-only $F; git status --short",
 "timeout_s": 1200
}
~~~

**Result 63**

~~~
exit code 0, 117.5s
          a value which can be passed to the Tensor constructor to create one.
E                                           tensorflow.python.framework.errors_impl.InvalidArgumentError: {{function_node __inference_<lambda>_254134}} condition [13,8,4,5], then [], and else [13,8,4,6] must be broadcastable
E       TypeError: Exception encountered when calling layer 'tf_longformer_for_masked_lm_14' (type TFLongformerForMaskedLM).
E           TypeError: Exception encountered when calling layer 'tf_longformer_for_question_answering_14' (type TFLongformerForQuestionAnswering).
E               IndexError: list index out of range
E       TypeError: Exception encountered when calling layer 'tf_longformer_for_masked_lm_16' (type TFLongformerForMaskedLM).
E               ValueError: in user code:
E                   ValueError: `logits` and `labels` must have the same shape, received ((None, 7, 3) vs (None, 1)).
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_global_attentions_output_graph_mode
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_masked_lm
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_question_answering
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_loss_computation
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_model_outputs_equivalence
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_train_pipeline_custom_model
6 failed, 66 passed, 10 skipped, 2 warnings in 105.55s (0:01:45)
2026-12-23 06:24:26.804927: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
Checking all models are properly tested.
Checking all models are properly documented.
/bin/bash: line 1: black: command not found
/bin/bash: line 1: flake8: command not found
/bin/bash: line 1: isort: command not found
 M docs/source/model_doc/longformer.rst
 M src/transformers/modeling_longformer.py
 M src/transformers/modeling_tf_longformer.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_tf_longformer.py

~~~

**Assistant**

~~~
One real failure of mine, in graph mode; the other five are the baseline ones. I'll see whether it comes from my new `tf.where` or was already there.
~~~

#### 64. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_tf_longformer.py -k \"output_graph_mode\" 2>&1 | grep -vE \"^E? +File \\\"/usr\" | grep -E \"^E\" | head -60; sed -n 126,150p tests/test_modeling_tf_common.py; grep -n \"def shape_list\" -A15 src/transformers/modeling_tf_utils.py",
 "timeout_s": 600
}
~~~

#### 65. bash

~~~
{
 "command": "mkdir -p /tmp/orig /tmp/s && cd /testbed && git archive HEAD src | tar -x -C /tmp/orig && cat > /tmp/s/g.py <<'E'\nimport sys, tensorflow as tf, transformers\nfrom transformers import LongformerConfig, TFLongformerModel\nprint(transformers.__file__)\nc=LongformerConfig(vocab_size=99,hidden_size=32,num_hidden_layers=2,num_attention_heads=4,intermediate_size=37,attention_window=4,max_position_embeddings=512,type_vocab_size=16)\nm=TFLongformerModel(c)\nids=tf.random.uniform((3,7),2,99,dtype=tf.int32)\ng=tf.concat([tf.zeros((3,6),tf.int32),tf.ones((3,1),tf.int32)],1)\nx={\"input_ids\":ids,\"global_attention_mask\":g}\nfor att in (False, True):\n    try:\n        o=tf.function(lambda x:m(x,output_attentions=att,return_dict=False))(x)\n        print(att,\"ok\",[t.shape for t in tf.nest.flatten(o)])\n    except Exception as e: print(att,\"ERR\",str(e)[-300:])\nE\nPYTHONPATH=/tmp/orig/src python /tmp/s/g.py 2>&1 | grep -v \"^20\"; python /tmp/s/g.py 2>&1 | grep -v \"^20\"",
 "timeout_s": 600
}
~~~

**Result 64**

~~~
exit code 0, 13.7s
E                                           tensorflow.python.framework.errors_impl.InvalidArgumentError: {{function_node __inference_<lambda>_12856}} condition [13,8,4,5], then [], and else [13,8,4,6] must be broadcastable
E                                           	 [[{{node tf_longformer_model/longformer/encoder/layer_._0/attention/self/SelectV2_5}}]] [Op:__inference_<lambda>_12856]
    def test_graph_mode(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        for model_class in self.all_model_classes:
            inputs = self._prepare_for_class(inputs_dict, model_class)
            model = model_class(config)

            @tf.function
            def run_in_graph_mode():
                return model(inputs)

            outputs = run_in_graph_mode()
            self.assertIsNotNone(outputs)

    def test_forward_signature(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            signature = inspect.signature(model.call)
            # signature.parameters is an OrderedDict => so arg_names order is deterministic
            arg_names = [*signature.parameters.keys()]

            if model.config.is_encoder_decoder:
                expected_arg_names = [
                    "inputs",
1015:def shape_list(x: tf.Tensor) -> List[int]:
1016-    """
1017-    Deal with dynamic shape in tensorflow cleanly.
1018-
1019-    Args:
1020-        x (:obj:`tf.Tensor`): The tensor we want the shape of.
1021-
1022-    Returns:
1023-        :obj:`List[int]`: The shape of the tensor as a list.
1024-    """
1025-    static = x.shape.as_list()
1026-    dynamic = tf.shape(x)
1027-    return [dynamic[i] if s is None else s for i, s in enumerate(static)]
1028-
1029-
1030-def get_initializer(initializer_range: float = 0.02) -> tf.initializers.TruncatedNormal:

~~~

**Result 65**

~~~
exit code 0, 23.3s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
/tmp/orig/src/transformers/__init__.py
False ok [TensorShape([3, 7, 32]), TensorShape([3, 32])]
True ok [TensorShape([3, 7, 32]), TensorShape([3, 32]), TensorShape([3, 4, 8, 5]), TensorShape([3, 4, 8, 5])]
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
/testbed/src/transformers/__init__.py
False ok [TensorShape([3, 7, 32]), TensorShape([3, 32])]
True ERR {{function_node __inference_<lambda>_9070}} condition [3,8,4,5], then [], and else [3,8,4,6] must be broadcastable
	 [[{{node tf_longformer_model/longformer/encoder/layer_._0/attention/self/SelectV2_5}}]] [Op:__inference_<lambda>_9070]

~~~

**Assistant**

~~~
The same graph works without attentions, so a static shape for `attn_probs` is wrong at that point. I need to find where that shape comes from before choosing a fix.
~~~

#### 66. bash

~~~
{
 "command": "cat > /tmp/s/h.py <<'E'\nimport tensorflow as tf, transformers.modeling_tf_longformer as L\nfrom transformers import LongformerConfig, TFLongformerModel\nc=LongformerConfig(vocab_size=99,hidden_size=32,num_hidden_layers=1,num_attention_heads=4,intermediate_size=37,attention_window=4,max_position_embeddings=512,type_vocab_size=16)\nm=TFLongformerModel(c)\nsl=L.shape_list\nimport inspect\ndef traced(x):\n    f=inspect.stack()[1]\n    if 380<f.lineno and f.function in(\"call\",\"_sliding_chunks_matmul_attn_probs_value\"): print(f.function,f.lineno,x.name,x.shape)\n    return sl(x)\nL.shape_list=traced\nids=tf.random.uniform((3,7),2,99,dtype=tf.int32)\ng=tf.concat([tf.zeros((3,6),tf.int32),tf.ones((3,1),tf.int32)],1)\nm(ids)\nprint(\"GRAPH\")\ntf.function(lambda x:m(x)[0]).get_concrete_function({\"input_ids\":ids,\"global_attention_mask\":g})\nE\ncd /testbed && python /tmp/s/h.py 2>&1 | sed -n '/GRAPH/,$p'; grep -n \"_sliding_chunks_matmul_attn_probs_value(self\" -A45 src/transformers/modeling_tf_longformer.py",
 "timeout_s": 600
}
~~~

**Result 66**

~~~
exit code 0, 5.7s
906:    def _sliding_chunks_matmul_attn_probs_value(self, attn_probs, value, window_overlap):
907-        """
908-        Same as _sliding_chunks_query_key_matmul but for attn_probs and value tensors. Returned tensor will be of the
909-        same shape as `attn_probs`
910-        """
911-
912-        batch_size, seq_len, num_heads, head_dim = shape_list(value)
913-
914-        tf.debugging.assert_equal(
915-            seq_len % (window_overlap * 2),
916-            0,
917-            message="Seq_len has to be multiple of 2 * window_overlap",
918-        )
919-        tf.debugging.assert_equal(
920-            shape_list(attn_probs)[:3],
921-            shape_list(value)[:3],
922-            message="value and attn_probs must have same dims (except head_dim)",
923-        )
924-        tf.debugging.assert_equal(
925-            shape_list(attn_probs)[3],
926-            2 * window_overlap + 1,
927-            message="attn_probs last dim has to be 2 * window_overlap + 1",
928-        )
929-
930-        chunks_count = seq_len // window_overlap - 1
931-
932-        # group batch_size and num_heads dimensions into one, then chunk seq_len into chunks of size 2 window overlap
933-        chunked_attn_probs = tf.reshape(
934-            tf.transpose(attn_probs, (0, 2, 1, 3)),
935-            (
936-                batch_size * num_heads,
937-                seq_len // window_overlap,
938-                window_overlap,
939-                2 * window_overlap + 1,
940-            ),
941-        )
942-
943-        # group batch_size and num_heads dimensions into one
944-        value = tf.reshape(
945-            tf.transpose(value, (0, 2, 1, 3)),
946-            (batch_size * num_heads, seq_len, head_dim),
947-        )
948-
949-        # pad seq_len with w at the beginning of the sequence and another window overlap at the end
950-        paddings = tf.constant([[0, 0], [window_overlap, window_overlap], [0, 0]], dtype=tf.dtypes.int32)
951-        padded_value = tf.pad(value, paddings, constant_values=-1)

~~~

#### 67. bash

~~~
{
 "command": "cd /testbed && sed -i 's/m(ids)$/m(ids,output_attentions=True)/' /tmp/s/h.py; python /tmp/s/h.py 2>&1 | grep -v \"^20\" | tail -40",
 "timeout_s": 600
}
~~~

**Result 67**

~~~
exit code 0, 4.9s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
Traceback (most recent call last):
  File "/tmp/s/h.py", line 14, in <module>
    m(ids,output_attentions=True)
  File "/usr/local/lib/python3.8/site-packages/keras/src/utils/traceback_utils.py", line 70, in error_handler
    raise e.with_traceback(filtered_tb) from None
  File "/testbed/src/transformers/modeling_tf_longformer.py", line 1817, in call
    outputs = self.longformer(inputs, **kwargs)
  File "/testbed/src/transformers/modeling_tf_longformer.py", line 1516, in call
    input_shape = shape_list(input_ids)
  File "/tmp/s/h.py", line 9, in traced
    if 380<f.lineno and f.function in("call","_sliding_chunks_matmul_attn_probs_value"): print(f.function,f.lineno,x.name,x.shape)
AttributeError: Exception encountered when calling layer 'longformer' (type TFLongformerMainLayer).

Tensor.name is undefined when eager execution is enabled.

Call arguments received by layer 'longformer' (type TFLongformerMainLayer):
  • inputs=tf.Tensor(shape=(3, 7), dtype=int32)
  • attention_mask=None
  • global_attention_mask=None
  • token_type_ids=None
  • position_ids=None
  • inputs_embeds=None
  • output_attentions=True
  • output_hidden_states=None
  • return_dict=None
  • training=False

~~~

#### 68. bash

~~~
{
 "command": "cd /testbed && sed -i 's/print(f.function,f.lineno,x.name,x.shape)/print(f.function,f.lineno,x.shape)/' /tmp/s/h.py; python /tmp/s/h.py 2>&1 | sed -n '/GRAPH/,$p' | grep -v \"^main\\|1[4-6][0-9][0-9]\"; sed -n 505,530p src/transformers/modeling_tf_longformer.py; sed -n 625,655p src/transformers/modeling_tf_longformer.py",
 "timeout_s": 600
}
~~~

**Result 68**

~~~
exit code 0, 8.8s
GRAPH


# Copied from transformers.modeling_tf_bert.TFBertPooler
class TFLongformerPooler(tf.keras.layers.Layer):
    def __init__(self, config, **kwargs):
        super().__init__(**kwargs)

        self.dense = tf.keras.layers.Dense(
            config.hidden_size,
            kernel_initializer=get_initializer(config.initializer_range),
            activation="tanh",
            name="dense",
        )

    def call(self, hidden_states):
        # We "pool" the model by simply taking the hidden state corresponding
        # to the first token.
        first_token_tensor = hidden_states[:, 0]
        pooled_output = self.dense(first_token_tensor)

        return pooled_output


# Copied from transformers.modeling_tf_bert.TFBertSelfOutput
class TFLongformerSelfOutput(tf.keras.layers.Layer):
    def __init__(self, config, **kwargs):
            is_index_masked,
            is_index_global_attn,
            is_global_attn,
            output_attentions,
        ) = inputs

        # project hidden states
        query_vectors = self.query(hidden_states)
        key_vectors = self.key(hidden_states)
        value_vectors = self.value(hidden_states)
        batch_size, seq_len, embed_dim = shape_list(hidden_states)

        tf.debugging.assert_equal(
            embed_dim,
            self.embed_dim,
            message=f"hidden_states should have embed_dim = {self.embed_dim}, but has {embed_dim}",
        )

        # normalize query
        query_vectors /= tf.math.sqrt(tf.constant(self.head_dim, dtype=tf.dtypes.float32))
        query_vectors = tf.reshape(query_vectors, (batch_size, seq_len, self.num_heads, self.head_dim))
        key_vectors = tf.reshape(key_vectors, (batch_size, seq_len, self.num_heads, self.head_dim))

        # attn_probs = (batch_size, seq_len, num_heads, window*2+1)
        attn_scores = self._sliding_chunks_query_key_matmul(
            query_vectors, key_vectors, self.one_sided_attn_window_size
        )

        # diagonal mask with zeros everywhere and -inf inplace of padding
        diagonal_mask = self._sliding_chunks_query_key_matmul(
            tf.ones(shape_list(attention_mask), dtype=tf.float32),

~~~

#### 69. bash

~~~
{
 "command": "cat > /tmp/s/i.py <<'E'\nimport tensorflow as tf\nfrom transformers import LongformerConfig, TFLongformerModel\nc=LongformerConfig(vocab_size=99,hidden_size=32,num_hidden_layers=1,num_attention_heads=4,intermediate_size=37,attention_window=4,max_position_embeddings=512,type_vocab_size=16)\nm=TFLongformerModel(c)\nids=tf.random.uniform((3,7),2,99,dtype=tf.int32)\ng=tf.concat([tf.zeros((3,6),tf.int32),tf.ones((3,1),tf.int32)],1)\nf=tf.function(lambda x:m(x,output_attentions=True,return_dict=False)).get_concrete_function({\"input_ids\":ids,\"global_attention_mask\":g})\nfor o in f.graph.get_operations():\n    if \"/self/\" in o.name and o.type in(\"If\",\"StatelessIf\",\"Identity\",\"SelectV2\",\"Softmax\",\"BroadcastTo\",\"Dropout\"): print(o.type,o.name.split(\"/self/\")[1],[t.shape for t in o.outputs])\nE\ncd /testbed && python /tmp/s/i.py 2>&1 | grep \"^\\(If\\|State\\|Id\\|Sel\\|Soft\\|Broad\\|Drop\\)\"",
 "timeout_s": 600
}
~~~

**Result 69**

~~~
exit code 0, 7.0s
BroadcastTo BroadcastTo [TensorShape([12, 4, 2, 2])]
SelectV2 SelectV2 [TensorShape([12, 4, 2, 2])]
BroadcastTo BroadcastTo_1 [TensorShape([3, 8, 4, 5])]
SelectV2 SelectV2_1 [TensorShape([3, 8, 4, 5])]
BroadcastTo BroadcastTo_2 [TensorShape([3, 4, 2, 2])]
SelectV2 SelectV2_2 [TensorShape([3, 4, 2, 2])]
BroadcastTo BroadcastTo_3 [TensorShape([3, 8, 1, 5])]
SelectV2 SelectV2_3 [TensorShape([3, 8, 1, 5])]
StatelessIf cond [TensorShape([3, 8, 4, None])]
Identity cond/Identity [TensorShape([3, 8, 4, None])]
Softmax Softmax [TensorShape([3, 8, 4, None])]
BroadcastTo BroadcastTo_4 [TensorShape([3, 8, 4, None])]
SelectV2 SelectV2_4 [TensorShape([3, 8, 4, None])]
Identity dropout_1/Identity [TensorShape([3, 8, 4, None])]
If cond_1 [TensorShape([3, 8, 4, 8])]
Identity cond_1/Identity [TensorShape([3, 8, 4, 8])]
If cond_2 [TensorShape([3, 8, 32]), TensorShape([3, 4, None, 8])]
Identity cond_2/Identity [TensorShape([3, 8, 32])]
Identity cond_2/Identity_1 [TensorShape([3, 4, None, 8])]
BroadcastTo BroadcastTo_5 [TensorShape([3, 8, 4, None])]
SelectV2 SelectV2_5 [TensorShape([3, 8, 4, None])]

~~~

**Solver note**

~~~
The static shapes look fine, but the runtime mismatch appears only when the graph runs, since the optimiser folds the dynamic shape of the tf.cond result to a wrong value. tf.where already broadcasts, so I'll drop the explicit shape.


~~~

#### 70. edit

~~~
{
 "path": "src/transformers/modeling_tf_longformer.py",
 "old": "        attn_probs = tf.where(\n            tf.broadcast_to(is_index_global_attn[:, :, None, None], shape_list(attn_probs)),\n            0.0,\n            attn_probs,\n        )",
 "new": "        # `tf.where` broadcasts the mask itself: an explicit `tf.broadcast_to` to the dynamic shape of `attn_probs`\n        # fails in graph mode.\n        attn_probs = tf.where(is_index_global_attn[:, :, None, None], 0.0, attn_probs)"
}
~~~

**Result 70**

~~~
Edited src/transformers/modeling_tf_longformer.py (1 replacement(s)).
~~~

#### 71. bash

~~~
{
 "command": "cd /testbed && python /tmp/s/g.py 2>&1 | grep \"ok\\|ERR\"; python -m pytest -q tests/test_modeling_longformer.py tests/test_modeling_tf_longformer.py 2>&1 | grep -E \"FAILED|passed\"; RUN_SLOW=1 python -m pytest -q tests/test_modeling_tf_longformer.py tests/test_modeling_longformer.py -k \"xla or compile or mixed or saved or fp16 or no_head or lm_long\" 2>&1 | tail -12",
 "timeout_s": 1800
}
~~~

#### 72. bash

~~~
cd /testbed && git diff src/transformers/modeling_tf_longformer.py | grep "^[-+]" | sed -n '175,400p'; awk 'length>119 && !/returned when/ {print FILENAME":"FNR}' src/transformers/modeling_*longformer.py tests/test_modeling*longformer.py; python -c "
from transformers import LongformerForSequenceClassification as L, TFLongformerForMaskedLM as T
print(L.forward.__doc__[-3500:]); print(T.call.__doc__[-1800:])" 2>/dev/null; grep -rn "Longformer" src/transformers/*.py | grep -v "^src/transformers/\(modeling_\(tf_\)\?longformer\|configuration\|tokeniz\|__init__\|modeling_\(tf_\)\?auto\|convert\|utils\)" | head
~~~

**Result 71**

~~~
exit code 0, 287.9s
False ok [TensorShape([3, 7, 32]), TensorShape([3, 32])]
True ok [TensorShape([3, 7, 32]), TensorShape([3, 32]), TensorShape([3, 4, 8, 1]), TensorShape([3, 4, 8, 1]), TensorShape([3, 4, 8, 6]), TensorShape([3, 4, 8, 6])]
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_masked_lm
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_longformer_for_question_answering
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_loss_computation
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_model_outputs_equivalence
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_train_pipeline_custom_model
5 failed, 67 passed, 10 skipped, 2 warnings in 88.22s (0:01:28)
..FF..
~~~

**Result 72**

~~~
exit code 0, 13.3s
+
+            Global attentions weights after the attention softmax, used to compute the weighted average in the
+            self-attention heads. Those are the attention weights from every token with global attention (last
+            dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are
+            padded with meaningless values in the last dimension.
+        attentions (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
+            Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +
+            attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of
+            the batch.
+
+            Local attentions weights after the attention softmax, used to compute the weighted average in the
+            self-attention heads. Those are the attention weights from every token in the sequence to every token with
+            global attention (first ``x`` values) and to every token in the attention window (remaining
+            ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /
+            2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the
+            attention window. The weights from tokens with global attention are all 0, their values are in
+            :obj:`global_attentions`.
+    """
+
+    loss: Optional[tf.Tensor] = None
+    start_logits: tf.Tensor = None
+    end_logits: tf.Tensor = None
+    hidden_states: Optional[Tuple[tf.Tensor]] = None
+    global_attentions: Optional[Tuple[tf.Tensor]] = None
+    attentions: Optional[Tuple[tf.Tensor]] = None
+
+
-        attn_output = tf.cond(
+        attn_output, global_attn_probs = tf.cond(
-            lambda: attn_output,
+            lambda: (attn_output, tf.zeros((batch_size, self.num_heads, max_num_global_attn_indices, seq_len))),
+        # The local attention weights of tokens with global attention were not used to compute the output.
+        # Set them to 0, the weights that were used are in `global_attn_probs`.
+        # `tf.where` broadcasts the mask itself: an explicit `tf.broadcast_to` to the dynamic shape of `attn_probs`
+        # fails in graph mode.
+        attn_probs = tf.where(is_index_global_attn[:, :, None, None], 0.0, attn_probs)
+
+        # LOCAL ATTN:
+        # weights of every token attending to tokens with global attention and to its neighbours
+        # batch_size x sequence_length x num_heads x (max_num_global_attn_indices + window_size + 1)
-        # With global attention, return global attention probabilities only
-        # batch_size x num_heads x max_num_global_attention_tokens x sequence_length
-        # which is the attention weights from tokens with global attention to all tokens
-        # It doesn't not return local attention
+        # weights of tokens with global attention attending to all tokens
+        # batch_size x num_heads x max_num_global_attn_indices x sequence_length
-        # attn_probs are padded with -10000.0 attention scores
-        # LOCAL ATTN:
-        # without global attention, return local attention probabilities
-        # batch_size x num_heads x sequence_length x window_size
-        # which is the attention weights of every token attending to its neighbours
-        attn_probs = tf.cond(
-            is_global_attn,
-            lambda: self._get_global_attn_probs(attn_probs, max_num_global_attn_indices),
-            lambda: attn_probs,
-        )
-
-        outputs = (attn_output, attn_probs)
+        # the weights are padded with the softmax of -10000.0 attention scores
+        outputs = (attn_output, attn_probs, global_attn_probs)
-    @staticmethod
-    def _get_global_attn_probs(attn_probs, max_num_global_attn_indices):
-        # pad attn_probs to max length with 0.0 since global attn did not attend there
-        attn_probs = tf.concat(
-            [
-                attn_probs[:, :, :, :max_num_global_attn_indices],
-                tf.zeros_like(attn_probs)[:, :, :, max_num_global_attn_indices:],
-            ],
-            axis=-1,
-        )
-        return attn_probs
-
-        return attn_output
+        global_attn_probs = tf.reshape(
+            global_attn_probs,
+            (batch_size, self.num_heads, max_num_global_attn_indices, seq_len),
+        )
+
+        return attn_output, global_attn_probs
-        all_attentions = () if output_attentions else None
+        all_attentions = () if output_attentions else None  # local attentions
+        all_global_attentions = () if output_attentions else None
+                # batch_size x num_heads x sequence_length x (max_num_global_attn_indices + window_size + 1)
+                # batch_size x num_heads x sequence_length x max_num_global_attn_indices
+                all_global_attentions = all_global_attentions + (tf.transpose(layer_outputs[2], (0, 1, 3, 2)),)
+
-            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)
+            return tuple(
+                v for v in [hidden_states, all_hidden_states, all_global_attentions, all_attentions] if v is not None
+            )
-        return TFBaseModelOutput(
+        return TFLongformerBaseModelOutput(
+            global_attentions=all_global_attentions,
-        return TFBaseModelOutputWithPooling(
+        return TFLongformerBaseModelOutputWithPooling(
+            global_attentions=encoder_outputs.global_attentions,
-        output_type=TFMaskedLMOutput,
+        output_type=TFLongformerMaskedLMOutput,
-        return TFMaskedLMOutput(
+        return TFLongformerMaskedLMOutput(
+            global_attentions=outputs.global_attentions,
-        output_type=TFQuestionAnsweringModelOutput,
+        output_type=TFLongformerQuestionAnsweringModelOutput,
-        return TFQuestionAnsweringModelOutput(
+        return TFLongformerQuestionAnsweringModelOutput(
+            global_attentions=outputs.global_attentions,
src/transformers/modeling_longformer.py:393
src/transformers/modeling_longformer.py:610
src/transformers/modeling_longformer.py:745
src/transformers/modeling_longformer.py:823
src/transformers/modeling_longformer.py:1034
src/transformers/modeling_longformer.py:1065
src/transformers/modeling_longformer.py:1480
src/transformers/modeling_longformer.py:1545
src/transformers/modeling_longformer.py:1546
src/transformers/modeling_longformer.py:1547
src/transformers/modeling_longformer.py:1689
src/transformers/modeling_longformer.py:1892
src/transformers/modeling_longformer.py:1908
src/transformers/modeling_longformer.py:1916
src/transformers/modeling_tf_longformer.py:393
src/transformers/modeling_tf_longformer.py:405
src/transformers/modeling_tf_longformer.py:666
src/transformers/modeling_tf_longformer.py:779
src/transformers/modeling_tf_longformer.py:804
src/transformers/modeling_tf_longformer.py:1011
src/transformers/modeling_tf_longformer.py:1043
src/transformers/modeling_tf_longformer.py:1215
src/transformers/modeling_tf_longformer.py:1256
src/transformers/modeling_tf_longformer.py:1621
src/transformers/modeling_tf_longformer.py:1721
src/transformers/modeling_tf_longformer.py:1979
src/transformers/modeling_tf_longformer.py:1983
tests/test_modeling_tf_longformer.py:361
nts depending on the configuration (:class:`~transformers.LongformerConfig`) and inputs.

        - **loss** (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`labels` is provided) -- Classification (or regression if config.num_labels==1) loss.
        - **logits** (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, config.num_labels)`) -- Classification (or regression if config.num_labels==1) scores (before SoftMax).
        - **hidden_states** (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``) -- Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
          of shape :obj:`(batch_size, sequence_length, hidden_size)`.

          Hidden-states of the model at the output of each layer plus the initial embedding outputs.
        - **global_attentions** (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True`` and at least one token has global attention) -- Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
          sequence_length, x)`, where ``x`` is the largest number of tokens with global attention in an example of
          the batch.

          Global attentions weights after the attention softmax, used to compute the weighted average in the
          self-attention heads. Those are the attention weights from every token with global attention (last
          dimension) to every token in the sequence. Examples with less than ``x`` tokens with global attention are
          padded with meaningless values in the last dimension.
        - **attentions** (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``) -- Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape :obj:`(batch_size, num_heads,
          sequence_length, x + attention_window + 1)`, where ``x`` is the largest number of tokens with global
          attention in an example of the batch.

          Local attentions weights after the attention softmax, used to compute the weighted average in the
          self-attention heads. Those are the attention weights from every token in the sequence to every token with
          global attention (first ``x`` values) and to every token in the attention window (remaining
          ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /
          2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the
          attention window. The weights from tokens with global attention are all 0, their values are in
          :obj:`global_attentions`.

    Example::

        >>> from transformers import LongformerTokenizer, LongformerForSequenceClassification
        >>> import torch

        >>> tokenizer = LongformerTokenizer.from_pretrained('allenai/longformer-base-4096')
        >>> model = LongformerForSequenceClassification.from_pretrained('allenai/longformer-base-4096', return_dict=True)

        >>> inputs = tokenizer("Hello, my dog is cute", return_tensors="pt")
        >>> labels = torch.tensor([1]).unsqueeze(0)  # Batch size 1
        >>> outputs = model(**inputs, labels=labels)
        >>> loss = outputs.loss
        >>> logits = outputs.logits

ed with meaningless values in the last dimension.
        - **attentions** (:obj:`tuple(tf.Tensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``) -- Tuple of :obj:`tf.Tensor` (one for each layer) of shape :obj:`(batch_size, num_heads, sequence_length, x +
          attention_window + 1)`, where ``x`` is the largest number of tokens with global attention in an example of
          the batch.

          Local attentions weights after the attention softmax, used to compute the weighted average in the
          self-attention heads. Those are the attention weights from every token in the sequence to every token with
          global attention (first ``x`` values) and to every token in the attention window (remaining
          ``attention_window + 1`` values, the weight of a token to itself being at index ``x + attention_window /
          2``). The weights to tokens with global attention are only given in the first ``x`` values and are 0 in the
          attention window. The weights from tokens with global attention are all 0, their values are in
          :obj:`global_attentions`.

    Example::

        >>> from transformers import LongformerTokenizer, TFLongformerForMaskedLM
        >>> import tensorflow as tf

        >>> tokenizer = LongformerTokenizer.from_pretrained('allenai/longformer-base-4096')
        >>> model = TFLongformerForMaskedLM.from_pretrained('allenai/longformer-base-4096', return_dict=True)

        >>> inputs = tokenizer("The capital of France is [MASK].", return_tensors="tf")
        >>> inputs["labels"] = tokenizer("The capital of France is Paris.", return_tensors="tf")["input_ids"]

        >>> outputs = model(inputs)
        >>> loss = outputs.loss
        >>> logits = outputs.logits


~~~

**Assistant**

~~~
The suite is back to only the five baseline failures. The slow run shows two failures and then died, so I'll run those tests on both the original and the new source.
~~~

#### 73. bash

~~~
{
 "command": "cd /testbed && git archive HEAD tests | tar -x -C /tmp/orig; ln -sfn /testbed/patrickvonplaten /tmp/orig/patrickvonplaten\nfor d in /tmp/orig /testbed; do cd $d; echo \"== $d\"; PYTHONPATH=$d/src RUN_SLOW=1 timeout 700 python -m pytest -q -p no:cacheprovider tests/test_modeling_tf_longformer.py tests/test_modeling_longformer.py -k \"xla or compile or mixed or saved or fp16\" 2>&1 | grep -E \"^E  .*Error|FAILED|passed\" | cut -c1-250; done; free -g | head -2",
 "timeout_s": 1700
}
~~~

#### 74. edit

~~~
{
 "path": "tests/test_modeling_tf_longformer.py",
 "old": "        for graph_attn, attn in zip(graph_outputs[-1] + graph_outputs[-2], outputs.attentions + outputs.global_attentions):\n            tf.debugging",
 "new": "        graph_attentions = graph_outputs[-1] + graph_outputs[-2]\n        for graph_attn, attn in zip(graph_attentions, outputs.attentions + outputs.global_attentions):\n            tf.debugging"
}
~~~

**Result 73**

~~~
exit code 0, 94.6s
== /tmp/orig
E                   ValueError: Unable to create a Keras model from SavedModel at /tmp/tmpmjxprxz9. This SavedModel was exported with `tf.saved_model.save`, and lacks the Keras metadata file. Please save your Keras model by calling `model.save` or `t
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output
1 failed, 2 passed, 72 deselected, 1 warning in 42.39s
== /testbed
E                   ValueError: Unable to create a Keras model from SavedModel at /tmp/tmpsq_a3476. This SavedModel was exported with `tf.saved_model.save`, and lacks the Keras metadata file. Please save your Keras model by calling `model.save` or `t
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output
1 failed, 2 passed, 79 deselected, 1 warning in 38.38s
/bin/bash: line 2: free: command not found

~~~

**Result 74**

~~~
Edited tests/test_modeling_tf_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 75. bash

~~~
{
 "command": "ls -laL /testbed/allenai/longformer-base-4096 | head; ln -sfn /testbed/allenai /tmp/orig/allenai\nfor d in /tmp/orig /testbed; do cd $d; echo \"== $d\"; for f in tf_ \"\"; do PYTHONPATH=$d/src RUN_SLOW=1 timeout 400 python -m pytest -q -p no:cacheprovider tests/test_modeling_${f}longformer.py -k \"inference_no_head\" 2>&1 | grep -E \"^E  .*Error|FAILED|passed|failed\" | cut -c1-250; done; done\ncd /testbed; python -m pytest -q tests/test_modeling_tf_longformer.py tests/test_modeling_longformer.py -k \"global_att or attn\" 2>&1 | tail -1; git status --short",
 "timeout_s": 1700
}
~~~

**Result 75**

~~~
exit code 0, 227.4s
total 2066700
drwxr-xr-x 1 root root      4096 Dec 23 06:15 .
drwxr-xr-x 1 root root      4096 Sep 12  2025 ..
-rw-r--r-- 1 root root       345 Sep 12  2025 .gitattributes
-rw-r--r-- 1 root root      1253 Sep 12  2025 README.md
-rw-r--r-- 1 root root       694 Sep 12  2025 config.json
-rw-r--r-- 1 root root    456318 Sep 12  2025 merges.txt
-rw-r--r-- 1 root root 597257159 Sep 12  2025 pytorch_model.bin
-rw-r--r-- 1 root root 751710848 Sep 12  2025 rust_model.ot
-rw-r--r-- 1 root root 764566772 Sep 12  2025 tf_model.h5
== /tmp/orig
2 passed, 34 deselected, 1 warning in 46.97s
== /testbed
2 passed, 37 deselected, 1 warning in 49.94s
13 passed, 69 deselected, 1 warning in 21.44s
 M docs/source/model_doc/longformer.rst
 M src/transformers/modeling_longformer.py
 M src/transformers/modeling_tf_longformer.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_tf_longformer.py

~~~

**Assistant**

~~~
The PyTorch pretrained outputs still match. The TF pretrained runs print nothing on either tree, so I'll look at why.
~~~

#### 76. bash

~~~
{
 "command": "for d in /tmp/orig /testbed; do cd $d; echo \"== $d\"; PYTHONPATH=$d/src RUN_SLOW=1 timeout 400 python -m pytest -q -p no:cacheprovider \"tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_no_head\" 2>&1 | grep -E \"^E  |FAILED|passed|failed\" | cut -c1-300|tail -8; echo \"exit ${PIPESTATUS[0]}\"; done; rm -rf /tmp/orig /tmp/s; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 76**

~~~
exit code 0, 92.5s
== /tmp/orig
1 passed, 1 warning in 32.35s
exit 0
== /testbed
1 passed, 1 warning in 38.67s
exit 0
 M docs/source/model_doc/longformer.rst
 M src/transformers/modeling_longformer.py
 M src/transformers/modeling_tf_longformer.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_tf_longformer.py

~~~

**Assistant**

~~~
`test_inference_no_head` passes on its own, yet the mixed slow run had a second failure. I'll repeat that exact order on both trees to rule out my change.
~~~

#### 77. bash

~~~
{
 "command": "mkdir -p /tmp/orig; cd /testbed; git archive HEAD src tests | tar -x -C /tmp/orig; ln -s /testbed/patrickvonplaten /testbed/allenai /tmp/orig/\nfor d in /tmp/orig /testbed; do cd $d; echo \"== $d\"; PYTHONPATH=$d/src RUN_SLOW=1 timeout 700 python -m pytest -v -p no:cacheprovider tests/test_modeling_tf_longformer.py -k \"xla or compile or mixed or saved or no_head\" 2>&1 | grep -E \"^E  .*(Error|x and y)|FAILED|PASSED|passed|failed\" | cut -c1-260; done; rm -rf /tmp/orig; cd /testbed; git status --short",
 "timeout_s": 1700
}
~~~

**Result 77**

~~~
exit code 0, 371.7s
== /tmp/orig
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_compile_tf_model PASSED [ 20%]
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_attentions_output PASSED [ 40%]
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output FAILED [ 60%]
tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_no_head PASSED [ 80%]
tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_no_head_long PASSED [100%]
E                   ValueError: Unable to create a Keras model from SavedModel at /tmp/tmp7u04vo9y. This SavedModel was exported with `tf.saved_model.save`, and lacks the Keras metadata file. Please save your Keras model by calling `model.save` or `tf.keras.mo
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output
====== 1 failed, 4 passed, 31 deselected, 1 warning in 183.24s (0:03:03) =======
== /testbed
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_compile_tf_model PASSED [ 20%]
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_attentions_output PASSED [ 40%]
tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output FAILED [ 60%]
tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_no_head PASSED [ 80%]
tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_no_head_long PASSED [100%]
E                   ValueError: Unable to create a Keras model from SavedModel at /tmp/tmpdkz7triu. This SavedModel was exported with `tf.saved_model.save`, and lacks the Keras metadata file. Please save your Keras model by calling `model.save` or `tf.keras.mo
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelTest::test_saved_model_with_hidden_states_output
====== 1 failed, 4 passed, 34 deselected, 1 warning in 112.58s (0:01:52) =======
 M docs/source/model_doc/longformer.rst
 M src/transformers/modeling_longformer.py
 M src/transformers/modeling_tf_longformer.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_tf_longformer.py

~~~

**Assistant**

~~~
Same results on both trees. Pytest orders these alphabetically, so the remaining failure must be `test_inference_masked_lm_long`. One last comparison.
~~~

#### 78. bash

~~~
{
 "command": "mkdir -p /tmp/orig; cd /testbed; git archive HEAD src tests | tar -x -C /tmp/orig; ln -s /testbed/patrickvonplaten /testbed/allenai /tmp/orig/\nfor d in /tmp/orig /testbed; do cd $d; echo \"== $d\"; PYTHONPATH=$d/src RUN_SLOW=1 timeout 700 python -m pytest -q -p no:cacheprovider tests/test_modeling_tf_longformer.py -k \"lm_long\" 2>&1 | grep -E \"^E  |FAILED|passed|failed\" | cut -c1-260 | tail -8; done; rm -rf /tmp/orig; cd /testbed; git status --short",
 "timeout_s": 1700
}
~~~

**Result 78**

~~~
exit code 0, 126.5s
== /tmp/orig
E         • inputs_embeds=None
E         • output_attentions=None
E         • output_hidden_states=None
E         • return_dict=None
E         • labels=tf.Tensor(shape=(1, 4002), dtype=int32)
E         • training=False
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_masked_lm_long
1 failed, 35 deselected, 1 warning in 48.66s
== /testbed
E         • inputs_embeds=None
E         • output_attentions=None
E         • output_hidden_states=None
E         • return_dict=None
E         • labels=tf.Tensor(shape=(1, 4002), dtype=int32)
E         • training=False
FAILED tests/test_modeling_tf_longformer.py::TFLongformerModelIntegrationTest::test_inference_masked_lm_long
1 failed, 38 deselected, 1 warning in 58.86s
 M docs/source/model_doc/longformer.rst
 M src/transformers/modeling_longformer.py
 M src/transformers/modeling_tf_longformer.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_tf_longformer.py

~~~

**Assistant**

~~~
With `output_attentions=True`, every Longformer model (PyTorch and TensorFlow) now returns local attentions in `attentions` and global ones in a new `global_attentions` field.

**What each field contains** (`x` is the largest number of global-attention tokens in any example of the batch)

| Field | Shape per layer | Meaning |
|---|---|---|
| `attentions` | `(batch, heads, seq_len, x + attention_window + 1)` | Weights from each token to the global tokens (first `x` values), then to its window. Rows for tokens that themselves have global attention are 0. |
| `global_attentions` | `(batch, heads, seq_len, x)` | Weights from each global token (last dimension) to every token in the sequence. |

The global weights the old code returned weren't the ones used to compute the output. In PyTorch, asking for attentions with a global mask could also crash.

**Changes**
- The outputs have their own classes, such as `LongformerBaseModelOutput`, one for the base model and one for each head, with `TF…` versions. They are documented in `longformer.rst`.
- Without any global attention, PyTorch returns `None` for `global_attentions`, while TensorFlow returns tensors with `x = 0`, because graph mode can't know this in advance.

**Check this one:** I put `global_attentions` before `attentions` in the output. The existing shared tests expect attentions to come last (`outputs[-1]`). Code that reads attentions from a tuple by a fixed position, such as `outputs[3]`, will need updating.

**Tests**
- I added tests for all heads, tuple and dict outputs, batches with different numbers of global tokens, training with gradient checkpointing, and TF graph mode. One test rebuilds the layer output from the returned weights.
- All PyTorch Longformer tests in the regular suite pass, as do the new TF tests.
- Five regular TF tests fail, the same five as before my change; four involve computing the loss and one is `test_model_outputs_equivalence`.
- Two slow TF tests (`test_saved_model_with_hidden_states_output` and `test_inference_masked_lm_long`) also fail with and without the change.
- `black`, `flake8` and `isort` aren't installed here, so run `make style` before merging.
~~~

Session completed.
