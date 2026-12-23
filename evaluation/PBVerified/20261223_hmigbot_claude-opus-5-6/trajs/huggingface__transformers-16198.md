# huggingface__transformers-16198

Local evaluation result: resolved.

Submitted patch SHA-256: `b90322c7bb3abcaf6ff6e28e5dc656facaecde24e4c1b51c23871bec6f6afda6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat src/transformers/models/clip/configuration_clip.py; git log --oneline | head -3; grep -rln "vision_config_dict\|text_config_dict" src tests templates docs; ls tests/clip tests/models/clip 2>/dev/null
~~~

**Result 1**

~~~
exit code 2, 0.5s
# coding=utf-8
# Copyright 2021 The HuggingFace Inc. team. All rights reserved.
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
""" CLIP model configuration"""

import copy

from ...configuration_utils import PretrainedConfig
from ...utils import logging


logger = logging.get_logger(__name__)

CLIP_PRETRAINED_CONFIG_ARCHIVE_MAP = {
    "openai/clip-vit-base-patch32": "https://huggingface.co/openai/clip-vit-base-patch32/resolve/main/config.json",
    # See all CLIP models at https://huggingface.co/models?filter=clip
}


class CLIPTextConfig(PretrainedConfig):
    r"""
    This is the configuration class to store the configuration of a [`CLIPModel`]. It is used to instantiate an CLIP
    model according to the specified arguments, defining the model architecture. Instantiating a configuration with the
    defaults will yield a similar configuration to that of the CLIP
    [openai/clip-vit-base-patch32](https://huggingface.co/openai/clip-vit-base-patch32) architecture.

    Configuration objects inherit from [`PretrainedConfig`] and can be used to control the model outputs. Read the
    documentation from [`PretrainedConfig`] for more information.


    Args:
        vocab_size (`int`, *optional*, defaults to 49408):
            Vocabulary size of the CLIP text model. Defines the number of different tokens that can be represented by
            the `inputs_ids` passed when calling [`CLIPModel`].
        hidden_size (`int`, *optional*, defaults to 512):
            Dimensionality of the encoder layers and the pooler layer.
        intermediate_size (`int`, *optional*, defaults to 2048):
            Dimensionality of the "intermediate" (i.e., feed-forward) layer in the Transformer encoder.
        num_hidden_layers (`int`, *optional*, defaults to 12):
            Number of hidden layers in the Transformer encoder.
        num_attention_heads (`int`, *optional*, defaults to 8):
            Number of attention heads for each attention layer in the Transformer encoder.
        max_position_embeddings (`int`, *optional*, defaults to 77):
            The maximum sequence length that this model might ever be used with. Typically set this to something large
            just in case (e.g., 512 or 1024 or 2048).
        hidden_act (`str` or `function`, *optional*, defaults to `"quick_gelu"`):
            The non-linear activation function (function or string) in the encoder and pooler. If string, `"gelu"`,
            `"relu"`, `"selu"` and `"gelu_new"` ``"quick_gelu"` are supported. layer_norm_eps (`float`, *optional*,
            defaults to 1e-5): The epsilon used by the layer normalization layers.
        attention_dropout (`float`, *optional*, defaults to 0.0):
            The dropout ratio for the attention probabilities.
        dropout (`float`, *optional*, defaults to 0.0):
            The dropout probabilitiy for all fully connected layers in the embeddings, encoder, and pooler.
        initializer_range (`float`, *optional*, defaults to 0.02):
            The standard deviation of the truncated_normal_initializer for initializing all weight matrices.
        initializer_factor (`float``, *optional*, defaults to 1):
            A factor for initializing all weight matrices (should be kept to 1, used internally for initialization
            testing).

    Example:

    ```python
    >>> from transformers import CLIPTextModel, CLIPTextConfig

    >>> # Initializing a CLIPTextModel with openai/clip-vit-base-patch32 style configuration
    >>> configuration = CLIPTextConfig()

    >>> # Initializing a CLIPTextConfig from the openai/clip-vit-base-patch32 style configuration
    >>> model = CLIPTextModel(configuration)

    >>> # Accessing the model configuration
    >>> configuration = model.config
    ```"""
    model_type = "clip_text_model"

    def __init__(
        self,
        vocab_size=49408,
        hidden_size=512,
        intermediate_size=2048,
        num_hidden_layers=12,
        num_attention_heads=8,
        max_position_embeddings=77,
        hidden_act="quick_gelu",
        layer_norm_eps=0.00001,
        dropout=0.0,
        attention_dropout=0.0,
        initializer_range=0.02,
        initializer_factor=1.0,
        pad_token_id=1,
        bos_token_id=0,
        eos_token_id=2,
        **kwargs
    ):
        super().__init__(pad_token_id=pad_token_id, bos_token_id=bos_token_id, eos_token_id=eos_token_id, **kwargs)

        self.vocab_size = vocab_size
        self.hidden_size = hidden_size
        self.intermediate_size = intermediate_size
        self.dropout = dropout
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.max_position_embeddings = max_position_embeddings
        self.layer_norm_eps = layer_norm_eps
        self.hidden_act = hidden_act
        self.initializer_range = initializer_range
        self.initializer_factor = initializer_factor
        self.attention_dropout = attention_dropout


class CLIPVisionConfig(PretrainedConfig):
    r"""
    This is the configuration class to store the configuration of a [`CLIPModel`]. It is used to instantiate an CLIP
    model according to the specified arguments, defining the model architecture. Instantiating a configuration with the
    defaults will yield a similar configuration to that of the CLIP
    [openai/clip-vit-base-patch32](https://huggingface.co/openai/clip-vit-base-patch32) architecture.

    Configuration objects inherit from [`PretrainedConfig`] and can be used to control the model outputs. Read the
    documentation from [`PretrainedConfig`] for more information.


    Args:
        hidden_size (`int`, *optional*, defaults to 768):
            Dimensionality of the encoder layers and the pooler layer.
        intermediate_size (`int`, *optional*, defaults to 3072):
            Dimensionality of the "intermediate" (i.e., feed-forward) layer in the Transformer encoder.
        num_hidden_layers (`int`, *optional*, defaults to 12):
            Number of hidden layers in the Transformer encoder.
        num_attention_heads (`int`, *optional*, defaults to 12):
            Number of attention heads for each attention layer in the Transformer encoder.
        image_size (`int`, *optional*, defaults to 224):
            The size (resolution) of each image.
        patch_size (`int`, *optional*, defaults to 32):
            The size (resolution) of each patch.
        hidden_act (`str` or `function`, *optional*, defaults to `"quick_gelu"`):
            The non-linear activation function (function or string) in the encoder and pooler. If string, `"gelu"`,
            `"relu"`, `"selu"` and `"gelu_new"` ``"quick_gelu"` are supported. layer_norm_eps (`float`, *optional*,
            defaults to 1e-5): The epsilon used by the layer normalization layers.
        dropout (`float`, *optional*, defaults to 0.0):
            The dropout probabilitiy for all fully connected layers in the embeddings, encoder, and pooler.
        attention_dropout (`float`, *optional*, defaults to 0.0):
            The dropout ratio for the attention probabilities.
        initializer_range (`float`, *optional*, defaults to 0.02):
            The standard deviation of the truncated_normal_initializer for initializing all weight matrices.
        initializer_factor (`float``, *optional*, defaults to 1):
            A factor for initializing all weight matrices (should be kept to 1, used internally for initialization
            testing).

    Example:

    ```python
    >>> from transformers import CLIPVisionModel, CLIPVisionConfig

    >>> # Initializing a CLIPVisionModel with openai/clip-vit-base-patch32 style configuration
    >>> configuration = CLIPVisionConfig()

    >>> # Initializing a CLIPVisionModel model from the openai/clip-vit-base-patch32 style configuration
    >>> model = CLIPVisionModel(configuration)

    >>> # Accessing the model configuration
    >>> configuration = model.config
    ```"""

    model_type = "clip_vision_model"

    def __init__(
        self,
        hidden_size=768,
        intermediate_size=3072,
        num_hidden_layers=12,
        num_attention_heads=12,
        image_size=224,
        patch_size=32,
        hidden_act="quick_gelu",
        layer_norm_eps=0.00001,
        dropout=0.0,
        attention_dropout=0.0,
        initializer_range=0.02,
        initializer_factor=1.0,
        **kwargs
    ):
        super().__init__(**kwargs)

        self.hidden_size = hidden_size
        self.intermediate_size = intermediate_size
        self.dropout = dropout
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.patch_size = patch_size
        self.image_size = image_size
        self.initializer_range = initializer_range
        self.initializer_factor = initializer_factor
        self.attention_dropout = attention_dropout
        self.layer_norm_eps = layer_norm_eps
        self.hidden_act = hidden_act


class CLIPConfig(PretrainedConfig):
    r"""
    [`CLIPConfig`] is the configuration class to store the configuration of a [`CLIPModel`]. It is used to instantiate
    CLIP model according to the specified arguments, defining the text model and vision model configs.

    Configuration objects inherit from [`PretrainedConfig`] and can be used to control the model outputs. Read the
    documentation from [`PretrainedConfig`] for more information.

    Args:
        text_config_dict (`dict`, *optional*):
            Dictionary of configuration options used to initialize [`CLIPTextConfig`].
        vision_config_dict (`dict`, *optional*):
            Dictionary of configuration options used to initialize [`CLIPVisionConfig`].
        projection_dim (`int`, *optional*, defaults to 512):
            Dimentionality of text and vision projection layers.
        logit_scale_init_value (`float`, *optional*, defaults to 2.6592):
            The inital value of the *logit_scale* paramter. Default is used as per the original CLIP implementation.
        kwargs (*optional*):
            Dictionary of keyword arguments.
    """

    model_type = "clip"
    is_composition = True

    def __init__(
        self,
        text_config_dict=None,
        vision_config_dict=None,
        projection_dim=512,
        logit_scale_init_value=2.6592,
        **kwargs
    ):
        super().__init__(text_config_dict=text_config_dict, vision_config_dict=vision_config_dict, **kwargs)

        if text_config_dict is None:
            text_config_dict = {}
            logger.info("text_config_dict is None. Initializing the CLIPTextConfig with default values.")

        if vision_config_dict is None:
            vision_config_dict = {}
            logger.info("vision_config_dict is None. initializing the CLIPVisionConfig with default values.")

        self.text_config = CLIPTextConfig(**text_config_dict)
        self.vision_config = CLIPVisionConfig(**vision_config_dict)

        self.projection_dim = projection_dim
        self.logit_scale_init_value = logit_scale_init_value
        self.initializer_factor = 1.0

    @classmethod
    def from_text_vision_configs(cls, text_config: CLIPTextConfig, vision_config: CLIPVisionConfig, **kwargs):
        r"""
        Instantiate a [`CLIPConfig`] (or a derived class) from clip text model configuration and clip vision model
        configuration.

        Returns:
            [`CLIPConfig`]: An instance of a configuration object
        """

        return cls(text_config_dict=text_config.to_dict(), vision_config_dict=vision_config.to_dict(), **kwargs)

    def to_dict(self):
        """
        Serializes this instance to a Python dictionary. Override the default [`~PretrainedConfig.to_dict`].

        Returns:
            `Dict[str, any]`: Dictionary of all the attributes that make up this configuration instance,
        """
        output = copy.deepcopy(self.__dict__)
        output["text_config"] = self.text_config.to_dict()
        output["vision_config"] = self.vision_config.to_dict()
        output["model_type"] = self.__class__.model_type
        return output
d35e0c624 Minor fixes to XTREME-S (#16193)
8cc925a24 TF clearer model variable naming: blenderbot (#16192)
0f35cda45 TF clearer model variable naming: funnel (#16178)
src/transformers/models/clip/configuration_clip.py
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py
tests/clip:
__init__.py
test_feature_extraction_clip.py
test_modeling_clip.py
test_modeling_flax_clip.py
test_modeling_tf_clip.py
test_processor_clip.py
test_tokenization_clip.py

~~~

#### 2. bash

~~~
grep -rn "def from_pretrained" src/transformers/models/*/configuration_*.py src/transformers/configuration_utils.py; sed -n 440,720p src/transformers/configuration_utils.py; grep -rn "config_dict\b" src/transformers/models/*/configuration_*.py | head -80
~~~

**Result 2**

~~~
exit code 0, 0.4s
src/transformers/models/auto/configuration_auto.py:558:    def from_pretrained(cls, pretrained_model_name_or_path, **kwargs):
src/transformers/configuration_utils.py:447:    def from_pretrained(cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs) -> "PretrainedConfig":
        logger.info(f"Configuration saved in {output_config_file}")

        if push_to_hub:
            url = self._push_to_hub(repo, commit_message=commit_message)
            logger.info(f"Configuration pushed to the hub in this commit: {url}")

    @classmethod
    def from_pretrained(cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs) -> "PretrainedConfig":
        r"""
        Instantiate a [`PretrainedConfig`] (or a derived class) from a pretrained model configuration.

        Args:
            pretrained_model_name_or_path (`str` or `os.PathLike`):
                This can be either:

                - a string, the *model id* of a pretrained model configuration hosted inside a model repo on
                  huggingface.co. Valid model ids can be located at the root-level, like `bert-base-uncased`, or
                  namespaced under a user or organization name, like `dbmdz/bert-base-german-cased`.
                - a path to a *directory* containing a configuration file saved using the
                  [`~PretrainedConfig.save_pretrained`] method, e.g., `./my_model_directory/`.
                - a path or url to a saved configuration JSON *file*, e.g., `./my_model_directory/configuration.json`.
            cache_dir (`str` or `os.PathLike`, *optional*):
                Path to a directory in which a downloaded pretrained model configuration should be cached if the
                standard cache should not be used.
            force_download (`bool`, *optional*, defaults to `False`):
                Whether or not to force to (re-)download the configuration files and override the cached versions if
                they exist.
            resume_download (`bool`, *optional*, defaults to `False`):
                Whether or not to delete incompletely received file. Attempts to resume the download if such a file
                exists.
            proxies (`Dict[str, str]`, *optional*):
                A dictionary of proxy servers to use by protocol or endpoint, e.g., `{'http': 'foo.bar:3128',
                'http://hostname': 'foo.bar:4012'}.` The proxies are used on each request.
            use_auth_token (`str` or *bool*, *optional*):
                The token to use as HTTP bearer [redacted] for remote files. If `True`, will use the token generated
                when running `transformers-cli login` (stored in `~/.huggingface`).
            revision(`str`, *optional*, defaults to `"main"`):
                The specific model version to use. It can be a branch name, a tag name, or a commit id, since we use a
                git-based system for storing models and other artifacts on huggingface.co, so `revision` can be any
                identifier allowed by git.
            return_unused_kwargs (`bool`, *optional*, defaults to `False`):
                If `False`, then this function returns just the final configuration object.

                If `True`, then this functions returns a `Tuple(config, unused_kwargs)` where *unused_kwargs* is a
                dictionary consisting of the key/value pairs whose keys are not configuration attributes: i.e., the
                part of `kwargs` which has not been used to update `config` and is otherwise ignored.
            kwargs (`Dict[str, Any]`, *optional*):
                The values in kwargs of any keys which are configuration attributes will be used to override the loaded
                values. Behavior concerning key/value pairs whose keys are *not* configuration attributes is controlled
                by the `return_unused_kwargs` keyword parameter.

        <Tip>

        Passing `use_auth_token=True` is required when you want to use a private model.

        </Tip>

        Returns:
            [`PretrainedConfig`]: The configuration object instantiated from this pretrained model.

        Examples:

        ```python
        # We can't instantiate directly the base class *PretrainedConfig* so let's show the examples on a
        # derived class: BertConfig
        config = BertConfig.from_pretrained(
            "bert-base-uncased"
        )  # Download configuration from huggingface.co and cache.
        config = BertConfig.from_pretrained(
            "./test/saved_model/"
        )  # E.g. config (or model) was saved using *save_pretrained('./test/saved_model/')*
        config = BertConfig.from_pretrained("./test/saved_model/my_configuration.json")
        config = BertConfig.from_pretrained("bert-base-uncased", output_attentions=True, foo=False)
        assert config.output_attentions == True
        config, unused_kwargs = BertConfig.from_pretrained(
            "bert-base-uncased", output_attentions=True, foo=False, return_unused_kwargs=True
        )
        assert config.output_attentions == True
        assert unused_kwargs == {"foo": False}
        ```"""
        config_dict, kwargs = cls.get_config_dict(pretrained_model_name_or_path, **kwargs)
        if "model_type" in config_dict and hasattr(cls, "model_type") and config_dict["model_type"] != cls.model_type:
            logger.warning(
                f"You are using a model of type {config_dict['model_type']} to instantiate a model of type "
                f"{cls.model_type}. This is not supported for all configurations of models and can yield errors."
            )

        return cls.from_dict(config_dict, **kwargs)

    @classmethod
    def get_config_dict(
        cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs
    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:
        """
        From a `pretrained_model_name_or_path`, resolve to a dictionary of parameters, to be used for instantiating a
        [`PretrainedConfig`] u
...[1042 characters omitted]...
 cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs
    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:
        cache_dir = kwargs.pop("cache_dir", None)
        force_download = kwargs.pop("force_download", False)
        resume_download = kwargs.pop("resume_download", False)
        proxies = kwargs.pop("proxies", None)
        use_auth_token = kwargs.pop("use_auth_token", None)
        local_files_only = kwargs.pop("local_files_only", False)
        revision = kwargs.pop("revision", None)
        from_pipeline = kwargs.pop("_from_pipeline", None)
        from_auto_class = kwargs.pop("_from_auto", False)

        user_agent = {"file_type": "config", "from_auto_class": from_auto_class}
        if from_pipeline is not None:
            user_agent["using_pipeline"] = from_pipeline

        if is_offline_mode() and not local_files_only:
            logger.info("Offline mode: forcing local_files_only=True")
            local_files_only = True

        pretrained_model_name_or_path = str(pretrained_model_name_or_path)
        if os.path.isfile(pretrained_model_name_or_path) or is_remote_url(pretrained_model_name_or_path):
            config_file = pretrained_model_name_or_path
        else:
            configuration_file = kwargs.pop("_configuration_file", CONFIG_NAME)

            if os.path.isdir(pretrained_model_name_or_path):
                config_file = os.path.join(pretrained_model_name_or_path, configuration_file)
            else:
                config_file = hf_bucket_url(
                    pretrained_model_name_or_path, filename=configuration_file, revision=revision, mirror=None
                )

        try:
            # Load from URL or cache if already cached
            resolved_config_file = cached_path(
                config_file,
                cache_dir=cache_dir,
                force_download=force_download,
                proxies=proxies,
                resume_download=resume_download,
                local_files_only=local_files_only,
                use_auth_token=use_auth_token,
                user_agent=user_agent,
            )

        except RepositoryNotFoundError:
            raise EnvironmentError(
                f"{pretrained_model_name_or_path} is not a local folder and is not a valid model identifier listed on "
                "'https://huggingface.co/models'\nIf this is a private repository, make sure to pass a token having "
                "permission to this repo with `use_auth_token` or log in with `huggingface-cli login` and pass "
                "`use_auth_token=True`."
            )
        except RevisionNotFoundError:
            raise EnvironmentError(
                f"{revision} is not a valid git identifier (branch name, tag name or commit id) that exists for this "
                f"model name. Check the model page at 'https://huggingface.co/{pretrained_model_name_or_path}' for "
                "available revisions."
            )
        except EntryNotFoundError:
            raise EnvironmentError(
                f"{pretrained_model_name_or_path} does not appear to have a file named {configuration_file}."
            )
        except HTTPError:
            raise EnvironmentError(
                "We couldn't connect to 'https://huggingface.co/' to load this model and it looks like "
                f"{pretrained_model_name_or_path} is not the path to a directory containing a {configuration_file} "
                "file.\nCheckout your internet connection or see how to run the library in offline mode at "
                "'https://huggingface.co/docs/transformers/installation#offline-mode'."
            )
        except EnvironmentError:
            raise EnvironmentError(
                f"Can't load config for '{pretrained_model_name_or_path}'. If you were trying to load it from "
                "'https://huggingface.co/models', make sure you don't have a local directory with the same name. "
                f"Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a directory "
                f"containing a {configuration_file} file"
            )

        try:
            # Load config dict
            config_dict = cls._dict_from_json_file(resolved_config_file)
        except (json.JSONDecodeError, UnicodeDecodeError):
            raise EnvironmentError(
                f"It looks like the config file at '{resolved_config_file}' is not a valid JSON file."
            )

        if resolved_config_file == config_file:
            logger.info(f"loading configuration file {config_file}")
        else:
            logger.info(f"loading configuration file {config_file} from cache at {resolved_config_file}")

        return config_dict, kwargs

    @classmethod
    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "PretrainedConfig":
        """
        Instantiates a [`PretrainedConfig`] from a Python dictionary of parameters.

        Args:
            config_dict (`Dict[str, Any]`):
                Dictionary that will be used to instantiate the configuration object. Such a dictionary can be
                retrieved from a pretrained checkpoint by leveraging the [`~PretrainedConfig.get_config_dict`] method.
            kwargs (`Dict[str, Any]`):
                Additional parameters from which to initialize the configuration object.

        Returns:
            [`PretrainedConfig`]: The configuration object instantiated from those parameters.
        """
        return_unused_kwargs = kwargs.pop("return_unused_kwargs", False)

        config = cls(**config_dict)

        if hasattr(config, "pruned_heads"):
            config.pruned_heads = dict((int(key), value) for key, value in config.pruned_heads.items())

        # Update config with kwargs if needed
        to_remove = []
        for key, value in kwargs.items():
            if hasattr(config, key):
                setattr(config, key, value)
                if key != "torch_dtype":
                    to_remove.append(key)
        for key in to_remove:
            kwargs.pop(key, None)

        logger.info(f"Model config {config}")
        if return_unused_kwargs:
            return config, kwargs
        else:
            return config

    @classmethod
    def from_json_file(cls, json_file: Union[str, os.PathLike]) -> "PretrainedConfig":
        """
        Instantiates a [`PretrainedConfig`] from the path to a JSON file of parameters.

        Args:
            json_file (`str` or `os.PathLike`):
                Path to the JSON file containing the parameters.

        Returns:
            [`PretrainedConfig`]: The configuration object instantiated from that JSON file.

        """
        config_dict = cls._dict_from_json_file(json_file)
        return cls(**config_dict)

    @classmethod
    def _dict_from_json_file(cls, json_file: Union[str, os.PathLike]):
        with open(json_file, "r", encoding="utf-8") as reader:
            text = reader.read()
        return json.loads(text)

    def __eq__(self, other):
        return self.__dict__ == other.__dict__

    def __repr__(self):
        return f"{self.__class__.__name__} {self.to_json_string()}"

    def to_diff_dict(self) -> Dict[str, Any]:
        """
src/transformers/models/auto/configuration_auto.py:644:        config_dict, _ = PretrainedConfig.get_config_dict(pretrained_model_name_or_path, **kwargs)
src/transformers/models/auto/configuration_auto.py:645:        if "auto_map" in config_dict and "AutoConfig" in config_dict["auto_map"]:
src/transformers/models/auto/configuration_auto.py:657:            class_ref = config_dict["auto_map"]["AutoConfig"]
src/transformers/models/auto/configuration_auto.py:663:        elif "model_type" in config_dict:
src/transformers/models/auto/configuration_auto.py:664:            config_class = CONFIG_MAPPING[config_dict["model_type"]]
src/transformers/models/auto/configuration_auto.py:665:            return config_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/configuration_auto.py:670:                    return config_class.from_dict(config_dict, **kwargs)
src/transformers/models/clip/configuration_clip.py:218:        text_config_dict (`dict`, *optional*):
src/transformers/models/clip/configuration_clip.py:220:        vision_config_dict (`dict`, *optional*):
src/transformers/models/clip/configuration_clip.py:235:        text_config_dict=None,
src/transformers/models/clip/configuration_clip.py:236:        vision_config_dict=None,
src/transformers/models/clip/configuration_clip.py:241:        super().__init__(text_config_dict=text_config_dict, vision_config_dict=vision_config_dict, **kwargs)
src/transformers/models/clip/configuration_clip.py:243:        if text_config_dict is None:
src/transformers/models/clip/configuration_clip.py:244:            text_config_dict = {}
src/transformers/models/clip/configuration_clip.py:245:            logger.info("text_config_dict is None. Initializing the CLIPTextConfig with default values.")
src/transformers/models/clip/configuration_clip.py:247:        if vision_config_dict is None:
src/transformers/models/clip/configuration_clip.py:248:            vision_config_dict = {}
src/transformers/models/clip/configuration_clip.py:249:            logger.info("vision_config_dict is None. initializing the CLIPVisionConfig with default values.")
src/transformers/models/clip/configuration_clip.py:251:        self.text_config = CLIPTextConfig(**text_config_dict)
src/transformers/models/clip/configuration_clip.py:252:        self.vision_config = CLIPVisionConfig(**vision_config_dict)
src/transformers/models/clip/configuration_clip.py:268:        return cls(text_config_dict=text_config.to_dict(), vision_config_dict=vision_config.to_dict(), **kwargs)
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py:38:        text_config_dict (`dict`):
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py:40:        vision_config_dict (`dict`):

~~~

#### 3. bash

~~~
grep -rln "vision_config" src templates tests; grep -rn "CLIPVisionConfig\|CLIPTextConfig" src --include=*.py | grep -v "models/clip/"; grep -n "is_composition" -r src | head -40; sed -n 720,860p src/transformers/configuration_utils.py; git log --oneline -8 -- src/transformers/models/clip tests/clip
~~~

**Result 3**

~~~
exit code 0, 0.4s
src/transformers/models/clip/modeling_tf_clip.py
src/transformers/models/clip/convert_clip_original_pytorch_to_hf.py
src/transformers/models/clip/configuration_clip.py
src/transformers/models/clip/modeling_flax_clip.py
src/transformers/models/clip/modeling_clip.py
src/transformers/models/vision_text_dual_encoder/modeling_vision_text_dual_encoder.py
src/transformers/models/vision_text_dual_encoder/modeling_flax_vision_text_dual_encoder.py
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py
tests/clip/test_modeling_flax_clip.py
tests/clip/test_modeling_tf_clip.py
tests/clip/test_modeling_clip.py
tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py
tests/vision_text_dual_encoder/test_modeling_vision_text_dual_encoder.py
src/transformers/models/vision_text_dual_encoder/modeling_vision_text_dual_encoder.py:28:from ..clip.modeling_clip import CLIPOutput, CLIPVisionConfig, CLIPVisionModel
src/transformers/models/vision_text_dual_encoder/modeling_vision_text_dual_encoder.py:187:            if isinstance(config.vision_config, CLIPVisionConfig):
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py:22:from ..clip.configuration_clip import CLIPVisionConfig
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py:96:            self.vision_config = CLIPVisionConfig(**vision_config)
src/transformers/__init__.py:197:        "CLIPTextConfig",
src/transformers/__init__.py:199:        "CLIPVisionConfig",
src/transformers/__init__.py:2525:        CLIPTextConfig,
src/transformers/__init__.py:2527:        CLIPVisionConfig,
src/transformers/models/clip/configuration_clip.py:231:    is_composition = True
src/transformers/models/encoder_decoder/configuration_encoder_decoder.py:73:    is_composition = True
src/transformers/models/vision_encoder_decoder/configuration_vision_encoder_decoder.py:74:    is_composition = True
src/transformers/models/rag/configuration_rag.py:84:    is_composition = True
src/transformers/models/speech_encoder_decoder/configuration_speech_encoder_decoder.py:74:    is_composition = True
src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py:76:    is_composition = True
src/transformers/configuration_utils.py:69:    - **is_composition** (`bool`) -- Whether the config class is composed of multiple sub-configs. In this case the
src/transformers/configuration_utils.py:240:    is_composition: bool = False
src/transformers/configuration_utils.py:733:        class_config_dict = self.__class__().to_dict() if not self.is_composition else {}
        """
        Removes all attributes from config which correspond to the default config attributes for better readability and
        serializes to a Python dictionary.

        Returns:
            `Dict[str, Any]`: Dictionary of all the attributes that make up this configuration instance,
        """
        config_dict = self.to_dict()

        # get the default config dict
        default_config_dict = PretrainedConfig().to_dict()

        # get class specific config dict
        class_config_dict = self.__class__().to_dict() if not self.is_composition else {}

        serializable_config_dict = {}

        # only serialize values that differ from the default config
        for key, value in config_dict.items():
            if (
                key not in default_config_dict
                or key == "transformers_version"
                or value != default_config_dict[key]
                or (key in class_config_dict and value != class_config_dict[key])
            ):
                serializable_config_dict[key] = value

        self.dict_torch_dtype_to_str(serializable_config_dict)

        return serializable_config_dict

    def to_dict(self) -> Dict[str, Any]:
        """
        Serializes this instance to a Python dictionary.

        Returns:
            `Dict[str, Any]`: Dictionary of all the attributes that make up this configuration instance.
        """
        output = copy.deepcopy(self.__dict__)
        if hasattr(self.__class__, "model_type"):
            output["model_type"] = self.__class__.model_type
        if "_auto_class" in output:
            del output["_auto_class"]

        # Transformers version when serializing the model
        output["transformers_version"] = __version__

        self.dict_torch_dtype_to_str(output)

        return output

    def to_json_string(self, use_diff: bool = True) -> str:
        """
        Serializes this instance to a JSON string.

        Args:
            use_diff (`bool`, *optional*, defaults to `True`):
                If set to `True`, only the difference between the config instance and the default `PretrainedConfig()`
                is serialized to JSON string.

        Returns:
            `str`: String containing all the attributes that make up this configuration instance in JSON format.
        """
        if use_diff is True:
            config_dict = self.to_diff_dict()
        else:
            config_dict = self.to_dict()
        return json.dumps(config_dict, indent=2, sort_keys=True) + "\n"

    def to_json_file(self, json_file_path: Union[str, os.PathLike], use_diff: bool = True):
        """
        Save this instance to a JSON file.

        Args:
            json_file_path (`str` or `os.PathLike`):
                Path to the JSON file in which this configuration instance's parameters will be saved.
            use_diff (`bool`, *optional*, defaults to `True`):
                If set to `True`, only the difference between the config instance and the default `PretrainedConfig()`
                is serialized to JSON file.
        """
        with open(json_file_path, "w", encoding="utf-8") as writer:
            writer.write(self.to_json_string(use_diff=use_diff))

    def update(self, config_dict: Dict[str, Any]):
        """
        Updates attributes of this class with attributes from `config_dict`.

        Args:
            config_dict (`Dict[str, Any]`): Dictionary of attributes that should be updated for this class.
        """
        for key, value in config_dict.items():
            setattr(self, key, value)

    def update_from_string(self, update_str: str):
        """
        Updates attributes of this class with attributes from `update_str`.

        The expected format is ints, floats and strings as is, and for booleans use `true` or `false`. For example:
        "n_embd=10,resid_pdrop=0.2,scale_attn_weights=false,summary_type=cls_index"

        The keys to change have to already exist in the config object.

        Args:
            update_str (`str`): String with attributes that should be updated for this class.

        """

        d = dict(x.split("=") for x in update_str.split(","))
        for k, v in d.items():
            if not hasattr(self, k):
                raise ValueError(f"key {k} isn't in the original config dict")

            old_v = getattr(self, k)
            if isinstance(old_v, bool):
                if v.lower() in ["true", "1", "y", "yes"]:
                    v = True
                elif v.lower() in ["false", "0", "n", "no"]:
                    v = False
                else:
                    raise ValueError(f"can't derive true or false from {v} (key {k})")
            elif isinstance(old_v, int):
                v = int(v)
            elif isinstance(old_v, float):
                v = float(v)
            elif not isinstance(old_v, str):
                raise ValueError(
                    f"You can only update int, float, bool or string values in the config, got {v} for key {k}"
                )

            setattr(self, k, v)

    def dict_torch_dtype_to_str(self, d: Dict[str, Any]) -> None:
        """
        Checks whether the passed dictionary and its nested dicts have a *torch_dtype* key and if it's not None,
        converts torch.dtype to a string of just the type. For example, `torch.float32` get converted into *"float32"*
        string, which can then be stored in the json format.
        """
        if d.get("torch_dtype", None) is not None and not isinstance(d["torch_dtype"], str):
            d["torch_dtype"] = str(d["torch_dtype"]).split(".")[1]
        for value in d.values():
            if isinstance(value, dict):
f86235ad1 Add type annotations for CLIP (torch) (#16059) (#16106)
97e32b785 Improve model variable naming - CLIP [TF]  (#16128)
6b104c5bb Support CLIPTokenizerFast for CLIPProcessor (#15913)
29c10a41d [Test refactor 1/5] Per-folder tests reorganization (#15725)
de737866f [CLIP] fix grad ckpt (#15789)
a3e607d19 Supporting Merges.txt files than contain an endline. (#15782)
e93763d42 fix CLIP fast tokenizer and change some properties of the slow version (#15067)
2e12b907a TF generate refactor - Greedy Search (#15562)

~~~

#### 4. bash

~~~
sed -n 15,75p tests/clip/test_modeling_clip.py; grep -n "def test\|^class\|tempfile" tests/clip/test_modeling_clip.py; sed -n 395,570p tests/clip/test_modeling_clip.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
""" Testing suite for the PyTorch CLIP model. """


import inspect
import os
import tempfile
import unittest

import numpy as np

import requests
import transformers
from transformers import CLIPConfig, CLIPTextConfig, CLIPVisionConfig
from transformers.file_utils import is_torch_available, is_vision_available
from transformers.testing_utils import (
    is_flax_available,
    is_pt_flax_cross_test,
    is_pt_tf_cross_test,
    require_torch,
    require_vision,
    slow,
    torch_device,
)

from ..test_configuration_common import ConfigTester
from ..test_modeling_common import (
    ModelTesterMixin,
    _config_zero_init,
    floats_tensor,
    ids_tensor,
    random_attention_mask,
)


if is_torch_available():
    import torch
    from torch import nn

    from transformers import CLIPModel, CLIPTextModel, CLIPVisionModel
    from transformers.models.clip.modeling_clip import CLIP_PRETRAINED_MODEL_ARCHIVE_LIST


if is_vision_available():
    from PIL import Image

    from transformers import CLIPProcessor


if is_flax_available():
    import jax.numpy as jnp
    from transformers.modeling_flax_pytorch_utils import (
        convert_pytorch_state_dict_to_flax,
        load_flax_weights_in_pytorch_model,
    )


class CLIPVisionModelTester:
    def __init__(
        self,
        parent,
        batch_size=12,
20:import tempfile
71:class CLIPVisionModelTester:
145:class CLIPVisionModelTest(ModelTesterMixin, unittest.TestCase):
162:    def test_config(self):
165:    def test_inputs_embeds(self):
169:    def test_model_common_attributes(self):
178:    def test_forward_signature(self):
190:    def test_model(self):
194:    def test_attention_outputs(self):
250:    def test_hidden_states_output(self):
289:    def test_training(self):
292:    def test_training_gradient_checkpointing(self):
297:    def test_save_load_fast_init_from_base(self):
302:    def test_save_load_fast_init_to_base(self):
306:    def test_model_from_pretrained(self):
312:class CLIPTextModelTester:
398:class CLIPTextModelTest(ModelTesterMixin, unittest.TestCase):
408:    def test_config(self):
411:    def test_model(self):
415:    def test_training(self):
418:    def test_training_gradient_checkpointing(self):
421:    def test_inputs_embeds(self):
427:    def test_save_load_fast_init_from_base(self):
432:    def test_save_load_fast_init_to_base(self):
436:    def test_model_from_pretrained(self):
442:class CLIPModelTester:
486:class CLIPModelTest(ModelTesterMixin, unittest.TestCase):
496:    def test_model(self):
501:    def test_hidden_states_output(self):
505:    def test_inputs_embeds(self):
509:    def test_retain_grad_hidden_states_attentions(self):
513:    def test_model_common_attributes(self):
517:    def test_initialization(self):
559:            with tempfile.TemporaryDirectory() as tmp_dir_name:
593:    def test_pt_tf_model_equivalence(self):
677:            with tempfile.TemporaryDirectory() as tmpdirname:
737:    def test_equivalence_pt_to_flax(self):
780:                with tempfile.TemporaryDirectory() as tmpdirname:
794:    def test_equivalence_flax_to_pt(self):
840:                with tempfile.TemporaryDirectory() as tmpdirname:
854:    def test_model_from_pretrained(self):
869:class CLIPModelIntegrationTest(unittest.TestCase):
871:    def test_inference(self):


@require_torch
class CLIPTextModelTest(ModelTesterMixin, unittest.TestCase):

    all_model_classes = (CLIPTextModel,) if is_torch_available() else ()
    test_pruning = False
    test_head_masking = False

    def setUp(self):
        self.model_tester = CLIPTextModelTester(self)
        self.config_tester = ConfigTester(self, config_class=CLIPTextConfig, hidden_size=37)

    def test_config(self):
        self.config_tester.run_common_tests()

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    def test_training(self):
        pass

    def test_training_gradient_checkpointing(self):
        pass

    def test_inputs_embeds(self):
        # CLIP does not use inputs_embeds
        pass

    # skip this test as CLIPTextModel has no base class and is
    # not available in MODEL_MAPPING
    def test_save_load_fast_init_from_base(self):
        pass

    # skip this test as CLIPTextModel has no base class and is
    # not available in MODEL_MAPPING
    def test_save_load_fast_init_to_base(self):
        pass

    @slow
    def test_model_from_pretrained(self):
        for model_name in CLIP_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = CLIPTextModel.from_pretrained(model_name)
            self.assertIsNotNone(model)


class CLIPModelTester:
    def __init__(self, parent, is_training=True):
        self.parent = parent
        self.text_model_tester = CLIPTextModelTester(parent)
        self.vision_model_tester = CLIPVisionModelTester(parent)
        self.is_training = is_training

    def prepare_config_and_inputs(self):
        text_config, input_ids, attention_mask = self.text_model_tester.prepare_config_and_inputs()
        vision_config, pixel_values = self.vision_model_tester.prepare_config_and_inputs()

        config = self.get_config()

        return config, input_ids, attention_mask, pixel_values

    def get_config(self):
        return CLIPConfig.from_text_vision_configs(
            self.text_model_tester.get_config(), self.vision_model_tester.get_config(), projection_dim=64
        )

    def create_and_check_model(self, config, input_ids, attention_mask, pixel_values):
        model = CLIPModel(config).to(torch_device).eval()
        with torch.no_grad():
            result = model(input_ids, pixel_values, attention_mask)
        self.parent.assertEqual(
            result.logits_per_image.shape, (self.vision_model_tester.batch_size, self.text_model_tester.batch_size)
        )
        self.parent.assertEqual(
            result.logits_per_text.shape, (self.text_model_tester.batch_size, self.vision_model_tester.batch_size)
        )

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        config, input_ids, attention_mask, pixel_values = config_and_inputs
        inputs_dict = {
            "input_ids": input_ids,
            "attention_mask": attention_mask,
            "pixel_values": pixel_values,
            "return_loss": True,
        }
        return config, inputs_dict


@require_torch
class CLIPModelTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (CLIPModel,) if is_torch_available() else ()
    test_head_masking = False
    test_pruning = False
    test_resize_embeddings = False
    test_attention_outputs = False

    def setUp(self):
        self.model_tester = CLIPModelTester(self)

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    # hidden_states are tested in individual model tests
    def test_hidden_states_output(self):
        pass

    # input_embeds are tested in individual model tests
    def test_inputs_embeds(self):
        pass

    # tested in individual model tests
    def test_retain_grad_hidden_states_attentions(self):
        pass

    # CLIPModel does not have input/output embeddings
    def test_model_common_attributes(self):
        pass

    # override as the `logit_scale` parameter initilization is different for CLIP
    def test_initialization(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        configs_no_init = _config_zero_init(config)
        for model_class in self.all_model_classes:
            model = model_class(config=configs_no_init)
            for name, param in model.named_parameters():
                if param.requires_grad:
                    # check if `logit_scale` is initilized as per the original implementation
                    if name == "logit_scale":
                        self.assertAlmostEqual(
                            param.data.item(),
                            np.log(1 / 0.07),
                            delta=1e-3,
                            msg=f"Parameter {name} of model {model_class} seems not properly initialized",
                        )
                    else:
                        self.assertIn(
                            ((param.data.mean() * 1e9).round() / 1e9).item(),
                            [0.0, 1.0],
                            msg=f"Parameter {name} of model {model_class} seems not properly initialized",
                        )

    def _create_and_check_torchscript(self, config, inputs_dict):
        if not self.test_torchscript:
            return

        configs_no_init = _config_zero_init(config)  # To be sure we have no Nan
        configs_no_init.torchscript = True
        configs_no_init.return_dict = False
        for model_class in self.all_model_classes:
            model = model_class(config=configs_no_init)
            model.to(torch_device)
            model.eval()

            try:
                input_ids = inputs_dict["input_ids"]
                pixel_values = inputs_dict["pixel_values"]  # CLIP needs pixel_values
                traced_model = torch.jit.trace(model, (input_ids, pixel_values))
            except RuntimeError:
                self.fail("Couldn't trace module.")

            with tempfile.TemporaryDirectory() as tmp_dir_name:
                pt_file_name = os.path.join(tmp_dir_name, "traced_model.pt")

                try:
                    torch.jit.save(traced_model, pt_file_name)
                except Exception:
                    self.fail("Couldn't save module.")

                try:
                    loaded_model = torch.jit.load(pt_file_name)
                except Exception:
                    self.fail("Couldn't load module.")

~~~

#### 5. bash

~~~
grep -n "def test\|^class\|tempfile\|from_pretrained" tests/clip/test_modeling_flax_clip.py tests/clip/test_modeling_tf_clip.py; sed -n 15,60p tests/clip/test_modeling_tf_clip.py; grep -n "config_class\|base_model_prefix\|^class\|_keys_to" src/transformers/models/clip/modeling*.py; python -c "
import transformers;print(transformers.__file__)
import torch;print(torch.__version__)
import tensorflow, flax" 2>&1 | tail -4; cat tests/test_configuration_common.py | sed -n 80,330p
~~~

**Result 5**

~~~
exit code 0, 3.8s
tests/clip/test_modeling_flax_clip.py:2:import tempfile
tests/clip/test_modeling_flax_clip.py:27:class FlaxCLIPVisionModelTester:
tests/clip/test_modeling_flax_clip.py:85:class FlaxCLIPVisionModelTest(FlaxModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_flax_clip.py:96:    def test_forward_signature(self):
tests/clip/test_modeling_flax_clip.py:108:    def test_jit_compilation(self):
tests/clip/test_modeling_flax_clip.py:131:    def test_hidden_states_output(self):
tests/clip/test_modeling_flax_clip.py:163:    def test_attention_outputs(self):
tests/clip/test_modeling_flax_clip.py:213:    def test_save_load_from_base(self):
tests/clip/test_modeling_flax_clip.py:217:    def test_save_load_to_base(self):
tests/clip/test_modeling_flax_clip.py:222:    def test_save_load_from_base_pt(self):
tests/clip/test_modeling_flax_clip.py:227:    def test_save_load_to_base_pt(self):
tests/clip/test_modeling_flax_clip.py:232:    def test_save_load_bf16_to_base_pt(self):
tests/clip/test_modeling_flax_clip.py:236:    def test_model_from_pretrained(self):
tests/clip/test_modeling_flax_clip.py:238:            model = model_class_name.from_pretrained("openai/clip-vit-base-patch32", from_pt=True)
tests/clip/test_modeling_flax_clip.py:243:class FlaxCLIPTextModelTester:
tests/clip/test_modeling_flax_clip.py:316:class FlaxCLIPTextModelTest(FlaxModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_flax_clip.py:323:    def test_save_load_from_base(self):
tests/clip/test_modeling_flax_clip.py:327:    def test_save_load_to_base(self):
tests/clip/test_modeling_flax_clip.py:332:    def test_save_load_from_base_pt(self):
tests/clip/test_modeling_flax_clip.py:337:    def test_save_load_to_base_pt(self):
tests/clip/test_modeling_flax_clip.py:342:    def test_save_load_bf16_to_base_pt(self):
tests/clip/test_modeling_flax_clip.py:346:    def test_model_from_pretrained(self):
tests/clip/test_modeling_flax_clip.py:348:            model = model_class_name.from_pretrained("openai/clip-vit-base-patch32", from_pt=True)
tests/clip/test_modeling_flax_clip.py:353:class FlaxCLIPModelTester:
tests/clip/test_modeling_flax_clip.py:380:class FlaxCLIPModelTest(FlaxModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_flax_clip.py:388:    def test_hidden_states_output(self):
tests/clip/test_modeling_flax_clip.py:391:    def test_jit_compilation(self):
tests/clip/test_modeling_flax_clip.py:414:    def test_forward_signature(self):
tests/clip/test_modeling_flax_clip.py:426:    def test_get_image_features(self):
tests/clip/test_modeling_flax_clip.py:444:    def test_get_text_features(self):
tests/clip/test_modeling_flax_clip.py:463:    def test_model_from_pretrained(self):
tests/clip/test_modeling_flax_clip.py:465:            model = model_class_name.from_pretrained("openai/clip-vit-base-patch32", from_pt=True)
tests/clip/test_modeling_flax_clip.py:472:    def test_equivalence_pt_to_flax(self):
tests/clip/test_modeling_flax_clip.py:499:                with tempfile.TemporaryDirectory() as tmpdirname:
tests/clip/test_modeling_flax_clip.py:501:                    fx_model_loaded = model_class.from_pretrained(tmpdirname, from_pt=True)
tests/clip/test_modeling_flax_clip.py:513:    def test_equivalence_flax_to_pt(self):
tests/clip/test_modeling_flax_clip.py:542:                with tempfile.TemporaryDirectory() as tmpdirname:
tests/clip/test_modeling_flax_clip.py:544:                    pt_model_loaded = pt_model_class.from_pretrained(tmpdirname, from_flax=True)
tests/clip/test_modeling_flax_clip.py:557:    def test_from_pretrained_save_pretrained(self):
tests/clip/test_modeling_flax_clip.py:571:                with tempfile.TemporaryDirectory() as tmpdirname:
tests/clip/test_modeling_flax_clip.py:573:                    model_loaded = model_class.from_pretrained(tmpdirname)
tests/clip/test_modeling_flax_clip.py:581:                with tempfile.TemporaryDirectory() as tmpdirname:
tests/clip/test_modeling_flax_clip.py:583:                    model_loaded = model_class.from_pretrained(tmpdirname)
tests/clip/test_modeling_tf_clip.py:20:import tempfile
tests/clip/test_modeling_tf_clip.py:47:class TFCLIPVisionModelTester:
tests/clip/test_modeling_tf_clip.py:118:class TFCLIPVisionModelTest(TFModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_tf_clip.py:135:    def test_config(self):
tests/clip/test_modeling_tf_clip.py:138:    def test_inputs_embeds(self):
tests/clip/test_modeling_tf_clip.py:142:    def test_graph_mode_with_inputs_embeds(self):
tests/clip/test_modeling_tf_clip.py:146:    def test_model_common_attributes(self):
tests/clip/test_modeling_tf_clip.py:155:    def test_forward_signature(self):
tests/clip/test_modeling_tf_clip.py:167:    def test_model(self):
tests/clip/test_modeling_tf_clip.py:171:    def test_attention_outputs(self):
tests/clip/test_modeling_tf_clip.py:218:    def test_hidden_states_output(self):
tests/clip/test_modeling_tf_clip.py:255:    def test_model_from_pretrained(self):
tests/clip/test_modeling_tf_clip.py:257:            model = TFCLIPVisionModel.from_pretrained(model_name)
tests/clip/test_modeling_tf_clip.py:261:class TFCLIPTextModelTester:
tests/clip/test_modeling_tf_clip.py:337:class TFCLIPTextModelTest(TFModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_tf_clip.py:348:    def test_config(self):
tests/clip/test_modeling_tf_clip.py:351:    def test_model(self):
tests/clip/test_modeling_tf_clip.py:355:    def test_inputs_embeds(self):
tests/clip/test_modeling_tf_clip.py:360:    def test_model_from_pretrained(self):
tests/clip/test_modeling_tf_clip.py:362:            model = TFCLIPTextModel.from_pretrained(model_name)
tests/clip/test_modeling_tf_clip.py:366:class TFCLIPModelTester:
tests/clip/test_modeling_tf_clip.py:409:class TFCLIPModelTest(TFModelTesterMixin, unittest.TestCase):
tests/clip/test_modeling_tf_clip.py:420:    def test_model(self):
tests/clip/test_modeling_tf_clip.py:425:    def test_hidden_states_output(self):
tests/clip/test_modeling_tf_clip.py:42
...[11371 characters omitted]...
, name, idx)
                self.parent.assertEqual(
                    getattr(config, name), idx, msg=f"`{name} value {idx} expected, but was {getattr(config, name)}"
                )
            except NotImplementedError:
                # Some models might not be able to implement setters for common_properties
                # In that case, a NotImplementedError is raised
                pass

        # Test if config class can be called with Config(prop_name=..)
        for idx, name in enumerate(common_properties):
            try:
                config = self.config_class(**{name: idx})
                self.parent.assertEqual(
                    getattr(config, name), idx, msg=f"`{name} value {idx} expected, but was {getattr(config, name)}"
                )
            except NotImplementedError:
                # Some models might not be able to implement setters for common_properties
                # In that case, a NotImplementedError is raised
                pass

    def create_and_test_config_to_json_string(self):
        config = self.config_class(**self.inputs_dict)
        obj = json.loads(config.to_json_string())
        for key, value in self.inputs_dict.items():
            self.parent.assertEqual(obj[key], value)

    def create_and_test_config_to_json_file(self):
        config_first = self.config_class(**self.inputs_dict)

        with tempfile.TemporaryDirectory() as tmpdirname:
            json_file_path = os.path.join(tmpdirname, "config.json")
            config_first.to_json_file(json_file_path)
            config_second = self.config_class.from_json_file(json_file_path)

        self.parent.assertEqual(config_second.to_dict(), config_first.to_dict())

    def create_and_test_config_from_and_save_pretrained(self):
        config_first = self.config_class(**self.inputs_dict)

        with tempfile.TemporaryDirectory() as tmpdirname:
            config_first.save_pretrained(tmpdirname)
            config_second = self.config_class.from_pretrained(tmpdirname)

        self.parent.assertEqual(config_second.to_dict(), config_first.to_dict())

    def create_and_test_config_with_num_labels(self):
        config = self.config_class(**self.inputs_dict, num_labels=5)
        self.parent.assertEqual(len(config.id2label), 5)
        self.parent.assertEqual(len(config.label2id), 5)

        config.num_labels = 3
        self.parent.assertEqual(len(config.id2label), 3)
        self.parent.assertEqual(len(config.label2id), 3)

    def check_config_can_be_init_without_params(self):
        if self.config_class.is_composition:
            return
        config = self.config_class()
        self.parent.assertIsNotNone(config)

    def check_config_arguments_init(self):
        kwargs = copy.deepcopy(config_common_kwargs)
        config = self.config_class(**kwargs)
        wrong_values = []
        for key, value in config_common_kwargs.items():
            if key == "torch_dtype":
                if not is_torch_available():
                    continue
                else:
                    import torch

                    if config.torch_dtype != torch.float16:
                        wrong_values.append(("torch_dtype", config.torch_dtype, torch.float16))
            elif getattr(config, key) != value:
                wrong_values.append((key, getattr(config, key), value))

        if len(wrong_values) > 0:
            errors = "\n".join([f"- {v[0]}: got {v[1]} instead of {v[2]}" for v in wrong_values])
            raise ValueError(f"The following keys were not properly set in the config:\n{errors}")

    def run_common_tests(self):
        self.create_and_test_config_common_properties()
        self.create_and_test_config_to_json_string()
        self.create_and_test_config_to_json_file()
        self.create_and_test_config_from_and_save_pretrained()
        self.create_and_test_config_with_num_labels()
        self.check_config_can_be_init_without_params()
        self.check_config_arguments_init()


@is_staging_test
class ConfigPushToHubTester(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls._token = login(username=USER, password=PASS)

    @classmethod
    def tearDownClass(cls):
        try:
            delete_repo(token=cls._token, name="test-config")
        except HTTPError:
            pass

        try:
            delete_repo(token=cls._token, name="test-config-org", organization="valid_org")
        except HTTPError:
            pass

        try:
            delete_repo(token=cls._token, name="test-dynamic-config")
        except HTTPError:
            pass

    def test_push_to_hub(self):
        config = BertConfig(
            vocab_size=99, hidden_size=32, num_hidden_layers=5, num_attention_heads=4, intermediate_size=37
        )
        with tempfile.TemporaryDirectory() as tmp_dir:
            config.save_pretrained(os.path.join(tmp_dir, "test-config"), push_to_hub=True, use_auth_token=self._token)

            new_config = BertConfig.from_pretrained(f"{USER}/test-config")
            for k, v in config.__dict__.items():
                if k != "transformers_version":
                    self.assertEqual(v, getattr(new_config, k))

    def test_push_to_hub_in_organization(self):
        config = BertConfig(
            vocab_size=99, hidden_size=32, num_hidden_layers=5, num_attention_heads=4, intermediate_size=37
        )

        with tempfile.TemporaryDirectory() as tmp_dir:
            config.save_pretrained(
                os.path.join(tmp_dir, "test-config-org"),
                push_to_hub=True,
                use_auth_token=self._token,
                organization="valid_org",
            )

            new_config = BertConfig.from_pretrained("valid_org/test-config-org")
            for k, v in config.__dict__.items():
                if k != "transformers_version":
                    self.assertEqual(v, getattr(new_config, k))

    def test_push_to_hub_dynamic_config(self):
        CustomConfig.register_for_auto_class()
        config = CustomConfig(attribute=42)

        with tempfile.TemporaryDirectory() as tmp_dir:
            repo = Repository(tmp_dir, clone_from=f"{USER}/test-dynamic-config", use_auth_token=self._token)
            config.save_pretrained(tmp_dir)

            # This has added the proper auto_map field to the config
            self.assertDictEqual(config.auto_map, {"AutoConfig": "custom_configuration.CustomConfig"})
            # The code has been copied from fixtures
            self.assertTrue(os.path.isfile(os.path.join(tmp_dir, "custom_configuration.py")))

            repo.push_to_hub()

        new_config = AutoConfig.from_pretrained(f"{USER}/test-dynamic-config", trust_remote_code=True)
        # Can't make an isinstance check because the new_config is from the FakeConfig class of a dynamic module
        self.assertEqual(new_config.__class__.__name__, "CustomConfig")
        self.assertEqual(new_config.attribute, 42)


class ConfigTestUtils(unittest.TestCase):
    def test_config_from_string(self):
        c = GPT2Config()

        # attempt to modify each of int/float/bool/str config records and verify they were updated
        n_embd = c.n_embd + 1  # int
        resid_pdrop = c.resid_pdrop + 1.0  # float
        scale_attn_weights = not c.scale_attn_weights  # bool
        summary_type = c.summary_type + "foo"  # str
        c.update_from_string(
            f"n_embd={n_embd},resid_pdrop={resid_pdrop},scale_attn_weights={scale_attn_weights},summary_type={summary_type}"
        )
        self.assertEqual(n_embd, c.n_embd, "mismatch for key: n_embd")
        self.assertEqual(resid_pdrop, c.resid_pdrop, "mismatch for key: resid_pdrop")
        self.assertEqual(scale_attn_weights, c.scale_attn_weights, "mismatch for key: scale_attn_weights")
        self.assertEqual(summary_type, c.summary_type, "mismatch for key: summary_type")

    def test_config_common_kwargs_is_complete(self):
        base_config = PretrainedConfig()
        missing_keys = [key for key in base_config.__dict__ if key not in config_common_kwargs]
        # If this part of the test fails, you have arguments to addin config_common_kwargs above.
        self.assertListEqual(missing_keys, ["is_encoder_decoder", "_name_or_path", "transformers_version"])
        keys_with_defaults = [key for key, value in config_common_kwargs.items() if value == getattr(base_config, key)]
        if len(keys_with_defaults) > 0:
            raise ValueError(
                "The following keys are set with the default values in `test_configuration_common.config_common_kwargs` "
                f"pick another value for them: {', '.join(keys_with_defaults)}."
            )


class ConfigurationVersioningTest(unittest.TestCase):
    def test_local_versioning(self):
        configuration = AutoConfig.from_pretrained("bert-base-cased")
        configuration.configuration_files = ["config.4.0.0.json"]

        with tempfile.TemporaryDirectory() as tmp_dir:
            configuration.save_pretrained(tmp_dir)
            configuration.hidden_size = 2
            json.dump(configuration.to_dict(), open(os.path.join(tmp_dir, "config.4.0.0.json"), "w"))

            # This should pick the new configuration file as the version of Transformers is > 4.0.0
            new_configuration = AutoConfig.from_pretrained(tmp_dir)
            self.assertEqual(new_configuration.hidden_size, 2)

            # Will need to be adjusted if we reach v42 and this test is still here.
            # Should pick the old configuration file as the version of Transformers is < 4.42.0
            configuration.configuration_files = ["config.42.0.0.json"]
            configuration.hidden_size = 768
            configuration.save_pretrained(tmp_dir)
            shutil.move(os.path.join(tmp_dir, "config.4.0.0.json"), os.path.join(tmp_dir, "config.42.0.0.json"))
            new_configuration = AutoConfig.from_pretrained(tmp_dir)
            self.assertEqual(new_configuration.hidden_size, 768)


~~~

**Solver note**

~~~
The sub-configs read CLIP's top-level config.json, so the nested values are lost and patch32 defaults apply; CLIPTextModel has the same problem. Writing the tests first.


~~~

#### 6. edit

~~~
{
 "path": "tests/clip/test_modeling_clip.py",
 "old": "    # overwrite from common since CLIPModel/TFCLIPModel return CLIPOutput/TFCLIPOutput\n    @is_pt_tf_cross_test",
 "new": "    def test_load_vision_text_config(self):\n        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()\n\n        # Save CLIPConfig and check if we can load CLIPVisionConfig from it\n        with tempfile.TemporaryDirectory() as tmp_dir_name:\n            config.save_pretrained(tmp_dir_name)\n            vision_config = CLIPVisionConfig.from_pretrained(tmp_dir_name)\n            self.assertDictEqual(config.vision_config.to_dict(), vision_config.to_dict())\n\n        # Save CLIPConfig and check if we can load CLIPTextConfig from it\n        with tempfile.TemporaryDirectory() as tmp_dir_name:\n            config.save_pretrained(tmp_dir_name)\n            text_config = CLIPTextConfig.from_pretrained(tmp_dir_name)\n            self.assertDictEqual(config.text_config.to_dict(), text_config.to_dict())\n\n    def test_load_vision_text_config_kwargs(self):\n        config = self.model_tester.get_config()\n\n        with tempfile.TemporaryDirectory() as tmp_dir_name:\n            config.save_pretrained(tmp_dir_name)\n            for config_class in (CLIPVisionConfig, CLIPTextConfig):\n                loaded, unused = config_class.from_pretrained(\n                    tmp_dir_name, attention_dropout=0.5, foo=False, return_unused_kwargs=True\n                )\n                self.assertEqual(loaded.attention_dropout, 0.5)\n                self.assertEqual(unused, {\"foo\": False})\n\n    def test_load_vision_text_config_default_and_partial(self):\n        # CLIPConfig accepts missing sub-configs and uses the defaults for them, the sub-config classes do the same\n        for config_dict in (\n            CLIPConfig().to_dict(),\n            {\"model_type\": \"clip\"},\n            {\"model_type\": \"clip\", \"vision_config_dict\": {\"patch_size\": 16}, \"text_config_dict\": {\"hidden_size\": 768}},\n        ):\n            expected = CLIPConfig(**config_dict)\n            with tempfile.TemporaryDirectory() as tmp_dir_name:\n                with open(os.path.join(tmp_dir_name, \"config.json\"), \"w\") as f:\n                    json.dump(config_dict, f)\n                vision_config = CLIPVisionConfig.from_pretrained(tmp_dir_name)\n                text_config = CLIPTextConfig.from_pretrained(tmp_dir_name)\n            self.assertDictEqual(expected.vision_config.to_dict(), vision_config.to_dict())\n            self.assertDictEqual(expected.text_config.to_dict(), text_config.to_dict())\n\n    def test_load_vision_text_model(self):\n        config = self.model_tester.get_config()\n        model = CLIPModel(config).eval()\n\n        with tempfile.TemporaryDirectory() as tmp_dir_name:\n            model.save_pretrained(tmp_dir_name)\n            vision_model = CLIPVisionModel.from_pretrained(tmp_dir_name)\n            text_model = CLIPTextModel.from_pretrained(tmp_dir_name)\n\n        state_dict = model.state_dict()\n        for sub_model in (vision_model, text_model):\n            for name, param in sub_model.state_dict().items():\n                self.assertTrue(torch.equal(param, state_dict[name]), name)\n\n    # overwrite from common since CLIPModel/TFCLIPModel return CLIPOutput/TFCLIPOutput\n    @is_pt_tf_cross_test"
}
~~~

#### 7. edit

~~~
{
 "path": "tests/clip/test_modeling_clip.py",
 "old": "import inspect\nimport os",
 "new": "import inspect\nimport json\nimport os"
}
~~~

**Result 6**

~~~
Edited tests/clip/test_modeling_clip.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
Edited tests/clip/test_modeling_clip.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
python -m pytest tests/clip/test_modeling_clip.py -q -k load_vision_text 2>&1 | tail -30; sed -n 585,600p tests/clip/test_modeling_clip.py; sed -n 15,40p src/transformers/models/vision_text_dual_encoder/configuration_vision_text_dual_encoder.py; sed -n 15,35p src/transformers/configuration_utils.py; python -c "import tensorflow" 2>&1 | tail -1;  python -c "import flax" 2>&1 | tail -1
~~~

**Result 8**

~~~
exit code 0, 12.8s
=============================== warnings summary ===============================
src/transformers/dynamic_module_utils.py:75
  /testbed/src/transformers/dynamic_module_utils.py:75: DeprecationWarning: invalid escape sequence '\s'
    relative_imports = re.findall("^\s*import\s+\.(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:77
  /testbed/src/transformers/dynamic_module_utils.py:77: DeprecationWarning: invalid escape sequence '\s'
    relative_imports += re.findall("^\s*from\s+\.(\S+)\s+import", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:119
  /testbed/src/transformers/dynamic_module_utils.py:119: DeprecationWarning: invalid escape sequence '\s'
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:121
  /testbed/src/transformers/dynamic_module_utils.py:121: DeprecationWarning: invalid escape sequence '\s'
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

tests/clip/test_modeling_clip.py::CLIPModelTest::test_load_vision_text_model
  /testbed/src/transformers/modeling_utils.py:1440: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    state_dict = torch.load(resolved_archive_file, map_location="cpu")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/clip/test_modeling_clip.py::CLIPModelTest::test_load_vision_text_config
FAILED tests/clip/test_modeling_clip.py::CLIPModelTest::test_load_vision_text_config_default_and_partial
FAILED tests/clip/test_modeling_clip.py::CLIPModelTest::test_load_vision_text_model
3 failed, 1 passed, 136 deselected, 6 warnings in 4.82s
            for layer_name, p1 in model_state_dict.items():
                p2 = loaded_model_state_dict[layer_name]
                if p1.data.ne(p2.data).sum() > 0:
                    models_equal = False

            self.assertTrue(models_equal)

    def test_load_vision_text_config(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        # Save CLIPConfig and check if we can load CLIPVisionConfig from it
        with tempfile.TemporaryDirectory() as tmp_dir_name:
            config.save_pretrained(tmp_dir_name)
            vision_config = CLIPVisionConfig.from_pretrained(tmp_dir_name)
            self.assertDictEqual(config.vision_config.to_dict(), vision_config.to_dict())

""" VisionTextDualEncoder model configuration"""

import copy

from ...configuration_utils import PretrainedConfig
from ...utils import logging
from ..auto.configuration_auto import AutoConfig
from ..clip.configuration_clip import CLIPVisionConfig


logger = logging.get_logger(__name__)


class VisionTextDualEncoderConfig(PretrainedConfig):
    r"""
    [`VisionTextDualEncoderConfig`] is the configuration class to store the configuration of a
    [`VisionTextDualEncoderModel`]. It is used to instantiate [`VisionTextDualEncoderModel`] model according to the
    specified arguments, defining the text model and vision model configs.

    Configuration objects inherit from [`PretrainedConfig`] and can be used to control the model outputs. Read the
    documentation from [`PretrainedConfig`] for more information.

    Args:
        text_config_dict (`dict`):
            Dictionary of configuration options that defines text model config.
        vision_config_dict (`dict`):
# limitations under the License.
""" Configuration base class and utilities."""


import copy
import json
import os
import re
import warnings
from typing import Any, Dict, List, Optional, Tuple, Union

from packaging import version

from requests import HTTPError

from . import __version__
from .dynamic_module_utils import custom_object_save
from .file_utils import (
    CONFIG_NAME,
    EntryNotFoundError,
    PushToHubMixin,
ModuleNotFoundError: No module named 'tensorflow'
ModuleNotFoundError: No module named 'flax'

~~~

**Assistant**

~~~
The three tests fail for the issue's reason. Next I'll unwrap the nested config in one place, using a hook that `from_pretrained` already calls.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/models/clip/configuration_clip.py",
 "old": "import copy\n\nfrom ...configuration_utils import PretrainedConfig\nfrom ...utils import logging",
 "new": "import copy\nimport os\nfrom typing import Any, Dict, Tuple, Union\n\nfrom ...configuration_utils import PretrainedConfig\nfrom ...utils import logging"
}
~~~

**Result 9**

~~~
Edited src/transformers/models/clip/configuration_clip.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/models/clip/configuration_clip.py",
 "old": "class CLIPTextConfig(PretrainedConfig):\n",
 "new": "def _get_sub_config_dict(config_dict: Dict[str, Any], name: str) -> Dict[str, Any]:\n    \"\"\"\n    Returns the sub-config `name` (`\"text_config\"` or `\"vision_config\"`) if `config_dict` is the dictionary of a full\n    [`CLIPConfig`], and `config_dict` itself otherwise.\n    \"\"\"\n    if config_dict.get(\"model_type\") != \"clip\":\n        return config_dict\n    # `name` holds the complete sub-config, `{name}_dict` only the options `CLIPConfig` was created with. As in\n    # `CLIPConfig`, the default values are used if there is neither.\n    return config_dict.get(name) or config_dict.get(f\"{name}_dict\") or {}\n\n\nclass CLIPTextConfig(PretrainedConfig):\n"
}
~~~

**Result 10**

~~~
Edited src/transformers/models/clip/configuration_clip.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/models/clip/configuration_clip.py",
 "old": "        self.initializer_factor = initializer_factor\n        self.attention_dropout = attention_dropout\n\n\nclass CLIPVisionConfig(PretrainedConfig):",
 "new": "        self.initializer_factor = initializer_factor\n        self.attention_dropout = attention_dropout\n\n    @classmethod\n    def get_config_dict(\n        cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs\n    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:\n        config_dict, kwargs = super().get_config_dict(pretrained_model_name_or_path, **kwargs)\n        # get the text config dict if we are loading from a CLIPConfig\n        return _get_sub_config_dict(config_dict, \"text_config\"), kwargs\n\n\nclass CLIPVisionConfig(PretrainedConfig):"
}
~~~

**Result 11**

~~~
Edited src/transformers/models/clip/configuration_clip.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/models/clip/configuration_clip.py",
 "old": "        self.layer_norm_eps = layer_norm_eps\n        self.hidden_act = hidden_act\n\n\nclass CLIPConfig(",
 "new": "        self.layer_norm_eps = layer_norm_eps\n        self.hidden_act = hidden_act\n\n    @classmethod\n    def get_config_dict(\n        cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs\n    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:\n        config_dict, kwargs = super().get_config_dict(pretrained_model_name_or_path, **kwargs)\n        # get the vision config dict if we are loading from a CLIPConfig\n        return _get_sub_config_dict(config_dict, \"vision_config\"), kwargs\n\n\nclass CLIPConfig("
}
~~~

**Result 12**

~~~
Edited src/transformers/models/clip/configuration_clip.py (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "python -m pytest tests/clip tests/vision_text_dual_encoder -q 2>&1 | tail -30; git stash list; git status --short; python -m black --version && python -m black --check src/transformers/models/clip tests/clip; python -m flake8 src/transformers/models/clip",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 1, 15.8s
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'FlaxViTModelTester' object has no attribute '_testMethodName'
=============================== warnings summary ===============================
src/transformers/dynamic_module_utils.py:75
  /testbed/src/transformers/dynamic_module_utils.py:75: DeprecationWarning: invalid escape sequence '\s'
    relative_imports = re.findall("^\s*import\s+\.(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:77
  /testbed/src/transformers/dynamic_module_utils.py:77: DeprecationWarning: invalid escape sequence '\s'
    relative_imports += re.findall("^\s*from\s+\.(\S+)\s+import", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:119
  /testbed/src/transformers/dynamic_module_utils.py:119: DeprecationWarning: invalid escape sequence '\s'
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/dynamic_module_utils.py:121
  /testbed/src/transformers/dynamic_module_utils.py:121: DeprecationWarning: invalid escape sequence '\s'
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/clip/test_feature_extraction_clip.py::CLIPFeatureExtractionTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
!!!!!!!!!!!!!!!!!!! Interrupted: 3 errors during collection !!!!!!!!!!!!!!!!!!!!
5 warnings, 3 errors in 6.03s
 M src/transformers/models/clip/configuration_clip.py
 M tests/clip/test_modeling_clip.py
python -m black, 22.12.0 (compiled: yes)
Python (CPython) 3.10.18
All done! ✨ 🍰 ✨
17 files would be left unchanged.
/usr/local/bin/python: No module named flake8

~~~

**Assistant**

~~~
Those are collection errors from tester classes that pytest/Flax can't collect here, not from this change. I'll run the collectable files and list the errors separately.
~~~

#### 14. bash

~~~
{
 "command": "python -m pytest tests/clip tests/vision_text_dual_encoder -q --continue-on-collection-errors 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\"; git diff src",
 "timeout_s": 1500
}
~~~

**Result 14**

~~~
exit code 0, 66.8s
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
                Will be passed along to the Tokenizer `__init__` method.
                Will be passed to the Tokenizer `__init__` method. Can be used to set special tokens like `bos_token`,
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_add_tokens
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_alignement_methods
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_batch_encode_dynamic_overflowing
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_build_inputs_with_special_tokens
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_compare_add_special_tokens
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_compare_prepare_for_model
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_compare_pretokenized_inputs
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_create_token_type_ids
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_embeded_special_tokens
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_fast_only_inputs
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_is_fast
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_log_warning
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_max_length_equal
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_num_special_tokens_to_add_equal
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_offsets_mapping
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_offsets_mapping_with_different_add_prefix_space_argument
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_padding
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_padding_different_model_input_name
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_padding_side_in_kwargs
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_save_pretrained
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_save_slow_from_fast_and_reload_fast
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_saving_tokenizer_trainer
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_special_tokens_initialization
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_special_tokens_map_equal
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_tokenizer_mismatch_warning
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_training_new_tokenizer
FAILED tests/clip/test_tokenization_clip.py::CLIPTokenizationTest::test_truncation_side_in_kwargs
ERROR tests/clip/test_feature_extraction_clip.py::CLIPFeatureExtractionTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxBertModelTester
ERROR tests/vision_text_dual_encoder/test_modeling_flax_vision_text_dual_encoder.py::FlaxViTModelTester
27 failed, 193 passed, 221 skipped, 14 warnings, 3 errors in 54.93s
diff --git a/src/transformers/models/clip/configuration_clip.py b/src/transformers/models/clip/configuration_clip.py
index 3be63adfb..e5581e264 100644
--- a/src/transformers/models/clip/configuration_clip.py
+++ b/src/transformers/models/clip/configuration_clip.py
@@ -15,6 +15,8 @@
 """ CLIP model configuration"""

 import copy
+import os
+from typing import Any, Dict, Tuple, Union

 from ...configuration_utils import PretrainedConfig
 from ...utils import logging
@@ -28,6 +30,18 @@ CLIP_PRETRAINED_CONFIG_ARCHIVE_MAP = {
 }


+def _get_sub_config_dict(config_dict: Dict[str, Any], name: str) -> Dict[str, Any]:
+    """
+    Returns the sub-config `name` (`"text_config"` or `"vision_config"`) if `config_dict` is the dictionary of a full
+    [`CLIPConfig`], and `config_dict` itself otherwise.
+    """
+    if config_dict.get("model_type") != "clip":
+        return config_dict
+    # `name` holds the complete sub-config, `{name}_dict` only the options `CLIPConfig` was created with. As in
+    # `CLIPConfig`, the default values are used if there is neither.
+    return config_dict.get(name) or config_dict.get(f"{name}_dict") or {}
+
+
 class CLIPTextConfig(PretrainedConfig):
     r"""
     This is the configuration class to store the configuration of a [`CLIPModel`]. It is used to instantiate an CLIP
@@ -118,6 +132,14 @@ class CLIPTextConfig(PretrainedConfig):
         self.initializer_factor = initializer_factor
         self.attention_dropout = attention_dropout

+    @classmethod
+    def get_config_dict(
+        cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs
+    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:
+        config_dict, kwargs = super().get_config_dict(pretrained_model_name_or_path, **kwargs)
+        # get the text config dict if we are loading from a CLIPConfig
+        return _get_sub_config_dict(config_dict, "text_config"), kwargs
+

 class CLIPVisionConfig(PretrainedConfig):
     r"""
@@ -205,6 +227,14 @@ class CLIPVisionConfig(PretrainedConfig):
         self.layer_norm_eps = layer_norm_eps
         self.hidden_act = hidden_act

+    @classmethod
+    def get_config_dict(
+        cls, pretrained_model_name_or_path: Union[str, os.PathLike], **kwargs
+    ) -> Tuple[Dict[str, Any], Dict[str, Any]]:
+        config_dict, kwargs = super().get_config_dict(pretrained_model_name_or_path, **kwargs)
+        # get the vision config dict if we are loading from a CLIPConfig
+        return _get_sub_config_dict(config_dict, "vision_config"), kwargs
+

 class CLIPConfig(PretrainedConfig):
     r"""

~~~

#### 15. bash

~~~
python -m pytest tests/clip/test_tokenization_clip.py -q 2>&1 | grep -E "^E  +[A-Za-z.]+(Error|Exception)" | cut -c1-170 | sort | uniq -c
python - <<'E' 2>&1 | grep -v Warn | tail -5
import tempfile
from transformers import *
c=CLIPConfig(vision_config_dict=dict(patch_size=16,num_hidden_layers=1),text_config_dict=dict(num_hidden_layers=1))
with tempfile.TemporaryDirectory() as d:
    CLIPModel(c).save_pretrained(d)
    m=CLIPVisionModel.from_pretrained(d)
    print(m.vision_model.embeddings.patch_embedding.weight.shape, m.vision_model.embeddings.position_ids.shape)
E
~~~

**Result 15**

~~~
exit code 0, 43.7s
      1 E                       IndexError: list index out of range
     25 E           OSError: Can't load tokenizer for 'openai/clip-vit-base-patch32'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have
      1 E           OSError: Can't load tokenizer for 'robot-test/old-clip-tokenizer'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't hav
      1 E       AssertionError: Sequences differ: [Adde[93 chars]cial=True), AddedToken("<|endoftext|>", rstrip[183 chars]t|>'] != [Adde[93 chars]cial=False), AddedToken("<|endof
    module = self._get_module(self._class_to_module[name])
  File "/testbed/src/transformers/file_utils.py", line 2805, in _get_module
    raise RuntimeError(
RuntimeError: Failed to import transformers.models.fnet.tokenization_fnet because of the following error (look up to see its traceback):
No module named 'sentencepiece'

~~~

#### 16. bash

~~~
{
 "command": "python - <<'E' 2>&1 | tail -3\nimport tempfile\nfrom transformers import CLIPConfig, CLIPModel, CLIPVisionModel\nc=CLIPConfig(vision_config_dict=dict(patch_size=16,num_hidden_layers=1),text_config_dict=dict(num_hidden_layers=1))\nwith tempfile.TemporaryDirectory() as d:\n    CLIPModel(c).save_pretrained(d)\n    m=CLIPVisionModel.from_pretrained(d)\n    print(m.vision_model.embeddings.patch_embedding.weight.shape, m.vision_model.embeddings.position_ids.shape)\nE\nD=$(mktemp -d); git archive HEAD src tests setup.cfg setup.py | tar x -C $D; cd $D\nPYTHONPATH=$D/src python -c \"import transformers; print(transformers.__file__)\"\nPYTHONPATH=$D/src python -m pytest tests/clip/test_tokenization_clip.py -q 2>&1 | tail -1; rm -rf $D",
 "timeout_s": 300
}
~~~

**Result 16**

~~~
exit code 0, 25.6s
- This IS expected if you are initializing CLIPVisionModel from the checkpoint of a model trained on another task or with another architecture (e.g. initializing a BertForSequenceClassification model from a BertForPreTraining model).
- This IS NOT expected if you are initializing CLIPVisionModel from the checkpoint of a model that you expect to be exactly identical (initializing a BertForSequenceClassification model from a BertForSequenceClassification model).
torch.Size([768, 3, 16, 16]) torch.Size([1, 197])
/tmp/tmp.6CU7VRJIxd/src/transformers/__init__.py
4 warnings, 1 error in 9.17s

~~~

#### 17. bash

~~~
{
 "command": "D=$(mktemp -d); git archive HEAD | tar x -C $D; cd $D\nPYTHONPATH=$D/src python -m pytest tests/clip/test_tokenization_clip.py -q 2>&1 | grep -E \"^E  |passed|error\" | cut -c1-160 | sort | uniq -c | tail -8; rm -rf $D",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
exit code 0, 30.0s
      1 E                       IndexError: list index out of range
     25 E           OSError: Can't load tokenizer for 'openai/clip-vit-base-patch32'. If you were trying to load it from 'https://huggingface.co/models', make sure you
      1 E           OSError: Can't load tokenizer for 'robot-test/old-clip-tokenizer'. If you were trying to load it from 'https://huggingface.co/models', make sure you
      1 E       Added[40 chars]strip=False, single_word=False, normalized=True, special=False)
      1 E       Added[40 chars]strip=False, single_word=False, normalized=True, special=True)
      1 E       AssertionError: Sequences differ: [Adde[93 chars]cial=True), AddedToken("<|endoftext|>", rstrip[183 chars]t|>'] != [Adde[93 chars]cial=False), AddedToke
      1 E       Diff is 1310 characters long. Set self.maxDiff to None to see it.
      1 E       First differing element 0:

~~~

**Assistant**

~~~
`CLIPVisionModel.from_pretrained("openai/clip-vit-base-patch16")` should now build the patch16 architecture instead of failing with a size mismatch. There is no network here, so I couldn't load the real checkpoint. Instead I saved a small `CLIPModel` with `patch_size=16` and loaded it as `CLIPVisionModel`. It got the shapes the issue's checkpoint has: `[768, 3, 16, 16]` for the patch embedding and `[1, 197]` for the position ids.

**Cause:** CLIP checkpoints store one combined config, with the text and vision settings nested inside it. `CLIPVisionConfig` read only the top level, found nothing it recognised, and fell back to its defaults, which are patch32. `CLIPTextConfig` had the same bug.

**Fix** (in `src/transformers/models/clip/configuration_clip.py`): when either class loads a full CLIP config, it now picks out its own nested part. If that part is missing, it uses the options the config was created with, and then the defaults, as `CLIPConfig` does. Configs saved on their own load as before. The TF and Flax CLIP models should benefit too since they share these config classes, but neither library is installed here, so I haven't tested them.

**Tests:** I added four tests to `tests/clip/test_modeling_clip.py`:
- loading both sub-configs from a saved CLIP config
- overriding settings through keyword arguments
- missing or partial sub-configs
- loading the vision and text models from a saved `CLIPModel`

Three of them failed before the fix, and all four pass now. The keyword-argument one already passed and guards existing behaviour.

In the CLIP and vision-text dual encoder tests, 193 passed and 27 failed:
- **Failures:** all 27 are in `test_tokenization_clip.py`. Most are tokenizer downloads that need the network, and the same errors appear on the original code.
- **Collection errors:** pytest also couldn't collect three helper classes, in the CLIP feature extraction and Flax dual encoder test files. This change doesn't touch those files, but I didn't check them against the original code.
~~~

Session completed.
