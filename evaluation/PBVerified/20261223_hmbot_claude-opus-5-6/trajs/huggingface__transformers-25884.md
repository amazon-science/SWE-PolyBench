# huggingface__transformers-25884

Local evaluation result: resolved.

Submitted patch SHA-256: `4092938d238173d6678773605e6dbf8457fee7bb485eee79bb1355f1b89fd949`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -n "save_pretrained" -A45 src/transformers/pipelines/base.py | sed -n 1,140p; grep -n "image_processor\|feature_extractor" src/transformers/pipelines/__init__.py src/transformers/pipelines/base.py; grep -rn "save_pretrained" tests/pipelines | head -40
~~~

#### 2. bash

~~~
sed -n 690,960p src/transformers/pipelines/base.py; grep -rn "self.image_processor\|self.feature_extractor" src/transformers/pipelines | head -60
~~~

**Result 1**

~~~
exit code 0, 2.3s
716bb2e39 [ViTDet] Fix doc tests (#25880)
1c6f072db Reduce CI output (#25876)
9219d1427 pin pandas==2.0.3 (#25875)
 M setup.py
831:    def save_pretrained(self, save_directory: str, safe_serialization: bool = False):
832-        """
833-        Save the pipeline's model and tokenizer.
834-
835-        Args:
836-            save_directory (`str`):
837-                A path to the directory where to saved. It will be created if it doesn't exist.
838-            safe_serialization (`str`):
839-                Whether to save the model using `safetensors` or the traditional way for PyTorch or Tensorflow
840-        """
841-        if os.path.isfile(save_directory):
842-            logger.error(f"Provided path ({save_directory}) should be a directory, not a file")
843-            return
844-        os.makedirs(save_directory, exist_ok=True)
845-
846-        if hasattr(self, "_registered_impl"):
847-            # Add info to the config
848-            pipeline_info = self._registered_impl.copy()
849-            custom_pipelines = {}
850-            for task, info in pipeline_info.items():
851-                if info["impl"] != self.__class__:
852-                    continue
853-
854-                info = info.copy()
855-                module_name = info["impl"].__module__
856-                last_module = module_name.split(".")[-1]
857-                # Change classes into their names/full names
858-                info["impl"] = f"{last_module}.{info['impl'].__name__}"
859-                info["pt"] = tuple(c.__name__ for c in info["pt"])
860-                info["tf"] = tuple(c.__name__ for c in info["tf"])
861-
862-                custom_pipelines[task] = info
863-            self.model.config.custom_pipelines = custom_pipelines
864-            # Save the pipeline custom code
865-            custom_object_save(self, save_directory)
866-
867:        self.model.save_pretrained(save_directory, safe_serialization=safe_serialization)
868-
869-        if self.tokenizer is not None:
870:            self.tokenizer.save_pretrained(save_directory)
871-
872-        if self.feature_extractor is not None:
873:            self.feature_extractor.save_pretrained(save_directory)
874-
875-        if self.modelcard is not None:
876:            self.modelcard.save_pretrained(save_directory)
877-
878-    def transform(self, X):
879-        """
880-        Scikit / Keras interface to transformers' pipelines. This method will forward to __call__().
881-        """
882-        return self(X)
883-
884-    def predict(self, X):
885-        """
886-        Scikit / Keras interface to transformers' pipelines. This method will forward to __call__().
887-        """
888-        return self(X)
889-
890-    @contextmanager
891-    def device_placement(self):
892-        """
893-        Context Manager allowing tensor allocation on the user-specified device in framework agnostic way.
894-
895-        Returns:
896-            Context manager
897-
898-        Examples:
899-
900-        ```python
901-        # Explicitly ask for tensor allocation on CUDA device :0
902-        pipe = pipeline(..., device=0)
903-        with pipe.device_placement():
904-            # Every framework specific tensor allocation will be done on the request device
905-            output = pipe(...)
906-        ```"""
907-        if self.framework == "tf":
908-            with tf.device("/CPU:0" if self.device == -1 else f"/device:GPU:{self.device}"):
909-                yield
910-        else:
911-            if self.device.type == "cuda":
912-                with torch.cuda.device(self.device):
913-                    yield
914-            else:
915-                yield
916-
917-    def ensure_tensor_on_device(self, **inputs):
918-        """
919-        Ensure PyTorch tensors are on the specified device.
920-
921-        Args:
src/transformers/pipelines/__init__.py:404:# any tokenizer/feature_extractor might be use for a given model so we cannot
src/transformers/pipelines/__init__.py:523:    feature_extractor: Optional[Union[str, PreTrainedFeatureExtractor]] = None,
src/transformers/pipelines/__init__.py:524:    image_processor: Optional[Union[str, BaseImageProcessor]] = None,
src/transformers/pipelines/__init__.py:601:        feature_extractor (`str` or [`PreTrainedFeatureExtractor`], *optional*):
src/transformers/pipelines/__init__.py:711:    if model is None and feature_extractor is not None:
src/transformers/pipelines/__init__.py:713:            "Impossible to instantiate a pipeline with feature_extractor specified but not the model as the provided"
src/transformers/pipelines/__init__.py:714:            " feature_extractor may not be compatible with the default model. Please provide a PreTrainedModel class"
src/transformers/pipelines/__init__.py:715:            " or a path/identifier to a pretrained model when providing feature_extractor."
src/transformers/pipelines/__init__.py:837:    load_feature_extractor = type(model_config) in FEATURE_EXTRACTOR_MAPPING or feature_extractor is not None
src/transformers/pipelines/__init__.py:838:    load_image_processor = type(model_config) in IMAGE_PROCESSOR_MAPPING or image_processor is not None
src/transformers/pipelines/__init__.py:841:    # `image_processor` or `feature_extractor` is `None`, the loading will fail. This happens particularly for some
src/transformers/pipelines/__init__.py:842:    # vision tasks when calling `pipeline()` with `model` and only one of the `image_processor` and `feature_extractor`.
src/transformers/pipelines/__init__.py:845:    if load_image_processor and load_feature_extractor:
src/transformers/pipelines/__init__.py:846:        load_feature_extractor = False
src/transformers/pipelines/__init__.py:860:        image_processor is None
src/transformers/pipelines/__init__.py:861:        and not load_image_processor
src/transformers/pipelines/__init__.py:870:        load_image_processor = True
src/transformers/pipelines/__init__.py:872:        feature_extractor is None
src/transformers/pipelines/__init__.py:873:        and not load_feature_extractor
src/transformers/pipelines/__init__.py:881:        load_feature_extractor = True
src/transformers/pipelines/__init__.py:891:        load_feature_extractor = False
src/transformers/pipelines/__init__.py:893:        load_image_processor = False
src/transformers/pipelines/__init__.py:925:    if load_image_processor:
src/transformers/pipelines/__init__.py:927:        if image_processor is None:
src/transformers/pipelines/__init__.py:929:                image_processor = model_name
src/transformers/pipelines/__init__.py:931:                image_processor = config
src/transformers/pipelines/__init__.py:932:            # Backward compatibility, as `feature_extractor` used to be the name
src/transformers/pipelines/__init__.py:934:            elif feature_extractor is not None and isinstance(feature_extractor, BaseImageProcessor):
src/transformers/pipelines/__init__.py:935:                image_processor = feature_extractor
src/transformers/pipelines/__init__.py:937:                # Impossible to guess what is the right image_processor here
src/transformers/pipelines/__init__.py:944:        # Instantiate image_processor if needed
src/transformers/pipelines/__init__.py:945:        if isinstance(image_processor, (str, tuple)):
src/transformers/pipelines/__init__.py:946:            image_processor = AutoImageProcessor.from_pretrained(
src/transformers/pipelines/__init__.py:947:                image_processor, _from_pipeline=task, **hub_kwargs, **model_kwargs
src/transformers/pipelines/__init__.py:950:    if load_feature_extractor:
src/transformers/pipelines/__init__.py:952:        if feature_extractor is None:
src/transformers/pipelines/__init__.py:954:                feature_extractor = model_name
src/transformers/pipelines/__init__.py:956:                feature_extractor = config
src/transformers/pipelines/__init__.py:958:                # Impossible to guess what is the right feature_extractor here
src/transformers/pipelines/__init__.py:965:        # Instantiate feature_extractor if needed
src/transformers/pipelines/__init__.py:966:        if isinstance(feature_extractor, (str, tuple)):
src/transformers/pipelines/__init__.py:967:            feature_extractor = AutoFeatureExtractor.from_pretrained(
src/transformers/pipelines/__init__.py:968:                feature_extractor, _from_pipeline=task, **hub_kwargs, **model_kwargs
src/transformers/pipelines/__init__.py:972:                feature_extractor._processor_class
src/transformers/pipelines/__init__.py:973:                and feature_extractor._processor_class.endswith("WithLM")
src/transformers/pipelines/__init__.py:1012:    if feature_extractor is not None:
src/transformers/pipelines/__init__.py:1013:        kwargs["feature_extractor"] = feature_extractor
src/transformers/pipelines/__init__.py:1018:    if image_processor is not None:
src/transformers/pipelines/__init__.py:1019:        kwargs["image_processor"] = image_processor
src/transformers/pipelines/base.py:122:def pad_collate_fn(tokenizer, feature_extractor):
src/transformers/pipelines/base.py:127:    if tokenizer is None and feature_extractor is None:
src/transformers/pipelines/base.py:128:        raise ValueError("Pipeline without tokenizer or feature_extractor cannot do batching")
src/transformers/pipelines/base.py:138:    if feature_extractor is not None:
src/transformers/pipelines/base.py:140:        f_padding_value = getattr(feature_extractor, "padding_value", None)
src/transformers/pipelines/base.py:141:        f_padding_side = getattr(feature_extractor, "padding_side", None)
src/transformers/pipelines/base.py:166:                if tokenizer is None and feature_extractor is not None:
src/transformers/pipelines/base.py:756:        feature_extractor: Optional[PreTrainedFeatureExtractor] = None,
src/transformers/pipelines/base.py:757:        image_processor: Optional[BaseImageProcessor] = None,
src/transformers/pipelines/base.py:773:        self.feature_extractor = feature_extractor
src/transformers/pipelines/base.py:774:        self.image_processor = image_processor
src/transformers/pipelines/base.py:824:        if self.image_processor is None and self.feature_extractor is not None:
src/transformers/pipelines/base.py:825:            if isinstance(self.feature_extractor, BaseImageProcessor):
src/transformers/pipelines/base.py:827:                # ImageSegmentationPipeline(.., feature_extractor=MyFeatureExtractor())
src/transformers/pipelines/base.py:829:                self.image_processor = self.feature_extractor
src/transformers/pipelines/base.py:872:        if self.feature_extractor is not None:
src/transformers/pipelines/base.py:873:            self.feature_extractor.save_pretrained(save_directory)
src/transformers/pipelines/base.py:1058:        # TODO hack by collating feature_extractor and image_processor
src/transformers/pipelines/base.py:1059:        feature_extractor = self.feature_extractor if self.feature_extractor is not None else self.image_processor
src/transformers/pipelines/base.py:1060:        collate_fn = no_collate_fn if batch_size == 1 else pad_collate_fn(self.tokenizer, feature_extractor)
src/transformers/pipelines/base.py:1170:        # TODO hack by collating feature_extractor and image_processor
src/transformers/pipelines/base.py:1171:        feature_extractor = self.feature_extractor if self.feature_extractor is not None else self.image_processor
src/transformers/pipelines/base.py:1172:        collate_fn = no_collate_fn if batch_size == 1 else pad_collate_fn(self.tokenizer, feature_extractor)
tests/pipelines/test_pipelines_common.py:129:            pipe.save_pretrained(d)
tests/pipelines/test_pipelines_common.py:721:            classifier.save_pretrained(tmp_dir)
tests/pipelines/test_pipelines_common.py:837:            classifier.save_pretrained(tmp_dir)

~~~

**Result 2**

~~~
exit code 0, 0.6s
        model ([`PreTrainedModel`] or [`TFPreTrainedModel`]):
            The model that will be used by the pipeline to make predictions. This needs to be a model inheriting from
            [`PreTrainedModel`] for PyTorch and [`TFPreTrainedModel`] for TensorFlow.
        tokenizer ([`PreTrainedTokenizer`]):
            The tokenizer that will be used by the pipeline to encode data for the model. This object inherits from
            [`PreTrainedTokenizer`].
        modelcard (`str` or [`ModelCard`], *optional*):
            Model card attributed to the model for this pipeline.
        framework (`str`, *optional*):
            The framework to use, either `"pt"` for PyTorch or `"tf"` for TensorFlow. The specified framework must be
            installed.

            If no framework is specified, will default to the one currently installed. If no framework is specified and
            both frameworks are installed, will default to the framework of the `model`, or to PyTorch if no model is
            provided.
        task (`str`, defaults to `""`):
            A task-identifier for the pipeline.
        num_workers (`int`, *optional*, defaults to 8):
            When the pipeline will use *DataLoader* (when passing a dataset, on GPU for a Pytorch model), the number of
            workers to be used.
        batch_size (`int`, *optional*, defaults to 1):
            When the pipeline will use *DataLoader* (when passing a dataset, on GPU for a Pytorch model), the size of
            the batch to use, for inference this is not always beneficial, please read [Batching with
            pipelines](https://huggingface.co/transformers/main_classes/pipelines.html#pipeline-batching) .
        args_parser ([`~pipelines.ArgumentHandler`], *optional*):
            Reference to the object in charge of parsing supplied pipeline parameters.
        device (`int`, *optional*, defaults to -1):
            Device ordinal for CPU/GPU supports. Setting this to -1 will leverage CPU, a positive will run the model on
            the associated CUDA device id. You can pass native `torch.device` or a `str` too.
        binary_output (`bool`, *optional*, defaults to `False`):
            Flag indicating if the output the pipeline should happen in a binary format (i.e., pickle) or as raw text.
"""

if is_torch_available():
    from transformers.pipelines.pt_utils import (
        PipelineChunkIterator,
        PipelineDataset,
        PipelineIterator,
        PipelinePackIterator,
    )


@add_end_docstrings(PIPELINE_INIT_ARGS)
class Pipeline(_ScikitCompat):
    """
    The Pipeline class is the class from which all pipelines inherit. Refer to this class for methods shared across
    different pipelines.

    Base class implementing pipelined operations. Pipeline workflow is defined as a sequence of the following
    operations:

        Input -> Tokenization -> Model Inference -> Post-Processing (task dependent) -> Output

    Pipeline supports running on CPU or GPU through the device argument (see below).

    Some pipeline, like for instance [`FeatureExtractionPipeline`] (`'feature-extraction'`) output large tensor object
    as nested-lists. In order to avoid dumping such large structure as textual data we provide the `binary_output`
    constructor argument. If set to `True`, the output will be stored in the pickle format.
    """

    default_input_names = None

    def __init__(
        self,
        model: Union["PreTrainedModel", "TFPreTrainedModel"],
        tokenizer: Optional[PreTrainedTokenizer] = None,
        feature_extractor: Optional[PreTrainedFeatureExtractor] = None,
        image_processor: Optional[BaseImageProcessor] = None,
        modelcard: Optional[ModelCard] = None,
        framework: Optional[str] = None,
        task: str = "",
        args_parser: ArgumentHandler = None,
        device: Union[int, "torch.device"] = None,
        torch_dtype: Optional[Union[str, "torch.dtype"]] = None,
        binary_output: bool = False,
        **kwargs,
    ):
        if framework is None:
            framework, model = infer_framework_load_model(model, config=model.config)

        self.task = task
        self.model = model
        self.tokenizer = tokenizer
        self.feature_extractor = feature_extractor
        self.image_processor = image_processor
        self.modelcard = modelcard
        self.framework = framework

        # `accelerate` device map
        hf_device_map = getattr(self.model, "hf_device_map", None)

        if hf_device_map is not None and device is not None:
            raise ValueError(
                "The model has been loaded with `accelerate` and therefore cannot be moved to a specific device. Please "
                "discard the `device` argument when creating your pipeline object."
            )

        # We shouldn't call `model.to()` for models loaded with accelerate
        if self.framework == "pt" and device is not None and not (isinstance(device, int) and device < 0):
            self.model.to(device)

        if device is None:
            if hf_device_map is not None:
                # Take the first device used by `accelerate`.
                device = next(iter(hf_device_map.values()))
            else:
                device = -1

        if is_torch_available() and self.framework == "pt":
            if isinstance(device, torch.device):
                self.device = device
            elif isinstance(device, str):
                self.device = torch.device(device)
            elif device < 0:
                self.device = torch.device("cpu")
            else:
                self.device = torch.device(f"cuda:{device}")
        else:
            self.device = device if device is not None else -1
        self.torch_dtype = torch_dtype
        self.binary_output = binary_output

        # Update config and generation_config with task specific parameters
        task_specific_params = self.model.config.task_specific_params
        if task_specific_para
...[4506 characters omitted]...
h.Tensor]`: The same as `inputs` but on the proper device.
        """
        return self._ensure_tensor_on_device(inputs, self.device)

    def _ensure_tensor_on_device(self, inputs, device):
        if isinstance(inputs, ModelOutput):
            return ModelOutput(
                {name: self._ensure_tensor_on_device(tensor, device) for name, tensor in inputs.items()}
            )
        elif isinstance(inputs, dict):
            return {name: self._ensure_tensor_on_device(tensor, device) for name, tensor in inputs.items()}
        elif isinstance(inputs, UserDict):
            return UserDict({name: self._ensure_tensor_on_device(tensor, device) for name, tensor in inputs.items()})
        elif isinstance(inputs, list):
            return [self._ensure_tensor_on_device(item, device) for item in inputs]
        elif isinstance(inputs, tuple):
            return tuple([self._ensure_tensor_on_device(item, device) for item in inputs])
        elif isinstance(inputs, torch.Tensor):
            if device == torch.device("cpu") and inputs.dtype in {torch.float16, torch.bfloat16}:
                inputs = inputs.float()
            return inputs.to(device)
        else:
            return inputs

    def check_model_type(self, supported_models: Union[List[str], dict]):
        """
        Check if the model class is in supported by the pipeline.

        Args:
            supported_models (`List[str]` or `dict`):
                The list of models supported by the pipeline, or a dictionary with model class values.
        """
        if not isinstance(supported_models, list):  # Create from a model mapping
            supported_models_names = []
src/transformers/pipelines/image_segmentation.py:149:            inputs = self.image_processor(images=[image], return_tensors="pt", **kwargs)
src/transformers/pipelines/image_segmentation.py:157:            inputs = self.image_processor(images=[image], return_tensors="pt")
src/transformers/pipelines/image_segmentation.py:171:        if subtask in {"panoptic", None} and hasattr(self.image_processor, "post_process_panoptic_segmentation"):
src/transformers/pipelines/image_segmentation.py:172:            fn = self.image_processor.post_process_panoptic_segmentation
src/transformers/pipelines/image_segmentation.py:173:        elif subtask in {"instance", None} and hasattr(self.image_processor, "post_process_instance_segmentation"):
src/transformers/pipelines/image_segmentation.py:174:            fn = self.image_processor.post_process_instance_segmentation
src/transformers/pipelines/image_segmentation.py:195:        elif subtask in {"semantic", None} and hasattr(self.image_processor, "post_process_semantic_segmentation"):
src/transformers/pipelines/image_segmentation.py:196:            outputs = self.image_processor.post_process_semantic_segmentation(
src/transformers/pipelines/video_classification.py:103:        model_inputs = self.image_processor(video, return_tensors=self.framework)
src/transformers/pipelines/zero_shot_audio_classification.py:108:            audio = ffmpeg_read(audio, self.feature_extractor.sampling_rate)
src/transformers/pipelines/zero_shot_audio_classification.py:115:        inputs = self.feature_extractor(
src/transformers/pipelines/zero_shot_audio_classification.py:116:            [audio], sampling_rate=self.feature_extractor.sampling_rate, return_tensors="pt"
src/transformers/pipelines/visual_question_answering.py:122:        image_features = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/mask_generation.py:186:        target_size = self.image_processor.size["longest_edge"]
src/transformers/pipelines/mask_generation.py:187:        crop_boxes, grid_points, cropped_images, input_labels = self.image_processor.generate_crop_boxes(
src/transformers/pipelines/mask_generation.py:190:        model_inputs = self.image_processor(images=cropped_images, return_tensors="pt")
src/transformers/pipelines/mask_generation.py:238:        masks = self.image_processor.post_process_masks(
src/transformers/pipelines/mask_generation.py:242:        masks, iou_scores, boxes = self.image_processor.filter_masks(
src/transformers/pipelines/mask_generation.py:276:        output_masks, iou_scores, rle_mask, bounding_boxes = self.image_processor.post_process_for_mask_generation(
src/transformers/pipelines/document_question_answering.py:296:            if self.image_processor is not None:
src/transformers/pipelines/document_question_answering.py:297:                image_features.update(self.image_processor(images=image, return_tensors=self.framework))
src/transformers/pipelines/document_question_answering.py:298:            elif self.feature_extractor is not None:
src/transformers/pipelines/document_question_answering.py:299:                image_features.update(self.feature_extractor(images=image, return_tensors=self.framework))
src/transformers/pipelines/automatic_speech_recognition.py:221:        self.feature_extractor = feature_extractor
src/transformers/pipelines/automatic_speech_recognition.py:433:            inputs = ffmpeg_read(inputs, self.feature_extractor.sampling_rate)
src/transformers/pipelines/automatic_speech_recognition.py:456:            if in_sampling_rate != self.feature_extractor.sampling_rate:
src/transformers/pipelines/automatic_speech_recognition.py:466:                    torch.from_numpy(inputs), in_sampling_rate, self.feature_extractor.sampling_rate
src/transformers/pipelines/automatic_speech_recognition.py:468:                ratio = self.feature_extractor.sampling_rate / in_sampling_rate
src/transformers/pipelines/automatic_speech_recognition.py:496:            chunk_len = int(round(chunk_length_s * self.feature_extractor.sampling_rate / align_to) * align_to)
src/transformers/pipelines/automatic_speech_recognition.py:497:            stride_left = int(round(stride_length_s[0] * self.feature_extractor.sampling_rate / align_to) * align_to)
src/transformers/pipelines/automatic_speech_recognition.py:498:            stride_right = int(round(stride_length_s[1] * self.feature_extractor.sampling_rate / align_to) * align_to)
src/transformers/pipelines/automatic_speech_recognition.py:506:                inputs, self.feature_extractor, chunk_len, stride_left, stride_right, rescale, self.torch_dtype
src/transformers/pipelines/automatic_speech_recognition.py:510:            processed = self.feature_extractor(
src/transformers/pipelines/automatic_speech_recognition.py:511:                inputs, sampling_rate=self.feature_extractor.sampling_rate, return_tensors="pt"
src/transformers/pipelines/automatic_speech_recognition.py:614:            time_precision = self.feature_extractor.chunk_length / self.model.config.max_source_positions
src/transformers/pipelines/automatic_speech_recognition.py:616:            sampling_rate = self.feature_extractor.sampling_rate
src/transformers/pipelines/automatic_speech_recognition.py:662:                start /= self.feature_extractor.sampling_rate
src/transformers/pipelines/automatic_speech_recognition.py:665:                stop /= self.feature_extractor.sampling_rate
src/transformers/pipelines/image_to_text.py:126:                model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/image_to_text.py:133:                model_inputs = self.image_processor(images=image, header_text=prompt, return_tensors=self.framework)
src/transformers/pipelines/image_to_text.py:137:                model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/image_to_text.py:145:            model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/object_detection.py:109:        inputs = self.image_processor(images=[image], return_tensors="pt")
src/transformers/pipelines/object_detection.py:149:            raw_annotations = self.image_processor.post_process_object_detection(model_outputs, threshold, target_size)
src/transformers/pipelines/image_classification.py:110:        model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/zero_shot_object_detection.py:158:            image_features = self.image_processor(image, return_tensors=self.framework)
src/transformers/pipelines/zero_shot_object_detection.py:182:            outputs = self.image_processor.post_process_object_detection(
src/transformers/pipelines/zero_shot_image_classification.py:120:        inputs = self.image_processor(images=[image], return_tensors=self.framework)
src/transformers/pipelines/depth_estimation.py:96:        model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/base.py:773:        self.feature_extractor = feature_extractor
src/transformers/pipelines/base.py:774:        self.image_processor = image_processor
src/transformers/pipelines/base.py:824:        if self.image_processor is None and self.feature_extractor is not None:
src/transformers/pipelines/base.py:825:            if isinstance(self.feature_extractor, BaseImageProcessor):
src/transformers/pipelines/base.py:829:                self.image_processor = self.feature_extractor
src/transformers/pipelines/base.py:872:        if self.feature_extractor is not None:
src/transformers/pipelines/base.py:873:            self.feature_extractor.save_pretrained(save_directory)
src/transformers/pipelines/base.py:1059:        feature_extractor = self.feature_extractor if self.feature_extractor is not None else self.image_processor
src/transformers/pipelines/base.py:1171:        feature_extractor = self.feature_extractor if self.feature_extractor is not None else self.image_processor
src/transformers/pipelines/audio_classification.py:158:            inputs = ffmpeg_read(inputs, self.feature_extractor.sampling_rate)
src/transformers/pipelines/audio_classification.py:177:            if in_sampling_rate != self.feature_extractor.sampling_rate:

~~~

#### 3. bash

~~~
sed -n 832,975p src/transformers/pipelines/__init__.py; sed -n 95,145p tests/pipelines/test_pipelines_common.py; sed -n 700,760p tests/pipelines/test_pipelines_common.py; git diff | head -30
~~~

**Result 3**

~~~
exit code 0, 1.2s
        )

    model_config = model.config
    hub_kwargs["_commit_hash"] = model.config._commit_hash
    load_tokenizer = type(model_config) in TOKENIZER_MAPPING or model_config.tokenizer_class is not None
    load_feature_extractor = type(model_config) in FEATURE_EXTRACTOR_MAPPING or feature_extractor is not None
    load_image_processor = type(model_config) in IMAGE_PROCESSOR_MAPPING or image_processor is not None

    # If `model` (instance of `PretrainedModel` instead of `str`) is passed (and/or same for config), while
    # `image_processor` or `feature_extractor` is `None`, the loading will fail. This happens particularly for some
    # vision tasks when calling `pipeline()` with `model` and only one of the `image_processor` and `feature_extractor`.
    # TODO: we need to make `NO_IMAGE_PROCESSOR_TASKS` and `NO_FEATURE_EXTRACTOR_TASKS` more robust to avoid such issue.
    # This block is only temporarily to make CI green.
    if load_image_processor and load_feature_extractor:
        load_feature_extractor = False

    if (
        tokenizer is None
        and not load_tokenizer
        and normalized_task not in NO_TOKENIZER_TASKS
        # Using class name to avoid importing the real class.
        and model_config.__class__.__name__ in MULTI_MODEL_CONFIGS
    ):
        # This is a special category of models, that are fusions of multiple models
        # so the model_config might not define a tokenizer, but it seems to be
        # necessary for the task, so we're force-trying to load it.
        load_tokenizer = True
    if (
        image_processor is None
        and not load_image_processor
        and normalized_task not in NO_IMAGE_PROCESSOR_TASKS
        # Using class name to avoid importing the real class.
        and model_config.__class__.__name__ in MULTI_MODEL_CONFIGS
        and normalized_task != "automatic-speech-recognition"
    ):
        # This is a special category of models, that are fusions of multiple models
        # so the model_config might not define a tokenizer, but it seems to be
        # necessary for the task, so we're force-trying to load it.
        load_image_processor = True
    if (
        feature_extractor is None
        and not load_feature_extractor
        and normalized_task not in NO_FEATURE_EXTRACTOR_TASKS
        # Using class name to avoid importing the real class.
        and model_config.__class__.__name__ in MULTI_MODEL_CONFIGS
    ):
        # This is a special category of models, that are fusions of multiple models
        # so the model_config might not define a tokenizer, but it seems to be
        # necessary for the task, so we're force-trying to load it.
        load_feature_extractor = True

    if task in NO_TOKENIZER_TASKS:
        # These will never require a tokenizer.
        # the model on the other hand might have a tokenizer, but
        # the files could be missing from the hub, instead of failing
        # on such repos, we just force to not load it.
        load_tokenizer = False

    if task in NO_FEATURE_EXTRACTOR_TASKS:
        load_feature_extractor = False
    if task in NO_IMAGE_PROCESSOR_TASKS:
        load_image_processor = False

    if load_tokenizer:
        # Try to infer tokenizer from model or config name (if provided as str)
        if tokenizer is None:
            if isinstance(model_name, str):
                tokenizer = model_name
            elif isinstance(config, str):
                tokenizer = config
            else:
                # Impossible to guess what is the right tokenizer here
                raise Exception(
                    "Impossible to guess which tokenizer to use. "
                    "Please provide a PreTrainedTokenizer class or a path/identifier to a pretrained tokenizer."
                )

        # Instantiate tokenizer if needed
        if isinstance(tokenizer, (str, tuple)):
            if isinstance(tokenizer, tuple):
                # For tuple we have (tokenizer name, {kwargs})
                use_fast = tokenizer[1].pop("use_fast", use_fast)
                tokenizer_identifier = tokenizer[0]
                tokenizer_kwargs = tokenizer[1]
            else:
                tokenizer_identifier = tokenizer
                tokenizer_kwargs = model_kwargs.copy()
                tokenizer_kwargs.pop("torch_dtype", None)

            tokenizer = AutoTokenizer.from_pretrained(
                tokenizer_identifier, use_fast=use_fast, _from_pipeline=task, **hub_kwargs, **tokenizer_kwargs
            )

    if load_image_processor:
        # Try to infer image processor from model or config name (if provided as str)
        if image_processor is None:
            if isinstance(model_name, str):
                image_processor = model_name
            elif isinstance(config, str):
                image_processor = config
            # Backward compatibility, as `feature_extractor` used to be the name
            # for `ImageProcessor`.
            elif feature_extractor is not None and isinstance(feature_extractor, BaseImageProcessor):
                image_processor = feature_extractor
            else:
                # Impossible to guess what is the right image_processor here
                raise Exception(
                    "Impossible to guess which image processor to use. "
                    "Please provide a PreTrainedImageProcessor class or a path/identifier "
                    "to a pretrained image processor."
                )

        # Instantiate image_processor if needed
        if isinstance(image_processor, (str, tuple)):
            image_processor = AutoImageProcessor.from_pretrained(
                image_processor, _from_pipeline=task, **hub_kwargs, **model_kwargs
            )

    if load_feature_extractor:
        # Try to infer feature extractor from model or config name (if provided as str)
        if feature_extractor is None:
            if isinstance(model_name, str):
                feature_extractor = model_name
            elif isinstance(config, str):
                feature_extractor = config
            else:
                # Impossible to guess what is the right feature_extractor here
                raise Exception(
                    "Impossible to guess which feature extractor to use. "
                    "Please provide a PreTrainedFeatureExtractor class or a path/identifier "
                    "to a pretrained feature extractor."
                )

        # Instantiate feature_extractor if needed
        if isinstance(feature_extractor, (str, tuple)):
            feature_extractor = AutoFeatureExtractor.from_pretrained(
                feature_extractor, _from_pipeline=task, **hub_kwargs, **model_kwargs
            )

            if (
                feature_extractor._processor_class
                and feature_extractor._processor_class.endswith("WithLM")
                and isinstance(model_name, str)
            ):

            def __len__(self):
                return 3

            def __getitem__(self, i):
                return self.data[i]

        text_classifier = pipeline(
            task="text-classification", model="hf-internal-testing/tiny-random-distilbert", framework="pt"
        )
        dataset = MyDataset()
        for output in text_classifier(dataset):
            self.assertEqual(output, {"label": ANY(str), "score": ANY(float)})

    @require_torch
    def test_check_task_auto_inference(self):
        pipe = pipeline(model="hf-internal-testing/tiny-random-distilbert")

        self.assertIsInstance(pipe, TextClassificationPipeline)

    @require_torch
    def test_pipeline_batch_size_global(self):
        pipe = pipeline(model="hf-internal-testing/tiny-random-distilbert")
        self.assertEqual(pipe._batch_size, None)
        self.assertEqual(pipe._num_workers, None)

        pipe = pipeline(model="hf-internal-testing/tiny-random-distilbert", batch_size=2, num_workers=1)
        self.assertEqual(pipe._batch_size, 2)
        self.assertEqual(pipe._num_workers, 1)

    @require_torch
    def test_pipeline_pathlike(self):
        pipe = pipeline(model="hf-internal-testing/tiny-random-distilbert")
        with tempfile.TemporaryDirectory() as d:
            pipe.save_pretrained(d)
            path = Path(d)
            newpipe = pipeline(task="text-classification", model=path)
        self.assertIsInstance(newpipe, TextClassificationPipeline)

    @require_torch
    def test_pipeline_override(self):
        class MyPipeline(TextClassificationPipeline):
            pass

        text_classifier = pipeline(model="hf-internal-testing/tiny-random-distilbert", pipeline_class=MyPipeline)

        self.assertIsInstance(text_classifier, MyPipeline)

    def test_check_task(self):
        task = get_task("gpt2")
        self.assertEqual(task, "text-generation")
        self.assertEqual(task_def["impl"], PairClassificationPipeline)
        self.assertEqual(task_def["default"], {"model": {"pt": "hf-internal-testing/tiny-random-distilbert"}})

        # Clean registry for next tests.
        del PIPELINE_REGISTRY.supported_tasks["custom-text-classification"]

    @require_torch_or_tf
    def test_dynamic_pipeline(self):
        PIPELINE_REGISTRY.register_pipeline(
            "pair-classification",
            pipeline_class=PairClassificationPipeline,
            pt_model=AutoModelForSequenceClassification if is_torch_available() else None,
            tf_model=TFAutoModelForSequenceClassification if is_tf_available() else None,
        )

        classifier = pipeline("pair-classification", model="hf-internal-testing/tiny-random-bert")

        # Clean registry as we won't need the pipeline to be in it for the rest to work.
        del PIPELINE_REGISTRY.supported_tasks["pair-classification"]

        with tempfile.TemporaryDirectory() as tmp_dir:
            classifier.save_pretrained(tmp_dir)
            # checks
            self.assertDictEqual(
                classifier.model.config.custom_pipelines,
                {
                    "pair-classification": {
                        "impl": "custom_pipeline.PairClassificationPipeline",
                        "pt": ("AutoModelForSequenceClassification",) if is_torch_available() else (),
                        "tf": ("TFAutoModelForSequenceClassification",) if is_tf_available() else (),
                    }
                },
            )
            # Fails if the user forget to pass along `trust_remote_code=True`
            with self.assertRaises(ValueError):
                _ = pipeline(model=tmp_dir)

            new_classifier = pipeline(model=tmp_dir, trust_remote_code=True)
            # Using trust_remote_code=False forces the traditional pipeline tag
            old_classifier = pipeline("text-classification", model=tmp_dir, trust_remote_code=False)
        # Can't make an isinstance check because the new_classifier is from the PairClassificationPipeline class of a
        # dynamic module
        self.assertEqual(new_classifier.__class__.__name__, "PairClassificationPipeline")
        self.assertEqual(new_classifier.task, "pair-classification")
        results = new_classifier("I hate you", second_text="I love you")
        self.assertDictEqual(
            nested_simplify(results),
            {"label": "LABEL_0", "score": 0.505, "logits": [-0.003, -0.024]},
        )

        self.assertEqual(old_classifier.__class__.__name__, "TextClassificationPipeline")
        self.assertEqual(old_classifier.task, "text-classification")
        results = old_classifier("I hate you", text_pair="I love you")
        self.assertListEqual(
            nested_simplify(results),
            [{"label": "LABEL_0", "score": 0.505}],
        )

    @require_torch_or_tf
    def test_cached_pipeline_has_minimum_calls_to_head(self):
        # Make sure we have cached the pipeline.
diff --git a/setup.py b/setup.py
index b95ec018f..49e98c869 100644
--- a/setup.py
+++ b/setup.py
@@ -97,7 +97,7 @@ if stale_egg_info.exists():
 _deps = [
     "Pillow<10.0.0",
     "accelerate>=0.20.3",
-    "av==9.2.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
+    "av==10.0.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
     "beautifulsoup4",
     "black~=23.1",
     "codecarbon==1.2.0",

~~~

#### 4. bash

~~~
sed -n 15,130p tests/pipelines/test_pipelines_image_segmentation.py; grep -n "    def test_\|^    @" tests/pipelines/test_pipelines_image_segmentation.py; grep -n "def save_pretrained" -B3 -A25 src/transformers/pipelines/*.py | grep -v base.py; git log --oneline -5 -- tests/pipelines/test_pipelines_image_segmentation.py; ls ~/.cache/huggingface/hub 2>/dev/null | head -50; python -c "import transformers,torch;print(transformers.__file__,torch.__version__)"; pip list 2>/dev/null | grep -i "timm\|tensorflow\|pillow"
~~~

**Result 4**

~~~
exit code 0, 23.9s
import hashlib
import unittest
from typing import Dict

import datasets
import numpy as np
import requests
from datasets import load_dataset

from transformers import (
    MODEL_FOR_IMAGE_SEGMENTATION_MAPPING,
    MODEL_FOR_INSTANCE_SEGMENTATION_MAPPING,
    MODEL_FOR_SEMANTIC_SEGMENTATION_MAPPING,
    AutoImageProcessor,
    AutoModelForImageSegmentation,
    AutoModelForInstanceSegmentation,
    DetrForSegmentation,
    ImageSegmentationPipeline,
    MaskFormerForInstanceSegmentation,
    is_vision_available,
    pipeline,
)
from transformers.testing_utils import (
    is_pipeline_test,
    nested_simplify,
    require_tf,
    require_timm,
    require_torch,
    require_vision,
    slow,
)

from .test_pipelines_common import ANY


if is_vision_available():
    from PIL import Image
else:

    class Image:
        @staticmethod
        def open(*args, **kwargs):
            pass


def hashimage(image: Image) -> str:
    m = hashlib.md5(image.tobytes())
    return m.hexdigest()[:10]


def mask_to_test_readable(mask: Image) -> Dict:
    npimg = np.array(mask)
    white_pixels = (npimg == 255).sum()
    shape = npimg.shape
    return {"hash": hashimage(mask), "white_pixels": white_pixels, "shape": shape}


def mask_to_test_readable_only_shape(mask: Image) -> Dict:
    npimg = np.array(mask)
    shape = npimg.shape
    return {"shape": shape}


@is_pipeline_test
@require_vision
@require_timm
@require_torch
class ImageSegmentationPipelineTests(unittest.TestCase):
    model_mapping = dict(
        (list(MODEL_FOR_IMAGE_SEGMENTATION_MAPPING.items()) if MODEL_FOR_IMAGE_SEGMENTATION_MAPPING else [])
        + (MODEL_FOR_SEMANTIC_SEGMENTATION_MAPPING.items() if MODEL_FOR_SEMANTIC_SEGMENTATION_MAPPING else [])
        + (MODEL_FOR_INSTANCE_SEGMENTATION_MAPPING.items() if MODEL_FOR_INSTANCE_SEGMENTATION_MAPPING else [])
    )

    def get_test_pipeline(self, model, tokenizer, processor):
        image_segmenter = ImageSegmentationPipeline(model=model, image_processor=processor)
        return image_segmenter, [
            "./tests/fixtures/tests_samples/COCO/000000039769.png",
            "./tests/fixtures/tests_samples/COCO/000000039769.png",
        ]

    def run_pipeline_test(self, image_segmenter, examples):
        outputs = image_segmenter(
            "./tests/fixtures/tests_samples/COCO/000000039769.png",
            threshold=0.0,
            mask_threshold=0,
            overlap_mask_area_threshold=0,
        )
        self.assertIsInstance(outputs, list)
        n = len(outputs)
        if isinstance(image_segmenter.model, (MaskFormerForInstanceSegmentation, DetrForSegmentation)):
            # Instance segmentation (maskformer, and detr) have a slot for null class
            # and can output nothing even with a low threshold
            self.assertGreaterEqual(n, 0)
        else:
            self.assertGreaterEqual(n, 1)
        # XXX: PIL.Image implements __eq__ which bypasses ANY, so we inverse the comparison
        # to make it work
        self.assertEqual([{"score": ANY(float, type(None)), "label": ANY(str), "mask": ANY(Image.Image)}] * n, outputs)

        dataset = datasets.load_dataset("hf-internal-testing/fixtures_image_utils", "image", split="test")

        # RGBA
        outputs = image_segmenter(dataset[0]["file"], threshold=0.0, mask_threshold=0, overlap_mask_area_threshold=0)
        m = len(outputs)
        self.assertEqual([{"score": ANY(float, type(None)), "label": ANY(str), "mask": ANY(Image.Image)}] * m, outputs)
        # LA
        outputs = image_segmenter(dataset[1]["file"], threshold=0.0, mask_threshold=0, overlap_mask_area_threshold=0)
        m = len(outputs)
        self.assertEqual([{"score": ANY(float, type(None)), "label": ANY(str), "mask": ANY(Image.Image)}] * m, outputs)
        # L
        outputs = image_segmenter(dataset[2]["file"], threshold=0.0, mask_threshold=0, overlap_mask_area_threshold=0)
        m = len(outputs)
        self.assertEqual([{"score": ANY(float, type(None)), "label": ANY(str), "mask": ANY(Image.Image)}] * m, outputs)

        if isinstance(image_segmenter.model, DetrForSegmentation):
168:    @require_tf
169:    @unittest.skip("Image segmentation not implemented in TF")
170:    def test_small_model_tf(self):
173:    @require_torch
174:    def test_small_model_pt_no_panoptic(self):
196:    @require_torch
197:    def test_small_model_pt(self):
331:    @require_torch
332:    def test_small_model_pt_semantic(self):
356:    @require_torch
357:    @slow
358:    def test_integration_torch_image_segmentation(self):
493:    @require_torch
494:    @slow
495:    def test_threshold(self):
556:    @require_torch
557:    @slow
558:    def test_maskformer(self):
616:    @require_torch
617:    @slow
618:    def test_oneformer(self):
80e3b3636 Really fix quality due to ruff release
ef28df057 Fix quality due to ruff release
50a8ed3ee Mark pipeline tests to skip them easily (#21887)
871c31a6f 🔥Rework pipeline testing by removing `PipelineTestCaseMeta` 🚀 (#21516)
6f79d2644 Update quality tooling for formatting (#21480)
/testbed/src/transformers/__init__.py 2.5.1+cpu
Pillow                       9.5.0
tensorflow                   2.14.1
tensorflow-estimator         2.14.0
tensorflow-hub               0.16.1
tensorflow-io-gcs-filesystem 0.37.1
tensorflow-text              2.14.0
timm                         1.0.19

~~~

#### 5. bash

~~~
sed -n 15,75p tests/pipelines/test_pipelines_common.py; sed -n 173,200p tests/pipelines/test_pipelines_image_segmentation.py; sed -n 616,660p tests/pipelines/test_pipelines_image_segmentation.py; grep -n "Config(" -A22 tests/models/detr/test_modeling_detr.py | head -70; grep -rn "NO_IMAGE_PROCESSOR_TASKS\|NO_FEATURE_EXTRACTOR_TASKS" src/transformers/pipelines/__init__.py
~~~

**Result 5**

~~~
exit code 0, 1.0s
import gc
import logging
import os
import sys
import tempfile
import unittest
from pathlib import Path

import datasets
import numpy as np
from huggingface_hub import HfFolder, Repository, create_repo, delete_repo
from requests.exceptions import HTTPError

from transformers import (
    AutoModelForSequenceClassification,
    AutoTokenizer,
    DistilBertForSequenceClassification,
    TextClassificationPipeline,
    TFAutoModelForSequenceClassification,
    pipeline,
)
from transformers.pipelines import PIPELINE_REGISTRY, get_task
from transformers.pipelines.base import Pipeline, _pad
from transformers.testing_utils import (
    TOKEN,
    USER,
    CaptureLogger,
    RequestCounter,
    is_pipeline_test,
    is_staging_test,
    nested_simplify,
    require_tensorflow_probability,
    require_tf,
    require_torch,
    require_torch_gpu,
    require_torch_or_tf,
    slow,
)
from transformers.utils import direct_transformers_import, is_tf_available, is_torch_available
from transformers.utils import logging as transformers_logging


sys.path.append(str(Path(__file__).parent.parent.parent / "utils"))

from test_module.custom_pipeline import PairClassificationPipeline  # noqa E402


logger = logging.getLogger(__name__)


PATH_TO_TRANSFORMERS = os.path.join(Path(__file__).parent.parent.parent, "src/transformers")


# Dynamically import the Transformers module to grab the attribute classes of the processor form their names.
transformers_module = direct_transformers_import(PATH_TO_TRANSFORMERS)


class ANY:
    def __init__(self, *_types):
        self._types = _types

    @require_torch
    def test_small_model_pt_no_panoptic(self):
        model_id = "hf-internal-testing/tiny-random-mobilevit"
        # The default task is `image-classification` we need to override
        pipe = pipeline(task="image-segmentation", model=model_id)

        # This model does NOT support neither `instance` nor  `panoptic`
        # We should error out
        with self.assertRaises(ValueError) as e:
            pipe("http://images.cocodataset.org/val2017/000000039769.jpg", subtask="panoptic")
        self.assertEqual(
            str(e.exception),
            "Subtask panoptic is not supported for model <class"
            " 'transformers.models.mobilevit.modeling_mobilevit.MobileViTForSemanticSegmentation'>",
        )
        with self.assertRaises(ValueError) as e:
            pipe("http://images.cocodataset.org/val2017/000000039769.jpg", subtask="instance")
        self.assertEqual(
            str(e.exception),
            "Subtask instance is not supported for model <class"
            " 'transformers.models.mobilevit.modeling_mobilevit.MobileViTForSemanticSegmentation'>",
        )

    @require_torch
    def test_small_model_pt(self):
        model_id = "hf-internal-testing/tiny-detr-mobilenetsv3-panoptic"

        model = AutoModelForImageSegmentation.from_pretrained(model_id)
    @require_torch
    @slow
    def test_oneformer(self):
        image_segmenter = pipeline(model="shi-labs/oneformer_ade20k_swin_tiny")

        image = load_dataset("hf-internal-testing/fixtures_ade20k", split="test")
        file = image[0]["file"]
        outputs = image_segmenter(file, threshold=0.99)
        # Shortening by hashing
        for o in outputs:
            o["mask"] = mask_to_test_readable(o["mask"])

        self.assertEqual(
            nested_simplify(outputs, decimals=4),
            [
                {
                    "score": 0.9981,
                    "label": "grass",
                    "mask": {"hash": "3a92904d4c", "white_pixels": 118131, "shape": (512, 683)},
                },
                {
                    "score": 0.9992,
                    "label": "sky",
                    "mask": {"hash": "fa2300cc9a", "white_pixels": 231565, "shape": (512, 683)},
                },
            ],
        )

        # Different task
        outputs = image_segmenter(file, threshold=0.99, subtask="instance")
        # Shortening by hashing
        for o in outputs:
            o["mask"] = mask_to_test_readable(o["mask"])

        self.assertEqual(
            nested_simplify(outputs, decimals=4),
            [
                {
                    "score": 0.9991,
                    "label": "sky",
                    "mask": {"hash": "8b1ffad016", "white_pixels": 230566, "shape": (512, 683)},
                },
                {
                    "score": 0.9981,
                    "label": "grass",
109:        resnet_config = ResNetConfig(
110-            num_channels=3,
111-            embeddings_size=10,
112-            hidden_sizes=[10, 20, 30, 40],
113-            depths=[1, 1, 2, 1],
114-            hidden_act="relu",
115-            num_labels=3,
116-            out_features=["stage2", "stage3", "stage4"],
117-            out_indices=[2, 3, 4],
118-        )
119:        return DetrConfig(
120-            d_model=self.hidden_size,
121-            encoder_layers=self.num_hidden_layers,
122-            decoder_layers=self.num_hidden_layers,
123-            encoder_attention_heads=self.num_attention_heads,
124-            decoder_attention_heads=self.num_attention_heads,
125-            encoder_ffn_dim=self.intermediate_size,
126-            decoder_ffn_dim=self.intermediate_size,
127-            dropout=self.hidden_dropout_prob,
128-            attention_dropout=self.attention_probs_dropout_prob,
129-            num_queries=self.num_queries,
130-            num_labels=self.num_labels,
131-            use_timm_backbone=False,
132-            backbone_config=resnet_config,
133-        )
134-
135-    def prepare_config_and_inputs_for_common(self):
136-        config, pixel_values, pixel_mask, labels = self.prepare_config_and_inputs()
137-        inputs_dict = {"pixel_values": pixel_values, "pixel_mask": pixel_mask}
138-        return config, inputs_dict
139-
140-    def create_and_check_detr_model(self, config, pixel_values, pixel_mask, labels):
141-        model = DetrModel(config=config)
399:NO_FEATURE_EXTRACTOR_TASKS = set()
400:NO_IMAGE_PROCESSOR_TASKS = set()
410:        NO_FEATURE_EXTRACTOR_TASKS.add(task)
411:        NO_IMAGE_PROCESSOR_TASKS.add(task)
416:        NO_IMAGE_PROCESSOR_TASKS.add(task)
843:    # TODO: we need to make `NO_IMAGE_PROCESSOR_TASKS` and `NO_FEATURE_EXTRACTOR_TASKS` more robust to avoid such issue.
862:        and normalized_task not in NO_IMAGE_PROCESSOR_TASKS
874:        and normalized_task not in NO_FEATURE_EXTRACTOR_TASKS
890:    if task in NO_FEATURE_EXTRACTOR_TASKS:
892:    if task in NO_IMAGE_PROCESSOR_TASKS:

~~~

**Assistant**

~~~
Now the tests, before the source change. The issue's example needs the hub, so it goes in as a `@slow` test. The other cases use tiny models built locally, so they run offline.
~~~

#### 6. bash

~~~
grep -n "^    def test_oneformer" -A200 tests/pipelines/test_pipelines_image_segmentation.py | tail -25; grep -n "test_pipeline_override" -B3 tests/pipelines/test_pipelines_common.py; grep -n "type: \"multimodal\"\|\"type\":" src/transformers/pipelines/__init__.py | sort | uniq -c | head -40; sed -n 1,60p src/transformers/pipelines/image_classification.py | grep import
~~~

**Result 6**

~~~
exit code 0, 0.9s
692-                    "label": "tree",
693-                    "mask": {"hash": "7c9544bcac", "white_pixels": 16263, "shape": (512, 683)},
694-                },
695-                {
696-                    "score": None,
697-                    "label": "road, route",
698-                    "mask": {"hash": "2c7704e491", "white_pixels": 2143, "shape": (512, 683)},
699-                },
700-                {
701-                    "score": None,
702-                    "label": "grass",
703-                    "mask": {"hash": "bf6c2867e0", "white_pixels": 53040, "shape": (512, 683)},
704-                },
705-                {
706-                    "score": None,
707-                    "label": "plant",
708-                    "mask": {"hash": "93c4b7199e", "white_pixels": 3335, "shape": (512, 683)},
709-                },
710-                {
711-                    "score": None,
712-                    "label": "house",
713-                    "mask": {"hash": "93ec419ad5", "white_pixels": 60, "shape": (512, 683)},
714-                },
715-            ],
716-        )
132-        self.assertIsInstance(newpipe, TextClassificationPipeline)
133-
134-    @require_torch
135:    def test_pipeline_override(self):
      1 160:        "type": "audio",
      1 167:        "type": "multimodal",
      1 174:        "type": "text",
      1 181:        "type": "multimodal",
      1 193:        "type": "text",
      1 205:        "type": "text",
      1 217:        "type": "text",
      1 229:        "type": "text",
      1 238:        "type": "multimodal",
      1 247:        "type": "multimodal",
      1 254:        "type": "text",
      1 261:        "type": "text",
      1 273:        "type": "text",
      1 280:        "type": "text",
      1 287:        "type": "text",
      1 297:        "type": "text",
      1 309:        "type": "multimodal",
      1 320:        "type": "multimodal",
      1 329:        "type": "text",
      1 341:        "type": "image",
      1 348:        "type": "multimodal",
      1 360:        "type": "multimodal",
      1 367:        "type": "multimodal",
      1 374:        "type": "multimodal",
      1 381:        "type": "image",
      1 388:        "type": "video",
      1 395:        "type": "multimodal",
from typing import List, Union
from ..utils import (
from .base import PIPELINE_INIT_ARGS, Pipeline
    from PIL import Image
    from ..image_utils import load_image
    import tensorflow as tf
    from ..models.auto.modeling_tf_auto import TF_MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES
    from ..tf_utils import stable_softmax
    from ..models.auto.modeling_auto import MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES
    >>> from transformers import pipeline

~~~

#### 7. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_image_segmentation.py",
 "old": "    @require_torch\n    def test_small_model_pt(self):",
 "new": "    @require_torch\n    def test_save_load(self):\n        backbone_config = ResNetConfig(\n            embeddings_size=10,\n            hidden_sizes=[10, 20, 30, 40],\n            depths=[1, 1, 2, 1],\n            out_features=[\"stage1\", \"stage2\", \"stage3\", \"stage4\"],\n        )\n        config = DetrConfig(\n            d_model=16,\n            encoder_layers=1,\n            decoder_layers=1,\n            encoder_attention_heads=2,\n            decoder_attention_heads=2,\n            encoder_ffn_dim=4,\n            decoder_ffn_dim=4,\n            num_queries=5,\n            use_timm_backbone=False,\n            backbone_config=backbone_config,\n        )\n        image_processor = DetrImageProcessor(\n            format=\"coco_panoptic\", size={\"shortest_edge\": 32, \"longest_edge\": 64}, image_mean=[0.1, 0.2, 0.3]\n        )\n        image_segmenter = pipeline(\n            task=\"image-segmentation\", model=DetrForSegmentation(config), image_processor=image_processor\n        )\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            image_segmenter.save_pretrained(tmpdirname)\n            reloaded = pipeline(task=\"image-segmentation\", model=tmpdirname)\n\n        self.assertIsInstance(reloaded, ImageSegmentationPipeline)\n        self.assertIsInstance(reloaded.image_processor, DetrImageProcessor)\n        self.assertEqual(reloaded.image_processor.to_dict(), image_processor.to_dict())\n\n    @require_torch\n    @slow\n    def test_save_load_from_hub(self):\n        segmenter = pipeline(\n            task=\"image-segmentation\", model=\"facebook/detr-resnet-50-panoptic\", revision=\"fc15262\"\n        )\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            segmenter.save_pretrained(tmpdirname)\n            reloaded = pipeline(\"image-segmentation\", model=tmpdirname)\n        self.assertEqual(reloaded.image_processor.to_dict(), segmenter.image_processor.to_dict())\n\n    @require_torch\n    def test_small_model_pt(self):"
}
~~~

#### 8. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_image_segmentation.py",
 "old": "import hashlib\nimport unittest",
 "new": "import hashlib\nimport tempfile\nimport unittest"
}
~~~

**Result 7**

~~~
Edited tests/pipelines/test_pipelines_image_segmentation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
Edited tests/pipelines/test_pipelines_image_segmentation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_image_segmentation.py",
 "old": "    DetrForSegmentation,\n    ImageSegmentationPipeline,\n    MaskFormerForInstanceSegmentation,\n",
 "new": "    DetrConfig,\n    DetrForSegmentation,\n    DetrImageProcessor,\n    ImageSegmentationPipeline,\n    MaskFormerForInstanceSegmentation,\n    ResNetConfig,\n"
}
~~~

**Result 9**

~~~
Edited tests/pipelines/test_pipelines_image_segmentation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_common.py",
 "old": "    @require_torch\n    def test_pipeline_override(self):",
 "new": "    def _get_tiny_vit(self):\n        config = ViTConfig(\n            hidden_size=8, num_hidden_layers=1, num_attention_heads=2, intermediate_size=8, image_size=8, patch_size=4\n        )\n        return ViTForImageClassification(config)\n\n    @require_torch\n    @require_vision\n    def test_save_pretrained_image_processor(self):\n        image_processor = ViTImageProcessor(size={\"height\": 8, \"width\": 8})\n        # `feature_extractor` used to be the name for `image_processor` and is still accepted\n        for name in [\"image_processor\", \"feature_extractor\"]:\n            with self.subTest(name), tempfile.TemporaryDirectory() as d:\n                pipe = pipeline(\"image-classification\", model=self._get_tiny_vit(), **{name: image_processor})\n                pipe.save_pretrained(d)\n                newpipe = pipeline(\"image-classification\", model=d)\n                self.assertEqual(newpipe.image_processor.to_dict(), image_processor.to_dict())\n\n    @require_torch\n    @require_vision\n    def test_save_pretrained_image_processor_and_feature_extractor(self):\n        # Both are saved in the same file: the image processor is the one the pipeline uses and reloads\n        image_processor = ViTImageProcessor(size={\"height\": 8, \"width\": 8})\n        pipe = ImageClassificationPipeline(\n            model=self._get_tiny_vit(),\n            image_processor=image_processor,\n            feature_extractor=Wav2Vec2FeatureExtractor(),\n        )\n        with tempfile.TemporaryDirectory() as d:\n            pipe.save_pretrained(d)\n            newpipe = pipeline(\"image-classification\", model=d)\n        self.assertEqual(newpipe.image_processor.to_dict(), image_processor.to_dict())\n\n    @require_torch\n    def test_save_pretrained_feature_extractor(self):\n        config = Wav2Vec2Config(\n            hidden_size=8,\n            num_hidden_layers=1,\n            num_attention_heads=2,\n            intermediate_size=8,\n            conv_dim=(8, 8),\n            conv_stride=(4, 4),\n            conv_kernel=(4, 4),\n            num_conv_pos_embeddings=4,\n            num_conv_pos_embedding_groups=2,\n        )\n        feature_extractor = Wav2Vec2FeatureExtractor(sampling_rate=8000)\n        pipe = pipeline(\n            \"audio-classification\",\n            model=Wav2Vec2ForSequenceClassification(config),\n            feature_extractor=feature_extractor,\n        )\n        with tempfile.TemporaryDirectory() as d:\n            pipe.save_pretrained(d)\n            newpipe = pipeline(\"audio-classification\", model=d)\n        self.assertEqual(newpipe.feature_extractor.to_dict(), feature_extractor.to_dict())\n\n    @require_torch\n    def test_save_pretrained_without_preprocessor(self):\n        config = DistilBertConfig(vocab_size=10, dim=8, n_layers=1, n_heads=2, hidden_dim=8)\n        pipe = TextClassificationPipeline(model=DistilBertForSequenceClassification(config))\n        with tempfile.TemporaryDirectory() as d:\n            pipe.save_pretrained(d)\n            self.assertIn(\"config.json\", os.listdir(d))\n            self.assertNotIn(\"preprocessor_config.json\", os.listdir(d))\n\n    @require_torch\n    def test_pipeline_override(self):"
}
~~~

**Result 10**

~~~
Edited tests/pipelines/test_pipelines_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_common.py",
 "old": "    DistilBertForSequenceClassification,\n    TextClassificationPipeline,\n    TFAutoModelForSequenceClassification,\n    pipeline,",
 "new": "    DistilBertConfig,\n    DistilBertForSequenceClassification,\n    ImageClassificationPipeline,\n    TextClassificationPipeline,\n    TFAutoModelForSequenceClassification,\n    ViTConfig,\n    ViTForImageClassification,\n    ViTImageProcessor,\n    Wav2Vec2Config,\n    Wav2Vec2FeatureExtractor,\n    Wav2Vec2ForSequenceClassification,\n    pipeline,"
}
~~~

#### 12. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_common.py",
 "old": "    require_torch_or_tf,\n    slow,",
 "new": "    require_torch_or_tf,\n    require_vision,\n    slow,"
}
~~~

**Result 11**

~~~
Edited tests/pipelines/test_pipelines_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "python -m pytest -q tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py -k \"save\" 2>&1 | grep -v Warning | tail -40",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
Edited tests/pipelines/test_pipelines_common.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
exit code 0, 74.8s
    def __init__(self, dim, fpn_dims, context_dim):
        super().__init__()

        if dim % 8 != 0:
>           raise ValueError(
                "The hidden_size + number of attention heads must be divisible by 8 as the number of groups in"
                " GroupNorm is set to 8"
            )
E           ValueError: The hidden_size + number of attention heads must be divisible by 8 as the number of groups in GroupNorm is set to 8

src/transformers/models/detr/modeling_detr.py:1907: ValueError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/tensorflow/python/framework/dtypes.py:35
    from tensorflow.tsl.python.lib.core import pywrap_ml_dtypes

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

src/transformers/utils/generic.py:260
src/transformers/utils/generic.py:260
src/transformers/utils/generic.py:260
tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_feature_extractor
    torch.utils._pytree._register_pytree_node(

tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_feature_extractor
tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor
tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor_and_feature_extractor
    return torch.load(checkpoint_file, map_location=map_location)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor_and_feature_extractor
FAILED tests/pipelines/test_pipelines_image_segmentation.py::ImageSegmentationPipelineTests::test_save_load
3 failed, 2 passed, 1 skipped, 45 deselected, 11 warnings in 22.94s

~~~

**Assistant**

~~~
My DETR test config is invalid (GroupNorm needs matching sizes), so I'll correct that. The two image processor failures need checking to confirm they're the issue's error.
~~~

#### 14. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_image_segmentation.py",
 "old": "            d_model=16,\n            encoder_layers=1,\n            decoder_layers=1,\n            encoder_attention_heads=2,\n            decoder_attention_heads=2,",
 "new": "            d_model=256,\n            encoder_layers=1,\n            decoder_layers=1,\n            encoder_attention_heads=8,\n            decoder_attention_heads=8,"
}
~~~

#### 15. bash

~~~
{
 "command": "python -m pytest -q tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py -k \"save\" 2>&1 | grep \"^E  \\|^FAILED\\|passed\"",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
Edited tests/pipelines/test_pipelines_image_segmentation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
exit code 0, 52.1s
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E                   OSError: /tmp/tmpqdcrshpk does not appear to have a file named preprocessor_config.json. Checkout 'https://huggingface.co//tmp/tmpqdcrshpk/None' for available files.
        (either passed as an argument or loaded from `pretrained_model_name_or_path` if possible), or when it's
E       ValueError: Unrecognized image processor in /tmp/tmpyzlsehm0. Should have a `image_processor_type` key in its preprocessor_config.json of config.json, or one of the following `model_type` keys in its config.json: align, beit, bit, blip, blip-2, bridgetower, chinese_clip, clip, clipseg, conditional_detr, convnext, convnextv2, cvt, data2vec-vision, deformable_detr, deit, deta, detr, dinat, dinov2, donut-swin, dpt, efficientformer, efficientnet, flava, focalnet, git, glpn, groupvit, idefics, imagegpt, instructblip, layoutlmv2, layoutlmv3, levit, mask2former, maskformer, mgp-str, mobilenet_v1, mobilenet_v2, mobilevit, mobilevitv2, nat, oneformer, owlvit, perceiver, pix2struct, poolformer, pvt, regnet, resnet, sam, segformer, swiftformer, swin, swin2sr, swinv2, table-transformer, timesformer, tvlt, upernet, van, videomae, vilt, vit, vit_hybrid, vit_mae, vit_msn, xclip, yolos
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E                   OSError: /tmp/tmpp13m1xu7 does not appear to have a file named preprocessor_config.json. Checkout 'https://huggingface.co//tmp/tmpp13m1xu7/None' for available files.
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_save_pretrained_image_processor_and_feature_extractor
FAILED tests/pipelines/test_pipelines_image_segmentation.py::ImageSegmentationPipelineTests::test_save_load
3 failed, 2 passed, 1 skipped, 45 deselected, 12 warnings in 23.23s

~~~

**Assistant**

~~~
All three failures now come from the bug: `save_pretrained` never writes the image processor.
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/pipelines/base.py",
 "old": "            self.feature_extractor.save_pretrained(save_directory)\n\n        if self.modelcard",
 "new": "            self.feature_extractor.save_pretrained(save_directory)\n\n        # Saved after the feature extractor: both use the same file name, and the image processor takes precedence when\n        # the pipeline is loaded back.\n        if self.image_processor is not None:\n            self.image_processor.save_pretrained(save_directory)\n\n        if self.modelcard"
}
~~~

**Result 16**

~~~
Edited src/transformers/pipelines/base.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/pipelines/base.py",
 "old": "        Save the pipeline's model and tokenizer.\n",
 "new": "        Save the pipeline's model, tokenizer, feature extractor and image processor.\n"
}
~~~

#### 18. bash

~~~
{
 "command": "python -m pytest -q tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py 2>&1 | grep \"^FAILED\\|passed\"; git stash list; python -m black --check src/transformers/pipelines/base.py tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py; python -m ruff src/transformers/pipelines/base.py; git diff --stat",
 "timeout_s": 1500
}
~~~

**Result 17**

~~~
Edited src/transformers/pipelines/base.py (1 replacement(s)).
~~~

**Result 18**

~~~
exit code 0, 67.4s
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                This parameter cannot be used if `securityStatus` or `files_metadata` are passed.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will
...[1574 characters omitted]...
Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
                Dictionary mapping protocol to the URL of the proxy passed to
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
                Dictionary mapping protocol to the URL of the proxy passed to
                data before giving up which is passed to `requests.request`.
        # 1. we passed local_files_only.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_check_task
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_check_task_auto_inference
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_iterator_data
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_iterator_data_tf
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_pipeline_batch_size_global
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_pipeline_iteration
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_pipeline_override
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_pipeline_pathlike
FAILED tests/pipelines/test_pipelines_common.py::CommonPipelineTest::test_unbatch_attentions_hidden_states
FAILED tests/pipelines/test_pipelines_common.py::PipelineScikitCompatTest::test_pipeline_predict_pt
FAILED tests/pipelines/test_pipelines_common.py::PipelineScikitCompatTest::test_pipeline_predict_tf
FAILED tests/pipelines/test_pipelines_common.py::PipelineScikitCompatTest::test_pipeline_transform_pt
FAILED tests/pipelines/test_pipelines_common.py::PipelineScikitCompatTest::test_pipeline_transform_tf
FAILED tests/pipelines/test_pipelines_common.py::PipelineUtilsTest::test_pipeline_negative_device
FAILED tests/pipelines/test_pipelines_common.py::CustomPipelineTest::test_cached_pipeline_has_minimum_calls_to_head
FAILED tests/pipelines/test_pipelines_common.py::CustomPipelineTest::test_chunk_pipeline_batching_single_file
FAILED tests/pipelines/test_pipelines_common.py::CustomPipelineTest::test_dynamic_pipeline
FAILED tests/pipelines/test_pipelines_image_segmentation.py::ImageSegmentationPipelineTests::test_small_model_pt
FAILED tests/pipelines/test_pipelines_image_segmentation.py::ImageSegmentationPipelineTests::test_small_model_pt_no_panoptic
FAILED tests/pipelines/test_pipelines_image_segmentation.py::ImageSegmentationPipelineTests::test_small_model_pt_semantic
20 failed, 18 passed, 13 skipped, 31 warnings in 29.78s
would reformat tests/pipelines/test_pipelines_image_segmentation.py

Oh no! 💥 💔 💥
1 file would be reformatted, 2 files would be left unchanged.
 setup.py                                           |  2 +-
 src/transformers/pipelines/base.py                 |  7 +-
 tests/pipelines/test_pipelines_common.py           | 75 ++++++++++++++++++++++
 .../pipelines/test_pipelines_image_segmentation.py | 49 ++++++++++++++
 4 files changed, 131 insertions(+), 2 deletions(-)

~~~

**Assistant**

~~~
All the `save` tests pass. Next I'll check that the 20 other failures are only the missing network, and fix the formatting in the test file.
~~~

#### 19. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_image_segmentation.py",
 "old": "        segmenter = pipeline(\n            task=\"image-segmentation\", model=\"facebook/detr-resnet-50-panoptic\", revision=\"fc15262\"\n        )\n",
 "new": "        segmenter = pipeline(task=\"image-segmentation\", model=\"facebook/detr-resnet-50-panoptic\", revision=\"fc15262\")\n"
}
~~~

**Result 19**

~~~
Edited tests/pipelines/test_pipelines_image_segmentation.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "python -m pytest -q --tb=line tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py 2>&1 | grep -E \"Error|[0-9]+ passed\" | cut -c1-230 | sort | uniq -c; python -m black --check src/transformers/pipelines/base.py tests/pipelines/test_pipelines_*.py 2>&1 | tail -2; python -m ruff src/transformers/pipelines/base.py tests/pipelines/test_pipelines_common.py tests/pipelines/test_pipelines_image_segmentation.py; git diff src",
 "timeout_s": 1500
}
~~~

**Result 20**

~~~
exit code 0, 43.2s
      1 /testbed/src/transformers/pipelines/__init__.py:445: RuntimeError: Instantiating a pipeline without a task set raised an error: (MaxRetryError("HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /
      1 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-detr-mobilenetsv3-panoptic is
      1 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-Wav2Vec2ForCTC is not t
      1 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-beit-pipeline is not th
      3 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-bert is not the path to
     12 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-distilbert is not the p
      1 /testbed/src/transformers/utils/hub.py:469: OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-mobilevit is not the pa
      1 20 failed, 18 passed, 13 skipped, 31 warnings in 11.45s
All done! ✨ 🍰 ✨
29 files would be left unchanged.
diff --git a/src/transformers/pipelines/base.py b/src/transformers/pipelines/base.py
index 153e8e9f6..504148e51 100644
--- a/src/transformers/pipelines/base.py
+++ b/src/transformers/pipelines/base.py
@@ -830,7 +830,7 @@ class Pipeline(_ScikitCompat):

     def save_pretrained(self, save_directory: str, safe_serialization: bool = False):
         """
-        Save the pipeline's model and tokenizer.
+        Save the pipeline's model, tokenizer, feature extractor and image processor.

         Args:
             save_directory (`str`):
@@ -872,6 +872,11 @@ class Pipeline(_ScikitCompat):
         if self.feature_extractor is not None:
             self.feature_extractor.save_pretrained(save_directory)

+        # Saved after the feature extractor: both use the same file name, and the image processor takes precedence when
+        # the pipeline is loaded back.
+        if self.image_processor is not None:
+            self.image_processor.save_pretrained(save_directory)
+
         if self.modelcard is not None:
             self.modelcard.save_pretrained(save_directory)


~~~

**Assistant**

~~~
A pipeline saved with `save_pretrained` can now be loaded back from its folder without the missing `preprocessor_config.json` error. I checked this with a tiny DETR segmentation model built locally. The issue's own example needs a download from the Hugging Face hub, so I couldn't run it here.

**Cause:** `Pipeline.save_pretrained` saved the model, tokenizer, feature extractor and model card, but never the image processor. Vision pipelines now keep their preprocessor there, so the file was never written.

**Fix:** in `src/transformers/pipelines/base.py`, `save_pretrained` now saves the image processor too, which covers every pipeline that has one. It is saved after the feature extractor because both write to the same file, and the image processor is the one used when a vision pipeline is reloaded. I also updated the docstring.

**Tests added:**
- **Image segmentation:** a save and reload with the tiny DETR model, plus the issue's example as a `@slow` test, which was skipped here.
- **Image classification:** save and reload with the processor passed as `image_processor`, under the older `feature_extractor` name, and with both set.
- **Unchanged behaviour:** audio pipelines still reload their feature extractor, and text-only pipelines still write no preprocessor file.

The three tests that cover the bug failed before the fix, and all the new tests that can run offline now pass. In the two test files I ran, 20 existing tests fail, all because they couldn't reach the hub. They should be rerun with network access, along with the slow test.

Folders saved before this fix still lack the file, so those pipelines need to be saved again.
~~~

Session completed.
