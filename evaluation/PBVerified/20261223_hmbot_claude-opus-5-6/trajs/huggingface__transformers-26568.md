# huggingface__transformers-26568

Local evaluation result: resolved.

Submitted patch SHA-256: `86e4c55d312c975cbde189194b0dbb8ae6041feab563a03c5e2ba9bb55455b6d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline -3; git status --short; cat src/transformers/models/swin2sr/configuration_swin2sr.py | sed -n 25,200p; grep -rn "num_channels" src/transformers/models/swin2sr; grep -rln -i swin2sr --include=* . | grep -v '^./.git/' | head -60; git log --oneline -- src/transformers/models/swin2sr tests/models/swin2sr | head; grep -rn "num_channels_out\|num_out_channels\|num_channels_in\b" src | head -20
~~~

#### 2. bash

~~~
cd /testbed; sed -n 60,340p tests/models/swin2sr/test_modeling_swin2sr.py; sed -n 1,60p tests/models/swin2sr/test_modeling_swin2sr.py
~~~

#### 3. bash

~~~
cd /testbed; sed -n 75,215p src/transformers/models/swin2sr/modeling_swin2sr.py; echo =======; sed -n 780,1220p src/transformers/models/swin2sr/modeling_swin2sr.py
~~~

**Result 1**

~~~
exit code 0, 1.9s
bd6205919 v4.35.0.dev0
c26b2a29e [`Nougat`] from transformers import * (#26562)
2aef9a960 [`PEFT`] Final fixes (#26559)
        "https://huggingface.co/caidas/swin2sr-classicalsr-x2-64/resolve/main/config.json"
    ),
}


class Swin2SRConfig(PretrainedConfig):
    r"""
    This is the configuration class to store the configuration of a [`Swin2SRModel`]. It is used to instantiate a Swin
    Transformer v2 model according to the specified arguments, defining the model architecture. Instantiating a
    configuration with the defaults will yield a similar configuration to that of the Swin Transformer v2
    [caidas/swin2sr-classicalsr-x2-64](https://huggingface.co/caidas/swin2sr-classicalsr-x2-64) architecture.

    Configuration objects inherit from [`PretrainedConfig`] and can be used to control the model outputs. Read the
    documentation from [`PretrainedConfig`] for more information.

    Args:
        image_size (`int`, *optional*, defaults to 64):
            The size (resolution) of each image.
        patch_size (`int`, *optional*, defaults to 1):
            The size (resolution) of each patch.
        num_channels (`int`, *optional*, defaults to 3):
            The number of input channels.
        embed_dim (`int`, *optional*, defaults to 180):
            Dimensionality of patch embedding.
        depths (`list(int)`, *optional*, defaults to `[6, 6, 6, 6, 6, 6]`):
            Depth of each layer in the Transformer encoder.
        num_heads (`list(int)`, *optional*, defaults to `[6, 6, 6, 6, 6, 6]`):
            Number of attention heads in each layer of the Transformer encoder.
        window_size (`int`, *optional*, defaults to 8):
            Size of windows.
        mlp_ratio (`float`, *optional*, defaults to 2.0):
            Ratio of MLP hidden dimensionality to embedding dimensionality.
        qkv_bias (`bool`, *optional*, defaults to `True`):
            Whether or not a learnable bias should be added to the queries, keys and values.
        hidden_dropout_prob (`float`, *optional*, defaults to 0.0):
            The dropout probability for all fully connected layers in the embeddings and encoder.
        attention_probs_dropout_prob (`float`, *optional*, defaults to 0.0):
            The dropout ratio for the attention probabilities.
        drop_path_rate (`float`, *optional*, defaults to 0.1):
            Stochastic depth rate.
        hidden_act (`str` or `function`, *optional*, defaults to `"gelu"`):
            The non-linear activation function (function or string) in the encoder. If string, `"gelu"`, `"relu"`,
            `"selu"` and `"gelu_new"` are supported.
        use_absolute_embeddings (`bool`, *optional*, defaults to `False`):
            Whether or not to add absolute position embeddings to the patch embeddings.
        initializer_range (`float`, *optional*, defaults to 0.02):
            The standard deviation of the truncated_normal_initializer for initializing all weight matrices.
        layer_norm_eps (`float`, *optional*, defaults to 1e-12):
            The epsilon used by the layer normalization layers.
        upscale (`int`, *optional*, defaults to 2):
            The upscale factor for the image. 2/3/4/8 for image super resolution, 1 for denoising and compress artifact
            reduction
        img_range (`float`, *optional*, defaults to 1.):
            The range of the values of the input image.
        resi_connection (`str`, *optional*, defaults to `"1conv"`):
            The convolutional block to use before the residual connection in each stage.
        upsampler (`str`, *optional*, defaults to `"pixelshuffle"`):
            The reconstruction reconstruction module. Can be 'pixelshuffle'/'pixelshuffledirect'/'nearest+conv'/None.

    Example:

    ```python
    >>> from transformers import Swin2SRConfig, Swin2SRModel

    >>> # Initializing a Swin2SR caidas/swin2sr-classicalsr-x2-64 style configuration
    >>> configuration = Swin2SRConfig()

    >>> # Initializing a model (with random weights) from the caidas/swin2sr-classicalsr-x2-64 style configuration
    >>> model = Swin2SRModel(configuration)

    >>> # Accessing the model configuration
    >>> configuration = model.config
    ```"""
    model_type = "swin2sr"

    attribute_map = {
        "hidden_size": "embed_dim",
        "num_attention_heads": "num_heads",
        "num_hidden_layers": "num_layers",
    }

    def __init__(
        self,
        image_size=64,
        patch_size=1,
        num_channels=3,
        embed_dim=180,
        depths=[6, 6, 6, 6, 6, 6],
        num_heads=[6, 6, 6, 6, 6, 6],
        window_size=8,
        mlp_ratio=2.0,
        qkv_bias=True,
        hidden_dropout_prob=0.0,
        attention_probs_dropout_prob=0.0,
        drop_path_rate=0.1,
        hidden_act="gelu",
        use_absolute_embeddings=False,
        initializer_range=0.02,
        layer_norm_eps=1e-5,
        upscale=2,
        img_range=1.0,
        resi_connection="1conv",
        upsampler="pixelshuffle",
        **kwargs,
    ):
        super().__init__(**kwargs)

        self.image_size = image_size
        self.patch_size = patch_size
        self.num_channels = num_channels
        self.embed_dim = embed_dim
        self.depths = depths
        self.num_layers = len(depths)
        self.num_heads = num_heads
        self.window_size = window_size
        self.mlp_ratio = mlp_ratio
        self.qkv_bias = qkv_bias
        self.hidden_dropout_prob = hidden_dropout_prob
        self.attention_probs_dropout_prob = attention_probs_dropout_prob
        self.drop_path_rate = drop_path_rate
        self.hidden_act = hidden_act
        self.use_absolute_embeddings = use_absolute_embeddings
        self.layer_norm_eps = layer_norm_eps
        self.initializer_range = initializer_range
        self.upscale = upscale
        self.img_range = img_range
        self.resi_connection = resi_connection
        self.upsampler = upsampler
src/transformers/models/swin2sr/configuration_swin2sr.py:45:        num_channels (`int`, *optional*, defaults to 3):
src/transformers/models/swin2sr/configuration_swin2sr.py:110:        num_channels=3,
src/transformers/models/swin2sr/configuration_swin2sr.py:134:        self.num_channels = num_channels
src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py:45:        config.num_channels = 1
src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py:194:    if config.num_channels == 1:
src/transformers/models/swin2sr/image_processing_swin2sr.py:86:                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:87:                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:91:                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:92:                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:146:                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:147:                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:152:                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
src/transformers/models/swin2sr/image_processing_swin2sr.py:153:                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
src/transformers/models/swin2sr/modeling_swin2sr.py:89:    batch_size, height, width, num_channels = input_feature.shape
src/transformers/models/swin2sr/modeling_swin2sr.py:91:        batch_size, height // window_size, window_size, width // window_size, window_size, num_channels
src/transformers/models/swin2sr/modeling_swin2sr.py:93:    windows = input_feature.permute(0, 1, 3, 2, 4, 5).contiguous().view(-1, window_size, window_size, num_channels)
src/transformers/models/swin2sr/modeling_swin2sr.py:102:    num_channels = windows.shape[-1]
src/transformers/models/swin2sr/modeling_swin2sr.py:103:    windows = windows.view(-1, height // window_size, width // window_size, window_size, window_size, num_channels)
src/transformers/models/swin2sr/modeling_swin2sr.py:104:    windows = windows.permute(0, 1, 3, 2, 4, 5).contiguous().view(-1, height, width, num_channels)
src/transformers/models/swin2sr/modeling_swin2sr.py:177:        num_channels = config.embed_dim
src/transformers/models/swin2sr/modeling_swin2sr.py:186:        self.projection = nn.Conv2d(num_channels, config.embed_dim, kernel_size=patch_size, stride=patch_size)
src/transformers/models/swin2sr/modeling_swin2sr.py:210:        batch_size, height_width, num_channels = embeddings.shape
src/transformers/models/swin2sr/modeling_swin2sr.py:247:        batch_size, dim, num_channels = input_feature.shape
src/transformers/models/swin2sr/modeling_swin2sr.py:249:        input_feature = input_feature.view(batch_size, height, width, num_channels)
src/transformers/models/swin2sr/modeling_swin2sr.py:252:        # [batch_size, height/2, width/2, num_channels]
src/transformers/models/swin2sr/modeling_swin2sr.py:254:        # [batch_size, height/2, width/2, num_channels]
src/transformers/models/swin2sr/modeling_swin2sr.py:256:        # [batch_size, height/2, width/2, num_channels]
src/transformers/models/swin2sr/modeling_swin2sr.py:258:        # [batch_size, height/2, width/2, num_channels]
src/transformers/models/swin2sr/modeling_swin2sr.py:260:        # [batch_size, height/2 * width/2, 4*num_channels]
src/transformers/models/swin2sr/modeling_swin2sr.py:262:        input_feature = input_feature.view(batch_size, -1, 4 * num_channels)  # [batch_size, height/2 * width/2, 4*C]
src/transformers/models/swin2sr/modeling_swin2sr.py:343:        batch_size, dim, num_channels = hidden_states.shape
src/transformers/models/swin2sr/modeling_swin2sr.py:823:        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):
src/transformers/models/swin2sr/modeling_swin2sr.py:852:        if config.num_channels == 3:
src/transformers/models/swin2sr/modeling_swin2sr.py:859:        self.first_convolution = nn.Conv2d(config.num_channels, config.embed_dim, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1029:        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1051:        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1072:        self.conv_bicubic = nn.Conv2d(config.num_channels, num_features, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1075:        self.conv_aux = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1078:        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
src/transformers/models/swin2sr/modeling_swin2sr.py:1117:            self.upsample = UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels)
src/transformers/models/swin2sr/modeling_swin2sr.py:1123:            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels, 3, 1, 1)
./src/transformers/models/__init__.py
./src/transformers/models/auto/modeling_auto.py
./src/transformers/models/auto/configuration_auto.py
./src/transformers/models/auto/image_processing_auto.py
./src/transformers/models/swin2sr/configuration_swin2sr.py
./src/transformers/models/swin2sr/__init__.py
./src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py
./src/transformers/models/swin2sr/image_processing_swin2sr.py
./src/transformers/models/swin2sr/modeling_swin2sr.py
./src/transformers/utils/dummy_pt_objects.py
./src/transformers/utils/dummy_vision_objects.py
./src/transformers/pipelines/__init__.py
./src/transformers/pipelines/image_to_image.py
./src/transformers/__init__.py
./src/transformers.egg-info/SOURCES.txt
./src/transformers.egg-info/PKG-INFO
./utils/check_config_attributes.py
./utils/not_doctested.txt
./utils/check_repo.py
./README_ja.md
./README.md
./README_ru.md
./README_es.md
./README_zh-hans.md
./docs/source/en/model_doc/swin2sr.md
./docs/source/en/_toctree.yml
./docs/source/en/index.md
./docs/source/ja/index.md
./docs/source/zh/index.md
./docs/source/ms/_toctree.yml
./docs/source/ms/index.md
./docs/source/ko/_toctree.yml
./docs/source/fr/index.md
./README_ko.md
./tests/models/swin2sr/test_modeling_swin2sr.py
./tests/models/swin2sr/test_image_processing_swin2sr.py
./tests/utils/tiny_model_summary.json
./tests/pipelines/test_pipelines_image_to_image.py
./README_hd.md
./README_zh-hant.md
886b6be08 Add type hints for several pytorch models (batch-4) (#25749)
1b2381c46 ImageProcessor - check if input pixel values between 0-255 (#25688)
6bca43bb9 Input data format (#25464)
41d56ea6d Refactor image processor testers (#25450)
f0fd73a2d Document check copies (#25291)
1486d2aec Move common image processing methods to BaseImageProcessor (#25089)
3ce3385c4 Revert "Fix gradient checkpointing + fp16 autocast for most models" (#24420)
285a48011 Fix gradient checkpointing + fp16 autocast for most models (#24247)
a88a4dae1 Temporarily fix ONNX model exporting error (#21830)
9402788b3 Skip `test_multi_gpu_data_parallel_forward` for some model tests (#21991)

~~~

**Result 2**

~~~
exit code 0, 0.4s
        patch_norm=True,
        initializer_range=0.02,
        layer_norm_eps=1e-5,
        is_training=True,
        scope=None,
        use_labels=False,
        upscale=2,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.image_size = image_size
        self.patch_size = patch_size
        self.num_channels = num_channels
        self.embed_dim = embed_dim
        self.depths = depths
        self.num_heads = num_heads
        self.window_size = window_size
        self.mlp_ratio = mlp_ratio
        self.qkv_bias = qkv_bias
        self.hidden_dropout_prob = hidden_dropout_prob
        self.attention_probs_dropout_prob = attention_probs_dropout_prob
        self.drop_path_rate = drop_path_rate
        self.hidden_act = hidden_act
        self.use_absolute_embeddings = use_absolute_embeddings
        self.patch_norm = patch_norm
        self.layer_norm_eps = layer_norm_eps
        self.initializer_range = initializer_range
        self.is_training = is_training
        self.scope = scope
        self.use_labels = use_labels
        self.upscale = upscale

        # here we set some attributes to make tests pass
        self.num_hidden_layers = len(depths)
        self.hidden_size = embed_dim
        self.seq_length = (image_size // patch_size) ** 2

    def prepare_config_and_inputs(self):
        pixel_values = floats_tensor([self.batch_size, self.num_channels, self.image_size, self.image_size])

        labels = None
        if self.use_labels:
            labels = ids_tensor([self.batch_size], self.type_sequence_label_size)

        config = self.get_config()

        return config, pixel_values, labels

    def get_config(self):
        return Swin2SRConfig(
            image_size=self.image_size,
            patch_size=self.patch_size,
            num_channels=self.num_channels,
            embed_dim=self.embed_dim,
            depths=self.depths,
            num_heads=self.num_heads,
            window_size=self.window_size,
            mlp_ratio=self.mlp_ratio,
            qkv_bias=self.qkv_bias,
            hidden_dropout_prob=self.hidden_dropout_prob,
            attention_probs_dropout_prob=self.attention_probs_dropout_prob,
            drop_path_rate=self.drop_path_rate,
            hidden_act=self.hidden_act,
            use_absolute_embeddings=self.use_absolute_embeddings,
            path_norm=self.patch_norm,
            layer_norm_eps=self.layer_norm_eps,
            initializer_range=self.initializer_range,
            upscale=self.upscale,
        )

    def create_and_check_model(self, config, pixel_values, labels):
        model = Swin2SRModel(config=config)
        model.to(torch_device)
        model.eval()
        result = model(pixel_values)

        self.parent.assertEqual(
            result.last_hidden_state.shape, (self.batch_size, self.embed_dim, self.image_size, self.image_size)
        )

    def create_and_check_for_image_super_resolution(self, config, pixel_values, labels):
        model = Swin2SRForImageSuperResolution(config)
        model.to(torch_device)
        model.eval()
        result = model(pixel_values)

        expected_image_size = self.image_size * self.upscale
        self.parent.assertEqual(
            result.reconstruction.shape, (self.batch_size, self.num_channels, expected_image_size, expected_image_size)
        )

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        config, pixel_values, labels = config_and_inputs
        inputs_dict = {"pixel_values": pixel_values}
        return config, inputs_dict


@require_torch
class Swin2SRModelTest(ModelTesterMixin, PipelineTesterMixin, unittest.TestCase):
    all_model_classes = (Swin2SRModel, Swin2SRForImageSuperResolution) if is_torch_available() else ()
    pipeline_model_mapping = {"feature-extraction": Swin2SRModel} if is_torch_available() else {}

    fx_compatible = False
    test_pruning = False
    test_resize_embeddings = False
    test_head_masking = False
    test_torchscript = False

    def setUp(self):
        self.model_tester = Swin2SRModelTester(self)
        self.config_tester = ConfigTester(self, config_class=Swin2SRConfig, embed_dim=37)

    def test_config(self):
        self.config_tester.create_and_test_config_to_json_string()
        self.config_tester.create_and_test_config_to_json_file()
        self.config_tester.create_and_test_config_from_and_save_pretrained()
        self.config_tester.create_and_test_config_with_num_labels()
        self.config_tester.check_config_can_be_init_without_params()
        self.config_tester.check_config_arguments_init()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_model_for_image_super_resolution(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_for_image_super_resolution(*config_and_inputs)

    # TODO: check if this works again for PyTorch 2.x.y
    @unittest.skip(reason="Got `CUDA error: misaligned address` with PyTorch 2.0.0.")
    def test_multi_gpu_data_parallel_forward(self):
        pass

    @unittest.skip(reason="Swin2SR does not use inputs_embeds")
    def test_inputs_embeds(self):
        pass

    @unittest.skip(reason="Swin2SR does not support training yet")
    def test_training(self):
        pass

    @unittest.skip(reason="Swin2SR does not support training yet")
    def test_training_gradient_checkpointing(self):
        pass

    def test_model_common_attributes(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            self.assertIsInstance(model.get_input_embeddings(), (nn.Module))
            x = model.get_output_embeddings()
            self.assertTrue(x is None or isinstance(x, nn.Linear))

    def test_forward_signature(self):
        config, _ = self.model_tester.prepare_config_and_inputs_for_common()

        for model_class in self.all_model_classes:
            model = model_class(config)
            signature = inspect.signature(model.forward)
            # signature.parameters is an OrderedDict => so arg_names order is deterministic
            arg_names = [*signature.parameters.keys()]

            expected_arg_names = ["pixel_values"]
            self.assertListEqual(arg_names[:1], expected_arg_names)

    @slow
    def test_model_from_pretrained(self):
        for model_name in SWIN2SR_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = Swin2SRModel.from_pretrained(model_name)
            self.assertIsNotNone(model)

    # overwriting because of `logit_scale` parameter
    def test_initialization(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        configs_no_init = _config_zero_init(config)
        for model_class in self.all_model_classes:
            model = model_class(config=configs_no_init)
            for name, param in model.named_parameters():
                if "logit_scale" in name:
                    continue
                if param.requires_grad:
                    self.assertIn(
                        ((param.data.mean() * 1e9).round() / 1e9).item(),
                        [0.0, 1.0],
                        msg=f"Parameter {name} of model {model_class} seems not properly initialized",
                    )

    def test_attention_outputs(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()
        config.return_dict = True

        for model_class in self.all_model_classes:
            inputs_dict["output_attentions"] = True
            inputs_dict["output_hidden_states"] = False
            config.return_dict = True
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))
            attentions = outputs.attentions
            expected_num_attentions = len(self.model_tester.depths)
            self.assertEqual(len(attentions), expected_num_attentions)

            # check that output_attentions also work using config
            del inputs_dict["output_attentions"]
            config.output_attentions = True
            window_size_squared = config.window_size**2
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))
            attentions = outputs.attentions
            self.assertEqual(len(attentions), expected_num_attentions)

            self.assertListEqual(
                list(attentions[0].shape[-3:]),
                [self.model_tester.num_heads[0], window_size_squared, window_size_squared],
            )
            out_len = len(outputs)

            # Check attention is always last and order is fine
            inputs_dict["output_attentions"] = True
            inputs_dict["output_hidden_states"] = True
            model = model_class(config)
            model.to(torch_device)
            model.eval()
            with torch.no_grad():
                outputs = model(**self._prepare_for_class(inputs_dict, model_class))

            self.assertEqual(out_len + 1, len(outputs))

            self_attentions = outputs.attentions

            self.assertEqual(len(self_attentions), expected_num_attentions)

            self.assertListEqual(
                list(self_attentions[0].shape[-3:]),
                [self.model_tester.num_heads[0], window_size_squared, window_size_squared],
            )


@require_vision
@require_torch
@slow
class Swin2SRModelIntegrationTest(unittest.TestCase):
    def test_inference_image_super_resolution_head(self):
        processor = Swin2SRImageProcessor()
        model = Swin2SRForImageSuperResolution.from_pretrained("caidas/swin2SR-classical-sr-x2-64").to(torch_device)

        image = Image.open("./tests/fixtures/tests_samples/COCO/000000039769.png")
        inputs = processor(images=image, return_tensors="pt").to(torch_device)

        # forward pass
        with torch.no_grad():
            outputs = model(**inputs)

        # verify the logits
        expected_shape = torch.Size([1, 3, 976, 1296])
        self.assertEqual(outputs.reconstruction.shape, expected_shape)
        expected_slice = torch.tensor(
            [[0.5458, 0.5546, 0.5638], [0.5526, 0.5565, 0.5651], [0.5396, 0.5426, 0.5621]]
        ).to(torch_device)
        self.assertTrue(torch.allclose(outputs.reconstruction[0, 0, :3, :3], expected_slice, atol=1e-4))
# coding=utf-8
# Copyright 2022 The HuggingFace Inc. team. All rights reserved.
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
""" Testing suite for the PyTorch Swin2SR model. """
import inspect
import unittest

from transformers import Swin2SRConfig
from transformers.testing_utils import require_torch, require_vision, slow, torch_device
from transformers.utils import is_torch_available, is_vision_available

from ...test_configuration_common import ConfigTester
from ...test_modeling_common import ModelTesterMixin, _config_zero_init, floats_tensor, ids_tensor
from ...test_pipeline_mixin import PipelineTesterMixin


if is_torch_available():
    import torch
    from torch import nn

    from transformers import Swin2SRForImageSuperResolution, Swin2SRModel
    from transformers.models.swin2sr.modeling_swin2sr import SWIN2SR_PRETRAINED_MODEL_ARCHIVE_LIST

if is_vision_available():
    from PIL import Image

    from transformers import Swin2SRImageProcessor


class Swin2SRModelTester:
    def __init__(
        self,
        parent,
        batch_size=13,
        image_size=32,
        patch_size=1,
        num_channels=3,
        embed_dim=16,
        depths=[1, 2, 1],
        num_heads=[2, 2, 4],
        window_size=2,
        mlp_ratio=2.0,
        qkv_bias=True,
        hidden_dropout_prob=0.0,
        attention_probs_dropout_prob=0.0,
        drop_path_rate=0.1,
        hidden_act="gelu",
        use_absolute_embeddings=False,
        patch_norm=True,

~~~

**Result 3**

~~~
exit code 0, 0.3s
            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention
            heads.
    """

    last_hidden_state: torch.FloatTensor = None
    hidden_states: Optional[Tuple[torch.FloatTensor]] = None
    attentions: Optional[Tuple[torch.FloatTensor]] = None


# Copied from transformers.models.swin.modeling_swin.window_partition
def window_partition(input_feature, window_size):
    """
    Partitions the given input into windows.
    """
    batch_size, height, width, num_channels = input_feature.shape
    input_feature = input_feature.view(
        batch_size, height // window_size, window_size, width // window_size, window_size, num_channels
    )
    windows = input_feature.permute(0, 1, 3, 2, 4, 5).contiguous().view(-1, window_size, window_size, num_channels)
    return windows


# Copied from transformers.models.swin.modeling_swin.window_reverse
def window_reverse(windows, window_size, height, width):
    """
    Merges windows to produce higher resolution features.
    """
    num_channels = windows.shape[-1]
    windows = windows.view(-1, height // window_size, width // window_size, window_size, window_size, num_channels)
    windows = windows.permute(0, 1, 3, 2, 4, 5).contiguous().view(-1, height, width, num_channels)
    return windows


# Copied from transformers.models.beit.modeling_beit.drop_path
def drop_path(input: torch.Tensor, drop_prob: float = 0.0, training: bool = False) -> torch.Tensor:
    """
    Drop paths (Stochastic Depth) per sample (when applied in main path of residual blocks).

    Comment by Ross Wightman: This is the same as the DropConnect impl I created for EfficientNet, etc networks,
    however, the original name is misleading as 'Drop Connect' is a different form of dropout in a separate paper...
    See discussion: https://github.com/tensorflow/tpu/issues/494#issuecomment-532968956 ... I've opted for changing the
    layer and argument names to 'drop path' rather than mix DropConnect as a layer name and use 'survival rate' as the
    argument.
    """
    if drop_prob == 0.0 or not training:
        return input
    keep_prob = 1 - drop_prob
    shape = (input.shape[0],) + (1,) * (input.ndim - 1)  # work with diff dim tensors, not just 2D ConvNets
    random_tensor = keep_prob + torch.rand(shape, dtype=input.dtype, device=input.device)
    random_tensor.floor_()  # binarize
    output = input.div(keep_prob) * random_tensor
    return output


# Copied from transformers.models.swin.modeling_swin.SwinDropPath with Swin->Swin2SR
class Swin2SRDropPath(nn.Module):
    """Drop paths (Stochastic Depth) per sample (when applied in main path of residual blocks)."""

    def __init__(self, drop_prob: Optional[float] = None) -> None:
        super().__init__()
        self.drop_prob = drop_prob

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        return drop_path(hidden_states, self.drop_prob, self.training)

    def extra_repr(self) -> str:
        return "p={}".format(self.drop_prob)


class Swin2SREmbeddings(nn.Module):
    """
    Construct the patch and optional position embeddings.
    """

    def __init__(self, config):
        super().__init__()

        self.patch_embeddings = Swin2SRPatchEmbeddings(config)
        num_patches = self.patch_embeddings.num_patches

        if config.use_absolute_embeddings:
            self.position_embeddings = nn.Parameter(torch.zeros(1, num_patches + 1, config.embed_dim))
        else:
            self.position_embeddings = None

        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.window_size = config.window_size

    def forward(self, pixel_values: Optional[torch.FloatTensor]) -> Tuple[torch.Tensor]:
        embeddings, output_dimensions = self.patch_embeddings(pixel_values)

        if self.position_embeddings is not None:
            embeddings = embeddings + self.position_embeddings

        embeddings = self.dropout(embeddings)

        return embeddings, output_dimensions


class Swin2SRPatchEmbeddings(nn.Module):
    def __init__(self, config, normalize_patches=True):
        super().__init__()
        num_channels = config.embed_dim
        image_size, patch_size = config.image_size, config.patch_size

        image_size = image_size if isinstance(image_size, collections.abc.Iterable) else (image_size, image_size)
        patch_size = patch_size if isinstance(patch_size, collections.abc.Iterable) else (patch_size, patch_size)
        patches_resolution = [image_size[0] // patch_size[0], image_size[1] // patch_size[1]]
        self.patches_resolution = patches_resolution
        self.num_patches = patches_resolution[0] * patches_resolution[1]

        self.projection = nn.Conv2d(num_channels, config.embed_dim, kernel_size=patch_size, stride=patch_size)
        self.layernorm = nn.LayerNorm(config.embed_dim) if normalize_patches else None

    def forward(self, embeddings: Optional[torch.FloatTensor]) -> Tuple[torch.Tensor, Tuple[int]]:
        embeddings = self.projection(embeddings)
        _, _, height, width = embeddings.shape
        output_dimensions = (height, width)
        embeddings = embeddings.flatten(2).transpose(1, 2)

        if self.layernorm is not None:
            embeddings = self.layernorm(embeddings)

        return embeddings, output_dimensions


class Swin2SRPatchUnEmbeddings(nn.Module):
    r"""Image to Patch Unembedding"""

    def __init__(self, config):
        super().__init__()

        self.embed_dim = config.embed_dim

    def forward(self, embeddings, x_size):
        batch_size, height_width, num_channels = embeddings.shape
        embeddings = embeddings.transpose(1, 2).view(batch_size, self.embed_dim, x_size[0], x_size[1])  # B Ph*Pw C
        return embeddings


# Copied from transformers.models.swinv2.modeling_swinv2.Swinv2PatchMerging with Swinv2->Swin2SR
 =======
            attentions=all_self_attentions,
        )


class Swin2SRPreTrainedModel(PreTrainedModel):
    """

...[7708 characters omitted]...
       # scale = 2^n
            for i in range(int(math.log(scale, 2))):
                self.add_module(f"convolution_{i}", nn.Conv2d(num_features, 4 * num_features, 3, 1, 1))
                self.add_module(f"pixelshuffle_{i}", nn.PixelShuffle(2))
        elif scale == 3:
            self.convolution = nn.Conv2d(num_features, 9 * num_features, 3, 1, 1)
            self.pixelshuffle = nn.PixelShuffle(3)
        else:
            raise ValueError(f"Scale {scale} is not supported. Supported scales: 2^n and 3.")

    def forward(self, hidden_state):
        if (self.scale & (self.scale - 1)) == 0:
            for i in range(int(math.log(self.scale, 2))):
                hidden_state = self.__getattr__(f"convolution_{i}")(hidden_state)
                hidden_state = self.__getattr__(f"pixelshuffle_{i}")(hidden_state)

        elif self.scale == 3:
            hidden_state = self.convolution(hidden_state)
            hidden_state = self.pixelshuffle(hidden_state)

        return hidden_state


class UpsampleOneStep(nn.Module):
    """UpsampleOneStep module (the difference with Upsample is that it always only has 1conv + 1pixelshuffle)

    Used in lightweight SR to save parameters.

    Args:
        scale (int):
            Scale factor. Supported scales: 2^n and 3.
        in_channels (int):
            Channel number of intermediate features.
    """

    def __init__(self, scale, in_channels, out_channels):
        super().__init__()

        self.conv = nn.Conv2d(in_channels, (scale**2) * out_channels, 3, 1, 1)
        self.pixel_shuffle = nn.PixelShuffle(scale)

    def forward(self, x):
        x = self.conv(x)
        x = self.pixel_shuffle(x)

        return x


class PixelShuffleUpsampler(nn.Module):
    def __init__(self, config, num_features):
        super().__init__()
        self.conv_before_upsample = nn.Conv2d(config.embed_dim, num_features, 3, 1, 1)
        self.activation = nn.LeakyReLU(inplace=True)
        self.upsample = Upsample(config.upscale, num_features)
        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)

    def forward(self, sequence_output):
        x = self.conv_before_upsample(sequence_output)
        x = self.activation(x)
        x = self.upsample(x)
        x = self.final_convolution(x)

        return x


class NearestConvUpsampler(nn.Module):
    def __init__(self, config, num_features):
        super().__init__()
        if config.upscale != 4:
            raise ValueError("The nearest+conv upsampler only supports an upscale factor of 4 at the moment.")

        self.conv_before_upsample = nn.Conv2d(config.embed_dim, num_features, 3, 1, 1)
        self.activation = nn.LeakyReLU(inplace=True)
        self.conv_up1 = nn.Conv2d(num_features, num_features, 3, 1, 1)
        self.conv_up2 = nn.Conv2d(num_features, num_features, 3, 1, 1)
        self.conv_hr = nn.Conv2d(num_features, num_features, 3, 1, 1)
        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
        self.lrelu = nn.LeakyReLU(negative_slope=0.2, inplace=True)

    def forward(self, sequence_output):
        sequence_output = self.conv_before_upsample(sequence_output)
        sequence_output = self.activation(sequence_output)
        sequence_output = self.lrelu(
            self.conv_up1(torch.nn.functional.interpolate(sequence_output, scale_factor=2, mode="nearest"))
        )
        sequence_output = self.lrelu(
            self.conv_up2(torch.nn.functional.interpolate(sequence_output, scale_factor=2, mode="nearest"))
        )
        reconstruction = self.final_convolution(self.lrelu(self.conv_hr(sequence_output)))
        return reconstruction


class PixelShuffleAuxUpsampler(nn.Module):
    def __init__(self, config, num_features):
        super().__init__()

        self.upscale = config.upscale
        self.conv_bicubic = nn.Conv2d(config.num_channels, num_features, 3, 1, 1)
        self.conv_before_upsample = nn.Conv2d(config.embed_dim, num_features, 3, 1, 1)
        self.activation = nn.LeakyReLU(inplace=True)
        self.conv_aux = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
        self.conv_after_aux = nn.Sequential(nn.Conv2d(3, num_features, 3, 1, 1), nn.LeakyReLU(inplace=True))
        self.upsample = Upsample(config.upscale, num_features)
        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)

    def forward(self, sequence_output, bicubic, height, width):
        bicubic = self.conv_bicubic(bicubic)
        sequence_output = self.conv_before_upsample(sequence_output)
        sequence_output = self.activation(sequence_output)
        aux = self.conv_aux(sequence_output)
        sequence_output = self.conv_after_aux(aux)
        sequence_output = (
            self.upsample(sequence_output)[:, :, : height * self.upscale, : width * self.upscale]
            + bicubic[:, :, : height * self.upscale, : width * self.upscale]
        )
        reconstruction = self.final_convolution(sequence_output)

        return reconstruction, aux


@add_start_docstrings(
    """
    Swin2SR Model transformer with an upsampler head on top for image super resolution and restoration.
    """,
    SWIN2SR_START_DOCSTRING,
)
class Swin2SRForImageSuperResolution(Swin2SRPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)

        self.swin2sr = Swin2SRModel(config)
        self.upsampler = config.upsampler
        self.upscale = config.upscale

        # Upsampler
        num_features = 64
        if self.upsampler == "pixelshuffle":
            self.upsample = PixelShuffleUpsampler(config, num_features)
        elif self.upsampler == "pixelshuffle_aux":
            self.upsample = PixelShuffleAuxUpsampler(config, num_features)
        elif self.upsampler == "pixelshuffledirect":
            # for lightweight SR (to save parameters)
            self.upsample = UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels)
        elif self.upsampler == "nearest+conv":
            # for real-world SR (less artifacts)
            self.upsample = NearestConvUpsampler(config, num_features)
        else:
            # for image denoising and JPEG compression artifact reduction
            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels, 3, 1, 1)

        # Initialize weights and apply final processing
        self.post_init()

    @add_start_docstrings_to_model_forward(SWIN2SR_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=ImageSuperResolutionOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        pixel_values: Optional[torch.FloatTensor] = None,
        head_mask: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.LongTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, ImageSuperResolutionOutput]:
        r"""
        Returns:

        Example:
         ```python
         >>> import torch
         >>> import numpy as np
         >>> from PIL import Image
         >>> import requests

         >>> from transformers import AutoImageProcessor, Swin2SRForImageSuperResolution

         >>> processor = AutoImageProcessor.from_pretrained("caidas/swin2SR-classical-sr-x2-64")
         >>> model = Swin2SRForImageSuperResolution.from_pretrained("caidas/swin2SR-classical-sr-x2-64")

         >>> url = "https://huggingface.co/spaces/jjourney1125/swin2sr/resolve/main/samples/butterfly.jpg"
         >>> image = Image.open(requests.get(url, stream=True).raw)
         >>> # prepare image for the model
         >>> inputs = processor(image, return_tensors="pt")

         >>> # forward pass
         >>> with torch.no_grad():
         ...     outputs = model(**inputs)

         >>> output = outputs.reconstruction.data.squeeze().float().cpu().clamp_(0, 1).numpy()
         >>> output = np.moveaxis(output, source=0, destination=-1)
         >>> output = (output * 255.0).round().astype(np.uint8)  # float32 to uint8
         >>> # you can visualize `output` with `Image.fromarray`
         ```"""
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        height, width = pixel_values.shape[2:]

        if self.config.upsampler == "pixelshuffle_aux":
            bicubic = nn.functional.interpolate(
                pixel_values,
                size=(height * self.upscale, width * self.upscale),
                mode="bicubic",
                align_corners=False,
            )

        outputs = self.swin2sr(
            pixel_values,
            head_mask=head_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        sequence_output = outputs[0]

        if self.upsampler in ["pixelshuffle", "pixelshuffledirect", "nearest+conv"]:
            reconstruction = self.upsample(sequence_output)
        elif self.upsampler == "pixelshuffle_aux":
            reconstruction, aux = self.upsample(sequence_output, bicubic, height, width)
            aux = aux / self.swin2sr.img_range + self.swin2sr.mean
        else:
            reconstruction = pixel_values + self.final_convolution(sequence_output)

        reconstruction = reconstruction / self.swin2sr.img_range + self.swin2sr.mean
        reconstruction = reconstruction[:, :, : height * self.upscale, : width * self.upscale]

        loss = None
        if labels is not None:
            raise NotImplementedError("Training is not supported at the moment")

        if not return_dict:
            output = (reconstruction,) + outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return ImageSuperResolutionOutput(
            loss=loss,
            reconstruction=reconstruction,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
        )

~~~

#### 4. bash

~~~
cd /testbed; sed -n 780,975p src/transformers/models/swin2sr/modeling_swin2sr.py; sed -n 25,75p src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py; grep -n -i -B2 -A3 swin2sr utils/check_config_attributes.py
~~~

**Result 4**

~~~
exit code 0, 0.5s
            attentions=all_self_attentions,
        )


class Swin2SRPreTrainedModel(PreTrainedModel):
    """
    An abstract class to handle weights initialization and a simple interface for downloading and loading pretrained
    models.
    """

    config_class = Swin2SRConfig
    base_model_prefix = "swin2sr"
    main_input_name = "pixel_values"
    supports_gradient_checkpointing = True

    def _init_weights(self, module):
        """Initialize the weights"""
        if isinstance(module, (nn.Linear, nn.Conv2d)):
            torch.nn.init.trunc_normal_(module.weight.data, std=self.config.initializer_range)
            if module.bias is not None:
                module.bias.data.zero_()
        elif isinstance(module, nn.LayerNorm):
            module.bias.data.zero_()
            module.weight.data.fill_(1.0)

    def _set_gradient_checkpointing(self, module, value=False):
        if isinstance(module, Swin2SREncoder):
            module.gradient_checkpointing = value


SWIN2SR_START_DOCSTRING = r"""
    This model is a PyTorch [torch.nn.Module](https://pytorch.org/docs/stable/nn.html#torch.nn.Module) sub-class. Use
    it as a regular PyTorch Module and refer to the PyTorch documentation for all matter related to general usage and
    behavior.

    Parameters:
        config ([`Swin2SRConfig`]): Model configuration class with all the parameters of the model.
            Initializing with a config file does not load the weights associated with the model, only the
            configuration. Check out the [`~PreTrainedModel.from_pretrained`] method to load the model weights.
"""

SWIN2SR_INPUTS_DOCSTRING = r"""
    Args:
        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):
            Pixel values. Pixel values can be obtained using [`AutoImageProcessor`]. See
            [`Swin2SRImageProcessor.__call__`] for details.
        head_mask (`torch.FloatTensor` of shape `(num_heads,)` or `(num_layers, num_heads)`, *optional*):
            Mask to nullify selected heads of the self-attention modules. Mask values selected in `[0, 1]`:

            - 1 indicates the head is **not masked**,
            - 0 indicates the head is **masked**.

        output_attentions (`bool`, *optional*):
            Whether or not to return the attentions tensors of all attention layers. See `attentions` under returned
            tensors for more detail.
        output_hidden_states (`bool`, *optional*):
            Whether or not to return the hidden states of all layers. See `hidden_states` under returned tensors for
            more detail.
        return_dict (`bool`, *optional*):
            Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple.
"""


@add_start_docstrings(
    "The bare Swin2SR Model transformer outputting raw hidden-states without any specific head on top.",
    SWIN2SR_START_DOCSTRING,
)
class Swin2SRModel(Swin2SRPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)
        self.config = config

        if config.num_channels == 3:
            rgb_mean = (0.4488, 0.4371, 0.4040)
            self.mean = torch.Tensor(rgb_mean).view(1, 3, 1, 1)
        else:
            self.mean = torch.zeros(1, 1, 1, 1)
        self.img_range = config.img_range

        self.first_convolution = nn.Conv2d(config.num_channels, config.embed_dim, 3, 1, 1)
        self.embeddings = Swin2SREmbeddings(config)
        self.encoder = Swin2SREncoder(config, grid_size=self.embeddings.patch_embeddings.patches_resolution)

        self.layernorm = nn.LayerNorm(config.embed_dim, eps=config.layer_norm_eps)
        self.patch_unembed = Swin2SRPatchUnEmbeddings(config)
        self.conv_after_body = nn.Conv2d(config.embed_dim, config.embed_dim, 3, 1, 1)

        # Initialize weights and apply final processing
        self.post_init()

    def get_input_embeddings(self):
        return self.embeddings.patch_embeddings

    def _prune_heads(self, heads_to_prune):
        """
        Prunes heads of the model. heads_to_prune: dict of {layer_num: list of heads to prune in this layer} See base
        class PreTrainedModel
        """
        for layer, heads in heads_to_prune.items():
            self.encoder.layer[layer].attention.prune_heads(heads)

    def pad_and_normalize(self, pixel_values):
        _, _, height, width = pixel_values.size()

        # 1. pad
        window_size = self.config.window_size
        modulo_pad_height = (window_size - height % window_size) % window_size
        modulo_pad_width = (window_size - width % window_size) % window_size
        pixel_values = nn.functional.pad(pixel_values, (0, modulo_pad_width, 0, modulo_pad_height), "reflect")

        # 2. normalize
        self.mean = self.mean.type_as(pixel_values)
        pixel_values = (pixel_values - self.mean) * self.img_range

        return pixel_values

    @add_start_docstrings_to_model_forward(SWIN2SR_INPUTS_DOCSTRING)
    @add_code_sample_docstrings(
        checkpoint=_CHECKPOINT_FOR_DOC,
        output_type=BaseModelOutput,
        config_class=_CONFIG_FOR_DOC,
        modality="vision",
        expected_output=_EXPECTED_OUTPUT_SHAPE,
    )
    def forward(
        self,
        pixel_values: torch.FloatTensor,
        head_mask: Optional[torch.FloatTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutput]:
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # Prepare head mask if needed
        # 1.0 in head_mask indicate we keep the head
        # attention_probs has shape bsz x n_heads x N x N
        # input head_mask has shape [num_heads] or [num_hidden_layers x num_heads]
        # and head_mask is converted to shape [num_hidden_layers x batch x num_heads x seq_length x seq_length]
        head_mask = self.get_head_mask(head_mask, len(self.config.depths))

        _, _, height, width = pixel_values.shape

        # some preprocessing: padding + normalization
        pixel_values = self.pad_and_normalize(pixel_values)

        embeddings = self.first_convolution(pixel_values)
        embedding_output, input_dimensions = self.embeddings(embeddings)

        encoder_outputs = self.encoder(
            embedding_output,
            input_dimensions,
            head_mask=head_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        sequence_output = encoder_outputs[0]
        sequence_output = self.layernorm(sequence_output)

        sequence_output = self.patch_unembed(sequence_output, (height, width))
        sequence_output = self.conv_after_body(sequence_output) + embeddings

        if not return_dict:
            output = (sequence_output,) + encoder_outputs[1:]

            return output

        return BaseModelOutput(
            last_hidden_state=sequence_output,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )


class Upsample(nn.Module):
    """Upsample module.

    Args:
        scale (`int`):
            Scale factor. Supported scales: 2^n and 3.
        num_features (`int`):
            Channel number of intermediate features.
    """

    def __init__(self, scale, num_features):
        super().__init__()

        self.scale = scale
        if (scale & (scale - 1)) == 0:
            # scale = 2^n


def get_config(checkpoint_url):
    config = Swin2SRConfig()

    if "Swin2SR_ClassicalSR_X4_64" in checkpoint_url:
        config.upscale = 4
    elif "Swin2SR_CompressedSR_X4_48" in checkpoint_url:
        config.upscale = 4
        config.image_size = 48
        config.upsampler = "pixelshuffle_aux"
    elif "Swin2SR_Lightweight_X2_64" in checkpoint_url:
        config.depths = [6, 6, 6, 6]
        config.embed_dim = 60
        config.num_heads = [6, 6, 6, 6]
        config.upsampler = "pixelshuffledirect"
    elif "Swin2SR_RealworldSR_X4_64_BSRGAN_PSNR" in checkpoint_url:
        config.upscale = 4
        config.upsampler = "nearest+conv"
    elif "Swin2SR_Jpeg_dynamic" in checkpoint_url:
        config.num_channels = 1
        config.upscale = 1
        config.image_size = 126
        config.window_size = 7
        config.img_range = 255.0
        config.upsampler = ""

    return config


def rename_key(name, config):
    if "patch_embed.proj" in name and "layers" not in name:
        name = name.replace("patch_embed.proj", "embeddings.patch_embeddings.projection")
    if "patch_embed.norm" in name:
        name = name.replace("patch_embed.norm", "embeddings.patch_embeddings.layernorm")
    if "layers" in name:
        name = name.replace("layers", "encoder.stages")
    if "residual_group.blocks" in name:
        name = name.replace("residual_group.blocks", "layers")
    if "attn.proj" in name:
        name = name.replace("attn.proj", "attention.output.dense")
    if "attn" in name:
        name = name.replace("attn", "attention.self")
    if "norm1" in name:
        name = name.replace("norm1", "layernorm_before")
    if "norm2" in name:
        name = name.replace("norm2", "layernorm_after")
    if "mlp.fc1" in name:
        name = name.replace("mlp.fc1", "intermediate.dense")
    if "mlp.fc2" in name:
        name = name.replace("mlp.fc2", "output.dense")
110-        "SpeechT5Config": True,
111-        "SwinConfig": True,
112:        "Swin2SRConfig": True,
113-        "Swinv2Config": True,
114-        "SwitchTransformersConfig": True,
115-        "TableTransformerConfig": True,

~~~

#### 5. bash

~~~
cd /testbed; grep -rnE "(num_)?(out|output|in|input)_channels(=None| is None| is not None)|num_channels_|num_(out|in|input|output)_channels|channels_out" src/transformers/models --include=configuration_*.py | head -40; sed -n 185,215p src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py; python -c 'import transformers,torch;print(transformers.__file__,torch.__version__)'; sed -n 215,300p src/transformers/configuration_utils.py
~~~

**Result 5**

~~~
exit code 0, 12.3s
    transforms = Compose(
        [
            Resize((image_size, image_size)),
            ToTensor(),
            Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
        ]
    )
    pixel_values = transforms(image).unsqueeze(0)

    if config.num_channels == 1:
        pixel_values = pixel_values[:, 0, :, :].unsqueeze(1)

    outputs = model(pixel_values)

    # assert values
    if "Swin2SR_ClassicalSR_X2_64" in checkpoint_url:
        expected_shape = torch.Size([1, 3, 512, 512])
        expected_slice = torch.tensor(
            [[-0.7087, -0.7138, -0.6721], [-0.8340, -0.8095, -0.7298], [-0.9149, -0.8414, -0.7940]]
        )
    elif "Swin2SR_ClassicalSR_X4_64" in checkpoint_url:
        expected_shape = torch.Size([1, 3, 1024, 1024])
        expected_slice = torch.tensor(
            [[-0.7775, -0.8105, -0.8933], [-0.7764, -0.8356, -0.9225], [-0.7976, -0.8686, -0.9579]]
        )
    elif "Swin2SR_CompressedSR_X4_48" in checkpoint_url:
        # TODO values didn't match exactly here
        expected_shape = torch.Size([1, 3, 1024, 1024])
        expected_slice = torch.tensor(
            [[-0.8035, -0.7504, -0.7491], [-0.8538, -0.8124, -0.7782], [-0.8804, -0.8651, -0.8493]]
        )
/testbed/src/transformers/__init__.py 2.5.1+cpu
        pad_token_id (`int`, *optional*): The id of the _padding_ token.
        eos_token_id (`int`, *optional*): The id of the _end-of-stream_ token.
        decoder_start_token_id (`int`, *optional*):
            If an encoder-decoder model starts decoding with a different token than _bos_, the id of that token.
        sep_token_id (`int`, *optional*): The id of the _separation_ token.

        > PyTorch specific parameters

        torchscript (`bool`, *optional*, defaults to `False`):
            Whether or not the model should be used with Torchscript.
        tie_word_embeddings (`bool`, *optional*, defaults to `True`):
            Whether the model's input and output word embeddings should be tied. Note that this is only relevant if the
            model has a output word embedding layer.
        torch_dtype (`str`, *optional*):
            The `dtype` of the weights. This attribute can be used to initialize the model to a non-default `dtype`
            (which is normally `float32`) and thus allow for optimal storage allocation. For example, if the saved
            model is `float16`, ideally we want to load it back using the minimal amount of memory needed to load
            `float16` weights. Since the config object is stored in plain text, this attribute contains just the
            floating type string without the `torch.` prefix. For example, for `torch.float16` ``torch_dtype` is the
            `"float16"` string.

            This attribute is currently not being used during model loading time, but this may change in the future
            versions. But we can already start preparing for the future by saving the dtype with save_pretrained.

        > TensorFlow specific parameters

        use_bfloat16 (`bool`, *optional*, defaults to `False`):
            Whether or not the model should use BFloat16 scalars (only used by some TensorFlow models).
        tf_legacy_loss (`bool`, *optional*, defaults to `False`):
            Whether the model should use legacy TensorFlow losses. Legacy losses have variable output shapes and may
            not be XLA-compatible. This option is here for backward compatibility and will be removed in Transformers
            v5.
    """
    model_type: str = ""
    is_composition: bool = False
    attribute_map: Dict[str, str] = {}
    _auto_class: Optional[str] = None

    def __setattr__(self, key, value):
        if key in super().__getattribute__("attribute_map"):
            key = super().__getattribute__("attribute_map")[key]
        super().__setattr__(key, value)

    def __getattribute__(self, key):
        if key != "attribute_map" and key in super().__getattribute__("attribute_map"):
            key = super().__getattribute__("attribute_map")[key]
        return super().__getattribute__(key)

    def __init__(self, **kwargs):
        # Attributes with defaults
        self.return_dict = kwargs.pop("return_dict", True)
        self.output_hidden_states = kwargs.pop("output_hidden_states", False)
        self.output_attentions = kwargs.pop("output_attentions", False)
        self.torchscript = kwargs.pop("torchscript", False)  # Only used by PyTorch models
        self.torch_dtype = kwargs.pop("torch_dtype", None)  # Only used by PyTorch models
        self.use_bfloat16 = kwargs.pop("use_bfloat16", False)
        self.tf_legacy_loss = kwargs.pop("tf_legacy_loss", False)  # Only used by TensorFlow models
        self.pruned_heads = kwargs.pop("pruned_heads", {})
        self.tie_word_embeddings = kwargs.pop(
            "tie_word_embeddings", True
        )  # Whether input and output word embeddings should be tied for all MLM, LM and Seq2Seq models.

        # Is decoder is used in encoder-decoder models to differentiate encoder from decoder
        self.is_encoder_decoder = kwargs.pop("is_encoder_decoder", False)
        self.is_decoder = kwargs.pop("is_decoder", False)
        self.cross_attention_hidden_size = kwargs.pop("cross_attention_hidden_size", None)
        self.add_cross_attention = kwargs.pop("add_cross_attention", False)
        self.tie_encoder_decoder = kwargs.pop("tie_encoder_decoder", False)

        # Parameters for sequence generation
        self.max_length = kwargs.pop("max_length", 20)
        self.min_length = kwargs.pop("min_length", 0)
        self.do_sample = kwargs.pop("do_sample", False)
        self.early_stopping = kwargs.pop("early_stopping", False)
        self.num_beams = kwargs.pop("num_beams", 1)
        self.num_beam_groups = kwargs.pop("num_beam_groups", 1)
        self.diversity_penalty = kwargs.pop("diversity_penalty", 0.0)
        self.temperature = kwargs.pop("temperature", 1.0)
        self.top_k = kwargs.pop("top_k", 50)
        self.top_p = kwargs.pop("top_p", 1.0)
        self.typical_p = kwargs.pop("typical_p", 1.0)
        self.repetition_penalty = kwargs.pop("repetition_penalty", 1.0)
        self.length_penalty = kwargs.pop("length_penalty", 1.0)
        self.no_repeat_ngram_size = kwargs.pop("no_repeat_ngram_size", 0)
        self.encoder_no_repeat_ngram_size = kwargs.pop("encoder_no_repeat_ngram_size", 0)
        self.bad_words_ids = kwargs.pop("bad_words_ids", None)

~~~

**Assistant**

~~~
The main design points are settled. `num_channels` keeps its name because existing checkpoints and shared code rely on it, and `num_channels_out` defaults to it. I'm writing the tests first.
~~~

#### 6. bash

~~~
cd /testbed; grep -n "num_channels" tests/models/swin2sr/test_modeling_swin2sr.py; sed -n 95,140p src/transformers/pipelines/image_to_image.py; git status --short
~~~

**Result 6**

~~~
exit code 0, 0.5s
48:        num_channels=3,
72:        self.num_channels = num_channels
98:        pixel_values = floats_tensor([self.batch_size, self.num_channels, self.image_size, self.image_size])
112:            num_channels=self.num_channels,
148:            result.reconstruction.shape, (self.batch_size, self.num_channels, expected_image_size, expected_image_size)
                The pipeline handles three types of images:

                - A string containing a http link pointing to an image
                - A string containing a local path to an image
                - An image loaded in PIL directly

                The pipeline accepts either a single image or a batch of images, which must then be passed as a string.
                Images in a batch must all be in the same format: all as http links, all as local paths, or all as PIL
                images.
            timeout (`float`, *optional*, defaults to None):
                The maximum time in seconds to wait for fetching images from the web. If None, no timeout is used and
                the call may block forever.

        Return:
            An image (Image.Image) or a list of images (List["Image.Image"]) containing result(s). If the input is a
            single image, the return will be also a single image, if the input is a list of several images, it will
            return a list of transformed images.
        """
        return super().__call__(images, **kwargs)

    def _forward(self, model_inputs):
        model_outputs = self.model(**model_inputs)
        return model_outputs

    def preprocess(self, image, timeout=None):
        image = load_image(image, timeout=timeout)
        inputs = self.image_processor(images=[image], return_tensors="pt")
        return inputs

    def postprocess(self, model_outputs):
        images = []
        if "reconstruction" in model_outputs.keys():
            outputs = model_outputs.reconstruction
        for output in outputs:
            output = output.data.squeeze().float().cpu().clamp_(0, 1).numpy()
            output = np.moveaxis(output, source=0, destination=-1)
            output = (output * 255.0).round().astype(np.uint8)  # float32 to uint8
            images.append(Image.fromarray(output))

        return images if len(images) > 1 else images[0]

~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "        num_channels=3,\n        embed_dim=16,",
 "new": "        num_channels=3,\n        num_channels_out=1,\n        embed_dim=16,"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "        self.num_channels = num_channels\n",
 "new": "        self.num_channels = num_channels\n        self.num_channels_out = num_channels_out\n"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "            num_channels=self.num_channels,\n",
 "new": "            num_channels=self.num_channels,\n            num_channels_out=self.num_channels_out,\n"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "            result.reconstruction.shape, (self.batch_size, self.num_channels, expected_image_size, expected_image_size)\n        )",
 "new": "            result.reconstruction.shape,\n            (self.batch_size, self.num_channels_out, expected_image_size, expected_image_size),\n        )"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "        self.model_tester.create_and_check_for_image_super_resolution(*config_and_inputs)\n\n",
 "new": "        self.model_tester.create_and_check_for_image_super_resolution(*config_and_inputs)\n\n    def test_config_num_channels_out(self):\n        # by default, the number of output channels follows the number of input channels\n        self.assertEqual(Swin2SRConfig().num_channels, 3)\n        self.assertEqual(Swin2SRConfig().num_channels_out, 3)\n        self.assertEqual(Swin2SRConfig(num_channels=1).num_channels_out, 1)\n\n        config = Swin2SRConfig(num_channels=4, num_channels_out=3)\n        self.assertEqual(config.num_channels, 4)\n        self.assertEqual(config.num_channels_out, 3)\n\n        config = Swin2SRConfig.from_dict(config.to_dict())\n        self.assertEqual(config.num_channels, 4)\n        self.assertEqual(config.num_channels_out, 3)\n\n    def test_image_super_resolution_num_channels(self):\n        upsamplers = [(\"pixelshuffle\", 2), (\"pixelshuffle_aux\", 2), (\"pixelshuffledirect\", 2), (\"nearest+conv\", 4)]\n        upsamplers += [(\"\", 1), (None, 1)]\n\n        for upsampler, upscale in upsamplers:\n            for num_channels, num_channels_out in [(3, 3), (3, 1), (1, 3), (4, 3), (3, 4), (1, 1), (4, None)]:\n                with self.subTest(upsampler=upsampler, num_channels=num_channels, num_channels_out=num_channels_out):\n                    config = self.model_tester.get_config()\n                    kwargs = {**config.to_dict(), \"upsampler\": upsampler, \"upscale\": upscale}\n                    kwargs.update(num_channels=num_channels, num_channels_out=num_channels_out)\n                    model = Swin2SRForImageSuperResolution(Swin2SRConfig(**kwargs)).to(torch_device).eval()\n\n                    # height and width that are not a multiple of the window size are padded\n                    pixel_values = floats_tensor([2, num_channels, 16, 16])\n                    with torch.no_grad():\n                        reconstruction = model(pixel_values).reconstruction\n\n                    expected_channels = num_channels if num_channels_out is None else num_channels_out\n                    self.assertEqual(reconstruction.shape, (2, expected_channels, 16 * upscale, 16 * upscale))\n\n    def test_image_super_resolution_output_mean(self):\n        # with a zeroed out head, only the mean of the output channels is left: RGB mean for 3 channels, 0 otherwise\n        rgb_mean = torch.tensor([0.4488, 0.4371, 0.4040], device=torch_device)\n        for num_channels, num_channels_out in [(3, 3), (4, 3), (1, 3), (3, 1), (3, 4)]:\n            with self.subTest(num_channels=num_channels, num_channels_out=num_channels_out):\n                config = self.model_tester.get_config()\n                config.num_channels = num_channels\n                config.num_channels_out = num_channels_out\n                model = Swin2SRForImageSuperResolution(config).to(torch_device).eval()\n                nn.init.zeros_(model.upsample.final_convolution.weight)\n                with torch.no_grad():\n                    reconstruction = model(floats_tensor([2, num_channels, 16, 16])).reconstruction\n\n                expected = rgb_mean if num_channels_out == 3 else torch.zeros(num_channels_out, device=torch_device)\n                expected = expected.view(1, -1, 1, 1).expand_as(reconstruction)\n                self.assertTrue(torch.allclose(reconstruction, expected, atol=1e-6))\n\n"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/models/swin2sr/test_modeling_swin2sr.py",
 "old": "                    # height and width that are not a multiple of the window size are padded\n",
 "new": ""
}
~~~

**Result 12**

~~~
Edited /testbed/tests/models/swin2sr/test_modeling_swin2sr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; python -m pytest -q tests/models/swin2sr 2>&1 | tail -30
cat > /tmp/ref.py <<'E'
import torch,sys
from transformers import Swin2SRConfig, Swin2SRForImageSuperResolution as M
o={}
for u,s in [("pixelshuffle",2),("pixelshuffle_aux",2),("pixelshuffledirect",2),("nearest+conv",4),("",1)]:
  for c in (1,3):
    if c==1 and u=="pixelshuffle_aux": continue
    torch.manual_seed(0)
    m=M(Swin2SRConfig(num_channels=c,embed_dim=16,depths=[1,1],num_heads=[2,2],window_size=2,upsampler=u,upscale=s,img_range=2.0)).eval()
    with torch.no_grad(): o[u,c]=(m(torch.rand(1,c,15,16)).reconstruction if u is None else m(torch.rand(1,c,16,16)).reconstruction, list(m.state_dict()))
if sys.argv[1]=="save": torch.save(o,"/tmp/ref.pt")
else:
  r=torch.load("/tmp/ref.pt",weights_only=False)
  print(all(torch.equal(r[k][0],o[k][0]) and r[k][1]==o[k][1] for k in r), len(r))
E
python /tmp/ref.py save 2>&1 | tail -3
~~~

**Result 13**

~~~
exit code 0, 123.6s
    @mark.flash_attn_test

tests/test_modeling_common.py:2839
  /testbed/tests/test_modeling_common.py:2839: PytestUnknownMarkWarning: Unknown pytest.mark.flash_attn_test - is this a typo?  You can register custom marks to avoid this warning - for details, see https://docs.pytest.org/en/stable/how-to/mark.html
    @mark.flash_attn_test

tests/test_modeling_common.py:2876
  /testbed/tests/test_modeling_common.py:2876: PytestUnknownMarkWarning: Unknown pytest.mark.flash_attn_test - is this a typo?  You can register custom marks to avoid this warning - for details, see https://docs.pytest.org/en/stable/how-to/mark.html
    @mark.flash_attn_test

tests/test_modeling_common.py:2913
  /testbed/tests/test_modeling_common.py:2913: PytestUnknownMarkWarning: Unknown pytest.mark.flash_attn_test - is this a typo?  You can register custom marks to avoid this warning - for details, see https://docs.pytest.org/en/stable/how-to/mark.html
    @mark.flash_attn_test

tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_correct_missing_keys
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_load_save_without_tied_weights
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_model_weights_reload_no_missing_tied_weights
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_save_load
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_save_load_fast_init_from_base
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_save_load_fast_init_to_base
  /testbed/src/transformers/modeling_utils.py:484: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    return torch.load(checkpoint_file, map_location=map_location)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_config_num_channels_out
FAILED tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_image_super_resolution_num_channels
FAILED tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_image_super_resolution_output_mean
FAILED tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_model_for_image_super_resolution
4 failed, 49 passed, 49 skipped, 17 warnings in 71.35s (0:01:11)
/testbed/src/transformers/utils/generic.py:311: FutureWarning: `torch.utils._pytree._register_pytree_node` is deprecated. Please use `torch.utils._pytree.register_pytree_node` instead.
  torch.utils._pytree._register_pytree_node(
[W1223 08:44:02.388223152 NNPACK.cpp:61] Could not initialize NNPACK! Reason: Unsupported hardware.

~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
The new tests fail for the issue's reason, so I'm moving on to the source fix.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/configuration_swin2sr.py",
 "old": "            The number of input channels.\n",
 "new": "            The number of input channels.\n        num_channels_out (`int`, *optional*, defaults to `num_channels`):\n            The number of output channels. If not set, it will be set to `num_channels`.\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/models/swin2sr/configuration_swin2sr.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/configuration_swin2sr.py",
 "old": "        num_channels=3,\n",
 "new": "        num_channels=3,\n        num_channels_out=None,\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/models/swin2sr/configuration_swin2sr.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/configuration_swin2sr.py",
 "old": "        self.num_channels = num_channels\n",
 "new": "        self.num_channels = num_channels\n        self.num_channels_out = num_channels if num_channels_out is None else num_channels_out\n"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/models/swin2sr/configuration_swin2sr.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py",
 "old": "        config.num_channels = 1\n",
 "new": "        config.num_channels = 1\n        config.num_channels_out = 1\n"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)",
 "new": "        self.final_convolution = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)",
 "replace_all": true
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (3 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "        self.conv_aux = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)\n        self.conv_after_aux = nn.Sequential(nn.Conv2d(3, num_features, 3, 1, 1), nn.LeakyReLU(inplace=True))",
 "new": "        self.conv_aux = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)\n        self.conv_after_aux = nn.Sequential(\n            nn.Conv2d(config.num_channels_out, num_features, 3, 1, 1), nn.LeakyReLU(inplace=True)\n        )"
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels)",
 "new": "UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels_out)"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels, 3, 1, 1)",
 "new": "            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels_out, 3, 1, 1)"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "        if config.num_channels == 3:\n            rgb_mean = (0.4488, 0.4371, 0.4040)\n            self.mean = torch.Tensor(rgb_mean).view(1, 3, 1, 1)\n        else:\n            self.mean = torch.zeros(1, 1, 1, 1)\n        self.img_range",
 "new": "        self.mean = get_channel_mean(config.num_channels)\n        self.img_range"
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "# Copied from transformers.models.swin.modeling_swin.window_partition\n",
 "new": "def get_channel_mean(num_channels):\n    \"\"\"\n    Returns the mean used to (de)normalize images: the RGB mean for images with 3 channels, 0 otherwise.\n    \"\"\"\n    if num_channels == 3:\n        rgb_mean = (0.4488, 0.4371, 0.4040)\n        return torch.Tensor(rgb_mean).view(1, 3, 1, 1)\n    return torch.zeros(1, 1, 1, 1)\n\n\n# Copied from transformers.models.swin.modeling_swin.window_partition\n"
}
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "        self.upscale = config.upscale\n\n        # Upsampler\n",
 "new": "        self.upscale = config.upscale\n        # the output can have a different number of channels than the input, hence it has its own mean\n        self.mean_out = get_channel_mean(config.num_channels_out)\n\n        # Upsampler\n"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "        sequence_output = outputs[0]\n\n        if self.upsampler in",
 "new": "        sequence_output = outputs[0]\n        mean_out = self.mean_out.type_as(pixel_values)\n\n        if self.upsampler in"
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/models/swin2sr/modeling_swin2sr.py",
 "old": "            aux = aux / self.swin2sr.img_range + self.swin2sr.mean\n        else:\n            reconstruction = pixel_values + self.final_convolution(sequence_output)\n\n        reconstruction = reconstruction / self.swin2sr.img_range + self.swin2sr.mean",
 "new": "            aux = aux / self.swin2sr.img_range + mean_out\n        else:\n            reconstruction = self.final_convolution(sequence_output)\n            # the residual connection is only possible if input and output have the same number of channels\n            if self.config.num_channels == self.config.num_channels_out:\n                reconstruction = pixel_values + reconstruction\n\n        reconstruction = reconstruction / self.swin2sr.img_range + mean_out"
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/models/swin2sr/modeling_swin2sr.py (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; git diff src; python /tmp/ref.py cmp 2>&1 | tail -1\npython -m pytest -q tests/models/swin2sr 2>&1 | tail -6\nfor s in check_copies check_config_docstrings check_config_attributes check_docstrings; do echo \"== $s\"; python utils/$s.py 2>&1 | tail -4; done\nruff check src/transformers/models/swin2sr tests/models/swin2sr; black --check src/transformers/models/swin2sr tests/models/swin2sr\npython - <<'E' 2>&1 | tail -2\nfrom transformers.models.swin2sr.convert_swin2sr_original_to_pytorch import get_config\nc=get_config(\"Swin2SR_Jpeg_dynamic\"); print(c.num_channels,c.num_channels_out)\nE\ngit status --short",
 "timeout_s": 900
}
~~~

**Result 27**

~~~
exit code 0, 38.2s
diff --git a/src/transformers/models/swin2sr/configuration_swin2sr.py b/src/transformers/models/swin2sr/configuration_swin2sr.py
index c65274e0a..286c6709e 100644
--- a/src/transformers/models/swin2sr/configuration_swin2sr.py
+++ b/src/transformers/models/swin2sr/configuration_swin2sr.py
@@ -44,6 +44,8 @@ class Swin2SRConfig(PretrainedConfig):
             The size (resolution) of each patch.
         num_channels (`int`, *optional*, defaults to 3):
             The number of input channels.
+        num_channels_out (`int`, *optional*, defaults to `num_channels`):
+            The number of output channels. If not set, it will be set to `num_channels`.
         embed_dim (`int`, *optional*, defaults to 180):
             Dimensionality of patch embedding.
         depths (`list(int)`, *optional*, defaults to `[6, 6, 6, 6, 6, 6]`):
@@ -108,6 +110,7 @@ class Swin2SRConfig(PretrainedConfig):
         image_size=64,
         patch_size=1,
         num_channels=3,
+        num_channels_out=None,
         embed_dim=180,
         depths=[6, 6, 6, 6, 6, 6],
         num_heads=[6, 6, 6, 6, 6, 6],
@@ -132,6 +135,7 @@ class Swin2SRConfig(PretrainedConfig):
         self.image_size = image_size
         self.patch_size = patch_size
         self.num_channels = num_channels
+        self.num_channels_out = num_channels if num_channels_out is None else num_channels_out
         self.embed_dim = embed_dim
         self.depths = depths
         self.num_layers = len(depths)
diff --git a/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py b/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py
index 6884bf0af..923be1244 100644
--- a/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py
+++ b/src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py
@@ -43,6 +43,7 @@ def get_config(checkpoint_url):
         config.upsampler = "nearest+conv"
     elif "Swin2SR_Jpeg_dynamic" in checkpoint_url:
         config.num_channels = 1
+        config.num_channels_out = 1
         config.upscale = 1
         config.image_size = 126
         config.window_size = 7
diff --git a/src/transformers/models/swin2sr/modeling_swin2sr.py b/src/transformers/models/swin2sr/modeling_swin2sr.py
index 72de9ac1c..10b44d178 100644
--- a/src/transformers/models/swin2sr/modeling_swin2sr.py
+++ b/src/transformers/models/swin2sr/modeling_swin2sr.py
@@ -81,6 +81,16 @@ class Swin2SREncoderOutput(ModelOutput):
     attentions: Optional[Tuple[torch.FloatTensor]] = None


+def get_channel_mean(num_channels):
+    """
+    Returns the mean used to (de)normalize images: the RGB mean for images with 3 channels, 0 otherwise.
+    """
+    if num_channels == 3:
+        rgb_mean = (0.4488, 0.4371, 0.4040)
+        return torch.Tensor(rgb_mean).view(1, 3, 1, 1)
+    return torch.zeros(1, 1, 1, 1)
+
+
 # Copied from transformers.models.swin.modeling_swin.window_partition
 def window_partition(input_feature, window_size):
     """
@@ -849,11 +859,7 @@ class Swin2SRModel(Swin2SRPreTrainedModel):
         super().__init__(config)
         self.config = config

-        if config.num_channels == 3:
-            rgb_mean = (0.4488, 0.4371, 0.4040)
-            self.mean = torch.Tensor(rgb_mean).view(1, 3, 1, 1)
-        else:
-            self.mean = torch.zeros(1, 1, 1, 1)
+        self.mean = get_channel_mean(config.num_channels)
         self.img_range = config.img_range

         self.first_convolution = nn.Conv2d(config.num_channels, config.embed_dim, 3, 1, 1)
@@ -1026,7 +1032,7 @@ class PixelShuffleUpsampler(nn.Module):
         self.conv_before_upsample = nn.Conv2d(config.embed_dim, num_features, 3, 1, 1)
         self.activation = nn.LeakyReLU(inplace=True)
         self.upsample = Upsample(config.upscale, num_features)
-        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
+        self.final_convolution = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)

     def forward(self, sequence_output):
         x = self.conv_before_upsample(sequence_output)
@@ -1048,7 +1054,7 @@ class NearestConvUpsampler(nn.Module):
         self.conv_up1 = nn.Conv2d(num_features, num_features, 3, 1, 1)
         self.conv_up2 = nn.Conv2d(num_features, num_features, 3, 1, 1)
         self.conv_hr = nn.Conv2d(num_features, num_features, 3, 1, 1)
-        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
+        self.final_convolution = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)
         self.lrelu = nn.LeakyReLU(negative_slope=0.2, inplace=True)

     def forward(self, sequence_output):
@@ -1072,10 +1078,12 @@ class PixelShuffleAuxUpsampler(nn.Module):
         self.conv_bicubic = nn.Conv2d(config.num_channels, num_features, 3, 1, 1)
         self.conv_before_upsample = nn.Conv2d(config.embed_dim, num_features, 3, 1, 1)
         self.activation = nn.LeakyReLU(inplace=True)
-        self.conv_aux = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
-        self.conv_after_aux = nn.Sequential(nn.Conv2d(3, num_features, 3, 1, 1), nn.LeakyReLU(inplace=True))
+        self.conv_aux = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)
+        self.conv_after_aux = nn.Sequential(
+            nn.Conv2d(config.num_channels_out, num_features, 3, 1, 1), nn.LeakyReLU(inplace=True)
+        )
         self.upsample = Upsample(config.upscale, num_features)
-        self.final_convolution = nn.Conv2d(num_features, config.num_channels, 3, 1, 1)
+        self.final_convolution = nn.Conv2d(num_features, config.num_channels_out, 3, 1, 1)

     def forward(self, sequence_output, bicubic, height, width):
         bicubic = self.conv_bicubic(bicubic)
@@ -1105,6 +1113,8 @@ class Swin2SRForImageSuperResolution(Swin2SRPreTrainedModel):
         self.swin2sr = Swin2SRModel(config)
         self.upsampler = config.upsampler
         self.upscale = config.upscale
+        # the output can have a different number of channels than the input, hence it has its own mean
+        self.mean_out = get_channel_mean(config.num_channels_out)

         # Upsampler
         num_features = 64
@@ -1114,13 +1124,13 @@ class Swin2SRForImageSuperResolution(Swin2SRPreTrainedModel):
             self.upsample = PixelShuffleAuxUpsampler(config, num_features)
         elif self.upsampler == "pixelshuffledirect":
             # for lightweight SR (to save parameters)
-            self.upsample = UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels)
+            self.upsample = UpsampleOneStep(config.upscale, config.embed_dim, config.num_channels_out)
         elif self.upsampler == "nearest+conv":
             # for real-world SR (less artifacts)
             self.upsample = NearestConvUpsampler(config, num_features)
         else:
             # for image denoising and JPEG compression artifact reduction
-            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels, 3, 1, 1)
+            self.final_convolution = nn.Conv2d(config.embed_dim, config.num_channels_out, 3, 1, 1)

         # Initialize weights and apply final processing
         self.post_init()
@@ -1186,16 +1196,20 @@ class Swin2SRForImageSuperResolution(Swin2SRPreTrainedModel):
         )

         sequence_output = outputs[0]
+        mean_out = self.mean_out.type_as(pixel_values)

         if self.upsampler in ["pixelshuffle", "pixelshuffledirect", "nearest+conv"]:
             reconstruction = self.upsample(sequence_output)
         elif self.upsampler == "pixelshuffle_aux":
             reconstruction, aux = self.upsample(sequence_output, bicubic, height, width)
-            aux = aux / self.swin2sr.img_range + self.swin2sr.mean
+            aux = aux / self.swin2sr.img_range + mean_out
         else:
-            reconstruction = pixel_values + self.final_convolution(sequence_output)
+            reconstruction = self.final_convolution(sequence_output)
+            # the residual connection is only possible if input and output have the same number of channels
+            if self.config.num_channels == self.config.num_channels_out:
+                reconstruction = pixel_values + reconstruction

-        reconstruction = reconstruction / self.swin2sr.img_range + self.swin2sr.mean
+        reconstruction = reconstruction / self.swin2sr.img_range + mean_out
         reconstruction = reconstruction[:, :, : height * self.upscale, : width * self.upscale]

         loss = None
True 9
tests/models/swin2sr/test_modeling_swin2sr.py::Swin2SRModelTest::test_save_load_fast_init_to_base
  /testbed/src/transformers/modeling_utils.py:484: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    return torch.load(checkpoint_file, map_location=map_location)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
53 passed, 49 skipped, 17 warnings in 12.14s
== check_copies
== check_config_docstrings
== check_config_attributes
== check_docstrings
/usr/local/bin/python: can't open file '/testbed/utils/check_docstrings.py': [Errno 2] No such file or directory
/usr/bin/bash: line 4: ruff: command not found
All done! ✨ 🍰 ✨
8 files would be left unchanged.
  torch.utils._pytree._register_pytree_node(
1 1
 M src/transformers/models/swin2sr/configuration_swin2sr.py
 M src/transformers/models/swin2sr/convert_swin2sr_original_to_pytorch.py
 M src/transformers/models/swin2sr/modeling_swin2sr.py
 M tests/models/swin2sr/test_modeling_swin2sr.py

~~~

**Assistant**

~~~
Swin2SR can now use a different number of output channels than input channels, through a new `num_channels_out` option on `Swin2SRConfig`. For example, `Swin2SRConfig(num_channels=4, num_channels_out=3)` takes 4-band input and produces RGB. The Swin2SR tests pass, including the ones I added; the slow tests that need downloaded checkpoints were skipped.

**What changed**
- **Config:** the issue suggested "something like" `num_channels_in`/`num_channels_out`. I kept `num_channels` as the input count so existing checkpoints and code still work. `num_channels_out` defaults to `num_channels`.
- **Upsamplers:** every upsampler type now produces `num_channels_out` channels. This also fixes a hardcoded `3` in `pixelshuffle_aux`, which broke it for any other channel count.
- **Colour mean:** input and output now each use a mean based on their own channel count (the RGB mean for 3 channels, zero otherwise). Otherwise, a 1-channel output from RGB input would have been silently expanded back to 3 channels.
- **No upsampler (denoising/JPEG):** this mode adds the input image to the output, which only works when the channel counts match. When they differ, the model predicts the output directly.
- **Conversion script:** the grayscale JPEG checkpoint now sets both counts to 1.

With equal input and output channels, outputs and weight names were identical before and after the change in all nine setups I compared (randomly initialised models).

**Things to know**
- **Changing `num_channels` later:** if you change it on an existing config, or pass it as an override to `from_pretrained`, `num_channels_out` doesn't follow, so set both.
- **Positional arguments:** `num_channels_out` comes right after `num_channels`, as in the issue, so code passing later config arguments by position would shift by one.
- **Image-to-image pipeline:** from reading the code, its post-processing appears to transpose single-channel outputs. That was already there for grayscale models and I left it alone, but 1-channel outputs are now easier to hit.
~~~

Session completed.
