# huggingface__transformers-7374

Local evaluation result: unresolved.

Submitted patch SHA-256: `e9d389dd61f9220316ce47e29ea35cb82c049cd1b6dcd63c7e6455a98bf84abb`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; ls tests | grep -i funnel; grep -n "float()\|dtype\|einsum\|torch.zeros\|torch.arange\|1e30\|1e6\|softmax\|device" src/transformers/modeling_funnel.py; python -c 'import torch,transformers; print(torch.__version__, transformers.__file__, torch.cuda.is_available())'
~~~

#### 2. view

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "start": 75,
 "end": 800
}
~~~

#### 3. bash

~~~
cd /testbed && cat tests/test_modeling_funnel.py; git log --oneline -5 -- src/transformers/modeling_funnel.py tests/test_modeling_funnel.py; grep -rn "fp16\|\.half()" tests/*.py | head -40
~~~

**Result 1**

~~~
exit code 0, 7.1s
eadd870b [seq2seq] make it easier to run the scripts (#7274)
8d3bb781 Formatter (#7368)
7dfdf793 Fixing case in which `Trainer` hung while saving model in distributed training (#7365)
test_modeling_funnel.py
test_modeling_tf_funnel.py
test_tokenization_funnel.py
66:INF = 1e6
196:        position_embeds = self.get_position_embeds(seq_len, input_embeds.dtype, input_embeds.device)
213:    def get_position_embeds(self, seq_len, dtype, device):
230:            pos_seq = torch.arange(0, seq_len, 1.0, dtype=dtype, device=device)
231:            freq_seq = torch.arange(0, d_model // 2, 1.0, dtype=dtype, device=device)
247:            freq_seq = torch.arange(0, d_model // 2, 1.0, dtype=dtype, device=device)
250:            rel_pos_id = torch.arange(-seq_len * 2, seq_len * 2, 1.0, dtype=dtype, device=device)
257:            pos = torch.arange(0, seq_len, dtype=dtype, device=device)
318:        return torch.arange(max_dist, min_dist - 1, -stride, dtype=torch.long, device=pos.device)
370:        tensor = tensor.float()
425:    # idxs = context_len + torch.arange(0, context_len).unsqueeze(0) - torch.arange(0, seq_len).unsqueeze(1)
450:        self.r_w_bias = nn.Parameter(torch.zeros([n_head, d_head]))
451:        self.r_r_bias = nn.Parameter(torch.zeros([n_head, d_head]))
452:        self.r_kernel = nn.Parameter(torch.zeros([d_model, n_head, d_head]))
453:        self.r_s_bias = nn.Parameter(torch.zeros([n_head, d_head]))
454:        self.seg_embed = nn.Parameter(torch.zeros([2, n_head, d_head]))
473:            q_r_attention = torch.einsum("binh,dnh->bind", q_head + u, w_r)
478:            positional_attn = torch.einsum("bind,jd->bnij", q_r_attention_1, psi) + torch.einsum(
492:            r_head = torch.einsum("td,dnh->tnh", r, w_r)
494:            positional_attn = torch.einsum("binh,tnh->bnit", q_head + v, r_head)
512:        token_type_bias = torch.einsum("bind,snd->bnis", q_head + r_s_bias, self.seg_embed)
545:        content_score = torch.einsum("bind,bjnd->bnij", q_head + r_w_bias, k_head)
553:        dtype = attn_score.dtype
554:        attn_score = attn_score.float()
557:            attn_score = attn_score - INF * attention_mask[:, None, None].float()
559:        attn_prob = torch.softmax(attn_score, dim=-1, dtype=dtype)
563:        attn_vec = torch.einsum("bnij,bjnd->bind", attn_prob, v_head)
816:            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
939:        device = input_ids.device if input_ids is not None else inputs_embeds.device
942:            attention_mask = torch.ones(input_shape, device=device)
944:            token_type_ids = torch.zeros(input_shape, dtype=torch.long, device=device)
1014:        device = input_ids.device if input_ids is not None else inputs_embeds.device
1017:            attention_mask = torch.ones(input_shape, device=device)
1019:            token_type_ids = torch.zeros(input_shape, dtype=torch.long, device=device)
1136:                loss = loss_fct(active_logits, active_labels.float())
1138:                loss = loss_fct(logits.view(-1, discriminator_sequence_output.shape[1]), labels.float())
1301:    the first timestep of the last hidden state, and a softmax) e.g. for RocStories/SWAG tasks. """,
2.4.1+cu121 /testbed/src/transformers/__init__.py False

~~~

**Result 2**

~~~
/testbed/src/transformers/modeling_funnel.py, lines 75-800 of 1551
75	        import tensorflow as tf
76	    except ImportError:
77	        logger.error(
78	            "Loading a TensorFlow model in PyTorch, requires TensorFlow to be installed. Please see "
79	            "https://www.tensorflow.org/install/ for installation instructions."
80	        )
81	        raise
82	    tf_path = os.path.abspath(tf_checkpoint_path)
83	    logger.info("Converting TensorFlow checkpoint from {}".format(tf_path))
84	    # Load weights from TF model
85	    init_vars = tf.train.list_variables(tf_path)
86	    names = []
87	    arrays = []
88	    for name, shape in init_vars:
89	        logger.info("Loading TF weight {} with shape {}".format(name, shape))
90	        array = tf.train.load_variable(tf_path, name)
91	        names.append(name)
92	        arrays.append(array)
93
94	    _layer_map = {
95	        "k": "k_head",
96	        "q": "q_head",
97	        "v": "v_head",
98	        "o": "post_proj",
99	        "layer_1": "linear_1",
100	        "layer_2": "linear_2",
101	        "rel_attn": "attention",
102	        "ff": "ffn",
103	        "kernel": "weight",
104	        "gamma": "weight",
105	        "beta": "bias",
106	        "lookup_table": "weight",
107	        "word_embedding": "word_embeddings",
108	        "input": "embeddings",
109	    }
110
111	    for name, array in zip(names, arrays):
112	        name = name.split("/")
113	        # adam_v and adam_m are variables used in AdamWeightDecayOptimizer to calculated m and v
114	        # which are not required for using pretrained model
115	        if any(
116	            n in ["adam_v", "adam_m", "AdamWeightDecayOptimizer", "AdamWeightDecayOptimizer_1", "global_step"]
117	            for n in name
118	        ):
119	            logger.info("Skipping {}".format("/".join(name)))
120	            continue
121	        if name[0] == "generator":
122	            continue
123	        pointer = model
124	        skipped = False
125	        for m_name in name[1:]:
126	            if not isinstance(pointer, FunnelPositionwiseFFN) and re.fullmatch(r"layer_\d+", m_name):
127	                layer_index = int(re.search(r"layer_(\d+)", m_name).groups()[0])
128	                if layer_index < config.num_hidden_layers:
129	                    block_idx = 0
130	                    while layer_index >= config.block_sizes[block_idx]:
131	                        layer_index -= config.block_sizes[block_idx]
132	                        block_idx += 1
133	                    pointer = pointer.blocks[block_idx][layer_index]
134	                else:
135	                    layer_index -= config.num_hidden_layers
136	                    pointer = pointer.layers[layer_index]
137	            elif m_name == "r" and isinstance(pointer, FunnelRelMultiheadAttention):
138	                pointer = pointer.r_kernel
139	                break
140	            elif m_name in _layer_map:
141	                pointer = getattr(pointer, _layer_map[m_name])
142	            else:
143	                try:
144	                    pointer = getattr(pointer, m_name)
145	                except AttributeError:
146	                    print("Skipping {}".format("/".join(name)), array.shape)
147	                    skipped = True
148	                    break
149	        if not skipped:
150	            if len(pointer.shape) != len(array.shape):
151	                array = array.reshape(pointer.shape)
152	            if m_name == "kernel":
153	                array = np.transpose(array)
154	            pointer.data = torch.from_numpy(array)
155
156	    return model
157
158
159	class FunnelEmbeddings(nn.Module):
160	    def __init__(self, config):
161	        super().__init__()
162	        self.word_embeddings = nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
163	        self.layer_norm = nn.LayerNorm(config.d_model, eps=config.layer_norm_eps)
164	        self.dropout = nn.Dropout(config.hidden_dropout)
165
166	    def forward(self, input_ids=None, inputs_embeds=None):
167	        if inputs_embeds is None:
168	            inputs_embeds = self.word_embeddings(input_ids)
169	        embeddings = self.layer_norm(inputs_embeds)
170	        embeddings = self.dropout(embeddings)
171	        return embeddings
172
173
174	class FunnelAttentionStructure(nn.Module):
175	    """
176	    Contains helpers for `FunnelRelMultiheadAttention `.
177	    """
178
179	    cls_token_type_id: int = 2
180
181	    def __init__(self, config):
182	        super().__init__()
183	        self.config = config
184	        self.sin_dropout = nn.Dropout(config.hidden_dropout)
185	        self.cos_dropout = nn.Dropout(config.hidden_dropout)
186	        # Track where we are at in terms of pooling from the original input, e.g., by how much the sequence length was
187	        # dividide.
188	        self.pooling_mult = None
189
190	    def init_attention_inputs(self, input_embeds, attention_mask=None, token_type_ids=None):
191	        """ Returns the attention inputs associated to the inputs of the model. """
192	        # input_embeds has shape batch_size x seq_len x d_model
193	        # attention_mask and token_type_ids have shape batch_size x seq_len
194	        self.pooling_mult = 1
195	        self.seq_len = seq_len = input_embeds.size(1)
196	        position_embeds = self.get_position_embeds(seq_len, input_embeds.dtype, input_embeds.device)
197	        token_type_mat = self.token_type_ids_to_mat(token_type_ids) if token_type_ids is not None else None
198	        cls_mask = (
199	            F.pad(input_embeds.new_ones([seq_len - 1, seq_len - 1]), (1, 0, 1, 0))
200	            if self.config.separate_cls
201	            else None
202	        )
203	        return (position_embeds, token_type_mat, attention_mask, cls_mask)
204
205	    def token_type_ids_to_mat(self, token_type_ids):
206	        """Convert `token_type_ids` to `token_type_mat`."""
207	        token_type_mat = token_type_ids[:, :, None] == token_type_ids[:, None]
208	        # Treat <cls> as in the same segment as both A & B
209	        cls_ids = token_type_ids == self.cls_token_type_id
210	        cls_mat = cls_ids[:, :, None] | cls_ids[:, None]
211	        return cls_mat | token_type_mat
212
213	    def get_position_embeds(self, seq_len, dtype, device):
214	        """
215	        Create and cache inputs related to relative position encoding. Those are very different depending on whether we
216	        are using the factorized or the relative shift attention:
217
218	        For the factorized attention, it returns the matrices (phi, pi, psi, omega) used in the paper, appendix A.2.2,
219	        final formula.
220
221	        For the relative shif attention, it returns all possible vectors R used in the paper, appendix A.2.1, final
222	        formula.
223
224	        Paper link: https://arxiv.org/abs/2006.03236
225	        """
226	        d_model = self.config.d_model
227	        if self.config.attention_type == "factorized":
228	            # Notations from the paper, appending A.2.2, final formula.
229	            # We need to create and return the matrics phi, psi, pi and omega.
230	            pos_seq = torch.arange(0, seq_len, 1.0, dtype=dtype, device=device)
231	            freq_seq = torch.arange(0, d_model // 2, 1.0, dtype=dtype, device=device)
232	            inv_freq = 1 / (10000 ** (freq_seq / (d_model // 2)))
233	            sinusoid = pos_seq[:, None] * inv_freq[None]
234	            sin_embed = torch.sin(sinusoid)
235	            sin_embed_d = self.sin_dropout(sin_embed)
236	            cos_embed = torch.cos(sinusoid)
237	            cos_embed_d = self.cos_dropout(cos_embed)
238	            # This is different from the formula on the paper...
239	            phi = torch.cat([sin_embed_d, sin_embed_d], dim=-1)
240	            psi = torch.cat([cos_embed, sin_embed], dim=-1)
241	            pi = torch.cat([cos_embed_d, cos_embed_d], dim=-1)
242	            omega = torch.cat([-sin_embed, cos_embed], dim=-1)
243	            return (phi, pi, psi, omega)
244	        else:
245	            # Notations from the paper, appending A.2.1, final formula.
246	            # We need to create and return all the possible vectors R for all blocks and shifts.
247	            freq_seq = torch.arange(0, d_model // 2, 1.0, dtype=dtype, device=device)
248	            inv_freq = 1 / (10000 ** (freq_seq / (d_model // 2)))
249	            # Maximum relative positions for the first input
250	            rel_pos_id = torch.arange(-seq_len * 2, seq_len * 2, 1.0, dtype=dtype, device=device)
251	            zero_offset = seq_len * 2
252	            sinusoid = rel_pos_id[:, None] * inv_freq[None]
253	            sin_embed = self.sin_dropout(torch.sin(sinusoid))
254	            cos_embed = self.cos_dropout(torch.cos(sinusoid))
255	            pos_embed = torch.cat([sin_embed, cos_embed], dim=-1)
256
257	            pos = torch.arange(0, seq_len, dtype=dtype, device=device)
258	            pooled_pos = pos
259	            position_embeds_list = []
260	            for block_index in range(0, self.config.num_blocks):
261	                # For each block with block_index > 0, we need two types position embeddings:
262	                #   - Attention(pooled-q, unpooled-kv)
263	                #   - Attention(pooled-q, pooled-kv)
264	                # For block_index = 0 we only need the second one and leave the first one as None.
265
266	                # First type
267	                if block_index == 0:
268	                    position_embeds_pooling = None
269	                else:
270	                    pooled_pos = self.stride_pool_pos(pos, block_index)
271
272	                    # construct rel_pos_id
273	                    stride = 2 ** (block_index - 1)
274	                    rel_pos = self.relative_pos(pos, stride, pooled_pos, shift=2)
275	                    rel_pos = rel_pos[:, None] + zero_offset
276	                    rel_pos = rel_pos.expand(rel_pos.size(0), d_model)
277	                    position_embeds_pooling = torch.gather(pos_embed, 0, rel_pos)
278
279	                # Second type
280	                pos = pooled_pos
281	                stride = 2 ** block_index
282	                rel_pos = self.relative_pos(pos, stride)
283
284	                rel_pos = rel_pos[:, None] + zero_offset
285	                rel_pos = rel_pos.expand(rel_pos.size(0), d_model)
286	                position_embeds_no_pooling = torch.gather(pos_embed, 0, rel_pos)
287
288	                position_embeds_list.append([position_embeds_no_pooling, position_embeds_pooling])
289	            return position_embeds_list
290
291	    def stride_pool_pos(self, pos_id, block_index):
292	        """
293	        Pool `pos_id` while keeping the cls token separate (if `config.separate_cls=True`).
294	        """
295	        if self.config.separate_cls:
296	            # Under separate <cls>, we treat the <cls> as the first token in
297	            # the previous block of the 1st real block. Since the 1st real
298	            # block always has position 1, the position of the previous block
299	            # will be at `1 - 2 ** block_index`.
300	            cls_pos = pos_id.new_tensor([-(2 ** block_index) + 1])
301	            pooled_pos_id = pos_id[1:-1] if self.config.truncate_seq else pos_id[1:]
302	            return torch.cat([cls_pos, pooled_pos_id[::2]], 0)
303	        else:
304	            return pos_id[::2]
305
306	    def relative_pos(self, pos, stride, pooled_pos=None, shift=1):
307	        """
308	        Build the relative positional vector between `pos` and `pooled_pos`.
309	        """
310	        if pooled_pos is None:
311	            pooled_pos = pos
312
313	        ref_point = pooled_pos[0] - pos[0]
314	        num_remove = shift * len(pooled_pos)
315	        max_dist = ref_point + num_remove * stride
316	        min_dist = pooled_pos[0] - pos[-1]
317
318	        return torch.arange(max_dist, min_dist - 1, -stride, dtype=torch.long, device=pos.device)
319
320	    def stride_pool(self, tensor, axis):
321	        """
322	        Perform pooling by stride slicing the tensor along the given axis.
323	        """
324	        if tensor is None:
325	            return None
326
327	        # Do the stride pool recursively if axis is a list or a tuple of ints.
328	        if isinstance(axis, (list, tuple)):
329	            for ax in axis:
330	                tensor = self.stride_pool(tensor, ax)
331	            return tensor
332
333	        # Do the stride pool recursively if tensor is a list or tuple of tensors.
334	        if isinstance(tensor, (tuple, list)):
335	            return type(tensor)(self.stride_pool(x, axis) for x in tensor)
336
337	        # Deal with negative axis
338	        axis %= tensor.ndim
339
340	        axis_slice = (
341	            slice(None, -1, 2) if self.config.separate_cls and self.config.truncate_seq else slice(None, None, 2)
342	        )
343	        enc_slice = [slice(None)] * axis + [axis_slice]
344	        if self.config.separate_cls:
345	            cls_slice = [slice(None)] * axis + [slice(None, 1)]
346	            tensor = torch.cat([tensor[cls_slice], tensor], axis=axis)
347	        return tensor[enc_slice]
348
349	    def pool_tensor(self, tensor, mode="mean", stride=2):
350	        """Apply 1D pooling to a tensor of size [B x T (x H)]."""
351	        if tensor is None:
352	            return None
353
354	        # Do the pool recursively if tensor is a list or tuple of tensors.
355	        if isinstance(tensor, (tuple, list)):
356	            return type(tensor)(self.pool_tensor(tensor, mode=mode, stride=stride) for x in tensor)
357
358	        if self.config.separate_cls:
359	            suffix = tensor[:, :-1] if self.config.truncate_seq else tensor
360	            tensor = torch.cat([tensor[:, :1], suffix], dim=1)
361
362	        ndim = tensor.ndim
363	        if ndim == 2:
364	            tensor = tensor[:, None, :, None]
365	        elif ndim == 3:
366	            tensor = tensor[:, None, :, :]
367	        # Stride is applied on the second-to-last dimension.
368	        stride = (stride, 1)
369
370	        tensor = tensor.float()
371	        if mode == "mean":
372	            tensor = F.avg_pool2d(tensor, stride, stride=stride, ceil_mode=True)
373	        elif mode == "max":
374	            tensor = F.max_pool2d(tensor, stride, stride=stride, ceil_mode=True)
375	        elif mode == "min":
376	            tensor = -F.max_pool2d(-tensor, stride, stride=stride, ceil_mode=True)
377	        else:
378	            raise NotImplementedError("The supported modes are 'mean', 'max' and 'min'.")
379
380	        if ndim == 2:
381	            return tensor[:, 0, :, 0]
382	        elif ndim == 3:
383	            return tensor[:, 0]
384	        return tensor
385
386	    def pre_attention_pooling(self, output, attention_inputs):
387	        """ Pool `output` and the proper parts of `attention_inputs` before the attention layer. """
388	        position_embeds, token_type_mat, attention_mask, cls_mask = attention_inputs
389	        if self.config.pool_q_only:
390	            if self.config.attention_type == "factorized":
391	                position_embeds = self.stride_pool(position_embeds[:2], 0) + position_embeds[2:]
392	            token_type_mat = self.stride_pool(token_type_mat, 1)
393	            cls_mask = self.stride_pool(cls_mask, 0)
394	            output = self.pool_tensor(output, mode=self.config.pooling_type)
395	        else:
396	            self.pooling_mult *= 2
397	            if self.config.attention_type == "factorized":
398	                position_embeds = self.stride_pool(position_embeds, 0)
399	            token_type_mat = self.stride_pool(token_type_mat, [1, 2])
400	            cls_mask = self.stride_pool(cls_mask, [1, 2])
401	            attention_mask = self.pool_tensor(attention_mask, mode="min")
402	            output = self.pool_tensor(output, mode=self.config.pooling_type)
403	        attention_inputs = (position_embeds, token_type_mat, attention_mask, cls_mask)
404	        return output, attention_inputs
405
406	    def post_attention_pooling(self, attention_inputs):
407	        """ Pool the proper parts of `attention_inputs` after the attention layer. """
408	        position_embeds, token_type_mat, attention_mask, cls_mask = attention_inputs
409	        if self.config.pool_q_only:
410	            self.pooling_mult *= 2
411	            if self.config.attention_type == "factorized":
412	                position_embeds = position_embeds[:2] + self.stride_pool(position_embeds[2:], 0)
413	            token_type_mat = self.stride_pool(token_type_mat, 2)
414	            cls_mask = self.stride_pool(cls_mask, 1)
415	            attention_mask = self.pool_tensor(attention_mask, mode="min")
416	        attention_inputs = (position_embeds, token_type_mat, attention_mask, cls_mask)
417	        return attention_inputs
418
419
420	def _relative_shift_gather(positional_attn, context_len, shift):
421	    batch_size, n_head, seq_len, max_rel_len = positional_attn.shape
422	    # max_rel_len = 2 * context_len + shift -1 is the numbers of possible relative positions i-j
423
424	    # What's next is the same as doing the following gather, which might be clearer code but less efficient.
425	    # idxs = context_len + torch.arange(0, context_len).unsqueeze(0) - torch.arange(0, seq_len).unsqueeze(1)
426	    # # matrix of context_len + i-j
427	    # return positional_attn.gather(3, idxs.expand([batch_size, n_head, context_len, context_len]))
428
429	    positional_attn = torch.reshape(positional_attn, [batch_size, n_head, max_rel_len, seq_len])
430	    positional_attn = positional_attn[:, :, shift:, :]
431	    positional_attn = torch.reshape(positional_attn, [batch_size, n_head, seq_len, max_rel_len - shift])
432	    positional_attn = positional_attn[..., :context_len]
433	    return positional_attn
434
435
436	class FunnelRelMultiheadAttention(nn.Module):
437	    def __init__(self, config, block_index):
438	        super().__init__()
439	        self.config = config
440	        self.block_index = block_index
441	        d_model, n_head, d_head = config.d_model, config.n_head, config.d_head
442
443	        self.hidden_dropout = nn.Dropout(config.hidden_dropout)
444	        self.attention_dropout = nn.Dropout(config.attention_dropout)
445
446	        self.q_head = nn.Linear(d_model, n_head * d_head, bias=False)
447	        self.k_head = nn.Linear(d_model, n_head * d_head)
448	        self.v_head = nn.Linear(d_model, n_head * d_head)
449
450	        self.r_w_bias = nn.Parameter(torch.zeros([n_head, d_head]))
451	        self.r_r_bias = nn.Parameter(torch.zeros([n_head, d_head]))
452	        self.r_kernel = nn.Parameter(torch.zeros([d_model, n_head, d_head]))
453	        self.r_s_bias = nn.Parameter(torch.zeros([n_head, d_head]))
454	        self.seg_embed = nn.Parameter(torch.zeros([2, n_head, d_head]))
455
456	        self.post_proj = nn.Linear(n_head * d_head, d_model)
457	        self.layer_norm = nn.LayerNorm(d_model, eps=config.layer_norm_eps)
458	        self.scale = 1.0 / (d_head ** 0.5)
459
460	    def relative_positional_attention(self, position_embeds, q_head, context_len, cls_mask=None):
461	        """ Relative attention score for the positional encodings """
462	        # q_head has shape batch_size x sea_len x n_head x d_head
463	        if self.config.attention_type == "factorized":
464	            # Notations from the paper, appending A.2.2, final formula (https://arxiv.org/abs/2006.03236)
465	            # phi and pi have shape seq_len x d_model, psi and omega have shape context_len x d_model
466	            phi, pi, psi, omega = position_embeds
467	            # Shape n_head x d_head
468	            u = self.r_r_bias * self.scale
469	            # Shape d_model x n_head x d_head
470	            w_r = self.r_kernel
471
472	            # Shape batch_size x sea_len x n_head x d_model
473	            q_r_attention = torch.einsum("binh,dnh->bind", q_head + u, w_r)
474	            q_r_attention_1 = q_r_attention * phi[:, None]
475	            q_r_attention_2 = q_r_attention * pi[:, None]
476
477	            # Shape batch_size x n_head x seq_len x context_len
478	            positional_attn = torch.einsum("bind,jd->bnij", q_r_attention_1, psi) + torch.einsum(
479	                "bind,jd->bnij", q_r_attention_2, omega
480	            )
481	        else:
482	            shift = 2 if q_head.shape[1] != context_len else 1
483	            # Notations from the paper, appending A.2.1, final formula (https://arxiv.org/abs/2006.03236)
484	            # Grab the proper positional encoding, shape max_rel_len x d_model
485	            r = position_embeds[self.block_index][shift - 1]
486	            # Shape n_head x d_head
487	            v = self.r_r_bias * self.scale
488	            # Shape d_model x n_head x d_head
489	            w_r = self.r_kernel
490
491	            # Shape max_rel_len x n_head x d_model
492	            r_head = torch.einsum("td,dnh->tnh", r, w_r)
493	            # Shape batch_size x n_head x seq_len x max_rel_len
494	            positional_attn = torch.einsum("binh,tnh->bnit", q_head + v, r_head)
495	            # Shape batch_size x n_head x seq_len x context_len
496	            positional_attn = _relative_shift_gather(positional_attn, context_len, shift)
497
498	        if cls_mask is not None:
499	            positional_attn *= cls_mask
500	        return positional_attn
501
502	    def relative_token_type_attention(self, token_type_mat, q_head, cls_mask=None):
503	        """ Relative attention score for the token_type_ids """
504	        if token_type_mat is None:
505	            return 0
506	        batch_size, seq_len, context_len = token_type_mat.shape
507	        # q_head has shape batch_size x seq_len x n_head x d_head
508	        # Shape n_head x d_head
509	        r_s_bias = self.r_s_bias * self.scale
510
511	        # Shape batch_size x n_head x seq_len x 2
512	        token_type_bias = torch.einsum("bind,snd->bnis", q_head + r_s_bias, self.seg_embed)
513	        # Shape batch_size x n_head x seq_len x context_len
514	        token_type_mat = token_type_mat[:, None].expand([batch_size, q_head.shape[2], seq_len, context_len])
515	        # Shapes batch_size x n_head x seq_len
516	        diff_token_type, same_token_type = torch.split(token_type_bias, 1, dim=-1)
517	        # Shape batch_size x n_head x seq_len x context_len
518	        token_type_attn = torch.where(
519	            token_type_mat, same_token_type.expand(token_type_mat.shape), diff_token_type.expand(token_type_mat.shape)
520	        )
521
522	        if cls_mask is not None:
523	            token_type_attn *= cls_mask
524	        return token_type_attn
525
526	    def forward(self, query, key, value, attention_inputs, output_attentions=False):
527	        # query has shape batch_size x seq_len x d_model
528	        # key and value have shapes batch_size x context_len x d_model
529	        position_embeds, token_type_mat, attention_mask, cls_mask = attention_inputs
530
531	        batch_size, seq_len, _ = query.shape
532	        context_len = key.shape[1]
533	        n_head, d_head = self.config.n_head, self.config.d_head
534
535	        # Shape batch_size x seq_len x n_head x d_head
536	        q_head = self.q_head(query).view(batch_size, seq_len, n_head, d_head)
537	        # Shapes batch_size x context_len x n_head x d_head
538	        k_head = self.k_head(key).view(batch_size, context_len, n_head, d_head)
539	        v_head = self.v_head(value).view(batch_size, context_len, n_head, d_head)
540
541	        q_head = q_head * self.scale
542	        # Shape n_head x d_head
543	        r_w_bias = self.r_w_bias * self.scale
544	        # Shapes batch_size x n_head x seq_len x context_len
545	        content_score = torch.einsum("bind,bjnd->bnij", q_head + r_w_bias, k_head)
546	        positional_attn = self.relative_positional_attention(position_embeds, q_head, context_len, cls_mask)
547	        token_type_attn = self.relative_token_type_attention(token_type_mat, q_head, cls_mask)
548
549	        # merge attention scores
550	        attn_score = content_score + positional_attn + token_type_attn
551
552	        # precision safe in case of mixed precision training
553	        dtype = attn_score.dtype
554	        attn_score = attn_score.float()
555	        # perform masking
556	        if attention_mask is not None:
557	            attn_score = attn_score - INF * attention_mask[:, None, None].float()
558	        # attention probability
559	        attn_prob = torch.softmax(attn_score, dim=-1, dtype=dtype)
560	        attn_prob = self.attention_dropout(attn_prob)
561
562	        # attention output, shape batch_size x seq_len x n_head x d_head
563	        attn_vec = torch.einsum("bnij,bjnd->bind", attn_prob, v_head)
564
565	        # Shape shape batch_size x seq_len x d_model
566	        attn_out = self.post_proj(attn_vec.reshape(batch_size, seq_len, n_head * d_head))
567	        attn_out = self.hidden_dropout(attn_out)
568
569	        output = self.layer_norm(query + attn_out)
570	        return (output, attn_prob) if output_attentions else (output,)
571
572
573	class FunnelPositionwiseFFN(nn.Module):
574	    def __init__(self, config):
575	        super().__init__()
576	        self.linear_1 = nn.Linear(config.d_model, config.d_inner)
577	        self.activation_function = ACT2FN[config.hidden_act]
578	        self.activation_dropout = nn.Dropout(config.activation_dropout)
579	        self.linear_2 = nn.Linear(config.d_inner, config.d_model)
580	        self.dropout = nn.Dropout(config.hidden_dropout)
581	        self.layer_norm = nn.LayerNorm(config.d_model, config.layer_norm_eps)
582
583	    def forward(self, hidden):
584	        h = self.linear_1(hidden)
585	        h = self.activation_function(h)
586	        h = self.activation_dropout(h)
587	        h = self.linear_2(h)
588	        h = self.dropout(h)
589	        return self.layer_norm(hidden + h)
590
591
592	class FunnelLayer(nn.Module):
593	    def __init__(self, config, block_index):
594	        super().__init__()
595	        self.attention = FunnelRelMultiheadAttention(config, block_index)
596	        self.ffn = FunnelPositionwiseFFN(config)
597
598	    def forward(self, query, key, value, attention_inputs, output_attentions=False):
599	        attn = self.attention(query, key, value, attention_inputs, output_attentions=output_attentions)
600	        output = self.ffn(attn[0])
601	        return (output, attn[1]) if output_attentions else (output,)
602
603
604	class FunnelEncoder(nn.Module):
605	    def __init__(self, config):
606	        super().__init__()
607	        self.config = config
608	        self.attention_structure = FunnelAttentionStructure(config)
609	        self.blocks = nn.ModuleList(
610	            [
611	                nn.ModuleList([FunnelLayer(config, block_index) for _ in range(block_size)])
612	                for block_index, block_size in enumerate(config.block_sizes)
613	            ]
614	        )
615
616	    def forward(
617	        self,
618	        inputs_embeds,
619	        attention_mask=None,
620	        token_type_ids=None,
621	        output_attentions=False,
622	        output_hidden_states=False,
623	        return_dict=False,
624	    ):
625	        # The pooling is not implemented on long tensors, so we convert this mask.
626	        attention_mask = attention_mask.type_as(inputs_embeds)
627	        attention_inputs = self.attention_structure.init_attention_inputs(
628	            inputs_embeds,
629	            attention_mask=attention_mask,
630	            token_type_ids=token_type_ids,
631	        )
632	        hidden = inputs_embeds
633
634	        all_hidden_states = (inputs_embeds,) if output_hidden_states else None
635	        all_attentions = () if output_attentions else None
636
637	        for block_index, block in enumerate(self.blocks):
638	            pooling_flag = hidden.size(1) > (2 if self.config.separate_cls else 1)
639	            pooling_flag = pooling_flag and block_index > 0
640	            if pooling_flag:
641	                pooled_hidden, attention_inputs = self.attention_structure.pre_attention_pooling(
642	                    hidden, attention_inputs
643	                )
644	            for (layer_index, layer) in enumerate(block):
645	                for repeat_index in range(self.config.block_repeats[block_index]):
646	                    do_pooling = (repeat_index == 0) and (layer_index == 0) and pooling_flag
647	                    if do_pooling:
648	                        query = pooled_hidden
649	                        key = value = hidden if self.config.pool_q_only else pooled_hidden
650	                    else:
651	                        query = key = value = hidden
652	                    layer_output = layer(query, key, value, attention_inputs, output_attentions=output_attentions)
653	                    hidden = layer_output[0]
654	                    if do_pooling:
655	                        attention_inputs = self.attention_structure.post_attention_pooling(attention_inputs)
656
657	                    if output_attentions:
658	                        all_attentions = all_attentions + layer_output[1:]
659	                    if output_hidden_states:
660	                        all_hidden_states = all_hidden_states + (hidden,)
661
662	        if not return_dict:
663	            return tuple(v for v in [hidden, all_hidden_states, all_attentions] if v is not None)
664	        return BaseModelOutput(last_hidden_state=hidden, hidden_states=all_hidden_states, attentions=all_attentions)
665
666
667	def upsample(x, stride, target_len, separate_cls=True, truncate_seq=False):
668	    """Upsample tensor `x` to match `target_len` by repeating the tokens `stride` time on the sequence length
669	    dimension."""
670	    if stride == 1:
671	        return x
672	    if separate_cls:
673	        cls = x[:, :1]
674	        x = x[:, 1:]
675	    output = torch.repeat_interleave(x, repeats=stride, dim=1)
676	    if separate_cls:
677	        if truncate_seq:
678	            output = nn.functional.pad(output, (0, 0, 0, stride - 1, 0, 0))
679	        output = output[:, : target_len - 1]
680	        output = torch.cat([cls, output], dim=1)
681	    else:
682	        output = output[:, :target_len]
683	    return output
684
685
686	class FunnelDecoder(nn.Module):
687	    def __init__(self, config):
688	        super().__init__()
689	        self.config = config
690	        self.attention_structure = FunnelAttentionStructure(config)
691	        self.layers = nn.ModuleList([FunnelLayer(config, 0) for _ in range(config.num_decoder_layers)])
692
693	    def forward(
694	        self,
695	        final_hidden,
696	        first_block_hidden,
697	        attention_mask=None,
698	        token_type_ids=None,
699	        output_attentions=False,
700	        output_hidden_states=False,
701	        return_dict=False,
702	    ):
703	        upsampled_hidden = upsample(
704	            final_hidden,
705	            stride=2 ** (len(self.config.block_sizes) - 1),
706	            target_len=first_block_hidden.shape[1],
707	            separate_cls=self.config.separate_cls,
708	            truncate_seq=self.config.truncate_seq,
709	        )
710
711	        hidden = upsampled_hidden + first_block_hidden
712	        all_hidden_states = (hidden,) if output_hidden_states else None
713	        all_attentions = () if output_attentions else None
714
715	        attention_inputs = self.attention_structure.init_attention_inputs(
716	            hidden,
717	            attention_mask=attention_mask,
718	            token_type_ids=token_type_ids,
719	        )
720
721	        for layer in self.layers:
722	            layer_output = layer(hidden, hidden, hidden, attention_inputs, output_attentions=output_attentions)
723	            hidden = layer_output[0]
724
725	            if output_attentions:
726	                all_attentions = all_attentions + layer_output[1:]
727	            if output_hidden_states:
728	                all_hidden_states = all_hidden_states + (hidden,)
729
730	        if not return_dict:
731	            return tuple(v for v in [hidden, all_hidden_states, all_attentions] if v is not None)
732	        return BaseModelOutput(last_hidden_state=hidden, hidden_states=all_hidden_states, attentions=all_attentions)
733
734
735	class FunnelDiscriminatorPredictions(nn.Module):
736	    """Prediction module for the discriminator, made up of two dense layers."""
737
738	    def __init__(self, config):
739	        super().__init__()
740	        self.config = config
741	        self.dense = nn.Linear(config.d_model, config.d_model)
742	        self.dense_prediction = nn.Linear(config.d_model, 1)
743
744	    def forward(self, discriminator_hidden_states):
745	        hidden_states = self.dense(discriminator_hidden_states)
746	        hidden_states = ACT2FN[self.config.hidden_act](hidden_states)
747	        logits = self.dense_prediction(hidden_states).squeeze()
748	        return logits
749
750
751	class FunnelPreTrainedModel(PreTrainedModel):
752	    """An abstract class to handle weights initialization and
753	    a simple interface for downloading and loading pretrained models.
754	    """
755
756	    config_class = FunnelConfig
757	    load_tf_weights = load_tf_weights_in_funnel
758	    base_model_prefix = "funnel"
759
760	    def _init_weights(self, module):
761	        classname = module.__class__.__name__
762	        if classname.find("Linear") != -1:
763	            if getattr(module, "weight", None) is not None:
764	                if self.config.initializer_std is None:
765	                    fan_out, fan_in = module.weight.shape
766	                    std = np.sqrt(1.0 / float(fan_in + fan_out))
767	                else:
768	                    std = self.config.initializer_std
769	                nn.init.normal_(module.weight, std=std)
770	            if getattr(module, "bias", None) is not None:
771	                nn.init.constant_(module.bias, 0.0)
772	        elif classname == "FunnelRelMultiheadAttention":
773	            nn.init.uniform_(module.r_w_bias, b=self.config.initializer_range)
774	            nn.init.uniform_(module.r_r_bias, b=self.config.initializer_range)
775	            nn.init.uniform_(module.r_kernel, b=self.config.initializer_range)
776	            nn.init.uniform_(module.r_s_bias, b=self.config.initializer_range)
777	            nn.init.uniform_(module.seg_embed, b=self.config.initializer_range)
778	        elif classname == "FunnelEmbeddings":
779	            std = 1.0 if self.config.initializer_std is None else self.config.initializer_std
780	            nn.init.normal_(module.word_embeddings.weight, std=std)
781
782
783	class FunnelClassificationHead(nn.Module):
784	    def __init__(self, config, n_labels):
785	        super().__init__()
786	        self.linear_hidden = nn.Linear(config.d_model, config.d_model)
787	        self.dropout = nn.Dropout(config.hidden_dropout)
788	        self.linear_out = nn.Linear(config.d_model, n_labels)
789
790	    def forward(self, hidden):
791	        hidden = self.linear_hidden(hidden)
792	        hidden = torch.tanh(hidden)
793	        hidden = self.dropout(hidden)
794	        return self.linear_out(hidden)
795
796
797	@dataclass
798	class FunnelForPreTrainingOutput(ModelOutput):
799	    """
800	    Output type of :class:`~transformers.FunnelForPreTrainingModel`.
~~~

**Result 3**

~~~
exit code 0, 0.2s
# coding=utf-8
# Copyright 2020 HuggingFace Inc. team.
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

from transformers import FunnelTokenizer, is_torch_available
from transformers.testing_utils import require_torch, slow, torch_device

from .test_configuration_common import ConfigTester
from .test_modeling_common import ModelTesterMixin, ids_tensor


if is_torch_available():
    import torch

    from transformers import (
        FunnelBaseModel,
        FunnelConfig,
        FunnelForMaskedLM,
        FunnelForMultipleChoice,
        FunnelForPreTraining,
        FunnelForQuestionAnswering,
        FunnelForSequenceClassification,
        FunnelForTokenClassification,
        FunnelModel,
    )


class FunnelModelTester:
    """You can also import this e.g, from .test_modeling_funnel import FunnelModelTester """

    def __init__(
        self,
        parent,
        batch_size=13,
        seq_length=7,
        is_training=True,
        use_input_mask=True,
        use_token_type_ids=True,
        use_labels=True,
        vocab_size=99,
        block_sizes=[1, 1, 2],
        num_decoder_layers=1,
        d_model=32,
        n_head=4,
        d_head=8,
        d_inner=37,
        hidden_act="gelu_new",
        hidden_dropout=0.1,
        attention_dropout=0.1,
        activation_dropout=0.0,
        max_position_embeddings=512,
        type_vocab_size=3,
        num_labels=3,
        num_choices=4,
        scope=None,
        base=False,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.seq_length = seq_length
        self.is_training = is_training
        self.use_input_mask = use_input_mask
        self.use_token_type_ids = use_token_type_ids
        self.use_labels = use_labels
        self.vocab_size = vocab_size
        self.block_sizes = block_sizes
        self.num_decoder_layers = num_decoder_layers
        self.d_model = d_model
        self.n_head = n_head
        self.d_head = d_head
        self.d_inner = d_inner
        self.hidden_act = hidden_act
        self.hidden_dropout = hidden_dropout
        self.attention_dropout = attention_dropout
        self.activation_dropout = activation_dropout
        self.max_position_embeddings = max_position_embeddings
        self.type_vocab_size = type_vocab_size
        self.type_sequence_label_size = 2
        self.num_labels = num_labels
        self.num_choices = num_choices
        self.scope = scope

        # Used in the tests to check the size of the first attention layer
        self.num_attention_heads = n_head
        # Used in the tests to check the size of the first hidden state
        self.hidden_size = self.d_model
        # Used in the tests to check the number of output hidden states/attentions
        self.num_hidden_layers = sum(self.block_sizes) + (0 if base else self.num_decoder_layers)
        # FunnelModel adds two hidden layers: input embeddings and the sum of the upsampled encoder hidden state with
        # the last hidden state of the first block (which is the first hidden state of the decoder).
        if not base:
            self.expected_num_hidden_layers = self.num_hidden_layers + 2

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
            fake_token_labels = ids_tensor([self.batch_size, self.seq_length], 1)

        config = FunnelConfig(
            vocab_size=self.vocab_size,
            block_sizes=self.block_sizes,
            num_decoder_layers=self.num_decoder_layers,
            d_model=self.d_model,
            n_head=self.n_head,
            d_head=self.d_head,
            d_inner=self.d_inner,
            hidden_act=self.hidden_act,
            hidden_dropout=self.hidden_dropout,
            attention_dropout=self.attention_dropout,
            activation_dropout=self.activation_dropout,
            max_position_embeddings=self.max_position_embeddings,
            type_vocab_size=self.type_vocab_size,
            return_dict=True,
        )

        return (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
            fake_token_labels,
        )

    def create_and_check_model(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        fake_token_labels,
    ):
        model = FunnelModel(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)
        result = model(input_ids, token_type_ids=token_type_ids)
        result = model(input_ids)
        self.paren
...[3967 characters omitted]...

            multiple_choice_inputs_ids,
            attention_mask=multiple_choice_input_mask,
            token_type_ids=multiple_choice_token_type_ids,
            labels=choice_labels,
        )
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.num_choices))

    def create_and_check_for_token_classification(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        fake_token_labels,
    ):
        config.num_labels = self.num_labels
        model = FunnelForTokenClassification(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.num_labels))

    def create_and_check_for_question_answering(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        fake_token_labels,
    ):
        model = FunnelForQuestionAnswering(config=config)
        model.to(torch_device)
        model.eval()
        result = model(
            input_ids,
            attention_mask=input_mask,
            token_type_ids=token_type_ids,
            start_positions=sequence_labels,
            end_positions=sequence_labels,
        )
        self.parent.assertEqual(result.start_logits.shape, (self.batch_size, self.seq_length))
        self.parent.assertEqual(result.end_logits.shape, (self.batch_size, self.seq_length))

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
            fake_token_labels,
        ) = config_and_inputs
        inputs_dict = {"input_ids": input_ids, "token_type_ids": token_type_ids, "attention_mask": input_mask}
        return config, inputs_dict


@require_torch
class FunnelModelTest(ModelTesterMixin, unittest.TestCase):
    test_head_masking = False
    test_pruning = False
    all_model_classes = (
        (
            FunnelModel,
            FunnelForMaskedLM,
            FunnelForPreTraining,
            FunnelForQuestionAnswering,
            FunnelForTokenClassification,
        )
        if is_torch_available()
        else ()
    )

    def setUp(self):
        self.model_tester = FunnelModelTester(self)
        self.config_tester = ConfigTester(self, config_class=FunnelConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_for_pretraining(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_pretraining(*config_and_inputs)

    def test_for_masked_lm(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_masked_lm(*config_and_inputs)

    def test_for_token_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_token_classification(*config_and_inputs)

    def test_for_question_answering(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_question_answering(*config_and_inputs)


@require_torch
class FunnelBaseModelTest(ModelTesterMixin, unittest.TestCase):
    test_head_masking = False
    test_pruning = False
    all_model_classes = (
        (FunnelBaseModel, FunnelForMultipleChoice, FunnelForSequenceClassification) if is_torch_available() else ()
    )

    def setUp(self):
        self.model_tester = FunnelModelTester(self, base=True)
        self.config_tester = ConfigTester(self, config_class=FunnelConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_base_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_base_model(*config_and_inputs)

    def test_for_sequence_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_sequence_classification(*config_and_inputs)

    def test_for_multiple_choice(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_multiple_choice(*config_and_inputs)


@require_torch
class FunnelModelIntegrationTest(unittest.TestCase):
    def test_inference_tiny_model(self):
        batch_size = 13
        sequence_length = 7
        input_ids = torch.arange(0, batch_size * sequence_length).long().reshape(batch_size, sequence_length)
        lengths = [0, 1, 2, 3, 4, 5, 6, 4, 1, 3, 5, 0, 1]
        token_type_ids = torch.tensor([[2] + [0] * a + [1] * (sequence_length - a - 1) for a in lengths])

        model = FunnelModel.from_pretrained("sgugger/funnel-random-tiny")
        output = model(input_ids, token_type_ids=token_type_ids)[0].abs()

        expected_output_sum = torch.tensor(2344.9023)
        expected_output_mean = torch.tensor(0.8053)
        self.assertTrue(torch.allclose(output.sum(), expected_output_sum, atol=1e-4))
        self.assertTrue(torch.allclose(output.mean(), expected_output_mean, atol=1e-4))

        attention_mask = torch.tensor([[1] * 7, [1] * 4 + [0] * 3] * 6 + [[0, 1, 1, 0, 0, 1, 1]])
        output = model(input_ids, attention_mask=attention_mask, token_type_ids=token_type_ids)[0].abs()

        expected_output_sum = torch.tensor(2363.2178)
        expected_output_mean = torch.tensor(0.8115)
        self.assertTrue(torch.allclose(output.sum(), expected_output_sum, atol=1e-4))
        self.assertTrue(torch.allclose(output.mean(), expected_output_mean, atol=1e-4))

    @slow
    def test_inference_model(self):
        tokenizer = FunnelTokenizer.from_pretrained("huggingface/funnel-small")
        model = FunnelModel.from_pretrained("huggingface/funnel-small")
        inputs = tokenizer("Hello! I am the Funnel Transformer model.", return_tensors="pt")
        output = model(**inputs)[0]

        expected_output_sum = torch.tensor(235.7827)
        expected_output_mean = torch.tensor(0.0256)
        self.assertTrue(torch.allclose(output.sum(), expected_output_sum, atol=1e-4))
        self.assertTrue(torch.allclose(output.mean(), expected_output_mean, atol=1e-4))
27174bd4 Make PyTorch model files independent from each other (#7352)
3323146e Models doc (#7345)
4d391484 fix deprecation warnings (#7033)
15a18904 Add TF Funnel Transformer (#7029)
d155b38d Funnel transformer (#6908)
tests/test_benchmark.py:70:    def test_inference_fp16(self):
tests/test_benchmark.py:76:            fp16=True,
tests/test_benchmark.py:120:    def test_train_no_configs_fp16(self):
tests/test_benchmark.py:128:            fp16=True,
tests/test_modeling_bart.py:362:    def test_generate_fp16(self):
tests/test_modeling_bart.py:367:            model.half()
tests/test_modeling_encoder_decoder.py:481:        model = EncoderDecoderModel.from_pretrained("patrickvonplaten/bert2bert-cnn_dailymail-fp16")
tests/test_modeling_encoder_decoder.py:483:        tokenizer = BertTokenizer.from_pretrained("patrickvonplaten/bert2bert-cnn_dailymail-fp16")
tests/test_modeling_fsmt.py:333:    def test_generate_fp16(self):
tests/test_modeling_fsmt.py:338:            model.half()
tests/test_modeling_fsmt.py:415:                self.models_cache[mname].half()
tests/test_modeling_layoutlm.py:219:            model.half()
tests/test_modeling_layoutlm.py:238:    def test_large_inputs_in_fp16_dont_cause_overflow(self):
tests/test_modeling_marian.py:93:            return model.half()
tests/test_modeling_mbart.py:41:            model = model.half()
tests/test_modeling_pegasus.py:47:        # Demonstrate fp16 issue, Contributions welcome!
tests/test_modeling_pegasus.py:48:        self.model.half()
tests/test_modeling_pegasus.py:49:        translated_tokens_fp16 = self.model.generate(**inputs, max_length=10)
tests/test_modeling_pegasus.py:50:        decoded = self.tokenizer.batch_decode(translated_tokens_fp16, skip_special_tokens=True)
tests/test_modeling_pegasus.py:51:        bad_fp16_result = ["unk_7unk_7unk_7unk_7unk_7unk_7unk_7", "unk_7unk_7unk_7unk_7unk_7unk_7unk_7"]
tests/test_modeling_pegasus.py:52:        self.assertListEqual(decoded, bad_fp16_result)
tests/test_modeling_reformer.py:383:    def create_and_check_reformer_model_fp16_forward(self, config, input_ids, input_mask, choice_labels):
tests/test_modeling_reformer.py:386:        model.half()
tests/test_modeling_reformer.py:404:    def create_and_check_reformer_model_fp16_generate(self, config, input_ids, input_mask, choice_labels):
tests/test_modeling_reformer.py:409:        model.half()
tests/test_modeling_reformer.py:545:    def test_reformer_model_fp16_forward(self):
tests/test_modeling_reformer.py:547:        self.model_tester.create_and_check_reformer_model_fp16_forward(*config_and_inputs)
tests/test_modeling_reformer.py:550:    def test_reformer_model_fp16_generate(self):
tests/test_modeling_reformer.py:552:        self.model_tester.create_and_check_reformer_model_fp16_generate(*config_and_inputs)
tests/test_modeling_t5.py:323:    def create_and_check_model_fp16_forward(
tests/test_modeling_t5.py:332:        model = T5Model(config=config).to(torch_device).half().eval()
tests/test_modeling_t5.py:479:    def test_model_fp16_forward(self):
tests/test_modeling_t5.py:481:        self.model_tester.create_and_check_model_fp16_forward(*config_and_inputs)

~~~

#### 4. bash

~~~
cd /testbed && python -m pytest tests/test_modeling_funnel.py tests/test_modeling_tf_funnel.py -q 2>&1 | tail -25; ls ~/.cache/torch/transformers ~/.cache/huggingface 2>&1 | head; pip list 2>/dev/null | grep -i "apex\|tensorflow"; grep -n "INF\|tf.cast\|dtype\|einsum" src/transformers/modeling_tf_funnel.py; sed -n 860,1060p src/transformers/modeling_funnel.py
~~~

#### 5. bash

~~~
cd /testbed && sed -n 380,425p tests/test_modeling_reformer.py; sed -n 540,555p tests/test_modeling_reformer.py; sed -n 320,340p tests/test_modeling_t5.py; sed -n 474,483p tests/test_modeling_t5.py; grep -n "ks_head\|einsum" src/transformers/modeling_xlnet.py; grep -rn "type_as\|to(dtype=" src/transformers/modeling_*.py | grep -v _tf_ | head -30
~~~

**Result 4**

~~~
exit code 0, 26.9s
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_attentions
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_hidden_state
  /testbed/src/transformers/modeling_funnel.py:314: TracerWarning: Using len to get tensor shape might cause the trace to be incorrect. Recommended usage would be tensor.shape[0]. Passing a tensor of different shape might lead to errors or silently give incorrect results.
    num_remove = shift * len(pooled_pos)

tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript
tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript_output_attentions
tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript_output_hidden_state
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_attentions
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_hidden_state
  /testbed/src/transformers/modeling_funnel.py:639: TracerWarning: Converting a tensor to a Python boolean might cause the trace to be incorrect. We can't record the data flow of Python values, so this value will be treated as a constant in the future. This means that the trace might not generalize to other inputs!
    pooling_flag = pooling_flag and block_index > 0

tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript
tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript_output_attentions
tests/test_modeling_funnel.py::FunnelModelTest::test_torchscript_output_hidden_state
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_attentions
tests/test_modeling_funnel.py::FunnelBaseModelTest::test_torchscript_output_hidden_state
  /testbed/src/transformers/modeling_funnel.py:482: TracerWarning: Converting a tensor to a Python boolean might cause the trace to be incorrect. We can't record the data flow of Python values, so this value will be treated as a constant in the future. This means that the trace might not generalize to other inputs!
    shift = 2 if q_head.shape[1] != context_len else 1

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
55 passed, 53 skipped, 23 warnings in 24.43s
/bin/ls: cannot access '/root/.cache/torch/transformers': No such file or directory
/bin/ls: cannot access '/root/.cache/huggingface': No such file or directory
73:INF = 1e6
182:        position_embeds = self.get_position_embeds(seq_len, dtype=input_embeds.dtype, training=training)
185:            tf.pad(tf.ones([seq_len - 1, seq_len - 1], dtype=input_embeds.dtype), [[1, 0], [1, 0]])
195:        cls_ids = tf.equal(token_type_ids, tf.constant([self.cls_token_type_id], dtype=token_type_ids.dtype))
199:    def get_position_embeds(self, seq_len, dtype=tf.float32, training=False):
215:            pos_seq = tf.range(0, seq_len, 1.0, dtype=dtype)
216:            freq_seq = tf.range(0, self.d_model // 2, 1.0, dtype=dtype)
218:            sinusoid = tf.einsum("i,d->id", pos_seq, inv_freq)
233:            freq_seq = tf.range(0, self.d_model // 2, 1.0, dtype=dtype)
236:            rel_pos_id = tf.range(-seq_len * 2, seq_len * 2, 1.0, dtype=dtype)
238:            sinusoid = tf.einsum("i,d->id", rel_pos_id, inv_freq)
243:            pos = tf.range(0, seq_len, dtype=dtype)
288:            cls_pos = tf.constant([-(2 ** block_index) + 1], dtype=pos_id.dtype)
306:        return tf.range(max_dist, min_dist - 1, -stride, dtype=tf.int64)
472:            q_r_attention = tf.einsum("binh,dnh->bind", q_head + u, w_r)
477:            positional_attn = tf.einsum("bind,jd->bnij", q_r_attention_1, psi) + tf.einsum(
491:            r_head = tf.einsum("td,dnh->tnh", r, w_r)
493:            positional_attn = tf.einsum("binh,tnh->bnit", q_head + v, r_head)
511:        token_type_bias = tf.einsum("bind,snd->bnis", q_head + r_s_bias, self.seg_embed)
545:        content_score = tf.einsum("bind,bjnd->bnij", q_head + r_w_bias, k_head)
553:        dtype = attn_score.dtype
554:        if dtype != tf.float32:
555:            attn_score = tf.cast(attn_score, tf.float32)
558:            attn_score = attn_score - INF * tf.cast(attention_mask[:, None, None], tf.float32)
561:        if dtype != tf.float32:
562:            attn_prob = tf.cast(attn_prob, dtype)
566:        attn_vec = tf.einsum("bnij,bjnd->bind", attn_prob, v_head)
633:        # attention_mask = tf.cast(attention_mask, inputs_embeds.dtype)

            `What are attention masks? <../glossary.html#attention-mask>`__
        token_type_ids (:obj:`torch.LongTensor` of shape :obj:`({0})`, `optional`):
            Segment token indices to indicate first and second portions of the inputs.
            Indices are selected in ``[0, 1]``:

            - 0 corresponds to a `sentence A` token,
            - 1 corresponds to a `sentence B` token.

            `What are token type IDs? <../glossary.html#token-type-ids>`_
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
    """ The base Funnel Transformer Model transformer outputting raw hidden-states without upsampling head (also called
    decoder) or any task-specific head on top.""",
    FUNNEL_START_DOCSTRING,
)
class FunnelBaseModel(FunnelPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)

        self.embeddings = FunnelEmbeddings(config)
        self.encoder = FunnelEncoder(config)

        self.init_weights()

    def get_input_embeddings(self):
        return self.embeddings.word_embeddings

    def set_input_embeddings(self, new_embeddings):
        self.embeddings.word_embeddings = new_embeddings

    @add_start_docstrings_to_callable(FUNNEL_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="funnel-transformer/small-base",
        output_type=BaseModelOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        token_type_ids=None,
        position_ids=None,
        head_mask=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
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

        # TODO: deal with head_mask
        if inputs_embeds is None:
            inputs_embeds = self.embeddings(input_ids)

        encoder_outputs = self.encoder(
            inputs_embeds,
            attention_mask=attention_mask,
            token_type_ids=token_type_ids,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        return encoder_outputs


@add_start_docstrings(
    "The bare Funnel Transformer Model transformer outputting raw hidden-states without any specific head on top.",
    FUNNEL_START_DOCSTRING,
)
class FunnelModel(FunnelPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)
        self.config = config
        self.embeddings = FunnelEmbeddings(config)
        self.encoder = FunnelEncoder(config)
        self.decoder = FunnelDecoder(config)

        self.init_weights()

    def get_input_embeddings(self):
        return self.embeddings.word_embeddings

    def set_input_embeddings(self, new_embeddings):
        self.embeddings.word_embeddings = new_embeddings

    @add_start_docstrings_to_callable(FUNNEL_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @add_code_sample_docstrings(
        tokenizer_class=_TOKENIZER_FOR_DOC,
        checkpoint="funnel-transformer/small",
        output_type=BaseModelOutput,
        config_class=_CONFIG_FOR_DOC,
    )
    def forward(
        self,
        input_ids=None,
        attention_mask=None,
        token_type_ids=None,
        inputs_embeds=None,
        output_attentions=None,
        output_hidden_states=None,
        return_dict=None,
    ):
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

        # TODO: deal with head_mask
        if inputs_embeds is None:
            inputs_embeds = self.embeddings(input_ids)

        encoder_outputs = self.encoder(
            inputs_embeds,
            attention_mask=attention_mask,
            token_type_ids=token_type_ids,
            output_attentions=output_attentions,
            output_hidden_states=True,
            return_dict=return_dict,
        )

        decoder_outputs = self.decoder(
            final_hidden=encoder_outputs[0],
            first_block_hidden=encoder_outputs[1][self.config.block_sizes[0]],
            attention_mask=attention_mask,
            token_type_ids=token_type_ids,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        if not return_dict:
            idx = 0
            outputs = (decoder_outputs[0],)
            if output_hidden_states:
                idx += 1
                outputs = outputs + (encoder_outputs[1] + decoder_outputs[idx],)
            if output_attentions:
                idx += 1
                outputs = outputs + (encoder_outputs[2] + decoder_outputs[idx],)
            return outputs

        return BaseModelOutput(
            last_hidden_state=decoder_outputs[0],
            hidden_states=(encoder_outputs.hidden_states + decoder_outputs.hidden_states)
            if output_hidden_states
            else None,
            attentions=(encoder_outputs.attentions + decoder_outputs.attentions) if output_attentions else None,

~~~

**Result 5**

~~~
exit code 0, 0.3s
            seeds.append(layer.feed_forward_seed)
        self.parent.assertGreater(len(set(seeds)), 70)

    def create_and_check_reformer_model_fp16_forward(self, config, input_ids, input_mask, choice_labels):
        model = ReformerModel(config=config)
        model.to(torch_device)
        model.half()
        model.eval()
        output = model(input_ids, attention_mask=input_mask)["last_hidden_state"]
        self.parent.assertFalse(torch.isnan(output).any().item())

    def create_and_check_reformer_model_generate(self, config, input_ids, input_mask, choice_labels):
        config.is_decoder = True
        config.lsh_num_chunks_after = 0
        config.bos_token_id = 0
        config.eos_token_id = None
        config.max_length = 20

        model = ReformerModelWithLMHead(config=config)
        model.to(torch_device)
        model.eval()
        output = model.generate()
        self.parent.assertIsNotNone(output)

    def create_and_check_reformer_model_fp16_generate(self, config, input_ids, input_mask, choice_labels):
        config.is_decoder = True
        config.lsh_num_chunks_after = 0
        model = ReformerModelWithLMHead(config=config)
        model.to(torch_device)
        model.half()
        model.eval()
        # only use last 10 inputs for generation
        output = model.generate(input_ids[:, -10:], attention_mask=input_mask, do_sample=False)
        self.parent.assertFalse(torch.isnan(output).any().item())

    def create_and_check_reformer_no_chunking(self, config, input_ids, input_mask, choice_labels):
        # force chunk length to be bigger than input_ids
        config.lsh_attn_chunk_length = 2 * input_ids.shape[-1]
        config.local_attn_chunk_length = 2 * input_ids.shape[-1]
        config.lsh_num_chunks_after = 1
        config.is_decoder = False
        model = ReformerForMaskedLM(config=config)
        model.to(torch_device)
        model.eval()
        output_logits = model(input_ids, attention_mask=input_mask)["logits"]
        self.parent.assertTrue(output_logits.shape[1] == input_ids.shape[-1])
    def test_dropout_random_seed_is_changing(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_random_seed(*config_and_inputs)

    @unittest.skipIf(torch_device == "cpu", "Cant do half precision")
    def test_reformer_model_fp16_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_model_fp16_forward(*config_and_inputs)

    @unittest.skipIf(torch_device == "cpu", "Cant do half precision")
    def test_reformer_model_fp16_generate(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_reformer_model_fp16_generate(*config_and_inputs)

    @require_multigpu
    def test_multigpu_data_parallel_forward(self):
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
        model = T5Model(config=config).to(torch_device).half().eval()
        output = model(input_ids, decoder_input_ids=input_ids, attention_mask=attention_mask)["last_hidden_state"]
        self.parent.assertFalse(torch.isnan(output).any().item())

    def create_and_check_encoder_decoder_shared_weights(
        self,
        config,
        input_ids,
        decoder_input_ids,
    def test_encoder_decoder_shared_weights(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_encoder_decoder_shared_weights(*config_and_inputs)

    @unittest.skipIf(torch_device == "cpu", "Cant do half precision")
    def test_model_fp16_forward(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model_fp16_forward(*config_and_inputs)

    @slow
284:        ac = torch.einsum("ibnd,jbnd->bnij", q_head + self.r_w_bias, k_head_h)
287:        bd = torch.einsum("ibnd,jbnd->bnij", q_head + self.r_r_bias, k_head_r)
294:            ef = torch.einsum("ibnd,snd->ibns", q_head + self.r_s_bias, self.seg_embed)
295:            ef = torch.einsum("ijbs,ibns->bnij", seg_mat, ef)
302:                attn_score = attn_score - 65500 * torch.einsum("ijbn->bnij", attn_mask)
304:                attn_score = attn_score - 1e30 * torch.einsum("ijbn->bnij", attn_mask)
312:            attn_prob = attn_prob * torch.einsum("ijbn->bnij", head_mask)
315:        attn_vec = torch.einsum("bnij,jbnd->ibnd", attn_prob, v_head_h)
318:            return attn_vec, torch.einsum("bnij->ijbn", attn_prob)
325:        attn_out = torch.einsum("ibnd,hnd->ibh", attn_vec, self.o)
356:            k_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.k)
359:            v_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.v)
362:            k_head_r = torch.einsum("ibh,hnd->ibnd", r, self.r)
366:            q_head_h = torch.einsum("ibh,hnd->ibnd", h, self.q)
388:            q_head_g = torch.einsum("ibh,hnd->ibnd", g, self.q)
392:                q_head_g = torch.einsum("mbnd,mlb->lbnd", q_head_g, target_mapping)
407:                attn_vec_g = torch.einsum("lbnd,mlb->mbnd", attn_vec_g, target_mapping)
437:            q_head_h = torch.einsum("ibh,hnd->ibnd", h, self.q)
438:            k_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.k)
439:            v_head_h = torch.einsum("ibh,hnd->ibnd", cat, self.v)
443:            k_head_r = torch.einsum("ibh,hnd->ibnd", r.type(self.r.dtype), self.r)
1017:        sinusoid_inp = torch.einsum("i,d->id", pos_seq, inv_freq)
1999:            start_states = torch.einsum(
src/transformers/modeling_albert.py:673:        extended_attention_mask = extended_attention_mask.to(dtype=self.dtype)  # fp16 compatibility
src/transformers/modeling_bart.py:160:    causal_mask = tmp.to(dtype=causal_mask_dtype, device=decoder_input_ids.device)
src/transformers/modeling_bart.py:838:    return t.float().fill_(float("-inf")).type_as(t)
src/transformers/modeling_bert.py:1522:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_ctrl.py:428:            attention_mask = attention_mask.to(dtype=self.dtype)  # fp16 compatibility
src/transformers/modeling_distilbert.py:836:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_fsmt.py:876:    return t.float().fill_(float("-inf")).type_as(t)
src/transformers/modeling_fsmt.py:1213:        return (torch.cumsum(mask, dim=1).type_as(mask) * mask).long() + padding_idx
src/transformers/modeling_funnel.py:626:        attention_mask = attention_mask.type_as(inputs_embeds)
src/transformers/modeling_funnel.py:1443:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_gpt2.py:588:            attention_mask = attention_mask.to(dtype=next(self.parameters()).dtype)  # fp16 compatibility
src/transformers/modeling_layoutlm.py:679:        extended_attention_mask = extended_attention_mask.to(dtype=self.dtype)
src/transformers/modeling_layoutlm.py:688:            head_mask = head_mask.to(dtype=next(self.parameters()).dtype)
src/transformers/modeling_longformer.py:113:    incremental_indices = torch.cumsum(mask, dim=1).type_as(mask) * mask
src/transformers/modeling_longformer.py:275:        float_mask = remove_from_windowed_attention_mask.type_as(query_vectors).masked_fill(
src/transformers/modeling_longformer.py:320:        attn_probs = attn_probs_fp32.type_as(attn_scores)
src/transformers/modeling_longformer.py:729:            global_attn_probs_float.type_as(global_attn_scores), p=self.dropout, training=self.training
src/transformers/modeling_longformer.py:1693:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_lxmert.py:961:        extended_attention_mask = extended_attention_mask.to(dtype=next(self.parameters()).dtype)
src/transformers/modeling_lxmert.py:967:            extended_visual_attention_mask = extended_visual_attention_mask.to(dtype=next(self.parameters()).dtype)
src/transformers/modeling_mobilebert.py:1597:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_openai.py:483:            attention_mask = attention_mask.to(dtype=next(self.parameters()).dtype)  # fp16 compatibility
src/transformers/modeling_roberta.py:1171:                    active_loss, labels.view(-1), torch.tensor(loss_fct.ignore_index).type_as(labels)
src/transformers/modeling_roberta.py:1315:    incremental_indices = torch.cumsum(mask, dim=1).type_as(mask) * mask
src/transformers/modeling_t5.py:390:        weights = F.softmax(scores.float(), dim=-1).type_as(scores)  # (bs, n_heads, qlen, klen)
src/transformers/modeling_transfo_xl.py:329:                        attn_score.float().masked_fill(attn_mask[None, :, :, None], -65000).type_as(attn_score)
src/transformers/modeling_transfo_xl.py:332:                    attn_score = attn_score.float().masked_fill(attn_mask[None, :, :, None], -1e30).type_as(attn_score)
src/transformers/modeling_transfo_xl.py:335:                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -65000).type_as(attn_score)
src/transformers/modeling_transfo_xl.py:337:                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -1e30).type_as(attn_score)
src/transformers/modeling_utils.py:198:        encoder_extended_attention_mask = encoder_extended_attention_mask.to(dtype=self.dtype)  # fp16 compatibility

~~~

#### 6. bash

~~~
cd /testbed && python -m pytest tests/test_modeling_funnel.py tests/test_modeling_tf_funnel.py -q -rs -v 2>&1 | grep -i "integration\|SKIPPED \["; env | grep -i "cache\|HF_\|TRANSF"; find / -name "*funnel-random*" -not -path "/proc/*" 2>/dev/null | head
~~~

#### 7. bash

~~~
cd /testbed && grep -n -i -A14 "attention_mask (" src/transformers/modeling_funnel.py | head -20; grep -rn -i "attention.mask\|input_mask" docs/source/model_doc/funnel.rst; git log -3 --format='%h %ad %s'; python - <<'E'
import torch
from transformers import *
torch.manual_seed(0)
m=FunnelModel(FunnelConfig(vocab_size=99,block_sizes=[1,1,2],num_decoder_layers=1,d_model=32,n_head=4,d_head=8,d_inner=37)).eval()
ids=torch.randint(1,99,(1,8)); mask=torch.tensor([[1]*6+[0]*2])
a=m(ids,attention_mask=mask,output_attentions=True)[-1]
print(a[0][0,0])
E
~~~

**Result 6**

~~~
exit code 0, 25.4s
tests/test_modeling_funnel.py::FunnelModelIntegrationTest::test_inference_tiny_model
SKIPPED [2] tests/test_modeling_common.py:923: test requires multiple GPUs
SKIPPED [1] tests/test_modeling_funnel.py:444: test is slow
SKIPPED [2] tests/test_modeling_tf_common.py:474: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:420: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:347: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:579: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:358: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:354: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:366: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:362: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:126: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:546: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:109: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:675: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:197: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:459: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:760: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:724: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:800: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:350: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:570: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:595: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:261: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:700: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:112: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:164: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:139: test requires TensorFlow
SKIPPED [2] tests/test_modeling_tf_common.py:357: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:384: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:381: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:392: test requires TensorFlow
SKIPPED [1] tests/test_modeling_tf_funnel.py:388: test requires TensorFlow
TRANSFORMERS_CACHE=/testbed/.cache
/testbed/sgugger/funnel-random-tiny

~~~

**Result 7**

~~~
exit code 0, 3.5s
856:        attention_mask (:obj:`torch.FloatTensor` of shape :obj:`({0})`, `optional`):
857-            Mask to avoid performing attention on padding token indices.
858-            Mask values selected in ``[0, 1]``:
859-            ``1`` for tokens that are NOT MASKED, ``0`` for MASKED tokens.
860-
861-            `What are attention masks? <../glossary.html#attention-mask>`__
862-        token_type_ids (:obj:`torch.LongTensor` of shape :obj:`({0})`, `optional`):
863-            Segment token indices to indicate first and second portions of the inputs.
864-            Indices are selected in ``[0, 1]``:
865-
866-            - 0 corresponds to a `sentence A` token,
867-            - 1 corresponds to a `sentence B` token.
868-
869-            `What are token type IDs? <../glossary.html#token-type-ids>`_
870-        inputs_embeds (:obj:`torch.FloatTensor` of shape :obj:`({0}, hidden_size)`, `optional`):
eadd870b Thu Sep 24 12:23:48 2020 -0700 [seq2seq] make it easier to run the scripts (#7274)
8d3bb781 Thu Sep 24 16:59:21 2020 +0200 Formatter (#7368)
7dfdf793 Thu Sep 24 15:56:40 2020 +0200 Fixing case in which `Trainer` hung while saving model in distributed training (#7365)
tensor([[0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.4062, 0.5938],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.7860, 0.2140],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.3325, 0.6675],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.3154, 0.6846],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0783, 0.9217],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.3207, 0.6793],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.3801, 0.6199],
        [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.8144, 0.1856]],
       grad_fn=<SelectBackward0>)

~~~

**Solver note**

~~~
The crash is from mismatched dtypes, and the attention mask looks inverted so tokens attend only to padding. I'm writing fp16 tests for both Apex modes, O1 and O2, first.


~~~

#### 8. bash

~~~
cd /testbed && grep -n "@require_torch" tests/test_modeling_funnel.py; python - <<'E'
import torch,torch.nn.functional as F
x=torch.randn(2,1,8,4).half()
for f in (lambda:F.avg_pool2d(x,(2,1),stride=(2,1),ceil_mode=True),lambda:F.max_pool2d(x,(2,1),stride=(2,1),ceil_mode=True),lambda:torch.nn.LayerNorm(4).half()(x),lambda:F.gelu(x)):
    try: print(f().dtype)
    except Exception as e: print(e)
E
~~~

**Result 8**

~~~
exit code 0, 2.1s
347:@require_torch
391:@require_torch
419:@require_torch
torch.float16
torch.float16
torch.float16
torch.float16

~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_modeling_funnel.py",
 "old": "@require_torch\nclass FunnelModelIntegrationTest(unittest.TestCase):",
 "new": "@require_torch\nclass FunnelMixedPrecisionTest(unittest.TestCase):\n    config_updates = [\n        {\"attention_type\": attention_type, \"pool_q_only\": pool_q_only, \"pooling_type\": pooling_type}\n        for attention_type in [\"relative_shift\", \"factorized\"]\n        for pool_q_only in [True, False]\n        for pooling_type in [\"mean\", \"max\"]\n    ] + [{\"separate_cls\": False}, {\"truncate_seq\": False}]\n\n    def _apply_apex_o1(self, model):\n        \"\"\"Reproduce the dtypes seen with apex O1: parameters stay in FP32, linear layers run in FP16, norms in FP32.\"\"\"\n\n        def cast_inputs(dtype):\n            return lambda module, inputs: tuple(x.to(dtype) for x in inputs)\n\n        for module in model.modules():\n            if isinstance(module, torch.nn.Linear):\n                module.half()\n                module.register_forward_pre_hook(cast_inputs(torch.float16))\n            elif isinstance(module, torch.nn.LayerNorm):\n                module.register_forward_pre_hook(cast_inputs(torch.float32))\n        return model\n\n    def _check(self, prepare_model, train=False):\n        for base, model_classes in [\n            (True, [FunnelBaseModel, FunnelForSequenceClassification]),\n            (\n                False,\n                [\n                    FunnelModel,\n                    FunnelForPreTraining,\n                    FunnelForMaskedLM,\n                    FunnelForTokenClassification,\n                    FunnelForQuestionAnswering,\n                ],\n            ),\n        ]:\n            tester = FunnelModelTester(self, base=base, hidden_dropout=0.0, attention_dropout=0.0)\n            for model_class in model_classes:\n                for updates in self.config_updates:\n                    with self.subTest(model_class=model_class.__name__, **updates):\n                        config, inputs = tester.prepare_config_and_inputs_for_common()\n                        for key, value in updates.items():\n                            setattr(config, key, value)\n                        model = model_class(config).to(torch_device).eval()\n                        with torch.no_grad():\n                            expected = model(**inputs)[0]\n                        model = prepare_model(model)\n                        output = model(**inputs)[0]\n                        self.assertTrue(torch.allclose(output.float(), expected, atol=5e-2))\n                        for no_optional in [{}, {\"attention_mask\": None, \"token_type_ids\": None}]:\n                            output = model(**{**inputs, **no_optional}, output_attentions=True)\n                            self.assertFalse(torch.isnan(output[0]).any().item())\n                            for attention in output.attentions:\n                                self.assertEqual(attention.dtype, torch.float16)\n                        if train:\n                            model.train()\n                            model(**inputs)[0].float().sum().backward()\n                            for param in model.funnel.parameters() if hasattr(model, \"funnel\") else []:\n                                if param.grad is not None:\n                                    self.assertEqual(param.grad.dtype, param.dtype)\n\n    def test_apex_o1(self):\n        self._check(self._apply_apex_o1, train=True)\n\n    def test_half(self):\n        self._check(lambda model: model.half(), train=True)\n\n    def test_sequence_classification_training_apex_o1(self):\n        tester = FunnelModelTester(self, base=True)\n        config, input_ids, token_type_ids, input_mask, sequence_labels, *_ = tester.prepare_config_and_inputs()\n        model = self._apply_apex_o1(FunnelForSequenceClassification(config).to(torch_device)).train()\n        loss = model(\n            input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=sequence_labels\n        ).loss.float()\n        self.assertTrue(torch.isfinite(loss).item())\n        loss.backward()\n        attention = model.funnel.encoder.blocks[0][0].attention\n        for name in [\"r_w_bias\", \"r_r_bias\", \"r_kernel\", \"r_s_bias\", \"seg_embed\"]:\n            self.assertIsNotNone(getattr(attention, name).grad, name)\n\n    def test_full_precision_dtypes_are_unchanged(self):\n        config, inputs = FunnelModelTester(self).prepare_config_and_inputs_for_common()\n        model = FunnelModel(config).to(torch_device).eval()\n        output = model(**inputs, output_attentions=True, output_hidden_states=True)\n        for tensor in (output.last_hidden_state,) + output.hidden_states + output.attentions:\n            self.assertEqual(tensor.dtype, torch.float32)\n\n\n@require_torch\nclass FunnelModelIntegrationTest(unittest.TestCase):"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/test_modeling_funnel.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed && python -m pytest tests/test_modeling_funnel.py -q -k "MixedPrecision" 2>&1 | grep -E "^E  |^(FAILED|SUBFAIL)|passed|failed" | sort | uniq -c | head -30
~~~

**Result 10**

~~~
exit code 0, 5.4s
      1 3 failed, 1 passed, 58 deselected in 4.43s
      2 E           RuntimeError: expected scalar type Float but found Half
      1 E       RuntimeError: expected m1 and m2 to have the same dtype, but got: float != c10::Half
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_apex_o1
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_half - R...
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_sequence_classification_training_apex_o1

~~~

**Solver note**

~~~
Both failures reproduce: O1 breaks at the same einsum, and O2 breaks after pooling because the `.float()` pushes FP32 into the half-precision layers. I'm fixing it so attention scores follow the projected heads' dtype and pooling keeps its input dtype.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "        tensor = tensor.float()\n        if mode == \"mean\":",
 "new": "        if mode == \"mean\":"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "        # q_head has shape batch_size x sea_len x n_head x d_head\n        if self.config",
 "new": "        # q_head has shape batch_size x sea_len x n_head x d_head\n        # In mixed precision, the parameters and position embeddings may not have the same dtype as q_head, but einsum\n        # needs all its operands to have the same one.\n        if self.config"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "            phi, pi, psi, omega = position_embeds\n            # Shape n_head x d_head\n            u = self.r_r_bias * self.scale\n            # Shape d_model x n_head x d_head\n            w_r = self.r_kernel\n",
 "new": "            phi, pi, psi, omega = [embed.type_as(q_head) for embed in position_embeds]\n            # Shape n_head x d_head\n            u = self.r_r_bias.type_as(q_head) * self.scale\n            # Shape d_model x n_head x d_head\n            w_r = self.r_kernel.type_as(q_head)\n"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "            r = position_embeds[self.block_index][shift - 1]\n            # Shape n_head x d_head\n            v = self.r_r_bias * self.scale\n            # Shape d_model x n_head x d_head\n            w_r = self.r_kernel\n",
 "new": "            r = position_embeds[self.block_index][shift - 1].type_as(q_head)\n            # Shape n_head x d_head\n            v = self.r_r_bias.type_as(q_head) * self.scale\n            # Shape d_model x n_head x d_head\n            w_r = self.r_kernel.type_as(q_head)\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "        r_s_bias = self.r_s_bias * self.scale\n\n        # Shape batch_size x n_head x seq_len x 2\n        token_type_bias = torch.einsum(\"bind,snd->bnis\", q_head + r_s_bias, self.seg_embed)",
 "new": "        r_s_bias = self.r_s_bias.type_as(q_head) * self.scale\n\n        # Shape batch_size x n_head x seq_len x 2\n        token_type_bias = torch.einsum(\"bind,snd->bnis\", q_head + r_s_bias, self.seg_embed.type_as(q_head))"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "        r_w_bias = self.r_w_bias * self.scale",
 "new": "        r_w_bias = self.r_w_bias.type_as(q_head) * self.scale"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 17. bash

~~~
cd /testbed && python -m pytest tests/test_modeling_funnel.py -q 2>&1 | grep -E "^E  |^(FAILED|SUBFAIL)|^tests.*Error|passed|failed" | sort | uniq -c | head -30; git diff src; flake8 src/transformers/modeling_funnel.py | head; black --version
python - <<'E'
import torch
from transformers import *
for at in ["relative_shift","factorized"]:
    m=FunnelForSequenceClassification(FunnelConfig(vocab_size=99,block_sizes=[1,1,2],d_model=32,n_head=4,d_head=8,d_inner=37,attention_type=at,return_dict=True))
    for dt in (torch.bfloat16,torch.float16):
        with torch.autocast("cpu",dtype=dt):
            l=m(torch.randint(1,99,(3,8)),labels=torch.tensor([0,1,0])).loss
        l.backward(); print(at,dt,l.item())
E
~~~

**Result 17**

~~~
exit code 0, 35.8s
      1 3 failed, 56 passed, 3 skipped, 23 warnings in 28.65s
      1 E       AssertionError: False is not true
      2 E   AssertionError: True is not false
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_apex_o1
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_half - A...
      1 FAILED tests/test_modeling_funnel.py::FunnelMixedPrecisionTest::test_sequence_classification_training_apex_o1
      1 tests/test_modeling_funnel.py:494: AssertionError
diff --git a/src/transformers/modeling_funnel.py b/src/transformers/modeling_funnel.py
index 8c8810d5..49747c2e 100644
--- a/src/transformers/modeling_funnel.py
+++ b/src/transformers/modeling_funnel.py
@@ -367,7 +367,6 @@ class FunnelAttentionStructure(nn.Module):
         # Stride is applied on the second-to-last dimension.
         stride = (stride, 1)

-        tensor = tensor.float()
         if mode == "mean":
             tensor = F.avg_pool2d(tensor, stride, stride=stride, ceil_mode=True)
         elif mode == "max":
@@ -460,14 +459,16 @@ class FunnelRelMultiheadAttention(nn.Module):
     def relative_positional_attention(self, position_embeds, q_head, context_len, cls_mask=None):
         """ Relative attention score for the positional encodings """
         # q_head has shape batch_size x sea_len x n_head x d_head
+        # In mixed precision, the parameters and position embeddings may not have the same dtype as q_head, but einsum
+        # needs all its operands to have the same one.
         if self.config.attention_type == "factorized":
             # Notations from the paper, appending A.2.2, final formula (https://arxiv.org/abs/2006.03236)
             # phi and pi have shape seq_len x d_model, psi and omega have shape context_len x d_model
-            phi, pi, psi, omega = position_embeds
+            phi, pi, psi, omega = [embed.type_as(q_head) for embed in position_embeds]
             # Shape n_head x d_head
-            u = self.r_r_bias * self.scale
+            u = self.r_r_bias.type_as(q_head) * self.scale
             # Shape d_model x n_head x d_head
-            w_r = self.r_kernel
+            w_r = self.r_kernel.type_as(q_head)

             # Shape batch_size x sea_len x n_head x d_model
             q_r_attention = torch.einsum("binh,dnh->bind", q_head + u, w_r)
@@ -482,11 +483,11 @@ class FunnelRelMultiheadAttention(nn.Module):
             shift = 2 if q_head.shape[1] != context_len else 1
             # Notations from the paper, appending A.2.1, final formula (https://arxiv.org/abs/2006.03236)
             # Grab the proper positional encoding, shape max_rel_len x d_model
-            r = position_embeds[self.block_index][shift - 1]
+            r = position_embeds[self.block_index][shift - 1].type_as(q_head)
             # Shape n_head x d_head
-            v = self.r_r_bias * self.scale
+            v = self.r_r_bias.type_as(q_head) * self.scale
             # Shape d_model x n_head x d_head
-            w_r = self.r_kernel
+            w_r = self.r_kernel.type_as(q_head)

             # Shape max_rel_len x n_head x d_model
             r_head = torch.einsum("td,dnh->tnh", r, w_r)
@@ -506,10 +507,10 @@ class FunnelRelMultiheadAttention(nn.Module):
         batch_size, seq_len, context_len = token_type_mat.shape
         # q_head has shape batch_size x seq_len x n_head x d_head
         # Shape n_head x d_head
-        r_s_bias = self.r_s_bias * self.scale
+        r_s_bias = self.r_s_bias.type_as(q_head) * self.scale

         # Shape batch_size x n_head x seq_len x 2
-        token_type_bias = torch.einsum("bind,snd->bnis", q_head + r_s_bias, self.seg_embed)
+        token_type_bias = torch.einsum("bind,snd->bnis", q_head + r_s_bias, self.seg_embed.type_as(q_head))
         # Shape batch_size x n_head x seq_len x context_len
         token_type_mat = token_type_mat[:, None].expand([batch_size, q_head.shape[2], seq_len, context_len])
         # Shapes batch_size x n_head x seq_len
@@ -540,7 +541,7 @@ class FunnelRelMultiheadAttention(nn.Module):

         q_head = q_head * self.scale
         # Shape n_head x d_head
-        r_w_bias = self.r_w_bias * self.scale
+        r_w_bias = self.r_w_bias.type_as(q_head) * self.scale
         # Shapes batch_size x n_head x seq_len x context_len
         content_score = torch.einsum("bind,bjnd->bnij", q_head + r_w_bias, k_head)
         positional_attn = self.relative_positional_attention(position_embeds, q_head, context_len, cls_mask)
/bin/bash: line 1: flake8: command not found
/bin/bash: line 1: black: command not found
relative_shift torch.bfloat16 0.6732072234153748
relative_shift torch.float16 nan
factorized torch.bfloat16 0.62797611951828
factorized torch.float16 nan

~~~

**Solver note**

~~~
Dtypes now match, but FP16 returns NaN because softmax casts the masked input to half first. I'll run the softmax in float32 and cast the result, as the TF version does.


~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_funnel.py",
 "old": "        # attention probability\n        attn_prob = torch.softmax(attn_score, dim=-1, dtype=dtype)",
 "new": "        # attention probability (cast after the softmax, as INF overflows in FP16)\n        attn_prob = torch.softmax(attn_score, dim=-1).to(dtype)"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/modeling_funnel.py (1 replacement(s)).
~~~

#### 19. bash

~~~
cd /testbed && python -m pytest tests/test_modeling_funnel.py -q 2>&1 | grep -E "^E  |^(FAILED|SUBFAIL)|^tests.*Error|passed|failed" | sort | uniq -c | head -30
python - <<'E'
import torch
from transformers import *
for at in ["relative_shift","factorized"]:
    m=FunnelForSequenceClassification(FunnelConfig(vocab_size=99,block_sizes=[1,1,2],d_model=32,n_head=4,d_head=8,d_inner=37,attention_type=at,return_dict=True))
    for dt in (torch.bfloat16,torch.float16):
        with torch.autocast("cpu",dtype=dt):
            l=m(torch.randint(1,99,(3,8)),labels=torch.tensor([0,1,0])).loss
        l.backward(); print(at,dt,l.item())
E
~~~

**Result 19**

~~~
exit code 0, 65.5s
      1 59 passed, 3 skipped, 23 warnings in 55.85s
relative_shift torch.bfloat16 0.6071631908416748
relative_shift torch.float16 0.4865973889827728
factorized torch.bfloat16 0.8809165954589844
factorized torch.float16 0.7260138988494873

~~~

**Assistant**

~~~
Everything passes. Last check: losses for every head in pure half precision, and that FP32 outputs match the original code exactly.
~~~

#### 20. bash

~~~
cd /testbed && cat > /tmp/chk.py <<'E'
import torch, sys, importlib.util
from transformers import *
import transformers.modeling_funnel as new
old_src=open('/tmp/old_funnel.py').read()
import types
old=types.ModuleType('transformers.modeling_funnel_old'); old.__package__='transformers'; sys.modules[old.__name__]=old
exec(compile(old_src,'old','exec'),old.__dict__)
ids=torch.randint(1,99,(3,9)); am=torch.tensor([[1]*9,[1]*6+[0]*3,[1]*4+[0]*5]); tt=torch.randint(0,3,(3,9))
for at in ("relative_shift","factorized"):
  for q in (True,False):
    c=FunnelConfig(vocab_size=99,block_sizes=[1,1,2],num_decoder_layers=1,d_model=32,n_head=4,d_head=8,d_inner=37,attention_type=at,pool_q_only=q)
    a=new.FunnelModel(c).eval(); b=old.FunnelModel(c).eval(); b.load_state_dict(a.state_dict())
    print(at,q,"fp32 identical",torch.equal(a(ids,am,tt)[0],b(ids,am,tt)[0]))
s=torch.tensor([0,1,0]); t=torch.randint(0,2,(3,9))
for cls,kw in ((FunnelForPreTraining,dict(labels=t)),(FunnelForMaskedLM,dict(labels=ids)),(FunnelForSequenceClassification,dict(labels=s)),(FunnelForTokenClassification,dict(labels=t)),(FunnelForQuestionAnswering,dict(start_positions=s,end_positions=s))):
    l=cls(c).half()(ids,attention_mask=am,token_type_ids=tt,**kw)[0]; l.backward(); print(cls.__name__,l.item())
l=FunnelForMultipleChoice(c).half()(ids[:,None].repeat(1,2,1),labels=s)[0]; l.backward(); print("MC",l.item())
E
git show HEAD:src/transformers/modeling_funnel.py > /tmp/old_funnel.py; python /tmp/chk.py; git status --short
~~~

**Result 20**

~~~
exit code 0, 4.7s
relative_shift True fp32 identical True
relative_shift False fp32 identical True
factorized True fp32 identical True
factorized False fp32 identical True
FunnelForPreTraining 0.7625957131385803
FunnelForMaskedLM 0.69384765625
FunnelForSequenceClassification 0.51025390625
FunnelForTokenClassification 0.98828125
FunnelForQuestionAnswering 2.142578125
MC 0.65673828125
 M src/transformers/modeling_funnel.py
 M tests/test_modeling_funnel.py

~~~

**Assistant**

~~~
Funnel Transformer models now run and train in mixed precision, at both Apex levels from the issue (O1 and O2). However, I found a separate attention mask bug that you should look at before fine-tuning on padded batches.

There's no GPU or Apex in the container, so I tested on CPU. I imitated O1 (linear layers in half precision, everything else in full) and used `.half()` for O2. The O1 imitation gave the issue's error at the same line before the fix.

**What was wrong (all in `src/transformers/modeling_funnel.py`)**
- **The reported crash (O1):** the attention code combined full-precision parameters and position embeddings with half-precision projections. They are now converted to match the projections, for both the `relative_shift` and `factorized` attention types.
- **A second crash (O2):** pooling always converted its result to full precision, which broke the next half-precision layer. It now keeps the type it was given.
- **NaN outputs:** once the crashes were gone, half precision returned NaN because the masking value overflowed before the softmax. The softmax now runs in full precision and is converted afterwards, as the TensorFlow version already does.

**Test results**
- The Funnel test file passes, including the new mixed-precision tests I added there.
- All the task heads give finite losses and run a backward pass in half precision.
- Full-precision outputs are identical to the old code in the four configurations I compared.
- PyTorch's own autocast also works in a quick sequence classification check.

**Separate bug, not fixed: the attention mask is inverted.** The docs say `1` means "attend to this token", but the code subtracts `INF * attention_mask`, so in a padded sequence tokens attend only to the padding. The issue's script pads its batches, so it would run now but learn badly, with or without mixed precision.

The fix is one line, using `(1 - attention_mask)`, plus the same change in `modeling_tf_funnel.py`. I left it out because it changes full-precision results, and the expected values in `test_inference_tiny_model` were recorded with the bug, so they would need regenerating. I recommend making that change next.
~~~

Session completed.
