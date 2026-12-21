# SWE-transformers-28563 Trajectory

---

**Exported:** 2026-12-11T06:53:20.472Z

---

## SWE Benchmark Metadata

- **instanceId:** huggingface__transformers-28563
- **repo:** huggingface/transformers
- **baseCommit:** 2c1eebc1216549d8195d7d1c6adb8b99afee3ec5
- **taskIndex:** 25
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 1068044 |
| Credits consumed | 0.376101 |
| Total execution time | 2m 54s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-11T06:53:20.466Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate huggingface__transformers-28563.patch from the git diff,verify that git diff huggingface__transformers-28563.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch.

Repository: huggingface/transformers
Base Commit: 2c1eebc1216549d8195d7d1c6adb8b99afee3ec5
Problem: Not handled case when use_weighted_layer_sum and return-dict=True in WhisperForAudioClassification
@sanchit-gandhi 
I use WhisperForAudioClassification task and want to use `use_weighted_layer_sum=True`, but there is a problem when call forward, 
the encoder part can return tuple or dict if `return_dict=True` but the code for use `use_weighted_layer_sum=True` assume the return to be tuple only and this line raise error `hidden_states = torch.stack(encoder_outputs, dim=1)` if the encoder return dict, there are workaround by using `return_dict=False` but when use the model later with `pipeline` it will raise error because it assume the model to return dict not tuple. [Link to code with the problem](https://github.com/huggingface/transformers/blob/c7f076a00ee54f777b3d3322c91bc11489a47950/src/transformers/models/whisper/modeling_whisper.py#L2918C6-L2918C6)
```py
        if self.config.use_weighted_layer_sum:
            hidden_states = torch.stack(encoder_outputs, dim=1) # This line raise error when return_dict=True and use_weighted_layer_sum=True
            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
        else:
            hidden_states = encoder_outputs[0]
```
**Reproduce error**
```py
from transformers import  WhisperForAudioClassification, AutoFeatureExtractor
from datasets import load_dataset

dataset = load_dataset('seba3y/speechocean762',)
dataset = dataset['train']
sampling_rate = dataset.features["audio"].sampling_rate
dataset = dataset.remove_columns(['utt_name', 'text', 'completeness', 'fluency', 'prosodic'])

feature_extractor = AutoFeatureExtractor.from_pretrained("seba3y/whisper-tiny")
model = WhisperForAudioClassification.from_pretrained("seba3y/whisper-tiny",
                                                       use_weighted_layer_sum=True, 
                                                       return_dict=True)
# test if it work
inputs = feature_extractor(dataset['train'][3]["audio"]["array"], sampling_rate=sampling_rate, return_tensors="pt")
with torch.no_grad():
    logits = model(**inputs).logits
predicted_class_ids = torch.argmax(logits, dim=-1).item()
predicted_label = model.config.id2label[predicted_class_ids]
print(predicted_label)
```

---

## 🤖 **Slingshot**

*11/12/2026, 12:20:28*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "run_terminal_command"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout at `/`, locate the Whisper audio-classification implementation, apply the production-only fix, run focused verification, and generate the requested patch from the current working-tree diff."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, run_terminal_command] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 5000,
  "toolPurpose": "- I want to inspect the directory structure rooted explicitly at the isolated task checkout `/` to identify the repository layout and relevant source files without accessing any parent or sibling location."
}
```
Output:
```
The workspace folder structure was very large so it has been truncated to reduce the context length. If you need further information about any missing files/folders use the get_filenames_using_content_search tool to perform a semantic search that searches workspace based on a search query.
Here is the complete workspace folder structure for your reference:
- running-swe-polybench6
  - .agent
  - huggingface__transformers-28517
    - .circleci
      - TROUBLESHOOT.md
      - config.yml
      - create_circleci_config.py
    - .coveragerc
    - .github
      - ISSUE_TEMPLATE
        - bug-report.yml
        - config.yml
        - feature-request.yml
        - i18n.md
        - migration.yml
        - new-model-addition.yml
      - PULL_REQUEST_TEMPLATE.md
      - conda
        - build.sh
        - meta.yaml
      - workflows
        - TROUBLESHOOT.md
        - add-model-like.yml
        - build-docker-images.yml
        - build-nightly-ci-docker-images.yml
        - build-past-ci-docker-images.yml
        - build_documentation.yml
        - build_pr_documentation.yml
        - check_tiny_models.yml
        - doctests.yml
        - model-templates.yml
        - release-conda.yml
        - self-nightly-past-ci-caller.yml
        - self-nightly-scheduled.yml
        - self-past.yml
        - self-push-amd-mi210-caller.yml
        - self-push-amd-mi250-caller.yml
        - self-push-amd.yml
        - self-push-caller.yml
        - self-push.yml
        - self-scheduled-amd-caller.yml
        - self-scheduled-amd-mi210-caller.yml
        - self-scheduled-amd-mi250-caller.yml
        - self-scheduled-amd.yml
        - self-scheduled.yml
        - stale.yml
        - update_metdata.yml
        - upload_pr_documentation.yml
    - CITATION.cff
    - CODE_OF_CONDUCT.md
    - CONTRIBUTING.md
    - ISSUES.md
    - LICENSE
    - Makefile
    - README.md
    - README_es.md
    - README_hd.md
    - README_ja.md
    - README_ko.md
    - README_pt-br.md
    - README_ru.md
    - README_te.md
    - README_zh-hans.md
    - README_zh-hant.md
    - SECURITY.md
    - awesome-transformers.md
    - conftest.py
    - docker
      - transformers-all-latest-gpu
        - Dockerfile
      - transformers-doc-builder
        - Dockerfile
      - transformers-gpu
        - Dockerfile
      - transformers-past-gpu
        - Dockerfile
      - transformers-pytorch-amd-gpu
        - Dockerfile
      - transformers-pytorch-deepspeed-amd-gpu
        - Dockerfile
      - transformers-pytorch-deepspeed-latest-gpu
        - Dockerfile
      - transformers-pytorch-deepspeed-nightly-gpu
        - Dockerfile
      - transformers-pytorch-gpu
        - Dockerfile
      - transformers-pytorch-tpu
        - Dockerfile
        - bert-base-cased.jsonnet
        - dataset.yaml
        - docker-entrypoint.sh
      - transformers-tensorflow-gpu
        - Dockerfile
    - docs
      - README.md
      - TRANSLATING.md
      - source
        - _config.py
        - de
          - _config.py
          - _toctree.yml
          - accelerate.md
          - add_new_model.md
          - add_new_pipeline.md
          - add_tensorflow_model.md
          - autoclass_tutorial.md
          - index.md
          - installation.md
          - llm_tutorial.md
          - model_sharing.md
          - peft.md
          - pipeline_tutorial.md
          - pr_checks.md
          - preprocessing.md
          - quicktour.md
          - run_scripts.md
          - testing.md
          - training.md
          - transformers_agents.md
        - en
          - _config.py
          - _redirects.yml
          - _toctree.yml
          - accelerate.md
          - add_new_model.md
          - add_new_pipeline.md
          - add_tensorflow_model.md
          - attention.md
          - autoclass_tutorial.md
          - benchmarks.md
          - bertology.md
          - big_models.md
          - chat_templating.md
          - community.md
          - contributing.md
          - create_a_model.md
          - custom_models.md
          - custom_tools.md
          - debugging.md
          - fast_tokenizers.md
          - fsdp.md
          - generation_strategies.md
          - glossary.md
          - hpo_train.md
          - index.md
          - installation.md
          - internal
            - audio_utils.md
            - file_utils.md
            - generation_utils.md
            - image_processing_utils.md
            - modeling_utils.md
            - pipelines_utils.md
            - time_series_utils.md
            - tokenization_utils.md
            - trainer_utils.md
          - llm_tutorial.md
          - llm_tutorial_optimization.md
          - main_classes
            - agent.md
            - backbones.md
            - callback.md
            - configuration.md
            - data_collator.md
            - deepspeed.md
            - feature_extractor.md
            - image_processor.md
            - keras_callbacks.md
            - logging.md
            - model.md
            - onnx.md
            - optimizer_schedules.md
            - output.md
            - pipelines.md
            - processors.md
            - quantization.md
            - text_generation.md
            - tokenizer.md
            - trainer.md
          - model_doc
            - albert.md
            - align.md
            - altclip.md
            - audio-spectrogram-transformer.md
            - auto.md
            - autoformer.md
            - bark.md
            - bart.md
            - barthez.md
            - bartpho.md
            - beit.md
            - bert-generation.md
            - bert-japanese.md
            - bert.md
            - bertweet.md
            - big_bird.md
            - bigbird_pegasus.md
            - biogpt.md
            - bit.md
            - blenderbot-small.md
            - blenderbot.md
            - blip-2.md
            - blip.md
            - bloom.md
            - bort.md
            - bridgetower.md
            - bros.md
            - byt5.md
            - camembert.md
            - canine.md
            - chinese_clip.md
            - clap.md
            - clip.md
            - clipseg.md
            - clvp.md
            - code_llama.md
            - codegen.md
            - conditional_detr.md
            - convbert.md
            - convnext.md
            - convnextv2.md
            - cpm.md
            - cpmant.md
            - ctrl.md
            - cvt.md
            - data2vec.md
            - deberta-v2.md
            - deberta.md
            - decision_transformer.md
            - deformable_detr.md
            - deit.md
            - deplot.md
            - deta.md
            - detr.md
            - dialogpt.md
            - dinat.md
            - dinov2.md
            - distilbert.md
            - dit.md
            - donut.md
            - dpr.md
            - dpt.md
            - efficientformer.md
            - efficientnet.md
            - electra.md
            - encodec.md
            - encoder-decoder.md
            - ernie.md
            - ernie_m.md
            - esm.md
            - falcon.md
            - fastspeech2_conformer.md
            - flan-t5.md
            - flan-ul2.md
            - flaubert.md
            - flava.md
            - fnet.md
            - focalnet.md
            - fsmt.md
            - funnel.md
            - fuyu.md
            - git.md
            - glpn.md
            - gpt-sw3.md
            - gpt2.md
            - gpt_bigcode.md
            - gpt_neo.md
            - gpt_neox.md
            - gpt_neox_japanese.md
            - gptj.md
            - gptsan-japanese.md
            - graphormer.md
            - groupvit.md
            - herbert.md
            - hubert.md
            - ibert.md
            - idefics.md
            - imagegpt.md
            - informer.md
            - instructblip.md
            - jukebox.md
            - kosmos-2.md
            - layoutlm.md
            - layoutlmv2.md
            - layoutlmv3.md
            - layoutxlm.md
            - led.md
            - levit.md
            - lilt.md
            - llama.md
            - llama2.md
            - llava.md
            - longformer.md
            - longt5.md
            - luke.md
            - lxmert.md
            - m2m_100.md
            - madlad-400.md
            - marian.md
            - markuplm.md
            - mask2former.md
            - maskformer.md
            - matcha.md
            - mbart.md
            - mctct.md
            - mega.md
            - megatron-bert.md
            - megatron_gpt2.md
            - mgp-str.md
            - mistral.md
            - mixtral.md
            - mluke.md
            - mms.md
            - mobilebert.md
            - mobilenet_v1.md
            - mobilenet_v2.md
            - mobilevit.md
            - mobilevitv2.md
            - mpnet.md
            - mpt.md
            - mra.md
            - mt5.md
            - musicgen.md
            - mvp.md
            - nat.md
            - nezha.md
            - nllb-moe.md
            - nllb.md
            - nougat.md
            - nystromformer.md
            - oneformer.md
            - open-llama.md
            - openai-gpt.md
            - opt.md
            - owlv2.md
            - owlvit.md
            - patchtsmixer.md
            - patchtst.md
            - pegasus.md
            - pegasus_x.md
            - perceiver.md
            - persimmon.md
            - phi.md
            - phobert.md
            - pix2struct.md
            - plbart.md
            - poolformer.md
            - pop2piano.md
            - prophetnet.md
            - pvt.md
            - qdqbert.md
            - rag.md
            - realm.md
            - reformer.md
            - regnet.md
            - rembert.md
            - resnet.md
            - retribert.md
            - roberta-prelayernorm.md
            - roberta.md
            - roc_bert.md
            - roformer.md
            - rwkv.md
            - sam.md
            - seamless_m4t.md
            - seamless_m4t_v2.md
            - segformer.md
            - sew-d.md
            - sew.md
            - siglip.md
            - speech-encoder-decoder.md
            - speech_to_text.md
            - speech_to_text_2.md
            - speecht5.md
            - splinter.md
            - squeezebert.md
            - swiftformer.md
            - swin.md
            - swin2sr.md
            - swinv2.md
            - switch_transformers.md
            - t5.md
            - t5v1.1.md
            - table-transformer.md
            - tapas.md
            - tapex.md
            - time_series_transformer.md
            - timesformer.md
            - trajectory_transformer.md
            - transfo-xl.md
            - trocr.md
            - tvlt.md
            - tvp.md
            - ul2.md
            - umt5.md
            - unispeech-sat.md
            - unispeech.md
            - univnet.md
            - upernet.md
            - van.md
            - videomae.md
            - vilt.md
            - vipllava.md
            - vision-encoder-decoder.md
            - vision-text-dual-encoder.md
            - visual_bert.md
            - vit.md
            - vit_hybrid.md
            - vit_mae.md
            - vit_msn.md
            - vitdet.md
            - vitmatte.md
            - vits.md
            - vivit.md
            - wav2vec2-conformer.md
            - wav2vec2.md
            - wav2vec2_phoneme.md
            - wavlm.md
            - whisper.md
            - xclip.md
            - xglm.md
            - xlm-prophetnet.md
            - xlm-roberta-xl.md
            - xlm-roberta.md
            - xlm-v.md
            - xlm.md
            - xlnet.md
            - xls_r.md
            - xlsr_wav2vec2.md
            - xmod.md
            - yolos.md
            - yoso.md
          - model_memory_anatomy.md
          - model_sharing.md
          - model_summary.md
          - multilingual.md
          - notebooks.md
          - pad_truncation.md
          - peft.md
          - perf_hardware.md
          - perf_infer_cpu.md
          - perf_infer_gpu_one.md
          - perf_torch_compile.md
          - perf_train_cpu.md
          - perf_train_cpu_many.md
          - perf_train_gpu_many.md
          - perf_train_gpu_one.md
          - perf_train_special.md
          - perf_train_tpu_tf.md
          - performance.md
          - perplexity.md
          - philosophy.md
          - pipeline_tutorial.md
          - pipeline_webserver.md
          - pr_checks.md
          - preprocessing.md
          - quantization.md
          - quicktour.md
          - run_scripts.md
          - sagemaker.md
          - serialization.md
          - task_summary.md
          - tasks
            - asr.md
            - audio_classification.md
            - document_question_answering.md
            - idefics.md
            - image_captioning.md
            - image_classification.md
            - image_to_image.md
            - knowledge_distillation_for_image_classification.md
            - language_modeling.md
            - masked_language_modeling.md
            - monocular_depth_estimation.md
            - multiple_choice.md
            - object_detection.md
            - prompting.md
            - question_answering.md
            - semantic_segmentation.md
            - sequence_classification.md
            - summarization.md
            - text-to-speech.md
            - token_classification.md
            - translation.md
            - video_classification.md
            - visual_question_answering.md
            - zero_shot_image_classification.md
            - zero_shot_object_detection.md
          - tasks_explained.md
          - testing.md
          - tf_xla.md
          - tflite.md
          - tokenizer_summary.md
          - torchscript.md
          - trainer.md
          - training.md
          - transformers_agents.md
          - troubleshooting.md
        - es
          - _config.py
          - _toctree.yml
          - accelerate.md
          - add_new_pipeline.md
          - autoclass_tutorial.md
          - bertology.md
          - community.md
          - converting_tensorflow_models.md
          - create_a_model.md
          - custom_models.md
          - debugging.md
          - fast_tokenizers.md
          - glossary.md
          - index.md
          - installation.md
          - model_sharing.md
          - multilingual.md
          - pad_truncation.md
          - performance.md
          - perplexity.md
          - philosophy.md
          - pipeline_tutorial.md
          - pr_checks.md
          - preprocessing.md
          - quicktour.md
          - run_scripts.md
          - sagemaker.md
          - serialization.md
          - tasks
            - asr.md
            - image_classification.md
            - language_modeling.md
            - multiple_choice.md
            - question_answering.md
            - summarization.md
          - training.md
        - fr
          - _config.py
          - _toctree.yml
          - autoclass_tutorial.md
          - in_translation.md
          - index.md
          - installation.md
          - quicktour.md
        - hi
          - _toctree.yml
          - pipeline_tutorial.md
        - it
          - _config.py
          - _toctree.yml
          - accelerate.md
          - add_new_model.md
          - add_new_pipeline.md
          - autoclass_tutorial.md
          - big_models.md
          - community.md
          - converting_tensorflow_models.md
          - create_a_model.md
          - custom_models.md
          - debugging.md
          - index.md
          - installation.md
          - migration.md
          - model_sharing.md
          - multilingual.md
          - perf_hardware.md
          - perf_infer_cpu.md
          - perf_infer_gpu_many.md
          - perf_infer_gpu_one.md
          - perf_infer_special.md
          - perf_train_cpu.md
          - perf_train_cpu_many.md
          - perf_train_special.md
          - perf_train_tpu.md
          - pipeline_tutorial.md
          - pr_checks.md
          - preprocessing.md
          - quicktour.md
          - run_scripts.md
          - serialization.md
          - training.md
        - ja
          - _toctree.yml
          - accelerate.md
          - add_new_model.md
          - add_tensorflow_model.md
          - attention.md
          - autoclass_tutorial.md
          - benchmarks.md
          - bertology.md
          - big_models.md
          - chat_templating.md
          - community.md
          - create_a_model.md
          - custom_models.md
          - custom_tools.md
          - fast_tokenizers.md
          - generation_strategies.md
          - glossary.md
          - hpo_train.md
          - index.md
          - installation.md
          - internal
            - audio_utils.md
            - file_utils.md
            - generation_utils.md
            - image_processing_utils.md
            - modeling_utils.md
            - pipelines_utils.md
            - time_series_utils.md
            - tokenization_utils.md
            - trainer_utils.md
          - llm_tutorial.md
          - main_classes
            - agent.md
            - callback.md
            - configuration.md
            - data_collator.md
            - deepspeed.md
            - feature_extractor.md
            - image_processor.md
            - keras_callbacks.md
            - logging.md
            - model.md
            - onnx.md
            - optimizer_schedules.md
            - output.md
            - pipelines.md
            - processors.md
            - quantization.md
            - text_generation.md
            - tokenizer.md
            - trainer.md
          - model_doc
            - albert.md
            - align.md
            - altclip.md
            - audio-spectrogram-transformer.md
            - auto.md
            - autoformer.md
            - bark.md
            - bart.md
            - barthez.md
            - bartpho.md
            - beit.md
            - bert-generation.md
            - bert-japanese.md
            - bert.md
            - bertweet.md
            - big_bird.md
            - bigbird_pegasus.md
            - biogpt.md
            - bit.md
            - blenderbot-small.md
            - blenderbot.md
            - blip-2.md
            - blip.md
            - bloom.md
            - bort.md
            - bridgetower.md
            - bros.md
            - byt5.md
            - camembert.md
            - canine.md
            - chinese_clip.md
            - clap.md
            - clip.md
            - clipseg.md
            - clvp.md
            - code_llama.md
            - codegen.md
            - conditional_detr.md
            - convbert.md
            - convnext.md
            - convnextv2.md
            - cpm.md
            - cpmant.md
            - ctrl.md
            - cvt.md
            - data2vec.md
            - deberta-v2.md
            - deberta.md
            - decision_transformer.md
            - deformable_detr.md
          - model_memory_anatomy.md
          - model_sharing.md
          - model_summary.md
          - multilingual.md
          - pad_truncation.md
          - peft.md
          - perf_hardware.md
          - perf_infer_cpu.md
          - perf_infer_gpu_many.md
          - perf_infer_gpu_one.md
          - perf_infer_special.md
          - perf_torch_compile.md
          - perf_train_cpu.md
          - perf_train_cpu_many.md
          - perf_train_gpu_many.md
          - perf_train_gpu_one.md
          - perf_train_special.md
          - perf_train_tpu.md
          - perf_train_tpu_tf.md
          - performance.md
          - perplexity.md
          - philosophy.md
          - pipeline_tutorial.md
          - pipeline_webserver.md
          - pr_checks.md
          - preprocessing.md
          - quicktour.md
          - run_scripts.md
          - serialization.md
          - task_summary.md
          - tasks
            - asr.md
            - audio_classification.md
            - document_question_answering.md
            - idefics.md
            - image_captioning.md
            - image_classification.md
            - image_to_image.md
            - knowledge_distillation_for_image_classification.md
            - language_modeling.md
            - masked_language_modeling.md
            - monocular_depth_estimation.md
            - multiple_choice.md
            - object
```

3. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "pwd",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to confirm the explicitly scoped task checkout location before reading or modifying source, because the workspace listing exposed an unexpected host-level directory rather than a repository root."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'pwd'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
/Users/mandixit5/Documents/running-swe-polybench6
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

4. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk ls -d huggingface__transformers-28563",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to locate only the named task checkout directory within the benchmark-provisioned workspace root, without inspecting sibling task contents."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk ls -d huggingface__transformers-28563'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
huggingface__transformers-28563/
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

5. **Tool call: grep**
Input:
```json
{
  "pattern": "if self.config.use_weighted_layer_sum:",
  "searchPath": "/huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
  "context": 12,
  "outputMode": "matches",
  "headLimit": 20,
  "toolPurpose": "- I want to locate the weighted-layer-sum branch only in the Whisper production implementation inside the explicitly named task checkout."
}
```
Output:
```
{"success":false,"error":"Search failed","details":"spawn ENOTDIR","code":"ENOTDIR","context":"Error occurred while searching: /huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py"}
```

6. **Tool call: grep**
Input:
```json
{
  "pattern": "if self.config.use_weighted_layer_sum:",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
  "context": 12,
  "outputMode": "matches",
  "headLimit": 20,
  "toolPurpose": "- I want to locate the weighted-layer-sum branch only in the Whisper production implementation inside the explicit absolute path of this isolated task checkout."
}
```
Output:
```
{"success":false,"error":"Search failed","details":"spawn ENOTDIR","code":"ENOTDIR","context":"Error occurred while searching: /Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py"}
```

7. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk rg -n -C 12 \"if self.config.use_weighted_layer_sum:\" src/transformers/models/whisper/modeling_whisper.py",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect the precise weighted-layer-sum implementation in the Whisper production file, with the terminal working directory explicitly set to this task checkout only."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk rg -n -C 12 "if self.config.use_weighted_layer_sum:" src/transformers/models/whisper/modeling_whisper.py'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
2959-        )
2960-        return_dict = return_dict if return_dict is not None else self.config.use_return_dict
2961-
2962-        if encoder_outputs is None:
2963-            encoder_outputs = self.encoder(
2964-                input_features,
2965-                head_mask=head_mask,
2966-                output_attentions=output_attentions,
2967-                output_hidden_states=output_hidden_states,
2968-                return_dict=return_dict,
2969-            )
2970-
2971:        if self.config.use_weighted_layer_sum:
2972-            hidden_states = torch.stack(encoder_outputs, dim=1)
2973-            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
2974-            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
2975-        else:
2976-            hidden_states = encoder_outputs[0]
2977-
2978-        hidden_states = self.projector(hidden_states)
2979-        pooled_output = hidden_states.mean(dim=1)
2980-
2981-        logits = self.classifier(pooled_output)
2982-
2983-        loss = None
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

8. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
      "startLine": 2870
    }
  ],
  "toolPurpose": "- I want to read the Whisper audio-classification class from the explicitly named task checkout to understand its output-hidden-state and return-dictionary handling before making the smallest production fix."
}
```
Output:
```

File successfully read, file name modeling_whisper.py with file path: enc_file_88jgkl/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py

**File Read Information:**
- Lines read: 2870 to 3001 (132 lines)
- Total lines in file: 3001
- Remaining lines: 0

Content:
                tuple(past_state.index_select(0, beam_idx.to(past_state.device)) for past_state in layer_past),
            )
        return reordered_past

@add_start_docstrings(
    """
    Whisper Encoder Model with a sequence classification head on top (a linear layer over the pooled output) for tasks
    like SUPERB Keyword Spotting.
    """,
    WHISPER_ENCODER_INPUTS_DOCSTRING,
)
class WhisperForAudioClassification(WhisperPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)

        self.encoder = WhisperEncoder(config)
        num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings
        if config.use_weighted_layer_sum:
            self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)
        self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)
        self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)

        # Initialize weights and apply final processing
        self.post_init()

    def freeze_encoder(self):
        """
        Calling this function will disable the gradient computation for the Whisper encoder so that its parameters will
        not be updated during training. Only the projection layers and classification head will be updated.
        """
        self.encoder._freeze_parameters()

    def get_input_embeddings(self) -> nn.Module:
        return self.encoder.get_input_embeddings()

    def set_input_embeddings(self, value: nn.Module):
        self.encoder.set_input_embeddings(value)

    @add_start_docstrings_to_model_forward(WHISPER_ENCODER_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=SequenceClassifierOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_features: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        labels: Optional[torch.LongTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple[torch.Tensor], SequenceClassifierOutput]:
        r"""
        labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):
            Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,
            config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If
            `config.num_labels > 1` a classification loss is computed (Cross-Entropy).

        Returns:

        Example:

        ```python
        >>> import torch
        >>> from transformers import AutoFeatureExtractor, WhisperForAudioClassification
        >>> from datasets import load_dataset

        >>> feature_extractor = AutoFeatureExtractor.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")
        >>> model = WhisperForAudioClassification.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")

        >>> ds = load_dataset("google/fleurs", "all", split="validation", streaming=True)
        >>> sample = next(iter(ds))

        >>> inputs = feature_extractor(
        ...     sample["audio"]["array"], sampling_rate=sample["audio"]["sampling_rate"], return_tensors="pt"
        ... )
        >>> input_features = inputs.input_features

        >>> with torch.no_grad():
        ...     logits = model(input_features).logits

        >>> predicted_class_ids = torch.argmax(logits).item()
        >>> predicted_label = model.config.id2label[predicted_class_ids]
        >>> predicted_label
        'Afrikaans'
        ```"""

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if encoder_outputs is None:
            encoder_outputs = self.encoder(
                input_features,
                head_mask=head_mask,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
            )

        if self.config.use_weighted_layer_sum:
            hidden_states = torch.stack(encoder_outputs, dim=1)
            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
        else:
            hidden_states = encoder_outputs[0]

        hidden_states = self.projector(hidden_states)
        pooled_output = hidden_states.mean(dim=1)

        logits = self.classifier(pooled_output)

        loss = None

        if labels is not None:
            loss_fct = CrossEntropyLoss()
            # move labels to correct device to enable PP
            labels = labels.to(logits.device)
            loss = loss_fct(logits.view(-1, self.config.num_labels), labels.view(-1))

        if not return_dict:
            output = (logits,) + encoder_outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return SequenceClassifierOutput(
            loss=loss,
            logits=logits,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )

```

9. **Tool call: grep**
Input:
```json
{
  "pattern": "torch.stack(encoder_outputs",
  "searchPath": "huggingface__transformers-28563/src/transformers/models",
  "context": 5,
  "glob": [
    "*.py"
  ],
  "outputMode": "grouped",
  "headLimit": 100,
  "toolPurpose": "- I want to compare analogous production model implementations within this task checkout to follow the established handling of weighted layer sums for tuple and structured encoder outputs."
}
```
Output:
```
{"success":false,"error":"Invalid search parameters","details":"Ripgrep usage error: rg: regex parse error:\n    (?:torch.stack(encoder_outputs)\n    ^\nerror: unclosed group\n","args":["--max-columns","500","--json","--context","5","--glob","*.py","--glob","!**/node_modules/**","--glob","!**/dist/**","--glob","!**/logs/**","--glob","!**/.git/**","--glob","!**/.vscode/**","--glob","!**/.idea/**","--glob","!**/target/**","--glob","!**/build/**","--glob","!**/.vscode-test/**","--glob","!**/.husky/**","--glob","!**/.mvn/**","--glob","!**/.next/**","--glob","!**/__pycache__/**","--glob","!**/.pytest_cache/**","--glob","!**/.mypy_cache/**","--glob","!**/.tox/**","--glob","!**/.venv/**","--glob","!**/venv/**","--glob","!**/.gradle/**","--glob","!**/.nyc_output/**","--glob","!**/.cache/**","--glob","!**/lib64/**","--glob","!**/develop-eggs/**","--glob","!**/eggs/**","--glob","!**/wheels/**","--glob","!**/parts/**","--glob","!**/.slingshot/**","--glob","!**/.svn/**","--glob","!**/.hg/**","--glob","!**/.bzr/**","--glob","!**/_darcs/**","--glob","!**/CVS/**","--glob","!**/.repo/**","--glob","!**/secrets/**","--glob","!**/private/**","--glob","!**/.ssh/**","--glob","!**/.gnupg/**","--glob","!**/.env","--glob","!**/.ds_store","--glob","!**/.gitignore","--glob","!**/.gitattributes","--glob","!**/.gitmodules","--glob","!**/.gitkeep","--glob","!**/.gitconfig","--glob","!**/.gitlab-ci.yml","--glob","!**/.gitignore_global","--glob","!**/.env.local","--glob","!**/.env.development","--glob","!**/.env.test","--glob","!**/.env.production","--glob","!**/.env.staging","--glob","!**/.env.development.local","--glob","!**/yarn.lock","--glob","!**/package-lock.json","--glob","!**/coverage.xml","--glob","!**/replay_pid","--glob","!**/hs_err_pid","--glob","!**/.min.","--glob","!**/.bundle.","--glob","!**/id_rsa","--glob","!**/id_dsa","--glob","!**/id_ecdsa","--glob","!**/id_ed25519","--glob","!**/*.key","--glob","!**/*.pem","--glob","!**/*.p12","--glob","!**/*.pfx","--glob","!**/*.keystore","--glob","!**/*.jks","--glob","!**/.aws/credentials","--glob","!**/.docker/config.json","--glob","!**/*.min.*","--glob","!**/*.bundle.*","--glob","!**/*.env.*.local*","--line-number","torch.stack(encoder_outputs","/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/models"],"code":"USAGE_ERROR","context":"Invalid arguments provided to ripgrep","suggestion":"Check your search pattern and options. Common issues: invalid regex syntax, conflicting flags, or unsupported options."}
```

10. **Tool call: grep**
Input:
```json
{
  "pattern": "torch.stack(encoder_outputs",
  "searchPath": "huggingface__transformers-28563/src/transformers/models",
  "fixedStrings": true,
  "context": 5,
  "glob": [
    "*.py"
  ],
  "outputMode": "grouped",
  "headLimit": 100,
  "toolPurpose": "- I want to compare analogous production model implementations within this task checkout to follow the established handling of weighted layer sums for tuple and structured encoder outputs."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":1,"pagination":{"offset":0,"limit":100,"returned":1,"total":1,"hasMore":false},"matchesByFile":{"whisper/modeling_whisper.py":[{"file":"whisper/modeling_whisper.py","line":2972,"content":"hidden_states = torch.stack(encoder_outputs, dim=1)","contextBefore":[{"line":2967,"content":"output_hidden_states=output_hidden_states,"},{"line":2968,"content":"return_dict=return_dict,"},{"line":2969,"content":")"},{"line":2970,"content":""},{"line":2971,"content":"if self.config.use_weighted_layer_sum:"}],"contextAfter":[{"line":2973,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2974,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2975,"content":"else:"},{"line":2976,"content":"hidden_states = encoder_outputs[0]"},{"line":2977,"content":""}],"matches":["torch.stack(encoder_outputs"]}]}}
```

11. **Tool call: grep**
Input:
```json
{
  "pattern": "use_weighted_layer_sum",
  "searchPath": "huggingface__transformers-28563/src/transformers/models",
  "context": 8,
  "glob": [
    "modeling_*.py"
  ],
  "outputMode": "grouped",
  "headLimit": 200,
  "toolPurpose": "- I want to inspect established weighted-layer-sum implementations in other production models in this isolated checkout to identify the correct output container handling."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":12,"numLines":64,"pagination":{"offset":0,"limit":200,"returned":64,"total":64,"hasMore":false},"matchesByFile":{"wav2vec2_conformer/modeling_wav2vec2_conformer.py":[{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1718,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1710,"content":"super().__init__(config)"},{"line":1711,"content":""},{"line":1712,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1713,"content":"raise ValueError("},{"line":1714,"content":"\"Sequence classification does not support the use of Wav2Vec2Conformer adapters (config.add_adapter=True)\""},{"line":1715,"content":")"},{"line":1716,"content":"self.wav2vec2_conformer = Wav2Vec2ConformerModel(config)"},{"line":1717,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1719,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1720,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1721,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1722,"content":""},{"line":1723,"content":"# Initialize weights and apply final processing"},{"line":1724,"content":"self.post_init()"},{"line":1725,"content":""},{"line":1726,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForSequenceClassification.freeze_feature_encoder with wav2vec2->wav2vec2_conformer"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1767,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1759,"content":"r\"\"\""},{"line":1760,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1761,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1762,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1763,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1764,"content":"\"\"\""},{"line":1765,"content":""},{"line":1766,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1768,"content":""},{"line":1769,"content":"outputs = self.wav2vec2_conformer("},{"line":1770,"content":"input_values,"},{"line":1771,"content":"attention_mask=attention_mask,"},{"line":1772,"content":"output_attentions=output_attentions,"},{"line":1773,"content":"output_hidden_states=output_hidden_states,"},{"line":1774,"content":"return_dict=return_dict,"},{"line":1775,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1777,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1769,"content":"outputs = self.wav2vec2_conformer("},{"line":1770,"content":"input_values,"},{"line":1771,"content":"attention_mask=attention_mask,"},{"line":1772,"content":"output_attentions=output_attentions,"},{"line":1773,"content":"output_hidden_states=output_hidden_states,"},{"line":1774,"content":"return_dict=return_dict,"},{"line":1775,"content":")"},{"line":1776,"content":""}],"contextAfter":[{"line":1778,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1779,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1780,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1781,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1782,"content":"else:"},{"line":1783,"content":"hidden_states = outputs[0]"},{"line":1784,"content":""},{"line":1785,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1829,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1821,"content":"super().__init__(config)"},{"line":1822,"content":""},{"line":1823,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1824,"content":"raise ValueError("},{"line":1825,"content":"\"Audio frame classification does not support the use of Wav2Vec2Conformer adapters (config.add_adapter=True)\""},{"line":1826,"content":")"},{"line":1827,"content":"self.wav2vec2_conformer = Wav2Vec2ConformerModel(config)"},{"line":1828,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1830,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1831,"content":"self.classifier = nn.Linear(config.hidden_size, config.num_labels)"},{"line":1832,"content":"self.num_labels = config.num_labels"},{"line":1833,"content":""},{"line":1834,"content":"self.init_weights()"},{"line":1835,"content":""},{"line":1836,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForAudioFrameClassification.freeze_feature_encoder with wav2vec2->wav2vec2_conformer"},{"line":1837,"content":"def freeze_feature_encoder(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1878,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1870,"content":"r\"\"\""},{"line":1871,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1872,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1873,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1874,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1875,"content":"\"\"\""},{"line":1876,"content":""},{"line":1877,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1879,"content":""},{"line":1880,"content":"outputs = self.wav2vec2_conformer("},{"line":1881,"content":"input_values,"},{"line":1882,"content":"attention_mask=attention_mask,"},{"line":1883,"content":"output_attentions=output_attentions,"},{"line":1884,"content":"output_hidden_states=output_hidden_states,"},{"line":1885,"content":"return_dict=return_dict,"},{"line":1886,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1888,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1880,"content":"outputs = self.wav2vec2_conformer("},{"line":1881,"content":"input_values,"},{"line":1882,"content":"attention_mask=attention_mask,"},{"line":1883,"content":"output_attentions=output_attentions,"},{"line":1884,"content":"output_hidden_states=output_hidden_states,"},{"line":1885,"content":"return_dict=return_dict,"},{"line":1886,"content":")"},{"line":1887,"content":""}],"contextAfter":[{"line":1889,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1890,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1891,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1892,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1893,"content":"else:"},{"line":1894,"content":"hidden_states = outputs[0]"},{"line":1895,"content":""},{"line":1896,"content":"logits = self.classifier(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":1978,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1970,"content":"WAV2VEC2_CONFORMER_START_DOCSTRING,"},{"line":1971,"content":")"},{"line":1972,"content":"class Wav2Vec2ConformerForXVector(Wav2Vec2ConformerPreTrainedModel):"},{"line":1973,"content":"def __init__(self, config):"},{"line":1974,"content":"super().__init__(config)"},{"line":1975,"content":""},{"line":1976,"content":"self.wav2vec2_conformer = Wav2Vec2ConformerModel(config)"},{"line":1977,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1979,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1980,"content":"self.projector = nn.Linear(config.hidden_size, config.tdnn_dim[0])"},{"line":1981,"content":""},{"line":1982,"content":"tdnn_layers = [TDNNLayer(config, i) for i in range(len(config.tdnn_dim))]"},{"line":1983,"content":"self.tdnn = nn.ModuleList(tdnn_layers)"},{"line":1984,"content":""},{"line":1985,"content":"self.feature_extractor = nn.Linear(config.tdnn_dim[-1] * 2, config.xvector_output_dim)"},{"line":1986,"content":"self.classifier = nn.Linear(config.xvector_output_dim, config.xvector_output_dim)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":2050,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":2042,"content":"r\"\"\""},{"line":2043,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":2044,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":2045,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":2046,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":2047,"content":"\"\"\""},{"line":2048,"content":""},{"line":2049,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":2051,"content":""},{"line":2052,"content":"outputs = self.wav2vec2_conformer("},{"line":2053,"content":"input_values,"},{"line":2054,"content":"attention_mask=attention_mask,"},{"line":2055,"content":"output_attentions=output_attentions,"},{"line":2056,"content":"output_hidden_states=output_hidden_states,"},{"line":2057,"content":"return_dict=return_dict,"},{"line":2058,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2_conformer/modeling_wav2vec2_conformer.py","line":2060,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":2052,"content":"outputs = self.wav2vec2_conformer("},{"line":2053,"content":"input_values,"},{"line":2054,"content":"attention_mask=attention_mask,"},{"line":2055,"content":"output_attentions=output_attentions,"},{"line":2056,"content":"output_hidden_states=output_hidden_states,"},{"line":2057,"content":"return_dict=return_dict,"},{"line":2058,"content":")"},{"line":2059,"content":""}],"contextAfter":[{"line":2061,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":2062,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":2063,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2064,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2065,"content":"else:"},{"line":2066,"content":"hidden_states = outputs[0]"},{"line":2067,"content":""},{"line":2068,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"wav2vec2/modeling_wav2vec2.py":[{"file":"wav2vec2/modeling_wav2vec2.py","line":2032,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":2024,"content":"super().__init__(config)"},{"line":2025,"content":""},{"line":2026,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":2027,"content":"raise ValueError("},{"line":2028,"content":"\"Sequence classification does not support the use of Wav2Vec2 adapters (config.add_adapter=True)\""},{"line":2029,"content":")"},{"line":2030,"content":"self.wav2vec2 = Wav2Vec2Model(config)"},{"line":2031,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":2033,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":2034,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":2035,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":2036,"content":""},{"line":2037,"content":"# Initialize weights and apply final processing"},{"line":2038,"content":"self.post_init()"},{"line":2039,"content":""},{"line":2040,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2093,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":2085,"content":"r\"\"\""},{"line":2086,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":2087,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":2088,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":2089,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":2090,"content":"\"\"\""},{"line":2091,"content":""},{"line":2092,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":2094,"content":""},{"line":2095,"content":"outputs = self.wav2vec2("},{"line":2096,"content":"input_values,"},{"line":2097,"content":"attention_mask=attention_mask,"},{"line":2098,"content":"output_attentions=output_attentions,"},{"line":2099,"content":"output_hidden_states=output_hidden_states,"},{"line":2100,"content":"return_dict=return_dict,"},{"line":2101,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2103,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":2095,"content":"outputs = self.wav2vec2("},{"line":2096,"content":"input_values,"},{"line":2097,"content":"attention_mask=attention_mask,"},{"line":2098,"content":"output_attentions=output_attentions,"},{"line":2099,"content":"output_hidden_states=output_hidden_states,"},{"line":2100,"content":"return_dict=return_dict,"},{"line":2101,"content":")"},{"line":2102,"content":""}],"contextAfter":[{"line":2104,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":2105,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":2106,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2107,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2108,"content":"else:"},{"line":2109,"content":"hidden_states = outputs[0]"},{"line":2110,"content":""},{"line":2111,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2154,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":2146,"content":"super().__init__(config)"},{"line":2147,"content":""},{"line":2148,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":2149,"content":"raise ValueError("},{"line":2150,"content":"\"Audio frame classification does not support the use of Wav2Vec2 adapters (config.add_adapter=True)\""},{"line":2151,"content":")"},{"line":2152,"content":"self.wav2vec2 = Wav2Vec2Model(config)"},{"line":2153,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":2155,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":2156,"content":"self.classifier = nn.Linear(config.hidden_size, config.num_labels)"},{"line":2157,"content":"self.num_labels = config.num_labels"},{"line":2158,"content":""},{"line":2159,"content":"self.init_weights()"},{"line":2160,"content":""},{"line":2161,"content":"def freeze_feature_extractor(self):"},{"line":2162,"content":"\"\"\""}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2213,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":2205,"content":"r\"\"\""},{"line":2206,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":2207,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":2208,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":2209,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":2210,"content":"\"\"\""},{"line":2211,"content":""},{"line":2212,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":2214,"content":""},{"line":2215,"content":"outputs = self.wav2vec2("},{"line":2216,"content":"input_values,"},{"line":2217,"content":"attention_mask=attention_mask,"},{"line":2218,"content":"output_attentions=output_attentions,"},{"line":2219,"content":"output_hidden_states=output_hidden_states,"},{"line":2220,"content":"return_dict=return_dict,"},{"line":2221,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2223,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":2215,"content":"outputs = self.wav2vec2("},{"line":2216,"content":"input_values,"},{"line":2217,"content":"attention_mask=attention_mask,"},{"line":2218,"content":"output_attentions=output_attentions,"},{"line":2219,"content":"output_hidden_states=output_hidden_states,"},{"line":2220,"content":"return_dict=return_dict,"},{"line":2221,"content":")"},{"line":2222,"content":""}],"contextAfter":[{"line":2224,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":2225,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":2226,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2227,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2228,"content":"else:"},{"line":2229,"content":"hidden_states = outputs[0]"},{"line":2230,"content":""},{"line":2231,"content":"logits = self.classifier(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2311,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":2303,"content":"WAV_2_VEC_2_START_DOCSTRING,"},{"line":2304,"content":")"},{"line":2305,"content":"class Wav2Vec2ForXVector(Wav2Vec2PreTrainedModel):"},{"line":2306,"content":"def __init__(self, config):"},{"line":2307,"content":"super().__init__(config)"},{"line":2308,"content":""},{"line":2309,"content":"self.wav2vec2 = Wav2Vec2Model(config)"},{"line":2310,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":2312,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":2313,"content":"self.projector = nn.Linear(config.hidden_size, config.tdnn_dim[0])"},{"line":2314,"content":""},{"line":2315,"content":"tdnn_layers = [TDNNLayer(config, i) for i in range(len(config.tdnn_dim))]"},{"line":2316,"content":"self.tdnn = nn.ModuleList(tdnn_layers)"},{"line":2317,"content":""},{"line":2318,"content":"self.feature_extractor = nn.Linear(config.tdnn_dim[-1] * 2, config.xvector_output_dim)"},{"line":2319,"content":"self.classifier = nn.Linear(config.xvector_output_dim, config.xvector_output_dim)"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2392,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":2384,"content":"r\"\"\""},{"line":2385,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":2386,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":2387,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":2388,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":2389,"content":"\"\"\""},{"line":2390,"content":""},{"line":2391,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":2393,"content":""},{"line":2394,"content":"outputs = self.wav2vec2("},{"line":2395,"content":"input_values,"},{"line":2396,"content":"attention_mask=attention_mask,"},{"line":2397,"content":"output_attentions=output_attentions,"},{"line":2398,"content":"output_hidden_states=output_hidden_states,"},{"line":2399,"content":"return_dict=return_dict,"},{"line":2400,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_wav2vec2.py","line":2402,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":2394,"content":"outputs = self.wav2vec2("},{"line":2395,"content":"input_values,"},{"line":2396,"content":"attention_mask=attention_mask,"},{"line":2397,"content":"output_attentions=output_attentions,"},{"line":2398,"content":"output_hidden_states=output_hidden_states,"},{"line":2399,"content":"return_dict=return_dict,"},{"line":2400,"content":")"},{"line":2401,"content":""}],"contextAfter":[{"line":2403,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":2404,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":2405,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2406,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2407,"content":"else:"},{"line":2408,"content":"hidden_states = outputs[0]"},{"line":2409,"content":""},{"line":2410,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"wav2vec2/modeling_tf_wav2vec2.py":[{"file":"wav2vec2/modeling_tf_wav2vec2.py","line":1764,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1756,"content":""},{"line":1757,"content":""},{"line":1758,"content":"class TFWav2Vec2ForSequenceClassification(TFWav2Vec2PreTrainedModel):"},{"line":1759,"content":"def __init__(self, config):"},{"line":1760,"content":"super().__init__(config)"},{"line":1761,"content":"self.wav2vec2 = TFWav2Vec2MainLayer(config, name=\"wav2vec2\")"},{"line":1762,"content":"self.num_layers = config.num_hidden_layers + 1"},{"line":1763,"content":"with tf.name_scope(self._name_scope()):"}],"contextAfter":[{"line":1765,"content":"self.layer_weights = self.add_weight("},{"line":1766,"content":"shape=(self.num_layers,), initializer=\"ones\", trainable=True, name=\"layer_weights\""},{"line":1767,"content":")"},{"line":1768,"content":"self.config = config"},{"line":1769,"content":"self.projector = tf.keras.layers.Dense(units=config.classifier_proj_size, name=\"projector\")"},{"line":1770,"content":"self.classifier = tf.keras.layers.Dense(units=config.num_labels, activation=None, name=\"classifier\")"},{"line":1771,"content":""},{"line":1772,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_tf_wav2vec2.py","line":1811,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1803,"content":"attention_mask: tf.Tensor | None = None,"},{"line":1804,"content":"output_attentions: bool | None = None,"},{"line":1805,"content":"output_hidden_states: bool | None = None,"},{"line":1806,"content":"return_dict: bool | None = None,"},{"line":1807,"content":"labels: tf.Tensor | None = None,"},{"line":1808,"content":"training: bool = False,"},{"line":1809,"content":") -> TFSequenceClassifierOutput | Tuple[tf.Tensor]:"},{"line":1810,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1812,"content":""},{"line":1813,"content":"outputs = self.wav2vec2("},{"line":1814,"content":"input_values,"},{"line":1815,"content":"attention_mask=attention_mask,"},{"line":1816,"content":"output_attentions=output_attentions,"},{"line":1817,"content":"output_hidden_states=output_hidden_states,"},{"line":1818,"content":"return_dict=return_dict,"},{"line":1819,"content":"training=training,"}],"matches":["use_weighted_layer_sum"]},{"file":"wav2vec2/modeling_tf_wav2vec2.py","line":1821,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1813,"content":"outputs = self.wav2vec2("},{"line":1814,"content":"input_values,"},{"line":1815,"content":"attention_mask=attention_mask,"},{"line":1816,"content":"output_attentions=output_attentions,"},{"line":1817,"content":"output_hidden_states=output_hidden_states,"},{"line":1818,"content":"return_dict=return_dict,"},{"line":1819,"content":"training=training,"},{"line":1820,"content":")"}],"contextAfter":[{"line":1822,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1823,"content":"hidden_states = tf.stack(hidden_states, axis=1)"},{"line":1824,"content":"norm_weights = tf.nn.softmax(self.layer_weights, axis=-1)"},{"line":1825,"content":"hidden_states = tf.reduce_sum(hidden_states * tf.reshape(norm_weights, [-1, 1, 1]), axis=1)"},{"line":1826,"content":"else:"},{"line":1827,"content":"hidden_states = outputs[0]"},{"line":1828,"content":""},{"line":1829,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"hubert/modeling_hubert.py":[{"file":"hubert/modeling_hubert.py","line":1286,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1278,"content":"super().__init__(config)"},{"line":1279,"content":""},{"line":1280,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1281,"content":"raise ValueError("},{"line":1282,"content":"\"Sequence classification does not support the use of Hubert adapters (config.add_adapter=True)\""},{"line":1283,"content":")"},{"line":1284,"content":"self.hubert = HubertModel(config)"},{"line":1285,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1287,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1288,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1289,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1290,"content":""},{"line":1291,"content":"# Initialize weights and apply final processing"},{"line":1292,"content":"self.post_init()"},{"line":1293,"content":""},{"line":1294,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"hubert/modeling_hubert.py","line":1347,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1339,"content":"r\"\"\""},{"line":1340,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1341,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1342,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1343,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1344,"content":"\"\"\""},{"line":1345,"content":""},{"line":1346,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1348,"content":""},{"line":1349,"content":"outputs = self.hubert("},{"line":1350,"content":"input_values,"},{"line":1351,"content":"attention_mask=attention_mask,"},{"line":1352,"content":"output_attentions=output_attentions,"},{"line":1353,"content":"output_hidden_states=output_hidden_states,"},{"line":1354,"content":"return_dict=return_dict,"},{"line":1355,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"hubert/modeling_hubert.py","line":1357,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1349,"content":"outputs = self.hubert("},{"line":1350,"content":"input_values,"},{"line":1351,"content":"attention_mask=attention_mask,"},{"line":1352,"content":"output_attentions=output_attentions,"},{"line":1353,"content":"output_hidden_states=output_hidden_states,"},{"line":1354,"content":"return_dict=return_dict,"},{"line":1355,"content":")"},{"line":1356,"content":""}],"contextAfter":[{"line":1358,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1359,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1360,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1361,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1362,"content":"else:"},{"line":1363,"content":"hidden_states = outputs[0]"},{"line":1364,"content":""},{"line":1365,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"data2vec/modeling_data2vec_audio.py":[{"file":"data2vec/modeling_data2vec_audio.py","line":1091,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1083,"content":"super().__init__(config)"},{"line":1084,"content":""},{"line":1085,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1086,"content":"raise ValueError("},{"line":1087,"content":"\"Sequence classification does not support the use of Data2VecAudio adapters (config.add_adapter=True)\""},{"line":1088,"content":")"},{"line":1089,"content":"self.data2vec_audio = Data2VecAudioModel(config)"},{"line":1090,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1092,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1093,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1094,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1095,"content":""},{"line":1096,"content":"# Initialize weights and apply final processing"},{"line":1097,"content":"self.post_init()"},{"line":1098,"content":""},{"line":1099,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1151,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1143,"content":"r\"\"\""},{"line":1144,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1145,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1146,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1147,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1148,"content":"\"\"\""},{"line":1149,"content":""},{"line":1150,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1152,"content":""},{"line":1153,"content":"outputs = self.data2vec_audio("},{"line":1154,"content":"input_values,"},{"line":1155,"content":"attention_mask=attention_mask,"},{"line":1156,"content":"output_attentions=output_attentions,"},{"line":1157,"content":"output_hidden_states=output_hidden_states,"},{"line":1158,"content":"return_dict=return_dict,"},{"line":1159,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1161,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1153,"content":"outputs = self.data2vec_audio("},{"line":1154,"content":"input_values,"},{"line":1155,"content":"attention_mask=attention_mask,"},{"line":1156,"content":"output_attentions=output_attentions,"},{"line":1157,"content":"output_hidden_states=output_hidden_states,"},{"line":1158,"content":"return_dict=return_dict,"},{"line":1159,"content":")"},{"line":1160,"content":""}],"contextAfter":[{"line":1162,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1163,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1164,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1165,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1166,"content":"else:"},{"line":1167,"content":"hidden_states = outputs[0]"},{"line":1168,"content":""},{"line":1169,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1213,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1205,"content":""},{"line":1206,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1207,"content":"raise ValueError("},{"line":1208,"content":"\"Audio frame classification does not support the use of Data2VecAudio adapters\""},{"line":1209,"content":"\" (config.add_adapter=True)\""},{"line":1210,"content":")"},{"line":1211,"content":"self.data2vec_audio = Data2VecAudioModel(config)"},{"line":1212,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1214,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1215,"content":"self.classifier = nn.Linear(config.hidden_size, config.num_labels)"},{"line":1216,"content":"self.num_labels = config.num_labels"},{"line":1217,"content":""},{"line":1218,"content":"self.init_weights()"},{"line":1219,"content":""},{"line":1220,"content":"def freeze_feature_extractor(self):"},{"line":1221,"content":"\"\"\""}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1272,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1264,"content":"r\"\"\""},{"line":1265,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1266,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1267,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1268,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1269,"content":"\"\"\""},{"line":1270,"content":""},{"line":1271,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1273,"content":""},{"line":1274,"content":"outputs = self.data2vec_audio("},{"line":1275,"content":"input_values,"},{"line":1276,"content":"attention_mask=attention_mask,"},{"line":1277,"content":"output_attentions=output_attentions,"},{"line":1278,"content":"output_hidden_states=output_hidden_states,"},{"line":1279,"content":"return_dict=return_dict,"},{"line":1280,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1282,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1274,"content":"outputs = self.data2vec_audio("},{"line":1275,"content":"input_values,"},{"line":1276,"content":"attention_mask=attention_mask,"},{"line":1277,"content":"output_attentions=output_attentions,"},{"line":1278,"content":"output_hidden_states=output_hidden_states,"},{"line":1279,"content":"return_dict=return_dict,"},{"line":1280,"content":")"},{"line":1281,"content":""}],"contextAfter":[{"line":1283,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1284,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1285,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1286,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1287,"content":"else:"},{"line":1288,"content":"hidden_states = outputs[0]"},{"line":1289,"content":""},{"line":1290,"content":"logits = self.classifier(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1372,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1364,"content":"DATA2VEC_AUDIO_START_DOCSTRING,"},{"line":1365,"content":")"},{"line":1366,"content":"class Data2VecAudioForXVector(Data2VecAudioPreTrainedModel):"},{"line":1367,"content":"def __init__(self, config):"},{"line":1368,"content":"super().__init__(config)"},{"line":1369,"content":""},{"line":1370,"content":"self.data2vec_audio = Data2VecAudioModel(config)"},{"line":1371,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1373,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1374,"content":"self.projector = nn.Linear(config.hidden_size, config.tdnn_dim[0])"},{"line":1375,"content":""},{"line":1376,"content":"tdnn_layers = [TDNNLayer(config, i) for i in range(len(config.tdnn_dim))]"},{"line":1377,"content":"self.tdnn = nn.ModuleList(tdnn_layers)"},{"line":1378,"content":""},{"line":1379,"content":"self.feature_extractor = nn.Linear(config.tdnn_dim[-1] * 2, config.xvector_output_dim)"},{"line":1380,"content":"self.classifier = nn.Linear(config.xvector_output_dim, config.xvector_output_dim)"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1453,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1445,"content":"r\"\"\""},{"line":1446,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1447,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1448,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1449,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1450,"content":"\"\"\""},{"line":1451,"content":""},{"line":1452,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1454,"content":""},{"line":1455,"content":"outputs = self.data2vec_audio("},{"line":1456,"content":"input_values,"},{"line":1457,"content":"attention_mask=attention_mask,"},{"line":1458,"content":"output_attentions=output_attentions,"},{"line":1459,"content":"output_hidden_states=output_hidden_states,"},{"line":1460,"content":"return_dict=return_dict,"},{"line":1461,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"data2vec/modeling_data2vec_audio.py","line":1463,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1455,"content":"outputs = self.data2vec_audio("},{"line":1456,"content":"input_values,"},{"line":1457,"content":"attention_mask=attention_mask,"},{"line":1458,"content":"output_attentions=output_attentions,"},{"line":1459,"content":"output_hidden_states=output_hidden_states,"},{"line":1460,"content":"return_dict=return_dict,"},{"line":1461,"content":")"},{"line":1462,"content":""}],"contextAfter":[{"line":1464,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1465,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1466,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1467,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1468,"content":"else:"},{"line":1469,"content":"hidden_states = outputs[0]"},{"line":1470,"content":""},{"line":1471,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"wavlm/modeling_wavlm.py":[{"file":"wavlm/modeling_wavlm.py","line":1420,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1412,"content":"super().__init__(config)"},{"line":1413,"content":""},{"line":1414,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1415,"content":"raise ValueError("},{"line":1416,"content":"\"Sequence classification does not support the use of WavLM adapters (config.add_adapter=True)\""},{"line":1417,"content":")"},{"line":1418,"content":"self.wavlm = WavLMModel(config)"},{"line":1419,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1421,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1422,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1423,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1424,"content":""},{"line":1425,"content":"# Initialize weights and apply final processing"},{"line":1426,"content":"self.post_init()"},{"line":1427,"content":""},{"line":1428,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForSequenceClassification.freeze_feature_extractor"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1483,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1475,"content":"r\"\"\""},{"line":1476,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1477,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1478,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1479,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1480,"content":"\"\"\""},{"line":1481,"content":""},{"line":1482,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1484,"content":""},{"line":1485,"content":"outputs = self.wavlm("},{"line":1486,"content":"input_values,"},{"line":1487,"content":"attention_mask=attention_mask,"},{"line":1488,"content":"output_attentions=output_attentions,"},{"line":1489,"content":"output_hidden_states=output_hidden_states,"},{"line":1490,"content":"return_dict=return_dict,"},{"line":1491,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1493,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1485,"content":"outputs = self.wavlm("},{"line":1486,"content":"input_values,"},{"line":1487,"content":"attention_mask=attention_mask,"},{"line":1488,"content":"output_attentions=output_attentions,"},{"line":1489,"content":"output_hidden_states=output_hidden_states,"},{"line":1490,"content":"return_dict=return_dict,"},{"line":1491,"content":")"},{"line":1492,"content":""}],"contextAfter":[{"line":1494,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1495,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1496,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1497,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1498,"content":"else:"},{"line":1499,"content":"hidden_states = outputs[0]"},{"line":1500,"content":""},{"line":1501,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1545,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1537,"content":"super().__init__(config)"},{"line":1538,"content":""},{"line":1539,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1540,"content":"raise ValueError("},{"line":1541,"content":"\"Audio frame classification does not support the use of WavLM adapters (config.add_adapter=True)\""},{"line":1542,"content":")"},{"line":1543,"content":"self.wavlm = WavLMModel(config)"},{"line":1544,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1546,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1547,"content":"self.classifier = nn.Linear(config.hidden_size, config.num_labels)"},{"line":1548,"content":"self.num_labels = config.num_labels"},{"line":1549,"content":""},{"line":1550,"content":"self.init_weights()"},{"line":1551,"content":""},{"line":1552,"content":"def freeze_feature_extractor(self):"},{"line":1553,"content":"\"\"\""}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1604,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1596,"content":"r\"\"\""},{"line":1597,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1598,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1599,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1600,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1601,"content":"\"\"\""},{"line":1602,"content":""},{"line":1603,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1605,"content":""},{"line":1606,"content":"outputs = self.wavlm("},{"line":1607,"content":"input_values,"},{"line":1608,"content":"attention_mask=attention_mask,"},{"line":1609,"content":"output_attentions=output_attentions,"},{"line":1610,"content":"output_hidden_states=output_hidden_states,"},{"line":1611,"content":"return_dict=return_dict,"},{"line":1612,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1614,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1606,"content":"outputs = self.wavlm("},{"line":1607,"content":"input_values,"},{"line":1608,"content":"attention_mask=attention_mask,"},{"line":1609,"content":"output_attentions=output_attentions,"},{"line":1610,"content":"output_hidden_states=output_hidden_states,"},{"line":1611,"content":"return_dict=return_dict,"},{"line":1612,"content":")"},{"line":1613,"content":""}],"contextAfter":[{"line":1615,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1616,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1617,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1618,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1619,"content":"else:"},{"line":1620,"content":"hidden_states = outputs[0]"},{"line":1621,"content":""},{"line":1622,"content":"logits = self.classifier(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1705,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1697,"content":")"},{"line":1698,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForXVector with Wav2Vec2->WavLM, wav2vec2->wavlm, WAV_2_VEC_2->WAVLM"},{"line":1699,"content":"class WavLMForXVector(WavLMPreTrainedModel):"},{"line":1700,"content":"def __init__(self, config):"},{"line":1701,"content":"super().__init__(config)"},{"line":1702,"content":""},{"line":1703,"content":"self.wavlm = WavLMModel(config)"},{"line":1704,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1706,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1707,"content":"self.projector = nn.Linear(config.hidden_size, config.tdnn_dim[0])"},{"line":1708,"content":""},{"line":1709,"content":"tdnn_layers = [TDNNLayer(config, i) for i in range(len(config.tdnn_dim))]"},{"line":1710,"content":"self.tdnn = nn.ModuleList(tdnn_layers)"},{"line":1711,"content":""},{"line":1712,"content":"self.feature_extractor = nn.Linear(config.tdnn_dim[-1] * 2, config.xvector_output_dim)"},{"line":1713,"content":"self.classifier = nn.Linear(config.xvector_output_dim, config.xvector_output_dim)"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1786,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1778,"content":"r\"\"\""},{"line":1779,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1780,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1781,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1782,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1783,"content":"\"\"\""},{"line":1784,"content":""},{"line":1785,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1787,"content":""},{"line":1788,"content":"outputs = self.wavlm("},{"line":1789,"content":"input_values,"},{"line":1790,"content":"attention_mask=attention_mask,"},{"line":1791,"content":"output_attentions=output_attentions,"},{"line":1792,"content":"output_hidden_states=output_hidden_states,"},{"line":1793,"content":"return_dict=return_dict,"},{"line":1794,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"wavlm/modeling_wavlm.py","line":1796,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1788,"content":"outputs = self.wavlm("},{"line":1789,"content":"input_values,"},{"line":1790,"content":"attention_mask=attention_mask,"},{"line":1791,"content":"output_attentions=output_attentions,"},{"line":1792,"content":"output_hidden_states=output_hidden_states,"},{"line":1793,"content":"return_dict=return_dict,"},{"line":1794,"content":")"},{"line":1795,"content":""}],"contextAfter":[{"line":1797,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1798,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1799,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1800,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1801,"content":"else:"},{"line":1802,"content":"hidden_states = outputs[0]"},{"line":1803,"content":""},{"line":1804,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"sew/modeling_sew.py":[{"file":"sew/modeling_sew.py","line":1127,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1119,"content":"super().__init__(config)"},{"line":1120,"content":""},{"line":1121,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1122,"content":"raise ValueError("},{"line":1123,"content":"\"Sequence classification does not support the use of SEW adapters (config.add_adapter=True)\""},{"line":1124,"content":")"},{"line":1125,"content":"self.sew = SEWModel(config)"},{"line":1126,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1128,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1129,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1130,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1131,"content":""},{"line":1132,"content":"# Initialize weights and apply final processing"},{"line":1133,"content":"self.post_init()"},{"line":1134,"content":""},{"line":1135,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"sew/modeling_sew.py","line":1188,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1180,"content":"r\"\"\""},{"line":1181,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1182,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1183,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1184,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1185,"content":"\"\"\""},{"line":1186,"content":""},{"line":1187,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1189,"content":""},{"line":1190,"content":"outputs = self.sew("},{"line":1191,"content":"input_values,"},{"line":1192,"content":"attention_mask=attention_mask,"},{"line":1193,"content":"output_attentions=output_attentions,"},{"line":1194,"content":"output_hidden_states=output_hidden_states,"},{"line":1195,"content":"return_dict=return_dict,"},{"line":1196,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"sew/modeling_sew.py","line":1198,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1190,"content":"outputs = self.sew("},{"line":1191,"content":"input_values,"},{"line":1192,"content":"attention_mask=attention_mask,"},{"line":1193,"content":"output_attentions=output_attentions,"},{"line":1194,"content":"output_hidden_states=output_hidden_states,"},{"line":1195,"content":"return_dict=return_dict,"},{"line":1196,"content":")"},{"line":1197,"content":""}],"contextAfter":[{"line":1199,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1200,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1201,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1202,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1203,"content":"else:"},{"line":1204,"content":"hidden_states = outputs[0]"},{"line":1205,"content":""},{"line":1206,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"unispeech/modeling_unispeech.py":[{"file":"unispeech/modeling_unispeech.py","line":1535,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1527,"content":"super().__init__(config)"},{"line":1528,"content":""},{"line":1529,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1530,"content":"raise ValueError("},{"line":1531,"content":"\"Sequence classification does not support the use of UniSpeech adapters (config.add_adapter=True)\""},{"line":1532,"content":")"},{"line":1533,"content":"self.unispeech = UniSpeechModel(config)"},{"line":1534,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1536,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1537,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1538,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1539,"content":""},{"line":1540,"content":"# Initialize weights and apply final processing"},{"line":1541,"content":"self.post_init()"},{"line":1542,"content":""},{"line":1543,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForSequenceClassification.freeze_feature_extractor"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech/modeling_unispeech.py","line":1598,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1590,"content":"r\"\"\""},{"line":1591,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1592,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1593,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1594,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1595,"content":"\"\"\""},{"line":1596,"content":""},{"line":1597,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1599,"content":""},{"line":1600,"content":"outputs = self.unispeech("},{"line":1601,"content":"input_values,"},{"line":1602,"content":"attention_mask=attention_mask,"},{"line":1603,"content":"output_attentions=output_attentions,"},{"line":1604,"content":"output_hidden_states=output_hidden_states,"},{"line":1605,"content":"return_dict=return_dict,"},{"line":1606,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech/modeling_unispeech.py","line":1608,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1600,"content":"outputs = self.unispeech("},{"line":1601,"content":"input_values,"},{"line":1602,"content":"attention_mask=attention_mask,"},{"line":1603,"content":"output_attentions=output_attentions,"},{"line":1604,"content":"output_hidden_states=output_hidden_states,"},{"line":1605,"content":"return_dict=return_dict,"},{"line":1606,"content":")"},{"line":1607,"content":""}],"contextAfter":[{"line":1609,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1610,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1611,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1612,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1613,"content":"else:"},{"line":1614,"content":"hidden_states = outputs[0]"},{"line":1615,"content":""},{"line":1616,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"unispeech_sat/modeling_unispeech_sat.py":[{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1542,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1534,"content":"super().__init__(config)"},{"line":1535,"content":""},{"line":1536,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1537,"content":"raise ValueError("},{"line":1538,"content":"\"Sequence classification does not support the use of UniSpeechSat adapters (config.add_adapter=True)\""},{"line":1539,"content":")"},{"line":1540,"content":"self.unispeech_sat = UniSpeechSatModel(config)"},{"line":1541,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1543,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1544,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1545,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1546,"content":""},{"line":1547,"content":"# Initialize weights and apply final processing"},{"line":1548,"content":"self.post_init()"},{"line":1549,"content":""},{"line":1550,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForSequenceClassification.freeze_feature_extractor"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1605,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1597,"content":"r\"\"\""},{"line":1598,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1599,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1600,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1601,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1602,"content":"\"\"\""},{"line":1603,"content":""},{"line":1604,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1606,"content":""},{"line":1607,"content":"outputs = self.unispeech_sat("},{"line":1608,"content":"input_values,"},{"line":1609,"content":"attention_mask=attention_mask,"},{"line":1610,"content":"output_attentions=output_attentions,"},{"line":1611,"content":"output_hidden_states=output_hidden_states,"},{"line":1612,"content":"return_dict=return_dict,"},{"line":1613,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1615,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1607,"content":"outputs = self.unispeech_sat("},{"line":1608,"content":"input_values,"},{"line":1609,"content":"attention_mask=attention_mask,"},{"line":1610,"content":"output_attentions=output_attentions,"},{"line":1611,"content":"output_hidden_states=output_hidden_states,"},{"line":1612,"content":"return_dict=return_dict,"},{"line":1613,"content":")"},{"line":1614,"content":""}],"contextAfter":[{"line":1616,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1617,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1618,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1619,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1620,"content":"else:"},{"line":1621,"content":"hidden_states = outputs[0]"},{"line":1622,"content":""},{"line":1623,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1667,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1659,"content":"super().__init__(config)"},{"line":1660,"content":""},{"line":1661,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1662,"content":"raise ValueError("},{"line":1663,"content":"\"Audio frame classification does not support the use of UniSpeechSat adapters (config.add_adapter=True)\""},{"line":1664,"content":")"},{"line":1665,"content":"self.unispeech_sat = UniSpeechSatModel(config)"},{"line":1666,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1668,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1669,"content":"self.classifier = nn.Linear(config.hidden_size, config.num_labels)"},{"line":1670,"content":"self.num_labels = config.num_labels"},{"line":1671,"content":""},{"line":1672,"content":"self.init_weights()"},{"line":1673,"content":""},{"line":1674,"content":"def freeze_feature_extractor(self):"},{"line":1675,"content":"\"\"\""}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1726,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1718,"content":"r\"\"\""},{"line":1719,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1720,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1721,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1722,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1723,"content":"\"\"\""},{"line":1724,"content":""},{"line":1725,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1727,"content":""},{"line":1728,"content":"outputs = self.unispeech_sat("},{"line":1729,"content":"input_values,"},{"line":1730,"content":"attention_mask=attention_mask,"},{"line":1731,"content":"output_attentions=output_attentions,"},{"line":1732,"content":"output_hidden_states=output_hidden_states,"},{"line":1733,"content":"return_dict=return_dict,"},{"line":1734,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1736,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1728,"content":"outputs = self.unispeech_sat("},{"line":1729,"content":"input_values,"},{"line":1730,"content":"attention_mask=attention_mask,"},{"line":1731,"content":"output_attentions=output_attentions,"},{"line":1732,"content":"output_hidden_states=output_hidden_states,"},{"line":1733,"content":"return_dict=return_dict,"},{"line":1734,"content":")"},{"line":1735,"content":""}],"contextAfter":[{"line":1737,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1738,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1739,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1740,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1741,"content":"else:"},{"line":1742,"content":"hidden_states = outputs[0]"},{"line":1743,"content":""},{"line":1744,"content":"logits = self.classifier(hidden_states)"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1827,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1819,"content":")"},{"line":1820,"content":"# Copied from transformers.models.wav2vec2.modeling_wav2vec2.Wav2Vec2ForXVector with Wav2Vec2->UniSpeechSat, wav2vec2->unispeech_sat, WAV_2_VEC_2->UNISPEECH_SAT"},{"line":1821,"content":"class UniSpeechSatForXVector(UniSpeechSatPreTrainedModel):"},{"line":1822,"content":"def __init__(self, config):"},{"line":1823,"content":"super().__init__(config)"},{"line":1824,"content":""},{"line":1825,"content":"self.unispeech_sat = UniSpeechSatModel(config)"},{"line":1826,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1828,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1829,"content":"self.projector = nn.Linear(config.hidden_size, config.tdnn_dim[0])"},{"line":1830,"content":""},{"line":1831,"content":"tdnn_layers = [TDNNLayer(config, i) for i in range(len(config.tdnn_dim))]"},{"line":1832,"content":"self.tdnn = nn.ModuleList(tdnn_layers)"},{"line":1833,"content":""},{"line":1834,"content":"self.feature_extractor = nn.Linear(config.tdnn_dim[-1] * 2, config.xvector_output_dim)"},{"line":1835,"content":"self.classifier = nn.Linear(config.xvector_output_dim, config.xvector_output_dim)"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1908,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1900,"content":"r\"\"\""},{"line":1901,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1902,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1903,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1904,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1905,"content":"\"\"\""},{"line":1906,"content":""},{"line":1907,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1909,"content":""},{"line":1910,"content":"outputs = self.unispeech_sat("},{"line":1911,"content":"input_values,"},{"line":1912,"content":"attention_mask=attention_mask,"},{"line":1913,"content":"output_attentions=output_attentions,"},{"line":1914,"content":"output_hidden_states=output_hidden_states,"},{"line":1915,"content":"return_dict=return_dict,"},{"line":1916,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"unispeech_sat/modeling_unispeech_sat.py","line":1918,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1910,"content":"outputs = self.unispeech_sat("},{"line":1911,"content":"input_values,"},{"line":1912,"content":"attention_mask=attention_mask,"},{"line":1913,"content":"output_attentions=output_attentions,"},{"line":1914,"content":"output_hidden_states=output_hidden_states,"},{"line":1915,"content":"return_dict=return_dict,"},{"line":1916,"content":")"},{"line":1917,"content":""}],"contextAfter":[{"line":1919,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1920,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1921,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1922,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1923,"content":"else:"},{"line":1924,"content":"hidden_states = outputs[0]"},{"line":1925,"content":""},{"line":1926,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}],"whisper/modeling_flax_whisper.py":[{"file":"whisper/modeling_flax_whisper.py","line":1548,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1540,"content":"gradient_checkpointing: bool = False"},{"line":1541,"content":""},{"line":1542,"content":"def setup(self) -> None:"},{"line":1543,"content":"self.encoder = FlaxWhisperEncoder("},{"line":1544,"content":"config=self.config, dtype=self.dtype, gradient_checkpointing=self.gradient_checkpointing"},{"line":1545,"content":")"},{"line":1546,"content":"self.config.is_encoder_decoder = False"},{"line":1547,"content":"num_layers = self.config.num_hidden_layers + 1"}],"contextAfter":[{"line":1549,"content":"self.layer_weights = jnp.repeat(1 / num_layers, num_layers)"},{"line":1550,"content":"self.projector = nn.Dense(self.config.classifier_proj_size, dtype=self.dtype)"},{"line":1551,"content":"self.classifier = nn.Dense(self.config.num_labels, dtype=self.dtype)"},{"line":1552,"content":""},{"line":1553,"content":"def __call__("},{"line":1554,"content":"self,"},{"line":1555,"content":"input_features,"},{"line":1556,"content":"encoder_outputs=None,"}],"matches":["use_weighted_layer_sum"]},{"file":"whisper/modeling_flax_whisper.py","line":1575,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1567,"content":"if encoder_outputs is None:"},{"line":1568,"content":"encoder_outputs = self.encoder("},{"line":1569,"content":"input_features,"},{"line":1570,"content":"output_attentions=output_attentions,"},{"line":1571,"content":"output_hidden_states=output_hidden_states,"},{"line":1572,"content":"return_dict=return_dict,"},{"line":1573,"content":")"},{"line":1574,"content":""}],"contextAfter":[{"line":1576,"content":"hidden_states = jnp.stack(encoder_outputs, axis=1)"},{"line":1577,"content":"norm_weights = jax.nn.softmax(self.layer_weights, axis=-1)"},{"line":1578,"content":"hidden_states = jnp.sum(hidden_states * jnp.reshape(norm_weights, [-1, 1, 1]), axis=1)"},{"line":1579,"content":"else:"},{"line":1580,"content":"hidden_states = encoder_outputs[0]"},{"line":1581,"content":""},{"line":1582,"content":"hidden_states = self.projector(hidden_states)"},{"line":1583,"content":"pooled_output = jnp.mean(hidden_states, axis=1)"}],"matches":["use_weighted_layer_sum"]}],"whisper/modeling_whisper.py":[{"file":"whisper/modeling_whisper.py","line":2888,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":2880,"content":"WHISPER_ENCODER_INPUTS_DOCSTRING,"},{"line":2881,"content":")"},{"line":2882,"content":"class WhisperForAudioClassification(WhisperPreTrainedModel):"},{"line":2883,"content":"def __init__(self, config):"},{"line":2884,"content":"super().__init__(config)"},{"line":2885,"content":""},{"line":2886,"content":"self.encoder = WhisperEncoder(config)"},{"line":2887,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":2889,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":2890,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":2891,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":2892,"content":""},{"line":2893,"content":"# Initialize weights and apply final processing"},{"line":2894,"content":"self.post_init()"},{"line":2895,"content":""},{"line":2896,"content":"def freeze_encoder(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"whisper/modeling_whisper.py","line":2971,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":2963,"content":"encoder_outputs = self.encoder("},{"line":2964,"content":"input_features,"},{"line":2965,"content":"head_mask=head_mask,"},{"line":2966,"content":"output_attentions=output_attentions,"},{"line":2967,"content":"output_hidden_states=output_hidden_states,"},{"line":2968,"content":"return_dict=return_dict,"},{"line":2969,"content":")"},{"line":2970,"content":""}],"contextAfter":[{"line":2972,"content":"hidden_states = torch.stack(encoder_outputs, dim=1)"},{"line":2973,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":2974,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":2975,"content":"else:"},{"line":2976,"content":"hidden_states = encoder_outputs[0]"},{"line":2977,"content":""},{"line":2978,"content":"hidden_states = self.projector(hidden_states)"},{"line":2979,"content":"pooled_output = hidden_states.mean(dim=1)"}],"matches":["use_weighted_layer_sum"]}],"sew_d/modeling_sew_d.py":[{"file":"sew_d/modeling_sew_d.py","line":1659,"content":"if config.use_weighted_layer_sum:","contextBefore":[{"line":1651,"content":"super().__init__(config)"},{"line":1652,"content":""},{"line":1653,"content":"if hasattr(config, \"add_adapter\") and config.add_adapter:"},{"line":1654,"content":"raise ValueError("},{"line":1655,"content":"\"Sequence classification does not support the use of SEWD adapters (config.add_adapter=True)\""},{"line":1656,"content":")"},{"line":1657,"content":"self.sew_d = SEWDModel(config)"},{"line":1658,"content":"num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings"}],"contextAfter":[{"line":1660,"content":"self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)"},{"line":1661,"content":"self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)"},{"line":1662,"content":"self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)"},{"line":1663,"content":""},{"line":1664,"content":"# Initialize weights and apply final processing"},{"line":1665,"content":"self.post_init()"},{"line":1666,"content":""},{"line":1667,"content":"def freeze_feature_extractor(self):"}],"matches":["use_weighted_layer_sum"]},{"file":"sew_d/modeling_sew_d.py","line":1720,"content":"output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states","contextBefore":[{"line":1712,"content":"r\"\"\""},{"line":1713,"content":"labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):"},{"line":1714,"content":"Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,"},{"line":1715,"content":"config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If"},{"line":1716,"content":"`config.num_labels > 1` a classification loss is computed (Cross-Entropy)."},{"line":1717,"content":"\"\"\""},{"line":1718,"content":""},{"line":1719,"content":"return_dict = return_dict if return_dict is not None else self.config.use_return_dict"}],"contextAfter":[{"line":1721,"content":""},{"line":1722,"content":"outputs = self.sew_d("},{"line":1723,"content":"input_values,"},{"line":1724,"content":"attention_mask=attention_mask,"},{"line":1725,"content":"output_attentions=output_attentions,"},{"line":1726,"content":"output_hidden_states=output_hidden_states,"},{"line":1727,"content":"return_dict=return_dict,"},{"line":1728,"content":")"}],"matches":["use_weighted_layer_sum"]},{"file":"sew_d/modeling_sew_d.py","line":1730,"content":"if self.config.use_weighted_layer_sum:","contextBefore":[{"line":1722,"content":"outputs = self.sew_d("},{"line":1723,"content":"input_values,"},{"line":1724,"content":"attention_mask=attention_mask,"},{"line":1725,"content":"output_attentions=output_attentions,"},{"line":1726,"content":"output_hidden_states=output_hidden_states,"},{"line":1727,"content":"return_dict=return_dict,"},{"line":1728,"content":")"},{"line":1729,"content":""}],"contextAfter":[{"line":1731,"content":"hidden_states = outputs[_HIDDEN_STATES_START_POSITION]"},{"line":1732,"content":"hidden_states = torch.stack(hidden_states, dim=1)"},{"line":1733,"content":"norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)"},{"line":1734,"content":"hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)"},{"line":1735,"content":"else:"},{"line":1736,"content":"hidden_states = outputs[0]"},{"line":1737,"content":""},{"line":1738,"content":"hidden_states = self.projector(hidden_states)"}],"matches":["use_weighted_layer_sum"]}]}}
```

12. **Tool call: grep**
Input:
```json
{
  "pattern": "class WhisperEncoder",
  "searchPath": "huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
  "context": 5,
  "outputMode": "matches",
  "headLimit": 10,
  "toolPurpose": "- I want to locate the Whisper encoder definition in the production file to verify the exact tuple and return-dictionary output layouts used by the classification wrapper."
}
```
Output:
```
{"success":false,"error":"Search failed","details":"spawn ENOTDIR","code":"ENOTDIR","context":"Error occurred while searching: huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py"}
```

13. **Tool call: grep**
Input:
```json
{
  "pattern": "class WhisperEncoder",
  "searchPath": "huggingface__transformers-28563/src/transformers/models/whisper",
  "context": 5,
  "glob": [
    "modeling_whisper.py"
  ],
  "outputMode": "matches",
  "headLimit": 10,
  "toolPurpose": "- I want to locate the Whisper encoder definition in this task checkout's production source to verify the exact tuple and return-dictionary output layouts used by the classification wrapper."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":2,"pagination":{"offset":0,"limit":10,"returned":2,"total":2,"hasMore":false},"matches":[{"file":"modeling_whisper.py","line":806,"content":"class WhisperEncoderLayer(nn.Module):","contextBefore":[{"line":801,"content":"\"sdpa\": WhisperSdpaAttention,"},{"line":802,"content":"}"},{"line":803,"content":""},{"line":804,"content":""},{"line":805,"content":"# Copied from transformers.models.mbart.modeling_mbart.MBartEncoderLayer with MBart->Whisper, MBART->WHISPER"}],"contextAfter":[{"line":807,"content":"def __init__(self, config: WhisperConfig):"},{"line":808,"content":"super().__init__()"},{"line":809,"content":"self.embed_dim = config.d_model"},{"line":810,"content":""},{"line":811,"content":"self.self_attn = WHISPER_ATTENTION_CLASSES[config._attn_implementation]("}],"matches":["class WhisperEncoder"]},{"file":"modeling_whisper.py","line":1159,"content":"class WhisperEncoder(WhisperPreTrainedModel):","contextBefore":[{"line":1154,"content":"return_dict (`bool`, *optional*):"},{"line":1155,"content":"Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple."},{"line":1156,"content":"\"\"\""},{"line":1157,"content":""},{"line":1158,"content":""}],"contextAfter":[{"line":1160,"content":"\"\"\""},{"line":1161,"content":"Transformer encoder consisting of *config.encoder_layers* self attention layers. Each layer is a"},{"line":1162,"content":"[`WhisperEncoderLayer`]."},{"line":1163,"content":""},{"line":1164,"content":"Args:"}],"matches":["class WhisperEncoder"]}]}
```

14. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
      "startLine": 1210
    }
  ],
  "toolPurpose": "- I want to read the encoder forward implementation from this isolated checkout to determine how hidden states are represented for tuple and structured outputs."
}
```
Output:
```

File successfully read, file name modeling_whisper.py with file path: enc_file_88jgkl/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py

**File Read Information:**
- Lines read: 1210 to 3001 (1792 lines)
- Total lines in file: 3001
- Remaining lines: 0

Content:
        return_dict=None,
    ):
        r"""
        Args:
            input_features (`torch.LongTensor` of shape `(batch_size, feature_size, sequence_length)`):
                Float values of mel features extracted from the raw speech waveform. Raw speech waveform can be
                obtained by loading a `.flac` or `.wav` audio file into an array of type `List[float]` or a
                `numpy.ndarray`, *e.g.* via the soundfile library (`pip install soundfile`). To prepare the array into
                `input_features`, the [`AutoFeatureExtractor`] should be used for extracting the mel features, padding
                and conversion into a tensor of type `torch.FloatTensor`. See [`~WhisperFeatureExtractor.__call__`]
            attention_mask (`torch.Tensor`)`, *optional*):
                Whisper does not support masking of the `input_features`, this argument is preserved for compatibility,
                but it is not used. By default the silence in the input log mel spectrogram are ignored.
            head_mask (`torch.Tensor` of shape `(encoder_layers, encoder_attention_heads)`, *optional*):
                Mask to nullify selected heads of the attention modules. Mask values selected in `[0, 1]`:

                - 1 indicates the head is **not masked**,
                - 0 indicates the head is **masked**.
            output_attentions (`bool`, *optional*):
                Whether or not to return the attentions tensors of all attention layers. See `attentions` under
                returned tensors for more detail.
            output_hidden_states (`bool`, *optional*):
                Whether or not to return the hidden states of all layers. See `hidden_states` under returned tensors
                for more detail.
            return_dict (`bool`, *optional*):
                Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple.
        """

        expected_seq_length = self.config.max_source_positions * self.conv1.stride[0] * self.conv2.stride[0]
        if input_features.shape[-1] != expected_seq_length:
            raise ValueError(
                f"Whisper expects the mel input features to be of length {expected_seq_length}, but found {input_features.shape[-1]}. Make sure to pad the input mel features to {expected_seq_length}."
            )

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict
        inputs_embeds = nn.functional.gelu(self.conv1(input_features))
        inputs_embeds = nn.functional.gelu(self.conv2(inputs_embeds))

        inputs_embeds = inputs_embeds.permute(0, 2, 1)
        embed_pos = self.embed_positions.weight

        hidden_states = inputs_embeds + embed_pos
        hidden_states = nn.functional.dropout(hidden_states, p=self.dropout, training=self.training)

        encoder_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None

        # check if head_mask has a correct number of layers specified if desired
        if head_mask is not None:
            assert head_mask.size()[0] == (
                len(self.layers)
            ), f"The head_mask should be specified for {len(self.layers)} layers, but it is for {head_mask.size()[0]}."

        for idx, encoder_layer in enumerate(self.layers):
            if output_hidden_states:
                encoder_states = encoder_states + (hidden_states,)
            # add LayerDrop (see https://arxiv.org/abs/1909.11556 for description)
            to_drop = False
            if self.training:
                dropout_probability = torch.rand([])
                if dropout_probability  0 and self.training:
            # generate indices & apply SpecAugment along time axis
            mask_time_indices = _compute_mask_indices(
                (batch_size, sequence_length),
                mask_prob=self.config.mask_time_prob,
                mask_length=self.config.mask_time_length,
                attention_mask=attention_mask,
                min_masks=self.config.mask_time_min_masks,
            )
            mask_time_indices = torch.tensor(mask_time_indices, device=input_features.device, dtype=torch.bool)
            mask_time_indices = mask_time_indices[:, None].expand(-1, hidden_size, -1)
            input_features[mask_time_indices] = 0

        if self.config.mask_feature_prob > 0 and self.training:
            # generate indices & apply SpecAugment along feature axis
            mask_feature_indices = _compute_mask_indices(
                (batch_size, hidden_size),
                mask_prob=self.config.mask_feature_prob,
                mask_length=self.config.mask_feature_length,
                min_masks=self.config.mask_feature_min_masks,
            )
            mask_feature_indices = torch.tensor(mask_feature_indices, device=input_features.device, dtype=torch.bool)
            input_features[mask_feature_indices] = 0

        return input_features

    @add_start_docstrings_to_model_forward(WHISPER_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=Seq2SeqModelOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_features: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        decoder_input_ids: Optional[torch.LongTensor] = None,
        decoder_attention_mask: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        decoder_head_mask: Optional[torch.Tensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        past_key_values: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        decoder_inputs_embeds: Optional[Tuple[torch.FloatTensor]] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple[torch.Tensor], Seq2SeqModelOutput]:
        r"""
        Returns:

        Example:
         ```python
         >>> import torch
         >>> from transformers import AutoFeatureExtractor, WhisperModel
         >>> from datasets import load_dataset

         >>> model = WhisperModel.from_pretrained("openai/whisper-base")
         >>> feature_extractor = AutoFeatureExtractor.from_pretrained("openai/whisper-base")
         >>> ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
         >>> inputs = feature_extractor(ds[0]["audio"]["array"], return_tensors="pt")
         >>> input_features = inputs.input_features
         >>> decoder_input_ids = torch.tensor([[1, 1]]) * model.config.decoder_start_token_id
         >>> last_hidden_state = model(input_features, decoder_input_ids=decoder_input_ids).last_hidden_state
         >>> list(last_hidden_state.shape)
         [1, 2, 512]
         ```"""
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        use_cache = use_cache if use_cache is not None else self.config.use_cache
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if encoder_outputs is None:
            input_features = self._mask_input_features(input_features, attention_mask=attention_mask)

            encoder_outputs = self.encoder(
                input_features,
                head_mask=head_mask,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
            )
        # If the user passed a tuple for encoder_outputs, we wrap it in a BaseModelOutput when return_dict=True
        elif return_dict and not isinstance(encoder_outputs, BaseModelOutput):
            encoder_outputs = BaseModelOutput(
                last_hidden_state=encoder_outputs[0],
                hidden_states=encoder_outputs[1] if len(encoder_outputs) > 1 else None,
                attentions=encoder_outputs[2] if len(encoder_outputs) > 2 else None,
            )

        # decoder outputs consists of (dec_features, past_key_value, dec_hidden, dec_attn)
        decoder_outputs = self.decoder(
            input_ids=decoder_input_ids,
            attention_mask=decoder_attention_mask,
            encoder_hidden_states=encoder_outputs[0],
            head_mask=decoder_head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            past_key_values=past_key_values,
            inputs_embeds=decoder_inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        if not return_dict:
            return decoder_outputs + encoder_outputs

        return Seq2SeqModelOutput(
            last_hidden_state=decoder_outputs.last_hidden_state,
            past_key_values=decoder_outputs.past_key_values,
            decoder_hidden_states=decoder_outputs.hidden_states,
            decoder_attentions=decoder_outputs.attentions,
            cross_attentions=decoder_outputs.cross_attentions,
            encoder_last_hidden_state=encoder_outputs.last_hidden_state,
            encoder_hidden_states=encoder_outputs.hidden_states,
            encoder_attentions=encoder_outputs.attentions,
        )

@add_start_docstrings(
    "The Whisper Model with a language modeling head. Can be used for automatic speech recognition.",
    WHISPER_START_DOCSTRING,
)
class WhisperForConditionalGeneration(WhisperPreTrainedModel):
    base_model_prefix = "model"
    _tied_weights_keys = ["proj_out.weight"]

    def __init__(self, config: WhisperConfig):
        super().__init__(config)
        self.model = WhisperModel(config)
        self.proj_out = nn.Linear(config.d_model, config.vocab_size, bias=False)

        # Initialize weights and apply final processing
        self.post_init()

    def get_encoder(self):
        return self.model.get_encoder()

    def get_decoder(self):
        return self.model.get_decoder()

    def get_output_embeddings(self):
        return self.proj_out

    def set_output_embeddings(self, new_embeddings):
        self.proj_out = new_embeddings

    def get_input_embeddings(self) -> nn.Module:
        return self.model.get_input_embeddings()

    def freeze_encoder(self):
        """
        Calling this function will disable the gradient computation for the Whisper encoder so that its parameters will
        not be updated during training.
        """
        self.model.encoder._freeze_parameters()

    @add_start_docstrings_to_model_forward(WHISPER_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=Seq2SeqLMOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_features: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.LongTensor] = None,
        decoder_input_ids: Optional[torch.LongTensor] = None,
        decoder_attention_mask: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        decoder_head_mask: Optional[torch.Tensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        past_key_values: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        decoder_inputs_embeds: Optional[Tuple[torch.FloatTensor]] = None,
        labels: Optional[torch.LongTensor] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple[torch.Tensor], Seq2SeqLMOutput]:
        r"""
        labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
            Labels for computing the language modeling loss. Indices should either be in `[0, ..., config.vocab_size]`
            or -100 (see `input_ids` docstring). Tokens with indices set to `-100` are ignored (masked), the loss is
            only computed for the tokens with labels in `[0, ..., config.vocab_size]`.

        Returns:

        Example:

        ```python
        >>> import torch
        >>> from transformers import AutoProcessor, WhisperForConditionalGeneration
        >>> from datasets import load_dataset

        >>> processor = AutoProcessor.from_pretrained("openai/whisper-tiny.en")
        >>> model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny.en")

        >>> ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")

        >>> inputs = processor(ds[0]["audio"]["array"], return_tensors="pt")
        >>> input_features = inputs.input_features

        >>> generated_ids = model.generate(inputs=input_features)

        >>> transcription = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
        >>> transcription
        ' Mr. Quilter is the apostle of the middle classes, and we are glad to welcome his gospel.'
        ```"""
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if labels is not None:
            if decoder_input_ids is None and decoder_inputs_embeds is None:
                decoder_input_ids = shift_tokens_right(
                    labels, self.config.pad_token_id, self.config.decoder_start_token_id
                )

        outputs = self.model(
            input_features,
            attention_mask=attention_mask,
            decoder_input_ids=decoder_input_ids,
            encoder_outputs=encoder_outputs,
            decoder_attention_mask=decoder_attention_mask,
            head_mask=head_mask,
            decoder_head_mask=decoder_head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            past_key_values=past_key_values,
            decoder_inputs_embeds=decoder_inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )
        lm_logits = self.proj_out(outputs[0])

        loss = None
        if labels is not None:
            loss_fct = CrossEntropyLoss()
            # move labels to correct device to enable PP
            labels = labels.to(lm_logits.device)
            loss = loss_fct(lm_logits.view(-1, self.config.vocab_size), labels.reshape(-1))

        if not return_dict:
            output = (lm_logits,) + outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return Seq2SeqLMOutput(
            loss=loss,
            logits=lm_logits,
            past_key_values=outputs.past_key_values,
            decoder_hidden_states=outputs.decoder_hidden_states,
            decoder_attentions=outputs.decoder_attentions,
            cross_attentions=outputs.cross_attentions,
            encoder_last_hidden_state=outputs.encoder_last_hidden_state,
            encoder_hidden_states=outputs.encoder_hidden_states,
            encoder_attentions=outputs.encoder_attentions,
        )

    def generate(
        self,
        input_features: Optional[torch.Tensor] = None,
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
        num_segment_frames: Optional[int] = None,
        return_token_timestamps: Optional[bool] = None,
        return_segments: bool = False,
        attention_mask: Optional[torch.Tensor] = None,
        time_precision: int = 0.02,
        return_dict_in_generate: Optional[bool] = None,
        **kwargs,
    ):
        """
        Transcribes or translates passed mel input features to a sequence of token ids.

        Most generation-controlling parameters are set in `generation_config` which, if not passed, will be set to the
        model's default generation configuration. You can override any `generation_config` by passing the corresponding
        parameters to generate(), e.g. `.generate(inputs, num_beams=4, do_sample=True)`.

        For an overview of generation strategies and code examples, check out the [following
        guide](./generation_strategies).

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
                Language token to use for generation, can be either in the form of ``, `en` or `english`. You can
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
            return_segments (`bool`, *optional*, defaults to `False`):
                Whether to additionally return a list of all segments. Note that this option can only be enabled
                when doing long-form transcription.
            attention_mask (`torch.Tensor`, *optional*):
                `attention_mask` needs to be passed when doing long-form transcription using a batch size > 1.
            time_precision (`int`, *optional*, defaults to 0.02):
                The duration of output token in seconds. *E.g.* 0.02 means that a generated token on average accounts
                for 20 ms.
            return_dict_in_generate (`bool`, *optional*, defaults to `False`):
                Whether or not to return a [`~utils.ModelOutput`] instead of just returning the generated tokens.
                Note that when doing long-form transcription, `return_dict_in_generate` can only be enabled when
                `return_segments` is set True. In this case the generation outputs of each segment is added to each
                segment.
            kwargs (`Dict[str, Any]`, *optional*):
                Ad hoc parametrization of `generate_config` and/or additional model-specific kwargs that will be
                forwarded to the `forward` function of the model. If the model is an encoder-decoder model, encoder
                specific kwargs should not be prefixed and decoder specific kwargs should be prefixed with *decoder_*.

        Return:
            [`~utils.ModelOutput`] or `torch.LongTensor` or `Dict[str, Any]`: A [`~utils.ModelOutput`] (if `return_dict_in_generate=True`
            or when `config.return_dict_in_generate=True`) or a `torch.FloatTensor` or a dict of segments when `return_segments=True`.

                If the passed input is > 30 seconds / > 3000 mel input features and `return_segments=True` then a dictionary of generated sequence ids, called `sequences` and a list of each generated segment is returned.

                else if the passed input is = 3000 mel input features, the possible [`~utils.ModelOutput`] types are:

                    - [`~generation.GenerateEncoderDecoderOutput`],
                    - [`~generation.GenerateBeamEncoderDecoderOutput`]

                else only the generated output sequence ids are returned.

        Example:

        - *Longform transcription*: To transcribe or translate audios longer than 30 seconds, process the audio files without truncation and pass all mel features at once to generate.

        ```python
        >>> import torch
        >>> from transformers import AutoProcessor, WhisperForConditionalGeneration
        >>> from datasets import load_dataset, Audio

        >>> processor = AutoProcessor.from_pretrained("openai/whisper-tiny.en")
        >>> model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny.en")
        >>> model.cuda()

        >>> # load audios > 30 seconds
        >>> ds = load_dataset("distil-whisper/meanwhile", "default")["test"]
        >>> # resample to 16kHz
        >>> ds = ds.cast_column("audio", Audio(sampling_rate=16000))
        >>> # take first 8 audios and retrieve array
        >>> audio = ds[:8]["audio"]
        >>> audio = [x["array"] for x in audio]

        >>> # make sure to NOT truncate the input audio, to return the `attention_mask` and to pad to the longest audio
        >>> inputs = processor(audio, return_tensors="pt", truncation=False, padding="longest", return_attention_mask=True, sampling_rate=16_000)
        >>> inputs = inputs.to("cuda", torch.float32)

        >>> # transcribe audio to ids
        >>> generated_ids = model.generate(**inputs)

        >>> transcription = processor.batch_decode(generated_ids, skip_special_tokens=True)
        >>> transcription[0]
        ' Folks, if you watch the show, you know, I spent a lot of time right over there. Patiently and astutely scrutinizing the boxwood and mahogany chest set of the day's biggest stories developing the central headline pawns, definitely maneuvering an oso topical night to F6, fainting a classic Sicilian, nade door variation on the news, all the while seeing eight moves deep and patiently marshalling the latest press releases into a fisher's shows in Lip Nitsky attack that culminates in the elegant lethal slow-played, all-passant checkmate that is my nightly monologue. But sometimes, sometimes, folks, I. CHEERING AND APPLAUSE Sometimes I startle away, cubside down in the monkey bars of a condemned playground on a super fun site. Get all hept up on goofballs. Rummage that were discarded tag bag of defective toys. Yank out a fist bowl of disembodied doll limbs, toss them on a stained kid's place mat from a defunct dennies. set up a table inside a rusty cargo container down by the Wharf and challenged toothless drifters to the godless bughouse blitz of tournament that is my segment. Meanwhile!'
        ```

        - *Shortform transcription*: If passed mel input features are >> import torch
        >>> from transformers import AutoProcessor, WhisperForConditionalGeneration
        >>> from datasets import load_dataset

        >>> processor = AutoProcessor.from_pretrained("openai/whisper-tiny.en")
        >>> model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny.en")

        >>> ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")

        >>> inputs = processor(ds[0]["audio"]["array"], return_tensors="pt")
        >>> input_features = inputs.input_features

        >>> generated_ids = model.generate(inputs=input_features)

        >>> transcription = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
        >>> transcription
        ' Mr. Quilter is the apostle of the middle classes, and we are glad to welcome his gospel.'
        ```

        """

        if "inputs" in kwargs:
            input_features = kwargs.pop("inputs")
            warnings.warn(
                "The input name `inputs` is deprecated. Please make sure to use `input_features` instead.",
                FutureWarning,
            )

        if generation_config is None:
            generation_config = copy.deepcopy(self.generation_config)

        return_dict_in_generate = (
            return_dict_in_generate
            if return_dict_in_generate is not None
            else generation_config.return_dict_in_generate
        )

        input_stride = self.model.encoder.conv1.stride[0] * self.model.encoder.conv2.stride[0]
        if num_segment_frames is None:
            num_segment_frames = input_stride * self.config.max_source_positions

        # 1. Check whether we're in shortform or longform mode
        if input_features is not None:
            total_input_frames = input_features.shape[-1]
        elif "encoder_outputs" in kwargs:
            encoder_outputs_shape = (
                kwargs["encoder_outputs"][0].shape
                if isinstance(kwargs["encoder_outputs"], BaseModelOutput)
                else kwargs["encoder_outputs"].shape
            )
            total_input_frames = encoder_outputs_shape[1] * input_stride
        else:
            raise ValueError("Make sure to provide either `input_features` or `encoder_outputs` to `generate`.")

        is_shortform = total_input_frames  30 seconds) which automatically enables long-form generation which "
                    "requires the model to predict timestamp tokens. Please either pass `return_timestamps=True` or make sure to pass no more than 3000 mel input features."
                )

            if not hasattr(generation_config, "no_timestamps_token_id"):
                raise ValueError(
                    "You have passed more than 3000 mel input features (> 30 seconds) which automatically enables long-form generation which "
                    "requires the generation config to have `no_timestamps_token_id` correctly. "
                    "Make sure to initialize the generation config with the correct attributes that are needed such as `no_timestamps_token_id`. "
                    "For more details on how to generate the approtiate config, refer to https://github.com/huggingface/transformers/issues/21878#issuecomment-1451902363"
                    "or make sure to pass no more than 3000 mel input features."
                )

            logger.info("Setting `return_timestamps=True` for long-form generation.")
            generation_config.return_timestamps = True
        else:
            generation_config.return_timestamps = False

        # 3. Make sure to correctly set language-related parameters
        if is_multilingual is not None:
            if not hasattr(generation_config, "is_multilingual"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `is_multilingual` argument "
                    "to `generate`. Please update the generation config as per the instructions "
                    "https://github.com/huggingface/transformers/issues/25084#issuecomment-1664398224"
                )
            generation_config.is_multilingual = is_multilingual

        if hasattr(generation_config, "is_multilingual") and not generation_config.is_multilingual:
            if task is not None or language is not None:
                raise ValueError(
                    "Cannot specify `task` or `language` for an English-only model. If the model is intended to be "
                    "multilingual, pass `is_multilingual=True` to generate, or update the generation config."
                )

        if language is not None:
            if not hasattr(generation_config, "lang_to_id"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `language` argument "
                    "to `generate`. Either set the language using the `forced_decoder_ids` in the model config, "
                    "or update the generation config as per the instructions https://github.com/huggingface/transformers/issues/25084#issuecomment-1664398224"
                )
            language = language.lower()
            generation_config.language = language
        if task is not None:
            if not hasattr(generation_config, "task_to_id"):
                raise ValueError(
                    "The generation config is outdated and is thus not compatible with the `task` argument "
                    "to `generate`. Either set the task using the `forced_decoder_ids` in the model config, "
                    "or update the generation config as per the instructions https://github.com/huggingface/transformers/issues/25084#issuecomment-1664398224"
                )
            generation_config.task = task

        # 4. Add forced decoder ids depending on passed `language`, `task`,`prompt_ids`, `return_token_timestamps` and `return_timestamps`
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
                    language_token = f""
                elif generation_config.language in TO_LANGUAGE_CODE.values():
                    language_token = f""
                else:
                    is_language_code = len(generation_config.language) == 2
                    raise ValueError(
                        f"Unsupported language: {generation_config.language}. Language should be one of:"
                        f" {list(TO_LANGUAGE_CODE.values()) if is_language_code else list(TO_LANGUAGE_CODE.keys())}."
                    )
                if language_token not in generation_config.lang_to_id:
                    raise ValueError(
                        f"{language_token} is not supported by this specific model as it is not in the `generation_config.lang_to_id`."
                        "(You should just add it to the generation config)"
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
            text_prompt_ids = text_prompt_ids[-self.config.max_target_positions // 2 - 1 :]
            # Set the decoder_start_token_id to 
            kwargs.update({"decoder_start_token_id": decoder_start_token_id})

            # If the user passes `max_new_tokens`, increase its number to account for the prompt
            if kwargs.get("max_new_tokens", None) is not None:
                kwargs["max_new_tokens"] += len(text_prompt_ids)
                if kwargs["max_new_tokens"] >= self.config.max_target_positions:
                    raise ValueError(
                        f"The length of the sliced `prompt_ids` is {len(text_prompt_ids)}, and the `max_new_tokens` "
                        f"{kwargs['max_new_tokens'] - len(text_prompt_ids)}. Thus, the combined length of the sliced "
                        f"`prompt_ids` and `max_new_tokens` is: {kwargs['max_new_tokens']}. This exceeds the "
                        f"`max_target_positions` of the Whisper model: {self.config.max_target_positions}. "
                        "You should either reduce the length of your prompt, or reduce the value of `max_new_tokens`, "
                        f"so that their combined length is less that {self.config.max_target_positions}."
                    )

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

        if return_token_timestamps:
            kwargs["output_attentions"] = True
            return_dict_in_generate = True
            kwargs["output_scores"] = True

            if getattr(generation_config, "task", None) == "translate":
                logger.warning("Token-level timestamps may not be reliable for task 'translate'.")
            if not hasattr(generation_config, "alignment_heads"):
                raise ValueError(
                    "Model generation config has no `alignment_heads`, token-level timestamps not available. "
                    "See https://gist.github.com/hollance/42e32852f24243b748ae6bc1f985b13a on how to add this property to the generation config."
                )

            if kwargs.get("num_frames") is not None:
                generation_config.num_frames = kwargs.pop("num_frames")

        if generation_config.return_timestamps is True:
            last_forced_decoder_ids = (
                generation_config.forced_decoder_ids[-1][-1]
                if hasattr(self.config, "forced_decoder_ids") and self.config.forced_decoder_ids
                else None
            )
            if last_forced_decoder_ids == self.generation_config.no_timestamps_token_id:
                # remove no_timestamp to be forcefully generated if we want to return timestamps
                # this is also important to make sure `WhisperTimeStampLogitsProcessor` functions correctly
                forced_decoder_ids = generation_config.forced_decoder_ids[:-1]
                # Make sure that if list is empty we set it to None
                generation_config.forced_decoder_ids = None if len(forced_decoder_ids) == 0 else forced_decoder_ids

            timestamp_processor = [WhisperTimeStampLogitsProcessor(generation_config)]
            logits_processor = (
                timestamp_processor if logits_processor is None else timestamp_processor + logits_processor
            )

        # 5. If we're in shortform mode, simple generate the whole input at once and return the output
        if is_shortform:
            outputs = super().generate(
                input_features,
                generation_config,
                logits_processor,
                stopping_criteria,
                prefix_allowed_tokens_fn,
                synced_gpus,
                return_dict_in_generate=return_dict_in_generate,
                **kwargs,
            )

            if return_token_timestamps and hasattr(generation_config, "alignment_heads"):
                num_frames = getattr(generation_config, "num_frames", None)
                outputs["token_timestamps"] = self._extract_token_timestamps(
                    outputs, generation_config.alignment_heads, num_frames=num_frames
                )

            return outputs

        # 6. Else we're in longform mode which is more complex. We need to chunk the audio input depending on when the model generated
        # timestamp tokens
        # 6.1 Set running parameters for while loop
        if not return_segments and return_dict_in_generate:
            raise ValueError(
                "Make sure to set `return_segments=True` to return generation outputs as part of the `'segments' key.`"
            )

        # if input is longer than 30 seconds we default to long-form generation
        timestamp_begin = self.generation_config.no_timestamps_token_id + 1
        # input stride is mel frames per encoder output vector which is the product of all conv strides
        batch_size = input_features.shape[0]

        if batch_size > 1 and attention_mask is None:
            raise ValueError(
                "When doing long-form audio transcription, make sure to pass an `attention_mask`. You can retrieve the `attention_mask` by doing `processor(audio, ..., return_attention_mask=True)` "
            )
        elif batch_size > 1:
            max_frames = attention_mask.sum(-1).cpu().to(torch.long)
            seek = torch.zeros((batch_size,), dtype=torch.long)
        else:
            max_frames = torch.ones((1,), dtype=torch.long) * total_input_frames
            seek = torch.zeros((1,), dtype=torch.long)

        current_segments = [[] for _ in range(batch_size)]
        cur_to_prev_index_map = list(range(batch_size))

        # batch size can decrease during the run
        cur_bsz = prev_bsz = batch_size

        # 6.2 Transcribe audio until we reach the end of all input audios
        while (seek  1 we need to dynamically reduce the batch size during the loop
            # in case one audio finished earlier than another one. Thus, we need to keep a table of "previous-index-2-current-index" in order
            # to know which original audio is being decoded
            new_cur_to_prev_index_map = []
            for i in range(prev_bsz):
                prev_i = cur_to_prev_index_map[i]
                if seek[prev_i] >= max_frames[prev_i]:
                    cut_index = i + (cur_bsz - prev_bsz)
                    cur_bsz -= 1
                    input_features = torch.cat([input_features[:cut_index], input_features[cut_index + 1 :]], dim=0)
                else:
                    # cut out index that goes away
                    new_cur_to_prev_index_map.append(prev_i)

            # 6.4  Set updated index map, duration of previously decoded chunks and number of max frames of current decoding chunk
            cur_to_prev_index_map = new_cur_to_prev_index_map
            time_offset = seek * time_precision / input_stride
            seek_num_frames = (max_frames - seek).clamp(max=num_segment_frames)

            # 6.5 Make sure that all inputs are padded to the same input length
            segment_input = []
            for i in range(cur_bsz):
                prev_i = cur_to_prev_index_map[i]
                segment_input_slice = input_features[
                    i : i + 1, :, seek[prev_i] : seek[prev_i] + seek_num_frames[prev_i]
                ]

                if segment_input_slice.shape[-1]  1, we make sure to pad the output
        sequences = []
        max_total_length = 0
        for current_segment_list in current_segments:
            sequences.append(torch.cat([d["tokens"] for d in current_segment_list], dim=-1))
            max_total_length = max(max_total_length, len(sequences[-1]))

        for i in range(batch_size):
            sequences[i] = F.pad(
                sequences[i], pad=(0, max_total_length - len(sequences[i])), value=self.generation_config.pad_token_id
            )

        sequences = torch.stack(sequences, dim=0)

        # 8. If we return all segments, the predicted output sequences are put under `"sequences"`.
        if return_segments:
            return {"sequences": sequences, "segments": current_segments}

        return sequences

    @staticmethod
    def _retrieve_segment(
        seek_sequence,
        seek_outputs,
        time_offset,
        timestamp_begin,
        seek_num_frames,
        cur_bsz,
        time_precision,
        input_stride,
        prev_idx,
        idx,
    ):
        # find the predicted "end of segment" predictions of Whisper
        # "end of segment" predictions occur whenever Whisper predicts a timestamp token
        timestamp_tokens: torch.Tensor = seek_sequence.ge(timestamp_begin)
        single_timestamp_ending = timestamp_tokens[-2:].tolist() == cur_bsz * [[False, True]]
        timestamp_segment_indices = torch.where(timestamp_tokens[:-1] & timestamp_tokens[1:])[0]

        # If whisper predicted a "end of segment" via a timestep token, let's go ever each
        # "end of segment" prediction and slice the decoding into segments accordingly
        if len(timestamp_segment_indices) > 0:
            # if the output contains two consecutive timestamp tokens
            slices = timestamp_segment_indices.tolist()
            segments = []
            if single_timestamp_ending:
                slices.append(len(seek_sequence))

            last_slice = 0
            # Add each segment to list of all segments
            for current_slice in slices:
                sliced_tokens = seek_sequence[last_slice + 1 : current_slice + 1]
                start_timestamp_pos = sliced_tokens[0].item() - timestamp_begin
                end_timestamp_pos = sliced_tokens[-1].item() - timestamp_begin
                segments.append(
                    {
                        "start": time_offset[prev_idx] + start_timestamp_pos * time_precision,
                        "end": time_offset[prev_idx] + end_timestamp_pos * time_precision,
                        "tokens": sliced_tokens,
                        "result": seek_outputs[idx],
                    }
                )
                last_slice = current_slice

            if single_timestamp_ending:
                # single timestamp at the end means no speech after the last timestamp.
                segment_offset = seek_num_frames[prev_idx]
            else:
                # otherwise, ignore the unfinished segment and seek to the last timestamp
                # here we throw away all predictions after the last predicted "end of segment"
                # since we are cutting right in the middle of an audio
                last_timestamp_pos = seek_sequence[last_slice].item() - timestamp_begin
                segment_offset = last_timestamp_pos * input_stride
        else:
            # If whisper does not predict any "end of segment" token, then
            # the whole decoding is considered a segment and we add it to the list of segments
            timestamps = seek_sequence[timestamp_tokens.nonzero().flatten()]
            last_timestamp_pos = seek_num_frames[prev_idx]
            if timestamps.numel() > 0 and timestamps[-1].item() != timestamp_begin:
                # no consecutive timestamps but it has a timestamp; use the last one.
                last_timestamp_pos = timestamps[-1].item() - timestamp_begin

            segments = [
                {
                    "start": time_offset[prev_idx],
                    "end": time_offset[prev_idx] + last_timestamp_pos * time_precision,
                    "tokens": seek_sequence,
                    "result": seek_outputs[idx],
                }
            ]
            segment_offset = seek_num_frames[prev_idx]

        return segments, segment_offset

    def prepare_inputs_for_generation(
        self,
        decoder_input_ids,
        past_key_values=None,
        use_cache=None,
        encoder_outputs=None,
        attention_mask=None,
        **kwargs,
    ):
        if past_key_values is not None:
            past_length = past_key_values[0][0].shape[2]

            # Some generation methods already pass only the last input ID
            if decoder_input_ids.shape[1] > past_length:
                remove_prefix_length = past_length
            else:
                # Default to old behavior: keep only final ID
                remove_prefix_length = decoder_input_ids.shape[1] - 1

            decoder_input_ids = decoder_input_ids[:, remove_prefix_length:]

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
            reordered_past += (
                tuple(past_state.index_select(0, beam_idx.to(past_state.device)) for past_state in layer_past),
            )
        return reordered_past

    def _extract_token_timestamps(self, generate_outputs, alignment_heads, time_precision=0.02, num_frames=None):
        """
        Calculates token-level timestamps using the encoder-decoder cross-attentions and dynamic time-warping (DTW) to
        map each output token to a position in the input audio. If `num_frames` is specified, the encoder-decoder
        cross-attentions will be cropped before applying DTW.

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

        if "beam_indices" in generate_outputs:
            # If beam search has been used, the output sequences may have been generated for more timesteps than their sequence_lengths
            # since the beam search strategy chooses the most probable sequences at the end of the search.
            # In that case, the cross_attentions weights are too long and we have to make sure that they have the right output_length
            weight_length = (generate_outputs.beam_indices != -1).sum(-1).max()
            weights = weights[:, :, :weight_length]

            # If beam index is still -1, it means that the associated token id is EOS
            # We need to replace the index with 0 since index_select gives an error if any of the indexes is -1.
            beam_indices = generate_outputs.beam_indices[:, :weight_length]
            beam_indices = beam_indices.masked_fill(beam_indices == -1, 0)

            # Select the cross attention from the right beam for each output sequences
            weights = torch.stack(
                [
                    torch.index_select(weights[:, :, i, :], dim=0, index=beam_indices[:, i])
                    for i in range(beam_indices.shape[1])
                ],
                dim=2,
            )

        timestamps = torch.zeros_like(generate_outputs.sequences, dtype=torch.float32)
        batch_size = timestamps.shape[0]

        if num_frames is not None:
            # two cases:
            # 1. num_frames is the same for each sample -> compute the DTW matrix for each sample in parallel
            # 2. num_frames is different, compute the DTW matrix for each sample sequentially

            # we're using np.unique because num_frames can be int/list/tuple
            if len(np.unique(num_frames)) == 1:
                # if num_frames is the same, no need to recompute matrix, std and mean for each element of the batch
                num_frames = num_frames if isinstance(num_frames, int) else num_frames[0]

                weights = weights[..., : num_frames // 2]
            else:
                # num_frames is of shape (batch_size,) whereas batch_size is truely batch_size*num_return_sequences
                repeat_time = batch_size if isinstance(num_frames, int) else batch_size // len(num_frames)
                num_frames = np.repeat(num_frames, repeat_time)

        if num_frames is None or isinstance(num_frames, int):
            # Normalize and smoothen the weights.
            std = torch.std(weights, dim=-2, keepdim=True, unbiased=False)
            mean = torch.mean(weights, dim=-2, keepdim=True)
            weights = (weights - mean) / std
            weights = _median_filter(weights, self.config.median_filter_width)

            # Average the different cross-attention heads.
            weights = weights.mean(dim=1)

        # Perform dynamic time warping on each element of the batch.
        for batch_idx in range(batch_size):
            if num_frames is not None and isinstance(num_frames, (tuple, list, np.ndarray)):
                matrix = weights[batch_idx, ..., : num_frames[batch_idx] // 2]

                # Normalize and smoothen the weights.
                std = torch.std(matrix, dim=-2, keepdim=True, unbiased=False)
                mean = torch.mean(matrix, dim=-2, keepdim=True)
                matrix = (matrix - mean) / std
                matrix = _median_filter(matrix, self.config.median_filter_width)

                # Average the different cross-attention heads.
                matrix = matrix.mean(dim=0)
            else:
                matrix = weights[batch_idx]

            text_indices, time_indices = _dynamic_time_warping(-matrix.cpu().double().numpy())
            jumps = np.pad(np.diff(text_indices), (1, 0), constant_values=1).astype(bool)
            jump_times = time_indices[jumps] * time_precision
            timestamps[batch_idx, 1:] = torch.tensor(jump_times)

        return timestamps

class WhisperDecoderWrapper(WhisperPreTrainedModel):
    """
    This wrapper class is a helper class to correctly load pretrained checkpoints when the causal language model is
    used in combination with the [`EncoderDecoderModel`] framework.
    """

    def __init__(self, config):
        super().__init__(config)
        config.is_encoder_decoder = False
        self.decoder = WhisperDecoder(config)

    def get_input_embeddings(self):
        return self.decoder.embed_tokens

    def set_input_embeddings(self, value):
        self.decoder.embed_tokens = value

    def forward(self, *args, **kwargs):
        return self.decoder(*args, **kwargs)

@add_start_docstrings(
    """
    Whisper decoder with with a language modeling head on top (linear layer with weights tied to the input embeddings).
    """,
    WHISPER_START_DOCSTRING,
)
class WhisperForCausalLM(WhisperPreTrainedModel):
    _tied_weights_keys = ["proj_out.weight"]
    main_input_name = "input_ids"

    def __init__(self, config):
        super().__init__(config)
        config.is_encoder_decoder = False
        self.model = WhisperDecoderWrapper(config)

        self.proj_out = nn.Linear(config.hidden_size, config.vocab_size, bias=False)

        # Initialize weights and apply final processing
        self.post_init()

    def get_output_embeddings(self):
        return self.proj_out

    def set_output_embeddings(self, new_embeddings):
        self.proj_out = new_embeddings

    def get_input_embeddings(self) -> nn.Module:
        return self.model.get_input_embeddings()

    def set_input_embeddings(self, value):
        self.model.set_input_embeddings(value)

    def set_decoder(self, decoder):
        self.model.decoder = decoder

    def get_decoder(self):
        return self.model.decoder

    @replace_return_docstrings(output_type=CausalLMOutputWithCrossAttentions, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_ids: torch.LongTensor = None,
        attention_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[torch.FloatTensor]] = None,
        head_mask: Optional[torch.Tensor] = None,
        cross_attn_head_mask: Optional[torch.Tensor] = None,
        past_key_values: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        inputs_embeds: Optional[torch.FloatTensor] = None,
        labels: Optional[torch.LongTensor] = None,
        use_cache: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, CausalLMOutputWithCrossAttentions]:
        r"""
        Args:
            input_ids (`torch.LongTensor` of shape `(batch_size, sequence_length)`):
                Indices of input sequence tokens in the vocabulary. Padding will be ignored by default should you
                provide it. Indices can be obtained using [`AutoTokenizer`]. See [`PreTrainedTokenizer.encode`] and
                [`PreTrainedTokenizer.__call__`] for details. [What are input IDs?](../glossary#input-ids)
            attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):
                Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:
                - 1 for tokens that are **not masked**,
                - 0 for tokens that are **masked**.
                [What are attention masks?](../glossary#attention-mask)
            encoder_outputs  (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`, *optional*):
                Sequence of hidden-states at the output of the last layer of the encoder. Used in the cross-attention
                if the model is configured as a decoder.
            head_mask (`torch.Tensor` of shape `(decoder_layers, decoder_attention_heads)`, *optional*):
                Mask to nullify selected heads of the attention modules. Mask values selected in `[0, 1]`:
                - 1 indicates the head is **not masked**,
                - 0 indicates the head is **masked**.
            cross_attn_head_mask (`torch.Tensor` of shape `(decoder_layers, decoder_attention_heads)`, *optional*):
                Mask to nullify selected heads of the cross-attention modules. Mask values selected in `[0, 1]`:
                - 1 indicates the head is **not masked**,
                - 0 indicates the head is **masked**.
            past_key_values (`tuple(tuple(torch.FloatTensor))`, *optional*, returned when `use_cache=True` is passed or when `config.use_cache=True`):
                Tuple of `tuple(torch.FloatTensor)` of length `config.n_layers`, with each tuple having 2 tensors of
                shape `(batch_size, num_heads, sequence_length, embed_size_per_head)`) and 2 additional tensors of
                shape `(batch_size, num_heads, encoder_sequence_length, embed_size_per_head)`. The two additional
                tensors are only required when the model is used as a decoder in a Sequence to Sequence model. Contains
                pre-computed hidden-states (key and values in the self-attention blocks and in the cross-attention
                blocks) that can be used (see `past_key_values` input) to speed up sequential decoding. If
                `past_key_values` are used, the user can optionally input only the last `decoder_input_ids` (those that
                don't have their past key value states given to this model) of shape `(batch_size, 1)` instead of all
                `decoder_input_ids` of shape `(batch_size, sequence_length)`.
            inputs_embeds (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`, *optional*):
                Optionally, instead of passing `input_ids` you can choose to directly pass an embedded representation.
                This is useful if you want more control over how to convert `input_ids` indices into associated vectors
                than the model's internal embedding lookup matrix.
            labels (`torch.LongTensor` of shape `(batch_size, sequence_length)`, *optional*):
                Labels for computing the masked language modeling loss. Indices should either be in `[0, ...,
                config.vocab_size]` or -100 (see `input_ids` docstring). Tokens with indices set to `-100` are ignored
                (masked), the loss is only computed for the tokens with labels in `[0, ..., config.vocab_size]`.
            use_cache (`bool`, *optional*):
                If set to `True`, `past_key_values` key value states are returned and can be used to speed up decoding
                (see `past_key_values`).
                - 1 for tokens that are **not masked**,
                - 0 for tokens that are **masked**.
            output_attentions (`bool`, *optional*):
                Whether or not to return the attentions tensors of all attention layers. See `attentions` under
                returned tensors for more detail.
            output_hidden_states (`bool`, *optional*):
                Whether or not to return the hidden states of all layers. See `hidden_states` under returned tensors
                for more detail.
            return_dict (`bool`, *optional*):
                Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple.

        Returns:

        Example:

        ```python
        >>> from transformers import WhisperForCausalLM, WhisperForConditionalGeneration, WhisperProcessor
        >>> import torch
        >>> from datasets import load_dataset

        >>> processor = WhisperProcessor.from_pretrained("openai/whisper-large-v2")
        >>> model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-large-v2")

        >>> assistant_model = WhisperForCausalLM.from_pretrained("distil-whisper/distil-large-v2")

        >>> ds = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation")
        >>> sample = ds[0]["audio"]
        >>> input_features = processor(
        ...     sample["array"], sampling_rate=sample["sampling_rate"], return_tensors="pt"
        ... ).input_features

        >>> predicted_ids = model.generate(input_features, assistant_model=assistant_model)

        >>> # decode token ids to text
        >>> transcription = processor.batch_decode(predicted_ids, skip_special_tokens=True)[0]
        >>> transcription
        ' Mr. Quilter is the apostle of the middle classes and we are glad to welcome his gospel.'
        ```"""
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # If the user passed a tuple or `BaseModelOutput` for encoder_outputs, we extract only the hidden states
        if isinstance(encoder_outputs, (BaseModelOutput, tuple, list)):
            encoder_outputs = encoder_outputs[0]

        # decoder outputs consists of (dec_features, layer_state, dec_hidden, dec_attn)
        outputs = self.model.decoder(
            input_ids=input_ids,
            attention_mask=attention_mask,
            encoder_hidden_states=encoder_outputs,
            head_mask=head_mask,
            cross_attn_head_mask=cross_attn_head_mask,
            past_key_values=past_key_values,
            inputs_embeds=inputs_embeds,
            use_cache=use_cache,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        logits = self.proj_out(outputs[0])

        loss = None
        if labels is not None:
            labels = labels.to(logits.device)
            loss_fct = CrossEntropyLoss()
            loss = loss_fct(logits.view(-1, self.config.vocab_size), labels.view(-1))

        if not return_dict:
            output = (logits,) + outputs[1:]
            return (loss,) + output if loss is not None else output

        return CausalLMOutputWithCrossAttentions(
            loss=loss,
            logits=logits,
            past_key_values=outputs.past_key_values,
            hidden_states=outputs.hidden_states,
            attentions=outputs.attentions,
            cross_attentions=outputs.cross_attentions,
        )

    def prepare_inputs_for_generation(
        self,
        input_ids,
        past_key_values=None,
        use_cache=None,
        encoder_outputs=None,
        attention_mask=None,
        **kwargs,
    ):
        if past_key_values is not None:
            past_length = past_key_values[0][0].shape[2]

            # Some generation methods already pass only the last input ID
            if input_ids.shape[1] > past_length:
                remove_prefix_length = past_length
            else:
                # Default to old behavior: keep only final ID
                remove_prefix_length = input_ids.shape[1] - 1

            input_ids = input_ids[:, remove_prefix_length:]

        return {
            "encoder_outputs": encoder_outputs,
            "past_key_values": past_key_values,
            "input_ids": input_ids,
            "use_cache": use_cache,
            "attention_mask": attention_mask,
        }

    @staticmethod
    def _reorder_cache(past_key_values, beam_idx):
        reordered_past = ()
        for layer_past in past_key_values:
            reordered_past += (
                tuple(past_state.index_select(0, beam_idx.to(past_state.device)) for past_state in layer_past),
            )
        return reordered_past

@add_start_docstrings(
    """
    Whisper Encoder Model with a sequence classification head on top (a linear layer over the pooled output) for tasks
    like SUPERB Keyword Spotting.
    """,
    WHISPER_ENCODER_INPUTS_DOCSTRING,
)
class WhisperForAudioClassification(WhisperPreTrainedModel):
    def __init__(self, config):
        super().__init__(config)

        self.encoder = WhisperEncoder(config)
        num_layers = config.num_hidden_layers + 1  # transformer layers + input embeddings
        if config.use_weighted_layer_sum:
            self.layer_weights = nn.Parameter(torch.ones(num_layers) / num_layers)
        self.projector = nn.Linear(config.hidden_size, config.classifier_proj_size)
        self.classifier = nn.Linear(config.classifier_proj_size, config.num_labels)

        # Initialize weights and apply final processing
        self.post_init()

    def freeze_encoder(self):
        """
        Calling this function will disable the gradient computation for the Whisper encoder so that its parameters will
        not be updated during training. Only the projection layers and classification head will be updated.
        """
        self.encoder._freeze_parameters()

    def get_input_embeddings(self) -> nn.Module:
        return self.encoder.get_input_embeddings()

    def set_input_embeddings(self, value: nn.Module):
        self.encoder.set_input_embeddings(value)

    @add_start_docstrings_to_model_forward(WHISPER_ENCODER_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=SequenceClassifierOutput, config_class=_CONFIG_FOR_DOC)
    def forward(
        self,
        input_features: Optional[torch.LongTensor] = None,
        head_mask: Optional[torch.Tensor] = None,
        encoder_outputs: Optional[Tuple[Tuple[torch.FloatTensor]]] = None,
        labels: Optional[torch.LongTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple[torch.Tensor], SequenceClassifierOutput]:
        r"""
        labels (`torch.LongTensor` of shape `(batch_size,)`, *optional*):
            Labels for computing the sequence classification/regression loss. Indices should be in `[0, ...,
            config.num_labels - 1]`. If `config.num_labels == 1` a regression loss is computed (Mean-Square loss), If
            `config.num_labels > 1` a classification loss is computed (Cross-Entropy).

        Returns:

        Example:

        ```python
        >>> import torch
        >>> from transformers import AutoFeatureExtractor, WhisperForAudioClassification
        >>> from datasets import load_dataset

        >>> feature_extractor = AutoFeatureExtractor.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")
        >>> model = WhisperForAudioClassification.from_pretrained("sanchit-gandhi/whisper-medium-fleurs-lang-id")

        >>> ds = load_dataset("google/fleurs", "all", split="validation", streaming=True)
        >>> sample = next(iter(ds))

        >>> inputs = feature_extractor(
        ...     sample["audio"]["array"], sampling_rate=sample["audio"]["sampling_rate"], return_tensors="pt"
        ... )
        >>> input_features = inputs.input_features

        >>> with torch.no_grad():
        ...     logits = model(input_features).logits

        >>> predicted_class_ids = torch.argmax(logits).item()
        >>> predicted_label = model.config.id2label[predicted_class_ids]
        >>> predicted_label
        'Afrikaans'
        ```"""

        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        if encoder_outputs is None:
            encoder_outputs = self.encoder(
                input_features,
                head_mask=head_mask,
                output_attentions=output_attentions,
                output_hidden_states=output_hidden_states,
                return_dict=return_dict,
            )

        if self.config.use_weighted_layer_sum:
            hidden_states = torch.stack(encoder_outputs, dim=1)
            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
        else:
            hidden_states = encoder_outputs[0]

        hidden_states = self.projector(hidden_states)
        pooled_output = hidden_states.mean(dim=1)

        logits = self.classifier(pooled_output)

        loss = None

        if labels is not None:
            loss_fct = CrossEntropyLoss()
            # move labels to correct device to enable PP
            labels = labels.to(logits.device)
            loss = loss_fct(logits.view(-1, self.config.num_labels), labels.view(-1))

        if not return_dict:
            output = (logits,) + encoder_outputs[1:]
            return ((loss,) + output) if loss is not None else output

        return SequenceClassifierOutput(
            loss=loss,
            logits=logits,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )

```

15. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py",
      "originalContent": "        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions\n        output_hidden_states = (\n            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states\n        )\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                head_mask=head_mask,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = torch.stack(encoder_outputs, dim=1)\n            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)\n            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)\n        else:\n            hidden_states = encoder_outputs[0]\n\n        hidden_states = self.projector(hidden_states)\n        pooled_output = hidden_states.mean(dim=1)\n\n        logits = self.classifier(pooled_output)\n",
      "newContent": "        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions\n        output_hidden_states = (\n            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states\n        )\n        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states\n        return_dict = return_dict if return_dict is not None else self.config.use_return_dict\n\n        if encoder_outputs is None:\n            encoder_outputs = self.encoder(\n                input_features,\n                head_mask=head_mask,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        if self.config.use_weighted_layer_sum:\n            hidden_states = encoder_outputs[1]\n            hidden_states = torch.stack(hidden_states, dim=1)\n            norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)\n            hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)\n        else:\n            hidden_states = encoder_outputs[0]\n\n        hidden_states = self.projector(hidden_states)\n        pooled_output = hidden_states.mean(dim=1)\n\n        logits = self.classifier(pooled_output)\n"
    }
  ],
  "toolPurpose": "- I want to update the Whisper audio-classification forward path so weighted layer sums always request encoder hidden states and select the hidden-state tuple consistently from either tuple or return-dictionary encoder outputs.",
  "references": {
    "hasJiraContext": false,
    "hasFigmaContext": false
  }
}
```
Output:
```
Successfully replaced content in file huggingface__transformers-28563/src/transformers/models/whisper/modeling_whisper.py
```

16. **Tool call: grep**
Input:
```json
{
  "pattern": "WhisperForAudioClassification",
  "searchPath": "huggingface__transformers-28563/tests/models/whisper",
  "context": 3,
  "glob": [
    "*.py"
  ],
  "outputMode": "files",
  "headLimit": 50,
  "toolPurpose": "- I want to identify existing Whisper audio-classification tests within this checkout so I can run focused verification without modifying or adding test artifacts."
}
```
Output:
```
{"success":true,"mode":"files","files":[{"file":"test_modeling_whisper.py","size":155400,"mtime":1796971825284},{"file":"test_modeling_flax_whisper.py","size":40273,"mtime":1796971825283}],"numFiles":2,"pagination":{"offset":0,"limit":50,"returned":2,"total":2,"hasMore":false}}
```

17. **Tool call: grep**
Input:
```json
{
  "pattern": "weighted_layer_sum",
  "searchPath": "huggingface__transformers-28563/tests/models/whisper",
  "context": 8,
  "glob": [
    "test_modeling_whisper.py"
  ],
  "outputMode": "matches",
  "headLimit": 50,
  "toolPurpose": "- I want to find any existing weighted-layer-sum test cases in the Whisper PyTorch test module for focused regression verification only."
}
```
Output:
```
{"success":true,"matches":[],"pagination":{"offset":0,"limit":50,"returned":0,"total":0,"hasMore":false},"message":"No matches found for the given pattern","mode":"content","numFiles":0,"numLines":0}
```

18. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- src/transformers/models/whisper/modeling_whisper.py",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python -c 'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print(\"weighted layer sum return_dict modes passed\")'",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to review the exact production diff and run an offline, focused tiny-model regression check for weighted layer sums with both return-dictionary modes, all scoped to this task checkout."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 1
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- src/transformers/models/whisper/modeling_whisper.py'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
src/transformers/models/whisper/modeling_whisper.py | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

Changes:

src/transformers/models/whisper/modeling_whisper.py
@@ -2957,6 +2957,7 @@ class WhisperForAudioClassification(WhisperPreTrainedModel):
         output_hidden_states = (
             output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
         )
+        output_hidden_states = True if self.config.use_weighted_layer_sum else output_hidden_states
         return_dict = return_dict if return_dict is not None else self.config.use_return_dict
 
         if encoder_outputs is None:
@@ -2969,7 +2970,8 @@ class WhisperForAudioClassification(WhisperPreTrainedModel):
             )
 
         if self.config.use_weighted_layer_sum:
-            hidden_states = torch.stack(encoder_outputs, dim=1)
+            hidden_states = encoder_outputs[1]
+            hidden_states = torch.stack(hidden_states, dim=1)
             norm_weights = nn.functional.softmax(self.layer_weights, dim=-1)
             hidden_states = (hidden_states * norm_weights.view(-1, 1, 1)).sum(dim=1)
         else:
  +3 -1
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python -c '"'"'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print("weighted layer sum return_dict modes passed")'"'"''
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 127.

--- Full Output ---
[rtk: No such file or directory (os error 2)]
__CMD_FINISHED__ 127
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

19. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "python -c 'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print(\"weighted layer sum return_dict modes passed\")'",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to retry the focused offline tiny-model regression check without RTK because RTK failed to parse the Python inline-command invocation."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'python -c '"'"'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print("weighted layer sum return_dict modes passed")'"'"''
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 127.

--- Full Output ---
zsh:1: command not found: python
__CMD_FINISHED__ 127
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

20. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python3 -c 'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print(\"weighted layer sum return_dict modes passed\")'",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to run the focused offline tiny-model regression check with the available Python 3 executable, testing both return-dictionary modes."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python3 -c '"'"'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print("weighted layer sum return_dict modes passed")'"'"''
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
Traceback (most recent call last):
  File "", line 1, in 
ModuleNotFoundError: No module named 'transformers'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

21. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "PYTHONPATH=src /Users/mandixit5/.slingshot/bin/rtk python3 -c 'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print(\"weighted layer sum return_dict modes passed\")'",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to rerun the tiny-model regression check with the checkout's `src` directory explicitly on Python's import path."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'PYTHONPATH=src /Users/mandixit5/.slingshot/bin/rtk python3 -c '"'"'import torch; from transformers import WhisperConfig, WhisperForAudioClassification; c=WhisperConfig(vocab_size=20, num_mel_bins=4, d_model=8, encoder_layers=2, encoder_attention_heads=2, decoder_layers=1, decoder_attention_heads=2, encoder_ffn_dim=16, decoder_ffn_dim=16, max_source_positions=10, max_target_positions=8, classifier_proj_size=4, num_labels=3, use_weighted_layer_sum=True); m=WhisperForAudioClassification(c).eval(); x=torch.randn(2,4,20); a=m(x, return_dict=True); b=m(x, return_dict=False); assert a.logits.shape==(2,3); assert b[0].shape==(2,3); assert torch.allclose(a.logits,b[0]); assert len(a.hidden_states)==3; print("weighted layer sum return_dict modes passed")'"'"''
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/urllib3/__init__.py:35: NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'LibreSSL 2.8.3'. See: https://github.com/urllib3/urllib3/issues/3020
  warnings.warn(
Traceback (most recent call last):
  File "", line 1, in 
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/__init__.py", line 26, in 
    from . import dependency_versions_check
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/dependency_versions_check.py", line 57, in 
    require_version_core(deps[pkg])
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/utils/versions.py", line 117, in require_version_core
    return require_version(requirement, hint)
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/utils/versions.py", line 111, in require_version
    _compare_versions(op, got_ver, want_ver, requirement, pkg, hint)
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-28563/src/transformers/utils/versions.py", line 44, in _compare_versions
    raise ImportError(
ImportError: tokenizers>=0.14, /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to write the full, non-compacted current working-tree diff to the exact benchmark output path requested by the user."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --no-compact > /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

24. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk grep -E \"^(diff --git|--- |\\+\\+\\+ )\" /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch",
      "cwd": "/huggingface__transformers-28563",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to verify the generated patch headers reference only the intended production implementation file and confirm the patch exactly reverses the current working-tree change, proving it is a valid full git diff."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 2
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk grep -E "^(diff --git|--- |\+\+\+ )" /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
diff --git a/src/transformers/models/whisper/modeling_whisper.py b/src/transformers/models/whisper/modeling_whisper.py
--- a/src/transformers/models/whisper/modeling_whisper.py
+++ b/src/transformers/models/whisper/modeling_whisper.py
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

## Final Response

Implemented the fix in `WhisperForAudioClassification`:

- Forces hidden-state output when `use_weighted_layer_sum=True`.
- Selects the encoder’s hidden-state tuple before stacking, supporting both `return_dict=True` and `False`.
- Confirmed Python syntax is valid.
- Full runtime test was blocked by an incompatible installed `tokenizers` version.
- Verified the diff contains only the production file:
  `src/transformers/models/whisper/modeling_whisper.py`
- Verified the generated patch with `git apply --check --reverse`.

Patch created at:

`/Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-28563.patch`

---
