# huggingface__transformers-28563

Local evaluation result: resolved.

Submitted patch SHA-256: `50c3bee027a4fed0a2ef5cdfe6780ae01408d8857ca68798fdd0570942bce19a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "use_weighted_layer_sum" src --include=*.py | grep -v "configuration_\|convert" ; grep -n "class WhisperForAudioClassification" -A150 src/transformers/models/whisper/modeling_whisper.py
~~~

**Result 1**

~~~
exit code 0, 0.7s
2c1eebc12 Fix SDPA tests (#28552)
d6ffe74df Add qwen2 (#28436)
d93ef7d75 Fixes default value of `softmax_scale` in `PhiFlashAttention2`. (#28537)
 M setup.py
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1764:            if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1811:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1821:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2032:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2093:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2103:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2154:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2213:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2223:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2311:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2392:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2402:        if self.config.use_weighted_layer_sum:
src/transformers/models/whisper/modeling_whisper.py:2888:        if config.use_weighted_layer_sum:
src/transformers/models/whisper/modeling_whisper.py:2971:        if self.config.use_weighted_layer_sum:
src/transformers/models/whisper/modeling_flax_whisper.py:1548:        if self.config.use_weighted_layer_sum:
src/transformers/models/whisper/modeling_flax_whisper.py:1575:        if self.config.use_weighted_layer_sum:
src/transformers/models/sew/modeling_sew.py:1127:        if config.use_weighted_layer_sum:
src/transformers/models/sew/modeling_sew.py:1188:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/sew/modeling_sew.py:1198:        if self.config.use_weighted_layer_sum:
src/transformers/models/unispeech/modeling_unispeech.py:1535:        if config.use_weighted_layer_sum:
src/transformers/models/unispeech/modeling_unispeech.py:1598:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/unispeech/modeling_unispeech.py:1608:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1718:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1767:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1777:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1829:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1878:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1888:        if self.config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1978:        if config.use_weighted_layer_sum:
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:2050:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:2060:        if self.config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1420:        if config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1483:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wavlm/modeling_wavlm.py:1493:        if self.config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1545:        if config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1604:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wavlm/modeling_wavlm.py:1614:        if self.config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1705:        if config.use_weighted_layer_sum:
src/transformers/models/wavlm/modeling_wavlm.py:1786:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/wavlm/modeling_wavlm.py:1796:        if self.config.use_weighted_layer_sum:
src/transformers/models/sew_d/modeling_sew_d.py:1659:        if config.use_weighted_layer_sum:
src/transformers/models/sew_d/modeling_sew_d.py:1720:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/sew_d/modeling_sew_d.py:1730:        if self.config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1542:        if config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1605:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1615:        if self.config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1667:        if config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1726:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1736:        if self.config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1827:        if config.use_weighted_layer_sum:
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1908:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1918:        if self.config.use_weighted_layer_sum:
src/transformers/models/hubert/modeling_hubert.py:1286:        if config.use_weighted_layer_sum:
src/transformers/models/hubert/modeling_hubert.py:1347:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/hubert/modeling_hubert.py:1357:        if self.config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1091:        if config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1151:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/data2vec/modeling_data2vec_audio.py:1161:        if self.config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1213:        if config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1272:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/data2vec/modeling_data2vec_audio.py:1282:        if self.config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1372:        if config.use_weighted_layer_sum:
src/transformers/models/data2vec/modeling_data2vec_audio.py:1453:        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
src/transformers/models/data2vec/modeling_data2vec_audio.py:1463:        if self.config.use_weighted_layer_sum:
2882:class WhisperForAudioClassification(WhisperPreTrainedModel):
2883-    def __init__(self, config):
2884-        super().__init__(config)
2885-
2886-        self.encoder = WhisperEncoder(config)
2887-        num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings
2888-        if config.use_weighted_layer_sum:
2889-            self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)
2890-        self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)
2891-        self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)
2892-
2893-        # Initialize weights and apply final processing
2894-        self.post_init()
2895-
2896-    def freeze_encoder(self):
2897-        """
2898-        Calling this function will disable the gradient computation for the Whisper encoder so that its parameters will
2899-        not be updated during training. Only the projection layers and classification head will be updated.
2900-        """
2901-        self.encoder._freeze_parameters()
2902-
2903-    def get_input_embeddings(self) -> nn.Module:
2904-        return self.encoder.get_input_embeddings()
2905-
2906-    def set_input_embeddings(self, value: nn.Module):
2907-        self.encoder.set_input_embeddings(value)
2908-
2909-    @add_start_docstrings_to_model_forward(WHISPER_ENCODER_INPUTS_DOCSTRING)
2910-    @replace_return_docstrings(output_type=SequenceClassifierOutput, config_class=_CONFIG_FOR_DOC)
2911-    def forward(
2912-        self,
2913-        input_features: Optional[torch.LongTensor] = None,
2914-        head_mask: Optional[torch.Tensor] = None,
2915-        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
2916-        labels: Optional[torch.LongTensor] = None,
2917-        output_attentions: Optional[bool] = None,
2918-        output_hidden_states: Optional[bool] = None,
2919-        return_dict: Optional[bool] = None,
2920-    ) -> Union[Tuple[torch.Tensor], SequenceClassifierOutput]:
2921-        r"""
2922-        labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):
2923-            Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,
2924-            config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If
2925-            `config.num_labels > 1` a classification loss is computed (Cross-Entropy).
2926-
2927-        Returns:
2928-
2929-        Example:
2930-
2931-        ```python
2932-        >>> import torch
2933-        >>> from transformers import AutoFeatureExtractor, WhisperForAudioClassification
2934-        >>> from datasets import load_dataset
2935-
2936-        >>> feature_extractor = AutoFeatureExtractor.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")
2937-        >>> model = WhisperForAudioClassification.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")
2938-
2939-        >>> ds = load_dataset("google/fleurs", "all", split="validation", streaming=True)
2940-        >>> sample = next(iter(ds))
2941-
2942-        >>> inputs = feature_extractor(
2943-        ...     sample["audio"]["array"], sampling_rate=sample["audio"]["sampling_rate"], return_tensors="pt"
2944-        ... )
2945-        >>> input_features = inputs.input_features
2946-
2947-        >>> with torch.no_grad():
2948-        ...     logits = model(input_features).logits
2949-
2950-        >>> predicted_class_ids = torch.argmax(logits).item()
2951-        >>> predicted_label = model.config.id2label[predicted_class_ids]
2952-        >>> predicted_label
2953-        'Afrikaans'
2954-        ```"""
2955-
2956-        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
2957-        output_hidden_states = (
2958-            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
2959-        )
2960-        return_dict = return_dict if return_dict is not None else self.config.use_return_dict
2961-
2962-        if encoder_outputs is None:
2963-            encoder_outputs = self.encoder(
2964-                input_features,
2965-                head_mask=head_mask,
2966-                output_attentions=output_attentions,
2967-                output_hidden_states=output_hidden_states,
2968-                return_dict=return_dict,
2969-            )
2970-
2971-        if self.config.use_weighted_layer_sum:
2972-            hidden_states = torch.stack(encoder_outputs, dim=1)
2973-            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
2974-            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
2975-        else:
2976-            hidden_states = encoder_outputs[0]
2977-
2978-        hidden_states = self.projector(hidden_states)
2979-        pooled_output = hidden_states.mean(dim=1)
2980-
2981-        logits = self.classifier(pooled_output)
2982-
2983-        loss = None
2984-
2985-        if labels is not None:
2986-            loss_fct = CrossEntropyLoss()
2987-            # move labels to correct device to enable PP
2988-            labels = labels.to(logits.device)
2989-            loss = loss_fct(logits.view(-1, self.config.num_labels), labels.view(-1))
2990-
2991-        if not return_dict:
2992-            output = (logits,) + encoder_outputs[1:]
2993-            return ((loss,) + output) if loss is not None else output
2994-
2995-        return SequenceClassifierOutput(
2996-            loss=loss,
2997-            logits=logits,
2998-            hidden_states=encoder_outputs.hidden_states,
2999-            attentions=encoder_outputs.attentions,
3000-        )

~~~

#### 2. bash

~~~
cd /testbed; grep -n "class WhisperEncoderModelTester" -A420 tests/models/whisper/test_modeling_whisper.py; grep -rn "weighted_layer_sum" tests | head -30; grep -n "_HIDDEN_STATES_START_POSITION" -r src | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
2196:class WhisperEncoderModelTester:
2197-    def __init__(
2198-        self,
2199-        parent,
2200-        batch_size=2,
2201-        seq_length=60,
2202-        is_training=True,
2203-        use_labels=True,
2204-        hidden_size=16,
2205-        num_hidden_layers=2,
2206-        num_attention_heads=4,
2207-        input_channels=1,
2208-        hidden_act="gelu",
2209-        hidden_dropout_prob=0.1,
2210-        attention_probs_dropout_prob=0.1,
2211-        max_position_embeddings=20,
2212-        max_source_positions=30,
2213-        num_mel_bins=80,
2214-        num_conv_layers=1,
2215-        suppress_tokens=None,
2216-        begin_suppress_tokens=None,
2217-        classifier_proj_size=4,
2218-        num_labels=2,
2219-        is_encoder_decoder=False,
2220-        is_decoder=False,
2221-    ):
2222-        self.parent = parent
2223-        self.batch_size = batch_size
2224-        self.seq_length = seq_length
2225-        self.is_training = is_training
2226-        self.use_labels = use_labels
2227-        self.hidden_size = hidden_size
2228-        self.num_hidden_layers = num_hidden_layers
2229-        self.num_attention_heads = num_attention_heads
2230-        self.input_channels = input_channels
2231-        self.hidden_act = hidden_act
2232-        self.hidden_dropout_prob = hidden_dropout_prob
2233-        self.attention_probs_dropout_prob = attention_probs_dropout_prob
2234-        self.num_mel_bins = num_mel_bins
2235-        self.max_position_embeddings = max_position_embeddings
2236-        self.max_source_positions = max_source_positions
2237-        self.num_conv_layers = num_conv_layers
2238-        self.suppress_tokens = suppress_tokens
2239-        self.begin_suppress_tokens = begin_suppress_tokens
2240-        self.classifier_proj_size = classifier_proj_size
2241-        self.num_labels = num_labels
2242-        self.is_encoder_decoder = is_encoder_decoder
2243-        self.is_decoder = is_decoder
2244-
2245-    def get_config(self):
2246-        return WhisperConfig(
2247-            d_model=self.hidden_size,
2248-            encoder_layers=self.num_hidden_layers,
2249-            decoder_layers=self.num_hidden_layers,
2250-            encoder_attention_heads=self.num_attention_heads,
2251-            decoder_attention_heads=self.num_attention_heads,
2252-            input_channels=self.input_channels,
2253-            dropout=self.hidden_dropout_prob,
2254-            attention_dropout=self.attention_probs_dropout_prob,
2255-            max_position_embeddings=self.max_position_embeddings,
2256-            max_source_positions=self.max_source_positions,
2257-            decoder_ffn_dim=self.hidden_size,
2258-            encoder_ffn_dim=self.hidden_size,
2259-            suppress_tokens=self.suppress_tokens,
2260-            begin_suppress_tokens=self.begin_suppress_tokens,
2261-            classifier_proj_size=self.classifier_proj_size,
2262-            num_labels=self.num_labels,
2263-            is_encoder_decoder=self.is_encoder_decoder,
2264-            is_decoder=self.is_decoder,
2265-        )
2266-
2267-    def prepare_config_and_inputs(self):
2268-        input_features = floats_tensor([self.batch_size, self.num_mel_bins, self.seq_length])
2269-
2270-        config = self.get_config()
2271-        inputs_dict = prepare_whisper_encoder_inputs_dict(
2272-            config,
2273-            input_features=input_features,
2274-        )
2275-        return config, inputs_dict
2276-
2277-    def prepare_config_and_inputs_for_common(self):
2278-        config, inputs_dict = self.prepare_config_and_inputs()
2279-        return config, inputs_dict
2280-
2281-    def get_subsampled_output_lengths(self, input_lengths):
2282-        """
2283-        Computes the output length of the convolutional layers
2284-        """
2285-
2286-        for i in range(self.num_conv_layers):
2287-            input_lengths = (input_lengths - 1) // 2 + 1
2288-
2289-        return input_lengths
2290-
2291-    @property
2292-    def encoder_seq_length(self):
2293-        return self.get_subsampled_output_lengths(self.seq_length)
2294-
2295-    def create_and_check_model_forward(self, config, inputs_dict, freeze_encoder=False):
2296-        model = WhisperForAudioClassification(config=config).to(torch_device).eval()
2297-
2298-        if freeze_encoder:
2299-            model.freeze_encoder()
2300-
2301-        input_features = inputs_dict["input_features"]
2302-
2303-        # first forward pass
2304-        last_hidden_state = model(input_features).logits
2305-
2306-        self.parent.assertTrue(last_hidden_state.shape, (13, 2))
2307-
2308-
2309-@require_torch
2310-class WhisperEncoderModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
2311-    all_model_classes = (WhisperForAudioClassification,) if is_torch_available() else ()
2312-    is_encoder_decoder = False
2313-    fx_compatible = False
2314-    test_pruning = False
2315-    test_missing_keys = False
2316-
2317-    input_name = "input_features"
2318-
2319-    def setUp(self):
2320-        self.model_tester = WhisperEncoderModelTester(self)
2321-        self.config_tester = ConfigTester(self, config_class=WhisperConfig)
2322-        self.maxDiff = 3000
2323-
2324-    def test_config(self):
2325-        self.config_tester.run_common_tests()
2326-
2327-    def test_forward_signature(self):
2328-        config, _ = self.model_tester.prepare_config_and_inputs_for_common()
2329-
2330-        for model_class in self.all_model_classes:
2331-            model = model_class(config)
2332-            signature = inspect.signature(model.forward)
2333-            # signature.parameters is an OrderedDict => so arg_names order is deterministic
2334-            arg_names = [*signature.parameters.keys()]
2335-
2336-            expected_arg_names = ["input_features", "head_mask", "encoder_outputs"]
2337-            self.assertListEqual(arg_names[: len(expected_arg_names)], expected_arg_names)
2338-
2339-    @un
...[10705 characters omitted]...
ax_outputs(fx_outputs, pt_outputs_loaded, model_class)
2558-
2559-
2560-class WhisperStandaloneDecoderModelTester:
2561-    def __init__(
2562-        self,
2563-        parent,
2564-        batch_size=2,
2565-        is_training=True,
2566-        use_labels=False,
2567-        vocab_size=200,
2568-        hidden_size=16,
2569-        num_hidden_layers=2,
2570-        num_attention_heads=4,
2571-        input_channels=1,
2572-        hidden_act="gelu",
2573-        hidden_dropout_prob=0.1,
2574-        attention_probs_dropout_prob=0.1,
2575-        max_position_embeddings=20,
2576-        max_source_positions=30,
2577-        max_target_positions=40,
2578-        bos_token_id=98,
2579-        eos_token_id=98,
2580-        pad_token_id=0,
2581-        num_mel_bins=80,
2582-        decoder_start_token_id=85,
2583-        num_conv_layers=1,
2584-        suppress_tokens=None,
2585-        begin_suppress_tokens=None,
2586-    ):
2587-        self.parent = parent
2588-        self.batch_size = batch_size
2589-        self.is_training = is_training
2590-        self.use_labels = use_labels
2591-        self.vocab_size = vocab_size
2592-        self.hidden_size = hidden_size
2593-        self.num_hidden_layers = num_hidden_layers
2594-        self.num_attention_heads = num_attention_heads
2595-        self.input_channels = input_channels
2596-        self.hidden_act = hidden_act
2597-        self.hidden_dropout_prob = hidden_dropout_prob
2598-        self.attention_probs_dropout_prob = attention_probs_dropout_prob
2599-        self.num_mel_bins = num_mel_bins
2600-        self.max_position_embeddings = max_position_embeddings
2601-        self.max_source_positions = max_source_positions
2602-        self.max_target_positions = max_target_positions
2603-        self.eos_token_id = eos_token_id
2604-        self.pad_token_id = pad_token_id
2605-        self.bos_token_id = bos_token_id
2606-        self.decoder_start_token_id = decoder_start_token_id
2607-        self.num_conv_layers = num_conv_layers
2608-        self.suppress_tokens = suppress_tokens
2609-        self.begin_suppress_tokens = begin_suppress_tokens
2610-
2611-    def prepare_config_and_inputs(self):
2612-        input_features = floats_tensor([self.batch_size, self.num_mel_bins, self.seq_length], self.vocab_size)
2613-
2614-        decoder_input_ids = torch.tensor(
2615-            self.batch_size * [[self.decoder_start_token_id, 3, 3, 7, 2]], device=torch_device
2616-        )
src/transformers/models/speecht5/modeling_speecht5.py:44:_HIDDEN_STATES_START_POSITION = 1
src/transformers/models/deprecated/mctct/modeling_mctct.py:42:_HIDDEN_STATES_START_POSITION = 1
src/transformers/models/deprecated/mctct/modeling_mctct.py:790:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:49:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1736:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1822:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py:1845:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:63:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2007:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2104:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2127:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2224:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2239:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2403:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2/modeling_wav2vec2.py:2439:            output = (logits, output_embeddings) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/sew/modeling_sew.py:38:_HIDDEN_STATES_START_POSITION = 1
src/transformers/models/sew/modeling_sew.py:1101:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/sew/modeling_sew.py:1199:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/sew/modeling_sew.py:1222:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech/modeling_unispeech.py:46:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/unispeech/modeling_unispeech.py:1510:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech/modeling_unispeech.py:1609:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/unispeech/modeling_unispeech.py:1632:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:52:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1692:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1778:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1801:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1889:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:1904:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:2061:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wav2vec2_conformer/modeling_wav2vec2_conformer.py:2097:            output = (logits, output_embeddings) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wavlm/modeling_wavlm.py:46:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/wavlm/modeling_wavlm.py:1395:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wavlm/modeling_wavlm.py:1494:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wavlm/modeling_wavlm.py:1517:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wavlm/modeling_wavlm.py:1615:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wavlm/modeling_wavlm.py:1630:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/wavlm/modeling_wavlm.py:1797:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/wavlm/modeling_wavlm.py:1833:            output = (logits, output_embeddings) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/sew_d/modeling_sew_d.py:39:_HIDDEN_STATES_START_POSITION = 1
src/transformers/models/sew_d/modeling_sew_d.py:1633:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/sew_d/modeling_sew_d.py:1731:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/sew_d/modeling_sew_d.py:1754:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:53:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1517:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1616:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1639:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1737:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1752:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1919:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/unispeech_sat/modeling_unispeech_sat.py:1955:            output = (logits, output_embeddings) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/hubert/modeling_hubert.py:42:_HIDDEN_STATES_START_POSITION = 1
src/transformers/models/hubert/modeling_hubert.py:1260:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/hubert/modeling_hubert.py:1358:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/hubert/modeling_hubert.py:1381:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/data2vec/modeling_data2vec_text.py:51:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/data2vec/modeling_data2vec_audio.py:45:_HIDDEN_STATES_START_POSITION = 2
src/transformers/models/data2vec/modeling_data2vec_audio.py:1066:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
src/transformers/models/data2vec/modeling_data2vec_audio.py:1162:            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
src/transformers/models/data2vec/modeling_data2vec_audio.py:1185:            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]

~~~

#### 3. bash

~~~
cd /testbed; sed -n 2336,2557p tests/models/whisper/test_modeling_whisper.py; sed -n 25,75p src/transformers/models/whisper/modeling_whisper.py; grep -n "^class WhisperEncoder(" -A190 src/transformers/models/whisper/modeling_whisper.py | tail -75
~~~

**Result 3**

~~~
exit code 0, 0.1s
            expected_arg_names = ["input_features", "head_mask", "encoder_outputs"]
            self.assertListEqual(arg_names[: len(expected_arg_names)], expected_arg_names)

    @unittest.skip(reason="Some undefined behavior encountered with tiny versions of this model. Skip for now.")
    def test_cpu_offload(self):
        pass

    @unittest.skip(reason="Some undefined behavior encountered with tiny versions of this model. Skip for now.")
    def test_disk_offload_bin(self):
        pass

    @unittest.skip(reason="Some undefined behavior encountered with tiny versions of this model. Skip for now.")
    def test_disk_offload_safetensors(self):
        pass

    @unittest.skip(reason="Some undefined behavior encountered with tiny versions of this model. Skip for now.")
    def test_model_parallelism(self):
        pass

    # input embeds is meaningless for an encoder-only acoustic model
    def test_inputs_embeds(self):
        pass

    # the equivalent test is passing the encoder outputs directly to the model
    def test_encoder_outputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            model.to(torch_device)
            model.eval()

            inputs = copy.deepcopy(self._prepare_for_class(inputs_dict, model_class))

            with torch.no_grad():
                outputs = model(**inputs)[0]

            encoder = model.encoder

            encoder_inputs = {"input_features": inputs["input_features"]}
            del inputs["input_features"]

            if "head_mask" in inputs:
                encoder_inputs["head_mask"] = inputs["head_mask"]
            if "attention_mask" in inputs:
                encoder_inputs["attention_mask"] = inputs["attention_mask"]
            if "output_attentions" in inputs:
                encoder_inputs["output_attentions"] = inputs["output_attentions"]

            with torch.no_grad():
                inputs["encoder_outputs"] = encoder(**encoder_inputs)
                outputs_embeds = model(**inputs)[0]

            self.assertTrue((outputs_embeds == outputs).all())

    # Needs to override as the encoder input embedding is a Conv1d
    def test_model_common_attributes(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            self.assertIsInstance(model.get_input_embeddings(), (torch.nn.Conv1d))
            model.set_input_embeddings(torch.nn.Conv1d(10, 10, 3))
            x = model.get_output_embeddings()
            self.assertTrue(x is None or isinstance(x, torch.nn.Conv1d))

    # WhisperEncoder cannot resize token embeddings since it has no tokens embeddings
    def test_resize_tokens_embeddings(self):
        pass

    @is_pt_flax_cross_test
    def test_equivalence_pt_to_flax(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        init_shape = (1,) + inputs_dict["input_features"].shape[1:]

        for model_class in self.all_model_classes:
            with self.subTest(model_class.__name__):
                fx_model_class_name = "Flax" + model_class.__name__

                if not hasattr(transformers, fx_model_class_name):
                    # no flax model exists for this class
                    return

                # Output all for aggressive testing
                config.output_hidden_states = True
                config.output_attentions = self.has_attentions

                fx_model_class = getattr(transformers, fx_model_class_name)

                # load PyTorch class
                pt_model = model_class(config).eval()
                # Flax models don't use the `use_cache` option and cache is not returned as a default.
                # So we disable `use_cache` here for PyTorch model.
                pt_model.config.use_cache = False

                # load Flax class
                fx_model = fx_model_class(config, input_shape=init_shape, dtype=jnp.float32)

                # make sure only flax inputs are forward that actually exist in function args
                fx_input_keys = inspect.signature(fx_model.__call__).parameters.keys()

                # prepare inputs
                pt_inputs = self._prepare_for_class(inputs_dict, model_class)

                # remove function args that don't exist in Flax
                pt_inputs = {k: v for k, v in pt_inputs.items() if k in fx_input_keys}

                # send pytorch inputs to the correct device
                pt_inputs = {
                    k: v.to(device=torch_device) if isinstance(v, torch.Tensor) else v for k, v in pt_inputs.items()
                }

                # convert inputs to Flax
                fx_inputs = {k: np.array(v.to("cpu")) for k, v in pt_inputs.items() if torch.is_tensor(v)}

                fx_state = convert_pytorch_state_dict_to_flax(pt_model.state_dict(), fx_model)
                fx_model.params = fx_state

                # send pytorch model to the correct device
                pt_model.to(torch_device)

                with torch.no_grad():
                    pt_outputs = pt_model(**pt_inputs)
                fx_outputs = fx_model(**fx_inputs)

                fx_keys = tuple([k for k, v in fx_outputs.items() if v is not None])
                pt_keys = tuple([k for k, v in pt_outputs.items() if v is not None])

                self.assertEqual(fx_keys, pt_keys)
                self.check_pt_flax_outputs(fx_outputs, pt_outputs, model_class)

                with tempfile.TemporaryDirectory() as tmpdirname:
                    pt_model.save_pretrained(tmpdirname)
                    fx_model_loaded = fx_model_class.from_pretrained(tmpdirname, input_shape=init_shape, from_pt=True)

                fx_outputs_loaded = fx_model_loaded(**fx_inputs)

                fx_keys = tuple([k for k, v in fx_outputs_loaded.items() if v is not None])
                pt_keys = tuple([k for k, v in pt_outputs.items() if v is not None])

                self.assertEqual(fx_keys, pt_keys)
                self.check_pt_flax_outputs(fx_outputs_loaded, pt_outputs, model_class)

    @is_pt_flax_cross_test
    def test_equivalence_flax_to_pt(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        init_shape = (1,) + inputs_dict["input_features"].shape[1:]

        for model_class in self.all_model_classes:
            with self.subTest(model_class.__name__):
                fx_model_class_name = "Flax" + model_class.__name__

                if not hasattr(transformers, fx_model_class_name):
                    # no flax model exists for this class
                    return

                # Output all for aggressive testing
                config.output_hidden_states = True
                config.output_attentions = self.has_attentions

                fx_model_class = getattr(transformers, fx_model_class_name)

                # load PyTorch class
                pt_model = model_class(config).eval()
                # Flax models don't use the `use_cache` option and cache is not returned as a default.
                # So we disable `use_cache` here for PyTorch model.
                pt_model.config.use_cache = False

                # load Flax class
                fx_model = fx_model_class(config, input_shape=init_shape, dtype=jnp.float32)

                # make sure only flax inputs are forward that actually exist in function args
                fx_input_keys = inspect.signature(fx_model.__call__).parameters.keys()

                # prepare inputs
                pt_inputs = self._prepare_for_class(inputs_dict, model_class)

                # remove function args that don't exist in Flax
                pt_inputs = {k: v for k, v in pt_inputs.items() if k in fx_input_keys}

                # send pytorch inputs to the correct device
                pt_inputs = {
                    k: v.to(device=torch_device) if isinstance(v, torch.Tensor) else v for k, v in pt_inputs.items()
                }

                # convert inputs to Flax
                fx_inputs = {k: np.array(v.to("cpu")) for k, v in pt_inputs.items() if torch.is_tensor(v)}

                pt_model = load_flax_weights_in_pytorch_model(pt_model, fx_model.params)

                # make sure weights are tied in PyTorch
                pt_model.tie_weights()

                # send pytorch model to the correct device
                pt_model.to(torch_device)

                with torch.no_grad():
                    pt_outputs = pt_model(**pt_inputs)
                fx_outputs = fx_model(**fx_inputs)

                fx_keys = tuple([k for k, v in fx_outputs.items() if v is not None])
                pt_keys = tuple([k for k, v in pt_outputs.items() if v is not None])

                self.assertEqual(fx_keys, pt_keys)
                self.check_pt_flax_outputs(fx_outputs, pt_outputs, model_class)

                with tempfile.TemporaryDirectory() as tmpdirname:
                    fx_model.save_pretrained(tmpdirname)
                    pt_model_loaded = model_class.from_pretrained(tmpdirname, from_flax=True)

                # send pytorch model to the correct device
                pt_model_loaded.to(torch_device)
                pt_model_loaded.eval()

                with torch.no_grad():
                    pt_outputs_loaded = pt_model_loaded(**pt_inputs)

                fx_keys = tuple([k for k, v in fx_outputs.items() if v is not None])
                pt_keys = tuple([k for k, v in pt_outputs_loaded.items() if v is not None])

                self.assertEqual(fx_keys, pt_keys)
                self.check_pt_flax_outputs(fx_outputs, pt_outputs_loaded, model_class)
import torch.utils.checkpoint
from torch import nn
from torch.nn import CrossEntropyLoss

from ...activations import ACT2FN
from ...generation.logits_process import WhisperTimeStampLogitsProcessor
from ...modeling_attn_mask_utils import _prepare_4d_causal_attention_mask, _prepare_4d_causal_attention_mask_for_sdpa
from ...modeling_outputs import (
    BaseModelOutput,
    BaseModelOutputWithPastAndCrossAttentions,
    CausalLMOutputWithCrossAttentions,
    Seq2SeqLMOutput,
    Seq2SeqModelOutput,
    SequenceClassifierOutput,
)
from ...modeling_utils import PreTrainedModel
from ...utils import (
    add_start_docstrings,
    add_start_docstrings_to_model_forward,
    is_flash_attn_2_available,
    is_flash_attn_greater_or_equal_2_10,
    logging,
    replace_return_docstrings,
)
from .configuration_whisper import WhisperConfig
from .tokenization_whisper import TASK_IDS, TO_LANGUAGE_CODE


if is_flash_attn_2_available():
    from flash_attn import flash_attn_func, flash_attn_varlen_func
    from flash_attn.bert_padding import index_first_axis, pad_input, unpad_input  # noqa


logger = logging.get_logger(__name__)

_CONFIG_FOR_DOC = "WhisperConfig"
_CHECKPOINT_FOR_DOC = "openai/whisper-tiny"


WHISPER_PRETRAINED_MODEL_ARCHIVE_LIST = [
    "openai/whisper-base",
    # See all Whisper models at https://huggingface.co/models?filter=whisper
]


# Copied from transformers.models.llama.modeling_llama._get_unpad_data
def _get_unpad_data(attention_mask):
    seqlens_in_batch = attention_mask.sum(dim=-1, dtype=torch.int32)
    indices = torch.nonzero(attention_mask.flatten(), as_tuple=False).flatten()
    max_seqlen_in_batch = seqlens_in_batch.max().item()
    cu_seqlens = F.pad(torch.cumsum(seqlens_in_batch, dim=0, dtype=torch.torch.int32), (1, 0))
1275-                    to_drop = True
1276-
1277-            if to_drop:
1278-                layer_outputs = (None, None)
1279-            else:
1280-                if self.gradient_checkpointing and self.training:
1281-                    layer_outputs = self._gradient_checkpointing_func(
1282-                        encoder_layer.__call__,
1283-                        hidden_states,
1284-                        None,
1285-                        (head_mask[idx] if head_mask is not None else None),
1286-                        output_attentions,
1287-                    )
1288-                else:
1289-                    layer_outputs = encoder_layer(
1290-                        hidden_states,
1291-                        None,
1292-                        layer_head_mask=(head_mask[idx] if head_mask is not None else None),
1293-                        output_attentions=output_attentions,
1294-                    )
1295-
1296-                hidden_states = layer_outputs[0]
1297-
1298-            if output_attentions:
1299-                all_attentions = all_attentions + (layer_outputs[1],)
1300-
1301-        hidden_states = self.layer_norm(hidden_states)
1302-        if output_hidden_states:
1303-            encoder_states = encoder_states + (hidden_states,)
1304-
1305-        if not return_dict:
1306-            return tuple(v for v in [hidden_states, encoder_states, all_attentions] if v is not None)
1307-        return BaseModelOutput(
1308-            last_hidden_state=hidden_states, hidden_states=encoder_states, attentions=all_attentions
1309-        )
1310-
1311-
1312-class WhisperDecoder(WhisperPreTrainedModel):
1313-    """
1314-    Transformer decoder consisting of *config.decoder_layers* layers. Each layer is a [`WhisperDecoderLayer`]
1315-
1316-    Args:
1317-        config: WhisperConfig
1318-    """
1319-
1320-    main_input_name = "input_ids"
1321-
1322-    def __init__(self, config: WhisperConfig):
1323-        super().__init__(config)
1324-        self.dropout = config.dropout
1325-        self.layerdrop = config.decoder_layerdrop
1326-        self.padding_idx = config.pad_token_id
1327-        self.max_target_positions = config.max_target_positions
1328-        self.max_source_positions = config.max_source_positions
1329-        self.embed_scale = math.sqrt(config.d_model) if config.scale_embedding else 1.0
1330-
1331-        self.embed_tokens = nn.Embedding(config.vocab_size, config.d_model, self.padding_idx)
1332-        self.embed_positions = WhisperPositionalEmbedding(self.max_target_positions, config.d_model)
1333-
1334-        self.layers = nn.ModuleList([WhisperDecoderLayer(config) for _ in range(config.decoder_layers)])
1335-        self._use_flash_attention_2 = config._attn_implementation == "flash_attention_2"
1336-        self._use_sdpa = config._attn_implementation == "sdpa"
1337-
1338-        self.layer_norm = nn.LayerNorm(config.d_model)
1339-
1340-        self.gradient_checkpointing = False
1341-        # Initialize weights and apply final processing
1342-        self.post_init()
1343-
1344-    def get_input_embeddings(self):
1345-        return self.embed_tokens
1346-
1347-    def set_input_embeddings(self, value):
1348-        self.embed_tokens = value
1349-

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1530,1700p src/transformers/models/whisper/modeling_flax_whisper.py; grep -n "class FlaxWhisperEncoder(" -A65 src/transformers/models/whisper/modeling_flax_whisper.py; grep -n "class FlaxWhisperEncoderLayerCollection" -A70 src/transformers/models/whisper/modeling_flax_whisper.py; grep -n "AudioClassification" -B3 -A12 tests/models/whisper/test_modeling_flax_whisper.py; python -c "import jax,flax;print(jax.__version__)"; sed -n 1800,1850p src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py
~~~

**Result 4**

~~~
exit code 0, 1.9s
    FlaxWhisperForConditionalGeneration, WHISPER_INPUTS_DOCSTRING + FLAX_WHISPER_CONDITIONAL_GENERATION_DOCSTRING
)
append_replace_return_docstrings(
    FlaxWhisperForConditionalGeneration, output_type=FlaxSeq2SeqLMOutput, config_class=_CONFIG_FOR_DOC
)


class FlaxWhisperForAudioClassificationModule(nn.Module):
    config: WhisperConfig
    dtype: jnp.dtype = jnp.float32
    gradient_checkpointing: bool = False

    def setup(self) -> None:
        self.encoder = FlaxWhisperEncoder(
            config=self.config, dtype=self.dtype, gradient_checkpointing=self.gradient_checkpointing
        )
        self.config.is_encoder_decoder = False
        num_layers = self.config.num_hidden_layers + 1
        if self.config.use_weighted_layer_sum:
            self.layer_weights = jnp.repeat(1 / num_layers, num_layers)
        self.projector = nn.Dense(self.config.classifier_proj_size, dtype=self.dtype)
        self.classifier = nn.Dense(self.config.num_labels, dtype=self.dtype)

    def __call__(
        self,
        input_features,
        encoder_outputs=None,
        output_attentions=None,
        output_hidden_states: bool = True,
        return_dict: bool = True,
    ):
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if encoder_outputs is None:
            encoder_outputs = self.encoder(
                input_features,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
            )

        if self.config.use_weighted_layer_sum:
            hidden_states = jnp.stack(encoder_outputs, axis=1)
            norm_weights = jax.nn.softmax(self.layer_weights, axis=-1)
            hidden_states = jnp.sum(hidden_states * jnp.reshape(norm_weights, [-1, 1, 1]), axis=1)
        else:
            hidden_states = encoder_outputs[0]

        hidden_states = self.projector(hidden_states)
        pooled_output = jnp.mean(hidden_states, axis=1)

        logits = self.classifier(pooled_output)

        if not return_dict:
            return (logits,) + encoder_outputs[1:]

        return FlaxSequenceClassifierOutput(
            logits=logits,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )


@add_start_docstrings("The Whisper Model with an audio classification head on top.", WHISPER_START_DOCSTRING)
class FlaxWhisperForAudioClassification(FlaxWhisperPreTrainedModel):
    module_class = FlaxWhisperForAudioClassificationModule
    dtype: jnp.dtype = jnp.float32

    def init_weights(self, rng: jax.random.PRNGKey, input_shape: Tuple, params: FrozenDict = None) -> FrozenDict:
        # init input tensors
        input_features = jnp.zeros(input_shape, dtype="f4")
        input_features = input_features.at[(..., -1)].set(self.config.eos_token_id)

        params_rng, dropout_rng = jax.random.split(rng)
        rngs = {"params": params_rng, "dropout": dropout_rng}

        random_params = self.module.init(
            rngs,
            input_features=input_features,
        )["params"]

        if params is not None:
            random_params = flatten_dict(unfreeze(random_params))
            params = flatten_dict(unfreeze(params))
            for missing_key in self._missing_keys:
                params[missing_key] = random_params[missing_key]
            self._missing_keys = set()
            return freeze(unflatten_dict(params))
        else:
            return random_params

    @add_start_docstrings_to_model_forward(WHISPER_INPUTS_DOCSTRING)
    def __call__(
        self,
        input_features: jnp.ndarray,
        attention_mask: Optional[jnp.ndarray] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
        train: bool = False,
        params: dict = None,
        dropout_rng: PRNGKey = None,
        **kwargs,
    ):
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.return_dict

        # Handle any PRNG if needed
        rngs = {}
        if dropout_rng is not None:
            rngs["dropout"] = dropout_rng

        return self.module.apply(
            {"params": params or self.params},
            input_features=jnp.array(input_features, dtype="f4"),
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
            rngs=rngs,
        )


FLAX_WHISPER_AUDIO_CLASSIFICATION_DOCSTRING = r"""
    Returns:

    Transcription example:

    ```python
    >>> import jax.numpy as jnp
    >>> from transformers import AutoFeatureExtractor, FlaxWhisperForAudioClassification
    >>> from datasets import load_dataset

    >>> feature_extractor = AutoFeatureExtractor.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")
    >>> model = FlaxWhisperForAudioClassification.from_pretrained(
    ...     "sanchit-gandhi/whisper-medium-fleurs-lang-id", from_pt=True
    ... )
    >>> ds = load_dataset("google/fleurs", "all", split="validation", streaming=True)

    >>> sample = next(iter(ds))

    >>> inputs = feature_extractor(
    ...     sample["audio"]["array"], sampling_rate=sample["audio"]["sampling_rate"], return_tensors="np"
    ... )
    >>> input_features = inputs.input_features

    >>> logits = model(input_features).logits

    >>> predicted_class_ids = jnp.argmax(logits).item()
    >>> predicted_label = model.config.id2label[predicted_class_ids]
    >>> predicted_label
    'af_za'
    ```
"""

overwrite_call_docstring(
    FlaxWhisperForAudioClassification, WHISPER_INPUTS_DOCSTRING + FLAX_WHISPER_AUDIO_CLASSIFICATION_DOCSTRING
)
append_replace_return_docstrings(
    FlaxWhisperForAudioClassification, output_type=FlaxSequenceClassifierOutput, config_class=_CONFIG_FOR_DOC
)
637:class FlaxWhisperEncoder(nn.Module):
638-    config: WhisperConfig
639-    dtype: jnp.dtype = jnp.float32
640-    gradient_checkpointing: bool = False
641-
642-    def setup(self) -> None:
643-        self.conv1 = nn.Conv(
644-            self.config.d_model,
645-            kernel_size=(3,),
646-            padding=1,
647-            kernel_init=jax.nn.initializers.normal(self.config.init_std),
648-            dtype=self.dtype,
649-        )
650-        self.conv2 = nn.Conv(
651-            self.config.d_model,
652-            kernel_size=(3,),
653-            strides=2,
654-            padding=1,
655-            kernel_init=jax.nn.initializers.normal(self.config.init_std),
656-            dtype=self.dtype,
657-        )
658-
659-        self.dropout_layer = nn.Dropout(rate=self.config.dropout)
660-
661-        self.layers = FlaxWhisperEncoderLayerCollection(
662-            self.config,
663-            dtype=self.dtype,
664-            gradient_checkpointing=self.gradient_checkpointing,
665-        )
666-
667-        self.embed_positions = nn.Embed(
668-            self.config.max_source_positions,
669-            self.config.d_model,
670-            dtype=self.dtype,
671-            embedding_init=sinusoidal_embedding_init,
672-        )
673-
674-        self.layer_norm = nn.LayerNorm(dtype=self.dtype, epsilon=1e-05)
675-
676-    def __call__(
677-        self,
678-        input_features: jnp.ndarray,
679-        output_attentions: bool = False,
680-        output_hidden_states: bool = False,
681-        return_dict: bool = True,
682-        deterministic: bool = True,
683-    ) -> Tuple[jnp.ndarray]:
684-        if input_features.shape[1:] != (self.config.num_mel_bins, self.config.max_source_positions * 2):
685-            raise ValueError(
686-                "input_features.shape[1:], must be equal to (self.config.num_mel_bins,"
687-                f" self.config.max_source_positions * 2) (got {input_features.shape[1:]}, but should be"
688-                f" ({self.config.num_mel_bins}, {self.config.max_source_positions * 2}))"
689-            )
690-
691-        input_features = input_features.transpose(0, 2, 1)
692-        hidden_states = jax.nn.gelu(self.conv1(input_features), approximate=False)
693-        hidden_states = jax.nn.gelu(self.conv2(hidden_states), approximate=False)
694-
695-        embed_positions = self.embed_positions(jnp.arange(self.config.max_source_positions))
696-        # freeze the sinusoidal embeddings by stopping the back-prop
697-        embed_positions = jax.lax.stop_gradient(embed_positions)
698-        hidden_states = hidden_states + embed_positions
699-
700-        hidden_states = self.dropout_layer(hidden_states, deterministic=deterministic)
701-
702-        outputs = self.layers(
408:class FlaxWhisperEncoderLayerCollection(nn.Module):
409-    config: WhisperConfig
410-    dtype: jnp.dtype = jnp.float32  # the dtype of the computation
411-    gradient_checkpointing: bool = False
412-
413-    def setup(self):
414-        if self.gradient_checkpointing:
415-            FlaxWhisperEncoderCheckpointLayer = remat(FlaxWhisperEncoderLayer, static_argnums=(2, 3))
416-            self.layers = [
417-                FlaxWhisperEncoderCheckpointLayer(self.config, name=str(i), dtype=self.dtype)
418-                for i in range(self.config.encoder_layers)
419-            ]
420-        else:
421-            self.layers = [
422-                FlaxWhisperEncoderLayer(self.config, name=str(i), dtype=self.dtype)
423-                for i in range(self.config.encoder_layers)
424-            ]
425-        self.layerdrop = self.config.encoder_layerdrop
426-
427-    def __call__(
428-        self,
429-        hidden_states,
430-        attention_mask,
431-        deterministic: bool = True,
432-        output_attentions: bool = False,
433-        output_hidden_states: bool = False,
434-        return_dict: bool = True,
435-    ):
436-        all_attentions = () if output_attentions else None
437-        all_hidden_states = () if output_hidden_states else None
438-
439-        for encoder_layer in self.layers:
440-            if output_hidden_states:
441-                all_hidden_states = all_hidden_states + (hidden_states,)
442-            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
443-            dropout_probability = random.uniform(0, 1)
444-            if not deterministic and (dropout_probability < self.layerdrop):  # skip the layer
445-                layer_outputs = (None, None)
446-            else:
447-                layer_outputs = encoder_layer(
448-                    hidden_states,
449-                    attention_mask,
450-                    output_attentions,
451-                    deterministic,
452-                )
453-            hidden_states = layer_outputs[0]
454-            if output_attentions:
455-                all_attentions = all_attentions + (layer_outputs[1],)
456-
457-        if output_hidden_states:
458-            all_hidden_states += (hidden_states,)
459-
460-        outputs = (hidden_states, all_hidden_states, all_attentions)
461-
462-        if not return_dict:
463-            return tuple(v for v in outputs if v is not None)
464-
465-        return FlaxBaseModelOutput(
466-            last_hidden_state=hidden_states, hidden_states=all_hidden_states, attentions=all_attentions
467-        )
468-
469-
470-# Copied from transformers.models.mbart.modeling_flax_mbart.FlaxMBartDecoderLayer with MBart->Whisper
471-class FlaxWhisperDecoderLayer(nn.Module):
472-    config: WhisperConfig
473-    dtype: jnp.dtype = jnp.float32
474-
475-    def setup(self) -> None:
476-        self.embed_dim = self.config.d_model
477-        self.self_attn = FlaxWhisperAttention(
478-            config=self.config,
39-
40-    from transformers import (
41-        FLAX_MODEL_MAPPING,
42:        FlaxWhisperForAudioClassification,
43-        FlaxWhisperForConditionalGeneration,
44-        FlaxWhisperModel,
45-        WhisperFeatureExtractor,
46-        WhisperProcessor,
47-    )
48-    from transformers.modeling_flax_pytorch_utils import load_flax_weights_in_pytorch_model
49-    from transformers.models.whisper.modeling_flax_whisper import sinusoidal_embedding_init
50-
51-
52-@require_flax
53-class FlaxWhisperModelTester:
54-    config_cls = WhisperConfig
--
830-
831-@require_flax
832-class WhisperEncoderModelTest(FlaxModelTesterMixin, unittest.TestCase):
833:    all_model_classes = (FlaxWhisperForAudioClassification,) if is_flax_available() else ()
834-    is_encoder_decoder = False
835-    fx_compatible = False
836-    test_pruning = False
837-    test_missing_keys = False
838-
839-    input_name = "input_features"
840-
841-    def setUp(self):
842-        self.model_tester = FlaxWhisperEncoderModelTester(self)
843-        _, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
844-        self.init_shape = (1,) + inputs_dict["input_features"].shape[1:]
845-
0.4.13
    def call(
        self,
        input_values: tf.Tensor,
        attention_mask: tf.Tensor | None = None,
        output_attentions: bool | None = None,
        output_hidden_states: bool | None = None,
        return_dict: bool | None = None,
        labels: tf.Tensor | None = None,
        training: bool = False,
    ) -> TFSequenceClassifierOutput | Tuple[tf.Tensor]:
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict
        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states

        outputs = self.wav2vec2(
            input_values,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
            training=training,
        )
        if self.config.use_weighted_layer_sum:
            hidden_states = outputs[_HIDDEN_STATES_START_POSITION]
            hidden_states = tf.stack(hidden_states, axis=1)
            norm_weights = tf.nn.softmax(self.layer_weights, axis=-1)
            hidden_states = tf.reduce_sum(hidden_states * tf.reshape(norm_weights, [-1, 1, 1]), axis=1)
        else:
            hidden_states = outputs[0]

        hidden_states = self.projector(hidden_states)
        if attention_mask is None:
            pooled_output = tf.reduce_mean(hidden_states, axis=1)
        else:
            padding_mask = self._get_feature_vector_attention_mask(shape_list(hidden_states)[1], attention_mask)
            padding_mask_float = tf.cast(padding_mask, hidden_states.dtype)
            hidden_states = tf.multiply(hidden_states, tf.expand_dims(padding_mask_float, axis=-1))
            pooled_output = tf.divide(
                tf.reduce_sum(hidden_states, axis=1), tf.expand_dims(tf.reduce_sum(padding_mask_float, axis=1), axis=1)
            )
        logits = self.classifier(pooled_output)
        loss = None
        if labels is not None:
            loss_fn = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)
            loss = loss_fn(tf.reshape(labels, [-1]), tf.reshape(logits, [-1, self.config.num_labels]))
        if not return_dict:
            output = (logits,) + outputs[_HIDDEN_STATES_START_POSITION:]
            return ((loss,) + output) if loss is not None else output

        return TFSequenceClassifierOutput(
            loss=loss,
            logits=logits,

~~~

**Assistant**

~~~
The PyTorch bug is clear, and the Flax version stacks the encoder outputs the same way. I'll check the end of the Flax encoder and its test file, then write the tests.
~~~

#### 5. bash

~~~
cd /testbed; sed -n 700,735p src/transformers/models/whisper/modeling_flax_whisper.py; sed -n 15,50p src/transformers/models/whisper/modeling_flax_whisper.py; sed -n 60,75p src/transformers/models/whisper/modeling_flax_whisper.py; sed -n 725,960p tests/models/whisper/test_modeling_flax_whisper.py; git log --oneline -5 -- tests/models/whisper/test_modeling_whisper.py; git log --oneline -S"use_weighted_layer_sum" -- src/transformers/models/whisper tests | cat
~~~

**Result 5**

~~~
exit code 0, 1.6s
        hidden_states = self.dropout_layer(hidden_states, deterministic=deterministic)

        outputs = self.layers(
            hidden_states,
            attention_mask=None,
            deterministic=deterministic,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        last_hidden_states = outputs[0]
        last_hidden_states = self.layer_norm(last_hidden_states)

        # update the last element in `hidden_states` after applying `layernorm` above
        hidden_states = None
        if output_hidden_states:
            hidden_states = outputs[1]
            hidden_states = hidden_states[:-1] + (last_hidden_states,)

        if not return_dict:
            outputs = (last_hidden_states, hidden_states) + (outputs[2:] if output_hidden_states else outputs[1:])
            return tuple(v for v in outputs if v is not None)

        return FlaxBaseModelOutput(
            last_hidden_state=last_hidden_states,
            hidden_states=hidden_states,
            attentions=outputs.attentions,
        )


class FlaxWhisperDecoder(nn.Module):
    config: WhisperConfig
    dtype: jnp.dtype = jnp.float32
    gradient_checkpointing: bool = False

""" Flax whisper model."""

import math
import random
from functools import partial
from typing import Optional, Tuple

import flax.linen as nn
import jax
import jax.numpy as jnp
from flax.core.frozen_dict import FrozenDict, freeze, unfreeze
from flax.linen import combine_masks, make_causal_mask
from flax.linen import partitioning as nn_partitioning
from flax.linen.attention import dot_product_attention_weights
from flax.traverse_util import flatten_dict, unflatten_dict
from jax import lax
from jax.random import PRNGKey

from ...generation.flax_logits_process import FlaxWhisperTimeStampLogitsProcessor
from ...modeling_flax_outputs import (
    FlaxBaseModelOutput,
    FlaxBaseModelOutputWithPastAndCrossAttentions,
    FlaxCausalLMOutputWithCrossAttentions,
    FlaxSeq2SeqLMOutput,
    FlaxSeq2SeqModelOutput,
    FlaxSequenceClassifierOutput,
)
from ...modeling_flax_utils import (
    ACT2FN,
    FlaxPreTrainedModel,
    append_call_sample_docstring,
    append_replace_return_docstrings,
    overwrite_call_docstring,
)
from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
from .configuration_whisper import WhisperConfig


def sinusoidal_embedding_init(key, shape, dtype=jnp.float_) -> jax.Array:
    """Returns sinusoids for positional embedding"""
    length, channels = shape
    if channels % 2 != 0:
        raise ValueError(
            f"Number of channels has to be divisible by 2 for sinusoidal positional embeddings, got {channels} channels."
        )
    log_timescale_increment = math.log(10000) / (channels // 2 - 1)
    inv_timescales = jnp.exp(-log_timescale_increment * jnp.arange(channels // 2))
    scaled_time = jnp.arange(length).reshape(-1, 1) * inv_timescales.reshape(1, -1)
    return jnp.concatenate([jnp.sin(scaled_time), jnp.cos(scaled_time)], axis=1).astype(dtype)


WHISPER_START_DOCSTRING = r"""
    def __init__(
        self,
        parent,
        batch_size=13,
        seq_length=60,
        is_training=True,
        use_labels=True,
        hidden_size=16,
        num_hidden_layers=2,
        num_attention_heads=4,
        input_channels=1,
        hidden_act="gelu",
        hidden_dropout_prob=0.1,
        attention_probs_dropout_prob=0.1,
        max_position_embeddings=20,
        max_source_positions=30,
        num_mel_bins=80,
        num_conv_layers=1,
        suppress_tokens=None,
        begin_suppress_tokens=None,
        classifier_proj_size=4,
        num_labels=2,
        is_encoder_decoder=False,
        is_decoder=False,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.seq_length = seq_length
        self.is_training = is_training
        self.use_labels = use_labels
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.input_channels = input_channels
        self.hidden_act = hidden_act
        self.hidden_dropout_prob = hidden_dropout_prob
        self.attention_probs_dropout_prob = attention_probs_dropout_prob
        self.num_mel_bins = num_mel_bins
        self.max_position_embeddings = max_position_embeddings
        self.max_source_positions = max_source_positions
        self.num_conv_layers = num_conv_layers
        self.suppress_tokens = suppress_tokens
        self.begin_suppress_tokens = begin_suppress_tokens
        self.classifier_proj_size = classifier_proj_size
        self.num_labels = num_labels
        self.is_encoder_decoder = is_encoder_decoder
        self.is_decoder = is_decoder

    def get_config(self):
        return WhisperConfig(
            d_model=self.hidden_size,
            encoder_layers=self.num_hidden_layers,
            decoder_layers=self.num_hidden_layers,
            encoder_attention_heads=self.num_attention_heads,
            decoder_attention_heads=self.num_attention_heads,
            input_channels=self.input_channels,
            dropout=self.hidden_dropout_prob,
            attention_dropout=self.attention_probs_dropout_prob,
            max_position_embeddings=self.max_position_embeddings,
            max_source_positions=self.max_source_positions,
            decoder_ffn_dim=self.hidden_size,
            encoder_ffn_dim=self.hidden_size,
            suppress_tokens=self.suppress_tokens,
            begin_suppress_tokens=self.begin_suppress_tokens,
            classifier_proj_size=self.classifier_proj_size,
            num_labels=self.num_labels,
            is_encoder_decoder=self.is_encoder_decoder,
            is_decoder=self.is_decoder,
        )

    def prepare_whisper_encoder_inputs_dict(
        self,
        input_features,
    ):
        return {
            "input_features": input_features,
        }

    def prepare_config_and_inputs(self):
        input_features = floats_tensor([self.batch_size, self.num_mel_bins, self.seq_length])

        config = self.get_config()
        inputs_dict = self.prepare_whisper_encoder_inputs_dict(
            input_features=input_features,
        )
        return config, inputs_dict

    def prepare_config_and_inputs_for_common(self):
        config, inputs_dict = self.prepare_config_and_inputs()
        return config, inputs_dict

    def get_subsampled_output_lengths(self, input_lengths):
        """
        Computes the output length of the convolutional layers
        """

        for i in range(self.num_conv_layers):
            input_lengths = (input_lengths - 1) // 2 + 1

        return input_lengths

    @property
    def encoder_seq_length(self):
        return self.get_subsampled_output_lengths(self.seq_length)


@require_flax
class WhisperEncoderModelTest(FlaxModelTesterMixin, unittest.TestCase):
    all_model_classes = (FlaxWhisperForAudioClassification,) if is_flax_available() else ()
    is_encoder_decoder = False
    fx_compatible = False
    test_pruning = False
    test_missing_keys = False

    input_name = "input_features"

    def setUp(self):
        self.model_tester = FlaxWhisperEncoderModelTester(self)
        _, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        self.init_shape = (1,) + inputs_dict["input_features"].shape[1:]

        self.all_model_classes = (
            make_partial_class(model_class, input_shape=self.init_shape) for model_class in self.all_model_classes
        )
        self.config_tester = ConfigTester(self, config_class=WhisperConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    # overwrite because of `input_features`
    def test_jit_compilation(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            with self.subTest(model_class.__name__):
                prepared_inputs_dict = self._prepare_for_class(inputs_dict, model_class)
                model = model_class(config)

                @jax.jit
                def model_jitted(input_features, **kwargs):
                    return model(input_features=input_features, **kwargs)

                with self.subTest("JIT Enabled"):
                    jitted_outputs = model_jitted(**prepared_inputs_dict).to_tuple()

                with self.subTest("JIT Disabled"):
                    with jax.disable_jit():
                        outputs = model_jitted(**prepared_inputs_dict).to_tuple()

                self.assertEqual(len(outputs), len(jitted_outputs))
                for jitted_output, output in zip(jitted_outputs, outputs):
                    self.assertEqual(jitted_output.shape, output.shape)

    # overwrite because of `input_features`
    def test_forward_signature(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            signature = inspect.signature(model.__call__)
            # signature.parameters is an OrderedDict => so arg_names order is deterministic
            arg_names = [*signature.parameters.keys()]

            expected_arg_names = ["input_features", "attention_mask", "output_attentions"]
            self.assertListEqual(arg_names[: len(expected_arg_names)], expected_arg_names)

    def test_inputs_embeds(self):
        pass

    # WhisperEncoder has no inputs_embeds and thus the `get_input_embeddings` fn is not implemented
    def test_model_common_attributes(self):
        pass

    # WhisperEncoder cannot resize token embeddings since it has no tokens embeddings
    def test_resize_tokens_embeddings(self):
        pass

    # WhisperEncoder does not have any base model
    def test_save_load_to_base(self):
        pass

    # WhisperEncoder does not have any base model
    def test_save_load_from_base(self):
        pass

    # WhisperEncoder does not have any base model
    @is_pt_flax_cross_test
    def test_save_load_from_base_pt(self):
        pass

    # WhisperEncoder does not have any base model
    @is_pt_flax_cross_test
    def test_save_load_to_base_pt(self):
        pass

    # WhisperEncoder does not have any base model
    @is_pt_flax_cross_test
    def test_save_load_bf16_to_base_pt(self):
        pass
cbbe30749 [Whisper] Fix slow test (#28407)
5da3db3fd [Whisper] Fix word-level timestamps with bs>1 or num_beams>1 (#28114)
80377eb01 F.scaled_dot_product_attention support (#26572)
b8db265bc Update tiny model summary file (#27388)
4151fbb49 [Whisper] Add sequential longform decoding (#27492)
312b104ff Add FlaxWhisperForAudioClassification model (#23173)
01734dba8 Revert "Add FlaxWhisperForAudioClassification model" (#23154)
c8f2c5c56 Add FlaxWhisperForAudioClassification model (#22883)
7c3931813 [Whisper] Add model for audio classification (#21754)

~~~

**Assistant**

~~~
Now the tests, before any source change.
~~~

#### 6. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_whisper.py",
 "old": "    # Needs to override as the encoder input embedding is a Conv1d\n    def test_model_common_attributes(self):\n        config, _ = self.model_tester.prepare_config_and_inputs_for_common()\n\n        for model_class in self.all_model_classes:\n            model = model_class(config)\n            self.assertIsInstance(model.get_input_embeddings(), (torch.nn.Conv1d))\n            model.set_input_embeddings(torch.nn.Conv1d(10, 10, 3))",
 "new": "    def _get_weighted_layer_sum_model_and_inputs(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.use_weighted_layer_sum = True\n        model = WhisperForAudioClassification(config).to(torch_device).eval()\n        with torch.no_grad():\n            model.layer_weights.copy_(torch.arange(len(model.layer_weights), dtype=torch.float))\n        return model, inputs_dict[\"input_features\"].to(torch_device)\n\n    def _get_expected_weighted_logits(self, model, input_features):\n        hidden_states = model.encoder(input_features, output_hidden_states=True).hidden_states\n        self.assertEqual(len(hidden_states), len(model.layer_weights))\n        norm_weights = model.layer_weights.softmax(dim=-1)\n        hidden_states = sum(weight * hidden_state for weight, hidden_state in zip(norm_weights, hidden_states))\n        return model.classifier(model.projector(hidden_states).mean(dim=1))\n\n    def test_forward_pass_weighted_layer_sum(self):\n        model, input_features = self._get_weighted_layer_sum_model_and_inputs()\n\n        with torch.no_grad():\n            expected_logits = self._get_expected_weighted_logits(model, input_features)\n\n            for return_dict in (None, True, False):\n                for output_hidden_states in (None, True, False):\n                    for output_attentions in (None, True):\n                        with self.subTest(\n                            return_dict=return_dict,\n                            output_hidden_states=output_hidden_states,\n                            output_attentions=output_attentions,\n                        ):\n                            outputs = model(\n                                input_features,\n                                return_dict=return_dict,\n                                output_hidden_states=output_hidden_states,\n                                output_attentions=output_attentions,\n                            )\n                            logits = outputs[0] if return_dict is False else outputs.logits\n                            self.assertTrue(torch.allclose(logits, expected_logits, atol=1e-5))\n\n    def test_weighted_layer_sum_encoder_outputs(self):\n        model, input_features = self._get_weighted_layer_sum_model_and_inputs()\n\n        with torch.no_grad():\n            expected_logits = self._get_expected_weighted_logits(model, input_features)\n            for return_dict in (True, False):\n                encoder_outputs = model.encoder(input_features, output_hidden_states=True, return_dict=return_dict)\n                logits = model(encoder_outputs=encoder_outputs, return_dict=return_dict)[0]\n                self.assertTrue(torch.allclose(logits, expected_logits, atol=1e-5))\n\n    def test_weighted_layer_sum_backward(self):\n        model, input_features = self._get_weighted_layer_sum_model_and_inputs()\n        labels = torch.zeros(input_features.shape[0], dtype=torch.long, device=torch_device)\n\n        model(input_features, labels=labels).loss.backward()\n        self.assertIsNotNone(model.layer_weights.grad)\n\n    # Needs to override as the encoder input embedding is a Conv1d\n    def test_model_common_attributes(self):\n        config, _ = self.model_tester.prepare_config_and_inputs_for_common()\n\n        for model_class in self.all_model_classes:\n            model = model_class(config)\n            self.assertIsInstance(model.get_input_embeddings(), (torch.nn.Conv1d))\n            model.set_input_embeddings(torch.nn.Conv1d(10, 10, 3))"
}
~~~

**Result 6**

~~~
Edited tests/models/whisper/test_modeling_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_flax_whisper.py",
 "old": "            expected_arg_names = [\"input_features\", \"attention_mask\", \"output_attentions\"]\n            self.assertListEqual(arg_names[: len(expected_arg_names)], expected_arg_names)\n\n    def test_inputs_embeds(self):",
 "new": "            expected_arg_names = [\"input_features\", \"attention_mask\", \"output_attentions\"]\n            self.assertListEqual(arg_names[: len(expected_arg_names)], expected_arg_names)\n\n    def test_forward_pass_weighted_layer_sum(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.use_weighted_layer_sum = True\n\n        for model_class in self.all_model_classes:\n            model = model_class(config)\n            input_features = inputs_dict[\"input_features\"]\n\n            # the layer weights are uniform, so the weighted sum is the mean over all the hidden states\n            hidden_states = model(input_features, output_hidden_states=True).hidden_states\n            self.assertEqual(len(hidden_states), config.num_hidden_layers + 1)\n            pooled_output = sum(hidden_states) / len(hidden_states)\n            for name in (\"projector\", \"classifier\"):\n                pooled_output = pooled_output @ model.params[name][\"kernel\"] + model.params[name][\"bias\"]\n            expected_logits = pooled_output.mean(axis=1)\n\n            for return_dict in (None, True, False):\n                for output_hidden_states in (None, True, False):\n                    for output_attentions in (None, True):\n                        with self.subTest(\n                            return_dict=return_dict,\n                            output_hidden_states=output_hidden_states,\n                            output_attentions=output_attentions,\n                        ):\n                            outputs = model(\n                                input_features,\n                                return_dict=return_dict,\n                                output_hidden_states=output_hidden_states,\n                                output_attentions=output_attentions,\n                            )\n                            logits = outputs[0] if return_dict is False else outputs.logits\n                            self.assert_almost_equals(logits, expected_logits, 1e-5)\n\n    def test_inputs_embeds(self):"
}
~~~

**Result 7**

~~~
Edited tests/models/whisper/test_modeling_flax_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; grep -n \"def assert_almost_equals\" -A3 tests/test_modeling_flax_common.py; python -m pytest -q tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_flax_whisper.py -k weighted 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 29.4s
149:    def assert_almost_equals(self, a: np.ndarray, b: np.ndarray, tol: float):
150-        diff = np.abs((a - b)).max()
151-        self.assertLessEqual(diff, tol, f"Difference between torch and flax is {diff} (>= {tol}).")
152-
        raise ValueError("Need at least one array to stack.")
      if out is not None:
        raise NotImplementedError("The 'out' argument to jnp.stack is not supported.")
      if isinstance(arrays, (np.ndarray, Array)):
        axis = _canonicalize_axis(axis, arrays.ndim)
        return concatenate(expand_dims(arrays, axis + 1), axis=axis, dtype=dtype)
      else:
        util.check_arraylike("stack", *arrays)
        shape0 = shape(arrays[0])
        axis = _canonicalize_axis(axis, len(shape0) + 1)
        new_arrays = []
        for a in arrays:
          if shape(a) != shape0:
>           raise ValueError("All input arrays must have the same shape.")
E           ValueError: All input arrays must have the same shape.

/usr/local/lib/python3.10/site-packages/jax/_src/numpy/lax_numpy.py:1779: ValueError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

src/transformers/deepspeed.py:23
  /testbed/src/transformers/deepspeed.py:23: FutureWarning: transformers.deepspeed module is deprecated and will be removed in a future version. Please import deepspeed modules directly from transformers.integrations
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperEncoderModelTest::test_forward_pass_weighted_layer_sum
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperEncoderModelTest::test_weighted_layer_sum_backward
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperEncoderModelTest::test_weighted_layer_sum_encoder_outputs
FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_forward_pass_weighted_layer_sum
4 failed, 454 deselected, 4 warnings in 16.59s

~~~

**Assistant**

~~~
All four fail for the issue's reason. Both implementations now get the rule the sibling audio models use: force hidden states on, then stack that entry.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "logger = logging.get_logger(__name__)\n\n_CONFIG_FOR_DOC",
 "new": "logger = logging.get_logger(__name__)\n\n_HIDDEN_STATES_START_POSITION = 1\n\n_CONFIG_FOR_DOC"
}
~~~

**Result 9**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "        )\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                head_mask=head_mask,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = torch.stack(encoder_outputs, dim=1)",
 "new": "        )\n        # the weighted layer sum needs the hidden states of all the layers\n        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                head_mask=head_mask,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = encoder_outputs[_HIDDEN_STATES_START_POSITION]\n            hidden_states = torch.stack(hidden_states, dim=1)"
}
~~~

**Result 10**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_flax_whisper.py",
 "old": "        )\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = jnp.stack(encoder_outputs, axis=1)",
 "new": "        )\n        # the weighted layer sum needs the hidden states of all the layers\n        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = encoder_outputs[_HIDDEN_STATES_START_POSITION]\n            hidden_states = jnp.stack(hidden_states, axis=1)"
}
~~~

#### 12. bash

~~~
cd /testbed; sed -n 48,62p src/transformers/models/whisper/modeling_flax_whisper.py
~~~

**Result 11**

~~~
Edited src/transformers/models/whisper/modeling_flax_whisper.py (1 replacement(s)).
~~~

**Result 12**

~~~
exit code 0, 0.3s
)
from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
from .configuration_whisper import WhisperConfig


logger = logging.get_logger(__name__)


_CHECKPOINT_FOR_DOC = "openai/whisper-tiny"
_CONFIG_FOR_DOC = "WhisperConfig"

remat = nn_partitioning.remat


def sinusoidal_embedding_init(key, shape, dtype=jnp.float_) -> jax.Array:

~~~

#### 13. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_flax_whisper.py",
 "old": "logger = logging.get_logger(__name__)\n\n\n_CHECKPOINT",
 "new": "logger = logging.get_logger(__name__)\n\n_HIDDEN_STATES_START_POSITION = 1\n\n_CHECKPOINT"
}
~~~

**Result 13**

~~~
Edited src/transformers/models/whisper/modeling_flax_whisper.py (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q -n 4 tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_flax_whisper.py 2>&1 | tail -25; python -m ruff check src/transformers/models/whisper tests/models/whisper; python -m ruff format --check src/transformers/models/whisper tests/models/whisper; python utils/check_copies.py; git status --short",
 "timeout_s": 1800
}
~~~

**Result 14**

~~~
exit code 0, 455.4s
tests/models/whisper/test_modeling_flax_whisper.py: 219 warnings
  /testbed/tests/test_modeling_flax_common.py:795: DeprecationWarning: Please use assertEqual instead.
    self.assertEquals(type_, jnp.float32, msg=f"param {name} is not initialized in fp32.")

tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_encoder_sinusoidal_embed_positions
tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_encoder_sinusoidal_embed_positions
  /testbed/src/transformers/models/whisper/modeling_flax_whisper.py:73: UserWarning: Explicitly requested dtype <class 'jax.numpy.float64'> requested in astype is not available, and will be truncated to dtype float32. To enable more dtypes, set the jax_enable_x64 configuration option or the JAX_ENABLE_X64 shell environment variable. See https://github.com/google/jax#current-gotchas for more.
    return jnp.concatenate([jnp.sin(scaled_time), jnp.cos(scaled_time)], axis=1).astype(dtype)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_feature_extraction
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_text_generation
FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_from_sharded_pt
FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_checkpoint_sharding_from_hub
FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_checkpoint_sharding_local
FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_checkpoint_sharding_from_hub
FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_checkpoint_sharding_local
FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_from_sharded_pt
8 failed, 309 passed, 141 skipped, 287 warnings in 203.02s (0:03:23)
2026-12-23 09:43:51.362589: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 09:43:51.365219: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 09:43:51.413588: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2026-12-23 09:43:54.382670: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
No GPU/TPU found, falling back to CPU. (Set TF_CPP_MIN_LOG_LEVEL=0 and rerun for more info.)
18 files left unchanged
 M setup.py
 M src/transformers/models/whisper/modeling_flax_whisper.py
 M src/transformers/models/whisper/modeling_whisper.py
 M tests/models/whisper/test_modeling_flax_whisper.py
 M tests/models/whisper/test_modeling_whisper.py

~~~

**Assistant**

~~~
The new tests pass. Eight others fail, so I need to know whether that's down to my change.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q -n 4 tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_flax_whisper.py -k \"checkpoint_sharding or from_sharded_pt or pipeline_feature_extraction or pipeline_text_generation\" 2>&1 | grep -E \"^E  |^FAILED|passed|failed\" | cut -c1-250 | sort | uniq -c\necho ==== BASELINE\nmkdir /tmp/base && git archive HEAD src tests setup.py setup.cfg pyproject.toml conftest.py README.md utils | tar x -C /tmp/base; cd /tmp/base; export PYTHONPATH=/tmp/base/src; python -c 'import transformers; print(transformers.__file__)' 2>/dev/null\npython -m pytest -q -n 4 tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_flax_whisper.py -k \"checkpoint_sharding or from_sharded_pt or pipeline_feature_extraction or pipeline_text_generation\" 2>&1 | grep -E \"^FAILED|passed|failed\" | cut -c1-250",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 49.4s
      2                 Will be passed along to the Tokenizer `__init__` method.
      2                 Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
      6                 raise ValueError("Force download failed due to the above error.") from head_call_error
      6         """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
     12         #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
      1 8 failed, 25 warnings in 29.70s
      6 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to False.
      6 E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-WhisperForCausalLM'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sur
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-WhisperModel'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-
      2 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like ArthurZ/flax-tiny-random-bert-sharded is not the path to a directory containing a file named config.json.
      2 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-bert-flax-only is not the path to a directory containing a file named config.json.
      2 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-bert-sharded is not the path to a directory containing a file named config.
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_checkpoint_sharding_from_hub
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_checkpoint_sharding_local
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::FlaxWhisperModelTest::test_from_sharded_pt
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_checkpoint_sharding_from_hub
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_checkpoint_sharding_local
      1 FAILED tests/models/whisper/test_modeling_flax_whisper.py::WhisperEncoderModelTest::test_from_sharded_pt
      1 FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_feature_extraction
      1 FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_text_generation
==== BASELINE
fatal: pathspec 'setup.cfg' did not match any files
/usr/bin/tar: This does not look like a tar archive
/usr/bin/tar: Exiting with failure status due to previous errors
/testbed/src/transformers/__init__.py

~~~

**Assistant**

~~~
`WhisperForAudioClassification` now works with `use_weighted_layer_sum=True` whether `return_dict` is `True`, `False` or left at its default. That means the `return_dict=False` workaround that broke `pipeline` is no longer needed.

**Cause:** the forward pass stacked the encoder's whole output instead of its per-layer hidden states. This crashed with a dict output. With `return_dict=False` it ran, but by default only the last layer went into the sum.

**Fix:** when the option is on, the model always asks the encoder for hidden states and stacks only those, as the Wav2Vec2, Hubert and WavLM classifiers do. `FlaxWhisperForAudioClassification` had the same bug, so I fixed it too. The changes are in `modeling_whisper.py` and `modeling_flax_whisper.py`.

**Behaviour to know about:**
- With the option on, outputs always include `hidden_states`, even if you pass `output_hidden_states=False`, as in the sibling models.
- If you pass your own `encoder_outputs`, they must include the hidden states.
- Models trained with the `return_dict=False` workaround will give different logits, because the sum now covers all layers.

**Tests:** I added tests that compare the logits with a hand-computed weighted sum, covering the `return_dict`, `output_hidden_states` and `output_attentions` settings in PyTorch and Flax. The PyTorch ones also cover precomputed encoder outputs and training gradients. They failed before the fix and pass now.

In the two Whisper test files, 309 tests pass and 8 fail. Those 8 need to download files from the Hugging Face Hub, and there is no network here. I couldn't run the issue's own script for the same reason, so the new tests use a tiny, randomly initialised model instead.

**Not fixed:** the Flax model keeps its layer weights as a fixed uniform constant rather than a trainable parameter. It therefore won't use weights learned in PyTorch, which is a separate problem from this issue.
~~~

Session completed.
