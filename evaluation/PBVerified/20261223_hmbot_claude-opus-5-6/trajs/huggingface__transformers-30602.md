# huggingface__transformers-30602

Local evaluation result: resolved.

Submitted patch SHA-256: `e0eea774fda70f86518fb3e9a42c4114dc3180da8418019890df3a061b7d5160`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -rn "no file named\|appear to have a file named\|file named" src/transformers --include=*.py | head -60; grep -rnE "no file named|have a file named|Error no file" tests | head -40
~~~

**Result 1**

~~~
exit code 0, 0.5s
c681b58b0 Bump torch from 1.9.0+cpu to 1.13.1 in /examples/flax/vision (#21168)
3a36597a5 Bump pillow from 10.0.1 to 10.2.0 in /examples/research_projects/decision_transformer (#28655)
4f3c7af48 Bump torch from 1.9.0+cpu to 1.13.1 in /examples/research_projects/jax-projects/hybrid_clip (#21167)
src/transformers/models/wav2vec2/modeling_wav2vec2.py:1673:                        f" directory containing a file named {filepath}."
src/transformers/models/wav2vec2/modeling_wav2vec2.py:1711:                    f" directory containing a file named {filepath}."
src/transformers/models/auto/auto_factory.py:109:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/models/auto/auto_factory.py:214:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/models/auto/auto_factory.py:313:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/models/rag/retrieval_rag.py:121:                f"- '{index_path}' is a correct remote path to a directory containing a file named {filename}\n\n"
src/transformers/models/rag/retrieval_rag.py:122:                f"- or '{index_path}' is the correct path to a directory containing a file named {filename}.\n\n"
src/transformers/utils/hub.py:370:                    f"{path_or_repo_id} does not appear to have a file named {full_filename}. Checkout "
src/transformers/utils/hub.py:443:            f" cached files and it looks like {path_or_repo_id} is not the path to a directory containing a file named"
src/transformers/utils/hub.py:453:            f"{path_or_repo_id} does not appear to have a file named {full_filename}. Checkout "
src/transformers/utils/hub.py:1056:                f"{pretrained_model_name_or_path} does not appear to have a file named {shard_filename} which is "
src/transformers/utils/import_utils.py:1079:Note that if you have a local folder named `datasets` or a local python file named `datasets.py` in your current
src/transformers/modeling_flax_utils.py:580:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/modeling_flax_utils.py:754:                        f"Error no file named {FLAX_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} "
src/transformers/modeling_flax_utils.py:760:                        f"Error no file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory "
src/transformers/modeling_flax_utils.py:834:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_flax_utils.py:840:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_flax_utils.py:846:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_flax_utils.py:859:                        f" directory containing a file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}."
src/transformers/tools/agents.py:203:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:207:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:389:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:393:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:497:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:501:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:607:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:611:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:677:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/agents.py:681:            actual prompt template or a repo ID (on the Hugging Face Hub). The prompt should be in a file named
src/transformers/tools/base.py:128:        - a config file named `tool_config.json`
src/transformers/modeling_utils.py:2776:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/modeling_utils.py:3249:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3255:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3261:                        f"Error no file named {_add_variant(SAFE_WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3266:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},"
src/transformers/modeling_utils.py:3332:                                    f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_utils.py:3392:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_utils.py:3398:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_utils.py:3406:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_utils.py:3412:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_utils.py:3426:                        f" directory containing a file named {_add_variant(WEIGHTS_NAME, variant)},"
src/transformers/modeling_tf_utils.py:2595:                      configuration JSON file named *config.json* is found in the directory.
src/transformers/modeling_tf_utils.py:2784:                        f"Error no file named {SAFE_WEIGHTS_NAME} or {SAFE_WEIGHTS_INDEX_NAME} found in directory {pretrained_model_name_or_path}. "
src/transformers/modeling_tf_utils.py:2792:                        f"Error no file named {TF2_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} "
src/transformers/modeling_tf_utils.py:2798:                        f"Error no file named {TF2_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory "
src/transformers/modeling_tf_utils.py:2872:                                f"{pretrained_model_name_or_path} does not appear to have a file named"
src/transformers/modeling_tf_utils.py:2878:                                f"{pretrained_model_name_or_path} does not appear to have a file named {WEIGHTS_NAME},"
src/transformers/modeling_tf_utils.py:2893:                        f" directory containing a file named {WEIGHTS_NAME}, {TF2_WEIGHTS_NAME} or {TF_WEIGHTS_NAME}"
src/transformers/commands/add_new_model_like.py:1140:            Will default to the a file named `{new_model_patterns.model_type}.md` in the same folder as `module_file`.
tests/models/auto/test_modeling_tf_auto.py:287:            "hf-internal-testing/config-no-model does not appear to have a file named pytorch_model.bin",
tests/models/auto/test_feature_extraction_auto.py:98:            "hf-internal-testing/config-no-model does not appear to have a file named preprocessor_config.json.",
tests/models/auto/test_modeling_auto.py:486:            "hf-internal-testing/config-no-model does not appear to have a file named pytorch_model.bin",
tests/models/auto/test_modeling_flax_auto.py:96:            "hf-internal-testing/config-no-model does not appear to have a file named flax_model.msgpack",
tests/models/auto/test_configuration_auto.py:110:            "hf-internal-testing/no-config-test-repo does not appear to have a file named config.json.",
tests/models/auto/test_image_processing_auto.py:132:            "hf-internal-testing/config-no-model does not appear to have a file named preprocessor_config.json.",
tests/utils/test_hub_utils.py:71:        with self.assertRaisesRegex(EnvironmentError, "does not appear to have a file named"):
tests/utils/test_hub_utils.py:75:        with self.assertRaisesRegex(EnvironmentError, "does not appear to have a file named"):
tests/test_modeling_utils.py:976:        self.assertTrue("does not appear to have a file named pytorch_model.bin" in str(env_error.exception))

~~~

#### 2. bash

~~~
cd /testbed; grep -n "use_safetensors\|_add_variant(" src/transformers/modeling_utils.py src/transformers/modeling_tf_utils.py src/transformers/modeling_flax_utils.py
~~~

**Result 2**

~~~
exit code 0, 0.2s
src/transformers/modeling_utils.py:903:def _add_variant(weights_name: str, variant: Optional[str] = None) -> str:
src/transformers/modeling_utils.py:2555:            weights_name = _add_variant(weights_name, variant)
src/transformers/modeling_utils.py:2595:            save_index_file = os.path.join(save_directory, _add_variant(save_index_file, variant))
src/transformers/modeling_utils.py:2728:        use_safetensors: bool = None,
src/transformers/modeling_utils.py:2900:            use_safetensors (`bool`, *optional*, defaults to `None`):
src/transformers/modeling_utils.py:3006:        if use_safetensors is None and not is_safetensors_available():
src/transformers/modeling_utils.py:3007:            use_safetensors = False
src/transformers/modeling_utils.py:3212:                elif use_safetensors is not False and os.path.isfile(
src/transformers/modeling_utils.py:3213:                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_NAME, variant))
src/transformers/modeling_utils.py:3217:                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_NAME, variant)
src/transformers/modeling_utils.py:3219:                elif use_safetensors is not False and os.path.isfile(
src/transformers/modeling_utils.py:3221:                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)
src/transformers/modeling_utils.py:3226:                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)
src/transformers/modeling_utils.py:3230:                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_NAME, variant))
src/transformers/modeling_utils.py:3234:                        pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_NAME, variant)
src/transformers/modeling_utils.py:3237:                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_INDEX_NAME, variant))
src/transformers/modeling_utils.py:3241:                        pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_INDEX_NAME, variant)
src/transformers/modeling_utils.py:3249:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3255:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3259:                elif use_safetensors:
src/transformers/modeling_utils.py:3261:                        f"Error no file named {_add_variant(SAFE_WEIGHTS_NAME, variant)} found in directory"
src/transformers/modeling_utils.py:3266:                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},"
src/transformers/modeling_utils.py:3290:                elif use_safetensors is not False:
src/transformers/modeling_utils.py:3291:                    filename = _add_variant(SAFE_WEIGHTS_NAME, variant)
src/transformers/modeling_utils.py:3293:                    filename = _add_variant(WEIGHTS_NAME, variant)
src/transformers/modeling_utils.py:3315:                    if resolved_archive_file is None and filename == _add_variant(SAFE_WEIGHTS_NAME, variant):
src/transformers/modeling_utils.py:3319:                            _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant),
src/transformers/modeling_utils.py:3324:                        elif use_safetensors:
src/transformers/modeling_utils.py:3333:                                    f" {_add_variant(SAFE_WEIGHTS_NAME, variant)} or {_add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)} "
src/transformers/modeling_utils.py:3335:                                    "been saved with `safe_serialization=True` or do not set `use_safetensors=True`."
src/transformers/modeling_utils.py:3339:                            filename = _add_variant(WEIGHTS_NAME, variant)
src/transformers/modeling_utils.py:3343:                    if resolved_archive_file is None and filename == _add_variant(WEIGHTS_NAME, variant):
src/transformers/modeling_utils.py:3347:                            _add_variant(WEIGHTS_INDEX_NAME, variant),
src/transformers/modeling_utils.py:3393:                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for TensorFlow weights."
src/transformers/modeling_utils.py:3399:                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for Flax weights. Use"
src/transformers/modeling_utils.py:3407:                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file without the variant"
src/transformers/modeling_utils.py:3413:                                f" {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or"
src/transformers/modeling_utils.py:3426:                        f" directory containing a file named {_add_variant(WEIGHTS_NAME, variant)},"
src/transformers/modeling_tf_utils.py:2553:        use_safetensors: bool = None,
src/transformers/modeling_tf_utils.py:2645:            use_safetensors (`bool`, *optional*, defaults to `None`):
src/transformers/modeling_tf_utils.py:2720:        if use_safetensors is None and not is_safetensors_available():
src/transformers/modeling_tf_utils.py:2721:            use_safetensors = False
src/transformers/modeling_tf_utils.py:2762:                elif use_safetensors is not False and os.path.isfile(
src/transformers/modeling_tf_utils.py:2767:                elif use_safetensors is not False and os.path.isfile(
src/transformers/modeling_tf_utils.py:2782:                elif use_safetensors:
src/transformers/modeling_tf_utils.py:2786:                        f"set `use_safetensors=True`."
src/transformers/modeling_tf_utils.py:2814:                elif use_safetensors is not False:

~~~

#### 3. bash

~~~
cd /testbed; sed -n 3165,3435p src/transformers/modeling_utils.py
~~~

**Result 3**

~~~
exit code 0, 0.2s

        if hf_quantizer is not None:
            hf_quantizer.validate_environment(
                torch_dtype=torch_dtype, from_tf=from_tf, from_flax=from_flax, device_map=device_map
            )
            torch_dtype = hf_quantizer.update_torch_dtype(torch_dtype)
            device_map = hf_quantizer.update_device_map(device_map)

            # In order to ensure popular quantization methods are supported. Can be disable with `disable_telemetry`
            user_agent["quant"] = hf_quantizer.quantization_config.quant_method.value

            # Force-set to `True` for more mem efficiency
            if low_cpu_mem_usage is None:
                low_cpu_mem_usage = True
                logger.warning("`low_cpu_mem_usage` was None, now set to True since model is quantized.")
        is_quantized = hf_quantizer is not None

        # This variable will flag if we're loading a sharded checkpoint. In this case the archive file is just the
        # index of the files.
        is_sharded = False
        sharded_metadata = None
        # Load model
        loading_info = None

        # Keep in fp32 modules
        keep_in_fp32_modules = None
        use_keep_in_fp32_modules = False

        if pretrained_model_name_or_path is not None:
            pretrained_model_name_or_path = str(pretrained_model_name_or_path)
            is_local = os.path.isdir(pretrained_model_name_or_path)
            if is_local:
                if from_tf and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, TF_WEIGHTS_NAME + ".index")
                ):
                    # Load from a TF 1.0 checkpoint in priority if from_tf
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, TF_WEIGHTS_NAME + ".index")
                elif from_tf and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, TF2_WEIGHTS_NAME)
                ):
                    # Load from a TF 2.0 checkpoint in priority if from_tf
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, TF2_WEIGHTS_NAME)
                elif from_flax and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)
                ):
                    # Load from a Flax checkpoint in priority if from_flax
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)
                elif use_safetensors is not False and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_NAME, variant))
                ):
                    # Load from a safetensors checkpoint
                    archive_file = os.path.join(
                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_NAME, variant)
                    )
                elif use_safetensors is not False and os.path.isfile(
                    os.path.join(
                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)
                    )
                ):
                    # Load from a sharded safetensors checkpoint
                    archive_file = os.path.join(
                        pretrained_model_name_or_path, subfolder, _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)
                    )
                    is_sharded = True
                elif os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_NAME, variant))
                ):
                    # Load from a PyTorch checkpoint
                    archive_file = os.path.join(
                        pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_NAME, variant)
                    )
                elif os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_INDEX_NAME, variant))
                ):
                    # Load from a sharded PyTorch checkpoint
                    archive_file = os.path.join(
                        pretrained_model_name_or_path, subfolder, _add_variant(WEIGHTS_INDEX_NAME, variant)
                    )
                    is_sharded = True
                # At this stage we don't have a weight file so we will raise an error.
                elif os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, TF_WEIGHTS_NAME + ".index")
                ) or os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, TF2_WEIGHTS_NAME)):
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
                        f" {pretrained_model_name_or_path} but there is a file for TensorFlow weights. Use"
                        " `from_tf=True` to load this model from those weights."
                    )
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)):
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
                        f" {pretrained_model_name_or_path} but there is a file for Flax weights. Use `from_flax=True`"
                        " to load this model from those weights."
                    )
                elif use_safetensors:
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(SAFE_WEIGHTS_NAME, variant)} found in directory"
                        f" {pretrained_model_name_or_path}."
                    )
                else:
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},"
                        f" {TF_WEIGHTS_NAME + '.index'} or {FLAX_WEIGHTS_NA
...[721 characters omitted]...
lder, pretrained_model_name_or_path + ".index")
                is_local = True
            elif is_remote_url(pretrained_model_name_or_path):
                filename = pretrained_model_name_or_path
                resolved_archive_file = download_url(pretrained_model_name_or_path)
            else:
                # set correct filename
                if from_tf:
                    filename = TF2_WEIGHTS_NAME
                elif from_flax:
                    filename = FLAX_WEIGHTS_NAME
                elif use_safetensors is not False:
                    filename = _add_variant(SAFE_WEIGHTS_NAME, variant)
                else:
                    filename = _add_variant(WEIGHTS_NAME, variant)

                try:
                    # Load from URL or cache if already cached
                    cached_file_kwargs = {
                        "cache_dir": cache_dir,
                        "force_download": force_download,
                        "proxies": proxies,
                        "resume_download": resume_download,
                        "local_files_only": local_files_only,
                        "token": token,
                        "user_agent": user_agent,
                        "revision": revision,
                        "subfolder": subfolder,
                        "_raise_exceptions_for_gated_repo": False,
                        "_raise_exceptions_for_missing_entries": False,
                        "_commit_hash": commit_hash,
                    }
                    resolved_archive_file = cached_file(pretrained_model_name_or_path, filename, **cached_file_kwargs)

                    # Since we set _raise_exceptions_for_missing_entries=False, we don't get an exception but a None
                    # result when internet is up, the repo and revision exist, but the file does not.
                    if resolved_archive_file is None and filename == _add_variant(SAFE_WEIGHTS_NAME, variant):
                        # Maybe the checkpoint is sharded, we try to grab the index name in this case.
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path,
                            _add_variant(SAFE_WEIGHTS_INDEX_NAME, variant),
                            **cached_file_kwargs,
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True
                        elif use_safetensors:
                            if revision == "main":
                                resolved_archive_file, revision, is_sharded = auto_conversion(
                                    pretrained_model_name_or_path, **cached_file_kwargs
                                )
                            cached_file_kwargs["revision"] = revision
                            if resolved_archive_file is None:
                                raise EnvironmentError(
                                    f"{pretrained_model_name_or_path} does not appear to have a file named"
                                    f" {_add_variant(SAFE_WEIGHTS_NAME, variant)} or {_add_variant(SAFE_WEIGHTS_INDEX_NAME, variant)} "
                                    "and thus cannot be loaded with `safetensors`. Please make sure that the model has "
                                    "been saved with `safe_serialization=True` or do not set `use_safetensors=True`."
                                )
                        else:
                            # This repo has no safetensors file of any kind, we switch to PyTorch.
                            filename = _add_variant(WEIGHTS_NAME, variant)
                            resolved_archive_file = cached_file(
                                pretrained_model_name_or_path, filename, **cached_file_kwargs
                            )
                    if resolved_archive_file is None and filename == _add_variant(WEIGHTS_NAME, variant):
                        # Maybe the checkpoint is sharded, we try to grab the index name in this case.
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path,
                            _add_variant(WEIGHTS_INDEX_NAME, variant),
                            **cached_file_kwargs,
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True

                    if resolved_archive_file is not None:
                        if filename in [WEIGHTS_NAME, WEIGHTS_INDEX_NAME]:
                            # If the PyTorch file was found, check if there is a safetensors file on the repository
                            # If there is no safetensors file on the repositories, start an auto conversion
                            safe_weights_name = SAFE_WEIGHTS_INDEX_NAME if is_sharded else SAFE_WEIGHTS_NAME
                            has_file_kwargs = {
                                "revision": revision,
                                "proxies": proxies,
                                "token": token,
                            }
                            cached_file_kwargs = {
                                "cache_dir": cache_dir,
                                "force_download": force_download,
                                "resume_download": resume_download,
                                "local_files_only": local_files_only,
                                "user_agent": user_agent,
                                "subfolder": subfolder,
                                "_raise_exceptions_for_gated_repo": False,
                                "_raise_exceptions_for_missing_entries": False,
                                "_commit_hash": commit_hash,
                                **has_file_kwargs,
                            }
                            if not has_file(pretrained_model_name_or_path, safe_weights_name, **has_file_kwargs):
                                Thread(
                                    target=auto_conversion,
                                    args=(pretrained_model_name_or_path,),
                                    kwargs={"ignore_errors_during_conversion": True, **cached_file_kwargs},
                                    name="Thread-autoconversion",
                                ).start()
                    else:
                        # Otherwise, no PyTorch file was found, maybe there is a TF or Flax model file.
                        # We try those to give a helpful error message.
                        has_file_kwargs = {
                            "revision": revision,
                            "proxies": proxies,
                            "token": token,
                        }
                        if has_file(pretrained_model_name_or_path, TF2_WEIGHTS_NAME, **has_file_kwargs):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for TensorFlow weights."
                                " Use `from_tf=True` to load this model from those weights."
                            )
                        elif has_file(pretrained_model_name_or_path, FLAX_WEIGHTS_NAME, **has_file_kwargs):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for Flax weights. Use"
                                " `from_flax=True` to load this model from those weights."
                            )
                        elif variant is not None and has_file(
                            pretrained_model_name_or_path, WEIGHTS_NAME, **has_file_kwargs
                        ):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file without the variant"
                                f" {variant}. Use `variant=None` to load this model from those weights."
                            )
                        else:
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or"
                                f" {FLAX_WEIGHTS_NAME}."
                            )
                except EnvironmentError:
                    # Raise any environment error raise by `cached_file`. It will have a helpful error message adapted
                    # to the original exception.
                    raise
                except Exception as e:
                    # For any other exception, we throw a generic error.
                    raise EnvironmentError(
                        f"Can't load the model for '{pretrained_model_name_or_path}'. If you were trying to load it"
                        " from 'https://huggingface.co/models', make sure you don't have a local directory with the"
                        f" same name. Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a"
                        f" directory containing a file named {_add_variant(WEIGHTS_NAME, variant)},"
                        f" {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or {FLAX_WEIGHTS_NAME}."
                    ) from e

            if is_local:
                logger.info(f"loading weights file {archive_file}")
                resolved_archive_file = archive_file
            else:
                logger.info(f"loading weights file {filename} from cache at {resolved_archive_file}")
        else:

~~~

#### 4. bash

~~~
cd /testbed; sed -n 2735,2905p src/transformers/modeling_tf_utils.py; echo =======FLAX; sed -n 700,870p src/transformers/modeling_flax_utils.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
                revision=revision,
                _from_auto=from_auto_class,
                _from_pipeline=from_pipeline,
                _commit_hash=commit_hash,
                **kwargs,
            )
        else:
            model_kwargs = kwargs

        if commit_hash is None:
            commit_hash = getattr(config, "_commit_hash", None)

        # This variable will flag if we're loading a sharded checkpoint. In this case the archive file is just the
        # index of the files.
        is_sharded = False
        # Load model
        if pretrained_model_name_or_path is not None:
            pretrained_model_name_or_path = str(pretrained_model_name_or_path)
            is_local = os.path.isdir(pretrained_model_name_or_path)
            if is_local:
                if from_pt and os.path.isfile(os.path.join(pretrained_model_name_or_path, WEIGHTS_NAME)):
                    # Load from a PyTorch checkpoint in priority if from_pt
                    archive_file = os.path.join(pretrained_model_name_or_path, WEIGHTS_NAME)
                elif from_pt and os.path.isfile(os.path.join(pretrained_model_name_or_path, WEIGHTS_INDEX_NAME)):
                    # Load from a sharded PyTorch checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, WEIGHTS_INDEX_NAME)
                    is_sharded = True
                elif use_safetensors is not False and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
                ):
                    # Load from a safetensors checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
                elif use_safetensors is not False and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
                ):
                    # Load from a sharded safetensors checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
                    is_sharded = True
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_NAME)):
                    # Load from a TF 2.0 checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_NAME)
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_INDEX_NAME)):
                    # Load from a sharded TF 2.0 checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_INDEX_NAME)
                    is_sharded = True

                # At this stage we don't have a weight file so we will raise an error.
                elif use_safetensors:
                    raise EnvironmentError(
                        f"Error no file named {SAFE_WEIGHTS_NAME} or {SAFE_WEIGHTS_INDEX_NAME} found in directory {pretrained_model_name_or_path}. "
                        f"Please make sure that the model has been saved with `safe_serialization=True` or do not "
                        f"set `use_safetensors=True`."
                    )
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, WEIGHTS_NAME)) or os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, WEIGHTS_INDEX_NAME)
                ):
                    raise EnvironmentError(
                        f"Error no file named {TF2_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} "
                        "but there is a file for PyTorch weights. Use `from_pt=True` to load this model from those "
                        "weights."
                    )
                else:
                    raise EnvironmentError(
                        f"Error no file named {TF2_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory "
                        f"{pretrained_model_name_or_path}."
                    )
            elif os.path.isfile(pretrained_model_name_or_path):
                archive_file = pretrained_model_name_or_path
                is_local = True
            elif os.path.isfile(pretrained_model_name_or_path + ".index"):
                archive_file = pretrained_model_name_or_path + ".index"
                is_local = True
            elif is_remote_url(pretrained_model_name_or_path):
                filename = pretrained_model_name_or_path
                resolved_archive_file = download_url(pretrained_model_name_or_path)
            else:
                # set correct filename
                if from_pt:
                    filename = WEIGHTS_NAME
                elif use_safetensors is not False:
                    filename = SAFE_WEIGHTS_NAME
                else:
                    filename = TF2_WEIGHTS_NAME

                try:
                    # Load from URL or cache if already cached
                    cached_file_kwargs = {
                        "cache_dir": cache_dir,
                        "force_download": force_download,
                        "proxies": proxies,
                        "resume_download": resume_download,
                        "local_files_only": local_files_only,
                        "token": token,
                        "user_agent": user_agent,
                        "revision": revision,
                        "subfolder": subfolder,
                        "_raise_exceptions_for_gated_repo": False,
                        "_raise_exceptions_for_missing_entries": False,
                        "_commit_hash": commit_hash,
                    }
                    resolved_archive_file = cached_file(pretrained_model_name_or_path, filename, **cached_file_kwargs)

                    # Since we set _raise_exceptions_for_missing_entries=False, we don't get an exception but a None
                    # result when internet is up, the repo and revision exist, but the file does not.
                    if resolved_arch
...[4362 characters omitted]...
           **kwargs,
            )
        else:
            model_kwargs = kwargs.copy()

        if commit_hash is None:
            commit_hash = getattr(config, "_commit_hash", None)

        # Add the dtype to model_kwargs
        model_kwargs["dtype"] = dtype

        # This variable will flag if we're loading a sharded checkpoint. In this case the archive file is just the
        # index of the files.
        is_sharded = False

        # Load model
        if pretrained_model_name_or_path is not None:
            pretrained_model_name_or_path = str(pretrained_model_name_or_path)
            is_local = os.path.isdir(pretrained_model_name_or_path)
            if os.path.isdir(pretrained_model_name_or_path):
                if os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)):
                    # Load from a Flax checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_INDEX_NAME)):
                    # Load from a sharded Flax checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_INDEX_NAME)
                    is_sharded = True
                elif is_safetensors_available() and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
                ):
                    # Load from a safetensors checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
                elif from_pt and os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_NAME)):
                    # Load from a PyTorch checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_NAME)
                elif from_pt and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_INDEX_NAME)
                ):
                    # Load from a sharded pytorch checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_INDEX_NAME)
                    is_sharded = True
                # At this stage we don't have a weight file so we will raise an error.
                elif is_safetensors_available() and os.path.isfile(
                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
                ):
                    # Load from a sharded safetensors checkpoint
                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
                    is_sharded = True
                    raise NotImplementedError("Support for sharded checkpoints using safetensors is coming soon!")
                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_NAME)):
                    raise EnvironmentError(
                        f"Error no file named {FLAX_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} "
                        "but there is a file for PyTorch weights. Use `from_pt=True` to load this model from those "
                        "weights."
                    )
                else:
                    raise EnvironmentError(
                        f"Error no file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory "
                        f"{pretrained_model_name_or_path}."
                    )
            elif os.path.isfile(os.path.join(subfolder, pretrained_model_name_or_path)):
                archive_file = pretrained_model_name_or_path
                is_local = True
            elif is_remote_url(pretrained_model_name_or_path):
                filename = pretrained_model_name_or_path
                resolved_archive_file = download_url(pretrained_model_name_or_path)
            else:
                if from_pt:
                    filename = WEIGHTS_NAME
                else:
                    filename = FLAX_WEIGHTS_NAME

                try:
                    # Load from URL or cache if already cached
                    cached_file_kwargs = {
                        "cache_dir": cache_dir,
                        "force_download": force_download,
                        "proxies": proxies,
                        "resume_download": resume_download,
                        "local_files_only": local_files_only,
                        "token": token,
                        "user_agent": user_agent,
                        "revision": revision,
                        "subfolder": subfolder,
                        "_raise_exceptions_for_gated_repo": False,
                        "_raise_exceptions_for_missing_entries": False,
                        "_commit_hash": commit_hash,
                    }
                    resolved_archive_file = cached_file(pretrained_model_name_or_path, filename, **cached_file_kwargs)

                    # Maybe the checkpoint is sharded, we try to grab the index name in this case.
                    if resolved_archive_file is None and filename == FLAX_WEIGHTS_NAME:
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, FLAX_WEIGHTS_INDEX_NAME, **cached_file_kwargs
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True

                    # Maybe the checkpoint is pytorch sharded, we try to grab the pytorch index name in this case.
                    if resolved_archive_file is None and from_pt:
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, WEIGHTS_INDEX_NAME, **cached_file_kwargs
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True

                    # If we still haven't found anything, look for `safetensors`.
                    if resolved_archive_file is None:
                        # No support for sharded safetensors yet, so we'll raise an error if that's all we find.
                        filename = SAFE_WEIGHTS_NAME
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, SAFE_WEIGHTS_NAME, **cached_file_kwargs
                        )

                    # Since we set _raise_exceptions_for_missing_entries=False, we don't get an exception but a None
                    # result when internet is up, the repo and revision exist, but the file does not.
                    if resolved_archive_file is None:
                        # Otherwise, maybe there is a TF or Torch model file.  We try those to give a helpful error
                        # message.
                        has_file_kwargs = {
                            "revision": revision,
                            "proxies": proxies,
                            "token": token,
                        }
                        if has_file(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME, **has_file_kwargs):
                            is_sharded = True
                            raise NotImplementedError(
                                "Support for sharded checkpoints using safetensors is coming soon!"
                            )
                        elif has_file(pretrained_model_name_or_path, WEIGHTS_NAME, **has_file_kwargs):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {FLAX_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to"
                                " load this model from those weights."
                            )
                        elif has_file(pretrained_model_name_or_path, WEIGHTS_INDEX_NAME, **has_file_kwargs):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {FLAX_WEIGHTS_INDEX_NAME} but there is a sharded file for PyTorch weights. Use"
                                " `from_pt=True` to load this model from those weights."
                            )
                        else:
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}."
                            )
                except EnvironmentError:
                    # Raise any environment error raise by `cached_file`. It will have a helpful error message adapted
                    # to the original exception.
                    raise
                except Exception:
                    # For any other exception, we throw a generic error.
                    raise EnvironmentError(
                        f"Can't load the model for '{pretrained_model_name_or_path}'. If you were trying to load it"
                        " from 'https://huggingface.co/models', make sure you don't have a local directory with the"
                        f" same name. Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a"
                        f" directory containing a file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}."
                    )

            if is_local:
                logger.info(f"loading weights file {archive_file}")
                resolved_archive_file = archive_file
                filename = resolved_archive_file.split(os.path.sep)[-1]
            else:
                logger.info(f"loading weights file {filename} from cache at {resolved_archive_file}")
        else:
            resolved_archive_file = None


~~~

#### 5. bash

~~~
cd /testbed; sed -n 940,1010p tests/test_modeling_utils.py; sed -n 470,520p tests/models/auto/test_modeling_auto.py; sed -n 270,310p tests/models/auto/test_modeling_tf_auto.py; sed -n 80,110p tests/models/auto/test_modeling_flax_auto.py; grep -n "Error\|safetensors" tests/test_modeling_utils.py tests/test_modeling_tf_utils.py tests/test_modeling_flax_utils.py; python -c "
import transformers,torch;print(transformers.__file__)
from transformers.utils import *
print(is_tf_available(),is_flax_available(),is_safetensors_available())"; git log --oneline -S"does not appear to have a file named" -- src tests | cat; grep -rn "pytorch_model.bin, tf_model\|tf_model.h5, model.ckpt" --include=* src docs/source/en tests | head
~~~

**Result 5**

~~~
exit code 0, 7.1s

        model = OwlViTForObjectDetection.from_pretrained(
            "fxmarty/owlvit-tiny-non-contiguous-weight", device_map="auto"
        )
        self.assertTrue(model.owlvit.visual_projection.weight.is_contiguous())

        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir, safe_serialization=False)
            model.save_pretrained(tmp_dir, safe_serialization=True)

    def test_cached_files_are_used_when_internet_is_down(self):
        # A mock response for an HTTP head request to emulate server down
        response_mock = mock.Mock()
        response_mock.status_code = 500
        response_mock.headers = {}
        response_mock.raise_for_status.side_effect = HTTPError
        response_mock.json.return_value = {}

        # Download this model to make sure it's in the cache.
        _ = BertModel.from_pretrained("hf-internal-testing/tiny-random-bert")

        # Under the mock environment we get a 500 error when trying to reach the model.
        with mock.patch("requests.Session.request", return_value=response_mock) as mock_head:
            _ = BertModel.from_pretrained("hf-internal-testing/tiny-random-bert")
            # This check we did call the fake head request
            mock_head.assert_called()

    @require_safetensors
    def test_use_safetensors(self):
        # Should not raise anymore
        AutoModel.from_pretrained("hf-internal-testing/tiny-random-RobertaModel", use_safetensors=True)

        # test that error if only safetensors is available
        with self.assertRaises(OSError) as env_error:
            BertModel.from_pretrained("hf-internal-testing/tiny-random-bert-safetensors", use_safetensors=False)

        self.assertTrue("does not appear to have a file named pytorch_model.bin" in str(env_error.exception))

        # test that only safetensors if both available and use_safetensors=False
        with tempfile.TemporaryDirectory() as tmp_dir:
            CLIPTextModel.from_pretrained(
                "hf-internal-testing/diffusers-stable-diffusion-tiny-all",
                subfolder="text_encoder",
                use_safetensors=False,
                cache_dir=tmp_dir,
            )

            all_downloaded_files = glob.glob(os.path.join(tmp_dir, "*", "snapshots", "*", "*", "*"))
            self.assertTrue(any(f.endswith("bin") for f in all_downloaded_files))
            self.assertFalse(any(f.endswith("safetensors") for f in all_downloaded_files))

        # test that no safetensors if both available and use_safetensors=True
        with tempfile.TemporaryDirectory() as tmp_dir:
            CLIPTextModel.from_pretrained(
                "hf-internal-testing/diffusers-stable-diffusion-tiny-all",
                subfolder="text_encoder",
                use_safetensors=True,
                cache_dir=tmp_dir,
            )

            all_downloaded_files = glob.glob(os.path.join(tmp_dir, "*", "snapshots", "*", "*", "*"))
            self.assertTrue(any(f.endswith("safetensors") for f in all_downloaded_files))
            self.assertFalse(any(f.endswith("bin") for f in all_downloaded_files))

    @require_safetensors
    def test_safetensors_save_and_load(self):
        model = BertModel.from_pretrained("hf-internal-testing/tiny-random-bert")
        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir, safe_serialization=True)
            # No pytorch_model.bin file, only a model.safetensors
            self.assertTrue(os.path.isfile(os.path.join(tmp_dir, SAFE_WEIGHTS_NAME)))

    def test_repo_not_found(self):
        with self.assertRaisesRegex(
            EnvironmentError, "bert-base is not a local folder and is not a valid model identifier"
        ):
            _ = AutoModel.from_pretrained("bert-base")

    def test_revision_not_found(self):
        with self.assertRaisesRegex(
            EnvironmentError, r"aaaaaa is not a valid git identifier \(branch name, tag name or commit id\)"
        ):
            _ = AutoModel.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER, revision="aaaaaa")

    def test_model_file_not_found(self):
        with self.assertRaisesRegex(
            EnvironmentError,
            "hf-internal-testing/config-no-model does not appear to have a file named pytorch_model.bin",
        ):
            _ = AutoModel.from_pretrained("hf-internal-testing/config-no-model")

    def test_model_from_tf_suggestion(self):
        with self.assertRaisesRegex(EnvironmentError, "Use `from_tf=True` to load this model"):
            _ = AutoModel.from_pretrained("hf-internal-testing/tiny-bert-tf-only")

    def test_model_from_flax_suggestion(self):
        with self.assertRaisesRegex(EnvironmentError, "Use `from_flax=True` to load this model"):
            _ = AutoModel.from_pretrained("hf-internal-testing/tiny-bert-flax-only")

    def test_cached_model_has_minimum_calls_to_head(self):
        # Make sure we have cached the model.
        _ = AutoModel.from_pretrained("hf-internal-testing/tiny-random-bert")
        with RequestCounter() as counter:
            _ = AutoModel.from_pretrained("hf-internal-testing/tiny-random-bert")
        self.assertEqual(counter["GET"], 0)
        self.assertEqual(counter["HEAD"], 1)
        self.assertEqual(counter.total_calls, 1)

        # With a sharded checkpoint
        _ = AutoModel.from_pretrained("hf-internal-testing/tiny-random-bert-sharded")
        with RequestCounter() as counter:
            _ = AutoModel.from_pretrained("hf-internal-testing/tiny-random-bert-sharded")
        self.assertEqual(counter["GET"], 0)
        self.assertEqual(counter["HEAD"], 1)
        self.assertEqual(counter.total_calls, 1)

    def test_attr_not_existing(self):
        from transformers.models.auto.auto_factory import _LazyAutoMapping

        _CONFIG_MAPPING_NAMES = OrderedDict([("bert", "BertConfig")])
        _MODEL_MAPPING_NAMES = OrderedDict([("bert", "GhostModel")])
        _MODEL_MAPPING = _LazyAutoMapping(_CONFIG_MAPPING_NA
...[19336 characters omitted]...
  for p1, p2 in zip(tf_model.weights, safetensors_model.weights):
tests/test_modeling_tf_utils.py:640:    @require_safetensors
tests/test_modeling_tf_utils.py:641:    def test_safetensors_load_from_local_from_safetensors_pt(self):
tests/test_modeling_tf_utils.py:643:        This test checks that we can load safetensors from a local checkpoint that only has those
tests/test_modeling_tf_utils.py:652:            location = snapshot_download("hf-internal-testing/tiny-bert-pt-safetensors", cache_dir=tmp)
tests/test_modeling_tf_utils.py:653:            safetensors_model = TFBertModel.from_pretrained(location)
tests/test_modeling_tf_utils.py:655:        for p1, p2 in zip(tf_model.weights, safetensors_model.weights):
tests/test_modeling_tf_utils.py:658:    @require_safetensors
tests/test_modeling_tf_utils.py:659:    def test_safetensors_load_from_hub_h5_before_safetensors(self):
tests/test_modeling_tf_utils.py:661:        This test checks that we'll first download h5 weights before safetensors
tests/test_modeling_tf_utils.py:662:        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
tests/test_modeling_tf_utils.py:664:        TFBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-msgpack")
tests/test_modeling_tf_utils.py:666:    @require_safetensors
tests/test_modeling_tf_utils.py:667:    def test_safetensors_load_from_local_h5_before_safetensors(self):
tests/test_modeling_tf_utils.py:669:        This test checks that we'll first download h5 weights before safetensors
tests/test_modeling_tf_utils.py:670:        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
tests/test_modeling_tf_utils.py:673:            location = snapshot_download("hf-internal-testing/tiny-bert-pt-safetensors-msgpack", cache_dir=tmp)
tests/test_modeling_tf_utils.py:689:        except HTTPError:
tests/test_modeling_tf_utils.py:694:        except HTTPError:
tests/test_modeling_tf_utils.py:699:        except HTTPError:
tests/test_modeling_flax_utils.py:20:from requests.exceptions import HTTPError
tests/test_modeling_flax_utils.py:30:    require_safetensors,
tests/test_modeling_flax_utils.py:62:        except HTTPError:
tests/test_modeling_flax_utils.py:67:        except HTTPError:
tests/test_modeling_flax_utils.py:158:            with self.assertRaises(OSError):
tests/test_modeling_flax_utils.py:173:            with self.assertRaises(OSError):
tests/test_modeling_flax_utils.py:184:        with self.assertRaises(OSError):
tests/test_modeling_flax_utils.py:194:        with self.assertRaises(OSError):
tests/test_modeling_flax_utils.py:201:    @require_safetensors
tests/test_modeling_flax_utils.py:202:    def test_safetensors_save_and_load(self):
tests/test_modeling_flax_utils.py:207:            # No msgpack file, only a model.safetensors
tests/test_modeling_flax_utils.py:218:    def test_safetensors_save_and_load_pt_to_flax(self):
tests/test_modeling_flax_utils.py:224:            # Check we have a model.safetensors file
tests/test_modeling_flax_utils.py:232:    @require_safetensors
tests/test_modeling_flax_utils.py:233:    def test_safetensors_load_from_hub(self):
tests/test_modeling_flax_utils.py:235:        This test checks that we can load safetensors from a checkpoint that only has those on the Hub
tests/test_modeling_flax_utils.py:240:        safetensors_model = FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-flax-safetensors-only")
tests/test_modeling_flax_utils.py:241:        self.assertTrue(check_models_equal(flax_model, safetensors_model))
tests/test_modeling_flax_utils.py:243:    @require_safetensors
tests/test_modeling_flax_utils.py:244:    def test_safetensors_load_from_local(self):
tests/test_modeling_flax_utils.py:246:        This test checks that we can load safetensors from a checkpoint that only has those on the Hub
tests/test_modeling_flax_utils.py:253:            location = snapshot_download("hf-internal-testing/tiny-bert-flax-safetensors-only", cache_dir=tmp)
tests/test_modeling_flax_utils.py:254:            safetensors_model = FlaxBertModel.from_pretrained(location)
tests/test_modeling_flax_utils.py:256:        self.assertTrue(check_models_equal(flax_model, safetensors_model))
tests/test_modeling_flax_utils.py:258:    @require_safetensors
tests/test_modeling_flax_utils.py:260:    def test_safetensors_load_from_hub_from_safetensors_pt(self):
tests/test_modeling_flax_utils.py:262:        This test checks that we can load safetensors from a checkpoint that only has those on the Hub.
tests/test_modeling_flax_utils.py:268:        safetensors_model = FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors")
tests/test_modeling_flax_utils.py:269:        self.assertTrue(check_models_equal(flax_model, safetensors_model))
tests/test_modeling_flax_utils.py:271:    @require_safetensors
tests/test_modeling_flax_utils.py:274:    def test_safetensors_load_from_hub_from_safetensors_pt_bf16(self):
tests/test_modeling_flax_utils.py:276:        This test checks that we can load safetensors from a checkpoint that only has those on the Hub.
tests/test_modeling_flax_utils.py:281:        model = BertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors")
tests/test_modeling_flax_utils.py:289:        safetensors_model = FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-bf16")
tests/test_modeling_flax_utils.py:290:        self.assertTrue(check_models_equal(flax_model, safetensors_model))
tests/test_modeling_flax_utils.py:292:    @require_safetensors
tests/test_modeling_flax_utils.py:294:    def test_safetensors_load_from_local_from_safetensors_pt(self):
tests/test_modeling_flax_utils.py:296:        This test checks that we can load safetensors from a checkpoint that only has those on the Hub.
tests/test_modeling_flax_utils.py:305:            location = snapshot_download("hf-internal-testing/tiny-bert-pt-safetensors", cache_dir=tmp)
tests/test_modeling_flax_utils.py:306:            safetensors_model = FlaxBertModel.from_pretrained(location)
tests/test_modeling_flax_utils.py:308:        self.assertTrue(check_models_equal(flax_model, safetensors_model))
tests/test_modeling_flax_utils.py:310:    @require_safetensors
tests/test_modeling_flax_utils.py:311:    def test_safetensors_load_from_hub_msgpack_before_safetensors(self):
tests/test_modeling_flax_utils.py:313:        This test checks that we'll first download msgpack weights before safetensors
tests/test_modeling_flax_utils.py:314:        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
tests/test_modeling_flax_utils.py:316:        FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-msgpack")
tests/test_modeling_flax_utils.py:318:    @require_safetensors
tests/test_modeling_flax_utils.py:319:    def test_safetensors_load_from_local_msgpack_before_safetensors(self):
tests/test_modeling_flax_utils.py:321:        This test checks that we'll first download msgpack weights before safetensors
tests/test_modeling_flax_utils.py:322:        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
tests/test_modeling_flax_utils.py:325:            location = snapshot_download("hf-internal-testing/tiny-bert-pt-safetensors-msgpack", cache_dir=tmp)
tests/test_modeling_flax_utils.py:328:    @require_safetensors
tests/test_modeling_flax_utils.py:329:    def test_safetensors_flax_from_flax(self):
tests/test_modeling_flax_utils.py:338:    @require_safetensors
tests/test_modeling_flax_utils.py:341:    def test_safetensors_flax_from_torch(self):
tests/test_modeling_flax_utils.py:351:    @require_safetensors
tests/test_modeling_flax_utils.py:352:    def test_safetensors_flax_from_sharded_msgpack_with_sharded_safetensors_local(self):
tests/test_modeling_flax_utils.py:355:                "hf-internal-testing/tiny-bert-flax-safetensors-msgpack-sharded", cache_dir=tmp_dir
tests/test_modeling_flax_utils.py:361:    @require_safetensors
tests/test_modeling_flax_utils.py:362:    def test_safetensors_flax_from_sharded_msgpack_with_sharded_safetensors_hub(self):
tests/test_modeling_flax_utils.py:364:        # This should discard the safetensors weights in favor of the msgpack sharded weights
tests/test_modeling_flax_utils.py:365:        FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-flax-safetensors-msgpack-sharded")
tests/test_modeling_flax_utils.py:367:    @require_safetensors
tests/test_modeling_flax_utils.py:368:    def test_safetensors_from_pt_bf16(self):
tests/test_modeling_flax_utils.py:369:        # This should not raise; should be able to load bf16-serialized torch safetensors without issue
tests/test_modeling_flax_utils.py:374:            FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-bf16")
tests/test_modeling_flax_utils.py:382:    @require_safetensors
tests/test_modeling_flax_utils.py:394:                new_model = FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-bf16")
/testbed/src/transformers/__init__.py
False False True
142ce6838 Don't fail when `LocalEntryNotFoundError` during `processor_config.json` loading (#28709)
3005f9655 Save `Processor` (#27761)
7b6324e18 Make using safetensors files automated. (#27571)
372f50030 Split common test from core tests (#24284)
f780557a3 [Safetensors] Add explicit  flag to from pretrained (#22083)
90cddfa82 Add variant to transformers (#21332)
4eb918e65 AutoImageProcessor (#20111)
a32f97c37 Fix cached_file in offline mode for cached non-existing files (#19206)
71ff88fa4 Further reduce the number of alls to head for cached objects (#18871)
bce36ee06 Load sharded pt to flax (#18419)
5cd403236 Use new huggingface_hub tools for download models (#18438)
56b83cf04 initial commit (#17818)
7cced021f TF Sharded (#17713)
b473617d6 Checkpoint sharding (#16343)
6ac77534b Refine errors for pretrained objects (#15261)

~~~

#### 6. bash

~~~
cd /testbed; sed -n 2822,2900p src/transformers/modeling_tf_utils.py; echo ====; sed -n 3257,3276p src/transformers/modeling_utils.py; echo ===; sed -n 695,706p src/transformers/modeling_flax_utils.py; grep -n "safetensors_available\|SAFE_WEIGHTS" src/transformers/modeling_flax_utils.py; sed -n 895,915p src/transformers/modeling_utils.py
~~~

**Result 6**

~~~
exit code 0, 0.3s
                        "cache_dir": cache_dir,
                        "force_download": force_download,
                        "proxies": proxies,
                        "resume_download": resume_download,
                        "local_files_only": local_files_only,
                        "token": token,
                        "user_agent": user_agent,
                        "revision": revision,
                        "subfolder": subfolder,
                        "_raise_exceptions_for_gated_repo": False,
                        "_raise_exceptions_for_missing_entries": False,
                        "_commit_hash": commit_hash,
                    }
                    resolved_archive_file = cached_file(pretrained_model_name_or_path, filename, **cached_file_kwargs)

                    # Since we set _raise_exceptions_for_missing_entries=False, we don't get an exception but a None
                    # result when internet is up, the repo and revision exist, but the file does not.
                    if resolved_archive_file is None and filename == SAFE_WEIGHTS_NAME:
                        # Did not find the safetensors file, let's fallback to TF.
                        # No support for sharded safetensors yet, so we'll raise an error if that's all we find.
                        filename = TF2_WEIGHTS_NAME
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, TF2_WEIGHTS_NAME, **cached_file_kwargs
                        )
                    if resolved_archive_file is None and filename == TF2_WEIGHTS_NAME:
                        # Maybe the checkpoint is sharded, we try to grab the index name in this case.
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, TF2_WEIGHTS_INDEX_NAME, **cached_file_kwargs
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True
                    if resolved_archive_file is None and filename == WEIGHTS_NAME:
                        # Maybe the checkpoint is sharded, we try to grab the index name in this case.
                        resolved_archive_file = cached_file(
                            pretrained_model_name_or_path, WEIGHTS_INDEX_NAME, **cached_file_kwargs
                        )
                        if resolved_archive_file is not None:
                            is_sharded = True
                    if resolved_archive_file is None:
                        # Otherwise, maybe there is a PyTorch or Flax model file.  We try those to give a helpful error
                        # message.
                        has_file_kwargs = {
                            "revision": revision,
                            "proxies": proxies,
                            "token": token,
                        }
                        if has_file(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME, **has_file_kwargs):
                            is_sharded = True
                        elif has_file(pretrained_model_name_or_path, WEIGHTS_NAME, **has_file_kwargs):
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named"
                                f" {TF2_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to"
                                " load this model from those weights."
                            )
                        else:
                            raise EnvironmentError(
                                f"{pretrained_model_name_or_path} does not appear to have a file named {WEIGHTS_NAME},"
                                f" {TF2_WEIGHTS_NAME} or {TF_WEIGHTS_NAME}"
                            )

                except EnvironmentError:
                    # Raise any environment error raise by `cached_file`. It will have a helpful error message adapted
                    # to the original exception.
                    raise
                except Exception:
                    # For any other exception, we throw a generic error.

                    raise EnvironmentError(
                        f"Can't load the model for '{pretrained_model_name_or_path}'. If you were trying to load it"
                        " from 'https://huggingface.co/models', make sure you don't have a local directory with the"
                        f" same name. Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a"
                        f" directory containing a file named {WEIGHTS_NAME}, {TF2_WEIGHTS_NAME} or {TF_WEIGHTS_NAME}"
                    )
            if is_local:
                logger.info(f"loading weights file {archive_file}")
                resolved_archive_file = archive_file
                filename = resolved_archive_file.split(os.path.sep)[-1]
            else:
                logger.info(f"loading weights file {filename} from cache at {resolved_archive_file}")
====
                        " to load this model from those weights."
                    )
                elif use_safetensors:
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(SAFE_WEIGHTS_NAME, variant)} found in directory"
                        f" {pretrained_model_name_or_path}."
                    )
                else:
                    raise EnvironmentError(
                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},"
                        f" {TF_WEIGHTS_NAME + '.index'} or {FLAX_WEIGHTS_NAME} found in directory"
                        f" {pretrained_model_name_or_path}."
                    )
            elif os.path.isfile(os.path.join(subfolder, pretrained_model_name_or_path)):
                archive_file = pretrained_model_name_or_path
                is_local = True
            elif os.path.isfile(os.path.join(subfolder, pretrained_model_name_or_path + ".index")):
                if not from_tf:
                    raise ValueError(
                        f"We found a TensorFlow checkpoint at {pretrained_model_name_or_path + '.index'}, please set "
===
                proxies=proxies,
                local_files_only=local_files_only,
                token=token,
                revision=revision,
                subfolder=subfolder,
                _from_auto=from_auto_class,
                _from_pipeline=from_pipeline,
                _commit_hash=commit_hash,
                **kwargs,
            )
        else:
            model_kwargs = kwargs.copy()
42:    SAFE_WEIGHTS_INDEX_NAME,
43:    SAFE_WEIGHTS_NAME,
59:from .utils.import_utils import is_safetensors_available
62:if is_safetensors_available():
730:                elif is_safetensors_available() and os.path.isfile(
731:                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
734:                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_NAME)
745:                elif is_safetensors_available() and os.path.isfile(
746:                    os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
749:                    archive_file = os.path.join(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME)
812:                        filename = SAFE_WEIGHTS_NAME
814:                            pretrained_model_name_or_path, SAFE_WEIGHTS_NAME, **cached_file_kwargs
827:                        if has_file(pretrained_model_name_or_path, SAFE_WEIGHTS_INDEX_NAME, **has_file_kwargs):
890:        if filename == SAFE_WEIGHTS_NAME:
1170:        weights_name = SAFE_WEIGHTS_NAME if safe_serialization else FLAX_WEIGHTS_NAME
                value = getattr(module, tensor_name)
                value = type(value)(value.data.to("cpu"), **value.__dict__)
                setattr(module, tensor_name, value)
            # TODO: consider removing used param_parts from state_dict before return

    return error_msgs, offload_index, state_dict_index


def _add_variant(weights_name: str, variant: Optional[str] = None) -> str:
    if variant is not None:
        splits = weights_name.split(".")
        splits = splits[:-1] + [variant] + splits[-1:]
        weights_name = ".".join(splits)

    return weights_name


class ModuleUtilsMixin:
    """
    A few utilities for `torch.nn.Modules`, to be used as a mixin.
    """

~~~

#### 7. bash

~~~
cd /testbed; sed -n 15,130p tests/test_modeling_utils.py; sed -n 380,410p tests/test_modeling_flax_utils.py; sed -n 658,680p tests/test_modeling_tf_utils.py; sed -n 145,200p tests/test_modeling_flax_utils.py; git status --short
~~~

**Result 7**

~~~
exit code 0, 0.8s
import copy
import gc
import glob
import json
import os
import os.path
import sys
import tempfile
import threading
import unittest
import unittest.mock as mock
import uuid
from pathlib import Path

import requests
from huggingface_hub import HfApi, HfFolder, delete_repo
from pytest import mark
from requests.exceptions import HTTPError

from transformers import (
    AutoConfig,
    AutoModel,
    AutoModelForSequenceClassification,
    OwlViTForObjectDetection,
    PretrainedConfig,
    is_torch_available,
    logging,
)
from transformers.testing_utils import (
    TOKEN,
    USER,
    CaptureLogger,
    LoggingLevel,
    TestCasePlus,
    is_staging_test,
    require_accelerate,
    require_flax,
    require_safetensors,
    require_tf,
    require_torch,
    require_torch_accelerator,
    require_torch_gpu,
    require_torch_multi_accelerator,
    require_usr_bin_time,
    slow,
    torch_device,
)
from transformers.utils import (
    SAFE_WEIGHTS_INDEX_NAME,
    SAFE_WEIGHTS_NAME,
    WEIGHTS_INDEX_NAME,
    WEIGHTS_NAME,
)
from transformers.utils.import_utils import (
    is_flash_attn_2_available,
    is_flax_available,
    is_tf_available,
    is_torch_sdpa_available,
    is_torchdynamo_available,
)


sys.path.append(str(Path(__file__).parent.parent / "utils"))

from test_module.custom_configuration import CustomConfig, NoSuperInitConfig  # noqa E402


if is_torch_available():
    import torch
    from safetensors.torch import save_file as safe_save_file
    from test_module.custom_modeling import CustomModel, NoSuperInitModel
    from torch import nn

    from transformers import (
        AutoModelForCausalLM,
        AutoTokenizer,
        BertConfig,
        BertModel,
        CLIPTextModel,
        PreTrainedModel,
        T5Config,
        T5ForConditionalGeneration,
    )
    from transformers.modeling_attn_mask_utils import (
        AttentionMaskConverter,
        _create_4d_causal_attention_mask,
        _prepare_4d_attention_mask,
        _prepare_4d_causal_attention_mask,
    )
    from transformers.modeling_utils import (
        _find_disjoint,
        _find_identical,
        dtype_byte_size,
        shard_checkpoint,
    )

    # Fake pretrained models for tests
    class BaseModel(PreTrainedModel):
        base_model_prefix = "base"
        config_class = PretrainedConfig

        def __init__(self, config):
            super().__init__(config)
            self.linear = nn.Linear(5, 5)
            self.linear_2 = nn.Linear(5, 5)

        def forward(self, x):
            return self.linear_2(self.linear(x))

    class BaseModelWithTiedWeights(PreTrainedModel):
        config_class = PretrainedConfig

        def __init__(self, config):
            super().__init__(config)
            self.linear = nn.Linear(5, 5)
            self.linear_2 = nn.Linear(5, 5)

    @require_torch
    @require_safetensors
    @is_pt_flax_cross_test
    def test_from_pt_bf16(self):
        model = BertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-only")
        model.to(torch.bfloat16)

        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(tmp_dir, safe_serialization=False)

            logger = logging.get_logger("transformers.modeling_flax_utils")

            with CaptureLogger(logger) as cl:
                new_model = FlaxBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-bf16")

            self.assertTrue(
                "Some of the weights of FlaxBertModel were initialized in bfloat16 precision from the model checkpoint"
                in cl.out
            )

            flat_params_1 = flatten_dict(new_model.params)
            for value in flat_params_1.values():
                self.assertEqual(value.dtype, "bfloat16")
    @require_safetensors
    def test_safetensors_load_from_hub_h5_before_safetensors(self):
        """
        This test checks that we'll first download h5 weights before safetensors
        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
        """
        TFBertModel.from_pretrained("hf-internal-testing/tiny-bert-pt-safetensors-msgpack")

    @require_safetensors
    def test_safetensors_load_from_local_h5_before_safetensors(self):
        """
        This test checks that we'll first download h5 weights before safetensors
        The safetensors file on that repo is a pt safetensors and therefore cannot be loaded without PyTorch
        """
        with tempfile.TemporaryDirectory() as tmp:
            location = snapshot_download("hf-internal-testing/tiny-bert-pt-safetensors-msgpack", cache_dir=tmp)
            TFBertModel.from_pretrained(location)


@require_tf
@is_staging_test
class TFModelPushToHubTester(unittest.TestCase):
    @classmethod
    return models_are_equal


@require_flax
class FlaxModelUtilsTest(unittest.TestCase):
    def test_model_from_pretrained_subfolder(self):
        config = BertConfig.from_pretrained("hf-internal-testing/tiny-bert-flax-only")
        model = FlaxBertModel(config)

        subfolder = "bert"
        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(os.path.join(tmp_dir, subfolder))

            with self.assertRaises(OSError):
                _ = FlaxBertModel.from_pretrained(tmp_dir)

            model_loaded = FlaxBertModel.from_pretrained(tmp_dir, subfolder=subfolder)

        self.assertTrue(check_models_equal(model, model_loaded))

    def test_model_from_pretrained_subfolder_sharded(self):
        config = BertConfig.from_pretrained("hf-internal-testing/tiny-bert-flax-only")
        model = FlaxBertModel(config)

        subfolder = "bert"
        with tempfile.TemporaryDirectory() as tmp_dir:
            model.save_pretrained(os.path.join(tmp_dir, subfolder), max_shard_size="10KB")

            with self.assertRaises(OSError):
                _ = FlaxBertModel.from_pretrained(tmp_dir)

            model_loaded = FlaxBertModel.from_pretrained(tmp_dir, subfolder=subfolder)

        self.assertTrue(check_models_equal(model, model_loaded))

    def test_model_from_pretrained_hub_subfolder(self):
        subfolder = "bert"
        model_id = "hf-internal-testing/tiny-random-bert-subfolder"

        with self.assertRaises(OSError):
            _ = FlaxBertModel.from_pretrained(model_id)

        model = FlaxBertModel.from_pretrained(model_id, subfolder=subfolder)

        self.assertIsNotNone(model)

    def test_model_from_pretrained_hub_subfolder_sharded(self):
        subfolder = "bert"
        model_id = "hf-internal-testing/tiny-random-bert-sharded-subfolder"
        with self.assertRaises(OSError):
            _ = FlaxBertModel.from_pretrained(model_id)

        model = FlaxBertModel.from_pretrained(model_id, subfolder=subfolder)

        self.assertIsNotNone(model)


~~~

#### 8. bash

~~~
cd /testbed; sed -n 280,292p tests/models/auto/test_modeling_tf_auto.py; sed -n 90,102p tests/models/auto/test_modeling_flax_auto.py; sed -n 15,75p tests/test_modeling_tf_utils.py; sed -n 15,55p tests/test_modeling_flax_utils.py
~~~

**Result 8**

~~~
exit code 0, 0.2s
            EnvironmentError, r"aaaaaa is not a valid git identifier \(branch name, tag name or commit id\)"
        ):
            _ = TFAutoModel.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER, revision="aaaaaa")

    def test_model_file_not_found(self):
        with self.assertRaisesRegex(
            EnvironmentError,
            "hf-internal-testing/config-no-model does not appear to have a file named pytorch_model.bin",
        ):
            _ = TFAutoModel.from_pretrained("hf-internal-testing/config-no-model")

    def test_model_from_pt_suggestion(self):
        with self.assertRaisesRegex(EnvironmentError, "Use `from_pt=True` to load this model"):
        ):
            _ = FlaxAutoModel.from_pretrained(DUMMY_UNKNOWN_IDENTIFIER, revision="aaaaaa")

    def test_model_file_not_found(self):
        with self.assertRaisesRegex(
            EnvironmentError,
            "hf-internal-testing/config-no-model does not appear to have a file named flax_model.msgpack",
        ):
            _ = FlaxAutoModel.from_pretrained("hf-internal-testing/config-no-model")

    def test_model_from_pt_suggestion(self):
        with self.assertRaisesRegex(EnvironmentError, "Use `from_pt=True` to load this model"):
            _ = FlaxAutoModel.from_pretrained("hf-internal-testing/tiny-bert-pt-only")


from __future__ import annotations

import inspect
import json
import os
import random
import tempfile
import unittest
import unittest.mock as mock

from huggingface_hub import HfFolder, Repository, delete_repo, snapshot_download
from requests.exceptions import HTTPError

from transformers import is_tf_available, is_torch_available
from transformers.configuration_utils import PretrainedConfig
from transformers.testing_utils import (  # noqa: F401
    TOKEN,
    USER,
    CaptureLogger,
    _tf_gpu_memory_limit,
    is_pt_tf_cross_test,
    is_staging_test,
    require_safetensors,
    require_tf,
    require_torch,
    slow,
)
from transformers.utils import (
    SAFE_WEIGHTS_INDEX_NAME,
    SAFE_WEIGHTS_NAME,
    TF2_WEIGHTS_INDEX_NAME,
    TF2_WEIGHTS_NAME,
    logging,
)


logger = logging.get_logger(__name__)


if is_tf_available():
    import h5py
    import numpy as np
    import tensorflow as tf

    from transformers import (
        BertConfig,
        PreTrainedModel,
        PushToHubCallback,
        RagRetriever,
        TFAutoModel,
        TFBertForMaskedLM,
        TFBertForSequenceClassification,
        TFBertModel,
        TFPreTrainedModel,
        TFRagModel,
    )
    from transformers.modeling_tf_utils import keras, tf_shard_checkpoint, unpack_inputs
    from transformers.tf_utils import stable_softmax

import tempfile
import unittest

import numpy as np
from huggingface_hub import HfFolder, delete_repo, snapshot_download
from requests.exceptions import HTTPError

from transformers import BertConfig, BertModel, is_flax_available, is_torch_available
from transformers.testing_utils import (
    TOKEN,
    USER,
    CaptureLogger,
    is_pt_flax_cross_test,
    is_staging_test,
    require_flax,
    require_safetensors,
    require_torch,
)
from transformers.utils import FLAX_WEIGHTS_NAME, SAFE_WEIGHTS_NAME, logging


if is_flax_available():
    import os

    from flax.core.frozen_dict import unfreeze
    from flax.traverse_util import flatten_dict

    from transformers import FlaxBertModel

    os.environ["XLA_PYTHON_CLIENT_MEM_FRACTION"] = "0.12"  # assumed parallelism: 8

if is_torch_available():
    import torch


@require_flax
@is_staging_test
class FlaxModelPushToHubTester(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls._token = TOKEN

~~~

**Solver note**

~~~
The PyTorch loader's default-case messages, along with the TF and Flax ones, leave out safetensors in several places. I'm writing the tests for that first.


~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_modeling_utils.py",
 "old": "    @require_safetensors\n    def test_safetensors_save_and_load(self):",
 "new": "    @require_safetensors\n    def test_missing_model_file_error_local(self):\n        config = PretrainedConfig()\n        others = \"tf_model.h5, model.ckpt.index or flax_model.msgpack found in directory\"\n        # (from_pretrained kwargs, expected message)\n        cases = [\n            ({}, f\"Error no file named pytorch_model.bin, model.safetensors, {others}\"),\n            ({\"use_safetensors\": None}, f\"Error no file named pytorch_model.bin, model.safetensors, {others}\"),\n            ({\"variant\": \"v2\"}, f\"Error no file named pytorch_model.v2.bin, model.v2.safetensors, {others}\"),\n            ({\"use_safetensors\": False}, f\"Error no file named pytorch_model.bin, {others}\"),\n            ({\"use_safetensors\": True}, \"Error no file named model.safetensors found in directory\"),\n        ]\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            # A safetensors file with a non-standard name is not picked up\n            Path(tmp_dir, \"gptq_model-4bit-128g.safetensors\").touch()\n            for kwargs, expected in cases:\n                with self.subTest(**kwargs):\n                    with self.assertRaises(EnvironmentError) as error:\n                        BaseModel.from_pretrained(tmp_dir, config=config, **kwargs)\n                    self.assertIn(expected, str(error.exception))\n\n    @require_safetensors\n    def test_missing_model_file_error_local_other_framework(self):\n        for file_name, flag in [(\"tf_model.h5\", \"from_tf\"), (\"flax_model.msgpack\", \"from_flax\")]:\n            with self.subTest(file_name=file_name), tempfile.TemporaryDirectory() as tmp_dir:\n                Path(tmp_dir, file_name).touch()\n                with self.assertRaises(EnvironmentError) as error:\n                    BaseModel.from_pretrained(tmp_dir, config=PretrainedConfig())\n                self.assertIn(\"no file named pytorch_model.bin or model.safetensors found\", str(error.exception))\n                self.assertIn(f\"Use `{flag}=True` to load this model\", str(error.exception))\n\n                with self.assertRaises(EnvironmentError) as error:\n                    BaseModel.from_pretrained(tmp_dir, config=PretrainedConfig(), use_safetensors=False)\n                self.assertIn(\"no file named pytorch_model.bin found\", str(error.exception))\n\n    @require_safetensors\n    def test_missing_model_file_error_hub(self):\n        config = PretrainedConfig()\n        prefix = \"dummy/repo does not appear to have a file named\"\n        others = \"tf_model.h5, model.ckpt or flax_model.msgpack.\"\n        # (from_pretrained kwargs, file present on the repo, expected message)\n        cases = [\n            ({}, None, f\"{prefix} pytorch_model.bin, model.safetensors, {others}\"),\n            ({\"variant\": \"v2\"}, None, f\"{prefix} pytorch_model.v2.bin, model.v2.safetensors, {others}\"),\n            ({\"use_safetensors\": False}, None, f\"{prefix} pytorch_model.bin, {others}\"),\n            ({}, \"tf_model.h5\", f\"{prefix} pytorch_model.bin or model.safetensors but there is a file for TensorFlow\"),\n            ({}, \"flax_model.msgpack\", f\"{prefix} pytorch_model.bin or model.safetensors but there is a file for Flax\"),\n            (\n                {\"variant\": \"v2\"},\n                \"pytorch_model.bin\",\n                f\"{prefix} pytorch_model.v2.bin or model.v2.safetensors but there is a file without the variant v2\",\n            ),\n        ]\n        for kwargs, present, expected in cases:\n            with self.subTest(present=present, **kwargs):\n                with mock.patch(\"transformers.modeling_utils.cached_file\", return_value=None), mock.patch(\n                    \"transformers.modeling_utils.has_file\", side_effect=lambda repo, name, **kw: name == present\n                ):\n                    with self.assertRaises(EnvironmentError) as error:\n                        BaseModel.from_pretrained(\"dummy/repo\", config=config, **kwargs)\n                self.assertIn(expected, str(error.exception))\n\n        # Any unexpected error gives a generic message, with the same list of files\n        with mock.patch(\"transformers.modeling_utils.cached_file\", side_effect=ValueError):\n            with self.assertRaises(EnvironmentError) as error:\n                BaseModel.from_pretrained(\"dummy/repo\", config=config)\n        self.assertIn(f\"containing a file named pytorch_model.bin, model.safetensors, {others}\", str(error.exception))\n\n    @require_safetensors\n    def test_safetensors_save_and_load(self):"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/test_modeling_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/test_modeling_tf_utils.py",
 "old": "            location = snapshot_download(\"hf-internal-testing/tiny-bert-pt-safetensors-msgpack\", cache_dir=tmp)\n            TFBertModel.from_pretrained(location)\n",
 "new": "            location = snapshot_download(\"hf-internal-testing/tiny-bert-pt-safetensors-msgpack\", cache_dir=tmp)\n            TFBertModel.from_pretrained(location)\n\n    @require_safetensors\n    def test_missing_model_file_error_hub(self):\n        prefix = \"dummy/repo does not appear to have a file named\"\n        # (from_pretrained kwargs, file present on the repo, expected message)\n        cases = [\n            ({}, None, f\"{prefix} pytorch_model.bin, model.safetensors, tf_model.h5 or model.ckpt\"),\n            ({\"use_safetensors\": False}, None, f\"{prefix} pytorch_model.bin, tf_model.h5 or model.ckpt\"),\n            ({}, \"pytorch_model.bin\", f\"{prefix} tf_model.h5 or model.safetensors but there is a file for PyTorch\"),\n        ]\n        for kwargs, present, expected in cases:\n            with self.subTest(present=present, **kwargs):\n                with mock.patch(\"transformers.modeling_tf_utils.cached_file\", return_value=None), mock.patch(\n                    \"transformers.modeling_tf_utils.has_file\", side_effect=lambda repo, name, **kw: name == present\n                ):\n                    with self.assertRaises(EnvironmentError) as error:\n                        TFBertModel.from_pretrained(\"dummy/repo\", config=BertConfig(), **kwargs)\n                self.assertIn(expected, str(error.exception))\n"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/test_modeling_tf_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/test_modeling_flax_utils.py",
 "old": "    @require_safetensors\n    def test_safetensors_save_and_load(self):",
 "new": "    @require_safetensors\n    def test_missing_model_file_error(self):\n        expected = \"no file named flax_model.msgpack, model.safetensors or pytorch_model.bin found in directory\"\n        with tempfile.TemporaryDirectory() as tmp_dir:\n            with self.assertRaisesRegex(EnvironmentError, expected):\n                FlaxBertModel.from_pretrained(tmp_dir, config=BertConfig())\n\n        expected = \"to have a file named flax_model.msgpack, model.safetensors or pytorch_model.bin\"\n        with mock.patch(\"transformers.modeling_flax_utils.cached_file\", return_value=None), mock.patch(\n            \"transformers.modeling_flax_utils.has_file\", return_value=False\n        ):\n            with self.assertRaisesRegex(EnvironmentError, expected):\n                FlaxBertModel.from_pretrained(\"dummy/repo\", config=BertConfig())\n\n    @require_safetensors\n    def test_safetensors_save_and_load(self):"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/test_modeling_flax_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/test_modeling_flax_utils.py",
 "old": "import unittest\n\nimport numpy",
 "new": "import unittest\nimport unittest.mock as mock\n\nimport numpy"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/test_modeling_flax_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; python -m pytest -q tests/test_modeling_utils.py -k missing_model_file 2>&1 | grep -E "^E  |passed|failed" | cut -c1-330
~~~

**Result 13**

~~~
exit code 0, 4.1s
E               AssertionError: 'dummy/repo does not appear to have a file named pytorch_model.bin, model.safetensors, tf_model.h5, model.ckpt or flax_model.msgpack.' not found in 'dummy/repo does not appear to have a file named pytorch_model.bin, tf_model.h5, model.ckpt or flax_model.msgpack.'
E                   AssertionError: 'Error no file named pytorch_model.bin, model.safetensors, tf_model.h5, model.ckpt.index or flax_model.msgpack found in directory' not found in 'Error no file named pytorch_model.bin, tf_model.h5, model.ckpt.index or flax_model.msgpack found in directory /tmp/tmpgbivkj8g.'
E               AssertionError: 'no file named pytorch_model.bin or model.safetensors found' not found in 'Error no file named pytorch_model.bin found in directory /tmp/tmpwyginhd_ but there is a file for TensorFlow weights. Use `from_tf=True` to load this model from those weights.'
3 failed, 88 deselected, 3 warnings in 0.34s

~~~

**Assistant**

~~~
They fail for the reason the issue gives. Next, the source fix.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "            is_local = os.path.isdir(pretrained_model_name_or_path)\n            if is_local:\n                if from_tf and",
 "new": "            is_local = os.path.isdir(pretrained_model_name_or_path)\n            # Names of the PyTorch-compatible weight files that can be loaded, used in the error messages below.\n            supported_weights_names = [_add_variant(WEIGHTS_NAME, variant)]\n            if use_safetensors is not False:\n                supported_weights_names.append(_add_variant(SAFE_WEIGHTS_NAME, variant))\n            if is_local:\n                if from_tf and"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/modeling_utils.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "                        f\"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory\"",
 "new": "                        f\"Error no file named {' or '.join(supported_weights_names)} found in directory\"",
 "replace_all": true
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/modeling_utils.py (2 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "                        f\"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},\"",
 "new": "                        f\"Error no file named {', '.join(supported_weights_names)}, {TF2_WEIGHTS_NAME},\""
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/modeling_utils.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "                                f\" {_add_variant(WEIGHTS_NAME, variant)} but there is a file",
 "new": "                                f\" {' or '.join(supported_weights_names)} but there is a file",
 "replace_all": true
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/modeling_utils.py (3 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "                                f\" {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or\"",
 "new": "                                f\" {', '.join(supported_weights_names)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or\""
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/modeling_utils.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_utils.py",
 "old": "                        f\" directory containing a file named {_add_variant(WEIGHTS_NAME, variant)},\"",
 "new": "                        f\" directory containing a file named {', '.join(supported_weights_names)},\""
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/modeling_utils.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_tf_utils.py",
 "old": "                # set correct filename\n                if from_pt:",
 "new": "                # Safetensors weights are only looked for (and mentioned in the error messages) if not explicitly disabled.\n                safe_weights_names = [SAFE_WEIGHTS_NAME] if use_safetensors is not False else []\n\n                # set correct filename\n                if from_pt:"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/modeling_tf_utils.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_tf_utils.py",
 "old": "                                f\" {TF2_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to\"\n                                \" load this model from those weights.\"",
 "new": "                                f\" {' or '.join([TF2_WEIGHTS_NAME, *safe_weights_names])} but there is a file for\"\n                                \" PyTorch weights. Use `from_pt=True` to load this model from those weights.\""
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/modeling_tf_utils.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_tf_utils.py",
 "old": "                                f\"{pretrained_model_name_or_path} does not appear to have a file named {WEIGHTS_NAME},\"\n                                f\" {TF2_WEIGHTS_NAME} or {TF_WEIGHTS_NAME}\"",
 "new": "                                f\"{pretrained_model_name_or_path} does not appear to have a file named\"\n                                f\" {', '.join([WEIGHTS_NAME, *safe_weights_names, TF2_WEIGHTS_NAME])} or\"\n                                f\" {TF_WEIGHTS_NAME}\""
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/modeling_tf_utils.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_tf_utils.py",
 "old": "                        f\" directory containing a file named {WEIGHTS_NAME}, {TF2_WEIGHTS_NAME} or {TF_WEIGHTS_NAME}\"",
 "new": "                        \" directory containing a file named\"\n                        f\" {', '.join([WEIGHTS_NAME, *safe_weights_names, TF2_WEIGHTS_NAME])} or {TF_WEIGHTS_NAME}\""
}
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/modeling_tf_utils.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                        f\"Error no file named {FLAX_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} \"\n                        \"but there is a file for PyTorch weights. Use `from_pt=True` to load this model from those \"\n                        \"weights.\"",
 "new": "                        f\"Error no file named {FLAX_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} found in directory \"\n                        f\"{pretrained_model_name_or_path} but there is a file for PyTorch weights. Use `from_pt=True` \"\n                        \"to load this model from those weights.\""
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                        f\"Error no file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory \"\n                        f\"{pretrained_model_name_or_path}.\"",
 "new": "                        f\"Error no file named {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME} found in \"\n                        f\"directory {pretrained_model_name_or_path}.\""
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                                f\" {FLAX_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to\"\n                                \" load this model from those weights.\"",
 "new": "                                f\" {FLAX_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} but there is a file for PyTorch weights.\"\n                                \" Use `from_pt=True` to load this model from those weights.\""
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                                f\" {FLAX_WEIGHTS_INDEX_NAME} but there is a sharded file for PyTorch weights. Use\"\n                                \" `from_pt=True` to load this model from those weights.\"",
 "new": "                                f\" {FLAX_WEIGHTS_INDEX_NAME} or {SAFE_WEIGHTS_NAME} but there is a sharded file for\"\n                                \" PyTorch weights. Use `from_pt=True` to load this model from those weights.\""
}
~~~

**Result 27**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                                f\" {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}.\"",
 "new": "                                f\" {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME}.\""
}
~~~

**Result 28**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/transformers/modeling_flax_utils.py",
 "old": "                        f\" directory containing a file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}.\"",
 "new": "                        f\" directory containing a file named {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or\"\n                        f\" {WEIGHTS_NAME}.\""
}
~~~

**Result 29**

~~~
Edited /testbed/src/transformers/modeling_flax_utils.py (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; git diff src; F=\"src/transformers/modeling_utils.py src/transformers/modeling_tf_utils.py src/transformers/modeling_flax_utils.py\"; python -m py_compile $F; ruff check $F tests/test_modeling*_utils.py; ruff format --check $F tests/test_modeling*_utils.py\npython -m pytest -q tests/test_modeling_utils.py tests/test_modeling_tf_utils.py tests/test_modeling_flax_utils.py 2>&1 | tail -50 | cut -c1-200\ngit stash -q -- src; python -m pytest -q tests/test_modeling_utils.py 2>&1 | tail -1; git stash pop",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 65.2s
diff --git a/src/transformers/modeling_flax_utils.py b/src/transformers/modeling_flax_utils.py
index da3736034..b7b8ca124 100644
--- a/src/transformers/modeling_flax_utils.py
+++ b/src/transformers/modeling_flax_utils.py
@@ -751,14 +751,14 @@ class FlaxPreTrainedModel(PushToHubMixin, FlaxGenerationMixin):
                     raise NotImplementedError("Support for sharded checkpoints using safetensors is coming soon!")
                 elif os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, WEIGHTS_NAME)):
                     raise EnvironmentError(
-                        f"Error no file named {FLAX_WEIGHTS_NAME} found in directory {pretrained_model_name_or_path} "
-                        "but there is a file for PyTorch weights. Use `from_pt=True` to load this model from those "
-                        "weights."
+                        f"Error no file named {FLAX_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} found in directory "
+                        f"{pretrained_model_name_or_path} but there is a file for PyTorch weights. Use `from_pt=True` "
+                        "to load this model from those weights."
                     )
                 else:
                     raise EnvironmentError(
-                        f"Error no file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME} found in directory "
-                        f"{pretrained_model_name_or_path}."
+                        f"Error no file named {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME} found in "
+                        f"directory {pretrained_model_name_or_path}."
                     )
             elif os.path.isfile(os.path.join(subfolder, pretrained_model_name_or_path)):
                 archive_file = pretrained_model_name_or_path
@@ -832,19 +832,19 @@ class FlaxPreTrainedModel(PushToHubMixin, FlaxGenerationMixin):
                         elif has_file(pretrained_model_name_or_path, WEIGHTS_NAME, **has_file_kwargs):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {FLAX_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to"
-                                " load this model from those weights."
+                                f" {FLAX_WEIGHTS_NAME} or {SAFE_WEIGHTS_NAME} but there is a file for PyTorch weights."
+                                " Use `from_pt=True` to load this model from those weights."
                             )
                         elif has_file(pretrained_model_name_or_path, WEIGHTS_INDEX_NAME, **has_file_kwargs):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {FLAX_WEIGHTS_INDEX_NAME} but there is a sharded file for PyTorch weights. Use"
-                                " `from_pt=True` to load this model from those weights."
+                                f" {FLAX_WEIGHTS_INDEX_NAME} or {SAFE_WEIGHTS_NAME} but there is a sharded file for"
+                                " PyTorch weights. Use `from_pt=True` to load this model from those weights."
                             )
                         else:
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}."
+                                f" {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or {WEIGHTS_NAME}."
                             )
                 except EnvironmentError:
                     # Raise any environment error raise by `cached_file`. It will have a helpful error message adapted
@@ -856,7 +856,8 @@ class FlaxPreTrainedModel(PushToHubMixin, FlaxGenerationMixin):
                         f"Can't load the model for '{pretrained_model_name_or_path}'. If you were trying to load it"
                         " from 'https://huggingface.co/models', make sure you don't have a local directory with the"
                         f" same name. Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a"
-                        f" directory containing a file named {FLAX_WEIGHTS_NAME} or {WEIGHTS_NAME}."
+                        f" directory containing a file named {FLAX_WEIGHTS_NAME}, {SAFE_WEIGHTS_NAME} or"
+                        f" {WEIGHTS_NAME}."
                     )

             if is_local:
diff --git a/src/transformers/modeling_tf_utils.py b/src/transformers/modeling_tf_utils.py
index d5e17d256..bd45d98b3 100644
--- a/src/transformers/modeling_tf_utils.py
+++ b/src/transformers/modeling_tf_utils.py
@@ -2808,6 +2808,9 @@ class TFPreTrainedModel(keras.Model, TFModelUtilsMixin, TFGenerationMixin, PushT
                 filename = pretrained_model_name_or_path
                 resolved_archive_file = download_url(pretrained_model_name_or_path)
             else:
+                # Safetensors weights are only looked for (and mentioned in the error messages) if not explicitly disabled.
+                safe_weights_names = [SAFE_WEIGHTS_NAME] if use_safetensors is not False else []
+
                 # set correct filename
                 if from_pt:
                     filename = WEIGHTS_NAME
@@ -2870,13 +2873,14 @@ class TFPreTrainedModel(keras.Model, TFModelUtilsMixin, TFGenerationMixin, PushT
                         elif has_file(pretrained_model_name_or_path, WEIGHTS_NAME, **has_file_kwargs):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {TF2_WEIGHTS_NAME} but there is a file for PyTorch weights. Use `from_pt=True` to"
-                                " load this model from those weights."
+                                f"
...[3250 characters omitted]...
ed {' or '.join(supported_weights_names)} found in directory"
                         f" {pretrained_model_name_or_path} but there is a file for TensorFlow weights. Use"
                         " `from_tf=True` to load this model from those weights."
                     )
                 elif os.path.isfile(os.path.join(pretrained_model_name_or_path, subfolder, FLAX_WEIGHTS_NAME)):
                     raise EnvironmentError(
-                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)} found in directory"
+                        f"Error no file named {' or '.join(supported_weights_names)} found in directory"
                         f" {pretrained_model_name_or_path} but there is a file for Flax weights. Use `from_flax=True`"
                         " to load this model from those weights."
                     )
@@ -3263,7 +3267,7 @@ class PreTrainedModel(nn.Module, ModuleUtilsMixin, GenerationMixin, PushToHubMix
                     )
                 else:
                     raise EnvironmentError(
-                        f"Error no file named {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME},"
+                        f"Error no file named {', '.join(supported_weights_names)}, {TF2_WEIGHTS_NAME},"
                         f" {TF_WEIGHTS_NAME + '.index'} or {FLAX_WEIGHTS_NAME} found in directory"
                         f" {pretrained_model_name_or_path}."
                     )
@@ -3390,13 +3394,13 @@ class PreTrainedModel(nn.Module, ModuleUtilsMixin, GenerationMixin, PushToHubMix
                         if has_file(pretrained_model_name_or_path, TF2_WEIGHTS_NAME, **has_file_kwargs):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for TensorFlow weights."
+                                f" {' or '.join(supported_weights_names)} but there is a file for TensorFlow weights."
                                 " Use `from_tf=True` to load this model from those weights."
                             )
                         elif has_file(pretrained_model_name_or_path, FLAX_WEIGHTS_NAME, **has_file_kwargs):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file for Flax weights. Use"
+                                f" {' or '.join(supported_weights_names)} but there is a file for Flax weights. Use"
                                 " `from_flax=True` to load this model from those weights."
                             )
                         elif variant is not None and has_file(
@@ -3404,13 +3408,13 @@ class PreTrainedModel(nn.Module, ModuleUtilsMixin, GenerationMixin, PushToHubMix
                         ):
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {_add_variant(WEIGHTS_NAME, variant)} but there is a file without the variant"
+                                f" {' or '.join(supported_weights_names)} but there is a file without the variant"
                                 f" {variant}. Use `variant=None` to load this model from those weights."
                             )
                         else:
                             raise EnvironmentError(
                                 f"{pretrained_model_name_or_path} does not appear to have a file named"
-                                f" {_add_variant(WEIGHTS_NAME, variant)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or"
+                                f" {', '.join(supported_weights_names)}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or"
                                 f" {FLAX_WEIGHTS_NAME}."
                             )
                 except EnvironmentError:
@@ -3423,7 +3427,7 @@ class PreTrainedModel(nn.Module, ModuleUtilsMixin, GenerationMixin, PushToHubMix
                         f"Can't load the model for '{pretrained_model_name_or_path}'. If you were trying to load it"
                         " from 'https://huggingface.co/models', make sure you don't have a local directory with the"
                         f" same name. Otherwise, make sure '{pretrained_model_name_or_path}' is the correct path to a"
-                        f" directory containing a file named {_add_variant(WEIGHTS_NAME, variant)},"
+                        f" directory containing a file named {', '.join(supported_weights_names)},"
                         f" {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME} or {FLAX_WEIGHTS_NAME}."
                     ) from e

Would reformat: tests/test_modeling_utils.py
1 file would be reformatted, 5 files left unchanged
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

tests/test_modeling_utils.py: 39 warnings
  /usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possib
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_cached_files_are_used_when_internet_is_down
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_sharding_from_hub
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_sharding_local_bin
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_hub
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_hub_safe
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_hub_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_hub_sharded_safe
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_local_bin
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_local_safe
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_local_sharded_bin
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_local_sharded_safe
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_checkpoint_variant_save_load_bin
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_from_pretrained_low_cpu_mem_usage_functional
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_generation_config_is_loaded_with_model
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_config_torch_dtype
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_attn_implementation
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_from_mlx
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_hub_subfolder
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_hub_subfolder_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_subfolder
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_subfolder_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_torch_dtype
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_with_different_pretrained_model_name
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_from_pretrained_with_none_quantization_config
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_model_manually_shared_disjointed_tensors_optimum
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_modifying_model_config_causes_warning_saving_generation_config
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_load_from_hub
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_load_from_hub_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_save_and_load
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_save_and_load_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_torch_from_torch
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_safetensors_torch_from_torch_sharded
FAILED tests/test_modeling_utils.py::ModelUtilsTest::test_use_safetensors - O...
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_error_no_flash_available
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_error_no_flash_available_with_config
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_error_no_sdpa_available
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_error_wrong_attn_implementation
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_not_available_flash
FAILED tests/test_modeling_utils.py::TestAttentionImplementation::test_not_available_flash_with_config
39 failed, 18 passed, 89 skipped, 42 warnings in 36.07s
42 failed, 15 passed, 34 skipped, 42 warnings in 18.68s
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   src/transformers/modeling_flax_utils.py
	modified:   src/transformers/modeling_tf_utils.py
	modified:   src/transformers/modeling_utils.py
	modified:   tests/test_modeling_flax_utils.py
	modified:   tests/test_modeling_tf_utils.py
	modified:   tests/test_modeling_utils.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (9f070a7be98c2765d04561167a386dd8aef179fd)

~~~

**Assistant**

~~~
When model weights are missing, the error now lists `model.safetensors` among the accepted files. For the issue's case it reads:

```
<repo> does not appear to have a file named pytorch_model.bin, model.safetensors, tf_model.h5, model.ckpt or flax_model.msgpack.
```

**What changed**
- **PyTorch (`modeling_utils.py`)**: every "no weights found" message now uses one list of names. That covers local folders, Hub repos, the generic "Can't load the model" error, and the hints about TensorFlow, Flax or non-variant files.
    - The list includes the safetensors file unless `use_safetensors=False`, or safetensors isn't installed.
    - Variant names are respected, e.g. `model.v2.safetensors`.
    - The messages specific to `use_safetensors=True` are unchanged.
- **TensorFlow (`modeling_tf_utils.py`)**: the Hub messages had the same gap and follow the same rule. The local-folder messages already mentioned safetensors.
- **Flax (`modeling_flax_utils.py`)**: the local and Hub messages now include `model.safetensors`, which the loader already looked for.

The first filename in each message is the same as before, so existing tests that check the start of the message should still match.

**Testing**
- **New PyTorch tests:** I added three, covering local folders, Hub repos (mocked) and the hints. They failed before the fix and pass now.
- **Existing tests:** 39 others in `tests/test_modeling_utils.py` fail here. The count is the same without my change (42 failures, three of them the new tests). Many of them load models from the Hub, and there is no network here, but I didn't check each one.
- **TensorFlow and Flax:** neither is installed here, so the tests I added for them were skipped. Those edits are only compiled and linted, so run those tests in CI.

Loading behaviour is unchanged. A repo that only has a custom-named file such as `gptq_model-4bit-128g.safetensors` still won't load, but the error now shows which filename is expected.
~~~

Session completed.
