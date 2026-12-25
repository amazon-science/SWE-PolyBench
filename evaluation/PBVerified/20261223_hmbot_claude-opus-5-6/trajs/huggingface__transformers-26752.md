# huggingface__transformers-26752

Local evaluation result: resolved.

Submitted patch SHA-256: `ce51bed2531569d427a3027cb38499d345af515e70a8009bbd30613d07da5cdd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; sed -n 15,75p src/transformers/models/encoder_decoder/modeling_encoder_decoder.py; sed -n 545,700p src/transformers/models/encoder_decoder/modeling_encoder_decoder.py; grep -rn "shift_tokens_right" src/transformers/models/*encoder_decoder*/
~~~

#### 2. bash

~~~
cd /testbed; ls tests/models/*encoder_decoder*; grep -n "def \|^class " tests/models/encoder_decoder/test_modeling_encoder_decoder.py | head -80; git log --oneline -8 -- src/transformers/models/encoder_decoder/modeling_encoder_decoder.py tests/models/encoder_decoder; grep -rn "decoder_attention_mask" src/transformers/models/*encoder_decoder*/*.py
~~~

**Result 1**

~~~
exit code 0, 2.0s
3bc65505f Fix doctest for `Blip2ForConditionalGeneration` (#26737)
e1cec4341 Translated the accelerate.md file of the documentation to Chinese (#26161)
9b7668c03 add japanese documentation (#26138)
?? =1.17
""" Classes to support Encoder-Decoder architectures"""


import gc
import inspect
import os
import tempfile
import warnings
from typing import Optional, Tuple, Union

import torch
from torch import nn
from torch.nn import CrossEntropyLoss

from ...configuration_utils import PretrainedConfig
from ...modeling_outputs import BaseModelOutput, Seq2SeqLMOutput
from ...modeling_utils import PreTrainedModel
from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
from ..auto.configuration_auto import AutoConfig
from ..auto.modeling_auto import AutoModel, AutoModelForCausalLM
from .configuration_encoder_decoder import EncoderDecoderConfig


logger = logging.get_logger(__name__)

_CONFIG_FOR_DOC = "EncoderDecoderConfig"

DEPRECATION_WARNING = (
    "Version v4.12.0 introduces a better way to train encoder-decoder models by computing the loss inside the"
    " encoder-decoder framework rather than in the decoder itself. You may observe training discrepancies if"
    " fine-tuning a model trained with versions anterior to 4.12.0. The decoder_input_ids are now created based on the"
    " labels, no need to pass them yourself anymore."
)

ENCODER_DECODER_START_DOCSTRING = r"""
    This class can be used to initialize a sequence-to-sequence model with any pretrained autoencoding model as the
    encoder and any pretrained autoregressive model as the decoder. The encoder is loaded via
    [`~AutoModel.from_pretrained`] function and the decoder is loaded via [`~AutoModelForCausalLM.from_pretrained`]
    function. Cross-attention layers are automatically added to the decoder and should be fine-tuned on a downstream
    generative task, like summarization.

    The effectiveness of initializing sequence-to-sequence models with pretrained checkpoints for sequence generation
    tasks was shown in [Leveraging Pre-trained Checkpoints for Sequence Generation
    Tasks](https://arxiv.org/abs/1907.12461) by Sascha Rothe, Shashi Narayan, Aliaksei Severyn. Michael Matena, Yanqi
    Zhou, Wei Li, Peter J. Liu.

    After such an Encoder Decoder model has been trained/fine-tuned, it can be saved/loaded just like any other models
    (see the examples for more information).

    This model inherits from [`PreTrainedModel`]. Check the superclass documentation for the generic methods the
    library implements for all its model (such as downloading or saving, resizing the input embeddings, pruning heads
    etc.)

    This model is also a PyTorch [torch.nn.Module](https://pytorch.org/docs/stable/nn.html#torch.nn.Module) subclass.
    Use it as a regular PyTorch Module and refer to the PyTorch documentation for all matter related to general usage
    and behavior.

    Parameters:
        config ([`EncoderDecoderConfig`]): Model configuration class with all the parameters of the model.
            Initializing with a config file does not load the weights associated with the model, only the
            configuration. Check out the [`~PreTrainedModel.from_pretrained`] method to load the model weights.
        decoder_input_ids: Optional[torch.LongTensor] = None,
        decoder_attention_mask: Optional[torch.BoolTensor] = None,
        encoder_outputs: Optional[Tuple[torch.FloatTensor]] = None,
        past_key_values: Tuple[Tuple[torch.FloatTensor]] = None,
        inputs_embeds: Optional[torch.FloatTensor] = None,
        decoder_inputs_embeds: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.LongTensor] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
        **kwargs,
    ) -> Union[Tuple, Seq2SeqLMOutput]:
        r"""
        Returns:

        Examples:

        ```python
        >>> from transformers import EncoderDecoderModel, BertTokenizer
        >>> import torch

        >>> tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")
        >>> model = EncoderDecoderModel.from_encoder_decoder_pretrained(
        ...     "bert-base-uncased", "bert-base-uncased"
        ... )  # initialize Bert2Bert from pre-trained checkpoints

        >>> # training
        >>> model.config.decoder_start_token_id = tokenizer.cls_token_id
        >>> model.config.pad_token_id = tokenizer.pad_token_id
        >>> model.config.vocab_size = model.config.decoder.vocab_size

        >>> input_ids = tokenizer("This is a really long text", return_tensors="pt").input_ids
        >>> labels = tokenizer("This is the corresponding summary", return_tensors="pt").input_ids
        >>> outputs = model(input_ids=input_ids, labels=labels)
        >>> loss, logits = outputs.loss, outputs.logits

        >>> # save and load from pretrained
        >>> model.save_pretrained("bert2bert")
        >>> model = EncoderDecoderModel.from_pretrained("bert2bert")

        >>> # generation
        >>> generated = model.generate(input_ids)
        ```"""
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        kwargs_encoder = {argument: value for argument, value in kwargs.items() if not argument.startswith("decoder_")}

        kwargs_decoder = {
            argument[len("decoder_") :]: value for argument, value in kwargs.items() if argument.startswith("decoder_")
        }

        if encoder_outputs is None:
            encoder_outputs = self.encoder(
                input_ids=input_ids,
                attention_mask=attention_mask,
                inputs_embeds=inputs_embeds,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
                **kwargs_encoder,
            )
        elif isinstance(encoder_outputs, tuple):
            encoder_outputs = BaseModelOutput(*encoder_outputs)

        encoder_hidden_states = encoder_outputs[0]

        # optionally project encoder_hidden_states
        if (
            self.encoder.config.hidden_size != self.decoder.config.hidden_size
            and self.decoder.config.cross_attention_hidden_size is None
        ):
            encoder_hidden_states = self.enc_to_dec_proj(encoder_hidden_states)

        if (labels is not None) and (decoder_input_ids is None and decoder_inputs_embeds is None):
            decoder_input_ids = shift_tokens_right(
                labels, self.config.pad_token_id, self.config.decoder_start_token_id
            )

        # Decode
        decoder_outputs = self.decoder(
            input_ids=decoder_input_ids,
            attention_mask=decoder_attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=attention_mask,
            inputs_embeds=decoder_inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            use_cache=use_cache,
            past_key_values=past_key_values,
            return_dict=return_dict,
            **kwargs_decoder,
        )

        # Compute loss independent from decoder (as some shift the logits inside them)
        loss = None
        if labels is not None:
            warnings.warn(DEPRECATION_WARNING, FutureWarning)
            logits = decoder_outputs.logits if return_dict else decoder_outputs[0]
            loss_fct = CrossEntropyLoss()
            loss = loss_fct(logits.reshape(-1, self.decoder.config.vocab_size), labels.view(-1))

        if not return_dict:
            if loss is not None:
                return (loss,) + decoder_outputs + encoder_outputs
            else:
                return decoder_outputs + encoder_outputs

        return Seq2SeqLMOutput(
            loss=loss,
            logits=decoder_outputs.logits,
            past_key_values=decoder_outputs.past_key_values,
            decoder_hidden_states=decoder_outputs.hidden_states,
            decoder_attentions=decoder_outputs.attentions,
            cross_attentions=decoder_outputs.cross_attentions,
            encoder_last_hidden_state=encoder_outputs.last_hidden_state,
            encoder_hidden_states=encoder_outputs.hidden_states,
            encoder_attentions=encoder_outputs.attentions,
        )

    def prepare_decoder_input_ids_from_labels(self, labels: torch.Tensor):
        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)

    def prepare_inputs_for_generation(
        self, input_ids, past_key_values=None, attention_mask=None, use_cache=None, encoder_outputs=None, **kwargs
    ):
        decoder_inputs = self.decoder.prepare_inputs_for_generation(input_ids, past_key_values=past_key_values)
        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
        input_dict = {
            "attention_mask": attention_mask,
            "decoder_attention_mask": decoder_attention_mask,
            "decoder_input_ids": decoder_inputs["input_ids"],
            "encoder_outputs": encoder_outputs,
            "past_key_values": decoder_inputs["past_key_values"],
            "use_cache": use_cache,
        }
        return input_dict

    def resize_token_embeddings(self, *args, **kwargs):
        raise NotImplementedError(
            "Resizing the embedding layers via the EncoderDecoderModel directly is not supported. Please use the"
            " respective methods of the wrapped objects (model.encoder.resize_token_embeddings(...) or"
            " model.decoder.resize_token_embeddings(...))"
        )

    def _reorder_cache(self, past_key_values, beam_idx):
        # apply decoder cache reordering here
        return self.decoder._reorder_cache(past_key_values, beam_idx)
src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py:166:def shift_tokens_right(input_ids: tf.Tensor, pad_token_id: int, decoder_start_token_id: int):
src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py:575:            decoder_input_ids = shift_tokens_right(
src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py:652:        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:151:def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start_token_id: int):
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:620:            decoder_input_ids = shift_tokens_right(
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:666:        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:153:# Copied from transformers.models.encoder_decoder.modeling_encoder_decoder.shift_tokens_right
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:154:def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start_token_id: int):
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:538:            decoder_input_ids = shift_tokens_right(
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:583:        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:148:# Copied from transformers.models.encoder_decoder.modeling_tf_encoder_decoder.shift_tokens_right
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:149:def shift_tokens_right(input_ids: tf.Tensor, pad_token_id: int, decoder_start_token_id: int):
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:603:            decoder_input_ids = shift_tokens_right(
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:708:        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:36:# Copied from transformers.models.encoder_decoder.modeling_encoder_decoder.shift_tokens_right
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:37:def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start_token_id: int):
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:604:            decoder_input_ids = shift_tokens_right(
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:649:        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)

~~~

**Result 2**

~~~
exit code 0, 1.0s
tests/models/encoder_decoder:
__init__.py
test_modeling_encoder_decoder.py
test_modeling_flax_encoder_decoder.py
test_modeling_tf_encoder_decoder.py

tests/models/speech_encoder_decoder:
__init__.py
test_modeling_flax_speech_encoder_decoder.py
test_modeling_speech_encoder_decoder.py

tests/models/vision_encoder_decoder:
__init__.py
test_modeling_flax_vision_encoder_decoder.py
test_modeling_tf_vision_encoder_decoder.py
test_modeling_vision_encoder_decoder.py
56:class EncoderDecoderMixin:
57:    def get_encoder_decoder_model(self, config, decoder_config):
60:    def prepare_config_and_inputs(self):
63:    def get_pretrained_model(self):
66:    def check_encoder_decoder_model_from_pretrained_configs(
100:    def check_encoder_decoder_model(
161:    def check_encoder_decoder_model_from_pretrained_using_model_paths(
203:    def check_encoder_decoder_model_from_pretrained(
234:    def check_save_and_load(
275:    def check_save_and_load_encoder_decoder_model(
320:    def check_encoder_decoder_model_labels(
354:    def _check_output_with_attentions(
388:    def check_encoder_decoder_model_output_attentions(
417:    def check_encoder_decoder_model_output_attentions_from_config(
467:    def check_encoder_decoder_model_generate(self, input_ids, config, decoder_config, **kwargs):
484:    def create_and_check_encoder_decoder_shared_weights(
566:    def test_encoder_decoder_model(self):
570:    def test_encoder_decoder_model_from_pretrained_configs(self):
574:    def test_encoder_decoder_model_from_pretrained(self):
578:    def test_encoder_decoder_model_from_pretrained_return_dict(self):
582:    def test_encoder_decoder_model_from_pretrained_using_model_paths(self):
586:    def test_save_and_load_from_pretrained(self):
590:    def test_save_and_load_from_encoder_decoder_pretrained(self):
594:    def test_encoder_decoder_model_labels(self):
598:    def test_encoder_decoder_model_output_attentions(self):
602:    def test_encoder_decoder_model_output_attentions_from_config(self):
606:    def test_encoder_decoder_model_generate(self):
610:    def test_encoder_decoder_model_shared_weights(self):
614:    def test_training_gradient_checkpointing(self):
640:    def test_real_model_save_load_from_pretrained(self):
672:class BertEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
673:    def get_pretrained_model(self):
676:    def get_encoder_decoder_model(self, config, decoder_config):
681:    def prepare_config_and_inputs(self):
723:    def test_relative_position_embeds(self):
742:    def test_bert2bert_summarization(self):
771:class BertGenerationEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
772:    def get_pretrained_model(self):
777:    def get_encoder_decoder_model(self, config, decoder_config):
782:    def prepare_config_and_inputs(self):
816:    def test_roberta2roberta_summarization(self):
841:class RoBertaEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
842:    def get_encoder_decoder_model(self, config, decoder_config):
847:    def prepare_config_and_inputs(self):
889:    def get_pretrained_model(self):
894:class GPT2EncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
895:    def get_encoder_decoder_model(self, config, decoder_config):
900:    def prepare_config_and_inputs(self):
946:    def get_pretrained_model(self):
949:    def test_encoder_decoder_model_shared_weights(self):
953:    def test_bert2gpt2_summarization(self):
972:class ProphetNetEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
973:    def get_encoder_decoder_model(self, config, decoder_config):
978:    def prepare_config_and_inputs(self):
1018:    def get_pretrained_model(self):
1023:    def test_encoder_decoder_model_shared_weights(self):
1028:class BartEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
1029:    def get_encoder_decoder_model(self, config, decoder_config):
1034:    def prepare_config_and_inputs(self):
1074:    def get_pretrained_model(self):
1077:    def test_encoder_decoder_model_shared_weights(self):
1082:class EncoderDecoderModelTest(unittest.TestCase):
1083:    def get_from_encoderdecoder_pretrained_model(self):
1086:    def get_decoder_config(self):
1092:    def get_encoderdecoder_model(self):
1095:    def get_encoder_decoder_models(self):
1100:    def _check_configuration_tie(self, model):
1105:    def test_configuration_tie(self):
4a55e4787 Move TF building to an actual build() method (#23760)
f8b257441 Better TF docstring types (#23477)
a574de302 Encoder-Decoder: add informative exception when the decoder is not compatible (#23426)
6f79d2644 Update quality tooling for formatting (#21480)
449df41f0 Fix `TFEncoderDecoder` tests (#21301)
39799fbf8 [CI-Daily] replace `past` in prepare inputs for generation (#21296)
f270b960d Generate: move generation_*.py src files into generation/*.py (#20096)
c6c9db3d0 Fix gradient checkpoint test in encoder-decoder (#20017)
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:107:        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:546:        decoder_attention_mask: Optional[torch.BoolTensor] = None,
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:627:            attention_mask=decoder_attention_mask,
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:672:        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
src/transformers/models/encoder_decoder/modeling_encoder_decoder.py:675:            "decoder_attention_mask": decoder_attention_mask,
src/transformers/models/encoder_decoder/modeling_flax_encoder_decoder.py:110:        decoder_attention_mask (`jnp.ndarray` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/encoder_decoder/modeling_flax_encoder_decoder.py:186:        decoder_attention_mask (`jnp.ndarray` of shap
...[5334 characters omitted]...
der_decoder.py:406:            decoder_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:436:        decoder_attention_mask = jnp.ones_like(decoder_input_ids)
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:441:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:445:                attention_mask=decoder_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:453:            decoder_attention_mask=decoder_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:543:        decoder_attention_mask: Optional[jnp.ndarray] = None,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:588:        if decoder_attention_mask is None:
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:589:            decoder_attention_mask = jnp.ones((batch_size, sequence_length))
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:616:            module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, encoder_hidden_states, **kwargs
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:627:                decoder_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:636:            decoder_attention_mask=jnp.array(decoder_attention_mask, dtype="i4"),
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:667:        decoder_attention_mask: Optional[jnp.ndarray] = None,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:718:        if decoder_attention_mask is None:
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:719:            decoder_attention_mask = jnp.ones_like(decoder_input_ids)
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:734:            decoder_attention_mask=jnp.array(decoder_attention_mask, dtype="i4"),
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:749:        decoder_attention_mask: Optional[jax.Array] = None,
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:761:        if decoder_attention_mask is not None:
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:762:            decoder_position_ids = decoder_attention_mask.cumsum(axis=-1) - 1
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:763:            extended_attention_mask = lax.dynamic_update_slice(extended_attention_mask, decoder_attention_mask, (0, 0))
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:773:            "decoder_attention_mask": extended_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:98:        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:449:        decoder_attention_mask: Optional[torch.BoolTensor] = None,
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:545:            attention_mask=decoder_attention_mask,
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:589:        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py:592:            "decoder_attention_mask": decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:98:        decoder_attention_mask (`jnp.ndarray` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:149:        decoder_attention_mask (`jnp.ndarray` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:213:        decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:243:            attention_mask=decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:319:        decoder_attention_mask = jnp.ones_like(decoder_input_ids)
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:339:            decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:369:        decoder_attention_mask = jnp.ones_like(decoder_input_ids)
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:374:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:378:                attention_mask=decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:386:            decoder_attention_mask=decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:474:        decoder_attention_mask: Optional[jnp.ndarray] = None,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:526:        if decoder_attention_mask is None:
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:527:            decoder_attention_mask = jnp.ones((batch_size, sequence_length))
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:554:            module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, encoder_hidden_states, **kwargs
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:565:                decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:574:            decoder_attention_mask=jnp.array(decoder_attention_mask, dtype="i4"),
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:604:        decoder_attention_mask: Optional[jnp.ndarray] = None,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:663:        if decoder_attention_mask is None:
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:664:            decoder_attention_mask = jnp.ones_like(decoder_input_ids)
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:678:            decoder_attention_mask=jnp.array(decoder_attention_mask, dtype="i4"),
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:691:        decoder_attention_mask: Optional[jax.Array] = None,
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:703:        if decoder_attention_mask is not None:
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:704:            decoder_position_ids = decoder_attention_mask.cumsum(axis=-1) - 1
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:705:            extended_attention_mask = lax.dynamic_update_slice(extended_attention_mask, decoder_attention_mask, (0, 0))
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:714:            "decoder_attention_mask": extended_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:106:        decoder_attention_mask (`np.ndarray` or `tf.Tensor` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:495:        decoder_attention_mask: np.ndarray | tf.Tensor | None = None,
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:588:            if "decoder_attention_mask" in encoder_inputs:
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:589:                decoder_attention_mask = encoder_inputs.pop("decoder_attention_mask")
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:612:            "attention_mask": decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:693:        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py:698:            "decoder_attention_mask": decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:110:        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:525:        decoder_attention_mask: Optional[torch.BoolTensor] = None,
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:611:            attention_mask=decoder_attention_mask,
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:655:        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py:658:            "decoder_attention_mask": decoder_attention_mask,

~~~

#### 3. bash

~~~
cd /testbed; M=src/transformers/models; sed -n 95,185p $M/encoder_decoder/modeling_encoder_decoder.py; echo =====TF; sed -n 100,112p $M/encoder_decoder/modeling_tf_encoder_decoder.py; sed -n 160,195p $M/encoder_decoder/modeling_tf_encoder_decoder.py; sed -n 520,680p $M/encoder_decoder/modeling_tf_encoder_decoder.py; echo ====TFV; sed -n 100,112p $M/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py; sed -n 575,635p $M/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py
~~~

**Result 3**

~~~
exit code 0, 0.5s
            Indices of decoder input sequence tokens in the vocabulary.

            Indices can be obtained using [`PreTrainedTokenizer`]. See [`PreTrainedTokenizer.encode`] and
            [`PreTrainedTokenizer.__call__`] for details.

            [What are input IDs?](../glossary#input-ids)

            If `past_key_values` is used, optionally only the last `decoder_input_ids` have to be input (see
            `past_key_values`).

            For training, `decoder_input_ids` are automatically created by the model by shifting the `labels` to the
            right, replacing -100 by the `pad_token_id` and prepending them with the `decoder_start_token_id`.
        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
            Default behavior: generate a tensor that ignores pad tokens in `decoder_input_ids`. Causal mask will also
            be used by default.
        encoder_outputs (`tuple(torch.FloatTensor)`, *optional*):
            This tuple must consist of (`last_hidden_state`, *optional*: `hidden_states`, *optional*: `attentions`)
            `last_hidden_state` (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`) is a tensor
            of hidden-states at the output of the last layer of the encoder. Used in the cross-attention of the
            decoder.
        past_key_values (`tuple(tuple(torch.FloatTensor))` of length `config.n_layers` with each tuple having 4 tensors of shape `(batch_size, num_heads, sequence_length - 1, embed_size_per_head)`):
            Contains precomputed key and value hidden states of the attention blocks. Can be used to speed up decoding.

            If `past_key_values` are used, the user can optionally input only the last `decoder_input_ids` (those that
            don't have their past key value states given to this model) of shape `(batch_size, 1)` instead of all
            `decoder_input_ids` of shape `(batch_size, sequence_length)`.
        inputs_embeds (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`, *optional*):
            Optionally, instead of passing `input_ids` you can choose to directly pass an embedded representation. This
            is useful if you want more control over how to convert `input_ids` indices into associated vectors than the
            model's internal embedding lookup matrix.
        decoder_inputs_embeds (`torch.FloatTensor` of shape `(batch_size, target_sequence_length, hidden_size)`, *optional*):
            Optionally, instead of passing `decoder_input_ids` you can choose to directly pass an embedded
            representation. This is useful if you want more control over how to convert `decoder_input_ids` indices
            into associated vectors than the model's internal embedding lookup matrix.
        labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
            Labels for computing the masked language modeling loss for the decoder. Indices should be in `[-100, 0,
            ..., config.vocab_size]` (see `input_ids` docstring) Tokens with indices set to `-100` are ignored
            (masked), the loss is only computed for the tokens with labels in `[0, ..., config.vocab_size]`
        use_cache (`bool`, *optional*):
            If set to `True`, `past_key_values` key value states are returned and can be used to speed up decoding (see
            `past_key_values`).
        output_attentions (`bool`, *optional*):
            Whether or not to return the attentions tensors of all attention layers. See `attentions` under returned
            tensors for more detail.
        output_hidden_states (`bool`, *optional*):
            Whether or not to return the hidden states of all layers. See `hidden_states` under returned tensors for
            more detail.
        return_dict (`bool`, *optional*):
            If set to `True`, the model will return a [`~utils.Seq2SeqLMOutput`] instead of a plain tuple.
        kwargs (*optional*): Remaining dictionary of keyword arguments. Keyword arguments come in two flavors:

            - Without a prefix which will be input as `**encoder_kwargs` for the encoder forward function.
            - With a *decoder_* prefix which will be input as `**decoder_kwargs` for the decoder forward function.
"""


def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start_token_id: int):
    """
    Shift input ids one token to the right.
    """
    shifted_input_ids = input_ids.new_zeros(input_ids.shape)
    shifted_input_ids[:, 1:] = input_ids[:, :-1].clone()
    if decoder_start_token_id is None:
        raise ValueError("Make sure to set the decoder_start_token_id attribute of the model's configuration.")
    shifted_input_ids[:, 0] = decoder_start_token_id

    if pad_token_id is None:
        raise ValueError("Make sure to set the pad_token_id attribute of the model's configuration.")
    # replace possible -100 values in labels by `pad_token_id`
    shifted_input_ids.masked_fill_(shifted_input_ids == -100, pad_token_id)

    return shifted_input_ids


@add_start_docstrings(ENCODER_DECODER_START_DOCSTRING)
class EncoderDecoderModel(PreTrainedModel):
    r"""
    [`EncoderDecoderModel`] is a generic model class that will be instantiated as a transformer architecture with one
    of the base model classes of the library as encoder and another one as decoder when created with the
    :meth*~transformers.AutoModel.from_pretrained* class method for the encoder and
    :meth*~transformers.AutoModelForCausalLM.from_pretrained* class method for the decoder.
    """
    config_class = EncoderDecoderConfig
    base_model_prefix = "encoder_decoder"
    main_input_name = "input_ids"
    supports_gradient_checkpointing = True

    def __init__(
        self,
        config: Optional[PretrainedConfig] = None,
        encoder: Optional[PreTrainedModel] = None,
=====TF
            Mask to avoid performing attention on padding token indi
...[3377 characters omitted]...
      "inputs_embeds": inputs_embeds,
                "output_attentions": output_attentions,
                "output_hidden_states": output_hidden_states,
                "return_dict": return_dict,
                "training": training,
            }

            # Add arguments to encoder from `kwargs_encoder`
            encoder_inputs.update(kwargs_encoder)

            # Handle the case where the inputs are passed as a single dict which contains `labels`.
            # The `labels` shouldn't be passed to `self.encoder` below, because it is a based model without this
            # parameter (otherwise, an error occurs when `input_processing` is called inside `self.encoder.call()`).
            if "labels" in encoder_inputs:
                labels = encoder_inputs.pop("labels")

            # handle the init case where `dummy_inputs` returns a dict containing `decoder_input_ids`.
            if "decoder_input_ids" in encoder_inputs:
                decoder_input_ids = encoder_inputs.pop("decoder_input_ids")
            # handle the init case where `dummy_inputs` returns a dict containing `decoder_input_ids`.
            if "decoder_attention_mask" in encoder_inputs:
                decoder_attention_mask = encoder_inputs.pop("decoder_attention_mask")

            encoder_outputs = self.encoder(**encoder_inputs)

        encoder_hidden_states = encoder_outputs[0]

        # optionally project encoder_hidden_states
        if (
            self.encoder.config.hidden_size != self.decoder.config.hidden_size
            and self.decoder.config.cross_attention_hidden_size is None
        ):
            encoder_hidden_states = self.enc_to_dec_proj(encoder_hidden_states)

        if (labels is not None) and (decoder_input_ids is None and decoder_inputs_embeds is None):
            decoder_input_ids = shift_tokens_right(
                labels, self.config.pad_token_id, self.config.decoder_start_token_id
            )

        decoder_inputs = {
            "input_ids": decoder_input_ids,
            "attention_mask": decoder_attention_mask,
            "encoder_hidden_states": encoder_hidden_states,
            "encoder_attention_mask": attention_mask,
            "inputs_embeds": decoder_inputs_embeds,
            "output_attentions": output_attentions,
            "output_hidden_states": output_hidden_states,
            "use_cache": use_cache,
            "past_key_values": past_key_values,
            "return_dict": return_dict,
            "training": training,
        }

        # Add arguments to decoder from `kwargs_decoder`
        decoder_inputs.update(kwargs_decoder)

        decoder_outputs = self.decoder(**decoder_inputs)

        logits = decoder_outputs[0]

        # Compute loss independent from decoder (as some shift the logits inside them)
        loss = None
        if labels is not None:
            warnings.warn(DEPRECATION_WARNING, FutureWarning)
            loss = self.hf_compute_loss(labels, logits)

        if not return_dict:
            past_key_values = None
            if use_cache:
                past_key_values = decoder_outputs[1]
            # The starting index of the remaining elements in `decoder_outputs`
            start_index = sum([1 if x is not None else 0 for x in (loss, logits, past_key_values)])

            if not isinstance(encoder_outputs, tuple):
                encoder_outputs = encoder_outputs.to_tuple()
            output = (loss, logits, past_key_values) + decoder_outputs[start_index:] + encoder_outputs
            output = tuple([x for x in output if x is not None])
            return output

        return TFSeq2SeqLMOutput(
            loss=loss,
            logits=decoder_outputs.logits,
            past_key_values=decoder_outputs.past_key_values,
            decoder_hidden_states=decoder_outputs.hidden_states,
            decoder_attentions=decoder_outputs.attentions,
            cross_attentions=decoder_outputs.cross_attentions,
            encoder_last_hidden_state=encoder_outputs.last_hidden_state,
            encoder_hidden_states=encoder_outputs.hidden_states,
            encoder_attentions=encoder_outputs.attentions,
        )

    def prepare_inputs_for_generation(
        self, input_ids, past_key_values=None, attention_mask=None, use_cache=None, encoder_outputs=None, **kwargs
    ):
        decoder_inputs = self.decoder.prepare_inputs_for_generation(input_ids, past_key_values=past_key_values)
        decoder_attention_mask = decoder_inputs["attention_mask"] if "attention_mask" in decoder_inputs else None
        past_key_values = decoder_inputs.get("past_key_values")
        if past_key_values is None:
            past_key_values = decoder_inputs.get("past")  # e.g. on TF GPT2
        input_dict = {
            "input_ids": None,  # needs to be passed to make Keras.layer.__call__ happy
            "attention_mask": attention_mask,
            "decoder_attention_mask": decoder_attention_mask,
            "decoder_input_ids": decoder_inputs["input_ids"],
            # TODO (joao): the `TFBaseModelOutput` wrapper should not be needed after the generate refactor is complete
            "encoder_outputs": TFBaseModelOutput(last_hidden_state=encoder_outputs[0]),
            "past_key_values": past_key_values,
            "use_cache": use_cache,
        }
        return input_dict

    def prepare_decoder_input_ids_from_labels(self, labels: tf.Tensor):
        return shift_tokens_right(labels, self.config.pad_token_id, self.config.decoder_start_token_id)

    def resize_token_embeddings(self, *args, **kwargs):
        raise NotImplementedError(
            "Resizing the embedding layers via the TFEncoderDecoderModel directly is not supported.Please use the"
            " respective methods of the wrapped objects (model.encoder.resize_token_embeddings(...) or"
            " model.decoder.resize_token_embeddings(...))"
        )

    def _reorder_cache(self, past, beam_idx):
        # apply decoder cache reordering here
        return self.decoder._reorder_cache(past, beam_idx)
====TFV
            If `past_key_values` is used, optionally only the last `decoder_input_ids` have to be input (see
            `past_key_values`).

            Provide for sequence to sequence training to the decoder. Indices can be obtained using
            [`PreTrainedTokenizer`]. See [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for
            details.
        decoder_attention_mask (`np.ndarray` or `tf.Tensor` of shape `(batch_size, target_sequence_length)`, *optional*):
            Default behavior: generate a tensor that ignores pad tokens in `decoder_input_ids`. Causal mask will also
            be used by default.
        encoder_outputs (`tuple(tuple(tf.Tensor)`, *optional*):
            This tuple must consist of (`last_hidden_state`, *optional*: `hidden_states`, *optional*: `attentions`)
            `last_hidden_state` (`tf.Tensor` of shape `({0}, hidden_size)`) is a tensor of hidden-states at the output
            of the last layer of the encoder. Used in the cross-attention of the decoder.
            if encoder_inputs["pixel_values"] is None:
                raise ValueError("You have to specify pixel_values")

            # Handle the case where the inputs are passed as a single dict which contains `labels`.
            # The `labels` shouldn't be passed to `self.encoder` below, because it is a based model without this
            # parameter (otherwise, an error occurs when `input_processing` is called inside `self.encoder.call()`).
            if "labels" in encoder_inputs:
                labels = encoder_inputs.pop("labels")

            # handle the init case where `dummy_inputs` returns a dict containing `decoder_input_ids`.
            if "decoder_input_ids" in encoder_inputs:
                decoder_input_ids = encoder_inputs.pop("decoder_input_ids")
            # handle the init case where `dummy_inputs` returns a dict containing `decoder_input_ids`.
            if "decoder_attention_mask" in encoder_inputs:
                decoder_attention_mask = encoder_inputs.pop("decoder_attention_mask")

            encoder_outputs = self.encoder(**encoder_inputs)

        encoder_hidden_states = encoder_outputs[0]

        # optionally project encoder_hidden_states
        if (
            self.encoder.config.hidden_size != self.decoder.config.hidden_size
            and self.decoder.config.cross_attention_hidden_size is None
        ):
            encoder_hidden_states = self.enc_to_dec_proj(encoder_hidden_states)

        if (labels is not None) and (decoder_input_ids is None and decoder_inputs_embeds is None):
            decoder_input_ids = shift_tokens_right(
                labels, self.config.pad_token_id, self.config.decoder_start_token_id
            )

        batch_size, sequence_length = shape_list(encoder_hidden_states)[:2]
        encoder_attention_mask = tf.ones(shape=(batch_size, sequence_length), dtype=tf.int32)

        decoder_inputs = {
            "input_ids": decoder_input_ids,
            "attention_mask": decoder_attention_mask,
            "encoder_hidden_states": encoder_hidden_states,
            "encoder_attention_mask": encoder_attention_mask,
            "inputs_embeds": decoder_inputs_embeds,
            "output_attentions": output_attentions,
            "output_hidden_states": output_hidden_states,
            "use_cache": use_cache,
            "past_key_values": past_key_values,
            "return_dict": return_dict,
            "training": training,
        }

        # Add arguments to decoder from `kwargs_decoder`
        decoder_inputs.update(kwargs_decoder)

        decoder_outputs = self.decoder(**decoder_inputs)

        logits = decoder_outputs[0]

        # Compute loss independent from decoder (as some shift the logits inside them)
        loss = None
        if labels is not None:
            warnings.warn(DEPRECATION_WARNING, FutureWarning)
            loss = self.hf_compute_loss(labels, logits)

~~~

#### 4. bash

~~~
cd /testbed; M=src/transformers/models; sed -n 95,103p $M/speech_encoder_decoder/modeling_speech_encoder_decoder.py; sed -n 530,560p $M/speech_encoder_decoder/modeling_speech_encoder_decoder.py; echo ====V; sed -n 108,114p $M/vision_encoder_decoder/modeling_vision_encoder_decoder.py; sed -n 595,625p $M/vision_encoder_decoder/modeling_vision_encoder_decoder.py; echo ===warn; grep -n "def warn_if_padding" -A45 src/transformers/modeling_utils.py; grep -rn "warn_if_padding_and_no_attention_mask" src | grep -v "def " | head -30; echo ===tests; sed -n 15,56p tests/models/encoder_decoder/test_modeling_encoder_decoder.py; sed -n 318,355p tests/models/encoder_decoder/test_modeling_encoder_decoder.py;  sed -n 668,770p tests/models/encoder_decoder/test_modeling_encoder_decoder.py
~~~

**Result 4**

~~~
exit code 0, 0.8s

            For training, `decoder_input_ids` are automatically created by the model by shifting the `labels` to the
            right, replacing -100 by the `pad_token_id` and prepending them with the `decoder_start_token_id`.
        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
            Default behavior: generate a tensor that ignores pad tokens in `decoder_input_ids`. Causal mask will also
            be used by default.
        encoder_outputs (`tuple(torch.FloatTensor)`, *optional*):
            This tuple must consist of (`last_hidden_state`, *optional*: `hidden_states`, *optional*: `attentions`)
            `last_hidden_state` (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`) is a tensor
        if attention_mask is not None:
            encoder_attention_mask = self.encoder._get_feature_vector_attention_mask(
                encoder_hidden_states.shape[1], attention_mask
            )
        else:
            encoder_attention_mask = None

        if (labels is not None) and (decoder_input_ids is None and decoder_inputs_embeds is None):
            decoder_input_ids = shift_tokens_right(
                labels, self.config.pad_token_id, self.config.decoder_start_token_id
            )

        # Decode
        decoder_outputs = self.decoder(
            input_ids=decoder_input_ids,
            attention_mask=decoder_attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            inputs_embeds=decoder_inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            use_cache=use_cache,
            past_key_values=past_key_values,
            return_dict=return_dict,
            **kwargs_decoder,
        )

        # Compute loss independent from decoder (as some shift the logits inside them)
        loss = None
        if labels is not None:
            logits = decoder_outputs.logits if return_dict else decoder_outputs[0]
====V
            For training, `decoder_input_ids` are automatically created by the model by shifting the `labels` to the
            right, replacing -100 by the `pad_token_id` and prepending them with the `decoder_start_token_id`.
        decoder_attention_mask (`torch.BoolTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
            Default behavior: generate a tensor that ignores pad tokens in `decoder_input_ids`. Causal mask will also
            be used by default.
        encoder_outputs (`tuple(torch.FloatTensor)`, *optional*):
            This tuple must consist of (`last_hidden_state`, *optional*: `hidden_states`, *optional*: `attentions`)
            self.encoder.config.hidden_size != self.decoder.config.hidden_size
            and self.decoder.config.cross_attention_hidden_size is None
        ):
            encoder_hidden_states = self.enc_to_dec_proj(encoder_hidden_states)

        # else:
        encoder_attention_mask = None

        if (labels is not None) and (decoder_input_ids is None and decoder_inputs_embeds is None):
            decoder_input_ids = shift_tokens_right(
                labels, self.config.pad_token_id, self.config.decoder_start_token_id
            )

        # Decode
        decoder_outputs = self.decoder(
            input_ids=decoder_input_ids,
            attention_mask=decoder_attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            inputs_embeds=decoder_inputs_embeds,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            use_cache=use_cache,
            past_key_values=past_key_values,
            return_dict=return_dict,
            **kwargs_decoder,
        )

        # Compute loss independent from decoder (as some shift the logits inside them)
        loss = None
        if labels is not None:
===warn
3932:    def warn_if_padding_and_no_attention_mask(self, input_ids, attention_mask):
3933-        """
3934-        Shows a one-time warning if the input_ids appear to contain padding and no attention mask was given.
3935-        """
3936-
3937-        # Skip the check during tracing.
3938-        if is_torch_fx_proxy(input_ids) or torch.jit.is_tracing() or is_torchdynamo_compiling():
3939-            return
3940-
3941-        if (attention_mask is not None) or (self.config.pad_token_id is None):
3942-            return
3943-
3944-        # Check only the first and last input IDs to reduce overhead.
3945-        if self.config.pad_token_id in input_ids[:, [-1, 0]]:
3946-            warn_string = (
3947-                "We strongly recommend passing in an `attention_mask` since your input_ids may be padded. See "
3948-                "https://huggingface.co/docs/transformers/troubleshooting"
3949-                "#incorrect-output-when-padding-tokens-arent-masked."
3950-            )
3951-
3952-            # If the pad token is equal to either BOS, EOS, or SEP, we do not know whether the user should use an
3953-            # attention_mask or not. In this case, we should still show a warning because this is a rare case.
3954-            if (
3955-                (self.config.bos_token_id is not None and self.config.bos_token_id == self.config.pad_token_id)
3956-                or (self.config.eos_token_id is not None and self.config.eos_token_id == self.config.pad_token_id)
3957-                or (self.config.sep_token_id is not None and self.config.sep_token_id == self.config.pad_token_id)
3958-            ):
3959-                warn_string += (
3960-                    f"\nYou may ignore this warning if your `pad_token_id` ({self.config.pad_token_id}) is identical "
3961-                    f"to the `bos_token_id` ({self.config.bos_token_id}), `eos_token_id` ({self.config.eos_token_id}), "
3962-                    f"o
...[6109 characters omitted]...
s(
        self,
        config,
        input_ids,
        attention_mask,
        encoder_hidden_states,
        decoder_config,
        decoder_input_ids,
        decoder_attention_mask,
        labels,
        **kwargs,
    ):
        encoder_model, decoder_model = self.get_encoder_decoder_model(config, decoder_config)
        enc_dec_model = EncoderDecoderModel(encoder=encoder_model, decoder=decoder_model)
        enc_dec_model.to(torch_device)
        outputs_encoder_decoder = enc_dec_model(
            input_ids=input_ids,
            decoder_input_ids=decoder_input_ids,
            attention_mask=attention_mask,
            decoder_attention_mask=decoder_attention_mask,
            labels=labels,
        )

        loss = outputs_encoder_decoder["loss"]
        # check that backprop works
        loss.backward()

        self.assertEqual(
            outputs_encoder_decoder["logits"].shape, (decoder_input_ids.shape + (decoder_config.vocab_size,))
        )
        self.assertEqual(
            outputs_encoder_decoder["encoder_last_hidden_state"].shape, (input_ids.shape + (config.hidden_size,))
        )

    def _check_output_with_attentions(
        self, outputs_encoder_decoder, config, input_ids, decoder_config, decoder_input_ids
                self.assertLessEqual(max_diff, 1e-5)


@require_torch
class BertEncoderDecoderModelTest(EncoderDecoderMixin, unittest.TestCase):
    def get_pretrained_model(self):
        return EncoderDecoderModel.from_encoder_decoder_pretrained("bert-base-cased", "bert-base-cased")

    def get_encoder_decoder_model(self, config, decoder_config):
        encoder_model = BertModel(config)
        decoder_model = BertLMHeadModel(decoder_config)
        return encoder_model, decoder_model

    def prepare_config_and_inputs(self):
        model_tester = BertModelTester(self)
        encoder_config_and_inputs = model_tester.prepare_config_and_inputs()
        decoder_config_and_inputs = model_tester.prepare_config_and_inputs_for_decoder()
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = encoder_config_and_inputs
        (
            decoder_config,
            decoder_input_ids,
            decoder_token_type_ids,
            decoder_input_mask,
            decoder_sequence_labels,
            decoder_token_labels,
            decoder_choice_labels,
            encoder_hidden_states,
            encoder_attention_mask,
        ) = decoder_config_and_inputs

        # make sure that cross attention layers are added
        decoder_config.add_cross_attention = True
        return {
            "config": config,
            "input_ids": input_ids,
            "attention_mask": input_mask,
            "decoder_config": decoder_config,
            "decoder_input_ids": decoder_input_ids,
            "decoder_token_type_ids": decoder_token_type_ids,
            "decoder_attention_mask": decoder_input_mask,
            "decoder_sequence_labels": decoder_sequence_labels,
            "decoder_token_labels": decoder_token_labels,
            "decoder_choice_labels": decoder_choice_labels,
            "encoder_hidden_states": encoder_hidden_states,
            "labels": decoder_token_labels,
        }

    def test_relative_position_embeds(self):
        config_and_inputs = self.prepare_config_and_inputs()

        encoder_config = config_and_inputs["config"]
        decoder_config = config_and_inputs["decoder_config"]

        encoder_config.position_embedding_type = "relative_key_query"
        decoder_config.position_embedding_type = "relative_key_query"

        config = EncoderDecoderConfig.from_encoder_decoder_configs(encoder_config, decoder_config)
        model = EncoderDecoderModel(config).eval().to(torch_device)

        logits = model(
            input_ids=config_and_inputs["input_ids"], decoder_input_ids=config_and_inputs["decoder_input_ids"]
        ).logits

        self.assertTrue(logits.shape, (13, 7))

    @slow
    def test_bert2bert_summarization(self):
        model = EncoderDecoderModel.from_pretrained("patrickvonplaten/bert2bert-cnn_dailymail-fp16")
        model.to(torch_device)
        tokenizer = BertTokenizer.from_pretrained("patrickvonplaten/bert2bert-cnn_dailymail-fp16")

        ARTICLE_SIGMA = """(CNN)Sigma Alpha Epsilon is under fire for a video showing party-bound fraternity members singing a racist chant. SAE's national chapter suspended the students, but University of Oklahoma President David Boren took it a step further, saying the university's affiliation with the fraternity is permanently done. The news is shocking, but it's not the first time SAE has faced controversy. SAE was founded March 9, 1856, at the University of Alabama, five years before the American Civil War, according to the fraternity website. When the war began, the group had fewer than 400 members, of which "369 went to war for the Confederate States and seven for the Union Army," the website says. The fraternity now boasts more than 200,000 living alumni, along with about 15,000 undergraduates populating 219 chapters and 20 "colonies" seeking full membership at universities. SAE has had to work hard to change recently after a string of member deaths, many blamed on the hazing of new recruits, SAE national President Bradley Cohen wrote in a message on the fraternity's website. The fraternity's website lists more than 130 chapters cited or suspended for "health and safety incidents" since 2010. At least 30 of the incidents involved hazing, and dozens more involved alcohol. However, the list is missing numerous incidents from recent months. Among them, according to various media outlets: Yale University banned the SAEs from campus activities last month after members allegedly tried to interfere with a sexual misconduct investigation connected to an initiation rite. Stanford University in December suspended SAE housing privileges after finding sorority members attending a fraternity function were subjected to graphic sexual content. And Johns Hopkins University in November suspended the fraternity for underage drinking. "The media has labeled us as the 'nation's deadliest fraternity,' " Cohen said. In 2011, for example, a student died while being coerced into excessive alcohol consumption, according to a lawsuit. SAE's previous insurer dumped the fraternity. "As a result, we are paying Lloyd's of London the highest insurance rates in the Greek-letter world," Cohen said. Universities have turned down SAE's attempts to open new chapters, and the fraternity had to close 12 in 18 months over hazing incidents."""

        ARTICLE_AMERICA = """(CNN) -- The 2013 America's Cup will be faster than ever after organizers announced that wingsail catamarans will be the vessels of choice. The race has historically been between yachts with a single hull, however the 34th edition of the contest will be between multi-hull vessels with wings rather than traditional sails. This means the boats will travel faster through the water, with top speeds in excess of 30 knots, almost three times as fast as in the past. The Golden Gate Yacht Club, hosts of the 2013 race and holders of the cup, have also announced a new, shorter race format for the competition. In an attempt to boost interest in one of sailing's showpiece events an annual World Series will also take place, starting in 2011, resulting a world champion team being crowned. In addition, a youth America's Cup will also be introduced, set to begin in 2012. In a statement on the International Sailing Federation (ISAF) website, the CEO of 2010's winning syndicate BMW ORACLE Racing Russell Coutts explained the reasons behind the changes. "We believe this new format and new boat will put the America's Cup back at the pinnacle of our sport," said Coutts. "These changes will give equal opportunity to competitors and long-term economic stability to all teams and all commercial partners. We promised fairness and innovation and this is what we've delivered." The statement also explained how, in addition to generating interest in the contest, the new annual America's Cup World Series will provide increased commercial revenue for the teams and their sponsors. The venue for the 2013 contest is not due to be announced until the end of the year, with San Francisco, Valencia and a location near Rome believed to be under consideration. Vincenzo Onorato, President of the 2013 challengers Mascalzone Latino, supported the changes: "I think that we need to acknowledge that the Defender has kept its word. The America's Cup is going to have fair rules and a truly independent management of the racing."""

        EXPECTED_SUMMARY_SIGMA = """sae was founded in 1856, five years before the civil war. the fraternity has had to work hard to change recently. the university of oklahoma president says the university's affiliation with the fraternity is permanently done. the sae has had a string of members in recent months."""

        EXPECTED_SUMMARY_AMERICA = """the 2013 america's cup will be faster than ever. the 34th edition of the competition will be held in 2011. the 2013 race will be between multi - hull vessels with wings rather than traditional sails. the new america'' cup will provide increased commercial revenue. the event will also be expanded to a youth america'cup."""

        input_dict = tokenizer(
            [ARTICLE_SIGMA, ARTICLE_AMERICA],
            padding="max_length",
            pad_to_max_length=True,
            max_length=512,
            return_tensors="pt",
        )
        output_ids = model.generate(
            input_dict["input_ids"].to(torch_device), attention_mask=input_dict["attention_mask"].to(torch_device)
        )
        summary = tokenizer.batch_decode(output_ids, skip_special_tokens=True)

        self.assertEqual(summary, [EXPECTED_SUMMARY_SIGMA, EXPECTED_SUMMARY_AMERICA])


@require_torch

~~~

#### 5. bash

~~~
cd /testbed; grep -n "labels" tests/models/*encoder_decoder/*.py | head -60; grep -n "^class \|def prepare_config_and" tests/models/{speech,vision}_encoder_decoder/*.py; python -c "
import transformers,torch;print(transformers.__file__,torch.__version__)
import tensorflow as tf;print(tf.__version__)"; grep -n "labels\|attention_mask" docs/source/en/model_doc/*encoder-decoder.md
~~~

**Result 5**

~~~
exit code 0, 8.6s
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:320:    def check_encoder_decoder_model_labels(
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:329:        labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:340:            labels=labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:397:        labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:426:        labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:493:        labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:594:    def test_encoder_decoder_model_labels(self):
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:596:        self.check_encoder_decoder_model_labels(**input_ids_dict)
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:631:            "labels": inputs_dict["labels"],
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:690:            sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:691:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:692:            choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:699:            decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:700:            decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:701:            decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:716:            "decoder_sequence_labels": decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:717:            "decoder_token_labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:718:            "decoder_choice_labels": decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:720:            "labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:790:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:796:            decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:810:            "decoder_token_labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:812:            "labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:856:            sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:857:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:858:            choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:865:            decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:866:            decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:867:            decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:882:            "decoder_sequence_labels": decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:883:            "decoder_token_labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:884:            "decoder_choice_labels": decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:886:            "labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:910:            sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:911:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:912:            choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:920:            decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:921:            decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:922:            decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:939:            "decoder_sequence_labels": decoder_sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:940:            "decoder_token_labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:941:            "decoder_choice_labels": decoder_choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:943:            "labels": decoder_token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:990:            sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:991:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:992:            choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1000:            lm_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1015:            "labels": lm_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1046:            sequence_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1047:            token_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1048:            choice_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1056:            lm_labels,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:1071:            "labels": lm_labels,
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:226:    def check_encoder_decoder_model_labels(
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:235:        labels,
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:246:            labels=labels,
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:588:    def test_encoder_decoder_model_labels(self):
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:590:        self.check_encoder_decoder_model_labels(**input_ids_dict)
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:611:        labels = config_inputs_dict.pop("decoder_token_labels")
tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py:652:        tf_inputs_dict_with_labels = copy.copy(tf_inputs_dict)
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:58:class FlaxEncoderDecoderMixin:
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:62:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:578:class FlaxWav2Vec2GPT2ModelTest(FlaxEncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:602:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:695:class FlaxWav2Vec2BartModelTest(FlaxEncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:719:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:812:class FlaxWav2Vec2BertModelTest(FlaxEncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_flax_speech_encoder_decoder.py:836:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:46:class EncoderDecoderMixin:
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:50:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:445:class Wav2Vec2BertModelTest(EncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:469:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:509:class Speech2TextBertModelTest(EncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:533:    def prepare_config_and_inputs(self):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:585:class Wav2Vec2Speech2Text2(EncoderDecoderMixin, unittest.TestCase):
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:591:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:55:class FlaxEncoderDecoderMixin:
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:59:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:396:class FlaxViT2GPT2EncoderDecoderModelTest(FlaxEncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:402:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:434:class FlaxVisionEncoderDecoderModelTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py:460:class FlaxViT2GPT2ModelIntegrationTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:71:class TFVisionEncoderDecoderMixin:
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:75:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:628:class TFViT2GPT2EncoderDecoderModelTest(TFVisionEncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:637:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:673:class TFVisionEncoderDecoderModelTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:714:class TFVisionEncoderDecoderModelSaveLoadTests(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py:891:class TFViT2GPT2ModelIntegrationTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:72:class EncoderDecoderMixin:
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:76:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:375:class DeiT2RobertaModelTest(EncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:460:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:495:class ViT2BertModelTest(EncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:525:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:562:class Swin2BartModelTest(EncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:568:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:647:class ViT2TrOCR(EncoderDecoderMixin, unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:653:    def prepare_config_and_inputs(self):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:683:class TrOCRModelIntegrationTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:750:class ViT2GPT2ModelIntegrationTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:815:class DonutModelIntegrationTest(unittest.TestCase):
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:1011:class NougatModelIntegrationTest(unittest.TestCase):
/testbed/src/transformers/__init__.py 2.5.1+cpu
Traceback (most recent call last):
  File "<string>", line 3, in <module>
ModuleNotFoundError: No module named 'tensorflow'
docs/source/en/model_doc/encoder-decoder.md:116:`input_ids` of the encoded input sequence) and `labels` (which are the `input_ids` of the encoded
docs/source/en/model_doc/encoder-decoder.md:133:>>> labels = tokenizer(
docs/source/en/model_doc/encoder-decoder.md:139:>>> loss = model(input_ids=input_ids, labels=labels).loss
docs/source/en/model_doc/speech-encoder-decoder.md:89:speech inputs) and `labels` (which are the `input_ids` of the encoded target sequence).
docs/source/en/model_doc/speech-encoder-decoder.md:110:>>> # load its corresponding transcription and tokenize to generate labels
docs/source/en/model_doc/speech-encoder-decoder.md:111:>>> labels = tokenizer(ds[0]["text"], return_tensors="pt").input_ids
docs/source/en/model_doc/speech-encoder-decoder.md:114:>>> loss = model(input_values=input_values, labels=labels).loss
docs/source/en/model_doc/vision-encoder-decoder.md:119:images) and `labels` (which are the `input_ids` of the encoded target sequence).
docs/source/en/model_doc/vision-encoder-decoder.md:138:>>> labels = tokenizer(
docs/source/en/model_doc/vision-encoder-decoder.md:144:>>> loss = model(pixel_values=pixel_values, labels=labels).loss

~~~

#### 6. bash

~~~
cd /testbed; sed -n 160,192p src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py; sed -n 15,54p tests/models/encoder_decoder/test_modeling_encoder_decoder.py; echo ==V; sed -n 15,72p tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py; sed -n 494,562p tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py
~~~

**Result 6**

~~~
exit code 0, 0.6s

            - Without a prefix which will be input as `**encoder_kwargs` for the encoder forward function.
            - With a *decoder_* prefix which will be input as `**decoder_kwargs`` for the decoder forward function.
"""


def shift_tokens_right(input_ids: tf.Tensor, pad_token_id: int, decoder_start_token_id: int):
    if pad_token_id is None:
        raise ValueError("Make sure to set the pad_token_id attribute of the model's configuration.")
    pad_token_id = tf.cast(pad_token_id, input_ids.dtype)

    if decoder_start_token_id is None:
        raise ValueError("Make sure to set the decoder_start_token_id attribute of the model's configuration.")
    decoder_start_token_id = tf.cast(decoder_start_token_id, input_ids.dtype)

    start_tokens = tf.fill((shape_list(input_ids)[0], 1), decoder_start_token_id)
    shifted_input_ids = tf.concat([start_tokens, input_ids[:, :-1]], -1)
    # replace possible -100 values in labels by `pad_token_id`
    shifted_input_ids = tf.where(
        shifted_input_ids == -100, tf.fill(shape_list(shifted_input_ids), pad_token_id), shifted_input_ids
    )

    # "Verify that `labels` has only positive values and -100"
    assert_gte0 = tf.debugging.assert_greater_equal(shifted_input_ids, tf.constant(0, dtype=input_ids.dtype))

    # Make sure the assertion op is called by wrapping the result in an identity no-op
    with tf.control_dependencies([assert_gte0]):
        shifted_input_ids = tf.identity(shifted_input_ids)

    return shifted_input_ids


@add_start_docstrings(ENCODER_DECODER_START_DOCSTRING)


import tempfile
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device

from ...test_modeling_common import ids_tensor
from ..bart.test_modeling_bart import BartStandaloneDecoderModelTester
from ..bert.test_modeling_bert import BertModelTester
from ..bert_generation.test_modeling_bert_generation import BertGenerationEncoderTester
from ..gpt2.test_modeling_gpt2 import GPT2ModelTester
from ..prophetnet.test_modeling_prophetnet import ProphetNetStandaloneDecoderModelTester
from ..roberta.test_modeling_roberta import RobertaModelTester


if is_torch_available():
    import numpy as np
    import torch

    from transformers import (
        AutoConfig,
        AutoTokenizer,
        BartForCausalLM,
        BertGenerationDecoder,
        BertGenerationEncoder,
        BertLMHeadModel,
        BertModel,
        BertTokenizer,
        EncoderDecoderConfig,
        EncoderDecoderModel,
        GPT2LMHeadModel,
        ProphetNetForCausalLM,
        RobertaForCausalLM,
        RobertaModel,
    )
    from transformers.modeling_outputs import BaseModelOutput


==V

import re
import tempfile
import unittest

from datasets import load_dataset
from huggingface_hub import hf_hub_download
from packaging import version

from transformers import DonutProcessor, NougatProcessor, TrOCRProcessor
from transformers.testing_utils import (
    require_levenshtein,
    require_nltk,
    require_sentencepiece,
    require_torch,
    require_vision,
    slow,
    to_2tuple,
    torch_device,
)
from transformers.utils import cached_property, is_torch_available, is_vision_available

from ...test_modeling_common import floats_tensor, ids_tensor, random_attention_mask
from ..bart.test_modeling_bart import BartModelTester
from ..bert.test_modeling_bert import BertModelTester
from ..deit.test_modeling_deit import DeiTModelTester
from ..swin.test_modeling_swin import SwinModelTester
from ..trocr.test_modeling_trocr import TrOCRStandaloneDecoderModelTester
from ..vit.test_modeling_vit import ViTModelTester


if is_torch_available():
    import numpy as np
    import torch

    from transformers import (
        AutoTokenizer,
        BartForCausalLM,
        BertLMHeadModel,
        DeiTModel,
        SwinModel,
        TrOCRForCausalLM,
        VisionEncoderDecoderConfig,
        VisionEncoderDecoderModel,
        ViTModel,
    )
    from transformers.modeling_outputs import BaseModelOutput


if is_vision_available():
    import PIL
    from PIL import Image

    from transformers import ViTImageProcessor


@require_torch
class EncoderDecoderMixin:
@require_torch
class ViT2BertModelTest(EncoderDecoderMixin, unittest.TestCase):
    def get_pretrained_model_and_inputs(self):
        model = VisionEncoderDecoderModel.from_encoder_decoder_pretrained(
            "hf-internal-testing/tiny-random-vit", "hf-internal-testing/tiny-bert"
        )
        batch_size = 13
        pixel_values = floats_tensor(
            [
                batch_size,
                model.encoder.config.num_channels,
                model.encoder.config.image_size,
                model.encoder.config.image_size,
            ]
        )
        # for ViT, the sequence length is equal to the number of patches + 1 (for the [CLS] token)
        decoder_input_ids = ids_tensor([batch_size, 4], model.decoder.config.vocab_size)
        decoder_attention_mask = random_attention_mask([batch_size, 4])
        inputs = {
            "pixel_values": pixel_values,
            "decoder_input_ids": decoder_input_ids,
            "decoder_attention_mask": decoder_attention_mask,
        }

        return model, inputs

    def get_encoder_decoder_model(self, config, decoder_config):
        encoder_model = ViTModel(config).eval()
        decoder_model = BertLMHeadModel(decoder_config).eval()
        return encoder_model, decoder_model

    def prepare_config_and_inputs(self):
        vit_model_tester = ViTModelTester(self)
        bert_model_tester = BertModelTester(self)
        encoder_config_and_inputs = vit_model_tester.prepare_config_and_inputs()
        decoder_config_and_inputs = bert_model_tester.prepare_config_and_inputs_for_decoder()

        config, pixel_values, _ = encoder_config_and_inputs

        (
            decoder_config,
            decoder_input_ids,
            decoder_token_type_ids,
            decoder_input_mask,
            decoder_sequence_labels,
            decoder_token_labels,
            decoder_choice_labels,
            encoder_attention_mask,
            _,
        ) = decoder_config_and_inputs

        # make sure that cross attention layers are added
        decoder_config.add_cross_attention = True
        return {
            "config": config,
            "pixel_values": pixel_values,
            "decoder_config": decoder_config,
            "decoder_input_ids": decoder_input_ids,
            "decoder_token_type_ids": decoder_token_type_ids,
            "decoder_attention_mask": decoder_input_mask,
            "decoder_sequence_labels": decoder_sequence_labels,
            "decoder_token_labels": decoder_token_labels,
            "decoder_choice_labels": decoder_choice_labels,
            "labels": decoder_token_labels,
        }


@require_torch
class Swin2BartModelTest(EncoderDecoderMixin, unittest.TestCase):

~~~

#### 7. bash

~~~
cd /testbed; sed -n 15,46p tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py; sed -n 444,508p tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py; echo ==TF; sed -n 15,60p tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py; grep -n "^class TFBertE" -A65 tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py
~~~

**Result 7**

~~~
exit code 0, 0.5s


import tempfile
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device

from ...test_modeling_common import floats_tensor, ids_tensor, random_attention_mask
from ..bert.test_modeling_bert import BertModelTester
from ..speech_to_text.test_modeling_speech_to_text import Speech2TextModelTester
from ..speech_to_text_2.test_modeling_speech_to_text_2 import Speech2Text2StandaloneDecoderModelTester
from ..wav2vec2.test_modeling_wav2vec2 import Wav2Vec2ModelTester


if is_torch_available():
    import numpy as np
    import torch

    from transformers import (
        BertLMHeadModel,
        Speech2Text2ForCausalLM,
        SpeechEncoderDecoderConfig,
        SpeechEncoderDecoderModel,
        Wav2Vec2Model,
    )
    from transformers.modeling_outputs import BaseModelOutput
    from transformers.models.speech_to_text.modeling_speech_to_text import Speech2TextEncoder


@require_torch
class EncoderDecoderMixin:
@require_torch
class Wav2Vec2BertModelTest(EncoderDecoderMixin, unittest.TestCase):
    def get_pretrained_model_and_inputs(self):
        model = SpeechEncoderDecoderModel.from_encoder_decoder_pretrained(
            "facebook/wav2vec2-base-960h", "bert-base-cased"
        )
        batch_size = 13
        input_values = floats_tensor([batch_size, 512], scale=1.0)
        attention_mask = random_attention_mask([batch_size, 512])
        decoder_input_ids = ids_tensor([batch_size, 4], model.decoder.config.vocab_size)
        decoder_attention_mask = random_attention_mask([batch_size, 4])
        inputs = {
            "input_values": input_values,
            "attention_mask": attention_mask,
            "decoder_input_ids": decoder_input_ids,
            "decoder_attention_mask": decoder_attention_mask,
        }

        return model, inputs

    def get_encoder_decoder_model(self, config, decoder_config):
        encoder_model = Wav2Vec2Model(config).eval()
        decoder_model = BertLMHeadModel(decoder_config).eval()
        return encoder_model, decoder_model

    def prepare_config_and_inputs(self):
        bert_model_tester = BertModelTester(self)
        wav2vec2_model_tester = Wav2Vec2ModelTester(self)
        encoder_config_and_inputs = wav2vec2_model_tester.prepare_config_and_inputs()
        decoder_config_and_inputs = bert_model_tester.prepare_config_and_inputs_for_decoder()
        (
            config,
            input_values,
            input_mask,
        ) = encoder_config_and_inputs
        (
            decoder_config,
            decoder_input_ids,
            decoder_token_type_ids,
            decoder_input_mask,
            decoder_sequence_labels,
            decoder_token_labels,
            decoder_choice_labels,
            encoder_attention_mask,
            _,
        ) = decoder_config_and_inputs

        # make sure that cross attention layers are added
        decoder_config.add_cross_attention = True
        return {
            "config": config,
            "input_values": input_values,
            "attention_mask": input_mask,
            "decoder_config": decoder_config,
            "decoder_input_ids": decoder_input_ids,
            "decoder_token_type_ids": decoder_token_type_ids,
            "decoder_attention_mask": decoder_input_mask,
            "decoder_sequence_labels": decoder_sequence_labels,
            "decoder_token_labels": decoder_token_labels,
            "decoder_choice_labels": decoder_choice_labels,
            "labels": decoder_token_labels,
        }


@require_torch
==TF


from __future__ import annotations

import copy
import os
import tempfile
import unittest

import numpy as np

from transformers import is_tf_available, is_torch_available
from transformers.testing_utils import is_pt_tf_cross_test, require_tf, require_torch, slow, torch_device
from transformers.utils.generic import ModelOutput

from ...test_modeling_tf_common import ids_tensor
from ..bert.test_modeling_tf_bert import TFBertModelTester
from ..gpt2.test_modeling_tf_gpt2 import TFGPT2ModelTester
from ..rembert.test_modeling_tf_rembert import TFRemBertModelTester
from ..roberta.test_modeling_tf_roberta import TFRobertaModelTester


if is_tf_available():
    import tensorflow as tf

    from transformers import (
        AutoConfig,
        AutoTokenizer,
        EncoderDecoderConfig,
        TFAutoModel,
        TFAutoModelForCausalLM,
        TFBertLMHeadModel,
        TFBertModel,
        TFEncoderDecoderModel,
        TFGPT2LMHeadModel,
        TFRemBertForCausalLM,
        TFRemBertModel,
        TFRobertaForCausalLM,
        TFRobertaModel,
    )
    from transformers.modeling_tf_outputs import TFBaseModelOutput

if is_torch_available():
    import torch

    from transformers import BertLMHeadModel, BertModel, EncoderDecoderModel
702:class TFBertEncoderDecoderModelTest(TFEncoderDecoderMixin, unittest.TestCase):
703-    def setUp(self):
704-        self.encoder_model_tester = TFBertModelTester(self, batch_size=13)
705-        self.decoder_model_tester = TFBertModelTester(self, batch_size=13)
706-
707-    def get_pretrained_model(self):
708-        return TFEncoderDecoderModel.from_encoder_decoder_pretrained(
709-            "hf-internal-testing/tiny-random-bert",
710-            "hf-internal-testing/tiny-random-bert",
711-        )
712-
713-    def get_encoder_decoder_model(self, config, decoder_config):
714-        encoder_model = TFBertModel(config, name="encoder")
715-        decoder_model = TFBertLMHeadModel(decoder_config, name="decoder")
716-        return encoder_model, decoder_model
717-
718-    def prepare_config_and_inputs(self):
719-        encoder_config_and_inputs = self.encoder_model_tester.prepare_config_and_inputs()
720-        decoder_config_and_inputs = self.decoder_model_tester.prepare_config_and_inputs_for_decoder()
721-        (
722-            config,
723-            input_ids,
724-            token_type_ids,
725-            attention_mask,
726-            sequence_labels,
727-            token_labels,
728-            choice_labels,
729-        ) = encoder_config_and_inputs
730-        (
731-            decoder_config,
732-            decoder_input_ids,
733-            decoder_token_type_ids,
734-            decoder_attention_mask,
735-            decoder_sequence_labels,
736-            decoder_token_labels,
737-            decoder_choice_labels,
738-            encoder_hidden_states,
739-            encoder_attention_mask,
740-        ) = decoder_config_and_inputs
741-
742-        # make sure that cross attention layers are added
743-        decoder_config.add_cross_attention = True
744-        #  disable cache for now
745-        decoder_config.use_cache = False
746-        return {
747-            "config": config,
748-            "input_ids": input_ids,
749-            "attention_mask": attention_mask,
750-            "decoder_config": decoder_config,
751-            "decoder_input_ids": decoder_input_ids,
752-            "decoder_token_type_ids": decoder_token_type_ids,
753-            "decoder_attention_mask": decoder_attention_mask,
754-            "decoder_sequence_labels": decoder_sequence_labels,
755-            "decoder_token_labels": decoder_token_labels,
756-            "decoder_choice_labels": decoder_choice_labels,
757-            "encoder_hidden_states": encoder_hidden_states,
758-            "labels": decoder_token_labels,
759-        }
760-
761-    @slow
762-    @is_pt_tf_cross_test
763-    def test_bert2bert_summarization(self):
764-        from transformers import EncoderDecoderModel
765-
766-        tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
767-

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; sed -n 15,71p tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py; sed -n 627,672p tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py; (time python -m pytest -q -x tests/models/encoder_decoder/test_modeling_encoder_decoder.py tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py -n 8 2>&1 | tail -15)",
 "timeout_s": 1200
}
~~~

**Result 8**

~~~
exit code 0, 158.9s
""" Testing suite for the TensorFlow VisionEncoderDecoder model. """


from __future__ import annotations

import copy
import os
import tempfile
import unittest

import numpy as np

from transformers import is_tf_available, is_torch_available, is_vision_available
from transformers.testing_utils import (
    is_pt_tf_cross_test,
    require_tf,
    require_torch,
    require_vision,
    slow,
    torch_device,
)
from transformers.utils.generic import ModelOutput

from ...test_modeling_tf_common import floats_tensor, ids_tensor
from ..gpt2.test_modeling_tf_gpt2 import TFGPT2ModelTester
from ..vit.test_modeling_tf_vit import TFViTModelTester


if is_tf_available():
    import tensorflow as tf

    from transformers import (
        AutoConfig,
        AutoImageProcessor,
        AutoTokenizer,
        TFAutoModel,
        TFAutoModelForCausalLM,
        TFGPT2LMHeadModel,
        TFVisionEncoderDecoderModel,
        TFViTModel,
        VisionEncoderDecoderConfig,
    )
    from transformers.modeling_tf_outputs import TFBaseModelOutput

if is_torch_available():
    import torch

    from transformers import GPT2LMHeadModel, VisionEncoderDecoderModel, ViTModel

if is_vision_available():
    from PIL import Image

    from transformers import ViTImageProcessor


@require_tf
class TFVisionEncoderDecoderMixin:
@require_tf
class TFViT2GPT2EncoderDecoderModelTest(TFVisionEncoderDecoderMixin, unittest.TestCase):
    def get_pretrained_model(self):
        return TFVisionEncoderDecoderModel.from_encoder_decoder_pretrained("google/vit-base-patch16-224-in21k", "gpt2")

    def get_encoder_decoder_model(self, config, decoder_config):
        encoder_model = TFViTModel(config, name="encoder")
        decoder_model = TFGPT2LMHeadModel(decoder_config, name="decoder")
        return encoder_model, decoder_model

    def prepare_config_and_inputs(self):
        model_tester_encoder = TFViTModelTester(self, batch_size=13)
        model_tester_decoder = TFGPT2ModelTester(self)
        encoder_config_and_inputs = model_tester_encoder.prepare_config_and_inputs()
        decoder_config_and_inputs = model_tester_decoder.prepare_config_and_inputs_for_decoder()
        (config, pixel_values, labels) = encoder_config_and_inputs
        (
            decoder_config,
            decoder_input_ids,
            decoder_attention_mask,
            decoder_head_mask,
            decoder_token_type_ids,
            decoder_sequence_labels,
            decoder_token_labels,
            decoder_choice_labels,
            encoder_hidden_states,
            encoder_attention_mask,
        ) = decoder_config_and_inputs

        # make sure that cross attention layers are added
        decoder_config.add_cross_attention = True
        # disable cache for now
        decoder_config.use_cache = False
        return {
            "config": config,
            "pixel_values": pixel_values,
            "decoder_config": decoder_config,
            "decoder_input_ids": decoder_input_ids,
            "decoder_attention_mask": decoder_attention_mask,
            "decoder_token_labels": decoder_token_labels,
            "encoder_hidden_states": encoder_hidden_states,  # This is not used in the tests.
            "labels": decoder_token_labels,
        }


@require_tf
    warnings.warn(DEPRECATION_WARNING, FutureWarning)

tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BertGenerationEncoderDecoderModelTest::test_encoder_decoder_model_generate
tests/models/encoder_decoder/test_modeling_encoder_decoder.py::RoBertaEncoderDecoderModelTest::test_encoder_decoder_model_generate
tests/models/encoder_decoder/test_modeling_encoder_decoder.py::GPT2EncoderDecoderModelTest::test_encoder_decoder_model_generate
tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BartEncoderDecoderModelTest::test_encoder_decoder_model_generate
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::Swin2BartModelTest::test_encoder_decoder_model_generate
tests/models/encoder_decoder/test_modeling_encoder_decoder.py::ProphetNetEncoderDecoderModelTest::test_encoder_decoder_model_generate
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::ViT2TrOCR::test_encoder_decoder_model_generate
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py::Wav2Vec2Speech2Text2::test_encoder_decoder_model_generate
  /testbed/src/transformers/generation/utils.py:1462: UserWarning: You have modified the pretrained model configuration to control generation. This is a deprecated strategy to control generation and will be removed soon, in a future version. Please use and modify the model generation configuration (see https://huggingface.co/docs/transformers/generation_strategies#default-text-generation-configuration )
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
149 passed, 21 skipped, 177 warnings in 144.25s (0:02:24)

real	2m38.381s
user	6m46.434s
sys	0m31.413s

~~~

#### 9. bash

~~~
cd /testbed; for f in encoder_decoder/test_modeling_encoder_decoder vision_encoder_decoder/test_modeling_vision_encoder_decoder speech_encoder_decoder/test_modeling_speech_encoder_decoder encoder_decoder/test_modeling_tf_encoder_decoder vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder; do echo "== $f"; grep -n "def test_encoder_decoder_model_generate\|def test_encoder_decoder_model_output_attentions(\|def test_training_gradient\|def test_real_model\|def test_encoder_decoder_model_labels" -B2 -A4 tests/models/$f.py; done; grep -n "class CaptureLogger" -A5 src/transformers/testing_utils.py; grep -n "cache_clear" -B6 -A6 tests/test_modeling_utils.py | head -40
~~~

**Result 9**

~~~
exit code 0, 1.7s
== encoder_decoder/test_modeling_encoder_decoder
592-        self.check_save_and_load_encoder_decoder_model(**input_ids_dict)
593-
594:    def test_encoder_decoder_model_labels(self):
595-        input_ids_dict = self.prepare_config_and_inputs()
596-        self.check_encoder_decoder_model_labels(**input_ids_dict)
597-
598:    def test_encoder_decoder_model_output_attentions(self):
599-        input_ids_dict = self.prepare_config_and_inputs()
600-        self.check_encoder_decoder_model_output_attentions(**input_ids_dict)
601-
602-    def test_encoder_decoder_model_output_attentions_from_config(self):
--
604-        self.check_encoder_decoder_model_output_attentions_from_config(**input_ids_dict)
605-
606:    def test_encoder_decoder_model_generate(self):
607-        input_ids_dict = self.prepare_config_and_inputs()
608-        self.check_encoder_decoder_model_generate(**input_ids_dict)
609-
610-    def test_encoder_decoder_model_shared_weights(self):
--
612-        self.create_and_check_encoder_decoder_shared_weights(**input_ids_dict)
613-
614:    def test_training_gradient_checkpointing(self):
615-        inputs_dict = self.prepare_config_and_inputs()
616-        encoder_model, decoder_model = self.get_encoder_decoder_model(
617-            inputs_dict["config"], inputs_dict["decoder_config"]
618-        )
--
638-
639-    @slow
640:    def test_real_model_save_load_from_pretrained(self):
641-        model_2 = self.get_pretrained_model()
642-        model_2.to(torch_device)
643-        input_ids = ids_tensor([13, 5], model_2.config.encoder.vocab_size)
644-        decoder_input_ids = ids_tensor([13, 1], model_2.config.encoder.vocab_size)
== vision_encoder_decoder/test_modeling_vision_encoder_decoder
320-        self.check_save_and_load_encoder_decoder_model(**input_ids_dict)
321-
322:    def test_encoder_decoder_model_output_attentions(self):
323-        input_ids_dict = self.prepare_config_and_inputs()
324-        self.check_encoder_decoder_model_output_attentions(**input_ids_dict)
325-
326:    def test_encoder_decoder_model_generate(self):
327-        input_ids_dict = self.prepare_config_and_inputs()
328-        self.check_encoder_decoder_model_generate(**input_ids_dict)
329-
330:    def test_training_gradient_checkpointing(self):
331-        inputs_dict = self.prepare_config_and_inputs()
332-        encoder_model, decoder_model = self.get_encoder_decoder_model(
333-            inputs_dict["config"], inputs_dict["decoder_config"]
334-        )
--
351-
352-    @slow
353:    def test_real_model_save_load_from_pretrained(self):
354-        model_2, inputs = self.get_pretrained_model_and_inputs()
355-        model_2.to(torch_device)
356-
357-        with torch.no_grad():
--
640-
641-    # there are no published pretrained BART-causal checkpoints for now
642:    def test_real_model_save_load_from_pretrained(self):
643-        pass
644-
645-
646-@require_torch
--
675-
676-    # there are no published pretrained TrOCR checkpoints for now
677:    def test_real_model_save_load_from_pretrained(self):
678-        pass
679-
680-
681-@require_vision
== speech_encoder_decoder/test_modeling_speech_encoder_decoder
389-        self.check_save_and_load_encoder_decoder_model(**input_ids_dict)
390-
391:    def test_encoder_decoder_model_output_attentions(self):
392-        input_ids_dict = self.prepare_config_and_inputs()
393-        self.check_encoder_decoder_model_output_attentions(**input_ids_dict)
394-
395:    def test_encoder_decoder_model_generate(self):
396-        input_ids_dict = self.prepare_config_and_inputs()
397-        self.check_encoder_decoder_model_generate(**input_ids_dict)
398-
399:    def test_training_gradient_checkpointing(self):
400-        inputs_dict = self.prepare_config_and_inputs()
401-        encoder_model, decoder_model = self.get_encoder_decoder_model(
402-            inputs_dict["config"], inputs_dict["decoder_config"]
403-        )
--
421-
422-    @slow
423:    def test_real_model_save_load_from_pretrained(self):
424-        model_2, inputs = self.get_pretrained_model_and_inputs()
425-        model_2.to(torch_device)
426-
427-        with torch.no_grad():
--
578-
579-    # all published pretrained models are Speech2TextModel != Speech2TextEncoder
580:    def test_real_model_save_load_from_pretrained(self):
581-        pass
582-
583-
584-@require_torch
--
618-
619-    # there are no published pretrained Speech2Text2ForCausalLM for now
620:    def test_real_model_save_load_from_pretrained(self):
621-        pass
== encoder_decoder/test_modeling_tf_encoder_decoder
586-        self.check_save_and_load(**input_ids_dict)
587-
588:    def test_encoder_decoder_model_labels(self):
589-        input_ids_dict = self.prepare_config_and_inputs()
590-        self.check_encoder_decoder_model_labels(**input_ids_dict)
591-
592:    def test_encoder_decoder_model_output_attentions(self):
593-        input_ids_dict = self.prepare_config_and_inputs()
594-        self.check_encoder_decoder_model_output_attentions(**input_ids_dict)
595-
596-    def test_encoder_decoder_model_output_attentions_from_config(self):
--
598-        self.check_encoder_decoder_model_output_attentions_from_config(**input_ids_dict)
599-
600:    def test_encoder_decoder_model_generate(self):
601-        input_ids_dict = self.prepare_config_and_inputs()
602-        self.check_encoder_decoder_model_generate(**input_ids_dict)
603-
604-    def assert_almost_equals(self, a: np.ndarray, b: np.ndarray, tol: float):
== vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder
515-        self.check_save_and_load(**config_inputs_dict)
516-
517:    def test_encoder_decoder_model_labels(self):
518-        config_inputs_dict = self.prepare_config_and_inputs()
519-        self.check_encoder_decoder_model_labels(**config_inputs_dict)
520-
521:    def test_encoder_decoder_model_output_attentions(self):
522-        config_inputs_dict = self.prepare_config_and_inputs()
523-        self.check_encoder_decoder_model_output_attentions(**config_inputs_dict)
524-
525:    def test_encoder_decoder_model_generate(self):
526-        config_inputs_dict = self.prepare_config_and_inputs()
527-        self.check_encoder_decoder_model_generate(**config_inputs_dict)
528-
529-    def assert_almost_equals(self, a: np.ndarray, b: np.ndarray, tol: float):
--
595-
596-    @slow
597:    def test_real_model_save_load_from_pretrained(self):
598-        model_2 = self.get_pretrained_model()
599-        pixel_values = floats_tensor(
600-            [
601-                13,
1157:class CaptureLogger:
1158-    """
1159-    Context manager to capture `logging` streams
1160-
1161-    Args:
1162-        logger: 'logging` logger object
940-            self.assertEqual(loading_info["unexpected_keys"], ["added_key"])
941-
942-    def test_warn_if_padding_and_no_attention_mask(self):
943-        logger = logging.get_logger("transformers.modeling_utils")
944-
945-        with self.subTest("Ensure no warnings when pad_token_id is None."):
946:            logger.warning_once.cache_clear()
947-            with CaptureLogger(logger) as cl:
948-                config_no_pad_token = PretrainedConfig()
949-                config_no_pad_token.pad_token_id = None
950-                model = ModelWithHead(config_no_pad_token)
951-                input_ids = torch.tensor([[0, 345, 232, 328, 740, 140, 1695, 69, 6078, 0, 0]])
952-                model.warn_if_padding_and_no_attention_mask(input_ids, attention_mask=None)
953-            self.assertNotIn("We strongly recommend passing in an `attention_mask`", cl.out)
954-
955-        with self.subTest("Ensure no warnings when there is an attention_mask."):
956:            logger.warning_once.cache_clear()
957-            with CaptureLogger(logger) as cl:
958-                config = PretrainedConfig()
959-                config.pad_token_id = 0
960-                model = ModelWithHead(config)
961-                input_ids = torch.tensor([[0, 345, 232, 328, 740, 140, 1695, 69, 6078, 0, 0]])
962-                attention_mask = torch.tensor([[1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0]])
963-                model.warn_if_padding_and_no_attention_mask(input_ids, attention_mask)
964-            self.assertNotIn("We strongly recommend passing in an `attention_mask`", cl.out)
965-
966-        with self.subTest("Ensure no warnings when there are no pad_token_ids in the input_ids."):
967:            logger.warning_once.cache_clear()
968-            with CaptureLogger(logger) as cl:
969-                config = PretrainedConfig()
970-                config.pad_token_id = 0
971-                model = ModelWithHead(config)
972-                input_ids = torch.tensor([[1, 345, 232, 328, 740, 140, 1695, 69, 6078, 2341, 25]])
973-                model.warn_if_padding_and_no_attention_mask(input_ids, attention_mask=None)
974-            self.assertNotIn("We strongly recommend passing in an `attention_mask`", cl.out)
975-
976-        with self.subTest("Ensure a warning is shown when the input_ids start with a pad_token_id."):
977:            logger.warning_once.cache_clear()
978-            with CaptureLogger(logger) as cl:
979-                config = PretrainedConfig()

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 10. edit

~~~
{
 "path": "tests/models/encoder_decoder/test_modeling_encoder_decoder.py",
 "old": "        self.check_encoder_decoder_model_labels(**input_ids_dict)\n\n",
 "new": "        self.check_encoder_decoder_model_labels(**input_ids_dict)\n\n    def test_encoder_decoder_model_default_decoder_attention_mask(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_model, decoder_model = self.get_encoder_decoder_model(\n            inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        )\n        model = EncoderDecoderModel(encoder=encoder_model, decoder=decoder_model).to(torch_device).eval()\n        model.config.pad_token_id = 5\n\n        inputs = {\"input_ids\": inputs_dict[\"input_ids\"], \"attention_mask\": inputs_dict[\"attention_mask\"]}\n        labels = torch.tensor([[7, 8, 9, 10], [7, 8, -100, -100], [7, 5, 5, 5]], device=torch_device)\n        labels = labels.repeat(5, 1)[: inputs[\"input_ids\"].shape[0]]\n        expected_mask = torch.tensor([[1, 1, 1, 1], [1, 1, 1, 0], [1, 1, 0, 0]], device=torch_device)\n        expected_mask = expected_mask.repeat(5, 1)[: inputs[\"input_ids\"].shape[0]]\n\n        received = []\n        model.decoder.register_forward_pre_hook(\n            lambda module, args, kwargs: received.append(kwargs[\"attention_mask\"]), with_kwargs=True\n        )\n\n        # The start token is a real token, even for decoders that use the pad token as start token.\n        for decoder_start_token_id in [6, 5]:\n            with self.subTest(decoder_start_token_id=decoder_start_token_id), torch.no_grad():\n                model.config.decoder_start_token_id = decoder_start_token_id\n                default = model(**inputs, labels=labels)\n                self.assertIsNotNone(received[-1])\n                self.assertEqual(received[-1].tolist(), expected_mask.tolist())\n                explicit = model(**inputs, labels=labels, decoder_attention_mask=expected_mask)\n                self.assertTrue(torch.allclose(default.logits, explicit.logits, atol=1e-5))\n\n        with self.subTest(\"A given mask is kept\"), torch.no_grad():\n            given_mask = torch.ones_like(labels)\n            model(**inputs, labels=labels, decoder_attention_mask=given_mask)\n            self.assertIs(received[-1], given_mask)\n\n        with self.subTest(\"No mask is made for given decoder inputs\"), torch.no_grad():\n            model(**inputs, labels=labels, decoder_input_ids=inputs_dict[\"decoder_input_ids\"][:, :4])\n            self.assertIsNone(received[-1])\n\n"
}
~~~

**Result 10**

~~~
Edited tests/models/encoder_decoder/test_modeling_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/models/encoder_decoder/test_modeling_encoder_decoder.py",
 "old": "        self.assertTrue(logits.shape, (13, 7))\n\n    @slow\n    def test_bert2bert_summarization(self):",
 "new": "        self.assertTrue(logits.shape, (13, 7))\n\n    def get_bert2bert_with_padding(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_config, decoder_config = inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        for sub_config in (encoder_config, decoder_config):\n            sub_config.pad_token_id = 5\n            sub_config.decoder_start_token_id = 6\n        config = EncoderDecoderConfig.from_encoder_decoder_configs(encoder_config, decoder_config)\n        config.pad_token_id = 5\n        config.decoder_start_token_id = 6\n        model = EncoderDecoderModel(config).to(torch_device).eval()\n\n        input_ids = torch.tensor([[10, 55, 89, 11, 57], [10, 21, 5, 5, 5]], device=torch_device)\n        labels = torch.tensor([[33, 23, 91, 12, 19, 96], [87, 85, 13, 5, 5, 5]], device=torch_device)\n        return model, input_ids, input_ids.ne(5).long(), labels\n\n    def test_bert2bert_default_decoder_attention_mask(self):\n        model, input_ids, attention_mask, labels = self.get_bert2bert_with_padding()\n\n        logger = logging.get_logger(\"transformers.modeling_utils\")\n        logger.warning_once.cache_clear()\n        with CaptureLogger(logger) as cl:\n            output = model(input_ids, attention_mask, labels=labels)\n        self.assertNotIn(\"We strongly recommend passing in an `attention_mask`\", cl.out)\n\n        # attending to the padding gives a different result\n        output_ignoring_padding = model(\n            input_ids, attention_mask, labels=labels, decoder_attention_mask=torch.ones_like(labels)\n        )\n        self.assertNotAlmostEqual(output.loss.item(), output_ignoring_padding.loss.item(), places=6)\n\n    def test_bert2bert_labels_with_past_key_values(self):\n        # e.g. prefix tuning: a mask of the length of the labels would not cover the cached prefix\n        model, input_ids, attention_mask, labels = self.get_bert2bert_with_padding()\n        prefix = torch.tensor([[6, 7], [6, 7]], device=torch_device)\n        past_key_values = model(input_ids, attention_mask, decoder_input_ids=prefix, use_cache=True).past_key_values\n\n        output = model(input_ids, attention_mask, labels=labels, past_key_values=past_key_values)\n        self.assertEqual(output.logits.shape[:2], labels.shape)\n\n    @slow\n    def test_bert2bert_summarization(self):"
}
~~~

**Result 11**

~~~
Edited tests/models/encoder_decoder/test_modeling_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/models/encoder_decoder/test_modeling_encoder_decoder.py",
 "old": "from transformers.testing_utils import require_torch, slow, torch_device\n",
 "new": "from transformers.testing_utils import CaptureLogger, require_torch, slow, torch_device\nfrom transformers.utils import logging\n"
}
~~~

**Result 12**

~~~
Edited tests/models/encoder_decoder/test_modeling_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py",
 "old": "    def test_training_gradient_checkpointing(self):\n        inputs_dict",
 "new": "    def test_encoder_decoder_model_default_decoder_attention_mask(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_model, decoder_model = self.get_encoder_decoder_model(\n            inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        )\n        model = VisionEncoderDecoderModel(encoder=encoder_model, decoder=decoder_model).to(torch_device).eval()\n        model.config.pad_token_id = 5\n\n        pixel_values = inputs_dict[\"pixel_values\"][:3]\n        labels = torch.tensor([[7, 8, 9, 10], [7, 8, -100, -100], [7, 5, 5, 5]], device=torch_device)\n        expected_mask = torch.tensor([[1, 1, 1, 1], [1, 1, 1, 0], [1, 1, 0, 0]], device=torch_device)\n\n        received = []\n        model.decoder.register_forward_pre_hook(\n            lambda module, args, kwargs: received.append(kwargs[\"attention_mask\"]), with_kwargs=True\n        )\n\n        # The start token is a real token, even for decoders that use the pad token as start token.\n        for decoder_start_token_id in [6, 5]:\n            with self.subTest(decoder_start_token_id=decoder_start_token_id), torch.no_grad():\n                model.config.decoder_start_token_id = decoder_start_token_id\n                model(pixel_values=pixel_values, labels=labels)\n                self.assertIsNotNone(received[-1])\n                self.assertEqual(received[-1].tolist(), expected_mask.tolist())\n\n        with self.subTest(\"A given mask is kept\"), torch.no_grad():\n            given_mask = torch.ones_like(labels)\n            model(pixel_values=pixel_values, labels=labels, decoder_attention_mask=given_mask)\n            self.assertIs(received[-1], given_mask)\n\n    def test_training_gradient_checkpointing(self):\n        inputs_dict"
}
~~~

**Result 13**

~~~
Edited tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py",
 "old": "    def test_training_gradient_checkpointing(self):\n        inputs_dict",
 "new": "    def test_encoder_decoder_model_default_decoder_attention_mask(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_model, decoder_model = self.get_encoder_decoder_model(\n            inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        )\n        model = SpeechEncoderDecoderModel(encoder=encoder_model, decoder=decoder_model).to(torch_device).eval()\n        model.config.pad_token_id = 5\n\n        input_name = \"input_values\" if \"input_values\" in inputs_dict else \"input_features\"\n        inputs = {name: inputs_dict[name][:3] for name in (input_name, \"attention_mask\")}\n        labels = torch.tensor([[7, 8, 9, 10], [7, 8, -100, -100], [7, 5, 5, 5]], device=torch_device)\n        expected_mask = torch.tensor([[1, 1, 1, 1], [1, 1, 1, 0], [1, 1, 0, 0]], device=torch_device)\n\n        received = []\n        model.decoder.register_forward_pre_hook(\n            lambda module, args, kwargs: received.append(kwargs[\"attention_mask\"]), with_kwargs=True\n        )\n\n        # The start token is a real token, even for decoders that use the pad token as start token.\n        for decoder_start_token_id in [6, 5]:\n            with self.subTest(decoder_start_token_id=decoder_start_token_id), torch.no_grad():\n                model.config.decoder_start_token_id = decoder_start_token_id\n                model(**inputs, labels=labels)\n                self.assertIsNotNone(received[-1])\n                self.assertEqual(received[-1].tolist(), expected_mask.tolist())\n\n        with self.subTest(\"A given mask is kept\"), torch.no_grad():\n            given_mask = torch.ones_like(labels)\n            model(**inputs, labels=labels, decoder_attention_mask=given_mask)\n            self.assertIs(received[-1], given_mask)\n\n    def test_training_gradient_checkpointing(self):\n        inputs_dict"
}
~~~

**Result 14**

~~~
Edited tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py",
 "old": "        self.check_encoder_decoder_model_labels(**input_ids_dict)\n\n",
 "new": "        self.check_encoder_decoder_model_labels(**input_ids_dict)\n\n    def test_encoder_decoder_model_default_decoder_attention_mask(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_model, decoder_model = self.get_encoder_decoder_model(\n            inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        )\n        model = TFEncoderDecoderModel(encoder=encoder_model, decoder=decoder_model)\n        model.config.pad_token_id = 5\n\n        inputs = {\"input_ids\": inputs_dict[\"input_ids\"][:3], \"attention_mask\": inputs_dict[\"attention_mask\"][:3]}\n        labels = tf.constant([[7, 8, 9, 10], [7, 8, -100, -100], [7, 5, 5, 5]])\n        expected_mask = tf.constant([[1, 1, 1, 1], [1, 1, 1, 0], [1, 1, 0, 0]])\n\n        # The start token is a real token, even for decoders that use the pad token as start token.\n        for decoder_start_token_id in [6, 5]:\n            with self.subTest(decoder_start_token_id=decoder_start_token_id):\n                model.config.decoder_start_token_id = decoder_start_token_id\n                default = model(**inputs, labels=labels)\n                explicit = model(**inputs, labels=labels, decoder_attention_mask=expected_mask)\n                self.assert_almost_equals(default.logits.numpy(), explicit.logits.numpy(), 1e-5)\n\n"
}
~~~

**Result 15**

~~~
Edited tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py",
 "old": "        self.check_encoder_decoder_model_labels(**config_inputs_dict)\n\n",
 "new": "        self.check_encoder_decoder_model_labels(**config_inputs_dict)\n\n    def test_encoder_decoder_model_default_decoder_attention_mask(self):\n        inputs_dict = self.prepare_config_and_inputs()\n        encoder_model, decoder_model = self.get_encoder_decoder_model(\n            inputs_dict[\"config\"], inputs_dict[\"decoder_config\"]\n        )\n        model = TFVisionEncoderDecoderModel(encoder=encoder_model, decoder=decoder_model)\n        model.config.pad_token_id = 5\n\n        pixel_values = inputs_dict[\"pixel_values\"][:3]\n        labels = tf.constant([[7, 8, 9, 10], [7, 8, -100, -100], [7, 5, 5, 5]])\n        expected_mask = tf.constant([[1, 1, 1, 1], [1, 1, 1, 0], [1, 1, 0, 0]])\n\n        # The start token is a real token, even for decoders that use the pad token as start token.\n        for decoder_start_token_id in [6, 5]:\n            with self.subTest(decoder_start_token_id=decoder_start_token_id):\n                model.config.decoder_start_token_id = decoder_start_token_id\n                default = model(pixel_values=pixel_values, labels=labels)\n                explicit = model(pixel_values=pixel_values, labels=labels, decoder_attention_mask=expected_mask)\n                self.assert_almost_equals(default.logits.numpy(), explicit.logits.numpy(), 1e-5)\n\n"
}
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/{,vision_,speech_}encoder_decoder/ -k \"default_decoder_attention_mask or labels_with_past\" -n 8 2>&1 | grep -E \"^(E  |FAILED|ERROR|[0-9]+ )|passed|failed\" | sort | uniq -c | head -60",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
Edited tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
exit code 0, 79.3s
      1 14 failed, 1 passed, 5 skipped, 105 warnings in 68.51s (0:01:08)
     13 E               AssertionError: unexpectedly None
      1 E       AssertionError: 'We strongly recommend passing in an `attention_mask`' unexpectedly found in 'We strongly recommend passing in an `attention_mask` since your input_ids may be padded. See https://huggingface.co/docs/transformers/troubleshooting#incorrect-output-when-padding-tokens-arent-masked.\n'
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BartEncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BertEncoderDecoderModelTest::test_bert2bert_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BertEncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::BertGenerationEncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::GPT2EncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::ProphetNetEncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/encoder_decoder/test_modeling_encoder_decoder.py::RoBertaEncoderDecoderModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py::Speech2TextBertModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py::Wav2Vec2BertModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py::Wav2Vec2Speech2Text2::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::DeiT2RobertaModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::Swin2BartModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::ViT2BertModelTest::test_encoder_decoder_model_default_decoder_attention_mask
      1 FAILED tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py::ViT2TrOCR::test_encoder_decoder_model_default_decoder_attention_mask

~~~

**Assistant**

~~~
All of these fail for the issue's reason, and the `past_key_values` guard already passes, as it should. Now the fix.
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/encoder_decoder/modeling_encoder_decoder.py",
 "old": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n\n",
 "new": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n            # With `past_key_values` the mask would also have to cover the cached positions, so it is left to the user\n            if decoder_attention_mask is None and past_key_values is None:\n                decoder_attention_mask = decoder_input_ids.ne(self.config.pad_token_id).long()\n                # The start token is never padding, even if it has the same id as the pad token\n                decoder_attention_mask[:, 0] = 1\n\n"
}
~~~

**Result 18**

~~~
Edited src/transformers/models/encoder_decoder/modeling_encoder_decoder.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py",
 "old": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n\n",
 "new": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n            # With `past_key_values` the mask would also have to cover the cached positions, so it is left to the user\n            if decoder_attention_mask is None and past_key_values is None:\n                decoder_attention_mask = decoder_input_ids.ne(self.config.pad_token_id).long()\n                # The start token is never padding, even if it has the same id as the pad token\n                decoder_attention_mask[:, 0] = 1\n\n"
}
~~~

**Result 19**

~~~
Edited src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py",
 "old": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n\n",
 "new": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n            # With `past_key_values` the mask would also have to cover the cached positions, so it is left to the user\n            if decoder_attention_mask is None and past_key_values is None:\n                decoder_attention_mask = decoder_input_ids.ne(self.config.pad_token_id).long()\n                # The start token is never padding, even if it has the same id as the pad token\n                decoder_attention_mask[:, 0] = 1\n\n"
}
~~~

**Result 20**

~~~
Edited src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py",
 "old": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n\n",
 "new": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n            # With `past_key_values` the mask would also have to cover the cached positions, so it is left to the user\n            if decoder_attention_mask is None and past_key_values is None:\n                pad_token_id = tf.cast(self.config.pad_token_id, decoder_input_ids.dtype)\n                decoder_attention_mask = tf.cast(tf.math.not_equal(decoder_input_ids, pad_token_id), tf.int32)\n                # The start token is never padding, even if it has the same id as the pad token\n                decoder_attention_mask = tf.concat(\n                    [tf.ones_like(decoder_attention_mask[:, :1]), decoder_attention_mask[:, 1:]], axis=-1\n                )\n\n"
}
~~~

**Result 21**

~~~
Edited src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py",
 "old": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n\n",
 "new": "                labels, self.config.pad_token_id, self.config.decoder_start_token_id\n            )\n            # With `past_key_values` the mask would also have to cover the cached positions, so it is left to the user\n            if decoder_attention_mask is None and past_key_values is None:\n                pad_token_id = tf.cast(self.config.pad_token_id, decoder_input_ids.dtype)\n                decoder_attention_mask = tf.cast(tf.math.not_equal(decoder_input_ids, pad_token_id), tf.int32)\n                # The start token is never padding, even if it has the same id as the pad token\n                decoder_attention_mask = tf.concat(\n                    [tf.ones_like(decoder_attention_mask[:, :1]), decoder_attention_mask[:, 1:]], axis=-1\n                )\n\n"
}
~~~

**Result 22**

~~~
Edited src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; git diff --stat; python -m py_compile src/transformers/models/*encoder_decoder/modeling_tf*.py; python utils/check_copies.py 2>&1 | tail -3; ruff check src/transformers/models/*encoder_decoder tests/models/*encoder_decoder 2>&1 | tail -5; python -m pytest -q tests/models/{,vision_,speech_}encoder_decoder/ -n 8 2>&1 | grep -E \"^(E  |FAILED|ERROR)|passed|failed\"; git status --short",
 "timeout_s": 1500
}
~~~

**Result 23**

~~~
exit code 0, 157.9s
 .../encoder_decoder/modeling_encoder_decoder.py    |  5 ++
 .../encoder_decoder/modeling_tf_encoder_decoder.py |  8 +++
 .../modeling_speech_encoder_decoder.py             |  5 ++
 .../modeling_tf_vision_encoder_decoder.py          |  8 +++
 .../modeling_vision_encoder_decoder.py             |  5 ++
 .../test_modeling_encoder_decoder.py               | 80 +++++++++++++++++++++-
 .../test_modeling_tf_encoder_decoder.py            | 20 ++++++
 .../test_modeling_speech_encoder_decoder.py        | 31 +++++++++
 .../test_modeling_tf_vision_encoder_decoder.py     | 20 ++++++
 .../test_modeling_vision_encoder_decoder.py        | 30 ++++++++
 10 files changed, 211 insertions(+), 1 deletion(-)
/usr/bin/bash: line 1: ruff: command not found
  /usr/local/lib/python3.10/site-packages/torch/_dynamo/eval_frame.py:632: UserWarning: torch.utils.checkpoint: the use_reentrant parameter should be passed explicitly. In version 2.5 we will raise an exception if use_reentrant is not passed. use_reentrant=False is recommended, but if you need to preserve the current default behavior, you can pass use_reentrant=True. Refer to docs for more details on the differences between the two variants.
164 passed, 163 skipped, 185 warnings in 106.58s (0:01:46)
 M src/transformers/models/encoder_decoder/modeling_encoder_decoder.py
 M src/transformers/models/encoder_decoder/modeling_tf_encoder_decoder.py
 M src/transformers/models/speech_encoder_decoder/modeling_speech_encoder_decoder.py
 M src/transformers/models/vision_encoder_decoder/modeling_tf_vision_encoder_decoder.py
 M src/transformers/models/vision_encoder_decoder/modeling_vision_encoder_decoder.py
 M tests/models/encoder_decoder/test_modeling_encoder_decoder.py
 M tests/models/encoder_decoder/test_modeling_tf_encoder_decoder.py
 M tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py
 M tests/models/vision_encoder_decoder/test_modeling_tf_vision_encoder_decoder.py
 M tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py
?? =1.17

~~~

**Assistant**

~~~
When you pass only `labels`, the encoder-decoder models now also create `decoder_attention_mask` from the `decoder_input_ids` they generate. The "We strongly recommend passing in an `attention_mask`" warning from the issue no longer appears for a padded bert2bert example.

All the PyTorch tests for the three encoder-decoder families pass, both existing and new. **The TensorFlow changes have not been run**, because TensorFlow isn't installed here; I only checked that those files compile. Slow tests that need pretrained checkpoints were skipped.

**Where it applies:** I fixed `EncoderDecoderModel`, `VisionEncoderDecoderModel`, `SpeechEncoderDecoderModel`, `TFEncoderDecoderModel` and `TFVisionEncoderDecoderModel`. They share the same documented default and had the same gap. The Flax models don't take `labels`, so I left them alone.

**How it behaves:**
- **Padding:** pad tokens in the generated decoder inputs are masked, including those that replace `-100` in the labels.
- **Start token:** the first position is never masked, which differs slightly from the snippet in the issue. Some setups, such as GPT-2 decoders, use the same id for the start and pad tokens. Masking the start token there would leave the first position nothing valid to attend to, and it could then see later tokens.
- **Your own mask:** if you pass `decoder_attention_mask`, it is used unchanged. The issue suggested raising an error, but that would break existing callers.
- **With `past_key_values`:** no mask is created, because one the length of the labels wouldn't cover the cached positions. Cases like prefix tuning keep working as before.

**Training results may change:** if you trained with `labels` only, loss values on padded batches can shift slightly, because the decoder no longer attends to padding.

If you pass `decoder_input_ids` yourself without a mask, nothing is generated and the warning can still appear. The docs could be read as promising a mask there too, but the issue only covers the `labels` case.

I added tests to the existing encoder-decoder test files for the default mask, matching start and pad ids, explicit masks, the warning and `past_key_values`.
~~~

Session completed.
