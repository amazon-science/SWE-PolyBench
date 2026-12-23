# huggingface__transformers-23141

Local evaluation result: resolved.

Submitted patch SHA-256: `b1d6bb04e90fc788378a021719f7dffd7729ee4212afe2c11274b53df94a90d6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; grep -rn "TO_LANGUAGE_CODE\|generation_config.language\|\.lang_to_id" src tests --include=*.py; grep -n "language" src/transformers/models/whisper/*.py | grep -v '^[^:]*:[0-9]*: *"'
~~~

#### 2. bash

~~~
cd /testbed; grep -n "language\|def test_\|^class\|^from\|^import" tests/models/whisper/test_modeling_whisper.py; grep -n "language" tests/models/whisper/test_modeling_{tf,flax}_whisper.py tests/models/whisper/test_{tok,proc}*.py; git log --oneline -8 -- src/transformers/models/whisper/modeling_whisper.py
~~~

**Result 1**

~~~
exit code 0, 2.5s
78b7debf5 GPTNeoForQuestionAnswering (#23057)
b6933d76d Tidy Pytorch GLUE benchmark example (#23134)
b0a78091a Remove redundant print statements (#23133)
src/transformers/models/whisper/modeling_whisper.py:39:from .tokenization_whisper import TASK_IDS, TO_LANGUAGE_CODE
src/transformers/models/whisper/modeling_whisper.py:1521:                find all the possible language tokens in the `model.generation_config.lang_to_id` dictionary.
src/transformers/models/whisper/modeling_whisper.py:1565:            generation_config.language = language
src/transformers/models/whisper/modeling_whisper.py:1572:                if generation_config.language in generation_config.lang_to_id.keys():
src/transformers/models/whisper/modeling_whisper.py:1573:                    language_token = generation_config.language
src/transformers/models/whisper/modeling_whisper.py:1574:                elif generation_config.language in TO_LANGUAGE_CODE.keys():
src/transformers/models/whisper/modeling_whisper.py:1575:                    language_token = f"<|{TO_LANGUAGE_CODE[generation_config.language]}|>"
src/transformers/models/whisper/modeling_whisper.py:1579:                        f" {list(TO_LANGUAGE_CODE.keys()) if generation_config.language in TO_LANGUAGE_CODE.keys() else list(TO_LANGUAGE_CODE.values())}."
src/transformers/models/whisper/modeling_whisper.py:1581:                forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))
src/transformers/models/whisper/modeling_flax_whisper.py:1404:            generation_config.language = language
src/transformers/models/whisper/modeling_flax_whisper.py:1415:                forced_decoder_ids.append((1, generation_config.lang_to_id[generation_config.language]))
src/transformers/models/whisper/tokenization_whisper_fast.py:27:from .tokenization_whisper import LANGUAGES, TASK_IDS, TO_LANGUAGE_CODE, WhisperTokenizer, _decode_asr
src/transformers/models/whisper/tokenization_whisper_fast.py:397:            if self.language in TO_LANGUAGE_CODE:
src/transformers/models/whisper/tokenization_whisper_fast.py:398:                language_id = TO_LANGUAGE_CODE[self.language]
src/transformers/models/whisper/tokenization_whisper_fast.py:399:            elif self.language in TO_LANGUAGE_CODE.values():
src/transformers/models/whisper/tokenization_whisper_fast.py:405:                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
src/transformers/models/whisper/tokenization_whisper.py:196:TO_LANGUAGE_CODE = {
src/transformers/models/whisper/tokenization_whisper.py:400:            if self.language in TO_LANGUAGE_CODE:
src/transformers/models/whisper/tokenization_whisper.py:401:                language_id = TO_LANGUAGE_CODE[self.language]
src/transformers/models/whisper/tokenization_whisper.py:402:            elif self.language in TO_LANGUAGE_CODE.values():
src/transformers/models/whisper/tokenization_whisper.py:408:                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
src/transformers/models/whisper/__init__.py:12:# See the License for the specific language governing permissions and
src/transformers/models/whisper/configuration_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/convert_openai_to_hf.py:12:# See the License for the specific language governing permissions and
src/transformers/models/whisper/english_normalizer.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/feature_extraction_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/modeling_flax_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/modeling_flax_whisper.py:1241:@add_start_docstrings("The Whisper Model with a language modeling head.", WHISPER_START_DOCSTRING)
src/transformers/models/whisper/modeling_flax_whisper.py:1387:        language=None,
src/transformers/models/whisper/modeling_flax_whisper.py:1403:        if language is not None:
src/transformers/models/whisper/modeling_flax_whisper.py:1404:            generation_config.language = language
src/transformers/models/whisper/modeling_flax_whisper.py:1414:            if hasattr(generation_config, "language"):
src/transformers/models/whisper/modeling_flax_whisper.py:1415:                forced_decoder_ids.append((1, generation_config.lang_to_id[generation_config.language]))
src/transformers/models/whisper/modeling_tf_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/modeling_tf_whisper.py:1265:            Labels for computing the language modeling loss. Indices should either be in `[0, ..., config.vocab_size]`
src/transformers/models/whisper/modeling_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/modeling_whisper.py:1379:            Labels for computing the language modeling loss. Indices should either be in `[0, ..., config.vocab_size]`
src/transformers/models/whisper/modeling_whisper.py:1465:        language=None,
src/transformers/models/whisper/modeling_whisper.py:1471:        Generates sequences of token ids for models with a language modeling head.
src/transformers/models/whisper/modeling_whisper.py:1519:            language (`bool`, *optional*):
src/transformers/models/whisper/modeling_whisper.py:1521:                find all the possible language tokens in the `model.generation_config.lang_to_id` dictionary.
src/transformers/models/whisper/modeling_whisper.py:1564:        if language is not None:
src/transformers/models/whisper/modeling_whisper.py:1565:            generation_config.language = language
src/transformers/models/whisper/modeling_whisper.py:1570:        if task is not None or language is not None:
src/transformers/models/whisper/modeling_
...[412 characters omitted]...
 generation_config.language in TO_LANGUAGE_CODE.keys():
src/transformers/models/whisper/modeling_whisper.py:1575:                    language_token = f"<|{TO_LANGUAGE_CODE[generation_config.language]}|>"
src/transformers/models/whisper/modeling_whisper.py:1578:                        f"Unsupported language: {self.language}. Language should be one of:"
src/transformers/models/whisper/modeling_whisper.py:1579:                        f" {list(TO_LANGUAGE_CODE.keys()) if generation_config.language in TO_LANGUAGE_CODE.keys() else list(TO_LANGUAGE_CODE.values())}."
src/transformers/models/whisper/modeling_whisper.py:1581:                forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))
src/transformers/models/whisper/modeling_whisper.py:1583:                forced_decoder_ids.append((1, None))  # automatically detect the language
src/transformers/models/whisper/processing_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/processing_whisper.py:44:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
src/transformers/models/whisper/processing_whisper.py:45:        return self.tokenizer.get_decoder_prompt_ids(task=task, language=language, no_timestamps=no_timestamps)
src/transformers/models/whisper/tokenization_whisper.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/tokenization_whisper.py:195:# language code lookup by name, with a few language aliases
src/transformers/models/whisper/tokenization_whisper.py:197:    **{language: code for code, language in LANGUAGES.items()},
src/transformers/models/whisper/tokenization_whisper.py:241:        language (`str`, *optional*):
src/transformers/models/whisper/tokenization_whisper.py:242:            The language of the transcription text. The corresponding language id token is appended to the start of the
src/transformers/models/whisper/tokenization_whisper.py:268:        language=None,
src/transformers/models/whisper/tokenization_whisper.py:309:        self.language = language
src/transformers/models/whisper/tokenization_whisper.py:365:    def set_prefix_tokens(self, language: str = None, task: str = None, predict_timestamps: bool = None):
src/transformers/models/whisper/tokenization_whisper.py:372:        >>> tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="spanish")
src/transformers/models/whisper/tokenization_whisper.py:374:        >>> tokenizer.set_prefix_tokens(language="french")
src/transformers/models/whisper/tokenization_whisper.py:378:            language (`str`, *optional*, defaults to `None`):
src/transformers/models/whisper/tokenization_whisper.py:379:                The language of the transcription text.
src/transformers/models/whisper/tokenization_whisper.py:385:        self.language = language if language is not None else self.language
src/transformers/models/whisper/tokenization_whisper.py:398:        if self.language is not None:
src/transformers/models/whisper/tokenization_whisper.py:399:            self.language = self.language.lower()
src/transformers/models/whisper/tokenization_whisper.py:400:            if self.language in TO_LANGUAGE_CODE:
src/transformers/models/whisper/tokenization_whisper.py:401:                language_id = TO_LANGUAGE_CODE[self.language]
src/transformers/models/whisper/tokenization_whisper.py:402:            elif self.language in TO_LANGUAGE_CODE.values():
src/transformers/models/whisper/tokenization_whisper.py:403:                language_id = self.language
src/transformers/models/whisper/tokenization_whisper.py:405:                is_language_code = len(self.language) == 2
src/transformers/models/whisper/tokenization_whisper.py:407:                    f"Unsupported language: {self.language}. Language should be one of:"
src/transformers/models/whisper/tokenization_whisper.py:408:                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
src/transformers/models/whisper/tokenization_whisper.py:416:        if self.language is not None:
src/transformers/models/whisper/tokenization_whisper.py:417:            bos_sequence.append(bos_token_id + 1 + langs.index(language_id))
src/transformers/models/whisper/tokenization_whisper.py:698:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
src/transformers/models/whisper/tokenization_whisper.py:699:        self.set_prefix_tokens(task=task, language=language, predict_timestamps=not no_timestamps)
src/transformers/models/whisper/tokenization_whisper.py:708:    def _decode_asr(self, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/whisper/tokenization_whisper.py:713:            return_language=return_language,
src/transformers/models/whisper/tokenization_whisper.py:718:def _decode_asr(tokenizer, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/whisper/tokenization_whisper.py:728:    #   - language token
src/transformers/models/whisper/tokenization_whisper.py:736:    last_language = None
src/transformers/models/whisper/tokenization_whisper.py:739:        return {"language": last_language, "timestamp": [None, None], "text": ""}
src/transformers/models/whisper/tokenization_whisper.py:797:                # Either language code or other
src/transformers/models/whisper/tokenization_whisper.py:801:                language = LANGUAGES.get(text, None)
src/transformers/models/whisper/tokenization_whisper.py:802:                if language is not None:
src/transformers/models/whisper/tokenization_whisper.py:803:                    # 1/ Indeed some language
src/transformers/models/whisper/tokenization_whisper.py:804:                    # TODO Handle when language is different from the previous
src/transformers/models/whisper/tokenization_whisper.py:806:                    if last_language and language != last_language and not return_timestamps:
src/transformers/models/whisper/tokenization_whisper.py:817:                    chunk["language"] = language
src/transformers/models/whisper/tokenization_whisper.py:818:                    last_language = language
src/transformers/models/whisper/tokenization_whisper.py:893:    if return_timestamps or return_language:
src/transformers/models/whisper/tokenization_whisper.py:899:            if not return_language:
src/transformers/models/whisper/tokenization_whisper.py:900:                chunk.pop("language")
src/transformers/models/whisper/tokenization_whisper_fast.py:13:# See the License for the specific language governing permissions and
src/transformers/models/whisper/tokenization_whisper_fast.py:117:        language (`str`, *optional*):
src/transformers/models/whisper/tokenization_whisper_fast.py:118:            The language of the transcription text. The corresponding language id token is appended to the start of the
src/transformers/models/whisper/tokenization_whisper_fast.py:144:        language=None,
src/transformers/models/whisper/tokenization_whisper_fast.py:176:        self.language = language
src/transformers/models/whisper/tokenization_whisper_fast.py:347:    def set_prefix_tokens(self, language: str = None, task: str = None, predict_timestamps: bool = None):
src/transformers/models/whisper/tokenization_whisper_fast.py:354:        >>> tokenizer = WhisperTokenizerFast.from_pretrained("openai/whisper-tiny", language="spanish")
src/transformers/models/whisper/tokenization_whisper_fast.py:356:        >>> tokenizer.set_prefix_tokens(language="french")
src/transformers/models/whisper/tokenization_whisper_fast.py:360:            language (`str`, *optional*, defaults to `None`):
src/transformers/models/whisper/tokenization_whisper_fast.py:361:                The language of the transcription text.
src/transformers/models/whisper/tokenization_whisper_fast.py:367:        self.language = language if language is not None else self.language
src/transformers/models/whisper/tokenization_whisper_fast.py:395:        if self.language is not None:
src/transformers/models/whisper/tokenization_whisper_fast.py:396:            self.language = self.language.lower()
src/transformers/models/whisper/tokenization_whisper_fast.py:397:            if self.language in TO_LANGUAGE_CODE:
src/transformers/models/whisper/tokenization_whisper_fast.py:398:                language_id = TO_LANGUAGE_CODE[self.language]
src/transformers/models/whisper/tokenization_whisper_fast.py:399:            elif self.language in TO_LANGUAGE_CODE.values():
src/transformers/models/whisper/tokenization_whisper_fast.py:400:                language_id = self.language
src/transformers/models/whisper/tokenization_whisper_fast.py:402:                is_language_code = len(self.language) == 2
src/transformers/models/whisper/tokenization_whisper_fast.py:404:                    f"Unsupported language: {self.language}. Language should be one of:"
src/transformers/models/whisper/tokenization_whisper_fast.py:405:                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
src/transformers/models/whisper/tokenization_whisper_fast.py:413:        if self.language is not None:
src/transformers/models/whisper/tokenization_whisper_fast.py:414:            bos_sequence.append(bos_token_id + 1 + langs.index(language_id))
src/transformers/models/whisper/tokenization_whisper_fast.py:470:    def get_decoder_prompt_ids(self, task=None, language=None, no_timestamps=True):
src/transformers/models/whisper/tokenization_whisper_fast.py:471:        self.set_prefix_tokens(task=task, language=language, predict_timestamps=not no_timestamps)
src/transformers/models/whisper/tokenization_whisper_fast.py:480:    def _decode_asr(self, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/whisper/tokenization_whisper_fast.py:485:            return_language=return_language,

~~~

**Result 2**

~~~
exit code 0, 1.0s
13:# See the License for the specific language governing permissions and
17:import copy
18:import inspect
19:import os
20:import tempfile
21:import unittest
23:import numpy as np
25:import transformers
26:from transformers import WhisperConfig
27:from transformers.testing_utils import is_pt_flax_cross_test, require_torch, require_torchaudio, slow, torch_device
28:from transformers.utils import cached_property, is_flax_available, is_torch_available
29:from transformers.utils.import_utils import is_datasets_available
31:from ...generation.test_utils import GenerationTesterMixin
32:from ...test_configuration_common import ConfigTester
33:from ...test_modeling_common import ModelTesterMixin, _config_zero_init, floats_tensor, ids_tensor
34:from ...test_pipeline_mixin import PipelineTesterMixin
93:class WhisperModelTester:
276:class WhisperModelTest(ModelTesterMixin, GenerationTesterMixin, PipelineTesterMixin, unittest.TestCase):
317:    def test_config(self):
320:    def test_save_load_strict(self):
330:    def test_model_forward(self):
334:    def test_model_forward_with_frozen_encoder(self):
338:    def test_requires_grad_with_frozen_encoder(self):
354:    def test_decoder_model_past_with_large_inputs(self):
358:    def test_encoder_decoder_model_standalone(self):
377:    def test_inputs_embeds(self):
397:    def test_training(self):
400:    def test_training_gradient_checkpointing(self):
403:    def test_generate_with_head_masking(self):
406:    def test_generate_fp16(self):
417:    def test_forward_signature(self):
439:    def test_hidden_states_output(self):
492:    def test_attention_outputs(self):
587:    def test_resize_tokens_embeddings(self):
635:    def test_resize_embeddings_untied(self):
684:    def test_generate_without_input_ids(self):
813:    def test_equivalence_pt_to_flax(self):
886:    def test_equivalence_flax_to_pt(self):
965:    def test_mask_feature_prob(self):
979:    def test_mask_time_prob(self):
996:class WhisperModelIntegrationTests(unittest.TestCase):
1009:    def test_tiny_logits_librispeech(self):
1055:    def test_small_en_logits_librispeech(self):
1090:    def test_large_logits_librispeech(self):
1130:    def test_tiny_en_generation(self):
1153:    def test_tiny_generation(self):
1175:    def test_large_generation(self):
1188:            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
1196:    def test_large_generation_multilingual(self):
1211:            input_features, do_sample=False, max_length=20, language="<|ja|>", task="transcribe"
1219:            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
1227:            input_features, do_sample=False, max_length=20, language="<|ja|>", task="translate"
1235:    def test_large_batched_generation(self):
1270:    def test_tiny_en_batched_generation(self):
1309:    def test_tiny_timestamp_generation(self):
1375:    def test_tiny_specaugment_librispeech(self):
1417:class WhisperEncoderModelTester:
1531:class WhisperEncoderModelTest(ModelTesterMixin, GenerationTesterMixin, unittest.TestCase):
1545:    def test_config(self):
1548:    def test_forward_signature(self):
1561:    def test_cpu_offload(self):
1565:    def test_disk_offload(self):
1569:    def test_model_parallelism(self):
1573:    def test_inputs_embeds(self):
1577:    def test_encoder_outputs(self):
1602:    def test_model_common_attributes(self):
1613:    def test_resize_tokens_embeddings(self):
tests/models/whisper/test_modeling_tf_whisper.py:13:# See the License for the specific language governing permissions and
tests/models/whisper/test_modeling_tf_whisper.py:580:            # check bad words tokens language generation
tests/models/whisper/test_modeling_tf_whisper.py:621:            # check bad words tokens language generation
tests/models/whisper/test_modeling_tf_whisper.py:701:            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
tests/models/whisper/test_modeling_tf_whisper.py:730:            input_features, do_sample=False, max_length=20, language="<|ja|>", task="transcribe"
tests/models/whisper/test_modeling_tf_whisper.py:738:            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
tests/models/whisper/test_modeling_tf_whisper.py:746:            input_features, do_sample=False, max_length=20, language="<|ja|>", task="translate"
tests/models/whisper/test_modeling_flax_whisper.py:13:# See the License for the specific language governing permissions and
tests/models/whisper/test_modeling_flax_whisper.py:535:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:552:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:559:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:570:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="translate")
tests/models/whisper/test_tokenization_whisper.py:12:# See the License for the specific language governing permissions and
tests/models/whisper/test_tokenization_whisper.py:208:        multilingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="korean")
tests/models/whisper/test_tokenization_whisper.py:236:            "openai/whisper-tiny", language="english", task="transcribe"
tests/models/whisper/test_tokenization_whisper.py:267:    def test_tokenizer_decode_ignores_language_codes(self):
tests/models/whisper/test_tokenization_whisper.py:277:            "openai/whisper-tiny", language="spanish", task="translate"
tests/models/whisper/test_tokenization_whisper.py:295:            "openai/whisper-tiny", language="spanish", task="translate"
tests/models/whisper/test_tokenization_whisper.py:298:        # change the language prefix token from Spanish to English
tests/models/whisper/test_tokenization_whisper.py:299:        multilingual_tokenizer.set_prefix_tokens(language="english")
tests/models/whisper/test_tokenization_whisper.py:316:        multilingual_tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="spanish")
tests/models/whisper/test_processor_whisper.py:12:# See the License for the specific language governing permissions and
fb3aa06cb Move labels to the same device as logits for Whisper (#22779)
48fbd8fa2 fix `_no_split_modules` for Whisper model (#22486)
ae5fc2db8 [performance] ensure `causal_mask` is created directly on device (#22378)
2beabd24f [🛠️] Fix-whisper-breaking-changes  (#21965)
d979cf6ef [`Whiper`] add `get_input_embeddings` to `WhisperForAudioClassification` (#22133)
b90fbc7e0 [Whisper] Remove embed_tokens from encoder docstring (#21996)
998395061 fixes the gradient checkpointing of whisper (#22019)
7c3931813 [Whisper] Add model for audio classification (#21754)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1455,1660p src/transformers/models/whisper/modeling_whisper.py; echo =====FLAX; sed -n 1375,1450p src/transformers/models/whisper/modeling_flax_whisper.py; echo ===TF; sed -n 1210,1240p src/transformers/models/whisper/modeling_tf_whisper.py; sed -n 1325,1420p src/transformers/models/whisper/modeling_tf_whisper.py; grep -n "def \|^from\|^import" src/transformers/models/whisper/modeling_tf_whisper.py | tail -30
~~~

**Result 3**

~~~
exit code 0, 1.1s
    def generate(
        self,
        inputs: Optional[torch.Tensor] = None,
        generation_config=None,
        logits_processor=None,
        stopping_criteria=None,
        prefix_allowed_tokens_fn=None,
        synced_gpus=False,
        return_timestamps=None,
        task=None,
        language=None,
        is_multilingual=None,
        **kwargs,
    ):
        """

        Generates sequences of token ids for models with a language modeling head.

        <Tip warning={true}>

        Most generation-controlling parameters are set in `generation_config` which, if not passed, will be set to the
        model's default generation configuration. You can override any `generation_config` by passing the corresponding
        parameters to generate(), e.g. `.generate(inputs, num_beams=4, do_sample=True)`.

        For an overview of generation strategies and code examples, check out the [following
        guide](./generation_strategies).

        </Tip>

        Parameters:
            inputs (`torch.Tensor` of varying shape depending on the modality, *optional*):
                The sequence used as a prompt for the generation or as model inputs to the encoder. If `None` the
                method initializes it with `bos_token_id` and a batch size of 1. For decoder-only models `inputs`
                should of in the format of `input_ids`. For encoder-decoder models *inputs* can represent any of
                `input_ids`, `input_values`, `input_features`, or `pixel_values`.
            generation_config (`~generation.GenerationConfig`, *optional*):
                The generation configuration to be used as base parametrization for the generation call. `**kwargs`
                passed to generate matching the attributes of `generation_config` will override them. If
                `generation_config` is not provided, the default will be used, which had the following loading
                priority: 1) from the `generation_config.json` model file, if it exists; 2) from the model
                configuration. Please note that unspecified parameters will inherit [`~generation.GenerationConfig`]'s
                default values, whose documentation should be checked to parameterize generation.
            logits_processor (`LogitsProcessorList`, *optional*):
                Custom logits processors that complement the default logits processors built from arguments and
                generation config. If a logit processor is passed that is already created with the arguments or a
                generation config an error is thrown. This feature is intended for advanced users.
            stopping_criteria (`StoppingCriteriaList`, *optional*):
                Custom stopping criteria that complement the default stopping criteria built from arguments and a
                generation config. If a stopping criteria is passed that is already created with the arguments or a
                generation config an error is thrown. This feature is intended for advanced users.
            prefix_allowed_tokens_fn (`Callable[[int, torch.Tensor], List[int]]`, *optional*):
                If provided, this function constraints the beam search to allowed tokens only at each step. If not
                provided no constraint is applied. This function takes 2 arguments: the batch ID `batch_id` and
                `input_ids`. It has to return a list with the allowed tokens for the next generation step conditioned
                on the batch ID `batch_id` and the previously generated tokens `inputs_ids`. This argument is useful
                for constrained generation conditioned on the prefix, as described in [Autoregressive Entity
                Retrieval](https://arxiv.org/abs/2010.00904).
            synced_gpus (`bool`, *optional*, defaults to `False`):
                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
            return_timestamps (`bool`, *optional*):
                Whether to return the timestamps with the text. This enables the `WhisperTimestampsLogitsProcessor`.
            task (`bool`, *optional*):
                Task to use for generation, either "translate" or "transcribe". The `model.config.forced_decoder_ids`
                will be updated accordingly.
            language (`bool`, *optional*):
                Language token to use for generation, can be either in the form of `<|en|>`, `en` or `english`. You can
                find all the possible language tokens in the `model.generation_config.lang_to_id` dictionary.
            is_multilingual (`bool`, *optional*):
                Whether or not the model is multilingual.
            kwargs:
                Ad hoc parametrization of `generate_config` and/or additional model-specific kwargs that will be
                forwarded to the `forward` function of the model. If the model is an encoder-decoder model, encoder
                specific kwargs should not be prefixed and decoder specific kwargs should be prefixed with *decoder_*.

        Return:
            [`~utils.ModelOutput`] or `torch.LongTensor`: A [`~utils.ModelOutput`] (if `return_dict_in_generate=True`
            or when `config.return_dict_in_generate=True`) or a `torch.FloatTensor`.

                If the model is *not* an encoder-decoder model (`model.config.is_encoder_decoder=False`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.GreedySearchDecoderOnlyOutput`],
                    - [`~generation.SampleDecoderOnlyOutput`],
                    - [`~generation.BeamSearchDecoderOnlyOutput`],
                    - [`~generation.BeamSampleDecoderOnlyOutput`]

                If the model is an encoder-decoder model (`model.config.is_encoder_decoder=True`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.GreedySearchEncoderDecoderOutput`],
                    - [`~generation.SampleEncoderDecoderOutp
...[3142 characters omitted]...
= self.config.forced_decoder_ids
        elif (
            hasattr(self.generation_config, "forced_decoder_ids")
            and self.generation_config.forced_decoder_ids is not None
        ):
            forced_decoder_ids = self.generation_config.forced_decoder_ids

        if generation_config.return_timestamps:
            logits_processor = [WhisperTimeStampLogitsProcessor(generation_config)]

        if len(forced_decoder_ids) > 0:
            generation_config.forced_decoder_ids = forced_decoder_ids

        return super().generate(
            inputs,
            generation_config,
            logits_processor,
            stopping_criteria,
            prefix_allowed_tokens_fn,
            synced_gpus,
            **kwargs,
        )

    def prepare_inputs_for_generation(
        self,
        decoder_input_ids,
        past_key_values=None,
        use_cache=None,
        encoder_outputs=None,
        attention_mask=None,
        **kwargs,
    ):
        # cut decoder_input_ids if past is used
        if past_key_values is not None:
            decoder_input_ids = decoder_input_ids[:, -1:]

        return {
            "encoder_outputs": encoder_outputs,
            "past_key_values": past_key_values,
            "decoder_input_ids": decoder_input_ids,
            "use_cache": use_cache,
            "decoder_attention_mask": None,
        }

    #
    @staticmethod
    def _reorder_cache(past_key_values, beam_idx):
        reordered_past = ()
        for layer_past in past_key_values:
            reordered_past += (tuple(past_state.index_select(0, beam_idx) for past_state in layer_past),)
        return reordered_past


@add_start_docstrings(
    """
    Whisper Encoder Model with a sequence classification head on top (a linear layer over the pooled output) for tasks
    like SUPERB Keyword Spotting.
    """,
    WHISPER_ENCODER_INPUTS_DOCSTRING,
)
class WhisperForAudioClassification(WhisperPreTrainedModel):
=====FLAX
        elif past_key_values is not None and not return_dict:
            outputs = outputs[:1] + (unfreeze(past["cache"]),) + outputs[1:]

        return outputs

    def generate(
        self,
        input_features,
        generation_config=None,
        logits_processor=None,
        return_timestamps=None,
        task=None,
        language=None,
        is_multilingual=None,
        **kwargs,
    ):
        if generation_config is None:
            generation_config = self.generation_config

        if return_timestamps is not None:
            generation_config.return_timestamps = return_timestamps

        if task is not None:
            generation_config.task = task

        if is_multilingual is not None:
            generation_config.is_multilingual = is_multilingual

        if language is not None:
            generation_config.language = language

        if kwargs is not None and "decoder_input_ids" in kwargs:
            decoder_input_length = len(kwargs["decoder_input_ids"])
        else:
            decoder_input_length = 1

        forced_decoder_ids = []

        if hasattr(generation_config, "is_multilingual") and generation_config.is_multilingual:
            if hasattr(generation_config, "language"):
                forced_decoder_ids.append((1, generation_config.lang_to_id[generation_config.language]))
            else:
                forced_decoder_ids.append((1, None))

            if hasattr(generation_config, "task"):
                forced_decoder_ids.append((2, generation_config.task_to_id[generation_config.task]))
            else:
                forced_decoder_ids.append((2, generation_config.task_to_id["transcribe"]))

        if (
            hasattr(generation_config, "return_timestamps") and generation_config.return_timestamps
        ) or return_timestamps:
            logits_processor = [
                FlaxWhisperTimeStampLogitsProcessor(generation_config, self.config, decoder_input_length)
            ]
        else:
            if forced_decoder_ids and forced_decoder_ids[-1][0] != generation_config.no_timestamps_token_id:
                idx = forced_decoder_ids[-1][0] + 1 if forced_decoder_ids else 1
                forced_decoder_ids.append((idx, generation_config.no_timestamps_token_id))

        if len(forced_decoder_ids) > 0:
            generation_config.forced_decoder_ids = forced_decoder_ids

        return super().generate(
            input_features,
            generation_config,
            logits_processor=logits_processor,
            **kwargs,
        )

    def prepare_inputs_for_generation(
        self,
        decoder_input_ids,
        max_length,
        attention_mask: Optional[jnp.DeviceArray] = None,
        decoder_attention_mask: Optional[jnp.DeviceArray] = None,
===TF
class TFWhisperForConditionalGeneration(TFWhisperPreTrainedModel, TFCausalLanguageModelingLoss):
    base_model_prefix = "model"
    _keys_to_ignore_on_load_missing = [
        r"encoder.version",
        r"decoder.version",
        r"proj_out.weight",
    ]
    _keys_to_ignore_on_save = [
        r"proj_out.weight",
    ]

    def __init__(self, config: WhisperConfig, **kwargs):
        super().__init__(config, **kwargs)
        self.model = TFWhisperMainLayer(config, name="model")

    def get_encoder(self):
        return self.model.get_encoder()

    def get_decoder(self):
        return self.model.get_decoder()

    def get_output_embeddings(self):
        return self.get_input_embeddings()

    def set_output_embeddings(self, value):
        self.set_input_embeddings(value)

    def resize_token_embeddings(self, new_num_tokens: int) -> tf.keras.layers.Embedding:
        new_embeddings = super().resize_token_embeddings(new_num_tokens)
        return new_embeddings

            return ((loss,) + output) if loss is not None else output

        return TFSeq2SeqLMOutput(
            loss=loss,
            logits=lm_logits,
            past_key_values=outputs.past_key_values,
            decoder_hidden_states=outputs.decoder_hidden_states,
            decoder_attentions=outputs.decoder_attentions,
            cross_attentions=outputs.cross_attentions,
            encoder_last_hidden_state=outputs.encoder_last_hidden_state,
            encoder_hidden_states=outputs.encoder_hidden_states,
            encoder_attentions=outputs.encoder_attentions,
        )

    def serving_output(self, output):
        pkv = tf.tuple(output.past_key_values)[1] if self.config.use_cache else None
        dec_hs = tf.convert_to_tensor(output.decoder_hidden_states) if self.config.output_hidden_states else None
        dec_attns = tf.convert_to_tensor(output.decoder_attentions) if self.config.output_attentions else None
        cross_attns = tf.convert_to_tensor(output.cross_attentions) if self.config.output_attentions else None
        enc_hs = tf.convert_to_tensor(output.encoder_hidden_states) if self.config.output_hidden_states else None
        enc_attns = tf.convert_to_tensor(output.encoder_attentions) if self.config.output_attentions else None

        return TFSeq2SeqLMOutput(
            logits=output.logits,
            past_key_values=pkv,
            decoder_hidden_states=dec_hs,
            decoder_attentions=dec_attns,
            cross_attentions=cross_attns,
            encoder_last_hidden_state=output.encoder_last_hidden_state,
            encoder_hidden_states=enc_hs,
            encoder_attentions=enc_attns,
        )

    def prepare_inputs_for_generation(
        self,
        decoder_input_ids,
        past_key_values=None,
        use_cache=None,
        encoder_outputs=None,
        attention_mask=None,
        decoder_attention_mask=None,
        **kwargs,
    ):
        # cut decoder_input_ids if past is used
        if past_key_values is not None:
            decoder_input_ids = decoder_input_ids[:, -1:]

        if decoder_attention_mask is not None:  # xla
            decoder_position_ids = tf.math.cumsum(decoder_attention_mask, axis=-1, exclusive=True)[:, -1:]
        elif past_key_values is not None:  # no xla + past
            decoder_position_ids = past_key_values[0][0].shape[2]
        else:  # no xla + no past
            decoder_position_ids = tf.range(decoder_input_ids.shape[1])
        decoder_position_ids = tf.broadcast_to(decoder_position_ids, decoder_input_ids.shape)

        return {
            "input_features": None,  # Needs to be passed to make Keras.layer.__call__ happy
            "encoder_outputs": encoder_outputs,
            "past_key_values": past_key_values,
            "decoder_input_ids": decoder_input_ids,
            "use_cache": use_cache,
            "decoder_attention_mask": decoder_attention_mask,
            "decoder_position_ids": decoder_position_ids,
        }
632:    def call(
737:    def __init__(self, config: WhisperConfig, **kwargs):
761:    def get_input_embeddings(self):
764:    def set_input_embeddings(self, value):
767:    def _prepare_decoder_attention_mask(self, attention_mask, input_shape, past_key_values_length):
787:    def call(
983:    def __init__(self, config: WhisperConfig, **kwargs):
989:    def get_input_embeddings(self):
992:    def set_input_embeddings(self, value):
995:    def get_encoder(self):
998:    def get_decoder(self):
1004:    def call(
1103:    def __init__(self, config: WhisperConfig, **kwargs):
1108:    def get_input_embeddings(self):
1111:    def set_input_embeddings(self, value):
1114:    def get_encoder(self):
1117:    def get_decoder(self):
1120:    def decoder(self):
1123:    def encoder(self):
1129:    def call(
1186:    def serving_output(self, output):
1221:    def __init__(self, config: WhisperConfig, **kwargs):
1225:    def get_encoder(self):
1228:    def get_decoder(self):
1231:    def get_output_embeddings(self):
1234:    def set_output_embeddings(self, value):
1237:    def resize_token_embeddings(self, new_num_tokens: int) -> tf.keras.layers.Embedding:
1244:    def call(
1339:    def serving_output(self, output):
1358:    def prepare_inputs_for_generation(

~~~

#### 4. bash

~~~
cd /testbed; sed -n 185,215p src/transformers/models/whisper/tokenization_whisper.py; sed -n 363,425p src/transformers/models/whisper/tokenization_whisper.py; sed -n 90,315p tests/models/whisper/test_modeling_whisper.py; sed -n 395,418p tests/models/whisper/test_modeling_whisper.py; sed -n 1170,1235p tests/models/whisper/test_modeling_whisper.py; python -c "
import transformers;print(transformers.__file__,transformers.is_flax_available(),transformers.is_tf_available())"; find / -name "*whisper*" -path "*hub*" 2>/dev/null | head; grep -n "^from\|^import" src/transformers/models/whisper/modeling_*whisper.py
~~~

**Result 4**

~~~
exit code 0, 5.9s
    "as": "assamese",
    "tt": "tatar",
    "haw": "hawaiian",
    "ln": "lingala",
    "ha": "hausa",
    "ba": "bashkir",
    "jw": "javanese",
    "su": "sundanese",
}

# language code lookup by name, with a few language aliases
TO_LANGUAGE_CODE = {
    **{language: code for code, language in LANGUAGES.items()},
    "burmese": "my",
    "valencian": "ca",
    "flemish": "nl",
    "haitian": "ht",
    "letzeburgesch": "lb",
    "pushto": "ps",
    "panjabi": "pa",
    "moldavian": "ro",
    "moldovan": "ro",
    "sinhalese": "si",
    "castilian": "es",
}

TASK_IDS = ["translate", "transcribe"]


class WhisperTokenizer(PreTrainedTokenizer):
    """
        return word

    def set_prefix_tokens(self, language: str = None, task: str = None, predict_timestamps: bool = None):
        """
        Override the prefix tokens appended to the start of the label sequence. This method can be used standalone to
        update the prefix tokens as required when fine-tuning. Example:

        ```python
        >>> # instantiate the tokenizer and set the prefix token to Spanish
        >>> tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="spanish")
        >>> # now switch the prefix token from Spanish to French
        >>> tokenizer.set_prefix_tokens(language="french")
        ```

        Args:
            language (`str`, *optional*, defaults to `None`):
                The language of the transcription text.
            task (`str`, *optional*, defaults to `None`):
                Task identifier to append at the start of sequence (if any).
            predict_timestamps (`bool`, *optional*, defaults to `None`):
                Whether to omit the `<|notimestamps|>` token at the start of the sequence.
        """
        self.language = language if language is not None else self.language
        self.task = task if task is not None else self.task
        self.predict_timestamps = predict_timestamps if predict_timestamps is not None else self.predict_timestamps

    @property
    def prefix_tokens(self) -> List[int]:
        all_special_ids = self.all_special_ids
        bos_token_id = all_special_ids[-106]
        translate_token_id = all_special_ids[-6]
        transcribe_token_id = all_special_ids[-5]
        notimestamps_token_id = all_special_ids[-1]
        langs = tuple(LANGUAGES.keys())

        if self.language is not None:
            self.language = self.language.lower()
            if self.language in TO_LANGUAGE_CODE:
                language_id = TO_LANGUAGE_CODE[self.language]
            elif self.language in TO_LANGUAGE_CODE.values():
                language_id = self.language
            else:
                is_language_code = len(self.language) == 2
                raise ValueError(
                    f"Unsupported language: {self.language}. Language should be one of:"
                    f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
                )

        if self.task is not None:
            if self.task not in TASK_IDS:
                raise ValueError(f"Unsupported task: {self.task}. Task should be in: {TASK_IDS}")

        bos_sequence = [bos_token_id]
        if self.language is not None:
            bos_sequence.append(bos_token_id + 1 + langs.index(language_id))
        if self.task is not None:
            bos_sequence.append(transcribe_token_id if self.task == "transcribe" else translate_token_id)
        if not self.predict_timestamps:
            bos_sequence.append(notimestamps_token_id)
        return bos_sequence

    # Copied from transformers.models.speech_to_text.tokenization_speech_to_text.Speech2TextTokenizer.build_inputs_with_special_tokens
    def build_inputs_with_special_tokens(self, token_ids_0, token_ids_1=None) -> List[int]:


@require_torch
class WhisperModelTester:
    def __init__(
        self,
        parent,
        batch_size=13,
        seq_length=60,
        is_training=True,
        use_labels=False,
        vocab_size=200,
        hidden_size=16,
        num_hidden_layers=2,
        num_attention_heads=4,
        input_channels=1,
        hidden_act="gelu",
        hidden_dropout_prob=0.1,
        attention_probs_dropout_prob=0.1,
        max_position_embeddings=20,
        max_source_positions=30,
        max_target_positions=40,
        bos_token_id=98,
        eos_token_id=98,
        pad_token_id=0,
        num_mel_bins=80,
        decoder_start_token_id=85,
        num_conv_layers=1,
        suppress_tokens=None,
        begin_suppress_tokens=None,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.seq_length = seq_length
        self.is_training = is_training
        self.use_labels = use_labels
        self.vocab_size = vocab_size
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
        self.max_target_positions = max_target_positions
        self.eos_token_id = eos_token_id
        self.pad_token_id = pad_token_id
        self.bos_token_id = bos_token_id
        self.decoder_start_token_id = decoder_start_token_id
        self.num_conv_layers = num_conv_layers
        self.suppress_tokens = suppress_tokens
        self.begin_suppress_tokens = begin_suppress_tokens

    def prepare_config_and_inputs(self):
        input_features = floats_tensor([self.batch_size, self.num_mel_bins, self.seq_length], self.vocab_size)

        decoder_input_ids = torch.tensor(self.batch_size * [[self.decoder_start_token_id]], device=torch_device)

        config = self.get_confi
...[5105 characters omitted]...
decoder_attention_mask"],
            encoder_hidden_states=encoder_last_hidden_state,
        )[0]

        self.parent.assertTrue((last_hidden_state_2 - last_hidden_state).abs().max().item() < 1e-3)


@require_torch
class WhisperModelTest(ModelTesterMixin, GenerationTesterMixin, PipelineTesterMixin, unittest.TestCase):
    all_model_classes = (WhisperModel, WhisperForConditionalGeneration) if is_torch_available() else ()
    all_generative_model_classes = (WhisperForConditionalGeneration,) if is_torch_available() else ()
    pipeline_model_mapping = (
        {
            "audio-classification": WhisperForAudioClassification,
            "automatic-speech-recognition": WhisperForConditionalGeneration,
            "feature-extraction": WhisperModel,
        }
        if is_torch_available()
        else {}
    )
    is_encoder_decoder = True
    fx_compatible = False
    test_pruning = False
    test_missing_keys = False
    # Needs higher percentages after model tester's vocab_size is changed to 200 (PR #21222)
    # `0.5` is for `test_disk_offload` (which also works for `test_model_parallelism`)
    model_split_percents = [0.5, 0.8, 0.9]

    input_name = "input_features"

    # TODO: Fix the failed tests
    def is_pipeline_test_to_skip(
        self, pipeline_test_casse_name, config_class, model_architecture, tokenizer_name, processor_name
    ):
        if pipeline_test_casse_name in [
            "AutomaticSpeechRecognitionPipelineTests",
            "AudioClassificationPipelineTests",
        ]:
            # RuntimeError: The size of tensor a (1500) must match the size of tensor b (30) at non-singleton
            # dimension 1
            return True

        return False

    def setUp(self):
        self.model_tester = WhisperModelTester(self)
        self.config_tester = ConfigTester(self, config_class=WhisperConfig)
        self.maxDiff = 3000

    # training is not supported yet
    def test_training(self):
        pass

    def test_training_gradient_checkpointing(self):
        pass

    def test_generate_with_head_masking(self):
        pass

    def test_generate_fp16(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs()
        config.max_target_positions = 400
        input_features = input_dict["input_features"]
        model = WhisperForConditionalGeneration(config).eval().to(torch_device)
        if torch_device == "cuda":
            input_features = input_features.half()
            model.half()
        model.generate(input_features)
        model.generate(input_features, num_beams=4, do_sample=True, early_stopping=False, num_return_sequences=3)

    def test_forward_signature(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()
            " classes and we are glad"
        )
        self.assertEqual(transcript, EXPECTED_TRANSCRIPT)

    @slow
    def test_large_generation(self):
        torch_device = "cpu"
        set_seed(0)
        processor = WhisperProcessor.from_pretrained("openai/whisper-large")
        model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-large")
        model.to(torch_device)

        input_speech = self._load_datasamples(1)
        input_features = processor.feature_extractor(raw_speech=input_speech, return_tensors="pt").input_features.to(
            torch_device
        )

        generated_ids = model.generate(
            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
        )
        transcript = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]

        EXPECTED_TRANSCRIPT = " Mr. Quilter is the apostle of the middle classes and we are glad"
        self.assertEqual(transcript, EXPECTED_TRANSCRIPT)

    @slow
    def test_large_generation_multilingual(self):
        torch_device = "cpu"
        set_seed(0)
        processor = WhisperProcessor.from_pretrained("openai/whisper-large")
        model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-large")
        model.to(torch_device)

        ds = load_dataset("common_voice", "ja", split="test", streaming=True)
        ds = ds.cast_column("audio", datasets.Audio(sampling_rate=16_000))
        input_speech = next(iter(ds))["audio"]["array"]
        input_features = processor.feature_extractor(raw_speech=input_speech, return_tensors="pt").input_features.to(
            torch_device
        )

        generated_ids = model.generate(
            input_features, do_sample=False, max_length=20, language="<|ja|>", task="transcribe"
        )
        transcript = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]

        EXPECTED_TRANSCRIPT = "木村さんに電話を貸してもらいました"
        self.assertEqual(transcript, EXPECTED_TRANSCRIPT)

        generated_ids = model.generate(
            input_features, do_sample=False, max_length=20, language="<|en|>", task="transcribe"
        )
        transcript = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]

        EXPECTED_TRANSCRIPT = " Kimura-san called me."
        self.assertEqual(transcript, EXPECTED_TRANSCRIPT)

        generated_ids = model.generate(
            input_features, do_sample=False, max_length=20, language="<|ja|>", task="translate"
        )
        transcript = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]

        EXPECTED_TRANSCRIPT = " I borrowed a phone from Kimura san"
        self.assertEqual(transcript, EXPECTED_TRANSCRIPT)

    @slow
    def test_large_batched_generation(self):
/testbed/src/transformers/__init__.py False False
src/transformers/models/whisper/modeling_flax_whisper.py:17:import random
src/transformers/models/whisper/modeling_flax_whisper.py:18:from functools import partial
src/transformers/models/whisper/modeling_flax_whisper.py:19:from typing import Optional, Tuple
src/transformers/models/whisper/modeling_flax_whisper.py:21:import flax.linen as nn
src/transformers/models/whisper/modeling_flax_whisper.py:22:import jax
src/transformers/models/whisper/modeling_flax_whisper.py:23:import jax.numpy as jnp
src/transformers/models/whisper/modeling_flax_whisper.py:24:from flax.core.frozen_dict import FrozenDict, freeze, unfreeze
src/transformers/models/whisper/modeling_flax_whisper.py:25:from flax.linen import combine_masks, make_causal_mask
src/transformers/models/whisper/modeling_flax_whisper.py:26:from flax.linen import partitioning as nn_partitioning
src/transformers/models/whisper/modeling_flax_whisper.py:27:from flax.linen.attention import dot_product_attention_weights
src/transformers/models/whisper/modeling_flax_whisper.py:28:from flax.traverse_util import flatten_dict, unflatten_dict
src/transformers/models/whisper/modeling_flax_whisper.py:29:from jax import lax
src/transformers/models/whisper/modeling_flax_whisper.py:30:from jax.random import PRNGKey
src/transformers/models/whisper/modeling_flax_whisper.py:32:from ...generation.flax_logits_process import FlaxWhisperTimeStampLogitsProcessor
src/transformers/models/whisper/modeling_flax_whisper.py:33:from ...modeling_flax_outputs import (
src/transformers/models/whisper/modeling_flax_whisper.py:40:from ...modeling_flax_utils import (
src/transformers/models/whisper/modeling_flax_whisper.py:47:from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
src/transformers/models/whisper/modeling_flax_whisper.py:48:from .configuration_whisper import WhisperConfig
src/transformers/models/whisper/modeling_tf_whisper.py:18:import math
src/transformers/models/whisper/modeling_tf_whisper.py:19:import random
src/transformers/models/whisper/modeling_tf_whisper.py:20:from typing import Dict, Optional, Tuple, Union
src/transformers/models/whisper/modeling_tf_whisper.py:22:import numpy as np
src/transformers/models/whisper/modeling_tf_whisper.py:23:import tensorflow as tf
src/transformers/models/whisper/modeling_tf_whisper.py:25:from ...activations_tf import get_tf_activation
src/transformers/models/whisper/modeling_tf_whisper.py:26:from ...modeling_tf_outputs import (
src/transformers/models/whisper/modeling_tf_whisper.py:32:from ...modeling_tf_utils import (
src/transformers/models/whisper/modeling_tf_whisper.py:39:from ...tf_utils import shape_list, stable_softmax
src/transformers/models/whisper/modeling_tf_whisper.py:40:from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
src/transformers/models/whisper/modeling_tf_whisper.py:41:from .configuration_whisper import WhisperConfig
src/transformers/models/whisper/modeling_whisper.py:17:import math
src/transformers/models/whisper/modeling_whisper.py:18:import random
src/transformers/models/whisper/modeling_whisper.py:19:from typing import Optional, Tuple, Union
src/transformers/models/whisper/modeling_whisper.py:21:import numpy as np
src/transformers/models/whisper/modeling_whisper.py:22:import torch
src/transformers/models/whisper/modeling_whisper.py:23:import torch.utils.checkpoint
src/transformers/models/whisper/modeling_whisper.py:24:from torch import nn
src/transformers/models/whisper/modeling_whisper.py:25:from torch.nn import CrossEntropyLoss
src/transformers/models/whisper/modeling_whisper.py:27:from ...activations import ACT2FN
src/transformers/models/whisper/modeling_whisper.py:28:from ...generation.logits_process import WhisperTimeStampLogitsProcessor
src/transformers/models/whisper/modeling_whisper.py:29:from ...modeling_outputs import (
src/transformers/models/whisper/modeling_whisper.py:36:from ...modeling_utils import PreTrainedModel
src/transformers/models/whisper/modeling_whisper.py:37:from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
src/transformers/models/whisper/modeling_whisper.py:38:from .configuration_whisper import WhisperConfig
src/transformers/models/whisper/modeling_whisper.py:39:from .tokenization_whisper import TASK_IDS, TO_LANGUAGE_CODE

~~~

#### 5. bash

~~~
cd /testbed; sed -n 1536,1622p src/transformers/models/whisper/modeling_whisper.py
~~~

**Result 5**

~~~
exit code 0, 0.5s
                    - [`~generation.GreedySearchDecoderOnlyOutput`],
                    - [`~generation.SampleDecoderOnlyOutput`],
                    - [`~generation.BeamSearchDecoderOnlyOutput`],
                    - [`~generation.BeamSampleDecoderOnlyOutput`]

                If the model is an encoder-decoder model (`model.config.is_encoder_decoder=True`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.GreedySearchEncoderDecoderOutput`],
                    - [`~generation.SampleEncoderDecoderOutput`],
                    - [`~generation.BeamSearchEncoderDecoderOutput`],
                    - [`~generation.BeamSampleEncoderDecoderOutput`]
        """
        if generation_config is None:
            generation_config = self.generation_config

        if return_timestamps is not None:
            if not hasattr(generation_config, "no_timestamps_token_id"):
                raise ValueError(
                    "You are trying to return timestamps, but the generation config is not properly set."
                    "Make sure to initialize the generation config with the correct attributes that are needed such as `no_timestamps_token_id`."
                    "For more details on how to generate the approtiate config, refer to https://github.com/huggingface/transformers/issues/21878#issuecomment-1451902363"
                )

            generation_config.return_timestamps = return_timestamps
        else:
            generation_config.return_timestamps = False

        if language is not None:
            generation_config.language = language
        if task is not None:
            generation_config.task = task

        forced_decoder_ids = []
        if task is not None or language is not None:
            if hasattr(generation_config, "language"):
                if generation_config.language in generation_config.lang_to_id.keys():
                    language_token = generation_config.language
                elif generation_config.language in TO_LANGUAGE_CODE.keys():
                    language_token = f"<|{TO_LANGUAGE_CODE[generation_config.language]}|>"
                else:
                    raise ValueError(
                        f"Unsupported language: {self.language}. Language should be one of:"
                        f" {list(TO_LANGUAGE_CODE.keys()) if generation_config.language in TO_LANGUAGE_CODE.keys() else list(TO_LANGUAGE_CODE.values())}."
                    )
                forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))
            else:
                forced_decoder_ids.append((1, None))  # automatically detect the language

            if hasattr(generation_config, "task"):
                if generation_config.task in TASK_IDS:
                    forced_decoder_ids.append((2, generation_config.task_to_id[generation_config.task]))
                else:
                    raise ValueError(
                        f"The `{generation_config.task}`task is not supported. The task should be one of `{TASK_IDS}`"
                    )
            else:
                forced_decoder_ids.append((2, generation_config.task_to_id["transcribe"]))  # defaults to transcribe
            if hasattr(generation_config, "no_timestamps_token_id") and not generation_config.return_timestamps:
                idx = forced_decoder_ids[-1][0] + 1 if forced_decoder_ids else 1
                forced_decoder_ids.append((idx, generation_config.no_timestamps_token_id))

        # Legacy code for backward compatibility
        elif hasattr(self.config, "forced_decoder_ids") and self.config.forced_decoder_ids is not None:
            forced_decoder_ids = self.config.forced_decoder_ids
        elif (
            hasattr(self.generation_config, "forced_decoder_ids")
            and self.generation_config.forced_decoder_ids is not None
        ):
            forced_decoder_ids = self.generation_config.forced_decoder_ids

        if generation_config.return_timestamps:
            logits_processor = [WhisperTimeStampLogitsProcessor(generation_config)]

        if len(forced_decoder_ids) > 0:
            generation_config.forced_decoder_ids = forced_decoder_ids

        return super().generate(
            inputs,
            generation_config,
            logits_processor,
            stopping_criteria,
            prefix_allowed_tokens_fn,
            synced_gpus,
            **kwargs,
        )


~~~

#### 6. bash

~~~
cd /testbed; sed -n 403,417p tests/models/whisper/test_modeling_whisper.py; sed -n 36,62p tests/models/whisper/test_modeling_whisper.py; grep -n "class\|def \|skip" tests/models/whisper/test_modeling_flax_whisper.py | sed -n 1,40p; sed -n 15,60p src/transformers/models/whisper/tokenization_whisper.py; sed -n 17,60p tests/models/whisper/test_tokenization_whisper.py; grep -rn "language=" src/transformers/pipelines/automatic_speech_recognition.py docs/source/en/model_doc/whisper.mdx
~~~

**Result 6**

~~~
exit code 0, 1.3s
    def test_generate_with_head_masking(self):
        pass

    def test_generate_fp16(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs()
        config.max_target_positions = 400
        input_features = input_dict["input_features"]
        model = WhisperForConditionalGeneration(config).eval().to(torch_device)
        if torch_device == "cuda":
            input_features = input_features.half()
            model.half()
        model.generate(input_features)
        model.generate(input_features, num_beams=4, do_sample=True, early_stopping=False, num_return_sequences=3)

    def test_forward_signature(self):

if is_datasets_available():
    import datasets
    from datasets import load_dataset

if is_torch_available():
    import torch

    from transformers import (
        WhisperFeatureExtractor,
        WhisperForAudioClassification,
        WhisperForConditionalGeneration,
        WhisperModel,
        WhisperProcessor,
        set_seed,
    )
    from transformers.models.whisper.modeling_whisper import WhisperDecoder, WhisperEncoder

if is_flax_available():
    import jax.numpy as jnp

    from transformers.modeling_flax_pytorch_utils import (
        convert_pytorch_state_dict_to_flax,
        load_flax_weights_in_pytorch_model,
    )


53:class FlaxWhisperModelTester:
58:    def __init__(
123:    def prepare_config_and_inputs_for_common(self):
156:def prepare_whisper_inputs_dict(
178:def partialclass(cls, *args, **kwargs):
179:    class NewCls(cls):
185:def make_partial_class(full_class, *args, **kwargs):
186:    partial_class = partialclass(full_class, *args, **kwargs)
187:    partial_class.__name__ = full_class.__name__
188:    partial_class.__module__ = full_class.__module__
190:    return partial_class
194:class FlaxWhisperModelTest(FlaxModelTesterMixin, unittest.TestCase):
195:    all_model_classes = (FlaxWhisperForConditionalGeneration, FlaxWhisperModel) if is_flax_available() else ()
196:    all_generative_model_classes = (FlaxWhisperForConditionalGeneration,) if is_flax_available() else ()
202:    def setUp(self):
207:        self.all_model_classes = (
208:            make_partial_class(model_class, input_shape=self.init_shape) for model_class in self.all_model_classes
210:        self.config_tester = ConfigTester(self, config_class=WhisperConfig)
212:    def test_config(self):
216:    def test_forward_signature(self):
219:        for model_class in self.all_model_classes:
220:            model = model_class(config)
229:    def test_jit_compilation(self):
232:        for model_class in self.all_model_classes:
233:            with self.subTest(model_class.__name__):
234:                prepared_inputs_dict = self._prepare_for_class(inputs_dict, model_class)
235:                model = model_class(config)
238:                def model_jitted(input_features, decoder_input_ids, **kwargs):
254:    def test_save_load_bf16_to_base_pt(self):
256:        base_class = make_partial_class(FLAX_MODEL_MAPPING[config.__class__], input_shape=self.init_shape)
258:        for model_class in self.all_model_classes:
259:            if model_class.__name__ == base_class.__name__:
262:            model = model_class(config)
267:            pt_model_class = getattr(transformers, model_class.__name__[4:])  # Skip the "Flax" at the beginning
268:            pt_model = pt_model_class(config).eval()
274:                base_model = base_class.from_pretrained(tmpdirname, from_pt=True)
284:    def test_save_load_from_base_pt(self):
286:        base_class = make_partial_class(FLAX_MODEL_MAPPING[config.__class__], input_shape=self.init_shape)
288:        for model_class in self.all_model_classes:
289:            if model_class.__name__ == base_class.__name__:
"""Tokenization classes for Whisper."""
import json
import os
from typing import List, Optional, Tuple, Union

import numpy as np
import regex as re

from ...tokenization_utils import AddedToken, PreTrainedTokenizer
from ...utils import logging
from .english_normalizer import EnglishTextNormalizer


VOCAB_FILES_NAMES = {
    "vocab_file": "vocab.json",
    "tokenizer_file": "tokenizer.json",
    "merges_file": "merges.txt",
    "normalizer_file": "normalizer.json",
}

PRETRAINED_VOCAB_FILES_MAP = {
    "vocab_file": {
        "openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/vocab.json",
    },
    "merges_file": {"openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/merges_file.txt"},
    "normalizer_file": {
        "openai/whisper-base": "https://huggingface.co/openai/whisper-base/resolve/main/normalizer.json"
    },
}

MAX_MODEL_INPUT_SIZES = {
    "openai/whisper-base": 448,
}


# Copied from transformers.models.gpt2.tokenization_gpt2.bytes_to_unicode
def bytes_to_unicode():
    """
    Returns list of utf-8 byte and a mapping to unicode strings. We specifically avoids mapping to whitespace/control
    characters the bpe code barfs on.

    The reversible bpe codes work on unicode strings. This means you need a large # of unicode characters in your vocab
    if you want to avoid UNKs. When you're at something like a 10B token dataset you end up needing around 5K for
    decent coverage. This is a significant percentage of your normal, say, 32K bpe vocab. To avoid that, we want lookup
    tables between utf-8 bytes and unicode strings.
    """
from transformers.models.whisper import WhisperTokenizer, WhisperTokenizerFast
from transformers.models.whisper.tokenization_whisper import _find_longest_common_sequence
from transformers.testing_utils import slow

from ...test_tokenization_common import TokenizerTesterMixin


ES_CODE = 50262
EN_CODE = 50259
END_OF_TRANSCRIPT = 50257
START_OF_TRANSCRIPT = 50258
TRANSLATE = 50358
TRANSCRIBE = 50359
NOTIMESTAMPS = 50363


class WhisperTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = WhisperTokenizer
    rust_tokenizer_class = WhisperTokenizerFast
    test_rust_tokenizer = True
    test_sentencepiece = False
    test_seq2seq = False

    def setUp(self):
        super().setUp()
        tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny")
        tokenizer.pad_token_id = 50256
        tokenizer.pad_token = "<|endoftext|>"
        tokenizer.save_pretrained(self.tmpdirname)

    def test_convert_token_and_id(self):
        """Test ``_convert_token_to_id`` and ``_convert_id_to_token``."""
        token = "Where"
        token_id = 14436

        self.assertEqual(self.get_tokenizer()._convert_token_to_id(token), token_id)
        self.assertEqual(self.get_tokenizer()._convert_id_to_token(token_id), token)

    def test_get_vocab(self):
        vocab_keys = list(self.get_tokenizer().get_vocab().keys())

        self.assertEqual(vocab_keys[0], "!")
        self.assertEqual(vocab_keys[1], '"')
        self.assertEqual(vocab_keys[-1], "<|notimestamps|>")
src/transformers/pipelines/automatic_speech_recognition.py:281:        return_language=None,
src/transformers/pipelines/automatic_speech_recognition.py:481:        self, model_outputs, decoder_kwargs: Optional[Dict] = None, return_timestamps=None, return_language=None
src/transformers/pipelines/automatic_speech_recognition.py:530:                return_language=return_language,

~~~

**Assistant**

~~~
Both PyTorch and Flax `generate` take `language`; TF has no such argument. The tokenizers already accept codes and any letter case, so I'll use that as the rule. Tests come first.
~~~

#### 7. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_whisper.py",
 "old": "        model.generate(input_features, num_beams=4, do_sample=True, early_stopping=False, num_return_sequences=3)\n\n    def test_forward_signature(self):",
 "new": "        model.generate(input_features, num_beams=4, do_sample=True, early_stopping=False, num_return_sequences=3)\n\n    def _get_multilingual_model_and_inputs(self):\n        config, input_dict = self.model_tester.prepare_config_and_inputs()\n        model = WhisperForConditionalGeneration(config).eval().to(torch_device)\n        # set the multilingual attributes by hand to avoid downloading a checkpoint with a generation config\n        model.generation_config.lang_to_id = {\"<|en|>\": 1, \"<|de|>\": 2, \"<|es|>\": 3, \"<|haw|>\": 4}\n        model.generation_config.task_to_id = {\"transcribe\": 5, \"translate\": 6}\n        return model, input_dict[\"input_features\"]\n\n    def test_generate_language(self):\n        model, input_features = self._get_multilingual_model_and_inputs()\n\n        for language, token_id in [\n            # language codes\n            (\"de\", 2),\n            (\"en\", 1),\n            (\"haw\", 4),\n            (\"DE\", 2),\n            # language tokens\n            (\"<|de|>\", 2),\n            (\"<|DE|>\", 2),\n            # language names and aliases\n            (\"german\", 2),\n            (\"German\", 2),\n            (\"castilian\", 3),\n        ]:\n            with self.subTest(language=language):\n                generated_ids = model.generate(input_features, language=language)\n                self.assertEqual(model.generation_config.forced_decoder_ids, [(1, token_id), (2, 5)])\n                self.assertTrue((generated_ids[:, 1] == token_id).all())\n\n    def test_generate_language_from_generation_config(self):\n        model, input_features = self._get_multilingual_model_and_inputs()\n\n        # no language: it is detected automatically\n        model.generate(input_features, task=\"translate\")\n        self.assertEqual(model.generation_config.forced_decoder_ids, [(1, None), (2, 6)])\n\n        model.generation_config.language = None\n        model.generate(input_features, task=\"translate\")\n        self.assertEqual(model.generation_config.forced_decoder_ids, [(1, None), (2, 6)])\n\n        model.generation_config.language = \"de\"\n        model.generate(input_features, task=\"translate\")\n        self.assertEqual(model.generation_config.forced_decoder_ids, [(1, 2), (2, 6)])\n\n    def test_generate_unsupported_language(self):\n        model, input_features = self._get_multilingual_model_and_inputs()\n\n        # as in the tokenizer, the error lists the codes for a code and the names otherwise\n        with self.assertRaisesRegex(ValueError, \"Unsupported language: xx. Language should be one of:.*'de'\"):\n            model.generate(input_features, language=\"xx\")\n        with self.assertRaisesRegex(ValueError, \"Unsupported language: klingon. Language should be one of:.*'german'\"):\n            model.generate(input_features, language=\"klingon\")\n        with self.assertRaisesRegex(ValueError, \"Unsupported language: \"):\n            model.generate(input_features, language=\"\")\n\n    def test_forward_signature(self):"
}
~~~

**Result 7**

~~~
Edited tests/models/whisper/test_modeling_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest tests/models/whisper/test_modeling_whisper.py -q -k "language" 2>&1 | tail -40; sed -n 17,52p tests/models/whisper/test_modeling_flax_whisper.py; sed -n 192,230p tests/models/whisper/test_modeling_flax_whisper.py
~~~

**Result 8**

~~~
exit code 0, 14.7s
tests/models/whisper/test_modeling_whisper.py:467:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
src/transformers/models/whisper/modeling_whisper.py:1578: in generate
    f"Unsupported language: {self.language}. Language should be one of:"
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

    def __getattr__(self, name: str) -> Any:
        if "_parameters" in self.__dict__:
            _parameters = self.__dict__["_parameters"]
            if name in _parameters:
                return _parameters[name]
        if "_buffers" in self.__dict__:
            _buffers = self.__dict__["_buffers"]
            if name in _buffers:
                return _buffers[name]
        if "_modules" in self.__dict__:
            modules = self.__dict__["_modules"]
            if name in modules:
                return modules[name]
>       raise AttributeError(
            f"'{type(self).__name__}' object has no attribute '{name}'"
        )
E       AttributeError: 'WhisperForConditionalGeneration' object has no attribute 'language'

/usr/local/lib/python3.10/site-packages/torch/nn/modules/module.py:1931: AttributeError
=============================== warnings summary ===============================
src/transformers/models/open_llama/modeling_open_llama.py:42
  /testbed/src/transformers/models/open_llama/modeling_open_llama.py:42: DeprecationWarning: The 'warn' method is deprecated, use 'warning' instead
    logger.warn(

tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_language_from_generation_config
  /testbed/src/transformers/generation/utils.py:1344: UserWarning: Using `max_length`'s default (20) to control the generation length. This behaviour is deprecated and will be removed from the config in v5 of Transformers -- we recommend using `max_new_tokens` to control the maximum length of the generation.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_language
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_language_from_generation_config
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_unsupported_language
3 failed, 189 deselected, 2 warnings in 7.25s
import functools
import inspect
import tempfile
import unittest

import transformers
from transformers import WhisperConfig, is_flax_available
from transformers.testing_utils import is_pt_flax_cross_test, require_flax, slow
from transformers.utils import cached_property
from transformers.utils.import_utils import is_datasets_available

from ...test_configuration_common import ConfigTester
from ...test_modeling_flax_common import FlaxModelTesterMixin, floats_tensor


if is_datasets_available():
    import datasets
    from datasets import load_dataset

if is_flax_available():
    import jax
    import numpy as np
    from flax.core.frozen_dict import unfreeze
    from flax.traverse_util import flatten_dict

    from transformers import (
        FLAX_MODEL_MAPPING,
        FlaxWhisperForConditionalGeneration,
        FlaxWhisperModel,
        WhisperFeatureExtractor,
        WhisperProcessor,
    )
    from transformers.modeling_flax_pytorch_utils import load_flax_weights_in_pytorch_model


@require_flax

@require_flax
class FlaxWhisperModelTest(FlaxModelTesterMixin, unittest.TestCase):
    all_model_classes = (FlaxWhisperForConditionalGeneration, FlaxWhisperModel) if is_flax_available() else ()
    all_generative_model_classes = (FlaxWhisperForConditionalGeneration,) if is_flax_available() else ()
    is_encoder_decoder = True
    test_pruning = False
    test_head_masking = False
    test_onnx = False

    def setUp(self):
        self.model_tester = FlaxWhisperModelTester(self)
        _, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        self.init_shape = (1,) + inputs_dict["input_features"].shape[1:]

        self.all_model_classes = (
            make_partial_class(model_class, input_shape=self.init_shape) for model_class in self.all_model_classes
        )
        self.config_tester = ConfigTester(self, config_class=WhisperConfig)

    def test_config(self):
        self.config_tester.run_common_tests()

    # overwrite because of `input_features`
    def test_forward_signature(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            signature = inspect.signature(model.__call__)
            # signature.parameters is an OrderedDict => so arg_names order is deterministic
            arg_names = [*signature.parameters.keys()]

            expected_arg_names = ["input_features", "decoder_input_ids"]
            self.assertListEqual(arg_names[:2], expected_arg_names)

    # overwrite because of `input_features`
    def test_jit_compilation(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

~~~

**Assistant**

~~~
They fail with the issue's own error (`self.language` in the message, codes not recognised). I'll put the rule in one helper next to `TO_LANGUAGE_CODE` and use it in both frameworks.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/models/whisper/tokenization_whisper.py",
 "old": "TASK_IDS = [\"translate\", \"transcribe\"]\n",
 "new": "TASK_IDS = [\"translate\", \"transcribe\"]\n\n\ndef _get_language_token(language: str, lang_to_id: Dict[str, int]) -> str:\n    \"\"\"\n    Returns the language token (e.g. `<|en|>`) for a `language` given as a language token (`<|en|>`), a language code\n    (`en`) or a language name (`english`), regardless of its casing. `lang_to_id` holds the language tokens of the model.\n    \"\"\"\n    if language in lang_to_id:\n        return language\n\n    language = language.lower()\n    if language in lang_to_id:\n        return language\n    if language in TO_LANGUAGE_CODE:\n        return f\"<|{TO_LANGUAGE_CODE[language]}|>\"\n    if language in TO_LANGUAGE_CODE.values():\n        return f\"<|{language}|>\"\n\n    is_language_code = len(language) == 2\n    raise ValueError(\n        f\"Unsupported language: {language}. Language should be one of:\"\n        f\" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}.\"\n    )\n"
}
~~~

**Result 9**

~~~
Edited src/transformers/models/whisper/tokenization_whisper.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/models/whisper/tokenization_whisper.py",
 "old": "from typing import List, Optional, Tuple, Union",
 "new": "from typing import Dict, List, Optional, Tuple, Union"
}
~~~

**Result 10**

~~~
Edited src/transformers/models/whisper/tokenization_whisper.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "from .tokenization_whisper import TASK_IDS, TO_LANGUAGE_CODE",
 "new": "from .tokenization_whisper import TASK_IDS, _get_language_token"
}
~~~

**Result 11**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "            if hasattr(generation_config, \"language\"):\n                if generation_config.language in generation_config.lang_to_id.keys():\n                    language_token = generation_config.language\n                elif generation_config.language in TO_LANGUAGE_CODE.keys():\n                    language_token = f\"<|{TO_LANGUAGE_CODE[generation_config.language]}|>\"\n                else:\n                    raise ValueError(\n                        f\"Unsupported language: {self.language}. Language should be one of:\"\n                        f\" {list(TO_LANGUAGE_CODE.keys()) if generation_config.language in TO_LANGUAGE_CODE.keys() else list(TO_LANGUAGE_CODE.values())}.\"\n                    )\n                forced_decoder_ids",
 "new": "            if getattr(generation_config, \"language\", None) is not None:\n                language_token = _get_language_token(generation_config.language, generation_config.lang_to_id)\n                forced_decoder_ids"
}
~~~

**Result 12**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "            language (`bool`, *optional*):\n                Language token to use for generation, can be either in the form of `<|en|>`, `en` or `english`. You can",
 "new": "            language (`str`, *optional*):\n                Language token to use for generation, can be either in the form of `<|en|>`, `en` or `english`. You can"
}
~~~

**Result 13**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_flax_whisper.py",
 "old": "            if hasattr(generation_config, \"language\"):\n                forced_decoder_ids.append((1, generation_config.lang_to_id[generation_config.language]))",
 "new": "            if getattr(generation_config, \"language\", None) is not None:\n                language_token = _get_language_token(generation_config.language, generation_config.lang_to_id)\n                forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))"
}
~~~

**Result 14**

~~~
Edited src/transformers/models/whisper/modeling_flax_whisper.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_flax_whisper.py",
 "old": "from .configuration_whisper import WhisperConfig\n",
 "new": "from .configuration_whisper import WhisperConfig\nfrom .tokenization_whisper import _get_language_token\n"
}
~~~

**Result 15**

~~~
Edited src/transformers/models/whisper/modeling_flax_whisper.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_flax_whisper.py",
 "old": "    # overwrite because of `input_features`\n    def test_forward_signature(self):",
 "new": "    def test_generate_language(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        model = FlaxWhisperForConditionalGeneration(config, input_shape=self.init_shape)\n        # set the multilingual attributes by hand to avoid downloading a checkpoint with a generation config\n        model.generation_config.is_multilingual = True\n        model.generation_config.lang_to_id = {\"<|en|>\": 1, \"<|de|>\": 2}\n        model.generation_config.task_to_id = {\"transcribe\": 5, \"translate\": 6}\n        model.generation_config.no_timestamps_token_id = 7\n\n        for language in [\"de\", \"DE\", \"<|de|>\", \"german\", \"German\"]:\n            with self.subTest(language=language):\n                model.generate(inputs_dict[\"input_features\"], language=language, max_length=6)\n                self.assertEqual(model.generation_config.forced_decoder_ids, [(1, 2), (2, 5), (3, 7)])\n\n        with self.assertRaisesRegex(ValueError, \"Unsupported language: xx\"):\n            model.generate(inputs_dict[\"input_features\"], language=\"xx\", max_length=6)\n\n    # overwrite because of `input_features`\n    def test_forward_signature(self):"
}
~~~

**Result 16**

~~~
Edited tests/models/whisper/test_modeling_flax_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/whisper -q 2>&1 | tail -30; git diff src; F=\"src/transformers/models/whisper tests/models/whisper\"; black --check $F; ruff $F; python utils/check_copies.py\ncat > /tmp/fx.py <<'E'\nimport ast\nfrom types import SimpleNamespace as N\nfrom transformers.models.whisper.tokenization_whisper import _get_language_token\nt=ast.parse(open(\"/testbed/src/transformers/models/whisper/modeling_flax_whisper.py\").read())\nc=next(n for n in t.body if isinstance(n,ast.ClassDef) and n.name==\"FlaxWhisperForConditionalGeneration\")\ng=next(n for n in c.body if isinstance(n,ast.FunctionDef) and n.name==\"generate\")\nc.body=[g]; c.decorator_list=[]; c.bases=[ast.Name(\"B\",ast.Load())]\nclass B:\n    def generate(self,f,gc,**k): return gc.forced_decoder_ids\nns={\"B\":B,\"_get_language_token\":_get_language_token}\nexec(compile(ast.fix_missing_locations(ast.Module([c],[])),\"x\",\"exec\"),ns)\nfor l in [\"de\",\"DE\",\"<|de|>\",\"German\",None,\"xx\"]:\n    m=ns[c.name](); m.generation_config=N(is_multilingual=True,lang_to_id={\"<|de|>\":2},task_to_id={\"transcribe\":5},no_timestamps_token_id=7)\n    try: print(l,m.generate(0,language=l))\n    except ValueError as e: print(l,str(e)[:60])\nE\npython /tmp/fx.py",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 74.7s

==================================== ERRORS ====================================
___ ERROR collecting tests/models/whisper/test_feature_extraction_whisper.py ___
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'WhisperFeatureExtractionTester' object has no attribute '_testMethodName'
=============================== warnings summary ===============================
src/transformers/models/open_llama/modeling_open_llama.py:42
  /testbed/src/transformers/models/open_llama/modeling_open_llama.py:42: DeprecationWarning: The 'warn' method is deprecated, use 'warning' instead
    logger.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/models/whisper/test_feature_extraction_whisper.py::WhisperFeatureExtractionTester
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 warning, 1 error in 6.75s
diff --git a/src/transformers/models/whisper/modeling_flax_whisper.py b/src/transformers/models/whisper/modeling_flax_whisper.py
index b8d6f0724..c74b7c8df 100644
--- a/src/transformers/models/whisper/modeling_flax_whisper.py
+++ b/src/transformers/models/whisper/modeling_flax_whisper.py
@@ -46,6 +46,7 @@ from ...modeling_flax_utils import (
 )
 from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
 from .configuration_whisper import WhisperConfig
+from .tokenization_whisper import _get_language_token


 logger = logging.get_logger(__name__)
@@ -1411,8 +1412,9 @@ class FlaxWhisperForConditionalGeneration(FlaxWhisperPreTrainedModel):
         forced_decoder_ids = []

         if hasattr(generation_config, "is_multilingual") and generation_config.is_multilingual:
-            if hasattr(generation_config, "language"):
-                forced_decoder_ids.append((1, generation_config.lang_to_id[generation_config.language]))
+            if getattr(generation_config, "language", None) is not None:
+                language_token = _get_language_token(generation_config.language, generation_config.lang_to_id)
+                forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))
             else:
                 forced_decoder_ids.append((1, None))

diff --git a/src/transformers/models/whisper/modeling_whisper.py b/src/transformers/models/whisper/modeling_whisper.py
index ed845feba..737b4290a 100644
--- a/src/transformers/models/whisper/modeling_whisper.py
+++ b/src/transformers/models/whisper/modeling_whisper.py
@@ -36,7 +36,7 @@ from ...modeling_outputs import (
 from ...modeling_utils import PreTrainedModel
 from ...utils import add_start_docstrings, add_start_docstrings_to_model_forward, logging, replace_return_docstrings
 from .configuration_whisper import WhisperConfig
-from .tokenization_whisper import TASK_IDS, TO_LANGUAGE_CODE
+from .tokenization_whisper import TASK_IDS, _get_language_token


 logger = logging.get_logger(__name__)
@@ -1516,7 +1516,7 @@ class WhisperForConditionalGeneration(WhisperPreTrainedModel):
             task (`bool`, *optional*):
                 Task to use for generation, either "translate" or "transcribe". The `model.config.forced_decoder_ids`
                 will be updated accordingly.
-            language (`bool`, *optional*):
+            language (`str`, *optional*):
                 Language token to use for generation, can be either in the form of `<|en|>`, `en` or `english`. You can
                 find all the possible language tokens in the `model.generation_config.lang_to_id` dictionary.
             is_multilingual (`bool`, *optional*):
@@ -1568,16 +1568,8 @@ class WhisperForConditionalGeneration(WhisperPreTrainedModel):

         forced_decoder_ids = []
         if task is not None or language is not None:
-            if hasattr(generation_config, "language"):
-                if generation_config.language in generation_config.lang_to_id.keys():
-                    language_token = generation_config.language
-                elif generation_config.language in TO_LANGUAGE_CODE.keys():
-                    language_token = f"<|{TO_LANGUAGE_CODE[generation_config.language]}|>"
-                else:
-                    raise ValueError(
-                        f"Unsupported language: {self.language}. Language should be one of:"
-                        f" {list(TO_LANGUAGE_CODE.keys()) if generation_config.language in TO_LANGUAGE_CODE.keys() else list(TO_LANGUAGE_CODE.values())}."
-                    )
+            if getattr(generation_config, "language", None) is not None:
+                language_token = _get_language_token(generation_config.language, generation_config.lang_to_id)
                 forced_decoder_ids.append((1, generation_config.lang_to_id[language_token]))
             else:
                 forced_decoder_ids.append((1, None))  # automatically detect the language
diff --git a/src/transformers/models/whisper/tokenization_whisper.py b/src/transformers/models/whisper/tokenization_whisper.py
index 24eb72a0b..17ef05c24 100644
--- a/src/transformers/models/whisper/tokenization_whisper.py
+++ b/src/transformers/models/whisper/tokenization_whisper.py
@@ -15,7 +15,7 @@
 """Tokenization classes for Whisper."""
 import json
 import os
-from typing import List, Optional, Tuple, Union
+from typing import Dict, List, Optional, Tuple, Union

 import numpy as np
 import regex as re
@@ -211,6 +211,29 @@ TO_LANGUAGE_CODE = {
 TASK_IDS = ["translate", "transcribe"]


+def _get_language_token(language: str, lang_to_id: Dict[str, int]) -> str:
+    """
+    Returns the language token (e.g. `<|en|>`) for a `language` given as a language token (`<|en|>`), a language code
+    (`en`) or a language name (`english`), regardless of its casing. `lang_to_id` holds the language tokens of the model.
+    """
+    if language in lang_to_id:
+        return language
+
+    language = language.lower()
+    if language in lang_to_id:
+        return language
+    if language in TO_LANGUAGE_CODE:
+        return f"<|{TO_LANGUAGE_CODE[language]}|>"
+    if language in TO_LANGUAGE_CODE.values():
+        return f"<|{language}|>"
+
+    is_language_code = len(language) == 2
+    raise ValueError(
+        f"Unsupported language: {language}. Language should be one of:"
+        f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
+    )
+
+
 class WhisperTokenizer(PreTrainedTokenizer):
     """
     Construct a Whisper tokenizer.
All done! ✨ 🍰 ✨
18 files would be left unchanged.
/usr/bin/bash: line 1: ruff: command not found
de [(1, 2), (2, 5), (3, 7)]
DE [(1, 2), (2, 5), (3, 7)]
<|de|> [(1, 2), (2, 5), (3, 7)]
German [(1, 2), (2, 5), (3, 7)]
None [(1, None), (2, 5), (3, 7)]
xx Unsupported language: xx. Language should be one of: ['en',

~~~

**Assistant**

~~~
That collection error is in a file I haven't touched. I'll run the other test files directly.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_flax_whisper.py tests/models/whisper/test_tokenization_whisper.py tests/models/whisper/test_processor_whisper.py -q 2>&1 | grep -v \"^E\\|Warn\" | tail -30; python -m pytest tests/models/whisper/test_modeling_whisper.py -q -k \"language\" 2>&1 | tail -2; grep -rn \"modeling_whisper import\" src tests | head; rm /tmp/fx.py; git status --short",
 "timeout_s": 1500
}
~~~

**Result 18**

~~~
exit code 0, 103.9s
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_and_load_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_pretrained
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_sentencepiece_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_slow_from_fast_and_reload_fast
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_saving_tokenizer_trainer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sentencepiece_tokenize_and_convert_tokens_to_string
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sentencepiece_tokenize_and_decode
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_separate_tokenizers
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sequence_ids
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_initialization
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_initialization_with_non_empty_additional_special_tokens
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_map_equal
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_mask
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_mask_input_pairs
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_subword_regularization_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_token_type_ids
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenization_python_rust_equals
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenize_special_tokens
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizer_fast_store_full_signature
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizer_mismatch_warning
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizer_slow_store_full_signature
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizers_common_ids_setters
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizers_common_properties
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizers_special_tokens_properties_unset_0
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_tokenizers_special_tokens_properties_unset_1
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_training_new_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_training_new_tokenizer_with_special_tokens_change
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_truncation_side_in_kwargs
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_vocab_size
87 failed, 127 passed, 117 skipped, 119 warnings, 8 errors in 63.25s (0:01:03)
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
3 passed, 189 deselected, 3 warnings in 13.52s
src/transformers/models/whisper/__init__.py:101:        from .modeling_whisper import (
tests/models/whisper/test_modeling_whisper.py:52:    from transformers.models.whisper.modeling_whisper import WhisperDecoder, WhisperEncoder
 M src/transformers/models/whisper/modeling_flax_whisper.py
 M src/transformers/models/whisper/modeling_whisper.py
 M src/transformers/models/whisper/tokenization_whisper.py
 M tests/models/whisper/test_modeling_flax_whisper.py
 M tests/models/whisper/test_modeling_whisper.py

~~~

**Assistant**

~~~
The tokenizer failures are probably caused by the tests downloading `whisper-tiny`. I'll confirm that, and check that nothing in the modeling tests failed.
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/whisper/test_modeling_whisper.py -q 2>&1 | tail -4; python -m pytest tests/models/whisper/test_tokenization_whisper.py tests/models/whisper/test_processor_whisper.py -q --tb=line 2>&1 | grep -E \"^(E|/|.*Error)\" | sed 's/^[^ ]* //' | cut -c1-160 | sort | uniq -c | sort -rn | head; python -m pytest tests/models/whisper/test_tokenization_whisper.py tests/models/whisper/test_processor_whisper.py -q --tb=no 2>&1 | grep -E \"^ERROR|FAILED.*(processor|Multi)\" | head -20",
 "timeout_s": 1500
}
~~~

**Result 19**

~~~
exit code 0, 64.4s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_feature_extraction
1 failed, 127 passed, 64 skipped, 32 warnings in 32.84s
     86 OSError: Can't load tokenizer for 'openai/whisper-tiny'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local di
      8   OSError: Can't load tokenizer for 'openai/whisper-small.en'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a lo
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_vocab_size
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_special
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_equivalence
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_decode_ignores_language_codes
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_set_prefix_tokens
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_offset_decoding
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding_decoding
      1 tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding_decoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_offset_decoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_set_prefix_tokens
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_decode_ignores_language_codes
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_equivalence
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_special
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_vocab_size

~~~

#### 20. bash

~~~
cd /testbed; python -m pytest tests/models/whisper/test_modeling_whisper.py -q -k test_pipeline_feature_extraction 2>&1 | grep -E "Error" | cut -c1-250| tail -5
~~~

**Result 20**

~~~
exit code 0, 12.9s
                raise ValueError(
>           raise EnvironmentError(
E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-WhisperModel'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-
src/transformers/tokenization_utils_base.py:1796: OSError

~~~

**Assistant**

~~~
`model.generate(input_features, language="de")` now works for Whisper, and so do the other forms the docstring promises.

**The cause:** `generate` only recognised language tokens (`<|de|>`) and lowercase names (`german`). A code like `de` was treated as unsupported, and building that error message then crashed because it read `self.language`, which the model doesn't have.

**The fix:**
- **Shared rule:** a new helper, `_get_language_token` in `tokenization_whisper.py`, accepts a token, code, name or alias in any letter case. This matches how the Whisper tokenizers treat names and codes.
- **Error message:** an unsupported language now gives a readable `ValueError`. It lists codes if you passed a two-letter code, and names otherwise.
- **PyTorch:** `generate` uses the helper. `generation_config.language = None` now means "detect the language" instead of crashing, and the docstring gives the type as `str` rather than `bool`.
- **Flax:** `generate` only accepted the exact token, so it now uses the same helper. The TensorFlow model has no `language` argument, so I left it alone.

**Testing:**
- **PyTorch:** my new tests failed before the fix and pass now. In the PyTorch model tests, 127 passed and 1 failed, because that test needs to download a tokenizer.
- **Tokenizer and processor:** most of these tests couldn't run, because they download `openai/whisper-tiny` or `whisper-small.en` and there is no network here.
- **Feature extraction:** this test file fails to load with a unittest error (`_testMethodName`) and I didn't look into it; the change doesn't touch that code.
- **Flax:** it isn't installed here, so the Flax test I added was skipped. I ran only the Flax `generate` method against a stand-in base class, and it gave the right language IDs. Run that test somewhere Flax is installed.

I haven't run the issue's exact script, since it needs the real checkpoint and dataset.
~~~

Session completed.
