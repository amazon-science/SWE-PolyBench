# huggingface__transformers-16661

Local evaluation result: resolved.

Submitted patch SHA-256: `e26e407b0722e330215e6222a9e98edd88a92f22542b003de2b8052a64e3ba80`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n "_token_id\b\|_tokens_ids\|_token_type_id" src/transformers/tokenization_utils_base.py; sed -n 930,1330p src/transformers/tokenization_utils_base.py
~~~

**Result 1**

~~~
exit code 0, 1.5s
33cb21150 bert: properly mention deprecation of TF2 conversion script (#16171)
af14c6197 RegNet (#16188)
3e26e78b3 Update Support image on README.md (#16615)
 M src/transformers/utils/hub.py
794:        self._pad_token_type_id = 0
1067:    def bos_token_id(self) -> Optional[int]:
1077:    def eos_token_id(self) -> Optional[int]:
1087:    def unk_token_id(self) -> Optional[int]:
1096:    def sep_token_id(self) -> Optional[int]:
1106:    def pad_token_id(self) -> Optional[int]:
1115:    def pad_token_type_id(self) -> int:
1119:        return self._pad_token_type_id
1122:    def cls_token_id(self) -> Optional[int]:
1134:    def mask_token_id(self) -> Optional[int]:
1144:    def additional_special_tokens_ids(self) -> List[int]:
1151:    @bos_token_id.setter
1152:    def bos_token_id(self, value):
1155:    @eos_token_id.setter
1156:    def eos_token_id(self, value):
1159:    @unk_token_id.setter
1160:    def unk_token_id(self, value):
1163:    @sep_token_id.setter
1164:    def sep_token_id(self, value):
1167:    @pad_token_id.setter
1168:    def pad_token_id(self, value):
1171:    @cls_token_id.setter
1172:    def cls_token_id(self, value):
1175:    @mask_token_id.setter
1176:    def mask_token_id(self, value):
1179:    @additional_special_tokens_ids.setter
1180:    def additional_special_tokens_ids(self, values):
1308:            return_token_type_ids (`bool`, *optional*):
1342:            - **token_type_ids** -- List of token type ids to be fed to a model (when `return_token_type_ids=True` or
1401:            `self.bos_token_id`.
1404:            `self.eos_token_id`.
1407:            `self.unk_token_id`.
1410:            associated to `self.sep_token` and `self.sep_token_id`.
1413:            attention mechanisms or loss computation. Will be associated to `self.pad_token` and `self.pad_token_id`.
1416:            `self.cls_token` and `self.cls_token_id`.
1419:            BERT). Will be associated to `self.mask_token` and `self.mask_token_id`.
1423:            `self.additional_special_tokens_ids`.
2349:        if padding_strategy != PaddingStrategy.DO_NOT_PAD and (not self.pad_token or self.pad_token_id < 0):
2384:        return_token_type_ids: Optional[bool] = None,
2465:                return_token_type_ids=return_token_type_ids,
2486:                return_token_type_ids=return_token_type_ids,
2509:        return_token_type_ids: Optional[bool] = None,
2559:            return_token_type_ids=return_token_type_ids,
2581:        return_token_type_ids: Optional[bool] = None,
2611:        return_token_type_ids: Optional[bool] = None,
2656:            return_token_type_ids=return_token_type_ids,
2684:        return_token_type_ids: Optional[bool] = None,
2716:        `self.pad_token_id` and `self.pad_token_type_id`)
2856:    def create_token_type_ids_from_sequences(
2908:        return_token_type_ids: Optional[bool] = None,
2948:        if return_token_type_ids and not add_special_tokens:
2952:                "set return_token_type_ids to None."
2967:        if return_token_type_ids is None:
2968:            return_token_type_ids = "token_type_ids" in self.model_input_names
2995:            token_type_ids = self.create_token_type_ids_from_sequences(ids, pair_ids)
3002:        if return_token_type_ids:
3209:                        encoded_inputs["token_type_ids"] + [self.pad_token_type_id] * difference
3213:                encoded_inputs[self.model_input_names[0]] = required_input + [self.pad_token_id] * difference
3218:                    encoded_inputs["token_type_ids"] = [self.pad_token_type_id] * difference + encoded_inputs[
3223:                encoded_inputs[self.model_input_names[0]] = [self.pad_token_id] * difference + required_input
        # Let's see how to increase the vocabulary of Bert model and tokenizer
        tokenizer = BertTokenizerFast.from_pretrained("bert-base-uncased")
        model = BertModel.from_pretrained("bert-base-uncased")

        num_added_toks = tokenizer.add_tokens(["new_tok1", "my_new-tok2"])
        print("We have added", num_added_toks, "tokens")
        # Notice: resize_token_embeddings expect to receive the full size of the new vocabulary, i.e., the length of the tokenizer.
        model.resize_token_embeddings(len(tokenizer))
        ```"""
        if not new_tokens:
            return 0

        if not isinstance(new_tokens, (list, tuple)):
            new_tokens = [new_tokens]

        return self._add_tokens(new_tokens, special_tokens=special_tokens)

    def _add_tokens(self, new_tokens: Union[List[str], List[AddedToken]], special_tokens: bool = False) -> int:
        raise NotImplementedError

    @property
    def bos_token(self) -> str:
        """
        `str`: Beginning of sentence token. Log an error if used while not having been set.
        """
        if self._bos_token is None and self.verbose:
            logger.error("Using bos_token, but it is not set yet.")
            return None
        return str(self._bos_token)

    @property
    def eos_token(self) -> str:
        """
        `str`: End of sentence token. Log an error if used while not having been set.
        """
        if self._eos_token is None and self.verbose:
            logger.error("Using eos_token, but it is not set yet.")
            return None
        return str(self._eos_token)

    @property
    def unk_token(self) -> str:
        """
        `str`: Unknown token. Log an error if used while not having been set.
        """
        if self._unk_token is None and self.verbose:
            logger.error("Using unk_token, but it is not set yet.")
            return None
        return str(self._unk_token)

    @property
    def sep_token(self) -> str:
        """
        `str`: Separation token, to separate context and query in an input sequence. Log an error if used while not
        having been set.
        """
        if self._sep_token is None and self.verbose:
            logger.error("Using sep_token, but it is not set yet.")
            return None
        return s
...[5491 characters omitted]...
ken = self.convert_tokens_to_ids(value)

    @eos_token_id.setter
    def eos_token_id(self, value):
        self._eos_token = self.convert_tokens_to_ids(value)

    @unk_token_id.setter
    def unk_token_id(self, value):
        self._unk_token = self.convert_tokens_to_ids(value)

    @sep_token_id.setter
    def sep_token_id(self, value):
        self._sep_token = self.convert_tokens_to_ids(value)

    @pad_token_id.setter
    def pad_token_id(self, value):
        self._pad_token = self.convert_tokens_to_ids(value)

    @cls_token_id.setter
    def cls_token_id(self, value):
        self._cls_token = self.convert_tokens_to_ids(value)

    @mask_token_id.setter
    def mask_token_id(self, value):
        self._mask_token = self.convert_tokens_to_ids(value)

    @additional_special_tokens_ids.setter
    def additional_special_tokens_ids(self, values):
        self._additional_special_tokens = [self.convert_tokens_to_ids(value) for value in values]

    @property
    def special_tokens_map(self) -> Dict[str, Union[str, List[str]]]:
        """
        `Dict[str, Union[str, List[str]]]`: A dictionary mapping special token class attributes (`cls_token`,
        `unk_token`, etc.) to their values (`'<unk>'`, `'<cls>'`, etc.).

        Convert potential tokens of `tokenizers.AddedToken` type to string.
        """
        set_attr = {}
        for attr in self.SPECIAL_TOKENS_ATTRIBUTES:
            attr_value = getattr(self, "_" + attr)
            if attr_value:
                set_attr[attr] = (
                    type(attr_value)(str(attr_value_sub) for attr_value_sub in attr_value)
                    if isinstance(attr_value, (list, tuple))
                    else str(attr_value)
                )
        return set_attr

    @property
    def special_tokens_map_extended(self) -> Dict[str, Union[str, AddedToken, List[Union[str, AddedToken]]]]:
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
    def all_special_tokens(self) -> List[str]:
        """
        `List[str]`: All the special tokens (`'<unk>'`, `'<cls>'`, etc.) mapped to class attributes.

        Convert tokens of `tokenizers.AddedToken` type to string.
        """
        all_toks = [str(s) for s in self.all_special_tokens_extended]
        return all_toks

    @property
    def all_special_tokens_extended(self) -> List[Union[str, AddedToken]]:
        """
        `List[Union[str, tokenizers.AddedToken]]`: All the special tokens (`'<unk>'`, `'<cls>'`, etc.) mapped to class
        attributes.

        Don't convert tokens of `tokenizers.AddedToken` type to string so they can be used to control more finely how
        special tokens are tokenized.
        """
        all_toks = []
        set_attr = self.special_tokens_map_extended
        for attr_value in set_attr.values():
            all_toks = all_toks + (list(attr_value) if isinstance(attr_value, (list, tuple)) else [attr_value])
        all_toks = list(OrderedDict.fromkeys(all_toks))
        return all_toks

    @property
    def all_special_ids(self) -> List[int]:
        """
        `List[int]`: List the ids of the special tokens(`'<unk>'`, `'<cls>'`, etc.) mapped to class attributes.
        """
        all_toks = self.all_special_tokens
        all_ids = self.convert_tokens_to_ids(all_toks)
        return all_ids


ENCODE_KWARGS_DOCSTRING = r"""
            add_special_tokens (`bool`, *optional*, defaults to `True`):
                Whether or not to encode the sequences with the special tokens relative to their model.
            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `False`):
                Activates and controls padding. Accepts the following values:

                - `True` or `'longest'`: Pad to the longest sequence in the batch (or no padding if only a single
                  sequence if provided).
                - `'max_length'`: Pad to a maximum length specified with the argument `max_length` or to the maximum
                  acceptable input length for the model if that argument is not provided.
                - `False` or `'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of different
                  lengths).
            truncation (`bool`, `str` or [`~tokenization_utils_base.TruncationStrategy`], *optional*, defaults to `False`):
                Activates and controls truncation. Accepts the following values:

                - `True` or `'longest_first'`: Truncate to a maximum length specified with the argument `max_length` or
                  to the maximum acceptable input length for the model if that argument is not provided. This will
                  truncate token by token, removing a token from the longest sequence in the pair if a pair of
                  sequences (or a batch of pairs) is provided.
                - `'only_first'`: Truncate to a maximum length specified with the argument `max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided. This will only
                  truncate the first sequence of a pair if a pair of sequences (or a batch of pairs) is provided.
                - `'only_second'`: Truncate to a maximum length specified with the argument `max_length` or to the
                  maximum acceptable input length for the model if that argument is not provided. This will only
                  truncate the second sequence of a pair if a pair of sequences (or a batch of pairs) is provided.
                - `False` or `'do_not_truncate'` (default): No truncation (i.e., can output batch with sequence lengths
                  greater than the model maximum admissible input size).
            max_length (`int`, *optional*):
                Controls the maximum length to use by one of the truncation/padding parameters.

                If left unset or set to `None`, this will use the predefined model maximum length if a maximum length
                is required by one of the truncation/padding parameters. If the model has no specific maximum input
                length (like XLNet) truncation/padding to a maximum length will be deactivated.
            stride (`int`, *optional*, defaults to 0):
                If set to a number along with `max_length`, the overflowing tokens returned when
                `return_overflowing_tokens=True` will contain some tokens from the end of the truncated sequence
                returned to provide some overlap between truncated and overflowing sequences. The value of this
                argument defines the number of overlapping tokens.
            is_split_into_words (`bool`, *optional*, defaults to `False`):
                Whether or not the input is already pre-tokenized (e.g., split into words). If set to `True`, the
                tokenizer assumes the input is already split into words (for instance, by splitting it on whitespace)
                which it will tokenize. This is useful for NER or token classification.
            pad_to_multiple_of (`int`, *optional*):
                If set will pad the sequence to a multiple of the provided value. This is especially useful to enable
                the use of Tensor Cores on NVIDIA hardware with compute capability >= 7.5 (Volta).
            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return Numpy `np.ndarray` objects.
"""

ENCODE_PLUS_ADDITIONAL_KWARGS_DOCSTRING = r"""
            return_token_type_ids (`bool`, *optional*):
                Whether to return token type IDs. If left to the default, will return the token type IDs according to
                the specific tokenizer's default, defined by the `return_outputs` attribute.

                [What are token type IDs?](../glossary#token-type-ids)
            return_attention_mask (`bool`, *optional*):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific tokenizer's default, defined by the `return_outputs` attribute.

                [What are attention masks?](../glossary#attention-mask)
            return_overflowing_tokens (`bool`, *optional*, defaults to `False`):
                Whether or not to return overflowing token sequences. If a pair of sequences of input ids (or a batch
                of pairs) is provided with `truncation_strategy = longest_first` or `True`, an error is raised instead
                of returning overflowing tokens.
            return_special_tokens_mask (`bool`, *optional*, defaults to `False`):
                Whether or not to return special tokens mask information.
            return_offsets_mapping (`bool`, *optional*, defaults to `False`):
                Whether or not to return `(char_start, char_end)` for each token.

                This is only available on fast tokenizers inheriting from [`PreTrainedTokenizerFast`], if using
                Python's tokenizer, this method will raise `NotImplementedError`.
            return_length  (`bool`, *optional*, defaults to `False`):
                Whether or not to return the lengths of the encoded inputs.

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "(_token_id|_tokens_ids|special_tokens_ids)\.setter" src templates; grep -rnE "(tokenizer|self)\.(bos|eos|unk|sep|pad|cls|mask|additional_special)_tokens?_ids? = " src tests examples templates| head -40; grep -n "def convert_ids_to_tokens" -A45 src/transformers/tokenization_utils.py src/transformers/tokenization_utils_fast.py; grep -n "def convert_tokens_to_ids" -A35 src/transformers/tokenization_utils.py src/transformers/tokenization_utils_fast.py
~~~

**Result 2**

~~~
exit code 0, 1.0s
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:223:    @word_delimiter_token_id.setter
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:786:    @word_delimiter_token_id.setter
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:280:    @word_delimiter_token_id.setter
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:308:    @phone_delimiter_token_id.setter
src/transformers/tokenization_utils_base.py:1151:    @bos_token_id.setter
src/transformers/tokenization_utils_base.py:1155:    @eos_token_id.setter
src/transformers/tokenization_utils_base.py:1159:    @unk_token_id.setter
src/transformers/tokenization_utils_base.py:1163:    @sep_token_id.setter
src/transformers/tokenization_utils_base.py:1167:    @pad_token_id.setter
src/transformers/tokenization_utils_base.py:1171:    @cls_token_id.setter
src/transformers/tokenization_utils_base.py:1175:    @mask_token_id.setter
src/transformers/tokenization_utils_base.py:1179:    @additional_special_tokens_ids.setter
src/transformers/models/reformer/modeling_reformer.py:1023:        self.pad_token_id = config.pad_token_id
src/transformers/models/fsmt/configuration_fsmt.py:38:        self.bos_token_id = bos_token_id
src/transformers/models/decision_transformer/configuration_decision_transformer.py:171:        self.bos_token_id = bos_token_id
src/transformers/models/decision_transformer/configuration_decision_transformer.py:172:        self.eos_token_id = eos_token_id
src/transformers/models/xlm/configuration_xlm.py:224:        self.mask_token_id = mask_token_id
src/transformers/models/marian/convert_marian_to_pytorch.py:499:            self.pad_token_id = self.wemb.shape[0] - 1
src/transformers/models/marian/convert_marian_to_pytorch.py:507:            self.pad_token_id = self.wemb.shape[0] - 1
src/transformers/models/gpt2/configuration_gpt2.py:190:        self.bos_token_id = bos_token_id
src/transformers/models/gpt2/configuration_gpt2.py:191:        self.eos_token_id = eos_token_id
src/transformers/models/deberta_v2/configuration_deberta_v2.py:124:        self.pad_token_id = pad_token_id
src/transformers/models/deberta/configuration_deberta.py:126:        self.pad_token_id = pad_token_id
src/transformers/models/longformer/modeling_tf_longformer.py:1645:        self.pad_token_id = config.pad_token_id
src/transformers/models/gpt_neo/configuration_gpt_neo.py:146:        self.bos_token_id = bos_token_id
src/transformers/models/gpt_neo/configuration_gpt_neo.py:147:        self.eos_token_id = eos_token_id
src/transformers/models/big_bird/modeling_big_bird.py:2943:        self.sep_token_id = config.sep_token_id
src/transformers/models/gptj/configuration_gptj.py:136:        self.bos_token_id = bos_token_id
src/transformers/models/gptj/configuration_gptj.py:137:        self.eos_token_id = eos_token_id
src/transformers/models/xlnet/configuration_xlnet.py:216:        self.bos_token_id = bos_token_id
src/transformers/models/xlnet/configuration_xlnet.py:217:        self.pad_token_id = pad_token_id
src/transformers/models/xlnet/configuration_xlnet.py:218:        self.eos_token_id = eos_token_id
src/transformers/configuration_utils.py:324:        self.bos_token_id = kwargs.pop("bos_token_id", None)
src/transformers/configuration_utils.py:325:        self.pad_token_id = kwargs.pop("pad_token_id", None)
src/transformers/configuration_utils.py:326:        self.eos_token_id = kwargs.pop("eos_token_id", None)
src/transformers/configuration_utils.py:327:        self.sep_token_id = kwargs.pop("sep_token_id", None)
src/transformers/pipelines/base.py:117:                "`pipe.tokenizer.pad_token_id = model.config.eos_token_id`."
src/transformers/generation_tf_logits_process.py:217:        self.eos_token_id = eos_token_id
src/transformers/generation_tf_logits_process.py:419:        self.bos_token_id = bos_token_id
src/transformers/generation_tf_logits_process.py:452:        self.eos_token_id = eos_token_id
src/transformers/generation_flax_logits_process.py:203:        self.bos_token_id = bos_token_id
src/transformers/generation_flax_logits_process.py:228:        self.eos_token_id = eos_token_id
src/transformers/generation_flax_logits_process.py:259:        self.eos_token_id = eos_token_id
src/transformers/generation_logits_process.py:115:        self.eos_token_id = eos_token_id
src/transformers/generation_logits_process.py:603:        self.bos_token_id = bos_token_id
src/transformers/generation_logits_process.py:627:        self.eos_token_id = eos_token_id
src/transformers/generation_logits_process.py:673:        self.eos_token_id = eos_token_id
tests/openai/test_modeling_openai.py:66:        self.pad_token_id = self.vocab_size - 1
tests/openai/test_modeling_tf_openai.py:66:        self.pad_token_id = self.vocab_size - 1
tests/mbart/test_modeling_mbart.py:112:        self.eos_token_id = eos_token_id
tests/mbart/test_modeling_mbart.py:113:        self.pad_token_id = pad_token_id
tests/mbart/test_modeling_mbart.py:114:        self.bos_token_id = bos_token_id
src/transformers/tokenization_utils.py:873:    def convert_ids_to_tokens(self, ids: int, skip_special_tokens: bool = False) -> str:
src/transformers/tokenization_utils.py-874-        ...
src/transformers/tokenization_utils.py-875-
src/transformers/tokenization_utils.py-876-    @overload
src/transformers/tokenization_utils.py:877:    def convert_ids_to_tokens(self, ids: List[int], skip_special_tokens: bool = False) -> List[str]:
src/transformers/tokenization_utils.py-878-        ...
src/transformers/tokenization_utils.py-879-
src/transformers/tokenization_utils.py:880:    def convert_ids_to_tokens(
src/transformers/tokenization_utils.py-881-        self, ids: Union[int, List[int]], skip_special_tokens: bool = False
src/transformers/tokenization_utils.py-882-    ) -> Union[str, List[str]]:
src/transformers/tokenization_utils.py-883-        """
src/transformers/tokenization_utils.py-884-        Converts a single index or a sequence of indices in a token or a s
...[3122 characters omitted]...
n_utils.py-924-        **kwargs
src/transformers/tokenization_utils.py-925-    ) -> str:
--
src/transformers/tokenization_utils_fast.py:291:    def convert_ids_to_tokens(
src/transformers/tokenization_utils_fast.py-292-        self, ids: Union[int, List[int]], skip_special_tokens: bool = False
src/transformers/tokenization_utils_fast.py-293-    ) -> Union[str, List[str]]:
src/transformers/tokenization_utils_fast.py-294-        """
src/transformers/tokenization_utils_fast.py-295-        Converts a single index or a sequence of indices in a token or a sequence of tokens, using the vocabulary and
src/transformers/tokenization_utils_fast.py-296-        added tokens.
src/transformers/tokenization_utils_fast.py-297-
src/transformers/tokenization_utils_fast.py-298-        Args:
src/transformers/tokenization_utils_fast.py-299-            ids (`int` or `List[int]`):
src/transformers/tokenization_utils_fast.py-300-                The token id (or token ids) to convert to tokens.
src/transformers/tokenization_utils_fast.py-301-            skip_special_tokens (`bool`, *optional*, defaults to `False`):
src/transformers/tokenization_utils_fast.py-302-                Whether or not to remove special tokens in the decoding.
src/transformers/tokenization_utils_fast.py-303-
src/transformers/tokenization_utils_fast.py-304-        Returns:
src/transformers/tokenization_utils_fast.py-305-            `str` or `List[str]`: The decoded token(s).
src/transformers/tokenization_utils_fast.py-306-        """
src/transformers/tokenization_utils_fast.py-307-        if isinstance(ids, int):
src/transformers/tokenization_utils_fast.py-308-            return self._tokenizer.id_to_token(ids)
src/transformers/tokenization_utils_fast.py-309-        tokens = []
src/transformers/tokenization_utils_fast.py-310-        for index in ids:
src/transformers/tokenization_utils_fast.py-311-            index = int(index)
src/transformers/tokenization_utils_fast.py-312-            if skip_special_tokens and index in self.all_special_ids:
src/transformers/tokenization_utils_fast.py-313-                continue
src/transformers/tokenization_utils_fast.py-314-            tokens.append(self._tokenizer.id_to_token(index))
src/transformers/tokenization_utils_fast.py-315-        return tokens
src/transformers/tokenization_utils_fast.py-316-
src/transformers/tokenization_utils_fast.py-317-    def tokenize(self, text: str, pair: Optional[str] = None, add_special_tokens: bool = False, **kwargs) -> List[str]:
src/transformers/tokenization_utils_fast.py-318-        return self.encode_plus(text=text, text_pair=pair, add_special_tokens=add_special_tokens, **kwargs).tokens()
src/transformers/tokenization_utils_fast.py-319-
src/transformers/tokenization_utils_fast.py-320-    def set_truncation_and_padding(
src/transformers/tokenization_utils_fast.py-321-        self,
src/transformers/tokenization_utils_fast.py-322-        padding_strategy: PaddingStrategy,
src/transformers/tokenization_utils_fast.py-323-        truncation_strategy: TruncationStrategy,
src/transformers/tokenization_utils_fast.py-324-        max_length: int,
src/transformers/tokenization_utils_fast.py-325-        stride: int,
src/transformers/tokenization_utils_fast.py-326-        pad_to_multiple_of: Optional[int],
src/transformers/tokenization_utils_fast.py-327-    ):
src/transformers/tokenization_utils_fast.py-328-        """
src/transformers/tokenization_utils_fast.py-329-        Define the truncation and the padding strategies for fast tokenizers (provided by HuggingFace tokenizers
src/transformers/tokenization_utils_fast.py-330-        library) and restore the tokenizer settings afterwards.
src/transformers/tokenization_utils_fast.py-331-
src/transformers/tokenization_utils_fast.py-332-        The provided tokenizer has no padding / truncation strategy before the managed section. If your tokenizer set a
src/transformers/tokenization_utils_fast.py-333-        padding / truncation strategy before, then it will be reset to no padding / truncation when exiting the managed
src/transformers/tokenization_utils_fast.py-334-        section.
src/transformers/tokenization_utils_fast.py-335-
src/transformers/tokenization_utils_fast.py-336-        Args:
src/transformers/tokenization_utils.py:559:    def convert_tokens_to_ids(self, tokens: Union[str, List[str]]) -> Union[int, List[int]]:
src/transformers/tokenization_utils.py-560-        """
src/transformers/tokenization_utils.py-561-        Converts a token string (or a sequence of tokens) in a single integer id (or a sequence of ids), using the
src/transformers/tokenization_utils.py-562-        vocabulary.
src/transformers/tokenization_utils.py-563-
src/transformers/tokenization_utils.py-564-        Args:
src/transformers/tokenization_utils.py-565-            tokens (`str` or `List[str]`): One or several token(s) to convert to token id(s).
src/transformers/tokenization_utils.py-566-
src/transformers/tokenization_utils.py-567-        Returns:
src/transformers/tokenization_utils.py-568-            `int` or `List[int]`: The token id or list of token ids.
src/transformers/tokenization_utils.py-569-        """
src/transformers/tokenization_utils.py-570-        if tokens is None:
src/transformers/tokenization_utils.py-571-            return None
src/transformers/tokenization_utils.py-572-
src/transformers/tokenization_utils.py-573-        if isinstance(tokens, str):
src/transformers/tokenization_utils.py-574-            return self._convert_token_to_id_with_added_voc(tokens)
src/transformers/tokenization_utils.py-575-
src/transformers/tokenization_utils.py-576-        ids = []
src/transformers/tokenization_utils.py-577-        for token in tokens:
src/transformers/tokenization_utils.py-578-            ids.append(self._convert_token_to_id_with_added_voc(token))
src/transformers/tokenization_utils.py-579-        return ids
src/transformers/tokenization_utils.py-580-
src/transformers/tokenization_utils.py-581-    def _convert_token_to_id_with_added_voc(self, token):
src/transformers/tokenization_utils.py-582-        if token is None:
src/transformers/tokenization_utils.py-583-            return None
src/transformers/tokenization_utils.py-584-
src/transformers/tokenization_utils.py-585-        if token in self.added_tokens_encoder:
src/transformers/tokenization_utils.py-586-            return self.added_tokens_encoder[token]
src/transformers/tokenization_utils.py-587-        return self._convert_token_to_id(token)
src/transformers/tokenization_utils.py-588-
src/transformers/tokenization_utils.py-589-    def _convert_token_to_id(self, token):
src/transformers/tokenization_utils.py-590-        raise NotImplementedError
src/transformers/tokenization_utils.py-591-
src/transformers/tokenization_utils.py-592-    def _encode_plus(
src/transformers/tokenization_utils.py-593-        self,
src/transformers/tokenization_utils.py-594-        text: Union[TextInput, PreTokenizedInput, EncodedInput],
--
src/transformers/tokenization_utils_fast.py:233:    def convert_tokens_to_ids(self, tokens: Union[str, List[str]]) -> Union[int, List[int]]:
src/transformers/tokenization_utils_fast.py-234-        """
src/transformers/tokenization_utils_fast.py-235-        Converts a token string (or a sequence of tokens) in a single integer id (or a sequence of ids), using the
src/transformers/tokenization_utils_fast.py-236-        vocabulary.
src/transformers/tokenization_utils_fast.py-237-
src/transformers/tokenization_utils_fast.py-238-        Args:
src/transformers/tokenization_utils_fast.py-239-            tokens (`str` or `List[str]`): One or several token(s) to convert to token id(s).
src/transformers/tokenization_utils_fast.py-240-
src/transformers/tokenization_utils_fast.py-241-        Returns:
src/transformers/tokenization_utils_fast.py-242-            `int` or `List[int]`: The token id or list of token ids.
src/transformers/tokenization_utils_fast.py-243-        """
src/transformers/tokenization_utils_fast.py-244-        if tokens is None:
src/transformers/tokenization_utils_fast.py-245-            return None
src/transformers/tokenization_utils_fast.py-246-
src/transformers/tokenization_utils_fast.py-247-        if isinstance(tokens, str):
src/transformers/tokenization_utils_fast.py-248-            return self._convert_token_to_id_with_added_voc(tokens)
src/transformers/tokenization_utils_fast.py-249-
src/transformers/tokenization_utils_fast.py-250-        ids = []
src/transformers/tokenization_utils_fast.py-251-        for token in tokens:
src/transformers/tokenization_utils_fast.py-252-            ids.append(self._convert_token_to_id_with_added_voc(token))
src/transformers/tokenization_utils_fast.py-253-        return ids
src/transformers/tokenization_utils_fast.py-254-
src/transformers/tokenization_utils_fast.py-255-    def _convert_token_to_id_with_added_voc(self, token: str) -> int:
src/transformers/tokenization_utils_fast.py-256-        index = self._tokenizer.token_to_id(token)
src/transformers/tokenization_utils_fast.py-257-        if index is None:
src/transformers/tokenization_utils_fast.py-258-            return self.unk_token_id
src/transformers/tokenization_utils_fast.py-259-        return index
src/transformers/tokenization_utils_fast.py-260-
src/transformers/tokenization_utils_fast.py-261-    def _convert_id_to_token(self, index: int) -> Optional[str]:
src/transformers/tokenization_utils_fast.py-262-        return self._tokenizer.id_to_token(int(index))
src/transformers/tokenization_utils_fast.py-263-
src/transformers/tokenization_utils_fast.py-264-    def _add_tokens(self, new_tokens: List[Union[str, AddedToken]], special_tokens=False) -> int:
src/transformers/tokenization_utils_fast.py-265-        if special_tokens:
src/transformers/tokenization_utils_fast.py-266-            return self._tokenizer.add_special_tokens(new_tokens)
src/transformers/tokenization_utils_fast.py-267-
src/transformers/tokenization_utils_fast.py-268-        return self._tokenizer.add_tokens(new_tokens)

~~~

#### 3. bash

~~~
cd /testbed; ls tests | grep -i token; grep -nE "    def |_token_id|setattr" tests/test_tokenization_common.py | head -230; git log --oneline -5 -- tests/test_tokenization_common.py; grep -rnE "def convert_ids_to_tokens|def convert_tokens_to_ids|def (mask|pad|bos|eos|cls|sep|unk)_token\b" src/transformers
~~~

**Result 3**

~~~
exit code 0, 0.9s
test_tokenization_common.py
tokenization
141:    def setUp(self) -> None:
165:    def tearDown(self):
168:    def get_input_output_texts(self, tokenizer):
172:    def get_clean_sequence(self, tokenizer, with_prefix_space=False, max_length=20, min_length=5) -> Tuple[str, list]:
197:    def get_tokenizers(self, fast=True, **kwargs) -> List[PreTrainedTokenizerBase]:
207:    def get_tokenizer(self, **kwargs) -> PreTrainedTokenizer:
210:    def get_rust_tokenizer(self, **kwargs) -> PreTrainedTokenizerFast:
213:    def tokenizer_integration_test_util(
285:    def assert_padded_input_match(self, input_r: list, input_p: list, max_length: int, pad_token_id: int):
291:        padded_tokens_r = list(takewhile(lambda i: i == pad_token_id, reversed(input_r)))
292:        padded_tokens_p = list(takewhile(lambda i: i == pad_token_id, reversed(input_p)))
295:    def assert_batch_padded_input_match(
300:        pad_token_id: int,
312:            self.assert_padded_input_match(i_r, i_p, max_length, pad_token_id)
318:    def convert_batch_encode_plus_format_to_encode_plus(batch_encode_plus_sequences):
327:    def test_tokenize_special_tokens(self):
354:    def test_sentencepiece_tokenize_and_convert_tokens_to_string(self):
377:    def test_subword_regularization_tokenizer(self) -> None:
391:    def test_pickle_subword_regularization_tokenizer(self) -> None:
409:    def test_save_sentencepiece_tokenizer(self) -> None:
436:    def test_model_input_names_signature(self):
448:    def test_rust_tokenizer_signature(self):
457:    def test_tokenizer_slow_store_full_signature(self):
468:    def test_tokenizer_fast_store_full_signature(self):
483:    def test_rust_and_python_full_tokenizers(self):
510:    def test_tokenizers_common_properties(self):
543:    def test_save_and_load_tokenizer(self):
633:    def test_pickle_tokenizer(self):
655:    def test_pickle_added_tokens(self):
661:    def test_added_tokens_do_lower_case(self):
728:    def test_add_tokens_tokenizer(self):
776:                self.assertEqual(tokens[0], tokenizer.eos_token_id)
777:                self.assertEqual(tokens[-2], tokenizer.pad_token_id)
779:    def test_add_special_tokens(self):
795:                special_token_id = tokenizer.encode(special_token, add_special_tokens=False)
796:                self.assertEqual(encoded, input_encoded + special_token_id)
801:    def test_internal_consistency(self):
820:    def test_encode_decode_with_spaces(self):
840:    def test_pretrained_model_lists(self):
858:    def test_mask_output(self):
873:    def test_token_type_ids(self):
886:    def test_sequence_ids(self):
909:    def test_number_of_added_tokens(self):
926:    def test_maximum_encoding_length_single_input(self):
950:                    [False, True, "longest"] if tokenizer.pad_token and tokenizer.pad_token_id >= 0 else [False]
1019:    def test_maximum_encoding_length_pair_input(self):
1067:                    [False, True, "longest"] if tokenizer.pad_token and tokenizer.pad_token_id >= 0 else [False]
1340:    def test_special_tokens_mask(self):
1357:    def test_special_tokens_mask_input_pairs(self):
1382:    def test_padding_side_in_kwargs(self):
1419:    def test_truncation_side_in_kwargs(self):
1460:    def test_right_and_left_padding(self):
1467:                # check correct behaviour if no pad_token_id exists and add it eventually
1470:                padding_idx = tokenizer.pad_token_id
1522:    def test_right_and_left_truncation(self):
1580:    def test_padding_to_max_length(self):
1588:                # check correct behaviour if no pad_token_id exists and add it eventually
1591:                padding_idx = tokenizer.pad_token_id
1615:    def test_padding_to_multiple_of(self):
1649:    def test_padding_with_attention_mask(self):
1668:    def test_encode_plus_with_padding(self):
1674:                # check correct behaviour if no pad_token_id exists and add it eventually
1678:                padding_idx = tokenizer.pad_token_id
1771:    def test_separate_tokenizers(self):
1784:    def test_get_vocab(self):
1799:    def test_conversion_reversible(self):
1810:    def test_call(self):
1841:    def test_batch_encode_plus_batch_sequence_length(self):
1862:                # check correct behaviour if no pad_token_id exists and add it eventually
1899:    def test_added_token_are_matched_longest_first(self):
1927:    def test_added_token_serializable(self):
1938:    def test_batch_encode_plus_padding(self):
1953:                # check correct behaviour if no pad_token_id exists and add it eventually
1980:                # check correct behaviour if no pad_token_id exists and add it eventually
1994:    def test_pretokenized_inputs(self):
2103:    def test_prepare_for_model(self):
2115:    def test_batch_encode_plus_overflowing_tokens(self):
2128:    def test_batch_encode_plus_tensors(self):
2142:                if tokenizer.pad_token_id is None:
2169:    def _check_no_pad_token_padding(self, tokenizer, sequences):
2170:        # if tokenizer does not have pad_token_id, an error should be thrown
2171:        if tokenizer.pad_token_id is None:
2178:            # add pad_token_id to pass subsequent tests
2181:    def check_subword_sampling(
2223:    def test_torch_encode_plus_sent_to_model(self):
2240:                if config.is_encoder_decoder or config.pad_token_id is None:
2275:    def test_tf_encode_plus_sent_to_model(self):
2289:                if config.is_encoder_decoder or config.pad_token_id is None:
2310:    def test_np_encode_plus_sent_to_model(self):
2324:                if config.is_encoder_decoder or config.pad_token_id is None:
2357:    def test_prepare_seq2seq_batch(self):
2402:    def test_is_fast(self):
2413:    def test_fast_only_inputs(self):
2424:    def test_alignement_methods(self):
2650:    def test_tokenization_python_rust_equals(self):
2691:    def test_num_special_tokens_to_add_equal(self):
2709:    def test_max_length_equal(self):
2723:    def test_special_tokens_map_equal(self):
2739:    def test_add_tokens(self):
2765:    def test_offsets_mapping(self):
2799:    def test_batch_encode_dynamic_overflowing(self):
2822:                if not tokenizer.pad_token or tokenizer.pad_token_id < 0:
2865:    def test_compare_pretokenized_inputs(self):
2947:    def test_create_token_type_ids(self):
2969:    def test_build_inputs_with_special_tokens(self):
3006:    def test_padding(self, max_length=50):
3016:                self.assertEqual(tokenizer_p.pad_token_id, tokenizer_r.pad_token_id)
3017:                pad_token_id = tokenizer_p.pad_token_id
3022:                self.assert_padded_input_match(input_r, input_p, max_length, pad_token_id)
3025:                self.assert_padded_input_match(input_r, input_p, max_length, pad_token_id)
3029:                self.assert_padded_input_match(input_r, input_p, len(input_r), pad_token_id)
3038:                self.assert_padded_input_match(input_r, input_p, max_length, pad_token_id)
3045:                self.assert_padded_input_match(input_r, input_p, max_length, pad_token_id)
3048:                self.assert_padded_input_match(input_r, input_p, len(input_r), pad_token_id)
3057:                self.assert_padded_input_match(input_r["input_ids"], input_p["input_ids"], max_length, pad_token_id)
3065:                self.assert_padded_input_match(input_r["input_ids"], input_p["input_ids"], max_length, pad_token_id)
3071:                    input_r["input_ids"], input_p["input_ids"], len(input_r["input_ids"]), pad_token_id
3083:                self.assert_padded_input_match(input_r["input_ids"], input_p["input_ids"], max_length, pad_token_id)
3091:                self.assert_padded_input_match(input_r["input_ids"], input_p["input_ids"], max_length, pad_token_id)
3096:                    input_r["input_ids"], input_p["input_ids"], len(input_r["input_ids"]), pad_token_id
3111:                self.assert_batch_padded_input_match(input_r, input_p, max_length, pad_token_id)
3123:                self.assert_batch_padded_input_match(input_r, input_p, max_length, pad_token_id)
3135:                self.assert_batch_padded_input_match(input_r, input_p, len(input_r["input_ids"][0]), pad_token_id)
3143:                self.assert_batch_padded_input_match(input_r, input_p, len(input_r["input_ids"][0]), pad_token_id)
3164:                self.assert_batch_padded_input_match(input_r, input_p, max_length, pad_token_id)
3180:                self.assert_batch_padded_input_match(input_r, input_p, len(input_r["input_ids"][0]), pad_token_id)
3190:                    input_r["input_ids"], input_p["input_ids"], len(input_r["input_ids"]), pad_token_id
3200:                self.assert_padded_input_match(input_r["input_ids"], input_p["input_ids"], max_length, pad_token_id)
3213:                self.assert_batch_padded_input_match(input_r, input_p, len(input_r["input_ids"][0]), pad_token_id)
3225:                self.assert_batch_padded_input_match(input_r, input_p, max_length, pad_token_id)
3230:                self.assert_batch_padded_input_match(input_r, input_p, max_length, pad_token_id)
3232:    def test_padding_different_model_input_name(self):
3241:                self.assertEqual(tokenizer_p.pad_token_id, tokenizer_r.pad_token_id)
3242:                pad_token_id = tokenizer_p.pad_token_id
3267:                    input_r, input_p, max_length, pad_token_id, model_main_input_name="inputs"
3270:    def test_save_pretrained(self):
3340:    def test_embeded_special_tokens(self):
3369:    def test_compare_add_special_tokens(self):
3408:    def test_compare_prepare_for_model(self):
3427:    def test_special_tokens_initialization(self):
3438:                special_token_id = tokenizer_r.encode("<special>", add_special_tokens=False)[0]
3440:                self.assertTrue(special_token_id in r_output)
3456:                    self.assertTrue(special_token_id in p_output)
3457:                    self.assertTrue(special_token_id in cr_output)
3459:    def test_special_tokens_initialization_with_non_empty_additional_special_tokens(self):
3517:    def test_training_new_tokenizer(self):
3552:    def test_training_new_tokenizer_with_special_tokens_change(self):
3566:            self.assertEqual(new_tokenizer.cls_token_id, cls_id)
3651:    def test_tokenizer_mismatch_warning(self):
3696:    def test_saving_tokenizer_trainer(self):
3716:    def test_convert_tokens_to_string_format(self):
3725:    def test_save_slow_from_fast_and_reload_fast(self):
3756:    def test_cached_files_are_used_when_internet_is_down(self):
3778:    def setUpClass(cls):
3782:    def tearDownClass(cls):
3798:    def test_push_to_hub(self):
3811:    def test_push_to_hub_in_organization(self):
3828:    def test_push_to_hub_dynamic_tokenizer(self):
3893:    def test_trie(self):
3901:    def test_trie_split(self):
3909:    def test_trie_single(self):
3915:    def test_trie_final(self):
3921:    def test_trie_subtokens(self):
3928:    def test_trie_suffix_tokens(self):
3935:    def test_trie_skip(self):
3942:    def test_cut_text_hardening(self):
be9474bd3 add a test checking the format of `convert_tokens_to_string`'s output (#16540)
c595b6e6a Make Transformers use cache files when hf.co is down (#16362)
45f56580a Allow custom code for Processors (#15649)
39b5d1a63 fix set truncation attribute in `__init__` of `PreTrainedTokenizerBase` (#15456)
44b21f117 Save code of registered custom models (#15379)
src/transformers/models/roberta/tokenization_roberta_fast.py:222:    def mask_token(self) -> str:
src/transformers/models/roberta/tokenization_roberta_fast.py:236:    def mask_token(self, value):
src/transformers/models/deberta_v2/tokenization_deberta_v2.py:338:    def convert_ids_to_tokens(self, ids):
src/transformers/models/deberta/tokenization_deberta_fast.py:130:    def mask_token(self) -> str:
src/transformers/models/deberta/tokenization_deberta_fast.py:144:    def mask_token(self, value):
src/transformers/models/mpnet/tokenization_mpnet_fast.py:158:    def mask_token(self) -> str:
src/transformers/models/mpnet/tokenization_mpnet_fast.py:172:    def mask_token(self, value):
src/transformers/models/bart/tokenization_bart_fast.py:224:    def mask_token(self) -> str:
src/transformers/models/bart/tokenization_bart_fast.py:238:    def mask_token(self, value):
src/transformers/tokenization_utils_base.py:951:    def bos_token(self) -> str:
src/transformers/tokenization_utils_base.py:961:    def eos_token(self) -> str:
src/transformers/tokenization_utils_base.py:971:    def unk_token(self) -> str:
src/transformers/tokenization_utils_base.py:981:    def sep_token(self) -> str:
src/transformers/tokenization_utils_base.py:992:    def pad_token(self) -> str:
src/transformers/tokenization_utils_base.py:1002:    def cls_token(self) -> str:
src/transformers/tokenization_utils_base.py:1013:    def mask_token(self) -> str:
src/transformers/tokenization_utils_base.py:1035:    def bos_token(self, value):
src/transformers/tokenization_utils_base.py:1039:    def eos_token(self, value):
src/transformers/tokenization_utils_base.py:1043:    def unk_token(self, value):
src/transformers/tokenization_utils_base.py:1047:    def sep_token(self, value):
src/transformers/tokenization_utils_base.py:1051:    def pad_token(self, value):
src/transformers/tokenization_utils_base.py:1055:    def cls_token(self, value):
src/transformers/tokenization_utils_base.py:1059:    def mask_token(self, value):
src/transformers/tokenization_utils_fast.py:233:    def convert_tokens_to_ids(self, tokens: Union[str, List[str]]) -> Union[int, List[int]]:
src/transformers/tokenization_utils_fast.py:291:    def convert_ids_to_tokens(
src/transformers/tokenization_utils.py:559:    def convert_tokens_to_ids(self, tokens: Union[str, List[str]]) -> Union[int, List[int]]:
src/transformers/tokenization_utils.py:873:    def convert_ids_to_tokens(self, ids: int, skip_special_tokens: bool = False) -> str:
src/transformers/tokenization_utils.py:877:    def convert_ids_to_tokens(self, ids: List[int], skip_special_tokens: bool = False) -> List[str]:
src/transformers/tokenization_utils.py:880:    def convert_ids_to_tokens(

~~~

**Assistant**

~~~
The base setters call the inverse conversion. Wav2Vec2 and its phoneme variant have the same kind of setters, so I'll check those, the Python-side id conversion, and tokenizers without a usual vocab.
~~~

#### 4. bash

~~~
cd /testbed; sed -n 1010,1185p src/transformers/tokenization_utils_base.py; sed -n 880,925p src/transformers/tokenization_utils.py
~~~

**Result 4**

~~~
exit code 0, 0.5s
        return str(self._cls_token)

    @property
    def mask_token(self) -> str:
        """
        `str`: Mask token, to use when training a model with masked-language modeling. Log an error if used while not
        having been set.
        """
        if self._mask_token is None and self.verbose:
            logger.error("Using mask_token, but it is not set yet.")
            return None
        return str(self._mask_token)

    @property
    def additional_special_tokens(self) -> List[str]:
        """
        `List[str]`: All the additional special tokens you may want to use. Log an error if used while not having been
        set.
        """
        if self._additional_special_tokens is None and self.verbose:
            logger.error("Using additional_special_tokens, but it is not set yet.")
            return None
        return [str(tok) for tok in self._additional_special_tokens]

    @bos_token.setter
    def bos_token(self, value):
        self._bos_token = value

    @eos_token.setter
    def eos_token(self, value):
        self._eos_token = value

    @unk_token.setter
    def unk_token(self, value):
        self._unk_token = value

    @sep_token.setter
    def sep_token(self, value):
        self._sep_token = value

    @pad_token.setter
    def pad_token(self, value):
        self._pad_token = value

    @cls_token.setter
    def cls_token(self, value):
        self._cls_token = value

    @mask_token.setter
    def mask_token(self, value):
        self._mask_token = value

    @additional_special_tokens.setter
    def additional_special_tokens(self, value):
        self._additional_special_tokens = value

    @property
    def bos_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the beginning of sentence token in the vocabulary. Returns `None` if the token has not
        been set.
        """
        if self._bos_token is None:
            return None
        return self.convert_tokens_to_ids(self.bos_token)

    @property
    def eos_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the end of sentence token in the vocabulary. Returns `None` if the token has not been
        set.
        """
        if self._eos_token is None:
            return None
        return self.convert_tokens_to_ids(self.eos_token)

    @property
    def unk_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the unknown token in the vocabulary. Returns `None` if the token has not been set.
        """
        if self._unk_token is None:
            return None
        return self.convert_tokens_to_ids(self.unk_token)

    @property
    def sep_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the separation token in the vocabulary, to separate context and query in an input
        sequence. Returns `None` if the token has not been set.
        """
        if self._sep_token is None:
            return None
        return self.convert_tokens_to_ids(self.sep_token)

    @property
    def pad_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the padding token in the vocabulary. Returns `None` if the token has not been set.
        """
        if self._pad_token is None:
            return None
        return self.convert_tokens_to_ids(self.pad_token)

    @property
    def pad_token_type_id(self) -> int:
        """
        `int`: Id of the padding token type in the vocabulary.
        """
        return self._pad_token_type_id

    @property
    def cls_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the classification token in the vocabulary, to extract a summary of an input sequence
        leveraging self-attention along the full depth of the model.

        Returns `None` if the token has not been set.
        """
        if self._cls_token is None:
            return None
        return self.convert_tokens_to_ids(self.cls_token)

    @property
    def mask_token_id(self) -> Optional[int]:
        """
        `Optional[int]`: Id of the mask token in the vocabulary, used when training a model with masked-language
        modeling. Returns `None` if the token has not been set.
        """
        if self._mask_token is None:
            return None
        return self.convert_tokens_to_ids(self.mask_token)

    @property
    def additional_special_tokens_ids(self) -> List[int]:
        """
        `List[int]`: Ids of all the additional special tokens in the vocabulary. Log an error if used while not having
        been set.
        """
        return self.convert_tokens_to_ids(self.additional_special_tokens)

    @bos_token_id.setter
    def bos_token_id(self, value):
        self._bos_token = self.convert_tokens_to_ids(value)

    @eos_token_id.setter
    def eos_token_id(self, value):
        self._eos_token = self.convert_tokens_to_ids(value)

    @unk_token_id.setter
    def unk_token_id(self, value):
        self._unk_token = self.convert_tokens_to_ids(value)

    @sep_token_id.setter
    def sep_token_id(self, value):
        self._sep_token = self.convert_tokens_to_ids(value)

    @pad_token_id.setter
    def pad_token_id(self, value):
        self._pad_token = self.convert_tokens_to_ids(value)

    @cls_token_id.setter
    def cls_token_id(self, value):
        self._cls_token = self.convert_tokens_to_ids(value)

    @mask_token_id.setter
    def mask_token_id(self, value):
        self._mask_token = self.convert_tokens_to_ids(value)

    @additional_special_tokens_ids.setter
    def additional_special_tokens_ids(self, values):
        self._additional_special_tokens = [self.convert_tokens_to_ids(value) for value in values]

    @property
    def special_tokens_map(self) -> Dict[str, Union[str, List[str]]]:
        """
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
            if ids in self.added_tokens_decoder:
                return self.added_tokens_decoder[ids]
            else:
                return self._convert_id_to_token(ids)
        tokens = []
        for index in ids:
            index = int(index)
            if skip_special_tokens and index in self.all_special_ids:
                continue
            if index in self.added_tokens_decoder:
                tokens.append(self.added_tokens_decoder[index])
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
        clean_up_tokenization_spaces: bool = True,
        spaces_between_special_tokens: bool = True,
        **kwargs
    ) -> str:

~~~

#### 5. bash

~~~
cd /testbed; sed -n 140,300p src/transformers/models/wav2vec2/tokenization_wav2vec2.py; echo =======; sed -n 690,850p src/transformers/models/wav2vec2/tokenization_wav2vec2.py
~~~

**Result 5**

~~~
exit code 0, 0.4s
        unk_token (`str`, *optional*, defaults to `"<unk>"`):
            The unknown token. A token that is not in the vocabulary cannot be converted to an ID and is set to be this
            token instead.
        pad_token (`str`, *optional*, defaults to `"<pad>"`):
            The token used for padding, for example when batching sequences of different lengths.
        word_delimiter_token (`str`, *optional*, defaults to `"|"`):
            The token used for defining the end of a word.
        do_lower_case (`bool`, *optional*, defaults to `False`):
            Whether or not to accept lowercase input and lowercase the output when decoding.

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
        **kwargs
    ):
        super().__init__(
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            pad_token=pad_token,
            do_lower_case=do_lower_case,
            word_delimiter_token=word_delimiter_token,
            replace_word_delimiter_char=replace_word_delimiter_char,
            **kwargs,
        )

        self._word_delimiter_token = word_delimiter_token

        self.do_lower_case = do_lower_case
        self.replace_word_delimiter_char = replace_word_delimiter_char

        with open(vocab_file, encoding="utf-8") as vocab_handle:
            self.encoder = json.load(vocab_handle)
        self.decoder = {v: k for k, v in self.encoder.items()}

        # make sure that tokens made of several
        # characters are not split at tokenization
        for token in self.encoder.keys():
            if len(token) > 1:
                self.unique_no_split_tokens.append(token)

        self._create_trie(self.unique_no_split_tokens)

    @property
    def word_delimiter_token(self) -> str:
        """
        `str`: Word delimiter token. Log an error if used while not having been set.
        """
        if self._word_delimiter_token is None and self.verbose:
            logger.error("Using word_delimiter_token, but it is not set yet.")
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
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        return dict(self.encoder, **self.added_tokens_encoder)

    def _tokenize(self, text, **kwargs):
        """
        Converts a string in a sequence of tokens (string), using the tokenizer.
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
            word_offsets = None
            if output_word_offsets:
                word_offsets = self._get_word_offsets(char_offsets, self.replace_word_delimiter_char)
 =======
        return_attention_mask (`bool`, *optional*, defaults to `False`):
            Whether or not [`~Wav2Vec2Tokenizer.__call__`] should return `attention_mask`.

            <Tip>

            Wav2Vec2 models that have set `config.feat_extract_norm == "group"`, such as
            [wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base-960h), have **not** been trained using
            `attention_mask`. For such models, `input_values` should simply be padded with 0 and no `attention_mask`
            should be passed.

            For Wav2Vec2 models that have set `config.feat_extract_norm == "layer"`, such as
            [wav2vec2-lv60](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self), `attention_mask` should be
            passed for batched inference.

            </Tip>

        **kwargs
            Additional keyword arguments passed along to [`PreTrainedTokenizer`]
    """

    vocab_files_names = VOCAB_FILES_NAMES
    pretrained_vocab_files_map = {
        "vocab_file": {
            "facebook/wav2vec2-base-960h": "https://huggingface.co/facebook/wav2vec2-base-960h/resolve/main/vocab.json"
        },
        "tokenizer_config_file": {
            "facebook/wav2vec2-base-960h": "https://huggingface.co/facebook/wav2vec2-base-960h/resolve/main/tokenizer.json",
        },
    }
    model_input_names = ["input_values", "attention_mask"]

    def __init__(
        self,
        vocab_file,
        bos_token="<s>",
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        word_delimiter_token="|",
        do_lower_case=False,
        do_normalize=False,
        return_attention_mask=False,
        **kwargs
    ):
        super().__init__(
            unk_token=unk_token,
            bos_token=bos_token,
            eos_token=eos_token,
            pad_token=pad_token,
            do_lower_case=do_lower_case,
            do_normalize=do_normalize,
            return_attention_mask=return_attention_mask,
            word_delimiter_token=word_delimiter_token,
            **kwargs,
        )

        warnings.warn(
            "The class `Wav2Vec2Tokenizer` is deprecated and will be removed in version 5 of Transformers. Please use `Wav2Vec2Processor` or `Wav2Vec2CTCTokenizer` instead.",
            FutureWarning,
        )

        self._word_delimiter_token = word_delimiter_token

        self.do_lower_case = do_lower_case
        self.return_attention_mask = return_attention_mask
        self.do_normalize = do_normalize

        with open(vocab_file, encoding="utf-8") as vocab_handle:
            self.encoder = json.load(vocab_handle)

        self.decoder = {v: k for k, v in self.encoder.items()}

    @property
    def word_delimiter_token(self) -> str:
        """
        `str`: Padding token. Log an error if used while not having been set.
        """
        if self._word_delimiter_token is None and self.verbose:
            logger.error("Using word_delimiter_token, but it is not set yet.")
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

    @add_end_docstrings(WAV2VEC2_KWARGS_DOCSTRING)
    def __call__(
        self,
        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        pad_to_multiple_of: Optional[int] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        verbose: bool = True,
        **kwargs
    ) -> BatchEncoding:
        """
        Main method to tokenize and prepare for the model one or several sequence(s) or one or several pair(s) of
        sequences.

        Args:
            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrayr or a list of list of float values.
        """

        is_batched = bool(
            isinstance(raw_speech, (list, tuple))
            and (isinstance(raw_speech[0], np.ndarray) or isinstance(raw_speech[0], (tuple, list)))
        )

        # make sure input is in list format
        if is_batched and not isinstance(raw_speech[0], np.ndarray):
            raw_speech = [np.asarray(speech) for speech in raw_speech]
        elif not is_batched and not isinstance(raw_speech, np.ndarray):
            raw_speech = np.asarray(raw_speech)

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # zero-mean and unit-variance normalization
        if self.do_normalize:
            raw_speech = [(x - np.mean(x)) / np.sqrt(np.var(x) + 1e-5) for x in raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchEncoding({"input_values": raw_speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=self.return_attention_mask,
            return_tensors=return_tensors,
            verbose=verbose,
        )

        return padded_inputs

    @property
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        return dict(self.encoder, **self.added_tokens_encoder)

~~~

#### 6. bash

~~~
cd /testbed; sed -n 95,175p src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py; echo ====; sed -n 245,345p src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py; grep -rnE "(word|phone)_delimiter_token" src --include=*.py | grep -v "models/wav2vec2"
~~~

**Result 6**

~~~
exit code 0, 1.3s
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
        do_phonemize (`bool`, *optional*, defaults to `True`):
            Whether the tokenizer should phonetize the input or not. Only if a sequence of phonemes is passed to the
            tokenizer, `do_phonemize` should be set to `False`.
        phonemizer_lang (`str`, *optional*, defaults to `"en-us"`):
            The language of the phoneme set to which the tokenizer should phonetize the input text to.
        phonemizer_backend (`str`, *optional*. defaults to `"espeak"`):
            The backend phonetization library that shall be used by the phonemizer library. Defaults to `espeak-ng`.
            See the [phonemizer package](https://github.com/bootphon/phonemizer#readme). for more information.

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
        phone_delimiter_token=" ",
        word_delimiter_token=None,
        do_phonemize=True,
        phonemizer_lang="en-us",
        phonemizer_backend="espeak",
        **kwargs
    ):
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

        self._word_delimiter_token = word_delimiter_token
        self._phone_delimiter_token = phone_delimiter_token
        self.do_phonemize = do_phonemize
        self.phonemizer_lang = phonemizer_lang
        self.phonemizer_backend = phonemizer_backend

        with open(vocab_file, encoding="utf-8") as vocab_handle:
            self.encoder = json.load(vocab_handle)
        self.decoder = {v: k for k, v in self.encoder.items()}

    @property
    def vocab_size(self) -> int:
        return len(self.decoder)

    def get_vocab(self) -> Dict:
        return dict(self.encoder, **self.added_tokens_encoder)

    def prepare_for_tokenization(
        self,
        text: str,
        is_split_into_words: bool = False,
====
        separator = Separator(phone=self.phone_delimiter_token, word=word_delimiter, syllable="")
        phonemes = phonemize(
            text,
            language=phonemizer_lang,
            backend=self.phonemizer_backend,
            separator=separator,
            language_switch="remove-flags",
        )
        phonemes = phonemes.strip()

        return phonemes

    @property
    def word_delimiter_token(self) -> str:
        """
        `str`: Word delimiter token. Log an error if used while not having been set.
        """
        if self._word_delimiter_token is None and self.verbose:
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
        if self._phone_delimiter_token is None and self.verbose:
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

src/transformers/models/sew/convert_sew_original_pytorch_checkpoint_to_pytorch.py:272:                word_delimiter_token="|",
src/transformers/models/unispeech/convert_unispeech_original_pytorch_checkpoint_to_pytorch.py:225:                word_delimiter_token="|",
src/transformers/models/sew_d/convert_sew_d_original_pytorch_checkpoint_to_pytorch.py:284:                word_delimiter_token="|",
src/transformers/models/hubert/convert_hubert_original_pytorch_checkpoint_to_pytorch.py:200:                word_delimiter_token="|",

~~~

#### 7. bash

~~~
cd /testbed; sed -n 508,545p tests/test_tokenization_common.py; grep -rnE "def test_(tokenizers_common|pretrained_model_lists|get_vocab|conversion_reversible)" tests; ls tests/wav2vec2* tests/canine; grep -n "    def test\|^class" tests/wav2vec2/test_tokenization_wav2vec2.py tests/wav2vec2_phoneme/*token*.py tests/canine/*token*.py tests/gpt2/*tokenization*; grep -n "_convert_id_to_token\b" -A22 src/transformers/models/{canine,byt5,perceiver,tapas,luke,mluke,wav2vec2,wav2vec2_phoneme}/tokenization_*.py
~~~

**Result 7**

~~~
exit code 0, 0.7s
        self.assertListEqual(ids, rust_ids)

    def test_tokenizers_common_properties(self):
        tokenizers = self.get_tokenizers()
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                attributes_list = [
                    "bos_token",
                    "eos_token",
                    "unk_token",
                    "sep_token",
                    "pad_token",
                    "cls_token",
                    "mask_token",
                ]
                for attr in attributes_list:
                    self.assertTrue(hasattr(tokenizer, attr))
                    self.assertTrue(hasattr(tokenizer, attr + "_id"))

                self.assertTrue(hasattr(tokenizer, "additional_special_tokens"))
                self.assertTrue(hasattr(tokenizer, "additional_special_tokens_ids"))

                attributes_list = [
                    "model_max_length",
                    "init_inputs",
                    "init_kwargs",
                ]
                if not isinstance(tokenizer, PreTrainedTokenizerFast):
                    attributes_list += [
                        "added_tokens_encoder",
                        "added_tokens_decoder",
                    ]
                for attr in attributes_list:
                    self.assertTrue(hasattr(tokenizer, attr))

    def test_save_and_load_tokenizer(self):
        # safety check on max_len default value so we are sure the test works
        tokenizers = self.get_tokenizers()
tests/test_tokenization_common.py:510:    def test_tokenizers_common_properties(self):
tests/test_tokenization_common.py:840:    def test_pretrained_model_lists(self):
tests/test_tokenization_common.py:1784:    def test_get_vocab(self):
tests/test_tokenization_common.py:1799:    def test_conversion_reversible(self):
tests/byt5/test_tokenization_byt5.py:310:    def test_pretrained_model_lists(self):
tests/byt5/test_tokenization_byt5.py:314:    def test_get_vocab(self):
tests/byt5/test_tokenization_byt5.py:322:    def test_conversion_reversible(self):
tests/t5/test_tokenization_t5.py:61:    def test_get_vocab(self):
tests/reformer/test_tokenization_reformer.py:53:    def test_get_vocab(self):
tests/barthez/test_tokenization_barthez.py:50:    def test_get_vocab(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:246:    def test_get_vocab(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:693:    def test_pretrained_model_lists(self):
tests/speech_to_text/test_tokenization_speech_to_text.py:72:    def test_get_vocab(self):
tests/tokenization/test_tokenization_fast.py:54:    def test_pretrained_model_lists(self):
tests/marian/test_tokenization_marian.py:86:    def test_get_vocab(self):
tests/bert_generation/test_tokenization_bert_generation.py:53:    def test_get_vocab(self):
tests/fnet/test_tokenization_fnet.py:60:    def test_get_vocab(self):
tests/albert/test_tokenization_albert.py:59:    def test_get_vocab(self):
tests/tapas/test_tokenization_tapas.py:1233:    def test_pretrained_model_lists(self):
tests/xlm_roberta/test_tokenization_xlm_roberta.py:57:    def test_get_vocab(self):
tests/deberta_v2/test_tokenization_deberta_v2.py:59:    def test_get_vocab(self):
tests/mbart50/test_tokenization_mbart50.py:59:    def test_get_vocab(self):
tests/big_bird/test_tokenization_big_bird.py:55:    def test_get_vocab(self):
tests/xlm_prophetnet/test_tokenization_xlm_prophetnet.py:52:    def test_get_vocab(self):
tests/xglm/test_tokenization_xglm.py:56:    def test_get_vocab(self):
tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py:339:    def test_pretrained_model_lists(self):
tests/camembert/test_tokenization_camembert.py:57:    def test_get_vocab(self):
tests/speech_to_text_2/test_tokenization_speech_to_text_2.py:50:    def test_get_vocab(self):
tests/canine/test_tokenization_canine.py:292:    def test_pretrained_model_lists(self):
tests/canine/test_tokenization_canine.py:296:    def test_get_vocab(self):
tests/canine/test_tokenization_canine.py:304:    def test_conversion_reversible(self):
tests/perceiver/test_tokenization_perceiver.py:275:    def test_pretrained_model_lists(self):
tests/perceiver/test_tokenization_perceiver.py:279:    def test_get_vocab(self):
tests/perceiver/test_tokenization_perceiver.py:287:    def test_conversion_reversible(self):
tests/pegasus/test_tokenization_pegasus.py:61:    def test_get_vocab(self):
tests/m2m_100/test_tokenization_m2m_100.py:81:    def test_get_vocab(self):
tests/m2m_100/test_tokenization_m2m_100.py:93:    def test_pretrained_model_lists(self):
tests/xlnet/test_tokenization_xlnet.py:54:    def test_get_vocab(self):
tests/canine:
__init__.py
test_modeling_canine.py
test_tokenization_canine.py

tests/wav2vec2:
__init__.py
test_feature_extraction_wav2vec2.py
test_modeling_flax_wav2vec2.py
test_modeling_tf_wav2vec2.py
test_modeling_wav2vec2.py
test_processor_wav2vec2.py
test_tokenization_wav2vec2.py

tests/wav2vec2_phoneme:
__init__.py
test_tokenization_wav2vec2_phoneme.py

tests/wav2vec2_with_lm:
__init__.py
test_processor_wav2vec2_with_lm.py
tests/wav2vec2/test_tokenization_wav2vec2.py:55:class Wav2Vec2TokenizerTest(unittest.TestCase):
tests/wav2vec2/test_tokenization_wav2vec2.py:75:    def test_tokenizer_decode(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:88:    def test_tokenizer_decode_special(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:119:    def test_tokenizer_decode_added_tokens(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:149:    def test_call(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:167:    def test_padding(self, max_length=50):
tests/wav2vec2/test_tokenization_wav2vec2.py:226:    def test_save_pretrained(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:246:    def test_get_vocab(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:259:    def test_save_and_load_tokenizer(self):
tests/wav2vec2/test_tokenization_wav2vec2.py:304:    def test_tokenizer_slow_store_full_signature(self):
tests/wav2
...[14856 characters omitted]...
ormers/models/tapas/tokenization_tapas.py-398-        if os.path.isdir(save_directory):
src/transformers/models/tapas/tokenization_tapas.py-399-            vocab_file = os.path.join(
src/transformers/models/tapas/tokenization_tapas.py-400-                save_directory, (filename_prefix + "-" if filename_prefix else "") + VOCAB_FILES_NAMES["vocab_file"]
src/transformers/models/tapas/tokenization_tapas.py-401-            )
src/transformers/models/tapas/tokenization_tapas.py-402-        else:
src/transformers/models/tapas/tokenization_tapas.py-403-            vocab_file = (filename_prefix + "-" if filename_prefix else "") + save_directory
src/transformers/models/tapas/tokenization_tapas.py-404-        with open(vocab_file, "w", encoding="utf-8") as writer:
src/transformers/models/tapas/tokenization_tapas.py-405-            for token, token_index in sorted(self.vocab.items(), key=lambda kv: kv[1]):
src/transformers/models/tapas/tokenization_tapas.py-406-                if index != token_index:
src/transformers/models/tapas/tokenization_tapas.py-407-                    logger.warning(
src/transformers/models/tapas/tokenization_tapas.py-408-                        f"Saving vocabulary to {vocab_file}: vocabulary indices are not consecutive."
src/transformers/models/tapas/tokenization_tapas.py-409-                        " Please check that the vocabulary is not corrupted!"
--
src/transformers/models/mluke/tokenization_mluke.py:1620:    def _convert_id_to_token(self, index):
src/transformers/models/mluke/tokenization_mluke.py-1621-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/models/mluke/tokenization_mluke.py-1622-        if index in self.fairseq_ids_to_tokens:
src/transformers/models/mluke/tokenization_mluke.py-1623-            return self.fairseq_ids_to_tokens[index]
src/transformers/models/mluke/tokenization_mluke.py-1624-        return self.sp_model.IdToPiece(index - self.fairseq_offset)
src/transformers/models/mluke/tokenization_mluke.py-1625-
src/transformers/models/mluke/tokenization_mluke.py-1626-    def convert_tokens_to_string(self, tokens):
src/transformers/models/mluke/tokenization_mluke.py-1627-        """Converts a sequence of tokens (strings for sub-words) in a single string."""
src/transformers/models/mluke/tokenization_mluke.py-1628-        out_string = "".join(tokens).replace(SPIECE_UNDERLINE, " ").strip()
src/transformers/models/mluke/tokenization_mluke.py-1629-        return out_string
--
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:247:    def _convert_id_to_token(self, index: int) -> str:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-248-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-249-        result = self.decoder.get(index, self.unk_token)
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-250-        return result
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-251-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-252-    def convert_tokens_to_string(
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-253-        self,
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-254-        tokens: List[str],
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-255-        group_tokens: bool = True,
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-256-        spaces_between_special_tokens: bool = False,
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-257-        output_char_offsets: bool = False,
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-258-        output_word_offsets: bool = False,
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-259-    ) -> Dict[str, Union[str, float]]:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-260-        """
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-261-        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-262-        """
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-263-        if len(tokens) == 0:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-264-            return {"text": "", "char_offsets": [], "word_offsets": []}
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-265-        # group same tokens into non-repeating tokens in CTC style decoding
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-266-        if group_tokens:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-267-            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-268-        else:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-269-            chars = tokens
--
src/transformers/models/wav2vec2/tokenization_wav2vec2.py:856:    def _convert_id_to_token(self, index: int) -> str:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-857-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-858-        result = self.decoder.get(index, self.unk_token)
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-859-        return result
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-860-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-861-    def convert_tokens_to_string(self, tokens: List[str]) -> str:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-862-        """
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-863-        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-864-        """
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-865-        # group same tokens into non-repeating tokens in CTC style decoding
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-866-        grouped_tokens = [token_group[0] for token_group in groupby(tokens)]
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-867-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-868-        # filter self.pad_token which is used as CTC-blank token
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-869-        filtered_tokens = list(filter(lambda token: token != self.pad_token, grouped_tokens))
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-870-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-871-        # replace delimiter token
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-872-        string = "".join([" " if token == self.word_delimiter_token else token for token in filtered_tokens]).strip()
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-873-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-874-        if self.do_lower_case:
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-875-            string = string.lower()
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-876-
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-877-        return string
src/transformers/models/wav2vec2/tokenization_wav2vec2.py-878-
--
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py:316:    def _convert_id_to_token(self, index: int) -> str:
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-317-        """Converts an index (integer) in a token (str) using the vocab."""
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-318-        result = self.decoder.get(index, self.unk_token)
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-319-        return result
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-320-
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-321-    def convert_tokens_to_string(
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-322-        self,
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-323-        tokens: List[str],
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-324-        group_tokens: bool = True,
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-325-        spaces_between_special_tokens: bool = False,
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-326-        filter_word_delimiter_token: bool = True,
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-327-        output_char_offsets: bool = False,
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-328-    ) -> str:
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-329-        """
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-330-        Converts a connectionist-temporal-classification (CTC) output tokens into a single string.
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-331-        """
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-332-        # group same tokens into non-repeating tokens in CTC style decoding
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-333-        if group_tokens:
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-334-            chars, char_repetitions = zip(*((token, len(list(group_iter))) for token, group_iter in groupby(tokens)))
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-335-        else:
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-336-            chars = tokens
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-337-            char_repetitions = len(tokens) * [1]
src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py-338-

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_common.py",
 "old": "                for attr in attributes_list:\n                    self.assertTrue(hasattr(tokenizer, attr))\n\n    def test_save_and_load_tokenizer(self):",
 "new": "                for attr in attributes_list:\n                    self.assertTrue(hasattr(tokenizer, attr))\n\n    def test_tokenizers_common_ids_setters(self):\n        tokenizers = self.get_tokenizers()\n        for tokenizer in tokenizers:\n            with self.subTest(f\"{tokenizer.__class__.__name__}\"):\n                attributes_list = [\n                    \"bos_token\",\n                    \"eos_token\",\n                    \"unk_token\",\n                    \"sep_token\",\n                    \"pad_token\",\n                    \"cls_token\",\n                    \"mask_token\",\n                ]\n\n                vocab = tokenizer.get_vocab()\n                token_id_to_test_setters = next(iter(vocab.values()))\n                token_to_test_setters = tokenizer.convert_ids_to_tokens(\n                    token_id_to_test_setters, skip_special_tokens=False\n                )\n\n                for attr in attributes_list:\n                    setattr(tokenizer, attr + \"_id\", None)\n                    self.assertEqual(getattr(tokenizer, attr), None)\n                    self.assertEqual(getattr(tokenizer, attr + \"_id\"), None)\n\n                    setattr(tokenizer, attr + \"_id\", token_id_to_test_setters)\n                    self.assertEqual(getattr(tokenizer, attr), token_to_test_setters)\n                    self.assertEqual(getattr(tokenizer, attr + \"_id\"), token_id_to_test_setters)\n\n                setattr(tokenizer, \"additional_special_tokens_ids\", None)\n                self.assertIsNone(getattr(tokenizer, \"additional_special_tokens\"))\n                self.assertIsNone(getattr(tokenizer, \"additional_special_tokens_ids\"))\n\n                setattr(tokenizer, \"additional_special_tokens_ids\", [])\n                self.assertListEqual(getattr(tokenizer, \"additional_special_tokens\"), [])\n                self.assertListEqual(getattr(tokenizer, \"additional_special_tokens_ids\"), [])\n\n                setattr(tokenizer, \"additional_special_tokens_ids\", [token_id_to_test_setters])\n                self.assertListEqual(getattr(tokenizer, \"additional_special_tokens\"), [token_to_test_setters])\n                self.assertListEqual(getattr(tokenizer, \"additional_special_tokens_ids\"), [token_id_to_test_setters])\n\n    def test_save_and_load_tokenizer(self):"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/test_tokenization_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; sed -n 25,130p tests/gpt2/test_tokenization_gpt2.py; echo; tail -30 tests/gpt2/test_tokenization_gpt2.py; echo ======; sed -n 55,75p tests/wav2vec2/test_tokenization_wav2vec2.py; sed -n 355,420p tests/wav2vec2/test_tokenization_wav2vec2.py; tail -25 tests/wav2vec2/test_tokenization_wav2vec2.py; echo =====; sed -n 25,95p tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py; tail -20 tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py
~~~

**Result 9**

~~~
exit code 0, 0.6s
from ..test_tokenization_common import TokenizerTesterMixin


@require_tokenizers
class GPT2TokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = GPT2Tokenizer
    rust_tokenizer_class = GPT2TokenizerFast
    test_rust_tokenizer = True
    from_pretrained_kwargs = {"add_prefix_space": True}
    test_seq2seq = False

    def setUp(self):
        super().setUp()

        # Adapted from Sennrich et al. 2015 and https://github.com/rsennrich/subword-nmt
        vocab = [
            "l",
            "o",
            "w",
            "e",
            "r",
            "s",
            "t",
            "i",
            "d",
            "n",
            "\u0120",
            "\u0120l",
            "\u0120n",
            "\u0120lo",
            "\u0120low",
            "er",
            "\u0120lowest",
            "\u0120newer",
            "\u0120wider",
            "<unk>",
            "<|endoftext|>",
        ]
        vocab_tokens = dict(zip(vocab, range(len(vocab))))
        merges = ["#version: 0.2", "\u0120 l", "\u0120l o", "\u0120lo w", "e r", ""]
        self.special_tokens_map = {"unk_token": "<unk>"}

        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        self.merges_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["merges_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")
        with open(self.merges_file, "w", encoding="utf-8") as fp:
            fp.write("\n".join(merges))

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return GPT2Tokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def get_rust_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return GPT2TokenizerFast.from_pretrained(self.tmpdirname, **kwargs)

    def get_input_output_texts(self, tokenizer):
        input_text = "lower newer"
        output_text = "lower newer"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = GPT2Tokenizer(self.vocab_file, self.merges_file, **self.special_tokens_map)
        text = "lower newer"
        bpe_tokens = ["\u0120low", "er", "\u0120", "n", "e", "w", "er"]
        tokens = tokenizer.tokenize(text, add_prefix_space=True)
        self.assertListEqual(tokens, bpe_tokens)

        input_tokens = tokens + [tokenizer.unk_token]
        input_bpe_tokens = [14, 15, 10, 9, 3, 2, 15, 19]
        self.assertListEqual(tokenizer.convert_tokens_to_ids(input_tokens), input_bpe_tokens)

    def test_rust_and_python_full_tokenizers(self):
        if not self.test_rust_tokenizer:
            return

        tokenizer = self.get_tokenizer()
        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)

        sequence = "lower newer"

        # Testing tokenization
        tokens = tokenizer.tokenize(sequence, add_prefix_space=True)
        rust_tokens = rust_tokenizer.tokenize(sequence)
        self.assertListEqual(tokens, rust_tokens)

        # Testing conversion to ids without special tokens
        ids = tokenizer.encode(sequence, add_special_tokens=False, add_prefix_space=True)
        rust_ids = rust_tokenizer.encode(sequence, add_special_tokens=False)
        self.assertListEqual(ids, rust_ids)

        # Testing conversion to ids with special tokens
        rust_tokenizer = self.get_rust_tokenizer(add_prefix_space=True)
        ids = tokenizer.encode(sequence, add_prefix_space=True)
        rust_ids = rust_tokenizer.encode(sequence)
        self.assertListEqual(ids, rust_ids)

        # Testing the unknown token
        input_tokens = tokens + [rust_tokenizer.unk_token]
        input_bpe_tokens = [14, 15, 10, 9, 3, 2, 15, 19]
        self.assertListEqual(rust_tokenizer.convert_tokens_to_ids(input_tokens), input_bpe_tokens)

    def test_pretokenized_inputs(self, *args, **kwargs):
        # It's very difficult to mix/test pretokenization with byte-level

                # Simple input
                self.assertRaises(ValueError, tokenizer_r.encode_plus, s, max_length=max_length, padding="max_length")

                # Simple input
                self.assertRaises(
                    ValueError,
                    tokenizer_r.batch_encode_plus,
                    s2,
                    max_length=max_length,
                    padding="max_length",
                )

                # Pair input
                self.assertRaises(ValueError, tokenizer_r.encode, p, max_length=max_length, padding="max_length")

                # Pair input
                self.assertRaises(ValueError, tokenizer_r.encode_plus, p, max_length=max_length, padding="max_length")

                # Pair input
                self.assertRaises(
                    ValueError,
                    tokenizer_r.batch_encode_plus,
                    p2,
                    max_length=max_length,
                    padding="max_length",
                )

    # tokenizer has no padding token
    def test_padding_different_model_input_name(self):
        pass
======
class Wav2Vec2TokenizerTest(unittest.TestCase):
    tokenizer_class = Wav2Vec2Tokenizer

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
                self.assertGreater(tokens[0], tokenizer.vocab_size - 1)
                self.assertGreater(tokens[0], tokens[1])
                self.assertGreater(tokens[-3], tokenizer.vocab_size - 1)
                self.assertGreater(tokens[-3], tokens[-4])
                self.assertEqual(tokens[0], tokenizer.eos_token_id)
                self.assertEqual(tokens[-3], tokenizer.pad_token_id)

    @unittest.skip("The tokenizer shouldn't be used to encode input IDs (except for labels), only to decode.")
    def test_tf_encode_plus_sent_to_model(self):
        pass

    @unittest.skip("The tokenizer shouldn't be used to encode input IDs (except for labels), only to decode.")
    def test_torch_encode_plus_sent_to_model(self):
        pass

    def test_convert_tokens_to_string_format(self):
        # The default common tokenizer tests assumes that the output of `convert_tokens_to_string` is a string which
        # is not the case for Wav2vec2.
        tokenizers = self.get_tokenizers(fast=True, do_lower_case=True)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                tokens = ["T", "H", "I", "S", "|", "I", "S", "|", "A", "|", "T", "E", "X", "T"]
                output = tokenizer.convert_tokens_to_string(tokens)

                self.assertIsInstance(output["text"], str)
=====

from ..test_tokenization_common import TokenizerTesterMixin


@require_phonemizer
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

        # check adding a single token
        tokenizer.add_tokens("xxx")
        token_ids = tokenizer("m xxx ɪ", do_phonemize=False).input_ids
        self.assertEqual(token_ids, [13, 392, 17])  # xxx should be last token
                self.assertEqual(tokens[-3], tokenizer.pad_token_id)

    @unittest.skip("The tokenizer shouldn't be used to encode input IDs (except for labels), only to decode.")
    def test_tf_encode_plus_sent_to_model(self):
        pass

    @unittest.skip("The tokenizer shouldn't be used to encode input IDs (except for labels), only to decode.")
    def test_torch_encode_plus_sent_to_model(self):
        pass

    def test_convert_tokens_to_string_format(self):
        # The default common tokenizer tests assumes that the output of `convert_tokens_to_string` is a string which
        # is not the case for Wav2Vec2PhonemeCTCTokenizer.
        tokenizers = self.get_tokenizers(fast=True, do_lower_case=True)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                tokens = ["ð", "ɪ", "s", "ɪ", "z", "ɐ", "t", "ɛ", "k", "s", "t"]
                output = tokenizer.convert_tokens_to_string(tokens)

                self.assertIsInstance(output["text"], str)

~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/gpt2/test_tokenization_gpt2.py",
 "old": "    def test_rust_and_python_full_tokenizers(self):",
 "new": "    def test_set_pad_token_id_to_eos_token_id(self):\n        for tokenizer in [self.get_tokenizer(), self.get_rust_tokenizer()]:\n            with self.subTest(f\"{tokenizer.__class__.__name__}\"):\n                tokenizer.pad_token_id = tokenizer.eos_token_id\n                self.assertEqual(tokenizer.pad_token, \"<|endoftext|>\")\n                self.assertEqual(tokenizer.pad_token_id, 20)\n                self.assertEqual(tokenizer.special_tokens_map[\"pad_token\"], \"<|endoftext|>\")\n\n                batch = tokenizer([\"lower newer\", \"lower\"], padding=True)\n                self.assertEqual(len(batch[\"input_ids\"][0]), len(batch[\"input_ids\"][1]))\n                self.assertEqual(batch[\"input_ids\"][1][-1], 20)\n\n                # tokens added on top of the vocabulary\n                tokenizer.add_tokens([\"<new>\"])\n                tokenizer.mask_token_id = 21\n                self.assertEqual(tokenizer.mask_token, \"<new>\")\n                self.assertEqual(tokenizer.mask_token_id, 21)\n\n    def test_rust_and_python_full_tokenizers(self):"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/gpt2/test_tokenization_gpt2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "        return Wav2Vec2Tokenizer.from_pretrained(self.tmpdirname, **kwargs)\n",
 "new": "        return Wav2Vec2Tokenizer.from_pretrained(self.tmpdirname, **kwargs)\n\n    def test_word_delimiter_token_id_setter(self):\n        tokenizer = self.get_tokenizer()\n        tokenizer.word_delimiter_token_id = None\n        self.assertIsNone(tokenizer.word_delimiter_token)\n        self.assertIsNone(tokenizer.word_delimiter_token_id)\n        tokenizer.word_delimiter_token_id = 5\n        self.assertEqual(tokenizer.word_delimiter_token, \"E\")\n        self.assertEqual(tokenizer.word_delimiter_token_id, 5)\n"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/wav2vec2/test_tokenization_wav2vec2.py",
 "old": "        return Wav2Vec2CTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)\n",
 "new": "        return Wav2Vec2CTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)\n\n    def test_word_delimiter_token_id_setter(self):\n        tokenizer = self.get_tokenizer()\n        tokenizer.word_delimiter_token_id = None\n        self.assertIsNone(tokenizer.word_delimiter_token)\n        self.assertIsNone(tokenizer.word_delimiter_token_id)\n        tokenizer.word_delimiter_token_id = 5\n        self.assertEqual(tokenizer.word_delimiter_token, \"E\")\n        self.assertEqual(tokenizer.word_delimiter_token_id, 5)\n"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/wav2vec2/test_tokenization_wav2vec2.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py",
 "old": "        return Wav2Vec2PhonemeCTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)\n",
 "new": "        return Wav2Vec2PhonemeCTCTokenizer.from_pretrained(self.tmpdirname, **kwargs)\n\n    def test_delimiter_token_ids_setters(self):\n        tokenizer = self.get_tokenizer()\n        for attr in [\"word_delimiter_token\", \"phone_delimiter_token\"]:\n            setattr(tokenizer, attr + \"_id\", None)\n            self.assertIsNone(getattr(tokenizer, attr))\n            self.assertIsNone(getattr(tokenizer, attr + \"_id\"))\n            setattr(tokenizer, attr + \"_id\", 4)\n            self.assertEqual(getattr(tokenizer, attr), \"n\")\n            self.assertEqual(getattr(tokenizer, attr + \"_id\"), 4)\n"
}
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -c 'import transformers; print(transformers.__file__)'; python -m pytest -q -n 8 tests -k \"ids_setters or pad_token_id_to_eos or delimiter_token_id\" $(true) 2>&1 | tail -80",
 "timeout_s": 1500
}
~~~

**Result 13**

~~~
Edited /testbed/tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
exit code 0, 1007.3s
/testbed/src/transformers/__init__.py
ERROR tests/t5/test_modeling_flax_t5.py - AttributeError: module 'jax.numpy' ...
ERROR tests/t5/test_modeling_flax_t5.py - AttributeError: module 'jax.numpy' ...
ERROR tests/t5/test_modeling_flax_t5.py - AttributeError: module 'jax.numpy' ...
ERROR tests/t5/test_modeling_flax_t5.py - AttributeError: module 'jax.numpy' ...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/utils/test_file_utils.py - RuntimeError: Failed to import transfo...
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vilt/test_feature_extraction_vilt.py::ViltFeatureExtractionTester
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vision_encoder_decoder/test_modeling_flax_vision_encoder_decoder.py
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/vit/test_feature_extraction_vit.py::ViTFeatureExtractionTester - ...
ERROR tests/vit/test_modeling_flax_vit.py::FlaxViTModelTester - AttributeErro...
ERROR tests/wav2vec2/test_feature_extraction_wav2vec2.py::Wav2Vec2FeatureExtractionTester
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
ERROR tests/xglm/test_modeling_flax_xglm.py - AttributeError: module 'jax.num...
66 failed, 5 skipped, 233 warnings, 345 errors in 956.96s (0:15:56)
2026-12-23 07:43:12.311963: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:43:15.770798: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.

~~~

**Assistant**

~~~
The new tests fail on all tokenizers. The collection errors come from unrelated flax and vision modules, so I'll run only the tokenization files from here. Next, the source fix.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._bos_token = self.convert_tokens_to_ids(value)",
 "new": "        self._bos_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._eos_token = self.convert_tokens_to_ids(value)",
 "new": "        self._eos_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._unk_token = self.convert_tokens_to_ids(value)",
 "new": "        self._unk_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._sep_token = self.convert_tokens_to_ids(value)",
 "new": "        self._sep_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._pad_token = self.convert_tokens_to_ids(value)",
 "new": "        self._pad_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._cls_token = self.convert_tokens_to_ids(value)",
 "new": "        self._cls_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._mask_token = self.convert_tokens_to_ids(value)",
 "new": "        self._mask_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/tokenization_utils_base.py",
 "old": "        self._additional_special_tokens = [self.convert_tokens_to_ids(value) for value in values]",
 "new": "        self._additional_special_tokens = (\n            [self.convert_ids_to_tokens(value) for value in values] if values is not None else None\n        )"
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/tokenization_utils_base.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py",
 "old": "        self._word_delimiter_token = self.convert_tokens_to_ids(value)",
 "new": "        self._word_delimiter_token = self.convert_ids_to_tokens(value) if value is not None else None",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py (2 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py",
 "old": "        self._word_delimiter_token = self.convert_tokens_to_ids(value)",
 "new": "        self._word_delimiter_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py",
 "old": "        self._phone_delimiter_token = self.convert_tokens_to_ids(value)",
 "new": "        self._phone_delimiter_token = self.convert_ids_to_tokens(value) if value is not None else None"
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py (1 replacement(s)).
~~~

#### 26. bash

~~~
{
 "command": "cd /testbed; grep -rnE \"= self\\.convert_tokens_to_ids\\(value\" src; F=$(find tests -name \"test_tokenization_*.py\"); python -m pytest -q -n 8 $F -rs -k \"ids_setters or pad_token_id_to_eos or delimiter_token_id\" 2>&1 | grep -vi tensorflow | tail -60; python -c \"import phonemizer\"",
 "timeout_s": 1500
}
~~~

**Result 26**

~~~
exit code 0, 288.3s
        serialized_pb=None,
        dependencies=None,
        public_dependencies=None,
        syntax=None,
        edition=None,
        pool=None,
        create_key=None,
    ):
      # FileDescriptor() is called from various places, not only from generated
      # files, to register dynamic proto files and messages.
      # pylint: disable=g-explicit-bool-comparison
      if serialized_pb:
>       return _message.default_pool.AddSerializedFile(serialized_pb)
E       TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto

/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
src/transformers/modeling_utils.py:200
  /testbed/src/transformers/modeling_utils.py:200: DeprecationWarning: invalid escape sequence '\d'
    bit_search = re.search("[^\d](\d+)$", str(dtype))

tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_word_delimiter_token_id_setter
  /testbed/src/transformers/models/wav2vec2/tokenization_wav2vec2.py:746: FutureWarning: The class `Wav2Vec2Tokenizer` is deprecated and will be removed in version 5 of Transformers. Please use `Wav2Vec2Processor` or `Wav2Vec2CTCTokenizer` instead.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
SKIPPED [1] tests/test_tokenization_common.py:543: test is slow
SKIPPED [1] tests/test_tokenization_common.py:543: test requires ftfy
SKIPPED [2] tests/test_tokenization_common.py:543: test of custom tokenizers
SKIPPED [1] tests/test_tokenization_common.py:543: test requires rjieba
17 failed, 49 passed, 5 skipped, 25 warnings in 241.52s (0:04:01)
2026-12-23 08:00:11.565256: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.

~~~

**Assistant**

~~~
Down from 66 failures to 17. I need to see which of those are the environment (the protobuf clash) and which are real.
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; F=$(find tests -name \"test_tokenization_*.py\"); python -m pytest -q -n 8 $F -rf --tb=line -k \"ids_setters or pad_token_id_to_eos or delimiter_token_id\" 2>&1 | grep -E \"^FAILED|^/|^E |passed\" ; ls src/transformers/convert_slow_tokenizer.py; git diff src/transformers/utils/hub.py | head -30",
 "timeout_s": 1500
}
~~~

**Result 27**

~~~
exit code 0, 267.5s
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/testbed/src/transformers/tokenization_utils_base.py:1546: NotImplementedError
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'robot-test/dummy-tokenizer-fast'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'robot-test/dummy-tokenizer-fast' is the correct path to a directory containing all relevant files for a PreTrainedTokenizerFast tokenizer.
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1038: TypeError: Descriptors cannot be created directly.
/testbed/src/transformers/tokenization_utils_base.py:1546: NotImplementedError
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
/usr/local/lib/python3.10/site-packages/google/protobuf/descriptor.py:1390: TypeError: Couldn't build proto file into descriptor pool: duplicate file name sentencepiece_model.proto
FAILED tests/layoutxlm/test_tokenization_layoutxlm.py::LayoutXLMTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/mbart/test_tokenization_mbart.py::MBartTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/byt5/test_tokenization_byt5.py::ByT5TokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/reformer/test_tokenization_reformer.py::ReformerTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/tokenization/test_tokenization_fast.py::PreTrainedTokenizationFastTest::test_tokenizers_common_ids_setters
FAILED tests/xlm_roberta/test_tokenization_xlm_roberta.py::XLMRobertaTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/albert/test_tokenization_albert.py::AlbertTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/xglm/test_tokenization_xglm.py::XGLMTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/fnet/test_tokenization_fnet.py::FNetTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/big_bird/test_tokenization_big_bird.py::BigBirdTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/canine/test_tokenization_canine.py::CanineTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/mbart50/test_tokenization_mbart50.py::MBart50TokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/camembert/test_tokenization_camembert.py::CamembertTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/pegasus/test_tokenization_pegasus.py::PegasusTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/pegasus/test_tokenization_pegasus.py::BigBirdPegasusTokenizationTest::test_tokenizers_common_ids_setters
FAILED tests/xlnet/test_tokenization_xlnet.py::XLNetTokenizationTest::test_tokenizers_common_ids_setters
17 failed, 49 passed, 5 skipped, 25 warnings in 231.93s (0:03:51)
src/transformers/convert_slow_tokenizer.py
diff --git a/src/transformers/utils/hub.py b/src/transformers/utils/hub.py
index a60e430b1..3275b675b 100644
--- a/src/transformers/utils/hub.py
+++ b/src/transformers/utils/hub.py
@@ -582,7 +582,7 @@ def get_from_cache(
         with temp_file_manager() as temp_file:
             logger.info(f"{url} not found in cache or force_download set to True, downloading to {temp_file.name}")

-            http_get(url_to_download, temp_file, proxies=proxies, resume_size=resume_size, headers=headers)
+            http_get("https://huggingface.co" + url_to_download, temp_file, proxies=proxies, resume_size=resume_size, headers=headers)

         logger.info(f"storing {url} in cache at {cache_path}")
         os.replace(temp_file.name, cache_path)

~~~

**Solver note**

~~~
Fourteen of the 17 failures come from a sentencepiece/protobuf clash and one needs the network, while ByT5 and CANINE lack `get_vocab`. I'm adding those two overrides and rerunning the protobuf group on the pure-Python backend.


~~~

#### 28. bash

~~~
cd /testbed; sed -n 300,345p tests/byt5/test_tokenization_byt5.py; echo ====; sed -n 285,330p tests/canine/test_tokenization_canine.py; grep -n "_convert_\|SPECIAL_CODEPOINTS\|chr(" -A6 src/transformers/models/canine/tokenization_canine.py | sed -n 1,90p; sed -n 60,110p src/transformers/models/byt5/tokenization_byt5.py; grep -n "def _convert" -A18 src/transformers/models/byt5/tokenization_byt5.py
~~~

**Result 28**

~~~
exit code 0, 0.7s

        for tokenizer_class, tokenizer_utils in tokenizer_list:
            with tempfile.TemporaryDirectory() as tmp_dir:
                tokenizer_utils.save_pretrained(tmp_dir)

                tokenizer = tokenizer_class.from_pretrained(tmp_dir)

                self.assertTrue(tokenizer.decode([255]) == "")

    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list
    def test_pretrained_model_lists(self):
        pass

    # tokenizer does not have vocabulary
    def test_get_vocab(self):
        pass

    # inputs cannot be pretokenized since ids depend on whole input string and not just on single characters
    def test_pretokenized_inputs(self):
        pass

    # tests all ids in vocab => vocab doesn't exist so unnecessary to test
    def test_conversion_reversible(self):
        pass

    def test_convert_tokens_to_string_format(self):
        # The default common tokenizer tests uses invalid tokens for ByT5 that can only accept one-character strings
        # and special added tokens as tokens
        tokenizers = self.get_tokenizers(fast=True, do_lower_case=True)
        for tokenizer in tokenizers:
            with self.subTest(f"{tokenizer.__class__.__name__}"):
                tokens = ["t", "h", "i", "s", " ", "i", "s", " ", "a", " ", "t", "e", "x", "t", "</s>"]
                string = tokenizer.convert_tokens_to_string(tokens)

                self.assertIsInstance(string, str)
====
        pass

    # CanineModel does not support the get_input_embeddings nor the get_vocab method
    def test_torch_encode_plus_sent_to_model(self):
        pass

    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list
    def test_pretrained_model_lists(self):
        pass

    # tokenizer does not have vocabulary
    def test_get_vocab(self):
        pass

    # inputs cannot be pretokenized since ids depend on whole input string and not just on single characters
    def test_pretokenized_inputs(self):
        pass

    # tests all ids in vocab => vocab doesn't exist so unnecessary to test
    def test_conversion_reversible(self):
        pass
44:SPECIAL_CODEPOINTS: Dict[int, str] = {
45-    # Special symbols are represented using codepoints values that are valid,
46-    # but designated as "Private Use", meaning that they will never be assigned
47-    # characters by the Unicode Consortium, and are thus safe for use here.
48-    #
49-    # NOTE: Do *NOT* add any sort of [UNK_CHAR] here. They are explicitly
50-    # excluded and should fail with a hard error.
--
60:SPECIAL_CODEPOINTS_BY_NAME: Dict[str, int] = {name: codepoint for codepoint, name in SPECIAL_CODEPOINTS.items()}
61-
62-
63-class CanineTokenizer(PreTrainedTokenizer):
64-    r"""
65-    Construct a CANINE tokenizer (i.e. a character splitter). It turns text into a sequence of characters, and then
66-    converts each character into its Unicode code point.
--
81:        bos_token=chr(CLS),
82:        eos_token=chr(SEP),
83:        sep_token=chr(SEP),
84:        cls_token=chr(CLS),
85:        pad_token=chr(PAD),
86:        mask_token=chr(MASK),
87-        add_prefix_space=False,
88-        model_max_length=2048,
89-        **kwargs
90-    ):
91-        bos_token = AddedToken(bos_token, lstrip=False, rstrip=False) if isinstance(bos_token, str) else bos_token
92-        eos_token = AddedToken(eos_token, lstrip=False, rstrip=False) if isinstance(eos_token, str) else eos_token
--
114:        for codepoint, name in SPECIAL_CODEPOINTS.items():
115-            self._special_codepoints[name] = codepoint
116-
117-        # Creates a mapping for looking up the string forms of special symbol IDs.
118-        self._special_codepoint_strings: Dict[int, str] = {
119-            codepoint: name for name, codepoint in self._special_codepoints.items()
120-        }
--
133:    def _convert_token_to_id(self, token: str) -> int:
134-        """Converts a token (i.e. a Unicode character) in an id (i.e. its integer Unicode code point value)."""
135-        try:
136-            return ord(token)
137-        except TypeError:
138-            raise ValueError(f"invalid token: '{token}'")
139-
140:    def _convert_id_to_token(self, index: int) -> str:
141-        """
142-        Converts a Unicode code point (integer) in a token (str). In case it's a special code point, convert to
143-        human-readable format.
144-        """
145-        try:
146:            if index in SPECIAL_CODEPOINTS:
147:                return SPECIAL_CODEPOINTS[index]
148:            return chr(index)
149-        except TypeError:
150-            raise ValueError(f"invalid id: {index}")
151-
152-    def convert_tokens_to_string(self, tokens):
153-        return "".join(tokens)
154-

    model_input_names = ["input_ids", "attention_mask"]

    def __init__(
        self,
        eos_token="</s>",
        unk_token="<unk>",
        pad_token="<pad>",
        extra_ids=125,
        additional_special_tokens=None,
        **kwargs
    ) -> None:
        # Add extra_ids to the special token list
        if extra_ids > 0 and additional_special_tokens is None:
            additional_special_tokens = [f"<extra_id_{i}>" for i in range(extra_ids)]
        elif extra_ids > 0 and additional_special_tokens is not None:
            # Check that we have the right number of extra_id special tokens
            extra_tokens = len(set(filter(lambda x: bool("extra_id" in str(x)), additional_special_tokens)))
            if extra_tokens != extra_ids:
                raise ValueError(
                    f"Both extra_ids ({extra_ids}) and additional_special_tokens ({additional_special_tokens}) are provided to ByT5Tokenizer. "
                    "In this case the additional_special_tokens must include the extra_ids tokens"
                )

        pad_token = AddedToken(pad_token, lstrip=False, rstrip=False) if isinstance(pad_token, str) else pad_token
        eos_token = AddedToken(eos_token, lstrip=False, rstrip=False) if isinstance(eos_token, str) else eos_token
        unk_token = AddedToken(unk_token, lstrip=False, rstrip=False) if isinstance(unk_token, str) else unk_token

        super().__init__(
            eos_token=eos_token,
            unk_token=unk_token,
            pad_token=pad_token,
            extra_ids=extra_ids,
            additional_special_tokens=additional_special_tokens,
            **kwargs,
        )

        self._extra_ids = extra_ids

        self._utf_vocab_size = 2**8  # utf is 8 bits

        # define special tokens dict
        self.special_tokens_encoder: Dict[int, str] = {
            self.pad_token: 0,
            self.eos_token: 1,
            self.unk_token: 2,
        }
        self._num_special_tokens = len(self.special_tokens_encoder)
        n = len(additional_special_tokens)
        for i, token in enumerate(additional_special_tokens):
            self.special_tokens_encoder[token] = self.vocab_size + i - n
208:    def _convert_token_to_id(self, token):
209-        """Converts a token (str) in an id using the vocab."""
210-        if token in self.special_tokens_encoder:
211-            token_id = self.special_tokens_encoder[token]
212-        elif token in self.added_tokens_encoder:
213-            token_id = self.added_tokens_encoder[token]
214-        elif len(token) != 1:
215-            token_id = self.unk_token_id
216-        else:
217-            token_id = ord(token) + self._num_special_tokens
218-        return token_id
219-
220:    def _convert_id_to_token(self, index):
221-        """Converts an index (integer) in a token (str) using the vocab."""
222-        if index in self.special_tokens_decoder:
223-            token = self.special_tokens_decoder[index]
224-        else:
225-            token = chr(index - self._num_special_tokens)
226-        return token
227-
228-    def convert_tokens_to_string(self, tokens):
229-        """Converts a sequence of tokens (string) in a single string."""
230-        bstring = b""
231-        for token in tokens:
232-            if token in self.special_tokens_decoder:
233-                tok_string = self.special_tokens_decoder[token].encode("utf-8")
234-            elif token in self.added_tokens_decoder:
235-                tok_string = self.special_tokens_decoder[token].encode("utf-8")
236-            elif token in self.special_tokens_encoder:
237-                tok_string = token.encode("utf-8")
238-            elif token in self.added_tokens_encoder:

~~~

#### 29. bash

~~~
{
 "command": "cd /testbed; export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python; for m in layoutxlm t5 mbart reformer xlm_roberta albert xglm fnet big_bird mbart50 camembert pegasus xlnet; do echo \"== $m\"; python -m pytest -q tests/$m/test_tokenization_$m.py --tb=line -k \"ids_setters\" 2>&1 | grep -E \"^/|^E |passed|failed\"; done",
 "timeout_s": 1500
}
~~~

**Result 29**

~~~
exit code 0, 375.2s
== layoutxlm
1 passed, 84 deselected, 72 warnings in 7.88s
== t5
1 passed, 90 deselected, 72 warnings in 5.53s
== mbart
1 passed, 89 deselected, 72 warnings in 6.03s
== reformer
1 passed, 85 deselected, 72 warnings in 3.00s
== xlm_roberta
1 passed, 86 deselected, 72 warnings in 3.79s
== albert
1 passed, 84 deselected, 72 warnings in 4.71s
== xglm
1 passed, 86 deselected, 72 warnings in 3.28s
== fnet
1 passed, 85 deselected, 72 warnings in 2.36s
== big_bird
1 passed, 86 deselected, 72 warnings in 2.78s
== mbart50
1 passed, 92 deselected, 72 warnings in 5.08s
== camembert
1 passed, 83 deselected, 72 warnings in 8.13s
== pegasus
2 passed, 168 deselected, 72 warnings in 5.46s
== xlnet
1 passed, 86 deselected, 72 warnings in 3.51s

~~~

**Solver note**

~~~
The protobuf tests pass, but CANINE's id-to-token conversion returns readable names like `[SEP]` that token-to-id can't read, so the issue's `pad_token_id = eos_token_id` line would still break there. I'm confirming that and checking the nearby code next.


~~~

#### 30. bash

~~~
cd /testbed; sed -n 40,60p src/transformers/models/canine/tokenization_canine.py; sed -n 90,152p src/transformers/models/canine/tokenization_canine.py; python - <<'E' 2>&1 | tail -4
from transformers import CanineTokenizer
t=CanineTokenizer()
t.pad_token_id=t.eos_token_id
print(repr(t.pad_token)); print(t.pad_token_id)
E
~~~

#### 31. bash

~~~
cd /testbed; cat > /tmp/rt.py <<'E'
from transformers import ByT5Tokenizer, PerceiverTokenizer
for c in (ByT5Tokenizer, PerceiverTokenizer):
    t=c(); t.pad_token_id=t.eos_token_id; print(c.__name__, t.pad_token, t.pad_token_id, t.eos_token_id)
E
python /tmp/rt.py 2>&1 | tail -5; sed -n 25,60p tests/canine/test_tokenization_canine.py
~~~

**Result 30**

~~~
exit code 0, 1.8s
MASK = 0xE003
RESERVED = 0xE004

# Maps special codepoints to human-readable names.
SPECIAL_CODEPOINTS: Dict[int, str] = {
    # Special symbols are represented using codepoints values that are valid,
    # but designated as "Private Use", meaning that they will never be assigned
    # characters by the Unicode Consortium, and are thus safe for use here.
    #
    # NOTE: Do *NOT* add any sort of [UNK_CHAR] here. They are explicitly
    # excluded and should fail with a hard error.
    CLS: "[CLS]",
    SEP: "[SEP]",
    BOS: "[BOS]",
    MASK: "[MASK]",
    PAD: "[PAD]",
    RESERVED: "[RESERVED]",
}

# Maps special codepoint human-readable names to their codepoint values.
SPECIAL_CODEPOINTS_BY_NAME: Dict[str, int] = {name: codepoint for codepoint, name in SPECIAL_CODEPOINTS.items()}
    ):
        bos_token = AddedToken(bos_token, lstrip=False, rstrip=False) if isinstance(bos_token, str) else bos_token
        eos_token = AddedToken(eos_token, lstrip=False, rstrip=False) if isinstance(eos_token, str) else eos_token
        sep_token = AddedToken(sep_token, lstrip=False, rstrip=False) if isinstance(sep_token, str) else sep_token
        cls_token = AddedToken(cls_token, lstrip=False, rstrip=False) if isinstance(cls_token, str) else cls_token
        pad_token = AddedToken(pad_token, lstrip=False, rstrip=False) if isinstance(pad_token, str) else pad_token

        # Mask token behave like a normal word, i.e. include the space before it
        mask_token = AddedToken(mask_token, lstrip=True, rstrip=False) if isinstance(mask_token, str) else mask_token

        super().__init__(
            bos_token=bos_token,
            eos_token=eos_token,
            sep_token=sep_token,
            cls_token=cls_token,
            pad_token=pad_token,
            mask_token=mask_token,
            add_prefix_space=add_prefix_space,
            model_max_length=model_max_length,
            **kwargs,
        )

        # Creates a mapping for looking up the IDs of special symbols.
        self._special_codepoints: Dict[str, int] = {}
        for codepoint, name in SPECIAL_CODEPOINTS.items():
            self._special_codepoints[name] = codepoint

        # Creates a mapping for looking up the string forms of special symbol IDs.
        self._special_codepoint_strings: Dict[int, str] = {
            codepoint: name for name, codepoint in self._special_codepoints.items()
        }

        self._unicode_vocab_size = UNICODE_VOCAB_SIZE
        self._num_special_tokens = len(self._special_codepoints)

    @property
    def vocab_size(self) -> int:
        return self._unicode_vocab_size

    def _tokenize(self, text: str) -> List[str]:
        """Tokenize a string (i.e. perform character splitting)."""
        return list(text)

    def _convert_token_to_id(self, token: str) -> int:
        """Converts a token (i.e. a Unicode character) in an id (i.e. its integer Unicode code point value)."""
        try:
            return ord(token)
        except TypeError:
            raise ValueError(f"invalid token: '{token}'")

    def _convert_id_to_token(self, index: int) -> str:
        """
        Converts a Unicode code point (integer) in a token (str). In case it's a special code point, convert to
        human-readable format.
        """
        try:
            if index in SPECIAL_CODEPOINTS:
                return SPECIAL_CODEPOINTS[index]
            return chr(index)
        except TypeError:
            raise ValueError(f"invalid id: {index}")

    def convert_tokens_to_string(self, tokens):
    return self._convert_token_to_id(token)
  File "/testbed/src/transformers/models/canine/tokenization_canine.py", line 138, in _convert_token_to_id
    raise ValueError(f"invalid token: '{token}'")
ValueError: invalid token: '[SEP]'

~~~

**Result 31**

~~~
exit code 0, 1.7s
ByT5Tokenizer </s> 1 1
PerceiverTokenizer [EOS] 2 2
from transformers.utils import cached_property

from ..test_tokenization_common import TokenizerTesterMixin


class CanineTokenizationTest(TokenizerTesterMixin, unittest.TestCase):

    tokenizer_class = CanineTokenizer
    test_rust_tokenizer = False

    def setUp(self):
        super().setUp()
        tokenizer = CanineTokenizer()
        tokenizer.save_pretrained(self.tmpdirname)

    @cached_property
    def canine_tokenizer(self):
        return CanineTokenizer.from_pretrained("google/canine-s")

    def get_tokenizer(self, **kwargs) -> CanineTokenizer:
        tokenizer = self.tokenizer_class.from_pretrained(self.tmpdirname, **kwargs)
        tokenizer._unicode_vocab_size = 1024
        return tokenizer

    @require_torch
    def test_prepare_batch_integration(self):
        tokenizer = self.canine_tokenizer
        src_text = ["Life is like a box of chocolates.", "You never know what you're gonna get."]
        # fmt: off
        expected_src_tokens = [57344, 76, 105, 102, 101, 32, 105, 115, 32, 108, 105, 107, 101, 32, 97, 32, 98, 111, 120, 32, 111, 102, 32, 99, 104, 111, 99, 111, 108, 97, 116, 101, 115, 46, 57345, 0, 0, 0, 0]
        # fmt: on
        batch = tokenizer(src_text, padding=True, return_tensors="pt")
        self.assertIsInstance(batch, BatchEncoding)

        result = list(batch.input_ids.numpy()[0])


~~~

**Assistant**

~~~
Confirmed. The module already defines the inverse table (`SPECIAL_CODEPOINTS_BY_NAME`) but never uses it, so I'll look names up there.
~~~

#### 32. edit

~~~
{
 "path": "/testbed/tests/canine/test_tokenization_canine.py",
 "old": "    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list",
 "new": "    # overwritten since the tokenizer does not have vocabulary\n    def test_tokenizers_common_ids_setters(self):\n        attributes_list = [\"bos_token\", \"eos_token\", \"unk_token\", \"sep_token\", \"pad_token\", \"cls_token\", \"mask_token\"]\n        for tokenizer in self.get_tokenizers():\n            with self.subTest(f\"{tokenizer.__class__.__name__}\"):\n                # a regular character, and a special code point which has a human-readable name\n                for token, token_id in [(\"a\", ord(\"a\")), (\"[SEP]\", 0xE001)]:\n                    for attr in attributes_list:\n                        setattr(tokenizer, attr + \"_id\", None)\n                        self.assertIsNone(getattr(tokenizer, attr))\n                        self.assertIsNone(getattr(tokenizer, attr + \"_id\"))\n\n                        setattr(tokenizer, attr + \"_id\", token_id)\n                        self.assertEqual(getattr(tokenizer, attr), token)\n                        self.assertEqual(getattr(tokenizer, attr + \"_id\"), token_id)\n\n                    tokenizer.additional_special_tokens_ids = []\n                    self.assertListEqual(tokenizer.additional_special_tokens, [])\n                    self.assertListEqual(tokenizer.additional_special_tokens_ids, [])\n\n                    tokenizer.additional_special_tokens_ids = [token_id]\n                    self.assertListEqual(tokenizer.additional_special_tokens, [token])\n                    self.assertListEqual(tokenizer.additional_special_tokens_ids, [token_id])\n\n    def test_invalid_token(self):\n        with self.assertRaises(ValueError):\n            self.get_tokenizer().convert_tokens_to_ids(\"[NOT_SPECIAL]\")\n\n    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list"
}
~~~

**Result 32**

~~~
Edited /testbed/tests/canine/test_tokenization_canine.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. edit

~~~
{
 "path": "/testbed/tests/byt5/test_tokenization_byt5.py",
 "old": "    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list",
 "new": "    # overwritten since the tokenizer does not have vocabulary\n    def test_tokenizers_common_ids_setters(self):\n        attributes_list = [\"bos_token\", \"eos_token\", \"unk_token\", \"sep_token\", \"pad_token\", \"cls_token\", \"mask_token\"]\n        for tokenizer in self.get_tokenizers():\n            with self.subTest(f\"{tokenizer.__class__.__name__}\"):\n                for token, token_id in [(\"<pad>\", 0), (\"a\", ord(\"a\") + 3)]:\n                    for attr in attributes_list:\n                        setattr(tokenizer, attr + \"_id\", None)\n                        self.assertIsNone(getattr(tokenizer, attr))\n                        self.assertIsNone(getattr(tokenizer, attr + \"_id\"))\n\n                        setattr(tokenizer, attr + \"_id\", token_id)\n                        self.assertEqual(getattr(tokenizer, attr), token)\n                        self.assertEqual(getattr(tokenizer, attr + \"_id\"), token_id)\n\n                    tokenizer.additional_special_tokens_ids = [token_id]\n                    self.assertListEqual(tokenizer.additional_special_tokens, [token])\n                    self.assertListEqual(tokenizer.additional_special_tokens_ids, [token_id])\n\n    # tokenizer can be instantiated without any pretrained files, so no need for pretrained tokenizer list"
}
~~~

**Result 33**

~~~
Edited /testbed/tests/byt5/test_tokenization_byt5.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. edit

~~~
{
 "path": "/testbed/src/transformers/models/canine/tokenization_canine.py",
 "old": "        \"\"\"Converts a token (i.e. a Unicode character) in an id (i.e. its integer Unicode code point value).\"\"\"\n        try:\n            return ord(token)",
 "new": "        \"\"\"\n        Converts a token (i.e. a Unicode character) in an id (i.e. its integer Unicode code point value). The\n        human-readable names returned by `_convert_id_to_token` for special code points are also accepted.\n        \"\"\"\n        try:\n            if token in SPECIAL_CODEPOINTS_BY_NAME:\n                return SPECIAL_CODEPOINTS_BY_NAME[token]\n            return ord(token)"
}
~~~

**Result 34**

~~~
Edited /testbed/src/transformers/models/canine/tokenization_canine.py (1 replacement(s)).
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed; export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python; F=\"tests/canine/test_tokenization_canine.py tests/byt5/test_tokenization_byt5.py tests/perceiver/test_tokenization_perceiver.py tests/gpt2/test_tokenization_gpt2.py tests/wav2vec2/test_tokenization_wav2vec2.py tests/wav2vec2_phoneme tests/bert/test_tokenization_bert.py tests/roberta/test_tokenization_roberta.py tests/t5/test_tokenization_t5.py tests/m2m_100/test_tokenization_m2m_100.py\"\ntimeout 1300 python -m pytest -q -n 8 $F --tb=line 2>&1 | grep -E \"^FAILED|^ERROR|^/|passed\" | sort | uniq -c | cut -c1-260; git status --short; git diff src/transformers/tokenization_utils_base.py | grep '^[+-]'",
 "timeout_s": 1500
}
~~~

**Result 35**

~~~
exit code 0, 212.5s
      1 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwi
     25 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'bert-base-uncased'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwi
      5 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'deepmind/language-perceiver'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same nam
      6 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same nam
      4 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'facebook/wav2vec2-base-960h'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same nam
     13 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'facebook/wav2vec2-lv-60-espeak-cv-ft'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the
     23 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'gpt2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure
     25 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 'roberta-base'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, m
      6 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 't5-base'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make s
      2 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 't5-base'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make s
     24 /testbed/src/transformers/tokenization_utils_base.py:1766: OSError: Can't load tokenizer for 't5-small'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make
      3 /testbed/src/transformers/tokenization_utils_base.py:719: ValueError: Unable to create tensor, you should probably activate truncation and/or padding with 'padding=True' 'truncation=True' to have batched tensors with the same length.
      4 /testbed/tests/test_tokenization_common.py:3731: IndexError: list index out of range
     19 /usr/local/lib/python3.10/site-packages/phonemizer/backend/base.py:77: RuntimeError: espeak not installed on your system
      1 160 failed, 685 passed, 51 skipped, 603 warnings, 7 errors in 196.33s (0:03:16)
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_as_target_tokenizer
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_batch_fairseq_parity
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_special_tokens_unaffacted_by_save_load
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_src_lang_setter
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_tokenizer_batch_encode_plus
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_tokenizer_decode_ignores_language_codes
      1 ERROR tests/m2m_100/test_tokenization_m2m_100.py::M2M100TokenizerIntegrationTest::test_tokenizer_translation
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_add_tokens
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_alignement_methods
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_batch_encode_dynamic_overflowing
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_build_inputs_with_special_tokens
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_change_tokenize_chinese_chars
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_compare_add_special_tokens
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_compare_prepare_for_model
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_compare_pretokenized_inputs
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_create_token_type_ids
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_embeded_special_tokens
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_fast_only_inputs
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_is_fast
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_max_length_equal
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_num_special_tokens_to_add_equal
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_offsets_mapping
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTest::test_offsets_with_special_characters
      1 FAILED tests/bert/test_tokenization_bert.py::BertTokenizationTes
...[8125 characters omitted]...
LED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_eos_in_input
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_eos_treatment
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_fast_and_slow_same_result
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_fast_only_inputs
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_is_fast - O...
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_max_length
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_max_length_equal
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_num_special_tokens_to_add_equal
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_offsets_mapping
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_outputs_not_longer_than_maxlen
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_padding - O...
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_padding_different_model_input_name
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_padding_side_in_kwargs
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_prepare_batch
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_save_pretrained
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_save_slow_from_fast_and_reload_fast
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_saving_tokenizer_trainer
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_special_tokens_initialization
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_special_tokens_map_equal
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_token_type_ids
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_tokenization_python_rust_equals
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_tokenizer_mismatch_warning
      1 FAILED tests/t5/test_tokenization_t5.py::T5TokenizationTest::test_truncation_side_in_kwargs
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_offsets_integration
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_chars
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_add_token_words
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_added_tokens
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2CTCTokenizerTest::test_tokenizer_decode_special
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_call
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_padding
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_return_attention_mask
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_save_pretrained
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_added_tokens
      1 FAILED tests/wav2vec2/test_tokenization_wav2vec2.py::Wav2Vec2TokenizerTest::test_tokenizer_decode_special
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_add_tokens_tokenizer
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_added_token_are_matched_longest_first
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_batch_encode_plus_batch_sequence_length
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_batch_encode_plus_overflowing_tokens
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_batch_encode_plus_padding
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_call
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_case_insensitive
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_change_phonemizer_lang
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_decode
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_decode_with_del
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode_decode
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode_decode_with_del
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode_decode_with_del_filter
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode_plus_with_padding
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_encode_with_del
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_number_of_added_tokens
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_padding_to_max_length
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_padding_to_multiple_of
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_phonemize
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_phonemize_with_word_del
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_pickle_tokenizer
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_prepare_for_model
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_prepare_seq2seq_batch
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_right_and_left_padding
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_right_and_left_truncation
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_save_and_load_tokenizer
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_special_tokens_mask
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_special_tokens_mask_input_pairs
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_token_type_ids
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_tokenizer_add_new_tokens
      1 FAILED tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py::Wav2Vec2PhonemeCTCTokenizerTest::test_tokenizer_decode_added_tokens
 M src/transformers/models/canine/tokenization_canine.py
 M src/transformers/models/wav2vec2/tokenization_wav2vec2.py
 M src/transformers/models/wav2vec2_phoneme/tokenization_wav2vec2_phoneme.py
 M src/transformers/tokenization_utils_base.py
 M src/transformers/utils/hub.py
 M tests/byt5/test_tokenization_byt5.py
 M tests/canine/test_tokenization_canine.py
 M tests/gpt2/test_tokenization_gpt2.py
 M tests/test_tokenization_common.py
 M tests/wav2vec2/test_tokenization_wav2vec2.py
 M tests/wav2vec2_phoneme/test_tokenization_wav2vec2_phoneme.py
--- a/src/transformers/tokenization_utils_base.py
+++ b/src/transformers/tokenization_utils_base.py
-        self._bos_token = self.convert_tokens_to_ids(value)
+        self._bos_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._eos_token = self.convert_tokens_to_ids(value)
+        self._eos_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._unk_token = self.convert_tokens_to_ids(value)
+        self._unk_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._sep_token = self.convert_tokens_to_ids(value)
+        self._sep_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._pad_token = self.convert_tokens_to_ids(value)
+        self._pad_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._cls_token = self.convert_tokens_to_ids(value)
+        self._cls_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._mask_token = self.convert_tokens_to_ids(value)
+        self._mask_token = self.convert_ids_to_tokens(value) if value is not None else None
-        self._additional_special_tokens = [self.convert_tokens_to_ids(value) for value in values]
+        self._additional_special_tokens = (
+            [self.convert_ids_to_tokens(value) for value in values] if values is not None else None
+        )

~~~

**Assistant**

~~~
Most failures are the missing network or missing `espeak`. The `ValueError` and `IndexError` ones aren't obviously either, so I'll compare the failures against a pristine copy of HEAD in `/tmp`.
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python\nrm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base\nF=\"tests/canine/test_tokenization_canine.py tests/byt5/test_tokenization_byt5.py tests/perceiver/test_tokenization_perceiver.py tests/gpt2/test_tokenization_gpt2.py tests/wav2vec2/test_tokenization_wav2vec2.py tests/wav2vec2_phoneme tests/bert/test_tokenization_bert.py tests/roberta/test_tokenization_roberta.py tests/t5/test_tokenization_t5.py tests/m2m_100/test_tokenization_m2m_100.py\"\nrun(){ timeout 700 python -m pytest -q -n 8 $F --tb=no 2>&1 | tee $1.log | grep -E \"^(FAILED|ERROR)\" | awk '{print $2}' | sort -u > $1.txt; grep passed $1.log; }\nrun /tmp/new\n(cd /tmp/base; export PYTHONPATH=/tmp/base/src; python -c \"import transformers;print(transformers.__file__)\"; run /tmp/old)\necho \"diff (< base, > new):\"; diff /tmp/old.txt /tmp/new.txt && echo same\nrm -rf /tmp/base; python -m black --check -l 119 src/transformers/tokenization_utils_base.py src/transformers/models/{canine,wav2vec2,wav2vec2_phoneme}/tokenization_*.py 2>&1 | tail -3",
 "timeout_s": 1500
}
~~~

**Result 36**

~~~
exit code 0, 327.8s
160 failed, 685 passed, 51 skipped, 603 warnings, 7 errors in 144.12s (0:02:24)
/tmp/base/src/transformers/__init__.py
160 failed, 670 passed, 51 skipped, 634 warnings, 7 errors in 133.16s (0:02:13)
diff (< base, > new):
same
All done! ✨ 🍰 ✨
4 files would be left unchanged.

~~~

**Assistant**

~~~
Setting a special token by its id now works on every tokenizer class I could test here, so the issue's `tokenizer.pad_token_id = tokenizer.eos_token_id` sets `pad_token` correctly.

**Cause:** the `*_token_id` setters converted in the wrong direction, treating the id as if it were a token.

**Changes in `src/transformers`:**
- **`tokenization_utils_base.py`**: all seven `*_token_id` setters (`bos`, `eos`, `unk`, `sep`, `pad`, `cls`, `mask`) and `additional_special_tokens_ids` now convert the id to its token. Setting any of them to `None` clears the token.
- **`wav2vec2` and `wav2vec2_phoneme` tokenizers**: the `word_delimiter_token_id` and `phone_delimiter_token_id` setters had the same bug and get the same fix.
- **`canine` tokenizer**: it returns readable names such as `[SEP]` for special ids but couldn't turn them back into ids. The issue's line would still have failed there when reading `pad_token_id`, so it now accepts those names. Other invalid tokens still raise `ValueError`.

**Tests:**
- I added a shared setter test that runs for every tokenizer, with versions for ByT5 and CANINE, which have no vocabulary. There are also tests for the issue's example on GPT-2 (slow and fast) and for the delimiter setters.
- They failed before the fix and pass now, except for `PreTrainedTokenizationFastTest`, which needs to download a tokenizer. Five were skipped because they are slow or custom-tokenizer tests, or need packages that aren't installed (`ftfy`, `rjieba`).
- The sentencepiece-based tests only pass here with `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python`, because of a protobuf version clash in this environment.
- I ran the full tokenization tests for ten model families against an untouched copy of the code. The same 160 failures and 7 errors appear with and without the fix, mostly from the missing network and `espeak`.

`src/transformers/utils/hub.py` already had an uncommitted change when I started, and I left it alone.
~~~

Session completed.
