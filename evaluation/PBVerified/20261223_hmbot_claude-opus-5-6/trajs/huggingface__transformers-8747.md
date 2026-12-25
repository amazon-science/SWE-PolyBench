# huggingface__transformers-8747

Local evaluation result: resolved.

Submitted patch SHA-256: `a1a568a82f5348577f4bbfdc6753ac42fd033a9055632b91c0466cd5e848c814`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; python -c 'import transformers,torch; print(transformers.__file__,torch.__version__)'; grep -rn "transpose(0, 1)\|transpose(1, 0)" src/transformers/modeling_*.py; grep -rln "retain_grad\|output_hidden_states" tests; ls src/transformers/modeling_*.py
~~~

#### 2. bash

~~~
cd /testbed; sed -n 230,760p src/transformers/modeling_bart.py
~~~

#### 3. bash

~~~
cd /testbed; sed -n 60,140p tests/test_modeling_common.py; grep -n "def test\|def _\|def check" tests/test_modeling_common.py; grep -n "def test_hidden_states_output" -A60 tests/test_modeling_common.py; grep -rn "retain_grad" tests src templates| head -30
~~~

**Result 1**

~~~
exit code 0, 20.0s
7f2c0091 TF BERT test update
e1b7e10d Update TF BERT test
8ffc01a7 Add early stopping callback to pytorch trainer (#8581)
2026-12-23 06:30:36.201143: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2026-12-23 06:30:36.203772: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
/testbed/src/transformers/__init__.py 1.7.1
tests/test_modeling_lxmert.py
tests/test_modeling_tf_common.py
tests/test_modeling_longformer.py
tests/test_modeling_prophetnet.py
tests/test_modeling_common.py
tests/test_modeling_tf_longformer.py
tests/test_modeling_tf_lxmert.py
src/transformers/modeling_flax_utils.py
src/transformers/modeling_outputs.py
src/transformers/modeling_tf_outputs.py
src/transformers/modeling_tf_pytorch_utils.py
src/transformers/modeling_tf_utils.py
src/transformers/modeling_utils.py

~~~

**Result 2**

~~~
exit code 2, 0.3s
/bin/sed: can't read src/transformers/modeling_bart.py: No such file or directory

~~~

**Result 3**

~~~
exit code 0, 0.4s
@require_torch
class ModelTesterMixin:

    model_tester = None
    all_model_classes = ()
    all_generative_model_classes = ()
    test_torchscript = True
    test_pruning = True
    test_resize_embeddings = True
    test_head_masking = True
    test_missing_keys = True
    test_model_parallel = False
    is_encoder_decoder = False

    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False):
        inputs_dict = copy.deepcopy(inputs_dict)
        if model_class in MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
            inputs_dict = {
                k: v.unsqueeze(1).expand(-1, self.model_tester.num_choices, -1).contiguous()
                if isinstance(v, torch.Tensor) and v.ndim > 1
                else v
                for k, v in inputs_dict.items()
            }

        if return_labels:
            if model_class in MODEL_FOR_MULTIPLE_CHOICE_MAPPING.values():
                inputs_dict["labels"] = torch.ones(self.model_tester.batch_size, dtype=torch.long, device=torch_device)
            elif model_class in MODEL_FOR_QUESTION_ANSWERING_MAPPING.values():
                inputs_dict["start_positions"] = torch.zeros(
                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
                )
                inputs_dict["end_positions"] = torch.zeros(
                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
                )
            elif model_class in [
                *MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING.values(),
                *MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING.values(),
            ]:
                inputs_dict["labels"] = torch.zeros(
                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
                )
            elif model_class in [
                *MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING.values(),
                *MODEL_FOR_CAUSAL_LM_MAPPING.values(),
                *MODEL_FOR_MASKED_LM_MAPPING.values(),
                *MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING.values(),
            ]:
                inputs_dict["labels"] = torch.zeros(
                    (self.model_tester.batch_size, self.model_tester.seq_length), dtype=torch.long, device=torch_device
                )
        return inputs_dict

    def test_save_load(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))

            out_2 = outputs[0].cpu().numpy()
            out_2[np.isnan(out_2)] = 0

            with tempfile.TemporaryDirectory() as tmpdirname:
                model.save_pretrained(tmpdirname)
                model = model_class.from_pretrained(tmpdirname)
                model.to(torch_device)
                with torch.no_grad():
                    after_outputs = model(**self._prepare_for_class(inputs_dict, model_class))

                # Make sure we don't have nans
                out_1 = after_outputs[0].cpu().numpy()
                out_1[np.isnan(out_1)] = 0
                max_diff = np.amax(np.abs(out_1 - out_2))
                self.assertLessEqual(max_diff, 1e-5)

    def test_save_load__keys_to_ignore_on_save(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

52:def _config_zero_init(config):
74:    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False):
112:    def test_save_load(self):
138:    def test_save_load__keys_to_ignore_on_save(self):
159:    def test_initialization(self):
173:    def test_determinism(self):
191:    def test_forward_signature(self):
213:    def test_training(self):
230:    def test_training_gradient_checkpointing(self):
248:    def test_attention_outputs(self):
361:    def test_torchscript(self):
365:    def test_torchscript_output_attentions(self):
370:    def test_torchscript_output_hidden_state(self):
375:    def _create_and_check_torchscript(self, config, inputs_dict):
436:    def test_headmasking(self):
492:    def test_head_pruning(self):
524:    def test_head_pruning_save_load_from_pretrained(self):
560:    def test_head_pruning_save_load_from_config_init(self):
594:    def test_head_pruning_integration(self):
654:    def test_hidden_states_output(self):
655:        def check_hidden_states_output(inputs_dict, config, model_class):
692:    def test_feed_forward_chunking(self):
715:    def test_resize_tokens_embeddings(self):
763:    def test_model_common_attributes(self):
773:    def test_correct_missing_keys(self):
790:    def test_tie_model_weights(self):
796:        def check_same_values(layer_1, layer_2):
838:    def test_model_outputs_equivalence(self):
846:        def check_equivalence(model, tuple_inputs, dict_inputs, additional_kwargs={}):
902:    def test_inputs_embeds(self):
933:    def test_multi_gpu_data_parallel_forward(self):
958:    def test_model_parallelization(self):
1015:    def test_model_parallel_equal_results(self):
1094:    def test_model_from_pretrained(self):
654:    def test_hidden_states_output(self):
655-        def check_hidden_states_output(inputs_dict, config, model_class):
656-            model = model_class(config)
657-            model.to(torch_device)
658-            model.eval()
659-
660-            with torch.no_grad():
661-                outputs = model(**self._prepare_for_class(inputs_dict, model_class))
662-            hidden_states = outputs["hidden_states"] if "hidden_states" in outputs else outputs[-1]
663-
664-            expected_num_layers = getattr(
665-                self.model_tester, "expected_num_hidden_layers", self.model_tester.num_hidden_layers + 1
666-            )
667-            self.assertEqual(len(hidden_states), expected_num_layers)
668-            if hasattr(self.model_tester, "encoder_seq_length"):
669-                seq_length = self.model_tester.encoder_seq_length
670-                if hasattr(self.model_tester, "chunk_length") and self.model_tester.chunk_length > 1:
671-                    seq_length = seq_length * self.model_tester.chunk_length
672-            else:
673-                seq_length = self.model_tester.seq_length
674-
675-            self.assertListEqual(
676-                list(hidden_states[0].shape[-2:]),
677-                [seq_length, self.model_tester.hidden_size],
678-            )
679-
680-        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
681-
682-        for model_class in self.all_model_classes:
683-            inputs_dict["output_hidden_states"] = True
684-            check_hidden_states_output(inputs_dict, config, model_class)
685-
686-            # check that output_hidden_states also work using config
687-            del inputs_dict["output_hidden_states"]
688-            config.output_hidden_states = True
689-
690-            check_hidden_states_output(inputs_dict, config, model_class)
691-
692-    def test_feed_forward_chunking(self):
693-        (
694-            original_config,
695-            inputs_dict,
696-        ) = self.model_tester.prepare_config_and_inputs_for_common()
697-        for model_class in self.all_model_classes:
698-            torch.manual_seed(0)
699-            config = copy.deepcopy(original_config)
700-            model = model_class(config)
701-            model.to(torch_device)
702-            model.eval()
703-
704-            hidden_states_no_chunk = model(**self._prepare_for_class(inputs_dict, model_class))[0]
705-
706-            torch.manual_seed(0)
707-            config.chunk_size_feed_forward = 1
708-            model = model_class(config)
709-            model.to(torch_device)
710-            model.eval()
711-
712-            hidden_states_with_chunk = model(**self._prepare_for_class(inputs_dict, model_class))[0]
713-            self.assertTrue(torch.allclose(hidden_states_no_chunk, hidden_states_with_chunk, atol=1e-3))
714-

~~~

#### 4. bash

~~~
cd /testbed; ls src/transformers/models templates; grep -rnE "transpose\(0, 1\)|transpose\(1, 0\)|permute\(" src/transformers/models/*/modeling_[!tf]*.py templates --include=*.py | grep -v modeling_tf_
~~~

**Result 4**

~~~
exit code 0, 0.3s
src/transformers/models:
__init__.py
__pycache__
albert
auto
bart
bert
bert_generation
bert_japanese
bertweet
blenderbot
camembert
ctrl
deberta
dialogpt
distilbert
dpr
electra
encoder_decoder
flaubert
fsmt
funnel
gpt2
herbert
layoutlm
longformer
lxmert
marian
mbart
mmbt
mobilebert
mt5
openai
pegasus
phobert
prophetnet
rag
reformer
retribert
roberta
squeezebert
t5
transfo_xl
xlm
xlm_prophetnet
xlm_roberta
xlnet

templates:
adding_a_new_example_script
adding_a_new_model
src/transformers/models/albert/modeling_albert.py:272:        return x.permute(0, 2, 1, 3)
src/transformers/models/albert/modeling_albert.py:321:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/bart/modeling_bart.py:359:        x = x.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:381:            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)
src/transformers/models/bart/modeling_bart.py:384:        x = x.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:575:        x = x.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:576:        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:615:            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)
src/transformers/models/bart/modeling_bart.py:616:        x = x.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:617:        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:667:        return tensor.contiguous().view(seq_len, bsz * self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/bart/modeling_bart.py:737:        attn_output = attn_output.transpose(0, 1).contiguous().view(tgt_len, bsz, embed_dim)
src/transformers/models/bert/modeling_bert.py:229:        return x.permute(0, 2, 1, 3)
src/transformers/models/bert/modeling_bert.py:277:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/ctrl/modeling_ctrl.py:63:    matmul_qk = torch.matmul(q, k.permute(0, 1, 3, 2))
src/transformers/models/ctrl/modeling_ctrl.py:121:        return x.permute([0, 2, 1, 3])
src/transformers/models/ctrl/modeling_ctrl.py:155:        scaled_attention = output[0].permute([0, 2, 1, 3])
src/transformers/models/deberta/modeling_deberta.py:527:        return x.permute(0, 2, 1, 3)
src/transformers/models/deberta/modeling_deberta.py:604:            attention_scores = self.head_logits_proj(attention_scores.permute(0, 2, 3, 1)).permute(0, 3, 1, 2)
src/transformers/models/deberta/modeling_deberta.py:609:            attention_probs = self.head_weights_proj(attention_probs.permute(0, 2, 3, 1)).permute(0, 3, 1, 2)
src/transformers/models/deberta/modeling_deberta.py:612:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/electra/modeling_electra.py:218:        return x.permute(0, 2, 1, 3)
src/transformers/models/electra/modeling_electra.py:266:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/gpt2/modeling_gpt2.py:193:        x = x.permute(0, 2, 1, 3).contiguous()
src/transformers/models/gpt2/modeling_gpt2.py:201:            return x.permute(0, 2, 3, 1)  # (batch, head, head_features, seq_length)
src/transformers/models/gpt2/modeling_gpt2.py:203:            return x.permute(0, 2, 1, 3)  # (batch, head, seq_length, head_features)
src/transformers/models/layoutlm/modeling_layoutlm.py:153:        return x.permute(0, 2, 1, 3)
src/transformers/models/layoutlm/modeling_layoutlm.py:201:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/longformer/modeling_longformer.py:567:        hidden_states = hidden_states.transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:582:        query_vectors = query_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:583:        key_vectors = key_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:649:        value_vectors = value_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:668:        attn_output = attn_output.transpose(0, 1).reshape(seq_len, batch_size, embed_dim).contiguous()
src/transformers/models/longformer/modeling_longformer.py:696:        outputs = (attn_output.transpose(0, 1), local_attn_probs)
src/transformers/models/longformer/modeling_longformer.py:1004:            .transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:1007:            global_key_vectors.contiguous().view(-1, batch_size * self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/longformer/modeling_longformer.py:1010:            global_value_vectors.contiguous().view(-1, batch_size * self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/lxmert/modeling_lxmert.py:339:        return x.permute(0, 2, 1, 3)
src/transformers/models/lxmert/modeling_lxmert.py:365:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/mobilebert/modeling_mobilebert.py:245:        return x.permute(0, 2, 1, 3)
src/transformers/models/mobilebert/modeling_mobilebert.py:281:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/openai/modeling_openai.py:202:        x = x.permute(0, 2, 1, 3).contiguous()
src/transformers/models/openai/modeling_openai.py:210:            return x.permute(0, 2, 3, 1)
src/transformers/models/openai/modeling_openai.py:212:            return x.permute(0, 2, 1, 3)
src/transformers/models/prophetnet/modeling_prophetnet.py:626:        return tensor.reshape(first_dim, batch_size * self.num_attn_heads, self.head_dim).transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:711:        attn_output = attn_output.transpose(0, 1).contiguous().view(sequence_length, batch_size, hidden_size)
src/transformers/models/prophetnet/modeling_prophetnet.py:774:        return tensor.reshape(first_dim, batch_size * self.num_attn_heads, self.head_dim).transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:869:            main_attn_output.transpose(0, 1).contiguous().view(1, main_sequence_length, batch_size, hidden_size)
src/transformers/models/prophetnet/modeling_prophetnet.py:933:        ).transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:959:        hidden_states = hidden_states.transpose(0, 1)  # [B,T,C]
src/transformers/models/prophetnet/modeling_prophetnet.py:963:        ).permute(
src/transformers/models/prophetnet/modeling_prophetnet.py:1010:        rel_pos_embeddings = rel_pos_embeddings.permute(0, 1, 4, 2, 3).reshape(
src/transformers/models/prophetnet/modeling_prophetnet.py:1217:        hidden_states = hidden_states.transpose(0, 1)  # B x T x C -> T x B x C
src/transformers/models/prophetnet/modeling_prophetnet.py:1224:                encoder_hidden_states = encoder_hidden_states + (hidden_states.transpose(0, 1),)
src/transformers/models/prophetnet/modeling_prophetnet.py:1229:        hidden_states = hidden_states.transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1362:        hidden_states = hidden_states.transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1373:                (ngram_embeddings[ngram - 1] + predicting_stream_pos_embed).transpose(0, 1).repeat(1, batch_size, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1380:                (ngram_embeddings[ngram - 1] + predicting_stream_pos_embed).transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1403:            encoder_hidden_states = encoder_hidden_states.transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1416:                all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
src/transformers/models/prophetnet/modeling_prophetnet.py:1418:                    all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)
src/transformers/models/prophetnet/modeling_prophetnet.py:1449:            all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
src/transformers/models/prophetnet/modeling_prophetnet.py:1451:                all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)
src/transformers/models/prophetnet/modeling_prophetnet.py:1454:        last_hidden_state = hidden_states[:sequence_length].transpose(0, 1)
src/transformers/models/prophetnet/modeling_prophetnet.py:1455:        last_hidden_state_ngram = hidden_states[sequence_length:].transpose(0, 1) if self.config.ngram > 0 else None
src/transformers/models/prophetnet/modeling_prophetnet.py:1456:        encoder_hidden_states = encoder_hidden_states.transpose(0, 1) if encoder_hidden_states is not None else None
src/transformers/models/reformer/modeling_reformer.py:309:        x = x.permute(0, 2, 1, 3)
src/transformers/models/reformer/modeling_reformer.py:902:        relevant_bucket_idx_chunk = bucket_idx[tuple(relevant_bucket_idx_chunk.transpose(0, 1))]
src/transformers/models/roberta/modeling_roberta.py:166:        return x.permute(0, 2, 1, 3)
src/transformers/models/roberta/modeling_roberta.py:214:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
src/transformers/models/squeezebert/modeling_squeezebert.py:125:        x = x.permute(0, 2, 1)
src/transformers/models/squeezebert/modeling_squeezebert.py:127:        return x.permute(0, 2, 1)
src/transformers/models/squeezebert/modeling_squeezebert.py:198:        return x.permute(0, 1, 3, 2)  # [N, C1, C2, W] --> [N, C1, W, C2]
src/transformers/models/squeezebert/modeling_squeezebert.py:215:        x = x.permute(0, 1, 3, 2).contiguous()  # [N, C1, C2, W]
src/transformers/models/squeezebert/modeling_squeezebert.py:329:        hidden_states = hidden_states.permute(0, 2, 1)
src/transformers/models/squeezebert/modeling_squeezebert.py:349:                all_hidden_states += (hs.permute(0, 2, 1),)
src/transformers/models/squeezebert/modeling_squeezebert.py:352:        hidden_states = hidden_states.permute(0, 2, 1)
src/transformers/models/xlm/modeling_xlm.py:532:        # input_ids = input_ids.transpose(0, 1)  # batch size as dimension 0
src/transformers/models/xlm/modeling_xlm.py:548:            # position_ids = position_ids.transpose(0, 1)
src/transformers/models/xlm/modeling_xlm.py:553:            # langs = langs.transpose(0, 1)
src/transformers/models/xlm/modeling_xlm.py:624:        # tensor = tensor.transpose(0, 1)
src/transformers/models/xlnet/modeling_xlnet.py:1102:            input_ids = input_ids.transpose(0, 1).contiguous()
src/transformers/models/xlnet/modeling_xlnet.py:1105:            inputs_embeds = inputs_embeds.transpose(0, 1).contiguous()
src/transformers/models/xlnet/modeling_xlnet.py:1110:        token_type_ids = token_type_ids.transpose(0, 1).contiguous() if token_type_ids is not None else None
src/transformers/models/xlnet/modeling_xlnet.py:1111:        input_mask = input_mask.transpose(0, 1).contiguous() if input_mask is not None else None
src/transformers/models/xlnet/modeling_xlnet.py:1112:        attention_mask = attention_mask.transpose(0, 1).contiguous() if attention_mask is not None else None
src/transformers/models/xlnet/modeling_xlnet.py:1113:        perm_mask = perm_mask.permute(1, 2, 0).contiguous() if perm_mask is not None else None
src/transformers/models/xlnet/modeling_xlnet.py:1114:        target_mapping = target_mapping.permute(1, 2, 0).contiguous() if target_mapping is not None else None
src/transformers/models/xlnet/modeling_xlnet.py:1254:        output = output.permute(1, 0, 2).contiguous()
src/transformers/models/xlnet/modeling_xlnet.py:1261:                hidden_states = tuple(h.permute(1, 0, 2).contiguous() for hs in hidden_states for h in hs)
src/transformers/models/xlnet/modeling_xlnet.py:1263:                hidden_states = tuple(hs.permute(1, 0, 2).contiguous() for hs in hidden_states)
src/transformers/models/xlnet/modeling_xlnet.py:1269:                    tuple(att_stream.permute(2, 3, 0, 1).contiguous() for att_stream in t) for t in attentions
src/transformers/models/xlnet/modeling_xlnet.py:1272:                attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)
templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}/modeling_{{cookiecutter.lowercase_modelname}}.py:209:        return x.permute(0, 2, 1, 3)
templates/adding_a_new_model/cookiecutter-template-{{cookiecutter.modelname}}/modeling_{{cookiecutter.lowercase_modelname}}.py:257:        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()

~~~

#### 5. bash

~~~
cd /testbed; grep -rnE "all_attentions|all_hidden_states|encoder_states|all_self_attn|all_self_attns|all_cross_attn|attn_weights|attentions =|attentions \+|hidden_states \+ \(|hid_layers|hids|attns|attn_weights_reshaped|\.contiguous\(\)" src/transformers/models/*/modeling_*.py | grep -v "modeling_tf_\|flax"|wc -l; git log --oneline -5 -- tests/test_modeling_common.py; for f in tests/test_modeling_*.py; do grep -q ModelTesterMixin $f && grep -Hn "all_model_classes = \|def test_.*output\|^class.*Mixin" $f; done
~~~

#### 6. bash

~~~
cd /testbed; sed -n 215,960p src/transformers/models/bart/modeling_bart.py
~~~

**Result 5**

~~~
exit code 0, 3.2s
436
e84786aa consistent ignore keys + make private (#8737)
1cd9be2a gpt2 and t5 parallel modeling (#8696)
1073a2bd Switch `return_dict` to `True` by default. (#8530)
42e2d02e [T5] Bug correction & Refactor (#8518)
02bdfc02 using multi_gpu consistently (#8446)
tests/test_modeling_albert.py:216:class AlbertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_albert.py:218:    all_model_classes = (
tests/test_modeling_bart.py:132:class BARTModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_bart.py:133:    all_model_classes = (
tests/test_modeling_bert.py:363:class BertModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_bert.py:365:    all_model_classes = (
tests/test_modeling_bert_generation.py:186:class BertGenerationEncoderTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_bert_generation.py:188:    all_model_classes = (BertGenerationEncoder, BertGenerationDecoder) if is_torch_available() else ()
tests/test_modeling_blenderbot.py:91:class BlenderbotTesterMixin(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_blenderbot.py:94:        all_model_classes = (BlenderbotForConditionalGeneration,)
tests/test_modeling_blenderbot.py:97:        all_model_classes = ()
tests/test_modeling_common.py:61:class ModelTesterMixin:
tests/test_modeling_common.py:64:    all_model_classes = ()
tests/test_modeling_common.py:248:    def test_attention_outputs(self):
tests/test_modeling_common.py:365:    def test_torchscript_output_attentions(self):
tests/test_modeling_common.py:370:    def test_torchscript_output_hidden_state(self):
tests/test_modeling_common.py:654:    def test_hidden_states_output(self):
tests/test_modeling_common.py:838:    def test_model_outputs_equivalence(self):
tests/test_modeling_ctrl.py:154:class CTRLModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_ctrl.py:156:    all_model_classes = (CTRLModel, CTRLLMHeadModel) if is_torch_available() else ()
tests/test_modeling_deberta.py:41:class DebertaModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_deberta.py:43:    all_model_classes = (
tests/test_modeling_distilbert.py:195:class DistilBertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_distilbert.py:197:    all_model_classes = (
tests/test_modeling_dpr.py:178:class DPRModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_dpr.py:180:    all_model_classes = (
tests/test_modeling_electra.py:274:class ElectraModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_electra.py:276:    all_model_classes = (
tests/test_modeling_flaubert.py:331:class FlaubertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_flaubert.py:333:    all_model_classes = (
tests/test_modeling_fsmt.py:124:class FSMTModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_fsmt.py:125:    all_model_classes = (FSMTModel, FSMTForConditionalGeneration) if is_torch_available() else ()
tests/test_modeling_funnel.py:348:class FunnelModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_funnel.py:351:    all_model_classes = (
tests/test_modeling_funnel.py:403:class FunnelBaseModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_funnel.py:406:    all_model_classes = (
tests/test_modeling_gpt2.py:387:class GPT2ModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_gpt2.py:389:    all_model_classes = (
tests/test_modeling_layoutlm.py:185:class LayoutLMModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_layoutlm.py:187:    all_model_classes = (
tests/test_modeling_longformer.py:274:class LongformerModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_longformer.py:279:    all_model_classes = (
tests/test_modeling_lxmert.py:522:class LxmertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_lxmert.py:524:    all_model_classes = (LxmertModel, LxmertForPreTraining, LxmertForQuestionAnswering) if is_torch_available() else ()
tests/test_modeling_lxmert.py:580:    def test_attention_outputs(self):
tests/test_modeling_lxmert.py:664:    def test_hidden_states_output(self):
tests/test_modeling_marian.py:61:    all_model_classes = (MarianMTModel,) if is_torch_available() else ()
tests/test_modeling_mbart.py:48:    all_model_classes = (MBartForConditionalGeneration,) if is_torch_available() else ()
tests/test_modeling_mobilebert.py:313:class MobileBertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_mobilebert.py:315:    all_model_classes = (
tests/test_modeling_openai.py:173:class OpenAIGPTModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_openai.py:175:    all_model_classes = (
tests/test_modeling_pegasus.py:44:    all_model_classes = (PegasusForConditionalGeneration,) if is_torch_available() else ()
tests/test_modeling_prophetnet.py:844:class ProphetNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_prophetnet.py:845:    all_model_classes = (ProphetNetModel, ProphetNetForConditionalGeneration) if is_torch_available() else ()
tests/test_modeling_prophetnet.py:907:    def test_attention_outputs(self):
tests/test_modeling_prophetnet.py:1016:class ProphetNetStandaloneDecoderModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_prophetnet.py:1017:    all_model_classes = (ProphetNetDecoder, ProphetNetForCausalLM) if is_torch_available() else ()
tests/test_modeling_prophetnet.py:1042:class ProphetNetStandaloneEncoderModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_prophetnet.py:1043:    all_model_classes = (ProphetNetEncoder,) if is_torch_available() else ()
tests/test_modeling_reformer.py:495:class ReformerTesterMixin:
tests/test_modeling_reformer.py:575:class ReformerLocalAttnModelTest(ReformerTesterMixin, GenerationTesterMixin, ModelTesterMixin, unittest.TestCase):
tests/test_modeling_reformer.py:576:    all_model_classes = (
tests/test_modeling_reformer.py:635:class ReformerLSHAttnModelTest(ReformerTesterMixin, ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_reformer.py:636:    all_model_classes = (
tests/test_modeling_roberta.py:270:class RobertaModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_roberta.py:272:    all_model_classes = (
tests/test_modeling_squeezebert.py:216:class SqueezeBertModelTest(ModelTesterMixin, unittest.TestCase):
tests/test_modeling_squeezebert.py:218:    all_model_classes = (
tests/test_modeling_t5.py:472:class T5ModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_t5.py:474:    all_model_classes = (T5Model, T5ForConditionalGeneration) if is_torch_available() else ()
tests/test_modeling_tf_albert.py:228:class TFAlbertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_albert.py:230:    all_model_classes = (
tests/test_modeling_tf_bart.py:105:class TestTFBart(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_bart.py:106:    all_model_classes = (TFBartForConditionalGeneration, TFBartModel) if is_tf_available() else ()
tests/test_modeling_tf_bart.py:154:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_bart.py:158:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_bert.py:259:class TFBertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_bert.py:261:    all_model_classes = (
tests/test_modeling_tf_blenderbot.py:43:class TestTFBlenderbotCommon(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_blenderbot.py:44:    all_model_classes = (TFBlenderbotForConditionalGeneration,) if is_tf_available() else ()
tests/test_modeling_tf_blenderbot.py:61:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_blenderbot.py:65:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_common.py:73:class TFModelTesterMixin:
tests/test_modeling_tf_common.py:76:    all_model_classes = ()
tests/test_modeling_tf_common.py:168:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_common.py:201:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_common.py:512:    def test_attention_outputs(self):
tests/test_modeling_tf_common.py:574:    def test_hidden_states_output(self):
tests/test_modeling_tf_common.py:625:    def test_model_outputs_equivalence(self):
tests/test_modeling_tf_ctrl.py:155:class TFCTRLModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_ctrl.py:157:    all_model_classes = (TFCTRLModel, TFCTRLLMHeadModel) if is_tf_available() else ()
tests/test_modeling_tf_distilbert.py:172:class TFDistilBertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_distilbert.py:174:    all_model_classes = (
tests/test_modeling_tf_dpr.py:175:class TFDPRModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_dpr.py:177:    all_model_classes = (
tests/test_modeling_tf_dpr.py:230:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_electra.py:193:class TFElectraModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_electra.py:195:    all_model_classes = (
tests/test_modeling_tf_flaubert.py:277:class TFFlaubertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_flaubert.py:279:    all_model_classes = (
tests/test_modeling_tf_flaubert.py:332:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_flaubert.py:336:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_flaubert.py:346:    def test_output_embeds_base_model(self):
tests/test_modeling_tf_funnel.py:329:class TFFunnelModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_funnel.py:330:    all_model_classes = (
tests/test_modeling_tf_funnel.py:371:class TFFunnelBaseModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_funnel.py:372:    all_model_classes = (
tests/test_modeling_tf_gpt2.py:298:class TFGPT2ModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_gpt2.py:300:    all_model_classes = (TFGPT2Model, TFGPT2LMHeadModel, TFGPT2DoubleHeadsModel) if is_tf_available() else ()
tests/test_modeling_tf_longformer.py:286:class TFLongformerModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_longformer.py:288:    all_model_classes = (
tests/test_modeling_tf_longformer.py:341:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_lxmert.py:360:class TFLxmertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_lxmert.py:362:    all_model_classes = (TFLxmertModel, TFLxmertForPreTraining) if is_tf_available() else ()
tests/test_modeling_tf_lxmert.py:385:    def test_attention_outputs(self):
tests/test_modeling_tf_lxmert.py:452:    def test_hidden_states_output(self):
tests/test_modeling_tf_lxmert.py:681:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_lxmert.py:715:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_marian.py:41:class TestTFMarianCommon(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_marian.py:42:    all_model_classes = (TFMarianMTModel,) if is_tf_available() else ()
tests/test_modeling_tf_marian.py:59:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_marian.py:63:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_mbart.py:39:class TestTFMBartCommon(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_mbart.py:40:    all_model_classes = (TFMBartForConditionalGeneration,) if is_tf_available() else ()
tests/test_modeling_tf_mbart.py:57:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_mbart.py:61:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_mobilebert.py:42:class TFMobileBertModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_mobilebert.py:44:    all_model_classes = (
tests/test_modeling_tf_openai.py:177:class TFOpenAIGPTModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_openai.py:179:    all_model_classes = (
tests/test_modeling_tf_pegasus.py:44:class TestTFPegasusCommon(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_pegasus.py:45:    all_model_classes = (TFPegasusForConditionalGeneration,) if is_tf_available() else ()
tests/test_modeling_tf_pegasus.py:62:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_pegasus.py:66:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_roberta.py:175:class TFRobertaModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_roberta.py:177:    all_model_classes = (
tests/test_modeling_tf_t5.py:244:class TFT5ModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_t5.py:247:    all_model_classes = (TFT5Model, TFT5ForConditionalGeneration) if is_tf_available() else ()
tests/test_modeling_tf_t5.py:290:    def test_saved_model_with_attentions_output(self):
tests/test_modeling_tf_t5.py:294:    def test_saved_model_with_hidden_states_output(self):
tests/test_modeling_tf_transfo_xl.py:142:class TFTransfoXLModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_transfo_xl.py:144:    all_model_classes = (TFTransfoXLModel, TFTransfoXLLMHeadModel) if is_tf_available() else ()
tests/test_modeling_tf_xlm.py:279:class TFXLMModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_xlm.py:281:    all_model_classes = (
tests/test_modeling_tf_xlnet.py:333:class TFXLNetModelTest(TFModelTesterMixin, unittest.TestCase):
tests/test_modeling_tf_xlnet.py:335:    all_model_classes = (
tests/test_modeling_transfo_xl.py:159:class TransfoXLModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_transfo_xl.py:160:    all_model_classes = (TransfoXLModel, TransfoXLLMHeadModel) if is_torch_available() else ()
tests/test_modeling_xlm.py:334:class XLMModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_xlm.py:336:    all_model_classes = (
tests/test_modeling_xlnet.py:482:class XLNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
tests/test_modeling_xlnet.py:483:    all_model_classes = (
tests/test_modeling_xlnet.py:534:    def test_xlnet_base_model_with_att_output(self):

~~~

**Result 6**

~~~
exit code 0, 0.2s
    lin_layer = nn.Linear(vocab_size, emb_size, bias=False)
    lin_layer.weight.data = emb.weight.data
    return lin_layer


def shift_tokens_right(input_ids, pad_token_id):
    """Shift input ids one token to the right, and wrap the last non pad token (usually <eos>)."""
    prev_output_tokens = input_ids.clone()
    index_of_eos = (input_ids.ne(pad_token_id).sum(dim=1) - 1).unsqueeze(-1)
    prev_output_tokens[:, 0] = input_ids.gather(1, index_of_eos).squeeze()
    prev_output_tokens[:, 1:] = input_ids[:, :-1]
    return prev_output_tokens


def make_padding_mask(input_ids, padding_idx=1):
    """True for pad tokens"""
    padding_mask = input_ids.eq(padding_idx)
    if not padding_mask.any():
        padding_mask = None
    return padding_mask


# Helper Modules


class EncoderLayer(nn.Module):
    def __init__(self, config: BartConfig):
        super().__init__()
        self.embed_dim = config.d_model
        self.self_attn = Attention(self.embed_dim, config.encoder_attention_heads, dropout=config.attention_dropout)
        self.normalize_before = config.normalize_before
        self.self_attn_layer_norm = LayerNorm(self.embed_dim)
        self.dropout = config.dropout
        self.activation_fn = ACT2FN[config.activation_function]
        self.activation_dropout = config.activation_dropout
        self.fc1 = nn.Linear(self.embed_dim, config.encoder_ffn_dim)
        self.fc2 = nn.Linear(config.encoder_ffn_dim, self.embed_dim)
        self.final_layer_norm = LayerNorm(self.embed_dim)

    def forward(self, x, encoder_padding_mask, output_attentions=False):
        """
        Args:
            x (Tensor): input to the layer of shape `(seq_len, batch, embed_dim)`
            encoder_padding_mask (ByteTensor): binary ByteTensor of shape
                `(batch, src_len)` where padding elements are indicated by ``1``.
            for t_tgt, t_src is excluded (or masked out), =0 means it is
            included in attention

        Returns:
            encoded output of shape `(seq_len, batch, embed_dim)`
        """
        residual = x
        if self.normalize_before:
            x = self.self_attn_layer_norm(x)
        x, attn_weights = self.self_attn(
            query=x, key=x, key_padding_mask=encoder_padding_mask, output_attentions=output_attentions
        )
        x = F.dropout(x, p=self.dropout, training=self.training)
        x = residual + x
        if not self.normalize_before:
            x = self.self_attn_layer_norm(x)

        residual = x
        if self.normalize_before:
            x = self.final_layer_norm(x)
        x = self.activation_fn(self.fc1(x))
        x = F.dropout(x, p=self.activation_dropout, training=self.training)
        x = self.fc2(x)
        x = F.dropout(x, p=self.dropout, training=self.training)
        x = residual + x
        if not self.normalize_before:
            x = self.final_layer_norm(x)
        if torch.isinf(x).any() or torch.isnan(x).any():
            clamp_value = torch.finfo(x.dtype).max - 1000
            x = torch.clamp(x, min=-clamp_value, max=clamp_value)
        return x, attn_weights


class BartEncoder(nn.Module):
    """
    Transformer encoder consisting of *config.encoder_layers* self attention layers. Each layer is a
    :class:`EncoderLayer`.

    Args:
        config: BartConfig
    """

    def __init__(self, config: BartConfig, embed_tokens):
        super().__init__()

        self.dropout = config.dropout
        self.layerdrop = config.encoder_layerdrop

        embed_dim = embed_tokens.embedding_dim
        self.embed_scale = math.sqrt(embed_dim) if config.scale_embedding else 1.0
        self.padding_idx = embed_tokens.padding_idx
        self.max_source_positions = config.max_position_embeddings

        self.embed_tokens = embed_tokens
        if config.static_position_embeddings:
            self.embed_positions = SinusoidalPositionalEmbedding(
                config.max_position_embeddings, embed_dim, self.padding_idx
            )
        else:
            self.embed_positions = LearnedPositionalEmbedding(
                config.max_position_embeddings,
                embed_dim,
                self.padding_idx,
                config.extra_pos_embeddings,
            )
        self.layers = nn.ModuleList([EncoderLayer(config) for _ in range(config.encoder_layers)])
        self.layernorm_embedding = LayerNorm(embed_dim) if config.normalize_embedding else nn.Identity()
        # mbart has one extra layer_norm
        self.layer_norm = LayerNorm(config.d_model) if config.add_final_layer_norm else None

    def forward(
        self, input_ids, attention_mask=None, output_attentions=False, output_hidden_states=False, return_dict=True
    ):
        """
        Args:
            input_ids (LongTensor): tokens in the source language of shape
                `(batch, src_len)`
            attention_mask (torch.LongTensor): indicating which indices are padding tokens

        Returns:
            BaseModelOutput or Tuple comprised of:

                - **x** (Tensor): the last encoder layer's output of shape `(src_len, batch, embed_dim)`
                - **encoder_states** (tuple(torch.FloatTensor)): all intermediate hidden states of shape `(src_len,
                  batch, embed_dim)`. Only populated if *output_hidden_states:* is True.
                - **all_attentions** (tuple(torch.FloatTensor)): Attention weights for each layer.
                During training might not be of length n_layers because of layer dropout.
        """
        # check attention mask and invert
        if attention_mask is not None:
            attention_mask = invert_mask(attention_mask)

        inputs_embeds = self.embed_tokens(input_ids) * self.embed_scale
        embed_pos = self.embed_positions(input_ids)
        x = inputs_embeds + embed_pos
        x = self.layernorm_embedding(x)
        x = F.dropout(x, p=self.dropout, training=self.training)

        # B x T x C -> T x B x C
        x = x.transpose(0, 1)

        e
...[13751 characters omitted]...

        src_len = k.size(1)
        assert key_padding_mask is None or key_padding_mask.shape == (bsz, src_len)
        attn_weights = torch.bmm(q, k.transpose(1, 2))
        assert attn_weights.size() == (bsz * self.num_heads, tgt_len, src_len)

        if attn_mask is not None:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len) + attn_mask
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)

        # Note: deleted workaround to get around fork/join parallelism not supporting Optional types. on 2020/10/15

        if key_padding_mask is not None:  # don't attend to padding symbols
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)
            reshaped = key_padding_mask.unsqueeze(1).unsqueeze(2)
            attn_weights = attn_weights.masked_fill(reshaped, float("-inf"))
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)
        attn_weights = F.softmax(attn_weights, dim=-1)
        attn_probs = F.dropout(attn_weights, p=self.dropout, training=self.training)

        assert v is not None
        attn_output = torch.bmm(attn_probs, v)
        assert attn_output.size() == (bsz * self.num_heads, tgt_len, self.head_dim)
        attn_output = attn_output.transpose(0, 1).contiguous().view(tgt_len, bsz, embed_dim)
        attn_output = self.out_proj(attn_output)
        if output_attentions:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)
        else:
            attn_weights = None
        return attn_output, attn_weights

    def _concat_saved_state(self, k, v, saved_state, static_kv, bsz) -> Tuple[Tensor]:
        # saved states are stored with shape (bsz, num_heads, seq_len, head_dim)
        prev_K = saved_state["prev_key"].view(bsz * self.num_heads, -1, self.head_dim)
        prev_V = saved_state["prev_value"].view(bsz * self.num_heads, -1, self.head_dim)
        new_K = prev_K if static_kv else torch.cat([prev_K, k], dim=1)
        new_V = prev_V if static_kv else torch.cat([prev_V, v], dim=1)
        return new_K, new_V


class BartClassificationHead(nn.Module):
    """Head for sentence-level classification tasks."""

    # This can trivially be shared with RobertaClassificationHead

    def __init__(
        self,
        input_dim,
        inner_dim,
        num_classes,
        pooler_dropout,
    ):
        super().__init__()
        self.dense = nn.Linear(input_dim, inner_dim)
        self.dropout = nn.Dropout(p=pooler_dropout)
        self.out_proj = nn.Linear(inner_dim, num_classes)

    def forward(self, x):
        x = self.dropout(x)
        x = self.dense(x)
        x = torch.tanh(x)
        x = self.dropout(x)
        x = self.out_proj(x)
        return x


class LearnedPositionalEmbedding(nn.Embedding):
    """
    This module learns positional embeddings up to a fixed maximum size. Padding ids are ignored by either offsetting
    based on padding_idx or by setting padding_idx to None and ensuring that the appropriate position ids are passed to
    the forward function.
    """

    def __init__(self, num_embeddings: int, embedding_dim: int, padding_idx: int, offset):
        # Bart is set up so that if padding_idx is specified then offset the embedding ids by 2
        # and adjust num_embeddings appropriately. Other models dont have this hack
        self.offset = offset
        assert padding_idx is not None
        num_embeddings += offset
        super().__init__(num_embeddings, embedding_dim, padding_idx=padding_idx)

    def forward(self, input_ids, use_cache=False):
        """Input is expected to be of size [bsz x seqlen]."""
        bsz, seq_len = input_ids.shape[:2]
        if use_cache:
            positions = input_ids.data.new(1, 1).fill_(seq_len - 1)  # called before slicing
        else:
            # starts at 0, ends at 1-seq_len
            positions = torch.arange(seq_len, dtype=torch.long, device=self.weight.device)
        return super().forward(positions + self.offset)


def LayerNorm(normalized_shape, eps=1e-5, elementwise_affine=True):
    if torch.cuda.is_available():
        try:
            from apex.normalization import FusedLayerNorm

            return FusedLayerNorm(normalized_shape, eps, elementwise_affine)
        except ImportError:
            pass
    return torch.nn.LayerNorm(normalized_shape, eps, elementwise_affine)


def fill_with_neg_inf(t):
    """FP16-compatible function that fills a input_ids with -inf."""
    return t.float().fill_(float("-inf")).type_as(t)


# Public API
def _get_shape(t):
    return getattr(t, "shape", None)


@add_start_docstrings(
    "The bare BART Model outputting raw hidden-states without any specific head on top.",
    BART_START_DOCSTRING,
)
class BartModel(PretrainedBartModel):
    def __init__(self, config: BartConfig):
        super().__init__(config)

        padding_idx, vocab_size = config.pad_token_id, config.vocab_size
        self.shared = nn.Embedding(vocab_size, config.d_model, padding_idx)

        self.encoder = BartEncoder(config, self.shared)
        self.decoder = BartDecoder(config, self.shared)

        self.init_weights()

    @add_start_docstrings_to_model_forward(BART_INPUTS_DOCSTRING)
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="facebook/bart-large",
        output_type=Seq2SeqModelOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids,
        attention_mask=None,
        decoder_input_ids=None,
        decoder_attention_mask=None,
        encoder_outputs: Optional[Tuple] = None,
        past_key_values=None,
        use_cache=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):

        if decoder_input_ids is None:
            use_cache = False

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        use_cache = use_cache if use_cache is not None else self.config.use_cache
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # make masks if user doesn't supply
        if not use_cache:
            decoder_input_ids, decoder_padding_mask, causal_mask = _prepare_bart_decoder_inputs(
                self.config,
                input_ids,
                decoder_input_ids=decoder_input_ids,
                decoder_padding_mask=decoder_attention_mask,
                causal_mask_dtype=self.shared.weight.dtype,
            )
        else:
            decoder_padding_mask, causal_mask = None, None

        assert decoder_input_ids is not None

        if encoder_outputs is None:
            encoder_outputs = self.encoder(
                input_ids=input_ids,
                attention_mask=attention_mask,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
            )
        # If the user passed a tuple for encoder_outputs, we wrap it in a BaseModelOutput when return_dict=False
        elif return_dict and not isinstance(encoder_outputs, BaseModelOutput):
            encoder_outputs = BaseModelOutput(
                last_hidden_state=encoder_outputs[0],
                hidden_states=encoder_outputs[1] if len(encoder_outputs) > 1 else None,
                attentions=encoder_outputs[2] if len(encoder_outputs) > 2 else None,
            )

        # decoder outputs consists of (dec_features, layer_state, dec_hidden, dec_attn)
        decoder_outputs = self.decoder(
            decoder_input_ids,
            encoder_outputs[0],
            attention_mask,
            decoder_padding_mask,
            decoder_causal_mask=causal_mask,
            past_key_values=past_key_values,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        if not return_dict:
            return decoder_outputs + encoder_outputs

        return Seq2SeqModelOutput(
            last_hidden_state=decoder_outputs.last_hidden_state,
            past_key_values=decoder_outputs.past_key_values,
            decoder_hidden_states=decoder_outputs.hidden_states,
            decoder_attentions=decoder_outputs.attentions,
            cross_attentions=decoder_outputs.cross_attentions,
            encoder_last_hidden_state=encoder_outputs.last_hidden_state,
            encoder_hidden_states=encoder_outputs.hidden_states,
            encoder_attentions=encoder_outputs.attentions,
        )

    def get_input_embeddings(self):
        return self.shared

    def set_input_embeddings(self, value):
        self.shared = value
        self.encoder.embed_tokens = self.shared
        self.decoder.embed_tokens = self.shared

    def get_output_embeddings(self):
        return _make_linear_from_emb(self.shared)  # make it on the fly


@add_start_docstrings(
    "The BART Model with a language modeling head. Can be used for summarization.", BART_START_DOCSTRING
)
class BartForConditionalGeneration(PretrainedBartModel):
    base_model_prefix = "model"
    _keys_to_ignore_on_load_missing = [r"final_logits_bias", r"encoder\.version", r"decoder\.version"]

    def __init__(self, config: BartConfig):
        super().__init__(config)
        base_model = BartModel(config)
        self.model = base_model
        self.register_buffer("final_logits_bias", torch.zeros((1, self.model.shared.num_embeddings)))

    def resize_token_embeddings(self, new_num_tokens: int) -> nn.Embedding:
        old_num_tokens = self.model.shared.num_embeddings
        new_embeddings = super().resize_token_embeddings(new_num_tokens)
        self.model.shared = new_embeddings

~~~

#### 7. bash

~~~
cd /testbed; grep -nE "transpose\(|permute\(" src/transformers/models/{fsmt,t5,transfo_xl,funnel,flaubert}/modeling_[!tf]*.py src/transformers/models/{fsmt/modeling_fsmt,t5/modeling_t5,transfo_xl/modeling_transfo_xl,funnel/modeling_funnel,flaubert/modeling_flaubert}.py 2>/dev/null; sed -n 340,395p src/transformers/models/bart/modeling_bart.py; echo -------; sed -n 395,765p src/transformers/models/bart/modeling_bart.py
~~~

#### 8. bash

~~~
cd /testbed; sed -n 205,260p tests/test_modeling_common.py; sed -n 836,935p tests/test_modeling_common.py; sed -n 575,780p tests/test_modeling_lxmert.py; sed -n 495,660p tests/test_modeling_reformer.py; sed -n 155,215p tests/test_modeling_transfo_xl.py; sed -n 480,560p tests/test_modeling_xlnet.py
~~~

**Result 7**

~~~
exit code 0, 1.7s
src/transformers/models/fsmt/modeling_fsmt.py:463:        x = x.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:483:            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)
src/transformers/models/fsmt/modeling_fsmt.py:486:        x = x.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:658:        x = x.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:659:        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:695:            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)
src/transformers/models/fsmt/modeling_fsmt.py:696:        x = x.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:697:        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:750:        return tensor.contiguous().view(seq_len, bsz * self.num_heads, self.head_dim).transpose(0, 1)
src/transformers/models/fsmt/modeling_fsmt.py:805:        attn_weights = torch.bmm(q, k.transpose(1, 2))
src/transformers/models/fsmt/modeling_fsmt.py:835:        attn_output = attn_output.transpose(0, 1).contiguous().view(tgt_len, bsz, embed_dim)
src/transformers/models/t5/modeling_t5.py:160:            array = np.transpose(array)
src/transformers/models/t5/modeling_t5.py:398:        values = values.permute([2, 0, 1]).unsqueeze(0)  # shape (1, num_heads, query_length, key_length)
src/transformers/models/t5/modeling_t5.py:435:            return states.view(batch_size, -1, self.n_heads, self.key_value_proj_dim).transpose(1, 2)
src/transformers/models/t5/modeling_t5.py:439:            return states.transpose(1, 2).contiguous().view(batch_size, -1, self.inner_dim)
src/transformers/models/t5/modeling_t5.py:475:            query_states, key_states.transpose(3, 2)
src/transformers/models/transfo_xl/modeling_transfo_xl.py:146:            array = np.transpose(array)
src/transformers/models/transfo_xl/modeling_transfo_xl.py:865:            input_ids = input_ids.transpose(0, 1).contiguous()
src/transformers/models/transfo_xl/modeling_transfo_xl.py:868:            inputs_embeds = inputs_embeds.transpose(0, 1).contiguous()
src/transformers/models/transfo_xl/modeling_transfo_xl.py:948:            hids = tuple(t.transpose(0, 1).contiguous() for t in hids)
src/transformers/models/transfo_xl/modeling_transfo_xl.py:953:            attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)
src/transformers/models/transfo_xl/modeling_transfo_xl.py:955:        core_out = core_out.transpose(0, 1).contiguous()
src/transformers/models/funnel/modeling_funnel.py:153:                array = np.transpose(array)
src/transformers/models/flaubert/modeling_flaubert.py:189:        # input_ids = input_ids.transpose(0, 1)  # batch size as dimension 0
src/transformers/models/flaubert/modeling_flaubert.py:206:            # position_ids = position_ids.transpose(0, 1)
src/transformers/models/flaubert/modeling_flaubert.py:211:            # langs = langs.transpose(0, 1)
src/transformers/models/flaubert/modeling_flaubert.py:301:        # tensor = tensor.transpose(0, 1)
            BaseModelOutput or Tuple comprised of:

                - **x** (Tensor): the last encoder layer's output of shape `(src_len, batch, embed_dim)`
                - **encoder_states** (tuple(torch.FloatTensor)): all intermediate hidden states of shape `(src_len,
                  batch, embed_dim)`. Only populated if *output_hidden_states:* is True.
                - **all_attentions** (tuple(torch.FloatTensor)): Attention weights for each layer.
                During training might not be of length n_layers because of layer dropout.
        """
        # check attention mask and invert
        if attention_mask is not None:
            attention_mask = invert_mask(attention_mask)

        inputs_embeds = self.embed_tokens(input_ids) * self.embed_scale
        embed_pos = self.embed_positions(input_ids)
        x = inputs_embeds + embed_pos
        x = self.layernorm_embedding(x)
        x = F.dropout(x, p=self.dropout, training=self.training)

        # B x T x C -> T x B x C
        x = x.transpose(0, 1)

        encoder_states = [] if output_hidden_states else None
        all_attentions = () if output_attentions else None
        for encoder_layer in self.layers:
            if output_hidden_states:
                encoder_states.append(x)
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            dropout_probability = random.uniform(0, 1)
            if self.training and (dropout_probability < self.layerdrop):  # skip the layer
                attn = None
            else:
                x, attn = encoder_layer(x, attention_mask, output_attentions=output_attentions)

            if output_attentions:
                all_attentions = all_attentions + (attn,)

        if self.layer_norm:
            x = self.layer_norm(x)
        if output_hidden_states:
            encoder_states.append(x)
            # T x B x C -> B x T x C
            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)

        # T x B x C -> B x T x C
        x = x.transpose(0, 1)

        if not return_dict:
            return tuple(v for v in [x, encoder_states, all_attentions] if v is not None)
        return BaseModelOutput(last_hidden_state=x, hidden_states=encoder_states, attentions=all_attentions)


class DecoderLayer(nn.Module):
    def __init__(self, config: BartConfig):
        super().__init__()
        self.embed_dim = config.d_model

-------

        self.self_attn = Attention(
            embed_dim=self.embed_dim,
            num_heads=config.decoder_attention_heads,
            dropout=config.attention_dropout,
        )
        self.dropout = config.dropout
        self.activation_fn = ACT2FN[config.activation_function]
        self.activation_dropout = config.activation_dropo
...[4421 characters omitted]...
ates,
        encoder_padding_mask,
        decoder_padding_mask,
        decoder_causal_mask,
        past_key_values=None,
        use_cache=False,
        output_attentions=False,
        output_hidden_states=False,
        return_dict=True,
    ):
        """
        Includes several features from "Jointly Learning to Align and Translate with Transformer Models" (Garg et al.,
        EMNLP 2019).

        Args:
            input_ids (LongTensor): previous decoder outputs of shape
                `(batch, tgt_len)`, for teacher forcing
            encoder_hidden_states: output from the encoder, used for
                encoder-side attention
            encoder_padding_mask: for ignoring pad tokens
            past_key_values (dict or None): dictionary used for storing state during generation

        Returns:
            BaseModelOutputWithPast or tuple:

                - the decoder's features of shape `(batch, tgt_len, embed_dim)`
                - the cache
                - hidden states
                - attentions
        """

        # check attention mask and invert
        if encoder_padding_mask is not None:
            encoder_padding_mask = invert_mask(encoder_padding_mask)

        # embed positions
        positions = self.embed_positions(input_ids, use_cache=use_cache)

        if use_cache:
            input_ids = input_ids[:, -1:]
            positions = positions[:, -1:]

        x = self.embed_tokens(input_ids) * self.embed_scale
        if self.do_blenderbot_90_layernorm:
            x = self.layernorm_embedding(x)
            x += positions
        else:
            x += positions
            x = self.layernorm_embedding(x)

        x = F.dropout(x, p=self.dropout, training=self.training)

        # Convert to Bart output format: (BS, seq_len, model_dim) ->  (seq_len, BS, model_dim)
        x = x.transpose(0, 1)
        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        # decoder layers
        all_hidden_states = () if output_hidden_states else None
        all_self_attns = () if output_attentions else None
        all_cross_attentions = () if output_attentions else None
        next_decoder_cache: List[Dict] = []
        for idx, decoder_layer in enumerate(self.layers):
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            if output_hidden_states:
                all_hidden_states += (x,)
            dropout_probability = random.uniform(0, 1)
            if self.training and (dropout_probability < self.layerdrop):
                continue

            layer_state = past_key_values[idx] if past_key_values is not None else None

            x, layer_self_attn, layer_past, layer_cross_attn = decoder_layer(
                x,
                encoder_hidden_states,
                encoder_attn_mask=encoder_padding_mask,
                decoder_padding_mask=decoder_padding_mask,
                layer_state=layer_state,
                causal_mask=decoder_causal_mask,
                output_attentions=output_attentions,
            )

            if use_cache:
                next_decoder_cache.append(layer_past.copy())

            if output_attentions:
                all_self_attns += (layer_self_attn,)
                all_cross_attentions += (layer_cross_attn,)

        if self.layer_norm:  # if config.add_final_layer_norm (mBART)
            x = self.layer_norm(x)

        # Convert to standard output format: (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)
        if output_hidden_states:
            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)
        x = x.transpose(0, 1)
        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        next_cache = next_decoder_cache if use_cache else None
        if not return_dict:
            return tuple(
                v for v in [x, next_cache, all_hidden_states, all_self_attns, all_cross_attentions] if v is not None
            )
        return BaseModelOutputWithPastAndCrossAttentions(
            last_hidden_state=x,
            past_key_values=next_cache,
            hidden_states=all_hidden_states,
            attentions=all_self_attns,
            cross_attentions=all_cross_attentions,
        )


def _reorder_buffer(attn_cache: Dict, new_order) -> Dict:
    for k, input_buffer_k in attn_cache.items():
        if input_buffer_k is not None:
            attn_cache[k] = input_buffer_k.index_select(0, new_order)
    return attn_cache


class Attention(nn.Module):
    """Multi-headed attention from 'Attention Is All You Need' paper"""

    def __init__(
        self,
        embed_dim,
        num_heads,
        dropout=0.0,
        bias=True,
        encoder_decoder_attention=False,  # otherwise self_attention
    ):
        super().__init__()
        self.embed_dim = embed_dim
        self.num_heads = num_heads
        self.dropout = dropout
        self.head_dim = embed_dim // num_heads
        assert self.head_dim * num_heads == self.embed_dim, "embed_dim must be divisible by num_heads"
        self.scaling = self.head_dim ** -0.5

        self.encoder_decoder_attention = encoder_decoder_attention
        self.k_proj = nn.Linear(embed_dim, embed_dim, bias=bias)
        self.v_proj = nn.Linear(embed_dim, embed_dim, bias=bias)
        self.q_proj = nn.Linear(embed_dim, embed_dim, bias=bias)
        self.out_proj = nn.Linear(embed_dim, embed_dim, bias=bias)
        self.cache_key = "encoder_decoder" if self.encoder_decoder_attention else "self"

    def _shape(self, tensor, seq_len, bsz):
        return tensor.contiguous().view(seq_len, bsz * self.num_heads, self.head_dim).transpose(0, 1)

    def forward(
        self,
        query,
        key: Tensor,
        key_padding_mask: Optional[Tensor] = None,
        layer_state: Optional[Dict[str, Tensor]] = None,
        attn_mask: Optional[Tensor] = None,
        output_attentions=False,
    ) -> Tuple[Tensor, Optional[Tensor]]:
        """Input shape: Time(SeqLen) x Batch x Channel"""
        static_kv: bool = self.encoder_decoder_attention
        tgt_len, bsz, embed_dim = query.size()
        # get here for encoder decoder cause of static_kv
        if layer_state is not None:  # reuse k,v and encoder_padding_mask
            saved_state = layer_state.get(self.cache_key, {})
            if "prev_key" in saved_state and static_kv:
                # previous time steps are cached - no need to recompute key and value if they are static
                key = None
        else:
            # this branch is hit by encoder
            saved_state = None

        q = self.q_proj(query) * self.scaling
        if static_kv and key is None:  # cross-attention with cache
            k = v = None
        elif static_kv and key is not None:  # cross-attention no prev_key found in cache
            k = self.k_proj(key)
            v = self.v_proj(key)
        else:  # self-attention
            k = self.k_proj(query)
            v = self.v_proj(query)

        q = self._shape(q, tgt_len, bsz)
        if k is not None:
            k = self._shape(k, -1, bsz)
        if v is not None:
            v = self._shape(v, -1, bsz)

        if saved_state:
            k, v = self._concat_saved_state(k, v, saved_state, static_kv, bsz)

        # Update cache
        if isinstance(layer_state, dict):
            cached_shape = (bsz, self.num_heads, -1, self.head_dim)  # bsz must be first for reorder_cache
            layer_state[self.cache_key] = dict(prev_key=k.view(*cached_shape), prev_value=v.view(*cached_shape))

        src_len = k.size(1)
        assert key_padding_mask is None or key_padding_mask.shape == (bsz, src_len)
        attn_weights = torch.bmm(q, k.transpose(1, 2))
        assert attn_weights.size() == (bsz * self.num_heads, tgt_len, src_len)

        if attn_mask is not None:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len) + attn_mask
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)

        # Note: deleted workaround to get around fork/join parallelism not supporting Optional types. on 2020/10/15

        if key_padding_mask is not None:  # don't attend to padding symbols
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)
            reshaped = key_padding_mask.unsqueeze(1).unsqueeze(2)
            attn_weights = attn_weights.masked_fill(reshaped, float("-inf"))
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)
        attn_weights = F.softmax(attn_weights, dim=-1)
        attn_probs = F.dropout(attn_weights, p=self.dropout, training=self.training)

        assert v is not None
        attn_output = torch.bmm(attn_probs, v)
        assert attn_output.size() == (bsz * self.num_heads, tgt_len, self.head_dim)
        attn_output = attn_output.transpose(0, 1).contiguous().view(tgt_len, bsz, embed_dim)
        attn_output = self.out_proj(attn_output)
        if output_attentions:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)
        else:
            attn_weights = None
        return attn_output, attn_weights

    def _concat_saved_state(self, k, v, saved_state, static_kv, bsz) -> Tuple[Tensor]:
        # saved states are stored with shape (bsz, num_heads, seq_len, head_dim)
        prev_K = saved_state["prev_key"].view(bsz * self.num_heads, -1, self.head_dim)
        prev_V = saved_state["prev_value"].view(bsz * self.num_heads, -1, self.head_dim)
        new_K = prev_K if static_kv else torch.cat([prev_K, k], dim=1)
        new_V = prev_V if static_kv else torch.cat([prev_V, v], dim=1)
        return new_K, new_V


class BartClassificationHead(nn.Module):
    """Head for sentence-level classification tasks."""

    # This can trivially be shared with RobertaClassificationHead

    def __init__(
        self,
        input_dim,
        inner_dim,
        num_classes,
        pooler_dropout,
    ):

~~~

**Result 8**

~~~
exit code 0, 0.2s
                    "decoder_attention_mask",
                    "encoder_outputs",
                ]
                self.assertListEqual(arg_names[:5], expected_arg_names)
            else:
                expected_arg_names = ["input_ids"]
                self.assertListEqual(arg_names[:1], expected_arg_names)

    def test_training(self):
        if not self.model_tester.is_training:
            return

        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.return_dict = True

        for model_class in self.all_model_classes:
            if model_class in MODEL_MAPPING.values():
                continue
            model = model_class(config)
            model.to(torch_device)
            model.train()
            inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            loss = model(**inputs).loss
            loss.backward()

    def test_training_gradient_checkpointing(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        if not self.model_tester.is_training or not hasattr(config, "gradient_checkpointing"):
            return

        config.gradient_checkpointing = True
        config.return_dict = True

        for model_class in self.all_model_classes:
            if model_class in MODEL_MAPPING.values():
                continue
            model = model_class(config)
            model.to(torch_device)
            model.train()
            inputs = self._prepare_for_class(inputs_dict, model_class, return_labels=True)
            loss = model(**inputs).loss
            loss.backward()

    def test_attention_outputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.return_dict = True

        seq_len = getattr(self.model_tester, "seq_length", None)
        decoder_seq_length = getattr(self.model_tester, "decoder_seq_length", seq_len)
        encoder_seq_length = getattr(self.model_tester, "encoder_seq_length", seq_len)
        decoder_key_length = getattr(self.model_tester, "decoder_key_length", decoder_seq_length)
        encoder_key_length = getattr(self.model_tester, "key_length", encoder_seq_length)
        chunk_length = getattr(self.model_tester, "chunk_length", None)
        if chunk_length is not None and hasattr(self.model_tester, "num_hashes"):
            encoder_seq_length = encoder_seq_length * self.model_tester.num_hashes

            # self.assertTrue(check_same_values(model.transformer.wte, model.lm_head))

    def test_model_outputs_equivalence(self):

        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        def set_nan_tensor_to_zero(t):
            t[t != t] = 0
            return t

        def check_equivalence(model, tuple_inputs, dict_inputs, additional_kwargs={}):
            with torch.no_grad():
                tuple_output = model(**tuple_inputs, return_dict=False, **additional_kwargs)
                dict_output = model(**dict_inputs, return_dict=True, **additional_kwargs).to_tuple()

                def recursive_check(tuple_object, dict_object):
                    if isinstance(tuple_object, (List, Tuple)):
                        for tuple_iterable_value, dict_iterable_value in zip(tuple_object, dict_object):
                            recursive_check(tuple_iterable_value, dict_iterable_value)
                    elif tuple_object is None:
                        return
                    else:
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
            dict_inputs = self._prepare_
...[11293 characters omitted]...
f test_reformer_model_fp16_generate(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_model_fp16_generate(*config_and_inputs)

    @require_torch_multi_gpu
    def test_multi_gpu_data_parallel_forward(self):
        # Opt-out of this test.
        pass

    def test_for_sequence_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_for_sequence_classification(*config_and_inputs, is_decoder=False)


@require_torch
class ReformerLocalAttnModelTest(ReformerTesterMixin, GenerationTesterMixin, ModelTesterMixin, unittest.TestCase):
    all_model_classes = (
        (ReformerModel, ReformerModelWithLMHead, ReformerForSequenceClassification, ReformerForQuestionAnswering)
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (ReformerModelWithLMHead,) if is_torch_available() else ()
    test_pruning = False
    test_headmasking = False
    test_torchscript = False

    def prepare_kwargs(self):
        return {
            "batch_size": 13,
            "seq_length": 32,
            "is_training": True,
            "is_decoder": True,
            "use_input_mask": True,
            "use_labels": True,
            "vocab_size": 32,
            "attention_head_size": 16,
            "hidden_size": 32,
            "num_attention_heads": 2,
            "local_attn_chunk_length": 4,
            "local_num_chunks_before": 1,
            "local_num_chunks_after": 0,
            "chunk_size_lm_head": 0,
            "chunk_size_feed_forward": 0,
            "feed_forward_size": 32,
            "hidden_act": "gelu",
            "hidden_dropout_prob": 0.1,
            "local_attention_probs_dropout_prob": 0.1,
            "max_position_embeddings": 512,
            "initializer_range": 0.02,
            "axial_norm_std": 1.0,
            "layer_norm_eps": 1e-12,
            "axial_pos_embds": True,
            "axial_pos_shape": [4, 8],
            "axial_pos_embds_dim": [16, 16],
            "attn_layers": ["local", "local", "local", "local"],
            "pad_token_id": 0,
            "eos_token_id": 2,
            "scope": None,
            "hash_seed": 0,
            "num_labels": 2,
        }

    def setUp(self):
        tester_kwargs = self.prepare_kwargs()
        self.model_tester = ReformerModelTester(self, **tester_kwargs)
        self.config_tester = ConfigTester(self, config_class=ReformerConfig, hidden_size=37)

    @slow
    def test_model_from_pretrained(self):
        for model_name in REFORMER_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = ReformerModelWithLMHead.from_pretrained(model_name)
            self.assertIsNotNone(model)


@require_torch
class ReformerLSHAttnModelTest(ReformerTesterMixin, ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (
        (ReformerModel, ReformerModelWithLMHead, ReformerForSequenceClassification, ReformerForQuestionAnswering)
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (ReformerModelWithLMHead,) if is_torch_available() else ()
    test_pruning = False
    test_headmasking = False
    test_torchscript = False

    def prepare_kwargs(self):
        return {
            "batch_size": 13,
            "seq_length": 13,
            "use_input_mask": True,
            "use_labels": True,
            "is_training": False,
            "is_decoder": True,
            "vocab_size": 32,
            "attention_head_size": 16,
            "hidden_size": 64,
            "num_attention_heads": 2,
            "num_buckets": 2,
            "num_hashes": 4,
            "lsh_attn_chunk_length": 4,
        return config, inputs_dict


@require_torch
class TransfoXLModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (TransfoXLModel, TransfoXLLMHeadModel) if is_torch_available() else ()
    all_generative_model_classes = (TransfoXLLMHeadModel,) if is_torch_available() else ()
    test_pruning = False
    test_torchscript = False
    test_resize_embeddings = True

    def check_cutoffs_and_n_token(
        self, copied_cutoffs, layer, model_embed, model, model_class, resized_value, vocab_size
    ):
        # Check that the cutoffs were modified accordingly
        for i in range(len(copied_cutoffs)):
            if i < layer:
                self.assertEqual(model_embed.cutoffs[i], copied_cutoffs[i])
                if model_class == TransfoXLLMHeadModel:
                    self.assertEqual(model.crit.cutoffs[i], copied_cutoffs[i])
                if i < len(model.config.cutoffs):
                    self.assertEqual(model.config.cutoffs[i], copied_cutoffs[i])
            else:
                self.assertEqual(model_embed.cutoffs[i], copied_cutoffs[i] + resized_value)
                if model_class == TransfoXLLMHeadModel:
                    self.assertEqual(model.crit.cutoffs[i], copied_cutoffs[i] + resized_value)
                if i < len(model.config.cutoffs):
                    self.assertEqual(model.config.cutoffs[i], copied_cutoffs[i] + resized_value)

        self.assertEqual(model_embed.n_token, vocab_size + resized_value)
        if model_class == TransfoXLLMHeadModel:
            self.assertEqual(model.crit.n_token, vocab_size + resized_value)

    def setUp(self):
        self.model_tester = TransfoXLModelTester(self)
        self.config_tester = ConfigTester(self, config_class=TransfoXLConfig, d_embed=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_transfo_xl_model(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        output_result = self.model_tester.create_transfo_xl_model(*config_and_inputs)
        self.model_tester.check_transfo_xl_model_output(output_result)

    def test_transfo_xl_lm_head(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        output_result = self.model_tester.create_transfo_xl_lm_head(*config_and_inputs)
        self.model_tester.check_transfo_xl_lm_head_output(output_result)

    @require_torch_multi_gpu
    def test_multi_gpu_data_parallel_forward(self):
        # Opt-out of this test.
        pass

    @slow
    def test_model_from_pretrained(self):
        for model_name in TRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = TransfoXLModel.from_pretrained(model_name)

@require_torch
class XLNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (
        (
            XLNetModel,
            XLNetLMHeadModel,
            XLNetForTokenClassification,
            XLNetForSequenceClassification,
            XLNetForQuestionAnswering,
            XLNetForQuestionAnsweringSimple,
            XLNetForMultipleChoice,
        )
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (
        (XLNetLMHeadModel,) if is_torch_available() else ()
    )  # TODO (PVP): Check other models whether language generation is also applicable
    test_pruning = False

    # XLNet has 2 QA models -> need to manually set the correct labels for one of them here
    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False):
        inputs_dict = super()._prepare_for_class(inputs_dict, model_class, return_labels=return_labels)

        if return_labels:
            if model_class.__name__ == "XLNetForQuestionAnswering":
                inputs_dict["start_positions"] = torch.zeros(
                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
                )
                inputs_dict["end_positions"] = torch.zeros(
                    self.model_tester.batch_size, dtype=torch.long, device=torch_device
                )

        return inputs_dict

    def setUp(self):
        self.model_tester = XLNetModelTester(self)
        self.config_tester = ConfigTester(self, config_class=XLNetConfig, d_inner=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_xlnet_base_model(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_base_model(*config_and_inputs)

    def test_xlnet_base_model_use_cache(self):
        # checking that in auto-regressive mode, :obj:`use_cache` gives the same results
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_model_use_cache(*config_and_inputs)

    def test_xlnet_base_model_with_att_output(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_base_model_with_att_output(*config_and_inputs)

    def test_xlnet_lm_head(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_lm_head(*config_and_inputs)

    def test_xlnet_sequence_classif(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_sequence_classif(*config_and_inputs)

    def test_xlnet_token_classif(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_token_classif(*config_and_inputs)

    def test_xlnet_qa(self):
        self.model_tester.set_seed()
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_xlnet_qa(*config_and_inputs)

    @slow
    def test_model_from_pretrained(self):

~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_modeling_common.py",
 "old": "    def test_feed_forward_chunking(self):\n",
 "new": "    def test_retain_grad_hidden_states_attentions(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.output_hidden_states = True\n        config.output_attentions = True\n        config.return_dict = True\n\n        def flatten(value):\n            if isinstance(value, (list, tuple)):\n                return [tensor for item in value for tensor in flatten(item)]\n            return [] if value is None else [value]\n\n        for model_class in self.all_model_classes:\n            torch.manual_seed(0)\n            model = model_class(config)\n            model.to(torch_device)\n            model.eval()\n\n            outputs = model(**self._prepare_for_class(inputs_dict, model_class))\n            retained = {\n                f\"{name}[{i}]\": tensor\n                for name, value in outputs.items()\n                if name.endswith(\"hidden_states\") or name.endswith(\"attentions\")\n                for i, tensor in enumerate(flatten(value))\n            }\n            self.assertGreater(len(retained), 0)\n            for tensor in retained.values():\n                tensor.retain_grad()\n\n            outputs[0].flatten()[0].backward(retain_graph=True)\n\n            missing = [name for name, tensor in retained.items() if tensor.grad is None]\n            self.assertListEqual(missing, [], msg=f\"{model_class.__name__}: no gradient for {missing}\")\n\n    def test_feed_forward_chunking(self):\n"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/test_modeling_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q -n 4 $(ls tests/test_modeling_*.py | grep -v \"_tf_\\|flax\") -k retain_grad 2>&1 | grep -E \"^E  +(Asser|Runt|Attr|Type|[A-Z][a-z]+Error)|^FAILED|passed|^____\" | cut -c1-900",
 "timeout_s": 1500
}
~~~

**Result 10**

~~~
exit code 0, 26.3s
_______ BlenderbotTesterMixin.test_retain_grad_hidden_states_attentions ________
E           AssertionError: Lists differ: ['decoder_hidden_states[0]', 'decoder_hidd[239 chars][1]'] != []
___________ CTRLModelTest.test_retain_grad_hidden_states_attentions ____________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[138 chars][4]'] != []
___________ BARTModelTest.test_retain_grad_hidden_states_attentions ____________
E           AssertionError: Lists differ: ['decoder_hidden_states[0]', 'decoder_hidd[239 chars][1]'] != []
___________ FSMTModelTest.test_retain_grad_hidden_states_attentions ____________
E           AssertionError: Lists differ: ['decoder_hidden_states[0]', 'decoder_hidd[239 chars][1]'] != []
________ LongformerModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['attentions[0]', 'attentions[1]', 'attent[38 chars][4]'] != []
___________ GPT2ModelTest.test_retain_grad_hidden_states_attentions ____________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[53 chars][4]'] != []
________ ProphetNetModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['decoder_hidden_states[0]', 'decoder_hidd[791 chars][3]'] != []
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[101 chars][3]'] != []
_________ OpenAIGPTModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[53 chars][4]'] != []
__________ LxmertModelTest.test_retain_grad_hidden_states_attentions ___________
E           AssertionError: Lists differ: ['vision_hidden_states[1]'] != []
_____ ReformerLocalAttnModelTest.test_retain_grad_hidden_states_attentions _____
E           RuntimeError: can't retain_grad on Tensor that has requires_grad=False
______ ReformerLSHAttnModelTest.test_retain_grad_hidden_states_attentions ______
E           RuntimeError: can't retain_grad on Tensor that has requires_grad=False
________ SqueezeBertModelTest.test_retain_grad_hidden_states_attentions ________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[73 chars][5]'] != []
_________ TransfoXLModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[158 chars][4]'] != []
___________ XLNetModelTest.test_retain_grad_hidden_states_attentions ___________
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[158 chars][4]'] != []
E           AssertionError: Lists differ: ['hidden_states[0]', 'hidden_states[1]', '[213 chars][3]'] != []
FAILED tests/test_modeling_blenderbot.py::BlenderbotTesterMixin::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_ctrl.py::CTRLModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_bart.py::BARTModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_fsmt.py::FSMTModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_longformer.py::LongformerModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_gpt2.py::GPT2ModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_prophetnet.py::ProphetNetModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_prophetnet.py::ProphetNetStandaloneEncoderModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_openai.py::OpenAIGPTModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_lxmert.py::LxmertModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_reformer.py::ReformerLocalAttnModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_reformer.py::ReformerLSHAttnModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_squeezebert.py::SqueezeBertModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_transfo_xl.py::TransfoXLModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_xlnet.py::XLNetModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_prophetnet.py::ProphetNetStandaloneDecoderModelTest::test_retain_grad_hidden_states_attentions
16 failed, 15 passed, 37 warnings in 19.35s

~~~

#### 11. bash

~~~
cd /testbed/src/transformers/models; sed -n 455,492p fsmt/modeling_fsmt.py; echo; sed -n 640,715p fsmt/modeling_fsmt.py; echo =====CTRL; sed -n 55,205p ctrl/modeling_ctrl.py; sed -n 425,490p ctrl/modeling_ctrl.py
~~~

**Result 11**

~~~
exit code 0, 0.3s
            attention_mask = invert_mask(attention_mask)

        inputs_embeds = self.embed_tokens(input_ids) * self.embed_scale
        embed_pos = self.embed_positions(input_ids)
        x = inputs_embeds + embed_pos
        x = F.dropout(x, p=self.dropout, training=self.training)

        # B x T x C -> T x B x C
        x = x.transpose(0, 1)

        encoder_states = [] if output_hidden_states else None
        all_attentions = () if output_attentions else None
        for encoder_layer in self.layers:
            if output_hidden_states:
                encoder_states.append(x)
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            dropout_probability = random.uniform(0, 1)
            if self.training and (dropout_probability < self.layerdrop):  # skip the layer
                attn = None
            else:
                x, attn = encoder_layer(x, attention_mask, output_attentions=output_attentions)

            if output_attentions:
                all_attentions = all_attentions + (attn,)

        if output_hidden_states:
            encoder_states.append(x)
            # T x B x C -> B x T x C
            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)

        # T x B x C -> B x T x C
        x = x.transpose(0, 1)

        if not return_dict:
            return tuple(v for v in [x, encoder_states, all_attentions] if v is not None)
        return BaseModelOutput(last_hidden_state=x, hidden_states=encoder_states, attentions=all_attentions)



        """
        # check attention mask and invert
        if encoder_padding_mask is not None:
            encoder_padding_mask = invert_mask(encoder_padding_mask)

        # embed positions
        positions = self.embed_positions(input_ids)  # , use_cache=use_cache)

        if use_cache:
            input_ids = input_ids[:, -1:]
            positions = positions[:, -1:]  # happens after we embed them
            # assert input_ids.ne(self.padding_idx).any()

        x = self.embed_tokens(input_ids) * self.embed_scale
        x += positions
        x = F.dropout(x, p=self.dropout, training=self.training)

        # Convert to FSMT output format: (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)
        x = x.transpose(0, 1)
        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        # decoder layers
        all_hidden_states = () if output_hidden_states else None
        all_self_attns = () if output_attentions else None
        all_cross_attns = () if output_attentions else None
        next_decoder_cache = []
        for idx, decoder_layer in enumerate(self.layers):
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            if output_hidden_states:
                all_hidden_states += (x,)
            dropout_probability = random.uniform(0, 1)
            if self.training and (dropout_probability < self.layerdrop):
                continue

            layer_state = past_key_values[idx] if past_key_values is not None else None

            x, layer_self_attn, layer_past, layer_cross_attn = decoder_layer(
                x,
                encoder_hidden_states,
                encoder_attn_mask=encoder_padding_mask,
                decoder_padding_mask=decoder_padding_mask,
                layer_state=layer_state,
                causal_mask=decoder_causal_mask,
                output_attentions=output_attentions,
            )

            if use_cache:
                next_decoder_cache.append(layer_past.copy())

            if output_attentions:
                all_self_attns += (layer_self_attn,)
                all_cross_attns += (layer_cross_attn,)

        # Convert to standard output format: (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)
        if output_hidden_states:
            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)
        x = x.transpose(0, 1)
        encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        x = self.output_projection(x)

        next_cache = next_decoder_cache if use_cache else None

        if not return_dict:
            return tuple(
                v for v in [x, next_cache, all_hidden_states, all_self_attns, all_cross_attns] if v is not None
            )
        return BaseModelOutputWithPastAndCrossAttentions(
            last_hidden_state=x,
            past_key_values=next_cache,
            hidden_states=all_hidden_states,
            attentions=all_self_attns,
            cross_attentions=all_cross_attns,
        )


=====CTRL
    cosines = torch.cos(angle_rads[:, 1::2])

    pos_encoding = torch.cat([sines, cosines], dim=-1)
    return pos_encoding


def scaled_dot_product_attention(q, k, v, mask, attention_mask=None, head_mask=None):
    # calculate attention
    matmul_qk = torch.matmul(q, k.permute(0, 1, 3, 2))

    dk = k.shape[-1]
    scaled_attention_logits = matmul_qk / np.sqrt(dk)

    if mask is not None:
        nd, ns = scaled_attention_logits.size(-2), scaled_attention_logits.size(-1)
        scaled_attention_logits += mask[ns - nd : ns, :ns] * -1e4

    if attention_mask is not None:
        # Apply the attention mask
        scaled_attention_logits = scaled_attention_logits + attention_mask

    attention_weights = torch.softmax(scaled_attention_logits, dim=-1)

    # Mask heads if we want to
    if head_mask is not None:
        attention_weights = attention_weights * head_mask

    output = torch.matmul(attention_weights, v)

    return output, attention_weights


class MultiHeadAttention(torch.nn.Module):
    def __init__(self, d_model_size, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.d_model_size = d_model_size

        self.depth = int(d_model_size / self.num_heads)

        self.Wq = torch.nn.Linear(d_model_size, d_model_size)
        self.Wk = torch.nn.Linear(d_model_size, d_model_size)
        self.Wv = torch.nn.Linear(d_model_size, d_model_size)

        self.dense = torch.nn.Linear(d_model_size, d_model_size)
        self.pruned_heads = set()

    def prune_heads(self, heads):
        attention_head_size = self.d_model_size // self.num_heads
        if len(heads) == 0:
            return
        heads, index = find_pruneable_heads_and_indices(heads, self.num_heads, attention_head_size, self.pruned_heads)

        # Prune linear layers
        self.Wq = prune_linear_layer(self.Wq, index)
        self.Wk = prune_linear_layer(self.Wk, index)
        self.Wv = prune_linear_layer(self.Wv, index)
        self.dense = prune_linear_layer(self.dense, index, dim=1)

        # Update hyper params
        self.num_heads = self.num_heads - len(heads)
        self.d_model_size = attention_head_size * self.num_heads
        self.pruned_heads = self.pruned_heads.union(heads)

    def split_into_heads(self, x, batch_size):
        x = x.reshape(batch_size, -1, self.num_heads, self.depth)
        return x.permute([0, 2, 1, 3])

    def forward(
        self,
        v,
        k,
        q,
        mask,
        layer_past=None,
        attention_mask=None,
        head_mask=None,
        use_cache=False,
        output_attentions=False,
    ):
        batch_size = q.shape[0]

        q = self.Wq(q)
        k = self.Wk(k)
        v = self.Wv(v)

        q = self.split_into_heads(q, batch_size)
        k = self.split_into_heads(k, batch_size)
        v = self.split_into_heads(v, batch_size)
        if layer_past is not None:
            past_key, past_value = layer_past[0], layer_past[1]
            k = torch.cat((past_key, k), dim=-2)
            v = torch.cat((past_value, v), dim=-2)

        if use_cache is True:
            present = torch.stack((k, v))
        else:
            present = (None,)

        output = scaled_dot_product_attention(q, k, v, mask, attention_mask, head_mask)
        scaled_attention = output[0].permute([0, 2, 1, 3])
        attn = output[1]
        original_size_attention = scaled_attention.reshape(batch_size, -1, self.d_model_size)
        output = self.dense(original_size_attention)

        outputs = (output, present)
        if output_attentions:
            outputs = outputs + (attn,)
        return outputs


def point_wise_feed_forward_network(d_model_size, dff):
    return torch.nn.Sequential(torch.nn.Linear(d_model_size, dff), torch.nn.ReLU(), torch.nn.Linear(dff, d_model_size))


class EncoderLayer(torch.nn.Module):
    def __init__(self, d_model_size, num_heads, dff, rate=0.1):
        super().__init__()

        self.multi_head_attention = MultiHeadAttention(d_model_size, num_heads)
        self.ffn = point_wise_feed_forward_network(d_model_size, dff)

        self.layernorm1 = torch.nn.LayerNorm(d_model_size, eps=1e-6)
        self.layernorm2 = torch.nn.LayerNorm(d_model_size, eps=1e-6)

        self.dropout1 = torch.nn.Dropout(rate)
        self.dropout2 = torch.nn.Dropout(rate)

    def forward(
        self, x, mask, layer_past=None, attention_mask=None, head_mask=None, use_cache=False, output_attentions=False
    ):
        normed = self.layernorm1(x)
        attn_outputs = self.multi_head_attention(
            normed,
            normed,
            normed,
            mask,
            layer_past=layer_past,
            attention_mask=attention_mask,
            head_mask=head_mask,
            use_cache=use_cache,
            output_attentions=output_attentions,
        )
        attn_output = attn_outputs[0]
        attn_output = self.dropout1(attn_output)
        out1 = x + attn_output

        out2 = self.layernorm2(out1)
        ffn_output = self.ffn(out2)
        ffn_output = self.dropout2(ffn_output)
        out2 = out1 + ffn_output
            token_type_embeds *= np.sqrt(self.d_model_size)
        else:
            token_type_embeds = 0
        position_ids = position_ids.view(-1, input_shape[-1])

        if inputs_embeds is None:
            inputs_embeds = self.w(input_ids)
        # inputs_embeds = embedded.unsqueeze(0) if len(input_ids.shape)<2 else embedded
        seq_len = input_shape[-1]
        mask = torch.triu(torch.ones(seq_len + past_length, seq_len + past_length), 1).to(inputs_embeds.device)

        inputs_embeds *= np.sqrt(self.d_model_size)

        pos_embeds = self.pos_encoding[position_ids, :].to(inputs_embeds.device)

        hidden_states = inputs_embeds + pos_embeds + token_type_embeds

        hidden_states = self.dropout(hidden_states)

        output_shape = input_shape + (inputs_embeds.size(-1),)
        presents = () if use_cache else None
        all_hidden_states = () if output_hidden_states else None
        all_attentions = [] if output_attentions else None
        for i, (h, layer_past) in enumerate(zip(self.h, past_key_values)):
            if output_hidden_states:
                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)
            outputs = h(
                hidden_states,
                mask,
                layer_past=layer_past,
                attention_mask=attention_mask,
                head_mask=head_mask[i],
                use_cache=use_cache,
                output_attentions=output_attentions,
            )
            hidden_states, present = outputs[:2]
            if use_cache is True:
                presents = presents + (present,)

            if output_attentions:
                all_attentions.append(outputs[2])

        hidden_states = self.layernorm(hidden_states)
        hidden_states = hidden_states.view(*output_shape)
        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        if output_attentions:
            # let the number of heads free (-1) so we can extract attention even after head pruning
            attention_output_shape = input_shape[:-1] + (-1,) + all_attentions[0].shape[-2:]
            all_attentions = tuple(t.view(*attention_output_shape) for t in all_attentions)

        if not return_dict:
            return tuple(v for v in [hidden_states, presents, all_hidden_states, all_attentions] if v is not None)

        return BaseModelOutputWithPast(
            last_hidden_state=hidden_states,
            past_key_values=presents,
            hidden_states=all_hidden_states,
            attentions=all_attentions,
        )


@add_start_docstrings(
    """
    The CTRL Model transformer with a language modeling head on top (linear layer with weights tied to the input

~~~

#### 12. bash

~~~
cd /testbed/src/transformers/models; echo =====GPT2; sed -n 160,345p gpt2/modeling_gpt2.py; sed -n 690,780p gpt2/modeling_gpt2.py
~~~

**Result 12**

~~~
exit code 0, 0.3s
=====GPT2
        # Update hyper params
        self.split_size = (self.split_size // self.n_head) * (self.n_head - len(heads))
        self.n_head = self.n_head - len(heads)
        self.pruned_heads = self.pruned_heads.union(heads)

    def _attn(self, q, k, v, attention_mask=None, head_mask=None, output_attentions=False):
        w = torch.matmul(q, k)
        if self.scale:
            w = w / (float(v.size(-1)) ** 0.5)
        nd, ns = w.size(-2), w.size(-1)

        if not self.is_cross_attention:
            # if only "normal" attention layer implements causal mask
            mask = self.bias[:, :, ns - nd : ns, :ns]
            w = torch.where(mask.bool(), w, self.masked_bias.to(w.dtype))

        if attention_mask is not None:
            # Apply the attention mask
            w = w + attention_mask

        w = nn.Softmax(dim=-1)(w)
        w = self.attn_dropout(w)

        # Mask heads if we want to
        if head_mask is not None:
            w = w * head_mask

        outputs = [torch.matmul(w, v)]
        if output_attentions:
            outputs.append(w)
        return outputs

    def merge_heads(self, x):
        x = x.permute(0, 2, 1, 3).contiguous()
        new_x_shape = x.size()[:-2] + (x.size(-2) * x.size(-1),)
        return x.view(*new_x_shape)  # in Tensorflow implem: fct merge_states

    def split_heads(self, x, k=False):
        new_x_shape = x.size()[:-1] + (self.n_head, x.size(-1) // self.n_head)
        x = x.view(*new_x_shape)  # in Tensorflow implem: fct split_states
        if k:
            return x.permute(0, 2, 3, 1)  # (batch, head, head_features, seq_length)
        else:
            return x.permute(0, 2, 1, 3)  # (batch, head, seq_length, head_features)

    def forward(
        self,
        hidden_states,
        layer_past=None,
        attention_mask=None,
        head_mask=None,
        encoder_hidden_states=None,
        encoder_attention_mask=None,
        use_cache=False,
        output_attentions=False,
    ):
        if encoder_hidden_states is not None:
            assert hasattr(
                self, "q_attn"
            ), "If class is used as cross attention, the weights `q_attn` have to be defined. Please make sure to instantiate class with `Attention(..., is_cross_attention=True)`."
            query = self.q_attn(hidden_states)
            key, value = self.c_attn(encoder_hidden_states).split(self.split_size, dim=2)
            attention_mask = encoder_attention_mask
        else:
            query, key, value = self.c_attn(hidden_states).split(self.split_size, dim=2)

        query = self.split_heads(query)
        key = self.split_heads(key, k=True)
        value = self.split_heads(value)
        if layer_past is not None:
            past_key, past_value = layer_past[0].transpose(-2, -1), layer_past[1]  # transpose back cf below
            key = torch.cat((past_key, key), dim=-1)
            value = torch.cat((past_value, value), dim=-2)

        if use_cache is True:
            present = torch.stack((key.transpose(-2, -1), value))  # transpose to have same shapes for stacking
        else:
            present = (None,)

        attn_outputs = self._attn(query, key, value, attention_mask, head_mask, output_attentions)
        a = attn_outputs[0]

        a = self.merge_heads(a)
        a = self.c_proj(a)
        a = self.resid_dropout(a)

        outputs = [a, present] + attn_outputs[1:]
        return outputs  # a, present, (attentions)


class MLP(nn.Module):
    def __init__(self, n_state, config):  # in MLP: n_state=3072 (4 * n_embd)
        super().__init__()
        nx = config.n_embd
        self.c_fc = Conv1D(n_state, nx)
        self.c_proj = Conv1D(nx, n_state)
        self.act = ACT2FN[config.activation_function]
        self.dropout = nn.Dropout(config.resid_pdrop)

    def forward(self, x):
        h = self.act(self.c_fc(x))
        h2 = self.c_proj(h)
        return self.dropout(h2)


class Block(nn.Module):
    def __init__(self, n_ctx, config, scale=False):
        super().__init__()
        hidden_size = config.n_embd
        inner_dim = config.n_inner if config.n_inner is not None else 4 * hidden_size
        self.ln_1 = nn.LayerNorm(hidden_size, eps=config.layer_norm_epsilon)
        self.attn = Attention(hidden_size, n_ctx, config, scale)
        self.ln_2 = nn.LayerNorm(hidden_size, eps=config.layer_norm_epsilon)
        if config.add_cross_attention:
            self.crossattention = Attention(hidden_size, n_ctx, config, scale, is_cross_attention=True)
            self.ln_cross_attn = nn.LayerNorm(hidden_size, eps=config.layer_norm_epsilon)
        self.mlp = MLP(inner_dim, config)

    def forward(
        self,
        hidden_states,
        layer_past=None,
        attention_mask=None,
        head_mask=None,
        encoder_hidden_states=None,
        encoder_attention_mask=None,
        use_cache=False,
        output_attentions=False,
    ):
        attn_outputs = self.attn(
            self.ln_1(hidden_states),
            layer_past=layer_past,
            attention_mask=attention_mask,
            head_mask=head_mask,
            use_cache=use_cache,
            output_attentions=output_attentions,
        )
        attn_output = attn_outputs[0]  # output_attn: a, present, (attentions)
        outputs = attn_outputs[1:]
        # residual connection
        hidden_states = attn_output + hidden_states

        if encoder_hidden_states is not None:
            # add one self-attention block for cross-attention
            assert hasattr(
                self, "crossattention"
            ), f"If `encoder_hidden_states` are passed, {self} has to be instantiated with cross-attention layers by setting `config.add_cross_attention=True`"
            cross_attn_outputs = self.crossattention(
                self.ln_cross_attn(hidden_states),
                attention_mask=attention_mask,
                head_mask=head_mask,
                encoder_hidden_states=encoder_hidden_states,
                encoder_attention_mask=encoder_attention_mask,
                output_attentions=output_attentions,
            )
            attn_output = cross_attn_outputs[0]
            # residual connection
            hidden_states = hidden_states + attn_output
            outputs = outputs + cross_attn_outputs[2:]  # add cross attentions if we output attention weights

        feed_forward_hidden_states = self.mlp(self.ln_2(hidden_states))
        # residual connection
        hidden_states = hidden_states + feed_forward_hidden_states

        outputs = [hidden_states] + outputs
        return outputs  # hidden_states, present, (attentions, cross_attentions)


class GPT2PreTrainedModel(PreTrainedModel):
    """
    An abstract class to handle weights initialization and a simple interface for downloading and loading pretrained
    models.
    """

    config_class = GPT2Config
    load_tf_weights = load_tf_weights_in_gpt2
    base_model_prefix = "transformer"

    def __init__(self, *inputs, **kwargs):
        super().__init__(*inputs, **kwargs)

    def _init_weights(self, module):
        """Initialize the weights."""
        if isinstance(module, (nn.Linear, nn.Embedding, Conv1D)):
            # Slightly different from the TF version which uses truncated_normal for initialization
            # cf https://github.com/pytorch/pytorch/pull/5617

        presents = () if use_cache else None
        all_self_attentions = () if output_attentions else None
        all_cross_attentions = () if output_attentions and self.config.add_cross_attention else None
        all_hidden_states = () if output_hidden_states else None
        for i, (block, layer_past) in enumerate(zip(self.h, past_key_values)):

            # Model parallel
            if self.model_parallel:
                torch.cuda.set_device(hidden_states.device)
                # Ensure layer_past is on same device as hidden_states (might not be correct)
                if layer_past is not None:
                    layer_past = layer_past.to(hidden_states.device)
                # Ensure that attention_mask is always on the same device as hidden_states
                if attention_mask is not None:
                    attention_mask = attention_mask.to(hidden_states.device)
                if isinstance(head_mask, torch.Tensor):
                    head_mask = head_mask.to(hidden_states.device)
            if output_hidden_states:
                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)

            if getattr(self.config, "gradient_checkpointing", False):

                def create_custom_forward(module):
                    def custom_forward(*inputs):
                        # checkpointing only works with tuple returns, not with lists
                        return tuple(output for output in module(*inputs, use_cache, output_attentions))

                    return custom_forward

                outputs = torch.utils.checkpoint.checkpoint(
                    create_custom_forward(block),
                    hidden_states,
                    layer_past,
                    attention_mask,
                    head_mask[i],
                    encoder_hidden_states,
                    encoder_attention_mask,
                )
            else:
                outputs = block(
                    hidden_states,
                    layer_past=layer_past,
                    attention_mask=attention_mask,
                    head_mask=head_mask[i],
                    encoder_hidden_states=encoder_hidden_states,
                    encoder_attention_mask=encoder_attention_mask,
                    use_cache=use_cache,
                    output_attentions=output_attentions,
                )

            hidden_states, present = outputs[:2]
            if use_cache is True:
                presents = presents + (present,)

            if output_attentions:
                all_self_attentions = all_self_attentions + (outputs[2],)
                if self.config.add_cross_attention:
                    all_cross_attentions = all_cross_attentions + (outputs[3],)

            # Model Parallel: If it's the last layer for that device, put things on the next device
            if self.model_parallel:
                for k, v in self.device_map.items():
                    if i == v[-1] and "cuda:" + str(k) != self.last_device:
                        hidden_states = hidden_states.to("cuda:" + str(k + 1))

        hidden_states = self.ln_f(hidden_states)

        hidden_states = hidden_states.view(*output_shape)
        # Add last hidden state
        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        if not return_dict:
            return tuple(v for v in [hidden_states, presents, all_hidden_states, all_self_attentions] if v is not None)

        return BaseModelOutputWithPastAndCrossAttentions(
            last_hidden_state=hidden_states,
            past_key_values=presents,
            hidden_states=all_hidden_states,
            attentions=all_self_attentions,
            cross_attentions=all_cross_attentions,
        )


@add_start_docstrings(
    """
    The GPT2 Model transformer with a language modeling head on top (linear layer with weights tied to the input
    embeddings).
    """,
    GPT2_START_DOCSTRING,

~~~

#### 13. bash

~~~
cd /testbed/src/transformers/models; echo =====OPENAI; sed -n 145,285p openai/modeling_openai.py; sed -n 480,535p openai/modeling_openai.py; echo ====SQUEEZE; sed -n 140,375p squeezebert/modeling_squeezebert.py
~~~

**Result 13**

~~~
exit code 0, 0.2s
=====OPENAI
    def __init__(self, nx, n_ctx, config, scale=False):
        super().__init__()
        n_state = nx  # in Attention: n_state=768 (nx=n_embd)
        # [switch nx => n_state from Block to Attention to keep identical to TF implem]
        assert n_state % config.n_head == 0
        self.register_buffer("bias", torch.tril(torch.ones(n_ctx, n_ctx)).view(1, 1, n_ctx, n_ctx))
        self.n_head = config.n_head
        self.split_size = n_state
        self.scale = scale

        self.c_attn = Conv1D(n_state * 3, nx)
        self.c_proj = Conv1D(n_state, nx)
        self.attn_dropout = nn.Dropout(config.attn_pdrop)
        self.resid_dropout = nn.Dropout(config.resid_pdrop)
        self.pruned_heads = set()

    def prune_heads(self, heads):
        if len(heads) == 0:
            return
        heads, index = find_pruneable_heads_and_indices(
            heads, self.n_head, self.split_size // self.n_head, self.pruned_heads
        )
        index_attn = torch.cat([index, index + self.split_size, index + (2 * self.split_size)])
        # Prune conv1d layers
        self.c_attn = prune_conv1d_layer(self.c_attn, index_attn, dim=1)
        self.c_proj = prune_conv1d_layer(self.c_proj, index, dim=0)
        # Update hyper params
        self.split_size = (self.split_size // self.n_head) * (self.n_head - len(heads))
        self.n_head = self.n_head - len(heads)
        self.pruned_heads = self.pruned_heads.union(heads)

    def _attn(self, q, k, v, attention_mask=None, head_mask=None, output_attentions=False):
        w = torch.matmul(q, k)
        if self.scale:
            w = w / math.sqrt(v.size(-1))
        # w = w * self.bias + -1e9 * (1 - self.bias)  # TF implem method: mask_attn_weights
        # XD: self.b may be larger than w, so we need to crop it
        b = self.bias[:, :, : w.size(-2), : w.size(-1)]
        w = w * b + -1e4 * (1 - b)

        if attention_mask is not None:
            # Apply the attention mask
            w = w + attention_mask

        w = nn.Softmax(dim=-1)(w)
        w = self.attn_dropout(w)

        # Mask heads if we want to
        if head_mask is not None:
            w = w * head_mask

        outputs = [torch.matmul(w, v)]
        if output_attentions:
            outputs.append(w)
        return outputs

    def merge_heads(self, x):
        x = x.permute(0, 2, 1, 3).contiguous()
        new_x_shape = x.size()[:-2] + (x.size(-2) * x.size(-1),)
        return x.view(*new_x_shape)  # in Tensorflow implem: fct merge_states

    def split_heads(self, x, k=False):
        new_x_shape = x.size()[:-1] + (self.n_head, x.size(-1) // self.n_head)
        x = x.view(*new_x_shape)  # in Tensorflow implem: fct split_states
        if k:
            return x.permute(0, 2, 3, 1)
        else:
            return x.permute(0, 2, 1, 3)

    def forward(self, x, attention_mask=None, head_mask=None, output_attentions=False):
        x = self.c_attn(x)
        query, key, value = x.split(self.split_size, dim=2)
        query = self.split_heads(query)
        key = self.split_heads(key, k=True)
        value = self.split_heads(value)

        attn_outputs = self._attn(query, key, value, attention_mask, head_mask, output_attentions)
        a = attn_outputs[0]

        a = self.merge_heads(a)
        a = self.c_proj(a)
        a = self.resid_dropout(a)

        outputs = [a] + attn_outputs[1:]
        return outputs  # a, (attentions)


class MLP(nn.Module):
    def __init__(self, n_state, config):  # in MLP: n_state=3072 (4 * n_embd)
        super().__init__()
        nx = config.n_embd
        self.c_fc = Conv1D(n_state, nx)
        self.c_proj = Conv1D(nx, n_state)
        self.act = ACT_FNS[config.afn]
        self.dropout = nn.Dropout(config.resid_pdrop)

    def forward(self, x):
        h = self.act(self.c_fc(x))
        h2 = self.c_proj(h)
        return self.dropout(h2)


class Block(nn.Module):
    def __init__(self, n_ctx, config, scale=False):
        super().__init__()
        nx = config.n_embd
        self.attn = Attention(nx, n_ctx, config, scale)
        self.ln_1 = nn.LayerNorm(nx, eps=config.layer_norm_epsilon)
        self.mlp = MLP(4 * nx, config)
        self.ln_2 = nn.LayerNorm(nx, eps=config.layer_norm_epsilon)

    def forward(self, x, attention_mask=None, head_mask=None, output_attentions=False):
        attn_outputs = self.attn(
            x,
            attention_mask=attention_mask,
            head_mask=head_mask,
            output_attentions=output_attentions,
        )
        a = attn_outputs[0]

        n = self.ln_1(x + a)
        m = self.mlp(n)
        h = self.ln_2(n + m)

        outputs = [h] + attn_outputs[1:]
        return outputs


class OpenAIGPTPreTrainedModel(PreTrainedModel):
    """
    An abstract class to handle weights initialization and a simple interface for downloading and loading pretrained
    models.
    """

    config_class = OpenAIGPTConfig
    load_tf_weights = load_tf_weights_in_openai_gpt
    base_model_prefix = "transformer"
    _keys_to_ignore_on_load_missing = [r"position_ids"]

    def _init_weights(self, module):
        """Initialize the weights."""
            # Since we are adding it to the raw scores before the softmax, this is
            # effectively the same as removing these entirely.
            attention_mask = attention_mask.to(dtype=next(self.parameters()).dtype)  # fp16 compatibility
            attention_mask = (1.0 - attention_mask) * -10000.0

        # Prepare head mask if needed
        head_mask = self.get_head_mask(head_mask, self.config.n_layer)

        if inputs_embeds is None:
            inputs_embeds = self.tokens_embed(input_ids)
        position_embeds = self.positions_embed(position_ids)
        if token_type_ids is not None:
            token_type_ids = token_type_ids.view(-1, token_type_ids.size(-1))
            token_type_embeds = self.tokens_embed(token_type_ids)
        else:
            token_type_embeds = 0
        hidden_states = inputs_embeds + position_e
...[1098 characters omitted]...
den_states=all_hidden_states,
            attentions=all_attentions,
        )


@add_start_docstrings(
    """
    OpenAI GPT Model transformer with a language modeling head on top (linear layer with weights tied to the input
    embeddings).
    """,
    OPENAI_GPT_START_DOCSTRING,
)
class OpenAIGPTLMHeadModel(OpenAIGPTPreTrainedModel):
    def __init__(self, config):
====SQUEEZE
        self.dropout = nn.Dropout(dropout_prob)

    def forward(self, hidden_states, input_tensor):
        x = self.conv1d(hidden_states)
        x = self.dropout(x)
        x = x + input_tensor
        x = self.layernorm(x)
        return x


class ConvActivation(nn.Module):
    """
    ConvActivation: Conv, Activation
    """

    def __init__(self, cin, cout, groups, act):
        super().__init__()
        self.conv1d = nn.Conv1d(in_channels=cin, out_channels=cout, kernel_size=1, groups=groups)
        self.act = ACT2FN[act]

    def forward(self, x):
        output = self.conv1d(x)
        return self.act(output)


class SqueezeBertSelfAttention(nn.Module):
    def __init__(self, config, cin, q_groups=1, k_groups=1, v_groups=1):
        """
        config = used for some things; ignored for others (work in progress...) cin = input channels = output channels
        groups = number of groups to use in conv1d layers
        """
        super().__init__()
        if cin % config.num_attention_heads != 0:
            raise ValueError(
                "cin (%d) is not a multiple of the number of attention "
                "heads (%d)" % (cin, config.num_attention_heads)
            )
        self.num_attention_heads = config.num_attention_heads
        self.attention_head_size = int(cin / config.num_attention_heads)
        self.all_head_size = self.num_attention_heads * self.attention_head_size

        self.query = nn.Conv1d(in_channels=cin, out_channels=cin, kernel_size=1, groups=q_groups)
        self.key = nn.Conv1d(in_channels=cin, out_channels=cin, kernel_size=1, groups=k_groups)
        self.value = nn.Conv1d(in_channels=cin, out_channels=cin, kernel_size=1, groups=v_groups)

        self.dropout = nn.Dropout(config.attention_probs_dropout_prob)
        self.softmax = nn.Softmax(dim=-1)

        self.matmul_qk = MatMulWrapper()
        self.matmul_qkv = MatMulWrapper()

    def transpose_for_scores(self, x):
        """
        - input: [N, C, W]
        - output: [N, C1, W, C2] where C1 is the head index, and C2 is one head's contents
        """
        new_x_shape = (x.size()[0], self.num_attention_heads, self.attention_head_size, x.size()[-1])  # [N, C1, C2, W]
        x = x.view(*new_x_shape)
        return x.permute(0, 1, 3, 2)  # [N, C1, C2, W] --> [N, C1, W, C2]

    def transpose_key_for_scores(self, x):
        """
        - input: [N, C, W]
        - output: [N, C1, C2, W] where C1 is the head index, and C2 is one head's contents
        """
        new_x_shape = (x.size()[0], self.num_attention_heads, self.attention_head_size, x.size()[-1])  # [N, C1, C2, W]
        x = x.view(*new_x_shape)
        # no `permute` needed
        return x

    def transpose_output(self, x):
        """
        - input: [N, C1, W, C2]
        - output: [N, C, W]
        """
        x = x.permute(0, 1, 3, 2).contiguous()  # [N, C1, C2, W]
        new_x_shape = (x.size()[0], self.all_head_size, x.size()[3])  # [N, C, W]
        x = x.view(*new_x_shape)
        return x

    def forward(self, hidden_states, attention_mask, output_attentions):
        """
        expects hidden_states in [N, C, W] data layout.

        The attention_mask data layout is [N, W], and it does not need to be transposed.
        """
        mixed_query_layer = self.query(hidden_states)
        mixed_key_layer = self.key(hidden_states)
        mixed_value_layer = self.value(hidden_states)

        query_layer = self.transpose_for_scores(mixed_query_layer)
        key_layer = self.transpose_key_for_scores(mixed_key_layer)
        value_layer = self.transpose_for_scores(mixed_value_layer)

        # Take the dot product between "query" and "key" to get the raw attention scores.
        attention_score = self.matmul_qk(query_layer, key_layer)
        attention_score = attention_score / math.sqrt(self.attention_head_size)
        # Apply the attention mask is (precomputed for all layers in BertModel forward() function)
        attention_score = attention_score + attention_mask

        # Normalize the attention scores to probabilities.
        attention_probs = self.softmax(attention_score)

        # This is actually dropping out entire tokens to attend to, which might
        # seem a bit unusual, but is taken from the original Transformer paper.
        attention_probs = self.dropout(attention_probs)

        context_layer = self.matmul_qkv(attention_probs, value_layer)
        context_layer = self.transpose_output(context_layer)

        result = {"context_layer": context_layer}
        if output_attentions:
            result["attention_score"] = attention_score
        return result


class SqueezeBertModule(nn.Module):
    def __init__(self, config):
        """
        - hidden_size = input chans = output chans for Q, K, V (they are all the same ... for now) = output chans for
          the module
        - intermediate_size = output chans for intermediate layer
        - groups = number of groups for all layers in the BertModule. (eventually we could change the interface to
          allow different groups for different layers)
        """
        super().__init__()

        c0 = config.hidden_size
        c1 = config.hidden_size
        c2 = config.intermediate_size
        c3 = config.hidden_size

        self.attention = SqueezeBertSelfAttention(
            config=config, cin=c0, q_groups=config.q_groups, k_groups=config.k_groups, v_groups=config.v_groups
        )
        self.post_attention = ConvDropoutLayerNorm(
            cin=c0, cout=c1, groups=config.post_attention_groups, dropout_prob=config.hidden_dropout_prob
        )
        self.intermediate = ConvActivation(cin=c1, cout=c2, groups=config.intermediate_groups, act=config.hidden_act)
        self.output = ConvDropoutLayerNorm(
            cin=c2, cout=c3, groups=config.output_groups, dropout_prob=config.hidden_dropout_prob
        )

    def forward(self, hidden_states, attention_mask, output_attentions):
        att = self.attention(hidden_states, attention_mask, output_attentions)
        attention_output = att["context_layer"]

        post_attention_output = self.post_attention(attention_output, hidden_states)
        intermediate_output = self.intermediate(post_attention_output)
        layer_output = self.output(intermediate_output, post_attention_output)

        output_dict = {"feature_map": layer_output}
        if output_attentions:
            output_dict["attention_score"] = att["attention_score"]

        return output_dict


class SqueezeBertEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()

        assert config.embedding_size == config.hidden_size, (
            "If you want embedding_size != intermediate hidden_size,"
            "please insert a Conv1d layer to adjust the number of channels "
            "before the first SqueezeBertModule."
        )

        self.layers = nn.ModuleList(SqueezeBertModule(config) for _ in range(config.num_hidden_layers))

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        head_mask=None,
        output_attentions=False,
        output_hidden_states=False,
        return_dict=True,
    ):

        if head_mask is None:
            head_mask_is_all_none = True
        elif head_mask.count(None) == len(head_mask):
            head_mask_is_all_none = True
        else:
            head_mask_is_all_none = False
        assert head_mask_is_all_none is True, "head_mask is not yet supported in the SqueezeBert implementation."

        # [batch_size, sequence_length, hidden_size] --> [batch_size, hidden_size, sequence_length]
        hidden_states = hidden_states.permute(0, 2, 1)

        all_hidden_states = (hidden_states,) if output_hidden_states else None
        all_attentions = () if output_attentions else None

        for layer in self.layers:
            layer_output = layer.forward(hidden_states, attention_mask, output_attentions)

            if output_attentions:
                all_attentions += (layer_output["attention_score"],)
            if output_hidden_states:
                all_hidden_states += (layer_output["feature_map"],)
            hidden_states = layer_output["feature_map"]

        # Transpose hidden states to be compatible with the standard format in Transformers.
        if all_hidden_states:
            old_all_hidden_states = all_hidden_states
            all_hidden_states = ()
            for hs in old_all_hidden_states:
                # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]
                all_hidden_states += (hs.permute(0, 2, 1),)

        # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]
        hidden_states = hidden_states.permute(0, 2, 1)

        if not return_dict:
            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)
        return BaseModelOutput(
            last_hidden_state=hidden_states, hidden_states=all_hidden_states, attentions=all_attentions
        )


class SqueezeBertPooler(nn.Module):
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



~~~

#### 14. bash

~~~
cd /testbed/src/transformers/models; echo =====TXL; sed -n 235,375p transfo_xl/modeling_transfo_xl.py; sed -n 895,980p transfo_xl/modeling_transfo_xl.py; echo ====LXMERT;  sed -n 325,375p lxmert/modeling_lxmert.py; sed -n 440,660p lxmert/modeling_lxmert.py
~~~

**Result 14**

~~~
exit code 0, 0.2s
=====TXL
        self,
        n_head,
        d_model,
        d_head,
        dropout,
        dropatt=0,
        pre_lnorm=False,
        r_r_bias=None,
        r_w_bias=None,
        layer_norm_epsilon=1e-5,
    ):
        super().__init__()

        self.n_head = n_head
        self.d_model = d_model
        self.d_head = d_head
        self.dropout = dropout

        self.qkv_net = nn.Linear(d_model, 3 * n_head * d_head, bias=False)

        self.drop = nn.Dropout(dropout)
        self.dropatt = nn.Dropout(dropatt)
        self.o_net = nn.Linear(n_head * d_head, d_model, bias=False)

        self.layer_norm = nn.LayerNorm(d_model, eps=layer_norm_epsilon)

        self.scale = 1 / (d_head ** 0.5)

        self.pre_lnorm = pre_lnorm

        if r_r_bias is None or r_w_bias is None:  # Biases are not shared
            self.r_r_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))
            self.r_w_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))
        else:
            self.r_r_bias = r_r_bias
            self.r_w_bias = r_w_bias

        self.r_net = nn.Linear(self.d_model, self.n_head * self.d_head, bias=False)

    def _rel_shift(self, x):
        zero_pad_shape = (x.size(0), 1) + x.size()[2:]
        zero_pad = torch.zeros(zero_pad_shape, device=x.device, dtype=x.dtype)
        x_padded = torch.cat([zero_pad, x], dim=1)

        x_padded_shape = (x.size(1) + 1, x.size(0)) + x.size()[2:]
        x_padded = x_padded.view(*x_padded_shape)

        x = x_padded[1:].view_as(x)

        return x

    def forward(self, w, r, attn_mask=None, mems=None, head_mask=None, output_attentions=False):
        qlen, rlen, bsz = w.size(0), r.size(0), w.size(1)

        if mems is not None:
            cat = torch.cat([mems, w], 0)
            if self.pre_lnorm:
                w_heads = self.qkv_net(self.layer_norm(cat))
            else:
                w_heads = self.qkv_net(cat)
            r_head_k = self.r_net(r)

            w_head_q, w_head_k, w_head_v = torch.chunk(w_heads, 3, dim=-1)
            w_head_q = w_head_q[-qlen:]
        else:
            if self.pre_lnorm:
                w_heads = self.qkv_net(self.layer_norm(w))
            else:
                w_heads = self.qkv_net(w)
            r_head_k = self.r_net(r)

            w_head_q, w_head_k, w_head_v = torch.chunk(w_heads, 3, dim=-1)

        klen = w_head_k.size(0)

        w_head_q = w_head_q.view(qlen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head
        w_head_k = w_head_k.view(klen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head
        w_head_v = w_head_v.view(klen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head

        r_head_k = r_head_k.view(rlen, self.n_head, self.d_head)  # qlen x n_head x d_head

        # compute attention score
        rw_head_q = w_head_q + self.r_w_bias  # qlen x bsz x n_head x d_head
        AC = torch.einsum("ibnd,jbnd->ijbn", (rw_head_q, w_head_k))  # qlen x klen x bsz x n_head

        rr_head_q = w_head_q + self.r_r_bias
        BD = torch.einsum("ibnd,jnd->ijbn", (rr_head_q, r_head_k))  # qlen x klen x bsz x n_head
        BD = self._rel_shift(BD)

        # [qlen x klen x bsz x n_head]
        attn_score = AC + BD
        attn_score.mul_(self.scale)

        # compute attention probability
        if attn_mask is not None and torch.sum(attn_mask).item():
            attn_mask = attn_mask == 1  # Switch to bool
            if attn_mask.dim() == 2:
                if next(self.parameters()).dtype == torch.float16:
                    attn_score = (
                        attn_score.float().masked_fill(attn_mask[None, :, :, None], -65000).type_as(attn_score)
                    )
                else:
                    attn_score = attn_score.float().masked_fill(attn_mask[None, :, :, None], -1e30).type_as(attn_score)
            elif attn_mask.dim() == 3:
                if next(self.parameters()).dtype == torch.float16:
                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -65000).type_as(attn_score)
                else:
                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -1e30).type_as(attn_score)

        # [qlen x klen x bsz x n_head]
        attn_prob = F.softmax(attn_score, dim=1)
        attn_prob = self.dropatt(attn_prob)

        # Mask heads if we want to
        if head_mask is not None:
            attn_prob = attn_prob * head_mask

        # compute attention vector
        attn_vec = torch.einsum("ijbn,jbnd->ibnd", (attn_prob, w_head_v))

        # [qlen x bsz x n_head x d_head]
        attn_vec = attn_vec.contiguous().view(attn_vec.size(0), attn_vec.size(1), self.n_head * self.d_head)

        # linear projection
        attn_out = self.o_net(attn_vec)
        attn_out = self.drop(attn_out)

        if self.pre_lnorm:
            # residual connection
            outputs = [w + attn_out]
        else:
            # residual connection + layer normalization
            outputs = [self.layer_norm(w + attn_out)]

        if output_attentions:
            outputs.append(attn_prob)

        return outputs


class RelPartialLearnableDecoderLayer(nn.Module):
        else:
            word_emb = self.word_emb(input_ids)

        mlen = mems[0].size(0) if mems is not None else 0
        klen = mlen + qlen
        if self.same_length:
            all_ones = word_emb.new_ones((qlen, klen), dtype=torch.uint8)
            mask_len = klen - self.mem_len
            if mask_len > 0:
                mask_shift_len = qlen - mask_len
            else:
                mask_shift_len = qlen
            dec_attn_mask = (torch.triu(all_ones, 1 + mlen) + torch.tril(all_ones, -mask_shift_len))[:, :, None]  # -1
        else:
            dec_attn_mask = torch.triu(word_emb.new_ones((qlen, klen), dtype=torch.uint8), diagonal=1 + mlen)[
                :, :, None
            ]

        hids = []
        attentions = [] if output_attentions else
...[3136 characters omitted]...
x.permute(0, 2, 1, 3)

    def forward(self, hidden_states, context, attention_mask=None, output_attentions=False):
        mixed_query_layer = self.query(hidden_states)
        mixed_key_layer = self.key(context)
        mixed_value_layer = self.value(context)

        query_layer = self.transpose_for_scores(mixed_query_layer)
        key_layer = self.transpose_for_scores(mixed_key_layer)
        value_layer = self.transpose_for_scores(mixed_value_layer)

        # Take the dot product between "query" and "key" to get the raw attention scores.
        attention_scores = torch.matmul(query_layer, key_layer.transpose(-1, -2))
        attention_scores = attention_scores / math.sqrt(self.attention_head_size)
        # Apply the attention mask is (precomputed for all layers in BertModel forward() function)
        if attention_mask is not None:
            attention_scores = attention_scores + attention_mask

        # Normalize the attention scores to probabilities.
        attention_probs = nn.Softmax(dim=-1)(attention_scores)

        # This is actually dropping out entire tokens to attend to, which might
        # seem a bit unusual, but is taken from the original Transformer paper.
        attention_probs = self.dropout(attention_probs)

        context_layer = torch.matmul(attention_probs, value_layer)
        context_layer = context_layer.permute(0, 2, 1, 3).contiguous()
        new_context_layer_shape = context_layer.size()[:-2] + (self.head_size,)
        context_layer = context_layer.view(*new_context_layer_shape)

        outputs = (context_layer, attention_probs) if output_attentions else (context_layer,)
        return outputs


class LxmertAttentionOutput(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, hidden_states, input_tensor):
        hidden_states = self.dense(hidden_states)
        hidden_states = self.dropout(hidden_states)
        hidden_states = self.LayerNorm(hidden_states + input_tensor)
        return hidden_states


class LxmertLayer(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.attention = LxmertSelfAttentionLayer(config)
        self.intermediate = LxmertIntermediate(config)
        self.output = LxmertOutput(config)

    def forward(self, hidden_states, attention_mask=None, output_attentions=False):
        outputs = self.attention(hidden_states, attention_mask, output_attentions=output_attentions)
        attention_output = outputs[0]
        intermediate_output = self.intermediate(attention_output)
        layer_output = self.output(intermediate_output, attention_output)
        outputs = (layer_output,) + outputs[1:]  # add attentions if we output them
        return outputs


class LxmertXLayer(nn.Module):
    def __init__(self, config):
        super().__init__()
        # The cross-attention Layer
        self.visual_attention = LxmertCrossAttentionLayer(config)

        # Self-attention Layers
        self.lang_self_att = LxmertSelfAttentionLayer(config)
        self.visn_self_att = LxmertSelfAttentionLayer(config)

        # Intermediate and Output Layers (FFNs)
        self.lang_inter = LxmertIntermediate(config)
        self.lang_output = LxmertOutput(config)
        self.visn_inter = LxmertIntermediate(config)
        self.visn_output = LxmertOutput(config)

    def cross_att(
        self,
        lang_input,
        lang_attention_mask,
        visual_input,
        visual_attention_mask,
        output_x_attentions=False,
    ):
        # Cross Attention
        lang_att_output = self.visual_attention(
            lang_input,
            visual_input,
            ctx_att_mask=visual_attention_mask,
            output_attentions=output_x_attentions,
        )
        visual_att_output = self.visual_attention(
            visual_input,
            lang_input,
            ctx_att_mask=lang_attention_mask,
            output_attentions=False,
        )
        return lang_att_output, visual_att_output

    def self_att(self, lang_input, lang_attention_mask, visual_input, visual_attention_mask):
        # Self Attention
        lang_att_output = self.lang_self_att(lang_input, lang_attention_mask, output_attentions=False)
        visual_att_output = self.visn_self_att(visual_input, visual_attention_mask, output_attentions=False)
        return lang_att_output[0], visual_att_output[0]

    def output_fc(self, lang_input, visual_input):
        # FC layers
        lang_inter_output = self.lang_inter(lang_input)
        visual_inter_output = self.visn_inter(visual_input)

        # Layer output
        lang_output = self.lang_output(lang_inter_output, lang_input)
        visual_output = self.visn_output(visual_inter_output, visual_input)

        return lang_output, visual_output

    def forward(
        self,
        lang_feats,
        lang_attention_mask,
        visual_feats,
        visual_attention_mask,
        output_attentions=False,
    ):

        lang_att_output, visual_att_output = self.cross_att(
            lang_input=lang_feats,
            lang_attention_mask=lang_attention_mask,
            visual_input=visual_feats,
            visual_attention_mask=visual_attention_mask,
            output_x_attentions=output_attentions,
        )
        attention_probs = lang_att_output[1:]
        lang_att_output, visual_att_output = self.self_att(
            lang_att_output[0],
            lang_attention_mask,
            visual_att_output[0],
            visual_attention_mask,
        )

        lang_output, visual_output = self.output_fc(lang_att_output, visual_att_output)
        return (
            (
                lang_output,
                visual_output,
                attention_probs[0],
            )
            if output_attentions
            else (lang_output, visual_output)
        )


class LxmertVisualFeatureEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()
        feat_dim = config.visual_feat_dim
        pos_dim = config.visual_pos_dim

        # Object feature encoding
        self.visn_fc = nn.Linear(feat_dim, config.hidden_size)
        self.visn_layer_norm = nn.LayerNorm(config.hidden_size, eps=1e-12)

        # Box position encoding
        self.box_fc = nn.Linear(pos_dim, config.hidden_size)
        self.box_layer_norm = nn.LayerNorm(config.hidden_size, eps=1e-12)

        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, visual_feats, visual_pos):
        x = self.visn_fc(visual_feats)
        x = self.visn_layer_norm(x)
        y = self.box_fc(visual_pos)
        y = self.box_layer_norm(y)
        output = (x + y) / 2

        output = self.dropout(output)
        return output


class LxmertEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()

        # Obj-level image embedding layer
        self.visn_fc = LxmertVisualFeatureEncoder(config)
        self.config = config

        # Number of layers
        self.num_l_layers = config.l_layers
        self.num_x_layers = config.x_layers
        self.num_r_layers = config.r_layers

        # Layers
        # Using self.layer instead of self.l_layer to support loading BERT weights.
        self.layer = nn.ModuleList([LxmertLayer(config) for _ in range(self.num_l_layers)])
        self.x_layers = nn.ModuleList([LxmertXLayer(config) for _ in range(self.num_x_layers)])
        self.r_layers = nn.ModuleList([LxmertLayer(config) for _ in range(self.num_r_layers)])

    def forward(
        self,
        lang_feats,
        lang_attention_mask,
        visual_feats,
        visual_pos,
        visual_attention_mask=None,
        output_attentions=None,
    ):

        vision_hidden_states = ()
        language_hidden_states = ()
        vision_attentions = () if output_attentions or self.config.output_attentions else None
        language_attentions = () if output_attentions or self.config.output_attentions else None
        cross_encoder_attentions = () if output_attentions or self.config.output_attentions else None

        visual_feats = self.visn_fc(visual_feats, visual_pos)

        # Run language layers
        for layer_module in self.layer:
            l_outputs = layer_module(lang_feats, lang_attention_mask, output_attentions=output_attentions)
            lang_feats = l_outputs[0]
            language_hidden_states = language_hidden_states + (lang_feats,)
            if language_attentions is not None:
                language_attentions = language_attentions + (l_outputs[1],)

        # Run relational layers
        for layer_module in self.r_layers:
            v_outputs = layer_module(visual_feats, visual_attention_mask, output_attentions=output_attentions)
            visual_feats = v_outputs[0]
            vision_hidden_states = vision_hidden_states + (visual_feats,)
            if vision_attentions is not None:
                vision_attentions = vision_attentions + (v_outputs[1],)

        # Run cross-modality layers
        for layer_module in self.x_layers:
            x_outputs = layer_module(
                lang_feats,
                lang_attention_mask,
                visual_feats,
                visual_attention_mask,
                output_attentions=output_attentions,
            )
            lang_feats, visual_feats = x_outputs[:2]
            vision_hidden_states = vision_hidden_states + (visual_feats,)
            language_hidden_states = language_hidden_states + (lang_feats,)
            if cross_encoder_attentions is not None:
                cross_encoder_attentions = cross_encoder_attentions + (x_outputs[2],)
        visual_encoder_outputs = (
            vision_hidden_states,
            vision_attentions if output_attentions else None,
        )
        lang_encoder_outputs = (
            language_hidden_states,
            language_attentions if output_attentions else None,
        )
        return (
            visual_encoder_outputs,

~~~

#### 15. bash

~~~
cd /testbed/src/transformers/models; echo =====XLNET; sed -n 85,330p xlnet/modeling_xlnet.py; sed -n 1205,1295p xlnet/modeling_xlnet.py
~~~

**Result 15**

~~~
exit code 0, 0.2s
=====XLNET

    # Embeddings and output
    tf_to_pt_map.update(
        {
            "model/transformer/word_embedding/lookup_table": model.word_embedding.weight,
            "model/transformer/mask_emb/mask_emb": model.mask_emb,
        }
    )

    # Transformer blocks
    for i, b in enumerate(model.layer):
        layer_str = "model/transformer/layer_%d/" % i
        tf_to_pt_map.update(
            {
                layer_str + "rel_attn/LayerNorm/gamma": b.rel_attn.layer_norm.weight,
                layer_str + "rel_attn/LayerNorm/beta": b.rel_attn.layer_norm.bias,
                layer_str + "rel_attn/o/kernel": b.rel_attn.o,
                layer_str + "rel_attn/q/kernel": b.rel_attn.q,
                layer_str + "rel_attn/k/kernel": b.rel_attn.k,
                layer_str + "rel_attn/r/kernel": b.rel_attn.r,
                layer_str + "rel_attn/v/kernel": b.rel_attn.v,
                layer_str + "ff/LayerNorm/gamma": b.ff.layer_norm.weight,
                layer_str + "ff/LayerNorm/beta": b.ff.layer_norm.bias,
                layer_str + "ff/layer_1/kernel": b.ff.layer_1.weight,
                layer_str + "ff/layer_1/bias": b.ff.layer_1.bias,
                layer_str + "ff/layer_2/kernel": b.ff.layer_2.weight,
                layer_str + "ff/layer_2/bias": b.ff.layer_2.bias,
            }
        )

    # Relative positioning biases
    if config.untie_r:
        r_r_list = []
        r_w_list = []
        r_s_list = []
        seg_embed_list = []
        for b in model.layer:
            r_r_list.append(b.rel_attn.r_r_bias)
            r_w_list.append(b.rel_attn.r_w_bias)
            r_s_list.append(b.rel_attn.r_s_bias)
            seg_embed_list.append(b.rel_attn.seg_embed)
    else:
        r_r_list = [model.r_r_bias]
        r_w_list = [model.r_w_bias]
        r_s_list = [model.r_s_bias]
        seg_embed_list = [model.seg_embed]
    tf_to_pt_map.update(
        {
            "model/transformer/r_r_bias": r_r_list,
            "model/transformer/r_w_bias": r_w_list,
            "model/transformer/r_s_bias": r_s_list,
            "model/transformer/seg_embed": seg_embed_list,
        }
    )
    return tf_to_pt_map


def load_tf_weights_in_xlnet(model, config, tf_path):
    """Load tf checkpoints in a pytorch model"""
    try:
        import numpy as np
        import tensorflow as tf
    except ImportError:
        logger.error(
            "Loading a TensorFlow models in PyTorch, requires TensorFlow to be installed. Please see "
            "https://www.tensorflow.org/install/ for installation instructions."
        )
        raise
    # Load weights from TF model
    init_vars = tf.train.list_variables(tf_path)
    tf_weights = {}
    for name, shape in init_vars:
        logger.info("Loading TF weight {} with shape {}".format(name, shape))
        array = tf.train.load_variable(tf_path, name)
        tf_weights[name] = array

    # Build TF to PyTorch weights loading map
    tf_to_pt_map = build_tf_xlnet_to_pytorch_map(model, config, tf_weights)

    for name, pointer in tf_to_pt_map.items():
        logger.info("Importing {}".format(name))
        if name not in tf_weights:
            logger.info("{} not in tf pre-trained weights, skipping".format(name))
            continue
        array = tf_weights[name]
        # adam_v and adam_m are variables used in AdamWeightDecayOptimizer to calculated m and v
        # which are not required for using pretrained model
        if "kernel" in name and ("ff" in name or "summary" in name or "logit" in name):
            logger.info("Transposing")
            array = np.transpose(array)
        if isinstance(pointer, list):
            # Here we will split the TF weights
            assert (
                len(pointer) == array.shape[0]
            ), f"Pointer length {len(pointer)} and array length {array.shape[0]} mismatched"
            for i, p_i in enumerate(pointer):
                arr_i = array[i, ...]
                try:
                    assert (
                        p_i.shape == arr_i.shape
                    ), f"Pointer shape {p_i.shape} and array shape {arr_i.shape} mismatched"
                except AssertionError as e:
                    e.args += (p_i.shape, arr_i.shape)
                    raise
                logger.info("Initialize PyTorch weight {} for layer {}".format(name, i))
                p_i.data = torch.from_numpy(arr_i)
        else:
            try:
                assert (
                    pointer.shape == array.shape
                ), f"Pointer shape {pointer.shape} and array shape {array.shape} mismatched"
            except AssertionError as e:
                e.args += (pointer.shape, array.shape)
                raise
            logger.info("Initialize PyTorch weight {}".format(name))
            pointer.data = torch.from_numpy(array)
        tf_weights.pop(name, None)
        tf_weights.pop(name + "/Adam", None)
        tf_weights.pop(name + "/Adam_1", None)

    logger.info("Weights not copied to PyTorch model: {}".format(", ".join(tf_weights.keys())))
    return model


class XLNetRelativeAttention(nn.Module):
    def __init__(self, config):
        super().__init__()

        if config.d_model % config.n_head != 0:
            raise ValueError(
                "The hidden size (%d) is not a multiple of the number of attention "
                "heads (%d)" % (config.d_model, config.n_head)
            )

        self.n_head = config.n_head
        self.d_head = config.d_head
        self.d_model = config.d_model
        self.scale = 1 / (config.d_head ** 0.5)

        self.q = nn.Parameter(torch.FloatTensor(config.d_model, self.n_head, self.d_head))
        self.k = nn.Parameter(torch.FloatTensor(config.d_model, self.n_head, self.d_head))
        self.v = nn.Parameter(torch.FloatTensor(config.d_model, self.n_head, self.d_head))
        self.o = nn.Parameter(torch.FloatTensor(config.d_model, self.n_head, self.d_head))
        self.r = nn.Parameter(torch.FloatTensor(config.d_model, self.n_head, self.d_head))

        self.r_r_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))
        self.r_s_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))
        self.r_w_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))
        self.seg_embed = nn.Parameter(torch.FloatTensor(2, self.n_head, self.d_head))

        self.layer_norm = nn.LayerNorm(config.d_model, eps=config.layer_norm_eps)
        self.dropout = nn.Dropout(config.dropout)

    def prune_heads(self, heads):
        raise NotImplementedError

    @staticmethod
    def rel_shift(x, klen=-1):
        """perform relative shift to form the relative attention score."""
        x_size = x.shape

        x = x.reshape(x_size[1], x_size[0], x_size[2], x_size[3])
        x = x[1:, ...]
        x = x.reshape(x_size[0], x_size[1] - 1, x_size[2], x_size[3])
        # x = x[:, 0:klen, :, :]
        x = torch.index_select(x, 1, torch.arange(klen, device=x.device, dtype=torch.long))

        return x

    @staticmethod
    def rel_shift_bnij(x, klen=-1):
        x_size = x.shape

        x = x.reshape(x_size[0], x_size[1], x_size[3], x_size[2])
        x = x[:, :, 1:, :]
        x = x.reshape(x_size[0], x_size[1], x_size[2], x_size[3] - 1)
        # Note: the tensor-slice form was faster in my testing than torch.index_select
        #       However, tracing doesn't like the nature of the slice, and if klen changes
        #       during the run then it'll fail, whereas index_select will be fine.
        x = torch.index_select(x, 3, torch.arange(klen, device=x.device, dtype=torch.long))
        # x = x[:, :, :, :klen]

        return x

    def rel_attn_core(
        self,
        q_head,
        k_head_h,
        v_head_h,
        k_head_r,
        seg_mat=None,
        attn_mask=None,
        head_mask=None,
        output_attentions=False,
    ):
        """Core relative positional attention operations."""

        # content based attention score
        ac = torch.einsum("ibnd,jbnd->bnij", q_head + self.r_w_bias, k_head_h)

        # position based attention score
        bd = torch.einsum("ibnd,jbnd->bnij", q_head + self.r_r_bias, k_head_r)
        bd = self.rel_shift_bnij(bd, klen=ac.shape[3])

        # segment based attention score
        if seg_mat is None:
            ef = 0
        else:
            ef = torch.einsum("ibnd,snd->ibns", q_head + self.r_s_bias, self.seg_embed)
            ef = torch.einsum("ijbs,ibns->bnij", seg_mat, ef)

        # merge attention scores and perform masking
        attn_score = (ac + bd + ef) * self.scale
        if attn_mask is not None:
            # attn_score = attn_score * (1 - attn_mask) - 1e30 * attn_mask
            if attn_mask.dtype == torch.float16:
                attn_score = attn_score - 65500 * torch.einsum("ijbn->bnij", attn_mask)
            else:
                attn_score = attn_score - 1e30 * torch.einsum("ijbn->bnij", attn_mask)

        # attention probability
        attn_prob = F.softmax(attn_score, dim=3)
        attn_prob = self.dropout(attn_prob)

        # Mask heads if we want to
        if head_mask is not None:
            attn_prob = attn_prob * torch.einsum("ijbn->bnij", head_mask)

        # attention output
        attn_vec = torch.einsum("bnij,jbnd->ibnd", attn_prob, v_head_h)

        if output_attentions:
            return attn_vec, torch.einsum("bnij->ijbn", attn_prob)

        return attn_vec

    def post_attention(self, h, attn_vec, residual=True):
        """Post-attention processing."""
        # post-attention projection (back to `d_model`)
        attn_out = torch.einsum("ibnd,hnd->ibh", attn_vec, self.o)

        attn_out = self.dropout(attn_out)
        if residual:
            attn_out = attn_out + h
        output = self.layer_norm(attn_out)

        # and head_mask is converted to shape [num_hidden_layers x qlen x klen x bsz x n_head]
        if head_mask is not None:
            if head_mask.dim() == 1:
                head_mask = head_mask.unsqueeze(0).unsqueeze(0).unsqueeze(0).unsqueeze(0)
                head_mask = head_mask.expand(self.n_layer, -1, -1, -1, -1)
            elif head_mask.dim() == 2:
                head_mask = head_mask.unsqueeze(1).unsqueeze(1).unsqueeze(1)
            head_mask = head_mask.to(
                dtype=next(self.parameters()).dtype
            )  # switch to float if need + fp16 compatibility
        else:
            head_mask = [None] * self.n_layer

        new_mems = ()
        if mems is None:
            mems = [None] * len(self.layer)

        attentions = [] if output_attentions else None
        hidden_states = [] if output_hidden_states else None
        for i, layer_module in enumerate(self.layer):
            if use_cache:
                # cache new mems
                new_mems = new_mems + (self.cache_mem(output_h, mems[i]),)
            if output_hidden_states:
                hidden_states.append((output_h, output_g) if output_g is not None else output_h)

            outputs = layer_module(
                output_h,
                output_g,
                attn_mask_h=non_tgt_mask,
                attn_mask_g=attn_mask,
                r=pos_emb,
                seg_mat=seg_mat,
                mems=mems[i],
                target_mapping=target_mapping,
                head_mask=head_mask[i],
                output_attentions=output_attentions,
            )
            output_h, output_g = outputs[:2]
            if output_attentions:
                attentions.append(outputs[2])

        # Add last hidden state
        if output_hidden_states:
            hidden_states.append((output_h, output_g) if output_g is not None else output_h)

        output = self.dropout(output_g if output_g is not None else output_h)

        # Prepare outputs, we transpose back here to shape [bsz, len, hidden_dim] (cf. beginning of forward() method)
        output = output.permute(1, 0, 2).contiguous()

        if not use_cache:
            new_mems = None

        if output_hidden_states:
            if output_g is not None:
                hidden_states = tuple(h.permute(1, 0, 2).contiguous() for hs in hidden_states for h in hs)
            else:
                hidden_states = tuple(hs.permute(1, 0, 2).contiguous() for hs in hidden_states)

        if output_attentions:
            if target_mapping is not None:
                # when target_mapping is provided, there are 2-tuple of attentions
                attentions = tuple(
                    tuple(att_stream.permute(2, 3, 0, 1).contiguous() for att_stream in t) for t in attentions
                )
            else:
                attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)

        if not return_dict:
            return tuple(v for v in [output, new_mems, hidden_states, attentions] if v is not None)

        return XLNetModelOutput(
            last_hidden_state=output, mems=new_mems, hidden_states=hidden_states, attentions=attentions
        )


@add_start_docstrings(
    """
    XLNet Model with a language modeling head on top (linear layer with weights tied to the input embeddings).
    """,
    XLNET_START_DOCSTRING,
)
class XLNetLMHeadModel(XLNetPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)
        self.attn_type = config.attn_type
        self.same_length = config.same_length

        self.transformer = XLNetModel(config)
        self.lm_loss = nn.Linear(config.d_model, config.vocab_size, bias=True)

~~~

#### 16. bash (JSON string)

~~~
"cd /testbed/src/transformers/models; echo =====PROPHET; sed -n 595,740p prophetnet/modeling_prophetnet.py; "
~~~

**Result 16**

~~~
exit code 0, 0.2s
=====PROPHET
    def _forward(self, position_ids):
        return super().forward(position_ids)


class ProphetNetSelfAttention(nn.Module):
    """Multi-headed attention from 'Attention Is All You Need' paper"""

    def __init__(
        self,
        config: ProphetNetConfig,
        num_attn_heads: int,
    ):
        super().__init__()
        hidden_size = config.hidden_size

        self.attention_dropout = config.attention_dropout
        self.dropout = config.dropout
        self.num_attn_heads = num_attn_heads
        self.head_dim = hidden_size // num_attn_heads

        assert (
            self.head_dim * num_attn_heads == hidden_size
        ), "`config.hidden_size` must be divisible by `config.num_encoder_attention_heads` and `config.num_decoder_attention_heads`"

        self.key_proj = nn.Linear(hidden_size, hidden_size)
        self.value_proj = nn.Linear(hidden_size, hidden_size)
        self.query_proj = nn.Linear(hidden_size, hidden_size)

        self.out_proj = nn.Linear(hidden_size, hidden_size)

    def _reshape(self, tensor, first_dim, batch_size):
        return tensor.reshape(first_dim, batch_size * self.num_attn_heads, self.head_dim).transpose(0, 1)

    def forward(
        self,
        hidden_states,
        key_value_states: Optional[Tensor] = None,
        attention_mask: Optional[Tensor] = None,
        layer_state: Optional[Dict[str, Optional[Tensor]]] = None,
    ) -> Tuple[Tensor, Optional[Tensor]]:

        sequence_length, batch_size, hidden_size = hidden_states.size()

        # if key_value_states are provided this layer is used as a cross-attention layer
        # for the decoder
        is_cross_attention = key_value_states is not None
        cache_key = "cross_attention" if is_cross_attention else "self"
        assert list(hidden_states.size()) == [
            sequence_length,
            batch_size,
            hidden_size,
        ], f"Size of hidden states should be {sequence_length, batch_size, hidden_size}, but is {hidden_states.size()}"

        # previous time steps are cached - no need to recompute key and value if they are static
        if layer_state is not None:
            saved_state = layer_state.get(cache_key, None)

        query_states = self.query_proj(hidden_states) / (self.head_dim ** 0.5)
        query_states = self._reshape(query_states, sequence_length, batch_size)

        if not is_cross_attention:
            # self-attention
            key_states = self.key_proj(hidden_states)
            key_states = self._reshape(key_states, -1, batch_size)
            value_states = self.value_proj(hidden_states)
            value_states = self._reshape(value_states, -1, batch_size)
        elif saved_state is None:
            # cross-attention without layer state
            key_states = self.key_proj(key_value_states)
            key_states = self._reshape(key_states, -1, batch_size)
            value_states = self.value_proj(key_value_states)
            value_states = self._reshape(value_states, -1, batch_size)
        else:
            key_states = saved_state["prev_key_states"].view(batch_size * self.num_attn_heads, -1, self.head_dim)
            value_states = saved_state["prev_value_states"].view(batch_size * self.num_attn_heads, -1, self.head_dim)

        # Update cache
        if is_cross_attention:
            layer_state[cache_key] = {
                "prev_key_states": key_states.view(batch_size, self.num_attn_heads, -1, self.head_dim),
                "prev_value_states": value_states.view(batch_size, self.num_attn_heads, -1, self.head_dim),
            }

        key_sequence_length = key_states.size(1)
        attn_weights = torch.bmm(query_states, key_states.transpose(1, 2))
        assert attn_weights.size() == (
            batch_size * self.num_attn_heads,
            sequence_length,
            key_sequence_length,
        ), f"`attn_weights` should be of size {batch_size * self.num_attn_heads, sequence_length, key_sequence_length}, but is of size {attn_weights.shape}"

        # This is part of a workaround to get around fork/join parallelism not supporting Optional types.
        if attention_mask is not None and attention_mask.dim() == 0:
            attention_mask = None
        assert attention_mask is None or attention_mask.size() == (
            self.num_attn_heads * batch_size,
            1,
            key_sequence_length,
        ), f"`attention_mask` should be `None` or of shape attention_mask.size() == {batch_size * self.num_attn_heads, 1, key_sequence_length}, but is {attention_mask.shape}"

        if attention_mask is not None:  # don't attend to padding symbols
            attn_weights = attn_weights + attention_mask

        attn_weights = F.softmax(attn_weights, dim=-1)
        attn_probs = F.dropout(
            attn_weights,
            p=self.attention_dropout,
            training=self.training,
        )

        attn_output = torch.bmm(attn_probs, value_states)
        assert attn_output.size() == (
            batch_size * self.num_attn_heads,
            sequence_length,
            self.head_dim,
        ), "`attn_output` should be of shape {batch_size * self.num_attn_heads, sequence_length, self.head_dim}, but is of shape {attn_output.size()}"
        attn_output = attn_output.transpose(0, 1).contiguous().view(sequence_length, batch_size, hidden_size)

        attn_output = self.out_proj(attn_output)

        attn_weights = attn_weights.view(batch_size, self.num_attn_heads, sequence_length, key_sequence_length)
        attn_output = F.dropout(attn_output, p=self.dropout, training=self.training)
        return attn_output, attn_weights


class ProhpetNetFeedForward(nn.Module):
    """
    This is the residual two feed-forward layer block based on the original Transformer implementation.
    """

    def __init__(self, config: ProphetNetConfig, ffn_dim: int):
        super().__init__()
        self.activation_fn = ACT2FN[config.activation_function]
        self.intermediate = nn.Linear(config.hidden_size, ffn_dim)
        self.output = nn.Linear(ffn_dim, config.hidden_size)
        self.activation_dropout = config.activation_dropout
        self.dropout = config.dropout

    def forward(self, hidden_states):
        hidden_states = self.intermediate(hidden_states)
        hidden_states = self.activation_fn(hidden_states)

        hidden_states = F.dropout(hidden_states, p=self.activation_dropout, training=self.training)
        hidden_states = self.output(hidden_states)
        hidden_states = F.dropout(hidden_states, p=self.dropout, training=self.training)
        return hidden_states

~~~

#### 17. bash (JSON string)

~~~
"cd /testbed/src/transformers/models; sed -n 740,985p prophetnet/modeling_prophetnet.py; "
~~~

**Result 17**

~~~
exit code 0, 0.2s
        return hidden_states


class ProphetNetNgramProphetNetSelfAttention(nn.Module):
    def __init__(self, config: ProphetNetConfig):
        super().__init__()
        self.hidden_size = config.hidden_size

        self.num_buckets = config.num_buckets
        self.relative_max_distance = config.relative_max_distance
        self.num_attn_heads = config.num_attention_heads
        self.dropout = config.dropout
        self.attention_dropout = config.attention_dropout
        self.head_dim = config.hidden_size // self.num_attn_heads
        self.ngram = config.ngram

        assert (
            self.head_dim * self.num_attn_heads == config.hidden_size
        ), "config.hidden_size must be divisible by num_attn_heads"
        # key, value, query projection
        self.key_proj = nn.Linear(config.hidden_size, config.hidden_size)
        self.value_proj = nn.Linear(config.hidden_size, config.hidden_size)
        self.query_proj = nn.Linear(config.hidden_size, config.hidden_size)

        # out projection
        self.out_proj = nn.Linear(config.hidden_size, config.hidden_size)

        # rel position embeddings
        self.relative_pos_embeddings = nn.Linear(config.hidden_size, self.num_buckets * self.num_attn_heads)

        # for onnx runtime
        self.onnx_trace = False

    def _reshape(self, tensor, first_dim, batch_size):
        return tensor.reshape(first_dim, batch_size * self.num_attn_heads, self.head_dim).transpose(0, 1)

    def prepare_for_onnx_export_(self):
        self.onnx_trace = True

    def forward(
        self,
        hidden_states,
        layer_state=None,
        attention_mask=None,
        extended_predict_attention_mask=None,
        main_relative_position_buckets=None,
        predict_relative_position_buckets=None,
        position_ids=None,
    ):
        sequence_length, batch_size, hidden_size = hidden_states.size()

        assert list(hidden_states.size()) == [
            sequence_length,
            batch_size,
            hidden_size,
        ], f"`hidden_states` should be of shape {sequence_length, batch_size, hidden_size}, but is of shape {hidden_states.shape}"

        # key and value of previous time steps are cached
        saved_state = layer_state.get("self", None)

        # project
        query_states = self.query_proj(hidden_states)
        key_states = self.key_proj(hidden_states)
        value_states = self.value_proj(hidden_states)

        # normalize
        query_states = query_states / (self.head_dim ** 0.5)

        # reshape
        query_states = self._reshape(query_states, sequence_length, batch_size)
        key_states = self._reshape(key_states, -1, batch_size)
        value_states = self._reshape(value_states, -1, batch_size)

        # chunk into main stream and predict stream
        hidden_states_list = hidden_states.chunk(1 + self.ngram, dim=0)

        query_states_list = query_states.chunk(1 + self.ngram, dim=1)
        key_states_list = key_states.chunk(1 + self.ngram, dim=1)
        value_states_list = value_states.chunk(1 + self.ngram, dim=1)

        main_hidden_states, hidden_states_predict_list = hidden_states_list[0], hidden_states_list[1:]
        main_query_states, predict_query_states_list = query_states_list[0], query_states_list[1:]
        main_key_states, predict_key_states_list = key_states_list[0], key_states_list[1:]
        main_value_states, predict_value_states_list = value_states_list[0], value_states_list[1:]

        # saved states are stored with shape (batch_size, num_attn_heads, seq_len, head_dim)
        if saved_state is not None:
            prev_main_key_states = saved_state["prev_key_states"].view(
                batch_size * self.num_attn_heads, -1, self.head_dim
            )
            main_key_states = torch.cat((prev_main_key_states, main_key_states), dim=1)
            prev_main_value_states = saved_state["prev_value_states"].view(
                batch_size * self.num_attn_heads, -1, self.head_dim
            )
            main_value_states = torch.cat((prev_main_value_states, main_value_states), dim=1)

        # Update cache
        layer_state["self"] = {
            "prev_key_states": main_key_states.view(batch_size, self.num_attn_heads, -1, self.head_dim),
            "prev_value_states": main_value_states.view(batch_size, self.num_attn_heads, -1, self.head_dim),
        }

        # get seq_length of main stream only
        main_sequence_length = sequence_length // (1 + self.ngram)

        # MAIN-STREAM
        # main attn weights
        main_attn_weights = torch.bmm(main_query_states, main_key_states.transpose(1, 2))

        # retrieve relative position embeddings for each layer -> see paper for more details
        main_relative_pos_embeddings = self.get_main_relative_pos_embeddings(
            main_hidden_states, main_attn_weights, position_ids, main_relative_position_buckets
        )
        main_attn_weights = main_attn_weights + main_relative_pos_embeddings

        if attention_mask is not None:
            main_attn_weights = main_attn_weights + attention_mask

        main_attn_probs = softmax(
            main_attn_weights,
            dim=-1,
            onnx_trace=self.onnx_trace,
        ).type_as(main_attn_weights)

        main_attn_probs = F.dropout(main_attn_probs, p=self.attention_dropout, training=self.training)

        # project to attn_output
        main_attn_output = torch.bmm(main_attn_probs, main_value_states)
        main_attn_output = (
            main_attn_output.transpose(0, 1).contiguous().view(1, main_sequence_length, batch_size, hidden_size)
        )
        main_attn_output = self.out_proj(main_attn_output)

        # PREDICT-STREAM
        # [ngram, B*head, T, c]
        predict_query_states = torch.cat(predict_query_states_list, 0).view(
            self.ngram, -1, main_sequence_length, self.head_dim
        )
        # [ngram, B*head, 2*T, c]
        predict_key_states = torch.cat(
            [torch.cat([main_key_states, key], 1).unsqueeze(0) for key in predict_key_states_list], 0
        )

        # [ngram, T, B, C]
        predict_hidden_states = torch.cat(hidden_states_predict_list, 0).view(
            self.ngram, main_sequence_length, batch_size, hidden_size
        )

        # [ngram, B*head, 2*T, c]
        predict_value_states = torch.cat(
            [torch.cat([main_value_states, v_p], 1).unsqueeze(0) for v_p in predict_value_states_list], 0
        )
        # [ngram, B*head, T, 2*T]
        predict_attn_weights = torch.einsum("nbtc,nbsc->nbts", (predict_query_states, predict_key_states))

        # [ngram, B*head, T, S]
        # retrieve relative position embeddings for each layer -> see paper for more details
        predict_relative_pos_embeddings = self.get_predict_relative_pos_embeddings(
            predict_hidden_states, predict_attn_weights, position_ids, predict_relative_position_buckets
        )

        # [ngram, B*head, T, 2*T]
        predict_attn_weights = predict_attn_weights + predict_relative_pos_embeddings

        if extended_predict_attention_mask is not None:
            predict_attn_weights = predict_attn_weights + extended_predict_attention_mask

        predict_attn_probs = softmax(
            predict_attn_weights,
            dim=-1,
            onnx_trace=self.onnx_trace,
        ).type_as(predict_attn_weights)
        predict_attn_probs = F.dropout(predict_attn_probs, p=self.attention_dropout, training=self.training)

        # project to attention output
        # [ngram, B*head, T, c]
        predict_attn_output = torch.einsum("nbts,nbsc->nbtc", (predict_attn_probs, predict_value_states))
        # [ngram, T, B, C]
        predict_attn_output = (
            predict_attn_output.transpose(1, 2)
            .contiguous()
            .view(self.ngram, main_sequence_length, batch_size, hidden_size)
        )
        predict_attn_output = self.out_proj(predict_attn_output)

        # concat to single attn output
        # [1+ngram*T, B, C]
        attn_output = torch.cat([main_attn_output, predict_attn_output], 0).view(-1, batch_size, hidden_size)

        # reshape into better form for `config.output_attentions`
        main_attn_probs = main_attn_probs.view(batch_size, self.num_attn_heads, main_sequence_length, -1)
        predict_attn_probs = predict_attn_probs.view(
            self.ngram, batch_size, self.num_attn_heads, main_sequence_length, -1
        ).transpose(0, 1)

        attn_output = F.dropout(attn_output, p=self.dropout, training=self.training)
        return attn_output, main_attn_probs, predict_attn_probs

    def get_main_relative_pos_embeddings(
        self, hidden_states, attn_weights, position_ids, main_relative_position_buckets
    ):
        # input hidden_states [T,B,C], input attn_weights [T*head,T,S], input position_ids [B,T] or [1,1]

        if main_relative_position_buckets is None:
            batch_size, sequence_length = hidden_states.shape[:2]
            relative_positions = (
                torch.arange(1, attn_weights.shape[-1] + 1)
                .unsqueeze(0)
                .unsqueeze(0)
                .repeat(batch_size, sequence_length, 1)
                .to(position_ids.device)
            )
            relative_positions = relative_positions - position_ids.unsqueeze(0).repeat(
                batch_size, sequence_length, 1
            )  # [B, T, s]
            main_relative_position_buckets = compute_relative_buckets(
                self.num_buckets, self.relative_max_distance, relative_positions, False
            )

        hidden_states = hidden_states.transpose(0, 1)  # [B,T,C]
        rel_pos_embeddings = self.relative_pos_embeddings(hidden_states)  # [B,T,Buckets*head]
        rel_pos_embeddings = rel_pos_embeddings.view(
            rel_pos_embeddings.shape[:2] + (self.num_buckets, self.num_attn_heads)
        ).permute(
            0, 3, 1, 2
        )  # [B,T,Buckets,head]
        rel_pos_embeddings = rel_pos_embeddings.reshape(attn_weights.shape[:2] + (-1,))  # [B*head,T,Buckets]

        main_relative_position_buckets = (
            main_relative_position_buckets.repeat(1, self.num_attn_heads, 1)
            .view(-1, main_relative_position_buckets.shape[-1])
            .long()
        )  # [B*head*T, T]
        rel_pos_embeddings = rel_pos_embeddings.reshape(-1, rel_pos_embeddings.size(-1))  # [B*head*T,Buckets]

        main_relative_pos_embeddings = torch.gather(
            rel_pos_embeddings, dim=1, index=main_relative_position_buckets
        ).view(attn_weights.shape[:2] + (-1,))

        return main_relative_pos_embeddings

    def get_predict_relative_pos_embeddings(
        self, hidden_states, attn_weights, position_ids, predict_relative_position_buckets
    ):
        # input hidden_states [ngram, T,B,C], input attn_weights [ngram, B*head,T,S], input position_ids [B,T] or [1,1], input predict_relative_position_buckets [B,T, 2*T] or None


~~~

#### 18. bash

~~~
cd /testbed/src/transformers/models; sed -n 1020,1140p prophetnet/modeling_prophetnet.py;  sed -n 1195,1255p prophetnet/modeling_prophetnet.py; sed -n 1355,1480p prophetnet/modeling_prophetnet.py
~~~

**Result 18**

~~~
exit code 0, 0.2s
            -1, predict_relative_position_buckets.size(-1)
        ).long()  # [ngram*B*head*T, S]

        predict_relative_pos_embeddings = torch.gather(
            rel_pos_embeddings, dim=1, index=predict_relative_position_buckets
        ).view(
            self.ngram, batch_size * self.num_attn_heads, sequence_length, -1
        )  # [ngram, B*head, T, S]

        return predict_relative_pos_embeddings


class ProphetNetEncoderLayer(nn.Module):
    """
    Encoder block for Prophetnet
    """

    def __init__(self, config: ProphetNetConfig):
        super().__init__()
        # 1st residual block
        self.self_attn = ProphetNetSelfAttention(config, config.num_encoder_attention_heads)
        self.self_attn_layer_norm = ProphetNetLayerNorm(config.hidden_size)

        # 2nd residual block
        self.feed_forward = ProhpetNetFeedForward(config, config.encoder_ffn_dim)
        self.feed_forward_layer_norm = ProphetNetLayerNorm(config.hidden_size)

    def forward(self, hidden_states, attention_mask):
        # 1st residual block
        attention_output, attn_weights = self.self_attn(
            hidden_states=hidden_states,
            attention_mask=attention_mask,
        )
        hidden_states = self.self_attn_layer_norm(attention_output + hidden_states)

        # 2nd residual block
        feed_forward_output = self.feed_forward(hidden_states)
        hidden_states = self.feed_forward_layer_norm(feed_forward_output + hidden_states)
        return hidden_states, attn_weights


class ProphetNetDecoderLayer(nn.Module):
    """
    Decoder block for Prophetnet
    """

    def __init__(self, config: ProphetNetConfig):
        super().__init__()
        # 1st residual block
        self.self_attn = ProphetNetNgramProphetNetSelfAttention(config)
        self.self_attn_layer_norm = ProphetNetLayerNorm(config.hidden_size)

        # 2nd residual block
        if config.add_cross_attention:
            self.cross_attn = ProphetNetSelfAttention(config, config.num_decoder_attention_heads)
            self.cross_attn_layer_norm = ProphetNetLayerNorm(config.hidden_size)

        # 3rd residual block
        self.feed_forward = ProhpetNetFeedForward(config, config.decoder_ffn_dim)
        self.feed_forward_layer_norm = ProphetNetLayerNorm(config.hidden_size)

    def forward(
        self,
        hidden_states,
        encoder_hidden_states=None,
        encoder_attn_mask=None,
        layer_state=None,
        attention_mask=None,
        extended_predict_attention_mask=None,
        main_relative_position_buckets=None,
        predict_relative_position_buckets=None,
        position_ids=None,
    ):
        layer_state = layer_state if layer_state is not None else {}

        # 1st residual block
        ngram_attention_output, self_attn_weights, self_attn_weights_ngram = self.self_attn(
            hidden_states=hidden_states,
            layer_state=layer_state,
            attention_mask=attention_mask,
            extended_predict_attention_mask=extended_predict_attention_mask,
            main_relative_position_buckets=main_relative_position_buckets,
            predict_relative_position_buckets=predict_relative_position_buckets,
            position_ids=position_ids,
        )
        hidden_states = self.self_attn_layer_norm(hidden_states + ngram_attention_output)

        cross_attn_weights = None
        if encoder_hidden_states is not None:
            # 2nd residual block
            attention_output, cross_attn_weights = self.cross_attn(
                hidden_states=hidden_states,
                key_value_states=encoder_hidden_states,
                attention_mask=encoder_attn_mask,
                layer_state=layer_state,  # mutates layer state
            )
            hidden_states = self.cross_attn_layer_norm(attention_output + hidden_states)

        # 3rd residual block
        feed_forward_output = self.feed_forward(hidden_states)
        hidden_states = self.feed_forward_layer_norm(feed_forward_output + hidden_states)

        return (
            hidden_states,
            self_attn_weights,
            self_attn_weights_ngram,
            cross_attn_weights,
            layer_state,
        )  # just self_attn weights for now, following t5, layer_state = cache for decoding


@add_start_docstrings(
    "The standalone encoder part of the ProphetNetModel.",
    PROPHETNET_START_DOCSTRING,
)
class ProphetNetEncoder(ProphetNetPreTrainedModel):
    r"""
    word_embeddings  (:obj:`torch.nn.Embeddings` of shape :obj:`(config.vocab_size, config.hidden_size)`, `optional`):
        The word embedding parameters. This can be used to initialize :class:`~transformers.ProphetNetEncoder` with
        pre-defined word embeddings instead of randomely initialized word embeddings.
    """

        if input_ids is None and inputs_embeds is None:
            raise ValueError("Either input_ids or inputs_embeds has to be passed.")
        elif input_ids is not None and inputs_embeds is not None:
            raise ValueError("Make sure to only pass input_ids or inputs_embeds.")
        elif input_ids is not None and inputs_embeds is None:
            inputs_embeds = self.word_embeddings(input_ids)

        # prepare attention mask
        if attention_mask is not None:
            extended_attention_mask = (
                1.0 - attention_mask[:, None, :].repeat(self.config.num_attention_heads, 1, 1)
            ) * -10000.0
            extended_attention_mask = extended_attention_mask.to(inputs_embeds.dtype)
        else:
            extended_attention_mask = None

        position_embeddings, position_ids = self.position_embeddings(inputs_embeds.shape[:2], inputs_embeds.device)

        hidden_states = inputs_embeds + position_embeddings
        hidden_states = self.embeddings_layer_norm(hidden_states)
        hidden_states = F.dropout(hidden_states, p=self.config.dropout, training=self.training)
        hidden_states = hidden_states.transpose(0, 1)  # B x T x C -> T x B x C

        encoder_hidden_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None

        for encoder_layer in self.layers:
            if output_hidden_states:
                encoder_hidden_states = encoder_hidden_states + (hidden_states.transpose(0, 1),)
            hidden_states, attn_probs = encoder_layer(hidden_states, attention_mask=extended_attention_mask)
            if output_attentions:
                all_attentions = all_attentions + (attn_probs,)

        hidden_states = hidden_states.transpose(0, 1)
        if output_hidden_states:
            encoder_hidden_states = encoder_hidden_states + (hidden_states,)

        if not return_dict:
            return tuple(v for v in [hidden_states, encoder_hidden_states, all_attentions] if v is not None)
        return BaseModelOutput(
            last_hidden_state=hidden_states, hidden_states=encoder_hidden_states, attentions=all_attentions
        )


@add_start_docstrings(
    "The standalone decoder part of the ProphetNetModel.",
    PROPHETNET_START_DOCSTRING,
)
class ProphetNetDecoder(ProphetNetPreTrainedModel):
    r"""
    word_embeddings  (:obj:`torch.nn.Embeddings` of shape :obj:`(config.vocab_size, config.hidden_size)`, `optional`):
        The word embedding parameters. This can be used to initialize :class:`~transformers.ProphetNetEncoder` with
        pre-defined word embeddings instead of randomely initialized word embeddings.
    """

    def __init__(self, config: ProphetNetConfig, word_embeddings: nn.Embedding = None):
        super().__init__(config)

        self.ngram = config.ngram
        self.num_buckets = config.num_buckets
                main_relative_position_buckets,
                predict_relative_position_buckets,
            ) = self.compute_buffered_relative_buckets(position_ids)
        predicting_stream_pos_embed = self.position_embeddings._forward(position_ids + 1)

        # add position embeddings
        hidden_states = inputs_embeds + main_stream_pos_embed
        hidden_states = hidden_states.transpose(0, 1)

        ngram_embeddings = self.ngram_embeddings.weight

        # prepare attention mask
        if past_key_values is not None:
            assert (
                hidden_states.size(0) == 1
            ), "At the moment `use_cache` is only supported for `decoder_input_ids` of length 1"

            ngram_hidden_states = [
                (ngram_embeddings[ngram - 1] + predicting_stream_pos_embed).transpose(0, 1).repeat(1, batch_size, 1)
                for ngram in range(self.ngram)
            ]
            extended_attention_mask = None
            extended_predict_attention_mask = None
        else:
            ngram_hidden_states = [
                (ngram_embeddings[ngram - 1] + predicting_stream_pos_embed).transpose(0, 1)
                for ngram in range(self.ngram)
            ]
            extended_attention_mask = self.prepare_attention_mask(hidden_states, attention_mask)
            extended_predict_attention_mask = self.prepare_predict_attention_mask(hidden_states, attention_mask)

        # prepare encoder attention mask
        if encoder_attention_mask is not None:
            extended_encoder_attention_mask = (
                1.0 - encoder_attention_mask[:, None, :].repeat(self.config.num_attention_heads, 1, 1)
            ) * -10000.0
            extended_encoder_attention_mask = extended_encoder_attention_mask.to(inputs_embeds.dtype)
        else:
            extended_encoder_attention_mask = None

        hidden_states = torch.cat([hidden_states] + ngram_hidden_states, 0)

        if self.embeddings_layer_norm:
            hidden_states = self.embeddings_layer_norm(hidden_states)

        hidden_states = F.dropout(hidden_states, p=self.dropout, training=self.training)

        if encoder_hidden_states is not None:
            encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        # init attentions, hidden_states and cache with empty tuples
        all_main_stream_hidden_states = () if output_hidden_states else None
        all_ngram_stream_hidden_states = () if output_hidden_states and self.config.ngram > 0 else None

        all_main_stream_attns = () if output_attentions else None
        all_ngram_stream_attns = () if output_attentions else None
        all_cross_attns = () if output_attentions and self.config.add_cross_attention else None
        present_key_values = () if use_cache else None

        for idx, decoder_layer in enumerate(self.layers):
            if output_hidden_states:
                all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
                if self.config.ngram > 0:
                    all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)

            layer_state = past_key_values[idx] if past_key_values is not None else None
            (
                hidden_states,
                layer_self_attn,
                layer_self_predict_attn_output,
                layer_cross_attn,
                layer_past,
            ) = decoder_layer(
                hidden_states,
                encoder_hidden_states=encoder_hidden_states,
                encoder_attn_mask=extended_encoder_attention_mask,
                layer_state=layer_state,
                attention_mask=extended_attention_mask,
                extended_predict_attention_mask=extended_predict_attention_mask,
                main_relative_position_buckets=main_relative_position_buckets,
                predict_relative_position_buckets=predict_relative_position_buckets,
                position_ids=position_ids,
            )
            if use_cache:
                present_key_values += (layer_past,)

            if output_attentions:
                all_main_stream_attns += (layer_self_attn,)
                all_ngram_stream_attns += (layer_self_predict_attn_output,)

                if self.config.add_cross_attention:
                    all_cross_attns += (layer_cross_attn,)

        if output_hidden_states:
            all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
            if self.config.ngram > 0:
                all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)

        # split last_hidden_state for return
        last_hidden_state = hidden_states[:sequence_length].transpose(0, 1)
        last_hidden_state_ngram = hidden_states[sequence_length:].transpose(0, 1) if self.config.ngram > 0 else None
        encoder_hidden_states = encoder_hidden_states.transpose(0, 1) if encoder_hidden_states is not None else None

        if not return_dict:
            return tuple(
                v
                for v in [
                    last_hidden_state,
                    last_hidden_state_ngram,
                    present_key_values,
                    all_main_stream_hidden_states,
                    all_ngram_stream_hidden_states,
                    all_main_stream_attns,
                    all_ngram_stream_attns,
                    all_cross_attns,
                ]
                if v is not None
            )
        return ProphetNetDecoderModelOutput(
            last_hidden_state=last_hidden_state,
            last_hidden_state_ngram=last_hidden_state_ngram,
            past_key_values=present_key_values,
            hidden_states=all_main_stream_hidden_states,
            hidden_states_ngram=all_ngram_stream_hidden_states,
            attentions=all_main_stream_attns,
            ngram_attentions=all_ngram_stream_attns,

~~~

#### 19. bash

~~~
cd /testbed/src/transformers/models; echo ===LONGF; sed -n 550,705p longformer/modeling_longformer.py
~~~

**Result 19**

~~~
exit code 0, 0.2s
===LONGF
        ), f"`attention_window` for layer {self.layer_id} has to be positive. Given {attention_window}"

        self.one_sided_attn_window_size = attention_window // 2

    def forward(
        self, hidden_states, attention_mask=None, is_index_masked=None, is_index_global_attn=None, is_global_attn=None
    ):
        """
        LongformerSelfAttention expects `len(hidden_states)` to be multiple of `attention_window`. Padding to
        `attention_window` happens in LongformerModel.forward to avoid redoing the padding on each layer.

        The `attention_mask` is changed in `BertModel.forward` from 0, 1, 2 to -ve: no attention

              0: local attention
            +ve: global attention

        """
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
        ], f"local_attn_probs should be of size ({batch_size}, {seq_len}, {self.num_heads}, {self.one_sided_attn_window_size * 2 + 1}), but is of size {attn_scores.size()}"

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
            # concat to local_attn_probs
            # (batch_size, seq_len, num_heads, extra attention count + 2*window+1)
            attn_scores = torch.cat((global_key_attn_scores, attn_scores), dim=-1)

            # free memory
            del global_key_attn_scores

        local_attn_probs_fp32 = F.softmax(attn_scores, dim=-1, dtype=torch.float32)  # use fp32 for numerical stability
        local_attn_probs = local_attn_probs_fp32.type_as(attn_scores)

        # free memory
        del local_attn_probs_fp32

        # softmax sometimes inserts NaN if all positions are masked, replace them with 0
        local_attn_probs = torch.masked_fill(local_attn_probs, is_index_masked[:, :, None, None], 0.0)

        # apply dropout
        local_attn_probs = F.dropout(local_attn_probs, p=self.dropout, training=self.training)

        value_vectors = value_vectors.view(seq_len, batch_size, self.num_heads, self.head_dim).transpose(0, 1)

        # compute local attention output with global attention value and add
        if is_global_attn:
            # compute sum of global and local attn
            attn_output = self._compute_attn_output_with_global_indices(
                value_vectors=value_vectors,
                attn_probs=local_attn_probs,
                max_num_global_attn_indices=max_num_global_attn_indices,
                is_index_global_attn_nonzero=is_index_global_attn_nonzero,
                is_local_index_global_attn_nonzero=is_local_index_global_attn_nonzero,
            )
        else:
            # compute local attn only
            attn_output = self._sliding_chunks_matmul_attn_probs_value(
                local_attn_probs, value_vectors, self.one_sided_attn_window_size
            )

        assert attn_output.size() == (batch_size, seq_len, self.num_heads, self.head_dim), "Unexpected size"
        attn_output = attn_output.transpose(0, 1).reshape(seq_len, batch_size, embed_dim).contiguous()

        # compute value for global attention and overwrite to attention output
        # TODO: remove the redundant computation
        if is_global_attn:
            global_attn_output, global_attn_probs = self._compute_global_attn_output_from_hidden(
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
            # The attention weights for tokens with global attention are
            # just filler values, they were never used to compute the output.
            # Fill with 0 now, the correct values are in 'global_attn_probs'.
            local_attn_probs[is_index_global_attn_nonzero] = 0

        outputs = (attn_output.transpose(0, 1), local_attn_probs)

        return outputs + (global_attn_probs,) if is_global_attn else outputs

    @staticmethod
    def _pad_and_transpose_last_two_dims(hidden_states_padded, padding):
        """pads rows and then flips rows and columns"""
        hidden_states_padded = F.pad(
            hidden_states_padded, padding
        )  # padding value is not important because it will be overwritten

~~~

#### 20. bash (JSON string)

~~~
"cd /testbed/src/transformers/models; sed -n 930,1075p longformer/modeling_longformer.py; sed -n 1165,1260p longformer/modeling_longformer.py; sed -n 1395,1640p longformer/modeling_longformer.py | grep -n \"attentions\\|hidden_states\\|padding\" "
~~~

**Result 20**

~~~
exit code 0, 0.2s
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

        global_attn_probs = global_attn_probs.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)
        global_attn_output = global_attn_output.view(
            batch_size, self.num_heads, max_num_global_attn_indices, self.head_dim
        )
        return global_attn_output, global_attn_probs


# Copied from transformers.models.bert.modeling_bert.BertSelfOutput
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
        attn_output = self_attn_outputs[0]
        outputs = self_attn_outputs[1:]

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
        return_dict=True,
    ):

        is_index_masked = attention_mask < 0
        is_index_global_attn = attention_mask > 0
        is_global_attn = is_index_global_attn.flatten().any().item()

        all_hidden_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None  # All local attentions.
        all_global_attentions = () if (output_attentions and is_global_attn) else None

        for i, layer_module in enumerate(self.layer):
            if output_hidden_states:
                all_hidden_states = all_hidden_states + (hidden_states,)

            if getattr(self.config, "gradient_checkpointing", False):

                def create_custom_forward(module):
                    def custom_forward(*inputs):
                        return module(*inputs, is_global_attn)

                    return custom_forward

                layer_outputs = torch.utils.checkpoint.checkpoint(
                    create_custom_forward(layer_module),
                    hidden_states,
                    attention_mask,
                    is_index_masked,
                    is_index_global_attn,
                )
            else:
                layer_outputs = layer_module(
                    hidden_states,
                    attention_mask=attention_mask,
                    is_index_masked=is_index_masked,
                    is_index_global_attn=is_index_global_attn,
                    is_global_attn=is_global_attn,
                )
            hidden_states = layer_outputs[0]

            if output_attentions:
                # bzs x seq_len x num_attn_heads x (num_global_attn + attention_window_len + 1) => bzs x num_attn_heads x seq_len x (num_global_attn + attention_window_len + 1)
                all_attentions = all_attentions + (layer_outputs[1].transpose(1, 2),)

                if is_global_attn:
                    # bzs x num_attn_heads x num_global_attn x seq_len => bzs x num_attn_heads x seq_len x num_global_attn
                    all_global_attentions = all_global_attentions + (layer_outputs[2].transpose(2, 3),)

        # Add last layer
        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        if not return_dict:
            return tuple(
                v for v in [hidden_states, all_hidden_states, all_attentions, all_global_attentions] if v is not None
            )
        return LongformerBaseModelOutput(
            last_hidden_state=hidden_states,
            hidden_states=all_hidden_states,
            attentions=all_attentions,
            global_attentions=all_global_attentions,
        )


# Copied from transformers.models.bert.modeling_bert.BertPooler
class LongformerPooler(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
64:        # padding
75:        padding_len = (attention_window - seq_len % attention_window) % attention_window
76:        if padding_len > 0:
79:                    seq_len, seq_len + padding_len, attention_window
83:                input_ids = F.pad(input_ids, (0, padding_len), value=pad_token_id)
86:                position_ids = F.pad(position_ids, (0, padding_len), value=pad_token_id)
88:                input_ids_padding = inputs_embeds.new_full(
89:                    (batch_size, padding_len),
93:                inputs_embeds_padding = self.embeddings(input_ids_padding)
94:                inputs_embeds = torch.cat([inputs_embeds, inputs_embeds_padding], dim=-2)
96:            attention_mask = F.pad(attention_mask, (0, padding_len), value=False)  # no attention on the padding tokens
97:            token_type_ids = F.pad(token_type_ids, (0, padding_len), value=0)  # pad with token_type_id = 0
99:        return padding_len, input_ids, attention_mask, token_type_ids, position_ids, inputs_embeds
123:        output_attentions=None,
124:        output_hidden_states=None,
155:        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
156:        output_hidden_states = (
157:            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
181:        padding_len, input_ids, attention_mask, token_type_ids, position_ids, inputs_embeds = self._pad_to_window_size(
203:            output_attentions=output_attentions,
204:            output_hidden_states=output_hidden_states,
210:        # undo padding
211:        if padding_len > 0:
213:            sequence_output = sequence_output[:, :-padding_len]
221:            hidden_states=encoder_outputs.hidden_states,
222:            attentions=encoder_outputs.attentions,
223:            global_attentions=encoder_outputs.global_attentions,

~~~

#### 21. bash

~~~
cd /testbed/src/transformers/models; echo ===REF; sed -n 1360,1720p reformer/modeling_reformer.py
~~~

**Result 21**

~~~
exit code 0, 0.2s
===REF
        if isinstance(config.hidden_act, str):
            self.act_fn = ACT2FN[config.hidden_act]
        else:
            self.act_fn = config.hidden_act

        self.dense = nn.Linear(config.hidden_size, config.feed_forward_size)

    def forward(self, hidden_states):
        hidden_states = self.dense(hidden_states)
        hidden_states = nn.functional.dropout(hidden_states, p=self.dropout, training=self.training)
        hidden_states = self.act_fn(hidden_states)
        return hidden_states


class ReformerFeedForwardOutput(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dropout = config.hidden_dropout_prob

        self.dense = nn.Linear(config.feed_forward_size, config.hidden_size)

    def forward(self, hidden_states):
        hidden_states = self.dense(hidden_states)
        hidden_states = nn.functional.dropout(hidden_states, p=self.dropout, training=self.training)
        return hidden_states


class ChunkReformerFeedForward(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.chunk_size_feed_forward = config.chunk_size_feed_forward
        self.seq_len_dim = 1

        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
        self.dense = ReformerFeedForwardDense(config)
        self.output = ReformerFeedForwardOutput(config)

    def forward(self, attention_output):
        return apply_chunking_to_forward(
            self.forward_chunk,
            self.chunk_size_feed_forward,
            self.seq_len_dim,
            attention_output,
        )

    def forward_chunk(self, hidden_states):
        hidden_states = self.layer_norm(hidden_states)
        hidden_states = self.dense(hidden_states)
        return self.output(hidden_states)


class ReformerLayer(nn.Module):
    def __init__(self, config, layer_id=0):
        super().__init__()
        self.attention = ReformerAttention(config, layer_id)
        # dropout requires to have the same
        # seed for forward and backward pass
        self.attention_seed = None
        self.feed_forward_seed = None

        self.feed_forward = ChunkReformerFeedForward(config)

    def _init_attention_seed(self):
        """
        This function sets a new seed for the attention layer to make dropout deterministic for both forward calls: 1
        normal forward call and 1 forward call in backward to recalculate activations.
        """

        # randomize seeds
        # use cuda generator if available
        if hasattr(torch.cuda, "default_generators") and len(torch.cuda.default_generators) > 0:
            # GPU
            device_idx = torch.cuda.current_device()
            self.attention_seed = torch.cuda.default_generators[device_idx].seed()
        else:
            # CPU
            self.attention_seed = int(torch.seed() % sys.maxsize)

        torch.manual_seed(self.attention_seed)

    def _init_feed_forward_seed(self):
        """
        This function sets a new seed for the feed forward layer to make dropout deterministic for both forward calls:
        1 normal forward call and 1 forward call in backward to recalculate activations.
        """
        # randomize seeds
        # use cuda generator if available
        if hasattr(torch.cuda, "default_generators") and len(torch.cuda.default_generators) > 0:
            # GPU
            device_idx = torch.cuda.current_device()
            self.feed_forward_seed = torch.cuda.default_generators[device_idx].seed()
        else:
            # CPU
            self.feed_forward_seed = int(torch.seed() % sys.maxsize)

        torch.manual_seed(self.feed_forward_seed)

    def forward(
        self,
        prev_attn_output,
        hidden_states,
        attention_mask=None,
        head_mask=None,
        num_hashes=None,
        past_buckets_states=None,
        use_cache=False,
        orig_sequence_length=None,
        output_attentions=False,
    ):
        with torch.no_grad():
            # every forward pass we sample a different seed
            # for dropout and save for forward fn in backward pass
            # to have correct dropout
            if self.training:
                self._init_attention_seed()

            attn_outputs = self.attention(
                hidden_states=hidden_states,
                head_mask=head_mask,
                attention_mask=attention_mask,
                num_hashes=num_hashes,
                past_buckets_states=past_buckets_states,
                use_cache=use_cache,
                orig_sequence_length=orig_sequence_length,
                output_attentions=output_attentions,
            )
            attn_output = attn_outputs.hidden_states

            # Implementation of RevNet (see Fig. 6 in https://towardsdatascience.com/illustrating-the-reformer-393575ac6ba0)
            # Y_1 = X_1 + f(X_2)
            attn_output = prev_attn_output + attn_output

            # free memory
            del prev_attn_output

            # every forward pass we sample a different seed
            # for dropout and save seed for forward fn in backward
            # to have correct dropout
            if self.training:
                self._init_feed_forward_seed()
            # Y_2 = X_2 + g(Y_1)
            hidden_states = hidden_states + self.feed_forward(attn_output)

        return ReformerOutput(
            attn_output=attn_output,
            hidden_states=hidden_states,
            attention_probs=attn_outputs.attention_probs,
            buckets=attn_outputs.buckets,
        )

    def backward_pass(
        self,
        next_attn_output,
        hidden_states,
        grad_attn_output,
        grad_hidden_states,
        attention_mask=None,
        head_mask=None,
        buckets=None,
    ):
        # Implements the backward pass for reversible ResNets.
        # A good blog post on how this works can be found here:
        # Implementation of RevNet (see Fig. 6 in https://towardsdatascience.com/illustrating-the-reformer-393575ac6ba0)
        # This code is heavily inspired by https://github.com/lucidrains/reformer-pytorch/blob/master/reformer_pytorch/reversible.py

        with torch.enable_grad():
            next_attn_output.requires_grad = True

            # set seed to have correct dropout
            torch.manual_seed(self.feed_forward_seed)
            # g(Y_1)
            res_hidden_states = self.feed_forward(next_attn_output)
            res_hidden_states.backward(grad_hidden_states, retain_graph=True)

        with torch.no_grad():
            # X_2 = Y_2 - g(Y_1)
            hidden_states = hidden_states - res_hidden_states
            del res_hidden_states

            grad_attn_output = grad_attn_output + next_attn_output.grad
            next_attn_output.grad = None

        with torch.enable_grad():
            hidden_states.requires_grad = True

            # set seed to have correct dropout
            torch.manual_seed(self.attention_seed)
            # f(X_2)
            # use cached buckets for backprob if buckets not None for LSHSelfAttention
            output = self.attention(
                hidden_states=hidden_states,
                head_mask=head_mask,
                attention_mask=attention_mask,
                buckets=buckets,
            ).hidden_states
            output.backward(grad_attn_output, retain_graph=True)

        with torch.no_grad():
            # X_1 = Y_1 - f(X_2)
            attn_output = next_attn_output - output
            del output, next_attn_output

            grad_hidden_states = grad_hidden_states + hidden_states.grad
            hidden_states.grad = None
            hidden_states = hidden_states.detach()

        return ReformerBackwardOutput(
            attn_output=attn_output,
            hidden_states=hidden_states,
            grad_attn_output=grad_attn_output,
            grad_hidden_states=grad_hidden_states,
        )


class _ReversibleFunction(Function):
    """
    To prevent PyTorch from performing the usual backpropagation, a customized backward function is implemented here.
    This way it is made sure that no memory expensive activations are saved during the forward pass. This function is
    heavily inspired by https://github.com/lucidrains/reformer-pytorch/blob/master/reformer_pytorch/reversible.py
    """

    @staticmethod
    def forward(
        ctx,
        hidden_states,
        layers,
        attention_mask,
        head_mask,
        num_hashes,
        all_hidden_states,
        all_attentions,
        past_buckets_states,
        use_cache,
        orig_sequence_length,
        output_hidden_states,
        output_attentions,
    ):
        all_buckets = ()

        # split duplicated tensor
        hidden_states, attn_output = torch.chunk(hidden_states, 2, dim=-1)

        for layer_id, (layer, layer_head_mask) in enumerate(zip(layers, head_mask)):
            if output_hidden_states is True:
                all_hidden_states.append(hidden_states)

            layer_outputs = layer(
                prev_attn_output=attn_output,
                hidden_states=hidden_states,
                attention_mask=attention_mask,
                head_mask=layer_head_mask,
                num_hashes=num_hashes,
                past_buckets_states=past_buckets_states,
                use_cache=use_cache,
                orig_sequence_length=orig_sequence_length,
                output_attentions=output_attentions,
            )

            attn_output = layer_outputs.attn_output
            hidden_states = layer_outputs.hidden_states
            all_buckets = all_buckets + (layer_outputs.buckets,)

            if output_attentions:
                all_attentions.append(layer_outputs.attention_probs)

        # Add last layer
        if output_hidden_states is True:
            all_hidden_states.append(hidden_states)

        # attach params to ctx for backward
        ctx.save_for_backward(attn_output.detach(), hidden_states.detach())
        ctx.layers = layers
        ctx.all_buckets = all_buckets
        ctx.head_mask = head_mask
        ctx.attention_mask = attention_mask

        # Concatenate 2 RevNet outputs
        return torch.cat([attn_output, hidden_states], dim=-1)

    @staticmethod
    def backward(ctx, grad_hidden_states):
        grad_attn_output, grad_hidden_states = torch.chunk(grad_hidden_states, 2, dim=-1)

        # retrieve params from ctx for backward
        attn_output, hidden_states = ctx.saved_tensors

        # create tuple
        output = ReformerBackwardOutput(
            attn_output=attn_output,
            hidden_states=hidden_states,
            grad_attn_output=grad_attn_output,
            grad_hidden_states=grad_hidden_states,
        )

        # free memory
        del grad_attn_output, grad_hidden_states, attn_output, hidden_states

        layers = ctx.layers
        all_buckets = ctx.all_buckets
        head_mask = ctx.head_mask
        attention_mask = ctx.attention_mask

        for idx, layer in enumerate(layers[::-1]):
            # pop last buckets from stack
            buckets = all_buckets[-1]
            all_buckets = all_buckets[:-1]

            # backprop
            output = layer.backward_pass(
                next_attn_output=output.attn_output,
                hidden_states=output.hidden_states,
                grad_attn_output=output.grad_attn_output,
                grad_hidden_states=output.grad_hidden_states,
                head_mask=head_mask[len(layers) - idx - 1],
                attention_mask=attention_mask,
                buckets=buckets,
            )

        assert all_buckets == (), "buckets have to be empty after backpropagation"
        grad_hidden_states = torch.cat([output.grad_attn_output, output.grad_hidden_states], dim=-1)

        # num of return vars has to match num of forward() args
        # return gradient for hidden_states arg and None for other args
        return grad_hidden_states, None, None, None, None, None, None, None, None, None, None, None


class ReformerEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dropout = config.hidden_dropout_prob

        self.layers = nn.ModuleList([ReformerLayer(config, i) for i in range(config.num_hidden_layers)])
        # Reformer is using Rev Nets, thus last layer outputs are concatenated and
        # Layer Norm is done over 2 * hidden_size
        self.layer_norm = nn.LayerNorm(2 * config.hidden_size, eps=config.layer_norm_eps)

    def forward(
        self,
        hidden_states,
        attention_mask=None,
        head_mask=None,
        num_hashes=None,
        past_buckets_states=None,
        use_cache=False,
        orig_sequence_length=None,
        output_hidden_states=False,
        output_attentions=False,
    ):
        # hidden_states and attention lists to be filled if wished
        all_hidden_states = []
        all_attentions = []

        # init cached hidden states if necessary
        if past_buckets_states is None:
            past_buckets_states = [((None), (None)) for i in range(len(self.layers))]

        # concat same tensor for reversible ResNet
        hidden_states = torch.cat([hidden_states, hidden_states], dim=-1)
        hidden_states = _ReversibleFunction.apply(
            hidden_states,
            self.layers,

~~~

#### 22. bash

~~~
cd /testbed/src/transformers/models; sed -n 494,528p openai/modeling_openai.py; echo ==TXL; sed -n 908,975p transfo_xl/modeling_transfo_xl.py; grep -n "def _update_mems" -A25 transfo_xl/modeling_transfo_xl.py; echo ==FSMT; sed -n 800,846p fsmt/modeling_fsmt.py; echo ==XLN; sed -n 328,520p xlnet/modeling_xlnet.py; echo; sed -n 660,700p gpt2/modeling_gpt2.py; sed -n 385,425p ctrl/modeling_ctrl.py
~~~

**Result 22**

~~~
exit code 0, 0.2s
        else:
            token_type_embeds = 0
        hidden_states = inputs_embeds + position_embeds + token_type_embeds
        hidden_states = self.drop(hidden_states)

        output_shape = input_shape + (hidden_states.size(-1),)

        all_attentions = () if output_attentions else None
        all_hidden_states = () if output_hidden_states else None
        for i, block in enumerate(self.h):
            if output_hidden_states:
                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)

            outputs = block(hidden_states, attention_mask, head_mask[i], output_attentions=output_attentions)
            hidden_states = outputs[0]
            if output_attentions:
                all_attentions = all_attentions + (outputs[1],)

        hidden_states = hidden_states.view(*output_shape)
        # Add last layer
        if output_hidden_states:
            all_hidden_states = all_hidden_states + (hidden_states,)

        if not return_dict:
            return tuple(v for v in [hidden_states, all_hidden_states, all_attentions] if v is not None)

        return BaseModelOutput(
            last_hidden_state=hidden_states,
            hidden_states=all_hidden_states,
            attentions=all_attentions,
        )


@add_start_docstrings(
    """
==TXL
        else:
            dec_attn_mask = torch.triu(word_emb.new_ones((qlen, klen), dtype=torch.uint8), diagonal=1 + mlen)[
                :, :, None
            ]

        hids = []
        attentions = [] if output_attentions else None
        if self.attn_type == 0:  # default
            pos_seq = torch.arange(klen - 1, -1, -1.0, device=word_emb.device, dtype=word_emb.dtype)
            if self.clamp_len > 0:
                pos_seq.clamp_(max=self.clamp_len)
            pos_emb = self.pos_emb(pos_seq)

            core_out = self.drop(word_emb)
            pos_emb = self.drop(pos_emb)

            for i, layer in enumerate(self.layers):
                hids.append(core_out)
                mems_i = None if mems is None else mems[i]
                layer_outputs = layer(
                    core_out,
                    pos_emb,
                    dec_attn_mask=dec_attn_mask,
                    mems=mems_i,
                    head_mask=head_mask[i],
                    output_attentions=output_attentions,
                )
                core_out = layer_outputs[0]
                if output_attentions:
                    attentions.append(layer_outputs[1])
        else:  # learnable embeddings and absolute embeddings
            raise NotImplementedError  # Removed these to avoid maintaining dead code - They are not used in our pretrained checkpoint

        core_out = self.drop(core_out)

        new_mems = self._update_mems(hids, mems, mlen, qlen)

        if output_hidden_states:
            # Add last layer and transpose to library standard shape [bsz, len, hidden_dim]
            hids.append(core_out)
            hids = tuple(t.transpose(0, 1).contiguous() for t in hids)
        else:
            hids = None
        if output_attentions:
            # Transpose to library standard shape [bsz, n_heads, query_seq_len, key_seq_len]
            attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)
        # We transpose back here to shape [bsz, len, hidden_dim]
        core_out = core_out.transpose(0, 1).contiguous()

        if not return_dict:
            return tuple(v for v in [core_out, new_mems, hids, attentions] if v is not None)

        return TransfoXLModelOutput(
            last_hidden_state=core_out,
            mems=new_mems,
            hidden_states=hids,
            attentions=attentions,
        )


@add_start_docstrings(
    """
    The Transformer-XL Model with a language modeling head on top (adaptive softmax with weights tied to the adaptive
    input embeddings)
    """,
    TRANSFO_XL_START_DOCSTRING,
)
class TransfoXLLMHeadModel(TransfoXLPreTrainedModel):
817:    def _update_mems(self, hids, mems, mlen, qlen):
818-        # does not deal with None
819-        if mems is None:
820-            return None
821-
822-        # mems is not None
823-        assert len(hids) == len(mems), "len(hids) != len(mems)"
824-
825-        # There are `mlen + qlen` steps that can be cached into mems
826-        with torch.no_grad():
827-            new_mems = []
828-            end_idx = mlen + max(0, qlen)
829-            beg_idx = max(0, end_idx - self.mem_len)
830-            for i in range(len(hids)):
831-
832-                cat = torch.cat([mems[i], hids[i]], dim=0)
833-                new_mems.append(cat[beg_idx:end_idx].detach())
834-
835-        return new_mems
836-
837-    @add_start_docstrings_to_model_forward(TRANSFO_XL_INPUTS_DOCSTRING)
838-    @add_code_sample_docstrings(
839-        tokenizer_class=_TOKENIZER_FOR_DOC,
840-        checkpoint="transfo-xl-wt103",
841-        output_type=TransfoXLModelOutput,
842-        config_class=_CONFIG_FOR_DOC,
==FSMT
            "prev_key_padding_mask": key_padding_mask if not static_kv else None,
        }

        assert k is not None
        src_len = k.size(1)
        attn_weights = torch.bmm(q, k.transpose(1, 2))
        assert attn_weights.size() == (bsz * self.num_heads, tgt_len, src_len)

        if attn_mask is not None:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len) + attn_mask
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)

        # This is part of a workaround to get around fork/join parallelism not supporting Optional types.
        if key_padding_mask is not None and key_padding_mask.dim() == 0:
            key_padding_mask = None
        assert key_padding_mask is None or key_padding_mask.size()[:2] == (
            bsz,
            src_len,
        )

        if key_padding_mask is not None:  # don't attend to padding symbols
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)

...[1470 characters omitted]...
    output_attentions=False,
    ):
        if g is not None:
            # Two-stream attention with relative positional encoding.
            # content based attention score
            if mems is not None and mems.dim() > 1:
                cat = torch.cat([mems, h], dim=0)
            else:
                cat = h

            # content-based key head
            k_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.k)

            # content-based value head
            v_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.v)

            # position-based key head
            k_head_r = torch.einsum("ibh,hnd->ibnd", r, self.r)

            # h-stream
            # content-stream query head
            q_head_h = torch.einsum("ibh,hnd->ibnd", h, self.q)

            # core attention ops
            attn_vec_h = self.rel_attn_core(
                q_head_h,
                k_head_h,
                v_head_h,
                k_head_r,
                seg_mat=seg_mat,
                attn_mask=attn_mask_h,
                head_mask=head_mask,
                output_attentions=output_attentions,
            )

            if output_attentions:
                attn_vec_h, attn_prob_h = attn_vec_h

            # post processing
            output_h = self.post_attention(h, attn_vec_h)

            # g-stream
            # query-stream query head
            q_head_g = torch.einsum("ibh,hnd->ibnd", g, self.q)

            # core attention ops
            if target_mapping is not None:
                q_head_g = torch.einsum("mbnd,mlb->lbnd", q_head_g, target_mapping)
                attn_vec_g = self.rel_attn_core(
                    q_head_g,
                    k_head_h,
                    v_head_h,
                    k_head_r,
                    seg_mat=seg_mat,
                    attn_mask=attn_mask_g,
                    head_mask=head_mask,
                    output_attentions=output_attentions,
                )

                if output_attentions:
                    attn_vec_g, attn_prob_g = attn_vec_g

                attn_vec_g = torch.einsum("lbnd,mlb->mbnd", attn_vec_g, target_mapping)
            else:
                attn_vec_g = self.rel_attn_core(
                    q_head_g,
                    k_head_h,
                    v_head_h,
                    k_head_r,
                    seg_mat=seg_mat,
                    attn_mask=attn_mask_g,
                    head_mask=head_mask,
                    output_attentions=output_attentions,
                )

                if output_attentions:
                    attn_vec_g, attn_prob_g = attn_vec_g

            # post processing
            output_g = self.post_attention(g, attn_vec_g)

            if output_attentions:
                attn_prob = attn_prob_h, attn_prob_g

        else:
            # Multi-head attention with relative positional encoding
            if mems is not None and mems.dim() > 1:
                cat = torch.cat([mems, h], dim=0)
            else:
                cat = h

            # content heads
            q_head_h = torch.einsum("ibh,hnd->ibnd", h, self.q)
            k_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.k)
            v_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.v)

            # positional heads
            # type casting for fp16 support
            k_head_r = torch.einsum("ibh,hnd->ibnd", r.type(self.r.dtype), self.r)

            # core attention ops
            attn_vec = self.rel_attn_core(
                q_head_h,
                k_head_h,
                v_head_h,
                k_head_r,
                seg_mat=seg_mat,
                attn_mask=attn_mask_h,
                head_mask=head_mask,
                output_attentions=output_attentions,
            )

            if output_attentions:
                attn_vec, attn_prob = attn_vec

            # post processing
            output_h = self.post_attention(h, attn_vec)
            output_g = None

        outputs = (output_h, output_g)
        if output_attentions:
            outputs = outputs + (attn_prob,)
        return outputs


class XLNetFeedForward(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.layer_norm = nn.LayerNorm(config.d_model, eps=config.layer_norm_eps)
        self.layer_1 = nn.Linear(config.d_model, config.d_inner)
        self.layer_2 = nn.Linear(config.d_inner, config.d_model)
        self.dropout = nn.Dropout(config.dropout)
        if isinstance(config.ff_activation, str):
            self.activation_function = ACT2FN[config.ff_activation]
        else:
            self.activation_function = config.ff_activation

    def forward(self, inp):
        output = inp
        output = self.layer_1(output)
        output = self.activation_function(output)
        output = self.dropout(output)
        output = self.layer_2(output)
        output = self.dropout(output)
        output = self.layer_norm(output + inp)
        return output


class XLNetLayer(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.rel_attn = XLNetRelativeAttention(config)
        self.ff = XLNetFeedForward(config)
        self.dropout = nn.Dropout(config.dropout)
        self.chunk_size_feed_forward = config.chunk_size_feed_forward
        self.seq_len_dim = 1

    def forward(
        self,
        output_h,
        output_g,
        attn_mask_h,
        attn_mask_g,
        r,
        seg_mat,
        mems=None,
        target_mapping=None,
        head_mask=None,
        output_attentions=False,
    ):
        outputs = self.rel_attn(
            output_h,
            output_g,
            attn_mask_h,
            attn_mask_g,
            r,
            seg_mat,


        # If a 2D ou 3D attention mask is provided for the cross-attention
        # we need to make broadcastable to [batch_size, num_heads, seq_length, seq_length]
        if self.config.add_cross_attention and encoder_hidden_states is not None:
            encoder_batch_size, encoder_sequence_length, _ = encoder_hidden_states.size()
            encoder_hidden_shape = (encoder_batch_size, encoder_sequence_length)
            if encoder_attention_mask is None:
                encoder_attention_mask = torch.ones(encoder_hidden_shape, device=device)
            encoder_attention_mask = self.invert_attention_mask(encoder_attention_mask)
        else:
            encoder_attention_mask = None

        # Prepare head mask if needed
        # 1.0 in head_mask indicate we keep the head
        # attention_probs has shape bsz x n_heads x N x N
        # head_mask has shape n_layer x batch x n_heads x N x N
        head_mask = self.get_head_mask(head_mask, self.config.n_layer)

        if inputs_embeds is None:
            inputs_embeds = self.wte(input_ids)
        position_embeds = self.wpe(position_ids)
        hidden_states = inputs_embeds + position_embeds

        if token_type_ids is not None:
            token_type_embeds = self.wte(token_type_ids)
            hidden_states = hidden_states + token_type_embeds

        hidden_states = self.drop(hidden_states)

        output_shape = input_shape + (hidden_states.size(-1),)

        presents = () if use_cache else None
        all_self_attentions = () if output_attentions else None
        all_cross_attentions = () if output_attentions and self.config.add_cross_attention else None
        all_hidden_states = () if output_hidden_states else None
        for i, (block, layer_past) in enumerate(zip(self.h, past_key_values)):

            # Model parallel
            if self.model_parallel:
                torch.cuda.set_device(hidden_states.device)
                # Ensure layer_past is on same device as hidden_states (might not be correct)
            input_shape = inputs_embeds.size()[:-1]
            batch_size = inputs_embeds.shape[0]
        else:
            raise ValueError("You have to specify either input_ids or inputs_embeds")

        if past_key_values is None:
            past_length = 0
            past_key_values = [None] * len(self.h)
        else:
            past_length = past_key_values[0][0].size(-2)
        if position_ids is None:
            device = input_ids.device if input_ids is not None else inputs_embeds.device
            position_ids = torch.arange(past_length, input_shape[-1] + past_length, dtype=torch.long, device=device)
            position_ids = position_ids.unsqueeze(0).view(-1, input_shape[-1])

        # Attention mask.
        if attention_mask is not None:
            assert batch_size > 0, "batch_size has to be defined and > 0"
            attention_mask = attention_mask.view(batch_size, -1)
            # We create a 3D attention mask from a 2D tensor mask.
            # Sizes are [batch_size, 1, 1, to_seq_length]
            # So we can broadcast to [batch_size, num_heads, from_seq_length, to_seq_length]
            # this attention mask is more simple than the triangular masking of causal attention
            # used in OpenAI GPT, we just need to prepare the broadcast dimension here.
            attention_mask = attention_mask.unsqueeze(1).unsqueeze(2)

            # Since attention_mask is 1.0 for positions we want to attend and 0.0 for
            # masked positions, this operation will create a tensor which is 0.0 for
            # positions we want to attend and -10000.0 for masked positions.
            # Since we are adding it to the raw scores before the softmax, this is
            # effectively the same as removing these entirely.
            attention_mask = attention_mask.to(dtype=self.dtype)  # fp16 compatibility
            attention_mask = (1.0 - attention_mask) * -10000.0

        # Prepare head mask if needed
        head_mask = self.get_head_mask(head_mask, self.config.n_layer)

        if token_type_ids is not None:
            token_type_ids = token_type_ids.view(-1, input_shape[-1])
            token_type_embeds = self.w(token_type_ids)
            token_type_embeds *= np.sqrt(self.d_model_size)

~~~

#### 23. bash

~~~
cd /testbed; grep -n "def test_layer\|def test_.*attn\|local_attent\|global_attent" -A3 tests/test_modeling_longformer.py | head -120; grep -n "attn_probs\|attention_probs" src/transformers/models/longformer/modeling_longformer.py; sed -n 395,490p tests/test_modeling_xlnet.py | grep -n "common" -A25; grep -rn "XLNetRelativeAttention\|RelPartialLearnable\|rel_attn_core" src examples templates --include=*.py | grep -v "modeling_xlnet\|modeling_tf"
~~~

**Result 23**

~~~
exit code 0, 0.3s
144:    def create_and_check_model_with_global_attention_mask(
145-        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
146-    ):
147-        model = LongformerModel(config=config)
--
150:        global_attention_mask = input_mask.clone()
151:        global_attention_mask[:, input_mask.shape[-1] // 2] = 0
152:        global_attention_mask = global_attention_mask.to(torch_device)
153-
154-        result = model(
155-            input_ids,
--
157:            global_attention_mask=global_attention_mask,
158-            token_type_ids=token_type_ids,
159-        )
160:        result = model(input_ids, token_type_ids=token_type_ids, global_attention_mask=global_attention_mask)
161:        result = model(input_ids, global_attention_mask=global_attention_mask)
162-
163-        self.parent.assertEqual(result.last_hidden_state.shape, (self.batch_size, self.seq_length, self.hidden_size))
164-        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, self.hidden_size))
--
184:            global_attention_mask=input_mask,
185-            token_type_ids=token_type_ids,
186-            start_positions=sequence_labels,
187-            end_positions=sequence_labels,
--
226:            global_attention_mask=multiple_choice_input_mask,
227-            token_type_ids=multiple_choice_token_type_ids,
228-            labels=choice_labels,
229-        )
--
243:        global_attention_mask = torch.zeros_like(input_ids)
244-        inputs_dict = {
245-            "input_ids": input_ids,
246-            "token_type_ids": token_type_ids,
--
248:            "global_attention_mask": global_attention_mask,
249-        }
250-        return config, inputs_dict
251-
--
307:    def test_model_global_attention_mask(self):
308-        config_and_inputs = self.model_tester.prepare_config_and_inputs()
309:        self.model_tester.create_and_check_model_with_global_attention_mask(*config_and_inputs)
310-
311-    def test_for_masked_lm(self):
312-        config_and_inputs = self.model_tester.prepare_config_and_inputs()
--
474:    def test_layer_local_attn(self):
475-        model = LongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny")
476-        model.eval()
477-        layer = model.encoder.layer[0].attention.self.to(torch_device)
--
508:    def test_layer_global_attn(self):
509-        model = LongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny")
510-        model.eval()
511-        layer = model.encoder.layer[0].attention.self.to(torch_device)
--
559:    def test_layer_attn_probs(self):
560-        model = LongformerModel.from_pretrained("patrickvonplaten/longformer-random-tiny")
561-        model.eval()
562-        layer = model.encoder.layer[0].attention.self.to(torch_device)
--
576:        output_hidden_states, local_attentions, global_attentions = layer(
577-            hidden_states,
578-            attention_mask=attention_mask,
579-            is_index_masked=is_index_masked,
--
584:        self.assertEqual(local_attentions.shape, (2, 4, 2, 8))
585:        self.assertEqual(global_attentions.shape, (2, 2, 3, 4))
586-
587-        # All tokens with global attention have weight 0 in local attentions.
588:        self.assertTrue(torch.all(local_attentions[0, 2:4, :, :] == 0))
589:        self.assertTrue(torch.all(local_attentions[1, 1:4, :, :] == 0))
590-
591-        # The weight of all tokens with local attention must sum to 1.
592:        self.assertTrue(torch.all(torch.abs(global_attentions[0, :, :2, :].sum(dim=-1) - 1) < 1e-6))
593:        self.assertTrue(torch.all(torch.abs(global_attentions[1, :, :1, :].sum(dim=-1) - 1) < 1e-6))
594-
595-        self.assertTrue(
596-            torch.allclose(
597:                local_attentions[0, 0, 0, :],
598-                torch.tensor(
599-                    [0.3328, 0.0000, 0.0000, 0.0000, 0.0000, 0.3355, 0.3318, 0.0000],
600-                    dtype=torch.float32,
--
609:                local_attentions[1, 0, 0, :],
610-                torch.tensor(
611-                    [0.2492, 0.2502, 0.2502, 0.0000, 0.0000, 0.2505, 0.0000, 0.0000],
612-                    dtype=torch.float32,
--
620:        self.assertTrue(torch.all(torch.abs(global_attentions.sum(dim=-1) - 1) < 1e-6))
621-
622-        self.assertTrue(
623-            torch.allclose(
624:                global_attentions[0, 0, 1, :],
625-                torch.tensor(
626-                    [0.2500, 0.2500, 0.2500, 0.2500],
627-                    dtype=torch.float32,
--
636:                global_attentions[1, 0, 0, :],
637-                torch.tensor(
638-                    [0.2497, 0.2500, 0.2499, 0.2504],
639-                    dtype=torch.float32,
--
673:        global_attention_mask = torch.zeros(input_ids.shape, dtype=torch.long, device=input_ids.device)
674:        global_attention_mask[:, [1, 4, 21]] = 1  # Set global attention on a few random positions
675-
676:        output = model(input_ids, attention_mask=attention_mask, global_attention_mask=global_attention_mask)[0]
677-
678-        expected_output_sum = torch.tensor(74585.8594, device=torch_device)
679-        expected_output_mean = torch.tensor(0.0243, device=torch_device)
541:        self.dropout = config.attention_probs_dropout_prob
609:        ], f"local_attn_probs should be of size ({batch_size}, {seq_len}, {self.num_heads}, {self.one_sided_attn_window_size * 2 + 1}), but is of size {attn_scores.size()}"
622:            global_key_attn_scores = self._concat_with_global_key_attn_probs(
630:            # concat to local_attn_probs
637:        local_attn_probs_fp32 = F.softmax(attn_scores, dim=-1, dtype=torch.float32)  # use fp32 for numerical stability
638:        local_attn_probs = local_attn_probs_fp32.type_as(attn_scores)
641:        del local_attn_probs_fp32
644:        local_attn_probs = torch.masked_fill(local_attn_probs, is_index_masked[:, :, None, None], 0.0)
647:        local_attn_probs = F.dropout(local_attn_probs, p=self.dropout, training=self.training)
656:                attn_probs=local_attn_probs,
663:            attn_output = self._sliding_chunks_matmul_attn_probs_value(
664:                local_attn_probs, value_vectors, self.one_sided_attn_window_size
673:            global_attn_output, global_attn_probs = self._compute_global_attn_output_from_hidden(
693:            # Fill with 0 now, the correct values are in 'global_attn_probs'.
694:            local_attn_probs[is_index_global_attn_nonzero] = 0
696:        outputs = (attn_output.transpose(0, 1), local_attn_probs)
698:        return outputs + (global_attn_probs,) if is_global_attn else outputs
842:    def _sliding_chunks_matmul_attn_probs_value(
843:        self, attn_probs: torch.Tensor, value: torch.Tensor, window_overlap: int
846:        Same as _sliding_chunks_query_key_matmul but for attn_probs and value tensors. Returned tensor will be of the
847:        same shape as `attn_probs`
852:        assert attn_probs.size()[:3] == value.size()[:3]
853:        assert attn_probs.size(3) == 2 * window_overlap + 1
857:        chunked_attn_probs = attn_probs.transpose(1, 2).reshape(
878:        chunked_attn_probs = self._pad_and_diagonalize(chunked_attn_probs)
880:        context = torch.einsum("bcwd,bcdh->bcwh", (chunked_attn_probs, chunked_value))
912:    def _concat_with_global_key_attn_probs(
931:        attn_probs_from_global_key = torch.einsum("blhd,bshd->blhs", (query_vectors, key_vectors_only_global))
933:        attn_probs_from_global_key[
937:        return attn_probs_from_global_key
942:        attn_probs,
947:        batch_size = attn_probs.shape[0]
950:        attn_probs_only_global = attn_probs.narrow(-1, 0, max_num_global_attn_indices)
958:        # attn = torch.einsum('blhs,bshd->blhd', (selected_attn_probs, selected_v))
961:            attn_probs_only_global.transpose(1, 2), value_vectors_only_global.transpose(1, 2)
965:        attn_probs_without_global = attn_probs.narrow(
966:            -1, max_num_global_attn_indices, attn_probs.size(-1) - max_num_global_attn_indices
970:        attn_output_without_global = self._sliding_chunks_matmul_attn_probs_value(
971:            attn_probs_without_global, value_vectors, self.one_sided_attn_window_size
1036:        global_attn_probs_float = F.softmax(
1040:        global_attn_probs = F.dropout(
1041:            global_attn_probs_float.type_as(global_attn_scores), p=self.dropout, training=self.training
1045:        global_attn_output = torch.bmm(global_attn_probs, global_value_vectors)
1053:        global_attn_probs = global_attn_probs.view(batch_size, self.num_heads, max_num_global_attn_indices, seq_len)
1057:        return global_attn_output, global_attn_probs
67:    def prepare_config_and_inputs_for_common(self):
68-        config_and_inputs = self.prepare_config_and_inputs()
69-        (
70-            config,
71-            input_ids_1,
72-            input_ids_2,
73-            input_ids_q,
74-            perm_mask,
75-            input_mask,
76-            target_mapping,
77-            segment_ids,
78-            lm_labels,
79-            sequence_labels,
80-            is_impossible_labels,
81-            token_labels,
82-        ) = config_and_inputs
83-        inputs_dict = {"input_ids": input_ids_1}
84-        return config, inputs_dict
85-
86-
87-@require_torch
88-class XLNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
89-    all_model_classes = (
90-        (
91-            XLNetModel,
92-            XLNetLMHeadModel,
src/transformers/models/transfo_xl/modeling_transfo_xl.py:233:class RelPartialLearnableMultiHeadAttn(nn.Module):
src/transformers/models/transfo_xl/modeling_transfo_xl.py:375:class RelPartialLearnableDecoderLayer(nn.Module):
src/transformers/models/transfo_xl/modeling_transfo_xl.py:379:        self.dec_attn = RelPartialLearnableMultiHeadAttn(
src/transformers/models/transfo_xl/modeling_transfo_xl.py:763:                    RelPartialLearnableDecoderLayer(

~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "        encoder_states = [] if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n        for encoder_layer in self.layers:\n            if output_hidden_states:\n                encoder_states.append(x)\n",
 "new": "        encoder_states = () if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n        for encoder_layer in self.layers:\n            if output_hidden_states:\n                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                x = x.transpose(0, 1)  # T x B x C -> B x T x C\n                encoder_states = encoder_states + (x,)\n                x = x.transpose(0, 1)  # B x T x C -> T x B x C\n"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "        if output_hidden_states:\n            encoder_states.append(x)\n            # T x B x C -> B x T x C\n            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)\n\n        # T x B x C -> B x T x C\n        x = x.transpose(0, 1)\n\n",
 "new": "\n        # T x B x C -> B x T x C\n        x = x.transpose(0, 1)\n\n        if output_hidden_states:\n            encoder_states = encoder_states + (x,)\n\n"
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "            if output_hidden_states:\n                all_hidden_states += (x,)\n",
 "new": "            if output_hidden_states:\n                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                x = x.transpose(0, 1)  # (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)\n                all_hidden_states += (x,)\n                x = x.transpose(0, 1)  # (BS, seq_len, model_dim) -> (seq_len, BS, model_dim)\n"
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "        if output_hidden_states:\n            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)\n",
 "new": ""
}
~~~

**Result 27**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "        attn_weights = F.softmax(attn_weights, dim=-1)\n        attn_probs = F.dropout(",
 "new": "        attn_weights = F.softmax(attn_weights, dim=-1)\n\n        if output_attentions:\n            # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it\n            attn_weights_reshaped = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)\n            attn_weights = attn_weights_reshaped.view(bsz * self.num_heads, tgt_len, src_len)\n        else:\n            attn_weights_reshaped = None\n\n        attn_probs = F.dropout("
}
~~~

**Result 28**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/transformers/models/bart/modeling_bart.py",
 "old": "        if output_attentions:\n            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)\n        else:\n            attn_weights = None\n        return attn_output, attn_weights\n",
 "new": "        return attn_output, attn_weights_reshaped\n"
}
~~~

**Result 29**

~~~
Edited /testbed/src/transformers/models/bart/modeling_bart.py (1 replacement(s)).
~~~

#### 30. bash

~~~
cd /testbed; sed -n 822,848p src/transformers/models/fsmt/modeling_fsmt.py; sed -n 965,1020p src/transformers/models/prophetnet/modeling_prophetnet.py; sed -n 515,560p src/transformers/models/xlnet/modeling_xlnet.py; sed -n 1165,1205p src/transformers/models/xlnet/modeling_xlnet.py
~~~

**Result 30**

~~~
exit code 0, 0.2s
            reshaped = key_padding_mask.unsqueeze(1).unsqueeze(2)
            attn_weights = attn_weights.masked_fill(reshaped, float("-inf"))
            attn_weights = attn_weights.view(bsz * self.num_heads, tgt_len, src_len)
        attn_weights = F.softmax(attn_weights, dim=-1)
        attn_probs = F.dropout(
            attn_weights,
            p=self.dropout,
            training=self.training,
        )

        assert v is not None
        attn_output = torch.bmm(attn_probs, v)
        assert attn_output.size() == (bsz * self.num_heads, tgt_len, self.head_dim)
        attn_output = attn_output.transpose(0, 1).contiguous().view(tgt_len, bsz, embed_dim)
        attn_output = self.out_proj(attn_output)
        if output_attentions:
            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)
        else:
            attn_weights = None
        return attn_output, attn_weights

    def _use_saved_state(self, k, v, saved_state, key_padding_mask, static_kv, bsz):
        # saved states are stored with shape (bsz, num_heads, seq_len, head_dim)
        if "prev_key" in saved_state:
            _prev_key = saved_state["prev_key"]
            assert _prev_key is not None
            prev_key = _prev_key.view(bsz * self.num_heads, -1, self.head_dim)
        )  # [B,T,Buckets,head]
        rel_pos_embeddings = rel_pos_embeddings.reshape(attn_weights.shape[:2] + (-1,))  # [B*head,T,Buckets]

        main_relative_position_buckets = (
            main_relative_position_buckets.repeat(1, self.num_attn_heads, 1)
            .view(-1, main_relative_position_buckets.shape[-1])
            .long()
        )  # [B*head*T, T]
        rel_pos_embeddings = rel_pos_embeddings.reshape(-1, rel_pos_embeddings.size(-1))  # [B*head*T,Buckets]

        main_relative_pos_embeddings = torch.gather(
            rel_pos_embeddings, dim=1, index=main_relative_position_buckets
        ).view(attn_weights.shape[:2] + (-1,))

        return main_relative_pos_embeddings

    def get_predict_relative_pos_embeddings(
        self, hidden_states, attn_weights, position_ids, predict_relative_position_buckets
    ):
        # input hidden_states [ngram, T,B,C], input attn_weights [ngram, B*head,T,S], input position_ids [B,T] or [1,1], input predict_relative_position_buckets [B,T, 2*T] or None

        sequence_length, batch_size = hidden_states.shape[1:3]

        if predict_relative_position_buckets is None:
            key_sequence_length = attn_weights.shape[-1]
            assert (
                position_ids[0][0] == key_sequence_length - 1
            ), "`position_ids` are incorrect. They should be of the format 1 2 3 4 5 ... (key_sequence_length - 1)"
            relative_positions = (
                torch.arange(0, key_sequence_length)
                .unsqueeze(0)
                .unsqueeze(0)
                .repeat(batch_size, sequence_length, 1)
                .to(position_ids.device)
            )

            relative_positions = relative_positions - position_ids.unsqueeze(0).repeat(batch_size, sequence_length, 1)
            predict_relative_position_buckets = compute_relative_buckets(
                self.num_buckets, self.relative_max_distance, relative_positions, False
            )

        hidden_states = hidden_states.transpose(1, 2)  # [ngram, B, T, C]
        rel_pos_embeddings = self.relative_pos_embeddings(hidden_states).view(
            hidden_states.shape[:-1] + (self.num_buckets, self.num_attn_heads)
        )  # [ngram, B, T, bucket, head]
        rel_pos_embeddings = rel_pos_embeddings.permute(0, 1, 4, 2, 3).reshape(
            self.ngram * batch_size * self.num_attn_heads, sequence_length, -1
        )  # [ngram*B*head, T, bucket]

        predict_relative_position_buckets = predict_relative_position_buckets.unsqueeze(0).repeat(
            self.ngram, 1, self.num_attn_heads, 1
        )  # [ngram, B, head*T, S]

        rel_pos_embeddings = rel_pos_embeddings.reshape(-1, rel_pos_embeddings.size(-1))
        predict_relative_position_buckets = predict_relative_position_buckets.view(
            -1, predict_relative_position_buckets.size(-1)
            output_h,
            output_g,
            attn_mask_h,
            attn_mask_g,
            r,
            seg_mat,
            mems=mems,
            target_mapping=target_mapping,
            head_mask=head_mask,
            output_attentions=output_attentions,
        )
        output_h, output_g = outputs[:2]

        if output_g is not None:
            output_g = apply_chunking_to_forward(
                self.ff_chunk, self.chunk_size_feed_forward, self.seq_len_dim, output_g
            )
        output_h = apply_chunking_to_forward(self.ff_chunk, self.chunk_size_feed_forward, self.seq_len_dim, output_h)

        outputs = (output_h, output_g) + outputs[2:]  # Add again attentions if there are there
        return outputs

    def ff_chunk(self, output_x):
        output_x = self.ff(output_x)
        return output_x


class XLNetPreTrainedModel(PreTrainedModel):
    """
    An abstract class to handle weights initialization and a simple interface for downloading and loading pretrained
    models.
    """

    config_class = XLNetConfig
    load_tf_weights = load_tf_weights_in_xlnet
    base_model_prefix = "transformer"

    def _init_weights(self, module):
        """Initialize the weights."""
        if isinstance(module, (nn.Linear, nn.Embedding)):
            # Slightly different from the TF version which uses truncated_normal for initialization
            # cf https://github.com/pytorch/pytorch/pull/5617
            module.weight.data.normal_(mean=0.0, std=self.config.initializer_range)
            if isinstance(module, nn.Linear) and module.bias is not None:
                module.bias.data.zero_()
        elif isinstance(module, nn.LayerNorm):
            non_tgt_mask = None

        # Word embeddings and prepare h & g hidden states
        if inputs_embeds is not None:
            word_emb_k = inputs_embeds
        else:
            word_emb_k = self.word_embedding(input_ids)
        output_h = self.dropout(word_emb_k)
        if target_mapping is not None:
            word_emb_q = self.mask_emb.expand(target_mapping.shape[0], bsz, -1)
            # else:  # We removed the inp_q input which was same as target mapping
            #     inp_q_ext = inp_q[:, :, None]
            #     word_emb_q = inp_q_ext * self.mask_emb + (1 - inp_q_ext) * word_emb_k
            output_g = self.dropout(word_emb_q)
        else:
            output_g = None

        # Segment embedding
        if token_type_ids is not None:
            # Convert `token_type_ids` to one-hot `seg_mat`
            if mlen > 0:
                mem_pad = torch.zeros([mlen, bsz], dtype=torch.long, device=device)
                cat_ids = torch.cat([mem_pad, token_type_ids], dim=0)
            else:
                cat_ids = token_type_ids

            # `1` indicates not in the same segment [qlen x klen x bsz]
            seg_mat = (token_type_ids[:, None] != cat_ids[None, :]).long()
            seg_mat = F.one_hot(seg_mat, num_classes=2).to(dtype_float)
        else:
            seg_mat = None

        # Positional encoding
        pos_emb = self.relative_positional_encoding(qlen, klen, bsz=bsz)
        pos_emb = self.dropout(pos_emb)

        # Prepare head mask if needed
        # 1.0 in head_mask indicate we keep the head
        # attention_probs has shape bsz x n_heads x N x N
        # input head_mask has shape [num_heads] or [num_hidden_layers x num_heads] (a head_mask for each layer)
        # and head_mask is converted to shape [num_hidden_layers x qlen x klen x bsz x n_head]

~~~

#### 31. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "        encoder_states = [] if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n        for encoder_layer in self.layers:\n            if output_hidden_states:\n                encoder_states.append(x)\n",
 "new": "        encoder_states = () if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n        for encoder_layer in self.layers:\n            if output_hidden_states:\n                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                x = x.transpose(0, 1)  # T x B x C -> B x T x C\n                encoder_states = encoder_states + (x,)\n                x = x.transpose(0, 1)  # B x T x C -> T x B x C\n"
}
~~~

**Result 31**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "        if output_hidden_states:\n            encoder_states.append(x)\n            # T x B x C -> B x T x C\n            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)\n\n        # T x B x C -> B x T x C\n        x = x.transpose(0, 1)\n\n",
 "new": "        # T x B x C -> B x T x C\n        x = x.transpose(0, 1)\n\n        if output_hidden_states:\n            encoder_states = encoder_states + (x,)\n\n"
}
~~~

**Result 32**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "            if output_hidden_states:\n                all_hidden_states += (x,)\n",
 "new": "            if output_hidden_states:\n                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                x = x.transpose(0, 1)  # (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)\n                all_hidden_states += (x,)\n                x = x.transpose(0, 1)  # (BS, seq_len, model_dim) -> (seq_len, BS, model_dim)\n"
}
~~~

**Result 33**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "        if output_hidden_states:\n            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)\n",
 "new": ""
}
~~~

**Result 34**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "        attn_weights = F.softmax(attn_weights, dim=-1)\n        attn_probs = F.dropout(",
 "new": "        attn_weights = F.softmax(attn_weights, dim=-1)\n\n        if output_attentions:\n            # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it\n            attn_weights_reshaped = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)\n            attn_weights = attn_weights_reshaped.view(bsz * self.num_heads, tgt_len, src_len)\n        else:\n            attn_weights_reshaped = None\n\n        attn_probs = F.dropout("
}
~~~

**Result 35**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/src/transformers/models/fsmt/modeling_fsmt.py",
 "old": "        if output_attentions:\n            attn_weights = attn_weights.view(bsz, self.num_heads, tgt_len, src_len)\n        else:\n            attn_weights = None\n        return attn_output, attn_weights\n",
 "new": "        return attn_output, attn_weights_reshaped\n"
}
~~~

**Result 36**

~~~
Edited /testbed/src/transformers/models/fsmt/modeling_fsmt.py (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/src/transformers/models/gpt2/modeling_gpt2.py",
 "old": "                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)\n",
 "new": "                # the next block has to use the returned tensor, otherwise no gradient flows through it\n                hidden_states = hidden_states.view(*output_shape)\n                all_hidden_states = all_hidden_states + (hidden_states,)\n                hidden_states = hidden_states.view(-1, input_shape[-1], hidden_states.size(-1))\n"
}
~~~

**Result 37**

~~~
Edited /testbed/src/transformers/models/gpt2/modeling_gpt2.py (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/src/transformers/models/openai/modeling_openai.py",
 "old": "                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)\n",
 "new": "                # the next block has to use the returned tensor, otherwise no gradient flows through it\n                hidden_states = hidden_states.view(*output_shape)\n                all_hidden_states = all_hidden_states + (hidden_states,)\n                hidden_states = hidden_states.view(-1, input_shape[-1], hidden_states.size(-1))\n"
}
~~~

**Result 38**

~~~
Edited /testbed/src/transformers/models/openai/modeling_openai.py (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/src/transformers/models/ctrl/modeling_ctrl.py",
 "old": "                all_hidden_states = all_hidden_states + (hidden_states.view(*output_shape),)\n",
 "new": "                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                hidden_states = hidden_states.view(*output_shape)\n                all_hidden_states = all_hidden_states + (hidden_states,)\n                hidden_states = hidden_states.view(-1, seq_len, hidden_states.size(-1))\n"
}
~~~

**Result 39**

~~~
Edited /testbed/src/transformers/models/ctrl/modeling_ctrl.py (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/src/transformers/models/ctrl/modeling_ctrl.py",
 "old": "        all_attentions = [] if output_attentions else None",
 "new": "        all_attentions = () if output_attentions else None"
}
~~~

**Result 40**

~~~
Edited /testbed/src/transformers/models/ctrl/modeling_ctrl.py (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/src/transformers/models/ctrl/modeling_ctrl.py",
 "old": "                all_attentions.append(outputs[2])",
 "new": "                all_attentions = all_attentions + (outputs[2],)"
}
~~~

**Result 41**

~~~
Edited /testbed/src/transformers/models/ctrl/modeling_ctrl.py (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/src/transformers/models/ctrl/modeling_ctrl.py",
 "old": "        if output_attentions:\n            # let",
 "new": "        # attentions already have the right shape for inputs of shape [bsz, seq_len], in which case they are returned\n        # as is because gradients do not flow through a new view\n        if output_attentions and len(input_shape) != 2:\n            # let"
}
~~~

**Result 42**

~~~
Edited /testbed/src/transformers/models/ctrl/modeling_ctrl.py (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/src/transformers/models/squeezebert/modeling_squeezebert.py",
 "old": "        all_hidden_states = (hidden_states,) if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n\n        for layer in self.layers:\n            layer_output = layer.forward(hidden_states, attention_mask, output_attentions)\n\n            if output_attentions:\n                all_attentions += (layer_output[\"attention_score\"],)\n            if output_hidden_states:\n                all_hidden_states += (layer_output[\"feature_map\"],)\n            hidden_states = layer_output[\"feature_map\"]\n\n        # Transpose hidden states to be compatible with the standard format in Transformers.\n        if all_hidden_states:\n            old_all_hidden_states = all_hidden_states\n            all_hidden_states = ()\n            for hs in old_all_hidden_states:\n                # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]\n                all_hidden_states += (hs.permute(0, 2, 1),)\n\n        # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]\n        hidden_states = hidden_states.permute(0, 2, 1)\n",
 "new": "        all_hidden_states = () if output_hidden_states else None\n        all_attentions = () if output_attentions else None\n\n        for layer in self.layers:\n            if output_hidden_states:\n                # Transpose hidden states to be compatible with the standard format in Transformers. The next layer has\n                # to use the returned tensor, otherwise no gradient flows through it.\n                # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]\n                hidden_states = hidden_states.permute(0, 2, 1)\n                all_hidden_states += (hidden_states,)\n                # [batch_size, sequence_length, hidden_size] --> [batch_size, hidden_size, sequence_length]\n                hidden_states = hidden_states.permute(0, 2, 1)\n\n            layer_output = layer.forward(hidden_states, attention_mask, output_attentions)\n\n            hidden_states = layer_output[\"feature_map\"]\n            if output_attentions:\n                all_attentions += (layer_output[\"attention_score\"],)\n\n        # [batch_size, hidden_size, sequence_length] --> [batch_size, sequence_length, hidden_size]\n        hidden_states = hidden_states.permute(0, 2, 1)\n\n        if output_hidden_states:\n            all_hidden_states += (hidden_states,)\n"
}
~~~

**Result 43**

~~~
Edited /testbed/src/transformers/models/squeezebert/modeling_squeezebert.py (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "            attn_prob = attn_prob * head_mask\n\n        # compute attention vector\n        attn_vec = torch.einsum(\"ijbn,jbnd->ibnd\", (attn_prob, w_head_v))\n",
 "new": "            attn_prob = attn_prob * head_mask\n\n        # Transpose to library standard shape [bsz x n_head x qlen x klen]. The attention vector has to be computed\n        # from the returned tensor, otherwise no gradient flows through it.\n        attn_prob = attn_prob.permute(2, 3, 0, 1).contiguous()\n\n        # compute attention vector\n        attn_vec = torch.einsum(\"bnij,jbnd->ibnd\", (attn_prob, w_head_v))\n"
}
~~~

**Result 44**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "        hids = []\n        attentions = [] if output_attentions else None\n",
 "new": "        hids = []\n        all_hidden_states = () if output_hidden_states else None\n        attentions = () if output_attentions else None\n"
}
~~~

**Result 45**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "                hids.append(core_out)\n                mems_i",
 "new": "                if output_hidden_states:\n                    # Transpose to library standard shape [bsz, len, hidden_dim]. The next layer has to use the\n                    # returned tensor, otherwise no gradient flows through it.\n                    core_out = core_out.transpose(0, 1).contiguous()\n                    all_hidden_states = all_hidden_states + (core_out,)\n                    core_out = core_out.transpose(0, 1)\n                hids.append(core_out)\n                mems_i"
}
~~~

**Result 46**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "                    attentions.append(layer_outputs[1])",
 "new": "                    attentions = attentions + (layer_outputs[1],)"
}
~~~

**Result 47**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "        if output_hidden_states:\n            # Add last layer and transpose to library standard shape [bsz, len, hidden_dim]\n            hids.append(core_out)\n            hids = tuple(t.transpose(0, 1).contiguous() for t in hids)\n        else:\n            hids = None\n        if output_attentions:\n            # Transpose to library standard shape [bsz, n_heads, query_seq_len, key_seq_len]\n            attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)\n        # We transpose back here to shape [bsz, len, hidden_dim]\n        core_out = core_out.transpose(0, 1).contiguous()\n\n        if not return_dict:\n            return tuple(v for v in [core_out, new_mems, hids, attentions] if v is not None)\n",
 "new": "        # We transpose back here to shape [bsz, len, hidden_dim]\n        core_out = core_out.transpose(0, 1).contiguous()\n\n        # Add last layer\n        if output_hidden_states:\n            all_hidden_states = all_hidden_states + (core_out,)\n\n        if not return_dict:\n            return tuple(v for v in [core_out, new_mems, all_hidden_states, attentions] if v is not None)\n"
}
~~~

**Result 48**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py",
 "old": "            hidden_states=hids,\n",
 "new": "            hidden_states=all_hidden_states,\n"
}
~~~

**Result 49**

~~~
Edited /testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/modeling_xlnet.py",
 "old": "        if output_attentions:\n            return attn_vec, torch.einsum(\"bnij->ijbn\", attn_prob)\n",
 "new": "        if output_attentions:\n            # attn_prob already has the library standard shape [bsz x n_head x qlen x klen] and is returned as is,\n            # because gradients do not flow through a transposed copy\n            return attn_vec, attn_prob\n"
}
~~~

**Result 50**

~~~
Edited /testbed/src/transformers/models/xlnet/modeling_xlnet.py (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/modeling_xlnet.py",
 "old": "        attentions = [] if output_attentions else None\n        hidden_states = [] if output_hidden_states else None\n        for",
 "new": "        # when `target_mapping` is provided, `attentions` contains 2-tuples (h-stream, g-stream) and `hidden_states`\n        # alternates between the h-stream and the g-stream\n        attentions = () if output_attentions else None\n        hidden_states = () if output_hidden_states else None\n        for"
}
~~~

**Result 51**

~~~
Edited /testbed/src/transformers/models/xlnet/modeling_xlnet.py (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/modeling_xlnet.py",
 "old": "            if output_hidden_states:\n                hidden_states.append((output_h, output_g) if output_g is not None else output_h)\n\n            outputs",
 "new": "            if output_hidden_states:\n                # Transpose to shape [bsz, len, hidden_dim]. The next layer has to use the returned tensors, otherwise\n                # no gradient flows through them.\n                output_h = output_h.permute(1, 0, 2).contiguous()\n                hidden_states = hidden_states + (output_h,)\n                output_h = output_h.permute(1, 0, 2)\n                if output_g is not None:\n                    output_g = output_g.permute(1, 0, 2).contiguous()\n                    hidden_states = hidden_states + (output_g,)\n                    output_g = output_g.permute(1, 0, 2)\n\n            outputs"
}
~~~

**Result 52**

~~~
Edited /testbed/src/transformers/models/xlnet/modeling_xlnet.py (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/modeling_xlnet.py",
 "old": "                attentions.append(outputs[2])\n\n        # Add last hidden state\n        if output_hidden_states:\n            hidden_states.append((output_h, output_g) if output_g is not None else output_h)\n\n        output = self.dropout(output_g if output_g is not None else output_h)\n\n        # Prepare outputs, we transpose back here to shape [bsz, len, hidden_dim] (cf. beginning of forward() method)\n        output = output.permute(1, 0, 2).contiguous()\n\n        if not use_cache:\n            new_mems = None\n\n        if output_hidden_states:\n            if output_g is not None:\n                hidden_states = tuple(h.permute(1, 0, 2).contiguous() for hs in hidden_states for h in hs)\n            else:\n                hidden_states = tuple(hs.permute(1, 0, 2).contiguous() for hs in hidden_states)\n\n        if output_attentions:\n            if target_mapping is not None:\n                # when target_mapping is provided, there are 2-tuple of attentions\n                attentions = tuple(\n                    tuple(att_stream.permute(2, 3, 0, 1).contiguous() for att_stream in t) for t in attentions\n                )\n            else:\n                attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)\n",
 "new": "                attentions = attentions + (outputs[2],)\n\n        # Prepare outputs, we transpose back here to shape [bsz, len, hidden_dim] (cf. beginning of forward() method)\n        output_h = output_h.permute(1, 0, 2).contiguous()\n        if output_g is not None:\n            output_g = output_g.permute(1, 0, 2).contiguous()\n\n        # Add last hidden state\n        if output_hidden_states:\n            hidden_states = hidden_states + ((output_h, output_g) if output_g is not None else (output_h,))\n\n        output = self.dropout(output_g if output_g is not None else output_h)\n\n        if not use_cache:\n            new_mems = None\n"
}
~~~

**Result 53**

~~~
Edited /testbed/src/transformers/models/xlnet/modeling_xlnet.py (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        attn_weights = F.softmax(attn_weights, dim=-1)\n        attn_probs = F.dropout(",
 "new": "        attn_weights = F.softmax(attn_weights, dim=-1)\n\n        # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it\n        attn_weights_reshaped = attn_weights.view(\n            batch_size, self.num_attn_heads, sequence_length, key_sequence_length\n        )\n        attn_weights = attn_weights_reshaped.view(\n            batch_size * self.num_attn_heads, sequence_length, key_sequence_length\n        )\n\n        attn_probs = F.dropout("
}
~~~

**Result 54**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        attn_weights = attn_weights.view(batch_size, self.num_attn_heads, sequence_length, key_sequence_length)\n        attn_output = F.dropout(attn_output, p=self.dropout, training=self.training)\n        return attn_output, attn_weights\n",
 "new": "        attn_output = F.dropout(attn_output, p=self.dropout, training=self.training)\n        return attn_output, attn_weights_reshaped\n"
}
~~~

**Result 55**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        main_attn_probs = F.dropout(main_attn_probs, p=self.attention_dropout, training=self.training)\n\n        # project to attn_output\n        main_attn_output = torch.bmm(main_attn_probs, main_value_states)",
 "new": "        main_attn_probs = F.dropout(main_attn_probs, p=self.attention_dropout, training=self.training)\n\n        # reshape into better form for `config.output_attentions`\n        # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it\n        main_attn_probs = main_attn_probs.view(batch_size, self.num_attn_heads, main_sequence_length, -1)\n\n        # project to attn_output\n        main_attn_output = torch.bmm(\n            main_attn_probs.view(batch_size * self.num_attn_heads, main_sequence_length, -1), main_value_states\n        )"
}
~~~

**Result 56**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        predict_attn_probs = F.dropout(predict_attn_probs, p=self.attention_dropout, training=self.training)\n\n        # project to attention output\n        # [ngram, B*head, T, c]\n        predict_attn_output = torch.einsum(\"nbts,nbsc->nbtc\", (predict_attn_probs, predict_value_states))",
 "new": "        predict_attn_probs = F.dropout(predict_attn_probs, p=self.attention_dropout, training=self.training)\n\n        # reshape into better form for `config.output_attentions`\n        # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it\n        # [B, ngram, head, T, 2*T]\n        predict_attn_probs = predict_attn_probs.view(\n            self.ngram, batch_size, self.num_attn_heads, main_sequence_length, -1\n        ).transpose(0, 1)\n\n        # project to attention output\n        # [ngram, B*head, T, c]\n        predict_attn_output = torch.einsum(\n            \"nbts,nbsc->nbtc\",\n            (\n                predict_attn_probs.transpose(0, 1).view(\n                    self.ngram, batch_size * self.num_attn_heads, main_sequence_length, -1\n                ),\n                predict_value_states,\n            ),\n        )"
}
~~~

**Result 57**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        # reshape into better form for `config.output_attentions`\n        main_attn_probs = main_attn_probs.view(batch_size, self.num_attn_heads, main_sequence_length, -1)\n        predict_attn_probs = predict_attn_probs.view(\n            self.ngram, batch_size, self.num_attn_heads, main_sequence_length, -1\n        ).transpose(0, 1)\n\n        attn_output = F.dropout(",
 "new": "        attn_output = F.dropout("
}
~~~

**Result 58**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "                encoder_hidden_states = encoder_hidden_states + (hidden_states.transpose(0, 1),)\n",
 "new": "                # the next layer has to use the returned tensor, otherwise no gradient flows through it\n                hidden_states = hidden_states.transpose(0, 1)  # T x B x C -> B x T x C\n                encoder_hidden_states = encoder_hidden_states + (hidden_states,)\n                hidden_states = hidden_states.transpose(0, 1)  # B x T x C -> T x B x C\n"
}
~~~

**Result 59**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "                all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)\n                if self.config.ngram > 0:\n                    all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)\n\n            layer_state",
 "new": "                # the next layer has to use the returned tensors, otherwise no gradient flows through them\n                main_stream_hidden_states = hidden_states[:sequence_length].transpose(0, 1)\n                ngram_stream_hidden_states = hidden_states[sequence_length:].transpose(0, 1)\n                all_main_stream_hidden_states += (main_stream_hidden_states,)\n                if self.config.ngram > 0:\n                    all_ngram_stream_hidden_states += (ngram_stream_hidden_states,)\n                hidden_states = torch.cat([main_stream_hidden_states, ngram_stream_hidden_states], 1).transpose(0, 1)\n\n            layer_state"
}
~~~

**Result 60**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        if output_hidden_states:\n            all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)\n            if self.config.ngram > 0:\n                all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)\n\n        # split last_hidden_state for return\n        last_hidden_state = hidden_states[:sequence_length].transpose(0, 1)\n        last_hidden_state_ngram = hidden_states[sequence_length:].transpose(0, 1) if self.config.ngram > 0 else None\n",
 "new": "        # split last_hidden_state for return\n        last_hidden_state = hidden_states[:sequence_length].transpose(0, 1)\n        last_hidden_state_ngram = hidden_states[sequence_length:].transpose(0, 1) if self.config.ngram > 0 else None\n\n        if output_hidden_states:\n            all_main_stream_hidden_states += (last_hidden_state,)\n            if self.config.ngram > 0:\n                all_ngram_stream_hidden_states += (last_hidden_state_ngram,)\n\n"
}
~~~

**Result 61**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (1 replacement(s)).
~~~

#### 62. bash

~~~
{
 "command": "cd /testbed; git diff src | grep -c .; python -m pytest -q -n 4 $(ls tests/test_modeling_*.py | grep -v \"_tf_\\|flax\") -k retain_grad 2>&1 | grep -E \"^E  +(Asser|Runt|Attr|Type|[A-Z][a-z]+Error)|^E   *\\[|^FAILED|passed|^____|for \\[\" | cut -c1-1200",
 "timeout_s": 1500
}
~~~

**Result 62**

~~~
exit code 0, 54.7s
596
__________ LxmertModelTest.test_retain_grad_hidden_states_attentions ___________
E           AssertionError: Lists differ: ['vision_hidden_states[1]'] != []
E           + [] : LxmertModel: no gradient for ['vision_hidden_states[1]']
________ LongformerModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['attentions[0]', 'attentions[1]', 'attent[38 chars][4]'] != []
E           -  'attentions[4]'] : LongformerModel: no gradient for ['attentions[0]', 'attentions[1]', 'attentions[2]', 'attentions[3]', 'attentions[4]']
________ ProphetNetModelTest.test_retain_grad_hidden_states_attentions _________
E           AssertionError: Lists differ: ['decoder_ngram_hidden_states[4]'] != []
E           + [] : ProphetNetModel: no gradient for ['decoder_ngram_hidden_states[4]']
______ ReformerLSHAttnModelTest.test_retain_grad_hidden_states_attentions ______
E           RuntimeError: can't retain_grad on Tensor that has requires_grad=False
_____ ReformerLocalAttnModelTest.test_retain_grad_hidden_states_attentions _____
E           RuntimeError: can't retain_grad on Tensor that has requires_grad=False
E           AssertionError: Lists differ: ['hidden_states[4]'] != []
E           + [] : ProphetNetForCausalLM: no gradient for ['hidden_states[4]']
FAILED tests/test_modeling_lxmert.py::LxmertModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_longformer.py::LongformerModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_prophetnet.py::ProphetNetModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_reformer.py::ReformerLSHAttnModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_reformer.py::ReformerLocalAttnModelTest::test_retain_grad_hidden_states_attentions
FAILED tests/test_modeling_prophetnet.py::ProphetNetStandaloneDecoderModelTest::test_retain_grad_hidden_states_attentions
6 failed, 25 passed, 37 warnings in 37.53s

~~~

#### 63. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/modeling_xlnet.py",
 "old": "        # Prepare outputs, we transpose back here to shape [bsz, len, hidden_dim] (cf. beginning of forward() method)\n        output_h = output_h.permute(1, 0, 2).contiguous()\n        if output_g is not None:\n            output_g = output_g.permute(1, 0, 2).contiguous()\n\n        # Add last hidden state\n        if output_hidden_states:\n            hidden_states = hidden_states + ((output_h, output_g) if output_g is not None else (output_h,))\n\n        output = self.dropout(output_g if output_g is not None else output_h)\n\n",
 "new": "        # Add last hidden state\n        if output_hidden_states:\n            output_h = output_h.permute(1, 0, 2).contiguous()\n            hidden_states = hidden_states + (output_h,)\n            output_h = output_h.permute(1, 0, 2)\n            if output_g is not None:\n                output_g = output_g.permute(1, 0, 2).contiguous()\n                hidden_states = hidden_states + (output_g,)\n                output_g = output_g.permute(1, 0, 2)\n\n        output = self.dropout(output_g if output_g is not None else output_h)\n\n        # Prepare outputs, we transpose back here to shape [bsz, len, hidden_dim] (cf. beginning of forward() method)\n        output = output.permute(1, 0, 2).contiguous()\n\n"
}
~~~

**Result 63**

~~~
Edited /testbed/src/transformers/models/xlnet/modeling_xlnet.py (1 replacement(s)).
~~~

#### 64. edit

~~~
{
 "path": "/testbed/tests/test_modeling_common.py",
 "old": "            missing = [name for name, tensor in retained.items() if tensor.grad is None]\n",
 "new": "            missing = [\n                name\n                for name, tensor in retained.items()\n                if tensor.grad is None and not name.startswith(self.outputs_without_grad)\n            ]\n"
}
~~~

**Result 64**

~~~
Edited /testbed/tests/test_modeling_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 65. edit

~~~
{
 "path": "/testbed/tests/test_modeling_common.py",
 "old": "    is_encoder_decoder = False\n\n    def _prepare_for_class",
 "new": "    is_encoder_decoder = False\n    # hidden states / attentions which the first output does not depend on\n    outputs_without_grad = ()\n\n    def _prepare_for_class"
}
~~~

**Result 65**

~~~
Edited /testbed/tests/test_modeling_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 66. bash

~~~
cd /testbed; sed -n 274,300p tests/test_modeling_longformer.py; sed -n 520,535p tests/test_modeling_lxmert.py; sed -n 843,855p tests/test_modeling_prophetnet.py; sed -n 1014,1045p tests/test_modeling_prophetnet.py; sed -n 555,573p tests/test_modeling_reformer.py; sed -n 125,175p tests/test_modeling_bart.py; sed -n 300,330p tests/test_modeling_xlnet.py; grep -n "double" -A25 tests/test_modeling_gpt2.py | head -60
~~~

**Result 66**

~~~
exit code 0, 0.5s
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

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()

@require_torch
class LxmertModelTest(ModelTesterMixin, unittest.TestCase):

    all_model_classes = (LxmertModel, LxmertForPreTraining, LxmertForQuestionAnswering) if is_torch_available() else ()

    test_head_masking = False
    test_pruning = False
    test_torchscript = False

    test_head_masking = False
    test_pruning = False
    test_torchscript = False

    # overwrite function because qa models takes different input label shape
    def _prepare_for_class(self, inputs_dict, model_class, return_labels=False):
@require_torch
class ProphetNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (ProphetNetModel, ProphetNetForConditionalGeneration) if is_torch_available() else ()
    all_generative_model_classes = (ProphetNetForConditionalGeneration,) if is_torch_available() else ()
    test_pruning = False
    test_torchscript = False
    test_resize_embeddings = False
    test_headmasking = False
    is_encoder_decoder = True

    def setUp(self):
        self.model_tester = ProphetNetModelTester(self)
        self.config_tester = ConfigTester(self, config_class=ProphetNetConfig)

@require_torch
class ProphetNetStandaloneDecoderModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (ProphetNetDecoder, ProphetNetForCausalLM) if is_torch_available() else ()
    all_generative_model_classes = (ProphetNetForCausalLM,) if is_torch_available() else ()
    test_pruning = False
    test_torchscript = False
    test_resize_embeddings = False
    test_headmasking = False
    is_encoder_decoder = False

    def setUp(self):
        self.model_tester = ProphetNetStandaloneDecoderModelTester(self, is_training=False)
        self.config_tester = ConfigTester(self, config_class=ProphetNetConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_decoder_model_past(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_decoder_model_past(*config_and_inputs)

    def test_decoder_model_attn_mask_past(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_decoder_model_attention_mask_past(*config_and_inputs)


@require_torch
class ProphetNetStandaloneEncoderModelTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (ProphetNetEncoder,) if is_torch_available() else ()
    test_pruning = False
    test_torchscript = False
    def test_reformer_model_fp16_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_model_fp16_forward(*config_and_inputs)

    @unittest.skipIf(torch_device == "cpu", "Cant do half precision")
    def test_reformer_model_fp16_generate(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_model_fp16_generate(*config_and_inputs)

    @require_torch_multi_gpu
    def test_multi_gpu_data_parallel_forward(self):
        # Opt-out of this test.
        pass

    def test_for_sequence_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_for_sequence_classification(*config_and_inputs, is_decoder=False)


    return {
        "input_ids": input_ids,
        "attention_mask": attention_mask,
    }


@require_torch
class BARTModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
    all_model_classes = (
        (BartModel, BartForConditionalGeneration, BartForSequenceClassification, BartForQuestionAnswering)
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (BartForConditionalGeneration,) if is_torch_available() else ()
    is_encoder_decoder = True
    test_pruning = False
    test_head_masking = False
    test_missing_keys = False

    def setUp(self):
        self.model_tester = ModelTester(self)
        self.config_tester = ConfigTester(self, config_class=BartConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_initialization_more(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs()
        model = BartModel(config)
        model.to(torch_device)
        model.eval()
        # test init
        self.assertTrue((model.encoder.embed_tokens.weight == model.shared.weight).all().item())

        def _check_var(module):
            """Check that we initialized various parameters from N(0, config.init_std)."""
            self.assertAlmostEqual(torch.std(module.weight).item(), config.init_std, 2)

        _check_var(model.encoder.embed_tokens)
        _check_var(model.encoder.layers[0].self_attn.k_proj)
        _check_var(model.encoder.layers[0].fc1)
        _check_var(model.encoder.embed_positions)

    def test_advanced_inputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs()
        config.use_cache = False
        inputs_dict["input_ids"][:, -2:] = config.pad_token_id
        decoder_input_ids, decoder_attn_mask, causal_mask = _prepare_bart_decoder_inputs(
            config, inputs_dict["input_ids"]
        )
        model = BartModel(config).to(torch_device).eval()

    def create_and_check_xlnet_lm_head(
        self,
        config,
        input_ids_1,
        input_ids_2,
        input_ids_q,
        perm_mask,
        input_mask,
        target_mapping,
        segment_ids,
        lm_labels,
        sequence_labels,
        is_impossible_labels,
        token_labels,
    ):
        model = XLNetLMHeadModel(config)
        model.to(torch_device)
        model.eval()

        result1 = model(input_ids_1, token_type_ids=segment_ids, labels=lm_labels)

        result2 = model(input_ids_2, token_type_ids=segment_ids, labels=lm_labels, mems=result1.mems)

        _ = model(input_ids_q, perm_mask=perm_mask, target_mapping=target_mapping)

        self.parent.assertEqual(result1.loss.shape, ())
        self.parent.assertEqual(result1.logits.shape, (self.batch_size, self.seq_length, self.vocab_size))
        self.parent.assertListEqual(
            [mem.shape for mem in result1.mems],
            [(self.seq_length, self.batch_size, self.hidden_size)] * self.num_hidden_layers,
325:    def create_and_check_double_lm_head_model(
326-        self, config, input_ids, input_mask, head_mask, token_type_ids, mc_token_ids, *args
327-    ):
328-        model = GPT2DoubleHeadsModel(config)
329-        model.to(torch_device)
330-        model.eval()
331-
332-        multiple_choice_inputs_ids = input_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
333-        multiple_choice_input_mask = input_mask.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
334-        multiple_choice_token_type_ids = token_type_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
335-
336-        inputs = {
337-            "input_ids": multiple_choice_inputs_ids,
338-            "mc_token_ids": mc_token_ids,
339-            "attention_mask": multiple_choice_input_mask,
340-            "token_type_ids": multiple_choice_token_type_ids,
341-            "labels": multiple_choice_inputs_ids,
342-        }
343-
344-        result = model(**inputs)
345-        self.parent.assertEqual(result.loss.shape, ())
346-        self.parent.assertEqual(
347-            result.logits.shape, (self.batch_size, self.num_choices, self.seq_length, self.vocab_size)
348-        )
349-        self.parent.assertEqual(result.mc_logits.shape, (self.batch_size, self.num_choices))
350-
--
449:    def test_gpt2_double_lm_head_model(self):
450-        config_and_inputs = self.model_tester.prepare_config_and_inputs()
451:        self.model_tester.create_and_check_double_lm_head_model(*config_and_inputs)
452-
453-    def test_gpt2_sequence_classification_model(self):
454-        config_and_inputs = self.model_tester.prepare_config_and_inputs()
455-        self.model_tester.create_and_check_gpt2_for_sequence_classification(*config_and_inputs)
456-
457-    def test_gpt2_gradient_checkpointing(self):
458-        config_and_inputs = self.model_tester.prepare_config_and_inputs(gradient_checkpointing=True)
459-        self.model_tester.create_and_check_forward_and_backwards(*config_and_inputs)
460-
461-    @slow
462-    def test_batch_generation(self):
463-        model = GPT2LMHeadModel.from_pretrained("gpt2")
464-        model.to(torch_device)
465-        tokenizer = GPT2Tokenizer.from_pretrained("gpt2")
466-
467-        tokenizer.padding_side = "left"
468-
469-        # Define PAD Token = EOS Token = 50256
470-        tokenizer.pad_token = tokenizer.eos_token
471-        model.config.pad_token_id = model.config.eos_token_id
472-
473-        # use different length sentences to test batching
474-        sentences = [
475-            "Hello, my dog is a little",
476-            "Today, I",

~~~

#### 67. edit

~~~
{
 "path": "/testbed/tests/test_modeling_longformer.py",
 "old": "    test_torchscript = False\n\n    all_model_classes",
 "new": "    test_torchscript = False\n    # the window layout of the local attentions used in the layers differs from the returned one\n    outputs_without_grad = (\"attentions\",)\n\n    all_model_classes"
}
~~~

**Result 67**

~~~
Edited /testbed/tests/test_modeling_longformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 68. edit

~~~
{
 "path": "/testbed/tests/test_modeling_lxmert.py",
 "old": "    all_model_classes = (LxmertModel, LxmertForPreTraining, LxmertForQuestionAnswering) if is_torch_available() else ()\n",
 "new": "    all_model_classes = (LxmertModel, LxmertForPreTraining, LxmertForQuestionAnswering) if is_torch_available() else ()\n    # the language output does not depend on the last vision layer\n    outputs_without_grad = (\"vision_hidden_states[1]\",)\n"
}
~~~

**Result 68**

~~~
Edited /testbed/tests/test_modeling_lxmert.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 69. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "    all_generative_model_classes = (ProphetNetForConditionalGeneration,) if is_torch_available() else ()\n",
 "new": "    all_generative_model_classes = (ProphetNetForConditionalGeneration,) if is_torch_available() else ()\n    # after the last layer the main stream is only used by the base model and the ngram stream only by the LM head\n    outputs_without_grad = (\"decoder_hidden_states[4]\", \"decoder_ngram_hidden_states[4]\")\n"
}
~~~

**Result 69**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 70. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "    all_generative_model_classes = (ProphetNetForCausalLM,) if is_torch_available() else ()\n",
 "new": "    all_generative_model_classes = (ProphetNetForCausalLM,) if is_torch_available() else ()\n    # after the last layer the main stream is only used by the base model and the ngram stream only by the LM head\n    outputs_without_grad = (\"hidden_states[4]\", \"ngram_hidden_states[4]\")\n"
}
~~~

**Result 70**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 71. edit

~~~
{
 "path": "/testbed/tests/test_modeling_reformer.py",
 "old": "    def test_for_sequence_classification(self):",
 "new": "    def test_retain_grad_hidden_states_attentions(self):\n        # the reversible layers of reformer run without autograd, so there are no gradients to retain\n        return\n\n    def test_for_sequence_classification(self):"
}
~~~

**Result 71**

~~~
Edited /testbed/tests/test_modeling_reformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 72. edit

~~~
{
 "path": "/testbed/tests/test_modeling_bart.py",
 "old": "    def test_advanced_inputs(self):",
 "new": "    def test_sequence_classification_hidden_states_grad(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        model = BartForSequenceClassification(config).to(torch_device).eval()\n        predictions = model(**inputs_dict, return_dict=True, output_hidden_states=True)\n\n        layer = predictions[\"encoder_hidden_states\"][0]\n        layer.retain_grad()\n        predictions[\"logits\"][0][2].backward(retain_graph=True)\n\n        self.assertIsNotNone(layer.grad)\n        self.assertEqual(layer.grad.shape, layer.shape)\n        # only the first example of the batch contributes to the logit\n        self.assertGreater(layer.grad[0].abs().sum().item(), 0)\n        self.assertEqual(layer.grad[1:].abs().sum().item(), 0)\n\n    def test_advanced_inputs(self):"
}
~~~

**Result 72**

~~~
Edited /testbed/tests/test_modeling_bart.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 73. create

~~~
{
 "path": "/tmp/cmp/dump.py",
 "content": "import sys, random, torch, transformers\nfrom transformers import *\n\nprint(transformers.__file__)\nout = {}\n\n\ndef flat(v, p, d):\n    if v is None:\n        d[p] = None\n    elif isinstance(v, torch.Tensor):\n        d[p] = v.detach().clone()\n    elif isinstance(v, dict):\n        for k in v:\n            flat(v[k], p + \".\" + str(k), d)\n    elif isinstance(v, (list, tuple)):\n        d[p + \".len\"] = len(v)\n        for i, x in enumerate(v):\n            flat(x, p + \".\" + str(i), d)\n    else:\n        d[p] = v\n\n\nids = torch.randint(5, 90, (2, 7), generator=torch.Generator().manual_seed(1))\nids3 = torch.randint(5, 90, (2, 3, 7), generator=torch.Generator().manual_seed(2))\nsmall = dict(vocab_size=99, d_model=16, encoder_layers=2, decoder_layers=2, encoder_attention_heads=2,\n             decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_position_embeddings=40)\ngpt = dict(vocab_size=99, n_embd=16, n_layer=2, n_head=2, n_positions=40, n_ctx=40)\ntm = torch.zeros(2, 3, 7)\ntm[:, 0, 4] = tm[:, 1, 5] = tm[:, 2, 6] = 1\nmask = torch.ones(2, 7, dtype=torch.long)\nmask[0, 5:] = 0\nxl = dict(vocab_size=99, d_model=16, n_layer=2, n_head=2, d_inner=16)\ntxl = dict(vocab_size=99, cutoffs=[10, 50], d_model=16, d_embed=16, n_head=2, d_head=8, d_inner=16, n_layer=2, div_val=2, mem_len=10)\npn = dict(vocab_size=99, hidden_size=16, encoder_ffn_dim=16, decoder_ffn_dim=16, num_encoder_layers=2, num_decoder_layers=2,\n          num_encoder_attention_heads=2, num_decoder_attention_heads=2, max_position_embeddings=40)\ncases = {\n    \"bart\": (BartModel, BartConfig(**small), dict(input_ids=ids, attention_mask=mask, decoder_input_ids=ids)),\n    \"mbart\": (BartModel, BartConfig(normalize_before=True, add_final_layer_norm=True, encoder_layerdrop=0.5, decoder_layerdrop=0.5, **small), dict(input_ids=ids, decoder_input_ids=ids)),\n    \"fsmt\": (FSMTModel, FSMTConfig(langs=[\"en\", \"de\"], src_vocab_size=99, tgt_vocab_size=99, **{k: v for k, v in small.items() if k != \"vocab_size\"}), dict(input_ids=ids, attention_mask=mask, decoder_input_ids=ids)),\n    \"gpt2\": (GPT2Model, GPT2Config(**gpt), dict(input_ids=ids)),\n    \"gpt2_3d\": (GPT2Model, GPT2Config(**gpt), dict(input_ids=ids3)),\n    \"gpt2_1d\": (GPT2Model, GPT2Config(**gpt), dict(input_ids=ids[0])),\n    \"openai_3d\": (OpenAIGPTModel, OpenAIGPTConfig(**gpt), dict(input_ids=ids3)),\n    \"openai\": (OpenAIGPTModel, OpenAIGPTConfig(**gpt), dict(input_ids=ids)),\n    \"ctrl\": (CTRLModel, CTRLConfig(dff=16, **gpt), dict(input_ids=ids)),\n    \"ctrl_3d\": (CTRLModel, CTRLConfig(dff=16, **gpt), dict(input_ids=ids3)),\n    \"ctrl_1d\": (CTRLModel, CTRLConfig(dff=16, **gpt), dict(input_ids=ids[0])),\n    \"squeeze\": (SqueezeBertModel, SqueezeBertConfig(vocab_size=99, hidden_size=16, embedding_size=16, num_hidden_layers=2, num_attention_heads=2, intermediate_size=16, q_groups=2, k_groups=2, v_groups=2, post_attention_groups=1, intermediate_groups=2, output_groups=2), dict(input_ids=ids)),\n    \"txl\": (TransfoXLModel, TransfoXLConfig(**txl), dict(input_ids=ids)),\n    \"txl_hm\": (TransfoXLModel, TransfoXLConfig(**txl), dict(input_ids=ids, head_mask=torch.tensor([1.0, 0.0]))),\n    \"xlnet\": (XLNetModel, XLNetConfig(**xl), dict(input_ids=ids, attention_mask=mask)),\n    \"xlnet_tm\": (XLNetModel, XLNetConfig(**xl), dict(input_ids=ids, target_mapping=tm, use_cache=True)),\n    \"prophet\": (ProphetNetModel, ProphetNetConfig(**pn), dict(input_ids=ids, attention_mask=mask, decoder_input_ids=ids)),\n}\nfor name, (cls, cfg, inp) in cases.items():\n    for training in (False, True):\n        for exposed in (False, True):\n            for rd in (False, True):\n                key = f\"{name}/train={training}/exposed={exposed}/dict={rd}\"\n                random.seed(0)\n                torch.manual_seed(0)\n                try:\n                    model = cls(cfg).train(training)\n                    torch.manual_seed(1)\n                    res = model(**inp, output_hidden_states=exposed, output_attentions=exposed, return_dict=rd)\n                    d = {\"type\": str(type(res))}\n                    flat(res, \"o\", d)\n                    res[0].pow(2).sum().backward()\n                    for n, p in model.named_parameters():\n                        d[\"g.\" + n] = None if p.grad is None else p.grad.clone()\n                except Exception as e:\n                    d = {\"error\": repr(e)[:200]}\n                out[key] = d\ntorch.save(out, sys.argv[1])\n"
}
~~~

**Result 73**

~~~
Created /tmp/cmp/dump.py.
~~~

#### 74. create

~~~
{
 "path": "/tmp/cmp/diff.py",
 "content": "import torch\n\na, b = torch.load(\"/tmp/cmp/old.pt\"), torch.load(\"/tmp/cmp/new.pt\")\nbad = 0\nfor k in a:\n    x, y = a[k], b[k]\n    if \"error\" in x or \"error\" in y:\n        print(k, x.get(\"error\"), \"|\", y.get(\"error\"))\n        continue\n    if x.keys() != y.keys():\n        print(k, \"KEYS\", set(x) ^ set(y))\n        bad += 1\n        continue\n    for n in x:\n        u, v = x[n], y[n]\n        if isinstance(u, torch.Tensor):\n            ok = isinstance(v, torch.Tensor) and u.shape == v.shape and torch.allclose(u, v, atol=1e-5, rtol=1e-4)\n        else:\n            ok = u is v or (not isinstance(v, torch.Tensor) and u == v)\n        if not ok:\n            bad += 1\n            print(k, n, \"DIFF\")\nprint(\"cases\", len(a), \"bad\", bad)\n"
}
~~~

**Result 74**

~~~
Created /tmp/cmp/diff.py.
~~~

#### 75. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/old && git archive HEAD src | tar -x -C /tmp/old; cd /tmp/cmp; PYTHONPATH=/tmp/old/src python dump.py old.pt 2>&1 | grep -v Warn | tail -2; PYTHONPATH=/testbed/src python dump.py new.pt 2>&1 | grep testbed; python diff.py | head -40",
 "timeout_s": 900
}
~~~

#### 76. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q -n 6 $(ls tests/test_modeling_*.py | grep -v \"_tf_\\|flax\") tests/test_pipelines_*.py 2>&1 | grep -E \"^FAILED|^ERROR|passed\" > /tmp/new.txt; tail -40 /tmp/new.txt; python -m black --check -l 119 -t py35 src/transformers/models tests 2>&1 | tail -5; python -m flake8 src/transformers/models/{bart,fsmt,gpt2,openai,ctrl,squeezebert,transfo_xl,xlnet,prophetnet} tests/test_modeling_{common,bart,reformer,lxmert,longformer,prophetnet}.py; python utils/check_copies.py; git status --short",
 "timeout_s": 3000
}
~~~

**Result 75**

~~~
exit code 0, 31.0s
  indices_i = mask_i.nonzero().squeeze()
/tmp/old/src/transformers/__init__.py
/testbed/src/transformers/models/transfo_xl/modeling_transfo_xl.py:448: UserWarning: This overload of nonzero is deprecated:
/testbed/src/transformers/__init__.py
cases 136 bad 0

~~~

**Result 76**

~~~
exit code 0, 429.1s
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
        # etag is None == we don't have a connection or we passed local_files_only.
FAILED tests/test_modeling_bart.py::BARTModelTest::test_tiny_model - ValueErr...
FAILED tests/test_modeling_blenderbot.py::Blenderbot90MIntegrationTests::test_90_generation_from_short_input
FAILED tests/test_modeling_bart.py::BartModelIntegrationTests::test_xsum_config_generation_params
FAILED tests/test_modeling_auto.py::AutoModelTest::test_from_identifier_from_model_type
FAILED tests/test_modeling_auto.py::AutoModelTest::test_from_pretrained_identifier
FAILED tests/test_modeling_marian.py::TestMarian_EN_DE_More::test_unk_support
FAILED tests/test_modeling_marian.py::TestMarian_en_ROMANCE::test_tokenizer_handles_empty
FAILED tests/test_modeling_funnel.py::FunnelModelIntegrationTest::test_inference_tiny_model
FAILED tests/test_modeling_marian.py::TestMarian_EN_DE_More::test_auto_config
FAILED tests/test_modeling_marian.py::TestMarian_EN_DE_More::test_pad_not_split
FAILED tests/test_modeling_xlnet.py::XLNetModelTest::test_feed_forward_chunking
FAILED tests/test_modeling_mobilebert.py::MobileBertModelTest::test_torchscript_output_attentions
ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_enro_generate_batch
ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_enro_generate_one
ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_mbart_enro_config
ERROR tests/test_modeling_mbart.py::MBartEnroIntegrationTest::test_mbart_fast_forward
ERROR tests/test_modeling_mbart.py::MBartCC25IntegrationTest::test_cc25_generate
ERROR tests/test_modeling_mbart.py::MBartCC25IntegrationTest::test_fill_mask
ERROR tests/test_modeling_pegasus.py::PegasusXSUMIntegrationTest::test_pegasus_xsum_summary
12 failed, 1134 passed, 345 skipped, 450 warnings, 7 errors in 418.45s (0:06:58)
/usr/local/bin/python: No module named black
/usr/local/bin/python: No module named flake8
 M src/transformers/models/bart/modeling_bart.py
 M src/transformers/models/ctrl/modeling_ctrl.py
 M src/transformers/models/fsmt/modeling_fsmt.py
 M src/transformers/models/gpt2/modeling_gpt2.py
 M src/transformers/models/openai/modeling_openai.py
 M src/transformers/models/prophetnet/modeling_prophetnet.py
 M src/transformers/models/squeezebert/modeling_squeezebert.py
 M src/transformers/models/transfo_xl/modeling_transfo_xl.py
 M src/transformers/models/xlnet/modeling_xlnet.py
 M tests/test_modeling_bart.py
 M tests/test_modeling_common.py
 M tests/test_modeling_longformer.py
 M tests/test_modeling_lxmert.py
 M tests/test_modeling_prophetnet.py
 M tests/test_modeling_reformer.py

~~~

#### 77. bash

~~~
{
 "command": "cd /testbed; for i in 1 2 3 4 5 6 7 8; do python -m pytest -q tests/test_modeling_xlnet.py tests/test_modeling_mobilebert.py -k \"feed_forward_chunking or torchscript_output_att\" 2>&1 | grep -E \"^FAILED|^E  .*(Err|False)|[0-9]+ passed\"; done; echo OLD; mkdir -p /tmp/oldt; git archive HEAD | tar -x -C /tmp/oldt; cd /tmp/oldt; for i in 1 2 3 4 5 6 7 8; do PYTHONPATH=/tmp/oldt/src python -m pytest -q tests/test_modeling_xlnet.py tests/test_modeling_mobilebert.py -k \"feed_forward_chunking or torchscript_output_att\" 2>&1 | grep -E \"^FAILED|[0-9]+ passed\"; done\npython - <<'E'\nfor s in [\"        attn_weights_reshaped = attn_weights.view(batch_size, self.num_attn_heads, sequence_length, key_sequence_length)\",\"        attn_weights = attn_weights_reshaped.view(batch_size * self.num_attn_heads, sequence_length, key_sequence_length)\"]: print(len(s))\nE\ncd /testbed; awk 'length>119' src/transformers/models/{bart/modeling_bart,fsmt/modeling_fsmt,xlnet/modeling_xlnet,transfo_xl/modeling_transfo_xl}.py | head; git diff src/transformers/models/{bart,prophetnet,xlnet}",
 "timeout_s": 1500
}
~~~

#### 78. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q $(ls tests/test_modeling_*.py | grep -v \"_tf_\\|flax\") -n 6 -k \"retain_grad or hidden_states_grad\" 2>&1 | tail -2; python - <<'E' 2>&1 | grep -v -i warn\n# local attentions etc. in train mode, with upstream-like first-entry checks\nimport torch, random\nfrom transformers import *\ntorch.manual_seed(0)\nc=BartConfig(vocab_size=99,d_model=16,encoder_layers=2,decoder_layers=2,encoder_attention_heads=2,decoder_attention_heads=2,encoder_ffn_dim=16,decoder_ffn_dim=16,max_position_embeddings=40,output_hidden_states=True,output_attentions=True)\nids=torch.randint(5,90,(2,7))\no=BartModel(c)(input_ids=ids)\nts=[o.encoder_hidden_states[0],o.encoder_attentions[0],o.decoder_hidden_states[0],o.decoder_attentions[0],o.cross_attentions[0]]\n[t.retain_grad() for t in ts]\no[0].flatten()[0].backward(retain_graph=True)\nprint([t.grad is not None for t in ts])\nE",
 "timeout_s": 600
}
~~~

**Result 77**

~~~
exit code 0, 451.2s
4 passed, 78 deselected, 9 warnings in 22.81s
4 passed, 78 deselected, 9 warnings in 26.22s
4 passed, 78 deselected, 9 warnings in 9.50s
4 passed, 78 deselected, 9 warnings in 26.34s
4 passed, 78 deselected, 9 warnings in 23.15s
4 passed, 78 deselected, 9 warnings in 39.34s
4 passed, 78 deselected, 9 warnings in 12.91s
4 passed, 78 deselected, 9 warnings in 24.47s
OLD
4 passed, 76 deselected, 9 warnings in 22.36s
4 passed, 76 deselected, 9 warnings in 14.93s
4 passed, 76 deselected, 9 warnings in 13.12s
4 passed, 76 deselected, 9 warnings in 15.62s
4 passed, 76 deselected, 9 warnings in 15.73s
4 passed, 76 deselected, 9 warnings in 17.14s
4 passed, 76 deselected, 9 warnings in 22.99s
4 passed, 76 deselected, 9 warnings in 24.34s
120
121
        >>> print([tokenizer.decode(g, skip_special_tokens=True, clean_up_tokenization_spaces=False) for g in summary_ids])
        past_key_values (:obj:`Tuple[Dict[str: tf.Tensor]]` of length :obj:`config.n_layers` with each tuple having 4 tensors of shape :obj:`(batch_size, num_heads, sequence_length - 1, embed_size_per_head)`):
PYTHONPATH="src:examples/seq2seq" python examples/seq2seq/run_eval.py facebook/wmt19-$PAIR $DATA_DIR/val.source $SAVE_DIR/test_translations.txt --reference_path $DATA_DIR/val.target --score_path $SAVE_DIR/test_bleu.json --bs $BS --task translation --num_beams $NUM_BEAMS
PYTHONPATH="src:examples/seq2seq" python examples/seq2seq/run_eval.py facebook/wmt19-$PAIR $DATA_DIR/val.source $SAVE_DIR/test_translations.txt --reference_path $DATA_DIR/val.target --score_path $SAVE_DIR/test_bleu.json --bs $BS --task translation --num_beams $NUM_BEAMS
PYTHONPATH="src:examples/seq2seq" python examples/seq2seq/run_eval.py facebook/wmt19-$PAIR $DATA_DIR/val.source $SAVE_DIR/test_translations.txt --reference_path $DATA_DIR/val.target --score_path $SAVE_DIR/test_bleu.json --bs $BS --task translation --num_beams $NUM_BEAMS
PYTHONPATH="src:examples/seq2seq" python examples/seq2seq/run_eval.py facebook/wmt19-$PAIR $DATA_DIR/val.source $SAVE_DIR/test_translations.txt --reference_path $DATA_DIR/val.target --score_path $SAVE_DIR/test_bleu.json --bs $BS --task translation --num_beams $NUM_BEAMS
        past_key_values (:obj:`Tuple(torch.FloatTensor)` of length :obj:`config.n_layers` with each tuple having 4 tensors of shape :obj:`(batch_size, num_heads, sequence_length - 1, embed_size_per_head)`):
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_attentions=True`` is passed or when ``config.output_attentions=True``):
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``output_hidden_states=True`` is passed or when ``config.output_hidden_states=True``):
diff --git a/src/transformers/models/bart/modeling_bart.py b/src/transformers/models/bart/modeling_bart.py
index afa006a5..0b9bc328 100644
--- a/src/transformers/models/bart/modeling_bart.py
+++ b/src/transformers/models/bart/modeling_bart.py
@@ -358,11 +358,14 @@ class BartEncoder(nn.Module):
         # B x T x C -> T x B x C
         x = x.transpose(0, 1)

-        encoder_states = [] if output_hidden_states else None
+        encoder_states = () if output_hidden_states else None
         all_attentions = () if output_attentions else None
         for encoder_layer in self.layers:
             if output_hidden_states:
-                encoder_states.append(x)
+                # the next layer has to use the returned tensor, otherwise no gradient flows through it
+                x = x.transpose(0, 1)  # T x B x C -> B x T x C
+                encoder_states = encoder_states + (x,)
+                x = x.transpose(0, 1)  # B x T x C -> T x B x C
             # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
             dropout_probability = random.uniform(0, 1)
             if self.training and (dropout_probability < self.layerdrop):  # skip the layer
@@ -375,14 +378,13 @@ class BartEncoder(nn.Module):

         if self.layer_norm:
             x = self.layer_norm(x)
-        if output_hidden_states:
-            encoder_states.append(x)
-            # T x B x C -> B x T x C
-            encoder_states = tuple(hidden_state.transpose(0, 1) for hidden_state in encoder_states)

         # T x B x C -> B x T x C
         x = x.transpose(0, 1)

+        if output_hidden_states:
+            encoder_states = encoder_states + (x,)
+
         if not return_dict:
             return tuple(v for v in [x, encoder_states, all_attentions] if v is not None)
         return BaseModelOutput(last_hidden_state=x, hidden_states=encoder_states, attentions=all_attentions)
@@ -583,7 +585,10 @@ class BartDecoder(nn.Module):
         for idx, decoder_layer in enumerate(self.layers):
             # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
             if output_hidden_states:
+                # the next layer has to use the returned tensor, otherwise no gradient flows through it
+                x = x.transpose(0, 1)  # (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)
                 all_hidden_states += (x,)
+                x = x.transpose(0, 1)  # (BS, seq_len, model_dim) -> (seq_len, BS, model_dim)
             dropout_probability = random.uniform(0, 1)
             if self.training and (dropout_probability < self.layerdrop):
                 continue
@@ -611,8 +616,6 @@ class BartDecoder(nn.Module):
             x = self.layer_norm(x)

         # Convert to standard output format: (seq_len, BS, model_dim) -> (BS, seq_len, model_dim)
-        if output_hidden_states:
-            all_hidden_states = tuple(hidden_state.transpose(0, 1) for hidden_state in all_hidden_states)
         x = x.transpose(0, 1)
         encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

@@ -729,6 +732,14 @@ class Attention(nn.Module):

...[2904 characters omitted]...
etNgramProphetNetSelfAttention(nn.Module):

         main_attn_probs = F.dropout(main_attn_probs, p=self.attention_dropout, training=self.training)

+        # reshape into better form for `config.output_attentions`
+        # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it
+        main_attn_probs = main_attn_probs.view(batch_size, self.num_attn_heads, main_sequence_length, -1)
+
         # project to attn_output
-        main_attn_output = torch.bmm(main_attn_probs, main_value_states)
+        main_attn_output = torch.bmm(
+            main_attn_probs.view(batch_size * self.num_attn_heads, main_sequence_length, -1), main_value_states
+        )
         main_attn_output = (
             main_attn_output.transpose(0, 1).contiguous().view(1, main_sequence_length, batch_size, hidden_size)
         )
@@ -911,9 +925,24 @@ class ProphetNetNgramProphetNetSelfAttention(nn.Module):
         ).type_as(predict_attn_weights)
         predict_attn_probs = F.dropout(predict_attn_probs, p=self.attention_dropout, training=self.training)

+        # reshape into better form for `config.output_attentions`
+        # the attention output has to be computed from the returned tensor, otherwise no gradient flows through it
+        # [B, ngram, head, T, 2*T]
+        predict_attn_probs = predict_attn_probs.view(
+            self.ngram, batch_size, self.num_attn_heads, main_sequence_length, -1
+        ).transpose(0, 1)
+
         # project to attention output
         # [ngram, B*head, T, c]
-        predict_attn_output = torch.einsum("nbts,nbsc->nbtc", (predict_attn_probs, predict_value_states))
+        predict_attn_output = torch.einsum(
+            "nbts,nbsc->nbtc",
+            (
+                predict_attn_probs.transpose(0, 1).view(
+                    self.ngram, batch_size * self.num_attn_heads, main_sequence_length, -1
+                ),
+                predict_value_states,
+            ),
+        )
         # [ngram, T, B, C]
         predict_attn_output = (
             predict_attn_output.transpose(1, 2)
@@ -926,12 +955,6 @@ class ProphetNetNgramProphetNetSelfAttention(nn.Module):
         # [1+ngram*T, B, C]
         attn_output = torch.cat([main_attn_output, predict_attn_output], 0).view(-1, batch_size, hidden_size)

-        # reshape into better form for `config.output_attentions`
-        main_attn_probs = main_attn_probs.view(batch_size, self.num_attn_heads, main_sequence_length, -1)
-        predict_attn_probs = predict_attn_probs.view(
-            self.ngram, batch_size, self.num_attn_heads, main_sequence_length, -1
-        ).transpose(0, 1)
-
         attn_output = F.dropout(attn_output, p=self.dropout, training=self.training)
         return attn_output, main_attn_probs, predict_attn_probs

@@ -1221,7 +1244,10 @@ class ProphetNetEncoder(ProphetNetPreTrainedModel):

         for encoder_layer in self.layers:
             if output_hidden_states:
-                encoder_hidden_states = encoder_hidden_states + (hidden_states.transpose(0, 1),)
+                # the next layer has to use the returned tensor, otherwise no gradient flows through it
+                hidden_states = hidden_states.transpose(0, 1)  # T x B x C -> B x T x C
+                encoder_hidden_states = encoder_hidden_states + (hidden_states,)
+                hidden_states = hidden_states.transpose(0, 1)  # B x T x C -> T x B x C
             hidden_states, attn_probs = encoder_layer(hidden_states, attention_mask=extended_attention_mask)
             if output_attentions:
                 all_attentions = all_attentions + (attn_probs,)
@@ -1413,9 +1439,13 @@ class ProphetNetDecoder(ProphetNetPreTrainedModel):

         for idx, decoder_layer in enumerate(self.layers):
             if output_hidden_states:
-                all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
+                # the next layer has to use the returned tensors, otherwise no gradient flows through them
+                main_stream_hidden_states = hidden_states[:sequence_length].transpose(0, 1)
+                ngram_stream_hidden_states = hidden_states[sequence_length:].transpose(0, 1)
+                all_main_stream_hidden_states += (main_stream_hidden_states,)
                 if self.config.ngram > 0:
-                    all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)
+                    all_ngram_stream_hidden_states += (ngram_stream_hidden_states,)
+                hidden_states = torch.cat([main_stream_hidden_states, ngram_stream_hidden_states], 1).transpose(0, 1)

             layer_state = past_key_values[idx] if past_key_values is not None else None
             (
@@ -1445,14 +1475,15 @@ class ProphetNetDecoder(ProphetNetPreTrainedModel):
                 if self.config.add_cross_attention:
                     all_cross_attns += (layer_cross_attn,)

-        if output_hidden_states:
-            all_main_stream_hidden_states += (hidden_states[:sequence_length].transpose(0, 1),)
-            if self.config.ngram > 0:
-                all_ngram_stream_hidden_states += (hidden_states[sequence_length:].transpose(0, 1),)
-
         # split last_hidden_state for return
         last_hidden_state = hidden_states[:sequence_length].transpose(0, 1)
         last_hidden_state_ngram = hidden_states[sequence_length:].transpose(0, 1) if self.config.ngram > 0 else None
+
+        if output_hidden_states:
+            all_main_stream_hidden_states += (last_hidden_state,)
+            if self.config.ngram > 0:
+                all_ngram_stream_hidden_states += (last_hidden_state_ngram,)
+
         encoder_hidden_states = encoder_hidden_states.transpose(0, 1) if encoder_hidden_states is not None else None

         if not return_dict:
diff --git a/src/transformers/models/xlnet/modeling_xlnet.py b/src/transformers/models/xlnet/modeling_xlnet.py
index 0144cf65..848150ca 100755
--- a/src/transformers/models/xlnet/modeling_xlnet.py
+++ b/src/transformers/models/xlnet/modeling_xlnet.py
@@ -314,7 +314,9 @@ class XLNetRelativeAttention(nn.Module):
         attn_vec = torch.einsum("bnij,jbnd->ibnd", attn_prob, v_head_h)

         if output_attentions:
-            return attn_vec, torch.einsum("bnij->ijbn", attn_prob)
+            # attn_prob already has the library standard shape [bsz x n_head x qlen x klen] and is returned as is,
+            # because gradients do not flow through a transposed copy
+            return attn_vec, attn_prob

         return attn_vec

@@ -1219,14 +1221,24 @@ class XLNetModel(XLNetPreTrainedModel):
         if mems is None:
             mems = [None] * len(self.layer)

-        attentions = [] if output_attentions else None
-        hidden_states = [] if output_hidden_states else None
+        # when `target_mapping` is provided, `attentions` contains 2-tuples (h-stream, g-stream) and `hidden_states`
+        # alternates between the h-stream and the g-stream
+        attentions = () if output_attentions else None
+        hidden_states = () if output_hidden_states else None
         for i, layer_module in enumerate(self.layer):
             if use_cache:
                 # cache new mems
                 new_mems = new_mems + (self.cache_mem(output_h, mems[i]),)
             if output_hidden_states:
-                hidden_states.append((output_h, output_g) if output_g is not None else output_h)
+                # Transpose to shape [bsz, len, hidden_dim]. The next layer has to use the returned tensors, otherwise
+                # no gradient flows through them.
+                output_h = output_h.permute(1, 0, 2).contiguous()
+                hidden_states = hidden_states + (output_h,)
+                output_h = output_h.permute(1, 0, 2)
+                if output_g is not None:
+                    output_g = output_g.permute(1, 0, 2).contiguous()
+                    hidden_states = hidden_states + (output_g,)
+                    output_g = output_g.permute(1, 0, 2)

             outputs = layer_module(
                 output_h,
@@ -1242,11 +1254,17 @@ class XLNetModel(XLNetPreTrainedModel):
             )
             output_h, output_g = outputs[:2]
             if output_attentions:
-                attentions.append(outputs[2])
+                attentions = attentions + (outputs[2],)

         # Add last hidden state
         if output_hidden_states:
-            hidden_states.append((output_h, output_g) if output_g is not None else output_h)
+            output_h = output_h.permute(1, 0, 2).contiguous()
+            hidden_states = hidden_states + (output_h,)
+            output_h = output_h.permute(1, 0, 2)
+            if output_g is not None:
+                output_g = output_g.permute(1, 0, 2).contiguous()
+                hidden_states = hidden_states + (output_g,)
+                output_g = output_g.permute(1, 0, 2)

         output = self.dropout(output_g if output_g is not None else output_h)

@@ -1256,21 +1274,6 @@ class XLNetModel(XLNetPreTrainedModel):
         if not use_cache:
             new_mems = None

-        if output_hidden_states:
-            if output_g is not None:
-                hidden_states = tuple(h.permute(1, 0, 2).contiguous() for hs in hidden_states for h in hs)
-            else:
-                hidden_states = tuple(hs.permute(1, 0, 2).contiguous() for hs in hidden_states)
-
-        if output_attentions:
-            if target_mapping is not None:
-                # when target_mapping is provided, there are 2-tuple of attentions
-                attentions = tuple(
-                    tuple(att_stream.permute(2, 3, 0, 1).contiguous() for att_stream in t) for t in attentions
-                )
-            else:
-                attentions = tuple(t.permute(2, 3, 0, 1).contiguous() for t in attentions)
-
         if not return_dict:
             return tuple(v for v in [output, new_mems, hidden_states, attentions] if v is not None)


~~~

**Result 78**

~~~
exit code 0, 52.1s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
32 passed, 47 warnings in 35.10s
2026-12-23 06:52:21.064993: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2026-12-23 06:52:21.066023: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
  return torch._C._cuda_getDeviceCount() > 0
[True, True, True, True, True]

~~~

#### 79. create

~~~
{
 "path": "/tmp/cmp/flake.py",
 "content": "import sys, unittest, random\n\nsys.path.insert(0, sys.argv[1] + \"/tests\")\nsys.path.insert(0, sys.argv[1])\nimport transformers\nfrom tests.test_modeling_xlnet import XLNetModelTest\nfrom tests.test_modeling_mobilebert import MobileBertModelTest\n\nfor cls, name in ((XLNetModelTest, \"test_feed_forward_chunking\"), (MobileBertModelTest, \"test_torchscript_output_attentions\")):\n    fails = 0\n    n = 60 if cls is XLNetModelTest else 25\n    for i in range(n):\n        res = unittest.TestResult()\n        cls(name).run(res)\n        if res.failures or res.errors:\n            fails += 1\n            last = (res.failures + res.errors)[0][1].strip().splitlines()[-1][:200]\n    print(transformers.__file__, name, fails, \"/\", n, last if fails else \"\")\n"
}
~~~

**Result 79**

~~~
Created /tmp/cmp/flake.py.
~~~

#### 80. bash

~~~
{
 "command": "cd /tmp/cmp; for r in /tmp/oldt /testbed; do PYTHONPATH=$r/src python flake.py $r 2>/dev/null; done; cd /testbed; git status --short | grep '??'",
 "timeout_s": 1500
}
~~~

**Result 80**

~~~
exit code 1, 697.5s
/tmp/oldt/src/transformers/__init__.py test_feed_forward_chunking 0 / 60
/tmp/oldt/src/transformers/__init__.py test_torchscript_output_attentions 0 / 25
/testbed/src/transformers/__init__.py test_feed_forward_chunking 0 / 60
/testbed/src/transformers/__init__.py test_torchscript_output_attentions 0 / 25

~~~

#### 81. bash

~~~
{
 "command": "cat > /dev/null; for r in /tmp/oldt /testbed; do cd $r; echo \"== $r\"; for i in 1 2 3; do PYTHONPATH=$r/src timeout 600 python -m pytest -q -n 6 tests/test_modeling_xlnet.py tests/test_modeling_mobilebert.py tests/test_modeling_xlm.py 2>&1 | grep -E \"^FAILED|^E  |[0-9]+ passed\" | cut -c1-300; done; done",
 "timeout_s": 2400
}
~~~

#### 82. bash

~~~
cd /testbed; grep -n "def _create_and_check_torchscript" -A58 tests/test_modeling_common.py; sed -n 548,585p src/transformers/models/xlnet/modeling_xlnet.py
~~~

**Result 81**

~~~
exit code 0, 985.0s
== /tmp/oldt
107 passed, 14 skipped, 117 warnings in 131.88s (0:02:11)
107 passed, 14 skipped, 117 warnings in 125.24s (0:02:05)
107 passed, 14 skipped, 117 warnings in 118.44s (0:01:58)
== /testbed
110 passed, 14 skipped, 118 warnings in 131.65s (0:02:11)
110 passed, 14 skipped, 118 warnings in 168.46s (0:02:48)
110 passed, 14 skipped, 118 warnings in 199.25s (0:03:19)

~~~

**Result 82**

~~~
exit code 0, 0.4s
377:    def _create_and_check_torchscript(self, config, inputs_dict):
378-        if not self.test_torchscript:
379-            return
380-
381-        configs_no_init = _config_zero_init(config)  # To be sure we have no Nan
382-        configs_no_init.torchscript = True
383-        for model_class in self.all_model_classes:
384-            model = model_class(config=configs_no_init)
385-            model.to(torch_device)
386-            model.eval()
387-            inputs = self._prepare_for_class(inputs_dict, model_class)
388-
389-            try:
390-                if model.config.is_encoder_decoder:
391-                    model.config.use_cache = False  # TODO: this should be deleted after bug #7474 is solved
392-                    input_ids = inputs["input_ids"]
393-                    attention_mask = inputs["attention_mask"]
394-                    decoder_input_ids = inputs["decoder_input_ids"]
395-                    decoder_attention_mask = inputs["decoder_attention_mask"]
396-
397-                    traced_model = torch.jit.trace(
398-                        model, (input_ids, attention_mask, decoder_input_ids, decoder_attention_mask)
399-                    )
400-                else:
401-                    input_ids = inputs["input_ids"]
402-                    traced_model = torch.jit.trace(model, input_ids)
403-            except RuntimeError:
404-                self.fail("Couldn't trace module.")
405-
406-            with tempfile.TemporaryDirectory() as tmp_dir_name:
407-                pt_file_name = os.path.join(tmp_dir_name, "traced_model.pt")
408-
409-                try:
410-                    torch.jit.save(traced_model, pt_file_name)
411-                except Exception:
412-                    self.fail("Couldn't save module.")
413-
414-                try:
415-                    loaded_model = torch.jit.load(pt_file_name)
416-                except Exception:
417-                    self.fail("Couldn't load module.")
418-
419-            model.to(torch_device)
420-            model.eval()
421-
422-            loaded_model.to(torch_device)
423-            loaded_model.eval()
424-
425-            model_state_dict = model.state_dict()
426-            loaded_model_state_dict = loaded_model.state_dict()
427-
428-            self.assertEqual(set(model_state_dict.keys()), set(loaded_model_state_dict.keys()))
429-
430-            models_equal = True
431-            for layer_name, p1 in model_state_dict.items():
432-                p2 = loaded_model_state_dict[layer_name]
433-                if p1.data.ne(p2.data).sum() > 0:
434-                    models_equal = False
435-
    """

    config_class = XLNetConfig
    load_tf_weights = load_tf_weights_in_xlnet
    base_model_prefix = "transformer"

    def _init_weights(self, module):
        """Initialize the weights."""
        if isinstance(module, (nn.Linear, nn.Embedding)):
            # Slightly different from the TF version which uses truncated_normal for initialization
            # cf https://github.com/pytorch/pytorch/pull/5617
            module.weight.data.normal_(mean=0.0, std=self.config.initializer_range)
            if isinstance(module, nn.Linear) and module.bias is not None:
                module.bias.data.zero_()
        elif isinstance(module, nn.LayerNorm):
            module.bias.data.zero_()
            module.weight.data.fill_(1.0)
        elif isinstance(module, XLNetRelativeAttention):
            for param in [
                module.q,
                module.k,
                module.v,
                module.o,
                module.r,
                module.r_r_bias,
                module.r_s_bias,
                module.r_w_bias,
                module.seg_embed,
            ]:
                param.data.normal_(mean=0.0, std=self.config.initializer_range)
        elif isinstance(module, XLNetModel):
            module.mask_emb.data.normal_(mean=0.0, std=self.config.initializer_range)


@dataclass
class XLNetModelOutput(ModelOutput):
    """
    Output type of :class:`~transformers.XLNetModel`.

~~~

**Assistant**

~~~
Gradients now reach the hidden states and attentions that Bart returns, so the issue's `layer.retain_grad()` then `.backward()` pattern gives a populated `layer.grad`. I checked this on a small, randomly initialised Bart classifier, since `facebook/bart-large-mnli` can't be downloaded here.

**Cause:** Bart computed with one tensor but returned a transposed or reshaped copy of it. The copy wasn't part of the path to the logits, so it never got a gradient.

**Fix:** the returned tensor is now the one the next layer uses. The same problem existed in other models, so I applied the rule to these as well:
- **Bart**, which also covers the models built on it (mBART, Marian, Pegasus, Blenderbot), and **FSMT**: hidden states and attentions.
- **ProphetNet, Transformer-XL, XLNet, CTRL**: hidden states and attentions.
- **GPT-2, OpenAI GPT, SqueezeBERT**: hidden states.

**Testing**
- **New tests:** I added a gradient test that runs for every PyTorch model, plus a Bart test of the issue's scenario. Both pass.
- **Old vs new code:** outputs and parameter gradients matched within tolerance on all 136 configurations I compared for the changed models.
- **Full PyTorch model and pipeline run:** 1134 passed, 12 failed and 7 errored.
    - All but two of the failures and errors are in tests that load pretrained files, which isn't possible offline. I didn't run those on the original code to confirm.
    - The other two, `test_feed_forward_chunking` for XLNet and `test_torchscript_output_attentions` for MobileBERT, failed once and then passed every rerun. I didn't find the cause, but MobileBERT is unchanged and the XLNet test doesn't use the changed behaviour.
- `black` and `flake8` aren't installed here, so formatting is unchecked.

**Still without gradients**
- **Longformer local attentions:** existing tests fix the layer's internal layout, which differs from the returned one. Its hidden states do work.
- **Reformer:** its reversible layers run without autograd by design, so there is nothing to retain.
- **Outputs the result doesn't depend on:** for example, LXMERT's last vision layer when you backpropagate from the language output.
~~~

Session completed.
