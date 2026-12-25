# huggingface__transformers-8554

Local evaluation result: resolved.

Submitted patch SHA-256: `0ee52995aa3d886ae457de8461e59b9c3d22a7818af989051dc746fd86709eb8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "disable_ngram_loss\|_compute_loss\|padding_idx" --include=*.py --include=*.rst --include=*.md . | grep -i prophet; grep -n "def _compute_loss" -A45 src/transformers/models/prophetnet/modeling_prophetnet.py src/transformers/modeling_prophetnet.py
~~~

**Result 1**

~~~
exit code 2, 0.3s
0603564e Merge remote-tracking branch 'origin/master'
1e08af38 Forgot to save...
d86b5ffc Release: v4.0.0-rc-1
./src/transformers/models/prophetnet/modeling_prophetnet.py:535:            if module.padding_idx is not None:
./src/transformers/models/prophetnet/modeling_prophetnet.py:536:                module.weight.data[module.padding_idx].zero_()
./src/transformers/models/prophetnet/modeling_prophetnet.py:563:    based on padding_idx or by setting padding_idx to None and ensuring that the appropriate position ids are passed to
./src/transformers/models/prophetnet/modeling_prophetnet.py:572:            self.padding_idx is None
./src/transformers/models/prophetnet/modeling_prophetnet.py:573:        ), "If position_ids is pre-computed then padding_idx should not be set."
./src/transformers/models/prophetnet/modeling_prophetnet.py:582:                    int(self.padding_idx + num_input_ids)
./src/transformers/models/prophetnet/modeling_prophetnet.py:591:                ).long() + self.padding_idx
./src/transformers/models/prophetnet/modeling_prophetnet.py:1148:            else nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1263:            else nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1567:        self.word_embeddings = nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1686:        self.padding_idx = config.pad_token_id
./src/transformers/models/prophetnet/modeling_prophetnet.py:1687:        self.disable_ngram_loss = config.disable_ngram_loss
./src/transformers/models/prophetnet/modeling_prophetnet.py:1775:            loss = self._compute_loss(predict_logits, labels)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1796:    def _compute_loss(self, logits, labels):
./src/transformers/models/prophetnet/modeling_prophetnet.py:1797:        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1800:            if i > 0 and self.disable_ngram_loss:
./src/transformers/models/prophetnet/modeling_prophetnet.py:1814:            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
./src/transformers/models/prophetnet/modeling_prophetnet.py:1878:        self.padding_idx = config.pad_token_id
./src/transformers/models/prophetnet/modeling_prophetnet.py:1879:        self.disable_ngram_loss = config.disable_ngram_loss
./src/transformers/models/prophetnet/modeling_prophetnet.py:1995:            loss = self._compute_loss(predict_logits, labels)
./src/transformers/models/prophetnet/modeling_prophetnet.py:2013:    def _compute_loss(self, logits, labels):
./src/transformers/models/prophetnet/modeling_prophetnet.py:2014:        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
./src/transformers/models/prophetnet/modeling_prophetnet.py:2017:            if i > 0 and self.disable_ngram_loss:
./src/transformers/models/prophetnet/modeling_prophetnet.py:2031:            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
./src/transformers/models/prophetnet/configuration_prophetnet.py:88:        disable_ngram_loss (:obj:`bool`, `optional`, defaults to :obj:`False`):
./src/transformers/models/prophetnet/configuration_prophetnet.py:122:        disable_ngram_loss=False,
./src/transformers/models/prophetnet/configuration_prophetnet.py:151:        self.disable_ngram_loss = disable_ngram_loss
./tests/test_modeling_prophetnet.py:71:        disable_ngram_loss=False,
./tests/test_modeling_prophetnet.py:102:        self.disable_ngram_loss = disable_ngram_loss
./tests/test_modeling_prophetnet.py:142:            disable_ngram_loss=self.disable_ngram_loss,
./tests/test_modeling_prophetnet.py:522:        disable_ngram_loss=False,
./tests/test_modeling_prophetnet.py:553:        self.disable_ngram_loss = disable_ngram_loss
./tests/test_modeling_prophetnet.py:592:            disable_ngram_loss=self.disable_ngram_loss,
./tests/test_modeling_prophetnet.py:752:        disable_ngram_loss=False,
./tests/test_modeling_prophetnet.py:782:        self.disable_ngram_loss = disable_ngram_loss
./tests/test_modeling_prophetnet.py:816:            disable_ngram_loss=self.disable_ngram_loss,
src/transformers/models/prophetnet/modeling_prophetnet.py:1796:    def _compute_loss(self, logits, labels):
src/transformers/models/prophetnet/modeling_prophetnet.py-1797-        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
src/transformers/models/prophetnet/modeling_prophetnet.py-1798-
src/transformers/models/prophetnet/modeling_prophetnet.py-1799-        for i in range(self.config.ngram):
src/transformers/models/prophetnet/modeling_prophetnet.py-1800-            if i > 0 and self.disable_ngram_loss:
src/transformers/models/prophetnet/modeling_prophetnet.py-1801-                break
src/transformers/models/prophetnet/modeling_prophetnet.py-1802-            expend_targets[i, :, :] = labels
src/transformers/models/prophetnet/modeling_prophetnet.py-1803-
src/transformers/models/prophetnet/modeling_prophetnet.py-1804-        lprobs = F.log_softmax(
src/transformers/models/prophetnet/modeling_prophetnet.py-1805-            logits.view(-1, logits.size(-1)),
src/transformers/models/prophetnet/modeling_prophetnet.py-1806-            dim=-1,
src/transformers/models/prophetnet/modeling_prophetnet.py-1807-            dtype=torch.float32,
src/transformers/models/prophetnet/modeling_prophetnet.py-1808-        )
src/transformers/models/prophetnet/modeling_prophetnet.py-1809-
src/transformers/models/prophetnet/modeling_prophetnet.py-1810-        loss = F.nll_loss(lprobs, expend_targets.view(-1), reduction="sum")
src/transformers/models/prophetnet/modeling_prophetnet.py-1811-
src/transformers/models/prophetnet/modeling_prophetnet.py-1812-        if self.config.eps > 0.0:
src/transformers/models/prophetnet/modeling_prophetnet.py-1813-            smooth_loss = -lprobs.sum(dim=-1, keepdim=True)
src/transformers/models/prophetnet/modeling_prophetnet.py-1814-            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
src/transformers/models/prophetnet/modeling_prophetnet.py-1815-            smooth_loss = smooth_loss[non_pad_mask]
src/transformers/models/prophetnet/modeling_prophetnet.py-1816-            smooth_loss = smooth_loss.sum()
src/transformers/models/prophetnet/modeling_prophetnet.py-1817-
src/transformers/models/prophetnet/modeling_prophetnet.py-1818-            eps_i = self.config.eps / lprobs.size(-1)
src/transformers/models/prophetnet/modeling_prophetnet.py-1819-            loss = (1.0 - self.config.eps) * loss + eps_i * smooth_loss
src/transformers/models/prophetnet/modeling_prophetnet.py-1820-
src/transformers/models/prophetnet/modeling_prophetnet.py-1821-        return loss
src/transformers/models/prophetnet/modeling_prophetnet.py-1822-
src/transformers/models/prophetnet/modeling_prophetnet.py-1823-    def prepare_inputs_for_generation(
src/transformers/models/prophetnet/modeling_prophetnet.py-1824-        self, decoder_input_ids, past=None, attention_mask=None, use_cache=None, encoder_outputs=None, **kwargs
src/transformers/models/prophetnet/modeling_prophetnet.py-1825-    ):
src/transformers/models/prophetnet/modeling_prophetnet.py-1826-        assert encoder_outputs is not None, "`encoder_outputs` have to be passed for generation."
src/transformers/models/prophetnet/modeling_prophetnet.py-1827-
src/transformers/models/prophetnet/modeling_prophetnet.py-1828-        if past:
src/transformers/models/prophetnet/modeling_prophetnet.py-1829-            decoder_input_ids = decoder_input_ids[:, -1:]
src/transformers/models/prophetnet/modeling_prophetnet.py-1830-        # first step, decoder_cached_states are empty
src/transformers/models/prophetnet/modeling_prophetnet.py-1831-        return {
src/transformers/models/prophetnet/modeling_prophetnet.py-1832-            "input_ids": None,  # encoder_outputs is defined. input_ids not needed
src/transformers/models/prophetnet/modeling_prophetnet.py-1833-            "encoder_outputs": encoder_outputs,
src/transformers/models/prophetnet/modeling_prophetnet.py-1834-            "past_key_values": past,
src/transformers/models/prophetnet/modeling_prophetnet.py-1835-            "decoder_input_ids": decoder_input_ids,
src/transformers/models/prophetnet/modeling_prophetnet.py-1836-            "attention_mask": attention_mask,
src/transformers/models/prophetnet/modeling_prophetnet.py-1837-            "use_cache": use_cache,
src/transformers/models/prophetnet/modeling_prophetnet.py-1838-        }
src/transformers/models/prophetnet/modeling_prophetnet.py-1839-
src/transformers/models/prophetnet/modeling_prophetnet.py-1840-    @staticmethod
src/transformers/models/prophetnet/modeling_prophetnet.py-1841-    def _reorder_cache(past, beam_idx):
--
src/transformers/models/prophetnet/modeling_prophetnet.py:2013:    def _compute_loss(self, logits, labels):
src/transformers/models/prophetnet/modeling_prophetnet.py-2014-        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
src/transformers/models/prophetnet/modeling_prophetnet.py-2015-
src/transformers/models/prophetnet/modeling_prophetnet.py-2016-        for i in range(self.config.ngram):
src/transformers/models/prophetnet/modeling_prophetnet.py-2017-            if i > 0 and self.disable_ngram_loss:
src/transformers/models/prophetnet/modeling_prophetnet.py-2018-                break
src/transformers/models/prophetnet/modeling_prophetnet.py-2019-            expend_targets[i, :, :] = labels
src/transformers/models/prophetnet/modeling_prophetnet.py-2020-
src/transformers/models/prophetnet/modeling_prophetnet.py-2021-        lprobs = F.log_softmax(
src/transformers/models/prophetnet/modeling_prophetnet.py-2022-            logits.view(-1, logits.size(-1)),
src/transformers/models/prophetnet/modeling_prophetnet.py-2023-            dim=-1,
src/transformers/models/prophetnet/modeling_prophetnet.py-2024-            dtype=torch.float32,
src/transformers/models/prophetnet/modeling_prophetnet.py-2025-        )
src/transformers/models/prophetnet/modeling_prophetnet.py-2026-
src/transformers/models/prophetnet/modeling_prophetnet.py-2027-        loss = F.nll_loss(lprobs, expend_targets.view(-1), reduction="sum")
src/transformers/models/prophetnet/modeling_prophetnet.py-2028-
src/transformers/models/prophetnet/modeling_prophetnet.py-2029-        if self.config.eps > 0.0:
src/transformers/models/prophetnet/modeling_prophetnet.py-2030-            smooth_loss = -lprobs.sum(dim=-1, keepdim=True)
src/transformers/models/prophetnet/modeling_prophetnet.py-2031-            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
src/transformers/models/prophetnet/modeling_prophetnet.py-2032-            smooth_loss = smooth_loss[non_pad_mask]
src/transformers/models/prophetnet/modeling_prophetnet.py-2033-            smooth_loss = smooth_loss.sum()
src/transformers/models/prophetnet/modeling_prophetnet.py-2034-
src/transformers/models/prophetnet/modeling_prophetnet.py-2035-            eps_i = self.config.eps / lprobs.size(-1)
src/transformers/models/prophetnet/modeling_prophetnet.py-2036-            loss = (1.0 - self.config.eps) * loss + eps_i * smooth_loss
src/transformers/models/prophetnet/modeling_prophetnet.py-2037-
src/transformers/models/prophetnet/modeling_prophetnet.py-2038-        return loss
src/transformers/models/prophetnet/modeling_prophetnet.py-2039-
src/transformers/models/prophetnet/modeling_prophetnet.py-2040-    def prepare_inputs_for_generation(self, input_ids, past=None, attention_mask=None, use_cache=None, **kwargs):
src/transformers/models/prophetnet/modeling_prophetnet.py-2041-        # if model is used as a decoder in encoder-decoder model, the decoder attention mask is created on the fly
src/transformers/models/prophetnet/modeling_prophetnet.py-2042-        if attention_mask is None:
src/transformers/models/prophetnet/modeling_prophetnet.py-2043-            attention_mask = input_ids.new_ones(input_ids.shape)
src/transformers/models/prophetnet/modeling_prophetnet.py-2044-
src/transformers/models/prophetnet/modeling_prophetnet.py-2045-        if past:
src/transformers/models/prophetnet/modeling_prophetnet.py-2046-            input_ids = input_ids[:, -1:]
src/transformers/models/prophetnet/modeling_prophetnet.py-2047-        # first step, decoder_cached_states are empty
src/transformers/models/prophetnet/modeling_prophetnet.py-2048-        return {
src/transformers/models/prophetnet/modeling_prophetnet.py-2049-            "input_ids": input_ids,  # encoder_outputs is defined. input_ids not needed
src/transformers/models/prophetnet/modeling_prophetnet.py-2050-            "attention_mask": attention_mask,
src/transformers/models/prophetnet/modeling_prophetnet.py-2051-            "past_key_values": past,
src/transformers/models/prophetnet/modeling_prophetnet.py-2052-            "use_cache": use_cache,
src/transformers/models/prophetnet/modeling_prophetnet.py-2053-        }
src/transformers/models/prophetnet/modeling_prophetnet.py-2054-
src/transformers/models/prophetnet/modeling_prophetnet.py-2055-    @staticmethod
src/transformers/models/prophetnet/modeling_prophetnet.py-2056-    def _reorder_cache(past, beam_idx):
src/transformers/models/prophetnet/modeling_prophetnet.py-2057-        # this function reorders the cache for beam search
src/transformers/models/prophetnet/modeling_prophetnet.py-2058-        def _reorder_cache(cache_dict, beam_idx):
/bin/grep: src/transformers/modeling_prophetnet.py: No such file or directory

~~~

#### 2. bash

~~~
cd /testbed; cat tests/test_modeling_prophetnet.py; grep -n "loss" tests/test_modeling_xlm_prophetnet.py; git log --oneline -- tests/test_modeling_prophetnet.py | head
~~~

**Result 2**

~~~
exit code 0, 0.2s
# coding=utf-8
# Copyright 2020 The HuggingFace Inc. team, The Microsoft Research team.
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


import copy
import tempfile
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device

from .test_configuration_common import ConfigTester
from .test_generation_utils import GenerationTesterMixin
from .test_modeling_common import ModelTesterMixin, floats_tensor, ids_tensor


if is_torch_available():
    import torch

    from transformers import (
        ProphetNetConfig,
        ProphetNetDecoder,
        ProphetNetEncoder,
        ProphetNetForCausalLM,
        ProphetNetForConditionalGeneration,
        ProphetNetModel,
        ProphetNetTokenizer,
    )


class ProphetNetModelTester:
    def __init__(
        self,
        parent,
        vocab_size=99,
        batch_size=13,
        hidden_size=16,
        encoder_seq_length=7,
        decoder_seq_length=9,
        # For common tests
        is_training=True,
        use_attention_mask=True,
        use_labels=True,
        decoder_start_token_id=0,
        encoder_ffn_dim=32,
        num_encoder_layers=4,
        num_encoder_attention_heads=4,
        decoder_ffn_dim=32,
        num_decoder_layers=4,
        num_decoder_attention_heads=4,
        max_position_embeddings=30,
        is_encoder_decoder=True,
        pad_token_id=0,
        bos_token_id=1,
        eos_token_id=2,
        ngram=2,
        num_buckets=32,
        relative_max_distance=128,
        disable_ngram_loss=False,
        scope=None,
    ):

        self.parent = parent
        self.batch_size = batch_size
        self.encoder_seq_length = encoder_seq_length
        self.decoder_seq_length = decoder_seq_length
        # For common tests
        self.seq_length = self.decoder_seq_length
        self.is_training = is_training
        self.use_attention_mask = use_attention_mask
        self.use_labels = use_labels

        self.vocab_size = vocab_size
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_decoder_layers
        self.num_encoder_layers = num_encoder_layers
        self.num_decoder_layers = num_decoder_layers
        self.decoder_ffn_dim = decoder_ffn_dim
        self.encoder_ffn_dim = encoder_ffn_dim
        self.num_attention_heads = num_decoder_attention_heads
        self.num_encoder_attention_heads = num_encoder_attention_heads
        self.num_decoder_attention_heads = num_decoder_attention_heads
        self.eos_token_id = eos_token_id
        self.bos_token_id = bos_token_id
        self.pad_token_id = pad_token_id
        self.decoder_start_token_id = decoder_start_token_id
        self.ngram = ngram
        self.num_buckets = num_buckets
        self.relative_max_distance = relative_max_distance
        self.disable_ngram_loss = disable_ngram_loss
        self.max_position_embeddings = max_position_embeddings
        self.is_encoder_decoder = is_encoder_decoder

        self.scope = None
        self.decoder_key_length = decoder_seq_length
        self.base_model_out_len = 7
        self.num_hidden_states_types = 3  # encoder, decoder_main, decoder_ngram
        self.decoder_attention_idx = 2

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.encoder_seq_length], self.vocab_size)
        decoder_input_ids = ids_tensor([self.batch_size, self.decoder_seq_length], self.vocab_size)

        attention_mask = None
        decoder_attention_mask = None
        if self.use_attention_mask:
            attention_mask = ids_tensor([self.batch_size, self.encoder_seq_length], vocab_size=2)
            decoder_attention_mask = ids_tensor([self.batch_size, self.decoder_seq_length], vocab_size=2)

        lm_labels = None
        if self.use_labels:
            lm_labels = ids_tensor([self.batch_size, self.decoder_seq_length], self.vocab_size)

        config = ProphetNetConfig(
            vocab_size=self.vocab_size,
            hidden_size=self.hidden_size,
            num_encoder_layers=self.num_encoder_layers,
            num_decoder_layers=self.num_decoder_layers,
            decoder_ffn_dim=self.decoder_ffn_dim,
            encoder_ffn_dim=self.encoder_ffn_dim,
            num_encoder_attention_heads=self.num_encoder_attention_heads,
            num_decoder_attention_heads=self.num_decoder_attention_heads,
            eos_token_id=self.eos_token_id,
            bos_token_id=self.bos_token_id,
            pad_token_id=self.pad_token_id,
            decoder_start_token_id=self.decoder_start_token_id,
            ngram=self.ngram,
            num_buckets=self.num_buckets,
            relative_max_distance=self.relative_max_distance,
            disable_ngram_loss=self.disable_ngram_loss,
            max_position_embeddings=self.max_position_embeddings,
            is_encoder_decoder=self.is_encoder_decoder,
        )

        return (
            config,
            input_ids,
            decoder_input_ids,
            attention_mask,
            decoder_attention_mask,
            lm_labels,
        )

    def prepare_config_and_inputs_for_decoder(self):
        (
            config,
            input_ids,
            decoder_input_ids,
            attention_mask,
            decoder_attention_mask,
            lm_labels,
        ) = self.prepare_config_and_inputs()

        encoder_hidden_states = floats_tensor([self.batch_size, self.encoder_seq_length, self.hidden_size])
        encod
...[33604 characters omitted]...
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
    test_resize_embeddings = False
    test_headmasking = False
    is_encoder_decoder = False

    def setUp(self):
        self.model_tester = ProphetNetStandaloneEncoderModelTester(self, is_training=False)
        self.config_tester = ConfigTester(self, config_class=ProphetNetConfig)

    def test_config(self):
        self.config_tester.run_common_tests()


@require_torch
class ProphetNetModelIntegrationTest(unittest.TestCase):
    @slow
    def test_pretrained_checkpoint_hidden_states(self):
        model = ProphetNetForConditionalGeneration.from_pretrained("microsoft/prophetnet-large-uncased")
        model.to(torch_device)

        # encoder-decoder outputs
        encoder_ids = torch.tensor(
            [
                [
                    2871,
                    102,
                    2048,
                    3176,
                    2780,
                    1997,
                    2871,
                    26727,
                    2169,
                    2097,
                    12673,
                    1996,
                    8457,
                    2006,
                    2049,
                    8240,
                    2859,
                    2799,
                    1012,
                    2023,
                    6512,
                    2038,
                    2174,
                    13977,
                    2195,
                    25962,
                    1012,
                    102,
                ]
            ]
        ).to(torch_device)

        decoder_prev_ids = torch.tensor([[102, 2129, 2116, 2372, 2024, 2006, 2169, 1997, 2122, 2048, 2780, 1029]]).to(
            torch_device
        )
        output = model(
            input_ids=encoder_ids,
            attention_mask=None,
            encoder_outputs=None,
            decoder_input_ids=decoder_prev_ids,
        )
        output_predited_logits = output[0]
        expected_shape = torch.Size((1, 12, 30522))
        self.assertEqual(output_predited_logits.shape, expected_shape)
        expected_slice = torch.tensor(
            [[[-7.6213, -7.9008, -7.9979], [-7.6834, -7.8467, -8.2187], [-7.5326, -7.4762, -8.1914]]]
        ).to(torch_device)
        #        self.assertTrue(torch.allclose(output_predited_logits[:, :3, :3], expected_slice, atol=1e-4))
        assert torch.allclose(output_predited_logits[:, :3, :3], expected_slice, atol=1e-4)

        # encoder outputs
        encoder_outputs = model.prophetnet.encoder(encoder_ids)[0]
        expected_encoder_outputs_slice = torch.tensor(
            [[[-0.2526, -0.1951, -0.2185], [-0.8923, 0.2992, -0.4623], [-0.4585, 0.0165, -0.6652]]]
        ).to(torch_device)
        expected_shape_encoder = torch.Size((1, 28, 1024))
        self.assertEqual(encoder_outputs.shape, expected_shape_encoder)
        #        self.assertTrue(torch.allclose(encoder_outputs[:, :3, :3], expected_encoder_outputs_slice, atol=1e-4))
        assert torch.allclose(encoder_outputs[:, :3, :3], expected_encoder_outputs_slice, atol=1e-4)

        # decoder outputs
        decoder_outputs = model.prophetnet.decoder(decoder_prev_ids, encoder_hidden_states=encoder_outputs)
        predicting_streams = decoder_outputs[1].view(1, model.config.ngram, 12, -1)
        predicting_streams_logits = model.lm_head(predicting_streams)
        next_first_stream_logits = predicting_streams_logits[:, 0]
        #        self.assertTrue(torch.allclose(next_first_stream_logits[:, :3, :3], expected_slice, atol=1e-4))
        assert torch.allclose(next_first_stream_logits[:, :3, :3], expected_slice, atol=1e-4)

    @slow
    def test_cnndm_inference(self):
        model = ProphetNetForConditionalGeneration.from_pretrained("microsoft/prophetnet-large-uncased-cnndm")
        model.config.max_length = 512
        model.to(torch_device)

        tokenizer = ProphetNetTokenizer.from_pretrained("microsoft/prophetnet-large-uncased-cnndm")

        ARTICLE_TO_SUMMARIZE = "USTC was founded in Beijing by the Chinese Academy of Sciences (CAS) in September 1958. The Director of CAS, Mr. Guo Moruo was appointed the first president of USTC. USTC's founding mission was to develop a high-level science and technology workforce, as deemed critical for development of China's economy, defense, and science and technology education. The establishment was hailed as \"A Major Event in the History of Chinese Education and Science.\" CAS has supported USTC by combining most of its institutes with the departments of the university. USTC is listed in the top 16 national key universities, becoming the youngest national key university.".lower()
        input_ids = tokenizer([ARTICLE_TO_SUMMARIZE], max_length=511, return_tensors="pt").input_ids

        input_ids = input_ids.to(torch_device)

        summary_ids = model.generate(
            input_ids, num_beams=4, length_penalty=1.0, no_repeat_ngram_size=3, early_stopping=True
        )
        EXPECTED_SUMMARIZE_512 = "us ##tc was founded by the chinese academy of sciences ( cas ) in 1958 . [X_SEP] us ##tc is listed in the top 16 national key universities ."
        generated_titles = [
            " ".join(tokenizer.convert_ids_to_tokens(g, skip_special_tokens=True)) for g in summary_ids
        ]
        self.assertListEqual(
            [EXPECTED_SUMMARIZE_512],
            generated_titles,
        )
        input_ids = tokenizer([ARTICLE_TO_SUMMARIZE], max_length=99, return_tensors="pt").input_ids
        input_ids = input_ids.to(torch_device)
        # actually 98 tokens are used. max_length=100 contains bos and eos.
        summary_ids = model.generate(
            input_ids, num_beams=4, length_penalty=1.0, no_repeat_ngram_size=3, early_stopping=True
        )
        EXPECTED_SUMMARIZE_100 = (
            r"us ##tc was founded in beijing by the chinese academy of sciences ( cas ) in 1958 . [X_SEP] us ##tc "
            "'"
            ' s founding mission was to develop a high - level science and technology workforce . [X_SEP] establishment hailed as " a major event in the history of chinese education and science "'
        )
        generated_titles = [
            " ".join(tokenizer.convert_ids_to_tokens(g, skip_special_tokens=True)) for g in summary_ids
        ]
        self.assertListEqual(
            [EXPECTED_SUMMARIZE_100],
            generated_titles,
        )

    @slow
    def test_question_gen_inference(self):
        model = ProphetNetForConditionalGeneration.from_pretrained("microsoft/prophetnet-large-uncased-squad-qg")
        model.to(torch_device)

        tokenizer = ProphetNetTokenizer.from_pretrained("microsoft/prophetnet-large-uncased-squad-qg")

        INPUTS = [
            "Bill Gates [SEP] Microsoft was founded by Bill Gates and Paul Allen on April 4, 1975.",
            "1975 [SEP] Microsoft was founded by Bill Gates and Paul Allen on April 4, 1975.",
            "April 4, 1975 [SEP] Microsoft was founded by Bill Gates and Paul Allen on April 4, 1975.",
        ]

        input_ids = tokenizer(INPUTS, truncation=True, padding=True, return_tensors="pt").input_ids
        input_ids = input_ids.to(torch_device)

        gen_output = model.generate(input_ids, num_beams=5, early_stopping=True)
        generated_questions = tokenizer.batch_decode(gen_output, skip_special_tokens=True)

        EXPECTED_QUESTIONS = [
            "along with paul allen, who founded microsoft?",
            "what year was microsoft founded?",
            "on what date was microsoft founded?",
        ]

        self.assertListEqual(
            EXPECTED_QUESTIONS,
            generated_questions,
        )
1073a2bd Switch `return_dict` to `True` by default. (#8530)
9c83b96e [Tests] Add Common Test for Training + Fix a couple of bugs (#8415)
bc0d26d1 [All Seq2Seq model + CLM models that can be used with EncoderDecoder] Add cross-attention weights to outputs (#8071)
a1bbcf3f Refactoring the generate() function (#6949)
10f8c636 Ci test tf super slow (#8007)
f34372a9 [PretrainedConfig] Fix save pretrained config for edge case  (#7943)
29792864 [ProphetNet] Add Question Generation Model + Test (#7942)
2422cda0 ProphetNet (#7157)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1690,1795p src/transformers/models/prophetnet/modeling_prophetnet.py; echo =======; sed -n 1895,2012p src/transformers/models/prophetnet/modeling_prophetnet.py; sed -n 75,160p src/transformers/models/prophetnet/configuration_prophetnet.py; grep -n "ignored\|-100" src/transformers/models/prophetnet/*.py src/transformers/models/bart/modeling_bart.py; cat src/transformers/models/xlm_prophetnet/modeling_xlm_prophetnet.py | grep -n class
~~~

**Result 3**

~~~
exit code 0, 0.2s

        self.init_weights()

    def get_output_embeddings(self):
        return self.lm_head

    def get_input_embeddings(self):
        return self.prophetnet.word_embeddings

    @add_start_docstrings_to_model_forward(PROPHETNET_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=ProphetNetSeq2SeqLMOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        decoder_input_ids=None,
        decoder_attention_mask=None,
        encoder_outputs=None,
        past_key_values=None,
        inputs_embeds=None,
        decoder_inputs_embeds=None,
        labels=None,
        use_cache=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size,)`, `optional`):
            Labels for computing the sequence classification/regression loss. Indices should be in :obj:`[-100, 0, ...,
            config.vocab_size - 1]`. All labels set to ``-100`` are ignored (masked), the loss is only computed for
            labels in ``[0, ..., config.vocab_size]``

        Returns:

        Example::

            >>> from transformers import ProphetNetTokenizer, ProphetNetForConditionalGeneration

            >>> tokenizer = ProphetNetTokenizer.from_pretrained('microsoft/prophetnet-large-uncased')
            >>> model = ProphetNetForConditionalGeneration.from_pretrained('microsoft/prophetnet-large-uncased')

            >>> input_ids = tokenizer("Studies have been shown that owning a dog is good for you", return_tensors="pt").input_ids  # Batch size 1
            >>> decoder_input_ids = tokenizer("Studies show that", return_tensors="pt").input_ids  # Batch size 1
            >>> outputs = model(input_ids=input_ids, decoder_input_ids=decoder_input_ids)

            >>> logits_next_token = outputs.logits  # logits to predict next token as usual
            >>> logits_ngram_next_tokens = outputs.logits_ngram  # logits to predict 2nd, 3rd, ... next tokens
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if labels is not None and decoder_input_ids is None and decoder_inputs_embeds is None:
            # get decoder inputs from shifting lm labels to the right
            decoder_input_ids = self._shift_right(labels)

        outputs = self.prophetnet(
            input_ids=input_ids,
            attention_mask=attention_mask,
            decoder_input_ids=decoder_input_ids,
            decoder_attention_mask=decoder_attention_mask,
            encoder_outputs=encoder_outputs,
            past_key_values=past_key_values,
            inputs_embeds=inputs_embeds,
            decoder_inputs_embeds=decoder_inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        batch_size, sequence_length = (
            decoder_input_ids.shape if decoder_input_ids is not None else decoder_inputs_embeds.shape[:2]
        )

        predicting_streams = outputs[1].view(batch_size, self.config.ngram, sequence_length, -1)
        predict_logits = self.lm_head(predicting_streams)

        logits = predict_logits[:, 0]
        logits_ngram = predict_logits[:, 1:] if self.config.ngram > 1 else None

        # To use .view in loss computation, make sure that logits is contiguous.
        if not logits.is_contiguous():
            logits = logits.contiguous()

        loss = None
        if labels is not None:
            loss = self._compute_loss(predict_logits, labels)

        if not return_dict:
            all_logits = tuple(v for v in [logits, logits_ngram] if v is not None)
            return (loss,) + all_logits + outputs[2:] if loss is not None else all_logits + outputs[2:]
        else:
            return ProphetNetSeq2SeqLMOutput(
                loss=loss,
                logits=logits,
                logits_ngram=logits_ngram,
                past_key_values=outputs.past_key_values,
                decoder_hidden_states=outputs.decoder_hidden_states,
                decoder_ngram_hidden_states=outputs.decoder_ngram_hidden_states,
                decoder_attentions=outputs.decoder_attentions,
                decoder_ngram_attentions=outputs.decoder_ngram_attentions,
                cross_attentions=outputs.cross_attentions,
                encoder_last_hidden_state=outputs.encoder_last_hidden_state,
                encoder_hidden_states=outputs.encoder_hidden_states,
                encoder_attentions=outputs.encoder_attentions,
            )

 =======
    @replace_return_docstrings(output_type=ProphetNetDecoderLMOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        encoder_hidden_states=None,
        encoder_attention_mask=None,
        past_key_values=None,
        inputs_embeds=None,
        labels=None,
        use_cache=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
        r"""
        encoder_hidden_states (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`, `optional`):
            Sequence of hidden-states at the output of the last layer of the encoder. Used in the cross-attention if
            the model is configured as a decoder.
        encoder_attention_mask (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
            Mask to avoid performing attention on the padding token indices of the encoder input. This mask is used in
            the cross-attention if the model is configured as a decoder. Mask values selected in ``[0, 1]``:
        past_key_values (:obj:`tuple(tuple(torch.FloatTensor))` of length :obj:`config.n_layers` with each tuple having 4 tensors of shape :obj:`(batch_size, num_heads, sequence
...[2949 characters omitted]...
> outputs = model(input_ids=input_ids, decoder_input_ids=labels[:, :-1], labels=labels[:, 1:])

            >>> loss = outputs.loss
        """
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # decoder outputs consists of (dec_features, layer_state, dec_hidden, dec_attn)
        outputs = self.decoder(
            input_ids=input_ids,
            attention_mask=attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            past_key_values=past_key_values,
            inputs_embeds=inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        batch_size, sequence_length = input_ids.shape if input_ids is not None else inputs_embeds.shape[:2]

        predicting_streams = outputs[1].view(batch_size, self.config.ngram, sequence_length, -1)
        predict_logits = self.lm_head(predicting_streams)

        logits = predict_logits[:, 0]
        logits_ngram = predict_logits[:, 1:] if self.config.ngram > 1 else None

        loss = None
        if labels is not None:
            loss = self._compute_loss(predict_logits, labels)

        if not return_dict:
            all_logits = tuple(v for v in [logits, logits_ngram] if v is not None)
            return (loss,) + all_logits + outputs[2:] if loss is not None else all_logits + outputs[2:]
        else:
            return ProphetNetDecoderLMOutput(
                loss=loss,
                logits=logits,
                logits_ngram=logits_ngram,
                past_key_values=outputs.past_key_values,
                hidden_states=outputs.hidden_states,
                hidden_states_ngram=outputs.hidden_states_ngram,
                attentions=outputs.attentions,
                ngram_attentions=outputs.ngram_attentions,
                cross_attentions=outputs.cross_attentions,
            )

        bos_token_id (:obj:`int`, `optional`, defaults to 0)
            Beginning of stream token id.
        eos_token_id (:obj:`int`, `optional`, defaults to 2)
            End of stream token id.
        ngram (:obj:`int`, `optional`, defaults to 2)
            Number of future tokens to predict. Set to 1 to be same as traditional Language model to predict next first
            token.
        num_buckets (:obj:`int`, `optional`, defaults to 32)
            The number of buckets to use for each attention layer. This is for relative position calculation. See the
            `T5 paper <see https://arxiv.org/abs/1910.10683>`__ for more details.
        relative_max_distance (:obj:`int`, `optional`, defaults to 128)
            Relative distances greater than this number will be put into the last same bucket. This is for relative
            position calculation. See the `T5 paper <see https://arxiv.org/abs/1910.10683>`__ for more details.
        disable_ngram_loss (:obj:`bool`, `optional`, defaults to :obj:`False`):
            Whether be trained predicting only the next first token.
        eps (:obj:`float`, `optional`, defaults to 0.0):
            Controls the ``epsilon`` parameter value for label smoothing in the loss calculation. If set to 0, no label
            smoothing is performed.
    """
    model_type = "prophetnet"
    keys_to_ignore_at_inference = ["past_key_values"]

    def __init__(
        self,
        activation_dropout=0.1,
        activation_function="gelu",
        vocab_size=30522,
        hidden_size=1024,
        encoder_ffn_dim=4096,
        num_encoder_layers=12,
        num_encoder_attention_heads=16,
        decoder_ffn_dim=4096,
        num_decoder_layers=12,
        num_decoder_attention_heads=16,
        attention_dropout=0.1,
        dropout=0.1,
        max_position_embeddings=512,
        init_std=0.02,
        is_encoder_decoder=True,
        add_cross_attention=True,
        pad_token_id=0,
        bos_token_id=1,
        eos_token_id=2,
        decoder_start_token_id=0,
        ngram=2,
        num_buckets=32,
        relative_max_distance=128,
        disable_ngram_loss=False,
        eps=0.0,
        **kwargs
    ):
        super().__init__(
            pad_token_id=pad_token_id,
            bos_token_id=bos_token_id,
            eos_token_id=eos_token_id,
            is_encoder_decoder=is_encoder_decoder,
            add_cross_attention=add_cross_attention,
            decoder_start_token_id=decoder_start_token_id,
            **kwargs,
        )
        self.vocab_size = vocab_size
        self.hidden_size = hidden_size
        self.encoder_ffn_dim = encoder_ffn_dim
        self.num_encoder_layers = num_encoder_layers
        self.num_encoder_attention_heads = num_encoder_attention_heads
        self.decoder_ffn_dim = decoder_ffn_dim
        self.num_decoder_layers = num_decoder_layers
        self.num_decoder_attention_heads = num_decoder_attention_heads
        self.max_position_embeddings = max_position_embeddings
        self.init_std = init_std  # Normal(0, this parameter)
        self.activation_function = activation_function

        # parameters for prophetnet
        self.ngram = ngram
        self.num_buckets = num_buckets
        self.relative_max_distance = relative_max_distance
        self.disable_ngram_loss = disable_ngram_loss
        self.eps = eps

        # 3 Types of Dropout
        self.attention_dropout = attention_dropout
        self.activation_dropout = activation_dropout
        self.dropout = dropout

    @property
    def num_attention_heads(self) -> int:
src/transformers/models/prophetnet/modeling_prophetnet.py:74:            Indices of input sequence tokens in the vocabulary. Padding will be ignored by default should you provide
src/transformers/models/prophetnet/modeling_prophetnet.py:126:            Indices of input sequence tokens in the vocabulary. Padding will be ignored by default should you provide
src/transformers/models/prophetnet/modeling_prophetnet.py:552:        # replace possible -100 values in labels by `pad_token_id`
src/transformers/models/prophetnet/modeling_prophetnet.py:553:        shifted_input_ids.masked_fill_(shifted_input_ids == -100, pad_token_id)
src/transformers/models/prophetnet/modeling_prophetnet.py:562:    This module learns positional embeddings up to a fixed maximum size. Padding ids are ignored by either offsetting
src/transformers/models/prophetnet/modeling_prophetnet.py:1207:            ) * -10000.0
src/transformers/models/prophetnet/modeling_prophetnet.py:1390:            ) * -10000.0
src/transformers/models/prophetnet/modeling_prophetnet.py:1518:            extended_attention_mask = (1.0 - attention_mask[:, None, :]) * -10000.0
src/transformers/models/prophetnet/modeling_prophetnet.py:1546:            extended_attention_mask = (1.0 - attention_mask[None, :, None, :]) * -10000.0
src/transformers/models/prophetnet/modeling_prophetnet.py:1719:            Labels for computing the sequence classification/regression loss. Indices should be in :obj:`[-100, 0, ...,
src/transformers/models/prophetnet/modeling_prophetnet.py:1720:            config.vocab_size - 1]`. All labels set to ``-100`` are ignored (masked), the loss is only computed for
src/transformers/models/prophetnet/modeling_prophetnet.py:1932:            ``[-100, 0, ..., config.vocab_size]`` (see ``input_ids`` docstring) Tokens with indices set to ``-100`` are
src/transformers/models/prophetnet/modeling_prophetnet.py:1933:            ignored (masked), the loss is only computed for the tokens with labels n ``[0, ..., config.vocab_size]``
src/transformers/models/bart/modeling_bart.py:103:            Indices of input sequence tokens in the vocabulary. Padding will be ignored by default should you provide
src/transformers/models/bart/modeling_bart.py:782:    This module learns positional embeddings up to a fixed maximum size. Padding ids are ignored by either offsetting
src/transformers/models/bart/modeling_bart.py:992:            config.vocab_size]`` or -100 (see ``input_ids`` docstring). Tokens with indices set to ``-100`` are ignored
src/transformers/models/bart/modeling_bart.py:1270:            ignored_index = start_logits.size(1)
src/transformers/models/bart/modeling_bart.py:1271:            start_positions.clamp_(0, ignored_index)
src/transformers/models/bart/modeling_bart.py:1272:            end_positions.clamp_(0, ignored_index)
src/transformers/models/bart/modeling_bart.py:1274:            loss_fct = CrossEntropyLoss(ignore_index=ignored_index)
38:class XLMProphetNetEncoder(ProphetNetEncoder):
40:    This class overrides :class:`~transformers.ProphetNetEncoder`. Please check the superclass for the appropriate
50:        >>> assert model.config.is_decoder, f"{model.__class__} has to be configured as a decoder."
57:    config_class = XLMProphetNetConfig
60:class XLMProphetNetDecoder(ProphetNetDecoder):
62:    This class overrides :class:`~transformers.ProphetNetDecoder`. Please check the superclass for the appropriate
72:        >>> assert model.config.is_decoder, f"{model.__class__} has to be configured as a decoder."
79:    config_class = XLMProphetNetConfig
82:class XLMProphetNetModel(ProphetNetModel):
84:    This class overrides :class:`~transformers.ProphetNetModel`. Please check the superclass for the appropriate
102:    config_class = XLMProphetNetConfig
105:class XLMProphetNetForConditionalGeneration(ProphetNetForConditionalGeneration):
107:    This class overrides :class:`~transformers.ProphetNetForConditionalGeneration`. Please check the superclass for the
125:    config_class = XLMProphetNetConfig
128:class XLMProphetNetForCausalLM(ProphetNetForCausalLM):
130:    This class overrides :class:`~transformers.ProphetNetForCausalLM`. Please check the superclass for the appropriate
140:        >>> assert model.config.is_decoder, f"{model.__class__} has to be configured as a decoder."
166:    config_class = XLMProphetNetConfig

~~~

#### 4. bash

~~~
cd /testbed; sed -n 160,500p tests/test_modeling_prophetnet.py; grep -n "    def test_\|^class\|def create_and\|def check" tests/test_modeling_prophetnet.py; python -c 'import transformers,torch; print(transformers.__file__,torch.__version__)'; grep -rn "prophetnet" --include=*.py -il examples src tests docs
~~~

#### 5. bash

~~~
cd /testbed; sed -n 625,745p tests/test_modeling_prophetnet.py; sed -n 840,960p tests/test_modeling_prophetnet.py
~~~

**Result 4**

~~~
exit code 0, 8.6s
            decoder_input_ids,
            attention_mask,
            decoder_attention_mask,
            lm_labels,
        ) = self.prepare_config_and_inputs()

        encoder_hidden_states = floats_tensor([self.batch_size, self.encoder_seq_length, self.hidden_size])
        encoder_attention_mask = ids_tensor([self.batch_size, self.encoder_seq_length], vocab_size=2)

        return (
            config,
            decoder_input_ids,
            decoder_attention_mask,
            encoder_hidden_states,
            encoder_attention_mask,
            lm_labels,
        )

    def check_prepare_lm_labels_via_shift_left(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):
        model = ProphetNetModel(config=config)
        model.to(torch_device)
        model.eval()

        # make sure that lm_labels are correctly padded from the right
        lm_labels.masked_fill_((lm_labels == self.decoder_start_token_id), self.eos_token_id)

        # add casaul pad token mask
        triangular_mask = torch.tril(lm_labels.new_ones(lm_labels.shape)).logical_not()
        lm_labels.masked_fill_(triangular_mask, self.pad_token_id)
        decoder_input_ids = model._shift_right(lm_labels)

        for i, (decoder_input_ids_slice, lm_labels_slice) in enumerate(zip(decoder_input_ids, lm_labels)):
            # first item
            self.parent.assertEqual(decoder_input_ids_slice[0].item(), self.decoder_start_token_id)
            if i < decoder_input_ids_slice.shape[-1]:
                if i < decoder_input_ids.shape[-1] - 1:
                    # items before diagonal
                    self.parent.assertListEqual(
                        decoder_input_ids_slice[1 : i + 1].tolist(), lm_labels_slice[:i].tolist()
                    )
                # pad items after diagonal
                if i < decoder_input_ids.shape[-1] - 2:
                    self.parent.assertListEqual(
                        decoder_input_ids_slice[i + 2 :].tolist(), lm_labels_slice[i + 1 : -1].tolist()
                    )
            else:
                # all items after square
                self.parent.assertListEqual(decoder_input_ids_slice[1:].tolist(), lm_labels_slice[:-1].tolist())

    def create_and_check_model(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):
        model = ProphetNetModel(config=config)
        model.to(torch_device)
        model.eval()
        result = model(
            input_ids=input_ids,
            decoder_input_ids=decoder_input_ids,
            attention_mask=attention_mask,
            decoder_attention_mask=decoder_attention_mask,
        )
        result = model(input_ids=input_ids, decoder_input_ids=decoder_input_ids)
        decoder_output = result.last_hidden_state
        decoder_past = result.past_key_values
        encoder_output = result.encoder_last_hidden_state

        self.parent.assertEqual(encoder_output.size(), (self.batch_size, self.encoder_seq_length, self.hidden_size))
        self.parent.assertEqual(decoder_output.size(), (self.batch_size, self.decoder_seq_length, self.hidden_size))
        # There should be `num_layers` key value embeddings stored in decoder_past
        self.parent.assertEqual(len(decoder_past), config.num_decoder_layers)
        # There should be a self attn key, a self attn value, a cross attn key and a cross attn value stored in each decoder_past tuple
        self.parent.assertEqual(len(decoder_past[0]), 2)  # cross-attention + uni-directional self-attention

    def create_and_check_with_lm_head(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):
        model = ProphetNetForConditionalGeneration(config=config).to(torch_device).eval()
        outputs = model(
            input_ids=input_ids,
            decoder_input_ids=decoder_input_ids,
            decoder_attention_mask=decoder_attention_mask,
            labels=lm_labels,
        )
        self.parent.assertEqual(len(outputs), 5)
        self.parent.assertEqual(outputs["logits"].size(), (self.batch_size, self.decoder_seq_length, self.vocab_size))
        self.parent.assertEqual(outputs["loss"].size(), ())

    def create_and_check_causal_lm_decoder(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):
        model = ProphetNetForCausalLM(config=config).to(torch_device).eval()
        outputs = model(
            input_ids=decoder_input_ids,
            attention_mask=decoder_attention_mask,
            labels=lm_labels,
        )
        self.parent.assertEqual(len(outputs), 4)
        self.parent.assertEqual(outputs["logits"].size(), (self.batch_size, self.decoder_seq_length, self.vocab_size))
        self.parent.assertEqual(outputs["loss"].size(), ())

    def create_and_check_generate_with_past_key_value_states(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):
        model = ProphetNetForConditionalGeneration(config=config).to(torch_device).eval()
        torch.manual_seed(0)
        output_without_past_cache = model.generate(
            input_ids[:1], num_beams=2, max_length=5, do_sample=True, use_cache=False
        )
        torch.manual_seed(0)
        output_with_past_cache = model.generate(input_ids[:1], num_beams=2, max_length=5, do_sample=True)
        self.parent.assertTrue(torch.all(output_with_past_cache == output_without_past_cache))

    def create_and_check_model_fp16_forward(
        self,
        config,
        input_ids,
        decoder_input_ids,
        attention_mask,
        decoder_attention_mask,
        lm_labels,
    ):

...[1375 characters omitted]...
_mask=attention_mask,
                decoder_attention_mask=decoder_attention_mask,
            )

            tied_model_result = tied_model(
                input_ids=input_ids,
                decoder_input_ids=decoder_input_ids,
                attention_mask=attention_mask,
                decoder_attention_mask=decoder_attention_mask,
            )

            # check that models has less parameters
            self.parent.assertLess(
                sum(p.numel() for p in tied_model.parameters()), sum(p.numel() for p in model.parameters())
            )
            random_slice_idx = ids_tensor((1,), model_result[0].shape[-1]).item()

            # check that outputs are equal
            self.parent.assertTrue(
                torch.allclose(
                    model_result[0][0, :, random_slice_idx], tied_model_result[0][0, :, random_slice_idx], atol=1e-4
                )
            )

            # check that outputs after saving and loading are equal
            with tempfile.TemporaryDirectory() as tmpdirname:
                tied_model.save_pretrained(tmpdirname)
                tied_model = model_class.from_pretrained(tmpdirname)
                tied_model.to(torch_device)
                tied_model.eval()

                # check that models has less parameters
                self.parent.assertLess(
                    sum(p.numel() for p in tied_model.parameters()), sum(p.numel() for p in model.parameters())
                )
                random_slice_idx = ids_tensor((1,), model_result[0].shape[-1]).item()

                tied_model_result = tied_model(
                    input_ids=input_ids,
                    decoder_input_ids=decoder_input_ids,
                    attention_mask=attention_mask,
                    decoder_attention_mask=decoder_attention_mask,
                )

                # check that outputs are equal
                self.parent.assertTrue(
                    torch.allclose(
                        model_result[0][0, :, random_slice_idx],
                        tied_model_result[0][0, :, random_slice_idx],
                        atol=1e-4,
                    )
                )

    def check_fast_integration(
        self,
        config,
        *args,
    ):
        input_ids = torch.tensor([[7, 4, 78, 0, 24, 52, 43]], device=torch_device, dtype=torch.long)
        decoder_input_ids = torch.tensor([[12, 62, 25, 11, 47, 15, 14]], device=torch_device, dtype=torch.long)
        attention_mask = torch.tensor([[1, 1, 1, 0, 1, 0, 0]], device=torch_device, dtype=torch.long)
        decoder_attention_mask = torch.tensor([[1, 1, 1, 0, 0, 1, 0]], device=torch_device, dtype=torch.long)
        lm_labels = torch.tensor([[62, 25, 11, 47, 15, 14, 24]], device=torch_device, dtype=torch.long)
        torch.manual_seed(0)
        config.ngram = 4
        model = ProphetNetForConditionalGeneration(config=config)
        model.to(torch_device)
        model.eval()
        with torch.no_grad():
            result = model(
                input_ids=input_ids,
                decoder_input_ids=decoder_input_ids,
                attention_mask=attention_mask,
                decoder_attention_mask=decoder_attention_mask,
                labels=lm_labels,
            )
        self.parent.assertTrue(torch.allclose(result.loss, torch.tensor(128.2925, device=torch_device), atol=1e-3))

        expected_logit_slice = torch.tensor(
            [-0.1565, 0.0418, 0.1207, 0.0030, 0.0665, 0.0467, 0.0412], device=torch_device
        )
        self.parent.assertTrue(torch.allclose(result.logits[0, :, 1], expected_logit_slice, atol=1e-3))

    def check_model_with_attn_mask(self, config, input_ids, decoder_input_ids, *args):
        model = ProphetNetModel(config=config)
        model.to(torch_device)
        model.eval()

        outputs_no_mask = model(input_ids=input_ids[:, :5], decoder_input_ids=decoder_input_ids[:, :5])
        attention_mask = torch.ones_like(input_ids)
        decoder_attention_mask = torch.ones_like(decoder_input_ids)

        attention_mask[:, 5:] = 0

        outputs_with_mask = model(
            input_ids=input_ids,
            attention_mask=attention_mask,
            decoder_input_ids=decoder_input_ids,
            decoder_attention_mask=decoder_attention_mask,
        )

        # check encoder
        self.parent.assertTrue(
            torch.allclose(
                outputs_no_mask.encoder_last_hidden_state[0, :, 0],
                outputs_with_mask.encoder_last_hidden_state[0, :5, 0],
                atol=1e-3,
            )
        )

        # check decoder
        # main stream
        self.parent.assertTrue(
            torch.allclose(
                outputs_no_mask.last_hidden_state[0, :, 0], outputs_with_mask.last_hidden_state[0, :5, 0], atol=1e-3
            )
        )
        # predict stream
        self.parent.assertTrue(
            torch.allclose(
                outputs_no_mask.last_hidden_state_ngram[0, :5, 0],
                outputs_with_mask.last_hidden_state_ngram[0, :5, 0],
                atol=1e-3,
            )
        )

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            decoder_input_ids,
            attention_mask,
            decoder_attention_mask,
            lm_labels,
        ) = config_and_inputs

        inputs_dict = {
            "input_ids": input_ids,
            "attention_mask": attention_mask,
            "decoder_input_ids": decoder_input_ids,
            "decoder_attention_mask": decoder_attention_mask,
            "use_cache": False,
        }
        return config, inputs_dict


class ProphetNetStandaloneDecoderModelTester:
    def __init__(
        self,
        parent,
        vocab_size=99,
        batch_size=13,
        hidden_size=16,
        encoder_seq_length=7,
        decoder_seq_length=7,
        # For common tests
43:class ProphetNetModelTester:
178:    def check_prepare_lm_labels_via_shift_left(
217:    def create_and_check_model(
247:    def create_and_check_with_lm_head(
267:    def create_and_check_causal_lm_decoder(
286:    def create_and_check_generate_with_past_key_value_states(
304:    def create_and_check_model_fp16_forward(
317:    def create_and_check_encoder_decoder_shared_weights(
397:    def check_fast_integration(
427:    def check_model_with_attn_mask(self, config, input_ids, decoder_input_ids, *args):
491:class ProphetNetStandaloneDecoderModelTester:
625:    def create_and_check_decoder_model_past(
661:    def create_and_check_decoder_model_attention_mask_past(
722:class ProphetNetStandaloneEncoderModelTester:
844:class ProphetNetModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
857:    def test_config(self):
860:    def test_model(self):
864:    def test_lm_model(self):
868:    def test_only_decoder_causal_model(self):
872:    def test_fast_integration(self):
876:    def test_shared_weights(self):
880:    def test_shift_labels_via_shift_left(self):
884:    def test_decoder_model_generate(self):
888:    def test_attn_mask_model(self):
892:    def test_config_save(self):
902:    def test_fp16_forward(self):
907:    def test_attention_outputs(self):
1016:class ProphetNetStandaloneDecoderModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
1029:    def test_config(self):
1032:    def test_decoder_model_past(self):
1036:    def test_decoder_model_attn_mask_past(self):
1042:class ProphetNetStandaloneEncoderModelTest(ModelTesterMixin, unittest.TestCase):
1054:    def test_config(self):
1059:class ProphetNetModelIntegrationTest(unittest.TestCase):
1061:    def test_pretrained_checkpoint_hidden_states(self):
1138:    def test_cnndm_inference(self):
1181:    def test_question_gen_inference(self):
2026-12-23 06:25:59.908103: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:26:00.733085: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:26:00.738129: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:26:02.222442: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
/testbed/src/transformers/__init__.py 1.7.1
src/transformers/models/xlm_prophetnet/modeling_xlm_prophetnet.py
src/transformers/models/xlm_prophetnet/__init__.py
src/transformers/models/xlm_prophetnet/tokenization_xlm_prophetnet.py
src/transformers/models/xlm_prophetnet/configuration_xlm_prophetnet.py
src/transformers/models/auto/tokenization_auto.py
src/transformers/models/auto/modeling_auto.py
src/transformers/models/auto/configuration_auto.py
src/transformers/models/prophetnet/tokenization_prophetnet.py
src/transformers/models/prophetnet/modeling_prophetnet.py
src/transformers/models/prophetnet/__init__.py
src/transformers/models/prophetnet/configuration_prophetnet.py
src/transformers/models/prophetnet/convert_prophetnet_original_pytorch_checkpoint_to_pytorch.py
src/transformers/utils/dummy_pt_objects.py
src/transformers/utils/dummy_sentencepiece_objects.py
src/transformers/__init__.py
tests/test_modeling_encoder_decoder.py
tests/test_modeling_prophetnet.py
tests/test_modeling_xlm_prophetnet.py
tests/test_tokenization_xlm_prophetnet.py
tests/test_tokenization_prophetnet.py

~~~

**Result 5**

~~~
exit code 0, 0.1s
    def create_and_check_decoder_model_past(
        self,
        config,
        input_ids,
        attention_mask,
        lm_labels,
    ):
        config.use_cache = True
        model = ProphetNetDecoder(config=config).to(torch_device).eval()
        # first forward pass
        outputs = model(input_ids, use_cache=True)
        outputs_use_cache_conf = model(input_ids)
        outputs_no_past = model(input_ids, use_cache=False)

        self.parent.assertTrue(len(outputs) == len(outputs_use_cache_conf))
        self.parent.assertTrue(len(outputs) == len(outputs_no_past) + 1)

        past_key_values = outputs["past_key_values"]

        # create hypothetical next token and extent to next_input_ids
        next_tokens = ids_tensor((self.batch_size, 1), config.vocab_size)

        # append to next input_ids and
        next_input_ids = torch.cat([input_ids, next_tokens], dim=-1)

        output_from_no_past = model(next_input_ids)["last_hidden_state"]
        output_from_past = model(next_tokens, past_key_values=past_key_values)["last_hidden_state"]

        # select random slice
        random_slice_idx = ids_tensor((1,), output_from_past.shape[-1]).item()
        output_from_no_past_slice = output_from_no_past[:, next_input_ids.shape[-1] - 1, random_slice_idx].detach()
        output_from_past_slice = output_from_past[:, 0, random_slice_idx].detach()

        # test that outputs are equal for slice
        assert torch.allclose(output_from_past_slice, output_from_no_past_slice, atol=1e-3)

    def create_and_check_decoder_model_attention_mask_past(
        self,
        config,
        input_ids,
        attention_mask,
        lm_labels,
    ):
        model = ProphetNetDecoder(config=config).to(torch_device).eval()

        # create attention mask
        attn_mask = torch.ones(input_ids.shape, dtype=torch.long, device=torch_device)

        half_seq_length = input_ids.shape[-1] // 2
        attn_mask[:, half_seq_length:] = 0

        # first forward pass
        past_key_values = model(input_ids, attention_mask=attn_mask, use_cache=True)["past_key_values"]

        # create hypothetical next token and extent to next_input_ids
        next_tokens = ids_tensor((self.batch_size, 1), config.vocab_size)

        # change a random masked slice from input_ids
        random_seq_idx_to_change = ids_tensor((1,), half_seq_length).item() + 1
        random_other_next_tokens = ids_tensor((self.batch_size, 1), config.vocab_size).squeeze(-1)
        input_ids[:, -random_seq_idx_to_change] = random_other_next_tokens

        # append to next input_ids and attn_mask
        next_input_ids = torch.cat([input_ids, next_tokens], dim=-1)
        attn_mask = torch.cat(
            [attn_mask, torch.ones((attn_mask.shape[0], 1), dtype=torch.long, device=torch_device)],
            dim=1,
        )

        # get two different outputs
        output_from_no_past = model(next_input_ids)["last_hidden_state"]
        output_from_past = model(next_tokens, past_key_values=past_key_values)["last_hidden_state"]

        # select random slice
        random_slice_idx = ids_tensor((1,), output_from_past.shape[-1]).item()
        output_from_no_past_slice = output_from_no_past[:, next_input_ids.shape[-1] - 1, random_slice_idx].detach()
        output_from_past_slice = output_from_past[:, 0, random_slice_idx].detach()

        # test that outputs are equal for slice
        assert torch.allclose(output_from_past_slice, output_from_no_past_slice, atol=1e-2)

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        (
            config,
            input_ids,
            attention_mask,
            lm_labels,
        ) = config_and_inputs

        inputs_dict = {
            "input_ids": input_ids,
            "attention_mask": attention_mask,
        }
        return config, inputs_dict


class ProphetNetStandaloneEncoderModelTester:
    def __init__(
        self,
        parent,
        vocab_size=99,
        batch_size=13,
        hidden_size=16,
        encoder_seq_length=7,
        decoder_seq_length=7,
        # For common tests
        is_training=True,
        is_decoder=False,
        use_attention_mask=True,
        add_cross_attention=False,
        use_cache=False,
        use_labels=True,
        decoder_start_token_id=0,
        encoder_ffn_dim=32,
        num_encoder_layers=4,
        num_encoder_attention_heads=4,
        decoder_ffn_dim=32,
        num_decoder_layers=4,
        num_decoder_attention_heads=4,
        max_position_embeddings=30,
        return config, inputs_dict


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

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_lm_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_with_lm_head(*config_and_inputs)

    def test_only_decoder_causal_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_causal_lm_decoder(*config_and_inputs)

    def test_fast_integration(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_fast_integration(*config_and_inputs)

    def test_shared_weights(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_encoder_decoder_shared_weights(*config_and_inputs)

    def test_shift_labels_via_shift_left(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_prepare_lm_labels_via_shift_left(*config_and_inputs)

    def test_decoder_model_generate(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_generate_with_past_key_value_states(*config_and_inputs)

    def test_attn_mask_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_model_with_attn_mask(*config_and_inputs)

    def test_config_save(self):
        config = self.model_tester.prepare_config_and_inputs()[0]
        config.add_cross_attention = False
        with tempfile.TemporaryDirectory() as tmp_dirname:
            config.save_pretrained(tmp_dirname)
            config = ProphetNetConfig.from_pretrained(tmp_dirname)

        self.assertFalse(config.add_cross_attention)

    @unittest.skipIf(torch_device == "cpu", "Cant do half precision")
    def test_fp16_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model_fp16_forward(*config_and_inputs)

    # methods overwrite method in `test_modeling_common.py`
    def test_attention_outputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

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
            attentions = outputs.encoder_attentions if config.is_encoder_decoder else outputs.attentions
            self.assertEqual(len(attentions), self.model_tester.num_hidden_layers)

            # check that output_attentions also work using config
            del inputs_dict["output_attentions"]
            config.output_attentions = True
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))
            attentions = outputs.encoder_attentions if config.is_encoder_decoder else outputs.attentions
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

            correct_outlen = 7

            # loss is at first position
            if "labels" in inputs_dict:
                correct_outlen += 1  # loss is added to beginning

            self.assertEqual(out_len, correct_outlen)


~~~

**Solver note**

~~~
The loss code has a second problem: logits and targets are laid out in different orders, so flattened pairs misalign for batches above 1. I'm writing the tests first.


~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "        self.parent.assertTrue(torch.allclose(result.loss, torch.tensor(128.2925, device=torch_device), atol=1e-3))",
 "new": "        # mean over 7 labels * 4 ngrams (the summed loss is 128.2925)\n        self.parent.assertTrue(torch.allclose(result.loss, torch.tensor(4.5819, device=torch_device), atol=1e-3))"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "    def check_model_with_attn_mask(self, config, input_ids, decoder_input_ids, *args):",
 "new": "    def check_loss(self, config, input_ids, lm_labels, disable_ngram_loss, eps=0.0):\n        config.disable_ngram_loss = disable_ngram_loss\n        config.eps = eps\n\n        for model_class in (\n            ProphetNetForConditionalGeneration,\n            ProphetNetForCausalLM,\n            XLMProphetNetForConditionalGeneration,\n            XLMProphetNetForCausalLM,\n        ):\n            model = model_class(config=copy.deepcopy(config)).to(torch_device).eval()\n            model_input_ids = input_ids\n            if \"CausalLM\" in model_class.__name__:\n                model_input_ids = ids_tensor(lm_labels.shape, self.vocab_size)\n            with torch.no_grad():\n                result = model(input_ids=model_input_ids, labels=lm_labels)\n\n            # every prediction stream is compared to the same labels\n            streams = [result.logits]\n            if not disable_ngram_loss and config.ngram > 1:\n                streams += list(result.logits_ngram.unbind(1))\n            logits = torch.cat([stream.reshape(-1, self.vocab_size) for stream in streams])\n            labels = lm_labels.reshape(-1).repeat(len(streams))\n\n            expected_loss = torch.nn.CrossEntropyLoss()(logits, labels)\n            if eps > 0.0:\n                smooth_loss = -logits.log_softmax(-1)[labels != -100].mean()\n                expected_loss = (1.0 - eps) * expected_loss + eps * smooth_loss\n            self.parent.assertTrue(torch.allclose(result.loss, expected_loss, atol=1e-4), model_class.__name__)\n\n    def check_model_with_attn_mask(self, config, input_ids, decoder_input_ids, *args):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "    def test_shared_weights(self):\n        config_and_inputs",
 "new": "    def test_loss_matches_cross_entropy(self):\n        config, input_ids, _, _, _, lm_labels = self.model_tester.prepare_config_and_inputs()\n        # labels equal to `pad_token_id` count, only -100 is ignored\n        lm_labels[:, -3] = config.pad_token_id\n        masked_labels = lm_labels.clone()\n        masked_labels[:, -2:] = -100\n\n        for disable_ngram_loss in (True, False):\n            for ngram in (1, 2, 3):\n                for batch_size in (1, self.model_tester.batch_size):\n                    for labels in (lm_labels, masked_labels):\n                        for eps in (0.0, 0.1):\n                            with self.subTest(\n                                disable_ngram_loss=disable_ngram_loss, ngram=ngram, batch_size=batch_size, eps=eps\n                            ):\n                                config.ngram = ngram\n                                self.model_tester.check_loss(\n                                    config, input_ids[:batch_size], labels[:batch_size], disable_ngram_loss, eps\n                                )\n\n    def test_shared_weights(self):\n        config_and_inputs"
}
~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_modeling_prophetnet.py",
 "old": "        ProphetNetTokenizer,\n    )",
 "new": "        ProphetNetTokenizer,\n        XLMProphetNetForCausalLM,\n        XLMProphetNetForConditionalGeneration,\n    )"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
Edited /testbed/tests/test_modeling_prophetnet.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_modeling_prophetnet.py -k \"loss_matches or fast_integration\" 2>&1 | grep -v Warn | tail -40",
 "timeout_s": 900
}
~~~

#### 11. bash

~~~
cd /testbed; grep -rn "def label_smoothed_nll_loss" -A22 examples/seq2seq/utils.py; sed -n 1925,1940p src/transformers/models/prophetnet/modeling_prophetnet.py
~~~

**Result 10**

~~~
exit code 0, 6.9s
self = <tests.test_modeling_prophetnet.ProphetNetModelTest testMethod=test_loss_matches_cross_entropy>

    def test_loss_matches_cross_entropy(self):
        config, input_ids, _, _, _, lm_labels = self.model_tester.prepare_config_and_inputs()
        # labels equal to `pad_token_id` count, only -100 is ignored
        lm_labels[:, -3] = config.pad_token_id
        masked_labels = lm_labels.clone()
        masked_labels[:, -2:] = -100

        for disable_ngram_loss in (True, False):
            for ngram in (1, 2, 3):
                for batch_size in (1, self.model_tester.batch_size):
                    for labels in (lm_labels, masked_labels):
                        for eps in (0.0, 0.1):
                            with self.subTest(
                                disable_ngram_loss=disable_ngram_loss, ngram=ngram, batch_size=batch_size, eps=eps
                            ):
                                config.ngram = ngram
>                               self.model_tester.check_loss(
                                    config, input_ids[:batch_size], labels[:batch_size], disable_ngram_loss, eps
                                )

tests/test_modeling_prophetnet.py:925:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
tests/test_modeling_prophetnet.py:458: in check_loss
    self.parent.assertTrue(torch.allclose(result.loss, expected_loss, atol=1e-4), model_class.__name__)
E   AssertionError: False is not true : ProphetNetForConditionalGeneration
=============================== warnings summary ===============================
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
    if not hasattr(tensorboard, '__version__') or LooseVersion(tensorboard.__version__) < LooseVersion('1.15'):

../usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52
    return torch._C._cuda_getDeviceCount() > 0

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_modeling_prophetnet.py::ProphetNetModelTest::test_fast_integration
FAILED tests/test_modeling_prophetnet.py::ProphetNetModelTest::test_loss_matches_cross_entropy
2 failed, 94 deselected, 3 warnings in 0.55s

~~~

**Result 11**

~~~
exit code 0, 0.3s
35:def label_smoothed_nll_loss(lprobs, target, epsilon, ignore_index=-100):
36-    """From fairseq"""
37-    if target.dim() == lprobs.dim() - 1:
38-        target = target.unsqueeze(-1)
39-    nll_loss = -lprobs.gather(dim=-1, index=target)
40-    smooth_loss = -lprobs.sum(dim=-1, keepdim=True)
41-    if ignore_index is not None:
42-        pad_mask = target.eq(ignore_index)
43-        nll_loss.masked_fill_(pad_mask, 0.0)
44-        smooth_loss.masked_fill_(pad_mask, 0.0)
45-    else:
46-        nll_loss = nll_loss.squeeze(-1)
47-        smooth_loss = smooth_loss.squeeze(-1)
48-
49-    nll_loss = nll_loss.sum()  # mean()? Scared to break other math.
50-    smooth_loss = smooth_loss.sum()
51-    eps_i = epsilon / lprobs.size(-1)
52-    loss = (1.0 - epsilon) * nll_loss + eps_i * smooth_loss
53-    return loss, nll_loss
54-
55-
56-def lmap(f: Callable, x: Iterable) -> List:
57-    """list(map(f, x))"""
            decoding (see :obj:`past_key_values`).

            - 1 for tokens that are **not masked**,
            - 0 for tokens that are **masked**.

        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`):
            Labels for computing the left-to-right language modeling loss (next word prediction). Indices should be in
            ``[-100, 0, ..., config.vocab_size]`` (see ``input_ids`` docstring) Tokens with indices set to ``-100`` are
            ignored (masked), the loss is only computed for the tokens with labels n ``[0, ..., config.vocab_size]``

        Returns:

        Example::

            >>> from transformers import ProphetNetTokenizer, ProphetNetForCausalLM
            >>> import torch

~~~

**Assistant**

~~~
Both tests fail for the issue's reason. The two `_compute_loss` copies are identical, so the same edit covers both.
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "    def _compute_loss(self, logits, labels):\n        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)\n\n        for i in range(self.config.ngram):\n            if i > 0 and self.disable_ngram_loss:\n                break\n            expend_targets[i, :, :] = labels\n",
 "new": "    def _compute_loss(self, logits, labels, ignore_index=-100):\n        # same layout as `logits`: (batch_size, ngram, sequence_length)\n        expend_targets = labels.new_zeros(labels.size(0), self.config.ngram, labels.size(1)).fill_(ignore_index)\n\n        for i in range(self.config.ngram):\n            if i > 0 and self.disable_ngram_loss:\n                break\n            expend_targets[:, i, :] = labels\n",
 "replace_all": true
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (2 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/models/prophetnet/modeling_prophetnet.py",
 "old": "        loss = F.nll_loss(lprobs, expend_targets.view(-1), reduction=\"sum\")\n\n        if self.config.eps > 0.0:\n            smooth_loss = -lprobs.sum(dim=-1, keepdim=True)\n            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)\n            smooth_loss = smooth_loss[non_pad_mask]\n            smooth_loss = smooth_loss.sum()\n",
 "new": "        loss = F.nll_loss(lprobs, expend_targets.view(-1), ignore_index=ignore_index, reduction=\"mean\")\n\n        if self.config.eps > 0.0:\n            smooth_loss = -lprobs.sum(dim=-1, keepdim=True)\n            non_masked_tokens = expend_targets.ne(ignore_index).view(-1)\n            smooth_loss = smooth_loss[non_masked_tokens]\n            smooth_loss = smooth_loss.mean()\n",
 "replace_all": true
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/models/prophetnet/modeling_prophetnet.py (2 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_modeling_prophetnet.py tests/test_modeling_xlm_prophetnet.py tests/test_modeling_encoder_decoder.py -k \"not Bert2Bert\" 2>&1 | tail -15; git diff src; black --check -l 119 --target-version py35 src/transformers/models/prophetnet tests/test_modeling_prophetnet.py; flake8 src/transformers/models/prophetnet tests/test_modeling_prophetnet.py; python utils/check_copies.py",
 "timeout_s": 1800
}
~~~

**Result 14**

~~~
exit code 0, 34.6s
............s.............s................................s............ [ 46%]
............s........ssssss........s..........ss..........s..........s.. [ 92%]
........s..                                                              [100%]
=============================== warnings summary ===============================
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
  /usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3: DeprecationWarning: distutils Version classes are deprecated. Use packaging.version instead.
    if not hasattr(tensorboard, '__version__') or LooseVersion(tensorboard.__version__) < LooseVersion('1.15'):

../usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52
  /usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
    return torch._C._cuda_getDeviceCount() > 0

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
139 passed, 16 skipped, 1 deselected, 3 warnings in 28.34s
diff --git a/src/transformers/models/prophetnet/modeling_prophetnet.py b/src/transformers/models/prophetnet/modeling_prophetnet.py
index 7117a5c8..35021306 100644
--- a/src/transformers/models/prophetnet/modeling_prophetnet.py
+++ b/src/transformers/models/prophetnet/modeling_prophetnet.py
@@ -1793,13 +1793,14 @@ class ProphetNetForConditionalGeneration(ProphetNetPreTrainedModel):
                 encoder_attentions=outputs.encoder_attentions,
             )

-    def _compute_loss(self, logits, labels):
-        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
+    def _compute_loss(self, logits, labels, ignore_index=-100):
+        # same layout as `logits`: (batch_size, ngram, sequence_length)
+        expend_targets = labels.new_zeros(labels.size(0), self.config.ngram, labels.size(1)).fill_(ignore_index)

         for i in range(self.config.ngram):
             if i > 0 and self.disable_ngram_loss:
                 break
-            expend_targets[i, :, :] = labels
+            expend_targets[:, i, :] = labels

         lprobs = F.log_softmax(
             logits.view(-1, logits.size(-1)),
@@ -1807,13 +1808,13 @@ class ProphetNetForConditionalGeneration(ProphetNetPreTrainedModel):
             dtype=torch.float32,
         )

-        loss = F.nll_loss(lprobs, expend_targets.view(-1), reduction="sum")
+        loss = F.nll_loss(lprobs, expend_targets.view(-1), ignore_index=ignore_index, reduction="mean")

         if self.config.eps > 0.0:
             smooth_loss = -lprobs.sum(dim=-1, keepdim=True)
-            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
-            smooth_loss = smooth_loss[non_pad_mask]
-            smooth_loss = smooth_loss.sum()
+            non_masked_tokens = expend_targets.ne(ignore_index).view(-1)
+            smooth_loss = smooth_loss[non_masked_tokens]
+            smooth_loss = smooth_loss.mean()

             eps_i = self.config.eps / lprobs.size(-1)
             loss = (1.0 - self.config.eps) * loss + eps_i * smooth_loss
@@ -2010,13 +2011,14 @@ class ProphetNetForCausalLM(ProphetNetPreTrainedModel):
                 cross_attentions=outputs.cross_attentions,
             )

-    def _compute_loss(self, logits, labels):
-        expend_targets = labels.new_zeros(self.config.ngram, labels.size(0), labels.size(1)).fill_(self.padding_idx)
+    def _compute_loss(self, logits, labels, ignore_index=-100):
+        # same layout as `logits`: (batch_size, ngram, sequence_length)
+        expend_targets = labels.new_zeros(labels.size(0), self.config.ngram, labels.size(1)).fill_(ignore_index)

         for i in range(self.config.ngram):
             if i > 0 and self.disable_ngram_loss:
                 break
-            expend_targets[i, :, :] = labels
+            expend_targets[:, i, :] = labels

         lprobs = F.log_softmax(
             logits.view(-1, logits.size(-1)),
@@ -2024,13 +2026,13 @@ class ProphetNetForCausalLM(ProphetNetPreTrainedModel):
             dtype=torch.float32,
         )

-        loss = F.nll_loss(lprobs, expend_targets.view(-1), reduction="sum")
+        loss = F.nll_loss(lprobs, expend_targets.view(-1), ignore_index=ignore_index, reduction="mean")

         if self.config.eps > 0.0:
             smooth_loss = -lprobs.sum(dim=-1, keepdim=True)
-            non_pad_mask = expend_targets.ne(self.padding_idx).view(-1)
-            smooth_loss = smooth_loss[non_pad_mask]
-            smooth_loss = smooth_loss.sum()
+            non_masked_tokens = expend_targets.ne(ignore_index).view(-1)
+            smooth_loss = smooth_loss[non_masked_tokens]
+            smooth_loss = smooth_loss.mean()

             eps_i = self.config.eps / lprobs.size(-1)
             loss = (1.0 - self.config.eps) * loss + eps_i * smooth_loss
/bin/bash: black: command not found
/bin/bash: flake8: command not found

~~~

**Assistant**

~~~
With `disable_ngram_loss=True`, the ProphetNet loss now equals plain `CrossEntropyLoss()` on `logits` and `labels`. **One existing test needs its expected value updated:** `test_fast_integration` hard-codes the old summed loss of 128.2925, so it fails unchanged against this patch. The new value is the mean, 128.2925 / 28 ≈ 4.5819 (7 labels × 4 n-grams).

The fix is in `_compute_loss` in `src/transformers/models/prophetnet/modeling_prophetnet.py`. It applies to `ProphetNetForConditionalGeneration` and `ProphetNetForCausalLM`, and the XLM versions inherit it.

- **Disabled n-gram streams are now ignored:** their targets were filled with the pad token id, which still counted towards the loss. They are now filled with `-100`. Label smoothing uses the same rule, so only `-100` labels are skipped, as the docs say.
- **Batches larger than 1 now line up:** the logits are ordered batch first, but the targets were ordered n-gram first, so predictions were compared with the wrong labels. The issue doesn't mention this, but `disable_ngram_loss` would have stayed wrong for real batches without it.
- **The loss is now a mean, not a sum:** the issue asks for this so losses can be compared with other models. The issue's script uses `CrossEntropyLoss(reduction='sum')`, so it needs the default reduction to match.

**Effect on training:** loss values and gradients are now much smaller than before, so anyone who tuned a learning rate against the summed loss may need to retune it.

I updated that expected value and added `test_loss_matches_cross_entropy`. It covers all four model classes, with n-gram loss on and off, n-gram sizes 1–3, single and larger batches, `-100` and pad labels, and label smoothing. Both tests failed before the fix.

The ProphetNet, XLM-ProphetNet and encoder-decoder tests now pass, apart from the skipped ones (such as the slow tests that need pretrained checkpoints) and one Bert2Bert test I left out. I couldn't run the issue's own script because there is no network to download the checkpoint, and `black` and `flake8` aren't installed here.
~~~

Session completed.
