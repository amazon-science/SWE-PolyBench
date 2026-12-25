# huggingface__transformers-29311

Local evaluation result: resolved.

Submitted patch SHA-256: `fe3a6f2df4462206ea6ad73ab6c194a92c992bc9c6cb1209e4d69b31fb50330f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rnE "in self\.all_special_(ids|tokens)|all_special_ids" src --include=*.py; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; grep -n "_decode\|def convert_ids_to_tokens" -A45 src/transformers/models/wav2vec2/tokenization_wav2vec2.py | sed -n 1,330p; grep -rln "skip_special_tokens" tests/models/*/test_tokenization* tests/test_tokenization_common.py
~~~

#### 3. bash

~~~
cd /testbed; grep -n "def test\|skip_special\|^class" tests/models/wav2vec2/test_tokenization_wav2vec2.py tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py; sed -n 60,140p tests/models/wav2vec2/test_tokenization_wav2vec2.py; sed -n 365,480p tests/models/wav2vec2/test_tokenization_wav2vec2.py
~~~

**Result 1**

~~~
exit code 0, 3.1s
b27aa206d [`docs`] Add starcoder2 docs (#29454)
2a002d073 [`Docs` / `Awq`] Add docs on exllamav2 + AWQ (#29474)
00bf44270 [FIX] `offload_weight()` takes from 3 to 4 positional arguments but 5 were given (#29457)
src/transformers/models/code_llama/tokenization_code_llama.py:271:            if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/code_llama/tokenization_code_llama.py:332:            if token in self.all_special_tokens:
src/transformers/models/udop/tokenization_udop.py:445:        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/udop/tokenization_udop.py:489:            if token in self.all_special_tokens:
src/transformers/models/gpt_sw3/tokenization_gpt_sw3.py:236:            if token in self.all_special_tokens:
src/transformers/models/speecht5/tokenization_speecht5.py:188:            if token in self.all_special_tokens:
src/transformers/models/t5/tokenization_t5.py:394:        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/t5/tokenization_t5.py:441:            if token in self.all_special_tokens:
src/transformers/models/reformer/tokenization_reformer.py:163:            if token in self.all_special_tokens:
src/transformers/models/barthez/tokenization_barthez.py:262:            if token in self.all_special_tokens:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:437:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:898:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/models/speech_to_text/tokenization_speech_to_text.py:207:            if token in self.all_special_tokens:
src/transformers/models/whisper/tokenization_whisper_fast.py:226:        timestamp_begin = self.all_special_ids[-1] + 1
src/transformers/models/whisper/tokenization_whisper_fast.py:269:        timestamp_begin = self.all_special_ids[-1] + 1
src/transformers/models/whisper/tokenization_whisper_fast.py:632:        special_token_id = next((x for x in prompt_text_ids if x >= self.all_special_ids[0]), None)
src/transformers/models/whisper/tokenization_whisper.py:546:        timestamp_begin = self.all_special_ids[-1] + 1
src/transformers/models/whisper/tokenization_whisper.py:588:        timestamp_begin = self.all_special_ids[-1] + 1
src/transformers/models/whisper/tokenization_whisper.py:748:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/models/whisper/tokenization_whisper.py:862:        special_token_id = next((x for x in prompt_text_ids if x >= self.all_special_ids[0]), None)
src/transformers/models/whisper/tokenization_whisper.py:915:    all_special_ids = set(tokenizer.all_special_ids)
src/transformers/models/whisper/tokenization_whisper.py:964:            if token in all_special_ids:
src/transformers/models/marian/tokenization_marian.py:278:            if token in self.all_special_tokens:
src/transformers/models/marian/tokenization_marian.py:384:        all_special_ids = set(self.all_special_ids)  # call it once instead of inside list comp
src/transformers/models/marian/tokenization_marian.py:385:        all_special_ids.remove(self.unk_token_id)  # <unk> is only sometimes special
src/transformers/models/marian/tokenization_marian.py:386:        return [1 if x in all_special_ids else 0 for x in seq]
src/transformers/models/bert_generation/tokenization_bert_generation.py:162:            if token in self.all_special_tokens:
src/transformers/models/fnet/tokenization_fnet.py:221:            if token in self.all_special_tokens:
src/transformers/models/esm/tokenization_esm.py:143:            return [1 if token in self.all_special_ids else 0 for token in token_ids_0]
src/transformers/models/albert/tokenization_albert.py:261:            if token in self.all_special_tokens:
src/transformers/models/mbart50/tokenization_mbart50.py:241:            if token in self.all_special_tokens:
src/transformers/models/siglip/tokenization_siglip.py:311:        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/siglip/tokenization_siglip.py:358:            if token in self.all_special_tokens:
src/transformers/models/big_bird/tokenization_big_bird.py:192:            if token in self.all_special_tokens:
src/transformers/models/big_bird/tokenization_big_bird.py:222:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/models/gemma/tokenization_gemma.py:183:            if skip_special_tokens and ids in self.all_special_ids:
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:443:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/models/camembert/tokenization_camembert.py:212:            if token in self.all_special_tokens:
src/transformers/models/llama/tokenization_llama.py:260:        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/llama/tokenization_llama.py:304:            if token in self.all_special_tokens:
src/transformers/models/pegasus/tokenization_pegasus_fast.py:170:        all_special_ids = set(self.all_special_ids)  # call it once instead of inside list comp
src/transformers/models/pegasus/tokenization_pegasus_fast.py:171:        all_special_ids.remove(self.unk_token_id)  # <unk> is only sometimes special
src/transformers/models/pegasus/tokenization_pegasus_fast.py:173:        if all_special_ids != set(range(len(self.additional_special_tokens) + 3)):
src/transformers/models/pegasus/tokenization_pegasus_fast.py:176:                f" {len(self.additional_special_tokens)} additional_special_tokens, but got {all_special_ids}"
src/transformers/models/pegasus/tokenization_pegasus_fast.py:179:        return [1 if x in all_special_ids else 0 for x in seq]
src/transformers/models/pegasus/tokenization_pegasus.py:226:            if token in self.all_special_tokens:
src/transformers/models/pegasus/tokenization_pegasus.py:239:        all_special_ids = set(self.all_special_ids)  # call it once instead of inside list comp
src/transformers/models/pegasus/tokenization_pegasus.py:240:        all_special_ids.remove(self.unk_token_id)  # <unk> is only sometimes special
src/transformers/models/pegasus/tokenization_pegasus.py:242:        return [1 if x in all_special_ids else 0 for x in seq]
src/transformers/models/bartpho/tokenization_bartpho.py:324:                    if token not in self.all_special_tokens:
src/transformers/models/m2m_100/tokenization_m2m_100.py:233:            if token in self.all_special_tokens:
src/transformers/models/seamless_m4t/tokenization_seamless_m4t.py:464:        if len(tokens) > 1 and tokens[0] == SPIECE_UNDERLINE and tokens[1] in self.all_special_tokens:
src/transformers/models/xlnet/tokenization_xlnet.py:271:            if skip_special_tokens and token in self.all_special_ids:
src/transformers/pipelines/automatic_speech_recognition.py:109:    sequence = [tok_id for tok_id in sequences[0][0].tolist() if tok_id not in tokenizer.all_special_ids]
src/transformers/pipelines/automatic_speech_recognition.py:111:        new_sequence = [tok_id for tok_id in new_seq[0].tolist() if tok_id not in tokenizer.all_special_ids]
src/transformers/tokenization_utils_base.py:1352:        all_toks = [str(s) for s in self.all_special_tokens_extended]
src/transformers/tokenization_utils_base.py:1356:    def all_special_ids(self) -> List[int]:
src/transformers/tokenization_utils_base.py:3834:        all_special_ids = self.all_special_ids  # cache the property
src/transformers/tokenization_utils_base.py:3836:        special_tokens_mask = [1 if token in all_special_ids else 0 for token in token_ids_0]
src/transformers/tokenization_utils_fast.py:170:            token for token in self.all_special_tokens_extended if token not in encoder and token not in tokens_to_add
src/transformers/tokenization_utils_fast.py:390:            if skip_special_tokens and index in self.all_special_ids:
src/transformers/tokenization_utils.py:368:            [token for token in self.all_special_tokens_extended if token not in self._added_tokens_encoder],
src/transformers/tokenization_utils.py:479:                    is_special = token in self.all_special_tokens or special_tokens
src/transformers/tokenization_utils.py:499:            if token.special and str(token) not in self.all_special_tokens:
src/transformers/tokenization_utils.py:977:            if skip_special_tokens and index in self.all_special_ids:
src/transformers/tokenization_utils.py:1012:            if skip_special_tokens and token in self.all_special_ids:
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
418:    def _decode(
419-        self,
420-        token_ids: List[int],
421-        skip_special_tokens: bool = False,
422-        clean_up_tokenization_spaces: bool = None,
423-        group_tokens: bool = True,
424-        spaces_between_special_tokens: bool = False,
425-        output_word_offsets: Optional[bool] = False,
426-        output_char_offsets: Optional[bool] = False,
427-    ) -> str:
428-        """
429:        special _decode function is needed for Wav2Vec2Tokenizer because added tokens should be treated exactly the
430-        same as tokens of the base vocabulary and therefore the function `convert_tokens_to_string` has to be called on
431-        the whole token list and not individually on added tokens
432-        """
433-        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)
434-
435-        result = []
436-        for token in filtered_tokens:
437-            if skip_special_tokens and token in self.all_special_ids:
438-                continue
439-            result.append(token)
440-
441-        string_output = self.convert_tokens_to_string(
442-            result,
443-            group_tokens=group_tokens,
444-            spaces_between_special_tokens=spaces_between_special_tokens,
445-            output_word_offsets=output_word_offsets,
446-            output_char_offsets=output_char_offsets,
447-        )
448-
449-        text = string_output["text"]
450-
451-        clean_up_tokenization_spaces = (
452-            clean_up_tokenization_spaces
453-            if clean_up_tokenization_spaces is not None
454-            else self.clean_up_tokenization_spaces
455-        )
456-        if clean_up_tokenization_spaces:
457-            text = self.clean_up_tokenization(text)
458-
459-        if output_word_offsets or output_char_offsets:
460-            return Wav2Vec2CTCTokenizerOutput(
461-                text=text,
462-                char_offsets=string_output["char_offsets"],
463-                word_offsets=string_output["word_offsets"],
464-            )
465-        else:
466-            return text
467-
468-    # overwritten from `tokenization_utils_base.py` because tokenizer can output
469-    # `ModelOutput` which should not be a list for batched output and
470-    # because we need docs for `output_char_offsets` here
471:    def batch_decode(
472-        self,
473-        sequences: Union[List[int], List[List[int]], "np.ndarray", "torch.Tensor", "tf.Tensor"],
474-        skip_special_tokens: bool = False,
475-        clean_up_tokenization_spaces: bool = None,
476-        output_char_offsets: bool = False,
477-        output_word_offsets: bool = False,
478-        **kwargs,
479-    ) -> List[str]:
480-        """
481-        Convert a list of lists of token ids into a list of strings by calling decode.
482-
483-        Args:
484-            sequences (`Union[List[int], List[List[int]], np.ndarray, torch.Tensor, tf.Tensor]`):
485-                List of tokenized input ids. Can be obtained using the `__call__` method.
486-            skip_special_tokens (`bool`, *optional*, defaults to `False`):
487-                Whether or not to remove special tokens in the decoding.
488-            clean_up_tokenization_spaces (`bool`, *optional*):
489-                Whether or not to clean up the tokenization spaces.
490-            output_char_offsets (`bool`, *optional*, defaults to `False`):
491-                Whether or not to output character offsets. Character offsets can be used in combination with the
492-                sampling rate and model downsampling rate to compute the time-stamps of transcribed characters.
493-
494-                <Tip>
495-
496-                Please take a look at the Example of [`~Wav2Vec2CTCTokenizer.decode`] to better understand how to make
497:                use of `output_char_offsets`. [`~Wav2Vec2CTCTokenizer.batch_decode`] works the same way with batched
498-                output.
499-
500-                </Tip>
501-
502-            output_word_offsets (`bool`, *optional*, defaults to `False`):
503-                Whether or not to output word offsets. Word offsets can be used in combination with the sampling rate
504-                and model downsampling rate to compute the time-stamps of transcribed words.
505-
506-                <Tip>
507-
508-                Please take a look at the Example of [`~Wav2Vec2CTCTokenizer.decode`] to better understand how to make
509:                use of `output_word_offsets`. [`~Wav2Vec2CTCTokenizer.batch_decode`] works the same way with batched
510-                output.
511-
512-                </Tip>
513-
514-            kwargs (additional keyword arguments, *optional*):
515-                Will be passed to the underlying model specific decode method.
516-
517-        Returns:
518-            `List[str]` or [`~models.wav2vec2.tokenization_wav2vec2.Wav2Vec2CTCTokenizerOutput`]: The list of decoded
519-            sentences. Will be a [`~models.wav2vec2.tokenization_wav2vec2.Wav2Vec2CTCTokenizerOutput`] when
520-            `output_char_offsets == True` or `output_word_offsets == True`.
521-        """
522:        batch_decoded = [
523-            self.decode(
524-                seq,
525-                skip_special_tokens=skip_special_tokens,
526-                clean_up_tokenization_spaces=clean_up_tokenization_spaces,
527-                output_char_offsets=output_char_offsets,
528-                output_word_offsets=output_word_offsets,
529-                **kwargs,
530-            )
531-            for seq in sequences
532-        ]
533-        if output_char_offsets or output_word_offsets:
534-            # transform list of dicts to dict of lists
535:            return Wav2Vec2CTCTokenizerOutput({k: [d[k] for d in batch_decoded] for k in batch_decoded[0]})
536-
537:        return batch_decoded
538-
539-    # overwritten from `tokenization_utils_base.py` because we need docs for `output_char_offsets`
540-    # and `output_word_offsets` here
541-    def decode(
542-        self,
543-        token_ids: Union[int, List[int], "np.ndarray", "torch.Tensor", "tf.Tensor"],
544-        skip_special_tokens: bool = False,
545-        clean_up_tokenization_spaces: bool = None,
546-        output_char_offsets: bool = False,
547-        output_word_offsets: bool = False,
548-        **kwargs,
549-    ) -> str:
550-        """
551-        Converts a sequence of ids in a string, using the tokenizer and vocabulary with options to remove special
552-        tokens and clean up tokenization spaces.
553-
554-        Similar to doing `self.convert_tokens_to_string(self.convert_ids_to_tokens(token_ids))`.
555-
556-        Args:
557-            token_ids (`Union[int, List[int], np.ndarray, torch.Tensor, tf.Tensor]`):
558-                List of tokenized input ids. Can be obtained using the `__call__` method.
559-            skip_special_tokens (`bool`, *optional*, defaults to `False`):
560-                Whether or not to remove special tokens in the decoding.
561-            clean_up_tokenization_spaces (`bool`, *optional*):
562-                Whether or not to clean up the tokenization spaces.
563-            output_char_offsets (`bool`, *optional*, defaults to `False`):
564-                Whether or not to output character offsets. Character offsets can be used in combination with the
565-                sampling rate and model downsampling rate to compute the time-stamps of transcribed characters.
566-
567-                <Tip>
568-
569-                Please take a look at the example below to better understand how to make use of `output_char_offsets`.
570-
571-                </Tip>
572-
573-            output_word_offsets (`bool`, *optional*, defaults to `False`):
574-                Whether or not to output word offsets. Word offsets can be used in combination with the sampling rate
575-                and model downsampling rate to compute the time-stamps of transcribed words.
576-
577-                <Tip>
578-
579-                Please take a look at the example below to better understand how to make use of `output_word_offsets`.
580-
581-                </Tip>
582-
--
637:        return self._decode(
638-            token_ids=token_ids,
639-            skip_special_tokens=skip_special_tokens,
640-            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
641-            output_char_offsets=output_char_offsets,
642-            output_word_offsets=output_word_offsets,
643-            **kwargs,
644-        )
645-
646-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
647-        if not os.path.isdir(save_directory):
648-            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
649-            return
650-        vocab_file = os.path.join(
651-            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
652-        )
653-
654-        with open(vocab_file, "w", encoding="utf-8") as f:
655-            f.write(json.dumps(self.vocab, indent=2, sort_keys=True, ensure_ascii=False) + "\n")
656-
657-        return (vocab_file,)
658-
659-
660-class Wav2Vec2Tokenizer(PreTrainedTokenizer):
661-    """
662-    Constructs a Wav2Vec2 tokenizer.
663-
664-    This tokenizer inherits from [`PreTrainedTokenizer`] which contains some of the main methods. Users should refer to
665-    the superclass for more information regarding such methods.
666-
667-    Args:
668-        vocab_file (`str`):
669-            File containing the vocabulary.
670-        bos_token (`str`, *optional*, defaults to `"<s>"`):
671-            The beginning of sentence token.
672-        eos_token (`str`, *optional*, defaults to `"</s>"`):
673-            The end of sentence token.
674-        unk_token (`str`, *optional*, defaults to `"<unk>"`):
675-            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
676-            token instead.
677-        pad_token (`str`, *optional*, defaults to `"<pad>"`):
678-            The token used for padding, for example when batching sequences of different lengths.
679-        word_delimiter_token (`str`, *optional*, defaults to `"|"`):
680-            The token used for defining the end of a word.
681-        do_lower_case (`bool`, *optional*, defaults to `False`):
682-            Whether or not to lowercase the output when decoding.
--
882:    def _decode(
883-        self,
884-        token_ids: List[int],
885-        skip_special_tokens: bool = False,
886-        clean_up_tokenization_spaces: bool = None,
887-        **kwargs,
888-    ) -> str:
889-        """
890:        special _decode function is needed for Wav2Vec2Tokenizer because added tokens should be treated exactly the
891-        same as tokens of the base vocabulary and therefore the function `convert_tokens_to_string` has to be called on
892-        the whole token list and not individually on added tokens
893-        """
894-        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)
895-
896-        result = []
897-        for token in filtered_tokens:
898-            if skip_special_tokens and token in self.all_special_ids:
899-                continue
900-            result.append(token)
901-
902-        text = self.convert_tokens_to_string(result)
903-
904-        clean_up_tokenization_spaces = (
905-            clean_up_tokenization_spaces
906-            if clean_up_tokenization_spaces is not None
907-            else self.clean_up_tokenization_spaces
908-        )
909-        if clean_up_tokenization_spaces:
910-            clean_text = self.clean_up_tokenization(text)
911-            return clean_text
912-        else:
913-            return text
914-
915-    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
916-        if not os.path.isdir(save_directory):
917-            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
918-            return
919-        vocab_file = os.path.join(
920-            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
921-        )
922-
923-        with open(vocab_file, "w", encoding="utf-8") as f:
924-            f.write(json.dumps(self.encoder, indent=2, sort_keys=True, ensure_ascii=False) + "\n")
925-
926-        return (vocab_file,)
tests/models/blenderbot/test_tokenization_blenderbot.py
tests/models/blenderbot_small/test_tokenization_blenderbot_small.py
tests/models/byt5/test_tokenization_byt5.py
tests/models/canine/test_tokenization_canine.py
tests/models/clvp/test_tokenization_clvp.py
tests/models/code_llama/test_tokenization_code_llama.py
tests/models/deberta/test_tokenization_deberta.py
tests/models/fsmt/test_tokenization_fsmt.py
tests/models/gemma/test_tokenization_gemma.py
tests/models/layoutlmv2/test_tokenization_layoutlmv2.py
tests/models/layoutlmv3/test_tokenization_layoutlmv3.py
tests/models/layoutxlm/test_tokenization_layoutxlm.py
tests/models/llama/test_tokenization_llama.py
tests/models/m2m_100/test_tokenization_m2m_100.py
tests/models/marian/test_tokenization_marian.py
tests/models/markuplm/test_tokenization_markuplm.py
tests/models/mbart/test_tokenization_mbart.py
tests/models/mbart50/test_tokenization_mbart50.py
tests/models/mgp_str/test_tokenization_mgp_str.py
tests/models/nllb/test_tokenization_nllb.py
tests/models/plbart/test_tokenization_plbart.py
tests/models/seamless_m4t/test_tokenization_seamless_m4t.py
tests/models/speech_to_text/test_tokenization_speech_to_text.py
tests/models/speecht5/test_tokenization_speecht5.py
tests/models/t5/test_tokenization_t5.py
tests/models/tapas/test_tokenization_tapas.py
tests/models/udop/test_tokenization_udop.py
tests/models/vits/test_tokenization_vits.py
tests/models/whisper/test_tokenization_whisper.py
tests/test_tokenization_common.py

~~~

**Result 3**

~~~
exit code 0, 0.2s
tests/models/wav2vec2/test_tokenization_wav2vec2.py:57:class Wav2Vec2TokenizerTest(unittest.TestCase):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:77:    def test_tokenizer_decode(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:90:    def test_tokenizer_decode_special(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:121:    def test_tokenizer_decode_added_tokens(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:151:    def test_call(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:177:    def test_padding(self, max_length=50):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:236:    def test_save_pretrained(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:256:    def test_get_vocab(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:269:    def test_save_and_load_tokenizer(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:316:    def test_tokenizer_slow_store_full_signature(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:324:    def test_zero_mean_unit_variance_normalization(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:338:    def test_return_attention_mask(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:356:    def test_pretrained_checkpoints_are_set_correctly(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:369:class Wav2Vec2CTCTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:390:    def test_tokenizer_add_token_chars(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:406:    def test_tokenizer_add_token_words(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:422:    def test_tokenizer_decode(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:434:    def test_tokenizer_decode_special(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:453:    def test_tokenizer_decode_added_tokens(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:468:    def test_special_characters_in_vocab(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:493:    def test_offsets(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:555:    def test_word_offsets_from_char_offsets(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:591:    def test_offsets_batch(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:639:    def test_offsets_integration(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:705:    def test_pretrained_model_lists(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:710:    def test_add_tokens_tokenizer(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:765:    def test_tf_encode_plus_sent_to_model(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:769:    def test_torch_encode_plus_sent_to_model(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:772:    def test_convert_tokens_to_string_format(self):
tests/models/wav2vec2/test_tokenization_wav2vec2.py:783:    def test_nested_vocab(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:30:class Wav2Vec2PhonemeCTCTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:89:    def test_tokenizer_add_new_tokens(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:104:    def test_phonemize(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:111:    def test_encode(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:118:    def test_encode_decode(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:127:    def test_decode(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:139:    def test_phonemize_with_word_del(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:149:    def test_encode_with_del(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:159:    def test_decode_with_del(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:184:    def test_encode_decode_with_del(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:197:    def test_encode_decode_with_del_filter(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:210:    def test_change_phonemizer_lang(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:227:    def test_case_insensitive(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:237:    def test_tokenizer_decode_added_tokens(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:257:    def test_offsets(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:289:    def test_offsets_batch(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:327:    def test_added_tokens_do_lower_case(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:331:    def test_encode_decode_with_spaces(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:335:    def test_internal_consistency(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:339:    def test_pretrained_model_lists(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:343:    def test_add_tokens_tokenizer(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:395:    def test_tf_encode_plus_sent_to_model(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:399:    def test_torch_encode_plus_sent_to_model(self):
tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:402:    def test_convert_tokens_to_string_format(self):
    def setUp(self):
        super().setUp()

        vocab = "<pad> <s> </s> <unk> | E T A O N I H S R D L U M W C F G Y P B V K ' X J Q Z".split(" ")
        vocab_tokens = dict(zip(vocab, range(len(vocab))))

        self.special_tokens_map = {"pad_token": "<pad>", "unk_token": "<unk>", "bos_token": "<s>", "eos_token": "</s>"}

        self.tmpdirname = tempfile.mkdtemp()
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return Wav2Vec2Tokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def test_tokenizer_decode(self):
        # TODO(PVP) - change to facebook
        tokenizer = Wav2Vec2Tokenizer.from_pretrained("facebook/wav2vec2-base-960h")

        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, tokenizer.word_delimiter_token_id, 24, 22, 5, 77],
        ]
        tokens = tokenizer.decode(sample_ids[0])
        batch_tokens = tokenizer.batch_decode(sample_ids)
        self.assertEqual(tokens, batch_tokens[0])
        self.assertEqual(batch_tokens, ["HELLO<unk>", "BYE BYE<unk>"])

    def test_tokenizer_decode_special(self):
        # TODO(PVP) - change to facebook
        tokenizer = Wav2Vec2Tokenizer.from_pretrained("facebook/wav2vec2-base-960h")

        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, tokenizer.word_delimiter_token_id, 24, 22, 5, 77],
        ]
        sample_ids_2 = [
            [11, 5, 5, 5, 5, 5, 15, 15, 15, tokenizer.pad_token_id, 15, 8, 98],
            [
                24,
                22,
                5,
                tokenizer.pad_token_id,
                tokenizer.pad_token_id,
                tokenizer.pad_token_id,
                tokenizer.word_delimiter_token_id,
                24,
                22,
                5,
                77,
                tokenizer.word_delimiter_token_id,
            ],
        ]

        batch_tokens = tokenizer.batch_decode(sample_ids)
        batch_tokens_2 = tokenizer.batch_decode(sample_ids_2)
        self.assertEqual(batch_tokens, batch_tokens_2)
        self.assertEqual(batch_tokens, ["HELLO<unk>", "BYE BYE<unk>"])

    def test_tokenizer_decode_added_tokens(self):
        tokenizer = Wav2Vec2Tokenizer.from_pretrained("facebook/wav2vec2-base-960h")
        tokenizer.add_tokens(["!", "?"])
        tokenizer.add_special_tokens({"cls_token": "$$$"})

        sample_ids = [
            [
                11,
                5,
                15,
                tokenizer.pad_token_id,
                15,
                8,
                98,
                32,
                32,
                33,
                tokenizer.word_delimiter_token_id,
                32,
                32,
            # attention_mask
            self.assertEqual(tokenizer.return_attention_mask, config.feat_extract_norm == "layer")


class Wav2Vec2CTCTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = Wav2Vec2CTCTokenizer
    test_rust_tokenizer = False

    def setUp(self):
        super().setUp()

        vocab = "<pad> <s> </s> <unk> | E T A O N I H S R D L U M W C F G Y P B V K ' X J Q Z".split(" ")
        vocab_tokens = dict(zip(vocab, range(len(vocab))))

        self.special_tokens_map = {"pad_token": "<pad>", "unk_token": "<unk>", "bos_token": "<s>", "eos_token": "</s>"}

        self.tmpdirname = tempfile.mkdtemp()
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return Wav2Vec2CTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def test_tokenizer_add_token_chars(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-base-960h")

        # check adding a single token
        tokenizer.add_tokens("x")
        token_ids = tokenizer("C x A").input_ids
        self.assertEqual(token_ids, [19, 4, 32, 4, 7])

        tokenizer.add_tokens(["a", "b", "c"])
        token_ids = tokenizer("C a A c").input_ids
        self.assertEqual(token_ids, [19, 4, 33, 4, 7, 4, 35])

        tokenizer.add_tokens(["a", "b", "c"])
        token_ids = tokenizer("CaA c").input_ids
        self.assertEqual(token_ids, [19, 33, 7, 4, 35])

    def test_tokenizer_add_token_words(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-base-960h")

        # check adding a single token
        tokenizer.add_tokens("xxx")
        token_ids = tokenizer("C xxx A B").input_ids
        self.assertEqual(token_ids, [19, 4, 32, 4, 7, 4, 24])

        tokenizer.add_tokens(["aaa", "bbb", "ccc"])
        token_ids = tokenizer("C aaa A ccc B B").input_ids
        self.assertEqual(token_ids, [19, 4, 33, 4, 7, 4, 35, 4, 24, 4, 24])

        tokenizer.add_tokens(["aaa", "bbb", "ccc"])
        token_ids = tokenizer("CaaaA ccc B B").input_ids
        self.assertEqual(token_ids, [19, 33, 7, 4, 35, 4, 24, 4, 24])

    def test_tokenizer_decode(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-base-960h")

        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, tokenizer.word_delimiter_token_id, 24, 22, 5, 77],
        ]
        tokens = tokenizer.decode(sample_ids[0])
        batch_tokens = tokenizer.batch_decode(sample_ids)
        self.assertEqual(tokens, batch_tokens[0])
        self.assertEqual(batch_tokens, ["HELLO<unk>", "BYE BYE<unk>"])

    def test_tokenizer_decode_special(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-base-960h")

        # fmt: off
        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, tokenizer.word_delimiter_token_id, 24, 22, 5, 77],
        ]
        sample_ids_2 = [
            [11, 5, 5, 5, 5, 5, 15, 15, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, tokenizer.pad_token_id, tokenizer.pad_token_id, tokenizer.pad_token_id, tokenizer.word_delimiter_token_id, 24, 22, 5, 77, tokenizer.word_delimiter_token_id],
        ]
        # fmt: on

        batch_tokens = tokenizer.batch_decode(sample_ids)
        batch_tokens_2 = tokenizer.batch_decode(sample_ids_2)
        self.assertEqual(batch_tokens, batch_tokens_2)
        self.assertEqual(batch_tokens, ["HELLO<unk>", "BYE BYE<unk>"])

    def test_tokenizer_decode_added_tokens(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-base-960h")
        tokenizer.add_tokens(["!", "?"])
        tokenizer.add_special_tokens({"cls_token": "$$$"})

        # fmt: off
        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98, 32, 32, 33, tokenizer.word_delimiter_token_id, 32, 32, 33, 34, 34],
            [24, 22, 5, tokenizer.word_delimiter_token_id, 24, 22, 5, 77, tokenizer.pad_token_id, 34, 34],
        ]
        # fmt: on
        batch_tokens = tokenizer.batch_decode(sample_ids)

        self.assertEqual(batch_tokens, ["HELLO<unk>!?!?$$$", "BYE BYE<unk>$$$"])

    def test_special_characters_in_vocab(self):
        sent = "ʈʰ æ æ̃ ˧ kʰ"

        vocab_dict = {k: v for v, k in enumerate(set(sent.split()))}
        vocab_file = os.path.join(self.tmpdirname, "vocab_special.json")

        with open(vocab_file, "w") as f:
            json.dump(vocab_dict, f)

        tokenizer = Wav2Vec2CTCTokenizer(vocab_file)  # , unk_token="<unk>")

        expected_sent = tokenizer.decode(tokenizer(sent).input_ids, spaces_between_special_tokens=True)
        self.assertEqual(sent, expected_sent)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 940,1060p src/transformers/tokenization_utils.py; sed -n 1310,1375p src/transformers/tokenization_utils_base.py; for f in "whisper/tokenization_whisper.py 730,785" "big_bird/tokenization_big_bird.py 203,260" "xlnet/tokenization_xlnet.py 248,310" "gemma/tokenization_gemma.py 165,215" "wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py 295,480"; do set -- $f; echo "=== $1"; sed -n $2p src/transformers/models/$1; done
~~~

**Result 4**

~~~
exit code 0, 0.5s
            return super().get_special_tokens_mask(
                token_ids_0=token_ids_0, token_ids_1=token_ids_1, already_has_special_tokens=True
            )
        return [0] * ((len(token_ids_1) if token_ids_1 else 0) + len(token_ids_0))

    @overload
    def convert_ids_to_tokens(self, ids: int, skip_special_tokens: bool = False) -> str:
        ...

    @overload
    def convert_ids_to_tokens(self, ids: List[int], skip_special_tokens: bool = False) -> List[str]:
        ...

    def convert_ids_to_tokens(
        self, ids: Union[int, List[int]], skip_special_tokens: bool = False
    ) -> Union[str, List[str]]:
        """
        Converts a single index or a sequence of indices in a token or a sequence of tokens, using the vocabulary and
        added tokens.

        Args:
            ids (`int` or `List[int]`):
                The token id (or token ids) to convert to tokens.
            skip_special_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not to remove special tokens in the decoding.

        Returns:
            `str` or `List[str]`: The decoded token(s).
        """
        if isinstance(ids, int):
            if ids in self._added_tokens_decoder:
                return self._added_tokens_decoder[ids].content
            else:
                return self._convert_id_to_token(ids)
        tokens = []
        for index in ids:
            index = int(index)
            if skip_special_tokens and index in self.all_special_ids:
                continue
            if index in self._added_tokens_decoder:
                tokens.append(self._added_tokens_decoder[index].content)
            else:
                tokens.append(self._convert_id_to_token(index))
        return tokens

    def _convert_id_to_token(self, index: int) -> str:
        raise NotImplementedError

    def convert_tokens_to_string(self, tokens: List[str]) -> str:
        return " ".join(tokens)

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        spaces_between_special_tokens: bool = True,
        **kwargs,
    ) -> str:
        self._decode_use_source_tokenizer = kwargs.pop("use_source_tokenizer", False)

        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)
        legacy_added_tokens = set(self._added_tokens_encoder.keys()) - set(self.all_special_tokens) | {
            token for token in self.additional_special_tokens if self.convert_tokens_to_ids(token) >= self.vocab_size
        }
        # To avoid mixing byte-level and unicode for byte-level BPT
        # we need to build string separately for added tokens and byte-level tokens
        # cf. https://github.com/huggingface/transformers/issues/1133
        sub_texts = []
        current_sub_text = []
        # TODO @ArthurZ in version 5, special tokens should be handled in convert_tokens_to_string, while _convert_tokens_to_string
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            if token in legacy_added_tokens:
                if current_sub_text:
                    string = self.convert_tokens_to_string(current_sub_text)
                    if len(string) > 0:
                        sub_texts.append(string)
                    current_sub_text = []
                sub_texts.append(token)
            else:
                current_sub_text.append(token)
        if current_sub_text:
            sub_texts.append(self.convert_tokens_to_string(current_sub_text))

        if spaces_between_special_tokens:
            text = " ".join(sub_texts)
        else:
            text = "".join(sub_texts)

        clean_up_tokenization_spaces = (
            clean_up_tokenization_spaces
            if clean_up_tokenization_spaces is not None
            else self.clean_up_tokenization_spaces
        )
        if clean_up_tokenization_spaces:
            clean_text = self.clean_up_tokenization(text)
            return clean_text
        else:
            return text
        """
        `Dict[str, Union[str, tokenizers.AddedToken, List[Union[str, tokenizers.AddedToken]]]]`: A dictionary mapping
        special token class attributes (`cls_token`, `unk_token`, etc.) to their values (`'<unk>'`, `'<cls>'`, etc.).

        Don't convert tokens of `tokenizers.AddedToken` type to string so they can be used to control more finely how
        special tokens are tokenized.
        """
        set_attr = {}
        for attr in self.SPECIAL_TOKENS_ATTRIBUTES:
            attr_value = getattr(self, "_" + attr)
            if attr_value:
                set_attr[attr] = attr_value
        return set_attr

    @property
    def all_special_tokens_extended(self) -> List[Union[str, AddedToken]]:
        """
        `List[Union[str, tokenizers.AddedToken]]`: All the special tokens (`'<unk>'`, `'<cls>'`, etc.), the order has
        nothing to do with the index of each tokens. If you want to know the correct indices, check
        `self.added_tokens_encoder`. We can't create an order anymore as the keys are `AddedTokens` and not `Strings`.

        Don't convert tokens of `tokenizers.AddedToken` type to string so they can be used to control more finely how
        special tokens are tokenized.
        """
        all_tokens = []
        seen = set()
        for value in self.special_tokens_map_extended.values():
            if isinstance(value, (list, tuple)):
                tokens_to_add = [token for token in value if str(token) not in seen]
            else:
                tokens_to_add = [value] if str(value) not in seen else []
            seen.update(map(str, tokens_to_add))
            all_tokens.extend(tokens_to_add)
        return all_tokens

    @property
    def all_special_tokens(self) -> List[str]:
        """
        `List[str]`: A list of the unique special tokens (`'<unk>'`, `'<c
...[8408 characters omitted]...
: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. An XLNet sequence has the following format:

        - single sequence: `X <sep> <cls>`
        - pair of sequences: `A <sep> B <sep> <cls>`

        Args:
            token_ids_0 (`List[int]`):
                List of IDs to which the special tokens will be added.
=== gemma/tokenization_gemma.py
        return self.sp_model.piece_to_id(token)

    # Copied from transformers.models.llama.tokenization_llama.LlamaTokenizer._convert_id_to_token
    def _convert_id_to_token(self, index):
        """Converts an index (integer) in a token (str) using the vocab."""
        token = self.sp_model.IdToPiece(index)
        return token

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        spaces_between_special_tokens: bool = False,
        **kwargs,
    ) -> str:
        sub_texts = []
        current_sub_text = []
        for ids in token_ids:
            if skip_special_tokens and ids in self.all_special_ids:
                continue
            if ids in self._added_tokens_decoder:
                if current_sub_text:
                    sub_texts.append(self.sp_model.decode(current_sub_text))
                sub_texts.append(self._added_tokens_decoder[ids].content)
                current_sub_text = []
            else:
                current_sub_text.append(ids)
        if current_sub_text:
            sub_texts.append(self.sp_model.decode(current_sub_text))

        if spaces_between_special_tokens:
            sub_texts = " ".join(sub_texts)
        else:
            sub_texts = "".join(sub_texts)

        return sub_texts

    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        current_sub_tokens = []
        out_string = ""
        for token in tokens:
            # make sure that special tokens are not decoded using sentencepiece model
            if token in self._added_tokens_encoder:
                out_string += self.sp_model.decode(current_sub_tokens) + token
                current_sub_tokens = []
            else:
                current_sub_tokens.append(token)
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string

=== wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
            return None
        return str(self._word_delimiter_token)

    @property
    def word_delimiter_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the word_delimiter_token in the vocabulary. Returns `None` if the token has not been
        set.
        """
        if self._word_delimiter_token is None:
            return None
        return self.convert_tokens_to_ids(self.word_delimiter_token)

    @word_delimiter_token.setter
    def word_delimiter_token(self, value):
        self._word_delimiter_token = value

    @word_delimiter_token_id.setter
    def word_delimiter_token_id(self, value):
        self._word_delimiter_token = self.convert_tokens_to_ids(value)

    @property
    def phone_delimiter_token(self) -> str:
        """
        `str`: Word delimiter token. Log an error if used while not having been set.
        """
        if self._phone_delimiter_token is None:
            if self.verbose:
                logger.error("Using phone_delimiter_token, but it is not set yet.")
            return None
        return str(self._phone_delimiter_token)

    @property
    def phone_delimiter_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the phone_delimiter_token in the vocabulary. Returns `None` if the token has not been
        set.
        """
        if self._phone_delimiter_token is None:
            return None
        return self.convert_tokens_to_ids(self.phone_delimiter_token)

    @phone_delimiter_token.setter
    def phone_delimiter_token(self, value):
        self._phone_delimiter_token = value

    @phone_delimiter_token_id.setter
    def phone_delimiter_token_id(self, value):
        self._phone_delimiter_token = self.convert_tokens_to_ids(value)

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (str) in an index (integer) using the vocab."""
        return self.encoder.get(token, self.encoder.get(self.unk_token))

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(
        self,
        tokens: List[str],
        group_tokens: bool = True,
        spaces_between_special_tokens: bool = False,
        filter_word_delimiter_token: bool = True,
        output_char_offsets: bool = False,
    ) -> str:
        """
        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
        """
        # group same tokens into non-repeating tokens in CTC style decoding
        if group_tokens:
            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
        else:
            chars = tokens
            char_repetitions = len(tokens) * [1]

        # filter self.pad_token which is used as CTC-blank token
        processed_chars = list(filter(lambda char: char != self.pad_token, chars))

        # also filter self.word_delimiter_token if not not
        if filter_word_delimiter_token and self.word_delimiter_token is not None:
            processed_chars = list(filter(lambda token: token != self.word_delimiter_token, processed_chars))

        # retrieve offsets
        char_offsets = None
        if output_char_offsets:
            word_delimiter_token_for_offsets = (
                self.word_delimiter_token if filter_word_delimiter_token is True else None
            )
            char_offsets = self._compute_offsets(
                char_repetitions, chars, self.pad_token, word_delimiter_token=word_delimiter_token_for_offsets
            )

            if len(char_offsets) != len(processed_chars):
                raise ValueError(
                    f"`char_offsets`: {char_offsets} and `processed_tokens`: {processed_chars}"
                    " have to be of the same length, but are: `len(offsets)`: "
                    f"{len(char_offsets)} and `len(processed_tokens)`: {len(processed_chars)}"
                )

            # set tokens to correct processed token
            for i, char in enumerate(processed_chars):
                char_offsets[i]["char"] = char

        string = " ".join(processed_chars).strip()

        return {"text": string, "char_offsets": char_offsets}

    @staticmethod
    def _compute_offsets(
        char_repetitions: List[int], chars: List[str], ctc_token: int, word_delimiter_token: Optional[int] = None
    ) -> List[Dict[str, Union[str, int]]]:
        end_indices = np.asarray(char_repetitions).cumsum()
        start_indices = np.concatenate(([0], end_indices[:-1]))

        offsets = [
            {"char": t, "start_offset": s, "end_offset": e} for t, s, e in zip(chars, start_indices, end_indices)
        ]

        # filter out CTC token
        offsets = list(filter(lambda offsets: offsets["char"] != ctc_token, offsets))

        # filter out word delimiter token if necessary
        if word_delimiter_token is not None:
            offsets = list(filter(lambda offsets: offsets["char"] != word_delimiter_token, offsets))

        return offsets

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        group_tokens: bool = True,
        filter_word_delimiter_token: bool = True,
        spaces_between_special_tokens: bool = False,
        output_char_offsets: bool = False,
    ) -> str:
        """
        special _decode function is needed for Wav2Vec2PhonemeTokenizer because added tokens should be treated exactly
        the same as tokens of the base vocabulary and therefore the function `convert_tokens_to_string` has to be
        called on the whole token list and not individually on added tokens
        """
        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)

        result = []
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            result.append(token)

        string_output = self.convert_tokens_to_string(
            result,
            group_tokens=group_tokens,
            spaces_between_special_tokens=spaces_between_special_tokens,
            filter_word_delimiter_token=filter_word_delimiter_token,
            output_char_offsets=output_char_offsets,
        )

        text = string_output["text"]

        clean_up_tokenization_spaces = (
            clean_up_tokenization_spaces
            if clean_up_tokenization_spaces is not None
            else self.clean_up_tokenization_spaces
        )
        if clean_up_tokenization_spaces:
            text = self.clean_up_tokenization(text)

        if output_char_offsets:
            return Wav2Vec2PhonemeCTCTokenizerOutput(text=text, char_offsets=string_output["char_offsets"])
        else:
            return text

    # overwritten from `tokenization_utils_base.py` because we need docs for `output_char_offsets` here
    def decode(
        self,
        token_ids: Union[int, List[int], "np.ndarray", "torch.Tensor", "tf.Tensor"],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        output_char_offsets: bool = False,
        **kwargs,
    ) -> str:
        """
        Converts a sequence of ids in a string, using the tokenizer and vocabulary with options to remove special

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "def _decode\|def convert_ids_to_tokens" src/transformers; sed -n 30,135p tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py; sed -n 235,256p tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py; sed -n 120,175p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; sed -n 250,345p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; ls ~/.cache/huggingface/hub 2>/dev/null; python -c 'import phonemizer'; git log --oneline -8 -- tests/models/wav2vec2/test_tokenization_wav2vec2.py; grep -n "skip_special_tokens" tests/test_tokenization_common.py tests/tokenization/*.py
~~~

**Result 5**

~~~
exit code 0, 0.9s
src/transformers/models/mbart/modeling_flax_mbart.py:1017:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/mbart/modeling_flax_mbart.py:1177:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/mbart/modeling_flax_mbart.py:1442:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/t5/modeling_flax_t5.py:1054:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/t5/modeling_flax_t5.py:1199:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/t5/modeling_flax_t5.py:1677:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:418:    def _decode(
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:882:    def _decode(
src/transformers/models/cpmant/tokenization_cpmant.py:187:    def _decode(self, token_ids, **kwargs):
src/transformers/models/whisper/modeling_flax_whisper.py:943:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/whisper/modeling_flax_whisper.py:1099:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/whisper/modeling_flax_whisper.py:1349:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/whisper/tokenization_whisper_fast.py:221:    def _decode_with_timestamps(self, token_ids, skip_special_tokens=False, time_precision=0.02) -> str:
src/transformers/models/whisper/tokenization_whisper_fast.py:415:    def _decode(
src/transformers/models/whisper/tokenization_whisper_fast.py:616:    def _decode_asr(self, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/whisper/tokenization_whisper.py:541:    def _decode_with_timestamps(self, token_ids, skip_special_tokens=False, time_precision=0.02) -> str:
src/transformers/models/whisper/tokenization_whisper.py:730:    def _decode(
src/transformers/models/whisper/tokenization_whisper.py:847:    def _decode_asr(self, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/whisper/tokenization_whisper.py:882:def _decode_asr(tokenizer, model_outputs, *, return_timestamps, return_language, time_precision):
src/transformers/models/marian/modeling_flax_marian.py:947:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/marian/modeling_flax_marian.py:1104:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/marian/modeling_flax_marian.py:1371:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/musicgen/processing_musicgen.py:115:    def _decode_audio(self, audio_values, padding_mask: Optional = None) -> List[np.ndarray]:
src/transformers/models/encoder_decoder/modeling_flax_encoder_decoder.py:409:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/encoder_decoder/modeling_flax_encoder_decoder.py:583:        def _decoder_forward(
src/transformers/models/jukebox/modeling_jukebox.py:662:    def _decode(self, music_tokens, start_level=0, end_level=None):
src/transformers/models/fnet/tokenization_fnet.py:233:    def _decode(
src/transformers/models/cpm/tokenization_cpm_fast.py:243:    def _decode(self, *args, **kwargs):
src/transformers/models/cpm/tokenization_cpm.py:348:    def _decode(self, *args, **kwargs):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py:343:    def convert_ids_to_tokens(self, ids):
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:375:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/vision_encoder_decoder/modeling_flax_vision_encoder_decoder.py:554:        def _decoder_forward(
src/transformers/models/longt5/modeling_flax_longt5.py:1792:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/longt5/modeling_flax_longt5.py:1937:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/longt5/modeling_flax_longt5.py:2325:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, **kwargs):
src/transformers/models/blenderbot_small/modeling_flax_blenderbot_small.py:950:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/blenderbot_small/modeling_flax_blenderbot_small.py:1113:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/blenderbot_small/modeling_flax_blenderbot_small.py:1381:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, decoder_position_ids, **kwargs):
src/transformers/models/encodec/modeling_encodec.py:699:    def _decode_frame(self, codes: torch.Tensor, scale: Optional[torch.Tensor] = None) -> torch.Tensor:
src/transformers/models/big_bird/tokenization_big_bird.py:204:    def _decode(
src/transformers/models/gemma/tokenization_gemma.py:173:    def _decode(
src/transformers/models/speech_encoder_decoder/modeling_flax_speech_encoder_decoder.py:441:        def _decoder_forward(module, decoder_input_ids, decoder_attention_mask, dec
...[6794 characters omitted]...
ids = tokenizer("maɪ c", do_phonemize=False).input_ids
        self.assertEqual(token_ids, [3, 200])  # mai should be <unk> (=3)

    def test_phonemize(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")

        input_text = "Hello how are you"
        phonemes = tokenizer.phonemize(input_text, phonemizer_lang="en-us")
        self.assertEqual(phonemes, "h ə l oʊ h aʊ ɑːɹ j uː")

    def test_encode(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")

        input_text = "Hello how are you"
        phonemes = tokenizer.phonemize(input_text, phonemizer_lang="en-us")
        self.assertEqual(tokenizer(input_text).input_ids, tokenizer(phonemes, do_phonemize=False).input_ids)

    def test_encode_decode(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")
        input_text = "Hello how are you"
        phonemes = tokenizer.phonemize(input_text, phonemizer_lang="en-us")

        phonemes_enc_dec = tokenizer.decode(tokenizer(input_text).input_ids)

        self.assertEqual(phonemes, phonemes_enc_dec)

    def test_decode(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")

        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98],
            [24, 22, 5, 24, 22, 5, 77],
        ]
        tokens = tokenizer.decode(sample_ids[0])
        batch_tokens = tokenizer.batch_decode(sample_ids)
        self.assertEqual(input_ids_up, input_ids_low)

    def test_tokenizer_decode_added_tokens(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")
        tokenizer.add_tokens(["!", "?"])
        tokenizer.add_special_tokens({"cls_token": "$$$"})

        # fmt: off
        sample_ids = [
            [11, 5, 15, tokenizer.pad_token_id, 15, 8, 98, 392, 392, 393, 392, 392, 393, 394, 394],
            [24, 22, 5, 24, 22, 5, 77, tokenizer.pad_token_id, 394, 394],
        ]
        # fmt: on

        batch_tokens = tokenizer.batch_decode(sample_ids)
        self.assertEqual(batch_tokens, ["k s ɾ ɾ l ɭʲ!?!? $$$", "j ð s j ð s oːɹ $$$"])

    @staticmethod
    def get_from_offsets(offsets, key):
        retrieved_list = [d[key] for d in offsets]
        return retrieved_list

    """

    text: Union[List[str], str]
    char_offsets: Union[List[ListOfDict], ListOfDict] = None
    word_offsets: Union[List[ListOfDict], ListOfDict] = None


class Wav2Vec2CTCTokenizer(PreTrainedTokenizer):

    """
    Constructs a Wav2Vec2CTC tokenizer.

    This tokenizer inherits from [`PreTrainedTokenizer`] which contains some of the main methods. Users should refer to
    the superclass for more information regarding such methods.

    Args:
        vocab_file (`str`):
            File containing the vocabulary.
        bos_token (`str`, *optional*, defaults to `"<s>"`):
            The beginning of sentence token.
        eos_token (`str`, *optional*, defaults to `"</s>"`):
            The end of sentence token.
        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (`str`, *optional*, defaults to `"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        word_delimiter_token (`str`, *optional*, defaults to `"|"`):
            The token used for defining the end of a word.
        do_lower_case (`bool`, *optional*, defaults to `False`):
            Whether or not to accept lowercase input and lowercase the output when decoding.
        target_lang (`str`, *optional*):
            A target language the tokenizer should set by default. `target_lang` has to be defined for multi-lingual,
            nested vocabulary such as [facebook/mms-1b-all](https://huggingface.co/facebook/mms-1b-all).

        **kwargs
            Additional keyword arguments passed along to [`PreTrainedTokenizer`]
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        word_delimiter_token="|",
        replace_word_delimiter_char=" ",
        do_lower_case=False,
        target_lang=None,
        **kwargs,
        if self._word_delimiter_token is None:
            return None
        return self.convert_tokens_to_ids(self.word_delimiter_token)

    @word_delimiter_token.setter
    def word_delimiter_token(self, value):
        self._word_delimiter_token = value

    @word_delimiter_token_id.setter
    def word_delimiter_token_id(self, value):
        self._word_delimiter_token = self.convert_tokens_to_ids(value)

    @property
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        vocab = dict(self.encoder)
        vocab.update(self.added_tokens_encoder)
        return vocab

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        # Overwritten to never strip!
        to_add = []
        for token in new_tokens:
            if isinstance(token, str):
                to_add.append(AddedToken(token, rstrip=False, lstrip=False, normalized=False))
            else:
                to_add.append(token)

        return super()._add_tokens(to_add, special_tokens)

    def _tokenize(self, text, **kwargs):
        """
        Converts a string into a sequence of tokens (string), using the tokenizer.
        """
        if self.do_lower_case:
            text = text.upper()

        return list(text.replace(" ", self.word_delimiter_token))

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (str) in an index (integer) using the vocab."""
        return self.encoder.get(token, self.encoder.get(self.unk_token))

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(
        self,
        tokens: List[str],
        group_tokens: bool = True,
        spaces_between_special_tokens: bool = False,
        output_char_offsets: bool = False,
        output_word_offsets: bool = False,
    ) -> Dict[str, Union[str, float]]:
        """
        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
        """
        if len(tokens) == 0:
            return {"text": "", "char_offsets": [], "word_offsets": []}
        # group same tokens into non-repeating tokens in CTC style decoding
        if group_tokens:
            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
        else:
            chars = tokens
            char_repetitions = len(tokens) * [1]

        # filter self.pad_token which is used as CTC-blank token
        processed_chars = list(filter(lambda char: char != self.pad_token, chars))

        # replace delimiter token
        processed_chars = [
            self.replace_word_delimiter_char if char == self.word_delimiter_token else char for char in processed_chars
        ]

        # retrieve offsets
        char_offsets = word_offsets = None
        if output_char_offsets or output_word_offsets:
            char_offsets = self._compute_offsets(char_repetitions, chars, self.pad_token)

            if len(char_offsets) != len(processed_chars):
                raise ValueError(
                    f"`char_offsets`: {char_offsets} and `processed_tokens`: {processed_chars}"
                    " have to be of the same length, but are: "
                    f"`len(offsets)`: {len(char_offsets)} and `len(processed_tokens)`:"
                    f" {len(processed_chars)}"
                )

            # set tokens to correct processed token
            for i, char in enumerate(processed_chars):
                char_offsets[i]["char"] = char

            # retrieve word offsets from character offsets
version.txt
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'phonemizer'
9deb18ca1 Add # Copied from statements to audio feature extractors that use the floats_list function (#26581)
2da885377 🚨🚨 🚨🚨 [`Tokenizer`] attemp to fix add_token issues🚨🚨 🚨🚨  (#23909)
5dfd407b3 [MMS] Scaling Speech Technology to 1,000+ Languages | Add attention adapter to Wav2Vec2 (#23813)
5de2a6d5e Fix wav2vec2 is_batched check to include 2-D numpy arrays (#23223)
5e8c8eb5b Apply ruff flake8-comprehensions (#21694)
19420fd99 Move test model folders (#17034)
tests/test_tokenization_common.py:335:                tokenizer.decode(seq, skip_special_tokens=True, **decode_kwargs) for seq in encoding["input_ids"]
tests/test_tokenization_common.py:657:                    token_id_to_test_setters, skip_special_tokens=False
tests/test_tokenization_common.py:965:                decoded = tokenizer.decode(encoded, skip_special_tokens=True)
tests/test_tokenization_common.py:1011:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=True, skip_special_tokens=False)
tests/test_tokenization_common.py:1014:                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=True, skip_special_tokens=True)
tests/test_tokenization_common.py:3765:        decoded_input = new_tokenizer.decode(inputs["input_ids"][0], skip_special_tokens=True)
tests/test_tokenization_common.py:3880:        decoded_input = new_tokenizer.decode(inputs["input_ids"][0], skip_special_tokens=True)

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; (python -m pytest -q -x --co tests/models/wav2vec2/test_tokenization_wav2vec2.py | tail -2; python -m pytest -q -n 8 tests/models/{wav2vec2,wav2vec2_phoneme,whisper,big_bird,xlnet,gemma,bert,gpt2,t5,byt5,canine,ctrl,llama,speecht5,vits,mgp_str,clvp,perceiver,fsmt}/test_tokenization_*.py tests/tokenization > /tmp/base.txt 2>&1; grep -E \"^(FAILED|ERROR)\" /tmp/base.txt | cut -c1-170 | sort > /tmp/base_f.txt; tail -3 /tmp/base.txt; wc -l /tmp/base_f.txt; grep -E \"wav2vec2|big_bird|xlnet|whisper\" /tmp/base_f.txt)",
 "timeout_s": 1500
}
~~~

**Result 6**

~~~
exit code 0, 206.2s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
112 tests collected in 1.93s
ERROR tests/models/llama/test_tokenization_llama.py::LlamaIntegrationTest::test_special_token_special_word
ERROR tests/models/llama/test_tokenization_llama.py::LlamaIntegrationTest::test_tokenization_for_chat
388 failed, 1348 passed, 235 skipped, 466 warnings, 28 errors in 194.56s (0:03:14)
416 /tmp/base_f.txt
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_batch_encoding_decoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_offset_decoding
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_set_prefix_tokens
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_decode_ignores_language_codes
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_equivalence
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_tokenizer_special
ERROR tests/models/whisper/test_tokenization_whisper.py::SpeechToTextTokenizerMultilinguialTest::test_vocab_size
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_add_tokens
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_added_tokens_serialization
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_alignement_methods
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_compare_add_special_tokens
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_compare_prepare_for_model
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_create_token_type_ids
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_embeded_special_tokens
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_fast_only_inputs
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_is_fast
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_max_length_equal
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_offsets_mapping
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_padding
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_padding_different_model_input_name
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_padding_side_in_kwargs
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_save_pretrained
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_save_slow_from_fast_and_reload_fast
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_special_token_addition
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_special_tokens_initialization
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_special_tokens_map_equal
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_split_special_tokens
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/models/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_truncation_side_in_kwargs
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_clean_up_tokenization_spaces
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_offsets_integration
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_chars
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_words
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_added_tokens
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_special
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_save_pretrained
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_added_tokens
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::te
...[3673 characters omitted]...
nization_whisper.py::WhisperTokenizerTest::test_internal_consistency
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_is_fast
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_mask_output
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_max_length_equal
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_maximum_encoding_length_pair_input
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_maximum_encoding_length_single_input
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_model_input_names_signature
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_num_special_tokens_to_add_equal
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_number_of_added_tokens
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_offsets_mapping
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_output_offsets
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_different_model_input_name
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_side_in_kwargs
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_to_max_length
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_to_multiple_of
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_warning_message_fast_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_padding_with_attention_mask
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_pickle_added_tokens
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_pickle_subword_regularization_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_pickle_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_prepare_for_model
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_prepare_seq2seq_batch
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_pretokenized_inputs
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_pretrained_model_lists
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_right_and_left_padding
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_right_and_left_truncation
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_rust_and_python_full_tokenizers
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_rust_tokenizer_signature
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_and_load_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_pretrained
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_sentencepiece_tokenizer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_save_slow_from_fast_and_reload_fast
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_saving_tokenizer_trainer
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sentencepiece_tokenize_and_convert_tokens_to_string
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sentencepiece_tokenize_and_decode
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_separate_tokenizers
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_sequence_ids
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_skip_special_tokens_skips_prompt_ids
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_skip_special_tokens_with_timestamps
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_token_addition
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_initialization
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_initialization_with_non_empty_additional_special_tokens
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_map_equal
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_mask
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_special_tokens_mask_input_pairs
FAILED tests/models/whisper/test_tokenization_whisper.py::WhisperTokenizerTest::test_split_special_tokens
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
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_add_tokens
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_added_tokens_serialization
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_alignement_methods
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_clean_up_tokenization_spaces
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_compare_add_special_tokens
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_compare_prepare_for_model
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_create_token_type_ids
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_embeded_special_tokens
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_fast_only_inputs
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_is_fast
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_max_length_equal
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_offsets_mapping
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_padding
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_padding_different_model_input_name
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_padding_side_in_kwargs
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_save_pretrained
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_save_slow_from_fast_and_reload_fast
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_special_token_addition
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_special_tokens_initialization
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_special_tokens_map_equal
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_split_special_tokens
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_tokenization_python_rust_equals
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/models/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_truncation_side_in_kwargs

~~~

#### 7. bash

~~~
cd /testbed; sed -n 725,800p src/transformers/models/whisper/tokenization_whisper.py; echo =====BB; sed -n 200,255p src/transformers/models/big_bird/tokenization_big_bird.py; echo ====XL; sed -n 250,300p src/transformers/models/xlnet/tokenization_xlnet.py
~~~

**Result 7**

~~~
exit code 0, 0.5s
        if output_offsets:
            offsets = self._compute_offsets(token_ids, time_precision=time_precision)
            return {"text": text, "offsets": offsets}
        return text

    def _decode(
        self,
        token_ids: Union[int, List[int]],
        skip_special_tokens: bool = False,
        normalize: bool = False,
        basic_normalize: bool = False,
        remove_diacritics: bool = False,
        **kwargs,
    ) -> str:
        self._decode_use_source_tokenizer = kwargs.pop("use_source_tokenizer", False)
        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)

        # To avoid mixing byte-level and unicode for byte-level BPT
        # we need to build string separately for added tokens and byte-level tokens
        # cf. https://github.com/huggingface/transformers/issues/1133
        sub_texts = []
        current_sub_text = []
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            if token in self.added_tokens_encoder:
                if current_sub_text:
                    sub_texts.append(self.convert_tokens_to_string(current_sub_text))
                    current_sub_text = []
                sub_texts.append(token)
            else:
                current_sub_text.append(token)
        if current_sub_text:
            sub_texts.append(self.convert_tokens_to_string(current_sub_text))

        text = "".join(sub_texts)

        if normalize:
            clean_text = self.normalize(text)
            return clean_text
        elif basic_normalize:
            clean_text = self.basic_normalize(text, remove_diacritics=remove_diacritics)
            return clean_text
        else:
            return text

    # Copied from transformers.models.gpt2.tokenization_gpt2.GPT2Tokenizer.convert_tokens_to_string with GPT2 -> Whisper
    def convert_tokens_to_string(self, tokens):
        """Converts a sequence of tokens (string) in a single string."""
        text = "".join(tokens)
        text = bytearray([self.byte_decoder[c] for c in text]).decode("utf-8", errors=self.errors)
        return text

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
        vocab_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
        )
        merge_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["merges_file"]
        )
        normalizer_file = os.path.join(
            save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["normalizer_file"]
        )

        with open(vocab_file, "w", encoding="utf-8") as f:
            f.write(json.dumps(self.encoder, indent=2, sort_keys=True, ensure_ascii=False) + "\n")

        index = 0
        with open(merge_file, "w", encoding="utf-8") as writer:
            writer.write("#version: 0.2\n")
            for bpe_tokens, token_index in sorted(self.bpe_ranks.items(), key=lambda kv: kv[1]):
                if index != token_index:
                    logger.warning(
=====BB
                prev_is_special = False
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string.strip()

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        spaces_between_special_tokens: bool = True,
        **kwargs,
    ) -> str:
        self._decode_use_source_tokenizer = kwargs.pop("use_source_tokenizer", False)

        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)

        # To avoid mixing byte-level and unicode for byte-level BPT
        # we need to build string separately for added tokens and byte-level tokens
        # cf. https://github.com/huggingface/transformers/issues/1133
        sub_texts = []
        current_sub_text = []
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            if token in self.added_tokens_encoder:
                if current_sub_text:
                    sub_texts.append(self.convert_tokens_to_string(current_sub_text))
                    current_sub_text = []
                sub_texts.append(token)
            else:
                current_sub_text.append(token)
        if current_sub_text:
            sub_texts.append(self.convert_tokens_to_string(current_sub_text))

        # Mimic the behavior of the Rust tokenizer:
        # No space before [MASK] and [SEP]
        if spaces_between_special_tokens:
            text = re.sub(r" (\[(MASK|SEP)\])", r"\1", " ".join(sub_texts))
        else:
            text = "".join(sub_texts)

        clean_up_tokenization_spaces = (
            clean_up_tokenization_spaces
            if clean_up_tokenization_spaces is not None
            else self.clean_up_tokenization_spaces
        )
        if clean_up_tokenization_spaces:
            clean_text = self.clean_up_tokenization(text)
            return clean_text
        else:
            return text

    def save_vocabulary(self, save_directory: str, filename_prefix: Optional[str] = None) -> Tuple[str]:
        if not os.path.isdir(save_directory):
            logger.error(f"Vocabulary path ({save_directory}) should be a directory")
            return
====XL
        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
        return out_string

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        spaces_between_special_tokens: bool = True,
        **kwargs,
    ) -> str:
        self._decode_use_source_tokenizer = kwargs.pop("use_source_tokenizer", False)

        filtered_tokens = self.convert_ids_to_tokens(token_ids, skip_special_tokens=skip_special_tokens)

        # To avoid mixing byte-level and unicode for byte-level BPT
        # we need to build string separately for added tokens and byte-level tokens
        # cf. https://github.com/huggingface/transformers/issues/1133
        sub_texts = []
        current_sub_text = []
        for token in filtered_tokens:
            if skip_special_tokens and token in self.all_special_ids:
                continue
            if token in self.added_tokens_encoder:
                if current_sub_text:
                    sub_texts.append(self.convert_tokens_to_string(current_sub_text))
                    current_sub_text = []
                sub_texts.append(token)
            else:
                current_sub_text.append(token)
        if current_sub_text:
            sub_texts.append(self.convert_tokens_to_string(current_sub_text))

        # Mimic the behavior of the Rust tokenizer:
        # By default, there are no spaces between special tokens
        text = "".join(sub_texts)

        clean_up_tokenization_spaces = (
            clean_up_tokenization_spaces
            if clean_up_tokenization_spaces is not None
            else self.clean_up_tokenization_spaces
        )
        if clean_up_tokenization_spaces:
            clean_text = self.clean_up_tokenization(text)
            return clean_text
        else:
            return text

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:

~~~

#### 8. bash

~~~
cd /testbed; sed -n 850,882p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; echo ====PH; sed -n 125,180p src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py; echo ===FNET; sed -n 230,262p src/transformers/models/fnet/tokenization_fnet.py; echo; grep -n "_convert_id_to_token" -A6 src/transformers/models/whisper/tokenization_whisper.py | head -12; sed -n 30,90p tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py; ls tests/tokenization; sed -n 1,60p tests/tokenization/test_tokenization_utils.py
~~~

**Result 8**

~~~
exit code 0, 0.5s
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        return dict(self.encoder, **self.added_tokens_encoder)

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (str) in an index (integer) using the vocab."""
        return self.encoder.get(token, self.encoder.get(self.unk_token))

    def _convert_id_to_token(self, index: int) -> str:
        """Converts an index (integer) in a token (str) using the vocab."""
        result = self.decoder.get(index, self.unk_token)
        return result

    def convert_tokens_to_string(self, tokens: List[str]) -> str:
        """
        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
        """
        # group same tokens into non-repeating tokens in CTC style decoding
        grouped_tokens = [token_group[0] for token_group in groupby(tokens)]

        # filter self.pad_token which is used as CTC-blank token
        filtered_tokens = list(filter(lambda token: token != self.pad_token, grouped_tokens))

        # replace delimiter token
        string = "".join([" " if token == self.word_delimiter_token else token for token in filtered_tokens]).strip()

        if self.do_lower_case:
            string = string.lower()

        return string

    def _decode(
====PH
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = PRETRAINED_VOCAB_FILES_MAP
    max_model_input_sizes = PRETRAINED_POSITIONAL_EMBEDDINGS_SIZES
    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        phone_delimiter_token=" ",
        word_delimiter_token=None,
        do_phonemize=True,
        phonemizer_lang="en-us",
        phonemizer_backend="espeak",
        **kwargs,
    ):
        self._word_delimiter_token = word_delimiter_token
        self._phone_delimiter_token = phone_delimiter_token
        self.do_phonemize = do_phonemize
        self.phonemizer_lang = phonemizer_lang
        self.phonemizer_backend = phonemizer_backend

        if do_phonemize:
            self.init_backend(self.phonemizer_lang)

        with open(vocab_file, encoding="utf-8") as vocab_handle:
            self.encoder = json.load(vocab_handle)
        self.decoder = {v: k for k, v in self.encoder.items()}

        super().__init__(
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            pad_token=pad_token,
            word_delimiter_token=word_delimiter_token,
            phone_delimiter_token=phone_delimiter_token,
            do_phonemize=do_phonemize,
            phonemizer_lang=phonemizer_lang,
            phonemizer_backend=phonemizer_backend,
            **kwargs,
        )

    @property
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        vocab = dict(self.encoder.copy())
        vocab.update(self.added_tokens_encoder)
        return vocab

===FNET
        out_string += self.sp_model.decode(current_sub_tokens)
        return out_string.strip()

    def _decode(
        self,
        token_ids: List[int],
        skip_special_tokens: bool = False,
        clean_up_tokenization_spaces: bool = None,
        spaces_between_special_tokens: bool = False,
        **kwargs,
    ) -> str:
        text = super()._decode(
            token_ids=token_ids,
            skip_special_tokens=skip_special_tokens,
            clean_up_tokenization_spaces=clean_up_tokenization_spaces,
            spaces_between_special_tokens=spaces_between_special_tokens,
            **kwargs,
        )
        # Mimic the behavior of the Rust tokenizer:
        # No space after <unk>
        if not spaces_between_special_tokens:
            text = text.replace("<unk> ", "<unk>")
        return text

    def build_inputs_with_special_tokens(
        self, token_ids_0: List[int], token_ids_1: Optional[List[int]] = None
    ) -> List[int]:
        """
        Build model inputs from a sequence or a pair of sequence for sequence classification tasks by concatenating and
        adding special tokens. An FNet sequence has the following format:

        - single sequence: `[CLS] X [SEP]`
        - pair of sequences: `[CLS] A [SEP] B [SEP]`

503:    def _convert_id_to_token(self, index):
504-        """
505-        Converts an index (integer) in a token (str) using the vocab. Whisper's base tokenizer always decodes OOV
506-        tokens as "", thus we do not use the `unk_token` here.
507-        """
508-        return self.decoder.get(index, "")
509-
class Wav2Vec2PhonemeCTCTokenizerTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = Wav2Vec2PhonemeCTCTokenizer
    test_rust_tokenizer = False

    def setUp(self):
        super().setUp()

        vocab = (
            "<s> <pad> </s> <unk> n s t ə l a i k d m ɛ ɾ e ɪ p o ɐ z ð f j v b ɹ ʁ ʊ iː r w ʌ u ɡ æ aɪ ʃ h ɔ ɑː "
            "ŋ ɚ eɪ β uː y ɑ̃ oʊ ᵻ eː θ aʊ ts oː ɔ̃ ɣ ɜ ɑ dʒ əl x ɜː ç ʒ tʃ ɔː ɑːɹ ɛ̃ ʎ ɔːɹ ʋ aː ɕ œ ø oːɹ ɲ yː "
            "ʔ iə i5 s. tɕ ?? nʲ ɛː œ̃ ɭ ɔø ʑ tʲ ɨ ɛɹ ts. rʲ ɪɹ ɭʲ i.5 ɔɪ q sʲ u5 ʊɹ iɜ a5 iɛ5 øː ʕ ja əɜ th ɑ5 "
            "oɪ dʲ ə5 tɕh ts.h mʲ ɯ dʑ vʲ e̞ tʃʲ ei5 o5 onɡ5 ɑu5 iɑ5 ai5 aɪɚ kh ə1 ʐ i2 ʉ ħ t[ aɪə ʲ ju ə2 u2 oɜ "
            "pː iɛɜ ou5 y5 uɜ tː uo5 d[ uoɜ tsh ɑɜ ɵ i̪5 uei5 ɟ aɜ ɑɨ i.ɜ eʊ o2 ɐ̃ ä pʲ kʲ n̩ ɒ ph ɑu2 uɨ əɪ ɫ ɬ "
            "yɜ bʲ ɑ2 s̪ aiɜ χ ɐ̃ʊ̃ 1 ə4 yæɜ a2 ɨː t̪ iouɜ ũ onɡɜ aɨ iɛ2 ɔɨ ɑuɜ o̞ ei2 iou2 c kː y2 ɖ oe dˤ yɛɜ "
            'əʊ S ɡʲ onɡ2 u" eiɜ ʈ ɯᵝ iou5 dZ r̝̊ i.2 tS s^ ʝ yə5 iɑɜ uə5 pf ɨu iɑ2 ou2 ər2 fʲ ai2 r̝ uəɜ ɳ əɨ '
            "ua5 uɪ ɽ bː yu5 uo2 yɛ5 l̩ ɻ ərɜ ʂ i̪2 ouɜ uaɜ a. a.ː yæ5 dː r̩ ee ɪu ər5 i̪ ɜ æi u: i.ː t^ o1 ɪ^ "
            "ai ueiɜ æː ɛɪ eə i. ɴ ie ua2 ɑ1 o4 tʃː o: ɑ: u1 N i̪1 au yæ2 u. qː yəɜ y: kʰ tʃʰ iʊ sx õ uo tʰ "
            "uai5 bʰ u.ː uə2 ʊə d^ s̪ː yiɜ dʰ r. oe: i1 ɟː yu2 nʲʲ i̪4 uei2 tsʲ ɸ ĩ ɑ4 t̪ː eɑ u4 e: tsː ʈʰ ɡʰ "
            "ɯɯ dʒʲ ʂʲ X ɵː uaiɜ tɕʲ ã t^ː ẽː yɛ2 cː i.1 ɛʊ dˤdˤ dʒː i4 ɡː yi ɕʲ ɟʰ pʰ dʑʲ yuɜ ua1 ua4 æiː ɐɐ "
            "ui iou1 ʊː a1 iou4 cʰ iɛ1 yə2 ɖʰ ẽ ʒʲ ää ər4 iːː ɪː iɑ1 ər1 œː øi ɪuː cʰcʰ əː1 iː1 ũ kʰː o̞o̞ xʲ "
            "ou1 iɛ4 e̞e̞ y1 dzː dʲʲ dʰː ɯᵝɯᵝ lː uo1 i.4 i: yɛ5ʲ a4"
        ).split(" ")
        vocab_tokens = dict(zip(vocab, range(len(vocab))))

        self.special_tokens_map = {"pad_token": "<pad>", "unk_token": "<unk>", "bos_token": "<s>", "eos_token": "</s>"}

        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")

    # overwrite since phonemes require specific creation
    def get_clean_sequence(self, tokenizer, with_prefix_space=False, max_length=20, min_length=5) -> Tuple[str, list]:
        toks = [(i, tokenizer.decode([i], clean_up_tokenization_spaces=False)) for i in range(len(tokenizer))]
        toks = list(filter(lambda t: [t[0]] == tokenizer.encode(t[1], do_phonemize=False), toks))
        if max_length is not None and len(toks) > max_length:
            toks = toks[:max_length]
        if min_length is not None and len(toks) < min_length and len(toks) > 0:
            while len(toks) < min_length:
                toks = toks + toks
        # toks_str = [t[1] for t in toks]
        toks_ids = [t[0] for t in toks]

        # Ensure consistency
        output_txt = tokenizer.decode(toks_ids, clean_up_tokenization_spaces=False)
        if " " not in output_txt and len(toks_ids) > 1:
            output_txt = (
                tokenizer.decode([toks_ids[0]], clean_up_tokenization_spaces=False)
                + " "
                + tokenizer.decode(toks_ids[1:], clean_up_tokenization_spaces=False)
            )
        if with_prefix_space:
            output_txt = " " + output_txt
        output_ids = tokenizer.encode(output_txt, add_special_tokens=False)
        return output_txt, output_ids

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return Wav2Vec2PhonemeCTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def test_tokenizer_add_new_tokens(self):
        tokenizer = self.tokenizer_class.from_pretrained("facebook/wav2vec2-lv-60-espeak-cv-ft")
__init__.py
test_tokenization_fast.py
test_tokenization_utils.py
# coding=utf-8
# Copyright 2018 HuggingFace Inc..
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
"""
isort:skip_file
"""
import os
import pickle
import tempfile
import unittest
from typing import Callable, Optional

import numpy as np

from transformers import (
    BatchEncoding,
    BertTokenizer,
    BertTokenizerFast,
    PreTrainedTokenizer,
    PreTrainedTokenizerFast,
    TensorType,
    TokenSpan,
    is_tokenizers_available,
)
from transformers.models.gpt2.tokenization_gpt2 import GPT2Tokenizer
from transformers.testing_utils import CaptureStderr, require_flax, require_tf, require_tokenizers, require_torch, slow


if is_tokenizers_available():
    from tokenizers import Tokenizer
    from tokenizers.models import WordPiece


class TokenizerUtilsTest(unittest.TestCase):
    def check_tokenizer_from_pretrained(self, tokenizer_class):
        s3_models = list(tokenizer_class.max_model_input_sizes.keys())
        for model_name in s3_models[:1]:
            tokenizer = tokenizer_class.from_pretrained(model_name)
            self.assertIsNotNone(tokenizer)
            self.assertIsInstance(tokenizer, tokenizer_class)
            self.assertIsInstance(tokenizer, PreTrainedTokenizer)

            for special_tok in tokenizer.all_special_tokens:
                self.assertIsInstance(special_tok, str)
                special_tok_id = tokenizer.convert_tokens_to_ids(special_tok)
                self.assertIsInstance(special_tok_id, int)

    def assert_dump_and_restore(self, be_original: BatchEncoding, equal_op: Optional[Callable] = None):
        batch_encoding_str = pickle.dumps(be_original)

~~~

#### 9. bash

~~~
cd /testbed; sed -n 955,1025p tests/test_tokenization_common.py; grep -n "def test" tests/models/big_bird/test_tokenization_big_bird.py tests/models/xlnet/test_tokenization_xlnet.py; sed -n 25,75p tests/models/big_bird/test_tokenization_big_bird.py; sed -n 90,125p tests/models/big_bird/test_tokenization_big_bird.py; sed -n 720,765p tests/test_tokenization_common.py; grep -rn "Copied from.*tokenization_\(wav2vec2\|big_bird\|xlnet\|whisper\)" src | head -20
~~~

**Result 9**

~~~
exit code 0, 1.3s
                encoded_special_token = tokenizer.encode(special_token, add_special_tokens=False)
                self.assertEqual(len(encoded_special_token), 1)

                text = tokenizer.decode(ids + encoded_special_token, clean_up_tokenization_spaces=False)
                encoded = tokenizer.encode(text, add_special_tokens=False)

                input_encoded = tokenizer.encode(input_text, add_special_tokens=False)
                special_token_id = tokenizer.encode(special_token, add_special_tokens=False)
                self.assertEqual(encoded, input_encoded + special_token_id)

                decoded = tokenizer.decode(encoded, skip_special_tokens=True)
                self.assertTrue(special_token not in decoded)

    def test_internal_consistency(self):
        tokenizers = self.get_tokenizers()
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                input_text, output_text = self.get_input_output_texts(tokenizer)

                tokens = tokenizer.tokenize(input_text)
                ids = tokenizer.convert_tokens_to_ids(tokens)
                ids_2 = tokenizer.encode(input_text, add_special_tokens=False)
                self.assertListEqual(ids, ids_2)

                tokens_2 = tokenizer.convert_ids_to_tokens(ids)
                self.assertNotEqual(len(tokens_2), 0)
                text_2 = tokenizer.decode(ids)
                self.assertIsInstance(text_2, str)

                self.assertEqual(text_2, output_text)

    @require_tokenizers
    def test_encode_decode_with_spaces(self):
        tokenizers = self.get_tokenizers(do_lower_case=False, fast=False)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                new_toks = [
                    # These are added tokens, they will be normalized....
                    AddedToken("[ABC]", normalized=True, lstrip=True, rstrip=True),
                    AddedToken("[DEF]", normalized=True, lstrip=True, rstrip=True),
                    AddedToken("GHI IHG", normalized=True, lstrip=True, rstrip=True),
                ]
                tokenizer.add_tokens(new_toks)
                tokenizer.add_tokens([AddedToken("[SAMPLE]", normalized=True)], special_tokens=True)
                input = "[ABC][DEF][ABC]GHI IHG[DEF]"
                if self.space_between_special_tokens:
                    output = "[ABC] [DEF] [ABC] GHI IHG [DEF]"
                else:
                    output = input
                encoded = tokenizer.encode(input, add_special_tokens=False)
                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=self.space_between_special_tokens)

                self.assertIn(decoded, [output, output.lower()])
                return
                # TODO  @ArthurZ Refactor testing as now the do_normalize works for special and non special
                encoded = tokenizer.encode("[ABC] [DEF][SAMPLE]", add_special_tokens=False)
                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=True, skip_special_tokens=False)
                self.assertIn(decoded, ["[ABC] [DEF] [SAMPLE]", "[ABC] [DEF] [SAMPLE]".lower()])

                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=True, skip_special_tokens=True)
                self.assertIn(decoded, ["[ABC] [DEF]", "[ABC] [DEF]".lower()])

                encoded = tokenizer.encode("[ABC][SAMPLE][DEF]", add_special_tokens=False)
                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=True)
                self.assertIn(decoded, ["[ABC] [SAMPLE] [DEF]", "[ABC][SAMPLE][DEF]".lower()])

                decoded = tokenizer.decode(encoded, spaces_between_special_tokens=False)
                self.assertIn(decoded, ["[ABC][SAMPLE][DEF]", "[ABC][SAMPLE][DEF]".lower()])

    def test_pretrained_model_lists(self):
        # We should have at least one default checkpoint for each tokenizer
tests/models/big_bird/test_tokenization_big_bird.py:44:    def test_convert_token_and_id(self):
tests/models/big_bird/test_tokenization_big_bird.py:52:    def test_get_vocab(self):
tests/models/big_bird/test_tokenization_big_bird.py:60:    def test_vocab_size(self):
tests/models/big_bird/test_tokenization_big_bird.py:63:    def test_rust_and_python_full_tokenizers(self):
tests/models/big_bird/test_tokenization_big_bird.py:85:    def test_full_tokenizer(self):
tests/models/big_bird/test_tokenization_big_bird.py:162:    def test_tokenization_base_easy_symbols(self):
tests/models/big_bird/test_tokenization_big_bird.py:169:    def test_tokenization_base_hard_symbols(self):
tests/models/big_bird/test_tokenization_big_bird.py:179:    def test_torch_encode_plus_sent_to_model(self):
tests/models/big_bird/test_tokenization_big_bird.py:202:    def test_special_tokens(self):
tests/models/big_bird/test_tokenization_big_bird.py:225:    def test_tokenizer_integration(self):
tests/models/xlnet/test_tokenization_xlnet.py:42:    def test_convert_token_and_id(self):
tests/models/xlnet/test_tokenization_xlnet.py:50:    def test_get_vocab(self):
tests/models/xlnet/test_tokenization_xlnet.py:58:    def test_vocab_size(self):
tests/models/xlnet/test_tokenization_xlnet.py:61:    def test_full_tokenizer(self):
tests/models/xlnet/test_tokenization_xlnet.py:127:    def test_tokenizer_lower(self):
tests/models/xlnet/test_tokenization_xlnet.py:158:    def test_tokenizer_no_lower(self):
tests/models/xlnet/test_tokenization_xlnet.py:188:    def test_sequence_builders(self):
tests/models/xlnet/test_tokenization_xlnet.py:201:    def test_tokenizer_integration(self):
SPIECE_UNDERLINE = "▁"

SAMPLE_VOCAB = get_tests_dir("fixtures/test_sentencepiece.model")


@require_sentencepiece
@require_tokenizers
class BigBirdTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = BigBirdTokenizer
    rust_tokenizer_class = BigBirdTokenizerFast
    test_rust_tokenizer = True
    test_sentencepiece = True

    def setUp(self):
        super().setUp()

        tokenizer = self.tokenizer_class(SAMPLE_VOCAB, keep_accents=True)
        tokenizer.save_pretrained(self.tmpdirname)

    def test_convert_token_and_id(self):
        """Test ``_convert_token_to_id`` and ``_convert_id_to_token``."""
        token = "<s>"
        token_id = 1

        self.assertEqual(self.get_tokenizer()._convert_token_to_id(token), token_id)
        self.assertEqual(self.get_tokenizer()._convert_id_to_token(token_id), token)

    def test_get_vocab(self):
        vocab_keys = list(self.get_tokenizer().get_vocab().keys())

        self.assertEqual(vocab_keys[0], "<unk>")
        self.assertEqual(vocab_keys[1], "<s>")
        self.assertEqual(vocab_keys[-1], "[MASK]")
        self.assertEqual(len(vocab_keys), 1_004)

    def test_vocab_size(self):
        self.assertEqual(self.get_tokenizer().vocab_size, 1_000)

    def test_rust_and_python_full_tokenizers(self):
        if not self.test_rust_tokenizer:
            return

        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer()

        sequence = "I was born in 92000, and this is falsé."

        tokens = tokenizer.tokenize(sequence)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)


        self.assertListEqual(
            tokenizer.convert_tokens_to_ids(tokens),
            [285, 46, 10, 170, 382],
        )

        tokens = tokenizer.tokenize("I was born in 92000, and this is falsé.")
        self.assertListEqual(
            tokens,
            [
                SPIECE_UNDERLINE + "I",
                SPIECE_UNDERLINE + "was",
                SPIECE_UNDERLINE + "b",
                "or",
                "n",
                SPIECE_UNDERLINE + "in",
                SPIECE_UNDERLINE + "",
                "9",
                "2",
                "0",
                "0",
                "0",
                ",",
                SPIECE_UNDERLINE + "and",
                SPIECE_UNDERLINE + "this",
                SPIECE_UNDERLINE + "is",
                SPIECE_UNDERLINE + "f",
                "al",
                "s",
                "é",
                ".",
            ],
        )
        ids = tokenizer.convert_tokens_to_ids(tokens)
        self.assertListEqual(
            ids,

                shutil.rmtree(tmpdirname)

        tokenizers = self.get_tokenizers(model_max_length=42)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                # Isolate this from the other tests because we save additional tokens/etc
                tmpdirname = tempfile.mkdtemp()

                sample_text = " He is very happy, UNwant\u00E9d,running"
                tokenizer.add_tokens(["bim", "bambam"])
                additional_special_tokens = tokenizer.additional_special_tokens
                additional_special_tokens.append("new_additional_special_token")
                tokenizer.add_special_tokens(
                    {"additional_special_tokens": additional_special_tokens}, replace_additional_special_tokens=False
                )
                before_tokens = tokenizer.encode(sample_text, add_special_tokens=False)
                before_vocab = tokenizer.get_vocab()
                tokenizer.save_pretrained(tmpdirname)

                after_tokenizer = tokenizer.__class__.from_pretrained(tmpdirname)
                after_tokens = after_tokenizer.encode(sample_text, add_special_tokens=False)
                after_vocab = after_tokenizer.get_vocab()
                self.assertListEqual(before_tokens, after_tokens)

                self.assertDictEqual(before_vocab, after_vocab)
                self.assertIn("bim", after_vocab)
                self.assertIn("bambam", after_vocab)
                self.assertIn("new_additional_special_token", after_tokenizer.additional_special_tokens)
                self.assertEqual(after_tokenizer.model_max_length, 42)

                tokenizer = tokenizer.__class__.from_pretrained(tmpdirname, model_max_length=43)
                self.assertEqual(tokenizer.model_max_length, 43)

                shutil.rmtree(tmpdirname)

        # Test that we can also use the non-legacy saving format for fast tokenizers
        tokenizers = self.get_tokenizers(model_max_length=42)
        for tokenizer in tokenizers:
            if not tokenizer.is_fast:
                continue
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                # Isolate this from the other tests because we save additional tokens/etc
                tmpdirname = tempfile.mkdtemp()

                sample_text = " He is very happy, UNwant\u00E9d,running"
src/transformers/models/whisper/tokenization_whisper_fast.py:220:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._decode_with_timestamps
src/transformers/models/whisper/tokenization_whisper_fast.py:251:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._compute_offsets
src/transformers/models/whisper/tokenization_whisper_fast.py:304:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.timestamp_ids
src/transformers/models/whisper/tokenization_whisper_fast.py:315:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._preprocess_token_ids
src/transformers/models/whisper/tokenization_whisper_fast.py:334:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._filter_timestamp_ids
src/transformers/models/whisper/tokenization_whisper_fast.py:338:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.decode
src/transformers/models/whisper/tokenization_whisper_fast.py:429:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._normalize
src/transformers/models/whisper/tokenization_whisper_fast.py:437:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._basic_normalize
src/transformers/models/whisper/tokenization_whisper_fast.py:445:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.normalize
src/transformers/models/whisper/tokenization_whisper_fast.py:455:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.basic_normalize
src/transformers/models/whisper/tokenization_whisper_fast.py:518:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.prefix_tokens
src/transformers/models/whisper/tokenization_whisper_fast.py:552:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.build_inputs_with_special_tokens
src/transformers/models/whisper/tokenization_whisper_fast.py:560:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_special_tokens_mask
src/transformers/models/whisper/tokenization_whisper_fast.py:605:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_decoder_prompt_ids
src/transformers/models/whisper/tokenization_whisper_fast.py:625:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer.get_prompt_ids
src/transformers/models/whisper/tokenization_whisper_fast.py:641:    # Copied from transformers.models.whisper.tokenization_whisper.WhisperTokenizer._strip_prompt
src/transformers/models/cpm/tokenization_cpm_fast.py:159:    # Copied from transformers.models.xlnet.tokenization_xlnet_fast.XLNetTokenizerFast.build_inputs_with_special_tokens
src/transformers/models/cpm/tokenization_cpm_fast.py:185:    # Copied from transformers.models.xlnet.tokenization_xlnet_fast.XLNetTokenizerFast.create_token_type_ids_from_sequences
src/transformers/models/cpm/tokenization_cpm_fast.py:216:    # Copied from transformers.models.xlnet.tokenization_xlnet_fast.XLNetTokenizerFast.save_vocabulary
src/transformers/models/cpm/tokenization_cpm.py:164:    # Copied from transformers.models.xlnet.tokenization_xlnet.XLNetTokenizer.vocab_size

~~~

**Solver note**

~~~
The `all_special_ids` comparison never fires, since in-range specials are already dropped by id; only ids falling back to `<unk>` leak through. I'm writing the tests first.


~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "        self.assertEqual(batch_tokens, [\"HELLO<unk>!?!?$$$\", \"BYE BYE<unk>$$$\"])\n\n    def test_special_characters_in_vocab(self):",
 "new": "        self.assertEqual(batch_tokens, [\"HELLO<unk>!?!?$$$\", \"BYE BYE<unk>$$$\"])\n\n    def test_tokenizer_decode_skip_special_tokens(self):\n        tokenizer = self.get_tokenizer()\n        tokenizer.add_tokens([\"!\", \"?\"])\n        tokenizer.add_special_tokens({\"cls_token\": \"$$$\"})\n        unk, cls = tokenizer.unk_token_id, tokenizer.cls_token_id\n\n        # 98 and 77 are not in the vocabulary and are therefore converted to `<unk>`\n        sample_ids = [\n            [1, 24, 22, 5, 4, 24, 22, 5, 98, 98, 98, 2, 0],\n            [24, 22, 5, unk, 77, 32, 33, cls, cls, 0, 0],\n            [98, 77, unk],\n            [],\n        ]\n        self.assertEqual(\n            tokenizer.batch_decode(sample_ids), [\"<s>BYE BYE<unk></s>\", \"BYE<unk>!?$$$\", \"<unk>\", \"\"]\n        )\n        self.assertEqual(tokenizer.batch_decode(sample_ids, skip_special_tokens=True), [\"BYE BYE\", \"BYE!?\", \"\", \"\"])\n        self.assertEqual(\n            tokenizer.batch_decode(sample_ids, skip_special_tokens=True, group_tokens=False),\n            [\"BYE BYE\", \"BYE!?\", \"\", \"\"],\n        )\n\n        outputs = tokenizer.decode(\n            sample_ids[0], skip_special_tokens=True, output_char_offsets=True, output_word_offsets=True\n        )\n        self.assertEqual(outputs.text, \"BYE BYE\")\n        self.assertEqual([d[\"char\"] for d in outputs.char_offsets], [\"B\", \"Y\", \"E\", \" \", \"B\", \"Y\", \"E\"])\n        self.assertEqual([d[\"word\"] for d in outputs.word_offsets], [\"BYE\", \"BYE\"])\n\n    def test_special_characters_in_vocab(self):"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "    def test_call(self):",
 "new": "    def test_tokenizer_decode_skip_special_tokens(self):\n        tokenizer = self.get_tokenizer()\n\n        # 98 is not in the vocabulary and is therefore converted to `<unk>`\n        sample_ids = [[1, 24, 22, 5, 4, 24, 22, 5, 98, 98, 2, 0], [98, tokenizer.unk_token_id], []]\n        self.assertEqual(tokenizer.batch_decode(sample_ids), [\"<s>BYE BYE<unk></s>\", \"<unk>\", \"\"])\n        self.assertEqual(tokenizer.batch_decode(sample_ids, skip_special_tokens=True), [\"BYE BYE\", \"\", \"\"])\n\n    def test_call(self):"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/models/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py",
 "old": "        self.assertEqual(batch_tokens, [\"k s ɾ ɾ l ɭʲ!?!? $$$\", \"j ð s j ð s oːɹ $$$\"])\n",
 "new": "        self.assertEqual(batch_tokens, [\"k s ɾ ɾ l ɭʲ!?!? $$$\", \"j ð s j ð s oːɹ $$$\"])\n\n    def test_tokenizer_decode_skip_special_tokens(self):\n        tokenizer = self.get_tokenizer(do_phonemize=False)\n        tokenizer.add_special_tokens({\"cls_token\": \"$$$\"})\n        unk, cls = tokenizer.unk_token_id, tokenizer.cls_token_id\n\n        # 1000 is not in the vocabulary and is therefore converted to `<unk>`\n        sample_ids = [[0, 24, 22, 5, 1000, 1000, cls, 2, 1], [1000, unk], []]\n        self.assertEqual(tokenizer.batch_decode(sample_ids), [\"<s> j ð s <unk> $$$ </s>\", \"<unk>\", \"\"])\n        self.assertEqual(tokenizer.batch_decode(sample_ids, skip_special_tokens=True), [\"j ð s\", \"\", \"\"])\n\n        outputs = tokenizer.batch_decode(sample_ids, skip_special_tokens=True, output_char_offsets=True)\n        self.assertEqual(outputs.text, [\"j ð s\", \"\", \"\"])\n        self.assertEqual([[d[\"char\"] for d in offsets] for offsets in outputs.char_offsets], [[\"j\", \"ð\", \"s\"], [], []])\n"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; tail -45 tests/tokenization/test_tokenization_utils.py; grep -n "decoder.get(index, self.unk_token)\|ids_to_tokens.get(index, self.unk" -r src/transformers/models | wc -l; sed -n 60,125p tests/models/bert/test_tokenization_bert.py
~~~

**Result 13**

~~~
exit code 0, 0.2s
        self.assertTrue(isinstance(batch["input_ids"], np.ndarray))
        self.assertEqual(batch["input_ids"].tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])
        batch = tokenizer.pad(features, padding=True, return_tensors="np")
        self.assertTrue(isinstance(batch["input_ids"], np.ndarray))
        self.assertEqual(batch["input_ids"].tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])

    @require_torch
    def test_padding_accepts_tensors_pt(self):
        import torch

        features = [{"input_ids": torch.tensor([0, 1, 2])}, {"input_ids": torch.tensor([0, 1, 2, 3])}]
        tokenizer = BertTokenizer.from_pretrained("google-bert/bert-base-cased")

        batch = tokenizer.pad(features, padding=True)
        self.assertTrue(isinstance(batch["input_ids"], torch.Tensor))
        self.assertEqual(batch["input_ids"].tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])
        batch = tokenizer.pad(features, padding=True, return_tensors="pt")
        self.assertTrue(isinstance(batch["input_ids"], torch.Tensor))
        self.assertEqual(batch["input_ids"].tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])

    @require_tf
    def test_padding_accepts_tensors_tf(self):
        import tensorflow as tf

        features = [{"input_ids": tf.constant([0, 1, 2])}, {"input_ids": tf.constant([0, 1, 2, 3])}]
        tokenizer = BertTokenizer.from_pretrained("google-bert/bert-base-cased")

        batch = tokenizer.pad(features, padding=True)
        self.assertTrue(isinstance(batch["input_ids"], tf.Tensor))
        self.assertEqual(batch["input_ids"].numpy().tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])
        batch = tokenizer.pad(features, padding=True, return_tensors="tf")
        self.assertTrue(isinstance(batch["input_ids"], tf.Tensor))
        self.assertEqual(batch["input_ids"].numpy().tolist(), [[0, 1, 2, tokenizer.pad_token_id], [0, 1, 2, 3]])

    @require_tokenizers
    def test_instantiation_from_tokenizers(self):
        bert_tokenizer = Tokenizer(WordPiece(unk_token="[UNK]"))
        PreTrainedTokenizerFast(tokenizer_object=bert_tokenizer)

    @require_tokenizers
    def test_instantiation_from_tokenizers_json_file(self):
        bert_tokenizer = Tokenizer(WordPiece(unk_token="[UNK]"))
        with tempfile.TemporaryDirectory() as tmpdirname:
            bert_tokenizer.save(os.path.join(tmpdirname, "tokenizer.json"))
            PreTrainedTokenizerFast(tokenizer_file=os.path.join(tmpdirname, "tokenizer.json"))
38
            "low",
            "lowest",
        ]
        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def get_input_output_texts(self, tokenizer):
        input_text = "UNwant\u00E9d,running"
        output_text = "unwanted, running"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = self.tokenizer_class(self.vocab_file)

        tokens = tokenizer.tokenize("UNwant\u00E9d,running")
        self.assertListEqual(tokens, ["un", "##want", "##ed", ",", "runn", "##ing"])
        self.assertListEqual(tokenizer.convert_tokens_to_ids(tokens), [9, 6, 7, 12, 10, 11])

    def test_rust_and_python_full_tokenizers(self):
        if not self.test_rust_tokenizer:
            return

        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer()

        sequence = "UNwant\u00E9d,running"

        tokens = tokenizer.tokenize(sequence)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)

        ids = tokenizer.encode(sequence, add_special_tokens=False)
        rust_ids = rust_tokenizer.encode(sequence, add_special_tokens=False)
        self.assertListEqual(ids, rust_ids)

        rust_tokenizer = self.get_rust_tokenizer()
        ids = tokenizer.encode(sequence)
        rust_ids = rust_tokenizer.encode(sequence)
        self.assertListEqual(ids, rust_ids)

        # With lower casing
        tokenizer = self.get_tokenizer(do_lower_case=True)
        rust_tokenizer = self.get_rust_tokenizer(do_lower_case=True)

        sequence = "UNwant\u00E9d,running"

        tokens = tokenizer.tokenize(sequence)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)

        ids = tokenizer.encode(sequence, add_special_tokens=False)
        rust_ids = rust_tokenizer.encode(sequence, add_special_tokens=False)
        self.assertListEqual(ids, rust_ids)

        rust_tokenizer = self.get_rust_tokenizer()
        ids = tokenizer.encode(sequence)
        rust_ids = rust_tokenizer.encode(sequence)
        self.assertListEqual(ids, rust_ids)

    def test_chinese(self):
        tokenizer = BasicTokenizer()

        self.assertListEqual(tokenizer.tokenize("ah\u535A\u63A8zz"), ["ah", "\u535A", "\u63A8", "zz"])

    def test_basic_tokenizer_lower(self):

~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/tokenization/test_tokenization_utils.py",
 "old": "    @require_tokenizers\n    def test_instantiation_from_tokenizers(self):",
 "new": "    @require_tokenizers\n    def test_decode_skip_special_tokens_out_of_vocabulary_ids(self):\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            vocab_file = os.path.join(tmpdirname, \"vocab.txt\")\n            with open(vocab_file, \"w\", encoding=\"utf-8\") as f:\n                f.write(\"\\n\".join([\"[PAD]\", \"[UNK]\", \"[CLS]\", \"[SEP]\", \"[MASK]\", \"hello\", \"world\"]))\n            slow, fast = BertTokenizer(vocab_file), BertTokenizerFast(vocab_file)\n\n        # 100 is not in the vocabulary: the slow tokenizer converts it to `[UNK]`\n        ids = [2, 5, 100, 6, 1, 3, 0]\n        self.assertEqual(slow.decode(ids), \"[CLS] hello [UNK] world [UNK] [SEP] [PAD]\")\n        self.assertEqual(slow.decode(ids, skip_special_tokens=True), \"hello world\")\n        self.assertEqual(slow.decode(ids, skip_special_tokens=True), fast.decode(ids, skip_special_tokens=True))\n\n    @require_tokenizers\n    def test_instantiation_from_tokenizers(self):"
}
~~~

**Result 14**

~~~
Edited /testbed/tests/tokenization/test_tokenization_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
cd /testbed; python -m pytest -q -k "skip_special_tokens" tests/models/wav2vec2/test_tokenization_wav2vec2.py tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py tests/tokenization/test_tokenization_utils.py 2>&1 | grep -E "^E  |^(FAILED|ERROR)|passed|failed|^>"
~~~

**Result 15**

~~~
exit code 0, 5.9s
>       self.assertEqual(tokenizer.batch_decode(sample_ids, skip_special_tokens=True), ["BYE BYE", "", ""])
E       AssertionError: Lists differ: ['BYE BYE<unk>', '<unk>', ''] != ['BYE BYE', '', '']
E
E       First differing element 0:
E       'BYE BYE<unk>'
E       'BYE BYE'
E
E       - ['BYE BYE<unk>', '<unk>', '']
E       ?          -----    -----
E
E       + ['BYE BYE', '', '']
>       self.assertEqual(tokenizer.batch_decode(sample_ids, skip_special_tokens=True), ["BYE BYE", "BYE!?", "", ""])
E       AssertionError: Lists differ: ['BYE BYE<unk>', 'BYE<unk>!?', '<unk>', ''] != ['BYE BYE', 'BYE!?', '', '']
E
E       First differing element 0:
E       'BYE BYE<unk>'
E       'BYE BYE'
E
E       - ['BYE BYE<unk>', 'BYE<unk>!?', '<unk>', '']
E       ?          -----       -----      -----
E
E       + ['BYE BYE', 'BYE!?', '', '']
>       self.assertEqual(slow.decode(ids, skip_special_tokens=True), "hello world")
E       AssertionError: 'hello [UNK] world' != 'hello world'
E       - hello [UNK] world
E       ?      ------
E       + hello world
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_skip_special_tokens
FAILED tests/models/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_skip_special_tokens
FAILED tests/tokenization/test_tokenization_utils.py::TokenizerUtilsTest::test_decode_skip_special_tokens_out_of_vocabulary_ids
3 failed, 1 skipped, 232 deselected, 4 warnings in 2.26s

~~~

**Assistant**

~~~
All three fail for the issue's reason. The phoneme test is skipped because `phonemizer` isn't installed, so I'll run that one with the gate bypassed. Now the fix.
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:",
 "replace_all": true
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (2 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py",
 "old": "        # group same tokens into non-repeating tokens in CTC style decoding\n        if group_tokens:",
 "new": "        if len(tokens) == 0:\n            return {\"text\": \"\", \"char_offsets\": []}\n        # group same tokens into non-repeating tokens in CTC style decoding\n        if group_tokens:"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/models/whisper/tokenization_whisper.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:"
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/models/whisper/tokenization_whisper.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/models/big_bird/tokenization_big_bird.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/models/big_bird/tokenization_big_bird.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/models/xlnet/tokenization_xlnet.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/models/xlnet/tokenization_xlnet.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils.py",
 "old": "            if skip_special_tokens and token in self.all_special_ids:",
 "new": "            if skip_special_tokens and token in self.all_special_tokens:"
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/tokenization_utils.py (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; grep -n \"phonemizer\" src/transformers/utils/import_utils.py src/transformers/testing_utils.py | head; \ncat > /tmp/run_ph.py <<'E'\nimport sys, pytest\nimport transformers.testing_utils as t\nt.require_phonemizer = lambda c: c\nsys.exit(pytest.main(sys.argv[1:]))\nE\nP=tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py\npython /tmp/run_ph.py -q -k skip_special $P 2>&1 | grep -E \"^E  |^(FAILED|ERROR)|passed|failed\"\npython -m pytest -q -n 8 tests/models/{wav2vec2,wav2vec2_phoneme,whisper,big_bird,xlnet,gemma,bert,gpt2,t5,byt5,canine,ctrl,llama,speecht5,vits,mgp_str,clvp,perceiver,fsmt}/test_tokenization_*.py tests/tokenization > /tmp/new.txt 2>&1; grep -E \"^(FAILED|ERROR)\" /tmp/new.txt | cut -c1-170 | sort > /tmp/new_f.txt; tail -1 /tmp/new.txt; diff <(sed 's/ - .*//' /tmp/base_f.txt) <(sed 's/ - .*//' /tmp/new_f.txt) && echo same\nruff check src/transformers/tokenization_utils.py src/transformers/models/{wav2vec2,wav2vec2_phoneme}; ruff format --check src/transformers/models/{wav2vec2,wav2vec2_phoneme,whisper} tests/models/wav2vec2 tests/models/wav2vec2_phoneme tests/tokenization; git status --short",
 "timeout_s": 1500
}
~~~

**Result 23**

~~~
exit code 0, 114.7s
src/transformers/utils/import_utils.py:117:_phonemizer_available = _is_package_available("phonemizer")
src/transformers/utils/import_utils.py:890:def is_phonemizer_available():
src/transformers/utils/import_utils.py:891:    return _phonemizer_available
src/transformers/utils/import_utils.py:1150:{0} requires the phonemizer library but it was not found in your environment. You can install it with pip:
src/transformers/utils/import_utils.py:1151:`pip install phonemizer`. Please note that you may need to restart your runtime after installation.
src/transformers/utils/import_utils.py:1286:        ("phonemizer", (is_phonemizer_available, PHONEMIZER_IMPORT_ERROR)),
src/transformers/testing_utils.py:86:    is_phonemizer_available,
src/transformers/testing_utils.py:1025:def require_phonemizer(test_case):
src/transformers/testing_utils.py:1027:    Decorator marking a test that requires phonemizer
src/transformers/testing_utils.py:1029:    return unittest.skipUnless(is_phonemizer_available(), "test requires phonemizer")(test_case)
1 passed, 104 deselected, 3 warnings in 1.64s
388 failed, 1351 passed, 236 skipped, 467 warnings, 28 errors in 104.97s (0:01:44)
same
/usr/bin/bash: line 11: ruff: command not found
/usr/bin/bash: line 11: ruff: command not found
 M src/transformers/models/big_bird/tokenization_big_bird.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
 M src/transformers/models/whisper/tokenization_whisper.py
 M src/transformers/models/xlnet/tokenization_xlnet.py
 M src/transformers/tokenization_utils.py
 M tests/models/wav2vec2/test_tokenization_wav2vec2.py
 M tests/models/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py
 M tests/tokenization/test_tokenization_utils.py

~~~

**Assistant**

~~~
`skip_special_tokens=True` now removes every special token in `Wav2Vec2CTCTokenizer`, including `<unk>`.

**Cause:** as you suspected, the filter compared token strings with `self.all_special_ids`, which holds integers, so it never matched. Special tokens in the vocabulary were already dropped by id earlier. What got through were ids outside the vocabulary, which the tokenizer turns into `<unk>` after that step.

**Fix:** the check now uses `self.all_special_tokens`. The same faulty line was in other slow tokenizers, so I changed it there too:
- **Where the bug showed:** `Wav2Vec2CTCTokenizer`, the older `Wav2Vec2Tokenizer`, `Wav2Vec2PhonemeCTCTokenizer`, and the shared `PreTrainedTokenizer._decode`. The shared fix covers BERT, for example, where the slow tokenizer now matches the fast one.
- **For consistency:** Whisper, BigBird and XLNet. I don't expect any change in their output.

The phoneme tokenizer also crashed when there was nothing left to decode, which is now more likely when a sequence is all `<unk>`. It now returns an empty string, like the CTC tokenizer.

**Tests:** I added tests for both Wav2Vec2 tokenizers, the phoneme tokenizer and the shared decode (using BERT), and they pass. `phonemizer` isn't installed here, so I ran the phoneme test with its install check bypassed.

I also ran 19 models' tokenizer tests plus `tests/tokenization`. The same 416 tests fail or error before and after the change; many of them load files from the Hub, and there is no network here. `ruff` isn't installed, so linting hasn't been run.

**Separate problem, not changed:** `skip_special_tokens=True` removes `<pad>` before repeated letters are merged. In CTC decoding, `<pad>` is what separates genuine double letters, so `L <pad> L` becomes `L`, and "HELLO" can come out as "HELO". This could skew the WER/CER in your script. For the predictions, you can decode without `skip_special_tokens`, since `<pad>` is always removed, and strip `<s>`, `</s>` and `<unk>` from the text yourself.
~~~

Session completed.
