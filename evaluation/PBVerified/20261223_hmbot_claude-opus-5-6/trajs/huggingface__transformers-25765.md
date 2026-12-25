# huggingface__transformers-25765

Local evaluation result: resolved.

Submitted patch SHA-256: `ee57bdf95df28537ee622ca6aff68e329f5557f877174b14cbf60b2b24268f0d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
I'll start with the repo state and the audio feature extractors that the error seems to come from.
~~~

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; python -c 'import transformers; print(transformers.__file__)'; grep -rn "is_batched" src/transformers --include=*.py | grep -v "tokenization" | head -80
~~~

#### 2. bash

~~~
cd /testbed && ls src/transformers/models/*/feature_extraction_*.py; cat src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py | sed -n 60,260p
~~~

#### 3. bash

~~~
cd /testbed && ls tests/models/*/test_feature_extraction_*.py; sed -n 90,240p tests/models/wav2vec2/test_feature_extraction_wav2vec2.py; git log --oneline -8 -- src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
~~~

**Result 1**

~~~
exit code 0, 8.2s
d0354e5e8 [`CI`]  Fix red CI and ERROR failed should show (#25995)
6206f599e Add LLaMA resources (#25859)
8d518013e [Wav2Vec2 Conformer] Fix inference float16 (#25985)
 M setup.py
/testbed/src/transformers/__init__.py
src/transformers/models/speecht5/feature_extraction_speecht5.py:309:        is_batched_numpy = isinstance(speech, np.ndarray) and len(speech.shape) > 1
src/transformers/models/speecht5/feature_extraction_speecht5.py:310:        if is_batched_numpy and len(speech.shape) > 2:
src/transformers/models/speecht5/feature_extraction_speecht5.py:312:        is_batched = is_batched_numpy or (
src/transformers/models/speecht5/feature_extraction_speecht5.py:316:        if is_batched:
src/transformers/models/speecht5/feature_extraction_speecht5.py:318:        elif not is_batched and not isinstance(speech, np.ndarray):
src/transformers/models/speecht5/feature_extraction_speecht5.py:324:        if not is_batched:
src/transformers/models/speecht5/modeling_speecht5.py:3274:        is_batched = spectrogram.dim() == 3
src/transformers/models/speecht5/modeling_speecht5.py:3275:        if not is_batched:
src/transformers/models/speecht5/modeling_speecht5.py:3294:        if not is_batched:
src/transformers/models/efficientformer/image_processing_efficientformer.py:34:    is_batched,
src/transformers/models/efficientformer/image_processing_efficientformer.py:240:        if not is_batched(images):
src/transformers/models/deta/image_processing_deta.py:42:    is_batched,
src/transformers/models/deta/image_processing_deta.py:879:        if not is_batched(images):
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:232:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:233:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:235:        is_batched = is_batched_numpy or (
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:239:        if is_batched:
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:241:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/deprecated/mctct/feature_extraction_mctct.py:247:        if not is_batched:
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:185:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:186:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:188:        is_batched = is_batched_numpy or (
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py:193:        if not is_batched:
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:204:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:205:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:207:        is_batched = is_batched_numpy or (
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:211:        if is_batched:
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:213:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py:219:        if not is_batched:
src/transformers/models/whisper/feature_extraction_whisper.py:207:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/whisper/feature_extraction_whisper.py:208:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/whisper/feature_extraction_whisper.py:210:        is_batched = is_batched_numpy or (
src/transformers/models/whisper/feature_extraction_whisper.py:214:        if is_batched:
src/transformers/models/whisper/feature_extraction_whisper.py:216:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/whisper/feature_extraction_whisper.py:222:        if not is_batched:
src/transformers/models/clap/feature_extraction_clap.py:316:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/clap/feature_extraction_clap.py:317:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/clap/feature_extraction_clap.py:319:        is_batched = is_batched_numpy or (
src/transformers/models/clap/feature_extraction_clap.py:323:        if is_batched:
src/transformers/models/clap/feature_extraction_clap.py:325:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/clap/feature_extraction_clap.py:331:        if not is_batched:
src/transformers/models/mask2former/image_processing_mask2former.py:38:    is_batched,
src/transformers/models/mask2former/image_processing_mask2former.py:732:        if not is_batched(images):
src/transformers/models/tvlt/feature_extraction_tvlt.py:180:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/tvlt/feature_extraction_tvlt.py:181:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/tvlt/feature_extraction_tvlt.py:183:        is_batched = is_batched_numpy or (
src/transformers/models/tvlt/feature_extraction_tvlt.py:186:        if is_batched:
src/transformers/models/tvlt/feature_extraction_tvlt.py:188:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/tvlt/feature_extraction_tvlt.py:193:        if not is_batched:
src/transformers/models/encodec/feature_extraction_encodec.py:145:        is_batched = bool(
src/transformers/models/encodec/feature_extraction_encodec.py:149:        if is_batched:
src/transformers/models/encodec/feature_extraction_encodec.py:151:        elif not is_batched and not isinstance(raw_audio, np.ndarray):
src/transformers/models/encodec/feature_extraction_encodec.py:157:        if not is_batched:
src/transformers/models/bridgetower/image_processing_bridgetower.py:31:    is_batched,
src/transformers/models/bridgetower/image_processing_bridgetower.py:453:        if not is_batched(images):
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:164:        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:165:        if is_batched_numpy and len(raw_speech.shape) > 2:
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:167:        is_batched = is_batched_numpy or (
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:171:        if is_batched:
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:173:        elif not is_batched and not isinstance(raw_speech, np.ndarray):
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py:179:        if not is_batched:
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:281:        is_batched: bool,
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:291:            is_batched (`bool`):
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:335:        if not is_batched and not return_attention_mask:
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:378:        is_batched = bool(isinstance(audio, (list, tuple)) and isinstance(audio[0], (np.ndarray, tuple, list)))
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:379:        if is_batched:
src/transformers/models/pop2piano/feature_extraction_pop2piano.py:445:            is_batched=is_batched,
src/transformers/models/markuplm/feature_extraction_markuplm.py:162:        is_batched = bool(isinstance(html_strings, (list, tuple)) and (isinstance(html_strings[0], str)))
src/transformers/models/markuplm/feature_extraction_markuplm.py:164:        if not is_batched:
src/transformers/image_utils.py:95:def is_batched(img):
src/transformers/image_utils.py:124:    if is_batched(images):

~~~

**Result 2**

~~~
exit code 0, 0.6s
src/transformers/models/audio_spectrogram_transformer/feature_extraction_audio_spectrogram_transformer.py
src/transformers/models/auto/feature_extraction_auto.py
src/transformers/models/beit/feature_extraction_beit.py
src/transformers/models/chinese_clip/feature_extraction_chinese_clip.py
src/transformers/models/clap/feature_extraction_clap.py
src/transformers/models/clip/feature_extraction_clip.py
src/transformers/models/conditional_detr/feature_extraction_conditional_detr.py
src/transformers/models/convnext/feature_extraction_convnext.py
src/transformers/models/deformable_detr/feature_extraction_deformable_detr.py
src/transformers/models/deit/feature_extraction_deit.py
src/transformers/models/detr/feature_extraction_detr.py
src/transformers/models/donut/feature_extraction_donut.py
src/transformers/models/dpt/feature_extraction_dpt.py
src/transformers/models/encodec/feature_extraction_encodec.py
src/transformers/models/flava/feature_extraction_flava.py
src/transformers/models/glpn/feature_extraction_glpn.py
src/transformers/models/imagegpt/feature_extraction_imagegpt.py
src/transformers/models/layoutlmv2/feature_extraction_layoutlmv2.py
src/transformers/models/layoutlmv3/feature_extraction_layoutlmv3.py
src/transformers/models/levit/feature_extraction_levit.py
src/transformers/models/markuplm/feature_extraction_markuplm.py
src/transformers/models/maskformer/feature_extraction_maskformer.py
src/transformers/models/mobilenet_v1/feature_extraction_mobilenet_v1.py
src/transformers/models/mobilenet_v2/feature_extraction_mobilenet_v2.py
src/transformers/models/mobilevit/feature_extraction_mobilevit.py
src/transformers/models/owlvit/feature_extraction_owlvit.py
src/transformers/models/perceiver/feature_extraction_perceiver.py
src/transformers/models/poolformer/feature_extraction_poolformer.py
src/transformers/models/pop2piano/feature_extraction_pop2piano.py
src/transformers/models/segformer/feature_extraction_segformer.py
src/transformers/models/speech_to_text/feature_extraction_speech_to_text.py
src/transformers/models/speecht5/feature_extraction_speecht5.py
src/transformers/models/tvlt/feature_extraction_tvlt.py
src/transformers/models/videomae/feature_extraction_videomae.py
src/transformers/models/vilt/feature_extraction_vilt.py
src/transformers/models/vit/feature_extraction_vit.py
src/transformers/models/wav2vec2/feature_extraction_wav2vec2.py
src/transformers/models/whisper/feature_extraction_whisper.py
src/transformers/models/yolos/feature_extraction_yolos.py
            [wav2vec2-lv60](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self), `attention_mask` should be
            passed for batched inference.

            </Tip>"""

    model_input_names = ["input_values", "attention_mask"]

    def __init__(
        self,
        feature_size=1,
        sampling_rate=16000,
        padding_value=0.0,
        return_attention_mask=False,
        do_normalize=True,
        **kwargs,
    ):
        super().__init__(feature_size=feature_size, sampling_rate=sampling_rate, padding_value=padding_value, **kwargs)
        self.return_attention_mask = return_attention_mask
        self.do_normalize = do_normalize

    @staticmethod
    def zero_mean_unit_var_norm(
        input_values: List[np.ndarray], attention_mask: List[np.ndarray], padding_value: float = 0.0
    ) -> List[np.ndarray]:
        """
        Every array in the list is normalized to have zero mean and unit variance
        """
        if attention_mask is not None:
            attention_mask = np.array(attention_mask, np.int32)
            normed_input_values = []

            for vector, length in zip(input_values, attention_mask.sum(-1)):
                normed_slice = (vector - vector[:length].mean()) / np.sqrt(vector[:length].var() + 1e-7)
                if length < normed_slice.shape[0]:
                    normed_slice[length:] = padding_value

                normed_input_values.append(normed_slice)
        else:
            normed_input_values = [(x - x.mean()) / np.sqrt(x.var() + 1e-7) for x in input_values]

        return normed_input_values

    def __call__(
        self,
        raw_speech: Union[np.ndarray, List[float], List[np.ndarray], List[List[float]]],
        padding: Union[bool, str, PaddingStrategy] = False,
        max_length: Optional[int] = None,
        truncation: bool = False,
        pad_to_multiple_of: Optional[int] = None,
        return_attention_mask: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        sampling_rate: Optional[int] = None,
        **kwargs,
    ) -> BatchFeature:
        """
        Main method to featurize and prepare for the model one or several sequence(s).

        Args:
            raw_speech (`np.ndarray`, `List[float]`, `List[np.ndarray]`, `List[List[float]]`):
                The sequence or batch of sequences to be padded. Each sequence can be a numpy array, a list of float
                values, a list of numpy arrays or a list of list of float values. Must be mono channel audio, not
                stereo, i.e. single float per timestep.
            padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `False`):
                Select a strategy to pad the returned sequences (according to the model's padding side and padding
                index) among:

                - `True` or `'longest'`: Pad to the longest sequence in the batch (or no padding if only a single
                  sequence if provided).
                - `'max_length'`: Pad to a maximum length specified with the argument `max_length` or to the maximum
                  acceptable input length for the model if that argument is not provided.
                - `False` or `'do_not_pad'` (default): No padding (i.e., can output a batch with sequences of different
                  lengths).
            max_length (`int`, *optional*):
                Maximum length of the returned list and optionally padding length (see above).
            truncation (`bool`):
                Activates truncation to cut input sequences longer than *max_length* to *max_length*.
            pad_to_multiple_of (`int`, *optional*):
                If set will pad the sequence to a multiple of the provided value.

                This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
                `>= 7.5` (Volta), or on TPUs which benefit from having sequence lengths be a multiple of 128.
            return_attention_mask (`bool`, *optional*):
                Whether to return the attention mask. If left to the default, will return the attention mask according
                to the specific feature_extractor's default.

                [What are attention masks?](../glossary#attention-mask)

                <Tip>

                Wav2Vec2 models that have set `config.feat_extract_norm == "group"`, such as
                [wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base-960h), have **not** been trained using
                `attention_mask`. For such models, `input_values` should simply be padded with 0 and no
                `attention_mask` should be passed.

                For Wav2Vec2 models that have set `config.feat_extract_norm == "layer"`, such as
                [wav2vec2-lv60](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self), `attention_mask` should
                be passed for batched inference.

                </Tip>

            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors instead of list of python integers. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return Numpy `np.ndarray` objects.
            sampling_rate (`int`, *optional*):
                The sampling rate at which the `raw_speech` input was sampled. It is strongly recommended to pass
                `sampling_rate` at the forward call to prevent silent errors.
            padding_value (`float`, defaults to 0.0):
        """

        if sampling_rate is not None:
            if sampling_rate != self.sampling_rate:
                raise ValueError(
                    f"The model corresponding to this feature extractor: {self} was trained using a sampling rate of"
                    f" {self.sampling_rate}. Please make sure that the provided `raw_speech` input was sampled with"
                    f" {self.sampling_rate} and not {sampling_rate}."
                )
        else:
            logger.warning(
                "It is strongly recommended to pass the ``sampling_rate`` argument to this function. "
                "Failing to do so can result in silent errors that might be hard to debug."
            )

        is_batched_numpy = isinstance(raw_speech, np.ndarray) and len(raw_speech.shape) > 1
        if is_batched_numpy and len(raw_speech.shape) > 2:
            raise ValueError(f"Only mono-channel audio is supported for input to {self}")
        is_batched = is_batched_numpy or (
            isinstance(raw_speech, (list, tuple)) and (isinstance(raw_speech[0], (np.ndarray, tuple, list)))
        )

        # always return batch
        if not is_batched:
            raw_speech = [raw_speech]

        # convert into correct format for padding
        encoded_inputs = BatchFeature({"input_values": raw_speech})

        padded_inputs = self.pad(
            encoded_inputs,
            padding=padding,
            max_length=max_length,
            truncation=truncation,
            pad_to_multiple_of=pad_to_multiple_of,
            return_attention_mask=return_attention_mask,
        )

        # convert input values to correct format
        input_values = padded_inputs["input_values"]
        if not isinstance(input_values[0], np.ndarray):
            padded_inputs["input_values"] = [np.asarray(array, dtype=np.float32) for array in input_values]
        elif (
            not isinstance(input_values, np.ndarray)
            and isinstance(input_values[0], np.ndarray)
            and input_values[0].dtype is np.dtype(np.float64)
        ):
            padded_inputs["input_values"] = [array.astype(np.float32) for array in input_values]
        elif isinstance(input_values, np.ndarray) and input_values.dtype is np.dtype(np.float64):
            padded_inputs["input_values"] = input_values.astype(np.float32)

        # convert attention_mask to correct format
        attention_mask = padded_inputs.get("attention_mask")
        if attention_mask is not None:
            padded_inputs["attention_mask"] = [np.asarray(array, dtype=np.int32) for array in attention_mask]

        # zero-mean and unit-variance normalization
        if self.do_normalize:
            attention_mask = (
                attention_mask
                if self._get_padding_strategies(padding, max_length=max_length) is not PaddingStrategy.DO_NOT_PAD
                else None
            )
            padded_inputs["input_values"] = self.zero_mean_unit_var_norm(
                padded_inputs["input_values"], attention_mask=attention_mask, padding_value=self.padding_value
            )

        if return_tensors is not None:
            padded_inputs = padded_inputs.convert_to_tensors(return_tensors)

        return padded_inputs

~~~

**Result 3**

~~~
exit code 0, 1.1s
tests/models/audio_spectrogram_transformer/test_feature_extraction_audio_spectrogram_transformer.py
tests/models/auto/test_feature_extraction_auto.py
tests/models/clap/test_feature_extraction_clap.py
tests/models/encodec/test_feature_extraction_encodec.py
tests/models/markuplm/test_feature_extraction_markuplm.py
tests/models/pop2piano/test_feature_extraction_pop2piano.py
tests/models/speech_to_text/test_feature_extraction_speech_to_text.py
tests/models/speecht5/test_feature_extraction_speecht5.py
tests/models/tvlt/test_feature_extraction_tvlt.py
tests/models/wav2vec2/test_feature_extraction_wav2vec2.py
tests/models/whisper/test_feature_extraction_whisper.py
            ]

        if numpify:
            speech_inputs = [np.asarray(x) for x in speech_inputs]

        return speech_inputs


class Wav2Vec2FeatureExtractionTest(SequenceFeatureExtractionTestMixin, unittest.TestCase):
    feature_extraction_class = Wav2Vec2FeatureExtractor

    def setUp(self):
        self.feat_extract_tester = Wav2Vec2FeatureExtractionTester(self)

    def _check_zero_mean_unit_variance(self, input_vector):
        self.assertTrue(np.all(np.mean(input_vector, axis=0) < 1e-3))
        self.assertTrue(np.all(np.abs(np.var(input_vector, axis=0) - 1) < 1e-3))

    def test_call(self):
        # Tests that all call wrap to encode_plus and batch_encode_plus
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        # create three inputs of length 800, 1000, and 1200
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        np_speech_inputs = [np.asarray(speech_input) for speech_input in speech_inputs]

        # Test not batched input
        encoded_sequences_1 = feat_extract(speech_inputs[0], return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs[0], return_tensors="np").input_values
        self.assertTrue(np.allclose(encoded_sequences_1, encoded_sequences_2, atol=1e-3))

        # Test batched
        encoded_sequences_1 = feat_extract(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

        # Test 2-D numpy arrays are batched.
        speech_inputs = [floats_list((1, x))[0] for x in (800, 800, 800)]
        np_speech_inputs = np.asarray(speech_inputs)
        encoded_sequences_1 = feat_extract(speech_inputs, return_tensors="np").input_values
        encoded_sequences_2 = feat_extract(np_speech_inputs, return_tensors="np").input_values
        for enc_seq_1, enc_seq_2 in zip(encoded_sequences_1, encoded_sequences_2):
            self.assertTrue(np.allclose(enc_seq_1, enc_seq_2, atol=1e-3))

    def test_zero_mean_unit_variance_normalization_np(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 1600, None]
        for max_length, padding in zip(max_lengths, paddings):
            processed = feat_extract(speech_inputs, padding=padding, max_length=max_length, return_tensors="np")
            input_values = processed.input_values

            self._check_zero_mean_unit_variance(input_values[0][:800])
            self.assertTrue(input_values[0][800:].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_values[1][:1000])
            self.assertTrue(input_values[0][1000:].sum() < 1e-6)
            self._check_zero_mean_unit_variance(input_values[2][:1200])

    def test_zero_mean_unit_variance_normalization(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        lengths = range(800, 1400, 200)
        speech_inputs = [floats_list((1, x))[0] for x in lengths]

        paddings = ["longest", "max_length", "do_not_pad"]
        max_lengths = [None, 1600, None]

        for max_length, padding in zip(max_lengths, paddings):
            processed = feat_extract(speech_inputs, max_length=max_length, padding=padding)
            input_values = processed.input_values

            self._check_zero_mean_unit_variance(input_values[0][:800])
            self._check_zero_mean_unit_variance(input_values[1][:1000])
            self._check_zero_mean_unit_variance(input_values[2][:1200])

    def test_zero_mean_unit_variance_normalization_trunc_np_max_length(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=1000, padding="max_length", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1])
        self._check_zero_mean_unit_variance(input_values[2])

    def test_zero_mean_unit_variance_normalization_trunc_np_longest(self):
        feat_extract = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=1000, padding="longest", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1, :1000])
        self._check_zero_mean_unit_variance(input_values[2])

        # make sure that if max_length < longest -> then pad to max_length
        self.assertTrue(input_values.shape == (3, 1000))

        speech_inputs = [floats_list((1, x))[0] for x in range(800, 1400, 200)]
        processed = feat_extract(
            speech_inputs, truncation=True, max_length=2000, padding="longest", return_tensors="np"
        )
        input_values = processed.input_values

        self._check_zero_mean_unit_variance(input_values[0, :800])
        self._check_zero_mean_unit_variance(input_values[1, :1000])
        self._check_zero_mean_unit_variance(input_values[2])

        # make sure that if max_length > longest -> then pad to longest
        self.assertTrue(input_values.shape == (3, 1200))

    @require_torch
    def test_double_precision_pad(self):
        import torch

        feature_extractor = self.feature_extraction_class(**self.feat_extract_tester.prepare_feat_extract_dict())
        np_speech_inputs = np.random.rand(100).astype(np.float64)
        py_speech_inputs = np_speech_inputs.tolist()

        for inputs in [py_speech_inputs, np_speech_inputs]:
            np_processed = feature_extractor.pad([{"input_values": inputs}], return_tensors="np")
            self.assertTrue(np_processed.input_values.dtype == np.float32)
            pt_processed = feature_extractor.pad([{"input_values": inputs}], return_tensors="pt")
            self.assertTrue(pt_processed.input_values.dtype == torch.float32)

    @slow
    @require_torch
    def test_pretrained_checkpoints_are_set_correctly(self):
        # this test makes sure that models that are using
        # group norm don't have their feature extractor return the
        # attention_mask
        for model_id in WAV_2_VEC_2_PRETRAINED_MODEL_ARCHIVE_LIST:
            config = Wav2Vec2Config.from_pretrained(model_id)
            feat_extract = Wav2Vec2FeatureExtractor.from_pretrained(model_id)

            # only "layer" feature extraction norm should make use of
            # attention_mask
            self.assertEqual(feat_extract.return_attention_mask, config.feat_extract_norm == "layer")
5de2a6d5e Fix wav2vec2 is_batched check to include 2-D numpy arrays (#23223)
6f79d2644 Update quality tooling for formatting (#21480)
9b42c68f7 hertz is already per second (#21188)
9b468a7cd workaround documentation rendering bug (#21189)
331ea019d Remove unneded words from audio-related feature extractors (#19405)
afe5d42d8 Black preview (#17217)
088c1880b Big file_utils cleanup (#16396)
4975002df Reorganize file utils (#16264)

~~~

**Solver note**

~~~
The feature extractors already accept 2-D batches (#23223), so they aren't the cause. The error mixes a size-16 tensor with a size-16000 one, which could be a chunk size against a long sequence, so I'll look for chunked-attention models and try to reproduce it.


~~~

#### 4. bash

~~~
cd /testbed && grep -rln "chunk_size\|use_chunking" src/transformers/models --include=modeling_*.py | xargs grep -lE "use_chunking|self.chunk_size =|config.chunk_size[^_]"; grep -n "chunk" src/transformers/models/mega/*.py; git log --oneline -8 -- src/transformers/models/mega tests/models/mega
~~~

#### 5. bash

~~~
cd /testbed && sed -n 825,1240p src/transformers/models/mega/modeling_mega.py
~~~

#### 6. bash

~~~
cd /testbed && sed -n 1240,1720p src/transformers/models/mega/modeling_mega.py
~~~

**Result 4**

~~~
exit code 0, 1.3s
src/transformers/models/esm/modeling_esmfold.py
src/transformers/models/mega/modeling_mega.py
src/transformers/models/mega/configuration_mega.py:60:        use_chunking (`bool`, *optional*, defaults to `False`):
src/transformers/models/mega/configuration_mega.py:61:            Whether to chunk inputs for linear self-attention complexity (described as Mega-chunk in the paper)
src/transformers/models/mega/configuration_mega.py:62:        chunk_size (`int`, *optional*, defaults to -1):
src/transformers/models/mega/configuration_mega.py:63:            If `use_chunking` is set to `True`, determines the size of the chunks to apply to the input sequence. If
src/transformers/models/mega/configuration_mega.py:64:            chunking is used, input sequences must be padded to a multiple of `chunk_size`
src/transformers/models/mega/configuration_mega.py:159:        use_chunking=False,
src/transformers/models/mega/configuration_mega.py:160:        chunk_size=-1,
src/transformers/models/mega/configuration_mega.py:202:        self.use_chunking = use_chunking
src/transformers/models/mega/configuration_mega.py:203:        self.chunk_size = chunk_size
src/transformers/models/mega/convert_mega_original_pytorch_checkpoint_to_pytorch.py:158:        use_chunking=mega_original_args["mega_args"].encoder_chunk_size > 0,
src/transformers/models/mega/convert_mega_original_pytorch_checkpoint_to_pytorch.py:159:        chunk_size=mega_original_args["mega_args"].encoder_chunk_size,
src/transformers/models/mega/modeling_mega.py:121:        self.max_positions = self.config.max_positions if self.config.chunk_size < 0 else self.config.chunk_size
src/transformers/models/mega/modeling_mega.py:158:        self.max_positions = self.config.max_positions if self.config.chunk_size < 0 else self.config.chunk_size
src/transformers/models/mega/modeling_mega.py:178:        chunk_1, chunk_2 = torch.chunk(input, 2, dim=-1)
src/transformers/models/mega/modeling_mega.py:187:        return torch.cat([chunk_1 * cos - chunk_2 * sin, chunk_2 * cos + chunk_1 * sin], dim=1)
src/transformers/models/mega/modeling_mega.py:847:            # (batch_size X number of chunks X 1)
src/transformers/models/mega/modeling_mega.py:849:            # (batch_size X number of chunks X 1 X 1)
src/transformers/models/mega/modeling_mega.py:865:        # (batch_size X number of chunks X sequence_length X sequence_length)
src/transformers/models/mega/modeling_mega.py:892:        # (batch_size x number of chunks x chunk_size x chunk_size) if chunking
src/transformers/models/mega/modeling_mega.py:1040:            # when chunking is applied, the past states will be None at the end of the chunk, in
src/transformers/models/mega/modeling_mega.py:1048:            # if not chunking, store as-is
src/transformers/models/mega/modeling_mega.py:1049:            if not self.config.use_chunking:
src/transformers/models/mega/modeling_mega.py:1053:                curr_len = key.size(1) % self.config.chunk_size
src/transformers/models/mega/modeling_mega.py:1055:                    # if we're chunking and have reached the end of a chunk, wipe out the saved state
src/transformers/models/mega/modeling_mega.py:1063:        if not self.config.use_chunking:
src/transformers/models/mega/modeling_mega.py:1064:            # if we're not chunking, treat the entire sequence as one long chunk
src/transformers/models/mega/modeling_mega.py:1073:            # otherwise, split the sequences in the batch into `n_chunks` chunks of size `chunk_size`
src/transformers/models/mega/modeling_mega.py:1074:            if seq_len < self.config.chunk_size:
src/transformers/models/mega/modeling_mega.py:1077:                # (batch_size X sequence_length X dimension) -> (batch_size X n_chunks X chunk_size X dimension)
src/transformers/models/mega/modeling_mega.py:1078:                n_chunks = seq_len // self.config.chunk_size
src/transformers/models/mega/modeling_mega.py:1079:                query = query.reshape(bsz, n_chunks, self.config.chunk_size, self.config.shared_representation_size)
src/transformers/models/mega/modeling_mega.py:1081:            if ctx_len < self.config.chunk_size:
src/transformers/models/mega/modeling_mega.py:1087:                # (batch_size X sequence_length X dimension) -> (batch_size X n_chunks X chunk_size X dimension)
src/transformers/models/mega/modeling_mega.py:1088:                n_chunks = ctx_len // self.config.chunk_size
src/transformers/models/mega/modeling_mega.py:1089:                key = key.reshape(bsz, n_chunks, self.config.chunk_size, self.config.shared_representation_size)
src/transformers/models/mega/modeling_mega.py:1090:                value = value.reshape(bsz, n_chunks, self.config.chunk_size, self.config.intermediate_size)
src/transformers/models/mega/modeling_mega.py:1092:                    padding_mask = padding_mask.view(bsz, n_chunks, self.config.chunk_size)
src/transformers/models/mega/modeling_mega.py:1103:        # (batch_size x n_chunks x chunk_size x intermediate_size) -> (sequence_length X batch_size X intermediate_size)
src/transformers/models/mega/modeling_mega.py:1547:        if self.config.use_chunking and (sequence_length > self.config.chunk_size):
src/transformers/models/mega/modeling_mega.py:1548:            if sequence_length % self.config.chunk_size != 0:
src/transformers/models/mega/modeling_mega.py:1550:                    f"config.use_chunking is activated; input sequence length must be shorter than or a multiple of config.chunk_size\nreceived sequence length of {sequence_length} with chunk size {self.config.chunk_size}"
5ea2595ec Add warning for missing attention mask when pad tokens are detected (#25345)
bd90cda9a CI with `num_hidden_layers=2` 🚀🚀🚀 (#25266)
8e5d1619b Clean load keys (#24505)
695928e1e Tied params cleanup (#24211)
6397b7f00 Debug example code for MegaForCausalLM (#23382)
1933231a0 [MEGA] nit size test (#23028)
14d5b2b64 Fix `MegaModel` CI (#22652)
fa01127a6 update_pip_test_mapping (#22606)

~~~

#### 7. bash

~~~
cd /testbed && sed -n 40,740p tests/models/mega/test_modeling_mega.py
~~~

**Result 5**

~~~
exit code 0, 0.4s
        self.qk_bias = nn.Parameter(torch.Tensor(2, self.config.shared_representation_size))

        if self.config.relative_positional_bias == "simple":
            self.rel_pos_bias = MegaSimpleRelativePositionalBias(config)
        elif self.config.relative_positional_bias == "rotary":
            self.rel_pos_bias = MegaRotaryRelativePositionalBias(config)
        else:
            raise ValueError(f"Unknown relative positional bias: {self.config.relative_positional_bias}")

        self.softmax = nn.Softmax(dim=-1)
        self.attention_function = (
            self.softmax_attention if self.config.attention_activation == "softmax" else self.element_attention
        )

    def element_attention(self, query, key, padding_mask, causal_mask):
        """
        Apply element-wise attention via relu^2 or laplace. Same as original implementation but with standardized
        causal attention mask. Expects the Hugging Face standard attention mask paradigm: 1 for not masked, and 0 for
        masked.
        """
        seq_len = key.size(2)
        if padding_mask is not None:
            # (batch_size X number of chunks X 1)
            lengths = padding_mask.sum(-1, keepdim=True)
            # (batch_size X number of chunks X 1 X 1)
            lengths = lengths.clamp(min=1.0).unsqueeze(-1)
        else:
            lengths = seq_len

        if causal_mask is not None:
            lengths = causal_mask.sum(dim=-1, keepdim=True)

        # (sequence_length X sequence_length)
        bias = self.rel_pos_bias(seq_len)
        if seq_len != query.size(2):
            if query.size(2) != 1:
                raise ValueError("Size mismatch between Q and K in element attention")
            # (1 X sequence_length)
            bias = bias[-1:]

        # (batch_size X number of chunks X sequence_length X sequence_length)
        qk = torch.matmul(query, key.transpose(2, 3)) / lengths + bias

        attn_weights = ACT2FN[self.config.attention_activation](qk).type_as(qk)

        if padding_mask is not None:
            attn_weights = attn_weights * padding_mask.unsqueeze(2)

        if causal_mask is not None:
            attn_weights = attn_weights * causal_mask

        return attn_weights

    def softmax_attention(self, query, key, padding_mask, causal_mask):
        "Standard softmax self-attention, as in the original Transformer paper"
        seq_len = key.size(2)
        # (sequence_length X sequence_length)
        bias = self.rel_pos_bias(seq_len)
        if seq_len != query.size(2):
            if query.size(2) != 1:
                raise ValueError("Size mismatch between Q and K in softmax attention")
            # (1 X sequence_length)
            bias = bias[-1:]

        # scaled attention
        query = query * self.scaling

        # (batch_size x number of chunks x chunk_size x chunk_size) if chunking
        # (batch_size x 1 x sequence_length x sequence_length) otherwise
        qk = torch.matmul(query, key.transpose(2, 3)) + bias

        # apply causal mask (presumed to be 1/0 for not masked / masked)
        # additive, but convert to 0/-inf (which is not explicitly in the Mega source code)
        if causal_mask is not None:
            additive_causal_mask = torch.zeros_like(causal_mask, dtype=qk.dtype)
            additive_causal_mask = additive_causal_mask.masked_fill((1 - causal_mask).bool(), float("-inf"))
            qk = qk + additive_causal_mask

        if padding_mask is not None:
            # 1 for tokens which are *not masked*
            # 0 for tokens which are *masked*
            # replace masked tokens with -inf to make softmax ignore them
            # need to invert the padding mask to match what mega original did
            padding_mask = 1 - padding_mask
            padding_mask_all = padding_mask.all(dim=-1, keepdim=True)
            padding_mask = torch.logical_and(padding_mask, ~padding_mask_all)
            qk = qk.masked_fill(padding_mask.unsqueeze(2).to(torch.bool), float("-inf"))

        attn_weights = self.softmax(qk).type_as(qk)
        return attn_weights

    def forward(
        self,
        input,
        padding_mask: Optional[torch.Tensor] = None,
        causal_mask: Optional[torch.Tensor] = None,
        past_key_values: Optional[Tuple[torch.Tensor]] = None,
        output_attentions=False,
        use_cache=False,
    ):
        """
        Mega's self-attention block, which combines multi-headed EMA with traditional self-attention

        Args:
            input (`torch.Tensor` of shape `(sequence_length, batch_size, hidden_size)`):
                Hidden states to be updated by Mega's self-attention
            padding_mask (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
                Indicates which inputs are to be ignored due to padding, where elements are either 1 for *not masked*
                or 0 for *masked*
            causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):
                Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not
                masked* or 0 for *masked*
            past_key_values (`tuple(torch.Tensor)`, *optional*):
                The hidden states returned from the previous timestep during incremental decoding; expects that
                self-attention key, value, and EMA states are the first 3 entries in the tuple
            output_attentions (`bool`, default `False`):
                Whether to return self-attention weights
            use_cache (`bool`, default `False`):
                Whether to perfom incremental decoding; uses `past_key_values` as prior state, and returns the updated
                states for use in the next step

        Returns:
            `tuple(torch.FloatTensor)` containing various elements depending on configuration ([`MegaConfig`]) and
            inputs:
            - **hidden_states** (`torch.FloatTensor` of shape `(sequence_le
...[6268 characters omitted]...
  updated_self_value = None
                else:
                    updated_self_key = key
                    updated_self_value = value

        ctx_len = key.size(1)  # potentially differs from seq_len because of incremental decoding
        if not self.config.use_chunking:
            # if we're not chunking, treat the entire sequence as one long chunk
            # (batch_size X sequence_length X dimension) -> (batch_size X 1 X sequence_length X dimension)
            query = query.unsqueeze(1)
            key = key.unsqueeze(1)
            value = value.unsqueeze(1)
            if padding_mask is not None:
                # (batch_size X sequence_length) -> (batch_size X 1 X sequence_length)
                padding_mask = padding_mask.unsqueeze(1)
        else:
            # otherwise, split the sequences in the batch into `n_chunks` chunks of size `chunk_size`
            if seq_len < self.config.chunk_size:
                query = query.unsqueeze(1)
            else:
                # (batch_size X sequence_length X dimension) -> (batch_size X n_chunks X chunk_size X dimension)
                n_chunks = seq_len // self.config.chunk_size
                query = query.reshape(bsz, n_chunks, self.config.chunk_size, self.config.shared_representation_size)

            if ctx_len < self.config.chunk_size:
                key = key.unsqueeze(1)
                value = value.unsqueeze(1)
                if padding_mask is not None:
                    padding_mask = padding_mask.unsqueeze(1)
            else:
                # (batch_size X sequence_length X dimension) -> (batch_size X n_chunks X chunk_size X dimension)
                n_chunks = ctx_len // self.config.chunk_size
                key = key.reshape(bsz, n_chunks, self.config.chunk_size, self.config.shared_representation_size)
                value = value.reshape(bsz, n_chunks, self.config.chunk_size, self.config.intermediate_size)
                if padding_mask is not None:
                    padding_mask = padding_mask.view(bsz, n_chunks, self.config.chunk_size)

        # this is in the original Mega implementation to work around fork/join parallelism not supporting optional types
        if padding_mask is not None and padding_mask.dim() == 0:
            padding_mask = None

        attn_weights = self.attention_function(query, key, padding_mask=padding_mask, causal_mask=causal_mask)

        value = self.hidden_dropout(value, batch_first=True)
        kernel = self.attention_dropout(attn_weights)

        # (batch_size x n_chunks x chunk_size x intermediate_size) -> (sequence_length X batch_size X intermediate_size)
        weighted_self_output = (
            torch.matmul(kernel, value).view(bsz, seq_len, self.config.intermediate_size).transpose(0, 1)
        )

        # (sequence_length X batch_size X intermediate_size) -> (sequence_length X batch_size X hidden_size)
        weighted_self_output = self.activation(intermediate_state + self.h_proj(weighted_self_output * attention_gate))
        weighted_self_output = self.dropout(weighted_self_output)
        # (sequence_length X batch_size X hidden_size)
        out = torch.addcmul(residual, residual_weight, weighted_self_output - residual)

        if not self.config.normalize_before_mega:
            out = self.norm(out)

        return_values = (out, attn_weights) if output_attentions else (out,)

        if self.config.is_decoder:
            return_values = return_values + (updated_self_key, updated_self_value, updated_ema_state)

        return return_values


class MegaNormalizedFeedForwardNetwork(nn.Module):
    """
    Normalized feed-forward network used in Mega blocks. Left as-is from original Mega repo aside from retrieving args
    from Hugging Face config
    """

    def __init__(self, config: MegaConfig):
        super().__init__()

        self.config = config
        self.hidden_dim = config.nffn_hidden_size
        self.act_fn = config.activation
        self.activation = ACT2FN[config.activation]

        self.dropout = MegaDropout(self.config.dropout_prob, is_featurewise=self.config.use_feature_dropout)
        self.hidden_dropout = MegaDropout(
            self.config.nffn_activation_dropout_prob, is_featurewise=self.config.use_feature_dropout
        )

        self.prenorm = self.config.normalize_before_ffn
        self.norm = MegaSequenceNorm(
            self.config.normalization_type, self.config.hidden_size, affine=self.config.norm_affine
        )

        self.fc1 = nn.Linear(self.config.hidden_size, self.config.nffn_hidden_size)
        self.fc2 = nn.Linear(self.config.nffn_hidden_size, self.config.hidden_size)

    def forward(self, inputs):
        residual = inputs

        if self.prenorm:
            inputs = self.norm(inputs)

        hidden = self.activation(self.fc1(inputs))
        hidden = self.hidden_dropout(hidden)
        output = self.fc2(hidden)
        output = self.dropout(output)
        output = output + residual

        if not self.prenorm:
            output = self.norm(output)

        return output


class MegaBlock(nn.Module):
    def __init__(self, config: MegaConfig):
        super().__init__()
        self.seq_len_dim = 1
        self.mega_layer = MegaMovingAverageGatedAttention(config)
        self.nffn = MegaNormalizedFeedForwardNetwork(config) if config.use_normalized_ffn else None
        self.is_decoder = config.is_decoder
        self.add_cross_attention = config.add_cross_attention
        if self.add_cross_attention:
            if not self.is_decoder:
                raise ValueError(f"{self} should be used as a decoder model if cross attention is added")
            self.cross_attn = MegaGatedCrossAttention(config)
        else:
            self.cross_attn = None

    def forward(
        self,
        hidden_states: torch.Tensor,
        attention_mask: Optional[torch.LongTensor] = None,
        causal_mask: Optional[torch.LongTensor] = None,
        encoder_hidden_states: Optional[torch.FloatTensor] = None,
        encoder_attention_mask: Optional[torch.FloatTensor] = None,
        past_key_value: Optional[Tuple[torch.FloatTensor]] = None,
        output_attentions: Optional[bool] = False,
        use_cache: bool = False,
    ) -> Tuple[torch.Tensor]:
        """
        A single Mega layer: either encoder or decoder, with optional cross-attention and optional normalized
        feed-forward layer

        Args:
            hidden_states (`torch.Tensor` of shape `(target_sequence_length, batch_size, hidden_size)`):
                Hidden states to be updated by the Mega block
            attention_mask (`torch.LongTensor` of shape `(batch_size, target_sequence_length)`, *optional*):
                Indicates which entries in the self/target sequence are to be ignored (mostly due to padding), where
                elements are either 1 for *not masked* or 0 for *masked*. Causal attention is enforced internally.
            causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):
                Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not
                masked* or 0 for *masked*
            encoder_hidden_states (`torch.Tensor`, of shape `(source_sequence_length, batch_size, hidden_size)`, *optional*):
                Encoder hidden states to be used for cross-attention (and required for encoder-decoder model setup)
            encoder_attention_mask (`torch.LongTensor` of shape `(batch_size, source_sequence_length)`, *optional*):
                Indicates which entries in the cross/source sequence are to be ignored (mostly due to padding), where
                elements are either 1 for *not masked* or 0 for *masked*.
            past_key_value (`tuple(torch.Tensor)`, *optional*):
                The hidden states returned from the previous timestep during incremental decoding; expects that
                self-attention key, value, and EMA states are the first 3 entries in the tuple, and (if doing
                cross-attention) cross-attention key and value are the last 2 entries in the tuple
            output_attentions (`bool`, default `False`):
                Whether to return self-attention weights
            use_cache (`bool`, default `False`):
                Whether to perfom incremental decoding; uses `past_key_value` as prior state, and returns the updated
                states for use in the next step

        Returns:
            `tuple(torch.FloatTensor)` containing various elements depending on configuration ([`MegaConfig`]) and
            inputs:
            - **hidden_states** (`torch.FloatTensor` of shape `(target_sequence_length, batch_size, hidden_size)`) --
              Hidden states from target sequence updated by Mega
            - **self_attn_weights** (*optional*, returned when `output_attentions=True`) `torch.FloatTensor` of shape
              `(batch_size, 1, target_sequence_length, target_sequence_length)` -- The self-attention weights
              corresponding to how each token in the input sequence attends to every other token
            - **cross_attn_weights** (*optional*, returned when `output_attentions=True` and
              `config.add_cross_attention=True`) `torch.FloatTensor` of shape `(batch_size, source_sequence_length,
              target_sequence_length)` -- Pairwise cross-attention weights between every entry in the source sequence
              and target sequence
            - **self_key** (*optional*, returned when `use_cache=True`) `torch.FloatTensor` of shape `(batch_size,
              sequence_length, config.shared_representation_size)` -- The self-attention key state for use in the next
              step of incremental decoding
            - **self_value** (*optional*, returned when `use_cache=True`) `torch.FloatTensor` of shape `(batch_size,
              sequence_length, config.hidden_size)` -- The self-attention value state for use in the next step of

~~~

**Result 6**

~~~
exit code 0, 0.4s
              sequence_length, config.hidden_size)` -- The self-attention value state for use in the next step of
              incremental decoding
            - **self_ema_state** (*optional*, returned when `use_cache=True`) `torch.FloatTensor` of shape
              `(batch_size, config.ndim)` The incremental EMA state for use in the next step of incremental decoding.
            - **cross_key** (*optional*, returned when `use_cache=True` and `config.is_decoder=True`)
              `torch.FloatTensor` of shape `(batch_size, source_sequence_length, config.shared_representation_size)` --
              The cross-attention key state for use in the next step of incremental decoding
            - **cross_value** (*optional*, returned when `use_cache=True` and `config.is_decoder=True`)
              `torch.FloatTensor` of shape `(batch_size, source_sequence_length, config.hidden_size)` -- The
              cross-attention value state for use in the next step of incremental decoding
        """

        # incremental decoding in the MegaMultiDimensionDampedEma module requires that the attention mask has the same
        # sequence length as the input tensor; if we're caching incremental states, we assume the input
        # sequence length is 1 (Mega will break otherwise), so we take the padding mask for the final
        # token in the input (mask is received as [batch X sequence length])
        if use_cache and (past_key_value is not None) and (attention_mask is not None):
            mega_padding_mask = attention_mask[:, -1].unsqueeze(-1)
        else:
            mega_padding_mask = attention_mask

        mega_outputs = self.mega_layer(
            input=hidden_states,
            padding_mask=mega_padding_mask,
            causal_mask=causal_mask,
            past_key_values=past_key_value,
            output_attentions=output_attentions,
            use_cache=use_cache,
        )

        new_hidden_states = mega_outputs[0]
        self_key, self_value, self_ema_state = mega_outputs[-3:] if use_cache else (None, None, None)
        self_attention_weights = mega_outputs[1] if output_attentions else None

        # optional cross attention
        if self.cross_attn is not None:
            if encoder_hidden_states is None:
                raise ValueError("Requested cross-attention without providing encoder hidden states")

            cross_attn_outputs = self.cross_attn(
                query=new_hidden_states,
                key=encoder_hidden_states,
                value=encoder_hidden_states,
                key_padding_mask=encoder_attention_mask,
                past_key_values=past_key_value,
                output_attentions=output_attentions,
                use_cache=use_cache,
            )

            # update the hidden state from cross attention
            new_hidden_states = cross_attn_outputs[0]
            # store cross-attention k/v if caching
            cross_key, cross_value = cross_attn_outputs[-2:] if use_cache else (None, None)
            cross_attention_weights = cross_attn_outputs[1] if output_attentions else None

        # optional NFFN follows cross attention
        if self.nffn is not None:
            new_hidden_states = self.nffn(new_hidden_states)

        outs = (new_hidden_states,)
        if output_attentions:
            outs = outs + (self_attention_weights,)
            if self.cross_attn is not None:
                outs = outs + (cross_attention_weights,)

        if use_cache:
            new_key_values = (
                self_key,
                self_value,
                self_ema_state,
            )
            if self.cross_attn is not None:
                new_key_values = new_key_values + (cross_key, cross_value)

            outs = outs + (new_key_values,)

        return outs


# copied from transformers.models.roberta.modeling_roberta.RobertaPooler with Roberta->Mega
class MegaPooler(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.dense = nn.Linear(config.hidden_size, config.hidden_size)
        self.activation = nn.Tanh()

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        # We "pool" the model by simply taking the hidden state corresponding
        # to the first token.
        first_token_tensor = hidden_states[:, 0]
        pooled_output = self.dense(first_token_tensor)
        pooled_output = self.activation(pooled_output)
        return pooled_output


class MegaPreTrainedModel(PreTrainedModel):
    """
    An abstract class to handle weights initialization and a simple interface for downloading and loading pretrained
    models.
    """

    config_class = MegaConfig
    base_model_prefix = "mega"
    supports_gradient_checkpointing = False
    _no_split_modules = []

    def _init_weights(self, module):
        """Initialize the weights"""
        if isinstance(module, MegaMultiDimensionDampedEma):
            with torch.no_grad():
                # delta & alpha
                nn.init.normal_(module.damping_factor, mean=0.0, std=self.config.ema_delta_alpha_range)
                nn.init.normal_(module.decay_factor, mean=0.0, std=self.config.ema_delta_alpha_range)
                # beta [1, -1, 1, -1, ...] seems more stable.
                val = torch.ones(self.config.ema_projection_size, 1)
                if self.config.ema_projection_size > 1:
                    idx = torch.tensor(list(range(1, self.config.ema_projection_size, 2)))
                    val.index_fill_(0, idx, -1.0)
                module.ema_expansion_matrix.normal_(mean=0.0, std=self.config.ema_beta_range).add_(val)
                # gamma & omega
                nn.init.normal_(module.kernel_projection_matrix, mean=0.0, std=self.config.ema_gamma_omega_range)
                nn.init.normal_(module.residual_weight, mean=0.0, std=self.config.ema_gamma_omega_range)
        elif isinstance(module, MegaSimpleRelativePositionalBias):
            nn.init.normal_(module.rel_pos_bias, mean=0.0,
...[8865 characters omitted]...
      `past_key_values`).
        """

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if input_ids is not None and inputs_embeds is not None:
            raise ValueError("You cannot specify both input_ids and inputs_embeds at the same time")
        elif input_ids is not None:
            self.warn_if_padding_and_no_attention_mask(input_ids, attention_mask)
            input_shape = input_ids.size()
            device = input_ids.device
        elif inputs_embeds is not None:
            input_shape = inputs_embeds.size()[:-1]
            device = inputs_embeds.device
        else:
            raise ValueError("You have to specify either input_ids or inputs_embeds")

        batch_size, sequence_length = input_shape

        if self.config.use_chunking and (sequence_length > self.config.chunk_size):
            if sequence_length % self.config.chunk_size != 0:
                raise ValueError(
                    f"config.use_chunking is activated; input sequence length must be shorter than or a multiple of config.chunk_size\nreceived sequence length of {sequence_length} with chunk size {self.config.chunk_size}"
                )

        if self.config.is_decoder:
            use_cache = use_cache if use_cache is not None else self.config.use_cache

            # Mega expects the causal mask to be a 2D square matrix of (from) x (to) over the input sequence length
            # the HF utility function generates a 3D causal mask which includes batch size, so we'll create a dummy
            # mask with the correct device and all ones
            temp_mask_for_extension = torch.ones((1, sequence_length), dtype=torch.long, device=device)
            causal_mask = self.create_extended_attention_mask_for_decoder(input_shape, temp_mask_for_extension)

            # get rid of batch dimension in the generated mask; result is (sequence_length X sequence_length)
            causal_mask = causal_mask.squeeze(0)
        else:
            use_cache = False
            causal_mask = None

        # if using cache, make sure we have a tuple of tuples which matches the length of our hidden layers
        if (past_key_values is not None) and (len(past_key_values) != self.config.num_hidden_layers):
            raise ValueError(
                f"Received past key/value cache with size mismatch; expected {self.config.num_hidden_layers}, received {len(past_key_values)}"
            )

        # get embeddings (batch X sequence length X embed dim)
        embedding_output = self.embedding_layer(
            input_ids=input_ids, token_type_ids=token_type_ids, inputs_embeds=inputs_embeds
        )

        # transpose for Mega --> (seq len X batch X embed dim)
        hidden_states = embedding_output.transpose(0, 1)

        # we expect encoder hidden states to also have batch first in line
        # with typical Hugging Face behavior (which is also how we return them)
        # Mega expects sequence length first, so do the same transpose here
        if encoder_hidden_states is not None:
            encoder_hidden_states = encoder_hidden_states.transpose(0, 1)

        # pass through mega layers
        all_hidden_states = (embedding_output,) if output_hidden_states else None
        all_self_attentions = () if output_attentions else None
        all_cross_attentions = () if output_attentions and self.config.add_cross_attention else None
        next_decoder_cache = () if use_cache else None
        for i, mega_layer in enumerate(self.layers):
            current_decoder_cache = past_key_values[i] if past_key_values is not None else None
            mega_outputs = mega_layer(
                hidden_states=hidden_states,
                attention_mask=attention_mask,
                causal_mask=causal_mask,
                encoder_hidden_states=encoder_hidden_states,
                encoder_attention_mask=encoder_attention_mask,
                past_key_value=current_decoder_cache,
                output_attentions=output_attentions,
                use_cache=use_cache,
            )

            hidden_states = mega_outputs[0]
            if output_hidden_states:
                # store layer-wise hidden states in the way that the user expects
                # (seq len X batch X embed dim) --> (batch X seq len X embed dim)
                all_hidden_states += (hidden_states.transpose(0, 1),)
            if output_attentions:
                self_attn_weights = mega_outputs[1]
                all_self_attentions += (self_attn_weights,)
                if self.config.add_cross_attention:
                    cross_attn_weights = mega_outputs[2]
                    all_cross_attentions += (cross_attn_weights,)
            if use_cache:
                updated_cache = mega_outputs[-1]
                next_decoder_cache += (updated_cache,)

        # transpose final hidden states
        hidden_states = hidden_states.transpose(0, 1)

        # optional pooling layer
        pooled_output = self.pooler(hidden_states) if self.pooler is not None else None

        if not return_dict:
            return (hidden_states, pooled_output) + (
                all_hidden_states,
                next_decoder_cache,
                all_self_attentions,
                all_cross_attentions,
            )

        return BaseModelOutputWithPoolingAndCrossAttentions(
            last_hidden_state=hidden_states,
            pooler_output=pooled_output,
            past_key_values=next_decoder_cache,
            hidden_states=all_hidden_states,
            attentions=all_self_attentions,
            cross_attentions=all_cross_attentions,
        )


@add_start_docstrings(
    """MEGA Model with a `language modeling` head on top for CLM fine-tuning.""", MEGA_START_DOCSTRING
)
class MegaForCausalLM(MegaPreTrainedModel):
    _tied_weights_keys = ["lm_head.weight"]

    def __init__(self, config: MegaConfig):
        super().__init__(config)

        if not config.is_decoder:
            logger.warning("If you want to use `MegaForCausalLM` as a standalone, add `is_decoder=True.`")

        self.mega = MegaModel(config, add_pooling_layer=False)

        if config.add_lm_hidden_dense_layer:
            self.dense = nn.Linear(config.hidden_size, config.hidden_size)
            self.hidden_activation = nn.Tanh()
        else:
            self.dense = None
            self.hidden_activation = None

        self.lm_head = nn.Linear(config.hidden_size, config.vocab_size)

        # Initialize weights and apply final processing
        self.post_init()

    def get_output_embeddings(self):
        return self.lm_head

    def set_output_embeddings(self, new_embeddings):
        self.lm_head = new_embeddings

    @add_start_docstrings_to_model_forward(MEGA_INPUTS_DOCSTRING.format("batch_size, sequence_length"))
    @replace_return_docstrings(output_type=CausalLMOutputWithCrossAttentions, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids: Optional[torch.LongTensor] = None,
        attention_mask: Optional[torch.FloatTensor] = None,
        token_type_ids: Optional[torch.LongTensor] = None,
        inputs_embeds: Optional[torch.FloatTensor] = None,
        encoder_hidden_states: Optional[torch.FloatTensor] = None,
        encoder_attention_mask: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.LongTensor] = None,
        past_key_values: Tuple[Tuple[torch.FloatTensor]] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple[torch.Tensor], CausalLMOutputWithCrossAttentions]:
        r"""
        encoder_hidden_states  (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`, *optional*):
            Sequence of hidden-states at the output of the last layer of the encoder. Used in the cross-attention if
            the model is configured as a decoder.
        encoder_attention_mask (`torch.FloatTensor` of shape `(batch_size, sequence_length)`, *optional*):
            Mask to avoid performing attention on the padding token indices of the encoder input. This mask is used in
            the cross-attention if the model is configured as a decoder. Mask values selected in `[0, 1]`:

            - 1 for tokens that are **not masked**,
            - 0 for tokens that are **masked**.

        labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
            Labels for computing the left-to-right language modeling loss (next word prediction). Indices should be in
            `[-100, 0, ..., config.vocab_size]` (see `input_ids` docstring) Tokens with indices set to `-100` are
            ignored (masked), the loss is only computed for the tokens with labels in `[0, ..., config.vocab_size]`
        past_key_values (`tuple(tuple(torch.FloatTensor))` of length `config.n_layers` with each tuple having 4 tensors of shape `(batch_size, num_heads, sequence_length - 1, embed_size_per_head)`):
            Contains precomputed key and value hidden states of the attention blocks. Can be used to speed up decoding.

            If `past_key_values` are used, the user can optionally input only the last `decoder_input_ids` (those that
            don't have their past key value states given to this model) of shape `(batch_size, 1)` instead of all
            `decoder_input_ids` of shape `(batch_size, sequence_length)`.
        use_cache (`bool`, *optional*):
            If set to `True`, `past_key_values` key value states are returned and can be used to speed up decoding (see
            `past_key_values`).

        Returns:


~~~

**Result 7**

~~~
exit code 0, 0.5s
    from transformers.models.mega.modeling_mega import MEGA_PRETRAINED_MODEL_ARCHIVE_LIST


class MegaModelTester:
    def __init__(
        self,
        parent,
        batch_size=13,
        seq_length=7,
        is_training=True,
        use_input_mask=True,
        use_labels=True,
        vocab_size=99,
        hidden_size=32,
        num_hidden_layers=2,
        intermediate_size=37,
        hidden_dropout_prob=0.1,
        attention_probs_dropout_prob=0.1,
        max_positions=1024,
        bidirectional=False,  # needed for decoding, and can't modify common generation tests; test separately by overriding
        ema_projection_size=16,
        shared_representation_size=64,
        use_chunking=False,
        chunk_size=32,
        attention_activation="softmax",
        use_normalized_ffn=True,
        nffn_hidden_size=24,
        add_token_type_embeddings=True,
        type_vocab_size=2,
        type_sequence_label_size=2,
        initializer_range=0.02,
        num_labels=3,
        num_choices=4,
        scope=None,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.seq_length = seq_length
        self.is_training = is_training
        self.use_input_mask = use_input_mask
        self.add_token_type_embeddings = add_token_type_embeddings
        self.use_labels = use_labels
        self.vocab_size = vocab_size
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_hidden_layers
        self.intermediate_size = intermediate_size
        self.hidden_dropout_prob = hidden_dropout_prob
        self.attention_probs_dropout_prob = attention_probs_dropout_prob
        self.max_positions = max_positions
        self.bidirectional = bidirectional
        self.ema_projection_size = ema_projection_size
        self.shared_representation_size = shared_representation_size
        self.use_chunking = use_chunking
        self.chunk_size = chunk_size
        self.attention_activation = attention_activation
        self.use_normalized_ffn = use_normalized_ffn
        self.nffn_hidden_size = nffn_hidden_size
        self.type_vocab_size = type_vocab_size
        self.type_sequence_label_size = type_sequence_label_size
        self.initializer_range = initializer_range
        self.num_labels = num_labels
        self.num_choices = num_choices
        self.scope = scope
        self.num_attention_heads = 1

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

        input_mask = None
        if self.use_input_mask:
            input_mask = random_attention_mask([self.batch_size, self.seq_length])

        token_type_ids = None
        if self.add_token_type_embeddings:
            token_type_ids = ids_tensor([self.batch_size, self.seq_length], self.type_vocab_size)

        sequence_labels = None
        token_labels = None
        choice_labels = None
        if self.use_labels:
            sequence_labels = ids_tensor([self.batch_size], self.type_sequence_label_size)
            token_labels = ids_tensor([self.batch_size, self.seq_length], self.num_labels)
            choice_labels = ids_tensor([self.batch_size], self.num_choices)

        config = self.get_config()

        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels

    def get_config(self):
        return MegaConfig(
            vocab_size=self.vocab_size,
            hidden_size=self.hidden_size,
            num_hidden_layers=self.num_hidden_layers,
            intermediate_size=self.intermediate_size,
            hidden_dropout_prob=self.hidden_dropout_prob,
            attention_probs_dropout_prob=self.attention_probs_dropout_prob,
            type_vocab_size=self.type_vocab_size,
            initializer_range=self.initializer_range,
            # added args
            add_token_type_embeddings=self.add_token_type_embeddings,
            max_positions=self.max_positions,
            bidirectional=self.bidirectional,
            ema_projection_size=self.ema_projection_size,
            shared_representation_size=self.shared_representation_size,
            use_chunking=self.use_chunking,
            chunk_size=self.chunk_size,
            attention_activation=self.attention_activation,
            use_normalized_ffn=self.use_normalized_ffn,
            nffn_hidden_size=self.nffn_hidden_size,
        )

    def get_pipeline_config(self):
        config = self.get_config()
        config.vocab_size = 300
        return config

    def prepare_config_and_inputs_for_decoder(self):
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
        ) = self.prepare_config_and_inputs()

        config.is_decoder = True
        config.bidirectional = False
        encoder_hidden_states = floats_tensor([self.batch_size, self.seq_length, self.hidden_size])
        encoder_attention_mask = ids_tensor([self.batch_size, self.seq_length], vocab_size=2)

        return (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
            encoder_hidden_states,
            encoder_attention_mask,
        )

    def create_and_check_model(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = MegaModel(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)
        result = model(input_ids, token_type_ids=token_type_ids)
        result = model(input_ids)

        self.parent.assertEqual(result.last_hidden_state.shape, (self.batch_size, self.seq_length, self.hidden_size))
        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, s
...[10730 characters omitted]...
lTesterMixin, GenerationTesterMixin, PipelineTesterMixin, unittest.TestCase):
    all_model_classes = (
        (
            MegaForCausalLM,
            MegaForMaskedLM,
            MegaModel,
            MegaForSequenceClassification,
            MegaForTokenClassification,
            MegaForMultipleChoice,
            MegaForQuestionAnswering,
        )
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (MegaForCausalLM,) if is_torch_available() else ()
    pipeline_model_mapping = (
        {
            "feature-extraction": MegaModel,
            "fill-mask": MegaForMaskedLM,
            "question-answering": MegaForQuestionAnswering,
            "text-classification": MegaForSequenceClassification,
            "text-generation": MegaForCausalLM,
            "token-classification": MegaForTokenClassification,
            "zero-shot": MegaForSequenceClassification,
        }
        if is_torch_available()
        else {}
    )

    fx_compatible = False
    test_head_masking = False
    test_pruning = False

    def setUp(self):
        self.model_tester = MegaModelTester(self)
        self.config_tester = ConfigTester(self, config_class=MegaConfig, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_model_as_decoder(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs_for_decoder()
        self.model_tester.create_and_check_model_as_decoder(*config_and_inputs)

    def test_model_as_decoder_with_default_input_mask(self):
        # This regression test was failing with PyTorch < 1.3
        (
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
            encoder_hidden_states,
            encoder_attention_mask,
        ) = self.model_tester.prepare_config_and_inputs_for_decoder()

        input_mask = None

        self.model_tester.create_and_check_model_as_decoder(
            config,
            input_ids,
            token_type_ids,
            input_mask,
            sequence_labels,
            token_labels,
            choice_labels,
            encoder_hidden_states,
            encoder_attention_mask,
        )

    def test_for_causal_lm(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs_for_decoder()
        self.model_tester.create_and_check_for_causal_lm(*config_and_inputs)

    def test_decoder_model_past_with_large_inputs(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs_for_decoder()
        self.model_tester.create_and_check_decoder_model_past_large_inputs(*config_and_inputs)

    def test_for_masked_lm(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_masked_lm(*config_and_inputs)

    def test_for_token_classification(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_token_classification(*config_and_inputs)

    def test_for_multiple_choice(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_multiple_choice(*config_and_inputs)

    def test_for_question_answering(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_question_answering(*config_and_inputs)

    def test_for_bidirectionality(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_bidirectionality(*config_and_inputs)

    def test_for_chunking_shorter_sequence(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_chunking_shorter_sequence(*config_and_inputs)

    def test_for_chunking_longer_sequence(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_chunking_longer_sequence(*config_and_inputs)

    def test_for_laplace_attention(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_laplace_self_attention(*config_and_inputs)

    def test_for_relu2_attention(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_relu2_self_attention(*config_and_inputs)

    def test_for_sequence_length_beyond_max_positions(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.check_sequence_length_beyond_max_positions(*config_and_inputs)

    def test_generate_fp16(self):
        config, input_ids, _, attention_mask, *_ = self.model_tester.prepare_config_and_inputs_for_decoder()
        # attention_mask = torch.LongTensor(input_ids.ne(1)).to(torch_device)
        model = MegaForCausalLM(config).eval().to(torch_device)
        if torch_device == "cuda":
            model.half()
        model.generate(input_ids, attention_mask=attention_mask)
        model.generate(num_beams=4, do_sample=True, early_stopping=False, num_return_sequences=3)

    def test_sequence_classification_model(self):
        config, input_ids, _, attention_mask, *_ = self.model_tester.prepare_config_and_inputs()
        config.num_labels = self.model_tester.num_labels
        sequence_labels = ids_tensor([self.model_tester.batch_size], self.model_tester.type_sequence_label_size)
        model = MegaForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask, labels=sequence_labels)
        self.assertEqual(result.logits.shape, (self.model_tester.batch_size, self.model_tester.num_labels))

    def test_sequence_classification_model_for_multi_label(self):
        config, input_ids, _, attention_mask, *_ = self.model_tester.prepare_config_and_inputs()
        config.num_labels = self.model_tester.num_labels
        config.problem_type = "multi_label_classification"
        sequence_labels = ids_tensor(
            [self.model_tester.batch_size, config.num_labels], self.model_tester.type_sequence_label_size
        ).to(torch.float)
        model = MegaForSequenceClassification(config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=attention_mask, labels=sequence_labels)
        self.assertEqual(result.logits.shape, (self.model_tester.batch_size, self.model_tester.num_labels))

    @slow
    def test_model_from_pretrained(self):
        for model_name in MEGA_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = MegaModel.from_pretrained(model_name)
            self.assertIsNotNone(model)

    @unittest.skip(reason="Does not work on the tiny model as we keep hitting edge cases.")
    def test_cpu_offload(self):
        super().test_cpu_offload()

    @unittest.skip(reason="Does not work on the tiny model as we keep hitting edge cases.")
    def test_disk_offload(self):
        super().test_disk_offload()

    @unittest.skip(reason="Does not work on the tiny model as we keep hitting edge cases.")
    def test_model_parallelism(self):
        super().test_model_parallelism()

    @unittest.skip(
        reason=(
            "Calling `self.attention_function` in `MegaMovingAverageGatedAttention.forward` changes the submodules on "
            "device 1 to device 0 (also changes `requires_grad`). No idea how this could happen for now."
        )
    )
    def test_multi_gpu_data_parallel_forward(self):
        super().test_multi_gpu_data_parallel_forward()

    @unittest.skip(reason="Tracing of the dynamically computed `MegaMultiDimensionDampedEma._kernel` doesn't work.")
    def test_torchscript_simple(self):
        super().test_torchscript_simple()

    @unittest.skip(reason="Tracing of the dynamically computed `MegaMultiDimensionDampedEma._kernel` doesn't work.")
    def test_torchscript_output_hidden_state(self):
        super().test_torchscript_output_hidden_state()

    @unittest.skip(reason="Tracing of the dynamically computed `MegaMultiDimensionDampedEma._kernel` doesn't work.")
    def test_torchscript_output_attentions(self):
        super().test_torchscript_output_attentions()


@require_torch
class MegaModelIntegrationTest(TestCasePlus):
    @slow
    def test_inference_masked_lm(self):
        model = MegaForMaskedLM.from_pretrained("mnaylor/mega-base-wikitext")

        input_ids = torch.tensor([[0, 31414, 232, 328, 740, 1140, 12695, 69, 46078, 1588, 2]])
        with torch.no_grad():
            output = model(input_ids)[0]
        expected_shape = torch.Size((1, 11, 50265))
        self.assertEqual(output.shape, expected_shape)
        # compare the actual values for a slice.
        expected_slice = torch.tensor(
            [[[67.8389, 10.1470, -32.7148], [-11.1655, 29.1152, 23.1304], [-3.8015, 66.0397, 29.6733]]]
        )

        self.assertTrue(torch.allclose(output[:, :3, :3], expected_slice, atol=1e-4))

    @slow
    def test_inference_no_head(self):
        model = MegaModel.from_pretrained("mnaylor/mega-base-wikitext")

        input_ids = torch.tensor([[0, 31414, 232, 328, 740, 1140, 12695, 69, 46078, 1588, 2]])
        with torch.no_grad():
            output = model(input_ids)[0]
        expected_shape = torch.Size((1, 11, 128))
        self.assertEqual(output.shape, expected_shape)
        # compare the actual values for a slice. taken from output[:, :3, :3]
        expected_slice = torch.tensor(
            [[[1.1767, -0.6349, 2.8494], [-0.5109, -0.7745, 1.9495], [-0.3287, -0.2111, 3.3367]]]
        )

        self.assertTrue(torch.allclose(output[:, :3, :3], expected_slice, atol=1e-4))

~~~

**Solver note**

~~~
In Mega the causal mask stays (seq_len, seq_len) while the query, key, value and padding masks get chunked. Next I'll check that this reproduces the issue's exact error message and read the truncated part of the output.


~~~

#### 8. bash (JSON string)

~~~
"cd /testbed && cat > /tmp/repro.py <<'E'\nimport torch, traceback\nfrom transformers import MegaConfig, MegaForCausalLM\nc=MegaConfig(vocab_size=50,hidden_size=8,num_hidden_layers=1,intermediate_size=8,ema_projection_size=2,shared_representation_size=8,nffn_hidden_size=8,is_decoder=True,bidirectional=False,use_chunking=True,chunk_size=16,max_positions=16000)\nm=MegaForCausalLM(c).eval()\nfor n in (8,16,32,16000):\n  for lab in (False,True):\n    ids=torch.randint(3,50,(1,n))\n    try: \n        with torch.no_grad(): o=m(ids,attention_mask=torch.ones_like(ids),labels=ids if lab else None)\n        print(n,lab,'ok',o.logits.shape)\n    except Exception as e: print(n,lab,type(e).__name__,e)\nE\npython /tmp/repro.py 2>&1 | grep -v Warn; rm /tmp/repro.py"
~~~

#### 9. bash

~~~
cd /testbed && sed -n 955,1062p src/transformers/models/mega/modeling_mega.py
~~~

#### 10. bash

~~~
cd /testbed && sed -n 195,480p tests/models/mega/test_modeling_mega.py
~~~

#### 11. bash

~~~
cd /testbed && sed -n 108,225p src/transformers/models/mega/modeling_mega.py; sed -n 355,540p src/transformers/models/mega/modeling_mega.py
~~~

**Result 8**

~~~
exit code 0, 98.9s
  torch.utils._pytree._register_pytree_node(
2026-12-23 08:32:32.164676: E tensorflow/compiler/xla/stream_executor/cuda/cuda_dnn.cc:9342] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 08:32:32.169200: E tensorflow/compiler/xla/stream_executor/cuda/cuda_fft.cc:609] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 08:32:32.172626: E tensorflow/compiler/xla/stream_executor/cuda/cuda_blas.cc:1518] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
  torch.utils._pytree._register_pytree_node(
8 False ok torch.Size([1, 8, 50])
8 True ok torch.Size([1, 8, 50])
16 False ok torch.Size([1, 16, 50])
16 True ok torch.Size([1, 16, 50])
32 False RuntimeError The size of tensor a (16) must match the size of tensor b (32) at non-singleton dimension 3
32 True RuntimeError The size of tensor a (16) must match the size of tensor b (32) at non-singleton dimension 3
16000 False RuntimeError The size of tensor a (16) must match the size of tensor b (16000) at non-singleton dimension 3
16000 True RuntimeError The size of tensor a (16) must match the size of tensor b (16000) at non-singleton dimension 3

~~~

**Result 9**

~~~
exit code 0, 0.6s
              sequence_length, config.shared_representation_size)` -- The self-attention key state for use in the next
              step of incremental decoding
            - **self_value** (*optional*, returned when `use_cache=True`) `torch.FloatTensor` of shape `(batch_size,
              sequence_length, config.hidden_size)` -- The self-attention value state for use in the next step of
              incremental decoding
            - **self_ema_state** (*optional*, returned when `use_cache=True`) `torch.FloatTensor` of shape
              `(batch_size, config.ndim)` The incremental EMA state for use in the next step of incremental decoding.
        """

        seq_len, bsz, embed_dim = input.size()
        if embed_dim != self.config.hidden_size:
            raise ValueError(f"Input embedding dimension should be {self.config.hidden_size}; received {embed_dim}")

        # store inputs for residual connection and handle pre-norm if requested
        residual = input
        if self.config.normalize_before_mega:
            input = self.norm(input)

        # (sequence_length X batch_size X hidden_size) -> (sequence_length X batch_size X intermediate_size)
        value = self.activation(self.v_proj(input))

        # unpack the incremental state if provided
        # assumed to be (self K, self V, self EMA state, cross K, cross V)
        # also assumes that incremental decoding is working one token at a time, so input sequence length must be 1
        if self.config.is_decoder and (past_key_values is not None):
            if seq_len > 1:
                raise ValueError(f"Incremental decoding only supports self sequence length of 1; received {seq_len}")
            # the first 3 items in the saved states will be these regardless of whether cross-attention is present
            prev_self_key, prev_self_value, prev_ema_state = past_key_values[0:3]
        else:
            prev_self_key = prev_self_value = prev_ema_state = None

        # ema output is (sequence_length x batch_size x hidden_size)
        # updated_ema_state will be None if use_cache=False; otherwise (batch_size, config.ndim)
        ema_out, updated_ema_state = self.ema_gate(
            input, attention_mask=padding_mask, prev_state=prev_ema_state, use_cache=use_cache
        )
        ema_out = self.dropout(ema_out)

        # (sequence_length X batch_size X hidden_size)
        # -> (sequence_length X batch_size X 2*hidden_size + config.shared_representation_size + config.intermediate_size)
        # - residual_weight -> sigmoid -> applied to residual connection in torch.addcmul
        # - query_key_gates -> split into two components: query_key becomes query and key for attention input, gates becomes gating for self-attention output
        # - intermediate_state -> added to weighted attention output, sent through activation, and has inputs subtracted during
        #   torch.addcmul to create the final layer output
        base = self.mx_proj(ema_out)
        residual_weight, query_key_gates, intermediate_state = torch.split(
            base,
            [
                self.config.hidden_size,
                self.config.shared_representation_size + self.config.intermediate_size,
                self.config.hidden_size,
            ],
            dim=-1,
        )

        # (sequence_length X batch_size X hidden_size)
        residual_weight = torch.sigmoid(residual_weight)

        # (sequence_length X batch_size X shared_representation_size + intermediate_size)
        query_key_gates = F.silu(query_key_gates)

        # split into two different tensors: one for Q/K usage and the other for gating self-attention
        query_key, attention_gate = torch.split(
            query_key_gates, [self.config.shared_representation_size, self.config.intermediate_size], dim=-1
        )

        # (sequence_length X batch_size X shared_representation_size)
        # -> (sequence_length X batch_size X 1 X shared_representation_size)
        # -> (sequence_length X batch_size X 2 X shared_representation_size)
        query_key = query_key.unsqueeze(2) * self.qk_weight + self.qk_bias

        # (sequence_length X batch_size X 2 X shared_representation_size)
        # -> 2 tensors of (sequence_length X batch_size X shared_representation_size)
        query, key = torch.unbind(query_key, dim=2)

        # (sequence_length X batch_size X dimension)
        # -> (batch_size X sequence_length X dimension)
        # where `dimension` is either shared_representation_size (queries and keys) or intermediate_size (values)
        query = query.transpose(0, 1)
        key = key.transpose(0, 1)
        value = value.transpose(0, 1)

        if self.config.is_decoder:
            # combine history and current to save updated state (if history is provided)
            # when chunking is applied, the past states will be None at the end of the chunk, in
            # which case, proceed as if no K/V history had been provided
            # saved states are stored with shape (batch_size X sequence_length X dimension)
            if prev_self_key is not None:
                key = torch.cat([prev_self_key, key], dim=1)
            if prev_self_value is not None:
                value = torch.cat([prev_self_value, value], dim=1)

            # if not chunking, store as-is
            if not self.config.use_chunking:
                updated_self_key = key
                updated_self_value = value
            else:
                curr_len = key.size(1) % self.config.chunk_size
                if curr_len == 0:
                    # if we're chunking and have reached the end of a chunk, wipe out the saved state
                    updated_self_key = None
                    updated_self_value = None
                else:
                    updated_self_key = key
                    updated_self_value = value

        ctx_len = key.size(1)  # potentially differs from seq_len because of incremental decoding

~~~

**Result 10**

~~~
exit code 0, 0.4s
        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, self.hidden_size))

    def create_and_check_model_as_decoder(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        encoder_hidden_states,
        encoder_attention_mask,
    ):
        config.add_cross_attention = True
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()
        result = model(
            input_ids,
            attention_mask=input_mask,
            token_type_ids=token_type_ids,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
        )
        result = model(
            input_ids,
            attention_mask=input_mask,
            token_type_ids=token_type_ids,
            encoder_hidden_states=encoder_hidden_states,
        )
        self.parent.assertEqual(result.last_hidden_state.shape, (self.batch_size, self.seq_length, self.hidden_size))
        self.parent.assertEqual(result.pooler_output.shape, (self.batch_size, self.hidden_size))

    def create_and_check_for_causal_lm(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        encoder_hidden_states,
        encoder_attention_mask,
    ):
        model = MegaForCausalLM(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.vocab_size))

    def create_and_check_decoder_model_past_large_inputs(
        self,
        config,
        input_ids,
        token_type_ids,
        input_mask,
        sequence_labels,
        token_labels,
        choice_labels,
        encoder_hidden_states,
        encoder_attention_mask,
    ):
        config.is_decoder = True
        config.bidirectional = False
        config.add_cross_attention = True
        model = MegaForCausalLM(config=config).to(torch_device).eval()

        # make sure that ids don't start with pad token
        mask = input_ids.ne(config.pad_token_id).long()
        input_ids = input_ids * mask

        # first forward pass
        outputs = model(
            input_ids,
            attention_mask=input_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            use_cache=True,
        )
        past_key_values = outputs.past_key_values

        # create hypothetical multiple next token and extent to next_input_ids
        next_tokens = ids_tensor((self.batch_size, 1), config.vocab_size)

        # make sure that ids don't start with pad token
        mask = next_tokens.ne(config.pad_token_id).long()
        next_tokens = next_tokens * mask
        next_mask = ids_tensor((self.batch_size, 1), vocab_size=2)

        # append to next input_ids and
        next_input_ids = torch.cat([input_ids, next_tokens], dim=-1)
        next_attention_mask = torch.cat([input_mask, next_mask], dim=-1)

        output_from_no_past = model(
            next_input_ids,
            attention_mask=next_attention_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            output_hidden_states=True,
        )["hidden_states"][0]
        output_from_past = model(
            next_tokens,
            attention_mask=next_mask,
            encoder_hidden_states=encoder_hidden_states,
            encoder_attention_mask=encoder_attention_mask,
            past_key_values=past_key_values,
            output_hidden_states=True,
        )["hidden_states"][0]

        # select random slice
        random_slice_idx = ids_tensor((1,), output_from_past.shape[-1]).item()
        output_from_no_past_slice = output_from_no_past[:, -1:, random_slice_idx].detach()
        output_from_past_slice = output_from_past[:, :, random_slice_idx].detach()

        self.parent.assertTrue(output_from_past_slice.shape[1] == next_tokens.shape[1])

        # test that outputs are equal for slice
        self.parent.assertTrue(torch.allclose(output_from_past_slice, output_from_no_past_slice, atol=1e-3))

    def create_and_check_for_masked_lm(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = MegaForMaskedLM(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.vocab_size))

    def create_and_check_for_token_classification(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.num_labels = self.num_labels
        model = MegaForTokenClassification(config=config)
        model.to(torch_device)
        model.eval()
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids, labels=token_labels)
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.seq_length, self.num_labels))

    def create_and_check_for_multiple_choice(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.num_choices = self.num_choices
        model = MegaForMultipleChoice(config=config)
        model.to(torch_device)
        model.eval()
        multiple_choice_inputs_ids = input_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        multiple_choice_token_type_ids = token_type_ids.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        multiple_choice_input_mask = input_mask.unsqueeze(1).expand(-1, self.num_choices, -1).contiguous()
        result = model(
            multiple_choice_inputs_ids,
            attention_mask=multiple_choice_input_mask,
            token_type_ids=multiple_choice_token_type_ids,
            labels=choice_labels,
        )
        self.parent.assertEqual(result.logits.shape, (self.batch_size, self.num_choices))

    def create_and_check_for_question_answering(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        model = MegaForQuestionAnswering(config=config)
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

    # extra checks for Mega-specific model functionality
    def create_and_check_bidirectionality(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.bidirectional = True
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()
        # no mask
        result = model(input_ids)
        # with mask & token types
        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length, self.hidden_size))

    def check_chunking_shorter_sequence(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.use_chunking = True
        config.chunk_size = input_ids.size(1) + 25
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()

        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length, self.hidden_size))

    def check_chunking_longer_sequence(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.use_chunking = True

        # we want the chunk size to be < sequence length, and the sequence length to be a multiple of chunk size
        config.chunk_size = input_ids.size(1) * 2
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()

        result = model(
            input_ids.repeat(1, 8),
        )

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length * 8, self.hidden_size))

    def check_laplace_self_attention(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.attention_activation = "laplace"
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()

        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length, self.hidden_size))

    def check_relu2_self_attention(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.attention_activation = "relu2"
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()

        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length, self.hidden_size))

    def check_sequence_length_beyond_max_positions(
        self, config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels
    ):
        config.max_positions = self.seq_length - 2
        model = MegaModel(config)
        model.to(torch_device)
        model.eval()

        result = model(input_ids, attention_mask=input_mask, token_type_ids=token_type_ids)

        self.parent.assertEqual(result[0].shape, (self.batch_size, self.seq_length, self.hidden_size))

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
        inputs_dict = {"input_ids": input_ids, "token_type_ids": token_type_ids, "attention_mask": input_mask}
        return config, inputs_dict


@require_torch
class MegaModelTest(ModelTesterMixin, GenerationTesterMixin, PipelineTesterMixin, unittest.TestCase):
    all_model_classes = (
        (
            MegaForCausalLM,
            MegaForMaskedLM,
            MegaModel,
            MegaForSequenceClassification,
            MegaForTokenClassification,
            MegaForMultipleChoice,
            MegaForQuestionAnswering,
        )
        if is_torch_available()
        else ()
    )
    all_generative_model_classes = (MegaForCausalLM,) if is_torch_available() else ()

~~~

**Result 11**

~~~
exit code 0, 0.5s
        else:
            embeddings = inputs_embeds
        return embeddings


class MegaSimpleRelativePositionalBias(nn.Module):
    """
    Simple relative positional embeddings copied from the Mega repo; renamed variables for better readability
    """

    def __init__(self, config: MegaConfig):
        super().__init__()
        self.config = config
        self.max_positions = self.config.max_positions if self.config.chunk_size < 0 else self.config.chunk_size
        self.rel_pos_bias = nn.Parameter(torch.Tensor(2 * config.max_positions - 1))

    def forward(self, seq_len):
        if seq_len > self.max_positions:
            raise ValueError("Sequence length {} going beyond max length {}".format(seq_len, self.max_positions))

        # seq_len * 2 - 1
        bias = self.rel_pos_bias[(self.max_positions - seq_len) : (self.max_positions + seq_len - 1)]
        # seq_len * 3 - 1
        tile = F.pad(bias, (0, seq_len))
        # (seq_len * 3 - 1) * seq_len
        tile = torch.tile(tile, (seq_len,))
        tile = tile[:-seq_len]
        # seq_len x (3 * seq_len - 2)
        tile = tile.view(seq_len, 3 * seq_len - 2)
        start = (2 * seq_len - 1) // 2
        end = tile.size(1) - start
        tile = tile[:, start:end]
        return tile


class MegaRotaryRelativePositionalBias(nn.Module):
    """
    Rotary relative bias for positional information; similar in concept to RoPE (i.e. RoFormer) but taken from the Mega
    repo due to differences in implementation.

    When initialized, produces a positional bias which ranges from position 0 to config.max_positions, but can
    extrapolate to longer sequences. Can be indexed according to input position IDs
    """

    def __init__(self, config: MegaConfig):
        super().__init__()
        if config.hidden_size % 2 != 0:
            raise RuntimeError("Rotary positional bias requires `hidden_size` to be a multiple of 2")
        self.config = config
        self.embed_dim = config.shared_representation_size
        self.max_positions = self.config.max_positions if self.config.chunk_size < 0 else self.config.chunk_size
        self.sine, self.cosine = MegaRotaryRelativePositionalBias.get_sinusoid_embeddings(
            config.max_positions, self.embed_dim
        )
        # alpha and beta parameters for the rotary bias; beta renamed to b_param to avoid clashes with tf/flax weight handling
        # in loading pretrained weights
        self.alpha = nn.Parameter(torch.Tensor(1, self.embed_dim))
        self.b_param = nn.Parameter(torch.Tensor(1, self.embed_dim))
        self.register_buffer("_float_tensor", torch.FloatTensor([0.0]))

    @staticmethod
    def get_sinusoid_embeddings(max_positions: int, embedding_dim: int):
        half_dim = embedding_dim // 2
        emb = math.log(10000) / half_dim
        emb = torch.exp(torch.arange(half_dim, dtype=torch.float) * -emb)
        emb = torch.arange(max_positions, dtype=torch.float).unsqueeze(1) * emb.unsqueeze(0)
        return torch.sin(emb), torch.cos(emb)

    def rotary(self, input):
        seq_len, embed_dim = input.size()
        chunk_1, chunk_2 = torch.chunk(input, 2, dim=-1)
        if self.sine is None or seq_len > self.sine.size(0):
            self.sine, self.cosine = MegaRotaryRelativePositionalBias.get_sinusoid_embeddings(seq_len, embed_dim)
            self.max_positions = seq_len
        self.sine = self.sine.to(self._float_tensor)
        self.cosine = self.cosine.to(self._float_tensor)

        sin = self.sine[:seq_len]
        cos = self.cosine[:seq_len]
        return torch.cat([chunk_1 * cos - chunk_2 * sin, chunk_2 * cos + chunk_1 * sin], dim=1)

    def forward(self, seq_len):
        rotary_alpha = self.rotary(self.alpha.expand(seq_len, self.embed_dim))
        rotary_beta = self.rotary(self.b_param.expand(seq_len, self.embed_dim))
        bias = torch.einsum("mk,nk->mn", rotary_alpha, rotary_beta)
        return bias


class MegaDropout(nn.Module):
    """
    A unified class for standard dropout functionality and featurewise dropout.

    The original fairseq Mega repo used 2 classes for these, which included some unnecessary handling of training logic
    and an unused `inplace` option. The original implementation used torch.nn.functional instead of submodules, which
    is retained here as well.
    """

    def __init__(self, dropout_probability, is_featurewise=False):
        super().__init__()
        self.dropout_probability = dropout_probability
        self.is_featurewise = is_featurewise

    def forward(self, input, batch_first: bool = False):
        if self.is_featurewise:
            if batch_first:
                # (batch_size X sequence_length X feature_dimension)
                # -> (batch_size X feature_dimension X sequence_length)
                # -> (batch_size X sequence_length X feature_dimension)
                return F.dropout2d(
                    input.transpose(-1, -2), p=self.dropout_probability, training=self.training
                ).transpose(-1, -2)
            else:
                if input.dim() != 3:
                    raise ValueError(
                        "Feature dropout inputs must be exactly 3-dimensional if inputs are ordered [sequence length, batch size, hidden dimension]"
                    )
                # (sequence_length X batch_size X feature_dimension)
                # -> (batch_size X feature_dimension X sequence_length)
        decay_factor = torch.sigmoid(self.decay_factor)
        previous_timestep_weight = 1.0 - damping_factor * decay_factor
        return damping_factor, previous_timestep_weight

    def _compute_efficient_ema_kernel(self, length: int):
        # computes the kernel used for efficient damped EMA applied via FFT convolution
        self._kernel = None
        # p and q have shape (kernel_dim x ema_projection_size x 1)
        damping_factor, previous_timestep_weight = self._compute_ema_coefficients()
        # extend the kernel to (kernel_dim X ema_projection_size X sequence_length) and
        # multiply q by sequential ints up to the sequence length
        vander = torch.arange(length).to(damping_factor).view(1, 1, length) * torch.log(previous_timestep_weight)
        kernel = (damping_factor * self.ema_expansion_matrix) * torch.exp(vander)
        # (kernel_dim X ema_projection_size X sequence_length) -> (kernel_dim, sequence_length)
        return torch.einsum("dnl,dn->dl", kernel, self.kernel_projection_matrix * self.scale)

    def get_ema_coefficients(self):
        if self.training:
            return self._compute_ema_coefficients()
        else:
            if self._coeffs is None:
                self._coeffs = self._compute_ema_coefficients()
            return self._coeffs

    def get_ema_kernel(self, length: int):
        kernel_size = length if self.truncation is None else min(self.truncation, length)
        if self.training:
            return self._compute_efficient_ema_kernel(kernel_size)
        else:
            if self._kernel is None or self._kernel.size(-1) < kernel_size:
                self._kernel = self._compute_efficient_ema_kernel(kernel_size)
            return self._kernel[..., :kernel_size]

    def fft_convolution(self, inputs, kernel, length):
        # this is a wrapper for repeated use of EMA calculation via FFT (fast Fourier transform) convolution
        inputs_fft = torch.fft.rfft(inputs.float(), n=2 * length)
        kernel_fft = torch.fft.rfft(kernel.float(), n=2 * length)
        convolved_sequence = torch.fft.irfft(inputs_fft * kernel_fft, n=2 * length)
        return convolved_sequence

    def ema_step(self, inputs, length, past_state=None):
        if length == 1:
            return self.one_ema_step(inputs, past_state=past_state)

        # (kernel_dim X ema_projection_size X 1)
        damping_factor, previous_timestep_weight = self.get_ema_coefficients()
        # (kernel_dim X ema_projection_size X 1+sequence_length)
        vander = torch.arange(length + 1).to(damping_factor).view(1, 1, length + 1) * torch.log(
            previous_timestep_weight
        )
        vander = torch.exp(vander)
        if past_state is not None:
            # (kernel_dim X ema_projection_size X sequence_length) * (kernel_dim X ema_projection_size X 1)
            # -> (kernel_dim X ema_projection_size X sequence_length)
            past_ema_proj = vander[:, :, 1:] * (self.kernel_projection_matrix * self.scale).unsqueeze(-1)
            # past_state will be (batch_size, kernel_dim, ema_projection_size)
            past_ema_state = torch.einsum("bdn,dnl->bdl", past_state, past_ema_proj)
            # (kernel_dim X ema_projection_size) * (batch_size X kernel_dim X ema_projection_size)
            # -> (batch_size X kernel_dim X ema_projection_size)
            past_vandermonde = vander[:, :, -1] * past_state
        else:
            past_ema_state = None
            past_vandermonde = None

        # (kernel_dim X ema_projection_size X sequence_length)
        vander = vander[:, :, :-1]
        kernel = (damping_factor * self.ema_expansion_matrix) * vander
        kernel_proj = torch.einsum("dnl,dn->dl", kernel, self.kernel_projection_matrix * self.scale)

        ema_output = self.fft_convolution(inputs, kernel_proj, length=length)[..., 0:length]
        ema_output = ema_output.type_as(inputs)
        if past_ema_state is not None:
            ema_output = ema_output + past_ema_state

        updated_hidden_state = torch.einsum("bdl,dnl->bdn", inputs, torch.flip(kernel, dims=[2]))
        if past_vandermonde is not None:
            updated_hidden_state = updated_hidden_state + past_vandermonde
        # return a tuple:
        # (sequence_length, batch_size, kernel_dim)
        # (batch_size, kernel_dim, ema_projection_size)
        return ema_output.permute(2, 0, 1), updated_hidden_state

    def one_ema_step(self, inputs, past_state=None):
        damping_factor, previous_timestep_weight = self.get_ema_coefficients()
        # (kernel_dim X ema_projection_size) x (batch_size X kernel_dim X 1)
        # -> (batch_size X kernel_dim X ema_projection_size)
        updated_state = (damping_factor * self.ema_expansion_matrix).squeeze(-1) * inputs
        if past_state is not None:
            updated_state = updated_state + previous_timestep_weight.squeeze(-1) * past_state
        # (batch_size X kernel_dim)
        out = torch.einsum("bdn,dn->bd", updated_state, self.kernel_projection_matrix * self.scale)
        # (1 X batch_size X kernel_dim), (batch_size X kernel_dim X ema_projection_size)
        return out.unsqueeze(0), updated_state

    def forward(
        self,
        inputs,
        attention_mask: Optional[torch.Tensor] = None,
        prev_state: Optional[torch.Tensor] = None,
        use_cache: bool = False,
    ) -> torch.Tensor:
        """
        Mega's exponential moving average (EMA) sub-layer applied prior to single-headed (traditional) self-attention

        Args:
            inputs (`torch.Tensor` of shape `(sequence_length, batch_size, hidden_size)`):
                Hidden state / embedding input to update via EMA based on FFT convolution
            attention_mask (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
                Indicates which inputs are to be ignored (mostly due to padding), where elements are either 1 for *not
                masked* or 0 for *masked*
            prev_state (`torch.Tensor` of shape `(batch_size, config.ndim)`, *optional*):
                The hidden state returned from the previous timestep during incremental decoding.
            use_cache (`bool`, default `False`):
                Whether to perfom incremental decoding; uses `prev_state` as the prior timestep, and returns the
                updated EMA hidden state for use in the next step

        Returns:
            `tuple(torch.FloatTensor)` containing various elements depending on configuration ([`MegaConfig`]) and
            inputs:
            - **hidden_states** (`torch.FloatTensor` of shape `(sequence_length, batch_size, hidden_size)`) -- Hidden
              states updated by EMA, with same shapes as inputs
            - **updated_state** (*optional*, returned when `use_cache=True`) `torch.FloatTensor of shape `(batch_size,
              config.ndim)` -- The incremental EMA state for use in the next step of incremental decoding
        """

        seq_len, bsz, embed_dim = inputs.size()
        if embed_dim != self.embed_dim:
            raise ValueError(
                f"Unexpected embedding dimension received: input is {embed_dim}, model expects {self.embed_dim}"
            )

        # sequence_length X batch_size X hidden_size
        residual = inputs * self.residual_weight

        # (sequence_length x batch_size x hidden_size) -> (batch_size x hidden_size x sequence_length)
        inputs = inputs.permute(1, 2, 0)
        # mask the input: output is a tensor with 0 in the masked positions
        if attention_mask is not None:
            inputs = inputs * (attention_mask.unsqueeze(1).type_as(inputs))

        if self.bidirectional and use_cache:
            raise RuntimeError("Bidirectional EMA does not support incremental state")

        if use_cache:
            out, updated_state = self.ema_step(inputs, seq_len, past_state=prev_state)

            # (batch_size X hidden_size) -> (1 x batch_size x hidden_size)
            out = F.silu(out + residual)

            # if incremental decoding, return the new state along with the output
            return out, updated_state
        else:
            # (hidden_size x sequence_length)
            kernel = self.get_ema_kernel(seq_len)
            fft_len = seq_len
            s_index = 0
            kernel_size = kernel.size(1)
            if self.bidirectional:
                # split the kernel for each direction of EMA
                k1, k2 = torch.split(kernel, [self.embed_dim, self.embed_dim], dim=0)
                # (hidden_size X 2*sequence_length - 1)
                kernel = F.pad(k1, (kernel_size - 1, 0)) + F.pad(k2.flip(-1), (0, kernel_size - 1))
                inputs = F.pad(inputs, (kernel_size - 1, 0))
                fft_len = fft_len + kernel_size - 1
                s_index = 2 * kernel_size - 2

            ema_output = self.fft_convolution(inputs, kernel, length=fft_len)[..., s_index : s_index + seq_len]
            ema_output = ema_output.type_as(inputs)
            # (batch_size X hidden_size X sequence_length) -> (sequence_length X batch_size X hidden_size)
            gated_ema_output = F.silu(ema_output.permute(2, 0, 1) + residual)

            return gated_ema_output, None


class MegaGatedCrossAttention(nn.Module):
    """
    Gated Structured State Attention for use in encoder-decoder model. See Mega paper for more details. Only
    modifications from original implementation are variable names, removing the unnecessary `before_attn_fn` and
    `static_kv` arguments, and the stateful representation of incremental decoder state.
    """

    def __init__(self, config: MegaConfig):
        super().__init__()

        self.config = config
        self.activation = ACT2FN[self.config.activation]

~~~

**Solver note**

~~~
The reproduction matches the issue's sizes, though my default attention fails one dimension later than the report. The failing `lengths` shape in `element_attention` should reproduce it, so I'm writing the tests before touching the source.


~~~

#### 12. edit

~~~
{
 "path": "tests/models/mega/test_modeling_mega.py",
 "old": "    def check_laplace_self_attention(\n        self,",
 "new": "    def check_decoder_chunking(self, config, input_ids, input_mask, attention_activation, repeats):\n        config.use_chunking = True\n        config.chunk_size = input_ids.size(1) * 2\n        config.attention_activation = attention_activation\n        model = MegaForCausalLM(config).to(torch_device).eval()\n\n        input_ids = input_ids.repeat(1, repeats)\n        if input_mask is not None:\n            input_mask = input_mask.repeat(1, repeats)\n        seq_length = input_ids.size(1)\n\n        result = model(input_ids, attention_mask=input_mask, labels=input_ids, output_attentions=True)\n\n        self.parent.assertEqual(result.logits.shape, (self.batch_size, seq_length, self.vocab_size))\n        # attention is computed within each chunk, or over the whole sequence if it is shorter than a chunk\n        attention_length = min(seq_length, config.chunk_size)\n        n_chunks = seq_length // attention_length\n        self.parent.assertEqual(len(result.attentions), self.num_hidden_layers)\n        for attention in result.attentions:\n            self.parent.assertEqual(\n                attention.shape, (self.batch_size, n_chunks, attention_length, attention_length)\n            )\n            if attention_activation != \"softmax\" or input_mask is None:\n                # no position attends to a later one\n                self.parent.assertTrue(torch.all(torch.triu(attention, diagonal=1) == 0))\n\n    def check_decoder_chunking_is_causal(self, config, input_ids, attention_activation):\n        config.use_chunking = True\n        config.chunk_size = input_ids.size(1) * 2\n        config.attention_activation = attention_activation\n        model = MegaForCausalLM(config).to(torch_device).eval()\n\n        input_ids = input_ids.repeat(1, 8)\n        # change everything from the middle of the second chunk\n        position = config.chunk_size + config.chunk_size // 2\n        changed_input_ids = input_ids.clone()\n        changed_input_ids[:, position:] = (changed_input_ids[:, position:] + 1) % self.vocab_size\n\n        with torch.no_grad():\n            logits = model(input_ids).logits\n            changed_logits = model(changed_input_ids).logits\n\n        self.parent.assertTrue(torch.allclose(logits[:, :position], changed_logits[:, :position], atol=1e-3))\n        self.parent.assertFalse(torch.allclose(logits[:, position:], changed_logits[:, position:], atol=1e-3))\n\n    def check_laplace_self_attention(\n        self,"
}
~~~

**Result 12**

~~~
Edited tests/models/mega/test_modeling_mega.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "tests/models/mega/test_modeling_mega.py",
 "old": "    def test_for_laplace_attention(self):",
 "new": "    def test_decoder_chunking(self):\n        # sequence shorter than, equal to and longer than the chunk size\n        for attention_activation in [\"softmax\", \"laplace\", \"relu2\"]:\n            for repeats in [1, 2, 8]:\n                for use_mask in [True, False]:\n                    with self.subTest(activation=attention_activation, repeats=repeats, use_mask=use_mask):\n                        inputs = self.model_tester.prepare_config_and_inputs_for_decoder()\n                        config, input_ids, _, input_mask = inputs[:4]\n                        self.model_tester.check_decoder_chunking(\n                            config, input_ids, input_mask if use_mask else None, attention_activation, repeats\n                        )\n\n    def test_decoder_chunking_simple_positional_bias(self):\n        config, input_ids, _, input_mask, *_ = self.model_tester.prepare_config_and_inputs_for_decoder()\n        config.relative_positional_bias = \"simple\"\n        self.model_tester.check_decoder_chunking(config, input_ids, input_mask, \"laplace\", 8)\n\n    def test_decoder_chunking_is_causal(self):\n        for attention_activation in [\"softmax\", \"laplace\", \"relu2\"]:\n            with self.subTest(activation=attention_activation):\n                config, input_ids, *_ = self.model_tester.prepare_config_and_inputs_for_decoder()\n                self.model_tester.check_decoder_chunking_is_causal(config, input_ids, attention_activation)\n\n    def test_decoder_chunking_training(self):\n        config, input_ids, *_ = self.model_tester.prepare_config_and_inputs_for_decoder()\n        config.use_chunking = True\n        config.chunk_size = input_ids.size(1) * 2\n        input_ids = input_ids.repeat(1, 8)\n        model = MegaForCausalLM(config).to(torch_device).train()\n        loss = model(input_ids, attention_mask=torch.ones_like(input_ids), labels=input_ids).loss\n        loss.backward()\n        self.assertTrue(torch.isfinite(loss))\n\n    def test_decoder_chunking_with_cross_attention(self):\n        inputs = self.model_tester.prepare_config_and_inputs_for_decoder()\n        config, input_ids, encoder_hidden_states, encoder_attention_mask = inputs[0], inputs[1], inputs[-2], inputs[-1]\n        config.use_chunking = True\n        config.chunk_size = input_ids.size(1) * 2\n        config.add_cross_attention = True\n        input_ids = input_ids.repeat(1, 8)\n        model = MegaModel(config).to(torch_device).eval()\n        result = model(\n            input_ids, encoder_hidden_states=encoder_hidden_states, encoder_attention_mask=encoder_attention_mask\n        )\n        self.assertEqual(result.last_hidden_state.shape, (*input_ids.shape, config.hidden_size))\n\n    def test_chunking_requires_multiple_of_chunk_size(self):\n        for is_decoder in [True, False]:\n            config, input_ids, *_ = self.model_tester.prepare_config_and_inputs()\n            config.is_decoder = is_decoder\n            config.use_chunking = True\n            config.chunk_size = input_ids.size(1) - 1\n            model = MegaModel(config).to(torch_device).eval()\n            with self.assertRaisesRegex(ValueError, \"multiple of config.chunk_size\"):\n                model(input_ids)\n\n    def test_for_laplace_attention(self):"
}
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed && python -m pytest tests/models/mega/test_modeling_mega.py -q -k \"chunking\" 2>&1 | grep -E \"^E  |passed|failed|FAILED|SUBFAIL\" | sort | uniq -c | tail -40",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
Edited tests/models/mega/test_modeling_mega.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
exit code 0, 79.7s
      1 5 failed, 4 passed, 122 deselected, 8 warnings in 38.89s
      4 E           RuntimeError: The size of tensor a (14) must match the size of tensor b (56) at non-singleton dimension 3
      1 E       RuntimeError: The size of tensor a (14) must match the size of tensor b (56) at non-singleton dimension 2
      1 FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_decoder_chunking
      1 FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_decoder_chunking_is_causal
      1 FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_decoder_chunking_simple_positional_bias
      1 FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_decoder_chunking_training
      1 FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_decoder_chunking_with_cross_attention

~~~

**Solver note**

~~~
The laplace/relu2 case now fails at dimension 2, matching the issue, and the other failures share that cause. I'm building the causal mask at chunk_size length next, which also avoids allocating a 16000×16000 mask.


~~~

#### 15. edit

~~~
{
 "path": "src/transformers/models/mega/modeling_mega.py",
 "old": "            temp_mask_for_extension = torch.ones((1, sequence_length), dtype=torch.long, device=device)\n            causal_mask = self.create_extended_attention_mask_for_decoder(input_shape, temp_mask_for_extension)\n\n            # get rid of batch dimension in the generated mask; result is (sequence_length X sequence_length)",
 "new": "            # when chunking, self-attention is computed within each chunk, so the mask only needs to cover a single chunk\n            # and is broadcast over all of them\n            attention_length = sequence_length\n            if self.config.use_chunking:\n                attention_length = min(sequence_length, self.config.chunk_size)\n            temp_mask_for_extension = torch.ones((1, attention_length), dtype=torch.long, device=device)\n            causal_mask = self.create_extended_attention_mask_for_decoder(\n                (batch_size, attention_length), temp_mask_for_extension\n            )\n\n            # get rid of batch dimension in the generated mask; result is (attention_length X attention_length)"
}
~~~

**Result 15**

~~~
Edited src/transformers/models/mega/modeling_mega.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/models/mega/modeling_mega.py",
 "old": "            causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):\n                Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not\n                masked* or 0 for *masked*\n",
 "new": "            causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):\n                Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not\n                masked* or 0 for *masked*. If the sequence is split into chunks, the shape is `(chunk_size,\n                chunk_size)` and the mask applies to every chunk\n",
 "replace_all": true
}
~~~

**Result 16**

~~~
Edited src/transformers/models/mega/modeling_mega.py (2 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && git diff src; python -m pytest tests/models/mega/test_modeling_mega.py -q 2>&1 | tail -15\ncat > /tmp/repro.py <<'E'\nimport torch\nfrom transformers import MegaConfig, MegaForCausalLM\nfor act in (\"softmax\",\"laplace\",\"relu2\"):\n  c=MegaConfig(vocab_size=50,hidden_size=8,num_hidden_layers=1,intermediate_size=8,ema_projection_size=2,shared_representation_size=8,nffn_hidden_size=8,is_decoder=True,bidirectional=False,use_chunking=True,chunk_size=16,max_positions=16000,attention_activation=act)\n  m=MegaForCausalLM(c)\n  ids=torch.randint(3,50,(2,16000))\n  l=m(ids,attention_mask=torch.ones_like(ids),labels=ids).loss; l.backward(); print(act,'train',l.item())\n  m.eval()\n  for mask in (True, False):\n    for new in (6, 20):\n      try: print(act,'generate',new,m.generate(ids[:,:8],**({'attention_mask':torch.ones_like(ids[:,:8])} if mask else {}),max_new_tokens=new,do_sample=False,eos_token_id=None).shape)\n      except Exception as e: print(act,'generate',new,type(e).__name__,e)\nE\npython /tmp/repro.py 2>&1 | grep -E \"^(softmax|laplace|relu2)|Error\"\necho \"--- before fix (generate, softmax)\"; mkdir /tmp/old && git archive HEAD src | tar -x -C /tmp/old\nsed 's/(2,16000)/(2,16)/' /tmp/repro.py > /tmp/r2.py; PYTHONPATH=/tmp/old/src python /tmp/r2.py 2>&1 | grep -E \"^(softmax|laplace|relu2)|Error\"\nrm -r /tmp/old /tmp/r2.py /tmp/repro.py\npython -m black --check src/transformers/models/mega tests/models/mega 2>&1 | tail -3; python -m ruff check src/transformers/models/mega tests/models/mega 2>&1 | tail -5; git status --short",
 "timeout_s": 1800
}
~~~

**Result 17**

~~~
exit code 0, 184.0s
diff --git a/src/transformers/models/mega/modeling_mega.py b/src/transformers/models/mega/modeling_mega.py
index b74406ea5..409249a9b 100644
--- a/src/transformers/models/mega/modeling_mega.py
+++ b/src/transformers/models/mega/modeling_mega.py
@@ -933,7 +933,8 @@ class MegaMovingAverageGatedAttention(nn.Module):
                 or 0 for *masked*
             causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):
                 Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not
-                masked* or 0 for *masked*
+                masked* or 0 for *masked*. If the sequence is split into chunks, the shape is `(chunk_size,
+                chunk_size)` and the mask applies to every chunk
             past_key_values (`tuple(torch.Tensor)`, *optional*):
                 The hidden states returned from the previous timestep during incremental decoding; expects that
                 self-attention key, value, and EMA states are the first 3 entries in the tuple
@@ -1205,7 +1206,8 @@ class MegaBlock(nn.Module):
                 elements are either 1 for *not masked* or 0 for *masked*. Causal attention is enforced internally.
             causal_mask (`torch.LongTensor` of shape `(sequence_length, sequence_length)`, *optional*):
                 Indicates which inputs are to be ignored due to causal attention, where elements are either 1 for *not
-                masked* or 0 for *masked*
+                masked* or 0 for *masked*. If the sequence is split into chunks, the shape is `(chunk_size,
+                chunk_size)` and the mask applies to every chunk
             encoder_hidden_states (`torch.Tensor`, of shape `(source_sequence_length, batch_size, hidden_size)`, *optional*):
                 Encoder hidden states to be used for cross-attention (and required for encoder-decoder model setup)
             encoder_attention_mask (`torch.LongTensor` of shape `(batch_size, source_sequence_length)`, *optional*):
@@ -1556,10 +1558,17 @@ class MegaModel(MegaPreTrainedModel):
             # Mega expects the causal mask to be a 2D square matrix of (from) x (to) over the input sequence length
             # the HF utility function generates a 3D causal mask which includes batch size, so we'll create a dummy
             # mask with the correct device and all ones
-            temp_mask_for_extension = torch.ones((1, sequence_length), dtype=torch.long, device=device)
-            causal_mask = self.create_extended_attention_mask_for_decoder(input_shape, temp_mask_for_extension)
+            # when chunking, self-attention is computed within each chunk, so the mask only needs to cover a single chunk
+            # and is broadcast over all of them
+            attention_length = sequence_length
+            if self.config.use_chunking:
+                attention_length = min(sequence_length, self.config.chunk_size)
+            temp_mask_for_extension = torch.ones((1, attention_length), dtype=torch.long, device=device)
+            causal_mask = self.create_extended_attention_mask_for_decoder(
+                (batch_size, attention_length), temp_mask_for_extension
+            )

-            # get rid of batch dimension in the generated mask; result is (sequence_length X sequence_length)
+            # get rid of batch dimension in the generated mask; result is (attention_length X attention_length)
             causal_mask = causal_mask.squeeze(0)
         else:
             use_cache = False
tests/models/mega/test_modeling_mega.py::MegaModelTest::test_sample_generate
tests/models/mega/test_modeling_mega.py::MegaModelTest::test_sample_generate_dict_output
  /testbed/src/transformers/generation/utils.py:2672: UserWarning: `max_length` is deprecated in this function, use `stopping_criteria=StoppingCriteriaList(MaxLengthCriteria(max_length=max_length))` instead.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_feature_extraction
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_fill_mask
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_question_answering
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_text_classification
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_text_generation
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_token_classification
FAILED tests/models/mega/test_modeling_mega.py::MegaModelTest::test_pipeline_zero_shot
7 failed, 90 passed, 34 skipped, 37 warnings in 68.21s (0:01:08)
softmax train 3.9120240211486816
softmax generate 6 torch.Size([2, 14])
softmax generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
softmax generate 6 torch.Size([2, 14])
softmax generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
laplace train 3.9120216369628906
laplace generate 6 torch.Size([2, 14])
laplace generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
laplace generate 6 torch.Size([2, 14])
laplace generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
relu2 train 3.9120230674743652
relu2 generate 6 torch.Size([2, 14])
relu2 generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
relu2 generate 6 torch.Size([2, 14])
relu2 generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
--- before fix (generate, softmax)
softmax train 3.9120326042175293
softmax generate 6 torch.Size([2, 14])
softmax generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
softmax generate 6 torch.Size([2, 14])
softmax generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
laplace train 3.9120354652404785
laplace generate 6 torch.Size([2, 14])
laplace generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
laplace generate 6 torch.Size([2, 14])
laplace generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
relu2 train 3.9120187759399414
relu2 generate 6 torch.Size([2, 14])
relu2 generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2
relu2 generate 6 torch.Size([2, 14])
relu2 generate 20 RuntimeError shape '[2, 1, 16]' is invalid for input of size 2

Oh no! 💥 💔 💥
1 file would be reformatted, 5 files would be left unchanged.
 M setup.py
 M src/transformers/models/mega/modeling_mega.py
 M tests/models/mega/test_modeling_mega.py

~~~

**Assistant**

~~~
The fix works at the issue's size of 16000 for all three activations. I still need the cause of the 7 pipeline failures and the formatting complaint.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && python -m pytest tests/models/mega/test_modeling_mega.py -q -k pipeline 2>&1 | grep -E \"^E  \" | sort | uniq -c | sort -rn | head -5; python -m black --diff -q src/transformers/models/mega tests/models/mega; git diff --stat -- setup.py",
 "timeout_s": 900
}
~~~

#### 19. edit

~~~
{
 "path": "tests/models/mega/test_modeling_mega.py",
 "old": "            self.parent.assertEqual(\n                attention.shape, (self.batch_size, n_chunks, attention_length, attention_length)\n            )\n",
 "new": "            self.parent.assertEqual(attention.shape, (self.batch_size, n_chunks, attention_length, attention_length))\n"
}
~~~

**Result 18**

~~~
exit code 0, 56.6s
      2 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-MegaForSequenceClassification'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-internal-testing/tiny-random-MegaForSequenceClassification' is the correct path to a directory containing all relevant files for a RobertaTokenizer tokenizer.
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-MegaModel'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-internal-testing/tiny-random-MegaModel' is the correct path to a directory containing all relevant files for a RobertaTokenizer tokenizer.
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-MegaForTokenClassification'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-internal-testing/tiny-random-MegaForTokenClassification' is the correct path to a directory containing all relevant files for a RobertaTokenizer tokenizer.
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-MegaForQuestionAnswering'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-internal-testing/tiny-random-MegaForQuestionAnswering' is the correct path to a directory containing all relevant files for a RobertaTokenizer tokenizer.
      1 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-MegaForMaskedLM'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local directory with the same name. Otherwise, make sure 'hf-internal-testing/tiny-random-MegaForMaskedLM' is the correct path to a directory containing all relevant files for a RobertaTokenizer tokenizer.
--- /testbed/tests/models/mega/test_modeling_mega.py	2026-12-23 08:34:35.848738+00:00
+++ /testbed/tests/models/mega/test_modeling_mega.py	2026-12-23 08:40:20.749929+00:00
@@ -428,13 +428,11 @@
         # attention is computed within each chunk, or over the whole sequence if it is shorter than a chunk
         attention_length = min(seq_length, config.chunk_size)
         n_chunks = seq_length // attention_length
         self.parent.assertEqual(len(result.attentions), self.num_hidden_layers)
         for attention in result.attentions:
-            self.parent.assertEqual(
-                attention.shape, (self.batch_size, n_chunks, attention_length, attention_length)
-            )
+            self.parent.assertEqual(attention.shape, (self.batch_size, n_chunks, attention_length, attention_length))
             if attention_activation != "softmax" or input_mask is None:
                 # no position attends to a later one
                 self.parent.assertTrue(torch.all(torch.triu(attention, diagonal=1) == 0))

     def check_decoder_chunking_is_causal(self, config, input_ids, attention_activation):
 setup.py | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

~~~

**Result 19**

~~~
Edited tests/models/mega/test_modeling_mega.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
The error comes from the Mega model, and I've fixed it: `MegaForCausalLM` now trains on sequences longer than its chunk size.

I couldn't open the Colab notebook without network access, so I worked back from the error message. A Mega decoder with `use_chunking=True` and `chunk_size=16` on 16000 tokens fails with those same two sizes. The issue's "dimension 2" fits the `laplace` and `relu2` attention activations; with `softmax` the same error appears at dimension 3.

**Cause:** with chunking on, Mega splits the sequence into pieces of `chunk_size`. The causal mask was still built for the full sequence, so the two didn't line up.

**Fix:** in `MegaModel.forward` (`src/transformers/models/mega/modeling_mega.py`), the mask now covers one chunk, or the whole sequence if that is shorter, and applies to every chunk. This also avoids building a 16000×16000 mask. Without chunking, nothing changes. I updated the two docstrings that describe the mask.

**Tests:**
- **At the issue's size:** forward and backward passes on 16000 tokens now work for all three activations.
- **New tests in the Mega test file:** they cover all three activations, with and without a padding mask, and sequences shorter than, equal to and longer than a chunk. They also cover training, cross-attention, and that no token sees later ones. Those that hit the bug failed before the fix, and all pass now.
- **Mega test file overall:** 90 tests pass and 7 pipeline tests fail. Those 7 need a tokenizer from the Hugging Face Hub, which isn't reachable here.

**Still broken:** `generate()` with chunking crashes once the text grows from below `chunk_size` to reach it (`shape '[2, 1, 16]' is invalid for input of size 2`). The same crash happens without my change. It comes from how the padding mask is handled during cached generation, so I left it out of this fix; it needs its own issue.
~~~

Session completed.
