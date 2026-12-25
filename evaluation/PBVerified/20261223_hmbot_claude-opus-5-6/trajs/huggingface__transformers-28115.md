# huggingface__transformers-28115

Local evaluation result: unresolved.

Submitted patch SHA-256: `17f4002c3a07a22402d398baeca46a2a1ecad63830df3dc0a3094e862a28a233`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rn "load_balancing_loss_func" --include=*.py . ; sed -n 70,135p src/transformers/models/mixtral/modeling_mixtral.py; grep -n "router_logits\|aux_loss" src/transformers/models/mixtral/*.py
~~~

#### 2. bash

~~~
sed -n 270,520p tests/models/mixtral/test_modeling_mixtral.py; grep -n "router\|aux" tests/models/mixtral/test_modeling_mixtral.py; sed -n 60,135p src/transformers/models/switch_transformers/modeling_switch_transformers.py; grep -n "router\|loss" tests/models/switch_transformers/test_modeling_switch_transformers.py
~~~

#### 3. bash

~~~
sed -n 640,790p src/transformers/models/mixtral/modeling_mixtral.py; sed -n 1180,1300p src/transformers/models/mixtral/modeling_mixtral.py; python -c 'import transformers,torch; print(transformers.__file__,torch.__version__)'
~~~

**Result 1**

~~~
exit code 0, 1.1s
71d47f0ad More TF fixes (#28081)
0695b2421 Remove warning if `DISABLE_TELEMETRY` is used (#28113)
7c5408dad Disable jitter noise during evaluation in SwitchTransformers (#28077)
 M setup.py
./src/transformers/models/mixtral/modeling_mixtral.py:76:def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tensor = None, top_k=2) -> float:
./src/transformers/models/mixtral/modeling_mixtral.py:1254:            aux_loss = load_balancing_loss_func(
./src/transformers/models/gptsan_japanese/modeling_gptsan_japanese.py:74:# Copied from transformers.models.switch_transformers.modeling_switch_transformers.load_balancing_loss_func
./src/transformers/models/gptsan_japanese/modeling_gptsan_japanese.py:75:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
./src/transformers/models/gptsan_japanese/modeling_gptsan_japanese.py:1243:                aux_loss = load_balancing_loss_func(router_probs, expert_indexes)
./src/transformers/models/nllb_moe/modeling_nllb_moe.py:96:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
./src/transformers/models/nllb_moe/modeling_nllb_moe.py:1694:                encoder_aux_loss = load_balancing_loss_func(encoder_router_logits, encoder_expert_indexes)
./src/transformers/models/nllb_moe/modeling_nllb_moe.py:1697:                decoder_aux_loss = load_balancing_loss_func(decoder_router_logits, decoder_expert_indexes)
./src/transformers/models/switch_transformers/modeling_switch_transformers.py:91:def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
./src/transformers/models/switch_transformers/modeling_switch_transformers.py:1648:                encoder_aux_loss = load_balancing_loss_func(encoder_router_probs, encoder_expert_indexes)
./src/transformers/models/switch_transformers/modeling_switch_transformers.py:1657:                decoder_aux_loss = load_balancing_loss_func(decoder_router_probs, decoder_expert_indexes)
./tests/models/switch_transformers/test_modeling_switch_transformers.py:49:        load_balancing_loss_func,
./tests/models/switch_transformers/test_modeling_switch_transformers.py:930:        loss = load_balancing_loss_func(router_probs, expert_indices)
./tests/models/switch_transformers/test_modeling_switch_transformers.py:1000:        auxiliary_loss = load_balancing_loss_func(router_probs, torch.argmax(expert_index, dim=-1))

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
            Logits from the `gate`, should be a tuple of tensors. Shape: [batch_size, seqeunce_length, num_experts].
        num_experts (`int`, *optional*):
            Number of experts

    Returns:
        The auxiliary loss.
    """
    if gate_logits is None:
        return 0

    if isinstance(gate_logits, tuple):
        # cat along the layers?
        compute_device = gate_logits[0].device
        gate_logits = torch.cat([gate.to(compute_device) for gate in gate_logits], dim=0)

    routing_weights, selected_experts = torch.topk(gate_logits, top_k, dim=-1)
    routing_weights = routing_weights.softmax(dim=-1)

    # cast the expert indices to int64, otherwise one-hot encoding will fail
    if selected_experts.dtype != torch.int64:
        selected_experts = selected_experts.to(torch.int64)

    if len(selected_experts.shape) == 2:
        selected_experts = selected_experts.unsqueeze(2)

    expert_mask = torch.nn.functional.one_hot(selected_experts, num_experts)

    # For a given token, determine if it was routed to a given expert.
    expert_mask = torch.max(expert_mask, axis=-2).values

    # cast to float32 otherwise mean will fail
    expert_mask = expert_mask.to(torch.float32)
    tokens_per_group_and_expert = torch.mean(expert_mask, axis=-2)

    router_prob_per_group_and_expert = torch.mean(routing_weights, axis=-1)
    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert.unsqueeze(-1)) * (num_experts**2)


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

src/transformers/models/mixtral/configuration_mixtral.py:91:        output_router_logits (`bool`, *optional*, defaults to `False`):
src/transformers/models/mixtral/configuration_mixtral.py:94:        router_aux_loss_coef (`float`, *optional*, defaults to 0.001):
src/transformers/models/mixtral/configuration_mixtral.py:135:        output_router_logits=False,
src/transformers/models/mixtral/configuration_mixtral.py:136:        router_aux_loss_coef=0.001,
src/transformers/models/mixtral/configuration_mixtral.py:161:        self.output_router_logits = output_router_logits
src/transformers/models/mixtral/configuration_mixtral.py:162:        self.router_aux_loss_coef = router_aux_loss_coef
src/transformers/models/mixtral/modeling_mixtral.py:716:        # router_logits: (batch * sequence_length, n_experts)
src/transformers/models/mixtral/modeling_mixtral.py:717:        router_logits = self.gate(hidden_states)
src/transformers/models/mixtral/modeling_mixtral.py:719:        routing_weights = F.softmax(router_logits, dim=1, dtype=torch.float)
src/transformers/models/mixtral/modeling_mixtral.py:755:        return final_hidden_states, router_logits
src/transformers/models/mixtral/modeling_mixtral.py:776:        output_router_logits: Optional[bool] = False,
src/transformers/models/mixtral/modeling_mixtral.py:793:            output_router_logits (`bool`, *optional*):
src/transformers/models/mixtral/modeling_mixtral.py:819:        hidden_states, router_logits = self.block_sparse_moe(hidden_states)
src/transformers/models/mixtral/modeling_mixtral.py:830:        if output_router_logits:
src/transformers/models/mixtral/modeling_mixtral.py:831:            outputs += (router_logits,)
src/transformers/models/mixtral/modeling_mixtral.py:938:        output_router_logits (`bool`, *optional*):
src/transformers/models/mixtral/modeling_mixtral.py:993:        output_router_logits: Optional[bool] = None,
src/transformers/models/mixtral/modeling_mixtral.py:997:        output_router_logits = (
src/transformers/models/mixtral/modeling_mixtral.py:998:            output_router_logits if output_router_logits is not None else self.config.output_router_logits
src/transformers/models/mixtral/modeling_mixtral.py:1071:        all_router_logits = () if output_router_logits else None
src/transformers/models/mixtral/modeling_mixtral.py:1086:                    output_router_logits,
src/transformers/models/mixtral/modeling_mixtral.py:1096:                    output_router_logits=output_router_logits,
src/transformers/models/mixtral/modeling_mixtral.py:1108:            if output_router_logits:
src/transformers/models/mixtral/modeling_mixtral.py:1109:                all_router_logits += (layer_outputs[-1],)
src/transformers/models/mixtral/modeling_mixtral.py:1124:                for v in [hidden_states, next_cache, all_hidden_states, all_self_attns, all_router_logits]
src/transformers/models/mixtral/modeling_mixtral.py:1132:            router_logits=all_router_logits,
src/transformers/models/mixtral/modeling_mixtral.py:1144:        self.router_aux_loss_coef = config.router_aux_loss_coef
src/transformers/models/mixtral/modeling_mixtral.py:1182:        output_router_logits: Optional[bool] = None,
src/transformers/models/mixtral/modeling_mixtral.py:1212:        output_router_logits = (
src/transformers/models/mixtral/modeling_mixtral.py:1213:            output_router_logits if output_router_logits is not None else self.config.output_router_logits
src/transformers/models/mixtral/modeling_mixtral.py:1231:            output_router_logits=output_router_logits,
src/transformers/models/mixtral/modeling_mixtral.py:1252:        aux_loss = None
src/transformers/models/mixtral/modeling_mixtral.py:1253:        if output_router_logits:
src/transformers/models/mixtral/modeling_mixtral.py:1254:            aux_loss = load_balancing_loss_func(
src/transformers/models/mixtral/modeling_mixtral.py:1255:                outputs.router_logits if return_dict else outputs[-1], self.num_experts, self.num_experts_per_tok
src/transformers/models/mixtral/modeling_mixtral.py:1258:                loss += self.router_aux_loss_coef * aux_loss
src/transformers/models/mixtral/modeling_mixtral.py:1262:            if output_router_logits:
src/transformers/models/mixtral/modeling_mixtral.py:1263:                output = (aux_loss,) + output
src/transformers/models/mixtral/modeling_mixtral.py:1268:            aux_loss=aux_loss,
src/transformers/models/mixtral/modeling_mixtral.py:1273:            router_logits=outputs.router_logits,

~~~

**Result 2**

~~~
exit code 0, 0.3s
    # Copied from tests.models.llama.test_modeling_llama.LlamaModelTester.prepare_config_and_inputs_for_common with Llama->Mixtral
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
        inputs_dict = {"input_ids": input_ids, "attention_mask": input_mask}
        return config, inputs_dict


@require_torch
# Copied from tests.models.mistral.test_modeling_mistral.MistralModelTest with Mistral->Mixtral
class MixtralModelTest(ModelTesterMixin, GenerationTesterMixin, PipelineTesterMixin, unittest.TestCase):
    all_model_classes = (
        (MixtralModel, MixtralForCausalLM, MixtralForSequenceClassification) if is_torch_available() else ()
    )
    all_generative_model_classes = (MixtralForCausalLM,) if is_torch_available() else ()
    pipeline_model_mapping = (
        {
            "feature-extraction": MixtralModel,
            "text-classification": MixtralForSequenceClassification,
            "text-generation": MixtralForCausalLM,
            "zero-shot": MixtralForSequenceClassification,
        }
        if is_torch_available()
        else {}
    )
    test_headmasking = False
    test_pruning = False

    # TODO (ydshieh): Check this. See https://app.circleci.com/pipelines/github/huggingface/transformers/79245/workflows/9490ef58-79c2-410d-8f51-e3495156cf9c/jobs/1012146
    def is_pipeline_test_to_skip(
        self, pipeline_test_casse_name, config_class, model_architecture, tokenizer_name, processor_name
    ):
        return True

    def setUp(self):
        self.model_tester = MixtralModelTester(self)
        self.config_tester = ConfigTester(self, config_class=MixtralConfig, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_model_various_embeddings(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        for type in ["absolute", "relative_key", "relative_key_query"]:
            config_and_inputs[0].position_embedding_type = type
            self.model_tester.create_and_check_model(*config_and_inputs)

    def test_Mixtral_sequence_classification_model(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        print(config)
        config.num_labels = 3
        input_ids = input_dict["input_ids"]
        attention_mask = input_ids.ne(1).to(torch_device)
        sequence_labels = ids_tensor([self.model_tester.batch_size], self.model_tester.type_sequence_label_size)
        model = MixtralForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask, labels=sequence_labels)
        self.assertEqual(result.logits.shape, (self.model_tester.batch_size, self.model_tester.num_labels))

    def test_Mixtral_sequence_classification_model_for_single_label(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.num_labels = 3
        config.problem_type = "single_label_classification"
        input_ids = input_dict["input_ids"]
        attention_mask = input_ids.ne(1).to(torch_device)
        sequence_labels = ids_tensor([self.model_tester.batch_size], self.model_tester.type_sequence_label_size)
        model = MixtralForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask, labels=sequence_labels)
        self.assertEqual(result.logits.shape, (self.model_tester.batch_size, self.model_tester.num_labels))

    def test_Mixtral_sequence_classification_model_for_multi_label(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.num_labels = 3
        config.problem_type = "multi_label_classification"
        input_ids = input_dict["input_ids"]
        attention_mask = input_ids.ne(1).to(torch_device)
        sequence_labels = ids_tensor(
            [self.model_tester.batch_size, config.num_labels], self.model_tester.type_sequence_label_size
        ).to(torch.float)
        model = MixtralForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask, labels=sequence_labels)
        self.assertEqual(result.logits.shape, (self.model_tester.batch_size, self.model_tester.num_labels))

    @unittest.skip("Mixtral buffers include complex numbers, which breaks this test")
    def test_save_load_fast_init_from_base(self):
        pass

    @unittest.skip("Mixtral uses GQA on all models so the KV cache is a non standard format")
    def test_past_key_values_format(self):
        pass

    @require_flash_attn
    @require_torch_gpu
    @pytest.mark.flash_attn_test
    @slow
    def test_flash_attn_2_generate_padding_right(self):
        import torch

        for model_class in self.all_generative_model_classes:
            config, _ = self.model_tester.prepare_config_and_inputs_for_common()
            model = model_class(config)

            with tempfile.TemporaryDirectory() as tmpdirname:
                model.save_pretrained(tmpdirname)
                model = model_class.from_pretrained(tmpdirname, torch_dtype=torch.float16, low_cpu_mem_usage=True).to(
                    torch_device
                )

                dummy_input = torch.LongTensor([[0, 2, 3, 4], [0, 2, 3, 4]]).to(torch_device)
                dummy_attention_mask = torch.LongTensor([[1, 1, 1, 1], [1, 1, 1, 0]]).to(torch_device)

                model.generate(dummy_input, attention_mask=du
...[1167 characters omitted]...
ation
            if hasattr(config, "max_position_embeddings"):
                config.max_position_embeddings = max_new_tokens + dummy_input.shape[1] + 1

            model = model_class(config)

            with tempfile.TemporaryDirectory() as tmpdirname:
                model.save_pretrained(tmpdirname)

                dummy_attention_mask = inputs_dict.get("attention_mask", torch.ones_like(dummy_input))
                # NOTE: Mixtral apparently does not support right padding + use_cache with FA2.
                dummy_attention_mask[:, -1] = 1

                model = model_class.from_pretrained(
                    tmpdirname,
                    torch_dtype=torch.float16,
                    attn_implementation="flash_attention_2",
                    low_cpu_mem_usage=True,
                ).to(torch_device)

                # Just test that a large cache works as expected
                _ = model.generate(
                    dummy_input,
                    attention_mask=dummy_attention_mask,
                    max_new_tokens=max_new_tokens,
                    do_sample=False,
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
        config.output_router_logits = True
        input_ids = input_dict["input_ids"]
        attention_mask = input_ids.ne(1).to(torch_device)
        model = MixtralForCausalLM(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask)
        self.assertEqual(result.router_logits[0].shape, (91, config.num_experts_per_tok))
        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(1, dtype=torch.float32))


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
472:        config.output_router_logits = True
479:        self.assertEqual(result.router_logits[0].shape, (91, config.num_experts_per_tok))
480:        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(1, dtype=torch.float32))
    "google/switch-base-32",
    "google/switch-base-64",
    "google/switch-base-128",
    "google/switch-base-256",
    "google/switch-large-128",
    "google/switch-xxl-128",
    "google/switch-c-2048",
    # See all SwitchTransformers models at https://huggingface.co/models?filter=switch_transformers
]


def router_z_loss_func(router_logits: torch.Tensor) -> float:
    r"""
    Compute the router z-loss implemented in PyTorch.

    The router z-loss was introduced in [Designing Effective Sparse Expert Models](https://arxiv.org/abs/2202.08906).
    It encourages router logits to remain small in an effort to improve stability.

    Args:
        router_logits (`float`):
            Input logits of shape [batch_size, sequence_length, num_experts]

    Returns:
        Scalar router z-loss.
    """
    num_groups, tokens_per_group, _ = router_logits.shape
    log_z = torch.logsumexp(router_logits, dim=-1)
    z_loss = log_z**2
    return torch.sum(z_loss) / (num_groups * tokens_per_group)


def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
    r"""
    Computes auxiliary load balancing loss as in Switch Transformer - implemented in Pytorch.

    See Switch Transformer (https://arxiv.org/abs/2101.03961) for more details. This function implements the loss
    function presented in equations (4) - (6) of the paper. It aims at penalizing cases where the routing between
    experts is too unbalanced.

    Args:
        router_probs (`torch.Tensor`):
            Probability assigned to each expert per token. Shape: [batch_size, seqeunce_length, num_experts].
        expert_indices (`torch.Tensor`):
            Indices tensor of shape [batch_size, seqeunce_length] identifying the selected expert for a given token.

    Returns:
        The auxiliary loss.
    """
    num_experts = router_probs.shape[-1]

    # cast the expert indices to int64, otherwise one-hot encoding will fail
    if expert_indices.dtype != torch.int64:
        expert_indices = expert_indices.to(torch.int64)

    if len(expert_indices.shape) == 2:
        expert_indices = expert_indices.unsqueeze(2)

    expert_mask = torch.nn.functional.one_hot(expert_indices, num_experts)

    # For a given token, determine if it was routed to a given expert.
    expert_mask = torch.max(expert_mask, axis=-2).values

    # cast to float32 otherwise mean will fail
    expert_mask = expert_mask.to(torch.float32)
    tokens_per_group_and_expert = torch.mean(expert_mask, axis=-2)

    router_prob_per_group_and_expert = torch.mean(router_probs, axis=-2)
    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert) * (num_experts**2)


class SwitchTransformersTop1Router(nn.Module):
    """
    Router using tokens choose top-1 experts assignment.

    This router uses the same mechanism as in Switch Transformer (https://arxiv.org/abs/2101.03961) and V-MoE
    (https://arxiv.org/abs/2106.05974): tokens choose their top experts. Items are sorted by router_probs and then
49:        load_balancing_loss_func,
50:        router_z_loss_func,
81:        router_jitter_noise=0.0,
109:        self.router_jitter_noise = router_jitter_noise
156:            router_jitter_noise=self.router_jitter_noise,
267:        self.parent.assertEqual(outputs["loss"].size(), ())
280:        outputs = model(input_ids, use_cache=True, output_router_logits=False)
281:        outputs_use_cache_conf = model(input_ids, output_router_logits=False)
282:        outputs_no_past = model(input_ids, use_cache=False, output_router_logits=False)
295:        output_from_no_past = model(next_input_ids, output_router_logits=False)["last_hidden_state"]
296:        output_from_past = model(next_tokens, past_key_values=past_key_values, output_router_logits=False)[
329:            input_ids, attention_mask=attn_mask, use_cache=True, output_router_logits=False
348:        output_from_no_past = model(next_input_ids, attention_mask=attn_mask, output_router_logits=False)[
352:            next_tokens, past_key_values=past_key_values, attention_mask=attn_mask, output_router_logits=False
374:        outputs = model(input_ids, attention_mask=attention_mask, use_cache=True, output_router_logits=False)
386:        output_from_no_past = model(next_input_ids, attention_mask=next_attention_mask, output_router_logits=False)[
393:            output_router_logits=False,
550:            "output_router_logits": False,
875:            output_router_logits=False,
880:        assert outputs["loss"].size() == ()
901:    Original implementation of the routers here:
909:        router_jitter_noise=0,
913:    def test_equivalency_balancy_loss(self):
915:        This test checks if the balancy loss is correctly implemented
918:        router_probs = torch.Tensor(
930:        loss = load_balancing_loss_func(router_probs, expert_indices)
931:        self.assertAlmostEqual(loss.item(), 0.8741045, places=5)
933:    def test_equivalency_router_z_loss(self):
935:        This test checks if the router z loss is correctly implemented
959:        loss = router_z_loss_func(logits)
960:        self.assertAlmostEqual(loss.item(), 13.786719, places=5)
962:    def test_equivalency_token_chose_masked_router(self):
996:        expert_index, _, router_logits = model(input_tokens)
997:        router_probs = torch.softmax(router_logits, dim=-1)
999:        router_z_loss = router_z_loss_func(router_logits)
1000:        auxiliary_loss = load_balancing_loss_func(router_probs, torch.argmax(expert_index, dim=-1))
1002:        self.assertAlmostEqual(auxiliary_loss.item(), 1.000308, places=5)
1003:        self.assertAlmostEqual(router_z_loss.item(), 0.4789799, places=5)
1013:        router_probs, router_logits = model._compute_router_probabilities(hidden_states)
1014:        expert_index = torch.argmax(router_probs, dim=-1)

~~~

**Result 3**

~~~
exit code 0, 6.5s
            max_seqlen_in_batch_q = max_seqlen_in_batch_k
            indices_q = indices_k
        elif query_length == 1:
            max_seqlen_in_batch_q = 1
            cu_seqlens_q = torch.arange(
                batch_size + 1, dtype=torch.int32, device=query_layer.device
            )  # There is a memcpy here, that is very bad.
            indices_q = cu_seqlens_q[:-1]
            query_layer = query_layer.squeeze(1)
        else:
            # The -q_len: slice assumes left padding.
            attention_mask = attention_mask[:, -query_length:]
            query_layer, indices_q, cu_seqlens_q, max_seqlen_in_batch_q = unpad_input(query_layer, attention_mask)

        return (
            query_layer,
            key_layer,
            value_layer,
            indices_q,
            (cu_seqlens_q, cu_seqlens_k),
            (max_seqlen_in_batch_q, max_seqlen_in_batch_k),
        )


class MixtralBLockSparseTop2MLP(nn.Module):
    def __init__(self, config: MixtralConfig):
        super().__init__()
        self.ffn_dim = config.intermediate_size
        self.hidden_dim = config.hidden_size

        self.w1 = nn.Linear(self.hidden_dim, self.ffn_dim, bias=False)
        self.w2 = nn.Linear(self.ffn_dim, self.hidden_dim, bias=False)
        self.w3 = nn.Linear(self.hidden_dim, self.ffn_dim, bias=False)

        self.act_fn = ACT2FN[config.hidden_act]

    def forward(self, hidden_states):
        current_hidden_states = self.act_fn(self.w1(hidden_states)) * self.w3(hidden_states)
        current_hidden_states = self.w2(current_hidden_states)
        return current_hidden_states


MISTRAL_ATTENTION_CLASSES = {
    "eager": MixtralAttention,
    "flash_attention_2": MixtralFlashAttention2,
}


class MixtralSparseMoeBlock(nn.Module):
    """
    This implementation is
    strictly equivalent to standard MoE with full capacity (no
    dropped tokens). It's faster since it formulates MoE operations
    in terms of block-sparse operations to accomodate imbalanced
    assignments of tokens to experts, whereas standard MoE either
    (1) drop tokens at the cost of reduced performance or (2) set
    capacity factor to number of experts and thus waste computation
    and memory on padding.
    """

    def __init__(self, config):
        super().__init__()
        self.hidden_dim = config.hidden_size
        self.ffn_dim = config.intermediate_size
        self.num_experts = config.num_local_experts
        self.top_k = config.num_experts_per_tok

        # gating
        self.gate = nn.Linear(self.hidden_dim, self.num_experts, bias=False)

        self.experts = nn.ModuleList([MixtralBLockSparseTop2MLP(config) for _ in range(self.num_experts)])

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        """ """
        batch_size, sequence_length, hidden_dim = hidden_states.shape
        hidden_states = hidden_states.view(-1, hidden_dim)
        # router_logits: (batch * sequence_length, n_experts)
        router_logits = self.gate(hidden_states)

        routing_weights = F.softmax(router_logits, dim=1, dtype=torch.float)
        routing_weights, selected_experts = torch.topk(routing_weights, self.top_k, dim=-1)
        routing_weights /= routing_weights.sum(dim=-1, keepdim=True)
        # we cast back to the input dtype
        routing_weights = routing_weights.to(hidden_states.dtype)

        final_hidden_states = torch.zeros(
            (batch_size * sequence_length, hidden_dim), dtype=hidden_states.dtype, device=hidden_states.device
        )

        # One hot encode the selected experts to create an expert mask
        # this will be used to easily index which expert is going to be sollicitated
        expert_mask = torch.nn.functional.one_hot(selected_experts, num_classes=self.num_experts).permute(2, 1, 0)

        # Loop over all available experts in the model and perform the computation on each expert
        for expert_idx in range(self.num_experts):
            expert_layer = self.experts[expert_idx]
            idx, top_x = torch.where(expert_mask[expert_idx])

            if top_x.shape[0] == 0:
                continue

            # in torch it is faster to index using lists than torch tensors
            top_x_list = top_x.tolist()
            idx_list = idx.tolist()

            # Index the correct hidden states and compute the expert hidden state for
            # the current expert. We need to make sure to multiply the output hidden
            # states by `routing_weights` on the corresponding tokens (top-1 and top-2)
            current_state = hidden_states[None, top_x_list].reshape(-1, hidden_dim)
            current_hidden_states = expert_layer(current_state) * routing_weights[top_x_list, idx_list, None]

            # However `index_add_` only support torch tensors for indexing so we'll use
            # the `top_x` tensor here.
            final_hidden_states.index_add_(0, top_x, current_hidden_states.to(hidden_states.dtype))
        final_hidden_states = final_hidden_states.reshape(batch_size, sequence_length, hidden_dim)
        return final_hidden_states, router_logits


class MixtralDecoderLayer(nn.Module):
    def __init__(self, config: MixtralConfig, layer_idx: int):
        super().__init__()
        self.hidden_size = config.hidden_size

        self.self_attn = MISTRAL_ATTENTION_CLASSES[config._attn_implementation](config, layer_idx)

        self.block_sparse_moe = MixtralSparseMoeBlock(config)
        self.input_layernorm = MixtralRMSNorm(config.hidden_size, eps=config.rms_norm_eps)
        self.post_attention_layernorm = MixtralRMSNorm(config.hidden_size, eps=config.rms_norm_eps)

    def forward(
        self,
        hidden_states: torch.Tensor,
        attention_mask: Optional[torch.Tensor] = None,
        position_ids: Optional[torch.LongTensor] = None,
        past_key_value: Optional[Tuple[torch.Tensor]] = None,
        output_attentions: Optional[bool] = False,
        output_router_logits: Optional[bool] = False,
        use_cache: Optional[bool] = False,
        **kwargs,
    ) -> Tuple[torch.FloatTensor, Optional[Tuple[torch.FloatTensor, torch.FloatTensor]]]:
        if "padding_mask" in kwargs:
            warnings.warn(
                "Passing `padding_mask` is deprecated and will be removed in v4.37. Please make sure use `attention_mask` instead.`"
            )
        """
        Args:
            hidden_states (`torch.FloatTensor`): input to the layer of shape `(batch, seq_len, embed_dim)`
            attention_mask (`torch.FloatTensor`, *optional*): attention mask of size
                `(batch, sequence_length)` where padding elements are indicated by 0.
            past_key_value (`Tuple(torch.FloatTensor)`, *optional*): cached past key and value projection states
            output_attentions (`bool`, *optional*):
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

        >>> model = MixtralForCausalLM.from_pretrained(PATH_TO_CONVERTED_WEIGHTS)
        >>> tokenizer = AutoTokenizer.from_pretrained(PATH_TO_CONVERTED_TOKENIZER)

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
                cache_length = past_length = past_key_values[0][0].shape[2]
                max_cache_length = None

            # Keep only the unprocessed tokens:
            # 1 - If the length of the attention_mask exceeds the length of input_ids, then we are in a setting where
            # some of the inputs are exclusivelly passed as part of the cache (e.g. when passing input_embeds as
            # input)
            if attention_mask is not None and attention_mask.shape[1] > input_ids.shape[1]:
                input_ids = input_ids[:, -(attention_mask.shape[1] - past_length) :]
            # 2 - If the past_length is smaller than input_ids', then input_ids holds all input tokens. We can discard
            # input_ids based on the past_length.
            elif past_length < input_ids.shape[1]:
                input_ids = input_ids[:, past_length:]
            # 3 - Otherwise (past_length >= input_ids.shape[1]), let's assume input_ids only has unprocessed tokens.

/testbed/src/transformers/__init__.py 2.5.1+cpu

~~~

**Solver note**

~~~
The model's gate logits are actually 2-D (batch * seq, num_experts), unlike the 3-D shape in the issue's comments. I'm checking both shapes and the sibling implementations before writing tests.


~~~

#### 4. bash

~~~
sed -n 94,150p src/transformers/models/nllb_moe/modeling_nllb_moe.py; sed -n 1680,1705p src/transformers/models/nllb_moe/modeling_nllb_moe.py; sed -n 1138,1152p src/transformers/models/mixtral/modeling_mixtral.py; sed -n 15,60p tests/models/mixtral/test_modeling_mixtral.py; grep -n "experts" tests/models/mixtral/test_modeling_mixtral.py; sed -n 910,932p tests/models/switch_transformers/test_modeling_switch_transformers.py; git log --oneline -- tests/models/mixtral/test_modeling_mixtral.py; git log --oneline -S"load_balancing_loss_func" -- src tests
~~~

#### 5. bash

~~~
cat > /tmp/issue.py <<'E'
import torch
def issue(g, top_k=2):
    if isinstance(g, tuple): g=torch.cat(g,dim=0)
    n=g.shape[-1]
    _,i=torch.topk(g,top_k,dim=-1); p=g.softmax(-1)
    if len(i.shape)==2: i=i.unsqueeze(2)
    m=torch.nn.functional.one_hot(i,n)
    m=torch.max(m,axis=-2).values.float()
    return torch.mean(torch.mean(m,axis=-2)*torch.mean(p,axis=-2))*n**2
from transformers.models.mixtral.modeling_mixtral import load_balancing_loss_func as cur
torch.manual_seed(0)
for shape,n,k in [((91,2),2,2),((91,8),8,2),((13,7,8),8,2),((91,8),8,1),((91,8),8,3)]:
    g=torch.randn(shape)*1e-3
    try: c=cur((g,g),n,k)
    except Exception as e: c=repr(e)[:90]
    print(shape,k,"issue",issue((g,g),k),"current",c)
E
python /tmp/issue.py
~~~

**Result 4**

~~~
exit code 0, 4.1s


def load_balancing_loss_func(router_probs: torch.Tensor, expert_indices: torch.Tensor) -> float:
    r"""
    Computes auxiliary load balancing loss as in Switch Transformer - implemented in Pytorch.

    See Switch Transformer (https://arxiv.org/abs/2101.03961) for more details. This function implements the loss
    function presented in equations (4) - (6) of the paper. It aims at penalizing cases where the routing between
    experts is too unbalanced.

    Args:
        router_probs (`torch.Tensor`):
            Probability assigned to each expert per token. Shape: [batch_size, seqeunce_length, num_experts].
        expert_indices (`torch.Tensor`):
            Indices tensor of shape [batch_size, seqeunce_length] identifying the selected expert for a given token.

    Returns:
        The auxiliary loss.
    """
    if router_probs is None:
        return 0

    num_experts = router_probs.shape[-1]

    # cast the expert indices to int64, otherwise one-hot encoding will fail
    if expert_indices.dtype != torch.int64:
        expert_indices = expert_indices.to(torch.int64)

    if len(expert_indices.shape) == 2:
        expert_indices = expert_indices.unsqueeze(2)

    expert_mask = torch.nn.functional.one_hot(expert_indices, num_experts)

    # For a given token, determine if it was routed to a given expert.
    expert_mask = torch.max(expert_mask, axis=-2).values

    # cast to float32 otherwise mean will fail
    expert_mask = expert_mask.to(torch.float32)
    tokens_per_group_and_expert = torch.mean(expert_mask, axis=-2)

    router_prob_per_group_and_expert = torch.mean(router_probs, axis=-2)
    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert) * (num_experts**2)


# Copied from transformers.models.m2m_100.modeling_m2m_100.M2M100SinusoidalPositionalEmbedding
class NllbMoeSinusoidalPositionalEmbedding(nn.Module):
    """This module produces sinusoidal positional embeddings of any length."""

    def __init__(self, num_positions: int, embedding_dim: int, padding_idx: Optional[int] = None):
        super().__init__()
        self.offset = 2
        self.embedding_dim = embedding_dim
        self.padding_idx = padding_idx
        self.make_weights(num_positions + self.offset, embedding_dim, padding_idx)

    def make_weights(self, num_embeddings: int, embedding_dim: int, padding_idx: Optional[int] = None):
        emb_weights = self.get_embedding(num_embeddings, embedding_dim, padding_idx)
        loss = None
        encoder_aux_loss = None
        decoder_aux_loss = None

        if labels is not None:
            loss_fct = CrossEntropyLoss(ignore_index=-100)
            # todo check in the config if router loss enables

            if output_router_logits:
                encoder_router_logits = outputs[-1]
                decoder_router_logits = outputs[3 if output_attentions else 4]

                # Compute the router loss (z_loss + auxiliary loss) for each router in the encoder and decoder
                encoder_router_logits, encoder_expert_indexes = self._unpack_router_logits(encoder_router_logits)
                encoder_aux_loss = load_balancing_loss_func(encoder_router_logits, encoder_expert_indexes)

                decoder_router_logits, decoder_expert_indexes = self._unpack_router_logits(decoder_router_logits)
                decoder_aux_loss = load_balancing_loss_func(decoder_router_logits, decoder_expert_indexes)

            loss = loss_fct(lm_logits.view(-1, lm_logits.size(-1)), labels.view(-1))

            if output_router_logits and labels is not None:
                aux_loss = self.router_aux_loss_coef * (encoder_aux_loss + decoder_aux_loss)
                loss = loss + aux_loss

        output = (loss,) if loss is not None else ()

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

    from transformers import (
        MixtralForCausalLM,
        MixtralForSequenceClassification,
        MixtralModel,
    )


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
142:            num_experts_per_tok=2,
143:            num_local_experts=2,
479:        self.assertEqual(result.router_logits[0].shape, (91, config.num_experts_per_tok))
        expert_capacity=4,
    )

    def test_equivalency_balancy_loss(self):
        r"""
        This test checks if the balancy loss is correctly implemented
        as in the original implementation of the Switch Transformer .
        """
        router_probs = torch.Tensor(
            [
                [0.35490513, 0.60419905],
                [0.4275843, 0.23061597],
                [0.32985854, 0.43953657],
                [0.25099766, 0.27730572],
                [0.7678207, 0.71474564],
            ]
        )

        expert_indices = torch.Tensor([[0], [1], [1], [0], [0]]).to(torch.int32)

        loss = load_balancing_loss_func(router_probs, expert_indices)
        self.assertAlmostEqual(loss.item(), 0.8741045, places=5)

accccdd00 [`Add Mixtral`] Adds support for the Mixtral MoE (#27942)
accccdd00 [`Add Mixtral`] Adds support for the Mixtral MoE (#27942)
181d778f8 [`NllbMoe`] Update code to properly support loss computation (#25429)
19ade2426 [WIP]`NLLB-MoE` Adds the moe model (#22024)
f56174ac5 add GPTSAN model (reopen) (#21291)
163ac3d3e Add Switch transformers (#19323)

~~~

**Result 5**

~~~
exit code 0, 3.5s
(91, 2) 2 issue tensor(1.) current tensor(1.)
(91, 8) 2 issue tensor(1.0000) current tensor(4.)
(13, 7, 8) 2 issue tensor(2.0004) current RuntimeError('The size of tensor a (26) must match the size of tensor b (7) at non-singlet
(91, 8) 1 issue tensor(1.0000) current tensor(8.)
(91, 8) 3 issue tensor(1.0000) current tensor(2.6667)

~~~

**Solver note**

~~~
The current loss is constant at 1/top_k for real inputs and crashes on 3-D logits, so I'm writing failing tests first.


~~~

#### 6. edit

~~~
{
 "path": "tests/models/mixtral/test_modeling_mixtral.py",
 "old": "        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(1, dtype=torch.float32))\n\n\n@require_torch\nclass MixtralIntegrationTest",
 "new": "        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(1, dtype=torch.float32))\n\n    # Ignore copy\n    def test_load_balancing_loss_more_experts_than_selected(self):\n        r\"\"\"\n        The loss has to use the probabilities of all the experts, not only of the `num_experts_per_tok` selected ones,\n        and has to be differentiable with respect to the gates.\n        \"\"\"\n        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.num_local_experts = 8\n        config.output_router_logits = True\n        input_ids = input_dict[\"input_ids\"].to(torch_device)\n        model = MixtralForCausalLM(config).to(torch_device).eval()\n\n        result = model(input_ids, labels=input_ids)\n        self.assertEqual(result.router_logits[0].shape, (91, config.num_local_experts))\n        # close to 1 as a freshly initialized gate is almost uniform\n        torch.testing.assert_close(result.aux_loss.cpu(), torch.tensor(1, dtype=torch.float32), rtol=5e-2, atol=5e-2)\n\n        tuple_result = model(input_ids, labels=input_ids, return_dict=False)\n        torch.testing.assert_close(tuple_result[1], result.aux_loss)\n\n        result.aux_loss.backward()\n        for layer in model.model.layers:\n            self.assertGreater(layer.block_sparse_moe.gate.weight.grad.abs().max().item(), 0)\n\n\n@require_torch\nclass MixtralLoadBalancingLossTest(unittest.TestCase):\n    def test_none(self):\n        self.assertEqual(load_balancing_loss_func(None, 8, 2), 0)\n\n    def test_matches_switch_transformers(self):\n        r\"\"\"\n        With logits of shape (batch_size, sequence_length, num_experts) the loss is the one of Switch Transformers.\n        \"\"\"\n        torch.manual_seed(0)\n        gate_logits = tuple(torch.randn(3, 7, 8) for _ in range(2))\n        logits = torch.cat(gate_logits, dim=0)\n        for top_k in (1, 2, 3):\n            expected = switch_load_balancing_loss_func(logits.softmax(dim=-1), logits.topk(top_k, dim=-1).indices)\n            torch.testing.assert_close(load_balancing_loss_func(gate_logits, 8, top_k), expected)\n            torch.testing.assert_close(load_balancing_loss_func(logits, 8, top_k), expected)\n            # `num_experts` is optional\n            torch.testing.assert_close(load_balancing_loss_func(gate_logits, top_k=top_k), expected)\n\n    def test_flattened_logits(self):\n        r\"\"\"\n        The model returns logits of shape (batch_size * sequence_length, num_experts): a balanced routing has a loss\n        of 1 and routing every token to the same experts is penalized.\n        \"\"\"\n        balanced = 10 * torch.eye(4).repeat(2, 1) + 5 * torch.eye(4).roll(1, dims=1).repeat(2, 1)\n        torch.testing.assert_close(load_balancing_loss_func((balanced, balanced), 4, 2), torch.tensor(1.0))\n\n        unbalanced = torch.tensor([[10.0, 10.0, -10.0, -10.0]]).repeat(8, 1)\n        torch.testing.assert_close(load_balancing_loss_func((unbalanced, unbalanced), 4, 2), torch.tensor(2.0))\n\n\n@require_torch\nclass MixtralIntegrationTest"
}
~~~

**Result 6**

~~~
Edited tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/models/mixtral/test_modeling_mixtral.py",
 "old": "        MixtralModel,\n    )\n\n\nclass",
 "new": "        MixtralModel,\n    )\n    from transformers.models.mixtral.modeling_mixtral import load_balancing_loss_func\n    from transformers.models.switch_transformers.modeling_switch_transformers import (\n        load_balancing_loss_func as switch_load_balancing_loss_func,\n    )\n\n\nclass"
}
~~~

**Result 7**

~~~
Edited tests/models/mixtral/test_modeling_mixtral.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
python -m pytest tests/models/mixtral -q -k "balanc or Balanc" 2>&1 | grep -E "^E  |passed|failed|FAILED|PASS"
~~~

**Result 8**

~~~
exit code 0, 19.2s
E       AssertionError: Scalars are not close!
E
E       Expected 1.0 but got 4.0.
E       Absolute difference: 3.0 (up to 0.05 allowed)
E       Relative difference: 3.0 (up to 0.05 allowed)
E       AssertionError: Scalars are not close!
E
E       Expected 1.0 but got 2.0.
E       Absolute difference: 1.0 (up to 1e-05 allowed)
E       Relative difference: 1.0 (up to 1.3e-06 allowed)
E       RuntimeError: The size of tensor a (6) must match the size of tensor b (7) at non-singleton dimension 1
FAILED tests/models/mixtral/test_modeling_mixtral.py::MixtralModelTest::test_load_balancing_loss_more_experts_than_selected
FAILED tests/models/mixtral/test_modeling_mixtral.py::MixtralLoadBalancingLossTest::test_flattened_logits
FAILED tests/models/mixtral/test_modeling_mixtral.py::MixtralLoadBalancingLossTest::test_matches_switch_transformers
3 failed, 2 passed, 133 deselected, 4 warnings in 7.32s

~~~

**Assistant**

~~~
These fail for the reason the issue gives. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "    routing_weights, selected_experts = torch.topk(gate_logits, top_k, dim=-1)\n    routing_weights = routing_weights.softmax(dim=-1)\n",
 "new": "    if num_experts is None:\n        num_experts = gate_logits.shape[-1]\n\n    # the probabilities are computed over all the experts, not only over the selected ones\n    routing_weights = gate_logits.softmax(dim=-1)\n    _, selected_experts = torch.topk(gate_logits, top_k, dim=-1)\n"
}
~~~

**Result 9**

~~~
Edited src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "    router_prob_per_group_and_expert = torch.mean(routing_weights, axis=-1)\n    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert.unsqueeze(-1)) * (num_experts**2)",
 "new": "    router_prob_per_group_and_expert = torch.mean(routing_weights, axis=-2)\n    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert) * (num_experts**2)"
}
~~~

**Result 10**

~~~
Edited src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/models/mixtral/modeling_mixtral.py",
 "old": "            Logits from the `gate`, should be a tuple of tensors. Shape: [batch_size, seqeunce_length, num_experts].\n        num_experts (`int`, *optional*):\n            Number of experts\n",
 "new": "            Logits from the `gate`, should be a tuple of tensors (one per layer). Shape: [batch_size * sequence_length,\n            num_experts] or [batch_size, sequence_length, num_experts].\n        num_experts (`int`, *optional*):\n            Number of experts. Defaults to the last dimension of `gate_logits`.\n        top_k (`int`, *optional*, defaults to 2):\n            Number of experts selected for each token.\n"
}
~~~

**Result 11**

~~~
Edited src/transformers/models/mixtral/modeling_mixtral.py (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "python -m pytest tests/models/mixtral -q 2>&1 | tail -8; python /tmp/issue.py; ruff check src/transformers/models/mixtral tests/models/mixtral; ruff format --check src/transformers/models/mixtral tests/models/mixtral; python utils/check_copies.py | tail -3; git diff src",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 232.4s
    warnings.warn(

tests/models/mixtral/test_modeling_mixtral.py::MixtralModelTest::test_training_gradient_checkpointing
  /usr/local/lib/python3.10/site-packages/torch/_dynamo/eval_frame.py:632: UserWarning: torch.utils.checkpoint: the use_reentrant parameter should be passed explicitly. In version 2.5 we will raise an exception if use_reentrant is not passed. use_reentrant=False is recommended, but if you need to preserve the current default behavior, you can pass use_reentrant=True. Refer to docs for more details on the differences between the two variants.
    return fn(*args, **kwargs)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
88 passed, 50 skipped, 22 warnings in 18.57s
(91, 2) 2 issue tensor(1.) current tensor(1.)
(91, 8) 2 issue tensor(1.0000) current tensor(1.0000)
(13, 7, 8) 2 issue tensor(2.0004) current tensor(2.0004)
(91, 8) 1 issue tensor(1.0000) current tensor(1.0000)
(91, 8) 3 issue tensor(1.0000) current tensor(1.0000)
6 files left unchanged
diff --git a/src/transformers/models/mixtral/modeling_mixtral.py b/src/transformers/models/mixtral/modeling_mixtral.py
index c07346c6d..b247fd9a7 100644
--- a/src/transformers/models/mixtral/modeling_mixtral.py
+++ b/src/transformers/models/mixtral/modeling_mixtral.py
@@ -83,9 +83,12 @@ def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tenso

     Args:
         gate_logits (Union[`torch.Tensor`, Tuple[torch.Tensor]):
-            Logits from the `gate`, should be a tuple of tensors. Shape: [batch_size, seqeunce_length, num_experts].
+            Logits from the `gate`, should be a tuple of tensors (one per layer). Shape: [batch_size * sequence_length,
+            num_experts] or [batch_size, sequence_length, num_experts].
         num_experts (`int`, *optional*):
-            Number of experts
+            Number of experts. Defaults to the last dimension of `gate_logits`.
+        top_k (`int`, *optional*, defaults to 2):
+            Number of experts selected for each token.

     Returns:
         The auxiliary loss.
@@ -98,8 +101,12 @@ def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tenso
         compute_device = gate_logits[0].device
         gate_logits = torch.cat([gate.to(compute_device) for gate in gate_logits], dim=0)

-    routing_weights, selected_experts = torch.topk(gate_logits, top_k, dim=-1)
-    routing_weights = routing_weights.softmax(dim=-1)
+    if num_experts is None:
+        num_experts = gate_logits.shape[-1]
+
+    # the probabilities are computed over all the experts, not only over the selected ones
+    routing_weights = gate_logits.softmax(dim=-1)
+    _, selected_experts = torch.topk(gate_logits, top_k, dim=-1)

     # cast the expert indices to int64, otherwise one-hot encoding will fail
     if selected_experts.dtype != torch.int64:
@@ -117,8 +124,8 @@ def load_balancing_loss_func(gate_logits: torch.Tensor, num_experts: torch.Tenso
     expert_mask = expert_mask.to(torch.float32)
     tokens_per_group_and_expert = torch.mean(expert_mask, axis=-2)

-    router_prob_per_group_and_expert = torch.mean(routing_weights, axis=-1)
-    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert.unsqueeze(-1)) * (num_experts**2)
+    router_prob_per_group_and_expert = torch.mean(routing_weights, axis=-2)
+    return torch.mean(tokens_per_group_and_expert * router_prob_per_group_and_expert) * (num_experts**2)


 # Copied from transformers.models.llama.modeling_llama._get_unpad_data

~~~

**Assistant**

~~~
I fixed Mixtral's `load_balancing_loss_func` so it computes the loss the way the issue proposes. All Mixtral tests pass, including the existing ones unchanged, and on random logits it gives the same values as the issue's code.

**What was wrong:** the softmax was taken only over the top-k logits and then averaged over those same k values, which always gives `1/top_k`. For the model's real outputs, the loss was therefore a constant that couldn't penalise unbalanced routing or train the gates. With logits of shape `[batch, seq, experts]` it crashed with a size mismatch.

**What changed** (in `modeling_mixtral.py`):
- Router probabilities now come from a softmax over all experts and are averaged over tokens, as in Switch Transformers.
- `num_experts` was documented as optional but failed when left out. It now defaults to the last dimension of the logits.
- The docstring describes the shapes the function accepts and `top_k`.

**Tests:** I added cases to `test_modeling_mixtral.py`; as test changes, they aren't part of the patch. They cover:
- a model with 8 experts, including that the gates receive gradients
- agreement with the Switch Transformers loss for `top_k` of 1, 2 and 3
- balanced versus unbalanced routing
- tuple, single-tensor and `None` inputs

**Loss scale:** the issue's formula gives a different scale depending on the input shape:

| Logits shape | Loss for perfectly balanced routing |
|---|---|
| `[batch * seq, experts]` (what the model produces) | 1 |
| `[batch, seq, experts]` | `top_k` |

I kept this because the existing test expects 1 and the issue's code gives `top_k` for the second shape. If you'd rather have the model's loss equal `top_k` when balanced, that is a constant factor, but the existing test's expected value would have to change.

With more experts than `top_k`, the auxiliary loss is also numerically smaller than before (about 1 instead of 4 for 8 experts and top-2). Anyone who tuned `router_aux_loss_coef` against the old values may want to revisit it.
~~~

Session completed.
