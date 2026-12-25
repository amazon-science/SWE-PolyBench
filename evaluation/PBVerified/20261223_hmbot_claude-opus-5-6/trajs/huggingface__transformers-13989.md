# huggingface__transformers-13989

Local evaluation result: resolved.

Submitted patch SHA-256: `dbc9aac6ea1001ff6503540e290319b527fe514b81ccd869df6bf9d6a4e58762`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/models/auto/configuration_auto.py | sed -n '15,40p;240,620p'; python -c 'import transformers,torch; print(transformers.__file__, torch.__version__)'; python -c 'import tensorflow, flax'
~~~

#### 2. bash

~~~
cd /testbed; cat src/transformers/models/auto/auto_factory.py; ls tests | grep auto; cat docs/source/model_doc/auto.rst | head -80
~~~

#### 3. bash

~~~
cd /testbed; cat src/transformers/models/auto/tokenization_auto.py | sed -n '15,60p;220,700p'; cat src/transformers/models/auto/feature_extraction_auto.py src/transformers/models/auto/processing_auto.py; ls src/transformers/models/auto
~~~

#### 4. bash

~~~
cd /testbed; cat tests/test_modeling_auto.py tests/test_tokenization_auto.py tests/test_configuration_auto.py tests/test_feature_extraction_auto.py; grep -rn "_MAPPING\b\|_LazyAutoMapping\|_LazyConfigMapping\|_reverse_config_mapping\|_config_mapping\|_model_mapping" src tests utils --include=*.py | grep -v "models/auto/modeling\|OrderedDict" | head -150
~~~

**Result 1**

~~~
exit code 1, 21.9s
408b2d2bd Add TrOCR + VisionEncoderDecoderModel (#13874)
61f642626 [parallel doc] dealing with layers larger than one gpu (#13980)
8b240a066 Add TFEncoderDecoderModel + Add cross-attention to some TF models (#13222)
 M tests/test_tokenization_auto.py
""" Auto Config class. """
import importlib
import re
import warnings
from collections import OrderedDict
from typing import List, Union

from ...configuration_utils import PretrainedConfig
from ...file_utils import CONFIG_NAME


CONFIG_MAPPING_NAMES = OrderedDict(
    [
        # Add configs here
        ("vision-encoder-decoder", "VisionEncoderDecoderConfig"),
        ("trocr", "TrOCRConfig"),
        ("fnet", "FNetConfig"),
        ("gptj", "GPTJConfig"),
        ("layoutlmv2", "LayoutLMv2Config"),
        ("beit", "BeitConfig"),
        ("rembert", "RemBertConfig"),
        ("visual_bert", "VisualBertConfig"),
        ("canine", "CanineConfig"),
        ("roformer", "RoFormerConfig"),
        ("clip", "CLIPConfig"),
        ("bigbird_pegasus", "BigBirdPegasusConfig"),
        ("barthez", "BARThez"),
        ("phobert", "PhoBERT"),
        ("cpm", "CPM"),
        ("bertweet", "Bertweet"),
        ("bert-japanese", "BertJapanese"),
        ("byt5", "ByT5"),
        ("mbart50", "mBART-50"),
        ("splinter", "Splinter"),
    ]
)

SPECIAL_MODEL_TYPE_TO_MODULE_NAME = OrderedDict([("openai-gpt", "openai")])


def model_type_to_module_name(key):
    """Converts a config key to the corresponding module."""
    # Special treatment
    if key in SPECIAL_MODEL_TYPE_TO_MODULE_NAME:
        return SPECIAL_MODEL_TYPE_TO_MODULE_NAME[key]

    return key.replace("-", "_")


def config_class_to_model_type(config):
    """Converts a config class name to the corresponding model type"""
    for key, cls in CONFIG_MAPPING_NAMES.items():
        if cls == config:
            return key
    return None


class _LazyConfigMapping(OrderedDict):
    """
    A dictionary that lazily load its values when they are requested.
    """

    def __init__(self, mapping):
        self._mapping = mapping
        self._modules = {}

    def __getitem__(self, key):
        if key not in self._mapping:
            raise KeyError(key)
        value = self._mapping[key]
        module_name = model_type_to_module_name(key)
        if module_name not in self._modules:
            self._modules[module_name] = importlib.import_module(f".{module_name}", "transformers.models")
        return getattr(self._modules[module_name], value)

    def keys(self):
        return self._mapping.keys()

    def values(self):
        return [self[k] for k in self._mapping.keys()]

    def items(self):
        return [(k, self[k]) for k in self._mapping.keys()]

    def __iter__(self):
        return iter(self._mapping.keys())

    def __contains__(self, item):
        return item in self._mapping


CONFIG_MAPPING = _LazyConfigMapping(CONFIG_MAPPING_NAMES)


class _LazyLoadAllMappings(OrderedDict):
    """
    A mapping that will load all pairs of key values at the first access (either by indexing, requestions keys, values,
    etc.)

    Args:
        mapping: The mapping to load.
    """

    def __init__(self, mapping):
        self._mapping = mapping
        self._initialized = False
        self._data = {}

    def _initialize(self):
        if self._initialized:
            return
        warnings.warn(
            "ALL_PRETRAINED_CONFIG_ARCHIVE_MAP is deprecated and will be removed in v5 of Transformers. "
            "It does not contain all available model checkpoints, far from it. Checkout hf.co/models for that.",
            FutureWarning,
        )

        for model_type, map_name in self._mapping.items():
            module_name = model_type_to_module_name(model_type)
            module = importlib.import_module(f".{module_name}", "transformers.models")
            mapping = getattr(module, map_name)
            self._data.update(mapping)

        self._initialized = True

    def __getitem__(self, key):
        self._initialize()
        return self._data[key]

    def keys(self):
        self._initialize()
        return self._data.keys()

    def values(self):
        self._initialize()
        return self._data.values()

    def items(self):
        self._initialize()
        return self._data.keys()

    def __iter__(self):
        self._initialize()
        return iter(self._data)

    def __contains__(self, item):
        self._initialize()
        return item in self._data


ALL_PRETRAINED_CONFIG_ARCHIVE_MAP = _LazyLoadAllMappings(CONFIG_ARCHIVE_MAP_MAPPING_NAMES)


def _get_class_name(model_class: Union[str, List[str]]):
    if isinstance(model_class, (list, tuple)):
        return " or ".join([f":class:`~transformers.{c}`" for c in model_class if c is not None])
    return f":class:`~transformers.{model_class}`"


def _list_model_options(indent, config_to_class=None, use_model_types=True):
    if config_to_class is None and not use_model_types:
        raise ValueError("Using `use_model_types=False` requires a `config_to_class` dictionary.")
    if use_model_types:
        if config_to_class is None:
            model_type_to_name = {
                model_type: f":class:`~transformers.{config}`" for model_type, config in CONFIG_MAPPING_NAMES.items()
            }
        else:
            model_type_to_name = {
                model_type: _get_class_name(model_class)
                for model_type, model_class in config_to_class.items()
                if model_type in MODEL_NAMES_MAPPING
            }
        lines = [
            f"{indent}- **{model_type}** -- {model_type_to_name[model_type]} ({MODEL_NAMES_MAPPING[model_type]} model)"
            for model_type in sorted(model_type_to_name.keys())
        ]
    else:
        config_to_name = {
            CONFIG_MAPPING_NAMES[config]: _get_class_name(clas)
            for config, clas in config_to_class.items()
            if config in CONFIG_MAPPING_NAMES
        }
        config_to_model_name = {
            config: MODEL_NAMES_MAPPING[model_type] for model_type, config in CONFIG_MAPPING_NAMES.items()
        }
        lines = [
            f"{indent}- :class:`~transformers.{config_name}` configuration class: {config_to_name[config_name]} ({config_to_model_name[config_name]} model)"
            for config_name in sorted(config_to_name.keys())
        ]
    return "\n".join(lines)


def replace_list_option_in_docstrings(config_to_class=None, use_model_types=True):
    def docstring_decorator(fn):
        docstrings = fn.__doc__
        lines = docstrings.split("\n")
        i = 0
        while i < len(lines) and re.search(r"^(\s*)List options\s*$", lines[i]) is None:
            i += 1
        if i < len(lines):
            indent = re.search(r"^(\s*)List options\s*$", lines[i]).groups()[0]
            if use_model_types:
                indent = f"{indent}    "
            lines[i] = _list_model_options(indent, config_to_class=config_to_class, use_model_types=use_model_types)
            docstrings = "\n".join(lines)
        else:
            raise ValueError(
                f"The function {fn} should have an empty 'List options' in its docstring as placeholder, current docstring is:\n{docstrings}"
            )
        fn.__doc__ = docstrings
        return fn

    return docstring_decorator


class AutoConfig:
    r"""
    This is a generic configuration class that will be instantiated as one of the configuration classes of the library
    when created with the :meth:`~transformers.AutoConfig.from_pretrained` class method.

    This class cannot be instantiated directly using ``__init__()`` (throws an error).
    """

    def __init__(self):
        raise EnvironmentError(
            "AutoConfig is designed to be instantiated "
            "using the `AutoConfig.from_pretrained(pretrained_model_name_or_path)` method."
        )

    @classmethod
    def for_model(cls, model_type: str, *args, **kwargs):
        if model_type in CONFIG_MAPPING:
            config_class = CONFIG_MAPPING[model_type]
            return config_class(*args, **kwargs)
        raise ValueError(
            f"Unrecognized model identifier: {model_type}. Should contain one of {', '.join(CONFIG_MAPPING.keys())}"
        )

    @classmethod
    @replace_list_option_in_docstrings()
    def from_pretrained(cls, pretrained_model_name_or_path, **kwargs):
        r"""
        Instantiate one of the configuration classes of the library from a pretrained model configuration.

        The configuration class to instantiate is selected based on the :obj:`model_type` property of the config object
        that is loaded, or when it's missing, by falling back to using pattern matching on
        :obj:`pretrained_model_name_or_path`:

        List options

        Args:
            pretrained_model_name_or_path (:obj:`str` or :obj:`os.PathLike`):
                Can be either:

                    - A string, the `model id` of a pretrained model configuration hosted inside a model repo on
                      huggingface.co. Valid model ids can be located at the root-level, like ``bert-base-uncased``, or
                      namespaced under a user or organization name, like ``dbmdz/bert-base-german-cased``.
                    - A path to a `directory` containing a configuration file saved using the
                      :meth:`~transformers.PretrainedConfig.save_pretrained` method, or the
                      :meth:`~transformers.PreTrainedModel.save_pretrained` method, e.g., ``./my_model_directory/``.
                    - A path or url to a saved configuration JSON `file`, e.g.,
                      ``./my_model_directory/configuration.json``.
            cache_dir (:obj:`str` or :obj:`os.PathLike`, `optional`):
                Path to a directory in which a downloaded pretrained model configuration should be cached if the
                standard cache should not be used.
            force_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to force the (re-)download the model weights and configuration files and override the
                cached versions if they exist.
            resume_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to delete incompletely received files. Will attempt to resume the download if such a
                file exists.
            proxies (:obj:`Dict[str, str]`, `optional`):
                A dictionary of proxy servers to use by protocol or endpoint, e.g., :obj:`{'http': 'foo.bar:3128',
                'http://hostname': 'foo.bar:4012'}`. The proxies are used on each request.
            revision(:obj:`str`, `optional`, defaults to :obj:`"main"`):
                The specific model version to use. It can be a branch name, a tag name, or a commit id, since we use a
                git-based system for storing models and other artifacts on huggingface.co, so ``revision`` can be any
                identifier allowed by git.
            return_unused_kwargs (:obj:`bool`, `optional`, defaults to :obj:`False`):
                If :obj:`False`, then this function returns just the final configuration object.

                If :obj:`True`, then this functions returns a :obj:`Tuple(config, unused_kwargs)` where `unused_kwargs`
                is a dictionary consisting of the key/value pairs whose keys are not configuration attributes: i.e.,
                the part of ``kwargs`` which has not been used to update ``config`` and is otherwise ignored.
            kwargs(additional keyword arguments, `optional`):
                The values in kwargs of any keys which are configuration attributes will be used to override the loaded
                values. Behavior concerning key/value pairs whose keys are *not* configuration attributes is controlled
                by the ``return_unused_kwargs`` keyword parameter.

        Examples::

            >>> from transformers import AutoConfig

            >>> # Download configuration from huggingface.co and cache.
            >>> config = AutoConfig.from_pretrained('bert-base-uncased')

            >>> # Download configuration from huggingface.co (user-uploaded) and cache.
            >>> config = AutoConfig.from_pretrained('dbmdz/bert-base-german-cased')

            >>> # If configuration file is in a directory (e.g., was saved using `save_pretrained('./test/saved_model/')`).
            >>> config = AutoConfig.from_pretrained('./test/bert_saved_model/')

            >>> # Load a specific configuration file.
            >>> config = AutoConfig.from_pretrained('./test/bert_saved_model/my_configuration.json')

            >>> # Change some config attributes when loading a pretrained config.
            >>> config = AutoConfig.from_pretrained('bert-base-uncased', output_attentions=True, foo=False)
            >>> config.output_attentions
            True
            >>> config, unused_kwargs = AutoConfig.from_pretrained('bert-base-uncased', output_attentions=True, foo=False, return_unused_kwargs=True)
            >>> config.output_attentions
            True
            >>> config.unused_kwargs
            {'foo': False}
        """
        kwargs["_from_auto"] = True
        config_dict, _ = PretrainedConfig.get_config_dict(pretrained_model_name_or_path, **kwargs)
        if "model_type" in config_dict:
            config_class = CONFIG_MAPPING[config_dict["model_type"]]
            return config_class.from_dict(config_dict, **kwargs)
        else:
            # Fallback: use pattern matching on the string.
            for pattern, config_class in CONFIG_MAPPING.items():
                if pattern in str(pretrained_model_name_or_path):
                    return config_class.from_dict(config_dict, **kwargs)

        raise ValueError(
            f"Unrecognized model in {pretrained_model_name_or_path}. "
            f"Should have a `model_type` key in its {CONFIG_NAME}, or contain one of the following strings "
            f"in its name: {', '.join(CONFIG_MAPPING.keys())}"
        )
/testbed/src/transformers/__init__.py 2.1.2+cu121
2026-12-23 07:10:42.361930: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:10:43.420605: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:10:43.436609: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 07:10:46.432027: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'flax'

~~~

**Result 2**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 0.4s
# coding=utf-8
# Copyright 2021 The HuggingFace Inc. team.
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
"""Factory function to build auto-model classes."""
import importlib
from collections import OrderedDict

from ...configuration_utils import PretrainedConfig
from ...file_utils import copy_func
from ...utils import logging
from .configuration_auto import AutoConfig, model_type_to_module_name, replace_list_option_in_docstrings
from .dynamic import get_class_from_dynamic_module


logger = logging.get_logger(__name__)


CLASS_DOCSTRING = """
    This is a generic model class that will be instantiated as one of the model classes of the library when created
    with the :meth:`~transformers.BaseAutoModelClass.from_pretrained` class method or the
    :meth:`~transformers.BaseAutoModelClass.from_config` class method.

    This class cannot be instantiated directly using ``__init__()`` (throws an error).
"""

FROM_CONFIG_DOCSTRING = """
        Instantiates one of the model classes of the library from a configuration.

        Note:
            Loading a model from its configuration file does **not** load the model weights. It only affects the
            model's configuration. Use :meth:`~transformers.BaseAutoModelClass.from_pretrained` to load the model
            weights.

        Args:
            config (:class:`~transformers.PretrainedConfig`):
                The model class to instantiate is selected based on the configuration class:

                List options

        Examples::

            >>> from transformers import AutoConfig, BaseAutoModelClass
            >>> # Download configuration from huggingface.co and cache.
            >>> config = AutoConfig.from_pretrained('checkpoint_placeholder')
            >>> model = BaseAutoModelClass.from_config(config)
"""

FROM_PRETRAINED_TORCH_DOCSTRING = """
        Instantiate one of the model classes of the library from a pretrained model.

        The model class to instantiate is selected based on the :obj:`model_type` property of the config object (either
        passed as an argument or loaded from :obj:`pretrained_model_name_or_path` if possible), or when it's missing,
        by falling back to using pattern matching on :obj:`pretrained_model_name_or_path`:

        List options

        The model is set in evaluation mode by default using ``model.eval()`` (so for instance, dropout modules are
        deactivated). To train the model, you should first set it back in training mode with ``model.train()``

        Args:
            pretrained_model_name_or_path (:obj:`str` or :obj:`os.PathLike`):
                Can be either:

                    - A string, the `model id` of a pretrained model hosted inside a model repo on huggingface.co.
                      Valid model ids can be located at the root-level, like ``bert-base-uncased``, or namespaced under
                      a user or organization name, like ``dbmdz/bert-base-german-cased``.
                    - A path to a `directory` containing model weights saved using
                      :func:`~transformers.PreTrainedModel.save_pretrained`, e.g., ``./my_model_directory/``.
                    - A path or url to a `tensorflow index checkpoint file` (e.g, ``./tf_model/model.ckpt.index``). In
                      this case, ``from_tf`` should be set to :obj:`True` and a configuration object should be provided
                      as ``config`` argument. This loading path is slower than converting the TensorFlow checkpoint in
                      a PyTorch model using the provided conversion scripts and loading the PyTorch model afterwards.
            model_args (additional positional arguments, `optional`):
                Will be passed along to the underlying model ``__init__()`` method.
            config (:class:`~transformers.PretrainedConfig`, `optional`):
                Configuration for the model to use instead of an automatically loaded configuration. Configuration can
                be automatically loaded when:

                    - The model is a model provided by the library (loaded with the `model id` string of a pretrained
                      model).
                    - The model was saved using :meth:`~transformers.PreTrainedModel.save_pretrained` and is reloaded
                      by supplying the save directory.
                    - The model is loaded by supplying a local directory as ``pretrained_model_name_or_path`` and a
                      configuration JSON file named `config.json` is found in the directory.
            state_dict (`Dict[str, torch.Tensor]`, `optional`):
                A state dictionary to use instead of a state dictionary loaded from saved weights file.

                This option can be used if you want to create a model from a pretrained configuration but load your own
                weights. In this case though, you should check if using
                :func:`~transformers.PreTrainedModel.save_pretrained` and
                :func:`~transformers.PreTrainedModel.from_pretrained` is not a simpler option.
            cache_dir (:obj:`str` or :obj:`os.PathLike`, `optional`):
                Path to a directory in which a downloaded pretrained model configuration should be cached if the
                standard cache should not be used.
            from_tf (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Load the model weights from a TensorFlow checkpoint save file (see docstring of
                ``
...[20413 characters omitted]...
xplicitly passing a `revision` is encouraged when loading a model with custom code to ensure "
                    "no malicious code has been contributed in a newer revision."
                )
            class_ref = config.auto_map[cls.__name__]
            module_file, class_name = class_ref.split(".")
            model_class = get_class_from_dynamic_module(
                pretrained_model_name_or_path, module_file + ".py", class_name, **kwargs
            )
            return model_class.from_pretrained(pretrained_model_name_or_path, *model_args, config=config, **kwargs)
        elif type(config) in cls._model_mapping.keys():
            model_class = _get_model_class(config, cls._model_mapping)
            return model_class.from_pretrained(pretrained_model_name_or_path, *model_args, config=config, **kwargs)
        raise ValueError(
            f"Unrecognized configuration class {config.__class__} for this kind of AutoModel: {cls.__name__}.\n"
            f"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}."
        )


def insert_head_doc(docstring, head_doc=""):
    if len(head_doc) > 0:
        return docstring.replace(
            "one of the model classes of the library ",
            f"one of the model classes of the library (with a {head_doc} head) ",
        )
    return docstring.replace(
        "one of the model classes of the library ", "one of the base model classes of the library "
    )


def auto_class_update(cls, checkpoint_for_example="bert-base-cased", head_doc=""):
    # Create a new class with the right name from the base class
    model_mapping = cls._model_mapping
    name = cls.__name__
    class_docstring = insert_head_doc(CLASS_DOCSTRING, head_doc=head_doc)
    cls.__doc__ = class_docstring.replace("BaseAutoModelClass", name)

    # Now we need to copy and re-register `from_config` and `from_pretrained` as class methods otherwise we can't
    # have a specific docstrings for them.
    from_config = copy_func(_BaseAutoModelClass.from_config)
    from_config_docstring = insert_head_doc(FROM_CONFIG_DOCSTRING, head_doc=head_doc)
    from_config_docstring = from_config_docstring.replace("BaseAutoModelClass", name)
    from_config_docstring = from_config_docstring.replace("checkpoint_placeholder", checkpoint_for_example)
    from_config.__doc__ = from_config_docstring
    from_config = replace_list_option_in_docstrings(model_mapping._model_mapping, use_model_types=False)(from_config)
    cls.from_config = classmethod(from_config)

    if name.startswith("TF"):
        from_pretrained_docstring = FROM_PRETRAINED_TF_DOCSTRING
    elif name.startswith("Flax"):
        from_pretrained_docstring = FROM_PRETRAINED_FLAX_DOCSTRING
    else:
        from_pretrained_docstring = FROM_PRETRAINED_TORCH_DOCSTRING
    from_pretrained = copy_func(_BaseAutoModelClass.from_pretrained)
    from_pretrained_docstring = insert_head_doc(from_pretrained_docstring, head_doc=head_doc)
    from_pretrained_docstring = from_pretrained_docstring.replace("BaseAutoModelClass", name)
    from_pretrained_docstring = from_pretrained_docstring.replace("checkpoint_placeholder", checkpoint_for_example)
    shortcut = checkpoint_for_example.split("/")[-1].split("-")[0]
    from_pretrained_docstring = from_pretrained_docstring.replace("shortcut_placeholder", shortcut)
    from_pretrained.__doc__ = from_pretrained_docstring
    from_pretrained = replace_list_option_in_docstrings(model_mapping._model_mapping)(from_pretrained)
    cls.from_pretrained = classmethod(from_pretrained)
    return cls


def get_values(model_mapping):
    result = []
    for model in model_mapping.values():
        if isinstance(model, (list, tuple)):
            result += list(model)
        else:
            result.append(model)

    return result


def getattribute_from_module(module, attr):
    if attr is None:
        return None
    if isinstance(attr, tuple):
        return tuple(getattribute_from_module(module, a) for a in attr)
    if hasattr(module, attr):
        return getattr(module, attr)
    # Some of the mappings have entries model_type -> object of another model type. In that case we try to grab the
    # object at the top level.
    transformers_module = importlib.import_module("transformers")
    return getattribute_from_module(transformers_module, attr)


class _LazyAutoMapping(OrderedDict):
    """
    " A mapping config to object (model or tokenizer for instance) that will load keys and values when it is accessed.

    Args:

        - config_mapping: The map model type to config class
        - model_mapping: The map model type to model (or tokenizer) class
    """

    def __init__(self, config_mapping, model_mapping):
        self._config_mapping = config_mapping
        self._reverse_config_mapping = {v: k for k, v in config_mapping.items()}
        self._model_mapping = model_mapping
        self._modules = {}

    def __getitem__(self, key):
        model_type = self._reverse_config_mapping[key.__name__]
        if model_type not in self._model_mapping:
            raise KeyError(key)
        model_name = self._model_mapping[model_type]
        return self._load_attr_from_module(model_type, model_name)

    def _load_attr_from_module(self, model_type, attr):
        module_name = model_type_to_module_name(model_type)
        if module_name not in self._modules:
            self._modules[module_name] = importlib.import_module(f".{module_name}", "transformers.models")
        return getattribute_from_module(self._modules[module_name], attr)

    def keys(self):
        return [
            self._load_attr_from_module(key, name)
            for key, name in self._config_mapping.items()
            if key in self._model_mapping.keys()
        ]

    def get(self, key, default):
        try:
            return self.__getitem__(key)
        except KeyError:
            return default

    def __bool__(self):
        return bool(self.keys())

    def values(self):
        return [
            self._load_attr_from_module(key, name)
            for key, name in self._model_mapping.items()
            if key in self._config_mapping.keys()
        ]

    def items(self):
        return [
            (
                self._load_attr_from_module(key, self._config_mapping[key]),
                self._load_attr_from_module(key, self._model_mapping[key]),
            )
            for key in self._model_mapping.keys()
            if key in self._config_mapping.keys()
        ]

    def __iter__(self):
        return iter(self._model_mapping.keys())

    def __contains__(self, item):
        if not hasattr(item, "__name__") or item.__name__ not in self._reverse_config_mapping:
            return False
        model_type = self._reverse_config_mapping[item.__name__]
        return model_type in self._model_mapping
test_configuration_auto.py
test_feature_extraction_auto.py
test_flax_auto.py
test_modeling_auto.py
test_modeling_tf_auto.py
test_pipelines_automatic_speech_recognition.py
test_tokenization_auto.py
..
    Copyright 2020 The HuggingFace Team. All rights reserved.

    Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
    the License. You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
    an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the
    specific language governing permissions and limitations under the License.

Auto Classes
-----------------------------------------------------------------------------------------------------------------------

In many cases, the architecture you want to use can be guessed from the name or the path of the pretrained model you
are supplying to the :obj:`from_pretrained()` method. AutoClasses are here to do this job for you so that you
automatically retrieve the relevant model given the name/path to the pretrained weights/config/vocabulary.

Instantiating one of :class:`~transformers.AutoConfig`, :class:`~transformers.AutoModel`, and
:class:`~transformers.AutoTokenizer` will directly create a class of the relevant architecture. For instance


.. code-block:: python

    model = AutoModel.from_pretrained('bert-base-cased')

will create a model that is an instance of :class:`~transformers.BertModel`.

There is one class of :obj:`AutoModel` for each task, and for each backend (PyTorch or TensorFlow).


AutoConfig
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoConfig
    :members:


AutoTokenizer
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoTokenizer
    :members:


AutoFeatureExtractor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoFeatureExtractor
    :members:


AutoModel
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModel
    :members:


AutoModelForPreTraining
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForPreTraining
    :members:


AutoModelForCausalLM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForCausalLM
    :members:


AutoModelForMaskedLM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForMaskedLM
    :members:


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 3**

~~~
exit code 0, 0.3s
""" Auto Tokenizer class. """

import importlib
import json
import os
from collections import OrderedDict
from typing import TYPE_CHECKING, Dict, Optional, Tuple, Union

from ...configuration_utils import PretrainedConfig
from ...file_utils import (
    cached_path,
    hf_bucket_url,
    is_offline_mode,
    is_sentencepiece_available,
    is_tokenizers_available,
)
from ...tokenization_utils_base import TOKENIZER_CONFIG_FILE
from ...tokenization_utils_fast import PreTrainedTokenizerFast
from ...utils import logging
from ..encoder_decoder import EncoderDecoderConfig
from .auto_factory import _LazyAutoMapping
from .configuration_auto import (
    CONFIG_MAPPING_NAMES,
    AutoConfig,
    config_class_to_model_type,
    model_type_to_module_name,
    replace_list_option_in_docstrings,
)


logger = logging.get_logger(__name__)

if TYPE_CHECKING:
    # This significantly improves completion suggestion performance when
    # the transformers package is used with Microsoft's Pylance language server.
    TOKENIZER_MAPPING_NAMES: OrderedDict[str, Tuple[Optional[str], Optional[str]]] = OrderedDict()
else:
    TOKENIZER_MAPPING_NAMES = OrderedDict(
        [
            ("fnet", ("FNetTokenizer", "FNetTokenizerFast" if is_tokenizers_available() else None)),
            ("retribert", ("RetriBertTokenizer", "RetriBertTokenizerFast" if is_tokenizers_available() else None)),
            ("roformer", ("RoFormerTokenizer", "RoFormerTokenizerFast" if is_tokenizers_available() else None)),
            (
                "t5",
                (
                    "T5Tokenizer" if is_sentencepiece_available() else None,
        ]
    )

TOKENIZER_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, TOKENIZER_MAPPING_NAMES)

CONFIG_TO_TYPE = {v: k for k, v in CONFIG_MAPPING_NAMES.items()}


def tokenizer_class_from_name(class_name: str):
    if class_name == "PreTrainedTokenizerFast":
        return PreTrainedTokenizerFast

    for module_name, tokenizers in TOKENIZER_MAPPING_NAMES.items():
        if class_name in tokenizers:
            module_name = model_type_to_module_name(module_name)

            module = importlib.import_module(f".{module_name}", "transformers.models")
            return getattr(module, class_name)

    return None


def get_tokenizer_config(
    pretrained_model_name_or_path: Union[str, os.PathLike],
    cache_dir: Optional[Union[str, os.PathLike]] = None,
    force_download: bool = False,
    resume_download: bool = False,
    proxies: Optional[Dict[str, str]] = None,
    use_auth_token: Optional[Union[bool, str]] = None,
    revision: Optional[str] = None,
    local_files_only: bool = False,
    **kwargs,
):
    """
    Loads the tokenizer configuration from a pretrained model tokenizer configuration.

    Args:
        pretrained_model_name_or_path (:obj:`str` or :obj:`os.PathLike`):
            This can be either:

            - a string, the `model id` of a pretrained model configuration hosted inside a model repo on
              huggingface.co. Valid model ids can be located at the root-level, like ``bert-base-uncased``, or
              namespaced under a user or organization name, like ``dbmdz/bert-base-german-cased``.
            - a path to a `directory` containing a configuration file saved using the
              :func:`~transformers.PreTrainedTokenizer.save_pretrained` method, e.g., ``./my_model_directory/``.

        cache_dir (:obj:`str` or :obj:`os.PathLike`, `optional`):
            Path to a directory in which a downloaded pretrained model configuration should be cached if the standard
            cache should not be used.
        force_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
            Whether or not to force to (re-)download the configuration files and override the cached versions if they
            exist.
        resume_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
            Whether or not to delete incompletely received file. Attempts to resume the download if such a file exists.
        proxies (:obj:`Dict[str, str]`, `optional`):
            A dictionary of proxy servers to use by protocol or endpoint, e.g., :obj:`{'http': 'foo.bar:3128',
            'http://hostname': 'foo.bar:4012'}.` The proxies are used on each request.
        use_auth_token (:obj:`str` or `bool`, `optional`):
            The token to use as HTTP bearer [redacted] for remote files. If :obj:`True`, will use the token
            generated when running :obj:`transformers-cli login` (stored in :obj:`~/.huggingface`).
        revision(:obj:`str`, `optional`, defaults to :obj:`"main"`):
            The specific model version to use. It can be a branch name, a tag name, or a commit id, since we use a
            git-based system for storing models and other artifacts on huggingface.co, so ``revision`` can be any
            identifier allowed by git.
        local_files_only (:obj:`bool`, `optional`, defaults to :obj:`False`):
            If :obj:`True`, will only try to load the tokenizer configuration from local files.

    .. note::

        Passing :obj:`use_auth_token=True` is required when you want to use a private model.


    Returns:
        :obj:`Dict`: The configuration of the tokenizer.

    Examples::

        # Download configuration from huggingface.co and cache.
        tokenizer_config = get_tokenizer_config("bert-base-uncased")
        # This model does not have a tokenizer config so the result will be an empty dict.
        tokenizer_config = get_tokenizer_config("xlm-roberta-base")

        # Save a pretrained tokenizer locally and you can reload its config
        from transformers import AutoTokenizer

        tokenizer = AutoTokenizer.from_pretrained("bert-base-cased")
        tokenizer.save_pretrained("tokenizer-test")
        tokenizer_config = get_tokenizer_config("tokenizer-test")
    """
    if is_offline_mode() and not local_files_only:
        logger.info("Offline mode: forcing local_files_only=True")
        local_files_
...[10358 characters omitted]...
is not None:
                    return tokenizer_class_py.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)
                else:
                    raise ValueError(
                        "This tokenizer cannot be instantiated. Please make sure you have `sentencepiece` installed "
                        "in order to use this tokenizer."
                    )

        raise ValueError(
            f"Unrecognized configuration class {config.__class__} to build an AutoTokenizer.\n"
            f"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}."
        )
# coding=utf-8
# Copyright 2021 The HuggingFace Inc. team.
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
""" AutoFeatureExtractor class. """
import importlib
import os
from collections import OrderedDict

# Build the list of all feature extractors
from ...configuration_utils import PretrainedConfig
from ...feature_extraction_utils import FeatureExtractionMixin
from ...file_utils import CONFIG_NAME, FEATURE_EXTRACTOR_NAME
from .auto_factory import _LazyAutoMapping
from .configuration_auto import (
    CONFIG_MAPPING_NAMES,
    AutoConfig,
    config_class_to_model_type,
    model_type_to_module_name,
    replace_list_option_in_docstrings,
)


FEATURE_EXTRACTOR_MAPPING_NAMES = OrderedDict(
    [
        ("beit", "BeitFeatureExtractor"),
        ("detr", "DetrFeatureExtractor"),
        ("deit", "DeiTFeatureExtractor"),
        ("hubert", "Wav2Vec2FeatureExtractor"),
        ("speech_to_text", "Speech2TextFeatureExtractor"),
        ("vit", "ViTFeatureExtractor"),
        ("wav2vec2", "Wav2Vec2FeatureExtractor"),
        ("detr", "DetrFeatureExtractor"),
        ("layoutlmv2", "LayoutLMv2FeatureExtractor"),
        ("clip", "CLIPFeatureExtractor"),
    ]
)

FEATURE_EXTRACTOR_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, FEATURE_EXTRACTOR_MAPPING_NAMES)


def feature_extractor_class_from_name(class_name: str):
    for module_name, extractors in FEATURE_EXTRACTOR_MAPPING_NAMES.items():
        if class_name in extractors:
            module_name = model_type_to_module_name(module_name)

            module = importlib.import_module(f".{module_name}", "transformers.models")
            return getattr(module, class_name)
            break

    return None


class AutoFeatureExtractor:
    r"""
    This is a generic feature extractor class that will be instantiated as one of the feature extractor classes of the
    library when created with the :meth:`AutoFeatureExtractor.from_pretrained` class method.

    This class cannot be instantiated directly using ``__init__()`` (throws an error).
    """

    def __init__(self):
        raise EnvironmentError(
            "AutoFeatureExtractor is designed to be instantiated "
            "using the `AutoFeatureExtractor.from_pretrained(pretrained_model_name_or_path)` method."
        )

    @classmethod
    @replace_list_option_in_docstrings(FEATURE_EXTRACTOR_MAPPING_NAMES)
    def from_pretrained(cls, pretrained_model_name_or_path, **kwargs):
        r"""
        Instantiate one of the feature extractor classes of the library from a pretrained model vocabulary.

        The tokenizer class to instantiate is selected based on the :obj:`model_type` property of the config object
        (either passed as an argument or loaded from :obj:`pretrained_model_name_or_path` if possible), or when it's
        missing, by falling back to using pattern matching on :obj:`pretrained_model_name_or_path`:

        List options

        Params:
            pretrained_model_name_or_path (:obj:`str` or :obj:`os.PathLike`):
                This can be either:

                - a string, the `model id` of a pretrained feature_extractor hosted inside a model repo on
                  huggingface.co. Valid model ids can be located at the root-level, like ``bert-base-uncased``, or
                  namespaced under a user or organization name, like ``dbmdz/bert-base-german-cased``.
                - a path to a `directory` containing a feature extractor file saved using the
                  :func:`~transformers.feature_extraction_utils.FeatureExtractionMixin.save_pretrained` method, e.g.,
                  ``./my_model_directory/``.
                - a path or url to a saved feature extractor JSON `file`, e.g.,
                  ``./my_model_directory/preprocessor_config.json``.
            cache_dir (:obj:`str` or :obj:`os.PathLike`, `optional`):
                Path to a directory in which a downloaded pretrained model feature extractor should be cached if the
                standard cache should not be used.
            force_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to force to (re-)download the feature extractor files and override the cached versions
                if they exist.
            resume_download (:obj:`bool`, `optional`, defaults to :obj:`False`):
                Whether or not to delete incompletely received file. Attempts to resume the download if such a file
                exists.
            proxies (:obj:`Dict[str, str]`, `optional`):
                A dictionary of proxy servers to use by protocol or endpoint, e.g., :obj:`{'http': 'foo.bar:3128',
                'http://hostname': 'foo.bar:4012'}.` The proxies are used on each request.
            use_auth_token (:obj:`str` or `bool`, `optional`):
                The token to use as HTTP bearer [redacted] for remote files. If :obj:`True`, will use the token
                generated when running :obj:`transformers-cli login` (stored in :obj:`~/.huggingface`).
            revision(:obj:`str`, `optional`, defaults to :obj:`"main"`):
                The specific model version to use. It can be a branch name, a tag name, or a commit id, since we use a
                git-based system for storing models and other artifacts on huggingface.co, so ``revision`` can be any
                identifier allowed by git.
            return_unused_kwargs (:obj:`bool`, `optional`, defaults to :obj:`False`):
                If :obj:`False`, then this function returns just the final feature extractor object. If :obj:`True`,
                then this functions returns a :obj:`Tuple(feature_extractor, unused_kwargs)` where `unused_kwargs` is a
                dictionary consisting of the key/value pairs whose keys are not feature extractor attributes: i.e., the
                part of ``kwargs`` which has not been used to update ``feature_extractor`` and is otherwise ignored.
            kwargs (:obj:`Dict[str, Any]`, `optional`):
                The values in kwargs of any keys which are feature extractor attributes will be used to override the
                loaded values. Behavior concerning key/value pairs whose keys are *not* feature extractor attributes is
                controlled by the ``return_unused_kwargs`` keyword parameter.

        .. note::

            Passing :obj:`use_auth_token=True` is required when you want to use a private model.

        Examples::

            >>> from transformers import AutoFeatureExtractor

            >>> # Download vocabulary from huggingface.co and cache.
            >>> feature_extractor = AutoFeatureExtractor.from_pretrained('facebook/wav2vec2-base-960h')

            >>> # If vocabulary files are in a directory (e.g. feature extractor was saved using `save_pretrained('./test/saved_model/')`)
            >>> feature_extractor = AutoFeatureExtractor.from_pretrained('./test/saved_model/')

        """
        config = kwargs.pop("config", None)
        kwargs["_from_auto"] = True

        is_feature_extraction_file = os.path.isfile(pretrained_model_name_or_path)
        is_directory = os.path.isdir(pretrained_model_name_or_path) and os.path.exists(
            os.path.join(pretrained_model_name_or_path, FEATURE_EXTRACTOR_NAME)
        )

        has_local_config = (
            os.path.exists(os.path.join(pretrained_model_name_or_path, CONFIG_NAME)) if is_directory else False
        )

        # load config, if it can be loaded
        if not is_feature_extraction_file and (has_local_config or not is_directory):
            if not isinstance(config, PretrainedConfig):
                config = AutoConfig.from_pretrained(pretrained_model_name_or_path, **kwargs)

        kwargs["_from_auto"] = True
        config_dict, _ = FeatureExtractionMixin.get_feature_extractor_dict(pretrained_model_name_or_path, **kwargs)

        model_type = config_class_to_model_type(type(config).__name__)

        if "feature_extractor_type" in config_dict:
            feature_extractor_class = feature_extractor_class_from_name(config_dict["feature_extractor_type"])
            return feature_extractor_class.from_dict(config_dict, **kwargs)
        elif model_type is not None:
            return FEATURE_EXTRACTOR_MAPPING[type(config)].from_dict(config_dict, **kwargs)

        raise ValueError(
            f"Unrecognized feature extractor in {pretrained_model_name_or_path}. Should have a `feature_extractor_type` key in "
            f"its {FEATURE_EXTRACTOR_NAME}, or one of the following `model_type` keys in its {CONFIG_NAME}: "
            f"{', '.join(c for c in FEATURE_EXTRACTOR_MAPPING_NAMES.keys())}"
        )
/usr/bin/cat: src/transformers/models/auto/processing_auto.py: No such file or directory
__init__.py
auto_factory.py
configuration_auto.py
dynamic.py
feature_extraction_auto.py
modeling_auto.py
modeling_flax_auto.py
modeling_tf_auto.py
tokenization_auto.py

~~~

**Result 4**

~~~
exit code 0, 0.5s
# coding=utf-8
# Copyright 2020 The HuggingFace Team. All rights reserved.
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

import copy
import os
import tempfile
import unittest

from transformers import is_torch_available
from transformers.testing_utils import (
    DUMMY_UNKNOWN_IDENTIFIER,
    SMALL_MODEL_IDENTIFIER,
    require_scatter,
    require_torch,
    slow,
)


if is_torch_available():
    import torch

    from transformers import (
        AutoConfig,
        AutoModel,
        AutoModelForCausalLM,
        AutoModelForMaskedLM,
        AutoModelForPreTraining,
        AutoModelForQuestionAnswering,
        AutoModelForSeq2SeqLM,
        AutoModelForSequenceClassification,
        AutoModelForTableQuestionAnswering,
        AutoModelForTokenClassification,
        AutoModelWithLMHead,
        BertConfig,
        BertForMaskedLM,
        BertForPreTraining,
        BertForQuestionAnswering,
        BertForSequenceClassification,
        BertForTokenClassification,
        BertModel,
        FunnelBaseModel,
        FunnelModel,
        GPT2Config,
        GPT2LMHeadModel,
        PreTrainedModel,
        RobertaForMaskedLM,
        T5Config,
        T5ForConditionalGeneration,
        TapasConfig,
        TapasForQuestionAnswering,
    )
    from transformers.models.auto.modeling_auto import (
        MODEL_FOR_CAUSAL_LM_MAPPING,
        MODEL_FOR_MASKED_LM_MAPPING,
        MODEL_FOR_PRETRAINING_MAPPING,
        MODEL_FOR_QUESTION_ANSWERING_MAPPING,
        MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
        MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
        MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING,
        MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
        MODEL_MAPPING,
        MODEL_WITH_LM_HEAD_MAPPING,
    )
    from transformers.models.bert.modeling_bert import BERT_PRETRAINED_MODEL_ARCHIVE_LIST
    from transformers.models.gpt2.modeling_gpt2 import GPT2_PRETRAINED_MODEL_ARCHIVE_LIST
    from transformers.models.t5.modeling_t5 import T5_PRETRAINED_MODEL_ARCHIVE_LIST
    from transformers.models.tapas.modeling_tapas import TAPAS_PRETRAINED_MODEL_ARCHIVE_LIST


if is_torch_available():

    class FakeModel(PreTrainedModel):
        config_class = BertConfig
        base_model_prefix = "fake"

        def __init__(self, config):
            super().__init__(config)
            self.linear = torch.nn.Linear(config.hidden_size, config.hidden_size)

        def forward(self, x):
            return self.linear(x)

        def _init_weights(self, module):
            pass


# Make sure this is synchronized with the model above.
FAKE_MODEL_CODE = """
import torch
from transformers import BertConfig, PreTrainedModel

class FakeModel(PreTrainedModel):
    config_class = BertConfig
    base_model_prefix = "fake"

    def __init__(self, config):
        super().__init__(config)
        self.linear = torch.nn.Linear(config.hidden_size, config.hidden_size)

    def forward(self, x):
        return self.linear(x)

    def _init_weights(self, module):
        pass
"""


@require_torch
class AutoModelTest(unittest.TestCase):
    @slow
    def test_model_from_pretrained(self):
        for model_name in BERT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            config = AutoConfig.from_pretrained(model_name)
            self.assertIsNotNone(config)
            self.assertIsInstance(config, BertConfig)

            model = AutoModel.from_pretrained(model_name)
            model, loading_info = AutoModel.from_pretrained(model_name, output_loading_info=True)
            self.assertIsNotNone(model)
            self.assertIsInstance(model, BertModel)

            self.assertEqual(len(loading_info["missing_keys"]), 0)
            self.assertEqual(len(loading_info["unexpected_keys"]), 8)
            self.assertEqual(len(loading_info["mismatched_keys"]), 0)
            self.assertEqual(len(loading_info["error_msgs"]), 0)

    @slow
    def test_model_for_pretraining_from_pretrained(self):
        for model_name in BERT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            config = AutoConfig.from_pretrained(model_name)
            self.assertIsNotNone(config)
            self.assertIsInstance(config, BertConfig)

            model = AutoModelForPreTraining.from_pretrained(model_name)
            model, loading_info = AutoModelForPreTraining.from_pretrained(model_name, output_loading_info=True)
            self.assertIsNotNone(model)
            self.assertIsInstance(model, BertForPreTraining)
            # Only one value should not be initialized and in the missing keys.
            missing_keys = loading_info.pop("missing_keys")
            self.assertListEqual(["cls.predictions.decoder.bias"], missing_keys)
            for key, value in loading_info.items():
                self.assertEqual(len(value), 0)

    @slow
    def test_lmhead_model_from_pretrained(self):
        for model_name in BERT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            config = AutoConfig.from_pretrained(model_name)
            self.assertIsNotNone(config)
            self.assertIsInstance(config, BertConfig)

            model = AutoModelWithLMHead.from_pretrained(model_name)
            model, loading_info = AutoModelWithLMHead.from_pretrained(model_name, output_loading_info=True)
            self.assertIsNotNone(model)
            self.assertIsInstance(model, BertForMaskedLM)

    @slow
    def test_model_for_causal_lm(self):
        for model_name in GPT2_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            config = AutoConfig.from_pretrained(model_name)

...[28639 characters omitted]...
/transformers/models/auto/__init__.py:48:        "MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:49:        "MODEL_MAPPING",
src/transformers/models/auto/__init__.py:50:        "MODEL_WITH_LM_HEAD_MAPPING",
src/transformers/models/auto/__init__.py:73:        "TF_MODEL_FOR_CAUSAL_LM_MAPPING",
src/transformers/models/auto/__init__.py:74:        "TF_MODEL_FOR_MASKED_LM_MAPPING",
src/transformers/models/auto/__init__.py:75:        "TF_MODEL_FOR_MULTIPLE_CHOICE_MAPPING",
src/transformers/models/auto/__init__.py:76:        "TF_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING",
src/transformers/models/auto/__init__.py:77:        "TF_MODEL_FOR_PRETRAINING_MAPPING",
src/transformers/models/auto/__init__.py:78:        "TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING",
src/transformers/models/auto/__init__.py:79:        "TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING",
src/transformers/models/auto/__init__.py:80:        "TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:81:        "TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:82:        "TF_MODEL_MAPPING",
src/transformers/models/auto/__init__.py:83:        "TF_MODEL_WITH_LM_HEAD_MAPPING",
src/transformers/models/auto/__init__.py:98:        "FLAX_MODEL_FOR_CAUSAL_LM_MAPPING",
src/transformers/models/auto/__init__.py:99:        "FLAX_MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:100:        "FLAX_MODEL_FOR_MASKED_LM_MAPPING",
src/transformers/models/auto/__init__.py:101:        "FLAX_MODEL_FOR_MULTIPLE_CHOICE_MAPPING",
src/transformers/models/auto/__init__.py:102:        "FLAX_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING",
src/transformers/models/auto/__init__.py:103:        "FLAX_MODEL_FOR_PRETRAINING_MAPPING",
src/transformers/models/auto/__init__.py:104:        "FLAX_MODEL_FOR_QUESTION_ANSWERING_MAPPING",
src/transformers/models/auto/__init__.py:105:        "FLAX_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING",
src/transformers/models/auto/__init__.py:106:        "FLAX_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:107:        "FLAX_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING",
src/transformers/models/auto/__init__.py:108:        "FLAX_MODEL_MAPPING",
src/transformers/models/auto/__init__.py:125:    from .configuration_auto import ALL_PRETRAINED_CONFIG_ARCHIVE_MAP, CONFIG_MAPPING, MODEL_NAMES_MAPPING, AutoConfig
src/transformers/models/auto/__init__.py:126:    from .feature_extraction_auto import FEATURE_EXTRACTOR_MAPPING, AutoFeatureExtractor
src/transformers/models/auto/__init__.py:127:    from .tokenization_auto import TOKENIZER_MAPPING, AutoTokenizer
src/transformers/models/auto/__init__.py:131:            MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:132:            MODEL_FOR_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:133:            MODEL_FOR_CTC_MAPPING,
src/transformers/models/auto/__init__.py:134:            MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:135:            MODEL_FOR_IMAGE_SEGMENTATION_MAPPING,
src/transformers/models/auto/__init__.py:136:            MODEL_FOR_MASKED_LM_MAPPING,
src/transformers/models/auto/__init__.py:137:            MODEL_FOR_MULTIPLE_CHOICE_MAPPING,
src/transformers/models/auto/__init__.py:138:            MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING,
src/transformers/models/auto/__init__.py:139:            MODEL_FOR_OBJECT_DETECTION_MAPPING,
src/transformers/models/auto/__init__.py:140:            MODEL_FOR_PRETRAINING_MAPPING,
src/transformers/models/auto/__init__.py:141:            MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/models/auto/__init__.py:142:            MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:143:            MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:144:            MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING,
src/transformers/models/auto/__init__.py:145:            MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING,
src/transformers/models/auto/__init__.py:146:            MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:147:            MODEL_MAPPING,
src/transformers/models/auto/__init__.py:148:            MODEL_WITH_LM_HEAD_MAPPING,
src/transformers/models/auto/__init__.py:171:            TF_MODEL_FOR_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:172:            TF_MODEL_FOR_MASKED_LM_MAPPING,
src/transformers/models/auto/__init__.py:173:            TF_MODEL_FOR_MULTIPLE_CHOICE_MAPPING,
src/transformers/models/auto/__init__.py:174:            TF_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING,
src/transformers/models/auto/__init__.py:175:            TF_MODEL_FOR_PRETRAINING_MAPPING,
src/transformers/models/auto/__init__.py:176:            TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/models/auto/__init__.py:177:            TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:178:            TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:179:            TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:180:            TF_MODEL_MAPPING,
src/transformers/models/auto/__init__.py:181:            TF_MODEL_WITH_LM_HEAD_MAPPING,
src/transformers/models/auto/__init__.py:196:            FLAX_MODEL_FOR_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:197:            FLAX_MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:198:            FLAX_MODEL_FOR_MASKED_LM_MAPPING,
src/transformers/models/auto/__init__.py:199:            FLAX_MODEL_FOR_MULTIPLE_CHOICE_MAPPING,
src/transformers/models/auto/__init__.py:200:            FLAX_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING,
src/transformers/models/auto/__init__.py:201:            FLAX_MODEL_FOR_PRETRAINING_MAPPING,
src/transformers/models/auto/__init__.py:202:            FLAX_MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/models/auto/__init__.py:203:            FLAX_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/models/auto/__init__.py:204:            FLAX_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:205:            FLAX_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/models/auto/__init__.py:206:            FLAX_MODEL_MAPPING,
src/transformers/models/auto/tokenization_auto.py:35:from .auto_factory import _LazyAutoMapping
src/transformers/models/auto/tokenization_auto.py:223:TOKENIZER_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, TOKENIZER_MAPPING_NAMES)
src/transformers/models/auto/tokenization_auto.py:496:            tokenizer_class_py, tokenizer_class_fast = TOKENIZER_MAPPING[type(config)]
src/transformers/models/auto/tokenization_auto.py:510:            f"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}."
src/transformers/models/auto/configuration_auto.py:305:CONFIG_MAPPING = _LazyConfigMapping(CONFIG_MAPPING_NAMES)
src/transformers/models/auto/configuration_auto.py:385:                if model_type in MODEL_NAMES_MAPPING
src/transformers/models/auto/configuration_auto.py:388:            f"{indent}- **{model_type}** -- {model_type_to_name[model_type]} ({MODEL_NAMES_MAPPING[model_type]} model)"
src/transformers/models/auto/configuration_auto.py:398:            config: MODEL_NAMES_MAPPING[model_type] for model_type, config in CONFIG_MAPPING_NAMES.items()
src/transformers/models/auto/configuration_auto.py:446:        if model_type in CONFIG_MAPPING:
src/transformers/models/auto/configuration_auto.py:447:            config_class = CONFIG_MAPPING[model_type]
src/transformers/models/auto/configuration_auto.py:450:            f"Unrecognized model identifier: {model_type}. Should contain one of {', '.join(CONFIG_MAPPING.keys())}"
src/transformers/models/auto/configuration_auto.py:533:            config_class = CONFIG_MAPPING[config_dict["model_type"]]
src/transformers/models/auto/configuration_auto.py:537:            for pattern, config_class in CONFIG_MAPPING.items():
src/transformers/models/auto/configuration_auto.py:544:            f"in its name: {', '.join(CONFIG_MAPPING.keys())}"
src/transformers/models/auto/feature_extraction_auto.py:24:from .auto_factory import _LazyAutoMapping
src/transformers/models/auto/feature_extraction_auto.py:49:FEATURE_EXTRACTOR_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, FEATURE_EXTRACTOR_MAPPING_NAMES)
src/transformers/models/auto/feature_extraction_auto.py:172:            return FEATURE_EXTRACTOR_MAPPING[type(config)].from_dict(config_dict, **kwargs)
src/transformers/utils/dummy_flax_objects.py:147:FLAX_MODEL_FOR_CAUSAL_LM_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:150:FLAX_MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:153:FLAX_MODEL_FOR_MASKED_LM_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:156:FLAX_MODEL_FOR_MULTIPLE_CHOICE_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:159:FLAX_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:162:FLAX_MODEL_FOR_PRETRAINING_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:165:FLAX_MODEL_FOR_QUESTION_ANSWERING_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:168:FLAX_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:171:FLAX_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:174:FLAX_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING = None
src/transformers/utils/dummy_flax_objects.py:177:FLAX_MODEL_MAPPING = None
src/transformers/utils/dummy_pt_objects.py:310:MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING = None
src/transformers/utils/dummy_pt_objects.py:313:MODEL_FOR_CAUSAL_LM_MAPPING = None
src/transformers/utils/dummy_pt_objects.py:316:MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING = None

~~~

#### 5. bash

~~~
cd /testbed; git diff; sed -n 325,440p src/transformers/models/auto/auto_factory.py; sed -n 425,515p src/transformers/models/auto/tokenization_auto.py; sed -n 15,60p src/transformers/models/auto/tokenization_auto.py >/dev/null; sed -n 395,425p src/transformers/models/auto/tokenization_auto.py
~~~

**Result 5**

~~~
exit code 0, 0.3s
diff --git a/tests/test_tokenization_auto.py b/tests/test_tokenization_auto.py
index b00f68f30..5d72d9139 100644
--- a/tests/test_tokenization_auto.py
+++ b/tests/test_tokenization_auto.py
@@ -209,7 +209,7 @@ class AutoTokenizerTest(unittest.TestCase):
         # Check we can load the tokenizer config of an online model.
         config = get_tokenizer_config("bert-base-cased")
         # If we ever update bert-base-cased tokenizer config, this dict here will need to be updated.
-        self.assertEqual(config, {"do_lower_case": False})
+        self.assertEqual(config, {"do_lower_case": False, "model_max_length": 512})

         # This model does not have a tokenizer_config so we get back an empty dict.
         config = get_tokenizer_config(SMALL_MODEL_IDENTIFIER)
                      initialization function (:func:`~transformers.PretrainedConfig.from_pretrained`). Each key of
                      ``kwargs`` that corresponds to a configuration attribute will be used to override said attribute
                      with the supplied ``kwargs`` value. Remaining keys that do not correspond to any configuration
                      attribute will be passed to the underlying model's ``__init__`` function.

        Examples::

            >>> from transformers import AutoConfig, BaseAutoModelClass

            >>> # Download model and configuration from huggingface.co and cache.
            >>> model = BaseAutoModelClass.from_pretrained('checkpoint_placeholder')

            >>> # Update configuration during loading
            >>> model = BaseAutoModelClass.from_pretrained('checkpoint_placeholder', output_attentions=True)
            >>> model.config.output_attentions
            True

            >>> # Loading from a PyTorch checkpoint file instead of a TensorFlow model (slower)
            >>> config = AutoConfig.from_pretrained('./pt_model/shortcut_placeholder_pt_model_config.json')
            >>> model = BaseAutoModelClass.from_pretrained('./pt_model/shortcut_placeholder_pytorch_model.bin', from_pt=True, config=config)
"""


def _get_model_class(config, model_mapping):
    supported_models = model_mapping[type(config)]
    if not isinstance(supported_models, (list, tuple)):
        return supported_models

    name_to_model = {model.__name__: model for model in supported_models}
    architectures = getattr(config, "architectures", [])
    for arch in architectures:
        if arch in name_to_model:
            return name_to_model[arch]
        elif f"TF{arch}" in name_to_model:
            return name_to_model[f"TF{arch}"]
        elif f"Flax{arch}" in name_to_model:
            return name_to_model[f"Flax{arch}"]

    # If not architecture is set in the config or match the supported models, the first element of the tuple is the
    # defaults.
    return supported_models[0]


class _BaseAutoModelClass:
    # Base class for auto models.
    _model_mapping = None

    def __init__(self, *args, **kwargs):
        raise EnvironmentError(
            f"{self.__class__.__name__} is designed to be instantiated "
            f"using the `{self.__class__.__name__}.from_pretrained(pretrained_model_name_or_path)` or "
            f"`{self.__class__.__name__}.from_config(config)` methods."
        )

    @classmethod
    def from_config(cls, config, **kwargs):
        if type(config) in cls._model_mapping.keys():
            model_class = _get_model_class(config, cls._model_mapping)
            return model_class._from_config(config, **kwargs)

        raise ValueError(
            f"Unrecognized configuration class {config.__class__} for this kind of AutoModel: {cls.__name__}.\n"
            f"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}."
        )

    @classmethod
    def from_pretrained(cls, pretrained_model_name_or_path, *model_args, **kwargs):
        config = kwargs.pop("config", None)
        trust_remote_code = kwargs.pop("trust_remote_code", False)
        kwargs["_from_auto"] = True
        if not isinstance(config, PretrainedConfig):
            config, kwargs = AutoConfig.from_pretrained(
                pretrained_model_name_or_path, return_unused_kwargs=True, **kwargs
            )
        if hasattr(config, "auto_map") and cls.__name__ in config.auto_map:
            if not trust_remote_code:
                raise ValueError(
                    f"Loading {pretrained_model_name_or_path} requires you to execute the modeling file in that repo "
                    "on your local machine. Make sure you have read the code there to avoid malicious use, then set "
                    "the option `trust_remote_code=True` to remove this error."
                )
            if kwargs.get("revision", None) is None:
                logger.warn(
                    "Explicitly passing a `revision` is encouraged when loading a model with custom code to ensure "
                    "no malicious code has been contributed in a newer revision."
                )
            class_ref = config.auto_map[cls.__name__]
            module_file, class_name = class_ref.split(".")
            model_class = get_class_from_dynamic_module(
                pretrained_model_name_or_path, module_file + ".py", class_name, **kwargs
            )
            return model_class.from_pretrained(pretrained_model_name_or_path, *model_args, config=config, **kwargs)
        elif type(config) in cls._model_mapping.keys():
            model_class = _get_model_class(config, cls._model_mapping)
            return model_class.from_pretrained(pretrained_model_name_or_path, *model_args, config=config, **kwargs)
        raise ValueError(
            f"Unrecognized configuration class {config.__class__} for this kind of AutoModel: {cls.__name__}.\n"
            f"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}."
        )


def insert_head_doc(docstring, head_doc=""):
    if len(head_doc) > 0:
        return docstring.replace(
            "one of the model classes of the library ",
            f"one of the model classes of the library (with a {head_doc} head) ",
        )
    return docstring.replace(
        "one of the model classes of the library ", "one of the base model classes of the library "
    )


def auto_class_update(cls, checkpoint_for_example="bert-base-cased", head_doc=""):
    # Create a new class with the right name from the base class
    model_mapping = cls._model_mapping
    name = cls.__name__
        """
        config = kwargs.pop("config", None)
        kwargs["_from_auto"] = True

        use_fast = kwargs.pop("use_fast", True)
        tokenizer_type = kwargs.pop("tokenizer_type", None)

        # First, let's see whether the tokenizer_type is passed so that we can leverage it
        if tokenizer_type is not None:
            tokenizer_class = None
            tokenizer_class_tuple = TOKENIZER_MAPPING_NAMES.get(tokenizer_type, None)

            if tokenizer_class_tuple is None:
                raise ValueError(
                    f"Passed `tokenizer_type` {tokenizer_type} does not exist. `tokenizer_type` should be one of "
                    f"{', '.join(c for c in TOKENIZER_MAPPING_NAMES.keys())}."
                )

            tokenizer_class_name, tokenizer_fast_class_name = tokenizer_class_tuple

            if use_fast and tokenizer_fast_class_name is not None:
                tokenizer_class = tokenizer_class_from_name(tokenizer_fast_class_name)

            if tokenizer_class is None:
                tokenizer_class = tokenizer_class_from_name(tokenizer_class_name)

            if tokenizer_class is None:
                raise ValueError(f"Tokenizer class {tokenizer_class_name} is not currently imported.")

            return tokenizer_class.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)

        # Next, let's try to use the tokenizer_config file to get the tokenizer class.
        tokenizer_config = get_tokenizer_config(pretrained_model_name_or_path, **kwargs)
        config_tokenizer_class = tokenizer_config.get("tokenizer_class")

        # If that did not work, let's try to use the config.
        if config_tokenizer_class is None:
            if not isinstance(config, PretrainedConfig):
                config = AutoConfig.from_pretrained(pretrained_model_name_or_path, **kwargs)
            config_tokenizer_class = config.tokenizer_class

        # If we have the tokenizer class from the tokenizer config or the model config we're good!
        if config_tokenizer_class is not None:
            tokenizer_class = None
            if use_fast and not config_tokenizer_class.endswith("Fast"):
                tokenizer_class_candidate = f"{config_tokenizer_class}Fast"
                tokenizer_class = tokenizer_class_from_name(tokenizer_class_candidate)
            if tokenizer_class is None:
                tokenizer_class_candidate = config_tokenizer_class
                tokenizer_class = tokenizer_class_from_name(tokenizer_class_candidate)

            if tokenizer_class is None:
                raise ValueError(
                    f"Tokenizer class {tokenizer_class_candidate} does not exist or is not currently imported."
                )
            return tokenizer_class.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)

        # Otherwise we have to be creative.
        # if model is an encoder decoder, the encoder tokenizer class is used by default
        if isinstance(config, EncoderDecoderConfig):
            if type(config.decoder) is not type(config.encoder):  # noqa: E721
                logger.warning(
                    f"The encoder model config class: {config.encoder.__class__} is different from the decoder model "
                    f"config class: {config.decoder.__class__}. It is not recommended to use the "
                    "`AutoTokenizer.from_pretrained()` method in this case. Please use the encoder and decoder "
                    "specific tokenizer classes."
                )
            config = config.encoder

        model_type = config_class_to_model_type(type(config).__name__)
        if model_type is not None:
            tokenizer_class_py, tokenizer_class_fast = TOKENIZER_MAPPING[type(config)]
            if tokenizer_class_fast and (use_fast or tokenizer_class_py is None):
                return tokenizer_class_fast.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)
            else:
                if tokenizer_class_py is not None:
                    return tokenizer_class_py.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)
                else:
                    raise ValueError(
                        "This tokenizer cannot be instantiated. Please make sure you have `sentencepiece` installed "
                        "in order to use this tokenizer."
                    )

        raise ValueError(
            f"Unrecognized configuration class {config.__class__} to build an AutoTokenizer.\n"
            f"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}."
        )
                'http://hostname': 'foo.bar:4012'}`. The proxies are used on each request.
            revision(:obj:`str`, `optional`, defaults to :obj:`"main"`):
                The specific model version to use. It can be a branch name, a tag name, or a commit id, since we use a
                git-based system for storing models and other artifacts on huggingface.co, so ``revision`` can be any
                identifier allowed by git.
            subfolder (:obj:`str`, `optional`):
                In case the relevant files are located inside a subfolder of the model repo on huggingface.co (e.g. for
                facebook/rag-token-base), specify it here.
            use_fast (:obj:`bool`, `optional`, defaults to :obj:`True`):
                Whether or not to try to load the fast version of the tokenizer.
            tokenizer_type (:obj:`str`, `optional`):
                Tokenizer type to be loaded.
            kwargs (additional keyword arguments, `optional`):
                Will be passed to the Tokenizer ``__init__()`` method. Can be used to set special tokens like
                ``bos_token``, ``eos_token``, ``unk_token``, ``sep_token``, ``pad_token``, ``cls_token``,
                ``mask_token``, ``additional_special_tokens``. See parameters in the ``__init__()`` for more details.

        Examples::

            >>> from transformers import AutoTokenizer

            >>> # Download vocabulary from huggingface.co and cache.
            >>> tokenizer = AutoTokenizer.from_pretrained('bert-base-uncased')

            >>> # Download vocabulary from huggingface.co (user-uploaded) and cache.
            >>> tokenizer = AutoTokenizer.from_pretrained('dbmdz/bert-base-german-cased')

            >>> # If vocabulary files are in a directory (e.g. tokenizer was saved using `save_pretrained('./test/saved_model/')`)
            >>> tokenizer = AutoTokenizer.from_pretrained('./test/bert_saved_model/')

        """

~~~

#### 6. bash

~~~
cd /testbed; grep -rnE "CONFIG_MAPPING|_MAPPING_NAMES|config_class_to_model_type|tokenizer_class_from_name|feature_extractor_class_from_name|CONFIG_TO_TYPE|_model_mapping|TOKENIZER_MAPPING|FEATURE_EXTRACTOR_MAPPING|_reverse_config" src utils tests examples templates docs --include=*.py --include=*.rst --include=*.md* | grep -vE "auto/(modeling|__init__)|import |dummy_" ; grep -rnE "MODEL[A-Z_0-9]*_MAPPING" src --include=*.py | grep -vE "models/auto/|dummy_|^src/transformers/__init__"
~~~

**Result 6**

~~~
exit code 0, 0.9s
src/transformers/models/auto/auto_factory.py:370:    _model_mapping = None
src/transformers/models/auto/auto_factory.py:381:        if type(config) in cls._model_mapping.keys():
src/transformers/models/auto/auto_factory.py:382:            model_class = _get_model_class(config, cls._model_mapping)
src/transformers/models/auto/auto_factory.py:387:            f"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}."
src/transformers/models/auto/auto_factory.py:417:        elif type(config) in cls._model_mapping.keys():
src/transformers/models/auto/auto_factory.py:418:            model_class = _get_model_class(config, cls._model_mapping)
src/transformers/models/auto/auto_factory.py:422:            f"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}."
src/transformers/models/auto/auto_factory.py:439:    model_mapping = cls._model_mapping
src/transformers/models/auto/auto_factory.py:451:    from_config = replace_list_option_in_docstrings(model_mapping._model_mapping, use_model_types=False)(from_config)
src/transformers/models/auto/auto_factory.py:467:    from_pretrained = replace_list_option_in_docstrings(model_mapping._model_mapping)(from_pretrained)
src/transformers/models/auto/auto_factory.py:508:        self._reverse_config_mapping = {v: k for k, v in config_mapping.items()}
src/transformers/models/auto/auto_factory.py:509:        self._model_mapping = model_mapping
src/transformers/models/auto/auto_factory.py:513:        model_type = self._reverse_config_mapping[key.__name__]
src/transformers/models/auto/auto_factory.py:514:        if model_type not in self._model_mapping:
src/transformers/models/auto/auto_factory.py:516:        model_name = self._model_mapping[model_type]
src/transformers/models/auto/auto_factory.py:529:            if key in self._model_mapping.keys()
src/transformers/models/auto/auto_factory.py:544:            for key, name in self._model_mapping.items()
src/transformers/models/auto/auto_factory.py:552:                self._load_attr_from_module(key, self._model_mapping[key]),
src/transformers/models/auto/auto_factory.py:554:            for key in self._model_mapping.keys()
src/transformers/models/auto/auto_factory.py:559:        return iter(self._model_mapping.keys())
src/transformers/models/auto/auto_factory.py:562:        if not hasattr(item, "__name__") or item.__name__ not in self._reverse_config_mapping:
src/transformers/models/auto/auto_factory.py:564:        model_type = self._reverse_config_mapping[item.__name__]
src/transformers/models/auto/auto_factory.py:565:        return model_type in self._model_mapping
src/transformers/models/auto/tokenization_auto.py:37:    CONFIG_MAPPING_NAMES,
src/transformers/models/auto/tokenization_auto.py:39:    config_class_to_model_type,
src/transformers/models/auto/tokenization_auto.py:50:    TOKENIZER_MAPPING_NAMES: OrderedDict[str, Tuple[Optional[str], Optional[str]]] = OrderedDict()
src/transformers/models/auto/tokenization_auto.py:52:    TOKENIZER_MAPPING_NAMES = OrderedDict(
src/transformers/models/auto/tokenization_auto.py:223:TOKENIZER_MAPPING = _LazyAutoMapping(CONFIG_MAPPING_NAMES, TOKENIZER_MAPPING_NAMES)
src/transformers/models/auto/tokenization_auto.py:225:CONFIG_TO_TYPE = {v: k for k, v in CONFIG_MAPPING_NAMES.items()}
src/transformers/models/auto/tokenization_auto.py:228:def tokenizer_class_from_name(class_name: str):
src/transformers/models/auto/tokenization_auto.py:232:    for module_name, tokenizers in TOKENIZER_MAPPING_NAMES.items():
src/transformers/models/auto/tokenization_auto.py:356:    @replace_list_option_in_docstrings(TOKENIZER_MAPPING_NAMES)
src/transformers/models/auto/tokenization_auto.py:435:            tokenizer_class_tuple = TOKENIZER_MAPPING_NAMES.get(tokenizer_type, None)
src/transformers/models/auto/tokenization_auto.py:440:                    f"{', '.join(c for c in TOKENIZER_MAPPING_NAMES.keys())}."
src/transformers/models/auto/tokenization_auto.py:446:                tokenizer_class = tokenizer_class_from_name(tokenizer_fast_class_name)
src/transformers/models/auto/tokenization_auto.py:449:                tokenizer_class = tokenizer_class_from_name(tokenizer_class_name)
src/transformers/models/auto/tokenization_auto.py:471:                tokenizer_class = tokenizer_class_from_name(tokenizer_class_candidate)
src/transformers/models/auto/tokenization_auto.py:474:                tokenizer_class = tokenizer_class_from_name(tokenizer_class_candidate)
src/transformers/models/auto/tokenization_auto.py:494:        model_type = config_class_to_model_type(type(config).__name__)
src/transformers/models/auto/tokenization_auto.py:496:            tokenizer_class_py, tokenizer_class_fast = TOKENIZER_MAPPING[type(config)]
src/transformers/models/auto/tokenization_auto.py:510:            f"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}."
src/transformers/models/auto/configuration_auto.py:26:CONFIG_MAPPING_NAMES = OrderedDict(
src/transformers/models/auto/configuration_auto.py:102:CONFIG_ARCHIVE_MAP_MAPPING_NAMES = OrderedDict(
src/transformers/models/auto/configuration_auto.py:263:def config_class_to_model_type(config):
src/transformers/models/auto/configuration_auto.py:265:    for key, cls in CONFIG_MAPPING_NAMES.items():
src/transformers/models/auto/configuration_auto.py:305:CONFIG_MAPPING = _LazyConfigMapping(CONFIG_MAPPING_NAMES)
src/transformers/models/auto/configuration_auto.py:364:ALL_PRETRAINED_CONFIG_ARCHIVE_MAP = _LazyLoadAllMappings(CONFIG_ARCHIVE_MAP_MAPPING_NAMES)
src/transformers/models/auto/configuration_auto.py:379:                model_type: f":class:`~transformers.{config}`" for model_type, config in CONFIG_MAPPING_NAMES.items()
src/transformers/models/auto/configuration_auto.py:393:            CONFIG_MAPPING_NAMES[config]: _get_class_name(clas)
src/transformers/models/auto/configuration_auto.py:395:            if config in CONFIG_MAPPING_NAMES
src/transformers/models/auto/configura
...[16308 characters omitted]...
ormers/utils/fx.py:55:        "causal-lm": MODEL_FOR_CAUSAL_LM_MAPPING,
src/transformers/utils/fx.py:56:        "seq2seq-lm": MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/utils/fx.py:57:        "multiple-choice": MODEL_FOR_MULTIPLE_CHOICE_MAPPING,
src/transformers/utils/fx.py:58:        "question-answering": MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/utils/fx.py:59:        "sequence-classification": MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/utils/fx.py:60:        "token-classification": MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/utils/fx.py:61:        "image-classification": MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING,
src/transformers/utils/fx.py:279:            if model_class in get_values(MODEL_FOR_MULTIPLE_CHOICE_MAPPING):
src/transformers/utils/fx.py:281:            elif model_class in get_values(MODEL_FOR_QUESTION_ANSWERING_MAPPING):
src/transformers/utils/fx.py:285:                *get_values(MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING),
src/transformers/utils/fx.py:286:                *get_values(MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING),
src/transformers/utils/fx.py:287:                *get_values(MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING),
src/transformers/utils/fx.py:291:                *get_values(MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING),
src/transformers/utils/fx.py:292:                *get_values(MODEL_FOR_CAUSAL_LM_MAPPING),
src/transformers/utils/fx.py:293:                *get_values(MODEL_FOR_MASKED_LM_MAPPING),
src/transformers/utils/fx.py:294:                *get_values(MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING),
src/transformers/utils/fx.py:298:            elif model_class in get_values(MODEL_FOR_PRETRAINING_MAPPING):
src/transformers/pipelines/image_segmentation.py:21:    from ..models.auto.modeling_auto import MODEL_FOR_IMAGE_SEGMENTATION_MAPPING
src/transformers/pipelines/image_segmentation.py:50:        self.check_model_type(MODEL_FOR_IMAGE_SEGMENTATION_MAPPING)
src/transformers/pipelines/text_classification.py:10:    from ..models.auto.modeling_tf_auto import TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/pipelines/text_classification.py:13:    from ..models.auto.modeling_auto import MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/pipelines/text_classification.py:71:            TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/pipelines/text_classification.py:73:            else MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/pipelines/__init__.py:67:        TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/pipelines/__init__.py:68:        TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/pipelines/__init__.py:69:        TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/pipelines/__init__.py:70:        TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/pipelines/__init__.py:71:        TF_MODEL_WITH_LM_HEAD_MAPPING,
src/transformers/pipelines/__init__.py:85:        MODEL_FOR_MASKED_LM_MAPPING,
src/transformers/pipelines/__init__.py:86:        MODEL_FOR_QUESTION_ANSWERING_MAPPING,
src/transformers/pipelines/__init__.py:87:        MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
src/transformers/pipelines/__init__.py:88:        MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
src/transformers/pipelines/__init__.py:89:        MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING,
src/transformers/pipelines/__init__.py:90:        MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
src/transformers/pipelines/table_question_answering.py:12:    from ..models.auto.modeling_auto import MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING
src/transformers/pipelines/table_question_answering.py:89:        self.check_model_type(MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING)
src/transformers/pipelines/text_generation.py:3:from transformers import MODEL_FOR_CAUSAL_LM_MAPPING, TF_MODEL_FOR_CAUSAL_LM_MAPPING
src/transformers/pipelines/text_generation.py:46:            TF_MODEL_FOR_CAUSAL_LM_MAPPING if self.framework == "tf" else MODEL_FOR_CAUSAL_LM_MAPPING
src/transformers/pipelines/token_classification.py:12:    from ..models.auto.modeling_tf_auto import TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/pipelines/token_classification.py:15:    from ..models.auto.modeling_auto import MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/pipelines/token_classification.py:102:            TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/pipelines/token_classification.py:104:            else MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/pipelines/question_answering.py:21:    from ..models.auto.modeling_tf_auto import TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/pipelines/question_answering.py:26:    from ..models.auto.modeling_auto import MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/pipelines/question_answering.py:137:            TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING if self.framework == "tf" else MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/pipelines/automatic_speech_recognition.py:30:    from ..models.auto.modeling_auto import MODEL_FOR_CTC_MAPPING, MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING
src/transformers/pipelines/automatic_speech_recognition.py:109:        self.check_model_type(MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.items() + MODEL_FOR_CTC_MAPPING.items())
src/transformers/pipelines/automatic_speech_recognition.py:159:        if model_class in MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING.values():
src/transformers/pipelines/automatic_speech_recognition.py:169:        elif model_class in MODEL_FOR_CTC_MAPPING.values():
src/transformers/pipelines/object_detection.py:17:    from ..models.auto.modeling_auto import MODEL_FOR_OBJECT_DETECTION_MAPPING
src/transformers/pipelines/object_detection.py:46:        self.check_model_type(MODEL_FOR_OBJECT_DETECTION_MAPPING)
src/transformers/pipelines/image_classification.py:15:    from ..models.auto.modeling_auto import MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING
src/transformers/pipelines/image_classification.py:40:        self.check_model_type(MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING)
src/transformers/pipelines/text2text_generation.py:12:    from ..models.auto.modeling_tf_auto import TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/pipelines/text2text_generation.py:15:    from ..models.auto.modeling_auto import MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/pipelines/text2text_generation.py:49:            TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/pipelines/text2text_generation.py:51:            else MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/pipelines/audio_classification.py:25:    from ..models.auto.modeling_auto import MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING
src/transformers/pipelines/audio_classification.py:88:        self.check_model_type(MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING)
src/transformers/modelcard.py:45:    MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:46:    MODEL_FOR_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:47:    MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:48:    MODEL_FOR_IMAGE_SEGMENTATION_MAPPING_NAMES,
src/transformers/modelcard.py:49:    MODEL_FOR_MASKED_LM_MAPPING_NAMES,
src/transformers/modelcard.py:50:    MODEL_FOR_OBJECT_DETECTION_MAPPING_NAMES,
src/transformers/modelcard.py:51:    MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:52:    MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:53:    MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:54:    MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:55:    MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:62:    "text-generation": MODEL_FOR_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:63:    "image-classification": MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:64:    "image-segmentation": MODEL_FOR_IMAGE_SEGMENTATION_MAPPING_NAMES,
src/transformers/modelcard.py:65:    "fill-mask": MODEL_FOR_MASKED_LM_MAPPING_NAMES,
src/transformers/modelcard.py:66:    "object-detection": MODEL_FOR_OBJECT_DETECTION_MAPPING_NAMES,
src/transformers/modelcard.py:67:    "question-answering": MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:68:    "text2text-generation": MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:69:    "text-classification": MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:70:    "table-question-answering": MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:71:    "token-classification": MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:72:    "audio-classification": MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING_NAMES,
src/transformers/tokenization_utils_fast.py:67:MODEL_TO_TRAINER_MAPPING = {
src/transformers/tokenization_utils_fast.py:676:        trainer_class = MODEL_TO_TRAINER_MAPPING[tokenizer_json["model"]["type"]]
src/transformers/data/datasets/squad.py:26:from ...models.auto.modeling_auto import MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/data/datasets/squad.py:34:MODEL_CONFIG_CLASSES = list(MODEL_FOR_QUESTION_ANSWERING_MAPPING.keys())
src/transformers/benchmark/benchmark.py:26:from ..models.auto.modeling_auto import MODEL_MAPPING, MODEL_WITH_LM_HEAD_MAPPING
src/transformers/benchmark/benchmark.py:103:            model = MODEL_MAPPING[config.__class__](config)
src/transformers/benchmark/benchmark.py:158:            model = MODEL_WITH_LM_HEAD_MAPPING[config.__class__](config)
src/transformers/benchmark/benchmark_tf.py:28:from ..models.auto.modeling_tf_auto import TF_MODEL_MAPPING, TF_MODEL_WITH_LM_HEAD_MAPPING
src/transformers/benchmark/benchmark_tf.py:147:            model = TF_MODEL_MAPPING[config.__class__](config)
src/transformers/benchmark/benchmark_tf.py:191:            model = TF_MODEL_WITH_LM_HEAD_MAPPING[config.__class__](config)

~~~

#### 7. bash

~~~
cd /testbed; cat tests/test_tokenization_auto.py | sed -n 15,70p; sed -n '/get_tokenizer_config/,$p' tests/test_tokenization_auto.py; cat tests/test_configuration_auto.py tests/test_feature_extraction_auto.py | grep -v "^#"; sed -n 270,420p tests/test_modeling_auto.py; sed -n 15,75p tests/test_modeling_tf_auto.py; tail -30 tests/test_modeling_tf_auto.py; sed -n 60,140p tests/test_modeling_bert.py; ls tests/fixtures ~/.cache/huggingface/transformers | head -50
~~~

**Result 7**

~~~
exit code 0, 1.3s

import os
import shutil
import tempfile
import unittest

import pytest

from transformers import (
    BERT_PRETRAINED_CONFIG_ARCHIVE_MAP,
    GPT2_PRETRAINED_CONFIG_ARCHIVE_MAP,
    AutoTokenizer,
    BertTokenizer,
    BertTokenizerFast,
    CTRLTokenizer,
    GPT2Tokenizer,
    GPT2TokenizerFast,
    PreTrainedTokenizerFast,
    RobertaTokenizer,
    RobertaTokenizerFast,
)
from transformers.models.auto.configuration_auto import AutoConfig
from transformers.models.auto.tokenization_auto import (
    TOKENIZER_MAPPING,
    get_tokenizer_config,
    tokenizer_class_from_name,
)
from transformers.models.roberta.configuration_roberta import RobertaConfig
from transformers.testing_utils import (
    DUMMY_DIFF_TOKENIZER_IDENTIFIER,
    DUMMY_UNKNOWN_IDENTIFIER,
    SMALL_MODEL_IDENTIFIER,
    require_tokenizers,
    slow,
)


class AutoTokenizerTest(unittest.TestCase):
    @slow
    def test_tokenizer_from_pretrained(self):
        for model_name in (x for x in BERT_PRETRAINED_CONFIG_ARCHIVE_MAP.keys() if "japanese" not in x):
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            self.assertIsNotNone(tokenizer)
            self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
            self.assertGreater(len(tokenizer), 0)

        for model_name in GPT2_PRETRAINED_CONFIG_ARCHIVE_MAP.keys():
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            self.assertIsNotNone(tokenizer)
            self.assertIsInstance(tokenizer, (GPT2Tokenizer, GPT2TokenizerFast))
            self.assertGreater(len(tokenizer), 0)

    def test_tokenizer_from_pretrained_identifier(self):
        tokenizer = AutoTokenizer.from_pretrained(SMALL_MODEL_IDENTIFIER)
        self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
        self.assertEqual(tokenizer.vocab_size, 12)
    get_tokenizer_config,
    tokenizer_class_from_name,
)
from transformers.models.roberta.configuration_roberta import RobertaConfig
from transformers.testing_utils import (
    DUMMY_DIFF_TOKENIZER_IDENTIFIER,
    DUMMY_UNKNOWN_IDENTIFIER,
    SMALL_MODEL_IDENTIFIER,
    require_tokenizers,
    slow,
)


class AutoTokenizerTest(unittest.TestCase):
    @slow
    def test_tokenizer_from_pretrained(self):
        for model_name in (x for x in BERT_PRETRAINED_CONFIG_ARCHIVE_MAP.keys() if "japanese" not in x):
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            self.assertIsNotNone(tokenizer)
            self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
            self.assertGreater(len(tokenizer), 0)

        for model_name in GPT2_PRETRAINED_CONFIG_ARCHIVE_MAP.keys():
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            self.assertIsNotNone(tokenizer)
            self.assertIsInstance(tokenizer, (GPT2Tokenizer, GPT2TokenizerFast))
            self.assertGreater(len(tokenizer), 0)

    def test_tokenizer_from_pretrained_identifier(self):
        tokenizer = AutoTokenizer.from_pretrained(SMALL_MODEL_IDENTIFIER)
        self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
        self.assertEqual(tokenizer.vocab_size, 12)

    def test_tokenizer_from_model_type(self):
        tokenizer = AutoTokenizer.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER)
        self.assertIsInstance(tokenizer, (RobertaTokenizer, RobertaTokenizerFast))
        self.assertEqual(tokenizer.vocab_size, 20)

    def test_tokenizer_from_tokenizer_class(self):
        config = AutoConfig.from_pretrained(DUMMY_DIFF_TOKENIZER_IDENTIFIER)
        self.assertIsInstance(config, RobertaConfig)
        # Check that tokenizer_type ≠ model_type
        tokenizer = AutoTokenizer.from_pretrained(DUMMY_DIFF_TOKENIZER_IDENTIFIER, config=config)
        self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
        self.assertEqual(tokenizer.vocab_size, 12)

    def test_tokenizer_from_type(self):
        with tempfile.TemporaryDirectory() as tmp_dir:
            shutil.copy("./tests/fixtures/vocab.txt", os.path.join(tmp_dir, "vocab.txt"))

            tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type="bert", use_fast=False)
            self.assertIsInstance(tokenizer, BertTokenizer)

        with tempfile.TemporaryDirectory() as tmp_dir:
            shutil.copy("./tests/fixtures/vocab.json", os.path.join(tmp_dir, "vocab.json"))
            shutil.copy("./tests/fixtures/merges.txt", os.path.join(tmp_dir, "merges.txt"))

            tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type="gpt2", use_fast=False)
            self.assertIsInstance(tokenizer, GPT2Tokenizer)

    @require_tokenizers
    def test_tokenizer_from_type_fast(self):
        with tempfile.TemporaryDirectory() as tmp_dir:
            shutil.copy("./tests/fixtures/vocab.txt", os.path.join(tmp_dir, "vocab.txt"))

            tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type="bert")
            self.assertIsInstance(tokenizer, BertTokenizerFast)

        with tempfile.TemporaryDirectory() as tmp_dir:
            shutil.copy("./tests/fixtures/vocab.json", os.path.join(tmp_dir, "vocab.json"))
            shutil.copy("./tests/fixtures/merges.txt", os.path.join(tmp_dir, "merges.txt"))

            tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type="gpt2")
            self.assertIsInstance(tokenizer, GPT2TokenizerFast)

    def test_tokenizer_from_type_incorrect_name(self):
        with pytest.raises(ValueError):
            AutoTokenizer.from_pretrained("./", tokenizer_type="xxx")

    @require_tokenizers
    def test_tokenizer_identifier_with_correct_config(self):
        for tokenizer_class in [BertTokenizer, BertTokenizerFast, AutoTokenizer]:
            tokenizer = tokenizer_class.from_pretrained("wietsedv/bert-base-dutch-cased")
            self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))

            if isinstance(tokenizer, BertTokenizer):
                self.assertEqual(token
...[9012 characters omitted]...
Model.from_config(config)
        self.assertIsInstance(model, FunnelBaseModel)

        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir)
            model = AutoModel.from_pretrained(tmp_dir)
            self.assertIsInstance(model, FunnelBaseModel)

    def test_parents_and_children_in_mappings(self):
        # Test that the children are placed before the parents in the mappings, as the `instanceof` will be triggered
        # by the parents and will return the wrong configuration type when using auto models

        mappings = (
            MODEL_MAPPING,
            MODEL_FOR_PRETRAINING_MAPPING,
            MODEL_FOR_QUESTION_ANSWERING_MAPPING,
            MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING,
            MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
            MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
            MODEL_WITH_LM_HEAD_MAPPING,
            MODEL_FOR_CAUSAL_LM_MAPPING,
            MODEL_FOR_MASKED_LM_MAPPING,
            MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
        )

        for mapping in mappings:
            mapping = tuple(mapping.items())
            for index, (child_config, child_model) in enumerate(mapping[1:]):
                for parent_config, parent_model in mapping[: index + 1]:
                    assert not issubclass(
                        child_config, parent_config
                    ), f"{child_config.__name__} is child of {parent_config.__name__}"

                    # Tuplify child_model and parent_model since some of them could be tuples.
                    if not isinstance(child_model, (list, tuple)):
                        child_model = (child_model,)
                    if not isinstance(parent_model, (list, tuple)):
                        parent_model = (parent_model,)

                    for child, parent in [(a, b) for a in child_model for b in parent_model]:
                        assert not issubclass(child, parent), f"{child.__name__} is child of {parent.__name__}"

    def test_from_pretrained_dynamic_model(self):
        config = BertConfig(
            vocab_size=99, hidden_size=32, num_hidden_layers=5, num_attention_heads=4, intermediate_size=37
        )
        config.auto_map = {"AutoModel": "modeling.FakeModel"}
        model = FakeModel(config)

        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir)
            with open(os.path.join(tmp_dir, "modeling.py"), "w") as f:
                f.write(FAKE_MODEL_CODE)

            new_model = AutoModel.from_pretrained(tmp_dir, trust_remote_code=True)
            for p1, p2 in zip(model.parameters(), new_model.parameters()):
                self.assertTrue(torch.equal(p1, p2))

import copy
import tempfile
import unittest

from transformers import is_tf_available
from transformers.testing_utils import DUMMY_UNKNOWN_IDENTIFIER, SMALL_MODEL_IDENTIFIER, require_tf, slow


if is_tf_available():
    from transformers import (
        AutoConfig,
        BertConfig,
        GPT2Config,
        T5Config,
        TFAutoModel,
        TFAutoModelForCausalLM,
        TFAutoModelForMaskedLM,
        TFAutoModelForPreTraining,
        TFAutoModelForQuestionAnswering,
        TFAutoModelForSeq2SeqLM,
        TFAutoModelForSequenceClassification,
        TFAutoModelWithLMHead,
        TFBertForMaskedLM,
        TFBertForPreTraining,
        TFBertForQuestionAnswering,
        TFBertForSequenceClassification,
        TFBertModel,
        TFFunnelBaseModel,
        TFFunnelModel,
        TFGPT2LMHeadModel,
        TFRobertaForMaskedLM,
        TFT5ForConditionalGeneration,
    )
    from transformers.models.auto.modeling_tf_auto import (
        TF_MODEL_FOR_CAUSAL_LM_MAPPING,
        TF_MODEL_FOR_MASKED_LM_MAPPING,
        TF_MODEL_FOR_PRETRAINING_MAPPING,
        TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING,
        TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
        TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
        TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
        TF_MODEL_MAPPING,
        TF_MODEL_WITH_LM_HEAD_MAPPING,
    )
    from transformers.models.bert.modeling_tf_bert import TF_BERT_PRETRAINED_MODEL_ARCHIVE_LIST
    from transformers.models.gpt2.modeling_tf_gpt2 import TF_GPT2_PRETRAINED_MODEL_ARCHIVE_LIST
    from transformers.models.t5.modeling_tf_t5 import TF_T5_PRETRAINED_MODEL_ARCHIVE_LIST


@require_tf
class TFAutoModelTest(unittest.TestCase):
    @slow
    def test_model_from_pretrained(self):
        import h5py

        self.assertTrue(h5py.version.hdf5_version.startswith("1.10"))

        # for model_name in TF_BERT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
        for model_name in ["bert-base-uncased"]:
            config = AutoConfig.from_pretrained(model_name)
    def test_parents_and_children_in_mappings(self):
        # Test that the children are placed before the parents in the mappings, as the `instanceof` will be triggered
        # by the parents and will return the wrong configuration type when using auto models
        mappings = (
            TF_MODEL_MAPPING,
            TF_MODEL_FOR_PRETRAINING_MAPPING,
            TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING,
            TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING,
            TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING,
            TF_MODEL_WITH_LM_HEAD_MAPPING,
            TF_MODEL_FOR_CAUSAL_LM_MAPPING,
            TF_MODEL_FOR_MASKED_LM_MAPPING,
            TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING,
        )

        for mapping in mappings:
            mapping = tuple(mapping.items())
            for index, (child_config, child_model) in enumerate(mapping[1:]):
                for parent_config, parent_model in mapping[: index + 1]:
                    with self.subTest(msg=f"Testing if {child_config.__name__} is child of {parent_config.__name__}"):
                        self.assertFalse(issubclass(child_config, parent_config))

                    # Tuplify child_model and parent_model since some of them could be tuples.
                    if not isinstance(child_model, (list, tuple)):
                        child_model = (child_model,)
                    if not isinstance(parent_model, (list, tuple)):
                        parent_model = (parent_model,)

                    for child, parent in [(a, b) for a in child_model for b in parent_model]:
                        assert not issubclass(child, parent), f"{child.__name__} is child of {parent.__name__}"
        intermediate_size=37,
        hidden_act="gelu",
        hidden_dropout_prob=0.1,
        attention_probs_dropout_prob=0.1,
        max_position_embeddings=512,
        type_vocab_size=16,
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
        self.use_token_type_ids = use_token_type_ids
        self.use_labels = use_labels
        self.vocab_size = vocab_size
        self.hidden_size = hidden_size
        self.num_hidden_layers = num_hidden_layers
        self.num_attention_heads = num_attention_heads
        self.intermediate_size = intermediate_size
        self.hidden_act = hidden_act
        self.hidden_dropout_prob = hidden_dropout_prob
        self.attention_probs_dropout_prob = attention_probs_dropout_prob
        self.max_position_embeddings = max_position_embeddings
        self.type_vocab_size = type_vocab_size
        self.type_sequence_label_size = type_sequence_label_size
        self.initializer_range = initializer_range
        self.num_labels = num_labels
        self.num_choices = num_choices
        self.scope = scope

    def prepare_config_and_inputs(self):
        input_ids = ids_tensor([self.batch_size, self.seq_length], self.vocab_size)

        input_mask = None
        if self.use_input_mask:
            input_mask = random_attention_mask([self.batch_size, self.seq_length])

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

        config = self.get_config()

        return config, input_ids, token_type_ids, input_mask, sequence_labels, token_labels, choice_labels

    def get_config(self):
        """
        Returns a tiny configuration by default.
        """
        return BertConfig(
            vocab_size=self.vocab_size,
            hidden_size=self.hidden_size,
            num_hidden_layers=self.num_hidden_layers,
            num_attention_heads=self.num_attention_heads,
            intermediate_size=self.intermediate_size,
            hidden_act=self.hidden_act,
            hidden_dropout_prob=self.hidden_dropout_prob,
            attention_probs_dropout_prob=self.attention_probs_dropout_prob,
            max_position_embeddings=self.max_position_embeddings,
            type_vocab_size=self.type_vocab_size,
            is_decoder=False,
            initializer_range=self.initializer_range,
        )

    def prepare_config_and_inputs_for_decoder(self):
        (
            config,
            input_ids,
/usr/bin/ls: cannot access '/root/.cache/huggingface/transformers': No such file or directory
tests/fixtures:
dummy-config.json
dummy_feature_extractor_config.json
empty.txt
input.txt
merges.txt
preprocessor_config.json
sample_text.txt
sample_text_no_unicode.txt
spiece.model
test_sentencepiece.model
test_sentencepiece_bpe.model
test_sentencepiece_no_bos.model
tests_samples
vocab.json
vocab.txt

~~~

#### 8. bash

~~~
cd /testbed; sed -n 1640,1800p src/transformers/tokenization_utils_base.py; grep -n "slow_tokenizer_class" -r src/transformers/*.py; grep -n "_auto_class\|_from_auto" -r src/transformers/*.py; git log -3 --format=%h -- tests/test_configuration_auto.py; grep -n "auto\b" docs/source/index.rst docs/source/_toctree* | head; head -40 docs/source/add_new_model.rst
~~~

**Result 8**

~~~
exit code 0, 1.5s
                    "supported for this tokenizer. Use a model identifier or the path to a directory instead."
                )
            warnings.warn(
                f"Calling {cls.__name__}.from_pretrained() with the path to a single file or url is deprecated and "
                "won't be possible anymore in v5. Use a model identifier or the path to a directory instead.",
                FutureWarning,
            )
            file_id = list(cls.vocab_files_names.keys())[0]
            vocab_files[file_id] = pretrained_model_name_or_path
        else:
            # At this point pretrained_model_name_or_path is either a directory or a model identifier name
            fast_tokenizer_file = get_fast_tokenizer_file(
                pretrained_model_name_or_path,
                revision=revision,
                use_auth_token=use_auth_token,
                local_files_only=local_files_only,
            )
            additional_files_names = {
                "added_tokens_file": ADDED_TOKENS_FILE,
                "special_tokens_map_file": SPECIAL_TOKENS_MAP_FILE,
                "tokenizer_config_file": TOKENIZER_CONFIG_FILE,
                "tokenizer_file": fast_tokenizer_file,
            }
            # Look for the tokenizer files
            for file_id, file_name in {**cls.vocab_files_names, **additional_files_names}.items():
                if os.path.isdir(pretrained_model_name_or_path):
                    if subfolder is not None:
                        full_file_name = os.path.join(pretrained_model_name_or_path, subfolder, file_name)
                    else:
                        full_file_name = os.path.join(pretrained_model_name_or_path, file_name)
                    if not os.path.exists(full_file_name):
                        logger.info(f"Didn't find file {full_file_name}. We won't load it.")
                        full_file_name = None
                else:
                    full_file_name = hf_bucket_url(
                        pretrained_model_name_or_path,
                        filename=file_name,
                        subfolder=subfolder,
                        revision=revision,
                        mirror=None,
                    )

                vocab_files[file_id] = full_file_name

        # Get files from url, cache, or disk depending on the case
        resolved_vocab_files = {}
        unresolved_files = []
        for file_id, file_path in vocab_files.items():
            if file_path is None:
                resolved_vocab_files[file_id] = None
            else:
                try:
                    resolved_vocab_files[file_id] = cached_path(
                        file_path,
                        cache_dir=cache_dir,
                        force_download=force_download,
                        proxies=proxies,
                        resume_download=resume_download,
                        local_files_only=local_files_only,
                        use_auth_token=use_auth_token,
                        user_agent=user_agent,
                    )

                except FileNotFoundError as error:
                    if local_files_only:
                        unresolved_files.append(file_id)
                    else:
                        raise error

                except requests.exceptions.HTTPError as err:
                    if "404 Client Error" in str(err):
                        logger.debug(err)
                        resolved_vocab_files[file_id] = None
                    else:
                        raise err

        if len(unresolved_files) > 0:
            logger.info(
                f"Can't load following files from cache: {unresolved_files} and cannot check if these "
                "files are necessary for the tokenizer to operate."
            )

        if all(full_file_name is None for full_file_name in resolved_vocab_files.values()):
            msg = (
                f"Can't load tokenizer for '{pretrained_model_name_or_path}'. Make sure that:\n\n"
                f"- '{pretrained_model_name_or_path}' is a correct model identifier listed on 'https://huggingface.co/models'\n"
                f"  (make sure '{pretrained_model_name_or_path}' is not a path to a local directory with something else, in that case)\n\n"
                f"- or '{pretrained_model_name_or_path}' is the correct path to a directory containing relevant tokenizer files\n\n"
            )

            if revision is not None:
                msg += f"- or '{revision}' is a valid git identifier (branch name, a tag name, or a commit id) that exists for this model name as listed on its model page on 'https://huggingface.co/models'\n\n"

            raise EnvironmentError(msg)

        for file_id, file_path in vocab_files.items():
            if file_id not in resolved_vocab_files:
                continue

            if file_path == resolved_vocab_files[file_id]:
                logger.info(f"loading file {file_path}")
            else:
                logger.info(f"loading file {file_path} from cache at {resolved_vocab_files[file_id]}")

        return cls._from_pretrained(
            resolved_vocab_files,
            pretrained_model_name_or_path,
            init_configuration,
            *init_inputs,
            use_auth_token=use_auth_token,
            **kwargs,
        )

    @classmethod
    def _from_pretrained(
        cls,
        resolved_vocab_files,
        pretrained_model_name_or_path,
        init_configuration,
        *init_inputs,
        use_auth_token=None,
        **kwargs
    ):
        # We instantiate fast tokenizers based on a slow tokenizer if we don't have access to the tokenizer.json
        # file or if `from_slow` is set to True.
        from_slow = kwargs.get("from_slow", False)
        has_tokenizer_file = resolved_vocab_files.get("tokenizer_file", None) is not None
        if (from_slow or not has_tokenizer_file) and cls.slow_tokenizer_class is not None:
            slow_tokenizer = (cls.slow_tokenizer_class)._from_pretrained(
                copy.deepcopy(resolved_vocab_files),
                pretrained_model_name_or_path,
                copy.deepcopy(init_configuration),
                *init_inputs,
                **(copy.deepcopy(kwargs)),
            )
        else:
            slow_tokenizer = None

        # Prepare tokenizer initialization kwargs
        # Did we saved some inputs and kwargs to reload ?
        tokenizer_config_file = resolved_vocab_files.pop("tokenizer_config_file", None)
        if tokenizer_config_file is not None:
            with open(tokenizer_config_file, encoding="utf-8") as tokenizer_config_handle:
                init_kwargs = json.load(tokenizer_config_handle)
            # First attempt. We get tokenizer_class from tokenizer_config to check mismatch between tokenizers.
            config_tokenizer_class = init_kwargs.get("tokenizer_class")
            init_kwargs.pop("tokenizer_class", None)
            saved_init_inputs = init_kwargs.pop("init_inputs", ())
            if not init_inputs:
                init_inputs = saved_init_inputs
        else:
            config_tokenizer_class = None
            init_kwargs = init_configuration

        if config_tokenizer_class is None:
            from .models.auto.configuration_auto import AutoConfig  # tests_ignore

            # Second attempt. If we have not yet found tokenizer_class, let's try to use the config.
            try:
                config = AutoConfig.from_pretrained(pretrained_model_name_or_path, use_auth_token=use_auth_token)
                config_tokenizer_class = config.tokenizer_class
src/transformers/tokenization_utils_base.py:1450:    slow_tokenizer_class = None
src/transformers/tokenization_utils_base.py:1767:        if (from_slow or not has_tokenizer_file) and cls.slow_tokenizer_class is not None:
src/transformers/tokenization_utils_base.py:1768:            slow_tokenizer = (cls.slow_tokenizer_class)._from_pretrained(
src/transformers/tokenization_utils_fast.py:89:    slow_tokenizer_class: PreTrainedTokenizer = None
src/transformers/tokenization_utils_fast.py:98:        if from_slow and slow_tokenizer is None and self.slow_tokenizer_class is None:
src/transformers/tokenization_utils_fast.py:112:        elif self.slow_tokenizer_class is not None:
src/transformers/tokenization_utils_fast.py:114:            slow_tokenizer = self.slow_tokenizer_class(*args, **kwargs)
src/transformers/tokenization_utils_fast.py:549:        if self.slow_tokenizer_class is None and legacy_format is True:
src/transformers/tokenization_utils_fast.py:557:            and self.slow_tokenizer_class is not None
src/transformers/configuration_utils.py:528:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/configuration_utils.py:530:        user_agent = {"file_type": "config", "from_auto_class": from_auto_class}
src/transformers/feature_extraction_utils.py:329:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/feature_extraction_utils.py:331:        user_agent = {"file_type": "feature extractor", "from_auto_class": from_auto_class}
src/transformers/modeling_flax_utils.py:265:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/modeling_flax_utils.py:267:        user_agent = {"file_type": "model", "framework": "flax", "from_auto_class": from_auto_class}
src/transformers/modeling_flax_utils.py:289:                _from_auto=from_auto_class,
src/transformers/modeling_tf_utils.py:1351:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/modeling_tf_utils.py:1353:        user_agent = {"file_type": "model", "framework": "tensorflow", "from_auto_class": from_auto_class}
src/transformers/modeling_tf_utils.py:1375:                _from_auto=from_auto_class,
src/transformers/modeling_utils.py:1230:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/modeling_utils.py:1237:        user_agent = {"file_type": "model", "framework": "pytorch", "from_auto_class": from_auto_class}
src/transformers/modeling_utils.py:1259:                _from_auto=from_auto_class,
src/transformers/tokenization_utils_base.py:1622:        from_auto_class = kwargs.pop("_from_auto", False)
src/transformers/tokenization_utils_base.py:1624:        user_agent = {"file_type": "tokenizer", "from_auto_class": from_auto_class, "is_fast": "Fast" in cls.__name__}
8d533e6ad
c89bdfbe7
13deb95a4
/usr/bin/grep: docs/source/_toctree*: No such file or directory
docs/source/index.rst:336:    This table is updated automatically from the auto modules with `make fix-copies`. Do not update manually!
docs/source/index.rst:560:    model_doc/auto
..
    Copyright 2020 The HuggingFace Team. All rights reserved.

    Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
    the License. You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
    an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the

How to add a model to 🤗 Transformers?
=======================================================================================================================

Adding a new model is often difficult and requires an in-depth knowledge of the 🤗 Transformers library and ideally also
of the model's original repository. At Hugging Face, we are trying to empower the community more and more to add models
independently. Thus, for some new models that the community wants to be added to 🤗 Transformers, we create a customized
*call-for-model-addition* that explains step-by-step how to add the requested model. With this
*call-for-model-addition*, we want to teach a motivated and experienced contributor of the community how to port a
model to 🤗 Transformers.

If this sounds like something you would be interested in, feel free to check out the currently open
“calls-for-model-addition” `here
<https://github.com/huggingface/transformers/tree/master/templates/adding_a_new_model/open_model_proposals/README.md>`__
and to contact us.

If selected, you will then work closely with one member of the Hugging Face team to integrate the model into 🤗
Transformers. By doing so, you will both gain a theoretical and deep practical understanding of the proposed model. But
more importantly, you will have made a major open-source contribution to 🤗 Transformers. Along the way, you will:

-  get insights into open-source best practices
-  understand the design principles of one of the most popular NLP libraries
-  learn how to do efficiently test large NLP models
-  learn how to integrate Python utilities like ``black``, ``isort``, ``make fix-copies`` into a library to always
   ensure clean and readable code

We are also more than happy if you want to add a model that cannot be found in the “calls-for-model-addition” folder.
The following sections explain in detail how to add a new model. It might also be very helpful to check out already
added models to see if those resemble the model you would like to add `here
<https://github.com/huggingface/transformers/pulls?q=is%3Apr+label%3A%22PR+for+Model+Addition%22+is%3Aclosed>`__.

~~~

#### 9. bash

~~~
cd /testbed; grep -rnE "CONFIG_MAPPING|_MAPPING_NAMES|config_class_to_model_type|tokenizer_class_from_name|feature_extractor_class_from_name|TOKENIZER_MAPPING|FEATURE_EXTRACTOR_MAPPING" src utils examples templates tests --include=*.py | grep -vE "auto/|dummy_|modelcard|import " | cut -c1-170 | grep -v "examples/.*MODEL_CONFIG" | head -70; echo ----; grep -rnE "(in|list\(|tuple\(|len\() ?(TF_|FLAX_)?(MODEL|CONFIG|TOKENIZER|FEATURE)[A-Z_0-9]*_MAPPING\b[^.\[]" src utils examples tests --include=*.py | head -40
~~~

**Result 9**

~~~
exit code 0, 0.9s
src/transformers/trainer.py:474:            if type(self.model).__name__ in MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES.values()
src/transformers/utils/fx.py:14:    CONFIG_MAPPING,
src/transformers/utils/fx.py:49:    model_config_class = CONFIG_MAPPING[model_name]
src/transformers/pipelines/__init__.py:474:    load_tokenizer = type(model_config) in TOKENIZER_MAPPING or model_config.tokenizer_class is not None
src/transformers/pipelines/__init__.py:475:    load_feature_extractor = type(model_config) in FEATURE_EXTRACTOR_MAPPING or feature_extractor is not None
src/transformers/tokenization_utils_base.py:1814:                    for pattern in TOKENIZER_MAPPING_NAMES.keys():
src/transformers/tokenization_utils_base.py:1820:                    config_tokenizer_class, config_tokenizer_class_fast = TOKENIZER_MAPPING_NAMES.get(
src/transformers/__init__.py:152:        "CONFIG_MAPPING",
src/transformers/__init__.py:153:        "FEATURE_EXTRACTOR_MAPPING",
src/transformers/__init__.py:155:        "TOKENIZER_MAPPING",
src/transformers/__init__.py:1993:        CONFIG_MAPPING,
src/transformers/__init__.py:1994:        FEATURE_EXTRACTOR_MAPPING,
src/transformers/__init__.py:1996:        TOKENIZER_MAPPING,
utils/check_table.py:91:    config_maping_names = transformers_module.models.auto.configuration_auto.CONFIG_MAPPING_NAMES
utils/check_table.py:186:    config_mapping = transformers_module.models.auto.configuration_auto.CONFIG_MAPPING
utils/check_table.py:203:    config_mapping = transformers_module.models.auto.configuration_auto.CONFIG_MAPPING
examples/research_projects/mlm_wwm/run_mlm_wwm.py:36:    CONFIG_MAPPING,
examples/research_projects/mlm_wwm/run_mlm_wwm.py:276:        config = CONFIG_MAPPING[model_args.model_type]()
examples/research_projects/jax-projects/model_parallel/run_clm_mp.py:44:    CONFIG_MAPPING,
examples/research_projects/jax-projects/model_parallel/run_clm_mp.py:304:        config = CONFIG_MAPPING[model_args.model_type]()
examples/research_projects/jax-projects/dataset-streaming/run_mlm_flax_stream.py:47:    CONFIG_MAPPING,
examples/research_projects/jax-projects/dataset-streaming/run_mlm_flax_stream.py:379:        config = CONFIG_MAPPING[model_args.model_type]()
examples/tensorflow/language-modeling/run_clm.py:44:    CONFIG_MAPPING,
examples/tensorflow/language-modeling/run_clm.py:347:        config = CONFIG_MAPPING[model_args.model_type]()
examples/tensorflow/language-modeling/run_mlm.py:46:    CONFIG_MAPPING,
examples/tensorflow/language-modeling/run_mlm.py:383:        config = CONFIG_MAPPING[model_args.model_type]()
examples/tensorflow/token-classification/run_ner.py:34:    CONFIG_MAPPING,
examples/tensorflow/token-classification/run_ner.py:331:        config = CONFIG_MAPPING[model_args.model_type]()
examples/flax/language-modeling/run_mlm_flax.py:46:    CONFIG_MAPPING,
examples/flax/language-modeling/run_mlm_flax.py:386:        config = CONFIG_MAPPING[model_args.model_type]()
examples/flax/language-modeling/run_clm_flax.py:48:    CONFIG_MAPPING,
examples/flax/language-modeling/run_clm_flax.py:359:        config = CONFIG_MAPPING[model_args.model_type]()
examples/flax/language-modeling/run_t5_mlm_flax.py:44:    CONFIG_MAPPING,
examples/flax/language-modeling/run_t5_mlm_flax.py:528:        config = CONFIG_MAPPING[model_args.model_type]()
examples/flax/vision/run_image_classification.py:47:    CONFIG_MAPPING,
examples/flax/vision/run_image_classification.py:265:        config = CONFIG_MAPPING[model_args.model_type]()
examples/flax/summarization/run_summarization_flax.py:47:    CONFIG_MAPPING,
examples/flax/summarization/run_summarization_flax.py:381:        config = CONFIG_MAPPING[model_args.model_type]()
examples/pytorch/multiple-choice/run_swag_no_trainer.py:40:    CONFIG_MAPPING,
examples/pytorch/multiple-choice/run_swag_no_trainer.py:330:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/language-modeling/run_clm.py:36:    CONFIG_MAPPING,
examples/pytorch/language-modeling/run_clm.py:322:        config = CONFIG_MAPPING[model_args.model_type]()
examples/pytorch/language-modeling/run_mlm.py:36:    CONFIG_MAPPING,
examples/pytorch/language-modeling/run_mlm.py:322:        config = CONFIG_MAPPING[model_args.model_type]()
examples/pytorch/language-modeling/run_clm_no_trainer.py:42:    CONFIG_MAPPING,
examples/pytorch/language-modeling/run_clm_no_trainer.py:307:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/language-modeling/run_mlm_no_trainer.py:42:    CONFIG_MAPPING,
examples/pytorch/language-modeling/run_mlm_no_trainer.py:312:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/token-classification/run_ner_no_trainer.py:38:    CONFIG_MAPPING,
examples/pytorch/token-classification/run_ner_no_trainer.py:340:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/question-answering/run_qa_no_trainer.py:39:    CONFIG_MAPPING,
examples/pytorch/question-answering/run_qa_no_trainer.py:344:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/summarization/run_summarization_no_trainer.py:41:    CONFIG_MAPPING,
examples/pytorch/summarization/run_summarization_no_trainer.py:366:        config = CONFIG_MAPPING[args.model_type]()
examples/pytorch/translation/run_translation_no_trainer.py:39:    CONFIG_MAPPING,
examples/pytorch/translation/run_translation_no_trainer.py:339:        config = CONFIG_MAPPING[args.model_type]()
examples/legacy/run_language_modeling.py:35:    CONFIG_MAPPING,
examples/legacy/run_language_modeling.py:247:        config = CONFIG_MAPPING[model_args.model_type]()
templates/adding_a_new_example_script/{{cookiecutter.directory_name}}/run_{{cookiecutter.example_shortcut}}.py:35:    CONFIG_MAPPING,
templates/adding_a_new_example_script/{{cookiecutter.directory_name}}/run_{{cookiecutter.example_shortcut}}.py:293:        config = CONFIG_MAPPING[model_args.model_type](
templates/adding_a_new_example_script/{{cookiecutter.directory_name}}/run_{{cookiecutter.example_shortcut}}.py:508:    CONFIG_MAPPING,
templates/adding_a_new_example_script/{{cookiecutter.directory_name}}/run_{{cookiecutter.example_shortcut}}.py:721:        config = CONFIG_MAPPING[args.model_type]()
tests/test_tokenization_common.py:2038:        MODEL_TOKENIZER_MAPPING = merge_model_tokenizer_mappings(MODEL_MAPPING, TOKENIZER_MAPPING)
tests/test_tokenization_common.py:2044:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_common.py:2047:                config_class, model_class = MODEL_TOKENIZER_MAPPING[tokenizer.__class__]
tests/test_tokenization_common.py:2091:        MODEL_TOKENIZER_MAPPING = merge_model_tokenizer_mappings(TF_MODEL_MAPPING, TOKENIZER_MAPPING)
tests/test_tokenization_common.py:2096:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_common.py:2099:                config_class, model_class = MODEL_TOKENIZER_MAPPING[tokenizer.__class__]
tests/test_tokenization_common.py:2126:        MODEL_TOKENIZER_MAPPING = merge_model_tokenizer_mappings(MODEL_MAPPING, TOKENIZER_MAPPING)
tests/test_tokenization_common.py:2131:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
----
src/transformers/models/auto/configuration_auto.py:446:        if model_type in CONFIG_MAPPING:
src/transformers/pipelines/__init__.py:474:    load_tokenizer = type(model_config) in TOKENIZER_MAPPING or model_config.tokenizer_class is not None
src/transformers/pipelines/__init__.py:475:    load_feature_extractor = type(model_config) in FEATURE_EXTRACTOR_MAPPING or feature_extractor is not None
tests/test_tokenization_common.py:2044:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_common.py:2096:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_common.py:2131:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_layoutlmv2.py:1229:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:
tests/test_tokenization_tapas.py:1006:                if tokenizer.__class__ not in MODEL_TOKENIZER_MAPPING:

~~~

#### 10. bash

~~~
cd /testbed; grep -n "def check_model_type" -A32 src/transformers/pipelines/base.py; grep -n "MAPPING" src/transformers/pipelines/__init__.py src/transformers/integrations.py src/transformers/trainer*.py src/transformers/modelcard.py| grep -v "MAPPING,$"; sed -n 15,200p tests/test_configuration_auto.py; sed -n 15,120p tests/test_feature_extraction_auto.py; cat tests/test_flax_auto.py | sed -n 15,50p; sed -n '/correct_config/,$p' tests/test_tokenization_auto.py; sed -n 240,285p tests/test_modeling_auto.py
~~~

**Result 10**

~~~
exit code 0, 0.5s
798:    def check_model_type(self, supported_models: Union[List[str], dict]):
799-        """
800-        Check if the model class is in supported by the pipeline.
801-
802-        Args:
803-            supported_models (:obj:`List[str]` or :obj:`dict`):
804-                The list of models supported by the pipeline, or a dictionary with model class values.
805-        """
806-        if not isinstance(supported_models, list):  # Create from a model mapping
807-            supported_models_names = []
808-            for config, model in supported_models.items():
809-                # Mapping can now contain tuples of models for the same configuration.
810-                if isinstance(model, tuple):
811-                    supported_models_names.extend([_model.__name__ for _model in model])
812-                else:
813-                    supported_models_names.append(model.__name__)
814-            supported_models = supported_models_names
815-        if self.model.__class__.__name__ not in supported_models:
816-            logger.error(
817-                f"The model '{self.model.__class__.__name__}' is not supported for {self.task}. Supported models are {supported_models}."
818-            )
819-
820-    @abstractmethod
821-    def _sanitize_parameters(self, **pipeline_parameters):
822-        """
823-        _sanitize_parameters will be called with any excessive named arguments from either `__init__` or `__call__`
824-        methods. It should return 3 dictionnaries of the resolved parameters used by the various `preprocess`,
825-        `forward` and `postprocess` methods. Do not fill dictionnaries if the caller didn't specify a kwargs. This
826-        let's you keep defaults in function signatures, which is more "natural".
827-
828-        It is not meant to be called directly, it will be automatically called and the final parameters resolved by
829-        `__init__` and `__call__`
830-        """
src/transformers/pipelines/__init__.py:26:from ..models.auto.feature_extraction_auto import FEATURE_EXTRACTOR_MAPPING, AutoFeatureExtractor
src/transformers/pipelines/__init__.py:27:from ..models.auto.tokenization_auto import TOKENIZER_MAPPING, AutoTokenizer
src/transformers/pipelines/__init__.py:474:    load_tokenizer = type(model_config) in TOKENIZER_MAPPING or model_config.tokenizer_class is not None
src/transformers/pipelines/__init__.py:475:    load_feature_extractor = type(model_config) in FEATURE_EXTRACTOR_MAPPING or feature_extractor is not None
src/transformers/trainer.py:77:from .models.auto.modeling_auto import MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES
src/transformers/trainer.py:474:            if type(self.model).__name__ in MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES.values()
src/transformers/modelcard.py:45:    MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:46:    MODEL_FOR_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:47:    MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:48:    MODEL_FOR_IMAGE_SEGMENTATION_MAPPING_NAMES,
src/transformers/modelcard.py:49:    MODEL_FOR_MASKED_LM_MAPPING_NAMES,
src/transformers/modelcard.py:50:    MODEL_FOR_OBJECT_DETECTION_MAPPING_NAMES,
src/transformers/modelcard.py:51:    MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:52:    MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:53:    MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:54:    MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:55:    MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:61:TASK_MAPPING = {
src/transformers/modelcard.py:62:    "text-generation": MODEL_FOR_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:63:    "image-classification": MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:64:    "image-segmentation": MODEL_FOR_IMAGE_SEGMENTATION_MAPPING_NAMES,
src/transformers/modelcard.py:65:    "fill-mask": MODEL_FOR_MASKED_LM_MAPPING_NAMES,
src/transformers/modelcard.py:66:    "object-detection": MODEL_FOR_OBJECT_DETECTION_MAPPING_NAMES,
src/transformers/modelcard.py:67:    "question-answering": MODEL_FOR_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:68:    "text2text-generation": MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING_NAMES,
src/transformers/modelcard.py:69:    "text-classification": MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:70:    "table-question-answering": MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING_NAMES,
src/transformers/modelcard.py:71:    "token-classification": MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:72:    "audio-classification": MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING_NAMES,
src/transformers/modelcard.py:275:TASK_TAG_TO_NAME_MAPPING = {
src/transformers/modelcard.py:410:            task: TASK_TAG_TO_NAME_MAPPING[task] for task in _listify(self.tasks) if task in TASK_TAG_TO_NAME_MAPPING
src/transformers/modelcard.py:574:            for task, mapping in TASK_MAPPING.items():

import os
import unittest

from transformers.models.auto.configuration_auto import CONFIG_MAPPING, AutoConfig
from transformers.models.bert.configuration_bert import BertConfig
from transformers.models.roberta.configuration_roberta import RobertaConfig
from transformers.testing_utils import DUMMY_UNKNOWN_IDENTIFIER


SAMPLE_ROBERTA_CONFIG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/dummy-config.json")


class AutoConfigTest(unittest.TestCase):
    def test_config_from_model_shortcut(self):
        config = AutoConfig.from_pretrained("bert-base-uncased")
        self.assertIsInstance(config, BertConfig)

    def test_config_model_type_from_local_file(self):
        config = AutoConfig.from_pretrained(SAMPLE_ROBERTA_CONFIG)
        self.assertIsInstance(config, RobertaConfig)

    def test_config_model_type_from_model_identifier(self):

...[1862 characters omitted]...
ig()

            # remove feature_extractor_type to make sure config.json alone is enough to load feature processor locally
            config_dict = AutoFeatureExtractor.from_pretrained(SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR).to_dict()
            config_dict.pop("feature_extractor_type")
            config = Wav2Vec2FeatureExtractor(config_dict)

            # save in new folder
            model_config.save_pretrained(tmpdirname)
            config.save_pretrained(tmpdirname)

            config = AutoFeatureExtractor.from_pretrained(tmpdirname)

        self.assertIsInstance(config, Wav2Vec2FeatureExtractor)

    def test_feature_extractor_from_local_file(self):
        config = AutoFeatureExtractor.from_pretrained(SAMPLE_FEATURE_EXTRACTION_CONFIG)
        self.assertIsInstance(config, Wav2Vec2FeatureExtractor)
import unittest

from transformers import AutoConfig, AutoTokenizer, BertConfig, TensorType, is_flax_available
from transformers.testing_utils import require_flax, slow


if is_flax_available():
    import jax
    from transformers.models.auto.modeling_flax_auto import FlaxAutoModel
    from transformers.models.bert.modeling_flax_bert import FlaxBertModel
    from transformers.models.roberta.modeling_flax_roberta import FlaxRobertaModel


@require_flax
class FlaxAutoModelTest(unittest.TestCase):
    @slow
    def test_bert_from_pretrained(self):
        for model_name in ["bert-base-cased", "bert-large-uncased"]:
            with self.subTest(model_name):
                config = AutoConfig.from_pretrained(model_name)
                self.assertIsNotNone(config)
                self.assertIsInstance(config, BertConfig)

                model = FlaxAutoModel.from_pretrained(model_name)
                self.assertIsNotNone(model)
                self.assertIsInstance(model, FlaxBertModel)

    @slow
    def test_roberta_from_pretrained(self):
        for model_name in ["roberta-base", "roberta-large"]:
            with self.subTest(model_name):
                config = AutoConfig.from_pretrained(model_name)
                self.assertIsNotNone(config)
                self.assertIsInstance(config, BertConfig)

                model = FlaxAutoModel.from_pretrained(model_name)
    def test_tokenizer_identifier_with_correct_config(self):
        for tokenizer_class in [BertTokenizer, BertTokenizerFast, AutoTokenizer]:
            tokenizer = tokenizer_class.from_pretrained("wietsedv/bert-base-dutch-cased")
            self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))

            if isinstance(tokenizer, BertTokenizer):
                self.assertEqual(tokenizer.basic_tokenizer.do_lower_case, False)
            else:
                self.assertEqual(tokenizer.do_lower_case, False)

            self.assertEqual(tokenizer.model_max_length, 512)

    @require_tokenizers
    def test_tokenizer_identifier_non_existent(self):
        for tokenizer_class in [BertTokenizer, BertTokenizerFast, AutoTokenizer]:
            with self.assertRaises(EnvironmentError):
                _ = tokenizer_class.from_pretrained("julien-c/herlolip-not-exists")

    def test_parents_and_children_in_mappings(self):
        # Test that the children are placed before the parents in the mappings, as the `instanceof` will be triggered
        # by the parents and will return the wrong configuration type when using auto models

        mappings = (TOKENIZER_MAPPING,)

        for mapping in mappings:
            mapping = tuple(mapping.items())
            for index, (child_config, _) in enumerate(mapping[1:]):
                for parent_config, _ in mapping[: index + 1]:
                    with self.subTest(msg=f"Testing if {child_config.__name__} is child of {parent_config.__name__}"):
                        self.assertFalse(issubclass(child_config, parent_config))

    def test_model_name_edge_cases_in_mappings(self):
        # tests: https://github.com/huggingface/transformers/pull/13251
        # 1. models with `-`, e.g. xlm-roberta -> xlm_roberta
        # 2. models that don't remap 1-1 from model-name to model file, e.g., openai-gpt -> openai
        tokenizers = TOKENIZER_MAPPING.values()
        tokenizer_names = []

        for slow_tok, fast_tok in tokenizers:
            if slow_tok is not None:
                tokenizer_names.append(slow_tok.__name__)

            if fast_tok is not None:
                tokenizer_names.append(fast_tok.__name__)

        for tokenizer_name in tokenizer_names:
            # must find the right class
            tokenizer_class_from_name(tokenizer_name)

    @require_tokenizers
    def test_from_pretrained_use_fast_toggle(self):
        self.assertIsInstance(AutoTokenizer.from_pretrained("bert-base-cased", use_fast=False), BertTokenizer)
        self.assertIsInstance(AutoTokenizer.from_pretrained("bert-base-cased"), BertTokenizerFast)

    @require_tokenizers
    def test_do_lower_case(self):
        tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased", do_lower_case=False)
        sample = "Hello, world. How are you?"
        tokens = tokenizer.tokenize(sample)
        self.assertEqual("[UNK]", tokens[0])

        tokenizer = AutoTokenizer.from_pretrained("microsoft/mpnet-base", do_lower_case=False)
        tokens = tokenizer.tokenize(sample)
        self.assertEqual("[UNK]", tokens[0])

    @require_tokenizers
    def test_PreTrainedTokenizerFast_from_pretrained(self):
        tokenizer = AutoTokenizer.from_pretrained("robot-test/dummy-tokenizer-fast-with-model-config")
        self.assertEqual(type(tokenizer), PreTrainedTokenizerFast)
        self.assertEqual(tokenizer.model_max_length, 512)
        self.assertEqual(tokenizer.vocab_size, 30000)
        self.assertEqual(tokenizer.unk_token, "[UNK]")
        self.assertEqual(tokenizer.padding_side, "right")

    def test_auto_tokenizer_from_local_folder(self):
        tokenizer = AutoTokenizer.from_pretrained(SMALL_MODEL_IDENTIFIER)
        self.assertIsInstance(tokenizer, (BertTokenizer, BertTokenizerFast))
        with tempfile.TemporaryDirectory() as tmp_dir:
            tokenizer.save_pretrained(tmp_dir)
            tokenizer2 = AutoTokenizer.from_pretrained(tmp_dir)

        self.assertIsInstance(tokenizer2, tokenizer.__class__)
        self.assertEqual(tokenizer2.vocab_size, 12)

    def test_auto_tokenizer_fast_no_slow(self):
        tokenizer = AutoTokenizer.from_pretrained("ctrl")
        # There is no fast CTRL so this always gives us a slow tokenizer.
        self.assertIsInstance(tokenizer, CTRLTokenizer)

    def test_get_tokenizer_config(self):
        # Check we can load the tokenizer config of an online model.
        config = get_tokenizer_config("bert-base-cased")
        # If we ever update bert-base-cased tokenizer config, this dict here will need to be updated.
        self.assertEqual(config, {"do_lower_case": False, "model_max_length": 512})

        # This model does not have a tokenizer_config so we get back an empty dict.
        config = get_tokenizer_config(SMALL_MODEL_IDENTIFIER)
        self.assertDictEqual(config, {})

        # A tokenizer saved with `save_pretrained` always creates a tokenizer config.
        tokenizer = AutoTokenizer.from_pretrained(SMALL_MODEL_IDENTIFIER)
        with tempfile.TemporaryDirectory() as tmp_dir:
            tokenizer.save_pretrained(tmp_dir)
            config = get_tokenizer_config(tmp_dir)

        # Check the class of the tokenizer was properly saved (note that it always saves the slow class).
        self.assertEqual(config["tokenizer_class"], "BertTokenizer")
        # Check other keys just to make sure the config was properly saved /reloaded.
        self.assertEqual(config["name_or_path"], SMALL_MODEL_IDENTIFIER)
                model_name, output_loading_info=True
            )
            self.assertIsNotNone(model)
            self.assertIsInstance(model, TapasForQuestionAnswering)

    @slow
    def test_token_classification_model_from_pretrained(self):
        for model_name in BERT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            config = AutoConfig.from_pretrained(model_name)
            self.assertIsNotNone(config)
            self.assertIsInstance(config, BertConfig)

            model = AutoModelForTokenClassification.from_pretrained(model_name)
            model, loading_info = AutoModelForTokenClassification.from_pretrained(model_name, output_loading_info=True)
            self.assertIsNotNone(model)
            self.assertIsInstance(model, BertForTokenClassification)

    def test_from_pretrained_identifier(self):
        model = AutoModelWithLMHead.from_pretrained(SMALL_MODEL_IDENTIFIER)
        self.assertIsInstance(model, BertForMaskedLM)
        self.assertEqual(model.num_parameters(), 14410)
        self.assertEqual(model.num_parameters(only_trainable=True), 14410)

    def test_from_identifier_from_model_type(self):
        model = AutoModelWithLMHead.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER)
        self.assertIsInstance(model, RobertaForMaskedLM)
        self.assertEqual(model.num_parameters(), 14410)
        self.assertEqual(model.num_parameters(only_trainable=True), 14410)

    def test_from_pretrained_with_tuple_values(self):
        # For the auto model mapping, FunnelConfig has two models: FunnelModel and FunnelBaseModel
        model = AutoModel.from_pretrained("sgugger/funnel-random-tiny")
        self.assertIsInstance(model, FunnelModel)

        config = copy.deepcopy(model.config)
        config.architectures = ["FunnelBaseModel"]
        model = AutoModel.from_config(config)
        self.assertIsInstance(model, FunnelBaseModel)

        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir)
            model = AutoModel.from_pretrained(tmp_dir)
            self.assertIsInstance(model, FunnelBaseModel)

    def test_parents_and_children_in_mappings(self):
        # Test that the children are placed before the parents in the mappings, as the `instanceof` will be triggered

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_configuration_auto.py tests/test_modeling_auto.py tests/test_tokenization_auto.py tests/test_feature_extraction_auto.py tests/test_modeling_tf_auto.py 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 25.6s

src/transformers/models/auto/dynamic.py:78
  /testbed/src/transformers/models/auto/dynamic.py:78: DeprecationWarning: invalid escape sequence \s
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

tests/test_modeling_auto.py::AutoModelTest::test_from_identifier_from_model_type
tests/test_modeling_auto.py::AutoModelTest::test_from_pretrained_identifier
  /testbed/src/transformers/models/auto/modeling_auto.py:678: FutureWarning: The class `AutoModelWithLMHead` is deprecated and will be removed in a future version. Please use `AutoModelForCausalLM` for causal language models, `AutoModelForMaskedLM` for masked language models and `AutoModelForSeq2SeqLM` for encoder-decoder models.
    warnings.warn(

tests/test_modeling_auto.py::AutoModelTest::test_from_pretrained_dynamic_model
  /testbed/src/transformers/models/auto/auto_factory.py:407: DeprecationWarning: The 'warn' method is deprecated, use 'warning' instead
    logger.warn(

tests/test_modeling_tf_auto.py::TFAutoModelTest::test_from_identifier_from_model_type
tests/test_modeling_tf_auto.py::TFAutoModelTest::test_from_pretrained_identifier
  /testbed/src/transformers/models/auto/modeling_tf_auto.py:425: FutureWarning: The class `TFAutoModelWithLMHead` is deprecated and will be removed in a future version. Please use `TFAutoModelForCausalLM` for causal language models, `TFAutoModelForMaskedLM` for masked language models and `TFAutoModelForSeq2SeqLM` for encoder-decoder models.
    warnings.warn(

tests/test_modeling_tf_auto.py::TFAutoModelTest::test_from_pretrained_with_tuple_values
  /usr/local/lib/python3.8/site-packages/keras/src/initializers/initializers.py:120: UserWarning: The initializer TruncatedNormal is unseeded and being called multiple times, which will return identical values each time (even if the initializer is unseeded). Please update your code to provide a seed to the initializer, or avoid using the same initializer instance more than once.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_auto_tokenizer_fast_no_slow
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_do_lower_case
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_tokenizer_identifier_non_existent
FAILED tests/test_feature_extraction_auto.py::AutoFeatureExtractorTest::test_feature_extractor_from_model_shortcut
4 failed, 30 passed, 19 skipped, 8 warnings in 10.29s

~~~

#### 12. bash

~~~
cd /testbed; sed -n 1786,1860p src/transformers/tokenization_utils_base.py; sed -n 15,45p tests/test_configuration_auto.py; sed -n 45,70p tests/test_configuration_auto.py; sed -n 15,45p tests/test_feature_extraction_auto.py; sed -n 60,140p tests/test_modeling_tf_bert.py; grep -n "^class.*Auto\|_model_mapping" src/transformers/models/auto/modeling*.py; sed -n 660,720p src/transformers/models/auto/modeling_auto.py
~~~

**Result 12**

~~~
exit code 0, 0.6s
            init_kwargs.pop("tokenizer_class", None)
            saved_init_inputs = init_kwargs.pop("init_inputs", ())
            if not init_inputs:
                init_inputs = saved_init_inputs
        else:
            config_tokenizer_class = None
            init_kwargs = init_configuration

        if config_tokenizer_class is None:
            from .models.auto.configuration_auto import AutoConfig  # tests_ignore

            # Second attempt. If we have not yet found tokenizer_class, let's try to use the config.
            try:
                config = AutoConfig.from_pretrained(pretrained_model_name_or_path, use_auth_token=use_auth_token)
                config_tokenizer_class = config.tokenizer_class
            except (OSError, ValueError, KeyError):
                # skip if an error occurred.
                config = None
            if config_tokenizer_class is None:
                # Third attempt. If we have not yet found the original type of the tokenizer,
                # we are loading we see if we can infer it from the type of the configuration file
                from .models.auto.tokenization_auto import TOKENIZER_MAPPING_NAMES  # tests_ignore

                if hasattr(config, "model_type"):
                    model_type = config.model_type
                else:
                    # Fallback: use pattern matching on the string.
                    model_type = None
                    for pattern in TOKENIZER_MAPPING_NAMES.keys():
                        if pattern in str(pretrained_model_name_or_path):
                            model_type = pattern
                            break

                if model_type is not None:
                    config_tokenizer_class, config_tokenizer_class_fast = TOKENIZER_MAPPING_NAMES.get(
                        model_type, (None, None)
                    )
                    if config_tokenizer_class is None:
                        config_tokenizer_class = config_tokenizer_class_fast

        if config_tokenizer_class is not None:
            if cls.__name__.replace("Fast", "") != config_tokenizer_class.replace("Fast", ""):
                logger.warning(
                    "The tokenizer class you load from this checkpoint is not the same type as the class this function is called from. "
                    "It may result in unexpected tokenization. \n"
                    f"The tokenizer class you load from this checkpoint is '{config_tokenizer_class}'. \n"
                    f"The class this function is called from is '{cls.__name__}'."
                )

        # Update with newly provided kwargs
        init_kwargs.update(kwargs)

        # Convert AddedTokens serialized as dict to class instances
        def convert_added_tokens(obj: Union[AddedToken, Any]):
            if isinstance(obj, dict) and "__type" in obj and obj["__type"] == "AddedToken":
                obj.pop("__type")
                return AddedToken(**obj)
            elif isinstance(obj, (list, tuple)):
                return list(convert_added_tokens(o) for o in obj)
            elif isinstance(obj, dict):
                return {k: convert_added_tokens(v) for k, v in obj.items()}
            return obj

        init_kwargs = convert_added_tokens(init_kwargs)

        # Set max length if needed
        if pretrained_model_name_or_path in cls.max_model_input_sizes:
            # if we're using a pretrained model, ensure the tokenizer
            # wont index sequences longer than the number of positional embeddings
            model_max_length = cls.max_model_input_sizes[pretrained_model_name_or_path]
            if model_max_length is not None and isinstance(model_max_length, (int, float)):
                init_kwargs["model_max_length"] = min(init_kwargs.get("model_max_length", int(1e30)), model_max_length)

        # Merge resolved_vocab_files arguments in init_kwargs.
        added_tokens_file = resolved_vocab_files.pop("added_tokens_file", None)

import os
import unittest

from transformers.models.auto.configuration_auto import CONFIG_MAPPING, AutoConfig
from transformers.models.bert.configuration_bert import BertConfig
from transformers.models.roberta.configuration_roberta import RobertaConfig
from transformers.testing_utils import DUMMY_UNKNOWN_IDENTIFIER


SAMPLE_ROBERTA_CONFIG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/dummy-config.json")


class AutoConfigTest(unittest.TestCase):
    def test_config_from_model_shortcut(self):
        config = AutoConfig.from_pretrained("bert-base-uncased")
        self.assertIsInstance(config, BertConfig)

    def test_config_model_type_from_local_file(self):
        config = AutoConfig.from_pretrained(SAMPLE_ROBERTA_CONFIG)
        self.assertIsInstance(config, RobertaConfig)

    def test_config_model_type_from_model_identifier(self):
        config = AutoConfig.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER)
        self.assertIsInstance(config, RobertaConfig)

    def test_config_for_model_str(self):
        config = AutoConfig.for_model("roberta")
        self.assertIsInstance(config, RobertaConfig)

    def test_pattern_matching_fallback(self):
    def test_pattern_matching_fallback(self):
        """
        In cases where config.json doesn't include a model_type,
        perform a few safety checks on the config mapping's order.
        """
        # no key string should be included in a later key string (typical failure case)
        keys = list(CONFIG_MAPPING.keys())
        for i, key in enumerate(keys):
            self.assertFalse(any(key in later_key for later_key in keys[i + 1 :]))

import os
import tempfile
import unittest

from transformers import AutoFeatureExtractor, Wav2Vec2Config, Wav2Vec2FeatureExtractor


SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures")
SAMPLE_FEATURE_EXTRACTION_CONFIG = os.path.join(
    os.path.dirname(os.path.abspath(__file__)), "fixtures/dummy_feature_extractor_config.jso
...[4132 characters omitted]...
lClass):
src/transformers/models/auto/modeling_auto.py:527:    _model_mapping = MODEL_MAPPING
src/transformers/models/auto/modeling_auto.py:533:class AutoModelForPreTraining(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:534:    _model_mapping = MODEL_FOR_PRETRAINING_MAPPING
src/transformers/models/auto/modeling_auto.py:541:class _AutoModelWithLMHead(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:542:    _model_mapping = MODEL_WITH_LM_HEAD_MAPPING
src/transformers/models/auto/modeling_auto.py:548:class AutoModelForCausalLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:549:    _model_mapping = MODEL_FOR_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_auto.py:555:class AutoModelForMaskedLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:556:    _model_mapping = MODEL_FOR_MASKED_LM_MAPPING
src/transformers/models/auto/modeling_auto.py:562:class AutoModelForSeq2SeqLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:563:    _model_mapping = MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_auto.py:571:class AutoModelForSequenceClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:572:    _model_mapping = MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_auto.py:580:class AutoModelForQuestionAnswering(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:581:    _model_mapping = MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/models/auto/modeling_auto.py:587:class AutoModelForTableQuestionAnswering(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:588:    _model_mapping = MODEL_FOR_TABLE_QUESTION_ANSWERING_MAPPING
src/transformers/models/auto/modeling_auto.py:598:class AutoModelForTokenClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:599:    _model_mapping = MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_auto.py:605:class AutoModelForMultipleChoice(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:606:    _model_mapping = MODEL_FOR_MULTIPLE_CHOICE_MAPPING
src/transformers/models/auto/modeling_auto.py:612:class AutoModelForNextSentencePrediction(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:613:    _model_mapping = MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING
src/transformers/models/auto/modeling_auto.py:621:class AutoModelForImageClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:622:    _model_mapping = MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_auto.py:628:class AutoModelForImageSegmentation(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:629:    _model_mapping = MODEL_FOR_IMAGE_SEGMENTATION_MAPPING
src/transformers/models/auto/modeling_auto.py:635:class AutoModelForObjectDetection(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:636:    _model_mapping = MODEL_FOR_OBJECT_DETECTION_MAPPING
src/transformers/models/auto/modeling_auto.py:642:class AutoModelForAudioClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:643:    _model_mapping = MODEL_FOR_AUDIO_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_auto.py:649:class AutoModelForCTC(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:650:    _model_mapping = MODEL_FOR_CTC_MAPPING
src/transformers/models/auto/modeling_auto.py:656:class AutoModelForSpeechSeq2Seq(_BaseAutoModelClass):
src/transformers/models/auto/modeling_auto.py:657:    _model_mapping = MODEL_FOR_SPEECH_SEQ_2_SEQ_MAPPING
src/transformers/models/auto/modeling_auto.py:665:class AutoModelWithLMHead(_AutoModelWithLMHead):
src/transformers/models/auto/modeling_flax_auto.py:197:class FlaxAutoModel(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:198:    _model_mapping = FLAX_MODEL_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:204:class FlaxAutoModelForPreTraining(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:205:    _model_mapping = FLAX_MODEL_FOR_PRETRAINING_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:211:class FlaxAutoModelForCausalLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:212:    _model_mapping = FLAX_MODEL_FOR_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:218:class FlaxAutoModelForMaskedLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:219:    _model_mapping = FLAX_MODEL_FOR_MASKED_LM_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:225:class FlaxAutoModelForSeq2SeqLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:226:    _model_mapping = FLAX_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:234:class FlaxAutoModelForSequenceClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:235:    _model_mapping = FLAX_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:243:class FlaxAutoModelForQuestionAnswering(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:244:    _model_mapping = FLAX_MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:250:class FlaxAutoModelForTokenClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:251:    _model_mapping = FLAX_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:259:class FlaxAutoModelForMultipleChoice(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:260:    _model_mapping = FLAX_MODEL_FOR_MULTIPLE_CHOICE_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:266:class FlaxAutoModelForNextSentencePrediction(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:267:    _model_mapping = FLAX_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING
src/transformers/models/auto/modeling_flax_auto.py:275:class FlaxAutoModelForImageClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_flax_auto.py:276:    _model_mapping = FLAX_MODEL_FOR_IMAGE_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:326:class TFAutoModel(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:327:    _model_mapping = TF_MODEL_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:333:class TFAutoModelForPreTraining(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:334:    _model_mapping = TF_MODEL_FOR_PRETRAINING_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:341:class _TFAutoModelWithLMHead(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:342:    _model_mapping = TF_MODEL_WITH_LM_HEAD_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:348:class TFAutoModelForCausalLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:349:    _model_mapping = TF_MODEL_FOR_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:355:class TFAutoModelForMaskedLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:356:    _model_mapping = TF_MODEL_FOR_MASKED_LM_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:362:class TFAutoModelForSeq2SeqLM(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:363:    _model_mapping = TF_MODEL_FOR_SEQ_TO_SEQ_CAUSAL_LM_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:371:class TFAutoModelForSequenceClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:372:    _model_mapping = TF_MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:380:class TFAutoModelForQuestionAnswering(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:381:    _model_mapping = TF_MODEL_FOR_QUESTION_ANSWERING_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:387:class TFAutoModelForTokenClassification(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:388:    _model_mapping = TF_MODEL_FOR_TOKEN_CLASSIFICATION_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:396:class TFAutoModelForMultipleChoice(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:397:    _model_mapping = TF_MODEL_FOR_MULTIPLE_CHOICE_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:403:class TFAutoModelForNextSentencePrediction(_BaseAutoModelClass):
src/transformers/models/auto/modeling_tf_auto.py:404:    _model_mapping = TF_MODEL_FOR_NEXT_SENTENCE_PREDICTION_MAPPING
src/transformers/models/auto/modeling_tf_auto.py:412:class TFAutoModelWithLMHead(_TFAutoModelWithLMHead):
AutoModelForSpeechSeq2Seq = auto_class_update(
    AutoModelForSpeechSeq2Seq, head_doc="sequence-to-sequence speech-to-text modeing"
)


class AutoModelWithLMHead(_AutoModelWithLMHead):
    @classmethod
    def from_config(cls, config):
        warnings.warn(
            "The class `AutoModelWithLMHead` is deprecated and will be removed in a future version. Please use "
            "`AutoModelForCausalLM` for causal language models, `AutoModelForMaskedLM` for masked language models and "
            "`AutoModelForSeq2SeqLM` for encoder-decoder models.",
            FutureWarning,
        )
        return super().from_config(config)

    @classmethod
    def from_pretrained(cls, pretrained_model_name_or_path, *model_args, **kwargs):
        warnings.warn(
            "The class `AutoModelWithLMHead` is deprecated and will be removed in a future version. Please use "
            "`AutoModelForCausalLM` for causal language models, `AutoModelForMaskedLM` for masked language models and "
            "`AutoModelForSeq2SeqLM` for encoder-decoder models.",
            FutureWarning,
        )
        return super().from_pretrained(pretrained_model_name_or_path, *model_args, **kwargs)

~~~

#### 13. bash

~~~
cd /testbed; sed -n 15,50p tests/test_feature_extraction_auto.py; tail -25 tests/test_flax_auto.py; tail -12 tests/test_tokenization_auto.py; grep -n "def get_config" tests/test_modeling_bert.py tests/test_modeling_tf_bert.py; grep -rn "from .test_modeling_bert\|from test_modeling" tests | head -3; grep -n "def _from_config" -r src/transformers/*.py
~~~

**Result 13**

~~~
exit code 0, 0.5s

import os
import tempfile
import unittest

from transformers import AutoFeatureExtractor, Wav2Vec2Config, Wav2Vec2FeatureExtractor


SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures")
SAMPLE_FEATURE_EXTRACTION_CONFIG = os.path.join(
    os.path.dirname(os.path.abspath(__file__)), "fixtures/dummy_feature_extractor_config.json"
)
SAMPLE_CONFIG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "fixtures/dummy-config.json")


class AutoFeatureExtractorTest(unittest.TestCase):
    def test_feature_extractor_from_model_shortcut(self):
        config = AutoFeatureExtractor.from_pretrained("facebook/wav2vec2-base-960h")
        self.assertIsInstance(config, Wav2Vec2FeatureExtractor)

    def test_feature_extractor_from_local_directory_from_key(self):
        config = AutoFeatureExtractor.from_pretrained(SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR)
        self.assertIsInstance(config, Wav2Vec2FeatureExtractor)

    def test_feature_extractor_from_local_directory_from_config(self):
        with tempfile.TemporaryDirectory() as tmpdirname:
            model_config = Wav2Vec2Config()

            # remove feature_extractor_type to make sure config.json alone is enough to load feature processor locally
            config_dict = AutoFeatureExtractor.from_pretrained(SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR).to_dict()
            config_dict.pop("feature_extractor_type")
            config = Wav2Vec2FeatureExtractor(config_dict)

            # save in new folder
            model_config.save_pretrained(tmpdirname)
            config.save_pretrained(tmpdirname)
    @slow
    def test_bert_jax_jit(self):
        for model_name in ["bert-base-cased", "bert-large-uncased"]:
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            model = FlaxBertModel.from_pretrained(model_name)
            tokens = tokenizer("Do you support jax jitted function?", return_tensors=TensorType.JAX)

            @jax.jit
            def eval(**kwargs):
                return model(**kwargs)

            eval(**tokens).block_until_ready()

    @slow
    def test_roberta_jax_jit(self):
        for model_name in ["roberta-base", "roberta-large"]:
            tokenizer = AutoTokenizer.from_pretrained(model_name)
            model = FlaxRobertaModel.from_pretrained(model_name)
            tokens = tokenizer("Do you support jax jitted function?", return_tensors=TensorType.JAX)

            @jax.jit
            def eval(**kwargs):
                return model(**kwargs)

            eval(**tokens).block_until_ready()
        self.assertDictEqual(config, {})

        # A tokenizer saved with `save_pretrained` always creates a tokenizer config.
        tokenizer = AutoTokenizer.from_pretrained(SMALL_MODEL_IDENTIFIER)
        with tempfile.TemporaryDirectory() as tmp_dir:
            tokenizer.save_pretrained(tmp_dir)
            config = get_tokenizer_config(tmp_dir)

        # Check the class of the tokenizer was properly saved (note that it always saves the slow class).
        self.assertEqual(config["tokenizer_class"], "BertTokenizer")
        # Check other keys just to make sure the config was properly saved /reloaded.
        self.assertEqual(config["name_or_path"], SMALL_MODEL_IDENTIFIER)
tests/test_modeling_bert.py:118:    def get_config(self):
tests/test_modeling_vision_encoder_decoder.py:25:from .test_modeling_bert import BertModelTester
tests/test_modeling_speech_encoder_decoder.py:23:from .test_modeling_bert import BertModelTester
tests/test_modeling_encoder_decoder.py:24:from .test_modeling_bert import BertModelTester
src/transformers/modeling_flax_utils.py:116:    def _from_config(cls, config, **kwargs):
src/transformers/modeling_tf_utils.py:686:    def _from_config(cls, config, **kwargs):
src/transformers/modeling_utils.py:488:    def _from_config(cls, config, **kwargs):

~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/test_configuration_auto.py",
 "old": "        for i, key in enumerate(keys):\n            self.assertFalse(any(key in later_key for later_key in keys[i + 1 :]))\n",
 "new": "        for i, key in enumerate(keys):\n            self.assertFalse(any(key in later_key for later_key in keys[i + 1 :]))\n\n    def _check_new_config_is_usable(self):\n        self.assertIn(\"new-model\", CONFIG_MAPPING)\n        self.assertIs(CONFIG_MAPPING[\"new-model\"], NewModelConfig)\n        self.assertIn(\"new-model\", CONFIG_MAPPING.keys())\n        self.assertIn(\"new-model\", list(CONFIG_MAPPING))\n        self.assertIn(NewModelConfig, CONFIG_MAPPING.values())\n        self.assertIn((\"new-model\", NewModelConfig), CONFIG_MAPPING.items())\n        # Library models are still there\n        self.assertIs(CONFIG_MAPPING[\"bert\"], BertConfig)\n\n        self.assertIsInstance(AutoConfig.for_model(\"new-model\"), NewModelConfig)\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            NewModelConfig(hidden_size=12).save_pretrained(tmp_dir)\n            new_config = AutoConfig.from_pretrained(tmp_dir)\n            self.assertIsInstance(new_config, NewModelConfig)\n            self.assertEqual(new_config.hidden_size, 12)\n\n    def test_new_config_registration(self):\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n            # Wrong model type will raise an error\n            with self.assertRaises(ValueError):\n                AutoConfig.register(\"model\", NewModelConfig)\n            # Trying to register something existing in the Transformers library will raise an error\n            with self.assertRaises(ValueError):\n                AutoConfig.register(\"bert\", BertConfig)\n\n            self._check_new_config_is_usable()\n            # Registering the same model again (re-executed notebook cell for instance) is fine\n            AutoConfig.register(\"new-model\", NewModelConfig)\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n\n        self.assertNotIn(\"new-model\", CONFIG_MAPPING)\n\n    def test_new_config_assignment_in_mapping(self):\n        # See https://github.com/huggingface/transformers/issues/13591\n        try:\n            CONFIG_MAPPING[\"new-model\"] = NewModelConfig\n            self._check_new_config_is_usable()\n            with self.assertRaises(ValueError):\n                CONFIG_MAPPING[\"bert\"] = NewModelConfig\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n"
}
~~~

#### 15. edit

~~~
{
 "path": "/testbed/tests/test_configuration_auto.py",
 "old": "class AutoConfigTest(",
 "new": "class NewModelConfig(BertConfig):\n    model_type = \"new-model\"\n\n\nclass AutoConfigTest("
}
~~~

**Result 14**

~~~
Edited /testbed/tests/test_configuration_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/tests/test_configuration_auto.py",
 "old": "import os\nimport unittest",
 "new": "import os\nimport tempfile\nimport unittest"
}
~~~

**Result 15**

~~~
Edited /testbed/tests/test_configuration_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
Edited /testbed/tests/test_configuration_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/tests/test_configuration_auto.py",
 "old": "        # See https://github.com/huggingface/transformers/issues/13591\n",
 "new": "        # This is how custom models were added before v4.10\n"
}
~~~

**Result 17**

~~~
Edited /testbed/tests/test_configuration_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/tests/test_modeling_auto.py",
 "old": "            new_model = AutoModel.from_pretrained(tmp_dir, trust_remote_code=True)\n            for p1, p2 in zip(model.parameters(), new_model.parameters()):\n                self.assertTrue(torch.equal(p1, p2))\n",
 "new": "            new_model = AutoModel.from_pretrained(tmp_dir, trust_remote_code=True)\n            for p1, p2 in zip(model.parameters(), new_model.parameters()):\n                self.assertTrue(torch.equal(p1, p2))\n\n    def _tiny_new_model_config(self):\n        return NewModelConfig(**BertModelTester(self).get_config().to_dict())\n\n    def test_new_model_registration(self):\n        auto_classes = [\n            AutoModel,\n            AutoModelForCausalLM,\n            AutoModelForMaskedLM,\n            AutoModelForPreTraining,\n            AutoModelForQuestionAnswering,\n            AutoModelForSequenceClassification,\n            AutoModelForTokenClassification,\n            AutoModelWithLMHead,\n        ]\n\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n            for auto_class in auto_classes:\n                with self.subTest(auto_class.__name__):\n                    mapping = auto_class._model_mapping\n                    config = self._tiny_new_model_config()\n                    # Not registered yet\n                    self.assertNotIn(NewModelConfig, mapping)\n                    with self.assertRaises(ValueError):\n                        auto_class.from_config(config)\n\n                    # Wrong config class will raise an error\n                    with self.assertRaises(ValueError):\n                        auto_class.register(BertConfig, NewModel)\n                    auto_class.register(NewModelConfig, NewModel)\n                    # Trying to register something existing in the Transformers library will raise an error\n                    with self.assertRaises(ValueError):\n                        auto_class.register(BertConfig, BertModel)\n\n                    self.assertIn(NewModelConfig, mapping)\n                    self.assertIs(mapping[NewModelConfig], NewModel)\n                    self.assertIs(mapping.get(NewModelConfig, None), NewModel)\n                    self.assertIn(NewModelConfig, mapping.keys())\n                    self.assertIn(NewModelConfig, list(mapping))\n                    self.assertIn(NewModel, mapping.values())\n                    self.assertIn((NewModelConfig, NewModel), mapping.items())\n                    self.assertIn(BertConfig, mapping)\n\n                    # Now that the config is registered, it can be used as any other config with the auto-API\n                    model = auto_class.from_config(config)\n                    self.assertIsInstance(model, NewModel)\n\n                    with tempfile.TemporaryDirectory() as tmp_dir:\n                        model.save_pretrained(tmp_dir)\n                        new_model = auto_class.from_pretrained(tmp_dir)\n                        self.assertIsInstance(new_model, NewModel)\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n            for auto_class in auto_classes:\n                auto_class._model_mapping._extra_content.pop(NewModelConfig, None)\n\n    def test_new_model_assignment_in_mapping(self):\n        # This is how custom models were added before v4.10\n        try:\n            CONFIG_MAPPING[\"new-model\"] = NewModelConfig\n            MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING[NewModelConfig] = NewModel\n\n            model = AutoModelForSequenceClassification.from_config(self._tiny_new_model_config())\n            self.assertIsInstance(model, NewModel)\n            with tempfile.TemporaryDirectory() as tmp_dir:\n                model.save_pretrained(tmp_dir)\n                new_model = AutoModelForSequenceClassification.from_pretrained(tmp_dir)\n                self.assertIsInstance(new_model, NewModel)\n\n            with self.assertRaises(ValueError):\n                MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING[BertConfig] = NewModel\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n            MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING._extra_content.pop(NewModelConfig, None)\n\n    def test_library_config_registration_for_unsupported_task(self):\n        # TapasConfig has no causal LM model in the library, so one can be registered\n        class TapasForCausalLM(PreTrainedModel):\n            config_class = TapasConfig\n\n        self.assertNotIn(TapasConfig, MODEL_FOR_CAUSAL_LM_MAPPING)\n        try:\n            AutoModelForCausalLM.register(TapasConfig, TapasForCausalLM)\n            self.assertIs(MODEL_FOR_CAUSAL_LM_MAPPING[TapasConfig], TapasForCausalLM)\n        finally:\n            MODEL_FOR_CAUSAL_LM_MAPPING._extra_content.pop(TapasConfig, None)\n"
}
~~~

**Result 18**

~~~
Edited /testbed/tests/test_modeling_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/tests/test_modeling_auto.py",
 "old": "            pass\n\n\n# Make sure",
 "new": "            pass\n\n    class NewModelConfig(BertConfig):\n        model_type = \"new-model\"\n\n    class NewModel(BertModel):\n        config_class = NewModelConfig\n\n\n# Make sure"
}
~~~

**Result 19**

~~~
Edited /testbed/tests/test_modeling_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/tests/test_modeling_auto.py",
 "old": "    slow,\n)\n\n\nif",
 "new": "    slow,\n)\n\nfrom .test_modeling_bert import BertModelTester\n\n\nif"
}
~~~

**Result 20**

~~~
Edited /testbed/tests/test_modeling_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/tests/test_modeling_auto.py",
 "old": "    from transformers.models.auto.modeling_auto import (",
 "new": "    from transformers.models.auto.configuration_auto import CONFIG_MAPPING\n    from transformers.models.auto.modeling_auto import ("
}
~~~

**Result 21**

~~~
Edited /testbed/tests/test_modeling_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_auto.py",
 "old": "                    for child, parent in [(a, b) for a in child_model for b in parent_model]:\n                        assert not issubclass(child, parent), f\"{child.__name__} is child of {parent.__name__}\"\n",
 "new": "                    for child, parent in [(a, b) for a in child_model for b in parent_model]:\n                        assert not issubclass(child, parent), f\"{child.__name__} is child of {parent.__name__}\"\n\n    def test_new_model_registration(self):\n        auto_classes = [\n            TFAutoModel,\n            TFAutoModelForCausalLM,\n            TFAutoModelForMaskedLM,\n            TFAutoModelForPreTraining,\n            TFAutoModelForQuestionAnswering,\n            TFAutoModelForSequenceClassification,\n            TFAutoModelForTokenClassification,\n        ]\n\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n            for auto_class in auto_classes:\n                with self.subTest(auto_class.__name__):\n                    # Wrong config class will raise an error\n                    with self.assertRaises(ValueError):\n                        auto_class.register(BertConfig, TFNewModel)\n                    auto_class.register(NewModelConfig, TFNewModel)\n                    # Trying to register something existing in the Transformers library will raise an error\n                    with self.assertRaises(ValueError):\n                        auto_class.register(BertConfig, TFBertModel)\n\n                    # Now that the config is registered, it can be used as any other config with the auto-API\n                    config = NewModelConfig(**BertModelTester(self).get_config().to_dict())\n                    model = auto_class.from_config(config)\n                    self.assertIsInstance(model, TFNewModel)\n\n                    with tempfile.TemporaryDirectory() as tmp_dir:\n                        model.save_pretrained(tmp_dir)\n                        new_model = auto_class.from_pretrained(tmp_dir)\n                        self.assertIsInstance(new_model, TFNewModel)\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n            for auto_class in auto_classes:\n                auto_class._model_mapping._extra_content.pop(NewModelConfig, None)\n"
}
~~~

**Result 22**

~~~
Edited /testbed/tests/test_modeling_tf_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_auto.py",
 "old": "    from transformers.models.t5.modeling_tf_t5 import TF_T5_PRETRAINED_MODEL_ARCHIVE_LIST\n",
 "new": "    from transformers.models.t5.modeling_tf_t5 import TF_T5_PRETRAINED_MODEL_ARCHIVE_LIST\n\n    class NewModelConfig(BertConfig):\n        model_type = \"new-model\"\n\n    class TFNewModel(TFBertModel):\n        config_class = NewModelConfig\n"
}
~~~

**Result 23**

~~~
Edited /testbed/tests/test_modeling_tf_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_auto.py",
 "old": "        TFAutoModelForSequenceClassification,\n        TFAutoModelWithLMHead,",
 "new": "        TFAutoModelForSequenceClassification,\n        TFAutoModelForTokenClassification,\n        TFAutoModelWithLMHead,"
}
~~~

**Result 24**

~~~
Edited /testbed/tests/test_modeling_tf_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_auto.py",
 "old": "    from transformers.models.auto.modeling_tf_auto import (",
 "new": "    from transformers.models.auto.configuration_auto import CONFIG_MAPPING\n    from transformers.models.auto.modeling_tf_auto import ("
}
~~~

**Result 25**

~~~
Edited /testbed/tests/test_modeling_tf_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_auto.py",
 "old": "require_tf, slow\n\n",
 "new": "require_tf, slow\n\nfrom .test_modeling_bert import BertModelTester\n\n"
}
~~~

**Result 26**

~~~
Edited /testbed/tests/test_modeling_tf_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "/testbed/tests/test_feature_extraction_auto.py",
 "old": "    def test_feature_extractor_from_local_file(self):",
 "new": "    def test_new_feature_extractor_registration(self):\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n            AutoFeatureExtractor.register(NewModelConfig, NewFeatureExtractor)\n            # Trying to register something existing in the Transformers library will raise an error\n            with self.assertRaises(ValueError):\n                AutoFeatureExtractor.register(Wav2Vec2Config, Wav2Vec2FeatureExtractor)\n            self.assertIs(FEATURE_EXTRACTOR_MAPPING[NewModelConfig], NewFeatureExtractor)\n\n            # Now that the config is registered, it can be used as any other config with the auto-API\n            feature_extractor = NewFeatureExtractor.from_pretrained(SAMPLE_FEATURE_EXTRACTION_CONFIG_DIR)\n            with tempfile.TemporaryDirectory() as tmp_dir:\n                # From the `feature_extractor_type`\n                feature_extractor.save_pretrained(tmp_dir)\n                self.assertIsInstance(AutoFeatureExtractor.from_pretrained(tmp_dir), NewFeatureExtractor)\n\n                # From the model config\n                NewModelConfig().save_pretrained(tmp_dir)\n                file_name = os.path.join(tmp_dir, \"preprocessor_config.json\")\n                with open(file_name) as f:\n                    config_dict = json.load(f)\n                config_dict.pop(\"feature_extractor_type\")\n                with open(file_name, \"w\") as f:\n                    json.dump(config_dict, f)\n                self.assertIsInstance(AutoFeatureExtractor.from_pretrained(tmp_dir), NewFeatureExtractor)\n        finally:\n            CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n            FEATURE_EXTRACTOR_MAPPING._extra_content.pop(NewModelConfig, None)\n\n    def test_feature_extractor_from_local_file(self):"
}
~~~

**Result 27**

~~~
Edited /testbed/tests/test_feature_extraction_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "/testbed/tests/test_feature_extraction_auto.py",
 "old": "class AutoFeatureExtractorTest(",
 "new": "class NewModelConfig(Wav2Vec2Config):\n    model_type = \"new-model\"\n\n\nclass NewFeatureExtractor(Wav2Vec2FeatureExtractor):\n    pass\n\n\nclass AutoFeatureExtractorTest("
}
~~~

**Result 28**

~~~
Edited /testbed/tests/test_feature_extraction_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "/testbed/tests/test_feature_extraction_auto.py",
 "old": "import os\nimport tempfile\nimport unittest\n\nfrom transformers import AutoFeatureExtractor, Wav2Vec2Config, Wav2Vec2FeatureExtractor\n",
 "new": "import json\nimport os\nimport tempfile\nimport unittest\n\nfrom transformers import (\n    CONFIG_MAPPING,\n    FEATURE_EXTRACTOR_MAPPING,\n    AutoConfig,\n    AutoFeatureExtractor,\n    Wav2Vec2Config,\n    Wav2Vec2FeatureExtractor,\n)\n"
}
~~~

**Result 29**

~~~
Edited /testbed/tests/test_feature_extraction_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_auto.py",
 "old": "        # Check other keys just to make sure the config was properly saved /reloaded.\n        self.assertEqual(config[\"name_or_path\"], SMALL_MODEL_IDENTIFIER)\n",
 "new": "        # Check other keys just to make sure the config was properly saved /reloaded.\n        self.assertEqual(config[\"name_or_path\"], SMALL_MODEL_IDENTIFIER)\n\n    def _unregister_new_model(self):\n        CONFIG_MAPPING._extra_content.pop(\"new-model\", None)\n        TOKENIZER_MAPPING._extra_content.pop(NewModelConfig, None)\n\n    def test_new_tokenizer_registration(self):\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n\n            AutoTokenizer.register(NewModelConfig, slow_tokenizer_class=NewTokenizer)\n            self.assertEqual(TOKENIZER_MAPPING[NewModelConfig], (NewTokenizer, None))\n            # Trying to register something existing in the Transformers library will raise an error\n            with self.assertRaises(ValueError):\n                AutoTokenizer.register(BertConfig, slow_tokenizer_class=BertTokenizer)\n\n            with tempfile.TemporaryDirectory() as tmp_dir:\n                shutil.copy(\"./tests/fixtures/vocab.txt\", os.path.join(tmp_dir, \"vocab.txt\"))\n\n                # From the tokenizer type\n                tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type=\"new-model\")\n                self.assertIsInstance(tokenizer, NewTokenizer)\n\n                # From the model config\n                NewModelConfig().save_pretrained(tmp_dir)\n                tokenizer = AutoTokenizer.from_pretrained(tmp_dir)\n                self.assertIsInstance(tokenizer, NewTokenizer)\n\n                # From the tokenizer config\n                tokenizer.save_pretrained(tmp_dir)\n                self.assertIsInstance(AutoTokenizer.from_pretrained(tmp_dir), NewTokenizer)\n        finally:\n            self._unregister_new_model()\n\n    def test_new_tokenizer_registration_errors(self):\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n            for kwargs in [\n                {},\n                {\"slow_tokenizer_class\": NewTokenizerFast},\n                {\"fast_tokenizer_class\": NewTokenizer},\n                # The slow class of NewTokenizerFast is not BertTokenizer\n                {\"slow_tokenizer_class\": BertTokenizer, \"fast_tokenizer_class\": NewTokenizerFast},\n            ]:\n                with self.subTest(kwargs):\n                    with self.assertRaises(ValueError):\n                        AutoTokenizer.register(NewModelConfig, **kwargs)\n            self.assertNotIn(NewModelConfig, TOKENIZER_MAPPING)\n            # Registered config, but no tokenizer\n            with self.assertRaises(ValueError):\n                AutoTokenizer.from_pretrained(\"./\", tokenizer_type=\"new-model\")\n        finally:\n            self._unregister_new_model()\n\n    @require_tokenizers\n    def test_new_tokenizer_fast_registration(self):\n        try:\n            AutoConfig.register(\"new-model\", NewModelConfig)\n\n            # Can register in two steps\n            AutoTokenizer.register(NewModelConfig, slow_tokenizer_class=NewTokenizer)\n            self.assertEqual(TOKENIZER_MAPPING[NewModelConfig], (NewTokenizer, None))\n            AutoTokenizer.register(NewModelConfig, fast_tokenizer_class=NewTokenizerFast)\n            self.assertEqual(TOKENIZER_MAPPING[NewModelConfig], (NewTokenizer, NewTokenizerFast))\n\n            del TOKENIZER_MAPPING._extra_content[NewModelConfig]\n            # Can register in one step\n            AutoTokenizer.register(\n                NewModelConfig, slow_tokenizer_class=NewTokenizer, fast_tokenizer_class=NewTokenizerFast\n            )\n            self.assertEqual(TOKENIZER_MAPPING[NewModelConfig], (NewTokenizer, NewTokenizerFast))\n\n            # We pass through a bert tokenizer fast cause there is no converter slow to fast for our new toknizer\n            # and that model does not have a tokenizer.json\n            with tempfile.TemporaryDirectory() as tmp_dir:\n                shutil.copy(\"./tests/fixtures/vocab.txt\", os.path.join(tmp_dir, \"vocab.txt\"))\n                BertTokenizerFast.from_pretrained(tmp_dir).save_pretrained(tmp_dir)\n                os.remove(os.path.join(tmp_dir, \"tokenizer_config.json\"))\n\n                for use_fast, tokenizer_class in [(True, NewTokenizerFast), (False, NewTokenizer)]:\n                    tokenizer = AutoTokenizer.from_pretrained(tmp_dir, tokenizer_type=\"new-model\", use_fast=use_fast)\n                    self.assertIsInstance(tokenizer, tokenizer_class)\n\n                NewModelConfig().save_pretrained(tmp_dir)\n                for _ in range(2):\n                    # First iteration uses the model config, second one the tokenizer config.\n                    tokenizer = AutoTokenizer.from_pretrained(tmp_dir, use_fast=False)\n                    self.assertIsInstance(tokenizer, NewTokenizer)\n                    tokenizer = AutoTokenizer.from_pretrained(tmp_dir)\n                    self.assertIsInstance(tokenizer, NewTokenizerFast)\n                    tokenizer.save_pretrained(tmp_dir)\n        finally:\n            self._unregister_new_model()\n"
}
~~~

#### 31. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_auto.py",
 "old": "class AutoTokenizerTest(",
 "new": "class NewModelConfig(BertConfig):\n    model_type = \"new-model\"\n\n\nclass NewTokenizer(BertTokenizer):\n    pass\n\n\nclass NewTokenizerFast(BertTokenizerFast):\n    slow_tokenizer_class = NewTokenizer\n\n\nclass AutoTokenizerTest("
}
~~~

**Result 30**

~~~
Edited /testbed/tests/test_tokenization_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_auto.py",
 "old": "    AutoTokenizer,\n    BertTokenizer,",
 "new": "    AutoTokenizer,\n    BertConfig,\n    BertTokenizer,"
}
~~~

**Result 31**

~~~
Edited /testbed/tests/test_tokenization_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. edit

~~~
{
 "path": "/testbed/tests/test_tokenization_auto.py",
 "old": "configuration_auto import AutoConfig",
 "new": "configuration_auto import CONFIG_MAPPING, AutoConfig"
}
~~~

**Result 32**

~~~
Edited /testbed/tests/test_tokenization_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 33**

~~~
Edited /testbed/tests/test_tokenization_auto.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_configuration_auto.py tests/test_modeling_auto.py tests/test_tokenization_auto.py tests/test_feature_extraction_auto.py tests/test_modeling_tf_auto.py 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed\"",
 "timeout_s": 900
}
~~~

**Result 34**

~~~
exit code 0, 21.4s
E   AssertionError: 'new-model' not found in _LazyConfigMapping([('vision-encoder-decoder', <class 'transformers.models.vision_encoder_decoder.configuration_vision_encoder_decoder.VisionEncoderDecoderConfig'>), ('trocr', <class 'transformers.models.trocr.configuration_trocr.TrOCRConfig'>), ('fnet', <class 'transformers.models.fnet.configuration_fnet.FNetConfig'>), ('gptj', <class 'transformers.models.gptj.configuration_gptj.GPTJConfig'>), ('layoutlmv2', <class 'transformers.models.layoutlmv2.configuration_layoutlmv2.LayoutLMv2Config'>), ('beit', <class 'transformers.models.beit.configuration_beit.BeitConfig'>), ('rembert', <class 'transformers.models.rembert.configuration_rembert.RemBertConfig'>), ('visual_bert', <class 'transformers.models.visual_bert.configuration_visual_bert.VisualBertConfig'>), ('canine', <class 'transformers.models.canine.configuration_canine.CanineConfig'>), ('roformer', <class 'transformers.models.roformer.configuration_roformer.RoFormerConfig'>), ('clip', <class 'transformers.models.clip.configuration_clip.CLIPConfig'>), ('bigbird_pegasus', <class 'transformers.models.bigbird_pegasus.configuration_bigbird_pegasus.BigBirdPegasusConfig'>), ('deit', <class 'transformers.models.deit.configuration_deit.DeiTConfig'>), ('luke', <class 'transformers.models.luke.configuration_luke.LukeConfig'>), ('detr', <class 'transformers.models.detr.configuration_detr.DetrConfig'>), ('gpt_neo', <class 'transformers.models.gpt_neo.configuration_gpt_neo.GPTNeoConfig'>), ('big_bird', <class 'transformers.models.big_bird.configuration_big_bird.BigBirdConfig'>), ('speech_to_text_2', <class 'transformers.models.speech_to_text_2.configuration_speech_to_text_2.Speech2Text2Config'>), ('speech_to_text', <class 'transformers.models.speech_to_text.configuration_speech_to_text.Speech2TextConfig'>), ('vit', <class 'transformers.models.vit.configuration_vit.ViTConfig'>), ('wav2vec2', <class 'transformers.models.wav2vec2.configuration_wav2vec2.Wav2Vec2Config'>), ('m2m_100', <class 'transformers.models.m2m_100.configuration_m2m_100.M2M100Config'>), ('convbert', <class 'transformers.models.convbert.configuration_convbert.ConvBertConfig'>), ('led', <class 'transformers.models.led.configuration_led.LEDConfig'>), ('blenderbot-small', <class 'transformers.models.blenderbot_small.configuration_blenderbot_small.BlenderbotSmallConfig'>), ('retribert', <class 'transformers.models.retribert.configuration_retribert.RetriBertConfig'>), ('ibert', <class 'transformers.models.ibert.configuration_ibert.IBertConfig'>), ('mt5', <class 'transformers.models.mt5.configuration_mt5.MT5Config'>), ('t5', <class 'transformers.models.t5.configuration_t5.T5Config'>), ('mobilebert', <class 'transformers.models.mobilebert.configuration_mobilebert.MobileBertConfig'>), ('distilbert', <class 'transformers.models.distilbert.configuration_distilbert.DistilBertConfig'>), ('albert', <class 'transformers.models.albert.configuration_albert.AlbertConfig'>), ('bert-generation', <class 'transformers.models.bert_generation.configuration_bert_generation.BertGenerationConfig'>), ('camembert', <class 'transformers.models.camembert.configuration_camembert.CamembertConfig'>), ('xlm-roberta', <class 'transformers.models.xlm_roberta.configuration_xlm_roberta.XLMRobertaConfig'>), ('pegasus', <class 'transformers.models.pegasus.configuration_pegasus.PegasusConfig'>), ('marian', <class 'transformers.models.marian.configuration_marian.MarianConfig'>), ('mbart', <class 'transformers.models.mbart.configuration_mbart.MBartConfig'>), ('megatron-bert', <class 'transformers.models.megatron_bert.configuration_megatron_bert.MegatronBertConfig'>), ('mpnet', <class 'transformers.models.mpnet.configuration_mpnet.MPNetConfig'>), ('bart', <class 'transformers.models.bart.configuration_bart.BartConfig'>), ('blenderbot', <class 'transformers.models.blenderbot.configuration_blenderbot.BlenderbotConfig'>), ('reformer', <class 'transformers.models.reformer.configuration_reformer.ReformerConfig'>), ('longformer', <class 'transformers.models.longformer.configuration_longformer.LongformerConfig'>), ('roberta', <class 'transformers.models.roberta.configuration_roberta.RobertaConfig'>), ('deberta-v2', <class 'transformers.models.deberta_v2.configuration_deberta_v2.DebertaV2Config'>), ('deberta', <class 'transformers.models.deberta.configuration_deberta.DebertaConfig'>), ('flaubert', <class 'transformers.models.flaubert.configuration_flaubert.FlaubertConfig'>), ('fsmt', <class 'transformers.models.fsmt.configuration_fsmt.FSMTConfig'>), ('squeezebert', <class 'transformers.models.squeezebert.configuration_squeezebert.SqueezeBertConfig'>), ('hubert', <class 'transformers.models.hubert.configuration_hubert.HubertConfig'>), ('bert', <class 'transformers.models.bert.configuration_bert.BertConfig'>), ('openai-gpt', <class 'transformers.models.openai.configuration_openai.OpenAIGPTConfig'>), ('gpt2', <class 'transformers.models.gpt2.configuration_gpt2.GPT2Config'>), ('transfo-xl', <class 'transformers.models.transfo_xl.configuration_transfo_xl.TransfoXLConfig'>), ('xlnet', <class 'transformers.models.xlnet.configuration_xlnet.XLNetConfig'>), ('xlm-prophetnet', <class 'transformers.models.xlm_prophetnet.configuration_xlm_prophetnet.XLMProphetNetConfig'>), ('prophetnet', <class 'transformers.models.prophetnet.configuration_prophetnet.ProphetNetConfig'>), ('xlm', <class 'transformers.models.xlm.configuration_xlm.XLMConfig'>), ('ctrl', <class 'transformers.models.ctrl.configuration_ctrl.CTRLConfig'>), ('electra', <class 'transformers.models.electra.configuration_electra.ElectraConfig'>), ('speech-encoder-decoder', <class 'transformers.models.speech_encoder_decoder.configuration_speech_encoder_decoder.SpeechEncoderDecoderConfig'>), ('encoder-decoder', <class 'transformers.models.encoder_decoder.configuration_encoder_decoder.EncoderDecoderConfig'>), ('funnel', <class 'transformers.models.funnel.configuration_funnel.FunnelConfig'>), ('lxmert', <class 'transformers.models.lxmert.configuration_lxmert.LxmertConfig'>), ('dpr', <class 'transformers.models.dpr.configuration_dpr.DPRConfig'>), ('layoutlm', <class 'transformers.models.layoutlm.configuration_layoutlm.LayoutLMConfig'>), ('rag', <class 'transformers.models.rag.configuration_rag.RagConfig'>), ('tapas', <class 'transformers.models.tapas.configuration_tapas.TapasConfig'>), ('splinter', <class 'transformers.models.splinter.configuration_splinter.SplinterConfig'>)])
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoModelForCausalLM' has no attribute 'register'
E           AttributeError: '_LazyAutoMapping' object has no attribute '_extra_content'
E       ValueError: Unrecognized configuration class <class 'tests.test_modeling_auto.NewModelConfig'> for this kind of AutoModel: AutoModelForSequenceClassification.
E       Model type should be one of FNetConfig, GPTJConfig, LayoutLMv2Config, RemBertConfig, CanineConfig, RoFormerConfig, BigBirdPegasusConfig, GPTNeoConfig, BigBirdConfig, ConvBertConfig, LEDConfig, IBertConfig, MobileBertConfig, DistilBertConfig, AlbertConfig, CamembertConfig, XLMRobertaConfig, MBartConfig, MegatronBertConfig, MPNetConfig, BartConfig, ReformerConfig, LongformerConfig, RobertaConfig, DebertaV2Config, DebertaConfig, FlaubertConfig, SqueezeBertConfig, BertConfig, OpenAIGPTConfig, GPT2Config, TransfoXLConfig, XLNetConfig, XLMConfig, CTRLConfig, ElectraConfig, FunnelConfig, LayoutLMConfig, TapasConfig.
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E       AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E       AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E       AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
E           AttributeError: type object 'AutoConfig' has no attribute 'register'
E           AttributeError: '_LazyConfigMapping' object has no attribute '_extra_content'
FAILED tests/test_configuration_auto.py::AutoConfigTest::test_new_config_assignment_in_mapping
FAILED tests/test_configuration_auto.py::AutoConfigTest::test_new_config_registration
FAILED tests/test_modeling_auto.py::AutoModelTest::test_library_config_registration_for_unsupported_task
FAILED tests/test_modeling_auto.py::AutoModelTest::test_new_model_assignment_in_mapping
FAILED tests/test_modeling_auto.py::AutoModelTest::test_new_model_registration
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_auto_tokenizer_fast_no_slow
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_do_lower_case
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_new_tokenizer_fast_registration
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_new_tokenizer_registration
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_new_tokenizer_registration_errors
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_tokenizer_identifier_non_existent
FAILED tests/test_feature_extraction_auto.py::AutoFeatureExtractorTest::test_feature_extractor_from_model_shortcut
FAILED tests/test_feature_extraction_auto.py::AutoFeatureExtractorTest::test_new_feature_extractor_registration
FAILED tests/test_modeling_tf_auto.py::TFAutoModelTest::test_new_model_registration
14 failed, 30 passed, 19 skipped, 6 warnings in 7.52s

~~~

#### 35. bash

~~~
cd /testbed; python - <<'E'
import transformers
from transformers import *
from transformers.models.auto import modeling_auto
print(BertTokenizerFast.slow_tokenizer_class, PreTrainedTokenizerFast.slow_tokenizer_class)
E
sed -n 80,160p docs/source/model_doc/auto.rst | head -30; grep -n "AutoTokenizer\|tokenization_utils import\|PreTrainedTokenizer\b" src/transformers/models/auto/*.py src/transformers/tokenization_utils.py | head; grep -n "class AutoConfig" -A12 src/transformers/utils/dummy_*.py | head
~~~

#### 36. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/configuration_auto.py",
 "old": "        if cls == config:\n            return key\n    return None",
 "new": "        if cls == config:\n            return key\n    # if key not found check in extra content\n    for key, cls in CONFIG_MAPPING._extra_content.items():\n        if cls.__name__ == config:\n            return key\n    return None"
}
~~~

#### 37. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/configuration_auto.py",
 "old": "    def __init__(self, mapping):\n        self._mapping = mapping\n        self._modules = {}\n\n    def __getitem__(self, key):\n        if key not in self._mapping:",
 "new": "    def __init__(self, mapping):\n        self._mapping = mapping\n        self._extra_content = {}\n        self._modules = {}\n\n    def __getitem__(self, key):\n        if key in self._extra_content:\n            return self._extra_content[key]\n        if key not in self._mapping:"
}
~~~

#### 38. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/configuration_auto.py",
 "old": "    def keys(self):\n        return self._mapping.keys()\n\n    def values(self):\n        return [self[k] for k in self._mapping.keys()]\n\n    def items(self):\n        return [(k, self[k]) for k in self._mapping.keys()]\n\n    def __iter__(self):\n        return iter(self._mapping.keys())\n\n    def __contains__(self, item):\n        return item in self._mapping\n",
 "new": "    def __setitem__(self, key, value):\n        self.register(key, value)\n\n    def keys(self):\n        return list(self._mapping.keys()) + list(self._extra_content.keys())\n\n    def values(self):\n        return [self[k] for k in self.keys()]\n\n    def items(self):\n        return [(k, self[k]) for k in self.keys()]\n\n    def __iter__(self):\n        return iter(self.keys())\n\n    def __contains__(self, item):\n        return item in self._mapping or item in self._extra_content\n\n    def register(self, key, value):\n        \"\"\"\n        Register a new configuration in this mapping.\n        \"\"\"\n        if key in self._mapping:\n            raise ValueError(f\"'{key}' is already used by a Transformers config, pick another name.\")\n        self._extra_content[key] = value\n"
}
~~~

#### 39. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/configuration_auto.py",
 "old": "            f\"Should have a `model_type` key in its {CONFIG_NAME}, or contain one of the following strings \"\n            f\"in its name: {', '.join(CONFIG_MAPPING.keys())}\"\n        )\n",
 "new": "            f\"Should have a `model_type` key in its {CONFIG_NAME}, or contain one of the following strings \"\n            f\"in its name: {', '.join(CONFIG_MAPPING.keys())}\"\n        )\n\n    @staticmethod\n    def register(model_type, config):\n        \"\"\"\n        Register a new configuration for this class.\n\n        Args:\n            model_type (:obj:`str`): The model type like \"bert\" or \"gpt\".\n            config (:class:`~transformers.PretrainedConfig`): The config class to register. Its :obj:`model_type`\n                attribute should be the same as :obj:`model_type`.\n        \"\"\"\n        if issubclass(config, PretrainedConfig) and config.model_type != model_type:\n            raise ValueError(\n                \"The config you are passing has a `model_type` attribute that is not consistent with the model type \"\n                f\"you passed (config has '{config.model_type}' and you passed '{model_type}'). Fix one of those so \"\n                \"they match!\"\n            )\n        CONFIG_MAPPING.register(model_type, config)\n"
}
~~~

#### 40. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "            f\"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}.\"\n        )\n\n\ndef insert_head_doc(",
 "new": "            f\"Model type should be one of {', '.join(c.__name__ for c in cls._model_mapping.keys())}.\"\n        )\n\n    @classmethod\n    def register(cls, config_class, model_class):\n        \"\"\"\n        Register a new model for this class.\n\n        Args:\n            config_class (:class:`~transformers.PretrainedConfig`):\n                The configuration corresponding to the model to register.\n            model_class (:class:`~transformers.PreTrainedModel`):\n                The model to register. Its :obj:`config_class` attribute should be :obj:`config_class`.\n        \"\"\"\n        if hasattr(model_class, \"config_class\") and model_class.config_class != config_class:\n            raise ValueError(\n                \"The model class you are passing has a `config_class` attribute that is not consistent with the \"\n                f\"config class you passed (model has {model_class.config_class} and you passed {config_class}). Fix \"\n                \"one of those so they match!\"\n            )\n        cls._model_mapping.register(config_class, model_class)\n\n\ndef insert_head_doc("
}
~~~

#### 41. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "        self._model_mapping = model_mapping\n        self._modules = {}\n\n    def __getitem__(self, key):\n        model_type",
 "new": "        self._model_mapping = model_mapping\n        self._extra_content = {}\n        self._modules = {}\n\n    def __getitem__(self, key):\n        if key in self._extra_content:\n            return self._extra_content[key]\n        model_type"
}
~~~

#### 42. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "    def _load_attr_from_module(self, model_type, attr):",
 "new": "    def __setitem__(self, key, value):\n        self.register(key, value)\n\n    def _load_attr_from_module(self, model_type, attr):"
}
~~~

#### 43. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "        return [\n            self._load_attr_from_module(key, name)\n            for key, name in self._config_mapping.items()\n            if key in self._model_mapping.keys()\n        ]",
 "new": "        mapping_keys = [\n            self._load_attr_from_module(key, name)\n            for key, name in self._config_mapping.items()\n            if key in self._model_mapping.keys()\n        ]\n        return mapping_keys + list(self._extra_content.keys())"
}
~~~

#### 44. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "        return [\n            self._load_attr_from_module(key, name)\n            for key, name in self._model_mapping.items()\n            if key in self._config_mapping.keys()\n        ]\n\n    def items(self):\n        return [\n            (\n                self._load_attr_from_module(key, self._config_mapping[key]),\n                self._load_attr_from_module(key, self._model_mapping[key]),\n            )\n            for key in self._model_mapping.keys()\n            if key in self._config_mapping.keys()\n        ]\n\n    def __iter__(self):\n        return iter(self._model_mapping.keys())\n\n    def __contains__(self, item):\n        if not",
 "new": "        mapping_values = [\n            self._load_attr_from_module(key, name)\n            for key, name in self._model_mapping.items()\n            if key in self._config_mapping.keys()\n        ]\n        return mapping_values + list(self._extra_content.values())\n\n    def items(self):\n        mapping_items = [\n            (\n                self._load_attr_from_module(key, self._config_mapping[key]),\n                self._load_attr_from_module(key, self._model_mapping[key]),\n            )\n            for key in self._model_mapping.keys()\n            if key in self._config_mapping.keys()\n        ]\n        return mapping_items + list(self._extra_content.items())\n\n    def __iter__(self):\n        return iter(self.keys())\n\n    def __contains__(self, item):\n        if item in self._extra_content:\n            return True\n        if not"
}
~~~

**Result 35**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 21.3s
2026-12-23 07:14:32.272593: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:14:33.012390: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 07:14:34.937744: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
<class 'transformers.models.bert.tokenization_bert.BertTokenizer'> None


AutoModelForSeq2SeqLM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForSeq2SeqLM
    :members:


AutoModelForSequenceClassification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForSequenceClassification
    :members:


AutoModelForMultipleChoice
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForMultipleChoice
    :members:


AutoModelForNextSentencePrediction
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. autoclass:: transformers.AutoModelForNextSentencePrediction
    :members:


src/transformers/models/auto/__init__.py:28:    "tokenization_auto": ["TOKENIZER_MAPPING", "AutoTokenizer"],
src/transformers/models/auto/__init__.py:127:    from .tokenization_auto import TOKENIZER_MAPPING, AutoTokenizer
src/transformers/models/auto/dynamic.py:136:              :func:`~transformers.PreTrainedTokenizer.save_pretrained` method, e.g., ``./my_model_directory/``.
src/transformers/models/auto/tokenization_auto.py:264:              :func:`~transformers.PreTrainedTokenizer.save_pretrained` method, e.g., ``./my_model_directory/``.
src/transformers/models/auto/tokenization_auto.py:303:        from transformers import AutoTokenizer
src/transformers/models/auto/tokenization_auto.py:305:        tokenizer = AutoTokenizer.from_pretrained("bert-base-cased")
src/transformers/models/auto/tokenization_auto.py:341:class AutoTokenizer:
src/transformers/models/auto/tokenization_auto.py:344:    created with the :meth:`AutoTokenizer.from_pretrained` class method.
src/transformers/models/auto/tokenization_auto.py:351:            "AutoTokenizer is designed to be instantiated "
src/transformers/models/auto/tokenization_auto.py:352:            "using the `AutoTokenizer.from_pretrained(pretrained_model_name_or_path)` method."

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### 45. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/auto_factory.py",
 "old": "        model_type = self._reverse_config_mapping[item.__name__]\n        return model_type in self._model_mapping\n",
 "new": "        model_type = self._reverse_config_mapping[item.__name__]\n        return model_type in self._model_mapping\n\n    def register(self, key, value):\n        \"\"\"\n        Register a new object (model, tokenizer or feature extractor) for the config class :obj:`key` in this mapping.\n        \"\"\"\n        if hasattr(key, \"__name__\") and key.__name__ in self._reverse_config_mapping:\n            model_type = self._reverse_config_mapping[key.__name__]\n            if model_type in self._model_mapping.keys():\n                raise ValueError(f\"'{key.__name__}' is already used by a Transformers model.\")\n\n        self._extra_content[key] = value\n"
}
~~~

**Result 36**

~~~
Edited /testbed/src/transformers/models/auto/configuration_auto.py (1 replacement(s)).
~~~

**Result 37**

~~~
Edited /testbed/src/transformers/models/auto/configuration_auto.py (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/feature_extraction_auto.py",
 "old": "            return getattr(module, class_name)\n            break\n\n    return None",
 "new": "            return getattr(module, class_name)\n\n    # Latest registered first, in case a class was redefined and registered again.\n    for extractor in reversed(list(FEATURE_EXTRACTOR_MAPPING._extra_content.values())):\n        if getattr(extractor, \"__name__\", None) == class_name:\n            return extractor\n\n    return None"
}
~~~

**Result 38**

~~~
Edited /testbed/src/transformers/models/auto/configuration_auto.py (1 replacement(s)).
~~~

**Result 39**

~~~
Edited /testbed/src/transformers/models/auto/configuration_auto.py (1 replacement(s)).
~~~

**Result 40**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

**Result 41**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/feature_extraction_auto.py",
 "old": "            f\"{', '.join(c for c in FEATURE_EXTRACTOR_MAPPING_NAMES.keys())}\"\n        )\n",
 "new": "            f\"{', '.join(c for c in FEATURE_EXTRACTOR_MAPPING_NAMES.keys())}\"\n        )\n\n    @staticmethod\n    def register(config_class, feature_extractor_class):\n        \"\"\"\n        Register a new feature extractor for this class.\n\n        Args:\n            config_class (:class:`~transformers.PretrainedConfig`):\n                The configuration corresponding to the model to register.\n            feature_extractor_class (:class:`~transformers.feature_extraction_utils.FeatureExtractionMixin`):\n                The feature extractor to register.\n        \"\"\"\n        FEATURE_EXTRACTOR_MAPPING.register(config_class, feature_extractor_class)\n"
}
~~~

**Result 42**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

**Result 43**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

**Result 44**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "            return getattr(module, class_name)\n\n    return None",
 "new": "            return getattr(module, class_name)\n\n    # Latest registered first, in case a class was redefined and registered again.\n    for tokenizers in reversed(list(TOKENIZER_MAPPING._extra_content.values())):\n        for tokenizer in tokenizers:\n            if getattr(tokenizer, \"__name__\", None) == class_name:\n                return tokenizer\n\n    return None"
}
~~~

**Result 45**

~~~
Edited /testbed/src/transformers/models/auto/auto_factory.py (1 replacement(s)).
~~~

**Result 46**

~~~
Edited /testbed/src/transformers/models/auto/feature_extraction_auto.py (1 replacement(s)).
~~~

**Result 47**

~~~
Edited /testbed/src/transformers/models/auto/feature_extraction_auto.py (1 replacement(s)).
~~~

**Result 48**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "            tokenizer_class_tuple = TOKENIZER_MAPPING_NAMES.get(tokenizer_type, None)\n\n            if tokenizer_class_tuple is None:",
 "new": "            tokenizer_class_tuple = TOKENIZER_MAPPING_NAMES.get(tokenizer_type, None)\n\n            if tokenizer_class_tuple is None:\n                # The tokenizer may have been registered by the user.\n                if tokenizer_type in CONFIG_MAPPING._extra_content:\n                    config_class = CONFIG_MAPPING[tokenizer_type]\n                    if config_class in TOKENIZER_MAPPING:\n                        tokenizer_class_py, tokenizer_class_fast = TOKENIZER_MAPPING[config_class]\n                        if tokenizer_class_fast and (use_fast or tokenizer_class_py is None):\n                            tokenizer_class = tokenizer_class_fast\n                        else:\n                            tokenizer_class = tokenizer_class_py\n                        return tokenizer_class.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)\n\n"
}
~~~

**Result 49**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "            f\"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}.\"\n        )\n",
 "new": "            f\"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}.\"\n        )\n\n    @staticmethod\n    def register(config_class, slow_tokenizer_class=None, fast_tokenizer_class=None):\n        \"\"\"\n        Register a new tokenizer in this mapping. The slow and fast tokenizers can be registered together or in two\n        separate calls.\n\n        Args:\n            config_class (:class:`~transformers.PretrainedConfig`):\n                The configuration corresponding to the model to register.\n            slow_tokenizer_class (:class:`~transformers.PreTrainedTokenizer`, `optional`):\n                The slow tokenizer to register.\n            fast_tokenizer_class (:class:`~transformers.PreTrainedTokenizerFast`, `optional`):\n                The fast tokenizer to register.\n        \"\"\"\n        if slow_tokenizer_class is None and fast_tokenizer_class is None:\n            raise ValueError(\"You need to pass either a `slow_tokenizer_class` or a `fast_tokenizer_class`.\")\n        if slow_tokenizer_class is not None and issubclass(slow_tokenizer_class, PreTrainedTokenizerFast):\n            raise ValueError(\"You passed a fast tokenizer in the `slow_tokenizer_class`.\")\n        if fast_tokenizer_class is not None and issubclass(fast_tokenizer_class, PreTrainedTokenizer):\n            raise ValueError(\"You passed a slow tokenizer in the `fast_tokenizer_class`.\")\n\n        if slow_tokenizer_class is not None and fast_tokenizer_class is not None:\n            expected_slow_class = getattr(fast_tokenizer_class, \"slow_tokenizer_class\", None)\n            if expected_slow_class is not None and expected_slow_class != slow_tokenizer_class:\n                raise ValueError(\n                    \"The fast tokenizer class you are passing has a `slow_tokenizer_class` attribute that is not \"\n                    \"consistent with the slow tokenizer class you passed (fast tokenizer has \"\n                    f\"{expected_slow_class} and you passed {slow_tokenizer_class}). Fix one of those so they match!\"\n                )\n\n        # Avoid resetting a set slow/fast tokenizer if we are passing just the other ones.\n        if config_class in TOKENIZER_MAPPING._extra_content:\n            existing_slow, existing_fast = TOKENIZER_MAPPING[config_class]\n            if slow_tokenizer_class is None:\n                slow_tokenizer_class = existing_slow\n            if fast_tokenizer_class is None:\n                fast_tokenizer_class = existing_fast\n\n        TOKENIZER_MAPPING.register(config_class, (slow_tokenizer_class, fast_tokenizer_class))\n"
}
~~~

**Result 50**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "from ...tokenization_utils_base import TOKENIZER_CONFIG_FILE",
 "new": "from ...tokenization_utils import PreTrainedTokenizer\nfrom ...tokenization_utils_base import TOKENIZER_CONFIG_FILE"
}
~~~

**Result 51**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "from .configuration_auto import (\n    CONFIG_MAPPING_NAMES,",
 "new": "from .configuration_auto import (\n    CONFIG_MAPPING,\n    CONFIG_MAPPING_NAMES,"
}
~~~

**Result 52**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 53. edit

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
 "path": "/testbed/docs/source/model_doc/auto.rst",
 "old": "There is one class of :obj:`AutoModel` for each task, and for each backend (PyTorch or TensorFlow).\n\n",
 "new": "There is one class of :obj:`AutoModel` for each task, and for each backend (PyTorch, TensorFlow, or Flax).\n\n\nExtending the Auto Classes\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n\nEach of the auto classes has a method to be extended with your custom classes. For instance, if you have defined a\ncustom configuration class :obj:`NewModelConfig` with its models and tokenizers, you can add those to the auto classes\nlike this:\n\n.. code-block:: python\n\n    from transformers import AutoConfig, AutoModel, AutoModelForSequenceClassification, AutoTokenizer\n\n    AutoConfig.register(\"new-model\", NewModelConfig)\n    AutoModel.register(NewModelConfig, NewModel)\n    AutoModelForSequenceClassification.register(NewModelConfig, NewModelForSequenceClassification)\n    AutoTokenizer.register(\n        NewModelConfig, slow_tokenizer_class=NewModelTokenizer, fast_tokenizer_class=NewModelTokenizerFast\n    )\n\nYou will then be able to use the auto classes like you would usually do! Feature extractors can be added the same way,\nwith :obj:`AutoFeatureExtractor.register(NewModelConfig, NewModelFeatureExtractor)`.\n\n.. warning::\n\n    If your :obj:`NewModelConfig` is a subclass of :class:`~transformers.PretrainedConfig`, make sure its\n    :obj:`model_type` attribute is set to the same key you use when registering the config (here :obj:`\"new-model\"`).\n\n    Likewise, if your :obj:`NewModel` is a subclass of :class:`~transformers.PreTrainedModel`, make sure its\n    :obj:`config_class` attribute is set to the same class you use when registering the model (here\n    :obj:`NewModelConfig`).\n\n.. note::\n\n    The classes are only registered for the current Python process, so the code above needs to be executed each time,\n    before using the auto classes. Models, tokenizers and feature extractors provided by the library can't be replaced.\n\n"
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Result 53**

~~~
Edited /testbed/docs/source/model_doc/auto.rst (1 replacement(s)).
~~~

#### 54. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/test_configuration_auto.py tests/test_modeling_auto.py tests/test_tokenization_auto.py tests/test_feature_extraction_auto.py tests/test_modeling_tf_auto.py tests/test_modeling_tf_auto.py tests/test_tokenization_bert.py tests/test_pipelines_text_classification.py tests/test_pipelines_common.py tests/test_modeling_bert.py tests/test_utils_check_copies.py 2>&1 | grep -E \"^(FAILED|ERROR|E  )|passed\" | cut -c1-300; F=\"src/transformers/models/auto tests/test_*auto.py\"; black --version; black --check $F; isort --check-only $F; flake8 $F; python utils/style_doc.py src/transformers docs/source --max_len 119 --check_only; python utils/check_dummies.py; python utils/check_repo.py 2>&1 | tail -3;git status --short",
 "timeout_s": 1500
}
~~~

**Result 54**

~~~
exit code 0, 125.8s
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
        # etag is None == we don't have a connection or we passed local_files_only.
E                       ValueError: Connection error, and we cannot find the requested files in the cached path. Please try again or make sure your Internet connection is on.
  /testbed/src/transformers/generation_beam_search.py:196: UserWarning: Passing `max_length` to BeamSearchScorer is deprecated and has no effect. `max_length` should be passed directly to `beam_search(...)`, `beam_sample(...)`, or `group_beam_search(...)`.
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_auto_tokenizer_fast_no_slow
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_do_lower_case
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_tokenizer_identifier_non_existent
FAILED tests/test_feature_extraction_auto.py::AutoFeatureExtractorTest::test_feature_extractor_from_model_shortcut
4 failed, 194 passed, 159 skipped, 32 warnings in 74.30s (0:01:14)
Traceback (most recent call last):
  File "/usr/local/bin/black", line 8, in <module>
    sys.exit(patched_main())
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.8/site-packages/click/__init__.py)
Traceback (most recent call last):
  File "/usr/local/bin/black", line 8, in <module>
    sys.exit(patched_main())
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.8/site-packages/click/__init__.py)
/usr/bin/bash: line 1: isort: command not found
/usr/bin/bash: line 1: flake8: command not found
Checking all models are properly tested.
Checking all objects are properly documented.
Checking all models are in at least one auto class.
 M docs/source/model_doc/auto.rst
 M src/transformers/models/auto/auto_factory.py
 M src/transformers/models/auto/configuration_auto.py
 M src/transformers/models/auto/feature_extraction_auto.py
 M src/transformers/models/auto/tokenization_auto.py
 M tests/test_configuration_auto.py
 M tests/test_feature_extraction_auto.py
 M tests/test_modeling_auto.py
 M tests/test_modeling_tf_auto.py
 M tests/test_tokenization_auto.py

~~~

#### 55. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "                if tokenizer_type in CONFIG_MAPPING._extra_content:",
 "new": "                if tokenizer_type in CONFIG_MAPPING:"
}
~~~

**Result 55**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

#### 56. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_auto.py tests/test_configuration_auto.py 2>&1 | tail -5; git diff src/transformers/models/auto/tokenization_auto.py | head -70; awk 'length>119{print FILENAME": "FNR}' src/transformers/models/auto/auto_factory.py src/transformers/models/auto/tokenization_auto.py | head
~~~

**Result 56**

~~~
exit code 0, 32.8s
=========================== short test summary info ============================
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_auto_tokenizer_fast_no_slow
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_do_lower_case
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_tokenizer_identifier_non_existent
3 failed, 23 passed, 1 skipped in 5.39s
diff --git a/src/transformers/models/auto/tokenization_auto.py b/src/transformers/models/auto/tokenization_auto.py
index a30d98187..6459cf3aa 100644
--- a/src/transformers/models/auto/tokenization_auto.py
+++ b/src/transformers/models/auto/tokenization_auto.py
@@ -28,12 +28,14 @@ from ...file_utils import (
     is_sentencepiece_available,
     is_tokenizers_available,
 )
+from ...tokenization_utils import PreTrainedTokenizer
 from ...tokenization_utils_base import TOKENIZER_CONFIG_FILE
 from ...tokenization_utils_fast import PreTrainedTokenizerFast
 from ...utils import logging
 from ..encoder_decoder import EncoderDecoderConfig
 from .auto_factory import _LazyAutoMapping
 from .configuration_auto import (
+    CONFIG_MAPPING,
     CONFIG_MAPPING_NAMES,
     AutoConfig,
     config_class_to_model_type,
@@ -236,6 +238,12 @@ def tokenizer_class_from_name(class_name: str):
             module = importlib.import_module(f".{module_name}", "transformers.models")
             return getattr(module, class_name)

+    # Latest registered first, in case a class was redefined and registered again.
+    for tokenizers in reversed(list(TOKENIZER_MAPPING._extra_content.values())):
+        for tokenizer in tokenizers:
+            if getattr(tokenizer, "__name__", None) == class_name:
+                return tokenizer
+
     return None


@@ -435,6 +443,18 @@ class AutoTokenizer:
             tokenizer_class_tuple = TOKENIZER_MAPPING_NAMES.get(tokenizer_type, None)

             if tokenizer_class_tuple is None:
+                # The tokenizer may have been registered by the user.
+                if tokenizer_type in CONFIG_MAPPING:
+                    config_class = CONFIG_MAPPING[tokenizer_type]
+                    if config_class in TOKENIZER_MAPPING:
+                        tokenizer_class_py, tokenizer_class_fast = TOKENIZER_MAPPING[config_class]
+                        if tokenizer_class_fast and (use_fast or tokenizer_class_py is None):
+                            tokenizer_class = tokenizer_class_fast
+                        else:
+                            tokenizer_class = tokenizer_class_py
+                        return tokenizer_class.from_pretrained(pretrained_model_name_or_path, *inputs, **kwargs)
+
+
                 raise ValueError(
                     f"Passed `tokenizer_type` {tokenizer_type} does not exist. `tokenizer_type` should be one of "
                     f"{', '.join(c for c in TOKENIZER_MAPPING_NAMES.keys())}."
@@ -509,3 +529,43 @@ class AutoTokenizer:
             f"Unrecognized configuration class {config.__class__} to build an AutoTokenizer.\n"
             f"Model type should be one of {', '.join(c.__name__ for c in TOKENIZER_MAPPING.keys())}."
         )
+
+    @staticmethod
+    def register(config_class, slow_tokenizer_class=None, fast_tokenizer_class=None):
+        """
+        Register a new tokenizer in this mapping. The slow and fast tokenizers can be registered together or in two
+        separate calls.
+
+        Args:
+            config_class (:class:`~transformers.PretrainedConfig`):
+                The configuration corresponding to the model to register.
+            slow_tokenizer_class (:class:`~transformers.PreTrainedTokenizer`, `optional`):
+                The slow tokenizer to register.
+            fast_tokenizer_class (:class:`~transformers.PreTrainedTokenizerFast`, `optional`):
+                The fast tokenizer to register.
+        """
src/transformers/models/auto/auto_factory.py: 158
src/transformers/models/auto/auto_factory.py: 251
src/transformers/models/auto/auto_factory.py: 344
src/transformers/models/auto/tokenization_auto.py: 430

~~~

**Assistant**

~~~
Removing a stray double blank line.
~~~

#### 57. edit

~~~
{
 "path": "/testbed/src/transformers/models/auto/tokenization_auto.py",
 "old": "*inputs, **kwargs)\n\n\n                raise ValueError(",
 "new": "*inputs, **kwargs)\n\n                raise ValueError("
}
~~~

#### 58. bash

~~~
cd /testbed; python -m pytest -q tests/test_tokenization_auto.py 2>&1 | tail -5; git diff src | grep -nE "^\+.*\s$"
~~~

**Result 57**

~~~
Edited /testbed/src/transformers/models/auto/tokenization_auto.py (1 replacement(s)).
~~~

**Result 58**

~~~
exit code 1, 29.2s
=========================== short test summary info ============================
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_auto_tokenizer_fast_no_slow
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_do_lower_case
FAILED tests/test_tokenization_auto.py::AutoTokenizerTest::test_tokenizer_identifier_non_existent
3 failed, 16 passed, 1 skipped in 6.52s

~~~

**Assistant**

~~~
You can now add custom models to the auto classes, either through a new `register` method or by assigning to the mappings as in v4.9. All the new tests pass. The four remaining failures in the auto test files need files from the Hub, which isn't reachable here, and they failed before my change too.

**Using it**
```python
AutoConfig.register("new-model", NewModelConfig)
AutoModelForSequenceClassification.register(NewModelConfig, NewModel)
AutoTokenizer.register(NewModelConfig, slow_tokenizer_class=..., fast_tokenizer_class=...)
AutoFeatureExtractor.register(NewModelConfig, NewFeatureExtractor)
```

- **All model auto classes:** `register` is on the shared base class, so the PyTorch, TensorFlow and Flax classes all have it. Flax isn't installed here, so I couldn't test that one.
- **Direct assignment works again:** `CONFIG_MAPPING["new-model"] = ...` and `MODEL_FOR_SEQUENCE_CLASSIFICATION_MAPPING[NewModelConfig] = ...`, the two registries named in the issue, were silently ignored before.
- **Loading:** registered classes work with `from_config`, `from_pretrained` and `AutoConfig.for_model`. Tokenizers and feature extractors are found from their own saved config or from the model config. Tokenizers can also be chosen with `tokenizer_type`.
- **Tokenizers in two steps:** the slow and fast versions can be registered together or separately.

**Errors you may see**
- Replacing a class the library already provides raises a `ValueError`, so v4.9-style overrides of built-in models are not possible.
- The check on built-in configs goes by class name. A custom config named `BertConfig`, for example, is refused when you register a model or tokenizer for it.
- `register` also raises a `ValueError` if the config's `model_type`, the model's `config_class`, or the slow and fast tokenizer classes don't match.

**Behaviour change:** iterating directly over a model, tokenizer or feature extractor mapping now gives config classes, the same as `.keys()`. Before, it gave model type strings.

I added an "Extending the Auto Classes" section to `docs/source/model_doc/auto.rst`. `black`, `isort` and `flake8` couldn't run in this environment, so run `make style` before merging.
~~~

Session completed.
