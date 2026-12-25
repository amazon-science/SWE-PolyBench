# huggingface__transformers-28517

Local evaluation result: resolved.

Submitted patch SHA-256: `9dbde1fa3aad024fcf3e1e230fb94f09163cf46bcebc21c65ceed6d9cec74e44`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "load_balancing_loss_func\|router_aux_loss\|aux_loss" --include=*.py src tests | grep -v "switch_transformers\|gptsan\|nllb_moe"; sed -n 70,150p src/transformers/models/mixtral/modeling_mixtral.py; git log --oneline -- src/transformers/models/mixtral tests/models/mixtral
~~~

#### 2. bash

~~~
cd /testbed; sed -n 1215,1380p src/transformers/models/mixtral/modeling_mixtral.py; grep -n "router_logits\|def test_load\|def test_" -n tests/models/mixtral/test_modeling_mixtral.py; sed -n 450,560p tests/models/mixtral/test_modeling_mixtral.py; grep -rn "def load_balancing_loss_func\|def router_z_loss" src
~~~

**Result 1**

~~~
exit code 0, 1.1s
edb170238 SiLU activation wrapper for safe importing (#28509)
ff86bc364 improve dev setup comments and hints (#28495)
735968b61 fix: sampling in flax keeps EOS (#28378)
 M setup.py
src/transformers/models/deta/modeling_deta.py:1817:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/deta/modeling_deta.py:1821:        aux_loss = [
src/transformers/models/deta/modeling_deta.py:1825:        return aux_loss
src/transformers/models/deta/modeling_deta.py:1955:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/mixtral/modeling_mixtral.py:77:def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:
src/transformers/models/mixtral/modeling_mixtral.py:1239:        self.router_aux_loss_coef = config.router_aux_loss_coef
src/transformers/models/mixtral/modeling_mixtral.py:1347:        aux_loss = None
src/transformers/models/mixtral/modeling_mixtral.py:1349:            aux_loss = load_balancing_loss_func(
src/transformers/models/mixtral/modeling_mixtral.py:1353:                loss += self.router_aux_loss_coef * aux_loss
src/transformers/models/mixtral/modeling_mixtral.py:1358:                output = (aux_loss,) + output
src/transformers/models/mixtral/modeling_mixtral.py:1363:            aux_loss=aux_loss,
src/transformers/models/mixtral/configuration_mixtral.py:94:        router_aux_loss_coef (`float`, *optional*, defaults to 0.001):
src/transformers/models/mixtral/configuration_mixtral.py:136:        router_aux_loss_coef=0.001,
src/transformers/models/mixtral/configuration_mixtral.py:162:        self.router_aux_loss_coef = router_aux_loss_coef
src/transformers/models/detr/modeling_detr.py:1491:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/detr/modeling_detr.py:1600:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/detr/modeling_detr.py:1831:                auxiliary_outputs = self.detr._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/yolos/modeling_yolos.py:716:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/yolos/modeling_yolos.py:819:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/table_transformer/modeling_table_transformer.py:1386:    # Copied from transformers.models.detr.modeling_detr.DetrForObjectDetection._set_aux_loss
src/transformers/models/table_transformer/modeling_table_transformer.py:1387:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/table_transformer/modeling_table_transformer.py:1492:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/conditional_detr/modeling_conditional_detr.py:1761:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/conditional_detr/modeling_conditional_detr.py:1884:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/conditional_detr/modeling_conditional_detr.py:2123:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/models/deformable_detr/modeling_deformable_detr.py:1857:    def _set_aux_loss(self, outputs_class, outputs_coord):
src/transformers/models/deformable_detr/modeling_deformable_detr.py:1985:                auxiliary_outputs = self._set_aux_loss(outputs_class, outputs_coord)
src/transformers/modeling_outputs.py:320:        aux_loss (`torch.FloatTensor`, *optional*, returned when `labels` is provided):
src/transformers/modeling_outputs.py:321:            aux_loss for the sparse modules.
src/transformers/modeling_outputs.py:335:    aux_loss: torch.FloatTensor = None
src/transformers/modeling_outputs.py:425:        aux_loss (`torch.FloatTensor`, *optional*, returned when `labels` is provided):
src/transformers/modeling_outputs.py:426:            aux_loss for the sparse modules.
src/transformers/modeling_outputs.py:454:    aux_loss: Optional[torch.FloatTensor] = None
src/transformers/modeling_outputs.py:944:    encoder_aux_loss: torch.FloatTensor = None
src/transformers/modeling_outputs.py:945:    decoder_aux_loss: torch.FloatTensor = None
tests/models/mixtral/test_modeling_mixtral.py:477:        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(2, dtype=torch.float32), rtol=1e-2, atol=1e-2)


logger = logging.get_logger(__name__)

_CONFIG_FOR_DOC = "MixtralConfig"


def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:
    r"""
    Computes auxiliary load balancing loss as in Switch Transformer - implemented in Pytorch.

    See Switch Transformer (https://arxiv.org/abs/2101.03961) for more details. This function implements the loss
    function presented in equations (4) - (6) of the paper. It aims at penalizing cases where the routing between
    experts is too unbalanced.

    Args:
        gate_logits (Union[`torch.Tensor`, Tuple[torch.Tensor]):
            Logits from the `gate`, should be a tuple of model.config.num_hidden_layers tensors of
            shape [batch_size X sequence_length, num_experts].
        num_experts (`int`, *optional*):
            Number of experts

    Returns:
        The auxiliary loss.
    """
    if gate_logits is None or not isinstance(gate_logits, tuple):
        return 0

    if isinstance(gate_logits, tuple):
        compute_device = gate_logits[0].device
        concatenated_gate_logits = torch.cat([layer_gate.to(compute_device) for layer_gate in gate_logits], dim=0)

    routing_weights = torch.nn.functional.softmax(concatenated_gate_logits, dim=-1)

    _, selected_experts = torch.topk(routing_weights, top_k, dim=-1)

    expert_mask = torch.nn.functional.one_hot(selected_experts, num_experts)

    # Compute the percentage of tokens routed to each experts
    tokens_per_expert = torch.mean(expert_mask.float(), dim=0)

    # Compute the average probability of routing to these experts
    router_prob_per_expert = torch.mean(routing_weights, dim=0)

    overall_loss = torch.sum(tokens_per_expert * router_prob_per_expert.unsqueeze(0))
    return overall_loss * num_experts


# Copied from transformers.models.llama.modeling_llama._get_unpad_data
def _get_unpad_data(attention_mask):
    seqlens_in_batch = attention_mask.sum(dim=-1, dtype=torch.int32)
    indices = torch.nonzero(attention_mask.flatten(), as_tuple=False).flatten()
    max_seqlen_in_batch = seqlens_in_batch.max().item()
    cu_seqlens = F.pad(torch.cumsum(seqlens_in_batch, dim=0, dtype=torch.torch.int32), (1, 0))
    return (
        indices,
        cu_seqlens,
        max_seqlen_in_batch,
    )


# Copied from transformers.models.llama.modeling_llama.LlamaRMSNorm with Llama->Mixtral
class MixtralRMSNorm(nn.Module):
    def __init__(self, hidden_size, eps=1e-6):
        """
        MixtralRMSNorm is equivalent to T5LayerNorm
        """
        super().__init__()
        self.weight = nn.Parameter(torch.ones(hidden_size))
        self.variance_epsilon = eps

    def forward(self, hidden_states):
        input_dtype = hidden_states.dtype
        hidden_states = hidden_states.to(torch.float32)
        variance = hidden_states.pow(2).mean(-1, keepdim=True)
        hidden_states = hidden_states * torch.rsqrt(variance + self.variance_epsilon)
        return self.weight * hidden_states.to(input_dtype)


# Copied from transformers.models.llama.modeling_llama.LlamaRotaryEmbedding with Llama->Mixtral
class MixtralRotaryEmbedding(nn.Module):
881e966ac [`chore`] Update warning text, a word was missing (#28017)
dc01cf9c5 Docs: add model paths (#28475)
e768616af Fix load balancing loss func for mixtral (#28256)
4ab5fb894 chore: Fix typo s/exclusivelly/exclusively/ (#28361)
3b7675b2b fix FA2 when using quantization (#28203)
548a8f611 Fix ONNX export for causal LM sequence classifiers by removing reverse indexing (#28144)
f9a98c476 [`Mixtral` & `Mistral`] Add support for sdpa (#28133)
def581ef5 Fix FA2 integration (#28142)
4a04b4ccc [`Mixtral`] Fix loss + nits (#28115)
d269c4b2d [`Mixtral`] update conversion script to reflect new changes (#28068)
e737446ee [`Modeling` / `Mixtral`] Fix GC + PEFT issues with Mixtral (#28061)
388fd314d Generate: Mistral/Mixtral FA2 cache fix when going beyond the context window (#28037)
680c610f9 Hot-fix-mixstral-loss (#27948)
54d0b1c27 [`Mixtral`] Change mistral op order (#27955)
accccdd00 [`Add Mixtral`] Adds support for the Mixtral MoE (#27942)

~~~

**Result 2**

~~~
exit code 0, 0.3s

        if not return_dict:
            return tuple(
                v
                for v in [hidden_states, next_cache, all_hidden_states, all_self_attns, all_router_logits]
                if v is not None
            )
        return MoeModelOutputWithPast(
            last_hidden_state=hidden_states,
            past_key_values=next_cache,
            hidden_states=all_hidden_states,
            attentions=all_self_attns,
            router_logits=all_router_logits,
        )


class MixtralForCausalLM(MixtralPreTrainedModel):
    _tied_weights_keys = ["lm_head.weight"]

    def __init__(self, config):
        super().__init__(config)
        self.model = MixtralModel(config)
        self.vocab_size = config.vocab_size
        self.lm_head = nn.Linear(config.hidden_size, config.vocab_size, bias=False)
        self.router_aux_loss_coef = config.router_aux_loss_coef
        self.num_experts = config.num_local_experts
        self.num_experts_per_tok = config.num_experts_per_tok
        # Initialize weights and apply final processing
        self.post_init()

    def get_input_embeddings(self):
        return self.model.embed_tokens

    def set_input_embeddings(self, value):
        self.model.embed_tokens = value

    def get_output_embeddings(self):
        return self.lm_head

    def set_output_embeddings(self, new_embeddings):
        self.lm_head = new_embeddings

    def set_decoder(self, decoder):
        self.model = decoder

    def get_decoder(self):
        return self.model

    @add_start_docstrings_to_model_forward(MIXTRAL_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=MoeCausalLMOutputWithPast, config_class=_CONFIG_FOR_DOC)
    # Ignore copy
    def forward(
        self,
        input_ids: torch.LongTensor = None,
        attention_mask: Optional[torch.Tensor] = None,
        position_ids: Optional[torch.LongTensor] = None,
        past_key_values: Optional[List[torch.FloatTensor]] = None,
        inputs_embeds: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.LongTensor] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        output_router_logits: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, MoeCausalLMOutputWithPast]:
        r"""
        Args:
            labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
                Labels for computing the masked language modeling loss. Indices should either be in `[0, ...,
                config.vocab_size]` or -100 (see `input_ids` docstring). Tokens with indices set to `-100` are ignored
                (masked), the loss is only computed for the tokens with labels in `[0, ..., config.vocab_size]`.

        Returns:

        Example:

        ```python
        >>> from transformers import AutoTokenizer, MixtralForCausalLM

        >>> model = MixtralForCausalLM.from_pretrained("mistralai/Mixtral-8x7B-v0.1")
        >>> tokenizer = AutoTokenizer.from_pretrained("mistralai/Mixtral-8x7B-v0.1")

        >>> prompt = "Hey, are you conscious? Can you talk to me?"
        >>> inputs = tokenizer(prompt, return_tensors="pt")

        >>> # Generate
        >>> generate_ids = model.generate(inputs.input_ids, max_length=30)
        >>> tokenizer.batch_decode(generate_ids, skip_special_tokens=True, clean_up_tokenization_spaces=False)[0]
        "Hey, are you conscious? Can you talk to me?\nI'm not conscious, but I can talk to you."
        ```"""

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_router_logits = (
            output_router_logits if output_router_logits is not None else self.config.output_router_logits
        )

        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # decoder outputs consists of (dec_features, layer_state, dec_hidden, dec_attn)
        outputs = self.model(
            input_ids=input_ids,
            attention_mask=attention_mask,
            position_ids=position_ids,
            past_key_values=past_key_values,
            inputs_embeds=inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            output_router_logits=output_router_logits,
            return_dict=return_dict,
        )

        hidden_states = outputs[0]
        logits = self.lm_head(hidden_states)
        logits = logits.float()

        loss = None
        if labels is not None:
            # Shift so that tokens < n predict n
            shift_logits = logits[..., :-1, :].contiguous()
            shift_labels = labels[..., 1:].contiguous()
            # Flatten the tokens
            loss_fct = CrossEntropyLoss()
            shift_logits = shift_logits.view(-1, self.config.vocab_size)
            shift_labels = shift_labels.view(-1)
            # Enable model parallelism
            shift_labels = shift_labels.to(shift_logits.device)
            loss = loss_fct(shift_logits, shift_labels)

        aux_loss = None
        if output_router_logits:
            aux_loss = load_balancing_loss_func(
                outputs.router_logits if return_dict else outputs[-1], self.num_experts, self.num_experts_per_tok
            )
            if labels is not None:
                loss += self.router_aux_loss_coef * aux_loss

        if not return_dict:
            output = (logits,) + outputs[1:]
            if output_router_logits:
                output = (aux_loss,) + output
            return (loss,) + output if loss is not None else output

        return MoeCausalLMOutputWithPast(
            loss=loss,
            aux_loss=aux_loss,
            logits=logits,
            past_key_values=outputs.past_key_values,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
            router_logits=outputs.router_logits,
        )

    def prepare_inputs_for_generation(
        self, input_ids, past_key_values=None, attention_mask=None, inputs_embeds=None, **kwargs
    ):
        # Omit tokens covered by past_key_values
        if past_key_values is not None:
            if isinstance(past_key_values, Cache):
                cache_length = past_key_values.get_seq_length()
                past_length = past_key_values.seen_tokens
                max_cache_length = past_key_values.get_max_length()
            else:
312:    def test_config(self):
315:    def test_model(self):
319:    def test_model_various_embeddings(self):
325:    def test_Mixtral_sequence_classification_model(self):
338:    def test_Mixtral_sequence_classification_model_for_single_label(self):
351:    def test_Mixtral_sequence_classification_model_for_multi_label(self):
367:    def test_save_load_fast_init_from_base(self):
371:    def test_past_key_values_format(self):
378:    def test_flash_attn_2_generate_padding_right(self):
412:    def test_flash_attn_2_generate_use_cache(self):
457:    def test_flash_attn_2_inference_padding_right(self):
461:    def test_load_balancing_loss(self):
469:        config.output_router_logits = True
476:        self.assertEqual(result.router_logits[0].shape, (91, config.num_local_experts))
484:    def test_small_model_logits(self):
505:    def test_small_model_logits_batched(self):
                    use_cache=True,
                )

    @require_flash_attn
    @require_torch_gpu
    @pytest.mark.flash_attn_test
    @slow
    def test_flash_attn_2_inference_padding_right(self):
        self.skipTest("Mixtral flash attention does not support right padding")

    # Ignore copy
    def test_load_balancing_loss(self):
        r"""
        Let's make sure we can actually compute the loss and do a backward on it.
        """

        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.num_labels = 3
        config.num_local_experts = 8
        config.output_router_logits = True
        input_ids = input_dict["input_ids"]
        attention_mask = input_ids.ne(1).to(torch_device)
        model = MixtralForCausalLM(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask)
        self.assertEqual(result.router_logits[0].shape, (91, config.num_local_experts))
        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(2, dtype=torch.float32), rtol=1e-2, atol=1e-2)


@require_torch
class MixtralIntegrationTest(unittest.TestCase):
    @slow
    @require_torch_gpu
    def test_small_model_logits(self):
        model_id = "hf-internal-testing/Mixtral-tiny"
        dummy_input = torch.LongTensor([[0, 1, 0], [0, 1, 0]]).to(torch_device)

        model = MixtralForCausalLM.from_pretrained(model_id, torch_dtype=torch.bfloat16, low_cpu_mem_usage=True).to(
            torch_device
        )
        # TODO: might need to tweak it in case the logits do not match on our daily runners
        # these logits have been obtained with the original megablocks impelmentation.
        EXPECTED_LOGITS = torch.Tensor(
            [[0.1670, 0.1620, 0.6094], [-0.8906, -0.1588, -0.6060], [0.1572, 0.1290, 0.7246]]
        ).to(torch_device)

        with torch.no_grad():
            logits = model(dummy_input).logits

        torch.testing.assert_close(logits[0, :3, :3].half(), EXPECTED_LOGITS, atol=1e-3, rtol=1e-3)
        torch.testing.assert_close(logits[1, :3, :3].half(), EXPECTED_LOGITS, atol=1e-3, rtol=1e-3)

    @slow
    # @require_torch_gpu
    def test_small_model_logits_batched(self):
        model_id = "hf-internal-testing/Mixtral-tiny"
        dummy_input = torch.LongTensor([[0, 0, 0, 0, 0, 0, 1, 2, 3], [1, 1, 2, 3, 4, 5, 6, 7, 8]]).to(torch_device)
        attention_mask = dummy_input.ne(0).to(torch.long)

        model = MixtralForCausalLM.from_pretrained(model_id, torch_dtype=torch.bfloat16, low_cpu_mem_usage=True).to(
            torch_device
        )

        # TODO: might need to tweak it in case the logits do not match on our daily runners
        EXPECTED_LOGITS_LEFT = torch.Tensor(
            [[0.1750, 0.0537, 0.7007], [0.1750, 0.0537, 0.7007], [0.1750, 0.0537, 0.7007]],
        )

        # logits[0, -3:, -3:].half()
        EXPECTED_LOGITS_LEFT_UNPADDED = torch.Tensor(
            [[0.2212, 0.5200, -0.3816], [0.8213, -0.2313, 0.6069], [0.2664, -0.7090, 0.2468]],
        )

        # logits[1, -3:, -3:].half()
        EXPECTED_LOGITS_RIGHT_UNPADDED = torch.Tensor(
            [[0.2205, 0.1232, -0.1611], [-0.3484, 0.3030, -1.0312], [0.0742, 0.7930, 0.7969]]
        )

        with torch.no_grad():
            logits = model(dummy_input, attention_mask=attention_mask).logits

        torch.testing.assert_close(logits[0, :3, :3].half(), EXPECTED_LOGITS_LEFT, atol=1e-3, rtol=1e-3)
        torch.testing.assert_close(logits[0, -3:, -3:].half(), EXPECTED_LOGITS_LEFT_UNPADDED, atol=1e-3, rtol=1e-3)
        torch.testing.assert_close(logits[1, -3:, -3:].half(), EXPECTED_LOGITS_RIGHT_UNPADDED, atol=1e-3, rtol=1e-3)
src/transformers/models/mixtral/modeling_mixtral.py:77:def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:
src/transformers/models/gptsan_japanese/modeling_gptsan_japanese.py:54:def router_z_loss_func(router_logits: torch.Tensor) -> float:
src/transformers/models/gptsan_japanese/modeling_gptsan_japanese.py:75:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
src/transformers/models/nllb_moe/modeling_nllb_moe.py:96:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
src/transformers/models/switch_transformers/modeling_switch_transformers.py:71:def router_z_loss_func(router_logits: torch.Tensor) -> float:
src/transformers/models/switch_transformers/modeling_switch_transformers.py:91:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:

~~~

**Assistant**

~~~
The existing test only checks the shape and one value, so I'll add the padding cases first. I'm also checking which mask forms the model accepts.
~~~

#### 3. bash

~~~
cd /testbed; sed -n 1085,1165p src/transformers/models/mixtral/modeling_mixtral.py; sed -n 290,345p src/transformers/modeling_attn_mask_utils.py; sed -n 15,60p tests/models/mixtral/test_modeling_mixtral.py; grep -n "attention_mask (" -A12 src/transformers/models/mixtral/modeling_mixtral.py; sed -n 1370,1440p src/transformers/models/mixtral/modeling_mixtral.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
        )
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        use_cache = use_cache if use_cache is not None else self.config.use_cache

        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # retrieve input_ids and inputs_embeds
        if input_ids is not None and inputs_embeds is not None:
            raise ValueError("You cannot specify both decoder_input_ids and decoder_inputs_embeds at the same time")
        elif input_ids is not None:
            batch_size, seq_length = input_ids.shape
        elif inputs_embeds is not None:
            batch_size, seq_length, _ = inputs_embeds.shape
        else:
            raise ValueError("You have to specify either decoder_input_ids or decoder_inputs_embeds")

        past_key_values_length = 0

        if self.gradient_checkpointing and self.training:
            if use_cache:
                logger.warning_once(
                    "`use_cache=True` is incompatible with gradient checkpointing. Setting `use_cache=False`..."
                )
                use_cache = False

        if use_cache:
            use_legacy_cache = not isinstance(past_key_values, Cache)
            if use_legacy_cache:
                past_key_values = DynamicCache.from_legacy_cache(past_key_values)
            past_key_values_length = past_key_values.get_usable_length(seq_length)

        if position_ids is None:
            device = input_ids.device if input_ids is not None else inputs_embeds.device
            position_ids = torch.arange(
                past_key_values_length, seq_length + past_key_values_length, dtype=torch.long, device=device
            )
            position_ids = position_ids.unsqueeze(0).view(-1, seq_length)
        else:
            position_ids = position_ids.view(-1, seq_length).long()

        if inputs_embeds is None:
            inputs_embeds = self.embed_tokens(input_ids)

        if attention_mask is not None and self._attn_implementation == "flash_attention_2" and use_cache:
            is_padding_right = attention_mask[:, -1].sum().item() != batch_size
            if is_padding_right:
                raise ValueError(
                    "You are attempting to perform batched generation with padding_side='right'"
                    " this may lead to unexpected behaviour for Flash Attention version of Mixtral. Make sure to "
                    " call `tokenizer.padding_side  = 'left'` before tokenizing the input. "
                )

        if self._attn_implementation == "flash_attention_2":
            # 2d mask is passed through the layers
            attention_mask = attention_mask if (attention_mask is not None and 0 in attention_mask) else None
        elif self._attn_implementation == "sdpa" and not output_attentions:
            # output_attentions=True can not be supported when using SDPA, and we fall back on
            # the manual implementation that requires a 4D causal mask in all cases.
            attention_mask = _prepare_4d_causal_attention_mask_for_sdpa(
                attention_mask,
                (batch_size, seq_length),
                inputs_embeds,
                past_key_values_length,
            )
        else:
            # 4d mask is passed through the layers
            attention_mask = _prepare_4d_causal_attention_mask(
                attention_mask,
                (batch_size, seq_length),
                inputs_embeds,
                past_key_values_length,
                sliding_window=self.config.sliding_window,
            )

        hidden_states = inputs_embeds

        # decoder layers
        all_hidden_states = () if output_hidden_states else None
        all_self_attns = () if output_attentions else None
            A 2D attention mask of shape `(batch_size, key_value_length)`
        input_shape (`tuple(int)` or `list(int)` or `torch.Size`):
            The input shape should be a tuple that defines `(batch_size, query_length)`.
        inputs_embeds (`torch.Tensor`):
            The embedded inputs as a torch Tensor.
        past_key_values_length (`int`):
            The length of the key value cache.
        sliding_window (`int`, *optional*):
            If the model uses windowed attention, a sliding window should be passed.
    """
    attn_mask_converter = AttentionMaskConverter(is_causal=True, sliding_window=sliding_window)

    key_value_length = input_shape[-1] + past_key_values_length

    # 4d mask is passed through the layers
    if attention_mask is not None and len(attention_mask.shape) == 2:
        attention_mask = attn_mask_converter.to_4d(
            attention_mask, input_shape[-1], key_value_length=key_value_length, dtype=inputs_embeds.dtype
        )
    elif attention_mask is not None and len(attention_mask.shape) == 4:
        expected_shape = (input_shape[0], 1, input_shape[1], key_value_length)
        if tuple(attention_mask.shape) != expected_shape:
            raise ValueError(
                f"Incorrect 4D attention_mask shape: {tuple(attention_mask.shape)}; expected: {expected_shape}."
            )
        else:
            # if the 4D mask has correct shape - invert it and fill with negative infinity
            inverted_mask = 1.0 - attention_mask
            attention_mask = inverted_mask.masked_fill(
                inverted_mask.to(torch.bool), torch.finfo(inputs_embeds.dtype).min
            )
    else:
        attention_mask = attn_mask_converter.to_causal_4d(
            input_shape[0], input_shape[-1], key_value_length, dtype=inputs_embeds.dtype, device=inputs_embeds.device
        )

    return attention_mask


# Adapted from _prepare_4d_causal_attention_mask
def _prepare_4d_causal_attention_mask_for_sdpa(
    attention_mask: Optional[torch.Tensor],
    input_shape: Union[torch.Size, Tuple, List],
    inputs_embeds: torch.Tensor,
    past_key_values_length: int,
    sliding_window: Optional[int] = None,
):
    """
    Prepares the correct `attn_mask` argument to be used by `torch.nn.functional.scaled_dot_product_attention`.

    In case no token is masked in the `attention_mask` argument, we simply set it to `None` for the cases `query_length == 1` and
    `key_value_length == query_length`, and rely instead on SDPA `is_causal` argument to use causal/non-causal masks,
    allowing to dispatch to the flash attention kernel (that can otherwise not be used if a custom `attn_mask` is passed).
    """
    attn_mask_converter = AttentionMaskConverter(is_causal=True, sliding_window=sliding_window)

""" Testing suite for the PyTorch Mixtral model. """


import tempfile
import unittest

import pytest

from transformers import MixtralConfig, is_torch_available
from transformers.testing_utils import (
    require_flash_attn,
    require_torch,
    require_torch_gpu,
    slow,
    torch_device,
)

from ...generation.test_utils import GenerationTesterMixin
from ...test_configuration_common import ConfigTester
from ...test_modeling_common import ModelTesterMixin, ids_tensor
from ...test_pipeline_mixin import PipelineTesterMixin


if is_torch_available():
    import torch

    from transformers import MixtralForCausalLM, MixtralForSequenceClassification, MixtralModel


class MixtralModelTester:
    # Copied from tests.models.mistral.test_modeling_mistral.MistralModelTester.__init__
    def __init__(
        self,
        parent,
        batch_size=13,
        seq_length=7,
        is_training=True,
        use_input_mask=True,
        use_token_type_ids=False,
        use_labels=True,
        vocab_size=99,
        hidden_size=32,
        num_hidden_layers=2,
        num_attention_heads=4,
        num_key_value_heads=2,
        intermediate_size=37,
539:            attention_mask (`torch.Tensor`):
540-                The padding mask - corresponds to a tensor of size `(batch_size, seq_len)` where 0 stands for the
541-                position of padding tokens and 1 for the position of non-padding tokens.
542-            dropout (`int`, *optional*):
543-                Attention dropout
544-            softmax_scale (`float`, *optional*):
545-                The scaling of QK^T before applying softmax. Default to 1 / sqrt(head_dim)
546-            use_sliding_windows (`bool`, *optional*):
547-                Whether to activate sliding window attention.
548-        """
549-        if not self._flash_attn_uses_top_left_mask:
550-            causal = self.is_causal
551-        else:
--
872:            attention_mask (`torch.FloatTensor`, *optional*): attention mask of size
873-                `(batch, sequence_length)` where padding elements are indicated by 0.
874-            past_key_value (`Tuple(torch.FloatTensor)`, *optional*): cached past key and value projection states
875-            output_attentions (`bool`, *optional*):
876-                Whether or not to return the attentions tensors of all attention layers. See `attentions` under
877-                returned tensors for more detail.
878-            output_router_logits (`bool`, *optional*):
879-                Whether or not to return the logits of all the routers. They are useful for computing the router loss, and
880-                should not be returned during inference.
881-            use_cache (`bool`, *optional*):
882-                If set to `True`, `past_key_values` key value states are returned and can be used to speed up decoding
883-                (see `past_key_values`).
884-        """
--
975:        attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):
976-            Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:
977-
978-            - 1 for tokens that are **not masked**,
979-            - 0 for tokens that are **masked**.
980-
981-            [What are attention masks?](../glossary#attention-mask)
982-
983-            Indices can be obtained using [`AutoTokenizer`]. See [`PreTrainedTokenizer.encode`] and
984-            [`PreTrainedTokenizer.__call__`] for details.
985-
986-            If `past_key_values` is used, optionally only the last `decoder_input_ids` have to be input (see
987-            `past_key_values`).

    def prepare_inputs_for_generation(
        self, input_ids, past_key_values=None, attention_mask=None, inputs_embeds=None, **kwargs
    ):
        # Omit tokens covered by past_key_values
        if past_key_values is not None:
            if isinstance(past_key_values, Cache):
                cache_length = past_key_values.get_seq_length()
                past_length = past_key_values.seen_tokens
                max_cache_length = past_key_values.get_max_length()
            else:
                cache_length = past_length = past_key_values[0][0].shape[2]
                max_cache_length = None

            # Keep only the unprocessed tokens:
            # 1 - If the length of the attention_mask exceeds the length of input_ids, then we are in a setting where
            # some of the inputs are exclusively passed as part of the cache (e.g. when passing input_embeds as
            # input)
            if attention_mask is not None and attention_mask.shape[1] > input_ids.shape[1]:
                input_ids = input_ids[:, -(attention_mask.shape[1] - past_length) :]
            # 2 - If the past_length is smaller than input_ids', then input_ids holds all input tokens. We can discard
            # input_ids based on the past_length.
            elif past_length < input_ids.shape[1]:
                input_ids = input_ids[:, past_length:]
            # 3 - Otherwise (past_length >= input_ids.shape[1]), let's assume input_ids only has unprocessed tokens.

            # If we are about to go beyond the maximum cache length, we need to crop the input attention mask.
            if (
                max_cache_length is not None
                and attention_mask is not None
                and cache_length + input_ids.shape[1] > max_cache_length
            ):
                attention_mask = attention_mask[:, -max_cache_length:]

        position_ids = kwargs.get("position_ids", None)
        if attention_mask is not None and position_ids is None:
            # create position_ids on the fly for batch generation
            position_ids = attention_mask.long().cumsum(-1) - 1
            position_ids.masked_fill_(attention_mask == 0, 1)
            if past_key_values:
                position_ids = position_ids[:, -input_ids.shape[1] :]

        # if `inputs_embeds` are passed, we only want to use them in the 1st generation step
        if inputs_embeds is not None and past_key_values is None:
            model_inputs = {"inputs_embeds": inputs_embeds}
        else:
            model_inputs = {"input_ids": input_ids}

        model_inputs.update(
            {
                "position_ids": position_ids,
                "past_key_values": past_key_values,
                "use_cache": kwargs.get("use_cache"),
                "attention_mask": attention_mask,
            }
        )
        return model_inputs

    @staticmethod
    def _reorder_cache(past_key_values, beam_idx):
        reordered_past = ()
        for layer_past in past_key_values:
            reordered_past += (
                tuple(past_state.index_select(0, beam_idx.to(past_state.device)) for past_state in layer_past),
            )
        return reordered_past


@add_start_docstrings(
    """
    The Mixtral Model transformer with a sequence classification head on top (linear layer).

~~~

#### 4. edit

~~~
{
 "path": "/testbed/tests/models/mixtral/test_modeling_mixtral.py",
 "old": "        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(2, dtype=torch.float32), rtol=1e-2, atol=1e-2)\n\n",
 "new": "        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(2, dtype=torch.float32), rtol=1e-2, atol=1e-2)\n\n        # Adding padding tokens must not change the loss, on either side and for tuple outputs too\n        input_ids = input_ids.clamp(min=2)\n        result = model(input_ids)\n        pad_length = 1000\n        padding_block = torch.ones(input_ids.shape[0], pad_length, dtype=input_ids.dtype, device=torch_device)\n        for blocks in [(padding_block, input_ids), (input_ids, padding_block)]:\n            padded_input_ids = torch.cat(blocks, dim=1)\n            padded_attention_mask = padded_input_ids.ne(1)\n            for mask in [padded_attention_mask, padded_attention_mask.long()]:\n                padded_result = model(padded_input_ids, attention_mask=mask)\n                torch.testing.assert_close(result.aux_loss, padded_result.aux_loss, rtol=1e-4, atol=1e-4)\n            tuple_result = model(padded_input_ids, attention_mask=padded_attention_mask, return_dict=False)\n            torch.testing.assert_close(result.aux_loss, tuple_result[0], rtol=1e-4, atol=1e-4)\n\n            # Without a mask the padding tokens are counted\n            include_padding_result = model(padded_input_ids)\n            self.assertNotAlmostEqual(include_padding_result.aux_loss.item(), result.aux_loss.item())\n\n    # Ignore copy\n    def test_load_balancing_loss_with_past_key_values(self):\n        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.output_router_logits = True\n        input_ids = input_dict[\"input_ids\"]\n        attention_mask = torch.ones_like(input_ids)\n        attention_mask[0, :2] = 0\n        model = MixtralForCausalLM(config).to(torch_device).eval()\n        past_key_values = model(input_ids[:, :-3], attention_mask=attention_mask[:, :-3]).past_key_values\n        # the mask covers the cached tokens as well, the router logits only cover the new ones\n        result = model(input_ids[:, -3:], attention_mask=attention_mask, past_key_values=past_key_values)\n        expected = load_balancing_loss_func(\n            result.router_logits, config.num_local_experts, config.num_experts_per_tok\n        )\n        torch.testing.assert_close(result.aux_loss, expected)\n\n    # Ignore copy\n    def test_load_balancing_loss_func_attention_mask(self):\n        batch_size, seq_length, num_experts = 2, 5, 4\n        gate_logits = tuple(torch.randn(batch_size * seq_length, num_experts, device=torch_device) for _ in range(3))\n        attention_mask = torch.tensor([[0, 0, 1, 1, 1], [1, 1, 1, 1, 0]], device=torch_device)\n\n        for top_k in [1, 2]:\n            unpadded = tuple(layer[attention_mask.flatten().bool()] for layer in gate_logits)\n            expected = load_balancing_loss_func(unpadded, num_experts, top_k)\n            loss = load_balancing_loss_func(gate_logits, num_experts, top_k, attention_mask=attention_mask)\n            torch.testing.assert_close(loss, expected)\n\n            # no padding: same as no mask\n            expected = load_balancing_loss_func(gate_logits, num_experts, top_k)\n            loss = load_balancing_loss_func(\n                gate_logits, num_experts, top_k, attention_mask=torch.ones_like(attention_mask)\n            )\n            torch.testing.assert_close(loss, expected)\n\n        self.assertEqual(load_balancing_loss_func(None, num_experts, 2, attention_mask=attention_mask), 0)\n\n"
}
~~~

**Result 4**

~~~
Edited /testbed/tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Solver note**

~~~
The model also accepts 4D attention masks, which don't carry padding information, so I'm adding a test case for them plus the missing import, then checking that the tests fail for the right reason.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/models/mixtral/test_modeling_mixtral.py",
 "old": "    from transformers import MixtralForCausalLM, MixtralForSequenceClassification, MixtralModel\n",
 "new": "    from transformers import MixtralForCausalLM, MixtralForSequenceClassification, MixtralModel\n    from transformers.models.mixtral.modeling_mixtral import load_balancing_loss_func\n"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/models/mixtral/test_modeling_mixtral.py",
 "old": "    # Ignore copy\n    def test_load_balancing_loss_func_attention_mask(self):",
 "new": "    # Ignore copy\n    def test_load_balancing_loss_with_4d_attention_mask(self):\n        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.output_router_logits = True\n        input_ids = input_dict[\"input_ids\"]\n        batch_size, seq_length = input_ids.shape\n        causal_mask = torch.ones(seq_length, seq_length, device=torch_device).tril()\n        causal_mask = causal_mask[None, None].expand(batch_size, 1, -1, -1)\n        model = MixtralForCausalLM(config).to(torch_device).eval()\n        # a causal 4D mask is what the model builds when there is no mask\n        result = model(input_ids, attention_mask=causal_mask)\n        torch.testing.assert_close(result.aux_loss, model(input_ids).aux_loss)\n\n    # Ignore copy\n    def test_load_balancing_loss_func_attention_mask(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed; python -c 'import transformers; print(transformers.__file__)'; python -m pytest tests/models/mixtral -q -k load_balancing 2>&1 | grep -v Warning | tail -40
~~~

**Result 7**

~~~
exit code 0, 27.5s
/testbed/src/transformers/__init__.py
E               AssertionError: Scalars are not close!
E
E               Expected 2.099837064743042 but got 2.0024731159210205.
E               Absolute difference: 0.09736394882202148 (up to 0.0001 allowed)
E               Relative difference: 0.04636738271592322 (up to 0.0001 allowed)

tests/models/mixtral/test_modeling_mixtral.py:490: AssertionError
________ MixtralModelTest.test_load_balancing_loss_func_attention_mask _________

self = <tests.models.mixtral.test_modeling_mixtral.MixtralModelTest testMethod=test_load_balancing_loss_func_attention_mask>

    def test_load_balancing_loss_func_attention_mask(self):
        batch_size, seq_length, num_experts = 2, 5, 4
        gate_logits = tuple(torch.randn(batch_size * seq_length, num_experts, device=torch_device) for _ in range(3))
        attention_mask = torch.tensor([[0, 0, 1, 1, 1], [1, 1, 1, 1, 0]], device=torch_device)

        for top_k in [1, 2]:
            unpadded = tuple(layer[attention_mask.flatten().bool()] for layer in gate_logits)
            expected = load_balancing_loss_func(unpadded, num_experts, top_k)
>           loss = load_balancing_loss_func(gate_logits, num_experts, top_k, attention_mask=attention_mask)
E           TypeError: load_balancing_loss_func() got an unexpected keyword argument 'attention_mask'

tests/models/mixtral/test_modeling_mixtral.py:536: TypeError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

src/transformers/deepspeed.py:23
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/mixtral/test_modeling_mixtral.py::MixtralModelTest::test_load_balancing_loss
FAILED tests/models/mixtral/test_modeling_mixtral.py::MixtralModelTest::test_load_balancing_loss_func_attention_mask
2 failed, 2 passed, 137 deselected, 4 warnings in 10.60s

~~~

**Assistant**

~~~
The failures are the ones the issue describes. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:",
 "new": "def load_balancing_loss_func(\n    gate_logits: torch.Tensor,\n    num_experts: torch.Tensor = None,\n    top_k=2,\n    attention_mask: Optional[torch.Tensor] = None,\n) -> float:"
}
~~~

**Result 8**

~~~
Edited /testbed/src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "            Number of experts\n\n    Returns:\n        The auxiliary loss.",
 "new": "            Number of experts\n        top_k (`int`, *optional*, defaults to 2):\n            Number of experts each token is routed to.\n        attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):\n            Padding mask (1 for tokens to keep, 0 for padding tokens). Padding tokens are excluded from the loss. If it\n            is longer than the sequence covered by `gate_logits` (e.g. when `past_key_values` are used), only the last\n            positions are used. Masks that are not 2D do not identify padding tokens and are ignored.\n\n    Returns:\n        The auxiliary loss."
}
~~~

**Result 9**

~~~
Edited /testbed/src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "    # Compute the percentage of tokens routed to each experts\n    tokens_per_expert = torch.mean(expert_mask.float(), dim=0)\n\n    # Compute the average probability of routing to these experts\n    router_prob_per_expert = torch.mean(routing_weights, dim=0)\n",
 "new": "    if attention_mask is None or attention_mask.dim() != 2:\n        # Compute the percentage of tokens routed to each experts\n        tokens_per_expert = torch.mean(expert_mask.float(), dim=0)\n\n        # Compute the average probability of routing to these experts\n        router_prob_per_expert = torch.mean(routing_weights, dim=0)\n    else:\n        # The mask also covers the cached tokens, while the gate logits only cover the current ones\n        sequence_length = gate_logits[0].shape[0] // attention_mask.shape[0]\n        token_weights = attention_mask[:, -sequence_length:].reshape(-1).to(compute_device, torch.float32)\n        # Every layer routes the same tokens\n        token_weights = token_weights.repeat(len(gate_logits))\n        num_tokens = token_weights.sum().clamp(min=1)\n\n        # Same averages as above, taken over the non-padding tokens only\n        tokens_per_expert = torch.sum(expert_mask * token_weights[:, None, None], dim=0) / num_tokens\n        router_prob_per_expert = torch.sum(routing_weights * token_weights[:, None], dim=0) / num_tokens\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "                outputs.router_logits if return_dict else outputs[-1], self.num_experts, self.num_experts_per_tok\n            )",
 "new": "                outputs.router_logits if return_dict else outputs[-1],\n                self.num_experts,\n                self.num_experts_per_tok,\n                attention_mask,\n            )"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; for i in 1 2 3; do python -m pytest tests/models/mixtral -q -k load_balancing 2>&1 | tail -4; done; python -m pytest tests/models/mixtral -q -n 4 2>&1 | tail -6; ruff check src/transformers/models/mixtral tests/models/mixtral; ruff format --check src/transformers/models/mixtral tests/models/mixtral; python utils/check_copies.py; git diff src",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 311.5s
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
4 passed, 137 deselected, 4 warnings in 10.34s
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
4 passed, 137 deselected, 4 warnings in 9.40s
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
4 passed, 137 deselected, 4 warnings in 9.94s
91 passed, 50 skipped, 35 warnings in 47.17s
2026-12-23 09:36:58.243497: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 09:36:58.244632: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 09:36:58.275788: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2026-12-23 09:36:59.939253: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
No GPU/TPU found, falling back to CPU. (Set TF_CPP_MIN_LOG_LEVEL=0 and rerun for more info.)
Would reformat: tests/models/mixtral/test_modeling_mixtral.py
1 file would be reformatted, 5 files left unchanged
diff --git a/src/transformers/models/mixtral/modeling_mixtral.py b/src/transformers/models/mixtral/modeling_mixtral.py
index 99bd28208..04b8e73fd 100644
--- a/src/transformers/models/mixtral/modeling_mixtral.py
+++ b/src/transformers/models/mixtral/modeling_mixtral.py
@@ -74,7 +74,12 @@ logger = logging.get_logger(__name__)
 _CONFIG_FOR_DOC = "MixtralConfig"


-def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:
+def load_balancing_loss_func(
+    gate_logits: torch.Tensor,
+    num_experts: torch.Tensor = None,
+    top_k=2,
+    attention_mask: Optional[torch.Tensor] = None,
+) -> float:
     r"""
     Computes auxiliary load balancing loss as in Switch Transformer - implemented in Pytorch.

@@ -88,6 +93,12 @@ def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tenso
             shape [batch_size X sequence_length, num_experts].
         num_experts (`int`, *optional*):
             Number of experts
+        top_k (`int`, *optional*, defaults to 2):
+            Number of experts each token is routed to.
+        attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):
+            Padding mask (1 for tokens to keep, 0 for padding tokens). Padding tokens are excluded from the loss. If it
+            is longer than the sequence covered by `gate_logits` (e.g. when `past_key_values` are used), only the last
+            positions are used. Masks that are not 2D do not identify padding tokens and are ignored.

     Returns:
         The auxiliary loss.
@@ -105,11 +116,23 @@ def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tenso

     expert_mask = torch.nn.functional.one_hot(selected_experts, num_experts)

-    # Compute the percentage of tokens routed to each experts
-    tokens_per_expert = torch.mean(expert_mask.float(), dim=0)
+    if attention_mask is None or attention_mask.dim() != 2:
+        # Compute the percentage of tokens routed to each experts
+        tokens_per_expert = torch.mean(expert_mask.float(), dim=0)
+
+        # Compute the average probability of routing to these experts
+        router_prob_per_expert = torch.mean(routing_weights, dim=0)
+    else:
+        # The mask also covers the cached tokens, while the gate logits only cover the current ones
+        sequence_length = gate_logits[0].shape[0] // attention_mask.shape[0]
+        token_weights = attention_mask[:, -sequence_length:].reshape(-1).to(compute_device, torch.float32)
+        # Every layer routes the same tokens
+        token_weights = token_weights.repeat(len(gate_logits))
+        num_tokens = token_weights.sum().clamp(min=1)

-    # Compute the average probability of routing to these experts
-    router_prob_per_expert = torch.mean(routing_weights, dim=0)
+        # Same averages as above, taken over the non-padding tokens only
+        tokens_per_expert = torch.sum(expert_mask * token_weights[:, None, None], dim=0) / num_tokens
+        router_prob_per_expert = torch.sum(routing_weights * token_weights[:, None], dim=0) / num_tokens

     overall_loss = torch.sum(tokens_per_expert * router_prob_per_expert.unsqueeze(0))
     return overall_loss * num_experts
@@ -1347,7 +1370,10 @@ class MixtralForCausalLM(MixtralPreTrainedModel):
         aux_loss = None
         if output_router_logits:
             aux_loss = load_balancing_loss_func(
-                outputs.router_logits if return_dict else outputs[-1], self.num_experts, self.num_experts_per_tok
+                outputs.router_logits if return_dict else outputs[-1],
+                self.num_experts,
+                self.num_experts_per_tok,
+                attention_mask,
             )
             if labels is not None:
                 loss += self.router_aux_loss_coef * aux_loss

~~~

**Assistant**

~~~
Everything passes. One formatting nit is left in my test file.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/models/mixtral/test_modeling_mixtral.py",
 "old": "        expected = load_balancing_loss_func(\n            result.router_logits, config.num_local_experts, config.num_experts_per_tok\n        )\n",
 "new": "        expected = load_balancing_loss_func(result.router_logits, config.num_local_experts, config.num_experts_per_tok)\n"
}
~~~

#### 14. bash

~~~
cd /testbed; ruff format --diff tests/models/mixtral; python -m pytest tests/models/mixtral -q -k load_balancing 2>&1 | tail -1; git status --short
~~~

**Result 13**

~~~
Edited /testbed/tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
exit code 0, 23.1s
2 files left unchanged
4 passed, 137 deselected, 4 warnings in 12.03s
 M setup.py
 M src/transformers/models/mixtral/modeling_mixtral.py
 M tests/models/mixtral/test_modeling_mixtral.py

~~~

**Assistant**

~~~
Mixtral's load balancing loss now leaves out padding tokens. The whole Mixtral test suite passes (91 passed, 50 skipped), and the repository's copy check and lint are clean.

**The fix** (`src/transformers/models/mixtral/modeling_mixtral.py`)
- `load_balancing_loss_func` has a new optional last parameter, `attention_mask`. When it is given, both averages in the loss (the share of tokens sent to each expert and the mean routing probability) count only non-padding tokens. Without a mask, the calculation is the same as before.
- `MixtralForCausalLM.forward` now passes its `attention_mask` to that function, for both dict and tuple outputs.

**Special cases**
- **Cached generation:** with `past_key_values`, the mask also covers the cached tokens, so only the positions for the current tokens are used.
- **4D masks:** the model accepts these, but they don't say which tokens are padding. They are ignored for this loss, so those calls behave as before.
- **Fully masked input:** the loss is 0 rather than NaN.

**Tests** (`tests/models/mixtral/test_modeling_mixtral.py`)
- Adding 1,000 padding tokens on the left or right, with a mask, no longer changes the loss. Leaving out the mask still does.
- Calling the function directly with a mask gives the same loss as removing the padded rows first.
- The cached and 4D mask cases above are also covered; I did not add a test for fully masked input.

I left the similar loss functions in Switch Transformers, NLLB-MoE and GPTSAN alone, since the issue is only about Mixtral. `setup.py` was already modified before I started, and I didn't touch it.
~~~

Session completed.
