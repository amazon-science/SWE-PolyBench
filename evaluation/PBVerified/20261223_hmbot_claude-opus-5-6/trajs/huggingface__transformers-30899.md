# huggingface__transformers-30899

Local evaluation result: resolved.

Submitted patch SHA-256: `403aff89309daec99cf8f696880d1ebe31dab5edfc8a8aba0284b29a2c084d84`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n "_prepare_special_tokens\|_prepare_generation_config\|_get_decoder_start_token_id\|decoder_start_token_id\|bos_token_id" -r src/transformers/generation/utils.py; grep -rn "_prepare_special_tokens\|_get_decoder_start_token_id" src tests | grep -v "generation/utils.py"
~~~

#### 2. bash

~~~
cd /testbed; grep -n "def _prepare_generation_config" -A75 src/transformers/generation/utils.py; grep -n "def _prepare_special_tokens" -A75 src/transformers/generation/utils.py; git log --oneline -8 -- src/transformers/generation/utils.py; grep -n "decoder_start_token_id\|def test.*generation_config\|def test.*special\|^class " tests/generation/test_utils.py
~~~

**Result 1**

~~~
exit code 0, 1.4s
481a95781 Enable dynamic resolution input for Swin Transformer and variants (#30656)
b6eb708bf v4.42.dev.0
bf646fbf2 Add fixed resize and pad strategy for object detection (#30742)
357:        bos_token_id: Optional[torch.Tensor] = None,
407:                    inputs, bos_token_id, model_kwargs=model_kwargs
415:        inputs = self._maybe_initialize_input_ids_for_generation(inputs, bos_token_id, model_kwargs)
421:        bos_token_id: Optional[torch.Tensor] = None,
445:        if bos_token_id is None:
446:            raise ValueError("`bos_token_id` has to be defined when no `input_ids` are provided.")
448:        return torch.ones((batch_size, 1), dtype=torch.long, device=self.device) * bos_token_id
532:        decoder_start_token_id: torch.Tensor,
545:        # 2. `decoder_start_token_id` must have shape (batch_size, 1)
548:        if decoder_start_token_id.ndim == 1:
549:            if decoder_start_token_id.shape[0] != batch_size:
551:                    f"`decoder_start_token_id` expected to have length {batch_size} but got {decoder_start_token_id.shape[0]}"
553:            decoder_start_token_id = decoder_start_token_id.view(-1, 1)
555:            decoder_start_token_id = (
556:                torch.ones((batch_size, 1), dtype=torch.long, device=device) * decoder_start_token_id
560:        # no user input -> use decoder_start_token_id as decoder_input_ids
562:            decoder_input_ids = decoder_start_token_id
568:        # user input but doesn't start with decoder_start_token_id -> prepend decoder_start_token_id (and adjust
570:        elif (decoder_input_ids[:, 0] != decoder_start_token_id[:, 0]).all().item():
571:            decoder_input_ids = torch.cat([decoder_start_token_id, decoder_input_ids], dim=-1)
846:        if generation_config.forced_bos_token_id is not None:
847:            processors.append(ForcedBOSTokenLogitsProcessor(generation_config.forced_bos_token_id))
868:                if (input_ids_seq_length > 1 or generation_config.forced_bos_token_id is None)
1257:    def _prepare_generation_config(
1357:    def _prepare_special_tokens(
1381:        bos_token_id = _tensor_or_none(generation_config.bos_token_id, device=device)
1384:        decoder_start_token_id = _tensor_or_none(generation_config.decoder_start_token_id, device=device)
1385:        decoder_start_token_id = decoder_start_token_id if decoder_start_token_id is not None else bos_token_id
1402:        if self.config.is_encoder_decoder and decoder_start_token_id is None:
1404:                "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
1413:        generation_config.bos_token_id = bos_token_id
1416:        generation_config.decoder_start_token_id = decoder_start_token_id
1451:                method initializes it with `bos_token_id` and a batch size of 1. For decoder-only models `inputs`
1519:        generation_config, model_kwargs = self._prepare_generation_config(generation_config, **kwargs)
1538:            inputs, generation_config.bos_token_id, model_kwargs
1543:        self._prepare_special_tokens(generation_config, kwargs_has_attention_mask, device=device)
1585:                decoder_start_token_id=generation_config.decoder_start_token_id,
src/transformers/models/musicgen/modeling_musicgen.py:2385:        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
src/transformers/models/musicgen/modeling_musicgen.py:2590:    def _get_decoder_start_token_id(
src/transformers/models/rag/modeling_rag.py:1462:        self._prepare_special_tokens(generation_config, kwargs_has_attention_mask)
src/transformers/models/musicgen_melody/modeling_musicgen_melody.py:2281:        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
src/transformers/models/musicgen_melody/modeling_musicgen_melody.py:2455:    # Copied from transformers.models.musicgen.modeling_musicgen.MusicgenForConditionalGeneration._get_decoder_start_token_id
src/transformers/models/musicgen_melody/modeling_musicgen_melody.py:2456:    def _get_decoder_start_token_id(
src/transformers/generation/tf_utils.py:1095:        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
src/transformers/generation/tf_utils.py:1115:    def _get_decoder_start_token_id(self, decoder_start_token_id: int = None, bos_token_id: int = None) -> int:
src/transformers/generation/flax_utils.py:183:        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
src/transformers/generation/flax_utils.py:186:    def _get_decoder_start_token_id(self, decoder_start_token_id: int = None, bos_token_id: int = None) -> int:
tests/models/speech_to_text/test_modeling_tf_speech_to_text.py:433:        input_ids = tf.zeros_like(input_ids[:, :1], dtype=tf.int64) + model._get_decoder_start_token_id()
tests/models/speech_to_text/test_modeling_speech_to_text.py:649:        model._prepare_special_tokens(generation_config)
tests/models/whisper/test_modeling_tf_whisper.py:540:            [model._get_decoder_start_token_id()]
tests/models/whisper/test_modeling_whisper.py:846:        model._prepare_special_tokens(generation_config)
tests/models/seamless_m4t_v2/test_modeling_seamless_m4t_v2.py:434:        model._prepare_special_tokens(generation_config)
tests/models/seamless_m4t/test_modeling_seamless_m4t.py:418:        model._prepare_special_tokens(generation_config)
tests/generation/test_utils.py:175:        model._prepare_special_tokens(generation_config)

~~~

**Result 2**

~~~
exit code 0, 0.5s
1257:    def _prepare_generation_config(
1258-        self, generation_config: Optional[GenerationConfig], **kwargs: Dict
1259-    ) -> Tuple[GenerationConfig, Dict]:
1260-        """
1261-        Prepares the base generation config, then applies any generation configuration options from kwargs.
1262-        """
1263-        # TODO joao: when we can detect `fullgraph=True` in `torch.compile` (https://github.com/pytorch/pytorch/pull/120400)
1264-        # replace `is_torchdynamo_compiling` by the corresponding check. As it is, we are being too restrictive with
1265-        # the parameterization in `fullgraph=False` so as to enable `fullgraph=True`.
1266-
1267-        # priority: `generation_config` argument > `model.generation_config` (the default generation config)
1268-        if generation_config is None:
1269-            # legacy: users may modify the model configuration to control generation. To trigger this legacy behavior,
1270-            # three conditions must be met
1271-            # 1) the generation config must have been created from the model config (`_from_model_config` field);
1272-            # 2) the generation config must have seen no modification since its creation (the hash is the same);
1273-            # 3) the user must have set generation parameters in the model config.
1274-            # NOTE: `torch.compile` can't compile `hash`, this legacy support is disabled with compilation.
1275-            if (
1276-                not is_torchdynamo_compiling()
1277-                and self.generation_config._from_model_config
1278-                and self.generation_config._original_object_hash == hash(self.generation_config)
1279-                and self.config._has_non_default_generation_parameters()
1280-            ):
1281-                new_generation_config = GenerationConfig.from_model_config(self.config)
1282-                if new_generation_config != self.generation_config:
1283-                    warnings.warn(
1284-                        "You have modified the pretrained model configuration to control generation. This is a"
1285-                        " deprecated strategy to control generation and will be removed soon, in a future version."
1286-                        " Please use and modify the model generation configuration (see"
1287-                        " https://huggingface.co/docs/transformers/generation_strategies#default-text-generation-configuration )"
1288-                    )
1289-                    self.generation_config = new_generation_config
1290-            generation_config = self.generation_config
1291-
1292-        # `torch.compile` can't compile `copy.deepcopy`, arguments in `kwargs` that are part of `generation_config`
1293-        # will mutate the object with `.update`. As such, passing these arguments through `kwargs` is disabled.
1294-        if is_torchdynamo_compiling():
1295-            model_kwargs = kwargs
1296-            generate_attributes_in_kwargs = [
1297-                key for key, value in kwargs.items() if getattr(generation_config, key, None) != value
1298-            ]
1299-            if len(generate_attributes_in_kwargs) > 0:
1300-                raise ValueError(
1301-                    "`torch.compile` exception: all generation configuration attributes must be passed within a "
1302-                    f"`generation_config` instance passed to `generate` (found: {generate_attributes_in_kwargs})."
1303-                )
1304-        else:
1305-            generation_config = copy.deepcopy(generation_config)
1306-            model_kwargs = generation_config.update(**kwargs)
1307-
1308-        return generation_config, model_kwargs
1309-
1310-    def _get_initial_cache_position(self, input_ids, model_kwargs):
1311-        """Calculates `cache_position` for the pre-fill stage based on `input_ids` and optionally past length"""
1312-        if not model_kwargs.get("use_cache", True):
1313-            model_kwargs["cache_position"] = None
1314-            return model_kwargs
1315-
1316-        past_length = 0
1317-        if "past_key_values" in model_kwargs:
1318-            if isinstance(model_kwargs["past_key_values"], Cache):
1319-                past_length = model_kwargs["past_key_values"].get_seq_length()
1320-            else:
1321-                past_length = model_kwargs["past_key_values"][0][0].shape[2]
1322-        if "inputs_embeds" in model_kwargs:
1323-            cur_len = model_kwargs["inputs_embeds"].shape[1]
1324-        else:
1325-            cur_len = input_ids.shape[-1]
1326-        model_kwargs["cache_position"] = torch.arange(past_length, cur_len, device=input_ids.device)
1327-        return model_kwargs
1328-
1329-    def _get_static_cache(self, max_batch_size: int, max_cache_len: int) -> StaticCache:
1330-        """
1331-        Sets a static cache for `generate`, that will persist across calls. A new cache will only be initialized a
1332-        new `generate` call requires a larger cache.
1357:    def _prepare_special_tokens(
1358-        self,
1359-        generation_config: GenerationConfig,
1360-        kwargs_has_attention_mask: Optional[bool] = None,
1361-        device: Optional[Union[torch.device, str]] = None,
1362-    ):
1363-        """
1364-        Prepares the special tokens for generation, overwriting the generation config with their processed versions
1365-        converted to tensor.
1366-
1367-        Note that `generation_config` is changed in place and stops being serializable after this method is called.
1368-        That is no problem if called within `generate` (`generation_config` is a local copy that doesn't leave the
1369-        function). However, if called outside `generate`, consider creating a copy of `generation_config` first.
1370-        """
1371-
1372-        # Convert special tokens to tensors (if they exist)
1373-        def _tensor_or_none(token, device=None):
1374-            if device is None:
1375-                device = self.device
1376-
1377-            if token is None or isinstance(token, torch.Tensor):
1378-                return token
1379-            return torch.tensor(token, device=device, dtype=torch.long)
1380-
1381-        bos_token_id = _tensor_or_none(generation_config.bos_token_id, device=device)
1382-        eos_token_id = _tensor_or_none(generation_config.eos_token_id, device=device)
1383-        pad_token_id = _tensor_or_none(generation_config.pad_token_id, device=device)
1384-        decoder_start_token_id = _tensor_or_none(generation_config.decoder_start_token_id, device=device)
1385-        decoder_start_token_id = decoder_start_token_id if decoder_start_token_id is not None else bos_token_id
1386-
1387-        # We can have more than one eos token. Always treat it as a 1D tensor (when it exists).
1388-        if eos_token_id is not None and eos_token_id.ndim == 0:
1389-            eos_token_id = eos_token_id.unsqueeze(0)
1390-
1391-        # Set pad token if unset (and there are conditions to do so)
1392-        if pad_token_id is None and eos_token_id is not None:
1393-            if kwargs_has_attention_mask is not None and not kwargs_has_attention_mask:
1394-                logger.warning(
1395-                    "The attention mask and the pad token id were not set. As a consequence, you may observe "
1396-                    "unexpected behavior. Please pass your input's `attention_mask` to obtain reliable results."
1397-                )
1398-            pad_token_id = eos_token_id[0]
1399-            logger.warning(f"Setting `pad_token_id` to `eos_token_id`:{pad_token_id} for open-end generation.")
1400-
1401-        # Sanity checks/warnings
1402-        if self.config.is_encoder_decoder and decoder_start_token_id is None:
1403-            raise ValueError(
1404-                "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
1405-            )
1406-        if eos_token_id is not None and (torch.is_floating_point(eos_token_id) or (eos_token_id < 0).any()):
1407-            logger.warning(
1408-                f"`eos_token_id` should consist of positive integers, but is {eos_token_id}. Your generation will not "
1409-                "stop until the maximum length is reached. Depending on other flags, it may even crash."
1410-            )
1411-
1412-        # Update generation config with the updated special tokens tensors
1413-        generation_config.bos_token_id = bos_token_id
1414-        generation_config.eos_token_id = eos_token_id
1415-        generation_config.pad_token_id = pad_token_id
1416-        generation_config.decoder_start_token_id = decoder_start_token_id
1417-
1418-    @torch.no_grad()
1419-    def generate(
1420-        self,
1421-        inputs: Optional[torch.Tensor] = None,
1422-        generation_config: Optional[GenerationConfig] = None,
1423-        logits_processor: Optional[LogitsProcessorList] = None,
1424-        stopping_criteria: Optional[StoppingCriteriaList] = None,
1425-        prefix_allowed_tokens_fn: Optional[Callable[[int, torch.Tensor], List[int]]] = None,
1426-        synced_gpus: Optional[bool] = None,
1427-        assistant_model: Optional["PreTrainedModel"] = None,
1428-        streamer: Optional["BaseStreamer"] = None,
1429-        negative_prompt_ids: Optional[torch.Tensor] = None,
1430-        negative_prompt_attention_mask: Optional[torch.Tensor] = None,
1431-        **kwargs,
1432-    ) -> Union[GenerateOutput, torch.LongTensor]:
9d889f870 Cache: add new flag to distinguish models that `Cache` but not static cache (#30800)
92544cb8f Missing `Optional` in typing. (#30821)
5ad960f1f Add Watermarking LogitsProcessor and WatermarkDetector (#29676)
de2f72217 Generate: remove near-duplicate sample/greedy copy (#30773)
f823fec53 Generation / FIX: Fix multi-device generation (#30746)
7130a22db Generate: consistently handle special tokens as tensors (#30624)
df53c6e5d Generate: add `min_p` sampling (#30639)
4fda78c3f Fix `cache_position` initialisation for generation with `use_cache=False` (#30485)
84:class GenerationTesterMixin:
176:        input_ids = torch.zeros_like(input_ids[:, :1]) + generation_config.decoder_start_token_id
1865:class UtilsFunctionsTest(unittest.TestCase):
1903:class GenerationIntegrationTests(unittest.TestCase, GenerationIntegrationTestsMixin):
2156:        input_ids = input_ids * model.config.decoder_start_token_id
2363:        input_ids = input_ids * model.config.decoder_start_token_id
2472:        decoder_start_token_id = bart_model.generation_config.decoder_start_token_id
2473:        decoder_start_token_id_batch = [decoder_start_token_id] * input_ids.shape[0]
2475:        outputs = bart_model.generate(input_ids, decoder_start_token_id=decoder_start_token_id)
2477:        outputs_batched_ids = bart_model.generate(input_ids, decoder_start_token_id=decoder_start_token_id_batch)

~~~

#### 3. bash

~~~
cd /testbed; git show 7130a22db --stat; git show 7130a22db -- src/transformers/generation/utils.py src/transformers/models/musicgen/modeling_musicgen.py src/transformers/models/rag src/transformers/models/whisper; sed -n 1085,1140p src/transformers/generation/tf_utils.py; sed -n 180,205p src/transformers/generation/flax_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
commit 7130a22db9033e47b34a5e836b6014d531179f02
Author: [author removed]
Date:   Thu May 9 18:01:57 2024 +0100

    Generate: consistently handle special tokens as tensors (#30624)

    * tmp commit

    * [test_all] mvp

    * missing not

    * [test_all] final test fixes

    * fix musicgen_melody and rag

    * [test_all] empty commit

    * PR comments

    * Update src/transformers/generation/utils.py

    Co-authored-by: Arthur <[email removed]>

    ---------

    Co-authored-by: Arthur <[email removed]>

 src/transformers/generation/beam_search.py         |  40 ++--
 src/transformers/generation/logits_process.py      | 137 ++++++++-----
 src/transformers/generation/stopping_criteria.py   |  19 +-
 src/transformers/generation/utils.py               | 225 +++++++++++----------
 .../models/musicgen/modeling_musicgen.py           |  20 +-
 .../musicgen_melody/modeling_musicgen_melody.py    |  21 +-
 src/transformers/models/rag/modeling_rag.py        |   3 +
 tests/generation/test_utils.py                     |   5 +-
 .../seamless_m4t/test_modeling_seamless_m4t.py     |   4 +-
 .../test_modeling_seamless_m4t_v2.py               |   4 +-
 .../speech_to_text/test_modeling_speech_to_text.py |   4 +-
 tests/models/whisper/test_modeling_whisper.py      |   6 +-
 12 files changed, 297 insertions(+), 191 deletions(-)
commit 7130a22db9033e47b34a5e836b6014d531179f02
Author: [author removed]
Date:   Thu May 9 18:01:57 2024 +0100

    Generate: consistently handle special tokens as tensors (#30624)

    * tmp commit

    * [test_all] mvp

    * missing not

    * [test_all] final test fixes

    * fix musicgen_melody and rag

    * [test_all] empty commit

    * PR comments

    * Update src/transformers/generation/utils.py

    Co-authored-by: Arthur <[email removed]>

    ---------

    Co-authored-by: Arthur <[email removed]>

diff --git a/src/transformers/generation/utils.py b/src/transformers/generation/utils.py
index aea029a9e..3bff8eea5 100644
--- a/src/transformers/generation/utils.py
+++ b/src/transformers/generation/utils.py
@@ -353,7 +353,7 @@ class GenerationMixin:
     def _prepare_model_inputs(
         self,
         inputs: Optional[torch.Tensor] = None,
-        bos_token_id: Optional[int] = None,
+        bos_token_id: Optional[torch.Tensor] = None,
         model_kwargs: Optional[Dict[str, torch.Tensor]] = None,
     ) -> Tuple[torch.Tensor, Optional[str], Dict[str, torch.Tensor]]:
         """
@@ -417,7 +417,7 @@ class GenerationMixin:
     def _maybe_initialize_input_ids_for_generation(
         self,
         inputs: Optional[torch.Tensor] = None,
-        bos_token_id: Optional[int] = None,
+        bos_token_id: Optional[torch.Tensor] = None,
         model_kwargs: Optional[Dict[str, torch.Tensor]] = None,
     ) -> torch.LongTensor:
         """Initializes input ids for generation, if necessary."""
@@ -449,20 +449,37 @@ class GenerationMixin:
     def _prepare_attention_mask_for_generation(
         self,
         inputs: torch.Tensor,
-        pad_token_id: Optional[int],
-        eos_token_id: Optional[Union[int, List[int]]],
+        pad_token_id: Optional[torch.Tensor],
+        eos_token_id: Optional[torch.Tensor],
     ) -> torch.LongTensor:
+        # No information for attention mask inference -> return default attention mask
+        default_attention_mask = torch.ones(inputs.shape[:2], dtype=torch.long, device=inputs.device)
+        if pad_token_id is None:
+            return default_attention_mask
+
         is_input_ids = len(inputs.shape) == 2 and inputs.dtype in [torch.int, torch.long]
-        is_pad_token_in_inputs = (pad_token_id is not None) and (pad_token_id in inputs)
-        if isinstance(eos_token_id, int):
-            eos_token_id = [eos_token_id]
-        is_pad_token_not_equal_to_eos_token_id = (eos_token_id is None) or (pad_token_id not in eos_token_id)
-
-        # Check if input is input_ids and padded -> only then is attention_mask defined
-        if is_input_ids and is_pad_token_in_inputs and is_pad_token_not_equal_to_eos_token_id:
-            return inputs.ne(pad_token_id).long()
-        else:
-            return torch.ones(inputs.shape[:2], dtype=torch.long, device=inputs.device)
+        if not is_input_ids:
+            return default_attention_mask
+
+        # Otherwise we have may have information -> try to infer the attention mask
+        if inputs.device.type == "mps":
+            # mps does not support torch.isin (https://github.com/pytorch/pytorch/issues/77764)
+            raise ValueError(
+                "Can't infer missing attention mask on `mps` device. Please provide an `attention_mask` or use a different device."
+            )
+
+        is_pad_token_in_inputs = (pad_token_id is not None) and (
+            torch.isin(elements=inputs, test_elements=pad_token_id).any()
+        )
+        is_pad_token_not_equal_to_eos_token_id = (eos_token_id is None) or ~(
+            torch.isin(elements=eos_token_id, test_elements=pad_token_id).any()
+        )
+        can_infer_attention_mask = is_pad_token_in_inputs * is_pad_token_not_equal_to_eos_token_id
+        attention_mask_from_padding = inputs.ne(pad_token_id).long()
+        attention_mask = (
+            attention_mask_from_padding * can_infer_attention_mask + default_attention_mask * ~can_infer_attention_mask
+        )
+        return attention_mask

     def _prepare_encoder_decoder_kwargs_for_generation(
         self,
@@ -510,8 +527,7 @@ class GenerationMixin:
         batch_size: int,
         model_input_name: str,
         model_kwargs: Dict[str, torch.Tensor],
-        decoder_start_token_id: Union[int, List[int]] = None,
-        bos_token_id: int = None,
+        decoder_start_t
...[13526 characters omitted]...
        )
         else:
@@ -2631,9 +2664,6 @@ class GenerationMixin:
         return_dict_in_generate = generation_config.return_dict_in_generate
         sequential = generation_config.low_memory

-        if isinstance(eos_token_id, int):
-            eos_token_id = [eos_token_id]
-
         batch_size = len(beam_scorer._beam_hyps)
         num_beams = beam_scorer.num_beams

@@ -2757,7 +2787,7 @@ class GenerationMixin:
             next_token_scores = next_token_scores.view(batch_size, num_beams * vocab_size)

             # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
-            n_eos_tokens = len(eos_token_id) if eos_token_id else 0
+            n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0
             next_token_scores, next_tokens = torch.topk(
                 next_token_scores, max(2, 1 + n_eos_tokens) * num_beams, dim=1, largest=True, sorted=True
             )
@@ -2901,9 +2931,6 @@ class GenerationMixin:
         output_logits = generation_config.output_logits
         return_dict_in_generate = generation_config.return_dict_in_generate

-        if isinstance(eos_token_id, int):
-            eos_token_id = [eos_token_id]
-
         batch_size = len(beam_scorer._beam_hyps)
         num_beams = beam_scorer.num_beams

@@ -3124,9 +3151,6 @@ class GenerationMixin:
         output_logits = generation_config.output_logits
         return_dict_in_generate = generation_config.return_dict_in_generate

-        if isinstance(eos_token_id, int):
-            eos_token_id = [eos_token_id]
-
         num_beams = beam_scorer.num_beams
         num_beam_groups = beam_scorer.num_beam_groups
         num_sub_beams = num_beams // num_beam_groups
@@ -3229,7 +3253,7 @@ class GenerationMixin:
                 next_token_scores = next_token_scores.view(batch_size, group_size * vocab_size)

                 # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
-                n_eos_tokens = len(eos_token_id) if eos_token_id else 0
+                n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0
                 next_token_scores, next_tokens = torch.topk(
                     next_token_scores, max(2, 1 + n_eos_tokens) * group_size, dim=1, largest=True, sorted=True
                 )
@@ -3409,9 +3433,6 @@ class GenerationMixin:
         output_logits = generation_config.output_logits
         return_dict_in_generate = generation_config.return_dict_in_generate

-        if isinstance(eos_token_id, int):
-            eos_token_id = [eos_token_id]
-
         batch_size = len(constrained_beam_scorer._beam_hyps)
         num_beams = constrained_beam_scorer.num_beams

@@ -3501,7 +3522,7 @@ class GenerationMixin:
             next_token_scores = next_token_scores.view(batch_size, num_beams * vocab_size)

             # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
-            n_eos_tokens = len(eos_token_id) if eos_token_id else 0
+            n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0
             next_token_scores, next_tokens = torch.topk(
                 next_token_scores, max(2, 1 + n_eos_tokens) * num_beams, dim=1, largest=True, sorted=True
             )
diff --git a/src/transformers/models/musicgen/modeling_musicgen.py b/src/transformers/models/musicgen/modeling_musicgen.py
index ad22fbec3..9d1cf6e56 100644
--- a/src/transformers/models/musicgen/modeling_musicgen.py
+++ b/src/transformers/models/musicgen/modeling_musicgen.py
@@ -18,7 +18,7 @@ import inspect
 import math
 import random
 from dataclasses import dataclass
-from typing import TYPE_CHECKING, Any, Dict, Optional, Tuple, Union
+from typing import TYPE_CHECKING, Any, Dict, List, Optional, Tuple, Union

 import torch
 import torch.nn as nn
@@ -2587,6 +2587,24 @@ class MusicgenForConditionalGeneration(PreTrainedModel):
                 break
         return torch.ones((batch_size, 1), dtype=torch.long, device=self.device) * bos_token_id

+    def _get_decoder_start_token_id(
+        self, decoder_start_token_id: Union[int, List[int]] = None, bos_token_id: int = None
+    ) -> int:
+        decoder_start_token_id = (
+            decoder_start_token_id
+            if decoder_start_token_id is not None
+            else self.generation_config.decoder_start_token_id
+        )
+        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
+
+        if decoder_start_token_id is not None:
+            return decoder_start_token_id
+        elif bos_token_id is not None:
+            return bos_token_id
+        raise ValueError(
+            "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
+        )
+
     @torch.no_grad()
     def generate(
         self,
diff --git a/src/transformers/models/rag/modeling_rag.py b/src/transformers/models/rag/modeling_rag.py
index 16c9671f4..7eac28ca7 100644
--- a/src/transformers/models/rag/modeling_rag.py
+++ b/src/transformers/models/rag/modeling_rag.py
@@ -1458,6 +1458,9 @@ class RagTokenForGeneration(RagPreTrainedModel):
         generation_config = copy.deepcopy(generation_config)
         model_kwargs = generation_config.update(**kwargs)  # All unused kwargs must be model kwargs

+        kwargs_has_attention_mask = model_kwargs.get("attention_mask", None) is not None
+        self._prepare_special_tokens(generation_config, kwargs_has_attention_mask)
+
         # set default parameters
         n_docs = n_docs if n_docs is not None else self.config.n_docs

        # 1. Check whether the user has defined `decoder_input_ids` manually. To facilitate in terms of input naming,
        # we also allow the user to pass it under `input_ids`, if the encoder does not use it as the main input.
        if model_kwargs is not None and "decoder_input_ids" in model_kwargs:
            decoder_input_ids = model_kwargs.pop("decoder_input_ids")
        elif "input_ids" in model_kwargs and model_input_name != "input_ids":
            decoder_input_ids = model_kwargs.pop("input_ids")
        else:
            decoder_input_ids = None

        # 2. Encoder-decoder models expect the `decoder_input_ids` to start with a special token. Let's ensure that.
        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
        decoder_input_ids_start = tf.ones((batch_size, 1), dtype=tf.int32) * decoder_start_token_id

        # no user input -> use decoder_start_token_id as decoder_input_ids
        if decoder_input_ids is None:
            decoder_input_ids = decoder_input_ids_start
        # user input but doesn't start with decoder_start_token_id -> prepend decoder_start_token_id (and adjust
        # decoder_attention_mask if provided)
        elif tf.reduce_all(decoder_input_ids[:, 0] != decoder_start_token_id):
            decoder_input_ids = tf.concat([decoder_input_ids_start, decoder_input_ids], axis=-1)
            if "decoder_attention_mask" in model_kwargs:
                decoder_attention_mask = model_kwargs["decoder_attention_mask"]
                decoder_attention_mask = tf.concat(
                    (tf.ones_like(decoder_attention_mask)[:, :1], decoder_attention_mask),
                    axis=-1,
                )
                model_kwargs["decoder_attention_mask"] = decoder_attention_mask

        return decoder_input_ids, model_kwargs

    def _get_decoder_start_token_id(self, decoder_start_token_id: int = None, bos_token_id: int = None) -> int:
        # retrieve decoder_start_token_id for encoder-decoder models
        # fall back to bos_token_id if necessary
        decoder_start_token_id = (
            decoder_start_token_id
            if decoder_start_token_id is not None
            else self.generation_config.decoder_start_token_id
        )
        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id

        if decoder_start_token_id is not None:
            return decoder_start_token_id
        elif bos_token_id is not None:
            return bos_token_id
        raise ValueError(
            "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
        )

    @staticmethod
    def _expand_inputs_for_generation(
        expand_size: int = 1,
        is_encoder_decoder: bool = False,
        input_ids: Optional[tf.Tensor] = None,
        expand_in_new_axis: bool = False,
        **model_kwargs,
    ) -> Tuple[tf.Tensor, Dict[str, Any]]:
            decoder_input_ids = model_kwargs.pop("decoder_input_ids")
            if decoder_input_ids is not None:
                return decoder_input_ids
        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
        return jnp.array(decoder_start_token_id, dtype="i4").reshape(1, -1).repeat(batch_size, axis=0)

    def _get_decoder_start_token_id(self, decoder_start_token_id: int = None, bos_token_id: int = None) -> int:
        # retrieve decoder_start_token_id for encoder-decoder models
        # fall back to bos_token_id if necessary
        decoder_start_token_id = (
            decoder_start_token_id
            if decoder_start_token_id is not None
            else self.generation_config.decoder_start_token_id
        )
        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
        if decoder_start_token_id is not None:
            return decoder_start_token_id
        elif (
            hasattr(self.config, "decoder")
            and hasattr(self.config.decoder, "decoder_start_token_id")
            and self.config.decoder.decoder_start_token_id is not None
        ):
            return self.config.decoder.decoder_start_token_id
        elif bos_token_id is not None:
            return bos_token_id
        elif (

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1505,1660p src/transformers/generation/utils.py; sed -n 2370,2640p src/transformers/models/musicgen/modeling_musicgen.py | grep -n "decoder_start_token_id\|bos_token_id" ; sed -n 1435,1500p src/transformers/models/rag/modeling_rag.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
                [`~utils.ModelOutput`] types are:

                    - [`~generation.GenerateDecoderOnlyOutput`],
                    - [`~generation.GenerateBeamDecoderOnlyOutput`]

                If the model is an encoder-decoder model (`model.config.is_encoder_decoder=True`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.GenerateEncoderDecoderOutput`],
                    - [`~generation.GenerateBeamEncoderDecoderOutput`]
        """
        # 1. Handle `generation_config` and kwargs that might update it, and validate the `.generate()` call
        self._validate_model_class()
        tokenizer = kwargs.pop("tokenizer", None)  # Pull this out first, we only use it for stopping criteria
        generation_config, model_kwargs = self._prepare_generation_config(generation_config, **kwargs)
        self._validate_model_kwargs(model_kwargs.copy())

        # 2. Set generation parameters if not already defined
        if synced_gpus is None:
            if is_deepspeed_zero3_enabled() and dist.get_world_size() > 1:
                synced_gpus = True
            else:
                synced_gpus = False

        logits_processor = logits_processor if logits_processor is not None else LogitsProcessorList()
        stopping_criteria = stopping_criteria if stopping_criteria is not None else StoppingCriteriaList()

        accepts_attention_mask = "attention_mask" in set(inspect.signature(self.forward).parameters.keys())
        requires_attention_mask = "encoder_outputs" not in model_kwargs
        kwargs_has_attention_mask = model_kwargs.get("attention_mask", None) is not None

        # 3. Define model inputs
        inputs_tensor, model_input_name, model_kwargs = self._prepare_model_inputs(
            inputs, generation_config.bos_token_id, model_kwargs
        )
        batch_size = inputs_tensor.shape[0]

        device = inputs_tensor.device
        self._prepare_special_tokens(generation_config, kwargs_has_attention_mask, device=device)

        # decoder-only models must use left-padding for batched generation.
        if not self.config.is_encoder_decoder and not is_torchdynamo_compiling():
            # If `input_ids` was given, check if the last id in any sequence is `pad_token_id`
            # Note: If using, `inputs_embeds` this check does not work, because we want to be more hands-off.
            if (
                generation_config.pad_token_id is not None
                and batch_size > 1
                and len(inputs_tensor.shape) == 2
                and torch.sum(inputs_tensor[:, -1] == generation_config.pad_token_id) > 0
            ):
                logger.warning(
                    "A decoder-only architecture is being used, but right-padding was detected! For correct "
                    "generation results, please set `padding_side='left'` when initializing the tokenizer."
                )

        # 4. Define other model kwargs
        # decoder-only models with inputs_embeds forwarding must use caching (otherwise we can't detect whether we are
        # generating the first new token or not, and we only want to use the embeddings for the first new token)
        if not self.config.is_encoder_decoder and model_input_name == "inputs_embeds":
            model_kwargs["use_cache"] = True
        else:
            model_kwargs["use_cache"] = generation_config.use_cache

        if not kwargs_has_attention_mask and requires_attention_mask and accepts_attention_mask:
            model_kwargs["attention_mask"] = self._prepare_attention_mask_for_generation(
                inputs_tensor, generation_config.pad_token_id, generation_config.eos_token_id
            )

        if self.config.is_encoder_decoder and "encoder_outputs" not in model_kwargs:
            # if model is encoder decoder encoder_outputs are created and added to `model_kwargs`
            model_kwargs = self._prepare_encoder_decoder_kwargs_for_generation(
                inputs_tensor, model_kwargs, model_input_name, generation_config
            )

        # 5. Prepare `input_ids` which will be used for auto-regressive generation
        if self.config.is_encoder_decoder:
            input_ids, model_kwargs = self._prepare_decoder_input_ids_for_generation(
                batch_size=batch_size,
                model_input_name=model_input_name,
                model_kwargs=model_kwargs,
                decoder_start_token_id=generation_config.decoder_start_token_id,
                device=inputs_tensor.device,
            )
        else:
            input_ids = inputs_tensor if model_input_name == "input_ids" else model_kwargs.pop("input_ids")

        if streamer is not None:
            streamer.put(input_ids.cpu())

        # 6. Prepare `max_length` depending on other stopping criteria.
        input_ids_length = input_ids.shape[-1]
        has_default_max_length = kwargs.get("max_length") is None and generation_config.max_length is not None
        has_default_min_length = kwargs.get("min_length") is None and generation_config.min_length is not None
        generation_config = self._prepare_generated_length(
            generation_config=generation_config,
            has_default_max_length=has_default_max_length,
            has_default_min_length=has_default_min_length,
            model_input_name=model_input_name,
            inputs_tensor=inputs_tensor,
            input_ids_length=input_ids_length,
        )

        if generation_config.cache_implementation is not None and model_kwargs.get("past_key_values") is not None:
            raise ValueError(
                "Passing both `cache_implementation` (used to initialize certain caches) and `past_key_values` (a "
                "Cache object) is unsupported. Please use only one of the two."
            )
        elif generation_config.cache_implementation in NEED_SETUP_CACHE_CLASSES_MAPPING:
            if not self._supports_cache_class:
                raise ValueError(
                    "This model does not support the `cache_implementation` argument. Please check the following "
                    "issue: https://github.com/huggingface/transformers/issues/28981."
                )
            if generation_config.cache_implementation == "static":
                if not self._supports_static_cache:
                    raise ValueError(
                        "This model does not support `cache_implementation='static'`. Please check the following "
                        "issue: https://github.com/huggingface/transformers/issues/28981"
                    )
                model_kwargs["past_key_values"] = self._get_static_cache(batch_size, generation_config.max_length)

        self._validate_generated_length(generation_config, input_ids_length, has_default_max_length)

        # 7. determine generation mode
        generation_mode = generation_config.get_generation_mode(assistant_model)

        if streamer is not None and (generation_config.num_beams > 1):
            raise ValueError(
                "`streamer` cannot be used with beam search (yet!). Make sure that `num_beams` is set to 1."
            )

        if self.device.type != input_ids.device.type:
            warnings.warn(
                "You are calling .generate() with the `input_ids` being on a device type different"
                f" than your model's device. `input_ids` is on {input_ids.device.type}, whereas the model"
                f" is on {self.device.type}. You may experience unexpected behaviors or slower generation."
                " Please make sure that you have put `input_ids` to the"
                f" correct device by calling for example input_ids = input_ids.to('{self.device.type}') before"
                " running `.generate()`.",
                UserWarning,
            )

        # 8. prepare distribution pre_processing samplers
        prepared_logits_processor = self._get_logits_processor(
            generation_config=generation_config,
            input_ids_seq_length=input_ids_length,
            encoder_input_ids=inputs_tensor,
            prefix_allowed_tokens_fn=prefix_allowed_tokens_fn,
            logits_processor=logits_processor,
            device=inputs_tensor.device,
            model_kwargs=model_kwargs,
            negative_prompt_ids=negative_prompt_ids,
            negative_prompt_attention_mask=negative_prompt_attention_mask,
        )

        # 9. prepare stopping criteria
1:        bos_token_id: int = None,
16:        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
21:            * decoder_start_token_id
24:        # no user input -> use decoder_start_token_id as decoder_input_ids
28:        # user input but doesn't start with decoder_start_token_id -> prepend decoder_start_token_id (and adjust
30:        elif (decoder_input_ids[..., 0] != decoder_start_token_id).all().item():
168:        return shift_tokens_right(labels, self.config.decoder.pad_token_id, self.config.decoder.bos_token_id)
196:        bos_token_id: Optional[int] = None,
209:        if bos_token_id is None:
210:            raise ValueError("`bos_token_id` has to be defined when no `input_ids` are provided.")
219:        return torch.ones((batch_size, 1), dtype=torch.long, device=self.device) * bos_token_id
221:    def _get_decoder_start_token_id(
222:        self, decoder_start_token_id: Union[int, List[int]] = None, bos_token_id: int = None
224:        decoder_start_token_id = (
225:            decoder_start_token_id
226:            if decoder_start_token_id is not None
227:            else self.generation_config.decoder_start_token_id
229:        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
231:        if decoder_start_token_id is not None:
232:            return decoder_start_token_id
233:        elif bos_token_id is not None:
234:            return bos_token_id
236:            "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
268:                method initializes it with `bos_token_id` and a batch size of 1. For decoder-only models `inputs`
                the previously generated tokens `inputs_ids` and the batch ID `batch_id`. This argument is useful for
                constrained generation conditioned on the prefix, as described in [Autoregressive Entity
                Retrieval](https://arxiv.org/abs/2010.00904).
            logits_processor (`LogitsProcessorList`, *optional*):
                Custom logits processors that complement the default logits processors built from arguments and a
                model's config. If a logit processor is passed that is already created with the arguments or a model's
                config an error is thrown.
            stopping_criteria (`StoppingCriteriaList`, *optional*):
                Custom stopping criteria that complement the default stopping criteria built from arguments and a
                model's config. If a stopping criteria is passed that is already created with the arguments or a
                model's config an error is thrown.
            kwargs (`Dict[str, Any]`, *optional*):
                Ad hoc parametrization of `generate_config` and/or additional model-specific kwargs that will be
                forwarded to the `forward` function of the model.

        Return:
            `torch.LongTensor` of shape `(batch_size * num_return_sequences, sequence_length)`: The generated
            sequences. The second dimension (sequence_length) is either equal to `max_length` or shorter if all batches
            finished early due to the `eos_token_id`.
        """
        # Handle `generation_config` and kwargs that might update it
        if generation_config is None:
            generation_config = self.generation_config
        generation_config = copy.deepcopy(generation_config)
        model_kwargs = generation_config.update(**kwargs)  # All unused kwargs must be model kwargs

        kwargs_has_attention_mask = model_kwargs.get("attention_mask", None) is not None
        self._prepare_special_tokens(generation_config, kwargs_has_attention_mask)

        # set default parameters
        n_docs = n_docs if n_docs is not None else self.config.n_docs

        # retrieve docs
        if self.retriever is not None and context_input_ids is None:
            question_hidden_states = self.question_encoder(input_ids, attention_mask=attention_mask)[0]
            out = self.retriever(
                input_ids,
                question_hidden_states.cpu().detach().to(torch.float32).numpy(),
                prefix=self.generator.config.prefix,
                n_docs=n_docs,
                return_tensors="pt",
            )
            context_input_ids, context_attention_mask, retrieved_doc_embeds = (
                out["context_input_ids"],
                out["context_attention_mask"],
                out["retrieved_doc_embeds"],
            )

            # set to correct device
            retrieved_doc_embeds = retrieved_doc_embeds.to(question_hidden_states)
            context_input_ids = context_input_ids.to(input_ids)
            context_attention_mask = context_attention_mask.to(input_ids)

            # compute doc_scores
            doc_scores = torch.bmm(question_hidden_states.unsqueeze(1), retrieved_doc_embeds.transpose(1, 2)).squeeze(
                1
            )

        assert (context_input_ids.shape[0] % n_docs) == 0, (
            f" The first dimension of `context_input_ids` should be a multiple of `n_docs`={n_docs}, but is"
            f" {context_input_ids.shape[0]}."
        )

        # batch_size
        batch_size = context_input_ids.shape[0] // n_docs


~~~

#### 5. bash

~~~
cd /testbed; sed -n 160,200p tests/generation/test_utils.py; sed -n 2435,2700p tests/generation/test_utils.py; grep -rn "generation_config=GenerationConfig\|GenerationConfig(" tests --include=*.py | grep -v "tests/generation/test_config" | head -40; python -c 'import transformers,torch;print(transformers.__file__,torch.__version__)'; ls ~/.cache/huggingface/hub 2>/dev/null
~~~

**Result 5**

~~~
exit code 0, 3.1s
    @staticmethod
    def _get_encoder_outputs(
        model, input_ids, attention_mask, output_attentions=None, output_hidden_states=None, num_interleave=1
    ):
        encoder = model.get_encoder()
        encoder_outputs = encoder(
            input_ids,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
        )
        encoder_outputs["last_hidden_state"] = encoder_outputs.last_hidden_state.repeat_interleave(
            num_interleave, dim=0
        )
        generation_config = copy.deepcopy(model.generation_config)
        model._prepare_special_tokens(generation_config)
        input_ids = torch.zeros_like(input_ids[:, :1]) + generation_config.decoder_start_token_id
        attention_mask = None
        return encoder_outputs, input_ids, attention_mask

    def _greedy_generate(
        self,
        model,
        input_ids,
        attention_mask,
        output_scores=False,
        output_logits=False,
        output_attentions=False,
        output_hidden_states=False,
        return_dict_in_generate=False,
    ):
        logits_process_kwargs, _ = self._get_logits_processor_and_warper_kwargs(
            input_ids.shape[-1],
            forced_bos_token_id=model.config.forced_bos_token_id,
            forced_eos_token_id=model.config.forced_eos_token_id,
        )

        model_kwargs = {"attention_mask": attention_mask} if attention_mask is not None else {}
        output_generate = model.generate(
            input_ids,
            do_sample=False,
                num_return_sequences=1,
                no_repeat_ngram_size=1,
                remove_invalid_values=True,
            )

        with self.assertRaises(ValueError):
            force_words = ["sind"]
            force_words_ids = [tokenizer(force_words, return_tensors="pt").input_ids]
            model.generate(
                input_ids,
                force_words_ids=force_words_ids,
                num_beams=10,
                num_return_sequences=1,
                no_repeat_ngram_size=1,
                remove_invalid_values=True,
            )

        with self.assertRaises(ValueError):
            model.generate(input_ids, force_words_ids=[])

        with self.assertRaises(ValueError):
            model.generate(input_ids, force_words_ids=[[-1]])

        with self.assertRaises(ValueError):
            model.generate(input_ids, force_words_ids=[[[-1]]])

    def test_batched_decoder_start_id(self):
        # PT-only test: TF doesn't support batched_decoder_start_id
        articles = [
            "Justin Timberlake and Jessica Biel, welcome to parenthood.",
            "Michael Phelps is arguably the most decorated Olympian of all time.",
        ]
        bart_tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        bart_model = BartForConditionalGeneration.from_pretrained("hf-internal-testing/tiny-random-bart").to(
            torch_device
        )
        input_ids = bart_tokenizer(articles, return_tensors="pt", padding=True).input_ids.to(torch_device)
        decoder_start_token_id = bart_model.generation_config.decoder_start_token_id
        decoder_start_token_id_batch = [decoder_start_token_id] * input_ids.shape[0]

        outputs = bart_model.generate(input_ids, decoder_start_token_id=decoder_start_token_id)

        outputs_batched_ids = bart_model.generate(input_ids, decoder_start_token_id=decoder_start_token_id_batch)

        self.assertListEqual(outputs.tolist(), outputs_batched_ids.tolist())

    def test_contrastive_search_batched(self):
        # PT-only test: TF doesn't have constrained beam search
        # Tests that contrastive search works with batched inputs (i.e. has the same output as for non-batched inputs)
        articles = ["Foo", "Bar Baz"]
        tokenizer = BartTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        model = BartForConditionalGeneration.from_pretrained("hf-internal-testing/tiny-random-bart").to(torch_device)

        model.config.eos_token_id = None
        input_ids_batched = tokenizer(articles, padding=True, return_tensors="pt").input_ids.to(torch_device)
        input_ids = tokenizer(articles[1], return_tensors="pt").input_ids.to(torch_device)

        output_sequences_batched = model.generate(
            input_ids=input_ids_batched, penalty_alpha=0.6, top_k=4, return_dict_in_generate=True, output_scores=True
        )
        output_sequences = model.generate(
            input_ids=input_ids, penalty_alpha=0.6, top_k=4, return_dict_in_generate=True, output_scores=True
        )

        batched_out = tokenizer.decode(output_sequences_batched.sequences[1], skip_special_tokens=True)
        out = tokenizer.decode(output_sequences.sequences[0], skip_special_tokens=True)
        self.assertEqual(batched_out, out)

        # output_sequences_batched.scores[0][1] -> 1st set of logits, 2nd sequence
        max_score_diff = (output_sequences_batched.scores[0][1] - output_sequences.scores[0][0]).abs().max()
        self.assertTrue(max_score_diff < 1e-5)

    def test_logits_processor_not_inplace(self):
        # PT-only test: TF fixes were not made
        article = "Today a dragon flew over Paris."
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        input_ids = tokenizer(article, return_tensors="pt").input_ids.to(torch_device)

        out = model.generate(input_ids, output_logits=True, output_scores=True, return_dict_in_generate=True)
        out_with_temp = model.generate(
            input_ids,
            temperature=0.5,
            do_sample=True,
            output_logits=True,
            output_scores=True,
            return_dict_in_generate=True,
        )

        # if no logits processor is used, scores == logits. Otherwise, the process
...[247 characters omitted]...
p_k_top_sampling(self):
        # Has TF equivalent: this test relies on random sampling
        generation_kwargs = {
            "do_sample": True,
            "num_beams": 1,
            "top_p": 0.7,
            "top_k": 10,
            "temperature": 0.7,
        }
        expectation = 20

        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        text = """Hello, my dog is cute and"""
        tokens = tokenizer(text, return_tensors="pt").to(torch_device)
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)

        # Only some seeds will work both on CPU/GPU for a fixed `expectation` value.
        # The selected seed is not guaranteed to work on all torch versions.
        torch.manual_seed(1)
        eos_token_id = 846
        generated_tokens = model.generate(**tokens, eos_token_id=eos_token_id, **generation_kwargs)
        self.assertTrue(expectation == len(generated_tokens[0]))

        torch.manual_seed(1)
        eos_token_id = [846, 198]
        generated_tokens = model.generate(**tokens, eos_token_id=eos_token_id, **generation_kwargs)
        self.assertTrue(expectation == len(generated_tokens[0]))

    def test_model_kwarg_encoder_signature_filtering(self):
        # Has TF equivalent: ample use of framework-specific code
        bart_tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-bart")
        article = """Hugging Face is a technology company based in New York and Paris."""
        input_ids = bart_tokenizer(article, return_tensors="pt").input_ids.to(torch_device)
        bart_model = BartForConditionalGeneration.from_pretrained("hf-internal-testing/tiny-random-bart").to(
            torch_device
        )
        output = bart_model.generate(input_ids).cpu().numpy()

        # Let's create a fake model that has a different signature. In particular, this fake model accepts "foo" as an
        # argument. Because "foo" is not in the encoder signature and doesn't start with "decoder_", it will be part of
        # the encoder kwargs prior to signature filtering, which would lead to an exception. But filtering kicks in and
        # saves the day.
        class FakeBart(BartForConditionalGeneration):
            def forward(self, input_ids, foo=None, **kwargs):
                return super().forward(input_ids, **kwargs)

        bart_model = FakeBart.from_pretrained("hf-internal-testing/tiny-random-bart").to(torch_device)
        fake_output = bart_model.generate(input_ids, foo="bar").cpu().numpy()
        self.assertTrue(np.array_equal(output, fake_output))

        # Encoder signature filtering only kicks in if it doesn't accept wildcard kwargs. The following test will fail
        # because it doesn't do signature filtering.
        class FakeEncoder(bart_model.model.encoder.__class__):
            def forward(self, input_ids, **kwargs):
                return super().forward(input_ids, **kwargs)

        fake_encoder = FakeEncoder(bart_model.config, bart_model.model.shared).to(torch_device)
        bart_model.model.encoder = fake_encoder

        # Normal generation still works (the output will be different because the encoder weights are different)
        fake_output = bart_model.generate(input_ids).cpu().numpy()
        with self.assertRaises(TypeError):
            # FakeEncoder.forward() accepts **kwargs -> no filtering -> type error due to unexpected input "foo"
            bart_model.generate(input_ids, foo="bar")

    def test_default_max_length_warning(self):
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        model.config.pad_token_id = tokenizer.eos_token_id

        text = "Hello world"
        tokenized_inputs = tokenizer([text], return_tensors="pt")
        input_ids = tokenized_inputs.input_ids.to(torch_device)

        # Default generation config value of 20 -> emits warning
        with self.assertWarns(UserWarning):
            model.generate(input_ids)

        # Explicitly setting max_length to 20 -> no warning
        with warnings.catch_warnings(record=True) as warning_list:
            model.generate(input_ids, max_length=20)
            self.assertEqual(len(warning_list), 0)

        # Generation config max_length != 20 -> no warning
        with warnings.catch_warnings(record=True) as warning_list:
            # generation_config is modified -> legacy mode is disabled = generation_config takes precedence
            model.generation_config.max_length = 10
            model.generate(input_ids)
            self.assertEqual(len(warning_list), 0)

    def test_length_warning_assisted_generation(self):
        # PT-only test: TF doesn't support assisted decoding yet.
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        assistant = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        model.config.pad_token_id = tokenizer.eos_token_id
        assistant.config.pad_token_id = tokenizer.eos_token_id

        text = "Hello world"
        tokenized_inputs = tokenizer([text], return_tensors="pt")
        input_ids = tokenized_inputs.input_ids.to(torch_device)

        # This should not raise any warning that min length is not feasible in candidate generation
        with warnings.catch_warnings(record=True) as warning_list:
            model.generate(
                input_ids,
                assistant_model=assistant,
                min_new_tokens=10,
                max_length=20,
            )
            self.assertEqual(len(warning_list), 0)

    def test_generated_length_assisted_generation(self):
        # PT-only test: TF doesn't support assisted decoding yet.
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        assistant = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        model.config.pad_token_id = tokenizer.eos_token_id
        assistant.config.pad_token_id = tokenizer.eos_token_id

        text = "Hello world"
        tokenized_inputs = tokenizer([text], return_tensors="pt")
        input_ids = tokenized_inputs.input_ids.to(torch_device)
        input_length = input_ids.shape[-1]

        out = model.generate(
            input_ids,
            assistant_model=assistant,
            min_new_tokens=10,
            max_new_tokens=20,
        )
        self.assertTrue((10 + input_length) <= out.shape[-1] <= (20 + input_length))

        out = model.generate(
            input_ids,
            assistant_model=assistant,
            min_new_tokens=10,
        )
        self.assertTrue((input_length + 10) <= out.shape[-1] <= 20)

    def test_model_kwarg_assisted_decoding_decoder_only(self):
        # PT-only test: TF doesn't support assisted decoding yet.
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        model.config.pad_token_id = tokenizer.eos_token_id

        text = "Hello world"
        tokenized_inputs = tokenizer([text], return_tensors="pt")
        input_ids = tokenized_inputs.input_ids.to(torch_device)

        # Traditional way of generating text
        outputs_normal = model.generate(input_ids)
        self.assertEqual(outputs_normal.shape, (1, 20))

        # Should be different with token_type_ids
        outputs_tti = model.generate(
            input_ids,
            token_type_ids=torch.zeros(input_ids.shape, dtype=torch.long).to(torch_device),
        )
        with self.assertRaises(AssertionError):
            self.assertListEqual(outputs_tti.tolist(), outputs_normal.tolist())

        # Assistant model
        assistant = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        assistant.config.pad_token_id = tokenizer.eos_token_id

        # If assisted generation passes model_kwargs correctly, should be same as previous
        outputs_assisted = model.generate(
            input_ids,
            token_type_ids=torch.zeros(input_ids.shape, dtype=torch.long).to(torch_device),
            assistant_model=assistant,
        )
        self.assertListEqual(outputs_assisted.tolist(), outputs_tti.tolist())
tests/models/bert_generation/test_tokenization_bert_generation.py:226:        config = BertGenerationConfig()
tests/models/bert_generation/test_modeling_bert_generation.py:88:        return BertGenerationConfig(
tests/models/bark/test_modeling_bark.py:772:        semantic_generation_config = BarkSemanticGenerationConfig(semantic_vocab_size=0)
tests/models/bark/test_modeling_bark.py:773:        coarse_generation_config = BarkCoarseGenerationConfig(n_coarse_codebooks=config.n_codes_given)
tests/models/bark/test_modeling_bark.py:774:        fine_generation_config = BarkFineGenerationConfig(
tests/models/bark/test_modeling_bark.py:1064:        semantic_generation_config = BarkSemanticGenerationConfig(**self.model.generation_config.semantic_config)
tests/models/bark/test_modeling_bark.py:1069:        coarse_generation_config = BarkCoarseGenerationConfig(**self.model.generation_config.coarse_acoustics_config)
tests/models/bark/test_modeling_bark.py:1074:        fine_generation_config = BarkFineGenerationConfig(**self.model.generation_config.fine_acoustics_config)
tests/trainer/test_trainer_seq2seq.py:194:        gen_config = GenerationConfig(do_sample=False, top_p=0.9)  # bad: top_p is not compatible with do_sample=False
/testbed/src/transformers/__init__.py 2.5.1+cpu
version.txt

~~~

#### 6. bash

~~~
cd /testbed; git show 7130a22db^:src/transformers/generation/utils.py | grep -n "self.generation_config\.\|generation_config.*_token_id"; echo; grep -n "self.generation_config\." src/transformers/generation/utils.py; echo; git show 7130a22db -- src/transformers/generation/utils.py | sed -n '/_get_decoder_start_token_id/,/_expand_inputs/p' | head -60; git show 7130a22db -- src/transformers/generation/utils.py | grep -n "_token_id" | sed -n 60,140p
~~~

**Result 6**

~~~
exit code 0, 0.3s
577:            else self.generation_config.decoder_start_token_id
579:        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
728:        # better score (i.e. keep len(list(generation_config.eos_token_id)) + 1)
730:            if isinstance(generation_config.eos_token_id, list):
731:                min_tokens_to_keep = len(generation_config.eos_token_id) + 1
826:                NoBadWordsLogitsProcessor(generation_config.bad_words_ids, generation_config.eos_token_id)
830:            and generation_config.eos_token_id is not None
833:            processors.append(MinLengthLogitsProcessor(generation_config.min_length, generation_config.eos_token_id))
836:            and generation_config.eos_token_id is not None
841:                    input_ids_seq_length, generation_config.min_new_tokens, generation_config.eos_token_id
850:        if generation_config.forced_bos_token_id is not None:
851:            processors.append(ForcedBOSTokenLogitsProcessor(generation_config.forced_bos_token_id))
852:        if generation_config.forced_eos_token_id is not None:
854:                ForcedEOSTokenLogitsProcessor(generation_config.max_length, generation_config.forced_eos_token_id)
862:                    generation_config.eos_token_id,
872:                if (input_ids_seq_length > 1 or generation_config.forced_bos_token_id is None)
920:        if generation_config.eos_token_id is not None:
921:            criteria.append(EosTokenCriteria(eos_token_id=generation_config.eos_token_id))
1269:                and self.generation_config._from_model_config
1270:                and self.generation_config._original_object_hash == hash(self.generation_config)
1463:        if generation_config.pad_token_id is None and generation_config.eos_token_id is not None:
1469:            eos_token_id = generation_config.eos_token_id
1473:            generation_config.pad_token_id = eos_token_id
1481:            inputs, generation_config.bos_token_id, model_kwargs
1498:                inputs_tensor, generation_config.pad_token_id, generation_config.eos_token_id
1506:                generation_config.pad_token_id is not None
1508:                and torch.sum(inputs_tensor[:, -1] == generation_config.pad_token_id) > 0
1528:                decoder_start_token_id=generation_config.decoder_start_token_id,
1529:                bos_token_id=generation_config.bos_token_id,
1924:        pad_token_id = generation_config.pad_token_id
2276:        pad_token_id = generation_config.pad_token_id
2439:        pad_token_id = generation_config.pad_token_id
2625:        pad_token_id = generation_config.pad_token_id
2626:        eos_token_id = generation_config.eos_token_id
2896:        pad_token_id = generation_config.pad_token_id
2897:        eos_token_id = generation_config.eos_token_id
3119:        pad_token_id = generation_config.pad_token_id
3120:        eos_token_id = generation_config.eos_token_id
3404:        pad_token_id = generation_config.pad_token_id
3405:        eos_token_id = generation_config.eos_token_id

1277:                and self.generation_config._from_model_config
1278:                and self.generation_config._original_object_hash == hash(self.generation_config)

-        decoder_start_token_id = self._get_decoder_start_token_id(decoder_start_token_id, bos_token_id)
+        # 2. `decoder_start_token_id` must have shape (batch_size, 1)
         if device is None:
             device = self.device
-        if isinstance(decoder_start_token_id, list):
-            if len(decoder_start_token_id) != batch_size:
+        if decoder_start_token_id.ndim == 1:
+            if decoder_start_token_id.shape[0] != batch_size:
                 raise ValueError(
-                    f"`decoder_start_token_id` expcted to have length {batch_size} but got {len(decoder_start_token_id)}"
+                    f"`decoder_start_token_id` expected to have length {batch_size} but got {decoder_start_token_id.shape[0]}"
                 )
-            decoder_input_ids_start = torch.tensor(decoder_start_token_id, dtype=torch.long, device=device)
-            decoder_input_ids_start = decoder_input_ids_start.view(-1, 1)
+            decoder_start_token_id = decoder_start_token_id.view(-1, 1)
         else:
-            decoder_input_ids_start = (
+            decoder_start_token_id = (
                 torch.ones((batch_size, 1), dtype=torch.long, device=device) * decoder_start_token_id
             )

+        # 3. Encoder-decoder models expect the `decoder_input_ids` to start with a special token. Let's ensure that.
         # no user input -> use decoder_start_token_id as decoder_input_ids
         if decoder_input_ids is None:
-            decoder_input_ids = decoder_input_ids_start
+            decoder_input_ids = decoder_start_token_id
         # exception: Donut checkpoints have task-specific decoder starts and don't expect a BOS token
         elif self.config.model_type == "vision-encoder-decoder" and "donut" in self.name_or_path.lower():
             pass
@@ -550,14 +565,8 @@ class GenerationMixin:
             pass
         # user input but doesn't start with decoder_start_token_id -> prepend decoder_start_token_id (and adjust
         # decoder_attention_mask if provided)
-        elif (
-            isinstance(decoder_start_token_id, int)
-            and (decoder_input_ids[:, 0] != decoder_start_token_id).all().item()
-        ) or (
-            isinstance(decoder_start_token_id, torch.Tensor)
-            and (decoder_input_ids[:, 0] != decoder_start_token_id[:, 0]).all().item()
-        ):
-            decoder_input_ids = torch.cat([decoder_input_ids_start, decoder_input_ids], dim=-1)
+        elif (decoder_input_ids[:, 0] != decoder_start_token_id[:, 0]).all().item():
+            decoder_input_ids = torch.cat([decoder_start_token_id, decoder_input_ids], dim=-1)
             if "decoder_attention_mask" in model_kwargs:
                 decoder_attention_mask = model_kwargs["decoder_attention_mask"]
                 decoder_attention_mask = torch.cat(
@@ -568,24 +577,6 @@ class GenerationMixin:

         return decoder_input_ids, model_kwargs

-    def _get_decoder_start_token_id(
-        self, decoder_start_token_id: Union[int, List[int]] = None, bos_token_id: int = None
-    ) -> int:
-        decoder_start_token_id = (
-            decoder_start_token_id
-            if decoder_start_token_id is not None
-            else self.generation_config.decoder_start_token_id
-        )
-        bos_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
-
191:+            elif isinstance(generation_config.eos_token_id, torch.Tensor):
192:+                min_tokens_to_keep = generation_config.eos_token_id.shape[0] + 1
218:+        bos_token_id = _tensor_or_none(generation_config.bos_token_id)
219:+        eos_token_id = _tensor_or_none(generation_config.eos_token_id)
220:+        pad_token_id = _tensor_or_none(generation_config.pad_token_id)
221:+        decoder_start_token_id = _tensor_or_none(generation_config.decoder_start_token_id)
222:+        decoder_start_token_id = decoder_start_token_id if decoder_start_token_id is not None else bos_token_id
225:+        if eos_token_id is not None and eos_token_id.ndim == 0:
226:+            eos_token_id = eos_token_id.unsqueeze(0)
229:+        if pad_token_id is None and eos_token_id is not None:
235:+            pad_token_id = eos_token_id[0]
236:+            logger.warning(f"Setting `pad_token_id` to `eos_token_id`:{pad_token_id} for open-end generation.")
239:+        if self.config.is_encoder_decoder and decoder_start_token_id is None:
241:+                "`decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation."
243:+        if eos_token_id is not None and (torch.is_floating_point(eos_token_id) or (eos_token_id < 0).any()):
245:+                f"`eos_token_id` should consist of positive integers, but is {eos_token_id}. Your generation will not "
250:+        generation_config.bos_token_id = bos_token_id
251:+        generation_config.eos_token_id = eos_token_id
252:+        generation_config.pad_token_id = pad_token_id
253:+        generation_config.decoder_start_token_id = decoder_start_token_id
262:-        if generation_config.pad_token_id is None and generation_config.eos_token_id is not None:
268:-            eos_token_id = generation_config.eos_token_id
269:-            if isinstance(eos_token_id, list):
270:-                eos_token_id = eos_token_id[0]
271:-            logger.warning(f"Setting `pad_token_id` to `eos_token_id`:{eos_token_id} for open-end generation.")
272:-            generation_config.pad_token_id = eos_token_id
284:             inputs, generation_config.bos_token_id, model_kwargs
301:-                inputs_tensor, generation_config.pad_token_id, generation_config.eos_token_id
308:             # If `input_ids` was given, check if the last id in any sequence is `pad_token_id`
311:                 generation_config.pad_token_id is not None
314:                 and torch.sum(inputs_tensor[:, -1] == generation_config.pad_token_id) > 0
330:+                inputs_tensor, generation_config.pad_token_id, generation_config.eos_token_id
343:                 decoder_start_token_id=generation_config.decoder_start_token_id,
344:-                bos_token_id=generation_config.bos_token_id,
352:-        if isinstance(eos_token_id, int):
353:-            eos_token_id = [eos_token_id]
361:             # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
362:-            n_eos_tokens = len(eos_token_id) if eos_token_id else 0
363:+            n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0
371:-        if isinstance(eos_token_id, int):
372:-            eos_token_id = [eos_token_id]
381:-        if isinstance(eos_token_id, int):
382:-            eos_token_id = [eos_token_id]
390:                 # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
391:-                n_eos_tokens = len(eos_token_id) if eos_token_id else 0
392:+                n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0
400:-        if isinstance(eos_token_id, int):
401:-            eos_token_id = [eos_token_id]
409:             # Sample 1 + len(eos_token_id) next tokens for each beam so we have at least 1 non eos token per beam.
410:-            n_eos_tokens = len(eos_token_id) if eos_token_id else 0
411:+            n_eos_tokens = eos_token_id.shape[0] if eos_token_id is not None else 0

~~~

#### 7. bash

~~~
cd /testbed; grep -rn "eos_token_id *= *None\|pad_token_id *= *None\|bos_token_id *= *None\|decoder_start_token_id *= *None\|eos_token_id\": None" tests src/transformers/models src/transformers/generation --include=*.py | grep -v "configuration_\|tokeniz\|def \|/test_.*_tf\|_tf_\|_flax_" | head -60; grep -n "_token_id" -B1 -A4 src/transformers/generation/configuration_utils.py | sed -n 1,110p; grep -n "special token\|decoder_start\|eos_token_id\|pad_token_id" docs/source/en/generation_strategies.md docs/source/en/llm_tutorial.md docs/source/en/main_classes/text_generation.md
~~~

**Result 7**

~~~
exit code 0, 0.4s
tests/models/mbart/test_modeling_mbart.py:127:        self.forced_bos_token_id = None
tests/models/mbart/test_modeling_mbart.py:128:        self.forced_eos_token_id = None
tests/models/reformer/test_modeling_reformer.py:417:        config.eos_token_id = None
tests/models/reformer/test_modeling_reformer.py:697:        config.eos_token_id = None
tests/models/reformer/test_modeling_reformer.py:698:        config.forced_eos_token_id = None
tests/models/whisper/test_modeling_whisper.py:1413:        model.generation_config.eos_token_id = None
tests/models/whisper/test_modeling_whisper.py:1414:        model.config.eos_token_id = None
tests/models/whisper/test_modeling_whisper.py:1474:        model.generation_config.eos_token_id = None
tests/models/whisper/test_modeling_whisper.py:1475:        model.config.eos_token_id = None
tests/models/marian/test_modeling_marian.py:138:        self.forced_bos_token_id = None
tests/models/marian/test_modeling_marian.py:139:        self.forced_eos_token_id = None
tests/models/musicgen/test_modeling_musicgen.py:298:        forced_bos_token_id=None,
tests/models/musicgen/test_modeling_musicgen.py:299:        forced_eos_token_id=None,
tests/models/musicgen/test_modeling_musicgen.py:1485:        forced_bos_token_id=None,
tests/models/musicgen/test_modeling_musicgen.py:1486:        forced_eos_token_id=None,
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:473:            enc_dec_model.config.eos_token_id = None
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:475:            enc_dec_model.config.decoder.eos_token_id = None
tests/models/encoder_decoder/test_modeling_encoder_decoder.py:477:            enc_dec_model.generation_config.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:287:            enc_dec_model.config.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:289:            enc_dec_model.config.decoder.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:291:            enc_dec_model.generation_config.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:788:            enc_dec_model.config.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:790:            enc_dec_model.config.decoder.eos_token_id = None
tests/models/vision_encoder_decoder/test_modeling_vision_encoder_decoder.py:792:            enc_dec_model.generation_config.eos_token_id = None
tests/models/blenderbot_small/test_modeling_blenderbot_small.py:119:        self.forced_bos_token_id = None
tests/models/blenderbot_small/test_modeling_blenderbot_small.py:120:        self.forced_eos_token_id = None
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:351:            enc_dec_model.config.eos_token_id = None
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:353:            enc_dec_model.config.decoder.eos_token_id = None
tests/models/speech_encoder_decoder/test_modeling_speech_encoder_decoder.py:355:            enc_dec_model.generation_config.eos_token_id = None
tests/models/blenderbot/test_modeling_blenderbot.py:122:        self.forced_bos_token_id = None
tests/models/blenderbot/test_modeling_blenderbot.py:123:        self.forced_eos_token_id = None
tests/models/bart/test_modeling_bart.py:130:        self.forced_bos_token_id = None
tests/models/bart/test_modeling_bart.py:131:        self.forced_eos_token_id = None
tests/models/pegasus/test_modeling_pegasus.py:118:        self.forced_bos_token_id = None
tests/models/pegasus/test_modeling_pegasus.py:119:        self.forced_eos_token_id = None
tests/models/musicgen_melody/test_modeling_musicgen_melody.py:301:        forced_bos_token_id=None,
tests/models/musicgen_melody/test_modeling_musicgen_melody.py:302:        forced_eos_token_id=None,
tests/models/musicgen_melody/test_modeling_musicgen_melody.py:1469:        forced_bos_token_id=None,
tests/models/musicgen_melody/test_modeling_musicgen_melody.py:1470:        forced_eos_token_id=None,
tests/test_modeling_utils.py:1153:                    config_no_pad_token.pad_token_id = None
tests/generation/test_framework_agnostic.py:88:        bart_model.config.eos_token_id = None
tests/generation/test_framework_agnostic.py:144:        model.config.eos_token_id = None
tests/generation/test_framework_agnostic.py:173:            eos_token_id=None,
tests/generation/test_framework_agnostic.py:209:            eos_token_id=None,
tests/generation/test_framework_agnostic.py:242:            eos_token_id=None,
tests/generation/test_framework_agnostic.py:313:            eos_token_id=None,
tests/generation/test_framework_agnostic.py:349:            eos_token_id=None,
tests/generation/test_framework_agnostic.py:416:        model.config.eos_token_id = None
tests/generation/test_framework_agnostic.py:468:        model.config.eos_token_id = None
tests/generation/test_framework_agnostic.py:532:        model.generation_config.eos_token_id = None
tests/generation/test_utils.py:105:        config.eos_token_id = None
tests/generation/test_utils.py:106:        config.forced_eos_token_id = None
tests/generation/test_utils.py:113:        forced_bos_token_id=None,
tests/generation/test_utils.py:114:        forced_eos_token_id=None,
tests/generation/test_utils.py:760:            config.pad_token_id = None
tests/generation/test_utils.py:1547:            model.generation_config.forced_eos_token_id = None
tests/generation/test_utils.py:2075:            eos_token_id=None,
tests/generation/test_utils.py:2488:        model.config.eos_token_id = None
tests/generation/test_utils.py:2956:        model.generate(inputs_embeds=inputs_embeds, max_length=20, bos_token_id=None)
tests/generation/test_utils.py:2960:            model.generate(max_length=20, bos_token_id=None)
189-            certain tokens as defined by `Constraint` objects, in the most sensible way possible.
190:        forced_bos_token_id (`int`, *optional*, defaults to `model.config.forced_bos_token_id`):
191:            The id of the token to force as the first generated token after the `decoder_start_token_id`. Useful for
192-            multilingual models like [mBART](../model_doc/mbart) where the first generated token needs to be the target
193-            language token.
194:        forced_eos_token_id (`Union[int, List[int]]`, *optional*, defaults to `model.config.forced_eos_token_id`):
195-            The id of the token to force as the last generated token when `max_length` is reached. Optionally, use a
196-            list to set multiple *end-of-sequence* tokens.
197-        remove_invalid_values (`bool`, *optional*, defaults to `model.config.remove_invalid_values`):
198-            Whether to remove possible *nan* and *inf* outputs of the model to prevent the generation method to crash.
--
262-
263:        pad_token_id (`int`, *optional*):
264-            The id of the *padding* token.
265:        bos_token_id (`int`, *optional*):
266-            The id of the *beginning-of-sequence* token.
267:        eos_token_id (`Union[int, List[int]]`, *optional*):
268-            The id of the *end-of-sequence* token. Optionally, use a list to set multiple *end-of-sequence* tokens.
269-
270-        > Generation parameters exclusive to encoder-decoder models
271-
--
274-            `decoder_input_ids`.
275:        decoder_start_token_id (`Union[int, List[int]]`, *optional*):
276-            If an encoder-decoder model starts decoding with a different token than *bos*, the id of that token or a list of length
277-            `batch_size`. Indicating a list enables different start ids for each element in the batch
278-            (e.g. multilingual models with different target languages in one batch)
279-
--
343-        self.constraints = kwargs.pop("constraints", None)
344:        self.forced_bos_token_id = kwargs.pop("forced_bos_token_id", None)
345:        self.forced_eos_token_id = kwargs.pop("forced_eos_token_id", None)
346-        self.remove_invalid_values = kwargs.pop("remove_invalid_values", False)
347-        self.exponential_decay_length_penalty = kwargs.pop("exponential_decay_length_penalty", None)
348-        self.suppress_tokens = kwargs.pop("suppress_tokens", None)
349-        self.begin_suppress_tokens = kwargs.pop("begin_suppress_tokens", None)
--
370-        # Special tokens that can be used at generation time
371:        self.pad_token_id = kwargs.pop("pad_token_id", None)
372:        self.bos_token_id = kwargs.pop("bos_token_id", None)
373:        self.eos_token_id = kwargs.pop("eos_token_id", None)
374-
375-        # Generation parameters exclusive to encoder-decoder models
376-        self.encoder_no_repeat_ngram_size = kwargs.pop("encoder_no_repeat_ngram_size", 0)
377:        self.decoder_start_token_id = kwargs.pop("decoder_start_token_id", None)
378-
379-        # Assistant generation
380-        self.num_assistant_tokens = kwargs.pop("num_assistant_tokens", 5)
381-        self.num_assistant_tokens_schedule = kwargs.pop("num_assistant_tokens_schedule", "heuristic")
--
492-            raise ValueError(f"`max_new_tokens` must be greater than 0, but is {self.max_new_tokens}.")
493:        if self.pad_token_id is not None and self.pad_token_id < 0:
494-            warnings.warn(
495:                f"`pad_token_id` should be positive but got {self.pad_token_id}. This will cause errors when batch generating, if there is padding. "
496:                "Please set `pas_token_id` explicitly by `model.generation_config.pad_token_id=PAD_TOKEN_ID` to avoid errors in generation, and ensure your `input_ids` input does not have negative values."
497-            )
498-
499-        # Validation of attribute relations:
500-        fix_location = ""
docs/source/en/generation_strategies.md:61:  "eos_token_id": 50256
docs/source/en/generation_strategies.md:112:...     max_new_tokens=50, do_sample=True, top_k=50, eos_token_id=model.config.eos_token_id
docs/source/en/generation_strategies.md:131:...     decoder_start_token_id=0,
docs/source/en/generation_strategies.md:132:...     eos_token_id=model.config.eos_token_id,
docs/source/en/generation_strategies.md:133:...     pad_token=model.config.pad_token_id,
docs/source/en/generation_strategies.md:209:>>> tok.pad_token_id = tok.eos_token_id

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; for t in tests/models/t5/test_modeling_t5.py tests/models/bart/test_modeling_bart.py tests/models/rag/test_modeling_rag.py tests/models/whisper/test_modeling_whisper.py tests/models/gpt2/test_modeling_gpt2.py tests/models/musicgen/test_modeling_musicgen.py tests/models/encoder_decoder/test_modeling_encoder_decoder.py tests/models/speech_to_text/test_modeling_speech_to_text.py; do echo $t; python -m pytest -q -x --maxfail=1000 -n 8 $t 2>&1 | grep \"^FAILED\\|^ERROR\\|passed\" | cut -c1-170 > /tmp/base_$(basename $t).txt; tail -1 /tmp/base_$(basename $t).txt; done",
 "timeout_s": 1800
}
~~~

**Result 8**

~~~
exit code 0, 469.1s
tests/models/t5/test_modeling_t5.py
7 failed, 141 passed, 141 skipped, 35 warnings in 41.97s
tests/models/bart/test_modeling_bart.py
10 failed, 165 passed, 113 skipped, 42 warnings in 50.00s
tests/models/rag/test_modeling_rag.py
14 passed, 9 skipped, 61 warnings in 36.93s
tests/models/whisper/test_modeling_whisper.py
2 failed, 249 passed, 184 skipped, 40 warnings in 53.62s
tests/models/gpt2/test_modeling_gpt2.py
6 failed, 88 passed, 74 skipped, 39 warnings in 57.82s
tests/models/musicgen/test_modeling_musicgen.py
1 failed, 156 passed, 144 skipped, 109 warnings in 92.17s (0:01:32)
tests/models/encoder_decoder/test_modeling_encoder_decoder.py
80 passed, 10 skipped, 56 warnings in 38.82s
tests/models/speech_to_text/test_modeling_speech_to_text.py
2 failed, 74 passed, 75 skipped, 38 warnings in 56.18s

~~~

**Solver note**

~~~
The #30624 change dropped the decoder start token fallback to generation_config, which TF, Flax and Musicgen still keep. I'm writing tests first to cover the explicit None cases.


~~~

#### 9. bash

~~~
cd /testbed; sed -n 15,84p tests/generation/test_utils.py; grep -n "def \|generation_config\|GenerationConfig" tests/models/rag/test_modeling_rag.py | sed -n 1,60p; sed -n 375,425p tests/models/rag/test_modeling_rag.py; grep -n "decoder_start_token_id\|bos_token_id" src/transformers/models/rag/*.py; grep -n "def create_and_check_generate" -A20 tests/models/t5/test_modeling_t5.py; sed -n 2945,2965p tests/generation/test_utils.py; cat /tmp/base_test_modeling_t5.txt
~~~

**Result 9**

~~~
exit code 1, 0.5s


import copy
import inspect
import tempfile
import unittest
import warnings

import numpy as np
from parameterized import parameterized

from transformers import is_torch_available, pipeline, set_seed
from transformers.testing_utils import (
    is_flaky,
    require_accelerate,
    require_torch,
    require_torch_multi_accelerator,
    slow,
    torch_device,
)

from ..test_modeling_common import floats_tensor, ids_tensor
from .test_framework_agnostic import GenerationIntegrationTestsMixin


if is_torch_available():
    import torch

    from transformers import (
        AutoModelForCausalLM,
        AutoModelForSeq2SeqLM,
        AutoModelForSpeechSeq2Seq,
        AutoModelForVision2Seq,
        AutoTokenizer,
        BartForCausalLM,
        BartForConditionalGeneration,
        BartTokenizer,
        GPT2LMHeadModel,
        GPT2Tokenizer,
        ImageGPTForCausalImageModeling,
        SpeechEncoderDecoderModel,
    )
    from transformers.cache_utils import DynamicCache
    from transformers.generation import (
        BeamSampleDecoderOnlyOutput,
        BeamSampleEncoderDecoderOutput,
        BeamSearchDecoderOnlyOutput,
        BeamSearchEncoderDecoderOutput,
        DisjunctiveConstraint,
        GenerateBeamDecoderOnlyOutput,
        GenerateBeamEncoderDecoderOutput,
        GenerateDecoderOnlyOutput,
        GenerateEncoderDecoderOutput,
        GreedySearchDecoderOnlyOutput,
        GreedySearchEncoderDecoderOutput,
        LogitsProcessorList,
        MaxLengthCriteria,
        MinLengthLogitsProcessor,
        PhrasalConstraint,
        SampleDecoderOnlyOutput,
        SampleEncoderDecoderOutput,
        StoppingCriteria,
        StoppingCriteriaList,
        WatermarkDetector,
        WatermarkingConfig,
    )
    from transformers.generation.utils import _speculative_sampling


class GenerationTesterMixin:
70:def _assert_tensors_equal(a, b, atol=1e-12, prefix=""):
85:def require_retrieval(test_case):
112:    def setUp(self):
180:    def dpr_tokenizer(self) -> DPRQuestionEncoderTokenizer:
184:    def dpr_ctx_encoder_tokenizer(self) -> DPRContextEncoderTokenizer:
188:    def bart_tokenizer(self) -> BartTokenizer:
192:    def t5_tokenizer(self) -> BartTokenizer:
195:    def tearDown(self):
202:    def get_retriever(self, config):
226:    def check_model_with_retriever(
258:    def check_model_with_end2end_retriever(
298:    def check_model_generate_from_context_input_ids(
345:    def check_model_generate(
366:    def check_model_without_retriever(
425:    def check_model_custom_n_docs(
486:    def check_model_with_mismatch_n_docs_value(
544:    def check_model_with_encoder_outputs(
586:    def test_model_with_retriever(self):
590:    def test_model_with_end2end_retriever(self):
594:    def test_model_without_retriever(self):
598:    def test_model_with_encoder_outputs(self):
602:    def test_model_generate(self):
606:    def test_model_with_custom_n_docs(self):
611:    def test_model_with_mismatch_n_docs_value(self):
622:    def config_and_inputs(self):
653:    def config_and_inputs(self):
684:    def tearDown(self):
691:    def sequence_model(self):
701:    def token_model(self):
710:    def get_rag_config(self):
737:    def test_rag_sequence_inference(self):
776:    def test_rag_token_inference(self):
815:    def test_rag_token_generate_beam(self):
854:    def test_rag_sequence_generate_beam(self):
893:    def test_data_questions(self):
906:    def test_rag_sequence_generate_batch(self):
945:    def test_rag_sequence_generate_batch_from_context_input_ids(self):
998:    def test_rag_token_generate_batch(self):
1043:    def tearDown(self):
1049:    def get_rag_config(self):
1076:    def test_rag_sequence_from_pretrained(self):
1135:    def test_rag_token_from_pretrained(self):
            model = model_class(config).to(torch_device)
            model.eval()
            self.assertTrue(model.config.is_encoder_decoder)

            question_hidden_states = model.question_encoder(input_ids, attention_mask=attention_mask)[0]

            out = retriever(
                input_ids,
                question_hidden_states.cpu().detach().to(torch.float32).numpy(),
                prefix=config.generator.prefix,
                return_tensors="pt",
            )

            context_input_ids, context_attention_mask, retrieved_doc_embeds = (
                out["context_input_ids"],
                out["context_attention_mask"],
                out["retrieved_doc_embeds"],
            )

            # cast
            retrieved_doc_embeds = retrieved_doc_embeds.to(question_hidden_states)
            context_input_ids = context_input_ids.to(input_ids)
            context_attention_mask = context_attention_mask.to(input_ids)

            # compute doc_scores
            doc_scores = torch.bmm(question_hidden_states.unsqueeze(1), retrieved_doc_embeds.transpose(1, 2)).squeeze(
                1
            )

            outputs = model(
                context_input_ids=context_input_ids,
                context_attention_mask=context_attention_mask,
                doc_scores=doc_scores,
                decoder_input_ids=decoder_input_ids,
                decoder_attention_mask=decoder_attention_mask,
            )

            # logits
            self.assertEqual(
                outputs.logits.shape,
                (self.n_docs * decoder_input_ids.shape[0], decoder_input_ids.shape[1], config.generator.vocab_size),
            )
            # generator encoder last hidden states
            self.assertEqual(
                outputs.generator_enc_last_hidden_state.shape,
                (self.n_docs * decoder_input_ids.shape[0], self.max_combined_length, config.generator.hidden_size),
            )
            # doc scores
            self.assertEqual(outputs.doc_scores.shape, (input_ids.shape[0], self.n_docs))

    def check_model_custom_n_docs(
src/transformers/models/rag/configuration_rag.py:90:        bos_token_id=None,
src/transformers/models/rag/configuration_rag.py:93:        decoder_start_token_id=None,
src/transformers/models/rag/configuration_rag.py:118:            bos_token_id=bos_token_id,
src/transformers/models/rag/configuration_rag.py:121:            decoder_start_token_id=decoder_start_token_id,
src/transformers/models/rag/modeling_rag.py:1067:        # bos_token_id is None for T5
src/transformers/models/rag/modeling_rag.py:1068:        bos_token_id = self.config.bos_token_id or self.config.generator.bos_token_id
src/transformers/models/rag/modeling_rag.py:1069:        use_bos = bos_token_id is not None and target[:, 0].eq(bos_token_id).all()
src/transformers/models/rag/modeling_rag.py:1506:            generation_config.decoder_start_token_id,
src/transformers/models/rag/modeling_rag.py:1600:            start_token_id = self.config.decoder_start_token_id
src/transformers/models/rag/modeling_tf_rag.py:1127:            tf.cast(generation_config.decoder_start_token_id, tf.int32),
src/transformers/models/rag/modeling_tf_rag.py:1232:            start_token_id = self.generator.config.decoder_start_token_id
src/transformers/models/rag/modeling_tf_rag.py:1234:                "self.generator.config.decoder_start_token_id has to be defined. In Rag we commonly use Bart as"
src/transformers/models/rag/modeling_tf_rag.py:1527:        # bos_token_id is None for T5
src/transformers/models/rag/modeling_tf_rag.py:1528:        bos_token_id = self.config.bos_token_id or self.config.generator.bos_token_id
src/transformers/models/rag/modeling_tf_rag.py:1530:        equal_bos_token_id_all = tf.reduce_all(tf.equal(target[:, 0], bos_token_id))
src/transformers/models/rag/modeling_tf_rag.py:1531:        use_bos = bos_token_id is not None and equal_bos_token_id_all
409:    def create_and_check_generate_with_past_key_values(
410-        self,
411-        config,
412-        input_ids,
413-        decoder_input_ids,
414-        attention_mask,
415-        decoder_attention_mask,
416-        lm_labels,
417-    ):
418-        model = T5ForConditionalGeneration(config=config).to(torch_device).eval()
419-        torch.manual_seed(0)
420-        output_without_past_cache = model.generate(
421-            input_ids[:1], num_beams=2, max_length=5, do_sample=True, use_cache=False
422-        )
423-        torch.manual_seed(0)
424-        output_with_past_cache = model.generate(input_ids[:1], num_beams=2, max_length=5, do_sample=True)
425-        self.parent.assertTrue(torch.all(output_with_past_cache == output_without_past_cache))
426-
427-    def create_and_check_model_fp16_forward(
428-        self,
429-        config,

        self.assertTrue(y_prob > 0.001 and n_prob > 0.001)
        self.assertTrue(y_prob <= 1.0 and n_prob <= 1.0)

    def test_generate_from_inputs_embeds_with_bos_token_id_is_none(self):
        article = "Today a dragon flew over Paris."
        model = AutoModelForCausalLM.from_pretrained("hf-internal-testing/tiny-random-gpt2").to(torch_device)
        tokenizer = AutoTokenizer.from_pretrained("hf-internal-testing/tiny-random-gpt2")
        input_ids = tokenizer(article, return_tensors="pt").input_ids.to(torch_device)
        inputs_embeds = model.get_input_embeddings()(input_ids)

        model.generate(inputs_embeds=inputs_embeds, max_length=20, bos_token_id=None)

        # bos_token_id is required when no input ids nor inputs_embeds is passed
        with self.assertRaises(ValueError):
            model.generate(max_length=20, bos_token_id=None)
cat: /tmp/base_test_modeling_t5.txt: No such file or directory

~~~

#### 10. edit

~~~
{
 "path": "tests/generation/test_utils.py",
 "old": "    def test_contrastive_search_batched(self):",
 "new": "    def _get_tiny_t5(self, **kwargs):\n        config = T5Config(\n            vocab_size=50, d_model=16, d_kv=8, d_ff=16, num_layers=1, num_heads=2, dropout_rate=0.0, **kwargs\n        )\n        return T5ForConditionalGeneration(config).to(torch_device).eval()\n\n    def test_decoder_start_id_from_model_generation_config(self):\n        # `decoder_start_token_id` must be pulled from the model's generation config if the user passes a\n        # `GenerationConfig` without it\n        model = self._get_tiny_t5(decoder_start_token_id=3)\n        input_ids = torch.tensor([[4, 5, 6, 6, 7]], device=torch_device)\n\n        # example from the issue\n        outputs = model.generate(input_ids=input_ids, generation_config=GenerationConfig(do_sample=True))\n        self.assertEqual(outputs[0, 0].item(), 3)\n\n        for kwargs in ({\"do_sample\": False}, {\"num_beams\": 2}, {\"num_beams\": 2, \"do_sample\": True}):\n            with self.subTest(kwargs=kwargs):\n                outputs = model.generate(input_ids=input_ids, generation_config=GenerationConfig(**kwargs))\n                self.assertTrue((outputs[:, 0] == 3).all())\n\n        # batched inputs\n        outputs = model.generate(input_ids.repeat(2, 1), generation_config=GenerationConfig())\n        self.assertEqual(outputs[:, 0].tolist(), [3, 3])\n\n        # an explicit `None` is the same as unset\n        outputs = model.generate(input_ids, decoder_start_token_id=None)\n        self.assertEqual(outputs[0, 0].item(), 3)\n\n        # user-defined `decoder_input_ids` are still prefixed with the default start token\n        decoder_input_ids = torch.tensor([[8, 9]], device=torch_device)\n        outputs = model.generate(input_ids, decoder_input_ids=decoder_input_ids, generation_config=GenerationConfig())\n        self.assertEqual(outputs[0, :3].tolist(), [3, 8, 9])\n\n        # the model's and the user's generation configs are left untouched\n        generation_config = GenerationConfig()\n        model.generate(input_ids, generation_config=generation_config)\n        self.assertIsNone(generation_config.decoder_start_token_id)\n        self.assertEqual(model.generation_config.decoder_start_token_id, 3)\n\n    def test_decoder_start_id_priority(self):\n        # same priority as in TF: `decoder_start_token_id` (user, then model), then `bos_token_id` (user, then model)\n        model = self._get_tiny_t5()\n        input_ids = torch.tensor([[4, 5, 6, 6, 7]], device=torch_device)\n\n        for user_start, model_start, user_bos, model_bos, expected in (\n            (10, 11, 12, 13, 10),\n            (0, 11, 12, 13, 0),\n            (None, 11, 12, 13, 11),\n            (None, 0, 12, 13, 0),\n            (None, None, 12, 13, 12),\n            (None, None, None, 13, 13),\n        ):\n            with self.subTest(expected=expected, user_start=user_start, model_start=model_start):\n                model.generation_config.decoder_start_token_id = model_start\n                model.generation_config.bos_token_id = model_bos\n                generation_config = GenerationConfig(decoder_start_token_id=user_start, bos_token_id=user_bos)\n                outputs = model.generate(input_ids, generation_config=generation_config)\n                self.assertEqual(outputs[0, 0].item(), expected)\n\n        # nothing defined -> exception\n        model.generation_config.decoder_start_token_id = None\n        model.generation_config.bos_token_id = None\n        with self.assertRaises(ValueError):\n            model.generate(input_ids, generation_config=GenerationConfig())\n\n    def test_unset_eos_token_id_is_not_overwritten(self):\n        # disabling `eos_token_id` is a valid use case, it must not be pulled from the model's generation config\n        model = self._get_tiny_t5(decoder_start_token_id=3)\n        generation_config = GenerationConfig(eos_token_id=None)\n        model._prepare_special_tokens(generation_config)\n        self.assertIsNone(generation_config.eos_token_id)\n        self.assertIsNone(generation_config.bos_token_id)\n        self.assertEqual(generation_config.decoder_start_token_id.item(), 3)\n\n    def test_contrastive_search_batched(self):"
}
~~~

**Result 10**

~~~
Edited tests/generation/test_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/generation/test_utils.py",
 "old": "        BartTokenizer,\n        GPT2LMHeadModel,\n        GPT2Tokenizer,\n        ImageGPTForCausalImageModeling,\n        SpeechEncoderDecoderModel,\n    )",
 "new": "        BartTokenizer,\n        GenerationConfig,\n        GPT2LMHeadModel,\n        GPT2Tokenizer,\n        ImageGPTForCausalImageModeling,\n        SpeechEncoderDecoderModel,\n        T5Config,\n        T5ForConditionalGeneration,\n    )"
}
~~~

**Result 11**

~~~
Edited tests/generation/test_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; python -m pytest -q tests/generation/test_utils.py -k "decoder_start_id_from or decoder_start_id_priority or unset_eos" 2>&1 | grep "^E  \|FAILED\|passed\|failed" | cut -c1-200; ls /tmp/base*; sed -n 2085,2125p src/transformers/models/bark/modeling_bark.py | head -5; sed -n 1590,1610p src/transformers/models/rag/modeling_rag.py; sed -n 1500,1515p src/transformers/models/rag/modeling_rag.py; sed -n 345,365p tests/models/rag/test_modeling_rag.py
~~~

**Result 12**

~~~
exit code 0, 8.7s
E           ValueError: `decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation.
E               AssertionError: 12 != 11
E           ValueError: `decoder_start_token_id` or `bos_token_id` has to be defined for encoder-decoder generation.
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_decoder_start_id_from_model_generation_config
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_decoder_start_id_priority
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_unset_eos_token_id_is_not_overwritten
3 failed, 61 deselected, 4 warnings in 2.00s
/tmp/base_test_modeling_bart.py.txt
/tmp/base_test_modeling_encoder_decoder.py.txt
/tmp/base_test_modeling_gpt2.py.txt
/tmp/base_test_modeling_musicgen.py.txt
/tmp/base_test_modeling_rag.py.txt
/tmp/base_test_modeling_speech_to_text.py.txt
/tmp/base_test_modeling_t5.py.txt
/tmp/base_test_modeling_whisper.py.txt

    def get_output_embeddings(self):
        return self.rag.generator.get_output_embeddings()

    def set_output_embeddings(self, new_embeddings):
        return self.rag.generator.set_output_embeddings(new_embeddings)

    def shift_tokens_right(self, input_ids, start_token_id=None):
        """Shift input ids one token to the right, and pad with start_token_id"""
        if start_token_id is None:
            start_token_id = self.config.decoder_start_token_id
        shifted_input_ids = input_ids.new_zeros(input_ids.shape)
        shifted_input_ids[:, 1:] = input_ids[:, :-1].clone()
        shifted_input_ids[:, 0] = start_token_id
        return shifted_input_ids

    def get_nll(self, seq_logits, doc_scores, target, reduce_loss=False, epsilon=0.0, n_docs=None):
        n_docs = n_docs if n_docs is not None else self.config.n_docs
        # shift tokens left
        target = torch.cat(
            [target[:, 1:], target.new(target.shape[0], 1).fill_(self.config.generator.pad_token_id)], 1

        encoder = self.rag.generator.get_encoder()
        encoder_outputs = encoder(input_ids=context_input_ids, attention_mask=context_attention_mask, return_dict=True)

        input_ids = torch.full(
            (batch_size * generation_config.num_beams, 1),
            generation_config.decoder_start_token_id,
            dtype=torch.long,
            device=next(self.parameters()).device,
        )
        input_ids_seq_length = input_ids.shape[-1]
        last_hidden_state = encoder_outputs["last_hidden_state"]

        def extend_enc_output(tensor, num_beams=None):
            # split into `batch_size`, `num_beams`, `num_docs`
            tensor = tensor[None, None, :].reshape((batch_size, 1, n_docs) + tensor.shape[1:])
    def check_model_generate(
        self, config, input_ids, attention_mask, decoder_input_ids, decoder_attention_mask, **kwargs
    ):
        self.assertIsNotNone(config.question_encoder)
        self.assertIsNotNone(config.generator)

        for model_class in self.all_model_classes[1:]:
            model = model_class(config, retriever=self.get_retriever(config)).to(torch_device)
            model.eval()

            self.assertTrue(model.config.is_encoder_decoder)

            outputs = model.generate(
                input_ids=input_ids,
                num_beams=2,
                num_return_sequences=2,
                decoder_start_token_id=config.generator.eos_token_id,
            )

            self.assertIsNotNone(outputs)


~~~

**Assistant**

~~~
These fail for the reason the issue gives. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/generation/utils.py",
 "old": "        decoder_start_token_id = _tensor_or_none(generation_config.decoder_start_token_id, device=device)\n        decoder_start_token_id = decoder_start_token_id if decoder_start_token_id is not None else bos_token_id\n",
 "new": "\n        # Encoder-decoder models always need a token to start decoding. If `generation_config` doesn't define it, fall\n        # back to the model's default generation config, and then to the BOS token. The other special tokens don't have\n        # this fallback, as leaving them unset is meaningful (e.g. no `eos_token_id` -> don't stop at EOS).\n        decoder_start_token_id = generation_config.decoder_start_token_id\n        if self.config.is_encoder_decoder:\n            for default_token_id in (\n                self.generation_config.decoder_start_token_id,\n                generation_config.bos_token_id,\n                self.generation_config.bos_token_id,\n            ):\n                if decoder_start_token_id is None:\n                    decoder_start_token_id = default_token_id\n        elif decoder_start_token_id is None:\n            decoder_start_token_id = generation_config.bos_token_id\n        decoder_start_token_id = _tensor_or_none(decoder_start_token_id, device=device)\n"
}
~~~

**Result 13**

~~~
Edited src/transformers/generation/utils.py (1 replacement(s)).
~~~

**Assistant**

~~~
Decoder-only models never read this value, so that branch isn't needed. I'll simplify it to match the TF/Flax/Musicgen version.
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/generation/utils.py",
 "old": "        decoder_start_token_id = generation_config.decoder_start_token_id\n        if self.config.is_encoder_decoder:\n            for default_token_id in (\n                self.generation_config.decoder_start_token_id,\n                generation_config.bos_token_id,\n                self.generation_config.bos_token_id,\n            ):\n                if decoder_start_token_id is None:\n                    decoder_start_token_id = default_token_id\n        elif decoder_start_token_id is None:\n            decoder_start_token_id = generation_config.bos_token_id\n        decoder_start_token_id = _tensor_or_none(decoder_start_token_id, device=device)\n",
 "new": "        decoder_start_token_id = generation_config.decoder_start_token_id\n        if decoder_start_token_id is None:\n            decoder_start_token_id = self.generation_config.decoder_start_token_id\n        if decoder_start_token_id is None:\n            decoder_start_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id\n        decoder_start_token_id = _tensor_or_none(decoder_start_token_id, device=device)\n"
}
~~~

**Result 14**

~~~
Edited src/transformers/generation/utils.py (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/generation/test_utils.py -k \"decoder_start_id_from or decoder_start_id_priority or unset_eos\" 2>&1 | grep \"^E  \\|FAILED\\|passed\\|failed\" | cut -c1-200\nruff check src/transformers/generation/utils.py tests/generation/test_utils.py; ruff format --check src/transformers/generation/utils.py tests/generation/test_utils.py\nfor n in t5 bart rag whisper gpt2 musicgen encoder_decoder speech_to_text; do f=test_modeling_$n.py; python -m pytest -q --maxfail=1000 -n 8 tests/models/$n/$f 2>&1 | grep \"^FAILED\\|^ERROR\\|passed\" | cut -c1-170 > /tmp/new_$f.txt; echo $n; tail -1 /tmp/new_$f.txt; diff <(grep \"^FAILED\\|^ERROR\" /tmp/base_$f.txt | cut -d' ' -f2 | sort) <(grep \"^FAILED\\|^ERROR\" /tmp/new_$f.txt | cut -d' ' -f2| sort); done; git diff src",
 "timeout_s": 1800
}
~~~

**Result 15**

~~~
exit code 0, 686.1s
3 passed, 61 deselected, 5 warnings in 2.03s
2 files left unchanged
t5
7 failed, 141 passed, 141 skipped, 35 warnings in 60.74s (0:01:00)
bart
10 failed, 165 passed, 113 skipped, 42 warnings in 58.63s
rag
14 passed, 9 skipped, 61 warnings in 67.71s (0:01:07)
whisper
2 failed, 249 passed, 184 skipped, 40 warnings in 107.04s (0:01:47)
gpt2
6 failed, 88 passed, 74 skipped, 39 warnings in 81.56s (0:01:21)
musicgen
1 failed, 156 passed, 144 skipped, 109 warnings in 96.99s (0:01:36)
encoder_decoder
80 passed, 10 skipped, 56 warnings in 73.83s (0:01:13)
speech_to_text
2 failed, 74 passed, 75 skipped, 38 warnings in 51.67s
diff --git a/src/transformers/generation/utils.py b/src/transformers/generation/utils.py
index 4b71fe951..68d4b1532 100644
--- a/src/transformers/generation/utils.py
+++ b/src/transformers/generation/utils.py
@@ -1381,8 +1381,16 @@ class GenerationMixin:
         bos_token_id = _tensor_or_none(generation_config.bos_token_id, device=device)
         eos_token_id = _tensor_or_none(generation_config.eos_token_id, device=device)
         pad_token_id = _tensor_or_none(generation_config.pad_token_id, device=device)
-        decoder_start_token_id = _tensor_or_none(generation_config.decoder_start_token_id, device=device)
-        decoder_start_token_id = decoder_start_token_id if decoder_start_token_id is not None else bos_token_id
+
+        # Encoder-decoder models always need a token to start decoding. If `generation_config` doesn't define it, fall
+        # back to the model's default generation config, and then to the BOS token. The other special tokens don't have
+        # this fallback, as leaving them unset is meaningful (e.g. no `eos_token_id` -> don't stop at EOS).
+        decoder_start_token_id = generation_config.decoder_start_token_id
+        if decoder_start_token_id is None:
+            decoder_start_token_id = self.generation_config.decoder_start_token_id
+        if decoder_start_token_id is None:
+            decoder_start_token_id = bos_token_id if bos_token_id is not None else self.generation_config.bos_token_id
+        decoder_start_token_id = _tensor_or_none(decoder_start_token_id, device=device)

         # We can have more than one eos token. Always treat it as a 1D tensor (when it exists).
         if eos_token_id is not None and eos_token_id.ndim == 0:

~~~

**Assistant**

~~~
`generate()` on T5 and other encoder-decoder models works again when you pass a `GenerationConfig` without `decoder_start_token_id` or `bos_token_id`.

**Cause:** #30624 removed the PyTorch helper that filled in a missing decoder start token from the model's own generation config. After that, only the config you passed in was checked, so the issue's example raised the `ValueError`. TensorFlow, Flax and Musicgen still have that fallback.

**Fix:** in `_prepare_special_tokens` (`src/transformers/generation/utils.py`), the start token is again looked up in the pre-4.41 order:
1. `decoder_start_token_id` from your config
2. `decoder_start_token_id` from the model's config
3. `bos_token_id` from your config
4. `bos_token_id` from the model's config

If none of these is set, the same `ValueError` is raised. RAG token generation calls the same method, so it gets the fix too.

**Unchanged on purpose:** `eos_token_id`, `pad_token_id` and `bos_token_id` are not filled in from the model's config. They weren't before 4.41 either, and existing tests rely on passing `None` to turn them off (for example, to keep generating past the end token).

**Tests:** I added three tests to `tests/generation/test_utils.py`, which failed before the fix and pass now:
- **Issue example:** the call from the issue plus greedy, beam and batched variants. It runs on CPU with a tiny, randomly initialised T5, because there is no network here to download `google/t5-efficient-tiny`.
- **Lookup order:** each step of the order above, including a token id of `0` and the error case.
- **Unset end token:** `eos_token_id` stays unset when you don't provide it.

I also ran the model test files for T5, BART, RAG, Whisper, GPT-2, Musicgen, encoder-decoder and Speech2Text. The only failures are the ones that already occurred before the change. I didn't run the rest of `tests/generation/test_utils.py`.
~~~

Session completed.
