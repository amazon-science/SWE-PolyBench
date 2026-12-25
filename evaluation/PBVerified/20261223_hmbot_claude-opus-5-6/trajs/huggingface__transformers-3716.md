# huggingface__transformers-3716

Local evaluation result: resolved.

Submitted patch SHA-256: `5b3a21559620d8319e6dc379111185f91b5ed8c4a87fd2eea6a1c7c48e758940`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; cat src/transformers/modeling_transfo_xl_utilities.py; grep -n "ProjectedAdaptiveLogSoftmax\|\.crit\b\|crit(" -r src tests examples templates | head -50
~~~

**Result 1**

~~~
exit code 0, 0.6s
f8208fa4 Correct transformers-cli env call
6435b9f9 Updating the TensorFlow models to work as expected with tokenizers v3.0.0 (#3684)
500aa123 close #3699
# coding=utf-8
# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.
# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.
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
""" Utilities for PyTorch Transformer XL model.
    Directly adapted from https://github.com/kimiyoung/transformer-xl.
"""


import torch
import torch.nn as nn
import torch.nn.functional as F


# CUDA_MAJOR = int(torch.version.cuda.split('.')[0])
# CUDA_MINOR = int(torch.version.cuda.split('.')[1])


class ProjectedAdaptiveLogSoftmax(nn.Module):
    def __init__(self, n_token, d_embed, d_proj, cutoffs, div_val=1, keep_order=False):
        super().__init__()

        self.n_token = n_token
        self.d_embed = d_embed
        self.d_proj = d_proj

        self.cutoffs = cutoffs + [n_token]
        self.cutoff_ends = [0] + self.cutoffs
        self.div_val = div_val

        self.shortlist_size = self.cutoffs[0]
        self.n_clusters = len(self.cutoffs) - 1
        self.head_size = self.shortlist_size + self.n_clusters

        if self.n_clusters > 0:
            self.cluster_weight = nn.Parameter(torch.zeros(self.n_clusters, self.d_embed))
            self.cluster_bias = nn.Parameter(torch.zeros(self.n_clusters))

        self.out_layers = nn.ModuleList()
        self.out_projs = nn.ParameterList()

        if div_val == 1:
            for i in range(len(self.cutoffs)):
                if d_proj != d_embed:
                    self.out_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_embed)))
                else:
                    self.out_projs.append(None)

            self.out_layers.append(nn.Linear(d_embed, n_token))
        else:
            for i in range(len(self.cutoffs)):
                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                d_emb_i = d_embed // (div_val ** i)

                self.out_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_emb_i)))

                self.out_layers.append(nn.Linear(d_emb_i, r_idx - l_idx))

        self.keep_order = keep_order

    def _compute_logit(self, hidden, weight, bias, proj):
        if proj is None:
            logit = F.linear(hidden, weight, bias=bias)
        else:
            # if CUDA_MAJOR <= 9 and CUDA_MINOR <= 1:
            proj_hid = F.linear(hidden, proj.t().contiguous())
            logit = F.linear(proj_hid, weight, bias=bias)
            # else:
            #     logit = torch.einsum('bd,de,ev->bv', (hidden, proj, weight.t()))
            #     if bias is not None:
            #         logit = logit + bias

        return logit

    def forward(self, hidden, labels=None, keep_order=False):
        """
            Params:
                hidden :: [len*bsz x d_proj]
                labels :: [len*bsz]
            Return:
                if labels is None:
                    out :: [len*bsz x n_tokens] log probabilities of tokens over the vocabulary
                else:
                    out :: [len*bsz] Negative log likelihood
            We could replace this implementation by the native PyTorch one
            if their's had an option to set bias on all clusters in the native one.
            here: https://github.com/pytorch/pytorch/blob/dbe6a7a9ff1a364a8706bf5df58a1ca96d2fd9da/torch/nn/modules/adaptive.py#L138
        """

        if labels is not None:
            labels = labels.view(-1)
            if hidden.size(0) != labels.size(0):
                raise RuntimeError("Input and labels should have the same size " "in the batch dimension.")

        if self.n_clusters == 0:
            logit = self._compute_logit(hidden, self.out_layers[0].weight, self.out_layers[0].bias, self.out_projs[0])
            if labels is not None:
                out = -F.log_softmax(logit, dim=-1).gather(1, labels.unsqueeze(1)).squeeze(1)
            else:
                out = F.log_softmax(logit, dim=-1)
        else:
            # construct weights and biases
            weights, biases = [], []
            for i in range(len(self.cutoffs)):
                if self.div_val == 1:
                    l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                    weight_i = self.out_layers[0].weight[l_idx:r_idx]
                    bias_i = self.out_layers[0].bias[l_idx:r_idx]
                else:
                    weight_i = self.out_layers[i].weight
                    bias_i = self.out_layers[i].bias

                if i == 0:
                    weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)
                    bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)

                weights.append(weight_i)
                biases.append(bias_i)

            head_weight, head_bias, head_proj = weights[0], biases[0], self.out_projs[0]

            head_logit = self._compute_logit(hidden, head_weight, head_bias, head_proj)
            head_logprob = F.log_softmax(head_logit, dim=1)

            if labels is None:
                out = hidden.new_empty((head_logit.size(0), self.n_token))
            else:
                out = torch.zeros_like(labels, dtype=hidden.dtype, device=hidden.device)

            offset = 0
            cutoff_values = [0] + self.cutoffs
            for i in range(len(cutoff_values) - 1):
                l_idx, r_idx = cutoff_values[i], cutoff_values[i + 1]

                if labels is not None:
                    mask_i = (labels >= l_idx) & (labels < r_idx)
                    indices_i = mask_i.nonzero().squeeze()

                    if indices_i.numel() == 0:
                        continue

                    target_i = labels.index_select(0, indices_i) - l_idx
                    head_logprob_i = head_logprob.index_select(0, indices_i)
                    hidden_i = hidden.index_select(0, indices_i)
                else:
                    hidden_i = hidden

                if i == 0:
                    if labels is not None:
                        logprob_i = head_logprob_i.gather(1, target_i[:, None]).squeeze(1)
                    else:
                        out[:, : self.cutoffs[0]] = head_logprob[:, : self.cutoffs[0]]
                else:
                    weight_i, bias_i, proj_i = weights[i], biases[i], self.out_projs[i]

                    tail_logit_i = self._compute_logit(hidden_i, weight_i, bias_i, proj_i)
                    tail_logprob_i = F.log_softmax(tail_logit_i, dim=1)
                    cluster_prob_idx = self.cutoffs[0] + i - 1  # No probability for the head cluster
                    if labels is not None:
                        logprob_i = head_logprob_i[:, cluster_prob_idx] + tail_logprob_i.gather(
                            1, target_i[:, None]
                        ).squeeze(1)
                    else:
                        logprob_i = head_logprob[:, cluster_prob_idx, None] + tail_logprob_i
                        out[:, l_idx:r_idx] = logprob_i

                if labels is not None:
                    if (hasattr(self, "keep_order") and self.keep_order) or keep_order:
                        out.index_copy_(0, indices_i, -logprob_i)
                    else:
                        out[offset : offset + logprob_i.size(0)].copy_(-logprob_i)
                    offset += logprob_i.size(0)

        return out

    def log_prob(self, hidden):
        r""" Computes log probabilities for all :math:`n\_classes`
        From: https://github.com/pytorch/pytorch/blob/master/torch/nn/modules/adaptive.py
        Args:
            hidden (Tensor): a minibatch of examples
        Returns:
            log-probabilities of for each class :math:`c`
            in range :math:`0 <= c <= n\_classes`, where :math:`n\_classes` is a
            parameter passed to ``AdaptiveLogSoftmaxWithLoss`` constructor.
        Shape:
            - Input: :math:`(N, in\_features)`
            - Output: :math:`(N, n\_classes)`
        """
        if self.n_clusters == 0:
            logit = self._compute_logit(hidden, self.out_layers[0].weight, self.out_layers[0].bias, self.out_projs[0])
            return F.log_softmax(logit, dim=-1)
        else:
            # construct weights and biases
            weights, biases = [], []
            for i in range(len(self.cutoffs)):
                if self.div_val == 1:
                    l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                    weight_i = self.out_layers[0].weight[l_idx:r_idx]
                    bias_i = self.out_layers[0].bias[l_idx:r_idx]
                else:
                    weight_i = self.out_layers[i].weight
                    bias_i = self.out_layers[i].bias

                if i == 0:
                    weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)
                    bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)

                weights.append(weight_i)
                biases.append(bias_i)

            head_weight, head_bias, head_proj = weights[0], biases[0], self.out_projs[0]
            head_logit = self._compute_logit(hidden, head_weight, head_bias, head_proj)

            out = hidden.new_empty((head_logit.size(0), self.n_token))
            head_logprob = F.log_softmax(head_logit, dim=1)

            cutoff_values = [0] + self.cutoffs
            for i in range(len(cutoff_values) - 1):
                start_idx, stop_idx = cutoff_values[i], cutoff_values[i + 1]

                if i == 0:
                    out[:, : self.cutoffs[0]] = head_logprob[:, : self.cutoffs[0]]
                else:
                    weight_i, bias_i, proj_i = weights[i], biases[i], self.out_projs[i]

                    tail_logit_i = self._compute_logit(hidden, weight_i, bias_i, proj_i)
                    tail_logprob_i = F.log_softmax(tail_logit_i, dim=1)

                    logprob_i = head_logprob[:, -i] + tail_logprob_i
                    out[:, start_idx, stop_idx] = logprob_i

            return out
src/transformers/modeling_tf_transfo_xl.py:770:        self.crit = TFAdaptiveSoftmaxMask(
src/transformers/modeling_tf_transfo_xl.py:777:        if len(self.crit.out_layers) > 0:
src/transformers/modeling_tf_transfo_xl.py:778:            return self.crit.out_layers[-1]
src/transformers/modeling_tf_transfo_xl.py:850:        softmax_output = self.crit([pred_hid, labels], training=training)
src/transformers/modeling_transfo_xl.py:30:from .modeling_transfo_xl_utilities import ProjectedAdaptiveLogSoftmax
src/transformers/modeling_transfo_xl.py:51:                "transformer/adaptive_softmax/cutoff_0/cluster_W": model.crit.cluster_weight,
src/transformers/modeling_transfo_xl.py:52:                "transformer/adaptive_softmax/cutoff_0/cluster_b": model.crit.cluster_bias,
src/transformers/modeling_transfo_xl.py:56:            zip(model.crit.out_layers, model.crit.out_projs, config.tie_projs)
src/transformers/modeling_transfo_xl.py:486:        elif classname.find("ProjectedAdaptiveLogSoftmax") != -1:
src/transformers/modeling_transfo_xl.py:817:        self.crit = ProjectedAdaptiveLogSoftmax(
src/transformers/modeling_transfo_xl.py:829:            for i in range(len(self.crit.out_layers)):
src/transformers/modeling_transfo_xl.py:830:                self._tie_or_clone_weights(self.crit.out_layers[i], self.transformer.word_emb.emb_layers[i])
src/transformers/modeling_transfo_xl.py:835:                        self.crit.out_projs[i] = nn.Parameter(self.transformer.word_emb.emb_projs[0].clone())
src/transformers/modeling_transfo_xl.py:837:                        self.crit.out_projs[i] = self.transformer.word_emb.emb_projs[0]
src/transformers/modeling_transfo_xl.py:840:                        self.crit.out_projs[i] = nn.Parameter(self.transformer.word_emb.emb_projs[i].clone())
src/transformers/modeling_transfo_xl.py:842:                        self.crit.out_projs[i] = self.transformer.word_emb.emb_projs[i]
src/transformers/modeling_transfo_xl.py:907:        softmax_output = self.crit(pred_hid.view(-1, pred_hid.size(-1)), labels)
src/transformers/modeling_transfo_xl.py:923:            return self.crit.out_layers[-1]
src/transformers/modeling_transfo_xl_utilities.py:30:class ProjectedAdaptiveLogSoftmax(nn.Module):

~~~

#### 2. bash

~~~
cd /testbed && sed -n 590,1000p src/transformers/modeling_transfo_xl.py; cat tests/test_modeling_transfo_xl.py
~~~

**Result 2**

~~~
exit code 0, 0.3s
                        config.d_model,
                        config.d_head,
                        config.d_inner,
                        config.dropout,
                        tgt_len=config.tgt_len,
                        ext_len=config.ext_len,
                        mem_len=config.mem_len,
                        dropatt=config.dropatt,
                        pre_lnorm=config.pre_lnorm,
                        r_w_bias=None if config.untie_r else self.r_w_bias,
                        r_r_bias=None if config.untie_r else self.r_r_bias,
                        output_attentions=self.output_attentions,
                        layer_norm_epsilon=config.layer_norm_epsilon,
                    )
                )
        else:  # learnable embeddings and absolute embeddings are not used in our pretrained checkpoints
            raise NotImplementedError  # Removed them to avoid maintaining dead code

        self.same_length = config.same_length
        self.clamp_len = config.clamp_len

        if self.attn_type == 0:  # default attention
            self.pos_emb = PositionalEmbedding(self.d_model)
        else:  # learnable embeddings and absolute embeddings
            raise NotImplementedError  # Removed these to avoid maintaining dead code - They are not used in our pretrained checkpoint

        self.init_weights()

    def get_input_embeddings(self):
        return self.word_emb

    def set_input_embeddings(self, new_embeddings):
        self.word_emb = new_embeddings

    def backward_compatible(self):
        self.sample_softmax = -1

    def reset_length(self, tgt_len, ext_len, mem_len):
        self.tgt_len = tgt_len
        self.mem_len = mem_len
        self.ext_len = ext_len

    def _prune_heads(self, heads):
        logger.info("Head pruning is not implemented for Transformer-XL model")
        pass

    def init_mems(self, bsz):
        if self.mem_len > 0:
            mems = []
            param = next(self.parameters())
            for i in range(self.n_layer):
                empty = torch.zeros(self.mem_len, bsz, self.config.d_model, dtype=param.dtype, device=param.device)
                mems.append(empty)

            return mems
        else:
            return None

    def _update_mems(self, hids, mems, mlen, qlen):
        # does not deal with None
        if mems is None:
            return None

        # mems is not None
        assert len(hids) == len(mems), "len(hids) != len(mems)"

        # There are `mlen + qlen` steps that can be cached into mems
        # For the next step, the last `ext_len` of the `qlen` tokens
        # will be used as the extended context. Hence, we only cache
        # the tokens from `mlen + qlen - self.ext_len - self.mem_len`
        # to `mlen + qlen - self.ext_len`.
        with torch.no_grad():
            new_mems = []
            end_idx = mlen + max(0, qlen - 0 - self.ext_len)
            beg_idx = max(0, end_idx - self.mem_len)
            for i in range(len(hids)):

                cat = torch.cat([mems[i], hids[i]], dim=0)
                new_mems.append(cat[beg_idx:end_idx].detach())

        return new_mems

    @add_start_docstrings_to_callable(TRANSFO_XL_INPUTS_DOCSTRING)
    def forward(self, input_ids=None, mems=None, head_mask=None, inputs_embeds=None):
        r"""
    Return:
        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.TransfoXLConfig`) and inputs:
        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):
            Sequence of hidden-states at the last layer of the model.
        mems (:obj:`List[torch.FloatTensor]` of length :obj:`config.n_layers`):
            Contains pre-computed hidden-states (key and values in the attention blocks).
            Can be used (see `mems` input) to speed up sequential decoding. The token ids which have their past given to this model
            should not be passed as input ids as they have already been computed.
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_hidden_states=True``):
            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
            of shape :obj:`(batch_size, sequence_length, hidden_size)`.

            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_attentions=True``):
            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape
            :obj:`(batch_size, num_heads, sequence_length, sequence_length)`.

            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
            heads.

    Examples::

        from transformers import TransfoXLTokenizer, TransfoXLModel
        import torch

        tokenizer = TransfoXLTokenizer.from_pretrained('transfo-xl-wt103')
        model = TransfoXLModel.from_pretrained('transfo-xl-wt103')
        input_ids = torch.tensor(tokenizer.encode("Hello, my dog is cute", add_special_tokens=True)).unsqueeze(0)  # Batch size 1
        outputs = model(input_ids)
        last_hidden_states, mems = outputs[:2]

        """
        # the original code for Transformer-XL used shapes [len, bsz] but we want a unified interface in the library
        # so we transpose here from shape [bsz, len] to shape [len, bsz]
        if input_ids is not None and inputs_embeds is not None:
            raise ValueError("You cannot specify both input_ids and inputs_embeds at the same time")
        elif input_ids is not None:
            input_ids = input_ids.transpose(0, 1).contiguous()
            qlen, bsz = input_ids.size()
        elif inputs_embeds is not None:
            inputs_embeds = inputs_embeds.transpose(0, 1).contiguous()
            qlen, bsz = inputs_embeds.shape[0], input
...[17881 characters omitted]...
Up(self):
        self.model_tester = TransfoXLModelTest.TransfoXLModelTester(self)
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

    @slow
    def test_model_from_pretrained(self):
        for model_name in list(TRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_MAP.keys())[:1]:
            model = TransfoXLModel.from_pretrained(model_name, cache_dir=CACHE_DIR)
            self.assertIsNotNone(model)


class TransfoXLModelLanguageGenerationTest(unittest.TestCase):
    @slow
    def test_lm_generate_transfo_xl_wt103(self):
        model = TransfoXLLMHeadModel.from_pretrained("transfo-xl-wt103")
        input_ids = torch.tensor(
            [
                [
                    33,
                    1297,
                    2,
                    1,
                    1009,
                    4,
                    1109,
                    11739,
                    4762,
                    358,
                    5,
                    25,
                    245,
                    22,
                    1706,
                    17,
                    20098,
                    5,
                    3215,
                    21,
                    37,
                    1110,
                    3,
                    13,
                    1041,
                    4,
                    24,
                    603,
                    490,
                    2,
                    71477,
                    20098,
                    104447,
                    2,
                    20961,
                    1,
                    2604,
                    4,
                    1,
                    329,
                    3,
                    6224,
                    831,
                    16002,
                    2,
                    8,
                    603,
                    78967,
                    29546,
                    23,
                    803,
                    20,
                    25,
                    416,
                    5,
                    8,
                    232,
                    4,
                    277,
                    6,
                    1855,
                    4601,
                    3,
                    29546,
                    54,
                    8,
                    3609,
                    5,
                    57211,
                    49,
                    4,
                    1,
                    277,
                    18,
                    8,
                    1755,
                    15691,
                    3,
                    341,
                    25,
                    416,
                    693,
                    42573,
                    71,
                    17,
                    401,
                    94,
                    31,
                    17919,
                    2,
                    29546,
                    7873,
                    18,
                    1,
                    435,
                    23,
                    11011,
                    755,
                    5,
                    5167,
                    3,
                    7983,
                    98,
                    84,
                    2,
                    29546,
                    3267,
                    8,
                    3609,
                    4,
                    1,
                    4865,
                    1075,
                    2,
                    6087,
                    71,
                    6,
                    346,
                    8,
                    5854,
                    3,
                    29546,
                    824,
                    1400,
                    1868,
                    2,
                    19,
                    160,
                    2,
                    311,
                    8,
                    5496,
                    2,
                    20920,
                    17,
                    25,
                    15097,
                    3,
                    24,
                    24,
                    0,
                ]
            ],
            dtype=torch.long,
            device=torch_device,
        )
        #  In 1991 , the remains of Russian Tsar Nicholas II and his family
        #  ( except for Alexei and Maria ) are discovered .
        #  The voice of Nicholas's young son , Tsarevich Alexei Nikolaevich , narrates the
        #  remainder of the story . 1883 Western Siberia ,
        #  a young Grigori Rasputin is asked by his father and a group of men to perform magic .
        #  Rasputin has a vision and denounces one of the men as a horse thief . Although his
        #  father initially slaps him for making such an accusation , Rasputin watches as the
        #  man is chased outside and beaten . Twenty years later , Rasputin sees a vision of
        #  the Virgin Mary , prompting him to become a priest . Rasputin quickly becomes famous ,

        #  with people , even a bishop , begging for his blessing . <eod> </s> <eos>

        expected_output_ids = [
            33,
            1297,
            2,
            1,
            1009,
            4,
            1109,
            11739,
            4762,
            358,
            5,
            25,
            245,
            22,
            1706,
            17,
            20098,
            5,
            3215,
            21,
            37,
            1110,
            3,
            13,
            1041,
            4,
            24,
            603,
            490,
            2,
            71477,
            20098,
            104447,
            2,
            20961,
            1,
            2604,
            4,
            1,
            329,
            3,
            6224,
            831,
            16002,
            2,
            8,
            603,
            78967,
            29546,
            23,
            803,
            20,
            25,
            416,
            5,
            8,
            232,
            4,
            277,
            6,
            1855,
            4601,
            3,
            29546,
            54,
            8,
            3609,
            5,
            57211,
            49,
            4,
            1,
            277,
            18,
            8,
            1755,
            15691,
            3,
            341,
            25,
            416,
            693,
            42573,
            71,
            17,
            401,
            94,
            31,
            17919,
            2,
            29546,
            7873,
            18,
            1,
            435,
            23,
            11011,
            755,
            5,
            5167,
            3,
            7983,
            98,
            84,
            2,
            29546,
            3267,
            8,
            3609,
            4,
            1,
            4865,
            1075,
            2,
            6087,
            71,
            6,
            346,
            8,
            5854,
            3,
            29546,
            824,
            1400,
            1868,
            2,
            19,
            160,
            2,
            311,
            8,
            5496,
            2,
            20920,
            17,
            25,
            15097,
            3,
            24,
            24,
            0,
            33,
            1,
            1857,
            2,
            1,
            1009,
            4,
            1109,
            11739,
            4762,
            358,
            5,
            25,
            245,
            28,
            1110,
            3,
            13,
            1041,
            4,
            24,
            603,
            490,
            2,
            71477,
            20098,
            104447,
            2,
            20961,
            1,
            2604,
            4,
            1,
            329,
            3,
            0,
        ]
        #  In 1991, the remains of Russian Tsar Nicholas II and his family (
        #  except for Alexei and Maria ) are discovered. The voice of young son,
        #  Tsarevich Alexei Nikolaevich, narrates the remainder of the story.
        #  1883 Western Siberia, a young Grigori Rasputin is asked by his father
        #  and a group of men to perform magic. Rasputin has a vision and
        #  denounces one of the men as a horse thief. Although his father initially
        #  slaps him for making such an accusation, Rasputin watches as the man
        #  is chased outside and beaten. Twenty years later, Rasputin sees a vision
        #  of the Virgin Mary, prompting him to become a priest.
        #  Rasputin quickly becomes famous, with people, even a bishop, begging for
        #  his blessing. <unk> <unk> <eos> In the 1990s, the remains of Russian Tsar
        # Nicholas II and his family were discovered. The voice of <unk> young son,
        # Tsarevich Alexei Nikolaevich, narrates the remainder of the story.<eos>

        output_ids = model.generate(input_ids, max_length=200, do_sample=False)
        self.assertListEqual(output_ids[0].tolist(), expected_output_ids)

~~~

#### 3. bash

~~~
cd /testbed && cat src/transformers/modeling_tf_transfo_xl_utilities.py; sed -n 640,900p src/transformers/modeling_tf_transfo_xl.py; cat examples/contrib/run_transfo_xl.py; git log --oneline -8 -- src/transformers/modeling_transfo_xl_utilities.py src/transformers/modeling_transfo_xl.py tests/test_modeling_transfo_xl.py
~~~

**Result 3**

~~~
exit code 0, 0.6s
# coding=utf-8
# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.
# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.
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
""" A TF 2.0 Adaptive Softmax for Transformer XL model.
"""


import tensorflow as tf

from .modeling_tf_utils import shape_list


class TFAdaptiveSoftmaxMask(tf.keras.layers.Layer):
    def __init__(self, vocab_size, d_embed, d_proj, cutoffs, div_val=1, keep_order=False, **kwargs):
        super().__init__(**kwargs)

        self.vocab_size = vocab_size
        self.d_embed = d_embed
        self.d_proj = d_proj

        self.cutoffs = cutoffs + [vocab_size]
        self.cutoff_ends = [0] + self.cutoffs
        self.div_val = div_val

        self.shortlist_size = self.cutoffs[0]
        self.n_clusters = len(self.cutoffs) - 1
        self.head_size = self.shortlist_size + self.n_clusters
        self.keep_order = keep_order

        self.out_layers = []
        self.out_projs = []

    def build(self, input_shape):
        if self.n_clusters > 0:
            self.cluster_weight = self.add_weight(
                shape=(self.n_clusters, self.d_embed), initializer="zeros", trainable=True, name="cluster_weight"
            )
            self.cluster_bias = self.add_weight(
                shape=(self.n_clusters,), initializer="zeros", trainable=True, name="cluster_bias"
            )

        if self.div_val == 1:
            for i in range(len(self.cutoffs)):
                if self.d_proj != self.d_embed:
                    weight = self.add_weight(
                        shape=(self.d_embed, self.d_proj),
                        initializer="zeros",
                        trainable=True,
                        name="out_projs_._{}".format(i),
                    )
                    self.out_projs.append(weight)
                else:
                    self.out_projs.append(None)
                weight = self.add_weight(
                    shape=(self.vocab_size, self.d_embed,),
                    initializer="zeros",
                    trainable=True,
                    name="out_layers_._{}_._weight".format(i),
                )
                bias = self.add_weight(
                    shape=(self.vocab_size,),
                    initializer="zeros",
                    trainable=True,
                    name="out_layers_._{}_._bias".format(i),
                )
                self.out_layers.append((weight, bias))
        else:
            for i in range(len(self.cutoffs)):
                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                d_emb_i = self.d_embed // (self.div_val ** i)

                weight = self.add_weight(
                    shape=(d_emb_i, self.d_proj), initializer="zeros", trainable=True, name="out_projs_._{}".format(i)
                )
                self.out_projs.append(weight)
                weight = self.add_weight(
                    shape=(r_idx - l_idx, d_emb_i,),
                    initializer="zeros",
                    trainable=True,
                    name="out_layers_._{}_._weight".format(i),
                )
                bias = self.add_weight(
                    shape=(r_idx - l_idx,),
                    initializer="zeros",
                    trainable=True,
                    name="out_layers_._{}_._bias".format(i),
                )
                self.out_layers.append((weight, bias))
        super().build(input_shape)

    @staticmethod
    def _logit(x, W, b, proj=None):
        y = x
        if proj is not None:
            y = tf.einsum("ibd,ed->ibe", y, proj)
        return tf.einsum("ibd,nd->ibn", y, W) + b

    @staticmethod
    def _gather_logprob(logprob, target):
        lp_size = shape_list(logprob)
        r = tf.range(lp_size[0])
        idx = tf.stack([r, target], 1)
        return tf.gather_nd(logprob, idx)

    def call(self, inputs, return_mean=True, training=False):
        hidden, target = inputs
        head_logprob = 0
        if self.n_clusters == 0:
            output = self._logit(hidden, self.out_layers[0][0], self.out_layers[0][1], self.out_projs[0])
            if target is not None:
                loss = tf.nn.sparse_softmax_cross_entropy_with_logits(labels=target, logits=output)
            out = tf.nn.log_softmax(output, axis=-1)
        else:
            hidden_sizes = shape_list(hidden)
            out = []
            loss = tf.zeros(hidden_sizes[:2], dtype=tf.float32)
            for i in range(len(self.cutoffs)):
                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                if target is not None:
                    mask = (target >= l_idx) & (target < r_idx)
                    mask_idx = tf.where(mask)
                    cur_target = tf.boolean_mask(target, mask) - l_idx

                if self.div_val == 1:
                    cur_W = self.out_layers[0][0][l_idx:r_idx]
                    cur_b = self.out_layers[0][1][l_idx:r_idx]
                else:
                    cur_W = self.out_layers[i][0]
                    cur_b = self.out_layers[i][1]

                if i == 0:
                    cur_W = tf.concat([cur_W, self.cluster_weight], 0)
                    cur_b = tf.concat([cur_b, self.cluster_bias], 0)

                    head_logit = self._logit(hidden, cur_W, cur_b, self.out_projs[0])
                    head_logprob = tf.nn.log_softmax(head_logit)
                    out.appen
...[10202 characters omitted]...
config.n_layers`):
            Contains pre-computed hidden-states (key and values in the attention blocks).
            Can be used (see `past` input) to speed up sequential decoding. The token ids which have their past given to this model
            should not be passed as input ids as they have already been computed.
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_hidden_states=True``):
            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
            of shape :obj:`(batch_size, sequence_length, hidden_size)`.

            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_attentions=True``):
            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape
            :obj:`(batch_size, num_heads, sequence_length, sequence_length)`.

            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
            heads.

    Examples::

        import tensorflow as tf
        from transformers import TransfoXLTokenizer, TFTransfoXLLMHeadModel

        tokenizer = TransfoXLTokenizer.from_pretrained('transfo-xl-wt103')
        model = TFTransfoXLLMHeadModel.from_pretrained('transfo-xl-wt103')
        input_ids = tf.constant(tokenizer.encode("Hello, my dog is cute", add_special_tokens=True))[None, :]  # Batch size 1
        outputs = model(input_ids)
        prediction_scores, mems = outputs[:2]

        """
        if isinstance(inputs, (tuple, list)):
            input_ids = inputs[0]
            mems = inputs[1] if len(inputs) > 1 else mems
            head_mask = inputs[2] if len(inputs) > 2 else head_mask
            inputs_embeds = inputs[3] if len(inputs) > 3 else inputs_embeds
            labels = inputs[4] if len(inputs) > 4 else labels
            assert len(inputs) <= 5, "Too many inputs."
        elif isinstance(inputs, dict):
            input_ids = inputs.get("input_ids")
            mems = inputs.get("mems", mems)
            head_mask = inputs.get("head_mask", head_mask)
            inputs_embeds = inputs.get("inputs_embeds", inputs_embeds)
            labels = inputs.get("labels", labels)
            assert len(inputs) <= 5, "Too many inputs."
        else:
            input_ids = inputs

        if input_ids is not None:
            bsz, tgt_len = shape_list(input_ids)[:2]
        else:
            bsz, tgt_len = shape_list(inputs_embeds)[:2]

        transformer_outputs = self.transformer([input_ids, mems, head_mask, inputs_embeds], training=training)

        last_hidden = transformer_outputs[0]
        pred_hid = last_hidden[:, -tgt_len:]
        outputs = transformer_outputs[1:]

        softmax_output = self.crit([pred_hid, labels], training=training)
        outputs = [softmax_output] + outputs

        return outputs  # logits, new_mems, (all hidden states), (all attentions)

    def prepare_inputs_for_generation(self, inputs, past, **model_kwargs):
        inputs = {"inputs": inputs}

        # if past is defined in model kwargs then use it for faster decoding
        if past:
            inputs["mems"] = past

        return inputs
# coding=utf-8
# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.
# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.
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
""" PyTorch Transformer XL model evaluation script.
    Adapted from https://github.com/kimiyoung/transformer-xl.
    In particular https://github.com/kimiyoung/transformer-xl/blob/master/pytorch/eval.py

    This script with default values evaluates a pretrained Transformer-XL on WikiText 103
"""


import argparse
import logging
import math
import time

import torch

from transformers import TransfoXLCorpus, TransfoXLLMHeadModel


logging.basicConfig(
    format="%(asctime)s - %(levelname)s - %(name)s -   %(message)s", datefmt="%m/%d/%Y %H:%M:%S", level=logging.INFO
)
logger = logging.getLogger(__name__)


def main():
    parser = argparse.ArgumentParser(description="PyTorch Transformer Language Model")
    parser.add_argument("--model_name", type=str, default="transfo-xl-wt103", help="pretrained model name")
    parser.add_argument(
        "--split", type=str, default="test", choices=["all", "valid", "test"], help="which split to evaluate"
    )
    parser.add_argument("--batch_size", type=int, default=10, help="batch size")
    parser.add_argument("--tgt_len", type=int, default=128, help="number of tokens to predict")
    parser.add_argument("--ext_len", type=int, default=0, help="length of the extended context")
    parser.add_argument("--mem_len", type=int, default=1600, help="length of the retained previous heads")
    parser.add_argument("--clamp_len", type=int, default=1000, help="max positional embedding index")
    parser.add_argument("--no_cuda", action="store_true", help="Do not use CUDA even though CUA is available")
    parser.add_argument("--work_dir", type=str, required=True, help="path to the work_dir")
    parser.add_argument("--no_log", action="store_true", help="do not log the eval result")
    parser.add_argument("--same_length", action="store_true", help="set same length attention with masking")
    parser.add_argument("--server_ip", type=str, default="", help="Can be used for distant debugging.")
    parser.add_argument("--server_port", type=str, default="", help="Can be used for distant debugging.")
    args = parser.parse_args()
    assert args.ext_len >= 0, "extended context length must be non-negative"

    if args.server_ip and args.server_port:
        # Distant debugging - see https://code.visualstudio.com/docs/python/debugging#_attach-to-a-local-script
        import ptvsd

        print("Waiting for debugger attach")
        ptvsd.enable_attach(address=(args.server_ip, args.server_port), redirect_output=True)
        ptvsd.wait_for_attach()

    device = torch.device("cuda" if torch.cuda.is_available() and not args.no_cuda else "cpu")
    logger.info("device: {}".format(device))

    # Load a pre-processed dataset
    # You can also build the corpus yourself using TransfoXLCorpus methods
    # The pre-processing involve computing word frequencies to prepare the Adaptive input and SoftMax
    # and tokenizing the dataset
    # The pre-processed corpus is a convertion (using the conversion script )
    corpus = TransfoXLCorpus.from_pretrained(args.model_name)

    va_iter = corpus.get_iterator("valid", args.batch_size, args.tgt_len, device=device, ext_len=args.ext_len)
    te_iter = corpus.get_iterator("test", args.batch_size, args.tgt_len, device=device, ext_len=args.ext_len)

    # Load a pre-trained model
    model = TransfoXLLMHeadModel.from_pretrained(args.model_name)
    model = model.to(device)

    logger.info(
        "Evaluating with bsz {} tgt_len {} ext_len {} mem_len {} clamp_len {}".format(
            args.batch_size, args.tgt_len, args.ext_len, args.mem_len, args.clamp_len
        )
    )

    model.reset_length(args.tgt_len, args.ext_len, args.mem_len)
    if args.clamp_len > 0:
        model.clamp_len = args.clamp_len
    if args.same_length:
        model.same_length = True

    ###############################################################################
    # Evaluation code
    ###############################################################################
    def evaluate(eval_iter):
        # Turn on evaluation mode which disables dropout.
        model.eval()
        total_len, total_loss = 0, 0.0
        start_time = time.time()
        with torch.no_grad():
            mems = None
            for idx, (data, target, seq_len) in enumerate(eval_iter):
                ret = model(data, lm_labels=target, mems=mems)
                loss, _, mems = ret
                loss = loss.mean()
                total_loss += seq_len * loss.item()
                total_len += seq_len
            total_time = time.time() - start_time
        logger.info("Time : {:.2f}s, {:.2f}ms/segment".format(total_time, 1000 * total_time / (idx + 1)))
        return total_loss / total_len

    # Run on test data.
    if args.split == "all":
        test_loss = evaluate(te_iter)
        valid_loss = evaluate(va_iter)
    elif args.split == "valid":
        valid_loss = evaluate(va_iter)
        test_loss = None
    elif args.split == "test":
        test_loss = evaluate(te_iter)
        valid_loss = None

    def format_log(loss, split):
        log_str = "| {0} loss {1:5.2f} | {0} ppl {2:9.3f} ".format(split, loss, math.exp(loss))
        return log_str

    log_str = ""
    if valid_loss is not None:
        log_str += format_log(valid_loss, "valid")
    if test_loss is not None:
        log_str += format_log(test_loss, "test")

    logger.info("=" * 100)
    logger.info(log_str)
    logger.info("=" * 100)


if __name__ == "__main__":
    main()
0a9d09b4 fixed TransfoXLLMHeadModel documentation (#3661)
94eb68d7 weigths*weights
95e00d08 Clean special token init in modeling_....py (#3264)
292186a3 Adding LM Head to Transfo-XL and first step to fixing problem with Adaptive Embeddings in TransfoXL (#3286)
b4a3a647 fix xlnet & transfotests
57597614 updated all tests
146c5212 Merge branch 'master' into add_models_special_tokens_to_specific_configs
41341003 Add generate() functionality to TF 2.0 (#3063)

~~~

#### 4. bash

~~~
cd /testbed && sed -n 798,960p src/transformers/modeling_transfo_xl.py
~~~

**Result 4**

~~~
exit code 0, 0.3s

        return outputs  # last hidden state, new_mems, (all hidden states), (all attentions)


@add_start_docstrings(
    """The Transformer-XL Model with a language modeling head on top
    (adaptive softmax with weights tied to the adaptive input embeddings)""",
    TRANSFO_XL_START_DOCSTRING,
)
class TransfoXLLMHeadModel(TransfoXLPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)
        self.transformer = TransfoXLModel(config)
        self.sample_softmax = config.sample_softmax

        assert (
            self.sample_softmax <= 0
        ), "Sampling from the softmax is not implemented yet. Please look at issue: #3310: https://github.com/huggingface/transformers/issues/3310"

        self.crit = ProjectedAdaptiveLogSoftmax(
            config.vocab_size, config.d_embed, config.d_model, config.cutoffs, div_val=config.div_val
        )

        self.init_weights()

    def tie_weights(self):
        """
        Run this to be sure output and input (adaptive) softmax weights are tied
        """

        if self.config.tie_weight:
            for i in range(len(self.crit.out_layers)):
                self._tie_or_clone_weights(self.crit.out_layers[i], self.transformer.word_emb.emb_layers[i])
        if self.config.tie_projs:
            for i, tie_proj in enumerate(self.config.tie_projs):
                if tie_proj and self.config.div_val == 1 and self.config.d_model != self.config.d_embed:
                    if self.config.torchscript:
                        self.crit.out_projs[i] = nn.Parameter(self.transformer.word_emb.emb_projs[0].clone())
                    else:
                        self.crit.out_projs[i] = self.transformer.word_emb.emb_projs[0]
                elif tie_proj and self.config.div_val != 1:
                    if self.config.torchscript:
                        self.crit.out_projs[i] = nn.Parameter(self.transformer.word_emb.emb_projs[i].clone())
                    else:
                        self.crit.out_projs[i] = self.transformer.word_emb.emb_projs[i]

    def reset_length(self, tgt_len, ext_len, mem_len):
        self.transformer.reset_length(tgt_len, ext_len, mem_len)

    def init_mems(self, bsz):
        return self.transformer.init_mems(bsz)

    @add_start_docstrings_to_callable(TRANSFO_XL_INPUTS_DOCSTRING)
    def forward(self, input_ids=None, mems=None, head_mask=None, inputs_embeds=None, labels=None):
        r"""
        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`, defaults to :obj:`None`):
            Labels for language modeling.
            Note that the labels **are shifted** inside the model, i.e. you can set ``lm_labels = input_ids``
            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
            All labels set to ``-100`` are ignored (masked), the loss is only
            computed for labels in ``[0, ..., config.vocab_size]``

    Return:
        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.TransfoXLConfig`) and inputs:
        loss (:obj:`torch.FloatTensor` of shape `(batch_size, sequence_length)`, `optional`, returned when ``labels`` is provided)
            Language modeling loss.
        prediction_scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
        mems (:obj:`List[torch.FloatTensor]` of length :obj:`config.n_layers`):
            Contains pre-computed hidden-states (key and values in the attention blocks).
            Can be used (see `past` input) to speed up sequential decoding. The token ids which have their past given to this model
            should not be passed as input ids as they have already been computed.
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_hidden_states=True``):
            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
            of shape :obj:`(batch_size, sequence_length, hidden_size)`.

            Hidden-states of the model at the output of each layer plus the initial embedding outputs.
        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_attentions=True``):
            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape
            :obj:`(batch_size, num_heads, sequence_length, sequence_length)`.

            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
            heads.

    Examples::

        from transformers import TransfoXLTokenizer, TransfoXLLMHeadModel
        import torch

        tokenizer = TransfoXLTokenizer.from_pretrained('transfo-xl-wt103')
        model = TransfoXLLMHeadModel.from_pretrained('transfo-xl-wt103')
        input_ids = torch.tensor(tokenizer.encode("Hello, my dog is cute", add_special_tokens=True)).unsqueeze(0)  # Batch size 1
        outputs = model(input_ids)
        prediction_scores, mems = outputs[:2]

        """
        if input_ids is not None:
            bsz, tgt_len = input_ids.size(0), input_ids.size(1)
        elif inputs_embeds is not None:
            bsz, tgt_len = inputs_embeds.size(0), inputs_embeds.size(1)
        else:
            raise ValueError("You have to specify either input_ids or inputs_embeds")

        transformer_outputs = self.transformer(input_ids, mems=mems, head_mask=head_mask, inputs_embeds=inputs_embeds)

        last_hidden = transformer_outputs[0]
        pred_hid = last_hidden[:, -tgt_len:]
        outputs = transformer_outputs[1:]

        softmax_output = self.crit(pred_hid.view(-1, pred_hid.size(-1)), labels)
        if labels is None:
            softmax_output = softmax_output.view(bsz, tgt_len, -1)
            outputs = [softmax_output] + outputs
        else:
            softmax_output = softmax_output.view(bsz, tgt_len)
            outputs = [softmax_output, None] + outputs

        return outputs  # (loss), logits or None if labels is not None (speed up adaptive softmax), new_mems, (all hidden states), (all attentions)

    def get_output_embeddings(self):
        """ Double-check if you are using adaptive softmax.
        """
        if self.sample_softmax > 0:
            return self.out_layer
        else:
            return self.crit.out_layers[-1]

    def prepare_inputs_for_generation(self, input_ids, past, **model_kwargs):
        inputs = {"input_ids": input_ids}

        # if past is defined in model kwargs then use it for faster decoding
        if past:
            inputs["mems"] = past

        return inputs

~~~

#### 5. bash

~~~
cd /testbed && sed -n 15,215p tests/test_modeling_transfo_xl.py
~~~

**Result 5**

~~~
exit code 0, 0.4s


import random
import unittest

from transformers import is_torch_available

from .test_configuration_common import ConfigTester
from .test_modeling_common import ModelTesterMixin, ids_tensor
from .utils import CACHE_DIR, require_torch, slow, torch_device


if is_torch_available():
    import torch
    from transformers import TransfoXLConfig, TransfoXLModel, TransfoXLLMHeadModel
    from transformers.modeling_transfo_xl import TRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_MAP


@require_torch
class TransfoXLModelTest(ModelTesterMixin, unittest.TestCase):

    all_model_classes = (TransfoXLModel, TransfoXLLMHeadModel) if is_torch_available() else ()
    all_generative_model_classes = (TransfoXLLMHeadModel,) if is_torch_available() else ()
    test_pruning = False
    test_torchscript = False
    test_resize_embeddings = False

    class TransfoXLModelTester(object):
        def __init__(
            self,
            parent,
            batch_size=13,
            seq_length=7,
            mem_len=30,
            clamp_len=15,
            is_training=True,
            use_labels=True,
            vocab_size=99,
            cutoffs=[10, 50, 80],
            hidden_size=32,
            d_embed=32,
            num_attention_heads=4,
            d_head=8,
            d_inner=128,
            div_val=2,
            num_hidden_layers=5,
            scope=None,
            seed=1,
            eos_token_id=0,
        ):
            self.parent = parent
            self.batch_size = batch_size
            self.seq_length = seq_length
            self.mem_len = mem_len
            self.key_length = seq_length + mem_len
            self.clamp_len = clamp_len
            self.is_training = is_training
            self.use_labels = use_labels
            self.vocab_size = vocab_size
            self.cutoffs = cutoffs
            self.hidden_size = hidden_size
            self.d_embed = d_embed
            self.num_attention_heads = num_attention_heads
            self.d_head = d_head
            self.d_inner = d_inner
            self.div_val = div_val
            self.num_hidden_layers = num_hidden_layers
            self.scope = scope
            self.seed = seed
            self.eos_token_id = eos_token_id

        def prepare_config_and_inputs(self):
            input_ids_1 = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)
            input_ids_2 = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

            lm_labels = None
            if self.use_labels:
                lm_labels = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

            config = TransfoXLConfig(
                vocab_size=self.vocab_size,
                mem_len=self.mem_len,
                clamp_len=self.clamp_len,
                cutoffs=self.cutoffs,
                d_model=self.hidden_size,
                d_embed=self.d_embed,
                n_head=self.num_attention_heads,
                d_head=self.d_head,
                d_inner=self.d_inner,
                div_val=self.div_val,
                n_layer=self.num_hidden_layers,
                eos_token_id=self.eos_token_id,
            )

            return (config, input_ids_1, input_ids_2, lm_labels)

        def set_seed(self):
            random.seed(self.seed)
            torch.manual_seed(self.seed)

        def create_transfo_xl_model(self, config, input_ids_1, input_ids_2, lm_labels):
            model = TransfoXLModel(config)
            model.to(torch_device)
            model.eval()

            hidden_states_1, mems_1 = model(input_ids_1)
            hidden_states_2, mems_2 = model(input_ids_2, mems_1)
            outputs = {
                "hidden_states_1": hidden_states_1,
                "mems_1": mems_1,
                "hidden_states_2": hidden_states_2,
                "mems_2": mems_2,
            }
            return outputs

        def check_transfo_xl_model_output(self, result):
            self.parent.assertListEqual(
                list(result["hidden_states_1"].size()), [self.batch_size, self.seq_length, self.hidden_size],
            )
            self.parent.assertListEqual(
                list(result["hidden_states_2"].size()), [self.batch_size, self.seq_length, self.hidden_size],
            )
            self.parent.assertListEqual(
                list(list(mem.size()) for mem in result["mems_1"]),
                [[self.mem_len, self.batch_size, self.hidden_size]] * self.num_hidden_layers,
            )
            self.parent.assertListEqual(
                list(list(mem.size()) for mem in result["mems_2"]),
                [[self.mem_len, self.batch_size, self.hidden_size]] * self.num_hidden_layers,
            )

        def create_transfo_xl_lm_head(self, config, input_ids_1, input_ids_2, lm_labels):
            model = TransfoXLLMHeadModel(config)
            model.to(torch_device)
            model.eval()

            lm_logits_1, mems_1 = model(input_ids_1)
            loss_1, _, mems_1 = model(input_ids_1, labels=lm_labels)
            lm_logits_2, mems_2 = model(input_ids_2, mems=mems_1)
            loss_2, _, mems_2 = model(input_ids_2, labels=lm_labels, mems=mems_1)

            outputs = {
                "loss_1": loss_1,
                "mems_1": mems_1,
                "lm_logits_1": lm_logits_1,
                "loss_2": loss_2,
                "mems_2": mems_2,
                "lm_logits_2": lm_logits_2,
            }
            return outputs

        def check_transfo_xl_lm_head_output(self, result):
            self.parent.assertListEqual(list(result["loss_1"].size()), [self.batch_size, self.seq_length])
            self.parent.assertListEqual(
                list(result["lm_logits_1"].size()), [self.batch_size, self.seq_length, self.vocab_size],
            )
            self.parent.assertListEqual(
                list(list(mem.size()) for mem in result["mems_1"]),
                [[self.mem_len, self.batch_size, self.hidden_size]] * self.num_hidden_layers,
            )

            self.parent.assertListEqual(list(result["loss_2"].size()), [self.batch_size, self.seq_length])
            self.parent.assertListEqual(
                list(result["lm_logits_2"].size()), [self.batch_size, self.seq_length, self.vocab_size],
            )
            self.parent.assertListEqual(
                list(list(mem.size()) for mem in result["mems_2"]),
                [[self.mem_len, self.batch_size, self.hidden_size]] * self.num_hidden_layers,
            )

        def prepare_config_and_inputs_for_common(self):
            config_and_inputs = self.prepare_config_and_inputs()
            (config, input_ids_1, input_ids_2, lm_labels) = config_and_inputs
            inputs_dict = {"input_ids": input_ids_1}
            return config, inputs_dict

    def setUp(self):
        self.model_tester = TransfoXLModelTest.TransfoXLModelTester(self)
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

    @slow
    def test_model_from_pretrained(self):
        for model_name in list(TRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_MAP.keys())[:1]:
            model = TransfoXLModel.from_pretrained(model_name, cache_dir=CACHE_DIR)
            self.assertIsNotNone(model)


~~~

#### 6. bash

~~~
cd /testbed && sed -n 125,190p src/transformers/modeling_tf_transfo_xl_utilities.py; sed -n 745,800p src/transformers/modeling_tf_transfo_xl.py; grep -n "lm_head" -A45 tests/test_modeling_tf_transfo_xl.py | head -120; grep -n "labels" src/transformers/modeling_tf_{gpt2,ctrl,openai,xlnet}.py | head; grep -n "labels" -B2 -A3 src/transformers/modeling_gpt2.py | sed -n 1,80p; grep -rn "TransfoXLLMHead" --include=*.py --include=*.rst --include=*.md . | grep -v "^./src/transformers/modeling" | head -30
~~~

**Result 6**

~~~
exit code 0, 0.7s
        else:
            hidden_sizes = shape_list(hidden)
            out = []
            loss = tf.zeros(hidden_sizes[:2], dtype=tf.float32)
            for i in range(len(self.cutoffs)):
                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]
                if target is not None:
                    mask = (target >= l_idx) & (target < r_idx)
                    mask_idx = tf.where(mask)
                    cur_target = tf.boolean_mask(target, mask) - l_idx

                if self.div_val == 1:
                    cur_W = self.out_layers[0][0][l_idx:r_idx]
                    cur_b = self.out_layers[0][1][l_idx:r_idx]
                else:
                    cur_W = self.out_layers[i][0]
                    cur_b = self.out_layers[i][1]

                if i == 0:
                    cur_W = tf.concat([cur_W, self.cluster_weight], 0)
                    cur_b = tf.concat([cur_b, self.cluster_bias], 0)

                    head_logit = self._logit(hidden, cur_W, cur_b, self.out_projs[0])
                    head_logprob = tf.nn.log_softmax(head_logit)
                    out.append(head_logprob[..., : self.cutoffs[0]])
                    if target is not None:
                        cur_head_logprob = tf.boolean_mask(head_logprob, mask)
                        cur_logprob = self._gather_logprob(cur_head_logprob, cur_target)
                else:
                    tail_logit = self._logit(hidden, cur_W, cur_b, self.out_projs[i])
                    tail_logprob = tf.nn.log_softmax(tail_logit)
                    cluster_prob_idx = self.cutoffs[0] + i - 1  # No probability for the head cluster
                    logprob_i = head_logprob[..., cluster_prob_idx, None] + tail_logprob
                    out.append(logprob_i)
                    if target is not None:
                        cur_head_logprob = tf.boolean_mask(head_logprob, mask)
                        cur_tail_logprob = tf.boolean_mask(tail_logprob, mask)
                        cur_logprob = self._gather_logprob(cur_tail_logprob, cur_target)
                        cur_logprob += cur_head_logprob[:, self.cutoff_ends[1] + i - 1]
                if target is not None:
                    loss += tf.scatter_nd(mask_idx, -cur_logprob, tf.cast(shape_list(loss), dtype=tf.int64))
            out = tf.concat(out, axis=-1)

        if target is not None:
            if return_mean:
                loss = tf.reduce_mean(loss)
            # Add the training-time loss value to the layer using `self.add_loss()`.
            self.add_loss(loss)

            # Log the loss as a metric (we could log arbitrary metrics,
            # including different metrics for training and inference.
            self.add_metric(loss, name=self.name, aggregation="mean" if return_mean else "")

        return out

    def build(self, input_shape):
        self.bias = self.add_weight(shape=(self.vocab_size,), initializer="zeros", trainable=True, name="bias")
        super().build(input_shape)

    def call(self, hidden_states):
        hidden_states = self.input_embeddings(hidden_states, mode="linear")
        hidden_states = hidden_states + self.bias
        return hidden_states


@add_start_docstrings(
    """The Transformer-XL Model with a language modeling head on top
    (adaptive softmax with weights tied to the adaptive input embeddings)""",
    TRANSFO_XL_START_DOCSTRING,
)
class TFTransfoXLLMHeadModel(TFTransfoXLPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)
        self.transformer = TFTransfoXLMainLayer(config, name="transformer")
        self.sample_softmax = config.sample_softmax
        assert (
            self.sample_softmax <= 0
        ), "Sampling from the softmax is not implemented yet. Please look at issue: #3310: https://github.com/huggingface/transformers/issues/3310"

        self.crit = TFAdaptiveSoftmaxMask(
            config.vocab_size, config.d_embed, config.d_model, config.cutoffs, div_val=config.div_val, name="crit"
        )

    def get_output_embeddings(self):
        """ Double-check if you are using adaptive softmax.
        """
        if len(self.crit.out_layers) > 0:
            return self.crit.out_layers[-1]
        return None

    def reset_length(self, tgt_len, ext_len, mem_len):
        self.transformer.reset_length(tgt_len, ext_len, mem_len)

    def init_mems(self, bsz):
        return self.transformer.init_mems(bsz)

    @add_start_docstrings_to_callable(TRANSFO_XL_INPUTS_DOCSTRING)
    def call(self, inputs, mems=None, head_mask=None, inputs_embeds=None, labels=None, training=False):
        r"""
    Return:
        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.TransfoXLConfig`) and inputs:
        prediction_scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
        mems (:obj:`List[torch.FloatTensor]` of length :obj:`config.n_layers`):
            Contains pre-computed hidden-states (key and values in the attention blocks).
            Can be used (see `past` input) to speed up sequential decoding. The token ids which have their past given to this model
            should not be passed as input ids as they have already been computed.
        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_hidden_states=True``):
            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)
            of shape :obj:`(batch_size, sequence_length, hidden_size)`.
150:        def create_and_check_transfo_xl_lm_head(self, config, input_ids_1, input_ids_2, lm_labels):
151-            model = TFTransfoXLLMHeadModel(config)
152-
153-            lm_logits_1, mems_1 = model(input_ids_1)
154-
155-            inputs = {"input_ids": input_ids_1, "lab
...[2187 characters omitted]...
l_from_pretrained(self):
212-        for model_name in list(TF_TRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_MAP.keys())[:1]:
213-            model = TFTransfoXLModel.from_pretrained(model_name, cache_dir=CACHE_DIR)
214-            self.assertIsNotNone(model)
215-
216-
217-class TFTransfoXLModelLanguageGenerationTest(unittest.TestCase):
218-    @slow
219-    def test_lm_generate_transfo_xl_wt103(self):
220-        model = TFTransfoXLLMHeadModel.from_pretrained("transfo-xl-wt103")
221-        input_ids = tf.convert_to_tensor(
222-            [
223-                [
224-                    33,
225-                    1297,
226-                    2,
227-                    1,
228-                    1009,
229-                    4,
230-                    1109,
231-                    11739,
232-                    4762,
233-                    358,
234-                    5,
235-                    25,
236-                    245,
237-                    22,
238-                    1706,
239-                    17,
240-                    20098,
241-                    5,
242-                    3215,
243-                    21,
244-                    37,
245-                    1110,
246-                    3,
247-                    13,
248-                    1041,
249-                    4,
250-                    24,
251-                    603,
252-                    490,
253-                    2,
src/transformers/modeling_tf_gpt2.py:573:        config.num_labels = 1
src/transformers/modeling_tf_openai.py:535:        config.num_labels = 1
src/transformers/modeling_tf_xlnet.py:937:        self.num_labels = config.num_labels
src/transformers/modeling_tf_xlnet.py:944:            config.num_labels, kernel_initializer=get_initializer(config.initializer_range), name="logits_proj"
src/transformers/modeling_tf_xlnet.py:952:        logits (:obj:`tf.Tensor` or :obj:`Numpy array` of shape :obj:(batch_size, config.num_labels)`):
src/transformers/modeling_tf_xlnet.py:953:            Classification (or regression if config.num_labels==1) scores (before SoftMax).
src/transformers/modeling_tf_xlnet.py:1001:        self.num_labels = config.num_labels
src/transformers/modeling_tf_xlnet.py:1005:            config.num_labels, kernel_initializer=get_initializer(config.initializer_range), name="classifier"
src/transformers/modeling_tf_xlnet.py:1012:        logits (:obj:`tf.Tensor` or :obj:`Numpy array` of shape :obj:(batch_size, config.num_labels)`):
src/transformers/modeling_tf_xlnet.py:1062:            config.num_labels, kernel_initializer=get_initializer(config.initializer_range), name="qa_outputs"
548-        head_mask=None,
549-        inputs_embeds=None,
550:        labels=None,
551-    ):
552-        r"""
553:        labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`, defaults to :obj:`None`):
554-            Labels for language modeling.
555:            Note that the labels **are shifted** inside the model, i.e. you can set ``lm_labels = input_ids``
556-            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
557:            All labels set to ``-100`` are ignored (masked), the loss is only
558:            computed for labels in ``[0, ..., config.vocab_size]``
559-
560-    Return:
561-        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.GPT2Config`) and inputs:
562:        loss (:obj:`torch.FloatTensor` of shape `(1,)`, `optional`, returned when ``labels`` is provided)
563-            Language modeling loss.
564-        prediction_scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
565-            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
--
589-
590-        input_ids = torch.tensor(tokenizer.encode("Hello, my dog is cute", add_special_tokens=True)).unsqueeze(0)  # Batch size 1
591:        outputs = model(input_ids, labels=input_ids)
592-        loss, logits = outputs[:2]
593-
594-        """
--
607-
608-        outputs = (lm_logits,) + transformer_outputs[1:]
609:        if labels is not None:
610-            # Shift so that tokens < n predict n
611-            shift_logits = lm_logits[..., :-1, :].contiguous()
612:            shift_labels = labels[..., 1:].contiguous()
613-            # Flatten the tokens
614-            loss_fct = CrossEntropyLoss()
615:            loss = loss_fct(shift_logits.view(-1, shift_logits.size(-1)), shift_labels.view(-1))
616-            outputs = (loss,) + outputs
617-
618-        return outputs  # (loss), lm_logits, presents, (all hidden_states), (attentions)
--
630-    def __init__(self, config):
631-        super().__init__(config)
632:        config.num_labels = 1
633-        self.transformer = GPT2Model(config)
634-        self.lm_head = nn.Linear(config.n_embd, config.vocab_size, bias=False)
635-        self.multiple_choice_head = SequenceSummary(config)
--
651-        inputs_embeds=None,
652-        mc_token_ids=None,
653:        lm_labels=None,
654:        mc_labels=None,
655-    ):
656-        r"""
657-        mc_token_ids (:obj:`torch.LongTensor` of shape :obj:`(batch_size, num_choices)`, `optional`, default to index of the last token of the input)
658-            Index of the classification token in each input sequence.
659-            Selected in the range ``[0, input_ids.size(-1) - 1[``.
660:        lm_labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`, `optional`, defaults to :obj:`None`)
661-            Labels for language modeling.
662:            Note that the labels **are shifted** inside the model, i.e. you can set ``lm_labels = input_ids``
663-            Indices are selected in ``[-1, 0, ..., config.vocab_size]``
664:            All labels set to ``-100`` are ignored (masked), the loss is only
665:            computed for labels in ``[0, ..., config.vocab_size]``
666:        mc_labels (:obj:`torch.LongTensor` of shape :obj:`(batch_size)`, `optional`, defaults to :obj:`None`)
667-            Labels for computing the multiple choice classification loss.
668-            Indices should be in ``[0, ..., num_choices]`` where `num_choices` is the size of the second dimension
669-            of the input tensors. (see `input_ids` above)
--
671-    Return:
672-        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.GPT2Config`) and inputs:
673:        lm_loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when ``lm_labels`` is provided):
674-            Language modeling loss.
675:        mc_loss (:obj:`torch.FloatTensor` of shape :obj:`(1,)`, `optional`, returned when :obj:`multiple_choice_labels` is provided):
676-            Multiple choice classification loss.
677-        lm_prediction_scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, num_choices, sequence_length, config.vocab_size)`):
678-            Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
--
735-
736-        outputs = (lm_logits, mc_logits) + transformer_outputs[1:]
737:        if mc_labels is not None:
738-            loss_fct = CrossEntropyLoss()
739:            loss = loss_fct(mc_logits.view(-1, mc_logits.size(-1)), mc_labels.view(-1))
./src/transformers/convert_transfo_xl_original_tf_checkpoint_to_pytorch.py:31:    TransfoXLLMHeadModel,
./src/transformers/convert_transfo_xl_original_tf_checkpoint_to_pytorch.py:78:        model = TransfoXLLMHeadModel(config)
./src/transformers/__init__.py:196:        TransfoXLLMHeadModel,
./src/transformers/__init__.py:384:        TFTransfoXLLMHeadModel,
./src/transformers/convert_pytorch_checkpoint_to_tf2.py:64:    TFTransfoXLLMHeadModel,
./src/transformers/convert_pytorch_checkpoint_to_tf2.py:94:        TransfoXLLMHeadModel,
./src/transformers/convert_pytorch_checkpoint_to_tf2.py:133:        TransfoXLLMHeadModel,
./src/transformers/convert_pytorch_checkpoint_to_tf2.py:258:        TFTransfoXLLMHeadModel,
./src/transformers/convert_pytorch_checkpoint_to_tf2.py:259:        TransfoXLLMHeadModel,
./docs/source/model_doc/transformerxl.rst:55:TransfoXLLMHeadModel
./docs/source/model_doc/transformerxl.rst:58:.. autoclass:: transformers.TransfoXLLMHeadModel
./docs/source/model_doc/transformerxl.rst:69:TFTransfoXLLMHeadModel
./docs/source/model_doc/transformerxl.rst:72:.. autoclass:: transformers.TFTransfoXLLMHeadModel
./tests/test_modeling_tf_transfo_xl.py:31:        TFTransfoXLLMHeadModel,
./tests/test_modeling_tf_transfo_xl.py:39:    all_model_classes = (TFTransfoXLModel, TFTransfoXLLMHeadModel) if is_tf_available() else ()
./tests/test_modeling_tf_transfo_xl.py:41:    # TODO: add this test when TFTransfoXLLMHead has a linear output layer implemented
./tests/test_modeling_tf_transfo_xl.py:151:            model = TFTransfoXLLMHeadModel(config)
./tests/test_modeling_tf_transfo_xl.py:220:        model = TFTransfoXLLMHeadModel.from_pretrained("transfo-xl-wt103")
./tests/test_modeling_transfo_xl.py:29:    from transformers import TransfoXLConfig, TransfoXLModel, TransfoXLLMHeadModel
./tests/test_modeling_transfo_xl.py:36:    all_model_classes = (TransfoXLModel, TransfoXLLMHeadModel) if is_torch_available() else ()
./tests/test_modeling_transfo_xl.py:37:    all_generative_model_classes = (TransfoXLLMHeadModel,) if is_torch_available() else ()
./tests/test_modeling_transfo_xl.py:147:            model = TransfoXLLMHeadModel(config)
./tests/test_modeling_transfo_xl.py:220:        model = TransfoXLLMHeadModel.from_pretrained("transfo-xl-wt103")
./examples/run_generation.py:34:    TransfoXLLMHeadModel,
./examples/run_generation.py:55:    "transfo-xl": (TransfoXLLMHeadModel, TransfoXLTokenizer),
./examples/contrib/run_transfo_xl.py:31:from transformers import TransfoXLCorpus, TransfoXLLMHeadModel
./examples/contrib/run_transfo_xl.py:82:    model = TransfoXLLMHeadModel.from_pretrained(args.model_name)

~~~

#### 7. bash

~~~
cd /testbed && git show 292186a3 --stat | cat; git show 0a9d09b4 | cat; python -c "import torch,transformers;print(torch.__version__,transformers.__file__)"; python -c "import tensorflow as t;print(t.__version__)" 2>&1 | tail -1; python -m pytest -q tests/test_modeling_transfo_xl.py 2>&1 | tail -5; grep -n "Shift so that" -A8 -r src/transformers/modeling_{ctrl,openai,transfo_xl}.py; grep -n "ignore_index\|-100" src/transformers/modeling_{gpt2,ctrl,transfo_xl,openai}.py
~~~

**Result 7**

~~~
exit code 0, 46.3s
commit 292186a3e7e1a819aa591901591673639c752157
Author: [author removed]
Date:   Wed Mar 18 14:24:27 2020 +0100

    Adding LM Head to Transfo-XL and first step to fixing problem with Adaptive Embeddings in TransfoXL (#3286)

    * first commit

    * work in progress

    * make language generation task pass

    * update to working version for LM

    * delete print

    * remove dead code

    * make style

 src/transformers/__init__.py                      |  1 +
 src/transformers/modeling_tf_transfo_xl.py        | 51 ++++++++++-----
 src/transformers/modeling_transfo_xl.py           | 77 ++++++++++-------------
 src/transformers/modeling_transfo_xl_utilities.py | 74 ----------------------
 tests/test_modeling_tf_common.py                  |  4 +-
 tests/test_modeling_tf_transfo_xl.py              | 11 ++--
 tests/test_modeling_transfo_xl.py                 |  8 +--
 7 files changed, 79 insertions(+), 147 deletions(-)
commit 0a9d09b42a9c7c1ccc00da48486a1188078e8594
Author: [author removed]
Date:   Tue Apr 7 00:47:51 2020 +0200

    fixed TransfoXLLMHeadModel documentation (#3661)

    Co-authored-by: TevenLeScao <[email removed]>

diff --git a/src/transformers/modeling_transfo_xl.py b/src/transformers/modeling_transfo_xl.py
index c3bd4076..1ed84089 100644
--- a/src/transformers/modeling_transfo_xl.py
+++ b/src/transformers/modeling_transfo_xl.py
@@ -859,7 +859,7 @@ class TransfoXLLMHeadModel(TransfoXLPreTrainedModel):

     Return:
         :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.TransfoXLConfig`) and inputs:
-        loss (:obj:`torch.FloatTensor` of shape `(1,)`, `optional`, returned when ``labels`` is provided)
+        loss (:obj:`torch.FloatTensor` of shape `(batch_size, sequence_length)`, `optional`, returned when ``labels`` is provided)
             Language modeling loss.
         prediction_scores (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, config.vocab_size)`):
             Prediction scores of the language modeling head (scores for each vocabulary token before SoftMax).
2026-12-23 06:06:57.605466: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:06:59.804834: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:07:04.908419: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
2.4.1+cu121 /testbed/src/transformers/__init__.py
2.12.0
  /testbed/src/transformers/modeling_utils.py:516: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    state_dict = torch.load(resolved_archive_file, map_location="cpu")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
22 passed, 2 skipped, 2 warnings in 11.43s
src/transformers/modeling_ctrl.py:539:            # Shift so that tokens < n predict n
src/transformers/modeling_ctrl.py-540-            shift_logits = lm_logits[..., :-1, :].contiguous()
src/transformers/modeling_ctrl.py-541-            shift_labels = labels[..., 1:].contiguous()
src/transformers/modeling_ctrl.py-542-            # Flatten the tokens
src/transformers/modeling_ctrl.py-543-            loss_fct = CrossEntropyLoss()
src/transformers/modeling_ctrl.py-544-            loss = loss_fct(shift_logits.view(-1, shift_logits.size(-1)), shift_labels.view(-1))
src/transformers/modeling_ctrl.py-545-            outputs = (loss,) + outputs
src/transformers/modeling_ctrl.py-546-
src/transformers/modeling_ctrl.py-547-        return outputs  # (loss), lm_logits, presents, (all hidden_states), (attentions)
--
src/transformers/modeling_openai.py:563:            # Shift so that tokens < n predict n
src/transformers/modeling_openai.py-564-            shift_logits = lm_logits[..., :-1, :].contiguous()
src/transformers/modeling_openai.py-565-            shift_labels = labels[..., 1:].contiguous()
src/transformers/modeling_openai.py-566-            # Flatten the tokens
src/transformers/modeling_openai.py-567-            loss_fct = CrossEntropyLoss()
src/transformers/modeling_openai.py-568-            loss = loss_fct(shift_logits.view(-1, shift_logits.size(-1)), shift_labels.view(-1))
src/transformers/modeling_openai.py-569-            outputs = (loss,) + outputs
src/transformers/modeling_openai.py-570-
src/transformers/modeling_openai.py-571-        return outputs  # (loss), lm_logits, (all hidden states), (all attentions)
src/transformers/modeling_gpt2.py:443:            # positions we want to attend and -10000.0 for masked positions.
src/transformers/modeling_gpt2.py:447:            attention_mask = (1.0 - attention_mask) * -10000.0
src/transformers/modeling_gpt2.py:556:            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
src/transformers/modeling_gpt2.py:557:            All labels set to ``-100`` are ignored (masked), the loss is only
src/transformers/modeling_gpt2.py:664:            All labels set to ``-100`` are ignored (masked), the loss is only
src/transformers/modeling_ctrl.py:363:            # positions we want to attend and -10000.0 for masked positions.
src/transformers/modeling_ctrl.py:367:            attention_mask = (1.0 - attention_mask) * -10000.0
src/transformers/modeling_ctrl.py:483:            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
src/transformers/modeling_ctrl.py:484:            All labels set to ``-100`` are ignored (masked), the loss is only
src/transformers/modeling_transfo_xl.py:856:            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
src/transformers/modeling_transfo_xl.py:857:            All labels set to ``-100`` are ignored (masked), the loss is only
src/transformers/modeling_openai.py:421:            # positions we want to attend and -10000.0 for masked positions.
src/transformers/modeling_openai.py:425:            attention_mask = (1.0 - attention_mask) * -10000.0
src/transformers/modeling_openai.py:512:            Indices are selected in ``[-100, 0, ..., config.vocab_size]``
src/transformers/modeling_openai.py:513:            All labels set to ``-100`` are ignored (masked), the loss is only
src/transformers/modeling_openai.py:617:            All labels set to ``-100`` are ignored (masked), the loss is only

~~~

**Solver note**

~~~
The shifted loss (logits[:-1] against labels[1:]) is the target, and the existing test expecting seq_length is the unshifted behaviour, so I'm changing its expectation to seq_length - 1 and writing the tests first.


~~~

#### 8. bash

~~~
cd /testbed && grep -n "tie_projs\|cutoffs\|proj_share" src/transformers/configuration_transfo_xl.py; sed -n '/class LMOrderedIterator/,/class LMShuffled/p' src/transformers/tokenization_transfo_xl.py | head -70; grep -rn "crit\b" src/transformers/convert_transfo* | head
~~~

**Result 8**

~~~
exit code 0, 0.2s
46:            cutoffs (:obj:`List[int]`, optional, defaults to :obj:`[20000, 40000, 200000]`):
74:            proj_share_all_but_first (:obj:`boolean`, optional, defaults to :obj:`True`):
125:        cutoffs=[20000, 40000, 200000],
139:        proj_share_all_but_first=True,
158:        self.cutoffs = []
159:        self.cutoffs.extend(cutoffs)
161:        if proj_share_all_but_first:
162:            self.tie_projs = [False] + [True] * len(self.cutoffs)
164:            self.tie_projs = [False] + [False] * len(self.cutoffs)
class LMOrderedIterator(object):
    def __init__(self, data, bsz, bptt, device="cpu", ext_len=None):
        """
            data -- LongTensor -- the LongTensor is strictly ordered
        """
        self.bsz = bsz
        self.bptt = bptt
        self.ext_len = ext_len if ext_len is not None else 0

        self.device = device

        # Work out how cleanly we can divide the dataset into bsz parts.
        self.n_step = data.size(0) // bsz

        # Trim off any extra elements that wouldn't cleanly fit (remainders).
        data = data.narrow(0, 0, self.n_step * bsz)

        # Evenly divide the data across the bsz batches.
        self.data = data.view(bsz, -1).t().contiguous().to(device)

        # Number of mini-batches
        self.n_batch = (self.n_step + self.bptt - 1) // self.bptt

    def get_batch(self, i, bptt=None):
        if bptt is None:
            bptt = self.bptt
        seq_len = min(bptt, self.data.size(0) - 1 - i)

        end_idx = i + seq_len
        beg_idx = max(0, i - self.ext_len)

        data = self.data[beg_idx:end_idx]
        target = self.data[i + 1 : i + 1 + seq_len]

        data_out = data.transpose(0, 1).contiguous().to(self.device)
        target_out = target.transpose(0, 1).contiguous().to(self.device)

        return data_out, target_out, seq_len

    def get_fixlen_iter(self, start=0):
        for i in range(start, self.data.size(0) - 1, self.bptt):
            yield self.get_batch(i)

    def get_varlen_iter(self, start=0, std=5, min_len=5, max_deviation=3):
        max_len = self.bptt + max_deviation * std
        i = start
        while True:
            bptt = self.bptt if np.random.random() < 0.95 else self.bptt / 2.0
            bptt = min(max_len, max(min_len, int(np.random.normal(bptt, std))))
            data, target, seq_len = self.get_batch(i, bptt)
            i += seq_len
            yield data, target, seq_len
            if i >= self.data.size(0) - 2:
                break

    def __iter__(self):
        return self.get_fixlen_iter()


class LMShuffledIterator(object):

~~~

#### 9. edit

~~~
{
 "path": "tests/test_modeling_transfo_xl.py",
 "old": "            self.parent.assertListEqual(list(result[\"loss_1\"].size()), [self.batch_size, self.seq_length])",
 "new": "            self.parent.assertListEqual(list(result[\"loss_1\"].size()), [self.batch_size, self.seq_length - 1])"
}
~~~

**Result 9**

~~~
Edited tests/test_modeling_transfo_xl.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "tests/test_modeling_transfo_xl.py",
 "old": "            self.parent.assertListEqual(list(result[\"loss_2\"].size()), [self.batch_size, self.seq_length])",
 "new": "            self.parent.assertListEqual(list(result[\"loss_2\"].size()), [self.batch_size, self.seq_length - 1])"
}
~~~

**Result 10**

~~~
Edited tests/test_modeling_transfo_xl.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/test_modeling_transfo_xl.py",
 "old": "        self.model_tester.check_transfo_xl_lm_head_output(output_result)\n\n    @slow\n    def test_model_from_pretrained(self):",
 "new": "        self.model_tester.check_transfo_xl_lm_head_output(output_result)\n\n    def check_loss_is_shifted(self, model, labels, **inputs):\n        # Tokens < n predict n, as in the other LM head models\n        with torch.no_grad():\n            log_probs = model(**inputs)[0]\n            loss, logits = model(labels=labels, **inputs)[:2]\n        self.assertIsNone(logits)\n        batch_size, seq_length = labels.shape\n        self.assertListEqual(list(log_probs.size()), [batch_size, seq_length, model.config.vocab_size])\n        self.assertListEqual(list(loss.size()), [batch_size, seq_length - 1])\n\n        expected = torch.nn.functional.nll_loss(\n            log_probs[:, :-1].reshape(-1, log_probs.size(-1)), labels[:, 1:].reshape(-1), reduction=\"none\"\n        )\n        # The adaptive softmax groups the losses by cluster, so compare them independently of their order\n        self.assertTrue(torch.allclose(loss.view(-1).sort()[0], expected.sort()[0], atol=1e-4))\n\n    def test_transfo_xl_lm_head_shifts_labels(self):\n        self.model_tester.set_seed()\n        config, input_ids_1, input_ids_2, lm_labels = self.model_tester.prepare_config_and_inputs()\n        model = TransfoXLLMHeadModel(config).to(torch_device).eval()\n\n        self.check_loss_is_shifted(model, input_ids_1, input_ids=input_ids_1)\n        self.check_loss_is_shifted(model, lm_labels, input_ids=input_ids_1)\n        self.check_loss_is_shifted(model, lm_labels, input_ids=input_ids_2, mems=model(input_ids_1)[1])\n\n        inputs_embeds = model.get_input_embeddings()(input_ids_1)\n        self.check_loss_is_shifted(model, input_ids_1, inputs_embeds=inputs_embeds)\n\n        # -100 is ignored\n        masked_labels = lm_labels.clone()\n        masked_labels[:, 3] = -100\n        self.check_loss_is_shifted(model, masked_labels, input_ids=input_ids_1)\n\n    def test_transfo_xl_lm_head_shifts_labels_without_clusters(self):\n        self.model_tester.set_seed()\n        config, input_ids_1, _, _ = self.model_tester.prepare_config_and_inputs()\n        config.cutoffs = []\n        config.div_val = 1\n        config.tie_projs = [False]\n        model = TransfoXLLMHeadModel(config).to(torch_device).eval()\n        self.check_loss_is_shifted(model, input_ids_1, input_ids=input_ids_1)\n\n    def test_transfo_xl_lm_head_single_token_has_no_loss(self):\n        config = self.model_tester.prepare_config_and_inputs()[0]\n        model = TransfoXLLMHeadModel(config).to(torch_device).eval()\n        test_tensor = torch.tensor([[0]], dtype=torch.long, device=torch_device)\n        loss = model(input_ids=test_tensor, labels=test_tensor)[0]\n        self.assertListEqual(list(loss.size()), [1, 0])\n        self.assertTrue(torch.isnan(loss.mean()).item())\n\n    @slow\n    def test_model_from_pretrained(self):"
}
~~~

**Result 11**

~~~
Edited tests/test_modeling_transfo_xl.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed && python -m pytest -q tests/test_modeling_transfo_xl.py -k lm_head 2>&1 | grep -E "^E  |^FAILED|passed|failed"
~~~

**Result 12**

~~~
exit code 0, 7.6s
E   AssertionError: Lists differ: [13, 7] != [13, 6]
E
E   First differing element 1:
E   7
E   6
E
E   - [13, 7]
E   ?      ^
E
E   + [13, 6]
E   ?      ^
E   AssertionError: Lists differ: [13, 7] != [13, 6]
E
E   First differing element 1:
E   7
E   6
E
E   - [13, 7]
E   ?      ^
E
E   + [13, 6]
E   ?      ^
E   AssertionError: Lists differ: [13, 7] != [13, 6]
E
E   First differing element 1:
E   7
E   6
E
E   - [13, 7]
E   ?      ^
E
E   + [13, 6]
E   ?      ^
E       AssertionError: Lists differ: [1, 1] != [1, 0]
E
E       First differing element 1:
E       1
E       0
E
E       - [1, 1]
E       ?     ^
E
E       + [1, 0]
E       ?     ^
FAILED tests/test_modeling_transfo_xl.py::TransfoXLModelTest::test_transfo_xl_lm_head
FAILED tests/test_modeling_transfo_xl.py::TransfoXLModelTest::test_transfo_xl_lm_head_shifts_labels
FAILED tests/test_modeling_transfo_xl.py::TransfoXLModelTest::test_transfo_xl_lm_head_shifts_labels_without_clusters
FAILED tests/test_modeling_transfo_xl.py::TransfoXLModelTest::test_transfo_xl_lm_head_single_token_has_no_loss
4 failed, 2 passed, 21 deselected in 6.64s

~~~

**Assistant**

~~~
All four fail for the reason in the issue. Now the fix, made in the model like its siblings, so the adaptive softmax keeps its documented flat `[len*bsz]` contract.
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/modeling_transfo_xl.py",
 "old": "        softmax_output = self.crit(pred_hid.view(-1, pred_hid.size(-1)), labels)\n        if labels is None:\n            softmax_output = softmax_output.view(bsz, tgt_len, -1)\n            outputs = [softmax_output] + outputs\n        else:\n            softmax_output = softmax_output.view(bsz, tgt_len)\n            outputs = [softmax_output, None] + outputs",
 "new": "        if labels is None:\n            softmax_output = self.crit(pred_hid.view(-1, pred_hid.size(-1)))\n            softmax_output = softmax_output.view(bsz, tgt_len, -1)\n            outputs = [softmax_output] + outputs\n        else:\n            # Shift so that tokens < n predict n\n            shift_hid = pred_hid[:, :-1].contiguous()\n            shift_labels = labels[:, 1:].contiguous()\n            # Flatten the tokens\n            loss = self.crit(shift_hid.view(-1, shift_hid.size(-1)), shift_labels.view(-1))\n            loss = loss.view(bsz, tgt_len - 1)\n            outputs = [loss, None] + outputs"
}
~~~

**Result 13**

~~~
Edited src/transformers/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/modeling_transfo_xl.py",
 "old": "            Note that the labels **are shifted** inside the model, i.e. you can set ``lm_labels = input_ids``",
 "new": "            Note that the labels **are shifted** inside the model, i.e. you can set ``labels = input_ids``"
}
~~~

**Result 14**

~~~
Edited src/transformers/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/modeling_transfo_xl.py",
 "old": "        loss (:obj:`torch.FloatTensor` of shape `(batch_size, sequence_length)`, `optional`, returned when ``labels`` is provided)\n            Language modeling loss.",
 "new": "        loss (:obj:`torch.FloatTensor` of shape `(batch_size, sequence_length - 1)`, `optional`, returned when ``labels`` is provided)\n            Language modeling loss (not reduced). There is no loss for the last token, as it has no next label."
}
~~~

**Result 15**

~~~
Edited src/transformers/modeling_transfo_xl.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/test_modeling_transfo_xl.py tests/test_modeling_tf_transfo_xl.py 2>&1 | grep -E \"^E  |^FAILED|passed|failed\"\ncat > /tmp/issue.py <<'E'\nimport torch\nfrom transformers import TransfoXLConfig, TransfoXLLMHeadModel\n\nconfig = TransfoXLConfig()\nlm = TransfoXLLMHeadModel(config)\ntest_tensor = torch.LongTensor([[0]])\nprint(lm(input_ids=test_tensor, labels=test_tensor)[0])\nE\npython /tmp/issue.py 2>&1 | tail -3; black --version && black --check --line-length 119 --target-version py35 src/transformers/modeling_transfo_xl.py tests/test_modeling_transfo_xl.py; flake8 src/transformers/modeling_transfo_xl.py tests/test_modeling_transfo_xl.py; git status --short",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 27.6s
41 passed, 4 skipped, 3 warnings in 13.75s
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:08:41.706940: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
tensor([], size=(1, 0))
/usr/bin/bash: line 11: black: command not found
/usr/bin/bash: line 11: flake8: command not found
 M src/transformers/modeling_transfo_xl.py
 M tests/test_modeling_transfo_xl.py

~~~

**Assistant**

~~~
`TransfoXLLMHeadModel` now shifts labels internally, so you can train with `labels=input_ids` as the docs say. Position `n` is scored against label `n + 1`, as in GPT2, CTRL and OpenAI GPT.

The issue's example now prints `tensor([], size=(1, 0))`: one token has no next label, so there is no loss. Its `.mean()` is `nan`, matching GPT2. The PyTorch and TF Transformer-XL tests pass (41 passed, 4 skipped); `black` and `flake8` aren't installed here, so I couldn't check style.

**The fix:** it is in `forward` in `src/transformers/modeling_transfo_xl.py`. The loss is still unreduced, but its shape is now `(batch_size, sequence_length - 1)`. I updated the docstring to match. Calls without labels behave as before.

**Existing test conflict:** `test_transfo_xl_lm_head` asserted a loss of shape `[batch_size, seq_length]`, which is the behaviour the issue reports as a bug. I changed both assertions to `seq_length - 1`; the old version of that test will fail against this fix.

**New tests:** they compare the loss with the shifted log-probabilities for `input_ids`, `inputs_embeds`, `mems`, `-100` labels and a model without clusters, plus the single-token case.

I noticed these related problems and left them alone:
- **TensorFlow model:** `TFTransfoXLLMHeadModel` also computes its loss on unshifted labels. Its docs don't promise a shift, and the issue is about the PyTorch model.
- **Example script:** `examples/contrib/run_transfo_xl.py` still passes `lm_labels=`, which `forward` no longer accepts. Its targets are already shifted, so just renaming the argument to `labels` would shift them twice.
- **Loss order:** with clusters, the adaptive softmax groups losses by cluster, so entries don't line up with token positions. The sum and mean are unaffected.
- **`-100` labels:** with clusters, ignored positions count as 0 in the mean. Without clusters, the code has no handling for `-100`, so I expect it to raise an error (not tested).
~~~

Session completed.
