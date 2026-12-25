# huggingface__transformers-24238

Local evaluation result: resolved.

Submitted patch SHA-256: `3d6cf4328708e54b719cd2496a14764539be28773f56efc7357b7a6bd34942b9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; sed -n 440,760p src/transformers/generation/configuration_utils.py; cat tests/generation/test_configuration_utils.py
~~~

**Result 1**

~~~
exit code 0, 0.9s
d7389cd20 fix: TextIteratorStreamer cannot work with pipeline (#23641)
70c799409 Fix README copies
41a8fa4e1 Add the number of `model` test failures to slack CI report (#24207)

        ```python
        >>> from transformers import GenerationConfig

        >>> # Download configuration from huggingface.co and cache.
        >>> generation_config = GenerationConfig.from_pretrained("gpt2")

        >>> # E.g. config was saved using *save_pretrained('./test/saved_model/')*
        >>> generation_config.save_pretrained("./test/saved_model/")
        >>> generation_config = GenerationConfig.from_pretrained("./test/saved_model/")

        >>> # You can also specify configuration names to your generation configuration file
        >>> generation_config.save_pretrained("./test/saved_model/", config_file_name="my_configuration.json")
        >>> generation_config = GenerationConfig.from_pretrained("./test/saved_model/", "my_configuration.json")

        >>> # If you'd like to try a minor variation to an existing configuration, you can also pass generation
        >>> # arguments to `.from_pretrained()`. Be mindful that typos and unused arguments will be ignored
        >>> generation_config, unused_kwargs = GenerationConfig.from_pretrained(
        ...     "gpt2", top_k=1, foo=False, return_unused_kwargs=True
        ... )
        >>> generation_config.top_k
        1

        >>> unused_kwargs
        {'foo': False}
        ```"""
        config_file_name = config_file_name if config_file_name is not None else GENERATION_CONFIG_NAME

        cache_dir = kwargs.pop("cache_dir", None)
        force_download = kwargs.pop("force_download", False)
        resume_download = kwargs.pop("resume_download", False)
        proxies = kwargs.pop("proxies", None)
        use_auth_token = kwargs.pop("use_auth_token", None)
        local_files_only = kwargs.pop("local_files_only", False)
        revision = kwargs.pop("revision", None)
        subfolder = kwargs.pop("subfolder", "")
        from_pipeline = kwargs.pop("_from_pipeline", None)
        from_auto_class = kwargs.pop("_from_auto", False)
        commit_hash = kwargs.pop("_commit_hash", None)

        user_agent = {"file_type": "config", "from_auto_class": from_auto_class}
        if from_pipeline is not None:
            user_agent["using_pipeline"] = from_pipeline

        config_path = os.path.join(pretrained_model_name, config_file_name)
        config_path = str(config_path)

        is_local = os.path.exists(config_path)
        if os.path.isfile(os.path.join(subfolder, config_path)):
            # Special case when config_path is a local file
            resolved_config_file = config_path
            is_local = True
        elif is_remote_url(config_path):
            configuration_file = config_path
            resolved_config_file = download_url(config_path)
        else:
            configuration_file = config_file_name
            try:
                # Load from local folder or from cache or download from model Hub and cache
                resolved_config_file = cached_file(
                    pretrained_model_name,
                    configuration_file,
                    cache_dir=cache_dir,
                    force_download=force_download,
                    proxies=proxies,
                    resume_download=resume_download,
                    local_files_only=local_files_only,
                    use_auth_token=use_auth_token,
                    user_agent=user_agent,
                    revision=revision,
                    subfolder=subfolder,
                    _commit_hash=commit_hash,
                )
                commit_hash = extract_commit_hash(resolved_config_file, commit_hash)
            except EnvironmentError:
                # Raise any environment error raise by `cached_file`. It will have a helpful error message adapted to
                # the original exception.
                raise
            except Exception:
                # For any other exception, we throw a generic error.
                raise EnvironmentError(
                    f"Can't load the configuration of '{pretrained_model_name}'. If you were trying to load it"
                    " from 'https://huggingface.co/models', make sure you don't have a local directory with the same"
                    f" name. Otherwise, make sure '{pretrained_model_name}' is the correct path to a directory"
                    f" containing a {configuration_file} file"
                )

        try:
            # Load config dict
            config_dict = cls._dict_from_json_file(resolved_config_file)
            config_dict["_commit_hash"] = commit_hash
        except (json.JSONDecodeError, UnicodeDecodeError):
            raise EnvironmentError(
                f"It looks like the config file at '{resolved_config_file}' is not a valid JSON file."
            )

        if is_local:
            logger.info(f"loading configuration file {resolved_config_file}")
        else:
            logger.info(f"loading configuration file {configuration_file} from cache at {resolved_config_file}")

        return cls.from_dict(config_dict, **kwargs)

    @classmethod
    def _dict_from_json_file(cls, json_file: Union[str, os.PathLike]):
        with open(json_file, "r", encoding="utf-8") as reader:
            text = reader.read()
        return json.loads(text)

    @classmethod
    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "GenerationConfig":
        """
        Instantiates a [`GenerationConfig`] from a Python dictionary of parameters.

        Args:
            config_dict (`Dict[str, Any]`):
                Dictionary that will be used to instantiate the configuration object.
            kwargs (`Dict[str, Any]`):
                Additional parameters from which to initialize the configuration object.

        Returns:
            [`GenerationConfig`]: The configuration object instantiated from those parameters.
        """
        return_unus
...[3434 characters omitted]...
ibutes that make up this configuration instance in JSON format.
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
                If set to `True`, only the difference between the config instance and the default `GenerationConfig()`
                is serialized to JSON file.
        """
        with open(json_file_path, "w", encoding="utf-8") as writer:
            writer.write(self.to_json_string(use_diff=use_diff))

    @classmethod
    def from_model_config(cls, model_config: PretrainedConfig) -> "GenerationConfig":
        """
        Instantiates a [`GenerationConfig`] from a [`PretrainedConfig`]. This function is useful to convert legacy
        [`PretrainedConfig`] objects, which may contain generation parameters, into a stand-alone [`GenerationConfig`].

        Args:
            model_config (`PretrainedConfig`):
                The model config that will be used to instantiate the generation config.

        Returns:
            [`GenerationConfig`]: The configuration object instantiated from those parameters.
        """
        config_dict = model_config.to_dict()
        config_dict.pop("_from_model_config", None)
        config = cls.from_dict(config_dict, return_unused_kwargs=False, _from_model_config=True)

        # Special case: some models have generation attributes set in the decoder. Use them if still unset in the
        # generation config.
        for decoder_name in ("decoder", "generator", "text_config"):
            if decoder_name in config_dict:
                default_generation_config = GenerationConfig()
                decoder_config = config_dict[decoder_name]
                for attr in config.to_dict().keys():
                    if attr in decoder_config and getattr(config, attr) == getattr(default_generation_config, attr):
                        setattr(config, attr, decoder_config[attr])

        return config

    def update(self, **kwargs):
        """
        Updates attributes of this class instance with attributes from `kwargs` if they match existing atributtes,
        returning all the unused kwargs.

        Args:
            kwargs (`Dict[str, Any]`):
                Dictionary of attributes to tentatively update this class.

        Returns:
            `Dict[str, Any]`: Dictionary containing all the key-value pairs that were not used to update the instance.
        """
        to_remove = []
        for key, value in kwargs.items():
            if hasattr(self, key):
                setattr(self, key, value)
                to_remove.append(key)

        # remove all the attributes that were updated, without modifying the input dict
        unused_kwargs = {key: value for key, value in kwargs.items() if key not in to_remove}
        return unused_kwargs
# coding=utf-8
# Copyright 2022 The HuggingFace Team Inc.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a clone of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

import copy
import tempfile
import unittest

from huggingface_hub import HfFolder, delete_repo
from parameterized import parameterized
from requests.exceptions import HTTPError

from transformers import AutoConfig, GenerationConfig
from transformers.testing_utils import TOKEN, USER, is_staging_test


class GenerationConfigTest(unittest.TestCase):
    @parameterized.expand([(None,), ("foo.json",)])
    def test_save_load_config(self, config_name):
        config = GenerationConfig(
            do_sample=True,
            temperature=0.7,
            length_penalty=1.0,
            bad_words_ids=[[1, 2, 3], [4, 5]],
        )
        with tempfile.TemporaryDirectory() as tmp_dir:
            config.save_pretrained(tmp_dir, config_name=config_name)
            loaded_config = GenerationConfig.from_pretrained(tmp_dir, config_name=config_name)

        # Checks parameters that were specified
        self.assertEqual(loaded_config.do_sample, True)
        self.assertEqual(loaded_config.temperature, 0.7)
        self.assertEqual(loaded_config.length_penalty, 1.0)
        self.assertEqual(loaded_config.bad_words_ids, [[1, 2, 3], [4, 5]])

        # Checks parameters that were not specified (defaults)
        self.assertEqual(loaded_config.top_k, 50)
        self.assertEqual(loaded_config.max_length, 20)
        self.assertEqual(loaded_config.max_time, None)

    def test_from_model_config(self):
        model_config = AutoConfig.from_pretrained("gpt2")
        generation_config_from_model = GenerationConfig.from_model_config(model_config)
        default_generation_config = GenerationConfig()

        # The generation config has loaded a few non-default parameters from the model config
        self.assertNotEqual(generation_config_from_model, default_generation_config)

        # One of those parameters is eos_token_id -- check if it matches
        self.assertNotEqual(generation_config_from_model.eos_token_id, default_generation_config.eos_token_id)
        self.assertEqual(generation_config_from_model.eos_token_id, model_config.eos_token_id)

    def test_update(self):
        generation_config = GenerationConfig()
        update_kwargs = {
            "max_new_tokens": 1024,
            "foo": "bar",
        }
        update_kwargs_copy = copy.deepcopy(update_kwargs)
        unused_kwargs = generation_config.update(**update_kwargs)

        # update_kwargs was not modified (no side effects)
        self.assertEqual(update_kwargs, update_kwargs_copy)

        # update_kwargs was used to update the config on valid attributes
        self.assertEqual(generation_config.max_new_tokens, 1024)

        # `.update()` returns a dictionary of unused kwargs
        self.assertEqual(unused_kwargs, {"foo": "bar"})

    def test_initialize_new_kwargs(self):
        generation_config = GenerationConfig()
        generation_config.foo = "bar"

        with tempfile.TemporaryDirectory("test-generation-config") as tmp_dir:
            generation_config.save_pretrained(tmp_dir)

            new_config = GenerationConfig.from_pretrained(tmp_dir)
        # update_kwargs was used to update the config on valid attributes
        self.assertEqual(new_config.foo, "bar")

        generation_config = GenerationConfig.from_model_config(new_config)
        assert not hasattr(generation_config, "foo")  # no new kwargs should be initialized if from config


@is_staging_test
class ConfigPushToHubTester(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls._token = TOKEN
        HfFolder.save_token(TOKEN)

    @classmethod
    def tearDownClass(cls):
        try:
            delete_repo(token=cls._token, repo_id="test-generation-config")
        except HTTPError:
            pass

        try:
            delete_repo(token=cls._token, repo_id="valid_org/test-generation-config-org")
        except HTTPError:
            pass

    def test_push_to_hub(self):
        config = GenerationConfig(
            do_sample=True,
            temperature=0.7,
            length_penalty=1.0,
        )
        config.push_to_hub("test-generation-config", use_auth_token=self._token)

        new_config = GenerationConfig.from_pretrained(f"{USER}/test-generation-config")
        for k, v in config.to_dict().items():
            if k != "transformers_version":
                self.assertEqual(v, getattr(new_config, k))

        # Reset repo
        delete_repo(token=self._token, repo_id="test-generation-config")

        # Push to hub via save_pretrained
        with tempfile.TemporaryDirectory() as tmp_dir:
            config.save_pretrained(
                tmp_dir, repo_id="test-generation-config", push_to_hub=True, use_auth_token=self._token
            )

        new_config = GenerationConfig.from_pretrained(f"{USER}/test-generation-config")
        for k, v in config.to_dict().items():
            if k != "transformers_version":
                self.assertEqual(v, getattr(new_config, k))

    def test_push_to_hub_in_organization(self):
        config = GenerationConfig(
            do_sample=True,
            temperature=0.7,
            length_penalty=1.0,
        )
        config.push_to_hub("valid_org/test-generation-config-org", use_auth_token=self._token)

        new_config = GenerationConfig.from_pretrained("valid_org/test-generation-config-org")
        for k, v in config.to_dict().items():
            if k != "transformers_version":
                self.assertEqual(v, getattr(new_config, k))

        # Reset repo
        delete_repo(token=self._token, repo_id="valid_org/test-generation-config-org")

        # Push to hub via save_pretrained
        with tempfile.TemporaryDirectory() as tmp_dir:
            config.save_pretrained(
                tmp_dir, repo_id="valid_org/test-generation-config-org", push_to_hub=True, use_auth_token=self._token
            )

        new_config = GenerationConfig.from_pretrained("valid_org/test-generation-config-org")
        for k, v in config.to_dict().items():
            if k != "transformers_version":
                self.assertEqual(v, getattr(new_config, k))

~~~

#### 2. bash

~~~
cd /testbed; grep -n "def from_dict" -A55 src/transformers/configuration_utils.py; grep -rn "GenerationConfig.from_dict\|GenerationConfig.from_model_config\|generation_config.*from_pretrained" src | head -30; grep -n "def from_dict" -r src/transformers --include=*.py | head -40; grep -rn "(\*\*config_dict, \*\*\|_dict, \*\*kwargs)" src/transformers --include=*.py | grep -v "cls.from_dict\|return cls" | head -20; git log --oneline -8 -- src/transformers/generation/configuration_utils.py
~~~

**Result 2**

~~~
exit code 0, 0.9s
678:    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "PretrainedConfig":
679-        """
680-        Instantiates a [`PretrainedConfig`] from a Python dictionary of parameters.
681-
682-        Args:
683-            config_dict (`Dict[str, Any]`):
684-                Dictionary that will be used to instantiate the configuration object. Such a dictionary can be
685-                retrieved from a pretrained checkpoint by leveraging the [`~PretrainedConfig.get_config_dict`] method.
686-            kwargs (`Dict[str, Any]`):
687-                Additional parameters from which to initialize the configuration object.
688-
689-        Returns:
690-            [`PretrainedConfig`]: The configuration object instantiated from those parameters.
691-        """
692-        return_unused_kwargs = kwargs.pop("return_unused_kwargs", False)
693-        # Those arguments may be passed along for our internal telemetry.
694-        # We remove them so they don't appear in `return_unused_kwargs`.
695-        kwargs.pop("_from_auto", None)
696-        kwargs.pop("_from_pipeline", None)
697-        # The commit hash might have been updated in the `config_dict`, we don't want the kwargs to erase that update.
698-        if "_commit_hash" in kwargs and "_commit_hash" in config_dict:
699-            kwargs["_commit_hash"] = config_dict["_commit_hash"]
700-
701-        config = cls(**config_dict)
702-
703-        if hasattr(config, "pruned_heads"):
704-            config.pruned_heads = {int(key): value for key, value in config.pruned_heads.items()}
705-
706-        # Update config with kwargs if needed
707-        if "num_labels" in kwargs and "id2label" in kwargs:
708-            num_labels = kwargs["num_labels"]
709-            id2label = kwargs["id2label"] if kwargs["id2label"] is not None else []
710-            if len(id2label) != num_labels:
711-                raise ValueError(
712-                    f"You passed along `num_labels={num_labels }` with an incompatible id to label map: "
713-                    f"{kwargs['id2label']}. Since those arguments are inconsistent with each other, you should remove "
714-                    "one of them."
715-                )
716-        to_remove = []
717-        for key, value in kwargs.items():
718-            if hasattr(config, key):
719-                setattr(config, key, value)
720-                if key != "torch_dtype":
721-                    to_remove.append(key)
722-        for key in to_remove:
723-            kwargs.pop(key, None)
724-
725-        logger.info(f"Model config {config}")
726-        if return_unused_kwargs:
727-            return config, kwargs
728-        else:
729-            return config
730-
731-    @classmethod
732-    def from_json_file(cls, json_file: Union[str, os.PathLike]) -> "PretrainedConfig":
733-        """
src/transformers/modeling_flax_utils.py:202:        self.generation_config = GenerationConfig.from_model_config(config) if self.can_generate() else None
src/transformers/modeling_flax_utils.py:981:                model.generation_config = GenerationConfig.from_pretrained(
src/transformers/modeling_utils.py:1102:        self.generation_config = GenerationConfig.from_model_config(config) if self.can_generate() else None
src/transformers/modeling_utils.py:2912:                model.generation_config = GenerationConfig.from_pretrained(
src/transformers/generation/utils.py:1257:                new_generation_config = GenerationConfig.from_model_config(self.config)
src/transformers/generation/configuration_utils.py:445:        >>> generation_config = GenerationConfig.from_pretrained("gpt2")
src/transformers/generation/configuration_utils.py:449:        >>> generation_config = GenerationConfig.from_pretrained("./test/saved_model/")
src/transformers/generation/configuration_utils.py:453:        >>> generation_config = GenerationConfig.from_pretrained("./test/saved_model/", "my_configuration.json")
src/transformers/generation/configuration_utils.py:457:        >>> generation_config, unused_kwargs = GenerationConfig.from_pretrained(
src/transformers/generation/tf_utils.py:743:                new_generation_config = GenerationConfig.from_model_config(self.config)
src/transformers/generation/flax_utils.py:316:                new_generation_config = GenerationConfig.from_model_config(self.config)
src/transformers/modeling_tf_utils.py:1173:        self.generation_config = GenerationConfig.from_model_config(config) if self.can_generate() else None
src/transformers/modeling_tf_utils.py:2998:                model.generation_config = GenerationConfig.from_pretrained(
src/transformers/models/mask2former/image_processing_mask2former.py:432:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/detr/image_processing_detr.py:814:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/yolos/image_processing_yolos.py:743:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/maskformer/image_processing_maskformer.py:443:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/flava/image_processing_flava.py:303:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:834:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/beit/image_processing_beit.py:141:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/vilt/image_processing_vilt.py:186:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/segformer/image_processing_segformer.py:129:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:832:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/utils/quantization_config.py:172:    def from_dict(cls, config_dict, return_unused_kwargs, **kwargs):
src/transformers/configuration_utils.py:678:    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "PretrainedConfig":
src/transformers/modelcard.py:222:    def from_dict(cls, json_object):
src/transformers/generation/configuration_utils.py:550:    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "GenerationConfig":
src/transformers/feature_extraction_utils.py:489:    def from_dict(cls, feature_extractor_dict: Dict[str, Any], **kwargs) -> PreTrainedFeatureExtractor:
src/transformers/image_processing_utils.py:321:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/mask2former/image_processing_mask2former.py:442:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/detr/image_processing_detr.py:825:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/yolos/image_processing_yolos.py:754:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/auto/feature_extraction_auto.py:342:            return feature_extractor_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/feature_extraction_auto.py:344:            return feature_extractor_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/feature_extraction_auto.py:348:            return feature_extractor_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/image_processing_auto.py:367:            return image_processor_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/image_processing_auto.py:369:            return image_processor_class.from_dict(config_dict, **kwargs)
src/transformers/models/auto/image_processing_auto.py:373:            return image_processor_class.from_dict(config_dict, **kwargs)
src/transformers/models/maskformer/image_processing_maskformer.py:453:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/flava/image_processing_flava.py:313:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:845:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/beit/image_processing_beit.py:149:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/vilt/image_processing_vilt.py:195:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/segformer/image_processing_segformer.py:138:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:843:        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/generation/configuration_utils.py:574:        config = cls(**config_dict, **kwargs)
e4a97f82b Generate: assisted generation with sample (take 2) (#22949)
8eb38f638 [Pix2struct] Simplify generation (#22527)
321b0908d docs: Fix broken link to generation strategies (#22623)
1567bef3b Generate: PT Dynamo without graph breaks in the main greedy/sample loop (#21648)
aaf6795f9 Fix typo in documentation. (#21632)
6f79d2644 Update quality tooling for formatting (#21480)
f21af2627 🚨🚨 Generate: standardize beam search behavior across frameworks (#21368)
42b60f8b0 Generate: Relaxed `max_length` and `max_new_tokens` coexistence (#21347)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 212,345p src/transformers/generation/configuration_utils.py; echo =======; sed -n 548,640p src/transformers/generation/configuration_utils.py; sed -n 165,205p src/transformers/utils/quantization_config.py
~~~

**Result 3**

~~~
exit code 0, 0.2s
            If set to int > 0, all ngrams of that size that occur in the `encoder_input_ids` cannot occur in the
            `decoder_input_ids`.
        decoder_start_token_id (`int`, *optional*):
            If an encoder-decoder model starts decoding with a different token than *bos*, the id of that token.

        > Wild card

        generation_kwargs:
            Additional generation kwargs will be forwarded to the `generate` function of the model. Kwargs that are not
            present in `generate`'s signature will be used in the model forward pass.
    """

    def __init__(self, **kwargs):
        # Parameters that control the length of the output
        self.max_length = kwargs.pop("max_length", 20)
        self.max_new_tokens = kwargs.pop("max_new_tokens", None)
        self.min_length = kwargs.pop("min_length", 0)
        self.min_new_tokens = kwargs.pop("min_new_tokens", None)
        self.early_stopping = kwargs.pop("early_stopping", False)
        self.max_time = kwargs.pop("max_time", None)

        # Parameters that control the generation strategy used
        self.do_sample = kwargs.pop("do_sample", False)
        self.num_beams = kwargs.pop("num_beams", 1)
        self.num_beam_groups = kwargs.pop("num_beam_groups", 1)
        self.penalty_alpha = kwargs.pop("penalty_alpha", None)
        self.use_cache = kwargs.pop("use_cache", True)

        # Parameters for manipulation of the model output logits
        self.temperature = kwargs.pop("temperature", 1.0)
        self.top_k = kwargs.pop("top_k", 50)
        self.top_p = kwargs.pop("top_p", 1.0)
        self.typical_p = kwargs.pop("typical_p", 1.0)
        self.epsilon_cutoff = kwargs.pop("epsilon_cutoff", 0.0)
        self.eta_cutoff = kwargs.pop("eta_cutoff", 0.0)
        self.diversity_penalty = kwargs.pop("diversity_penalty", 0.0)
        self.repetition_penalty = kwargs.pop("repetition_penalty", 1.0)
        self.encoder_repetition_penalty = kwargs.pop("encoder_repetition_penalty", 1.0)
        self.length_penalty = kwargs.pop("length_penalty", 1.0)
        self.no_repeat_ngram_size = kwargs.pop("no_repeat_ngram_size", 0)
        self.bad_words_ids = kwargs.pop("bad_words_ids", None)
        self.force_words_ids = kwargs.pop("force_words_ids", None)
        self.renormalize_logits = kwargs.pop("renormalize_logits", False)
        self.constraints = kwargs.pop("constraints", None)
        self.forced_bos_token_id = kwargs.pop("forced_bos_token_id", None)
        self.forced_eos_token_id = kwargs.pop("forced_eos_token_id", None)
        self.remove_invalid_values = kwargs.pop("remove_invalid_values", False)
        self.exponential_decay_length_penalty = kwargs.pop("exponential_decay_length_penalty", None)
        self.suppress_tokens = kwargs.pop("suppress_tokens", None)
        self.begin_suppress_tokens = kwargs.pop("begin_suppress_tokens", None)
        self.forced_decoder_ids = kwargs.pop("forced_decoder_ids", None)

        # Parameters that define the output variables of `generate`
        self.num_return_sequences = kwargs.pop("num_return_sequences", 1)
        self.output_attentions = kwargs.pop("output_attentions", False)
        self.output_hidden_states = kwargs.pop("output_hidden_states", False)
        self.output_scores = kwargs.pop("output_scores", False)
        self.return_dict_in_generate = kwargs.pop("return_dict_in_generate", False)

        # Special tokens that can be used at generation time
        self.pad_token_id = kwargs.pop("pad_token_id", None)
        self.bos_token_id = kwargs.pop("bos_token_id", None)
        self.eos_token_id = kwargs.pop("eos_token_id", None)

        # Generation parameters exclusive to encoder-decoder models
        self.encoder_no_repeat_ngram_size = kwargs.pop("encoder_no_repeat_ngram_size", 0)
        self.decoder_start_token_id = kwargs.pop("decoder_start_token_id", None)

        # Wild card
        self.generation_kwargs = kwargs.pop("generation_kwargs", {})

        # The remaining attributes do not parametrize `.generate()`, but are informative and/or used by the the hub
        # interface.
        self._from_model_config = kwargs.pop("_from_model_config", False)
        self._commit_hash = kwargs.pop("_commit_hash", None)
        self.transformers_version = kwargs.pop("transformers_version", __version__)

        # Additional attributes without default values
        if not self._from_model_config:
            # we don't want to copy values from the model config if we're initializing a `GenerationConfig` from a model's default configuration file
            for key, value in kwargs.items():
                try:
                    setattr(self, key, value)
                except AttributeError as err:
                    logger.error(f"Can't set {key} with value {value} for {self}")
                    raise err

        # Validate the values of the attributes
        self.validate()

    def __eq__(self, other):
        if not isinstance(other, GenerationConfig):
            return False

        self_dict = self.__dict__.copy()
        other_dict = other.__dict__.copy()
        # ignore metadata
        for metadata_field in ("_from_model_config", "_commit_hash", "transformers_version"):
            self_dict.pop(metadata_field, None)
            other_dict.pop(metadata_field, None)
        return self_dict == other_dict

    def __repr__(self):
        return f"{self.__class__.__name__} {self.to_json_string()}"

    def validate(self):
        """
        Validates the values of the attributes of the GenerationConfig instance, and raises a `ValueError` if any of
        the values are invalid.
        """
        if self.early_stopping not in {True, False, "never"}:
            raise ValueError(f"`early_stopping` must be a boolean or 'never', but is {self.early_stopping}.")

    def save_pretrained(
        self,
        save_directory: Union[str, os.PathLike],
        config_file_name: Optional[Union[str, os.PathLike]] = None,
        push_to_hub: bool = False,
        **kwargs,
    ):
        r"""
        Save a generation configuration object to the directory `save_directory`, so that it can be re-loaded using the
        [`~GenerationConfig.from_pretrained`] class method.

        Args:
            save_directory (`str` or `os.PathLike`):
                Directory where the configuration JSON file will be saved (will be created if it does not exist).
            config_file_name (`str` or `os.PathLike`, *optional*, defaults to `"generation_config.json"`):
                Name of the generation configuration JSON file to be saved in `save_directory`.
            push_to_hub (`bool`, *optional*, defaults to `False`):
                Whether or not to push your model to the Hugging Face model hub after saving it. You can specify the
                repository you want to push to with `repo_id` (will default to the name of `save_directory` in your
                namespace).
            kwargs:
 =======

    @classmethod
    def from_dict(cls, config_dict: Dict[str, Any], **kwargs) -> "GenerationConfig":
        """
        Instantiates a [`GenerationConfig`] from a Python dictionary of parameters.

        Args:
            config_dict (`Dict[str, Any]`):
                Dictionary that will be used to instantiate the configuration object.
            kwargs (`Dict[str, Any]`):
                Additional parameters from which to initialize the configuration object.

        Returns:
            [`GenerationConfig`]: The configuration object instantiated from those parameters.
        """
        return_unused_kwargs = kwargs.pop("return_unused_kwargs", False)
        # Those arguments may be passed along for our internal telemetry.
        # We remove them so they don't appear in `return_unused_kwargs`.
        kwargs.pop("_from_auto", None)
        kwargs.pop("_from_pipeline", None)
        # The commit hash might have been updated in the `config_dict`, we don't want the kwargs to erase that update.
        if "_commit_hash" in kwargs and "_commit_hash" in config_dict:
            kwargs["_commit_hash"] = config_dict["_commit_hash"]

        # remove all the arguments that are in the config_dict

        config = cls(**config_dict, **kwargs)
        unused_kwargs = config.update(**kwargs)

        logger.info(f"Generate config {config}")
        if return_unused_kwargs:
            return config, unused_kwargs
        else:
            return config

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
                self.dict_torch_dtype_to_str(value)

    def to_diff_dict(self) -> Dict[str, Any]:
        """
        Removes all attributes from config which correspond to the default config attributes for better readability and
        serializes to a Python dictionary.

        Returns:
            `Dict[str, Any]`: Dictionary of all the attributes that make up this configuration instance,
        """
        config_dict = self.to_dict()

        # get the default config dict
        default_config_dict = GenerationConfig().to_dict()

        serializable_config_dict = {}

        # only serialize values that differ from the default config
        for key, value in config_dict.items():
            if key not in default_config_dict or key == "transformers_version" or value != default_config_dict[key]:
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
        if "_commit_hash" in output:
            del output["_commit_hash"]

        # Transformers version when serializing this file
        output["transformers_version"] = __version__

        self.dict_torch_dtype_to_str(output)
        return output

    def to_json_string(self, use_diff: bool = True) -> str:
        """
        Serializes this instance to a JSON string.

        Args:
            use_diff (`bool`, *optional*, defaults to `True`):
            return "fp4"
        elif self.load_in_4bit and self.bnb_4bit_quant_type == "nf4":
            return "nf4"
        else:
            return None

    @classmethod
    def from_dict(cls, config_dict, return_unused_kwargs, **kwargs):
        """
        Instantiates a [`BitsAndBytesConfig`] from a Python dictionary of parameters.

        Args:
            config_dict (`Dict[str, Any]`):
                Dictionary that will be used to instantiate the configuration object.
            return_unused_kwargs (`bool`):
                Whether or not to return a list of unused keyword arguments. Used for `from_pretrained` method in
                `PreTrainedModel`.
            kwargs (`Dict[str, Any]`):
                Additional parameters from which to initialize the configuration object.

        Returns:
            [`BitsAndBytesConfig`]: The configuration object instantiated from those parameters.
        """

        config = cls(**config_dict)

        to_remove = []
        for key, value in kwargs.items():
            if hasattr(config, key):
                setattr(config, key, value)
                to_remove.append(key)
        for key in to_remove:
            kwargs.pop(key, None)

        if return_unused_kwargs:
            return config, kwargs
        else:
            return config

    def to_json_file(self, json_file_path: Union[str, os.PathLike]):
        """

~~~

#### 4. bash

~~~
cd /testbed; sed -n 2895,2940p src/transformers/modeling_utils.py; git log --oneline -S"def test_initialize_new_kwargs" -- tests/generation/test_configuration_utils.py; git log --oneline -S"_from_model_config" -- src/transformers/generation/configuration_utils.py; grep -rn "generation_config" tests/test_modeling_utils.py tests/generation/test_utils.py | grep from_ ; python -m pytest tests/generation/test_configuration_utils.py -q 2>&1 | tail -8
~~~

**Result 4**

~~~
exit code 0, 6.7s
                is_quantized=(load_in_8bit or load_in_4bit),
                keep_in_fp32_modules=keep_in_fp32_modules,
            )

        model.is_loaded_in_4bit = load_in_4bit
        model.is_loaded_in_8bit = load_in_8bit
        model.is_quantized = load_in_8bit or load_in_4bit

        # make sure token embedding weights are still tied if needed
        model.tie_weights()

        # Set model in evaluation mode to deactivate DropOut modules by default
        model.eval()

        # If it is a model with generation capabilities, attempt to load the generation config
        if model.can_generate():
            try:
                model.generation_config = GenerationConfig.from_pretrained(
                    pretrained_model_name_or_path,
                    cache_dir=cache_dir,
                    force_download=force_download,
                    resume_download=resume_download,
                    proxies=proxies,
                    local_files_only=local_files_only,
                    use_auth_token=use_auth_token,
                    revision=revision,
                    subfolder=subfolder,
                    _from_auto=from_auto_class,
                    _from_pipeline=from_pipeline,
                    **kwargs,
                )
            except (OSError, TypeError):
                logger.info(
                    "Generation config file not found, using a generation config created from the model config."
                )
                pass

        # Dispatch model with hooks on all devices if necessary
        if device_map is not None:
            kwargs = {"device_map": device_map, "offload_dir": offload_folder, "offload_index": offload_index}
            if "skip_keys" in inspect.signature(dispatch_model).parameters:
                kwargs["skip_keys"] = model._skip_keys_device_placement
            dispatch_model(model, **kwargs)

        if output_loading_info:
            if loading_info is None:
94a7edd93 [GenerationConfig] add additional kwargs handling (#21269)
94a7edd93 [GenerationConfig] add additional kwargs handling (#21269)
4bc723f87 Generate: use `GenerationConfig` as the basis for `.generate()` parametrization (#20388)
/usr/bin/grep: tests/test_modeling_utils.py: No such file or directory
    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

tests/generation/test_configuration_utils.py::GenerationConfigTest::test_from_model_config
  /usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possible. If you want to force a new download, use `force_download=True`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
5 passed, 2 skipped, 2 warnings in 0.23s

~~~

**Assistant**

~~~
The bug is in `GenerationConfig.from_dict`; the sibling `from_dict` methods build from the dict alone and then apply the overrides. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/generation/test_configuration_utils.py",
 "old": "        assert not hasattr(generation_config, \"foo\")  # no new kwargs should be initialized if from config\n\n",
 "new": "        assert not hasattr(generation_config, \"foo\")  # no new kwargs should be initialized if from config\n\n    def test_kwarg_override_from_pretrained(self):\n        \"\"\"Tests that attributes present in the saved file can be overridden at `from_pretrained` time.\"\"\"\n        config = GenerationConfig(\n            decoder_start_token_id=0,\n            eos_token_id=1,\n            length_penalty=0,\n            max_length=32,\n            num_beams=2,\n            num_return_sequences=2,\n            output_scores=True,\n            pad_token_id=0,\n            return_dict_in_generate=True,\n        )\n        config.foo = \"bar\"\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            config.save_pretrained(tmp_dir)\n            loaded_config = GenerationConfig.from_pretrained(tmp_dir, num_beams=4)\n            # back to a default value, to `None`, a custom attribute, and an attribute that is not in the file\n            other_config, unused_kwargs = GenerationConfig.from_pretrained(\n                tmp_dir, num_beams=1, eos_token_id=None, foo=\"baz\", top_k=1, return_unused_kwargs=True\n            )\n\n        self.assertEqual(loaded_config.num_beams, 4)\n        # Parameters that were not overridden come from the file, or are the defaults\n        self.assertEqual(loaded_config.max_length, 32)\n        self.assertEqual(loaded_config.num_return_sequences, 2)\n        self.assertEqual(loaded_config.foo, \"bar\")\n        self.assertEqual(loaded_config.top_k, 50)\n\n        self.assertEqual(other_config.num_beams, 1)\n        self.assertIsNone(other_config.eos_token_id)\n        self.assertEqual(other_config.foo, \"baz\")\n        self.assertEqual(other_config.top_k, 1)\n        self.assertEqual(other_config.max_length, 32)\n        self.assertEqual(unused_kwargs, {})\n\n    def test_kwarg_override_from_dict(self):\n        config_dict = {\"num_beams\": 2, \"max_length\": 32, \"_commit_hash\": \"new\"}\n        config_dict_copy = copy.deepcopy(config_dict)\n        config = GenerationConfig.from_dict(config_dict, num_beams=4, _commit_hash=\"old\")\n\n        self.assertEqual(config.num_beams, 4)\n        self.assertEqual(config.max_length, 32)\n        # the commit hash in the dictionary takes precedence\n        self.assertEqual(config._commit_hash, \"new\")\n        # the input dictionary was not modified (no side effects)\n        self.assertEqual(config_dict, config_dict_copy)\n\n    def test_kwarg_override_is_validated(self):\n        # an invalid value in the dictionary can be fixed by an override, and an invalid override is rejected\n        config = GenerationConfig.from_dict({\"early_stopping\": \"foo\"}, early_stopping=True)\n        self.assertEqual(config.early_stopping, True)\n        with self.assertRaises(ValueError):\n            GenerationConfig.from_dict({\"early_stopping\": True}, early_stopping=\"foo\")\n\n"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/generation/test_configuration_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest tests/generation/test_configuration_utils.py -q 2>&1 | grep -E "Error|passed|failed"
~~~

**Result 6**

~~~
exit code 0, 4.2s
        # Those arguments may be passed along for our internal telemetry.
E       TypeError: transformers.generation.configuration_utils.GenerationConfig() got multiple values for keyword argument 'num_beams'
src/transformers/generation/configuration_utils.py:574: TypeError
        # Those arguments may be passed along for our internal telemetry.
E       TypeError: transformers.generation.configuration_utils.GenerationConfig() got multiple values for keyword argument 'num_beams'
src/transformers/generation/configuration_utils.py:574: TypeError
        # Those arguments may be passed along for our internal telemetry.
E       TypeError: transformers.generation.configuration_utils.GenerationConfig() got multiple values for keyword argument 'early_stopping'
src/transformers/generation/configuration_utils.py:574: TypeError
3 failed, 5 passed, 2 skipped, 2 warnings in 0.22s

~~~

**Assistant**

~~~
All three fail with the error from the issue, so I'll fix the source.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/src/transformers/generation/configuration_utils.py",
 "old": "        # remove all the arguments that are in the config_dict\n\n        config = cls(**config_dict, **kwargs)\n",
 "new": "        # `kwargs` take precedence over the values in `config_dict`. They are passed at initialization time so that\n        # additional attributes, which have no default value, can also be set through them.\n        config = cls(**{**config_dict, **kwargs})\n"
}
~~~

**Result 7**

~~~
Edited /testbed/src/transformers/generation/configuration_utils.py (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/generation/test_configuration_utils.py tests/test_configuration_common.py tests/test_configuration_utils.py tests/models/gpt2/test_modeling_gpt2.py tests/models/t5/test_modeling_t5.py -q 2>&1 | grep -E \"^FAILED|^ERROR|Error|passed|failed\" | tail -20; python -m black --check src/transformers/generation/configuration_utils.py tests/generation/test_configuration_utils.py; git status --short",
 "timeout_s": 1500
}
~~~

**Result 8**

~~~
exit code 0, 5.7s
ERROR: file or directory not found: tests/test_configuration_utils.py
All done! ✨ 🍰 ✨
2 files would be left unchanged.
 M src/transformers/generation/configuration_utils.py
 M tests/generation/test_configuration_utils.py

~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/generation/test_configuration_utils.py -q 2>&1 | tail -1;  python -m pytest tests/models/gpt2/test_modeling_gpt2.py tests/models/t5/test_modeling_t5.py tests/generation -q 2>&1 | grep -E \"^FAILED|^ERROR|passed|failed\" | tail -20",
 "timeout_s": 1500
}
~~~

**Result 9**

~~~
exit code 0, 173.2s
8 passed, 2 skipped, 2 warnings in 0.26s
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_generate_too_many_encoder_kwargs
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_generate_vision2text_conditioning
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_beam_search
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_greedy
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_group_beam_search
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_length_backward_compat_sample
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_length_warning_if_different
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_new_tokens_decoder_only
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_max_new_tokens_encoder_decoder
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_model_kwarg_encoder_signature_filtering
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_stop_sequence_stopping_criteria
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_beam_sample_encoder_decoder
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_decoder_only
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_beam_search_encoder_decoder_with_eos
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_greedy_search
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_greedy_search_normalized
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_transition_scores_group_beam_search_encoder_decoder
FAILED tests/generation/test_utils.py::GenerationIntegrationTests::test_validate_generation_inputs
59 failed, 224 passed, 181 skipped, 103 warnings in 162.32s (0:02:42)

~~~

**Assistant**

~~~
These failures are probably Hub downloads with no network. I'll check by running the same tests on a clean copy of HEAD.
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; T=\"tests/models/gpt2/test_modeling_gpt2.py tests/models/t5/test_modeling_t5.py tests/generation\"\nmkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base\npython -m pytest $T -q -p no:cacheprovider > /tmp/new.txt 2>&1 \ncd /tmp/base && PYTHONPATH=/tmp/base/src python -c 'import transformers; print(transformers.__file__)'\nPYTHONPATH=/tmp/base/src python -m pytest $T -q -p no:cacheprovider > /tmp/old.txt 2>&1\nfor f in old new; do grep -E \"^FAILED\" /tmp/$f.txt | sed 's/ - .*//' | sort > /tmp/$f.f; tail -1 /tmp/$f.txt; grep -E \"^E  +[A-Za-z_.]*(Error|Exception)\" /tmp/$f.txt | cut -c1-110 | sort | uniq -c | sort -rn | head -8; done\ndiff /tmp/old.f /tmp/new.f && echo same failures\nrm -rf /tmp/base; cd /testbed; git status --short",
 "timeout_s": 1800
}
~~~

**Result 10**

~~~
exit code 0, 405.2s
/tmp/base/src/transformers/__init__.py
59 failed, 221 passed, 181 skipped, 103 warnings in 187.45s (0:03:07)
     35 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in th
     35 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk ca
      7 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-bart'. If you were trying to lo
      5 E           ImportError:
      4 E   AssertionError: Couldn't serialize / deserialize the traced model: Could not generate input named input_id
      4 E               RuntimeError: Could not generate input named input_ids for because root is not a transformers.
      2 E           OSError: Can't load tokenizer for 'sshleifer/bart-tiny-random'. If you were trying to load it from
      2 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-GPT2ForSequenceClassification'.
59 failed, 224 passed, 181 skipped, 103 warnings in 169.72s (0:02:49)
     35 E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in th
     35 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk ca
      7 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-bart'. If you were trying to lo
      5 E           ImportError:
      4 E   AssertionError: Couldn't serialize / deserialize the traced model: Could not generate input named input_id
      4 E               RuntimeError: Could not generate input named input_ids for because root is not a transformers.
      2 E           OSError: Can't load tokenizer for 'sshleifer/bart-tiny-random'. If you were trying to load it from
      2 E           OSError: Can't load tokenizer for 'hf-internal-testing/tiny-random-GPT2ForSequenceClassification'.
same failures
 M src/transformers/generation/configuration_utils.py
 M tests/generation/test_configuration_utils.py

~~~

**Assistant**

~~~
`GenerationConfig.from_pretrained("My-model", num_beams=num_beams)` now works when the saved config already sets `num_beams`, and the value you pass wins. The same holds for every other parameter, and for `GenerationConfig.from_dict`.

**Cause:** as the issue suspected, `from_dict` called `cls(**config_dict, **kwargs)`, which raises a `TypeError` as soon as a key is in both.

**Fix:** in `src/transformers/generation/configuration_utils.py`, the two are now merged before the config is created, with `kwargs` taking precedence. The input dictionary isn't modified, and a `_commit_hash` in the dictionary still wins over one passed as an argument.

**Tests:** I added three tests to `tests/generation/test_configuration_utils.py`. They failed with the issue's error before the fix and pass now:
- **Overrides on load:** the issue's config with `num_beams` overridden, plus overriding with a default value, with `None`, for a custom attribute, and for a parameter not in the file.
- **`from_dict`:** the override applies, the commit hash is kept and the input dictionary is unchanged.
- **Validation:** it runs on the merged values, so an invalid override is still rejected.

I also ran the generation, GPT-2 and T5 tests. 59 fail, and the same 59 fail on a clean copy of the original code. Most of them need to download from the Hub, which isn't possible here; the rest are import and model-tracing errors.

**Effect on model loading:** `from_pretrained` on a model catches `TypeError` when it loads the generation config. An override that clashed with the file used to make it silently fall back to a config built from the model config. It now uses the generation config file with your override applied.

**Not changed:** the docstring says unknown arguments such as `foo=False` come back in `unused_kwargs`. In practice they are set on the config and `unused_kwargs` is empty. That comes from an earlier change (#21269) and is separate from this issue.
~~~

Session completed.
