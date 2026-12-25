# huggingface__transformers-28071

Local evaluation result: resolved.

Submitted patch SHA-256: `810e297f32cb08771453281e95a3b92fd5cfc3ece4922b7ae2ce3fb1b168446f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n "shift_spectrograms_right\|reduction_factor\|decoder_attention_mask\|stop_labels" -r src/transformers/models/speecht5/modeling_speecht5.py; grep -rn "shift_spectrograms_right" src tests | grep -v "speecht5/modeling_speecht5"; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -- tests/models/speecht5/test_modeling_speecht5.py | head; grep -n "^class \|def \|reduction_factor" tests/models/speecht5/test_modeling_speecht5.py
~~~

**Result 1**

~~~
exit code 0, 4.1s
43ee58588 Fix MusicGen SDPA (#31208)
833fc17a3 Pin datasets<2.20.0 for examples (#31417)
cfb22e035 Support Clip QKV for MPT (#31307)
 M setup.py
67:def shift_spectrograms_right(input_values: torch.Tensor, reduction_factor: int = 1):
72:    if reduction_factor > 1:
73:        input_values = input_values[:, reduction_factor - 1 :: reduction_factor]
746:        self.feat_out = nn.Linear(config.hidden_size, config.num_mel_bins * config.reduction_factor)
747:        self.prob_out = nn.Linear(config.hidden_size, config.reduction_factor)
1909:        self.reduction_factor = config.reduction_factor
1938:        stop_labels = torch.cat([~masks * 1.0, torch.ones(masks.size(0), 1).to(masks.device)], dim=1)
1939:        stop_labels = stop_labels[:, 1:].masked_select(masks)
1943:        bce_loss = self.bce_criterion(logits, stop_labels)
1953:            if self.reduction_factor > 1:
1954:                output_masks = output_masks[:, self.reduction_factor - 1 :: self.reduction_factor]
2023:        decoder_attention_mask (`torch.LongTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
2027:            If you want to change padding behavior, you should read [`SpeechT5Decoder._prepare_decoder_attention_mask`]
2141:        decoder_attention_mask: Optional[torch.LongTensor] = None,
2208:            attention_mask=decoder_attention_mask,
2289:        decoder_attention_mask: Optional[torch.LongTensor] = None,
2376:            decoder_attention_mask=decoder_attention_mask,
2498:    maxlen = int(encoder_last_hidden_state.size(1) * maxlenratio / model.config.reduction_factor)
2499:    minlen = int(encoder_last_hidden_state.size(1) * minlenratio / model.config.reduction_factor)
2535:        spectrum = spectrum.view(bsz, model.config.reduction_factor, model.config.num_mel_bins)
2640:        decoder_attention_mask: Optional[torch.LongTensor] = None,
2652:        stop_labels: Optional[torch.Tensor] = None,
2702:                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)
2710:            decoder_attention_mask=decoder_attention_mask,
2979:        decoder_attention_mask: Optional[torch.LongTensor] = None,
2991:        stop_labels: Optional[torch.Tensor] = None,
3047:                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)
3053:            decoder_attention_mask=decoder_attention_mask,
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.5s
25245ec26 Rename test_model_common_attributes -> test_model_get_set_embeddings (#31321)
21339a521 [tests] add `torch.use_deterministic_algorithms` for XPU (#30774)
673440d07 update ruff version (#30932)
8e64ba289 Add tests for batching support (#29297)
07ae53e6e Fix/speecht5 bug (#28481)
4309abedb Add speecht5 batch generation and fix wrong attention mask when padding (#25943)
f7ea959b9 [`core`/ `GC` / `tests`] Stronger GC tests (#27124)
db611aabe 🚨 🚨  Raise error when no speaker embeddings in speecht5._generate_speech (#26418)
54e17a15d Fix failing tests on `main` due to torch 2.1 (#26607)
6d3f9c1e2 add generate method to SpeechT5ForTextToSpeech (#25233)
59:def prepare_inputs_dict(
100:class SpeechT5ModelTester:
101:    def __init__(
123:    def prepare_config_and_inputs(self):
140:    def prepare_config_and_inputs_for_common(self):
144:    def get_config(self):
156:    def create_and_check_model_forward(self, config, inputs_dict):
168:class SpeechT5ModelTest(ModelTesterMixin, PipelineTesterMixin, unittest.TestCase):
182:    def setUp(self):
186:    def test_config(self):
189:    def test_model_forward(self):
193:    def test_forward_signature(self):
216:    def test_inputs_embeds(self):
220:    def test_model_get_set_embeddings(self):
223:    def test_retain_grad_hidden_states_attentions(self):
228:    def test_torchscript_output_attentions(self):
233:    def test_torchscript_output_hidden_state(self):
238:    def test_torchscript_simple(self):
244:class SpeechT5ForSpeechToTextTester:
245:    def __init__(
281:    def prepare_config_and_inputs(self):
298:    def prepare_config_and_inputs_for_common(self):
302:    def get_config(self):
320:    def create_and_check_model_forward(self, config, inputs_dict):
330:    def create_and_check_decoder_model_past_large_inputs(self, config, inputs_dict):
365:class SpeechT5ForSpeechToTextTest(ModelTesterMixin, unittest.TestCase):
374:    def setUp(self):
378:    def test_config(self):
381:    def test_save_load_strict(self):
391:    def test_model_forward(self):
395:    def test_decoder_model_past_with_large_inputs(self):
399:    def test_attention_outputs(self):
498:    def test_forward_signature(self):
520:    def test_hidden_states_output(self):
521:        def check_hidden_states_output(inputs_dict, config, model_class):
573:    def test_initialization(self):
601:    def test_inputs_embeds(self):
604:    def test_resize_embeddings_untied(self):
650:    def test_resize_tokens_embeddings(self):
695:    def test_retain_grad_hidden_states_attentions(self):
700:    def test_training(self):
703:    def test_training_gradient_checkpointing(self):
709:    def test_training_gradient_checkpointing_use_reentrant(self):
715:    def test_training_gradient_checkpointing_use_reentrant_false(self):
719:    def _mock_init_weights(self, module):
736:class SpeechT5ForSpeechToTextIntegrationTests(unittest.TestCase):
738:    def default_processor(self):
741:    def _load_datasamples(self, num_samples):
750:    def test_generation_librispeech(self):
767:    def test_generation_librispeech_batched(self):
794:class SpeechT5ForTextToSpeechTester:
795:    def __init__(
808:        reduction_factor=2,
824:        self.reduction_factor = reduction_factor
829:    def prepare_config_and_inputs(self):
846:    def prepare_config_and_inputs_for_common(self):
850:    def get_config(self):
861:            reduction_factor=self.reduction_factor,
867:    def create_and_check_model_forward(self, config, inputs_dict):
877:            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
882:class SpeechT5ForTextToSpeechTest(ModelTesterMixin, unittest.TestCase):
891:    def setUp(self):
895:    def test_config(self):
898:    def test_save_load_strict(self):
908:    def test_model_forward(self):
913:    def test_decoder_model_past_with_large_inputs(self):
917:    def test_determinism(self):
921:    def test_batching_equivalence(self):
924:    def test_forward_signature(self):
946:    def test_initialization(self):
970:    def test_inputs_embeds(self):
974:    def test_model_outputs_equivalence(self):
978:    def test_save_load(self):
981:    def test_retain_grad_hidden_states_attentions(self):
986:    def test_torchscript_output_attentions(self):
991:    def test_torchscript_output_hidden_state(self):
996:    def test_torchscript_simple(self):
1001:    def test_training(self):
1004:    def test_training_gradient_checkpointing(self):
1010:    def test_training_gradient_checkpointing_use_reentrant(self):
1016:    def test_training_gradient_checkpointing_use_reentrant_false(self):
1020:    def _mock_init_weights(self, module):
1034:class SpeechT5ForTextToSpeechIntegrationTests(unittest.TestCase):
1036:    def default_model(self):
1040:    def default_processor(self):
1044:    def default_vocoder(self):
1047:    def test_generation(self):
1076:    def test_one_to_many_generation(self):
1184:    def test_batch_generation(self):
1302:class SpeechT5ForSpeechToSpeechTester:
1303:    def __init__(
1322:        reduction_factor=2,
1344:        self.reduction_factor = reduction_factor
1349:    def prepare_config_and_inputs(self):
1366:    def prepare_config_and_inputs_for_common(self):
1370:    def get_config(self):
1387:            reduction_factor=self.reduction_factor,
1393:    def create_and_check_model_forward(self, config, inputs_dict):
1403:            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
1408:class SpeechT5ForSpeechToSpeechTest(ModelTesterMixin, unittest.TestCase):
1418:    def setUp(self):
1422:    def test_config(self):
1425:    def test_save_load_strict(self):
1435:    def test_model_forward(self):
1440:    def test_decoder_model_past_with_large_inputs(self):
1444:    def test_determinism(self):
1448:    def test_batching_equivalence(self):
1451:    def test_attention_outputs(self):
1550:    def test_forward_signature(self):
1572:    def test_hidden_states_output(self):
1573:        def check_hidden_states_output(inputs_dict, config, model_class):
1625:    def test_initialization(self):
1653:    def test_inputs_embeds(self):
1657:    def test_model_get_set_embeddings(self):
1661:    def test_model_outputs_equivalence(self):
1664:    def test_retain_grad_hidden_states_attentions(self):
1669:    def test_save_load(self):
1673:    def test_torchscript_output_attentions(self):
1678:    def test_torchscript_output_hidden_state(self):
1683:    def test_torchscript_simple(self):
1688:    def test_training(self):
1691:    def test_training_gradient_checkpointing(self):
1697:    def test_training_gradient_checkpointing_use_reentrant(self):
1703:    def test_training_gradient_checkpointing_use_reentrant_false(self):
1707:    def _mock_init_weights(self, module):
1724:class SpeechT5ForSpeechToSpeechIntegrationTests(unittest.TestCase):
1726:    def default_processor(self):
1729:    def _load_datasamples(self, num_samples):
1738:    def test_generation_librispeech(self):
1754:class SpeechT5HifiGanTester:
1755:    def __init__(
1769:    def prepare_config_and_inputs(self):
1774:    def get_config(self):
1780:    def create_and_check_model(self, config, input_values):
1785:    def prepare_config_and_inputs_for_common(self):
1792:class SpeechT5HifiGanTest(ModelTesterMixin, unittest.TestCase):
1807:    def setUp(self):
1811:    def test_config(self):
1820:    def test_model(self):
1824:    def test_forward_signature(self):
1839:    def test_hidden_states_output(self):
1843:    def test_initialization(self):
1847:    def test_inputs_embeds(self):
1851:    def test_model_get_set_embeddings(self):
1855:    def test_model_outputs_equivalence(self):
1859:    def test_retain_grad_hidden_states_attentions(self):
1863:    def test_save_load_fast_init_from_base(self):
1867:    def test_save_load_fast_init_to_base(self):
1870:    def test_batched_inputs_outputs(self):
1886:    def test_unbatched_inputs_outputs(self):

~~~

#### 3. bash

~~~
cd /testbed; f=src/transformers/models/speecht5/modeling_speecht5.py; sed -n 45,90p $f; sed -n 725,800p $f; sed -n 1900,2075p $f; sed -n 2630,2765p $f; sed -n 2975,3110p $f
~~~

**Result 3**

~~~
exit code 0, 0.2s

# General docstring
_CONFIG_FOR_DOC = "SpeechT5Config"


# Copied from transformers.models.bart.modeling_bart.shift_tokens_right
def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start_token_id: int):
    """
    Shift input ids one token to the right.
    """
    shifted_input_ids = input_ids.new_zeros(input_ids.shape)
    shifted_input_ids[:, 1:] = input_ids[:, :-1].clone()
    shifted_input_ids[:, 0] = decoder_start_token_id

    if pad_token_id is None:
        raise ValueError("self.model.config.pad_token_id has to be defined.")
    # replace possible -100 values in labels by `pad_token_id`
    shifted_input_ids.masked_fill_(shifted_input_ids == -100, pad_token_id)

    return shifted_input_ids


def shift_spectrograms_right(input_values: torch.Tensor, reduction_factor: int = 1):
    """
    Shift input spectrograms one timestep to the right. Also applies the reduction factor to the sequence length.
    """
    # thin out frames for reduction factor
    if reduction_factor > 1:
        input_values = input_values[:, reduction_factor - 1 :: reduction_factor]

    shifted_input_values = input_values.new_zeros(input_values.shape)
    shifted_input_values[:, 1:] = input_values[:, :-1].clone()

    # replace possible -100 values in labels by zeros
    shifted_input_values.masked_fill_(shifted_input_values == -100.0, 0.0)

    return shifted_input_values


# Copied from transformers.models.wav2vec2.modeling_wav2vec2._compute_mask_indices
def _compute_mask_indices(
    shape: Tuple[int, int],
    mask_prob: float,
    mask_length: int,
    attention_mask: Optional[torch.LongTensor] = None,
    min_masks: int = 0,
        if layer_id < config.speech_decoder_postnet_layers - 1:
            self.activation = nn.Tanh()
        else:
            self.activation = None

        self.dropout = nn.Dropout(config.speech_decoder_postnet_dropout)

    def forward(self, hidden_states):
        hidden_states = self.conv(hidden_states)
        hidden_states = self.batch_norm(hidden_states)
        if self.activation is not None:
            hidden_states = self.activation(hidden_states)
        hidden_states = self.dropout(hidden_states)
        return hidden_states


class SpeechT5SpeechDecoderPostnet(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.config = config

        self.feat_out = nn.Linear(config.hidden_size, config.num_mel_bins * config.reduction_factor)
        self.prob_out = nn.Linear(config.hidden_size, config.reduction_factor)

        self.layers = nn.ModuleList(
            [SpeechT5BatchNormConvLayer(config, i) for i in range(config.speech_decoder_postnet_layers)]
        )

    def forward(self, hidden_states: torch.Tensor):
        outputs_before_postnet = self.feat_out(hidden_states).view(hidden_states.size(0), -1, self.config.num_mel_bins)
        outputs_after_postnet = self.postnet(outputs_before_postnet)
        logits = self.prob_out(hidden_states).view(hidden_states.size(0), -1)
        return outputs_before_postnet, outputs_after_postnet, logits

    def postnet(self, hidden_states: torch.Tensor):
        layer_output = hidden_states.transpose(1, 2)
        for layer in self.layers:
            layer_output = layer(layer_output)
        return hidden_states + layer_output.transpose(1, 2)


class SpeechT5TextEncoderPrenet(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.config = config
        self.embed_tokens = nn.Embedding(config.vocab_size, config.hidden_size, config.pad_token_id)
        self.encode_positions = SpeechT5ScaledPositionalEncoding(
            config.positional_dropout,
            config.hidden_size,
            config.max_text_positions,
        )

    def get_input_embeddings(self):
        return self.embed_tokens

    def set_input_embeddings(self, value):
        self.embed_tokens = value

    def forward(self, input_ids: torch.Tensor):
        inputs_embeds = self.embed_tokens(input_ids)
        inputs_embeds = self.encode_positions(inputs_embeds)
        return inputs_embeds


class SpeechT5TextDecoderPrenet(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.config = config
        self.dropout = nn.Dropout(config.positional_dropout)
        self.embed_scale = math.sqrt(config.hidden_size) if config.scale_embedding else 1.0

        self.embed_tokens = nn.Embedding(config.vocab_size, config.hidden_size, config.pad_token_id)

        self.embed_positions = SpeechT5SinusoidalPositionalEmbedding(
            config.max_text_positions + config.pad_token_id + 1,
            config.hidden_size,
class SpeechT5SpectrogramLoss(nn.Module):
    """
    Loss computation used by SpeechT5ForTextToSpeech.
    """

    def __init__(self, config: SpeechT5Config):
        super().__init__()
        self.use_guided_attention_loss = config.use_guided_attention_loss
        self.guided_attention_loss_num_heads = config.guided_attention_loss_num_heads
        self.reduction_factor = config.reduction_factor

        self.l1_criterion = L1Loss()
        self.bce_criterion = BCEWithLogitsLoss(pos_weight=torch.tensor(5.0))

        if self.use_guided_attention_loss:
            self.attn_criterion = SpeechT5GuidedMultiheadAttentionLoss(config)

    def forward(
        self,
        attention_mask: torch.LongTensor,
        outputs_before_postnet: torch.FloatTensor,
        outputs_after_postnet: torch.FloatTensor,
        logits: torch.FloatTensor,
        labels: torch.FloatTensor,
        cross_attentions: Optional[torch.FloatTensor] = None,
    ) -> torch.Tensor:
        padding_mask = labels != -100.0

        # mask out the padded portions
        labels = labels.masked_select(padding_mask)
        outputs_before_postnet = outputs_before_postnet.masked_select(padding_mask)
        outputs_after_postnet = outputs_after_postnet.masked_select(padding_mask)

        # spectrogram loss
        l1_loss = self.l1_criterion(outputs_after_postnet, lab
...[11251 characters omitted]...
h.from_pretrained("microsoft/speecht5_tts")
        >>> vocoder = SpeechT5HifiGan.from_pretrained("microsoft/speecht5_hifigan")

        >>> inputs = processor(text="Hello, my dog is cute", return_tensors="pt")
        >>> speaker_embeddings = torch.zeros((1, 512))  # or load xvectors from a file

        >>> set_seed(555)  # make deterministic

        >>> # generate speech
        >>> speech = model.generate(inputs["input_ids"], speaker_embeddings=speaker_embeddings, vocoder=vocoder)
        >>> speech.shape
        torch.Size([15872])
        ```
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if labels is not None:
            if decoder_input_values is None:
                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)
            if self.config.use_guided_attention_loss:
                output_attentions = True

        outputs = self.speecht5(
            input_values=input_ids,
            attention_mask=attention_mask,
            decoder_input_values=decoder_input_values,
            decoder_attention_mask=decoder_attention_mask,
            head_mask=head_mask,
            decoder_head_mask=decoder_head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            encoder_outputs=encoder_outputs,
            past_key_values=past_key_values,
            use_cache=use_cache,
            speaker_embeddings=speaker_embeddings,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=True,
        )

        outputs_before_postnet, outputs_after_postnet, logits = self.speech_decoder_postnet(outputs[0])

        loss = None
        if labels is not None:
            criterion = SpeechT5SpectrogramLoss(self.config)
            loss = criterion(
                attention_mask,
                outputs_before_postnet,
                outputs_after_postnet,
                logits,
                labels,
                outputs.cross_attentions,
            )

        if not return_dict:
            output = (outputs_after_postnet,) + outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return Seq2SeqSpectrogramOutput(
            loss=loss,
            spectrogram=outputs_after_postnet,
            past_key_values=outputs.past_key_values,
            decoder_hidden_states=outputs.decoder_hidden_states,
            decoder_attentions=outputs.decoder_attentions,
            cross_attentions=outputs.cross_attentions,
            encoder_last_hidden_state=outputs.encoder_last_hidden_state,
            encoder_hidden_states=outputs.encoder_hidden_states,
            encoder_attentions=outputs.encoder_attentions,
        )

    @torch.no_grad()
    def generate(
        self,
        input_ids: torch.LongTensor,
        attention_mask: Optional[torch.LongTensor] = None,
        speaker_embeddings: Optional[torch.FloatTensor] = None,
        threshold: float = 0.5,
        minlenratio: float = 0.0,
        maxlenratio: float = 20.0,
        vocoder: Optional[nn.Module] = None,
        output_cross_attentions: bool = False,
        return_output_lengths: bool = False,
        **kwargs,
        self,
        input_values: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        decoder_input_values: Optional[torch.FloatTensor] = None,
        decoder_attention_mask: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.FloatTensor] = None,
        decoder_head_mask: Optional[torch.FloatTensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        past_key_values: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
        speaker_embeddings: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.FloatTensor] = None,
        stop_labels: Optional[torch.Tensor] = None,
    ) -> Union[Tuple, Seq2SeqSpectrogramOutput]:
        r"""
        input_values (`torch.FloatTensor` of shape `(batch_size, sequence_length)`):
            Float values of input raw speech waveform. Values can be obtained by loading a *.flac* or *.wav* audio file
            into an array of type `List[float]` or a `numpy.ndarray`, *e.g.* via the soundfile library (*pip install
            soundfile*). To prepare the array into `input_values`, the [`SpeechT5Processor`] should be used for padding
            and conversion into a tensor of type `torch.FloatTensor`. See [`SpeechT5Processor.__call__`] for details.
        decoder_input_values (`torch.FloatTensor` of shape `(batch_size, sequence_length, config.num_mel_bins)`):
            Float values of input mel spectrogram.

            SpeechT5 uses an all-zero spectrum as the starting token for `decoder_input_values` generation. If
            `past_key_values` is used, optionally only the last `decoder_input_values` have to be input (see
            `past_key_values`).
        speaker_embeddings (`torch.FloatTensor` of shape `(batch_size, config.speaker_embedding_dim)`, *optional*):
            Tensor containing the speaker embeddings.
        labels (`torch.FloatTensor` of shape `(batch_size, sequence_length, config.num_mel_bins)`, *optional*):
            Float values of target mel spectrogram. Spectrograms can be obtained using [`SpeechT5Processor`]. See
            [`SpeechT5Processor.__call__`] for details.

        Returns:

        Example:

        ```python
        >>> from transformers import SpeechT5Processor, SpeechT5ForSpeechToSpeech, SpeechT5HifiGan, set_seed
        >>> from datasets import load_dataset
        >>> import torch

        >>> dataset = load_dataset(
        ...     "hf-internal-testing/librispeech_asr_demo", "clean", split="validation"
        ... )  # doctest: +IGNORE_RESULT
        >>> dataset = dataset.sort("id")
        >>> sampling_rate = dataset.features["audio"].sampling_rate

        >>> processor = SpeechT5Processor.from_pretrained("microsoft/speecht5_vc")
        >>> model = SpeechT5ForSpeechToSpeech.from_pretrained("microsoft/speecht5_vc")
        >>> vocoder = SpeechT5HifiGan.from_pretrained("microsoft/speecht5_hifigan")

        >>> # audio file is decoded on the fly
        >>> inputs = processor(audio=dataset[0]["audio"]["array"], sampling_rate=sampling_rate, return_tensors="pt")

        >>> speaker_embeddings = torch.zeros((1, 512))  # or load xvectors from a file

        >>> set_seed(555)  # make deterministic

        >>> # generate speech
        >>> speech = model.generate_speech(inputs["input_values"], speaker_embeddings, vocoder=vocoder)
        >>> speech.shape
        torch.Size([77824])
        ```
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if labels is not None:
            if decoder_input_values is None:
                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)

        outputs = self.speecht5(
            input_values=input_values,
            attention_mask=attention_mask,
            decoder_input_values=decoder_input_values,
            decoder_attention_mask=decoder_attention_mask,
            head_mask=head_mask,
            decoder_head_mask=decoder_head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            encoder_outputs=encoder_outputs,
            past_key_values=past_key_values,
            use_cache=use_cache,
            speaker_embeddings=speaker_embeddings,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=True,
        )

        _, spectrogram, logits = self.speech_decoder_postnet(outputs[0])

        loss = None

        if not return_dict:
            output = (spectrogram,) + outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return Seq2SeqSpectrogramOutput(
            loss=loss,
            spectrogram=spectrogram,
            past_key_values=outputs.past_key_values,
            decoder_hidden_states=outputs.decoder_hidden_states,
            decoder_attentions=outputs.decoder_attentions,
            cross_attentions=outputs.cross_attentions,
            encoder_last_hidden_state=outputs.encoder_last_hidden_state,
            encoder_hidden_states=outputs.encoder_hidden_states,
            encoder_attentions=outputs.encoder_attentions,
        )

    @torch.no_grad()
    def generate_speech(
        self,
        input_values: torch.FloatTensor,
        speaker_embeddings: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        threshold: float = 0.5,
        minlenratio: float = 0.0,
        maxlenratio: float = 20.0,
        vocoder: Optional[nn.Module] = None,
        output_cross_attentions: bool = False,
        return_output_lengths: bool = False,
    ) -> torch.FloatTensor:
        r"""
        Converts a raw speech waveform into a sequence of mel spectrograms, which are subsequently turned back into a
        speech waveform using a vocoder.

        Args:
            input_values (`torch.FloatTensor` of shape `(batch_size, sequence_length)`):
                Float values of input raw speech waveform.

                Values can be obtained by loading a *.flac* or *.wav* audio file into an array of type `List[float]` or
                a `numpy.ndarray`, *e.g.* via the soundfile library (*pip install soundfile*). To prepare the array
                into `input_values`, the [`SpeechT5Processor`] should be used for padding and conversion into a tensor
                of type `torch.FloatTensor`. See [`SpeechT5Processor.__call__`] for details.

~~~

#### 4. bash

~~~
cd /testbed; t=tests/models/speecht5/test_modeling_speecht5.py; sed -n 15,98p $t; sed -n 794,945p $t; sed -n 1000,1050p $t; sed -n 1302,1450p $t; git show 4309abedb --stat; grep -n "decoder_attention_mask\|labels" -r src/transformers/models/speecht5/{processing,feature_extraction}*.py docs/source/en/tasks/text-to-speech.md docs/source/en/model_doc/speecht5.md; grep -rln "reduction_factor" src/transformers/models
~~~

**Result 4**

~~~
exit code 0, 0.9s
"""Testing suite for the PyTorch SpeechT5 model."""

import copy
import inspect
import tempfile
import unittest

from transformers import SpeechT5Config, SpeechT5HifiGanConfig
from transformers.testing_utils import (
    is_torch_available,
    require_deterministic_for_xpu,
    require_sentencepiece,
    require_tokenizers,
    require_torch,
    slow,
    torch_device,
)
from transformers.trainer_utils import set_seed
from transformers.utils import cached_property

from ...test_configuration_common import ConfigTester
from ...test_modeling_common import (
    ModelTesterMixin,
    _config_zero_init,
    floats_tensor,
    ids_tensor,
    random_attention_mask,
)
from ...test_pipeline_mixin import PipelineTesterMixin


if is_torch_available():
    import torch

    from transformers import (
        SpeechT5ForSpeechToSpeech,
        SpeechT5ForSpeechToText,
        SpeechT5ForTextToSpeech,
        SpeechT5HifiGan,
        SpeechT5Model,
        SpeechT5Processor,
    )


def prepare_inputs_dict(
    config,
    input_ids=None,
    input_values=None,
    decoder_input_ids=None,
    decoder_input_values=None,
    attention_mask=None,
    decoder_attention_mask=None,
    head_mask=None,
    decoder_head_mask=None,
    cross_attn_head_mask=None,
):
    if input_ids is not None:
        encoder_dict = {"input_ids": input_ids}
    else:
        encoder_dict = {"input_values": input_values}

    if decoder_input_ids is not None:
        decoder_dict = {"decoder_input_ids": decoder_input_ids}
    else:
        decoder_dict = {"decoder_input_values": decoder_input_values}

    if head_mask is None:
        head_mask = torch.ones(config.encoder_layers, config.encoder_attention_heads, device=torch_device)
    if decoder_head_mask is None:
        decoder_head_mask = torch.ones(config.decoder_layers, config.decoder_attention_heads, device=torch_device)
    if cross_attn_head_mask is None:
        cross_attn_head_mask = torch.ones(config.decoder_layers, config.decoder_attention_heads, device=torch_device)

    return {
        **encoder_dict,
        **decoder_dict,
        "attention_mask": attention_mask,
        "decoder_attention_mask": decoder_attention_mask,
        "head_mask": head_mask,
        "decoder_head_mask": decoder_head_mask,
        "cross_attn_head_mask": cross_attn_head_mask,
    }


class SpeechT5ForTextToSpeechTester:
    def __init__(
        self,
        parent,
        batch_size=13,
        encoder_seq_length=7,
        decoder_seq_length=1024,  # speech is longer
        is_training=False,
        hidden_size=24,
        num_hidden_layers=2,
        num_attention_heads=2,
        intermediate_size=4,
        vocab_size=81,
        num_mel_bins=20,
        reduction_factor=2,
        speech_decoder_postnet_layers=2,
        speech_decoder_postnet_units=32,
        speech_decoder_prenet_units=32,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.encoder_seq_length = encoder_seq_length
        self.decoder_seq_length = decoder_seq_length
        self.is_training = is_training
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.intermediate_size = intermediate_size
        self.vocab_size = vocab_size
        self.num_mel_bins = num_mel_bins
        self.reduction_factor = reduction_factor
        self.speech_decoder_postnet_layers = speech_decoder_postnet_layers
        self.speech_decoder_postnet_units = speech_decoder_postnet_units
        self.speech_decoder_prenet_units = speech_decoder_prenet_units

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.encoder_seq_length], self.vocab_size).clamp(2)
        attention_mask = random_attention_mask([self.batch_size, self.encoder_seq_length])

        decoder_input_values = floats_tensor([self.batch_size, self.decoder_seq_length, self.num_mel_bins], scale=1.0)
        decoder_attention_mask = random_attention_mask([self.batch_size, self.decoder_seq_length])

        config = self.get_config()
        inputs_dict = prepare_inputs_dict(
            config,
            input_ids=input_ids,
            decoder_input_values=decoder_input_values,
            attention_mask=attention_mask,
            decoder_attention_mask=decoder_attention_mask,
        )
        return config, inputs_dict

    def prepare_config_and_inputs_for_common(self):
        config, inputs_dict = self.prepare_config_and_inputs()
        return config, inputs_dict

    def get_config(self):
        return SpeechT5Config(
            hidden_size=self.hidden_size,
            encoder_layers=self.num_hidden_layers,
            decoder_layers=self.num_hidden_layers,
            encoder_attention_heads=self.num_attention_heads,
            decoder_attention_heads=self.num_attention_heads,
            encoder_ffn_dim=self.intermediate_size,
            decoder_ffn_dim=self.intermediate_size,
            vocab_size=self.vocab_size,
            num_mel_bins=self.num_mel_bins,
            reduction_factor=self.reduction_factor,
            speech_decoder_postnet_layers=self.speech_decoder_postnet_layers,
            speech_decoder_postnet_units=self.speech_decoder_postnet_units,
            speech_decoder_prenet_units=self.speech_decoder_prenet_units,
        )

    def create_and_check_model_forward(self, config, inputs_dict):
        model = SpeechT5ForTextToSpeech(config=config).to(torch_device).eval()

        input_ids = inputs_dict["input_ids"]
        attention_mask = inputs_dict["attention_mask"]
        decoder_input_values = inputs_dict["decoder_input_values"]

        result = model(input_ids, attention_mask=attention_mask, decoder_input_values=decoder_input_values)
        self.parent.assertEqual(
            result.spectrogram.shape,
            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
        )


@require_torch
class SpeechT5
...[7264 characters omitted]...
Config(
            hidden_size=self.hidden_size,
            encoder_layers=self.num_hidden_layers,
            decoder_layers=self.num_hidden_layers,
            encoder_attention_heads=self.num_attention_heads,
            decoder_attention_heads=self.num_attention_heads,
            encoder_ffn_dim=self.intermediate_size,
            decoder_ffn_dim=self.intermediate_size,
            conv_dim=self.conv_dim,
            conv_stride=self.conv_stride,
            conv_kernel=self.conv_kernel,
            conv_bias=self.conv_bias,
            num_conv_pos_embeddings=self.num_conv_pos_embeddings,
            num_conv_pos_embedding_groups=self.num_conv_pos_embedding_groups,
            vocab_size=self.vocab_size,
            num_mel_bins=self.num_mel_bins,
            reduction_factor=self.reduction_factor,
            speech_decoder_postnet_layers=self.speech_decoder_postnet_layers,
            speech_decoder_postnet_units=self.speech_decoder_postnet_units,
            speech_decoder_prenet_units=self.speech_decoder_prenet_units,
        )

    def create_and_check_model_forward(self, config, inputs_dict):
        model = SpeechT5ForSpeechToSpeech(config=config).to(torch_device).eval()

        input_values = inputs_dict["input_values"]
        attention_mask = inputs_dict["attention_mask"]
        decoder_input_values = inputs_dict["decoder_input_values"]

        result = model(input_values, attention_mask=attention_mask, decoder_input_values=decoder_input_values)
        self.parent.assertEqual(
            result.spectrogram.shape,
            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
        )


@require_torch
class SpeechT5ForSpeechToSpeechTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (SpeechT5ForSpeechToSpeech,) if is_torch_available() else ()
    all_generative_model_classes = (SpeechT5ForSpeechToSpeech,) if is_torch_available() else ()
    is_encoder_decoder = True
    test_pruning = False
    test_headmasking = False
    test_resize_embeddings = False

    input_name = "input_values"

    def setUp(self):
        self.model_tester = SpeechT5ForSpeechToSpeechTester(self)
        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_save_load_strict(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs()
        for model_class in self.all_model_classes:
            model = model_class(config)

            with tempfile.TemporaryDirectory() as tmpdirname:
                model.save_pretrained(tmpdirname)
                model2, info = model_class.from_pretrained(tmpdirname, output_loading_info=True)
            self.assertEqual(info["missing_keys"], [])

    def test_model_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model_forward(*config_and_inputs)

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_decoder_model_past_with_large_inputs(self):
        pass

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_determinism(self):
        pass

    @unittest.skip("skipped because there is always dropout in SpeechT5SpeechDecoderPrenet")
    def test_batching_equivalence(self):
        pass

commit 4309abedbc3b767303a07133e00af95876c4ad0b
Author: [author removed]
Date:   Tue Nov 14 17:54:09 2023 +0800

    Add speecht5 batch generation and fix wrong attention mask when padding (#25943)

    * fix speecht5 wrong attention mask when padding

    * enable batch generation and add parameter attention_mask

    * fix doc

    * fix format

    * batch postnet inputs, return batched lengths, and consistent to old api

    * fix format

    * fix format

    * fix the format

    * fix doc-builder error

    * add test, cross attention and docstring

    * optimize code based on reviews

    * docbuild

    * refine

    * not skip slow test

    * add consistent dropout for batching

    * loose atol

    * add another test regarding to the consistency of vocoder

    * fix format

    * refactor

    * add return_concrete_lengths as parameter for consistency w/wo batching

    * fix review issues

    * fix cross_attention issue

 .../models/speecht5/modeling_speecht5.py           | 227 ++++++++++++++++-----
 tests/models/speecht5/test_modeling_speecht5.py    |  84 +++++++-
 2 files changed, 257 insertions(+), 54 deletions(-)
src/transformers/models/speecht5/processing_speecht5.py:48:        You can process text by using the argument `text`, or process text labels by using the argument `text_target`.
src/transformers/models/speecht5/processing_speecht5.py:92:            labels = targets["input_values"]
src/transformers/models/speecht5/processing_speecht5.py:95:            labels = targets["input_ids"]
src/transformers/models/speecht5/processing_speecht5.py:103:            inputs["labels"] = labels
src/transformers/models/speecht5/processing_speecht5.py:105:            decoder_attention_mask = targets.get("attention_mask")
src/transformers/models/speecht5/processing_speecht5.py:106:            if decoder_attention_mask is not None:
src/transformers/models/speecht5/processing_speecht5.py:107:                inputs["decoder_attention_mask"] = decoder_attention_mask
src/transformers/models/speecht5/processing_speecht5.py:122:        - `labels` only, either log-mel spectrograms or text tokens
src/transformers/models/speecht5/processing_speecht5.py:123:        - `input_ids` and log-mel spectrogram `labels`
src/transformers/models/speecht5/processing_speecht5.py:124:        - `input_values` and text `labels`
src/transformers/models/speecht5/processing_speecht5.py:130:        labels = kwargs.pop("labels", None)
src/transformers/models/speecht5/processing_speecht5.py:134:        if input_values is None and input_ids is None and labels is None:
src/transformers/models/speecht5/processing_speecht5.py:136:                "You need to specify either an `input_values`, `input_ids`, or `labels` input to be padded."
src/transformers/models/speecht5/processing_speecht5.py:146:        if labels is not None:
src/transformers/models/speecht5/processing_speecht5.py:147:            if "input_ids" in labels or (isinstance(labels, list) and "input_ids" in labels[0]):
src/transformers/models/speecht5/processing_speecht5.py:148:                targets = self.tokenizer.pad(labels, **kwargs)
src/transformers/models/speecht5/processing_speecht5.py:149:                labels = targets["input_ids"]
src/transformers/models/speecht5/processing_speecht5.py:153:                targets = self.feature_extractor.pad(labels, *args, **kwargs)
src/transformers/models/speecht5/processing_speecht5.py:155:                labels = targets["input_values"]
src/transformers/models/speecht5/processing_speecht5.py:163:            inputs["labels"] = labels
src/transformers/models/speecht5/processing_speecht5.py:165:            decoder_attention_mask = targets.get("attention_mask")
src/transformers/models/speecht5/processing_speecht5.py:166:            if decoder_attention_mask is not None:
src/transformers/models/speecht5/processing_speecht5.py:167:                inputs["decoder_attention_mask"] = decoder_attention_mask
src/transformers/models/speecht5/feature_extraction_speecht5.py:290:                inputs["labels"] = inputs_target["input_values"]
src/transformers/models/speecht5/feature_extraction_speecht5.py:291:                decoder_attention_mask = inputs_target.get("attention_mask")
src/transformers/models/speecht5/feature_extraction_speecht5.py:292:                if decoder_attention_mask is not None:
src/transformers/models/speecht5/feature_extraction_speecht5.py:293:                    inputs["decoder_attention_mask"] = decoder_attention_mask
docs/source/en/tasks/text-to-speech.md:329:...     example["labels"] = example["labels"][0]
docs/source/en/tasks/text-to-speech.md:342:['input_ids', 'labels', 'stop_labels', 'speaker_embeddings']
docs/source/en/tasks/text-to-speech.md:352:The labels should be a log-mel spectrogram with 80 mel bins.
docs/source/en/tasks/text-to-speech.md:358:>>> plt.imshow(processed_example["labels"].T)
docs/source/en/tasks/text-to-speech.md:399:tokens, ensuring that all examples have the same length. For the spectrogram labels, the padded portions are replaced with the special value `-100`. This special value
docs/source/en/tasks/text-to-speech.md:413:...         label_features = [{"input_values": feature["labels"]} for feature in features]
docs/source/en/tasks/text-to-speech.md:417:...         batch = processor.pad(input_ids=input_ids, labels=label_features, return_tensors="pt")
docs/source/en/tasks/text-to-speech.md:420:...         batch["labels"] = batch["labels"].masked_fill(batch.decoder_attention_mask.unsqueeze(-1).ne(1), -100)
docs/source/en/tasks/text-to-speech.md:423:...         del batch["decoder_attention_mask"]
docs/source/en/tasks/text-to-speech.md:432:...             batch["labels"] = batch["labels"][:, :max_length]
docs/source/en/tasks/text-to-speech.md:488:...     label_names=["labels"],
src/transformers/models/speecht5/feature_extraction_speecht5.py
src/transformers/models/speecht5/configuration_speecht5.py
src/transformers/models/speecht5/modeling_speecht5.py
src/transformers/models/xmod/modeling_xmod.py
src/transformers/models/xmod/configuration_xmod.py
src/transformers/models/xmod/convert_xmod_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/fastspeech2_conformer/configuration_fastspeech2_conformer.py
src/transformers/models/fastspeech2_conformer/convert_fastspeech2_conformer_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/fastspeech2_conformer/modeling_fastspeech2_conformer.py

~~~

#### 5. bash

~~~
cd /testbed; f=src/transformers/models/speecht5/modeling_speecht5.py; sed -n 1630,1800p $f; sed -n 330,440p src/transformers/models/speecht5/feature_extraction_speecht5.py
~~~

**Result 5**

~~~
exit code 0, 0.3s
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            skip_the_layer = False
            if self.training:
                dropout_probability = torch.rand([])
                skip_the_layer = dropout_probability < self.layerdrop
            if skip_the_layer and not deepspeed_zero3_is_enabled:
                continue

            past_key_value = past_key_values[idx] if past_key_values is not None else None

            if self.gradient_checkpointing and self.training:
                layer_outputs = self._gradient_checkpointing_func(
                    decoder_layer.__call__,
                    hidden_states,
                    attention_mask,
                    encoder_hidden_states,
                    encoder_attention_mask,
                    head_mask[idx] if head_mask is not None else None,
                    cross_attn_head_mask[idx] if cross_attn_head_mask is not None else None,
                    None,
                    output_attentions,
                    use_cache,
                )
            else:
                layer_outputs = decoder_layer(
                    hidden_states,
                    attention_mask=attention_mask,
                    encoder_hidden_states=encoder_hidden_states,
                    encoder_attention_mask=encoder_attention_mask,
                    layer_head_mask=(head_mask[idx] if head_mask is not None else None),
                    cross_attn_layer_head_mask=(
                        cross_attn_head_mask[idx] if cross_attn_head_mask is not None else None
                    ),
                    past_key_value=past_key_value,
                    output_attentions=output_attentions,
                    use_cache=use_cache,
                )
            hidden_states = layer_outputs[0]

            if use_cache:
                next_decoder_cache += (layer_outputs[3 if output_attentions else 1],)

            if output_attentions:
                all_self_attentions = all_self_attentions + (layer_outputs[1],)

                if encoder_hidden_states is not None:
                    all_cross_attentions = all_cross_attentions + (layer_outputs[2],)

        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        next_cache = next_decoder_cache if use_cache else None
        if not return_dict:
            return tuple(
                v
                for v in [hidden_states, next_cache, all_hidden_states, all_self_attentions, all_cross_attentions]
                if v is not None
            )

        return BaseModelOutputWithPastAndCrossAttentions(
            last_hidden_state=hidden_states,
            past_key_values=next_cache,
            hidden_states=all_hidden_states,
            attentions=all_self_attentions,
            cross_attentions=all_cross_attentions,
        )


class SpeechT5DecoderWithSpeechPrenet(SpeechT5PreTrainedModel):
    """
    Wrapper around SpeechT5Decoder that applies SpeechT5SpeechDecoderPrenet to convert log-mel filterbanks to hidden
    features.
    """

    def __init__(self, config: SpeechT5Config):
        super().__init__(config)
        self.prenet = SpeechT5SpeechDecoderPrenet(config)
        self.wrapped_decoder = SpeechT5Decoder(config)

        # Initialize weights and apply final processing
        self.post_init()

    def forward(
        self,
        input_values: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        encoder_hidden_states: Optional[torch.FloatTensor] = None,
        encoder_attention_mask: Optional[torch.LongTensor] = None,
        speaker_embeddings: Optional[torch.Tensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        past_key_values: Optional[List[torch.FloatTensor]] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutputWithPastAndCrossAttentions]:
        decoder_hidden_states = self.prenet(input_values, speaker_embeddings)

        outputs = self.wrapped_decoder(
            hidden_states=decoder_hidden_states,
            attention_mask=attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            head_mask=head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            past_key_values=past_key_values,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        return outputs


class SpeechT5DecoderWithTextPrenet(SpeechT5PreTrainedModel):
    """
    Wrapper around SpeechT5Decoder that applies SpeechT5TextDecoderPrenet to convert input tokens to hidden features.
    """

    def __init__(self, config: SpeechT5Config):
        super().__init__(config)
        self.prenet = SpeechT5TextDecoderPrenet(config)
        self.wrapped_decoder = SpeechT5Decoder(config)

        # Initialize weights and apply final processing
        self.post_init()

    def get_input_embeddings(self):
        return self.prenet.get_input_embeddings()

    def set_input_embeddings(self, value):
        self.prenet.set_input_embeddings(value)

    def forward(
        self,
        input_values: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        encoder_hidden_states: Optional[torch.FloatTensor] = None,
        encoder_attention_mask: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        past_key_values: Optional[List[torch.FloatTensor]] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutputWithPastAndCrossAttentions]:
        decoder_hidden_states, attention_mask = self.prenet(input_values, attention_mask, past_key_values)

        outputs = self.wrapped_decoder(
            hidden_states=decoder_hidden_states,
            attention_mask=attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            head_mask=head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            past_key_values=past_key_values,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        return outputs


class SpeechT5DecoderWithoutPrenet(SpeechT5PreTrainedModel):
    """
    This wrapper class is a helper class to correctly load pretrained checkpoints when used in combination with
        # convert into correct format for padding
        if is_target:
            features = [self._extract_mel_features(waveform) for waveform in speech]
            encoded_inputs = BatchFeature({"input_values": features})
            self.feature_size = self.num_mel_bins
        else:
            encoded_inputs = BatchFeature({"input_values": speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask,
            **kwargs,
        )

        self.feature_size = feature_size_hack

        # convert input values to correct format
        input_values = padded_inputs["input_values"]
        if not isinstance(input_values[0], np.ndarray):
            padded_inputs["input_values"] = [np.asarray(array, dtype=np.float32) for array in input_values]
        elif (
            not isinstance(input_values, np.ndarray)
            and isinstance(input_values[0], np.ndarray)
            and input_values[0].dtype is np.dtype(np.float64)
        ):
            padded_inputs["input_values"] = [array.astype(np.float32) for array in input_values]
        elif isinstance(input_values, np.ndarray) and input_values.dtype is np.dtype(np.float64):
            padded_inputs["input_values"] = input_values.astype(np.float32)

        # convert attention_mask to correct format
        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        # zero-mean and unit-variance normalization
        if not is_target and self.do_normalize:
            attention_mask = (
                attention_mask
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                else None
            )
            padded_inputs["input_values"] = self.zero_mean_unit_var_norm(
                padded_inputs["input_values"], attention_mask=attention_mask, padding_value=self.padding_value
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs

    def to_dict(self) -> Dict[str, Any]:
        output = super().to_dict()

        # Don't serialize these as they are derived from the other properties.
        names = ["window", "mel_filters", "sample_size", "sample_stride", "n_fft", "n_freqs"]
        for name in names:
            if name in output:
                del output[name]

        return output

~~~

**Solver note**

~~~
The mask passes through unchanged while labels get thinned in both TTS and speech-to-speech, following the guided-attention loss's `[:, rf - 1 :: rf]` convention. I'm writing the tests next.


~~~

#### 6. bash

~~~
cd /testbed; t=tests/models/speecht5/test_modeling_speecht5.py; sed -n 865,923p $t; echo ------; sed -n 1302,1368p $t; sed -n 1391,1407p $t; sed -n 1433,1450p $t; sed -n 1930,1975p src/transformers/models/speecht5/modeling_speecht5.py; sed -n 2020,2032p src/transformers/models/speecht5/modeling_speecht5.py
~~~

**Result 6**

~~~
exit code 0, 0.4s
        )

    def create_and_check_model_forward(self, config, inputs_dict):
        model = SpeechT5ForTextToSpeech(config=config).to(torch_device).eval()

        input_ids = inputs_dict["input_ids"]
        attention_mask = inputs_dict["attention_mask"]
        decoder_input_values = inputs_dict["decoder_input_values"]

        result = model(input_ids, attention_mask=attention_mask, decoder_input_values=decoder_input_values)
        self.parent.assertEqual(
            result.spectrogram.shape,
            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
        )


@require_torch
class SpeechT5ForTextToSpeechTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (SpeechT5ForTextToSpeech,) if is_torch_available() else ()
    all_generative_model_classes = (SpeechT5ForTextToSpeech,) if is_torch_available() else ()
    is_encoder_decoder = True
    test_pruning = False
    test_headmasking = False

    input_name = "input_ids"

    def setUp(self):
        self.model_tester = SpeechT5ForTextToSpeechTester(self)
        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_save_load_strict(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs()
        for model_class in self.all_model_classes:
            model = model_class(config)

            with tempfile.TemporaryDirectory() as tmpdirname:
                model.save_pretrained(tmpdirname)
                model2, info = model_class.from_pretrained(tmpdirname, output_loading_info=True)
            self.assertEqual(info["missing_keys"], [])

    def test_model_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model_forward(*config_and_inputs)

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_decoder_model_past_with_large_inputs(self):
        pass

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_determinism(self):
        pass

    @unittest.skip("skipped because there is always dropout in SpeechT5SpeechDecoderPrenet")
    def test_batching_equivalence(self):
        pass

------
class SpeechT5ForSpeechToSpeechTester:
    def __init__(
        self,
        parent,
        batch_size=13,
        encoder_seq_length=1024,  # speech is longer
        decoder_seq_length=1024,
        is_training=False,
        hidden_size=24,
        num_hidden_layers=2,
        num_attention_heads=2,
        intermediate_size=4,
        conv_dim=(32, 32, 32),
        conv_stride=(4, 4, 4),
        conv_kernel=(8, 8, 8),
        conv_bias=False,
        num_conv_pos_embeddings=16,
        num_conv_pos_embedding_groups=2,
        vocab_size=81,
        num_mel_bins=20,
        reduction_factor=2,
        speech_decoder_postnet_layers=2,
        speech_decoder_postnet_units=32,
        speech_decoder_prenet_units=32,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.encoder_seq_length = encoder_seq_length
        self.decoder_seq_length = decoder_seq_length
        self.is_training = is_training
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.intermediate_size = intermediate_size
        self.conv_dim = conv_dim
        self.conv_stride = conv_stride
        self.conv_kernel = conv_kernel
        self.conv_bias = conv_bias
        self.num_conv_pos_embeddings = num_conv_pos_embeddings
        self.num_conv_pos_embedding_groups = num_conv_pos_embedding_groups
        self.vocab_size = vocab_size
        self.num_mel_bins = num_mel_bins
        self.reduction_factor = reduction_factor
        self.speech_decoder_postnet_layers = speech_decoder_postnet_layers
        self.speech_decoder_postnet_units = speech_decoder_postnet_units
        self.speech_decoder_prenet_units = speech_decoder_prenet_units

    def prepare_config_and_inputs(self):
        input_values = floats_tensor([self.batch_size, self.encoder_seq_length], scale=1.0)
        attention_mask = random_attention_mask([self.batch_size, self.encoder_seq_length])

        decoder_input_values = floats_tensor([self.batch_size, self.decoder_seq_length, self.num_mel_bins], scale=1.0)
        decoder_attention_mask = random_attention_mask([self.batch_size, self.decoder_seq_length])

        config = self.get_config()
        inputs_dict = prepare_inputs_dict(
            config,
            input_values=input_values,
            decoder_input_values=decoder_input_values,
            attention_mask=attention_mask,
            decoder_attention_mask=decoder_attention_mask,
        )
        return config, inputs_dict

    def prepare_config_and_inputs_for_common(self):
        config, inputs_dict = self.prepare_config_and_inputs()
        return config, inputs_dict
        )

    def create_and_check_model_forward(self, config, inputs_dict):
        model = SpeechT5ForSpeechToSpeech(config=config).to(torch_device).eval()

        input_values = inputs_dict["input_values"]
        attention_mask = inputs_dict["attention_mask"]
        decoder_input_values = inputs_dict["decoder_input_values"]

        result = model(input_values, attention_mask=attention_mask, decoder_input_values=decoder_input_values)
        self.parent.assertEqual(
            result.spectrogram.shape,
            (self.batch_size, self.decoder_seq_length * self.reduction_factor, self.num_mel_bins),
        )


@require_torch
            self.assertEqual(info["missing_keys"], [])

    def test_model_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model_forward(*config_and_inputs)

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_decoder_model_past_with_large_inputs(self):
        pass

    # skipped because there is always dropout in SpeechT5SpeechDecoderPrenet
    def test_determinism(self):
        pass

    @unittest.skip("skipped because there is always dropout in SpeechT5SpeechDecoderPrenet")
    def test_batching_equivalence(self):
        pass

        outputs_before_postnet = outputs_before_postnet.masked_select(padding_mask)
        outputs_after_postnet = outputs_after_postnet.masked_select(padding_mask)

        # spectrogram loss
        l1_loss = self.l1_criterion(outputs_after_postnet, labels) + self.l1_criterion(outputs_before_postnet, labels)

        # construct stop labels from the padding mask
        masks = padding_mask[:, :, 0]
        stop_labels = torch.cat([~masks * 1.0, torch.ones(masks.size(0), 1).to(masks.device)], dim=1)
        stop_labels = stop_labels[:, 1:].masked_select(masks)
        logits = logits.masked_select(masks)

        # stop token loss
        bce_loss = self.bce_criterion(logits, stop_labels)

        # combined loss
        loss = l1_loss + bce_loss

        # guided attention loss
        if self.use_guided_attention_loss:
            attn = torch.cat([x[:, : self.guided_attention_loss_num_heads] for x in cross_attentions], dim=1)
            input_masks = attention_mask == 1
            output_masks = padding_mask[:, :, 0]
            if self.reduction_factor > 1:
                output_masks = output_masks[:, self.reduction_factor - 1 :: self.reduction_factor]
            attn_loss = self.attn_criterion(attn, input_masks, output_masks)
            loss += attn_loss

        return loss


SPEECHT5_BASE_START_DOCSTRING = r"""
    This model inherits from [`PreTrainedModel`]. Check the superclass documentation for the generic methods the
    library implements for all its model (such as downloading or saving, resizing the input embeddings, pruning heads
    etc.)

    This model is also a PyTorch [torch.nn.Module](https://pytorch.org/docs/stable/nn.html#torch.nn.Module) subclass.
    Use it as a regular PyTorch Module and refer to the PyTorch documentation for all matter related to general usage
    and behavior.

    Parameters:
        config ([`SpeechT5Config`]):
            Model configuration class with all the parameters of the model. Initializing with a config file does not
            load the weights associated with the model, only the configuration. Check out the
            [`~PreTrainedModel.from_pretrained`] method to load the model weights.
        encoder ([`SpeechT5EncoderWithSpeechPrenet`] or [`SpeechT5EncoderWithTextPrenet`] or `None`):

            </Tip>

        decoder_attention_mask (`torch.LongTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
            Default behavior: generate a tensor that ignores pad tokens in `decoder_input_values`. Causal mask will
            also be used by default.

            If you want to change padding behavior, you should read [`SpeechT5Decoder._prepare_decoder_attention_mask`]
            and modify to your needs. See diagram 1 in [the paper](https://arxiv.org/abs/1910.13461) for more
            information on the default strategy.

        head_mask (`torch.FloatTensor` of shape `(encoder_layers, encoder_attention_heads)`, *optional*):
            Mask to nullify selected heads of the attention modules in the encoder. Mask values selected in `[0, 1]`:

~~~

#### 7. edit

~~~
{
 "path": "tests/models/speecht5/test_modeling_speecht5.py",
 "old": "        \"cross_attn_head_mask\": cross_attn_head_mask,\n    }\n\n",
 "new": "        \"cross_attn_head_mask\": cross_attn_head_mask,\n    }\n\n\ndef check_forward_with_labels(parent, model_class):\n    \"\"\"Checks that `decoder_attention_mask` follows the decoder inputs that are created from `labels`.\"\"\"\n    tester = parent.model_tester\n    # number of valid label frames per example, the second one is not a multiple of the reduction factors\n    lengths = [12, 5]\n    seq_length = 12\n\n    for reduction_factor in [1, 2, 3]:\n        config, inputs_dict = tester.prepare_config_and_inputs()\n        config.reduction_factor = reduction_factor\n        model = model_class(config).to(torch_device).eval()\n\n        encoder_inputs = inputs_dict[model.main_input_name][:2]\n        labels = floats_tensor([2, seq_length, config.num_mel_bins], scale=1.0)\n        mask = torch.zeros((2, seq_length), dtype=torch.long, device=torch_device)\n        for i, length in enumerate(lengths):\n            mask[i, :length] = 1\n        labels = labels.masked_fill(mask.unsqueeze(-1) == 0, -100.0)\n        kwargs = {\"attention_mask\": torch.ones_like(encoder_inputs, dtype=torch.long), \"output_attentions\": True}\n\n        def check(expected_lengths, expected_output_length, **inputs):\n            for return_dict in [True, False]:\n                with torch.no_grad():\n                    result = model(encoder_inputs, return_dict=return_dict, **kwargs, **inputs)\n                if not return_dict:\n                    has_loss = result[0].dim() == 0\n                    parent.assertEqual(\n                        result[1 if has_loss else 0].shape, (2, expected_output_length, config.num_mel_bins)\n                    )\n                    continue\n                parent.assertEqual(result.spectrogram.shape, (2, expected_output_length, config.num_mel_bins))\n                for attentions in result.decoder_attentions:\n                    # a decoder position is attended to by at least one query only if it is not masked\n                    attended = (attentions > 0).any(dim=1).any(dim=1)\n                    parent.assertEqual(attended.sum(-1).tolist(), expected_lengths)\n\n        reduced_length = seq_length // reduction_factor\n        reduced_lengths = [length // reduction_factor for length in lengths]\n\n        # the mask has the length of the labels\n        check(reduced_lengths, seq_length, labels=labels, decoder_attention_mask=mask)\n        check(reduced_lengths, seq_length, labels=labels, decoder_attention_mask=mask.bool())\n        # no mask\n        check([reduced_length] * 2, seq_length, labels=labels)\n\n        # explicit decoder inputs are not reduced, so neither is their mask\n        decoder_input_values = floats_tensor([2, reduced_length, config.num_mel_bins], scale=1.0)\n        decoder_mask = torch.ones((2, reduced_length), dtype=torch.long, device=torch_device)\n        decoder_mask[1, 2:] = 0\n        decoder_inputs = {\"decoder_input_values\": decoder_input_values, \"decoder_attention_mask\": decoder_mask}\n        check([reduced_length, 2], seq_length, **decoder_inputs)\n        check([reduced_length, 2], seq_length, labels=labels, **decoder_inputs)\n\n"
}
~~~

**Result 7**

~~~
Edited tests/models/speecht5/test_modeling_speecht5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/models/speecht5/test_modeling_speecht5.py",
 "old": "        self.model_tester = SpeechT5ForTextToSpeechTester(self)\n        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)\n",
 "new": "        self.model_tester = SpeechT5ForTextToSpeechTester(self)\n        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)\n\n    def test_model_forward_with_labels(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs()\n        model = SpeechT5ForTextToSpeech(config=config).to(torch_device).eval()\n\n        labels = inputs_dict[\"decoder_input_values\"]\n        result = model(\n            inputs_dict[\"input_ids\"],\n            attention_mask=inputs_dict[\"attention_mask\"],\n            labels=labels,\n            decoder_attention_mask=inputs_dict[\"decoder_attention_mask\"],\n        )\n        self.assertEqual(result.spectrogram.shape, labels.shape)\n        self.assertIsNotNone(result.loss)\n\n    def test_decoder_attention_mask_with_labels(self):\n        check_forward_with_labels(self, SpeechT5ForTextToSpeech)\n"
}
~~~

**Result 8**

~~~
Edited tests/models/speecht5/test_modeling_speecht5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/models/speecht5/test_modeling_speecht5.py",
 "old": "        self.model_tester = SpeechT5ForSpeechToSpeechTester(self)\n        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)\n",
 "new": "        self.model_tester = SpeechT5ForSpeechToSpeechTester(self)\n        self.config_tester = ConfigTester(self, config_class=SpeechT5Config, hidden_size=37)\n\n    def test_model_forward_with_labels(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs()\n        model = SpeechT5ForSpeechToSpeech(config=config).to(torch_device).eval()\n\n        labels = inputs_dict[\"decoder_input_values\"]\n        result = model(\n            inputs_dict[\"input_values\"],\n            attention_mask=inputs_dict[\"attention_mask\"],\n            labels=labels,\n            decoder_attention_mask=inputs_dict[\"decoder_attention_mask\"],\n        )\n        self.assertEqual(result.spectrogram.shape, labels.shape)\n\n    def test_decoder_attention_mask_with_labels(self):\n        check_forward_with_labels(self, SpeechT5ForSpeechToSpeech)\n"
}
~~~

**Result 9**

~~~
Edited tests/models/speecht5/test_modeling_speecht5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; python -m pytest tests/models/speecht5/test_modeling_speecht5.py -q -k "with_labels" 2>&1 | tail -40
~~~

**Result 10**

~~~
exit code 0, 24.0s
                device=attention_mask_2d.device,
                past_key_values_length=past_key_values_length,
                sliding_window=self.sliding_window,
            )
        elif self.sliding_window is not None:
            raise NotImplementedError("Sliding window is currently only implemented for causal masking")

        # [bsz, seq_len] -> [bsz, 1, tgt_seq_len, src_seq_len]
        expanded_attn_mask = self._expand_mask(attention_mask_2d, dtype, tgt_len=input_shape[-1]).to(
            attention_mask_2d.device
        )

        if causal_4d_mask is not None:
>           expanded_attn_mask = causal_4d_mask.masked_fill(expanded_attn_mask.bool(), torch.finfo(dtype).min)
E           RuntimeError: The size of tensor a (1024) must match the size of tensor b (512) at non-singleton dimension 3

src/transformers/modeling_attn_mask_utils.py:137: RuntimeError
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

src/transformers/deepspeed.py:24
  /testbed/src/transformers/deepspeed.py:24: FutureWarning: transformers.deepspeed module is deprecated and will be removed in a future version. Please import deepspeed modules directly from transformers.integrations
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechTest::test_decoder_attention_mask_with_labels
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechTest::test_model_forward_with_labels
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForSpeechToSpeechTest::test_decoder_attention_mask_with_labels
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForSpeechToSpeechTest::test_model_forward_with_labels
4 failed, 467 deselected, 4 warnings in 7.81s

~~~

**Assistant**

~~~
All four tests fail with the shape mismatch from the issue. Now the fix.
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/models/speecht5/modeling_speecht5.py",
 "old": "def shift_spectrograms_right(input_values: torch.Tensor, reduction_factor: int = 1):\n    \"\"\"\n    Shift input spectrograms one timestep to the right. Also applies the reduction factor to the sequence length.\n    \"\"\"\n    # thin out frames for reduction factor\n    if reduction_factor > 1:\n        input_values = input_values[:, reduction_factor - 1 :: reduction_factor]\n",
 "new": "def shift_spectrograms_right(\n    input_values: torch.Tensor, reduction_factor: int = 1, attention_mask: Optional[torch.Tensor] = None\n):\n    \"\"\"\n    Shift input spectrograms one timestep to the right. Also applies the reduction factor to the sequence length of\n    both the spectrograms and, if given, the corresponding attention mask.\n    \"\"\"\n    # thin out frames for reduction factor\n    if reduction_factor > 1:\n        input_values = input_values[:, reduction_factor - 1 :: reduction_factor]\n        if attention_mask is not None:\n            # the mask is not shifted: a decoder position is valid if the frames it has to predict are valid\n            attention_mask = attention_mask[:, reduction_factor - 1 :: reduction_factor]\n"
}
~~~

**Result 11**

~~~
Edited src/transformers/models/speecht5/modeling_speecht5.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/models/speecht5/modeling_speecht5.py",
 "old": "    shifted_input_values.masked_fill_(shifted_input_values == -100.0, 0.0)\n\n    return shifted_input_values\n",
 "new": "    shifted_input_values.masked_fill_(shifted_input_values == -100.0, 0.0)\n\n    return shifted_input_values, attention_mask\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/models/speecht5/modeling_speecht5.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/models/speecht5/modeling_speecht5.py",
 "old": "                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)\n",
 "new": "                decoder_input_values, decoder_attention_mask = shift_spectrograms_right(\n                    labels, self.config.reduction_factor, decoder_attention_mask\n                )\n",
 "replace_all": true
}
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/speecht5 -q 2>&1 | tail -15; ruff check src/transformers/models/speecht5 tests/models/speecht5; ruff format --check src/transformers/models/speecht5 tests/models/speecht5; python utils/check_copies.py 2>&1 | tail -3; git diff src",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
Edited src/transformers/models/speecht5/modeling_speecht5.py (2 replacement(s)).
~~~

**Result 14**

~~~
exit code 0, 378.9s
  /testbed/src/transformers/tokenization_utils_base.py:4012: UserWarning: `as_target_tokenizer` is deprecated and will be removed in v5 of Transformers. You can tokenize your labels by using the argument `text_target` of the regular `__call__` method (either in the same call as your input texts if you use the same keyword arguments, or in a separate call.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration
FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration_target
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ModelTest::test_pipeline_automatic_speech_recognition
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ModelTest::test_pipeline_feature_extraction
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_batch_generation
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_generation
FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_one_to_many_generation
FAILED tests/models/speecht5/test_tokenization_speecht5.py::SpeechT5TokenizerTest::test_clean_up_tokenization_spaces
FAILED tests/models/speecht5/test_tokenization_speecht5.py::SpeechT5TokenizerTest::test_encode_decode
9 failed, 395 passed, 203 skipped, 7 warnings in 43.54s
All checks passed!
14 files already formatted
diff --git a/src/transformers/models/speecht5/modeling_speecht5.py b/src/transformers/models/speecht5/modeling_speecht5.py
index a5e228b6a..d7b56cc99 100644
--- a/src/transformers/models/speecht5/modeling_speecht5.py
+++ b/src/transformers/models/speecht5/modeling_speecht5.py
@@ -64,13 +64,19 @@ def shift_tokens_right(input_ids: torch.Tensor, pad_token_id: int, decoder_start
     return shifted_input_ids


-def shift_spectrograms_right(input_values: torch.Tensor, reduction_factor: int = 1):
+def shift_spectrograms_right(
+    input_values: torch.Tensor, reduction_factor: int = 1, attention_mask: Optional[torch.Tensor] = None
+):
     """
-    Shift input spectrograms one timestep to the right. Also applies the reduction factor to the sequence length.
+    Shift input spectrograms one timestep to the right. Also applies the reduction factor to the sequence length of
+    both the spectrograms and, if given, the corresponding attention mask.
     """
     # thin out frames for reduction factor
     if reduction_factor > 1:
         input_values = input_values[:, reduction_factor - 1 :: reduction_factor]
+        if attention_mask is not None:
+            # the mask is not shifted: a decoder position is valid if the frames it has to predict are valid
+            attention_mask = attention_mask[:, reduction_factor - 1 :: reduction_factor]

     shifted_input_values = input_values.new_zeros(input_values.shape)
     shifted_input_values[:, 1:] = input_values[:, :-1].clone()
@@ -78,7 +84,7 @@ def shift_spectrograms_right(input_values: torch.Tensor, reduction_factor: int =
     # replace possible -100 values in labels by zeros
     shifted_input_values.masked_fill_(shifted_input_values == -100.0, 0.0)

-    return shifted_input_values
+    return shifted_input_values, attention_mask


 # Copied from transformers.models.wav2vec2.modeling_wav2vec2._compute_mask_indices
@@ -2699,7 +2705,9 @@ class SpeechT5ForTextToSpeech(SpeechT5PreTrainedModel):

         if labels is not None:
             if decoder_input_values is None:
-                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)
+                decoder_input_values, decoder_attention_mask = shift_spectrograms_right(
+                    labels, self.config.reduction_factor, decoder_attention_mask
+                )
             if self.config.use_guided_attention_loss:
                 output_attentions = True

@@ -3044,7 +3052,9 @@ class SpeechT5ForSpeechToSpeech(SpeechT5PreTrainedModel):

         if labels is not None:
             if decoder_input_values is None:
-                decoder_input_values = shift_spectrograms_right(labels, self.config.reduction_factor)
+                decoder_input_values, decoder_attention_mask = shift_spectrograms_right(
+                    labels, self.config.reduction_factor, decoder_attention_mask
+                )

         outputs = self.speecht5(
             input_values=input_values,

~~~

**Assistant**

~~~
Our tests pass. I'll check that the nine remaining failures come from the missing network rather than from this change.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; HF_HUB_OFFLINE=1 python -m pytest tests/models/speecht5 -q -k \"test_integration or test_pipeline_automatic or test_pipeline_feature or IntegrationTests or test_clean_up_tok or test_encode_decode\" 2>&1 | grep -E \"^E  +[A-Za-z_.]+(Error|Exception|NotFound)|^(FAILED|ERROR)|passed|failed\" | cut -c1-230 | sort | uniq -c",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 20.5s
      4                 Will be passed along to the Tokenizer `__init__` method.
      4                 Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
      3                 raise ValueError("Force download failed due to the above error.") from head_call_error
      3         """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
      6         #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
      1 9 failed, 1 passed, 4 skipped, 593 deselected, 4 warnings in 7.61s
      3 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to Fal
      1 E           OSError: Can't load tokenizer for 'google-bert/bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-SpeechT5ForSpeechToText'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-SpeechT5Model'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Othe
      1 E           OSError: Can't load tokenizer for 'microsoft/speecht5_tts'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'micro
      3 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like microsoft/speecht5_tts is not the path to a directory containing a file named config.js
      1 FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration
      1 FAILED tests/models/speecht5/test_feature_extraction_speecht5.py::SpeechT5FeatureExtractionTest::test_integration_target
      1 FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_batch_generation
      1 FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_generation
      1 FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ForTextToSpeechIntegrationTests::test_one_to_many_generation
      1 FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ModelTest::test_pipeline_automatic_speech_recognition
      1 FAILED tests/models/speecht5/test_modeling_speecht5.py::SpeechT5ModelTest::test_pipeline_feature_extraction
      1 FAILED tests/models/speecht5/test_tokenization_speecht5.py::SpeechT5TokenizerTest::test_clean_up_tokenization_spaces
      1 FAILED tests/models/speecht5/test_tokenization_speecht5.py::SpeechT5TokenizerTest::test_encode_decode

~~~

**Assistant**

~~~
The shape mismatch is fixed: you can now pass a `decoder_attention_mask` as long as your `labels` with any `reduction_factor`. My new tests pass. Nine tests in the SpeechT5 folder still fail, all because they download files from the Hugging Face Hub and there is no network here. That includes the pretrained-checkpoint generation tests, so those haven't been checked.

**Cause:** when the decoder inputs are built from `labels`, only every `reduction_factor`-th frame is kept, but the mask stayed at full length.

**Fix (in `modeling_speecht5.py`):**
- `shift_spectrograms_right` now also takes the attention mask, thins it the same way as the frames, and returns both.
- `SpeechT5ForTextToSpeech` and `SpeechT5ForSpeechToSpeech` both use the new mask; the second had the same bug.

**The mask is thinned, not shifted:** the issue suggests applying all the same changes to the mask. I left out the shift by one because each mask position should say whether the frames being *predicted* there are real. The guided-attention loss already treats its mask this way.

**Tests:** I added tests for both models that failed with the issue's error before the fix. They cover reduction factors 1, 2 and 3, padded labels whose length isn't a multiple of the factor, and calls with no mask. They also confirm that a mask passed alongside your own `decoder_input_values` is left alone.

**Behaviour changes to know about:**
- Anyone who worked around the bug by passing an already shortened mask together with `labels` should now pass the full-length one.
- `shift_spectrograms_right` now returns two values instead of one. Nothing else in `src` or `tests` uses it, but outside code that imports it would need updating.
~~~

Session completed.
