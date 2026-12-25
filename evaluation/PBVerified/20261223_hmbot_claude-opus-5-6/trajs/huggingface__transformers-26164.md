# huggingface__transformers-26164

Local evaluation result: unresolved.

Submitted patch SHA-256: `aa709623460e9b6edeec290b7184be28f3c9a8a998d10dfc05046504d2f18c54`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; python -c 'import transformers; print(transformers.__file__)'; grep -n "prompt_ids\|max_new_tokens\|max_length\|max_target_positions" -r src/transformers/models/whisper/modeling_whisper.py src/transformers/models/whisper/modeling_tf_whisper.py src/transformers/models/whisper/modeling_flax_whisper.py src/transformers/pipelines/automatic_speech_recognition.py; grep -n "prompt_ids\|max_new_tokens" -r tests/models/whisper tests/pipelines/*speech_rec*; grep -rn "prompt_ids" docs src --include=*.md --include=*.py -l
~~~

#### 2. bash

~~~
cd /testbed; n=$(grep -n "    def generate" src/transformers/models/whisper/modeling_whisper.py | head -1 | cut -d: -f1); sed -n "$n,$((n+300))p" src/transformers/models/whisper/modeling_whisper.py
~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -8 -- src/transformers/models/whisper/modeling_whisper.py; git log --oneline -S"prompt_ids" -- tests/models/whisper; grep -n "prompt" -B3 -A45 tests/models/whisper/test_modeling_whisper.py | sed -n 1,330p
~~~

**Result 1**

~~~
exit code 0, 6.5s
 M setup.py
7c63e6fc8 [`PEFT`] Fix PEFT + gradient checkpointing (#25846)
ac957f69c [Whisper Tokenizer] Encode timestamps (#26054)
6d49b9dcb Fix eval accumulation when `accelerate` > 0.20.3 (#26060)
/testbed/src/transformers/__init__.py
src/transformers/models/whisper/modeling_whisper.py:978:        self.max_target_positions = config.max_target_positions
src/transformers/models/whisper/modeling_whisper.py:983:        self.embed_positions = WhisperPositionalEmbedding(self.max_target_positions, config.d_model)
src/transformers/models/whisper/modeling_whisper.py:1539:        prompt_ids: Optional[torch.Tensor] = None,
src/transformers/models/whisper/modeling_whisper.py:1587:                Whether to continue running the while loop until max_length (needed for ZeRO stage 3)
src/transformers/models/whisper/modeling_whisper.py:1598:            prompt_ids (`torch.Tensor`, *optional*):
src/transformers/models/whisper/modeling_whisper.py:1599:                Rank-1 tensor of token IDs created by passing text to [`~WhisperProcessor.get_prompt_ids`] that is
src/transformers/models/whisper/modeling_whisper.py:1678:        if task is not None or language is not None or (forced_decoder_ids is None and prompt_ids is not None):
src/transformers/models/whisper/modeling_whisper.py:1713:        if prompt_ids is not None:
src/transformers/models/whisper/modeling_whisper.py:1716:                    "When specifying `prompt_ids`, you cannot also specify `decoder_start_token_id` as it gets overwritten."
src/transformers/models/whisper/modeling_whisper.py:1718:            prompt_ids = prompt_ids.tolist()
src/transformers/models/whisper/modeling_whisper.py:1719:            decoder_start_token_id, *text_prompt_ids = prompt_ids
src/transformers/models/whisper/modeling_whisper.py:1722:            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
src/transformers/models/whisper/modeling_whisper.py:1726:            # If the user passes `max_new_tokens`, increase its number to account for the prompt
src/transformers/models/whisper/modeling_whisper.py:1727:            if kwargs.get("max_new_tokens", None) is not None:
src/transformers/models/whisper/modeling_whisper.py:1728:                kwargs["max_new_tokens"] += len(text_prompt_ids)
src/transformers/models/whisper/modeling_whisper.py:1735:                *text_prompt_ids,
src/transformers/models/whisper/modeling_tf_whisper.py:743:        self.max_target_positions = config.max_target_positions
src/transformers/models/whisper/modeling_tf_whisper.py:754:            self.max_target_positions, config.d_model, name="embed_positions"
src/transformers/models/whisper/modeling_tf_whisper.py:1340:        prompt_ids: Optional[tf.Tensor] = None,
src/transformers/models/whisper/modeling_tf_whisper.py:1388:            prompt_ids (`tf.Tensor`, *optional*):
src/transformers/models/whisper/modeling_tf_whisper.py:1389:                Rank-1 tensor of token IDs created by passing text to [`~WhisperProcessor.get_prompt_ids`] that is
src/transformers/models/whisper/modeling_tf_whisper.py:1457:        if task is not None or language is not None or (forced_decoder_ids is None and prompt_ids is not None):
src/transformers/models/whisper/modeling_tf_whisper.py:1492:        if prompt_ids is not None:
src/transformers/models/whisper/modeling_tf_whisper.py:1495:                    "When specifying `prompt_ids`, you cannot also specify `decoder_start_token_id` as it gets overwritten."
src/transformers/models/whisper/modeling_tf_whisper.py:1497:            prompt_ids = prompt_ids.tolist()
src/transformers/models/whisper/modeling_tf_whisper.py:1498:            decoder_start_token_id, *text_prompt_ids = prompt_ids
src/transformers/models/whisper/modeling_tf_whisper.py:1501:            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
src/transformers/models/whisper/modeling_tf_whisper.py:1506:            specified_max_length = kwargs.pop("max_new_tokens", None) or kwargs.pop("max_length", None)
src/transformers/models/whisper/modeling_tf_whisper.py:1507:            default_max_length = generation_config.max_new_tokens or generation_config.max_length
src/transformers/models/whisper/modeling_tf_whisper.py:1508:            non_prompt_max_length = specified_max_length or default_max_length
src/transformers/models/whisper/modeling_tf_whisper.py:1509:            kwargs["max_new_tokens"] = non_prompt_max_length + len(text_prompt_ids)
src/transformers/models/whisper/modeling_tf_whisper.py:1516:                *text_prompt_ids,
src/transformers/models/whisper/modeling_flax_whisper.py:166:            auto-regressive decoding. Pre-computed key and value hidden-states are of shape *[batch_size, max_length]*.
src/transformers/models/whisper/modeling_flax_whisper.py:209:                jnp.ones((1, self.config.max_target_positions), dtype="bool"), dtype="bool"
src/transformers/models/whisper/modeling_flax_whisper.py:315:            *batch_dims, max_length, num_heads, depth_per_head = cached_key.value.shape
src/transformers/models/whisper/modeling_flax_whisper.py:329:                jnp.arange(max_length) < cur_index + num_updated_cache_vectors,
src/transformers/models/whisper/modeling_flax_whisper.py:330:                tuple(batch_dims) + (1, num_updated_cache_vectors, max_length),
src/transformers/models/whisper/modeling_flax_whisper.py:716:        self.embed_positions = nn.Embed(self.config.max_target_positions, self.config.d_model, dtype=self.dtype)
src/transformers/models/whisper/modeling_flax_whisper.py:898:    def init_cache(self, batch_size, max_length, encoder_outputs):
src/transformers/models/whisper/modeling_flax_whisper.py:903:            max_length (`int`):
src/transformers/models/whisper/modeling_flax_whisper.py:913:        decoder_input_ids = jnp.ones((batch_size, max_length), dtype="i4")
src/transformers/models/whisper/modeling_flax_whisper.py:1450:        max_length,
src/transformers/models/whisper/modeling_flax_whisper.py:1459:        past_key_values = self.init_cache(batch_size, max_length, encoder_outputs)
src/transformers/models/whisper/modeling_flax_whisper.py:1463:        extended_attention_mask = jnp.ones((batch_size, max_length), dtype="i4")
src/transformers/pipelines/automatic_speech_recognition.py:344:            max_new_tokens (`int`, *optional*):
src/transformers/pipelines/automatic_speech_recognition.py:367:        max_new_tokens=None,
src/transformers/pipelines/automatic_speech_recognition.py:384:        if max_new_tokens is not None:
src/transformers/pipelines/automatic_speech_recognition.py:385:            forward_params["generate_kwargs"]["max_new_tokens"] = max_new_tokens
src/transformers/pipelines/automatic_speech_recognition.py:387:            if max_new_tokens is not None and "max_new_tokens" in generate_kwargs:
src/transformers/pipelines/automatic_speech_recognition.py:389:                    "`max_new_tokens` is defined both as an argument and inside `generate_kwargs` argument, please use"
tests/models/whisper/test_modeling_flax_whisper.py:538:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:555:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:562:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="en", task="transcribe")
tests/models/whisper/test_modeling_flax_whisper.py:573:        model.config.forced_decoder_ids = processor.get_decoder_prompt_ids(language="ja", task="translate")
tests/models/whisper/test_tokenization_whisper.py:197:    def test_skip_special_tokens_skips_prompt_ids(self):
tests/models/whisper/test_tokenization_whisper.py:248:    def test_fast_tokenizer_get_prompt_ids(self):
tests/models/whisper/test_tokenization_whisper.py:253:        tokenizer_prompt_ids = tokenizer.get_prompt_ids(prompt)
tests/models/whisper/test_tokenization_whisper.py:254:        fast_tokenizer_prompt_ids = rust_tokenizer.get_prompt_ids(prompt)
tests/models/whisper/test_tokenization_whisper.py:256:        self.assertListEqual(tokenizer_prompt_ids.tolist(), fast_tokenizer_prompt_ids.tolist())
tests/models/whisper/test_processor_whisper.py:138:    def test_get_decoder_prompt_ids(self):
tests/models/whisper/test_processor_whisper.py:143:        forced_decoder_ids = processor.get_decoder_prompt_ids(task="transcribe", no_timestamps=True)
tests/models/whisper/test_processor_whisper.py:152:    def test_get_prompt_ids(self):
tests/models/whisper/test_processor_whisper.py:154:        prompt_ids = processor.get_prompt_ids("Mr. Quilter")
tests/models/whisper/test_processor_whisper.py:155:        decoded_prompt = processor.tokenizer.decode(prompt_ids)
tests/models/whisper/test_processor_whisper.py:157:        self.assertListEqual(prompt_ids.tolist(), [50360, 1770, 13, 2264, 346, 353])
tests/models/whisper/test_processor_whisper.py:160:    def test_empty_get_prompt_ids(self):
tests/models/whisper/test_processor_whisper.py:162:        prompt_ids = processor.get_prompt_ids("")
tests/models/whisper/test_processor_whisper.py:163:        decoded_prompt = processor.tokenizer.decode(prompt_ids)
tests/models/whisper/test_processor_whisper.py:165:        self.assertListEqual(prompt_ids.tolist(), [50360, 220])
tests/models/whisper/test_processor_whisper.py:168:    def test_get_prompt_ids_with_special_tokens(self):
tests/models/whisper/test_processor_whisper.py:173:                processor.get_prompt_ids(prompt)
tests/models/whisper/test_modeling_tf_whisper.py:642:    def test_generate_with_prompt_ids_and_task_and_language(self):
tests/models/whisper/test_modeling_tf_whisper.py:646:        prompt_ids = np.arange(5)
tests/models/whisper/test_modeling_tf_whisper.py:654:        output = model.generate(input_features, max_new_tokens=5, task=task, language=language, prompt_ids=prompt_ids)
tests/models/whisper/test_modeling_tf_whisper.py:657:            *prompt_ids.tolist(),
tests/models/whisper/test_modeling_tf_whisper.py:665:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
tests/models/whisper/test_modeling_tf_whisper.py:669:        prompt_ids = np.asarray(range(5))
tests/models/whisper/test_modeling_tf_whisper.py:673:            input_features, max_new_tokens=5, forced_decoder_ids=forced_decoder_ids, prompt_ids=prompt_ids
tests/models/whisper/test_modeling_tf_whisper.py:677:            *prompt_ids.tolist(),
tests/models/whisper/test_modeling_whisper.py:1036:    def test_generate_with_prompt_ids_and_task_and_language(self):
tests/models/whisper/test_modeling_whisper.py:1040:        prompt_ids = np.arange(5)
tests/models/whisper/test_modeling_whisper.py:1048:        output = model.generate(input_features, max_new_tokens=5, task=task, language=language, prompt_ids=prompt_ids)
tests/models/whisper/test_modeling_whisper.py:1051:            *prompt_ids.tolist(),
tests/models/whisper/test_modeling_whisper.py:1059:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
tests/models/whisper/test_modeling_whisper.py:1063:        prompt_ids = np.asarray(range(5))
tests/models/whisper/test_modeling_whisper.py:1067:            input_features, max_new_tokens=5, forced_decoder_ids=forced_decoder_ids, prompt_ids=prompt_ids
tests/models/whisper/test_modeling_whisper.py:1071:            *prompt_ids.tolist(),
tests/models/whisper/test_modeling_whisper.py:1525:    def test_generate_with_prompt_ids(self):
tests/models/whisper/test_modeling_whisper.py:1533:        prompt_ids = processor.get_prompt_ids("Leighton")
tests/models/whisper/test_modeling_whisper.py:1534:        output_with_prompt = model.generate(input_features, prompt_ids=prompt_ids)
tests/models/whisper/test_modeling_whisper.py:1542:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
tests/models/whisper/test_modeling_whisper.py:1552:        prompt_ids = processor.get_prompt_ids(prompt)
tests/models/whisper/test_modeling_whisper.py:1554:        output = model.generate(input_features, task=task, language=language, prompt_ids=prompt_ids)
tests/models/whisper/test_modeling_whisper.py:1561:    def test_generate_with_prompt_ids_and_no_non_prompt_forced_decoder_ids(self):
tests/models/whisper/test_modeling_whisper.py:1568:        prompt_ids = processor.get_prompt_ids(prompt)
tests/models/whisper/test_modeling_whisper.py:1573:        output = model.generate(input_features, prompt_ids=prompt_ids, return_timestamps=True)
tests/pipelines/test_pipelines_automatic_speech_recognition.py:200:        output = speech_recognizer(waveform, max_new_tokens=10, generate_kwargs={"num_beams": 2})
tests/pipelines/test_pipelines_automatic_speech_recognition.py:313:        pipe.model.config.forced_decoder_ids = pipe.tokenizer.get_decoder_prompt_ids(language="en", task="transcribe")
src/transformers/models/whisper/modeling_whisper.py
src/transformers/models/whisper/modeling_tf_whisper.py
src/transformers/models/whisper/tokenization_whisper_fast.py
src/transformers/models/whisper/tokenization_whisper.py
src/transformers/models/whisper/processing_whisper.py
src/transformers/models/musicgen/processing_musicgen.py
src/transformers/models/mvp/modeling_mvp.py
src/transformers/generation/utils.py
src/transformers/generation/logits_process.py

~~~

**Result 2**

~~~
exit code 0, 0.5s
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
        prompt_ids: Optional[torch.Tensor] = None,
        return_token_timestamps=None,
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
            task (`str`, *optional*):
                Task to use for generation, either "translate" or "transcribe". The `model.config.forced_decoder_ids`
                will be updated accordingly.
            language (`str`, *optional*):
                Language token to use for generation, can be either in the form of `<|en|>`, `en` or `english`. You can
                find all the possible language tokens in the `model.generation_config.lang_to_id` dictionary.
            is_multilingual (`bool`, *optional*):
                Whether or not the model is multilingual.
            prompt_ids (`torch.Tensor`, *optional*):
                Rank-1 tensor of token IDs created by passing text to [`~WhisperProcessor.get_prompt_ids`] that is
                provided as a prompt to each chunk. This can be used to provide or "prompt-engineer" a context for
                transcription, e.g. custom vocabularies or proper nouns to make it more likely to predict those words
                correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.
            return_token_timestamps (`bool`, *optional*):
                Whether to return token-level timestamps with the text. This can be used with or without the
                `return_timestamps` option. To get word-level timestamps, use the tokenizer to group the tokens into
                words.
            kwargs (`Dict[str, Any]`, *optional*):
                Ad hoc parametrization of `generate_config` and/or additional model-specific kwargs that will be
                forwarded to the `forward` function of the model. If the model is an encoder-decoder model, encoder
                specific kwargs should not be prefixed and decoder specific kwargs should be prefixed with *decoder_*.


...[1287 characters omitted]...
_timestamps_token_id"):
                raise ValueError(
                    "You are trying to return timestamps, but the generation config is not properly set."
                    "Make sure to initialize the generation config with the correct attributes that are needed such as `no_timestamps_token_id`."
                    "For more details on how to generate the approtiate config, refer to https://github.com/huggingface/transformers/issues/21878#issuecomment-1451902363"
                )

            generation_config.return_timestamps = return_timestamps
        else:
            generation_config.return_timestamps = False

        if language is not None:
            if not hasattr(generation_config, "lang_to_id"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `language` argument"
                    "to `generate`. Either set the language using the `forced_decoder_ids` in the model config, "
                    "or update the generation config as per the instructions https://github.com/huggingface/transformers/issues/25084#issuecomment-1664398224"
                )
            language = language.lower()
            generation_config.language = language
        if task is not None:
            if not hasattr(generation_config, "task_to_id"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `task` argument"
                    "to `generate`. Either set the task using the `forced_decoder_ids` in the model config, "
                    "or update the generation config as per the instructions https://github.com/huggingface/transformers/issues/25084#issuecomment-1664398224"
                )
            generation_config.task = task

        forced_decoder_ids = None

        # Legacy code for backward compatibility
        if hasattr(self.config, "forced_decoder_ids") and self.config.forced_decoder_ids is not None:
            forced_decoder_ids = self.config.forced_decoder_ids
        elif (
            hasattr(self.generation_config, "forced_decoder_ids")
            and self.generation_config.forced_decoder_ids is not None
        ):
            forced_decoder_ids = self.generation_config.forced_decoder_ids
        else:
            forced_decoder_ids = kwargs.get("forced_decoder_ids", None)

        if task is not None or language is not None or (forced_decoder_ids is None and prompt_ids is not None):
            forced_decoder_ids = []
            if hasattr(generation_config, "language"):
                if generation_config.language in generation_config.lang_to_id.keys():
                    language_token = generation_config.language
                elif generation_config.language in TO_LANGUAGE_CODE.keys():
                    language_token = f"<|{TO_LANGUAGE_CODE[generation_config.language]}|>"
                elif generation_config.language in TO_LANGUAGE_CODE.values():
                    language_token = f"<|{generation_config.language}|>"
                else:
                    is_language_code = len(generation_config.language) == 2
                    raise ValueError(
                        f"Unsupported language: {generation_config.language}. Language should be one of:"
                        f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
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
            elif hasattr(generation_config, "task_to_id"):
                forced_decoder_ids.append((2, generation_config.task_to_id["transcribe"]))  # defaults to transcribe
            if hasattr(generation_config, "no_timestamps_token_id") and not generation_config.return_timestamps:
                idx = forced_decoder_ids[-1][0] + 1 if forced_decoder_ids else 1
                forced_decoder_ids.append((idx, generation_config.no_timestamps_token_id))

        if forced_decoder_ids is not None:
            generation_config.forced_decoder_ids = forced_decoder_ids

        if prompt_ids is not None:
            if kwargs.get("decoder_start_token_id") is not None:
                raise ValueError(
                    "When specifying `prompt_ids`, you cannot also specify `decoder_start_token_id` as it gets overwritten."
                )
            prompt_ids = prompt_ids.tolist()
            decoder_start_token_id, *text_prompt_ids = prompt_ids
            # Slicing the text prompt ids in a manner consistent with the OpenAI implementation
            # to accomodate context space for the prefix (see https://github.com/openai/whisper/blob/c09a7ae299c4c34c5839a76380ae407e7d785914/whisper/decoding.py#L599)
            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
            # Set the decoder_start_token_id to <|startofprev|>
            kwargs.update({"decoder_start_token_id": decoder_start_token_id})

            # If the user passes `max_new_tokens`, increase its number to account for the prompt
            if kwargs.get("max_new_tokens", None) is not None:
                kwargs["max_new_tokens"] += len(text_prompt_ids)

            # Reformat the forced_decoder_ids to incorporate the prompt
            non_prompt_forced_decoder_ids = (
                kwargs.pop("forced_decoder_ids", None) or generation_config.forced_decoder_ids
            )
            forced_decoder_ids = [
                *text_prompt_ids,
                generation_config.decoder_start_token_id,
                *[token for _rank, token in non_prompt_forced_decoder_ids],
            ]
            forced_decoder_ids = [(rank + 1, token) for rank, token in enumerate(forced_decoder_ids)]
            generation_config.forced_decoder_ids = forced_decoder_ids

        if generation_config.return_timestamps:
            logits_processor = [WhisperTimeStampLogitsProcessor(generation_config)]

        if return_token_timestamps:
            kwargs["output_attentions"] = True
            kwargs["return_dict_in_generate"] = True

            if getattr(generation_config, "task", None) == "translate":
                logger.warning("Token-level timestamps may not be reliable for task 'translate'.")
            if not hasattr(generation_config, "alignment_heads"):
                raise ValueError(
                    "Model generation config has no `alignment_heads`, token-level timestamps not available. "
                    "See https://gist.github.com/hollance/42e32852f24243b748ae6bc1f985b13a on how to add this property to the generation config."
                )

        outputs = super().generate(
            inputs,
            generation_config,
            logits_processor,
            stopping_criteria,
            prefix_allowed_tokens_fn,
            synced_gpus,
            **kwargs,
        )

        if return_token_timestamps and hasattr(generation_config, "alignment_heads"):
            outputs["token_timestamps"] = self._extract_token_timestamps(outputs, generation_config.alignment_heads)

        return outputs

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

    @staticmethod
    def _reorder_cache(past_key_values, beam_idx):
        reordered_past = ()
        for layer_past in past_key_values:
            reordered_past += (tuple(past_state.index_select(0, beam_idx) for past_state in layer_past),)
        return reordered_past

    def _extract_token_timestamps(self, generate_outputs, alignment_heads, time_precision=0.02):
        """
        Calculates token-level timestamps using the encoder-decoder cross-attentions and dynamic time-warping (DTW) to
        map each output token to a position in the input audio.

        Returns:
            tensor containing the timestamps in seconds for each predicted token
        """
        # Create a list with `decoder_layers` elements, each a tensor of shape
        # (batch size, attention_heads, output length, input length).
        cross_attentions = []
        for i in range(self.config.decoder_layers):
            cross_attentions.append(torch.cat([x[i] for x in generate_outputs.cross_attentions], dim=2))

        # Select specific cross-attention layers and heads. This is a tensor
        # of shape (batch size, num selected, output length, input length).
        weights = torch.stack([cross_attentions[l][:, h] for l, h in alignment_heads])
        weights = weights.permute([1, 0, 2, 3])

        # Normalize and smoothen the weights.
        std, mean = torch.std_mean(weights, dim=-2, keepdim=True, unbiased=False)
        weights = (weights - mean) / std
        weights = _median_filter(weights, self.config.median_filter_width)

        # Average the different cross-attention heads.
        matrix = weights.mean(dim=1)

        timestamps = torch.zeros_like(generate_outputs.sequences, dtype=torch.float32)

~~~

**Result 3**

~~~
exit code 0, 1.3s
d6bf08f7f [`resize_embedding`] Introduce `pad_to_multiple_of` and guidance (#25088)
fdd81aea1 [Whisper] Better error message for outdated generation config (#25298)
1f6f32c24 Removing unnecessary `device=device` in modeling_llama.py (#24696)
2642d8d04 Docs: add `kwargs` type to fix formatting (#24733)
f614b6e39 Whisper: fix prompted max length (#24666)
1fd52e6e6 Fix annotations (#24571)
8e5d1619b Clean load keys (#24505)
850cf4af0 Compute `dropout_probability` only in training mode (#24486)
2898fd396 Fix some `TFWhisperModelIntegrationTests` (#24428)
7adce8b53 fix: Replace `add_prefix_space` in `get_prompt_ids` with manual space for FastTokenizer compatibility (#23796)
2acedf472 feat: Whisper prompting (#22496)
2840272c5 add flax whisper implementation (#20479)
6f3faf386 [WHISPER] Small patch (#21307)
74fb524e2 [Whisper] Fix decoder ids methods (#20599)
e3f028f3a Add TF whisper (#19378)
45e14038f Add WhisperModel to transformers (#19166)
1033-            encoder_last_hidden_state = model(**input_dict).encoder_last_hidden_state
1034-            self.assertTrue(encoder_last_hidden_state.shape, (13, 30, 16))
1035-
1036:    def test_generate_with_prompt_ids_and_task_and_language(self):
1037-        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
1038-        model = WhisperForConditionalGeneration(config).eval().to(torch_device)
1039-        input_features = input_dict["input_features"]
1040:        prompt_ids = np.arange(5)
1041-        language = "<|de|>"
1042-        task = "translate"
1043-        lang_id = 6
1044-        task_id = 7
1045-        model.generation_config.__setattr__("lang_to_id", {language: lang_id})
1046-        model.generation_config.__setattr__("task_to_id", {task: task_id})
1047-
1048:        output = model.generate(input_features, max_new_tokens=5, task=task, language=language, prompt_ids=prompt_ids)
1049-
1050-        expected_output_start = [
1051:            *prompt_ids.tolist(),
1052-            model.generation_config.decoder_start_token_id,
1053-            lang_id,
1054-            task_id,
1055-        ]
1056-        for row in output.tolist():
1057-            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)
1058-
1059:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
1060-        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
1061-        model = WhisperForConditionalGeneration(config).eval().to(torch_device)
1062-        input_features = input_dict["input_features"]
1063:        prompt_ids = np.asarray(range(5))
1064-        forced_decoder_ids = [(1, 6), (2, 7), (3, 8)]
1065-
1066-        output = model.generate(
1067:            input_features, max_new_tokens=5, forced_decoder_ids=forced_decoder_ids, prompt_ids=prompt_ids
1068-        )
1069-
1070-        expected_output_start = [
1071:            *prompt_ids.tolist(),
1072-            model.generation_config.decoder_start_token_id,
1073-            *[token for _rank, token in forced_decoder_ids],
1074-        ]
1075-        for row in output.tolist():
1076-            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)
1077-
1078-
1079-@require_torch
1080-@require_torchaudio
1081-class WhisperModelIntegrationTests(unittest.TestCase):
1082-    @cached_property
1083-    def default_processor(self):
1084-        return WhisperProcessor.from_pretrained("openai/whisper-base")
1085-
1086-    def _load_datasamples(self, num_samples):
1087-        ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
1088-        # automatic decoding with librispeech
1089-        speech_samples = ds.sort("id").select(range(num_samples))[:num_samples]["audio"]
1090-
1091-        return [x["array"] for x in speech_samples]
1092-
1093-    @slow
1094-    def test_tiny_logits_librispeech(self):
1095-        torch_device = "cpu"
1096-        set_seed(0)
1097-        model = WhisperModel.from_pretrained("openai/whisper-tiny")
1098-        model.to(torch_device)
1099-        input_speech = self._load_datasamples(1)
1100-        feature_extractor = WhisperFeatureExtractor()
1101-        input_features = feature_extractor(input_speech, return_tensors="pt").input_features
1102-
1103-        with torch.no_grad():
1104-            logits = model(
1105-                input_features,
1106-                decoder_input_ids=torch.tensor([[50258, 50259, 50359]]),
1107-                output_hidden_states=False,
1108-                output_attentions=False,
1109-                return_dict=False,
1110-                use_cache=False,
1111-            )
1112-
1113-        # fmt: off
1114-        EXPECTED_LOGITS = torch.tensor(
1115-            [
1116-                2.9892, -6.7607, 5.7348, 3.6096, 0.2152, -5.7321, 4.8855, -1.6407,
--
1522-        self.assertTrue(torch.allclose(logits[0][0, 0, :30].cpu(), EXPECTED_LOGITS, atol=1e-4))
1523-
1524-    @slow
1525:    def test_generate_with_prompt_ids(self):
1526-        processor = WhisperProcessor.from_pretrained("openai/whisper-tiny")
1527-        model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny")
1528-        model.to(torch_device)
1529-        input_speech = self._load_datasamples(4)[-1:]
1530-        input_features = processor(input_speech, return_tensors="pt").input_features.to(torch_device)
1531-
1532:        output_without_prompt = model.generate(input_features)
1533:        prompt_ids = processor.get_prompt_ids("Leighton")
1534:        output_with_prompt = model.generate(input_features, prompt_ids=prompt_ids)
1535-
1536:        expected_without_prompt = "<|startoftranscript|><|en|><|transcribe|><|notimestamps|> He has grave doubts whether Sir Frederick Layton's work is really Greek after all and can discover in it but little of Rocky Ithaca.<|endoftext|>"
1537:        expected_with_prompt = "<|startofprev|> Leighton<|startoftranscript|><|en|><|transcribe|><|notimestamps|> He has grave doubts whether Sir Frederick Leighton's work is really Greek after all and can discover in it but little of Rocky Ithaca.<|endoftext|>"
1538:        self.assertEqual(processor.decode(output_without_prompt[0]), expected_without_prompt)
1539:        self.assertEqual(processor.decode(output_with_prompt[0]), expected_with_prompt)
1540-
1541-    @slow
1542:    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
1543-        processor = WhisperProcessor.from_pretrained("openai/whisper-tiny")
1544-        model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny")
1545-        model.to(torch_device)
1546-        input_speech = self._load_datasamples(1)
1547-        input_features = processor(input_speech, return_tensors="pt").input_features.to(torch_device)
1548-        task = "translate"
1549-        language = "de"
1550-        expected_tokens = [f"<|{task}|>", f"<|{language}|>"]
1551:        prompt = "test prompt"
1552:        prompt_ids = processor.get_prompt_ids(prompt)
1553-
1554:        output = model.generate(input_features, task=task, language=language, prompt_ids=prompt_ids)
1555-        text = processor.decode(output[0])
1556-
1557:        self.assertTrue(prompt in text)
1558-        self.assertTrue(all(token in text for token in expected_tokens))
1559-
1560-    @slow
1561:    def test_generate_with_prompt_ids_and_no_non_prompt_forced_decoder_ids(self):
1562-        processor = WhisperProcessor.from_pretrained("openai/whisper-tiny.en")
1563-        model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny.en")
1564-        model.to(torch_device)
1565-        input_speech = self._load_datasamples(1)
1566-        input_features = processor(input_speech, return_tensors="pt").input_features.to(torch_device)
1567:        prompt = "test prompt"
1568:        prompt_ids = processor.get_prompt_ids(prompt)
1569-
1570-        model.generation_config.forced_decoder_ids = None
1571-        model.config.forced_decoder_ids = None
1572-
1573:        output = model.generate(input_features, prompt_ids=prompt_ids, return_timestamps=True)
1574-        text = processor.decode(output[0])
1575-
1576:        self.assertTrue(prompt in text)
1577-
1578-
1579-def prepare_whisper_encoder_inputs_dict(config, input_features, head_mask=None):
1580-    if head_mask is None:
1581-        head_mask = torch.ones(config.encoder_layers, config.encoder_attention_heads, device=torch_device)
1582-    return {"input_features": input_features, "head_mask": head_mask}
1583-
1584-
1585-@require_torch
1586-class WhisperEncoderModelTester:
1587-    def __init__(
1588-        self,
1589-        parent,
1590-        batch_size=2,
1591-        seq_length=60,
1592-        is_training=True,
1593-        use_labels=True,
1594-        hidden_size=16,
1595-        num_hidden_layers=2,
1596-        num_attention_heads=4,
1597-        input_channels=1,
1598-        hidden_act="gelu",
1599-        hidden_dropout_prob=0.1,
1600-        attention_probs_dropout_prob=0.1,
1601-        max_position_embeddings=20,
1602-        max_source_positions=30,
1603-        num_mel_bins=80,
1604-        num_conv_layers=1,
1605-        suppress_tokens=None,
1606-        begin_suppress_tokens=None,
1607-        classifier_proj_size=4,
1608-        num_labels=2,
1609-        is_encoder_decoder=False,
1610-        is_decoder=False,
1611-    ):
1612-        self.parent = parent
1613-        self.batch_size = batch_size
1614-        self.seq_length = seq_length
1615-        self.is_training = is_training
1616-        self.use_labels = use_labels
1617-        self.hidden_size = hidden_size
1618-        self.num_hidden_layers = num_hidden_layers
1619-        self.num_attention_heads = num_attention_heads
1620-        self.input_channels = input_channels
1621-        self.hidden_act = hidden_act

~~~

#### 4. bash

~~~
cd /testbed; git show f614b6e39 --stat -p | head -150; sed -n 1615,1650p src/transformers/models/whisper/modeling_whisper.py; echo ------TF; sed -n 1405,1432p src/transformers/models/whisper/modeling_tf_whisper.py; sed -n 1488,1550p src/transformers/models/whisper/modeling_tf_whisper.py
~~~

**Result 4**

~~~
exit code 0, 0.6s
commit f614b6e393e4c1ec4ae39be0cc36e1e1f6907740
Author: [author removed]
Date:   Fri Jul 7 18:11:38 2023 +0100

    Whisper: fix prompted max length (#24666)
---
 src/transformers/generation/stopping_criteria.py    | 20 +++++++++++++++++---
 src/transformers/generation/utils.py                |  8 +++++++-
 src/transformers/models/whisper/modeling_whisper.py |  8 +++-----
 3 files changed, 27 insertions(+), 9 deletions(-)

diff --git a/src/transformers/generation/stopping_criteria.py b/src/transformers/generation/stopping_criteria.py
index 7023fa999..307a52adc 100644
--- a/src/transformers/generation/stopping_criteria.py
+++ b/src/transformers/generation/stopping_criteria.py
@@ -6,7 +6,10 @@ from typing import Optional

 import torch

-from ..utils import add_start_docstrings
+from ..utils import add_start_docstrings, logging
+
+
+logger = logging.get_logger(__name__)


 STOPPING_CRITERIA_INPUTS_DOCSTRING = r"""
@@ -46,14 +49,25 @@ class MaxLengthCriteria(StoppingCriteria):
     Args:
         max_length (`int`):
             The maximum length that the output sequence can have in number of tokens.
+        max_position_embeddings (`int`, `optional`):
+            The maximum model length, as defined by the model's `config.max_position_embeddings` attribute.
     """

-    def __init__(self, max_length: int):
+    def __init__(self, max_length: int, max_position_embeddings: Optional[int] = None):
         self.max_length = max_length
+        self.max_position_embeddings = max_position_embeddings

     @add_start_docstrings(STOPPING_CRITERIA_INPUTS_DOCSTRING)
     def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
-        return input_ids.shape[-1] >= self.max_length
+        cur_len = input_ids.shape[-1]
+        is_done = cur_len >= self.max_length
+        if self.max_position_embeddings is not None and not is_done and cur_len >= self.max_position_embeddings:
+            logger.warning_once(
+                "This is a friendly reminder - the current text generation call will exceed the model's predefined "
+                f"maximum length ({self.max_position_embeddings}). Depending on the model, you may observe "
+                "exceptions, performance degradation, or nothing at all."
+            )
+        return is_done


 class MaxNewTokensCriteria(StoppingCriteria):
diff --git a/src/transformers/generation/utils.py b/src/transformers/generation/utils.py
index 5fb4b4b5a..f5748f6d2 100644
--- a/src/transformers/generation/utils.py
+++ b/src/transformers/generation/utils.py
@@ -954,7 +954,13 @@ class GenerationMixin:
     ) -> StoppingCriteriaList:
         criteria = StoppingCriteriaList()
         if generation_config.max_length is not None:
-            criteria.append(MaxLengthCriteria(max_length=generation_config.max_length))
+            max_position_embeddings = getattr(self.config, "max_position_embeddings", None)
+            criteria.append(
+                MaxLengthCriteria(
+                    max_length=generation_config.max_length,
+                    max_position_embeddings=max_position_embeddings,
+                )
+            )
         if generation_config.max_time is not None:
             criteria.append(MaxTimeCriteria(max_time=generation_config.max_time))
         criteria = self._merge_criteria_processor_list(criteria, stopping_criteria)
diff --git a/src/transformers/models/whisper/modeling_whisper.py b/src/transformers/models/whisper/modeling_whisper.py
index 699f3a8e9..10e624d49 100644
--- a/src/transformers/models/whisper/modeling_whisper.py
+++ b/src/transformers/models/whisper/modeling_whisper.py
@@ -1715,11 +1715,9 @@ class WhisperForConditionalGeneration(WhisperPreTrainedModel):
             # Set the decoder_start_token_id to <|startofprev|>
             kwargs.update({"decoder_start_token_id": decoder_start_token_id})

-            # Update the max generation length to include the prompt
-            specified_max_length = kwargs.pop("max_new_tokens", None) or kwargs.pop("max_length", None)
-            default_max_length = generation_config.max_new_tokens or generation_config.max_length
-            non_prompt_max_length = specified_max_length or default_max_length
-            kwargs["max_new_tokens"] = non_prompt_max_length + len(text_prompt_ids)
+            # If the user passes `max_new_tokens`, increase its number to account for the prompt
+            if kwargs.get("max_new_tokens", None) is not None:
+                kwargs["max_new_tokens"] += len(text_prompt_ids)

             # Reformat the forced_decoder_ids to incorporate the prompt
             non_prompt_forced_decoder_ids = (

                If the model is *not* an encoder-decoder model (`model.config.is_encoder_decoder=False`), the possible
                [`~utils.ModelOutput`] types are:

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
            if not hasattr(generation_config, "lang_to_id"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `language` argument"
------TF

                If the model is *not* an encoder-decoder model (`model.config.is_encoder_decoder=False`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.TFGreedySearchDecoderOnlyOutput`],
                    - [`~generation.TFSampleDecoderOnlyOutput`],
                    - [`~generation.TFBeamSearchDecoderOnlyOutput`],
                    - [`~generation.TFBeamSampleDecoderOnlyOutput`]

                If the model is an encoder-decoder model (`model.config.is_encoder_decoder=True`), the possible
                [`~utils.ModelOutput`] types are:

                    - [`~generation.TFGreedySearchEncoderDecoderOutput`],
                    - [`~generation.TFSampleEncoderDecoderOutput`],
                    - [`~generation.TFBeamSearchEncoderDecoderOutput`],
                    - [`~generation.TFBeamSampleEncoderDecoderOutput`]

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

        if forced_decoder_ids is not None:
            generation_config.forced_decoder_ids = forced_decoder_ids

        if prompt_ids is not None:
            if kwargs.get("decoder_start_token_id") is not None:
                raise ValueError(
                    "When specifying `prompt_ids`, you cannot also specify `decoder_start_token_id` as it gets overwritten."
                )
            prompt_ids = prompt_ids.tolist()
            decoder_start_token_id, *text_prompt_ids = prompt_ids
            # Slicing the text prompt ids in a manner consistent with the OpenAI implementation
            # to accomodate context space for the prefix (see https://github.com/openai/whisper/blob/c09a7ae299c4c34c5839a76380ae407e7d785914/whisper/decoding.py#L599)
            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
            # Set the decoder_start_token_id to <|startofprev|>
            kwargs.update({"decoder_start_token_id": decoder_start_token_id})

            # Update the max generation length to include the prompt
            specified_max_length = kwargs.pop("max_new_tokens", None) or kwargs.pop("max_length", None)
            default_max_length = generation_config.max_new_tokens or generation_config.max_length
            non_prompt_max_length = specified_max_length or default_max_length
            kwargs["max_new_tokens"] = non_prompt_max_length + len(text_prompt_ids)

            # Reformat the forced_decoder_ids to incorporate the prompt
            non_prompt_forced_decoder_ids = (
                kwargs.pop("forced_decoder_ids", None) or generation_config.forced_decoder_ids
            )
            forced_decoder_ids = [
                *text_prompt_ids,
                generation_config.decoder_start_token_id,
                *[token for _rank, token in non_prompt_forced_decoder_ids],
            ]
            forced_decoder_ids = [(rank + 1, token) for rank, token in enumerate(forced_decoder_ids)]
            generation_config.forced_decoder_ids = forced_decoder_ids

        # TODO: Implement `WhisperTimeStampLogitsProcessor`.
        if generation_config.return_timestamps:
            # logits_processor = [TFWhisperTimeStampLogitsProcessor(generation_config)]
            raise ValueError("`TFWhisperForConditionalGeneration` doesn't support returning the timestamps yet.")

        if return_token_timestamps:
            kwargs["output_attentions"] = True
            kwargs["return_dict_in_generate"] = True

            if getattr(generation_config, "task", None) == "translate":
                logger.warning("Token-level timestamps may not be reliable for task 'translate'.")
            if not hasattr(generation_config, "alignment_heads"):
                raise ValueError(
                    "Model generation config has no `alignment_heads`, token-level timestamps not available. "
                    "See https://gist.github.com/hollance/42e32852f24243b748ae6bc1f985b13a on how to add this property to the generation config."
                )

        outputs = super().generate(
            inputs,
            generation_config,
            logits_processor,
            **kwargs,
        )

        if return_token_timestamps and hasattr(generation_config, "alignment_heads"):
            outputs["token_timestamps"] = self._extract_token_timestamps(outputs, generation_config.alignment_heads)

        return outputs

~~~

#### 5. bash

~~~
cd /testbed; grep -n "max_new_tokens" -B4 -A12 src/transformers/generation/utils.py | sed -n 1,140p; echo -----TF; grep -n "max_new_tokens" -B4 -A8 src/transformers/generation/tf_utils.py | sed -n 1,120p; sed -n 150,330p tests/models/whisper/test_modeling_whisper.py; sed -n 636,690p tests/models/whisper/test_modeling_tf_whisper.py; python -c "import tensorflow as t;print(t.__version__)" 2>&1 | tail -1; python -c "import torch as t;print(t.__version__)"; grep -n "max_length\|max_target" src/transformers/models/whisper/configuration_whisper.py
~~~

**Result 5**

~~~
exit code 0, 28.7s
95-            The generated sequences. The second dimension (sequence_length) is either equal to `max_length` or shorter
96-            if all batches finished early due to the `eos_token_id`.
97-        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
98-            Processed prediction scores of the language modeling head (scores for each vocabulary token before SoftMax)
99:            at each generation step. Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for
100-            each generated token), with each tensor of shape `(batch_size, config.vocab_size)`.
101-        attentions (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
102-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
103-            `torch.FloatTensor` of shape `(batch_size, num_heads, generated_length, sequence_length)`.
104-        hidden_states (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_hidden_states=True` is passed or when `config.output_hidden_states=True`):
105-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
106-            `torch.FloatTensor` of shape `(batch_size, generated_length, hidden_size)`.
107-    """
108-
109-    sequences: torch.LongTensor = None
110-    scores: Optional[Tuple[torch.FloatTensor]] = None
111-    attentions: Optional[Tuple[Tuple[torch.FloatTensor]]] = None
--
122-            The generated sequences. The second dimension (sequence_length) is either equal to `max_length` or shorter
123-            if all batches finished early due to the `eos_token_id`.
124-        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
125-            Processed prediction scores of the language modeling head (scores for each vocabulary token before SoftMax)
126:            at each generation step. Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for
127-            each generated token), with each tensor of shape `(batch_size, config.vocab_size)`.
128-        encoder_attentions (`tuple(torch.FloatTensor)`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
129-            Tuple of `torch.FloatTensor` (one for each layer of the decoder) of shape `(batch_size, num_heads,
130-            sequence_length, sequence_length)`.
131-        encoder_hidden_states (`tuple(torch.FloatTensor)`, *optional*, returned when `output_hidden_states=True` is passed or when `config.output_hidden_states=True`):
132-            Tuple of `torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer) of
133-            shape `(batch_size, sequence_length, hidden_size)`.
134-        decoder_attentions (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
135-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
136-            `torch.FloatTensor` of shape `(batch_size, num_heads, generated_length, sequence_length)`.
137-        cross_attentions (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
138-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
--
162-            if all batches finished early due to the `eos_token_id`.
163-        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when
164-        `config.output_scores=True`):
165-            Processed prediction scores of the language modeling head (scores for each vocabulary token before SoftMax)
166:            at each generation step. Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for
167-            each generated token), with each tensor of shape `(batch_size, config.vocab_size)`.
168-        attentions (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
169-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
170-            `torch.FloatTensor` of shape `(batch_size, num_heads, generated_length, sequence_length)`.
171-        hidden_states (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `output_hidden_states=True` is
172-        passed or when `config.output_hidden_states=True`):
173-            Tuple (one element for each generated token) of tuples (one element for each layer of the decoder) of
174-            `torch.FloatTensor` of shape `(batch_size, generated_length, hidden_size)`.
175-    """
176-
177-    sequences: torch.LongTensor = None
178-    scores: Optional[Tuple[torch.FloatTensor]] = None
--
193-            The generated sequences. The second dimension (sequence_length) is either equal to `max_length` or shorter
194-            if all batches finished early due to the `eos_token_id`.
195-        scores (`tuple(torch.FloatTensor)` *optional*, returned when `output_scores=True` is passed or when `config.output_scores=True`):
196-            Processed prediction scores of the language modeling head (scores for each vocabulary token before SoftMax)
197:            at each generation step. Tuple of `torch.FloatTensor` with up to `max_new_tokens` elements (one element for
198-            each generated token), with each tensor of shape `(batch_size, config.vocab_size)`.
199-        encoder_attentions (`tuple(torch.FloatTensor)`, *optional*, returned when `output_attentions=True` is passed or `config.output_attentions=True`):
200-
...[21280 characters omitted]...
ef get_config(self):
        return WhisperConfig(
            vocab_size=self.vocab_size,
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
            max_target_positions=self.max_target_positions,
            eos_token_id=self.eos_token_id,
            bos_token_id=self.bos_token_id,
            pad_token_id=self.pad_token_id,
            decoder_ffn_dim=self.hidden_size,
            encoder_ffn_dim=self.hidden_size,
            decoder_start_token_id=self.decoder_start_token_id,
            suppress_tokens=self.suppress_tokens,
            begin_suppress_tokens=self.begin_suppress_tokens,
        )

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

    def create_and_check_model_forward(self, config, inputs_dict, freeze_encoder=False):
        model = WhisperModel(config=config).to(torch_device).eval()

        if freeze_encoder:
            model.freeze_encoder()

        input_features = inputs_dict["input_features"]
        decoder_input_ids = inputs_dict["decoder_input_ids"]

        # first forward pass
        last_hidden_state = model(input_features, decoder_input_ids=decoder_input_ids).last_hidden_state

        self.parent.assertTrue(last_hidden_state.shape, (13, 7, 16))

    def create_and_check_decoder_model_past_large_inputs(self, config, inputs_dict):
        model = WhisperModel(config=config).get_decoder().to(torch_device).eval()
        input_ids = inputs_dict["decoder_input_ids"]
        attention_mask = inputs_dict["decoder_attention_mask"]

        # first forward pass
        outputs = model(input_ids, attention_mask=attention_mask, use_cache=True)

        output, past_key_values = outputs.to_tuple()

        # create hypothetical multiple next token and extent to next_input_ids
        next_tokens = ids_tensor((self.batch_size, 3), config.vocab_size).clamp(2)
        next_attn_mask = ids_tensor((self.batch_size, 3), 2)

        # append to next input_ids and
        next_input_ids = torch.cat([input_ids, next_tokens], dim=-1)
        next_attention_mask = torch.cat([attention_mask, next_attn_mask], dim=-1)

        output_from_no_past = model(next_input_ids, attention_mask=next_attention_mask)["last_hidden_state"]
        output_from_past = model(next_tokens, attention_mask=next_attention_mask, past_key_values=past_key_values)[
            "last_hidden_state"
        ]

        # select random slice
        random_slice_idx = ids_tensor((1,), output_from_past.shape[-1]).item()
        output_from_no_past_slice = output_from_no_past[:, -3:, random_slice_idx].detach()
        output_from_past_slice = output_from_past[:, :, random_slice_idx].detach()

        self.parent.assertTrue(output_from_past_slice.shape[1] == next_tokens.shape[1])

        # test that outputs are equal for slice
        self.parent.assertTrue(torch.allclose(output_from_past_slice, output_from_no_past_slice, atol=1e-2))

    def check_encoder_decoder_model_standalone(self, config, inputs_dict):
        model = WhisperModel(config=config).to(torch_device).eval()
        outputs = model(**inputs_dict)

        encoder_last_hidden_state = outputs.encoder_last_hidden_state
        last_hidden_state = outputs.last_hidden_state

        with tempfile.TemporaryDirectory() as tmpdirname:
            encoder = model.get_encoder()
            encoder.save_pretrained(tmpdirname)
            encoder = WhisperEncoder.from_pretrained(tmpdirname).to(torch_device)

        encoder_last_hidden_state_2 = encoder(inputs_dict["input_features"])[0]

        self.parent.assertTrue((encoder_last_hidden_state_2 - encoder_last_hidden_state).abs().max().item() < 1e-3)

        with tempfile.TemporaryDirectory() as tmpdirname:
            decoder = model.get_decoder()
            decoder.save_pretrained(tmpdirname)
            decoder = WhisperDecoder.from_pretrained(tmpdirname).to(torch_device)

        last_hidden_state_2 = decoder(
            input_ids=inputs_dict["decoder_input_ids"],
            attention_mask=inputs_dict["decoder_attention_mask"],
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
                input_features, do_sample=False, bad_words_ids=bad_words_ids, num_beams=2, num_return_sequences=2
            )
            # only count generated tokens
            generated_ids = output_tokens[:, input_features.shape[-1] :]
            self.assertFalse(self._check_match_tokens(generated_ids.numpy().tolist(), bad_words_ids))

    def test_generate_with_prompt_ids_and_task_and_language(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        model = TFWhisperForConditionalGeneration(config)
        input_features = input_dict["input_features"]
        prompt_ids = np.arange(5)
        language = "<|de|>"
        task = "translate"
        lang_id = 6
        task_id = 7
        model.generation_config.__setattr__("lang_to_id", {language: lang_id})
        model.generation_config.__setattr__("task_to_id", {task: task_id})

        output = model.generate(input_features, max_new_tokens=5, task=task, language=language, prompt_ids=prompt_ids)

        expected_output_start = [
            *prompt_ids.tolist(),
            model.generation_config.decoder_start_token_id,
            lang_id,
            task_id,
        ]
        for row in output.numpy().tolist():
            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)

    def test_generate_with_prompt_ids_and_forced_decoder_ids(self):
        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()
        model = TFWhisperForConditionalGeneration(config)
        input_features = input_dict["input_features"]
        prompt_ids = np.asarray(range(5))
        forced_decoder_ids = [(1, 6), (2, 7), (3, 8)]

        output = model.generate(
            input_features, max_new_tokens=5, forced_decoder_ids=forced_decoder_ids, prompt_ids=prompt_ids
        )

        expected_output_start = [
            *prompt_ids.tolist(),
            model.generation_config.decoder_start_token_id,
            *[token for _rank, token in forced_decoder_ids],
        ]
        for row in output.numpy().tolist():
            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)


def _load_datasamples(num_samples):
    ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
    # automatic decoding with librispeech
    speech_samples = ds.sort("id").select(range(num_samples))[:num_samples]["audio"]

    return [x["array"] for x in speech_samples]
2.14.1
2.5.1+cpu
123:        max_target_positions (`int`, *optional*, defaults to 448):
219:        max_target_positions=448,
257:        self.max_target_positions = max_target_positions

~~~

#### 6. bash

~~~
cd /testbed; grep -n "max_target_positions\|max_position_embeddings\|eos_token_id=\|vocab_size=\|suppress_tokens=" tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_tf_whisper.py | head -40; sed -n 17,75p tests/models/whisper/test_modeling_whisper.py; sed -n 17,65p tests/models/whisper/test_modeling_tf_whisper.py; grep -n "has_default_max_length" -A22 src/transformers/generation/tf_utils.py | head -60
~~~

**Result 6**

~~~
exit code 0, 0.5s
tests/models/whisper/test_modeling_whisper.py:101:        vocab_size=200,
tests/models/whisper/test_modeling_whisper.py:109:        max_position_embeddings=20,
tests/models/whisper/test_modeling_whisper.py:111:        max_target_positions=40,
tests/models/whisper/test_modeling_whisper.py:113:        eos_token_id=98,
tests/models/whisper/test_modeling_whisper.py:118:        suppress_tokens=None,
tests/models/whisper/test_modeling_whisper.py:119:        begin_suppress_tokens=None,
tests/models/whisper/test_modeling_whisper.py:135:        self.max_position_embeddings = max_position_embeddings
tests/models/whisper/test_modeling_whisper.py:137:        self.max_target_positions = max_target_positions
tests/models/whisper/test_modeling_whisper.py:162:            vocab_size=self.vocab_size,
tests/models/whisper/test_modeling_whisper.py:171:            max_position_embeddings=self.max_position_embeddings,
tests/models/whisper/test_modeling_whisper.py:173:            max_target_positions=self.max_target_positions,
tests/models/whisper/test_modeling_whisper.py:174:            eos_token_id=self.eos_token_id,
tests/models/whisper/test_modeling_whisper.py:180:            suppress_tokens=self.suppress_tokens,
tests/models/whisper/test_modeling_whisper.py:181:            begin_suppress_tokens=self.begin_suppress_tokens,
tests/models/whisper/test_modeling_whisper.py:408:        config.max_target_positions = 400
tests/models/whisper/test_modeling_whisper.py:1601:        max_position_embeddings=20,
tests/models/whisper/test_modeling_whisper.py:1605:        suppress_tokens=None,
tests/models/whisper/test_modeling_whisper.py:1606:        begin_suppress_tokens=None,
tests/models/whisper/test_modeling_whisper.py:1625:        self.max_position_embeddings = max_position_embeddings
tests/models/whisper/test_modeling_whisper.py:1645:            max_position_embeddings=self.max_position_embeddings,
tests/models/whisper/test_modeling_whisper.py:1649:            suppress_tokens=self.suppress_tokens,
tests/models/whisper/test_modeling_whisper.py:1650:            begin_suppress_tokens=self.begin_suppress_tokens,
tests/models/whisper/test_modeling_tf_whisper.py:85:        vocab_size=200,
tests/models/whisper/test_modeling_tf_whisper.py:93:        max_position_embeddings=20,
tests/models/whisper/test_modeling_tf_whisper.py:95:        max_target_positions=60,
tests/models/whisper/test_modeling_tf_whisper.py:97:        eos_token_id=98,
tests/models/whisper/test_modeling_tf_whisper.py:102:        suppress_tokens=None,
tests/models/whisper/test_modeling_tf_whisper.py:103:        begin_suppress_tokens=None,
tests/models/whisper/test_modeling_tf_whisper.py:119:        self.max_position_embeddings = max_position_embeddings
tests/models/whisper/test_modeling_tf_whisper.py:121:        self.max_target_positions = max_target_positions
tests/models/whisper/test_modeling_tf_whisper.py:146:            vocab_size=self.vocab_size,
tests/models/whisper/test_modeling_tf_whisper.py:155:            max_position_embeddings=self.max_position_embeddings,
tests/models/whisper/test_modeling_tf_whisper.py:157:            max_target_positions=self.max_target_positions,
tests/models/whisper/test_modeling_tf_whisper.py:158:            eos_token_id=self.eos_token_id,
tests/models/whisper/test_modeling_tf_whisper.py:164:            suppress_tokens=self.suppress_tokens,
tests/models/whisper/test_modeling_tf_whisper.py:165:            begin_suppress_tokens=self.begin_suppress_tokens,
tests/models/whisper/test_modeling_tf_whisper.py:334:        config.max_target_positions = 400
import copy
import inspect
import os
import tempfile
import unittest

import numpy as np

import transformers
from transformers import WhisperConfig
from transformers.testing_utils import is_pt_flax_cross_test, require_torch, require_torchaudio, slow, torch_device
from transformers.utils import cached_property, is_flax_available, is_torch_available
from transformers.utils.import_utils import is_datasets_available

from ...generation.test_utils import GenerationTesterMixin
from ...test_configuration_common import ConfigTester
from ...test_modeling_common import ModelTesterMixin, _config_zero_init, floats_tensor, ids_tensor
from ...test_pipeline_mixin import PipelineTesterMixin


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


def prepare_whisper_inputs_dict(
    config,
    input_features,
    decoder_input_ids,
    attention_mask=None,
    decoder_attention_mask=None,
    head_mask=None,
    decoder_head_mask=None,
    cross_attn_head_mask=None,
):
    if decoder_attention_mask is None:
        decoder_attention_mask = decoder_input_ids.ne(config.pad_token_id)
    if head_mask is None:
from __future__ import annotations

import inspect
import tempfile
import traceback
import unittest

import numpy as np

from transformers import WhisperConfig, WhisperFeatureExtractor, WhisperProcessor
from transformers.testing_utils import is_tf_available, require_tf, require_tokenizers, run_test_in_subprocess, slow
from transformers.utils import cached_property
from transformers.utils.import_utils import is_datasets_available

from ...test_configuration_common import ConfigTester
from ...test_modeling_tf_common import TFModelTesterMixin, floats_tensor, ids_tensor
from ...test_pipeline_mixin import PipelineTesterMixin


if is_datasets_available():
    import datasets
    from datasets import load_dataset


if is_tf_available():
    import tensorflow as tf

    from transformers import TFWhisperForConditionalGeneration, TFWhisperModel, set_seed
    from transformers.models.whisper.modeling_tf_whisper import TFWhisperDecoder, TFWhisperEncoder


def prepare_whisper_inputs_dict(
    config,
    input_features,
    decoder_input_ids,
    attention_mask=None,
    decoder_attention_mask=None,
    head_mask=None,
    decoder_head_mask=None,
    cross_attn_head_mask=None,
):
    if decoder_attention_mask is None:
        decoder_attention_mask = tf.where(decoder_input_ids != config.pad_token_id, 1, 0)
    if head_mask is None:
        head_mask = tf.ones((config.encoder_layers, config.encoder_attention_heads))
    if decoder_head_mask is None:
        decoder_head_mask = tf.ones((config.decoder_layers, config.decoder_attention_heads))
    if cross_attn_head_mask is None:
        cross_attn_head_mask = tf.ones((config.decoder_layers, config.decoder_attention_heads))
835:        has_default_max_length = kwargs.get("max_length") is None and generation_config.max_length is not None
836:        if has_default_max_length and generation_config.max_new_tokens is None and generation_config.max_length == 20:
837-            # 20 is the default max_length of the generation config
838-            warnings.warn(
839-                f"Using the model-agnostic default `max_length` (={generation_config.max_length}) "
840-                "to control the generation length.  recommend setting `max_new_tokens` to control the maximum length of the generation.",
841-                UserWarning,
842-            )
843-        elif generation_config.max_new_tokens is not None:
844:            if not has_default_max_length and generation_config.max_length is not None:
845-                logger.warning(
846-                    f"Both `max_new_tokens` (={generation_config.max_new_tokens}) and `max_length`(="
847-                    f"{generation_config.max_length}) seem to have been set. `max_new_tokens` will take precedence. "
848-                    "Please refer to the documentation for more information. "
849-                    "(https://huggingface.co/docs/transformers/main/en/main_classes/text_generation)"
850-                )
851-            generation_config.max_length = generation_config.max_new_tokens + input_ids_seq_length
852-
853-        # If the input length is a tensor (i.e. dynamic length), skip length checks
854-        if not isinstance(input_ids_seq_length, tf.Tensor):
855-            if (
856-                generation_config.min_length is not None
857-                and generation_config.min_length > generation_config.max_length
858-            ):
859-                raise ValueError(
860-                    f"Unfeasable length constraints: the minimum length ({generation_config.min_length}) is larger"
861-                    f" than the maximum length ({generation_config.max_length})"
862-                )
863-            if input_ids_seq_length >= generation_config.max_length:
864-                input_ids_string = "decoder_input_ids" if self.config.is_encoder_decoder else "input_ids"
865-                logger.warning(
866-                    f"Input length of {input_ids_string} is {input_ids_seq_length}, but `max_length` is set to"

~~~

#### 7. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_whisper.py",
 "old": "        for row in output.tolist():\n            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)\n\n\n@require_torch\n@require_torchaudio\n",
 "new": "        for row in output.tolist():\n            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)\n\n    def _generate_with_prompt(self, prompt_length, max_target_positions=448, **kwargs):\n        \"\"\"Generates with `<|startofprev|>` + `prompt_length` text tokens, never predicting the EOS token.\"\"\"\n        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.max_target_positions = max_target_positions\n        model = WhisperForConditionalGeneration(config).eval().to(torch_device)\n        prompt_ids = np.asarray([5] + [10 + i % 50 for i in range(prompt_length)])\n        output = model.generate(\n            input_dict[\"input_features\"][:1],\n            forced_decoder_ids=[(1, 6), (2, 7), (3, 8)],\n            suppress_tokens=[config.eos_token_id],\n            prompt_ids=prompt_ids,\n            **kwargs,\n        )\n        return prompt_ids.tolist(), output[0].tolist()\n\n    def test_generate_with_long_prompt_ids_and_max_new_tokens(self):\n        # the example of the issue: the prompt is sliced to the last `448 // 2 - 1` tokens, as in the original code\n        prompt_ids, output = self._generate_with_prompt(226, max_new_tokens=224)\n        self.assertListEqual(output[:228], [5, *prompt_ids[-223:], 85, 6, 7, 8])\n        self.assertEqual(len(output), 1 + 223 + 224)\n\n    def test_generate_with_prompt_ids_slicing(self):\n        for prompt_length, expected_length in [(1, 1), (18, 18), (19, 19), (20, 19), (35, 19)]:\n            prompt_ids, output = self._generate_with_prompt(\n                prompt_length, max_target_positions=40, max_new_tokens=5\n            )\n            expected = [5, *prompt_ids[1:][-expected_length:], 85, 6, 7, 8]\n            self.assertListEqual(output[: len(expected)], expected)\n            self.assertEqual(len(output), 1 + expected_length + 5)\n\n    def test_generate_with_prompt_ids_max_new_tokens_too_large(self):\n        # 10 prompt tokens + 30 new tokens is the most that fits: the last token isn't fed back to the decoder\n        _, output = self._generate_with_prompt(10, max_target_positions=40, max_new_tokens=30)\n        self.assertEqual(len(output), 41)\n\n        with self.assertRaisesRegex(ValueError, \"`max_new_tokens`.*`max_target_positions`\"):\n            self._generate_with_prompt(10, max_target_positions=40, max_new_tokens=31)\n\n    def test_generate_with_prompt_ids_max_new_tokens_in_generation_config(self):\n        generation_config = GenerationConfig(max_new_tokens=30, decoder_start_token_id=85, pad_token_id=0)\n        _, output = self._generate_with_prompt(10, max_target_positions=40, generation_config=generation_config)\n        self.assertEqual(len(output), 41)\n\n        generation_config = GenerationConfig(max_new_tokens=31, decoder_start_token_id=85, pad_token_id=0)\n        with self.assertRaisesRegex(ValueError, \"`max_new_tokens`.*`max_target_positions`\"):\n            self._generate_with_prompt(10, max_target_positions=40, generation_config=generation_config)\n\n    def test_generate_with_prompt_ids_max_length(self):\n        # `max_length` includes the prompt\n        _, output = self._generate_with_prompt(10, max_target_positions=40, max_length=40)\n        self.assertEqual(len(output), 40)\n\n\n@require_torch\n@require_torchaudio\n"
}
~~~

#### 8. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_whisper.py",
 "old": "from transformers import WhisperConfig\n",
 "new": "from transformers import GenerationConfig, WhisperConfig\n"
}
~~~

**Result 7**

~~~
Edited tests/models/whisper/test_modeling_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
Edited tests/models/whisper/test_modeling_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_tf_whisper.py",
 "old": "        for row in output.numpy().tolist():\n            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)\n\n\ndef _load_datasamples(",
 "new": "        for row in output.numpy().tolist():\n            self.assertListEqual(row[: len(expected_output_start)], expected_output_start)\n\n    def _generate_with_prompt(self, prompt_length, max_target_positions=448, **kwargs):\n        \"\"\"Generates with `<|startofprev|>` + `prompt_length` text tokens, never predicting the EOS token.\"\"\"\n        config, input_dict = self.model_tester.prepare_config_and_inputs_for_common()\n        config.max_target_positions = max_target_positions\n        model = TFWhisperForConditionalGeneration(config)\n        prompt_ids = np.asarray([5] + [10 + i % 50 for i in range(prompt_length)])\n        output = model.generate(\n            input_dict[\"input_features\"][:1],\n            forced_decoder_ids=[(1, 6), (2, 7), (3, 8)],\n            suppress_tokens=[config.eos_token_id],\n            prompt_ids=prompt_ids,\n            **kwargs,\n        )\n        return prompt_ids.tolist(), output[0].numpy().tolist()\n\n    def test_generate_with_long_prompt_ids_and_max_new_tokens(self):\n        # the prompt is sliced to the last `448 // 2 - 1` tokens, as in the original code\n        prompt_ids, output = self._generate_with_prompt(226, max_new_tokens=224)\n        self.assertListEqual(output[:228], [5, *prompt_ids[-223:], 85, 6, 7, 8])\n        self.assertEqual(len(output), 1 + 223 + 224)\n\n    def test_generate_with_prompt_ids_max_new_tokens_too_large(self):\n        # 10 prompt tokens + 30 new tokens is the most that fits: the last token isn't fed back to the decoder\n        _, output = self._generate_with_prompt(10, max_target_positions=40, max_new_tokens=30)\n        self.assertEqual(len(output), 41)\n\n        with self.assertRaisesRegex(ValueError, \"`max_new_tokens`.*`max_target_positions`\"):\n            self._generate_with_prompt(10, max_target_positions=40, max_new_tokens=31)\n\n    def test_generate_with_prompt_ids_max_new_tokens_in_generation_config(self):\n        generation_config = GenerationConfig(max_new_tokens=30, decoder_start_token_id=85, pad_token_id=0)\n        _, output = self._generate_with_prompt(10, max_target_positions=40, generation_config=generation_config)\n        self.assertEqual(len(output), 41)\n\n        generation_config = GenerationConfig(max_new_tokens=31, decoder_start_token_id=85, pad_token_id=0)\n        with self.assertRaisesRegex(ValueError, \"`max_new_tokens`.*`max_target_positions`\"):\n            self._generate_with_prompt(10, max_target_positions=40, generation_config=generation_config)\n\n    def test_generate_with_prompt_ids_max_length(self):\n        # the prompt is added on top of `max_length`...\n        _, output = self._generate_with_prompt(10, max_target_positions=40, max_length=20)\n        self.assertEqual(len(output), 1 + 10 + 20)\n\n        # ... as long as the model has positions for it (the released checkpoints default to all of them)\n        _, output = self._generate_with_prompt(10, max_target_positions=40, max_length=40)\n        self.assertEqual(len(output), 41)\n\n\ndef _load_datasamples("
}
~~~

#### 10. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_tf_whisper.py",
 "old": "from transformers import WhisperConfig, ",
 "new": "from transformers import GenerationConfig, WhisperConfig, "
}
~~~

**Result 9**

~~~
Edited tests/models/whisper/test_modeling_tf_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_tf_whisper.py -k \"prompt\" 2>&1 | grep -v Warn | tail -60",
 "timeout_s": 1200
}
~~~

**Result 10**

~~~
Edited tests/models/whisper/test_modeling_tf_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
exit code 0, 189.0s
src/transformers/generation/tf_utils.py:1657: in greedy_search_body_fn
    model_outputs = self(
/usr/local/lib/python3.10/site-packages/keras/src/utils/traceback_utils.py:70: in error_handler
    raise e.with_traceback(filtered_tb) from None
src/transformers/modeling_tf_utils.py:426: in run_call_with_unpacked_inputs
    return func(self, **unpacked_inputs)
src/transformers/models/whisper/modeling_tf_whisper.py:1291: in call
    outputs = self.model(
src/transformers/modeling_tf_utils.py:426: in run_call_with_unpacked_inputs
    return func(self, **unpacked_inputs)
src/transformers/models/whisper/modeling_tf_whisper.py:1058: in call
    decoder_outputs = self.decoder(
src/transformers/modeling_tf_utils.py:426: in run_call_with_unpacked_inputs
    return func(self, **unpacked_inputs)
src/transformers/models/whisper/modeling_tf_whisper.py:892: in call
    positions = self.embed_positions(input_ids, past_key_values_length=filled_past_positions)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

    def call(self, input_ids, past_key_values_length=0):
        past_key_values_length = tf.cast(past_key_values_length, tf.int32)
        gather_indices = tf.range(tf.shape(input_ids)[1], delta=1) + past_key_values_length
>       return tf.gather(self.weight, gather_indices)
E       tensorflow.python.framework.errors_impl.InvalidArgumentError: Exception encountered when calling layer 'embed_positions' (type TFWhisperPositionalEmbedding).
E
E       {{function_node __wrapped__ResourceGather_device_/job:localhost/replica:0/task:0/device:CPU:0}} indices[0] = 40 is not in [0, 40) [Op:ResourceGather] name:
E
E       Call arguments received by layer 'embed_positions' (type TFWhisperPositionalEmbedding):
E         • input_ids=tf.Tensor(shape=(1, 1), dtype=int32)
E         • past_key_values_length=tf.Tensor(shape=(), dtype=int32)

src/transformers/models/whisper/modeling_tf_whisper.py:137: InvalidArgumentError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/tensorflow/python/framework/dtypes.py:35
    from tensorflow.tsl.python.lib.core import pywrap_ml_dtypes

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

src/transformers/utils/generic.py:311
src/transformers/utils/generic.py:311
src/transformers/utils/generic.py:311
src/transformers/utils/generic.py:311
    torch.utils._pytree._register_pytree_node(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_with_long_prompt_ids_and_max_new_tokens
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_with_prompt_ids_max_new_tokens_in_generation_config
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_with_prompt_ids_max_new_tokens_too_large
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_generate_with_prompt_ids_slicing
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_generate_with_long_prompt_ids_and_max_new_tokens
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_generate_with_prompt_ids_max_length
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_generate_with_prompt_ids_max_new_tokens_in_generation_config
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_generate_with_prompt_ids_max_new_tokens_too_large
8 failed, 5 passed, 3 skipped, 288 deselected, 8 warnings in 133.93s (0:02:13)

~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
The new tests fail for the issue's reasons (wrong slice, no check, `generation_config.max_new_tokens` not covered), so I'm moving on to the source fix.
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]\n            # Set the decoder_start_token_id to <|startofprev|>\n            kwargs.update({\"decoder_start_token_id\": decoder_start_token_id})\n\n            # If the user passes `max_new_tokens`, increase its number to account for the prompt\n            if kwargs.get(\"max_new_tokens\", None) is not None:\n                kwargs[\"max_new_tokens\"] += len(text_prompt_ids)\n",
 "new": "            text_prompt_ids = text_prompt_ids[-(self.config.max_target_positions // 2 - 1) :]\n            # Set the decoder_start_token_id to <|startofprev|>\n            kwargs.update({\"decoder_start_token_id\": decoder_start_token_id})\n\n            # If the user sets `max_new_tokens`, increase its number to account for the prompt\n            max_new_tokens = kwargs.get(\"max_new_tokens\", generation_config.max_new_tokens)\n            if max_new_tokens is not None:\n                # <|startofprev|> also takes a position, but the last generated token is never fed to the decoder\n                if len(text_prompt_ids) + max_new_tokens > self.config.max_target_positions:\n                    raise ValueError(\n                        f\"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` \"\n                        f\"{max_new_tokens}. Thus, the combined length of the sliced `prompt_ids` and `max_new_tokens` \"\n                        f\"is: {len(text_prompt_ids) + max_new_tokens}. This exceeds the `max_target_positions` of the \"\n                        f\"Whisper model: {self.config.max_target_positions}. You should either reduce the length of \"\n                        \"your prompt, or reduce the value of `max_new_tokens`, so that their combined length is at \"\n                        f\"most {self.config.max_target_positions}.\"\n                    )\n                kwargs[\"max_new_tokens\"] = max_new_tokens + len(text_prompt_ids)\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_tf_whisper.py",
 "old": "            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]\n            # Set the decoder_start_token_id to <|startofprev|>\n            kwargs.update({\"decoder_start_token_id\": decoder_start_token_id})\n\n            # Update the max generation length to include the prompt\n            specified_max_length = kwargs.pop(\"max_new_tokens\", None) or kwargs.pop(\"max_length\", None)\n            default_max_length = generation_config.max_new_tokens or generation_config.max_length\n            non_prompt_max_length = specified_max_length or default_max_length\n            kwargs[\"max_new_tokens\"] = non_prompt_max_length + len(text_prompt_ids)\n",
 "new": "            text_prompt_ids = text_prompt_ids[-(self.config.max_target_positions // 2 - 1) :]\n            # Set the decoder_start_token_id to <|startofprev|>\n            kwargs.update({\"decoder_start_token_id\": decoder_start_token_id})\n\n            # Update the max generation length to include the prompt\n            max_new_tokens = kwargs.pop(\"max_new_tokens\", None)\n            max_length = kwargs.pop(\"max_length\", None)\n            if max_new_tokens is None and max_length is None:\n                max_new_tokens = generation_config.max_new_tokens\n                max_length = generation_config.max_length\n\n            # <|startofprev|> also takes a position, but the last generated token is never fed to the decoder\n            if max_new_tokens is None:\n                # `max_length` is only an upper bound (by default, all the positions), so it is capped to what fits\n                kwargs[\"max_new_tokens\"] = min(\n                    max_length + len(text_prompt_ids), self.config.max_target_positions\n                )\n            elif len(text_prompt_ids) + max_new_tokens > self.config.max_target_positions:\n                raise ValueError(\n                    f\"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` \"\n                    f\"{max_new_tokens}. Thus, the combined length of the sliced `prompt_ids` and `max_new_tokens` \"\n                    f\"is: {len(text_prompt_ids) + max_new_tokens}. This exceeds the `max_target_positions` of the \"\n                    f\"Whisper model: {self.config.max_target_positions}. You should either reduce the length of \"\n                    \"your prompt, or reduce the value of `max_new_tokens`, so that their combined length is at \"\n                    f\"most {self.config.max_target_positions}.\"\n                )\n            else:\n                kwargs[\"max_new_tokens\"] = max_new_tokens + len(text_prompt_ids)\n"
}
~~~

**Result 13**

~~~
Edited src/transformers/models/whisper/modeling_tf_whisper.py (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; (black --version; black --check --diff src/transformers/models/whisper tests/models/whisper; ruff check src/transformers/models/whisper tests/models/whisper) 2>&1 | tail -50; python -m pytest -q tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_tf_whisper.py 2>&1 | tail -25",
 "timeout_s": 3000
}
~~~

**Result 14**

~~~
exit code 0, 79.1s
black, 23.12.1 (compiled: yes)
Python (CPython) 3.10.18
--- /testbed/src/transformers/models/whisper/modeling_tf_whisper.py	2026-12-23 11:00:24.711448+00:00
+++ /testbed/src/transformers/models/whisper/modeling_tf_whisper.py	2026-12-23 11:00:27.146635+00:00
@@ -1510,13 +1510,11 @@
                 max_length = generation_config.max_length

             # <|startofprev|> also takes a position, but the last generated token is never fed to the decoder
             if max_new_tokens is None:
                 # `max_length` is only an upper bound (by default, all the positions), so it is capped to what fits
-                kwargs["max_new_tokens"] = min(
-                    max_length + len(text_prompt_ids), self.config.max_target_positions
-                )
+                kwargs["max_new_tokens"] = min(max_length + len(text_prompt_ids), self.config.max_target_positions)
             elif len(text_prompt_ids) + max_new_tokens > self.config.max_target_positions:
                 raise ValueError(
                     f"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` "
                     f"{max_new_tokens}. Thus, the combined length of the sliced `prompt_ids` and `max_new_tokens` "
                     f"is: {len(text_prompt_ids) + max_new_tokens}. This exceeds the `max_target_positions` of the "
would reformat /testbed/src/transformers/models/whisper/modeling_tf_whisper.py
--- /testbed/tests/models/whisper/test_modeling_whisper.py	2026-12-23 08:42:16.723738+00:00
+++ /testbed/tests/models/whisper/test_modeling_whisper.py	2026-12-23 11:00:27.451087+00:00
@@ -1096,13 +1096,11 @@
         self.assertListEqual(output[:228], [5, *prompt_ids[-223:], 85, 6, 7, 8])
         self.assertEqual(len(output), 1 + 223 + 224)

     def test_generate_with_prompt_ids_slicing(self):
         for prompt_length, expected_length in [(1, 1), (18, 18), (19, 19), (20, 19), (35, 19)]:
-            prompt_ids, output = self._generate_with_prompt(
-                prompt_length, max_target_positions=40, max_new_tokens=5
-            )
+            prompt_ids, output = self._generate_with_prompt(prompt_length, max_target_positions=40, max_new_tokens=5)
             expected = [5, *prompt_ids[1:][-expected_length:], 85, 6, 7, 8]
             self.assertListEqual(output[: len(expected)], expected)
             self.assertEqual(len(output), 1 + expected_length + 5)

     def test_generate_with_prompt_ids_max_new_tokens_too_large(self):
would reformat /testbed/tests/models/whisper/test_modeling_whisper.py

Oh no! 💥 💔 💥
2 files would be reformatted, 16 files would be left unchanged.
tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_sample_generate
tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_sample_generate_dict_output
  /testbed/src/transformers/generation/utils.py:2676: UserWarning: `max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.
    warnings.warn(

tests/models/whisper/test_modeling_whisper.py::WhisperEncoderModelTest::test_training_gradient_checkpointing
  /usr/local/lib/python3.10/site-packages/torch/_dynamo/eval_frame.py:632: UserWarning: torch.utils.checkpoint: the use_reentrant parameter should be passed explicitly. In version 2.5 we will raise an exception if use_reentrant is not passed. use_reentrant=False is recommended, but if you need to preserve the current default behavior, you can pass use_reentrant=True. Refer to docs for more details on the differences between the two variants.
    return fn(*args, **kwargs)

tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_keras_save_load
  /usr/local/lib/python3.10/site-packages/keras/src/engine/training.py:3079: UserWarning: You are saving your model as an HDF5 file via `model.save()`. This file format is considered legacy. We recommend using instead the native Keras format, e.g. `model.save('my_model.keras')`.
    saving_api.save_model(

tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_lm_head_model_beam_search_generate_dict_outputs
tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_lm_head_model_no_beam_search_generate_dict_outputs
tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_lm_head_model_random_beam_search_generate
tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_lm_head_model_random_no_beam_search_generate
  /testbed/src/transformers/generation/tf_utils.py:838: UserWarning: Using the model-agnostic default `max_length` (=20) to control the generation length.  recommend setting `max_new_tokens` to control the maximum length of the generation.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_feature_extraction
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_pipeline_feature_extraction
2 failed, 194 passed, 108 skipped, 56 warnings in 63.00s (0:01:02)

~~~

#### 15. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_tf_whisper.py",
 "old": "                kwargs[\"max_new_tokens\"] = min(\n                    max_length + len(text_prompt_ids), self.config.max_target_positions\n                )\n",
 "new": "                kwargs[\"max_new_tokens\"] = min(max_length + len(text_prompt_ids), self.config.max_target_positions)\n"
}
~~~

**Result 15**

~~~
Edited src/transformers/models/whisper/modeling_tf_whisper.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "tests/models/whisper/test_modeling_whisper.py",
 "old": "            prompt_ids, output = self._generate_with_prompt(\n                prompt_length, max_target_positions=40, max_new_tokens=5\n            )\n",
 "new": "            prompt_ids, output = self._generate_with_prompt(prompt_length, max_target_positions=40, max_new_tokens=5)\n"
}
~~~

**Result 16**

~~~
Edited tests/models/whisper/test_modeling_whisper.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_whisper.py",
 "old": "                correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.\n",
 "new": "                correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.\n                Only the last `config.max_target_positions // 2 - 1` text tokens of the prompt are used, and their\n                number plus `max_new_tokens` cannot exceed `config.max_target_positions`.\n"
}
~~~

**Result 17**

~~~
Edited src/transformers/models/whisper/modeling_whisper.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/whisper/modeling_tf_whisper.py",
 "old": "                correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.\n",
 "new": "                correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.\n                Only the last `config.max_target_positions // 2 - 1` text tokens of the prompt are used, and their\n                number plus `max_new_tokens` cannot exceed `config.max_target_positions`.\n"
}
~~~

**Result 18**

~~~
Edited src/transformers/models/whisper/modeling_tf_whisper.py (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; black --check src/transformers/models/whisper tests/models/whisper 2>&1 | tail -3; ruff check src/transformers/models/whisper tests/models/whisper; python -m pytest -q tests/models/whisper/test_modeling_whisper.py tests/models/whisper/test_modeling_tf_whisper.py -k \"prompt or pipeline_feature_extraction\" 2>&1 | grep -E \"^E  |FAILED|passed\" | cut -c1-250 | tail -20; git diff src",
 "timeout_s": 1500
}
~~~

**Result 19**

~~~
exit code 0, 25.0s
All done! ✨ 🍰 ✨
18 files would be left unchanged.
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-WhisperModel'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-WhisperModel'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-
FAILED tests/models/whisper/test_modeling_whisper.py::WhisperModelTest::test_pipeline_feature_extraction
FAILED tests/models/whisper/test_modeling_tf_whisper.py::TFWhisperModelTest::test_pipeline_feature_extraction
2 failed, 13 passed, 3 skipped, 286 deselected, 10 warnings in 16.93s
diff --git a/src/transformers/models/whisper/modeling_tf_whisper.py b/src/transformers/models/whisper/modeling_tf_whisper.py
index 27b6ff63c..759c97442 100644
--- a/src/transformers/models/whisper/modeling_tf_whisper.py
+++ b/src/transformers/models/whisper/modeling_tf_whisper.py
@@ -1390,6 +1390,8 @@ class TFWhisperForConditionalGeneration(TFWhisperPreTrainedModel, TFCausalLangua
                 provided as a prompt to each chunk. This can be used to provide or "prompt-engineer" a context for
                 transcription, e.g. custom vocabularies or proper nouns to make it more likely to predict those words
                 correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.
+                Only the last `config.max_target_positions // 2 - 1` text tokens of the prompt are used, and their
+                number plus `max_new_tokens` cannot exceed `config.max_target_positions`.
             return_token_timestamps (`bool`, *optional*):
                 Whether to return token-level timestamps with the text. This can be used with or without the
                 `return_timestamps` option. To get word-level timestamps, use the tokenizer to group the tokens into
@@ -1498,15 +1500,32 @@ class TFWhisperForConditionalGeneration(TFWhisperPreTrainedModel, TFCausalLangua
             decoder_start_token_id, *text_prompt_ids = prompt_ids
             # Slicing the text prompt ids in a manner consistent with the OpenAI implementation
             # to accomodate context space for the prefix (see https://github.com/openai/whisper/blob/c09a7ae299c4c34c5839a76380ae407e7d785914/whisper/decoding.py#L599)
-            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
+            text_prompt_ids = text_prompt_ids[-(self.config.max_target_positions // 2 - 1) :]
             # Set the decoder_start_token_id to <|startofprev|>
             kwargs.update({"decoder_start_token_id": decoder_start_token_id})

             # Update the max generation length to include the prompt
-            specified_max_length = kwargs.pop("max_new_tokens", None) or kwargs.pop("max_length", None)
-            default_max_length = generation_config.max_new_tokens or generation_config.max_length
-            non_prompt_max_length = specified_max_length or default_max_length
-            kwargs["max_new_tokens"] = non_prompt_max_length + len(text_prompt_ids)
+            max_new_tokens = kwargs.pop("max_new_tokens", None)
+            max_length = kwargs.pop("max_length", None)
+            if max_new_tokens is None and max_length is None:
+                max_new_tokens = generation_config.max_new_tokens
+                max_length = generation_config.max_length
+
+            # <|startofprev|> also takes a position, but the last generated token is never fed to the decoder
+            if max_new_tokens is None:
+                # `max_length` is only an upper bound (by default, all the positions), so it is capped to what fits
+                kwargs["max_new_tokens"] = min(max_length + len(text_prompt_ids), self.config.max_target_positions)
+            elif len(text_prompt_ids) + max_new_tokens > self.config.max_target_positions:
+                raise ValueError(
+                    f"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` "
+                    f"{max_new_tokens}. Thus, the combined length of the sliced `prompt_ids` and `max_new_tokens` "
+                    f"is: {len(text_prompt_ids) + max_new_tokens}. This exceeds the `max_target_positions` of the "
+                    f"Whisper model: {self.config.max_target_positions}. You should either reduce the length of "
+                    "your prompt, or reduce the value of `max_new_tokens`, so that their combined length is at "
+                    f"most {self.config.max_target_positions}."
+                )
+            else:
+                kwargs["max_new_tokens"] = max_new_tokens + len(text_prompt_ids)

             # Reformat the forced_decoder_ids to incorporate the prompt
             non_prompt_forced_decoder_ids = (
diff --git a/src/transformers/models/whisper/modeling_whisper.py b/src/transformers/models/whisper/modeling_whisper.py
index 926101156..ec691d937 100644
--- a/src/transformers/models/whisper/modeling_whisper.py
+++ b/src/transformers/models/whisper/modeling_whisper.py
@@ -1600,6 +1600,8 @@ class WhisperForConditionalGeneration(WhisperPreTrainedModel):
                 provided as a prompt to each chunk. This can be used to provide or "prompt-engineer" a context for
                 transcription, e.g. custom vocabularies or proper nouns to make it more likely to predict those words
                 correctly. It cannot be used in conjunction with `decoder_start_token_id` as it overwrites this value.
+                Only the last `config.max_target_positions // 2 - 1` text tokens of the prompt are used, and their
+                number plus `max_new_tokens` cannot exceed `config.max_target_positions`.
             return_token_timestamps (`bool`, *optional*):
                 Whether to return token-level timestamps with the text. This can be used with or without the
                 `return_timestamps` option. To get word-level timestamps, use the tokenizer to group the tokens into
@@ -1719,13 +1721,24 @@ class WhisperForConditionalGeneration(WhisperPreTrainedModel):
             decoder_start_token_id, *text_prompt_ids = prompt_ids
             # Slicing the text prompt ids in a manner consistent with the OpenAI implementation
             # to accomodate context space for the prefix (see https://github.com/openai/whisper/blob/c09a7ae299c4c34c5839a76380ae407e7d785914/whisper/decoding.py#L599)
-            text_prompt_ids = text_prompt_ids[-self.config.max_length // 2 - 1 :]
+            text_prompt_ids = text_prompt_ids[-(self.config.max_target_positions // 2 - 1) :]
             # Set the decoder_start_token_id to <|startofprev|>
             kwargs.update({"decoder_start_token_id": decoder_start_token_id})

-            # If the user passes `max_new_tokens`, increase its number to account for the prompt
-            if kwargs.get("max_new_tokens", None) is not None:
-                kwargs["max_new_tokens"] += len(text_prompt_ids)
+            # If the user sets `max_new_tokens`, increase its number to account for the prompt
+            max_new_tokens = kwargs.get("max_new_tokens", generation_config.max_new_tokens)
+            if max_new_tokens is not None:
+                # <|startofprev|> also takes a position, but the last generated token is never fed to the decoder
+                if len(text_prompt_ids) + max_new_tokens > self.config.max_target_positions:
+                    raise ValueError(
+                        f"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` "
+                        f"{max_new_tokens}. Thus, the combined length of the sliced `prompt_ids` and `max_new_tokens` "
+                        f"is: {len(text_prompt_ids) + max_new_tokens}. This exceeds the `max_target_positions` of the "
+                        f"Whisper model: {self.config.max_target_positions}. You should either reduce the length of "
+                        "your prompt, or reduce the value of `max_new_tokens`, so that their combined length is at "
+                        f"most {self.config.max_target_positions}."
+                    )
+                kwargs["max_new_tokens"] = max_new_tokens + len(text_prompt_ids)

             # Reformat the forced_decoder_ids to incorporate the prompt
             non_prompt_forced_decoder_ids = (

~~~

**Assistant**

~~~
The issue is fixed: prompting Whisper with `max_new_tokens=224` now works even with a prompt that is too long. Asking for more tokens than the model can hold raises a clear `ValueError` instead of the `IndexError`.

I reproduced the issue's lengths on a small randomly initialised model, because there is no network here to load `whisper-tiny` or the FLEURS audio. My new tests and the existing PyTorch and TensorFlow Whisper tests pass. The only failures are the two `test_pipeline_feature_extraction` tests, which need a tokenizer from the Hub. Slow tests were skipped.

**PyTorch and TensorFlow (`modeling_whisper.py`, `modeling_tf_whisper.py`)**
- **Prompt slicing:** the prompt is now cut to its last `max_target_positions // 2 - 1` text tokens (223 for released checkpoints), as in OpenAI's code. The old code kept 225. It also relied on `config.max_length`, a generation setting, rather than the model's real context size.
- **Length check:** an error is raised when the sliced prompt plus `max_new_tokens` exceeds `max_target_positions`. The message gives the numbers and says what to reduce. A request that exactly fits is still accepted.
- **Docs:** the `prompt_ids` docstring now states both limits.

**PyTorch only**
- `max_new_tokens` set in a `generation_config` is now handled like the argument. Before, the prompt used up part of that budget.

**TensorFlow only**
- The prompt is still added on top of `max_length`, but the total is now capped at what the model can hold. Before, the default `max_length` of 448 plus any prompt could run past the limit.

**Not changed:** without a prompt, a `max_new_tokens` above 448 can still hit the original `IndexError` if the model never stops. I left this alone because such calls work today whenever the model stops early, and an error would break them. A warning there would be a reasonable follow-up.
~~~

Session completed.
